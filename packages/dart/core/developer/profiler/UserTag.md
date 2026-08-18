---
title: UserTag
slug: UserTag-class
---

A UserTag can be used to group samples in the [DevTools CPU profiler](https://docs.flutter.dev/tools/devtools/cpu-profiler).

## 静态属性

### defaultTag

no setter
The default [UserTag] with label 'Default'.

### maxUserTags

The maximum number of UserTag instances that can be created by a program.

## 实例属性

### label

no setter
Label of this [UserTag].

## 实例方法

### makeCurrent

```dart
UserTag makeCurrent()
```

Make this [UserTag] the current tag for the isolate. Returns the current tag before setting.
