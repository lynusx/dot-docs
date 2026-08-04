---
title: RenderSliverWithKeepAliveMixin
slug: RenderSliverWithKeepAliveMixin-mixin
---

This class exists to dissociate [KeepAlive] from [RenderSliverMultiBoxAdaptor].

[RenderSliverWithKeepAliveMixin.setupParentData] must be implemented to use a parentData class that uses the right mixin or whatever is appropriate.

## 实例方法

### setupParentData

```dart
void setupParentData(RenderObject child)
```

override
Alerts the developer that the child's parentData needs to be of type [KeepAliveParentDataMixin].

