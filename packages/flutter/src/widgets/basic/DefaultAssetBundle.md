---
title: DefaultAssetBundle
slug: DefaultAssetBundle-class
---

一个为其后代确定默认资源包（asset bundle）的组件。

例如，[Image] 会用它来确定在没有显式指定资源包时，[AssetImage] 应使用哪个资源包。

{@tool snippet}

这可以在测试中用于覆盖当前的资源包，从而将特定资源注入被测试的组件中。

例如，测试可以像下面这样创建一个测试用的资源包：

```dart
class TestAssetBundle extends CachingAssetBundle {
  @override
  Future<ByteData> load(String key) async {
    if (key == 'resources/test') {
      return ByteData.sublistView(utf8.encode('Hello World!'));
    }
    return ByteData(0);
  }
}
```

{@end-tool}
{@tool snippet}

……然后用这个资源包实现，通过 [DefaultAssetBundle] 包裹被测试的组件：

```dart
// continuing from previous example...
await tester.pumpWidget(
  MaterialApp(
    home: DefaultAssetBundle(
      bundle: TestAssetBundle(),
      child: const TestWidget(),
    ),
  ),
);
```

{@end-tool}

假设 `TestWidget` 使用 [DefaultAssetBundle.of] 来获取其 [AssetBundle]，那么它在请求 "resources/test" 资源时，现在会看到 `TestAssetBundle` 中的 "Hello World!" 数据。

另请参阅：

- [AssetBundle]，资源包的接口。
- [rootBundle]，默认的资源包。

## 构造函数

### new

```dart
const DefaultAssetBundle({
  Key? key,
  required AssetBundle bundle,
  required Widget child,
})
```

创建一个为其后代确定默认资源包的组件。

## 静态方法

### of

```dart
AssetBundle of(BuildContext context)
```

包含给定 context 的最近一个该类实例所提供的资源包。

如果在给定 context 处的组件树中没有 [DefaultAssetBundle] 祖先组件，则返回 [rootBundle]。

典型用法如下：

```dart
AssetBundle bundle = DefaultAssetBundle.of(context);
```

## 实例属性

### bundle

用作默认值的资源包。
