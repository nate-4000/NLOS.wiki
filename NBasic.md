NBasic is an `asm` like language, inspired by both Basic and Assembly.  
All variables are integers.  
***There are no strings.***  
Comments are denoted by `#` or `%`  
Instructions are as follows:

|instruction|parameters|description|
|---|---|---|
|`jmp`|`n`|jump to line number `n`|
|`jif`|`var1` (`<`\|`=`\|`>`) `var2` `n`|jump to line number `n` if `var1` (`<`\|`=`\|`>`) `var2`|
|`vjm`|`var`|jump to the line number with value of `var`|
|`var`|`varname`|create a variable `varname`. variables are initialized with no value, so remember to `set` them.|
|`set`|`varname` `n`|set variable `varname` to `n`|
|`inn`|`varname`|ask the user for a number. only integers.|
|`iov`|`varname`|output the value of `varname`|
|`ios`|`...`|output anything after this.|
|`cpy`|`var1` `var2`|copy the value of `var1` to `var2`|
|`add`|`var` `n`|add `n` to `var`|
|`sbt`|`var` `n`|subtract `n` from `var`|
|`mlt`|`var` `n`|multiply `var` by `n`|
|`div`|`var` `n`|divide `var` by `n`|
|`inc`|`var`|increment `var` by 1. the same as `add var 1`|
|`vad`|`var1` `var2`|add `var2` to `var1`|
|`vsb`|`var1` `var2`|subtract `var2` from `var1`|
|`vml`|`var1` `var2`|multiply `var1` by `var2`|
|`vdi`|`var1` `var2`|divide `var1` by `var2`|
