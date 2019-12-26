# **Project 2 Report - In Memory B+Tree Code Analysis** <br>
2018008395 박정호<br><br>

***
## B+Tree 기본 구조의 이해<br>
일단 주어진 코드의 record는 다음과 같이 정의되어 있다.<br>
```cpp
typedef struct record {
    int value;
} Record;
```
<br>
하지만, 이번 과제에서는 이 record를 다음과 같이 바꿔야 한다.<br>

```cpp
typedef struct record {
    long long key;//long long type을 쓴 이유는 과제 명세에서 record의 key가 8바이트를 가지기 때문이다.
    char value[120];
} record;
```
<br><br>
이제 실제로 B+Tree를 만드는 node의 구조를 이해해보자. 우선 주어진 코드는 다음과 같다.<br>

```cpp
typedef struct node {
    void ** pointers;
    int * keys;
    struct node * parent;
    bool is_leaf;
    int num_keys;
    struct node * next; // Used for queue.
} node;
```
<br>
주어진 코드에 적힌 주석에 따르면, 이 node로 B+트리를 구성하지만, Internal node이냐 Leaf node이냐에 따라 field의 의미가 달라진다고 한다. 각각의 field의 의미를 알아보자.<br>

*  `void ** pointers;`<br>
leaf에서는 동일 index의 key값에 해당하는 record의 포인터를 갖는다. <br>
internal에서는 0번에는 0번 key보다 작은 key가 모인 node*값을 갖고, 1번부터는 i-1번 key보다 크거나 같은 key가 모인 node* 값을 갖는다.

*  `int * key;`<br>
leaf에서는 해당 node에 저장된 record의 key값을 갖는다. key의 index 'i'는 pointers의 index 'i'에 대응된다.<br>
internal에서는 child를 나누는 기준이 된다. key의 index 'i'는 pointers의 index 'i+1'에 대응된다. 

*  `struct node * parent;`<br>
B+Tree에서는 insert혹은 delete등 data의 modify가 발생하면 그 영향이 최악의 경우 root까지 propagate되기 때문에(merge, split), 해당 node의 부모 node를 저장할 필요가 있다.

*  `bool is_leaf;`<br>
같은 node 정의지만 node가 internal이냐 leaf이냐에 따라 field의 의미가 달라지기 때문에 이 변수로 해당 node가 leaf인지 internal인지 구분한다.

*  `int num_keys;`<br>
말 그대로 해당 node에 저장된 key의 개수이다.

*  `struct node * next; //Used for queue`<br>
이 값은 internal node에서는 사용되지 않는다(적어도 이 코드에서는 그렇다.) tree의 모든 값을 출력하려 할 때, inorder traversal을 하면 internal node의 방문이 많이 필요하므로, 이를 최소화하기 위해, 내 다음 leaf는 누구인지 포인터로 표시해 놓는다. 맨 끝 node일 경우 next는 NULL을 갖는다.

***
## Insertion<br>
기본적으로 B+Tree의 insert의 흐름은 다음과 같은 경우로 나눠져서 진행되었다.

*  이미 insert하려는 key가 있는 경우 : 아무 동작 없이 root를 return한다.
*  해당 트리에 처음 insert하는 경우 : `start_new_tree()`를 사용한다.
*  key가 들어갈 leaf node가 아직 빈 자리가 남은 경우 : `insert_into_leaf()`를 사용한다.
*  key가 들어갈 leaf node가 이미 꽉 찬 경우 : `insert_into_leaf_after_splitting()`을 사용한다.

<br>각 상황에 사용되는 함수에 대한 설명은 다음과 같다.

*  `start_new_tree()`<br>
새 노드 root를 `make_leaf()`를 사용해서 만들고, 여기에 주어진 key와 record를 가지도록 한 다음 root를 return한다.
*  `insert_into_leaf()`<br>
insertion sort와 비슷한 과정으로 새로운 key가 들어갈 자리를 마련한 다음, 주어진 key와 record를 가지도록 한다.
*  `insert_into_leaf_after_splitting()`<br>
temp_pointers와 temp_keys를 만들어서 새로운 key와 record가 들어가서 정렬된 상황을 먼저 만들어 둔다. 그 다음, 새로운 leaf를 만들어서 기존 leaf와 새로운 leaf에 절반씩 나눠서 temp배열들의 정보를 넣는다. temp 배열을 free한 다음, 새로운 leaf를 leaf 간의 linked_list에 추가한다. split으로 인해 parent에도 새로운 key가 insert되어야 하기 때문에, 새로운 leaf의 첫번째 key를 인자로 `insert_into_parent()`를 실행한다.
*  `insert_into_parent()`<br>
총 3가지 경우를 나누어서 각각 에 알맞은 함수를 호출한다.<br>
첫번째, split으로 인해 새로운 root가 생성될 경우 `insert_into_new_root()`<br>
두번째, 이미 parent가 있고, 이 parent에 남은 자리가 있을 경우 `insert_into_node()`<br>
세번째, 이미 parent가 있지만, 이 parent에 남은 자리가 없어 또다시 split이 필요한 경우 `insert_into_node_after_splitting()`
*  `insert_into_new_root()`<br>
새로운 node를 만들고, 이  node에 split되어 올라온 key를 넣는다. 그 이후, split된 두개의 node를 각각 child로 갖게 해서, 새로운 root를 return 한다.
*  `insert_into_node()`<br>
나누어진 child 중 left의 index를 전달받는다. left index 이후의 child와 key를 모두 한칸씩 밀어버리고, 빈 자리에 전달받은 key와 right child를 추가한다.
*  `insert_into_node_after_splitting()`<br>
위의 `insert_into_leaf_after_splitting()`과 유사한 함수이다. 단, 이번에는 `pointers`에 저장되는 것이 record가 아니라 node이므로, 나누어진 child들의 parent까지 수정하는 과정을 거친다. 그리고, split의 과정에서 parent로 올라가야 할 key를 인자로, 다시`insert_into_parent()`를 호출한다. 이로 인해, split의 영향이 root까지 propagate될 수 있다.

***
## Deletion<br>
주어진 코드에서 B+Tree에서의 Delete는 크게 두 파트로 나뉘어 있었다. 하나는 Data entry 단위로 delete하는 부분이었고, 다른 하나는 node단위로 delete하는 destructor 부분이었다. 우선 Data entry 단위 delete부터 살펴보겠다.<br>
`delete()`는 단순히 지워야 할 key 값이 존재하는지 살펴보고, 있다면 해당 값을 인수로 `delete_entry()`를 호출하는 함수였다. 좀 더 자세한 경우의 수는 `delete_entry()`를 살펴보면서 알아보자.<br>
`delete_entry()`에서는 다음과 같이 경우를 나누어서 진행되었다.<br>

*  delete의 대상이 된 node가 root일 때 : `adjust_root()`를 호출한다.
*  delete된 후에도, node가 가진 key의 갯수가 order/2보다 많을 때 : 추가 동작 없이 root를 return한다.
*  delete된 후에 node가 가진 key의 갯수가 order/2보다 적어졌을 때 : 이웃된 node에서 key를 받을 수 있다면 `redistribute_nodes()`를, 불가능하다면 `coalesce()`를 호출한다.

<br>각 상황에 사용되는 함수에 대한 설명은 다음과 같다.
*  `remove_entry_from_node()`<br>
지워야 할 key값의 index를 찾고, 이 index 바로 다음부터 한칸씩 앞으로 덮어쓰는 것으로 key 값의 삭제를 구현한다.
*  `adjust_root()`<br>
세가지 경우를 나눠서 생각한다.<br>
첫번째, delete를 실행해도 root가 비어있지 않을 때, 아무 동작도 하지 않고 return한다.<br>
두번째, delete를 실행하는 것으로 root가 비었고, 남은 node가 없을 때, 트리가 비었다고 생각해도 무방하므로 NULL을 return한다.<br>
세번째, delete를 실행하는 것으로 root가 비었지만, 그 아래에 자식이 존재할 때, 첫번째 자식을 root로 설정한다.<br>
*  `redistribute_nodes()`<br>
두가지 경우를 나눠서 생각한다.<br>
첫번째, redistribute를 할 node가 왼쪽 이웃이 있을 때, 왼쪽 이웃 node의 가장 오른쪽의 값을 현재 node의 가장 왼쪽으로 옮긴다.<br>
두번째, redistribute를 할 node가 왼쪽 끝이라 왼쪽 이웃이 없을 때, 오른쪽 이웃 node의 가장 왼쪽의 값을 현재 node의 가장 오른쪽으로 옮긴다.<br>
*  `coalesce()`<br>
node n의 key와 pointer를 모두 neighbor로 옮긴다. 이 과정의 보편성을 위해서 이웃이 오른쪽에 있을 경우에는 이웃과 n을 swap한 후 앞의 과정을 실행한다.

***
## Disk 기반 B+Tree 구현을 위한 Naive Idea<br>
### B+Tree node 형식 개편<br>
우선 B+Tree의 node 형식을 재정의해야 할 것이다. 기존에는 node 구조체 정의를 internal과 leaf에 모두 사용하고 있었기 때문에 과제 명세와는 맞지 않는다. Disk 기반 B+Tree의 node는 page를 의미하고, 우리는 트리를 구성하는 internal page와 leaf page, 그리고 DB에 대한 metadata를 저장하는 header page를 정의해야 한다.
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
*  page header<br>

```cpp
typedef struct{
    pagenum_t parent_page_no;//(parent page의 offset)/4096
    int is_leaf;//leaf page인지 아닌지
    int num_keys;//page에 담긴 key의 갯수
    char reserved[104];//페이지 header의 용량은 120byte가 되어야 하기 때문에, char 배열로 용량을 채운다.
                       //원래 페이지 header의 용량은 128byte이지만, 8바이트가 leaf에서는 right sibling page no, internal에서는 one more page no로 사용되므로, 120바이트만 사용하게 하고, 나머지는 page의 정의에서 사용하도록 한다.
}Page_Header;
```

*  page(leaf/internal)<br>
먼저 internal page에서 각 간선의 역할을 하게 될 Branch_Factor를 정의하자.<br>

```cpp
typedef struct{
    int64_t key;//page를 나누는 기준이 되는 key 값
    pagenum_t child_no;//(자식 page의 offset)/4096
}Branch_Factor;
```

이제 Page_Header, Branch_Factor가 모두 정의되었으니 보편적인 Page의 정의가 가능하다. 이 Page는 internal page로도, leaf page로도 기능할 수 있다.<br>원래는 leaf page와 internal page의 정의를 따로 해야 한다고 생각했으나, 나중에 delete로 page가 free page가 되고, 후에 insert로 인해 다시 그 free page를 사용해야 할 때, 정의가 나눠져 있다면 문제가 생길 수 있다고 생각했다. 같은 형식으로 만드는 것이 split과 merge로 인해 free page를 활용할 때 ,free page의 보편성을 보장받을 수 있게 된다. 또한, 주어진 B+Tree 코드를 최대한 활용하는데에도, 같은 형식으로 만드는 쪽이 훨씬 간단할 것이라 생각한다.<br>

```cpp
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

*  free page<br>
처음에는 free page의 정의도 만들어야 한다고 생각했다. 하지만, 이후에 생각을 바꾸어서, 위에서 정의한 Page의 형식을 그대로 이용하기로 했다. 우선, Page_Header의 field 중, leaf인지 아닌지를 판단하는 `is_leaf`의 형식이 bool이 아닌 int인 것을 이용해서, 1일 경우, leaf, 0일 경우 internal, -1일 경우 free로 생각하기로 한다. 그렇게 되면 나중에 page가 사라질 때도 별도의 지우는 동작 없이, `header`의 `is_leaf`만 -1로 바꿔주면 된다. 또한 free page list의 구현은 `header`의 `parent_page_no`를 각 free page를 있는 `next_free_page_no`로 활용하도록 하면 될 것이라 생각한다. 
<br>

### File Manager API 의 동작 구상<br>
*  `int open_table(char* pathname)`<br>
우선 인자로 넘겨받은 `pathname`을 이용해서 파일을 연다. 입출력 모두 가능하게 열 것이기 때문에, 만약 해당하는 파일이 없다면 빈 파일 하나가 만들어질 것이다. 그리고 header page를 읽어온다. 만약 빈 파일이라 읽어오지 못했다면 header page하나를 만들어서 (`free_page_no` = 0, `root_page_no` = 0, `number_of_pages` = 1) 파일에 출력한다. 이 함수로 연 파일은 전역변수로 만들어진 포인터에 저장하기로 한다.
*  `pagenum_t file_alloc_page()`<br>
header page에서 `free_page_no`*4096번 byte부터 4096 byte만큼을 사용하는 page로 만든다. 이때, 기존 `free_page_no`에 저장된 `next_free_page_no`를 미리 header page의 `free_page_no`에 저장해서, 다음 `file_alloc_page()`에 대비한다. 또한, header page의 `number_of_pages`를 1 늘린다.
*  `void file_free_page(pagenum_t pagenum)`<br>
인자로 넘겨받은 `pagenum`에 해당하는 page를 free page list에 추가한다. 우선 `parent_page_no`에 header page의 `next_free_pate_no`의 값을 넣고, header page의 `next_free_page_no`에는 `pagenum`의 값을 넣는다. 이후, header page의 `number_of_pages`의 값을 1 줄인다. 이렇게 구현하면 가장 마지막으로 추가된 free page가 가장 먼저 사용되는 stack의 구조를 갖게 되고, 또한, free page를 추가할 때 O(c)의 상수 시간만으로 동작을 끝낼 수 있다.
*  `void file_read_page(pagenum_t pagenum, page_t* dest)`<br>
page의 내용을 수정하기 위해서는 page의 id에 해당하는 실제 내용물을 일시적으로 memory에 올려야 할 것이다. 이 함수는 인자로 넘겨받은 `pagenum`*4096 번 byte부터, 4096byte를 읽어와서 `dest`에 저장한다. 이렇게 하면, B+Tree API 에서 직접 page의 내용을 참조해서 layer violation이 발생하는 것을 방지할 수 있다.
*  `void file_write_page(pagenum_t pagenum, const page_t* src)`<br>
위의 `file_read_page()`를 이용해 page를 읽어오고, insertion 이나 deletion으로 인해 page의 내용이 변화하면 이를 실제 database 파일에도 반영해야 한다. 이 함수는 그 상황을 위한 함수이다. file에 출력하는 함수이기에 `src`의 내용이 변하지는 않을 것이므로 const specifier를 붙이는 것이 좋고, `pagenum`*4096 byte부터 4096 byte만큼 src의 내용을 database 파일에 출력한다.

### B+Tree API의 동작 구상<br>
기본적으로는 제공된 In Memory B+Tree와 유사하게 코드를 짤 것이다. 단, 트리가 memory에 있지 않고, Disk 위에 있다는 것과, page 단위로 읽어올 것이라는 것을 감안해서, page의 내용에 접근할 때마다 위의 File Manager API를 사용해서 메모리를 가져오도록 할 것이다. modification이 발생할 때마다`file_read_page()`로 page를 읽어오고, insert/delete의 동작을 수행하고, 변경 결과를 `file_write_page()`로 파일에 반영하는 것으로 layer structure를 깨트리지 않고, memory에 데이터가 올라가는 것을 최소화할 수 있을 것이라 생각한다.

### Delayed Merge에 대한 구상<br>
기존 코드대로 Merge를 사용하게 된다면, 최악의 경우, Merge와 Split이 계속 반복될 수도 있다. 따라서 우리는 Delayed Merge라는 아이디어를 통해 이 문제를 해결하려 한다. 기본적으로는 Merge를 최대한 막는 방향으로 진행되며, 이는 `redistribute_nodes()`의 조건을 이웃 page의 key 갯수가 order/2 이상이 아닌, 2이상일 때, 그리고 deletion이 적용된 page의 key 갯수가 0이 되었을 때 동작하도록 하면 될 것이다. 최대한 현재 page수를 유지하는 편이 구현하기도 편하며, 이후의 insertion에 대해서도 유연하게 대처할 수 있기 때문이다. 그리고, 이웃 page의 key 갯수가 1개라서 `redistribute_nodes()`를 호출하는 것이 의미가 없을 경우, 이때 `coalesce()`를 사용하는 것으로(사실상 단순히 page를 삭제하는 동작이 될 뿐이지만 말이다.) Delayed Merge를 구현한다.