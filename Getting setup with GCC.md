![image](https://cloud.githubusercontent.com/assets/2152766/5571500/44e77946-8f8a-11e4-9d08-e34664fd6c8d.png)

A start-to-finish guide to compiling your first program using GCC under Ubuntu 12.04.

**Table of contents**

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Installing Ubuntu](#Installing Ubuntu)
- [Writing `hello world`](#Writing our `hello world` software)
- [Compile and link `hello world`](#Compile and Link)

#### Introduction

Rather than try and configure your personal environment, I'll be going through setting up a new environment using a virtual machine. The virtual machine will be running a freshly installed Ubuntu 12.04. This way, there should be little difference between your results and those shown here.

So, if you're ready to rumble, let's go!

#### Prerequisites

In this guide I will walk you through the installation and compilation of your first program using [GCC][]. I will first walk you through the installation of Ubuntu 12.04 on a virtual machine, just so we're all on the same page, and then move onto how to install and configure [GCC][].

[GCC]: https://gcc.gnu.org

This guide applies to:

- Windows
- Linux
- OSX

#### Installing Ubuntu

I will be running on a Windows machine, 8.1, running Ubuntu 12.04 on a virtual machine via Oracle Virtual Box, but the same will apply to any of the aforementioned platforms. To follow along, you'll need Virtual Box and the installation disk of Ubuntu, both of which are free.

- [Download Virtual Box](https://www.virtualbox.org/wiki/Downloads)
- [Download Ubuntu](http://www.ubuntu.com/download/alternative-downloads)

Make sure you get version 12.04 of Ubuntu if you intend on following along with this tutorial. Next, install Virtual Box and run it.

[[https://cloud.githubusercontent.com/assets/2152766/5571552/0f6755ba-8f8b-11e4-9851-5a411cf54fe7.png|width=400px]]

##### Configuring Virtual Box

Choose to create a new virtual machine, using all of the default settings that go with an Ubuntu 64-bit setup. I typically give it a little more memory, such as 2048 mb.

Once the machine have been created, head on into the settings and configure the CD drive to point to the ISO installation disk of Ubuntu.

[[https://cloud.githubusercontent.com/assets/2152766/5571624/e865547a-8f8b-11e4-91e2-6736df3dcff0.png|width=400px]]

##### Running Ubuntu

Once you start the machine, pick all the default options and go grab a cup of coffee. Once it's done, it should look something like this.

[[https://cloud.githubusercontent.com/assets/2152766/5572310/74602a06-8f94-11e4-8375-f5d5d6f1c882.png|width=400px]]

#### Installing the virtual machine utilities

At first, you'll notice that your cursor lags a little bit and that the refresh rate is close to 12 fps. A virtual machine host such as Virtual Box and VMWare Workstation both ship with drivers for the client that enables various accelerations, mainly to enhance the interactivity of the cursor and refresh rate.

Let's install this now.

1. In Virtual Box, under Devices
2. Select `Insert Guest Additions CD Image`
3. Ubuntu should prompt you for your password, enter it
4. Next, it will ask you if you would like to auto-run the CD, click yes.

If for some reason it fails, un-mount the CD and repeat steps 1-4 to try again.

That's it, Ubuntu has been installed. Now let's move on to installing GCC, our compiler.

#### Writing our `Hello, World` application

As it happens, Ubuntu already comes with GCC installed, so all we need now is our source.

In a terminal.

```bash
$  nano hello.c
```

Now paste the following source code.

```bash
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

Exit `nano` by hitting CTRL-x followed by `y` to save the file. Then compile it.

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

For extra credit, you can pass a flag to `gcc` to make it output to a custom file.

```bash
$ gcc -o hello hello.c
```

This will produce the file `hello` right next to the source file.