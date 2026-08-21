---
title: TextMagnifier
slug: TextMagnifier-class
---

一个 [Magnifier]，按原生 Android 放大镜所规定的规则进行定位。

定位规则基于 [magnifierInfo]，具体如下：

- 放大镜跟踪手势的 _x_ 坐标，并在当前编辑行的起始和结束位置进行钳制。

- 焦点区域内的内容始终不会超出被放大的文本框或其他组件的边界（即 [MagnifierInfo.fieldBounds]）。

- 焦点区域始终与触摸点的 _y_ 坐标保持对齐。

- 放大镜始终保持在屏幕范围内。

- 当触摸点 _y_ 坐标所对应的目标行发生变化时，位置会在 [jumpBetweenLinesAnimationDuration] 时长内进行动画过渡。

该行为尽可能基于 Android 12 的源码实现，其余部分则基于在运行 Android 12 的 Pixel 6 设备上的观察估算得出。

## 构造函数

### new

```dart
const TextMagnifier({
  super.key,
  required ValueNotifier<MagnifierInfo> magnifierInfo,
})
```

创建一个 [TextMagnifier]。

必须提供 [magnifierInfo]，并且要随着用户触摸状态的变化用新值不断更新它。

## 静态属性

### adaptiveMagnifierConfiguration

一个 [TextMagnifierConfiguration]：在 iOS 上返回 [CupertinoTextMagnifier]，在 Android 上返回 [TextMagnifier]，在其他所有平台上返回 null，且仅在 iOS 上显示编辑手柄。

### jumpBetweenLinesAnimationDuration

[TextMagnifier] 刚在行间切换时，位置动画过渡所持续的时长。

## 实例属性

### magnifierInfo

用户触摸的当前状态。

随着 [magnifierInfo] 的值发生变化，放大镜的位置会按照 [TextMagnifier] 类说明中描述的规则自动调整。
