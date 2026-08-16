---
title: DefaultWidgetsLocalizations
slug: DefaultWidgetsLocalizations-class
---

widgets 库的美式英语本地化实现。

另请参阅：

- [GlobalWidgetsLocalizations]，为多种语言提供 widgets 本地化。
- [WidgetsApp.localizationsDelegates]，它默认会自动包含 [DefaultWidgetsLocalizations.delegate]。

## 构造函数

### new

```dart
const DefaultWidgetsLocalizations()
```

构造一个对象，为 widgets 库定义（仅限）美式英语的本地化值。

[LocalizationsDelegate] 的实现通常会调用静态方法 [load]

## 静态属性

### delegate

一个使用 [DefaultWidgetsLocalizations.load] 来创建此类实例的 [LocalizationsDelegate]。

[WidgetsApp] 会自动将此值添加到 [WidgetsApp.localizationsDelegates]。

## 静态方法

### load

```dart
Future<WidgetsLocalizations> load(Locale locale)
```

创建一个为 widgets 库最底层提供美式英语资源值的对象。

[locale] 参数会被忽略。

此方法通常用于创建一个 [LocalizationsDelegate]。[WidgetsApp] 默认就是这样做的。
