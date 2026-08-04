---
title: InspectorButton
slug: InspectorButton-class
---

An abstract base class for creating Material or Cupertino-styled inspector buttons.

Subclasses are responsible for implementing the design-specific rendering logic in the [build] method and providing design-specific colors via [foregroundColor] and [backgroundColor].

## 构造函数

### new

```dart
const InspectorButton({
  Key? key,
  required VoidCallback onPressed,
  required String semanticsLabel,
  required IconData icon,
  GlobalKey? buttonKey,
  required InspectorButtonVariant variant,
  bool? toggledOn,
})
```

Creates an inspector button.

This is the base constructor used by named constructors.

### filled

```dart
const InspectorButton.filled({
  Key? key,
  required VoidCallback onPressed,
  required String semanticsLabel,
  required IconData icon,
  GlobalKey? buttonKey,
})
```

Creates an inspector button with the [InspectorButtonVariant.filled] style.

This button typically has a solid background color and a contrasting icon.

### iconOnly

```dart
const InspectorButton.iconOnly({
  Key? key,
  required VoidCallback onPressed,
  required String semanticsLabel,
  required IconData icon,
})
```

Creates an inspector button with the [InspectorButtonVariant.iconOnly] style.

This button typically displays only an icon with a transparent background.

### toggle

```dart
const InspectorButton.toggle({
  Key? key,
  required VoidCallback onPressed,
  required String semanticsLabel,
  required IconData icon,
  bool? toggledOn = true,
})
```

Creates an inspector button with the [InspectorButtonVariant.toggle] style.

This button can be in an "on" or "off" state, visually indicated. The [toggledOn] parameter defaults to `true`.

## 静态属性

### buttonIconSize
The standard size for the icon when it's not the only element (e.g., in filled or toggle buttons).

For [InspectorButtonVariant.iconOnly], the icon typically takes up the full [buttonSize].

### buttonSize
The standard height and width for the button.

## 实例属性

### buttonKey
An optional key to identify the button widget.

### icon
The icon to display within the button.

### iconSizeForVariant
no setter
Gets the appropriate icon size based on the button's [variant].

Returns [buttonSize] if the variant is [InspectorButtonVariant.iconOnly], otherwise returns [buttonIconSize].

### onPressed
The callback that is called when the button is tapped.

### semanticsLabel
The semantic label for the button, used for accessibility.

### toggledOn
For [InspectorButtonVariant.toggle] buttons, this determines if the button is currently in the "on" (true) or "off" (false) state.

### variant
The visual and behavioral variant of the button.

See [InspectorButtonVariant] for available styles.

## 实例方法

### backgroundColor

```dart
Color backgroundColor(BuildContext context)
```

Provides the appropriate background color for the button.

### foregroundColor

```dart
Color foregroundColor(BuildContext context)
```

Provides the appropriate foreground color for the button's icon.

