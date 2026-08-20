---
title: SendPort
slug: SendPort-class
---

向其对应的 [ReceivePort] 发送消息。

[SendPort] 由 [ReceivePort] 创建。任何通过 [SendPort] 发送的消息都会被投递给其对应的 [ReceivePort]。同一个 [ReceivePort] 可以对应多个 [SendPort]。

[SendPort] 可以被传递给其他 `Isolate`，并且在传递过程中保持相等性。

## 实例属性

### hashCode

无设置器（setter）
此发送端口的哈希码，与 == 运算符保持一致。

## 实例方法

### send

```dart
void send(Object? message)
```

通过此发送端口异步发送 [message]，发送给其对应的 [ReceivePort]。

如果发送方和接收方 `Isolate` 不共享同一份代码（例如使用 [Isolate.spawnUri] 创建的 `Isolate` 不会与创建它的 `Isolate` 共享代码），那么 [message] 的传递性对象图（transitive object graph）**只能**包含以下几类对象：

- `null`
- `true` 和 `false`
- [int]、[double]、[String] 的实例
- 通过 list、map 和 set 字面量创建的实例
- 由以下构造函数创建的实例：
- [List]、[Map]、[LinkedHashMap]、[Set] 和 [LinkedHashSet]
- [TransferableTypedData]
- [Capability]
- 来自 [ReceivePort.sendPort] 或 [RawReceivePort.sendPort] 的 [SendPort] 实例，且对应的接收端口是通过这些类的构造函数创建的。
- 表示以上提及类型之一的 [Type] 实例，以及 `Object`、`dynamic`、`void` 和 `Never`，还包括所有这些类型的可空变体。对于泛型类型，其类型参数也必须是可发送类型，整个类型才可发送。

如果发送方和接收方 `Isolate` 共享同一份代码（例如通过 [Isolate.spawn] 创建的 `Isolate`），那么 [message] 的传递性对象图可以包含任意对象，但以下情况除外：

- 带有原生资源的对象（例如 `NativeFieldWrapperClass1` 的子类）。例如，[Socket] 对象内部引用了带有原生资源的对象，因此无法发送。
- [ReceivePort]
- [DynamicLibrary]
- [Finalizable]
- [Finalizer]
- [NativeFinalizer]
- [UserTag]
- `MirrorReference`

自身被标记为 `@pragma('vm:isolate-unsendable')`，或继承、实现了这类被标记类的类，其实例都无法通过端口发送。

除上述例外情况外，任何对象都可以发送。被识别为不可变的对象（例如字符串）会被共享，而其他所有对象都会被复制。

发送操作会立即发生，复制传递性对象图可能耗费与图大小成线性关系的时间。发送本身不会阻塞（即不会等待接收方收到消息）。只要接收方 `Isolate` 的事件循环准备好投递消息，对应的接收端口就能收到该消息，与发送方 `Isolate` 当前在做什么无关。

注意：由于 Dart VM 在闭包如何表示所捕获状态方面的实现选择，闭包目前可能捕获比实际所需更多的状态，这会导致传递闭包比所需的更大。相关未解决的 bug 参见：http://dartbug.com/36983

## 操作符

### ==

```dart
bool operator ==(other)
```

测试 [other] 是否是指向与此 [SendPort] 相同 [ReceivePort] 的另一个 [SendPort]。
