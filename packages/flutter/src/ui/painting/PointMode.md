---
title: PointMode
slug: PointMode-enum
---

Defines how a list of points is interpreted when drawing a set of points.

Used by [Canvas.drawPoints] and [Canvas.drawRawPoints].

## 枚举值

### points
Draw each point separately.

If the [Paint.strokeCap] is [StrokeCap.round], then each point is drawn as a circle with the diameter of the [Paint.strokeWidth], filled as described by the [Paint] (ignoring [Paint.style]).

Otherwise, each point is drawn as an axis-aligned square with sides of length [Paint.strokeWidth], filled as described by the [Paint] (ignoring [Paint.style]).

### lines
Draw each sequence of two points as a line segment.

If the number of points is odd, then the last point is ignored.

The lines are stroked as described by the [Paint] (ignoring [Paint.style]).

### polygon
Draw the entire sequence of points as one line.

The lines are stroked as described by the [Paint] (ignoring [Paint.style]).

