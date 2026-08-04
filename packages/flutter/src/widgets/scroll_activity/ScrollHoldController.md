---
title: ScrollHoldController
slug: ScrollHoldController-class
---

Interface for holding a [Scrollable] stationary.

An object that implements this interface is returned by [ScrollPosition.hold]. It holds the scrollable stationary until an activity is started or the [cancel] method is called.

## 实例方法

### cancel

```dart
void cancel()
```

Release the [Scrollable], potentially letting it go ballistic if necessary.

