# Roadmap

## Priority list for open issues

[Issues](https://github.com/scikit-hep/awkward-1.0/issues) should either be resolved immediately or [prioritized here](https://github.com/scikit-hep/awkward-1.0/projects/5).

Bug-fix, cleanup, performance, or feature requests that aren't on this list for more than a few days (a) should be added, (b) should be closed without action, or (c) should become a [Discussion](https://github.com/scikit-hep/awkward-1.0/discussions).

Search unprioritized open issues for [bug reports](https://github.com/scikit-hep/awkward-1.0/issues?q=is%3Aopen+is%3Aissue+label%3A%22bug+%28unverified%29%22%2Cbug%2Ccleanup%2Cperformance+no%3Aproject%3Ascikit-hep%2Fawkward-1.0%2F5+): `is:open is:issue label:"bug (unverified)",bug,cleanup,performance`

Search unprioritized open issues for [feature requests](https://github.com/scikit-hep/awkward-1.0/issues?q=is%3Aopen+is%3Aissue+label%3A%22feature%22+no%3Aproject%3Ascikit-hep%2Fawkward-1.0%2F5): `is:open is:issue label:"feature"`

## Current status

Version 1.x is the current production version. It gets bug-fixes and minor features.

Major new features are implemented in version 2.x only. See [discussion #1151](https://github.com/scikit-hep/awkward-1.0/discussions/1151), [this motivations talk](https://indico.cern.ch/event/855454/contributions/4605044/), and [this features talk](https://github.com/jpivarski-talks/2022-04-06-pyhep-awkward-update/blob/main/part-2-awkward-updates.ipynb) for more about version 2.

Date when version 1 will be deprecated: **December 1, 2022**.

See [release notes](https://awkward-array.readthedocs.io/en/latest/_auto/changelog.html) for a changelog.

## Grand view and history

Awkward Array is a project that started in mid-2018 (with [Femtocode](https://github.com/diana-hep/femtocode) and [OAMap](https://github.com/diana-hep/oamap) as predecessors) and has undergone two major revisions.

   * [Awkward 0.x](https://github.com/scikit-hep/awkward-0.x) is now deprecated, it was a pure Python project that relied on NumPy for all array manipulation (not always possible).
   * Awkward 1.x (this repo) is currently in production use, a Python project that uses C++ for tree and array manipulation. There were many API-breaking changes between the 0.x versions and 1.x (on purpose; it was an API redesign).
   * Awkward 2.x (also in this repo, as a `_v2` submodule) is ready for testing, a Python project using C functions for array manipulation only—everything else is in Python. The API is nearly identical between the 1.x versions and 2.x, with the exception that our built-in lazy arrays will be dropped in favor of [Dask](https://github.com/ContinuumIO/dask-awkward/).

Awkward 0.x and 1.x were released concurrently under two names (that's why there are vestigial `awkward0` and `awkward1` packages in PyPI). The transition to one consistent "`awkward`" package was not smooth and will not be repeated.

Awkward 1.x and 2.x are released concurrently in the sense that 2.x is a submodule within 1.x: `awkward._v2`. It has been ready for testing since [version 1.7.0](https://github.com/scikit-hep/awkward-1.0/releases/tag/1.7.0) and can be called "complete" but not "in production" as of [version 1.9.0rc1](https://github.com/scikit-hep/awkward-1.0/releases/tag/1.9.0rc1). **It will become the only non-deprecated version of Awkward Array on December 1, 2022.**

<a href="https://github.com/scikit-hep/awkward-1.0/blob/main/docs-img/diagrams/awkward-timeline.pdf"><img src="https://raw.githubusercontent.com/scikit-hep/awkward-1.0/main/docs-img/diagrams/awkward-timeline.svg" width="100%"></a>

## Ongoing and planned projects

All of the following concern version 2 only.

### GPU backend

@swishdiff built the infrastructure for copying `ak.Array` to and from GPUs and performing some computations on them there (asynchronously).

Something like 90 kernels have been ported to CUDA. That's not enough to do general analysis (including most slices), but it's a start and a demonstration that it can be done. (None of these kernels are auto-generated anymore; they're [in source control](https://github.com/scikit-hep/awkward-1.0/tree/main/src/awkward/_v2/_connect/cuda/cuda_kernels).)

There has been little to no attempt to optimize GPU operations, yet. Of course that will be a major project someday.

Only targeting Nvidia GPUs (i.e. CUDA), but all platforms that CuPy supports (because we use CuPy to compile and run them). Unlike previous attempts at GPU support, a separate `awkward-cuda-kernels` package will not be necessary.

### GPUs through Numba

@gmarkall implemented extension types for `numba.cuda` (see [this talk](https://www.nvidia.com/en-us/on-demand/session/gtcspring22-s41056/)). Maybe they'll just work, or maybe they'll require extra effort to make it work. As a first step, we need to test it.

### Autodiff through JAX

@swishdiff is working on a first version of this. The goal is for Awkward Arrays to be recognized as a JAX PyTree type, so that they can be used in functions that have been differentiated with `jax.grad`.

Targeting only autodiff, not JIT-compilation in JAX.

### C++ JIT

Just as Awkward Array generates code for JIT-compilation in Numba, it now generates C++ code for C++ JIT compilers. Standalone cppyy and ROOT are the two targets. Needs boxing and unboxing in cppyy and code generation for LayoutBuilder.

### RDataFrame integration

@ianna is working on Awkward → RDataFrame [#1374](https://github.com/scikit-hep/awkward-1.0/pull/1374), to be followed by RDataFrame → Awkward. This uses the C++ JIT extensively.

### JIT-compiling LayoutBuilder

The current implementation of LayoutBuilder currently goes through AwkwardForth, which is slower than C++, but faster than the alternatives when you don't have a JIT compiler. But it looks like we'll only be using LayoutBuilder in contexts when we have a JIT compiler. (If you're running Python code, you probably don't care about the difference between ArrayBuilder and LayoutBuilder.) This is an upcoming summer project.

### LayoutBuilder in Numba

A logical extension of the above, but unfortunately it means a whole new implementation because of the big differences between Numba and writing code in a compiled language like C++. Unlike the above, we don't know who and when LayoutBuilder would be implemented in Numba, but if you're interested in learning a lot about Numba internals, this would be a good project.

### Pandas integration

Beyond `ak.to_pandas`, it will be necessary for Awkward Arrays to be wrapped as Pandas columns (Series). That will almost certainly need to be done in a separate Python package, probably a separate GitHub repo (to solve the problems described in [#350](https://github.com/scikit-hep/awkward-1.0/issues/350)).

This will be needed for the spatialpandas project and comes up often in non-HEP contexts, like [this one](https://github.com/scverse/anndata/pull/647#issuecomment-1160446512).

Example to start with: https://github.com/martindurant/awkward_extras/tree/main/awkward_pandas

### I/O format coverage

Adapted from [#886 (comment)](https://github.com/scikit-hep/awkward-1.0/issues/886#issuecomment-931299550). **Bold** are done, _italic_ are planned or in progress, and plain are proposed but no definite plans to support.

   * Text-based
      - _JSON_ exists but will be refactored by Jim into a simpler interface, but covering file (streaming) & string (bulk), single-document & newline-delimited, without & with a JSONSchema.
      - XML: important, but maybe different schemas (XSDs) would require custom converters?
      - CSV with JSON in columns
      - log files somehow (by example)
   * Rowwise binary
      - _Avro_: in progress by @aryan26roy (I expect it to be the fastest Avro-to-Python reader for arbitrary data types)
      - Protobuf: same argument as Avro.
      - Kaitai Struct: there's a nuclear physics use-case.
      - HDF5 vlen?
   * Columnar binary
      - **Arrow arrays**: this is fundamental. Arrow flight, IPC, Feather or other services: can't this be done through the Arrow array routines?
      - _Parquet_: `ak.from_parquet` is done; `ak.to_parquet` is next.
      - _Zarr_ (v3 with our own convention): in discussion.
   * ROOT (not entirely columnar, not entirely rowwise)
      - _Uproot_: needs to be updated from Awkward 1 to Awkward 2, see [Google Summer of Code project](https://hepsoftwarefoundation.org/gsoc/2022/proposal_IRIS-HEP-Uproot-Dask.html).

### String operations

@martindurant has plans for wrapping Rust's Unicode-aware string library as vectorized string functions in `ak.str.*`.

### Map operations

Need lookup operations for the `"__array__": "map"` type.

### Documentation revamp

The split between tutorials on Netlify (https://awkward-array.org) and references on Readthedocs (https://awkward-array.readthedocs.io/) is confusing; [some people](https://news.ycombinator.com/item?id=29576323) see all of the TODOs on Netlify and assume that the project is immature or that the information is not available in the references. The three-way split between tutorials, Python references, and C++ references clutters the page; C++ references are no longer very relevant.

JupyterBook hasn't been working: there are errors in the notebooks that don't get caught by the CI tests we deliberately made for them. If the examples aren't tested, they might as well be hard-coded into Sphinx pages (like the references).

It's possible to put the split between tutorials and references (and internals) into left-bar groups, as in [Uproot's documentation](https://uproot.readthedocs.io/). That argues for Readthedocs being the One True Documentation Site. The main page would have to become more of a landing page, with material copied over from the current Netlify site, including the tutorials that already exist.

The future of the documentation site is being discussed in [#1366](https://github.com/scikit-hep/awkward-1.0/issues/1366).

## Deprecation schedule

### API-breaking changes after 1.0

The table below indicates when interface-breaking changes are planned; each is discussed in pull requests and issues. It doesn't include new additions that don't interfere with old behavior or corrections to bugs (i.e. behaviors that were _never_ intended and fixed immediately). Each deprecated feature is announced by a `DeprecationWarning` that indicates the target removal version/date.

See [release history](https://awkward-array.readthedocs.io/en/latest/_auto/changelog.html) for a detailed changelog of past releases. See [projects](https://github.com/scikit-hep/awkward-1.0/projects) for planning and prioritizing future fixes and features.

| Version number | Release date | Deprecated features removed in this version |
|:--------------:|:------------:|:--------------------------------------------|
| [1.0.0](https://github.com/scikit-hep/awkward-1.0/releases/tag/1.0.0) | 2020-12-05 | Broadcasting NumPy ufuncs through records ([#457](https://github.com/scikit-hep/awkward-1.0/issues/457)), `lazy_cache="attach"` option in [ak.from_parquet](https://awkward-array.readthedocs.io/en/latest/_auto/ak.from_parquet.html) ([#576](https://github.com/scikit-hep/awkward-1.0/pull/576)). |
| [1.1.0](https://github.com/scikit-hep/awkward-1.0/releases/tag/1.1.0) | 2021-02-09 | Removed [ak.to_arrayset](https://awkward-array.readthedocs.io/en/latest/_auto/ak.to_arrayset.html)/[ak.from_arrayset](https://awkward-array.readthedocs.io/en/latest/_auto/ak.from_arrayset.html) in favor of [ak.to_buffers](https://awkward-array.readthedocs.io/en/latest/_auto/ak.to_buffers.html)/[ak.from_buffers](https://awkward-array.readthedocs.io/en/latest/_auto/ak.from_buffers.html) ([#592](https://github.com/scikit-hep/awkward-1.0/pull/592)). |
| [1.2.0](https://github.com/scikit-hep/awkward-1.0/releases/tag/1.2.0) | 2021-04-01 | _(none)_ |
| [1.3.0](https://github.com/scikit-hep/awkward-1.0/releases/tag/1.3.0) | 2021-06-01 | _(none)_ |
| [1.4.0](https://github.com/scikit-hep/awkward-1.0/releases/tag/1.4.0) | 2021-07-02 | _(none)_ |
| [1.5.0](https://github.com/scikit-hep/awkward-1.0/releases/tag/1.5.0) | 2021-09-12 | _(none)_ |
| 1.6.0 | _(skipped)_ | A deprecation was scheduled for "1.7.0, Oct 1, 2021," but we were a version number behind when October came, so the number 1.6.0 was skipped. |
| [1.7.0](https://github.com/scikit-hep/awkward-1.0/releases/tag/1.7.0) | 2021-12-02 | [ak.fill_none](https://awkward-array.readthedocs.io/en/latest/_auto/ak.fill_none.html) default `axis` will be `-1`. Until then, all uses without an explicit `axis` raise warnings. |
| 1.8.0 | 2022-03-01 | No support for Python 2 or 3.5. Minimum Python version is 3.6. |

| Version number | Target date | Deprecated features to remove in this version |
|:--------------:|:-----------:|:----------------------------------------------|
| 1.9.0 | before 2022-12-01 | Last planned update to 1.x series. |

### API-breaking changes after 2.0

The version 2.x API is technically in flux until an actual version 2.0.0 is released. When it is, any scheduled changes will be listed here.