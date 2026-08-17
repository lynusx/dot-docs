---
title: StrokeCap
slug: StrokeCap-enum
---

用于线条端点的样式。

另请参阅：

- [Paint.strokeCap]，了解此值的使用方式。
- [StrokeJoin]，了解不同种类的线段连接方式。

## 枚举值

### butt

轮廓的起点和终点为平边，没有任何延伸。

![平头端点（butt cap）以一个方形端点结束线段，恰好停在线段末端。](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/butt_cap.png)

与 [square] 端点相比，两者形状相同，但 [square] 会在线条末端之外再延伸半个描边宽度。

### round

轮廓的起点和终点带有半圆形延伸。

![圆头端点（round cap）会在线段末端添加一个圆形端点，突出的长度为线条粗细的一半（即端点的半径）。](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/round_cap.png)

上图中端点着色是为了突出显示；正常使用时端点颜色与线条相同。

### square

轮廓的起点和终点带有半个方形的延伸，相当于每条轮廓各延伸半个描边宽度（由 [Paint.strokeWidth] 给出）。

![方头端点（square cap）具有一个方形端点，实际上把线条长度延伸了半个描边宽度。](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/square_cap.png)

上图中端点着色是为了突出显示；正常使用时端点颜色与线条相同。

与 [butt] 端点相比，两者形状相同，但 [butt] 不会在线条末端之外延伸。
