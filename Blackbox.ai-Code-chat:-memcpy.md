# Exploring C's memcpy
## Defined in string.h
Request: _Please explain the usecases of C's memcpy and the mechanism that makes it work._

**BLACKBOXAI**

1. **Array copying**: Commonly used to copy array to array, essential when large arrays are encountered.
 
```c
int src[5] = {1, 2, 3, 4, 5};

int dest[5];

memcpy(dest, src, sizeof(src)); // Copying the entire array

```

2. **Structs and Data Structures** When working with structures, 'memcpy' can be used to copy the entire structure from one instance to another, Particularly useful when one wants to duplicate of 'init' structures.
