---
title: SemanticsData
slug: SemanticsData-class
---

Summary information about a [SemanticsNode] object.

A semantics node might [SemanticsNode.mergeAllDescendantsIntoThisNode], which means the individual fields on the semantics node don't fully describe the semantics at that node. This data structure contains the full semantics for the node.

Typically obtained from [SemanticsNode.getSemanticsData].

## 构造函数

### new

```dart
SemanticsData({
  required SemanticsFlags flagsCollection,
  required int actions,
  required String identifier,
  required Object? traversalParentIdentifier,
  required Object? traversalChildIdentifier,
  required AttributedString attributedLabel,
  required AttributedString attributedValue,
  required AttributedString attributedIncreasedValue,
  required AttributedString attributedDecreasedValue,
  required AttributedString attributedHint,
  required String tooltip,
  required TextDirection? textDirection,
  required Rect rect,
  required TextSelection? textSelection,
  required int? scrollIndex,
  required int? scrollChildCount,
  required double? scrollPosition,
  required double? scrollExtentMax,
  required double? scrollExtentMin,
  required int? platformViewId,
  required int? maxValueLength,
  required int? currentValueLength,
  required int headingLevel,
  required Uri? linkUrl,
  required SemanticsRole role,
  required Set<String>? controlsNodes,
  required SemanticsValidationResult validationResult,
  required ui.SemanticsHitTestBehavior hitTestBehavior,
  required SemanticsInputType inputType,
  required Locale? locale,
  required String? minValue,
  required String? maxValue,
  Set<SemanticsTag>? tags,
  Matrix4? transform,
  List<int>? customSemanticsActionIds,
})
```

Creates a semantics data object.

If [label] is not empty, then [textDirection] must also not be null.

## 实例属性

### actions
A bit field of [SemanticsAction]s that apply to this node.

### attributedDecreasedValue
The value that [value] will become after performing a [SemanticsAction.decrease] action in [AttributedString] format.

The reading direction is given by [textDirection].

See also [decreasedValue], which exposes just the raw text.

### attributedHint
A brief description of the result of performing an action on this node in [AttributedString] format.

The reading direction is given by [textDirection].

See also [hint], which exposes just the raw text.

### attributedIncreasedValue
The value that [value] will become after performing a [SemanticsAction.increase] action in [AttributedString] format.

The reading direction is given by [textDirection].

See also [increasedValue], which exposes just the raw text.

### attributedLabel
A textual description for the current label of the node in [AttributedString] format.

The reading direction is given by [textDirection].

See also [label], which exposes just the raw text.

### attributedValue
A textual description for the current value of the node in [AttributedString] format.

The reading direction is given by [textDirection].

See also [value], which exposes just the raw text.

### controlsNodes
{@macro flutter.semantics.SemanticsNode.controlsNodes}

{@macro flutter.semantics.SemanticsProperties.controlsNodes}

### currentValueLength
The current number of characters that have been entered into an editable text field.

For the purpose of this function a character is defined as one Unicode scalar value.

This should only be set when [SemanticsFlag.isTextField] is set. This must be set when [maxValueLength] is set.

### customSemanticsActionIds
The identifiers for the custom semantics actions and standard action overrides for this node.

The list must be sorted in increasing order.

See also:

- [CustomSemanticsAction], for an explanation of custom actions.

### decreasedValue
no setter
The value that [value] will become after performing a [SemanticsAction.decrease] action.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedDecreasedValue].

### flags
no setter
A bit field of [SemanticsFlag]s that apply to this node.

### flagsCollection
Semantics flags.

### headingLevel
Indicates that this subtree represents a heading.

A value of 0 indicates that it is not a heading. The value should be a number between 1 and 6, indicating the hierarchical level as a heading.

### hint
no setter
A brief description of the result of performing an action on this node.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedHint].

### hitTestBehavior
{@macro flutter.semantics.SemanticsProperties.hitTestBehavior}

### identifier
{@macro flutter.semantics.SemanticsProperties.identifier}

### increasedValue
no setter
The value that [value] will become after performing a [SemanticsAction.increase] action.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedIncreasedValue].

### inputType
{@macro flutter.semantics.SemanticsNode.inputType}

### label
no setter
A textual description for the current label of the node.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedLabel].

### linkUrl
The URL that this node links to.

See also:

- [SemanticsFlag.isLink], which indicates that this node is a link.

### locale
The locale for this semantics node.

Assistive technologies uses this property to correctly interpret the content of this semantics node.

### maxValue
{@macro flutter.semantics.SemanticsProperties.maxValue}

### maxValueLength
The maximum number of characters that can be entered into an editable text field.

For the purpose of this function a character is defined as one Unicode scalar value.

This should only be set when [SemanticsFlag.isTextField] is set. Defaults to null, which means no limit is imposed on the text field.

### minValue
{@macro flutter.semantics.SemanticsProperties.minValue}

### platformViewId
The id of the platform view, whose semantics nodes will be added as children to this node.

If this value is non-null, the SemanticsNode must not have any children as those would be replaced by the semantics nodes of the referenced platform view.

See also:

- [AndroidView], which is the platform view for Android.
- [UiKitView], which is the platform view for iOS.

### rect
The bounding box for this node in its coordinate system.

### role
{@macro flutter.semantics.SemanticsNode.role}

### scrollChildCount
The total number of scrollable children that contribute to semantics.

If the number of children are unknown or unbounded, this value will be null.

### scrollExtentMax
Indicates the maximum in-range value for [scrollPosition] if the node is scrollable.

This value may be infinity if the scroll is unbound.

See also:

- [ScrollPosition.maxScrollExtent], from where this value is usually taken.

### scrollExtentMin
Indicates the minimum in-range value for [scrollPosition] if the node is scrollable.

This value may be infinity if the scroll is unbound.

See also:

- [ScrollPosition.minScrollExtent], from where this value is usually taken.

### scrollIndex
The index of the first visible semantic child of a scroll node.

### scrollPosition
Indicates the current scrolling position in logical pixels if the node is scrollable.

The properties [scrollExtentMin] and [scrollExtentMax] indicate the valid in-range values for this property. The value for [scrollPosition] may (temporarily) be outside that range, e.g. during an overscroll.

See also:

- [ScrollPosition.pixels], from where this value is usually taken.

### tags
The set of [SemanticsTag]s associated with this node.

### textDirection
The reading direction for the text in [label], [value], [increasedValue], [decreasedValue], and [hint].

### textSelection
The currently selected text (or the position of the cursor) within [value] if this node represents a text field.

### tooltip
A textual description of the widget's tooltip.

The reading direction is given by [textDirection].

### transform
The transform from this node's coordinate system to its parent's coordinate system.

By default, the transform is null, which represents the identity transformation (i.e., that this node has the same coordinate system as its parent).

### traversalChildIdentifier
{@macro flutter.semantics.SemanticsProperties.traversalChildIdentifier}

### traversalParentIdentifier
{@macro flutter.semantics.SemanticsProperties.traversalParentIdentifier}

### validationResult
{@macro flutter.semantics.SemanticsProperties.validationResult}

### value
no setter
A textual description for the current value of the node.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedValue].

## 实例方法

### hasAction

```dart
bool hasAction(SemanticsAction action)
```

Whether [actions] contains the given action.

### hasFlag

```dart
bool hasFlag(SemanticsFlag flag)
```

Whether [flags] contains the given flag.

