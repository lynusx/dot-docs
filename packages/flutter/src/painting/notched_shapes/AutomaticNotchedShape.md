---
title: AutomaticNotchedShape
slug: AutomaticNotchedShape-class
---

一个由 [ShapeBorder] 创建的 [NotchedShape]。

可以提供两个形状。[host] 是使用 [NotchedShape] 的组件（通常是 [BottomAppBar]）的形状。从 [host] 中减去 [guest] 即可创建缺口（通常用于为 [FloatingActionButton] 腾出空间）。

## 构造函数

### new

```dart
const AutomaticNotchedShape(ShapeBorder host, [ShapeBorder? guest])
```

创建一个由两个 [ShapeBorder] 定义的 [NotchedShape]。

[guest] 可以为 null，此时即使 [getOuterPath] 提供了 guest 矩形也不会创建缺口。

## 实例属性

### guest

要从 [host] 中减去以形成缺口的形状。

此形状不能依赖 [TextDirection]，因为 [NotchedShape] 无法获取文本方向。

如果此值为 null，[getOuterPath] 会忽略 guest 矩形。

### host

使用 [NotchedShape] 的组件（通常是 [BottomAppBar]）的形状。

此形状不能依赖 [TextDirection]，因为 [NotchedShape] 无法获取文本方向。
