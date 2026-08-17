---
title: PlatformViewHitTestBehavior
slug: PlatformViewHitTestBehavior-enum
---

嵌入的平台视图在命中测试（hit test）期间的行为方式。

## 枚举值

### opaque

不透明目标可以被命中测试命中，这使它们既能在自身边界内接收事件，又能阻止视觉上位于其后方的目标接收事件。

### translucent

半透明目标既能在自身边界内接收事件，也允许视觉上位于其后方的目标接收事件。

### transparent

透明目标不会在自身边界内接收事件，并允许视觉上位于其后方的目标接收事件。
