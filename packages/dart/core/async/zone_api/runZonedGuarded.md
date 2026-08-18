---
title: runZonedGuarded
slug: runZonedGuarded-function
---

```dart
R? runZonedGuarded(
  R body(),
  void onError(Object error, StackTrace stack), {
  Map<Object?, Object?>? zoneValues,
  ZoneSpecification? zoneSpecification,
})
```

Runs [body] in its own error zone.

Creates a new zone using [Zone.fork] based on [zoneSpecification] and [zoneValues], then runs [body] in that zone and returns the result.

The [onError] function is used _both_ to handle asynchronous errors by overriding [ZoneSpecification.handleUncaughtError] in [zoneSpecification], if any, _and_ to handle errors thrown synchronously by the call to [body].

If an error occurs synchronously in [body], then throwing in the [onError] handler makes the call to `runZonedGuarded` throw that error, and otherwise the call to `runZonedGuarded` returns `null`.

The created zone will always be an _error zone_. Asynchronous errors in futures never cross zone boundaries between zones with a different [Zone.errorZone]. A consequence of that behavior can be that a [Future] which completes as an error in the created zone will seem to never complete when used from a zone that belongs to a different error zone. Multiple attempts to use the future in a zone where the error is inaccessible will cause the error to be reported _again_ in it's original error zone.
