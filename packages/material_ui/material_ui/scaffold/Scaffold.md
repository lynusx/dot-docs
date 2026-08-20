---
title: Scaffold
slug: Scaffold-class
---

Implements the basic Material Design visual layout structure.

This class provides APIs for showing drawers and bottom sheets.

To display a persistent bottom sheet, obtain the [ScaffoldState] for the current [BuildContext] via [Scaffold.of] and use the [ScaffoldState.showBottomSheet] function.

<callout-box>

This example shows a [Scaffold] with a [body] and [FloatingActionButton]. The [body] is a [Text] placed in a [Center] in order to center the text within the [Scaffold]. The [FloatingActionButton] is connected to a callback that increments a counter.

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.0.dart#body}

</callout-box>

<callout-box>

This example shows a [Scaffold] with a blueGrey [backgroundColor], [body] and [FloatingActionButton]. The [body] is a [Text] placed in a [Center] in order to center the text within the [Scaffold]. The [FloatingActionButton] is connected to a callback that increments a counter.

![](https://flutter.github.io/assets-for-api-docs/assets/material/scaffold_background_color.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.1.dart#body}

</callout-box>

<callout-box>

This example shows a [Scaffold] with an [AppBar], a [BottomAppBar] and a [FloatingActionButton]. The [body] is a [Text] placed in a [Center] in order to center the text within the [Scaffold]. The [FloatingActionButton] is centered and docked within the [BottomAppBar] using [FloatingActionButtonLocation.centerDocked]. The [FloatingActionButton] is connected to a callback that increments a counter.

![](https://flutter.github.io/assets-for-api-docs/assets/material/scaffold_bottom_app_bar.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.2.dart#body}

</callout-box>

## Scaffold layout, the keyboard, and display "notches"

The scaffold will expand to fill the available space. That usually means that it will occupy its entire window or device screen. When the device's keyboard appears the Scaffold's ancestor [MediaQuery] widget's [MediaQueryData.viewInsets] changes and the Scaffold will be rebuilt. By default the scaffold's [body] is resized to make room for the keyboard. To prevent the resize set [resizeToAvoidBottomInset] to false. In either case the focused widget will be scrolled into view if it's within a scrollable container.

The [MediaQueryData.padding] value defines areas that might not be completely visible, like the display "notch" on the iPhone X. The scaffold's [body] is not inset by this padding value although an [appBar] or [bottomNavigationBar] will typically cause the body to avoid the padding. The [SafeArea] widget can be used within the scaffold's body to avoid areas like display notches.

## Floating action button with a draggable scrollable bottom sheet

If [Scaffold.bottomSheet] is a [DraggableScrollableSheet], [Scaffold.floatingActionButton] is set, and the bottom sheet is dragged to cover greater than 70% of the Scaffold's height, two things happen in parallel:

- Scaffold starts to show scrim (see [ScaffoldState.showBodyScrim]), and
- [Scaffold.floatingActionButton] is scaled down through an animation with a [Curves.easeIn], and disappears when the bottom sheet covers the entire Scaffold.

And as soon as the bottom sheet is dragged down to cover less than 70% of the [Scaffold], the scrim disappears and [Scaffold.floatingActionButton] animates back to its normal size.

## Troubleshooting

### Nested Scaffolds

The Scaffold is designed to be a top level container for a [MaterialApp]. This means that adding a Scaffold to each route on a Material app will provide the app with Material's basic visual layout structure.

It is typically not necessary to nest Scaffolds. For example, in a tabbed UI, where the [bottomNavigationBar] is a [TabBar] and the body is a [TabBarView], you might be tempted to make each tab bar view a scaffold with a differently titled AppBar. Rather, it would be better to add a listener to the [TabController] that updates the AppBar

<callout-box>

Add a listener to the app's tab controller so that the [AppBar] title of the app's one and only scaffold is reset each time a new tab is selected.

```dart
TabController(vsync: tickerProvider, length: tabCount)..addListener(() {
  if (!tabController.indexIsChanging) {
    setState(() {
      // Rebuild the enclosing scaffold with a new AppBar title
      appBarTitle = 'Tab ${tabController.index}';
    });
  }
})
```

</callout-box>

Although there are some use cases, like a presentation app that shows embedded flutter content, where nested scaffolds are appropriate, it's best to avoid nesting scaffolds.

See also:

- [AppBar], which is a horizontal bar typically shown at the top of an app using the [appBar] property.
- [BottomAppBar], which is a horizontal bar typically shown at the bottom of an app using the [bottomNavigationBar] property.
- [FloatingActionButton], which is a circular button typically shown in the bottom right corner of the app using the [floatingActionButton] property.
- [Drawer], which is a vertical panel that is typically displayed to the left of the body (and often hidden on phones) using the [drawer] property.
- [BottomNavigationBar], which is a horizontal array of buttons typically shown along the bottom of the app using the [bottomNavigationBar] property.
- [BottomSheet], which is an overlay typically shown near the bottom of the app. A bottom sheet can either be persistent, in which case it is shown using the [ScaffoldState.showBottomSheet] method, or modal, in which case it is shown using the [showModalBottomSheet] function.
- [SnackBar], which is a lightweight message with an optional action which briefly displays at the bottom of the screen. Use the [ScaffoldMessengerState.showSnackBar] method to show snack bars.
- [MaterialBanner], which displays an important, succinct message, at the top of the screen, below the app bar. Use the [ScaffoldMessengerState.showMaterialBanner] method to show material banners.
- [ScaffoldState], which is the state associated with this widget.
- <https://material.io/design/layout/responsive-layout-grid.html>
- Cookbook: [Add a Drawer to a screen](https://docs.flutter.dev/cookbook/design/drawer)

## 构造函数

### new

```dart
const Scaffold({
  super.key,
  PreferredSizeWidget? appBar,
  Widget? body,
  Widget? floatingActionButton,
  FloatingActionButtonLocation? floatingActionButtonLocation,
  FloatingActionButtonAnimator? floatingActionButtonAnimator,
  List<Widget>? persistentFooterButtons,
  AlignmentDirectional persistentFooterAlignment =
      AlignmentDirectional.centerEnd,
  BoxDecoration? persistentFooterDecoration,
  Widget? drawer,
  DrawerCallback? onDrawerChanged,
  Widget? endDrawer,
  DrawerCallback? onEndDrawerChanged,
  Widget? bottomNavigationBar,
  Widget? bottomSheet,
  Color? backgroundColor,
  bool? resizeToAvoidBottomInset,
  bool primary = true,
  DragStartBehavior drawerDragStartBehavior = DragStartBehavior.start,
  bool extendBody = false,
  bool drawerBarrierDismissible = true,
  bool extendBodyBehindAppBar = false,
  Color? drawerScrimColor,
  Widget? Function(BuildContext, Animation<double>) bottomSheetScrimBuilder =
      _defaultBottomSheetScrimBuilder,
  double? drawerEdgeDragWidth,
  bool drawerEnableOpenDragGesture = true,
  bool endDrawerEnableOpenDragGesture = true,
  String? restorationId,
})
```

Creates a visual scaffold for Material Design widgets.

## 静态方法

### geometryOf

```dart
ValueListenable<ScaffoldGeometry> geometryOf(BuildContext context)
```

Returns a [ValueListenable] for the [ScaffoldGeometry] for the closest [Scaffold] ancestor of the given context.

The [ValueListenable.value] is only available at paint time.

Notifications are guaranteed to be sent before the first paint pass with the new geometry, but there is no guarantee whether a build or layout passes are going to happen between the notification and the next paint pass.

The closest [Scaffold] ancestor for the context might change, e.g when an element is moved from one scaffold to another. For [StatefulWidget]s using this listenable, a change of the [Scaffold] ancestor will trigger a [State.didChangeDependencies].

A typical pattern for listening to the scaffold geometry would be to call [Scaffold.geometryOf] in [State.didChangeDependencies], compare the return value with the previous listenable, if it has changed, unregister the listener, and register a listener to the new [ScaffoldGeometry] listenable.

### hasDrawer

```dart
bool hasDrawer(
  BuildContext context, {
  bool registerForUpdates = true,
})
```

Whether the Scaffold that most tightly encloses the given context has a drawer.

If this is being used during a build (for example to decide whether to show an "open drawer" button), set the `registerForUpdates` argument to true. This will then set up an [InheritedWidget] relationship with the [Scaffold] so that the client widget gets rebuilt whenever the [hasDrawer] value changes.

This method can be expensive (it walks the element tree).

See also:

- [Scaffold.of], which provides access to the [ScaffoldState] object as a whole, from which you can show bottom sheets, and so forth.

### maybeOf

```dart
ScaffoldState? maybeOf(BuildContext context)
```

Finds the [ScaffoldState] from the closest instance of this class that encloses the given context.

If no instance of this class encloses the given context, will return null. To throw an exception instead, use [of] instead of this function.

This method can be expensive (it walks the element tree).

See also:

- [of], a similar function to this one that throws if no instance encloses the given context. Also includes some sample code in its documentation.

### of

```dart
ScaffoldState of(BuildContext context)
```

Finds the [ScaffoldState] from the closest instance of this class that encloses the given context.

If no instance of this class encloses the given context, will cause an assert in debug mode, and throw an exception in release mode.

This method can be expensive (it walks the element tree).

<callout-box>

Typical usage of the [Scaffold.of] function is to call it from within the `build` method of a child of a [Scaffold].

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.of.0.dart#body}

</callout-box>

<callout-box>

When the [Scaffold] is actually created in the same `build` function, the `context` argument to the `build` function can't be used to find the [Scaffold] (since it's "above" the widget being returned in the widget tree). In such cases, the following technique with a [Builder] can be used to provide a new scope with a [BuildContext] that is "under" the [Scaffold]:

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.of.1.dart#body}

</callout-box>

A more efficient solution is to split your build function into several widgets. This introduces a new context from which you can obtain the [Scaffold]. In this solution, you would have an outer widget that creates the [Scaffold] populated by instances of your new inner widgets, and then in these inner widgets you would use [Scaffold.of].

A less elegant but more expedient solution is assign a [GlobalKey] to the [Scaffold], then use the `key.currentState` property to obtain the [ScaffoldState] rather than using the [Scaffold.of] function.

If there is no [Scaffold] in scope, then this will throw an exception. To return null if there is no [Scaffold], use [maybeOf] instead.

## 实例属性

### appBar

An app bar to display at the top of the scaffold.

### backgroundColor

The color of the [Material] widget that underlies the entire Scaffold.

The theme's [ThemeData.scaffoldBackgroundColor] by default.

### body

The primary content of the scaffold.

Displayed below the [appBar], above the bottom of the ambient [MediaQuery]'s [MediaQueryData.viewInsets], and behind the [floatingActionButton] and [drawer]. If [resizeToAvoidBottomInset] is false then the body is not resized when the onscreen keyboard appears, i.e. it is not inset by `viewInsets.bottom`.

The widget in the body of the scaffold is positioned at the top-left of the available space between the app bar and the bottom of the scaffold. To center this widget instead, consider putting it in a [Center] widget and having that be the body. To expand this widget instead, consider putting it in a [SizedBox.expand].

If you have a column of widgets that should normally fit on the screen, but may overflow and would in such cases need to scroll, consider using a [ListView] as the body of the scaffold. This is also a good choice for the case where your body is a scrollable list.

### bottomNavigationBar

A bottom navigation bar to display at the bottom of the scaffold.

Snack bars slide from underneath the bottom navigation bar while bottom sheets are stacked on top.

The [bottomNavigationBar] is rendered below the [persistentFooterButtons] and the [body].

### bottomSheet

The persistent bottom sheet to display.

A persistent bottom sheet shows information that supplements the primary content of the app. A persistent bottom sheet remains visible even when the user interacts with other parts of the app.

A closely related widget is a modal bottom sheet, which is an alternative to a menu or a dialog and prevents the user from interacting with the rest of the app. Modal bottom sheets can be created and displayed with the [showModalBottomSheet] function.

Unlike the persistent bottom sheet displayed by [showBottomSheet] this bottom sheet is not a [LocalHistoryEntry] and cannot be dismissed with the scaffold appbar's back button.

If a persistent bottom sheet created with [showBottomSheet] is already visible, it must be closed before building the Scaffold with a new [bottomSheet].

The value of [bottomSheet] can be any widget at all. It's unlikely to actually be a [BottomSheet], which is used by the implementations of [showBottomSheet] and [showModalBottomSheet]. Typically it's a widget that includes [Material].

See also:

- [showBottomSheet], which displays a bottom sheet as a route that can be dismissed with the scaffold's back button.
- [showModalBottomSheet], which displays a modal bottom sheet.
- [BottomSheetThemeData], which can be used to customize the default bottom sheet property values when using a [BottomSheet].

### bottomSheetScrimBuilder

A builder for the widget that obscures primary content while a bottom sheet is open.

The builder receives the current [BuildContext] and an [Animation] as parameters. The [Animation] ranges from 0.0 to 1.0 based on how much the bottom sheet covers the screen. A value of 0.0 represents when the bottom sheet covers 70% of the screen, and 1.0 represents when the bottom sheet fully covers the screen.

If this is null, then a non-dismissable [ModalBarrier] with [Colors.black] is used. The barrier is animated to fade in and out as the bottom sheet is opened and closed.

If the builder returns null, then no scrim is shown.

### drawer

A panel displayed to the side of the [body], often hidden on mobile devices. Swipes in from either left-to-right ([TextDirection.ltr]) or right-to-left ([TextDirection.rtl])

Typically a [Drawer].

To open the drawer, use the [ScaffoldState.openDrawer] function.

To close the drawer, use either [ScaffoldState.closeDrawer], [Navigator.pop] or press the escape key on the keyboard.

<callout-box>

To disable the drawer edge swipe on mobile, set the [Scaffold.drawerEnableOpenDragGesture] to false. Then, use [ScaffoldState.openDrawer] to open the drawer and [Navigator.pop] to close it.

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.drawer.0.dart#body}

</callout-box>

### drawerBarrierDismissible

Whether the drawer can be dismissed by tapping on the barrier.

If false, and a [drawer] is specified, then the barrier behind the drawer will not respond to a tap event and thus remains open.

Defaults to true, in which case the drawer will close upon the user tapping on the barrier.

### drawerDragStartBehavior

{@macro material_ui.DrawerController.dragStartBehavior}

### drawerEdgeDragWidth

The width of the area within which a horizontal swipe will open the drawer.

By default, the value used is 20.0 added to the padding edge of `MediaQuery.paddingOf(context)` that corresponds to the surrounding [TextDirection]. This ensures that the drag area for notched devices is not obscured. For example, if `TextDirection.of(context)` is set to [TextDirection.ltr], 20.0 will be added to `MediaQuery.paddingOf(context).left`.

### drawerEnableOpenDragGesture

Determines if the [Scaffold.drawer] can be opened with a drag gesture on mobile.

On desktop platforms, the drawer is not draggable.

By default, the drag gesture is enabled on mobile.

### drawerScrimColor

The color to use for the scrim that obscures primary content while a drawer is open.

If this is null, then [DrawerThemeData.scrimColor] is used. If that is also null, then it defaults to [Colors.black54].

### endDrawer

A panel displayed to the side of the [body], often hidden on mobile devices. Swipes in from right-to-left ([TextDirection.ltr]) or left-to-right ([TextDirection.rtl])

Typically a [Drawer].

To open the drawer, use the [ScaffoldState.openEndDrawer] function.

To close the drawer, use either [ScaffoldState.closeEndDrawer], [Navigator.pop] or press the escape key on the keyboard.

<callout-box>

To disable the drawer edge swipe, set the [Scaffold.endDrawerEnableOpenDragGesture] to false. Then, use [ScaffoldState.openEndDrawer] to open the drawer and [Navigator.pop] to close it.

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold.end_drawer.0.dart#body}

</callout-box>

### endDrawerEnableOpenDragGesture

Determines if the [Scaffold.endDrawer] can be opened with a gesture on mobile.

On desktop platforms, the drawer is not draggable.

By default, the drag gesture is enabled on mobile.

### extendBody

If true, and [bottomNavigationBar] or [persistentFooterButtons] is specified, then the [body] extends to the bottom of the Scaffold, instead of only extending to the top of the [bottomNavigationBar] or the [persistentFooterButtons].

If true, a [MediaQuery] widget whose bottom padding matches the height of the [bottomNavigationBar] will be added above the scaffold's [body].

This property is often useful when the [bottomNavigationBar] has a non-rectangular shape, like [CircularNotchedRectangle], which adds a [FloatingActionButton] sized notch to the top edge of the bar. In this case specifying `extendBody: true` ensures that scaffold's body will be visible through the bottom navigation bar's notch.

See also:

- [extendBodyBehindAppBar], which extends the height of the body to the top of the scaffold.

### extendBodyBehindAppBar

If true, and an [appBar] is specified, then the height of the [body] is extended to include the height of the app bar and the top of the body is aligned with the top of the app bar.

This is useful if the app bar's [AppBar.backgroundColor] is not completely opaque.

This property is false by default.

See also:

- [extendBody], which extends the height of the body to the bottom of the scaffold.

### floatingActionButton

A button displayed floating above [body], in the bottom right corner.

Typically a [FloatingActionButton].

### floatingActionButtonAnimator

Animator to move the [floatingActionButton] to a new [floatingActionButtonLocation].

If null, the [ScaffoldState] will use the default animator, [FloatingActionButtonAnimator.scaling].

### floatingActionButtonLocation

Responsible for determining where the [floatingActionButton] should go.

If null, the [ScaffoldState] will use the default location, [FloatingActionButtonLocation.endFloat].

### onDrawerChanged

Optional callback that is called when the [Scaffold.drawer] is opened or closed.

### onEndDrawerChanged

Optional callback that is called when the [Scaffold.endDrawer] is opened or closed.

### persistentFooterAlignment

The alignment of the [persistentFooterButtons] inside the [OverflowBar].

Defaults to [AlignmentDirectional.centerEnd].

### persistentFooterButtons

A set of buttons that are displayed at the bottom of the scaffold.

Typically this is a list of [TextButton] widgets. These buttons are persistently visible, even if the [body] of the scaffold scrolls.

These widgets will be wrapped in an [OverflowBar].

The [persistentFooterButtons] are rendered above the [bottomNavigationBar] but below the [body].

### persistentFooterDecoration

Decoration for the container that holds the [persistentFooterButtons].

By default, this container has a top border with a width of 1.0, created by [Divider.createBorderSide].

See also:

- [persistentFooterButtons], which defines the buttons to show in the footer.
- [persistentFooterAlignment], which defines the alignment of the footer buttons.

### primary

Whether this scaffold is being displayed at the top of the screen.

If true then the height of the [appBar] will be extended by the height of the screen's status bar, i.e. the top padding for [MediaQuery].

If true, on iOS and macOS, tapping the status bar scrolls the app's [PrimaryScrollController] to the top.

The default value of this property, like the default value of [AppBar.primary], is true.

### resizeToAvoidBottomInset

If true the [body] and the scaffold's floating widgets should size themselves to avoid the onscreen keyboard whose height is defined by the ambient [MediaQuery]'s [MediaQueryData.viewInsets] `bottom` property.

For example, if there is an onscreen keyboard displayed above the scaffold, the body can be resized to avoid overlapping the keyboard, which prevents widgets inside the body from being obscured by the keyboard.

Defaults to true.

### restorationId

Restoration ID to save and restore the state of the [Scaffold].

If it is non-null, the scaffold will persist and restore whether the [drawer] and [endDrawer] was open or closed.

The state of this widget is persisted in a [RestorationBucket] claimed from the surrounding [RestorationScope] using the provided restoration ID.

See also:

- [RestorationManager], which explains how state restoration works in Flutter.
