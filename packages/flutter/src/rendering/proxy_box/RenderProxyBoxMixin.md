---
title: RenderProxyBoxMixin
slug: RenderProxyBoxMixin-mixin
---

Implementation of [RenderProxyBox].

Use this mixin in situations where the proxying behavior of [RenderProxyBox] is desired but inheriting from [RenderProxyBox] is impractical (e.g. because you want to inherit from a different class).

If a class already inherits from [RenderProxyBox] and also uses this mixin, you can safely delete the use of the mixin.

## 实例方法

### computeSizeForNoChild

```dart
Size computeSizeForNoChild(BoxConstraints constraints)
```

Calculate the size the [RenderProxyBox] would have under the given [BoxConstraints] for the case where it does not have a child.

