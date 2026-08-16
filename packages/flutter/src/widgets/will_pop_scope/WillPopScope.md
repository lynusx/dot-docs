---
title: WillPopScope
slug: WillPopScope-class
---

注册一个回调，用于否决用户关闭外层 [ModalRoute] 的尝试。

另请参阅：

- [ModalRoute.addScopedWillPopCallback] 和 [ModalRoute.removeScopedWillPopCallback]：该组件使用它们来注册和注销 [onWillPop]。
- [Form]：提供了一个 `onWillPop` 回调，使表单能够否决由应用返回按钮发起的 `pop` 操作。

## 构造函数

### new

```dart
const WillPopScope({
  Key? key,
  required Widget child,
  required WillPopCallback? onWillPop,
})
```

创建一个组件，用于注册一个回调，以否决用户关闭外层 [ModalRoute] 的尝试。

## 实例属性

### child

组件树中位于该组件下方的组件。

{@macro flutter.widgets.ProxyWidget.child}

### onWillPop

被调用以否决用户关闭外层 [ModalRoute] 的尝试。

如果该回调返回的 Future 解析为 false，则外层路由将不会被弹出（pop）。
