---
title: SemanticsGestureDelegate
slug: SemanticsGestureDelegate-class
---

描述 [RawGestureDetector] 应向渲染对象 [RenderSemanticsGestureHandler] 添加哪些语义标注的基类。

它用于让自定义 [GestureDetector] 也能添加语义标注。

## 构造函数

### new

```dart
const SemanticsGestureDelegate()
```

创建一个手势语义委托。

## 实例方法

### assignSemantics

```dart
void assignSemantics(RenderSemanticsGestureHandler renderObject)
```

将语义标注赋给该手势检测器的 [RenderSemanticsGestureHandler] 渲染对象。

该方法会在组件被创建、更新时调用，也会在 [RawGestureDetectorState.replaceGestureRecognizers] 期间调用。
