---
title: AnimationBehavior
slug: AnimationBehavior-enum
---

Configures how an [AnimationController] behaves when animations are disabled.

When [AccessibilityFeatures.disableAnimations] is true, the device is asking Flutter to reduce or disable animations as much as possible. To honor this, we reduce the duration and the corresponding number of frames for animations. This enum is used to allow certain [AnimationController]s to opt out of this behavior.

For example, the [AnimationController] which controls the physics simulation for a scrollable list will have [AnimationBehavior.preserve], so that when a user attempts to scroll it does not jump to the end/beginning too quickly.

## 枚举值

### normal
The [AnimationController] will reduce its duration when [AccessibilityFeatures.disableAnimations] is true.

### preserve
The [AnimationController] will preserve its behavior.

This is the default for repeating animations in order to prevent them from flashing rapidly on the screen if the widget does not take the [AccessibilityFeatures.disableAnimations] flag into account.

