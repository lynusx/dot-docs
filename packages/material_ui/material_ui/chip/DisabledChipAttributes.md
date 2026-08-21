---
title: DisabledChipAttributes
slug: DisabledChipAttributes-class
---

一个接口，用于可以启用和禁用的 Material Design 纸片。

各属性文档中提到的默认值是实现类通常采用的默认值（但此类本身不提供也不强制这些默认值）。

另请参阅：

- [InputChip]，一种以紧凑形式表示复杂信息的纸片，例如实体（人物、地点或事物）或会话文本。
- [ChoiceChip]，允许从一组选项中进行单选。选择型纸片包含相关的描述文字或分类。
- [FilterChip]，使用标签或描述性词语来过滤内容。
- <https://material.io/design/components/chips.html>

## 实例属性

### disabledColor

无设置器
用于纸片背景以表示其未启用的颜色。

当 [isEnabled] 为 false，或 [SelectableChipAttributes.onSelected]、[TappableChipAttributes.onPressed] 和 [DeletableChipAttributes.onDeleted] 这三者全部为空时，纸片处于禁用状态。

默认为 [Colors.black38]。

### isEnabled

无设置器
此纸片是否可接受输入。

如果此值为 true，但所有用户操作回调（即 [SelectableChipAttributes.onSelected]、[TappableChipAttributes.onPressed] 和 [DeletableChipAttributes.onDeleted]）都为空，则该控件仍会显示为禁用状态。

这通常用于希望纸片禁用、但仍显示删除按钮的场景。

对于没有此构造函数参数的类，如果其用户操作回调已设置，[isEnabled] 将返回 true。

默认为 true。
