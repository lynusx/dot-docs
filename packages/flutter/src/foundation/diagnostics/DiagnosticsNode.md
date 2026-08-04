---
title: DiagnosticsNode
slug: DiagnosticsNode-class
---

Defines diagnostics data for a [value].

For debug and profile modes, [DiagnosticsNode] provides a high quality multiline string dump via [toStringDeep]. The core members are the [name], [toDescription], [getProperties], [value], and [getChildren]. All other members exist typically to provide hints for how [toStringDeep] and debugging tools should format output.

In release mode, far less information is retained and some information may not print at all.

## 构造函数

### new

```dart
DiagnosticsNode({
  required String? name,
  DiagnosticsTreeStyle? style,
  bool showName = true,
  bool showSeparator = true,
  String? linePrefix,
})
```

Initializes the object.

The [style], [showName], and [showSeparator] arguments must not be null.

### message

```dart
DiagnosticsNode.message(
  String message, {
  DiagnosticsTreeStyle style = DiagnosticsTreeStyle.singleLine,
  DiagnosticLevel level = DiagnosticLevel.info,
  bool allowWrap = true,
})
```

Diagnostics containing just a string `message` and not a concrete name or value.

See also:

- [MessageProperty], which is better suited to messages that are to be formatted like a property with a separate name and message.

## 静态方法

### toJsonList

```dart
List<Map<String, Object?>> toJsonList(
  List<DiagnosticsNode>? nodes,
  DiagnosticsNode? parent,
  DiagnosticsSerializationDelegate delegate,
)
```

Serializes a [List] of [DiagnosticsNode]s to a JSON list according to the configuration provided by the [DiagnosticsSerializationDelegate].

The provided `nodes` may be properties or children of the `parent` [DiagnosticsNode].

## 实例属性

### allowNameWrap
no setter
Whether to wrap the name onto multiple lines or not.

### allowTruncate
no setter
Whether to allow truncation when displaying the node and its children.

### allowWrap
no setter
Whether to wrap text on onto multiple lines or not.

### emptyBodyDescription
no setter
Description to show if the node has no displayed properties or children.

### level
no setter
Priority level of the diagnostic used to control which diagnostics should be shown and filtered.

Typically this only makes sense to set to a different value than [DiagnosticLevel.info] for diagnostics representing properties. Some subclasses have a [level] argument to their constructor which influences the value returned here but other factors also influence it. For example, whether an exception is thrown computing a property value [DiagnosticLevel.error] is returned.

### linePrefix
Prefix to include at the start of each line.

### name
Label describing the [DiagnosticsNode], typically shown before a separator (see [showSeparator]).

The name will be omitted if the [showName] property is false.

### showName
Whether the name of the property should be shown when showing the default view of the tree.

This could be set to false (hiding the name) if the value's description will make the name self-evident.

### showSeparator
Whether to show a separator between [name] and description.

If false, name and description should be shown with no separation. `:` is typically used as a separator when displaying as text.

### style
Hint for how the node should be displayed.

### textTreeConfiguration
no setter
Returns a configuration specifying how this object should be rendered as text art.

### value
no setter
The actual object this is diagnostics data for.

## 实例方法

### getChildren

```dart
List<DiagnosticsNode> getChildren()
```

Children of this [DiagnosticsNode].

See also:

- [getProperties], which returns the properties of the [DiagnosticsNode] object.

### getProperties

```dart
List<DiagnosticsNode> getProperties()
```

Properties of this [DiagnosticsNode].

Properties and children are kept distinct even though they are both [List<DiagnosticsNode>] because they should be grouped differently.

### isFiltered

```dart
bool isFiltered(DiagnosticLevel minLevel)
```

Whether the diagnostic should be filtered due to its [level] being lower than `minLevel`.

If `minLevel` is [DiagnosticLevel.hidden] no diagnostics will be filtered. If `minLevel` is [DiagnosticLevel.off] all diagnostics will be filtered.

### toDescription

```dart
String toDescription({TextTreeConfiguration? parentConfiguration})
```

Returns a description with a short summary of the node itself not including children or properties.

`parentConfiguration` specifies how the parent is rendered as text art. For example, if the parent does not line break between properties, the description of a property should also be a single line if possible.

### toJsonMap

```dart
Map<String, Object?> toJsonMap(
  DiagnosticsSerializationDelegate delegate,
)
```

Serialize the node to a JSON map according to the configuration provided in the [DiagnosticsSerializationDelegate].

Subclasses should override if they have additional properties that are useful for the GUI tools that consume this JSON.

See also:

- [WidgetInspectorService], which forms the bridge between JSON returned by this method and interactive tree views in the Flutter IntelliJ plugin.

### toJsonMapIterative

```dart
Map<String, Object?> toJsonMapIterative(
  DiagnosticsSerializationDelegate delegate,
)
```

Iteratively serialize the node to a JSON map according to the configuration provided in the [DiagnosticsSerializationDelegate].

This is only used when [WidgetInspectorServiceExtensions.getRootWidgetTree] is called with fullDetails=false. To get the full widget details, including any details provided by subclasses, [toJsonMap] should be used instead.

See https://github.com/flutter/devtools/issues/8553 for details about this iterative approach.

### toString

```dart
String toString({
  TextTreeConfiguration? parentConfiguration,
  DiagnosticLevel minLevel = DiagnosticLevel.info,
})
```

override
Returns a string representation of this diagnostic that is compatible with the style of the parent if the node is not the root.

`parentConfiguration` specifies how the parent is rendered as text art. For example, if the parent places all properties on one line, the [toString] for each property should avoid line breaks if possible.

`minLevel` specifies the minimum [DiagnosticLevel] for properties included in the output.

In release mode, far less information is retained and some information may not print at all.

### toStringDeep

```dart
String toStringDeep({
  String prefixLineOne = '',
  String? prefixOtherLines,
  TextTreeConfiguration? parentConfiguration,
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
  int wrapWidth = 65,
})
```

Returns a string representation of this node and its descendants.

`prefixLineOne` will be added to the front of the first line of the output. `prefixOtherLines` will be added to the front of each other line. If `prefixOtherLines` is null, the `prefixLineOne` is used for every line. By default, there is no prefix.

`minLevel` specifies the minimum [DiagnosticLevel] for properties included in the output.

`wrapWidth` specifies the column number where word wrapping will be applied.

The [toStringDeep] method takes other arguments, but those are intended for internal use when recursing to the descendants, and so can be ignored.

In release mode, far less information is retained and some information may not print at all.

See also:

- [toString], for a brief description of the [value] but not its children.

### toTimelineArguments

```dart
Map<String, String>? toTimelineArguments()
```

Converts the properties ([getProperties]) of this node to a form useful for [Timeline] event arguments (as in [Timeline.startSync]).

Children ([getChildren]) are omitted.

This method is only valid in debug builds. In profile builds, this method throws an exception. In release builds it returns null.

See also:

- [toJsonMap], which converts this node to a structured form intended for data exchange (e.g. with an IDE).

