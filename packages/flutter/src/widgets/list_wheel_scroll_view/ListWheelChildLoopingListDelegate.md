---
title: ListWheelChildLoopingListDelegate
slug: ListWheelChildLoopingListDelegate-class
---

一个通过循环显式列表为 [ListWheelScrollView] 提供无限子项的委托。

[ListWheelScrollView] 会惰性构造其子项，以避免创建超出 [Viewport] 可见范围的子项。该委托通过显式列表提供子项，虽然方便，但会削弱惰性构建子项带来的好处。

一般来说，提前构建所有组件并不高效。更好的做法是使用 [ListWheelChildBuilderDelegate]，或直接子类化 [ListWheelChildDelegate]，创建一个按需构建子项的委托。

该类适用于以下场景：子项列表在事先就已明确知道（理想情况下子项本身是编译期常量），因此不会在每次创建该委托时都重新构建；或者该列表较小，以至于几乎总是可见的（因此按需构建也没有额外收益）。例如，对话框的主体内容可能同时符合这两个条件。

## 构造函数

### new

```dart
ListWheelChildLoopingListDelegate({required List<Widget> children})
```

通过一个具体的子项列表构造该委托。

## 实例属性

### children

包含所有可供提供的子项的列表。
