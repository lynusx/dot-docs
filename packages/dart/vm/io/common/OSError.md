---
title: OSError
slug: OSError-class
---

一个 [Exception]，其中保存着来自操作系统的错误信息。

## 构造函数

### new

```dart
const OSError([String message = "", int errorCode = noErrorCode])
```

根据消息和错误代码创建一个 OSError 对象。

## 静态属性

### noErrorCode

用于表示没有可用的操作系统错误代码的常量。

## 实例属性

### errorCode

操作系统提供的错误代码。

如果该错误没有关联的错误代码，则该值为 [OSError.noErrorCode]。

### message

操作系统提供的错误消息。如果该错误没有关联的消息，则该值为空。

## 实例方法

### toString

```dart
String toString()
```

将 OSError 对象转换为字符串表示形式。
