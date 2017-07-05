According to FFT definition. The higher dimension FFT can be viewed as number of dimension passes of 1-D FFT.

For example, for a 2-D 32x16 (rows x columns) matrix, its transform can be done as 32 1D 16-length FFTs and then 16 1D 32-length FFTs or 16 1D 32-length FFTs followed by 32 1D 16-length FFTs. The order does not matter here. Here, we consider the first case: 32 1D 16-length followed by 16 1D 32-length. 

On GPU, a 1D 16-length FFT is done by 4 threads (work items in OpenCL term). Usually a thread block has 64 threads (called a weave front), which means a thread block is able to do 16 (=64/4) such transforms parallelly. 

Therefore, the first 32 1D 16-length only needs (32/16) 2 thread block to finish.    
The batch concept complicated the case. For example, if there are four 32x16 matrices, the batch number is 4 here. 
Then it needs 2 x 4 (batch) = 8 thread blocks.

