---
title: AnimationBehavior
slug: AnimationBehavior-enum
---

配置当动画被禁用时，[AnimationController] 的行为方式。

当 [AccessibilityFeatures.disableAnimations] 为 true 时，表示设备要求 Flutter 尽可能减少或禁用动画。为遵从这一要求，我们会缩短动画时长并相应减少帧数。此枚举用于让特定的 [AnimationController] 选择不采用这种行为。

例如，控制可滚动列表物理模拟的 [AnimationController] 会使用 [AnimationBehavior.preserve]，这样当用户尝试滚动时，列表不会过快跳转到末尾/开头。

## 枚举值

### normal

当 [AccessibilityFeatures.disableAnimations] 为 true 时，[AnimationController] 将缩短其时长。

### preserve

[AnimationController] 将保持其原有行为。

对于重复动画，这是默认行为，用于防止在组件未考虑 [AccessibilityFeatures.disableAnimations] 标志的情况下，动画在屏幕上快速闪烁。
