# charmap()

This function can be used to remap characters within a string using a given offset.

## Example:
`#define underline(x) \
""\
#pragma charmap(1, 129, 127)\
x\
#pragma charmap(1, 1, 127)`



