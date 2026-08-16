---
title: Drag
slug: Drag-class
---

接收拖拽更新的对象所实现的接口。

此接口有多种使用方式。例如，[MultiDragGestureRecognizer] 在识别出手势时使用它来更新其客户端；类似地，widgets 库中的滚动基础设施也使用它，在用户拖拽可滚动组件时通知 [DragScrollActivity]。

## 实例方法

### cancel

```dart
void cancel()
```

指针的输入不再指向该接收者。

例如，用户在拖拽过程中可能被系统的模态对话框打断。

### end

```dart
void end(DragEndDetails details)
```

指针不再与屏幕接触。

指针停止接触屏幕时的移动速度可在 `details` 中获取。

### update

```dart
void update(DragUpdateDetails details)
```

指针已移动。
