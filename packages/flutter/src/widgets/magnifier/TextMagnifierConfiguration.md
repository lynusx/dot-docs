---
title: TextMagnifierConfiguration
slug: TextMagnifierConfiguration-class
---

放大镜（例如文本框中的放大镜）的配置对象。

一般来说，放大镜的大多数特性都可以通过控制 [magnifierBuilder] 所构建的组件来配置。

## 构造函数

### new

```dart
const TextMagnifierConfiguration({
  MagnifierBuilder? magnifierBuilder,
  bool shouldDisplayHandlesInMagnifier = true,
})
```

根据传入的各部分构造一个 [TextMagnifierConfiguration]。

如果 [magnifierBuilder] 为 null，将使用一个不构建任何放大镜的默认 [MagnifierBuilder]。

## 静态属性

### disabled

表示已禁用的 [TextMagnifierConfiguration] 常量，即无论在哪个平台上都不会构建任何内容。

## 实例属性

### magnifierBuilder

无 setter
用于创建渲染放大镜的组件的 builder 回调。

### shouldDisplayHandlesInMagnifier

放大镜是否应显示文本编辑手柄。

该标志由 [SelectionOverlay.showMagnifier] 用来控制渲染时的图层顺序，具体来说，是控制在 [Overlay] 中，包含手柄的图层应放置在包含放大镜的图层之上还是之下。
