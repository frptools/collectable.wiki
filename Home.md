# Road Map

See the [project board](https://github.com/frptools/collectable/projects) for progress and current priorities.

## 1.0

- Five primary collection types: list, map, set, and sorted variants of the latter two
- Optimisation of the list structure as per [#19](https://github.com/frptools/collectable/issues/19)
- Proper performance testing setup

## Beyond 1.0

- Reactive functional projections, allowing a stack of data structures, each of which are a transformation on the layer above them. Only the top data structure will be modified directly; lower layers will be controlled by transformation functions that can be hot-swapped in-place in order to modify the projected output.
- More data structures
- [Salix](https://github.com/frptools/salix)-based interactive visualisations of every data structure

------

Ideas for additional collection types, mostly able to be backed by other underlying data structures in Collectable.js (some as analogs to Immutable.js, for completeness):

- [ ] Range (sequential vs random)
- [ ] Lazy sequences (relation to the original projections idea?)
- [ ] Queue (standard vs priority)
- [ ] Stack
- [ ] Repeat
- [ ] Record

Other raw data structures for advanced use as needed:

- [ ] AVL tree for when reads are much more frequent than writes
- [ ] Finger tree for more interesting BST-based scenarios
- [ ] Cuckoo filter
- [ ] Suffix tree
- [ ] Splay tree
- [ ] B-tree
- [ ] B+ tree
- [ ] Octree/Quadtree/RTree (spatial querying; [see also](https://en.wikipedia.org/wiki/Spatial_database#Spatial_index))

More ideas for data structures [can be found here](https://en.wikipedia.org/wiki/List_of_data_structures).

WASM may offer some great opportunities for creating much faster versions of the above, without the warts of JavaScript needing to be worked around just to maintain high performance.

I'd love to see Collectable not only become a drop-in alternative to Immutable.js, but even eventually become one of the main players in that space, with functionality that is not available anywhere else.