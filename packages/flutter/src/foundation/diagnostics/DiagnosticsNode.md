---
title: DiagnosticsNode
slug: DiagnosticsNode-class
---

定义某个 [value] 的诊断数据。

在调试和 profile 模式下，[DiagnosticsNode] 通过 [toStringDeep] 提供高质量的多行字符串转储。核心成员是 [name]、[toDescription]、[getProperties]、[value] 和 [getChildren]。其他所有成员的存在通常是为了给 [toStringDeep] 和调试工具提供格式化输出方面的提示。

在 release 模式下，保留的信息要少得多，部分信息可能根本不会打印出来。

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

初始化该对象。

[style]、[showName] 和 [showSeparator] 参数不能为 null。

### message

```dart
DiagnosticsNode.message(
  String message, {
  DiagnosticsTreeStyle style = DiagnosticsTreeStyle.singleLine,
  DiagnosticLevel level = DiagnosticLevel.info,
  bool allowWrap = true,
})
```

仅包含字符串 `message`、没有具体名称或值的诊断信息。

另请参阅：

- [MessageProperty]，更适合用于需要像属性一样格式化、带有独立名称和消息的情形。

## 静态方法

### toJsonList

```dart
List<Map<String, Object?>> toJsonList(
  List<DiagnosticsNode>? nodes,
  DiagnosticsNode? parent,
  DiagnosticsSerializationDelegate delegate,
)
```

按照 [DiagnosticsSerializationDelegate] 提供的配置，将一个 [DiagnosticsNode] 的 [List] 序列化为 JSON 列表。

给定的 `nodes` 可以是 `parent`（[DiagnosticsNode]）的属性或子项。

## 实例属性

### allowNameWrap

无 setter
是否将名称换行显示为多行。

### allowTruncate

无 setter
显示该节点及其子项时是否允许截断。

### allowWrap

无 setter
是否将文本换行显示为多行。

### emptyBodyDescription

无 setter
若节点没有可显示的属性或子节点，用于展示的描述文字。

### level

无 setter
该诊断信息的优先级级别，用于控制应显示、筛选哪些诊断信息。

通常只有在表示属性的诊断信息中，才有必要将其设置为不同于 [DiagnosticLevel.info] 的值。部分子类的构造函数带有 [level] 参数，会影响此处返回的值，但也有其他因素会产生影响。例如，若计算某个属性值时抛出异常，则会返回 [DiagnosticLevel.error]。

### linePrefix

每一行开头添加的前缀。

### name

描述 [DiagnosticsNode] 的标签，通常显示在分隔符之前（参见 [showSeparator]）。

若 [showName] 属性为 false，则会省略该名称。

### showName

在显示树的默认视图时，是否显示属性名称。

如果属性值的描述已经能让名称显得多余，可以将其设为 false（隐藏名称）。

### showSeparator

是否在 [name] 与描述之间显示分隔符。

若为 false，则名称和描述之间不应有任何分隔。以文本形式显示时，通常用 `:` 作为分隔符。

### style

关于该节点应如何显示的提示。

### textTreeConfiguration

无 setter
返回一个配置，指定该对象应如何以文本艺术形式渲染。

### value

无 setter
此诊断数据所对应的实际对象。

## 实例方法

### getChildren

```dart
List<DiagnosticsNode> getChildren()
```

此 [DiagnosticsNode] 的子项。

另请参阅：

- [getProperties]，返回该 [DiagnosticsNode] 对象的属性。

### getProperties

```dart
List<DiagnosticsNode> getProperties()
```

此 [DiagnosticsNode] 的属性。

尽管属性和子项都是 [List<DiagnosticsNode>] 类型，但二者应保持区分，因为它们需要以不同方式分组。

### isFiltered

```dart
bool isFiltered(DiagnosticLevel minLevel)
```

当该诊断信息的 [level] 低于 `minLevel` 时，是否应被过滤掉。

若 `minLevel` 为 [DiagnosticLevel.hidden]，则不会过滤任何诊断信息。若 `minLevel` 为 [DiagnosticLevel.off]，则会过滤所有诊断信息。

### toDescription

```dart
String toDescription({TextTreeConfiguration? parentConfiguration})
```

返回该节点自身的简要描述，不包括子项或属性。

`parentConfiguration` 指定父节点以文本艺术形式渲染的方式。例如，若父节点在各属性之间不换行，则该属性的描述也应尽量保持单行。

### toJsonMap

```dart
Map<String, Object?> toJsonMap(
  DiagnosticsSerializationDelegate delegate,
)
```

按照 [DiagnosticsSerializationDelegate] 提供的配置，将该节点序列化为 JSON 映射。

若子类拥有对消费该 JSON 的 GUI 工具有用的额外属性，应对此方法进行重写。

另请参阅：

- [WidgetInspectorService]，是此方法返回的 JSON 与 Flutter IntelliJ 插件中交互式树视图之间的桥梁。

### toJsonMapIterative

```dart
Map<String, Object?> toJsonMapIterative(
  DiagnosticsSerializationDelegate delegate,
)
```

按照 [DiagnosticsSerializationDelegate] 提供的配置，迭代地将该节点序列化为 JSON 映射。

仅在以 fullDetails=false 调用 [WidgetInspectorServiceExtensions.getRootWidgetTree] 时使用。若要获取完整的组件详情（包括子类提供的任何详情），应改用 [toJsonMap]。

关于这种迭代方式的详情，请参阅 https://github.com/flutter/devtools/issues/8553。

### toString

```dart
String toString({
  TextTreeConfiguration? parentConfiguration,
  DiagnosticLevel minLevel = DiagnosticLevel.info,
})
```

重写
返回该诊断信息的字符串表示形式；若该节点不是根节点，则其样式与父节点保持一致。

`parentConfiguration` 指定父节点以文本艺术形式渲染的方式。例如，若父节点将所有属性都放在一行显示，则每个属性的 [toString] 也应尽量避免换行。

`minLevel` 指定输出中包含的属性所需的最低 [DiagnosticLevel]。

在 release 模式下，保留的信息要少得多，部分信息可能根本不会打印出来。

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

返回此节点及其后代节点的字符串表示形式。

`prefixLineOne` 会被添加到输出第一行的开头。`prefixOtherLines` 会被添加到其余每一行的开头。如果 `prefixOtherLines` 为 null，则每一行都使用 `prefixLineOne`。默认情况下不加任何前缀。

`minLevel` 指定输出中包含的属性所需的最低 [DiagnosticLevel]。

`wrapWidth` 指定应用自动换行的列号。

[toStringDeep] 方法还接受其他参数，但那些参数仅供递归处理后代节点时内部使用，可以忽略。

在 release 模式下，保留的信息要少得多，部分信息可能根本不会打印出来。

另请参阅：

- [toString]，简要描述 [value]，但不包括其子项。

### toTimelineArguments

```dart
Map<String, String>? toTimelineArguments()
```

将该节点的属性（[getProperties]）转换为适用于 [Timeline] 事件参数的形式（如 [Timeline.startSync] 中所用）。

子项（[getChildren]）会被省略。

此方法仅在调试构建中有效。在 profile 构建中，此方法会抛出异常；在 release 构建中，此方法返回 null。

另请参阅：

- [toJsonMap]，将该节点转换为适用于数据交换（例如与 IDE 交换数据）的结构化形式。
