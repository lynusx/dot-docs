---
title: TooltipTheme
slug: TooltipTheme-class
---

为后代 [Tooltip] 组件应用工具提示（tooltip）主题。

工具提示主题描述了 [Tooltip] 属性在未被显式赋予非空取值时应使用的取值。

后代组件使用 [TooltipTheme.of] 获取环境工具提示主题，即一个 [TooltipThemeData]。

<callout-box>

以下是一个工具提示主题的示例，它应用了蓝色前景且不带圆角。

```dart
TooltipTheme(
  data: TooltipThemeData(
    decoration: BoxDecoration(
      color: Colors.blue.withValues(alpha: 0.9),
      borderRadius: BorderRadius.zero,
    ),
  ),
  child: Tooltip(
    message: 'Example tooltip',
    child: IconButton(
      iconSize: 36.0,
      icon: const Icon(Icons.touch_app),
      onPressed: () {},
    ),
  ),
)
```

</callout-box>

另请参阅：

- [TooltipThemeData]，描述了工具提示主题的实际配置。
- [TooltipVisibility]，可用于在视觉上禁用后代 [Tooltip]。

## 构造函数

### new

```dart
const TooltipTheme({
  super.key,
  required TooltipThemeData data,
  required super.child,
})
```

创建一个用于控制 [Tooltip] 配置的工具提示主题。

## 静态方法

### of

```dart
TooltipThemeData of(BuildContext context)
```

从最近的 [TooltipTheme] 祖先获取 [TooltipThemeData]。

如果存在最近的 [TooltipTheme] 祖先，结果来自它；否则来自 [Theme.of] 和 [ThemeData.tooltipTheme]。

当组件使用此方法时，如果之后工具提示主题发生变化，该组件会自动重建，以应用这些变化。

典型用法如下：

```dart
TooltipThemeData theme = TooltipTheme.of(context);
```

## 实例属性

### data

后代 [Tooltip] 组件的属性。
