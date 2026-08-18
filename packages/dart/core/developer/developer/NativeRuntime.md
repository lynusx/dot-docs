---
title: NativeRuntime
slug: NativeRuntime-class
---

Functionality available on the native runtime.

## 静态属性

### buildId

no setter
The build ID for the running application.

The build ID of an application is a string containing a hexadecimal representation of an arbitrarily sized sequence of bytes. This string can be used to match a specific ahead-of-time compiled version of an application, for example, to determine which debugging artifacts emitted during compilation should be used to translate crash and error reports.

The build ID is only available for ahead-of-time compiled programs. If a build ID is not available, the value is `null`.

## 静态方法

### stopStreamingTimeline

```dart
void stopStreamingTimeline()
```

Finishes capturing of timeline data started by [streamTimelineTo].

### streamTimelineTo

```dart
void streamTimelineTo(
  TimelineRecorder recorder, {
  String? path,
  List<TimelineStream> streams = const [
    TimelineStream.dart,
    TimelineStream.gc,
  ],
  bool enableProfiler = false,
  Duration samplingInterval = const Duration(microseconds: 1000),
})
```

Tells runtime to write timeline data using [recorder].

Timeline recording is enabled for the whole runtime and not for any specific isolate or isolate group.

Once started timeline recording will continue until it is stopped by [stopStreamingTimeline].

Some recorders write into a specific file (specified by [path]), while others write to system wide recording buffer.

The [streams] specifies which timeline streams to enable. Only [TimelineStream.dart] and [TimelineStream.gc] are enabled by default.

If [recorder] supports profiling data then setting [enableProfiler] to `true` will turn on sampling profiler, which will collect profiling samples with frequency specified by [samplingInterval]. These samples will then written into the timeline.

Throws [ArgumentError] iff:

- [path] is specified but [recorder] writes to a fixed location.
- [path] is not specified and [recorder] requires it.
- [enableProfiler] is `true` and [recorder] does not support writing out profiling data.
- [samplingInterval] is too small.

### writeHeapSnapshotToFile

```dart
void writeHeapSnapshotToFile(String filepath)
```

Writes a snapshot of the heap to [filepath].

The [filepath] should be a native file path that can be opened for writing. Relative paths will be relative to the current working directory. If the file already exists it will be overwritten.

**WARNING**: Only works on a native runtime in certain configurations. An [UnsupportedError] error is thrown if this functionality is not available (e.g. in product mode, in non-standalone VM, ...)

NOTE: This is an experimental function. We reserve the right to change or remove it in the future.
