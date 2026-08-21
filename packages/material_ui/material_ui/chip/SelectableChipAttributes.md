---
title: SelectableChipAttributes
slug: SelectableChipAttributes-class
---

一个接口，用于可以被选中的 Material Design 纸片。

各属性文档中提到的默认值是实现类通常采用的默认值（但此类本身不提供也不强制这些默认值）。

另请参阅：

- [InputChip]，一种以紧凑形式表示复杂信息的纸片，例如实体（人物、地点或事物）或会话文本。
- [ChoiceChip]，允许从一组选项中进行单选。选择型纸片包含相关的描述文字或分类。
- [FilterChip]，使用标签或描述性词语来过滤内容。
- <https://material.io/design/components/chips.html>

## 实例属性

### avatarBorder

无设置器
当 [selected] 属性为 true 时，绘制在头像上方的半透明高亮区域的形状。

仅使用该形状的外部路径。

默认为 [CircleBorder]。

### onSelected

无设置器
当纸片需要在选中和取消选中状态之间切换时调用。

当用户点击纸片时，如果设置了 [onSelected] 回调，会以 `!selected` 作为参数调用它（参见 [selected]）。

纸片会把新值传给该回调，但不会立即改变状态，直到父组件用新值重建该纸片。

传给 [onSelected] 的回调应通过 [State.setState] 方法更新父级 [StatefulWidget] 的状态，从而使父组件得以重建。

不能同时指定 [onSelected] 和 [TappableChipAttributes.onPressed] 回调。

<callout-box>

以下 [StatefulWidget] 展示了在 [InputChip] 中使用 onSelected 的方式。

```dart
class Wood extends StatefulWidget {
  const Wood({super.key});

  @override
  State<StatefulWidget> createState() => WoodState();
}

class WoodState extends State<Wood> {
  bool _useChisel = false;

  @override
  Widget build(BuildContext context) {
    return InputChip(
      label: const Text('Use Chisel'),
      selected: _useChisel,
      onSelected: (bool newValue) {
        setState(() {
          _useChisel = newValue;
        });
      },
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

### selected

无设置器
此纸片是否被选中。

如果 [onSelected] 非空，此值将用于决定是否显示选中对勾标记。

默认为 false。

### selectedColor

无设置器
用于纸片背景的颜色，表示其已被选中。

当 [selected] 为 true 时，该纸片处于选中状态。

### selectedShadowColor

无设置器
当高度大于 0 且纸片被选中时，纸片阴影的颜色。

默认值为 [Colors.black]。

### tooltip

无设置器
用于纸片主体区域（标签和头像所在的区域）的工具提示字符串。
