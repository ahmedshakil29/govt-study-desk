# Tree Data Structure --- Exam-Oriented Chapter Notes

> **Target exams:** BCS, Bangladesh Bank, Assistant Programmer,
> Assistant Network Engineer, Assistant Maintenance Engineer এবং অন্যান্য
> CSE/IT নিয়োগ পরীক্ষা\
> **Level:** Beginner to Exam Preparation

------------------------------------------------------------------------

## 1. Topic Introduction

### Tree কী?

**Definition (English):** A Tree is a non-linear hierarchical data
structure consisting of a finite set of nodes connected by edges, with
one node designated as the root and no cycles.

**বাংলায় ব্যাখ্যা:** Tree হলো একটি **Non-linear, hierarchical data
structure**, যেখানে Data-গুলো Node আকারে সাজানো থাকে এবং Edge-এর মাধ্যমে
একে অপরের সঙ্গে যুক্ত থাকে। সাধারণত একটি Root Node থাকে। Tree-তে কোনো cycle
থাকে না।

বাস্তব উদাহরণ: - Computer-এর folder ও subfolder structure - Organization
chart - HTML Document Object Model (DOM) - Database indexing structure

### Tree-এর সাধারণ চিত্র

``` text
              A                 <- Root
            /   \
           B     C               <- Children of A
          / \     \
         D   E     F              <- Leaf nodes: D, E, F
```

এখানে: - A হলো Root Node। - A-এর Child হলো B ও C। - B-এর Child হলো D ও
E। - D, E ও F হলো Leaf Node।

------------------------------------------------------------------------

## 2. Important Definitions

  -----------------------------------------------------------------------
  Term                    English Definition      বাংলা ব্যাখ্যা
  ----------------------- ----------------------- -----------------------
  Node                    An individual element   Tree-এর প্রতিটি উপাদান।
                          in a tree.              

  Root                    The topmost node of a   Tree-এর সর্বোচ্চ Node; এর
                          tree.                   কোনো Parent নেই।

  Edge                    A connection between    দুটি Node-এর সংযোগ।
                          two nodes.              

  Parent                  A node that has one or  যে Node-এর অধীনে অন্য
                          more child nodes.       Node থাকে।

  Child                   A node directly         কোনো Node-এর সরাসরি
                          connected below another অধীনস্থ Node।
                          node.                   

  Sibling                 Nodes having the same   একই Parent-এর
                          parent.                 Child-গুলো।

  Leaf / External Node    A node with no          যে Node-এর কোনো Child
                          children.               নেই।

  Internal Node           A node having at least  যে Node-এর অন্তত একটি
                          one child.              Child আছে।

  Degree of a Node        The number of children  কোনো Node-এর Child-এর
                          of that node.           সংখ্যা।

  Degree of a Tree        The maximum degree of   Tree-এর কোনো Node-এর
                          any node in the tree.   সর্বোচ্চ Degree।

  Ancestor                Any node on the path    নির্দিষ্ট Node-এর উপরের
                          from the root to a      পূর্ববর্তী Node-গুলো।
                          given node, excluding   
                          the node itself.        

  Descendant              Any node in the subtree নির্দিষ্ট Node-এর অধীনস্থ
                          rooted at a given node, Node-গুলো।
                          excluding that node     
                          itself.                 

  Path                    A sequence of connected সংযুক্ত Node-গুলোর
                          nodes.                  ধারাবাহিক পথ।

  Subtree                 A tree formed by a node কোনো Node ও তার
                          and its descendants.    Descendant-দের নিয়ে
                                                  গঠিত Tree।

  Depth                   Number of edges from    Root থেকে নির্দিষ্ট Node
                          the root to a node.     পর্যন্ত Edge-এর সংখ্যা।

  Height of a Node        Number of edges on the  Node থেকে সবচেয়ে দূরের
                          longest downward path   Leaf পর্যন্ত সর্বোচ্চ Edge
                          from that node to a     সংখ্যা।
                          leaf.                   

  Height of a Tree        Height of its root.     Root-এর Height।
  -----------------------------------------------------------------------

**মনে রাখবে:** Root-এর Depth = 0। একটি single-node tree-এর Height = 0,
যদি Height Edge-এর সংখ্যা দিয়ে মাপা হয়। কিছু বইতে Level/Height গণনার
convention আলাদা হতে পারে; প্রশ্নে ব্যবহৃত convention খেয়াল করবে।

------------------------------------------------------------------------

## 3. Core Concepts & Properties

### 3.1 Tree-এর মৌলিক বৈশিষ্ট্য

1.  একটি non-empty Tree-তে ঠিক **একটি Root** থাকে।
2.  Root ছাড়া প্রতিটি Node-এর ঠিক **একটি Parent** থাকে।
3.  Root থেকে যেকোনো Node-এ যাওয়ার **একটি unique path** থাকে।
4.  Tree-তে কোনো **Cycle** থাকে না।
5.  Nটি Node-সহ একটি Tree-তে Edge-এর সংখ্যা **N − 1**।
6.  Tree connected এবং acyclic graph-এর একটি বিশেষ রূপ।

### 3.2 Tree বনাম Graph

  -----------------------------------------------------------------------
  বিষয়                    Tree                    General Graph
  ----------------------- ----------------------- -----------------------
  Structure               Hierarchical            General network
                                                  structure

  Cycle                   থাকে না                 থাকতে পারে

  Connectedness           Non-empty tree          Connected বা
                          connected               disconnected হতে পারে

  N nodes-এর Edge         N − 1                   নির্দিষ্ট নয়

  Path                    যেকোনো দুই Node-এর মধ্যে  একাধিক path বা কোনো
                          unique path             path নাও থাকতে পারে
  -----------------------------------------------------------------------

### 3.3 Degree

কোনো Node-এর Degree = ঐ Node-এর সরাসরি Child-এর সংখ্যা।

``` text
       A
     / | \
    B  C  D
```

এখানে A-এর Degree = 3; B, C ও D-এর Degree = 0।

Tree-এর Degree = সব Node-এর Degree-এর মধ্যে সর্বোচ্চ মান। উপরের উদাহরণে
Tree-এর Degree = 3।

------------------------------------------------------------------------

## 4. Types / Classifications of Tree

### 4.1 General Tree

**Definition:** A tree in which a node can have any number of children.

একটি Node-এর Child-এর সংখ্যা নির্দিষ্টভাবে ২-এ সীমাবদ্ধ নয়।

``` text
          A
       /  |  \
      B   C   D
         / \
        E   F
```

### 4.2 Binary Tree

**Definition:** A tree in which each node has at most two children,
called the left child and right child.

Binary Tree-তে প্রতিটি Node-এর সর্বোচ্চ ২টি Child থাকতে পারে: - Left
Child - Right Child

**সতর্কতা:** Binary Tree-তে ২টি Child থাকা বাধ্যতামূলক নয়; ০, ১ বা ২টি
Child থাকতে পারে।

### 4.3 Full Binary Tree (Strict / Proper Binary Tree)

প্রতিটি Node-এর Child সংখ্যা হয় **০ অথবা ২**। অর্থাৎ কোনো Node-এর ঠিক একটি
Child থাকতে পারে না।

``` text
          A
         / \
        B   C
           / \
          D   E
```

যদি Full Binary Tree-তে Internal Node সংখ্যা I হয়, তবে Leaf Node সংখ্যা:

\[ L = I + 1 \]

এবং মোট Node:

\[ N = 2I + 1 \]

### 4.4 Complete Binary Tree

**Definition:** A binary tree in which every level is completely filled
except possibly the last, and the last level is filled from left to
right.

অর্থাৎ শেষ Level ছাড়া বাকি সব Level পূর্ণ থাকবে। শেষ Level-এর Node-গুলো বাম
দিক থেকে ধারাবাহিকভাবে বসবে; মাঝখানে ফাঁকা রেখে ডানদিকে Node বসানো যাবে
না।

**ব্যবহার:** Binary Heap সাধারণত Complete Binary Tree হিসেবে implement
করা হয়।

### 4.5 Perfect Binary Tree

যে Binary Tree-তে: - প্রতিটি Internal Node-এর ঠিক ২টি Child থাকে। - সব
Leaf একই Level-এ থাকে।

Height h (Root-এর Height 0) হলে:

\[ N = 2\^{h+1} - 1 \]

\[ L = 2\^h \]

### 4.6 Balanced Binary Tree

যে Binary Tree-তে সাধারণত Left ও Right subtree-এর Height-এর পার্থক্য সীমিত
থাকে, যাতে Tree অতিরিক্ত একদিকে লম্বা হয়ে না যায়।

**গুরুত্বপূর্ণ:** "Balanced Tree" একটি সাধারণ ধারণা; বিভিন্ন Balanced Tree-এর
balance condition আলাদা। AVL Tree-এর নির্দিষ্ট condition আছে।

### 4.7 Binary Search Tree (BST)

**Definition:** A Binary Search Tree is a binary tree in which keys in
the left subtree are smaller than the node's key and keys in the right
subtree are greater than the node's key, recursively.

সাধারণ BST নিয়ম: - Left subtree-এর সব Key \< Node-এর Key - Right
subtree-এর সব Key \> Node-এর Key - Left ও Right subtree নিজেরাও BST

উদাহরণ:

``` text
          50
         /  \
       30    70
      / \    / \
    20  40  60  80
```

**গুরুত্বপূর্ণ:** Duplicate key কীভাবে রাখা হবে, তা BST implementation-এর
policy-এর ওপর নির্ভর করে। উপরের নিয়মে duplicate key নেই।

BST-এর **Inorder Traversal** করলে ascending sorted order পাওয়া যায়
(উপরের standard ordering ধরে)।

### 4.8 AVL Tree

**Definition:** An AVL tree is a self-balancing Binary Search Tree in
which the height difference between the left and right subtrees of every
node is at most one.

প্রতিটি Node-এর Balance Factor:

\[ BF = Height(Left Subtree) - Height(Right Subtree) \]

AVL Tree-তে প্রতিটি Node-এর BF হতে পারে:

\[ BF `\in `{=tex}{-1, 0, +1} \]

Balance বজায় রাখতে Rotation করা হয়: - LL Case → Right Rotation - RR Case
→ Left Rotation - LR Case → Left Rotation, তারপর Right Rotation - RL
Case → Right Rotation, তারপর Left Rotation

### 4.9 Heap

Heap হলো একটি **Complete Binary Tree**, যেখানে Parent ও Child-এর মধ্যে
নির্দিষ্ট ordering property বজায় থাকে।

**Max Heap:** Parent-এর Key তার Child-দের Key-এর সমান বা বড়।

\[ Parent `\geq `{=tex}Children \]

**Min Heap:** Parent-এর Key তার Child-দের Key-এর সমান বা ছোট।

\[ Parent `\leq `{=tex}Children \]

**মনে রাখবে:** Heap পুরোপুরি Sorted Tree নয়। শুধু Parent-Child heap property
বজায় থাকে।

### 4.10 B-Tree

B-Tree হলো একটি height-balanced multiway search tree। একটি Node-এ একাধিক
Key এবং একাধিক Child থাকতে পারে।

ব্যবহার: - Database indexing - File system indexing - Disk-based storage
structure

**সতর্কতা:** B-Tree এবং Binary Search Tree এক নয়। B-Tree-এর একটি Node-এ
একাধিক Key থাকতে পারে।

### 4.11 Trie (Prefix Tree)

Trie হলো String বা Prefix সংরক্ষণ ও অনুসন্ধানের জন্য ব্যবহৃত Tree structure।
সাধারণত প্রতিটি Edge একটি character নির্দেশ করে।

ব্যবহার: - Dictionary - Autocomplete - Spell checking - Prefix search

------------------------------------------------------------------------

## 5. Important Conditions, Rules & Properties

### 5.1 Binary Tree-এর Maximum Node

Root-এর Level = 0 ধরলে, Level L-এ সর্বোচ্চ Node:

\[ N_L = 2\^L \]

Height h হলে সর্বোচ্চ মোট Node:

\[ N\_{max} = 2\^{h+1} - 1 \]

### 5.2 Binary Tree-এর Minimum Height

Nটি Node-কে সর্বোচ্চ ঘনভাবে সাজালে Minimum Height:

\[ h\_{min} = `\lceil `{=tex}`\log`{=tex}\_2(N+1) `\rceil `{=tex}- 1 \]

এখানে Height Edge দিয়ে গণনা করা হয়েছে এবং Root-এর Height 0।

### 5.3 Binary Tree-এর Maximum Height

Nটি Node একটি সরল রেখার মতো সাজানো থাকলে:

\[ h\_{max} = N - 1 \]

### 5.4 Full Binary Tree-এর Properties

যদি I = Internal Node, L = Leaf Node এবং N = Total Node হয়:

\[ L = I + 1 \]

\[ N = 2I + 1 = 2L - 1 \]

### 5.5 Any Tree-এর Edge

Nটি Node-সহ যেকোনো Tree-তে:

\[ E = N - 1 \]

### 5.6 Binary Tree-এর Null Child Links

Nটি Node-সহ Linked Binary Tree-তে মোট Child pointer slot = 2N। এর মধ্যে N
− 1টি slot Edge দিয়ে ব্যবহৃত হয়। তাই Null pointer slot:

\[ Null Links = 2N - (N-1) = N+1 \]

------------------------------------------------------------------------

## 6. Tree Traversal Algorithms

Traversal হলো Tree-এর Node-গুলো নির্দিষ্ট নিয়মে একবার করে Visit করার পদ্ধতি।

### 6.1 Depth First Search (DFS)

DFS-এ একটি Branch ধরে যতদূর সম্ভব যাওয়া হয়, তারপর Backtrack করা হয়। Binary
Tree-তে তিনটি প্রচলিত DFS Traversal:

#### A. Preorder (Root → Left → Right)

``` text
PREORDER(node):
    if node is not NULL:
        visit(node)
        PREORDER(node.left)
        PREORDER(node.right)
```

#### B. Inorder (Left → Root → Right)

``` text
INORDER(node):
    if node is not NULL:
        INORDER(node.left)
        visit(node)
        INORDER(node.right)
```

#### C. Postorder (Left → Right → Root)

``` text
POSTORDER(node):
    if node is not NULL:
        POSTORDER(node.left)
        POSTORDER(node.right)
        visit(node)
```

### 6.2 Breadth First Search (BFS) / Level Order

BFS Level অনুযায়ী Node Visit করে। সাধারণত Queue ব্যবহার করা হয়।

``` text
LEVEL_ORDER(root):
    if root is NULL:
        return

    create an empty queue Q
    enqueue(Q, root)

    while Q is not empty:
        node = dequeue(Q)
        visit(node)

        if node.left is not NULL:
            enqueue(Q, node.left)

        if node.right is not NULL:
            enqueue(Q, node.right)
```

### 6.3 DFS বনাম BFS

  -----------------------------------------------------------------------
  বিষয়                    DFS                     BFS
  ----------------------- ----------------------- -----------------------
  Full Form               Depth First Search      Breadth First Search

  পদ্ধতি                   গভীরভাবে অনুসন্ধান        Level by Level অনুসন্ধান

  সাধারণ Data Structure   Stack / Recursion       Queue

  Binary Tree Traversal   Preorder, Inorder,      Level Order
                          Postorder               

  ব্যবহার                  Path exploration,       Level traversal,
                          traversal               unweighted shortest
                                                  path
  -----------------------------------------------------------------------

**Exam Trap:** BFS-এর জন্য Queue এবং iterative DFS-এর জন্য Stack ব্যবহৃত হয়।
Recursive DFS-এ Function Call Stack ব্যবহৃত হয়।

------------------------------------------------------------------------

## 7. Step-by-Step Traversal Example

নিচের Tree বিবেচনা করো:

``` text
              A
            /   \
           B     C
          / \   / \
         D   E F   G
```

### 7.1 Preorder

Rule: Root → Left → Right

ধাপ: 1. A Visit 2. A-এর Left subtree: B, D, E 3. A-এর Right subtree: C,
F, G

**Output:** `A B D E C F G`

### 7.2 Inorder

Rule: Left → Root → Right

ধাপ: 1. A-এর Left subtree: D, B, E 2. A Visit 3. A-এর Right subtree: F,
C, G

**Output:** `D B E A F C G`

### 7.3 Postorder

Rule: Left → Right → Root

ধাপ: 1. A-এর Left subtree: D, E, B 2. A-এর Right subtree: F, G, C 3. A
Visit

**Output:** `D E B F G C A`

### 7.4 Level Order

Level অনুযায়ী বাম থেকে ডানে Visit:

**Output:** `A B C D E F G`

### 7.5 এক নজরে Traversal

  Traversal     Output
  ------------- ---------------
  Preorder      A B D E C F G
  Inorder       D B E A F C G
  Postorder     D E B F G C A
  Level Order   A B C D E F G

------------------------------------------------------------------------

## 8. Binary Tree Array Representation

Complete Binary Tree-কে Array-তে রাখা সুবিধাজনক।

**0-based indexing** ব্যবহার করলে কোনো Node-এর index i হলে:

  সম্পর্ক         Array Index
  ------------- ----------------------
  Parent        `floor((i - 1) / 2)`
  Left Child    `2i + 1`
  Right Child   `2i + 2`

**1-based indexing** ব্যবহার করলে:

  সম্পর্ক         Array Index
  ------------- ----------------
  Parent        `floor(i / 2)`
  Left Child    `2i`
  Right Child   `2i + 1`

**Exam Trap:** 0-based ও 1-based indexing-এর formula এক নয়। প্রশ্নে কোন
indexing ব্যবহার করা হয়েছে, তা আগে দেখবে।

------------------------------------------------------------------------

## 9. BST Operations & Complexity

BST-তে Search, Insert ও Delete করার সময় প্রতিটি ধাপে Key-এর সঙ্গে তুলনা করে
Left বা Right subtree-তে যাওয়া হয়।

### 9.1 Search

উদাহরণ: উপরের BST-তে 60 খুঁজতে হবে।

``` text
          50
         /  \
       30    70
            /
           60
```

ধাপ: 1. 60 \> 50, তাই Right-এ যাও। 2. 60 \< 70, তাই Left-এ যাও। 3. 60
পাওয়া গেছে।

### 9.2 Insert

নতুন Key-কে BST ordering rule মেনে উপযুক্ত Leaf position-এ যুক্ত করা হয়।

### 9.3 Delete

BST-তে Node Delete করার তিনটি সাধারণ Case:

1.  **Leaf Node:** সরাসরি Delete করা যায়।
2.  **One Child:** Node-কে তার Child দিয়ে Replace করা হয়।
3.  **Two Children:** সাধারণত Inorder Successor (Right subtree-এর
    minimum) অথবা Inorder Predecessor (Left subtree-এর maximum) দিয়ে
    Replace করা হয়; এরপর সেই successor/predecessor-এর পুরোনো অবস্থান থেকে
    Node Delete করা হয়।

### 9.4 Time Complexity

  Operation     Average (Balanced-like BST)   Worst Case (Skewed BST)
  ----------- ----------------------------- -------------------------
  Search                           O(log N)                      O(N)
  Insert                           O(log N)                      O(N)
  Delete                           O(log N)                      O(N)

**গুরুত্বপূর্ণ:** সাধারণ BST সবসময় balanced থাকে না। Sorted data একের পর এক
Insert করলে Tree skewed হতে পারে। AVL-এর মতো Self-balancing BST Height
O(log N) রাখে।

------------------------------------------------------------------------

## 10. Tree Types Comparison

  -----------------------------------------------------------------------
  Type                    প্রধান বৈশিষ্ট্য           সাধারণ ব্যবহার
  ----------------------- ----------------------- -----------------------
  General Tree            যেকোনো সংখ্যক Child      File hierarchy

  Binary Tree             সর্বোচ্চ ২টি Child        General binary
                                                  structure

  Full Binary Tree        প্রতিটি Node-এর ০ বা ২   Theoretical properties
                          Child                   

  Complete Binary Tree    শেষ Level ছাড়া পূর্ণ; শেষ Heap
                          Level বাম থেকে পূরণ      

  Perfect Binary Tree     সব Internal Node-এর ২   Mathematical model
                          Child; সব Leaf একই      
                          Level                   

  BST                     Left ছোট, Right বড়      Searching

  AVL Tree                Height-balanced BST     Efficient searching

  Heap                    Complete Tree + Heap    Priority Queue
                          property                

  B-Tree                  Multiway balanced       Database / File
                          search tree             indexing

  Trie                    Prefix-based Tree       Autocomplete
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 11. Advantages & Disadvantages

### Advantages

-   Hierarchical data স্বাভাবিকভাবে উপস্থাপন করা যায়।
-   Balanced Search Tree-তে Search, Insert ও Delete কার্যকর হতে পারে।
-   B-Tree disk-based indexing-এ কার্যকর।
-   Heap দিয়ে Priority Queue implement করা যায়।
-   Trie দিয়ে Prefix search দ্রুত করা যায়।

### Disadvantages

-   Array-এর তুলনায় Pointer-based Tree implement করা জটিল হতে পারে।
-   Pointer/Reference সংরক্ষণে অতিরিক্ত Memory লাগে।
-   Unbalanced BST-এর Operation O(N) পর্যন্ত ধীর হতে পারে।
-   Tree Traversal ও Balancing-এর জন্য অতিরিক্ত Algorithm জানা প্রয়োজন।

------------------------------------------------------------------------

## 12. Applications / Real-Life Examples

  Application                      ব্যবহৃত Tree / ধারণা
  -------------------------------- ------------------------------------
  Computer folder structure        General Tree
  HTML DOM                         Tree
  Dictionary autocomplete          Trie
  Database indexes                 B-Tree / B+ Tree
  Priority Queue                   Heap
  Ordered searching                BST / AVL Tree
  Compiler syntax representation   Syntax Tree / Abstract Syntax Tree
  Organization hierarchy           General Tree

------------------------------------------------------------------------

## 13. Common Confusions & Exam Traps

1.  **Binary Tree মানেই দুইটি Child নয়।** সর্বোচ্চ দুইটি Child হতে পারে।
2.  **Full ও Complete Binary Tree এক নয়।** Full-এ প্রতিটি Node-এর Child
    সংখ্যা ০ বা ২; Complete-এ Level পূরণের নিয়ম গুরুত্বপূর্ণ।
3.  **Perfect Tree ও Complete Tree এক নয়।** Perfect Tree সব Level-এ পূর্ণ;
    Complete Tree-এর শেষ Level অসম্পূর্ণ হতে পারে।
4.  **BST ও Heap এক নয়।** BST-তে Left/Right ordering থাকে; Heap-এ
    Parent-Child ordering থাকে।
5.  **Heap সম্পূর্ণ Sorted নয়।** শুধু Heap Property বজায় থাকে।
6.  **BFS Queue ব্যবহার করে; DFS Stack/Recursion ব্যবহার করে।**
7.  **Inorder Traversal BST-তে sorted order দেয়**, সাধারণ Binary Tree-তে
    নয়।
8.  **Tree-এর Edge = N − 1**, N নয়।
9.  **Root-এর Parent নেই** এবং Root-এর Depth = 0।
10. Height-এর সংজ্ঞায় Edge না Node গণনা হচ্ছে, তা খেয়াল করতে হবে।

------------------------------------------------------------------------

## 14. Important Exam Questions (MCQ)

### MCQ 1

Which type of data structure is a tree?

-   ক. Linear
-   খ. Non-linear
-   গ. Primitive
-   ঘ. Sequential

**সঠিক উত্তর: খ. Non-linear**

**ব্যাখ্যা:** Tree hierarchical structure হওয়ায় এটি Non-linear Data
Structure।

### MCQ 2

A tree with N nodes contains how many edges?

-   ক. N
-   খ. N + 1
-   গ. N − 1
-   ঘ. 2N

**সঠিক উত্তর: গ. N − 1**

**ব্যাখ্যা:** প্রতিটি non-root Node-এর একটি করে Parent Edge থাকে। তাই মোট
Edge = N − 1।

### MCQ 3

The topmost node of a tree is called---

-   ক. Leaf
-   খ. Root
-   গ. Parent
-   ঘ. Sibling

**সঠিক উত্তর: খ. Root**

**ব্যাখ্যা:** Root হলো Tree-এর সর্বোচ্চ Node; এর কোনো Parent নেই।

### MCQ 4

What is the maximum number of children in a binary tree node?

-   ক. 1
-   খ. 2
-   গ. 3
-   ঘ. Unlimited

**সঠিক উত্তর: খ. 2**

**ব্যাখ্যা:** Binary Tree-তে প্রতিটি Node-এর সর্বোচ্চ দুটি Child থাকতে পারে।

### MCQ 5

Which traversal of a Binary Search Tree produces keys in ascending
order?

-   ক. Preorder
-   খ. Postorder
-   গ. Inorder
-   ঘ. Level Order

**সঠিক উত্তর: গ. Inorder**

**ব্যাখ্যা:** BST-এর Left → Root → Right Traversal করলে ascending order
পাওয়া যায়।

### MCQ 6

Which data structure is commonly used in BFS?

-   ক. Stack
-   খ. Queue
-   গ. Heap
-   ঘ. Linked List only

**সঠিক উত্তর: খ. Queue**

**ব্যাখ্যা:** BFS Level by Level কাজ করে এবং FIFO Queue ব্যবহার করে।

### MCQ 7

Which data structure is commonly used for iterative DFS?

-   ক. Queue
-   খ. Stack
-   গ. Hash Table
-   ঘ. Priority Queue

**সঠিক উত্তর: খ. Stack**

**ব্যাখ্যা:** DFS-এর iterative implementation-এ Stack ব্যবহৃত হয়। Recursive
DFS Function Call Stack ব্যবহার করে।

### MCQ 8

In a Full Binary Tree, every node has---

-   ক. Exactly two children
-   খ. Zero or two children
-   গ. At most one child
-   ঘ. At least one child

**সঠিক উত্তর: খ. Zero or two children**

**ব্যাখ্যা:** Full Binary Tree-তে কোনো Node-এর ঠিক একটি Child থাকে না।

### MCQ 9

Which property defines a Complete Binary Tree?

-   ক. Every node has exactly two children
-   খ. All leaves must be at the same level
-   গ. Last level is filled from left to right
-   ঘ. Every node has at most one child

**সঠিক উত্তর: গ. Last level is filled from left to right**

**ব্যাখ্যা:** Complete Binary Tree-এর শেষ Level বাম দিক থেকে ধারাবাহিকভাবে
পূরণ হয়।

### MCQ 10

Which tree is commonly used to implement a Priority Queue?

-   ক. Trie
-   খ. Heap
-   গ. General Tree
-   ঘ. B-Tree

**সঠিক উত্তর: খ. Heap**

**ব্যাখ্যা:** Heap-এর Root-এ সর্বোচ্চ বা সর্বনিম্ন Priority-এর Element পাওয়া
যায়।

### MCQ 11

The balance factor of every node in an AVL tree must be---

-   ক. Only 0
-   খ. −1, 0, or +1
-   গ. −2, −1, 0, +1, +2
-   ঘ. Any integer

**সঠিক উত্তর: খ. −1, 0, or +1**

**ব্যাখ্যা:** AVL Tree-তে Left ও Right subtree-এর Height difference-এর
absolute value সর্বোচ্চ 1।

### MCQ 12

Which rotation is used to correct an LL imbalance in an AVL tree?

-   ক. Left Rotation
-   খ. Right Rotation
-   গ. Left-Right Rotation
-   ঘ. Right-Left Rotation

**সঠিক উত্তর: খ. Right Rotation**

**ব্যাখ্যা:** LL Case ঠিক করতে সংশ্লিষ্ট unbalanced node-এ Right Rotation
করা হয়।

### MCQ 13

Which tree structure is widely used in database indexing?

-   ক. B-Tree
-   খ. Simple Linked List
-   গ. Stack
-   ঘ. Graph only

**সঠিক উত্তর: ক. B-Tree**

**ব্যাখ্যা:** B-Tree একটি balanced multiway search tree, যা disk-based
indexing-এ ব্যবহৃত হয়।

### MCQ 14

A Max Heap follows which property?

-   ক. Parent is smaller than its children
-   খ. Parent is greater than or equal to its children
-   গ. All nodes are sorted
-   ঘ. Left child is always greater than right child

**সঠিক উত্তর: খ. Parent is greater than or equal to its children**

**ব্যাখ্যা:** Max Heap-এ Parent-এর Key তার Child-দের Key-এর সমান বা বড়।

### MCQ 15

Which of the following is a prefix-based tree structure?

-   ক. Heap
-   খ. AVL Tree
-   গ. Trie
-   ঘ. B-Tree

**সঠিক উত্তর: গ. Trie**

**ব্যাখ্যা:** Trie String ও Prefix সংরক্ষণ এবং অনুসন্ধানে ব্যবহৃত হয়।

### MCQ 16

If the root is at level 0, what is the maximum number of nodes at level
3 in a binary tree?

-   ক. 4
-   খ. 6
-   গ. 8
-   ঘ. 16

**সঠিক উত্তর: গ. 8**

**ব্যাখ্যা:** Level L-এ সর্বোচ্চ Node = 2\^L। তাই 2\^3 = 8।

### MCQ 17

A perfect binary tree has height 3, where the root is at height 0. How
many total nodes does it contain?

-   ক. 7
-   খ. 8
-   গ. 15
-   ঘ. 16

**সঠিক উত্তর: গ. 15**

**ব্যাখ্যা:** N = 2\^(h+1) − 1 = 2\^4 − 1 = 15।

### MCQ 18

What is the worst-case search time complexity of an ordinary, unbalanced
BST with N nodes?

-   ক. O(1)
-   খ. O(log N)
-   গ. O(N)
-   ঘ. O(N log N)

**সঠিক উত্তর: গ. O(N)**

**ব্যাখ্যা:** BST skewed হয়ে Linked List-এর মতো হলে Search-এর জন্য সর্বোচ্চ
Nটি Node পরীক্ষা করতে হতে পারে।

### MCQ 19

Which traversal visits the root node before its subtrees?

-   ক. Inorder
-   খ. Preorder
-   গ. Postorder
-   ঘ. Level Order only

**সঠিক উত্তর: খ. Preorder**

**ব্যাখ্যা:** Preorder-এর নিয়ম Root → Left → Right।

### MCQ 20

In a 0-based array representation of a binary tree, the left child of
index i is located at---

-   ক. 2i
-   খ. 2i + 1
-   গ. 2i + 2
-   ঘ. (i − 1) / 2

**সঠিক উত্তর: খ. 2i + 1**

**ব্যাখ্যা:** 0-based indexing-এ Left Child = 2i + 1 এবং Right Child =
2i + 2।

------------------------------------------------------------------------

## 15. Quick Revision / Short Notes

### One-Line Revision

-   **Tree:** Non-linear hierarchical data structure।
-   **Root:** সর্বোচ্চ Node; Parent নেই।
-   **Leaf:** কোনো Child নেই।
-   **Edge:** দুটি Node-এর সংযোগ।
-   **Tree Edge Count:** N − 1।
-   **Binary Tree:** সর্বোচ্চ ২টি Child।
-   **Full Binary Tree:** প্রতিটি Node-এর ০ অথবা ২টি Child।
-   **Complete Binary Tree:** শেষ Level বাম থেকে পূরণ হয়।
-   **Perfect Binary Tree:** সব Internal Node-এর ২টি Child এবং সব Leaf
    একই Level-এ।
-   **BST:** Left ছোট, Right বড়।
-   **AVL:** Self-balancing BST; BF ∈ {−1, 0, +1}।
-   **Heap:** Complete Binary Tree + Heap Property।
-   **Max Heap:** Parent ≥ Children।
-   **Min Heap:** Parent ≤ Children।
-   **B-Tree:** Database indexing-এ ব্যবহৃত Multiway Search Tree।
-   **Trie:** Prefix-based search structure।
-   **Preorder:** Root → Left → Right।
-   **Inorder:** Left → Root → Right।
-   **Postorder:** Left → Right → Root।
-   **BFS:** Queue।
-   **DFS:** Stack / Recursion।

### Must-Remember Formulas

  বিষয়                                       Formula
  ------------------------------------------ ---------------------
  Tree Edge                                  E = N − 1
  Maximum nodes at Level L                   2\^L
  Maximum nodes in Binary Tree of Height h   2\^(h+1) − 1
  Perfect Binary Tree total nodes            2\^(h+1) − 1
  Perfect Binary Tree leaf nodes             2\^h
  Full Binary Tree leaves                    L = I + 1
  Full Binary Tree total nodes               N = 2I + 1
  Maximum Height with N nodes                N − 1
  Minimum Height with N nodes                ceil(log2(N+1)) − 1

### Final Exam Checklist

-   [ ] Tree terminology: Root, Parent, Child, Sibling, Leaf, Degree,
    Height, Depth
-   [ ] Binary Tree-এর Types ও পার্থক্য
-   [ ] Tree-এর Edge ও Node formula
-   [ ] Preorder, Inorder, Postorder ও Level Order
-   [ ] DFS বনাম BFS
-   [ ] BST Search, Insert, Delete ও Complexity
-   [ ] AVL Balance Factor ও Rotation
-   [ ] Min Heap বনাম Max Heap
-   [ ] B-Tree ও Trie-এর ব্যবহার
-   [ ] Array Representation-এর Index Formula

------------------------------------------------------------------------

## 16. References for Further Study

-   Thomas H. Cormen et al., *Introduction to Algorithms* --- Tree, BST,
    Heap ও B-Tree topics.
-   Open Data Structures --- Tree-based data structures and algorithms:
    https://opendatastructures.org/
-   NIST Dictionary of Algorithms and Data Structures:
    https://www.nist.gov/dads

> **Study tip:** প্রথমে Tree terminology ও Binary Tree-এর ধরন পরিষ্কার
> করো। এরপর Traversal-এর output নিজে হাতে বের করার অনুশীলন করো। তারপর
> BST, AVL, Heap ও B-Tree-এর properties এবং complexity পড়ো।
