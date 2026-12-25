# StudyMaterials

A collection of technical study notes and implementations for interview and software design preparation.

## Directory Structure

```text
StudyMaterials/
└── Design/
    └── shared_pointer.md
```

## Contents

### Design

| Topic | File | Summary |
| :--- | :--- | :--- |
| Custom `shared_ptr` in C++ | [Design/shared_pointer.md](Design/shared_pointer.md) | Naive `int`-based `MySharedPtr` implementation using a shared `std::atomic<std::size_t>*` reference counter, covering construction, copy/move constructors and assignment operators, `use_count()`, `get()`, `operator*`, `operator->`, `reset()`, destructor cleanup, a runnable `main()` example with output, and key interview notes. |

## Key Notes Covered So Far

- **Shared reference counter:** The control count is heap-allocated as a pointer (`std::atomic<std::size_t>*`) so all `MySharedPtr` instances sharing ownership update the same state.
- **Interview approach:** Start by implementing the pointer for `int`, then generalize it into a template.

## Running the C++ Example

The snippet in [Design/shared_pointer.md](Design/shared_pointer.md) includes `<bits/stdc++.h>`, so if you copy it into a standalone `.cpp` file (e.g., `shared_pointer.cpp`), compile it with GCC (`g++`) using C++11 or later:

```bash
g++ -std=c++17 shared_pointer.cpp -o shared_pointer
./shared_pointer
```
