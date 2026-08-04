---
title: SemanticsConfiguration
slug: SemanticsConfiguration-class
---

Describes the semantic information associated with the owning [RenderObject].

The information provided in the configuration is used to generate the semantics tree.

## 实例属性

### accessibilityFocusBlockType
no setter
Whether the owning [RenderObject] and its subtree is blocked in the a11y focus (different from input focus).

### attributedDecreasedValue
no setter
The value that [value] will have after performing a [SemanticsAction.decrease] action in [AttributedString] format.

One of the [attributedDecreasedValue] or [decreasedValue] must be set if a handler for [SemanticsAction.decrease] is provided and one of the [value] or [attributedValue] is set.

The reading direction is given by [textDirection].

See also:

- [decreasedValue], which is the raw text of this property.

### attributedHint
no setter
A brief description of the result of performing an action on this node in [AttributedString] format.

On iOS this is used for the `accessibilityAttributedHint` property defined in the `UIAccessibility` Protocol. On Android it is concatenated together with [attributedLabel] and [attributedValue] in the following order: [attributedValue], [attributedLabel], [attributedHint]. The concatenated value is then used as the `Text` description.

The reading direction is given by [textDirection].

See also:

- [hint], which is the raw text of this property.

### attributedIncreasedValue
no setter
The value that [value] will have after performing a [SemanticsAction.increase] action in [AttributedString] format.

One of the [attributedIncreasedValue] or [increasedValue] must be set if a handler for [SemanticsAction.increase] is provided and one of the [value] or [attributedValue] is set.

The reading direction is given by [textDirection].

See also:

- [increasedValue], which is the raw text of this property.

### attributedLabel
no setter
A textual description of the owning [RenderObject] in [AttributedString] format.

On iOS this is used for the `accessibilityAttributedLabel` property defined in the `UIAccessibility` Protocol. On Android it is concatenated together with [attributedValue] and [attributedHint] in the following order: [attributedValue], [attributedLabel], [attributedHint]. The concatenated value is then used as the `Text` description.

The reading direction is given by [textDirection].

See also:

- [label], which is the raw text of this property.

### attributedValue
no setter
A textual description for the current value of the owning [RenderObject] in [AttributedString] format.

On iOS this is used for the `accessibilityAttributedValue` property defined in the `UIAccessibility` Protocol. On Android it is concatenated together with [attributedLabel] and [attributedHint] in the following order: [attributedValue], [attributedLabel], [attributedHint]. The concatenated value is then used as the `Text` description.

The reading direction is given by [textDirection].

See also:

- [value], which is the raw text of this property.
- [attributedIncreasedValue], which describes what [value] will be after performing [SemanticsAction.increase].
- [attributedDecreasedValue], which describes what [value] will be after performing [SemanticsAction.decrease].

### childConfigurationsDelegate
no setter
A delegate that decides how to handle [SemanticsConfiguration]s produced in the widget subtree.

The [SemanticsConfiguration]s are produced by rendering objects in the subtree and want to merge up to their parent. This delegate can decide which of these should be merged together to form sibling SemanticsNodes and which of them should be merged upwards into the parent SemanticsNode.

The input list of [SemanticsConfiguration]s can be empty if the rendering object of this semantics configuration is a leaf node or child rendering objects do not contribute to the semantics.

### controlsNodes
no setter
The [SemanticsNode.identifier]s of widgets controlled by this node.

### currentValueLength
no setter
The current number of characters that have been entered into an editable text field.

For the purpose of this function a character is defined as one Unicode scalar value.

This should only be set when [isTextField] is true. Must be set when [maxValueLength] is set.

### customSemanticsActions
no setter
The handlers for each supported [CustomSemanticsAction].

Whenever a custom accessibility action is added to a node, the action [SemanticsAction.customAction] is automatically added. A handler is created which uses the passed argument to lookup the custom action handler from this map and invoke it, if present.

### decreasedValue
no setter
The value that [value] will have after performing a [SemanticsAction.decrease] action.

Setting this attribute will override the [attributedDecreasedValue].

One of the [attributedDecreasedValue] or [decreasedValue] must be set if a handler for [SemanticsAction.decrease] is provided and one of the [value] or [attributedValue] is set.

The reading direction is given by [textDirection].

- [attributedDecreasedValue], which is the [AttributedString] of this property.

### explicitChildNodes
Whether the configuration forces all children of the owning [RenderObject] that want to contribute semantic information to the semantics tree to do so in the form of explicit [SemanticsNode]s.

When set to false children of the owning [RenderObject] are allowed to annotate [SemanticsNode]s of their parent with the semantic information they want to contribute to the semantic tree. When set to true the only way for children of the owning [RenderObject] to contribute semantic information to the semantic tree is to introduce new explicit [SemanticsNode]s to the tree.

This setting is often used in combination with [isSemanticBoundary] to create semantic boundaries that are either writable or not for children.

### hasBeenAnnotated
no setter
Whether this configuration is empty.

An empty configuration doesn't contain any semantic information that it wants to contribute to the semantics tree.

### hasImplicitScrolling
no setter
Whether the platform can scroll the semantics node when the user attempts to move focus to an offscreen child.

For example, a [ListView] widget has implicit scrolling so that users can easily move to the next visible set of children. A [TabBar] widget does not have implicit scrolling, so that users can navigate into the tab body when reaching the end of the tab bar.

### headingLevel
no setter
Indicates the heading level in the document structure.

This is only used for web semantics, and is ignored on other platforms.

### hint
no setter
A brief description of the result of performing an action on this node.

Setting this attribute will override the [attributedHint].

The reading direction is given by [textDirection].

See also:

- [attributedHint], which is the [AttributedString] of this property.

### hintOverrides
no setter
Provides hint values which override the default hints on supported platforms.

### hitTestBehavior
no setter
{@macro flutter.semantics.SemanticsProperties.hitTestBehavior}

### identifier
no setter
{@macro flutter.semantics.SemanticsProperties.identifier}

### increasedValue
no setter
The value that [value] will have after performing a [SemanticsAction.increase] action.

Setting this attribute will override the [attributedIncreasedValue].

One of the [attributedIncreasedValue] or [increasedValue] must be set if a handler for [SemanticsAction.increase] is provided and one of the [value] or [attributedValue] is set.

The reading direction is given by [textDirection].

See also:

- [attributedIncreasedValue], which is the [AttributedString] of this property.

### indexInParent
no setter
The index of this node within the parent's list of semantic children.

This includes all semantic nodes, not just those currently in the child list. For example, if a scrollable has five children but the first two are not visible (and thus not included in the list of children), then the index of the last node will still be 4.

### inputType
no setter
{@macro flutter.semantics.SemanticsProperties.inputType}

### isBlockingSemanticsOfPreviouslyPaintedNodes
Whether the owning [RenderObject] makes other [RenderObject]s previously painted within the same semantic boundary unreachable for accessibility purposes.

If set to true, the semantic information for all siblings and cousins of this node, that are earlier in a depth-first pre-order traversal, are dropped from the semantics tree up until a semantic boundary (as defined by [isSemanticBoundary]) is reached.

If [isSemanticBoundary] and [isBlockingSemanticsOfPreviouslyPaintedNodes] is set on the same node, all previously painted siblings and cousins up until the next ancestor that is a semantic boundary are dropped.

Paint order as established by [RenderObject.visitChildrenForSemantics] is used to determine if a node is previous to this one.

### isBlockingUserActions
Whether to block pointer related user actions for the rendering subtree.

Setting this to true will prevent users from interacting with the rendering object produces this semantics configuration and its subtree through pointer-related [SemanticsAction]s in assistive technologies.

The [SemanticsNode] created from this semantics configuration is still focusable by assistive technologies. Only pointer-related [SemanticsAction]s, such as [SemanticsAction.tap] or its friends, are blocked.

If this semantics configuration is merged into a parent semantics node, only the [SemanticsAction]s from this rendering object and the rendering objects in the subtree are blocked.

### isButton
no setter
Whether the owning [RenderObject] is a button (true) or not (false).

### isCheckStateMixed
no setter
If this node has tristate that can be controlled by the user, whether that state is in its mixed state.

Do not call the setter for this field if the owning [RenderObject] doesn't have checked/unchecked state that can be controlled by the user.

The getter returns null if the owning [RenderObject] does not have mixed checked state.

### isChecked
no setter
If this node has Boolean state that can be controlled by the user, whether that state is checked or unchecked, corresponding to true and false, respectively.

Do not call the setter for this field if the owning [RenderObject] doesn't have checked/unchecked state that can be controlled by the user.

The getter returns null if the owning [RenderObject] does not have checked/unchecked state.

### isEnabled
no setter
Whether the owning [RenderObject] is currently enabled.

A disabled object does not respond to user interactions. Only objects that usually respond to user interactions, but which currently do not (like a disabled button) should be marked as disabled.

The setter should not be called for objects (like static text) that never respond to user interactions.

The getter will return null if the owning [RenderObject] doesn't support the concept of being enabled/disabled.

This property does not control whether semantics are enabled. If you wish to disable semantics for a particular widget, you should use an [ExcludeSemantics] widget.

### isExpanded
no setter
If this node has Boolean state that can be controlled by the user, whether that state is expanded or collapsed, corresponding to true and false, respectively.

Do not call the setter for this field if the owning [RenderObject] doesn't have expanded/collapsed state that can be controlled by the user.

The getter returns null if the owning [RenderObject] does not have expanded/collapsed state.

### isFocusable
no setter
Whether the owning [RenderObject] can hold the input focus.

### isFocused
no setter
Whether the owning [RenderObject] currently holds the input focus.

### isHeader
no setter
Whether the owning [RenderObject] is a header (true) or not (false).

### isHidden
no setter
Whether the owning [RenderObject] is considered hidden.

Hidden elements are currently not visible on screen. They may be covered by other elements or positioned outside of the visible area of a viewport.

Hidden elements cannot gain accessibility focus though regular touch. The only way they can be focused is by moving the focus to them via linear navigation.

Platforms are free to completely ignore hidden elements and new platforms are encouraged to do so.

Instead of marking an element as hidden it should usually be excluded from the semantics tree altogether. Hidden elements are only included in the semantics tree to work around platform limitations and they are mainly used to implement accessibility scrolling on iOS.

### isImage
no setter
Whether the semantics node represents an image.

### isInMutuallyExclusiveGroup
no setter
Whether the owning RenderObject corresponds to UI that allows the user to pick one of several mutually exclusive options.

For example, a [Radio] button is in a mutually exclusive group because only one radio button in that group can be marked as [isChecked].

### isKeyboardKey
no setter
Whether the owning [RenderObject] is a keyboard key (true) or not (false).

### isLink
no setter
Whether the owning [RenderObject] is a link (true) or not (false).

### isMergingSemanticsOfDescendants
no setter
Whether the semantic information provided by the owning [RenderObject] and all of its descendants should be treated as one logical entity.

If set to true, the descendants of the owning [RenderObject]'s [SemanticsNode] will merge their semantic information into the [SemanticsNode] representing the owning [RenderObject].

Setting this to true requires that [isSemanticBoundary] is also true.

### isMultiline
no setter
Whether the text field is multiline.

This option is usually set in combination with [isTextField] to indicate that the text field is configured to be multiline.

### isObscured
no setter
Whether [value] should be obscured.

This option is usually set in combination with [isTextField] to indicate that the text field contains a password (or other sensitive information). Doing so instructs screen readers to not read out [value].

### isReadOnly
no setter
Whether the owning [RenderObject] is read only.

Only applicable when [isTextField] is true.

### isRequired
no setter
Whether the semantics node has a required state.

Do not call the setter for this field if the owning [RenderObject] doesn't have a required state that can be controlled by the user.

The getter returns null if the owning [RenderObject] does not have a required state.

See also:

- [SemanticsFlag.isRequired], for a full description of required nodes.

### isSelected
no setter
Whether the owning [RenderObject] is selected (true) or not (false).

This is different from having accessibility focus. The element that is accessibility focused may or may not be selected; e.g. a [ListTile] can have accessibility focus but have its [ListTile.selected] property set to false, in which case it will not be flagged as selected.

### isSemanticBoundary
no setter
Whether the [RenderObject] owner of this configuration wants to own its own [SemanticsNode].

When set to true semantic information associated with the [RenderObject] owner of this configuration or any of its descendants will not leak into parents. The [SemanticsNode] generated out of this configuration will act as a boundary.

Whether descendants of the owning [RenderObject] can add their semantic information to the [SemanticsNode] introduced by this configuration is controlled by [explicitChildNodes].

This has to be true if [isMergingSemanticsOfDescendants] is also true.

### isSlider
no setter
Whether the owning [RenderObject] is a slider (true) or not (false).

### isTextField
no setter
Whether the owning [RenderObject] is a text field.

### isToggled
no setter
If this node has Boolean state that can be controlled by the user, whether that state is on or off, corresponding to true and false, respectively.

Do not call the setter for this field if the owning [RenderObject] doesn't have on/off state that can be controlled by the user.

The getter returns null if the owning [RenderObject] does not have on/off state.

### label
no setter
A textual description of the owning [RenderObject].

Setting this attribute will override the [attributedLabel].

The reading direction is given by [textDirection].

See also:

- [attributedLabel], which is the [AttributedString] of this property.

### linkUrl
no setter
The URL that the owning [RenderObject] links to.

### liveRegion
no setter
Whether the semantics node is a live region.

A live region indicates that updates to semantics node are important. Platforms may use this information to make polite announcements to the user to inform them of updates to this node.

An example of a live region is a [SnackBar] widget. On Android and iOS, live region causes a polite announcement to be generated automatically, even if the widget does not have accessibility focus. This announcement may not be spoken if the OS accessibility services are already announcing something else, such as reading the label of a focused widget or providing a system announcement.

See also:

- [SemanticsFlag.isLiveRegion], the semantics flag that this setting controls.

### locale
The locale of the resulting semantics node if this configuration formed one.

This is used internally to track the inherited locale from parent rendering object and should not be used directly.

To set a locale for a rendering object, use [localeForSubtree] instead.

### localeForSubtree
no setter
The locale for widgets in the subtree.

### maxValue
no setter
{@macro flutter.semantics.SemanticsProperties.maxValue}

### maxValueLength
no setter
The maximum number of characters that can be entered into an editable text field.

For the purpose of this function a character is defined as one Unicode scalar value.

This should only be set when [isTextField] is true. Defaults to null, which means no limit is imposed on the text field.

### minValue
no setter
{@macro flutter.semantics.SemanticsProperties.minValue}

### namesRoute
no setter
Whether the semantics node contains the label of a route.

See also:

- [SemanticsFlag.namesRoute], for a full description of route naming.

### onCollapse
no setter
The handler for [SemanticsAction.collapse].

This is a request to collapse the currently focused node.

### onCopy
no setter
The handler for [SemanticsAction.copy].

This is a request to copy the current selection to the clipboard.

TalkBack users on Android can trigger this action from the local context menu of a text field, for example.

### onCut
no setter
The handler for [SemanticsAction.cut].

This is a request to cut the current selection and place it in the clipboard.

TalkBack users on Android can trigger this action from the local context menu of a text field, for example.

### onDecrease
no setter
The handler for [SemanticsAction.decrease].

This is a request to decrease the value represented by the widget. For example, this action might be recognized by a slider control.

If [value] is set, [decreasedValue] must also be provided and [onDecrease] must ensure that [value] will be set to [decreasedValue].

VoiceOver users on iOS can trigger this action by swiping down with one finger. TalkBack users on Android can trigger this action by pressing the volume down button.

### onDidGainAccessibilityFocus
no setter
The handler for [SemanticsAction.didGainAccessibilityFocus].

This handler is invoked when the node annotated with this handler gains the accessibility focus. The accessibility focus is the green (on Android with TalkBack) or black (on iOS with VoiceOver) rectangle shown on screen to indicate what element an accessibility user is currently interacting with.

The accessibility focus is different from the input focus. The input focus is usually held by the element that currently responds to keyboard inputs. Accessibility focus and input focus can be held by two different nodes!

See also:

- [onDidLoseAccessibilityFocus], which is invoked when the accessibility focus is removed from the node.
- [FocusNode], [FocusScope], [FocusManager], which manage the input focus.

### onDidLoseAccessibilityFocus
no setter
The handler for [SemanticsAction.didLoseAccessibilityFocus].

This handler is invoked when the node annotated with this handler loses the accessibility focus. The accessibility focus is the green (on Android with TalkBack) or black (on iOS with VoiceOver) rectangle shown on screen to indicate what element an accessibility user is currently interacting with.

The accessibility focus is different from the input focus. The input focus is usually held by the element that currently responds to keyboard inputs. Accessibility focus and input focus can be held by two different nodes!

See also:

- [onDidGainAccessibilityFocus], which is invoked when the node gains accessibility focus.
- [FocusNode], [FocusScope], [FocusManager], which manage the input focus.

### onDismiss
no setter
The handler for [SemanticsAction.dismiss].

This is a request to dismiss the currently focused node.

TalkBack users on Android can trigger this action in the local context menu, and VoiceOver users on iOS can trigger this action with a standard gesture or menu option.

### onExpand
no setter
The handler for [SemanticsAction.expand].

This is a request to expand the currently focused node.

### onFocus
no setter
{@macro flutter.semantics.SemanticsProperties.onFocus}

### onIncrease
no setter
The handler for [SemanticsAction.increase].

This is a request to increase the value represented by the widget. For example, this action might be recognized by a slider control.

If [value] is set, [increasedValue] must also be provided and [onIncrease] must ensure that [value] will be set to [increasedValue].

VoiceOver users on iOS can trigger this action by swiping up with one finger. TalkBack users on Android can trigger this action by pressing the volume up button.

### onLongPress
no setter
The handler for [SemanticsAction.longPress].

This is the semantic equivalent of a user pressing and holding the screen with the finger for a few seconds without moving it.

VoiceOver users on iOS and TalkBack users on Android can trigger this action by double-tapping the screen without lifting the finger after the second tap.

### onMoveCursorBackwardByCharacter
no setter
The handler for [SemanticsAction.moveCursorBackwardByCharacter].

This handler is invoked when the user wants to move the cursor in a text field backward by one character.

TalkBack users can trigger this by pressing the volume down key while the input focus is in a text field.

### onMoveCursorBackwardByWord
no setter
The handler for [SemanticsAction.moveCursorBackwardByWord].

This handler is invoked when the user wants to move the cursor in a text field backward by one word.

TalkBack users can trigger this by pressing the volume down key while the input focus is in a text field.

### onMoveCursorForwardByCharacter
no setter
The handler for [SemanticsAction.moveCursorForwardByCharacter].

This handler is invoked when the user wants to move the cursor in a text field forward by one character.

TalkBack users can trigger this by pressing the volume up key while the input focus is in a text field.

### onMoveCursorForwardByWord
no setter
The handler for [SemanticsAction.moveCursorForwardByWord].

This handler is invoked when the user wants to move the cursor in a text field backward by one word.

TalkBack users can trigger this by pressing the volume down key while the input focus is in a text field.

### onPaste
no setter
The handler for [SemanticsAction.paste].

This is a request to paste the current content of the clipboard.

TalkBack users on Android can trigger this action from the local context menu of a text field, for example.

### onScrollDown
no setter
The handler for [SemanticsAction.scrollDown].

This is the semantic equivalent of a user moving their finger across the screen from top to bottom. It should be recognized by controls that are vertically scrollable.

VoiceOver users on iOS can trigger this action by swiping down with three fingers. TalkBack users on Android can trigger this action by swiping left and then right in one motion path. On Android, [onScrollDown] and [onScrollRight] share the same gesture. Therefore, only on of them should be provided.

### onScrollLeft
no setter
The handler for [SemanticsAction.scrollLeft].

This is the semantic equivalent of a user moving their finger across the screen from right to left. It should be recognized by controls that are horizontally scrollable.

VoiceOver users on iOS can trigger this action by swiping left with three fingers. TalkBack users on Android can trigger this action by swiping right and then left in one motion path. On Android, [onScrollUp] and [onScrollLeft] share the same gesture. Therefore, only on of them should be provided.

### onScrollRight
no setter
The handler for [SemanticsAction.scrollRight].

This is the semantic equivalent of a user moving their finger across the screen from left to right. It should be recognized by controls that are horizontally scrollable.

VoiceOver users on iOS can trigger this action by swiping right with three fingers. TalkBack users on Android can trigger this action by swiping left and then right in one motion path. On Android, [onScrollDown] and [onScrollRight] share the same gesture. Therefore, only on of them should be provided.

### onScrollToOffset
no setter
The handler for [SemanticsAction.scrollToOffset].

This handler is only called on iOS by UIKit, when the iOS focus engine switches its focus to an item too close to a scrollable edge of a scrollable container, to make sure the focused item is always fully visible.

The callback, if not `null`, should typically set the scroll offset of the associated scrollable container to the given `targetOffset` without animation as it is already animated by the caller: the iOS focus engine invokes [onScrollToOffset] every frame during the scroll animation with animated scroll offset values.

### onScrollUp
no setter
The handler for [SemanticsAction.scrollUp].

This is the semantic equivalent of a user moving their finger across the screen from bottom to top. It should be recognized by controls that are vertically scrollable.

VoiceOver users on iOS can trigger this action by swiping up with three fingers. TalkBack users on Android can trigger this action by swiping right and then left in one motion path. On Android, [onScrollUp] and [onScrollLeft] share the same gesture. Therefore, only on of them should be provided.

### onSetSelection
no setter
The handler for [SemanticsAction.setSelection].

This handler is invoked when the user either wants to change the currently selected text in a text field or change the position of the cursor.

TalkBack users can trigger this handler by selecting "Move cursor to beginning/end" or "Select all" from the local context menu.

### onSetText
no setter
The handler for [SemanticsAction.setText].

This handler is invoked when the user wants to replace the current text in the text field with a new text.

Voice access users can trigger this handler by speaking `type <text>` to their Android devices.

### onShowOnScreen
no setter
The handler for [SemanticsAction.showOnScreen].

A request to fully show the semantics node on screen. For example, this action might be send to a node in a scrollable list that is partially off screen to bring it on screen.

For elements in a scrollable list the framework provides a default implementation for this action and it is not advised to provide a custom one via this setter.

### onTap
no setter
The handler for [SemanticsAction.tap].

This is the semantic equivalent of a user briefly tapping the screen with the finger without moving it. For example, a button should implement this action.

VoiceOver users on iOS and TalkBack users on Android can trigger this action by double-tapping the screen while an element is focused.

On Android prior to Android Oreo a double-tap on the screen while an element with an [onTap] handler is focused will not call the registered handler. Instead, Android will simulate a pointer down and up event at the center of the focused element. Those pointer events will get dispatched just like a regular tap with TalkBack disabled would: The events will get processed by any [GestureDetector] listening for gestures in the center of the focused element. Therefore, to ensure that [onTap] handlers work properly on Android versions prior to Oreo, a [GestureDetector] with an onTap handler should always be wrapping an element that defines a semantic [onTap] handler. By default a [GestureDetector] will register its own semantic [onTap] handler that follows this principle.

### platformViewId
no setter
The id of the platform view, whose semantics nodes will be added as children to this node.

### role
no setter
{@macro flutter.semantics.SemanticsProperties.role}

### scopesRoute
no setter
Whether the semantics node is the root of a subtree for which values should be announced.

See also:

- [SemanticsFlag.scopesRoute], for a full description of route scoping.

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

- [ScrollPosition.minScrollExtent], from where this value is usually taken.

### scrollIndex
no setter
The index of the first visible scrollable child that contributes to semantics.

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

Whether this sort key has an effect on the [SemanticsNode] sort order is subject to how this configuration is used. For example, the [absorb] method may decide to not use this key when it combines multiple [SemanticsConfiguration] objects.

### tagsForChildren
no setter
The set of tags that this configuration wants to add to all child [SemanticsNode]s.

See also:

- [addTagForChildren] to add a tag and for more information about their usage.

### textDirection
no setter
The reading direction for the text in [label], [value], [hint], [increasedValue], and [decreasedValue].

### textSelection
no setter
The currently selected text (or the position of the cursor) within [value] if this node represents a text field.

### tooltip
no setter
A textual description of the widget's tooltip.

The reading direction is given by [textDirection].

### traversalChildIdentifier
no setter
{@macro flutter.semantics.SemanticsProperties.traversalChildIdentifier}

### traversalParentIdentifier
no setter
{@macro flutter.semantics.SemanticsProperties.traversalParentIdentifier}

### validationResult
no setter
{@macro flutter.semantics.SemanticsProperties.validationResult}

### value
no setter
A textual description for the current value of the owning [RenderObject].

Setting this attribute will override the [attributedValue].

The reading direction is given by [textDirection].

See also:

- [attributedValue], which is the [AttributedString] of this property.
- [increasedValue] and [attributedIncreasedValue], which describe what [value] will be after performing [SemanticsAction.increase].
- [decreasedValue] and [attributedDecreasedValue], which describe what [value] will be after performing [SemanticsAction.decrease].

## 实例方法

### absorb

```dart
void absorb(SemanticsConfiguration child)
```

Absorb the semantic information from `child` into this configuration.

This adds the semantic information of both configurations and saves the result in this configuration.

The [RenderObject] owning the `child` configuration must be a descendant of the [RenderObject] that owns this configuration.

Only configurations that have [explicitChildNodes] set to false can absorb other configurations and it is recommended to only absorb compatible configurations as determined by [isCompatibleWith].

### addTagForChildren

```dart
void addTagForChildren(SemanticsTag tag)
```

Specifies a [SemanticsTag] that this configuration wants to apply to all child [SemanticsNode]s.

The tag is added to all [SemanticsNode] that pass through the [RenderObject] owning this configuration while looking to be attached to a parent [SemanticsNode].

Tags are used to communicate to a parent [SemanticsNode] that a child [SemanticsNode] was passed through a particular [RenderObject]. The parent can use this information to determine the shape of the semantics tree.

See also:

- [RenderViewport.excludeFromScrolling] for an example of how tags are used.

### copy

```dart
SemanticsConfiguration copy()
```

Returns an exact copy of this configuration.

### getActionHandler

```dart
SemanticsActionHandler? getActionHandler(SemanticsAction action)
```

Returns the action handler registered for [action] or null if none was registered.

### isCompatibleWith

```dart
bool isCompatibleWith(SemanticsConfiguration? other)
```

Whether this configuration is compatible with the provided `other` configuration.

Two configurations are said to be compatible if they can be added to the same [SemanticsNode] without losing any semantics information.

### tagsChildrenWith

```dart
bool tagsChildrenWith(SemanticsTag tag)
```

Whether this configuration will tag the child semantics nodes with a given [SemanticsTag].

