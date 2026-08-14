---
title: PreviewLocalizationsData
slug: PreviewLocalizationsData-class
---

用于组件预览中的本地化对象与回调的集合。

## 构造函数

### new

```dart
const PreviewLocalizationsData({
  Locale? locale,
  List<Locale> supportedLocales = const <Locale>[Locale('en', 'US')],
  Iterable<LocalizationsDelegate<Object?>>? localizationsDelegates,
  LocaleListResolutionCallback? localeListResolutionCallback,
  LocaleResolutionCallback? localeResolutionCallback,
})
```

创建一个用于组件预览中的本地化对象与回调的集合。

## 实例属性

### locale

{@macro flutter.widgets.widgetsApp.locale}

另请参阅：

- [localeResolutionCallback]，可覆盖默认的 [supportedLocales] 匹配算法。
- [localizationsDelegates]，共同定义了此预览所使用的全部本地化资源。

### localeListResolutionCallback

{@macro flutter.widgets.widgetsApp.localeListResolutionCallback}

此回调会考虑整个首选语言区域列表。

该算法应能处理首选语言区域列表为 null 或空的情况，这表示 Flutter 尚未从平台接收到语言区域信息。

另请参阅：

- [basicLocaleListResolution]，默认的语言区域解析算法。

### localeResolutionCallback

{@macro flutter.widgets.widgetsApp.localeListResolutionCallback}

此回调只考虑默认语言区域，即首选语言区域列表中的第一个语言区域。相较于 [localeResolutionCallback]，更推荐设置 [localeListResolutionCallback]，因为它提供了完整的首选语言区域列表。

该算法应能处理语言区域为 null 的情况，这表示 Flutter 尚未从平台接收到语言区域信息。

另请参阅：

- [basicLocaleListResolution]，默认的语言区域解析算法。

### localizationsDelegates

此预览的 [Localizations] 组件所使用的委托。

这些委托共同定义了此预览的 [Localizations] 组件所使用的全部本地化资源。

### supportedLocales

{@macro flutter.widgets.widgetsApp.supportedLocales}

另请参阅：

- [localeResolutionCallback]，一个应用回调，用于在设备语言区域发生变化时解析应用的语言区域。
- [localizationsDelegates]，共同定义了此应用所使用的全部本地化资源。
- [basicLocaleListResolution]，默认的语言区域解析算法。
