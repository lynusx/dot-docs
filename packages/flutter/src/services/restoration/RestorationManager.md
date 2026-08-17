---
title: RestorationManager
slug: RestorationManager-class
---

在框架中管理恢复数据，并将其与引擎同步。

恢复数据可以被序列化输出，并在日后用于将应用程序恢复到序列化数据所描述的先前状态。移动操作系统利用状态恢复这一概念，营造出应用一直在后台持续运行的假象：应用被切到后台后，用户总是可以返回并发现它处于相同的状态。但实际上，操作系统可能会终止该应用，以便为在前台运行的其他应用释放资源。在此之前，应用会有机会序列化输出其恢复数据。当用户导航回到该后台应用时，它会被重新启动，序列化的恢复数据会再次提供给它。理想情况下，应用会使用这份数据，将自身恢复到用户将其切到后台时所处的相同状态。

在 Flutter 中，恢复数据以一棵 [RestorationBucket] 树的形式组织，该树以 [rootBucket] 为根节点。应用程序恢复其当前状态所需的全部信息，都必须存储在此层级结构中的某个 bucket 内。要在此层级结构中存储数据，实体（例如 [Widget]）必须从父 bucket（可能是此 [RestorationManager] 提供的 [rootBucket]）中获取某个子 bucket 的所有权。bucket 的所有者可以在 bucket 中存储任意值，只要这些值能通过 [StandardMessageCodec] 序列化即可。这些值以给定的恢复 ID 作为键存储在 bucket 中。恢复 ID 是一个 [String]，必须在给定的 bucket 内唯一。要在状态恢复期间再次访问已存储的值，必须再次提供相同的恢复 ID。bucket 的所有者还可以将该 bucket 提供给其他实体，以便它们从中获取子 bucket，满足自身的恢复需求。在一个 bucket 内，子 bucket 同样通过唯一的恢复 ID 标识。获取子 bucket 时必须提供恢复 ID。

当恢复数据被提供给 [RestorationManager] 时（例如应用程序切回前台重新启动之后），存储在其中的全部数据以及 bucket 层级结构都会被恢复。各实体可以使用它们最初用于存储数据的相同恢复 ID，重新获取这些数据。

除了在应用启动时提供恢复数据外，恢复数据也可以提供给正在运行的应用，以将其恢复到之前的状态（例如用户在 Web 浏览器中点击后退/前进按钮时）。发生这种情况时，[RestorationManager] 会通知其监听器（通过 [addListener] 添加）有新的 [rootBucket] 可用。收到通知后，监听器必须停止使用旧的 bucket，并根据新 [rootBucket] 中的信息恢复其状态。

部分平台会限制恢复数据的大小。因此，存储在 bucket 中的数据应尽可能小，同时仍能让应用从中恢复其当前状态。可以从其他服务（例如数据库或 Web 服务器）获取的数据不应包含在恢复数据中。相反，应该存储一个较小的标识符（例如 UUID、数据库记录号或资源定位符），用于在状态恢复期间从其原始来源重新获取该数据。

在恢复数据层级结构中的数据或其结构发生变化的那一帧结束时，[RestorationManager] 会将该层级结构的序列化版本发送给引擎。引擎会缓存这些数据，直到操作系统需要它们为止。应用程序有责任保持 bucket 中的数据始终最新，以反映其当前状态。

## 讨论

由于 Flutter 的线程模型以及 Flutter 所运行平台 API 的种种限制，必须按照上述方式主动将恢复数据存储到 bucket 中。当操作系统请求恢复数据时，会在平台线程上发出请求，并期望得到同步响应。为避免死锁风险，平台线程不能阻塞并调用 UI 线程（Dart 代码运行的地方）来获取恢复数据。因此，每当恢复数据发生变化时，[RestorationManager] 总会将最新的恢复数据副本从 UI 线程发送到平台线程。这样一来，操作系统需要恢复数据时，平台线程上总能随时提供。

## iOS 上的状态恢复

要在 iOS 上启用状态恢复，必须为 [FlutterViewController](/ios-embedder/interface_flutter_view_controller.html) 分配一个恢复标识符。如果使用的是标准嵌入方式（由 `flutter create` 生成），可以按以下步骤完成：

1. 在应用目录中，用 Xcode 打开 `ios/Runner.xcodeproj`。2. 在左侧的 Project Navigator 中，选择 `Runner/Runner` 下的 `Main.storyboard`。3. 在视图层级中，选择 `Flutter View Controller Scene` 下的 `Flutter View Controller`。4. 在右侧面板中打开 Identity Inspector。5. 在提供的字段中输入一个唯一的恢复 ID。6. 保存项目。

## 使用热重启和热重载进行开发

用热重载和热重启应用到应用的更改不会被持久化保存到设备上。当应用被完全终止并重新启动时（例如被操作系统终止），这些更改就会丢失。因此，如果你在开发过程中做了更改并通过热重启或热重载应用了它们，应用可能无法正确恢复。要测试状态恢复，务必在做出更改后完全重新编译应用程序（例如重新执行 `flutter run`）。

## 测试状态恢复

{@template flutter.widgets.RestorationManager}
在 Android 上测试状态恢复：1. 打开“不保留活动”选项，该选项会在用户离开某个 Android activity 后立即将其销毁。设备开启开发者选项后应该就能看到此选项。2. 在 Android 设备上运行代码示例。3. 在手机上的应用中创建一些内存中的状态，例如导航到另一个界面。4. 将 Flutter 应用切到后台，然后再返回。它会重新启动并恢复其状态。

在 iOS 上测试状态恢复：1. 在 Xcode 中打开 `ios/Runner.xcworkspace/`。2.（仅限 iOS 14 及以上版本）：切换为以 profile 或 release 模式构建，因为从主屏幕启动应用在 debug 模式下不受支持。2. 在 Xcode 中点击 Play 按钮以构建并运行应用。3. 在手机上的应用中创建一些内存中的状态，例如导航到另一个界面。4. 将手机上的应用切到后台，例如返回主屏幕。5. 在 Xcode 中点击 Stop 按钮，终止正在后台运行的应用。6. 在手机上（而不是通过 Xcode）再次打开该应用。它会重新启动并恢复其状态。
{@endtemplate}

另请参阅：

- [ServicesBinding.restorationManager]，持有当前运行应用程序的 [RestorationManager] 单例实例。
- [RestorationBucket]，构成恢复数据层级结构。
- [RestorationMixin]，在幕后使用 [RestorationBucket] 使 [StatefulWidget] 的 [State] 对象可恢复。

## 构造函数

### new

```dart
RestorationManager()
```

构造恢复管理器，并（通过调用 [initChannels]）建立与引擎之间的通信通道，用于获取恢复消息。

## 实例属性

### isReplacing

无设置器
在 [rootBucket] 被替换为新的非空 bucket 之后的那一帧，返回 true。

为 true 时，各实体应该忘记其当前状态，并根据新 [rootBucket] 中的信息恢复其状态。

当此标志从 false 变为 true 时，[RestorationManager] 会通知其监听器（通过 [addListener] 添加）。

### rootBucket

无设置器
包含恢复数据的 [RestorationBucket] 层级结构的根节点。

可以通过 [RestorationBucket.claimChild] 从此 bucket 获取子 bucket。如果 [RestorationManager] 已被要求将应用程序恢复到之前的状态，这些 bucket 将包含先前存储的数据。否则，根 bucket（以及从中获取的所有子 bucket）将为空。

当此 getter 返回的值发生变化时，[RestorationManager] 会通知其监听器（通过 [addListener] 添加）。这种情况发生在向 [RestorationManager] 提供了新的恢复数据、以将应用程序恢复到不同状态时。收到通知后，监听器必须停止使用旧的根 bucket，并通过此 getter 获取新的根 bucket（在通知监听器之前，[rootBucket] 就已经更新为返回新 bucket）。

首次通过此 getter 访问根 bucket 时，会异步从引擎获取描述当前 bucket 层级结构的恢复数据。数据从引擎复制过来之后，此 getter 将返回一个 [SynchronousFuture]，该 Future 会立即解析为根 [RestorationBucket]。

如果当前状态恢复功能已关闭，返回的 [Future] 可能会解析为 null。

另请参阅：

- [RootRestorationScope]，使根 bucket 在 [Widget] 树中可用。

## 实例方法

### flushData

```dart
void flushData()
```

调用此方法可手动将恢复数据刷新到引擎。

恢复数据的变化通常会伴随着一次帧调度（因为恢复数据一般是在 [State.setState] 调用内部被修改的，而这通常会影响界面）。恢复数据会在一帧结束时自动刷新到引擎。因此，通常不需要直接调用此方法。但是，如果恢复数据在没有触发帧的情况下发生了变化，则必须调用此方法，以确保及时将更新后的恢复数据发送到引擎。这种用例的一个例子是 [Scrollable]：滚动活动结束后的最终滚动偏移量，是在两帧之间确定的，且不会调度新的一帧。

如果已经调度了一帧，调用此方法不产生任何效果。在这种情况下，恢复数据会在该帧结束时被刷新到引擎。如果调用此方法时没有已调度的帧，当前的恢复数据会直接发送到引擎。

### handleRestorationUpdateFromEngine

```dart
void handleRestorationUpdateFromEngine({
  required bool enabled,
  required Uint8List? data,
})
```

由 [RestorationManager] 在自身内部调用，用于解析从引擎获取的恢复信息。

`enabled` 参数表示引擎是否希望接收恢复数据。当 `enabled` 为 false 时，状态恢复功能会被关闭，[rootBucket] 会被设置为 null。当 `enabled` 为 true 时，提供的恢复 `data` 会被解析为新的 [rootBucket]。如果 `data` 为 null，将会实例化一个空的 [rootBucket]。

测试框架中的子类可以在任意时刻调用此方法，将恢复数据（例如通过重写 [sendToEngine] 获得）注入 [RestorationManager]。如果在访问 [rootBucket] 之前调用了此方法，下次访问 [rootBucket] 时将同步完成。

### initChannels

```dart
void initChannels()
```

为 [SystemChannels.restoration] 设置方法调用处理器。

构造函数会调用此方法，用于配置与 Flutter 引擎之间的通信通道，以获取恢复消息。

子类（尤其是在测试中）可以重写此方法，以避免建立该通信通道，或按需以不同方式建立通信通道。

### scheduleSerializationFor

```dart
void scheduleSerializationFor(RestorationBucket bucket)
```

由 [RestorationBucket] 调用，用于请求对该 bucket 进行序列化。

每当层级结构中某个 bucket 的数据或该层级结构的形状发生变化时，就会调用此方法。

如果该 bucket 已经被调度为待序列化，调用此方法不产生任何效果。

暴露此方法是为了便于对 [RestorationBucket] 进行独立测试。

### sendToEngine

```dart
Future<void> sendToEngine(Uint8List encodedData)
```

由 [RestorationManager] 在自身内部调用，用于将给定的编码后的恢复数据发送给引擎。

`encodedData` 描述了构成当前恢复数据的整个 bucket 层级结构。

测试框架中的子类可以重写此方法，以捕获原本会发送给引擎的恢复数据。捕获到的数据可以通过 [handleRestorationUpdateFromEngine] 方法重新注入 [RestorationManager]，以恢复该数据所描述的状态。

### unscheduleSerializationFor

```dart
void unscheduleSerializationFor(RestorationBucket bucket)
```

由 [RestorationBucket] 调用，用于取消对该 bucket 的序列化请求调度。

每当层级结构中某个 bucket 不再需要被序列化时（例如因为该 bucket 已被销毁），就会调用此方法。

即使该 bucket 之前并未被调度为待序列化，调用此方法也是安全的。

暴露此方法是为了便于对 [RestorationBucket] 进行独立测试。
