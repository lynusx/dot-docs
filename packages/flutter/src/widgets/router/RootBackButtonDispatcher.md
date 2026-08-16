---
title: RootBackButtonDispatcher
slug: RootBackButtonDispatcher-class
---

根路由器（root router）的返回按钮分发器的默认实现。

此分发器会监听平台的弹出路由通知。当平台想要弹出当前路由时，此分发器会调用 [BackButtonDispatcher.invokeCallback] 方法来处理该请求。

## 构造函数

### new

```dart
RootBackButtonDispatcher()
```

创建一个根返回按钮分发器。
