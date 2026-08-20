---
title: SelectableChipAttributes
slug: SelectableChipAttributes-class
---

An interface for Material Design chips that can be selected.

The defaults mentioned in the documentation for each attribute are what the implementing classes typically use for defaults (but this class doesn't provide or enforce them).

See also:

- [InputChip], a chip that represents a complex piece of information, such as an entity (person, place, or thing) or conversational text, in a compact form.
- [ChoiceChip], allows a single selection from a set of options. Choice chips contain related descriptive text or categories.
- [FilterChip], uses tags or descriptive words as a way to filter content.
- <https://material.io/design/components/chips.html>

## 实例属性

### avatarBorder

no setter
The shape of the translucent highlight painted over the avatar when the [selected] property is true.

Only the outer path of the shape is used.

Defaults to [CircleBorder].

### onSelected

no setter
Called when the chip should change between selected and de-selected states.

When the chip is tapped, then the [onSelected] callback, if set, will be applied to `!selected` (see [selected]).

The chip passes the new value to the callback but does not actually change state until the parent widget rebuilds the chip with the new value.

The callback provided to [onSelected] should update the state of the parent [StatefulWidget] using the [State.setState] method, so that the parent gets rebuilt.

The [onSelected] and [TappableChipAttributes.onPressed] callbacks must not both be specified at the same time.

<callout-box>

A [StatefulWidget] that illustrates use of onSelected in an [InputChip].

```dart
class Wood extends StatefulWidget {
  const Wood({super.key});

  @override
  State<StatefulWidget> createState() => WoodState();
}

class WoodState extends State<Wood> {
  bool _useChisel = false;

  @override
  Widget build(BuildContext context) {
    return InputChip(
      label: const Text('Use Chisel'),
      selected: _useChisel,
      onSelected: (bool newValue) {
        setState(() {
          _useChisel = newValue;
        });
      },
    );
  }
}
```

</callout-box>

### pressElevation

no setter
Elevation to be applied on the chip relative to its parent during the press motion.

This controls the size of the shadow below the chip.

Defaults to 8. The value is always non-negative.

### selected

no setter
Whether or not this chip is selected.

If [onSelected] is not null, this value will be used to determine if the select check mark will be shown or not.

Defaults to false.

### selectedColor

no setter
Color to be used for the chip's background, indicating that it is selected.

The chip is selected when [selected] is true.

### selectedShadowColor

no setter
Color of the chip's shadow when the elevation is greater than 0 and the chip is selected.

The default is [Colors.black].

### tooltip

no setter
Tooltip string to be used for the body area (where the label and avatar are) of the chip.
