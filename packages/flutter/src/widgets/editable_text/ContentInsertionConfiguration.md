---
title: ContentInsertionConfiguration
slug: ContentInsertionConfiguration-class
---

用于配置通过软键盘插入媒体内容的能力。

该配置提供了一个处理程序，用于处理通过系统输入法插入的任何富内容，同时也提供了限制所插入内容 MIME 类型的能力。

另请参阅：

- [EditableText.contentInsertionConfiguration]

## 构造函数

### new

```dart
ContentInsertionConfiguration({
  required ValueChanged<KeyboardInsertedContent> onContentInserted,
  List<String> allowedMimeTypes = kDefaultContentInsertionMimeTypes,
})
```

使用指定的选项创建一个内容插入配置。

必须提供以 [onContentInserted] 形式给出的插入内容处理程序。

也可以通过 [allowedMimeTypes] 提供允许插入内容的 MIME 类型，该列表不能为空。

## 实例属性

### allowedMimeTypes

{@template flutter.widgets.contentInsertionConfiguration.allowedMimeTypes}
在用户通过设备键盘插入基于图像的内容时使用，目前仅在 Android 上使用。

所传入的字符串列表决定了哪些 MIME 类型允许通过设备键盘插入。

默认的 MIME 类型由 [kDefaultContentInsertionMimeTypes] 给出。这些是所有能够从键盘处理并插入的 MIME 类型。

该字段不能为空列表。

{@tool dartpad}
此示例展示了如何将图像插入限制为特定的文件类型。

** See code in examples/api/lib/widgets/editable_text/editable_text.on_content_inserted.0.dart **
{@end-tool}

另请参阅：

- <https://developer.android.com/guide/topics/text/image-keyboard>
  {@endtemplate}

### onContentInserted

当用户通过虚拟（屏幕）键盘插入内容时调用，目前仅在 Android 上使用。

[KeyboardInsertedContent] 持有表示所插入内容的数据。

{@tool dartpad}

此示例展示了如何在 `TextField` 中访问插入内容的数据。

** See code in examples/api/lib/widgets/editable_text/editable_text.on_content_inserted.0.dart **
{@end-tool}

另请参阅：

- <https://developer.android.com/guide/topics/text/image-keyboard>
