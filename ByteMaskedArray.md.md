# ByteMaskedArray (OptionType)

   * _mask_ (`Index8`)
   * _content_ (`Content`)
   * _maskedwhen_ (`bool`)

Array of potentially missing/`None` values, indicated by boolean bytes.

## Details

The _mask_ is interpreted as booleans: only zero (`False`) and non-zero (`True`) values are distinguished (i.e. all values not equal to `0` are equivalent to one another).

If _maskedwhen_ is `True`, `mask[i] == True` indicates that `content[i]` is missing/`None`.

If _maskedwhen_ is `False`, `mask[i] == False` indicates that `content[i]` is missing/`None`.

The length of the ByteMaskedArray is `len(mask)`.

The length of the _content_ must be greater than or equal to the length of the _mask_, though the usual case is that the two have equal lengths.

Any _content_ elements corresponding to missing/`None` are unreachable.