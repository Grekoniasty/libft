# libft

A custom C library built as part of the 42 School curriculum. Reimplements a selection of standard C library functions from scratch, along with additional utility functions useful across future projects.

---

## Functions

### Libc Reimplementations

| Function | Description |
|---|---|
| `ft_isalpha` | Check if character is alphabetic |
| `ft_isdigit` | Check if character is a digit |
| `ft_isalnum` | Check if character is alphanumeric |
| `ft_isascii` | Check if character is ASCII |
| `ft_isprint` | Check if character is printable |
| `ft_toupper` | Convert character to uppercase |
| `ft_tolower` | Convert character to lowercase |
| `ft_strlen` | Get string length |
| `ft_strlcpy` | Copy string with size bound |
| `ft_strlcat` | Concatenate string with size bound |
| `ft_strchr` | Locate character in string (forward) |
| `ft_strrchr` | Locate character in string (backward) |
| `ft_strncmp` | Compare two strings up to n bytes |
| `ft_strnstr` | Locate substring in string |
| `ft_atoi` | Convert string to integer |
| `ft_memset` | Fill memory with a byte value |
| `ft_bzero` | Zero out memory |
| `ft_memcpy` | Copy memory area |
| `ft_memmove` | Copy memory area (overlap-safe) |
| `ft_memchr` | Scan memory for a byte |
| `ft_memcmp` | Compare memory areas |
| `ft_calloc` | Allocate zero-initialized memory |
| `ft_strdup` | Duplicate a string |

### Additional Functions

| Function | Description |
|---|---|
| `ft_substr` | Extract substring from string |
| `ft_strjoin` | Concatenate two strings into a new one |
| `ft_strtrim` | Trim characters from both ends of a string |
| `ft_split` | Split string by delimiter into array |
| `ft_itoa` | Convert integer to string |
| `ft_strmapi` | Apply function to each character (new string) |
| `ft_striteri` | Apply function to each character (in-place) |
| `ft_putchar_fd` | Output character to file descriptor |
| `ft_putstr_fd` | Output string to file descriptor |
| `ft_putendl_fd` | Output string + newline to file descriptor |
| `ft_putnbr_fd` | Output integer to file descriptor |

### Bonus — Linked Lists

| Function | Description |
|---|---|
| `ft_lstnew` | Create a new list node |
| `ft_lstadd_front` | Add node at the front of the list |
| `ft_lstadd_back` | Add node at the back of the list |
| `ft_lstsize` | Count nodes in a list |
| `ft_lstlast` | Get last node of the list |
| `ft_lstdelone` | Delete a single node |
| `ft_lstclear` | Delete and free the entire list |
| `ft_lstiter` | Apply function to each node |
| `ft_lstmap` | Apply function and build a new list |
