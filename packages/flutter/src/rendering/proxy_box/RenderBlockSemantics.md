---
title: RenderBlockSemantics
slug: RenderBlockSemantics-class
---

使位于同一语义边界下、绘制顺序更靠前的所有渲染对象的语义信息被丢弃。

这在层叠布局中很有用：当一个不透明遮罩应阻止用户与遮罩下方绘制的渲染对象进行交互时。

## 构造函数

### new

```dart
RenderBlockSemantics({RenderBox? child, bool blocking = true})
```

创建一个渲染对象，阻止绘制顺序位于其下方的节点的语义信息。

## 实例属性

### blocking

无设置器
此渲染对象是否阻止了同一语义边界下、先前绘制的 [RenderObject] 的语义信息进入语义树。
