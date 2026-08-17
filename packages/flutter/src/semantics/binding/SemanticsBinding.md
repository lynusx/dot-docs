---
title: SemanticsBinding
slug: SemanticsBinding-mixin
---

语义层与 Flutter 引擎之间的桥梁。

## 静态属性

### instance

no setter
当前的 [SemanticsBinding]（如果已创建）。

提供对此 mixin 所暴露功能的访问。在使用此 getter 之前，必须先初始化该绑定，通常通过调用 [runApp] 或 [WidgetsFlutterBinding.ensureInitialized] 来完成。

## 实例属性

### accessibilityFeatures

no setter
当前生效的 [ui.AccessibilityFeatures] 集合。

该值在绑定首次初始化时被设置，并在任何标志发生变化时更新。

如需监听无障碍特性的变化，请创建一个 [WidgetsBindingObserver] 并监听 [WidgetsBindingObserver.didChangeAccessibilityFeatures]。

### debugOutstandingSemanticsHandles

no setter
已注册以监听语义的客户端数量。

每次调用 [ensureSemantics] 时该数值会增加，每次调用 [SemanticsHandle.dispose] 时该数值会减少。

### disableAnimations

no setter
平台请求禁用或简化动画。

可通过设置 [debugSemanticsDisableAnimations] 在测试或调试时覆盖此设置。

### semanticsEnabled

no setter
是否必须收集语义信息。

如果平台已请求生成语义信息，或者已调用过 [ensureSemantics]，则返回 true。

如需在此值发生变化时收到通知，请通过 [addSemanticsEnabledListener] 注册一个监听器。

## 实例方法

### addSemanticsActionListener

```dart
void addSemanticsActionListener(
  ValueSetter<ui.SemanticsActionEvent> listener,
)
```

添加一个监听器，每当收到 [ui.SemanticsActionEvent] 时都会调用它。

这些监听器会在 [performSemanticsAction] 被调用之前调用。

如需移除该监听器，请调用 [removeSemanticsActionListener]。

### addSemanticsEnabledListener

```dart
void addSemanticsEnabledListener(VoidCallback listener)
```

添加一个 `listener`，在 [semanticsEnabled] 发生变化时调用。

另请参阅：

- [removeSemanticsEnabledListener]，用于再次移除该监听器。
- [ValueNotifier.addListener]，其中记录了监听器的调用方式和时机。

### createSemanticsUpdateBuilder

```dart
ui.SemanticsUpdateBuilder createSemanticsUpdateBuilder()
```

创建一个空的语义更新构建器。

调用方负责填充语义节点更新内容。

[SemanticsOwner] 使用此方法为其所有语义更新创建构建器。

### ensureSemantics

```dart
SemanticsHandle ensureSemantics()
```

创建一个新的 [SemanticsHandle]，并请求收集语义信息。

只有在存在对语义信息感兴趣的客户端时，才会收集语义信息。这些客户端通过持有一个 [SemanticsHandle] 来表达自己的兴趣。

客户端可以通过调用 [SemanticsHandle.dispose] 来关闭其 [SemanticsHandle]。一旦所有未关闭的 [SemanticsHandle] 对象都被关闭，就不再收集语义信息。

### getRectOfSemanticsNodeInViewCoordinates

```dart
ui.Rect? getRectOfSemanticsNodeInViewCoordinates(
  int viewId,
  int nodeId,
)
```

返回给定 [viewId] 所对应视图中，具有给定 [nodeId] 的语义节点的全局矩形。

该矩形位于该视图渲染树的全局坐标空间中，单位为逻辑像素。这对于需要响应语义操作、并需要获取接收该操作的语义节点在屏幕上的位置的组件很有用。

如果该视图未知、该视图没有语义所有者，或找不到该节点，则会在非发布版本中触发断言，并返回 null。调用方应仅在响应语义操作时调用此方法，在这种情况下，上述三项查找预期都会成功。

### handleAccessibilityFeaturesChanged

```dart
void handleAccessibilityFeaturesChanged()
```

在平台无障碍特性发生变化时调用。

参见 [dart:ui.PlatformDispatcher.onAccessibilityFeaturesChanged]。

### performSemanticsAction

```dart
void performSemanticsAction(ui.SemanticsActionEvent action)
```

每当平台请求对某个 [SemanticsNode] 执行操作时调用。

当用户通过无障碍服务（例如 TalkBack 和 VoiceOver）与应用交互，并对已获得焦点的节点发起操作时，会触发此回调。

混入 [SemanticsBinding] 的绑定必须实现此方法，并对 [ui.SemanticsActionEvent.nodeId] 指定的 [SemanticsNode] 执行给定的 `action`。

参见 [dart:ui.PlatformDispatcher.onSemanticsActionEvent]。

### removeSemanticsActionListener

```dart
void removeSemanticsActionListener(
  ValueSetter<ui.SemanticsActionEvent> listener,
)
```

移除先前通过 [addSemanticsActionListener] 添加的监听器。

### removeSemanticsEnabledListener

```dart
void removeSemanticsEnabledListener(VoidCallback listener)
```

移除通过 [addSemanticsEnabledListener] 添加的 `listener`。

另请参阅：

- [ValueNotifier.removeListener]，其中记录了监听器的移除方式。
