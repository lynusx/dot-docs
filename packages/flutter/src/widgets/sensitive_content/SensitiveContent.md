---
title: SensitiveContent
slug: SensitiveContent-class
---

用于设置组件树中内容 [ContentSensitivity] 的组件。

该组件的 [sensitivity] 与组件树中其他 [SensitiveContent] 组件共同决定屏幕在进行媒体投射（例如屏幕共享）时是否会被遮挡。

{@macro flutter.services.ContentSensitivity}

目前，该组件仅在 Android API 35+ 上受支持。在所有更低版本的 Android 以及非 Android 平台上，该组件不会产生任何效果；无论设置了怎样的 [sensitivity]，屏幕都不会被遮挡。要以编程方式检查设备是否支持该组件，可调用 [SensitiveContentService.isSupported]。

{@tool dartpad}
本示例展示了如何将账户详情包裹在 [SensitiveContent] 组件中，并在屏幕共享期间更改当前屏幕所使用的 [ContentSensitivity]。

** See code in examples/api/lib/widgets/sensitive_content/sensitive_content.0.dart **
{@end-tool}

在屏幕更新为与组件的 `sensitivityLevel` 相匹配之前，某一帧有可能已经被投射出去，从而可能在该帧中泄露敏感信息。例如，当应用使用 `Navigator.of(context).pushReplacement` 从一个没有 `SensitiveContent` 的页面导航到新页面，并推入一个新的 `PageRouteBuilder`，该 `PageRouteBuilder` 具备 (1) 一个包含 `sensitivity` 为 [ContentSensitivity.sensitive] 的 [SensitiveContent] 组件的 `pageBuilder`，以及 (2) `transitionDuration: Duration.zero` 时，会有一帧显示出应用内容，然后屏幕才被遮挡。关于已知漏洞的讨论，或报告遇到的漏洞，请参见 https://github.com/flutter/flutter/issues/164820。

{@youtube 560 315 https://www.youtube.com/watch?v=WnzHARTIZww}

另请参阅：

- [ContentSensitivity]，[SensitiveContent] 组件可以设置的不同内容敏感度。

## 构造函数

### new

```dart
const SensitiveContent({
  Key? key,
  required ContentSensitivity sensitivity,
  required Widget child,
})
```

创建一个 [SensitiveContent] 组件。

## 实例属性

### child

该 [SensitiveContent] 的子组件。

如果 [sensitivity] 被设为 [ContentSensitivity.sensitive]，那么在屏幕被投射时，无论父子组件如何，整个屏幕都会被遮挡。

{@macro flutter.widgets.ProxyWidget.child}

### sensitivity

该 [SensitiveContent] 组件应为承载组件树的 Android 原生 `View` 设置的敏感度。
