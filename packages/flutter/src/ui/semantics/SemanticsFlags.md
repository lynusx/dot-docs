---
title: SemanticsFlags
slug: SemanticsFlags-class
---

Represents a collection of boolean flags that convey semantic information about a widget's accessibility state and properties.

For example, These flags can indicate if an element is checkable, currently checked, selectable, or functions as a button.

## 构造函数

### new

```dart
SemanticsFlags({
  CheckedState isChecked = CheckedState.none,
  Tristate isSelected = Tristate.none,
  Tristate isEnabled = Tristate.none,
  Tristate isToggled = Tristate.none,
  Tristate isExpanded = Tristate.none,
  Tristate isRequired = Tristate.none,
  Tristate isFocused = Tristate.none,
  bool isButton = false,
  bool isTextField = false,
  bool isInMutuallyExclusiveGroup = false,
  bool isHeader = false,
  bool isObscured = false,
  bool scopesRoute = false,
  bool namesRoute = false,
  bool isHidden = false,
  bool isImage = false,
  bool isLiveRegion = false,
  bool hasImplicitScrolling = false,
  bool isMultiline = false,
  bool isReadOnly = false,
  bool isLink = false,
  bool isSlider = false,
  bool isKeyboardKey = false,
  bool isAccessibilityFocusBlocked = false,
})
```

Creates a set of semantics flags that describe various states of a widget. All flags default to `false` unless specified.

## 静态属性

### none
The set of semantics flags with every flag set to false.

## 实例属性

### hasImplicitScrolling
{@macro dart.ui.semantics.hasImplicitScrolling}

### isAccessibilityFocusBlocked
whether this node's accessibility focus is blocked.

If `true`, this node is not accessibility focusable. If `false`, the a11y focusability is determined based on the node's role and other properties, such as whether it is a button.

This is for accessibility focus, which is the focus used by screen readers like TalkBack and VoiceOver. It is different from input focus, which is usually held by the element that currently responds to keyboard inputs.

### isButton
{@macro dart.ui.semantics.isButton}

### isChecked
{@macro dart.ui.semantics.hasCheckedState}

### isEnabled
{@macro dart.ui.semantics.isEnabled}

### isExpanded
{@macro dart.ui.semantics.isExpanded}

### isFocused
{@macro dart.ui.semantics.isFocused}

### isHeader
{@macro dart.ui.semantics.isHeader}

### isHidden
{@macro dart.ui.semantics.isHidden}

### isImage
{@macro dart.ui.semantics.isImage}

### isInMutuallyExclusiveGroup
{@macro dart.ui.semantics.isInMutuallyExclusiveGroup}

### isKeyboardKey
{@macro dart.ui.semantics.isKeyboardKey}

### isLink
{@macro dart.ui.semantics.isLink}

### isLiveRegion
{@macro dart.ui.semantics.isLiveRegion}

### isMultiline
{@macro dart.ui.semantics.isMultiline}

### isObscured
{@macro dart.ui.semantics.isObscured}

### isReadOnly
{@macro dart.ui.semantics.isReadOnly}

### isRequired
{@macro dart.ui.semantics.isRequired}

### isSelected
{@macro dart.ui.semantics.isSelected}

### isSlider
{@macro dart.ui.semantics.isSlider}

### isTextField
{@macro dart.ui.semantics.isTextField}

### isToggled
{@macro dart.ui.semantics.isToggled}

### namesRoute
{@macro dart.ui.semantics.namesRoute}

### scopesRoute
{@macro dart.ui.semantics.scopesRoute}

## 实例方法

### copyWith

```dart
SemanticsFlags copyWith({
  CheckedState? isChecked,
  Tristate? isSelected,
  Tristate? isEnabled,
  Tristate? isToggled,
  Tristate? isExpanded,
  Tristate? isRequired,
  Tristate? isFocused,
  bool? isButton,
  bool? isTextField,
  bool? isInMutuallyExclusiveGroup,
  bool? isHeader,
  bool? isObscured,
  bool? scopesRoute,
  bool? namesRoute,
  bool? isHidden,
  bool? isImage,
  bool? isLiveRegion,
  bool? hasImplicitScrolling,
  bool? isMultiline,
  bool? isReadOnly,
  bool? isLink,
  bool? isSlider,
  bool? isKeyboardKey,
  bool? isAccessibilityFocusBlocked,
})
```

Copy the semantics flags, with some of them optionally replaced.

### hasConflictingFlags

```dart
bool hasConflictingFlags(SemanticsFlags other)
```

Checks if any flags are conflicted in this instance and the [other] instance.

### hasRepeatedFlags

```dart
bool hasRepeatedFlags(SemanticsFlags other)
```

Checks if any of the boolean semantic flags are set to true in both this instance and the [other] instance.

### merge

```dart
SemanticsFlags merge(SemanticsFlags other)
```

Combines two sets of flags, such that if a flag it set to true in any of the two sets, the resulting set contains that flag set to true.

### toStrings

```dart
List<String> toStrings()
```

Convert flags to a list of string.

