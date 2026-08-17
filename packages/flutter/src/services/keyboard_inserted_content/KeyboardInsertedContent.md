---
title: KeyboardInsertedContent
slug: KeyboardInsertedContent-class
---

一个表示通过系统输入法插入的富内容（如 PNG 图片）的类。

此类中表示了以下数据：

- MIME 类型
- 字节数据
- URI

## 构造函数

### new

```dart
const KeyboardInsertedContent({
  required String mimeType,
  required String uri,
  Uint8List? data,
})
```

创建一个对象，用于表示从虚拟键盘插入的内容。

mime 类型和 URI 总会被提供，但字节数据可能为 null。

### fromJson

```dart
KeyboardInsertedContent.fromJson(Map<String, dynamic> metadata)
```

把从 Flutter 引擎接收到的 JSON 转换为此 Dart 类。

## 实例属性

### data

所插入内容的字节数据。

### hasData

no setter
一个便捷的获取器，用于检查所插入内容是否有可用的字节数据。

### mimeType

所插入内容的 mime 类型。

### uri

所插入内容的 URI（位置），通常是一个 "content://" URI。
</content>
