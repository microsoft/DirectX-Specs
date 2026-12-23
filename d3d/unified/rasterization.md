<a id="rasterization"></a>

# Rasterization

The rasterizer takes vertex positions and attributes from the last active vertex processing stage or a mesh shader. It determines which pixels and samples each primitive covers and sets up interpolation of vertex attributes.

<a id="rasterization-enable"></a>

## Rasterization enablement

Rasterization is disabled when the following are all true:

- [The graphics pipeline has no pixel shader](pixel-shaders.md#output-writes)

- `DepthEnable` is set to FALSE

- `StencilEnable` is set to FALSE

Selecting `D3D12_SO_NO_RASTERIZED_STREAM` for [`RasterizedStream`](geometry-shaders-and-stream-output.md#so-rasterization) also disables rasterization.

<a id="coverage-model"></a>
<a id="conservative-overview"></a>
<a id="overview"></a>

## Determining coverage

A primitive can overlap only part of a pixel. The rasterizer determines which of the pixel's samples, if any, the primitive can affect. This set of samples is the primitive's *coverage* at that pixel.

Consider a pixel with a single sample at its center. A triangle overlaps a small area near one corner but misses the center. Ordinary [triangle rasterization](#triangle-coverage) tests individual sample locations, so the triangle has no coverage in this pixel.

[Conservative rasterization](#conservative) tests for overlap with the pixel area instead. The same triangle therefore covers the sample. If the pixel has multiple samples, the rasterizer counts all of them as covered, regardless of their locations.

<a id="clipping"></a>

## Clipping

The rasterizer receives vertex positions `(x, y, z, w)` in homogeneous clip space. Clipping removes the portions of each primitive that lie outside the clip volume.

After clipping, the rasterizer always applies the [perspective divide](#perspective-divide) and the [viewport transformation](#viewport-transform) to map vertex positions into render target space.

<a id="clip-volume"></a>

### Clip volume

The default clip volume is defined by the following inequalities:

0 < w

-w <= x <= w (or arbitrarily wider range if implementation uses a guard band to reduce clipping burden)

-w <= y <= w (or arbitrarily wider range if implementation uses a guard band to reduce clipping burden)

0 <= z <= w

The rasterizer always clips in X and Y. By default, it also clips in Z.
Clipping of the Z coordinates can be disabled by setting the DepthClipEnable [Rasterizer State](pipeline-state.md#rasterizer) to FALSE.
Primitives that fall outside of the depth range are thus still rendered, but are given the value of the nearest limit of the viewport depth range.
Even when Z clipping is disabled, primitives must be clipped such that only w > 0 vertices result.
Coordinates coming in to clipping with infinities at x,y,z may or may not result in a discarded primitive.
Coordinates with NaN at x,y,z or w coming out of clipping are discarded.

<a id="conservative-clipping-interaction"></a>
<a id="clipping-interaction"></a>

When `DepthClipEnable` is `FALSE`, a primitive can extend beyond either depth plane (`z = 0` or `z = w`). With [conservative rasterization](#conservative-overview) enabled, the implementation has two choices for interpolating vertex attributes such as color or texture coordinates beyond that plane:

- Interpolate attributes as it would with conservative rasterization disabled.
- Use constant attribute values taken from a point where the primitive intersects that plane.

This choice affects only attribute interpolation outside `0 <= z <= w`. In either case, the [depth test](output-merger.md#depth-clamp) uses the depth value clamped to the viewport depth range.

The reason to allow disabling depth clip is that it causes problems for applications such as stencil shadows,
necessitating complex code to draw end-caps on geometry that exceeds the depth range. When Z clipping is disabled, primitives may not be
correctly depth-sorted at the pixel level, but this is unimportant for some applications (and can be dealt with via painter's algorithm).

There are no restrictions to the range of input vertex coordinates to clipping. Clipping operations are performed using at
least float32 precision, and accordingly NaNs and infinities are processed using the floating point rules.

Two additional mechanisms for slicing geometry against application defined planes are provided, similar to each other
in programming method but different in behavior:

(a) A method for clipping primitives against a plane at the rasterization level (i.e. allowing for
intersection within an individual primitive)

(b) A method for culling primitives if all vertices are on the "out" side of a plane.

These mechanisms, dubbed "Clip Distances" and "Cull Distances" respectively, are described below.

<a id="clip-distances"></a>

### Clip distances

To enable primitive setup / rasterizer to perform clipping against arbitrary planes
defined by the application, vertex component(s) can be identified as the
[System Interpreted Value](common-shader-internals.md#system-interpreted-values) `SV_ClipDistance`. When component(s) of
vertex Element(s) are identified this way, these values are each assumed to be a float32 signed distance to a plane.
Primitive setup only invokes rasterization on pixels for which the interpolated plane distance(s) are >= 0.

Multiple clip planes can be implemented simultaneously, by declaring multiple
component(s) of one or more vertex elements as the System Interpreted Value `SV_ClipDistance`.

When multisampling, implementations MUST clip against clip distances at subsample
resolution.

If a vertex has a clip distance of NaN, the primitives containing that vertex are discarded.

<a id="conservative-clip-distance-interaction"></a>
<a id="clip-distance-interaction"></a>

With [conservative rasterization](#conservative-overview), clip distances apply as they do for a fully covered fine pixel. Extrapolation can produce `w <= 0` even after vertex clipping. Implementations must guard against rasterizing such pixels when evaluating clip distances after perspective division.

<a id="cull-distances"></a>

### Cull distances

To enable rough primitive-level culling against arbitrary planes defined by
the application, vertex component(s) can be identified as [System Interpreted Value](common-shader-internals.md#system-interpreted-values) `SV_CullDistance`.
When component(s) of vertex Element(s) are given this label, these values are each assumed to be a float32
signed distance to a plane. For each plane, the rasterizer discards the primitive if all its vertices have a negative distance to that plane.

Multiple cull planes can be used simultaneously, by declaring multiple
component(s) of one or more vertex elements as the System Interpreted Value `SV_CullDistance`.

Since cullDistance culling can be done simply by looking at vertices, this can
be more efficient (though more coarse) than using clipDistances, which must be able to operate at rasterization level,
without having to enable a path in the Rasterizer for clipping within primitives.

If a vertex has a cull distance of NaN, that vertex counts as "out" (as if it is < 0).

<a id="clip-cull-budget"></a>

### Combined clip/cull distances

At most 8 components in at most 2 vertex elements may be defined as System
Interpreted Values "clipDistance" or "cullDistance".

For a given primitive with one or multiple components labeled as System Interpreted Value "cullDistance", the
rejection test (primitive rejected if all distances < 0) is applied using all vertices for each
cullDistance component, and if the primitive is rejected by any one or more
of the tests it is discarded.

After cullDistance processing is complete, for remaining primitives going into rasterization setup,
if there are one or multiple components labeled as System Interpreted Value "clipDistance", any region(s) of a primitive that result
in one or more of the clipDistances being < 0 after interpolation are not rasterized.

Inside the Pixel Shader it is valid to declare input Element(s) labeled as System Interpreted Values "clipDistance" and
"cullDistance", in which case the appropriately interpolated clip distances or cull distances show up,
as expected.

The interpolation mode [declared](dxbc.md#inst_vDCL_SV) by the Pixel Shader on any input v# register labeled as
System Interpreted Value "clipDistance" must be D3DINTERPOLATION_LINEAR. No such limitation exists for input v# registers
labeled as System Interpreted Value "cullDistance"; these can be interpolated any way into the Pixel Shader.

Note that clip/cull distances have no effect on GS stream output if it is active. The clip/cull can be thought of
as appearing after the stream output in the Pipeline.

<a id="perspective-divide"></a>

## Perspective divide

After clipping, position X,Y,Z coordinates and non-constant vertex attributes with interpolation mode linear (meaning with perspective), are divided by the position W value.

<a id="viewport-transform"></a>

## Viewport transformation

Viewports map vertex positions after the perspective divide into render target space, where the Y axis points down. A positive viewport height flips Y during this transformation. The application can bind [multiple viewports](#rssetviewports), but each primitive [selects one viewport](#viewport-selection).

<a id="pixel-coordinates"></a>

The origin is the upper-left corner of the render target. Each pixel spans one unit along each axis, with its center offset by `(0.5, 0.5)` from its upper-left corner. This aligns pixel centers with texel centers.

![CoordSystem](../archive/images/d3d11/D3D11_3_CoordSystem.png)

Viewport extents and depth endpoints are float32 values.

There is always an implicit scissoring by the Viewport x/y extents, orthogonal to other [Scissor](#scissor) state. In other words,
regardless of whether or not an implementation has a guard band in its clipper or not, rendering will never touch any area outside the
Viewport's x/y extents (except a small nondeterministic region that appears if the viewport left and top extents have fractional coordinates, discussed in the
[Viewport Range](#viewport-range) section).

Changing render targets does not automatically update viewports. See [Base graphics state](command-list-state.md#base-graphics).

Viewport scale is performed using float32 arithmetic according to the following formulas:

```text
X_rt = (X + 1) * Viewport.Width * 0.5 + Viewport.TopLeftX
Y_rt = (1 - Y) * Viewport.Height * 0.5 + Viewport.TopLeftY
Z_rt = Viewport.MinDepth + Z * (Viewport.MaxDepth - Viewport.MinDepth)
```

An additional effect of the Viewport is that in the [Output Merger](output-merger.md#depth-clamp), just before the final rounding of z to depth-buffer format before depth compare,
the z value is always clamped: `z = min(max(Viewport.MinDepth,Viewport.MaxDepth), max(min(Viewport.MinDepth,Viewport.MaxDepth),z))`, in compliance
with the [Floating Point Rules](numeric-and-data-rules.md#numeric-3-1) for min and max. This clamping occurs regardless of where z came from:
out of interpolation, or from z output by the Pixel Shader (replacing the interpolated value). Z input to the Pixel Shader is not clamped (since
the clamp described here occurs after the Pixel Shader).

<a id="viewport-range"></a>

### Viewport range and precision

Viewport MinDepth and MaxDepth must both be in the range [0.0f...1.0f],
and MinDepth must be less than or equal to MaxDepth unless `InvertedViewportDepthFlipsZSupported` is supported.

Viewport Width must be nonnegative. Height must be nonnegative unless `InvertedViewportHeightFlipsYSupported` permits a negative value.

The Rasterizer must [support](#rasterizer-precision) fixed-point x,y positions after Viewport
scale with 16.8 precision (approximately
[-32768…32767] range).
The application must specify `Width`, `Height`, `TopLeftX` and `TopLeftY` such that both endpoints on each axis satisfy these bounds:

-32768 <= Viewport.TopLeftX <= 32767

-32768 <= Viewport.Width + Viewport.TopLeftX <= 32767

-32768 <= Viewport.TopLeftY <= 32767

-32768 <= Viewport.Height + Viewport.TopLeftY <= 32767

The behavior of the implicit scissor to the viewport with fractional viewport extents is described in the [Scissor](#scissor) section (basically rounding X and Y to negative infinity to get integers).

Observe that when the viewport location is fractional, which results in rounding to determine the implicit scissor, there is effectively a non-deterministic zone of up to
1/2 pixel wide along the left and top edges within the scissor area, not covered by the viewport. Because it is optional for implementations to perform guard-band clipping to viewport extents,
and even if they do, implementations of it could vary, this means that rendering results in the non-deterministic zone will be some undefined combination of
background values and primitives that may or may not have been clipped off the zone.

If an application needs to avoid artifacts from this non-deterministic zone, one approach is to simply never use fractional viewport extents.
Another approach for fractional viewports with positive height, where the expanded viewport fits within the bounds above, is to always subtract 1 from the intended viewport TopLeftX and TopLeftY,
while adding 1 to the intended Viewport Width and Height, then defining the Scissor extents over the intended pixel area.
This will crop out the non-deterministic zone and allow fractional viewports that, for example, smoothly move the inside contents
(even though the extents are rounded), without any non-deterministic rendering.

<a id="inverted-viewports"></a>

### Inverted viewports

On devices supporting the respective inverted-viewport capability, a viewport can use negative height and/or reversed depth endpoints. Negative height flips the Y-axis interpretation.

Given a screen height `H`, then setting the viewport with `TopLeftY = H` and `Height = -H` maps the viewport-local origin to the _bottom_ left corner of the screen, with _up_ being in the negative Y direction.

Additionally, setting `MinDepth = 1`, `MaxDepth = 0` is valid. The interpretation remains the same, and `MinDepth` must still be in the range `[0, 1]`, but `MinDepth <= MaxDepth` is not required.

<a id="coordinate-snapping"></a>

## Coordinate snapping and precision

Consider a set of vertices going through the Rasterizer, after having gone through clipping, perspective divide and viewport scale.
Suppose that any further primitive expansion has been done (e.g. rectangular lines can be drawn
by implementations as 2 triangles, described later). After the final primitives to be rasterized have
been obtained, the x and y positions of the vertices are snapped to exactly n.8 fixed point integers. Any
front/back culling is applied (if applicable) after vertices have been snapped. Interpolation of pixel attributes is set up based on
the snapped vertex positions of primitives being rasterized.

<a id="rasterizer-precision"></a>

### Addressability and fractional precision

After [Viewport](#viewport-transform) scale has been applied (but before Scissor Test), positions are
converted to fixed-point, to evenly distribute precision across the RenderTarget range and to enable face
culling. The [Rasterizer](rasterization.md#rasterization) must support
16.8
(integer.fraction) fixed point precision for x and y. Particularly for the fractional part, the requirement is EXACTLY 8 bits.
This conversion is also subject to the rules specified in [float-to-fixed](numeric-and-data-rules.md#numeric-3-2-4-1), including round-to-nearest.

After the [Scissor Test](#scissor) has been applied, the number of pixels along a given RenderTarget axis (x or y) that must be addressable starting from
a base location is at least `2^15`.

The number of slices along the Array axis of a RenderTarget
that must be addressable starting from a base is at least `2^9`

<a id="position-range"></a>

### Valid position range

After Clipping, Perspective Divide and Viewport Scale have occurred, if the float32 x, y or z has
the value NaN, the primitive is discarded. No validation of w is done.

If x,y,z and w components of vertex position going into the Clip/Perspective Divide/Viewport Scale
are all within the range [-3.402823466e+34f,3.402823466e+34f], then Clip/Divide/Scale must never generate NaN or +-INF in position
components, though +-INF can be handled by the rasterizer cleanly (x/y clamped to the furthest representable position extent in the hardware).

The above range is intended to allow for some wiggle room for arithmetic in the Clip/Perspective Divide/Viewport Scale
while providing a reasonably large range of position values that are guaranteed to be stable.
Note that this guarantee means that if an implementation uses a Guard Band for x/y clipping, the size of the Guard Band
must be significantly narrower than the range described above, to ensure that Viewport Scale does not
produce INF.

<a id="scissor"></a>

## Scissor test

Scissor cuts out a rectangle in RenderTarget space where pixels are permitted to appear. Any pixel outside these extents is discarded. Multiple Scissor rectangles can be active simultaneously,
from which individual primitives can choose one (see [Selecting Viewport/Scissor](#viewport-selection)). Only one scissor rectangle can
ever apply to an individual primitive being rasterized, though this does not count the implied scissoring that is always applied to the [Viewport](#viewport-transform)'s
x/y extents.

Scissor extents are signed `LONG` coordinates in `D3D12_RECT`, with right/bottom excluded. Scissor testing cannot be disabled. See [Base graphics state](command-list-state.md#base-graphics).

The implicit scissor to the viewport (mentioned in the [Viewport](#viewport-transform) section) rounds the viewport X and Y extents to negative infinity.
This way the scissor extents are always integers. The rounding to derive scissor extents applies to the locations where the fractional
left/right/top/bottom edges would be after the float viewport transform. E.g. the viewport width and height cannot be rounded;
they must be added to unrounded TopLeftX and TopLeftY before rounding the resulting endpoints. For nonnegative height these are the right and bottom extents.

For a negative viewport height, the implicit vertical scissor is formed from the ordered Y endpoints: `floor(min(TopLeftY,TopLeftY+Height))` through `floor(max(TopLeftY,TopLeftY+Height))`, with the upper bound excluded.

<a id="output-dimensions"></a>

When all bound render target and depth/stencil views have the same width and height, the scissor region is implicitly intersected with the rectangle `{0, 0, width, height}`. A 1D render target is treated as a 2D render target with a height of 1.

When the [output views differ in width or height](output-merger.md#mismatching-output-dimensions), this implicit intersection does not occur. The application must ensure that the region defined by the viewport and scissor fits within every output view. Otherwise, behavior is undefined. Possible results include clipping to the smallest or largest output, GPU hangs or faults.

<a id="viewport-selection"></a>

## Viewport and render target selection

There are at most 16 viewport and scissor pairs. `SV_ViewportArrayIndex` selects a viewport and its paired scissor for a primitive. If the semantic is absent, the shader contribution is zero. [View instance locations](#view-locations) supply the base indices for view instancing. Values outside the supported 16-slot range select slot zero for rasterization. A pixel shader receiving the semantic sees its original, unclamped value. Slots not supplied by the corresponding [viewport](#rssetviewports) or [scissor](#rssetscissorrects) binding call are disabled.

Geometry shaders can supply `SV_ViewportArrayIndex` and `SV_RenderTargetArrayIndex`. Drivers must also support these outputs from a vertex shader feeding the rasterizer. `OPTIONS.VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation` reports whether the hardware supports these values natively. When FALSE, an implicit geometry shader inserted into the PSO provides emulation. Mesh shaders instead supply these values as [per-primitive attributes](amplification-and-mesh-shaders.md#primitive-attributes). For other shaders, the values come from the [leading vertex](vertex-processing.md#leading-vertex).

Every supported view instancing tier permits these shader outputs, whether the implementation is native or emulated. See [View instancing](pipeline-state.md#view-instancing).

Per-primitive VRS combined with multiple viewports or `SV_ViewportArrayIndex` also requires `OPTIONS6.PerPrimitiveShadingRateSupportedWithViewportIndexing`. See [VRS tiering](pixel-shaders.md#vrs-tiering).

<a id="render-target-selection"></a>

### Render target array selection

The rasterizer uses the 32-bit unsigned integer `SV_RenderTargetArrayIndex` from the [shader feeding the rasterizer](#viewport-selection) to select a slice for each primitive. This selection applies to Texture1D and Texture2D array views and Texture3D views, including cube faces exposed through a Texture2D array view.

If the shader does not supply `SV_RenderTargetArrayIndex`, its contribution to the array index is zero.

For slice selection, a 3D render target is treated as a 2D array with an array size given by `D3D12_TEX3D_RTV::WSize`.

The range supported for renderTargetArrayIndex must be enough to accommodate the [maximum resource array size](resources.md#texture-description). Mesh shaders may have a [narrower output range](amplification-and-mesh-shaders.md#render-target-array-index).

When all bound outputs have matching array sizes, an out-of-range index selects slice zero of each bound view. When the [bound render target and depth/stencil views have different array sizes](output-merger.md#mismatching-output-dimensions), an index outside the range of any view produces undefined results. If the pixel shader receives the index, it receives the original value without clamping.

Layer selection is relative to the bound render target and depth stencil views. The view instance location arithmetic below produces the indices used by these rasterizer lookups.

<a id="view-locations"></a>

### View instance locations

A part of the view instancing declaration is an array of view instance
locations of size equal to the view instance count. Each view instance
location specifies a viewport array index (which selects both a viewport
and paired scissor) and rendertarget array index to be used for the
view.

The shader feeding the rasterizer can output RenderTargetArrayIndex
and/or ViewportArrayIndex if desired (may or may not be dependent on
SV_ViewID). These get added to the view instance locations in the PSO's
view instancing declaration via 32 bit UINT arithmetic (which can wrap)
to determine the final location to send primitives. The resulting indices select viewports and render target array slices as described in [Viewport and render target selection](#viewport-selection).

If the shader will be dynamically selecting render target or viewport
array index, a scenario that can make sense for an application is to set
all the view instance locations in the PSO to the same values (such as
0), acting as uniform base value for all views.

<a id="culling"></a>

## Culling and facing

The [Rasterizer State](pipeline-state.md#rasterizer) FrontCounterClockwise governs whether clockwise primitives
are considered front- or back- facing, and the [Rasterizer State](pipeline-state.md#rasterizer) CullMode chooses
which primitives to cull, front, back or none. Culling of primitives is done after they are [snapped](#rasterizer-precision)
to fixed point during rasterization.

<a id="conservative-cull-state-interaction"></a>
<a id="cull-state-interaction"></a>

All cull modes apply with [conservative rasterization](#conservative-overview). A primitive’s facing can differ across resolutions or between conservative and ordinary rasterization. An application that must avoid this dependency can use `D3D12_CULL_MODE_NONE` and avoid reading `SV_IsFrontFace`.

<a id="degenerate-primitives"></a>

### Degenerate primitives

Zero area geometry is considered back facing.

For example, any lines drawn for a zero-area triangle in [wireframe mode](#fill-modes) inherit the triangle’s facing.

<a id="front-face"></a>

### Front face shader input

When a pixel shader declares `SV_IsFrontFace`, the rasterizer supplies this [system generated value](common-shader-internals.md#system-generated-values) for each primitive. In HLSL, it is a `bool` that is `true` for front-facing triangles and `false` for back-facing triangles.

Points and lines are front-facing, except that lines generated by [wireframe rasterization](#fill-modes) inherit the facing of the original triangle.

<a id="conservative-isfrontface-interaction"></a>
<a id="isfrontface-interaction"></a>

With conservative rasterization, `SV_IsFrontFace` reflects the [facing determined for that mode](#conservative-cull-state-interaction).

- In DXBC, the pixel shader [declares](dxbc.md#inst_vDCL_SV) `IsFrontFace` in one 32-bit unsigned input register component. The value is `0xFFFFFFFF` for front-facing primitives and `0x00000000` for back-facing primitives.
- In DXIL, `SV_IsFrontFace` occupies a scalar 32-bit integer element in the [pixel shader input signature](pixel-shaders.md#dxil-signatures). The shader reads it with [`LoadInput`](dxil.md#loadinput). The HLSL Boolean is `true` if the loaded value is nonzero.

<a id="fill-modes"></a>

## Fill modes

Triangles can be rasterized in one of two modes selected by the [Rasterizer State](pipeline-state.md#rasterizer) FillMode
as solid or wireframe.

<a id="conservative-fill-modes-interaction"></a>
<a id="fill-modes-interaction"></a>

[Conservative rasterization](#conservative-overview) requires `D3D12_FILL_MODE_SOLID`. Wireframe is invalid because it converts triangle edges to lines, for which conservative rasterization is not defined.

In solid mode, triangles are rasterized using the triangle rasterization rules below.

In wireframe mode, triangles are drawn using a line for each clipped original triangle edge reaching
the rasterizer, but drawing nothing for new edges introduced by the clipper. If [Depth Bias](#depth-bias) is
being performed, it is calculated once for each post-clip triangle (as in SOLID mode), added to each
vertex to be drawn as a line for the surviving clipped edges of the original triangle. The lines
are drawn using the selected [line mode](#line-mode-selection). Wireframe rendering of triangle strips
is no different than drawing each triangle independently in wireframe mode.

The IsFrontFace input to the Pixel Shader is set the same way for triangles drawn in wireframe mode
as it is for triangles drawn in solid mode (unlike normal lines, which set IsFrontFace to 0xFFFFFFFF).
This is also discussed in the [IsFrontFace](#front-face) section.

Only triangles reaching the rasterizer are affected by fill mode; line and point primitives reaching the
rasterizer are not affected at all.

<a id="depth-bias"></a>

## Depth bias

Biasing is constant for a given primitive, with the same value added to the z
for each vertex before interpolator setup.

Depth Bias is not applied to any point or line primitives, except for lines drawn in wireframe mode
as described in the [Fill Modes](#fill-modes) section.

<a id="floating-depth-bias"></a>
<a id="floating-and-dynamic-bias"></a>

The depth bias calculation converts the integer `DepthBias` in [`D3D12_RASTERIZER_DESC`](pipeline-state.md#d3d12-rasterizer-desc) to `FLOAT`. The [newer rasterizer descriptions](pipeline-state.md#versioned-rasterizer) and [`RSSetDepthBias`](#rssetdepthbias) accept `FLOAT` values directly.

```text
Rasterizer State defining Depth Biasing:
    FLOAT   DepthBias
    float   SlopeScaledDepthBias
    float   DepthBiasClamp

Formulas:

MaxDepthSlope = max(abs(dZ/dX),abs(dz/dy)) // approximation of max depth
                                           // slope for polygon

if( SlopeScaledDepthBias != 0 )
    SlopeScaledDepthBias = SlopeScaledDepthBias * MaxDepthSlope;
    // Above: only doing SlopeScaledDepthBias math when nonzero to avoid
    // a 0*INF = NaN scenario with edge-on wireframe triangles.

When UNORM Depth Buffer is at Output Merger:
    Bias = (float)DepthBias * r + SlopeScaledDepthBias

    Where r is the minimum representable value > 0 in the depth buffer
    format, converted to float32.

When Floating Point Depth Buffer at Output Merger:
    Bias = (float)DepthBias * 2^(exponent(max abs(z) in primitive) - r) +
            SlopeScaledDepthBias

    Where r is the number of mantissa bits in the floating point representation
    (excluding the hidden bit), e.g. 23 for float32.

Adding Bias to z:

if(DepthBiasClamp > 0)
    Bias = min(DepthBiasClamp, Bias)
else if(DepthBiasClamp < 0)
    Bias = max(DepthBiasClamp, Bias)
// else if DepthBiasClamp == 0, no clamping occurs

if ( (DepthBias != 0) || (SlopeScaledDepthBias != 0.) )
    z = z + Bias
```

> **Unresolved no-depth-buffer case:** The primary baseline also places rendering without a depth buffer in the UNORM branch, but defines its scale `r` only through a depth buffer format. The no-depth-buffer scale is unresolved in this draft; no zero, fixed-format or PSO format default is inferred.

The biasing formulas are performed with float32 arithmetic.

Depth Bias is disabled by setting both DepthBias and SlopeScaledDepthBias to zero, in which case the
depth value is unmodified. Note that this disables propagation of IEEE specials that may be generated
if the operation is performed even with zero DepthBias and SlopeScaledDepthBias values.

One of the artifacts with shadow buffer based
shadows is “shadow acne”, or a surface shadowing itself in a spotty way because of inexactness in computing
the depth of a surface from the shader to be compared against the depth of the same surface in the shadow buffer.
A way to alleviate this is to use DepthBias and SlopeScaledDepthBias when rendering a shadow buffer. The intent
is to push surfaces out enough when rendering a shadow buffer so that when compared against themselves via
shader-computed z during the shadow test, the comparison result is consistent across the surface,
and local-self-shadowing is avoided.

However, using DepthBias and SlopeScaledDepthBias alone introduces a few of its own artifacts, where an
extremely steep polygon causes the bias equation to explode, pushing the polygon extremely far away from the
originating surface in the shadow map. Consider a steep face, with respect to a light, that gets pushed away
extremely far in relation to the dimensions of the parent object by Depth Biasing. Suppose this face is surrounded
by shallower faces which the Bias equation pushed out much, much less. The resulting shadow map has a huge discontinuity,
which can cause holes in the shadow cast by one surface onto another
surface closer than the exploded faces. One way to help alleviate this particular problem is to use DepthBiasClamp,
which provides API settable upper bound (positive or negative) on the magnitude of z biasing.

<a id="interpolator-precision"></a>

## Interpolator setup

Attribute Interpolators follow the [Floating Point Rules](numeric-and-data-rules.md#numeric-3-1), including propagation of
NaN and handling of +/-INF. Interpolator setup is done based on vertex positions that have already been
converted (snapped) to whatever [fixed-point](#rasterizer-precision) representation is supported by the Rasterizer
(this is also stated in the [Coordinate Snapping](#coordinate-snapping) section).
This does mean that attributes are slightly moved, but avoids extrapolating attributes off the intended "gamut" of the primitive that
would happen if interpolators were set up before snapping positions for rasterization. Other than that, the input Z must exactly
match the fixed function interpolated Z (they are one and the same).

<a id="conservative-attribute-interpolation-interaction"></a>
<a id="attribute-interpolation-interaction"></a>
<a id="centroid-interpolation"></a>

Conservative rasterization also uses snapped vertices. Attributes can be extrapolated because a rasterized fine pixel counts as fully covered. [Centroid interpolation](pixel-shaders.md#centroid) gives the corresponding center result, including the coarse pixel center under coarse shading. For a degenerate triangle that rasterizes, all interpolated attributes use the values from vertex 0.

<a id="multisampling"></a>

## Multisampling

<a id="multisample-overview"></a>

### Coverage and shading frequency

Multisample antialiasing (MSAA) reduces geometric aliasing by retaining multiple coverage, depth/stencil and color samples per fine pixel. The [pixel shader invocation frequency](pixel-shaders.md#invocation) determines which samples share a shader result. Increasing the shading area does not combine their coverage or storage.

<a id="multisample-coverage"></a>

### Covered samples

For ordinary multisampling, the rasterizer tests the primitive at each sample location in each fine pixel. A sample can receive color only if it survives [coverage masking](pixel-shaders.md#input-coverage), [discard](pixel-shaders.md#helper-lanes) and [depth/stencil testing](pixel-shaders.md#execution-control). Blending operates per sample.

<a id="conservative-multisampling-interaction"></a>
<a id="multisampling-interaction"></a>

With [conservative rasterization](#conservative-overview), the rasterizer instead tests each fine pixel for overlap. All samples of a rasterized fine pixel are geometrically covered, regardless of their locations or the sample count. This applies independently to each fine pixel of a coarse pixel. The shader receives the [packed coverage mask](pixel-shaders.md#vrs-sv_coverage) for that group.

![MSAARast](../archive/images/d3d11/D3D11_3_MSAARast.png)

<a id="sample-frequency"></a>

### Sample-frequency rasterization

At sample frequency, each invocation can identify its sample by index. For [points](#point-state) and [quadrilateral lines](#line-sampling), coverage follows the triangle rules, but attribute interpolation depends on the primitive.

[Alpha-Antialiased Lines](#alpha-lines) and [Aliased Lines](#aliased-lines) are algorithms that inherently do not
deal with discrete sample locations within a pixel's area, and thus it is illegal/undefined to request Sample-Frequency
execution for these primitives, unless the sample count is 1, which is identical to Pixel-Frequency execution.

<a id="sample-patterns"></a>

### Standard and center sample patterns

For supported sample counts with standard patterns, `DXGI_SAMPLE_DESC::Quality` selects `D3D12_STANDARD_MULTISAMPLE_PATTERN` (`0xffffffff`) or `D3D12_CENTER_MULTISAMPLE_PATTERN` (`0xfffffffe`). Supported ordinary quality levels do not replace these special selectors. Standard patterns are defined for 1, 2, 4, 8 and 16 samples.

![MSAAGrid](../archive/images/d3d11/D3D11_3_MSAAGrid.png)

![MSAAPatterns_2_4](../archive/images/d3d11/D3D11_3_MSAAPatterns_2_4.png)

![MSAAPatterns_8_16](../archive/images/d3d11/D3D11_3_MSAAPatterns_8_16.png)

<a id="center-patterns"></a>

#### Overlapping center samples

The standard center sample patterns (D3D12_CENTER_MULTISAMPLE_PATTERN) that have more than one sample overlapping
at the center of the pixel have a couple of usage restrictions:

- (1) Sample-frequency Pixel Shader execution is undefined.

- (2) MSAA lines (lines drawn as quadrilaterals / 2 triangles) are undefined.

<a id="primitive-coverage"></a>

## Primitive coverage

<a id="conservative-ia-primitive-topology-interaction"></a>
<a id="ia-primitive-topology-interaction"></a>

When [conservative rasterization](#conservative-overview) is enabled, the application must not submit points or lines to the rasterizer. Doing so produces undefined behavior. Triangles require [solid fill](#fill-modes).

<a id="triangle-coverage"></a>

### Triangles

Any pixel sample locations which fall inside the triangle are drawn. An example with a single sample per pixel (at the center) is shown below.
If a sample location falls exactly on the edge of the triangle, the Top-Left Rule applies,
to ensure that adjacent triangles do not overdraw. The Top-Left rule is described below.

<a id="top-left-rule"></a>

#### Top-left rule

Top edge: If an edge is exactly horizontal, and it is above the other edges of the triangle in pixel space, then it is a "top" edge.

Left edge: If an edge is not exactly horizontal, and it is on the left side of the triangle in pixel space, then it is a "left" edge.
A triangle can have one or two left edges.

Top-Left Rule: If a sample location falls exactly on the edge of a triangle, the sample is inside the triangle if the edge is a
"top" edge or a "left" edge. If two edges from the same triangle touch the pixel center, then if both edges are "top" or "left"
then the sample is inside the triangle.

![TriRast](../archive/images/d3d11/D3D11_3_TriRast.png)

<a id="triangle-state"></a>

#### Triangle sampling state

The legacy `MultisampleEnable` state does not alter triangle coverage. Triangle samples follow the render target/sample pattern and the [multisample rules](#multisampling).

<a id="line-mode-selection"></a>

### Line mode selection

The line rasterization mode determines how the rasterizer computes coverage. [`D3D12_RASTERIZER_DESC2`](pipeline-state.md#versioned-rasterizer) selects the mode with `LineRasterizationMode`. Earlier descriptions use the two flags shown below.

| `LineRasterizationMode` | Coverage | `MultisampleEnable` | `AntialiasedLineEnable` |
|---|---|---|---|
| [`D3D12_LINE_RASTERIZATION_MODE_ALIASED`](#aliased-lines) | An infinitely thin line covers a pixel if it exits the pixel's diamond. | FALSE | FALSE |
| [`D3D12_LINE_RASTERIZATION_MODE_ALPHA_ANTIALIASED`](#alpha-lines) | The estimated coverage of a one-pixel-wide rectangle scales `SV_Target0.a`. | FALSE | TRUE |
| [`D3D12_LINE_RASTERIZATION_MODE_QUADRILATERAL_WIDE`](#quadrilateral-lines) | The rasterizer tests samples against a rectangle 1.4 pixels wide. | TRUE | Either |
| [`D3D12_LINE_RASTERIZATION_MODE_QUADRILATERAL_NARROW`](#narrow-quadrilateral) | The rasterizer tests samples against a rectangle 1 pixel wide. | N/A | N/A |

Narrow quadrilateral lines require `NarrowQuadrilateralLinesSupported` in [`D3D12_FEATURE_DATA_D3D12_OPTIONS19`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options19).

<a id="aliased-lines"></a>

### Aliased lines

Rasterization rules for infinitely-thin lines, with no antialiasing, are described below.

A line covers a pixel if the line exits the pixel's diamond test area while traveling from its start toward its end.

- For X-major lines (`-1 <= slope <= 1`, with positive Y downward), the diamond includes its lower-left and lower-right edges and bottom corner. It excludes its upper-left and upper-right edges and its top, left and right corners.
- For Y-major lines (all non-X-major lines), the same test applies except that the right corner is also included.
- A line strip draws no differently than the equivalent sequence of independent lines in the same direction.

![Aliased lines and line strips crossing pixel diamonds. Blue pixels are covered. Circles mark start and interior vertices, and squares mark end vertices.](images/aliased-lines.svg)

<a id="line-clipping"></a>

#### Line endpoints and clipping

One further implication of these line rasterization rules is that lines that are geometrically clipped to
the viewport extent may set one less pixel than lines that are rendered to a larger 2D extent
with the pixels outside the viewport discarded. (This is due to the handling of the line endpoints.)

Since geometric clip to the viewport is neither required nor disallowed, aliased line
rendering is allowed to differ in viewport-edge pixels due to geometric clipping.

<a id="alpha-lines"></a>

### Alpha-antialiased lines

The alpha-based antialiased rasterization of a line (defined by two end vertices)
is implemented as the visualization of a rectangle, with the line's two vertices centered on two
opposite "ends" of the rectangle, and the other two edges separated by a width (in D3D12 width is only 1.0f). No accounting
for connected line segments is done. The region of intersection of this rectangle with the RenderTarget is estimated by some
algorithm, producing "Coverage" values [0.0f..1.0f] for each pixel in a region around the line. The Coverage values are multiplied into the
Pixel Shader output `SV_Target0.a` (DXBC `o0.a`) value before the Output Merger Stage. Undefined results are produced if the PS does not output that alpha component.
D3D12 exposes no controls for the coverage filter used in this mode.

It is deemed that there is no single "best" way to perform alpha-based antialiased line rendering.
D3D12 adopts as a guideline the method shown in the diagram below. This method was derived empirically,
exhibiting a number of visual properties deemed desirable. Hardware need not exactly match this algorithm; tests against this
reference shall have "reasonable" tolerances, guided by some of the principles listed further below, permitting various hardware implementations and
filter kernel sizes. None of this flexibility permitted in hardware implementation, however, can be communicated up through D3D12 to applications,
beyond simply drawing lines and observing/measuring how they look.

![AALineRast](../archive/images/d3d11/D3D11_3_AALineRast.png)

The following is a listing of the "nice" properties that fall out of the above algorithm, which in general will be expected of hardware
implementations (admittedly many of which are likely difficult to test):

- Lines are "smooth", with minimal jagged edges or braiding.

- There is virtually no variation in intensity along a line, including during animation.

- There is virtually no moire patterning with close lines, including during animation.

- There is virtually no variation in intensity at junctions between line segments placed end-to-end.

- The total numerical contribution of a line to an image is virtually equal to the visible area of the line, regardless
of line orientation, except appropriately accounting for color variation along the line from shading. This stipulation is based
on using the Coverage multiplied into Pixel Shader o0.a (srcAlpha) in the following blend formula at the Output Merger: srcColor * srcAlpha + destColor * (1-srcAlpha).

Note that the wider the filter kernel an implementation uses, the blurrier the line,
and thus the more sensitive the resulting perceived line intensity is to display gamma. The reference implementation's kernel is quite large,
at 3x3 pixel units about each pixel.

<a id="quadrilateral-lines"></a>

### Quadrilateral lines

Wide quadrilateral lines take 2 endpoints and turn them into a simple rectangle with width 1.4f, drawn with triangles.
The attributes at each end of the line are duplicated for the 2 vertices at each end of the rectangle.

Wide mode retains the 1.4-pixel width chosen for aesthetic reasons in earlier versions of Direct3D.

This mode is not supported with center sample patterns (D3D12_CENTER_MULTISAMPLE_PATTERN)
where there is more than one sample overlapping the center of the pixel, in which case results of drawing this style of line are undefined. See [Overlapping center samples](#center-patterns).

<a id="narrow-quadrilateral"></a>

#### Narrow quadrilateral mode

Narrow quadrilateral mode draws quadrilateral lines with a width of 1.0.

<a id="line-sampling"></a>

### Sampling and line interpolation

Regardless of what the MSAA sample count is, when the MultisampleEnable state is **false**, the Pixel Shader executes based on non-MSAA rasterization rules for aliased or alpha-based AA lines.
This means that when the line covers a pixel, given these sample-pattern-agnostic line algorithms, all of the MSAA samples in the pixel are hit. Furthermore, for alpha-based AA lines
all samples receive an identical coverage alpha value.
If, however, the Pixel Shader requests [Sample-Frequency](#sample-frequency) operation when MultisampleEnable is false, line rasterization behavior is defined only in the trivial
case when sample count is 1, and left undefined for sample count > 1.

For quadrilateral lines, coverage is equivalent to that of two triangles forming a rectangle. [Sample-frequency](#sample-frequency) execution is defined for all sample counts, subject to the restrictions on [overlapping center samples](#center-patterns) and [forced sample counts](#forced-pattern-behavior). Attributes can vary along the length of the line but are constant across its width. Each sample-frequency invocation evaluates sample-interpolated attributes independently.

<a id="point-coverage"></a>

### Points

For the purpose of rasterization, a point is represented as a square of width 1 oriented to the RenderTarget.
Actual implementation may vary, but output behavior should be identical to what is described here.
The coordinate for a point identifies where the center of the square is located. Pixel coverage for points follows
Triangle Rasterization Rules, interpreted as though a point is composed of 2 triangles in a Z pattern, with attributes
duplicated at the 4 vertices. Cull modes do not apply to points.

<a id="point-state"></a>
<a id="point-sample-frequency-attributes"></a>

The rasterizer tests coverage at each sample location regardless of the `MultisampleEnable` setting.

Vertex attributes are constant across the square. At [sample frequency](#sample-frequency), the sample index and position can differ between invocations even though the vertex attributes do not.

![PointRast](../archive/images/d3d11/D3D11_3_PointRast.png)

<a id="target-independent"></a>

## Target-independent rasterization (TIR)

<a id="forced-sample-count"></a>

### Forced sample count

Overriding the Rasterizer sample count means defining the multisample pattern at the Rasterizer
independent of what [RenderTargetViews](binding.md#view-descriptions) (or [UnorderedAccessView](binding.md#buffer-uav)s) may be bound at the Output Merger (and their associated sample count / Quality Level).

The ForcedSampleCount state setting is part of the [rasterizer description](pipeline-state.md#rasterizer).

```text
    UINT ForcedSampleCount; // Valid values for Target Independent Rasterization (TIR): 0, 1, 4, 8, 16
                            // Valid values for UAV only render: 0, 1, 4, 8, 16
                            // 0 means don't force sample count.
```

Full target-independent rasterization support on feature level 11_1 requires the standard patterns for `ForcedSampleCount` values of 1, 4, 8 and 16, even if the device does not support those sample counts in render target or depth/stencil resources.

<a id="conservative-target-independent-rasterization-interaction"></a>
<a id="target-independent-rasterization-interaction"></a>

Target-independent rasterization does not support coarse shading. It supports [conservative rasterization](#conservative-overview). In that case all samples of the forced pattern are covered for each rasterized pixel.

<a id="forced-pattern-behavior"></a>

### Forced-pattern behavior

With `ForcedSampleCount > 0`, the selected sample pattern determines which pixels are candidates for shader invocation independently of the render target view (RTV) sample count.

- In the absence of a programmable position override, ForcedSampleCount identifies a Direct3D standard sample pattern of 1, 4, 8 or 16 samples (0 means no override). A matching [programmable sample pattern](#programmable-samples) replaces those default positions.

- If ForcedSampleCount is greater than 1, any RTVs that are bound while rendering must only have a single sample, otherwise rendering behavior is undefined.

- If `ForcedSampleCount` is 1, bound render target views can have any supported sample count. For multisampled render target views, the rasterizer uses one sample per pixel and the results of rasterization and pixel shading are broadcast to all samples of the pixel. `SampleMask` applies to the output samples.

- If a rendered primitive covers any samples in the ForcedSampleCount sample pattern, the pixel is a candidate for Pixel Shader invocation.

- Output sample locations have no bearing on whether a pixel is a candidate for Pixel Shader invocation.

- The application must not bind a depth/stencil view and must disable both depth and stencil testing. The pixel shader must not output depth. Otherwise, rendering behavior is undefined.

- With render target views bound, a candidate pixel gets one pixel-frequency invocation if any output sample is enabled by `SampleMask`. For rendering without output views, see [UAV-only forced-count rasterization](#uav-only) and [sample-frequency execution with no output views](#no-output-samples).

- Sample-frequency shader invocation cannot be requested, otherwise rendering results are undefined.

- Pixel Shader input coverage to the shader sees the primitive's coverage of the ForcedSampleCount sample pattern for the pixel.

- Pull-model attribute interpolation by sample index uses the standard pattern selected by `ForcedSampleCount`. With [programmable sample positions](#sample-shader-samplepos), evaluating attributes by sample index is undefined.

- The centroid interpolation algorithm doesn't take into account the SampleMask Rasterizer State, since the SampleMask is relevant to the output sample pattern only, not the ForcedSampleCount pattern.

- See [occlusion queries with forced sample counts](counters-queries-and-predication.md#occlusion).

<a id="forced-feature-levels"></a>

### Feature level differences

Feature Level 11_0 hardware supports ForcedSampleCount set to 1 (and any sample count for RTV) along with the described limitations (e.g. no depth/stencil).

On feature level 11_0 hardware with `ForcedSampleCount` set to 1, the application must not select quadrilateral lines (`MultisampleEnable` set to TRUE in the legacy descriptions). Feature level 11_1 hardware permits this combination. See [Line mode selection](#line-mode-selection).

<a id="uav-only"></a>

### UAV-only forced-count rasterization

[UAV](binding.md#buffer-uav)-only rendering with multisampling at the rasterizer is possible by keying off the
ForcedSampleCount state described earlier, with the sample patterns limited to 0, 1, 4, 8 and 16. (The UAVs themselves are not multisampled in terms of allocation.)
On the legacy forced-count path with ordinary PSO SampleDesc.Count at most 1, a ForcedSampleCount of 0 is equivalent to 1: single-sample rasterization.

On this forced-count path, shaders can request pixel-frequency invocation, but requesting sample-frequency invocation is invalid (produces undefined shading results). The [no-output PSO sample count path](#no-output-samples) permits sample-frequency execution.

The SampleMask Rasterizer State does not affect rasterization behavior at all here.

On Feature Level 11_0 hardware, ForcedSampleCount can be 0, 1, 4 and 8 with UAV only Rasterization. Feature Level 11_1 hardware additionally supports 16.

If the device does not support the specified `ForcedSampleCount` value, graphics pipeline state creation fails.

<a id="no-output-samples"></a>

## Sample-frequency execution with no output views

D3D12 allows `DXGI_SAMPLE_DESC::Count` to be > 1 when no render targets or depth stencil are bound (`NumRenderTargets == 0` and `DSVFormat == DXGI_FORMAT_UNKNOWN`). With that sample count and `ForcedSampleCount == 0`, multisample rasterization is similar to rasterization with `ForcedSampleCount > 1`, except that sample-frequency pixel shader execution is allowed and well-defined. `DXGI_SAMPLE_DESC::Quality` must be 0 or `D3D12_STANDARD_MULTISAMPLE_PATTERN`. When programmable sample positions are set on the command list, those sample positions are used by this type of rendering as well.

The following interactions with `ForcedSampleCount` apply:
* If `DXGI_SAMPLE_DESC::Count` > 1, `ForcedSampleCount` must be 0 or 1. A value of 1 selects single-sample rasterization and prohibits sample-frequency execution.
* If `DXGI_SAMPLE_DESC::Count` == 1, `ForcedSampleCount` may be larger, and the [target-independent rasterization](#target-independent) rules apply.

`OPTIONS19.SupportedSampleCountsWithNoOutputs` supplies the [supported counts](#no-output-reporting), using the [pipeline no-output sample count encoding](pipeline-state.md#no-output-samples).

<a id="programmable-samples"></a>

## Programmable sample positions

[SetSamplePositions](#setsamplepositions) replaces the default sample locations within a pixel with positions supplied by the application.

[`OPTIONS2.ProgrammableSamplePositionsTier`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options2) determines which patterns the application can set. Tier 0 has no programmable positions. Tier 1 accepts one repeated pixel pattern and 2x/4x/8x sample counts. Tier 2 accepts one or four pixel patterns and additionally allows 1x/16x, subject to the total of at most 16 programmed positions.

For a four-pixel pattern, the application must supply all samples of the upper-left pixel first, followed by those of the upper-right, lower-left and lower-right pixels, in that order. The pattern repeats over render target or viewport coordinates aligned to even pixel coordinates. Within each pixel, the order determines [centroid sampling priority](pixel-shaders.md#centroid).

<a id="programmed-sample-positions"></a>

`SetSamplePositions` defines the sample locations of each fine pixel. Grouping fine pixels for shading does not change the pattern or its alignment. With programmed positions, VRS Tier 1 may fall back to fine shading. VRS Tier 2 guarantees the requested rate for [supported combinations](pixel-shaders.md#vrs-grid).

<a id="sample-position-coordinates"></a>

### Position coordinates

Sample positions have the origin (0,0) at the pixel center.

X spans [-8..7], left to right.

Y spans [-8..7], top to bottom.

So the right and bottom edges of a pixel are not reachable by samples
(the neighboring pixels get them). Positions outside this range are
invalid.

Integer position values represent 1/16ths of a pixel. So for example
integer position (-8,4) means (-0.5,0.25) in floating point.

<a id="sample-shader-samplepos"></a>

### Shader sample position queries

On a surface rendered with programmable sample positions, [DXBC `samplepos`](dxbc.md#inst_SAMPLEPOS) and the DXIL operations [`Texture2DMSGetSamplePosition`](dxil.md#texture2dmsgetsampleposition) and [`RenderTargetGetSamplePosition`](dxil.md#rendertargetgetsampleposition) return undefined results. Applications must pass coordinates into their shader manually if needed.

Similarly, [evaluating attributes by sample index](pixel-shaders.md#pull-bounds) is undefined with programmable sample positions.

<a id="sample-clear-rendertarget"></a>

### Clear RenderTarget

Sample positions are ignored when clearing an RT.

<a id="sample-draw-using-rendertarget"></a>

### Draw using RenderTarget

Sample positions can be changed between rendering to an RT via separate
draws, whether for separate areas of the RT or even rendering to the
same pixels. At any given draw, the current sample locations dictate the
semantics, and whatever colors happen to be in the RT get used as the
colors for the current sample locations (even if the colors got there
from being rendered with different sample locations).

<a id="sample-clear-depthstencil"></a>

### Clear DepthStencil

Sample positions set at time of clearing of the *depth* portion of a
depth/stencil surface must be configured consistently with future
rendering to the cleared portion of the surface, and the contents of any
uncleared region become undefined if they contain content that was
produced with a different sample pattern.

Sample positions set at time of clearing of the *stencil* portion of a
depth/stencil are ignored.

<a id="sample-draw-using-depthstencil"></a>

### Draw using DepthStencil

When a draw reads or writes a depth/stencil surface, the application must ensure that the current sample positions match those used at the previous clear of the region being rendered.

To use different sample positions, the application must first clear the region to be rendered. For the effect on uncleared depth data, see [Clear DepthStencil](#sample-clear-depthstencil).

*Implementations may store plane equations for depth as an optimization,
evaluating the plane equations to produce specific depth values when the
application issues a read. Only the rasterizer and Output Merger's
depth/stencil portion are required to be able to correctly sample at
programmed sample locations when reading/writing Depth. Any other read
or write of a depth buffer that has been rendered with programmed sample
positions may ignore the programmed locations and instead sample at the
standard/default sample positions.*

<a id="sample-resolve-rendertarget"></a>

### Resolve RenderTarget

Sample positions are ignored when using the [resolve](resource-operations.md#resolve-commands) APIs on
RenderTargets. These APIs simply operate on stored color values.

<a id="sample-resolve-depthstencil"></a>

### Resolve DepthStencil

Currently set sample positions at calls to [resolve APIs](resource-operations.md#resolve-commands) on the depth
portion of depth/stencil surfaces must match the sample positions used
when previously writing to the area being resolved.

Currently set sample positions at calls to [resolve APIs](resource-operations.md#resolve-commands) on the stencil
portion of depth/stencil surfaces are ignored. Just like RenderTarget
resolves, stencil resolves just operate on the stored values.

<a id="sample-copy-rendertarget"></a>

### Copy RenderTarget

Sample positions are ignored when using RenderTarget data as input to
[copy operations](resource-operations.md#copy-commands), regardless of full or partial copy.

<a id="sample-copy-depthstencil-full-subresource"></a>

### Copy DepthStencil (Full Subresource)

Full subresource DepthStencil copies require sample
positions to be set, matching content in the source. Not all
implementations need this, but the API simply requires this uniformly.
On some hardware the implementation details in the source surface (such
as stored plane equations for depth values) transfer to the destination.
So if the destination content is subsequently drawn to, the sample
positions originally used to generate the source content need to be used
with the destination surface. The API requires this on all hardware for
consistency even if it may only apply to some.

<a id="sample-copy-depthstencil-partial-subresource"></a>

### Copy DepthStencil (Partial Subresource)

Partial depth/stencil copies require [programmable sample position support](resource-operations.md#copytextureregion).

Partial subresource copies of the *depth* portion of
DepthStencil require sample positions to be set, matching content in the
source, similar to full resource copies. If any content in affected
destination subresources is only partially covered by the copy, the
contents of the uncovered portion within those subresources become
undefined unless all of it was generated using the same sample positions
as the copy source.

Partial subresource copies of the *stencil* portion of
DepthStencil ignore the currently set sample positions and it doesn't
matter what sample positions were used to generate content for any other
areas of the destination buffer not covered by the copy -- those
contents remain valid.

<a id="sample-transitioning-out-of-depth_read-or-depth_write-state"></a>
<a id="transitioning-out-of-depth_read-or-depth_write-state"></a>
<a id="sample-transitioning-out-of-render_target-state"></a>
<a id="transitioning-out-of-render_target-state"></a>

<a id="regional-decompression"></a>

### Transitions and regional decompression

[Depth transitions](synchronization.md#transition-sample-positions) require the pattern that generated the depth data. Color decompression ignores the pattern.

The application can request decompression of a rectangle into a separate, possibly smaller resource with [ResolveSubresourceRegion](resource-operations.md#resolvesubresourceregion) in [DECOMPRESS mode](resource-operations.md#resolve-modes). For depth content, the application must set the sample positions used to generate the source content. The application can then transition the destination to the desired state.

<a id="conservative"></a>

## Conservative rasterization

D3D12 uses overestimated conservative rasterization. Underestimated conservative rasterization identifies only pixels fully covered by a primitive. D3D12 exposes that information through [inner coverage](#conservative-innercoverage).

Conservative Rasterization implementations are allowed to produce false
positives, meaning they incorrectly decide that pixels are covered. This
can happen due to implementation-specific details like primitive growing
or snapping error inherent in the fixed-point vertex coordinates used in
rasterization. The reason false positives (with respect to fixed point
vertex coordinates) are valid is because some amount of false positives
are needed to allow an implementation to do coverage evaluation against
post-snapped vertices (i.e. vertex coordinates that have been converted
from floating point to the 16.8 fixed-point used in the Rasterizer), but
honor the coverage produced by the original floating point vertex
coordinates. Beyond that, implementations are encouraged to reduce the
number of false positives as much as possible. Limits on false positives
are detailed in [Uncertainty regions](#conservative-rasterization-rules-interaction).

Conservative Rasterization implementations must never produce false
negatives with respect to the floating-point vertex coordinates for
non-degenerate post-snap primitives: if any part of a primitive overlaps
any part of a pixel, then that pixel must be rasterized.

Triangles that are degenerate (duplicate indices in an index buffer or
collinear in 3D), or become degenerate after fixed-point conversion
(collinear vertices in the Rasterizer), may or may not be culled; both
are valid behaviors. However, Tier 2 and above require an implementation
to never produce false negatives with respect to the floating-point
vertex coordinates and therefore they must rasterize degenerates, with
the exception that triangles with duplicate indices in an index buffer
may be culled (some hardware automatically discards triangles with
duplicate indices and this case is not considered useful enough to force
a hardware change). Degenerate triangles must be considered back facing,
so if a specific behavior is required by an application, it can use
back-face culling or the IsFrontFace System Generated Value. Degenerate
triangles must use the values assigned to Vertex 0 for all interpolated
values.

<a id="conservative-rasterization-rules-interaction"></a>
<a id="rasterization-rules-interaction"></a>

### Uncertainty regions

In conservative rasterization, the ordinary rasterization rules apply except for the [Top-Left Rule](#top-left-rule) and [input coverage](#conservative-inputcoverage-interaction). The rasterizer must use 16.8 fixed-point precision.

Pixels that would not be covered if hardware was using full floating
point vertex coordinates may only be included if they are within an
uncertainty region no larger than half a pixel in the fixed point domain.
Note that this requirement prevents sliver
triangles from extending further than necessary.

A similar valid uncertainty region applies to InnerCoverage as well, but
it is tighter since no implementations require a larger uncertainty
region for this case. See [InnerCoverage](#conservative-innercoverage).

Inner and outer uncertainty regions must be greater than or equal to the
size of half the subpixel grid, or 1/512 of a pixel, in the fixed point
domain. This is the minimum valid uncertainty region. 1/512 comes from
the 16.8 fixed point Rasterizer coordinate representation and the
round-to-nearest rule that applies when converting floating point vertex
coordinates to 16.8 fixed point coordinates. 1/512 can change if the
Rasterizer precision changes.

When an edge or corner of a primitive falls along the edge or corner of a pixel, the
application of the [Top-Left Rule](#top-left-rule) is implementation-specific (with the
exception of implementations using the minimum uncertainty region).
However, for implementations that support degenerate triangles, a
degenerate triangle along an edge or corner must cover at least one
pixel; so nothing falls through the cracks.

If an implementation implements this
minimum uncertainty region, then they must follow the Top-Left Rule when
an edge or corner of the uncertainty region falls along the edge or
corner of a pixel. The clipped edges of the uncertainty region should be
treated as the closest vertex, meaning that it counts as two edges: the
two that join at the associated vertex. Top-Left Rule is required when
the minimum uncertainty region is used because if it is not, then a
Conservative Rasterization implementation would fail to rasterize pixels
that could be covered when Conservative Rasterization mode is disabled.

The included diagram illustrates a valid outer uncertainty region
produced by sweeping a square around the edges of the primitive in the
fixed point domain (i.e. the vertices have been quantized by the 16.8
fixed point representation). The dimensions of this square are based on
the valid outer uncertainty region size: for the 1/2 of a pixel, the
square is 1 pixel in width and height, for 1/512 of a pixel, the square
is 1/256 of a pixel in width and height. The green triangle represents a
given primitive, the red dotted line represents the bound on
Overestimated Conservative Rasterization, the solid black squares
represent the square that is swept along the primitive edges, and the
blue checkered area is the outer uncertainty region:

![consras1](../images/conservativerasterization/consras1.png)

<a id="conservative-tiers"></a>

### Tiered support

<a id="conservative-tier-1"></a>

#### Tier 1

This tier captures use cases that don't rely on degenerates being
rasterized or inner coverage.

Conservative Rasterization behaves as defined above.

<a id="conservative-tier-2"></a>

#### Tier 2

This tier captures use cases that rely on degenerates being rasterized,
such as voxelization.

Conservative Rasterization behaves as defined above, with these additional requirements:

<a id="conservative-degenerate-triangle-culling"></a>

##### Degenerate Triangle Culling

Conservative Rasterization must not fail to rasterize pixels that would
be rasterized with full floating point vertex coordinates in the
Rasterizer (note that (especially post-snap) degenerate culling prevents
this from being true).

Therefore, degenerate triangles **must not be culled**, with the
exception that triangles with duplicate indices may be culled.

Note that degenerate triangles must be back-facing, so if a specific
behavior is required by an application, it can use back-face culling or
the IsFrontFace System Generated Value.

<a id="conservative-smaller-outer-uncertainty-region"></a>

##### Smaller Outer Uncertainty Region

Pixels that would not be covered if hardware was using floating point
vertex coordinates must only be included if they are within an outer
uncertainty region no larger than the size of the subpixel grid, or 1/256
of a pixel as the Rasterizer exists today, in the fixed point domain.
1/256 comes from the 16.8 fixed point Rasterizer coordinate
representation, which can change if the Rasterizer precision changes.
This uncertainty region is enough to account for snapping error caused
by the conversion of floating point vertex coordinates to fixed point
vertex coordinates in the Rasterizer. Note that this requirement
prevents sliver triangles from extending further than necessary.

The previously included outer uncertainty region diagram illustrates
this smaller valid outer uncertainty region when the swept square
measures 1/128 of a pixel in width and height.

<a id="conservative-tier-3"></a>

#### Tier 3

This tier captures use cases that require inner input coverage, such as
occlusion culling.

Conservative Rasterization behaves as defined above (including previous tier requirements), with these additional
requirements:

<a id="conservative-inner-conservative-coverage-system-generated-value"></a>

##### Inner-Conservative Coverage System Generated Value

InnerCoverage System Generated Value is **required**.

---

<a id="conservative-query-interaction"></a>
<a id="query-interaction"></a>

### Query results

For a conservatively rasterized pixel, D3D12 queries must behave as they
do when Conservative Rasterization is not enabled when all samples are
covered.

Pixel shader invocation counts follow the [pipeline statistics definition](counters-queries-and-predication.md#pipeline-statistics).

### Coverage masks

Conservative rasterization determines coverage per fine pixel. It can be used with [target-independent rasterization](#target-independent) or with [coarse shading](pixel-shaders.md#vrs-grid). On VRS Tier 1 an implementation may fall back to fine shading. VRS Tier 2 supports conservative rasterization at the requested rate for supported combinations.

<a id="conservative-inputcoverage-interaction"></a>
<a id="inputcoverage-interaction"></a>

<a id="input-coverage"></a>

For each rasterized fine pixel, the low *N* bits of geometric coverage are set before masking. *N* is the rasterization sample count, including any [forced count](#forced-pattern-behavior). With [no output views](#no-output-samples) and `ForcedSampleCount == 0`, use the PSO sample count. Each uncovered fine pixel contributes zero. With coarse shading the rasterizer [packs these contributions](pixel-shaders.md#vrs-sv_coverage) after masking.

<a id="conservative-samplemask-interaction"></a>
<a id="samplemask-interaction"></a>

<a id="sample-mask"></a>

For example, with ordinary 4x MSAA and `SampleMask` set to `0x5`, a conservatively rasterized fine pixel contributes `0x5` to input coverage, not `0xF`. The sample mask does not affect the [inner coverage](#conservative-innercoverage) classification.

<a id="conservative-helper-pixel-interaction"></a>
<a id="helper-pixel-interaction"></a>

[Helper invocations](pixel-shaders.md#helper-lanes) report the same input coverage as other invocations. A helper with no geometric coverage receives zero.

<a id="conservative-output-coverage-interaction"></a>
<a id="output-coverage-interaction"></a>

<a id="output-coverage"></a>

The shader can suppress individual samples of a conservatively rasterized fine pixel using [output coverage](pixel-shaders.md#output-coverage). With coarse shading, each fine pixel has its own group of bits in that mask.

<a id="conservative-innercoverage"></a>
<a id="innercoverage"></a>

### Inner coverage

`SV_InnerCoverage` reports which fine pixels are guaranteed to lie entirely inside the primitive. This 32-bit system generated value encodes the result differently for fine and coarse shading.

`SV_InnerCoverage` requires Shader Model 5.0 or later and conservative rasterization Tier 3. On lower conservative rasterization tiers, the runtime fails pipeline creation if the shader uses this input.

A pixel shader can read either [`SV_Coverage`](pixel-shaders.md#input-coverage) or `SV_InnerCoverage`, but not both.

With fine shading, bit 0 is set if the pixel is guaranteed fully covered. In that case the other bits are undefined. Otherwise the entire value is zero.

<a id="conservative-vrs"></a>
<a id="coarse-shading-interaction"></a>

With coarse shading, use the [coverage mask layout](pixel-shaders.md#vrs-sv_coverage). Set every bit of a fine pixel’s group when that pixel is guaranteed fully covered. Clear every bit of the group otherwise, including for partially covered and uncovered fine pixels.

For example, at 2x2 with 4x MSAA, if only the upper-left fine pixel is guaranteed fully covered, `SV_InnerCoverage` is `0xF000`. Testing bit 0 alone would miss that pixel.

The full-coverage test must account for snapping error at resolutions greater than or
equal to the resolution at which the current Draw is operating. There
must not be false positives (setting InnerCoverage bits when the pixel
is not fully covered for any snapping error at resolutions greater than
or equal to the resolution at which the current Draw is operating), but
false negatives are allowed. Said another way, the implementation must
not incorrectly identify pixels as fully covered that would not be with
full floating point vertex coordinates in the Rasterizer.

Pixels that would be fully covered if hardware was using full floating
point vertex coordinates may only be omitted if they intersect the inner
uncertainty region, which must be no larger than the size of the
subpixel grid, or 1/256 of a pixel, in the fixed point domain. Said
another way, pixels entirely within the inner boundary of the inner
uncertainty region must be marked as fully covered. The inner boundary
of the uncertainty region is illustrated in the diagram below by the
bold black dotted line. 1/256 comes from the 16.8 fixed point Rasterizer
coordinate representation, which can change if the Rasterizer precision
changes. This uncertainty region is enough to account for snapping error
caused by the conversion of floating point vertex coordinates to fixed
point vertex coordinates in the Rasterizer.

The same 1/512 minimum uncertainty region requirements defined in
[Uncertainty regions](#conservative-rasterization-rules-interaction) apply here as well.

The included diagram illustrates a valid inner uncertainty region
produced by sweeping a square around the edges of the primitive in the
fixed point domain (i.e. the vertices have been quantized by the 16.8
fixed point representation). The dimensions of this square are based on
the valid inner uncertainty region size: for 1/256 of a pixel, the
square is 1/128 of a pixel in width and height. The green triangle
represents a given primitive, the bold black dotted line represents the
boundary of the inner uncertainty region, the solid black squares
represent the square that is swept along the primitive edges, and the
orange checkered area is the inner uncertainty region:

![consras2](../images/conservativerasterization/consras2.png)

Inner coverage does not change which samples can be updated. A partially covered fine pixel contributes zero to `SV_InnerCoverage` but can still receive writes.

DXBC declares the dedicated scalar input with [`dcl_input vInnerCoverage`](dxbc.md#coverage-inputs). DXIL reads the value with [`InnerCoverage`](dxil.md#innercoverage) outside the input signature (`NotInSig`).

The InnerCoverage bitfield is not affected by depth/stencil tests, nor
is it ANDed with the SampleMask Rasterizer state.

This input is only valid in Conservative Rasterization mode. That is to
say, when Conservative Rasterization is not enabled, InnerCoverage
produces an undefined value.

Pixel Shader invocations caused by the need for Helper Pixels, but
otherwise not covered by the primitive, must have the InnerCoverage
register set to 0.

<a id="conservative-depthstencil-test-interaction"></a>

<a id="interpolation-depth-and-clipping"></a>
<a id="depthstencil-test-interaction"></a>

### Depth and stencil testing

Depth and stencil testing treats all samples of a conservatively rasterized fine pixel as geometrically covered. A sample outside the primitive can therefore reach the fixed-function depth test with an extrapolated depth. The usual [viewport depth clamp](output-merger.md#depth-clamp) applies.

With conservative rasterization, [early depth culling](pixel-shaders.md#early-rejection-as-an-optimization) has undefined behavior. Under default testing, a pixel shader can clamp its input depth to the primitive's minimum and maximum depth and write the result to `SV_Depth`. This arbitrary depth export requires the implementation to disable early depth culling. With [forced early tests and updates](pixel-shaders.md#early-depth-stencil), testing and writes precede shading and the shader's depth output is ignored.

<a id="rasterizer-state"></a>
<a id="state-and-capabilities"></a>

## Capabilities

| Contribution | Capability |
|---|---|
| Inverted viewport height | [`OPTIONS13.InvertedViewportHeightFlipsYSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options13) |
| Inverted viewport depth | [`OPTIONS13.InvertedViewportDepthFlipsZSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options13) |
| Dynamic depth bias | [`OPTIONS16.DynamicDepthBiasSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options16) |
| `D3D12_RASTERIZER_DESC2` | [`OPTIONS19.RasterizerDesc2Supported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options19) |
| Narrow quadrilateral lines | [`OPTIONS19.NarrowQuadrilateralLinesSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options19) |
| Conservative rasterization | [`OPTIONS.ConservativeRasterizationTier`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) |
| Programmable sample positions | [`OPTIONS2.ProgrammableSamplePositionsTier`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options2) |
| Mismatched output dimensions | [`OPTIONS19.MismatchingOutputDimensionsSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options19) |
| Sample counts without output views | [`OPTIONS19.SupportedSampleCountsWithNoOutputs`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options19) |

These are [CheckFeatureSupport](devices-and-capabilities.md#id3d12device-checkfeaturesupport) results in the corresponding `D3D12_FEATURE_DATA_D3D12_OPTIONS*` structures.

<a id="viewport-state"></a>

## Supporting API types

<a id="d3d12-viewport"></a>

### D3D12_VIEWPORT

```cpp
typedef struct D3D12_VIEWPORT
{
    FLOAT TopLeftX;
    FLOAT TopLeftY;
    FLOAT Width;
    FLOAT Height;
    FLOAT MinDepth;
    FLOAT MaxDepth;
} D3D12_VIEWPORT;
```

<a id="d3d12-rect"></a>

### D3D12_RECT

```cpp
typedef struct tagRECT {
  LONG left;
  LONG top;
  LONG right;
  LONG bottom;
} RECT, *PRECT, *NPRECT, *LPRECT;
```

```cpp
typedef RECT D3D12_RECT;
```

<a id="d3d12-sample-position"></a>

### D3D12_SAMPLE_POSITION

```cpp
typedef struct D3D12_SAMPLE_POSITION
{
    INT8 X;
    INT8 Y;
} D3D12_SAMPLE_POSITION;
```

<a id="rasterizer-apis"></a>

## Rasterizer binding APIs

<a id="rssetviewports"></a>

### ID3D12GraphicsCommandList::RSSetViewports

#### Declaration

```cpp
void RSSetViewports(
        UINT NumViewports,
        const D3D12_VIEWPORT* pViewports
        );
```

#### Behavior

Bind an array of viewports to the rasterizer stage of the pipeline.

#### Parameters

`NumViewports`

[in] Number of viewports to bind. The range of valid values is 0 through 16 inclusive.

[`pViewports`](#d3d12-viewport)

[in] The application must supply `NumViewports` viewport descriptions. See [Viewport range and precision](#viewport-range).

<a id="return-values"></a>

#### Recording and state

All viewports must be set atomically as one operation. Any viewports not defined by the call are disabled.

This setter is permitted inside and outside a render pass. Bundles inherit the parent's viewports without setting them. See [Base graphics state](command-list-state.md#base-graphics) and [Viewport and render target selection](#viewport-selection).

<a id="rssetscissorrects"></a>

### ID3D12GraphicsCommandList::RSSetScissorRects

#### Declaration

```cpp
void RSSetScissorRects(
        UINT NumRects,
        const D3D12_RECT* pRects
        );
```

#### Behavior

Binds an array of scissor rectangles to the rasterizer stage.

#### Parameters

`NumRects`

[in] The number of scissor rectangles to bind, from 0 through 16 inclusive.

[`pRects`](#d3d12-rect)

[in] The application must supply `NumRects` [scissor rectangles](#scissor).

<a id="return-values-1"></a>

#### Recording and state

All scissor rectangles must be set atomically as one operation. Any scissor rectangles not defined by the call are disabled.

This setter is permitted inside and outside a render pass. Bundles inherit the parent's scissors without setting them. See [Base graphics state](command-list-state.md#base-graphics) and [Viewport and render target selection](#viewport-selection).

<a id="rssetdepthbias"></a>

### ID3D12GraphicsCommandList9::RSSetDepthBias

#### Declaration

```cpp
void RSSetDepthBias(
        FLOAT DepthBias,
        FLOAT DepthBiasClamp,
        FLOAT SlopeScaledDepthBias
    );
```

#### Behavior

Changes the current `DepthBias`, `DepthBiasClamp` and `SlopeScaledDepthBias` for subsequent draws. The selected PSO must permit dynamic depth bias, using `D3D12_PIPELINE_STATE_FLAG_DYNAMIC_DEPTH_BIAS`, and the device must support `OPTIONS16.DynamicDepthBiasSupported`.

#### Parameters

`DepthBias`

[in] Float constant bias value used by the [depth bias equation](#depth-bias).

`DepthBiasClamp`

[in] Signed clamp on the calculated bias; zero disables bias clamping.

`SlopeScaledDepthBias`

[in] Coefficient multiplied by the maximum depth slope when nonzero.

<a id="return-values-2"></a>

#### Recording and state

The call is permitted inside and outside a render pass. A bundle executes under its parent's [render pass context](command-list-state.md#render-pass). Bundle changes persist on return. [Setting a PSO again](command-list-state.md#dynamic-application-state) restores its described bias values even when its dynamic flag is present.

<a id="setsamplepositions"></a>

### ID3D12GraphicsCommandList1::SetSamplePositions

#### Declaration

```cpp
void SetSamplePositions(
        UINT NumSamplesPerPixel,
        UINT NumPixels,
        D3D12_SAMPLE_POSITION* pSamplePositions
        );
```

#### Behavior

This method configures the sample positions used by subsequent draw, copy, resolve, and similar operations.

The setter requires programmable sample position Tier 1 or Tier 2 support, including for the `SetSamplePositions(0,0,NULL)` reset. Calling it on a device without Tier 1 support causes device removal.

The application must use either the explicit reset or a valid custom pattern.

`SetSamplePositions(0,0,NULL)` restores default positions.

#### Parameters

`NumSamplesPerPixel`

[in] For a custom pattern, the application must specify 1, 2, 4, 8 or 16 samples per pixel, subject to the [supported tier](#programmable-samples). The number of samples must match the effective PSO/forced sample count at draw time, otherwise the behavior is undefined.

`NumPixels`

[in] For a custom pattern, `NumPixels` must be 1 or 4. A value of 1 repeats one pattern for every pixel. A value of 4 requires Tier 2 and repeats a 2×2 grid of patterns aligned to even coordinates in render target or viewport space.

`NumPixels * NumSamplesPerPixel` must not exceed 16. For four pixels, `NumSamplesPerPixel` must not exceed 4.

[`pSamplePositions`](#d3d12-sample-position)

[in] For a custom pattern, the application must supply `NumPixels * NumSamplesPerPixel` positions in [pixel order](#programmable-samples). Each coordinate must be in the range [−8, 7] in [sixteenths of a pixel](#sample-position-coordinates).

If centroid interpolation is used during rendering, the order of positions for each pixel determines centroid-sampling priority. When the centroid rule selects a covered sample, the first covered sample in the order specified is chosen. This priority does not replace the [full-coverage pixel center exception](pixel-shaders.md#centroid).

<a id="return-values-3"></a>

#### Recording and state

Bundles inherit the pattern and changes persist on return. See [Sample positions](command-list-state.md#sample-positions).

The setter is permitted inside and outside render passes, including under the parent's [render pass context](command-list-state.md#render-pass) when called from a bundle.

<a id="driver"></a>
<a id="driver-responsibilities-and-validation-boundaries"></a>

## Driver responsibilities

<a id="no-output-reporting"></a>

### Sample count reporting with no output views

For Feature Level 11_1 hardware using DDI version 0102 or later, `SupportedSampleCountsWithNoOutputs` must report at least mask `0b11101`, corresponding to 1, 4, 8 and 16 samples. This is a no-output rasterization reporting requirement, not a requirement that every render target/depth format support those resource sample counts.

<a id="driver-state"></a>

### Rasterizer recording state DDIs

```cpp
typedef struct D3D12DDI_VIEWPORT
{
    FLOAT TopLeftX;
    FLOAT TopLeftY;
    FLOAT Width;
    FLOAT Height;
    FLOAT MinDepth;
    FLOAT MaxDepth;
} D3D12DDI_VIEWPORT;

typedef struct D3D12DDI_SAMPLE_POSITION
{
    INT8 X;
    INT8 Y;
} D3D12DDI_SAMPLE_POSITION;

typedef RECT D3D12DDI_RECT;
```

<a id="driver-raster-state-forms"></a>

#### Rasterizer state setters

The following `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` entries participate in [runtime bypass](execution.md#work-command-handles).

| Member | Signature | API contract |
| --- | --- | --- |
| `pfnRsSetViewports` | `PFND3D12DDI_RS_SETVIEWPORTS_0114` | [RSSetViewports](#rssetviewports) |
| `pfnRsSetScissorRects` | `PFND3D12DDI_RS_SETSCISSORRECTS_0114` | [RSSetScissorRects](#rssetscissorrects) |
| `pfnSetSamplePositions` | `PFND3D12DDI_SETSAMPLEPOSITIONS_0114` | [SetSamplePositions](#setsamplepositions) |
| `pfnRSSetDepthBias` | `PFND3D12DDI_SET_DEPTH_BIAS_STATE_0114` | [RSSetDepthBias](#rssetdepthbias) |

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RS_SETVIEWPORTS_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, _In_range_(0, D3D12_VIEWPORT_AND_SCISSORRECT_OBJECT_COUNT_PER_PIPELINE) UINT Count, _In_reads_(Count) CONST D3D12DDI_VIEWPORT* pViewports );
typedef VOID ( APIENTRY* PFND3D12DDI_RS_SETSCISSORRECTS_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, _In_range_(0, D3D12_VIEWPORT_AND_SCISSORRECT_OBJECT_COUNT_PER_PIPELINE) UINT Count, _In_reads_(Count) CONST D3D12DDI_RECT* pRects );
typedef VOID ( APIENTRY* PFND3D12DDI_SETSAMPLEPOSITIONS_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, UINT NumSamplesPerPixel, UINT NumPixels, __in_ecount(NumSamplesPerPixel*NumPixels) D3D12DDI_SAMPLE_POSITION* pSamplePositions);
typedef VOID ( APIENTRY* PFND3D12DDI_SET_DEPTH_BIAS_STATE_0114)(D3D12DDI_API_HCOMMANDLIST hApiCommandList, FLOAT DepthBias, FLOAT DepthBiasClamp, FLOAT SlopeScaledDepthBias);
```

`Count` corresponds to `NumViewports` for `pfnRsSetViewports` and to `NumRects` for `pfnRsSetScissorRects`.

The driver must capture viewport and scissor array values during the call.

The driver must capture custom sample positions during the call.
