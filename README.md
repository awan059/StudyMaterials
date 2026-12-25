# StudyMaterials

A collection of technical study notes and C++ implementations for interview and software design preparation.

## Directory Structure

```text
StudyMaterials/
└── Design/
    ├── LRU_cache_native.md
    ├── LRU_cache_stl.md
    └── shared_pointer.md
```

## Contents

### Design

| Topic | File | Summary |
| :--- | :--- | :--- |
| LRU Cache (Native Doubly Linked List) | [Design/LRU_cache_native.md](Design/LRU_cache_native.md) | Templated `LRUCache<Key, Value>` built from scratch with a custom doubly linked list (`Node`, `head`/`tail` tracking MRU → LRU) and `std::unordered_map<Key, Node*>`. Covers `put()`, `get()` returning `std::optional<Value>`, LRU eviction, `print()`, copy constructor, destructor cleanup, and a runnable example with output. |
| LRU Cache (STL) | [Design/LRU_cache_stl.md](Design/LRU_cache_stl.md) | Templated `LRUCache<KeyType, ValueType>` using `std::list` (`splice` for O(1) repositioning) and `std::unordered_map` storing list iterators. Deletes copy operations, defaults move/destructor, and includes a runnable example, output, and interview tips. |
| Custom `shared_ptr` in C++ | [Design/shared_pointer.md](Design/shared_pointer.md) | Naive `int`-based `MySharedPtr` implementation using a shared `std::atomic<std::size_t>*` reference counter, covering construction, copy/move constructors and assignment operators, `use_count()`, `get()`, `operator*`, `operator->`, `reset()`, destructor cleanup, a runnable `main()` example with output, and key interview notes. |

## Key Notes Covered So Far

### LRU Cache
- **Copy/assignment semantics:** Either delete copy constructor and copy assignment, or explicitly rebuild both the list and the hash map.
- **API design:** Return `std::optional` from `get()` to represent cache misses cleanly, and prefer `const&` parameters to avoid unnecessary copies.
- **Native vs. STL:** The STL version delegates list node management to `std::list::splice`; the native version implements node manipulation (`addFront`, `removeNode`, `moveFront`, `evictLRU`) manually.

### Smart Pointers (`shared_ptr`)
- **Shared reference counter:** The control count is heap-allocated as a pointer (`std::atomic<std::size_t>*`) so all `MySharedPtr` instances sharing ownership update the same state.
- **Interview approach:** Start by implementing the pointer for `int`, then generalize it into a template.

## Running the C++ Examples

The snippets include `<bits/stdc++.h>`, and the LRU cache examples use `std::optional`, so compile standalone `.cpp` copies with GCC (`g++`) using C++17 or later:

```bash
g++ -std=c++17 <file>.cpp -o <output>
./<output>
```
