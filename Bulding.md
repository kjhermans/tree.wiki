How to build the library

There are several things that you can build from this repository. First and foremost, it's the library itself.

`$ git clone http://github.com/kjhermans/tree/`

`$ make clean all` or just
`$ make`

This works only if you should build the library on a Linux system, and provided you have 'make' installed and a C compiler. Oh, and 'perl'. Any other platforms have no official support for now. It might work.
It might not. If you want to build the executables that come with the library, use:

`$ make cmdline`

If you want documentation (provided you have 'doxygen' installed), you type:

`$ make doc`

And if you want to test it, you type:

`$ make test`

Bear in mind that the last test, named 'hell', is dependent on the installation of 'perl' on your system!
But I usually do simply everything in a single stroke - it really doesn't take that long:

`$ make clean archive all cmdline doc test`