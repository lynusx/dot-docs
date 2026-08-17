---
title: rootBundle
slug: rootBundle-variable
---

加载此应用所依据的 [AssetBundle]。

[rootBundle] 包含应用构建时打包进去的资源。要为应用向 [rootBundle] 添加资源，请将它们添加到应用 `pubspec.yaml` 清单文件中 `flutter` 部分下的 `assets` 子部分。

例如：

```yaml
name: my_awesome_application
flutter:
  assets:
    - images/hamilton.jpeg
    - images/lafayette.jpeg
```

与其直接使用 [rootBundle]，不如考虑使用 [DefaultAssetBundle.of] 获取当前 [BuildContext] 对应的 [AssetBundle]。这一层间接性让祖先组件可以在运行时替换成不同的 [AssetBundle]（例如用于测试或本地化），而不是直接依赖构建时创建的 [rootBundle]。为方便起见，组件层级顶部的 [WidgetsApp] 或 [MaterialApp] 组件会将 [DefaultAssetBundle] 配置为 [rootBundle]。

另请参阅：

- [DefaultAssetBundle]
- [NetworkAssetBundle]
