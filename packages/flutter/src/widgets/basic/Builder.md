---
title: Builder
slug: Builder-class
---

一个无状态的工具组件，其 [build] 方法使用 [builder] 回调来创建组件的子组件。

{@youtube 560 315 https://www.youtube.com/watch?v=xXNOkIuSYuA}

该组件是定义一个 [StatelessWidget] 子类的内联替代方案。例如，与其像下面这样定义一个组件：

```dart
class Foo extends StatelessWidget {
  const Foo({super.key});
  @override
  Widget build(BuildContext context) => const Text('foo');
}
```

……并按通常方式使用它：

```dart
// continuing from previous example...
const Center(child: Foo())
```

……不如一步完成定义和使用，而不用定义一个新的组件类：

```dart
Center(
  child: Builder(
    builder: (BuildContext context) => const Text('foo'),
  ),
)
```

上述两种写法与直接创建子组件（不插入中间组件）的区别在于，额外的组件会带来一个额外的 [BuildContext] 元素。当组件树中包含一个 InheritedWidget，并被诸如 [Scaffold.of] 这样会访问子组件 BuildContext 祖先节点的方法引用时，这种区别尤为明显。

在以下示例中，按钮的 `onPressed` 回调无法通过 [Scaffold.of] 找到外层的 [ScaffoldState]：

```dart
Widget build(BuildContext context) {
  return Scaffold(
    body: Center(
      child: TextButton(
        onPressed: () {
          // Fails because Scaffold.of() doesn't find anything
          // above this widget's context.
          print(Scaffold.of(context).hasAppBar);
        },
        child: const Text('hasAppBar'),
      )
    ),
  );
}
```

[Builder] 组件会引入一个额外的 [BuildContext] 元素，因此 [Scaffold.of] 方法能够成功执行。

```dart
Widget build(BuildContext context) {
  return Scaffold(
    body: Builder(
      builder: (BuildContext context) {
        return Center(
          child: TextButton(
            onPressed: () {
              print(Scaffold.of(context).hasAppBar);
            },
            child: const Text('hasAppBar'),
          ),
        );
      },
    ),
  );
}
```

另请参阅：

- [StatefulBuilder]，一个有状态的工具组件，其 [build] 方法使用 [builder] 回调来创建组件的子组件。

## 构造函数

### new

```dart
const Builder({Key? key, required WidgetBuilder builder})
```

创建一个将构建过程委托给回调函数的组件。

## 实例属性

### builder

用于获取子组件的调用函数。

每当该组件被包含在其父组件的构建中，且它所同步的旧组件（如果有）具有不同的对象标识时，就会调用这个函数。通常父组件的 build 方法会构建一棵新的组件树，因此新的 Builder 子组件与对应的旧组件不会 [identical]（相同）。
