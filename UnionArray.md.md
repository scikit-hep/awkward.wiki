# UnionArray (UnionType)

   * _tags_ (`Index8`)
   * _offsets_ (`Index32`, `IndexU32`, or `Index64`)
   * _contents_ (`std::vector<Content>`)

Array of elements from several _contents_, specified by _tags_, whose locations are determined by _offsets_. Same as [Arrow's DenseUnion](https://arrow.apache.org/docs/format/Columnar.html#dense-union).

## Details

Element `i` of the UnionArray is `contents[tags[i]][offsets[i]]` (i.e. choose among the _contents_ via _tags_ and select the appropriate element of that content with _offsets_). Unlike [SparseUnionArray](SparseUnionArray.md), which doesn't have _offsets_, the _contents_ may all be reachable, though this is not required. The _offsets_ may be used like an [IndexedArray](IndexedArray.md) on each content to permute/filter/duplicate elements.

The length of the UnionArray is `len(tags)`.

The length of the _offsets_ must be greater than or equal to `len(tags)`, though equality is the usual case.

All `tags[i]` values must be non-negative and less than the number of _contents_. Thus, if there are no _contents_, `len(tags)` and the length of the UnionArray must be zero.

All `offsets[i]` values must be non-negative and less than `contents[tags[i]]`. However, they might be in any order, might not include all _contents_ elements (allowing unreachable elements), and might contain duplicates.