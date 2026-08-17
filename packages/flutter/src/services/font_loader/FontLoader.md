---
title: FontLoader
slug: FontLoader-class
---

一个用于在运行时动态加载字体的类。

[FontLoader] 类提供了一种构建器模式：调用者先构建出组成某个字体族（family）的资源，然后调用 [load] 把整个字体族加载到正在运行的 Flutter 应用中。

## 构造函数

### new

```dart
FontLoader(String family)
```

创建一个新的 [FontLoader]，用于为指定的 [family] 加载字体资源。

在调用 [load] 之前，此字体族都不可用。

## 实例属性

### family

正在加载的字体族。

该字体族汇集了一系列相关的字体资源，每个资源定义了该字体族内某个特定 [FontWeight] 和 [FontStyle] 的渲染方式。

## 实例方法

### addFont

```dart
void addFont(Future<ByteData> bytes)
```

注册一个由此字体加载器加载的字体资源。

[bytes] 参数指定实际的字体资源字节数据。目前仅支持 OpenType（OTF）和 TrueType（TTF）字体。

[load] 方法会按此方法被调用的顺序加载各个字体。

### load

```dart
Future<void> load()
```

把此字体加载器的字体 [family] 及其所有相关资源加载到 Flutter 引擎中，使该字体可供当前应用使用。

此方法每个字体加载器只应调用一次。尝试从同一个加载器多次加载字体，会导致抛出 [StateError]。

如果任何字体资源的 future 产生错误，则返回的 future 会以错误状态完成。

### loadFont

```dart
Future<void> loadFont(Uint8List list, String family)
```

用于把字体资源加载到引擎中的钩子。

子类可以重写此方法，用自定义逻辑替换默认加载逻辑（例如，在测试中模拟底层引擎 API）。
</content>
