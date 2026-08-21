---
title: BottomNavigationBarTheme
slug: BottomNavigationBarTheme-class
---

将底部导航栏主题应用于后代 [BottomNavigationBar] 组件。

后代组件使用 [BottomNavigationBarTheme.of] 获取当前主题的 [BottomNavigationBarTheme] 对象。当组件使用 [BottomNavigationBarTheme.of] 时，如果之后主题发生变化，它会自动重建。

底部导航主题可以通过 [ThemeData.bottomNavigationBarTheme] 作为整体 Material 主题的一部分来指定。

另请参阅：

- [BottomNavigationBarThemeData]，描述底部导航栏主题的实际配置。

## 构造函数

### new

```dart
const BottomNavigationBarTheme({
  super.key,
  required BottomNavigationBarThemeData data,
  required super.child,
})
```

构造一个底部导航栏主题，用于配置所有后代 [BottomNavigationBar] 组件。

## 静态方法

### of

```dart
BottomNavigationBarThemeData of(BuildContext context)
```

返回最近的 [BottomNavigationBarTheme] 祖先的配置数据 [data]。如果没有祖先，则返回 [ThemeData.bottomNavigationBarTheme]。应用可以认为返回值不会为空。

典型用法如下：

```dart
BottomNavigationBarThemeData theme = BottomNavigationBarTheme.of(context);
```

## 实例属性

### data

用于所有后代 [BottomNavigationBar] 组件的属性。
