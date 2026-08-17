---
title: RenderOffstage
slug: RenderOffstage-class
---

像子组件位于树中一样对其进行布局，但不绘制任何内容、不使子组件参与命中测试，也不占用父组件的任何空间。

## 构造函数

### new

```dart
RenderOffstage({bool offstage = true, RenderBox? child})
```

创建一个离屏渲染对象。

## 实例属性

### offstage

无设置器
子组件是否对树的其余部分隐藏。

如果为 true，会像子组件位于树中一样对其进行布局，但不绘制任何内容、不使子组件参与命中测试，也不占用父组件的任何空间。

如果为 false，子组件会正常纳入树中。
