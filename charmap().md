# charmap()

This function can be used to remap characters within a string using a given offset.

## Example:
The following example will add 128 ($80) to any given string.
### Macro definition:
```
#define underline(x) \
""\
#pragma charmap(1, 129, 127)\
x\
#pragma charmap(1, 1, 127)
```
### Usage:
`const char TXT_EN_TASK_LIST_HEADER[] = underline("  Task  ");`




