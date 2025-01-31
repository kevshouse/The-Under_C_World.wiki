```c
static char	*extract_line(char **buf, char *nl)
{
	char	*tmp;
	char	*line;
	size_t	len;

	len = nl - *buf + 1;
	line = ft_substr(*buf, 0, len);
	if (!line)
		return (NULL);
	tmp = ft_strdup(nl + 1);
	free(*buf);
	*buf = tmp;
	return (line);
}
```
```c
char *read_update_buffer(int fd, char **buf)
{
	char	*tmp_buf;
	ssize_t	bytes_read;
	char	*new_buf;

	tmp_buf = malloc(BUFFER_SIZE + 1);
	if (!tmp_buf)
		return (NULL);
	bytes_read = 1;
	while (!ft_strchr(*buf, '\n') && bytes_read > 0)
	{
		bytes_read = read(fd, tmp_buf, BUFFER_SIZE);
		if (bytes_read == -1)
		{
			free(tmp_buf);
			return (NULL);
		}
		tmp_buf[bytes_read] = '\0';
		new_buf = ft_strjoin(*buf, tmp_buf);
		free(*buf);
		*buf = new_buf;
		if (!*buf)
		{
			free(tmp_buf);
			return (NULL);
		}
	}
	free(tmp_buf);
	return (*buf);
}
```

```c
char	*get_next_line(int fd)
{
	static char	*buffer;
	char		*nl;

	if (fd < 0 || BUFFER_SIZE <= 0)
		return (NULL);
	if (!buffer)
		buffer = ft_strdup(""); // Initialize buffer if NULL
	buffer = read_update_buffer(fd, &buffer);
	if (!buffer)
		return (NULL);
	nl = ft_strchr(buffer, '\n');
	if (nl)
		return (extract_line(&buffer, nl));
	if (*buffer)
	{
		nl = ft_strdup(buffer);
		free(buffer);
		buffer = NULL;
		return (nl);
	}
	free(buffer);
	buffer = NULL;
	return (NULL);
}
```

### Principle of OP: get_next_line(int fd)
The get_next_line() function reads a line from a file descriptor (fd) each time it is called, handling buffer management and static data between calls. Here's a step-by-step breakdown of its typical operation:

1. Input Validation
Check if the file descriptor fd is valid, the read buffer size is positive, and other error checks. If invalid, return -1.
2. Static Buffer Initialization
Declare a static buffer (e.g., static char *leftover) to store unprocessed data from previous calls. This buffer persists across function calls.
3. Check for Existing Newline
Search the leftover buffer for a newline character (\n).

**If found**:

*     Split leftover into two parts: the line (up to \n) and the remaining data.
*     Update leftover to hold the remaining data (after \n).
*     Return the extracted line.

4. Read Data from File Descriptor
*     If no newline is found:
*     Read from fd into a temporary buffer (size BUFFER_SIZE).
* Append the read data to leftover (using strjoin or similar).
* Repeat until:
* A newline is found in leftover, or
*    The read returns 0 (end-of-file).

5. Handle End-of-File (EOF)
* If no newline exists and read returns 0:
* Return the entire leftover as the last line.
* Reset leftover to NULL after returning the final data.

6. Memory Management
* Free old buffers when reallocating leftover to avoid leaks.
* Ensure temporary read buffers are properly null-terminated.

7. Return Values
* Success: Return the extracted line.
* EOF: Return 0 after the last line.
* Error: Return -1 (e.g., invalid fd or read failure).

Example Workflow

**Initial Call:**
**leftover** = ``` "Hello\nWorld"```.
**Extract** ```"Hello\n"```, **return **```"Hello"```, **update leftover** = ```"World"```.
**Next Call:**
**leftover** = ```"World"``` (no \n).
**Read new data** (e.g., ```"123\n456"```).
**Append to leftover**: ```"World123\n456"```.
**Extract** ```"World123\n"```, **return** ```"World123"```, **update leftover** = ```"456"```.
**Final Call:**
**leftover** = "456" (no \n and EOF reached).
**Return** "456", set leftover = NULL.

**Key Features**
**Static Buffer**: Retains unprocessed data between calls.
**Chunk Reading**: Reads BUFFER_SIZE bytes at a time for efficiency.
**Memory Safety:** Manages reallocations and frees to prevent leaks.

This approach ensures efficient reading and correct handling of lines across arbitrary buffer sizes and file lengths.
## read_update_buffer()

Here’s a step-by-step explanation of how read_update_buffer() operates, based on the provided code:

read_update_buffer() Operation
This helper function reads data from a file descriptor (fd), appends it to a dynamically allocated buffer (*buf), and updates the buffer until a newline (\n) is found or an error/EOF occurs.

**Step-by-Step Workflow**
1. Allocate Temporary Buffer

```c

tmp_buf = malloc(BUFFER_SIZE + 1);  ```
Allocate memory for a temporary buffer (tmp_buf) of size BUFFER_SIZE + 1 to hold read data and a null terminator.
```

If allocation fails: Return NULL immediately.

2. Initialize Loop Control Variables

```c

bytes_read = 1;  // Initialize to enter the loop  
```
Set bytes_read to 1 to ensure the while loop starts.

3. Read Loop
```c

while (!ft_strchr(*buf, '\n') && bytes_read > 0) 
``` 
Loop Condition:

Continue reading while:

No newline (\n) exists in *buf (checked via ft_strchr).

bytes_read is positive (data is still being read).

4. Read Data from File Descriptor
```c

bytes_read = read(fd, tmp_buf, BUFFER_SIZE); 
``` 
Read up to BUFFER_SIZE bytes from fd into tmp_buf.

Handle Errors:
```c
If bytes_read == -1 (read error):

Free tmp_buf.
```
Return NULL.

5. Null-Terminate the Temporary Buffer
```c

tmp_buf[bytes_read] = '\0'; 
``` 
Terminate tmp_buf after the last read byte to form a valid C string.

6. Append Data to the Main Buffer
```c

new_buf = ft_strjoin(*buf, tmp_buf);  
free(*buf);  
*buf = new_buf;  
```
Concatenate *buf (existing data) with tmp_buf (newly read data).

Free the old *buf to prevent memory leaks.

Update *buf to point to the newly joined buffer (new_buf).

If new_buf is NULL (concatenation failed):

Free tmp_buf.

Return NULL.

7. Repeat Until Condition Fails
The loop repeats until:

A newline (\n) is found in *buf, or

bytes_read is 0 (EOF) or negative (error).

8. Cleanup and Return
```c

free(tmp_buf);  
return (*buf);  
```
Free the temporary buffer tmp_buf.

Return the updated *buf, which now contains:

Data up to and including the first newline (\n), or

All remaining data if EOF was reached.

Key Behaviors
Dynamic Buffer Management

*buf is expanded dynamically using ft_strjoin to accumulate data across multiple reads.

The old buffer is always freed after reallocation to prevent leaks.

Newline Detection

The loop stops reading once a newline is detected in *buf, ensuring efficient line extraction.

Termination Conditions

Success: A newline is found in *buf.

EOF: bytes_read == 0 (no more data).

Error: bytes_read == -1 (read failure) or memory allocation failure.

Memory Safety

All temporary buffers (e.g., tmp_buf) are freed before returning.

The caller must manage the final *buf (e.g., free it after processing).

Example Flow
Initial Call:

*buf = NULL, tmp_buf reads "He" (no newline).

*buf becomes "He".

Loop continues.

Second Read:

tmp_buf reads "llo\nW" (contains \n).

*buf becomes "Hello\nW".

Loop exits (newline found).

Result:

Return "Hello\nW". The caller can split the line at \n.

**Error Handling**
Read Errors: Returns NULL and frees tmp_buf.

Memory Failures: Returns NULL if tmp_buf or new_buf allocation fails.

This function ensures efficient, memory-safe buffered reading for line-by-line processing.

## Here’s a step-by-step explanation of the extract_line() function based on the provided code:

extract_line() Operation
This static helper function splits a buffer (*buf) at the first newline (\n), extracts the line (including the newline), and updates the buffer to hold the remaining data.

Step-by-Step Workflow
1. Calculate Line Length
```c

len = nl - *buf + 1; 
``` 
* Compute the length of the line from the start of *buf to and including the newline character (\n).

nl is the address of the \n in *buf.

2. Extract the Line
```c

line = ft_substr(*buf, 0, len);  
if (!line)  
    return (NULL);  
```
Use ft_substr to create a substring of length len from *buf.

If allocation fails, return NULL (error).

3. Extract Remaining Data
```c

tmp = ft_strdup(nl + 1);
```  
* Duplicate the portion of *buf after the newline (nl + 1) into tmp.

Example: If *buf = "Hello\nWorld", tmp becomes "World".

4. Update the Buffer
```c

free(*buf);  
*buf = tmp;
```  
* Free the original *buf to avoid memory leaks.

Set *buf to tmp, which now holds the remaining data (after the \n).

5. Return the Line
```c

return (line);
```  
* Return the extracted line (e.g., "Hello\n").

**Key Behaviors**
Newline Inclusion

The extracted line includes the newline character (\n).

Example: *buf = "A\nB" → line = "A\n", *buf = "B".

**Memory Management**

Old Buffer Freed: The original *buf is freed after extraction.

New Buffer: *buf is replaced with tmp (remaining data).

**Error Handling**

If line allocation fails:

Return NULL (but does not free *buf – potential leak).
If tmp allocation fails (e.g., ft_strdup returns NULL):

*buf is freed and set to NULL.

The function still returns line, but future data is lost.

Example Flow
Input:

*buf = "Hello\nWorld", nl points to \n.

Steps:

len = 5 (indices 0-5: "Hello\n").

line = "Hello\n".

tmp = "World".

Free *buf ("Hello\nWorld"), set *buf = "World".

Return "Hello\n".

**Edge Cases**
No Data After Newline

If *buf = "End\n", tmp duplicates "" (empty string).

*buf becomes an empty string.

**Allocation Failure**

line allocation fails:

Return NULL; *buf retains its original value **(potential leak)**.

tmp allocation fails:

*buf is freed and set to NULL, but line is still returned.

### Critical Notes
**Caller Responsibility:** The caller must handle trimming the newline from line if needed.

**Memory Leak Risk:** If ft_substr fails, *buf is not freed. Callers must handle this case.

**Data Loss Risk:** If ft_strdup fails, *buf is set to NULL, discarding any remaining data.

This function efficiently splits lines while managing memory dynamically, but proper error handling in the caller is essential to avoid leaks or data loss.

***

### Here’s a state machine representation of the get_next_line code, including interactions between get_next_line, read_update_buffer, and extract_line:

States
* INIT
* * Validate inputs (fd, BUFFER_SIZE).
* * Initialize buffer to an empty string if NULL.
* READ_DATA
* * Call read_update_buffer() to read data into buffer.
* * Loop until:
* * * A newline (\n) is found in buffer,
* * * EOF is reached (bytes_read == 0), or
* * * An error occurs (bytes_read == -1).
* PROCESS_BUFFER
Check if buffer contains a newline (nl = ft_strchr(buffer, '\n')).
* EXTRACT_LINE
* * If a newline exists:
* * * Call extract_line() to split the line from buffer.
* * * Update buffer to hold remaining data.
*RETURN_LAST_LINE
* * If no newline but buffer has data (EOF):
* * * Return the remaining data as the final line.
* * Free and reset buffer.
*CLEANUP
* * Free buffer and return NULL (on error or EOF).
### Transitions
***

```
[INIT]  
  │  
  ├── If `fd`/`BUFFER_SIZE` invalid → [CLEANUP]  
  │  
  └── Else → [READ_DATA]  

[READ_DATA]  
  │  
  ├── If `read()` error → [CLEANUP]  
  │  
  ├── If EOF (`bytes_read == 0`) → [PROCESS_BUFFER]  
  │  
  └── If newline found → [PROCESS_BUFFER]  

[PROCESS_BUFFER]  
  │  
  ├── If `nl` exists → [EXTRACT_LINE]  
  │  
  └── If no `nl` but `buffer` has data → [RETURN_LAST_LINE]  
  │  
  └── Else → [CLEANUP]  

[EXTRACT_LINE]  
  │  
  ├── If line extracted successfully → [RETURN_LINE]  
  │  
  └── If allocation fails → [CLEANUP]  

[RETURN_LAST_LINE]  
  │  
  └── Return final line → [CLEANUP]  

[CLEANUP]  
  │  
  └── Free `buffer` → Return `NULL` or error.  
```
***
### State Machine Diagram
```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> CLEANUP: Invalid Input
    INIT --> READ_DATA: Valid Input
    READ_DATA --> CLEANUP: Read Error
    READ_DATA --> PROCESS_BUFFER: EOF/Newline Found
    PROCESS_BUFFER --> EXTRACT_LINE: Newline Exists
    PROCESS_BUFFER --> RETURN_LAST_LINE: No Newline, Buffer Not Empty
    PROCESS_BUFFER --> CLEANUP: Buffer Empty
    EXTRACT_LINE --> [*]: Return Line
    EXTRACT_LINE --> CLEANUP: Allocation Error
    RETURN_LAST_LINE --> [*]: Return Line
    CLEANUP --> [*]: Free Buffer, Return NULL/Error

```

***
Key Notes
* Looping in READ_DATA:

* * Repeatedly reads data until a newline is found or EOF occurs.

* Memory Management:

* * buffer is dynamically allocated, freed, or reset across states.

* Terminal States:

* * RETURN_LINE: Successfully returns a line.

* * CLEANUP: Handles errors or EOF by freeing resources.

This state machine captures the logical flow of get_next_line, including error handling, memory management, and interactions between helper functions.

```mermaid
---
config:
  theme: forest
---
sequenceDiagram
    participant User
    participant get_next_line
    participant read_update_buffer
    participant extract_line
    participant ft_strchr
    participant ft_strdup
    participant ft_substr
    participant ft_strjoin
    participant read
    User->>get_next_line: Call get_next_line(fd)
    alt Invalid fd or BUFFER_SIZE
        get_next_line-->>User: Return NULL
    else Valid
        get_next_line->>get_next_line: Initialize buffer (if NULL)
        get_next_line->>read_update_buffer: Call read_update_buffer(fd, &buffer)
        read_update_buffer->>malloc: Allocate tmp_buf
        alt malloc fails
            read_update_buffer-->>get_next_line: Return NULL
        else
            loop until newline found or EOF
                read_update_buffer->>read: Read into tmp_buf
                alt read error
                    read_update_buffer->>free: Free tmp_buf
                    read_update_buffer-->>get_next_line: Return NULL
                else
                    read_update_buffer->>ft_strjoin: Join buffer and tmp_buf
                    read_update_buffer->>free: Free old buffer
                end
            end
            read_update_buffer->>free: Free tmp_buf
            read_update_buffer-->>get_next_line: Return updated buffer
        end
        alt buffer is NULL
            get_next_line-->>User: Return NULL
        else
            get_next_line->>ft_strchr: Check for newline
            alt newline found
                get_next_line->>extract_line: Call extract_line(&buffer, nl)
                extract_line->>ft_substr: Extract line
                extract_line->>ft_strdup: Duplicate remaining data
                extract_line->>free: Free old buffer
                extract_line-->>get_next_line: Return line
                get_next_line-->>User: Return line
            else if buffer has data (EOF)
                get_next_line->>ft_strdup: Duplicate buffer
                get_next_line->>free: Free buffer
                get_next_line-->>User: Return final line
            else
                get_next_line->>free: Free buffer
                get_next_line-->>User: Return NULL
            end
        end
    end

```
```mermaid
---
config:
  look: handDrawn
  theme: forest
---
flowchart TD
    A["Start: get_next_line(fd)"] --> B{"Valid fd and BUFFER_SIZE?"}
    B -->|No| C["Return NULL"]
    B -->|Yes| D{"Is buffer NULL?"}
    D -->|Yes| E["Initialize buffer to empty string"]
    D -->|No| F["Call read_update_buffer"]
    E --> F
    F --> G{"read_update_buffer success?"}
    G -->|No| H["Free buffer, Return NULL"]
    G -->|Yes| I{"Check for newline (ft_strchr)"}
    I -->|Newline found| J["Call extract_line"]
    J --> K["Extract line up to \n"]
    J --> L["Update buffer with remaining data"]
    J --> M["Return line"]
    I -->|No newline, buffer not empty| N["Return buffer as final line"]
    N --> O["Free buffer, Reset to NULL"]
    I -->|Buffer empty| P["Free buffer, Return NULL"]


```
**Key Annotations**
**Sequence Diagram**

Shows interactions between functions, system calls (read), and memory operations.

Highlights loops (e.g., reading until \n is found).

Tracks error handling (e.g., malloc/read failures).

**Flowchart**

Focuses on high-level logic of get_next_line.

Emphasizes decision points (valid inputs, newline checks).

Shows memory cleanup steps (freeing buffers).

Both diagrams capture the core logic of the code, including static buffer management and line extraction.