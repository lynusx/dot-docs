---
title: RenderConstrainedBox
slug: RenderConstrainedBox-class
---

Imposes additional constraints on its child.

A render constrained box proxies most functions in the render box protocol to its child, except that when laying out its child, it tightens the constraints provided by its parent by enforcing the [additionalConstraints] as well.

For example, if you wanted [child] to have a minimum height of 50.0 logical pixels, you could use `const BoxConstraints(minHeight: 50.0)` as the [additionalConstraints].

## 构造函数

### new

```dart
RenderConstrainedBox({
  RenderBox? child,
  required BoxConstraints additionalConstraints,
})
```

Creates a render box that constrains its child.

The [additionalConstraints] argument must be valid.

## 实例属性

### additionalConstraints
no setter
Additional constraints to apply to [child] during layout.

