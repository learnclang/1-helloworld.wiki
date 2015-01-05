There are many fancy plugins to convert Vim in a complete C/C++ IDE, this guide aims to keep things simple and configure the minimums necessary to compile and execute the helloWorld project.

To compile and run a C program within Vim, we are going to create a Makefile to setup the project build script and rely on `make` to do the heavy lifting for us.

For more information on `make`, see [here](https://www.gnu.org/software/make).

#### Makefile

Create a new file named `Makefile` and copy the following text into it, replace `gcc` by the compiler of your choice.

```Makefile
all: hello.c
hello.c: clean
   gcc ./hello.c -Wall -o ./hello
clean:
   rm -f ./hello
```
Now you can compile the program by calling `make` from the terminal or using the command `:make` from Vim.

> You can also clean any old executable by calling `make clean` at your convenience.

#### Running the executable from Vim

Once compiled, you can run the executable from Vim typing `:!./hello`. Actually `:!` escapes vim commands and `./hello` is the line to execute a sibling file named `hello` (*nix style).

You can generalize the call even further writing something like `:!./%:r`, where `%` is the filename and `:r` is an expansion option to get the root name only.

> `:!%:r.exe` on Windows!?

#### Automating all the things

In order to facilitate things, you can map all of this to a single key (e.g. `<Leader>r`) adding this to your `.vimrc` file.
```vim
map <Leader>r :w<CR>:make<CR>:copen<CR>:!clear&&./%:r<CR>
```