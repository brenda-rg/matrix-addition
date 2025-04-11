Name: Brenda Rojas

## Answer the following questions:

>**1. How many total thread blocks do we use?**<br>
>- dim/block
>- 1000/16 = 62.5 (63 rounded)
>- 63 x 63 = 3969 blocks
>- We use 3969 thread blocks

>**2. Are all thread blocks full? That is, do all threads in the thread block have data to operate on?**<br>
>- Not all thread blocks are full.
>- 16 x 16 = 256 threads in each block
>- However 1000 x 1000 is not a perfect multiple of the block size. Thus the last block will only process the remainder of the elements from the matrix which would be less than the theads in the block.

>**3. How can this basic Matrix Addition program be improved? (What changes do you think can be made to speed up the code?)**<br>
>- We can partition the matrix into sub-matrices and use the shared memory such that we process a sub-matrix in each block instead and return the result to the global memory instead.(Use a reduction tree). I think this would make memory accesses faster.
>- I could also do the calculation for the index inside of the if before the writing to the ouput matrix. This would remove the need to perform the same calculation multiple times, which might speed it up since it would only need to access the value in the variablie instead.