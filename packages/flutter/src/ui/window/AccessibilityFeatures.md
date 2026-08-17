---
title: AccessibilityFeatures
slug: AccessibilityFeatures-class
---

平台可能启用的其他无障碍功能。

无法从 Flutter 中启用这些设置，它们只是被平台用来表明已启用了其他无障碍功能。

## 实例属性

### accessibleNavigation

无设置器（no setter）
是否有正在运行的无障碍服务正在改变设备的交互模式。

例如，Android 上的 TalkBack 和 iOS 上的 VoiceOver 会启用此标志。

### autoPlayAnimatedImages

无设置器（no setter）
平台是否允许自动播放动图。

仅在 iOS 上受支持。

在其他平台上始终返回 `true`。

### autoPlayVideos

无设置器（no setter）
平台是否允许自动播放视频。

仅在 iOS 上受支持。

在其他平台上始终返回 `true`。

### boldText

无设置器（no setter）
平台正在请求以粗体字重渲染文本。

仅在 iOS 和 Android API 31 及以上版本受支持。

### deterministicCursor

无设置器（no setter）
平台正在请求在可编辑文本框中显示确定性（不闪烁）的光标。

仅在 iOS 上受支持。

### disableAnimations

无设置器（no setter）
平台正在请求禁用或简化动画。

### highContrast

无设置器（no setter）
平台正在请求以更深的颜色渲染 UI。

仅在 iOS 和 Android API 34 及以上版本受支持。

### invertColors

无设置器（no setter）
平台正在反转应用的颜色。

### onOffSwitchLabels

无设置器（no setter）
平台正在请求在开关内部显示开/关标签。

仅在 iOS 上受支持。

### reduceMotion

无设置器（no setter）
平台正在请求简化某些动画并移除视差效果。

仅在 iOS 上受支持。

### supportsAnnounce

无设置器（no setter）
平台是否支持无障碍播报 API，即 [SemanticsService.sendAnnouncement]。

有些平台不支持或不鼓励使用播报功能，在这些平台上使用 [SemanticsService.sendAnnouncement] 可能会被忽略。可考虑使用其他方式向用户传达消息。例如，Android 不鼓励使用直接的消息播报，而是鼓励使用其他语义属性（如 [SemanticsProperties.liveRegion]）向用户传达消息。

在底层平台已弃用或不支持播报功能的平台上，返回 `false`。

在通常支持此类播报、且不加以劝阻的平台上（iOS、Web 等），返回 `true`。
