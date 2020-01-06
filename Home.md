# Developer's documentation

## Array types

These types describe the array "at a high-level," with only as much information as a data analyst needs to know. There is a one-to-many relationship from each `Type` class to the `Content` classes.

   * [PrimitiveType](PrimitiveType.md)(dtype enum): describes a scalar boolean or number.
   * [RegularType](RegularType.md)(nested type, size): describes a fixed-size subarray of nested type.
   * [ListType](ListType.md)(nested type): describes a variable-size subarray of nested type.
   * [RecordType](RecordType.md)(nested types, field name map): describes a record object with differently typed fields (may be a named or unnamed tuple).
   * [OptionType](OptionType.md)(nested type): describes an object that might be missing/`None`.
   * [UnionType](UnionType.md)(nested types): describes an object that may be one of several enumerated types.
   * [UnknownType](UnknownType.md)(): describes an object that might have any type ([top type](https://en.wikipedia.org/wiki/Top_type)).
   * [ArrayType](ArrayType.md)(type, length): describes an array of elements with a given type with a given length.

Layout classes (in C++ or `awkward1.layout.Content` subclasses in Python) do not have `ArrayType`; their type describes the _elements_ of the layout array. Layout objects and their types are fully composable.

High-level classes (Python `awkward1.Array` or `awkward1.Record`) only have `ArrayType`. They're not composable; they're a wrapper around the composable layout.