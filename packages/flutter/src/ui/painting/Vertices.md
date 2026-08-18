---
title: Vertices
slug: Vertices-class
---

A set of vertex data used by [Canvas.drawVertices].

Vertex data consists of a series of points in the canvas coordinate space. Based on the [VertexMode], these points are interpreted either as independent triangles ([VertexMode.triangles]), as a sliding window of points forming a chain of triangles each sharing one side with the next ([VertexMode.triangleStrip]), or as a fan of triangles with a single shared point ([VertexMode.triangleFan]).

Each point can be associated with a color. Each triangle is painted as a gradient that blends between the three colors at the three points of that triangle. If no colors are specified, transparent black is assumed for all the points.

These colors are then blended with the [Paint] specified in the call to [Canvas.drawVertices]. This paint is either a solid color ([Paint.color]), or a bitmap, specified using a shader ([Paint.shader]), typically either a gradient ([Gradient]) or image ([ImageFilter]). The bitmap uses the same coordinate space as the canvas (in the case of an [ImageFilter], this is notably different than the coordinate space of the source image; the source image is tiled according to the filter's configuration, and the image that is sampled when painting the triangles is the infinite one after all the repeating is applied.)

Each point in the [Vertices] is associated with a specific point on this image. Each triangle is painted by sampling points from this image by interpolating between the three points of the image corresponding to the three points of the triangle.

The [Vertices.new] constructor configures all this using lists of [Offset] and [Color] objects. The [Vertices.raw] constructor instead uses [Float32List], [Int32List], and [Uint16List] objects, which more closely corresponds to the data format used internally and therefore reduces some of the conversion overhead. The raw constructor is useful if the data is coming from another source (e.g. a file) and can therefore be parsed directly into the underlying representation.

## 构造函数

### new

```dart
Vertices(
  VertexMode mode,
  List<Offset> positions, {
  List<Color>? colors,
  List<Offset>? textureCoordinates,
  List<int>? indices,
})
```

Creates a set of vertex data for use with [Canvas.drawVertices].

The `mode` parameter describes how the points should be interpreted: as independent triangles ([VertexMode.triangles]), as a sliding window of points forming a chain of triangles each sharing one side with the next ([VertexMode.triangleStrip]), or as a fan of triangles with a single shared point ([VertexMode.triangleFan]).

The `positions` parameter provides the points in the canvas space that will be use to draw the triangles.

The `colors` parameter, if specified, provides the color for each point in `positions`. Each triangle is painted as a gradient that blends between the three colors at the three points of that triangle. (These colors are then blended with the [Paint] specified in the call to [Canvas.drawVertices].)

The `textureCoordinates` parameter, if specified, provides the points in the [Paint] image to sample for the corresponding points in `positions`.

If the `colors` or `textureCoordinates` parameters are specified, they must be the same length as `positions`.

The `indices` parameter specifies the order in which the points should be painted. If it is omitted (or present but empty), the points are processed in the order they are given in `positions`, as if the `indices` was a list from 0 to n-1, where _n_ is the number of entries in `positions`. The `indices` parameter, if present and non-empty, must have at least three entries, but may be of any length beyond this. Indicies may refer to offsets in the positions array multiple times, or may skip positions entirely.

If the `indices` parameter is specified, all values in the list must be valid index values for `positions`.

The `mode` and `positions` parameters must not be null.

This constructor converts its parameters into [dart:typed_data] lists (e.g. using [Float32List]s for the coordinates) before sending them to the Flutter engine. If the data provided to this constructor is not already in [List] form, consider using the [Vertices.raw] constructor instead to avoid converting the data twice.

### raw

```dart
Vertices.raw(
  VertexMode mode,
  Float32List positions, {
  Int32List? colors,
  Float32List? textureCoordinates,
  Uint16List? indices,
})
```

Creates a set of vertex data for use with [Canvas.drawVertices], using the encoding expected by the Flutter engine.

The `mode` parameter describes how the points should be interpreted: as independent triangles ([VertexMode.triangles]), as a sliding window of points forming a chain of triangles each sharing one side with the next ([VertexMode.triangleStrip]), or as a fan of triangles with a single shared point ([VertexMode.triangleFan]).

The `positions` parameter provides the points in the canvas space that will be use to draw the triangles. Each point is represented as two numbers in the list, the first giving the x coordinate and the second giving the y coordinate. (As a result, the list must have an even number of entries.)

The `colors` parameter, if specified, provides the color for each point in `positions`. Each color is represented as ARGB with 8 bit color channels (like [Color.value]'s internal representation), and the list, if specified, must therefore be half the length of `positions`. Each triangle is painted as a gradient that blends between the three colors at the three points of that triangle. (These colors are then blended with the [Paint] specified in the call to [Canvas.drawVertices].)

The `textureCoordinates` parameter, if specified, provides the points in the [Paint] image to sample for the corresponding points in `positions`. Each point is represented as two numbers in the list, the first giving the x coordinate and the second giving the y coordinate. This list, if specified, must be the same length as `positions`.

The `indices` parameter specifies the order in which the points should be painted. If it is omitted (or present but empty), the points are processed in the order they are given in `positions`, as if the `indices` was a list from 0 to n-2, where _n_ is the number of pairs in `positions` (i.e. half the length of `positions`). The `indices` parameter, if present and non-empty, must have at least three entries, but may be of any length beyond this. Indicies may refer to offsets in the positions array multiple times, or may skip positions entirely.

If the `indices` parameter is specified, all values in the list must be valid index values for pairs in `positions`. For example, if there are 12 numbers in `positions` (representing 6 coordinates), the `indicies` must be numbers in the range 0..5 inclusive.

The `mode` and `positions` parameters must not be null.

## 实例属性

### debugDisposed

no setter
Whether this reference to the underlying vertex data is [dispose]d.

This only returns a valid value if asserts are enabled, and must not be used otherwise.

## 实例方法

### dispose

```dart
void dispose()
```

Release the resources used by this object. The object is no longer usable after this method is called.
