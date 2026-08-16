---
title: MultiChildRenderObjectWidget
slug: MultiChildRenderObjectWidget-class
---

为拥有单个子组件列表的 [RenderObject] 子类进行配置的 [RenderObjectWidget] 的超类。（这个超类只提供该子组件列表的存储，并不实际提供更新逻辑。）

子类必须使用混入了 [ContainerRenderObjectMixin] 的 [RenderObject]，它提供了访问该容器渲染对象（属于 [children] 组件的渲染对象）子对象所需的功能。通常，子类会使用同时混入了 [ContainerRenderObjectMixin] 和 [RenderBoxContainerDefaultsMixin] 的 [RenderBox]。

子类必须实现 [createRenderObject] 和 [updateRenderObject]。

另请参阅：

- [Stack]：使用了 [MultiChildRenderObjectWidget]。
- [RenderStack]：关联渲染对象的一个示例实现。
- [SlottedMultiChildRenderObjectWidget]：配置的 [RenderObject] 不使用单一的子组件列表，而是将其子组件组织在命名槽位中。

## 构造函数

### new

```dart
const MultiChildRenderObjectWidget({
  Key? key,
  List<Widget> children = const <Widget>[],
})
```

为子类初始化字段。

## 实例属性

### children

树中位于此组件之下的组件。

如果这个列表将会被修改，通常明智的做法是在每个子组件上加上 [Key]，以便框架能够将旧配置与新配置匹配起来，并维护底层的渲染对象。

另外，Flutter 中的 [Widget] 是不可变的，所以像 `someMultiChildRenderObjectWidget.children.add(...)` 这样直接修改 [children]，或者像下面的示例代码那样操作，都会导致不正确的行为。每当子组件列表需要修改时，都应该提供一个新的列表对象。

```dart
// This code is incorrect.
class SomeWidgetState extends State<SomeWidget> {
  final List<Widget> _children = <Widget>[];

  void someHandler() {
    setState(() {
      _children.add(const ChildWidget());
    });
  }

  @override
  Widget build(BuildContext context) {
    // Reusing `List<Widget> _children` here is problematic.
    return Row(children: _children);
  }
}
```

下面的代码修正了上述问题。

```dart
class SomeWidgetState extends State<SomeWidget> {
  final List<Widget> _children = <Widget>[];

  void someHandler() {
    setState(() {
      // The key here allows Flutter to reuse the underlying render
      // objects even if the children list is recreated.
      _children.add(ChildWidget(key: UniqueKey()));
    });
  }

  @override
  Widget build(BuildContext context) {
    // Always create a new list of children as a Widget is immutable.
    return Row(children: _children.toList());
  }
}
```
