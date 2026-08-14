---
title: LicenseRegistry
slug: LicenseRegistry-class
---

供各个包添加许可证的注册表，以便这些许可证能在诸如 [LicensePage] 之类的界面中一并展示。

包可以使用 [addLicense] 注册自己的许可证。想要展示所有许可证的用户界面，可以通过调用 [licenses] 来获取它们。

flutter 工具会自动收集每个包根目录下所有 LICENSE 文件的内容，并将其合并到默认资源包（asset bundle）中的一个 NOTICES 文件（或其压缩版本 `NOTICES.Z`）里。该文件中的各条许可证之间以一行八十个连字符（`-`）分隔，每条许可证开头是一份该许可证适用的包名列表（每行一个包名），与许可证正文之间以一个空行分隔。`services` 包注册了一个许可证收集器，用于拆分该文件并将每个条目添加到注册表中。

每个包中的 LICENSE 文件既可以只包含单条许可证，也可以采用上述格式。在后一种情况下，每条组成许可证及其包名列表会被独立合并。

另请参阅：

- [showAboutDialog]，显示一个 Material 风格的对话框，展示应用的相关信息，其中包含一个按钮，点击后会显示使用此 API 来选择待展示许可证的 [LicensePage]。
- [AboutListTile]，一个可以添加到 [Drawer] 中的组件。点击后会调用 [showAboutDialog]。

## 静态属性

### licenses

无 setter
返回已注册的许可证。

生成许可证列表的开销较大。

## 静态方法

### addLicense

```dart
void addLicense(LicenseEntryCollector collector)
```

向注册表添加许可证。

为了避免在非必要时实际处理许可证，许可证是通过添加一个返回 [LicenseEntry] 对象列表的闭包来添加的。只有在调用 [licenses] 本身时，该闭包才会被调用；在正常运行过程中，如果用户没有请求查看许可证，该闭包就不会被调用。

### reset

```dart
void reset()
```

重置 [LicenseRegistry] 的内部状态。

供测试时使用。
