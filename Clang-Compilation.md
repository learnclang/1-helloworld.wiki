If you followed the steps in [[Preparing your environment|GCC Preparing your environment]], there are just a few packages we will need to install in order to get Clang up and running.

**To install Clang**

1. Run this from a terminal
 
 ```bash
$ sudo apt-get install build-essential llvm clang
```

Once that's done, you should now be able to run `clang`, which will act much like `gcc`.

### Compiling

Now we can compile our file written in [[Writing `hello world`|GCC Writing `hello world`]].

```bash
$ clang hello.c
```

And run it, like so:

```bash
$ ./a.out
Hello, World!
```

#### [`Return Home`](Home)
