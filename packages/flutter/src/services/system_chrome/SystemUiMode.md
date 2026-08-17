---
title: SystemUiMode
slug: SystemUiMode-enum
---

描述 Android 和 iOS 上不同的显示配置。

这些模式模拟了 Android 特有的显示设置。

由 [SystemChrome.setEnabledSystemUIMode] 使用。

Flutter 应用默认使用 [SystemUiMode.edgeToEdge]，除非按照 https://docs.flutter.dev/release/breaking-changes/default-systemuimode-edge-to-edge 中的说明完成迁移，否则设置其他任何 [SystemUiMode] 都不会生效。

## 枚举值

### leanBack

全屏显示，点击屏幕上的任意位置即可显示状态栏和导航栏。

从 Android SDK 4.1（API 16）开始可用。此设置不会影响更早版本的 Android。但是，如果你的应用目标 SDK 为 Android SDK 15（API 35），则必须按照 https://docs.flutter.dev/release/breaking-changes/default-systemuimode-edge-to-edge 中的说明完成迁移，才能使用此模式。

如果你的应用目标 SDK 为 Android SDK 16（API 36）或更高版本，Android 系统将忽略此取值。

对于在 iOS 上运行的应用，状态栏和主屏幕指示条会被隐藏，以实现类似的全屏体验。

点击屏幕会显示覆盖层，此手势不会被应用接收到。

另请参阅：

- [SystemUiChangeCallback]，用于监听并响应系统覆盖层的变化。

### immersive

全屏显示，在屏幕边缘通过滑动手势即可显示状态栏和导航栏。

从 Android SDK 4.4（API 19）开始可用。此设置不会影响更早版本的 Android。但是，如果你的应用目标 SDK 为 Android SDK 15（API 35），则必须按照 https://docs.flutter.dev/release/breaking-changes/default-systemuimode-edge-to-edge 中的说明完成迁移，才能使用此模式。

如果你的应用目标 SDK 为 Android SDK 16（API 36）或更高版本，Android 系统将忽略此取值。

对于在 iOS 上运行的应用，状态栏和主屏幕指示条会被隐藏，以实现类似的全屏体验。

从屏幕边缘滑动可以显示覆盖层。与 [SystemUiMode.immersiveSticky] 不同的是，此手势不会被应用接收到。

另请参阅：

- [SystemUiChangeCallback]，用于监听并响应系统覆盖层的变化。

### immersiveSticky

全屏显示，在屏幕边缘通过滑动手势即可显示状态栏和导航栏。

从 Android SDK 4.4（API 19）开始可用。此设置不会影响更早版本的 Android。但是，如果你的应用目标 SDK 为 Android SDK 15（API 35），则必须按照 https://docs.flutter.dev/release/breaking-changes/default-systemuimode-edge-to-edge 中的说明完成迁移，才能使用此模式。

如果你的应用目标 SDK 为 Android SDK 16（API 36）或更高版本，Android 系统将忽略此取值。

对于在 iOS 上运行的应用，状态栏和主屏幕指示条会被隐藏，以实现类似的全屏体验。

从屏幕边缘滑动可以显示覆盖层。与 [SystemUiMode.immersive] 不同的是，此手势会被应用接收到。

另请参阅：

- [SystemUiChangeCallback]，用于监听并响应系统覆盖层的变化。

### edgeToEdge

全屏显示，状态栏和导航元素渲染在应用之上。

从 Android SDK 10（API 29）开始可用。此设置不会影响更早版本的 Android。

如果你的应用目标 SDK 为 Android SDK 15（API 35）或更高版本（Flutter 默认如此），则在 Android 上默认使用此模式。在 iOS 上也默认使用此模式。

对于在 iOS 上运行的应用，状态栏和主屏幕指示条将保持可见。

在此模式下，系统覆盖层不会消失或重新出现，因为它们始终永久显示在应用之上。

另请参阅：

- [SystemUiOverlayStyle]，可用于配置带或不带对比度暗幕的透明状态栏和导航栏。

### manual

声明手动配置的 [SystemUiOverlay]。

将此模式与 [SystemChrome.setEnabledSystemUIMode] 一起使用时，必须由开发者设置期望的覆盖层。

启用 [SystemUiOverlay.top] 时，状态栏会在所有平台上保持可见。省略此覆盖层会在 iOS 和 Android 上隐藏状态栏。

启用 [SystemUiOverlay.bottom] 时，Android 和 iOS 应用的导航栏与主屏幕指示条会保持可见。省略此覆盖层会将它们隐藏。

同时省略两个覆盖层，会得到与 [SystemUiMode.leanBack] 相同的配置。

如果你的应用目标 SDK 为 Android SDK 15（API 35），则必须按照 https://docs.flutter.dev/release/breaking-changes/default-systemuimode-edge-to-edge 中的说明完成迁移，才能使用此模式。

如果你的应用目标 SDK 为 Android SDK 16（API 36）或更高版本，Android 系统将忽略此取值。
