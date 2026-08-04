---
title: LicenseEntry
slug: LicenseEntry-class
---

A license that covers part of the application's software or assets, to show in an interface such as the [LicensePage].

For optimal performance, [LicenseEntry] objects should only be created on demand in [LicenseEntryCollector] callbacks passed to [LicenseRegistry.addLicense].

## 构造函数

### new

```dart
const LicenseEntry()
```

This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### packages
no setter
The names of the packages that this license entry applies to.

### paragraphs
no setter
The paragraphs of the license, each as a [LicenseParagraph] consisting of a string and some formatting information.

Paragraphs can include newline characters, but this is discouraged as it results in ugliness.

