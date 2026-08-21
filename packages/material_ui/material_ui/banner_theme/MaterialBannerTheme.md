---
title: MaterialBannerTheme
slug: MaterialBannerTheme-class
---

一个继承组件（inherited widget），用于为其组件子树中的 [MaterialBanner] 定义配置。

此处指定的值会用于那些未显式赋予非空值的 [MaterialBanner] 属性。

## 构造函数

### new

```dart
const MaterialBannerTheme({
  super.key,
  MaterialBannerThemeData? data,
  required super.child,
})
```

创建一个 banner 主题，用于控制其组件子树中 [MaterialBanner] 的配置。

## 静态方法

### of

```dart
MaterialBannerThemeData of(BuildContext context)
```

包含给定上下文（context）的、距离最近的此类实例的 [data] 值。

如果不存在祖先节点，则返回 [ThemeData.bannerTheme]。应用程序可以假定返回值不为空。

典型用法如下：

```dart
MaterialBannerThemeData theme = MaterialBannerTheme.of(context);
```

## 实例属性

### data

后代 [MaterialBanner] 组件的属性。
</content>
