---
title: RawZLibFilter
slug: RawZLibFilter-class
---

[RawZLibFilter] 类为 zlib 提供了一个底层接口。

## 构造函数

### deflateFilter

```dart
RawZLibFilter.deflateFilter({
  bool gzip = false,
  int level = ZLibOption.defaultLevel,
  int windowBits = ZLibOption.defaultWindowBits,
  int memLevel = ZLibOption.defaultMemLevel,
  int strategy = ZLibOption.strategyDefault,
  List<int>? dictionary,
  bool raw = false,
})
```

返回一个 [RawZLibFilter]，其 [process] 和 [processed] 方法用于压缩数据。

### inflateFilter

```dart
RawZLibFilter.inflateFilter({
  bool gzip = false,
  int windowBits = ZLibOption.defaultWindowBits,
  List<int>? dictionary,
  bool raw = false,
})
```

返回一个 [RawZLibFilter]，其 [process] 和 [processed] 方法用于解压数据。

## 实例方法

### process

```dart
void process(List<int> data, int start, int end)
```

处理一块数据。

只有在 [processed] 返回 `null` 时才能调用此方法。

### processed

```dart
List<int>? processed({bool flush = true, bool end = false})
```

获取一块已处理的数据。

当没有更多可用数据时，[processed] 将返回 `null`。对于非最后一次调用，将 [flush] 设为 `false` 可提升部分过滤器的性能。

最后一次调用 [processed] 时应将 [end] 设为 `true`，这样可确保在流上写入一个“结束”数据包。
