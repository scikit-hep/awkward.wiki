# SparseUnionArray (UnionType)

   * _tags_ (`Index8`)
   * _contents_ (`std::vector<Content>`)

Array of elements from several _contents_, specified by _tags_, with unreachable elements in non-tagged arrays. Same as [Arrow's SparseUnion](https://arrow.apache.org/docs/format/Columnar.html#sparse-union).

## Details

Element `i` of the SparseUnionArray is `contents[tags[i]][i]` (i.e. choose among the _contents_ via _tags_ and the appropriate element of that content is `i`). Unlike [UnionArray](UnionArray.md), if there is at least one content in a non-empty array, there will be unreachable values.

The length of the SparseUnionArray is `len(tags)`. Thus, if there are no _contents_, `len(tags)` and the length of the SparseUnionArray must be zero.

All `tags[i]` values must be non-negative and less than the number of _contents_.