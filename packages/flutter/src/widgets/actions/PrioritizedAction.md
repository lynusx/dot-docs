---
title: PrioritizedAction
slug: PrioritizedAction-class
---

An [Action] that iterates through a list of [Intent]s, invoking the first that is enabled.

The [isEnabled] method must be called before [invoke]. Calling [isEnabled] configures the object by seeking the first intent with an enabled action. If the actions have an opportunity to change enabled state, [isEnabled] must be called again before calling [invoke].

