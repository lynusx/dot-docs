---
title: ProxyWidget
slug: ProxyWidget-class
---

拥有一个由外部提供的子组件，而不是自己构建新组件的组件。

可用作其他组件的基类，例如 [InheritedWidget] 和 [ParentDataWidget]。

另请参阅：

- [InheritedWidget]：用于引入子孙组件可读取的环境状态的组件。
- [ParentDataWidget]：用于填充其子组件的 [RenderObject] 的 [RenderObject.parentData] 槽位，从而配置父组件布局的组件。
- [StatefulWidget] 与 [State]：用于在生命周期中可以多次以不同方式构建的组件。
- [StatelessWidget]：在给定特定配置和环境状态的情况下，总是以相同方式构建的组件。
- [Widget]：关于组件的总体概览。

## 构造函数

### new

```dart
const ProxyWidget({Key? key, required Widget child})
```

创建一个恰好拥有一个子组件的组件。

## 实例属性

### child

树中位于此组件之下的组件。

{@template flutter.widgets.ProxyWidget.child}
This widget can only have one child. To lay out multiple children, let this widget's child be a widget such as [Row], [Column], or [Stack], which have a `children` property, and then provide the children to that widget.
{@endtemplate}
