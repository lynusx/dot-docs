---
title: DeferredComponent
slug: DeferredComponent-class
---

管理延迟组件的安装和加载。

延迟组件允许 Flutter 应用在运行时下载预编译的 AOT dart 代码和资源，从而缩小应用的安装体积，避免在终端用户设备上安装不必要的代码/资源。常见用例包括推迟安装高级功能或不常用功能，以及只把特定语言区域的功能限制提供给相匹配语言区域的用户。延迟组件只能交付同一个应用中被拆分出来的部分，该应用必须已经构建并安装在设备上。它无法加载应用分发之后才编写的新代码。

延迟组件目前是仅限 Android 的特性。在其他平台上调用此类中的方法都是空操作，所有资源和 dart 代码在不安装的情况下就已经可用。

## 静态方法

### installDeferredComponent

```dart
Future<void> installDeferredComponent({
  required String componentName,
})
```

请求下载并安装由 [componentName] 标识的仅含资源的延迟组件。

此方法返回一个 `Future<void>`，会在该功能安装完成、所有资源可供使用时完成。如果发生错误，该 future 会以错误状态完成。

此方法应用于仅含资源的延迟组件，或只想加载某个同时包含 dart 代码和资源的组件中的资源部分。包含 dart 代码的延迟组件应在延迟导入库的前缀上调用 `loadLibrary()`，以确保 dart 代码被正确加载，因为 `loadLibrary()` 会提供 Dart 库加载过程所需的加载单元 ID。例如：

```dart
import 'split_component.dart' deferred as split_component;
// ...
void _showSplit() {
  // ...
  split_component.loadLibrary();
  // ...
}
```

此方法不会加载该组件中包含的相关 dart 库，不过它会下载所需文件，使后续调用 `loadLibrary()` 进行加载时能更快完成。

通过此方法安装的资源，可以像任何其他本地资源一样通过提供字符串路径来访问。

另请参阅：

- [uninstallDeferredComponent]，用于请求卸载某个组件的方法。
- [loadLibrary](https://dart.dev/guides/language/language-tour#lazily-loading-a-library)，用于触发安装对应包含 Dart 库的延迟组件的 Dart 方法。

### uninstallDeferredComponent

```dart
Future<void> uninstallDeferredComponent({
  required String componentName,
})
```

请求卸载由 [componentName] 标识的延迟组件。

由于卸载通常需要大量磁盘 I/O，此方法只会发出卸载意图的信号。返回的 future 完成表示卸载请求已被注册。实际的卸载操作（例如移除资源和文件）可能会在稍后发生。不过，一旦请求了卸载，就不应再继续使用该延迟组件，直到再次调用 [installDeferredComponent] 或 `loadLibrary()`。

在组件的 dart 代码正被使用时请求卸载是安全的，但一旦请求了组件卸载，就不应再使用该组件的资源。dart 代码在应用当前会话中仍可继续使用，但不保证在后续会话中依然可用。

另请参阅：

- [installDeferredComponent]，用于安装仅含资源组件的方法。
- [loadLibrary](https://api.dart.dev/dart-mirrors/LibraryDependencyMirror/loadLibrary.html)，用于触发安装对应包含 dart 库的延迟组件的 dart 方法。
</content>
