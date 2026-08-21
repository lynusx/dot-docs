---
title: ExpansionPanelRadio
slug: ExpansionPanelRadio-class
---

一个支持单选式功能的可展开面板。这意味着在任意时刻，最多只能有一个 [ExpansionPanelRadio] 保持展开状态。

必须为每个面板分配一个唯一标识符 [value]。此标识符使 [ExpansionPanelList] 能够判断应展开哪一个 [ExpansionPanelRadio] 实例。

有关示例实现，参见 [ExpansionPanelList.radio]。

## 构造函数

### new

```dart
ExpansionPanelRadio({
  required Object value,
  required ExpansionPanelHeaderBuilder headerBuilder,
  required Widget body,
  bool canTapOnHeader,
  Color? backgroundColor,
  Color? splashColor,
  Color? highlightColor,
})
```

一个支持单选功能的可展开面板。

必须向构造函数传入一个唯一的 [value]。

## 实例属性

### value

唯一标识某个单选面板的值，以便识别当前选中的单选面板。
