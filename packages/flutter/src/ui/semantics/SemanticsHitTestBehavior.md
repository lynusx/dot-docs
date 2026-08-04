---
title: SemanticsHitTestBehavior
slug: SemanticsHitTestBehavior-enum
---

Describes how a semantic node should behave during hit testing.

This enum allows the framework to communicate pointer event handling behavior to the platform's accessibility layer. Different platforms may implement this behavior differently based on their accessibility infrastructure.

See also:
- [SemanticsUpdateBuilder.updateNode], which accepts this enum.

## 枚举值

### defer
Defer to the platform's default hit test behavior inference.

When set to defer, the platform will infer the appropriate behavior based on the semantic node's properties such as interactive behaviors, route scoping, etc.

On the web, the default inferred behavior is `transparent` for non-interactive semantic nodes, allowing pointer events to pass through.

This is the default value and provides backward compatibility.

### opaque
The semantic element is opaque to hit testing, consuming any pointer events within its bounds and preventing them from reaching elements behind it in Z-order (siblings and ancestors).

Children of this node can still receive pointer events normally. Only elements that are visually behind this node (lower in the stacking order) will be blocked from receiving events.

This is typically used for modal surfaces like dialogs, bottom sheets, and drawers that should block interaction with content behind them while still allowing interaction with their own content.

Platform implementations:
- On the web, this results in `pointer-events: all` CSS property.

### transparent
The semantic element is transparent to hit testing.

Transparent nodes do not receive hit test events and allow events to pass through to elements behind them.

Note: This differs from the framework's `HitTestBehavior.translucent`, which receives events while also allowing pass-through. Web's binary `pointer-events` property (all or none) cannot support true translucent behavior.

Platform implementations:
- On the web, this results in `pointer-events: none` CSS property.

