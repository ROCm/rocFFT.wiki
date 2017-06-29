## On AMD GPU

in bash: "export HIP_TRACE_API=1" (reset by =0)

Launch your application, then it profiles every HIP APIs, including rocFFT kernels, memory copy and allocation/deallocation.

For more profiling tools, see [Profiling and Debugging HIP Code](https://github.com/GPUOpen-ProfessionalCompute-Tools/HIP/blob/master/docs/markdown/hip_profiling.md#profiling-hip-apis) 

The IR and ISA can be dumped by setting the following environment variable before building and running the app.
 
`export KMDUMPISA=1`

`export KMDUMPLLVM=1`

`export KMDUMPDIR=/path/to/dump`

## On NVIDIA GPU

"nvprof ./your_executable" 
to profile every CUDA runtime invocations including kernels, memory copy.



