---
title: SemanticsNode
slug: SemanticsNode-class
---

A node that represents some semantic data.

The semantics tree is maintained during the semantics phase of the pipeline (i.e., during [PipelineOwner.flushSemantics]), which happens after compositing. The semantics tree is then uploaded into the engine for use by assistive technology.

## 构造函数

### new

```dart
SemanticsNode({Key? key, VoidCallback? showOnScreen})
```

Creates a semantic node.

Each semantic node has a unique identifier that is assigned when the node is created.

### root

```dart
SemanticsNode.root({
  Key? key,
  VoidCallback? showOnScreen,
  required SemanticsOwner owner,
})
```

Creates a semantic node to represent the root of the semantics tree.

The root node is assigned an identifier of zero.

## 实例属性

### areUserActionsBlocked
no setter
Whether the user can interact with this node in assistive technologies.

This node can still receive accessibility focus even if this is true. Setting this to true prevents the user from activating pointer related [SemanticsAction]s, such as [SemanticsAction.tap] or [SemanticsAction.longPress].

### attached
no setter
Whether the semantics tree this node belongs to is attached to a [SemanticsOwner].

This becomes true during the call to [attach].

This becomes false during the call to [detach].

### attributedDecreasedValue
no setter
The value in [AttributedString] format that [value] or [attributedValue] will have after a [SemanticsAction.decrease] action has been performed.

This property is only valid if the [SemanticsAction.decrease] action is available on this node.

The reading direction is given by [textDirection].

See also [decreasedValue], which exposes just the raw text.

### attributedHint
no setter
A brief description of the result of performing an action on this node in [AttributedString] format.

The reading direction is given by [textDirection].

See also [hint], which exposes just the raw text.

### attributedIncreasedValue
no setter
The value in [AttributedString] format that [value] or [attributedValue] will have after a [SemanticsAction.increase] action has been performed.

This property is only valid if the [SemanticsAction.increase] action is available on this node.

The reading direction is given by [textDirection].

See also [increasedValue], which exposes just the raw text.

### attributedLabel
no setter
A textual description of this node in [AttributedString] format.

The reading direction is given by [textDirection].

See also [label], which exposes just the raw text.

### attributedValue
no setter
A textual description for the current value of the node in [AttributedString] format.

The reading direction is given by [textDirection].

See also [value], which exposes just the raw text.

### childrenCount
no setter
The number of children this node has in hit-test(paint) order.

### childrenCountInTraversalOrder
no setter
The number of children this node has in traversal order.

### controlsNodes
no setter
{@template flutter.semantics.SemanticsNode.controlsNodes}
The [SemanticsNode.identifier]s of widgets controlled by this node.
{@endtemplate}

{@macro flutter.semantics.SemanticsProperties.controlsNodes}

### currentValueLength
no setter
The current number of characters that have been entered into an editable text field.

For the purpose of this function a character is defined as one Unicode scalar value.

This should only be set when [SemanticsFlag.isTextField] is set. Must be set when [maxValueLength] is set.

### debugIsDirty
no setter
When asserts are enabled, returns whether node is marked as dirty.

Otherwise, returns null.

This getter is intended for use in framework unit tests. Applications must not depend on its value.

### decreasedValue
no setter
The value that [value] will have after a [SemanticsAction.decrease] action has been performed.

This property is only valid if the [SemanticsAction.decrease] action is available on this node.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedDecreasedValue].

### depth
no setter
The depth of this node in the semantics tree.

The depth of nodes in a tree monotonically increases as you traverse down the tree.  There's no guarantee regarding depth between siblings.

The depth is used to ensure that nodes are processed in depth order.

### flagsCollection
no setter
Semantics flags.

### hasChildren
no setter
Whether this node has a non-zero number of children.

### headingLevel
no setter
The level of the widget as a heading within the structural hierarchy of the screen. A value of 1 indicates the highest level of structural hierarchy. A value of 2 indicates the next level, and so on.

### hint
no setter
A brief description of the result of performing an action on this node.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedHint].

### hintOverrides
no setter
Provides hint values which override the default hints on supported platforms.

### hitTestBehavior
no setter
{@macro flutter.semantics.SemanticsProperties.hitTestBehavior}

### id
no setter
The unique identifier for this node.

The root node has an id of zero. Other nodes are given a unique id when they are attached to a [SemanticsOwner]. If they are detached, their ids are invalid and should not be used.

In rare circumstances, id may change if this node is detached and re-attached to the [SemanticsOwner]. This should only happen when the application has generated too many semantics nodes.

### identifier
no setter
{@macro flutter.semantics.SemanticsProperties.identifier}

### increasedValue
no setter
The value that [value] will have after a [SemanticsAction.increase] action has been performed.

This property is only valid if the [SemanticsAction.increase] action is available on this node.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedIncreasedValue].

### indexInParent
The index of this node within the parent's list of semantic children.

This includes all semantic nodes, not just those currently in the child list. For example, if a scrollable has five children but the first two are not visible (and thus not included in the list of children), then the index of the last node will still be 4.

### inputType
no setter
{@template flutter.semantics.SemanticsNode.inputType}
The input type for of a editable node.

This property is only used when this node represents a text field.

Assistive technologies use this property to provide better information to users. For example, screen reader reads out the input type of text field when focused.
{@endtemplate}

### isInvisible
no setter
Whether the node is invisible.

A node whose [rect] is outside of the bounds of the screen and hence not reachable for users is considered invisible if its semantic information is not merged into a (partially) visible parent as indicated by [isMergedIntoParent].

An invisible node can be safely dropped from the semantic tree without losing semantic information that is relevant for describing the content currently shown on screen.

### isMergedIntoParent
no setter
Whether this node merges its semantic information into an ancestor node.

This value indicates whether this node has any ancestors with [mergeAllDescendantsIntoThisNode] set to true.

### isMultiline
no setter
If this node represents a text field, this indicates whether or not it's a multiline text field.

### isPartOfNodeMerging
no setter
Whether this node is taking part in a merge of semantic information.

This returns true if the node is either merged into an ancestor node or if decedent nodes are merged into this node.

See also:

- [isMergedIntoParent]
- [mergeAllDescendantsIntoThisNode]

### key
Uniquely identifies this node in the list of sibling nodes.

Keys are used during the construction of the semantics tree. They are not transferred to the engine.

### label
no setter
A textual description of this node.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedLabel].

### linkUrl
no setter
The URL that this node links to.

### maxValue
no setter
{@macro flutter.semantics.SemanticsProperties.maxValue}

### maxValueLength
no setter
The maximum number of characters that can be entered into an editable text field.

For the purpose of this function a character is defined as one Unicode scalar value.

This should only be set when [SemanticsFlag.isTextField] is set. Defaults to null, which means no limit is imposed on the text field.

### mergeAllDescendantsIntoThisNode
no setter
Whether this node and all of its descendants should be treated as one logical entity.

### minValue
no setter
{@macro flutter.semantics.SemanticsProperties.minValue}

### owner
no setter
The owner for this node (null if unattached).

The entire semantics tree that this node belongs to will have the same owner.

### parent
no setter
The parent of this node in the semantics tree.

The [parent] of the root node in the semantics tree is null.

### parentPaintClipRect
The paint clip from an ancestor that was applied to this node.

Expressed in the coordinate system of the node. May be null if no clip has been applied.

Descendant [SemanticsNode]s that are positioned outside of this rect will either be excluded from the semantics tree (if they have no overlap with [parentSemanticsClipRect]) or they will be included and marked as hidden (if they are overlapping with [parentSemanticsClipRect]).

This rect is completely enclosed by [parentSemanticsClipRect].

If this rect is null [parentSemanticsClipRect] also has to be null.

### parentSemanticsClipRect
The semantic clip from an ancestor that was applied to this node.

Expressed in the coordinate system of the node. May be null if no clip has been applied.

Descendant [SemanticsNode]s that are positioned outside of this rect will be excluded from the semantics tree. Descendant [SemanticsNode]s that are overlapping with this rect, but are outside of [parentPaintClipRect] will be included in the tree, but they will be marked as hidden because they are assumed to be not visible on screen.

If this rect is null, all descendant [SemanticsNode]s outside of [parentPaintClipRect] will be excluded from the tree.

If this rect is non-null it has to completely enclose [parentPaintClipRect]. If [parentPaintClipRect] is null this property is also null.

### platformViewId
no setter
The id of the platform view, whose semantics nodes will be added as children to this node.

If this value is non-null, the SemanticsNode must not have any children as those would be replaced by the semantics nodes of the referenced platform view.

See also:

- [AndroidView], which is the platform view for Android.
- [UiKitView], which is the platform view for iOS.

### rect
no setter
The bounding box for this node in its coordinate system.

### role
no setter
{@template flutter.semantics.SemanticsNode.role}
The role this node represents

A semantics node's role helps assistive technologies, such as screen readers, understand and interact with the UI correctly.

For a list of possible roles, see [SemanticsRole].
{@endtemplate}

### scrollChildCount
no setter
The total number of scrollable children that contribute to semantics.

If the number of children are unknown or unbounded, this value will be null.

### scrollExtentMax
no setter
Indicates the maximum in-range value for [scrollPosition] if the node is scrollable.

This value may be infinity if the scroll is unbound.

See also:

- [ScrollPosition.maxScrollExtent], from where this value is usually taken.

### scrollExtentMin
no setter
Indicates the minimum in-range value for [scrollPosition] if the node is scrollable.

This value may be infinity if the scroll is unbound.

See also:

- [ScrollPosition.minScrollExtent] from where this value is usually taken.

### scrollIndex
no setter
The index of the first visible semantic child of a scroll node.

### scrollPosition
no setter
Indicates the current scrolling position in logical pixels if the node is scrollable.

The properties [scrollExtentMin] and [scrollExtentMax] indicate the valid in-range values for this property. The value for [scrollPosition] may (temporarily) be outside that range, e.g. during an overscroll.

See also:

- [ScrollPosition.pixels], from where this value is usually taken.

### sortKey
no setter
Determines the position of this node among its siblings in the traversal sort order.

This is used to describe the order in which the semantic node should be traversed by the accessibility services on the platform (e.g. VoiceOver on iOS and TalkBack on Android).

### tags
The [SemanticsTag]s this node is tagged with.

Tags are used during the construction of the semantics tree. They are not transferred to the engine.

### textDirection
no setter
The reading direction for [label], [value], [hint], [increasedValue], and [decreasedValue].

### textSelection
no setter
The currently selected text (or the position of the cursor) within [value] if this node represents a text field.

### tooltip
no setter
A textual description of the widget's tooltip.

The reading direction is given by [textDirection].

### transform
no setter
The transform from this node's coordinate system to its parent's coordinate system.

By default, the transform is null, which represents the identity transformation (i.e., that this node has the same coordinate system as its parent).

### traversalChildIdentifier
no setter
{@macro flutter.semantics.SemanticsProperties.traversalChildIdentifier}

### traversalParent
no setter
The real parent of this node in traversal order.

This is useful for an [OverlayPortal] or a similar scenario where the node's hit-test parent (i.e., [parent]) and its traversal parent (i.e., [traversalParent]) are different. If this node indicates an overlay portal child, [traversalParent] is its overlay portal parent node in traversal order. Otherwise, it is the same as [parent]. The [traversalParent] is used when the transform of this node needs to be updated in traversal order.

### traversalParentIdentifier
no setter
{@macro flutter.semantics.SemanticsProperties.traversalParentIdentifier}

### validationResult
no setter
{@macro flutter.semantics.SemanticsProperties.validationResult}

### value
no setter
A textual description for the current value of the node.

The reading direction is given by [textDirection].

This exposes the raw text of the [attributedValue].

## 实例方法

### attach

```dart
void attach(SemanticsOwner owner)
```

Mark this node as attached to the given owner.

### debugListChildrenInOrder

```dart
List<SemanticsNode> debugListChildrenInOrder(
  DebugSemanticsDumpOrder childOrder,
)
```

Returns the list of direct children of this node in the specified order.

### detach

```dart
void detach()
```

Mark this node as detached from its owner.

### getSemanticsData

```dart
SemanticsData getSemanticsData()
```

Returns a summary of the semantics for this node.

If this node has [mergeAllDescendantsIntoThisNode], then the returned data includes the information from this node's descendants. Otherwise, the returned data matches the data on this node.

### hasFlag

```dart
bool hasFlag(SemanticsFlag flag)
```

Whether this node currently has a given [SemanticsFlag].

### isTagged

```dart
bool isTagged(SemanticsTag tag)
```

Whether this node is tagged with `tag`.

### sendEvent

```dart
void sendEvent(SemanticsEvent event)
```

Sends a [SemanticsEvent] associated with this [SemanticsNode].

Semantics events should be sent to inform interested parties (like the accessibility system of the operating system) about changes to the UI.

### toStringDeep

```dart
String toStringDeep({
  String prefixLineOne = '',
  String? prefixOtherLines,
  DiagnosticLevel minLevel = DiagnosticLevel.debug,
  DebugSemanticsDumpOrder childOrder = DebugSemanticsDumpOrder.traversalOrder,
  int wrapWidth = 65,
})
```

override
Returns a string representation of this node and its descendants.

The order in which the children of the [SemanticsNode] will be printed is controlled by the [childOrder] parameter.

### updateWith

```dart
void updateWith({
  required SemanticsConfiguration? config,
  List<SemanticsNode>? childrenInInversePaintOrder,
})
```

Reconfigures the properties of this object to describe the configuration provided in the `config` argument and the children listed in the `childrenInInversePaintOrder` argument.

The arguments may be null; this represents an empty configuration (all values at their defaults, no children).

No reference is kept to the [SemanticsConfiguration] object, but the child list is used as-is and should therefore not be changed after this call.

### visitChildren

```dart
void visitChildren(SemanticsNodeVisitor visitor)
```

Visits the immediate children of this node.

This function calls visitor for each immediate child until visitor returns false.

