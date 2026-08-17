---
title: PointerData
slug: PointerData-class
---

关于某个指针状态的信息。

## 构造函数

### new

```dart
const PointerData({
  int viewId = 0,
  int embedderId = 0,
  Duration timeStamp = Duration.zero,
  PointerChange change = PointerChange.cancel,
  PointerDeviceKind kind = PointerDeviceKind.touch,
  PointerSignalKind? signalKind,
  int device = 0,
  int pointerIdentifier = 0,
  double physicalX = 0.0,
  double physicalY = 0.0,
  double physicalDeltaX = 0.0,
  double physicalDeltaY = 0.0,
  int buttons = 0,
  bool obscured = false,
  bool synthesized = false,
  double pressure = 0.0,
  double pressureMin = 0.0,
  double pressureMax = 0.0,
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
  double scrollDeltaX = 0.0,
  double scrollDeltaY = 0.0,
  double panX = 0.0,
  double panY = 0.0,
  double panDeltaX = 0.0,
  double panDeltaY = 0.0,
  double scale = 0.0,
  double rotation = 0.0,
  PointerDataRespondCallback? onRespond,
})
```

创建一个表示某个指针状态的对象。

## 实例属性

### buttons

使用 *Button 常量（primaryMouseButton、secondaryStylusButton 等）的位字段。例如，如果此值为 6 且 [kind] 为 [PointerDeviceKind.invertedStylus]，表示这是一支倒置的手写笔，其主按钮和副按钮同时被按下。

### change

自上次报告以来该指针的变化情况。

### device

该指针设备的唯一标识符，在多次交互中复用。

### distance

被检测对象与输入表面之间的距离（例如手写笔或手指与触摸屏之间的距离），使用任意（不一定是线性的）尺度下的任意单位表示。如果指针处于按下状态，此值按定义为 0.0。

### distanceMax

此指针的 distance 可能返回的最大值。如果此输入设备无法检测"悬停触摸"输入事件，此值将为 0.0。

### embedderId

将 [PointerEvent] 与创建它的嵌入层事件关联起来的唯一标识符。

不会有两个指针事件具有相同的 [embedderId]。这与 [pointerIdentifier] 不同——[pointerIdentifier] 用于命中测试，而 [embedderId] 用于标识该平台事件。

### kind

产生此事件的输入设备种类。

### obscured

如果来自不同安全域的应用以任何方式遮挡了此应用的窗口，则设置此值。（这是一个理想目标，目前尚未实现。）

### orientation

对于 PointerDeviceKind.touch 事件：

接触椭圆的角度，以弧度表示，范围为：

-pi/2 < orientation <= pi/2

……表示该椭圆长轴与 y 轴的夹角（负角度表示方向沿左上/右下对角线，正角度表示方向沿右上/左下对角线，零表示方向与 y 轴平行）。

对于 PointerDeviceKind.stylus 和 PointerDeviceKind.invertedStylus 事件：

手写笔的角度，以弧度表示，范围为：

-pi < orientation <= pi

……表示手写笔投影到输入表面上的轴线相对于该表面 y 轴正方向的夹角（因此 0.0 表示手写笔投影到该表面后，会从接触点沿 y 轴正方向垂直向上；pi 表示手写笔会沿 y 轴负方向向下；pi/4 表示手写笔朝右上方；-pi/2 表示手写笔朝左方，依此类推）。

### panDeltaX

对于 change 为 PointerChange.panZoomUpdate 的事件：

自上一次 panZoomUpdate 事件以来，平移/缩放在 x 方向上的平移量差值，以物理像素表示。

### panDeltaY

对于 change 为 PointerChange.panZoomUpdate 的事件：

自上一次 panZoomUpdate 事件以来，平移/缩放在 y 方向上的平移量差值，以物理像素表示。

### panX

对于 change 为 PointerChange.panZoomUpdate 的事件：

平移/缩放在 x 方向上的当前平移量，以物理像素表示。

### panY

对于 change 为 PointerChange.panZoomUpdate 的事件：

平移/缩放在 y 方向上的当前平移量，以物理像素表示。

### physicalDeltaX

指针在 X 坐标上的移动距离，以物理像素表示。

### physicalDeltaY

指针在 Y 坐标上的移动距离，以物理像素表示。

### physicalX

指针位置的 X 坐标，在全局坐标空间中以物理像素表示。

### physicalY

指针位置的 Y 坐标，在全局坐标空间中以物理像素表示。

### platformData

与此事件关联的、特定平台的不透明数据。

### pointerIdentifier

该指针的唯一标识符。

每次新的指针按下事件都会改变此字段。框架使用此标识符来确定命中测试结果。

### pressure

触摸的压力，取值范围从 0.0（表示没有可辨识压力的触摸）到 1.0（表示"正常"压力的触摸），也可能超出此范围，表示更强的触摸。对于无法检测压力的设备（如鼠标），返回 1.0。

### pressureMax

此指针的 [pressure] 可能返回的最大值。对于无法检测压力的设备（如鼠标），返回 1.0。此值始终大于或等于 1.0。

### pressureMin

此指针的 [pressure] 可能返回的最小值。对于无法检测压力的设备（如鼠标），返回 1.0。此值始终是小于或等于 1.0 的数字。

### radiusMajor

接触椭圆沿长轴方向的半径，以逻辑像素表示。

### radiusMax

此指针的 radiusMajor 和 radiusMinor 可能报告的最大值，以逻辑像素表示。

### radiusMin

此指针的 radiusMajor 和 radiusMinor 可能报告的最小值，以逻辑像素表示。

### radiusMinor

接触椭圆沿短轴方向的半径，以逻辑像素表示。

### rotation

对于 change 为 PointerChange.panZoomUpdate 的事件：

平移/缩放的当前角度，以弧度表示，初始角度为 0.0。

### scale

对于 change 为 PointerChange.panZoomUpdate 的事件：

平移/缩放的当前缩放比例（无单位），初始比例为 1.0。

### scrollDeltaX

对于 signalKind 为 PointerSignalKind.scroll 的事件：

在 x 方向上要滚动的量，以物理像素表示。

### scrollDeltaY

对于 signalKind 为 PointerSignalKind.scroll 的事件：

在 y 方向上要滚动的量，以物理像素表示。

### signalKind

指针信号事件的种类。

### size

被按压屏幕区域的面积，缩放为 0 到 1 之间的值。size 的值可用于判定"胖手指"触摸事件。此值仅在 Android 上设置，是一个针对特定设备、在可检测值范围内的近似值。因此，例如，0.1 可能表示用指尖触摸，0.2 可能表示用整个手指触摸，0.3 可能表示用整个手掌触摸。

### synthesized

如果此指针数据是由指针数据包转换器合成的，则设置此值。如果输入的指针数据序列不合法，指针数据包转换器会合成额外的指针数据。

例如，如果转换器在指针此前未处于按下状态时收到一个移动指针数据，就会合成一个按下指针数据。

### tilt

对于 PointerDeviceKind.stylus 和 PointerDeviceKind.invertedStylus 事件：

手写笔的角度，以弧度表示，范围为：

0 <= tilt <= pi/2

……表示手写笔轴线相对于垂直于输入表面的轴线的夹角（因此 0.0 表示手写笔与输入表面平面垂直，pi/2 表示手写笔平放在该表面上）。

### timeStamp

事件分发的时间，相对于一个任意的时间线。

### viewId

此 [PointerEvent] 来源的 [FlutterView] 的 ID。

## 实例方法

### respond

```dart
void respond({required bool allowPlatformDefault})
```

框架/应用可以调用此方法，来响应触发此 [PointerData] 的原生事件。

参数 [allowPlatformDefault] 设为 `true` 时，允许平台执行与该原生事件关联的默认操作。

此方法可以被调用任意次数，但一旦 `allowPlatformDefault` 被设为 `true`，就不能再改回 `false`。

如果 `allowPlatformDefault` 从未被设为 `true`，Flutter 引擎会消费掉该事件，因此平台不会看到它。在 Web 上，这意味着会在触发该 `PointerData` 的 DOM 事件上调用 `preventDefault`。参阅 [MDN 中的 Event: preventDefault() 方法][EpDmiMDN]。

此方法的具体实现通过 [PointerData] 构造函数的 `onRespond` 参数配置。

另请参阅 [PointerDataRespondCallback]。

[EpDmiMDN]: https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault

### toStringFull

```dart
String toStringFull()
```

返回此对象中信息的完整文本描述。
