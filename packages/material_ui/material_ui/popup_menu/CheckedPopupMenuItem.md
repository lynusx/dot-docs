---
title: CheckedPopupMenuItem
slug: CheckedPopupMenuItem-class
---

Material Design 弹出菜单中带对勾标记的一个菜单项。

要显示弹出菜单，请使用 [showMenu] 函数。要创建一个可以显示弹出菜单的按钮，可以考虑使用 [PopupMenuButton]。

[CheckedPopupMenuItem] 高 kMinInteractiveDimension 像素，与 [PopupMenuItem] 的默认最小高度相同。其水平布局使用 [ListTile]；对勾标记是一个 [Icons.done] 图标，显示在 [ListTile.leading] 位置。

<callout-box>

假设存在一个 `Commands` 枚举，列出了某个弹出菜单中可能出现的命令，包括 `Commands.heroAndScholar` 和 `Commands.hurricaneCame`；并进一步假设存在一个布尔类型的成员字段 `_heroAndScholar`。下面的示例展示了一个菜单，其中一个菜单项带有对勾标记，可以切换该布尔值；另一个菜单项不带对勾标记，用于选择第二个选项。（示例中还展示了在这两个菜单项之间放置了一条分隔线。）

```dart
PopupMenuButton<Commands>(
  onSelected: (Commands result) {
    switch (result) {
      case Commands.heroAndScholar:
        setState(() { _heroAndScholar = !_heroAndScholar; });
      case Commands.hurricaneCame:
        // ...handle hurricane option
        break;
      // ...other items handled here
    }
  },
  itemBuilder: (BuildContext context) => <PopupMenuEntry<Commands>>[
    CheckedPopupMenuItem<Commands>(
      checked: _heroAndScholar,
      value: Commands.heroAndScholar,
      child: const Text('Hero and scholar'),
    ),
    const PopupMenuDivider(),
    const PopupMenuItem<Commands>(
      value: Commands.hurricaneCame,
      child: ListTile(leading: Icon(null), title: Text('Bring hurricane')),
    ),
    // ...other items listed here
  ],
)
```

</callout-box>

需要特别注意第二个菜单项是如何使用带有空白 [Icon] 的 [ListTile]（位于 [ListTile.leading] 位置）来实现与带对勾标记的菜单项相同的对齐效果的。

另请参阅：

- [PopupMenuItem]，用于选取命令（而非切换某个值）的弹出菜单条目。
- [PopupMenuDivider]，仅为一条水平线的弹出菜单条目。
- [showMenu]，在给定位置动态显示弹出菜单的方法。
- [PopupMenuButton]，点击后会自动显示菜单的 [IconButton]。

## 构造函数

### new

```dart
const CheckedPopupMenuItem({
  super.key,
  T? value,
  bool checked = false,
  bool enabled,
  EdgeInsets? padding,
  double height,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  MouseCursor? mouseCursor,
  Widget? child,
  VoidCallback? onTap,
})
```

创建一个带对勾标记的弹出菜单项。

默认情况下，该菜单项处于 [enabled] 状态但未选中。要将该项标记为已选中，请将 [checked] 设置为 true。

## 实例属性

### checked

是否在菜单项旁边显示对勾标记。

默认为 false。

为 true 时，会显示一个 [Icons.done] 对勾标记。

选中此弹出菜单项时，对勾标记会相应地淡入或淡出，以表示隐含的新状态。

### child

override
no setter
此组件在组件树中下方的子组件。

通常为 [Text]。系统会为子组件提供合适的 [DefaultTextStyle] 作用域。文本应足够短，以避免换行。

此组件被放置在 [ListTile] 的 [ListTile.title] 插槽中，该 [ListTile] 的 [ListTile.leading] 插槽为 [Icons.done] 图标。
