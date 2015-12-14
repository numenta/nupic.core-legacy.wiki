# Introduction

> The NuPIC Core C++ library can be built with MinGW GCC and Microsoft (MS) Visual C compilers. The associated Python SWIG nupic.bindings can **ONLY** be built with the MinGW GCC compiler. If you intend to only use the C++ library it is easier to use the MS Visual Studio 2015 Integrated Development Environment (IDE).  

> **BUT** to use the C++ library with the [NuPIC Python](https://github.com/numenta/nupic) project you must build the library with the MinGW-Py GCC tools.

NuPIC's dependency on the Core library can be found here - https://github.com/numenta/nupic/wiki/NuPIC's-Dependency-on-nupic.core

It describes how the C++ library is linked to other languages, such as Python, using SWIG. This makes the NuPIC.Core repository consist of two parts; the main C++ core library, and the SWIG based bindings with other languages.

## Support applications

The NuPIC Core C++ library uses a CMake based system to define build characteristics. With the nupic.bindings SWIG side using Python distutil and setuptools. The [CMake-GUI](http://www.cmake.org/) application can be used to generate MinGW Makefiles, __or__ MS Visual Studio 2015 Win64 solution and project files.

The following applications are required when building the core library, external libraries, and SWIG bindings;

- [CMake](http://www.cmake.org/) - version 3.1+
- [Python 2.7.9+](https://www.python.org/downloads/windows/) - x86-64 version

For building the Python SWIG bindings the following are required;

- [MinGW GCC for Python](https://bitbucket.org/carlkl/mingw-w64-for-python/downloads) - `mingwpy_amd64_vc90.7z` and `libpython-cp27-none-win_amd64.7z`
- [7-Zip](http://www.7-zip.org/) - or any archive manager that can extract from `.7z` file
- [MSYS2](http://sourceforge.net/p/msys2/wiki/MSYS2%20introduction/) - only needed when _rebuilding_ external support libraries with MinGWPy GCC

If you _only_ require the C++ core library -

- [Microsoft Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/visual-studio-2015-downloads-vs) - Community Free edition (or Enterprise edition)

## CMake settings

The following table shows example common CMake-GUI settings for the core library. 

<center>

| Name | Value |
|:---- |:----- |
| Source code | `%NUPIC_CORE%` |
| Binaries | `%NUPIC_CORE%/build/scripts` |
| CMAKE_INSTALL_PREFIX | `%NUPIC_CORE%/build/release` |

</center>

Where `NUPIC_CORE` is an optional environment variable that points to the git cloned directory.

### NuPIC C++ Core and Python bindings

For building all of NuPIC.core you need to use the `MinGW Makefiles` generator. For example;

<pre>
rem Clone the repo
git clone https://github.com/numenta/nupic.core.git
cd nupic.core

rem Run cmake to generator MinGW Makefiles
mkdir build\scripts
cd build\scripts
cmake -G "MinGW Makefiles"
	-DCMAKE_BUILD_TYPE=Debug
	-DCMAKE_INSTALL_PREFIX=..\release
	-DPY_EXTENSIONS_DIR=..\..\bindings\py\nupic\bindings
	..\..

rem Build and install NuPIC.core
mingw32-make -f Makefile install

rem Build and install Python SWIG nupic.bindings
cd ..\..
python setup.py install
</pre>

### NuPIC C++ Core only (via MSVC)

To produce a solution and project files for use with Microsoft Visual Studio, you must use the `Visual Studio 14 2015 Win64` cmake generator.
  
<pre>
rem Clone the repo
git clone https://github.com/numenta/nupic.core.git

rem Run cmake to generator MSVC 2015 solution and project files
cd nupic.core
mkdir build\scripts
cd build\scripts
cmake -G "Visual Studio 14 2015 Win64"
	-DCMAKE_INSTALL_PREFIX=..\release
	-DPY_EXTENSIONS_DIR=..\..\bindings\py\nupic\bindings
	..\..
</pre>

The resulting .sln file can then be loaded into MSVC 2015.

## Build notes

The `%NUPIC_CORE%\.gitignore` file has a rule that ignores any directory called `build/` from Git.

The `%NUPIC_CORE%\appveyor.yml` script file shows how the AppVeyor automated build system progresses through building, packaging, and deployment.

The NuPIC Core C++ library file is split into two files;

- `%NUPIC_CORE%/release/lib/nupic_core_solo.lib` contains _only_ the core library
- `%NUPIC_CORE%/release/lib/nupic_core.lib` contains the core and external support libraries

### MinGWPy GCC

* You must use the `mingwpy_amd64_vc90.7z` toolchain. Other MinGW x64 GCC toolchains do not work.
* The `libpython-cp27-none-win_amd64.7z` must be extracted into your Python 2.7 x64 directory (two .a library files placed into the \libs directory).
* It is convenient to extract the `mingwpy_amd64_vc90.7z` into a `C:\mingwpy` directory.
* After extracting the MinGW GCC 7z archive, your PATH environment variable will then need `C:\mingwpy\bin;` adding to it.
* `mingw32-make` is used with the CMake generated Makefiles.

### Visual Studio 2015

* The `ZERO_CHECK` project can be ignored. And is only used by CMake during the build process. 
* Any changes made to project configurations from within Visual Studio must be carried across to the `src\CMakeLists.txt` file to become permanent changes.  
* Any changes made to `src\CMakeLists.txt` requires a _(re)_-run of CMake / CMake-GUI to configure and generate new Visual Studio project files with those changes. Make sure that Visual Studio is not running when this step occurs.  
* The `%NUPIC_CORE%/build/scripts/nupic_core.sln` solution (v140 platform toolset) has an `ALL_BUILD` project that can rebuild the x64 Release version of the core library and test programs.
* The `INSTALL` project has to be built after building the main library. External libraries (x64 release) are stored in the Git repository, and packaged into the deployed version. The `INSTALL` project copies the binaries, header, and library files into the `%CMAKE_INSTALL_PREFIX%` directory.
* The `PACKAGE` project implements the `src\CmakeLists.txt` file CPack packaging instructions. It takes the post-INSTALL release files and makes a tape archive file (tar format), that is then compressed (gzip format) into a single file. 

## External libraries

The Core library depends on a handful of external libraries that are distributed within the download package.  

The Visual Studio x64 version of these libraries can be found in `%NUPIC_CORE%\external\windows64\lib`, and the MinGW GCC version found in `%NUPIC_CORE%\external\windows64-gcc\lib`.

The following can be used as a guide if you require changes to these pre-built libraries, such as creating Debug versions.

### Obtaining the library sources

The following libraries are embedded into the `%NUPIC_CORE%/lib/nupic_core` library.

| Library | Version | Filename |  Website |
|:------- |:------- |:-------- | :------- |
| APR | **1.5.1** | apr-**1.5.1**-win32-src.zip | https://apr.apache.org/ |
| Apr Util | **1.5.4** | apr-util-**1.5.4**-win32-src.zip | https://apr.apache.org/ |
| Apr Iconv | **1.2.1** | apr-iconv-**1.2.1**-win32-src-r2.zip | https://apr.apache.org/ |
| Cap'n Proto | **0.5.2** | capnproto-c++-win32-**0.5.2**.zip | https://capnproto.org |
| Yaml | **0.1.5** | yaml-**0.1.5**.tar.gz | http://pyyaml.org/wiki/LibYAML |
| Yaml Cpp | **0.3.0** | yaml-cpp-**0.3.0**.tar.gz | https://code.google.com/p/yaml-cpp/ |
| Z Lib | **1.2.8** | zlib-**1.2.8**.tar.gz | http://www.zlib.net/ |

Extract them all into `%NUPIC_CORE%/build` directory. You may need to un-nest some of the directories. 

Note that APR expects certain directory names. Rename the following directories;  

`apr-1.5.1` to `apr`  
`apr-iconv-1.2.1` to `apr-iconv`  
`apr-util-1.5.4` to `apr-util`  

### Building the external libraries

Most of the libraries have a CMakeList.txt file, and possibly older workspace or solution files to convert. A CMakeList.txt file allows the use of the **CMake-GUI** application. Which can make it easy to tweak build variables, e.g. the required update of 'CMAKE_INSTALL_PREFIX' for each library; and advanced options such as compiler settings. Building the Apr-iconv library is _not_ required and can be skipped. 

**Remember to** - setup an appropriate `CMAKE_INSTALL_PREFIX`, set the solution configuration in the Configuration Manager to Release, and in MSVC projects setup a clone configuration of Win32 for **x64**.

If a solution contains an Install project, the install scripts are placed inside a file called `cmake_install.cmake` An INSTALL project in a solution tries to execute the following command;  

> cmake.exe -DBUILD_TYPE=Release -P cmake_install.cmake

This implies that your `%PATH%` environment variable has a directory to the cmake.exe (typically "C:\Program Files (x86)\CMake\bin").

### Apache Portable Runtime (APR) (MSVC only)

apr.dsw and aprutil.dsw workspace files can be imported into Visual Studio 2015. Directory naming allows these solutions to find the apr-iconv projects. With APR we only require the 'apr' project to be built. The 'libapr' project is for a DLL version. And with Apr-util we just need to build the 'apr-util' project.

### Cap'n Proto (MSVC only)

Download version **0.5.2** from https://capnproto.org/capnproto-c++-win32-0.5.2.zip 

The three executable files found in `%NUPIC_CORE%\build\capnproto-tools-win32-0.5.2` should match the corresponding `%NUPIC_CORE%\external\windows64\bin` executable files, and tie in with the external capnp and kj common include directories. 

Install instructions can be found at https://capnproto.org/install.html This is an example Visual Studio Command Prompt line to invoke cmake and generator a solution and project files for Cap'n Proto.

> cd %NUPIC_CORE%\build\capnproto-c++-0.5.2  
> vcvarsall.bat  
> cmake -G "Visual Studio 14 2015 Win64" -DCAPNP_LITE=1 -DEXTERNAL_CAPNP=1 -DCAPNP_INCLUDE_DIRS=..\\..\external\common\include -DCAPNP_LIB_KJ=.\ -DCAPNP_LIB_CAPNP=.\ -DCAPNP_EXECUTABLE="..\capnproto-tools-win32-0.5.2\capnpc-c++.exe"  
 
Building the test programs may halt a full build. But enough will be built for an Install, and finally copy out the new capnp.lib and kj.lib libraries.

### Yaml (MSVC only)

A valid libyaml.sln solution file can be found in directory `yaml-0.1.5\win32\vs2008` A new x64 platform solution can be added to it once imported into Visual Studio 2015. We only need to build the yaml project from this solution.

### Yaml-cpp (MSVC only)  

In CMake-GUI `%NUPIC_CORE%/build/yaml-cpp/` can be used for Source and Build directories. Make sure that MSVC_SHARED_RT is **ticked**, and BUILD_SHARED_LIBS and MSVC_STHREADED_RT are both **not ticked**. When building the solution you may need to `#include <algorithm>` in `src\ostream_wrapper.cpp` 

### Z Lib (MSVC only)  

In `zlib-1.2.8\contrib\vstudio` there are solutions for Visual Studio 9, 10, and 11. The vc11 solution can be used with Visual Studio 2015. A x64 platform solution can be added to this imported solution. The zlibstat is the library we need to overwite z.lib in directory `%NUPIC_CORE%/external/windows64/lib`
