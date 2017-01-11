# Road Map

## Initial Release

The first release is primarily about the RRB tree implementation to provide a superior persistent vector implementation. 

- Persistent vector trie utilising [RRB tree](https://infoscience.epfl.ch/record/169879/files/RMTrees.pdf) algorithm.
- Poor-man's immutable `Map` and `Set` structures, using simple internal ES6 maps and sets instead of proper persistent techniques. Interface identical to the full implementation that is yet to come, and usable for small(ish) collections in the mean time.
- Groundwork for batch operations (via transients) across multiple data structures.
- Other internal constructs and functions shared common to different data structures.

## Phase #2

The next release will include:

- A proper HAMT implementation to drive the `Map` and `Set` structures, and will be a seamless, non-breaking upgrade for existing code.
- Reactive functional projections, allowing a stack of data structures, each of which are a transformation on the layer above them. Only the top data structure will be modified directly; lower layers will be controlled by transformation functions that can be hot-swapped in-place in order to modify the projected output.

## Beyond Phase #2

The packaging strategy for Collectable.js initially had file size as a concern. The more code, the bigger the package, right? This is no longer a concern, because all functionality is now being exported in a functional-first manner, with Immutable.js-like classes offered as an optional extra. ES6 modules and tree shaking in bundlers like Rollup and Webpack 2 look like they're going to quickly take over as a standard modern approach, so Collectable.js will embrace this new environment by allowing consuming applications to optimise file size by only importing what they need and allowing bundlers to discard everything else as part of the build process.

The consequences of this are:

- I will not offer a pre-packaged, script-embeddable bundle. Any developers or projects that require this can easily produce such a package privately, with minimal effort. Instead, the library should be treated as a smorgasbord of immutable/functional data structures to choose from.
- The library can now safely accumulate a rich catalog of different data structures over time, including less-common data structures that aren't as easy to find or use together, but which are uniquely useful in the right circumstances.

I'd love to see Collectable not only become a drop-in alternative to Immutable.js, but even eventually become one of the main players in that space, with functionality that is not available anywhere else.