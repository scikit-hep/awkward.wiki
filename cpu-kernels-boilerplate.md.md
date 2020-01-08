# cpu-kernels boilerplate

This is a guide to adding a cpu-kernel, using the [IndexedArray::carry commit](https://github.com/scikit-hep/awkward-1.0/pull/46/commits/03f5c069bad71413524ac5ea34020148220a890b) as an example.

## Start with a test

cpu-kernels are often very simple functions; we can usually see what to do from a test. If you're writing an operation like `flatten`, then it's pretty clear how to ensure that your code is being invoked. It's a little trickier with `getitem`, so I start by writing tests with an exception in the method I want to invoke, so that I can be certain that I'll be testing it.

```diff
diff --git a/tests/test_PR046_start_indexedarray.py b/tests/test_PR046_start_indexedarray.py
index f2803ad..690d559 100644
--- a/tests/test_PR046_start_indexedarray.py
+++ b/tests/test_PR046_start_indexedarray.py
@@ -50,3 +50,17 @@ def test_null():
     index = awkward1.layout.Index64(numpy.array([2, 2, 0, -1, 4], dtype=numpy.int64))
     array = awkward1.layout.IndexedOptionArray64(index, content)
     assert awkward1.tolist(array) == [2.2, 2.2, 0.0, None, 4.4]
+
+def test_carry():
+    content = awkward1.layout.NumpyArray(numpy.array([0.0, 1.1, 2.2, 3.3, 4.4]))
+    index = awkward1.layout.Index64(numpy.array([2, 2, 0, 3, 4], dtype=numpy.int64))
+    indexedarray = awkward1.layout.IndexedArray64(index, content)
+    offsets = awkward1.layout.Index64(numpy.array([0, 3, 3, 5], dtype=numpy.int64))
+    listoffsetarray = awkward1.layout.ListOffsetArray64(offsets, indexedarray)
+    assert awkward1.tolist(listoffsetarray) == [[2.2, 2.2, 0.0], [], [3.3, 4.4]]
+    assert awkward1.tolist(listoffsetarray[::-1]) == [[3.3, 4.4], [], [2.2, 2.2, 0.0]]
+    assert awkward1.tolist(listoffsetarray[[2, 0]]) == [[3.3, 4.4], [2.2, 2.2, 0.0]]
+
+    # these actually invoke carry
+    assert awkward1.tolist(listoffsetarray[[2, 0], 1]) == [4.4, 2.2]
+    assert awkward1.tolist(listoffsetarray[2:, 1]) == [4.4]
```

## Add the call to the cpu-kernel

Now that we know that we're testing the code, replace the exception (`"FIXME: IndexedArrayOf<T, ISOPTION>::carry"`) with a call to the cpu-kernel. There are probably similar examples nearby to set a convention (order of arguments, etc.).

```diff
diff --git a/src/libawkward/array/IndexedArray.cpp b/src/libawkward/array/IndexedArray.cpp
index 47a89a8..daa0bc3 100644
--- a/src/libawkward/array/IndexedArray.cpp
+++ b/src/libawkward/array/IndexedArray.cpp
@@ -206,7 +206,20 @@ namespace awkward {
 
   template <typename T, bool ISOPTION>
   const std::shared_ptr<Content> IndexedArrayOf<T, ISOPTION>::carry(const Index64& carry) const {
-    throw std::runtime_error("FIXME: IndexedArrayOf<T, ISOPTION>::carry");
+    IndexOf<T> nextindex(carry.length());
+    struct Error err = util::awkward_indexedarray_getitem_carry_64<T>(
+      nextindex.ptr().get(),
+      index_.ptr().get(),
+      carry.ptr().get(),
+      index_.offset(),
+      index_.length(),
+      carry.length());
+    util::handle_error(err, classname(), identities_.get());
+    std::shared_ptr<Identities> identities(nullptr);
+    if (identities_.get() != nullptr) {
+      identities = identities_.get()->getitem_carry_64(carry);
+    }
+    return std::make_shared<IndexedArrayOf<T, ISOPTION>>(identities, parameters_, nextindex, content_);
   }
 
   template <typename T, bool ISOPTION>
```

In this case, the surrounding convention has us calling a templated function in `util::` because there are three specializations of this function, and templating over that specialization in `util::` simplifies the code in `IndexedArray.cpp`.

## Possibly link `util::` templates to actual cpu-kernels

Here, the `awkward_indexedarray_getitem_carry_64<T>` calls specialize to

   * `awkward_indexedarray32_getitem_carry_64` (for signed 32-bit indexes, 64-bit carrys)
   * `awkward_indexedarrayU32_getitem_carry_64` (for unsigned 32-bit indexes, 64-bit carrys)
   * `awkward_indexedarray64_getitem_carry_64` (for signed 64-bit indexes, 64-bit carrys)

The reason for this annoyance is that the cpu-kernels have to present a pure C interface (so that Numba and possibly other alternatives can be built from the same algorithms). Pure C has no templates, so there are as many function names as there are specializations.

The connection in `util::` is pure boilerplate:

```diff
diff --git a/include/awkward/util.h b/include/awkward/util.h
index 8fa6a8f..d47d00d 100644
--- a/include/awkward/util.h
+++ b/include/awkward/util.h
@@ -64,6 +64,8 @@ namespace awkward {
     ERROR awkward_listarray_getitem_next_array_advanced_64(int64_t* tocarry, int64_t* toadvanced, const T* fromstarts, const T* fromstops, const int64_t* fromarray, const int64_t* fromadvanced, int64_t startsoffset, int64_t stopsoffset, int64_t lenstarts, int64_t lenarray, int64_t lencontent);
     template <typename T>
     ERROR awkward_listarray_getitem_carry_64(T* tostarts, T* tostops, const T* fromstarts, const T* fromstops, const int64_t* fromcarry, int64_t startsoffset, int64_t stopsoffset, int64_t lenstarts, int64_t lencarry);
+    template <typename T>
+    ERROR awkward_indexedarray_getitem_carry_64(T* toindex, const T* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry);
 
   }
 }
```

and

```diff
diff --git a/src/libawkward/util.cpp b/src/libawkward/util.cpp
index fc9ba56..f4dc541 100644
--- a/src/libawkward/util.cpp
+++ b/src/libawkward/util.cpp
@@ -290,5 +290,18 @@ namespace awkward {
       return awkward_listarray64_getitem_carry_64(tostarts, tostops, fromstarts, fromstops, fromcarry, startsoffset, stopsoffset, lenstarts, lencarry);
     }
 
+    template <>
+    Error awkward_indexedarray_getitem_carry_64<int32_t>(int32_t* toindex, const int32_t* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry) {
+      return awkward_indexedarray32_getitem_carry_64(toindex, fromindex, fromcarry, indexoffset, lenindex, lencarry);
+    }
+    template <>
+    Error awkward_indexedarray_getitem_carry_64<uint32_t>(uint32_t* toindex, const uint32_t* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry) {
+      return awkward_indexedarrayU32_getitem_carry_64(toindex, fromindex, fromcarry, indexoffset, lenindex, lencarry);
+    }
+    template <>
+    Error awkward_indexedarray_getitem_carry_64<int64_t>(int64_t* toindex, const int64_t* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry) {
+      return awkward_indexedarray64_getitem_carry_64(toindex, fromindex, fromcarry, indexoffset, lenindex, lencarry);
+    }
+
   }
 }
```

This sort of thing might be automated if you're so inclined. I've found it easy enough to copy-paste, knowing that an error _would_ be caught by the compiler's type-check. (The only difference between the three versions is a type that gets checked.)

## Actually write the darned functions

These three functions have declarations in the `extern "C"` part of `getitem.h`:

```diff
diff --git a/include/awkward/cpu-kernels/getitem.h b/include/awkward/cpu-kernels/getitem.h
index d1918dc..a5426c1 100644
--- a/include/awkward/cpu-kernels/getitem.h
+++ b/include/awkward/cpu-kernels/getitem.h
@@ -66,6 +66,10 @@ extern "C" {
   EXPORT_SYMBOL struct Error awkward_regulararray_getitem_next_array_64(int64_t* tocarry, int64_t* toadvanced, const int64_t* fromarray, int64_t len, int64_t lenarray, int64_t size);
   EXPORT_SYMBOL struct Error awkward_regulararray_getitem_next_array_advanced_64(int64_t* tocarry, int64_t* toadvanced, const int64_t* fromadvanced, const int64_t* fromarray, int64_t len, int64_t lenarray, int64_t size);
   EXPORT_SYMBOL struct Error awkward_regulararray_getitem_carry_64(int64_t* tocarry, const int64_t* fromcarry, int64_t lencarry, int64_t size);
+
+  EXPORT_SYMBOL struct Error awkward_indexedarray32_getitem_carry_64(int32_t* toindex, const int32_t* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry);
+  EXPORT_SYMBOL struct Error awkward_indexedarrayU32_getitem_carry_64(uint32_t* toindex, const uint32_t* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry);
+  EXPORT_SYMBOL struct Error awkward_indexedarray64_getitem_carry_64(int64_t* toindex, const int64_t* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry);
 }
 
 #endif // AWKWARDCPU_GETITEM_H_
```

and are defined in terms of a template (!) in `getitem.cpp`:

```diff
diff --git a/src/cpu-kernels/getitem.cpp b/src/cpu-kernels/getitem.cpp
index 7e7e3a5..878985c 100644
--- a/src/cpu-kernels/getitem.cpp
+++ b/src/cpu-kernels/getitem.cpp
@@ -531,3 +531,23 @@ ERROR awkward_regulararray_getitem_carry(T* tocarry, const T* fromcarry, int64_t
 ERROR awkward_regulararray_getitem_carry_64(int64_t* tocarry, const int64_t* fromcarry, int64_t lencarry, int64_t size) {
   return awkward_regulararray_getitem_carry<int64_t>(tocarry, fromcarry, lencarry, size);
 }
+
+template <typename C, typename T>
+ERROR awkward_indexedarray_getitem_carry(C* toindex, const C* fromindex, const T* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry) {
+  for (int64_t i = 0;  i < lencarry;  i++) {
+    if (fromcarry[i] >= lenindex) {
+      return failure("index out of range", i, fromcarry[i]);
+    }
+    toindex[i] = (C)(fromindex[indexoffset + fromcarry[i]]);
+  }
+  return success();
+}
+ERROR awkward_indexedarray32_getitem_carry_64(int32_t* toindex, const int32_t* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry) {
+  return awkward_indexedarray_getitem_carry<int32_t, int64_t>(toindex, fromindex, fromcarry, indexoffset, lenindex, lencarry);
+}
+ERROR awkward_indexedarrayU32_getitem_carry_64(uint32_t* toindex, const uint32_t* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry) {
+  return awkward_indexedarray_getitem_carry<uint32_t, int64_t>(toindex, fromindex, fromcarry, indexoffset, lenindex, lencarry);
+}
+ERROR awkward_indexedarray64_getitem_carry_64(int64_t* toindex, const int64_t* fromindex, const int64_t* fromcarry, int64_t indexoffset, int64_t lenindex, int64_t lencarry) {
+  return awkward_indexedarray_getitem_carry<int64_t, int64_t>(toindex, fromindex, fromcarry, indexoffset, lenindex, lencarry);
+}
```

The implementation of the function itself is 7 lines long. The rest just provides specializations.

## Commentary

This is a function implemented in a template, specialized to three different names to export as pure C functions from `libawkward-cpu-kernels.so`, and then collected in another templated function in `util::` to simplify its use in C++. Numba sees the three functions separately and picks one with compile-time Python code.

Going through the pure C interface is like the eye of a needle, introducing the need for boilerplate on both ends, but it allows our implementation to be accessible in more languages than just C++. At the moment, it's a cost that we're paying to get a desired functionality, although it is regular enough that it could be automated in the future.