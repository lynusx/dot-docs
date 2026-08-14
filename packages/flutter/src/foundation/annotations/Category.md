---
title: Category
slug: Category-class
---

用于给类添加分类注解，仅用于文档目的。

分类通常由一个部分（section）和一个子部分（subsection）表示，两者都是字符串。拥有该类所属库的工程团队负责定义该库中各个类所使用的分类。例如，Flutter 工程团队为 Flutter 组件定义了 "Basic/Buttons" 和 "Material Design/Buttons" 这样的分类。

一个类可以拥有多个分类。

{@tool snippet}

```dart
/// A copper coffee pot, as desired by Ben Turpin.
/// ...documentation...
@Category(<String>['Pots', 'Coffee'])
@Category(<String>['Copper', 'Cookware'])
@DocumentationIcon('https://example.com/images/coffee.png')
@Summary('A proper cup of coffee is made in a proper copper coffee pot.')
class CopperCoffeePot {
  // ...code...
}
```

{@end-tool}

另请参阅：

- [DocumentationIcon]，用于给出代表该类的图像的 URL。
- [Summary]，用于提供一行描述，覆盖内联文档自身的描述。

## 构造函数

### new

```dart
const Category(List<String> sections)
```

创建一个注解，用于提供某个类的分类信息。

## 实例属性

### sections

与此对象所代表分类的部分和子部分相对应的字符串。

按照惯例，该列表通常包含两项。允许的取值由拥有被注解类所属库的团队定义。
