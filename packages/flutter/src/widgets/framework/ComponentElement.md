---
title: ComponentElement
slug: ComponentElement-class
---

一个由其他 [Element] 组合而成的 [Element]。

[ComponentElement] 不直接创建 [RenderObject]，而是通过创建其他 [Element] 来间接创建 [RenderObject]。

可以与 [RenderObjectElement] 对比。

## 构造函数

### new

```dart
ComponentElement(Widget widget)
```

创建一个以给定组件作为其配置的元素。

## 实例方法

### build

```dart
Widget build()
```

子类应该重写此函数，以实际调用其组件对应的 `build` 函数（例如 [StatelessWidget.build] 或 [State.build]）。

### performRebuild

```dart
void performRebuild()
```

重写
调用 [StatelessWidget] 对象的 [StatelessWidget.build] 方法（对于无状态组件），或调用 [State] 对象的 [State.build] 方法（对于有状态组件），然后更新组件树。

会在 [mount] 期间自动调用以生成首次构建，也会在需要更新元素时由 [rebuild] 调用。
