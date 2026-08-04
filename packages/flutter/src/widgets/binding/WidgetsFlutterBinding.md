---
title: WidgetsFlutterBinding
slug: WidgetsFlutterBinding-class
---

A concrete binding for applications based on the Widgets framework.

This is the glue that binds the framework to the Flutter engine.

When using the widgets framework, this binding, or one that implements the same interfaces, must be used. The following mixins are used to implement this binding:

- [GestureBinding], which implements the basics of hit testing.
- [SchedulerBinding], which introduces the concepts of frames.
- [ServicesBinding], which provides access to the plugin subsystem.
- [PaintingBinding], which enables decoding images.
- [SemanticsBinding], which supports accessibility.
- [RendererBinding], which handles the render tree.
- [WidgetsBinding], which handles the widget tree.

## 静态方法

### ensureInitialized

```dart
WidgetsBinding ensureInitialized()
```

Returns an instance of the binding that implements [WidgetsBinding]. If no binding has yet been initialized, the [WidgetsFlutterBinding] class is used to create and initialize one.

You only need to call this method if you need the binding to be initialized before calling [runApp].

In the `flutter_test` framework, [testWidgets] initializes the binding instance to a [TestWidgetsFlutterBinding], not a [WidgetsFlutterBinding]. See [TestWidgetsFlutterBinding.ensureInitialized].

