---
title: HeroFlightDirection
slug: HeroFlightDirection-enum
---

根据导航操作而定的 hero 飞行方向。

## 枚举值

### push

由路由 push 操作触发的飞行。

动画从 0 过渡到 1。

如果未提供自定义的 [HeroFlightShuttleBuilder]，飞行过程中显示的是最上层路由的 [Hero] 子组件。

### pop

由路由 pop 操作触发的飞行。

动画从 1 过渡到 0。

如果未提供自定义的 [HeroFlightShuttleBuilder]，飞行过程中显示的是最下层路由的 [Hero] 子组件。
