---
title: MouseCursor
slug: MouseCursor-class
---

鼠标光标定义的接口。

鼠标光标是屏幕上的一个图形图像，随指针设备（如鼠标或触控笔）的移动而移动。一个 [MouseCursor] 对象定义了一种鼠标光标，比如箭头、指向的手形，或是文本插入符（I-beam）。

在绘制阶段，[MouseCursor] 对象通过注解（annotation）被分配给屏幕上的各个区域。之后，在设备状态更新时（例如鼠标移动时），[MouseTracker] 会找出每个鼠标设备的*活动光标*——即与该鼠标光标所在位置关联的、位于最前面的区域；如果该位置没有关联任何光标，则默认为 [SystemMouseCursors.basic]。如果新的活动光标与之前的活动光标不同，[MouseTracker] 就会更改该指针的光标，其效果由 [createSession] 创建的会话定义。

## 光标类

[SystemMouseCursor] 是程序运行平台原生支持的光标。所有受支持的系统鼠标光标都枚举在 [SystemMouseCursors] 中。

## 使用光标

[MouseCursor] 对象通过被分配给 [MouseRegion]，或暴露 [MouseRegion] API 的其他组件（例如 [InkResponse.mouseCursor]）来使用。

{@tool dartpad}
本示例创建了一个矩形区域，该区域被 [MouseRegion] 包裹，并设置了一个系统鼠标光标。当鼠标指针悬停在该区域上时，会变为文本插入符（I-beam）。

** See code in examples/api/lib/services/mouse_cursor/mouse_cursor.0.dart **
{@end-tool}

在不支持鼠标光标的平台上，或者没有连接鼠标时，为区域分配鼠标光标不会产生任何效果。

## 相关类

[MouseCursorSession] 表示指针设备显示某个光标的持续期间，并定义了该光标的状态与行为。每个鼠标光标类通常都有一个对应的 [MouseCursorSession] 类。

[MouseCursorManager] 是一个类，它为 [MouseTracker] 增加了更改光标的功能，[MouseTracker] 负责跟踪鼠标设备与注解之间的关系。[MouseCursorManager] 通常作为 [MouseTracker] 的一部分使用。

## 构造函数

### new

```dart
const MouseCursor()
```

抽象 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 静态属性

### defer

一个特殊的类，表示带有此光标的区域会将光标的选择权交给其后面的下一个区域。

当事件发生时，[MouseTracker] 会通过按命中测试顺序、从前到后查找包含该指针位置的区域列表，来更新每个指针的光标。该指针的光标将是列表中第一个不是 [MouseCursor.defer] 的光标。

### uncontrolled

一个特殊的值，它本身不改变光标，但会让所在区域阻止其后面的其他区域更改光标。

当指针进入光标为 [uncontrolled] 的区域时，该指针会保留其之前的光标，并一直保持，直到移出该区域为止。从技术上讲，该区域会吸收鼠标光标的命中测试，而不改变指针的光标。

这在显示平台视图（platform view）的区域中很有用，因为平台视图让操作系统自行处理指针事件并相应地更改光标。为实现这一点，该区域的光标不能是任何 Flutter 光标，因为那样可能会在指针进入时覆盖系统的请求；同时该光标也不能是 null，因为那样会允许该区域后面的组件更改光标。

## 实例属性

### debugDescription

无设置器
鼠标光标的简短描述。

[debugDescription] 应为寥寥数词，用于描述此光标，以使调试信息更易读。当诊断级别达到或超过 [DiagnosticLevel.info] 时，它会作为 [toString] 的返回值。

[debugDescription] 不能为空。

## 实例方法

### createSession

```dart
MouseCursorSession createSession(int device)
```

将一个指针设备与此光标关联。

一个鼠标光标类通常都有一个对应的 [MouseCursorSession] 类，并在此方法中实例化该类。

每当一个指针设备开始显示此光标时，就会调用此方法。同一个光标可以同时被多个设备显示，此时会针对每个设备分别调用此方法。
