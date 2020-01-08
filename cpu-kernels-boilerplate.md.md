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