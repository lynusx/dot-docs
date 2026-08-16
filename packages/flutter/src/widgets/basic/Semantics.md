---
title: Semantics
slug: Semantics-class
---

一个为组件树标注组件含义描述的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=NvtMt_DtFrQ}

{@macro flutter.widgets.SemanticsBase}

- [SliverSemantics]，该组件的 sliver 变体。

## 构造函数

### new

```dart
Semantics({
  Key? key,
  Widget? child,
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

创建一个语义标注。

要创建 [Semantics] 的 `const` 实例，请使用 [Semantics.fromProperties] 构造函数。

{@macro flutter.widgets.SemanticsBase}

### fromProperties

```dart
const Semantics.fromProperties({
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
