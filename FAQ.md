* My compiled code is really big! What do I do?

`oscar64 -n -dNOFLOAT -dNOLONG` will make it smaller, at the expense of no support for Floats or Longs. The included `-n` will also generate native 6502 code only.

***

* printf does not work - why?

Make sure you have Kernal ROM enabled, as it goes through $ffd2. Also, if you have changed VIC banks - nope, sorry.

However, checkout the Charwin module, and remember that sprintf is going to work fine, e.g.:

`    byte str[2];
    sprintf(str, "%u", _currentField+1);
    cwin_putat_string(&cw, 8, 2, str, VCOL_GREEN);`
