# Libft

A static library of C helpers. Open [libft.h](libft.h) for the public interface or start with a function family below.

| I need to… | Read |
| --- | --- |
| Move overlapping memory or allocate cleared storage | [ft_memmove](ft_memmove.c) · [ft_calloc](ft_calloc.c) |
| Split, join, or trim a string | [ft_split](ft_split.c) · [ft_strjoin](ft_strjoin.c) · [ft_strtrim](ft_strtrim.c) |
| Convert text or numbers | [ft_atoi](ft_atoi.c) · [ft_itoa](ft_itoa.c) |
| Create, transform, or release a list | [ft_lstnew](ft_lstnew_bonus.c) · [ft_lstmap](ft_lstmap_bonus.c) · [ft_lstclear](ft_lstclear_bonus.c) |

### Link it into a program

Run `make` for the base archive, then `make bonus` if you need lists. Include `"libft.h"` in your program and link the archive **after** the source or object file.

~~~sh
cc -I. main.c libft.a -o example
~~~

[Archive targets and source lists](Makefile)
