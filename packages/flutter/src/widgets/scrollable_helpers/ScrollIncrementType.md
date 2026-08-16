---
title: ScrollIncrementType
slug: ScrollIncrementType-enum
---

描述 [ScrollAction] 对 [Scrollable] 执行滚动增量的类型。

该类型用于配置一个 [ScrollIncrementDetails] 对象，以传给 [Scrollable] 上的 [ScrollIncrementCalculator] 函数。

{@template flutter.widgets.ScrollIncrementType.intent}
这表示的是滚动的*意图*，不一定是具体的大小。并非所有可滚动区域都有"行"或"页"的概念，但它们都可以响应引发滚动的不同标准按键绑定，这些按键绑定对应的是人们用来表示"按行"滚动（例如 control-向下箭头键）或"按页"滚动（例如 pageDown 键）的按键。建议至少要让滚动的相对幅度符合预期。
{@endtemplate}

## 枚举值

### line

表示当用户请求按"行"滚动时，[ScrollIncrementCalculator] 应返回其应移动的滚动距离。

"行"滚动的距离指的是触发"按行向下/向上滚动"按键绑定时应该发生的行为。具体对某个可滚动组件而言这意味着什么，由 [ScrollIncrementCalculator] 函数决定。

### page

表示当用户请求按"页"滚动时，[ScrollIncrementCalculator] 应返回其应移动的滚动距离。

"页"滚动的距离指的是触发"按页向下/向上滚动"按键绑定时应该发生的行为。具体对某个可滚动组件而言这意味着什么，由 [ScrollIncrementCalculator] 函数决定。
