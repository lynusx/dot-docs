---
title: Image
slug: Image-class
---

对已解码原始图像数据（像素）的一个不透明句柄。

要获取一个 [Image] 对象，请使用 [ImageDescriptor] API。

要绘制一个 [Image]，请使用 [Canvas] 类上的某个方法，例如 [Canvas.drawImage]。

接收图像对象的类或方法，必须在不再需要该句柄时对其调用 [dispose]。要创建一个对底层图像的可共享引用，请调用 [clone]。之后接收新实例的方法或对象将负责释放该实例，而底层图像本身会在所有未释放的句柄都被释放后才被释放。

如果 `dart:ui` 传递了一个 `Image` 对象，接收方希望与其他调用方共享该句柄，则必须在调用 [dispose] *之前*调用 [clone]。已释放的句柄不能再用于创建新句柄。

另请参阅：

- [Image](https://api.flutter.dev/flutter/widgets/Image-class.html)，[widgets] 库中的类。
- [ImageDescriptor]，可用于读取图像信息并创建用于解码的 codec。
- [instantiateImageCodec]，一个封装了 [ImageDescriptor] 的工具方法。

## 静态属性

### onCreate

一个用于报告图像创建事件的回调。

相比直接使用 [onCreate]，更推荐使用 flutter/foundation.dart 中的 [MemoryAllocations]，因为 [MemoryAllocations] 支持注册多个回调。

### onDispose

一个用于报告图像释放事件的回调。

相比直接使用 [onDispose]，更推荐使用 flutter/foundation.dart 中的 [MemoryAllocations]，因为 [MemoryAllocations] 支持注册多个回调。

## 实例属性

### colorSpace

无设置器（no setter）
该 [Image] 颜色所使用的色彩空间。

此值取决于该 [Image] 的创建方式。例如，加载一张处于 Display P3 色彩空间的 PNG 图像，会得到一个 [ColorSpace.extendedSRGB] 的图像。

在不支持广色域颜色的渲染后端上（除 iOS Impeller 外的所有后端），如果不支持渲染广色域颜色，广色域图像仍会报告为 [ColorSpace.sRGB]。

### debugDisposed

无设置器（no setter）
此底层图像的引用是否已被 [dispose]。

此属性只有在启用断言时才返回有效值，不得在其他情况下使用。

### height

沿图像垂直轴方向的图像像素数。

### width

沿图像水平轴方向的图像像素数。

## 实例方法

### clone

```dart
Image clone()
```

创建一个指向此图像的可释放句柄。

[Image] 的持有者必须在不再需要访问或绘制该图像时释放它。但是，一旦底层图像被释放，就无法再使用它。如果某个图像的持有者需要与另一个对象或方法共享对该图像的访问权限，[clone] 会创建一个副本句柄。底层图像只有在所有未释放的句柄都被释放后才会被释放。这样既能安全地共享图像引用，又能在所有使用方结束后释放底层资源。

如果当前持有者不再需要某个 [Image] 句柄，可以安全地将其传给另一个对象或方法。

要检查两个 [Image] 引用是否指向同一块底层图像内存，应使用 [isCloneOf]，而不是相等运算符或 [identical]。

以下示例演示了正确的用法。

```dart
import 'dart:async';
import 'dart:typed_data';
import 'dart:ui';

Future<Image> _loadImage(int width, int height) {
  final Completer<Image> completer = Completer<Image>();
  decodeImageFromPixels(
    Uint8List.fromList(List<int>.filled(width * height * 4, 0xFF)),
    width,
    height,
    PixelFormat.rgba8888,
    // 不必担心释放或克隆这个图像——责任已转移给调用方，
    // 这样做是安全的，因为此方法之后不会再接触该图像。
    (Image image) => completer.complete(image),
  );
  return completer.future;
}

Future<void> main() async {
  final Image image = await _loadImage(5, 5);
  // 一定要克隆该图像，因为 MyHolder 可能会释放它，
  // 而我们之后还需要再次访问它。
  final MyImageHolder holder = MyImageHolder(image.clone());
  final MyImageHolder holder2 = MyImageHolder(image.clone());
  // 现在释放它，因为我们不会再需要它了。
  image.dispose();

  final PictureRecorder recorder = PictureRecorder();
  final Canvas canvas = Canvas(recorder);

  holder.draw(canvas);
  holder.dispose();

  canvas.translate(50, 50);
  holder2.draw(canvas);
  holder2.dispose();
}

class MyImageHolder {
  MyImageHolder(this.image);

  final Image image;

  void draw(Canvas canvas) {
    canvas.drawImage(image, Offset.zero, Paint());
  }

  void dispose() => image.dispose();
}
```

返回的对象与此图像行为完全相同。只有当它是最后一个剩余句柄时，对其调用 [dispose] 才会真正释放底层原生资源。

### debugGetOpenHandleStackTraces

```dart
List<StackTrace>? debugGetOpenHandleStackTraces()
```

如果启用了断言，按创建顺序返回来自 [clone] 的每个未关闭句柄的 [StackTrace]。

如果未启用断言，此方法始终返回 `null`。

### dispose

```dart
void dispose()
```

释放此句柄对底层 Image 的占用。调用此方法后，该句柄将无法继续使用。

一旦所有未释放的句柄都被释放，底层图像也会随之被释放。

在调试模式下，[debugGetOpenHandleStackTraces] 会返回来自所有未关闭句柄创建点的 [StackTrace] 对象列表。这在需要判断程序中哪些部分导致某张图像一直驻留在内存中时很有用。

### isCloneOf

```dart
bool isCloneOf(Image other)
```

如果 `other` 是此对象的 [clone]，因而共享同一块底层图像内存，则返回 `true`，即使此对象或 `other` 已被 [dispose] 也是如此。

对于从同一底层资源解码出的两张图像，如果它们没有共享同一块内存，此方法可能返回 `false`。例如，如果同一个文件用 [instantiateImageCodec] 解码两次，或同样的字节数据用 [decodeImageFromPixels] 解码两次，就会得到两个渲染结果相同、但不共享底层内存的独立 [Image]，因此不会被视为彼此的克隆。

### toByteData

```dart
Future<ByteData?> toByteData({
  ImageByteFormat format = ImageByteFormat.rawRgba,
})
```

将该 [Image] 对象转换为一个字节数组。

[format] 参数指定返回字节所采用的格式。

对处于 [ColorSpace.extendedSRGB] 色彩空间的图像使用 [ImageByteFormat.rawRgba]，会导致其色域被压缩以适配 sRGB 色域，从而丢失广色域颜色。

返回一个 future，其在编码成功时以二进制图像数据完成，编码失败时以错误结束。
