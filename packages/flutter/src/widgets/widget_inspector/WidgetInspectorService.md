---
title: WidgetInspectorService
slug: WidgetInspectorService-mixin
---

Service used by GUI tools to interact with the [WidgetInspector].

Calls to this object are typically made from GUI tools such as the [Flutter IntelliJ Plugin](https://github.com/flutter/flutter-intellij/blob/master/README.md) using the [Dart VM Service](https://github.com/dart-lang/sdk/blob/main/runtime/vm/service/service.md). This class uses its own object id and manages object lifecycles itself instead of depending on the [object ids](https://github.com/dart-lang/sdk/blob/main/runtime/vm/service/service.md#getobject) specified by the VM Service Protocol because the VM Service Protocol ids expire unpredictably. Object references are tracked in groups so that tools that clients can use dereference all objects in a group with a single operation making it easier to avoid memory leaks.

All methods in this class are appropriate to invoke from debugging tools using the VM service protocol to evaluate Dart expressions of the form `WidgetInspectorService.instance.methodName(arg1, arg2, ...)`. If you make changes to any instance method of this class you need to verify that the [Flutter IntelliJ Plugin](https://github.com/flutter/flutter-intellij/blob/master/README.md) widget inspector support still works with the changes.

All methods returning String values return JSON.

## 静态属性

### instance
no setter
The current [WidgetInspectorService].

## 静态方法

### objectToDiagnosticsNode

```dart
DiagnosticsNode? objectToDiagnosticsNode(Object? object)
```

If possible, returns [DiagnosticsNode] for the object.

## 实例属性

### isSelectMode
Enables select mode for the Inspector.

In select mode, pointer interactions trigger widget selection instead of normal interactions. Otherwise the previously selected widget is highlighted but the application can be interacted with normally.

### selection
Ground truth tracking what object(s) are currently selected used by both GUI tools such as the Flutter IntelliJ Plugin and the [WidgetInspector] displayed on the device.

### selectionChangedCallback
Callback typically registered by the [WidgetInspector] to receive notifications when [selection] changes.

The Flutter IntelliJ Plugin does not need to listen for this event as it instead listens for `dart:developer` `inspect` events which also trigger when the inspection target changes on device.

## 实例方法

### addPubRootDirectories

```dart
void addPubRootDirectories(List<String> pubRootDirectories)
```

Add a list of directories that should be considered part of the local project.

The local project directories are used to distinguish widgets created by the local project from widgets created from inside the framework or other packages.

### devToolsInspectorUri

```dart
String devToolsInspectorUri(String inspectorRef)
```

Returns the DevTools inspector uri for the given vm service connection and inspector reference.

### disposeAllGroups

```dart
void disposeAllGroups()
```

Clear all InspectorService object references.

Use this method only for testing to ensure that object references from one test case do not impact other test cases.

### disposeGroup

```dart
void disposeGroup(String name)
```

Free all references to objects in a group.

Objects and their associated ids in the group may be kept alive by references from a different group.

### disposeId

```dart
void disposeId(String? id, String groupName)
```

Remove the object with the specified `id` from the specified object group.

If the object exists in other groups it will remain alive and the object id will remain valid.

### forceRebuild

```dart
Future<void> forceRebuild()
```

Cause the entire tree to be rebuilt. This is used by development tools when the application code has changed and is being hot-reloaded, to cause the widget tree to pick up any changed implementations.

This is expensive and should not be called except during development.

### getChildren

```dart
String getChildren(String diagnosticsNodeId, String groupName)
```

Returns a JSON representation of the children of the [DiagnosticsNode] object that `diagnosticsNodeId` references.

### getChildrenDetailsSubtree

```dart
String getChildrenDetailsSubtree(
  String diagnosticableId,
  String groupName,
)
```

Returns a JSON representation of the children of the [DiagnosticsNode] object that [diagnosticableId] references providing information needed for the details subtree view.

The details subtree shows properties inline and includes all children rather than a filtered set of important children.

### getChildrenSummaryTree

```dart
String getChildrenSummaryTree(
  String diagnosticsNodeId,
  String groupName,
)
```

Returns a JSON representation of the children of the [DiagnosticsNode] object that `diagnosticsNodeId` references only including children that were created directly by user code.

{@template flutter.widgets.WidgetInspectorService.getChildrenSummaryTree}
Requires [Widget] creation locations which are only available for debug mode builds when the `--track-widget-creation` flag is enabled on the call to the `flutter` tool. This flag is enabled by default in debug builds.
{@endtemplate}

See also:

- [isWidgetCreationTracked] which indicates whether this method can be used.

### getDetailsSubtree

```dart
String getDetailsSubtree(
  String diagnosticableId,
  String groupName, {
  int subtreeDepth = 2,
})
```

Returns a JSON representation of the subtree rooted at the [DiagnosticsNode] object that `diagnosticsNodeId` references providing information needed for the details subtree view.

The number of levels of the subtree that should be returned is specified by the [subtreeDepth] parameter. This value defaults to 2 for backwards compatibility.

See also:

- [getChildrenDetailsSubtree], a method to get children of a node in the details subtree.

### getParentChain

```dart
String getParentChain(String id, String groupName)
```

Returns JSON representing the chain of [DiagnosticsNode] instances from root of the tree to the [Element] or [RenderObject] matching `id`.

The JSON contains all information required to display a tree view with all nodes other than nodes along the path collapsed.

### getProperties

```dart
String getProperties(String diagnosticsNodeId, String groupName)
```

Returns a JSON representation of the properties of the [DiagnosticsNode] object that `diagnosticsNodeId` references.

### getRootWidget

```dart
String getRootWidget(String groupName)
```

Returns a JSON representation of the [DiagnosticsNode] for the root [Element].

### getRootWidgetSummaryTree

```dart
String getRootWidgetSummaryTree(String groupName)
```

Returns a JSON representation of the [DiagnosticsNode] for the root [Element] showing only nodes that should be included in a summary tree.

### getSelectedSummaryWidget

```dart
String getSelectedSummaryWidget(
  String? previousSelectionId,
  String groupName,
)
```

Returns a [DiagnosticsNode] representing the currently selected [Element] if the selected [Element] should be shown in the summary tree otherwise returns the first ancestor of the selected [Element] shown in the summary tree.

### getSelectedWidget

```dart
String getSelectedWidget(
  String? previousSelectionId,
  String groupName,
)
```

Returns a [DiagnosticsNode] representing the currently selected [Element].

### initServiceExtensions

```dart
void initServiceExtensions(
  RegisterServiceExtensionCallback registerExtension,
)
```

Called to register service extensions.

See also:

- <https://github.com/dart-lang/sdk/blob/main/runtime/vm/service/service.md#rpcs-requests-and-responses>
- [BindingBase.initServiceExtensions], which explains when service extensions can be used.

### inspect

```dart
void inspect(Object? object)
```

All events dispatched by a [WidgetInspectorService] use this method instead of calling [developer.inspect].

This allows tests for [WidgetInspectorService] to track which events were dispatched by overriding this method.

### isStructuredErrorsEnabled

```dart
bool isStructuredErrorsEnabled()
```

Whether structured errors are enabled.

Structured errors provide semantic information that can be used by IDEs to enhance the display of errors with rich formatting.

### isWidgetCreationTracked

```dart
bool isWidgetCreationTracked()
```

Returns whether [Widget] creation locations are available.

{@macro flutter.widgets.WidgetInspectorService.getChildrenSummaryTree}

### isWidgetTreeReady

```dart
bool isWidgetTreeReady([String? groupName])
```

Returns whether the application has rendered its first frame and it is appropriate to display the Widget tree in the inspector.

### performReassemble

```dart
void performReassemble()
```

This method is called by [WidgetsBinding.performReassemble] to flush caches of obsolete values after a hot reload.

Do not call this method directly. Instead, use [BindingBase.reassembleApplication].

### postEvent

```dart
void postEvent(
  String eventKind,
  Map<Object, Object?> eventData, {
  String stream = 'Extension',
})
```

All events dispatched by a [WidgetInspectorService] use this method instead of calling [developer.postEvent] directly.

This allows tests for [WidgetInspectorService] to track which events were dispatched by overriding this method.

### pubRootDirectories

```dart
Future<Map<String, dynamic>> pubRootDirectories(
  Map<String, String> parameters,
)
```

Returns the list of directories that should be considered part of the local project.

### registerServiceExtension

```dart
void registerServiceExtension({
  required String name,
  required ServiceExtensionCallback callback,
  required RegisterServiceExtensionCallback registerExtension,
})
```

Registers a service extension method with the given name (full name "ext.flutter.inspector.name").

The given callback is called when the extension method is called. The callback must return a value that can be converted to JSON using `json.encode()` (see [JsonEncoder]). The return value is stored as a property named `result` in the JSON. In case of failure, the failure is reported to the remote caller and is dumped to the logs.

### removePubRootDirectories

```dart
void removePubRootDirectories(List<String> pubRootDirectories)
```

Remove a list of directories that should no longer be considered part of the local project.

The local project directories are used to distinguish widgets created by the local project from widgets created from inside the framework or other packages.

### resetAllState

```dart
void resetAllState()
```

Reset all InspectorService state.

Use this method only for testing to write hermetic tests for WidgetInspectorService.

### resetPubRootDirectories

```dart
void resetPubRootDirectories()
```

Resets the list of directories, that should be considered part of the local project, to the value passed in [pubRootDirectories].

The local project directories are used to distinguish widgets created by the local project from widgets created from inside the framework or other packages.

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

Captures an image of the current state of an [object] that is a [RenderObject] or [Element].

The returned [ui.Image] has uncompressed raw RGBA bytes and will be scaled to be at most [width] pixels wide and [height] pixels tall. The returned image will never have a scale between logical pixels and the size of the output image larger than maxPixelRatio. [margin] indicates the number of pixels relative to the un-scaled size of the [object] to include as a margin to include around the bounds of the [object] in the screenshot. Including a margin can be useful to capture areas that are slightly outside of the normal bounds of an object such as some debug paint information.

### setPubRootDirectories

```dart
void setPubRootDirectories(List<String> pubRootDirectories)
```

Set the list of directories that should be considered part of the local project.

The local project directories are used to distinguish widgets created by the local project from widgets created from inside the framework or other packages.

### setSelection

```dart
bool setSelection(Object? object, [String? groupName])
```

Set the [WidgetInspector] selection to the specified `object` if it is a valid object to set as the inspector selection.

Returns true if the selection was changed.

The `groupName` parameter is not needed but is specified to regularize the API surface of methods called from the Flutter IntelliJ Plugin.

### setSelectionById

```dart
bool setSelectionById(String? id, [String? groupName])
```

Set the [WidgetInspector] selection to the object matching the specified id if the object is valid object to set as the inspector selection.

Returns true if the selection was changed.

The `groupName` parameter is not required by is added to regularize the API surface of methods called from the Flutter IntelliJ Plugin.

### toId

```dart
String? toId(Object? object, String groupName)
```

Returns a unique id for [object] that will remain live at least until [disposeGroup] is called on [groupName].

### toObject

```dart
Object? toObject(String? id, [String? groupName])
```

Returns the Dart object associated with a reference id.

The `groupName` parameter is not required by is added to regularize the API surface of the methods in this class called from the Flutter IntelliJ Plugin.

### toObjectForSourceLocation

```dart
Object? toObjectForSourceLocation(String id, [String? groupName])
```

Returns the object to introspect to determine the source location of an object's class.

The Dart object for the id is returned for all cases but [Element] objects where the [Widget] configuring the [Element] is returned instead as the class of the [Widget] is more relevant than the class of the [Element].

The `groupName` parameter is not required by is added to regularize the API surface of methods called from the Flutter IntelliJ Plugin.

