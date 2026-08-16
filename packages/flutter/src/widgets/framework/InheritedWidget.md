---
title: InheritedWidget
slug: InheritedWidget-class
---

用于高效地向组件树下层传播信息的组件的基类。

{@youtube 560 315 https://www.youtube.com/watch?v=og-vJqLzg2c}

要从某个构建上下文获取特定类型的继承组件的最近实例，可以使用 [BuildContext.dependOnInheritedWidgetOfExactType]。

以这种方式被引用的继承组件，会在其自身状态发生变化时导致消费者重建。

{@youtube 560 315 https://www.youtube.com/watch?v=Zbm3hjPjQMk}

{@tool snippet}

下面是一个名为 `FrogColor` 的继承组件的骨架：

```dart
class FrogColor extends InheritedWidget {
  const FrogColor({
    super.key,
    required this.color,
    required super.child,
  });

  final Color color;

  static FrogColor? maybeOf(BuildContext context) {
    return context.dependOnInheritedWidgetOfExactType<FrogColor>();
  }

  static FrogColor of(BuildContext context) {
    final FrogColor? result = maybeOf(context);
    assert(result != null, 'No FrogColor found in context');
    return result!;
  }

  @override
  bool updateShouldNotify(FrogColor oldWidget) => color != oldWidget.color;
}
```

{@end-tool}

## 实现 `of` 和 `maybeOf` 方法

惯例是在 [InheritedWidget] 上提供两个静态方法 `of` 和 `maybeOf`，它们内部调用 [BuildContext.dependOnInheritedWidgetOfExactType]。这样类就可以自行定义在作用域内找不到该组件时的回退逻辑。

`of` 方法通常返回一个非空实例，如果找不到 [InheritedWidget] 就会触发断言失败；而 `maybeOf` 方法返回一个可空实例，如果找不到 [InheritedWidget] 就返回 null。`of` 方法通常是通过内部调用 `maybeOf` 来实现的。

有时，`of` 和 `maybeOf` 方法返回的是某些数据，而不是继承组件本身；例如在这个例子中，它本可以返回一个 [Color] 而不是 `FrogColor` 组件。

有时，继承组件是另一个类的实现细节，因此是私有的。这种情况下，`of` 和 `maybeOf` 方法通常改为实现在那个公开类上。例如，[Theme] 是作为一个构建了私有继承组件的 [StatelessWidget] 来实现的；[Theme.of] 使用 [BuildContext.dependOnInheritedWidgetOfExactType] 查找那个私有继承组件，然后返回其中的 [ThemeData]。

## 调用 `of` 或 `maybeOf` 方法

使用 `of` 或 `maybeOf` 方法时，传入的 `context` 必须是该 [InheritedWidget] 的子孙，也就是说它在树中必须位于该 [InheritedWidget] "之下"。

{@tool snippet}

在这个例子中，所使用的 `context` 来自 [Builder]，它是 `FrogColor` 组件的子组件，所以这样可以正常工作。

```dart
// continuing from previous example...
class MyPage extends StatelessWidget {
  const MyPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: FrogColor(
        color: Colors.green,
        child: Builder(
          builder: (BuildContext innerContext) {
            return Text(
              'Hello Frog',
              style: TextStyle(color: FrogColor.of(innerContext).color),
            );
          },
        ),
      ),
    );
  }
}
```

{@end-tool}

{@tool snippet}

在这个例子中，所使用的 `context` 来自 `MyOtherPage` 组件，它是 `FrogColor` 组件的父组件，所以这样无法正常工作，调用 `FrogColor.of` 时会触发断言失败。

```dart
// continuing from previous example...

class MyOtherPage extends StatelessWidget {
  const MyOtherPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: FrogColor(
        color: Colors.green,
        child: Text(
          'Hello Frog',
          style: TextStyle(color: FrogColor.of(context).color),
        ),
      ),
    );
  }
}
```

{@end-tool} {@youtube 560 315 https://www.youtube.com/watch?v=1t-8rBCGBYw}

另请参阅：

- [StatefulWidget] 与 [State]：用于在生命周期中可以多次以不同方式构建的组件。
- [StatelessWidget]：在给定特定配置和环境状态的情况下，总是以相同方式构建的组件。
- [Widget]：关于组件的总体概览。
- [InheritedNotifier]：一种其值可以是 [Listenable] 的继承组件，每当该值发出通知时，就会通知其依赖者。
- [InheritedModel]：一种允许客户端订阅其值某个子部分变化的继承组件。

## 构造函数

### new

```dart
const InheritedWidget({Key? key, required Widget child})
```

抽象的 const 构造函数。这个构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。

## 实例方法

### updateShouldNotify

```dart
bool updateShouldNotify(covariant InheritedWidget oldWidget)
```

框架是否应该通知继承自此组件的组件。

当此组件被重建时，有时我们需要重建继承自它的组件，但有时不需要。例如，如果此组件所持有的数据与 `oldWidget` 所持有的数据相同，那么就不需要重建那些继承了 `oldWidget` 所持有数据的组件。

框架通过调用这个函数来区分这些情况，调用时传入之前占据树中此位置的组件作为参数。可以保证给定的组件与此对象拥有相同的 [runtimeType]。
