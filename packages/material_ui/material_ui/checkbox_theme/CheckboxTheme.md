---
title: CheckboxTheme
slug: CheckboxTheme-class
---

将复选框主题应用于后代 [Checkbox] 组件。

后代组件通过 [CheckboxTheme.of] 获取当前主题的 [CheckboxTheme] 对象。当组件使用 [CheckboxTheme.of] 时，如果之后主题发生变化，该组件会自动重建。

可以使用 [ThemeData.checkboxTheme] 将复选框主题指定为整体 Material 主题的一部分。

另请参阅：

- [CheckboxThemeData]：描述复选框主题的具体配置。

## 构造函数

### new

```dart
const CheckboxTheme({
  super.key,
  required CheckboxThemeData data,
  required super.child,
})
```

构造一个复选框主题，用于配置所有后代 [Checkbox] 组件。

## 静态方法

### of

```dart
CheckboxThemeData of(BuildContext context)
```

从最近的 [CheckboxTheme] 祖先返回配置 [data]。如果没有祖先，则返回 [ThemeData.checkboxTheme]。

典型用法如下：

```dart
CheckboxThemeData theme = CheckboxTheme.of(context);
```

## 实例属性

### data

用于所有后代 [Checkbox] 组件的属性集合。
</content>
