---
title: Enum
slug: Enum-class
---

An enumerated value.

This class is implemented by all types and values introduced using an `enum` declaration. Non-platform classes cannot extend or mix in this class. Concrete classes cannot implement the interface.

The identifier used to name an `enum` value is available as a [String], via the [EnumName.name] extension property on the `enum` value.

## 静态方法

### compareByIndex

```dart
int compareByIndex(T value1, T value2)
```

Compares two enum values by their [index].

A generic [Comparator] function for enum types which orders enum values by their [index] value, which corresponds to the source order of the enum element declarations in the `enum` declaration.

Example:
```dart
enum Season { spring, summer, autumn, winter }

void main() {
  var relationByIndex =
      Enum.compareByIndex(Season.spring, Season.summer); // < 0
  relationByIndex =
      Enum.compareByIndex(Season.summer, Season.spring); // > 0
  relationByIndex =
      Enum.compareByIndex(Season.spring, Season.winter); // < 0
  relationByIndex =
      Enum.compareByIndex(Season.winter, Season.spring); // > 0
}
```

### compareByName

```dart
int compareByName(T value1, T value2)
```

Compares enum values by name.

The [EnumName.name] of an enum value is a string representing the source name used to declare that enum value.

This [Comparator] compares two enum values by comparing their names, and can be used to sort enum values by their names. The comparison uses [String.compareTo], and is therefore case sensitive.

Example:
```dart
enum Season { spring, summer, autumn, winter }

void main() {
  var seasons = [...Season.values]..sort(Enum.compareByName);
  print(seasons);
  // [Season.autumn, Season.spring, Season.summer, Season.winter]
}
```

## 实例属性

### index
no setter
A numeric identifier for the enumerated value.

The values of a single enumeration are numbered consecutively from zero to one less than the number of values. This is also the index of the value in the enumerated type's static `values` list.

