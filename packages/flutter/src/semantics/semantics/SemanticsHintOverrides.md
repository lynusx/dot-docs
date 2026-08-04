---
title: SemanticsHintOverrides
slug: SemanticsHintOverrides-class
---

Provides hint values which override the default hints on supported platforms.

On iOS, these values are always ignored.

## 构造函数

### new

```dart
const SemanticsHintOverrides({String? onTapHint, String? onLongPressHint})
```

Creates a semantics hint overrides.

## 实例属性

### isNotEmpty
no setter
Whether there are any non-null hint values.

### onLongPressHint
The hint text for a long press action.

If null, the standard hint is used instead.

The hint should describe what happens when a long press occurs, not the manner in which the long press is accomplished.

Bad: 'Double tap and hold to show tooltip'. Good: 'show tooltip'.

### onTapHint
The hint text for a tap action.

If null, the standard hint is used instead.

The hint should describe what happens when a tap occurs, not the manner in which a tap is accomplished.

Bad: 'Double tap to show movies'. Good: 'show movies'.

