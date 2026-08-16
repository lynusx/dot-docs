---
title: DefaultTextHeightBehavior
slug: DefaultTextHeightBehavior-class
---

未显式设置 [Text.textHeightBehavior] 的后代 [Text] 和 [EditableText] 组件将应用此 [TextHeightBehavior]。

如果该组件下方存在一个 [DefaultTextStyle.textHeightBehavior] 不为 null 的 [DefaultTextStyle]，则会优先使用 [DefaultTextStyle.textHeightBehavior]，而非该组件的 [TextHeightBehavior]。

另请参阅：

- [DefaultTextStyle]：定义应用于后代 [Text] 组件的 [TextStyle]。

## 构造函数

### new

```dart
const DefaultTextHeightBehavior({
  Key? key,
  required TextHeightBehavior textHeightBehavior,
  required Widget child,
})
```

为给定子树创建一个默认文本高度行为。

## 静态方法

### maybeOf

```dart
TextHeightBehavior? maybeOf(BuildContext context)
```

包含给定 context 的最近的 [DefaultTextHeightBehavior] 实例；如果找不到，则返回 null。

如果不存在这样的实例，此方法将返回 `null`。

调用此方法会在 [context] 中最近的 [DefaultTextHeightBehavior]（如果存在）上建立依赖关系。

典型用法如下：

```dart
TextHeightBehavior? defaultTextHeightBehavior = DefaultTextHeightBehavior.of(context);
```

另请参阅：

- [DefaultTextHeightBehavior.maybeOf]：与此方法类似，但在找不到 [DefaultTextHeightBehavior] 祖先节点时会触发断言。

### of

```dart
TextHeightBehavior of(BuildContext context)
```

包含给定 context 的最近的 [DefaultTextHeightBehavior] 实例。

如果不存在这样的实例，此方法在调试模式下会触发断言，在发布模式下会抛出异常。

典型用法如下：

```dart
TextHeightBehavior defaultTextHeightBehavior = DefaultTextHeightBehavior.of(context);
```

调用此方法会在 [context] 中最近的 [DefaultTextHeightBehavior] 上建立依赖关系。

另请参阅：

- [DefaultTextHeightBehavior.maybeOf]：与此方法类似，但在找不到 [DefaultTextHeightBehavior] 祖先节点时会返回 null。

## 实例属性

### textHeightBehavior

{@macro dart.ui.textHeightBehavior}
