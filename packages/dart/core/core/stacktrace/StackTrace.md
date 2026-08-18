---
title: StackTrace
slug: StackTrace-class
---

所有堆栈跟踪（stack trace）对象都实现的一个接口。

[StackTrace] 用于向用户传达触发异常的调用序列信息。

这些对象由运行时创建，无法以编程方式创建。

## 构造函数

### fromString

```dart
StackTrace.fromString(String stackTraceString)
```

根据 [stackTraceString] 创建一个 `StackTrace` 对象。

创建的堆栈跟踪对象的 `toString` 方法将返回 `stackTraceString`。

`stackTraceString` 可以是其他堆栈跟踪返回的字符串，也可以是任意字符串。如果该字符串看起来不像堆栈跟踪，解析堆栈跟踪的代码很可能会失败，因此使用伪造的堆栈跟踪时应当谨慎。

## 静态属性

### current

no setter
返回当前堆栈跟踪的表示形式。

这与如下写法效果类似：

```dart
try { throw 0; } catch (_, stack) { return stack; }
```

该获取器会尽可能在不抛出异常的情况下实现这一效果。

### empty

一个不含任何信息的堆栈跟踪对象。

在需要堆栈跟踪但用户未提供时，会使用此堆栈跟踪作为默认值。

## 实例方法

### toString

```dart
String toString()
```

返回堆栈跟踪的 [String] 表示形式。

该字符串表示从抛出（throw）发生处到当前调用序列顶部的完整堆栈跟踪。

其字符串表示的确切格式尚未最终确定。
