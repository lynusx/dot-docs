---
title: ChipTheme
slug: ChipTheme-class
---

Applies a chip theme to descendant [RawChip]-based widgets, like [Chip], [InputChip], [ChoiceChip], [FilterChip], and [ActionChip].

A chip theme describes the color, shape and text styles for the chips it is applied to.

Descendant widgets obtain the current theme's [ChipThemeData] object using [ChipTheme.of]. When a widget uses [ChipTheme.of], it is automatically rebuilt if the theme later changes.

The [ThemeData] object given by the [Theme.of] call also contains a default [ThemeData.chipTheme] that can be customized by copying it (using [ChipThemeData.copyWith]).

See also:

- [Chip], a chip that displays information and can be deleted.
- [InputChip], a chip that represents a complex piece of information, such as an entity (person, place, or thing) or conversational text, in a compact form.
- [ChoiceChip], allows a single selection from a set of options. Choice chips contain related descriptive text or categories.
- [FilterChip], uses tags or descriptive words as a way to filter content.
- [ActionChip], represents an action related to primary content.
- [ChipThemeData], which describes the actual configuration of a chip theme.
- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const ChipTheme({
  super.key,
  required ChipThemeData data,
  required super.child,
})
```

Applies the given theme [data] to [child].

## 静态方法

### of

```dart
ChipThemeData of(BuildContext context)
```

Returns the data from the closest [ChipTheme] instance that encloses the given context.

Defaults to the ambient [ThemeData.chipTheme] if there is no [ChipTheme] in the given build context.

<callout-box>

```dart
class Spaceship extends StatelessWidget {
  const Spaceship({super.key});

  @override
  Widget build(BuildContext context) {
    return ChipTheme(
      data: ChipTheme.of(context).copyWith(backgroundColor: Colors.red),
      child: ActionChip(
        label: const Text('Launch'),
        onPressed: () { print('We have liftoff!'); },
      ),
    );
  }
}
```

</callout-box>

See also:

- [ChipThemeData], which describes the actual configuration of a chip theme.

## 实例属性

### data

Specifies the color, shape, and text style values for descendant chip widgets.
