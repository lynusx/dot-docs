---
title: Directionality
slug: Directionality-class
---

一个确定文本及对文本方向敏感的渲染对象的环境方向性的组件。

例如，[Padding] 依赖 [Directionality] 来将 [EdgeInsetsDirectional] 对象解析为绝对的 [EdgeInsets] 对象。

{@tool snippet}

本示例使用从右到左的 [TextDirection]，绘制了一个右边距为 8 像素的蓝色盒子。

```dart
Directionality(
  textDirection: TextDirection.rtl,
  child: Container(
    margin: const EdgeInsetsDirectional.only(start: 8),
    color: Colors.blue,
  ),
)
```

{@end-tool}

## 构造函数

### new

```dart
const Directionality({
  Key? key,
  required TextDirection textDirection,
  required Widget child,
})
```

创建一个确定文本及对文本方向敏感的渲染对象的方向性的组件。

## 静态方法

### maybeOf

```dart
TextDirection? maybeOf(BuildContext context)
```

包含给定 context 的最近一个该类实例所提供的文本方向。

如果在给定 context 处的组件树中没有 [Directionality] 祖先组件，则返回 null。

典型用法如下：

```dart
TextDirection? textDirection = Directionality.maybeOf(context);
```

另请参阅：

- [of]，如果组件树中没有 [Directionality] 祖先组件，它会抛出异常。

### of

```dart
TextDirection of(BuildContext context)
```

包含给定 context 的最近一个该类实例所提供的文本方向。

如果在给定 context 处的组件树中没有 [Directionality] 祖先组件，那么在调试模式下会抛出一个描述性的 [FlutterError]，在发布模式下则会抛出一个异常。

典型用法如下：

```dart
TextDirection textDirection = Directionality.of(context);
```

另请参阅：

- [maybeOf]，如果组件树中没有 [Directionality] 祖先组件，它会返回 null。

## 实例属性

### textDirection

该子树的文本方向。
