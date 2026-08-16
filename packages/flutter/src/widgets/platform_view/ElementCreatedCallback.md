---
title: ElementCreatedCallback
slug: ElementCreatedCallback-typedef
---

```dart
typedef ElementCreatedCallback = void Function(Object element)
```

当 [HtmlElementView] 的 DOM 元素被创建时调用的函数签名。

[element] 是被创建出的 DOM 元素。

此回调会在 [element] 被附加到 DOM 之前调用，因此 Flutter Web 应用可以按需对其进行修改。

参见接收此类型回调的 [HtmlElementView.fromTagName]。

{@template flutter.widgets.web.JSInterop.object}
Flutter 使用 `Object` 类型，这样此 API 就不会强制 Flutter 用户使用任何特定的 JS 互操作（interop）API 实现。可以按需将此 `element` 转换为任何兼容的 JS 互操作类型。例如：来自 `dart:js_interop` 的 `JSAny`、来自 `package:web` 的 `HTMLElement`，或任何自定义的 JS 互操作定义。参见 "Next-generation JS interop"：https://dart.dev/interop/js-interop
{@endtemplate}
