---
title: BottomNavigationBarItem
slug: BottomNavigationBarItem-class
---

一个带图标和标题的交互式按钮，用于 Material 风格的 [BottomNavigationBar] 或 iOS 主题风格的 [CupertinoTabBar] 中。

这个类很少单独使用，通常会嵌入在上述某个底部导航组件中。

另请参阅：

- [BottomNavigationBar]
- <https://material.io/design/components/bottom-navigation.html>
- [CupertinoTabBar]
- <https://developer.apple.com/design/human-interface-guidelines/tab-bars/>

## 构造函数

### new

```dart
const BottomNavigationBarItem({
  Key? key,
  required Widget icon,
  String? label,
  Widget? activeIcon,
  Color? backgroundColor,
  String? tooltip,
  String? semanticsLabel,
})
```

创建一个与 [BottomNavigationBar.items] 配合使用的条目。

在 Material Design 的 [BottomNavigationBar] 中使用时，[icon] 参数不应为空，[label] 参数也不应为空。

## 实例属性

### activeIcon

当该底部导航条目被选中时显示的替代图标。

如果没有提供该图标，底部导航栏在两种状态下都会显示 [icon]。

另请参阅：

- [BottomNavigationBarItem.icon]，介绍如何配对图标。

### backgroundColor

Material 风格 [BottomNavigationBar] 背景径向动画的颜色。

如果导航栏的类型是 [BottomNavigationBarType.shifting]，那么点击该条目时，整个导航栏会被 [backgroundColor] 填满。这会覆盖 [BottomNavigationBar.backgroundColor]。

不适用于 [CupertinoTabBar]。要直接控制不变的导航栏颜色，请使用 [CupertinoTabBar.backgroundColor]。

另请参阅：

- [Icon.color] 和 [ImageIcon.color]，用于控制图标本身的前景色。

### icon

该条目的图标。

通常该图标是一个 [Icon] 或 [ImageIcon] 组件。如果提供了其他类型的组件，则该组件应自行配置，以匹配当前 [IconTheme] 的尺寸和颜色。

如果提供了 [activeIcon]，则该图标只会在条目未被选中时显示。

为了让底部导航栏更具无障碍性，建议选择同时具有描边版和填充版的图标，例如 [Icons.cloud] 和 [Icons.cloud_queue]。[icon] 应设为描边版，[activeIcon] 应设为填充版。

如果某个图标没有对应的描边版或填充版，就不要强行配对不相关的图标，而应确保使用 [BottomNavigationBarType.shifting]。

### key

传递给最终生成组件的 key。

这样可以通过 key 来区分不同的 [BottomNavigationBarItem]。

在响应某个导航栏条目被点击而改变导航栏条目数量时，为每个条目指定 key 能让水波纹（inkwell / splash）动画正确定位。

### label

该 [BottomNavigationBarItem] 的文本标签。

它会被用于创建一个放置在底部导航栏中的 [Text] 组件。

### semanticsLabel

该 [BottomNavigationBarItem] 的语义标签。

无障碍工具会用它来描述该条目。如果提供了该值，无障碍工具在朗读时会用它覆盖默认的 [label] 字符串。

当视觉标签不能完整描述该操作或目标时，或者当你想为屏幕阅读器用户提供额外上下文时，这个属性会很有用。

如果为 null，则使用默认的语义描述。

### tooltip

该 [BottomNavigationBarItem] 的 [Tooltip] 中要显示的文本。

只有当 [tooltip] 被设为非空字符串时，该条目上才会出现 [Tooltip]。

默认为 null，此时不显示提示。
