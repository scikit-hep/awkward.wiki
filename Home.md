# Roadmap

## Issue priority

The [prioritized issue list](https://github.com/scikit-hep/awkward-1.0/projects/5) is an ongoing project.

Description: all of these cards are issues that we definitely need to fix. The most urgent ones are on the top of each to-do list. The to-do lists are split into "easy" (maybe an hour, likely less than an afternoon) and "hard" (could take days, maybe a week or more).

Issues that aren't on this list (a) haven't been added yet, (b) should be closed without action, or (c) should become a [Discussion](https://github.com/scikit-hep/awkward-1.0/discussions).

Search unprioritized open issues for [bug reports](https://github.com/scikit-hep/awkward-1.0/issues?q=is%3Aopen+is%3Aissue+label%3A%22bug+%28unverified%29%22%2Cbug%2Ccleanup%2Cperformance+no%3Aproject%3Ascikit-hep%2Fawkward-1.0%2F5+): `is:open is:issue label:"bug (unverified)",bug,cleanup,performance`

Search unprioritized open issues for [feature requests](https://github.com/scikit-hep/awkward-1.0/issues?q=is%3Aopen+is%3Aissue+label%3A%22feature%22+no%3Aproject%3Ascikit-hep%2Fawkward-1.0%2F5): `is:open is:issue label:"feature"`

## Version 1

## Version 2

See [Discussion #1151](https://github.com/scikit-hep/awkward-1.0/discussions/1151)

### I/O formats to consider (from @mertindurant):

- text
  - json
  - yaml
  - xml
  - text lines plus nested regex? (e.g., log files)
- columnar binary
  - parquet
  - orc
  - zarr (v3, or v2 with our own convention)
- row binary
  - protobuf
  - avro
  - thrift
  - msgpack?
- arrow services
  - flight

## Deprecation schedule (interface-breaking changes)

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