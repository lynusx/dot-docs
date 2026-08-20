---
title: scheduleMicrotask
slug: scheduleMicrotask-function
---

```dart
void scheduleMicrotask(void Function() callback)
```

异步运行一个函数。

通过此函数注册的回调始终按顺序执行，并且保证在其他异步事件（例如 [Timer] 事件或 DOM 事件）之前运行。

**警告：** 通过此方法注册异步回调有可能导致 DOM 被"饿死"（无法得到执行机会）。例如，以下程序会不断运行回调，导致 Timer 回调永远得不到执行的机会：

```dart
main() {
  Timer.run(() { print("executed"); });  // 永远不会被执行。
  foo() {
    scheduleMicrotask(foo);  // 将 [foo] 安排在其他事件之前执行。
  }
  foo();
}
```

## 其他资源

- [The Event Loop and Dart](https://dart.dev/articles/event-loop/)：了解 Dart 如何处理事件队列（event queue）和微任务队列（microtask queue），以便你能写出更好的异步代码，减少意外情况。
