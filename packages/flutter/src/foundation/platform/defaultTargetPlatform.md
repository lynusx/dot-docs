---
title: defaultTargetPlatform
slug: defaultTargetPlatform-function
---

```dart
TargetPlatform defaultTargetPlatform()
```

The [TargetPlatform] that matches the platform on which the framework is currently executing.

This is the default value of [ThemeData.platform] (hence the name). Widgets from the material library should use [Theme.of] to determine the current platform for styling purposes, rather than using [defaultTargetPlatform]. Widgets and render objects at lower layers that try to emulate the underlying platform can depend on [defaultTargetPlatform] directly. The [dart:io.Platform] object should only be used directly when it's critical to actually know the current platform, without any overrides possible (for example, when a system API is about to be called).

In a test environment, the platform returned is [TargetPlatform.android] regardless of the host platform. (Android was chosen because the tests were originally written assuming Android-like behavior, and we added platform adaptations for iOS later). Tests can check iOS behavior by using the platform override APIs (such as [ThemeData.platform] in the material library) or by setting [debugDefaultTargetPlatformOverride] in debug builds.

Tests can also create specific platform tests by and adding a `variant:` argument to the test and using a [TargetPlatformVariant].

See also:

- [kIsWeb], a boolean which is true if the application is running on the web, where [defaultTargetPlatform] returns which platform the browser is running on.

