## Using CMake build infrastructure

### CMake Overview

rocFFT does not provide Microsoft Visual Studio project files, makefiles, or any other native build infrastructure for its examples. Instead, the root directory contains a file named CMakeLists.txt. rocFFT uses CMake as a 'master' build system and native build files, such as Visual Studio projects, nmake makefiles, UNIX makefiles, or Mac xcode projects are GENERATED with CMake. CMake is very similar to the autoconf tool 'configure', except it is cross-platform and it integrates many features in addition to building. 
* **NOTE**: With CMAKE the native OS build files are GENERATED, so changes made to the native build files are overwritten the next time cmake runs.

[CMake](http://www.cmake.org/) is freely available for download on the web.

## rocFFT's build dependencies

The clFFT library itself contains only one build dependency, but the included test and benchmark programs require several others.  CMake makes it easy to manage dependencies, but they need to be compiled beforehand and proper environment variables declared to point to them.  The build dependencies include
* [Boost]( http://www.boost.org/ )
* [GoogleTest]( https://code.google.com/p/googletest/ )
* [FFTW]( http://www.fftw.org/ )

### Boost setup
Boost is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the bootstrap script is run to compile the build engine, and then the program_options module should be compiled.  The following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to subsequently be able to find Boost during its configure step.

1. pushd c:\code\boost_1_54_0
2. bootstrap.bat
3. b2 -j 4 --with-program_options address-model=64 toolset=msvc-10.0 link=static stage
4. setx BOOST_ROOT c:\code\boost_1_54_0

Linxu directions are the same, except bootstrap is a shell script and the environment variable would be set similar to

1.  export BOOST_ROOT=/usr/local/src/boost_1_54_0

### Googletest setup
Googletest is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the user has the option of compiling with the provided native build files (which for windows are very old), but googletest also comes with it's own set of cmakefiles.  It's recommended to use the cmakefile to generate the googletest binaries, especially for the modern visual studio versions.  These directions are the same across Windows and Linux.  When configuring gtest, it is also recommended to change `gtest_force_shared_crt` to ON, to reduce problems associated with multiple CRT's linked into a single application.  Unfortunately, the gtest cmake files do not define an 'INSTALL' target, so it is necessary to build the gtest binaries first and then copy them in a convenient format for googletest to find, such as in the picture below.  It is also convenient to go ahead and build both 64 and 32 bit libraries, with release/debug builds such that 4 flavors of gtest are available for cmake to discover.  A directory layout like below works well.

![googletest layout](Build.img/gtest.layout.png)

### FFTW setup
The test binaries from rocFFT use FFTW as the gold version to compare against.  FFTW is an open-source project and for the Linux platform it is expected for the user to download the source from the [FFTW download site](http://www.fftw.org/download.html) and compile the source.  CMake will then find all of the appropriate FFTW dependencies and compile rocFFT.  On Linux, the `LD_LIBRARY_PATH` environment variable should point to the path of the binaries, such as /opt/fftw-3.3.3/lib64 to locate the FFTW .so files at runtime.

After all the dependencies have been installed and built, the environment variables should contain at least the minimum set of all the environment variables circled in red below.  CMake works exactly the same way for linux.

![Environment variable setup screen](Build.img/clFFT.env.var.png)

## CMake rocFFT Configuration

With all of the pre-requisite dependencies downloaded, compiled and setup, cmake is the tool to automate the creation of build environments in a cross-platform manner, generating native build files for a respective platform. When launched, it inspects the host computer and searches for all tools, SDKs, libraries, and code necessary to build the project.

CMake ships with several interfaces to help a developer generate native build files. For X/Windows based systems, CMake has a GUI interface called CMake-gui that incorporates the traditional point-and-click conventions of buttons, list boxes, and search boxes (On linux, cmake-gui is typically installed in a seperate package from cmake; search for cmake-gui using the package managers search mechanism). For CLI-based functionality (including CMD from Windows), CMake has a native command-line executable (the GUI is just a wrapper around the command line). The command line executable is useful for scripting purposes, such as might be used with automated and continuous build systems.

The rocFFT source directory contains the initial CMake files necesasary for configuring rocFFT. In the CMake Window, enter the source code and binary URIs as given in the image below and press Configure. You can also use the 'Browse Source ...' and "Browse Build..." buttons to navigate to the source root and binary folder. It is recommended to create subdirectories for both the branch being built and the compiler being used.

![clFFT initialbuild](Build.img/cmake.clFFT.config.initial.png)

As you can see from the filesystem layout, the binary files are built outside of the source code tree.  The /bin directory is a sister directory to the rocFFT source directory, _not a subdirectory_.

![Filesystem build](Build.img/explorer.tree.clFFT.png)

Then, click on the Configure button. This will ask you for your choice of generator. In this example, 'Visual Studio 10 Win64' generator is selected, which generates a build tree for 64bit AMD64 executables. 

![CMake generators](Build.img/cmake.config.compiler.png)

The selected bin directory is descriptive of the generator used, and is convenient to have generated outside of the source tree because it's easy to start a fresh build (just delete the binaries directory). After selecting the generator, CMake examines the system, finding all the project dependencies and properties, which appear red in the properties box.

While CMake finishes configuring the projects, it prints messages in the output log visible in the bottom textbox within the GUI; this states that CMake found the OpenCL and clFFT libraries. If not, CMake prints in red text which libraries or header files are missing. This usually means the environment variables that CMake uses to find dependencies are not set up properly.  After the configure button confirms that it can find all dependencies without error, clicking on the `generate` button will generate the actual build files into the binaries directory specified.

![CMake generators](Build.img/cmake.clFFT.config.dependencies.png)



