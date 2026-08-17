---
title: RenderObject
slug: RenderObject-class
---

渲染树中的一个对象。

[RenderObject] 类的层级结构是渲染库存在的核心意义所在。

{@youtube 560 315 https://www.youtube.com/watch?v=zmbmrw07qBc}

[RenderObject] 拥有一个 [parent]，还有一个名为 [parentData] 的槽位，父级 [RenderObject] 可以用它存储特定于子级的数据，例如子级的位置。[RenderObject] 类还实现了基本的布局和绘制协议。

然而，[RenderObject] 类并未定义子级模型（例如某个节点是否有零个、一个或多个子级）。它也没有定义坐标系（例如子级是按笛卡尔坐标定位，还是按极坐标定位等），也没有定义具体的布局协议（例如布局是宽度输入高度输出，还是约束输入尺寸输出，抑或父级是在子级布局之前还是之后设置子级的尺寸和位置等；乃至子级是否被允许读取其父级的 [parentData] 槽位）。

[RenderBox] 子类引入了"布局系统使用笛卡尔坐标"这一具体设定。

## 生命周期

[RenderObject] 在不再需要时必须被 [dispose]。创建该对象的一方负责释放它。通常创建者是一个 [RenderObjectElement]，该元素会在被卸载时释放它所创建的对象。

调用 [dispose] 时，[RenderObject] 负责清理其持有的任何开销较大的资源，例如 [Picture] 或 [Image] 对象。这也包括该渲染对象直接创建的任何 [Layer]。dispose 的基类实现会将 [layer] 属性置空。子类还必须将其直接创建的任何其他图层置空。

## 编写 RenderObject 子类

在大多数情况下，直接子类化 [RenderObject] 本身是杀鸡用牛刀，[RenderBox] 会是更好的起点。然而，如果某个渲染对象不想使用笛卡尔坐标系，那么它确实应该直接继承自 [RenderObject]。这使它能够通过使用 [Constraints] 的新子类（而不是 [BoxConstraints]）来定义自己的布局协议，并可能使用一整套全新的对象和值来表示输出结果，而不仅仅是 [Size]。这种更高的灵活性是有代价的：无法依赖 [RenderBox] 的各项特性。例如，[RenderBox] 实现了一套固有尺寸协议，允许你在不完全布局子级的情况下测量它，其方式是：如果该子级改变了尺寸，父级会重新进行布局（以将子级的新尺寸纳入考量）。要正确实现这个特性是相当微妙且容易出 bug 的。

编写 [RenderBox] 的大部分内容同样适用于编写 [RenderObject]，因此建议先阅读 [RenderBox] 处的讨论作为背景知识。主要的差异在于布局和命中测试方面，因为这些正是 [RenderBox] 主要特化的部分。

### 布局

布局协议始于 [Constraints] 的一个子类。关于如何编写 [Constraints] 子类的更多信息，参见 [Constraints] 处的讨论。

[performLayout] 方法应接收 [constraints] 并应用它们。布局算法的输出，是设置在该对象上、用于描述该对象几何信息（供父级布局使用）的各个字段。例如，对于 [RenderBox]，输出就是 [RenderBox.size] 字段。只有当父级在对子级调用 [layout] 时将 `parentUsesSize` 指定为 true，父级才应读取此输出。

每当渲染对象上发生任何会影响该对象布局的变化时，都应调用 [markNeedsLayout]。

### 命中测试

命中测试比布局更加开放。没有需要重写的方法，你需要自行提供一个。

命中测试方法的一般行为应与 [RenderBox] 所述的行为类似。主要区别在于输入不必是 [Offset]。你也可以在向 [HitTestResult] 添加条目时使用 [HitTestEntry] 的不同子类。调用 [handleEvent] 方法时，会传入之前添加到 [HitTestResult] 中的同一个对象，因此可以用它来追踪诸如命中的精确坐标之类的信息，具体使用哪种坐标系取决于新布局协议的定义。

### 从一种协议适配到另一种协议

一般来说，Flutter 渲染对象树的根是一个 [RenderView]。这个对象只有一个子级，且必须是 [RenderBox]。因此，如果你想在渲染树中使用自定义的 [RenderObject] 子类，你有两种选择：要么替换 [RenderView] 本身，要么让一个 [RenderBox] 将你的类作为其子级。（后者是更常见的情况。）

这个 [RenderBox] 子类负责从盒子协议转换到你的类所使用的协议。

具体来说，这意味着对于命中测试，它需要重写 [RenderBox.hitTest]，并调用你的类中用于命中测试的方法。

类似地，它需要重写 [performLayout]，为你的类创建一个合适的 [Constraints] 对象，并将其传给子级的 [layout] 方法。

### 渲染对象之间的布局交互

一般来说，渲染对象的布局应该只依赖于其子级布局的输出，而且仅当在 [layout] 调用中将 `parentUsesSize` 设为 true 时才如此。此外，如果将其设为 true，那么只要子级要被渲染，父级就必须调用子级的 [layout]，否则当子级改变其布局输出时父级将不会收到通知。

可以设置传递额外信息的渲染对象协议。例如，在 [RenderBox] 协议中，你可以查询子级的固有尺寸和基线几何信息。但如果这样做，那么每当这些额外信息发生变化时，只要父级在上一次布局阶段使用过这些信息，子级就必须在父级上调用 [markNeedsLayout]。关于如何实现这一点的示例，参见 [RenderBox.markNeedsLayout] 方法。它重写了 [RenderObject.markNeedsLayout]，这样一来，如果父级查询过固有尺寸或基线信息，那么每当子级的几何信息发生变化时，该信息就会被标记为脏。

## 构造函数

### new

```dart
RenderObject()
```

为子类初始化内部字段。

## 静态属性

### debugActiveLayout

no setter
正在主动计算布局的渲染对象。

仅在启用断言时有效。在发布版构建中始终返回 null。

### debugActivePaint

no setter
正在主动绘制的渲染对象。

仅在启用断言时有效。在发布版构建中始终返回 null。

### debugCheckingIntrinsics

为 true 时，表示某个调试方法（例如 [debugAssertDoesMeetConstraints]）正在执行断言，以验证固有尺寸相关方法行为的一致性。

此值通常由框架的调试方法设置。测试会读取此值，以选择性地忽略自定义布局回调。除了在检查固有尺寸的调试方法中，不应在其他地方设置此值，也不应在发布模式（此时该值始终为 false）下检查此值。

## 实例属性

### alwaysNeedsCompositing

no setter
此渲染对象是否始终需要合成。

在子类中重写此项，以表明你的绘制函数总会创建至少一个组合图层。例如，如果视频使用了硬件解码器，就应返回 true。

如果此获取器的值发生变化，必须调用 [markNeedsCompositingBitsUpdate]。（调用 [adoptChild] 或 [dropChild] 时会隐含这一点。）

### attached

no setter
此渲染对象所属的渲染树是否已附加到某个 [PipelineOwner]。

在调用 [attach] 期间，此值变为 true；在调用 [detach] 期间，此值变为 false。

### constraints

no setter
父级最近一次提供的布局约束。

如果布局尚未发生，访问此获取器会抛出 [StateError] 异常。

### debugCanParentUseSize

no setter
父级渲染对象是否被允许使用此渲染对象的尺寸。

由传给 [layout] 的 `parentUsesSize` 参数决定。

仅在启用断言时有效。在发布版构建中会抛出异常。

### debugCreator

负责创建此渲染对象的对象。

用于调试信息。

另请参阅：

- [DebugCreator]，widgets 库将其用作此字段的值。

### debugDisposed

no setter
此对象是否已被释放。

如果禁用了断言，此属性始终为 null。

### debugDoingThisLayout

no setter
此渲染对象的 [performLayout] 当前是否正在执行。

仅在启用断言时有效。在发布版构建中始终返回 false。

### debugDoingThisLayoutWithCallback

no setter
此渲染对象的 [invokeLayoutCallback] 当前是否正在执行。

布局回调是此渲染对象布局阶段中的一个特殊部分：在回调执行期间，允许修改子级列表并使渲染子树变脏。这个标志让仅用于调试的断言能够将这一特殊的回调阶段与常规的 [performLayout] 主体区分开来。

这并不意味着当前正在进行组件重建。布局回调可以通过修改渲染树或元素树来触发重建工作，但此标志只描述传给 [invokeLayoutCallback] 的同步回调本身。

### debugDoingThisPaint

no setter
此渲染对象的 [paint] 当前是否正在执行。

仅在启用断言时有效。在发布版构建中始终返回 false。

### debugDoingThisResize

no setter
此渲染对象的 [performResize] 当前是否正在执行。

仅在启用断言时有效。在发布版构建中始终返回 false。

### debugLayer

no setter
在调试模式下，此渲染对象用于重绘的组合图层。

此获取器仅用于调试目的。在发布版构建中，它始终返回 null。在调试版构建中，即使该图层是脏的，它也会返回该图层。

在生产代码中，请改用 [layer]。

### debugLayoutParent

no setter
预期会在其 [performLayout] 实现中对此 [RenderObject] 调用 [layout] 的那个 [RenderObject]。

此方法用于实现一个断言，确保正在主动执行布局的渲染子树不会被意外修改。它只在调试模式下实现，在发布模式下始终返回 null。

默认实现返回 [parent]，很少需要重写。如果某个 [RenderObject] 子类期望其 [RenderObject.performLayout] 由并非其 [parent] 的另一个 [RenderObject] 调用，则应重写此属性以返回实际的布局父级。

### debugNeedsCompositedLayerUpdate

no setter
此渲染对象的图层信息是否为脏。

此值仅在调试模式下设置。一般来说，渲染对象不应根据自己是否为脏来影响运行时行为，因为它们只应在即将被布局和绘制之前才被标记为脏。在非调试构建中始终返回 false。

此值供测试和断言使用。

### debugNeedsLayout

no setter
此渲染对象的布局信息是否为脏。

此值仅在调试模式下设置。一般来说，渲染对象不应根据自己是否为脏来影响运行时行为，因为它们只应在即将被布局和绘制之前才被标记为脏。在非调试构建中始终返回 false。

此值供测试和断言使用。

### debugNeedsPaint

no setter
此渲染对象的绘制信息是否为脏。

此值仅在调试模式下设置。一般来说，渲染对象不应根据自己是否为脏来影响运行时行为，因为它们只应在即将被布局和绘制之前才被标记为脏。在非调试构建中始终返回 false。

此值供测试和断言使用。

[debugNeedsPaint] 为 false 而 [debugNeedsLayout] 为 true 的情况是可能出现的（实际上相当常见）。在这种情况下，该渲染对象在下一帧仍会被重绘，因为框架会在渲染对象完成布局之后、绘制阶段之前隐式地调用 [markNeedsPaint] 方法。

### debugNeedsSemanticsUpdate

no setter
此渲染对象的语义信息是否为脏并等待更新。

在发布模式下始终返回 false。

### debugSemantics

no setter
此渲染对象的语义信息。

仅供测试和调试使用。要在生产环境中了解渲染对象的语义信息，应从 [PipelineOwner.ensureSemantics] 获取一个 [SemanticsHandle]。

仅在调试模式和 profile 模式下有效。在发布版构建中始终返回 null。

### depth

no setter
此渲染对象在渲染树中的深度。

树中节点的深度会随着向下遍历而单调递增：一个节点的 [depth] 总是大于其祖先节点。但兄弟节点之间的深度没有任何保证。

子级的 [depth] 可能比父级的 [depth] 大不止 1，因为 [depth] 值永远不会减小：唯一重要的是它比父级大。设想一棵树，根节点为 A，子节点为 B，孙节点为 C。最初，A 的 [depth] 为 0，B 为 1，C 为 2。如果将 C 移动为 A 的子节点（与 B 成为兄弟节点），这些数值不会改变，C 的 [depth] 仍然是 2。

节点的深度用于确保节点按深度顺序被处理。[depth] 由 [adoptChild] 和 [dropChild] 方法自动维护。

### isRepaintBoundary

no setter
此渲染对象是否与其父级分开重绘。

在子类中重写此项，以表明你的类的实例应独立重绘。例如，频繁重绘的渲染对象可能希望自行重绘，而不要求其父级也重绘。

如果此获取器返回 true，[paintBounds] 会应用于此对象及其所有后代。框架会调用 [RenderObject.updateCompositedLayer] 创建一个 [OffsetLayer] 并将其赋值给 [layer] 字段。声明自己为重绘边界的渲染对象不得替换框架创建的图层。

如果此获取器的值发生变化，必须调用 [markNeedsCompositingBitsUpdate]。

关于重绘边界如何工作的更多信息，参见 [RepaintBoundary]。

### layer

no setter
此渲染对象用于重绘的组合图层。

如果此渲染对象不是重绘边界，则填充此字段是 [paint] 方法的职责。如果 [needsCompositing] 为 true，此字段可能会被填充为该渲染对象实现所使用的最根部图层。重绘时，为获得更好的性能，渲染对象可以更新存储在此字段中的图层，而不是创建新图层。将此字段留空、每次重绘都创建新图层也是可以的，只是没有性能上的好处。如果 [needsCompositing] 为 false，此字段必须为 null——要么从不填充此字段，要么在 [needsCompositing] 的值从 true 变为 false 时将其设为 null。

如果创建了一个新图层并存储在渲染对象的其他字段中，该渲染对象必须使用 [LayerHandle] 来存储它。图层句柄可以防止该图层在渲染对象使用完毕之前被释放，还能确保当渲染对象创建替代图层或将其置空时，该图层被恰当地释放。渲染对象必须在其 [dispose] 方法中将 [LayerHandle.layer] 置空。

如果此渲染对象是重绘边界，框架会在调用 [paint] 方法之前自动创建一个 [OffsetLayer] 并填充此字段。[paint] 方法不得替换此字段的值。

### needsCompositing

no setter
此对象或其某个后代是否拥有组合图层。

如果此位表明该节点需要合成，那么所有祖先节点也都需要合成。

只有在调用过 [PipelineOwner.flushLayout] 和 [PipelineOwner.flushCompositingBits] 之后调用才合法。

### owner

no setter
此渲染对象的所有者（未附加时为 null）。

此渲染对象所属的整棵渲染树都拥有同一个所有者。

### paintBounds

no setter
此渲染对象将要绘制范围的估计值。可用于诸如 [debugPaintLayerBordersEnabled] 之类的调试标志。

[showOnScreen] 也使用这些边界，将某个 [RenderObject] 显示到屏幕上。

### parent

no setter
此渲染对象在渲染树中的父级。

渲染树中根节点的 [parent] 为 null。

### parentData

供父级渲染对象使用的数据。

父数据由布局此对象的渲染对象（通常是此对象在渲染树中的父级）使用，用于存储与自身以及任何恰好知道该数据确切含义的其他节点相关的信息。父数据对子级来说是不透明的。

- 除了在父节点上调用 [setupParentData] 之外，不得直接设置父数据字段。
- 可以在子级被添加到父级之前，通过在未来的父节点上调用 [setupParentData] 来设置父数据。
- 使用父数据的约定取决于父级与子级之间所使用的布局协议。例如，在盒子布局中，父数据是完全不透明的，但在扇形布局中，子级被允许读取父数据的部分字段。

### semanticBounds

no setter
此对象在本地坐标系中的边界框，用于无障碍功能。

### sizedByParent

no setter
约束是否是尺寸计算算法的唯一输入（具体来说，子节点没有影响）。

返回 false 总是正确的，但返回 true 在计算此渲染对象的尺寸时可能更高效，因为如果约束不变，就不需要重新计算尺寸。

通常，子类会始终返回相同的值。如果该值可能变化，那么在其变化时，子类应确保调用 [markNeedsLayoutForSizedByParentChange]。

返回 true 的子类不得在 [performLayout] 中改变此渲染对象的尺寸，而应改由 [performResize]（对于 [RenderBox] 的子类，则是 [RenderBox.computeDryLayout]）完成这项工作。

## 实例方法

### adoptChild

```dart
void adoptChild(RenderObject child)
```

当子类决定某个渲染对象是自己的子级时调用此方法。

仅供子类在修改其子级列表时使用。在其他情况下调用它会导致树的状态不一致，并可能引发崩溃。

### applyPaintTransform

```dart
void applyPaintTransform(
  covariant RenderObject child,
  Matrix4 transform,
)
```

将绘制给定子级时应应用的变换，应用到给定的矩阵上。

坐标转换函数（例如 [getTransformTo]）用它来将某个渲染对象本地的坐标转换为另一个渲染对象本地的坐标。

某些 RenderObject 会在此方法中提供一个清零的矩阵，表示该子级当前不应绘制任何内容，也不应响应命中测试。即使父级当前不绘制其子级，它也可能提供一个非零矩阵，例如当该父级是一个 `offstage` 设为 true 的 [RenderOffstage] 时。在这两种情况下，父级都必须让 [paintsChild] 返回 `false`。

### assembleSemanticsNode

```dart
void assembleSemanticsNode(
  SemanticsNode node,
  SemanticsConfiguration config,
  Iterable<SemanticsNode> children,
)
```

为此 [RenderObject] 组装 [SemanticsNode]。

如果 [describeSemanticsConfiguration] 将 [SemanticsConfiguration.isSemanticBoundary] 设为 true，就会调用此方法，并传入为此 [RenderObject] 创建的 `node`、要应用到该节点的 `config`，以及此 RenderObject 的后代生成的 `children` [SemanticsNode]。

默认情况下，此方法会用 `config` 标注 `node`，并将 `children` 添加到其中。

子类可以重写此方法，向树中添加额外的 [SemanticsNode]。如果在此方法中实例化了新的 [SemanticsNode]，必须在 [clearSemantics] 中释放它们。

### attach

```dart
void attach(PipelineOwner owner)
```

将此渲染对象标记为已附加到给定的所有者。

通常只应由 [parent] 的 [attach] 方法调用，也可由 [owner] 用于将树的根节点标记为已附加。

有子级的子类应重写此方法，在调用继承方法（即 `super.attach(owner)`）之后，将其所有子级 [attach] 到同一个 [owner] 上。

### clearSemantics

```dart
void clearSemantics()
```

移除此渲染对象及其后代的所有语义信息。

只应对 [parent] 不是 [RenderObject] 的对象调用。

如果你在重写的 [assembleSemanticsNode] 方法中实例化了新的 [SemanticsNode]，应重写此方法以释放这些节点。

### debugAssertDoesMeetConstraints

```dart
void debugAssertDoesMeetConstraints()
```

验证该对象是否满足其约束。在子类中重写此函数，以验证你的状态与约束对象是否一致。此函数仅在启用断言（即调试模式下）且 needsLayout 为 false 时才会被调用。如果不满足约束，此函数应触发断言或抛出异常。

### debugPaint

```dart
void debugPaint(PaintingContext context, Offset offset)
```

重写此方法以绘制调试信息。

### debugRegisterRepaintBoundaryPaint

```dart
void debugRegisterRepaintBoundaryPaint({
  bool includedParent = true,
  bool includedChild = false,
})
```

在调试模式下，如果 [isRepaintBoundary] 为 true，当此渲染对象或其父级尝试绘制时会调用此方法。

可用它来记录该节点是否真的应该是重绘边界的相关指标。

### debugResetSize

```dart
void debugResetSize()
```

如果某个子类有一个"尺寸"（由 `parentUsesSize` 控制的状态，具体形式取决于该子类，例如 [RenderBox] 实际的 `size` 属性），并且该子类在调试模式下会验证：当 [debugCanParentUseSize] 未设置时，这个"尺寸"属性不会被使用——那么该子类应重写 [debugResetSize]，将 [debugCanParentUseSize] 的当前值重新应用到该状态上。

### describeApproximatePaintClip

```dart
Rect? describeApproximatePaintClip(covariant RenderObject child)
```

返回一个以此对象坐标系表示的矩形，描述在绘制阶段将应用于给定子级的裁剪矩形的近似边界框（如果有的话）。

如果该子级不会被裁剪，则返回 null。

这在语义阶段用于避免包含那些物理上不可见的子级。

在绘制时遵循某种 [Clip] 行为的 RenderObject，在描述此值时_必须_遵循相同的行为。例如，如果向 [PaintingContext.pushClipRect] 的 `clipBehavior` 传入 [Clip.none]，那么此方法的实现必须返回 null。

### describeForError

```dart
DiagnosticsNode describeForError(
  String name, {
  DiagnosticsTreeStyle style = DiagnosticsTreeStyle.shallow,
})
```

添加一个针对包含在错误消息中而优化的 [RenderObject] 调试表示。

默认的 [style]（[DiagnosticsTreeStyle.shallow]）确保该渲染对象的所有属性都包含在错误输出中，但不包含该对象的任何子级。

如果某个 RenderObject 是导致该错误失败或违反约定的 [RenderObject]，应始终将其包含在错误消息中。

### describeSemanticsClip

```dart
Rect? describeSemanticsClip(covariant RenderObject? child)
```

返回一个以此对象坐标系表示的矩形，描述 `child` 生成的哪些 [SemanticsNode] 应包含在语义树中。位于此矩形之外的来自 `child` 的 [SemanticsNode] 会被丢弃。位于此矩形内、但位于 [describeApproximatePaintClip] 之外的子级 [SemanticsNode] 会被标记为隐藏并包含在树中。同时位于两个矩形内的子级 [SemanticsNode] 会作为常规节点包含在树中。

只有当语义裁剪矩形与 [describeApproximatePaintClip] 返回的矩形不同时，此方法才返回非 null 值。如果语义裁剪矩形与绘制裁剪矩形相同，此方法返回 null。

视口通常会实现此方法，以便将当前刚好隐藏在前导边缘之前或尾随边缘之后的语义节点包含在语义树中。在 iOS 上，当无障碍功能焦点从视口中最后一个可见节点移动到第一个隐藏节点时，视口会隐式滚动，为实现这种隐式无障碍滚动，这些节点必须被包含在语义树中。

另请参阅：

- [RenderViewportBase.cacheExtent]，视口用它将其语义裁剪范围扩展到超出其近似绘制裁剪范围。

### describeSemanticsConfiguration

```dart
void describeSemanticsConfiguration(SemanticsConfiguration config)
```

报告此节点的语义信息，例如用于无障碍功能。

具有值得关注的语义信息的子类应重写此方法。

给定的 [SemanticsConfiguration] 对象是可变的，应以描述当前状态的方式对其进行标注。不应保留对该对象的引用；在 [describeSemanticsConfiguration] 调用的上下文之外修改它（例如作为异步计算的结果），最好的情况下不会有任何实际效果，最坏的情况下会因数据处于不一致状态而引发崩溃。

{@tool snippet}

以下代码片段会将该节点描述为一个响应点按操作的按钮。

```dart
abstract class SemanticButtonRenderObject extends RenderObject {
  @override
  void describeSemanticsConfiguration(SemanticsConfiguration config) {
    super.describeSemanticsConfiguration(config);
    config
      ..onTap = _handleTap
      ..label = 'I am a button'
      ..isButton = true;
  }

  void _handleTap() {
    // Do something.
  }
}
```

{@end-tool}

### detach

```dart
void detach()
```

将此渲染对象标记为已从其 [PipelineOwner] 分离。

通常只应由 [parent] 的 [detach] 调用，也可由 [owner] 用于将树的根节点标记为已分离。

有子级的子类应重写此方法，在调用继承方法（即 `super.detach()`）之后，将其所有子级都 [detach]。

### dispose

```dart
void dispose()
```

释放此渲染对象持有的所有资源。

创建某个 RenderObject 的一方负责释放它。如果此渲染对象直接创建了任何子级，也必须在此方法中释放这些子级。它不得释放由其他对象（例如 [RenderObjectElement]）创建的子级，那些子级会在该元素卸载时被释放，如果该元素被移动到树的其他部分，这个时机可能会延后。

此方法的实现必须以调用继承方法（即 `super.dispose()`）结尾。

调用 dispose 后，该对象将不可再用。

### dropChild

```dart
void dropChild(RenderObject child)
```

当子类决定某个渲染对象不再是自己的子级时调用此方法。

仅供子类在修改其子级列表时使用。在其他情况下调用它会导致树的状态不一致，并可能引发崩溃。

### getTransformTo

```dart
Matrix4 getTransformTo(RenderObject? target)
```

{@template flutter.rendering.RenderObject.getTransformTo}
将从此 [RenderObject] 到 `target` [RenderObject] 的绘制变换应用出来。

返回一个矩阵，将本地绘制坐标系映射到 `target` 的坐标系；如果无法计算出该绘制变换，则返回 [Matrix4.zero]。

当 `target` 与此 [RenderObject] 不在同一棵渲染树中时，此方法会抛出异常，因为此时的行为是未定义的。

此方法会忽略 [RenderObject.paintsChild]。这意味着即使此 [RenderObject] 或 `target` 当前不可见，它仍会尝试计算绘制变换。

如果 `target` 为 null，此方法会返回一个将本地绘制坐标系映射到 [PipelineOwner.rootNode] 坐标系的矩阵。
{@endtemplate}

对于由 [RendererBinding] 拥有的渲染树（即设备上显示的主渲染树），这意味着此方法会映射到以逻辑像素表示的全局坐标系。要得到物理像素，可使用 [RenderView] 的 [applyPaintTransform] 对坐标做进一步变换。

### handleEvent

```dart
void handleEvent(PointerEvent event, covariant HitTestEntry entry)
```

override
重写此方法以处理命中此渲染对象的指针事件。

### invokeLayoutCallback

```dart
void invokeLayoutCallback(LayoutCallback<T> callback)
```

允许对此对象的子级列表（及任何后代）进行修改，也允许修改与此对象由同一个 [PipelineOwner] 拥有的渲染树中的任何其他脏节点。`callback` 参数会被同步调用，且只有在该回调执行期间才允许进行这些修改。

这样做是为了允许在布局期间按需构建子级列表（例如基于该对象的尺寸），并允许在此过程中将节点移动到树的其他位置（例如处理 [GlobalKey] 重新挂载的情况），同时仍能确保任何特定节点每帧只被布局一次。

调用此函数会禁用一些旨在捕获常见 bug 的断言。因此，通常不建议使用此函数。

此函数只能在布局期间调用。

### layout

```dart
void layout(Constraints constraints, {bool parentUsesSize = false})
```

计算此渲染对象的布局。

此方法是父级要求其子级更新布局信息的主要入口点。父级传入一个约束对象，告知子级哪些布局是被允许的。子级必须遵守给定的约束。

如果父级要读取子级布局期间计算出的信息，父级必须为 `parentUsesSize` 传入 true。在这种情况下，每当子级被标记为需要布局时，父级也会被标记为需要布局，因为父级的布局信息依赖于子级的布局信息。如果父级对 `parentUsesSize` 使用默认值（false），子级可以（在给定约束范围内）改变其布局信息而无需通知父级。

子类不应直接重写 [layout]，而应重写 [performResize] 和/或 [performLayout]。[layout] 方法会将实际工作委托给 [performResize] 和 [performLayout]。

父级的 [performLayout] 方法应无条件地对其所有子级调用 [layout]。如果子级不需要做任何工作来更新其布局信息，提前返回是 [layout] 方法自身（如这里实现的那样）的职责。

### markNeedsCompositedLayerUpdate

```dart
void markNeedsCompositedLayerUpdate()
```

将此渲染对象标记为其组合图层上的某个属性已发生变化。

拥有组合图层（即 [isRepaintBoundary] 为 true）的渲染对象，可以更新该组合图层的属性而无需重绘其子级。如果此渲染对象是重绘边界，但尚未为其创建组合图层，此方法则会转而将最近的重绘边界父级标记为需要绘制。

如果对一个不是重绘边界、或是重绘边界但尚未合成的渲染对象调用此方法，效果等同于调用 [markNeedsPaint]。

另请参阅：

- [RenderOpacity]，在其不透明度更新时使用此方法，只更新图层不透明度而不重绘子级。

### markNeedsCompositingBitsUpdate

```dart
void markNeedsCompositingBitsUpdate()
```

将此渲染对象的合成状态标记为脏。

调用此方法表示 [needsCompositing] 的值需要在下一次 [PipelineOwner.flushCompositingBits] 引擎阶段重新计算。

当子树发生变化时，我们需要重新计算自己的 [needsCompositing] 位，部分祖先节点也需要这样做（以防我们的变化会导致它们的值发生变化）。为此，[adoptChild] 和 [dropChild] 会调用此方法，并在必要时由此方法调用父级的同名方法，如此逐级向上遍历，标记所有需要更新的节点。

此方法不会安排渲染帧，因为不可能只有合成位发生变化——总会有其他因素已经为我们安排了一帧。

### markNeedsLayout

```dart
void markNeedsLayout()
```

将此渲染对象的布局信息标记为脏，并根据该对象是否为重新布局边界，分别向其 [PipelineOwner] 注册该对象，或转交给父级处理。

## 背景

我们不会在渲染对象被写入时立即更新其布局信息，而是将布局信息标记为脏，从而安排一次视觉更新。作为视觉更新的一部分，渲染流水线会更新该渲染对象的布局信息。

这种机制将布局工作批量处理，使得多次连续的写入被合并，从而消除冗余计算。

如果某个渲染对象的父级表示，它在计算自身布局信息时会用到某个渲染对象子级的尺寸，那么对该子级调用此函数时，也会将父级标记为需要布局。在这种情况下，由于父级和子级都需要重新计算布局，管线所有者只会收到关于父级的通知；当父级被布局时，它会调用子级的 [layout] 方法，因此子级也会随之被布局。

一旦对某个渲染对象调用了 [markNeedsLayout]，该渲染对象的 [debugNeedsLayout] 就会返回 true，直到管线所有者对该渲染对象调用 [layout] 之后才会变化。

## 特殊情况

[RenderObject] 的某些子类，尤其是 [RenderBox]，还存在其他需要在子级变脏时通知父级的情形（例如子级的固有尺寸或基线发生了变化）。这类子类会重写 markNeedsLayout：在正常情况下调用 `super.markNeedsLayout()`；在父级也需要与子级一起被布局的情况下，则调用 [markParentNeedsLayout]。

如果 [sizedByParent] 发生了变化，应调用 [markNeedsLayoutForSizedByParentChange] 而不是 [markNeedsLayout]。

### markNeedsLayoutForSizedByParentChange

```dart
void markNeedsLayoutForSizedByParentChange()
```

将此渲染对象的布局信息标记为脏（与 [markNeedsLayout] 类似），并额外处理 [sizedByParent] 值发生变化时所需的必要工作。

只要 [sizedByParent] 可能发生了变化，就应调用此方法。

只有在 [parent] 不为 null 时才应调用此方法。

### markNeedsPaint

```dart
void markNeedsPaint()
```

将此渲染对象标记为其视觉外观已发生变化。

我们不会在写入时立即更新此渲染对象的显示列表，而是将该渲染对象标记为需要绘制，从而安排一次视觉更新。作为视觉更新的一部分，渲染流水线会给此渲染对象一个更新其显示列表的机会。

这种机制将绘制工作批量处理，使得多次连续的写入被合并，从而消除冗余计算。

一旦对某个渲染对象调用了 [markNeedsPaint]，该渲染对象的 [debugNeedsPaint] 就会返回 true，直到管线所有者对该渲染对象调用 [paint] 之后才会变化。

另请参阅：

- [RepaintBoundary]，用于将一段渲染对象子树限定到其自己的图层，从而限制 [markNeedsPaint] 必须标记为脏的节点数量。

### markNeedsSemanticsUpdate

```dart
void markNeedsSemanticsUpdate()
```

将此节点标记为需要更新其语义描述。

每当此 [RenderObject] 由 [describeSemanticsConfiguration] 标注的语义配置发生任何变化时，都必须调用此方法以更新语义树。

### markParentNeedsLayout

```dart
void markParentNeedsLayout()
```

将此渲染对象的布局信息标记为脏，然后转交给父级处理。

此函数只应在子类的 [markNeedsLayout] 或 [markNeedsLayoutForSizedByParentChange] 实现中调用，这些子类引入了需要将脏布局的处理转交给父级的更多情形。详情参见 [markNeedsLayout]。

只有在 [parent] 不为 null 时才应调用此方法。

### paint

```dart
void paint(PaintingContext context, Offset offset)
```

在给定的偏移量处，将此渲染对象绘制到给定的上下文中。

子类应重写此方法，为自己提供视觉外观。该渲染对象的本地坐标系与上下文画布的坐标系轴对齐，该渲染对象本地原点（即 x=0、y=0）位于上下文画布中给定的偏移量处。

不要直接调用此函数。如果你想绘制自己，应改为调用 [markNeedsPaint] 来安排对此函数的调用。如果你想绘制自己的某个子级，应在给定的 `context` 上调用 [PaintingContext.paintChild]。

在绘制你的某个子级时（通过在给定上下文上调用绘制子级的函数），该上下文所持有的当前画布可能会发生变化，因为绘制子级前后的绘制操作可能需要被记录在不同的组合图层上。

### paintsChild

```dart
bool paintsChild(covariant RenderObject child)
```

如果调用 [paint]，给定的子级是否会被绘制。

某些 RenderObject 在被配置为不产生任何可见效果时，会跳过对其子级的绘制。例如，`offstage` 属性设为 true 的 [RenderOffstage]，或不透明度值设为零的 [RenderOpacity]。

在这些情况下，父级仍可能在 [applyPaintTransform] 中提供一个非零矩阵，以告知调用方：如果该子级真的被绘制，它将被绘制在何处。或者，如果父级本来就无法为该子级确定一个有效的矩阵、因而无法有意义地确定子级将被绘制在何处，它也可以提供一个清零的矩阵。

### performLayout

```dart
void performLayout()
```

执行为此渲染对象计算布局的工作。

不要直接调用此函数：请改为调用 [layout]。当此渲染对象在布局期间确实有工作要做时，[layout] 会调用此函数。父级提供的布局约束可通过 [constraints] 获取器获得。

如果 [sizedByParent] 为 true，那么此函数不应实际改变此渲染对象的尺寸，而应改由 [performResize] 完成这项工作。如果 [sizedByParent] 为 false，那么此函数应同时改变此渲染对象的尺寸，并指示其子级进行布局。

在实现此函数时，你必须对每个子级调用 [layout]；如果你的布局信息依赖于子级的布局信息，则应为 parentUsesSize 传入 true。为 parentUsesSize 传入 true 可确保当子级经历布局时，此渲染对象也会经历布局。否则，子级可以改变其布局信息而无需通知此渲染对象。

一些特殊的 [RenderObject] 子类（例如 [OverlayPortal.overlayChildLayoutBuilder] 所使用的那个）会在其 [performLayout] 实现中调用 [applyPaintTransform]。为确保这类 [RenderObject] 获得最新的绘制变换，[RenderObject] 子类通常应在此方法中（而不是在 [paint] 中）更新绘制变换（即 [applyPaintTransform] 所报告的变换）。

### performResize

```dart
void performResize()
```

{@template flutter.rendering.RenderObject.performResize}
仅使用约束来更新渲染对象的尺寸。

不要直接调用此函数：请改为调用 [layout]。当此渲染对象在布局期间确实有工作要做时，[layout] 会调用此函数。父级提供的布局约束可通过 [constraints] 获取器获得。

此函数只有在 [sizedByParent] 为 true 时才会被调用。
{@endtemplate}

将 [sizedByParent] 设为 true 的子类应重写此方法以计算自身的尺寸。[RenderBox] 的子类应考虑改为重写 [RenderBox.computeDryLayout]。

### reassemble

```dart
void reassemble()
```

使以给定 [RenderObject] 为根的整棵子树被标记为需要进行布局、绘制等操作，以便让热重载的效果得以呈现，或者让更改某个全局调试标志（例如 [debugPaintSizeEnabled]）的效果得以应用。

此方法由 [RendererBinding] 在响应 `ext.flutter.reassemble` 钩子时调用；当应用代码发生变化时，开发工具会使用该钩子，使组件树能够采纳任何已变化的实现。

此操作开销较大，除开发期间外不应调用。

另请参阅：

- [BindingBase.reassembleApplication]

### redepthChild

```dart
void redepthChild(RenderObject child)
```

调整给定 [child] 的 [depth]，使其大于此节点自身的 [depth]。

只应在 [redepthChildren] 的重写实现中调用此方法。

### redepthChildren

```dart
void redepthChildren()
```

调整此节点子级（如果有的话）的 [depth]。

有子节点的子类应重写此方法，为每个子级调用 [redepthChild]。不要直接调用此方法。

### replaceRootLayer

```dart
void replaceRootLayer(OffsetLayer rootLayer)
```

替换该图层。这仅对渲染对象子树的根节点（即调用 [scheduleInitialPaint] 时所针对的那个对象）有效。

例如，当设备像素比发生变化时，可能会调用此方法。

### scheduleInitialLayout

```dart
void scheduleInitialLayout()
```

通过安排第一次布局来引导渲染流水线。

要求此渲染对象已附加，且此渲染对象是渲染树的根节点。

关于此函数的使用示例，参见 [RenderView]。

### scheduleInitialPaint

```dart
void scheduleInitialPaint(ContainerLayer rootLayer)
```

通过安排第一次绘制来引导渲染流水线。

要求此渲染对象已附加，是渲染树的根节点，且拥有一个组合图层。

关于此函数的使用示例，参见 [RenderView]。

### scheduleInitialSemantics

```dart
void scheduleInitialSemantics()
```

通过将此节点标记为需要语义更新，来引导语义报告机制。

要求此渲染对象已附加，且是渲染树的根节点。

关于此函数的使用示例，参见 [RendererBinding]。

### sendSemanticsEvent

```dart
void sendSemanticsEvent(SemanticsEvent semanticsEvent)
```

发送一个与此渲染对象的 [SemanticsNode] 关联的 [SemanticsEvent]。

如果此渲染对象没有语义信息，则会使用第一个拥有非 null 语义节点的父级渲染对象。

如果语义功能被禁用，则不会分派任何事件。

关于该行为的完整描述，参见 [SemanticsNode.sendEvent]。

### setupParentData

```dart
void setupParentData(covariant RenderObject child)
```

重写此方法，为你的子级正确设置父数据。

你可以在子级被添加到父级的子级列表之前调用此函数，为该子级设置父数据。

### showOnScreen

```dart
void showOnScreen({
  RenderObject? descendant,
  Rect? rect,
  Duration duration = Duration.zero,
  Curve curve = Curves.ease,
})
```

尝试使此对象或某个后代 [RenderObject]（的一部分）在屏幕上可见。

如果提供了 `descendant`，则会使该 [RenderObject] 可见。如果省略 `descendant`，则会使此 [RenderObject] 可见。

可选的 `rect` 参数描述该 [RenderObject] 的哪个区域应显示在屏幕上。如果 `rect` 为 null，则会显示整个 [RenderObject]（由其 [paintBounds] 定义）。如果提供了 `descendant` 参数，`rect` 参数会按其坐标系解释；否则按此 [RenderObject] 的坐标系解释。

可以将 `duration` 参数设为非零值，以按 `curve` 定义的动画方式将目标对象带入屏幕。

另请参阅：

- [RenderViewportBase.showInViewport]，[RenderViewportBase] 和 [SingleChildScrollView] 都将此方法委托给它。

### toStringDeep

```dart
String toStringDeep({
  String prefixLineOne = '',
  String? prefixOtherLines = '',
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
  int wrapWidth = 65,
})
```

override
返回以此节点为根的树的描述。如果提供了 prefix 参数，输出中的每一行都会带上该字符串作为前缀。

### toStringShallow

```dart
String toStringShallow({
  String joiner = ', ',
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
})
```

override
返回该渲染对象的单行详细描述。这个描述通常会比较长。

它包含的关于此 RenderObject 的信息与 [toStringDeep] 给出的相同，但不会递归到任何子级。

### toStringShort

```dart
String toStringShort()
```

override
返回一个人类可理解的名称。

### updateCompositedLayer

```dart
OffsetLayer updateCompositedLayer({
  required covariant OffsetLayer? oldLayer,
})
```

更新此渲染对象拥有的组合图层。

当 [isRepaintBoundary] 为 true 时，框架会调用此方法。

如果 [oldLayer] 为 `null`，此方法必须返回一个新的 [OffsetLayer]（或其子类型）。如果 [oldLayer] 不为 `null`，则此方法必须复用所提供的图层实例——在这种情况下创建新图层是错误的。当渲染对象被释放，或它不再是重绘边界时，框架会释放该图层。

[OffsetLayer.offset] 属性由框架管理，此方法不得更新它。

如果需要更新组合图层的某个属性，渲染对象必须调用 [markNeedsCompositedLayerUpdate]，这会安排调用此方法而不重绘子级。如果此组件既被标记为需要绘制、又被标记为需要更新组合图层，此方法只会被调用一次。

### visitChildren

```dart
void visitChildren(RenderObjectVisitor visitor)
```

对此渲染对象的每个直接子级调用 visitor。

在有子级的子类中重写此方法，为每个子级调用该 visitor。

### visitChildrenForSemantics

```dart
void visitChildrenForSemantics(RenderObjectVisitor visitor)
```

在收集此节点的语义信息时调用。

该实现必须按绘制顺序返回子级，同时跳过所有与语义无关的子级（例如因为它们不可见）。

默认实现镜像了 [visitChildren] 的行为（该行为应遍历所有子级）。
