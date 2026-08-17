---
title: SystemChannels
slug: SystemChannels-class
---

Flutter 系统使用的平台通道（platform channels）。

## 静态属性

### accessibility

用于无障碍事件的 [BasicMessageChannel]。

另请参阅：

- [SemanticsEvent] 及其子类，其中列出了可通过此通道发送的有效无障碍事件。
- [SemanticsNode.sendEvent]，使用此通道派发事件。

### backGesture

用于处理预测性返回手势（predictive back gesture）的 [MethodChannel]。

目前此功能仅在 Android U 及以上版本可用。

此通道未定义任何出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）。

此通道定义了以下入站方法（使用 [MethodChannel.setMethodCallHandler] 注册）：

- `startBackGesture`：用户已开始一次预测性返回手势。
- `updateBackGestureProgress`：用户已继续拖动该预测性返回手势。
- `commitBackGesture`：用户已完成一次预测性返回手势，表示当前路由应该被弹出。
- `cancelBackGesture`：用户已取消一次预测性返回手势，表示不应发生任何导航。

### contextMenu

用于在 Web 平台上配置浏览器右键菜单（context menu）的 [MethodChannel]。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `enableContextMenu`：启用浏览器的右键菜单。Flutter 应用启动时，浏览器的右键菜单默认已经启用。
- `disableContextMenu`：禁用浏览器的右键菜单。

### deferredComponent

用于安装和管理延迟组件（deferred component）的 [MethodChannel]。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `installDeferredComponent`：请求下载并安装由给定的 loadingUnitId 或 componentName 标识的延迟组件。提供 loadingUnitId 且 componentName 为 null 时，会安装包含所需加载单元的组件。如果提供了 componentName，则会安装该 componentName 对应的延迟组件。此方法返回一个 future，该 future 在该功能完全安装并可以使用之前不会完成。发生错误时，该 future 会以错误状态完成。对延迟导入的库调用 `loadLibrary()`，等价于以某个 loadingUnitId 和 null componentName 调用此方法。
- `uninstallDeferredComponent`：请求卸载由给定的 loadingUnitId 或 componentName 标识的延迟组件。由于卸载通常需要大量的磁盘 I/O，此方法只是表明卸载意图。实际的卸载操作（例如移除资源和文件）可能会在稍后进行。但是，一旦发出卸载请求，在再次调用 `installDeferredComponent` 或 `loadLibrary` 之前，就不应再使用该延迟组件。

### keyEvent

用于键盘事件的 JSON [BasicMessageChannel]。

此通道上收到的每条入站消息（使用 [BasicMessageChannel.setMessageHandler] 注册）都由一个 [Map] 构成，其中包含特定于平台的数据，以及一个 `type` 字段，取值为 `keydown` 或 `keyup`。

在 Android 上，可用字段由 [RawKeyEventDataAndroid] 的属性描述。

在 Fuchsia 上，可用字段由 [RawKeyEventDataFuchsia] 的属性描述。

目前其他平台上不会发送任何消息。

另请参阅：

- [RawKeyboard]，使用此通道来暴露按键数据。
- [RawKeyEvent.fromMessage]，可以将此数据解码为上述提到的 [RawKeyEvent] 子类。

### keyboard

用于从引擎获取当前按下的键盘按键的 [MethodChannel]。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `getKeyboardState`：从引擎获取当前按下的键盘按键。键盘状态以 `Map<int, int>?` 的形式发送，其中每个条目代表一个被按下的键盘按键。条目的键是物理按键 ID，条目的值是逻辑按键 ID。

框架和引擎都会各自维护一份当前按下按键的状态。在启动和重启相关的一些边界情况下，框架需要重新同步其键盘状态。

另请参阅：

- [HardwareKeyboard.syncKeyboardState]，使用此通道同步 `HardwareKeyboard` 的按下状态。

### lifecycle

用于生命周期事件的字符串 [BasicMessageChannel]。

有效的消息是 [AppLifecycleState] 枚举各取值的字符串表示形式。可以使用 [BasicMessageChannel.setMessageHandler] 注册处理器。

另请参阅：

- [WidgetsBindingObserver.didChangeAppLifecycleState]，每当此通道收到消息时都会触发。

### localization

用于本地化的 JSON [MethodChannel]。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `Localization.getStringResource`：获取特定区域设置下的原生字符串资源。参数是一个 [Map]，包含两个键：`key` 给出定义该资源所用的 [String]，可选的 `locale` 是一个 [String]，包含所请求区域设置的 BCP47 区域标识符（参见 [Locale.toLanguageTag]）。未指定 `locale` 时，会改用当前系统区域设置。

### menu

用于平台菜单规格定义和控制的 [MethodChannel]。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `Menu.setMenus`：发送平台菜单的配置，包括每个菜单项的标签、启用/禁用信息，以及唯一的整数标识符。该配置以一个 `Map<String, Object?>` 的形式发送，其中编码了窗口 “0” 中的顶层菜单项列表，每个菜单项都拥有一个包含所需数据的、由 `Map<String, Object?>` 构成的层级结构，通过 [StandardMessageCodec] 发送。该配置通常是从一组 [PlatformMenuItem] 生成的，最终形式类似如下示例：

```dart
Map<String, Object?> menu = <String, Object?>{
  '0': <Map<String, Object?>>[
    <String, Object?>{
      'id': 1,
      'label': 'First Menu Label',
      'enabled': true,
      'children': <Map<String, Object?>>[
        <String, Object?>{
          'id': 2,
          'label': 'Sub Menu Label',
          'enabled': true,
        },
      ],
    },
  ],
};
```

此通道定义了以下入站方法（使用 [MethodChannel.setMethodCallHandler] 注册）：

- `Menu.selectedCallback`：当某个菜单项被选中时调用，并附带该被选中菜单项的唯一 ID。

- `Menu.opened`：当某个子菜单被打开时调用，并附带该子菜单的唯一 ID。

- `Menu.closed`：当某个子菜单被关闭时调用，并附带该子菜单的唯一 ID。

另请参阅：

- [DefaultPlatformMenuDelegate]，使用此通道。

### mouseCursor

用于配置鼠标指针样式的 [MethodChannel]。

此通道定义的所有出站方法都使用 `Map<String, Object?>` 来容纳多个参数，包括以下方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `activateSystemCursor`：请求将某个指针设备的光标设置为某个系统光标。参数为整数 `device` 和字符串 `kind`。

### navigation

用于导航的 JSON [MethodChannel]。

此通道定义了以下入站方法（使用 [MethodChannel.setMethodCallHandler] 注册）：

- `popRoute`，当系统希望移除当前路由时调用（例如用户点击了系统级返回按钮）。

- `pushRoute`，当操作系统指示应用打开某个特定页面时调用，附带一个字符串参数。

- `pushRouteInformation`，当操作系统指示应用打开某个特定页面时调用，附带一个映射，其中包含一个位置字符串和一个状态对象。这些参数分别以 `location` 和 `state` 为键存储在该映射中。

以下方法用于相反方向的数据流：由框架将路由变化通知给引擎。

- `selectSingleEntryHistory`，启用单条历史记录模式。

- `selectMultiEntryHistory`，启用多条历史记录模式。

- `routeInformationUpdated`，当应用导航到新位置时调用，接受两个参数：`location`（一个 URL）和 `state`（一个对象）。

- `routeUpdated`，一个已废弃的 API，可以在与 `routeInformationUpdated` 相同的场合下调用，但其参数为 `routeName`（一个 URL）和 `previousRouteName`（会被忽略）。

这些 API 由 [SystemNavigator] 类暴露。

另请参阅：

- [WidgetsBindingObserver.didPopRoute] 和 [WidgetsBindingObserver.didPushRoute]，暴露此通道的方法。
- [Navigator]，管理从一个页面到另一个页面的过渡。[Navigator.push]、[Navigator.pushReplacement]、[Navigator.pop] 和 [Navigator.replace] 利用此通道的方法，将路由变化信息从框架发送到引擎。

### platform

用于调用各种平台方法的 JSON [MethodChannel]。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `Clipboard.setData`：将参数（必须是一个 [Map]）中 `text` 条目的数据放到系统剪贴板上。参见 [Clipboard.setData]。

- `Clipboard.getData`：从系统剪贴板返回具有参数（一个 [String]）中指定格式的数据。目前唯一支持的格式是 `text/plain`（[Clipboard.kTextPlain]）。结果是一个只有单个键 `text` 的 [Map]。参见 [Clipboard.getData]。

- `HapticFeedback.vibrate`：触发系统默认的触感反馈。参见 [HapticFeedback.vibrate]。

- `SystemSound.play`：触发系统音效。参数必须是描述所需效果的 [String]；目前仅支持 `click`。参见 [SystemSound.play]。

- `SystemChrome.setPreferredOrientations`：将期望的显示方向告知操作系统。参数是一个 [List]，其中的值是 [DeviceOrientation] 枚举各取值的字符串表示形式。参见 [SystemChrome.setPreferredOrientations]。

- `SystemChrome.setApplicationSwitcherDescription`：将期望用于在任何系统级应用列表（例如应用切换器）中描述该应用的标签和颜色告知操作系统。参数是一个 [Map]，包含两个键：`label` 给出一个 [String] 描述，`primaryColor` 给出一个 32 位整数值（低 8 位是蓝色通道，接下来 8 位是绿色通道，再接下来 8 位是红色通道，高 8 位置位，就像不透明颜色的 [Color.value] 一样）。`primaryColor` 也可以为 0，表示使用系统默认值。参见 [SystemChrome.setApplicationSwitcherDescription]。

- `SystemChrome.setEnabledSystemUIOverlays`：指定应用运行时应可见的系统覆盖层（system overlay）集合。参数是一个 [List]，其中的值是 [SystemUiOverlay] 枚举各取值的字符串表示形式。参见 [SystemChrome.setEnabledSystemUIMode]。只有在使用 [SystemUiMode.manual] 时，才能单独配置各个 [SystemUiOverlay]。

- `SystemChrome.setEnabledSystemUIMode`：为应用指定 [SystemUiMode]。使用 [SystemUiMode.manual] 时，可选参数 `overlays` 是一个 [List]，其中的值是 [SystemUiOverlay] 枚举各取值的字符串表示形式。参见 [SystemChrome.setEnabledSystemUIMode]。

- `SystemChrome.setSystemUIOverlayStyle`：指定系统覆盖层（例如 Android 或 iOS 上的状态栏）应为 `light` 还是 `dark`。参数是这两个字符串之一。参见 [SystemChrome.setSystemUIOverlayStyle]。

- `SystemNavigator.pop`：通知操作系统关闭应用，或执行最接近的等效操作。参见 [SystemNavigator.pop]。

- `System.exitApplication`：通知引擎向应用发送一个请求，请求应用退出（使用下方的 `System.requestAppExit`），如果该请求未被取消，则使用平台 UI 工具包的终止 API 终止应用。

此通道定义了以下入站方法（使用 [MethodChannel.setMethodCallHandler] 注册）：

- `SystemChrome.systemUIChange`：用户已更改系统覆盖层的可见性。这在通过 [SystemChrome.setEnabledSystemUIMode] 使用 [SystemUiMode] 时是相关的。参见 [SystemChrome.setSystemUIChangeCallback]，以响应应用状态的这一变化。

- `System.requestAppExit`：应用已请求终止自身。参见 [ServicesBinding.exitApplication]。

- `System.initializationComplete`：向引擎表明某个绑定已完成初始化，该绑定可能（除其他任务外）为应用退出请求注册了处理器。

对 shell 端未实现的方法发起的调用会被忽略（因此在相关插件可能缺失的情况下调用方法也是安全的）。

### platform_views

用于控制平台视图（platform view）的 [MethodChannel]。

另请参阅：

- [PlatformViewsService]，了解此通道上可用的操作。

### platform_views_2

用于控制平台视图（platform view）的 [MethodChannel]。

另请参阅：

- [PlatformViewsService]，了解此通道上可用的操作。

### processText

用于处理文本处理操作的 [MethodChannel]。

此通道为受支持的平台暴露文本处理功能。目前仅 Android 支持此功能。

### restoration

用于将恢复数据与引擎同步的 [MethodChannel]。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `get`：从引擎获取当前的恢复信息（例如由操作系统提供的信息）。此方法返回一个映射，其中包含一个 `enabled` 布尔值，表示嵌入层是否支持收集恢复数据。如果 `enabled` 为 true，该映射还可能包含存储在 `data` 键下的恢复数据，框架的状态可以据此恢复。恢复数据以 [Uint8List] 编码。
- `put`：将当前的恢复数据发送给引擎。参数为以 [Uint8List] 编码的恢复数据。

此通道定义了以下入站方法（使用 [MethodChannel.setMethodCallHandler] 注册）：

- `push`：由引擎调用，用于向框架发送新提供的恢复信息。传给此方法的参数与 `get` 方法返回的对象格式相同。

另请参阅：

- [RestorationManager]，使用此通道，其中还描述了恢复数据在 Flutter 中的使用方式。

### scribe

用于处理 Android Scribe 触控笔手写输入的 [MethodChannel]。

Android 的 Scribe 功能支持使用触控笔直接在文本输入框上方书写。

此通道定义了以下方法：

- `Scribe.startStylusHandwriting`：表示已检测到触控笔输入，Android 应开始手写输入。
- `Scribe.isStylusHandwritingAvailable`：返回一个布尔值，表示设备当前是否支持接受触控笔手写输入。如果设备的 API 级别不够，会抛出异常。
- `Scribe.isFeatureAvailable`：返回一个布尔值，表示设备当前是否支持接受触控笔手写输入。如果设备的 API 级别不够，返回 false 而不会抛出异常。

另请参阅：

- [Scribe]，使用此通道。
- [ScribbleClient]，实现了此功能在 iOS 上的对应版本 [Scribble](https://support.apple.com/guide/ipad/enter-text-with-scribble-ipad355ab2a7/ipados)。
- <https://developer.android.com/develop/ui/views/touch-and-input/stylus-input/stylus-input-in-text-fields>，解释 Scribe 功能的 Android 官方文档。

### sensitiveContent

用于设置和获取 Flutter Android View 内容敏感度的 [MethodChannel]。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `setContentSensitivity`：将承载组件树的 Flutter Android View 的内容敏感度级别，设置为某个 [ContentSensitivity] 级别。第二个参数是该通道应为相关 Flutter view 设置的 `ContentSensitivity` 级别的索引。

- `getContentSensitivity`：获取承载组件树的 Flutter Android View 的内容敏感度级别，返回值为某个 [ContentSensitivity] 级别的索引。

- `isSupported`：返回设备是否支持设置内容敏感度级别。

### skia

用于配置 Skia 图形库的 [MethodChannel]。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `Skia.setResourceCacheMaxBytes`：设置 GPU 资源缓存所能容纳的最大字节数。

### spellCheck

用于处理文本输入拼写检查的 [MethodChannel]。

此通道为受支持的平台暴露拼写检查框架。目前仅 Android 和 iOS 支持此功能。

拼写检查请求由 `SpellCheck.initiateSpellCheck` 发起。这些请求可能被完成，也可能被取消。如果请求已完成，shell 端会以该请求的结果作为响应，否则 shell 端会以 null 作为响应。

此通道定义了以下出站方法（由 [OptionalMethodChannel.invokeMethod] 调用）：

- `SpellCheck.initiateSpellCheck`：发送请求，要求对指定文本进行拼写检查，并返回结果——要么是表示该文本拼写检查结果的 [List<SuggestionSpan>]，要么在请求被取消时返回 null。参数为待拼写检查的 [String]，以及用于拼写检查该文本的 [Locale]。

### statusBar

用于从 iOS 接收状态栏相关事件的单向 JSON [MethodChannel]。

此通道唯一接收的方法是 `handleScrollToTop`，在 iOS 上用户点击状态栏、要求某个可滚动视图滚动到顶部时调用。

通常不应直接订阅此通道。相关事件会通过 [WidgetsBindingObserver.handleStatusBarTap] 回调派发给已注册的 [WidgetsBindingObserver]。

另请参阅：

- [WidgetsBindingObserver.handleStatusBarTap]，widgets 库中用于将状态栏点击事件派发给组件树的回调。

### system

用于系统事件的 JSON [BasicMessageChannel]。

事件以带字符串键的 [Map] 形式暴露。`type` 键指定事件的类型；目前支持的系统事件类型如下所列。可以使用 [BasicMessageChannel.setMessageHandler] 注册处理器。

- `memoryPressure`：表示操作系统希望应用释放缓存以腾出更多内存。参见 [WidgetsBindingObserver.didHaveMemoryPressure]，每当此通道收到消息时都会触发。

### textInput

用于处理文本输入的 JSON [MethodChannel]。

此通道暴露了一个用于与输入法（IME，例如屏幕软键盘）交互的系统文本输入控件。系统中只有一个此类控件，且在任意时刻它只能有一个活动事务（transaction）。事务用一个整数表示。新事务由 `TextInput.setClient` 开启。发送的消息都假定是针对当前事务的（即最近一次由 `TextInput.setClient` 设置的 “client”）。从 shell 端收到的消息会指明其所属的事务，以便可以忽略引用过往事务的过期消息。

在 debug 构建下，客户端 ID 为 -1 的消息总是会被接受。这使得测试可以在无需模拟引擎文本处理逻辑的情况下夹带消息（例如，让引擎在集成测试中仍能处理文本输入消息）。

下面描述的方法，由 [TextInput] 和 [TextInputConnection] 类以更便捷的形式进行了封装。

此通道定义了以下出站方法（使用 [OptionalMethodChannel.invokeMethod] 调用）：

- `TextInput.setClient`：建立一个新的事务。参数是一个 [List]，其第一个值是一个整数，代表此前未使用过的事务标识符，第二个值是一个 [String]，其中包含一个具有五个键的 JSON 编码对象，这些键取自 [TextInputConfiguration.toJson]。此方法必须在其他所有方法之前被调用（`TextInput.hide` 除外）。参见 [TextInput.attach]。

- `TextInput.show`：显示键盘。参见 [TextInputConnection.show]。

- `TextInput.setEditingState`：更新文本编辑控件中的值。参数是一个 [String]，其中包含一个具有七个键的 JSON 编码对象，这些键取自 [TextEditingValue.toJSON]。参见 [TextInputConnection.setEditingState]。

- `TextInput.clearClient`：结束当前事务。下一次调用的方法必须是 `TextInput.setClient`（或 `TextInput.hide`）。参见 [TextInputConnection.close]。

- `TextInput.hide`：隐藏键盘。与其他方法不同，此方法可以在任意时刻调用。参见 [TextInputConnection.close]。

此通道定义了以下入站方法（使用 [MethodChannel.setMethodCallHandler] 注册）。在每种情况下，第一个参数都是事务标识符。针对过期事务的调用应被忽略。

- `TextInputClient.updateEditingState`：用户已更改文本控件的内容。第二个参数是一个具有七个键的对象，格式为 [TextEditingValue.fromJSON] 所期望的形式。

- `TextInputClient.updateEditingStateWithTag`：平台的自动填充服务对一个或多个文本控件进行了自动填充。第一个参数（客户端 ID）会被忽略，第二个参数是一个从标签到对象的映射，对象格式为 [TextEditingValue.fromJSON] 所期望的形式。关于标签含义的详细说明，参见 [AutofillScope.getAutofillClient]。

- `TextInputClient.performAction`：用户触发了某个动作。第二个参数是一个 [String]，由 [TextInputAction] 枚举某个取值的字符串化形式构成。

- `TextInputClient.requestExistingInputState`：嵌入层可能已丢失其内部记录的当前编辑客户端状态（如果存在的话）。框架应使用其最新信息，重新调用 `TextInput.setClient` 和 `TextInput.setEditingState`。如果框架端没有已有状态，此调用应无效退出。（此调用不带客户端 ID，实际上根本不带任何参数。）

- `TextInputClient.onConnectionClosed`：平台端的文本输入连接已关闭。例如应用被切到后台，或用户关闭了虚拟键盘。此方法通知 [TextInputClient] 清除连接并结束编辑。由于平台端的连接已经结束，因此在清除连接后不会再调用 `TextInput.clearClient` 和 `TextInput.hide`。

对 shell 端未实现的方法发起的调用会被忽略（因此在相关插件可能缺失的情况下调用方法也是安全的）。

### undoManager

用于处理撤销事件的 JSON [MethodChannel]。
