---
title: InheritedModel
slug: InheritedModel-class
---

一个 [InheritedWidget]，旨在作为模型的基类使用——这类模型的依赖者可能只依赖整体模型中的某一部分或某个"方面"（aspect）。

根据 [InheritedWidget.updateShouldNotify]，当一个 inherited widget 发生变化时，其依赖者会无条件地重建。此组件与之类似，区别在于其依赖者不会被无条件重建。

依赖 [InheritedModel] 的组件会用一个值来限定其依赖关系，该值表明它们依赖模型的哪个"方面"。当模型重建时，依赖者也会随之重建，但仅当模型中发生的变化对应于它们所提供的那个方面时才会如此。

类型参数 `T` 是模型方面对象的类型。

{@youtube 560 315 https://www.youtube.com/watch?v=ml5uefGgkaA}

组件通过一个静态方法 [InheritedModel.inheritFrom] 来创建对 [InheritedModel] 的依赖。该方法的 `context` 参数定义了模型变化时将被重建的子树。通常 `inheritFrom` 方法会从模型特定的静态 `maybeOf` 或 `of` 方法内部被调用，这种约定在许多进行查找操作的 Flutter 框架类中都能见到。例如：

```dart
class MyModel extends InheritedModel<String> {
  const MyModel({super.key, required super.child});

  // ...
  static MyModel? maybeOf(BuildContext context, [String? aspect]) {
    return InheritedModel.inheritFrom<MyModel>(context, aspect: aspect);
  }

  // ...
  static MyModel of(BuildContext context, [String? aspect]) {
    final MyModel? result = maybeOf(context, aspect);
    assert(result != null, 'Unable to find an instance of MyModel...');
    return result!;
  }
}
```

调用 `MyModel.of(context, 'foo')` 或 `MyModel.maybeOf(context, 'foo')` 意味着 `context` 只应在 `MyModel` 的 `foo` 方面发生变化时才重建。如果 `aspect` 为 null，则表示该模型支持所有方面。

{@tool snippet}
当 inherited model 重建时，[updateShouldNotify] 和 [updateShouldNotifyDependent] 方法会被用来决定哪些内容应当重建。如果 [updateShouldNotify] 返回 true，那么对于每个依赖者及其所依赖的一组方面对象，都会测试该 inherited model 的 [updateShouldNotifyDependent] 方法。[updateShouldNotifyDependent] 方法必须将这组方面依赖与模型自身的变化进行比较。例如：

```dart
class ABModel extends InheritedModel<String> {
  const ABModel({
   super.key,
   this.a,
   this.b,
   required super.child,
  });

  final int? a;
  final int? b;

  @override
  bool updateShouldNotify(ABModel oldWidget) {
    return a != oldWidget.a || b != oldWidget.b;
  }

  @override
  bool updateShouldNotifyDependent(ABModel oldWidget, Set<String> dependencies) {
    return (a != oldWidget.a && dependencies.contains('a'))
      || (b != oldWidget.b && dependencies.contains('b'));
  }

  // ...
}
```

{@end-tool}

在前面的示例中，[updateShouldNotifyDependent] 所检查的依赖项，正是传递给 `dependOnInheritedWidgetOfExactType` 的方面字符串。它们以 [Set] 的形式表示，因为一个组件可以依赖模型的多个方面。如果一个组件依赖该模型但未指定方面，那么模型中的变化将导致该组件被无条件重建。

{@tool dartpad}
此示例展示了如何实现 [InheritedModel]，以基于限定的依赖关系来重建组件。点击"Resize Logo"按钮时，只有 logo 组件会重建，而背景组件不受影响。

** See code in examples/api/lib/widgets/inherited_model/inherited_model.0.dart **
{@end-tool}

另请参阅：

- [InheritedWidget]，一种仅在其值发生变化时才通知依赖者的 inherited widget。
- [InheritedNotifier]，一种值可以是 [Listenable] 的 inherited widget，每当该值发出通知时，它都会通知依赖者。

## 构造函数

### new

```dart
const InheritedModel({Key? key, required Widget child})
```

创建一个支持按"方面"限定依赖关系的 inherited widget，即后代组件可以表明只有当模型的某个特定方面发生变化时，它才应该被重建。

## 静态方法

### inheritFrom

```dart
T? inheritFrom(BuildContext context, {Object? aspect})
```

使 [context] 依赖于类型为 T 的 [InheritedModel] 的指定 [aspect]。

当模型的给定 [aspect] 发生变化时，[context] 会被重建。[updateShouldNotifyDependent] 方法必须判断模型组件的变化是否对应某个 [aspect] 值。

此方法所创建的依赖关系，作用于类型为 T 的所有 [InheritedModel] 祖先，直至（并包括）第一个使 [isSupportedAspect] 返回 true 的祖先为止。

如果 [aspect] 为 null，此方法等同于 `context.dependOnInheritedWidgetOfExactType<T>()`。

如果不存在类型为 T 的祖先，则返回 null。

## 实例方法

### isSupportedAspect

```dart
bool isSupportedAspect(Object aspect)
```

如果此模型支持给定的 [aspect]，则返回 true。

默认返回 true：此模型支持所有方面。

子类可以重写此方法，以表明它们并非支持模型的所有方面。这种做法通常用于某个模型需要"遮蔽"祖先的某些方面的场景。

### updateShouldNotifyDependent

```dart
bool updateShouldNotifyDependent(
  covariant InheritedModel<T> oldWidget,
  Set<T> dependencies,
)
```

如果此模型与 [oldWidget] 之间的变化与 [dependencies] 中的任何一项匹配，则返回 true。
