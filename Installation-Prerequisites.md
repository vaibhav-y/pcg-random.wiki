## Prerequisites
1. A modern C-compiler (GCC 4.8+ or Clang 3.5+ are verified to be working)
2. Patched source code for the pcg-c library. 
[Link to zip](https://github.com/vaibhav-y/pcg-c/archive/master.zip), 
[Patch](https://github.com/vaibhav-y/pcg-random/wiki/Installation-Prerequisites#patchfile)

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


***


### Patchfile
For commit: [c48cb7b2@vaibhav-y/pcg-c](https://github.com/vaibhav-y/pcg-c/commit/c48cb7b205b0b42ce33c702a78a03796652e273b)
``` patch
diff --git a/Makefile b/Makefile
index dddea44..1977c3a 100644
--- a/Makefile
+++ b/Makefile
@@ -30,8 +30,8 @@ all:
 PREFIX = /usr/local
 
 install: all
-	install src/libpcg_random.a $PREFIX/lib
-	install -m 0644 include/pcg_variants.h $PREFIX/include
+	install src/libpcg_random.a $(PREFIX)/lib
+	install -m 0644 include/pcg_variants.h $(PREFIX)/include
 
 test:   all
 	cd test-low; $(MAKE) test
diff --git a/extras/entropy.c b/extras/entropy.c
index 7d762ed..d3df1a7 100644
--- a/extras/entropy.c
+++ b/extras/entropy.c
@@ -61,17 +61,17 @@
 
 #if HAVE_DEV_RANDOM 
 /* entropy_getbytes(dest, size):
- *     Use /dev/random to get some external entropy for seeding purposes.
+ *     Use /dev/urandom to get some external entropy for seeding purposes.
  *
  * Note:
- *     If reading /dev/random fails (which ought to never happen), it returns
+ *     If reading /dev/urandom fails (which ought to never happen), it returns
  *     false, otherwise it returns true.  If it fails, you could instead call
  *     fallback_entropy_getbytes which always succeeds.
  */
 
 bool entropy_getbytes(void* dest, size_t size)
 {
-    int fd = open("/dev/random", O_RDONLY);
+    int fd = open("/dev/urandom", O_RDONLY);
     if (fd < 0)
         return false;
     int sz = read(fd, dest, size);
diff --git a/src/Makefile b/src/Makefile
index 338c7f7..1e9da4e 100644
--- a/src/Makefile
+++ b/src/Makefile
@@ -5,7 +5,7 @@ OBJS = pcg-advance-8.o pcg-advance-16.o pcg-advance-32.o pcg-advance-64.o \
        pcg-global-32.o pcg-global-64.o
 
 CPPFLAGS += -I../include
-CFLAGS += -O3
+CFLAGS += -O3 -fPIC
 CFLAGS   += -std=c99
 
 all: libpcg_random.a
```