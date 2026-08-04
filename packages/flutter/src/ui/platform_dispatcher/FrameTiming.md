---
title: FrameTiming
slug: FrameTiming-class
---

Time-related performance metrics of a frame.

If you're using the whole Flutter framework, please use [SchedulerBinding.addTimingsCallback] to get this. It's preferred over using [PlatformDispatcher.onReportTimings] directly because [SchedulerBinding.addTimingsCallback] allows multiple callbacks. If [SchedulerBinding] is unavailable, then see [PlatformDispatcher.onReportTimings] for how to get this.

The metrics in debug mode (`flutter run` without any flags) may be very different from those in profile and release modes due to the debug overhead. Therefore it's recommended to only monitor and analyze performance metrics in profile and release modes.

## 构造函数

### new

```dart
FrameTiming({
  required int vsyncStart,
  required int buildStart,
  required int buildFinish,
  required int rasterStart,
  required int rasterFinish,
  required int rasterFinishWallTime,
  int layerCacheCount = 0,
  int layerCacheBytes = 0,
  int pictureCacheCount = 0,
  int pictureCacheBytes = 0,
  int frameNumber = -1,
})
```

Construct [FrameTiming] with raw timestamps in microseconds.

This constructor is used for unit test only. Real [FrameTiming]s should be retrieved from [PlatformDispatcher.onReportTimings].

If the [frameNumber] is not provided, it defaults to `-1`.

### _

```dart
FrameTiming._(List<int> _data)
```

Construct [FrameTiming] with raw timestamps in microseconds.

List [timestamps] must have the same number of elements as [FramePhase.values].

This constructor is usually only called by the Flutter engine, or a test. To get the [FrameTiming] of your app, see [PlatformDispatcher.onReportTimings].

## 实例属性

### buildDuration
no setter
The duration to build the frame on the UI thread.

The build starts approximately when [PlatformDispatcher.onBeginFrame] is called. The [Duration] in the [PlatformDispatcher.onBeginFrame] callback is exactly the `Duration(microseconds: timestampInMicroseconds(FramePhase.buildStart))`.

The build finishes when [FlutterView.render] is called.

{@template dart.ui.FrameTiming.fps_smoothness_milliseconds}
To ensure smooth animations of X fps, this should not exceed 1000/X milliseconds.
{@endtemplate}
{@template dart.ui.FrameTiming.fps_milliseconds}
That's about 16ms for 60fps, and 8ms for 120fps.
{@endtemplate}

### frameNumber
no setter
The frame key associated with this frame measurement.

### layerCacheBytes
no setter
The number of bytes of image data used to cache layers during the frame.

See also [layerCacheCount], [layerCacheMegabytes], [pictureCacheCount] and [pictureCacheBytes].

### layerCacheCount
no setter
The number of layers stored in the raster cache during the frame.

See also [layerCacheBytes], [pictureCacheCount] and [pictureCacheBytes].

### layerCacheMegabytes
no setter
The number of megabytes of image data used to cache layers during the frame.

See also [layerCacheCount], [layerCacheBytes], [pictureCacheCount] and [pictureCacheBytes].

### pictureCacheBytes
no setter
The number of bytes of image data used to cache pictures during the frame.

See also [layerCacheCount], [layerCacheBytes], [pictureCacheCount] and [pictureCacheMegabytes].

### pictureCacheCount
no setter
The number of pictures stored in the raster cache during the frame.

See also [layerCacheCount], [layerCacheBytes] and [pictureCacheBytes].

### pictureCacheMegabytes
no setter
The number of megabytes of image data used to cache pictures during the frame.

See also [layerCacheCount], [layerCacheBytes], [pictureCacheCount] and [pictureCacheBytes].

### rasterDuration
no setter
The duration to rasterize the frame on the raster thread.

{@macro dart.ui.FrameTiming.fps_smoothness_milliseconds}
{@macro dart.ui.FrameTiming.fps_milliseconds}

### totalSpan
no setter
The timespan between vsync start and raster finish.

To achieve the lowest latency on an X fps display, this should not exceed 1000/X milliseconds.
{@macro dart.ui.FrameTiming.fps_milliseconds}

See also [vsyncOverhead], [buildDuration] and [rasterDuration].

### vsyncOverhead
no setter
The duration between receiving the vsync signal and starting building the frame.

## 实例方法

### timestampInMicroseconds

```dart
int timestampInMicroseconds(FramePhase phase)
```

This is a raw timestamp in microseconds from some epoch. The epoch in all [FrameTiming] is the same, but it may not match [DateTime]'s epoch.

