---
title: RelayoutWhenSystemFontsChangeMixin
slug: RelayoutWhenSystemFontsChangeMixin-mixin
---

Mixin for [RenderObject] that will call [systemFontsDidChange] whenever the system fonts change.

System fonts can change when the OS installs or removes a font. Use this mixin if the [RenderObject] uses [TextPainter] or [Paragraph] to correctly update the text when it happens.

## 实例方法

### systemFontsDidChange

```dart
void systemFontsDidChange()
```

A callback that is called when system fonts have changed.

The framework defers the invocation of the callback to the [SchedulerPhase.transientCallbacks] phase to ensure that the [RenderObject]'s text layout is still valid when user interactions are in progress (which usually take place during the [SchedulerPhase.idle] phase).

By default, [markNeedsLayout] is called on the [RenderObject] implementing this mixin.

Subclass should override this method to clear any extra cache that depend on font-related metrics.

