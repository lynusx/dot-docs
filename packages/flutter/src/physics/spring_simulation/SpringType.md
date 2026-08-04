---
title: SpringType
slug: SpringType-enum
---

The kind of spring solution that the [SpringSimulation] is using to simulate the spring.

See [SpringSimulation.type].

## 枚举值

### criticallyDamped
A spring that does not bounce and returns to its rest position in the shortest possible time.

### underDamped
A spring that bounces.

### overDamped
A spring that does not bounce but takes longer to return to its rest position than a [criticallyDamped] one.

