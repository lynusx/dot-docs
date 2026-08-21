---
title: MaterialBannerClosedReason
slug: MaterialBannerClosedReason-enum
---

指定 [MaterialBanner] 关闭的原因。

[ScaffoldMessengerState.showMaterialBanner] 函数返回一个 [ScaffoldFeatureController]。该控制器的 closed 属性值是一个 Future，会解析为一个 MaterialBannerClosedReason。需要了解 [MaterialBanner] 是如何关闭的应用可以使用此值。

示例：

```dart
ScaffoldMessenger.of(context).showMaterialBanner(
  const MaterialBanner(
    content: Text('Message...'),
    actions: <Widget>[
      // ...
    ],
  )
).closed.then((MaterialBannerClosedReason reason) {
   // ...
});
```

## 枚举值

### dismiss

该 Material 横幅是通过 [SemanticsAction.dismiss] 关闭的。

### swipe

该 Material 横幅是被用户滑动关闭的。

### hide

该 Material 横幅是通过 [ScaffoldFeatureController] 的 close 回调关闭的，或是通过直接调用 [ScaffoldMessengerState.hideCurrentMaterialBanner] 关闭的。

### remove

该 Material 横幅是通过调用 [ScaffoldMessengerState.removeCurrentMaterialBanner] 关闭的。
</content>
