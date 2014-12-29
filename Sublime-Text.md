![untitled](https://cloud.githubusercontent.com/assets/2152766/5570865/465a4b0a-8f80-11e4-98dc-03f89ee80f41.gif)

This page contains guidance on how to use [Sublime Text][sublime] for development with C.

- Compiling
  - [Compiling with Clang](#compiling-with-clang)
  - Compiling with GCC
  - Compiling with MinGW

### Compiling with Clang

To compile and run with Sublime Text, create a new Build System with the following.

**C.sublime-build**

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

In a nutshell, it says to compile with `clang` upon hitting F7 or CTRL-b, and to *compile and run* with CTRL-SHIFT-b.


[sublime]: http://www.sublimetext.com/3
