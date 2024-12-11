# File Descriptors/File I/O

You

I see that with ft_putchar_fd and ft_putstr_fd, the output will be to a file descriptor. Please give me a lesson to help me with writing and reading from file descripors.
BLACKBOXAI

Certainly! Working with file descriptors in C is a fundamental skill, especially when dealing with low-level I/O operations. Below is a lesson that covers the basics of writing to and reading from file descriptors, along with examples.
Understanding File Descriptors

A file descriptor is a non-negative integer that uniquely identifies an open file in a process. In Unix-like operating systems, file descriptors are used for various types of I/O, including files, sockets, and pipes. The standard file descriptors are:

    0: Standard Input (stdin)
    1: Standard Output (stdout)
    2: Standard Error (stderr)

Writing to a File Descriptor

To write to a file descriptor, you can use the write system call. The prototype is:

```c

`ssize_t write(int fd, const void *buf, size_t count);`

    `fd: The file descriptor to write to.`
    `buf: A pointer to the data you want to write.`
    `count: The number of bytes to write.`
```
`Example: Writing to Standard Output`


```c

#include <unistd.h>


int main() {

    const char *message = "Hello, World!\n";

    write(1, message, 14); // 1 is the file descriptor for stdout

    return 0;

}

Reading from a File Descriptor

To read from a file descriptor, you can use the read system call. The prototype is:

c

ssize_t read(int fd, void *buf, size_t count);

    fd: The file descriptor to read from.
    buf: A pointer to a buffer where the read data will be stored.
    count: The maximum number of bytes to read.
```
**Example: Reading from Standard Input**

```c

#include <unistd.h>


int main() {

    char buffer[100];

    ssize_t bytesRead;


    bytesRead = read(0, buffer, sizeof(buffer) - 1); // 0 is the file descriptor for stdin

    if (bytesRead > 0) {

        buffer[bytesRead] = '\0'; // Null-terminate the string

        write(1, buffer, bytesRead); // Echo the input back to stdout

    }

    return 0;

}
```
**Opening and Closing Files**

To work with files, you need to open them using the open system call and close them with close.

**Opening a File**

```c

#include <fcntl.h> // For open

#include <unistd.h> // For close


int fd = open("example.txt", O_WRONLY | O_CREAT, 0644);

if (fd == -1) {

    // Handle error

}
```
    O_WRONLY: Open for writing only.
    O_CREAT: Create the file if it does not exist.
    0644: File permissions (owner can read/write, others can read).

**Closing a File**

```c

close(fd);

Example: Writing to a File

Here’s a complete example that opens a file, writes to it, and then closes it:

```c

#include <fcntl.h>

#include <unistd.h>


int main() {

    int fd = open("output.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);

    if (fd == -1) {

        // Handle error

        return 1;

    }


    const char *message = "Hello, File!\n";

    write(fd, message, 14); // Write to the file

    close(fd); // Close the file

    return 0;

}
```
Example: Reading from a File

Here’s how to read from a file:

```c

#include <fcntl.h>

#include <unistd.h>

#include <stdio.h>


int main() {

    int fd = open("output.txt", O_RDONLY);

    if (fd == -1) {

        // Handle error

        return 1;

    }


    char buffer[100];

    ssize_t bytesRead = read(fd, buffer, sizeof(buffer) - 1);

    if (bytesRead > 0) {

        buffer[bytesRead] = '\0'; // Null-terminate the string

        write(1, buffer, bytesRead); // Output to stdout

    }


    close(fd); // Close the file

    return 0;

}
```
Summary

    Use write to output data to a file descriptor.
    Use read to read data from a file descriptor.
    Use open to open files and close to close them.
    Always check for errors when working with file descriptors.

This should give you a solid foundation for working with file descriptors in C. Practice these concepts by creating small programs that read from