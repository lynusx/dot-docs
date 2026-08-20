---
title: ByteConversionSink
slug: ByteConversionSink-class
---

[ByteConversionSink] 为转换器提供了一个接口，用于高效地传输字节数据。

该接口并不局限于接收单个非分块的字节列表，而是以分块的形式（每块本身也是字节列表）接收输入。

## 实例方法

### addSlice

```dart
void addSlice(List<int> chunk, int start, int end, bool isLast)
```

将下一个 [chunk] 添加到 `this`。

将由 [start] 到 [end]（不含 end）定义的字节添加到 `this`。

如果 [isLast] 为 `true`，则关闭 `this`。

与 `add` 不同，传入的 [chunk] 不能被持续持有。方法返回后，即可安全地覆写其中的数据。
