In your terminal, type the following.

```bash
$ gcc hello.c
```

By default, `gcc` will store the result in a file in the current directory as `a.out`. We can run this file like this.

```bash
$ ./a.out
Hello, World!
```

#### Hello, World!

That's it! We did it! The resulting `a.out` is a binary executable that you could run on any other machine under similar conditions as yours - that is, not Windows, but possibly other distributions Linux and certainly other installations of Ubuntu 12.04.

For more information about where this binary will run, see here:

- [Binary Compatibility](https://github.com/learnclang/current/issues/2)

#### Extra Credit

You can pass a flag to `gcc` to make it output to a custom file.

```bash
$ gcc hello.c -o hello
```

This will produce the file `hello` right next to the source file.

### [`Return Home`](Home)