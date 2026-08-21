---
title: ProgressIndicatorTheme
slug: ProgressIndicatorTheme-class
---

一个继承组件，用于定义此组件子树中 [ProgressIndicator] 的配置。

此处指定的值适用于未显式赋予非空值的 [ProgressIndicator] 属性。

<callout-box>

以下是一个应用了红色指示器颜色的进度指示器主题示例。

```dart
const ProgressIndicatorTheme(
  data: ProgressIndicatorThemeData(
    color: Colors.red,
  ),
  child: LinearProgressIndicator()
)
```

</callout-box>

## 构造函数

### new

```dart
const ProgressIndicatorTheme({
  super.key,
  required ProgressIndicatorThemeData data,
  required super.child,
})
```

创建一个用于控制 [ProgressIndicator] 组件配置的主题。

## 静态方法

### of

```dart
ProgressIndicatorThemeData of(BuildContext context)
```

返回距离最近的 [ProgressIndicatorTheme] 祖先的 [data]。如果没有此类祖先，则返回 [ThemeData.progressIndicatorTheme]。

典型用法如下：

```dart
ProgressIndicatorThemeData theme = ProgressIndicatorTheme.of(context);
```

## 实例属性

### data

后代 [ProgressIndicator] 组件所使用的属性。
