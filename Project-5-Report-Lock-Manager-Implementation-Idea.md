# **Project 5 Report - Lock Manager Implementation Idea**<br>

## 기본 구상<br>
### 기본 구조체 형식<br>
C++을 쓰기 때문에 struct보다는 class를 쓰는 것이 더 사용하기 편하리라는 생각을 했다. 현재는 구현의 편의를 위해 모든 field가 public으로 선언되어 있으나, 가능하다면 모두 private로 하고, 무조건 method로만 접근하도록 구현할 것이다.
```cpp
class lock_t{
public:
    int table_id, record_id;
    enum lock_mode mode;
    trx_t* trx;
};

class trx_t{
public:
    int trx_id;
    enum trx_status state;
    std::list<lock_t*>trx_locks;
    lock_t* wait_lock;
};
```
기본적으로 과제 명세에서 나온 형식과 완전히 동일하다. 후에 생성자 등을 추가할 것이다.

### TRX table<br>
TRX id는 새로운 TRX가 실행될 때마다 즉, `begin_trx()`가 실행될 때마다 1씩 늘리면서 부여할 생각이다. 이를 위해 과제 명세에서도 언급된 `__sync_fetch_and_add()` 를 사용해서 멀티 스레드에 대응할 생각이다. 또한 TRX가 몇개가 들어올 지 알 수 없으므로, C++의 STL중 하나인 `unordered_map`을 사용해서 TRX의 양에 동적으로 대응할 생각이다. 참고로 `unordered_map`은 hash table의 구현체이다. 따라서 hash key를 TRX id로 하고, value를 trx_t로 두어서 마치 배열처럼 사용할 수 있도록 할 생각이다.

### Lock table<br>
기본적으로는 hash table에 linked list가 연결된 형태일 것이다. 여기서 다시 `unordered_map`이 사용된다. 대신 이번엔 hash key로 table id와 pagenumber의 pair를 가진다. 그리고 value로는 `std::list`를 사용하여서 `lock_t*`를 저장하게 할 것이다. 이때 포인터 변수 자체를 shallow copy하는 것으로 나중에 unlock할 때 쉽도록 할 것이다. 이에 대해선 밑에서 더 설명하겠다.

### 기본적 구현 원리<br>
일단 기본적인 흐름부터 생각하자.
- thread가 `begin_trx()`를 호출한다.<br> 이 과정에서 TRX table에 새로운 `trx_t` 오브젝트가 추가되고, 기본적으로는 `wait_lock`은 `NULL`, `state`는 `RUNNING`, `trx_locks`는 빈 list가 된다.
- thread에서 `db_find()`, `db_update`등의 함수를 호출한다. 이때 `trx_t`구조체의 `trx_locks`와 Lock table에 `lock_t` object를 추가한다.
    - `db_find()` <br>해당 record에 대한 X lock이 먼저 존재한다면 이를 `wait_lock`으로 두고, `state`를 `WAITING`으로 둔다.
    - `db_update()` <br>해당 record에 대한 lock이 먼저 존재한다면 이를 `wait_lock`으로 두고, `state`를 `WAITING`으로 둔다.
    - 이렇게 wait_lock으로 두고, deadlock detection을 위해서 한번 그래프 탐색을 진행한다. 각 `lock_t`가 갖고 있는 back pointer를 이용하면 cycle이 있는지 쉽게 찾을 수 있다. deadlock이면 현재 TRX를 abort한다. 즉 wait-die method를 사용할 것이다.
- abort든 commit이든 TRX가 종료된다면 해당 TRX의 `trx_locks`에 소속된 모든 `lock_t`를 Lock table에서 지운다.
    - abort일 경우 해당 TRX의 모든 operation을 rollback한다. 이에 대한 구상은 아직 떠오르지 않았다.

### Deadlock Detection<br>
Lock table에 lock을 추가하는 과정에서, lock을 추가하기 전, 그 list에 conflict가 발생할 수 있는 다른 lock이 있는지 먼저 찾아본다. 있다면 그를 `wait_lock`으로 두고, 그 lock의 back pointer를 이용해 `wait_lock`을 가지고 있는 TRX를 찾는다. 그런 다음, 찾은 TRX의 `wait_lock`을 보고, 그 lock을 가지고 있는 TRX를 다시 찾는 과정을 반복한다. 즉, TRX 간의 wait for 그래프 탐색을 시행한다. 이 과정에서 wait for 그래프가 acyclic이라는 것이 밝혀지면(즉 `wait_lock`이 `NULL`이 되는 시점이 있다면) 정상적으로 lock을 추가하고, cycle이 있게 된다면(그래프 탐색 과정에서 다시 탐색을 시작했던 TRX 자신으로 돌아온다면) lock을 걸었던 TRX를 abort시키고, 모든 operation을 rollback한 다음, lock을 모두 푼다.

***
## 구현 후<br>
### 기본 구조<br>
내가 사용한 구조는 다음과 같다.
```cpp

//lock의 mode
enum lock_mode{
	SHARED, 
	EXCLUSIVE
};

//lock의 상태
enum lock_state{
	LOCK_SUCCESS,
	LOCK_WAITING,
	LOCK_DEADLOCK
};

//TRX의 상태
enum trx_state{
	IDLE,
	RUNNING,
	WAITING
};

class lock_t{
	public:
		int table_id;//lock이 걸린 table
		pagenum_t page_no;//lock이 걸린 page
		lock_mode mode;//lock의 mode
		lock_state state;//lock의 현재 상태
		trx_t* trx;//back pointer
		undo_log_t* undo;//X lock일 경우에 사용되는 undo log
};

class undo_log_t {
	public:
		int64_t key;//해당 key
		char before[120];//기존 data
};

class trx_t{
	public:
		int trx_id;//해당 TRX의 id
		trx_state state;//TRX의 현재 상태
		std::list<lock_t*>trx_locks;//TRX가 가진 lock들
		std::vector<lock_t*> wait_lock;
		pthread_cond_t trx_cond;
};

extern volatile int cnt;
extern std::unordered_map<std::pair<int, pagenum_t>, std::list<lock_t*>, Hash>lock_table;
extern pthread_mutex_t lock_mutex;

extern std::unordered_map<int, trx_t*>trx_table;
extern pthread_mutex_t trx_mutex;
extern std::set<int>aborted_trx;


```
### milestone1<br>
*  `begin_trx()`<br>
우선 TRX table mutex를 잡은 후에 전역변수로 둔 `cnt`를 1늘렸다. 이후 이 값을 TRX id로 사용해서 TRX table에 새로운 `trx_t` object를 만들어 추가했고, 앞에서 잡은 TRX table mutex를 푼 다음에 TRX id를 return했다.

*  `end_trx()`<br>
우선 TRX table mutex를 잡은 후에, 대상이 되는 TRX가 abort된 것인지 체크한다. abort되었다면 이미 abort시점에서 lock이 다 풀려있을 것이기 때문에 TRX table에서 해당 TRX object만 제거하고 0을 return한다. 아니라면, `release_lock()`을 사용해서 해당 TRX가 가진 lock을 모두 풀어준 다음 TRX object를 제거한다. 모든 return 직전에는 TRX table mutex를 풀어준다.

### milestone2<br>
*  `abort_trx()`<br>
중간에 TRX가 abort되었을 때 호출될 함수이다. 우선 따로 만들어둔 table인 aborted_TRX table에 현재 TRX의 id를 넣어두고, 현재 TRX가 가진 모든 lock을 거꾸로 돌면서 undo log를 확인한다. undo log가 있다면 해당 page의 data를 rollback시킨다. 모든 lock의 확인이 끝났다면, `release_lock()`으로 해당 TRX가 가진 모든 lock을 풀어준다. 이후 TRX table에서 해당 TRX를 제거한다.

*  `acquire_lock()`<br>
`db_update()`나 `db_find()`등의 query가 호출되면 lock을 걸어야 하는데 이때 사용하는 함수이다. 우선 lock table mutex를 잡은 후에 다음과 같은 과정을 수행한다.
  - 아직 해당 page에 대한 lock이 하나도 없을 때 : lock table에 lock object를 추가하고, `LOCK_SUCCESS`를 return한다.
  - 해당 page에 대한 lock이 존재할 때
    - 이미 해당 TRX가 lock을 잡고 있다면 : 해당 lock의 mode가 약하면 upgrade를 하고, 아니면 아무 동작 없이 해당 lock의 state를 return한다.
    -  다른 TRX가 lock을 잡고 있다면 : 새로 걸 lock과 현재 존재하는 lock이 동시 실행이 가능한지를 `able`이라는 변수에 저장하고, 모든 lock을 본 후 `able`의 값에 따라 다음 과정을 수행한다.
      - 동시 실행이 가능하다면 : 새로운 lock object를 lock table을 추가하고 `LOCK_SUCCESS`를 return한다.
      - 동시 실행이 불가능하다면 : `deadlock_detect()`를 사용한 뒤 결과에 따라 다음 과정을 실행한다.
        - deadlock이면 : 추가 동작 없이 `LOCK_DEADLOCK`을 return한다.
        - deadlock이 아니면 : 새로운 lock object를 lock table에 추가한 후, 이 lock을 가진 TRX object에 현재 추가할 lock의 앞에 있는 모든 lock object를 wait_lock에 추가한다. 이후 `LOCK_WAITING`을 return한다.

*  `release_lock()`<br>
`end_trx()`나 `abort_trx()`에서 호출해서 lock을 해제할 함수이다. 우선 해당 TRX의 모든 lock에 대해서 다음과 같은 과정을 수행한다.
  - lock_table에서 해당 lock을 지운다. 
  - 해당 lock list에서 맨 앞으로 온 lock의 상태를 `LOCK_SUCCESS`로 바꾸고, 그 lock을 가진 TRX object의 state를 `RUNNING`으로 바꾼 다음, 그 TRX를 `pthread_cond_signal()`로 깨운다.

*  `deadlock_detect()`<br>
dfs를 통해서 모든 wait_lock을 순회해서 deadlock이 있는지 파악한다. 

