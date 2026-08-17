---
title: FragmentProgram
slug: FragmentProgram-class
---

[FragmentProgram] 的实例用于创建 [Shader] 对象（由 [Paint.shader] 使用）。

更多信息参阅网站[文档](https://docs.flutter.dev/development/ui/advanced/shaders)。

## 静态方法

### fromAsset

```dart
Future<FragmentProgram> fromAsset(String assetKey)
```

从键为 [assetKey] 的资源创建一个 fragment program。

该资源必须是 `impellerc` 编译器输出产生的文件。构造出的对象随后应通过 [fragmentShader] 方法复用，用于创建可被 [Paint.shader] 使用的 [Shader] 对象。

## 实例方法

### fragmentShader

```dart
FragmentShader fragmentShader()
```

返回一个全新的 [FragmentShader] 实例。
