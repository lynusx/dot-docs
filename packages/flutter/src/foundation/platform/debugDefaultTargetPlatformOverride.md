---
title: debugDefaultTargetPlatformOverride
slug: debugDefaultTargetPlatformOverride-function
---

```dart
TargetPlatform? debugDefaultTargetPlatformOverride()
```

在调试构建中覆盖 [defaultTargetPlatform]。

将此值设为 `null` 会使 [defaultTargetPlatform] 恢复为原始值（基于实际的当前平台）。

一般来说，此覆盖项仅在测试中有用。如果需要更改组件模拟的平台外观，请改用平台覆盖类 API（例如 material 库中的 [ThemeData.platform]）。

设置 [debugDefaultTargetPlatformOverride]（相对于设置 [ThemeData.platform] 而言）会导致意料之外且不理想的效果。例如，在应用运行于 Android 时将其设为 [TargetPlatform.iOS]，会导致 Android 上的 TalkBack 无障碍工具产生混乱，因为它接收到的将是原本供 iOS VoiceOver 使用的数据。同理，在 iOS 上将其设为 [TargetPlatform.android]，会导致某些组件误以为系统存在全局返回按钮而按此假设工作，而 iOS 并没有这样的按钮，最终使这些组件无法正常使用。

在非调试构建中尝试覆盖此属性会导致错误。
