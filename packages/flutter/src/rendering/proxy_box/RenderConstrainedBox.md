---
title: RenderConstrainedBox
slug: RenderConstrainedBox-class
---

对其子组件施加额外的约束。

约束渲染盒会将渲染盒协议中的大多数函数代理给其子组件，但在对子组件进行布局时，会额外施加 [additionalConstraints]，从而收紧父组件提供的约束。

例如，如果希望 [child] 至少有 50.0 逻辑像素的高度，可以将 `const BoxConstraints(minHeight: 50.0)` 用作 [additionalConstraints]。

## 构造函数

### new

```dart
RenderConstrainedBox({
  RenderBox? child,
  required BoxConstraints additionalConstraints,
})
```

创建一个约束其子组件的渲染盒。

[additionalConstraints] 参数必须是有效的。

## 实例属性

### additionalConstraints

无设置器
布局期间应用于 [child] 的额外约束。
