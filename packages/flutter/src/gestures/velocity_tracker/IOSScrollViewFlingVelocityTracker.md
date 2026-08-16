---
title: IOSScrollViewFlingVelocityTracker
slug: IOSScrollViewFlingVelocityTracker-class
---

[VelocityTracker] 的一个子类，能够较为贴近地近似 iOS 滚动视图的速度估算策略。

此类所报告的估算速度，非常接近 iOS 滚动视图在接收到相同的 [PointerMoveEvent] 序列、且触发快速滑动（fling）的触摸被释放时所报告的速度。

此类与 [VelocityTracker] 类的区别在于：它使用被跟踪指针最近几个速度样本的加权平均值来估算该指针的速度，而不是对相对大量的数据点进行线性回归。添加数据点和估算速度这两个操作的开销都很低。

要获取速度，调用 [getVelocity] 或 [getVelocityEstimate]。估算出的速度通常用作 `Scrollable` 拖动手势结束时快速滑动的初始速度。

另请参阅：

- [scrollViewWillEndDragging(_:withVelocity:targetContentOffset:)](https://developer.apple.com/documentation/uikit/uiscrollviewdelegate/1619385-scrollviewwillenddragging)，iOS 中在触摸被释放时报告快速滑动速度的方法。

## 构造函数

### new

```dart
IOSScrollViewFlingVelocityTracker(PointerDeviceKind kind)
```

创建一个新的 IOSScrollViewFlingVelocityTracker。
