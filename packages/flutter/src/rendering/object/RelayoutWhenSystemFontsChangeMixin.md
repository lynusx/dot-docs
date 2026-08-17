---
title: RelayoutWhenSystemFontsChangeMixin
slug: RelayoutWhenSystemFontsChangeMixin-mixin
---

供 [RenderObject] 使用的 mixin，在系统字体发生变化时调用 [systemFontsDidChange]。

系统字体可能会在操作系统安装或移除字体时发生变化。如果 [RenderObject] 使用了 [TextPainter] 或 [Paragraph]，应使用此 mixin，以便在这种情况发生时正确更新文本。

## 实例方法

### systemFontsDidChange

```dart
void systemFontsDidChange()
```

系统字体发生变化时调用的回调。

框架会将该回调的调用推迟到 [SchedulerPhase.transientCallbacks] 阶段，以确保在用户交互进行期间（通常发生在 [SchedulerPhase.idle] 阶段），[RenderObject] 的文本布局仍然有效。

默认情况下，会在实现此 mixin 的 [RenderObject] 上调用 [markNeedsLayout]。

子类应重写此方法，以清除任何依赖于字体相关度量的额外缓存。
