<h1>Heap</h1>

<p>
The heap is the <b>dynamic memory</b> of the application. It allows the user to <b>allocate</b> and <b>free</b> memory at runtime.<br />
In application-development we have static memory, reserved at build-time and allocated when the application is started.<br />
We also have a stack, which can grow and shrink but not be fragmented.<br />
To support higher languages like C++ we need dynamic memory, that is the heap.
</p>

<img src="https://github.com/svenbieg/Heap/assets/12587394/17045334-242d-482c-8649-7796725b581e" width="600" /><br />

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
size_t map_free;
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
The size and a flag if it is free are stored twice at the head and the foot. This is neccessary to combine free blocks next to each other.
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


<img src="https://github.com/svenbieg/Heap/assets/12587394/9ca68e75-27fc-406d-99a8-b9520d49a619.jpg" /><br />
<a href="https://github.com/svenbieg/Clusters">https://github.com/svenbieg/Clusters</a>

<br />
<h2>Internal Allocation</h2>

<p>
Adding a free block to the map can cause an allocation, the opposite when removing. I've made it by caching releases in free blocks, and by making allocations passive without moving anything in the map.
</p>

<br />
<h2>Implementation</h2>

<p>
I've spent my whole holidays on this memory-manager last year, now it is ready for certification.<br />
<br /><br />
Best regards,<br />
<br />
Sven Bieg
</p>