# RegularChunkedArray (UnionType)

   * _chunks_ (`std::vector<Content>`)
   * _size_ (`uint64_t`, positive)

Logical array described by discontiguous chunks of equal size (except possibly the last).

## Details

Unlike [ChunkedArray](ChunkedArray.md), a RegularChunkedArray's chunks are assumed to all have the same size except possibly the last.

The length of the RegularChunkedArray is `(len(chunks[:-1]) - 1)*size + len(chunks[-1])` if `len(chunks) != 0`, else `0`.

The type is the union of all chunk types.