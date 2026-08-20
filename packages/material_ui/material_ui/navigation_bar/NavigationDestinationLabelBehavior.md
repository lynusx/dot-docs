---
title: NavigationDestinationLabelBehavior
slug: NavigationDestinationLabelBehavior-enum
---

Specifies when each [NavigationDestination]'s label should appear.

This is used to determine the behavior of [NavigationBar]'s destinations.

## 枚举值

### alwaysShow

Always shows all of the labels under each navigation bar destination, selected and unselected.

### alwaysHide

Never shows any of the labels under the navigation bar destinations, regardless of selected vs unselected.

### onlyShowSelected

Only shows the labels of the selected navigation bar destination.

When a destination is unselected, the label will be faded out, and the icon will be centered.

When a destination is selected, the label will fade in and the label and icon will slide up so that they are both centered.
