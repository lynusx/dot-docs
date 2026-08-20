---
title: developer
slug: developer-library
---

与调试器、检查器等开发者工具进行交互。

这是一个专用库，用于以编程方式与 Dart 运行时交互，以进行调试和检查。示例用途包括高级调试和创建开发者工具。

此库针对 Dart Web 和 Dart Native（VM）分别提供了特定平台的实现。特定平台可能不支持所有操作。

此库提供的功能通常只在以开发模式运行 Dart 代码时可用（例如 `dart run`），在生产模式（例如 `dart compile exe` 的输出）下不可用。

## 调试

可以使用 [debugger] 函数使程序停止，效果如同命中了一个断点。该断点会被设置在调用 `debugger` 之后的位置。此功能可用于根据代码中的逻辑触发断点。

示例：

```dart template:main
var counter = 0;
final someInterestingValue = 1000;
while (true) {
  if (counter == someInterestingValue) {
    // 在调试器中触发一个断点。
    debugger();
  }
  counter++;
}
```

使用 `dart run --observe` 执行并在 DevTools 中打开后，调试器会在 `counter` 的值为 `1000` 时停止。

## 检查

连接到运行时系统的开发者工具（例如 Dart DevTools）可以在"时间线（timeline）"视图中检查执行耗时。[Timeline] 的静态方法可以向该视图添加额外的信息和计时事件。

Example:

```dart
void main() {
  Timeline.timeSync('Calculation loop', () {
    for (var i = 30; i < 50; i++) {
      Timeline.timeSync('fib($i)', () {
        fibonacci(i);
      });
    }
  });
}

int fibonacci(int n) => (n < 2) ? n : fibonacci(n - 2) + fibonacci(n - 1);
```

使用 `dart run --observe` 执行并在 DevTools 中打开后，Performance 标签页会显示一条时间线，其中包含传递给 `timeSync` 的注解信息。

## 开发者工具

开发者工具（例如内置于 `dart` 命令中的调试器）可以使用 [Service] 和 [ServiceProtocolInfo] 类，访问运行时系统所暴露的、有关正在运行的应用程序的信息。

{@category Core}
