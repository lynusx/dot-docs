---
title: MaterialStateOutlineInputBorder
slug: MaterialStateOutlineInputBorder-class
---

定义一个同时也是 [MaterialStateProperty] 的 [OutlineInputBorder]。

此类的存在是为了让具有 [OutlineInputBorder] 类型属性的组件也能接受 [MaterialStateProperty<OutlineInputBorder>] 类型的值。material 状态输入边框属性表示一种取决于组件"交互状态"的输入边框。此状态用一个 [MaterialState] 的 [Set] 表示，例如 [MaterialState.pressed]、[MaterialState.focused] 和 [MaterialState.hovered]。

[MaterialStateOutlineInputBorder] 只能用于文档中明确说明支持它的组件，例如 [InputDecoration.border]。

要使用 [MaterialStateOutlineInputBorder]，可以选择以下两种方式之一：1. 创建 [MaterialStateOutlineInputBorder] 的子类，并实现抽象方法 `resolve`。2. 使用 [MaterialStateOutlineInputBorder.resolveWith]，并传入一个用于在给定状态下解析颜色的回调函数。

如果将 [MaterialStateOutlineInputBorder] 用于不支持解析 [MaterialStateProperty<OutlineInputBorder>] 的属性或参数，则其默认颜色值会用于所有状态。

要定义一个 `const` 的 [MaterialStateOutlineInputBorder]，需要继承 [MaterialStateOutlineInputBorder] 并重写其 [resolve] 方法。还需要向父类构造函数提供一个 `defaultValue`，以便在编译期就能确定其默认颜色。

## 构造函数

### new

```dart
const MaterialStateOutlineInputBorder()
```

抽象 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可用于 const 表达式中。

### resolveWith

```dart
const MaterialStateOutlineInputBorder.resolveWith(
  MaterialPropertyResolver<InputBorder> callback,
)
```

根据 [MaterialPropertyResolver<InputBorder>] 回调函数创建一个 [MaterialStateOutlineInputBorder]。

如果作为常规输入边框使用，则会使用在默认状态（空状态集合）下解析出的边框。

给定的回调参数在默认状态下必须返回一个非空的文字样式。

## 实例方法

### resolve

```dart
InputBorder resolve(Set<MaterialState> states)
```

override
返回一个 [InputBorder]，用于 Material 组件处于指定状态时使用。
