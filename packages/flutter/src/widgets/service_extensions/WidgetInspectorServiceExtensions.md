---
title: WidgetInspectorServiceExtensions
slug: WidgetInspectorServiceExtensions-enum
---

Widget Inspector 的 service extension 常量。

这些常量会在框架中注册 service extension 时使用，也会被调用这些 service extension 的工具和服务使用。

这些扩展名各自对应的字符串值，应通过在枚举值上调用 `.name` 属性来获取。

## 枚举值

### structuredErrors

一个 service extension 的名称，调用后会决定 [FlutterError] 消息是否以结构化格式呈现。

另请参阅：

- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### show

一个 service extension 的名称，调用后会改变 [WidgetsBinding.debugShowWidgetInspectorOverride] 的值，用于控制设备端 widget inspector 是否可见。

另请参阅：

- [WidgetsBinding.debugShowWidgetInspectorOverride]，即该 service extension 所暴露的标志位。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### trackRebuildDirtyWidgets

一个 service extension 的名称，调用后会决定是否为每一帧中被构建的脏 [Widget] 调用一个回调。

另请参阅：

- [debugOnRebuildDirtyWidget]，即每帧构建的每个脏组件所调用的可空回调。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### widgetLocationIdMap

一个 service extension 的名称，调用后会返回组件位置到 id 的映射关系。

只有当 [WidgetInspectorService._widgetCreationTracked] 为 true 时，才支持该 service extension。

另请参阅：

- [trackRebuildDirtyWidgets]，用于切换是否分发使用这些 id 来高效指示组件位置的事件。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### trackRepaintWidgets

一个 service extension 的名称，调用后会决定 [WidgetInspectorService._trackRepaintWidgets] 的值，该值决定了是否为每一帧中被绘制的每个 [RenderObject] 调用一个回调。

另请参阅：

- [debugOnProfilePaint]，即每帧构建的每个脏组件所调用的可空回调。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### disposeAllGroups

一个 service extension 的名称，调用后会清除所有分组中的全部 [WidgetInspectorService] 对象引用。

另请参阅：

- [WidgetInspectorService.disposeAllGroups]，该 service extension 所调用的方法。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### disposeGroup

一个 service extension 的名称，调用后会清除某个分组中的全部 [WidgetInspectorService] 对象引用。

另请参阅：

- [WidgetInspectorService.disposeGroup]，该 service extension 所调用的方法。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### isWidgetTreeReady

一个 service extension 的名称，调用后会返回当前是否适合在 inspector 中显示组件树——只有在应用渲染出第一帧之后，该值才为 true。

另请参阅：

- [WidgetInspectorService.isWidgetTreeReady]，该 service extension 所调用的方法。
- [WidgetsBinding.debugDidSendFirstFrameEvent]，用于存储第一帧是否已渲染的值。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### disposeId

一个 service extension 的名称，调用后会从指定的对象分组中移除具有指定 `id` 的对象。

另请参阅：

- [WidgetInspectorService.disposeId]，该 service extension 所调用的方法。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### setPubRootDirectories

一个 service extension 的名称，调用后会设置在 Widget inspector 概要树（summary tree）中应被视为本地项目一部分的目录列表。

另请参阅：

- [WidgetInspectorService.addPubRootDirectories]，添加目录时应改用该方法代替此方法。
- [WidgetInspectorService.removePubRootDirectories]，移除目录时应改用该方法代替此方法。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### addPubRootDirectories

一个 service extension 的名称，调用后会添加一批应被视为 Widget inspector 概要树本地项目一部分的目录。

另请参阅：

- [WidgetInspectorService.addPubRootDirectories]，该 service extension 所调用的方法。
- [WidgetInspectorService.removePubRootDirectories]，应使用该方法来移除目录。
- [WidgetInspectorService.pubRootDirectories]，应使用该方法来返回当前生效的目录列表。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### removePubRootDirectories

一个 service extension 的名称，调用后会移除一批不再应被视为 Widget inspector 概要树本地项目一部分的目录。

另请参阅：

- [WidgetInspectorService.removePubRootDirectories]，该 service extension 所调用的方法。
- [WidgetInspectorService.addPubRootDirectories]，应使用该方法来添加目录。
- [WidgetInspectorService.pubRootDirectories]，应使用该方法来返回当前生效的目录列表。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getPubRootDirectories

一个 service extension 的名称，调用后会返回被视为 Widget inspector 概要树本地项目一部分的目录列表。

另请参阅：

- [WidgetInspectorService.pubRootDirectories]，该 service extension 所调用的方法。
- [WidgetInspectorService.addPubRootDirectories]，应使用该方法来添加目录。
- [WidgetInspectorService.removePubRootDirectories]，应使用该方法来移除目录。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### setSelectionById

一个 service extension 的名称，调用后会将 [WidgetInspector] 的选中对象设置为与指定 id 匹配的对象，并返回选中状态是否发生了变化。

另请参阅：

- [WidgetInspectorService.setSelectionById]，该 service extension 所调用的方法。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getParentChain

一个 service extension 的名称，调用后会获取从树的根节点到与指定 id（作为参数传入）匹配的 [Element] 或 [RenderObject] 之间的 [DiagnosticsNode] 实例链。

另请参阅：

- [WidgetInspectorService.getParentChain]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getProperties

一个 service extension 的名称，调用后会返回与指定 id（作为参数传入）匹配的 [DiagnosticsNode] 对象的属性。

另请参阅：

- [WidgetInspectorService.getProperties]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getChildren

一个 service extension 的名称，调用后会返回与指定 id（作为参数传入）匹配的 [DiagnosticsNode] 对象的子项。

另请参阅：

- [WidgetInspectorService.getChildren]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getChildrenSummaryTree

一个 service extension 的名称，调用后会返回与指定 id（作为参数传入）匹配的 [DiagnosticsNode] 对象中、由用户代码创建的子项。

另请参阅：

- [WidgetInspectorService.getChildrenSummaryTree]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getChildrenDetailsSubtree

一个 service extension 的名称，调用后会返回与指定 id（作为参数传入）匹配的 [DiagnosticsNode] 对象的所有子项及其属性。

另请参阅：

- [WidgetInspectorService.getChildrenDetailsSubtree]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getRootWidget

一个 service extension 的名称，调用后会返回根 [Element] 对应的 [DiagnosticsNode] 数据。

另请参阅：

- [WidgetInspectorService.getRootWidget]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getRootWidgetTree

一个 service extension 的名称，调用后会返回组件树中根 [Element] 对应的 [DiagnosticsNode] 数据。

如果参数 `isSummaryTree` 为 true，该树将只包含由用户代码创建的 [Element]。

如果参数 `withPreviews` 为 true，对于具有对应 [RenderParagraph] 类型 [RenderObject] 的 [Element]，将包含文本预览内容。

另请参阅：

- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getRootWidgetSummaryTree

一个 service extension 的名称，调用后会返回概要树（summary tree）中根 [Element] 对应的 [DiagnosticsNode] 数据，该概要树只包含由用户代码创建的 [Element]。

另请参阅：

- [WidgetInspectorService.getRootWidgetSummaryTree]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getRootWidgetSummaryTreeWithPreviews

一个 service extension 的名称，调用后会返回概要树中根 [Element] 对应的 [DiagnosticsNode] 数据，并附带文本预览内容。

该概要树只包含由用户代码创建的 [Element]。文本预览内容仅对具有对应 [RenderParagraph] 类型 [RenderObject] 的 [Element] 可用。

另请参阅：

- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getDetailsSubtree

一个 service extension 的名称，调用后会返回详情子树（details subtree，包含各项属性），该子树以与指定 id 匹配的 [DiagnosticsNode] 对象为根，深度与指定的子树深度匹配，两者均作为参数传入。

另请参阅：

- [WidgetInspectorService.getDetailsSubtree]，该 service extension 所调用的方法。
- [WidgetInspectorService.getDetailsSubtree]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getSelectedWidget

一个 service extension 的名称，调用后会返回当前选中 [Element] 对应的 [DiagnosticsNode] 数据。

另请参阅：

- [WidgetInspectorService.getSelectedWidget]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getSelectedSummaryWidget

一个 service extension 的名称，调用后会返回概要树中当前选中 [Element] 对应的 [DiagnosticsNode] 数据，该概要树只包含在用户代码中创建的 [Element]。

如果当前选中的 [Element] 不存在于概要树中，将返回该 [Element] 在概要树中最近的祖先。

另请参阅：

- [WidgetInspectorService.getSelectedSummaryWidget]，它返回该数据以 json 编码的字符串表示形式。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### isWidgetCreationTracked

一个 service extension 的名称，调用后会返回 [Widget] 创建位置信息是否可用。

另请参阅：

- [WidgetInspectorService.isWidgetCreationTracked]，该 service extension 所调用的方法。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### screenshot

一个 service extension 的名称，调用后会返回与指定 `id`（作为参数传入）匹配的 [RenderObject] 或 [Element] 的 base64 编码图像，图像尺寸为指定的 `width` 和 `height` 值（同样作为参数传入）。

另请参阅：

- [WidgetInspectorService.screenshot]，该 service extension 所调用的方法。
- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### getLayoutExplorerNode

一个 service extension 的名称，调用后会返回当前选中 [Element] 对应的 [DiagnosticsNode] 数据，并包含该 [Element] 布局属性的相关信息。

另请参阅：

- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### setFlexFit

一个 service extension 的名称，调用后会为与指定 `id`（作为参数传入）匹配的 [RenderObject] 的 [FlexParentData] 设置 [FlexFit] 值。

另请参阅：

- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### setFlexFactor

一个 service extension 的名称，调用后会为与指定 `id`（作为参数传入）匹配的 [RenderObject] 的 [FlexParentData] 设置 flex 值。

另请参阅：

- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。

### setFlexProperties

一个 service extension 的名称，调用后会为与指定 `id`（作为参数传入）匹配的 [RenderFlex] 设置 [MainAxisAlignment] 和 [CrossAxisAlignment] 值。

[MainAxisAlignment] 和 [CrossAxisAlignment] 的值将分别通过参数 `mainAxisAlignment` 和 `crossAxisAlignment` 传入。

另请参阅：

- [WidgetInspectorService.initServiceExtensions]，该 service extension 就是在此处注册的。
