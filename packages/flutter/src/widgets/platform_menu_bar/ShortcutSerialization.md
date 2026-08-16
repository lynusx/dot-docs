---
title: ShortcutSerialization
slug: ShortcutSerialization-class
---

这个类由 [MenuSerializableShortcut] 使用，用于描述快捷键，以便序列化后发送给平台，渲染出 [PlatformMenuBar]。

另请参阅：

- [PlatformMenuBar]：为平台定义原生渲染菜单栏的组件。
- [MenuSerializableShortcut]：一个 mixin，允许 [ShortcutActivator] 提供数据，用于将快捷键序列化后发送给平台。

## 构造函数

### character

```dart
ShortcutSerialization.character(
  String character, {
  bool alt = false,
  bool control = false,
  bool meta = false,
})
```

创建一个表示单个字符的 [ShortcutSerialization]。

[CharacterActivator] 使用它来序列化自身。

### modifier

```dart
ShortcutSerialization.modifier(
  LogicalKeyboardKey trigger, {
  bool alt = false,
  bool control = false,
  bool meta = false,
  bool shift = false,
})
```

创建一个表示特定 [LogicalKeyboardKey] 及修饰键的 [ShortcutSerialization]。

[SingleActivator] 使用它来序列化自身。

## 实例属性

### alt

无 setter
如果该快捷键有 [trigger]，此属性表示是否需要按住 alt 修饰键。

### character

无 setter
触发该快捷键的字符（如果有的话）。

### control

无 setter
如果该快捷键有 [trigger]，此属性表示是否需要按住 control 修饰键。

### meta

无 setter
如果该快捷键有 [trigger]，此属性表示是否需要按住 meta（也就是 Windows 键或 Command 键）修饰键。

### shift

无 setter
如果该快捷键有 [trigger]，此属性表示是否需要按住 shift 修饰键。

### trigger

无 setter
触发该快捷键的键盘按键（如果有的话）。

## 实例方法

### toChannelRepresentation

```dart
Map<String, Object?> toChannelRepresentation()
```

将内部表示转换为 [PlatformMenuItem] 所需的格式，以便将其纳入序列化形式发送给平台。
