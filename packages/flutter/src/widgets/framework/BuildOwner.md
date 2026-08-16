---
title: BuildOwner
slug: BuildOwner-class
---

组件框架（widgets framework）的管理器类。

该类跟踪哪些组件需要重建，并处理适用于整棵组件树的其他任务，例如管理该树的非活跃元素列表，以及在调试时进行热重载（hot reload）期间，在必要时触发“reassemble”命令。

主构建所有者（build owner）通常由 [WidgetsBinding] 持有，并随着构建/布局/绘制流水线的其余部分一起，由操作系统驱动。

也可以创建额外的构建所有者，用于管理屏幕外（off-screen）组件树。

要为一棵树指定构建所有者，可以在该组件树的根元素上使用 [RootElementMixin.assignOwner] 方法。

{@tool dartpad}
此示例展示了如何构建一棵屏幕外组件树，用于测量已渲染树的布局大小。对于某些使用场景，更简单的 [Offstage] 组件可能是比这种方式更好的替代方案。

** See code in examples/api/lib/widgets/framework/build_owner.0.dart **
{@end-tool}

## 构造函数

### new

```dart
BuildOwner({VoidCallback? onBuildScheduled, FocusManager? focusManager})
```

创建一个管理组件的对象。

如果未指定 `focusManager` 参数或该参数为 null，将构造一个新的 [FocusManager]，并通过 [FocusManager.registerGlobalHandlers] 注册其全局输入处理器，这会修改静态状态。希望避免更改该状态的调用方，可以在此显式传入一个 focus manager。

## 实例属性

### debugBuilding

无 setter
该组件树是否处于构建阶段。

仅在断言（assert）启用时有效。

### focusManager

负责焦点树（focus tree）的对象。

很少直接使用它。建议改用 [FocusScope.of] 来获取给定 [BuildContext] 对应的 [FocusScopeNode]。

更多细节请参阅 [FocusManager]。

该字段默认使用一个已通过 [FocusManager.registerGlobalHandlers] 注册全局输入处理器的 [FocusManager]。希望避免注册这些处理器（并避免修改相关静态状态）的调用方，可以显式向 [BuildOwner.new] 构造函数传入一个 focus manager。

### globalKeyCount

无 setter
当前与该构建所有者已构建的 [Element] 相关联的 [GlobalKey] 实例数量。

### onBuildScheduled

在每一轮构建中，当第一个可构建元素被标记为脏（dirty）时调用。

## 实例方法

### buildScope

```dart
void buildScope(Element context, [VoidCallback? callback])
```

为更新组件树建立一个作用域，并调用给定的 `callback`（如果提供了的话）。随后，按深度顺序构建所有通过 [scheduleBuildFor] 被标记为脏的元素。

这一机制可以防止构建方法间接要求运行其他构建方法，从而避免潜在的无限循环。

脏元素列表会在 `callback` 返回之后处理，按深度顺序构建所有通过 [scheduleBuildFor] 被标记为脏的元素。如果在该方法运行期间有元素被标记为脏，这些元素的深度必须比 `context` 节点更深，也必须比本轮中任何已构建的节点更深。

如果只想清空当前的脏元素列表而不执行其他任何工作，可以在不传入回调的情况下调用此函数。这正是框架在每一帧（在 [WidgetsBinding.drawFrame] 中）所做的事情。

同一时间只能有一个 [buildScope] 处于活跃状态。

一个 [buildScope] 同时也隐含了一个 [lockState] 作用域。

若想在每次调用此方法时打印一条控制台消息，可以将 [debugPrintBuildScope] 设为 true。这在调试组件未被标记为脏、或被过于频繁地标记为脏的问题时会很有用。

### finalizeTree

```dart
void finalizeTree()
```

通过卸载所有不再活跃的元素，完成本轮元素构建过程。

该方法由 [WidgetsBinding.drawFrame] 调用。

在调试模式下，该方法还会运行一些完整性检查，例如检查是否存在重复的全局键（global key）。

### lockState

```dart
void lockState(VoidCallback callback)
```

建立一个禁止调用 [State.setState] 的作用域，并调用给定的 `callback`。

该机制用于确保诸如 [State.dispose] 这样的场景不会调用 [State.setState]。

### reassemble

```dart
void reassemble(Element root)
```

使以给定 [Element] 为根的整棵子树被完全重建。开发工具在应用代码发生变化并进行热重载时会使用此方法，使组件树获取任何已更改的实现。

该操作开销较大，除在开发过程中外不应调用。

### scheduleBuildFor

```dart
void scheduleBuildFor(Element element)
```

将一个元素添加到脏元素列表中，以便在 [WidgetsBinding.drawFrame] 调用 [buildScope] 时对其进行重建。
