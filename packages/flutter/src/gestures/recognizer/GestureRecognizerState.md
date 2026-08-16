---
title: GestureRecognizerState
slug: GestureRecognizerState-enum
---

[PrimaryPointerGestureRecognizer] 可能处于的各种状态。

当识别器开始跟踪一个主指针时，会从 [ready] 前进到 [possible]。之后走向哪个状态，取决于该指针对应的手势如何被裁决：

- 如果主指针因手势赢得竞技场而被裁决，只要识别器还在继续跟踪某个指针，就会一直停留在 [possible] 状态。
- 如果主指针因手势被拒绝、输掉竞技场而被裁决，识别器的状态会前进到 [defunct]。

一旦识别器停止跟踪所有剩余的指针，识别器就会回到 [ready] 状态。

## 枚举值

### ready

识别器已就绪，可以开始识别手势。

### possible

到目前为止观察到的指针事件序列，与识别器正尝试识别的手势相符，但该手势尚未被明确接受。

### defunct

在识别器回到 [ready] 状态之前（通常发生在识别器正在跟踪的所有指针都从屏幕上移除时），后续的指针事件都无法使此识别器识别出该手势。
