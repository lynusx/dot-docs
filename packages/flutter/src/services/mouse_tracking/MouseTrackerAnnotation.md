---
title: MouseTrackerAnnotation
slug: MouseTrackerAnnotation-class
---

用于标注对鼠标移动感兴趣的区域的注解对象。

要使用注解，需在命中测试中将此对象作为一个 [HitTestEntry] 返回。通常的实现方式是让一个 [RenderBox] 实现此类（参见 [RenderMouseRegion]）。

[MouseTracker] 将此类作为标签来过滤命中测试结果。同时也是 [MouseTrackerAnnotation] 的命中测试条目，在计算与鼠标相关的效果（如进入事件、退出事件和鼠标光标事件）时，会被视为有效目标。

另请参阅：

- [MouseTracker]，它使用 [MouseTrackerAnnotation]。

## 构造函数

### new

```dart
const MouseTrackerAnnotation({
  PointerEnterEventListener? onEnter,
  PointerExitEventListener? onExit,
  MouseCursor cursor = MouseCursor.defer,
  bool validForMouseTracker = true,
})
```

创建一个不可变的 [MouseTrackerAnnotation]。

## 实例属性

### cursor

悬停在该区域上的鼠标指针所使用的鼠标光标。

当鼠标进入该区域时，其光标将被更改为 [cursor]。当鼠标离开该区域时，光标将由新位置所在的区域来设置。

默认值为 [MouseCursor.defer]，即把光标的选择权交给按命中测试顺序排在其后面的下一个区域。

另请参阅：

- [MouseRegion.cursor]，为此字段提供值。

### onEnter

当鼠标指针（无论是否按下按钮）进入该区域且 [validForMouseTracker] 为 true 时触发。

当指针因指针事件，或因该区域的移动或消失而开始被该区域包含时，会触发此回调。此方法总会与之后的 [onExit] 相匹配。

另请参阅：

- [onExit]，在鼠标指针退出该区域时触发。
- [MouseRegion.onEnter]，使用此回调。

### onExit

当鼠标指针（无论是否按下按钮）退出该区域且 [validForMouseTracker] 为 true 时触发。

当指针因指针事件，或因该区域的移动或消失而不再被该区域包含时，会触发此回调。此方法总会与之前的 [onEnter] 相匹配。

另请参阅：

- [onEnter]，在鼠标指针进入该区域时触发。
- [MouseRegion.onExit]，使用此回调，但在某些情况下不会触发，也不总是与之前的 [MouseRegion.onEnter] 相匹配。

### validForMouseTracker

在 [MouseTracker] 收集注解列表时，是否包含此对象。

如果 [validForMouseTracker] 为 false，即使此对象包含在命中测试中，也会将其从当前注解列表中排除，从而影响进入事件、退出事件和鼠标光标等与鼠标相关的行为。[validForMouseTracker] 不影响命中测试本身。

通过构造函数构建的 [MouseTrackerAnnotation]，其 [validForMouseTracker] 均为 true。
