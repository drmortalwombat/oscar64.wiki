* My compiled code is really big! What do I do?

`oscar64 -n -dNOFLOAT -dNOLONG` will make it smaller, at the expense of no support for Floats or Longs. The included `-n` will also generate native 6502 code only.