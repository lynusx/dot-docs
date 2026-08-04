---
title: RootElementMixin
slug: RootElementMixin-mixin
---

Mixin for the element at the root of the tree.

Only root elements may have their owner set explicitly. All other elements inherit their owner from their parent.

## 实例方法

### assignOwner

```dart
void assignOwner(BuildOwner owner)
```

Set the owner of the element. The owner will be propagated to all the descendants of this element.

The owner manages the dirty elements list.

The [WidgetsBinding] introduces the primary owner, [WidgetsBinding.buildOwner], and assigns it to the widget tree in the call to [runApp]. The binding is responsible for driving the build pipeline by calling the build owner's [BuildOwner.buildScope] method. See [WidgetsBinding.drawFrame].

