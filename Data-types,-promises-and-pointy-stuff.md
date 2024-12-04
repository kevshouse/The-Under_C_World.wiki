```C
char get_lastLchar(const char *str)
{
size_t i = 0;
while (str[i] != '\0')
{i++;}
return str[i -  1];
}

```
Simple function to return the last character of a string

----

The use of *const* in the function's prototype is a promise that the string passed in will not be modified. In other words, this function says *"I won't alter any string you give me, honest gov!"*

The use of *char* tells us that the function is expecting a pointer to a character, or array of characters, which equates to the same thing in C.
The * before *str* tells us that *str* is a pointer variable. In other words, it stores the address of the first character of the string.
*const* here only applies to the character array, not the pointer itself. We may still modify the pointer to point at a different string (or part thereof).
