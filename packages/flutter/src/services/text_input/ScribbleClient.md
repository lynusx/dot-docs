---
title: ScribbleClient
slug: ScribbleClient-class
---

iOS 手写笔（stylus）手写文本输入的接口。

另请参阅：

- [Scribe]，为 Android 提供类似的功能。
- [UIIndirectScribbleInteraction](https://developer.apple.com/documentation/uikit/uiindirectscribbleinteraction)，iOS 用于 Scribble 的 API。

## 实例属性

### bounds

无设置器（setter）
[ScribbleClient] 的当前边界。

### elementIdentifier

无设置器（setter）
此元素的唯一标识符。

## 实例方法

### isInScribbleRect

```dart
bool isInScribbleRect(Rect rect)
```

测试 [ScribbleClient] 是否与给定的矩形边界重叠。

### onScribbleFocus

```dart
void onScribbleFocus(Offset offset)
```

当 [ScribbleClient] 应获得焦点时，由引擎调用。

例如，此方法会在 UIIndirectScribbleInteraction 期间被调用。
