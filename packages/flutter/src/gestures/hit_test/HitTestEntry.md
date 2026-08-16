---
title: HitTestEntry
slug: HitTestEntry-class
---

在命中测试过程中，收集到的关于特定 [HitTestTarget] 的数据。

对此对象进行子类化，以便将命中测试阶段的额外信息传递给事件传播阶段。

## 构造函数

### new

```dart
HitTestEntry(T target)
```

创建一个命中测试条目。

## 实例属性

### target

命中测试过程中遇到的 [HitTestTarget]。

### transform

无 setter
返回一个矩阵，描述传递给此 [HitTestEntry] 的 [PointerEvent] 应如何从屏幕的全局坐标空间变换到 [target] 的本地坐标空间。

另请参阅：

- [BoxHitTestResult.addWithPaintTransform]，在命中测试期间用于构建此变换。
