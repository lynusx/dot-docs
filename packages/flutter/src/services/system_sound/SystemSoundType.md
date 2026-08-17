---
title: SystemSoundType
slug: SystemSoundType-enum
---

由系统提供的一种音效。

这些音效可以通过 [SystemSound.play] 播放。

## 枚举值

### click

表示某个按钮被按下的短促提示音。

### tick

表示某个选择器的值发生了变化的短促提示音。

除 iOS 外的所有平台都会忽略此音效。

### alert

表示需要用户注意的短促系统提示音。

只有桌面平台支持系统提示音，因此在移动平台（Android、iOS）上此音效会被忽略。Web 平台不支持播放任何音效，因此在 Web 上此音效同样会被忽略。
