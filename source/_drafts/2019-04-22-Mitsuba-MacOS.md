---
title: How to compile Mitsuba on MacOS Mojave 10.14 - 在MacOS Mojave 10.14下如何编译Mitsuba
date: 2019-04-22 21:21:39
tags:
  - CG
  - Course
  - English
  - Tutorial
categories:
	- [Course, CG Course]
---

This is part of the mid-term project for PKU's CG course.

It took me ~1H to fix all the problems while compiling Mitsuba. Due to lack of tutorials on how to compile Mitsuba on Mac (which is simple but tedious), I write this article.
<!-- more -->

## Instructions

1. run the following codes line by line.

```bash
git clone https://github.com/mitsuba-renderer/mitsuba
cd mitsuba
cp ./build/config-macos10.12-clang-x86_64.py config.py
2to3 -w ./build/SConscript.install
2to3 -w ./build/SConscript.configure
git clone https://github.com/mitsuba-renderer/dependencies_macos
mv dependencies_macos dependencies
```

1. edit config.py: find `MacOSX10.12.sdk` and replace them with `MacOSX10.14.sdk` or whatever match your XCode SDK version. (You can check it by entering `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/` folder. Xcode needed.)

2. Run `scons` in `mitsuba` folder. Compiling should start now.


## Some errors I met during my trials
1. `Implicit dependency 'dependencies/lib/libHalf.dylib' not found, needed by target`
    Solution: You should check whether your `dependencies_macos` is downloaded from GitHub or from [repo in mitsuba official site](https://www.mitsuba-renderer.org/repos/dependencies_macos). The right source is from GitHub.

1. Other errors like this one:

    ```bash
    clang: warning: no such sysroot directory: '/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk' [-Wmissing-sysroot]
    clang: warning: optimization flag '-freorder-blocks' is not supported [-Wignored-optimization-argument]
    warning: include path for stdlibc++ headers not found; pass '-stdlib=libc++' on the command line to use the libc++ standard library instead [-Wstdlibcxx-not-found]
    .sconf_temp/conftest_0.cpp:1:10: fatal error: 'sstream' file not found
    #include <sstream>
             ^~~~~~~~~
    1 warning and 1 error generated.
    scons: Configure: no
    ```

    This is because I downloaded the source code from official site rather than GitHub. You should try the latter.


## Reference
https://github.com/mitsuba-renderer/mitsuba/issues/33