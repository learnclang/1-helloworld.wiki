### Compilation with Visual Studio's "cl"

**Launching the Developer Command Prompt**

Launch the `Developer Command Prompt for VS2013` tool, located under the `Start button`.
It can be found under the `Start button` -> `Visual Studio 2013` -> `Visual Studio Tools` or directly under
```
C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools\Shortcut
```

**Compiling**

Go to the location where you saved the `hello.c` file and compile it using the `cl` compiler, by typing the following the in Developer Command Prompt:
```
cd \src
cl helloworld.c
```

**Running the compiled code**

If all went well, you can run your newly created application by executing the `helloworld.exe` file which was created.

```bash
C:\src\helloworld.exe
```

