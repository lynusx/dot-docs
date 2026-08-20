---
title: MaterialBannerClosedReason
slug: MaterialBannerClosedReason-enum
---

Specify how a [MaterialBanner] was closed.

The [ScaffoldMessengerState.showMaterialBanner] function returns a [ScaffoldFeatureController]. The value of the controller's closed property is a Future that resolves to a MaterialBannerClosedReason. Applications that need to know how a [MaterialBanner] was closed can use this value.

Example:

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

The material banner was closed through a [SemanticsAction.dismiss].

### swipe

The material banner was closed by a user's swipe.

### hide

The material banner was closed by the [ScaffoldFeatureController] close callback or by calling [ScaffoldMessengerState.hideCurrentMaterialBanner] directly.

### remove

The material banner was closed by a call to [ScaffoldMessengerState.removeCurrentMaterialBanner].
