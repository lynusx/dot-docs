---
title: MaterialSlice
slug: MaterialSlice-class
---

一个可用作 [MergeableMaterial] 子组件的类。它是 [Material] 的一个切片，可以与其他切片进行合并动画。

所有 [MaterialSlice] 对象都需要一个 [LocalKey]。

## 构造函数

### new

```dart
const MaterialSlice({
  required LocalKey key,
  required Widget child,
  Color? color,
})
```

创建一个可在 [MergeableMaterial] 中合并的 [Material] 切片。

## 实例属性

### child

此切片的内容。

{@macro flutter.widgets.ProxyWidget.child}

### color

定义此切片的颜色。

默认情况下，[color] 的值为 [ThemeData.cardColor]。
