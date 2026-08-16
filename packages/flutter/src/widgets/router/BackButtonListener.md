---
title: BackButtonListener
slug: BackButtonListener-class
---

一个便捷组件，用于在返回按钮被按下时注册回调。

要使用此组件，组件树中必须存在一个祖先 [Router] 组件，且该组件持有 [RootBackButtonDispatcher]。例如，由 [MaterialApp.router] 创建的 [Router] 组件默认就内置了一个 [RootBackButtonDispatcher]。

此组件仅适用于接受返回按钮点击的平台，例如 Android。

在你想为屏幕创建不同状态、但又不想为此使用新页面的场景中，它会很有用。

## 构造函数

### new

```dart
const BackButtonListener({
  Key? key,
  required Widget child,
  required ValueGetter<Future<bool>> onBackButtonPressed,
})
```

创建一个 BackButtonListener 组件。

## 实例属性

### child

组件树中位于此组件下方的组件。

### onBackButtonPressed

返回按钮被按下时会调用的回调函数。

如果此子级要处理该请求，此回调必须返回值为 true 的布尔 future；否则返回值为 false 的布尔 future。
