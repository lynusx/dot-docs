---
title: KeyHelper
slug: KeyHelper-class
---

用于处理特定窗口系统按键映射的抽象类。

考虑到可能存在多种窗口工具包实现（GLFW、GTK、QT 等），此类为各种不同的工具包创建了一个通用接口。

此类已废弃，即将被移除。特定于平台的按键事件数据将不再可用。可用内容参见 [KeyEvent]。

## 构造函数

### new

```dart
KeyHelper(String toolkit)
```

根据给定的工具包创建一个 KeyHelper 实现。

## 实例属性

### debugToolkit

无设置器
返回该工具包的名称。

用于在调试模式下生成可读字符串。

### platformPlane

无设置器
此平台的平台位平面掩码值。

## 实例方法

### getModifierSide

```dart
KeyboardSide getModifierSide(ModifierKey key)
```

返回一个 [KeyboardSide] 枚举值，描述在此事件发生时按下的是给定键盘修饰键的哪一侧或哪几侧。

### isModifierPressed

```dart
bool isModifierPressed(
  ModifierKey key,
  int modifiers, {
  KeyboardSide side = KeyboardSide.any,
  required int keyCode,
  required bool isDown,
})
```

如果给定的 [ModifierKey] 在此事件发生时被按下，则返回 true。

### logicalKey

```dart
LogicalKeyboardKey? logicalKey(int keyCode)
```

根据特定的按键代码映射得到的逻辑按键。

### numpadKey

```dart
LogicalKeyboardKey? numpadKey(int keyCode)
```

根据特定的按键代码映射得到的数字键盘按键。
