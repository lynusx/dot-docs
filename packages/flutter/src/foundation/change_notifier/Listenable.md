---
title: Listenable
slug: Listenable-class
---

一个维护监听器列表的对象。

这些监听器通常用于通知客户端该对象已被更新。

此接口有两个变体：

- [ValueListenable]，在 [Listenable] 接口的基础上增加了*当前值*这一概念的接口。

- [Animation]，在 [ValueListenable] 接口的基础上增加了方向（正向或反向）这一概念的接口。

Flutter API 中的许多类都使用或实现了这些接口，以下子类尤其相关：

- [ChangeNotifier]，可被继承或混入，用于创建实现 [Listenable] 接口的对象。

- [ValueNotifier]，用一个可变值实现了 [ValueListenable] 接口，该值被修改时会触发通知。

"通知客户端"（notify clients）、"发送通知"（send notifications）、"触发通知"（trigger notifications）和"发出通知"（fire notifications）这几种说法可互换使用。

另请参阅：

- [AnimatedBuilder]，一个组件，每当给定的 [Listenable] 触发通知时，就使用构建器回调进行重建。此组件常与 [Animation] 子类一起使用（因此得名），但绝不仅限于动画场景，它可以配合任何 [Listenable] 使用。它是 [AnimatedWidget] 的子类，后者可用于创建由 [Listenable] 驱动的组件。
- [ValueListenableBuilder]，一个组件，每当 [ValueListenable] 对象触发通知时，就使用构建器回调进行重建，并向构建器提供该对象的值。
- [InheritedNotifier]，一个抽象父类，供那些利用 [Listenable] 的通知、通过 [InheritedWidget] 机制在声明了依赖关系的后代组件中触发重建的组件使用。
- [Listenable.merge]，用于创建一个 [Listenable]：当列表中的任意一个其他 [Listenable] 触发通知时，它也会触发通知。

## 构造函数

### new

```dart
const Listenable()
```

此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

### merge

```dart
Listenable.merge(Iterable<Listenable?> listenables)
```

返回一个 [Listenable]：当给定的任意一个 [Listenable] 自身触发时，它也会触发。

一旦调用了此工厂方法，就不得再向该可迭代对象中添加或移除元素，否则会导致内存泄漏或异常。

该可迭代对象可以包含 null 值，这些值会被忽略。

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

注册一个闭包，在对象通知其监听器时调用。

### removeListener

```dart
void removeListener(VoidCallback listener)
```

从对象通知的闭包列表中，移除之前注册的闭包。
