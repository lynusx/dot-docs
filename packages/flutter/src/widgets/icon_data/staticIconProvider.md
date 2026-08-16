---
title: staticIconProvider
slug: staticIconProvider-variable
---

用于标注只提供 static const [IconData] 实例的类的注解。

这会提示字体摇树优化器：在从打包字体中摇掉未使用的码点时，忽略此类声明中出现的常量 [IconData] 实例。

带有此注解的类必须只包含 "static const" 成员。如果存在任何非 const 的 [IconData] 实例，会导致导入了该声明的应用在 release 构建中无法使用图标摇树优化，从而生成更大的字体资源文件。

```dart
@staticIconProvider
abstract final class MyCustomIcons {
  static const String fontFamily = 'MyCustomIcons';
  static const IconData happyFace = IconData(1, fontFamily: fontFamily);
  static const IconData sadFace = IconData(2, fontFamily: fontFamily);
}
```
