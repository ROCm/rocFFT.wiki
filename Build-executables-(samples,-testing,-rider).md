## Notice : Before reading this article, please read wiki page "[Build rocFFT library](Build-rocFFT-library.md)" first on the right side. Before your proceed, you must have already build rocFFT library successfully.
The rocFFT library itself and rocFFT samples do NOT have external build dependencies demonstrated here, but the rocFFT test and benchmark programs do have.

## rocFFT's build dependencies

This section is for expert users familiar with managing dependencies.  The CMake can make it easy to manage dependencies by by automatically downloading and building them for you.  If you wish to use pre-compiled dependencies, you can specify to the build system where those dependencies are by defining the following cmake variables:

* Recommend [clang](http://clang.llvm.org/) as the host compiler as ROCM HCC is a folk of clang compiler
* [BOOST_ROOT](http://www.boost.org/)
* [GTEST_ROOT](https://code.google.com/p/googletest/)
* [FFTW_ROOT](http://www.fftw.org/download.html)


#### clang-3.5 (on and before ROCM 1.4) or clang-3.8 (on and after ROCM 1.5)
[clang](http://clang.llvm.org/) is used to compile host CPU code for tests on AMD platform. By default, clang-3.x is already installed on Ubuntu. If not, you can install it with 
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


#### Boost
[Boost](http://www.boost.org/) is used in the rocFFT tests. To install Boost you need to download source code from [http://www.boost.org/users/download](http://www.boost.org/users/download). Boost  needs to be compiled by the user.  After extracting into the desired {SOURCE_DIR}, the bootstrap script is run to compile the build engine, then the program_options module should be compiled.  The following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to subsequently be able to find Boost during its configure step. The {INSTALL_DIR} is specified as /usr/local, and the number of cores is -j 2. You can use alternative values. You can also get more information by running  ./bootstrap.sh --help  and   ./b2 --help. 
```
cd {SOURCE_DIR}/boost_1_63_0
sudo ./bootstrap.sh --with-toolset=clang --prefix=/usr/local
sudo ./b2 -j 2 --with-program_options --with-serialization --with-filesystem --with-system --with-regex --with-random install
export BOOST_ROOT=/usr/local
```

#### Googletest 
Tests use the [Googletest](https://code.google.com/p/googletest/) framework. If you do not specify the GTEST_ROOT configuration variable in cmake, then the cmake build system will download and build it's own copy of Googletest. If you specify GTEST_ROOT, that copy of Googletest will be linked instead.

Googletest is provided in source form. If you supply your own Googletest framework, it is recommended that
you compile with the same clang host CPU compiler used to build tests.  

#### FFTW setup
The test binaries from rocFFT use FFTW as the gold version to compare against.  
FFTW is an open-source project and for the Linux platform it is expected for the user to download the source from the [FFTW download site](http://www.fftw.org/download.html) and compile the source. 

Read the [FFT install doc](http://www.fftw.org/fftw3_doc/Installation-on-Unix.html#Installation-on-Unix) carefully, e.g., during configuration stage you may enable float like this
```
./configure --enable-float
sudo make
sudo make install
```  
since you by default it builds with double precision. You may need to build twice (one with and one without) to get both single and double library. 

If you use Cmake-gui, hit the "Add Entry" button and add a PATH named FFTW_ROOT and set the value. 
For example, my FFTW_ROOT = /usr/local/. Make sure libfftw3.a and lifftw3f.a are both in FFTW_ROOT/lib

If you use ccmake (command line mode of cmake-gui), make sure it build with  -DFFTW_ROOT=/usr/local/

## Cmake Configure examples when building samples, testing, riders beyond only building library (*.a).
```
cd ~/rocBLAS-build/
cmake ../rocFFT -DBUILD_LIBRARY=ON -DBUILD_CLIENTS=ON -DHIP_ROOT=/opt/rocm/hip -DCMAKE_BUILD_TYPE=Release  -DBUILD_CLIENTS_BENCHMARKS=ON -DBUILD_CLIENTS_RIDER=ON -DBUILD_CLIENTS_SAMPLES=OFF -DBUILD_CLIENTS_SELFTEST=OFF -DBUILD_CLIENTS_TESTS=OFF -DBOOST_ROOT=/usr/local
```
by turning each options ON/OFF, you enable/disable each feature. The feature names explains.  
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
```
## Samples
Samples are in the directory `~/rocFFT-build/clients-build/samples-build`.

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

