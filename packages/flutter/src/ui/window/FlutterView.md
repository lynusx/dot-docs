---
title: FlutterView
slug: FlutterView-class
---

Flutter [Scene] 绘制所在的一个 view。

每个 [FlutterView] 都有自己的图层树，每当对其调用 [render] 并传入一个 [Scene] 时，就会渲染该图层树。

可以通过 [PlatformDispatcher] 获取 [FlutterView] 对象的引用。

## 内边距与 padding

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/widgets/window_padding.mp4}

在此示意图中，黑色区域代表应用无法绘制在其上的系统 UI。红色区域代表 view padding，该区域内 view 可能无法检测手势，也可能不希望在其中绘制内容。灰色区域代表系统键盘，可见时会覆盖底部的 view padding。

[viewInsets] 是操作系统为系统 UI（例如键盘）保留的物理像素，这类系统 UI 会完全遮挡在该区域内绘制的任何内容。

[viewPadding] 是显示屏每一侧可能被系统 UI 或显示屏物理侵入部分（例如电视上的过扫描区域或手机上的"刘海"）部分遮挡的物理像素。与 insets 不同，这些区域中可能有一部分会显示 view 绘制的像素而不被遮挡，例如手机顶部的刘海只覆盖该区域的一部分。而 insets 则会部分或完全遮挡窗口，例如不透明的键盘或半透明的状态栏，会不留缝隙地覆盖一片区域。

[padding] 属性由 [viewInsets] 和 [viewPadding] 共同计算得出。在适当的情况下，它允许 view inset"吸收"掉 view padding，例如手机键盘覆盖了底部 view padding 时的情形。

想要相对于 view padding（而不考虑 view insets）来定位元素的客户端，应使用 [viewPadding] 属性，例如无论键盘是否显示，都希望相对于 iPhone 的"安全区域"将某个组件绘制在屏幕中央。

对于想知道应考虑多少 padding、而不必关心当前 inset 状态的客户端，[padding] 很有用，例如判断某个手势是否应被视为用于滚动。此值会随 insets 的当前状态而变化。例如，可见的键盘无论如何都会消费掉 [viewPadding] 底部的所有手势，因此不需要在 [padding] 中考虑这部分，[padding] 在此类计算中总是安全可用的。

## 实例属性

### devicePixelRatio

无设置器（no setter）
此 view 所显示屏幕上，每个逻辑像素对应的设备像素数。

此数字可能不是 2 的幂，甚至可能不是整数。例如，Nexus 6 的设备像素比为 3.5。

设备像素也称为物理像素，逻辑像素也称为与设备无关或与分辨率无关的像素。

按定义，物理显示屏上大约每厘米 38 个逻辑像素，即每英寸约 96 个逻辑像素。[devicePixelRatio] 返回的值最终来自硬件本身、设备驱动程序，或存储在操作系统或固件中的一个硬编码值，可能存在误差，有时误差还相当明显。

Flutter 框架以逻辑像素为单位运作，因此很少需要直接处理此属性。

此值变化时，会调用 [PlatformDispatcher.onMetricsChanged]。使用 Flutter 框架时，通过 [MediaQuery.of] 获取设备像素比（经由 [MediaQueryData.devicePixelRatio]），而不是直接从 [FlutterView] 获取 [devicePixelRatio]，可以在此值变化时自动使依赖它的组件重建，而不必监听 [PlatformDispatcher.onMetricsChanged]。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。
- [Display.devicePixelRatio]，报告该显示器的 DPR，此处的值与 [display] 上暴露的值相同。

### display

无设置器（no setter）
此 view 所绘制到的 [Display]。

### displayCornerRadii

无设置器（no setter）
显示屏四角的半径，以物理像素表示。

目前仅在 Android API 31 及以上版本上会被填充。在更早的 Android 版本、iOS 及其他平台上，此值为 `null`。

### displayFeatures

无设置器（no setter）
{@template dart.ui.ViewConfiguration.displayFeatures}
被硬件特征遮挡的显示屏区域。

此列表仅在 Android 上会被填充。如果设备没有显示特征，此列表为空。

[DisplayFeature.bounds] 所定义的坐标空间横跨当前使用中的所有屏幕，这意味着屏幕之间的空间在概念上也是 Flutter view 空间的一部分，该显示特征的 [DisplayFeature.bounds] 是其中被遮挡的区域。可以使用 [DisplayFeature.type] 来判断该显示特征是否会遮挡屏幕。例如，[DisplayFeatureType.hinge] 和 [DisplayFeatureType.cutout] 都会遮挡显示，而 [DisplayFeatureType.fold] 只是显示屏上的一道折痕。

[DisplayFeatureType.hinge] 和 [DisplayFeatureType.fold] 这类可折叠的 [DisplayFeature] 还带有一个 [DisplayFeature.state]，可用于判断设备所处的姿态。
{@endtemplate}

此值变化时，会调用 [PlatformDispatcher.onMetricsChanged]。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。
- [MediaQuery.of]，访问此数据更简单的一种机制。

### gestureSettings

无设置器（no setter）
针对此 view 上执行的触摸手势的附加配置。

例如，手势设置中可能提供以物理像素定义的触摸容差，应优先使用它而非框架的触摸容差常量。

### padding

无设置器（no setter）
显示屏矩形每一侧、view 可以渲染、但可能被系统 UI（例如系统通知区域）或显示屏物理侵入部分（例如电视屏幕上的过扫描区域或手机传感器外壳）部分遮挡的物理像素数。

此值通过 `max(0.0, FlutterView.viewPadding - FlutterView.viewInsets)` 计算得出。这会将系统输入法（增加底部 inset）视为消费了相应数量的底部 padding。例如，在 iPhone X 上，当软键盘未绘制时（此时需考虑底部软按钮区域），[FlutterView.padding] 的 [EdgeInsets.bottom] 与 [FlutterView.viewPadding] 的 [EdgeInsets.bottom] 相同；但当软键盘可见时，该值会变为 `0.0`。

此值变化时，会调用 [PlatformDispatcher.onMetricsChanged]。使用 Flutter 框架时，通过 [MediaQuery.of] 获取 padding（经由 [MediaQueryData.padding]），而不是直接从 [FlutterView] 获取 [padding]，可以在此值变化时自动使依赖 padding 的组件重建，而不必监听 [PlatformDispatcher.onMetricsChanged]。

[viewInsets]、[viewPadding] 和 [padding] 三者之间的关系，在 [FlutterView] 的文档中有更详细的描述。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。
- [MediaQuery.of]，实现同样目的的更简单机制。
- [Scaffold]，在 Material Design 应用中自动应用此 padding。

### physicalConstraints

无设置器（no setter）
此 view 以物理像素表示的尺寸约束。

该 view 可以取任何满足这些约束的 [Size]。UI 框架通常会将这些约束用作其布局算法的输入，以确定该 view 的合适尺寸。要设置该 view 的尺寸，所选尺寸必须提供给 [render] 方法，并且必须满足这些约束。

此值变化时，会调用 [PlatformDispatcher.onMetricsChanged]。

在启动时，Dart 代码运行之前，该 view 的约束可能还未知。如果在应用生命周期早期观察此值，它可能会报告所有维度均为零的约束。

此值不考虑任何屏幕键盘或其他系统 UI。如果约束是紧约束（tight），[padding] 和 [viewInsets] 属性会提供关于该 view 每一侧可能被系统 UI 遮挡多少的信息；如果约束是松约束（loose），这一信息则无法提前得知。

另请参阅：

- [physicalSize]，返回该 view 的当前尺寸。

### physicalSize

无设置器（no setter）
平台最近一次报告的、此 view 中渲染场景所在矩形的当前尺寸。

如果该 view 配置了松散的 [physicalConstraints]，此值可能会滞后几帧，因为它只有在平台处理完某一帧所选定的尺寸（即提供给 [render] 方法的尺寸）后才会更新。因此，UI 框架的布局算法应使用 [physicalConstraints]（而非此值）作为根输入。

此值变化时，会调用 [PlatformDispatcher.onMetricsChanged]。使用 Flutter 框架时，通过 [MediaQuery.of] 获取尺寸（经由 [MediaQueryData.size]），而不是直接从 [FlutterView] 获取 [physicalSize]，可以在尺寸变化时自动使依赖它的组件重建，而不必监听 [PlatformDispatcher.onMetricsChanged]。

在启动时，Dart 代码运行之前，该 view 的尺寸可能还未知。如果在应用生命周期早期观察此值，它可能会报告 [Size.zero]。

此值不考虑任何屏幕键盘或其他系统 UI。[padding] 和 [viewInsets] 属性会提供关于该 view 每一侧可能被系统 UI 遮挡多少的信息。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。

### platformDispatcher

此 view 注册到的、并从中获取信息的平台分发器。

### systemGestureInsets

无设置器（no setter）
显示屏矩形每一侧、view 可以渲染、但操作系统会为系统导航目的而消费其中输入手势的物理像素数。

例如，操作系统可能会使用屏幕的垂直边缘：从边缘向内滑动可让用户返回到之前浏览过的屏幕历史记录。

此属性变化时，会调用 [PlatformDispatcher.onMetricsChanged]。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。
- [MediaQuery.of]，实现同样目的的更简单机制。

### viewId

此 view 的不透明 ID。

### viewInsets

无设置器（no setter）
显示屏矩形每一侧、view 可以渲染、但操作系统很可能在其上放置完全遮挡任何内容的系统 UI（例如键盘）的物理像素数。

此属性变化时，会调用 [PlatformDispatcher.onMetricsChanged]。使用 Flutter 框架时，通过 [MediaQuery.of] 获取 insets（经由 [MediaQueryData.viewInsets]），而不是直接从 [FlutterView] 获取 [viewInsets]，可以在其变化时自动使依赖它的组件重建，而不必监听 [PlatformDispatcher.onMetricsChanged]。

[viewInsets]、[viewPadding] 和 [padding] 三者之间的关系，在 [FlutterView] 的文档中有更详细的描述。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。
- [MediaQuery.of]，实现同样目的的更简单机制。
- [Scaffold]，在 Material Design 应用中自动应用此 view inset。

### viewPadding

无设置器（no setter）
显示屏矩形每一侧、view 可以渲染、但可能被系统 UI（例如系统通知区域）或显示屏物理侵入部分（例如电视屏幕上的过扫描区域或手机传感器外壳）部分遮挡的物理像素数。

与 [padding] 不同，此值不会随 [viewInsets] 而变化。例如，在 iPhone X 上，此值不会因软键盘的显示或隐藏而变化，而 [padding] 会。

此属性变化时，会调用 [PlatformDispatcher.onMetricsChanged]。使用 Flutter 框架时，通过 [MediaQuery.of] 获取 padding（经由 [MediaQueryData.viewPadding]），而不是直接从 [FlutterView] 获取 [viewPadding]，可以在此值变化时自动使依赖 padding 的组件重建，而不必监听 [PlatformDispatcher.onMetricsChanged]。

[viewInsets]、[viewPadding] 和 [padding] 三者之间的关系，在 [FlutterView] 的文档中有更详细的描述。

另请参阅：

- [WidgetsBindingObserver]，组件层用于观察此值变化的一种机制。
- [MediaQuery.of]，实现同样目的的更简单机制。
- [Scaffold]，在 Material Design 应用中自动应用此 padding。

## 实例方法

### render

```dart
void render(Scene scene, {Size? size})
```

使用新提供的 [Scene]，在 GPU 上更新此 view 的渲染内容。

此函数必须在 [PlatformDispatcher.onBeginFrame] 或 [PlatformDispatcher.onDrawFrame] 回调被调用的范围内调用。

如果在单次 [PlatformDispatcher.onBeginFrame]/[PlatformDispatcher.onDrawFrame] 回调序列中第二次调用此函数，或在这些回调的范围之外调用，该调用会被忽略。

要记录图形操作，需先创建一个 [PictureRecorder]，再构造一个 [Canvas]，并将该 [PictureRecorder] 传给其构造函数。发出所有图形操作之后，对该 [PictureRecorder] 调用 [PictureRecorder.endRecording] 函数，以获得表示这些图形操作的最终 [Picture]。

接下来，创建一个 [SceneBuilder]，并使用 [SceneBuilder.addPicture] 将该 [Picture] 添加到其中。然后可以通过 [SceneBuilder.build] 方法获得一个 [Scene] 对象，再通过此 [render] 函数将其展示给用户。

如果该 view 配置了松散的 [physicalConstraints]（即 [ViewConstraints.isTight] 返回 `false`），则必须提供一个满足这些约束的 `size`。此方法不会检查提供的 `size` 是否真正满足约束（这应在更高层完成），但非法的 `size` 可能导致未定义的渲染行为。如果未提供 `size`，则改用 [physicalSize]。

另请参阅：

- [SchedulerBinding]，管理帧调度的 Flutter 框架类。
- [RendererBinding]，管理布局和绘制的 Flutter 框架类。

### updateSemantics

```dart
void updateSemantics(SemanticsUpdate update)
```

更改此 [FlutterView] 保留的语义数据。

在通过此方法发送更新之前，必须先以 `true` 调用 [PlatformDispatcher.setSemanticsTreeEnabled]。

此函数会释放给定的 update，这意味着该语义更新之后将无法继续使用。
