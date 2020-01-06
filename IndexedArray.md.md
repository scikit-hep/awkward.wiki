# IndexedArray (content's type)

   * _index_ (`Index32`, `IndexU32`, or `Index64`)
   * _content_ (`Content`)

Array of elements permuted/filtered/duplicated by _index_. Negative values in _index_ are not allowed.

## Details

This has many uses: e.g. emulating Arrow's dictionary encoding and referencing subsets of another collection (with [RedirectArray](RedirectArray.md)). Unlike [IndexedOptionArray](IndexedOptionArray.md), IndexedArray has its content's type; negative _index_ values are not allowed. Unlike [SlicedArray](SlicedArray.md), IndexedArray does not represent a lazy slice: slices pass through to its _content_.

The length of the IndexedArray is `len(index)`.

All _index_ values must be non-negative and less than `len(content)`.