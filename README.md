# Files #
* mymalloc.c, mymalloc.h, Makefile: Self explanatory.
* mytap.c, mytap.h: Used for the first test program. Their innards are
unimportant.
* test.c: A simple test program that performs a few allocations and
deallocations, checking for memory corruption or leaks.
* test2.c: A second test program. Constructs, traverses, and frees a linked list.

# Building #
The default make target will build all three executables with optimizations
enabled. `make debug` will build all three executables with assertions and
additional debugging output enabled.

After building, `make test` will run the test files. `mallocdrv`'s output
will be truncated to just the important bits. Note that the tests will pause
while the second program waits for input. Simply input some numbers (one per
line) and enter -1 when finished.

`make clean` will remove all object files and executables created during
the build.
