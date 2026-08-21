---
title: MaterialTapTargetSize
slug: MaterialTapTargetSize-enum
---

配置部分 Material 组件的点击目标区域和布局尺寸。

更改 [ThemeData.materialTapTargetSize] 中的值会影响无障碍访问体验。

受影响的组件包括：

- [FloatingActionButton]，仅增大 mini 尺寸的点击目标区域。
- [MaterialButton]
- [OutlinedButton]
- [TextButton]
- [ElevatedButton]
- [IconButton]
- The time picker widget ([showTimePicker])
- [SnackBar]
- [Chip]
- [RawChip]
- [InputChip]
- [ChoiceChip]
- [FilterChip]
- [ActionChip]
- [Radio]
- [Switch]
- [Checkbox]

## 枚举值

### padded

将最小点击目标区域扩大到 48px × 48px。

这是 [ThemeData.materialTapTargetSize] 的默认值，也是符合 Android 无障碍扫描工具建议的推荐尺寸。

### shrinkWrap

将点击目标区域缩小到 Material 规范所规定的最小尺寸。
