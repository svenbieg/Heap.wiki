<p>
<br />
The usual heap-manager simply connects free blocks to a chain.<br />
<br />
<img src="https://github.com/svenbieg/Heap/assets/12587394/f774c460-4dbd-4032-b1c6-66995ed3b037" /><br />
<br />
If there are many gaps, finding a free block can take many iterations.<br />
<br />
My manager uses <a href="https://github.com/svenbieg/Clusters">Clusters</a> to map gaps by size and by offset.<br />
<br />
<img src="https://github.com/svenbieg/Heap/assets/12587394/c09b244b-989c-4cfa-96dd-5843c279c75c" /><br />
<br />
When allocating, the smallest free block top most of the heap is returned.<br />
<br />
The difficulty was to make the map re-enterable.
Adding a free block to the map can cause an allocation, the opposite when removing.
I got this done by caching releases in free blocks, and by
making allocations passive without moving anything in the map.<br />
<br />
There is still an opportunity to move internal data-structures away from the end of the heap, but i don't need this by now.<br />
</p>
