---
title: Tab
slug: Tab-class
---

Material Design 风格的 [TabBar] 选项卡。

如果同时提供了 [icon] 和 [text]，文本会显示在图标下方。

另请参阅：

- [TabBar]，用于显示一行选项卡。
- [TabBarView]，用于显示当前选中选项卡对应的组件。
- [TabController]，用于协调 [TabBar] 与 [TabBarView] 之间的选项卡选择状态。
- <https://material.io/design/components/tabs.html>

## 构造函数

### new

```dart
const Tab({
  super.key,
  String? text,
  Widget? icon,
  EdgeInsetsGeometry? iconMargin,
  double? height,
  Widget? child,
})
```

创建一个 Material Design 风格的 [TabBar] 选项卡。

[text]、[icon] 和 [child] 中必须至少有一个非空。[text] 和 [child] 参数不能同时使用。[iconMargin] 仅在 [icon] 以及 [text] 或 [child] 二者之一非空时才有意义。

## 实例属性

### child

用作选项卡标签的组件。

通常是一个 [Text] 组件，也可能包裹在 [Semantics] 组件中。

不能与 [text] 同时使用。

### height

[Tab] 的高度。

如果为空，高度会根据 [Tab] 的内容计算得出。当 `icon` 非空且同时存在 `child` 或 `text` 时，默认高度为 72.0 像素；没有 `icon` 时，高度为 46.0 像素。

<callout-box>

提供的选项卡高度不能低于默认高度。可使用 [PreferredSize] 组件来调整整体 [TabBar] 的高度，使其与提供的选项卡 [height] 匹配：

```dart
bottom: const PreferredSize(
  preferredSize: Size.fromHeight(20.0),
  child: TabBar(
    tabs: <Widget>[
      Tab(
        text: 'Tab 1',
        height: 20.0,
      ),
      Tab(
        text: 'Tab 2',
        height: 20.0,
      ),
    ],
  ),
),
```

</callout-box>

### icon

用作选项卡标签的图标。

### iconMargin

添加在选项卡图标周围的外边距。

仅当与 [icon] 结合使用，且 [text] 或 [child] 二者之一非空时才有意义。

默认底部外边距为 2 像素；如果 [ThemeData.useMaterial3] 为 false，则默认底部外边距为 10 像素。

### text

用作选项卡标签的文本。

不能与 [child] 同时使用。
