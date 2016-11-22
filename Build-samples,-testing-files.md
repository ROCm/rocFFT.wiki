## Notice : Before reading this article, please read wiki page "[Build rocFFT library](Build-rocFFT-library.md)" first on the right side. Before your proceed, you must have already build rocFFT library successfully.
The rocFFT library itself and rocFFT samples do NOT have external build dependencies demonstrated here, but the rocFFT test and benchmark programs do have.

## rocFFT's build dependencies

This section is for expert users familiar with managing dependencies.  The CMake can make it easy to manage dependencies by by automatically downloading and building them for you.  If you wish to use pre-compiled dependencies, you can specify to the build system where those dependencies are by defining the following cmake variables:

* Recommend [clang-3.5] (http://clang.llvm.org/) as the host compiler 
* [BOOST_ROOT](http://www.boost.org/)
* [GTEST_ROOT](https://code.google.com/p/googletest/)
* [FFTW_ROOT](http://www.fftw.org/download.html)
* [HIP_ROOT](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP/)

### clang-3.5
Choose clang as your host compiler in cmake-gui or ccmake. 
By default, clang-3.5 should be already installed on your Ubuntu.
If not, you can install it by "sudo apt-get install clang-3.5"


### Boost setup
Boost is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the
 bootstrap script is run to compile the build engine, then the program_options module should be compiled.  The
 following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to
 subsequently be able to find Boost during its configure step. The {INSTALL_DIR} is the installed boost directory on your machine. By default, it is usually /usr/local/. But please make sure. 


1. cd {SOURCE_DIR}/boost_1_62_0
2. ./bootstrap.sh --with-toolset=clang (please --help to see how to compile with clang compiler)
3. b2 -j $(cores) --prefix={INSTALL_DIR} --with-program_options --with-serialization --with-filesystem --with-system --with-regex install
4. export BOOST_ROOT={INSTALL_DIR}/boost_1_62_0

### Googletest setup
Googletest is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the user has the option of compiling with the provided native build files (which for windows are very old), but googletest also comes with it's own set of cmakefiles.  It's recommended to use the cmakefile to generate the googletest binaries, especially for the modern visual studio versions.  These directions are the same across Windows and Linux.  When configuring gtest, it is also recommended to change `gtest_force_shared_crt` to ON, to reduce problems associated with multiple CRT's linked into a single application.  Unfortunately, the gtest cmake files do not define an 'INSTALL' target, so it is necessary to build the gtest binaries first and then copy them in a convenient format for googletest to find, such as in the picture below.  It is also convenient to go ahead and build both 64 and 32 bit libraries, with release/debug builds such that 4 flavors of gtest are available for cmake to discover.  

### FFTW setup
The test binaries from rocFFT use FFTW as the gold version to compare against.  
FFTW is an open-source project and for the Linux platform it is expected for the user to download the source from the [FFTW download site](http://www.fftw.org/download.html) and compile the source. 

Read the FFT install doc carefully, e.g., during configuration stage you may enable float like this
"./configure --enable-float"

If you use Cmake-gui, hit the "Add Entry" button and add a PATH named FFTW_ROOT and set the value. 
my FFTW_ROOT = /user/local/
make sure libfftw3.a and lifftw3f.a are both in FFTW_ROOT/lib


If you use cmake command line, make sure it build with  -DFFTW_ROOT=/user/local/
## CMake rocFFT Configuration

With all of the pre-requisite dependencies downloaded, compiled and setup, cmake is the tool to automate the creation of build environments in a cross-platform manner, generating native build files for a respective platform. When launched, it inspects the host computer and searches for all tools, SDKs, libraries, and code necessary to build the project.

CMake ships with several interfaces to help a developer generate native build files. For X/Windows based systems, CMake has a GUI interface called CMake-gui that incorporates the traditional point-and-click conventions of buttons, list boxes, and search boxes (On linux, cmake-gui is typically installed in a seperate package from cmake; search for cmake-gui using the package managers search mechanism). For CLI-based functionality (including CMD from Windows), CMake has a native command-line executable (the GUI is just a wrapper around the command line). The command line executable is useful for scripting purposes, such as might be used with automated and continuous build systems.

The rocFFT source directory contains the initial CMake files necesasary for configuring rocFFT. In the CMake Window, enter the source code and binary URIs as given in the image below and press Configure. You can also use the 'Browse Source ...' and "Browse Build..." buttons to navigate to the source root and binary folder. It is recommended to create subdirectories for both the branch being built and the compiler being used.

As you can see from the filesystem layout, the binary files are built outside of the source code tree.  The /bin directory is a sister directory to the rocFFT source directory, _not a subdirectory_.

The selected bin directory is descriptive of the generator used, and is convenient to have generated outside of the source tree because it's easy to start a fresh build (just delete the binaries directory). After selecting the generator, CMake examines the system, finding all the project dependencies and properties, which appear red in the properties box.

While CMake finishes configuring the projects, it prints messages in the output log visible in the bottom textbox within the GUI; this states that CMake found the required libraries. If not, CMake prints in red text which libraries or header files are missing. This usually means the environment variables that CMake uses to find dependencies are not set up properly.  After the configure button confirms that it can find all dependencies without error, clicking on the `generate` button will generate the actual build files into the binaries directory specified.

![](/home/tim/Pictures/cmakefft.png)

Notice: Make sure "BUILD_SHARED_LIBS" is unchecked on the cMake-GUI (which is also by default). rocFFT can only build static library right now due to a compiler issue.  