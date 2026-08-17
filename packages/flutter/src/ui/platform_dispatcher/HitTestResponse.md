---
title: HitTestResponse
slug: HitTestResponse-class
---

在特定位置对某个 view 进行命中测试的结果。

另请参阅：

- [PlatformDispatcher.onHitTest]，平台为在特定位置对某个 view 进行命中测试而调用的回调。
- [HitTestRequest]，在特定位置对某个 view 进行命中测试的请求。

## 构造函数

### new

```dart
const HitTestResponse({required bool hasPlatformView})
```

创建一个命中测试响应。

## 静态属性

### empty

一个不包含任何命中条目的响应。

## 实例属性

### hasPlatformView

该命中测试结果是否包含一个平台视图。

另请参阅：

- [NativeHitTestTarget]，Flutter 框架中表示一个由平台视图支持的命中测试目标的 mixin。
