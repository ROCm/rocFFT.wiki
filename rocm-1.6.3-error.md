The message below appears on ROCM 1.6.3 and before, but is fixed in ROCM 1.6.4 and ROCM 1.7. See these instructions on upgrading your ROCM stack: https://github.com/RadeonOpenCompute/ROCm

When linking *.so or executable, you observe:

> invalid addrspace error :
> <unknown>:0:0: in function _ZZ45rocfft_internal_dfn_sp_op_ci_ci_sbcc_2_64_128EN67HIP_kernel_functor_name_begin_unnamed_HIP_kernel_functor_name_end_519__cxxamp_trampolineEP6float2S1_S1_S1_ void (%struct.float2*, %struct.float2*, %struct.float2*, %struct.float2*): invalid addrspacecast
> error: <unknown>:0:0: in function _ZZ45rocfft_internal_dfn_sp_op_ci_ci_sbcc_2_64_128EN67HIP_kernel_functor_name_begin_unnamed_HIP_kernel_functor_name_end_519__cxxamp_trampolineEP6float2S1_S1_S1_ void (%struct.float2*, %struct.float2*, %struct.float2*, %struct.float2*): invalid addrspacecast
> error: <unknown>:0:0: in function _ZZ45rocfft_internal_dfn_sp_op_ci_ci_sbcc_2_64_128EN67HIP_kernel_functor_name_begin_unnamed_HIP_kernel_functor_name_end_519__cxxamp_trampolineEP6float2S1_S1_S1_ void (%struct.float2*, %struct.float2*, %struct.float2*, %struct.float2*): invalid addrspacecast
