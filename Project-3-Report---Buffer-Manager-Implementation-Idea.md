#  <b>Project 3 Report - Buffer Manager Implementation Idea</b><br>

## 기본 구상<br>
```cpp
///frame의 구조
typedef struct{
    page_t* page;//해당 frame의 page
    int table_id;//page가 소속된 table의 table_id
    pagenum_t page_no;//page의 page_number
    int is_dirty;//변경사항이 있는가
    int is_pinned;//지금 누군가가 사용 중인가
    int in_use;//이 frame이 사용중인가
}frame_t;

//buffer table의 구조
typedef struct{
    frame_t* frames;//후에 동적할당으로 frame의 배열과 같은 형태로 사용할 것
    int cnt;//buffer의 frame 갯수
    int now_idx;//LRU policy일 때 현재 가리키고 있는 frame의 index
}buffer_table_t;

//table id를 저장할 구조체의 구조
typedef struct{
    int id_tables[11];//open한 table의 fd를 저장할 배열 index는 table id를 의미한다.
                      //예를 들어, table id가 1인 db 파일에 해당하는 fd가 3이라면, id_tables[1] = 3이 된다.
                      //처음 만들어질 때 -1로 초기화할 것이다.
    int cnt;//현재 열린 db 파일의 갯수
}tid;
```
<br>
기본적인 아이디어지만, 위의 3개의 구조체가 필요할 것으로 예상한다. 기본적으로 여러개의 파일을 열 것이기 때문에 그 table id들을 관리할 구조체가 하나 필요하고, Buffer를 구현해야 하기 때문에 frame 구조체와 frame들을 관리할 buffer table 구조체가 필요하다고 생각한다.
<br>

***

## 추가되어야 할 함수<br>
Buffer Manager Layer는 File Manager Layer와, Index Manager Layer 사이에 들어갈 Layer이다. 따라서 기존 B+트리에서 사용하던 file_manager.h의 함수는 모두 buffer_manager.h에서 사용해야 하고, bpt.c에서는 buffer_manager.h의 함수만 사용되어야 한다. 따라서, 기존에 사용하던 모든 함수들을 Buffer에서 사용할 수 있도록 함수 추가가 필요하다.
*  `buf_alloc_page()`<br>
기존의 `file_alloc_page()`을 buffer에서 사용하는 함수이다. 내부적으로는 `file_alloc_page()`를 사용해서 free page하나를 받아오고, 빈 페이지 하나를 page_t에 채워두면 된다.
*  `buf_free_page()`<br>
기존의 `file_free_page()`을 buffer에서 사용하는 함수이다. 내부적으로 `file_free_page()`를 사용해서 현재 page를 free_page에 추가하고, buffer에서 해당 page를 내린다.
*  `buf_get_page()`<br>
우리는 모든 page를 buffer에서 받아올 것이다. 그러나 모든 페이지는 파일에 있기 때문에 일단 읽어오는 작업이 필요하다. 즉, 이 함수는 기존에 buffer에 내가 찾는 page가 있다면 그 page를 가져오고, 없다면 LRU policy를 따라서 victim이 될 page를 buffer에서 내린 다음(write_back), file에서 page를 읽어온다. 그리고, return 값은 int로 할 것이다. 이 값은 buffer에서 해당 frame의 index이다.(layered architecture를 깨뜨리지 않기 위해 모든 frame은 index로 간접 접근하고자 한다.)
*  `buf_write_page()`<br>
page를 가져온 다음, 변경이 모두 끝났다면 다시 buffer에 올려야 할 것이다. 이 함수는 그 역할을 한다.
*  `init_db()`<br>
인자로 전달받은 size만큼 buffer table을 만든다.
*  `close_table()`<br>
인자로 받은 table id에 해당하는 fd값을 찾아가서 `close()`를 한다. 물론 그전에 buffer에 올라온 모든 해당 table_id의 frame을 찾아서 write_back해준다.
*  `shutdown_db()`<br>
buffer에 올라온 모든 frame을 file에 write_back하고, buffer를 파괴한다.

<br>

***

## 함수 동작의 변화<br>
기본 논리는 같을 테니, 몇가지 Implementation Policy만 세우려 한다.
*  모든 bpt.c의 함수는 다 buffer_manager의 함수만 호출한다. file_manager의 함수를 직접 호출하지 않는다.<br>
*  또한, 모든 함수는 table id를 받아서, table간의 violate가 발생하지 않도록 한다.

<br>

***

## Buffer Manager 구현 설명
### 기본 구조체

```cpp
typedef struct {
	page_t* page;//frame에 저장된 page
	int table_id;//해당 page의 table id
	pagenum_t page_no;//해당 page의 page_no
	int is_dirty;//변경이 있었나?
	int is_pinned;//현재 사용중인가?
	int in_use;//이 frame이 사용중인가?
	int ref;//기존에 참조된 적이 있나?
}frame_t;

typedef struct {
	header_page_t* header[11];//table의 header를 저장할 별개의 buffer
	frame_t* frames;//frame들
	int size;//현재 buffer에 올라온 page갯수
	int now_idx;//LRU clock
}buffer_table_t;

typedef struct {
	int id[11];//table id에 해당하는 file descripter를 저장할 배열
	char* pathname[11];//같은 파일을 두번 여는 상황을 막기 위해 pathname을 저장한다.
	int cnt;//현재 열린 file의 갯수
}id_table_t;
```

기본적으로는 과제 명세와 거의 같으나, 링크드 리스트로 구현하지 않고 reference bit을 이용한 LRU clock 방식을 채택한 점과, buffer table에서 header page를 따로 관리한다는 점이 다르다. <br>

### header page의 관리
header page를 따로 관리하게 된 이유는 `file_alloc_page()`나 `file_free_page()`에서 disk에 직접 접근해서 db 파일의 내용을 변경하기 때문에 기존 file manager API를 유지하면서 buffer manager API를 구현하려면 header page는 buffer와 disk에서의 동기화가 필요했다. 결국 header를 따로 관리하게 되었으며, 과제에서 최대로 열 수 있는 file 갯수가 10개이기에 1부터 10까지의 index가 부여될 수 있도록 header page 전용 buffer를 만들었다.<br>
이 방식을 채택하면서 layered architecture를 깨지 않기 위해 `buf_write_header()`와 `buf_read_header()`를 따로 두어서 bpt.c에서 buffer에 올라온 header page의 내용물을 바꿀 경우 이 함수를 사용하도록 했고, 새로운 page가 필요하거나 기존 page가 free되어야 할 때, `file_alloc_page()`와 `file_free_page()`를 내부에서 호출하고 추가적인 동작을 하는 `buf_alloc_page()`, `buf_free_page()`를 두어서 역시 bpt.c에서 직접 file manager API를 이용하지 않도록 구현했다.

### table id의 관리
모든 db file마다 고유한 table id를 갖는다면 하나 심각한 문제가 생긴다. 이 과제에서는 table id가 1~10까지만 부여가 가능한데, 그렇다면 우리가 구현한 dbms로 열 수 있는 파일의 종류가 10개로 제한된다는 뜻이기 때문이다. 따라서 unique table id를 난 복수의 파일이 열려있을 때 각 파일들을 구별할 수 있을 정도로만 해석했다.<br>
예를 들어 a, b, c, d라는 db file을 열었다고 할 때, table id를 1, 2, 3, 4로 부여해서 각 파일을 구별하도록 했다. 하지만 다음에 a, b, c, d를 열었을 때 똑같이 1, 2, 3, 4가 부여된다는 것이 보장되지는 않고, 오직 중복 id만 없다는 것만 보장하기로 한 것이다.<br>

### 모든 table이 pin이 꽂혀있다면?
insertion이나 deletion에서 최악의 상황에 요구하는 page 갯수가 있을 것이다. 나는 insertion이나 deletion에서 한 page가 사용될 동안 계속 pin을 꽂아뒀는데, 이럴 경우 최악의 순간에 모든 buffer frame에 pin이 꽂혀있을 수 있다. (정말 buffer 크기가 작다면 말이다.) 이런 경우를 어떻게 해결할까 고민하다 난 이런 경우는 `exit(EXIT_FAILURE)`로 프로그램 전체를 종료했다. 즉, 이런 경우를 오류 상황으로 취급한 것이다.