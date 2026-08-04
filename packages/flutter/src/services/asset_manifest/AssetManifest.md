---
title: AssetManifest
slug: AssetManifest-class
---

Contains details about available assets and their variants. See [Resolution-aware image assets](https://flutter.dev/to/resolution-aware-images) to learn about asset variants and how to declare them.

## 静态方法

### loadFromAssetBundle

```dart
Future<AssetManifest> loadFromAssetBundle(AssetBundle bundle)
```

Loads asset manifest data from an [AssetBundle] object and creates an [AssetManifest] object from that data.

## 实例方法

### getAssetVariants

```dart
List<AssetMetadata>? getAssetVariants(String key)
```

Retrieves metadata about an asset and its variants. Returns null if the key was not found in the asset manifest.

This method considers a main asset to be a variant of itself. The returned list will include it if it exists.

### listAssets

```dart
List<String> listAssets()
```

Lists the keys of all main assets. This does not include assets that are variants of other assets.

The logical key maps to the path of an asset specified in the pubspec.yaml file at build time.

See [Specifying assets](https://docs.flutter.dev/ui/assets/assets-and-images#specifying-assets) and [Loading assets](https://docs.flutter.dev/ui/assets/assets-and-images#loading-assets) for more information.

