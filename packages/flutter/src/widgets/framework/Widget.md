---
title: Widget
slug: Widget-class
---

描述一个 [Element] 的配置。

组件（Widget）是 Flutter 框架中的核心类层次结构。一个组件是对用户界面某一部分的不可变描述。组件可以被膨胀（inflate）为元素（Element），元素负责管理底层的渲染树。

组件本身没有可变状态（其所有字段都必须是 final）。如果你希望将可变状态与组件关联起来，可以考虑使用 [StatefulWidget]，它会在每次被膨胀为元素并纳入树中时（通过 [StatefulWidget.createState]）创建一个 [State] 对象。

给定的组件可以在树中出现零次或多次。特别地，同一个组件可以被多次放置在树中。每次组件被放置到树中时，都会被膨胀为一个 [Element]，这意味着一个被多次纳入树中的组件会被膨胀多次。

[key] 属性控制着一个组件如何替换树中的另一个组件。如果两个组件的 [runtimeType] 和 [key] 属性分别满足 [operator==]，那么新组件会通过更新底层元素来替换旧组件（即，用新组件调用 [Element.update]）。否则，旧元素会从树中移除，新组件会被膨胀为一个元素，并将新元素插入树中。

另请参阅：

- [StatefulWidget] 与 [State]：用于在生命周期中可以多次以不同方式构建的组件。
- [InheritedWidget]：用于引入子孙组件可读取的环境状态的组件。
- [StatelessWidget]：在给定特定配置和环境状态的情况下，总是以相同方式构建的组件。

## 构造函数

### new

```dart
const Widget({Key? key})
```

为子类初始化 [key]。

## 静态方法

### canUpdate

```dart
bool canUpdate(Widget oldWidget, Widget newWidget)
```

`newWidget` 是否可以用来更新一个当前以 `oldWidget` 作为配置的 [Element]。

当且仅当两个组件的 [runtimeType] 和 [key] 属性满足 [operator==] 时，以给定组件作为配置的元素才能被更新为使用另一个组件作为配置。

如果这些组件没有键（键为 null），那么只要它们类型相同，就会被视为匹配，即使它们的子组件完全不同。

## 实例属性

### key

控制着一个组件如何替换树中的另一个组件。

如果两个组件的 [runtimeType] 和 [key] 属性分别满足 [operator==]，那么新组件会通过更新底层元素来替换旧组件（即，用新组件调用 [Element.update]）。否则，旧元素会从树中移除，新组件会被膨胀为一个元素，并将新元素插入树中。

此外，使用 [GlobalKey] 作为组件的 [key]，可以让元素在树中移动（更换父级）而不丢失状态。当发现一个新组件（其键和类型与同一位置之前的组件不匹配），但在上一帧的树中其他位置存在一个拥有相同全局键的组件时，该组件的元素就会被移动到新位置。

一般来说，作为另一个组件唯一子组件的组件不需要显式的键。

另请参阅：

- [Key] 和 [GlobalKey] 处的讨论。

## 实例方法

### createElement

```dart
Element createElement()
```

将此配置膨胀（inflate）为一个具体实例。

给定的组件可以在树中出现零次或多次。特别地，同一个组件可以被多次放置在树中。每次组件被放置到树中时，都会被膨胀为一个 [Element]，这意味着一个被多次纳入树中的组件会被膨胀多次。

### toStringShort

```dart
String toStringShort()
```

重写
关于此组件的简短文字描述。
