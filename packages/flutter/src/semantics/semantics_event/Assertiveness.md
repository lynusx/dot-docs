---
title: Assertiveness
slug: Assertiveness-enum
---

Determines the assertiveness level of the accessibility announcement.

It is used by [AnnounceSemanticsEvent] to determine the priority with which assistive technology should treat announcements.

## 枚举值

### polite
The assistive technology will speak changes whenever the user is idle.

### assertive
The assistive technology will interrupt any announcement that it is currently making to notify the user about the change.

It should only be used for time-sensitive/critical notifications.

