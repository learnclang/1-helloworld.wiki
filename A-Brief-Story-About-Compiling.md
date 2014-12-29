Since we are trying to compile our code, it is good to know the things which are happening at the back-end.
* Actually we are trying to convert the high-level language(the source-code we written) to Low-level language(Machine Language)

This process involves four stages and utilizes following 'tools'

1. Pre-processor
2. Compiler
3. Assembler
4. Loader/Linker


### Pre-processor
   It replaces all the include(starts with **_#include_**) files and macros(starts with **_#define_**) with the actual files.

   You can try this by using gcc.

   `c:\>gcc -E helloworld.c > pre.c`

This will create a file pre.c which removes all include and macros and replace actual include file.

[Code with #]--->[preprocessor]--->[code without #]

### Compiler
   Compiler actually takes the pre-processor output and generates assembly source code.
Compiler checks syntax and semantics of the code and shoot error if exists.

`c:\>gcc -S helloworld.c `

This will creates a "helloworld.s" assembler source code.

### Assembler
 It takes the assembly source code and produces an assembly listing with offsets. The assembler output is stored in an object file.

`c:\>gcc -c helloworld.c `

This will create the "helloworld.o" (object file) with the machine codes.

### Loader/Linker 
It takes one or more object files or libraries as input and combines them to produce a single (usually executable) file. In doing so, it resolves references to external symbols, assigns final addresses to procedures/functions and variables, and revises code and data to reflect new addresses (a process called relocation).

`c:\>gcc helloworld.o -lm` 

This will link and create executable, also can provide multiple files and link them together

`c:\>gcc hello1.o hello2.o hello3.o -lm` 


**Summary**


![](http://faculty.cs.niu.edu/~mcmahon/CS241/Images/compile.png)


