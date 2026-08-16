---
title: ShaderWarmUp
slug: ShaderWarmUp-class
---

用于绘制图像以预热 Skia 着色器编译的接口。

当 Skia 首次在 GPU 上看到某种类型的绘制操作时，需要编译对应的着色器。这种编译可能很慢（20ms - 200ms）。把这段时间算作启动延迟，通常比在动画过程中出现卡顿要好。

因此，我们在 [PaintingBinding.initInstances] 调用期间使用此接口，把常见的着色器编译从动画期间转移到启动期间。如果需要，应用开发者可以创建自定义的 [ShaderWarmUp] 子类，并在调用 [PaintingBinding.initInstances] 之前，将其交给 [PaintingBinding.shaderWarmUp]。通常，这一步可以在调用 [runApp] 之前完成。

要判断某个绘制操作对预热着色器是否有用，可以检查它是否能改善最慢一帧的光栅化时间。另外，使用 `flutter run --profile --trace-skia` 进行追踪，可能会揭示是否存在与着色器编译相关的卡顿。如果存在这种卡顿，动画过程中会出现一些耗时较长的 `GrGLProgramBuilder::finalize` 调用。它们的父调用形如 `XyzOp`（例如 `FillRecOp`、`CircularRRectOp`），这表明 Xyz 绘制操作正在触发着色器编译。一个有用的着色器预热绘制操作，应该能消除动画中这类耗时较长的编译调用。要再次确认预热效果，可以使用 `flutter run --profile --trace-skia --start-paused` 进行追踪。带有相应 `XyzOp` 的 `GrGLProgramBuilder` 应该出现在启动阶段，而不是出现在后续动画的过程中。

这种预热需要在每台设备上单独运行，因为着色器编译取决于设备具体的 GPU 硬件和驱动。由于引擎与设备无关，这一过程无法在 Flutter 引擎编译期间预先计算完成。

如果不需要预热（例如启动延迟至关重要时），可以将 [PaintingBinding.shaderWarmUp] 设置为一个 [warmUpOnCanvas] 为空实现的自定义 ShaderWarmUp，或者直接设为 null。

另请参阅：

- [PaintingBinding.shaderWarmUp]，用于预热着色器的实际 [ShaderWarmUp] 实例。
- <https://docs.flutter.dev/perf/shader>

## 构造函数

### new

```dart
const ShaderWarmUp()
```

抽象 const 构造函数。此构造函数使子类可以提供 const 构造函数，以便在 const 表达式中使用。

## 实例属性

### size

no setter
预热图像的大小。

只要所有绘制内容都在屏幕范围内，具体大小并不太重要。100x100 是一个任意选取的小尺寸，足以容纳大量绘制调用。

自定义的着色器预热实现可以根据目标设备重写此属性。

## 实例方法

### execute

```dart
Future<void> execute()
```

构造一个大小为 [size] 的离屏图像，并在与该图像关联的画布上执行 [warmUpOnCanvas]。

目前，当 [kIsWeb] 为 true 时，此方法不起作用。

### warmUpOnCanvas

```dart
Future<void> warmUpOnCanvas(ui.Canvas canvas)
```

在给定的画布上触发绘制操作，以预热 GPU 着色器编译缓存。

要决定向自定义预热流程中添加哪些绘制操作，可以考虑使用 `flutter screenshot --vm-service-uri=<uri> --type=skia` 捕获一个 skp 文件，并用 <https://debugger.skia.org/> 分析它。另外，也可以使用 `flutter run --trace-skia` 运行应用，然后在 Flutter DevTools 时间线中查看光栅线程，了解哪些 Skia 绘制操作被频繁使用，以及哪些着色器编译正在导致卡顿。
