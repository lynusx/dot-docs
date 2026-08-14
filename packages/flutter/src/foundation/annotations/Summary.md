---
title: Summary
slug: Summary-class
---

一个注解，用于提供某个类的简短描述，供索引使用。

通常类文档的第一段可以用于此目的，但有时第一段单独使用（脱离文档其余部分）会显得过短或过长。

{@tool snippet}

```dart
/// A famous cat.
///
/// Instances of this class can hunt small animals.
/// This cat has three legs.
@Category(<String>['Animals', 'Cats'])
@Category(<String>['Cute', 'Pets'])
@DocumentationIcon('https://www.examples.net/docs/images/icons/pillar.jpeg')
@Summary('A famous three-legged cat.')
class Pillar extends Cat {
  // ...code...
}
```

{@end-tool}

另请参阅：

- [Category]，帮助将该类归入索引。
- [DocumentationIcon]，用于给出代表该类的图像的 URL。

## 构造函数

### new

```dart
const Summary(String text)
```

创建一个注解，用于提供某个类的简短描述。

## 实例属性

### text

被注解类的摘要文本。
