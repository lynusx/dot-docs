---
title: Spacer
slug: Spacer-class
---

Spacer 用于创建一个可调节的空白间隔组件，可用来调整 [Flex] 容器（如 [Row] 或 [Column]）中各组件之间的间距。

[Spacer] 组件会占据所有可用空间，因此，如果在包含 [Spacer] 的 flex 容器上将 [Flex.mainAxisAlignment] 设置为 [MainAxisAlignment.spaceAround]、[MainAxisAlignment.spaceBetween] 或 [MainAxisAlignment.spaceEvenly]，将不会产生任何可见效果：[Spacer] 已经占用了全部额外空间，因此没有剩余空间可供重新分配。

{@tool snippet}

```dart
const Row(
  children: <Widget>[
    Text('Begin'),
    Spacer(), // Defaults to a flex of one.
    Text('Middle'),
    // Gives twice the space between Middle and End than Begin and Middle.
    Spacer(flex: 2),
    Text('End'),
  ],
)
```

{@end-tool}

{@youtube 560 315 https://www.youtube.com/watch?v=7FJgd7QN1zI}

另请参阅：

- [Row] 和 [Column]，它们是最常使用 Spacer 的容器。
- [SizedBox]，用于创建一个具有特定尺寸并可包含可选子项的盒子。

## 构造函数

### new

```dart
const Spacer({Key? key, int flex = 1})
```

创建一个用于插入 [Flexible] 组件的弹性空间。

[flex] 参数不能为 null 或小于一。

## 实例属性

### flex

用于确定占用多少空间的 flex 系数。

在放置完不可伸缩的子项之后，[Spacer] 在主轴上可占用的空间量由剩余空间按照各可伸缩子项的 flex 系数比例分配决定。

默认值为一。
