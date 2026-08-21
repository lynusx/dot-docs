---
title: MaterialStateUnderlineInputBorder
slug: MaterialStateUnderlineInputBorder-class
---

定义一个同时也是 [MaterialStateProperty] 的 [UnderlineInputBorder]。

此类的存在是为了让具有 [UnderlineInputBorder] 类型属性的组件也能接受 [MaterialStateProperty<UnderlineInputBorder>] 类型的值。Material 状态输入边框属性表示一种取决于组件"交互状态"的输入边框。该状态用一组 [MaterialState]（[Set]）表示，例如 [MaterialState.pressed]、[MaterialState.focused] 和 [MaterialState.hovered]。

[MaterialStateUnderlineInputBorder] 只应用于文档中明确支持它的组件，例如 [InputDecoration.border]。

要使用 [MaterialStateUnderlineInputBorder]，可以选择：1. 创建 [MaterialStateUnderlineInputBorder] 的子类并实现抽象方法 `resolve`。2. 使用 [MaterialStateUnderlineInputBorder.resolveWith]，并传入一个用于在给定状态下解析颜色的回调函数。

如果将 [MaterialStateUnderlineInputBorder] 用于不支持解析 [MaterialStateProperty<UnderlineInputBorder>] 的属性或参数，那么在所有状态下都会使用其默认颜色值。

要定义一个 `const` 的 [MaterialStateUnderlineInputBorder]，需要继承 [MaterialStateUnderlineInputBorder] 并重写其 [resolve] 方法，同时还需要向父类构造函数提供一个 `defaultValue`，以便在编译期就能确定其默认颜色。

## 构造函数

### new

```dart
const MaterialStateUnderlineInputBorder()
```

抽象 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

### resolveWith

```dart
const MaterialStateUnderlineInputBorder.resolveWith(
  MaterialPropertyResolver<InputBorder> callback,
)
```

根据 [MaterialPropertyResolver<InputBorder>] 回调函数创建一个 [MaterialStateUnderlineInputBorder]。

如果作为普通输入边框使用，则会使用在默认状态（空状态集合）下解析出的边框。

给定的回调参数必须在默认状态下返回一个非空的文本样式。

## 实例方法

### resolve

```dart
InputBorder resolve(Set<MaterialState> states)
```

override
返回一个 [InputBorder]，供 Material 组件处于指定状态时使用。
