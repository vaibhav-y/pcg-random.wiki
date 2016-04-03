## Prerequisites
1. A modern C-compiler (GCC 4.8+ or Clang 3.5+ are verified to be working)
2. Patched source code for the pcg-c library. 
[Link to zip](https://github.com/vaibhav-y/pcg-c/archive/master.zip), 
[Patch]()

Taken from the [base pcg-c repository](https://github.com/imneme/pcg-c/), by @imneme

> Almost all the real code is in `include/pcg_variants.h`.  Because the
> individual RNGs have a very small amount of code, they are provided as
> inline functions to allow the compiler the option of inlining them.
> But because C requires there to also be an external definition, the
> `src` directory contains code to build `libpcg_random.a` which provides
> non-inline definitions for all the PCG generators.
> 
> On other systems, it should be straightforward to build a library by
> compiling the files in the src directory.  Or, write your own file giving
> an `extern` declaration for every function you actually use.

### Linux / OS X
The extension should safely build on all linux-based systems. So far this has 
only been tested with `Linux 4.2.0-c9 x86_64 GNU/Linux`

#### Building PCG-C
Quoted straight from the original pcg-c repository:

The code is written in C99-style C with no significant platform dependencies.
On a Unix-style system (e.g., Linux, Mac OS X)

Once you have the patched source, verify everything is working by running the 
C-tests with:
``` bash
make test
```

If there are no errors, i.e. the last 3-4 lines of the output look like so:

```bash
... # Unreadable logs
sh run-tests.sh
Performing a quick sanity check...
All tests succeeded.
```

Building the code by running:
``` bash
make
```

### Windows
Haven't gotten around to this yet. Maybe you can help?