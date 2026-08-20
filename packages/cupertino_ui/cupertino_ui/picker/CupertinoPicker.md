---
title: CupertinoPicker
slug: CupertinoPicker-class
---

An iOS-styled picker.

Displays its children widgets on a wheel for selection and calls back when the currently selected item changes.

By default, the first child in `children` will be the initially selected child. The index of a different child can be specified in [scrollController], to make that child the initially selected child.

Can be used with [showCupertinoModalPopup] to display the picker modally at the bottom of the screen. When calling [showCupertinoModalPopup], be sure to set `semanticsDismissible` to true to enable dismissing the modal via semantics.

Sizes itself to its parent. All children are sized to the same size based on [itemExtent].

By default, descendent texts are shown with [CupertinoTextThemeData.pickerTextStyle].

<callout-box>

This example shows a [CupertinoPicker] that displays a list of fruits on a wheel for selection.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/picker/cupertino_picker.0.dart#body}

</callout-box>

See also:

- [ListWheelScrollView], the generic widget backing this picker without the iOS design specific chrome.
- <https://developer.apple.com/design/human-interface-guidelines/pickers/>

## 构造函数

### new

```dart
CupertinoPicker({
  super.key,
  double diameterRatio = _kDefaultDiameterRatio,
  Color? backgroundColor,
  double offAxisFraction = 0.0,
  bool useMagnifier = false,
  double magnification = 1.0,
  FixedExtentScrollController? scrollController,
  double squeeze = _kSqueeze,
  ChangeReportingBehavior changeReportingBehavior =
      ChangeReportingBehavior.onScrollUpdate,
  required double itemExtent,
  required ValueChanged<int>? onSelectedItemChanged,
  required List<Widget> children,
  Widget? selectionOverlay = const CupertinoPickerDefaultSelectionOverlay(),
  bool looping = false,
})
```

Creates a picker from a concrete list of children.

The [itemExtent] must be greater than zero.

The [backgroundColor] defaults to null, which disables background painting entirely. (i.e. the picker is going to have a completely transparent background), to match the native UIPicker and UIDatePicker. Also, if it has transparency, no gradient effect will be rendered.

The [scrollController] argument can be used to specify a custom [FixedExtentScrollController] for programmatically reading or changing the current picker index or for selecting an initial index value.

The [looping] argument decides whether the child list loops and can be scrolled infinitely. If set to true, scrolling past the end of the list will loop the list back to the beginning. If set to false, the list will stop scrolling when you reach the end or the beginning.

### builder

```dart
CupertinoPicker.builder({
  super.key,
  double diameterRatio = _kDefaultDiameterRatio,
  Color? backgroundColor,
  double offAxisFraction = 0.0,
  bool useMagnifier = false,
  double magnification = 1.0,
  FixedExtentScrollController? scrollController,
  double squeeze = _kSqueeze,
  ChangeReportingBehavior changeReportingBehavior =
      ChangeReportingBehavior.onScrollUpdate,
  required double itemExtent,
  required ValueChanged<int>? onSelectedItemChanged,
  required NullableIndexedWidgetBuilder itemBuilder,
  int? childCount,
  Widget? selectionOverlay = const CupertinoPickerDefaultSelectionOverlay(),
})
```

Creates a picker from an [IndexedWidgetBuilder] callback where the builder is dynamically invoked during layout.

A child is lazily created when it starts becoming visible in the viewport. All of the children provided by the builder are cached and reused, so normally the builder is only called once for each index (except when rebuilding - the cache is cleared).

The [childCount] argument reflects the number of children that will be provided by the [itemBuilder].
{@macro flutter.widgets.ListWheelChildBuilderDelegate.childCount}

The [itemExtent] argument must be positive.

The [backgroundColor] defaults to null, which disables background painting entirely. (i.e. the picker is going to have a completely transparent background), to match the native UIPicker and UIDatePicker.

## 实例属性

### backgroundColor

Background color behind the children.

Defaults to null, which disables background painting entirely. (i.e. the picker is going to have a completely transparent background), to match the native UIPicker and UIDatePicker.

Any alpha value less 255 (fully opaque) will cause the removal of the wheel list edge fade gradient from rendering of the widget.

### changeReportingBehavior

The behavior of reporting the selected item index.

This determines when the [onSelectedItemChanged] callback is called.

Native iOS 18 behavior is [ChangeReportingBehavior.onScrollEnd], which calls the callback only when the scrolling stops.

Defaults to [ChangeReportingBehavior.onScrollUpdate].

### childDelegate

A delegate that lazily instantiates children.

### diameterRatio

Relative ratio between this picker's height and the simulated cylinder's diameter.

Smaller values creates more pronounced curvatures in the scrollable wheel.

For more details, see [ListWheelScrollView.diameterRatio].

Defaults to 1.1 to visually mimic iOS.

### itemExtent

{@template cupertino_ui.picker.itemExtent}
The uniform height of all children.

All children will be given the [BoxConstraints] to match this exact height. Must be a positive value.
{@endtemplate}

### magnification

{@macro flutter.rendering.RenderListWheelViewport.magnification}

### offAxisFraction

{@macro flutter.rendering.RenderListWheelViewport.offAxisFraction}

### onSelectedItemChanged

Called when the selected item changes.

The timing of this callback is controlled by [changeReportingBehavior].

### scrollController

A [FixedExtentScrollController] to read and control the current item, and to set the initial item.

If null, an implicit one will be created internally.

### selectionOverlay

A widget overlaid on the picker to highlight the currently selected entry.

The [selectionOverlay] widget drawn above the [CupertinoPicker]'s picker wheel. It is vertically centered in the picker and is constrained to have the same height as the center row.

If unspecified, it defaults to a [CupertinoPickerDefaultSelectionOverlay] which is a gray rounded rectangle overlay in iOS 14 style. This property can be set to null to remove the overlay.

### squeeze

{@macro flutter.rendering.RenderListWheelViewport.squeeze}

Defaults to `1.45` to visually mimic iOS.

### useMagnifier

{@macro flutter.rendering.RenderListWheelViewport.useMagnifier}
