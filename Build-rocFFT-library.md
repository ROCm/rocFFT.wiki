

## Operating Systems : Linux only

rocFFT assume [AMD's ROCM] (https://radeonopencompute.github.io/)  or Nvidia's CUDA has been already installed on your machine. 

ROCM only supports Ubuntu and Fedora. Users can install ROCM on Ubuntu by "sudo apt-get install rocm".
By default ROCM will be install in /opt/rocm/. 

## Dependencies
#### CMake 2.8 or later

rocFFT does not provide Microsoft Visual Studio project files, makefiles, or any other native build infrastructure for its examples. Instead, it includes a file named CMakeLists.txt in the root directory, and  uses CMake as a 'master' build system to GENERATE native build files, such as Visual Studio projects, nmake makefiles, UNIX makefiles, or Mac xcode projects.
* **NOTE**: CMake is very similar to the autoconf tool 'configure', except it is cross-platform and it integrates many features in addition to building. With CMake the native OS build files are GENERATED, so changes made to the native build files are overwritten the next time CMake runs.

On Ubuntu you can install [cmake](https://cmake.org/runningcmake/), cmake-gui, and ccmake with the following:
```
sudo apt-get update
sudo apt-get install cmake
sudo apt-get install cmake-gui
sudo apt-get install cmake-curses-gui
```

## Installation

Clone rocFFT with the following. Here it is assumed you will clone rocFFT into the directory ~/rocFFT. You can choose to clone into any directory of your choice. 
```
cd ~
git clone https://github.com/RadeonOpenCompute/rocFFT.git
git checkout master (by default, or develop branch if you want) 
```

## Configure
Configure using ccmake with the following:
```
mkdir ~/rocFFT-build
cd ~/rocFFT-build

ccmake ../rocFFT -DBUILD_LIBRARY=ON -DBUILD_CLIENTS=ON -DHIP_ROOT=/opt/rocm/hip -DCMAKE_BUILD_TYPE=Release 
```
## Build rocFFT library
```
cd ~/rocFFT-build/library-build
make -j  
```
## Libraries and include files path

After a successful build, libraries `librocfft-hcc.a` and related headers will be in the directory `rocBLAS-build/library-package/lib and rocBLAS-build/library-package/include`. To call rocFFT routines you need to link to this library.

### Recommended environment variables
It is recommended that the following environment variables be set: HIP_PATH = /opt/rocm/hip, HCC_HOME = /opt/rocm/hcc, PATH = $PATH:/opt/rocm/bin, LD_LIBRARY_PATH = $LD_LIBRARY_PATH:opt/rocm/lib. 

If you are using Bash shell you can do this be adding the following to ~/.bashrc, and then running `source ~/.bashrc`.
```
export HIP_PATH=/opt/rocm/hip
export HCC_HOME=/opt/rocm/hcc
export PATH=$PATH:/opt/rocm/bin

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:opt/rocm/lib
```

### Required GPUs: [ROCM compatible GPUs](https://radeonopencompute.github.io/install.html)

Initially, rocFFT optimization target is Fiji GPU, but runs on Hawaii GPUs too. 
If users' GPU is Fiji, users do not need to do anything. 
If Hawaii, as required by HIP, users need to define an environment variable
"ROCM_TARGET=hawaii".

## Known issues:
* As shown similarly in rocBLAS [Issue #64](https://github.com/RadeonOpenCompute/rocBLAS/issues/64)
The bug is introduced in ROCM 1.4. You need to change the HIP source file manually, which is  
in  "/opt/rocm/hip/include/hip/hcc_detail/hip_vector_types.h" where
the definition of float2 and other vector types are commented out by "#if 0" in line 35.
Please change "0" to "`__HCC__`". Hope this bug can be fixed in ROCM 1.5