![untitled](https://cloud.githubusercontent.com/assets/2152766/5570865/465a4b0a-8f80-11e4-98dc-03f89ee80f41.gif)

This page contains guidance on how to use [Sublime Text][sublime] for development with C.

To compile and run with Sublime Text, create a new Build System with the following. In a nutshell, the build script says to compile with `clang` upon hitting F7 or CTRL-b, and to *compile and run* with CTRL-SHIFT-b.

For more information on how to set up a build system in Sublime, see here.

- http://docs.sublimetext.info/en/latest/file_processing/build_systems.html

#### Build System

Paste the following into a new build system, replace `clang` with the compiler of your choice; e.g. `gcc`, and name the resulting file `C.sublime-build`.

```json
{
    "cmd": ["clang", "$file", "-o", "${file_base_name}", "-Wall"],
    "selector": "source.c",
    "shell": false,
    "working_dir": "$file_path",
    "variants": [
        {
            "name": "Run",
            "cmd": ["bash", "-c", "clang '${file}' -Wall -o '${file_path}/${file_base_name}' && '${file_path}/${file_base_name}'"]
        }
    ]
}
```

### Linting

Linting means to interactively highlight errors in your code as you go. It's incredibly useful and I encourage you to give it a try if you haven't already. I mean in any programming language, not just C or C++.

To get it up and running with Sublime, you'll need Clang which is really easy to install on Linux but a little more of a chore if you're on Windows so I'll give you the Windows version first.

**To install linting for C in Sublime Text 3**.

1. Install either [MinGW][mingw] or [Visual Studio][vs]
2. [Install Clang][clang]
3. Install [SublimeLinter-contrib-clang][sublime]

[sublime]: https://packagecontrol.io/packages/SublimeLinter-contrib-clang
[vs]: www.visualstudio.com
[mingw]: http://www.mingw.org/
[clang]: http://llvm.org/releases/download.html
[sublime]: http://www.sublimetext.com/3
