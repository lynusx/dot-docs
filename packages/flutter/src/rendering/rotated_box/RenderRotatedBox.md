---
title: RenderRotatedBox
slug: RenderRotatedBox-class
---

将其子级旋转整数个四分之一圈。

与 [RenderTransform] 不同——后者是在绘制前才应用变换——此对象是在布局之前就应用旋转，这意味着整个旋转后的盒子只占用旋转后子级所需的空间。

## 构造函数

### new

```dart
RenderRotatedBox({required int quarterTurns, RenderBox? child})
```

创建一个旋转渲染盒。

## 实例属性

### quarterTurns

no setter
子级应顺时针旋转的四分之一圈数。
