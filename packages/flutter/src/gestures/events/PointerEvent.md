---
title: PointerEvent
slug: PointerEvent-class
---

触摸、触控笔或鼠标事件的基类。

指针事件在屏幕的坐标空间中运作，并按逻辑像素进行缩放。逻辑像素大致相当于每厘米约 38 像素，或每英寸 96 像素的网格。

这样一来，手势识别就与设备的具体硬件特性无关。特别是，触摸容差（touch slop，参见 [kTouchSlop]）这类特性可以按大致的物理长度来定义，从而让用户在高密度显示屏上移动手指的距离与在低分辨率设备上相同。

出于类似的原因，指针事件不受渲染层中任何变换的影响。这意味着，在将偏移量应用于渲染内的移动之前，可能需要对其进行缩放。例如，如果一个滚动列表以 2 倍缩放显示，那么要让该列表看起来跟随用户手指滚动，指针偏移量就必须按相应的反比进行缩放。

另请参阅：

- [dart:ui.FlutterView.devicePixelRatio]，定义设备当前的分辨率。
- [Listener]，一个组件，用于在响应常见指针事件时调用回调函数。

## 构造函数

### new

```dart
const PointerEvent({
  int viewId = 0,
  int embedderId = 0,
  Duration timeStamp = Duration.zero,
  int pointer = 0,
  PointerDeviceKind kind = PointerDeviceKind.touch,
  int device = 0,
  Offset position = Offset.zero,
  Offset delta = Offset.zero,
  int buttons = 0,
  bool down = false,
  bool obscured = false,
  double pressure = 1.0,
  double pressureMin = 1.0,
  double pressureMax = 1.0,
  double distance = 0.0,
  double distanceMax = 0.0,
  double size = 0.0,
  double radiusMajor = 0.0,
  double radiusMinor = 0.0,
  double radiusMin = 0.0,
  double radiusMax = 0.0,
  double orientation = 0.0,
  double tilt = 0.0,
  int platformData = 0,
  bool synthesized = false,
  Matrix4? transform,
  PointerEvent? original,
})
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 静态方法

### removePerspectiveTransform

```dart
Matrix4 removePerspectiveTransform(Matrix4 transform)
```

从 `transform` 中移除“透视”分量。

将得到的变换矩阵应用于 z 坐标为零的点（对于用 [Offset] 表示的所有点通常都假定 z 坐标为零）时，其他坐标会像之前一样被变换，但新的 z 坐标仍会为零。这是通过将矩阵的第三列和第三行设置为“0, 0, 1, 0”来实现的。

### transformDeltaViaPositions

```dart
Offset transformDeltaViaPositions({
  required Offset untransformedEndPosition,
  Offset? transformedEndPosition,
  required Offset untransformedDelta,
  required Matrix4? transform,
})
```

将 `untransformedDelta` 变换到由 `transform` 描述的坐标系中。

它使用提供的 `untransformedEndPosition` 和 `transformedEndPosition` 来提高该偏移量的转换精度。

如果 `transform` 为 null，则返回 `untransformedDelta`。

### transformPosition

```dart
Offset transformPosition(Matrix4? transform, Offset position)
```

返回将 `position` 变换到由 `transform` 描述的坐标系后的结果。

假定 `position` 的 z 值为 0.0。如果 `transform` 为 null，则按原样返回 `position`。

## 实例属性

### buttons

使用 \*Button 常量（例如 [kPrimaryMouseButton]、[kSecondaryStylusButton] 等）表示的位字段。

例如，如果此值为 6 且 [kind] 为 [PointerDeviceKind.invertedStylus]，则表示这是一支倒置的触控笔，且其主按钮和次按钮均被按下。

### delta

自上一个 [PointerMoveEvent] 或 [PointerHoverEvent] 以来，该指针移动的距离（以逻辑像素为单位）。

对于按下、抬起和取消事件，此值始终为 0.0。

另请参阅：

- [localDelta]，即将 [delta] 变换到事件接收者本地坐标空间后的结果。

### device

该指针设备的唯一标识符，在多次交互中会被复用。

### distance

检测到的对象与输入表面之间的距离。

例如，此值可以是触控笔或手指与触摸屏之间的距离，单位是任意的（不一定是线性的）比例尺。如果指针处于按下状态，则根据定义此值为 0.0。

### distanceMax

此指针的 [distance] 可能返回的最大值。

如果此输入设备无法检测“悬停触摸”输入事件，则此值将为 0.0。

### distanceMin

无设置器
此指针的 [distance] 可能返回的最小值。

此值始终为 0.0。

### down

如果指针当前处于按下状态，则设置此项。

对于触摸和触控笔指针，这表示对象（手指、笔）正接触输入表面。对于鼠标，这表示某个按钮被按下。

### embedderId

将 [PointerEvent] 与创建它的嵌入器事件关联起来的唯一标识符。

在设置了此字段的平台上，任意两个指针事件都不会拥有相同的 [embedderId]。这与用于命中测试的 [pointer] 标识符不同，[embedderId] 用于标识平台事件。

在 Android 上，这是底层 [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent) 的 ID。

### kind

生成此事件的输入设备类型。

### localDelta

无设置器
根据 [transform] 将 [delta] 变换到事件接收者本地坐标系后的结果。

如果此事件尚未被变换，则按原样返回 [delta]。

另请参阅：

- [delta]，即指针在屏幕全局坐标系中移动的距离。

### localPosition

无设置器
根据 [transform] 将 [position] 变换到事件接收者本地坐标系后的结果。

如果此事件尚未被变换，则按原样返回 [position]。另请参阅：

- [position]，即屏幕全局坐标系中的位置。

### obscured

如果来自不同安全域的应用以任何方式遮挡了本应用的窗口，则设置此项。

目前尚未实现此功能。

### orientation

检测到的对象的方向角，以弧度为单位。

对于 [PointerDeviceKind.touch] 事件：

接触椭圆的角度，以弧度表示，范围为：

-pi/2 < orientation <= pi/2

……表示椭圆长轴与 y 轴的夹角（负角度表示方向沿左上/右下对角线，正角度表示方向沿右上/左下对角线，零表示方向与 y 轴平行）。

对于 [PointerDeviceKind.stylus] 和 [PointerDeviceKind.invertedStylus] 事件：

触控笔的角度，以弧度表示，范围为：

-pi < orientation <= pi

……表示触控笔轴线投影到输入表面后，相对于该表面正 y 轴方向的角度（因此 0.0 表示，若将触控笔投影到该表面上，其方向会从接触点沿正 y 轴垂直向上；pi 表示触控笔会沿负 y 轴方向向下；pi/4 表示触控笔指向右上方；-pi/2 表示触控笔指向左侧，依此类推）。

### original

在应用任何 [transform] 之前，未经变换的原始 [PointerEvent]。

如果 [transform] 为 null 或为恒等变换，则此值可能为 null。

当多个位于不同坐标空间的事件接收者接收到同一事件时，它们各自收到的都是已变换到自身本地坐标空间的事件。[original] 属性可用于判断这些经过变换的事件是否实际都源自同一次指针交互。

### platformData

与该事件关联的、不透明的平台特定数据。

### pointer

该指针的唯一标识符，不会被复用。每次新的指针按下事件都会发生变化。

### position

指针位置的坐标，以全局坐标空间中的逻辑像素表示。

另请参阅：

- [localPosition]，即将 [position] 变换到事件接收者本地坐标系后的结果。

### pressure

触摸的压力。

此值是一个数字，范围从 0.0（表示没有明显压力的触摸）到 1.0（表示“正常”压力的触摸），甚至可能超过 1.0，表示更强的触摸。对于无法检测压力的设备（例如鼠标），此值返回 1.0。

### pressureMax

此指针的 [pressure] 可能返回的最大值。

对于无法检测压力的设备（例如鼠标），此值返回 1.0。此值始终大于或等于 1.0。

### pressureMin

此指针的 [pressure] 可能返回的最小值。

对于无法检测压力的设备（例如鼠标），此值返回 1.0。此值始终是一个小于或等于 1.0 的数字。

### radiusMajor

接触椭圆沿长轴方向的半径，以逻辑像素为单位。

### radiusMax

此指针的 [radiusMajor] 和 [radiusMinor] 可能报告的最大值，以逻辑像素为单位。

### radiusMin

此指针的 [radiusMajor] 和 [radiusMinor] 可能报告的最小值，以逻辑像素为单位。

### radiusMinor

接触椭圆沿短轴方向的半径，以逻辑像素为单位。

### size

屏幕上被按压的区域面积。

此值被缩放到 0 到 1 之间的范围内，可用于判断“粗触摸”（fat touch）事件。此值仅在 Android 上设置，是特定设备在可检测值范围内的一个近似值。例如，0.1 可能表示用指尖触摸，0.2 表示用整根手指触摸，0.3 表示用整个手掌触摸。

由于此值使用特定设备的取值范围且未经校准，其用途有限，保留它主要是为了能够为 [AndroidView] 重建原始指针事件。

### synthesized

如果该事件是由 Flutter 合成的，则设置此项。

我们有时会合成一些 PointerEvent，它们并非引擎 [PointerData] 的精确转换，目的是弥补不同操作系统之间指针行为的细微差异。

例如，在结束事件方面，Android 在发出结束事件时，总是会丢弃报告间隔期间发生的任何位置变化。

在 iOS 上，结束事件可能会报告来自先前移动事件的轻微错误位置变化。在这种情况下，我们会合成一个 [PointerEvent] 来弥补这两个事件之间的差异。

### tilt

检测到的对象的倾斜角，以弧度为单位。

对于 [PointerDeviceKind.stylus] 和 [PointerDeviceKind.invertedStylus] 事件：

触控笔的角度，以弧度表示，范围为：

0 <= tilt <= pi/2

……表示触控笔轴线相对于垂直于输入表面的轴线的角度（因此 0.0 表示触控笔与输入表面垂直，而 pi/2 表示触控笔平放在该表面上）。

### timeStamp

事件分发的时间，相对于某个任意的时间线。

### transform

用于将此事件从全局坐标空间变换到事件接收者坐标空间的变换。

此值会影响 [localPosition] 和 [localDelta] 返回的结果。如果此值为 null，则视为恒等变换。

与绘制变换不同，此变换通常不包含任何“透视”分量，即矩阵的第三行和第三列应等于“0, 0, 1, 0”。这确保了 [localPosition] 所描述的点，正是用户在事件接收者本地坐标系中实际触摸屏幕的位置。

另请参阅：

- [transformed]，将此事件变换到另一个坐标空间。

### viewId

此事件源自的 [FlutterView] 的 ID。

## 实例方法

### copyWith

```dart
PointerEvent copyWith({
  int? viewId,
  Duration? timeStamp,
  int? pointer,
  PointerDeviceKind? kind,
  int? device,
  Offset? position,
  Offset? delta,
  int? buttons,
  bool? obscured,
  double? pressure,
  double? pressureMin,
  double? pressureMax,
  double? distance,
  double? distanceMax,
  double? size,
  double? radiusMajor,
  double? radiusMinor,
  double? radiusMin,
  double? radiusMax,
  double? orientation,
  double? tilt,
  bool? synthesized,
  int? embedderId,
})
```

创建此事件的一个副本，并替换指定的属性。

在已变换的事件上调用此方法，将基于当前的 [transform] 和提供的属性返回一个新的已变换事件。

### transformed

```dart
PointerEvent transformed(Matrix4? transform)
```

将该事件从全局坐标空间变换到某个事件接收者的坐标空间。

事件接收者的坐标空间由 `transform` 描述。`transform` 为 null 时视为恒等变换。

生成的事件会将基础事件存储为 [original]，并将大部分属性委托给 [original]，但 [localPosition] 和 [localDelta] 除外——这两者会在首次使用时根据 [transform] 计算并缓存。

如果例如该变换对事件没有影响，此方法可能会返回同一个对象实例。否则，生成的事件将是原始事件类的子类，但不完全等同于原始事件类（例如，[PointerDownEvent.transformed] 可能返回 [PointerDownEvent] 的一个子类）。

变换不满足交换律，且基于 [original] 事件进行。如果在已变换的事件上调用此方法，提供的 `transform` 将覆盖（而不是叠加到）现有的 [transform]，并用于计算新的 [localPosition] 和 [localDelta]。
</content>
