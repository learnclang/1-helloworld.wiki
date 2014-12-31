In a fresh Ubuntu environment, there are a few packages we will need to install in order to get Clang up and running.

**To install Clang, from a terminal:**

```bash
$ sudo apt-get install build-essential llvm clang
```

Once that's done, you should now be able to run `clang`, which will act much like `gcc`.

![image](https://cloud.githubusercontent.com/assets/2152766/5587774/93ce754c-90ec-11e4-9f6d-d85568ec9731.png)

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
