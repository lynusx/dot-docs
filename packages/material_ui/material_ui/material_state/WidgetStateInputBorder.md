---
title: WidgetStateInputBorder
slug: WidgetStateInputBorder-class
---

定义一个同时也是 [WidgetStateProperty] 的 [InputBorder]。

此类的存在是为了让具有 [InputBorder] 类型属性的组件也能接受 [WidgetStateProperty] 对象。

[WidgetStateInputBorder] 只应用于文档中明确支持它的组件，例如 [InputDecoration.border]。

创建 [WidgetStateInputBorder] 有以下几种方式：1. 创建一个继承自 [OutlineInputBorder] 或 [UnderlineInputBorder] 并实现 [WidgetStateInputBorder] 的类，该类还需要重写 [resolve] 方法。2. 使用 [WidgetStateInputBorder.resolveWith]，并传入一个用于在给定状态下解析输入边框的回调函数。3. 使用 [WidgetStateInputBorder.fromMap]，通过 [WidgetStateMap] 指定边框。

<callout-box>

此示例展示了如何使用 [WidgetStateInputBorder] 创建一个外观会随用户交互而变化的 [TextField]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/widget_state_input_border/widget_state_input_border.0.dart#body}

</callout-box>

## 构造函数

### fromMap

```dart
const WidgetStateInputBorder.fromMap(WidgetStateMap<InputBorder> map)
```

根据 [WidgetStateMap] 创建一个 [WidgetStateOutlinedBorder]。

{@macro flutter.widgets.WidgetStateProperty.fromMap}
此方法只应用于支持 [WidgetStateOutlinedBorder] 对象的字段，例如 [InputDecoration.border]（如果作为普通 [OutlinedBorder] 使用，则会抛出错误）。

{@macro flutter.widgets.WidgetState.any}

### resolveWith

```dart
const WidgetStateInputBorder.resolveWith(
  WidgetPropertyResolver<InputBorder> callback,
)
```

使用 [WidgetPropertyResolver] 回调创建一个 [WidgetStateInputBorder]。

此构造函数只应用于支持 [WidgetStateInputBorder] 的字段，例如 [InputDecoration.border]（如果作为普通 [InputBorder] 使用，其行为与空的 `OutlineInputBorder()` 构造函数相同）。
