We divide small or large according to if a vector size is able to fit the shared memory (LDS in OpenCL term) or not (64K) on Fiji Nano. For a single complex precsion, this switch is 4096. So, here we define a vector size less equal 4096 as small, bigger than 4096 as large. 

### Small 1D
We use a 16-point FFT (vector size 16) as the example. 

On GPU, a **1D 16-point FFT** is done by 4 threads (work items in OpenCL term). Usually, a thread block has 64 threads (64 threads is called a weave front), which means a thread block is able to perform up to 16 (=64 /4) **1D 16-point FFT** transforms in parallel. 

If there are 3 **16-point vectors** (the batch number is 3), they can be done in one thread block. But if there is 32 **16-point vectors**, it needs 2 thread blocks.

Practically, the max number of transforms allowed in one thread block is determined by shared memory size and occupancy ,and usually is obtained by tuning.  

### large 1D

Beyond 8192, a vector cannot fit shared memory and thus must break into multiple kernels. For example, 8192 can be break into 64(row)*128(cols) 2D matrix. The large 1D vector problem is thus viewed as a 2D matrix problem. 

If we view this 2D matrix as row-major format. (Viewing as the column major is similar but row-major is a common practice). The first row 128 elements are consecutively stored in memory. The column elements have a stride 128. 
The large 1D problem is algorithmically solved by, step 1) perform 128 64-point FFTs, step 2), perform 64 128-point FFTs; step 3) transpose into a 128*64 matrix. A variant is exchanging step 2  and step 3. However, the output must be a 128*64 matrix by the algorithm.

Unfortunately, in step 1, the data would be read in a non-coalescing way. Therefore, we either read the data into shared memory or transpose the matrix first to make a column-major one to overcome this memory non-coalescing issue.
 
Notice, if 

  


Its transform can be done as 32 1D 16-length FFTs and then 16 1D 32-length FFTs or 16 1D 32-length FFTs followed by 32 1D 16-length FFTs. The order does not matter here. Here, we consider the first case: 32 1D 16-length FFTs followed by 16 1D 32-length FFTs. 





  



