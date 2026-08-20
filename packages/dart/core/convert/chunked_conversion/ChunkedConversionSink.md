---
title: ChunkedConversionSink
slug: ChunkedConversionSink-class
---

[ChunkedConversionSink] 用于在分块转换过程中，更高效地在两个转换器之间传输数据。

基础的 `ChunkedConversionSink` 本质上就是一个 [Sink]，转换器可以直接使用普通的 `Sink`，但配合某些特化类型的 `ChunkedConversionSink` 时可能会更高效。

## 实例方法

### add

```dart
void add(T chunk)
```

向此 sink 添加分块数据。

当转换器作为 [StreamTransformer] 使用时，也会调用此方法。

### close

```dart
void close()
```

关闭此 sink。

这表示分块转换结束。当转换器作为 [StreamTransformer] 使用时，会调用此方法。
