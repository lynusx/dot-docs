---
title: DefaultAssetBundle
slug: DefaultAssetBundle-class
---

A widget that determines the default asset bundle for its descendants.

For example, used by [Image] to determine which bundle to use for [AssetImage]s if no bundle is specified explicitly.

{@tool snippet}

This can be used in tests to override what the current asset bundle is, thus allowing specific resources to be injected into the widget under test.

For example, a test could create a test asset bundle like this:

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

...then wrap the widget under test with a [DefaultAssetBundle] using this bundle implementation:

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

Assuming that `TestWidget` uses [DefaultAssetBundle.of] to obtain its [AssetBundle], it will now see the `TestAssetBundle`'s "Hello World!" data when requesting the "resources/test" asset.

See also:

- [AssetBundle], the interface for asset bundles.
- [rootBundle], the default asset bundle.

## 构造函数

### new

```dart
const DefaultAssetBundle({
  Key? key,
  required AssetBundle bundle,
  required Widget child,
})
```

Creates a widget that determines the default asset bundle for its descendants.

## 静态方法

### of

```dart
AssetBundle of(BuildContext context)
```

The bundle from the closest instance of this class that encloses the given context.

If there is no [DefaultAssetBundle] ancestor widget in the tree at the given context, then this will return the [rootBundle].

Typical usage is as follows:

```dart
AssetBundle bundle = DefaultAssetBundle.of(context);
```

## 实例属性

### bundle
The bundle to use as a default.

