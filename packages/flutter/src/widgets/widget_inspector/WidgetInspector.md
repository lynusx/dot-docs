---
title: WidgetInspector
slug: WidgetInspector-class
---

A widget that enables inspecting the child widget's structure.

Select a location on your device or emulator and view what widgets and render object that best matches the location. An outline of the selected widget and terse summary information is shown on device with detailed information is shown in Flutter DevTools.

The inspector has a select mode and a view mode.

In the select mode, tapping the device selects the widget that best matches the location of the touch and switches to view mode. Dragging a finger on the device selects the widget under the drag location but does not switch modes. Touching the very edge of the bounding box of a widget triggers selecting the widget even if another widget that also overlaps that location would otherwise have priority.

In the view mode, the previously selected widget is outlined, however, touching the device has the same effect it would have if the inspector wasn't present. This allows interacting with the application and viewing how the selected widget changes position. Clicking on the select icon in the bottom left corner of the application switches back to select mode.

## 构造函数

### new

```dart
const WidgetInspector({
  Key? key,
  required Widget child,
  required TapBehaviorButtonBuilder? tapBehaviorButtonBuilder,
  required ExitWidgetSelectionButtonBuilder? exitWidgetSelectionButtonBuilder,
  required MoveExitWidgetSelectionButtonBuilder?
  moveExitWidgetSelectionButtonBuilder,
})
```

Creates a widget that enables inspection for the child.

## 实例属性

### child
The widget that is being inspected.

### exitWidgetSelectionButtonBuilder
A builder that is called to create the exit select-mode button.

The `onPressed` callback and key passed as arguments to the builder should be hooked up to the returned widget.

### moveExitWidgetSelectionButtonBuilder
A builder that is called to create the button that moves the exit select- mode button to the right or left.

The `onPressed` callback passed as an argument to the builder should be hooked up to the returned widget.

The button UI should respond to the `leftAligned` argument.

### tapBehaviorButtonBuilder
A builder that is called to create the button that changes the default tap behavior when Select Widget mode is enabled.

The `onPressed` callback passed as an argument to the builder should be hooked up to the returned widget.

The button UI should respond to the `selectionOnTapEnabled` argument.

