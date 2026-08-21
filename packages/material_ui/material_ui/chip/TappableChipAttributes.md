---
title: TappableChipAttributes
slug: TappableChipAttributes-class
---

一个接口，用于可以被点击的 Material Design 纸片。

各属性文档中提到的默认值是实现类通常采用的默认值（但此类本身不提供也不强制这些默认值）。

另请参阅：

- [InputChip]，一种以紧凑形式表示复杂信息的纸片，例如实体（人物、地点或事物）或会话文本。
- [ChoiceChip]，允许从一组选项中进行单选。选择型纸片包含相关的描述文字或分类。
- [FilterChip]，使用标签或描述性词语来过滤内容。
- [ActionChip]，表示与主要内容相关的操作。
- <https://material.io/design/components/chips.html>

## 实例属性

### onPressed

无设置器
当用户点击纸片时调用。

如果设置了 [onPressed]，当用户点击纸片的标签或头像部分时会调用此回调。如果 [onPressed] 为空，纸片将被禁用。

<callout-box>

```dart
class Blacksmith extends StatelessWidget {
  const Blacksmith({super.key});

  void startHammering() {
    print('bang bang bang');
  }

  @override
  Widget build(BuildContext context) {
    return InputChip(
      label: const Text('Apply Hammer'),
      onPressed: startHammering,
    );
  }
}
```

</callout-box>

### pressElevation

无设置器
按下过程中，相对于父组件应用在纸片上的高度。

用于控制纸片下方阴影的大小。

默认为 8。该值始终为非负数。

### tooltip

无设置器
用于纸片主体区域（标签和头像所在的区域）的工具提示字符串。
