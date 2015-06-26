How to build the library

There are several things that you can build from this repository. First and foremost, it's the library itself.

`$ make clean all`

Should build the library on a Linux system, provided you have 'make' installed and a C compiler.
If you want to build the executables that come with the library, use:

`$ make cmdline`

If you want documentation, you type:

`$ make doc`

And if you want to test it, you type:

`$ make test`