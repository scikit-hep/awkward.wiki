# ListOffsetArray (ListType)

   * _offsets_ (`Index32`, `IndexU32`, or `Index64`)
   * _content_ (`Content`)

Array of variable-sized subarrays, with subarrays specified by _offsets_. Same as [Arrow's List](https://arrow.apache.org/docs/format/Columnar.html#variable-size-list-layout).

## Details

This is a simpler form of [ListArray](ListArray.md) in which `starts == offsets[:-1]` and `stops == offsets[1:]`. Subarrays are contiguous, in-order, and non-overlapping in the _content_. It is still possible for some _content_ values to be unreachable, if `offsets[0] != 0` or `offsets[-1] != len(content)`.

The length of the ListOffsetArray is `len(offsets) - 1`.

The length of _offsets_ must be at least one. If `len(offsets) == 1`, the ListOffsetArray is empty.

All `offsets[i]` values must be less than or equal to `len(content)`.

All _offsets_ values must be monotonically increasing: for `i2 > i1`, `offsets[i2] >= offsets[i1]`.