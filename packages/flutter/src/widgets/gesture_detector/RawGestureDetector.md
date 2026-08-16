---
title: RawGestureDetector
slug: RawGestureDetector-class
---

根据给定的手势工厂检测手势的组件。

对于常见手势，请使用 [GestureDetector]。[RawGestureDetector] 主要在开发自定义手势识别器时才会用到。

配置手势识别器需要一个精心构造的映射表，具体说明见 [gestures]，也可参考下面的示例。

{@tool snippet}

这个示例展示了如何接入一个 [TapGestureRecognizer]。它假设该代码是在某个 [State] 对象内使用的，该对象有一个 `_last` 字段，随后会作为手势检测器的子组件显示出来。

```dart
RawGestureDetector(
  gestures: <Type, GestureRecognizerFactory>{
    TapGestureRecognizer: GestureRecognizerFactoryWithHandlers<TapGestureRecognizer>(
      () => TapGestureRecognizer(),
      (TapGestureRecognizer instance) {
        instance
          ..onTapDown = (TapDownDetails details) { setState(() { _last = 'down'; }); }
          ..onTapUp = (TapUpDetails details) { setState(() { _last = 'up'; }); }
          ..onTap = () { setState(() { _last = 'tap'; }); }
          ..onTapCancel = () { setState(() { _last = 'cancel'; }); };
      },
    ),
  },
  child: Container(width: 300.0, height: 300.0, color: Colors.yellow, child: Text(_last)),
)
```

{@end-tool}

另请参阅：

- [GestureDetector]，灵活性较低但更为简单的同类组件。
- [Listener]，用于报告原始指针事件的组件。
- [GestureRecognizer]，用于创建自定义手势识别器时需要继承的类。

## 构造函数

### new

```dart
const RawGestureDetector({
  Key? key,
  Widget? child,
  Map<Type, GestureRecognizerFactory> gestures =
      const <Type, GestureRecognizerFactory>{},
  HitTestBehavior? behavior,
  bool excludeFromSemantics = false,
  SemanticsGestureDelegate? semantics,
})
```

创建一个检测手势的组件。

手势检测器可以向组件树贡献语义信息，供辅助技术使用。这一行为可以通过 [semantics] 来配置，也可以通过 [excludeFromSemantics] 禁用。

## 实例属性

### behavior

决定命中测试时该手势检测器应表现出的行为。

若 [child] 不为空，默认值为 [HitTestBehavior.deferToChild]；若 child 为空，默认值为 [HitTestBehavior.translucent]。

### child

组件树中位于该组件下方的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### excludeFromSemantics

是否将这些手势排除在语义树之外。例如，用于显示工具提示的长按手势会被排除，因为工具提示本身已经直接包含在语义树中，若再加上一个用于显示它的手势会导致信息重复。

### gestures

该组件将尝试识别的手势。

这应当是一个映射表，键为 [GestureRecognizer] 的子类，值为使用同一类型特化的 [GestureRecognizerFactory] 子类。

该值可以在布局阶段通过 [RawGestureDetectorState.replaceGestureRecognizers] 延迟绑定。

### semantics

描述应添加到底层渲染对象 [RenderSemanticsGestureHandler] 上的语义标注。

若 [excludeFromSemantics] 为 true，该属性不起作用。

当 [semantics] 为 null 时，[RawGestureDetector] 会回退到一个默认委托，该委托会检查检测器是否拥有某些手势识别器，若存在则调用其回调：

- 在语义点击（semantic tap）期间，调用 [TapGestureRecognizer] 的 `onTapDown`、`onTapUp` 和 `onTap`。
- 在语义长按（semantic long press）期间，调用 [LongPressGestureRecognizer] 的 `onLongPressDown`、`onLongPressStart`、`onLongPress`、`onLongPressEnd` 和 `onLongPressUp`。
- 在语义水平拖动（semantic horizontal drag）期间，先调用 [HorizontalDragGestureRecognizer] 的 `onDown`、`onStart`、`onUpdate` 和 `onEnd`，再调用 [PanGestureRecognizer] 的 `onDown`、`onStart`、`onUpdate` 和 `onEnd`。
- 在语义垂直拖动（semantic vertical drag）期间，先调用 [VerticalDragGestureRecognizer] 的 `onDown`、`onStart`、`onUpdate` 和 `onEnd`，再调用 [PanGestureRecognizer] 的 `onDown`、`onStart`、`onUpdate` 和 `onEnd`。

{@tool snippet}
这个自定义手势检测器监听力度按压（force press），同时也允许语义长按触发相同的回调。

```dart
class ForcePressGestureDetectorWithSemantics extends StatelessWidget {
  const ForcePressGestureDetectorWithSemantics({
    super.key,
    required this.child,
    required this.onForcePress,
  });

  final Widget child;
  final VoidCallback onForcePress;

  @override
  Widget build(BuildContext context) {
    return RawGestureDetector(
      gestures: <Type, GestureRecognizerFactory>{
        ForcePressGestureRecognizer: GestureRecognizerFactoryWithHandlers<ForcePressGestureRecognizer>(
          () => ForcePressGestureRecognizer(debugOwner: this),
          (ForcePressGestureRecognizer instance) {
            instance.onStart = (_) => onForcePress();
          }
        ),
      },
      behavior: HitTestBehavior.opaque,
      semantics: _LongPressSemanticsDelegate(onForcePress),
      child: child,
    );
  }
}

class _LongPressSemanticsDelegate extends SemanticsGestureDelegate {
  _LongPressSemanticsDelegate(this.onLongPress);

  VoidCallback onLongPress;

  @override
  void assignSemantics(RenderSemanticsGestureHandler renderObject) {
    renderObject.onLongPress = onLongPress;
  }
}
```

{@end-tool}
