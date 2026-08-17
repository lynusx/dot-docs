---
title: AssetManifest
slug: AssetManifest-class
---

包含可用资源及其变体的详细信息。要了解资源变体及其声明方式，请参阅[分辨率感知的图片资源](https://flutter.dev/to/resolution-aware-images)。

## 静态方法

### loadFromAssetBundle

```dart
Future<AssetManifest> loadFromAssetBundle(AssetBundle bundle)
```

从 [AssetBundle] 对象加载资源清单数据，并根据该数据创建一个 [AssetManifest] 对象。

## 实例方法

### getAssetVariants

```dart
List<AssetMetadata>? getAssetVariants(String key)
```

检索某个资源及其变体的元数据。如果在资源清单中找不到该键，则返回 null。

此方法将主资源视为其自身的一个变体。如果主资源存在，返回的列表中会包含它。

### listAssets

```dart
List<String> listAssets()
```

列出所有主资源的键。这不包括作为其他资源变体的资源。

逻辑键映射到构建时 pubspec.yaml 文件中指定的资源路径。

更多信息请参阅[指定资源](https://docs.flutter.dev/ui/assets/assets-and-images#specifying-assets)和[加载资源](https://docs.flutter.dev/ui/assets/assets-and-images#loading-assets)。
