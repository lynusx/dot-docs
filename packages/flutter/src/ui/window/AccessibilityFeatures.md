---
title: AccessibilityFeatures
slug: AccessibilityFeatures-class
---

Additional accessibility features that may be enabled by the platform.

It is not possible to enable these settings from Flutter, instead they are used by the platform to indicate that additional accessibility features are enabled.

## 实例属性

### accessibleNavigation
no setter
Whether there is a running accessibility service which is changing the interaction model of the device.

For example, TalkBack on Android and VoiceOver on iOS enable this flag.

### autoPlayAnimatedImages
no setter
Whether the platform allows auto-playing animated images.

Only supported on iOS.

Always returns `true` on other platforms.

### autoPlayVideos
no setter
Whether the platform allows auto-playing videos.

Only supported on iOS.

Always returns `true` on other platforms.

### boldText
no setter
The platform is requesting that text be rendered at a bold font weight.

Only supported on iOS and Android API 31+.

### deterministicCursor
no setter
The platform is requesting to show deterministic (non-blinking) cursor in editable text fields.

Only supported on iOS.

### disableAnimations
no setter
The platform is requesting that animations be disabled or simplified.

### highContrast
no setter
The platform is requesting that UI be rendered with darker colors.

Only supported on iOS and Android API 34+.

### invertColors
no setter
The platform is inverting the colors of the application.

### onOffSwitchLabels
no setter
The platform is requesting to show on/off labels inside switches.

Only supported on iOS.

### reduceMotion
no setter
The platform is requesting that certain animations be simplified and parallax effects removed.

Only supported on iOS.

### supportsAnnounce
no setter
Whether the platform supports accessibility  announcement API, i.e. [SemanticsService.sendAnnouncement].

Some platforms do not support or discourage the use of announcement. Using [SemanticsService.sendAnnouncement] on those platform may be ignored. Consider using other way to convey message to the user. For example, Android discourages the uses of direct message announcement, and rather encourages using other semantic properties such as [SemanticsProperties.liveRegion] to convey message to the user.

Returns `false` on platforms where announcements are deprecated or unsupported by the underlying platform.

Returns `true` on platforms where such announcements are generally supported without discouragement. (iOS, web etc)

