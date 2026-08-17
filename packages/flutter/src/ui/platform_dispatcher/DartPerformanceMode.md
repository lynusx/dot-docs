---
title: DartPerformanceMode
slug: DartPerformanceMode-enum
---

用于调优 Dart VM 垃圾回收性能的各种性能模式。

维护此枚举的开发者请注意，其顺序需要与 [dart_api.h](https://github.com/dart-lang/sdk/blob/main/runtime/include/dart_api.h#L1302) 中的 `Dart_PerformanceMode` 保持一致。

## 枚举值

### balanced

这是 Dart VM 所处的默认模式。

### latency

以吞吐量和内存开销为代价，优化低延迟：通过以更小的批次执行工作（需要更多开销）或延迟执行工作（需要更多内存）来实现。嵌入层不应无限期地停留在此模式下。

### throughput

以延迟和内存开销为代价，优化高吞吐量：通过以更大的批次、伴随更多中间增长来执行工作实现。

### memory

以吞吐量和延迟为代价，优化低内存占用：通过更频繁地执行工作来实现。
