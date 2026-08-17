---
title: NetworkAssetBundle
slug: NetworkAssetBundle-class
---

一个通过网络加载资源的 [AssetBundle]。

此资源包不会缓存任何资源，不过底层的网络栈本身可能实现某种程度的缓存。

## 构造函数

### new

```dart
NetworkAssetBundle(Uri baseUrl)
```

创建一个网络资源包，它会将资源键解析为相对于给定基础 URL 的 URL。
