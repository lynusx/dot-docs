---
title: ChipTheme
slug: ChipTheme-class
---

将 chip 主题应用于基于 [RawChip] 的后代组件，例如 [Chip]、[InputChip]、[ChoiceChip]、[FilterChip] 和 [ActionChip]。

chip 主题描述了应用该主题的 chip 的颜色、形状和文本样式。

后代组件通过 [ChipTheme.of] 获取当前主题的 [ChipThemeData] 对象。当组件使用 [ChipTheme.of] 时，如果主题之后发生变化，该组件会自动重新构建。

通过 [Theme.of] 调用获得的 [ThemeData] 对象也包含一个默认的 [ThemeData.chipTheme]，可以通过复制（使用 [ChipThemeData.copyWith]）来自定义。

另请参阅：

- [Chip]，一种用于显示信息且可删除的 chip。
- [InputChip]，一种以紧凑形式表示复杂信息片段的 chip，例如实体（人物、地点或事物）或对话文本。
- [ChoiceChip]，允许从一组选项中进行单选。选择型 chip 包含相关的描述性文本或分类。
- [FilterChip]，使用标签或描述性词语来过滤内容。
- [ActionChip]，表示与主要内容相关的操作。
- [ChipThemeData]，描述 chip 主题的实际配置。
- [ThemeData]，描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const ChipTheme({
  super.key,
  required ChipThemeData data,
  required super.child,
})
```

将给定的主题 [data] 应用于 [child]。

## 静态方法

### of

```dart
ChipThemeData of(BuildContext context)
```

返回包含给定上下文的、距离最近的 [ChipTheme] 实例的数据。

如果给定的构建上下文中不存在 [ChipTheme]，则默认使用环境中的 [ThemeData.chipTheme]。

<callout-box>

```dart
class Spaceship extends StatelessWidget {
  const Spaceship({super.key});

  @override
  Widget build(BuildContext context) {
    return ChipTheme(
      data: ChipTheme.of(context).copyWith(backgroundColor: Colors.red),
      child: ActionChip(
        label: const Text('Launch'),
        onPressed: () { print('We have liftoff!'); },
      ),
    );
  }
}
```

</callout-box>

另请参阅：

- [ChipThemeData]，描述 chip 主题的实际配置。

## 实例属性

### data

为后代 chip 组件指定颜色、形状和文本样式值。
</content>
