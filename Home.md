<p>
<br />
The usual heap-manager simply connects free blocks to a chain.<br />
<br />
<img src="https://github.com/svenbieg/Heap/assets/12587394/9ee4317e-0e3c-4156-bab5-098153f8a99d" /><br />
<br />
If there are many gaps, finding a free block can take many iterations.<br />
<br />
My manager uses <a href="https://github.com/svenbieg/Clusters">Clusters</a> to map gaps by size and by offset.<br />
<br />
<img src="https://github.com/svenbieg/Clusters/assets/12587394/83a99006-73d0-48ec-9e7c-33da98c36093" /><br />
<br />
When allocating, the smallest free block top most of the heap is returned.<br />
<br />
The difficulty was to make the map re-enterable.<br />
Adding a free block to the map can cause an allocation, the opposite when removing.<br />
I got this done by caching releases in free blocks, and by<br />
making allocations passive without moving anything in the map.<br /> 
</p>
