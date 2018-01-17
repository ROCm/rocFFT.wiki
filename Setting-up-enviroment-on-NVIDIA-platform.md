### Install [CUDA](https://developer.nvidia.com/cuda-downloads) 

### Update and install 

`sudo apt-get update`

`sudo apt-get install hip_nvcc`  

 Notice: DO NOT `sudo apt-get install rocm`
See [here](https://github.com/ROCm-Developer-Tools/HIP/blob/master/INSTALL.md#nvidia-nvcc) for details.

### Verify your installation
`cd /opt/rocm/hip/bin`

`./hipconfig`

It will shows

`== hipconfig`
`HIP_PATH     : /opt/rocm/hip/bin`
`HIP_PLATFORM : nvcc`
`CPP_CONFIG   :  -D__HIP_PLATFORM_NVCC__=  -I/opt/rocm/hip/bin/include -I/usr/local/cuda/include`

add nvcc and `/opt/rocm/hip/bin` in your environment variable


### Configure rocFFT

* nvcc use gcc/g++ as the host compiler instead of clang. On ccmake or cmake-gui (do not use cmake), choose Nvidia as the Platform, choose gcc as the HOST_TOOLCHAIN_NAME. When building boost, use gcc as the compiler instead of clang.

* Recommend download HIP instead of using the /opt/rocm/hip.

* The other configurations are the same as on AMD platform. 



