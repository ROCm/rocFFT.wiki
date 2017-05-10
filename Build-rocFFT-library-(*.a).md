

## Operating Systems : Linux only

rocFFT assume AMD's [ROCM](https://radeonopencompute.github.io/) or Nvidia's CUDA has been already installed on your machine. 

ROCM only supports Ubuntu and Fedora. 
 
If ROCM 1.5 and above, Ubuntu 16.04 and above. Notice, Starting from 1.5, ROCM does NOT support Hawaii GPU. 

If ROCM 1.4 and below, Ubuntu 14.02 and above 

Users can install ROCM on Ubuntu by "sudo apt-get install rocm".
By default ROCM will be install in /opt/rocm/. 

## Dependencies
#### CMake 2.8 or later

On Ubuntu you can install [cmake](https://cmake.org/runningcmake/). There are three types of tools: 
**cmake-gui, ccmake and cmake.**

**cmake-gui** is most intuitive (recommended when GUI is available). 

**ccmake** gives a terminal based text similar to the windows GUI (recommended when X windows is not available but users want to see a window). 

**cmake** is entirely command line mode (suitable for scripting). 

In the following, we use **cmake** as the example. If you want to see a configuration window, replace cmake with **ccmake** wherever it appears.    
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

cmake ../rocFFT -DBUILD_LIBRARY=ON -DBUILD_CLIENTS=ON -DHIP_ROOT=/opt/rocm/hip -DCMAKE_BUILD_TYPE=Release 
```
## Build rocFFT library
```
cd ~/rocFFT-build
make -j  
```
## Libraries and include files path

After a successful build, libraries `librocfft-hcc.a` and related headers will be in the directory `rocFFT-build/library-package/lib and rocFFT-build/library-package/include`. To call rocFFT routines you need to link to this library.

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
Hawaii and above.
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