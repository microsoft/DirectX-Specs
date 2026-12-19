<a id="pixel-shaders"></a>

# Pixel shaders

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-stage:0:authored:migration-36b1964e2a68401b-0 -->A pixel shader receives interpolated primitive attributes and system values from the rasterizer. It can supply color, depth, coverage and a stencil reference to the output merger. It can also access shader resources and unordered access views (UAVs), even when it declares no outputs.<!-- d3d12-review-inline:end:pixel-shaders:N-stage:0:authored:migration-36b1964e2a68401b-0 --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:N-dxil-model:2:authored:migration-5747b3bde7360df9-0 -->For ray queries in a pixel shader, see [Inline raytracing](ray-traversal.md#inline-raytracing).<!-- d3d12-review-inline:end:pixel-shaders:N-dxil-model:2:authored:migration-5747b3bde7360df9-0 --></ins>

<a id="invocation"></a>

## Invocation frequencies

<ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:8:modified:fine-baseline -->With fine 1x1 shading, each primitive produces one candidate invocation per covered pixel (pixel-frequency) or per covered sample (sample-frequency).<!-- d3d12-review-inline:end:pixel-shaders:architecture:8:modified:fine-baseline --></ins> Sample-frequency execution is chosen
if the Pixel Shader declares any input as needing [sample-frequency evaluation](#pixel-quads).

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:77:modified:7 -->In either execution frequency, hardware may cull invocations early subject to the [depth/stencil execution mode](#execution-control).<!-- d3d12-review-inline:end:pixel-shaders:destination:77:modified:7 --></ins>

In pixel-frequency operation, even though the Pixel Shader is invoked once per covered pixel, the depth/stencil tests
occur for each covered sample, and samples that pass the tests are each blended to RenderTargets with the replicated Pixel Shader
output color(s). In contrast, for sample-frequency execution, since the Pixel Shader is run once for
each covered sample, there is a unique set of Pixel Shader outputs to go with the unique depth/stencil operation for each sample - this
is pure "supersampling".

<a id="pixel-quads"></a>

### Pixel quads and coarse execution

In either pixel- or sample-frequency execution, note the minimum atom size for shader execution is actually 2x2 blocks of shaders,
to support derivative calculations via x/y deltas between shader invocations. This means there may be dummy invocations off the
edge of a primitive to fill out the minimum 2x2 size.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-frequency-scope:0:authored:migration-4ae590a8d3c35220-0 -->The pixel-frequency and sample-frequency descriptions in [Invocation frequencies](#invocation) use fine 1x1 pixels. [VRS](#vrs) can shade several fine pixels as one coarse invocation while retaining fine pixel/sample coverage and depth/stencil storage. A derivative quad consists of a 2x2 set of pixel shader invocations at the applicable shading frequency. Sample-frequency execution forms quads for the relevant sample index; helper invocations fill required neighboring positions.<!-- d3d12-review-inline:end:pixel-shaders:N-frequency-scope:0:authored:migration-4ae590a8d3c35220-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:modified:forced-count -->Reading `SV_SampleIndex` or requesting sample-frequency input evaluation selects sample-frequency execution. A shader must not request sample-frequency execution with a [forced sample count](rasterization.md#forced-pattern-behavior). Otherwise rendering results are undefined. See [Early and late depth/stencil execution](#execution-control) and [Discard and helper invocations](#helper-lanes). [Pipeline statistics](counters-queries-and-predication.md#pipeline-statistics) count actual pixel shader invocations, not every geometric candidate.<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:modified:forced-count --></ins>

<a id="sample-frequency"></a>

### Sample-frequency primitive behavior

<ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:5:modified:primitive-samples -->At sample frequency, each invocation can identify its sample by index. For the effect of<!-- d3d12-review-inline:end:pixel-shaders:architecture:5:modified:primitive-samples --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:95:modified:8 -->the [sample mask](output-merger.md#sample-mask)<!-- d3d12-review-inline:end:pixel-shaders:destination:95:modified:8 --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:6:modified:primitive-rules -->on invocation candidates, see [Covered samples](rasterization.md#multisample-coverage). For [points](rasterization.md#point-coverage) and [quadrilateral lines](rasterization.md#quadrilateral-lines), see [point attributes](rasterization.md#point-state) and [line interpolation](rasterization.md#line-sampling), respectively.<!-- d3d12-review-inline:end:pixel-shaders:architecture:6:modified:primitive-rules --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:7:modified:primitive-routes -->For [aliased lines](rasterization.md#aliased-lines) and [alpha-antialiased lines](rasterization.md#alpha-lines), [sample-frequency execution](rasterization.md#sample-frequency) is defined only when the sample count is one. See also [overlapping center samples](rasterization.md#center-patterns).<!-- d3d12-review-inline:end:pixel-shaders:architecture:7:modified:primitive-routes --></ins>

<a id="sample-invariance"></a>

### Pixel-frequency input invariance

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:109:modified:9 -->Consider a Pixel Shader that operates only on [pixel-frequency inputs](#interpolation).
Implementations need only execute the shader once per pixel and replicate the results to all samples in the pixel.
Now suppose code is added to the shader that generates new outputs based on reading sample-frequency inputs. The existing
pixel-frequency part of the shader behaves identically to before. Even though the shader will now execute at sample-frequency
(so the new outputs can vary per-sample), each invocation produces the same result for the original outputs.<!-- d3d12-review-inline:end:pixel-shaders:destination:109:modified:9 --></ins>

Though this example happens to separate out the different interpolation frequencies to highlight their invariance,
of course it is perfectly valid in general for shader code to mix together inputs with any different interpolation modes.

<a id="representations"></a>

<a id="capabilities-and-representations"></a>

## Shader representations

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-stage:1:authored:migration-144213c1dd108e9a-0 -->Pixel shaders use DXBC for SM5.0 and SM5.1 or DXIL for SM6.x.<!-- d3d12-review-inline:end:pixel-shaders:N-stage:1:authored:migration-144213c1dd108e9a-0 --></ins>

### DXIL signatures

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-dxil-model:0:authored:migration-bbe6a776c3d88812-0 -->The `ps` shader model declaration and `dx.entryPoints` identify a final DXIL pixel shader. Input and output signature metadata describe user attributes and system values carried in the signatures. `LoadInput` and `StoreOutput` access the declared signature elements. `IsFrontFace` requires a scalar 32-bit integer signature element despite its HLSL `bool` spelling. Private computations use typed SSA values rather than a fixed bank of DXBC temporary registers.<!-- d3d12-review-inline:end:pixel-shaders:N-dxil-model:0:authored:migration-bbe6a776c3d88812-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-dxil-model:1:authored:migration-1de1796fc853f573-0 -->`SampleIndex`, `Coverage`, `InnerCoverage` and `ViewID` are obtained by their operations, not ordinary packed input signature elements. Barycentric inputs are declared in the signature but do not reserve ordinary interpolator storage.<!-- d3d12-review-inline:end:pixel-shaders:N-dxil-model:1:authored:migration-1de1796fc853f573-0 --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:32:authored:0 -->A DXIL pixel shader must not use both `Coverage` and `InnerCoverage` as inputs.<!-- d3d12-review-inline:end:pixel-shaders:destination:32:authored:0 --></ins>

<a id="dxbc-storage"></a>

### DXBC logical storage

The following registers are available in the ps_5_0 model:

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
| 32-bit output Element (o#) | 8 | w | 4 | n/a | n/a | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:51:modified:1 -->y<!-- d3d12-review-inline:end:pixel-shaders:destination:51:modified:1 --></ins> |
| Unordered Access View (u#) | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:52:modified:2 -->Profile/register ranges and binding tiers<!-- d3d12-review-inline:end:pixel-shaders:destination:52:modified:2 --></ins> | r/w | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:52:modified:3 -->Resource-defined<!-- d3d12-review-inline:end:pixel-shaders:destination:52:modified:3 --></ins> | n | n | y |
| <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:53:modified:4 -->32-bit float output depth (oDepth)<!-- d3d12-review-inline:end:pixel-shaders:destination:53:modified:4 --></ins> | 1 | w | 1 | n/a | n/a | y |
| 32-bit UINT output sample mask (oMask) | 1 | w | 1 | n/a | n/a | y |
| <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:55:authored:5 -->32-bit UINT stencil reference output<!-- d3d12-review-inline:end:pixel-shaders:destination:55:authored:5 --></ins> | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:authored:stencil-count -->1<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:authored:stencil-count --></ins> | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:authored:stencil-access -->w<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:authored:stencil-access --></ins> | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:authored:stencil-dimension -->1<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:authored:stencil-dimension --></ins> | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:authored:stencil-indexing -->n/a<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:authored:stencil-indexing --></ins> | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:authored:stencil-defaults -->n/a<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:authored:stencil-defaults --></ins> | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:authored:stencil-declaration -->y<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:authored:stencil-declaration --></ins> |

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:57:modified:6 -->SM5.1 register spaces/ranges and [binding tiers](binding.md#binding-capabilities) govern descriptors. The number of bound RTVs does not reduce the API UAV slot count available to a pixel shader. Ordinary declared shader inputs use the [graphics interface capacities](vertex-processing.md#geometry-interface-capacities). Native/minimum-precision types do not by themselves double those slot budgets.<!-- d3d12-review-inline:end:pixel-shaders:destination:57:modified:6 --></ins>

<a id="inputs"></a>

## Inputs

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:123:modified:10 -->In DXBC notation, a pixel shader can receive up to 32 four-component vectors of 32-bit values in `v#` registers. The rasterizer interpolates vertex attributes according to the [interpolation mode](#interpolation) declared in the pixel shader. For DXIL signature elements and operations, see [DXIL signatures](#dxil-signatures).<!-- d3d12-review-inline:end:pixel-shaders:destination:123:modified:10 --></ins>

If the primitive gets clipped before rasterization, the interpolation mode is honored during the clipping process as well.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-input-scope:1:authored:migration-33edeae69b91b287-0 -->For primitive and view identification, see [primitive ID](vertex-processing.md#primitive-id) and [view instancing](vertex-processing.md#geometry-view-instancing). View, layer and viewport values follow [rasterizer selection](rasterization.md#viewport-selection). For inner coverage, see [conservative rasterization](rasterization.md#conservative-innercoverage) and its [interaction with coarse shading](rasterization.md#conservative-vrs).<!-- d3d12-review-inline:end:pixel-shaders:N-input-scope:1:authored:migration-33edeae69b91b287-0 --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:0:authored:rate-input -->For `SV_ShadingRate`, see [Reading the effective shading rate](#vrs-query).<!-- d3d12-review-inline:end:pixel-shaders:architecture:0:authored:rate-input --></ins>

### DXBC input registers

A per-primitive value that can be [declared](../archive/D3D11_3_FunctionalSpec.htm#inst_vDCL_SV) for hardware to initialize in an input register component is the [IsFrontFace](rasterization.md#front-face) value, generated by the Rasterizer.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-inputs:2 -->A per-sample value that can be [declared](../archive/D3D11_3_FunctionalSpec.htm#inst_vDCL_SV) for hardware to initialize in an input register component is the [sampleIndex](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_SAMPLEINDEX), generated by the Rasterizer. Requesting
this input is one of the ways to force the Pixel Shader into sample-frequency execution.<!-- d3d12-review-inline:end:pixel-shaders:A-inputs:2 --></ins>

A per-pixel value that can be [declared](../archive/D3D11_3_FunctionalSpec.htm#inst_vDCL_SV) for hardware to initialize in an input register component is [Input Coverage](#input-coverage), which indicates which samples
in the pixel are covered by the primitive.

One of the input v# registers to the Pixel Shader can be declared with the name [position](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_POSITION),
which means it will be initialized with the pixel's float32 xyzw position. Note that w is the reciprocal of the linearly interpolated
1/w value. The position location can be chosen by appropriate choice of [interpolation mode](#interpolation):
LINEAR_NOPERSPECTIVE yields the pixel center, in which the xy components will have a fraction of 0.5f.
LINEAR_NOPERSPECTIVE_CENTROID yields the pixel [centroid](#centroid) location. LINEAR_NOPERSPECTIVE_SAMPLE yields the
sample location (and forces sample-frequency execution). <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:140:modified:11 -->For standard sample positions, [samplepos](rasterization.md#sample-shader-samplepos) gives the offset of a sample from the pixel center. Adding the offset to the pixel center gives the absolute location. With programmable sample positions the result is undefined.<!-- d3d12-review-inline:end:pixel-shaders:destination:140:modified:11 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:144:modified:12 -->For coarse shading, see [VRS interpolation](#vrs-center).<!-- d3d12-review-inline:end:pixel-shaders:destination:144:modified:12 --></ins>

<a id="input-depth"></a>

### Position depth and precision

For all the interpolation modes listed above that are valid for position input, the z and w values of position input are interpolated at the corresponding
xy coordinates.

Pixel Shader Input Z is not snapped to the precision of any depth buffer -> z and w input to the Pixel Shader are just interpolated floating point values.
In other words, the contents of the input position register are properties of the current pixel in the primitive being rendered, and have nothing to
do with what is in RenderTarget(s)/depth/stencil buffers.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-input-depth:2 -->Pixel Shader Input Z is required to NOT be clamped to the interval between the viewport depth endpoints (see also [viewport transform](rasterization.md#viewport-transform)), and required to not reflect any quantization to depth
format that is done before depth testing. Otherwise, Pixel Shader Input Z must exactly match the way fixed function Z interpolation is performed.<!-- d3d12-review-inline:end:pixel-shaders:A-input-depth:2 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:162:modified:13 -->With fine shading, suppose the shader reads Z at the same location used for fixed-function depth interpolation and writes it out unmodified. The resulting depth test and any update to the depth buffer must be identical to what would have happened if the shader did not input and output Z. For multisampling this comparison uses the corresponding sample location.<!-- d3d12-review-inline:end:pixel-shaders:destination:162:modified:13 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:166:modified:14 -->This does **not** mean that if a Pixel Shader reads a depth buffer generated with an identical rendering in a previous pass as an input Shader Resource View (SRV),
the PS input Z will match the value read from the SRV given the same primitive and location. The reason is that the values in the depth SRV reflect quantization/clamping which
has not been performed on the PS input Z. However, if the SRV format is float32, the interpolation locations match and the stored depth came from that unmodified interpolated Z, then it will exactly match the PS input Z except for clamping to the interval between the viewport depth endpoints.<!-- d3d12-review-inline:end:pixel-shaders:destination:166:modified:14 --></ins>

<a id="input-coverage"></a>

### Input coverage

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:174:modified:15 -->The pixel shader input `InputCoverage` is a 32-bit integer bitfield. Bit *i*, counting from the least significant bit, indicates whether the primitive covers sample *i*.<!-- d3d12-review-inline:end:pixel-shaders:destination:174:modified:15 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:178:modified:16 -->For a fine pixel with an *n*-sample rasterization pattern, the low *n* bits of InputCoverage indicate primitive coverage. The remaining bits are zero. This applies at both pixel and sample frequency. For a coarse pixel, the mask includes [the samples of all its fine pixels](#vrs-sv_coverage).<!-- d3d12-review-inline:end:pixel-shaders:destination:178:modified:16 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-input-coverage:2 -->DXBC declares InputCoverage as one input register component with constant interpolation. DXIL obtains it through the `Coverage` operation (`NotInSig`).<!-- d3d12-review-inline:end:pixel-shaders:A-input-coverage:2 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:182:modified:17 -->Depth/stencil tests do not affect InputCoverage. With `ForcedSampleCount` zero, coverage is ANDed with [`SampleMask`](output-merger.md#sample-mask). With a [forced sample count](rasterization.md#forced-pattern-behavior), InputCoverage describes the forced pattern. `SampleMask` applies only to the output samples.<!-- d3d12-review-inline:end:pixel-shaders:destination:182:modified:17 --></ins>

If no samples are covered, such as on helper pixels executed off the bounds of a primitive to fill out 2x2 pixel stamps, InputCoverage is 0.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:186:modified:18 -->See [conservative coverage](rasterization.md#conservative-inputcoverage-interaction).<!-- d3d12-review-inline:end:pixel-shaders:destination:186:modified:18 --></ins>

<a id="interpolation"></a>

## Interpolation modes

These modes are selected via Pixel Shader input register [declaration](../archive/D3D11_3_FunctionalSpec.htm#inst_vDCL), on a per-Element basis.
Should multiple declarations be present in the Pixel Shader for the different components of a given
input register (perhaps for identifying [System Interpreted Values](../archive/D3D11_3_FunctionalSpec.htm#SystemInterpretedValues) or [System Generated Values](../archive/D3D11_3_FunctionalSpec.htm#SystemGeneratedValues)
for some of the components), the interpolation modes for all components of the given register are required to be the same.

Note that when an interpolation mode with no perspective correction is used, the clipper must account for this appropriately (different
than how attributes that are to be interpolated with perspective correction would be handled). Also, attributes set with interpolation mode
constant must pass through clipping and interpolation in the rasterizer completely unchanged from the value in the leading vertex (e.g.
the bits in the attribute are untouched, with no type interpretation).

Interpolation modes with sample in the name cause sample-frequency execution of the Pixel Shader.

| Logical mode | Value | HLSL modifier | Evaluation |
|---|---|---|---|
| Constant | 1 | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:206:authored:19 -->`nointerpolation`<!-- d3d12-review-inline:end:pixel-shaders:destination:206:authored:19 --></ins> | data from the [leading vertex](vertex-processing.md#leading-vertex) is provided to all pixels in the primitive. |
| Linear | 2 | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:207:authored:20 -->`linear` (default)<!-- d3d12-review-inline:end:pixel-shaders:destination:207:authored:20 --></ins> | linear interpolation with perspective correction. |
| Linear centroid | 3 | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:208:authored:21 -->`centroid`<!-- d3d12-review-inline:end:pixel-shaders:destination:208:authored:21 --></ins> | same as linear, but [centroid](#centroid) clamped. |
| Linear no-perspective | 4 | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:209:authored:22 -->`noperspective`<!-- d3d12-review-inline:end:pixel-shaders:destination:209:authored:22 --></ins> | linear interpolation without perspective correction. |
| Linear no-perspective centroid | 5 | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:210:authored:23 -->`noperspective centroid`<!-- d3d12-review-inline:end:pixel-shaders:destination:210:authored:23 --></ins> | same as linear no-perspective, but [centroid](#centroid) clamped when multisampling. |
| Linear sample | 6 | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:211:authored:24 -->`sample`<!-- d3d12-review-inline:end:pixel-shaders:destination:211:authored:24 --></ins> | same as linear, but evaluated at each covered sample. |
| Linear no-perspective sample | 7 | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:212:authored:25 -->`noperspective sample`<!-- d3d12-review-inline:end:pixel-shaders:destination:212:authored:25 --></ins> | same as linear no-perspective, but evaluated at each covered sample. |

<a id="centroid"></a>

### Centroid evaluation

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-centroid:0 -->When a sample-frequency [interpolation mode](#interpolation) is not needed on an attribute, pixel-frequency
interpolation-modes such as linear evaluate at the pixel center. However with sample count > 1 on the RenderTarget, attributes could be interpolated
at the pixel center even though the center of the pixel may not be covered by the primitive, in which case interpolation becomes "extrapolation".
This "extrapolation" can be undesirable in some cases, so short of going to sample-frequency interpolation, a compromise is the
centroid interpolation mode.<!-- d3d12-review-inline:end:pixel-shaders:A-centroid:0 --></ins>

Centroid behaves exactly as follows:

- <ins><!-- d3d12-review-inline:begin:pixel-shaders:A-centroid:2:modified:section-20261117-1 -->(1) If all samples in the pixel are covered after the applicable SampleMask, the attribute is evaluated at the pixel center (even if the sample pattern does not happen to have a sample location there).<!-- d3d12-review-inline:end:pixel-shaders:A-centroid:2:modified:section-20261117-1 --></ins>

- <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:242:modified:26 -->(2) Else the attribute is evaluated at the first covered sample, in increasing order of sample index, where sample coverage is after ANDing the coverage with the `SampleMask`.<!-- d3d12-review-inline:end:pixel-shaders:destination:242:modified:26 --></ins>

- <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:244:modified:27 -->(3) If no samples are covered, such as on helper pixels executed off the bounds of a primitive to fill out 2x2 pixel stamps, the attribute is evaluated as follows: If the `SampleMask` is a subset of the samples in the pixel, then the first sample covered by the `SampleMask` is the evaluation point. Otherwise (full SampleMask), the pixel center is the evaluation point.<!-- d3d12-review-inline:end:pixel-shaders:destination:244:modified:27 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-programmed-centroid:0:authored:migration-a761c30b5e7fe4ed-0 -->In fine pixel centroid evaluation, rule (1) also applies when sample positions are programmed. Rule (1) compares the SampleMask-filtered coverage with the entire sample set, not only with the samples that SampleMask enables. For example, four geometrically covered samples with SampleMask `0x5` do not satisfy rule (1). With programmed positions, rule (2) selects the first covered sample in the programmed order, and rule (3) applies when no samples are covered.<!-- d3d12-review-inline:end:pixel-shaders:N-programmed-centroid:0:authored:migration-a761c30b5e7fe4ed-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:248:modified:28 -->See [coarse centroid evaluation](#vrs-centroid) and [centroid evaluation under conservative rasterization](rasterization.md#conservative-attribute-interpolation-interaction). With a [forced sample count](rasterization.md#forced-pattern-behavior), centroid evaluation ignores `SampleMask`.<!-- d3d12-review-inline:end:pixel-shaders:destination:248:modified:28 --></ins>

<a id="pull-model"></a>

## Pull model evaluation

Pull model attribute evaluation enables programmable interpolation of inputs in pixel shaders. This functionality allows the programmer to choose how an
input is interpolated at runtime, to use multiple interpolation modes on the same input, and to change where the input is evaluated. <ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:13:authored:pull-tier -->See the [Tier 1 restriction on pull-model intrinsics](#vrs-snapped) with coarse pixel shading.<!-- d3d12-review-inline:end:pixel-shaders:architecture:13:authored:pull-tier --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:257:modified:29 -->In DXBC, pull-model evaluation honors the choice of constant, linear or linearNoPerspective interpolation. Location based modifiers on the attribute declaration, centroid or sample, are ignored during pull-model evaluation. Such modifiers have to do with
where evaluation happens spatially, and in pull-model, spatial positioning comes from the instruction.<!-- d3d12-review-inline:end:pixel-shaders:destination:257:modified:29 --></ins>

If attributes are referenced directly from a shader, all properties of the attribute declaration are honored – the type (constant/linear/linearNoPerspective)
and any location modifiers – centroid or sample.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:264:modified:30 -->Position cannot be pulled.<!-- d3d12-review-inline:end:pixel-shaders:destination:264:modified:30 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-pull:0:authored:migration-9febca66d7dde035-0 -->The following signatures are generic intrinsic notation (`numeric` is the input type; `attrib` identifies an interpolated input), not complete HLSL declarations.<!-- d3d12-review-inline:end:pixel-shaders:A-pull:0:authored:migration-9febca66d7dde035-0 --></ins>

```hlsl
EvaluateAttributeSnapped(attrib numeric value, int2 pixeloffset)
EvaluateAttributeAtSample(attrib numeric value, uint sampleindex)
EvaluateAttributeAtCentroid(attrib numeric value)
```

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:274:modified:31 -->In DXBC, the evaluation location has no effect on a constant attribute. DXIL `eval_*` operations require a [linear interpolation mode](#interpolation), including its centroid, sample and no-perspective variants. See [DXIL validation rules](dxil.md#validation-rules).<!-- d3d12-review-inline:end:pixel-shaders:destination:274:modified:31 --></ins>

| Intrinsic | Evaluation location | DXBC instruction |
| --- | --- | --- |
| `EvaluateAttributeSnapped` | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:278:authored:32 -->Offset from the pixel center on a [16x16 grid per fine pixel](#pull-offsets). See also [coarse offsets](#vrs-snapped).<!-- d3d12-review-inline:end:pixel-shaders:destination:278:authored:32 --></ins> | `eval_snapped` |
| `EvaluateAttributeAtSample` | Sample selected by [index](#pull-bounds) within the pixel | `eval_sample_index` |
| `EvaluateAttributeAtCentroid` | <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:280:authored:33 -->Centroid of the [fine pixel](#centroid) or [coarse pixel](#vrs-centroid)<!-- d3d12-review-inline:end:pixel-shaders:destination:280:authored:33 --></ins> | `eval_centroid` |

<a id="pull-indexing"></a>

### Indexing declared inputs

The index range declaration ([dcl_indexRange](../archive/D3D11_3_FunctionalSpec.htm#inst_indexRange)) that allows input registers to be indexed when referenced within shader code also applies to references to
input registers by pull-model eval* operations.

All restrictions on the dcl_indexRange declaration are unaffected by pull model usage. One restriction in particular is that the interpolation mode on all
elements in the range being declared is identical.

<a id="pull-bounds"></a>

### Sample index bounds

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:296:modified:34 -->`EvaluateAttributeAtSample` gives undefined results if the index is outside the rasterization sample count or if [programmable sample positions](rasterization.md#sample-shader-samplepos) are used. A [forced sample count](rasterization.md#forced-pattern-behavior) selects the corresponding standard sample pattern. With [no output views](rasterization.md#no-output-samples) and `ForcedSampleCount` zero, the PSO sample count applies.<!-- d3d12-review-inline:end:pixel-shaders:destination:296:modified:34 --></ins>

For offset based addressing, by definition no out of bounds index can be produced.

<a id="pull-offsets"></a>

### Fine pixel fixed-point offsets

Consider the mode where the address comes in as an offset. This mode allows full access to the grid (256 available sample locations),
as opposed to the sample index mode, <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:modified:pattern -->which selects a location in the [rasterization sample pattern](#pull-bounds)<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:modified:pattern --></ins>.

In the offset mode, the offset is an integer tuple (U,V). Grid coordinates on each axis span the integer range [-8, 7],
where 0 is the center. The left and top edges of a pixel are included, but the bottom and right edges are not.

The least significant 4 bits of each int pixelOffset coordinate are interpreted as fixed point numbers. The conversion from 4 bit fixed point
to float is as follows (MSB–LSB), where the MSB is both a part of the fraction and determines the sign:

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

All other bits in the 32-bit integer U and V offset values are ignored.

As an example, an implementation can take this shader provided offset and obtain a full 32-bit fixed point value (28.4)
spanning the valid range by performing:

```text
iU = (iU<<28)>>28  // keep lowest 4 bits and sign extend, yielding [-8..7]
```

If an implementation needed to map this to a floating point offset, that would simply be:

```text
fU = ((float)iU)/16
```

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

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:352:modified:35 -->SM6.1 barycentric inputs and `GetAttributeAtVertex` require [`OPTIONS3.BarycentricsSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options3).<!-- d3d12-review-inline:end:pixel-shaders:destination:352:modified:35 --></ins>

Attributes declared with the SV_Barycentrics system-generated value must be a vector of three 32-bit floating point numbers, representing the barycentric weights of the current pixel relative to the vertices of the original API primitive prior to clipping (see [Interactions with Clipping](#bary-interactions-with-clipping)).

The 3 values are NOT guaranteed to add up to floating-point 1.0 exactly. If it is desired for the pixel shader to ensure that the weights have this property, it can reconstruct the third coordinate per fragment by subtracting the sum of the other two from 1.0.

Also note, that individual barycentric weights may take on arbitrarily large or arbitrarily small values, and are not constrained to be within [0...1] range necessarily – this may happen for screen-space (non-perspective-correct) barycentric interpolants, <ins><!-- d3d12-review-inline:begin:pixel-shaders:B-bary-system-generated-barycentric-coordinates:4:modified:source-f85d1d1132ddddbb-0-0 -->extrapolated locations<!-- d3d12-review-inline:end:pixel-shaders:B-bary-system-generated-barycentric-coordinates:4:modified:source-f85d1d1132ddddbb-0-0 --></ins>.
For triangle primitives, all 3 weights will typically contain non-zero values, but for line primitives the third barycentric weight (e.g. myBaryWeights.z) is guaranteed to be exactly 0.0. With this definition, pixel shaders can remain agnostic to the primitive type being rasterized (i.e. they can evaluate barycentric sums using all 3 barycentric weights for both triangles and lines).

<a id="bary-barycentric-coordinate-interpolation-types"></a>

#### Barycentric Coordinate Interpolation Types

For the most part, barycentric coordinates behave just like any other regular attribute, in the sense of allowing either affine (screen-space) or perspective-correct interpolation, and optional centroid adjustment. Interpolation type is specified using existing syntax, e.g.:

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

<ins><!-- d3d12-review-inline:begin:pixel-shaders:B-bary-barycentric-coordinate-ordering:0 -->Barycentric coordinates ordering from the perspective of the pixel shader matches vertex ordering of the primitive being rasterized in the original API stream. For example, if a triangle ABC is specified using the following order of its vertices: A, B, C, then the pixel shader will see the barycentric weight associated with the vertex A in the x component of the SV_Barycentrics vector, and barycentric weights associated with vertices B and C will be found in y and z components of the vector, correspondingly. Note that this definition also implies that the barycentric weight, associated with the provoking vertex of the current primitive can always be found in the x component of the SV_Barycentrics vector.
One important exception to the above rule is triangle strips: due to the way triangle strips are specified, the order of barycentric weights will have to be flipped for every other triangle. This is necessary to ensure that the pixel shader always sees consistent winding of vertices for all triangles in the strip. More specifically, given the following triangle strip:<!-- d3d12-review-inline:end:pixel-shaders:B-bary-barycentric-coordinate-ordering:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:B-bary-barycentric-coordinate-ordering:1 --> ![Triangle-strip barycentric ordering](../images/pixel-shaders/BarycentricTriangleStrip.jpg)<!-- d3d12-review-inline:end:pixel-shaders:B-bary-barycentric-coordinate-ordering:1 --></ins>

The first two triangles will specify their barycentric weights in the following order (corresponding to x,y,z components of the <ins><!-- d3d12-review-inline:begin:pixel-shaders:B-bary-barycentric-coordinate-ordering:2:modified:source-dae891b7f816c45b-0-0 -->SV_Barycentrics<!-- d3d12-review-inline:end:pixel-shaders:B-bary-barycentric-coordinate-ordering:2:modified:source-dae891b7f816c45b-0-0 --></ins> vector):

Triangle 0: [x:0, y:1, z:2], 0 is the provoking vertex

Triangle 1: [x:1, y:3, z:2], 1 is the provoking vertex

Note how barycentric weights corresponding to vertices 2 and 3 of the second triangle have been flipped relative to their API specification order.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-mesh-bary:0:authored:fragment-prefix -->For mesh output, the <!-- d3d12-review-inline:end:pixel-shaders:N-mesh-bary:0:authored:fragment-prefix --></ins><ins><!-- d3d12-review-inline:begin:pixel-shaders:GRI10:0:modified:reference -->[mesh primitive-vertex order](amplification-and-mesh-shaders.md#overview)<!-- d3d12-review-inline:end:pixel-shaders:GRI10:0:modified:reference --></ins><ins><!-- d3d12-review-inline:begin:pixel-shaders:N-mesh-bary:0:authored:fragment-suffix --> controls barycentric components and vertex-attribute lookup.<!-- d3d12-review-inline:end:pixel-shaders:N-mesh-bary:0:authored:fragment-suffix --></ins>

<a id="bary-per-vertex-attributes"></a>

### Per-Vertex Attributes

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:417:modified:36 -->For pixel shaders to perform attribute interpolation using the system-generated barycentric weights, the attribute values at the vertices must be provided.
These can be accessed by declaring the attribute as nointerpolation, and using intrinsics to read the values at the 3 vertices.
Attributes declared as nointerpolation do not participate in the clipping and interpolation setup stages, but rather their per-vertex values are provided as is to the pixel shader. Implementations are required to preserve all bits in the binary representation of such attributes through the VS/DS/GS-to-PS interface – so that applications can treat them essentially as sets of 32-bit bitfields with application-specific interpretation.<!-- d3d12-review-inline:end:pixel-shaders:destination:417:modified:36 --></ins>

```hlsl
<attributeType> GetAttributeAtVertex( nointerpolation <attributeType> attribute,
                                                                  uint VertexID );
```

<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:vertex -->`VertexID` must be in the range 0 through 2. The shader must declare `attribute` with `nointerpolation`.<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:vertex --></ins>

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
Implementations run the Pixel Shader on multiple pixels
(in particular at least a 2x2 grid) simultaneously, so that derivatives of quantities
computed in the Shader can be reasonably approximated as deltas of the values
at the same point of execution in adjacent pixels.

When flow control is present in a Shader and it is possible for different Shader
invocations to take different paths, the result of a derivative calculation on
registers inside a branch is ambiguous if these registers are updated in any
of the branches.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:10:authored:uav-source -->See also the [derivative restriction on results that depend on UAV access](#uav-derivatives).<!-- d3d12-review-inline:end:pixel-shaders:architecture:10:authored:uav-source --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:496:modified:39 -->The varying register and control flow terms in [Legacy register/control flow terminology](#derivative-terms) describe the DXBC diagnostic model.<!-- d3d12-review-inline:end:pixel-shaders:destination:496:modified:39 --></ins>

<a id="derivatives"></a>

### Pixel/sample derivative quads

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-common-lod-algorithms:0:authored:migration-7a3379a09a33a648-0 -->Pixel shader derivatives feed the common [LOD/anisotropy calculation](common-shader-internals.md#lod-and-anisotropy) and [sampling/addressing precision rules](common-shader-internals.md#sampling-precision).<!-- d3d12-review-inline:end:pixel-shaders:N-common-lod-algorithms:0:authored:migration-7a3379a09a33a648-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:593:modified:42 -->Pixel Shaders always run in minimum 2x2 quanta to be able to support derivative calculations,
regardless of the RenderTarget sample count. These Pixel Shader derivative calculations, used in texture filtering operations,
but also available directly in shaders, are calculated by taking deltas of data in adjacent pixels. For fine shading this uses corresponding locations one pixel apart horizontally or vertically; coarse shading uses the [VRS spacing](#vrs-derivatives).<!-- d3d12-review-inline:end:pixel-shaders:destination:593:modified:42 --></ins>

RenderTarget sample counts > 1 do not affect derivative calculation methods. If derivatives are requested on an attribute that
has been Centroid sampled, the hardware calculation is not adjusted, and therefore incorrect derivatives will
often result. What the Shader expects to be a derivative wrt a unit distance in the x or y direction in RenderTarget space will actually
be the rate of change with respect to some other direction vector, which also probably isn't unit length.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-derivatives:2 -->The point here is that it is the application's responsibility to exhibit caution when requesting derivative from
Centroid sampled attributes, ideally never requesting them at all. Centroid sampling can be useful for situations
where it is critical that a primitive's interpolated attributes are not "extrapolated", but this comes with some tradeoffs:
First, centroid sampled attributes may appear to jump around as a primitive edge moves over a pixel, rather than
changing continuously. Secondly, derivative calculations on the attributes become unreliable or difficult to use correctly
(which also hurts texture sampling operations that derive LOD from derivatives).<!-- d3d12-review-inline:end:pixel-shaders:A-derivatives:2 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-derivatives:3 -->Under sample-frequency execution, a 2x2 quad of Pixel Shaders executes for each sample index where that sample is covered in at least
one of the pixels participating in the 2x2 quad. For matching sample locations in adjacent fine pixels, corresponding samples are one unit apart horizontally or vertically. A [four-pixel programmed pattern](rasterization.md#setsamplepositions) can instead place the same sample index at different relative locations in neighboring pixels. Derivatives use the specified invocation-pair deltas. Implementations are not required to rescale them for those different locations.<!-- d3d12-review-inline:end:pixel-shaders:A-derivatives:3 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-derivatives:4 -->It is left to the application's shader author to decide how to adjust for the fact that derivatives calculated from spacings of one unit may need to be scaled in some way to reflect higher frequency shader execution,
depending on the sample pattern/count.<!-- d3d12-review-inline:end:pixel-shaders:A-derivatives:4 --></ins>

<a id="additional-dxil"></a>

<a id="additional-dxil-and-shader-interface-details"></a>

### Coarse and fine derivatives

#### DerivCoarseX

`dst = DerivCoarseX(src);`

Computes the rate of change per stamp in x direction. Only a single x derivative pair is computed for each 2x2 stamp of pixels.
The data in the current Pixel Shader invocation may or may not participate in the calculation of the requested derivative, given the derivative will be calculated only once per 2x2 quad:
As an example, the x derivative could be a delta from the top row of pixels.
The exact calculation is up to the hardware vendor. There is also no specification dictating how the 2x2 quads will be aligned/tiled over a primitive.

#### DerivCoarseY

`dst = DerivCoarseY(src);`

Computes the rate of change per stamp in y direction. Only a single y derivative pair is computed for each 2x2 stamp of pixels.
The data in the current Pixel Shader invocation may or may not participate in the calculation of the requested derivative, given the derivative will be calculated only once per 2x2 quad:
As an example, the y derivative could be a delta from the left column of pixels.
The exact calculation is up to the hardware vendor. There is also no specification dictating how the 2x2 quads will be aligned/tiled over a primitive.

#### DerivFineX

`dst = DerivFineX(src);`

Computes the rate of change per pixel in x direction. Each pixel in the 2x2 stamp gets a unique pair of x derivative calculations.
The data in the current Pixel Shader invocation always participates in the calculation of the requested derivative.
There is no specification dictating how the 2x2 quads will be aligned/tiled over a primitive.

#### DerivFineY

`dst = DerivFineY(src);`

Computes the rate of change per pixel in y direction. Each pixel in the 2x2 stamp gets a unique pair of y derivative calculations.
The data in the current Pixel Shader invocation always participates in the calculation of the requested derivative.
There is no specification dictating how the 2x2 quads will be aligned/tiled over a primitive.

<a id="derivative-terms"></a>

### Legacy register/control flow terminology

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:modified:diagnostics -->For DXBC, the HLSL compiler attempts to warn about violations of the [derivative source restrictions](#derivative-restrictions) but does not fail compilation for them.<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:modified:diagnostics --></ins>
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

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-varying-terms:7 -->The presence of a [retc](../archive/D3D11_3_FunctionalSpec.htm#inst_RET_CONDITION) using a varying quantity as the condition
or [ret](../archive/D3D11_3_FunctionalSpec.htm#inst_RET) inside a varying flow control construct means the
rest of the code from the retc/ret to the end of the current scope (current subroutine or main program)
is deemed to be within varying flow control.<!-- d3d12-review-inline:end:pixel-shaders:A-varying-terms:7 --></ins>

The presence of a [break](../archive/D3D11_3_FunctionalSpec.htm#inst_BREAK), [breakc](../archive/D3D11_3_FunctionalSpec.htm#inst_BREAK_CONDITION),
[ret](../archive/D3D11_3_FunctionalSpec.htm#inst_RET), [retc](../archive/D3D11_3_FunctionalSpec.htm#inst_RET_CONDITION), [continue](../archive/D3D11_3_FunctionalSpec.htm#inst_CONTINUE), or
[continuec](../archive/D3D11_3_FunctionalSpec.htm#inst_CONTINUE_CONDITION) instruction inside a [loop](../archive/D3D11_3_FunctionalSpec.htm#inst_LOOP) means
the entire contents of loop is deemed to be within varying flow control.

In contrast, the presence of a [discard](../archive/D3D11_3_FunctionalSpec.htm#inst_DISCARD) instruction anywhere in a program
has NO effect on whether code following it is considered varying or not.

#### Shader-computed temporary

A shader-computed temporary is any value that has been written to a register in a shader invocation
that can be read again in the same invocation (i.e. r# or x#[] registers). Shader input or output
registers are not included.

<a id="derivative-restrictions"></a>

### Derivative source restrictions

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:558:modified:40 -->In DXBC varying flow control, a derivative must not use a shader-computed temporary as its source. This includes implicit derivatives of texture addresses. Examples of prohibited uses are:<!-- d3d12-review-inline:end:pixel-shaders:destination:558:modified:40 --></ins>

- [sample](../archive/D3D11_3_FunctionalSpec.htm#inst_SAMPLE), [sample_b](../archive/D3D11_3_FunctionalSpec.htm#inst_SAMPLE_B), or [sample_c](../archive/D3D11_3_FunctionalSpec.htm#inst_SAMPLE_C), or [lod](../archive/D3D11_3_FunctionalSpec.htm#inst_LOD) when the texture address is
a shader-computed temporary.

- [deriv_rtx_coarse](../archive/D3D11_3_FunctionalSpec.htm#inst_DERIV_RTX_COARSE), [deriv_rty_coarse](../archive/D3D11_3_FunctionalSpec.htm#inst_DERIV_RTY_COARSE), [deriv_rtx_fine](../archive/D3D11_3_FunctionalSpec.htm#inst_DERIV_RTX_FINE), [deriv_rty_fine](../archive/D3D11_3_FunctionalSpec.htm#inst_DERIV_RTY_FINE), when the input is
a shader-computed temporary.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:566:modified:41 -->Direct shader inputs and statically indexed constants can supply derivatives in varying flow control. Operations that require no derivative calculation are also permitted. For example:<!-- d3d12-review-inline:end:pixel-shaders:destination:566:modified:41 --></ins>

- [sample](../archive/D3D11_3_FunctionalSpec.htm#inst_SAMPLE), [sample_b](../archive/D3D11_3_FunctionalSpec.htm#inst_SAMPLE_B), or [sample_c](../archive/D3D11_3_FunctionalSpec.htm#inst_SAMPLE_C), when the texture address is a shader input (regardless of interpolation mode) or statically indexed constant.

- [deriv_rtx_fine](../archive/D3D11_3_FunctionalSpec.htm#inst_DERIV_RTX_FINE), [deriv_rty_fine](../archive/D3D11_3_FunctionalSpec.htm#inst_DERIV_RTY_FINE), [deriv_rtx_coarse](../archive/D3D11_3_FunctionalSpec.htm#inst_DERIV_RTX_COARSE) and [deriv_rty_coarse](../archive/D3D11_3_FunctionalSpec.htm#inst_DERIV_RTY_COARSE) when the input operand is a shader input (regardless of interpolation mode) or statically indexed constant, though the latter is not useful.

- [sample_l](../archive/D3D11_3_FunctionalSpec.htm#inst_SAMPLE_L): here the application provides LOD as an operand, so no derivative calculation
is required, and there is no issue with flow control.

- [sample_d](../archive/D3D11_3_FunctionalSpec.htm#inst_SAMPLE_D): here the application provides derivatives as input operands, so there is no
issue with flow control.

- [sample_c_lz](../archive/D3D11_3_FunctionalSpec.htm#inst_SAMPLE_C_LZ), [gather4](../archive/D3D11_3_FunctionalSpec.htm#inst_GATHER4), [gather4_c](../archive/D3D11_3_FunctionalSpec.htm#inst_GATHER4_C), [gather4_po](../archive/D3D11_3_FunctionalSpec.htm#inst_GATHER4_PO), [gather4_po_c](../archive/D3D11_3_FunctionalSpec.htm#inst_GATHER4_PO_C): here the LOD is fixed, so no derivative calculation is required,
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

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:489:modified:37 -->For DXIL, derivatives of shader-computed values require [quad-uniform control flow](common-shader-internals.md#quad-uniformity), which can diverge across a primitive or wave. This restriction does not apply to derivatives of direct shader inputs. A shader must not compute a derivative from an uninitialized or inactive neighboring temporary value.<!-- d3d12-review-inline:end:pixel-shaders:destination:489:modified:37 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:821:modified:38 -->Sampling operations that use implicit gradients, including `SampleCmpBias`, follow these source restrictions. SM6.7 `SampleCmpLevel` supplies an explicit LOD. SM6.8 `SampleCmpGrad` supplies explicit gradients. See [comparison sampling support for gradient and bias operations](common-shader-internals.md#expanded-comparison-sampling).<!-- d3d12-review-inline:end:pixel-shaders:destination:821:modified:38 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:quad-votes:0:authored:common-owner -->The [common quad vote definitions](common-shader-internals.md#quad-votes) and [quad-uniformity rules](common-shader-internals.md#quad-uniformity) govern the following pixel shader gradient examples.<!-- d3d12-review-inline:end:pixel-shaders:quad-votes:0:authored:common-owner --></ins>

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

## Unordered access

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-uav-intro:0 -->Pixel shaders can perform applicable loads, stores, counter accesses and atomics through UAVs. This does not expose compute thread group shared memory or a group execution rendezvous to a pixel shader. See [descriptor tables](binding.md#descriptor-tables) and [Typed UAV loads](formats.md#typed-uav-loads). See [memory consistency](memory-model.md#memory-consistency).<!-- d3d12-review-inline:end:pixel-shaders:A-uav-intro:0 --></ins>

<!-- d3d12-review-alert:begin:pixel-shaders:N-memory-eligibility:1:authored:migration-fd53879b8822efbb-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Form | Pixel shader eligibility |
> |---|---|
> | DXBC `sync_uglobal` | Device memory fence; no thread group execution synchronization |
> | Legacy DXIL/HLSL `DeviceMemoryBarrier()` | Supported UAV/device-memory-only form |
> | Legacy DXIL/HLSL `AllMemoryBarrier()` / `GroupMemoryBarrier()` | Not PS forms: these request TGSM fencing |
> | Legacy `*WithGroupSync()` forms | Not PS forms: they request group execution synchronization |
> | SM6.8 `Barrier(uint MemoryTypeFlags, uint SemanticFlags)` | `UAV_MEMORY` or zero. `ALL_MEMORY` is specially masked to the stage's applicable memory kinds |
> | SM6.8 `Barrier(UAVResource object, uint SemanticFlags)` | Supported for a UAV object without group semantic flags; restricts the affected memory to that resource |
> | Node record overload | Not a PS form |

<!-- d3d12-review-alert:end:pixel-shaders:N-memory-eligibility:1:authored:migration-fd53879b8822efbb-0 -->

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-memory-eligibility:2:authored:migration-470fac30b6e12f1f-0 -->For both SM6.8 PS forms, `GROUP_SCOPE` and `GROUP_SYNC` are not permitted. `DEVICE_SCOPE` requires UAV memory or a UAV object; semantic flags zero provide only the specified per-invocation ordering, not inter-invocation visibility. Explicit group shared/node memory kind bits are not valid PS kinds. Their removal from the special `ALL_MEMORY` mask does not legalize arbitrary kind masks. Flags must be statically resolvable. SM6.8 `Barrier(ALL_MEMORY, DEVICE_SCOPE)` must not be confused with the legacy `AllMemoryBarrier()` lowering, which includes TGSM fencing.<!-- d3d12-review-inline:end:pixel-shaders:N-memory-eligibility:2:authored:migration-470fac30b6e12f1f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-memory-eligibility:3:authored:migration-a8a10b73136302d2-0 -->These barrier forms do not provide a cross-invocation progress guarantee.<!-- d3d12-review-inline:end:pixel-shaders:N-memory-eligibility:3:authored:migration-a8a10b73136302d2-0 --></ins>

<a id="uav-only"></a>

### UAV-only rendering

If no DSV or RTVs are bound, only UAVs, the rasterizer needs a way of knowing what width/height and sample pattern
to execute at. The size cannot come from the dimensions of the UAV, since in general, UAVs of different sizes and types
(Buffer vs Texture2D) can be simultaneously bound.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-uav-only:1 -->Viewports and scissors bound the rasterized area. See [UAV-only forced-count rasterization](rasterization.md#uav-only) and [Sample-frequency execution with no output views](rasterization.md#no-output-samples).<!-- d3d12-review-inline:end:pixel-shaders:A-uav-only:1 --></ins>

<a id="execution-control"></a>

## Early and late depth/stencil execution

To improve the ability to achieve deterministic output for shaders performing write operations to [Unordered Access Views](binding.md#buffer-uav) (UAVs),
it is important for an application to be able to have predictable control over how many Pixel Shader invocations are invoked which are permitted to write to UAVs.

When depth/stencil testing is being used, some hardware is able to pull the depth/stencil test before PS invocation when it knows the Pixel Shader
is not going to affect the result of the depth/stencil test. This saves executing the <ins><!-- d3d12-review-inline:begin:pixel-shaders:A-execution-control:1:modified:GRI07 -->Pixel Shader<!-- d3d12-review-inline:end:pixel-shaders:A-execution-control:1:modified:GRI07 --></ins> unnecessarily, without affecting functional behavior.

If a Pixel Shader has any UAVs declared for access, the decision about whether to run the PS or not based on depth/stencil must be under the control of the application.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1024:modified:51 -->The shader selects forced early testing with `FORCE_EARLY_DEPTH_STENCIL` in the DXBC [dcl_globalFlags](../archive/D3D11_3_FunctionalSpec.htm#inst_globalFlagsDCL) declaration or the corresponding DXIL early depth/stencil property set by `earlydepthstencil`. Otherwise, default testing applies. Both modes are available independently of UAV use.<!-- d3d12-review-inline:end:pixel-shaders:destination:1024:modified:51 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1027:authored:52 -->In both modes the tests include the [depth bounds test](output-merger.md#depth-bounds) when enabled. The occlusion counts below apply when `ForcedSampleCount` is zero. For other counts, see [forced sample count and occlusion](counters-queries-and-predication.md#occlusion), including the implementation choice when all output samples are suppressed.<!-- d3d12-review-inline:end:pixel-shaders:destination:1027:authored:52 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:11:authored:conservative-tests -->For conservative rasterization, see the [distinction between early depth culling and forced early tests](rasterization.md#conservative-depthstencil-test-interaction).<!-- d3d12-review-inline:end:pixel-shaders:architecture:11:authored:conservative-tests --></ins>

<a id="early-depth-stencil"></a>

### Forced early tests and updates

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1032:modified:53 -->With forced early testing, the implementation must perform the tests and depth/stencil writes before executing the pixel shader.<!-- d3d12-review-inline:end:pixel-shaders:destination:1032:modified:53 --></ins>

If the tests do not pass, the Pixel Shader is not invoked unless it is a [helper](#helper-lanes). If the Pixel Shader is in Sample-Frequency mode, the same applies based
on per-sample Depth/Stencil tests.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-force-early:2 -->If the tests pass, the Pixel Shader is invoked, and it may perform operations with external effects such as accessing UAVs (Unordered Access Views), outputting to RenderTargets,
output Coverage etc. Attempts to write Depth and/or Stencil  from the PS are simply ignored with no effect, since Depth/Stencil processing has already happened.<!-- d3d12-review-inline:end:pixel-shaders:A-force-early:2 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1041:modified:54 -->The [occlusion query](counters-queries-and-predication.md#occlusion) counts each sample that passes the tests before pixel shader execution. Nothing downstream changes the count.<!-- d3d12-review-inline:end:pixel-shaders:destination:1041:modified:54 --></ins>

<a id="default-depth-stencil"></a>

### Default final-value testing

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1048:modified:55 -->By default, the tests must appear to occur after the pixel shader runs, using the final depth and stencil values for depth and stencil testing. The depth bounds test uses the stored depth before this invocation’s writes.<!-- d3d12-review-inline:end:pixel-shaders:destination:1048:modified:55 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-default-tests:1 -->Implementations may perform optimizations that maintain this behavior but which do not execute "unnecessary" Pixel Shader invocations. However, if, for instance, a Pixel Shader declares
that it might output arbitrary Depth (subject to the [conservative depth exception](#conservative-depth)), or it might access a [UAV](binding.md#buffer-uav) (Unordered Access View), any optimizations the hardware may be capable of which seek to cull the Pixel Early by performing an early
Depth/Stencil test must be disabled. This enables applications to rely on a deterministic set of Pixel Shader invocations which can perform actions that have external side effects,
such as manipulating UAV memory.<!-- d3d12-review-inline:end:pixel-shaders:A-default-tests:1 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1056:modified:56 -->For ignored UAV accesses and undefined atomic results on helper invocations, see [Discard and helper invocations](#helper-lanes).<!-- d3d12-review-inline:end:pixel-shaders:destination:1056:modified:56 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1058:modified:57 -->The [occlusion query](counters-queries-and-predication.md#occlusion) counts samples that pass the tests and survive `SampleMask`, pixel shader output coverage, alpha-to-coverage and discard.<!-- d3d12-review-inline:end:pixel-shaders:destination:1058:modified:57 --></ins>

<a id="helper-lanes"></a>

## Discard and helper invocations

A helper lane is a lane in a pixel shader quad that is not covered by a primitive
(where at least one lane in the quad is covered by the primitive),  or a lane
 that has been demoted with `discard`.
In other words, a pixel shader lane is considered a helper lane
if it is part of a scheduled quad, but masked from writes.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:discard -->A pixel shader can [discard](../archive/D3D11_3_FunctionalSpec.htm#inst_DISCARD) its invocation to suppress render target updates. [UAV](binding.md#buffer-uav) accesses issued before the discard proceed to completion. Subsequent UAV operations do not change UAV memory. Any value they return to the shader is undefined.<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:discard --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:2:authored:coarse-discard -->For the extent of a discard under coarse shading, see [Coarse discard](#coarse-discard).<!-- d3d12-review-inline:end:pixel-shaders:architecture:2:authored:coarse-discard --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-helpers:1 -->Regardless of whether executing in Sample-Frequency mode or not, sometimes helper Pixel Shader invocations need to exist to support derivatives in 2x2 stamps.
If a Pixel Shader invocation only exists as a helper, and not because it passed Depth/Stencil, then any output from that shader invocation such as writes to RenderTargets,
output Coverage Mask, atomic memory updates etc. are valid but ignored. Atomic operations on a UAV (Unordered Access View) that return a result to a helper shader invocation
("immediate" atomics) return an undefined value without changing the UAV memory. This matches the execution behavior after a Pixel has been discarded, described above.<!-- d3d12-review-inline:end:pixel-shaders:A-helpers:1 --></ins>

Memory fence operations need not be honored in helper and discarded pixels. Fences are further discussed in the definition of the [sync](memory-model.md#shader-barriers) instruction,
along with the more general discussion of the [shader memory consistency model](memory-model.md#memory-consistency). A discard instruction itself, however, acts implicitly as a memory
fence that prevents operations from being reordered before or after the discard.

<a id="uav-derivatives"></a>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-helpers:3 -->It is invalid for any result dependent on an access to UAV memory to contribute to a derivative calculation in a Pixel Shader.
This will be enforced to the extent possible by the HLSL compiler. This is a conservative restriction,
but it is a safe and simple way to mitigate pollution of active pixel shader invocations through derivatives with undefined results returned
when helper or discarded pixels access UAVs.<!-- d3d12-review-inline:end:pixel-shaders:A-helpers:3 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:H-inclusion:2 -->Helper lanes exist only in pixel shaders and are present only if the shader contains
a quad or derivative operation (gradient/Sample) that requires all four lanes of a quad.
After the last quad or derivative operation in the shader code the helper lanes are not
 guaranteed to exist. Consequently, there might actually be no helper lanes at all if
 the shader does not have any quad or derivative operations.<!-- d3d12-review-inline:end:pixel-shaders:H-inclusion:2 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1140:modified:58 -->By default, most [wave operations](common-shader-internals.md#waves) exclude helper lanes.<!-- d3d12-review-inline:end:pixel-shaders:destination:1140:modified:58 --></ins>

<a id="wave-helper-participation"></a>

### Wave helper participation

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1109:modified:59 -->Shader Model 6.7 and later require support for the optional `WaveOpsIncludeHelperLanes` attribute. If the pixel shader specifies it, the device must include helper lanes in all wave operations.<!-- d3d12-review-inline:end:pixel-shaders:destination:1109:modified:59 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:H-inclusion:3 -->For shaders using the `WaveOpsIncludeHelperLanes` option, the helper lanes will be
 guaranteed to exist until the last wave operation in the shader code, in addition to
  quad and derivative ops. The attribute will never activate any helper lanes.<!-- d3d12-review-inline:end:pixel-shaders:H-inclusion:3 --></ins>

<a id="helper-attribute"></a>

#### Attribute scope and libraries

See [compiled shader feature flag](dxil.md#helper-feature).

##### Non-library shaders

The attribute can be specified on the shader entry point function. It applies to the whole shader module.

```hlsl
[WaveOpsIncludeHelperLanes]
void PSMain() { /* shader body */ }
```

This attribute is valid only in pixel shaders. The compiler will issue a warning if it is present
in any other type of shader.

##### Library shaders

For shader model 6.7 the use of `WaveOpsIncludeHelperLanes` attribute in libraries is not supported.

<a id="is-helper-lane"></a>

### Helper query

<a id="helper-query"></a>

#### IsHelperLane

<ins><!-- d3d12-review-inline:begin:pixel-shaders:H-query:0 -->IsHelperLane() is an intrinsic introduced in Shader Model 6.6 that returns true if a given lane in a pixel shader is
a helper lane.  Helper lanes are nonvisible pixels that are executing due to gradient operations or discarded pixels.
IsHelperLane() returns false for all visible pixels in a pixel shader and it returns false for all other shader stages.<!-- d3d12-review-inline:end:pixel-shaders:H-query:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:H-query:1:modified:source-67a0576366e8fcae-0-0 -->On supported earlier DXIL profiles, the compiler supplies a software fallback for IsHelperLane()<!-- d3d12-review-inline:end:pixel-shaders:H-query:1:modified:source-67a0576366e8fcae-0-0 --></ins>.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:H-query:2:modified:chronology-omission -->When using the default helper-excluding wave intrinsics in pixel shaders, you can end up with undefined results for certain
values in helper lanes.  This can lead to problems, like undefined screen-space derivatives or unintentional infinite loops (hangs),
when depending on results from wave intrinsics. Compiler diagnostics warn about problematic dependencies but can miss some of them.
IsHelperLane provides a way for the shader to explicitly vary behavior on helper lanes to guard against potential problems, for instance by
explicitly excluding helper lanes from entering a loop which depends on a wave intrinsic for its exit condition.<!-- d3d12-review-inline:end:pixel-shaders:H-query:2:modified:chronology-omission --></ins>

```hlsl
bool IsHelperLane()
```

<a id="rovs"></a>

## Rasterizer ordered views

<a id="rov-ordering"></a>

### Ordered overlapping invocations

<ins><!-- d3d12-review-inline:begin:pixel-shaders:R-semantics:0 -->Rasterizer Ordered Views (ROVs) allow Pixel Shader code to mark UAV
bindings with a declaration that alters ordinary unordered access ordering, guaranteeing order of UAV
accesses for any pair of overlapping Pixel Shader invocations.
"Overlapping" means that the invocations are generated by the same
Draw\* API call and share the same pixel coordinate when in
pixel-frequency execution mode, and same pixel and sample coordinate in
sample-frequency mode. The order in which overlapping Pixel Shader
invocations' ROV accesses are executed must be the order in which the
geometry was submitted (see [Work ordering](vertex-processing.md#geometry-view-ordering)). This means that, for overlapping Pixel Shader invocations, ROV
writes performed by a Pixel Shader invocation must be available to read
by a subsequent invocation and must not affect reads by a previous
invocation, and ROV reads performed by a Pixel Shader invocation must
reflect writes by a previous invocation and must not reflect writes by a
subsequent invocation. This is important for UAVs because they are
not generally ordered by the fixed-order pipeline output guarantees.<!-- d3d12-review-inline:end:pixel-shaders:R-semantics:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:R-semantics:0:modified:challenge-ps1-mesh-route -->For mesh workloads, see [Rasterization order](amplification-and-mesh-shaders.md#rasterization-order) for ordering guarantees and the exception for child mesh shader groups of one amplification shader group.<!-- d3d12-review-inline:end:pixel-shaders:R-semantics:0:modified:challenge-ps1-mesh-route --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1207:modified:60 -->See [ROV interlocks under variable rate shading](#vrs-raster-order-views) and [effects of helper and discarded invocations](#helper-lanes).<!-- d3d12-review-inline:end:pixel-shaders:destination:1207:modified:60 --></ins>

<a id="rov-declarations"></a>

### Shader declarations

<ins><!-- d3d12-review-inline:begin:pixel-shaders:R-declarations:0 -->The Raster Ordered Views are declared with the following HLSL
Objects, and are only allowed in the Pixel Shader:<!-- d3d12-review-inline:end:pixel-shaders:R-declarations:0 --></ins>

- `RasterizerOrderedBuffer`
- `RasterizerOrderedByteAddressBuffer`
- `RasterizerOrderedStructuredBuffer`
- `RasterizerOrderedTexture1D`
- `RasterizerOrderedTexture1DArray`
- `RasterizerOrderedTexture2D`
- `RasterizerOrderedTexture2DArray`
- `RasterizerOrderedTexture3D`

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:modified:rov-query -->ROVs require [`OPTIONS.ROVsSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options)<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:modified:rov-query --></ins>.<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-rov-contract:0:authored:fragment-middle --> PSO creation validates the shader's requirement. They use ordinary UAV resources/descriptors with shader-declared rasterizer ordering. DXBC marks ordered UAV declarations<!-- d3d12-review-inline:end:pixel-shaders:N-rov-contract:0:authored:fragment-middle --></ins>.<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-rov-contract:0:authored:fragment-suffix --> DXIL resource properties carry the ordered requirement.<!-- d3d12-review-inline:end:pixel-shaders:N-rov-contract:0:authored:fragment-suffix --></ins>

<a id="outputs"></a>

## Outputs

The Pixel Shader is capable of outputting up to 8 32-bit*4-component elements of data, in addition
to an optional 32-bit float scalar depth value for the depth test.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:830:modified:43 -->Color output component types follow HLSL/profile and render target compatibility. The four-component output register interface does not restrict color outputs to float types. Coverage and stencil reference are scalar integer outputs, and depth is scalar float.<!-- d3d12-review-inline:end:pixel-shaders:destination:830:modified:43 --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:1:authored:export-rate -->See [the effect of depth and stencil exports on shading rate](#vrs-depth).<!-- d3d12-review-inline:end:pixel-shaders:architecture:1:authored:export-rate --></ins>

<a id="output-writes"></a>

### Declared output writes

The component(s) of any output o# registers that a Shader intends to write must be [declared](../archive/D3D11_3_FunctionalSpec.htm#inst_oDCL)
(statically) in each Pixel Shader, down to the component level. A distinct mask for each o# is permitted.

If a given o# register has no components declared for output then the RenderTarget at that output slot is not modified
regardless of any other settings (such as write masks or blend modes).

If a given o# register IS declared for output, then all the declared components are assumed to be output from the Shader,
however separate write-enable [masks](output-merger.md#write-masks), per-RenderTarget, per-component, can be set outside the Shader
at the Output Merger which ultimately decides which components get written to the RenderTarget (through the Output
Merger blend if applicable). Therefore, hardware never needs to track during Shader execution which
output registers/components are written, and can assume all declared ones are written, while relying on the masks
defined outside the Shader to determine which portions of the RenderTarget(s) get updated.

Partial writes to a given o# output register (writing a nonempty proper subset of the declared components)
will produce undefined results in the unwritten component(s) that were declared for output.
<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:851:modified:44 -->For example, declaring `o0.rga` but writing only `o0.r` leaves `o0.ga` undefined. For unblended output, only enabled components of surviving samples are written. The application can mask off unwritten components when the choice is uniform for the draw, since write masks can change only between draws. With blending, an enabled component can depend on a masked component, for example source alpha. See [write masks](output-merger.md#write-masks) and [dual-source blending](output-merger.md#dual-source-blending).<!-- d3d12-review-inline:end:pixel-shaders:destination:851:modified:44 --></ins>

Note that o# registers may be written multiple times in a Shader; the defined output of the Shader is the
contents of the declared o# register components at the end of Shader
execution, only for o# registers that were actually written at all. Of course, if the Shader was ["discard"](../archive/D3D11_3_FunctionalSpec.htm#inst_DISCARD)ed,
that would mean there are no outputs.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-output-writes:5 -->It is permissible for a pixel shader to have no declared outputs - this case is **not** treated as a NULL pixel
shader, especially because of the interaction with 'discard'.
[Pipeline statistics](counters-queries-and-predication.md#pipeline-statistics) count invocations of a pixel shader that has no declared outputs.
If the pixel shader is NULL and DepthEnable and StencilEnable are both FALSE, rasterization is disabled and
rasterizer-related counters, CInvocations and CPrimitives, will not update.<!-- d3d12-review-inline:end:pixel-shaders:A-output-writes:5 --></ins>

<a id="depth-output"></a>

### Depth output

If a Shader intends to write to oDepth, it must be [declared](../archive/D3D11_3_FunctionalSpec.htm#inst_oDepthDCL) statically in the Shader, just as o# registers.
<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:872:modified:45 -->A DXIL pixel shader may declare only one [depth semantic](dxil.md#validation-rules). Under [default testing](#default-depth-stencil), the declared depth replaces the interpolated depth for the depth comparison, if enabled. [Forced early testing](#early-depth-stencil) ignores the depth export. Failure to write oDepth when declared results in undefined behavior
(which may or may not include discard of the pixel/sample). This is consistent with the undefined behavior when not writing to
declared o#. In pixel-frequency execution, the single oDepth output is replicated to all samples for their unique depth tests. In
sample-frequency execution, each sample gets a Pixel Shader invocation, so oDepth can provide unique values per-sample.<!-- d3d12-review-inline:end:pixel-shaders:destination:872:modified:45 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-depth-output:1 -->If a developer wants to control whether depth gets written to the depth buffer, the Output Merger has a depth write enable state,
which at Draw*() granularity can control the write, which is consistent with the handling of o# register writes as well.
If a developer wishes to obtain the behavior where not writing to oDepth results in discard of the pixel, the application can always
use the [discard](../archive/D3D11_3_FunctionalSpec.htm#inst_DISCARD) instruction explicitly.<!-- d3d12-review-inline:end:pixel-shaders:A-depth-output:1 --></ins>

<a id="depth-range"></a>

#### Depth value range

Any float32 value including +/-INF and NaN can be written to oDepth. <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:890:authored:46 -->See [depth clamping and conversion](output-merger.md#depth-clamp).<!-- d3d12-review-inline:end:pixel-shaders:destination:890:authored:46 --></ins>

<a id="conservative-depth"></a>

### Conservative depth output

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-conservative-depth:0 -->Conservative oDepth provides knowledge of the correspondence between oDepth and the rasterizer generated depth in a pixel shader.
This enables early depth culling and depth modification to be used together.<!-- d3d12-review-inline:end:pixel-shaders:A-conservative-depth:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-conservative-depth:1 -->Under [default depth testing](#default-depth-stencil), declaring an arbitrary depth output disables early depth culling. A shader can instead promise to write a depth less than or equal to, or greater than or equal to, the rasterizer depth. This permits early depth culling when the conservative depth mode and [comparison mode](#conservative-depth-modes) are compatible.<!-- d3d12-review-inline:end:pixel-shaders:A-conservative-depth:1 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-conservative-depth:2 -->If a Shader intends to use conservative depth writes, it must be [declared](../archive/D3D11_3_FunctionalSpec.htm#inst_ConservativeoDepthDCL) statically in the Shader with parameters
[SV_DepthGreaterEqual](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_DEPTH_GREATER_EQUAL) or [SV_DepthLessEqual](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_DEPTH_LESS_EQUAL).
If the shader chooses SV_DepthGreaterEqual or SV_DepthLessEqual, then the shader promises that it never writes smaller or larger values (respectively) than the
rasterizer depth value. Breaking this promise results in undefined behavior.<!-- d3d12-review-inline:end:pixel-shaders:A-conservative-depth:2 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-conservative-depth:3 -->The valid range is identical to that for standard oDepth.<!-- d3d12-review-inline:end:pixel-shaders:A-conservative-depth:3 --></ins>

<a id="conservative-depth-modes"></a>

#### Compatible comparison modes

[SV_DepthGreaterEqual:](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_DEPTH_GREATER_EQUAL)

If the shader declares the depth output as SV_DepthGreaterEqual, the system assumes it can enable early depth cull when the depth
comparison mode is "less" or "less or equal".

[SV_DepthLessEqual:](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_DEPTH_LESS_EQUAL)

If the shader declares the depth output as SV_DepthLessEqual, the system assumes it can enable early depth cull when the depth
comparison mode is "greater" or "greater or equal".

Using SV_DepthGreaterEqual and SV_DepthLessEqual is valid with any depth mode, but the early depth cull will be disabled if the <ins><!-- d3d12-review-inline:begin:pixel-shaders:A-conservative-depth-modes:4:modified:GRI11 -->knowledge of GreaterEqual/LessEqual<!-- d3d12-review-inline:end:pixel-shaders:A-conservative-depth-modes:4:modified:GRI11 --></ins> is not compatible with the early depth cull optimization.

<a id="conservative-depth-clamp"></a>

#### Promise violations and compiler declarations

Implementations may choose to pick a particular behavior when the app breaks the promises described above by clamping to the
rasterizer depth. The rasterizer depth value that would be used to clamp against is the centroid depth value if the shader is executing at pixel-frequency
or sample depth at sample-frequency.
<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:931:modified:47 -->If a shader declares conservative depth and inputs position, the HLSL compiler requires linear_noperspective_centroid or linear_noperspective_sample interpolation unless the shader already runs at sample frequency.<!-- d3d12-review-inline:end:pixel-shaders:destination:931:modified:47 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-conservative-depth-clamp:4 -->The shader can also ask for position to be interpolated with linear_noperspective_sample, but that makes the shader run at sample-frequency,
so the situation is simpler given there is a depth per sample and thus a clamp per sample. Similarly, if the shader is running at sample
frequency for some other reason (such as inputting sample index), input depth can be interpolated in any valid way, unaffected by
whether or not the shader is outputting conservative depth.<!-- d3d12-review-inline:end:pixel-shaders:A-conservative-depth-clamp:4 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-conservative-depth-clamp:1 -->**History (2025).** This clamping was originally intended to be performed by either the HLSL compiler or by the driver (spec was ambiguous), avoiding undefined behavior.
But it appears tests weren't authored to verify clamping, so it turns out the compiler and many implementations haven't performed clamping for years (and it isn't worth starting to clamp now that this was noticed in 2025).<!-- d3d12-review-inline:end:pixel-shaders:A-conservative-depth-clamp:1 --></ins>

The compiler enforcement of interpolation mode described here was always present on the assumption that clamping is happening, and it isn't being removed.

The purpose for requiring centroid in pixel-frequency execution is that it guarantees the clamp is done against a safe depth value
within the gamut of the covered samples, thus not violating any traditional depth optimizations. More ideal would have been to
pick the min or max covered sample, depending on which conservative depth mode is chosen, but that would have been too costly
to require hardware to compute for the benefit. It was deemed adequate to use an existing interpolation mode – centroid.

<a id="output-coverage"></a>

### Output coverage

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:953:modified:48 -->The pixel shader writes its output coverage mask to `oMask`. Like [`SampleMask`](output-merger.md#sample-mask), this mask can remove samples from coverage. Without a [forced sample count](rasterization.md#forced-pattern-behavior), the final coverage values
are the result of ANDing the sample mask with the coverage mask, followed by the output coverage mask if one is written.
Alpha to Coverage is disabled if this register is written in a shader.<!-- d3d12-review-inline:end:pixel-shaders:destination:953:modified:48 --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:4:authored:coverage-order -->For coarse pixels, see [packed coverage](#vrs-sv_coverage).<!-- d3d12-review-inline:end:pixel-shaders:architecture:4:authored:coverage-order --></ins>

When the Pixel Shader runs at sample-frequency, the coverage mask is also ANDed with a mask that selects the sample currently being
processed. As a result, sample N is always masked by bit N of oMask. This allows a shader to run at either sample-frequency or
pixel-frequency with identical oMask behavior. The same rule applies to Alpha To Coverage when the shader runs at sample-frequency.

If a Shader intends to write to oMask, it must be [declared](../archive/D3D11_3_FunctionalSpec.htm#inst_oMaskDCL) statically in the Shader, just as o# registers.
The Shader is then assumed to always write oMask. Failure to write oMask means its contents are undefined as with any other output register
(which may or may not cause random samples to disappear).

<ins><!-- d3d12-review-inline:begin:pixel-shaders:A-output-mask:3 -->It is valid for a Pixel Shader to not have any outputs other than oMask, such as for a z-prepass. This is similar to outputting
nothing but using [discard](../archive/D3D11_3_FunctionalSpec.htm#inst_DISCARD), except with per-sample control.<!-- d3d12-review-inline:end:pixel-shaders:A-output-mask:3 --></ins>

<a id="stencil-reference"></a>

### Shader stencil reference

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:972:modified:49 -->`SV_StencilRef` is a scalar `uint` output. At pixel frequency its reference is used for the covered samples of that invocation. Sample-frequency execution can provide separate values.<!-- d3d12-review-inline:end:pixel-shaders:destination:972:modified:49 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:976:modified:50 -->Under [default testing](#default-depth-stencil), the shader replaces the [stencil reference for the selected face](output-merger.md#stencil) for both the stencil test and `D3D12_STENCIL_OP_REPLACE`. The stencil write mask still applies. [Forced early tests and updates](#early-depth-stencil) ignore the shader reference.<!-- d3d12-review-inline:end:pixel-shaders:destination:976:modified:50 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:stencil-reference:0:modified:delta-framing-2 -->This feature is optional.<!-- d3d12-review-inline:end:pixel-shaders:stencil-reference:0:modified:delta-framing-2 --></ins> To test for its support, check the *PSSpecifiedStencilRefSupported* boolean field of [**D3D12\_FEATURE\_DATA\_D3D12\_OPTIONS**](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) using [**CheckFeatureSupport**](devices-and-capabilities.md#id3d12device-checkfeaturesupport).

<a id="vrs"></a>

## Variable rate shading

<ins><!-- d3d12-review-inline:begin:pixel-shaders:V-model:0:modified:source-5824c27da68804cf-0-0 -->Coarse shading<!-- d3d12-review-inline:end:pixel-shaders:V-model:0:modified:source-5824c27da68804cf-0-0 --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:V-model:0:modified:delta-framing -->groups fine pixels into a single coarse pixel. The pixel shader runs once for the group and its result is broadcast to the samples in the group. Coverage and depth/stencil tests still operate at full sample resolution.<!-- d3d12-review-inline:end:pixel-shaders:V-model:0:modified:delta-framing --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:vrs -->Variable rate shading (VRS) lets the application vary the coarse pixel size after allocating the render target. Both tiers support a [per-draw rate](#vrs-command). Tier 2 can [combine](#vrs-combiners) that rate with a [per-primitive rate](#vrs-primitive) and a [screen-space image](#vrs-image) to vary the rate within a draw.<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:vrs --></ins>

<a id="vrs-support"></a>

<a id="coarse-pixel-size-support"></a>

### Coarse size and MSAA support

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1273:modified:62 -->Both tiers accept requests for the basic coarse rates below. The additional rates require [`AdditionalShadingRatesSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6). Neither tier supports combinations that require tracking more than 16 samples per pixel shader invocation.<!-- d3d12-review-inline:end:pixel-shaders:destination:1273:modified:62 --></ins>

<!-- d3d12-review-alert:begin:pixel-shaders:N-vrs-msaa-matrix:0:authored:migration-d90637e3929b463b-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | MSAA samples | Basic coarse rates | Additional-cap coarse rates |
> |---|---|---|
> | 1 | 1x2, 2x1, 2x2 | 2x4, 4x2, 4x4 |
> | 2 | 1x2, 2x1, 2x2 | 2x4 |
> | 4 | 1x2, 2x1, 2x2 | none |
> | 8 or 16 | none | none |

<!-- d3d12-review-alert:end:pixel-shaders:N-vrs-msaa-matrix:0:authored:migration-d90637e3929b463b-0 -->

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-vrs-msaa-matrix:1:authored:migration-28592566f59ca069-0 -->Fine 1x1 execution is separate from coarse rate support. The sixteen-samples-per-coarse-invocation ceiling is necessary, not sufficient: for example, 4x2 at 2x MSAA is not supported although its product is sixteen.<!-- d3d12-review-inline:end:pixel-shaders:N-vrs-msaa-matrix:1:authored:migration-28592566f59ca069-0 --></ins>

<a id="vrs-tiering"></a>

<a id="tier-1"></a>
<a id="tier-2"></a>
<a id="list-of-caps"></a>

### Tiers and capabilities

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1295:modified:63 -->Tier 1 applies one rate uniformly to the draw. Requesting 1x2, programming sample positions or using conservative rasterization may cause a fallback to fine shading.<!-- d3d12-review-inline:end:pixel-shaders:destination:1295:modified:63 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1326:modified:64 -->Tier 2 guarantees the [requested rate](#vrs-grid) for supported combinations. [Depth or stencil export](#vrs-depth) and [sample-frequency execution](#vrs-sample) require fine shading.<!-- d3d12-review-inline:end:pixel-shaders:destination:1326:modified:64 --></ins>

| **Feature** | **Tier 1** | **Tier 2** |
| --- | --- | --- |
| Per draw rate selection | Y | Y |
| Supports request for <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1302:modified:65 -->1x1 and [basic coarse rates](#vrs-support)<!-- d3d12-review-inline:end:pixel-shaders:destination:1302:modified:65 --></ins> | Y | Y |
| Shading rate 1x2 is guaranteed available if requested | N | Y |
| Coarse shading is guaranteed available when programmable sample positions are used | N | Y |
| Coarse shading is guaranteed available when conservative rasterization is used | N | Y |
| [Additional coarse pixel sizes](#vrs-support) | CAP (AdditionalShadingRatesSupported) | CAP (AdditionalShadingRatesSupported) |
| Per provoking vertex rate selection when one viewport is used<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1307:authored:66 --> without writing `SV_ViewportArrayIndex`<!-- d3d12-review-inline:end:pixel-shaders:destination:1307:authored:66 --></ins> | N | Y |
| Per provoking vertex rate selection when multiple viewports are used<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1308:authored:67 --> or `SV_ViewportArrayIndex` is written<!-- d3d12-review-inline:end:pixel-shaders:destination:1308:authored:67 --></ins> | N | CAP (<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1308:modified:68 -->PerPrimitiveShadingRateSupportedWithViewportIndexing<!-- d3d12-review-inline:end:pixel-shaders:destination:1308:modified:68 --></ins>) |
| Screenspace image-based rate selection | N | Y |
| SV_ShadingRate PS input | N | Y |
| Shader can get or set SV_Coverage when coarse pixel shading is used | N | Y |
| <ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:14:modified:mask-tier -->[SampleMask](#vrs-tier-mask)<!-- d3d12-review-inline:end:pixel-shaders:architecture:14:modified:mask-tier --></ins> may be something other than full mask when coarse pixel shading is used | N | Y |
| Pull model can be used when coarse pixel shading is used | N | Y |

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1315:modified:69 -->`PerPrimitiveShadingRateSupportedWithViewportIndexing` does not enable different shading rates per viewport. A shader can vary the primitive rate [by view instance](#vrs-primitive).<!-- d3d12-review-inline:end:pixel-shaders:destination:1315:modified:69 --></ins>

<a id="vrs-types"></a>

### VRS capability and combiner types

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-options6-owner:0:authored:migration-dd3ae6bc0580ef4a-0 -->VRS capability fields are reported in [`D3D12_FEATURE_DATA_D3D12_OPTIONS6`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6).<!-- d3d12-review-inline:end:pixel-shaders:N-options6-owner:0:authored:migration-dd3ae6bc0580ef4a-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:pixel-shaders:feature-query-layout-D3D12_FEATURE_DATA_D3D12_OPTIONS10-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_D3D12_OPTIONS10` with [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).<!-- d3d12-review-inline:end:pixel-shaders:feature-query-layout-D3D12_FEATURE_DATA_D3D12_OPTIONS10-selector:0:authored:reference-normalization --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS10
{
    BOOL VariableRateShadingSumCombinerSupported;
    BOOL MeshShaderPerPrimitiveShadingRateSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS10;
```

##### Members

`VariableRateShadingSumCombinerSupported`

<ins><!-- d3d12-review-inline:begin:pixel-shaders:feature-query-layout-options10-sum:0:authored:reference-normalization -->[out] Indicates support for the [SUM shading-rate combiner](#vrs-combiners).<!-- d3d12-review-inline:end:pixel-shaders:feature-query-layout-options10-sum:0:authored:reference-normalization --></ins>

`MeshShaderPerPrimitiveShadingRateSupported`

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1254:modified:61 -->[out] Indicates support for [per-primitive shading rates from mesh shaders](#vrs-primitive).<!-- d3d12-review-inline:end:pixel-shaders:destination:1254:modified:61 --></ins>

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

<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:pack -->For example, the following expression encodes a 2x1 rate:<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:pack --></ins>

```cpp
#define D3D12_SHADING_RATE_X_AXIS_SHIFT 2
#define D3D12_SHADING_RATE_VALID_MASK 3
#define D3D12_MAKE_COARSE_SHADING_RATE(x,y) ((x) << D3D12_SHADING_RATE_X_AXIS_SHIFT | (y))
D3D12_MAKE_COARSE_SHADING_RATE(
    D3D12_AXIS_SHADING_RATE_2X,
    D3D12_AXIS_SHADING_RATE_1X)
```

<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:unpack -->These macros extract the two axis values from a packed rate such as<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:unpack --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:V-rate-encoding:7:modified:source-72a2b686bde1a504-0-0 -->SV_ShadingRate<!-- d3d12-review-inline:end:pixel-shaders:V-rate-encoding:7:modified:source-72a2b686bde1a504-0-0 --></ins>:

```cpp
#define D3D12_GET_COARSE_SHADING_RATE_X_AXIS(x) (((x) >> D3D12_SHADING_RATE_X_AXIS_SHIFT) & D3D12_SHADING_RATE_VALID_MASK)
#define D3D12_GET_COARSE_SHADING_RATE_Y_AXIS(y) ((y) & D3D12_SHADING_RATE_VALID_MASK)
```

<a id="vrs-command"></a>

### Command level contribution

<ins><!-- d3d12-review-inline:begin:pixel-shaders:V-rate:1 -->The application sets the per-draw rate with [RSSetShadingRate](#rssetshadingrate). The method takes a [D3D12_SHADING_RATE](#vrs-encodings) value and an optional pair of [combiners](#vrs-combiners) that control the other contributions.<!-- d3d12-review-inline:end:pixel-shaders:V-rate:1 --></ins>

<a id="vrs-primitive"></a>

### Primitive contribution

A system value provides the ability to specify a shading rate term as either a per-primitive or per-provoking-vertex attribute. This settable semantic is SV_ShadingRate. SV_ShadingRate exists as part of shader model 6_4.

The SV_ShadingRate attribute is flat-shaded— that is, propagated to all pixels in the current triangle or line primitive. Use of SV_ShadingRate can enable finer-grained control of image quality compared to the other shading rate specifiers.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1439:modified:73 -->On Tier 2, VS and GS can set `SV_ShadingRate` independently of mesh shader rate support. MS can also set it subject to the capability below. No other stage can set it.<!-- d3d12-review-inline:end:pixel-shaders:destination:1439:modified:73 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:mesh -->The application must not set `SV_ShadingRate` from a mesh shader unless [`MeshShaderPerPrimitiveShadingRateSupported`](#d3d12_feature_data_d3d12_options10) is `TRUE`. Violating this requirement results in undefined rendering behavior.<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:mesh --></ins>

> **Remark**
> <ins><!-- d3d12-review-inline:begin:pixel-shaders:GRI11:2:modified:current-validation -->The runtime does not strictly validate setting of MS per-primitive shading rates against the cap. SDK layers produce a softer-than-error message if the application tries to set a per-primitive shading rate from MS but the cap does not permit it.<!-- d3d12-review-inline:end:pixel-shaders:GRI11:2:modified:current-validation --></ins>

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

The screen-space image allows the app to create an “LOD mask” image indicating regions of varying quality, such as areas which will be covered by motion blur, depth-of-field blur, transparent objects, or HUD UI elements. The resolution of the image is in macroblocks, not the resolution of the render target. In other words, the subsampling data is specified at a granularity of 8x8<ins><!-- d3d12-review-inline:begin:pixel-shaders:V-image:1:modified:source-7ba66acede55ffd2-0-0 -->, 16x16 or 32x32<!-- d3d12-review-inline:end:pixel-shaders:V-image:1:modified:source-7ba66acede55ffd2-0-0 --></ins> pixel tiles as indicated by the VRS tile size.

#### Tile size
<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1368:modified:70 -->[`OPTIONS6.ShadingRateImageTileSize`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6) reports the supported tile size.<!-- d3d12-review-inline:end:pixel-shaders:destination:1368:modified:70 --></ins>

Tiles are square, and the size refers to the tile’s width or height in texels.

If the hardware does not support Tier 2 variable rate shading, the capability query for the tile size will yield 0.

If the hardware does support Tier 2 variable rate shading, the tile size is one of
* 8
* 16
* <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1377:authored:71 -->32<!-- d3d12-review-inline:end:pixel-shaders:destination:1377:authored:71 --></ins>

#### Screen space image size
For a render target of size {rtWidth, rtHeight}, using a given tile size called VRSTileSize, the screen space image that will cover it is of dimensions

```
 {ceil((float)rtWidth / VRSTileSize), ceil((float)rtHeight / VRSTileSize)}.
```

The screenspace image’s top left (0, 0) is locked to the render-target’s top left (0, 0).

To look up the (x,y) co-ordinate of a tile that corresponds to a particular location in the render target, divide the window-space co-ordinates of (x, y) by the tile size, ignoring fractional bits.

If the screen space image is larger than it needs to be for a given render target, the extra portions at the right and/or bottom are not used.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1392:modified:72 -->If a read is outside the image, the image contributes 1x1 before [combination](#vrs-combiners), rather than forcing the final rate to 1x1.<!-- d3d12-review-inline:end:pixel-shaders:destination:1392:modified:72 --></ins>

#### Format, layout, resource properties
<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:image -->The application must use a non-array `TEXTURE2D` resource with format `DXGI_FORMAT_R8_UINT` and texture layout `UNKNOWN`. It must explicitly specify one mip level, a sample count of 1 and sample quality 0. The resource must not reside on an `UPLOAD` or `READBACK` heap.<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:image --></ins>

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
<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:state -->With legacy barriers, the application must ensure that the image is in the read-only `D3D12_RESOURCE_STATE_SHADING_RATE_SOURCE` state when a draw executes with the image bound. Validation checks the state at draw time. The resource can be in another state when the application calls [RSSetShadingRateImage](#rssetshadingrateimage). The application must transition the image out of the read-only state before writing it again.<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:state --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-image-enhanced:0:authored:migration-f947615f0f588b7e-0 -->For enhanced barriers, use `D3D12_BARRIER_LAYOUT_SHADING_RATE_SOURCE` with `D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE` and the applicable `D3D12_BARRIER_SYNC_PIXEL_SHADING` synchronization. See [layout transitions](synchronization.md#layout-transitions) and [barrier access](synchronization.md#barrier-access).<!-- d3d12-review-inline:end:pixel-shaders:N-image-enhanced:0:authored:migration-f947615f0f588b7e-0 --></ins>

#### Setting the image
The screen-space image for specifying shader rate is set on the command list.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:V-image:32 -->No shader stage may read or write the resource while a draw uses it as its shading rate source.<!-- d3d12-review-inline:end:pixel-shaders:V-image:32 --></ins>

A *null* screen-space image can be set for specifying shader rate. This has the effect of 1x1 being consistently used as contribution from the screen-space image. The screen-space image can initially be considered set to *null*.

#### Promotion and Decay
A screen-space image resource does not have any special implications with respect to promotion or decay.

<a id="vrs-combiners"></a>

### Combining contributions

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1456:modified:74 -->`combiners[0]` combines the command list rate (A) with the primitive rate (B). `combiners[1]` combines that result (A) with the image rate (B). Each combiner operates on the logarithmic exponents for each axis: X is `(rate >> 2) & 3` and Y is `rate & 3`. For example, `SUM` of 2x1 and 1x2 gives 2x2.<!-- d3d12-review-inline:end:pixel-shaders:destination:1456:modified:74 --></ins>

![Combiners](../images/VariableRateShading/Combiners.PNG)

#### List of combiners
The following combiners are supported. Using a Combiner (C) and two inputs (A and B):
* Passthrough. C.xy = A.xy
* Override. C.xy = B.xy
* Higher quality. C.xy = min(A.xy, B.xy)
* Lower quality. C.xy = max(A.xy, B.xy)
* Apply cost B relative to A. C.xy = min(maxRate, A.xy + B.xy), also called "sum"

where *maxRate* is the largest permitted <ins><!-- d3d12-review-inline:begin:pixel-shaders:V-combiners:5:modified:source-4a2d35d55e871aa5-0-0 -->per-axis logarithmic shading rate<!-- d3d12-review-inline:end:pixel-shaders:V-combiners:5:modified:source-4a2d35d55e871aa5-0-0 --></ins> on the device. This would be
* D3D12_AXIS_SHADING_RATE_2X (i.e., a value of 1), if AdditionalShadingRatesSupported is false
* D3D12_AXIS_SHADING_RATE_4X (i.e., a value of 2), if AdditionalShadingRatesSupported is true

The choice of combiner for variable rate shading is set on the command list through RSSetShadingRate.

If no combiners are ever set, they stay at the default which is passthrough.

If the source to a combiner is a D3D12_AXIS_SHADING_RATE which is not allowed in the support table, the input is sanitized to a shading rate that is supported.

If the output of a combiner does not correspond to a shading rate supported on the platform, the result is sanitized to a shading rate that is supported.

Application usage of the "sum" combiner is only permitted <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1486:authored:75 -->on Tier 2<!-- d3d12-review-inline:end:pixel-shaders:destination:1486:authored:75 --></ins> when the VariableRateShadingSumCombinerSupported capability is TRUE. <ins><!-- d3d12-review-inline:begin:pixel-shaders:V-combiners:11:modified:source-fe8d37bdaf3ce979-0-0 -->Using<!-- d3d12-review-inline:end:pixel-shaders:V-combiners:11:modified:source-fe8d37bdaf3ce979-0-0 --></ins> the "sum" combiner when the VariableRateShadingSumCombinerSupported is FALSE means undefined rendering behavior.

> **Remark**
> <ins><!-- d3d12-review-inline:begin:pixel-shaders:GRI11:3:modified:current-validation -->The runtime does not strictly validate usage of the combiner against the cap. SDK layers produce a softer-than-error message if the SUM combiner is used but the cap does not permit it.<!-- d3d12-review-inline:end:pixel-shaders:GRI11:3:modified:current-validation --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:tier -->Tier 1 supports only the command list source. Selecting a combiner other than `PASSTHROUGH` is not by itself an API error on Tier 1.<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:tier --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1493:modified:76 -->The sanitization rules in this section apply to unsupported contributions from shaders and images and to unsupported combiner results.<!-- d3d12-review-inline:end:pixel-shaders:destination:1493:modified:76 --></ins>

<a id="vrs-grid"></a>

<a id="effective-rate-grids-and-interpolation"></a>

### <ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:9:modified:grid -->Effective rate and grids<!-- d3d12-review-inline:end:pixel-shaders:architecture:9:modified:grid --></ins>

For all tiers, it is expected that if a shading rate is requested, and it is supported on the device-and-MSAA-level-combination together with the relevant rendering feature areas, then that is the shading rate delivered by the hardware.

A requested shading rate means a shading rate computed as an output of the combiners (see <ins><!-- d3d12-review-inline:begin:pixel-shaders:V-grid-interpolation:1:modified:source-ce7c276b72f46c54-0-0 -->[combiners](#vrs-combiners)<!-- d3d12-review-inline:end:pixel-shaders:V-grid-interpolation:1:modified:source-ce7c276b72f46c54-0-0 --></ins>).

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1531:modified:78 -->See [coarse size and MSAA support](#vrs-support) and [Tier 1 fallback conditions](#vrs-tiering).<!-- d3d12-review-inline:end:pixel-shaders:destination:1531:modified:78 --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:3:authored:fine-rate -->For cases that require fine shading, see [depth and stencil exports](#vrs-depth) and [sample-based execution](#vrs-sample). See also the [restriction on target independent rasterization](#vrs-tir).<!-- d3d12-review-inline:end:pixel-shaders:architecture:3:authored:fine-rate --></ins>

#### Positioning of the Coarse Pixel Grid
When coarse pixel shading is used, the exact positioning of the coarse pixel grid (i.e., relative to the top left of the render target) may vary across different platforms.

#### VRS Tiles
On Tier 2 platforms, there is the notion of a "VRS Tile". VRS tile size determines
* The width and height of the render target area described by one texel of the screenspace image; it is likely to affect the size of the screenspace image an application will want to allocate
* The width and height of the region of a target having uniform shading rate when drawing one primitive

Because of this, "VRS tile size" is synonymous with "shading rate image tile size". For information on this <ins><!-- d3d12-review-inline:begin:pixel-shaders:V-grid-interpolation:8:modified:source-fa2870cadd00b68b-0-0 -->queryable quantity, see [Tile size](#vrs-image)<!-- d3d12-review-inline:end:pixel-shaders:V-grid-interpolation:8:modified:source-fa2870cadd00b68b-0-0 --></ins>.

An application may specify shading rates through the screenspace image or per-primitive or any type of combiners thereof, but it is not possible to have more than one shading rate used within the same VRS tile for one primitive.

##### Tiles and coarse pixels: sizing
VRS tiles are sized such that their dimensions are an even multiple of coarse pixel sizes.

##### Tiles and coarse pixels: positioning
The coarse pixel grid is locked to the VRS tile grid; that is, coarse pixels cannot straddle VRS tile boundaries.

<a id="vrs-query"></a>

### Reading the effective shading rate

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1499:modified:77 -->On Tier 2, a pixel shader using SM6.4 or later can read the effective rate for its invocation through `SV_ShadingRate`. This `uint` input uses the [D3D12_SHADING_RATE encoding](#vrs-encodings). It reports 1x1 when coarse shading is not in use. A pixel shader that declares this input and requests sample-frequency execution, for example through `SV_SampleIndex` or the `sample` interpolation modifier, fails compilation.<!-- d3d12-review-inline:end:pixel-shaders:destination:1499:modified:77 --></ins>

> **Remarks on Deferred Shading**
>
> Deferred shading applications’ lighting passes may need to know which shading rate was used for which area of the screen. This is so their lighting pass dispatches can launch at a coarser rate. The SV_ShadingRate variable can be used to accomplish this if it is written out to the gbuffer.

> **Remark on Tier 1 devices**
> Tier 1 devices do not support SV_ShadingRate. But, if an application needs to query the shading rate on Tier 1 hardware, it could work around this limitation by taking X and Y screen-position gradients to ascertain coarse pixel width and height respectively.

<a id="vrs-depth"></a>

### Fine depth/stencil resolution and exports

When coarse pixel shading is used, depth and stencil and coverage are always computed and emitted at the full sample resolution.

> **Remark: Reading depth from pixel shaders**
> When SV_Position.z is read from a pixel shader, the value read is an interpolated position value. This value may differ from the corresponding depth buffer contents. See [input depth requirements](#input-depth). Reading SV_Position.z from a pixel shader does not affect coarse shading.

#### Export of Depth and Stencil
If a pixel shader exports depth or stencil (for example, by writing SV_Depth or SV_StencilRef) then shading occurs at fine rate. That is to say, coarse shading is disabled.

<a id="vrs-sv_coverage"></a>

### Sample patterns and packed coverage

<a id="vrs-tier-mask"></a>

> **Note**
>
> When coarse pixel shading is used on Tier 1, SampleMask is always a full mask. If SampleMask is configured to not be a full mask, coarse pixel shading is disabled on Tier 1.

#### Programmed sample positions
When the API SetSamplePositions is used with coarse shading, the API sets the sample positions for fine pixels.

#### SV_Coverage
If SV_Coverage is declared as a shader input or output on Tier 1, coarse pixel shading is disabled.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:iteration1:0:modified:coverage-direction -->On Tier 2, a pixel shader can use `SV_Coverage` with coarse shading. As an [input](#input-coverage), it reports primitive coverage after application of `SampleMask`. As an [output](#output-coverage), it can mask out additional samples.<!-- d3d12-review-inline:end:pixel-shaders:iteration1:0:modified:coverage-direction --></ins>

When coarse pixel shading is used— allowing multiple source pixels to comprise a <ins><!-- d3d12-review-inline:begin:pixel-shaders:V-samples-coverage:5:modified:source-d4f4f92d841f12de-0-0 -->coarse pixel<!-- d3d12-review-inline:end:pixel-shaders:V-samples-coverage:5:modified:source-d4f4f92d841f12de-0-0 --></ins>— the coverage mask represents all samples <ins><!-- d3d12-review-inline:begin:pixel-shaders:V-samples-coverage:5:modified:source-d4f4f92d841f12de-0-1 -->in that coarse pixel<!-- d3d12-review-inline:end:pixel-shaders:V-samples-coverage:5:modified:source-d4f4f92d841f12de-0-1 --></ins>.

<ins><!-- d3d12-review-inline:begin:pixel-shaders:V-samples-coverage:6:modified:source-2b6f64f49120bb56-0-0 -->The mask size depends on the coarse pixel size and sample count. For example, with `D3D12_SHADING_RATE_2X2` and 4x MSAA, a coarse pixel contains four fine pixels with four samples each. The mask therefore uses 16 bits, even if only some of those samples are covered.<!-- d3d12-review-inline:end:pixel-shaders:V-samples-coverage:6:modified:source-2b6f64f49120bb56-0-0 --></ins>

The following table indicates how many coverage bits are needed for each combination of coarse pixel size and MSAA level.

##### Number of Coverage Bits Needed

![NumberOfCoverageBits](../images/VariableRateShading/NumberOfCoverageBits.PNG)

<ins><!-- d3d12-review-inline:begin:pixel-shaders:V-samples-coverage:10 -->As indicated in the above table, it is not possible to use coarse pixels to write to more than 16 samples at a time using the variable rate shading feature exposed through D3D12. This restriction is brought about by D3D12’s constraints regarding which MSAA levels are allowed with which coarse pixel size (see [coarse size support table](#vrs-support)).<!-- d3d12-review-inline:end:pixel-shaders:V-samples-coverage:10 --></ins>

##### Ordering and Format of Bits in the Coverage Mask
<ins><!-- d3d12-review-inline:begin:pixel-shaders:V-samples-coverage:12 -->Bits of the coverage mask adhere to a well-defined order. The mask consists of the coverages from pixels from left-to-right, then top-to-bottom (row-major) order. Coverage bits are the low-order bits of the coverage semantic and are densely packed together.<!-- d3d12-review-inline:end:pixel-shaders:V-samples-coverage:12 --></ins>

The table below shows the coverage mask format for supported combinations of coarse pixel size and MSAA level.

![Coverage1x](../images/VariableRateShading/Coverage1x.PNG)

The following table portrays 2xMSAA pixels, where each pixel has two samples of indices 0 and 1.

The positioning of the labels of samples on the pixels are for illustrative purposes and do not necessarily convey the spatial {X, Y} locations of samples on that pixel; especially given sample positions can be programmatically changed. Samples are referred to by their 0-based index.

![Coverage2x](../images/VariableRateShading/Coverage2x.PNG)

The following table shows 4xMSAA pixels, where each pixel has four samples of indices 0, 1, 2, and 3.

![Coverage4x](../images/VariableRateShading/Coverage4x.PNG)

<a id="vrs-derivatives"></a>

### Screen-space Derivatives
<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1558:modified:79 -->Coarse shading increases the spacing between adjacent pixel shader invocations. For example, with a constant spatial gradient, 2x2 coarse pixels double the corresponding differences in both directions.<!-- d3d12-review-inline:end:pixel-shaders:destination:1558:modified:79 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1560:modified:80 -->Larger implicit gradients can select less detailed mips. See [LOD and anisotropy](common-shader-internals.md#lod-and-anisotropy).<!-- d3d12-review-inline:end:pixel-shaders:destination:1560:modified:80 --></ins>

### Attribute Interpolation
Inputs to a pixel shader are interpolated based on their source vertices. Because variable rate shading affects the areas of the target written by each invocation of the pixel shader, it interacts with attribute interpolation. The three types of interpolation are center, centroid and sample.

<a id="vrs-center"></a>

#### Center
The center interpolation location for a coarse pixel is the geometric center of the full coarse pixel area.
SV_Position is always interpolated at center of the coarse pixel region.

> **Remark about non-covered interpolation locations**
> Center interpolation behavior for coarse shading makes it possible to interpolate things at a location not covered by the geometry. This general idea has special implications for texture co-ordinate interpolation.
>
> Suppose, for example, you're using 2x2 coarse pixels. You're interpolating all your stuff as center. You have a tiny, sub-pixel-sized geometry which covers part of one fine pixel of that coarse pixel. Because one fine pixel is covered, we invoke the pixel shader-- remember, coverage is at full resolution. Because we interpolate as center, we interpolate at a location which doesn't overlap the actual geometry. In many situations, this is completely fine- textures can be sampled from any location across a coarse pixel and yield something good. However, if you have a situation involving very precise relationships between coverage location and texture coordinate location, you may want to consider using centroid interpolation instead, <ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1574:modified:81 -->except that [conservative rasterization](rasterization.md#conservative-vrs) treats centroid as center.<!-- d3d12-review-inline:end:pixel-shaders:destination:1574:modified:81 --></ins>

<a id="vrs-centroid"></a>

#### Centroid
<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1579:modified:82 -->With MSAA, each fine pixel in a coarse pixel retains the target's full sample count. Except with [conservative rasterization](rasterization.md#conservative-vrs), centroid evaluation considers all of these samples and selects the first covered sample in increasing sample index order after applying [`SampleMask`](output-merger.md#sample-mask).<!-- d3d12-review-inline:end:pixel-shaders:destination:1579:modified:82 --></ins>

There is an ordering of sample indices within a coarse pixel. It's the same as the ordering of sample indices in the coverage mask. See <ins><!-- d3d12-review-inline:begin:pixel-shaders:V-grid-interpolation:26:modified:source-fac2999242ee988b-0-0 -->[packed coverage order](#vrs-sv_coverage)<!-- d3d12-review-inline:end:pixel-shaders:V-grid-interpolation:26:modified:source-fac2999242ee988b-0-0 --></ins>.

<a id="vrs-sample"></a>

#### Sample-based execution

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination-recheck:0:modified:sample-mask -->A shader can request [sample-frequency execution](#pixel-quads) even when the application requests a coarse rate. The shader then runs per covered fine pixel sample. For example, a fine pixel with all *N* samples covered after applying `SampleMask` has *N* sample invocations before [early culling](#execution-control).<!-- d3d12-review-inline:end:pixel-shaders:destination-recheck:0:modified:sample-mask --></ins>

<a id="vrs-snapped"></a>

#### EvaluateAttributeSnapped
Pull-model intrinsics are not compatible with coarse pixel shading on Tier 1. If there is an attempt to use pull-model intrinsics with coarse pixel shading on Tier 1, then coarse pixel shading is automatically disabled.

The intrinsic EvaluateAttributeSnapped is allowed to be used with coarse pixel shading on Tier 2. <ins><!-- d3d12-review-inline:begin:pixel-shaders:vrs-snapped:0:modified:delta-framing -->Its syntax is:<!-- d3d12-review-inline:end:pixel-shaders:vrs-snapped:0:modified:delta-framing --></ins>

```hlsl
numeric EvaluateAttributeSnapped(
    in numeric value,
    in int2 offset);
```

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1604:modified:83 -->For the four-bit offsets used without coarse shading, see [fine pixel fixed-point offsets](#pull-offsets).<!-- d3d12-review-inline:end:pixel-shaders:destination:1604:modified:83 --></ins>

When used with coarse pixel shading, EvaluateAttributeSnapped’s offset parameter is capable of specifying a wider range of locations. The offset parameter selects a 16x16 grid for each fine pixel, and there are multiple fine pixels. The expressible range and consequent number of bits used depends on the coarse pixel size. The top and left edges of the coarse pixel are included, and the bottom and right edges are not.

The table below describes the interpretation of EvaluateAttributeSnapped’s offset parameter for each coarse pixel size.

##### EvaluateAttributeSnapped’s Offset Range

|Coarse pixel size  |Indexable range             |Representable range size  |Number of bits needed {x, y}  |Binary mask of usable bits          |
|------------------:|---------------------------:|-------------------------:|-----------------------------:|-----------------------------------:|
|1x1 (fine)         |{\[-8, 7\], \[-8, 7\]}      |{16, 16}                  |{4, 4}                        |{000000000000xxxx, 000000000000xxxx}|
|1x2                |{\[-8, 7\], \[-16, 15\]}    |{16, 32}                  |{4, 5}                        |{000000000000xxxx, 00000000000xxxxx}|
|2x1                |{\[-16, 15\], \[-8, 7\]}    |{32, 16}                  |{5, 4}                        |{00000000000xxxxx, 000000000000xxxx}|
|2x2                |{\[-16, 15\], \[-16, 15\]}  |{32, 32}                  |{5, 5}                        |{00000000000xxxxx, 00000000000xxxxx}|
|2x4                |{\[-16, 15\], \[-32, 31\]}  |{32, 64}                  |{5, 6}                        |{00000000000xxxxx, 0000000000xxxxxx}|
|4x2                |{\[-32, 31\], \[-16, 15\]}  |{64, 32}                  |{6, 5}                        |{0000000000xxxxxx, 00000000000xxxxx}|
|4x4                |{\[-32, 31\], \[-32, 31\]}  |{64, 64}                  |{6, 6}                        |{0000000000xxxxxx, 0000000000xxxxxx}|

The tables below are a guide for <ins><!-- d3d12-review-inline:begin:pixel-shaders:GRI11:4:modified:grammar -->conversion from fixed-point to decimal and fractional representation<!-- d3d12-review-inline:end:pixel-shaders:GRI11:4:modified:grammar --></ins>. The first usable bit in the binary mask is the sign bit, and the rest of the binary mask comprise the numerical portion.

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

In the same manner as with fine pixels, EvaluateAttributeSnapped’s grid of evaluate-able locations is centered at the coarse pixel center when using coarse pixel shading.

<a id="vrs-raster-order-views"></a>

### Discard, TIR and ROV interactions

#### Coarse discard
When the HLSL semantic *discard* is used with coarse pixel shading, coarse pixels are discarded.

<a id="vrs-tir"></a>

#### TIR (Target Independent Rasterization)
<ins><!-- d3d12-review-inline:begin:pixel-shaders:architecture:12:modified:tir-pattern -->[TIR](rasterization.md#target-independent)<!-- d3d12-review-inline:end:pixel-shaders:architecture:12:modified:tir-pattern --></ins> is not supported when subsampling is used.

#### Raster Order Views
ROV interlocks are specified as operating at fine pixel granularity. If shading is performed per sample then interlocks are operating at sample granularity.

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

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-set-rate-behavior:0:authored:migration-044220d0d83f7ff5-0 -->`RSSetShadingRate` sets the base shading rate and the two [combiners](#vrs-combiners) on the command list. See [shading rate command list state](command-list-state.md#shading-rate). [Predication](counters-queries-and-predication.md#predication-operation-matrix) does not suppress this state-setting command. The application may change the shading rate inside a render pass.<!-- d3d12-review-inline:end:pixel-shaders:N-set-rate-behavior:0:authored:migration-044220d0d83f7ff5-0 --></ins>

<a id="rssetshadingrate-validation"></a>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1879:modified:84 -->Validation diagnoses invalid rate and combiner values. See [Combining contributions](#vrs-combiners) for the `SUM` capability requirement and diagnostic.<!-- d3d12-review-inline:end:pixel-shaders:destination:1879:modified:84 --></ins>

<a id="rssetshadingrate-parameters"></a>

#### Parameters

[`baseShadingRate`](#vrs-encodings)

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1885:modified:85 -->The application must specify a supported shading rate for the command list.<!-- d3d12-review-inline:end:pixel-shaders:destination:1885:modified:85 --></ins>

[`combiners`](#d3d12_shading_rate_combiner)

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1889:modified:86 -->Optional. If non-NULL, `combiners` must point to exactly two valid combiner values (`D3D12_RS_SET_SHADING_RATE_COMBINER_COUNT`). NULL sets both to `PASSTHROUGH` rather than retaining the previous pair. The [SUM capability](#vrs-combiners) is independent of `AdditionalShadingRatesSupported`.<!-- d3d12-review-inline:end:pixel-shaders:destination:1889:modified:86 --></ins>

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

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-set-image-behavior:0:authored:migration-e47729c2cb6dfe33-0 -->`RSSetShadingRateImage` sets the optional [screen-space shading rate image](#vrs-image) and requires VRS Tier 2. The [second combiner](#vrs-combiners) controls whether the image contributes. Its default value, `PASSTHROUGH`, ignores the image.<!-- d3d12-review-inline:end:pixel-shaders:N-set-image-behavior:0:authored:migration-e47729c2cb6dfe33-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pixel-shaders:N-set-image-behavior:1:authored:migration-b307a1f24bbc5586-0 -->[Predication](counters-queries-and-predication.md#predication-operation-matrix) does not suppress this state-setting command. The application may change the shading rate image inside a render pass. See [shading rate command list state](command-list-state.md#shading-rate) and [resource lifetime](execution.md#lifetime).<!-- d3d12-review-inline:end:pixel-shaders:N-set-image-behavior:1:authored:migration-b307a1f24bbc5586-0 --></ins>

<a id="rssetshadingrateimage-parameters"></a>

#### Parameters

[`shadingRateImage`](#vrs-image)

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1924:modified:87 -->If non-NULL, `shadingRateImage` must point to a resource that meets the image requirements. NULL contributes 1x1 everywhere.<!-- d3d12-review-inline:end:pixel-shaders:destination:1924:modified:87 --></ins>

#### Return values

Returns no value.

## Driver interfaces

<ins><!-- d3d12-review-inline:begin:pixel-shaders:PC-stage-creation-owner:0:authored:migration-e432e5f672c78327-0 -->See [Pixel shader driver creation](pipeline-state.md#driver-shader-objects) and [Device slots](pipeline-state.md#driver-object-slots).<!-- d3d12-review-inline:end:pixel-shaders:PC-stage-creation-owner:0:authored:migration-e432e5f672c78327-0 --></ins>

<a id="driver-hardware"></a>
<a id="driver-and-hardware-contract"></a>

### Variable rate shading driver state

<a id="driver-vrs-state"></a>

#### Shading rate and image binding

<ins><!-- d3d12-review-inline:begin:pixel-shaders:latest-table:0:modified:vrs -->In `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114`, shading rate selection participates in [runtime bypass](execution.md#work-command-handles). Shading rate image binding uses driver handles.<!-- d3d12-review-inline:end:pixel-shaders:latest-table:0:modified:vrs --></ins>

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

<ins><!-- d3d12-review-inline:begin:pixel-shaders:destination:1993:modified:88 -->[in, optional]<!-- d3d12-review-inline:end:pixel-shaders:destination:1993:modified:88 --></ins> <ins><!-- d3d12-review-inline:begin:pixel-shaders:VR-rate-values:1:authored:migration-058c926e0b0d3910-0 -->If `Combiners` is non-null, the driver must capture both values during the call. A null pointer selects two `PASSTHROUGH` values.<!-- d3d12-review-inline:end:pixel-shaders:VR-rate-values:1:authored:migration-058c926e0b0d3910-0 --></ins>

<a id="ddi-image"></a>

#### PFND3D12DDI_RS_SET_SHADING_RATE_IMAGE_0062

<a id="parameters-3"></a>

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RS_SET_SHADING_RATE_IMAGE_0062 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HRESOURCE hShadingRateImage);
```
