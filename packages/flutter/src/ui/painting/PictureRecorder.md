---
title: PictureRecorder
slug: PictureRecorder-class
---

记录一个包含一系列图形操作的 [Picture]。

要开始记录，需构造一个 [Canvas] 来记录命令。要结束记录，使用 [PictureRecorder.endRecording] 方法。

## 与 Flutter 框架配合使用

Flutter 框架的 [RendererBinding] 提供了一个创建 [PictureRecorder] 对象的钩子（[RendererBinding.createPictureRecorder]），使测试能够介入场景创建逻辑。在 Flutter 框架的上下文中创建将与 [PictureLayer]（作为 [Scene] 的一部分）配合使用的 [PictureRecorder] 和 [Canvas] 时，应考虑调用 [RendererBinding.createPictureRecorder]，而不是直接调用 [PictureRecorder.new] 构造函数。

在其他场合使用 canvas 生成位图时（例如使用 [Picture.toImage] 生成 PNG 图像），则不适用此建议。

## 构造函数

### new

```dart
PictureRecorder()
```

创建一个新的空闲 PictureRecorder。要将其与一个 [Canvas] 关联并开始记录，需将此 [PictureRecorder] 传给 [Canvas] 构造函数。

## 实例属性

### isRecording

无设置器（no setter）
此对象当前是否正在记录命令。

具体来说：如果已经创建了一个 [Canvas] 对象用于记录命令，且尚未通过调用 [endRecording] 结束记录，则返回 `true`；如果此 [PictureRecorder] 尚未与任何 [Canvas] 关联，或者已经调用过 [endRecording] 方法，则返回 `false`。

## 实例方法

### endRecording

```dart
Picture endRecording()
```

结束记录图形操作。

返回一个 picture，其中包含目前为止记录下的图形操作。调用此函数后，picture recorder 和 canvas 对象都将失效，无法继续使用。
