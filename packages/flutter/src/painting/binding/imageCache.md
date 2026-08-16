---
title: imageCache
slug: imageCache-function
---

```dart
ImageCache imageCache()
```

实现 Flutter 框架图像缓存的单例。

该缓存由 [ImageProvider] 在内部使用，通常不应直接访问。

图像缓存在启动期间由 [PaintingBinding] 的 [PaintingBinding.createImageCache] 方法创建。
