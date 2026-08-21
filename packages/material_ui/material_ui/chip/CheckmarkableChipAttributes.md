---
title: CheckmarkableChipAttributes
slug: CheckmarkableChipAttributes-class
---

一个接口，用于可以显示对勾标记的 Material Design chip（纸片）。

各属性文档中提到的默认值是实现类通常采用的默认值（但此类本身不提供也不强制这些默认值）。

另请参阅：

- [InputChip]，一种以紧凑形式表示复杂信息的纸片，例如实体（人物、地点或事物）或会话文本。
- [ChoiceChip]，允许从一组选项中进行单选。选择型纸片包含相关的描述文字或分类。
- [FilterChip]，使用标签或描述性词语来过滤内容。
- <https://material.io/design/components/chips.html>

## 实例属性

### checkmarkColor

无设置器
显示对勾标记时，该纸片对勾标记的 [Color]。

此颜色会覆盖平台亮度设置所决定的颜色。

如果为空，则会沿用平台亮度设置所选定的颜色。

### showCheckmark

无设置器
当 [SelectableChipAttributes.selected] 为 true 时，是否显示对勾标记。

默认为 true。
