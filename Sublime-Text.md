This page contains guidance on one way of using [Sublime Text][sublime] for development with C.

![untitled](https://cloud.githubusercontent.com/assets/2152766/5570865/465a4b0a-8f80-11e4-98dc-03f89ee80f41.gif)

### Overview

Typically, source code is compiled via the terminal, and then executed, but Sublime Text provides the means to perform a "build" directly from within the program. In this guide, we'll setup Sublime Text in such a way that when you run the build-command, the currently edited file will get compiled and then immediately run, so we can witness the results without ever exiting Sublime Text.

- [Sublime Text Build System Reference](http://docs.sublimetext.info/en/latest/file_processing/build_systems.html).


### Setting up a build system

Below you'll find a generic build-system for Sublime Text.

**To create a new build-system**

1. Go to `Tools`
2. `Build System`
3. `Create New Build System`
4. Copy and customise the following template to fit your compiler:
 
  ```json
{
    "cmd": ["bash", "-c", "COMPILER_HERE '${file}' -Wall -o '${file_path}/${file_base_name}' && '${file_path}/${file_base_name}'"],
    "selector": "source.c",
    "shell": false,
    "working_dir": "$file_path"
}
```

Where `COMPILER_HERE` refers to your chosen compiler, such as `gcc`, `clang` or `cl`.

### Linting

Linting means to interactively highlight errors in your code as you go. To get it up and running with Sublime, you'll need a copy of Clang installed which is relatively straightforward to install on Linux, but a little more of a chore if you're on Windows so I'll give you the Windows version first.

**To install linting for C in Sublime Text 3 on Windows**.

1. Install [MinGW][mingw]
1. Install [Clang][clang]
1. Install [SublimeLinter][sublimelinter]
1. Install [SublimeLinter-contrib-clang][sublime]

**To install linting for C in Sublime Text 3 on Ubuntu**

1. Install [Clang][clang]
1. Install [SublimeLinter][sublimelinter]
1. Install [SublimeLinter-contrib-clang][sublime]

[sublimelinter]: https://github.com/SublimeLinter/SublimeLinter3
[sublime]: https://packagecontrol.io/packages/SublimeLinter-contrib-clang
[vs]: www.visualstudio.com
[mingw]: http://www.mingw.org/
[clang]: http://llvm.org/releases/download.html
[sublime]: http://www.sublimetext.com/3
