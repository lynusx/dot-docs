---
title: RenderProxySliver
slug: RenderProxySliver-class
---

Sliver 渲染对象的基类，用于表现与其子组件相似的行为。

代理 Sliver（proxy sliver）只有一个子组件，它通过对渲染 Sliver 协议中的每个函数调用子组件的对应实现，来模拟该子组件的所有属性。例如，代理 Sliver 会让其 Sliver 子组件使用相同的约束进行布局，然后匹配该几何信息，以此确定自身的几何信息。

代理 Sliver 单独使用没有意义，因为完全可以直接用其子组件替换掉代理 Sliver 本身。不过，RenderProxySliver 是一个有用的基类，适用于那些希望模拟其 Sliver 子组件大部分（但非全部）属性的渲染对象。

另请参阅：

- [RenderProxyBox]，渲染盒（render box）的基类，用于表现与其子组件相似的行为。

## 构造函数

### new

```dart
RenderProxySliver([RenderSliver? child])
```

创建一个代理渲染 Sliver。

代理渲染 Sliver 不会被直接创建，因为它们会将渲染 Sliver 协议代理给其 Sliver 子组件（[child]）。请改用其子类之一。
