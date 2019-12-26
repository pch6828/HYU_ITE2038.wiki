# **Project Final Report - Log Manager Implementation Idea**<br>

## 기본 구상<br>
### 기본 구조체 형식<br>
log의 구조체는 다음과 같은 형태를 하고 있다.
```cpp
typedef struct {
	int64_t LSN; //해당 로그의 end offset
	int64_t prev_LSN; //해당 로그의 직전 log의 end offset
	int trx_id; //해당 로그의 TRX id
	int type; //해당 로그의 형식
        //여기서부터는 type이 'UPDATE'일 때만 값을 가집니다.
	int table_id; //해당 operation이 적용된 table id
	int page_no; //해당 operation이 적용된 page_no(원래 pagenum_t는 int64_t였으나, 이번 과제에서는 그냥 4바이트이길래 int를 사용했다.)
	int offset; //해당 operation이 적용된 record가 page에 위치하는 offset
	int data_len; //해당 operation이 적용된 record의 길이(여기서는 120으로 고정된다.)
        //여기서부터는 type이 'UPDATE'일 때만 실제 file에 flush됩니다.
	char old_img[120]; //해당 operation이 적용되기 전의 data
	char new_img[120]; // 해당 operation이 적용된 후의 data
}log_t;
```
본래 수업에서는 compensate log와 rollback log는 update log와 commit log와는 다른 형식이라고 배웠다. 허나, 이번 과제의 log type은 다음 4가지가 전부이다.

```cpp
#define BEGIN 0
#define UPDATE 1
#define COMMIT 2
#define ABORT 3
```
따라서 나는 compensate log와 redo log 모두 update log와 같은 UPDATE 형식을 사용했고, rollback log 또한, COMMIT 형식을 사용해서 구현했다. 호환성을 위해서는 새로운 type을 정의하는 것이 바람직하지 않았기 때문이다. 

### log buffer
log를 관리하기 위한 buffer도 물론 기존 buffer manager를 사용하는 것이 바람직했을지도 모른다. 하지만, log의 길이가 40byte 혹은 280byte이므로, buffer에서 관리하는 4096byte에 맞지 않기도 하고, 애초에 log에 pin count나 dirty bit등이 의미가 없으므로, log는 다른 방식의 buffer를 채용했다. 바로 C++에서 제공하는 STL인 `vector`이다. log의 생성 순서대로 배치하기도 쉽고, 크기도 가변적이기 때문에 vector를 사용하는 것이 구현의 편의성에 좋을 것이라 생각했다. 또한 random access가 가능한 방식이기에, 이미 flush된 log가 어느 index인지만 알면 반복적인 flush도 막을 수 있다.

### log file management
처음에는 기존 file manager에서 사용한 `pread()`와 `pwrite()`를 사용하려고 했다. 하지만 log가 삭제되지 않고 오직 쌓이기만 하는 형식이기에 굳이 `pwrite()`를 쓸 이유가 없다는 생각이 들었다. file에 적힐 offset을 정해야 하는 `pwrite()`는 기존에 page를 관리할 때처럼 크기가 고정적일 때는 편할 것이다. 하지만, 이번 log의 크기는 가변적이다. 따라서 굳이 `pwrite()`를 사용하기보다는, `write()`를 사용했고, `open()`으로 파일을 열 때 추가적인 옵션으로 `O_APPEND`를 걸었다. 이 옵션을 사용하면 무조건 write operation이 적히는 장소가 파일의 맨 끝이 된다. 즉, 뒤에 쌓이기만 하도록 할 수 있다.

### WAL
수업 시간에 배운 대로라면, page eviction이 발생하거나, TRX commit이 발생하면 현재까지의 모든 log를 disk에 flush해야 한다. 따라서 나는 `flush_log()`라는 함수를 두어서 아직 flush되지 않은 log부터 모든 log를 `write()`했다. 또한 이 함수의 호출은 buffer_manager의 write_back operation 부분의 직전과, lock_manager의 end_trx()에서 lock을 풀기 전에 이루어진다.

### recovery
기본적으로는 log file을 열고, 모든 log를 읽으면서 redo를 진행한다. 이 과정에서 begin log를 만나면 `unordered_set`으로 만들어 둔 `loser_list`에 trx_id를 추가하고, commit log를 만나면 `loser_list`에서 해당 trx_id를 제거한다. 결과적으로는 `loser_list`에 남은 trx_id는 begin은 했으나, commit되지 못한 트랜젝션의 id를 의미하게 되고, 이는 곧 undo해야 할 대상이라는 의미가 된다. 또한 `loser_list`의 구성이 끝났다면 당연히 redo도 끝났을 테니, 바로 undo를 시작하면 된다.<br>
undo는 간단하다. 읽어서 buffer에 넣어 둔 log를 거꾸로 읽으면서 `loser_list`의 trx_id를 가진 update log를 만나면 바로 거꾸로 실행하면 된다. 

### 새로 구현한 함수
*  `make_new_log` : 인자로 받은 정보를 바탕으로 log를 만들어서 `log_buffer`에 저장한다.
*  `flush_log` : 전역변수로 선언된 `flushed_idx` 바로 다음부터 저장되어 있는 모든 log를 file에 write한다. 
*  `get_record_idx` : 나의 page 구조 상 record를 page 내의 배열로 관리하기 때문에 offset보다는 index를 구하는 것이 더 구현하기 쉬웠다. 하지만 log file의 호환성 때문이라도 log에는 offset을 적는 것이 좋았다. 따라서 offset에 해당하는 idx를 return하는 함수를 하나 만들었다.
*  `get_record_offset` : 위의 `get_record_offset`하고 비슷한 이유로 만들어진 함수이다. 이번에는 idx를 보내면 해당하는 offset을 return한다.
*  `rollback` : 현재 `log_buffer`에 쌓인 모든 log를 거꾸로 순회하면서 인자로 받은 trx_id와 같은 trx_id를 포함한 update log는 undo한다. 또한 이 과정에서 compensate log의 역할을 위해 undo의 동작을 표시하는 update log를 buffer에 추가한다. 이 함수는 `abort_trx`에서 호출된다. 
*  `recovery` : `init_db`에서 log를 보고 recover하기 위해 만들어진 함수이다. 기본적인 동작은 위의 recovery section에서 설명했으니 넘어가도록 하겠다.

### 구현이 변경된 함수
단순하게 로그 작성 부분이 추가되거나, flush하는 부분이 추가되는 경우는 넘어가도록 하겠다. 여기서는 크게 구현이 변경된 부분만 설명한다.
*  `open_table` : 원래는 사용하지 않는 가장 작은 table id를 찾아서 그 값을 return하는 방식이었다. 하지만 이번 과제에는 `pathname`에 table id가 포함된다는 것이 보장되기 때문에, 굳이 사용하지 않는 table id를 찾는 과정이 필요없어졌다. 따라서 해당 부분을 삭제하고, 대신 `pathname`을 파싱해서 table id를 구하는 과정을 추가했다.
*  `abort_trx` : 이전 과제에서는 원래 필요없지만 나는 추가한 함수이다. 그러나 이번 과제에서는 공식 API가 되었기 때문에 구현을 대폭 변경했다. 여기서는 `rollback()`을 호출하고, `end_trx()`를 호출해서 그 return값을 그대로 return한다. 
