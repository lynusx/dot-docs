---
title: RenderBox
slug: RenderBox-class
---

二维笛卡尔坐标系中的渲染对象。

每个盒的 [size] 由宽度和高度表示。每个盒都有自己的坐标系，其左上角位于 (0, 0)。因此盒的右下角位于 (width, height)。盒包含左上角在内的所有点，一直延伸到（但不包括）右下角。

盒布局通过沿渲染树向下传递 [BoxConstraints] 对象来完成。盒约束为子级的宽度和高度设定了最小值和最大值。在确定自身尺寸时，子级必须遵守父级给定的约束。

这套协议足以表达许多常见的盒布局数据流。例如，要实现宽度决定高度（width-in-height-out）的数据流，可以调用子级的 [layout] 函数，传入一组宽度为紧约束的盒约束（并为 parentUsesSize 传入 true）。在子级确定其高度后，再用子级的高度来确定自己的尺寸。

## 编写 RenderBox 子类

如果要描述新的布局模型、新的绘制模型、新的命中测试模型或新的语义模型，同时仍处于 [RenderBox] 协议所定义的笛卡尔空间中，就应该实现一个新的 [RenderBox] 子类。

如果要创建新的协议，应考虑改为继承 [RenderObject]。

### 新 RenderBox 子类的构造函数与属性

构造函数通常会为类的每个属性接受一个命名参数。该值随后被赋给类的一个私有字段，构造函数会断言其正确性（例如，如果该值不应为 null，就断言它不为 null）。

属性通常呈现为如下形式的 getter/setter/字段组：

```dart
AxisDirection get axis => _axis;
AxisDirection _axis = AxisDirection.down; // or initialized in constructor
set axis(AxisDirection value) {
  if (value == _axis) {
    return;
  }
  _axis = value;
  markNeedsLayout();
}
```

如果布局用到了该属性，setter 通常以调用 [markNeedsLayout] 结尾；如果只有绘制函数用到该属性，则以调用 [markNeedsPaint] 结尾。（不需要同时调用两者，因为 [markNeedsLayout] 隐含了 [markNeedsPaint]。）

布局和绘制的开销都应视为昂贵；应谨慎调用 [markNeedsLayout] 或 [markNeedsPaint]。只有在布局（或绘制）确实发生了变化时才应调用它们。

### 子级

如果某个渲染对象是叶子节点，即它不能有任何子级，可以忽略本节。（叶子渲染对象的例子有 [RenderImage] 和 [RenderParagraph]。）

对于有子级的渲染对象，存在四种可能的场景：

- 单个 [RenderBox] 子级。在这种场景下，可以考虑继承 [RenderProxyBox]（如果渲染对象的尺寸与子级一致）或 [RenderShiftedBox]（如果子级比盒本身小，且盒会在自身内部对齐子级）。

- 单个子级，但它不是 [RenderBox]。使用 [RenderObjectWithChildMixin] 混入。

- 单个子级列表。使用 [ContainerRenderObjectMixin] 混入。

- 更复杂的子级模型。

#### 使用 RenderProxyBox

默认情况下，[RenderProxyBox] 渲染对象会将自身尺寸调整为与子级一致，如果没有子级则尽可能小；它会将所有命中测试和绘制都转交给子级，本征尺寸和基线测量同样也会转交给子级。

[RenderProxyBox] 的子类只需要重写 [RenderBox] 协议中真正相关的部分。例如，[RenderOpacity] 只重写了 paint 方法（以及反映 paint 方法行为的 [alwaysNeedsCompositing]，还有 [visitChildrenForSemantics] 方法，以便在子级不可见时将其对无障碍工具隐藏），并新增了一个 [RenderOpacity.opacity] 字段。

[RenderProxyBox] 假设子级的尺寸与父级相同，且位于 0,0 位置。如果情况并非如此，则应改用 [RenderShiftedBox]。

有关继承自 [RenderProxyBox] 的示例，请参阅 [proxy_box.dart](https://github.com/flutter/flutter/blob/main/packages/flutter/lib/src/rendering/proxy_box.dart)。

#### 使用 RenderShiftedBox

默认情况下，[RenderShiftedBox] 的行为与 [RenderProxyBox] 很相似，但不假设子级位于 0,0 位置（而是使用记录在子级 [parentData] 字段中的实际位置），并且不提供默认的布局算法。

有关继承自 [RenderShiftedBox] 的示例，请参阅 [shifted_box.dart](https://github.com/flutter/flutter/blob/main/packages/flutter/lib/src/rendering/shifted_box.dart)。

#### 子级的种类与子级特定数据

[RenderBox] 的子级不一定要是 [RenderBox]。可以为 [RenderBox] 的子级使用 [RenderObject] 的其他子类。参见 [RenderObject] 处的讨论。

子级可以拥有由父级持有、但存储在子级上的附加数据，这通过 [parentData] 字段实现。用于该数据的类必须继承自 [ParentData]。当子级被附加时，[setupParentData] 方法用于初始化子级的 [parentData] 字段。

按照惯例，拥有 [RenderBox] 子级的 [RenderBox] 对象使用 [BoxParentData] 类，该类具有一个 [BoxParentData.offset] 字段，用于存储子级相对于父级的位置。（[RenderProxyBox] 不需要这个偏移量，因此是这条惯例的例外。）

#### 使用 RenderObjectWithChildMixin

如果渲染对象有单个子级，但它不是 [RenderBox]，那么可以使用 [RenderObjectWithChildMixin] 类，这是一个能处理管理子级所需样板代码的混入。

这是一个带有一个类型参数（子级的类型）的泛型类。例如，如果要构建一个接受单个 `RenderBar` 子级的 `RenderFoo` 类，可以按如下方式使用该混入：

```dart
class RenderFoo extends RenderBox
  with RenderObjectWithChildMixin<RenderBar> {
  // ...
}
```

由于在这种情况下 `RenderFoo` 类本身仍然是 [RenderBox]，因此仍需实现 [RenderBox] 的布局算法，以及本征尺寸和基线等特性、绘制和命中测试。

#### 使用 ContainerRenderObjectMixin

如果一个渲染盒可以有多个子级，则可以使用 [ContainerRenderObjectMixin] 混入来处理样板代码。它使用链表来建模子级，这种方式便于动态修改，也可以高效地遍历。这种模型下随机访问的效率不高；如果需要随机访问子级，请参考下一节中更复杂的子级模型。

[ContainerRenderObjectMixin] 类有两个类型参数。第一个是子级对象的类型。第二个是其 [parentData] 的类型。用于 [parentData] 的类本身必须混入了 [ContainerParentDataMixin] 类；[ContainerRenderObjectMixin] 正是在这里存储链表的。[ParentData] 类可以继承 [ContainerBoxParentData]；这本质上就是 [BoxParentData] 混入了 [ContainerParentDataMixin]。例如，如果 `RenderFoo` 类想要拥有一个 [RenderBox] 子级的链表，可以按如下方式创建 `FooParentData` 类：

```dart
class FooParentData extends ContainerBoxParentData<RenderBox> {
  // (any fields you might need for these children)
}
```

在 [RenderBox] 中使用 [ContainerRenderObjectMixin] 时，应考虑混入 [RenderBoxContainerDefaultsMixin]，它提供了一组工具方法，实现了 [RenderBox] 协议中的常见部分（例如绘制子级）。

因此，`RenderFoo` 类的声明看起来会是这样：

```dart
// continuing from previous example...
class RenderFoo extends RenderBox with
  ContainerRenderObjectMixin<RenderBox, FooParentData>,
  RenderBoxContainerDefaultsMixin<RenderBox, FooParentData> {
  // ...
}
```

在遍历子级时（例如在布局过程中），常用如下模式（此处假设所有子级都是 [RenderBox] 对象，且此渲染对象的子级 [parentData] 字段使用 `FooParentData` 对象）：

```dart
// continuing from previous example...
RenderBox? child = firstChild;
while (child != null) {
  final FooParentData childParentData = child.parentData! as FooParentData;
  // ...operate on child and childParentData...
  assert(child.parentData == childParentData);
  child = childParentData.nextSibling;
}
```

#### 更复杂的子级模型

渲染对象可以拥有更复杂的模型，例如以枚举为键的子级映射、可高效随机访问的二维子级网格，或多个子级列表等。如果渲染对象的模型无法由上述混入处理，就必须实现 [RenderObject] 的子级协议，具体如下：

- 每当移除一个子级时，对该子级调用 [dropChild]。

- 每当添加一个子级时，对该子级调用 [adoptChild]。

- 实现 [attach] 方法，使其对每个子级调用 [attach]。

- 实现 [detach] 方法，使其对每个子级调用 [detach]。

- 实现 [redepthChildren] 方法，使其对每个子级调用 [redepthChild]。

- 实现 [visitChildren] 方法，使其对每个子级调用其参数指定的函数，通常按绘制顺序（从最底层到最顶层）。

- 实现 [debugDescribeChildren]，使其为每个子级输出一个 [DiagnosticsNode]。

实现上述七个要点，基本就是前述两个混入所做的全部事情。

### 布局

[RenderBox] 类实现了布局算法。它们会收到一组约束，并根据这些约束以及可能拥有的其他输入（例如它们的子级或属性）来确定自身尺寸。

在实现 [RenderBox] 子类时，必须做出一个选择：它是完全根据约束来确定自身尺寸，还是会使用其他信息来确定自身尺寸？完全根据约束确定尺寸的一个例子是让自身增长以填满父级。

完全根据约束确定尺寸能让系统进行一些重要的优化。采用这种方式的类应重写 [sizedByParent] 使其返回 true，然后重写 [computeDryLayout]，仅使用约束来计算 [Size]，例如：

```dart
@override
bool get sizedByParent => true;

@override
Size computeDryLayout(BoxConstraints constraints) {
  return constraints.smallest;
}
```

否则，尺寸在 [performLayout] 函数中设置。

[performLayout] 函数是渲染盒（在非 [sizedByParent] 的情况下）决定自身应为何种 [size]、以及决定子级应处于何种位置的地方。

#### RenderBox 子级的布局

[performLayout] 函数应对每个（盒）子级调用其 [layout] 函数，并传入一个 [BoxConstraints] 对象，描述子级可以在其中渲染的约束。传入紧约束（参见 [BoxConstraints.isTight]）能让渲染库应用一些优化，因为它知道如果约束是紧约束，子级的尺寸就不会改变，即使子级本身的布局发生了变化。

如果 [performLayout] 函数会使用子级的尺寸来影响布局的其他方面——例如渲染盒根据子级调整自身尺寸，或根据若干子级的尺寸来定位它们——那么它必须为子级的 [layout] 函数指定 `parentUsesSize` 参数，并将其设为 true。

该标志会关闭一些优化；不依赖子级尺寸的算法效率会更高。（特别是，依赖子级的 [size] 意味着，如果子级被标记为需要布局，父级也很可能会被标记为需要布局，除非父级传给子级的 [constraints] 是紧约束。）

对于不继承自 [RenderProxyBox] 的 [RenderBox] 类，一旦完成子级布局，还应通过设置每个子级 [parentData] 对象的 [BoxParentData.offset] 字段来定位它们。

#### 非 RenderBox 子级的布局

[RenderBox] 的子级不一定是 [RenderBox]。如果它们使用其他协议（如 [RenderObject] 处所讨论的），那么父级传入的将不是 [BoxConstraints]，而是相应的 [Constraints] 子类，父级读取的也不再是子级的尺寸，而是该布局协议下 [layout] 的输出。`parentUsesSize` 标志仍用于指示父级是否会读取该输出，如果子级具有紧约束（由 [Constraints.isTight] 定义），优化依然会生效。

### 绘制

要描述渲染盒如何绘制，需实现 [paint] 方法。该方法会收到一个 [PaintingContext] 对象和一个 [Offset]。绘制上下文提供了影响图层树的方法，还有一个 [PaintingContext.canvas]，可用于添加绘制命令。canvas 对象不应在多次调用 [PaintingContext] 的方法之间被缓存；每次调用 [PaintingContext] 上的方法时，canvas 都有可能改变身份。offset 指定了盒左上角在 [PaintingContext.canvas] 坐标系中的位置。

要在 canvas 上绘制文本，使用 [TextPainter]。

要向 canvas 绘制图像，使用 [paintImage] 方法。

如果 [RenderBox] 使用了 [PaintingContext] 上会引入新图层的方法，则应重写 [alwaysNeedsCompositing] getter 并将其设为 true。如果该对象有时需要、有时不需要，则该 getter 可以在某些情况下返回 true，在另一些情况下返回 false。在这种情况下，每当返回值将要改变时，都应调用 [markNeedsCompositingBitsUpdate]。（当添加或移除子级时，这一操作会自动完成，因此如果 [alwaysNeedsCompositing] 这个 getter 只根据子级的有无而改变取值，就不需要显式调用它。）

只要对象上发生的任何变化会导致 [paint] 方法绘制出不同的内容（但不会导致布局改变），该对象就应调用 [markNeedsPaint]。

#### 绘制子级

[paint] 方法的 `context` 参数有一个 [PaintingContext.paintChild] 方法，应对每个需要绘制的子级调用它。调用时应传入对该子级的引用，以及一个表示子级相对父级位置的 [Offset]。

如果 [paint] 方法在绘制子级之前对绘制上下文应用了变换（或者更一般地说，在自身收到的偏移量之外额外施加了偏移量），那么也应重写 [applyPaintTransform] 方法。该方法必须以与其在绘制给定子级之前对绘制上下文和偏移量所做变换相同的方式来调整传入的矩阵。[globalToLocal] 和 [localToGlobal] 方法都用到了这一点。

#### 命中测试

渲染盒的命中测试由 [hitTest] 方法实现。该方法的默认实现会转交给 [hitTestSelf] 和 [hitTestChildren]。在实现命中测试时，可以选择重写这两个后置方法，也可以不管它们、直接重写 [hitTest]。

[hitTest] 方法本身接受一个 [Offset]，如果该对象或其某个子级吸收了此次命中（从而阻止此对象下方的对象被命中），必须返回 true；如果命中可以继续传递到该对象下方的其他对象，则返回 false。

对于每个子级 [RenderBox]，应使用相同的 [HitTestResult] 参数、并将点变换到子级的坐标空间（方式与 [applyPaintTransform] 方法相同）后，调用子级的 [hitTest] 方法。默认实现会转交给 [hitTestChildren] 来调用子级。[RenderBoxContainerDefaultsMixin] 提供了一个 [RenderBoxContainerDefaultsMixin.defaultHitTestChildren] 方法，它在假设子级都是轴对齐、未经变换、且按 [parentData] 的 [BoxParentData.offset] 字段定位的前提下完成这一操作；更复杂的盒可以相应地重写 [hitTestChildren]。

如果对象被命中，那么它还应将自身添加到作为 [hitTest] 方法参数传入的 [HitTestResult] 对象中，使用 [HitTestResult.add]。默认实现会转交给 [hitTestSelf] 来判断该盒是否被命中。如果对象在子级能够添加自身之前就添加了自身，效果就相当于该对象位于子级之上；如果在子级之后添加，效果就相当于位于子级之下。添加到 [HitTestResult] 对象的条目应使用 [BoxHitTestEntry] 类。这些条目随后由系统按添加顺序遍历，对每个条目都会调用目标的 [handleEvent] 方法，并传入该 [HitTestEntry] 对象。

命中测试不能依赖于绘制已经发生。

### 语义

要让渲染盒具有无障碍能力，需实现 [describeApproximatePaintClip]、[visitChildrenForSemantics] 和 [describeSemanticsConfiguration] 方法。对于只影响布局的对象，默认实现已经足够，但代表可交互组件或信息（图表、文本、图像等）的节点应提供更完整的实现。更多信息请参阅这些成员的文档。

### 本征尺寸与基线

布局、绘制、命中测试和语义协议是所有渲染对象共有的。[RenderBox] 对象还必须实现另外两个协议：本征尺寸和基线测量。

实现本征尺寸涉及四个方法，用于计算盒的最小和最大本征宽度、高度。这些方法的文档详细讨论了相应协议：[computeMinIntrinsicWidth]、[computeMaxIntrinsicWidth]、[computeMinIntrinsicHeight]、[computeMaxIntrinsicHeight]。

如果重写了这些方法中的任何一个，请务必在单元测试中将 [debugCheckIntrinsicSizes] 设为 true，这会添加额外的检查以帮助验证实现是否正确。

此外，如果盒有任何子级，就必须实现 [computeDistanceToActualBaseline]。[RenderProxyBox] 提供了一个转发给子级的简单实现；[RenderShiftedBox] 提供的实现会按子级相对父级的位置对子级的基线信息做偏移。如果没有继承自这两个类中的任何一个，则必须自行实现该算法。

## 实例属性

### constraints

override
无 setter
最近一次从父级收到的盒约束。

### hasSize

无 setter
此渲染对象是否已完成布局并拥有 [size]。

### paintBounds

override
无 setter
返回一个包含此盒所绘制的全部像素的矩形。

绘制边界可能比 [size]（即此盒在布局期间占用的空间大小）更大或更小。例如，如果此盒投下了阴影，该阴影可能会延伸到布局期间分配给此盒的空间之外。

绘制边界用于确定此盒绘制所需缓冲区的大小。如果盒尝试在其绘制边界之外绘制，可能没有足够的内存来表示该盒的视觉外观，从而导致未定义的行为。

返回的绘制边界处于此盒的本地坐标系中。

### size

无 setter
布局期间计算出的此渲染盒的尺寸。

只要此对象被标记为需要布局，此值就是过期的。在 [performLayout] 期间，除非在调用子级的 [layout] 函数时为 parentUsesSize 传入了 true，否则不要读取子级的尺寸。

盒的尺寸只应在盒的 [performLayout] 或 [performResize] 函数中设置。如果希望在这些函数之外更改盒的尺寸，应改为调用 [markNeedsLayout] 来安排对该盒的一次布局。

### size

在调试模式下设置尺寸会触发对渲染盒的一些分析，具体由 [debugAssertDoesMeetConstraints] 实现，包括调用本征尺寸相关方法并检查它们是否满足特定的不变式。

## 实例方法

### applyPaintTransform

```dart
void applyPaintTransform(RenderObject child, Matrix4 transform)
```

override
将从父级坐标系到此盒坐标系的变换乘入给定的变换中。

此函数用于在各个盒之间转换坐标系。在绘制过程中应用了变换的子类应重写此函数，以将这些变换纳入计算。

[RenderBox] 的实现负责根据布局期间确定、并存储在子级 [parentData] 的 [BoxParentData.offset] 字段中的位置来调整矩阵。

### computeDistanceToActualBaseline

```dart
double? computeDistanceToActualBaseline(TextBaseline baseline)
```

返回从盒位置的 y 坐标到盒内容中第一条给定基线的 y 坐标之间的距离（如果存在的话），否则返回 null。

不要直接调用此函数。如果需要在 [performLayout] 或 [paint] 的调用过程中获知某个子级的基线，请调用 [getDistanceToBaseline]。

子类应重写此方法以提供其基线的距离。实现此方法时，通常有三种策略：

- 对于使用 [ContainerRenderObjectMixin] 子级模型的类，可以考虑混入 [RenderBoxContainerDefaultsMixin] 类，并使用 [RenderBoxContainerDefaultsMixin.defaultComputeDistanceToFirstActualBaseline]。

- 对于自行定义特定基线的类，直接返回该值。

- 对于希望将计算转交给某个子级的类，对该子级调用 [getDistanceToActualBaseline]（不是 [computeDistanceToActualBaseline]，即内部实现；也不是 [getDistanceToBaseline]，即此 API 的公共入口）。

### computeDryBaseline

```dart
double? computeDryBaseline(
  covariant BoxConstraints constraints,
  TextBaseline baseline,
)
```

计算 [getDryBaseline] 返回的值。

此方法仅供重写，不应直接调用。要获取此 [RenderBox] 在给定 `constraints` 下的推测基线位置，请改为调用 [getDryBaseline]。

方法名中的 "dry" 意味着该实现在被调用时不得产生可观察的副作用。例如，它不得改变 [RenderBox] 的 [size]，也不得改变其子级的绘制偏移量，否则会导致在调用 [paint] 时出现界面变化，或在调用 [hitTest] 时出现命中测试行为的变化。此外，访问此 [RenderBox] 或子级 [RenderBox]es 的当前布局（包括访问 [size] 或 `child.size`）通常表明实现中存在错误，因为当前布局通常是使用一组与作为第一个参数传入的 `constraints` 不同的 [BoxConstraints] 计算出来的。要在此方法的实现中获取此 [RenderBox] 或子级 [RenderBox] 的尺寸，请改用 [getDryLayout] 方法。

该实现必须返回一个值，表示在给定 `constraints` 下，从盒顶部到盒内容第一条基线的距离；如果此 [RenderBox] 在完全相同的状态下以完全相同的 `constraints` 被布局，这个值应与 [RenderBox.computeDistanceToActualBaseline] 返回的值完全一致；如果 [RenderBox] 没有基线，则应返回 `null`。

并非所有 [RenderBox]es 都支持 dry 基线计算。例如，要计算 [LayoutBuilder] 的 dry 基线，可能需要用不同的约束调用其 `builder`，而这可能会产生副作用，例如更新组件树，从而违反 "dry" 约定。在这种情况下，[RenderBox] 必须在断言中调用 [debugCannotComputeDryLayout]，并返回一个占位的基线偏移值（例如 `null`）。

### computeDryLayout

```dart
Size computeDryLayout(covariant BoxConstraints constraints)
```

计算 [getDryLayout] 返回的值。不要直接调用此函数，而应调用 [getDryLayout]。

应在实现了 [performLayout] 或 [performResize] 的子类中重写，或在将 [sizedByParent] 设为 true 但未重写 [performResize] 时重写。此方法应返回此 [RenderBox] 在给定 [BoxConstraints] 下希望获得的 [Size]。

此方法返回的尺寸必须与 [RenderBox] 在 [performLayout]（或在 [sizedByParent] 为 true 时的 [performResize]）中为自身计算出的 [size] 相匹配。

如果此算法依赖于某个子级的尺寸，应通过该子级的 [getDryLayout] 方法获取其尺寸。

之所以称此布局为 "dry" 布局，是相对于由 [performLayout] 执行的常规 "wet" 布局而言的，因为它在给定约束下计算所需尺寸时不会改变任何内部状态。

### 无法确定尺寸的情况

存在渲染对象没有高效方式计算自身尺寸的情况。例如，尺寸可能由渲染对象无法推理的回调计算得出。

在这种情况下，实际返回一个有效答案可能是不可能的（或至少是不切实际的）。此时，该函数应在断言内部调用 [debugCannotComputeDryLayout]，并返回一个占位值 `const Size(0, 0)`。

### computeMaxIntrinsicHeight

```dart
double computeMaxIntrinsicHeight(double width)
```

计算 [getMaxIntrinsicHeight] 返回的值。不要直接调用此函数，而应调用 [getMaxIntrinsicHeight]。

应在实现了 [performLayout] 的子类中重写。应返回超过该高度后再增加高度也不会减小首选宽度的最小高度值。首选宽度是 [computeMinIntrinsicWidth] 在该高度下会返回的值。

如果布局算法严格为宽度决定高度（width-in-height-out），或者在高度不受约束时为宽度决定高度，那么此方法应返回与 [computeMinIntrinsicHeight] 在相同宽度下相同的值。

否则，应忽略 width 参数，返回值应等于或大于 [computeMinIntrinsicHeight] 返回的值。

`width` 参数永远不会为负数或 null。它可以是无限的。

此方法返回的值可能与对象实际会采用的尺寸不匹配。例如，总是使用 [BoxConstraints.biggest] 精确确定自身尺寸的 [RenderBox] 子类，其自身尺寸完全有可能大于其最大本征尺寸。

如果此算法依赖于某个子级的本征尺寸，应使用名称以 `get` 开头（而不是 `compute` 开头）的函数来获取该子级的本征尺寸。

此函数不应返回负值或无限值。

如果重写了此方法，请务必在单元测试中将 [debugCheckIntrinsicSizes] 设为 true，这会添加额外的检查以帮助验证实现是否正确。

另请参阅：

- [computeMinIntrinsicWidth]，其中有使用示例。

### computeMaxIntrinsicWidth

```dart
double computeMaxIntrinsicWidth(double height)
```

计算 [getMaxIntrinsicWidth] 返回的值。不要直接调用此函数，而应调用 [getMaxIntrinsicWidth]。

应在实现了 [performLayout] 的子类中重写。应返回超过该宽度后再增加宽度也不会减小首选高度的最小宽度值。首选高度是 [computeMinIntrinsicHeight] 在该宽度下会返回的值。

如果布局算法严格为高度决定宽度（height-in-width-out），或者在宽度不受约束时为高度决定宽度，那么此方法应返回与 [computeMinIntrinsicWidth] 在相同高度下相同的值。

否则，应忽略 height 参数，返回值应等于或大于 [computeMinIntrinsicWidth] 返回的值。

`height` 参数永远不会为负数或 null。它可以是无限的。

此方法返回的值可能与对象实际会采用的尺寸不匹配。例如，总是使用 [BoxConstraints.biggest] 精确确定自身尺寸的 [RenderBox] 子类，其自身尺寸完全有可能大于其最大本征尺寸。

如果此算法依赖于某个子级的本征尺寸，应使用名称以 `get` 开头（而不是 `compute` 开头）的函数来获取该子级的本征尺寸。

此函数不应返回负值或无限值。

如果重写了此方法，请务必在单元测试中将 [debugCheckIntrinsicSizes] 设为 true，这会添加额外的检查以帮助验证实现是否正确。

另请参阅：

- [computeMinIntrinsicWidth]，其中有使用示例。

### computeMinIntrinsicHeight

```dart
double computeMinIntrinsicHeight(double width)
```

计算 [getMinIntrinsicHeight] 返回的值。不要直接调用此函数，而应调用 [getMinIntrinsicHeight]。

应在实现了 [performLayout] 的子类中重写。应返回此盒在不裁剪的情况下、仍能正确绘制其内容所需的最小高度。

如果布局算法与上下文无关（例如始终尝试成为特定的尺寸），或者布局算法为高度决定宽度（height-in-width-out），或者布局算法同时使用了传入的高度和宽度约束（例如始终将自身调整为 [BoxConstraints.biggest]），则应忽略 `width` 参数。

如果布局算法严格为宽度决定高度（width-in-height-out），或者在高度不受约束时为宽度决定高度，则 width 参数就是应使用的宽度。

`width` 参数永远不会为负数或 null。它可以是无限的。

如果此算法依赖于某个子级的本征尺寸，应使用名称以 `get` 开头（而不是 `compute` 开头）的函数来获取该子级的本征尺寸。

此函数不应返回负值或无限值。

如果重写了此方法，请务必在单元测试中将 [debugCheckIntrinsicSizes] 设为 true，这会添加额外的检查以帮助验证实现是否正确。

另请参阅：

- [computeMinIntrinsicWidth]，其中有使用示例。
- [computeMaxIntrinsicHeight]，计算超过该高度后再增加高度也不会减小首选宽度的最小高度。

### computeMinIntrinsicWidth

```dart
double computeMinIntrinsicWidth(double height)
```

计算 [getMinIntrinsicWidth] 返回的值。不要直接调用此函数，而应调用 [getMinIntrinsicWidth]。

应在实现了 [performLayout] 的子类中重写。此方法应返回此盒在不裁剪的情况下、仍能正确绘制其内容所需的最小宽度。

如果布局算法与上下文无关（例如始终尝试成为特定的尺寸），或者布局算法为宽度决定高度（width-in-height-out），或者布局算法同时使用了传入的宽度和高度约束（例如始终将自身调整为 [BoxConstraints.biggest]），则应忽略 `height` 参数。

如果布局算法严格为高度决定宽度（height-in-width-out），或者在宽度不受约束时为高度决定宽度，则 height 参数就是应使用的高度。

`height` 参数永远不会为负数或 null。它可以是无限的。

如果此算法依赖于某个子级的本征尺寸，应使用名称以 `get` 开头（而不是 `compute` 开头）的函数来获取该子级的本征尺寸。

此函数不应返回负值或无限值。

如果重写了此方法，请务必在单元测试中将 [debugCheckIntrinsicSizes] 设为 true，这会添加额外的检查以帮助验证实现是否正确。

## 示例

### 文本

英文文本是宽度决定高度（width-in-height-out）算法的典型例子。因此 `height` 参数会被忽略。

考虑字符串 "Hello World"。其**最大**本征宽度（由 [computeMaxIntrinsicWidth] 返回）就是该字符串在不换行情况下的宽度。

最小本征宽度就是最宽单词的宽度，即 "Hello" 或 "World"。但如果文本在更窄的宽度下渲染，也可能不会溢出。例如，渲染可能会在单词中间插入换行，如 "Hel⁞lo⁞Wor⁞ld"。然而这样的渲染并不**正确**，而 [computeMinIntrinsicWidth] 的定义就是：盒在不失去**正确**绘制内容能力的前提下所能达到的最小宽度。

因此，对于比最小本征宽度更**窄**的给定宽度，其最小本征**高度**可能会大于最小本征宽度所对应的最小本征高度。

### 视口（例如可滚动列表）

有些渲染盒会裁剪其子级。例如，滚动列表的渲染盒可能始终将自身调整为父级的尺寸（或者更准确地说，调整为传入的最大约束），而不管子级的尺寸如何，然后根据当前的滚动偏移量对子级进行裁剪和定位。

在这类情况下，本征尺寸仍然依赖于子级，即使布局算法以与子级无关的方式确定盒的尺寸。真正重要的是绘制该盒内容（此处即子级）**而不裁剪**所需要的尺寸。

### 无法确定本征尺寸的情况

存在渲染对象没有高效方式计算其本征尺寸的情况。例如，实体化并测量惰性视口的每一个子级可能开销过大（视口通常只实例化实际可见的子级），或者尺寸可能由渲染对象无法推理的回调计算得出。

在这种情况下，实际返回一个有效答案可能是不可能的（或至少是不切实际的）。此时，当 [RenderObject.debugCheckingIntrinsics] 为 false 且断言已启用时，本征尺寸相关函数应抛出异常；否则应返回 0.0。

有关示例，请参阅 [LayoutBuilder] 或 [RenderViewportBase] 的实现（特别是 [RenderViewportBase.debugThrowIfNotCheckingIntrinsics]）。

### 由宽高比决定的盒

有些盒始终根据约束返回一个固定尺寸。对于这类盒，当传入的 `height` 或 `width` 参数为有限值时，本征尺寸相关函数应返回相应的尺寸，将其视为该方向上的紧约束，并将另一方向的约束视为无界。这是因为 [computeMinIntrinsicWidth] 和 [computeMinIntrinsicHeight] 的定义是基于尺寸**可能是什么**，而这类盒在这种情况下只能是一种尺寸。

当传入的参数不是有限值时，这类盒应像其他任何盒一样，根据内容返回实际的本征尺寸。

另请参阅：

- [computeMaxIntrinsicWidth]，计算超过该宽度后再增加宽度也不会减小首选高度的最小宽度。

### debugAdoptSize

```dart
Size debugAdoptSize(Size value)
```

声明对给定 [Size] 的所有权。

在调试模式下，[RenderBox] 类会验证从其他 [RenderBox] 对象获取的 [Size] 对象是否仅按照 [RenderBox] 协议的语义被使用，即某个 [RenderBox] 的 [Size] 只能由其父级使用，而且仅当已设置 `parentUsesSize` 时才能使用。

有时，一个原本可以合法使用的 [Size] 会随着时间推移不再有效。常见的例子是从某个子级获取的 [Size]，而该子级之后被从父级中移除。在这种情况下，可以调用此方法，先检查该尺寸是否仍可合法使用，如果可以，则创建一个新的 [Size]，无论原所有者之后发生什么，都可以继续使用这个新的 [Size]。

### debugCannotComputeDryLayout

```dart
bool debugCannotComputeDryLayout({
  String? reason,
  FlutterError? error,
})
```

当给定的 [RenderBox] 子类不支持计算 dry 布局时，从 [computeDryLayout] 或 [computeDryBaseline] 的断言内部调用。

当断言已启用且 [debugCheckingIntrinsics] 不为 true 时，此方法要么抛出提供的 [FlutterError]，要么根据提供的 `reason` 创建并抛出一个 [FlutterError]。否则，它将返回 true。

必须提供其中一个参数。

另请参阅：

- [computeDryLayout]，其中列出了一些可能无法计算 dry 布局的原因。

### debugHandleEvent

```dart
bool debugHandleEvent(PointerEvent event, HitTestEntry entry)
```

实现 [debugPaintPointersEnabled] 调试功能。

实现了 [handleEvent] 的 [RenderBox] 子类应在其 [handleEvent] 方法中调用 [debugHandleEvent]，如下所示：

```dart
class RenderFoo extends RenderBox {
  // ...

  @override
  void handleEvent(PointerEvent event, HitTestEntry entry) {
    assert(debugHandleEvent(event, entry));
    // ... handle the event ...
  }

  // ...
}
```

如果对 [PointerDownEvent] 调用了此方法，请确保也对相应的 [PointerUpEvent] 或 [PointerCancelEvent] 调用了它。

### debugPaintBaselines

```dart
void debugPaintBaselines(PaintingContext context, Offset offset)
```

在调试模式下，为每条基线绘制一条线。

当 [debugPaintBaselinesEnabled] 为 true 时，每个 [RenderBox] 都会调用此方法。

### debugPaintPointers

```dart
void debugPaintPointers(PaintingContext context, Offset offset)
```

在调试模式下，如果此渲染盒记录的指针按下次数多于指针抬起事件的次数，则绘制一个矩形。

当 [debugPaintPointersEnabled] 为 true 时，每个 [RenderBox] 都会调用此方法。

默认情况下，事件不会被计数。有关如何为你的类确保事件被计数的详细信息，请参阅 [debugHandleEvent]。

### debugPaintSize

```dart
void debugPaintSize(PaintingContext context, Offset offset)
```

在调试模式下，围绕此渲染盒绘制一个边框。

当 [debugPaintSizeEnabled] 为 true 时，每个 [RenderBox] 都会调用此方法。

### getDistanceToActualBaseline

```dart
double? getDistanceToActualBaseline(TextBaseline baseline)
```

调用 [computeDistanceToActualBaseline] 并缓存结果。

此函数只能从 [getDistanceToBaseline] 和 [computeDistanceToActualBaseline] 调用。不要在这两个方法之外直接调用此函数。

### getDistanceToBaseline

```dart
double? getDistanceToBaseline(
  TextBaseline baseline, {
  bool onlyReal = false,
})
```

返回从盒位置的 y 坐标到盒内容中第一条给定基线的 y 坐标之间的距离。

某些布局模型用它来对齐相邻的盒，使其处于同一基线上，而不受内边距、字号差异等因素影响。如果没有基线，此函数会返回从盒位置的 y 坐标到盒底部（即盒的高度）y 坐标之间的距离，除非调用方为 `onlyReal` 传入了 true，此时函数会返回 null。

只能在对此盒调用了 [layout] 之后调用此函数。只允许在此盒的父级的 [performLayout] 或 [paint] 函数执行期间、由该父级调用此函数。

在实现 [RenderBox] 子类时，如果要重写基线计算，应重写 [computeDistanceToActualBaseline]。

另请参阅：

- [getDryBaseline]，返回此 [RenderBox] 在某个 [BoxConstraints] 下的基线位置。

### getDryBaseline

```dart
double? getDryBaseline(
  covariant BoxConstraints constraints,
  TextBaseline baseline,
)
```

返回在给定 `constraints` 下，从盒顶部到盒内容第一条基线的距离；如果此 [RenderBox] 没有任何基线，则返回 `null`。

此方法在底层调用 [computeDryBaseline] 并缓存结果。[RenderBox] 子类通常不重写 [getDryBaseline]。相反，应考虑重写 [computeDryBaseline]，使其返回的基线位置与 [getDistanceToActualBaseline] 保持一致。有关更多细节，请参阅 [computeDryBaseline] 方法的文档。

此方法通常由父级 [RenderBox] 的 [computeDryBaseline] 或 [computeDryLayout] 实现调用，用于获取子级 [RenderBox] 的基线位置。与 [getDistanceToBaseline] 不同，此方法接受一个 [BoxConstraints] 作为参数，并计算该 [RenderBox] 若由父级使用该 [BoxConstraints] 进行布局时的基线位置。

方法名中的 "dry" 与 [getDryLayout] 一样，意味着调用此方法时没有可观察的副作用，这与 [performLayout] 这类 "wet" 布局方法不同（后者会改变此 [RenderBox] 的 [size] 及其子级（若有）的绘制偏移量）。由于此方法不依赖于当前布局，因此与 [getDistanceToBaseline] 不同，即使此 [RenderBox] 的布局已过期，也可以调用此方法。

与本征宽度/高度以及 [getDryLayout] 类似，在 [performLayout] 中调用此函数开销较大，可能导致 O(N^2) 的布局性能，其中 N 是渲染子树中渲染对象的数量。通常此方法应仅由父级 [RenderBox] 的 [computeDryBaseline] 或 [computeDryLayout] 实现调用。

### getDryLayout

```dart
Size getDryLayout(covariant BoxConstraints constraints)
```

返回此 [RenderBox] 在给定 [BoxConstraints] 下希望获得的 [Size]。

此方法返回的尺寸保证与此 [RenderBox] 在相同约束下、在布局期间为自身计算出的尺寸相同。

此函数只应对自己的子级调用。调用此函数会将子级与父级耦合起来，这样当子级的布局发生变化时，父级会收到通知（通过 [markNeedsLayout]）。

之所以称此布局为 "dry" 布局，是相对于由 [performLayout] 执行的常规 "wet" 布局而言的，因为它在给定约束下计算所需尺寸时不会改变任何内部状态。

调用此函数开销较大，因为它可能导致 O(N^2) 的行为。

不要重写此方法。而应实现 [computeDryLayout]。

### getMaxIntrinsicHeight

```dart
double getMaxIntrinsicHeight(double width)
```

返回超过该高度后再增加高度也不会减小首选宽度的最小高度。首选宽度是 [getMinIntrinsicWidth] 在该高度下会返回的值。

width 参数可用于假定一个特定的宽度。给定的宽度可以是无限的，表示请求的是在无约束环境下的本征高度。给定的宽度永远不应为负数或 null。

此函数只应对自己的子级调用。调用此函数会将子级与父级耦合起来，这样当子级的布局发生变化时，父级会收到通知（通过 [markNeedsLayout]）。

调用此函数开销较大，因为它可能导致 O(N^2) 的行为。

不要重写此方法。而应实现 [computeMaxIntrinsicHeight]。

### getMaxIntrinsicWidth

```dart
double getMaxIntrinsicWidth(double height)
```

返回超过该宽度后再增加宽度也不会减小首选高度的最小宽度。首选高度是 [getMinIntrinsicHeight] 在该宽度下会返回的值。

height 参数可用于假定一个特定的高度。给定的高度可以是无限的，表示请求的是在无约束环境下的本征宽度。给定的高度永远不应为负数或 null。

此函数只应对自己的子级调用。调用此函数会将子级与父级耦合起来，这样当子级的布局发生变化时，父级会收到通知（通过 [markNeedsLayout]）。

调用此函数开销较大，因为它可能导致 O(N^2) 的行为。

不要重写此方法。而应实现 [computeMaxIntrinsicWidth]。

### getMinIntrinsicHeight

```dart
double getMinIntrinsicHeight(double width)
```

返回此盒在不裁剪的情况下、仍能正确绘制其内容所需的最小高度。

width 参数可用于假定一个特定的宽度。给定的宽度可以是无限的，表示请求的是在无约束环境下的本征高度。给定的宽度永远不应为负数或 null。

此函数只应对自己的子级调用。调用此函数会将子级与父级耦合起来，这样当子级的布局发生变化时，父级会收到通知（通过 [markNeedsLayout]）。

调用此函数开销较大，因为它可能导致 O(N^2) 的行为。

不要重写此方法。而应实现 [computeMinIntrinsicHeight]。

### getMinIntrinsicWidth

```dart
double getMinIntrinsicWidth(double height)
```

返回此盒在不裁剪的情况下、仍能正确绘制其内容所需的最小宽度。

height 参数可用于假定一个特定的高度。给定的高度可以是无限的，表示请求的是在无约束环境下的本征宽度。给定的高度永远不应为负数或 null。

此函数只应对自己的子级调用。调用此函数会将子级与父级耦合起来，这样当子级的布局发生变化时，父级会收到通知（通过 [markNeedsLayout]）。

调用此函数开销较大，因为它可能导致 O(N^2) 的行为。

不要重写此方法。而应实现 [computeMinIntrinsicWidth]。

### globalToLocal

```dart
Offset globalToLocal(Offset point, {RenderObject? ancestor})
```

将给定的点从以逻辑像素表示的全局坐标系转换到此盒的本地坐标系。

此方法会将点从屏幕反投影到本地渲染平面上，这使它有别于 [MatrixUtils.transformPoint]。当变换包含透视时，这一额外步骤就很重要：单个二维屏幕点可能对应多个三维点，框架需要的是位于此渲染盒本地坐标平面上的那个点，用于命中测试和手势处理。

如果从全局坐标到本地坐标的变换是退化的，或者本地平面与视线方向平行，此函数返回 [Offset.zero]。退化变换是指会使坐标空间坍缩、从而无法求逆的变换，例如缩放为零。

如果 `ancestor` 非空，此函数会将给定的点从 `ancestor`（必须是此渲染对象的祖先）的坐标系转换，而不是从全局坐标系转换。

此方法基于 [getTransformTo] 实现。

### handleEvent

```dart
void handleEvent(PointerEvent event, BoxHitTestEntry entry)
```

override
重写此方法以处理命中此渲染对象的指针事件。

对于 [RenderBox] 对象，`entry` 参数是一个 [BoxHitTestEntry]。可以通过该对象确定 [PointerDownEvent] 在本地坐标系中的位置。（这很有用，因为 [PointerEvent.position] 使用的是全局坐标。）

此方法的实现应按如下方式调用 [debugHandleEvent]，以便支持 [debugPaintPointersEnabled]：

```dart
class RenderFoo extends RenderBox {
  // ...

  @override
  void handleEvent(PointerEvent event, HitTestEntry entry) {
    assert(debugHandleEvent(event, entry));
    // ... handle the event ...
  }

  // ...
}
```

### hitTest

```dart
bool hitTest(BoxHitTestResult result, {required Offset position})
```

确定位于给定位置的一组渲染对象。

如果此渲染对象或其某个后代吸收了此次命中（从而阻止此对象下方的对象被命中），则返回 true，并将所有包含该点的渲染对象添加到给定的命中测试结果中。如果命中可以继续传递到该对象下方的其他对象，则返回 false。

调用方负责将 [position] 从全局坐标转换为相对于此 [RenderBox] 原点的位置。此 [RenderBox] 负责检查给定的位置是否在其边界内。

如果需要变换，调用方需要调用 [BoxHitTestResult.addWithPaintTransform]、[BoxHitTestResult.addWithPaintOffset] 或 [BoxHitTestResult.addWithRawTransform]，以在 [HitTestResult] 中记录所需的变换操作。这些方法也有助于将变换应用于 `position`。

命中测试要求布局是最新的，但不要求绘制是最新的。这意味着渲染对象在 [hitTest] 中可以依赖 [performLayout] 已被调用，但不能依赖 [paint] 已被调用。例如，某个渲染对象可能是 [RenderOpacity] 对象的子级，后者即使在其不透明度为零、且不会 [paint] 其子级的情况下，也会对其子级调用 [hitTest]。

### hitTestChildren

```dart
bool hitTestChildren(
  BoxHitTestResult result, {
  required Offset position,
})
```

重写此方法以检查是否有子级位于给定位置。

如果至少有一个子级报告在指定位置命中，子类应返回 true。

通常应按绘制顺序的逆序对子级进行命中测试，这样在子级重叠的位置进行命中测试时，命中的会是视觉上"位于最上层"（即最后绘制）的子级。

调用方负责将 [position] 从全局坐标转换为相对于此 [RenderBox] 原点的位置。同样，此 [RenderBox] 负责在对每个子级调用 [hitTest] 时转换传给该子级的位置。

如果需要变换，子类需要调用 [BoxHitTestResult.addWithPaintTransform]、[BoxHitTestResult.addWithPaintOffset] 或 [BoxHitTestResult.addWithRawTransform]，以在 [BoxHitTestResult] 中记录所需的变换操作。这些方法也有助于将变换应用于 `position`。

由 [hitTest] 使用。如果重写了 [hitTest] 但不调用此函数，则不需要实现此函数。

### hitTestSelf

```dart
bool hitTestSelf(Offset position)
```

如果此渲染对象即使在其子级未被命中的情况下也可能被命中，则重写此方法。

如果指定的 `position` 应被视为命中了此渲染对象，则返回 true。

调用方负责将 [position] 从全局坐标转换为相对于此 [RenderBox] 原点的位置。此 [RenderBox] 负责检查给定的位置是否在其边界内。

由 [hitTest] 使用。如果重写了 [hitTest] 但不调用此函数，则不需要实现此函数。

### localToGlobal

```dart
Offset localToGlobal(Offset point, {RenderObject? ancestor})
```

将给定的点从此盒的本地坐标系转换到以逻辑像素表示的全局坐标系。

如果 `ancestor` 非空，此函数会将给定的点转换到 `ancestor`（必须是此渲染对象的祖先）的坐标系，而不是转换到全局坐标系。

此方法基于 [getTransformTo] 实现。如果变换矩阵将给定的 `point` 置于无穷远处的直线上（例如，当变换矩阵为零矩阵时），此方法返回 (NaN, NaN)。

### performResize

```dart
void performResize()
```

override
{@macro flutter.rendering.RenderObject.performResize}

默认情况下，此方法会将 [size] 设为使用当前 [constraints] 调用 [computeDryLayout] 得到的结果。请考虑重写 [computeDryLayout]，而不是重写此方法。
</content>
