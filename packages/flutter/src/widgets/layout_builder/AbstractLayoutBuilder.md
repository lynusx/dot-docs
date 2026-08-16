---
title: AbstractLayoutBuilder
slug: AbstractLayoutBuilder-class
---

用于那些将构建过程推迟到布局阶段的组件的抽象超类。

与 [Builder] 组件类似，不同之处在于该实现会在布局阶段调用 [builder] 函数，并提供配置子组件树所需的 [LayoutInfoType]。

当子组件树依赖仅在布局阶段才可获得的信息，且不依赖子组件的固有尺寸时，这个类非常有用。

[LayoutInfoType] 通常应当是不可变的。该实现会利用 [LayoutInfoType] 类型的相等性来避免不必要的重建：如果布局阶段计算出的新 [LayoutInfoType] 与上一次的 [LayoutInfoType] 相同（由 `LayoutInfoType.==` 定义），则该实现会尽量避免再次调用 [builder]，除非 [updateShouldRebuild] 返回 true。为此，该组件生成的对应 [RenderObject] 会保留最新的 [LayoutInfoType]，这可能会使某个 [LayoutInfoType] 对象一直保留在内存中，直到该组件从树中移除。

子类必须返回一个混入了 [RenderAbstractLayoutBuilderMixin] 的 [RenderObject]。

## 构造函数

### new

```dart
const AbstractLayoutBuilder({Key? key})
```

创建一个将构建过程推迟到布局阶段的组件。

## 实例属性

### builder

无 setter
在布局阶段调用，用于构造组件树。

该 builder 不能返回 null。

## 实例方法

### updateShouldRebuild

```dart
bool updateShouldRebuild(
  covariant AbstractLayoutBuilder<LayoutInfoType> oldWidget,
)
```

即使布局约束相同，是否仍需再次调用 [builder]。

当该组件的配置发生更新时，很可能需要调用 [builder] 回调来构建该组件的子组件。不过，子类也可以提供一些无需重建子组件即可更新组件的方式。这类子类可以使用此方法来告知框架何时应当重建子组件。

框架调用此方法时，会询问新配置的组件是否需要重建，并将旧组件作为参数传入。

另请参阅：

- [State.setState] 和 [State.didUpdateWidget]，介绍了组件配置变更及其触发方式。
- [Element.update]，实际执行组件配置更新的方法。
