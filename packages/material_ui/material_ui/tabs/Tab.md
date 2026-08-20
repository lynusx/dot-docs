---
title: Tab
slug: Tab-class
---

A Material Design [TabBar] tab.

If both [icon] and [text] are provided, the text is displayed below the icon.

See also:

- [TabBar], which displays a row of tabs.
- [TabBarView], which displays a widget for the currently selected tab.
- [TabController], which coordinates tab selection between a [TabBar] and a [TabBarView].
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

Creates a Material Design [TabBar] tab.

At least one of [text], [icon], and [child] must be non-null. The [text] and [child] arguments must not be used at the same time. The [iconMargin] is only useful when [icon] and either one of [text] or [child] is non-null.

## 实例属性

### child

The widget to be used as the tab's label.

Usually a [Text] widget, possibly wrapped in a [Semantics] widget.

Must not be used in combination with [text].

### height

The height of the [Tab].

If null, the height will be calculated based on the content of the [Tab]. When `icon` is not null along with `child` or `text`, the default height is 72.0 pixels. Without an `icon`, the height is 46.0 pixels.

<callout-box>

The provided tab height cannot be lower than the default height. Use [PreferredSize] widget to adjust the overall [TabBar] height and match the provided tab [height]:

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

An icon to display as the tab's label.

### iconMargin

The margin added around the tab's icon.

Only useful when used in combination with [icon], and either one of [text] or [child] is non-null.

Defaults to 2 pixels of bottom margin. If [ThemeData.useMaterial3] is false, then defaults to 10 pixels of bottom margin.

### text

The text to display as the tab's label.

Must not be used in combination with [child].
