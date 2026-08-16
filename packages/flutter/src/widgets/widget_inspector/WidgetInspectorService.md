---
title: WidgetInspectorService
slug: WidgetInspectorService-mixin
---

GUI 工具用于与 [WidgetInspector] 交互的服务。

对该对象的调用通常来自诸如 [Flutter IntelliJ Plugin](https://github.com/flutter/flutter-intellij/blob/master/README.md) 之类的 GUI 工具，它们通过 [Dart VM Service](https://github.com/dart-lang/sdk/blob/main/runtime/vm/service/service.md) 发起调用。该类使用自己的对象 id，并自行管理对象生命周期，而不依赖于 VM Service Protocol 指定的[对象 id](https://github.com/dart-lang/sdk/blob/main/runtime/vm/service/service.md#getobject)，因为 VM Service Protocol 的 id 会不可预测地过期。对象引用按组进行追踪，这样客户端工具就能通过一次操作释放某个组中所有对象的引用，从而更容易避免内存泄漏。

该类中的所有方法都适合从使用 VM service protocol 的调试工具中调用，以求值形如 `WidgetInspectorService.instance.methodName(arg1, arg2, ...)` 的 Dart 表达式。如果你修改了该类的任何实例方法，需要验证 [Flutter IntelliJ Plugin](https://github.com/flutter/flutter-intellij/blob/master/README.md) 的组件检查器支持在修改后仍能正常工作。

所有返回 String 值的方法返回的都是 JSON。

## 静态属性

### instance

无 setter
当前的 [WidgetInspectorService]。

## 静态方法

### objectToDiagnosticsNode

```dart
DiagnosticsNode? objectToDiagnosticsNode(Object? object)
```

如果可能，返回该对象对应的 [DiagnosticsNode]。

## 实例属性

### isSelectMode

为该检查器启用选择模式。

在选择模式下，指针交互会触发组件选择，而不是正常的交互。否则，之前所选的组件会被高亮显示，但应用程序仍可正常交互。

### selection

用于追踪当前所选对象的“基准真值”（ground truth），由诸如 Flutter IntelliJ Plugin 之类的 GUI 工具以及设备上显示的 [WidgetInspector] 共同使用。

### selectionChangedCallback

通常由 [WidgetInspector] 注册的回调，用于在 [selection] 发生变化时接收通知。

Flutter IntelliJ Plugin 无需监听该事件，因为它转而监听 `dart:developer` 的 `inspect` 事件，该事件也会在设备上的检查目标发生变化时触发。

## 实例方法

### addPubRootDirectories

```dart
void addPubRootDirectories(List<String> pubRootDirectories)
```

添加一组应被视为本地项目一部分的目录。

本地项目目录用于区分由本地项目创建的组件和由框架内部或其他包创建的组件。

### devToolsInspectorUri

```dart
String devToolsInspectorUri(String inspectorRef)
```

返回给定 vm service 连接和检查器引用对应的 DevTools 检查器 uri。

### disposeAllGroups

```dart
void disposeAllGroups()
```

清除所有 InspectorService 对象引用。

该方法仅应用于测试，以确保某个测试用例中的对象引用不会影响其他测试用例。

### disposeGroup

```dart
void disposeGroup(String name)
```

释放某个组中所有对象的引用。

该组中的对象及其关联 id 仍可能因来自其他组的引用而保持存活。

### disposeId

```dart
void disposeId(String? id, String groupName)
```

从指定的对象组中移除具有指定 `id` 的对象。

如果该对象也存在于其他组中，它会继续保持存活，且该对象 id 依然有效。

### forceRebuild

```dart
Future<void> forceRebuild()
```

使整个树被重建。开发工具会在应用代码发生变化并进行热重载（hot-reload）时使用该方法，使组件树能够获取到任何已变化的实现。

该操作开销较大，除开发期间外不应调用。

### getChildren

```dart
String getChildren(String diagnosticsNodeId, String groupName)
```

返回 `diagnosticsNodeId` 所引用的 [DiagnosticsNode] 对象的子节点的 JSON 表示形式。

### getChildrenDetailsSubtree

```dart
String getChildrenDetailsSubtree(
  String diagnosticableId,
  String groupName,
)
```

返回 [diagnosticableId] 所引用的 [DiagnosticsNode] 对象的子节点的 JSON 表示形式，并提供详情子树视图所需的信息。

详情子树会以内联方式展示属性，并包含所有子节点，而非经过筛选的一组重要子节点。

### getChildrenSummaryTree

```dart
String getChildrenSummaryTree(
  String diagnosticsNodeId,
  String groupName,
)
```

返回 `diagnosticsNodeId` 所引用的 [DiagnosticsNode] 对象的子节点的 JSON 表示形式，其中只包含由用户代码直接创建的子节点。

{@template flutter.widgets.WidgetInspectorService.getChildrenSummaryTree}
需要 [Widget] 创建位置信息，该信息只在调用 `flutter` 工具时启用了 `--track-widget-creation` 标志的调试模式构建中可用。该标志在调试构建中默认启用。
{@endtemplate}

另请参阅：

- [isWidgetCreationTracked]：指示该方法是否可用。

### getDetailsSubtree

```dart
String getDetailsSubtree(
  String diagnosticableId,
  String groupName, {
  int subtreeDepth = 2,
})
```

返回以 `diagnosticsNodeId` 所引用的 [DiagnosticsNode] 对象为根的子树的 JSON 表示形式，并提供详情子树视图所需的信息。

应返回的子树层级数由 [subtreeDepth] 参数指定。为保持向后兼容，该值默认为 2。

另请参阅：

- [getChildrenDetailsSubtree]：用于获取详情子树中某个节点的子节点的方法。

### getParentChain

```dart
String getParentChain(String id, String groupName)
```

返回表示从树的根节点到与 `id` 匹配的 [Element] 或 [RenderObject] 之间 [DiagnosticsNode] 实例链的 JSON。

该 JSON 包含显示树视图所需的全部信息，其中除路径上的节点外，其余节点均处于折叠状态。

### getProperties

```dart
String getProperties(String diagnosticsNodeId, String groupName)
```

返回 `diagnosticsNodeId` 所引用的 [DiagnosticsNode] 对象的属性的 JSON 表示形式。

### getRootWidget

```dart
String getRootWidget(String groupName)
```

返回根 [Element] 对应的 [DiagnosticsNode] 的 JSON 表示形式。

### getRootWidgetSummaryTree

```dart
String getRootWidgetSummaryTree(String groupName)
```

返回根 [Element] 对应的 [DiagnosticsNode] 的 JSON 表示形式，其中只显示应包含在摘要树中的节点。

### getSelectedSummaryWidget

```dart
String getSelectedSummaryWidget(
  String? previousSelectionId,
  String groupName,
)
```

如果当前所选的 [Element] 应显示在摘要树中，则返回表示该 [Element] 的 [DiagnosticsNode]；否则返回摘要树中显示的、该所选 [Element] 的第一个祖先节点。

### getSelectedWidget

```dart
String getSelectedWidget(
  String? previousSelectionId,
  String groupName,
)
```

返回表示当前所选 [Element] 的 [DiagnosticsNode]。

### initServiceExtensions

```dart
void initServiceExtensions(
  RegisterServiceExtensionCallback registerExtension,
)
```

被调用以注册服务扩展。

另请参阅：

- <https://github.com/dart-lang/sdk/blob/main/runtime/vm/service/service.md#rpcs-requests-and-responses>
- [BindingBase.initServiceExtensions]：说明了何时可以使用服务扩展。

### inspect

```dart
void inspect(Object? object)
```

[WidgetInspectorService] 分发的所有事件都使用该方法，而不是调用 [developer.inspect]。

这使得针对 [WidgetInspectorService] 的测试可以通过重写该方法来追踪分发了哪些事件。

### isStructuredErrorsEnabled

```dart
bool isStructuredErrorsEnabled()
```

结构化错误是否已启用。

结构化错误提供语义信息，IDE 可以利用这些信息以更丰富的格式来增强错误的显示效果。

### isWidgetCreationTracked

```dart
bool isWidgetCreationTracked()
```

返回 [Widget] 创建位置信息是否可用。

{@macro flutter.widgets.WidgetInspectorService.getChildrenSummaryTree}

### isWidgetTreeReady

```dart
bool isWidgetTreeReady([String? groupName])
```

返回该应用是否已渲染出第一帧，以及是否适合在检查器中显示组件树。

### performReassemble

```dart
void performReassemble()
```

该方法由 [WidgetsBinding.performReassemble] 调用，用于在热重载后清空过时值的缓存。

请勿直接调用该方法。请改用 [BindingBase.reassembleApplication]。

### postEvent

```dart
void postEvent(
  String eventKind,
  Map<Object, Object?> eventData, {
  String stream = 'Extension',
})
```

[WidgetInspectorService] 分发的所有事件都使用该方法，而不是直接调用 [developer.postEvent]。

这使得针对 [WidgetInspectorService] 的测试可以通过重写该方法来追踪分发了哪些事件。

### pubRootDirectories

```dart
Future<Map<String, dynamic>> pubRootDirectories(
  Map<String, String> parameters,
)
```

返回应被视为本地项目一部分的目录列表。

### registerServiceExtension

```dart
void registerServiceExtension({
  required String name,
  required ServiceExtensionCallback callback,
  required RegisterServiceExtensionCallback registerExtension,
})
```

以给定名称（完整名称为 "ext.flutter.inspector.name"）注册一个服务扩展方法。

当该扩展方法被调用时，会调用给定的回调。该回调必须返回一个可以使用 `json.encode()`（参见 [JsonEncoder]）转换为 JSON 的值。返回值会作为 JSON 中名为 `result` 的属性被存储。如果失败，失败信息会被报告给远程调用方，并被转储到日志中。

### removePubRootDirectories

```dart
void removePubRootDirectories(List<String> pubRootDirectories)
```

移除一组不应再被视为本地项目一部分的目录。

本地项目目录用于区分由本地项目创建的组件和由框架内部或其他包创建的组件。

### resetAllState

```dart
void resetAllState()
```

重置所有 InspectorService 状态。

该方法仅应用于测试，以便为 WidgetInspectorService 编写封闭独立（hermetic）的测试。

### resetPubRootDirectories

```dart
void resetPubRootDirectories()
```

将应被视为本地项目一部分的目录列表，重置为传递给 [pubRootDirectories] 的值。

本地项目目录用于区分由本地项目创建的组件和由框架内部或其他包创建的组件。

### screenshot

```dart
Future<ui.Image?> screenshot(
  Object? object, {
  required double width,
  required double height,
  double margin = 0.0,
  double maxPixelRatio = 1.0,
  bool debugPaint = false,
})
```

为某个作为 [RenderObject] 或 [Element] 的 [object] 捕获其当前状态的图像。

返回的 [ui.Image] 包含未压缩的原始 RGBA 字节，并会被缩放至最多宽 [width] 像素、高 [height] 像素。返回图像中逻辑像素与输出图像大小之间的比例，永远不会大于 maxPixelRatio。[margin] 表示相对于该 [object] 未缩放大小、在截图中围绕该 [object] 边界所包含的边距像素数。包含边距对于捕获略微超出对象正常边界的区域（例如某些调试绘制信息）会很有用。

### setPubRootDirectories

```dart
void setPubRootDirectories(List<String> pubRootDirectories)
```

设置应被视为本地项目一部分的目录列表。

本地项目目录用于区分由本地项目创建的组件和由框架内部或其他包创建的组件。

### setSelection

```dart
bool setSelection(Object? object, [String? groupName])
```

如果指定的 `object` 是可作为检查器选择的有效对象，则将 [WidgetInspector] 的选择设置为该 `object`。

如果选择发生了变化，返回 true。

`groupName` 参数并非必需，但为了使从 Flutter IntelliJ Plugin 调用的方法接口保持一致而指定。

### setSelectionById

```dart
bool setSelectionById(String? id, [String? groupName])
```

如果与指定 id 匹配的对象是可作为检查器选择的有效对象，则将 [WidgetInspector] 的选择设置为该对象。

如果选择发生了变化，返回 true。

`groupName` 参数并非必需，但为了使从 Flutter IntelliJ Plugin 调用的方法接口保持一致而添加。

### toId

```dart
String? toId(Object? object, String groupName)
```

返回 [object] 的唯一 id，该 id 至少会一直保持有效，直到针对 [groupName] 调用了 [disposeGroup]。

### toObject

```dart
Object? toObject(String? id, [String? groupName])
```

返回与某个引用 id 关联的 Dart 对象。

`groupName` 参数并非必需，但为了使该类中从 Flutter IntelliJ Plugin 调用的方法接口保持一致而添加。

### toObjectForSourceLocation

```dart
Object? toObjectForSourceLocation(String id, [String? groupName])
```

返回用于确定某个对象所属类的源代码位置而需要被内省（introspect）的对象。

对于该 id，除 [Element] 对象外，其余情况都会返回其对应的 Dart 对象；而对于 [Element] 对象，则会返回配置该 [Element] 的 [Widget]，因为该 [Widget] 的类比该 [Element] 的类更具参考意义。

`groupName` 参数并非必需，但为了使从 Flutter IntelliJ Plugin 调用的方法接口保持一致而添加。
