---
title: ViewportNotificationMixin
slug: ViewportNotificationMixin-mixin
---

为 [Notification] 提供的 mixin，用于跟踪它已经冒泡经过了多少个 [RenderAbstractViewport]。

该 mixin 被 [ScrollNotification] 和 [OverscrollIndicatorNotification] 使用。

## 实例属性

### depth

无 setter
此通知已经冒泡经过的视口数量。

通常监听器只会响应 [depth] 为零的通知。

具体来说，这是此通知已经冒泡经过的、代表 [RenderAbstractViewport] render object 的 [Widget] 的数量。
