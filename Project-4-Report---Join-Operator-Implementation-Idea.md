# **Project 4 Report - Join Operator Implementation Idea**<br>

## 기본 구상<br>
### 현재 환경에 대한 고찰
우선 현재 과제는 기존 project 2, project 3을 기반으로 만들어진 과제이기에 아래와 같은 조건을 보장할 수 있다.
*  **모든 table은 join key로 정렬되어 있다.**<br>
우선 우리가 짠 `record_t`는 다음과 같다.
```cpp
typedef struct record {
    int64_t key;
    char value[120];
} record_t;
```

그리고 과제 명세에 따르면 Join Key가 record의 key라고 되어 있고, 내 database가 B+Tree 를 기반으로 만들어져 있으므로 key를 기준으로 정렬된 record를 받기 편해진다. 한번 왼쪽 끝 leaf page만 찾으면 그 다음부터는 right_sibling_no를 사용해서 다음 페이지를 읽으면 되기 때문이다.(이렇게 하면 굳이 다음 페이지를 찾기 위해 부모 페이지를 방문할 필요가 없어진다.) 이렇게 되면 결국 우리는 Sort-Merge Join의 path 0을 이미 끝냈다고 생각할 수 있게 되고, Sort-Merge Join을 쓰는 것이 효율적일 것이라 예상할 수 있다.

*  **모든 table은 duplicate key가 존재하지 않는다.**<br>
project 2에서 구현한 B+Tree는 중복 key를 허용하지 않았다. 이로 인해 우리는 Sort-Merge Join의 Worst Case인 '다수의 중복 key가 있는 경우'가 절대 발생하지 않으리라 볼 수 있게 된다. 또 다시 Sort-Merge Join을 쓰는 것이 효율적이리라 볼 수 있는 근거가 나온 것이다.

<br>

### 구현 Idea<br>
현재 생각나는 Idea는 다음과 같은 순서를 가진다.
*  두 table의 왼쪽 끝 leaf page를 가져온다. 후에는 이 두 테이블을 T1, T2라고 칭하겠다.
*  T1과 T2에 대해서 각각 하나씩 포인터를 둔다. 후에는 이 두 포인터가 가리키는 record를 R1, R2라고 하겠다.
*  R1와 R2의 key가 같다면 이를 출력하고, R1과 R2를 한칸씩 옮긴다.
*  R1의 key가 R2의 key보다 크다면 R2를 한 칸 옮긴다.
*  R2의 key가 R1의 key보다 크다면 R1을 한 칸 옮긴다.
*  T1과 T2중 하나라도 모든 record를 다 봤다면 종료한다.

<br>
또한 이렇게 하면 Join key가 일치하는 record의 갯수만큼 file IO가 발생하게 되므로, 최대한 출력 횟수를 줄이기 위해 다음과 같은 방식을 사용하고자 한다.
*  Join Table에 추가될 record가 나올 때마다 buffer에 담아둔다.(버퍼 크기는 maybe.... 4KB)
*  buffer가 꽉 찬다면 그때 파일에 출력하고, buffer를 비운다.
*  matching record를 찾는 것이 종료된다면 그때 buffer에 있는 내용을 모두 파일에 출력한다.

<br>

***

## 구현 후 기록
### Join 구현 설명
위에서 설명한 것처럼, Join Key가 하나인 B+Tree를 구현한 상황에서는 Sort-Merge Join이 가장 효율적일 것이라는 구상을 했기 때문에, 우선은 현재 상황에 가장 효율적인 Sort-Merge Join을 구현했다.
*  Join의 실패 경우 `return 1;`<br>
    - 두 테이블 중 하나라도 열리지 않았을 경우<br>
    - Join의 결과를 출력할 파일을 여는데 실패했을 경우<br>
    - buffer조차 만들어지지 않았을 경우<br>
*  Join의 동작<br>
    - 두 테이블 중 하나라도 빈 테이블이면 파일에 아무것도 출력하지 않고 `return 0;`한다.<br>
    - 두 테이블 각각의 맨 왼쪽 끝 leaf page로 이동한다.<br>
    - 각 페이지의 record index를 0으로 초기화하고 아래의 loop를 돈다.
        - 현재 index에 있는 record의 key가 서로 같다면, 각 record를 파일에 출력하고 두 index를 하나씩 늘린다.
<br>현재 index에 있는 record의 key가 서로 다르다면, 작은 쪽의 index를 하나 늘린다.
        - index가 현재 page의 num_keys와 같아지면, 현재 page의 right_sibling을 읽어오고, index를 0으로 초기화한다.
<br>단, 현재 page의 right_sibling_no가 0이라면, 이미 오른쪽 끝에 도달했다 볼 수 있으므로, loop를 중단한다.
   - loop가 중단되면 열어둔 파일을 닫고, `return 0;`한다.

<br>
여러번 설명했지만, 지금 이 구현이 효율적인 이유는 현재 과제 명세가 단순히 record의 key만 비교하며, 그 key가 각 table에서 primary key이기 때문에 정렬되어 있음을 보장하기 때문이다. 따라서 변경 전 명세처럼 multi-column join의 경우 위의 과정이 효율적이지 않을 가능성이 있고, 그렇기에 현재 과정에 Sort과정을 추가하던가, Grace Hash Join등의 다른 구현을 필요로 할 것이라 생각한다.

### Buffer 추가 구현 설명
기존의 내 Buffer Manager는 linear search를 사용해서 버퍼 위의 page를 탐색했다. 이로 인해 랜덤 300만 쿼리 기준 5분~6분이라는 그리 빠르지 않은 성능을 가지고 있었다. 그래서 Buffer Manager의 page 탐색 방법을 개선할 필요가 있었다. 기존 내 Buffer의 특성 상 이분 탐색은 사실상 불가능했고, 따라서 Hash를 추가하는 것이 제일 효과적일 것이라 생각했다.<br>
*  hashtable 구조<br>
    - hashing key : table id, page_no<br>어느 테이블의 몇 번 페이지가 어디 있는지 찾아야 하므로 hashing key는 이렇게 구현했다.
    - table value : buffer index<br>Buffer를 배열로 구현했으므로 hashtable로 찾아야 할 부분은 buffer의 index가 될 것이다. Buffer Frame을 직접 return하는 것도 가능했겠지만, 그렇게 되면 bpt.c의 API 전체를 갈아엎어야 하는 상황이었으므로 buffer의 index를 value로 잡았다.

*  hashtable의 사용
    - 기존에 linear search하는 부분을 Buffer Manager에서 따로 관리하는 hashtable에서 인자로 전달받은 table id와 page_no를 사용해서 반복문 없이 탐색을 수행한다.
    - `buf_get_page()`, `buf_alloc_page()`등 buffer에 새로운 page를 올리는 상황에는 hashtable에 table id, page_no를 key로, buffer index를 value로 해서 insert했다.
    - `buf_get_page()`, `buf_alloc_page()`, `buf_free_page()`, `close_table()`등 buffer에 있던 page를 eviction하는 상황에는 hashtable의 table id, page_no를 key로 갖는 value를 erase했다.

<br>
물론 buffer의 frame이외의 다른 메모리를 할당하는 것은 위험할 수 있음을 알고 있다. 하지만, hashtable의 key와 value가 각각 대략적으로 20byte미만이기 때문에 hashtable의 크기도 buffer frame들의 크기보다는 아주 작을 것이라고 생각한다. buffer 10만칸 기준으로 10만*(4000KB+c1)>(10만+c2)*20B 이므로 hashtable의 용량은 거의 무시가능할 것이라 생각한다.<br>
그에 반해 시간적 이득은 꽤 컸는데, buffer에 hashtable을 구현하고 위에서 5~6분이 걸린 테스트 케이스를 다시 돌려본 결과, 1~2분 정도로 거의 3~4분의 1정도로 시간이 줄어듦을 확인할 수 있었다.
따라서 hashtable을 Buffer Manager에서 같이 관리하는 것이 더 효과적일 것이라고 생각한다.