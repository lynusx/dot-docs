---
title: Capability
slug: Capability-class
---

一个不可伪造的对象，经其他 `Isolate` 传递后返回时仍与原对象相等。

将一个 capability 对象发送到另一个 `Isolate`，再取回时，得到的对象会与原始对象相等。除此之外没有其他方式能创建与某个 capability 对象相等的对象。

capability 可用作访问守卫。一个 `Isolate` 可以接收来自其他 `Isolate` 的操作请求，但只有当请求携带正确的 capability 对象时才允许执行。这样便可以向多个客户端暴露同一接口，同时将部分操作限制为仅供已获得对应 capability 的客户端使用。

capability 也可以在单个 `Isolate` 内部使用，但相比直接用 `Object()` 创建一个唯一对象并无优势，而且对同一 `Isolate` 内运行的其他代码也起不到真正的安全防护作用。

## 构造函数

### new

```dart
Capability()
```

创建一个新的不可伪造的 capability 对象。
