---
title: SystemSound
slug: SystemSound-class
---

Provides access to the library of short system specific sounds for common tasks.

## 静态方法

### play

```dart
Future<void> play(SystemSoundType type)
```

Play the specified system sound. If that sound is not present on the system, the call is ignored.

The web platform currently does not support playing sounds, so this call will yield no behavior on that platform.

