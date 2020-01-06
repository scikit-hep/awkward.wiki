# SlicedArray (content's type)

   * _index_ (`Index32`, `IndexU32`, or `Index64`)
   * _content_ (`Content`)

Array of elements permuted/filtered/duplicated by _index_ representing a lazily applied slice (no missing/`None`).

## Details

Unlike [IndexedArray](IndexedArray.md) and [IndexedOptionArray](IndexedOptionArray.md), SlicedArray only represents a lazy slice. Its `getitem` is defined to accumulate slices at its level, usually to avoid triggering materialization of nested [VirtualArrays](VirtualArray.md).

The length of the SlicedArray is `len(index)`.

All _index_ values must be non-negative and less than `len(content)`.
