---
title: AppExitResponse
slug: AppExitResponse-enum
---

The possible responses to a request to exit the application.

The request is typically responded to by creating an [AppLifecycleListener] and supplying an [AppLifecycleListener.onExitRequested] callback, or by overriding [WidgetsBindingObserver.didRequestAppExit].

## 枚举值

### exit
Exiting the application can proceed.

### cancel
Cancel the exit: do not exit the application.

