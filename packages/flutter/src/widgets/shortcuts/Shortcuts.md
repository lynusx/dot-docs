---
title: Shortcuts
slug: Shortcuts-class
---

一个为其后代创建到特定操作的键绑定的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=6ZcQmdoz9N8}

该组件建立了一个 [ShortcutManager]，供其后代在通过映射到某个 [Intent] 的键盘组合调用 [Action] 时使用。

它与 [CallbackShortcuts] 组件类似，但功能更强大。与 [CallbackShortcuts] 不同，该组件将键绑定与其实现分离开来。这种分离使得 [Shortcuts] 的键绑定能够根据当前聚焦的上下文自适应。例如，删除意图对应的期望操作可能是删除文本输入框中的一个字符，也可能是删除文件菜单中的一个文件。

详细说明参见文章 [Using Actions and Shortcuts](https://flutter.dev/to/actions-shortcuts)。

{@tool dartpad}
在这个示例中，我们将使用 [Shortcuts] 和 [Actions] 组件对计数器进行加减操作。当子组件获得键盘焦点，且用户按下 [Shortcuts] 中定义的按键时，与该按键对应的 [Intent] 所绑定的操作会被调用。

该示例还展示了如何使用 [CallbackAction]，从而避免创建新的 [Action] 子类。

** See code in examples/api/lib/widgets/shortcuts/shortcuts.0.dart **
{@end-tool}

{@tool dartpad}
下面这个示例稍微复杂一些，但也更灵活：它创建了一个自定义的 [Action] 子类，用于在获得键盘焦点的组件（一个 [Column]）内进行加减操作。当用户按下上、下方向键时，计数器会通过自定义操作对数据模型进行加减。

该示例还演示了如何向 [Intent] 传递参数以供 [Action] 使用，展示了操作既可以从自身的构造（如本例中的 `model`）获取数据，也可以从调用时传入的 intent（如本例中的增量 `amount`）获取数据。

** See code in examples/api/lib/widgets/shortcuts/shortcuts.1.dart **
{@end-tool}

另请参阅：

- [CallbackShortcuts]，一个更简单但灵活性较低的组件，用于定义调用回调的键绑定。
- [Intent]，用于描述待调用的用户操作的类。
- [Action]，用于定义某个用户操作调用方式的类。
- [CallbackAction]，用于根据回调创建操作的类。

## 构造函数

### new

```dart
const Shortcuts({
  Key? key,
  required Map<ShortcutActivator, Intent> shortcuts,
  required Widget child,
  String? debugLabel,
  bool includeSemantics = true,
})
```

创建一个 const [Shortcuts] 组件，它拥有快捷键映射表并创建自己的管理器。

使用该构造函数时，[manager] 将返回 null。

[child] 和 [shortcuts] 参数是必需的。

另请参阅：

- [Shortcuts.manager]，改用 [ShortcutManager] 来管理快捷键列表的构造函数。

### manager

```dart
const Shortcuts.manager({
  Key? key,
  required ShortcutManager? manager,
  required Widget child,
  String? debugLabel,
  bool includeSemantics = true,
})
```

创建一个 const [Shortcuts] 组件，使用给定的 [manager] 来管理快捷键映射表。

若使用该构造函数，[shortcuts] 将返回 [ShortcutManager.shortcuts] 的内容。

[child] 和 [manager] 参数是必需的。

## 实例属性

### child

该 [Shortcuts] 组件的子组件。

{@macro flutter.widgets.ProxyWidget.child}

### debugLabel

记录日志时为该节点打印的调试标签。

若设置了该标签，日志记录时会显示该标签而不是快捷键映射表。

这样可以简化诊断输出，避免庞大的默认快捷键映射表使其变得杂乱无章。

### includeSemantics

{@macro flutter.widgets.Focus.includeSemantics}

### manager

用于管理键组合与 [Action] 之间映射关系的 [ShortcutManager]。

若该组件是用 [Shortcuts.manager] 创建的，则 [ShortcutManager.shortcuts] 将作为快捷键的来源。若使用了无名构造函数，则该 manager 为 null，此时会使用默认构造的 [ShortcutManager]。

### shortcuts

无 setter
{@template flutter.widgets.shortcuts.shortcuts}
快捷键映射表，描述了由 [ShortcutActivator] 定义的按键序列与该按键序列被按下时所发出的 [Intent] 之间的对应关系。
{@endtemplate}
