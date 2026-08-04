---
title: SystemSoundType
slug: SystemSoundType-enum
---

A sound provided by the system.

These sounds may be played with [SystemSound.play].

## 枚举值

### click
A short indication that a button was pressed.

### tick
A short indication that a picker value was changed.

This is ignored on all platforms except iOS.

### alert
A short system alert sound indicating the need for user attention.

Desktop platforms are the only platforms that support a system alert sound, so on mobile platforms (Android, iOS), this will be ignored. The web platform does not support playing any sounds, so this will be ignored on the web as well.

