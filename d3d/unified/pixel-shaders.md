<a id="pixel-shaders"></a>

# Pixel shaders

A pixel shader receives interpolated primitive attributes and system values from the rasterizer. It can supply color, depth, coverage and a stencil reference to the output merger. It can also access shader resources and unordered access views (UAVs), even when it declares no outputs.

<a id="invocation"></a>

## Invocation frequencies

The rasterizer determines which samples a primitive covers. The invocation frequency determines which of those samples share the result of one pixel shader invocation. Each primitive is shaded separately, even when several primitives cover the same pixel.

### Coverage and shading

A *fine pixel* is one pixel of the render target. Multisample antialiasing (MSAA) gives each fine pixel multiple samples. [Variable rate shading](#vrs) (VRS) can group adjacent fine pixels into a *coarse pixel* for shading without changing the sample count or sample locations.

Consider a triangle covering part of a 2x2 block of fine pixels on a 4x MSAA render target. It covers four samples in one pixel, two in another, one in a third and none in the fourth. Suppose [`SampleMask`](output-merger.md#sample-mask) enables all samples and the block aligns with the 2x2 coarse pixel grid. The table counts invocations for those seven covered samples before early rejection, excluding helper invocations.

| Shading | One invocation shades | Invocations in the example |
| --- | --- | ---: |
| Pixel frequency (1x1) | The covered samples in one fine pixel | 3 |
| Coarse shading (2x2) | The covered samples in one coarse pixel | 1 |
| Sample frequency | One covered sample in one fine pixel | 7 |

In all three cases, [depth and stencil tests](#execution-control) and [blending](output-merger.md#blending) operate per sample. With coarse shading in this example, all seven samples share one source color, but they can have different test outcomes or blend with different destination colors.

<a id="sample-frequency"></a>
<a id="sample-frequency-primitive-behavior"></a>
<a id="vrs-sample"></a>
<a id="sample-based-execution"></a>

### Selecting the invocation frequency

By default, the pixel shader runs at pixel frequency, even with MSAA. With VRS, the [effective shading rate](#vrs-grid) gives the width and height of the region shaded together, in fine pixels. A rate of 1x1 gives ordinary pixel-frequency shading. On [Tier 2](#vrs-tiering), the rate can vary within a draw.

Reading `SV_SampleIndex` or declaring an input with [sample interpolation](#interpolation) selects sample-frequency execution (supersampling). Each [covered sample](rasterization.md#multisample-coverage) enabled by the sample mask is a separate candidate for shading. `SV_SampleIndex` identifies the sample within the fine pixel.

Sample-frequency execution forces an effective shading rate of 1x1, regardless of the requested shading rate. [Quad formation](#pixel-quads), attribute interpolation, sample indexing and [derivative calculations](#derivatives) follow the same rules as when coarse shading was not requested.

A shader must not request sample-frequency execution with a [forced sample count](rasterization.md#forced-pattern-behavior). Doing so makes rendering results undefined. Sample-frequency execution is also undefined with [overlapping center samples](rasterization.md#center-patterns). For [aliased and alpha-antialiased lines](rasterization.md#sample-frequency), it is defined only when the sample count is one.

<a id="sample-invariance"></a>

### Pixel-frequency input invariance

A shader can mix pixel-frequency and sample-frequency inputs. Requesting sample interpolation for one input selects sample-frequency execution for the entire shader without changing the interpolation modes of the other inputs. For a given primitive, all sample invocations in a fine pixel receive the same pixel-frequency inputs.

For example, suppose a shader running at 1x1 computes a color from a texture coordinate evaluated at the pixel center. Adding a second output that uses a sample-interpolated input causes the shader to run at sample frequency. Each invocation for that pixel still receives the same center coordinate and produces the same original color. The new output can vary from sample to sample.

<a id="pixel-quads"></a>
<a id="pixel-quads-and-coarse-execution"></a>

### Invocation quads

The minimum execution unit for [screen-space derivatives](#derivatives) is a *quad*, a 2x2 arrangement of invocations. At pixel frequency a quad spans 2x2 fine pixels. With 2x2 coarse shading, each invocation shades a 2x2 area, so a quad spans 4x4 fine pixels. At sample frequency, each quad uses the same sample index in four neighboring fine pixels.

<a id="helper-lanes"></a>

## Discard and helper invocations

A *helper lane* is a pixel shader invocation that participates in a quad but whose outputs are ignored. For example, if a triangle covers only three pixels of a 2x2 quad, the fourth lane can execute as a helper so that its neighbors can compute derivatives. An invocation rejected by [early depth/stencil testing](#execution-control) can also run as a helper. The [`PSInvocations` statistic](counters-queries-and-predication.md#pipeline-statistics-psinvocations) may include or exclude helpers.

<a id="coarse-discard"></a>

A [discard](dxbc.md#inst_DISCARD) demotes the invocation to a helper lane. The implementation ignores all of the invocation's shader outputs, including color and coverage written before the discard. This affects one sample at sample frequency, the covered samples of one fine pixel at pixel frequency, or the covered samples of the entire coarse pixel with coarse shading. Discard does not undo [forced early depth/stencil updates](#early-depth-stencil).

[UAV](binding.md#buffer-uav) accesses issued before the discard proceed to completion. Subsequent UAV operations do not change UAV memory. Any value they return to the shader is undefined.

Helper lanes cannot modify UAV memory. A UAV atomic that returns a value to a helper lane returns an undefined value. Implementations need not honor [memory fences](memory-model.md#shader-barriers) issued by helper lanes. The discard instruction itself acts as a fence that prevents reordering operations across it.

A quad or derivative operation that needs all four lanes can require helper invocations. A shader without such operations may execute without helpers. After the last such operation, helper lanes need not continue executing unless the shader requests [helper participation in wave operations](#wave-helper-participation).

<a id="wave-helper-participation"></a>

### Wave helper participation

By default, most [wave operations](common-shader-internals.md#waves) exclude helper lanes.

<a id="helper-attribute"></a>
<a id="attribute-scope-and-libraries"></a>

Shader Model 6.7 and later require support for the optional [`WaveOpsIncludeHelperLanes`](dxil.md#helper-feature) attribute. If the pixel shader specifies it, the device must include helper lanes in all wave operations.

For shaders using the `WaveOpsIncludeHelperLanes` option, the helper lanes will be
 guaranteed to exist until the last wave operation in the shader code, in addition to
  quad and derivative ops. The attribute will never activate any helper lanes.

#### Non-library shaders

The attribute can be specified on the shader entry point function. It applies to the whole shader module.

```hlsl
[WaveOpsIncludeHelperLanes]
void PSMain() { /* shader body */ }
```

This attribute is valid only in pixel shaders. The compiler will issue a warning if it is present
in any other type of shader.

#### Library shaders

For shader model 6.7 the use of `WaveOpsIncludeHelperLanes` attribute in libraries is not supported.

<a id="is-helper-lane"></a>
<a id="helper-query"></a>

### IsHelperLane

```hlsl
bool IsHelperLane()
```

IsHelperLane() is an intrinsic introduced in Shader Model 6.6 that returns true if a given lane in a pixel shader is
a helper lane.  Helper lanes are nonvisible pixels that are executing due to gradient operations or discarded pixels.
IsHelperLane() returns false for all visible pixels in a pixel shader and it returns false for all other shader stages.

On supported earlier DXIL profiles, the compiler supplies a software fallback for IsHelperLane().

When using the default helper-excluding wave intrinsics in pixel shaders, you can end up with undefined results for certain
values in helper lanes.  This can lead to problems, like undefined screen-space derivatives or unintentional infinite loops (hangs),
when depending on results from wave intrinsics. Compiler diagnostics warn about problematic dependencies but can miss some of them.
IsHelperLane provides a way for the shader to explicitly vary behavior on helper lanes to guard against potential problems, for instance by
explicitly excluding helper lanes from entering a loop which depends on a wave intrinsic for its exit condition.

<a id="representations"></a>

<a id="capabilities-and-representations"></a>

## Shader representations

Pixel shaders use DXBC for SM4.x and SM5.x or DXIL for SM6.x.

<a id="dxbc-storage"></a>
<a id="dxbc-logical-storage"></a>

### DXBC logical interface

The following registers are available in the `ps_5_0` model:

| Register Type | Count | r/w | Dimension | Indexable by r# | Defaults | Requires DCL |
| --- | --- | --- | --- | --- | --- | --- |
| 32-bit Temp (r#) | 4096 (r# + x#[n]) | r/w | 4 | n | none | y |
| 32-bit Indexable Temp Array (x#[n]) | 4096 (r# + x#[n]) | r/w | 4 | y | none | y |
| 32-bit Input Attribute (v#) | 32 | r | 4 | y | none | y |
| Element in an input resource (t#) | 128 | r | 1 | n | none | y |
| Sampler (s#) | 16 | r | 1 | n | none | y |
| ConstantBuffer reference (cb#[index]) | 15 | r | 4 | y(contents) | none | y |
| Immediate ConstantBuffer reference (icb[index]) | 1 | r | 4 | y(contents) | none | y |
| **Output Registers:** | | | | | | |
| NULL (discard result, useful for ops with multiple results) | n/a | w | n/a | n/a | n/a | n |
| 32-bit output Element (o#) | 8 | w | 4 | n/a | n/a | y |
| Unordered Access View (u#) | Profile/register ranges and binding tiers | r/w | Resource-defined | n | n | y |
| 32-bit float output depth (oDepth) | 1 | w | 1 | n/a | n/a | y |
| 32-bit UINT output sample mask (oMask) | 1 | w | 1 | n/a | n/a | y |
| 32-bit UINT stencil reference output | 1 | w | 1 | n/a | n/a | y |

SM5.1 register spaces/ranges and [binding tiers](binding.md#binding-capabilities) govern descriptors. The number of bound RTVs does not reduce the API UAV slot count available to a pixel shader. Ordinary declared shader inputs use the [graphics interface capacities](vertex-processing.md#geometry-interface-capacities). Native/minimum-precision types do not by themselves double those slot budgets.

<a id="dxbc-input-registers"></a>

A pixel shader can [declare](dxbc.md#inst_vDCL_SV) a `v#` register for [`position`](#input-position). The per-primitive [`IsFrontFace`](rasterization.md#front-face) and per-sample [`sampleIndex`](#sample-frequency) inputs each occupy one register component. The shader reads [input coverage](#input-coverage) from the dedicated scalar operand `vCoverage`.

<a id="dxil-signatures"></a>

### DXIL logical interface

| Interface | Representation | Access |
| --- | --- | --- |
| Interpolated attributes and [position](#input-position) | Input signature (`PSIn`) | [`LoadInput`](dxil.md#loadinput) |
| `SV_IsFrontFace` | Scalar 32-bit integer in `PSIn`, even though the HLSL type is `bool` | `LoadInput` |
| `SV_PrimitiveID`, `SV_ShadingRate` | System values in `PSIn` | `LoadInput` |
| `SV_Barycentrics` | Input signature element that occupies no interpolator storage | `LoadInput` |
| `SV_SampleIndex` | System value with a [shadow signature element](dxil.md#signatures) | [`SampleIndex`](dxil.md#sampleindex) |
| `SV_Coverage`, `SV_InnerCoverage` | Alternative inputs outside the signature | [`Coverage`](dxil.md#coverage), [`InnerCoverage`](dxil.md#innercoverage) |
| `SV_ViewID` | View index outside the signature | [`ViewID`](dxil.md#viewid) |
| `SV_Target` | Output signature (`PSOut`), indexed by render target | [`StoreOutput`](dxil.md#storeoutput) |
| Depth, `SV_Coverage`, `SV_StencilRef` | Output signature elements that occupy no render target slots | `StoreOutput` |

<a id="inputs"></a>

## Inputs

The rasterizer interpolates vertex attributes according to the [interpolation mode](#interpolation) declared in the pixel shader.

If the primitive gets clipped before rasterization, the interpolation mode is honored during the clipping process as well.

For primitive and view identification, see [primitive ID](vertex-processing.md#primitive-id) and [view instancing](vertex-processing.md#geometry-view-instancing). View, layer and viewport values follow [rasterizer selection](rasterization.md#viewport-selection). For `SV_ShadingRate`, see [Reading the effective shading rate](#vrs-query).

<a id="input-position"></a>

### Input position

The rasterizer supplies `SV_Position` as four float32 components. The `x` and `y` components identify the evaluation location in render target coordinates. The rasterizer evaluates `z` and `w` at that same location. The `w` component is the reciprocal of the linearly interpolated `1/w`.

With fine shading, the [interpolation mode](#interpolation) declared for `SV_Position` selects the evaluation location:

- `LINEAR_NOPERSPECTIVE` selects the pixel center. Both `x` and `y` have a fractional part of 0.5.
- `LINEAR_NOPERSPECTIVE_CENTROID` selects the [centroid](#centroid) location.
- `LINEAR_NOPERSPECTIVE_SAMPLE` selects the sample location and forces [sample-frequency execution](#sample-frequency), even when the application requests coarse shading.

With coarse shading, `SV_Position` always uses the geometric center of the entire coarse pixel, even when the primitive covers only part of it. Reading `SV_Position.z` does not disable coarse shading. [Exporting depth or stencil](#vrs-depth) does.

For standard sample positions, adding the offset returned by [`samplepos`](rasterization.md#sample-shader-samplepos) to the fine pixel center gives the absolute sample location. With programmable sample positions, the result of `samplepos` is undefined.

<a id="input-depth"></a>

#### Position depth and precision

`SV_Position.z` is the interpolated depth of the primitive. The rasterizer must supply the exact result of fixed-function depth interpolation at the evaluation location, before clamping to the [viewport depth range](rasterization.md#viewport-transform) or quantizing to the depth buffer format.

With fine shading, suppose the shader reads Z at the same location used for fixed-function depth interpolation and writes it out unmodified. The resulting depth test and any update to the depth buffer must be identical to what would have happened if the shader did not input and output Z. For multisampling this comparison uses the corresponding sample location.

A depth value read through a shader resource view after an identical rendering pass can differ from `SV_Position.z` because the stored value reflects clamping and quantization. If the view format is float32, the interpolation locations match and the earlier pass stored the unmodified interpolated depth, the values must match exactly except for clamping to the viewport depth range.

<a id="input-coverage"></a>

### Input coverage

`SV_Coverage` (`InputCoverage`) is a 32-bit mask of the samples covered by the primitive. The rasterizer determines coverage separately for each fine pixel, even when one invocation shades several fine pixels. Depth and stencil tests do not change this input.

A pixel shader can read `SV_Coverage` or [`SV_InnerCoverage`](rasterization.md#conservative-innercoverage), but not both.

With `ForcedSampleCount` zero, bit *s* of [`SampleMask`](output-merger.md#sample-mask) enables sample *s* in each fine pixel. The rasterizer ANDs each fine pixel’s geometric coverage with this mask before packing the results. With a [forced sample count](rasterization.md#forced-pattern-behavior), the input instead describes the forced pattern. `SampleMask` applies only to the output samples.

With [conservative rasterization](rasterization.md#conservative-inputcoverage-interaction), each rasterized fine pixel contributes all its samples before masking. Uncovered fine pixels contribute zero. An invocation with no covered samples, such as a helper outside the primitive, receives zero.

DXBC declares this input with [`dcl_input vCoverage`](dxbc.md#coverage-inputs). DXIL reads it with [`Coverage`](dxil.md#coverage).

<a id="vrs-sv_coverage"></a>
<a id="sample-patterns-and-packed-coverage"></a>
<a id="sv_coverage"></a>
<a id="number-of-coverage-bits-needed"></a>
<a id="ordering-and-format-of-bits-in-the-coverage-mask"></a>

#### Coverage mask layout

In this section, the *sample index* `s` identifies a sample within one fine pixel. The *coverage index* `c` identifies that same sample within the entire pixel being shaded. It is the bit position in `SV_Coverage`, numbered from zero at the least significant bit.

With *N* rasterization samples per fine pixel, `s` ranges from 0 through `N - 1`. At 1x1, `c = s` and the remaining bits are zero. A sample-frequency invocation receives the mask for the entire fine pixel, not just its own bit.

On VRS Tier 1, either a non-full `SampleMask` or a declaration of `SV_Coverage` as an input or output disables coarse shading. Tier 2 supports these combinations. A coarse pixel *W* fine pixels wide and *H* fine pixels high uses the low `W * H * N` bits, at most 16 for the [supported combinations](#vrs-support). Unused high bits are zero.

Pack the *N*-bit groups from most significant to least significant within those bits, visiting fine pixels from left to right and then top to bottom. For sample index `s` in fine pixel `(x, y)` relative to the upper-left corner of the coarse pixel, the coverage index is `c = ((W * H - 1) - (y * W + x)) * N + s`. [Programmed sample positions](rasterization.md#programmable-samples) change sample locations, not this numbering.

For example, with 2x2 shading and 4x MSAA, the upper-left, upper-right, lower-left and lower-right pixels occupy bits 15–12, 11–8, 7–4 and 3–0 respectively. Sample index 0 in those four pixels corresponds to coverage indices 12, 8, 4 and 0. Fine pixel masks `0xF`, `0x3`, `0x1` and `0x0` give `0xF310`. With `SampleMask` set to `0x5`, the input becomes `0x5110`.

![NumberOfCoverageBits](../images/VariableRateShading/NumberOfCoverageBits.PNG)

The diagrams show the packed groups for 1, 2 and 4 samples per fine pixel. Subscripts identify sample indices, not fixed spatial positions.

![Coverage1x](../images/VariableRateShading/Coverage1x.PNG)

![Coverage2x](../images/VariableRateShading/Coverage2x.PNG)

![Coverage4x](../images/VariableRateShading/Coverage4x.PNG)

<a id="interpolation"></a>

## Interpolation modes

These modes are selected via Pixel Shader input register [declaration](dxbc.md#inst_vDCL), on a per-Element basis.
Should multiple declarations be present in the Pixel Shader for the different components of a given
input register (perhaps for identifying [System Interpreted Values](common-shader-internals.md#system-interpreted-values) or [System Generated Values](common-shader-internals.md#system-generated-values)
for some of the components), the interpolation modes for all components of the given register are required to be the same.

Note that when an interpolation mode with no perspective correction is used, the clipper must account for this appropriately (different
than how attributes that are to be interpolated with perspective correction would be handled). Also, attributes set with interpolation mode
constant must pass through clipping and interpolation in the rasterizer completely unchanged from the value in the leading vertex (e.g.
the bits in the attribute are untouched, with no type interpretation).

An interpolation mode with `sample` in its name selects [sample-frequency execution](#sample-frequency) even if the application requests a coarse shading rate.

| Logical mode | Value | HLSL modifier | Evaluation |
|---|---|---|---|
| Constant | 1 | `nointerpolation` | data from the [leading vertex](vertex-processing.md#leading-vertex) is provided to all pixels in the primitive. |
| Linear | 2 | `linear` (default) | linear interpolation with perspective correction. |
| Linear centroid | 3 | `centroid` | same as linear, but [centroid](#centroid) clamped. |
| Linear no-perspective | 4 | `noperspective` | linear interpolation without perspective correction. |
| Linear no-perspective centroid | 5 | `noperspective centroid` | same as linear no-perspective, but [centroid](#centroid) clamped when multisampling. |
| Linear sample | 6 | `sample` | same as linear, but evaluated at each covered sample. |
| Linear no-perspective sample | 7 | `noperspective sample` | same as linear no-perspective, but evaluated at each covered sample. |

<a id="vrs-center"></a>
<a id="attribute-interpolation"></a>
<a id="center"></a>

### Center evaluation

Center interpolation evaluates an attribute at the center of the fine pixel or, with coarse shading, at the geometric center of the entire coarse pixel. For example, a triangle can cover part of just one fine pixel of a 2x2 coarse pixel. The center can lie outside the triangle, so the rasterizer extrapolates the attribute there.

<a id="centroid"></a>

### Centroid evaluation

<a id="fine-pixels"></a>

Centroid interpolation uses coverage across the entire pixel being shaded to select an evaluation location. For a coarse pixel, consider all samples of its fine pixels in increasing [coverage bit order](#vrs-sv_coverage). The center is the geometric center of the coarse pixel.

Use coverage after applying `SampleMask`, except that a [forced rasterization pattern](rasterization.md#forced-pattern-behavior) ignores `SampleMask` for centroid evaluation.

- (1) If coverage after masking includes every sample in the pixel, not just every enabled sample, evaluate at the pixel center even if no sample is located there.

- (2) If some but not all samples are covered, evaluate at the sample corresponding to the least significant set bit in the coverage mask.

- (3) If no samples are covered, as can happen for a helper invocation, evaluate at the center when all samples are enabled. If only a subset is enabled, evaluate at the first enabled sample in increasing coverage bit order.

For example, suppose a triangle covers all four samples of a fine pixel with 4x MSAA. With `SampleMask` set to `0x5`, masking reduces coverage from `0xF` to `0x5`. Rule (2) selects sample 0 rather than the pixel center.

These rules also apply to [programmable sample positions](rasterization.md#programmable-samples). The order in which the application specifies the sample positions determines their sample indices within each fine pixel.

With [conservative rasterization](rasterization.md#conservative-attribute-interpolation-interaction), centroid interpolation always gives the corresponding center result instead, for both fine and coarse shading.

<a id="vrs-centroid"></a>

#### Coarse pixels

> [!NOTE]
> **Provisional interpretation:** Applying the full, partial and empty coverage rules to the entire coarse pixel is pending hardware vendor confirmation. For full MSAA coverage, this selects the coarse pixel center rather than the first covered sample specified in the [original VRS proposal](../VariableRateShading.md#centroid).

With one standard sample per fine pixel, partial coverage selects the center of the fine pixel corresponding to the least significant set bit. Full coverage selects the coarse pixel center. An uncovered helper invocation uses rule (3).

For example, with 2x2 shading and 4x MSAA, coverage `0xFFFF` selects the coarse pixel center. With the same geometric coverage and `SampleMask` set to `0x5`, coverage becomes `0x5555`. The first covered sample is sample 0 of the lower-right fine pixel.

<a id="pull-model"></a>

## Pull model evaluation

Pull model evaluation lets the shader choose the evaluation location of an interpolated input at runtime. Different uses of the same input can select different locations. On VRS Tier 1, using any pull model intrinsic disables coarse shading. Tier 2 allows pull model evaluation with coarse shading.

A direct read of an attribute uses its declared [interpolation mode](#interpolation), including any `centroid` or `sample` modifier. Pull model evaluation preserves the declaration's choice of perspective correction but uses the location specified by the intrinsic instead of the declared location.

Both DXBC and DXIL support pull model evaluation of linearly interpolated attributes, with or without perspective correction. DXBC also allows constant attributes, for which the evaluation location has no effect. [DXIL validation](dxil.md#validation-rules) rejects constant attributes as inputs to these operations.

Position cannot be pulled.

The following signatures are generic intrinsic notation (`numeric` is the input type; `attrib` identifies an interpolated input), not complete HLSL declarations.

```hlsl
EvaluateAttributeSnapped(attrib numeric value, int2 pixeloffset)
EvaluateAttributeAtSample(attrib numeric value, uint sampleindex)
EvaluateAttributeAtCentroid(attrib numeric value)
```

| Intrinsic | Evaluation location | DXBC instruction |
| --- | --- | --- |
| `EvaluateAttributeSnapped` | [Offset from the center](#pull-offsets) in sixteenths of a fine pixel | `eval_snapped` |
| `EvaluateAttributeAtSample` | Sample at the specified [bit position in the packed coverage mask](#pull-bounds) | `eval_sample_index` |
| `EvaluateAttributeAtCentroid` | [Centroid](#centroid) of the fine or coarse pixel | `eval_centroid` |

<a id="pull-indexing"></a>

### Indexing declared inputs

The index range declaration ([dcl_indexRange](dxbc.md#inst_indexRange)) that allows input registers to be indexed when referenced within shader code also applies to references to
input registers by pull-model eval* operations.

All restrictions on the dcl_indexRange declaration are unaffected by pull model usage. One restriction in particular is that the interpolation mode on all
elements in the range being declared is identical.

<a id="pull-bounds"></a>

### Sample index bounds

`EvaluateAttributeAtSample(value, i)` evaluates `value` at the sample location corresponding to bit `i` in the [packed coverage mask](#vrs-sv_coverage). With *N* samples per fine pixel, the valid range is 0 through `N - 1` for fine shading and 0 through `W * H * N - 1` for a coarse pixel of width *W* and height *H*. An index outside the applicable range gives undefined results.

> [!NOTE]
> **Provisional interpretation:** The use of packed coverage bit positions as `EvaluateAttributeAtSample` indices for coarse shading, including the resulting index range, is pending hardware vendor confirmation.

For coarse shading, the argument selects both a fine pixel and a sample within it. Count fine pixels from zero starting at the lower right, moving right to left across each row and then up to the next row. The integer quotient `i / N` selects the fine pixel and the remainder `i % N` selects its sample.

For example, with 2x2 shading and 4x MSAA, indices 0 and 4 both select sample 0, but in different fine pixels: lower right and lower left, respectively. Index 15 selects sample 3 of the upper-left fine pixel. With one standard sample per fine pixel, indices 0 through 3 select the centers of the lower-right, lower-left, upper-right and upper-left fine pixels, respectively.

A [forced sample count](rasterization.md#forced-pattern-behavior) selects the corresponding standard sample pattern. With [no output views](rasterization.md#no-output-samples) and `ForcedSampleCount` zero, the PSO sample count applies. `EvaluateAttributeAtSample` gives undefined results with [programmable sample positions](rasterization.md#sample-shader-samplepos).

<a id="pull-offsets"></a>

<a id="vrs-snapped"></a>
<a id="fine-pixel-fixed-point-offsets"></a>
<a id="evaluateattributesnapped"></a>

### Snapped evaluation offsets

`EvaluateAttributeSnapped` measures each offset from the center of the pixel being shaded in units of 1/16 of a fine pixel. A `W` by `H` coarse pixel has a `16 * W` by `16 * H` grid. The left and top edges are included and the right and bottom edges are excluded.

For an axis spanning *D* fine pixels, interpret the low `4 + log2(D)` bits of that offset as a signed two’s complement integer. Ignore the higher bits. The range is `-8 * D` through `8 * D - 1`, so every bit pattern selects a location within the grid.

<a id="evaluateattributesnappeds-offset-range"></a>

#### Offset ranges

|Coarse pixel size  |Indexable range             |Representable range size  |Number of bits needed {x, y}  |Binary mask of usable bits          |
|------------------:|---------------------------:|-------------------------:|-----------------------------:|-----------------------------------:|
|1x1 (fine)         |{\[-8, 7\], \[-8, 7\]}      |{16, 16}                  |{4, 4}                        |{000000000000xxxx, 000000000000xxxx}|
|1x2                |{\[-8, 7\], \[-16, 15\]}    |{16, 32}                  |{4, 5}                        |{000000000000xxxx, 00000000000xxxxx}|
|2x1                |{\[-16, 15\], \[-8, 7\]}    |{32, 16}                  |{5, 4}                        |{00000000000xxxxx, 000000000000xxxx}|
|2x2                |{\[-16, 15\], \[-16, 15\]}  |{32, 32}                  |{5, 5}                        |{00000000000xxxxx, 00000000000xxxxx}|
|2x4                |{\[-16, 15\], \[-32, 31\]}  |{32, 64}                  |{5, 6}                        |{00000000000xxxxx, 0000000000xxxxxx}|
|4x2                |{\[-32, 31\], \[-16, 15\]}  |{64, 32}                  |{6, 5}                        |{0000000000xxxxxx, 00000000000xxxxx}|
|4x4                |{\[-32, 31\], \[-32, 31\]}  |{64, 64}                  |{6, 6}                        |{0000000000xxxxxx, 0000000000xxxxxx}|

#### Four-bit offsets

An axis spanning one fine pixel uses four bits. Divide the signed value by 16 to obtain the displacement in fine pixels.

```text
    1000 = -0.5f    (-8 / 16)
    1001 = -0.4375f (-7 / 16)
    1010 = -0.375f  (-6 / 16)
    1011 = -0.3125f (-5 / 16)
    1100 = -0.25f   (-4 / 16)
    1101 = -0.1875f (-3 / 16)
    1110 = -0.125f  (-2 / 16)
    1111 = -0.0625f (-1 / 16)
    0000 =  0.0f    ( 0 / 16)
    0001 =  0.0625f ( 1 / 16)
    0010 =  0.125f  ( 2 / 16)
    0011 =  0.1875f ( 3 / 16)
    0100 =  0.25f   ( 4 / 16)
    0101 =  0.3125f ( 5 / 16)
    0110 =  0.375f  ( 6 / 16)
    0111 =  0.4375f ( 7 / 16)
```

As an example, an implementation can take this shader provided offset and obtain a full 32-bit fixed point value (28.4)
spanning the valid range by performing:

```text
iU = (iU<<28)>>28  // keep lowest 4 bits and sign extend, yielding [-8..7]
```

If an implementation needed to map this to a floating point offset, that would simply be:

```text
fU = ((float)iU)/16
```

#### Five-bit and six-bit offsets

For five-bit values:

| Binary value | Decimal  | Fractional |
|-------------:|---------:|-----------:|
|        10000 |-1        |-16 / 16    |
|        10001 |-0.9375   |-15 / 16    |
|        10010 |-0.875    |-14 / 16    |
|        10011 |-0.8125   |-13 / 16    |
|        10100 |-0.75     |-12 / 16    |
|        10101 |-0.6875   |-11 / 16    |
|        10110 |-0.625    |-10 / 16    |
|        10111 |-0.5625   |-9 / 16     |
|        11000 |-0.5      |-8 / 16     |
|        11001 |-0.4375   |-7 / 16     |
|        11010 |-0.375    |-6 / 16     |
|        11011 |-0.3125   |-5 / 16     |
|        11100 |-0.25     |-4 / 16     |
|        11101 |-0.1875   |-3 / 16     |
|        11110 |-0.125    |-2 / 16     |
|        11111 |-0.0625   |-1 / 16     |
|        00000 |0         |0 / 16      |
|        00001 |0.0625    |1 / 16      |
|        00010 |0.125     |2 / 16      |
|        00011 |0.1875    |3 / 16      |
|        00100 |0.25      |4 / 16      |
|        00101 |0.3125    |5 / 16      |
|        00110 |0.375     |6 / 16      |
|        00111 |0.4375    |7 / 16      |
|        01000 |0.5       |8 / 16      |
|        01001 |0.5625    |9 / 16      |
|        01010 |0.625     |10 / 16     |
|        01011 |0.6875    |11 / 16     |
|        01100 |0.75      |12 / 16     |
|        01101 |0.8125    |13 / 16     |
|        01110 |0.875     |14 / 16     |
|        01111 |0.9375    |15 / 16     |

For six-bit values:

| Binary value | Decimal  | Fractional |
|-------------:|---------:|-----------:|
|       100000 |-2        |-32 / 16    |
|       100001 |-1.9375   |-31 / 16    |
|       100010 |-1.875    |-30 / 16    |
|       100011 |-1.8125   |-29 / 16    |
|       100100 |-1.75     |-28 / 16    |
|       100101 |-1.6875   |-27 / 16    |
|       100110 |-1.625    |-26 / 16    |
|       100111 |-1.5625   |-25 / 16    |
|       101000 |-1.5      |-24 / 16    |
|       101001 |-1.4375   |-23 / 16    |
|       101010 |-1.375    |-22 / 16    |
|       101011 |-1.3125   |-21 / 16    |
|       101100 |-1.25     |-20 / 16    |
|       101101 |-1.1875   |-19 / 16    |
|       101110 |-1.125    |-18 / 16    |
|       101111 |-1.0625   |-17 / 16    |
|       110000 |-1        |-16 / 16    |
|       110001 |-0.9375   |-15 / 16    |
|       110010 |-0.875    |-14 / 16    |
|       110011 |-0.8125   |-13 / 16    |
|       110100 |-0.75     |-12 / 16    |
|       110101 |-0.6875   |-11 / 16    |
|       110110 |-0.625    |-10 / 16    |
|       110111 |-0.5625   |-9 / 16     |
|       111000 |-0.5      |-8 / 16     |
|       111001 |-0.4375   |-7 / 16     |
|       111010 |-0.375    |-6 / 16     |
|       111011 |-0.3125   |-5 / 16     |
|       111100 |-0.25     |-4 / 16     |
|       111101 |-0.1875   |-3 / 16     |
|       111110 |-0.125    |-2 / 16     |
|       111111 |-0.0625   |-1 / 16     |
|       000000 |0         |0 / 16      |
|       000001 |0.0625    |1 / 16      |
|       000010 |0.125     |2 / 16      |
|       000011 |0.1875    |3 / 16      |
|       000100 |0.25      |4 / 16      |
|       000101 |0.3125    |5 / 16      |
|       000110 |0.375     |6 / 16      |
|       000111 |0.4375    |7 / 16      |
|       001000 |0.5       |8 / 16      |
|       001001 |0.5625    |9 / 16      |
|       001010 |0.625     |10 / 16     |
|       001011 |0.6875    |11 / 16     |
|       001100 |0.75      |12 / 16     |
|       001101 |0.8125    |13 / 16     |
|       001110 |0.875     |14 / 16     |
|       001111 |0.9375    |15 / 16     |
|       010000 |1         |16 / 16     |
|       010001 |1.0625    |17 / 16     |
|       010010 |1.125     |18 / 16     |
|       010011 |1.1875    |19 / 16     |
|       010100 |1.25      |20 / 16     |
|       010101 |1.3125    |21 / 16     |
|       010110 |1.375     |22 / 16     |
|       010111 |1.4375    |23 / 16     |
|       011000 |1.5       |24 / 16     |
|       011001 |1.5625    |25 / 16     |
|       011010 |1.625     |26 / 16     |
|       011011 |1.6875    |27 / 16     |
|       011100 |1.75      |28 / 16     |
|       011101 |1.8125    |29 / 16     |
|       011110 |1.875     |30 / 16     |
|       011111 |1.9375    |31 / 16     |

<a id="barycentrics"></a>

## Barycentric and per-vertex inputs

<a id="bary-system-generated-barycentric-coordinates"></a>

### System Generated Barycentric Coordinates

Pixel shaders can access barycentric weights in their input attribute declaration via the SV_Barycentrics semantic system value, following the standard attribute declaration syntax:

```hlsl
float4 PSMain(float3 baryWeights : SV_Barycentrics) : SV_Target {
   ...
}
```

SM6.1 barycentric inputs and `GetAttributeAtVertex` require [`OPTIONS3.BarycentricsSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options3).

Attributes declared with the SV_Barycentrics system-generated value must be a vector of three 32-bit floating point numbers, representing the barycentric weights of the current pixel relative to the vertices of the original API primitive prior to clipping (see [Interactions with Clipping](#bary-interactions-with-clipping)).

The 3 values are NOT guaranteed to add up to floating-point 1.0 exactly. If it is desired for the pixel shader to ensure that the weights have this property, it can reconstruct the third coordinate per fragment by subtracting the sum of the other two from 1.0.

Individual barycentric weights can be arbitrarily large or small. They can fall outside the range [0, 1], for example with screen-space (non-perspective-correct) interpolation or at extrapolated locations.
For triangle primitives, all 3 weights will typically contain non-zero values, but for line primitives the third barycentric weight (e.g. myBaryWeights.z) is guaranteed to be exactly 0.0. With this definition, pixel shaders can remain agnostic to the primitive type being rasterized (i.e. they can evaluate barycentric sums using all 3 barycentric weights for both triangles and lines).

<a id="bary-barycentric-coordinate-interpolation-types"></a>

#### Barycentric Coordinate Interpolation Types

Barycentric coordinates follow the [interpolation rules](#interpolation) for other attributes. They can be affine (screen-space) or perspective-correct. The [center](#vrs-center) and [centroid](#centroid) rules use the effective shading rate. Sample interpolation selects sample-frequency execution. For example:

```hlsl
// perspective-correct barycentrics: (default)
linear float3 BaryLinear : SV_Barycentrics;

// centroid-adjusted affine (screen-space) barycentrics:
centroid noperspective float3 BaryAffine : SV_Barycentrics;

// force shader to run at supersampling rate (one invocation per MSAA sample)
sample noperspective float3 BaryAffineSample : SV_Barycentrics;
```

The nointerpolation interpolation modifier is disallowed for barycentric attributes.
As an exception to the current attribute specification rules, it is allowed for the pixel shader to declare **at most two** input attributes with the SV_Barycentrics system semantics, provided that one declaration uses **perspective-correct** interpolation type, and the other uses **noperspective**(affine, screen-space) interpolation type. These two system semantics should have different indices with value either 0 or 1.  For example, the following is a valid attribute syntax:

```hlsl
float4 PSMain(float3 PerspectiveBaryWeights : SV_Barycentrics,
   noperspective float3 NoPerspectiveBaryWeights : SV_Barycentrics1) : SV_Target
```

This allows the pixel shader to get access to both perspective-correct and affine versions of barycentric coordinates.

<a id="bary-barycentric-coordinate-ordering"></a>

#### Barycentric Coordinate Ordering

Barycentric coordinates ordering from the perspective of the pixel shader matches vertex ordering of the primitive being rasterized in the original API stream. For example, if a triangle ABC is specified using the following order of its vertices: A, B, C, then the pixel shader will see the barycentric weight associated with the vertex A in the x component of the SV_Barycentrics vector, and barycentric weights associated with vertices B and C will be found in y and z components of the vector, correspondingly. Note that this definition also implies that the barycentric weight, associated with the provoking vertex of the current primitive can always be found in the x component of the SV_Barycentrics vector.
One important exception to the above rule is triangle strips: due to the way triangle strips are specified, the order of barycentric weights will have to be flipped for every other triangle. This is necessary to ensure that the pixel shader always sees consistent winding of vertices for all triangles in the strip. More specifically, given the following triangle strip:

 ![Triangle-strip barycentric ordering](../images/pixel-shaders/BarycentricTriangleStrip.jpg)

The first two triangles will specify their barycentric weights in the following order (corresponding to x,y,z components of the SV_Barycentrics vector):

Triangle 0: [x:0, y:1, z:2], 0 is the provoking vertex

Triangle 1: [x:1, y:3, z:2], 1 is the provoking vertex

Note how barycentric weights corresponding to vertices 2 and 3 of the second triangle have been flipped relative to their API specification order.

For mesh output, the [mesh primitive-vertex order](amplification-and-mesh-shaders.md#overview) controls barycentric components and vertex-attribute lookup.

<a id="bary-per-vertex-attributes"></a>

### Per-Vertex Attributes

For pixel shaders to perform attribute interpolation using the system-generated barycentric weights, the attribute values at the vertices must be provided.
These can be accessed by declaring the attribute as nointerpolation, and using intrinsics to read the values at the 3 vertices.
Attributes declared as nointerpolation do not participate in the clipping and interpolation setup stages, but rather their per-vertex values are provided as is to the pixel shader. Implementations are required to preserve all bits in the binary representation of such attributes through the VS/DS/GS-to-PS interface – so that applications can treat them essentially as sets of 32-bit bitfields with application-specific interpretation.

```hlsl
<attributeType> GetAttributeAtVertex( nointerpolation <attributeType> attribute,
                                                                  uint VertexID );
```

`VertexID` must be in the range 0 through 2. The shader must declare `attribute` with `nointerpolation`.

This routine can be used in the following way:

```hlsl
// enum available in HLSL 2017
enum VertexID {
    FIRST = 0,
    SECOND = 1,
    THIRD = 2
};

// Linear perspective-correct interpolation of the COLOR attribute
float3 main( float3 vBaryWeights : SV_Barycentrics,
     nointerpolation float3 Color : COLOR ) : SV_Target
{
    float3 vColor;

    float3 vColor0 = GetAttributeAtVertex( Color, VertexID::FIRST );  // color at provoking vertex
    float3 vColor1 = GetAttributeAtVertex( Color, VertexID::SECOND ); // color at 2nd vertex
    float3 vColor2 = GetAttributeAtVertex( Color, VertexID::THIRD );  // color at last vertex

    vColor = vBaryWeights.x*vColor0 + vBaryWeights.y*vColor1 + vBaryWeights.z*vColor2;

    return vColor;
}
```

The triangle indices specified follow the order of the original triangle vertices as specified in the API stream, (taking the behavior of strips into account). This also means that the order of barycentric weights and the order of per-vertex attributes always match, so that the pixel shader can always assume that the per-vertex attribute at VertexID= 0 corresponds to the barycentric weight placed in the x component of the SV_Barycentrics vector, etc. This also means that the value of a per vertex attribute at VertexID 0 always corresponds to its value at the “provoking vertex”.

As always, it is illegal to combine nointerpolation mode with centroid or sample specifiers on the same parameter.

<a id="bary-interactions-with-clipping"></a>

### Interactions with Clipping

Per-vertex attributes are never clipped, and always passed along unmodified, so that the pixel shader gets access to their values as they are output by the last shader in the geometry pipeline (DS, VS or GS). This is also true for vertices which happen to be outside the frustum, or even behind the W=0 plane in clip-space, regardless of what kind of clipping situation occurs for the current primitive.

<a id="bary-wireframe-mode"></a>

### Wireframe mode

When drawing primitives with wireframe rasterizer mode (i.e., D3D12_FILL_MODE_WIREFRAME), barycentric co-ordinates follow the same order as the input vertices. This means that when drawing triangle primitives for example, where a barycentric co-ordinate in a wireframe tends to have a zero component and two non-zero ones, the 3rd component isn't necessarily zero.

<a id="derivative-flow"></a>

## Derivatives and control flow

The Pixel Shader instruction set includes several instructions that produce or use derivatives
of quantities wrt screen space x and y. The most common use for derivatives is
to compute LOD calculations for texture sampling, and in the case of
anisotropic filtering, selecting samples along the axis of anisotropy.

Derivatives use differences between values computed at the same point of execution by neighboring invocations in a [quad](#pixel-quads).

When flow control is present in a Shader and it is possible for different Shader
invocations to take different paths, the result of a derivative calculation on
registers inside a branch is ambiguous if these registers are updated in any
of the branches. For a shader-computed temporary, it is the [control flow at the derivative operation](common-shader-internals.md#quad-gradient-evaluation) that must be quad-uniform.

<a id="uav-derivatives"></a>

A pixel shader must not use a value that depends on a UAV access in a derivative calculation. A neighboring invocation can be a [helper lane](#helper-lanes) for which the UAV operation returns an undefined value.

The varying register and control flow terms in [Legacy register/control flow terminology](#derivative-terms) describe the DXBC diagnostic model.

<a id="derivatives"></a>

<a id="pixelsample-derivative-quads"></a>
<a id="vrs-derivatives"></a>
<a id="screen-space-derivatives"></a>

### Derivative spacing

The shading rate determines the distance between invocation centers. For a uniform rate of *W* by *H*, neighboring centers are *W* fine pixels apart horizontally and *H* vertically. The [derivative mode](#coarse-and-fine-derivatives) selects which invocations in the quad supply the difference. A fine derivative at a coarse shading rate still uses the coarse spacing. In other words, fine and coarse have different meanings with respect to pixel size/shading rate, compared to derivative behavior, and the two are unrelated.

For a constant spatial gradient, 2x2 shading doubles the differences in both directions compared with 1x1. Larger implicit gradients can select less detailed mips. See [LOD and anisotropy](common-shader-internals.md#lod-and-anisotropy) and [sampling and addressing precision](common-shader-internals.md#sampling-precision).

MSAA does not change how the shader computes differences. With [centroid interpolation](#centroid), the evaluation locations can differ in both axes even for two invocations in the same row or column. The hardware does not correct for this displacement. As a primitive edge moves, the selected locations can change abruptly, affecting derivatives and implicit mip selection.

Under sample-frequency execution, a 2x2 quad of Pixel Shaders executes for each sample index where that sample is covered in at least
one of the pixels participating in the 2x2 quad. For matching sample locations in adjacent fine pixels, corresponding samples are one unit apart horizontally or vertically. A [four-pixel programmed pattern](rasterization.md#setsamplepositions) can instead place the same sample index at different relative locations in neighboring pixels. Derivatives use the specified invocation-pair deltas. Implementations are not required to rescale them for those different locations.

It is left to the application's shader author to decide how to adjust for the fact that derivatives calculated from spacings of one unit may need to be scaled in some way to reflect higher frequency shader execution,
depending on the sample pattern/count.

<a id="additional-dxil"></a>

<a id="additional-dxil-and-shader-interface-details"></a>

### Coarse and fine derivatives

#### DerivCoarseX

`dst = DerivCoarseX(src);`

One horizontal difference supplies the x derivative for the entire quad.
The data in the current Pixel Shader invocation may or may not participate in the calculation of the requested derivative, given the derivative will be calculated only once per 2x2 quad:
As an example, the x derivative could be a delta from the top row of pixels.
The exact calculation is up to the hardware vendor. There is also no specification dictating how the 2x2 quads will be aligned/tiled over a primitive.

#### DerivCoarseY

`dst = DerivCoarseY(src);`

One vertical difference supplies the y derivative for the entire quad.
The data in the current Pixel Shader invocation may or may not participate in the calculation of the requested derivative, given the derivative will be calculated only once per 2x2 quad:
As an example, the y derivative could be a delta from the left column of pixels.
The exact calculation is up to the hardware vendor. There is also no specification dictating how the 2x2 quads will be aligned/tiled over a primitive.

#### DerivFineX

`dst = DerivFineX(src);`

Each invocation uses the horizontal difference between the two invocations in its row of the quad.
The data in the current Pixel Shader invocation always participates in the calculation of the requested derivative.
There is no specification dictating how the 2x2 quads will be aligned/tiled over a primitive.

#### DerivFineY

`dst = DerivFineY(src);`

Each invocation uses the vertical difference between the two invocations in its column of the quad.
The data in the current Pixel Shader invocation always participates in the calculation of the requested derivative.
There is no specification dictating how the 2x2 quads will be aligned/tiled over a primitive.

<a id="derivative-terms"></a>

### Legacy register/control flow terminology

The following rules conservatively classify [value and control flow uniformity](common-shader-internals.md#control-flow-uniformity). They treat a *non-varying quantity* as uniform across invocations for a primitive and a *varying quantity* as potentially non-uniform. *Varying flow control* identifies code where invocations may take different paths. For example, a branch on a varying quantity is classified as varying even when all four lanes of a particular quad take the same path and thus execute in [quad-uniform control flow](common-shader-internals.md#quad-uniformity).

For DXBC, the HLSL compiler attempts to warn about violations of the [derivative source restrictions](#derivative-restrictions) but does not fail compilation for them.
Not all cases can be caught depending on how programs get compiled.

#### Varying quantity

A varying quantity in a Pixel Shader is a register which could have different
values across different Pixel Shader invocations on a single primitive, at a
common point in execution of the Pixel Shader.

Specifically, varying quantities are input registers which are interpolated (not defined as
constant), or temporary registers (non-indexable r# or indexable x#[] arrays)
whose contents are dependent directly or indirectly on interpolated input
registers. Any instruction inside varying flow control (defined below) also produces a varying result.

In contrast, NON-varying quantity is an input register defined as
constant, a literal/immediate value in the shader, or any quantity derived directly
or indirectly from only other non-varying quantities in the shader. In general,
any instruction not inside varying flow control, whose inputs are entirely non-varying produces a
non-varying result. Examples: The results of constant/texture fetches with non-varying
address are considered non-varying. If all writes to an x#[] (indexable
temp register array) were non-varying, the x#[] (indexable temp array) is
considered non-varying. If the index into a fetch from a non-varying x#[] is non-varying,
the result is non-varying.

#### Varying flow control

If a varying quantity is present as any condition(s) for a
flow control construct, the entire contents of the flow control construct are
considered to be within varying flow control.

If a varying flow control construct is nested inside another
flow control construct, the fact that the nested construct is varying has no
effect on whether or not the outer flow control construct is considered
varying. The exception would be if the nested construct contains an instruction that could jump across
scopes, as described next.

The presence of a [retc](dxbc.md#inst_RET_CONDITION) using a varying quantity as the condition
or [ret](dxbc.md#inst_RET) inside a varying flow control construct means the
rest of the code from the retc/ret to the end of the current scope (current subroutine or main program)
is deemed to be within varying flow control.

The presence of a [break](dxbc.md#inst_BREAK), [breakc](dxbc.md#inst_BREAK_CONDITION),
[ret](dxbc.md#inst_RET), [retc](dxbc.md#inst_RET_CONDITION), [continue](dxbc.md#inst_CONTINUE), or
[continuec](dxbc.md#inst_CONTINUE_CONDITION) instruction inside a [loop](dxbc.md#inst_LOOP) means
the entire contents of loop is deemed to be within varying flow control.

In contrast, the presence of a [discard](dxbc.md#inst_DISCARD) instruction anywhere in a program
has NO effect on whether code following it is considered varying or not.

#### Shader-computed temporary

A shader-computed temporary is any value that has been written to a register in a shader invocation
that can be read again in the same invocation (i.e. r# or x#[] registers). Shader input or output
registers are not included.

<a id="derivative-restrictions"></a>

### Derivative source restrictions

In DXBC varying flow control, a derivative must not use a shader-computed temporary as its source. This includes implicit derivatives of texture addresses. Examples of prohibited uses are:

- [sample](dxbc.md#inst_SAMPLE), [sample_b](dxbc.md#inst_SAMPLE_B), or [sample_c](dxbc.md#inst_SAMPLE_C), or [lod](dxbc.md#inst_LOD) when the texture address is
a shader-computed temporary.

- [deriv_rtx_coarse](dxbc.md#inst_DERIV_RTX_COARSE), [deriv_rty_coarse](dxbc.md#inst_DERIV_RTY_COARSE), [deriv_rtx_fine](dxbc.md#inst_DERIV_RTX_FINE), [deriv_rty_fine](dxbc.md#inst_DERIV_RTY_FINE), when the input is
a shader-computed temporary.

Direct shader inputs and statically indexed constants can supply derivatives in varying flow control. Operations that require no derivative calculation are also permitted. For example:

- [sample](dxbc.md#inst_SAMPLE), [sample_b](dxbc.md#inst_SAMPLE_B), or [sample_c](dxbc.md#inst_SAMPLE_C), when the texture address is a shader input (regardless of interpolation mode) or statically indexed constant.

- [deriv_rtx_fine](dxbc.md#inst_DERIV_RTX_FINE), [deriv_rty_fine](dxbc.md#inst_DERIV_RTY_FINE), [deriv_rtx_coarse](dxbc.md#inst_DERIV_RTX_COARSE) and [deriv_rty_coarse](dxbc.md#inst_DERIV_RTY_COARSE) when the input operand is a shader input (regardless of interpolation mode) or statically indexed constant, though the latter is not useful.

- [sample_l](dxbc.md#inst_SAMPLE_L): here the application provides LOD as an operand, so no derivative calculation
is required, and there is no issue with flow control.

- [sample_d](dxbc.md#inst_SAMPLE_D): here the application provides derivatives as input operands, so there is no
issue with flow control.

- [sample_c_lz](dxbc.md#inst_SAMPLE_C_LZ), [gather4](dxbc.md#inst_GATHER4), [gather4_c](dxbc.md#inst_GATHER4_C), [gather4_po](dxbc.md#inst_GATHER4_PO), [gather4_po_c](dxbc.md#inst_GATHER4_PO_C): here the LOD is fixed, so no derivative calculation is required,
and there is no issue with flow control.

Regardless of the restriction above, shader authors still must ensure that before
computing any derivative (or performing a texture sample that implicitly
computes a derivative) where permitted, the register containing the source data must have been
initialized for all execution paths beforehand. Initialization of temporary
registers is not validated or enforced in general.

<a id="quad-votes"></a>
<a id="quad-vote-interfaces"></a>
<a id="quadany"></a>
<a id="quadall"></a>
<a id="quad-uniformity"></a>

### Quad-uniform evaluation

For DXIL, derivatives of shader-computed values require [quad-uniform control flow](common-shader-internals.md#quad-uniformity), which can diverge across a primitive or wave. This restriction does not apply to derivatives of direct shader inputs. A shader must not compute a derivative from an uninitialized or inactive neighboring temporary value.

These restrictions also apply to texture coordinates when a [sampling operation uses implicit gradients](common-shader-internals.md#lod-operation-controls).

The [common quad vote definitions](common-shader-internals.md#quad-votes) and [quad-uniformity rules](common-shader-internals.md#quad-uniformity) govern the following pixel shader gradient examples.

<a id="quad-gradient-examples"></a>

#### Pixel shader gradient examples

The following examples demonstrate the utility of `QuadAny` by using `Sample`,
which implies gradient operations on the coordinate argument,
to affect only a portion of pixels not guaranteed to align to quad boundaries.

##### Example 1 - Valid use of direct shader input in divergent control flow

The coordinate used in `Sample(...)` is a direct shader input,
rather than a shader-computed temporary value.
The gradient operation is well-defined in this case,
even though it is not performed under *quad-uniform control flow*.

```hlsl
SamplerState s0 : register(s0);
Texture2D t0 : register(t0);

float4 main(float2 pos : SV_POSITION, float2 uv : TEXCOORD0) : SV_Target
{
    float4 ret = 0;
    if (pos.x > SCREEN_X)
    {
        ret = t0.Sample(s0, uv);
    }
    return ret;
}
```

##### Example 2 - Undefined use of shader computed value in divergent control flow

This example is not technically well-defined because it is reading
a shader-computed value in divergent control flow that is not *quad-uniform*.

```hlsl
SamplerState s0 : register(s0);
Texture2D t0 : register(t0);

float4 main(float2 pos : SV_POSITION, float2 uv : TEXCOORD0) : SV_Target
{
    float4 ret = 0;
    float2 temp_uv = modifyuv(uv);

    if (pos.x > SCREEN_X)
    {
        ret = t0.Sample(s0, temp_uv);
    }
    return ret;
}
```

However, the above example may be simple enough to work in practice,
even though the basic rule has been broken.
This modified version illustrates why the basic rule exists.

```hlsl
SamplerState s0 : register(s0);
Texture2D t0 : register(t0);

float4 do_work() { ... }

float4 main(float2 pos : SV_POSITION, float2 uv : TEXCOORD0) : SV_Target
{
    float4 ret = 0;
    float2 temp_uv = modifyuv(uv);

    if (pos.x <= SCREEN_X)
    {
        // the code in this branch may re-use the register used to store temp_uv
        // because temp_uv is never used by a thread that takes this branch.
        ret = do_work();
    }
    else
    {
        // Reading temp_uv from inactive lanes is thus undefined here.
        // Sample uses gradient operations, which read across lanes,
        // so those gradients may be undefined.
        ret = t0.Sample(s0, temp_uv);
    }
    return ret;
}
```

Even if the quad is operating in lock-step,
the code path that takes the first branch of the `if` will never use `temp_uv`,
making that register available to store other temporary values in `do_work()`.
Once lock-step execution reaches the `Sample` operation in the second block,
reading the `temp_uv` value from lanes that took a different branch
could now result in undefined gradient values.

##### Example 3 - Fixed by hoisting Sample to uniform control flow

This example demonstrates the naive way to fix the problem, by pulling (hoisting) the `Sample` operation out of the non-uniform control flow
to ensure well-defined gradients.
This is an operation FXC would have performed automatically to make the code legal.
But it is performing the `Sample` operation on every pixel,
even when it may only contribute to the result on a few of them.
This may result in extra memory bandwidth usage and worse performance.

```hlsl
SamplerState s0 : register(s0);
Texture2D t0 : register(t0);

float4 main(float2 pos : SV_POSITION, float2 uv : TEXCOORD0) : SV_Target
{
    float4 ret = 0;
    float2 temp_uv = modifyuv(uv);
    float4 sampled = t0.Sample(s0, temp_uv);

    if (pos.x > SCREEN_X)
    {
        ret = sampled;
    }
    return ret;
}
```

A more efficient approach would be to only perform the work on lanes in quads
where at least one lane in the quad will actually use the result.

##### Example 4 - Fixed using QuadAny for efficiency

This example uses QuadAny to ensure quad-uniform control flow
when calculating the coordinate and performing the Sample operation,
then assigns the result on just the pixels desired.
Only lanes in quads that have at least one pixel active under the condition
will perform the `Sample` operation and call `modifyuv`.

```hlsl
SamplerState s0 : register(s0);
Texture2D t0 : register(t0);

float4 main(float2 pos : SV_POSITION, float2 uv : TEXCOORD0) : SV_Target
{
    float4 ret = 0;
    bool cond = pos.x > SCREEN_X;

    if (QuadAny(cond))
    {
        float2 temp_uv = modifyuv(uv);
        float4 sampled_result = t0.Sample(s0, temp_uv);
        if (cond)
        {
            ret = sampled_result;
        }
    }
    return ret;
}
```

<a id="unordered-access"></a>

## UAV access in pixel shaders

UAV loads, stores, counter accesses and atomics execute per pixel shader invocation. Unlike a color output, a UAV write is not replicated across the samples that share a shader result.

A UAV write can take effect even if the invocation produces no render target updates. [Depth/stencil test timing](#execution-control) determines whether a failing test can prevent the write. A [discard](#coarse-discard) leaves earlier UAV writes intact. [Helper lanes](#helper-lanes) cannot modify UAV memory.

Ordinary UAV accesses need not follow primitive submission order. [Rasterizer ordered views](#rov-ordering) provide ordering for overlapping invocations. The shader must not use values that depend on UAV accesses to [compute derivatives](#uav-derivatives).

<a id="uav-only"></a>

### UAV-only rendering

When no render target or depth/stencil views are bound, viewports and scissors bound the rasterized area, independently of the dimensions of any UAVs.

With `ForcedSampleCount` zero, the [PSO sample count](rasterization.md#no-output-samples) determines the rasterization sample count and the shader can request sample-frequency execution. A nonzero [forced sample count](rasterization.md#uav-only) selects the rasterization pattern and prohibits sample-frequency execution.

<a id="execution-control"></a>
<a id="default-depth-stencil"></a>
<a id="default-final-value-testing"></a>

## Early and late depth/stencil execution

By default, [depth and stencil tests](output-merger.md#depth-stencil) must appear to run after pixel shading, using the final depth and stencil reference values. A failed test suppresses render target updates for that sample but does not cancel UAV writes.

The shader can instead [force the tests and updates to occur before shading](#early-depth-stencil). In either mode, tests operate per sample, even when one invocation shades a coarse pixel. The [depth bounds test](output-merger.md#depth-bounds), when enabled, uses the stored depth before the invocation's writes.

With default testing, an occlusion query counts samples that pass the tests and survive `SampleMask`, pixel shader output coverage, alpha-to-coverage and discard. The counts in this section assume `ForcedSampleCount` is zero. For other counts, see [forced sample count and occlusion](counters-queries-and-predication.md#occlusion), including the implementation choice when all output samples are suppressed.

<a id="early-rejection-as-an-optimization"></a>

### Early rejection as an optimization

Under default testing, an implementation may reject an invocation before shading if all its covered samples would fail and skipping the invocation preserves observable results. The implementation must disable this optimization when the shader declares UAV access or can write arbitrary depth. A [conservative depth output](#conservative-depth) can permit early rejection based on the declared depth constraint.

[Conservative rasterization](rasterization.md#conservative-depthstencil-test-interaction) can require depth values extrapolated outside the primitive. Some early depth culling hardware cannot account for those values. If the implementation uses early depth culling with conservative rasterization, the result is undefined. This exception concerns the optimization, not forced early tests and updates.

<a id="early-depth-stencil"></a>

### Forced early tests and updates

A pixel shader can require the implementation to perform the tests and depth/stencil writes before shading, whether or not the shader accesses UAVs. The shader selects this mode with `FORCE_EARLY_DEPTH_STENCIL` in the DXBC [dcl_globalFlags](dxbc.md#inst_globalFlagsDCL) declaration or the corresponding DXIL property set by `[earlydepthstencil]`.

At pixel frequency, the shader runs if any covered sample in the fine pixel passes. With coarse shading, the same decision spans all covered samples of the coarse pixel. At sample frequency, it applies to the individual sample. If no sample for an invocation passes, the invocation can run only as a [helper](#helper-lanes).

An invocation with passing samples can access UAVs. Its color and coverage outputs can affect only the passing samples. For example, if three samples in a 2x2 coarse pixel pass, the shader runs once, not three times. A UAV increment in the shader executes once. Shader depth and stencil exports are ignored. Neither output coverage nor discard reverses depth or stencil updates already made.

The [occlusion query](counters-queries-and-predication.md#occlusion) counts each sample that passes the tests before pixel shader execution. Nothing downstream changes the count.

<a id="rovs"></a>

## Rasterizer ordered views

<a id="rov-ordering"></a>

### Ordered overlapping invocations

<a id="vrs-raster-order-views"></a>
<a id="raster-order-views"></a>

Rasterizer ordered views (ROVs) order accesses to designated UAVs by overlapping pixel shader invocations in the same draw. At pixel frequency the interlock applies at a fine pixel coordinate. At sample frequency both the fine pixel coordinate and sample index must match. Note that it is the application's responsibility to ensure ordering between draws, if needed, for example with a [UAV barrier](synchronization.md#d3d12_resource_uav_barrier).

With coarse shading, the interlock operates at fine pixel granularity. Two invocations in the same draw overlap if their shading footprints include a common fine pixel, even if their primitives cover disjoint samples. For example, a 2x2 invocation whose primitive covers only the upper-left fine pixel overlaps a 1x1 invocation shading the lower-right fine pixel of that block.

> [!NOTE]
> **Provisional interpretation:** Hardware vendors have not yet confirmed whether ROV ordering is required when the shading footprints intersect but the primitives cover no common fine pixel.

For overlapping invocations, ROV accesses must follow [geometry submission order](vertex-processing.md#geometry-view-ordering). Writes must be visible to subsequent invocations and must not affect earlier reads. Reads must reflect preceding writes and must not observe later ones. Ordinary UAV accesses do not have this ordering guarantee.

For mesh workloads, see [Rasterization order](amplification-and-mesh-shaders.md#rasterization-order) for ordering guarantees and the exception for child mesh shader groups of one amplification shader group.

[Helper and discarded invocations](#helper-lanes) follow the same UAV access restrictions for ROVs.

<a id="rov-declarations"></a>

### Shader declarations

The Raster Ordered Views are declared with the following HLSL
Objects, and are only allowed in the Pixel Shader:

- `RasterizerOrderedBuffer`
- `RasterizerOrderedByteAddressBuffer`
- `RasterizerOrderedStructuredBuffer`
- `RasterizerOrderedTexture1D`
- `RasterizerOrderedTexture1DArray`
- `RasterizerOrderedTexture2D`
- `RasterizerOrderedTexture2DArray`
- `RasterizerOrderedTexture3D`

ROVs require [`OPTIONS.ROVsSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options). PSO creation validates the shader's requirement. They use ordinary UAV resources/descriptors with shader-declared rasterizer ordering. DXBC marks ordered UAV declarations. DXIL resource properties carry the ordered requirement.

<a id="outputs"></a>

## Outputs

A pixel shader invocation can supply up to eight color outputs (`SV_Target0` through `SV_Target7`) to the output merger. Each color output has space for four 32-bit components. The components can be floating-point or integer values, subject to the shader profile and render target format.

The shader can write a [coverage mask](#output-coverage) to exclude individual samples from updates. With [default depth/stencil testing](#default-depth-stencil), it can also replace the interpolated [depth](#depth-output) and the [stencil reference](#stencil-reference) set on the command list. The mask and stencil reference are unsigned integers. Depth is a 32-bit floating-point value.

<a id="vrs-depth"></a>
<a id="fine-depthstencil-resolution-and-exports"></a>
<a id="export-of-depth-and-stencil"></a>

With coarse shading, as with MSAA, all covered samples in the fine pixels share the invocation's source colors. The coverage mask can still exclude individual samples, and the output merger [blends](output-merger.md#blending) each surviving sample separately. Exporting depth or a stencil reference disables coarse shading on both VRS tiers.

<a id="output-writes"></a>

### Declared output writes

A pixel shader must statically declare the components it writes for each color output. Different outputs can declare different sets of components. DXBC uses the component mask in each [`dcl_output`](dxbc.md#inst_oDCL) declaration. DXIL records the components of each `SV_Target` in the [output signature](#dxil-signatures).

If the shader declares no color output for a render target slot, the output merger leaves that target unchanged, regardless of the write mask or blend mode. With [dual-source blending](output-merger.md#dual-source-blending), `SV_Target0` and `SV_Target1` both supply blend inputs for slot 0.

For a declared output, the output merger assumes that the shader supplies every declared component. If an invocation writes a component more than once, the last value written is the result. A declared component left unwritten has an undefined value. A [discarded invocation](#coarse-discard) supplies no outputs.

For example, suppose the shader declares all four components of `SV_Target0`. An invocation that writes only red leaves green, blue and alpha undefined. For unblended output, the application can use a red-only [write mask](output-merger.md#write-masks) for the draw to leave the other components unchanged. With blending, even the red result can be undefined if the blend equation uses the unwritten source alpha.

A pixel shader with no declared outputs can still discard an invocation or write to UAVs. [Pipeline statistics](counters-queries-and-predication.md#pipeline-statistics-psinvocations) count its invocations. In contrast, if the pipeline has no pixel shader and both `DepthEnable` and `StencilEnable` are `FALSE`, [rasterization is disabled](rasterization.md#rasterization-enable) and `CInvocations` and `CPrimitives` do not increment.

<a id="depth-output"></a>

### Depth output

If a Shader intends to write to oDepth, it must be [declared](dxbc.md#inst_oDepthDCL) statically in the Shader, just as o# registers.
A DXIL pixel shader may declare only one [depth semantic](dxil.md#validation-rules). Under [default testing](#default-depth-stencil), the declared depth replaces the interpolated depth for the depth comparison, if enabled. [Forced early testing](#early-depth-stencil) ignores the depth export. Failure to write oDepth when declared results in undefined behavior
(which may or may not include discard of the pixel/sample). This is consistent with the undefined behavior when not writing to
declared o#. In pixel-frequency execution, the single oDepth output is replicated to all samples for their unique depth tests. In
sample-frequency execution, each sample gets a Pixel Shader invocation, so oDepth can provide unique values per-sample.

If a developer wants to control whether depth gets written to the depth buffer, the Output Merger has a depth write enable state,
which at Draw*() granularity can control the write, which is consistent with the handling of o# register writes as well.
If a developer wishes to obtain the behavior where not writing to oDepth results in discard of the pixel, the application can always
use the [discard](dxbc.md#inst_DISCARD) instruction explicitly.

<a id="depth-range"></a>

#### Depth value range

Any float32 value including +/-INF and NaN can be written to oDepth. See [depth clamping and conversion](output-merger.md#depth-clamp).

<a id="conservative-depth"></a>

### Conservative depth output

Conservative oDepth provides knowledge of the correspondence between oDepth and the rasterizer generated depth in a pixel shader.
This enables early depth culling and depth modification to be used together.

Under [default depth testing](#default-depth-stencil), declaring an arbitrary depth output disables early depth culling. A shader can instead promise to write a depth less than or equal to, or greater than or equal to, the rasterizer depth. This permits early depth culling when the conservative depth mode and [comparison mode](#conservative-depth-modes) are compatible.

If a Shader intends to use conservative depth writes, it must be [declared](dxbc.md#inst_ConservativeoDepthDCL) statically in the Shader with parameters
`SV_DepthGreaterEqual` or `SV_DepthLessEqual`.
If the shader chooses SV_DepthGreaterEqual or SV_DepthLessEqual, then the shader promises that it never writes smaller or larger values (respectively) than the
rasterizer depth value. Breaking this promise results in undefined behavior.

The valid range is identical to that for standard oDepth.

<a id="conservative-depth-modes"></a>

#### Compatible comparison modes

`SV_DepthGreaterEqual`:

If the shader declares the depth output as SV_DepthGreaterEqual, the system assumes it can enable early depth cull when the depth
comparison mode is "less" or "less or equal".

`SV_DepthLessEqual`:

If the shader declares the depth output as SV_DepthLessEqual, the system assumes it can enable early depth cull when the depth
comparison mode is "greater" or "greater or equal".

Using SV_DepthGreaterEqual and SV_DepthLessEqual is valid with any depth mode, but the early depth cull will be disabled if the knowledge of GreaterEqual/LessEqual is not compatible with the early depth cull optimization.

<a id="conservative-depth-clamp"></a>

#### Promise violations and compiler declarations

Implementations may choose to pick a particular behavior when the app breaks the promises described above by clamping to the
rasterizer depth. The rasterizer depth value that would be used to clamp against is the centroid depth value if the shader is executing at pixel-frequency
or sample depth at sample-frequency.
If a shader declares conservative depth and inputs position, the HLSL compiler requires linear_noperspective_centroid or linear_noperspective_sample interpolation unless the shader already runs at sample frequency.

The shader can also ask for position to be interpolated with linear_noperspective_sample, but that makes the shader run at sample-frequency,
so the situation is simpler given there is a depth per sample and thus a clamp per sample. Similarly, if the shader is running at sample
frequency for some other reason (such as inputting sample index), input depth can be interpolated in any valid way, unaffected by
whether or not the shader is outputting conservative depth.

**History (2025).** This clamping was originally intended to be performed by either the HLSL compiler or by the driver (spec was ambiguous), avoiding undefined behavior.
But it appears tests weren't authored to verify clamping, so it turns out the compiler and many implementations haven't performed clamping for years (and it isn't worth starting to clamp now that this was noticed in 2025).

The compiler enforcement of interpolation mode described here was always present on the assumption that clamping is happening, and it isn't being removed.

The purpose for requiring centroid in pixel-frequency execution is that it guarantees the clamp is done against a safe depth value
within the gamut of the covered samples, thus not violating any traditional depth optimizations. More ideal would have been to
pick the min or max covered sample, depending on which conservative depth mode is chosen, but that would have been too costly
to require hardware to compute for the benefit. It was deemed adequate to use an existing interpolation mode – centroid.

<a id="output-coverage"></a>

### Output coverage

A pixel shader can write `SV_Coverage` (`oMask` in DXBC) to suppress updates to individual samples. Writing it disables [alpha-to-coverage](output-merger.md#alpha-to-coverage). With `ForcedSampleCount` zero, the output mask is ANDed with primitive coverage and [`SampleMask`](output-merger.md#sample-mask). It cannot restore a masked sample. With a [forced sample count](rasterization.md#forced-pattern-behavior), the output mask applies to output samples, not to the forced rasterization pattern.

At sample frequency, only bit *s* affects the invocation for sample *s*. The same sample selection applies to alpha-to-coverage when enabled.

On VRS Tier 1, declaring the output disables coarse shading. On Tier 2, a coarse invocation writes the [same packed layout as input coverage](#vrs-sv_coverage). For example, at 2x2 with 4x MSAA, writing `0xF000` retains only eligible samples in the upper-left fine pixel.

DXBC shaders must [declare `oMask`](dxbc.md#inst_oMaskDCL) before writing it. If the shader declares the output but fails to write it, its contents are undefined. A shader can write coverage alone, for example in a depth prepass. Unlike [discard](#coarse-discard), this can suppress only part of the invocation’s coverage.

<a id="stencil-reference"></a>

### Shader stencil reference

`SV_StencilRef` is a scalar `uint` output. At pixel frequency its reference is used for the covered samples of that invocation. Sample-frequency execution can provide separate values.

Under [default testing](#default-depth-stencil), the shader replaces the [stencil reference for the selected face](output-merger.md#stencil) for both the stencil test and `D3D12_STENCIL_OP_REPLACE`. The stencil write mask still applies. [Forced early tests and updates](#early-depth-stencil) ignore the shader reference.

This feature is optional. To test for its support, check the *PSSpecifiedStencilRefSupported* boolean field of [**D3D12\_FEATURE\_DATA\_D3D12\_OPTIONS**](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) using [**CheckFeatureSupport**](devices-and-capabilities.md#id3d12device-checkfeaturesupport).

<a id="vrs"></a>

## Variable rate shading

Variable rate shading (VRS) lets the application vary the coarse pixel size after allocating the render target. Both tiers support a [per-draw rate](#vrs-command). Tier 2 can [combine](#vrs-combiners) that rate with a [per-primitive rate](#vrs-primitive) and a [screen-space image](#vrs-image) to vary the rate within a draw.

The effective rate determines [which samples share an invocation](#invocation), [coverage mask layout](#vrs-sv_coverage), [attribute evaluation locations](#vrs-center) and [derivative spacing](#derivatives). It also affects the extent of [discard](#coarse-discard) and the [fine pixels subject to ROV ordering](#rov-ordering).

<a id="vrs-support"></a>

<a id="coarse-pixel-size-support"></a>

### Coarse size and MSAA support

Both tiers accept requests for the basic coarse rates below. The additional rates require [`AdditionalShadingRatesSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6). Neither tier supports combinations that require tracking more than 16 samples per pixel shader invocation.

| MSAA samples | Basic coarse rates | Additional-cap coarse rates |
|---|---|---|
| 1 | 1x2, 2x1, 2x2 | 2x4, 4x2, 4x4 |
| 2 | 1x2, 2x1, 2x2 | 2x4 |
| 4 | 1x2, 2x1, 2x2 | none |
| 8 or 16 | none | none |

Fine 1x1 execution is separate from coarse rate support. The sixteen-samples-per-coarse-invocation ceiling is necessary, not sufficient: for example, 4x2 at 2x MSAA is not supported although its product is sixteen.

<a id="vrs-tiering"></a>

<a id="tier-1"></a>
<a id="tier-2"></a>
<a id="list-of-caps"></a>

### Tiers and capabilities

Tier 1 uses a single command list rate for the draw. Tier 2 combines contributions and guarantees the requested rate for [supported combinations](#vrs-grid).

| **Feature** | **Tier 1** | **Tier 2** |
| --- | --- | --- |
| Per draw rate selection | Y | Y |
| Supports request for 1x1 and [basic coarse rates](#vrs-support) | Y | Y |
| Shading rate 1x2 is guaranteed available if requested | N | Y |
| Coarse shading is guaranteed available when programmable sample positions are used | N | Y |
| Coarse shading is guaranteed available when conservative rasterization is used | N | Y |
| [Additional coarse pixel sizes](#vrs-support) | CAP (AdditionalShadingRatesSupported) | CAP (AdditionalShadingRatesSupported) |
| Per provoking vertex rate selection when one viewport is used without writing `SV_ViewportArrayIndex` | N | Y |
| Per provoking vertex rate selection when multiple viewports are used or `SV_ViewportArrayIndex` is written | N | CAP (PerPrimitiveShadingRateSupportedWithViewportIndexing) |
| Screenspace image-based rate selection | N | Y |
| SV_ShadingRate PS input | N | Y |
| Shader can get or set SV_Coverage when coarse pixel shading is used | N | Y |
| [SampleMask](#vrs-tier-mask) may be something other than full mask when coarse pixel shading is used | N | Y |
| Pull model can be used when coarse pixel shading is used | N | Y |

`PerPrimitiveShadingRateSupportedWithViewportIndexing` does not enable different shading rates per viewport. A shader can vary the primitive rate [by view instance](#vrs-primitive).

<a id="vrs-types"></a>

### VRS capability and combiner types

VRS capability fields are reported in [`D3D12_FEATURE_DATA_D3D12_OPTIONS6`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6).

```cpp
typedef enum D3D12_VARIABLE_SHADING_RATE_TIER
{
    D3D12_VARIABLE_SHADING_RATE_TIER_NOT_SUPPORTED = 0,
    D3D12_VARIABLE_SHADING_RATE_TIER_1 = 1,
    D3D12_VARIABLE_SHADING_RATE_TIER_2 = 2,
} D3D12_VARIABLE_SHADING_RATE_TIER;
```

<a id="d3d12_feature_data_d3d12_options10"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS10

Query: `D3D12_FEATURE_D3D12_OPTIONS10` with [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS10
{
    BOOL VariableRateShadingSumCombinerSupported;
    BOOL MeshShaderPerPrimitiveShadingRateSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS10;
```

##### Members

`VariableRateShadingSumCombinerSupported`

[out] Indicates support for the [SUM shading-rate combiner](#vrs-combiners).

`MeshShaderPerPrimitiveShadingRateSupported`

[out] Indicates support for [per-primitive shading rates from mesh shaders](#vrs-primitive).

#### D3D12_SHADING_RATE_COMBINER

```cpp
typedef enum D3D12_SHADING_RATE_COMBINER
{
    D3D12_SHADING_RATE_COMBINER_PASSTHROUGH = 0,
    D3D12_SHADING_RATE_COMBINER_OVERRIDE = 1,
    D3D12_SHADING_RATE_COMBINER_MIN = 2,
    D3D12_SHADING_RATE_COMBINER_MAX = 3,
    D3D12_SHADING_RATE_COMBINER_SUM = 4,
} D3D12_SHADING_RATE_COMBINER;
```

<a id="vrs-encodings"></a>

### Rate encodings

```cpp
enum D3D12_SHADING_RATE
{
    D3D12_SHADING_RATE_1X1 = 0x0, // No change to shading rate
    D3D12_SHADING_RATE_1X2 = 0x1, // Reduces vertical resolution 2x
    D3D12_SHADING_RATE_2X1 = 0x4, // Reduces horizontal resolution 2x
    D3D12_SHADING_RATE_2X2 = 0x5, // Reduces both axes by 2x
    D3D12_SHADING_RATE_2X4 = 0x6, // Reduce horizontal res 2x, vertical by 4x
    D3D12_SHADING_RATE_4X2 = 0x9, // Reduce horizontal res 4x, vertical by 2x
    D3D12_SHADING_RATE_4X4 = 0xA, // Reduces both axes by 4x
};
```
The values are organized so that shading rates are easily decomposable into two axes, where each axis’s values are compactly represented in logarithmic space:

```cpp
enum D3D12_AXIS_SHADING_RATE
{
    D3D12_AXIS_SHADING_RATE_1X = 0x0,
    D3D12_AXIS_SHADING_RATE_2X = 0x1,
    D3D12_AXIS_SHADING_RATE_4X = 0x2
};
```

For example, the following expression encodes a 2x1 rate:

```cpp
#define D3D12_SHADING_RATE_X_AXIS_SHIFT 2
#define D3D12_SHADING_RATE_VALID_MASK 3
#define D3D12_MAKE_COARSE_SHADING_RATE(x,y) ((x) << D3D12_SHADING_RATE_X_AXIS_SHIFT | (y))
D3D12_MAKE_COARSE_SHADING_RATE(
    D3D12_AXIS_SHADING_RATE_2X,
    D3D12_AXIS_SHADING_RATE_1X)
```

These macros extract the two axis values from a packed rate such as SV_ShadingRate:

```cpp
#define D3D12_GET_COARSE_SHADING_RATE_X_AXIS(x) (((x) >> D3D12_SHADING_RATE_X_AXIS_SHIFT) & D3D12_SHADING_RATE_VALID_MASK)
#define D3D12_GET_COARSE_SHADING_RATE_Y_AXIS(y) ((y) & D3D12_SHADING_RATE_VALID_MASK)
```

<a id="vrs-command"></a>

### Command level contribution

The application sets the per-draw rate with [RSSetShadingRate](#rssetshadingrate). The method takes a [D3D12_SHADING_RATE](#vrs-encodings) value and an optional pair of [combiners](#vrs-combiners) that control the other contributions.

<a id="vrs-primitive"></a>

### Primitive contribution

A system value provides the ability to specify a shading rate term as either a per-primitive or per-provoking-vertex attribute. This settable semantic is SV_ShadingRate. SV_ShadingRate exists as part of shader model 6_4.

The SV_ShadingRate attribute is flat-shaded— that is, propagated to all pixels in the current triangle or line primitive. Use of SV_ShadingRate can enable finer-grained control of image quality compared to the other shading rate specifiers.

On Tier 2, VS and GS can set `SV_ShadingRate` independently of mesh shader rate support. MS can also set it subject to the capability below. No other stage can set it.

The application must not set `SV_ShadingRate` from a mesh shader unless [`MeshShaderPerPrimitiveShadingRateSupported`](#d3d12_feature_data_d3d12_options10) is `TRUE`. Violating this requirement results in undefined rendering behavior.

When specifying a shader rate by vertex attribute:
* If a geometry shader or mesh shader is used, shading rate can be specified through that.
* If a geometry shader or mesh shader is not used, the shading rate is specified by the provoking vertex.

If a VS, GS or MS sets SV_ShadingRate but no per-primitive contribution is enabled through the combiners, the semantic-setting has no effect.
If no value for SV_ShadingRate is specified per-primitive, a shading rate value of 1x1 is assumed as the per-primitive contribution.

#### Interaction with View Instancing
Applications can output SV_ShadingRate in a view-dependent manner. To put it another way: if an application outputs different SV_ShadingRates for different values of SV_ViewID, the resulting view instances have different per-primitive shading rates.

<a id="vrs-image"></a>

### Screen-space image

On Tier 2 and higher, pixel shading rate can be specified by a screen-space image.

The screen-space image allows the app to create an “LOD mask” image indicating regions of varying quality, such as areas which will be covered by motion blur, depth-of-field blur, transparent objects, or HUD UI elements. The resolution of the image is in macroblocks, not the resolution of the render target. In other words, the subsampling data is specified at a granularity of 8x8 or 16x16 pixel tiles as indicated by the VRS tile size.

#### Tile size
[`OPTIONS6.ShadingRateImageTileSize`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6) reports the supported tile size.

Tiles are square, and the size refers to the tile’s width or height in texels.

If the hardware does not support Tier 2 variable rate shading, the capability query for the tile size will yield 0.

If the hardware does support Tier 2 variable rate shading, the tile size is one of
* 8
* 16

#### Screen space image size
For a render target of size {rtWidth, rtHeight}, using a given tile size called VRSTileSize, the screen space image that will cover it is of dimensions

```
 {ceil((float)rtWidth / VRSTileSize), ceil((float)rtHeight / VRSTileSize)}.
```

The screenspace image’s top left (0, 0) is locked to the render-target’s top left (0, 0).

To look up the (x,y) co-ordinate of a tile that corresponds to a particular location in the render target, divide the window-space co-ordinates of (x, y) by the tile size, ignoring fractional bits.

If the screen space image is larger than it needs to be for a given render target, the extra portions at the right and/or bottom are not used.

If a read is outside the image, the image contributes 1x1 before [combination](#vrs-combiners), rather than forcing the final rate to 1x1.

#### Format, layout, resource properties
The application must use a non-array `TEXTURE2D` resource with format `DXGI_FORMAT_R8_UINT` and texture layout `UNKNOWN`. It must explicitly specify one mip level, a sample count of 1 and sample quality 0. The resource must not reside on an `UPLOAD` or `READBACK` heap.

The expected way in which the screen-space image data is populated is to either
1.	Write the data using a compute shader; the screen-space image is bound as a UAV
2.	Copy the data to the screen-space image

When creating the screen-space image, the following flags are permitted:
* NONE
* ALLOW_UNORDERED_ACCESS
* DENY_SHADER_RESOURCE

The following flags are not permitted:
* ALLOW_RENDER_TARGET
* ALLOW_DEPTH_STENCIL
* ALLOW_CROSS_ADAPTER
* ALLOW_SIMULTANEOUS_ACCESS
* VIDEO_DECODE_REFERENCE_ONLY

#### Data
Each byte of the screen space image corresponds to a value of the [`D3D12_SHADING_RATE`](#vrs-encodings) enum.

#### Resource state
With legacy barriers, the application must ensure that the image is in the read-only `D3D12_RESOURCE_STATE_SHADING_RATE_SOURCE` state when a draw executes with the image bound. Validation checks the state at draw time. The resource can be in another state when the application calls [RSSetShadingRateImage](#rssetshadingrateimage). The application must transition the image out of the read-only state before writing it again.

For enhanced barriers, use `D3D12_BARRIER_LAYOUT_SHADING_RATE_SOURCE` with `D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE` and the applicable `D3D12_BARRIER_SYNC_PIXEL_SHADING` synchronization. See [layout transitions](synchronization.md#layout-transitions) and [barrier access](synchronization.md#barrier-access).

#### Setting the image
The screen-space image for specifying shader rate is set on the command list.

No shader stage may read or write the resource while a draw uses it as its shading rate source.

A *null* screen-space image can be set for specifying shader rate. This has the effect of 1x1 being consistently used as contribution from the screen-space image. The screen-space image can initially be considered set to *null*.

#### Promotion and Decay
A screen-space image resource does not have any special implications with respect to promotion or decay.

<a id="vrs-combiners"></a>

### Combining contributions

`combiners[0]` combines the command list rate (A) with the primitive rate (B). `combiners[1]` combines that result (A) with the image rate (B). Each combiner operates on the logarithmic exponents for each axis: X is `(rate >> 2) & 3` and Y is `rate & 3`. For example, `SUM` of 2x1 and 1x2 gives 2x2.

![Combiners](../images/VariableRateShading/Combiners.PNG)

#### List of combiners
The following combiners are supported. Using a Combiner (C) and two inputs (A and B):
* Passthrough. C.xy = A.xy
* Override. C.xy = B.xy
* Higher quality. C.xy = min(A.xy, B.xy)
* Lower quality. C.xy = max(A.xy, B.xy)
* Apply cost B relative to A. C.xy = min(maxRate, A.xy + B.xy), also called "sum"

where *maxRate* is the largest permitted per-axis logarithmic shading rate on the device. This would be
* D3D12_AXIS_SHADING_RATE_2X (i.e., a value of 1), if AdditionalShadingRatesSupported is false
* D3D12_AXIS_SHADING_RATE_4X (i.e., a value of 2), if AdditionalShadingRatesSupported is true

The choice of combiner for variable rate shading is set on the command list through RSSetShadingRate.

If no combiners are ever set, they stay at the default which is passthrough.

If the source to a combiner is a D3D12_AXIS_SHADING_RATE which is not allowed in the support table, the input is sanitized to a shading rate that is supported.

If the output of a combiner does not correspond to a shading rate supported on the platform, the result is sanitized to a shading rate that is supported.

Application usage of the "sum" combiner is only permitted on Tier 2 when the VariableRateShadingSumCombinerSupported capability is TRUE. Using the "sum" combiner when the VariableRateShadingSumCombinerSupported is FALSE means undefined rendering behavior.

Tier 1 supports only the command list source. Selecting a combiner other than `PASSTHROUGH` is not by itself an API error on Tier 1.

The sanitization rules in this section apply to unsupported contributions from shaders and images and to unsupported combiner results.

<a id="vrs-grid"></a>

<a id="effective-rate-grids-and-interpolation"></a>

### Effective rate and grids

The [combiners](#vrs-combiners) produce the requested rate. The effective rate is the rate used for shading after applying the [rate and sample count limits](#vrs-support) and the following conditions. A fallback to 1x1 changes the shading rate, not the rasterization sample count.

<a id="vrs-tier-mask"></a>
<a id="vrs-tir"></a>
<a id="tir-target-independent-rasterization"></a>
<a id="discard-tir-and-rov-interactions"></a>

| Condition | Effect |
| --- | --- |
| [Sample-frequency execution](#sample-frequency) | Shade individual covered samples instead of a coarse pixel. |
| [Depth or stencil export](#vrs-depth) | Both tiers require fine shading. |
| Tier 1 with a non-full `SampleMask`, an input or output `SV_Coverage` declaration, or [pull model evaluation](#pull-model) | Coarse shading is disabled. |
| Tier 1 with a 1x2 request, [programmed sample positions](rasterization.md#programmable-samples) or [conservative rasterization](rasterization.md#conservative-overview) | The implementation may fall back to fine shading. |
| [Target-independent rasterization](rasterization.md#target-independent) | Coarse shading is unsupported. |

<a id="positioning-of-the-coarse-pixel-grid"></a>
<a id="vrs-tiles"></a>
<a id="tiles-and-coarse-pixels-sizing"></a>
<a id="tiles-and-coarse-pixels-positioning"></a>

#### Coarse pixels and tiles

The alignment of the coarse pixel grid relative to the upper-left corner of the render target can vary between implementations. On Tier 2, a VRS tile is the area of the render target corresponding to one [shading rate image texel](#tile-size). Each primitive uses one shading rate throughout a tile, regardless of which sources contribute to that rate.

The tile dimensions are even multiples of the corresponding coarse pixel dimensions. The coarse pixel grid aligns with the tile grid so that no coarse pixel straddles a tile boundary.

<a id="vrs-query"></a>

### Reading the effective shading rate

On Tier 2, a pixel shader using SM6.4 or later can read the effective rate for its invocation through `SV_ShadingRate`. This `uint` input uses the [D3D12_SHADING_RATE encoding](#vrs-encodings). It reports 1x1 when coarse shading is not in use.

> **Remarks on Deferred Shading**
>
> Deferred shading applications’ lighting passes may need to know which shading rate was used for which area of the screen. This is so their lighting pass dispatches can launch at a coarser rate. The SV_ShadingRate variable can be used to accomplish this if it is written out to the gbuffer.

> **Remark on Tier 1 devices**
> Tier 1 devices do not support SV_ShadingRate. But, if an application needs to query the shading rate on Tier 1 hardware, it could work around this limitation by taking X and Y screen-position gradients to ascertain coarse pixel width and height respectively.

<a id="rssetshadingrate"></a>

### ID3D12GraphicsCommandList5::RSSetShadingRate

<a id="rssetshadingrate-declaration"></a>

#### Declaration

```cpp
void RSSetShadingRate(
  D3D12_SHADING_RATE                baseShadingRate,
  const D3D12_SHADING_RATE_COMBINER *combiners
);
```

<a id="rssetshadingrate-behavior"></a>

#### Behavior

`RSSetShadingRate` sets the base shading rate and the two [combiners](#vrs-combiners) on the command list. See [shading rate command list state](command-list-state.md#shading-rate). [Predication](counters-queries-and-predication.md#predication-operation-matrix) does not suppress this state-setting command. The application may change the shading rate inside a render pass.

<a id="rssetshadingrate-validation"></a>

Validation diagnoses invalid rate and combiner values. See [Combining contributions](#vrs-combiners) for the `SUM` capability requirement.

<a id="rssetshadingrate-parameters"></a>

#### Parameters

[`baseShadingRate`](#vrs-encodings)

The application must specify a supported shading rate for the command list.

[`combiners`](#d3d12_shading_rate_combiner)

Optional. If non-NULL, `combiners` must point to exactly two valid combiner values (`D3D12_RS_SET_SHADING_RATE_COMBINER_COUNT`). NULL sets both to `PASSTHROUGH` rather than retaining the previous pair. The [SUM capability](#vrs-combiners) is independent of `AdditionalShadingRatesSupported`.

#### Return values

Returns no value.

<a id="rssetshadingrateimage"></a>

### ID3D12GraphicsCommandList5::RSSetShadingRateImage

<a id="rssetshadingrateimage-declaration"></a>

#### Declaration

```cpp
void RSSetShadingRateImage(
  ID3D12Resource *shadingRateImage
);
```

<a id="rssetshadingrateimage-behavior"></a>
<a id="rssetshadingrateimage-validation"></a>

#### Behavior

`RSSetShadingRateImage` sets the optional [screen-space shading rate image](#vrs-image) and requires VRS Tier 2. The [second combiner](#vrs-combiners) controls whether the image contributes. Its default value, `PASSTHROUGH`, ignores the image.

[Predication](counters-queries-and-predication.md#predication-operation-matrix) does not suppress this state-setting command. The application may change the shading rate image inside a render pass. See [shading rate command list state](command-list-state.md#shading-rate) and [resource lifetime](execution.md#lifetime).

<a id="rssetshadingrateimage-parameters"></a>

#### Parameters

[`shadingRateImage`](#vrs-image)

If non-NULL, `shadingRateImage` must point to a resource that meets the image requirements. NULL contributes 1x1 everywhere.

#### Return values

Returns no value.

## Driver interfaces

See [Pixel shader driver creation](pipeline-state.md#driver-shader-objects) and [Device slots](pipeline-state.md#driver-object-slots).

<a id="driver-hardware"></a>
<a id="driver-and-hardware-contract"></a>

### Variable rate shading driver state

<a id="driver-vrs-state"></a>

#### Shading rate and image binding

In `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124`, shading rate selection participates in [runtime bypass](execution.md#work-command-handles). Shading rate image binding uses driver handles.

| Member | Signature | API contract |
| --- | --- | --- |
| `pfnRSSetShadingRate` | `PFND3D12DDI_RS_SET_SHADING_RATE_0114` | [RSSetShadingRate](#rssetshadingrate) |
| `pfnRSSetShadingRateImage` | `PFND3D12DDI_RS_SET_SHADING_RATE_IMAGE_0062` | [RSSetShadingRateImage](#rssetshadingrateimage) |

<a id="d3d12ddi-shading-rate-0062"></a>
<a id="d3d12ddi-shading-rate-combiner-0062"></a>

```cpp
typedef enum D3D12DDI_SHADING_RATE_0062
{
    D3D12DDI_SHADING_RATE_0062_1X1 = 0x0,
    D3D12DDI_SHADING_RATE_0062_1X2 = 0x1,
    D3D12DDI_SHADING_RATE_0062_2X1 = 0x4,
    D3D12DDI_SHADING_RATE_0062_2X2 = 0x5,
    D3D12DDI_SHADING_RATE_0062_2X4 = 0x6,
    D3D12DDI_SHADING_RATE_0062_4X2 = 0x9,
    D3D12DDI_SHADING_RATE_0062_4X4 = 0xA
} D3D12DDI_SHADING_RATE_0062;

typedef enum D3D12DDI_SHADING_RATE_COMBINER_0062
{
    D3D12DDI_SHADING_RATE_COMBINER_0062_PASSTHROUGH = 0,
    D3D12DDI_SHADING_RATE_COMBINER_0062_OVERRIDE = 1,
    D3D12DDI_SHADING_RATE_COMBINER_0062_MIN = 2,
    D3D12DDI_SHADING_RATE_COMBINER_0062_MAX = 3,
    D3D12DDI_SHADING_RATE_COMBINER_0062_SUM = 4,
} D3D12DDI_SHADING_RATE_COMBINER_0062;
```

<a id="ddi-rate"></a>

#### PFND3D12DDI_RS_SET_SHADING_RATE_0114

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RS_SET_SHADING_RATE_0114 )(
    D3D12DDI_API_HCOMMANDLIST hApiCommandList,
    D3D12DDI_SHADING_RATE_0062 ShadingRate,
    _In_reads_opt_(D3D12_RS_SET_SHADING_RATE_COMBINER_COUNT)
    const D3D12DDI_SHADING_RATE_COMBINER_0062* Combiners);
```

##### Parameters

[`Combiners`](#d3d12ddi-shading-rate-combiner-0062)

[in, optional] If `Combiners` is non-null, the driver must capture both values during the call. A null pointer selects two `PASSTHROUGH` values.

<a id="ddi-image"></a>

#### PFND3D12DDI_RS_SET_SHADING_RATE_IMAGE_0062

<a id="parameters-3"></a>

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RS_SET_SHADING_RATE_IMAGE_0062 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HRESOURCE hShadingRateImage);
```
