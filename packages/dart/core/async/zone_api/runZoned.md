---
title: runZoned
slug: runZoned-function
---

```dart
R runZoned(
  R body(), {
  Map<Object?, Object?>? zoneValues,
  ZoneSpecification? zoneSpecification,
  @Deprecated("Use runZonedGuarded instead") Function? onError,
})
```

在其自身的 zone 中运行 [body]。

基于 [zoneSpecification] 和 [zoneValues]，使用 [Zone.fork] 创建一个新的 zone，然后在该 zone 中运行 [body] 并返回结果。

使用示例：

```dart
var secret = "arglebargle"; // 或一个随机生成的字符串。
var result = runZoned(
    () async {
      await Future.delayed(Duration(seconds: 5), () {
        print("${Zone.current[#_secret]} glop glyf");
      });
    },
    zoneValues: {#_secret: secret},
    zoneSpecification:
        ZoneSpecification(print: (Zone self, parent, zone, String value) {
      if (value.contains(Zone.current[#_secret] as String)) {
        value = "--censored--";
      }
      parent.print(zone, value);
    }));
secret = ""; // 抹去证据。
await result; // 等待异步计算完成。
```

新的 zone 拦截了 `print`，并把一个值存储在私有符号 `#_secret` 下。该密钥可从新的 [Zone] 对象中获取——它既是 body 的 [Zone.current]，也是 `print` 处理函数的第一个参数 `self`。

如果设置了 [ZoneSpecification.handleUncaughtError]，或者传入了已废弃的 [onError] 回调，那么创建的 zone 将成为一个 _错误 zone_。Future 中的异步错误永远不会跨越 [Zone.errorZone] 不同的 zone 之间的边界。这种行为的一个后果是：在创建的 zone 中以错误方式完成的 [Future]，如果在属于不同错误 zone 的 zone 中使用，看起来就会永远不会完成。在无法访问该错误的 zone 中多次尝试使用该 future，会导致该错误在其原始错误 zone 中被 _再次_ 报告。

请改用 [runZonedGuarded] 来代替已废弃的 [onError] 参数。如果提供了 [onError]，此函数也会尝试捕获并处理 [body] 抛出的同步错误，但如果泛型参数 [R] 不可为空，仍可能在返回 `null` 的同时抛出错误。
