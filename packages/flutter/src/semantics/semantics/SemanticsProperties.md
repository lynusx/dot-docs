---
title: SemanticsProperties
slug: SemanticsProperties-class
---

Contains properties used by assistive technologies to make the application more accessible.

The properties of this class are used to generate a [SemanticsNode]s in the semantics tree.

## 构造函数

### new

```dart
const SemanticsProperties({
  bool? enabled,
  bool? checked,
  bool? mixed,
  bool? expanded,
  bool? selected,
  bool? toggled,
  bool? button,
  bool? link,
  Uri? linkUrl,
  bool? header,
  int? headingLevel,
  bool? textField,
  bool? slider,
  bool? keyboardKey,
  bool? readOnly,
  bool? focusable,
  bool? focused,
  AccessibilityFocusBlockType? accessibilityFocusBlockType,
  bool? inMutuallyExclusiveGroup,
  bool? hidden,
  bool? obscured,
  bool? multiline,
  bool? scopesRoute,
  bool? namesRoute,
  bool? image,
  bool? liveRegion,
  bool? isRequired,
  int? maxValueLength,
  int? currentValueLength,
  String? identifier,
  Object? traversalParentIdentifier,
  Object? traversalChildIdentifier,
  String? label,
  AttributedString? attributedLabel,
  String? value,
  AttributedString? attributedValue,
  String? increasedValue,
  AttributedString? attributedIncreasedValue,
  String? decreasedValue,
  AttributedString? attributedDecreasedValue,
  String? hint,
  String? tooltip,
  AttributedString? attributedHint,
  SemanticsHintOverrides? hintOverrides,
  TextDirection? textDirection,
  SemanticsSortKey? sortKey,
  SemanticsTag? tagForChildren,
  SemanticsRole? role,
  Set<String>? controlsNodes,
  SemanticsInputType? inputType,
  SemanticsValidationResult validationResult = SemanticsValidationResult.none,
  ui.SemanticsHitTestBehavior? hitTestBehavior,
  VoidCallback? onTap,
  VoidCallback? onLongPress,
  VoidCallback? onScrollLeft,
  VoidCallback? onScrollRight,
  VoidCallback? onScrollUp,
  VoidCallback? onScrollDown,
  VoidCallback? onIncrease,
  VoidCallback? onDecrease,
  VoidCallback? onCopy,
  VoidCallback? onCut,
  VoidCallback? onPaste,
  MoveCursorHandler? onMoveCursorForwardByCharacter,
  MoveCursorHandler? onMoveCursorBackwardByCharacter,
  MoveCursorHandler? onMoveCursorForwardByWord,
  MoveCursorHandler? onMoveCursorBackwardByWord,
  SetSelectionHandler? onSetSelection,
  SetTextHandler? onSetText,
  VoidCallback? onDidGainAccessibilityFocus,
  VoidCallback? onDidLoseAccessibilityFocus,
  VoidCallback? onFocus,
  VoidCallback? onDismiss,
  VoidCallback? onExpand,
  VoidCallback? onCollapse,
  Map<CustomSemanticsAction, VoidCallback>? customSemanticsActions,
  String? minValue,
  String? maxValue,
})
```

Creates a semantic annotation.

## 实例属性

### accessibilityFocusBlockType
If non-null, indicates if this subtree or current node is blocked in a11y focus.

This is for accessibility focus, which is the focus used by screen readers like TalkBack and VoiceOver. It is different from input focus, which is usually held by the element that currently responds to keyboard inputs.

### attributedDecreasedValue
The [AttributedString] that [value] or [attributedValue] will become after a [SemanticsAction.decrease] action has been performed on this widget.

If a [attributedDecreasedValue] is provided, [onDecrease] must also be set and there must either be an ambient [Directionality] or an explicit [textDirection] must be provided.

Callers must not provide both [decreasedValue] and [attributedDecreasedValue], One or both must be null/// provided.

See also:

- [SemanticsConfiguration.attributedDecreasedValue] for a description of how this is exposed in TalkBack and VoiceOver.
- [decreasedValue] for a plain string version of this property.

### attributedHint
Provides an [AttributedString] version of brief textual description of the result of an action performed on the widget.

If a [attributedHint] is provided, there must either by an ambient [Directionality] or an explicit [textDirection] should be provided.

Callers must not provide both [hint] and [attributedHint], One or both must be null.

See also:

- [SemanticsConfiguration.attributedHint] for a description of how this is exposed in TalkBack and VoiceOver.
- [hint] for a plain string version of this property.

### attributedIncreasedValue
The [AttributedString] that [value] or [attributedValue] will become after a [SemanticsAction.increase] action has been performed on this widget.

If a [attributedIncreasedValue] is provided, [onIncrease] must also be set and there must either be an ambient [Directionality] or an explicit [textDirection] must be provided.

Callers must not provide both [increasedValue] and [attributedIncreasedValue], One or both must be null.

See also:

- [SemanticsConfiguration.attributedIncreasedValue] for a description of how this is exposed in TalkBack and VoiceOver.
- [increasedValue] for a plain string version of this property.

### attributedLabel
Provides an [AttributedString] version of textual description of the widget.

If a [attributedLabel] is provided, there must either by an ambient [Directionality] or an explicit [textDirection] should be provided.

Callers must not provide both [label] and [attributedLabel]. One or both must be null.

See also:

- [SemanticsConfiguration.attributedLabel] for a description of how this is exposed in TalkBack and VoiceOver.
- [label] for a plain string version of this property.

### attributedValue
Provides an [AttributedString] version of textual description of the value of the widget.

If a [attributedValue] is provided, there must either by an ambient [Directionality] or an explicit [textDirection] should be provided.

Callers must not provide both [value] and [attributedValue], One or both must be null.

See also:

- [SemanticsConfiguration.attributedValue] for a description of how this is exposed in TalkBack and VoiceOver.
- [value] for a plain string version of this property.

### button
If non-null, indicates that this subtree represents a button.

TalkBack/VoiceOver provides users with the hint "button" when a button is focused.

### checked
If non-null, indicates that this subtree represents a checkbox or similar widget with a "checked" state, and what its current state is.

When the [Checkbox.value] of a tristate Checkbox is null, indicating a mixed-state, this value shall be false, in which case, [mixed] will be true.

This is mutually exclusive with [toggled] and [mixed].

### controlsNodes
The [SemanticsNode.identifier]s of widgets controlled by this subtree.

{@template flutter.semantics.SemanticsProperties.controlsNodes}
If a widget is controlling the visibility or content of another widget, for example, [Tab]s control child visibilities of [TabBarView] or [ExpansionTile] controls visibility of its expanded content, one must assign a [SemanticsNode.identifier] to the content and also provide a set of identifiers including the content's identifier to this property.
{@endtemplate}

### currentValueLength
The current number of characters that have been entered into an editable text field.

For the purpose of this function a character is defined as one Unicode scalar value.

This should only be set when [textField] is true. Must be set when [maxValueLength] is set.

### customSemanticsActions
A map from each supported [CustomSemanticsAction] to a provided handler.

The handler associated with each custom action is called whenever a semantics action of type [SemanticsAction.customAction] is received. The provided argument will be an identifier used to retrieve an instance of a custom action which can then retrieve the correct handler from this map.

See also:

- [CustomSemanticsAction], for an explanation of custom actions.

### decreasedValue
The value that [value] or [attributedValue] will become after a [SemanticsAction.decrease] action has been performed on this widget.

If a value is provided, [onDecrease] must also be set and there must either be an ambient [Directionality] or an explicit [textDirection] must be provided.

Callers must not provide both [decreasedValue] and [attributedDecreasedValue], One or both must be null.

See also:

- [SemanticsConfiguration.decreasedValue] for a description of how this is exposed in TalkBack and VoiceOver.
- [attributedDecreasedValue] for an [AttributedString] version of this property.

### enabled
If non-null, indicates that this subtree represents something that can be in an enabled or disabled state.

For example, a button that a user can currently interact with would set this field to true. A button that currently does not respond to user interactions would set this field to false.

### expanded
If non-null, indicates that this subtree represents something that can be in an "expanded" or "collapsed" state.

For example, if a [SubmenuButton] is opened, this property should be set to true; otherwise, this property should be false.

### focusable
If non-null, whether the node is able to hold input focus.

If [focusable] is set to false, then [focused] must not be true.

Input focus indicates that the node will receive keyboard events. It is not to be confused with accessibility focus. Accessibility focus is the green/black rectangular highlight that TalkBack/VoiceOver draws around the element it is reading, and is separate from input focus.

### focused
If non-null, whether the node currently holds input focus.

If null, the node is not focusable.

At most one node in the tree should hold input focus at any point in time, and it should not be set to true if [focusable] is false.

Input focus indicates that the node will receive keyboard events. It is not to be confused with accessibility focus. Accessibility focus is the green/black rectangular highlight that TalkBack/VoiceOver draws around the element it is reading, and is separate from input focus.

### header
If non-null, indicates that this subtree represents a header.

A header is typically the top element of a page or section, such as a page title or app bar title.

### headingLevel
The heading level in the document structure.

A heading divides content into sections. For example, an address book application might define headings A, B, C, etc. to divide the list of alphabetically sorted contacts into sections.

Screen readers use this value to determine which part of the page structure this heading represents. A level 1 heading usually indicates the main heading of a page, a level 2 heading the first subsection, a level 3 is a subsection of that, and so on.

On web, this sets the `aria-level` attribute (e.g., `aria-level="1"`). On Android, this sets the `isHeading` property for accessibility.

### hidden
If non-null, whether the node is considered hidden.

Hidden elements are currently not visible on screen. They may be covered by other elements or positioned outside of the visible area of a viewport.

Hidden elements cannot gain accessibility focus though regular touch. The only way they can be focused is by moving the focus to them via linear navigation.

Platforms are free to completely ignore hidden elements and new platforms are encouraged to do so.

Instead of marking an element as hidden it should usually be excluded from the semantics tree altogether. Hidden elements are only included in the semantics tree to work around platform limitations and they are mainly used to implement accessibility scrolling on iOS.

### hint
Provides a brief textual description of the result of an action performed on the widget.

If a hint is provided, there must either be an ambient [Directionality] or an explicit [textDirection] should be provided.

Callers must not provide both [hint] and [attributedHint], One or both must be null.

See also:

- [SemanticsConfiguration.hint] for a description of how this is exposed in TalkBack and VoiceOver.
- [attributedHint] for an [AttributedString] version of this property.

### hintOverrides
Overrides the default accessibility hints provided by the platform.

This [hintOverrides] property does not affect how the platform processes hints; it only sets the custom text that will be read by assistive technology.

On Android, these overrides replace the default hints for semantics nodes with tap or long-press actions. For example, if [SemanticsHintOverrides.onTapHint] is provided, instead of saying `Double tap to activate`, the screen reader will say `Double tap to <onTapHint>`.

On iOS, this property is ignored, and default platform behavior applies.

Example usage:
```dart
const Semantics.fromProperties(
 properties: SemanticsProperties(
   hintOverrides: SemanticsHintOverrides(
     onTapHint: 'open settings',
   ),
 ),
 child: Text('button'),
)
```

### hitTestBehavior
{@template flutter.semantics.SemanticsProperties.hitTestBehavior}
Describes how the semantic node should behave during hit testing.

See [ui.SemanticsHitTestBehavior] for more details.
{@endtemplate}

### identifier
{@template flutter.semantics.SemanticsProperties.identifier}
Provides an identifier for the semantics node in native accessibility hierarchy.

This value is not exposed to the users of the app.

It's usually used for UI testing with tools that work by querying the native accessibility, like UIAutomator, XCUITest, or Appium. It can be matched with [CommonFinders.bySemanticsIdentifier].

When set, this property implicitly forces the creation of a new [SemanticsNode] (equivalent to setting `container` to true in [Semantics]). This ensures the identifier is always attached to its own node and is not merged into an ancestor.

On Android, this is used for `AccessibilityNodeInfo.setViewIdResourceName`. It'll be appear in accessibility hierarchy as `resource-id`.

On iOS, this will set `UIAccessibilityElement.accessibilityIdentifier`.

On web, this will set a `flt-semantics-identifier` attribute on the DOM element that corresponds to the semantics node.
{@endtemplate}

### image
If non-null, whether the node represents an image.

See also:

- [SemanticsFlag.isImage], for the flag this setting controls.

### inMutuallyExclusiveGroup
If non-null, whether a semantic node is in a mutually exclusive group.

For example, a radio button is in a mutually exclusive group because only one radio button in that group can be marked as [checked].

### increasedValue
The value that [value] or [attributedValue] will become after a [SemanticsAction.increase] action has been performed on this widget.

If a value is provided, [onIncrease] must also be set and there must either be an ambient [Directionality] or an explicit [textDirection] must be provided.

Callers must not provide both [increasedValue] and [attributedIncreasedValue], One or both must be null.

See also:

- [SemanticsConfiguration.increasedValue] for a description of how this is exposed in TalkBack and VoiceOver.
- [attributedIncreasedValue] for an [AttributedString] version of this property.

### inputType
{@template flutter.semantics.SemanticsProperties.inputType}
The input type for of a editable widget.

This property is only used when the subtree represents a text field.

Assistive technologies use this property to provide better information to users. For example, screen reader reads out the input type of text field when focused.
{@endtemplate}

### isRequired
If non-null, whether the node should be considered required.

If true, user input is required on the semantics node before a form can be submitted. If false, the node is optional before a form can be submitted. If null, the node does not have a required semantics.

For example, a login form requires its email text field to be non-empty.

On web, this will set a `aria-required` attribute on the DOM element that corresponds to the semantics node.

See also:

- [SemanticsFlag.isRequired], for the flag this setting controls.

### keyboardKey
If non-null, indicates that this subtree represents a keyboard key.

### label
Provides a textual description of the widget.

If a label is provided, there must either by an ambient [Directionality] or an explicit [textDirection] should be provided.

Callers must not provide both [label] and [attributedLabel]. One or both must be null.

See also:

- [SemanticsConfiguration.label] for a description of how this is exposed in TalkBack and VoiceOver.
- [attributedLabel] for an [AttributedString] version of this property.

### link
If non-null, indicates that this subtree represents a link.

iOS's VoiceOver provides users with a unique hint when a link is focused. Android's Talkback will announce a link hint the same way it does a button.

### linkUrl
The URL that this node links to.

On the web, this is used to set the `href` attribute of the DOM element.

See also:

- https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a#href

### liveRegion
If non-null, whether the node should be considered a live region.

A live region indicates that updates to semantics node are important. Platforms may use this information to make polite announcements to the user to inform them of updates to this node.

An example of a live region is a [SnackBar] widget. On Android and iOS, live region causes a polite announcement to be generated automatically, even if the widget does not have accessibility focus. This announcement may not be spoken if the OS accessibility services are already announcing something else, such as reading the label of a focused widget or providing a system announcement.

See also:

- [SemanticsFlag.isLiveRegion], the semantics flag this setting controls.
- [SemanticsConfiguration.liveRegion], for a full description of a live region.

### maxValue
{@template flutter.semantics.SemanticsProperties.maxValue}
The maximum value of the node.

Used in conjunction with [value] to define the current value and range of a node. A typical usage is for progress indicators, where [value] represents the current progress and [maxValue] defines the maximum possible value.

{@endtemplate}

### maxValueLength
The maximum number of characters that can be entered into an editable text field.

For the purpose of this function a character is defined as one Unicode scalar value.

This should only be set when [textField] is true. Defaults to null, which means no limit is imposed on the text field.

### minValue
{@template flutter.semantics.SemanticsProperties.minValue}
The minimum value of the node.

Used in conjunction with [value] to define the current value and range of a node. A typical usage is for progress indicators, where [value] represents the current progress and [minValue] defines the minimum possible value.

{@endtemplate}

### mixed
If non-null, indicates that this subtree represents a checkbox or similar widget with a "half-checked" state or similar, and whether it is currently in this half-checked state.

This must be null when [Checkbox.tristate] is false, or when the widget is not a checkbox. When a tristate checkbox is fully unchecked/checked, this value shall be false.

This is mutually exclusive with [checked] and [toggled].

### multiline
Whether the [value] is coming from a field that supports multiline text editing.

This option is only meaningful when [textField] is true to indicate whether it's a single-line or multiline text field.

This option is null when [textField] is false.

### namesRoute
If non-null, whether the node contains the semantic label for a route.

See also:

- [SemanticsFlag.namesRoute] for a description of how the name is used.

### obscured
If non-null, whether [value] should be obscured.

This option is usually set in combination with [textField] to indicate that the text field contains a password (or other sensitive information). Doing so instructs screen readers to not read out the [value].

### onCollapse
The handler for [SemanticsAction.collapse].

This is a request to collapse the currently focused node. For example, this action might be recognized by a dropdown.

This handler should only be set when the node is in an expanded state (i.e., [expanded] is true).

### onCopy
The handler for [SemanticsAction.copy].

This is a request to copy the current selection to the clipboard.

TalkBack users on Android can trigger this action from the local context menu of a text field, for example.

### onCut
The handler for [SemanticsAction.cut].

This is a request to cut the current selection and place it in the clipboard.

TalkBack users on Android can trigger this action from the local context menu of a text field, for example.

### onDecrease
The handler for [SemanticsAction.decrease].

This is a request to decrease the value represented by the widget. For example, this action might be recognized by a slider control.

If a [value] is set, [decreasedValue] must also be provided and [onDecrease] must ensure that [value] will be set to [decreasedValue].

VoiceOver users on iOS can trigger this action by swiping down with one finger. TalkBack users on Android can trigger this action by pressing the volume down button.

### onDidGainAccessibilityFocus
The handler for [SemanticsAction.didGainAccessibilityFocus].

This handler is invoked when the node annotated with this handler gains the accessibility focus. The accessibility focus is the green (on Android with TalkBack) or black (on iOS with VoiceOver) rectangle shown on screen to indicate what element an accessibility user is currently interacting with.

The accessibility focus is different from the input focus. The input focus is usually held by the element that currently responds to keyboard inputs. Accessibility focus and input focus can be held by two different nodes!

See also:

- [onDidLoseAccessibilityFocus], which is invoked when the accessibility focus is removed from the node.
- [onFocus], which is invoked when the assistive technology requests that the input focus is gained by a widget.
- [FocusNode], [FocusScope], [FocusManager], which manage the input focus.

### onDidLoseAccessibilityFocus
The handler for [SemanticsAction.didLoseAccessibilityFocus].

This handler is invoked when the node annotated with this handler loses the accessibility focus. The accessibility focus is the green (on Android with TalkBack) or black (on iOS with VoiceOver) rectangle shown on screen to indicate what element an accessibility user is currently interacting with.

The accessibility focus is different from the input focus. The input focus is usually held by the element that currently responds to keyboard inputs. Accessibility focus and input focus can be held by two different nodes!

See also:

- [onDidGainAccessibilityFocus], which is invoked when the node gains accessibility focus.
- [FocusNode], [FocusScope], [FocusManager], which manage the input focus.

### onDismiss
The handler for [SemanticsAction.dismiss].

This is a request to dismiss the currently focused node.

TalkBack users on Android can trigger this action in the local context menu, and VoiceOver users on iOS can trigger this action with a standard gesture or menu option.

### onExpand
The handler for [SemanticsAction.expand].

This is a request to expand the currently focused node. For example, this action might be recognized by a dropdown.

This handler should only be set when the node is in a collapsed state (i.e., [expanded] is false).

### onFocus
{@template flutter.semantics.SemanticsProperties.onFocus}
The handler for [SemanticsAction.focus].

This handler is invoked when the assistive technology requests that the focusable widget corresponding to this semantics node gain input focus. The [FocusNode] that manages the focus of the widget must gain focus. The widget must begin responding to relevant key events. For example:

- Buttons must respond to tap/click events produced via keyboard shortcuts.
- Text fields must become focused and editable, showing an on-screen keyboard, if necessary.
- Checkboxes, switches, and radio buttons must become toggleable using keyboard shortcuts.

Focus behavior is specific to the platform and to the assistive technology used. See the documentation of [SemanticsAction.focus] for more detail.

See also:

- [onDidGainAccessibilityFocus], which is invoked when the node gains accessibility focus.
{@endtemplate}

### onIncrease
The handler for [SemanticsAction.increase].

This is a request to increase the value represented by the widget. For example, this action might be recognized by a slider control.

If a [value] is set, [increasedValue] must also be provided and [onIncrease] must ensure that [value] will be set to [increasedValue].

VoiceOver users on iOS can trigger this action by swiping up with one finger. TalkBack users on Android can trigger this action by pressing the volume up button.

### onLongPress
The handler for [SemanticsAction.longPress].

This is the semantic equivalent of a user pressing and holding the screen with the finger for a few seconds without moving it.

VoiceOver users on iOS and TalkBack users on Android *may* trigger this action by double-tapping the screen without lifting the finger after the second tap.

Note: different OSes or assistive technologies may decide to interpret user inputs differently. Some may simulate real long presses, while others may call semantics long press. One way to handle long press properly is to provide the same handler to both gesture long press and semantics long press.

### onMoveCursorBackwardByCharacter
The handler for [SemanticsAction.moveCursorBackwardByCharacter].

This handler is invoked when the user wants to move the cursor in a text field backward by one character.

TalkBack users can trigger this by pressing the volume down key while the input focus is in a text field.

### onMoveCursorBackwardByWord
The handler for [SemanticsAction.moveCursorBackwardByWord].

This handler is invoked when the user wants to move the cursor in a text field backward by one word.

TalkBack users can trigger this by pressing the volume down key while the input focus is in a text field.

### onMoveCursorForwardByCharacter
The handler for [SemanticsAction.moveCursorForwardByCharacter].

This handler is invoked when the user wants to move the cursor in a text field forward by one character.

TalkBack users can trigger this by pressing the volume up key while the input focus is in a text field.

### onMoveCursorForwardByWord
The handler for [SemanticsAction.moveCursorForwardByWord].

This handler is invoked when the user wants to move the cursor in a text field backward by one word.

TalkBack users can trigger this by pressing the volume down key while the input focus is in a text field.

### onPaste
The handler for [SemanticsAction.paste].

This is a request to paste the current content of the clipboard.

TalkBack users on Android can trigger this action from the local context menu of a text field, for example.

### onScrollDown
The handler for [SemanticsAction.scrollDown].

This is the semantic equivalent of a user moving their finger across the screen from top to bottom. It should be recognized by controls that are vertically scrollable.

VoiceOver users on iOS can trigger this action by swiping down with three fingers. TalkBack users on Android can trigger this action by swiping left and then right in one motion path. On Android, [onScrollDown] and [onScrollRight] share the same gesture. Therefore, only on of them should be provided.

### onScrollLeft
The handler for [SemanticsAction.scrollLeft].

This is the semantic equivalent of a user moving their finger across the screen from right to left. It should be recognized by controls that are horizontally scrollable.

VoiceOver users on iOS can trigger this action by swiping left with three fingers. TalkBack users on Android can trigger this action by swiping right and then left in one motion path. On Android, [onScrollUp] and [onScrollLeft] share the same gesture. Therefore, only on of them should be provided.

### onScrollRight
The handler for [SemanticsAction.scrollRight].

This is the semantic equivalent of a user moving their finger across the screen from left to right. It should be recognized by controls that are horizontally scrollable.

VoiceOver users on iOS can trigger this action by swiping right with three fingers. TalkBack users on Android can trigger this action by swiping left and then right in one motion path. On Android, [onScrollDown] and [onScrollRight] share the same gesture. Therefore, only on of them should be provided.

### onScrollUp
The handler for [SemanticsAction.scrollUp].

This is the semantic equivalent of a user moving their finger across the screen from bottom to top. It should be recognized by controls that are vertically scrollable.

VoiceOver users on iOS can trigger this action by swiping up with three fingers. TalkBack users on Android can trigger this action by swiping right and then left in one motion path. On Android, [onScrollUp] and [onScrollLeft] share the same gesture. Therefore, only on of them should be provided.

### onSetSelection
The handler for [SemanticsAction.setSelection].

This handler is invoked when the user either wants to change the currently selected text in a text field or change the position of the cursor.

TalkBack users can trigger this handler by selecting "Move cursor to beginning/end" or "Select all" from the local context menu.

### onSetText
The handler for [SemanticsAction.setText].

This handler is invoked when the user wants to replace the current text in the text field with a new text.

Voice access users can trigger this handler by speaking `type <text>` to their Android devices.

### onTap
The handler for [SemanticsAction.tap].

This is the semantic equivalent of a user briefly tapping the screen with the finger without moving it. For example, a button should implement this action.

VoiceOver users on iOS and TalkBack users on Android *may* trigger this action by double-tapping the screen while an element is focused.

Note: different OSes or assistive technologies may decide to interpret user inputs differently. Some may simulate real screen taps, while others may call semantics tap. One way to handle taps properly is to provide the same handler to both gesture tap and semantics tap.

### readOnly
If non-null, indicates that this subtree is read only.

Only applicable when [textField] is true.

TalkBack/VoiceOver will treat it as non-editable text field.

### role
{@template flutter.semantics.SemanticsProperties.role}
A enum to describe what role the subtree represents.

Setting the role for a widget subtree helps assistive technologies, such as screen readers, to understand and interact with the UI correctly.

Defaults to [SemanticsRole.none] if not set, which means the subtree does not represent any complex ui or controls.

For a list of available roles, see [SemanticsRole].
{@endtemplate}

### scopesRoute
If non-null, whether the node corresponds to the root of a subtree for which a route name should be announced.

Generally, this is set in combination with [SemanticsConfiguration.explicitChildNodes], since nodes with this flag are not considered focusable by Android or iOS.

See also:

- [SemanticsFlag.scopesRoute] for a description of how the announced value is selected.

### selected
If non-null indicates that this subtree represents something that can be in a selected or unselected state, and what its current state is.

The active tab in a tab bar for example is considered "selected", whereas all other tabs are unselected.

### slider
If non-null, indicates that this subtree represents a slider.

Talkback/\VoiceOver provides users with the hint "slider" when a slider is focused.

### sortKey
Determines the position of this node among its siblings in the traversal sort order.

This is used to describe the order in which the semantic node should be traversed by the accessibility services on the platform (e.g. VoiceOver on iOS and TalkBack on Android).

### tagForChildren
A tag to be applied to the child [SemanticsNode]s of this widget.

The tag is added to all child [SemanticsNode]s that pass through the [RenderObject] corresponding to this widget while looking to be attached to a parent SemanticsNode.

Tags are used to communicate to a parent SemanticsNode that a child SemanticsNode was passed through a particular RenderObject. The parent can use this information to determine the shape of the semantics tree.

See also:

- [SemanticsConfiguration.addTagForChildren], to which the tags provided here will be passed.

### textDirection
The reading direction of the [label], [value], [increasedValue], [decreasedValue], and [hint].

Defaults to the ambient [Directionality].

### textField
If non-null, indicates that this subtree represents a text field.

TalkBack/VoiceOver provide special affordances to enter text into a text field.

### toggled
If non-null, indicates that this subtree represents a toggle switch or similar widget with an "on" state, and what its current state is.

This is mutually exclusive with [checked] and [mixed].

### tooltip
Provides a textual description of the widget's tooltip.

In Android, this property sets the `AccessibilityNodeInfo.setTooltipText`. In iOS, this property is appended to the end of the `UIAccessibilityElement.accessibilityLabel`.

If a [tooltip] is provided, there must either by an ambient [Directionality] or an explicit [textDirection] should be provided.

### traversalChildIdentifier
{@template flutter.semantics.SemanticsProperties.traversalChildIdentifier}
Provides an identifier for establishing parent-child relationships in the semantics traversal tree.

This property is used to create a logical parent-child relationship between semantics nodes that may not be directly connected in the widget tree. It's primarily used with [OverlayPortal] to ensure proper accessibility traversal order when overlay content needs to be semantically connected to its parent widget.

When a semantics node has a [traversalChildIdentifier], it indicates that this node should be treated as a child of another node that has this same identifier as its [traversalParentIdentifier]. This allows assistive technologies to navigate the UI in the correct logical order.

The `traversalChildIdentifier` value may be duplicated across multiple semantics nodes. To establish one or more nodes as the traversal children of a parent node, assign this identifier the same value as the parent's `traversalParentIdentifier`.
{@endtemplate}

### traversalParentIdentifier
{@template flutter.semantics.SemanticsProperties.traversalParentIdentifier}
Provides an identifier for establishing parent-child relationships in the semantics traversal tree.

This property is used to create a logical parent-child relationship between semantics nodes that may not be directly connected in the widget tree. It's primarily used with [OverlayPortal] to ensure proper accessibility traversal order when overlay content needs to be semantically connected to its parent widget.

When a semantics node has a [traversalParentIdentifier], it indicates that this node can act as a parent for other nodes that reference this identifier in their [traversalChildIdentifier]. This allows assistive technologies to navigate the UI in the correct logical order.

The `traversalParentIdentifier` must be unique in the semantics. No two semantics node can have the same `traversalParentIdentifier`. This unique identifier serves as the only reference for its traversal children. To graft other nodes as the traversal children of this node, assign this same value to their `traversalChildIdentifier`.
{@endtemplate}

### validationResult
{@template flutter.semantics.SemanticsProperties.validationResult}
Describes the validation result for a form field represented by this widget.

Providing a validation result helps assistive technologies, such as screen readers, to communicate to the user whether they provided correct information in a form.

Defaults to [SemanticsValidationResult.none] if not set, which means no validation information is available for the respective semantics node.

For a list of available validation results, see [SemanticsValidationResult].
{@endtemplate}

### value
Provides a textual description of the value of the widget.

If a value is provided, there must either by an ambient [Directionality] or an explicit [textDirection] should be provided.

Callers must not provide both [value] and [attributedValue], One or both must be null.

See also:

- [SemanticsConfiguration.value] for a description of how this is exposed in TalkBack and VoiceOver.
- [attributedLabel] for an [AttributedString] version of this property.

