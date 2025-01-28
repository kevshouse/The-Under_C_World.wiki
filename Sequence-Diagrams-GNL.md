### This diagram represents the intended state of my get_next_line project as of 28/01/2025.
```bash

+---------------+
|  main()       |
+---------------+
       |
       | 1. Open file "test.txt"
       | 2. Initialize line variable
       | 3. Loop until end of file
       |       3.1 Call get_next_line(fd)
       |       3.2 Print line
       |       3.3 Free line
       | 4. Close file
       | 5. Return 0
+---------------+

+----------------+
| get_next_line()|
+----------------+
       |
       | 1. Check if fd is valid and BUFFER_SIZE is positive
       | 2. Call read_update_buffer(fd, &buffer)
       | 3. If buffer is NULL, return NULL
       | 4. Find newline character in buffer
       |    4.1 If newline character is found, 
                   call extract_line(&buffer, nl)
       |    4.2 If newline character is not found, 
                   return entire buffer
       | 5. Return line
+---------------+

+----------------------+
| read_update_buffer() |
+----------------------+
       |
       | 1. Allocate temporary buffer
       | 2. Loop until newline character is found or end of file
       |       2.1 Read from file descriptor into temporary buffer
       |       2.2 Join temporary buffer with existing buffer
       | 3. Free temporary buffer
       | 4. Return updated buffer
+--------------------+

+-----------------+
| extract_line()  |
+-----------------+
       |
       | 1. Extract line from buffer up to newline character
       | 2. Duplicate remaining buffer
       | 3. Free original buffer
       | 4. Return extracted line
+-----------------+

+----------------+
| ft_strchr()    |
| ft_substr()    |
| ft_strdup()    |
| ft_strjoin()   |
+----------------+
       |
       | 1. Implement string manipulation functions
       |    1.1 ft_strchr: find character in string
       |    1.2 ft_substr: extract substring from string
       |    1.3 ft_strdup: duplicate string
       |    1.4 ft_strjoin: join two strings
+----------------+

main() -> get_next_line()
          get_next_line() -> read_update_buffer()
                             read_update_buffer() -> ft_strchr()
                             read_update_buffer() -> ft_strjoin()
          get_next_line() -> extract_line()
                             extract_line() -> ft_substr()
                             extract_line() -> ft_strdup()

``` 



