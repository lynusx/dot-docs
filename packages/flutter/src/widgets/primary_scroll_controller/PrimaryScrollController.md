---
title: PrimaryScrollController
slug: PrimaryScrollController-class
---

将一个 [ScrollController] 与子树关联起来。

{@youtube 560 315 https://www.youtube.com/watch?v=33_0ABjFJUU}

当 [ScrollView] 的 [ScrollView.primary] 设置为 true 时，该 [ScrollView] 会使用 [of] 来继承与其子树关联的 [PrimaryScrollController]。

一个没有设置 controller 或 primary 标志的 ScrollView，如果 [shouldInherit] 允许，将会继承 PrimaryScrollController。默认情况下，在移动平台上当 ScrollView 的滚动方向为 [Axis.vertical] 时，[shouldInherit] 为 true。这种自动继承行为可以通过 [automaticallyInheritForPlatforms] 和 [scrollDirection] 进行配置。

继承此 ScrollController 可以为子树中的滚动视图提供默认行为。例如，[Scaffold] 借助这一机制实现了 iOS 上的点击状态栏回到顶部手势。

PrimaryScrollController 处理的另一项默认行为是默认的 [ScrollAction]。如果一个 ScrollAction 没有被应用中其他获得焦点的部分处理，则会使用与 PrimaryScrollController 关联的滚动视图来求值该 ScrollAction，例如在执行诸如 Page Up/Page Down 之类的 [Shortcuts] 按键事件时。

另请参阅：

- [ScrollAction]，一个 [Action]，用于滚动包含当前 [primaryFocus] 的、或已附加到 PrimaryScrollController 的 [Scrollable]。
- [Shortcuts]，一个组件，为其后代建立一个 [ShortcutManager]，用于在通过映射到某个 [Intent] 的键盘组合键调用 [Action] 时使用。

## 构造函数

### new

```dart
const PrimaryScrollController({
  Key? key,
  required ScrollController? controller,
  Set<TargetPlatform> automaticallyInheritForPlatforms = _kMobilePlatforms,
  Axis? scrollDirection = Axis.vertical,
  required Widget child,
})
```

创建一个将 [ScrollController] 与子树关联起来的组件。

### none

```dart
const PrimaryScrollController.none({Key? key, required Widget child})
```

创建一个没有关联 [ScrollController] 的子树。

## 静态方法

### maybeOf

```dart
ScrollController? maybeOf(BuildContext context)
```

返回与给定 context 关联最紧密的 [ScrollController]。

如果没有与给定 context 关联的 [ScrollController]，则返回 null。

调用此方法会在 [context] 中与最近的 [PrimaryScrollController]（如果存在的话）建立依赖关系。

另请参阅：

- [PrimaryScrollController.maybeOf]，与此方法类似，但如果找不到 [PrimaryScrollController] 祖先，会触发 assert。

### of

```dart
ScrollController of(BuildContext context)
```

返回与给定 context 关联最紧密的 [ScrollController]。

如果找不到祖先，此方法会在 debug 模式下触发 assert，在 release 模式下抛出异常。

调用此方法会在 [context] 中与最近的 [PrimaryScrollController] 建立依赖关系。

另请参阅：

- [PrimaryScrollController.maybeOf]，与此方法类似，但如果找不到 [PrimaryScrollController] 祖先，会返回 null。

### shouldInherit

```dart
bool shouldInherit(BuildContext context, Axis scrollDirection)
```

如果此 PrimaryScrollController 被配置为在当前 [TargetPlatform] 和给定 [Axis] 下自动被继承，则返回 true。

通常不会直接调用此方法。如果 [ScrollView] 没有被提供 [ScrollController] 且 [ScrollView.primary] 未设置，[ScrollView] 会调用此方法。

如果已经向 [ScrollView.controller] 提供了 ScrollController，或者设置了 [ScrollView.primary]，则 ScrollView 不会调用此方法，因为此时它已经自行确定了是否要继承 PrimaryScrollController。

## 实例属性

### automaticallyInheritForPlatforms

此 controller 被配置为供 [ScrollView] 自动继承的 [TargetPlatform] 集合。

与 [scrollDirection] 结合使用。如果传给 [shouldInherit] 的 [Axis] 不是 [scrollDirection]，此设置会被忽略。

如果为空，则不会有任何轴向的 ScrollView 自动继承此 controller。默认值为 [TargetPlatformVariant.mobile]。

### controller

与子树关联的 [ScrollController]。

另请参阅：

- [ScrollView.controller]，其中讨论了指定滚动 controller 的用途。

### scrollDirection

此 controller 被配置为供 [ScrollView] 自动继承的 [Axis]。

与 [automaticallyInheritForPlatforms] 结合使用。如果当前 [TargetPlatform] 不在 [automaticallyInheritForPlatforms] 中，此设置会被忽略。

如果为 null，则不会有任何轴向的 [ScrollView] 自动继承此 controller。这与 [PrimaryScrollController.none] 不同。当一个 PrimaryScrollController 被继承后，ScrollView 会向组件树中插入 PrimaryScrollController.none，以阻止后续的后代 ScrollView 继续继承当前的 PrimaryScrollController。

关于正在发生的实际滚动方向，参见 [ScrollDirection]。

默认值为 [Axis.vertical]。
