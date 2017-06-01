rocFFT is written with HIP and therefore runs on CUDA based GPU and produce correct result. However, rocFFT is not optimized for CUDA.

rocFFT runs NVIDIA GPU Kepler (compute capability 3.0) and above. Fermi (cc 2.x) and older cards are not well supported and not guaranteed. 
As a comparison, the lasted NVIDIA Pascal GPU is with cc 6.2. Fermi cards are not commonly seen nowadays. 

Compute capability 2.x cards and lower only support up to 65535 thread blocks (work groups) which is a rather lower limit for batched execution for FFT where batch count can be very huge. Therefore, we drop the Fermi support.  

