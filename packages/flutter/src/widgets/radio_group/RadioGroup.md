---
title: RadioGroup
slug: RadioGroup-class
---

radio 的分组。

该组件把子树中类型 T 相同的所有 radio（如 [RawRadio]、[Radio]、[CupertinoRadio]）视为一个分组。类型不同的 radio 不会被纳入该分组。

该组件为子树中值类型相同的 radio 管理分组值。

使用该组件还能为 radio 按钮提供键盘导航和语义支持，符合 [APG](https://www.w3.org/WAI/ARIA/apg/patterns/radio/) 规范。

键盘行为如下：

- Tab 和 Shift+Tab：将焦点移入或移出该 radio 分组。焦点移入分组时，如果已有某个 radio 按钮被选中，焦点会落在该按钮上；否则焦点落在按阅读顺序排列的第一个 radio 按钮上。
- Space：切换当前获得焦点的 radio 按钮的选中状态。
- 右箭头键和下箭头键：将选中项移动到分组中按阅读顺序排列的下一个 radio 按钮。
- 左箭头键和上箭头键：将选中项移动到分组中按阅读顺序排列的上一个 radio 按钮。

到达分组中第一个或最后一个 radio 时，方向键会循环回绕。

{@tool dartpad}
下面是 RadioGroup 组件的一个示例。

试着用 Tab 键、方向键和空格键，看看该组件如何响应。

** See code in examples/api/lib/widgets/radio_group/radio_group.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const RadioGroup({
  Key? key,
  T? groupValue,
  required ValueChanged<T?> onChanged,
  required Widget child,
})
```

创建一个 radio 分组。

`groupValue` 设置子树中与之 [RawRadio.value] 相同的 radio 为选中状态。

当子树中 radio 的选中状态发生变化时，会调用 `onChanged`。

## 静态方法

### maybeOf

```dart
RadioGroupRegistry<T>? maybeOf(BuildContext context)
```

从给定 context 的上层获取 [RadioGroupRegistry]。

该操作会在该 context 上注册依赖，一旦 [RadioGroupRegistry] 发生变化，或其 [RadioGroupRegistry.groupValue] 发生变化，就会触发重建。

## 实例属性

### child

{@macro flutter.widgets.ProxyWidget.child}

### groupValue

该 radio 分组下当前选中的值。

该 radio 分组下 [RawRadio.value] 等于此值的 [RawRadio] 将被选中。

### onChanged

选中状态发生变化时调用。

当取消选中 [RawRadio.toggleable] 设为 true 的 [RawRadio] 时，该值可以为 null。
