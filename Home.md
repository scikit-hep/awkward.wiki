# Developer's documentation

## Array types

These types describe the array "at a high-level," with only as much information as a data analyst needs to know. There is a one-to-many relationship from each `Type` class to the `Content` classes.

   * [PrimitiveType](PrimitiveType.md) _(argument: dtype enum)_: describes a scalar boolean or number.
   * [RegularType](RegularType.md) _(arguments: nested type, size)_: describes a fixed-size subarray of nested type.
   * [ListType](ListType.md) _(argument: nested type)_: describes a variable-size subarray of nested type.
   * [RecordType](RecordType.md) _(arguments: nested types, field name map)_: describes a record object with differently typed fields (may be a named or unnamed tuple; [product type](https://en.wikipedia.org/wiki/Product_type)).
   * [OptionType](OptionType.md) _(argument: nested type)_: describes an object that might be missing/`None` ([nullable type](https://en.wikipedia.org/wiki/Nullable_type)).
   * [UnionType](UnionType.md) _(argument: nested types)_: describes an object that may be one of several enumerated types ([sum type](https://en.wikipedia.org/wiki/Tagged_union)).
   * [UnknownType](UnknownType.md) _(no arguments)_: describes an object that might have any type ([top type](https://en.wikipedia.org/wiki/Top_type)).
   * [ArrayType](ArrayType.md) _(arguments: type, length)_: describes an array of elements with a given type with a given length.

Layout classes (in C++ or `awkward1.layout.Content` subclasses in Python) do not have `ArrayType`; their type describes the _elements_ of the layout array. Layout objects and their types are fully composable.

High-level classes (Python `awkward1.Array` or `awkward1.Record`) only have `ArrayType`. They're not composable; they're a wrapper around the composable layout.