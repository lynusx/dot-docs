---
title: SliverSemantics
slug: SliverSemantics-class
---

A sliver that annotates its subtree with a description of the meaning of the slivers.

{@macro flutter.widgets.SemanticsBase}
- [Semantics], the widget variant of this sliver.

## 构造函数

### new

```dart
SliverSemantics({
  Key? key,
  required Widget sliver,
  bool container = false,
  bool explicitChildNodes = false,
  bool excludeSemantics = false,
  bool blockUserActions = false,
  bool? enabled,
  bool? checked,
  bool? mixed,
  bool? selected,
  bool? toggled,
  bool? button,
  bool? slider,
  bool? keyboardKey,
  bool? link,
  Uri? linkUrl,
  bool? header,
  int? headingLevel,
  bool? textField,
  bool? readOnly,
  bool? focusable,
  bool? focused,
  AccessibilityFocusBlockType? accessibilityFocusBlockType,
  bool? inMutuallyExclusiveGroup,
  bool? obscured,
  bool? multiline,
  bool? scopesRoute,
  bool? namesRoute,
  bool? hidden,
  bool? image,
  bool? liveRegion,
  bool? expanded,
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
  AttributedString? attributedHint,
  String? tooltip,
  String? onTapHint,
  String? onLongPressHint,
  TextDirection? textDirection,
  SemanticsSortKey? sortKey,
  SemanticsTag? tagForChildren,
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
  VoidCallback? onDismiss,
  MoveCursorHandler? onMoveCursorForwardByCharacter,
  MoveCursorHandler? onMoveCursorBackwardByCharacter,
  SetSelectionHandler? onSetSelection,
  SetTextHandler? onSetText,
  VoidCallback? onDidGainAccessibilityFocus,
  VoidCallback? onDidLoseAccessibilityFocus,
  VoidCallback? onFocus,
  VoidCallback? onExpand,
  VoidCallback? onCollapse,
  Map<CustomSemanticsAction, VoidCallback>? customSemanticsActions,
  SemanticsRole? role,
  Set<String>? controlsNodes,
  SemanticsValidationResult validationResult = SemanticsValidationResult.none,
  ui.SemanticsHitTestBehavior? hitTestBehavior,
  ui.SemanticsInputType? inputType,
  Locale? localeForSubtree,
  String? minValue,
  String? maxValue,
})
```

Creates a semantic annotation.

To create a `const` instance of [SliverSemantics], use the [SliverSemantics.fromProperties] constructor.

{@macro flutter.widgets.SemanticsBase.constructor}

### fromProperties

```dart
const SliverSemantics.fromProperties({
  Key? key,
  Widget? child,
  bool container = false,
  bool explicitChildNodes = false,
  bool excludeSemantics = false,
  bool blockUserActions = false,
  Locale? localeForSubtree,
  required SemanticsProperties properties,
})
```

{@macro flutter.widgets.SemanticsBase.fromProperties}

