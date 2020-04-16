Immix Garbage Collector is a type of mark-region garbage collection algorithm, that splits the heap space into blocks and lines, which make the finding of holes, and the freeing of unused objects faster than traditional mark-sweep or mark-copy algorithms

# Node Layout
## General Node Layout
```js
const TAG_SLOT = 0;
const SIZE_SLOT = 1;
const FIRST_CHILD_SLOT = 2;
const LAST_CHILD_SLOT = 3;
const MARK_SLOT = 4;
```
Nodes in the Immix Garbage Collector differ from regular SVML nodes by including a `MARK` slot for all objects that live in the heap. This slot is required in order for us to resolve circular or multiple references when traversing live nodes.