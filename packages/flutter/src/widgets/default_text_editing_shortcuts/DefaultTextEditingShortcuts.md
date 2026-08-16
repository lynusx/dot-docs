---
title: DefaultTextEditingShortcuts
slug: DefaultTextEditingShortcuts-class
---

一个提供默认文本编辑行为快捷键的组件。

可以通过在组件树中比此组件更低的位置放置一个 [Shortcuts] 组件来覆盖此默认行为。关于将 [Intent] 重新映射到自定义 [Action] 的示例，参见 [Action] 类。

[Shortcuts] 组件的优先级通常高于系统按键绑定。如果你想覆盖的快捷键同时也被系统占用，请谨慎处理。例如，覆盖 [LogicalKeyboardKey.backspace] 可能导致 CJK 输入法在 iOS 上组字过程中按下退格键时丢弃比预期更多的文本。

{@macro flutter.widgets.editableText.shortcutsAndTextInput}

{@tool snippet}

此示例展示了如何使用一个额外的 [Shortcuts] 组件来覆盖部分默认的文本编辑键盘快捷键，使其具有新的行为。按下 alt + 上/下方向键将改变当前获得焦点的组件，而不是移动光标。

```dart
@override
Widget build(BuildContext context) {
  // If using WidgetsApp or its descendants MaterialApp or CupertinoApp,
  // then DefaultTextEditingShortcuts is already being inserted into the
  // widget tree.
  return const DefaultTextEditingShortcuts(
    child: Center(
      child: Shortcuts(
        shortcuts: <ShortcutActivator, Intent>{
          SingleActivator(LogicalKeyboardKey.arrowDown, alt: true): NextFocusIntent(),
          SingleActivator(LogicalKeyboardKey.arrowUp, alt: true): PreviousFocusIntent(),
        },
        child: Column(
          children: <Widget>[
            TextField(
              decoration: InputDecoration(
                hintText: 'alt + down moves to the next field.',
              ),
            ),
            TextField(
              decoration: InputDecoration(
                hintText: 'And alt + up moves to the previous.',
              ),
            ),
          ],
        ),
      ),
    ),
  );
}
```

{@end-tool}

{@tool snippet}

此示例展示了如何使用一个额外的 [Shortcuts] 组件来覆盖默认的文本编辑快捷键，使其具有由自定义 Intent 和 Action 定义的完全自定义行为。在此示例中，上/下方向键用于递增/递减一个计数器，而不是移动光标。

```dart
class IncrementCounterIntent extends Intent {}
class DecrementCounterIntent extends Intent {}

class MyWidget extends StatefulWidget {
  const MyWidget({ super.key });

  @override
  MyWidgetState createState() => MyWidgetState();
}

class MyWidgetState extends State<MyWidget> {

  int _counter = 0;

  @override
  Widget build(BuildContext context) {
    // If using WidgetsApp or its descendants MaterialApp or CupertinoApp,
    // then DefaultTextEditingShortcuts is already being inserted into the
    // widget tree.
    return DefaultTextEditingShortcuts(
      child: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text(
              'You have pushed the button this many times:',
            ),
            Text(
              '$_counter',
              style: Theme.of(context).textTheme.headlineMedium,
            ),
            Shortcuts(
              shortcuts: <ShortcutActivator, Intent>{
                const SingleActivator(LogicalKeyboardKey.arrowUp): IncrementCounterIntent(),
                const SingleActivator(LogicalKeyboardKey.arrowDown): DecrementCounterIntent(),
              },
              child: Actions(
                actions: <Type, Action<Intent>>{
                  IncrementCounterIntent: CallbackAction<IncrementCounterIntent>(
                    onInvoke: (IncrementCounterIntent intent) {
                      setState(() {
                        _counter++;
                      });
                      return null;
                    },
                  ),
                  DecrementCounterIntent: CallbackAction<DecrementCounterIntent>(
                    onInvoke: (DecrementCounterIntent intent) {
                      setState(() {
                        _counter--;
                      });
                      return null;
                    },
                  ),
                },
                child: const TextField(
                  maxLines: 2,
                  decoration: InputDecoration(
                    hintText: 'Up/down increment/decrement here.',
                  ),
                ),
              ),
            ),
            const TextField(
              maxLines: 2,
              decoration: InputDecoration(
                hintText: 'Up/down behave normally here.',
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

{@end-tool}

另请参阅：

- [WidgetsApp]，它会创建一个 DefaultTextEditingShortcuts。

## 构造函数

### new

```dart
const DefaultTextEditingShortcuts({Key? key, required Widget child})
```

创建一个 [DefaultTextEditingShortcuts] 组件，用于在当前平台上提供默认的文本编辑快捷键。

## 实例属性

### child

{@macro flutter.widgets.ProxyWidget.child}
