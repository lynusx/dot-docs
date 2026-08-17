---
title: OverflowBoxFit
slug: OverflowBoxFit-enum
---

在没有溢出的情况下，[OverflowBox] 应占用多少空间。

## 枚举值

### max

该组件会将自身尺寸调整为父级所允许的最大尺寸。

### deferToChild

该组件会跟随其子组件的尺寸。

更具体地说，该渲染对象会在父级约束范围内将自身尺寸调整为与其子组件的尺寸相匹配；如果未设置子组件，则将自身尺寸调整为父级所允许的最小尺寸。
