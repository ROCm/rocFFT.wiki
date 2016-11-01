## Using CMake build infrastructure

### CMake Overview

rocFFT does not provide Microsoft Visual Studio project files, makefiles, or any other native build infrastructure for its examples. Instead, the root directory contains a file named CMakeLists.txt. rocFFT uses CMake as a 'master' build system and native build files, such as Visual Studio projects, nmake makefiles, UNIX makefiles, or Mac xcode projects are GENERATED with CMake. CMake is very similar to the autoconf tool 'configure', except it is cross-platform and it integrates many features in addition to building. 
* **NOTE**: Currently, rocFFT only support Linux platform. With CMAKE the native OS build files are GENERATED, so changes made to the native build files are overwritten the next time cmake runs.

[CMake](http://www.cmake.org/) is freely available for download on the web.





Notice: Make sure "BUILD_SHARED_LIBS" is unchecked on the cMake-GUI (which is also by default). rocFFT can only build static library right now due to a compiler issue.  