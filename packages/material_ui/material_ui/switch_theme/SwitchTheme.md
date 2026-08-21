---
title: SwitchTheme
slug: SwitchTheme-class
---

将一个开关主题应用于后代 [Switch] 组件。

后代组件通过 [SwitchTheme.of] 获取当前主题的 [SwitchTheme] 对象。当某个组件使用 [SwitchTheme.of] 时，若主题后续发生变化，该组件会自动重建。

可以通过 [ThemeData.switchTheme] 将开关主题指定为整体 Material 主题的一部分。

另请参阅：

- [SwitchThemeData]，描述开关主题的实际配置。

## 构造函数

### new

```dart
const SwitchTheme({
  super.key,
  required SwitchThemeData data,
  required super.child,
})
```

构造一个开关主题，用于配置所有后代 [Switch] 组件。

## 静态方法

### of

```dart
SwitchThemeData of(BuildContext context)
```

返回最近的 [SwitchTheme] 祖先节点的配置 [data]。如果没有祖先节点，则返回 [ThemeData.switchTheme]。

典型用法如下：

```dart
SwitchThemeData theme = SwitchTheme.of(context);
```

## 实例属性

### data

所有后代 [Switch] 组件所使用的属性。
