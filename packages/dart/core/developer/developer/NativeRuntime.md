---
title: NativeRuntime
slug: NativeRuntime-class
---

原生运行时上可用的功能。

## 静态属性

### buildId

无设置器
正在运行的应用程序的构建 ID。

应用程序的构建 ID 是一个字符串，包含任意长度字节序列的十六进制表示形式。此字符串可用于匹配特定的提前编译（AOT）版本的应用程序，例如，用于确定应使用编译期间产生的哪些调试产物来解析崩溃和错误报告。

构建 ID 仅在提前编译的程序中可用。如果构建 ID 不可用，则该值为 `null`。

## 静态方法

### stopStreamingTimeline

```dart
void stopStreamingTimeline()
```

结束由 [streamTimelineTo] 启动的时间线数据采集。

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

通知运行时使用 [recorder] 写入时间线数据。

时间线记录是针对整个运行时启用的，而不是针对某个特定的 isolate 或 isolate 分组。

一旦启动，时间线记录会持续进行，直到通过 [stopStreamingTimeline] 停止。

部分记录器会写入 [path] 指定的特定文件，而另一些则会写入系统级的记录缓冲区。

[streams] 指定要启用哪些时间线流。默认只启用 [TimelineStream.dart] 和 [TimelineStream.gc]。

如果 [recorder] 支持性能分析数据，将 [enableProfiler] 设为 `true` 会开启采样分析器，它会以 [samplingInterval] 指定的频率收集性能分析样本。这些样本随后会被写入时间线。

在以下情况下会抛出 [ArgumentError]：

- 指定了 [path]，但 [recorder] 写入的是固定位置。
- 未指定 [path]，但 [recorder] 要求提供该参数。
- [enableProfiler] 为 `true`，但 [recorder] 不支持写出性能分析数据。
- [samplingInterval] 过小。

### writeHeapSnapshotToFile

```dart
void writeHeapSnapshotToFile(String filepath)
```

将堆快照写入 [filepath]。

[filepath] 应为可用于写入的原生文件路径。相对路径将相对于当前工作目录解析。如果文件已存在，将被覆盖。

**警告**：仅在特定配置下的原生运行时上可用。如果该功能不可用（例如在 product 模式下、非独立 VM 中等），会抛出 [UnsupportedError] 错误。

注意：这是一个实验性函数。我们保留在未来更改或移除它的权利。
