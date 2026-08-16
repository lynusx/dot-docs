---
title: OvalBorder
slug: OvalBorder-class
---

一个适配椭圆形状的边框。

通常与 [ShapeDecoration] 搭配使用来绘制椭圆。与 [CircleBorder] 会把 [Border] 居中于正方形不同，它会填满可用空间，使其触及盒子的边缘。`CircleBorder(eccentricity = 1.0)` 和 `OvalBorder()` 之间没有区别。[OvalBorder] 作为别名，帮助用户发现这一特性。

另请参阅：

- [CircleBorder]，绘制圆形，在盒子为矩形时会居中。
- [Border]，与 [BoxDecoration] 搭配使用时也可以描述椭圆。

## 构造函数

### new

```dart
const OvalBorder({BorderSide side, double eccentricity = 1.0})
```

创建一个椭圆边框。
