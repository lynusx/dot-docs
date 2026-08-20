---
title: CupertinoTabController
slug: CupertinoTabController-class
---

Coordinates tab selection between a [CupertinoTabBar] and a [CupertinoTabScaffold].

The [index] property is the index of the selected tab. Changing its value updates the actively displayed tab of the [CupertinoTabScaffold] the [CupertinoTabController] controls, as well as the currently selected tab item of its [CupertinoTabBar].

<callout-box>

This samples shows how [CupertinoTabController] can be used to switch tabs in [CupertinoTabScaffold].

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/tab_scaffold/cupertino_tab_controller.0.dart#body}

</callout-box>

See also:

- [CupertinoTabScaffold], a tabbed application root layout that can be controlled by a [CupertinoTabController].
- [RestorableCupertinoTabController], which is a restorable version of this controller.

## 构造函数

### new

```dart
CupertinoTabController({int initialIndex = 0})
```

Creates a [CupertinoTabController] to control the tab index of [CupertinoTabScaffold] and [CupertinoTabBar].

The [initialIndex] defaults to 0. The value must be greater than or equal to 0, and less than the total number of tabs.

## 实例属性

### index

no setter
The index of the currently selected tab.

Changing the value of [index] updates the actively displayed tab of the [CupertinoTabScaffold] controlled by this [CupertinoTabController], as well as the currently selected tab item of its [CupertinoTabScaffold.tabBar].

The value must be greater than or equal to 0, and less than the total number of tabs.
