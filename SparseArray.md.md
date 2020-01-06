# SparseArray (content's type)

   * _index_ (`Index32`, `IndexU32`, or `Index64`)
   * _content_ (`Content`)
   * _length_ (`int64_t`)

COO-style sparse array with _O(log(N))_ lookup for very large values.

## Details

The _index_ is a sorted array representing logical indexes of the _content_ (like an inverse function of [IndexedArray](IndexedArray.md)). The first element of _content_ contains a default value; for all others, `content[i + 1]` corresponds to `index[i]`.

Element `j` of the SparseArray is `content[i + 1]` if `index[i] == j` and `content[0]` if there is no such `index[i]`. Unlike all other arrays, looking up one element is an _O(log(n))_ operation, rather than an _O(1)_ operation.

The length of the SparseArray is _length_.

The length of _index_ must be less than or equal to _length_, with the usual case being much less. All _index_ values must be monotonically increasing: for `i2 > i1`, `index[i2] >= index[i1]`.

The length of _content_ must be at least `1` and greater than or equal to `len(index) + 1`; the usual case is `len(content) == len(index) + 1`.