---
title: PointerDeviceKind
slug: PointerDeviceKind-enum
---

指针设备的种类。

## 枚举值

### touch

基于触摸的指针设备。

最常见的情况是触摸屏。

在 iOS 上使用触控板操作时，如果 `Info.plist` 中不存在 `UIApplicationSupportsIndirectInputEvents` 或其返回 NO，点击操作也会分发种类为 [touch] 的事件。

另请参阅：

- [UIApplicationSupportsIndirectInputEvents](https://developer.apple.com/documentation/bundleresources/information_property_list/uiapplicationsupportsindirectinputevents?language=objc)。

### mouse

基于鼠标的指针设备。

最常见的情况是桌面或 Web 上的鼠标。

在 iOS 上使用触控板操作时，移动指针光标也会分发种类为 [mouse] 的事件；如果 `Info.plist` 中不存在 `UIApplicationSupportsIndirectInputEvents` 或其返回 NO，点击操作也会分发种类为 [mouse] 的事件。

另请参阅：

- [UIApplicationSupportsIndirectInputEvents](https://developer.apple.com/documentation/bundleresources/information_property_list/uiapplicationsupportsindirectinputevents?language=objc)。

### stylus

带手写笔的指针设备。

### invertedStylus

带倒置手写笔的指针设备。

### trackpad

来自触控板的手势。

这里的触控板定义为一种带有间接操作表面的、基于触摸的指针设备（用户通过触摸非屏幕的部件来操作屏幕）。

当用户在物理触控板上做出缩放、平移、滚动或旋转手势时，受支持的平台会分发种类为 [trackpad] 的事件。

种类为 [trackpad] 的事件，其 [PointerChange] 只能是 `add`、`remove` 以及与平移缩放相关的取值。

某些平台不支持（或不完全支持）触控板手势，可能会把触控板手势转换为模拟拖动的伪指针事件。这些事件通常种类为 [touch] 或 [mouse]，而非 [trackpad]。这包括（但不限于）Web，以及 `Info.plist` 中不存在 `UIApplicationSupportsIndirectInputEvents` 或其返回 NO 时的 iOS。

用触控板移动指针光标或点击，通常会触发 [touch] 或 [mouse] 事件，但绝不会触发 [trackpad] 事件。

另请参阅：

- [UIApplicationSupportsIndirectInputEvents](https://developer.apple.com/documentation/bundleresources/information_property_list/uiapplicationsupportsindirectinputevents?language=objc)。

### unknown

未知的指针设备。
