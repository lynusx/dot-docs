---
title: LocalizationsResolver
slug: LocalizationsResolver-class
---

用于管理本地化解析的辅助类。

另请参阅：

- [WidgetsApp]，它借助 [LocalizationsResolver] 来处理 locale。

## 构造函数

### new

```dart
LocalizationsResolver({
  required Iterable<Locale> supportedLocales,
  Locale? locale,
  LocaleListResolutionCallback? localeListResolutionCallback,
  LocaleResolutionCallback? localeResolutionCallback,
  Iterable<LocalizationsDelegate<Object?>>? localizationsDelegates,
})
```

创建一个 [LocalizationsResolver]，用于从 [supportedLocales] 集合中确定最匹配的 locale。

如果提供了 [locale]，locale 解析将尝试使用它作为当前 locale，而不是系统 locale。

可以通过提供 [localeListResolutionCallback] 或 [localeResolutionCallback] 来覆盖默认的 locale 解析行为。

通过 [localizationsDelegates] 设置的代理（delegate）共同定义了某个 [Localizations] 组件的全部本地化资源。

另请参阅：

- [LocalizationsResolver.localeListResolutionCallback] 和 [LocalizationsResolver.localeResolutionCallback]，其中包含关于 locale 解析行为的更多细节。
- [LocalizationsDelegate]，其中包含关于向 [Localizations] 组件提供本地化资源的更多细节。

## 实例属性

### locale

无 setter
根据当前平台 locale 和给定的 [supportedLocales] 集合当前解析出的 [Locale]。

### localeListResolutionCallback

无 setter
{@macro flutter.widgets.widgetsApp.localeListResolutionCallback}

另请参阅：

- [basicLocaleListResolution]，默认的 locale 解析算法。

### localeResolutionCallback

无 setter
{@macro flutter.widgets.LocaleResolutionCallback}

### localizationsDelegates

无 setter
{@macro flutter.widgets.widgetsApp.localizationsDelegates}

### supportedLocales

无 setter
{@macro flutter.widgets.widgetsApp.supportedLocales}

另请参阅：

- [localeResolutionCallback]，一个在设备 locale 发生变化时用于解析应用 locale 的应用回调。
- [localizationsDelegates]，它们共同定义了此应用所使用的全部本地化资源。
- [basicLocaleListResolution]，默认的 locale 解析算法。

## 实例方法

### update

```dart
void update({
  required Locale? locale,
  required LocaleListResolutionCallback? localeListResolutionCallback,
  required LocaleResolutionCallback? localeResolutionCallback,
  required Iterable<LocalizationsDelegate<Object?>>? localizationsDelegates,
  required Iterable<Locale> supportedLocales,
})
```

替换一个或多个用于本地化解析的属性，并重新解析 locale。
