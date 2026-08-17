---
title: ParentData
slug: ParentData-class
---

由父组件关联到 [RenderObject] 的数据的基类。

有些渲染对象希望在其子组件上存储数据，例如子组件在父组件布局算法中的输入参数，或子组件相对于其他子组件的位置。

另请参阅：

- [RenderObject.setupParentData]，[RenderObject] 子类可以重写此方法，为子组件附加特定类型的父数据。

## 实例方法

### detach

```dart
void detach()
```

当 RenderObject 从树中移除时调用。
