---
title: RenderSliverWithKeepAliveMixin
slug: RenderSliverWithKeepAliveMixin-mixin
---

此类的存在是为了将 [KeepAlive] 与 [RenderSliverMultiBoxAdaptor] 解耦。

必须实现 [RenderSliverWithKeepAliveMixin.setupParentData]，以使用正确混入了相应 mixin（或其他合适方式）的 parentData 类。

## 实例方法

### setupParentData

```dart
void setupParentData(RenderObject child)
```

重写
提醒开发者：该子组件的 parentData 需要是 [KeepAliveParentDataMixin] 类型。
