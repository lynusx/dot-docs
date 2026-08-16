---
title: AnimatedSwitcherLayoutBuilder
slug: AnimatedSwitcherLayoutBuilder-typedef
---

```dart
typedef AnimatedSwitcherLayoutBuilder =
    Widget Function(Widget? currentChild, List<Widget> previousChildren)
```

用于为 [AnimatedSwitcher] 生成自定义布局的构建器签名。

该构建器应返回一个包含给定子组件、并按需布局的组件。它不能返回 null。该构建器应能处理 `previousChildren` 为空列表、或 `currentChild` 为 null 的情况。

`previousChildren` 列表是一个不可修改的列表，按从最旧到最新排序，不包含 `currentChild`。
