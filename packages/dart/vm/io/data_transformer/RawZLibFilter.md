---
title: RawZLibFilter
slug: RawZLibFilter-class
---

The [RawZLibFilter] class provides a low-level interface to zlib.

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

Returns a [RawZLibFilter] whose [process] and [processed] methods compress data.

### inflateFilter

```dart
RawZLibFilter.inflateFilter({
  bool gzip = false,
  int windowBits = ZLibOption.defaultWindowBits,
  List<int>? dictionary,
  bool raw = false,
})
```

Returns a [RawZLibFilter] whose [process] and [processed] methods decompress data.

## 实例方法

### process

```dart
void process(List<int> data, int start, int end)
```

Process a chunk of data.

This method must only be called when [processed] returns `null`.

### processed

```dart
List<int>? processed({bool flush = true, bool end = false})
```

Get a chunk of processed data.

When there are no more data available, [processed] will return `null`. Set [flush] to `false` for non-final calls to improve performance of some filters.

The last call to [processed] should have [end] set to `true`. This will make sure an 'end' packet is written on the stream.

