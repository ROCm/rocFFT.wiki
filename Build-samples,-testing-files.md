## Notice : Before reading this article, please read wiki page "[Build rocFFT library](Build-rocFFT-library.md)" first on the right side. Before your proceed, you must have already build rocFFT library successfully.
The rocFFT library itself and rocFFT samples do NOT have external build dependencies demonstrated here, but the rocFFT test and benchmark programs do have.

## rocFFT's build dependencies

This section is for expert users familiar with managing dependencies.  The CMake can make it easy to manage dependencies by by automatically downloading and building them for you.  If you wish to use pre-compiled dependencies, you can specify to the build system where those dependencies are by defining the following cmake variables:

* Recommend [clang](http://clang.llvm.org/) as the host compiler as ROCM HCC is a folk of clang compiler
* [BOOST_ROOT](http://www.boost.org/)
* [GTEST_ROOT](https://code.google.com/p/googletest/)
* [FFTW_ROOT](http://www.fftw.org/download.html)


#### clang-3.5 (on and before ROCM 1.4) or clang-3.8 (on and after ROCM 1.5)
[clang](http://clang.llvm.org/) is used to compile host CPU code for tests. By default, clang-3.5 is installed on Ubuntu. If not, you can install it with 
```
sudo apt-get update
sudo apt-get install clang-3.x (x is either 5 or 8)
```
Add symlinks with the following: 
```
cd /usr/bin
sudo ln -s clang-3.x clang 
sudo ln -s clang++-3.x clang++
```  


### Boost setup
Boost is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the bootstrap script is run to compile the build engine, then the program_options module should be compiled.  The
 following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to
 subsequently be able to find Boost during its configure step. The {BOOST_ROOT} is the your specified installed boost directory on your machine. If you do not specify, it is /usr/local/ by default. But recommend users to install in another place since it is build with clang. Here I install in BOOST_ROOT = /opt/boost/


1. cd {SOURCE_DIR}/boost_1_62_0
2. sudo ./bootstrap.sh --with-toolset=clang --prefix=/opt/boost (please --help to see more)
3. sudo ./b2 -j 4  --with-program_options --with-serialization --with-filesystem --with-system --with-random --with-regex install

If you use Cmake-gui, hit the "Add Entry" button and add a PATH named BOOST_ROOT and set the value. 
If you use cmake command line, make sure it build with  -DBOOST_ROOT=/opt/boost/

### Googletest setup
Googletest is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the user has the option of compiling with the provided native build files (which for windows are very old), but googletest also comes with it's own set of cmakefiles.  It's recommended to use the cmakefile to generate the googletest binaries, especially for the modern visual studio versions.  These directions are the same across Windows and Linux.  When configuring gtest, it is also recommended to change `gtest_force_shared_crt` to ON, to reduce problems associated with multiple CRT's linked into a single application.  Unfortunately, the gtest cmake files do not define an 'INSTALL' target, so it is necessary to build the gtest binaries first and then copy them in a convenient format for googletest to find, such as in the picture below.  It is also convenient to go ahead and build both 64 and 32 bit libraries, with release/debug builds such that 4 flavors of gtest are available for cmake to discover.  

### FFTW setup
The test binaries from rocFFT use FFTW as the gold version to compare against.  
FFTW is an open-source project and for the Linux platform it is expected for the user to download the source from the [FFTW download site](http://www.fftw.org/download.html) and compile the source. 

Read the [FFT install doc] (http://www.fftw.org/fftw3_doc/Installation-on-Unix.html#Installation-on-Unix) carefully, e.g., during configuration stage you may enable float like this
"./configure --enable-float", since you by default it builds with double precision. You may need to build twice to get both single and double library. 

If you use Cmake-gui, hit the "Add Entry" button and add a PATH named FFTW_ROOT and set the value. 
For example, my FFTW_ROOT = /usr/local/. Make sure libfftw3.a and lifftw3f.a are both in FFTW_ROOT/lib

If you use cmake command line, make sure it build with  -DFFTW_ROOT=/usr/local/

## Benchmarks through rider
rider is in the directory `~/rocFFT-build/clients-build/rider-build/staging`. To get help information
```
cd ~/rocBLAS-build/clients-build/rider-build/staging
./rocfft-rider -h
```
The following is an example for running a particular a FFT of length 1024 benchmark:
```
./rocfft-rider -x 1024 
```
## Google Tests
Run tests with the following:
```
cd ~/rocFFT-build/clients-build/tests-build/staging
./rocfft-test-correctness

## Known issues:
* gcc as the host compiler may not work 
* error: downloading 'http://sourceforge.net/projects/boost/files/boost/1.61.0/boost_1_61_0.tar.bz2/download' failed
That is a server issue. Please try it later or you manually download and install it as instructed above.
* rocFFT can build *.so library. However, some tests fail when linking with *.so. Yet there is no failure when linking with *.a library. This issue needs further investigation. 
* "./clients-build/rider-build/staging/rocfft-rider-d -h" gives 
"rocfft error condition reported:
character conversion failed"
Root: You may have another boost version installed (maybe system boost).
Solution: rebuild and reinstall your boost with clang compiler

