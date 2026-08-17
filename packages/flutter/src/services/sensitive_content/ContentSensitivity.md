---
title: ContentSensitivity
slug: ContentSensitivity-enum
---

组件树内容敏感度的可能取值。

{@template flutter.services.ContentSensitivity}
[ContentSensitivity] 共有三个级别，可以通过 `SensitiveContent` 组件设置。

[ContentSensitivity.sensitive] 是优先级最高的设置，一旦设置了它，即使树中还有其他 `SensitiveContent` 组件，该树也会一直被标记为敏感。

[ContentSensitivity.autoSensitive] 是优先级第二高的设置，如果树的其他位置没有敏感的 `SensitiveContent` 组件，该树会一直被标记为自动敏感。

[ContentSensitivity.notSensitive] 是优先级最低的设置，如果树的其他位置没有敏感的 `SensitiveContent` 组件，该树会一直被标记为自动敏感。如果树中没有任何 `SensitiveContent` 组件，则会使用从嵌入层查询到的默认设置。这可以由 Flutter 开发者在原生 Android 中设置；否则，Android 默认使用 [ContentSensitivity.autoSensitive]；参见 https://developer.android.com/reference/android/view/View#getContentSensitivity()。
{@endtemplate}

- 关于如何设置 [ContentSensitivity] 级别以便在共享 Flutter 屏幕时遮挡敏感内容，参见 `SensitiveContent`。

## 枚举值

### autoSensitive

内容敏感度由原生平台自动检测。

通过 `SensitiveContent` 组件设置此级别时，只有当组件树中存在其他设置了 [sensitive] 级别的 Flutter 应用 `SensitiveContent` 组件时，承载屏幕的窗口才会被标记为敏感。

关于此模式在原生 Android 上的行为，参见 https://developer.android.com/reference/android/view/View#CONTENT_SENSITIVITY_AUTO。

对于 Android 的 `View`，此模式会尝试自动检测密码、双因素验证令牌以及其他敏感内容。截至 API 35，Android 尚无法自动判断 Flutter `View` 是否包含敏感内容，因此永远不会遮挡屏幕。

### sensitive

组件树包含敏感内容。

通过 `SensitiveContent` 组件设置此级别时，承载屏幕的窗口在活动的媒体投影会话期间会被标记为敏感。

参见 https://developer.android.com/reference/android/view/View#CONTENT_SENSITIVITY_SENSITIVE。

### notSensitive

组件树不包含敏感内容。

通过 `SensitiveContent` 组件设置此级别时，只有当组件树中存在其他设置了 [sensitive] 级别的 Flutter 应用 `SensitiveContent` 组件时，承载屏幕的窗口才会被标记为敏感。

参见 https://developer.android.com/reference/android/view/View#CONTENT_SENSITIVITY_NOT_SENSITIVE。
