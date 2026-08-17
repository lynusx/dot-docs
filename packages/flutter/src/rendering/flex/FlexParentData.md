---
title: FlexParentData
slug: FlexParentData-class
---

供 [RenderFlex] 使用的父数据。

## 实例属性

### fit

可伸缩子组件如何嵌入可用空间。

如果 [flex] 非零，[fit] 决定该子组件是否填满父组件在布局时提供的空间。如果 fit 为 [FlexFit.tight]，子组件必须填满可用空间。如果 fit 为 [FlexFit.loose]，子组件最大可以达到可用空间的大小（但也可以更小）。

### flex

此子组件使用的弹性系数（flex factor）。

如果为 null 或零，该子组件不具备伸缩性，由其自行决定尺寸。如果非零，该子组件在主轴上可占用的空间量，由所有可伸缩子组件的弹性系数按比例划分（在放置完不可伸缩子组件之后的）剩余空间来决定。
