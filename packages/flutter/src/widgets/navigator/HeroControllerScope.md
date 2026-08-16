---
title: HeroControllerScope
slug: HeroControllerScope-class
---

用于承载 hero 控制器的继承组件（InheritedWidget）。

被承载的 hero 控制器会被 [child] 子树中的 navigator 获取。一旦某个 navigator 获取了该控制器，它就会阻止其子树下方的其他任何 navigator 再获取这个控制器。

[HeroControllerScope] 内的 hero 控制器同一时间只能订阅一个 navigator。如果该 hero 控制器订阅了多个 navigator，就会抛出断言错误。当同一个 [HeroControllerScope] 下并列存在多个 navigator 时，就可能出现这种情况。

## 构造函数

### new

```dart
const HeroControllerScope({
  Key? key,
  required HeroController? controller,
  required Widget child,
})
```

创建一个用于承载传入的 [controller] 的组件。

### none

```dart
const HeroControllerScope.none({Key? key, required Widget child})
```

创建一个组件，阻止子树接收上方的 hero 控制器。

## 静态方法

### maybeOf

```dart
HeroController? maybeOf(BuildContext context)
```

从最近的 [HeroControllerScope] 祖先节点获取 [HeroController]；如果不存在则返回 null。

调用此方法会在 [context] 中最近的 [HeroControllerScope]（如果存在的话）上建立依赖关系。

另请参阅：

- [HeroControllerScope.of]，与此方法类似，但在找不到 [HeroControllerScope] 祖先节点时会触发断言。

### of

```dart
HeroController of(BuildContext context)
```

从最近的 [HeroControllerScope] 祖先节点获取 [HeroController]。

如果找不到祖先节点，此方法会在调试模式下触发断言，并在发布模式下抛出异常。

调用此方法会在 [context] 中最近的 [HeroControllerScope] 上建立依赖关系。

另请参阅：

- [HeroControllerScope.maybeOf]，与此方法类似，但在找不到 [HeroControllerScope] 祖先节点时会返回 null。

## 实例属性

### controller

该组件内部承载的 hero 控制器。
