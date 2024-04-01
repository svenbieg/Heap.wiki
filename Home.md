<p>
I'm using
<a href="https://github.com/svenbieg/Clusters">Clusters</a>
to map gaps by size and by offset.<br />
Allocations and deletions are done in constant low time.<br />
Fragmentation is no problem, the heap won't overflow.
</p>

<h2>Creation</h2>

<p>

```
heap_handle_t heap_create(size_t offset, size_t size);
```
A small header get's stored right at the beginning:

```
typedef struct
{
size_t free;
size_t used;
size_t size;
size_t free_block;
block_map_t map_free;
}heap_t;
```
</p>

<br />
<h2>Allocation</h2>

<p>

```
void* heap_alloc(heap_handle_t heap, size_t size);
```
If there is a gap big enough, it is found in the map. Else a new heap_block is created at the end of the heap.<br />
<br />
<img src="https://github.com/svenbieg/Heap/assets/12587394/81f9d9f1-5ee6-4bc7-b3ed-267eda4ee2d6.jpg" width="600" /><br />
<br />
The size and a flag if it is free are stored twice at the head and the foot.<br />
This is neccessary to combine free blocks next to each other.
</p>

<br />
<h2>Deletion</h2>

<p>

```
void heap_free(heap_handle_t heap, void* buf);
```
The block is added to the map and marked free. If there are free blocks left or right of it, those get removed from the map and a combined block is added.
</p>

<br />
<h2>Map</h2>

<p>
Free blocks are sorted by size and by offset.<br />
When allocating from the map, the smallest gap top most of the heap is returned.
</p>

<img src="https://user-images.githubusercontent.com/12587394/47256750-2e75a180-d485-11e8-8fe4-ad181f695690.jpg" style="" /><br />
<a href="https://github.com/svenbieg/Clusters">https://github.com/svenbieg/Clusters</a>

<br />
<h2>Internal Allocation</h2>

<p>
Adding a free block to the map can cause an internal allocation, the opposite when removing.<br />
I've made it by caching releases in free blocks, and by making allocations passive without moving anything in the map.
</p>

<br />
<h2>Implementation</h2>

<p>
I've spent my whole holidays on this memory-manager last year.<br />
A few more days on the weekend and i think it is perfect now.<br />
<br />
Best regards,<br />
<br />
Sven Bieg
</p>