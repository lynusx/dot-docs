---
title: DesktopTextSelectionToolbarLayoutDelegate
slug: DesktopTextSelectionToolbarLayoutDelegate-class
---

如果能放得下，就将工具栏定位在 [anchor] 处；否则将其移动到刚好能完全显示在屏幕内的位置。

另请参阅：

- [desktopTextSelectionControls]，使用该类来定位自身。
- [cupertinoDesktopTextSelectionControls]，使用该类来定位自身。
- [TextSelectionToolbarLayoutDelegate]，为移动端文本选择工具栏执行类似的布局。

## 构造函数

### new

```dart
DesktopTextSelectionToolbarLayoutDelegate({required Offset anchor})
```

创建一个 TextSelectionToolbarLayoutDelegate 实例。

## 实例属性

### anchor

如果可能的话，用于渲染菜单的位置点。

应以本地坐标提供。
