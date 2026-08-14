---
title: TextTreeConfiguration
slug: TextTreeConfiguration-class
---

用于指定某个特定的 [DiagnosticsTreeStyle] 应如何渲染为文本艺术的配置。

在发布模式下，这些配置可能会被忽略，因为此时诊断信息会被压缩或截断以节省二进制文件大小。

另请参阅：

- [sparseTextConfiguration]，一种典型的样式。
- [transitionTextConfiguration]，一种复杂树样式的示例。
- [DiagnosticsNode.toStringDeep]，其代码使用 [TextTreeConfiguration] 为任意的 [DiagnosticsNode] 对象树渲染文本艺术。

## 构造函数

### new

```dart
TextTreeConfiguration({
  required String prefixLineOne,
  required String prefixOtherLines,
  required String prefixLastChildLineOne,
  required String prefixOtherLinesRootNode,
  required String linkCharacter,
  required String propertyPrefixIfChildren,
  required String propertyPrefixNoChildren,
  String lineBreak = '\n',
  bool lineBreakProperties = true,
  String afterName = ':',
  String afterDescriptionIfBody = '',
  String afterDescription = '',
  String beforeProperties = '',
  String afterProperties = '',
  String mandatoryAfterProperties = '',
  String propertySeparator = '',
  String bodyIndent = '',
  String footer = '',
  bool showChildren = true,
  bool addBlankLineIfNoChildren = true,
  bool isNameOnOwnLine = false,
  bool isBlankLineBetweenPropertiesAndChildren = true,
  String beforeName = '',
  String suffixLineOne = '',
  String mandatoryFooter = '',
})
```

创建一个描述如何将树渲染为文本的配置对象。

## 实例属性

### addBlankLineIfNoChildren

如果节点没有子节点，是否在其输出末尾添加一个空行。

关于将其设为 false 的示例，请参阅 [denseTextConfiguration]。

### afterDescription

紧跟在带有属性和/或子节点的节点的描述行之后添加的文本。

### afterDescriptionIfBody

如果带有属性和/或子节点的节点有主体，则紧跟在其描述行之后添加的文本。

### afterName

紧跟在节点名称之后添加的文本。

关于使用非 ":" 的值来实现自定义线条艺术样式的示例，请参阅 [transitionTextConfiguration]。

### afterProperties

在节点的属性之后添加的可选字符串。

参见 [beforeProperties] 的文档。

### beforeName

紧跟在节点名称之前添加的文本。

关于使用此字段实现自定义线条艺术样式的示例，请参阅 [errorTextConfiguration]。

### beforeProperties

在节点的属性之前添加的可选字符串。

仅当节点有属性时才会显示。关于使用此字段将属性列表用括号括起来的示例，请参阅 [singleLineTextConfiguration]。

### bodyIndent

添加到树节点主体所有行前的前缀。

主体是指节点中除名称和描述以外的所有内容。

### childLinkSpace

如果该节点是其父节点的最后一个子节点，因而不需要连接线，则改为绘制此空白字符来代替 childLink 字符。

### footer

以独立一行的形式，添加到非根节点末尾的页脚。

关于使用 footer 在节点周围绘制方框的示例，请参阅 [transitionTextConfiguration]。[footer] 的缩进量与 [prefixOtherLines] 相同。

### isBlankLineBetweenPropertiesAndChildren

如果属性和子节点都存在，则在两者之间添加一个空行。

### isNameOnOwnLine

名称是否应与描述显示在同一行。

### lineBreak

用于分隔行的字符（可以是一个或多个字符）。

通常应保持默认值 "\n"，除非该样式需要以不同方式处理换行，例如 [singleLineTextConfiguration] 的情况。

### lineBreakProperties

是在属性之间添加换行，还是将所有属性保留在同一行。

### linkCharacter

用于绘制连接父节点与子节点的线条的字符。

第一个子节点不需要连接线，但所有后续子节点都需要，连接线绘制在紧邻前一个兄弟节点左边缘的位置。

### mandatoryAfterProperties

无论节点是否有任何属性，都要强制添加在其属性之后的字符串。

### mandatoryFooter

即使对根节点也要添加的页脚。

### prefixLastChildLineOne

以此样式显示节点的最后一个子节点时，添加到首行的前缀。

### prefixLineOne

以此样式显示子节点时，添加到首行的前缀。

### prefixOtherLines

以此样式显示子节点时，添加到其余各行的前缀。

[prefixOtherLines] 通常应比 [prefixLineOne] 短一个字符。

### prefixOtherLinesRootNode

如果该节点是树的根节点，则为其其余各行额外添加的前缀。

### propertyPrefixIfChildren

如果节点有子节点，则添加在每个属性之前的前缀。

其作用与 [linkCharacter] 类似，只是有些配置会有意为其使用与 [linkCharacter] 不同的线条样式。

### propertyPrefixNoChildren

如果节点没有子节点，则添加在每个属性之前的前缀。

该字符串通常是与 [propertyPrefixIfChildren] 长度相同的空白字符串，但也可以有不同的长度。

### propertySeparator

添加在属性之间的属性分隔符。

关于使用此字段将属性渲染为逗号分隔列表的示例，请参阅 [singleLineTextConfiguration]。

### showChildren

是否应显示节点的子节点。

关于使用此字段隐藏节点所有子节点的示例，请参阅 [singleLineTextConfiguration]。

### suffixLineOne

添加到首行末尾、用于使其长度与页脚匹配的后缀。
