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