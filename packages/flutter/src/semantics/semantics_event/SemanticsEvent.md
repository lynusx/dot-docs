---
title: SemanticsEvent
slug: SemanticsEvent-class
---

应用发送的事件，用于通知感兴趣的监听器用户界面发生了某些变化（例如视图发生了滚动）。

这些事件通常由辅助技术解读，从而为用户提供有关 UI 当前状态的额外线索。

## 构造函数

### new

```dart
const SemanticsEvent(String type)
```

初始化内部字段。

[type] 是一个字符串，用于标识这一类 [SemanticsEvent]。

## 实例属性

### type
此事件的类型。

引擎使用该类型将此事件转换为相应的原生事件（在 iOS 上为 `UIAccessibility*Notification`，在 Android 上为 `AccessibilityEvent`）。

## 实例方法

### getDataMap

```dart
Map<String, dynamic> getDataMap()
```

返回此事件的数据对象。

### toMap

```dart
Map<String, dynamic> toMap({int? nodeId})
```

将此事件转换为可用 [StandardMessageCodec] 编码的 Map。

[nodeId] 是与该事件关联的语义节点的唯一标识符；如果该事件未关联任何语义节点，则为 null。

