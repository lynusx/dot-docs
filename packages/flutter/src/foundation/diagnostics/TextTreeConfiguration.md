---
title: TextTreeConfiguration
slug: TextTreeConfiguration-class
---

Configuration specifying how a particular [DiagnosticsTreeStyle] should be rendered as text art.

In release mode, these configurations may be ignored, as diagnostics are compacted or truncated to save on binary size.

See also:

- [sparseTextConfiguration], which is a typical style.
- [transitionTextConfiguration], which is an example of a complex tree style.
- [DiagnosticsNode.toStringDeep], for code using [TextTreeConfiguration] to render text art for arbitrary trees of [DiagnosticsNode] objects.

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

Create a configuration object describing how to render a tree as text.

## 实例属性

### addBlankLineIfNoChildren
Whether to add a blank line at the end of the output for a node if it has no children.

See [denseTextConfiguration] for an example of setting this to false.

### afterDescription
Text to add immediately after the description line of a node with properties and/or children.

### afterDescriptionIfBody
Text to add immediately after the description line of a node with properties and/or children if the node has a body.

### afterName
Text added immediately after the name of the node.

See [transitionTextConfiguration] for an example of using a value other than ':' to achieve a custom line art style.

### afterProperties
Optional string to add after the properties of a node.

See documentation for [beforeProperties].

### beforeName
Text added immediately before the name of the node.

See [errorTextConfiguration] for an example of using this to achieve a custom line art style.

### beforeProperties
Optional string to add before the properties of a node.

Only displayed if the node has properties. See [singleLineTextConfiguration] for an example of using this field to enclose the property list with parenthesis.

### bodyIndent
Prefix to add to all lines of the body of the tree node.

The body is all content in the node other than the name and description.

### childLinkSpace
Whitespace to draw instead of the childLink character if this node is the last child of its parent so no link line is required.

### footer
Footer to add as its own line at the end of a non-root node.

See [transitionTextConfiguration] for an example of using footer to draw a box around the node. [footer] is indented the same amount as [prefixOtherLines].

### isBlankLineBetweenPropertiesAndChildren
Add a blank line between properties and children if both are present.

### isNameOnOwnLine
Whether the name should be displayed on the same line as the description.

### lineBreak
Character(s) to use to separate lines.

Typically leave set at the default value of '\n' unless this style needs to treat lines differently as is the case for [singleLineTextConfiguration].

### lineBreakProperties
Whether to place line breaks between properties or to leave all properties on one line.

### linkCharacter
Character to use to draw line linking parent to child.

The first child does not require a line but all subsequent children do with the line drawn immediately before the left edge of the previous sibling.

### mandatoryAfterProperties
Mandatory string to add after the properties of a node regardless of whether the node has any properties.

### mandatoryFooter
Footer to add even for root nodes.

### prefixLastChildLineOne
Prefix to add to the first line to display the last child of a node with this style.

### prefixLineOne
Prefix to add to the first line to display a child with this style.

### prefixOtherLines
Prefix to add to other lines to display a child with this style.

[prefixOtherLines] should typically be one character shorter than [prefixLineOne] is.

### prefixOtherLinesRootNode
Additional prefix to add to other lines of a node if this is the root node of the tree.

### propertyPrefixIfChildren
Prefix to add before each property if the node as children.

Plays a similar role to [linkCharacter] except that some configurations intentionally use a different line style than the [linkCharacter].

### propertyPrefixNoChildren
Prefix to add before each property if the node does not have children.

This string is typically a whitespace string the same length as [propertyPrefixIfChildren] but can have a different length.

### propertySeparator
Property separator to add between properties.

See [singleLineTextConfiguration] for an example of using this field to render properties as a comma separated list.

### showChildren
Whether the children of a node should be shown.

See [singleLineTextConfiguration] for an example of using this field to hide all children of a node.

### suffixLineOne
Suffix to add to end of the first line to make its length match the footer.

