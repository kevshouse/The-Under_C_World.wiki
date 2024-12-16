This bash shell script will create a set of empty '.c' files  into the current directory.

```bash
for file in ft_lstnew.c ft_lstadd_front.c ft_lstsize.c ft_lstlast.c ft_lstadd_back.c ft_lstdelone.c ft_lstclear.c ft_lstiter.c ft_lstmap.c; do`
    `touch "$file"`
`done`