---
title: JsonUnsupportedObjectError
slug: JsonUnsupportedObjectError-class
---

当对象无法被序列化时，JSON 序列化过程会抛出的错误。

[unsupportedObject] 字段保存了序列化失败的那个对象。

如果对象不可直接序列化，序列化器会调用该对象的 `toJson` 方法。如果该调用失败，错误会被存储在 [cause] 字段中；如果该调用返回的对象仍不可直接序列化，则 [cause] 为 null。

## 实例属性

### cause

尝试转换该对象时抛出的异常。

### partialResult

转换过程中，直到发生错误之前得到的部分结果。

可能为 null。

### unsupportedObject

无法被序列化的对象。
