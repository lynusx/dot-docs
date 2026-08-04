---
title: FragmentProgram
slug: FragmentProgram-class
---

An instance of [FragmentProgram] creates [Shader] objects (as used by [Paint.shader]).

For more information, see the website [documentation]( https://docs.flutter.dev/development/ui/advanced/shaders).

## 静态方法

### fromAsset

```dart
Future<FragmentProgram> fromAsset(String assetKey)
```

Creates a fragment program from the asset with key [assetKey].

The asset must be a file produced as the output of the `impellerc` compiler. The constructed object should then be reused via the [fragmentShader] method to create [Shader] objects that can be used by [Paint.shader].

## 实例方法

### fragmentShader

```dart
FragmentShader fragmentShader()
```

Returns a fresh instance of [FragmentShader].

