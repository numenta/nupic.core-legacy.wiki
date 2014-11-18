This is a work-in-progress re: https://github.com/numenta/nupic.core/issues/224

nupic.core is a c++ project comprising the core algorithms of the Numenta Platform for Intelligent Computing (NuPIC) and uses [CMake](http://www.cmake.org/), a cross-platform build system generator, for automating many of the processes surrounding development.

## Getting Started

### Requirements

- CMake 2.8 (or greater)
- A c++ compiler that supports c++11 features.  One of the following:
  - llvm/clang
  - GNU GCC 4.7 (or greater)
- GNU Make

### Configure

Create a `build` directory in which to run your build configuration, and execute the `cmake` command, providing the path to the source:

```
mkdir -p build/scripts
cd build/scripts
cmake ../../src -DCMAKE_INSTALL_PREFIX=../release
```

The `-DCMAKE_INSTALL_PREFIX=../release` instructs CMake to build Makefiles that install into `../release` when you call `make install` later.  If omitted, the installation prefix is determined by CMake automatically, and by default  will likely be something like `/usr/local`, but may vary between systems.  It is recommended, however, to use an installation prefix that is dedicated to nupic.core and its external dependencies.

### Build

From within the build directory, you can run `make` to build nupic.core, optionally specifying `-jN` where `N` represents the number of parallel build jobs.  This builds everything locally within the build directory.

```
make -j4
```

You may also get verbose output from `make` by setting the `VERBOSE` environment variable, which may be useful in diagnosing build errors or tweaking build flags:

```
VERBOSE=1 make-j4
```

You can quickly test the build by running the unit tests with the `make tests_unit` command:

```
make tests_unit
```

You may also run `make tests_htm` or `make tests_all`, which runs both.  You need not install in order to run the tests!

### Install

Run `make install` to install the result into the installation prefix:

```
make install
```

