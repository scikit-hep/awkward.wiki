# ListArray (ListType)

   * _starts_ (`Index32`, `IndexU32`, or `Index64`)
   * _stops_ (`Index32`, `IndexU32`, or `Index64`, but same as _starts_)
   * _content_ (`Content`)

Array of variable-size subarrays, with subarrays specified by _starts_ and _stops_.

## Details

This is a generalization of [ListOffsetArray](ListOffsetArray.md) which allows subarrays to correspond to discontiguous, out-of-order, and even overlapping `content`. It is easy for some _content_ values to be unreachable. ListArray exists to allow complex slicing of `ListType` data without having to rewrite the _content_.

The length of the ListArray is given by `len(starts)`.

It is invalid for `len(stops) < len(starts)`. Usually, the two index arrays have equal length, but _stops_ is allowed to be longer than _starts_ without complaint.

If `starts[i] == stops[i]` for any `i`, the subarray `i` has zero length, regardless of whether `starts[i]` or `stops[i]` exists in the _content_.

All `starts[i]` values must be non-negative and less than `len(content)`, unless `starts[i] == stops[i]`.

All `stops[i]` values must be non-negative and less than or equal to `len(content)`, unless `starts[i] == stops[i]`.