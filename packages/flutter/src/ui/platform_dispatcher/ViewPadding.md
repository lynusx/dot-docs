---
title: ViewPadding
slug: ViewPadding-class
---

A representation of distances for each of the four edges of a rectangle, used to encode the view insets and padding that applications should place around their user interface, as exposed by [FlutterView.viewInsets] and [FlutterView.padding]. View insets and padding are preferably read via [MediaQuery.of].

For a generic class that represents distances around a rectangle, see the [EdgeInsets] class.

See also:

- [WidgetsBindingObserver], for a widgets layer mechanism to receive notifications when the padding changes.
- [MediaQuery.of], for the preferred mechanism for accessing these values.
- [Scaffold], which automatically applies the padding in material design applications.

## 静态属性

### zero
A view padding that has zeros for each edge.

## 实例属性

### bottom
The distance from the bottom edge to the first unpadded pixel, in physical pixels.

### left
The distance from the left edge to the first unpadded pixel, in physical pixels.

### right
The distance from the right edge to the first unpadded pixel, in physical pixels.

### top
The distance from the top edge to the first unpadded pixel, in physical pixels.

