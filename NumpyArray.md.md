# NumpyArray (PrimitiveType)

   * _shape_ (`std::vector<ssize_t>`) from pybind11
   * _strides_ (`std::vector<ssize_t>`) from pybind11
   * _format_ (`std::string`) from pybind11

N-dimensional array of a fixed-width NumPy type. This is usable in C++ or Python, since the _shape, strides, format_ are simply `std::vector<ssize_t>` and `std::string`. Same as [Arrow's Primitive](https://arrow.apache.org/docs/format/Columnar.html#fixed-size-primitive-layout).

## Details

Any fixed-width NumPy type can be used, though a `PrimitiveType` can only be generated if its `format` is recognized. Windows has a different mapping of `format` strings to `int32`/`int64` than Linux/Mac.

The array may have more than one dimension, though the size of subarrays is fixed, just as it is with NumPy. In fact, the `shape` and `strides` have exactly the same meaning as in NumPy. A multidimensional NumpyArray is equivalent to a one-dimensional NumpyArray embedded within [RegularArrays](RegularArray.md). If this becomes a multiple implementation headache, we might want to generate the RegularArray-NumpyArray form on demand (_O(1)_ cost).

If the _shape_ (and _strides_) of the NumpyArray has zero length, the NumpyArray represents a scalar number. This is required to satisfy type constraints in C++, but in Python, these values are converted to Python numbers. Only NumpyArray and [RecordArray](RecordArray.md)'s `Record` can be scalars.