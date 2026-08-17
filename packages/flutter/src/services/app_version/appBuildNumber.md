---
title: appBuildNumber
slug: appBuildNumber-variable
---

构建此应用时使用的构建号。

这是应用 `pubspec.yaml` 中 `version` 字段里 `+` 分隔符之后的部分（例如 `version: 1.2.3+45` 对应的 `45`），若在构建时提供了 `--build-number` 选项，则为该选项的值。

如果版本号没有构建号，且构建时也未提供 `--build-number` 选项，则此值为 `null`。
