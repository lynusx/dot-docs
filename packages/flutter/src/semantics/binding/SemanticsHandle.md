---
title: SemanticsHandle
slug: SemanticsHandle-class
---

指向框架生成的语义信息的引用。

只有在存在对语义信息感兴趣的客户端时，框架才会收集语义信息。这些客户端通过持有一个 [SemanticsHandle] 来表达自己的兴趣。当客户端不再需要语义信息时，必须在 [SemanticsHandle] 上调用 [dispose] 将其关闭。当所有已打开的 [SemanticsHandle] 都被释放后，框架会停止更新语义信息。

如需获取 [SemanticsHandle]，请调用 [SemanticsBinding.ensureSemantics]。

## 实例方法

### dispose

```dart
void dispose()
```

关闭该语义句柄。

当所有未关闭的 [SemanticsHandle] 对象都被关闭后，框架会停止生成语义信息。

