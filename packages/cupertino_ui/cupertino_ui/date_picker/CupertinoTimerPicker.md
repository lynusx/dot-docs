---
title: CupertinoTimerPicker
slug: CupertinoTimerPicker-class
---

A countdown timer picker in iOS style.

This picker shows a countdown duration with hour, minute and second spinners. The duration is bound between 0 and 23 hours 59 minutes 59 seconds.

There are several modes of the timer picker listed in [CupertinoTimerPickerMode].

The picker has a fixed size of 320 x 216, in logical pixels, with the exception of [CupertinoTimerPickerMode.hms], which is 330 x 216. If the parent widget provides more space than it needs, the picker will position itself according to its [alignment] property.

<callout-box>

This example shows a [CupertinoTimerPicker] that returns a countdown duration.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/date_picker/cupertino_timer_picker.0.dart#body}

</callout-box>

See also:

- [CupertinoDatePicker], the class that implements different display modes of the iOS-style date picker.
- [CupertinoPicker], the class that implements a content agnostic spinner UI.
- <https://developer.apple.com/design/human-interface-guidelines/ios/controls/pickers/>

## 构造函数

### new

```dart
CupertinoTimerPicker({
  super.key,
  CupertinoTimerPickerMode mode = CupertinoTimerPickerMode.hms,
  Duration initialTimerDuration = Duration.zero,
  int minuteInterval = 1,
  int secondInterval = 1,
  AlignmentGeometry alignment = Alignment.center,
  Color? backgroundColor,
  double itemExtent = _kItemExtent,
  required ValueChanged<Duration> onTimerDurationChanged,
  ChangeReportingBehavior changeReportingBehavior =
      ChangeReportingBehavior.onScrollUpdate,
  SelectionOverlayBuilder? selectionOverlayBuilder,
})
```

Constructs an iOS style countdown timer picker.

[mode] is one of the modes listed in [CupertinoTimerPickerMode] and defaults to [CupertinoTimerPickerMode.hms].

[onTimerDurationChanged] is the callback called when the selected duration changes.

[initialTimerDuration] defaults to 0 second and is limited from 0 second to 23 hours 59 minutes 59 seconds.

[minuteInterval] is the granularity of the minute spinner. Must be a positive integer factor of 60.

[secondInterval] is the granularity of the second spinner. Must be a positive integer factor of 60.

## 实例属性

### alignment

Defines how the timer picker should be positioned within its parent.

Defaults to [Alignment.center].

### backgroundColor

Background color of timer picker.

Defaults to null, which disables background painting entirely.

### changeReportingBehavior

The behavior of reporting the selected duration.

This determines when the [onTimerDurationChanged] callback is called.

Native iOS 18 behavior is [ChangeReportingBehavior.onScrollEnd], which calls the callback only when the scrolling stops.

Defaults to [ChangeReportingBehavior.onScrollUpdate].

### initialTimerDuration

The initial duration of the countdown timer.

### itemExtent

{@macro cupertino_ui.picker.itemExtent}

Defaults to a value that matches the default iOS timer picker wheel.

### minuteInterval

The granularity of the minute spinner. Must be a positive integer factor of 60.

### mode

The mode of the timer picker.

### onTimerDurationChanged

Callback called when the timer duration changes.

The timing of this callback is controlled by [changeReportingBehavior].

### secondInterval

The granularity of the second spinner. Must be a positive integer factor of 60.

### selectionOverlayBuilder

A function that returns a widget that is overlaid on the picker to highlight the currently selected entry.

If unspecified, it defaults to a [CupertinoPickerDefaultSelectionOverlay] which is a gray rounded rectangle overlay in iOS 14 style.

If the selection overlay builder returns null, no overlay will be drawn.

<callout-box>

This example shows how to recreate the default selection overlay with selectionOverlayBuilder.

```dart
CupertinoTimerPicker(
  onTimerDurationChanged: (Duration newDateTime) {},
  selectionOverlayBuilder: (
    BuildContext context, {
    required int selectedIndex,
    required int columnCount,
  }) {
    if (selectedIndex == 0) {
      return const CupertinoPickerDefaultSelectionOverlay(
        capEndEdge: false,
      );
    } else if (selectedIndex == columnCount - 1) {
      return const CupertinoPickerDefaultSelectionOverlay(
        capStartEdge: false,
      );
    }
    return const CupertinoPickerDefaultSelectionOverlay(
      capStartEdge: false,
      capEndEdge: false,
    );
  },
)
```

</callout-box>
