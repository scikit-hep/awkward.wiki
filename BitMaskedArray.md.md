# BitMaskedArray (OptionType)

   * _mask_ (`Index8`)
   * _content_ (`Content`)
   * _length_ (`int64_t`, non-negative)
   * _maskedwhen_ (`bool`)
   * _lsborder_ (`bool`)

Array of potentially missing/`None` values, indicated by bits.

## Details

The _mask_ is interpreted as bits in Least Significant Bit (LSB) order when _lsborder_ is `True`, Most Significant Bit (MSB) order when _lsborder_ is `False`. The length of the _content_ is generally 8× the length of the _mask_.

If _maskedwhen_ is `True`, `mask[bit i] == 1` indicates that `content[i]` is missing/`None`.

If _maskedwhen_ is `False`, `mask[bit i] == 0` indicates that `content[i]` is missing/`None`.

The length of the ByteMaskedArray is _length_.

The length of the _content_ must be greater than or equal to _length_, though the usual case is that it is equal.

The length of _mask_ must be greater than or equal to `ceil(length / 8.0)`. Unused bits in the last byte are ignored.

Any _content_ elements corresponding to missing/`None` are unreachable.