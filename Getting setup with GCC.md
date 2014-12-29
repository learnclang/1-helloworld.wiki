![image](https://cloud.githubusercontent.com/assets/2152766/5571500/44e77946-8f8a-11e4-9d08-e34664fd6c8d.png)

A start-to-finish guide to compiling your first program using GCC under Ubuntu 12.04.

**Table of contents**

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Installing Ubuntu](#Installing Ubuntu)
- [Installing GCC](#Installing GCC)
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

I will be running on a Windows machine, 8.1, running Ubuntu 12.04 on a virtual machine via Oracle Virtual Box. To follow along, you'll need Virtual Box and the installation disk of Ubuntu, both of which are free.

- [Download Virtual Box](https://www.virtualbox.org/wiki/Downloads)
- [Download Ubuntu](http://www.ubuntu.com/download/alternative-downloads)

Make sure you get version 12.04 of Ubuntu if you intend on following along with this tutorial. Next, install Virtual Box and run it.

[[https://cloud.githubusercontent.com/assets/2152766/5571552/0f6755ba-8f8b-11e4-9851-5a411cf54fe7.png|width=400px]]

##### Configuring Virtual Box

Choose to create a new virtual machine, using all of the default settings that go with an Ubuntu 64-bit setup. I typically give it a little more memory, such as 2048 mb.

Once the machine have been created, head on into the settings and configure the CD drive to point to the ISO installation disk of Ubuntu.

[[https://cloud.githubusercontent.com/assets/2152766/5571624/e865547a-8f8b-11e4-91e2-6736df3dcff0.png|width=400px]]

##### Running Ubuntu

[[https://cloud.githubusercontent.com/assets/2152766/5571799/fd34f822-8f8d-11e4-94dc-7a1610b3164e.png|width=400px]]

Once you start the machine, pick all the default options and go grab a cup of coffee. Once it's done, it should look something like this.


