# ANCS BMU - Algorithms and Competitive Programming Resources

Official C++ algorithms, data structures, and competitive programming resource hub for ANCS BMU students.

**Society Session Tracker:** Maintained separately on Google Sheets (add the sheet link here once published).

---

## Table of Contents

1. [Environment Setup (YouTube Tutorials)](#environment-setup-youtube-tutorials)
2. [Core Learning Tracks](#core-learning-tracks)
3. [Topic-Wise Curriculum and Code](#topic-wise-curriculum-and-code)
4. [Repository Structure](#repository-structure)
5. [How to Add Solutions](#how-to-add-solutions)

---

## Environment Setup (YouTube Tutorials)

Watch the tutorial for your preferred editor and set up Git before cloning or contributing to this repo.

| Setup | Description | Video Link |
| :--- | :--- | :--- |
| VS Code + C/C++ (MinGW) | Full C++ compiler and VS Code installation | [Watch on YouTube](https://www.youtube.com/watch?v=GDsfQAONd3U) |
| VS Code C++ Quick Guide | Official VS Code C++ configuration overview | [Watch on YouTube](https://www.youtube.com/watch?v=qeEcV6u1kV4) |
| VS Code for Codeforces | Step-by-step CP workflow with VS Code | [Watch on YouTube](https://www.youtube.com/watch?v=7t0UsE5JodI) |
| CPH + Competitive Companion | One-click test case parsing from Codeforces | [Watch on YouTube](https://www.youtube.com/watch?v=Z-TV1hQz104) |
| Sublime Text CP Setup | Luv's Episode 1 setup for Windows, Mac, and Linux | [Watch on YouTube](https://www.youtube.com/watch?v=Zlx7gmt3lBU) |
| Git and GitHub | Cloning, branching, committing, and pull requests | [Watch on YouTube](https://www.youtube.com/watch?v=apGV9Kg7ics) |

Starter C++ template: [cp-template.cpp](cp-template.cpp)

---

## Core Learning Tracks

### 1. Competitive Programming in C++ (Luv)
Best all-in-one playlist for C++ STL, recursion, number theory, binary search, graphs, and contest problem-solving.
- **Full CP Course Playlist:** [Competitive Programming / DSA Course by Luv](https://www.youtube.com/playlist?list=PLauivoElc3ggagradg8MfOZreCMmXMmJ-)
- **Luv's CP GitHub Repo:** [luvk1412/Competitive-Programming](https://github.com/luvk1412/Competitive-Programming)

### 2. Beginner-Friendly DSA and Interview Prep (Code Story with MIK)
Best topic-by-topic playlist collection for building intuition from scratch and converting problem stories into clean C++ code.
- **All Playlists:** [codestorywithMIK Playlists](https://www.youtube.com/@codestorywithMIK/playlists)
- **MIK's GitHub Repo (C++ Solutions and Notes):** [MAZHARMIK/Interview_DS_Algo](https://github.com/MAZHARMIK/Interview_DS_Algo)
- **Warm-Up and OA Practice:**
  - [Leetcode Easy Playlist](https://www.youtube.com/playlist?list=PLpIkg8OmuX-K3Lo6IqP65xUAZq_YNkX3c)
  - [Online Assessment (OA) Questions](https://www.youtube.com/playlist?list=PLZ0-JzXCE8FQ)
  - [Design Data Structure Problems](https://www.youtube.com/playlist?list=PLpIkg8OmuX-JW5294URE-iwVhl_tdWEP5)

---

## Topic-Wise Curriculum and Code

Follow the folders in order. Each folder stores clean `.cpp` solutions for that topic.

| Order | Topic Folder | Code Story with MIK Playlists |
| :--- | :--- | :--- |
| 01 | [01-stl-and-math](topics/01-stl-and-math) | [C++ STL](https://www.youtube.com/playlist?list=PLpIkg8OmuX-KtmrBzx-dAzRDp0xn_Xjls), [Maths Concepts](https://www.youtube.com/playlist?list=PLpIkg8OmuX-J7OdEA2hDjc1V7yvLQXqXc), [Maths Problems](https://www.youtube.com/playlist?list=PLpIkg8OmuX-Js_8KIvsQskF7-RvCGg4nr), [Bit Manipulation](https://www.youtube.com/playlist?list=PLpIkg8OmuX-I-t2eiSxfO0UjiLhmNGfon) |
| 02 | [02-arrays-and-hashing](topics/02-arrays-and-hashing) | [Arrays 1D and 2D](https://www.youtube.com/playlist?list=PLpIkg8OmuX-K6A0sEPFxOSJh4_AjCGAFf), [Strings](https://www.youtube.com/playlist?list=PLpIkg8OmuX-KRHVXwqSixQC9UE6DsHnWa), [Hash Map / Set](https://www.youtube.com/playlist?list=PLpIkg8OmuX-JVSpdssgeSsB5srSoNn55o), [Sorting](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IL10lD6_K7SfGoBqXTDyYI), [Difference Array](https://www.youtube.com/playlist?list=PLpIkg8OmuX-Kqkb8DqDe_4-Tiav6ilS_L) |
| 03 | [03-two-pointers-sliding-window](topics/03-two-pointers-sliding-window) | [Two Pointers](https://www.youtube.com/playlist?list=PLpIkg8OmuX-LtRw7om1-EV6aJMRKjbSSR), [Sliding Window](https://www.youtube.com/playlist?list=PLpIkg8OmuX-J2Ivo9YdY7bRDstPPTVGvN) |
| 04 | [04-binary-search](topics/04-binary-search) | [Binary Search](https://www.youtube.com/playlist?list=PLpIkg8OmuX-LkgtrEF7eyyYWJM3m5tVQY) |
| 05 | [05-recursion-and-backtracking](topics/05-recursion-and-backtracking) | [Recursion Concepts](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IBcXsfITH5ql0Lqci1MYPM), [Recursion Problems](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IXOgDP_YYiJFqfCFKFBDkO), [Backtracking](https://www.youtube.com/playlist?list=PLpIkg8OmuX-KJPC18SGiRUzJQAYo839ox) |
| 06 | [06-stacks-and-queues](topics/06-stacks-and-queues) | [Stack](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IA6_cJxfTYCmnv1jkqox47), [Queue](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IRM2FZeMQjunc_lLAP-vQV), [Monotonic Structures](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IpUPXh3z8oeKSfRkKhjaTV) |
| 07 | [07-linked-lists](topics/07-linked-lists) | [Linked List](https://www.youtube.com/playlist?list=PLpIkg8OmuX-LH398-_ZcuHiRueOdsJbXU) |
| 08 | [08-trees-and-bst](topics/08-trees-and-bst) | [Binary Tree](https://www.youtube.com/playlist?list=PLpIkg8OmuX-K23LhcamOcDlTBisiNJy5E), [BST](https://www.youtube.com/playlist?list=PLpIkg8OmuX-JpV83mP-tNpMz3xsDiE-u1), [N-Ary Tree](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IFaf44hRCkK4eKr5yUQHxL), [Binary Lifting and Tree DP](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IzZj8UNhVsiWKqTdDcHnP1) |
| 09 | [09-heaps-and-greedy](topics/09-heaps-and-greedy) | [Heap](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IkxvvfOeZp-Ot0UWHMGAT-), [Top K Pattern](https://www.youtube.com/playlist?list=PLpIkg8OmuX-KFG7Ku_R-DEN5tk1EAy-8o), [Greedy](https://www.youtube.com/playlist?list=PLpIkg8OmuX-J8_n8Vy9P9I3KvyDcPMzRU) |
| 10 | [10-graphs](topics/10-graphs) | [Graph Concepts](https://www.youtube.com/playlist?list=PLpIkg8OmuX-LZB9jYzbbZchk277H5CbdY), [Graph Problems](https://www.youtube.com/playlist?list=PLpIkg8OmuX-I_49pdy1XFY6OcATnxUrrO) |
| 11 | [11-dynamic-programming](topics/11-dynamic-programming) | [DP Concepts](https://www.youtube.com/playlist?list=PLpIkg8OmuX-JhFpkhgrAwZRtukO0SkwAt), [DP Problems](https://www.youtube.com/playlist?list=PLpIkg8OmuX-L_QqcKB5abYynQbonaNcq3) |
| 12 | [12-advanced-cp](topics/12-advanced-cp) | [Segment Tree](https://www.youtube.com/playlist?list=PLpIkg8OmuX-K1qUIQToCllUO0UIKXt8dB), [Trie](https://www.youtube.com/playlist?list=PLpIkg8OmuX-I99uuP2BZOz4mI_lms4gVG), [String Algorithms](https://www.youtube.com/playlist?list=PLpIkg8OmuX-LPqlrB7CTdjKVqnrRF9bDN), [KMP](https://www.youtube.com/playlist?list=PLKlHRcGrQWjM), [Line Sweep](https://www.youtube.com/playlist?list=PLpIkg8OmuX-IOG_-Bv92l-EhuBQX28LOm), [Meet In The Middle](https://www.youtube.com/playlist?list=PLDdmvvl73yuo) |

---

## Repository Structure

```text
resources/
|-- README.md
|-- .gitignore
|-- cp-template.cpp
`-- topics/
    |-- 01-stl-and-math/
    |-- 02-arrays-and-hashing/
    |-- 03-two-pointers-sliding-window/
    |-- 04-binary-search/
    |-- 05-recursion-and-backtracking/
    |-- 06-stacks-and-queues/
    |-- 07-linked-lists/
    |-- 08-trees-and-bst/
    |-- 09-heaps-and-greedy/
    |-- 10-graphs/
    |-- 11-dynamic-programming/
    `-- 12-advanced-cp/
```

---

## How to Add Solutions

Keep every file clean and easy for any student to read:

1. Place your `.cpp` file inside the matching folder under `topics/`.
2. Use lowercase snake_case filenames (for example: `two_sum.cpp`, `dijkstra.cpp`, `01_knapsack.cpp`).
3. Include a short 3-line header comment at the top of each `.cpp` file:

```cpp
// Problem: <Title and URL>
// Idea: <Brief intuition behind the approach>
// Time: O(...) | Space: O(...)
```

4. Never commit compiled binaries (`.exe`, `.out`), `input.txt`, or `output.txt`.
