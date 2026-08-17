---
title: SystemSound
slug: SystemSound-class
---

提供对一套用于常见任务的、系统特定短音效库的访问。

## 静态方法

### play

```dart
Future<void> play(SystemSoundType type)
```

播放指定的系统音效。如果该系统上不存在这个音效，此调用会被忽略。

Web 平台目前不支持播放音效，因此此调用在该平台上不会产生任何行为。

