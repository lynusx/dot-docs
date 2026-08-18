---
title: WeakReference
slug: WeakReference-class
---

对 Dart 对象的弱引用。

对 [target] 对象的一个*弱*引用，当程序不再有其他方式访问该目标对象时，该引用可能随时被清除（改为引用 `null`）。

_作为弱引用的目标不会使对象免于被垃圾回收。_

即使某个对象的所有引用都是弱引用，也无法保证该弱引用一定会被清除。

并非所有对象都支持作为弱引用的目标：[WeakReference] 构造函数会拒绝任何不支持作为 [Expando] 键的对象。

诸如缓存之类的用例可以从使用弱引用中获益。示例：

````dart
/// [CachedComputation] 缓存计算结果，并以弱引用方式持有该缓存。
///
/// 如果程序中没有其他地方持有该结果，且垃圾回收器运行，
/// 缓存就会被清除，从而释放内存。
///
/// 在缓存被清除之前，后续请求不会重新执行该计算。
///
/// 使用示例：
/// ```
/// final cached = CachedComputation(
///     () => jsonDecode(someJsonSource) as Object);
/// print(cached.result); // 执行计算。
/// print(cached.result); // 很可能使用缓存。
/// ```
class CachedComputation<R extends Object> {
  final R Function() computation;

  WeakReference<R>? _cache;

  CachedComputation(this.computation);

  R get result {
    final cachedResult = _cache?.target;
    if (cachedResult != null) {
      return cachedResult;
    }

    final result = computation();

    // WeakReference 不支持 null、布尔值、数字和字符串。
    if (result is! bool && result is! num && result is! String) {
      _cache = WeakReference(result);
    }

    return result;
  }
}
````

## 构造函数

### new

```dart
WeakReference(T target)
```

创建一个指向给定 [target] 的 [WeakReference]。

[target] 必须是支持作为 [Expando] 键的对象，也就是说，[target] 不能是数字、字符串、布尔值、记录、`null` 值，或某些其他特殊类型的对象。

## 实例属性

### target

no setter
此 [WeakReference] 当前弱引用的对象（如果存在）。

该值要么是构造函数中传入的对象，要么在弱引用已被清除时为 `null`。
