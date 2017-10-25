


The error below appears on ROCM 1.6.3 and before.  But no error on ROCM 1.5 and before.
No error on latest ROCM 1.6.4. See instructions: https://github.com/RadeonOpenCompute/ROCm

When linking to *.so or executable, you would observe such errors. We are working on to fix this error.  

invalid addrspace error looks like : 

<unknown>:0:0: in function _ZZ45rocfft_internal_dfn_sp_op_ci_ci_sbcc_2_64_128EN67HIP_kernel_functor_name_begin_unnamed_HIP_kernel_functor_name_end_519__cxxamp_trampolineEP6float2S1_S1_S1_ void (%struct.float2*, %struct.float2*, %struct.float2*, %struct.float2*): invalid addrspacecast

error: <unknown>:0:0: in function _ZZ45rocfft_internal_dfn_sp_op_ci_ci_sbcc_2_64_128EN67HIP_kernel_functor_name_begin_unnamed_HIP_kernel_functor_name_end_519__cxxamp_trampolineEP6float2S1_S1_S1_ void (%struct.float2*, %struct.float2*, %struct.float2*, %struct.float2*): invalid addrspacecast

error: <unknown>:0:0: in function _ZZ45rocfft_internal_dfn_sp_op_ci_ci_sbcc_2_64_128EN67HIP_kernel_functor_name_begin_unnamed_HIP_kernel_functor_name_end_519__cxxamp_trampolineEP6float2S1_S1_S1_ void (%struct.float2*, %struct.float2*, %struct.float2*, %struct.float2*): invalid addrspacecast
