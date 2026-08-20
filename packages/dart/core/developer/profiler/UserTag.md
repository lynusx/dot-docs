---
title: UserTag
slug: UserTag-class
---

UserTag 可用于在 [DevTools CPU 性能分析器](https://docs.flutter.dev/tools/devtools/cpu-profiler)中对样本进行分组。

## 静态属性

### defaultTag

无设置器
标签为 "Default" 的默认 [UserTag]。

### maxUserTags

一个程序可以创建的 UserTag 实例的最大数量。

## 实例属性

### label

无设置器
此 [UserTag] 的标签。

## 实例方法

### makeCurrent

```dart
UserTag makeCurrent()
```

将此 [UserTag] 设为该 isolate 的当前标签。返回设置前的当前标签。
