# Libft

[Library architecture](#library-architecture) · [Ownership example](#ownership-example) · [Build targets](#build-targets)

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

## Library architecture

The [Makefile](Makefile) compiles independent C translation units and collects object files into `libft.a` with `ar`. [libft.h](libft.h) exposes signatures and the list node structure. Programs link only the archive members they reference.

The base target includes character classification, string operations, byte-oriented memory routines, integer/string conversions, allocation, and file-descriptor output. Bonus sources add singly linked-list construction, insertion, traversal, mapping, and destruction.

### Implementation details

**Overlapping memory.** [ft_memmove.c](ft_memmove.c) chooses a copy direction based on the relative addresses so writing one byte does not overwrite a later source byte.

**Token allocation.** [ft_split.c](ft_split.c) counts separated words, allocates an array of string pointers, and allocates each word. This makes the result independently owned by the caller. Release each string and then the array.

**List transformation.** [ft_lstmap_bonus.c](ft_lstmap_bonus.c) applies a callback to node content and creates new list nodes. A separate deletion callback provides the cleanup policy for transformed content.

## Ownership example

~~~c
#include "libft.h"
#include <stdlib.h>

int main(void)
{
    char **words = ft_split("one two", ' ');
    size_t i = 0;

    if (!words)
        return 1;
    while (words[i]) {
        ft_putendl_fd(words[i], 1);
        free(words[i]);
        ++i;
    }
    free(words);
    return 0;
}
~~~

Save as `main.c` and use the link command above. The program prints `one` and `two` on separate lines.

## Build targets

`make` builds the base archive. `make bonus` adds list objects, `make clean` removes base objects, and `make fclean` removes the archive and bonus objects as well. Build base and bonus sequentially when both are needed. The public interface mirrors familiar C APIs, while behavior at allocation failure and boundary inputs should be assessed per function.
