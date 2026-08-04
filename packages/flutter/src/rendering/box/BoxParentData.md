---
title: BoxParentData
slug: BoxParentData-class
---

Parent data used by [RenderBox] and its subclasses.

{@tool dartpad}
Parent data is used to communicate to a render object about its children. In this example, there are two render objects that perform text layout. They use parent data to identify the kind of child they are laying out, and space the children accordingly.

** See code in examples/api/lib/rendering/box/parent_data.0.dart **
{@end-tool}

## 实例属性

### offset
The offset at which to paint the child in the parent's coordinate system.

