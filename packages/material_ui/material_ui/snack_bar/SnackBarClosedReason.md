---
title: SnackBarClosedReason
slug: SnackBarClosedReason-enum
---

Specify how a [SnackBar] was closed.

The [ScaffoldMessengerState.showSnackBar] function returns a [ScaffoldFeatureController]. The value of the controller's closed property is a Future that resolves to a SnackBarClosedReason. Applications that need to know how a snackbar was closed can use this value.

Example:

```dart
ScaffoldMessenger.of(context).showSnackBar(
  const SnackBar(
    content: Text('He likes me. I think he likes me.'),
  )
).closed.then((SnackBarClosedReason reason) {
   // ...
});
```

## 枚举值

### action

The snack bar was closed after the user tapped a [SnackBarAction].

### dismiss

The snack bar was closed through a [SemanticsAction.dismiss].

### swipe

The snack bar was closed by a user's swipe.

### hide

The snack bar was closed by the [ScaffoldFeatureController] close callback or by calling [ScaffoldMessengerState.hideCurrentSnackBar] directly.

### remove

The snack bar was closed by an call to [ScaffoldMessengerState.removeCurrentSnackBar].

### timeout

The snack bar was closed because its timer expired.
