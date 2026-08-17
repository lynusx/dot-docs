---
title: HitTestRequest
slug: HitTestRequest-class
---

一个在特定位置评估某个 view 内容的请求。

另请参阅：

- [PlatformDispatcher.onHitTest]，平台为在特定位置对某个 view 进行命中测试而调用的回调。
- [HitTestResponse]，一次命中测试请求的结果。

## 构造函数

### new

```dart
const HitTestRequest({required FlutterView view, required Offset offset})
```

创建一个命中测试请求。

## 实例属性

### offset

应在 [view] 中进行命中测试的位置。

### view

应进行命中测试的 view。
