---
title: NotchedShape
slug: NotchedShape-class
---

一个轮廓带有缺口的形状。

通常用作"host"组件的轮廓，以形成容纳"guest"组件的缺口。例如 [BottomAppBar] 可能带有一个缺口来容纳 [FloatingActionButton]。

另请参阅：

- [ShapeBorder]，定义没有动态缺口的形状边框。
- [AutomaticNotchedShape]，从 [ShapeBorder] 到 [NotchedShape] 的适配器。

## 构造函数

### new

```dart
const NotchedShape()
```

抽象 const 构造函数。此构造函数使子类可以提供 const 构造函数，以便在 const 表达式中使用。

## 实例方法

### getOuterPath

```dart
Path getOuterPath(Rect host, Rect? guest)
```

创建一个 [Path]，描述该形状的轮廓。

`host` 是该形状的边界矩形。

`guest` 是将要形成缺口的形状的边界矩形。当没有 guest 时，此值为 null。
