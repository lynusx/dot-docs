---
title: InheritedElement
slug: InheritedElement-class
---

以 [InheritedWidget] 作为其配置的 [Element]。

## 构造函数

### new

```dart
InheritedElement(Widget widget)
```

创建一个以给定组件作为其配置的元素。

## 实例方法

### getDependencies

```dart
Object? getDependencies(Element dependent)
```

返回通过 [setDependencies] 为 [dependent] 记录的依赖值。

每个依赖元素都映射到一个单一的对象值，该值表示该元素如何依赖此 [InheritedElement]。这个值默认是 null，默认情况下依赖元素会无条件地重建。

子类可以借助 [updateDependencies] 管理这些值，以便在 [notifyDependent] 中选择性地重建依赖元素。

这个方法通常只在 [updateDependencies] 的重写实现中调用。

另请参阅：

- [updateDependencies]：每当通过 [dependOnInheritedWidgetOfExactType] 创建一个依赖关系时都会调用它。
- [setDependencies]：为依赖元素设置依赖值。
- [notifyDependent]：可以重写它，利用依赖元素的依赖值来决定是否需要重建该依赖元素。
- [InheritedModel]：一个使用此方法管理依赖值的类的示例。

### notifyClients

```dart
void notifyClients(InheritedWidget oldWidget)
```

重写
通过调用 [Element.didChangeDependencies]，通知所有依赖元素此继承组件已经发生变化。

这个方法只能在构建阶段调用。通常在继承组件被重建时会自动调用这个方法，例如作为在该继承组件之上调用 [State.setState] 的结果。

另请参阅：

- [InheritedNotifier]：[InheritedWidget] 的一个子类，当其 [Listenable] 发出通知时也会调用此方法。

### notifyDependent

```dart
void notifyDependent(
  covariant InheritedWidget oldWidget,
  Element dependent,
)
```

由 [notifyClients] 针对每个依赖元素调用。

默认情况下会调用 `dependent.didChangeDependencies()`。

子类可以重写此方法，根据 [getDependencies] 的值来选择性地调用 [didChangeDependencies]。

另请参阅：

- [updateDependencies]：每当通过 [dependOnInheritedWidgetOfExactType] 创建一个依赖关系时都会调用它。
- [getDependencies]：返回某个依赖元素的当前值。
- [setDependencies]：为依赖元素设置值。
- [InheritedModel]：一个使用此方法管理依赖值的类的示例。

### removeDependent

```dart
void removeDependent(Element dependent)
```

由 [Element.deactivate] 调用，用于从此 [InheritedElement] 中移除给定的 `dependent` [Element]。

在依赖元素被移除之后，当此 [InheritedElement] 通知其依赖元素时，将不再对它调用 [Element.didChangeDependencies]。

子类可以重写此方法，以释放为某个 [dependent] 保留的任何资源。

### setDependencies

```dart
void setDependencies(Element dependent, Object? value)
```

为 [dependent] 设置 [getDependencies] 所返回的值。

每个依赖元素都映射到一个单一的对象值，该值表示该元素如何依赖此 [InheritedElement]。[updateDependencies] 方法默认会将此值设为 null，以便依赖元素无条件地重建。

子类可以借助 [updateDependencies] 管理这些值，以便在 [notifyDependent] 中选择性地重建依赖元素。

这个方法通常只在 [updateDependencies] 的重写实现中调用。

另请参阅：

- [updateDependencies]：每当通过 [dependOnInheritedWidgetOfExactType] 创建一个依赖关系时都会调用它。
- [getDependencies]：返回某个依赖元素的当前值。
- [notifyDependent]：可以重写它，利用依赖元素的 [getDependencies] 值来决定是否需要重建该依赖元素。
- [InheritedModel]：一个使用此方法管理依赖值的类的示例。

### updateDependencies

```dart
void updateDependencies(Element dependent, Object? aspect)
```

在添加一个新的 [dependent] 时，由 [dependOnInheritedWidgetOfExactType] 调用。

每个依赖元素都可以通过 [setDependencies] 映射到一个单一的对象值。这个方法可以通过 [getDependencies] 查找现有的依赖值。

默认情况下，这个方法会将 [dependent] 的继承依赖值设为 null，这仅用于记录对 [dependent] 的无条件依赖。

子类可以管理自己的依赖值，以便在 [notifyDependent] 中选择性地重建依赖元素。

另请参阅：

- [getDependencies]：返回某个依赖元素的当前值。
- [setDependencies]：为依赖元素设置值。
- [notifyDependent]：可以重写它，利用依赖元素的依赖值来决定是否需要重建该依赖元素。
- [InheritedModel]：一个使用此方法管理依赖值的类的示例。

### updated

```dart
void updated(InheritedWidget oldWidget)
```

重写
如果 [InheritedWidget.updateShouldNotify] 返回 true，则对所有依赖元素调用 [Element.didChangeDependencies]。

由 [update] 在 [build] 之前调用。

调用 [notifyClients] 来实际触发通知。
