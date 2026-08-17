---
title: PlatformViewController
slug: PlatformViewController-class
---

用于控制单个平台视图的接口。

由 [PlatformViewSurface] 使用，以与其嵌入的平台视图进行交互。

## 实例属性

### awaitingCreation

无设置器
如果尚未在该平台视图上成功调用 [create]，则为 true。

这可能表示 [create] 从未被调用过，也可能表示由于具体实现的原因，[create] 被推迟了。

返回值为 `false` 并不一定表示 [create] 返回的 [Future] 已经完成，而只表示创建过程已经开始。

### viewId

无设置器
与此控制器关联的 viewId。

viewId 应始终唯一且非负。

另请参阅：

- [PlatformViewsRegistry]，一个用于管理平台视图 ID 的辅助工具。

## 实例方法

### clearFocus

```dart
Future<void> clearFocus()
```

在平台端清除该视图的焦点。

### create

```dart
Future<void> create({Size? size, Offset? position})
```

以初始 [size] 创建该平台视图。

[size] 是该视图的初始大小，以逻辑像素为单位。如果具体实现在创建平台视图时不需要初始大小，则可以省略 [size]。

[position] 是该视图的初始位置，以逻辑像素为单位。如果具体实现不需要初始位置，则可以省略 [position]。

### dispatchPointerEvent

```dart
Future<void> dispatchPointerEvent(PointerEvent event)
```

将 `event` 派发给该平台视图。

### dispose

```dart
Future<void> dispose()
```

释放该平台视图。

调用 dispose 之后，[PlatformViewController] 将不可再使用。
