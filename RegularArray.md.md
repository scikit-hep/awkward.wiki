# RegularArray (RegularType)

   * _content_ (`Content`)
   * _size_ (`int64_t`, greater than zero)

Array of fixed-size subarrays. Same as [Arrow's FixedSizeList](https://arrow.apache.org/docs/format/Columnar.html#fixed-size-list-layout).

## Details

If `len(content) % size != 0`, the length of the RegularArray is rounded down. Thus, excess `content` elements are allowed, but are unreachable.