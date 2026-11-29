# C

My notes and practice programs from learning C.

## What is inside

- **Basics:** data types, character arrays, `getchar` and `putchar`, `scanf`, external variables, typedef
- **Pointers and memory:** pointers, pointer arithmetic, swapping values, `malloc` and memory allocation
- **Structs and data structures:** structs, unions, self referential structs, a linked list
- **Files and text:** reading and writing files, text processing, reversing a string
- **Small projects:** a tiny line editor (`editor.c`), a console snake game (`snake.c`) and a simple web server (`webserver.c`)
- **Exercises:** numbered tasks in `assignments/`
- **Notes:** `Learning.md`

## Run

Each file is its own program. Compile and run one at a time:

```bash
gcc pointers.c -o pointers
./pointers
```

`snake.c` and `webserver.c` use Windows headers, so they build on Windows only.
