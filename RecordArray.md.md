# RecordArray (RecordType)

   * _contents_ (`std::vector<Content>`)
   * optional field name map (`std::shared_ptr<util::RecordLookup>`)
   * _length_ (`int64_t`; only used if there are no _contents_)

Array of record objects (may be named or unnamed tuples). Same as [Arrow's Struct](https://arrow.apache.org/docs/format/Columnar.html#struct-layout).

## Details

If the _recordlookup_ is `nullptr`, the records are unnamed tuples. Otherwise, the _recordlookup_ maps field name keys (`std::string`) to _contents_ indexes (`size_t`). The _contents_ are always ordered.

If there are no _contents_ (the length of the `std::vector` is zero), then _length_ determines the length of the RecordArray. Otherwise, the length of the RecordArray is the minimum of its _contents_ lengths.

There is a special `Record` class that is a subclass of `Content` in C++ but not in Python (pybind11 magic). This `Record` represents a scalar (an element of RecordArray, distinct from a RecordArray of length 1). Only [NumpyArray](NumpyArray) and RecordArray's `Record` can be scalars.