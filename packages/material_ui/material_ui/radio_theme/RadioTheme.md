---
title: RadioTheme
slug: RadioTheme-class
---

将一个单选按钮主题应用于后代 [Radio] 组件。

后代组件通过 [RadioTheme.of] 获取当前主题的 [RadioTheme] 对象。当某个组件使用 [RadioTheme.of] 时，若主题后续发生变化，该组件会自动重建。

可以通过 [ThemeData.radioTheme] 将单选按钮主题指定为整体 Material 主题的一部分。

另请参阅：

- [RadioThemeData]，描述单选按钮主题的实际配置。

## 构造函数

### new

```dart
const RadioTheme({
  super.key,
  required RadioThemeData data,
  required super.child,
})
```

构造一个单选按钮主题，用于配置所有后代 [Radio] 组件。

## 静态方法

### of

```dart
RadioThemeData of(BuildContext context)
```

返回最近的 [RadioTheme] 祖先节点的配置 [data]。如果没有祖先节点，则返回 [ThemeData.radioTheme]。

典型用法如下：

```dart
RadioThemeData theme = RadioTheme.of(context);
```

## 实例属性

### data

所有后代 [Radio] 组件所使用的属性。
