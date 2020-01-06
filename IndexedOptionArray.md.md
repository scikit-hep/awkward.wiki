# IndexedOptionArray (OptionType)

   * _index_ (`Index32`, `IndexU32`, or `Index64`)
   * _content_ (`Content`)

Array of elements permuted/filtered/duplicated by _index_. Any negative values in _index_ correspond to missing/`None`.

## Details

Unlike [IndexedArray](IndexedArray.md), IndexedOptionArray represents its content's data _or_ missing/`None`. Unlike [SlicedArray](SlicedArray.md), IndexedOptionArray does not represent a lazy slice: slices pass through to its _content_.

The length of the IndexedArray is `len(index)`.

All _index_ values must be less than `len(content)`.

Any negative _index_ values are interpreted as missing/`None` (not Python-style wrapped indexing).