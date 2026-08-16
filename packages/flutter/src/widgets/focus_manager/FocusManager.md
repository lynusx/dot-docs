---
title: FocusManager
slug: FocusManager-class
---

管理焦点树。

焦点树是一棵独立于组件树的、更稀疏的树，用于维护组件树中可获得焦点的组件之间的层级关系。

焦点管理器负责跟踪哪个 [FocusNode] 拥有主输入焦点（即 [primaryFocus]）、持有作为焦点树根节点的 [FocusScopeNode]（即 [rootScope]），以及当前的 [highlightMode] 是什么。它还负责把 [KeyEvent] 分发给焦点树中的各个节点。

单例的 [FocusManager] 实例由 [WidgetsBinding] 以 [WidgetsBinding.focusManager] 的形式持有，可以方便地通过静态访问器 [FocusManager.instance] 来访问。

要查找给定 [BuildContext] 对应的 [FocusNode]，请使用 [Focus.of]。要查找给定 [BuildContext] 对应的 [FocusScopeNode]，请使用 [FocusScope.of]。

如果希望在 [primaryFocus] 发生变化时得到通知，请使用 [addListener] 注册一个监听器。当不再需要接收这些事件时（例如对象即将被销毁时），必须使用 [removeListener] 注销，以避免内存泄漏。对于有状态组件，通常在 [State.dispose] 中移除监听器。

[highlightMode] 描述了应如何在界面中的组件上显示焦点高亮。[highlightMode] 的变化会通过 [addHighlightModeListener] 单独通知，并通过 [removeHighlightModeListener] 取消通知。当用户在鼠标和触摸界面之间切换时，高亮模式也会随之改变。

用于在组件树中管理焦点的组件有：

- [Focus]：一个在焦点树中管理 [FocusNode] 的组件，使焦点树能反映组件层级结构中的变化。
- [FocusScope]：一个在焦点树中管理 [FocusScopeNode] 的组件，用于创建一个新的作用域，把焦点限制在一组焦点节点内。
- [FocusTraversalGroup]：一个组件，把应按给定 [FocusTraversalPolicy] 所描述的顺序进行遍历的节点归为一组。

另请参阅：

- [FocusNode]：焦点树中可以获得焦点的一个节点。
- [FocusScopeNode]：焦点树中用于把子树归入分组、并把焦点限制在其中的节点。
- 全局访问器 [primaryFocus]：可在任何地方方便地访问当前焦点管理器的状态。

## 构造函数

### new

```dart
FocusManager()
```

创建一个管理焦点树的对象。

很少直接调用此构造函数。要访问 [FocusManager]，建议改用访问器 [FocusManager.instance]（它从 [WidgetsBinding] 单例中获取该实例）。

新构造出来的焦点管理器尚未注册管理焦点所需的事件处理器。要注册这些事件处理器，调用方必须调用 [registerGlobalHandlers]。相关注意事项请参阅该方法的文档。

## 静态属性

### instance

无设置方法
提供对 [WidgetsBinding] 实例中当前 [FocusManager] 单例的便捷访问。

## 实例属性

### highlightMode

无设置方法
表示焦点高亮当前所处的交互模式。

返回值取决于所使用的 [highlightStrategy]，并且（取决于 [highlightStrategy] 的值）可能还取决于用户最近一次使用的交互方式。

如果 [highlightMode] 返回 [FocusHighlightMode.touch]，组件除非涉及文本输入，否则不应绘制焦点高亮。

如果 [highlightMode] 返回 [FocusHighlightMode.traditional]，组件在获得焦点时都应绘制焦点高亮。

### highlightStrategy

无设置方法
设置用于确定 [highlightMode] 的策略。

如果设为 [FocusHighlightStrategy.automatic]，高亮模式会根据最近一次使用的交互方式而变化。例如，如果最近一次交互是触摸交互，那么 [highlightMode] 会返回 [FocusHighlightMode.touch]，焦点高亮只会出现在会调出软键盘的组件上。如果最近一次交互是非触摸交互（按下硬件键盘、点击鼠标等），那么 [highlightMode] 会返回 [FocusHighlightMode.traditional]，所有组件上都会出现焦点高亮。

如果设为 [FocusHighlightStrategy.alwaysTouch] 或 [FocusHighlightStrategy.alwaysTraditional]，那么无论最近一次界面交互的类型是什么，[highlightMode] 都会分别始终返回 [FocusHighlightMode.touch] 或 [FocusHighlightMode.traditional]。

[highlightMode] 的初始值取决于 [defaultTargetPlatform] 的值，以及 [RendererBinding.mouseTracker] 的 [MouseTracker.mouseIsConnected]，以此推测最初的交互方式最可能是哪一种。

默认值为 [FocusHighlightStrategy.automatic]。

### primaryFocus

无设置方法
当前拥有主焦点的节点。

### rootScope

焦点树中的根 [FocusScopeNode]。

此字段很少被直接使用。要查找给定 [FocusNode] 最近的 [FocusScopeNode]，请调用 [FocusNode.nearestScope]。

## 实例方法

### addEarlyKeyEventHandler

```dart
void addEarlyKeyEventHandler(OnKeyEventCallback handler)
```

{@template flutter.widgets.focus_manager.FocusManager.addEarlyKeyEventHandler}
把一个按键事件处理器添加到一组处理器中，该组处理器会在焦点树中任何按键事件处理器被调用之前被调用。

对于 [FocusManager] 收到的每一个按键事件，该组中的所有处理器都会被调用。如果其中任意一个处理器返回 [KeyEventResult.handled] 或 [KeyEventResult.skipRemainingHandlers]，那么焦点树中的处理器将不会被调用。

如果在现有回调正在被调用的过程中添加了新的处理器，这些新处理器要到下一次按键事件发生时才会被调用。

另请参阅：

- [removeEarlyKeyEventHandler]：移除通过此函数添加的处理器。
- [addLateKeyEventHandler]：一种类似的机制，用于添加在焦点树有机会处理事件之后才被调用的处理器。
  {@endtemplate}

### addHighlightModeListener

```dart
void addHighlightModeListener(
  ValueChanged<FocusHighlightMode> listener,
)
```

注册一个闭包，在 [FocusManager] 通知其监听器 [highlightMode] 的值已发生变化时调用。

### addLateKeyEventHandler

```dart
void addLateKeyEventHandler(OnKeyEventCallback handler)
```

{@template flutter.widgets.focus_manager.FocusManager.addLateKeyEventHandler}
把一个按键事件处理器添加到一组处理器中，如果焦点树中没有任何按键事件处理器处理该事件，就会调用这组处理器。

如果事件到达焦点树的根节点仍未被处理，那么该组中的所有处理器都会被调用。如果其中任意一个返回 [KeyEventResult.handled] 或 [KeyEventResult.skipRemainingHandlers]，事件向平台的传播就会被停止。

如果在现有回调正在被调用的过程中添加了新的处理器，这些新处理器要到下一次焦点树未处理某个按键事件时才会被调用。

另请参阅：

- [removeLateKeyEventHandler]：移除通过此函数添加的处理器。
- [addEarlyKeyEventHandler]：一种类似的机制，用于添加在焦点树有机会处理事件之前就被调用的处理器。
  {@endtemplate}

### applyFocusChangesIfNeeded

```dart
void applyFocusChangesIfNeeded()
```

应用所有待处理的焦点变化，并通知监听器焦点已发生变化。

不得在构建阶段调用此方法。此方法适合在需要在其他事情发生之前先解决待处理的焦点变化时，于帧后回调（post-frame callback）或微任务（microtask）中调用。

之所以不能在构建阶段调用，是因为并非所有监听器在构建过程中收到更新通知都是安全的。

通常此方法由 [FocusManager] 自动调用，但有时需要在执行某个动作之前确保没有待处理的焦点变化。例如，[MenuAnchor] 类用它来确保在选中某个菜单项、执行菜单回调之前，先前的焦点已经被恢复。

如果没有待处理的焦点变化，调用此方法是安全的。

### listenToApplicationLifecycleChangesIfSupported

```dart
void listenToApplicationLifecycleChangesIfSupported()
```

如果此 [FocusManager] 尚未激活应用生命周期监听器，且应用未运行在原生移动平台上，则使其能够监听应用生命周期的变化。

通常此 [FocusManager] 的应用生命周期监听器会在构造时设置好，但有时需要手动初始化——例如当 [FocusManager] 在构造时的 [defaultTargetPlatform] 中还没有相关的平台上下文时。这种情况可能出现在测试环境中：初始化自己 [FocusManager] 的 [BuildOwner]，在其初始化期间可能还没有准确的平台上下文。在这种情况下，测试框架需要在为给定测试设置好测试变体之后调用此方法，这样 [FocusManager] 才能在支持的情况下准确地监听应用生命周期的变化。

### registerGlobalHandlers

```dart
void registerGlobalHandlers()
```

注册管理焦点所需的全局输入事件处理器。

此方法会在 [HardwareKeyboard] 的共享实例上调用 [HardwareKeyboard.addHandler]，并向手势路由表中的全局条目添加一条路由。因此，应当只有一个 [FocusManager] 实例注册其全局处理器。

当不再需要此焦点管理器时，对其调用 [dispose] 会取消注册这些处理器。

### removeEarlyKeyEventHandler

```dart
void removeEarlyKeyEventHandler(OnKeyEventCallback handler)
```

{@template flutter.widgets.focus_manager.FocusManager.removeEarlyKeyEventHandler}
移除通过调用 [addEarlyKeyEventHandler] 添加的按键处理器。

如果在现有回调正在被调用的过程中移除了处理器，这些处理器会持续被调用，直到收到下一次按键事件为止。

另请参阅：

- [addEarlyKeyEventHandler]：添加被此函数移除的处理器。
  {@endtemplate}

### removeHighlightModeListener

```dart
void removeHighlightModeListener(
  ValueChanged<FocusHighlightMode> listener,
)
```

从 [FocusManager] 会通知的闭包列表中移除先前注册的闭包。

### removeLateKeyEventHandler

```dart
void removeLateKeyEventHandler(OnKeyEventCallback handler)
```

{@template flutter.widgets.focus_manager.FocusManager.removeLateKeyEventHandler}
移除通过调用 [addLateKeyEventHandler] 添加的按键处理器。

如果在现有回调正在被调用的过程中移除了处理器，这些处理器会持续被调用，直到收到下一次按键事件为止。

另请参阅：

- [addLateKeyEventHandler]：添加被此函数移除的处理器。
  {@endtemplate}
