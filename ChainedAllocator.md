ChainedAllocator is a memory allocator which uses an internal linked list to create an allocation of arbitrary size by chaining several blocks from the underlying BlockAllocator.
. For an allocation of size which is less than the underlying block size, a single block is allocated and the user have access to the entire block.
. For an allocation bigger than the underlying block size, several blocks are chained, where each block contains a pointer to the next block in the list.

if block size is B, 1/B of the block is wasted on overhead, which limits the maximum wasted memory for this allocator NUM_BLOCKS / BLOCK_SIZE, so for 100K blocks for 20 ints, 100K/20=5K ints will be wasted on overhead.

Access time is linear (like a linked list), so this allocator is not good for random access - but if you always need to write and read the entire allocated memory, this is a simple and efficient allocator.

=== When to use ChainedAllocator
* Because your memory is inherently a linked list, ChainedAllocator should be used only if you will not have excessive random access into the memory. typically this is useful if you set and get the entire memory array using setInts/getInts when accessing it.
* The memory efficiency of this allocator is very high, for a block of size K, 1/K is wasted for each block, so 100 * 1/k percents is the maximum total memory wasted on the allocator overhead.


![Chained Allocator](http://files.firefang.net/banana/Chained%20Allocator.png)
