---
title: IOSSystemContextMenuItemDataLiveText
slug: IOSSystemContextMenuItemDataLiveText-class
---

用于系统内置实时文本（Live Text，光学字符识别）按钮的 [IOSSystemContextMenuItemData]。

此按钮仅在 iOS 15.0 及以上、且支持摄像头的设备上可用。它允许用户通过摄像头扫描文本，并将其插入到当前光标位置。

标题和操作都由平台处理，平台会使用其默认的本地化标题。

另请参阅：

- [IOSSystemContextMenuItemLiveText]，在组件层面发挥类似的作用。
- https://github.com/flutter/flutter/issues/169781

## 构造函数

### new

```dart
const IOSSystemContextMenuItemDataLiveText()
```

创建一个 [IOSSystemContextMenuItemDataLiveText] 实例。

