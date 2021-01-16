The AwkwardForth language will eventually be documented in a proper place, but since @ianna will need a quick reference while developing TypedArrayBuilder, I'll write something useful here.

## Introduction

AwkwardForth is a subset of [standard Forth](https://forth-standard.org/standard/words) with some additional built-in words. It is a domain specific language for creating columnar Awkward Arrays from record-oriented data sources, especially for cases in which the deserialization procedure for the record-oriented data is not known until runtime. Typically, this is because the data has a type or schema that is discovered at runtime and that type determines how bytes of input are interpreted and in what order. This does not apply to columnar data sources, such as Apache Arrow, Parquet, or some ROOT data, such as numerical types (like `int` or `float`) and jagged arrays of numbers (like `std::vector<int>`). It does apply to record-oriented sources like ProtoBuf, Avro, and complex types in ROOT TTrees, such as `std::vector<std::vector<int>>` or unsplit classes. Note that ROOT's new RNTuple is entirely columnar.

The [Easy Forth](https://skilldrick.github.io/easyforth/) one-page tutorial is an excellent introduction to the idea of Forth. In a nutshell, whereas functional programming strives for pure functions with no side effects, Forth operations consist purely of side effects: every operation changes the state of the machine, whether the global stack of integers, global variables, or in the case of AwkwardForth, positions in input buffers and data written to output buffers. It has almost no syntax, less even than Lisp, in that it consists entirely of whitespace-separated words interpreted in reverse Polish order. (Looping and branching constructs do have a recursive grammar, but they are exceptions.)

AwkwardForth is interpreted as a bytecode-compiled virtual machine. The source code is compiled into sequences of integer codes, one sequence per user-defined word or nested control flow (e.g. body of loops and conditional branches). This "compilation" is literal, like Python or Java bytecode—no optimization is attempted. It is interpreted by a virtual machine that (on my laptop) runs at about 5 ns per instruction. Instructions are 1‒3 bytecodes long, and each bytecode is a 32-bit integer (templated as `I` in C++, but only instantiated for `int32_t`). For comparison, the Python virtual machine (on the same laptop) runs at about 900 ns per instruction (see [this comment](https://github.com/scikit-hep/awkward-1.0/pull/648#issuecomment-761296216)), so AwkwardForth is an "interpreter" in the same sense as CPython, but almost 200× faster, due to its specialization. Strictly mathematical calculations can be much faster in compiled, optimized C++, but strictly I/O operations (from RAM to RAM) is about the same, with C++ being only 1.8× faster in the limit of one 32-bit copy per instruction. If dozens or more bytes are copied per instruction, the gap between AwkwardForth and C++ becomes insignificant. Since AwkwardForth is intended for mostly I/O purposes, this is acceptable.

Forth's emphasis on state-changing operations would make it a terrible choice for vectorized accelerators like GPUs, but an FPGA implementation could be great: FPGAs have a much longer "compilation" time than even C++, so it would be advantageous for an FPGA to be configurable by Forth programs in the same sense as AwkwardForth. Such a thing could, for instance, read ROOT files directly from GHz Ethernet into machine learning models implemented with [hls4ml](https://fastmachinelearning.org/hls4ml/).

## Properties of the Awkward Array's ForthMachine

This part of the documentation is the most in flux, since we'll likely add features to the ForthMachine to make debugging easier.

In C++, there are three classes:

   * [ForthMachineOf<T, I>](https://awkward-array.readthedocs.io/en/latest/_static/classawkward_1_1ForthMachineOf.html), where `T` is the stack type (`int32_t` or `int64_t`) and `I` is the instruction type (only `int32_t` has been instantiated).
   * [ForthInputBuffer](https://awkward-array.readthedocs.io/en/latest/_static/classawkward_1_1ForthInputBuffer.html) is an untyped input buffer, which wraps a `std::shared_ptr<void>`. (Note that one operation, copying multiple numbers from the input buffer to the stack (not directly to output buffers), will temporarily mutate data in the buffer if they need to be byte-swapped. This is a temporary mutation, so the buffer can be used by other functions afterward, but not at the same time as the ForthMachine. This thread-unsafety could be changed in the future.)
   * [ForthOutputBufferOf<OUT>](https://awkward-array.readthedocs.io/en/latest/_static/classawkward_1_1ForthOutputBuffer.html) is a typed output buffer, specialized by `OUT`. (The fact that the write methods are virtual is not a performance bottleneck: putting the output type information into Forth bytecodes and using a `switch` statement to go to specialized method calls has identical performance for small copies and is up to 2× worse for large copies. C++ vtables are hard to beat.)

In Python, only the two instantiations of the ForthMachine are bound through pybind11:

```python
>>> from awkward.forth import ForthMachine32
>>> from awkward.forth import ForthMachine64
```

The methods available in Python are a subset of the ones in C++. (The fast, lookup-by-integer methods were omitted.)

A ForthMachine compiles its source code once when it is constructed; new code requires a new machine. This machine computes the sum of 3 and 5.

```python
>>> vm = ForthMachine32("3 5 +")
>>> vm.run()
>>> vm.stack
[8]
```

A ForthMachine has 3 states: "not ready," "paused," and "done." There are 6 methods that control execution of a ForthMachine:

   * `run(inputs)`: resets the state of the machine, starting in any state, and runs the main code from the beginning. If control reaches a `pause` word, the machine goes into the "paused" state. Otherwise, it goes into the "done" state.
   * `begin(inputs)`: resets the state of the machine, starting in any state, and goes into a "paused" state before the first instruction in the main code.
   * `resume()`: starts execution from a "paused" state and continues until the end of the main code, resulting in "done," or until the end of a user-defined word, if a word was paused while being called (see below).
   * `call(word)`: starting from a "paused" or "done" state, executes a user-defined word. If this operation contains a `pause` word, the machine will need to be resumed (see above) to reach the end of the user-defined word. When the user-defined word is finished, the state of the machine will be "paused" or "done," depending on where it started.
   * `step()`: executes only one instruction, starting from a "pause" state, ending in a "pause" or "done" state, depending on whether the last instruction in the main code is reached. This only exists for debugging: normal pausing and resuming should be done with `pause` words and `resume()` calls.
   * `reset()`: resets the state of the machine and (unlike all of the above), clears the stack, all variables, and detaches the input and output buffers (which might be significant for cleaning up memory use).



## Documentation of standard words

## Documentation of built-in words specialized for I/O

## Documentation of built-in words for control flow

