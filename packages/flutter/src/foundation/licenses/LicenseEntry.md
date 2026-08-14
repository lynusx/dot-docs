---
title: LicenseEntry
slug: LicenseEntry-class
---

覆盖应用软件或资源部分内容的许可证，用于在诸如 [LicensePage] 之类的界面中展示。

为获得最佳性能，[LicenseEntry] 对象应仅在传给 [LicenseRegistry.addLicense] 的 [LicenseEntryCollector] 回调中按需创建。

## 构造函数

### new

```dart
const LicenseEntry()
```

此构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。

## 实例属性

### packages

无 setter
此许可证条目所适用的包的名称。

### paragraphs

无 setter
许可证的各个段落，每个段落都是一个 [LicenseParagraph]，由一个字符串和一些格式化信息组成。

段落中可以包含换行符，但不建议这样做，因为这会导致显示效果不美观。
