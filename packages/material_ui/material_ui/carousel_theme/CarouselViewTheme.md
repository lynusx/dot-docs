---
title: CarouselViewTheme
slug: CarouselViewTheme-class
---

将轮播图（carousel）主题应用于后代 [CarouselView] 组件。

后代组件通过 [CarouselViewTheme.of] 获取当前主题的 [CarouselViewThemeData]。当组件使用 [CarouselViewTheme.of] 时，如果主题后续发生变化，该组件会自动重建。

可以使用 [ThemeData.carouselViewTheme] 将轮播图主题指定为整体 Material 主题的一部分。

另请参阅：

- [CarouselViewThemeData]，用于描述轮播图主题的实际配置。
- [Theme]，用于控制整体主题的继承。

## 构造函数

### new

```dart
const CarouselViewTheme({
  super.key,
  required CarouselViewThemeData data,
  required super.child,
})
```

创建一个轮播图主题，用于配置所有后代 [CarouselView] 组件。

## 静态方法

### of

```dart
CarouselViewThemeData of(BuildContext context)
```

从最近的 [CarouselViewTheme] 祖先中返回配置 [data]。

如果没有祖先，则返回 [ThemeData.carouselViewTheme]。

典型用法如下：

```dart
CarouselViewThemeData theme = CarouselViewTheme.of(context);
```

## 实例属性

### data

后代轮播图组件的属性。

## 实例方法

### updateShouldNotify

```dart
bool updateShouldNotify(CarouselViewTheme oldWidget)
```

override
如果两个主题的 [data] 字段不同，则返回 true。

### wrap

```dart
Widget wrap(BuildContext context, Widget child)
```

override
用包含 [data] 的 [CarouselViewTheme] 包裹给定的 [child]。
</content>
