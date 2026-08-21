---
title: DropdownMenuDecorationBuilder
slug: DropdownMenuDecorationBuilder-typedef
---

```dart
typedef DropdownMenuDecorationBuilder =
    InputDecoration Function(BuildContext context, MenuController controller)
```

[DropdownMenu.decorationBuilder] 所使用的构建函数类型，用于构建传递给内部文本框的 [InputDecoration]。

`context` 是构建该装饰所处的上下文。

`controller` 是可用于打开、关闭菜单以及查询当前状态的 [MenuController]。
