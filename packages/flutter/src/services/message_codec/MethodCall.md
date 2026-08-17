---
title: MethodCall
slug: MethodCall-class
---

一个命令对象，表示对某个具名方法的调用。

## 构造函数

### new

```dart
const MethodCall(String method, [dynamic arguments])
```

创建一个 [MethodCall]，表示使用指定的 [arguments] 调用 [method]。

## 实例属性

### arguments

该方法的参数。

必须是所使用的 [MethodCodec] 的有效值。

此属性为 `dynamic` 类型，这意味着访问该属性时会跳过类型检查。为了将运行时类型错误的风险降到最低，访问该值时应将其转换为 `Object?`。

### method

要调用的方法名称。
