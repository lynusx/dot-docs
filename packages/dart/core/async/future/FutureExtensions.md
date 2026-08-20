---
title: FutureExtensions
slug: FutureExtensions-extension
---

Future 上的便捷方法。

为 Future 添加了一些功能，使编写类型良好的异步代码更加容易。

## 实例方法

### ignore

```dart
void ignore()
```

完全忽略此 Future 及其结果。

并非所有 Future 都很重要，即使其中包含错误也是如此，例如某个请求已经发出，但响应已不再需要。直接忽略一个 Future 可能导致产生未捕获的异步错误。此方法会转而处理（并忽略）来自此 Future 的任何值或错误，从而使得在其他方面安全地忽略此 Future 成为可能。

使用 `ignore` 来表示此 Future 的结果对程序而言已不再重要，即便结果是一个错误也是如此。如果你只是想消除 ["unawaited futures" 检查规则](https://dart.dev/lints/unawaited_futures)的提示，请改用 [unawaited] 函数。那样可以确保意外的错误仍然会被报告。

### onError

```dart
Future<T> onError(
  FutureOr<T> handleError(E error, StackTrace stackTrace), {
  bool test(E error)?,
})
```

处理此 Future 上的错误。

捕获此 Future 以类型 [E] 完成时携带的错误。如果提供了 [test]，则只捕获 [test] 返回 `true` 的 [E] 类型错误。如果 [E] 是 [Object]，则所有错误都有可能被捕获，具体取决于所提供的 [test]。

如果错误被捕获，返回的 Future 会以调用 [handleError]（传入该错误及堆栈跟踪）的结果完成。该结果必须与此 Future 本可完成的值类型相同。例如，如果此 Future 不能以 `null` 完成，那么 [handleError] 也不能返回 `null`。示例：

```dart
Future<T> retryOperation<T>(Future<T> operation(), T onFailure()) =>
    operation().onError<RetryException>((e, s) {
      if (e.canRetry) {
        return retryOperation(operation, onFailure);
      }
      return onFailure();
    });
```

如果 [handleError] 抛出异常，返回的 Future 会以所抛出的错误及堆栈跟踪完成，但有一个例外：如果它再次抛出_同一个_错误对象，则会被视为"重新抛出"（rethrow），并保留原始的堆栈跟踪。这可以作为在 [test] 中跳过错误的替代方案。示例：

```dart
// 如果异常有 cause，则将其解包。
someFuture.onError<SomeException>((e, _) {
  throw e.cause ?? e;
});
// 对比：
someFuture.onError<SomeException>((e, _) {
  throw e.cause!;
}, test: (e) => e.cause != null);
```

如果错误未被捕获，返回的 Future 会以与此 Future 相同的结果（值或错误）完成。

此方法实际上是 [Future.catchError] 的一个类型更精确的版本。它使得捕获特定错误类型变得容易，并且要求提供一个类型正确的错误处理函数，而不仅仅是 [Function]。正因如此，错误处理函数必须接受堆栈跟踪这个参数。
