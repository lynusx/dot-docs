---
title: NetworkAssetBundle
slug: NetworkAssetBundle-class
---

An [AssetBundle] that loads resources over the network.

This asset bundle does not cache any resources, though the underlying network stack may implement some level of caching itself.

## 构造函数

### new

```dart
NetworkAssetBundle(Uri baseUrl)
```

Creates a network asset bundle that resolves asset keys as URLs relative to the given base URL.

