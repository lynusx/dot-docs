---
title: ScrollConfiguration
slug: ScrollConfiguration-class
---

控制子树中 [Scrollable] 组件的行为。

滚动配置决定了 [child] 的后代所使用的 [ScrollPhysics] 和视口装饰。

## 构造函数

### new

```dart
const ScrollConfiguration({
  Key? key,
  required ScrollBehavior behavior,
  required Widget child,
})
```

创建一个用于控制子树中 [Scrollable] 组件行为的组件。

## 静态方法

### of

```dart
ScrollBehavior of(BuildContext context)
```

给定 [BuildContext] 下 [Scrollable] 组件所使用的 [ScrollBehavior]。

如果在给定 `context` 的作用域内没有 [ScrollConfiguration] 组件，则返回一个默认的 [ScrollBehavior] 实例。

## 实例属性

### behavior

[child] 的后代中 [Scrollable] 组件应表现出的行为。
