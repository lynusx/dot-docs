---
title: BindingBase
slug: BindingBase-class
---

为提供单例服务的混入（mixin）提供的基类。

Flutter 引擎（[dart:ui]）暴露了一些底层服务，但这些服务通常不适合直接使用，例如，它们可能只提供单个回调，而应用程序可能希望将其复用（multiplex）以支持多个监听器。

绑定（binding）在这些底层 API 与更高层的框架 API 之间起到粘合作用，将两者绑定（bind）在一起，这也是其名称的由来。

## 实现绑定混入

一个库通常会创建一个新的绑定混入，用于暴露 [dart:ui] 中的某个特性。这种情况总体上比较少见，但如果某个替代框架想要用其他 API 替换 [widgets] 库，同时仍希望利用 [services] 和 [foundation] 库，就可能会这样做。

要创建一个绑定混入，需要声明一个 `on` [BindingBase] 类的混入，以及该具体绑定为使此绑定混入发挥作用而必须实现的其他绑定。

该混入在应用的生命周期中保证只被构造一次；这一点由 [initInstances] 负责处理。

一个绑定混入必须至少实现以下功能：

- [initInstances] 方法，该方法必须调用 `super.initInstances` 并将静态字段 `_instance` 设置为 `this`。
- 一个 `instance` 静态获取器，必须使用 [checkInstance] 返回该字段。

此外，它还应实现该库所需的其他单例功能。

总的原则是，放入绑定中的内容越少越好。相比让 API 引用全局单例，更推荐让 API 接受对象作为参数。绑定最好只用于暴露那些确实全局唯一存在的特性，例如 [dart:ui] 中的 API。

{@tool snippet}

下面是一个实现了这些功能的绑定的基本示例，它依赖于另一个虚构的绑定 `BarBinding`。

```dart
mixin FooBinding on BindingBase, BarBinding {
  @override
  void initInstances() {
    super.initInstances();
    _instance = this;
    // ...绑定初始化...
  }

  static FooBinding get instance => BindingBase.checkInstance(_instance);
  static FooBinding? _instance;

  // ...绑定功能...
}
```

{@end-tool}

## 实现绑定类

用于编写应用程序的最顶层（例如 Flutter 的 [widgets] 库）会有一个继承自 [BindingBase] 并使用各种 [BindingBase] 混入（例如 [ServicesBinding]）的具体类。Flutter 的 [widgets] 库引入了一个名为 [WidgetsFlutterBinding] 的绑定。

绑定*类*应该混入它希望暴露的各层中相关的绑定，并应提供一个 `ensureInitialized` 方法：当该层混入的 `_instance` 字段为 null 时，就构造该类。这样一来，有更特定需求的开发者可以重写该绑定，同时其他代码仍可以在需要绑定时调用 `ensureInitialized`。

{@tool snippet}

下面展示了一个典型的绑定类。`ensureInitialized` 方法的返回类型是该库的绑定混入，而不是具体类。

```dart
// 接续前面的示例...
class FooLibraryBinding extends BindingBase with BarBinding, FooBinding {
  static FooBinding ensureInitialized() {
    if (FooBinding._instance == null) {
      FooLibraryBinding();
    }
    return FooBinding.instance;
  }
}
```

{@end-tool}

## 构造函数

### new

```dart
BindingBase()
```

绑定的默认抽象构造函数。

首先调用 [initInstances]，让各个绑定初始化其实例指针和其他状态；然后调用 [initServiceExtensions]，让各个绑定初始化其 VM 服务扩展（如果有的话）。

## 静态属性

### debugZoneErrorsAreFatal

[debugCheckZone] 应该抛出异常（true）还是仅报告错误（false）。

将此值设置为 true，可以让调试器在出错的位置停下，从而更容易捕获 zone 配置错误的情况。

目前该值默认为 false，以避免突然破坏那些受此检查影响、但目前看起来运行正常的应用程序。建议应用程序解决所有导致 [debugCheckZone] 消息出现的问题，因为即使这些应用目前看起来运行正常，它们也可能隐藏着难以发现的 bug，而且更加脆弱（未来更容易积累问题）。

要消除 [debugCheckZone] 显示的消息，请确保调用 `ensureInitialized()` 时使用的 zone，与在任何其他上下文中调用框架时（例如通过 [runApp]）所使用的 zone 相同。

## 静态方法

### checkInstance

```dart
T checkInstance(T? instance)
```

如果给定的绑定实例未初始化，此方法会显示一条有用的错误信息。

有关如何使用此方法的建议，请参阅 [initInstances]。

此方法要么返回参数，要么抛出异常。在发布（release）模式下，它总是返回参数。

类型参数 `T` 应为调用此方法的绑定混入的类型（例如 `SchedulerBinding`），它会被用于错误信息中。

### debugBindingType

```dart
Type? debugBindingType()
```

在调试（debug）构建中，返回当前绑定的类型（如果存在），否则返回 null。

这在断言（assert）中可能很有用，可以验证在应用代码中想要初始化绑定的位置之前，绑定尚未被初始化，或者验证该绑定正是预期的绑定。

例如，如果一个应用使用 [Zone] 来报告未捕获的异常，它可能需要确保在配置 zone 并初始化绑定的这个时间点，`ensureInitialized()` 尚未在任何绑定上被调用过。

如果返回 null，则表示绑定尚未初始化。

如果返回非 null 值，则该值就是绑定实例的类型。

要获取绑定本身，可以使用 [BindingBase] 子类或混入上的 `instance` 获取器。

此方法只在调试构建中返回有用的值。在发布构建中，返回值始终为 null；为了提升启动性能，发布构建不会跟踪绑定的类型。

另请参阅：

- [BindingBase]，其类文档描述了处理绑定的相关约定。
- [initInstances]，其文档详细说明了如何创建绑定混入。

## 实例属性

### locked

无设置器
[lockEvents] 当前是否正在锁定事件。

触发事件的绑定子类应首先检查此属性，如果它被设置，则应将事件加入队列，而不是直接触发。

当 [unlocked] 被调用时，应刷新（flush）这些事件。

### platformDispatcher

无设置器
此绑定所绑定的 [ui.PlatformDispatcher]。

还有许多其他绑定被定义为 [BindingBase] 的扩展，例如 [ServicesBinding]、[RendererBinding] 和 [WidgetsBinding]。这些绑定各自定义了与 [ui.PlatformDispatcher] 交互的行为，例如 [ServicesBinding] 向 [ChannelBuffers] 注册监听器，[RendererBinding] 注册 [ui.PlatformDispatcher.onMetricsChanged]、[ui.PlatformDispatcher.onTextScaleFactorChanged]，而 [SemanticsBinding] 注册 [ui.PlatformDispatcher.onSemanticsEnabledChanged]、[ui.PlatformDispatcher.onSemanticsActionEvent] 和 [ui.PlatformDispatcher.onAccessibilityFeaturesChanged] 处理程序。

这些其他绑定原本可以各自静态地访问 [ui.PlatformDispatcher]，但这样一来就无法用伪造（fake）的 platform dispatcher 来测试这些行为以进行验证。因此，[BindingBase] 暴露了这个 [ui.PlatformDispatcher]，供其他绑定使用。[BindingBase] 的子类（例如 [TestWidgetsFlutterBinding]）可以重写此访问器，返回不同的 [ui.PlatformDispatcher] 实现。

### window

无设置器
已弃用；将在 Flutter 的未来版本中移除。

为了给 Flutter 即将支持的多视图和多窗口做准备，此属性已被弃用。

对于只有一个视图的应用（例如为单屏移动设备设计的应用），此属性表示主视图。如果嵌入端（embedder）支持多个视图，它会指向第一个创建的视图，该视图被假定为主视图。如果尚未创建任何视图，或者第一个视图已被再次移除，则会抛出异常。

对于依赖访问此已弃用属性的代码，可以通过以下方式进行迁移：

如果有可用的 [BuildContext]，可以考虑通过 [View.of] 查找与该上下文关联的当前 [FlutterView]，它提供的功能与此已弃用属性相同。不过，与平台相关的功能已经迁移到了 [PlatformDispatcher]，可以通过 [View.of] 返回的视图上的 [FlutterView.platformDispatcher] 来访问。使用 [BuildContext] 配合 [View.of] 是迁移出此已弃用的 [window] 属性的首选方式。

如果没有可用的上下文来查找 [FlutterView]，可以直接使用此绑定暴露的 [platformDispatcher] 来访问与平台相关的功能。它还在 [PlatformDispatcher.views] 中维护了所有可用 [FlutterView] 的列表，以便在没有上下文的情况下访问与视图相关的功能。

另请参阅：

- [View.of]，用于访问与提供的 [BuildContext] 相关联的 [FlutterView] 上与视图相关的功能。
- [FlutterView.platformDispatcher]，用于从给定的 [FlutterView] 访问与平台相关的功能。
- 此绑定上的 [platformDispatcher]，用于访问提供平台相关功能的 [PlatformDispatcher]。

## 实例方法

### debugCheckZone

```dart
bool debugCheckZone(String entryPoint)
```

检查当前的 [Zone] 是否与初始化该绑定时所使用的 [Zone] 相同。

如果当前 zone（[Zone.current]）与初始化绑定时处于活动状态的 zone 不同，此方法会生成一个带有详细信息的 [FlutterError] 异常。根据 [BindingBase.debugZoneErrorsAreFatal] 的值，该异常要么被直接抛出，要么通过 [FlutterError.reportError] 报告。

要消除 [debugCheckZone] 显示的消息，请确保调用 `ensureInitialized()` 时使用的 zone，与在任何其他上下文中调用框架时（例如通过 [runApp]）所使用的 zone 相同。例如，可以考虑保留一个指向用于初始化绑定的 zone 的引用，并在调用框架时使用 [Zone.run] 再次使用该 zone。

## 用法

一旦 [BindingBase.initInstances] 运行完毕，该绑定就被视为已初始化；如果在此之前调用此方法，则会抛出 [AssertionError]。

`entryPoint` 参数是正在检查 zone 一致性的 API 的名称，例如 `'runApp'`。

此函数总是返回 true（如果没有抛出异常的话），预期通过绑定实例来调用，例如：

```dart
void startup() {
  WidgetsBinding binding = WidgetsFlutterBinding.ensureInitialized();
  assert(binding.debugCheckZone('startup'));
  // ...
}
```

如果该绑定预期会在多个 zone 中使用，则应重写此方法，使其始终返回 true 而不抛出异常。（例如，[flutter_test] 使用的绑定就是这样做的，因为它们大量使用 zone，通过人工时钟来驱动框架，并捕获错误并将其报告为测试失败。）

### initInstances

```dart
void initInstances()
```

初始化方法。

子类重写此方法以挂接到平台，并配置自身的服务。子类必须调用 "super.initInstances()"。

此方法运行时，绑定尚未完全初始化（例如，其他绑定混入可能还没有运行它们的 [initInstances] 方法）。因此，此方法中的代码应避免调用回调，或同步触发任何通常会假定绑定已就绪的代码。

{@tool snippet}

按照约定，如果某项服务要以单例形式提供，应将其暴露为 `MixinClassName.instance`——一个返回类型非空的静态获取器，返回由 `initInstances()` 设置的静态字段 `MixinClassName._instance`。为了改善开发者体验，返回值实际上应该是 `BindingBase.checkInstance(_instance)`（参见 [checkInstance]），如下例所示。

```dart
mixin BazBinding on BindingBase {
  @override
  void initInstances() {
    super.initInstances();
    _instance = this;
    // ...绑定初始化...
  }

  static BazBinding get instance => BindingBase.checkInstance(_instance);
  static BazBinding? _instance;

  // ...绑定功能...
}
```

{@end-tool}

### initServiceExtensions

```dart
void initServiceExtensions()
```

在绑定初始化时调用，用于注册服务扩展。

想要暴露服务扩展的绑定应重载此方法，通过调用 [registerSignalServiceExtension]、[registerBoolServiceExtension]、[registerNumericServiceExtension] 和 [registerServiceExtension]（复杂度依次递增）来注册这些扩展。

此方法的实现必须调用其父类的实现。

{@macro flutter.foundation.BindingBase.registerServiceExtension}

另请参阅：

- <https://github.com/dart-lang/sdk/blob/main/runtime/vm/service/service.md#rpcs-requests-and-responses>

### lockEvents

```dart
Future<void> lockEvents(Future<void> Function() callback)
```

锁定异步事件和回调的分发，直到 `callback` 的 future 完成为止。

这会导致输入延迟，因此应尽可能避免使用。它主要用于非用户交互的时间段，例如让 [reassembleApplication] 在遍历树（该过程部分是异步进行的）期间阻塞输入。

`callback` 参数返回的 [Future] 会被 [lockEvents] 返回。

[gestures] 绑定用遵循此事件锁定机制的逻辑包装了 [PlatformDispatcher.onPointerDataPacket]。类似地，使用 [SchedulerBinding.scheduleTask] 排队的任务，只有在事件未处于 [locked] 状态时才会开始执行。

### performReassemble

```dart
Future<void> performReassemble()
```

此方法由 [reassembleApplication] 调用，用于真正使应用重新组装（reassemble），例如在热重载之后。

绑定应使用此方法重新注册任何使用了闭包的内容，避免这些闭包继续指向旧代码，并清空之前计算结果的缓存，以防新代码会计算出不同的结果。例如，渲染层在此方法被调用时会触发整个应用重绘。

不要直接调用此方法，请改用 [reassembleApplication]。

### postEvent

```dart
void postEvent(String eventKind, Map<String, dynamic> eventData)
```

[BindingBase] 分发的所有事件都使用此方法，而不是直接调用 [developer.postEvent]，这样一来，针对 [BindingBase] 的测试就可以通过重写此方法来跟踪分发了哪些事件。

这与 [lockEvents] 管理的事件无关。

### reassembleApplication

```dart
Future<void> reassembleApplication()
```

使整个应用重绘，例如在热重载之后。

当应用代码发生变化时，开发工具会使用此方法让应用应用这些代码变更。也可以通过发送 `ext.flutter.reassemble` 服务扩展信号来手动触发。

此方法的计算开销非常大，不应在生产代码中使用。在生产环境中让整个应用重绘从来都没有正当的理由——Flutter 框架的各个部分都知道在必要时如何重绘。只有在开发过程中，代码被实时修改（例如热重载）或调试标志被切换时，才有必要使用此方法。

此方法运行期间，事件会被锁定（例如指针事件不会被分发）。

子类（绑定类）应重写 [performReassemble]，以响应此方法被调用。此方法本身不应被重写。

### registerBoolServiceExtension

```dart
void registerBoolServiceExtension({
  required String name,
  required AsyncValueGetter<bool> getter,
  required AsyncValueSetter<bool> setter,
})
```

使用给定的名称（完整名称为 "ext.flutter.name"）注册一个服务扩展方法，该方法接受一个名为 "enabled" 的参数，其值可以是 "true" 或 "false"，也可以省略以读取当前值。（除 "true" 以外的任何值都视为等同于 "false"，其他参数会被忽略。）

在响应服务扩展方法被调用时，调用 `getter` 回调来获取该值。

当服务扩展方法被调用并传入新值时，用该新值调用 `setter` 回调。

{@macro flutter.foundation.BindingBase.registerServiceExtension}

### registerNumericServiceExtension

```dart
void registerNumericServiceExtension({
  required String name,
  required AsyncValueGetter<double> getter,
  required AsyncValueSetter<double> setter,
})
```

使用给定的名称（完整名称为 "ext.flutter.name"）注册一个服务扩展方法，该方法接受一个与方法同名的参数；如果提供了该参数，其值必须能被 [double.parse] 解析，也可以省略该参数以读取当前值。（其他参数会被忽略。）

在响应服务扩展方法被调用时，调用 `getter` 回调来获取该值。

当服务扩展方法被调用并传入新值时，用该新值调用 `setter` 回调。

{@macro flutter.foundation.BindingBase.registerServiceExtension}

### registerServiceExtension

```dart
void registerServiceExtension({
  required String name,
  required ServiceExtensionCallback callback,
})
```

使用给定的名称（完整名称为 "ext.flutter.name"）注册一个服务扩展方法。

当该扩展方法被调用时，给定的回调会被调用。该回调必须返回一个 [Future]，该 Future 最终要么以一个键/值映射的形式完成——其中所有的值都可以用 `json.encode()` 转换为 JSON（参见 [JsonEncoder]），要么失败。如果失败，失败信息会报告给远程调用方，并转储到日志中。

返回的映射会被修改。

{@template flutter.foundation.BindingBase.registerServiceExtension}
只有当构建产物中包含 vm-service 时，已注册的服务扩展才能被激活，而这只在调试（debug）和性能分析（profile）模式下才会发生。虽然发布（release）模式下无法使用服务扩展，但如果它的代码没有被包裹在一个允许 tree shaker 将其移除的保护条件中，其代码仍可能被包含在 Dart 快照中，从而增加二进制体积（参见下方的示例代码）。

{@tool snippet}
以下代码注册了一个仅包含在调试构建中的服务扩展。

```dart
void myRegistrationFunction() {
  assert(() {
    // 在此处注册你的服务扩展。
    return true;
  }());
}
```

{@end-tool}

{@tool snippet}
使用以下代码片段注册的服务扩展在调试模式和性能分析模式下均可用。

```dart
void myOtherRegistrationFunction() {
  // kReleaseMode 定义在 'flutter/foundation.dart' 包中。
  if (!kReleaseMode) {
    // 在此处注册你的服务扩展。
  }
}
```

{@end-tool}

这两种保护方式都能确保 Dart 的 tree shaker 在发布构建中移除服务扩展的相关代码。
{@endtemplate}

### registerSignalServiceExtension

```dart
void registerSignalServiceExtension({
  required String name,
  required AsyncCallback callback,
})
```

使用给定的名称（完整名称为 "ext.flutter.name"）注册一个服务扩展方法，该方法不接受任何参数，也不返回任何值。

当该服务扩展被调用时，调用 `callback` 回调。

{@macro flutter.foundation.BindingBase.registerServiceExtension}

### registerStringServiceExtension

```dart
void registerStringServiceExtension({
  required String name,
  required AsyncValueGetter<String> getter,
  required AsyncValueSetter<String> setter,
})
```

使用给定的名称（完整名称为 "ext.flutter.name"）注册一个服务扩展方法，该方法可选地接受一个名为 "value" 的参数。如果省略该参数，则表示要读取该值；否则表示要设置该值。返回当前值。

在响应服务扩展方法被调用时，调用 `getter` 回调来获取该值。

当服务扩展方法被调用并传入新值时，用该新值调用 `setter` 回调。

{@macro flutter.foundation.BindingBase.registerServiceExtension}

### unlocked

```dart
void unlocked()
```

当事件被解锁时，由 [lockEvents] 调用。

这应刷新在 [locked] 为 true 期间排队的所有事件。
