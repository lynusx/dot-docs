---
title: RenderProxyBox
slug: RenderProxyBox-class
---

与其子组件表现相似的渲染盒基类。

代理盒只有一个子组件，通过在渲染盒协议的每个函数中调用子组件来模拟该子组件的所有属性。例如，代理盒通过让子组件使用相同的约束进行布局、然后匹配其尺寸来确定自身的大小。

代理盒本身没有太大用处，因为完全可以直接用其子组件替代该代理盒。然而，RenderProxyBox 是一个有用的基类，适用于希望模拟其子组件大部分（但非全部）属性的渲染对象。

另请参阅：

- [RenderProxySliver]，与其子组件表现相似的渲染 sliver 基类。

## 构造函数

### new

```dart
RenderProxyBox([RenderBox? child])
```

创建一个代理渲染盒。

代理渲染盒很少直接被创建，因为它们会将渲染盒协议代理给 [child]。请考虑改用其某个子类。
