---
title: loadFontFromList
slug: loadFontFromList-function
---

```dart
Future<void> loadFontFromList(Uint8List list, {String? fontFamily})
```

Loads a font from a buffer and makes it available for rendering text.

- `list`: A list of bytes containing the font file.
- `fontFamily`: The family name used to identify the font in text styles. If this is not provided, then the family name will be extracted from the font file.

