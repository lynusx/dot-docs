---
title: DefaultMaterialLocalizations
slug: DefaultMaterialLocalizations-class
---

Material 组件所使用的美式英语字符串。

另请参阅：

- [GlobalMaterialLocalizations]，为多种语言提供 Material 本地化支持。
- [MaterialApp.localizationsDelegates]，默认会自动包含 [DefaultMaterialLocalizations.delegate]。

## 构造函数

### new

```dart
const DefaultMaterialLocalizations()
```

构造一个对象，为 Material 组件定义（仅限）美式英语的本地化字符串。

[LocalizationsDelegate] 的实现通常会调用静态方法 [load]，而不是直接构造此类。

## 静态属性

### delegate

一个 [LocalizationsDelegate]，使用 [DefaultMaterialLocalizations.load] 创建此类的实例。

[MaterialApp] 会自动将此值添加到 [MaterialApp.localizationsDelegates] 中。

## 静态方法

### load

```dart
Future<MaterialLocalizations> load(Locale locale)
```

创建一个对象，为 Material 库组件提供美式英语的资源值。

[locale] 参数会被忽略。

此方法通常用于创建 [LocalizationsDelegate]。[MaterialApp] 默认会这样做。
