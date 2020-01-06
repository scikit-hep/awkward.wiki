# Developer's documentation

## High-level type classes

`Type` subclasses describe an array or its contents "at a high-level," with only as much information as a data analyst needs to know. There is a one-to-many relationship from each `Type` class to the `Content` classes.

   * [PrimitiveType](PrimitiveType.md) _(parameters: dtype enum)_: describes a scalar boolean or number.
   * [RegularType](RegularType.md) _(parameters: nested type, size)_: describes a fixed-size subarray of nested type.
   * [ListType](ListType.md) _(parameter: nested type)_: describes a variable-size subarray of nested type.
   * [RecordType](RecordType.md) _(parameters: nested types, optional field name map)_: describes a record object with differently typed fields (may be a named or unnamed tuple; [product type](https://en.wikipedia.org/wiki/Product_type)).
   * [OptionType](OptionType.md) _(parameter: nested type)_: describes an object that might be missing/`None` ([nullable type](https://en.wikipedia.org/wiki/Nullable_type)).
   * [UnionType](UnionType.md) _(parameter: nested types)_: describes an object that may be one of several enumerated types ([sum type](https://en.wikipedia.org/wiki/Tagged_union)).
   * [UnknownType](UnknownType.md) _(no parameters)_: describes an object that might have any type ([top type](https://en.wikipedia.org/wiki/Top_type)).
   * [ArrayType](ArrayType.md) _(parameters: type, length)_: describes an array of elements with a given type with a given length.

Layout classes (`Content` subclasses in C++ or `awkward1.layout.Content` subclasses in Python) do not have `ArrayType`; their type describes the _elements_ of the layout array. Layout objects and their types are fully composable.

High-level classes (Python `awkward1.Array` or `awkward1.Record`) only have `ArrayType`. They're not composable; they're a wrapper around the composable layout.

## Layout array classes

`Content` subclasses in C++ or `awkward1.layout.Content` subclasses in Python own array data and describe the array "at a low-level." Each `Content` subclass maps to an individual `Type`, but several `Content` subclasses can map to the same `Type`.

   * [RawArray](RawArray.md) _(C++ template parameter: `T`; type: PrimitiveType)_: one-dimensional array of fixed-width C++ type `T`. This is a header-only class, usable only in C++.
   * [NumpyArray](NumpyArray.md) _(parameters: shape, strides, format from pybind11; type: PrimitiveType)_: N-dimensional array of a fixed-width NumPy type. This is usable in C++ or Python, since the _shape, strides, format_ are simply `std::vector<ssize_t>` and `std::string`.
   * [RegularArray](RegularArray.md) _(parameters: content, size; type: RegularType)_: fixed-size 
   * [RegularArray](ListArray.md) _(parameters: starts, stops, content; type: ListType)_: 
   * [RegularArray](ListOffsetArray.md) _(parameters: offsets, content; type: ListType)_: 
   * [RegularArray](RecordArray.md) _(parameters: contents, optional field name map, length; type: RecordType)_: 
   * (TODO) [RegularArray](ByteMaskedArray.md) _(parameters: mask, content; type: OptionType)_: 
   * (TODO) [RegularArray](BitMaskedArray.md) _(parameters: mask, content, length; type: OptionType)_: 
   * (TODO) [RegularArray](UnmaskedArray.md) _(parameters: content; type: OptionType)_: 
   * (TODO) [RegularArray](IndexedArray.md) _(parameters: index, content; type: OptionType)_: 
   * (TODO) [RegularArray](UnionArray.md) _(parameters: tags, offsets, contents; type: UnionType)_: 
   * (TODO) [RegularArray](SparseUnionArray.md) _(parameters: tags, content; type: content's)_: 
   * (TODO) [RegularArray](RedirectArray.md) _(parameters: weak ref to content; type: content's)_: 
   * (TODO) [RegularArray](SlicedArray.md) _(parameters: index, content; type: content's)_: 
   * (TODO) [RegularArray](SparseArray.md) _(parameters: index, content, length; type: content's)_: 
   * (TODO) [RegularArray](ChunkedArray.md) _(parameters: offsets, chunks; type: UnionType)_: 
   * (TODO) [RegularArray](RegularChunkedArray.md) _(parameters: chunks, size; type: UnionType)_: 
   * (TODO) [RegularArray](VirtualArray.md) _(parameters: Python function, args, kwargs, cache, persistentkey, layout, type, nbytes; type: type)_: 
   * [RegularArray](EmptyArray.md) _(no parameters; type: UnknownType)_: 
