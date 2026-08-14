---
title: ChangeNotifier
slug: ChangeNotifier-class
---

一个可被继承或混入的类，它使用 [VoidCallback] 提供一套变更通知 API。

添加监听器的时间复杂度为 O(1)，移除监听器和分发通知的时间复杂度为 O(N)（N 为监听器的数量）。

## 将 ChangeNotifier 子类用于数据模型

一个数据结构可以继承或混入 [ChangeNotifier] 来实现 [Listenable] 接口，从而可以配合那些监听 [Listenable] 变化的组件使用，例如 [ListenableBuilder]。

{@tool dartpad}
下面的示例实现了一个简单的计数器，利用 [ListenableBuilder] 将重建范围限制在仅包含计数的 [Text] 组件上。当前计数存储在一个 [ChangeNotifier] 子类中，当其值发生变化时，会重建 [ListenableBuilder] 的内容。

** See code in examples/api/lib/widgets/transitions/listenable_builder.2.dart **
{@end-tool}

{@tool dartpad}
在此示例中，[ChangeNotifier] 子类封装了一个列表，每当有新项添加到列表中时就会通知客户端。此示例仅支持添加项；作为练习，可以考虑添加用于从列表中移除项的按钮。

** See code in examples/api/lib/widgets/transitions/listenable_builder.3.dart **
{@end-tool}

另请参阅：

- [ValueNotifier]，是包装单个值的 [ChangeNotifier]。

## 静态方法

### debugAssertNotDisposed

```dart
bool debugAssertNotDisposed(ChangeNotifier notifier)
```

供子类用于断言该 [ChangeNotifier] 尚未被释放（dispose）。

{@tool snippet}
[debugAssertNotDisposed] 函数只应在断言（assert）内部调用，如下例所示。

```dart
class MyNotifier with ChangeNotifier {
  void doUpdate() {
    assert(ChangeNotifier.debugAssertNotDisposed(this));
    // ...
  }
}
```

{@end-tool}

### maybeDispatchObjectCreation

```dart
void maybeDispatchObjectCreation(ChangeNotifier object)
```

将 [object] 的创建事件分发给 [FlutterMemoryAllocations.instance]。

如果该事件已经被分发过，或者 [kFlutterMemoryAllocationsEnabled] 为 false，则此方法不执行任何操作。

像 leak_tracker 这样的工具会利用对象创建事件，在事件发生的那一刻获取调用栈，从而帮助开发者定位对象的所有者，以便进行问题排查。

但由于 [ChangeNotifier] 是一个混入，它没有自己的构造函数。因此，它会在第一次调用 `addListener` 时传递对象创建信息，这会导致调用栈指向 `addListener`，而不是构造函数。

为了便于调试，请在类的构造函数中调用 [ChangeNotifier.maybeDispatchObjectCreation]，这有助于定位对象的所有者。

请确保在条件 `if (kFlutterMemoryAllocationsEnabled) ...` 中调用它，这样当该标志为 false 时，此方法就会被 tree shaking 移除。

## 实例属性

### hasListeners

无设置器
当前是否有任何监听器已注册。

客户端不应依赖此值来决定自身行为，因为如果某个监听器的逻辑会因为另一个监听器开始或停止监听而改变，将导致极难追踪的 bug。不过，子类可以利用此信息来决定在没有监听器时是否要执行某些工作；例如，在添加监听器时恢复一个 [Stream]，在移除监听器时暂停它。

典型的用法是重写 [addListener]，在调用 `super.addListener()` 之前检查 [hasListeners] 是否为 false，如果是，则开始执行确定何时调用 [notifyListeners] 所需的工作；类似地，重写 [removeListener]，在调用 `super.removeListener()` 之后检查 [hasListeners] 是否为 false，如果是，则停止该项工作。

如果 [dispose] 已被调用，此方法返回 false。

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

override
注册一个闭包，在对象发生变化时调用。

如果给定的闭包已经注册过，则会再添加一个实例，必须以相同的移除次数移除它，才能使其停止被调用。

此方法不得在 [dispose] 被调用之后调用。

{@template flutter.foundation.ChangeNotifier.addListener}
如果一个监听器被添加两次，并在一次迭代中（例如响应某次通知时）只被移除一次，它仍然会再次被调用。相反，如果它被移除的次数与注册的次数相同，那么它就不会再被调用。这种看似奇怪的行为，是因为 [ChangeNotifier] 无法判断到底是哪一个监听器被移除了（因为它们是完全相同的），所以只要它知道还有监听器处于注册状态，就会保守地继续调用所有监听器。

当在两个各自将所有注册转发给同一个上游对象的独立对象上注册同一个监听器时，就可能意外观察到这种令人意外的行为。
{@endtemplate}

另请参阅：

- [removeListener]，用于从对象发生变化时会被通知的闭包列表中移除之前注册的闭包。

### dispose

```dart
void dispose()
```

释放该对象使用的所有资源。

调用此方法后，该对象将处于不可用状态，应予以丢弃（对象释放后再调用 [addListener] 将抛出异常）。

此方法只应由该对象的所有者调用。

此方法不会通知监听器，调用后会清空监听器列表。此类的使用者必须自行决定是否在释放之前立即通知监听器。

### notifyListeners

```dart
void notifyListeners()
```

调用所有已注册的监听器。

每当对象发生变化时都应调用此方法，以通知可能关注该对象变化的客户端。在本次迭代过程中新添加的监听器不会被遍历到；在本次迭代过程中被移除的监听器，一旦被移除也不会再被遍历到。

监听器抛出的异常会被捕获，并通过 [FlutterError.reportError] 报告。

此方法不得在 [dispose] 被调用之后调用。

在重入式地移除一个已被多次注册的监听器时（例如响应某次通知），可能会产生令人意外的行为，详见 [removeListener] 中的讨论。

### removeListener

```dart
void removeListener(VoidCallback listener)
```

override
从对象发生变化时会被通知的闭包列表中，移除之前注册的闭包。

如果给定的监听器尚未注册，此调用会被忽略。

如果 [dispose] 已被调用，此方法会立即返回。

{@macro flutter.foundation.ChangeNotifier.addListener}

另请参阅：

- [addListener]，用于注册一个在对象发生变化时调用的闭包。
