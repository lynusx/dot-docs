---
title: HeroMode
slug: HeroMode-class
---

Enables or disables [Hero]es in the widget subtree.

{@youtube 560 315 https://www.youtube.com/watch?v=AaIASk2u1C0}

When [enabled] is false, all [Hero] widgets in this subtree will not be involved in hero animations.

When [enabled] is true (the default), [Hero] widgets may be involved in hero animations, as usual.

## 构造函数

### new

```dart
const HeroMode({Key? key, required Widget child, bool enabled = true})
```

Creates a widget that enables or disables [Hero]es.

## 实例属性

### child
The subtree to place inside the [HeroMode].

### enabled
Whether or not [Hero]es are enabled in this subtree.

If this property is false, the [Hero]es in this subtree will not animate on route changes. Otherwise, they will animate as usual.

Defaults to true.

