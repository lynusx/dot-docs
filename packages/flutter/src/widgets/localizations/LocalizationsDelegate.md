---
title: LocalizationsDelegate
slug: LocalizationsDelegate-class
---

A factory for a set of localized resources of type `T`, to be loaded by a [Localizations] widget.

Typical applications have one [Localizations] widget which is created by the [WidgetsApp] and configured with the app's `localizationsDelegates` parameter (a list of delegates). The delegate's [type] is used to identify the object created by an individual delegate's [load] method.

An example of a class used as the value of `T` here would be [MaterialLocalizations].

## 构造函数

### new

```dart
const LocalizationsDelegate()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### type
no setter
The type of the object returned by the [load] method, T by default.

This type is used to retrieve the object "loaded" by this [LocalizationsDelegate] from the [Localizations] inherited widget. For example the object loaded by `LocalizationsDelegate<Foo>` would be retrieved with:

```dart
Foo foo = Localizations.of<Foo>(context, Foo)!;
```

It's rarely necessary to override this getter.

## 实例方法

### isSupported

```dart
bool isSupported(Locale locale)
```

Whether resources for the given locale can be loaded by this delegate.

Return true if the instance of `T` loaded by this delegate's [load] method supports the given `locale`'s language.

### load

```dart
Future<T> load(Locale locale)
```

Start loading the resources for `locale`. The returned future completes when the resources have finished loading.

It's assumed that this method will return an object that contains a collection of related string resources (typically defined with one method per resource). The object will be retrieved with [Localizations.of].

### shouldReload

```dart
bool shouldReload(covariant LocalizationsDelegate<T> old)
```

Returns true if the resources for this delegate should be loaded again by calling the [load] method.

This method is called whenever its [Localizations] widget is rebuilt. If it returns true then dependent widgets will be rebuilt after [load] has completed.

