# Libft

> C · Static library · 42 curriculum

A collection of C utility functions built as a static library. It covers memory and string operations, conversions, output helpers, and bonus linked-list routines.

![Building an archive. Make compiles C sources to objects. The archiver collects them in libft.a.](docs/project-diagram.svg)

## Build and link

From the repository root, run `make` to build `libft.a`. To include the linked-list routines, run `make bonus` after `make`.

Include [`libft.h`](libft.h) in your C program. With a `main.c` beside the library, link it with:

~~~bash
cc -I. main.c libft.a -o example
~~~

## Find the right helper

| Area | Examples |
| --- | --- |
| Memory | [`ft_memmove`](ft_memmove.c), [`ft_calloc`](ft_calloc.c) |
| Strings and conversion | [`ft_split`](ft_split.c), [`ft_strtrim`](ft_strtrim.c), [`ft_itoa`](ft_itoa.c) |
| File descriptor output | [`ft_putstr_fd`](ft_putstr_fd.c), [`ft_putnbr_fd`](ft_putnbr_fd.c) |
| Bonus linked lists | [`ft_lstnew`](ft_lstnew_bonus.c), [`ft_lstmap`](ft_lstmap_bonus.c) |
