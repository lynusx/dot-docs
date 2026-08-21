---
title: ActionIconThemeData
slug: ActionIconThemeData-class
---

一个 [ActionIconThemeData]，通过 [ActionIconTheme.of] 或整体 [Theme] 的 [ThemeData.actionIconTheme] 覆盖 [BackButton]、[CloseButton]、[DrawerButton] 和 [EndDrawerButton] 的默认图标。

## 构造函数

### new

```dart
const ActionIconThemeData({
  WidgetBuilder? backButtonIconBuilder,
  WidgetBuilder? closeButtonIconBuilder,
  WidgetBuilder? drawerButtonIconBuilder,
  WidgetBuilder? endDrawerButtonIconBuilder,
})
```

创建一个 [ActionIconThemeData]。

构建器 [backButtonIconBuilder]、[closeButtonIconBuilder]、[drawerButtonIconBuilder]、[endDrawerButtonIconBuilder] 均可为 null。

## 静态方法

### lerp

```dart
ActionIconThemeData? lerp(
  ActionIconThemeData? a,
  ActionIconThemeData? b,
  double t,
)
```

在两个操作图标主题之间进行线性插值。

## 实例属性

### backButtonIconBuilder

覆盖 [BackButtonIcon] 的图标。

如果 [backButtonIconBuilder] 为 null，则 [BackButtonIcon] 会回退到平台默认的返回按钮图标。

### closeButtonIconBuilder

覆盖 [CloseButtonIcon] 的图标。

如果 [closeButtonIconBuilder] 为 null，则 [CloseButtonIcon] 会回退到平台默认的关闭按钮图标。

### drawerButtonIconBuilder

覆盖 [DrawerButtonIcon] 的图标。

如果 [drawerButtonIconBuilder] 为 null，则 [DrawerButtonIcon] 会回退到平台默认的抽屉按钮图标。

### endDrawerButtonIconBuilder

覆盖 [EndDrawerButtonIcon] 的图标。

如果 [endDrawerButtonIconBuilder] 为 null，则 [EndDrawerButtonIcon] 会回退到平台默认的尾部抽屉按钮图标。

## 实例方法

### copyWith

```dart
ActionIconThemeData copyWith({
  WidgetBuilder? backButtonIconBuilder,
  WidgetBuilder? closeButtonIconBuilder,
  WidgetBuilder? drawerButtonIconBuilder,
  WidgetBuilder? endDrawerButtonIconBuilder,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
</content>
