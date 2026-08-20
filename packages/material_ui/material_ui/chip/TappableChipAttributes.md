---
title: TappableChipAttributes
slug: TappableChipAttributes-class
---

An interface for Material Design chips that can be tapped.

The defaults mentioned in the documentation for each attribute are what the implementing classes typically use for defaults (but this class doesn't provide or enforce them).

See also:

- [InputChip], a chip that represents a complex piece of information, such as an entity (person, place, or thing) or conversational text, in a compact form.
- [ChoiceChip], allows a single selection from a set of options. Choice chips contain related descriptive text or categories.
- [FilterChip], uses tags or descriptive words as a way to filter content.
- [ActionChip], represents an action related to primary content.
- <https://material.io/design/components/chips.html>

## 实例属性

### onPressed

no setter
Called when the user taps the chip.

If [onPressed] is set, then this callback will be called when the user taps on the label or avatar parts of the chip. If [onPressed] is null, then the chip will be disabled.

<callout-box>

```dart
class Blacksmith extends StatelessWidget {
  const Blacksmith({super.key});

  void startHammering() {
    print('bang bang bang');
  }

  @override
  Widget build(BuildContext context) {
    return InputChip(
      label: const Text('Apply Hammer'),
      onPressed: startHammering,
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

### tooltip

no setter
Tooltip string to be used for the body area (where the label and avatar are) of the chip.
