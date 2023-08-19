<p>
My memory-manager uses <a href="https://github.com/svenbieg/Clusters">Clusters</a> to map gaps by size and by offset.<br />
When allocating, the smallest free block top most of the heap is returned.
<br />
<img src="https://github.com/svenbieg/Heap/assets/12587394/20f9e75f-6bd3-4a2b-8b9d-996acca5416f" /><br />
<br />
The difficulty was to make the map re-enterable.
Adding a free block to the map can cause an allocation, the opposite when removing.
I've made it by caching releases in free blocks, and by
making allocations passive without moving anything in the map.<br />
</p>
