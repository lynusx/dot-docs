---
title: ParagraphBoundary
slug: ParagraphBoundary-class
---

一种文本边界，把段落当作逻辑边界。

段落被定义为两个行终止符之间的范围。如果不存在行终止符，则段落边界就是整个文档。

## 构造函数

### new

```dart
const ParagraphBoundary(String _text)
```

用给定文本创建一个 [ParagraphBoundary]。

## 实例方法

### getLeadingTextBoundaryAt

```dart
int? getLeadingTextBoundaryAt(int position)
```

override
返回一个 [int]，表示包含给定 `position` 的段落的起始位置。返回的 [int] 是该段落前面的行终止符之后紧跟的那个代码单元的位置。

### getTrailingTextBoundaryAt

```dart
int? getTrailingTextBoundaryAt(int position)
```

override
返回一个 [int]，表示包含给定 `position` 的段落的结束位置。返回的 [int] 是该段落末尾行终止符所在的代码单元的位置。

