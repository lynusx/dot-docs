---
title: SemanticsFlags
slug: SemanticsFlags-class
---

代表一组布尔标志的集合，用于传达某个组件的无障碍状态和属性等语义信息。

例如，这些标志可以指示某个元素是否可勾选、当前是否已勾选、是否可选择，或是否具有按钮的功能。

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

创建一组语义标志，描述某个组件的各种状态。除非另行指定，所有标志默认为 `false`。

## 静态属性

### none

所有标志都设为 `false` 的语义标志集合。

## 实例属性

### hasImplicitScrolling

{@macro dart.ui.semantics.hasImplicitScrolling}

### isAccessibilityFocusBlocked

此节点的无障碍焦点是否被阻止。

如果为 `true`，此节点无法获得无障碍焦点；如果为 `false`，是否可获得无障碍焦点由该节点的角色及其他属性（例如是否为按钮）决定。

这里的焦点指无障碍焦点，即 TalkBack 和 VoiceOver 等屏幕阅读器所使用的焦点，与输入焦点不同——输入焦点通常由当前响应键盘输入的元素持有。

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

复制此语义标志集合，可选择性地替换其中一部分。

### hasConflictingFlags

```dart
bool hasConflictingFlags(SemanticsFlags other)
```

检查此实例与 [other] 实例之间是否有任何标志存在冲突。

### hasRepeatedFlags

```dart
bool hasRepeatedFlags(SemanticsFlags other)
```

检查是否有任何布尔语义标志在此实例和 [other] 实例中都被设为 `true`。

### merge

```dart
SemanticsFlags merge(SemanticsFlags other)
```

合并两组标志：只要某个标志在两组中任意一组被设为 `true`，结果集合中该标志就为 `true`。

### toStrings

```dart
List<String> toStrings()
```

将标志转换为一个字符串列表。
