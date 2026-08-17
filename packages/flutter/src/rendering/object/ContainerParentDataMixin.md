---
title: ContainerParentDataMixin
slug: ContainerParentDataMixin-mixin
---

支持子组件双向链表的父数据。

可以通过 [nextSibling] 或 [previousSibling] 遍历子组件，这两者可以在通过 [ContainerRenderObjectMixin.firstChild] 或 [ContainerRenderObjectMixin.lastChild] 获取的渲染对象的父数据上调用。

## 实例属性

### nextSibling

父组件子列表中的下一个兄弟节点。

### previousSibling

父组件子列表中的上一个兄弟节点。

## 实例方法

### detach

```dart
void detach()
```

override
清除兄弟节点指针。
