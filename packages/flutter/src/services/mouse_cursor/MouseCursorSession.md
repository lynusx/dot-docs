---
title: MouseCursorSession
slug: MouseCursorSession-class
---

管理指针设备应显示某个特定鼠标光标的持续期间。

[MouseCursor] 类描述的是光标的种类，而 [MouseCursorSession] 类表示的是该光标在某个指针设备上的一次连续使用。[MouseCursorSession] 类可以是有状态的。例如，一个需要加载资源的光标可能希望先设置一个临时光标，等加载完成后再切换到正确的光标。

[MouseCursorSession] 具有以下生命周期：

- 当指针设备应开始显示某个光标时，[MouseTracker] 会在目标光标上调用 [MouseCursor.createSession] 来创建一个会话，并将其存储在与该设备关联的表中。
- [MouseTracker] 随后会立即调用该会话的 [activate]，会话应在此方法中获取资源并进行系统调用。
- 当指针设备应开始显示不同的光标时，[MouseTracker] 会对此会话调用 [dispose]。调用 [dispose] 之后，此会话将不再被使用。

## 构造函数

### new

```dart
MouseCursorSession(MouseCursor cursor, int device)
```

创建一个会话。

## 实例属性

### cursor

创建此会话的光标。

### device

该指针设备的设备 ID。

## 实例方法

### activate

```dart
Future<void> activate()
```

重写此方法以完成更改设备光标的工作。

在此会话创建后立即调用。

在调用 [dispose] 之前，此方法对光标拥有完全控制权，可以根据需要多次进行系统调用来更改指针光标（通常通过 [SystemChannels.mouseCursor]）。它还可以收集资源，并将结果存储在此对象中。

### dispose

```dart
void dispose()
```

当设备停止显示该光标时调用。

调用此方法之后，此会话实例将不再被使用。

在子类中实现此方法时，应释放资源，并防止 [activate] 在释放（dispose）之后产生副作用。
