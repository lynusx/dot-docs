---
title: ActionIconTheme
slug: ActionIconTheme-class
---

一个继承组件（inherited widget），用于覆盖其组件子树中 [BackButtonIcon]、[CloseButtonIcon]、[DrawerButtonIcon] 和 [EndDrawerButtonIcon] 的默认图标。

<callout-box>

此示例展示了如何为抽屉按钮和返回按钮定义自定义构建器。

{@macro material_ui.dartpad_guide}

{@example /example/lib/action_buttons/action_icon_theme.0.dart#body}

</callout-box>

## 构造函数

### new

```dart
const ActionIconTheme({
  super.key,
  required ActionIconThemeData data,
  required super.child,
})
```

创建一个主题，用于覆盖其组件子树中 [BackButtonIcon]、[CloseButtonIcon]、[DrawerButtonIcon] 和 [EndDrawerButtonIcon] 的默认图标。

## 静态方法

### of

```dart
ActionIconThemeData? of(BuildContext context)
```

从最近的祖先 [ActionIconTheme] 组件中获取 [ActionIconThemeData]。

如果没有外层的 [ActionIconTheme] 组件，则使用 [ThemeData.actionIconTheme]。

典型用法如下：

```dart
ActionIconThemeData? theme = ActionIconTheme.of(context);
```

## 实例属性

### data

指定后代 [BackButtonIcon]、[CloseButtonIcon]、[DrawerButtonIcon] 和 [EndDrawerButtonIcon] 组件的默认图标覆盖项。
</content>
