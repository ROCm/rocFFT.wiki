
### 1D

On GPU, a **1D 16-length FFT** is done by FOUR threads (work items in OpenCL term). Usually, a thread block has 64 threads (64 threads is called a weave front), which means a thread block is able to do up to SIXTEEN (=64 /4) **1D 16-length FFT** transforms in parallel. We call this SIXTEEN num_transforms_per_block.  

If there are 3 **16-length vectors** (which means the batch number is THREE), they can be done in one thread block. But if there is 32 **16-length vectors**, it needs TWO thread blocks.

Therefore, if there is only one thread block, each thread takes care of LENGTH_SIZE/FOUR_THREADS segment, each thread starts its memory address at  

` thread_local_id / FOUR_THREADS * LENGTH_SIZE.`

But if there are more than one thread block, we should consider the thread block offset, so each thread starts from

`thread_block_id * num_transforms_per_block * LENGTH_SIZE + thread_local_id / FOUR_THREADS * LENGTH_SIZE`

### 2D

According to FFT definition. The higher dimension FFT can be viewed as number of dimension passes of 1-D FFT.

For example, for a 2-D 32x16 (rows x columns) matrix. In FFT, the data is stored in row-major format by default. Its transform can be done as 32 1D 16-length FFTs and then 16 1D 32-length FFTs or 16 1D 32-length FFTs followed by 32 1D 16-length FFTs. The order does not matter here. Here, we consider the first case: 32 1D 16-length FFTs followed by 16 1D 32-length FFTs. 

Here, we **ONLY** discuss the 32 1D 16-length FFTs.

According to the above, the first 32 1D-16 FFT requires TWO THREAD BLOCKs. Every thread starts from

`thread_block_id * num_transforms_per_block * LENGTH_SIZE + thread_local_id / FOUR_THREADS * LENGTH_SIZE`

Here, we use a more general term STRIDE to describe the sizes in case the matrix is not compact but sparsely stored. For a compact 32x16, STRIDE[0]=1, STRIDE[1]=16, STRIDE[2]=32.

So the formula becomes

`thread_block_id * num_transforms_per_block * STRIDE[1] + thread_local_id / FOUR_THREADS * STRIDE[1]`

However, how about batching. Suppose, we have three 32x16 matrices, then the number of blocks will triple to 6.
But the  offset keeps the same, since the thread_block_id can take care of it. 

`thread_block_id * num_transforms_per_block * STRIDE[1] + thread_local_id / FOUR_THREADS * STRIDE[1]`





  



