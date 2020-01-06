# ChunkedArray (UnionType)

   * _stops_ (`std::vector<int64_t>`)
   * _chunks_ (`std::vector<Content>`)

Logical array described by discontiguous chunks.

## Details

Unlike [RegularChunkedArray](RegularChunkedArray.md), a ChunkedArray can have differently sized chunks.

All _stops_ values must be monotonically increasing: for `i2 > i1`, `stops[i2] >= stops[i1]`.

The length of the ChunkedArray is `stops[-1]` if `len(stops) != 0` else `0`.

The length of _chunks_ must be greater than or equal to the length of _stops_, with the usual case being equality.

The type is the union of all chunk types.