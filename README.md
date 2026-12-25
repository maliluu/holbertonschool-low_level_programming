# Low-Level Programming in C

C exercises from Holberton School, from first programs to linked lists, file handling and bit manipulation. Each folder covers one topic.

## Basics

| Folder | Topic |
| --- | --- |
| `hello_world` | Compilation steps and printing |
| `variables_if_else_while` | Variables, conditions and loops |
| `functions_nested_loops` | Functions and nested loops |
| `more_functions_nested_loops` | More loops, shapes and FizzBuzz |
| `recursion` | Factorials, powers and prime numbers |
| `argc_argv` | Command-line arguments |

## Memory and pointers

| Folder | Topic |
| --- | --- |
| `pointers_arrays_strings` | Pointers, and rewriting standard string functions |
| `malloc_free` | Dynamic memory and 2D grids |
| `more_malloc_free` | Custom `calloc` and array functions |

## Data structures

| Folder | Topic |
| --- | --- |
| `structures_typedef` | Structs and `typedef` |
| `singly_linked_lists` | Adding, counting and freeing nodes |
| `doubly_linked_lists` | Inserting and deleting at any position |

## Advanced topics

| Folder | Topic |
| --- | --- |
| `function_pointers` | Callbacks and a calculator |
| `variadic_functions` | Functions with any number of arguments |
| `file_io` | Reading, writing and copying files |
| `bit_manipulation` | Reading, setting and flipping bits |

## Try it

Most files contain a single function, but these two are complete programs.

**Calculator**, using function pointers to choose the operation:

```bash
cd function_pointers
gcc -Wall -Wextra -Werror -pedantic -std=gnu89 3-*.c -o calc
./calc 1024 + 98
./calc 6 '*' 7
```

```
1122
42
```

**File copy**, a simple version of `cp` (run from the main folder):

```bash
cd file_io
gcc -Wall -Wextra -Werror -pedantic -std=gnu89 3-cp.c -o cp
./cp README.md copy.md
```
