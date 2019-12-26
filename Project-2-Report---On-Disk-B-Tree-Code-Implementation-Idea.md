# **Project 2 Report - On Disk B+Tree Code Implementation Idea** <br>
2018008395 박정호<br><br>
***
##  기본 형식에 대한 고찰<br>
*  record<br>

```cpp
typedef struct record {
    int64_t key;
    char value[120];
} record;
```
*  header page<br>

```cpp
typedef uint64_t pagenum_t;

typedef struct{
    pagenum_t free_page_no;//(free page의 offset)/4096
    pagenum_t root_page_no;//(root page의 offset)/4096
    uint64_t number_of_pages;//총 page의 개수
    char reserved[4072];//페이지에서 실제로 사용하는 메모리는 24byte가 전부지만, 한 페이지의 크기는 4096byte가 되어야 하기 때문에 이 field를 추가함으로써 용량을 맞춘다.
}Header_Page;
```
*  leaf/internal page<br>

```cpp
typedef struct{
    pagenum_t parent_page_no;//(parent page의 offset)/4096, free page에서는 이를 next_free_page_no로 사용한다.
    int is_leaf;//leaf page인지 아닌지
    int num_keys;//page에 담긴 key의 갯수
    char reserved[104];//페이지 header의 용량은 120byte가 되어야 하기 때문에, char 배열로 용량을 채운다.
                       //원래 페이지 header의 용량은 128byte이지만, 8바이트가 leaf에서는 right sibling page no, internal에서는 one more page no로 사용되므로, 120바이트만 사용하게 하고, 나머지는 page의 정의에서 사용하도록 한다.
}Page_Header;

typedef struct{
    int64_t key;//page를 나누는 기준이 되는 key 값
    pagenum_t child_no;//(자식 page의 offset)/4096
}Branch_Factor;

typedef struct{
    Page_Header header;//leaf page와 internal page에 공통으로 들어가야 할 header
    union{
        pagenum_t leftmost_child_no;
        pagenum_t right_sibling_no;
    };//leaf page일 경우 right_sibling_no로 쓰이고, internal page일 경우 leftmost_child_no로 쓰인다. 같은 형식이기에 굳이 union을 쓸 이유는 없으나, 편의 상 union을 사용해서 서로 다른 이름으로 쓸 수 있도록 할 것이다.
    union{
        Record record[31];
        Branch_Factor edge[248];
    };//leaf page일 경우 record로 쓰이고, internal page일 경우 edge로 쓰인다. 서로 다른 형식이지만, 용량은 같기 때문에 union으로 구분할 수 있도록 했다.
}page_t;
```
Project 2 report in memory b tree code analysis에서 적었던 형식 그대로 사용했기 때문에 여기서는 설명을 생략하도록 하겠다.<br>

***
##  File Manager API 동작에 대한 구현<br>
*  `int open_table(char* pathname)`<br>
인자로 받은 `pathname`을 경로로 갖는 db파일을 하나 연다. `open()`함수를 사용했고, `O_CREAT`, `O_RDWR`, `O_SYNC` 옵션으로 각각 파일이 없으면 새로 만들고, 읽기와 쓰기가 둘 다 가능하게 했으며, 파일에 내용을 쓸 때마다 바로바로 파일에 적용되도록 했다. 
*  `pagenum_t file_alloc_page()`<br>
insert나 split등으로 새로운 page가 필요할 때, 그 page가 파일에 적힐 pagenum를 return하는 함수이다. 기본적으로 `header`의 `free_page_no`가 0이라면 그냥 현재 page의 갯수를 return하게 했고(page의 갯수가 5개라면, 0, 1, 2, 3, 4번까지만 page가 있을 것이기 때문에), 만약  `header`의 `free_page_no`가 0이 아니라면, `header`의 `free_page_no`를 다음에 연결된 free page number로 바꿔준 다음, 기존에 `header`에 연결된 free page no를 return했다. 쉽게 말해서, free page list의 맨 앞에 있는 free page number를 return하고, free page list에서 해당 페이지를 빼냈다.
*  `void flie_free_page(pagenum_t pagenum)`<br>
delete 과정에서 page의 `num_keys`가 0이 되었다면, B+tree에서 그 page를 제거해야 한다. 그리고 제거된 page를 free page list에 추가해야 한다. 이 함수는 이를 위한 함수이다. 인자로 받은 `pagenum`에 해당하는 page의 `parent_page_no`를 `header`의 `free_page_no`로 바꾸고(즉, 여기서 parent_page_no는 next_free_page_no로 기능한다.), `header`의 free_page_no를 `pagenum`으로 바꾼다. 쉽게 말하면, free page list의 맨 앞에 인자로 받은 페이지를 추가하는 함수이다.
*  `void flie_read_page(pagenum_t pagenum, page_t* dest)` & `void flie_read_header()`<br>
기본적으로 모든 data는 디스크에 올라가 있기 때문에 이를 읽어오는 함수가 필요했다. `pread()`를 사용해서 pagenum*4096 바이트부터, 4096 바이트를 읽어오도록 했다. 또한 header는 page_t와 형식이 다르기 때문에 이를 읽어올 수 있는 함수를 따로 만들어서 사용했다.
*  `void flie_write_page(pagenum_t pagenum, const page_t* src)` & `void flie_write_header()`<br>
위의 함수로 메모리에 올린 page를 수정한 후 다시 파일에 입력해야 했다. `pwrite()`를 사용해서 pagenum*4096 바이트부터, 4096 바이트를 쓰도록 했다. 위와 같은 이유로 header는 page_t와 형식이 다르기 때문에 이를 쓸 수 있는 함수를 따로 만들어서 사용했다.

***
##  기본적 B+Tree 코드의 동작<br>
###  On Disk였기에 생긴 변경점<br>
*  LEAF_ORDER와 INTERNAL_ORDER의 차이<br>
기존 코드는 order가 둘 다 4로 동일했기에 딱히 구현의 문제가 없었다. 그러나 이번에는 각각 32, 249로 큰 차이가 있기 때문에, 대부분의 함수에서 leaf page이냐 아니냐에 따라서 아예 바꾸는 것이 필요했다. 심지어는 `insert_into_node_after_splitting()`의 실행을 보려면 4000번의 insert가 필요하기 때문에, 실제로 동작하는지 확인하기 위해서는 이 order를 잠시 줄이고 실험했어야 했다. 
*  아예 독립되어 있는 leftmost child number<br>
기존 코드는 key와 pointers를 별개의 배열로 관리했기에 child node들이 모두 한 배열에 들어있었다. 하지만, 이번 과제에는 leftmost child number로 맨 왼쪽 자식을 따로 관리해야 했기 때문에, 조금 불편한 점이 있었다. 모든 child page들에 대해서 반복문을 돌리기 위해서도 먼저 leftmost child number를 보고 반복문에 들어가야 하고, insert / delete에서 split / merge가 발생할 때도 왼쪽 끝일 경우를 따로 나눠서 진행했어야 했다.
*  On Disk이기에 생기는 변경<br>
기존 코드는 그냥 포인터로 node를 관리하기에 어느 node에 접근하는 것이 상당히 간단했다. 그러나 이번에는 모든 page가 memory가 아닌 disk에 있기 때문에 이를 읽으려면 매번 disk에서 읽어오는 작업이 필요했다. 또한 읽어온 페이지에 변화가 있으면 이를 다시 disk에 반영해야 하기 때문에, page의 정보를 저장하는 구조체와 해당되는 page number를 쌍으로 관리해야 했다. 그래서 함수에 전달하는 인자 수도 늘어나고, `insert_into_node_after_splitting()`같은 경우에는 반복적인 I/O가 발생하기도 했다.
*  동적 할당에 대한 고려<br>
이번 과제는 당연히 memory에 올라가는 node갯수가 제한되어 있었다. 고려해 본 결과, 많아야 4개 정도였다.(header page, parent page, left child, right child) 그럼 매번 이 page의 정보를 저장할 공간을 동적할당하고, 해제해주어야 했는데, B+트리의 구조 상 재귀적인 호출이 많기 때문에 동적할당한 포인터를 다른 함수에 인자로 보내는 경우가 상당히 많았다. 이 과정에서 free를 언제 해주냐가 아주 중요한 문제가 되었고, 실제로 필자도 이 문제로 segmentation fault를 상당히 많이 겪었다.<br>
그래서 필자가 생각한 policy는 모든 재귀적으로 호출된 함수의 return값을 일단 flag라는 변수에 저장한 다음, 함수 동작 종료 후 돌아오는 과정에서 free를 진행하는 방식이었다. 만약 A라는 함수에서 동적할당된 주소가 있다면, 어느 함수에 인자로 전달되던 간에 다시 A로 돌아왔을 때 free하도록 한 것이다. 이렇게 하는 것으로 많은 segmentation fault를 해결했다.

###  Insert의 구현<br>
insert 부분은 기존 논리와 크게 다르지 않게 구현했다. 단지 record의 value가 `char [120]`이기 때문에 string.h를 include해서 `strcpy()`로 값을 옮겼고, 후에 split으로 빈자리가 되어야 할 record들은 모두 0과 빈 문자열로 채웠다.(이 동작은 `memset()`으로 120바이트 모두 '\0'을 채우는 것으로 해결했다.) 그리고 모든 함수의 return 값을 int값으로 두어서 모두 0을 return하게 했고, 1이 return되는 경우는 이미 B+Tree에 해당 key가 존재하는 경우만으로 두었다. 즉, 기본적으로 `db_insert()` 에서 `db_find()`로 key를 찾았다면 1을 return해서 전체 operation을 종료시켰고, 아니라면 나머지 함수들이 모두 동작한 후 0을 return하는 방식으로 구현했다.

###  Delete의 구현<br>
insert와 달리 delete는 기존 논리와 많이 달라졌다. Delayed Merge의 자세한 동작은 아래에서 설명할 테니, 여기서는 그 이외의 변경점만 다루겠다.<br>
우선 난 `get_neighbor_index()` 함수를 `get_my_index()`로 바꾸었다. leftmost child number가 배열 밖에 있기 때문에 기존 `get_neighbor_index()`로는 내가 오른쪽 끝인지 아닌지 확인하는데 추가적인 연산이 필요했다. (0번 child page가 이웃인 경우는 leftmost_child이거나, 1번 child page인 경우 두가지이므로) 아예 이를 제거하기 위해 현재 page의 index를 구하고 그 이웃은 -1을 하는 방식으로 구현했기에 기존 코드와 달라지기 시작한다.<br>
그리고 난 `k_prime_index`와 `k_prime`을 굳이 `redistribute_nodes()`와 `coalesce_nodes()`에 인자로 보내지 않았다. merge와 redistribute의 방향이 경우에 따라 다를 수 있고, `neighbor_index`와 `my_index` 를 보내기만 하면 굳이 `k_prime`을 구할 필요가 없기 때문이다. 상황에 따라서 앞에 언급한 두 index 중 하나를 사용해서 parent page의 key를 찾아내면 그것을 `k_prime`으로 간주할 수 있다.
***
##  Delayed Merge의 동작<br>
기본 아이디어는 다음과 같았다.<br>
"key가 하나가 남을 때까지 무조건 redistribute만 하고, 이게 불가능할 때만 merge를 하자!"<br>
그럼 `delete_entry()`에서부터 약간의 변화가 필요했다. 우선 `min_keys`의 값을 order/2가 아니라 1로 잡아야 했다. key가 하나라도 있으면 해당 page를 그대로 유지해야 하기 때문이다. 그리고 만약 key가 모두 없어진다면, 즉 page가 빈다면 이웃 page를 읽어와서, 이웃 page의 key 갯수가 2 이상일 경우 `redistribute_nodes()`를, 이웃 page의 key도 1개밖에 없어서 재분배가 불가능하다면 `coalesce_nodes()`를 호출했다. 각 함수의 동작은 다음과 같다.
*  `redistribute_nodes()`<br>
두가지 경우로 나뉠 수 있다.<br>
첫번째 : 현재 page가 왼쪽 끝일 때, 왼쪽 이웃이 없으므로 오른쪽 이웃의 왼쪽 끝 key를 가져온다.
두번째 : 현재 page가 왼쪽 끝이 아니라면 당연히 왼쪽 이웃이 있으므로 여기에서 오른쪽 끝 key를 가져온다.
*  `coalesce_nodes()`<br>
역시 두가지 경우로 나뉠 수 있다.<br>
첫번째 : 현재 page가 왼쪽 끝일 때, 오른쪽 이웃의 key와 자식을 모두 현재 page로 옮기고, 부모 page에서 이웃 page와 묶여있던 key를 지운다.
두번째 : 현재 page가 왼쪽 끝이 아닐때, 왼쪽 이웃으로 현재 페이지의 남은 자식을 옮기고(internal page라면 leftmost_child, leaf라면 동작 없음), 현재 page와 묵여있던 key를 부모 page에서 지운다.