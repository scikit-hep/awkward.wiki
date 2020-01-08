# SlicedArray (content's type)

   * _content_ (`Content`)
   * _slice_ (`int64_t start, stop, step`)

Array of elements viewed through a lazy slice; becomes `IndexedArray` when sliced with advanced indexing.

## Details

Unlike [IndexedArray](IndexedArray.md) and [IndexedOptionArray](IndexedOptionArray.md), SlicedArray only represents lazy basic indexing (slice objects). Its `getitem` is defined to accumulate slices at its level, usually to avoid triggering materialization of nested [VirtualArrays](VirtualArray.md).

The length of the SlicedArray is computed from _start_, _stop_, _step_ and `len(content)`.
