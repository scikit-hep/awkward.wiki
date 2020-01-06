# IndexedArray (OptionType)

   * _index_ (`Index32`, `IndexU32`, or `Index64`)
   * _content_ (`Content`)

Array of elements permuted/filtered/duplicated by _index_. Any negative values in _index_ correspond to missing/`None`.

## Details

This has many uses: emulating Arrow's dictionary encoding, referencing subsets of another collection (with [RedirectArray](RedirectArray.md)), and representing OptionTyped data without unreachable elements. Unlike [SlicedArray](SlicedArray.md), IndexedArray does not represent a lazy slice: slices pass through to its _content_.

The length of the IndexedArray is `len(index)`.

All _index_ values must be less than `len(content)`.

Any negative _index_ values are interpreted as missing/`None` (not Python-style wrapped indexing).