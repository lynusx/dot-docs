---
title: ConcurrentModificationError
slug: ConcurrentModificationError-class
---

Error occurring when a collection is modified during iteration.

Some modifications may be allowed for some collections, so each collection ([Iterable] or similar collection of values) should declare which operations are allowed during an iteration.

## 实例属性

### modifiedObject
The object that was modified in an incompatible way.

