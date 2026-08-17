---
title: MouseCursorManager
slug: MouseCursorManager-class
---

维护鼠标光标的状态，并管理如何查找光标。

通常将其创建为一个全局单例，并由 [MouseTracker] 持有。

## 构造函数

### new

```dart
MouseCursorManager(MouseCursor fallbackMouseCursor)
```

通过指定回退光标来创建一个 [MouseCursorManager]。

`fallbackMouseCursor` 不能是 [MouseCursor.defer]（通常应为 [SystemMouseCursors.basic]）。

## 实例属性

### fallbackMouseCursor

当所有候选光标都选择推迟（defer）时所使用的鼠标光标。

另请参阅：

- [MouseCursor.defer]，用于推迟的鼠标光标对象。

## 实例方法

### debugDeviceActiveCursor

```dart
MouseCursor? debugDeviceActiveCursor(int device)
```

返回某设备的活动鼠标光标。

返回值是最后一个在此设备上被激活的 [MouseCursor]，即使激活失败也是如此。

仅在启用断言时有效。在发布版本（release build）中，始终返回 null。

### handleDeviceCursorUpdate

```dart
void handleDeviceCursorUpdate(
  int device,
  PointerEvent? triggeringEvent,
  Iterable<MouseCursor> cursorCandidates,
)
```

处理导致指针设备获得新鼠标光标候选列表的变化。

这种变化可能由指针事件引起，此时 `triggeringEvent` 不应为 null；也可能由其他变化引起，例如当组件在静止的鼠标下方移动时（这种情况在当前帧完成后才会被检测到）。无论哪种情况，`cursorCandidates` 都应是鼠标所在位置的光标列表，按命中测试顺序排列。
