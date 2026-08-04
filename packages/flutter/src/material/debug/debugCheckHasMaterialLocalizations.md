---
title: debugCheckHasMaterialLocalizations
slug: debugCheckHasMaterialLocalizations-function
---

```dart
bool debugCheckHasMaterialLocalizations(BuildContext context)
```

Asserts that the given context has a [Localizations] ancestor that contains a [MaterialLocalizations] delegate.

Used by many Material Design widgets to make sure that they are only used in contexts where they have access to localizations.

To call this function, use the following pattern, typically in the relevant Widget's build method:

```dart
assert(debugCheckHasMaterialLocalizations(context));
```

Always place this before any early returns, so that the invariant is checked in all cases. This prevents bugs from hiding until a particular codepath is hit.

This function has the side-effect of establishing an inheritance relationship with the nearest [Localizations] widget (see [BuildContext.dependOnInheritedWidgetOfExactType]). This is ok if the caller always also calls [Localizations.of] or [Localizations.localeOf].

Does nothing if asserts are disabled. Always returns true.

