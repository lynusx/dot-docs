---
title: AssetBundle
slug: AssetBundle-class
---

应用使用的资源集合。

资源包（asset bundle）包含应用可以使用的资源，例如图片和字符串。访问这些资源是异步的，因此可以透明地通过网络（例如从 [NetworkAssetBundle]）或从本地文件系统加载，而不会阻塞应用的用户界面。

应用拥有一个 [rootBundle]，其中包含应用构建时打包进去的资源。要为应用向 [rootBundle] 添加资源，请将它们添加到应用 `pubspec.yaml` 清单文件中 `flutter` 部分下的 `assets` 子部分。

例如：

```yaml
name: my_awesome_application
flutter:
  assets:
    - images/hamilton.jpeg
    - images/lafayette.jpeg
```

与其直接访问全局静态变量 [rootBundle]，不如考虑使用 [DefaultAssetBundle.of] 获取当前 [BuildContext] 对应的 [AssetBundle]。这一层间接性让祖先组件可以在运行时替换成不同的 [AssetBundle]（例如用于测试或本地化），而不是直接依赖构建时创建的 [rootBundle]。为方便起见，组件层级顶部的 [WidgetsApp] 或 [MaterialApp] 组件会将 [DefaultAssetBundle] 配置为 [rootBundle]。

另请参阅：

- [DefaultAssetBundle]
- [NetworkAssetBundle]
- [rootBundle]

## 实例方法

### clear

```dart
void clear()
```

如果这是一个具有缓存能力的资源包，则清除所有缓存数据。

### evict

```dart
void evict(String key)
```

如果这是一个具有缓存能力的资源包，且给定的键描述了一个已缓存的资源，则将该资源从缓存中逐出，以便下次加载时会从资源包中重新读取缓存。

### load

```dart
Future<ByteData> load(String key)
```

以数据流的形式从资源包中检索二进制资源。

如果找不到该资源，则抛出异常。

返回的 [ByteData] 可以使用 [Uint8List.sublistView] 转换为 [Uint8List]（字节列表）。字节列表可用于接受 [Uint8List] 对象的 API，例如 [decodeImageFromList]，也可用于任何接受 [List<int>] 的 API，例如 [File.writeAsBytes] 或 [Utf8Codec.decode]（可通过 [utf8] 访问）。

### loadBuffer

```dart
Future<ui.ImmutableBuffer> loadBuffer(String key)
```

以不可变缓冲区的形式从资源包中检索二进制资源。

如果找不到该资源，则抛出异常。

### loadString

```dart
Future<String> loadString(String key, {bool cache = true})
```

从资源包中检索字符串。

如果找不到该资源，则抛出异常。

如果 `cache` 参数设为 false，则数据不会被缓存，读取数据时也可能绕过缓存。如果调用方打算自行做缓存，这会很有用（即使设为 true，也不一定会被缓存，具体取决于资源包的实现）。

此函数要求存储的字符串以 UTF-8 编码，因为解码字符串时会使用 [Utf8Codec]。如果字符串大于 50 KB，解码过程会被委托给一个 Isolate 执行，以避免主线程出现卡顿。

### loadStructuredBinaryData

```dart
Future<T> loadStructuredBinaryData(
  String key,
  FutureOr<T> Function(ByteData data) parser,
)
```

从资源包中检索 [ByteData]，用给定的函数解析它，并返回该函数的结果。

默认实现不会缓存结果；每次获取该资源时都会重新运行解析器。不过，部分子类可能会实现缓存（尤其是 [CachingAssetBundle] 的子类）。

### loadStructuredData

```dart
Future<T> loadStructuredData(
  String key,
  Future<T> Function(String value) parser,
)
```

从资源包中检索字符串，用给定的函数解析它，并返回该函数的结果。

默认实现不会缓存结果；每次获取该资源时都会重新运行解析器。不过，部分子类可能会实现缓存（尤其是 [CachingAssetBundle] 的子类）。
