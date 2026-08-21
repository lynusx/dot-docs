---
title: TooltipVisibility
slug: TooltipVisibility-class
---

覆盖后代 [Tooltip] 组件的可见性。

如果禁用，后代 [Tooltip] 组件在被点击、长按、鼠标悬停，或调用 `ensureTooltipVisible` 时都不会显示工具提示。这只是在视觉上禁用工具提示，仍会继续提供已提供的任何语义信息。

## 构造函数

### new

```dart
const TooltipVisibility({
  super.key,
  required bool visible,
  required Widget child,
})
```

创建一个用于配置 [Tooltip] 可见性的组件。

## 静态方法

### of

```dart
bool of(BuildContext context)
```

包裹给定上下文的最近一个此类实例的 [visible] 值。如果找不到任何实例，默认为 `true`。

## 实例属性

### child

组件树中位于此组件下方的组件。

可以用此组件包裹整个应用，以全局控制 [Tooltip] 的可见性。

{@macro flutter.widgets.ProxyWidget.child}

### visible

决定继承自此组件的 [Tooltip] 组件的可见性。
