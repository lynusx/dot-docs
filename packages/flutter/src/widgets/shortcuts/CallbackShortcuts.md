---
title: CallbackShortcuts
slug: CallbackShortcuts-class
---

一个将键组合绑定到特定回调的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=VcQQ1ns_qNY}

它与 [Shortcuts] 组件类似，但更为简单，因为它不需要 [Intent] 和 [Actions] 组件，而是接受一个从 [ShortcutActivator] 到 [VoidCallback] 的映射。

与 [Shortcuts] 不同，该组件不会将键绑定与其实现分离。这种分离使得 [Shortcuts] 的键绑定能够根据当前聚焦的上下文自适应。例如，删除意图对应的期望操作可能是删除文本输入框中的一个字符，也可能是删除文件菜单中的一个文件。

{@tool dartpad}
本示例使用 [CallbackShortcuts] 组件，在按下上/下方向键时对计数器进行加减操作。

** See code in examples/api/lib/widgets/shortcuts/callback_shortcuts.0.dart **
{@end-tool}

[Shortcuts] 和 [CallbackShortcuts] 可以在同一个应用中同时使用。与任何按键处理组件一样，如果该组件处理了某个按键事件，那么焦点链中位于其上方的组件将不会收到该事件。这意味着，如果该组件处理了某个按键，那么祖先级的 [Shortcuts] 组件（或其他任何按键处理组件）将不会收到该按键事件。同样，如果该组件的某个后代处理了该按键，则该按键事件也不会传递到该组件进行处理。

详细说明参见文章 [Using Actions and Shortcuts](https://flutter.dev/to/actions-shortcuts)。

另请参阅：

- [Shortcuts]，一个用于定义键绑定的功能更强大的组件。
- [Focus]，一个用于定义哪些组件可以获得键盘焦点的组件。

## 构造函数

### new

```dart
const CallbackShortcuts({
  Key? key,
  required Map<ShortcutActivator, VoidCallback> bindings,
  required Widget child,
})
```

创建一个 const [CallbackShortcuts] 组件。

## 实例属性

### bindings

一个从键组合到回调的映射，用于定义快捷键绑定。

若该组件的某个后代获得了焦点且按下了某个键，系统会询问该映射中的各个 activator 是否接受该按键事件。若接受，则调用相应的回调，并终止该按键事件的传播。若没有任何 activator 接受该按键事件，则该事件会继续沿焦点链向上传播。

若有多个 activator 都接受该按键事件，则与这些 activator 关联的所有回调都会被调用。

可用于此处定义键组合的 [ShortcutActivator] 子类示例包括 [SingleActivator]、[CharacterActivator] 和 [LogicalKeySet]。

### child

该组件在树中的下级子组件。

{@macro flutter.widgets.ProxyWidget.child}
