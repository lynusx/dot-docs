---
title: FrameTiming
slug: FrameTiming-class
---

一帧与时间相关的性能指标。

如果使用完整的 Flutter 框架，请通过 [SchedulerBinding.addTimingsCallback] 获取此信息。相比直接使用 [PlatformDispatcher.onReportTimings]，更推荐这种方式，因为 [SchedulerBinding.addTimingsCallback] 支持注册多个回调。如果 [SchedulerBinding] 不可用，参阅 [PlatformDispatcher.onReportTimings] 了解如何获取此信息。

由于调试开销的存在，调试模式（不带任何参数运行 `flutter run`）下的指标可能与 profile 和 release 模式下的指标有很大差异，因此建议只在 profile 和 release 模式下监控和分析性能指标。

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

使用以微秒为单位的原始时间戳构造 [FrameTiming]。

此构造函数仅用于单元测试。真实的 [FrameTiming] 应从 [PlatformDispatcher.onReportTimings] 获取。

如果未提供 [frameNumber]，默认为 `-1`。

### _

```dart
FrameTiming._(List<int> _data)
```

使用以微秒为单位的原始时间戳构造 [FrameTiming]。

[timestamps] 列表的元素个数必须与 [FramePhase.values] 相同。

此构造函数通常只由 Flutter 引擎或测试调用。要获取应用的 [FrameTiming]，参阅 [PlatformDispatcher.onReportTimings]。

## 实例属性

### buildDuration

无设置器（no setter）
在 UI 线程上构建此帧所花费的时长。

构建大约在调用 [PlatformDispatcher.onBeginFrame] 时开始。[PlatformDispatcher.onBeginFrame] 回调中的 [Duration] 恰好等于 `Duration(microseconds: timestampInMicroseconds(FramePhase.buildStart))`。

构建在调用 [FlutterView.render] 时结束。

{@template dart.ui.FrameTiming.fps_smoothness_milliseconds}
要确保 X fps 下动画的流畅度，此值不应超过 1000/X 毫秒。
{@endtemplate}
{@template dart.ui.FrameTiming.fps_milliseconds}
对于 60fps 大约是 16ms，对于 120fps 大约是 8ms。
{@endtemplate}

### frameNumber

无设置器（no setter）
与此帧测量数据关联的帧键。

### layerCacheBytes

无设置器（no setter）
该帧期间用于缓存图层的图像数据字节数。

另请参阅 [layerCacheCount]、[layerCacheMegabytes]、[pictureCacheCount] 和 [pictureCacheBytes]。

### layerCacheCount

无设置器（no setter）
该帧期间光栅缓存中存储的图层数量。

另请参阅 [layerCacheBytes]、[pictureCacheCount] 和 [pictureCacheBytes]。

### layerCacheMegabytes

无设置器（no setter）
该帧期间用于缓存图层的图像数据兆字节数。

另请参阅 [layerCacheCount]、[layerCacheBytes]、[pictureCacheCount] 和 [pictureCacheBytes]。

### pictureCacheBytes

无设置器（no setter）
该帧期间用于缓存 picture 的图像数据字节数。

另请参阅 [layerCacheCount]、[layerCacheBytes]、[pictureCacheCount] 和 [pictureCacheMegabytes]。

### pictureCacheCount

无设置器（no setter）
该帧期间光栅缓存中存储的 picture 数量。

另请参阅 [layerCacheCount]、[layerCacheBytes] 和 [pictureCacheBytes]。

### pictureCacheMegabytes

无设置器（no setter）
该帧期间用于缓存 picture 的图像数据兆字节数。

另请参阅 [layerCacheCount]、[layerCacheBytes]、[pictureCacheCount] 和 [pictureCacheBytes]。

### rasterDuration

无设置器（no setter）
在光栅线程上栅格化此帧所花费的时长。

{@macro dart.ui.FrameTiming.fps_smoothness_milliseconds}
{@macro dart.ui.FrameTiming.fps_milliseconds}

### totalSpan

无设置器（no setter）
从 vsync 开始到光栅化完成之间的时间跨度。

要在 X fps 的显示屏上实现最低延迟，此值不应超过 1000/X 毫秒。
{@macro dart.ui.FrameTiming.fps_milliseconds}

另请参阅 [vsyncOverhead]、[buildDuration] 和 [rasterDuration]。

### vsyncOverhead

无设置器（no setter）
从收到 vsync 信号到开始构建该帧之间的时长。

## 实例方法

### timestampInMicroseconds

```dart
int timestampInMicroseconds(FramePhase phase)
```

这是一个以微秒为单位、相对于某个纪元（epoch）的原始时间戳。所有 [FrameTiming] 使用的纪元都相同，但可能与 [DateTime] 的纪元不一致。
