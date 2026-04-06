# ft_printf

A custom implementation of `printf` — handles the most common format specifiers and returns the total number of characters printed.

---

## Usage

```c
#include "ft_printf.h"

ft_printf("Hello, %s! You are %d years old.\n", "world", 42);
```

---

## Supported Specifiers

| Specifier | Description |
|---|---|
| `%c` | Single character |
| `%s` | String |
| `%p` | Pointer address (`0x...`) |
| `%d` / `%i` | Signed integer |
| `%u` | Unsigned integer |
| `%x` | Hex lowercase |
| `%X` | Hex uppercase |
| `%%` | Literal `%` |

---

## Build

Builds as a static library `libftprintf.a` (includes libft):

```bash
make        # build
make re     # rebuild
make fclean # clean all
```

Link against it:

```bash
cc main.c libftprintf.a -o my_program
```

---

## Notes

- Returns `-1` on write error, like the real `printf`
- `NULL` pointer prints `(nil)` on Linux, `0x0` on macOS
- Built on top of `libft`

---

**mhnatovs** — 42 School
