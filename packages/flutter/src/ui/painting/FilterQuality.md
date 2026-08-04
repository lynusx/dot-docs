---
title: FilterQuality
slug: FilterQuality-enum
---

Quality levels for image sampling in [ImageFilter] and [Shader] objects that sample images and for [Canvas] operations that render images.

When scaling up typically the quality is lowest at [none], higher at [low] and [medium], and for very large scale factors (over 10x) the highest at [high].

When scaling down, [medium] provides the best quality especially when scaling an image to less than half its size or for animating the scale factor between such reductions. Otherwise, [low] and [high] provide similar effects for reductions of between 50% and 100% but the image may lose detail and have dropouts below 50%.

To get high quality when scaling images up and down, or when the scale is unknown, [medium] is typically a good balanced choice.

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/filter_quality.png)

See also:

- [Paint.filterQuality], which is used to pass [FilterQuality] to the engine while using drawImage calls on a [Canvas].
- [ImageShader].
- [FragmentShader.setImageSampler].
- [ImageFilter.matrix].
- [Canvas.drawImage].
- [Canvas.drawImageRect].
- [Canvas.drawImageNine].
- [Canvas.drawAtlas].

## 枚举值

### none
The fastest filtering method, albeit also the lowest quality.

This value results in a "Nearest Neighbor" algorithm which just repeats or eliminates pixels as an image is scaled up or down.

### low
Better quality than [none], faster than [medium].

This value results in a "Bilinear" algorithm which smoothly interpolates between pixels in an image.

### medium
The best all around filtering method that is only worse than [high] at extremely large scale factors.

This value improves upon the "Bilinear" algorithm specified by [low] by utilizing a Mipmap that pre-computes high quality lower resolutions of the image at half (and quarter and eighth, etc.) sizes and then blends between those to prevent loss of detail at small scale sizes.

{@template dart.ui.filterQuality.seeAlso}
See also:

- [FilterQuality] class-level documentation that goes into detail about relative qualities of the constant values.
{@endtemplate}

### high
Best possible quality when scaling up images by scale factors larger than 5-10x.

When images are scaled down, this can be worse than [medium] for scales smaller than 0.5x, or when animating the scale factor.

This option is also the slowest.

This value results in a standard "Bicubic" algorithm which uses a 3rd order equation to smooth the abrupt transitions between pixels while preserving some of the sense of an edge and avoiding sharp peaks in the result.

{@macro dart.ui.filterQuality.seeAlso}

