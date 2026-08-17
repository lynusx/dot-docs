---
title: appBuildName
slug: appBuildName-variable
---

构建此应用时使用的构建名称。

这是应用 `pubspec.yaml` 中 `version` 字段里 `+` 分隔符之前的部分（例如 `version: 1.2.3+45` 对应的 `1.2.3`），若在构建时提供了 `--build-name` 选项，则为该选项的值。

与运行时查询（例如在 Web 上通过网络读取 `version.json`）不同，此常量被嵌入编译后的应用本身，因此它始终描述实际运行的代码。

如果 pubspec 没有 `version` 字段，且构建时也未提供 `--build-name` 选项，则此值为 `null`。
