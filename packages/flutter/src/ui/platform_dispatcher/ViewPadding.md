---
title: ViewPadding
slug: ViewPadding-class
---

对矩形四条边各自距离的一种表示，用于编码应用应在其用户界面周围留出的 view 内边距（insets）和内边距（padding），由 [FlutterView.viewInsets] 和 [FlutterView.padding] 暴露。建议通过 [MediaQuery.of] 读取 view insets 和 padding。

如需一个表示矩形周边距离的通用类，参阅 [EdgeInsets] 类。

另请参阅：

- [WidgetsBindingObserver]，组件层用于在 padding 变化时接收通知的一种机制。
- [MediaQuery.of]，访问这些值的推荐机制。
- [Scaffold]，在 Material Design 应用中自动应用此 padding。

## 静态属性

### zero

四条边均为零的 view padding。

## 实例属性

### bottom

从下边缘到第一个未被 padding 覆盖的像素之间的距离，以物理像素表示。

### left

从左边缘到第一个未被 padding 覆盖的像素之间的距离，以物理像素表示。

### right

从右边缘到第一个未被 padding 覆盖的像素之间的距离，以物理像素表示。

### top

从上边缘到第一个未被 padding 覆盖的像素之间的距离，以物理像素表示。
