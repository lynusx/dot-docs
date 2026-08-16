---
title: LocalizationsDelegate
slug: LocalizationsDelegate-class
---

一个类型为 `T` 的本地化资源集合的工厂，供 [Localizations] 组件加载使用。

典型的应用只有一个 [Localizations] 组件，它由 [WidgetsApp] 创建，并通过应用的 `localizationsDelegates` 参数（一个 delegate 列表）进行配置。该 delegate 的 [type] 用于标识由某个具体 delegate 的 [load] 方法所创建的对象。

这里作为 `T` 值使用的类的一个示例是 [MaterialLocalizations]。

## 构造函数

### new

```dart
const LocalizationsDelegate()
```

抽象的 const 构造函数。此构造函数使子类得以提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例属性

### type

无 setter
[load] 方法返回的对象类型，默认为 T。

此类型用于从 [Localizations] 继承组件中获取由此 [LocalizationsDelegate] "加载"的对象。例如，由 `LocalizationsDelegate<Foo>` 加载的对象可以这样获取：

```dart
Foo foo = Localizations.of<Foo>(context, Foo)!;
```

通常很少需要重写此 getter。

## 实例方法

### isSupported

```dart
bool isSupported(Locale locale)
```

此 delegate 是否能加载给定 locale 的资源。

如果此 delegate 的 [load] 方法所加载的 `T` 实例支持给定 `locale` 的语言，则返回 true。

### load

```dart
Future<T> load(Locale locale)
```

开始加载 `locale` 对应的资源。资源加载完成后，返回的 future 会完成。

假定此方法会返回一个包含相关字符串资源集合的对象（通常每个资源对应一个方法）。该对象将通过 [Localizations.of] 获取。

### shouldReload

```dart
bool shouldReload(covariant LocalizationsDelegate<T> old)
```

如果此 delegate 的资源应该通过调用 [load] 方法重新加载，则返回 true。

每当其 [Localizations] 组件被重建时，都会调用此方法。如果返回 true，则依赖它的组件将在 [load] 完成后被重建。
