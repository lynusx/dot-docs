---
title: NavigationToolbar
slug: NavigationToolbar-class
---

[NavigationToolbar] 是一个布局辅助组件，用于沿水平轴放置 3 个组件或组件组，其排布方式适用于 Material Design 和 iOS 等应用中的导航栏。

[leading] 和 [trailing] 组件在合理的尺寸约束下占据组件两端，而 [middle] 组件则以居中对齐或起始对齐的方式占据剩余空间。

你可以直接使用带主题的应用栏，例如 Material 的 [AppBar] 或 iOS 的 [CupertinoNavigationBar]，也可以为自己的自定义应用栏用更多主题设定包装此组件。

## 构造函数

### new

```dart
const NavigationToolbar({
  Key? key,
  Widget? leading,
  Widget? middle,
  Widget? trailing,
  bool centerMiddle = true,
  double middleSpacing = kMiddleSpacing,
})
```

创建一个以适合工具栏的方式布局其子组件的组件。

## 静态属性

### kMiddleSpacing

[middle] 组件周围的默认间距，单位为 dp。

## 实例属性

### centerMiddle

是否将 [middle] 组件对齐到该组件的中心；为 false 时则将其对齐到 [leading] 组件旁边。

### leading

放置在水平工具栏起始位置的组件。

### middle

放置在水平工具栏中间位置的组件，尽可能多地占据剩余空间。

### middleSpacing

[middle] 组件在水平轴上的周围间距。

默认为 [kMiddleSpacing]。

### trailing

放置在水平工具栏末尾位置的组件。
