# Accuracy Tests

rocfft-test is the functional coverage test of rocFFT. As default, it goes through all enabled tests.
One also could run rocfft-test manually with the options similar to rocfft-rider to verify specific case. 

**Source:** https://github.com/ROCmSoftwarePlatform/rocFFT/tree/develop/clients/tests

**CMake build option:**  BUILD_CLIENTS_TESTS from within the top-level source directory, or build it directly from within the tests directory by specifying an already installed rocFFT library with CMAKE_PREFIX_PATH.

**Check running options:** ./rocfft-test -h

# Performance Tests

## rocfft-rider

rofft-rider benchmarks on a single FFT problem with various configurations. 


**Source:** https://github.com/ROCmSoftwarePlatform/rocFFT/blob/develop/clients/rider/rider.cpp

**CMake build option:**  BUILD_CLIENTS_RIDER from within the top-level source directory, or build it directly from within the rider directory by specifying an already installed rocFFT library with CMAKE_PREFIX_PATH.

**Check running options:** ./rocfft-rider -h

## dyna-rocfft-rider

dyna-rocfft-rider benchmarks on a single FFT problem as well. It provides advanced option to test one problem within single test binary but dynamic loading rocFFT libraries from different builds. And the execution of runs are randomized.

**Source:** https://github.com/ROCmSoftwarePlatform/rocFFT/blob/develop/clients/rider/dyna-rider.cpp

**CMake build option:**  BUILD_CLIENTS_RIDER from within the top-level source directory, or build it directly from within the rider directory by specifying an already installed rocFFT library with CMAKE_PREFIX_PATH.

**Check running options:** ./dyna-rocfft-rider -h


## perf test script

rocfft-perf is the tool to benchmark, plot, and generate performance report of rocFFT with a group of test suites. For each suite, It outputs median value of(time, gflops, roofline).
It is based on rocfft-rider or dyna-rocfft-rider.

**Source:** https://github.com/ROCmSoftwarePlatform/rocFFT/tree/develop/scripts/perf

**Check running options:** ./rocfft-perf overview

**Dependency:** It requires python3, numpy, scipy, pandas, plotly, tex, asymptote. The setup could be:

* python3 and packages:

    sudo apt-get install python3-numpy python3-scipy python3-pandas

* tex:

    wget http://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz 

    tar -xvf install-tl-unx.tar.gz

    cd install-tl-xxxxxxxx

    ./install-tl

    export PATH=${HOME}/tex/bin/x86_64-linux:${PATH}

* asymptote

    sudo apt-get install texinfo

    wget https://cfhcable.dl.sourceforge.net/project/asymptote/2.61/asymptote-2.61.src.tgz

    tar -xvf asymptote-2.61.src.tgz

    cd asymptote-2.61 

    ./configure --prefix=${HOME}/asy && make && make install

    export PATH=${HOME}/asy/bin:${PATH}

* other plot/doc tools might be required

    pip install python-docx --user

    python3 -m pip install dataclasses

    python3 -m pip install plotly==5.1.0

    (plotly 5.1.0 is the minimal required version)

### Examples

* Test 2 builds of rocFFT with rocfft-rider:
```
    ./rocfft-perf run --rider ../build0/clients/staging/rocfft-rider --out ../working_dir/old
    ./rocfft-perf run --rider ../build1/clients/staging/rocfft-rider --out ../working_dir/new
    ./rocfft-perf post ../working_dir/doc ../working_dir/old ../working_dir/new
    ./rocfft-perf html ../working_dir/doc ../working_dir/old ../working_dir/new
```

* Test 2 builds of rocFFT with dyna-rocfft-rider:
```
    ./rocfft-perf run --rider ../rocFFT/build/clients/staging/dyna-rocfft-rider --lib ../build0/library/src/librocfft.so --lib ../build1/library/src/librocfft.so --out ../working_dir/old --out ../working_dir/new/
    ./rocfft-perf post ../working_dir/doc ../working_dir/old ../working_dir/new
    ./rocfft-perf html ../working_dir/doc ../working_dir/old ../working_dir/new
```

# Self Tests