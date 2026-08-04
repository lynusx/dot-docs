---
title: ConditionalElementVisitor
slug: ConditionalElementVisitor-typedef
---

```dart
typedef ConditionalElementVisitor = bool Function(Element element)
```

Signature for the callback to [BuildContext.visitAncestorElements].

The argument is the ancestor being visited.

Return false to stop the walk.

