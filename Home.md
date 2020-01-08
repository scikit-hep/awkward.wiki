# Developer's documentation

## High-level type classes

`Type` subclasses describe an array or its contents "at a high-level," with only as much information as a data analyst needs to know. There is a one-to-many relationship from each `Type` class to the `Content` classes.

   * `PrimitiveType` _(parameters: dtype enum)_: describes a scalar boolean or number.
   * `RegularType` _(parameters: nested type, size)_: describes a fixed-size subarray of nested type.
   * `ListType` _(parameter: nested type)_: describes a variable-size subarray of nested type.
   * `RecordType` _(parameters: nested types, optional field name map)_: describes a record object with differently typed fields (may be a named or unnamed tuple; [product type](https://en.wikipedia.org/wiki/Product_type)).
   * `OptionType` _(parameter: nested type)_: describes an object that might be missing/`None` ([nullable type](https://en.wikipedia.org/wiki/Nullable_type)).
   * `UnionType` _(parameter: nested types)_: describes an object that may be one of several enumerated types ([sum type](https://en.wikipedia.org/wiki/Tagged_union)).
   * `UnknownType` _(no parameters)_: describes an object that might have any type ([top type](https://en.wikipedia.org/wiki/Top_type)).
   * `ArrayType` _(parameters: type, length)_: describes an array of elements with a given type with a given length.

Layout classes (`Content` subclasses in C++ or `awkward1.layout.Content` subclasses in Python) do not have `ArrayType`; their type describes the _elements_ of the layout array. Layout objects and their types are fully composable.

High-level classes (Python `awkward1.Array` or `awkward1.Record`) only have `ArrayType`. They're not composable; they're a wrapper around the composable layout.

## Layout array classes

`Content` subclasses in C++ or `awkward1.layout.Content` subclasses in Python own array data and describe the array "at a low-level." Each `Content` subclass maps to an individual `Type`, but several `Content` subclasses can map to the same `Type`.

   * [RawArray](RawArray.md) _(C++ template parameter: `T`; type: PrimitiveType)_: one-dimensional array of fixed-width C++ type `T`. This is a header-only class, usable only in C++.
   * [NumpyArray](NumpyArray.md) _(parameters: shape, strides, format from pybind11; type: PrimitiveType)_: N-dimensional array of a fixed-width NumPy type. This is usable in C++ or Python, since the _shape, strides, format_ are simply `std::vector<ssize_t>` and `std::string`. Same as [Arrow's Primitive](https://arrow.apache.org/docs/format/Columnar.html#fixed-size-primitive-layout).
   * [RegularArray](RegularArray.md) _(parameters: content, size; type: RegularType)_: array of fixed-size subarrays. Same as [Arrow's FixedSizeList](https://arrow.apache.org/docs/format/Columnar.html#fixed-size-list-layout).
   * [ListArray](ListArray.md) _(parameters: starts, stops, content; type: ListType)_: array of variable-size subarrays, with subarrays specified by _starts_ and _stops_.
   * [ListOffsetArray](ListOffsetArray.md) _(parameters: offsets, content; type: ListType)_: array of variable-sized subarrays, with subarrays specified by _offsets_. Same as [Arrow's List](https://arrow.apache.org/docs/format/Columnar.html#variable-size-list-layout).
   * [RecordArray](RecordArray.md) _(parameters: contents, optional field name map, length; type: RecordType)_: array of record objects (may be named or unnamed tuples). Same as [Arrow's Struct](https://arrow.apache.org/docs/format/Columnar.html#struct-layout).
   * (TODO) [ByteMaskedArray](ByteMaskedArray.md) _(parameters: mask, content, maskedwhen; type: OptionType)_: array of potentially missing/`None` values, indicated by boolean bytes.
   * (TODO) [BitMaskedArray](BitMaskedArray.md) _(parameters: mask, content, length, maskedwhen, lsborder; type: OptionType)_: array of potentially missing/`None` values, indicated by bits.
   * (TODO) [UnmaskedArray](UnmaskedArray.md) _(parameters: content; type: OptionType)_: formally `OptionType`, but actually all values are not missing/`None`.
   * (TODO) [IndexedArray](IndexedArray.md) _(parameters: index, content; type: content's)_: array of elements permuted/filtered/duplicated by _index_. Negative values in _index_ are not allowed.
   * (TODO) [IndexedOptionArray](IndexedOptionArray.md) _(parameters: index, content; type: OptionType)_: array of elements permuted/filtered/duplicated by _index_. Any negative values in _index_ correspond to missing/`None`.
   * (TODO) [SlicedArray](SlicedArray.md) _(parameters: index, content; type: content's)_: array of elements permuted/filtered/duplicated by _index_ representing a lazily applied slice (no missing/`None`).
   * (TODO) [UnionArray](UnionArray.md) _(parameters: tags, offsets, contents; type: UnionType)_: array of elements from several _contents_, specified by _tags_, whose locations are determined by _offsets_. Same as [Arrow's DenseUnion](https://arrow.apache.org/docs/format/Columnar.html#dense-union).
   * (TODO) [SparseUnionArray](SparseUnionArray.md) _(parameters: tags, content; type: content's)_: array of elements from several _contents_, specified by _tags_, with unreachable elements in non-tagged arrays. Same as [Arrow's SparseUnion](https://arrow.apache.org/docs/format/Columnar.html#sparse-union).
   * (TODO) [RedirectArray](RedirectArray.md) _(parameters: weak ref to content; type: content's)_: cross-reference to an array elsewhere in the structure, possibly a parent of this one (cyclic reference).
   * (TODO) [SparseArray](SparseArray.md) _(parameters: index, content, length; type: content's)_: COO-style sparse array with _O(log(N))_ lookup for very large values.
   * (TODO) [ChunkedArray](ChunkedArray.md) _(parameters: stops, chunks; type: UnionType)_: logical array described by discontiguous chunks.
   * (TODO) [RegularChunkedArray](RegularChunkedArray.md) _(parameters: chunks, size; type: UnionType)_: logical array described by discontiguous chunks of equal size (except possibly the last).
   * (TODO) [VirtualArray](VirtualArray.md) _(parameters: Python function, args, kwargs, cache, persistentkey, layout, type, nbytes; type: type)_: Python-only array that is generated on demand and possibly cached.
   * [EmptyArray](EmptyArray.md) _(no parameters; type: UnknownType)_: array of zero length that may have any type. Created by `FillableArray` if no data exist to disambiguate the type.

## Type and Content parameters

The `parameters` string → JSON map has the same meaning on all `Type` and `Content` classes. Special keys in this map (like `"__class__"` and `"__str__"`) are recognized and used by C++ and Python. All parameters of a `Content` passes to `Type` and vice-versa when generating arrays from types or types from arrays.

## FillableArray

A `FillableArray` object generates arrays and their structure from the order in which the following methods are called:

   * `null()` appends a missing/`None` value.
   * `boolean(x)` appends `True` or `False`.
   * `integer(x)` appends an integer.
   * `real(x)` appends a floating-point number, converting previous integers to floating-point if necessary.
   * `bytestring(str)` appends an unencoded bytestring.
   * `string(str)` appends a UTF8-encoded string.
   * `beginlist()` begins a variable-size list.
   * `endlist()` ends a variable-size list.
   * `begintuple(numfields)` begins a tuple (`Record` with unnamed fields) with `numfields` fields.
   * `index(i)` sets the pointer to tuple index `i`.
   * `endtuple()` ends a tuple.
   * `beginrecord(optional name)` begins a record (`Record` with named fields); if a `name` is given, it disambiguates records in a union.
   * `field(key)` sets the pointer to record field `key`.
   * `endrecord()` ends a record.

Calling conflicting methods (e.g. `integer` on the first array element, `string` on the next) creates a union type (except `integer` → `real`, which converts all prior values to `real`). Every sequence of calls that balances `begin`/`end` calls produces an array of some type.

Not all array types can be generated by a `FillableArray` (e.g. `RegularType`/`RegularArray`). Below is a mapping from internal `Fillable` subclasses to the `Contents` they generate:

   * `UnknownFillable` (before any data have been observed) → `EmptyArray`.
   * `OptionFillable` → `IndexedOptionArray` (with `-1` for missing/`None`).
   * `BoolFillable` → `NumpyArray` with `PrimitiveType(boolean)`.
   * `Int64Fillable` → `NumpyArray` with `PrimitiveType(int64)`.
   * `Float64Fillable` → `NumpyArray` with `PrimitiveType(float64)`.
   * `ListFillable` → `ListOffsetArray`.
   * `StringFillable` → `ListOffsetArray` of `NumpyArray` with appropriate parameters to be interpreted as strings.
   * `TupleFillable` → `RecordArray` without a field name map.
   * `RecordFillable` → `RecordArray` with a field name map.
   * `UnionFillable` → `UnionArray`.

# Other

   * [cpu-kernels-boilerplate](cpu-kernels-boilerplate.md): guide to adding a cpu-kernel, using `IndexedArray::carry` as an example.