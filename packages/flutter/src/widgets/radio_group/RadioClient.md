---
title: RadioClient
slug: RadioClient-mixin
---

A client for a [RadioGroupRegistry].

This is typically mixed with a [State].

To register to a [RadioGroupRegistry], assign the registry to [registry].

To unregister from previous [RadioGroupRegistry], either assign a different value to [registry] or set it to null.

## 实例属性

### enabled
no setter
Whether this radio is enabled.

If false, the registry skips this client when handling keyboard navigation.

### focusNode
no setter
Focus node for this radio.

Used by registry to provide additional feature such as keyboard support.

### radioValue
no setter
This value this radio represents.

Used by registry to provide additional feature such as keyboard support.

### registry
no setter
The [RadioGroupRegistry] this client register to.

Setting this property automatically register to the new value and unregister the old value.

This should set to null when dispose.

### tristate
no setter
Whether this radio support toggles.

Used by registry to provide additional feature such as keyboard support.

