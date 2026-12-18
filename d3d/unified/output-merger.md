<a id="output-merger"></a>

# Output merger

The output merger tests covered samples against stored depth and stencil values and updates the bound depth/stencil and color attachments. It can combine pixel shader outputs with existing render target values by blending or by applying a logic operation.

Unlike pixel shaders, which can have multiple invocations running in parallel for the same pixel from different triangles or draws, the output merger is ordered according to [output ordering](#output-ordering), hence this stage is not simply an extension of pixel shader execution but a separate stage of the pipeline.

<a id="configuration"></a>

## Configuration and availability

The graphics PSO selects the [blend](pipeline-state.md#blend-state) and [depth/stencil](pipeline-state.md#depth-stencil) state. [OMSetRenderTargets](#omsetrendertargets) or [BeginRenderPass](#beginrenderpass) binds the attachments. [OMSetBlendFactor](#omsetblendfactor), [OMSetStencilRef](#omsetstencilref), [OMSetFrontAndBackStencilRef](#omsetfrontandbackstencilref) and [OMSetDepthBounds](#omsetdepthbounds) set the dynamic values.

| Feature | Capability | Interface or operation |
|---|---|---|
| Logic operations | `D3D12_FEATURE_DATA_D3D12_OPTIONS::OutputMergerLogicOp` | — |
| Shader stencil reference | `D3D12_FEATURE_DATA_D3D12_OPTIONS::PSSpecifiedStencilRefSupported` | [shader interface](pixel-shaders.md#stencil-reference) |
| Depth bounds test | `D3D12_FEATURE_DATA_D3D12_OPTIONS2::DepthBoundsTestSupported` | `D3D12_DEPTH_STENCIL_DESC1` or `D3D12_DEPTH_STENCIL_DESC2` |
| Scalar alpha blend factors | `D3D12_FEATURE_DATA_D3D12_OPTIONS13::AlphaBlendFactorSupported` | — |
| Independent front/back stencil references and masks | `D3D12_FEATURE_DATA_D3D12_OPTIONS14::IndependentFrontAndBackStencilRefMaskSupported` | `ID3D12GraphicsCommandList8::OMSetFrontAndBackStencilRef` and `D3D12_DEPTH_STENCIL_DESC2` |
| Render passes | `D3D12_FEATURE_DATA_D3D12_OPTIONS18::RenderPassesValid` | [tiers and driver handling](#render-pass-support) |
| Mismatching attachment dimensions | `D3D12_FEATURE_DATA_D3D12_OPTIONS19::MismatchingOutputDimensionsSupported` | — |
| Multisampling with no attachments | `D3D12_FEATURE_DATA_D3D12_OPTIONS19::SupportedSampleCountsWithNoOutputs` | [sample configuration](pipeline-state.md#no-output-samples) and [rasterization](rasterization.md#no-output-samples) without attachments |
| Output formats and multisampling | Per-format `D3D12_FEATURE_FORMAT_SUPPORT` and `D3D12_FEATURE_MULTISAMPLE_QUALITY_LEVELS` | [format capabilities](formats.md#support) |

<a id="depth-stencil"></a>

## Depth and stencil tests and updates

<ins><!-- d3d12-review-inline:begin:output-merger:tests:0:authored:inputs -->For each covered sample, the depth test compares the incoming depth with the depth stored at that sample. The stencil test compares a reference value with the stored stencil value. A read mask selects which bits participate in the stencil comparison.<!-- d3d12-review-inline:end:output-merger:tests:0:authored:inputs --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:tests:1:authored:updates -->If either test fails, the output merger leaves the sample’s depth and render target values unchanged. The test results also select the [stencil operation](#stencil), which can update the stencil value even when a test fails. See [early and late depth/stencil testing](pixel-shaders.md#execution-control) for the timing of these updates relative to pixel shader execution.<!-- d3d12-review-inline:end:output-merger:tests:1:authored:updates --></ins>

<a id="depth-stencil-enable"></a>

### Enable controls

<ins><!-- d3d12-review-inline:begin:output-merger:A17-9:0 -->DepthEnable and StencilEnable are overall enable/disable controls for the depth and stencil processing
portions of the output merger.  When DepthEnable is false, depth test and depth buffer write are not performed, regardless
of any other settings.  When StencilEnable is false, the stencil test and stencil buffer write are not performed,
regardless of any other settings.  When DepthEnable is false but StencilEnable is true, the depth test always
passes when incorporated into the stencil operation.<!-- d3d12-review-inline:end:output-merger:A17-9:0 --></ins>

Note that DepthEnable is limited in scope to the output merger area - in particular it does not affect functionality
<ins><!-- d3d12-review-inline:begin:output-merger:A17-9:1:modified:GRI01 -->such as clipping or depth bias that occurs prior to input to the pixel shader.<!-- d3d12-review-inline:end:output-merger:A17-9:1:modified:GRI01 --></ins>

<a id="comparison-functions"></a>

### Comparison functions

<ins><!-- d3d12-review-inline:begin:output-merger:N-comparison-scope:0:authored:migration-af49997649095f8f-0 -->`DepthFunc` and `StencilFunc` each select a [`D3D12_COMPARISON_FUNC`](pipeline-state.md#d3d12-comparison-func). For `DepthFunc`, the source is the [converted incoming depth](#depth-comparison) and the destination is the stored depth. For `StencilFunc`, the source is the masked reference and the destination is the masked stored stencil value.<!-- d3d12-review-inline:end:output-merger:N-comparison-scope:0:authored:migration-af49997649095f8f-0 --></ins>

| Constant | Behavior |
| --- | --- |
| `D3D12_COMPARISON_FUNC_NEVER` | Never pass the comparison. |
| `D3D12_COMPARISON_FUNC_LESS` | If the source data is less than the destination data, the comparison passes. |
| `D3D12_COMPARISON_FUNC_EQUAL` | If the source data is equal to the destination data, the comparison passes. |
| `D3D12_COMPARISON_FUNC_LESS_EQUAL` | If the source data is less than or equal to the destination data, the comparison passes. |
| `D3D12_COMPARISON_FUNC_GREATER` | If the source data is greater than the destination data, the comparison passes. |
| `D3D12_COMPARISON_FUNC_NOT_EQUAL` | If the source data is not equal to the destination data, the comparison passes. |
| `D3D12_COMPARISON_FUNC_GREATER_EQUAL` | If the source data is greater than or equal to the destination data, the comparison passes. |
| `D3D12_COMPARISON_FUNC_ALWAYS` | Always pass the comparison. |

<a id="depth-clamp"></a>

### Depth clamp

<ins><!-- d3d12-review-inline:begin:output-merger:A17-10:0 -->Depth values that reach the Output Merger, whether coming from interpolation or from Pixel Shader output (replacing the interpolated z),
are always clamped: `z = min(max(Viewport.MinDepth,Viewport.MaxDepth), max(min(Viewport.MinDepth,Viewport.MaxDepth),z))` following the [Floating Point Rules](numeric-and-data-rules.md#numeric-3-1) for
min/max.  The MinDepth and MaxDepth values are defined by the [Viewport](rasterization.md#viewport-transform).<!-- d3d12-review-inline:end:output-merger:A17-10:0 --></ins>

<a id="depth-comparison"></a>

### Depth comparison

When the DepthEnable state is true and a Depth Buffer is bound at the Output Merger, the [clamped](#depth-clamp) z value
gets converted to the format/precision of the Depth Buffer (nop if the Depth Buffer format is float32), and is then compared using
DepthFunc against the corresponding Depth Buffer value.  The conversion of z to Depth Buffer precision uses round to nearest (+0.5 and truncate).
If no Depth Buffer is bound, the depth test always passes.

<ins><!-- d3d12-review-inline:begin:output-merger:N-mask-types:0:authored:migration-deaf0d8ab848d53e-0-depth -->The output merger writes the converted depth to the sample only if depth testing is enabled, the sample passes the applicable tests, [`DepthWriteMask`](pipeline-state.md#d3d12-depth-write-mask) is `D3D12_DEPTH_WRITE_MASK_ALL` and the [depth aspect is writable](#read-only-depth-stencil).<!-- d3d12-review-inline:end:output-merger:N-mask-types:0:authored:migration-deaf0d8ab848d53e-0-depth --></ins>

<a id="stencil"></a>

### Stencil

<ins><!-- d3d12-review-inline:begin:output-merger:A17-12:0:modified:migration-749ff10eff71c0af-0 -->When `StencilEnable` is true and the bound depth/stencil buffer has a stencil component, the output merger uses the stencil state for the [selected face](rasterization.md#front-face). If the buffer has no stencil component or no buffer is bound, the stencil test always passes.<!-- d3d12-review-inline:end:output-merger:A17-12:0:modified:migration-749ff10eff71c0af-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-stencil-face:0:authored:migration-397ef36a143632a2-0 -->Stencil storage is eight bits in the supported depth/stencil formats. The selected reference is the face's dynamic reference, except where the [pixel shader stencil reference interface](pixel-shaders.md#stencil-reference) replaces it. The shader-supplied reference is used for both the test and `REPLACE`. `StencilWriteMask` applies to the resulting store. [Forced-early tests](pixel-shaders.md#early-depth-stencil) use the early interface instead of late depth/stencil exports.<!-- d3d12-review-inline:end:output-merger:N-stencil-face:0:authored:migration-397ef36a143632a2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:P-stencil-test:0:modified:source-7b00c94118896964-0-0 -->For each covered sample, the output merger compares the stencil reference with the stored stencil value as follows:<!-- d3d12-review-inline:end:output-merger:P-stencil-test:0:modified:source-7b00c94118896964-0-0 --></ins>

1. Perform a bitwise AND operation of the stencil reference value with the stencil mask.
2. Perform a bitwise AND operation of the stencil buffer value for the current pixel with the stencil mask.
3. Compare the result of step 1 to the result of step 2, using the comparison function.

```
(StencilRef & StencilMask) CompFunc (StencilBufferValue & StencilMask)
```

<ins><!-- d3d12-review-inline:begin:output-merger:N-stencil-names:0:authored:migration-9be2f6cc16815a19-0 -->In this algorithm, `StencilMask` means the applicable `StencilReadMask`, `StencilBufferValue` is the stored eight-bit stencil value, and `CompFunc` is `StencilFunc`. The reference participates in the test through its stencil bits; increment/decrement/invert operate on the stored value, not the read-masked value.<!-- d3d12-review-inline:end:output-merger:N-stencil-names:0:authored:migration-9be2f6cc16815a19-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:authored:stencil-selection -->The test results select one of three [`D3D12_STENCIL_OP`](pipeline-state.md#d3d12-stencil-op) fields for the sample:<!-- d3d12-review-inline:end:output-merger:destination:0:authored:stencil-selection --></ins>

<!-- d3d12-review-alert:begin:output-merger:destination:0:modified:stencil-outcomes -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Test result | Operation |
> | --- | --- |
> | Stencil fails | `StencilFailOp` |
> | Stencil passes and depth fails | `StencilDepthFailOp` |
> | Both pass | `StencilPassOp` |

<!-- d3d12-review-alert:end:output-merger:destination:0:modified:stencil-outcomes -->

| Constant | Behavior |
| --- | --- |
| `D3D12_STENCIL_OP_KEEP` | Keep the existing stencil data. |
| `D3D12_STENCIL_OP_ZERO` | Set the stencil data to 0. |
| `D3D12_STENCIL_OP_REPLACE` | Set the stencil data to <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:replace-ref -->the [selected reference value](#stencil), including any pixel shader replacement<!-- d3d12-review-inline:end:output-merger:destination:0:modified:replace-ref --></ins>. |
| `D3D12_STENCIL_OP_INCR_SAT` | Increment the stencil value by 1, and clamp the result. |
| `D3D12_STENCIL_OP_DECR_SAT` | Decrement the stencil value by 1, and clamp the result. |
| `D3D12_STENCIL_OP_INVERT` | Invert the stencil data. |
| `D3D12_STENCIL_OP_INCR` | Increment the stencil value by 1, and wrap the result if necessary. |
| `D3D12_STENCIL_OP_DECR` | Decrement the stencil value by 1, and wrap the result if necessary. |

```
NewStencilBufferValue = (StencilBufferValue & ~StencilWriteMask) |
                        (StencilWriteMask & StencilOp(StencilBufferValue))
```

<ins><!-- d3d12-review-inline:begin:output-merger:N-stencil-write-scope:0:authored:migration-01775c245025dde6-0 -->`StencilOp` in the write equation is the selected fail/depth-fail/pass operation. The result is merged with the previous stored value using `StencilWriteMask`; bits disabled by this mask retain their previous values. Saturating increment/decrement clamp at 255/0, and wrapping increment/decrement wrap modulo 256. Stencil read-only view flags suppress the write independently of the selected operation and write mask.<!-- d3d12-review-inline:end:output-merger:N-stencil-write-scope:0:authored:migration-01775c245025dde6-0 --></ins>

<a id="independent-stencil"></a>

### Independent front/back references and masks

<ins><!-- d3d12-review-inline:begin:output-merger:N-depth-stencil-state:0:authored:migration-39a60140336a6569-0 -->`D3D12_DEPTH_STENCIL_DESC` and `D3D12_DEPTH_STENCIL_DESC1` specify one `StencilReadMask` and one `StencilWriteMask` for both faces. [OMSetStencilRef](#omsetstencilref) sets one reference value for both faces.<!-- d3d12-review-inline:end:output-merger:N-depth-stencil-state:0:authored:migration-39a60140336a6569-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-independent-gate:0:authored:migration-4cd31907470304f5-0 -->Independent references and masks require `IndependentFrontAndBackStencilRefMaskSupported`.<!-- d3d12-review-inline:end:output-merger:N-independent-gate:0:authored:migration-4cd31907470304f5-0 --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:V-independent-definition:0:modified:migration-80a032971d770d67-0 -->`D3D12_DEPTH_STENCIL_DESC2` specifies the read and write masks for each face in its `D3D12_DEPTH_STENCILOP_DESC1`. [OMSetFrontAndBackStencilRef](#omsetfrontandbackstencilref) sets the two [stencil references](command-list-state.md#stencil-references) independently.<!-- d3d12-review-inline:end:output-merger:V-independent-definition:0:modified:migration-80a032971d770d67-0 --></ins>

<a id="depth-bounds"></a>

### Depth bounds testing

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:depth-bounds -->The depth bounds test passes a sample if the depth already stored for that sample lies within the specified range, including both endpoints. Unlike the [depth comparison](#depth-comparison), this test uses neither the interpolated depth nor a depth output from the pixel shader.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:depth-bounds --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:D-depth-bounds:1 -->The PSO selects `DepthBoundsTestEnable`. [OMSetDepthBounds](#omsetdepthbounds) sets the minimum and maximum floating-point [depth bounds](command-list-state.md#depth-bounds). The runtime will not clamp or validate the input, but
implementations may clamp to the range \[0,1\] if necessary. NaNs must
be treated as 0. If the range is inverted (i.e. min > max), then
implementations must treat the Depth Bounds Test as always failing.<!-- d3d12-review-inline:end:output-merger:D-depth-bounds:1 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:bounds-effects -->A sample that fails the depth bounds test cannot update a render target or the depth/stencil buffer. The test uses the stored depth before any writes by the current invocation.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:bounds-effects --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:authored:bounds-side-effects -->With [forced early depth/stencil testing](pixel-shaders.md#early-depth-stencil), the implementation performs the depth bounds test, depth/stencil tests and depth/stencil updates before pixel shader execution. If no samples survive, the pixel shader produces no observable side effects. When early testing is not forced, the implementation must preserve the effects of executing the pixel shader before testing, including UAV writes.<!-- d3d12-review-inline:end:output-merger:destination:0:authored:bounds-side-effects --></ins>

When a depth buffer is not bound (e.g. <ins><!-- d3d12-review-inline:begin:output-merger:D-depth-bounds:3:modified:source-7bd957c8fb32e6cd-0-0 -->with [target-independent rasterization](rasterization.md#target-independent)<!-- d3d12-review-inline:end:output-merger:D-depth-bounds:3:modified:source-7bd957c8fb32e6cd-0-0 --></ins>), the Depth
Bounds Test must always pass. This is consistent with the behavior of
the Depth Test in this configuration.

<ins><!-- d3d12-review-inline:begin:output-merger:N-depth-bounds-queries:0:authored:migration-8b7dc5375f3d3e82-0 -->Samples that fail the depth bounds test do not contribute to [occlusion or binary occlusion](counters-queries-and-predication.md#occlusion). [PSInvocations](counters-queries-and-predication.md#pipeline-statistics-psinvocations) counts shader invocations rather than passing samples.<!-- d3d12-review-inline:end:output-merger:N-depth-bounds-queries:0:authored:migration-8b7dc5375f3d3e82-0 --></ins>

<a id="read-only-depth-stencil"></a>

### Read-only depth/stencil views

<a id="read-only-view-controls"></a>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:read-only -->The application can make depth and stencil read-only independently with [depth/stencil view (DSV) flags](binding.md#dsv-types).<!-- d3d12-review-inline:end:output-merger:destination:0:modified:read-only --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:A17-13:1 -->A shader resource view (SRV) can read a depth or stencil aspect while the output merger binds the same aspect read-only. The DSV flags identify which aspects are safe to read even when the application changes PSO state between draws.<!-- d3d12-review-inline:end:output-merger:A17-13:1 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:write-gates -->The output merger must suppress writes to an aspect marked read-only, regardless of the PSO settings. `D3D12_DSV_FLAG_READ_ONLY_DEPTH` suppresses depth writes. `D3D12_DSV_FLAG_READ_ONLY_STENCIL` suppresses stencil writes even when the selected operation and write mask would change the stored value.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:write-gates --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-read-only-resources:0:authored:migration-ebc53ddf27b304c3-0 -->A zero PSO write mask alone does not permit simultaneous shader resource and depth/stencil binding. See [view compatibility](formats.md#depth-stencil-views), [legacy resource states](synchronization.md#legacy-resource-states), [barrier access](synchronization.md#barrier-access) and [read-only depth/stencil render passes](#read-only-depth-stencil-pass).<!-- d3d12-review-inline:end:output-merger:N-read-only-resources:0:authored:migration-ebc53ddf27b304c3-0 --></ins>

<a id="blending"></a>

## Color blending and logic operations

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:authored:blend-inputs -->For each covered sample, the output merger takes the pixel shader output as the source (`S`) and the current render target value as the destination (`D`). Blending combines these values arithmetically. A [logic operation](#logic-operations) combines their bits instead. If neither is enabled, the source supplies the result. The [write mask](#write-masks) selects which components the output merger stores.<!-- d3d12-review-inline:end:output-merger:destination:0:authored:blend-inputs --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-blend-equations:0:authored:migration-ae8a97747f7cea15-0 -->The [render target blend description](pipeline-state.md#d3d12-render-target-blend-desc) selects `BlendOp` for RGB and `BlendOpAlpha` for alpha. `SrcBlend` and `DestBlend` select the RGB factors. `SrcBlendAlpha` and `DestBlendAlpha` select the alpha factors.<!-- d3d12-review-inline:end:output-merger:N-blend-equations:0:authored:migration-ae8a97747f7cea15-0 --></ins>

<!-- d3d12-review-alert:begin:output-merger:destination:0:modified:blend-ops -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | [Blend operation](pipeline-state.md#d3d12-blend-op) | Result per component |
> | --- | --- |
> | `D3D12_BLEND_OP_ADD` | `S * SrcFactor + D * DestFactor` |
> | `D3D12_BLEND_OP_SUBTRACT` | `S * SrcFactor - D * DestFactor` |
> | `D3D12_BLEND_OP_REV_SUBTRACT` | `D * DestFactor - S * SrcFactor` |
> | `D3D12_BLEND_OP_MIN` | `min(S, D)` |
> | `D3D12_BLEND_OP_MAX` | `max(S, D)` |

<!-- d3d12-review-alert:end:output-merger:destination:0:modified:blend-ops -->

<a id="blend-factors"></a>

### Blend factors

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:authored:factor-key -->For addition and subtraction, `SrcFactor` and `DestFactor` are the corresponding components of the selected factors. `MIN` and `MAX` ignore the factors for the components to which they apply. See [blending precision](#blending-precision).<!-- d3d12-review-inline:end:output-merger:destination:0:authored:factor-key --></ins>

| Constant | Behavior |
| --- | --- |
| `D3D12_BLEND_ZERO` | The blend factor is (0, 0, 0, 0). No pre-blend operation. |
| `D3D12_BLEND_ONE` | The blend factor is (1, 1, 1, 1). No pre-blend operation. |
| `D3D12_BLEND_SRC_COLOR` | The blend factor is (Rₛ, Gₛ, Bₛ, Aₛ), that is color data (RGB) from a pixel shader. No pre-blend operation. |
| `D3D12_BLEND_INV_SRC_COLOR` | The blend factor is (1 - Rₛ, 1 - Gₛ, 1 - Bₛ, 1 - Aₛ), that is color data (RGB) from a pixel shader. The pre-blend operation inverts the data, generating 1 - RGB. |
| `D3D12_BLEND_SRC_ALPHA` | The blend factor is (Aₛ, Aₛ, Aₛ, Aₛ), that is alpha data (A) from a pixel shader. No pre-blend operation. |
| `D3D12_BLEND_INV_SRC_ALPHA` | The blend factor is ( 1 - Aₛ, 1 - Aₛ, 1 - Aₛ, 1 - Aₛ), that is alpha data (A) from a pixel shader. The pre-blend operation inverts the data, generating 1 - A. |
| `D3D12_BLEND_DEST_ALPHA` | The blend factor is (Ad Ad Ad Ad), that is alpha data from a render target. No pre-blend operation. |
| `D3D12_BLEND_INV_DEST_ALPHA` | The blend factor is (1 - Ad 1 - Ad 1 - Ad 1 - Ad), that is alpha data from a render target. The pre-blend operation inverts the data, generating 1 - A. |
| `D3D12_BLEND_DEST_COLOR` | The blend factor is (Rd, Gd, Bd, Ad), that is color data from a render target. No pre-blend operation. |
| `D3D12_BLEND_INV_DEST_COLOR` | The blend factor is (1 - Rd, 1 - Gd, 1 - Bd, 1 - Ad), that is color data from a render target. The pre-blend operation inverts the data, generating 1 - RGB. |
| `D3D12_BLEND_SRC_ALPHA_SAT` | <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:src-alpha-sat -->The blend factor is (f, f, f, 1), where f = min(Aₛ, 1 - Ad).<!-- d3d12-review-inline:end:output-merger:destination:0:modified:src-alpha-sat --></ins> |
| `D3D12_BLEND_BLEND_FACTOR` | The blend factor is the blend factor set with [ID3D12GraphicsCommandList::OMSetBlendFactor](#omsetblendfactor). No pre-blend operation. |
| `D3D12_BLEND_INV_BLEND_FACTOR` | The blend factor is the blend factor set with [ID3D12GraphicsCommandList::OMSetBlendFactor](#omsetblendfactor). The pre-blend operation inverts the blend factor, generating 1 - blend\_factor. |
| `D3D12_BLEND_SRC1_COLOR` | <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:src1_color -->The blend factor is color data from pixel shader output o1.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:src1_color --></ins> There is no pre-blend operation. This blend factor supports dual-source color blending. |
| `D3D12_BLEND_INV_SRC1_COLOR` | <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:inv_src1_color -->The blend factor is color data from pixel shader output o1.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:inv_src1_color --></ins> The pre-blend operation inverts the data, generating 1 - RGB. This blend factor supports dual-source color blending. |
| `D3D12_BLEND_SRC1_ALPHA` | <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:src1_alpha -->The blend factor is alpha data from pixel shader output o1.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:src1_alpha --></ins> There is no pre-blend operation. This blend factor supports dual-source color blending. |
| `D3D12_BLEND_INV_SRC1_ALPHA` | <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:inv_src1_alpha -->The blend factor is alpha data from pixel shader output o1.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:inv_src1_alpha --></ins> The pre-blend operation inverts the data, generating 1 - A. This blend factor supports dual-source color blending. |
| `D3D12_BLEND_ALPHA_FACTOR` | The blend factor is (A, A, A, A), where the constant, A, is taken from the blend factor set with [OMSetBlendFactor](#omsetblendfactor). |
| `D3D12_BLEND_INV_ALPHA_FACTOR` | The blend factor is (1 – A, 1 – A, 1 – A, 1 – A), where the constant, A, is taken from the blend factor set with [OMSetBlendFactor](#omsetblendfactor). |

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:scalar-alpha -->`D3D12_BLEND_ALPHA_FACTOR` and `D3D12_BLEND_INV_ALPHA_FACTOR` require [`AlphaBlendFactorSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options13) to be `TRUE`.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:scalar-alpha --></ins>

<a id="alpha-factors"></a>

### Alpha factor restrictions

<ins><!-- d3d12-review-inline:begin:output-merger:N-alpha-extra:0:authored:migration-7edbbd38f3ce7186-0 -->`SrcBlendAlpha` and `DestBlendAlpha` accept the following factors. Factors ending in `_COLOR` are not valid for alpha.<!-- d3d12-review-inline:end:output-merger:N-alpha-extra:0:authored:migration-7edbbd38f3ce7186-0 --></ins>

<!-- d3d12-review-context:begin:output-merger:A17-2:0:modified:challenge-om2 -->
```cpp

    D3D12_BLEND_ZERO
    D3D12_BLEND_ONE
    D3D12_BLEND_SRC_ALPHA
    D3D12_BLEND_INV_SRC_ALPHA
    D3D12_BLEND_DEST_ALPHA
    D3D12_BLEND_INV_DEST_ALPHA
    D3D12_BLEND_SRC_ALPHA_SAT
    D3D12_BLEND_BLEND_FACTOR
    D3D12_BLEND_INV_BLEND_FACTOR
    D3D12_BLEND_SRC1_ALPHA
    D3D12_BLEND_INV_SRC1_ALPHA
    D3D12_BLEND_ALPHA_FACTOR
    D3D12_BLEND_INV_ALPHA_FACTOR

```
<!-- d3d12-review-context:end:output-merger:A17-2:0:modified:challenge-om2 -->


<a id="independent-blending"></a>

### Multiple render targets

<ins><!-- d3d12-review-inline:begin:output-merger:feature-level-blend-availability:0:authored:profile-restructure -->All graphics feature levels support independent RGB and alpha blending and per-render-target write masks. Format-specific blending restrictions still apply.<!-- d3d12-review-inline:end:output-merger:feature-level-blend-availability:0:authored:profile-restructure --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-blend-config:0:authored:migration-540c39b1a494b73b-0 -->When `IndependentBlendEnable` is `FALSE`, the output merger uses `RenderTarget[0]` for every active render target. When it is `TRUE`, each render target uses its own blend description.<!-- d3d12-review-inline:end:output-merger:N-blend-config:0:authored:migration-540c39b1a494b73b-0 --></ins>

<a id="srgb-blending"></a>

### sRGB blending

The blender must be able to write in accordance with sRGB rules for formats which include _SRGB in the name,
for example: R8G8B8A8_UNORM_SRGB.

<ins><!-- d3d12-review-inline:begin:output-merger:N-srgb-owner:0:authored:migration-c05facc1d6b013b7-0 -->Color blending uses linear values, with conversion back to the sRGB render target representation on output. Alpha is not sRGB encoded. See [format modifiers](formats.md#modifiers).<!-- d3d12-review-inline:end:output-merger:N-srgb-owner:0:authored:migration-c05facc1d6b013b7-0 --></ins>

<a id="blending-precision"></a>

### Blending precision

<ins><!-- d3d12-review-inline:begin:output-merger:A17-5:0 -->All Output Merger math/blending operations with floating point RenderTarget(s) (regardless of format size)
must honor the [Floating Point Rules](numeric-and-data-rules.md#numeric-3-1), although
operations are considered to be "fused", and reordering is permitted, outside of application control.<!-- d3d12-review-inline:end:output-merger:A17-5:0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:blend-nan -->Blending arithmetic must propagate NaNs and signed zeros even for zero blend weights. `MIN` and `MAX` follow the [minimum and maximum](numeric-and-data-rules.md#fp32-minimum-maximum) selection rules. In particular, when only one operand is NaN, they select the other operand.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:blend-nan --></ins>

Values entering Blending Hardware, including the BlendFactor value, are always clamped to the range of the
RenderTarget before being used in the Blend.
Components not present in the format must be clamped to the minimum range of all the components that are present.
e.g. with the format R8G8_UNORM, the components B,A entering the blending hardware get clamped to the same range as R,G, which would be [0..1].

Note that this clamping must be done on a per-rendertarget basis,
so if one render target is a float type and another is UNORM type, the shader values and blend factor must be
float range for the float render target Blend, and clamped to 0..1 for the UNORM render target Blend.

<ins><!-- d3d12-review-inline:begin:output-merger:A17-5:4 -->An exception is float16, float11, float10 or R9G9B9E5 RenderTargets, where it is permitted
for implementations to not clamp data going into the blend.  So it is required that blend operations on these formats be
done with at least equal precision/range as the output format but an implementation can choose to perform blending with
precision/range (up to float32).<!-- d3d12-review-inline:end:output-merger:A17-5:4 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:A17-5:5 -->When a RenderTarget has a fixed point format, as stated above, implementations are required to clamp data going into
Blending to the RenderTarget format range, however blending operations may be performed at equal or more (e.g up to float32) precision/range than
the output format.  For SNORM data, intermediate operations such as (1-x) are performed without clamping [-1..1], though input to and output from blending are still clamped.<!-- d3d12-review-inline:end:output-merger:A17-5:5 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:A17-5:6 -->For fixed point formats with components having fewer than 8 bits (e.g. DXGI_FORMAT_B5G6R5_UNORM), the allowance above that blending operations may be performed
at equal or more precision than the output format applies even if blending is disabled.  That is, the hardware may or may not upconvert to some intermediate precision level,
say 8 bit, even if blending is off, before converting down to the final output format precision (say 5 bit).<!-- d3d12-review-inline:end:output-merger:A17-5:6 --></ins>

For all formats, there is a clamp to the RenderTarget range after blend, before writing values out to memory.

<a id="dual-source-blending"></a>

### Dual source blending

This feature enables Output Merger to use both the Pixel Shader
outputs o0 and o1 simultaneously as input sources to a blending operation
with the single RenderTarget at slot 0.

Additional options are available for the SrcBlend, DestBlend, SrcBlendAlpha or DestBlendAlpha
terms in the Blend equation.  The presence of any of the following choices in the Blend equation
means that Dual Source Color Blending is enabled:

```cpp

        D3D12_BLEND_SRC1_COLOR
        D3D12_BLEND_INV_SRC1_COLOR
        D3D12_BLEND_SRC1_ALPHA
        D3D12_BLEND_INV_SRC1_ALPHA

```

When Dual Source Color Blending is enabled, the Pixel Shader must have only
a single RenderTarget bound, at slot 0, and must output both o0 and o1.  Writing
to other outputs (o2, o3 etc.) produces undefined results for the corresponding RenderTargets, if bound
illegally. Writing oDepth is valid when performing Dual Source Color Blending.

The only valid blend ops with Dual Source Color Blending are: add, subtract and revsubtract.  Others are undefined.

The configured blend equation and the
[Output Write Mask](#write-masks) at slot 0 imply exactly which
components from Pixel Shader outputs o0 and o1 must be present. If expected output components are not present,
results are undefined. If extra components in o0 or o1 are output, they are ignored.

<ins><!-- d3d12-review-inline:begin:output-merger:A17-6:6 -->Examples:<!-- d3d12-review-inline:end:output-merger:A17-6:6 --></ins>

There are times when a Shader computes 2 results that are useful on a single pass,
    but needs to combine one into the destination with a multiply and the other in
    with an add.  This would look like:

```cpp

        SrcFactor = D3D12_BLEND_ONE;
        DestFactor = D3D12_BLEND_SRC1_COLOR;

```

Next is a Blend mode setup that takes PS output color o0 as src color,
     and uses PS output color o1 to blend with the destination color.
     i.e. o1 is used as per-color component blend factor.

```cpp

        SrcFactor = D3D12_BLEND_SRC1_COLOR;
        DestFactor = D3D12_BLEND_INV_SRC1_COLOR;

```

Example illustrating expected outputs from the Pixel Shader:

```cpp

    SrcFactor = D3D12_BLEND_SRC1_ALPHA;
    DestFactor = D3D12_BLEND_SRC_COLOR;
    OutputWriteMask[0] = .ra; // pseudocode for setting the mask at
                              // RenderTarget slot 0 to .ra

```

<ins><!-- d3d12-review-inline:begin:output-merger:A17-6:13 -->Together, these imply that the Pixel Shader is required to output at least o0.ra and o1.a.
Extra output components would be ignored, and fewer components would produce undefined results.<!-- d3d12-review-inline:end:output-merger:A17-6:13 --></ins>

<a id="logic-operations"></a>

### Logic operations

<ins><!-- d3d12-review-inline:begin:output-merger:N-logic-scope:0:authored:migration-8d5e498d3a334471-0 -->A logic operation applies the selected Boolean function to each pair of source and destination bits. It requires `OutputMergerLogicOp` support. Set `LogicOpEnable` to `TRUE` and both `IndependentBlendEnable` and `BlendEnable` to `FALSE`. All active render targets use `RenderTarget[0].LogicOp`.<!-- d3d12-review-inline:end:output-merger:N-logic-scope:0:authored:migration-8d5e498d3a334471-0 --></ins>

<a id="d3d12-logic-op"></a>

```cpp
typedef enum D3D12_LOGIC_OP
{
                                   // Operation: (s == PS output, d = RTV contents)
    D3D12_LOGIC_OP_CLEAR = 0,      // 0
    D3D12_LOGIC_OP_SET,            // 1
    D3D12_LOGIC_OP_COPY,           // s
    D3D12_LOGIC_OP_COPY_INVERTED,  // ~s
    D3D12_LOGIC_OP_NOOP,           // d
    D3D12_LOGIC_OP_INVERT,         // ~d
    D3D12_LOGIC_OP_AND,            // s & d
    D3D12_LOGIC_OP_NAND,           // ~(s & d)
    D3D12_LOGIC_OP_OR,             // s | d
    D3D12_LOGIC_OP_NOR,            // ~(s | d)
    D3D12_LOGIC_OP_XOR,            // s ^ d
    D3D12_LOGIC_OP_EQUIV,          // ~(s ^ d)
    D3D12_LOGIC_OP_AND_REVERSE,    // s & ~d
    D3D12_LOGIC_OP_AND_INVERTED,   // ~s & d
    D3D12_LOGIC_OP_OR_REVERSE,     // s | ~d
    D3D12_LOGIC_OP_OR_INVERTED,    // ~s | d
};
```

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:logic-uint -->An implementation that supports logic operations must support them for all renderable UINT formats. When logic operations are enabled, rendering is undefined if any bound render target has a non-UINT format.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:logic-uint --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:om-iteration1:0:modified:logic-bits -->For each component, hardware may take the low bits of the pixel shader output or clamp the unsigned value to the range of the output format. For example, for an 8-bit component, `0x100` becomes `0x00` by truncation or `0xff` by clamping. To guarantee consistent results, applications must zero the bits above the width of each output component.<!-- d3d12-review-inline:end:output-merger:om-iteration1:0:modified:logic-bits --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-logic-evidence:0:authored:migration-2a7b996f72d6e313-0 -->**Draft qualification — logic input narrowing:** The choice between retaining low bits and clamping has not been independently confirmed for every supported device.<!-- d3d12-review-inline:end:output-merger:N-logic-evidence:0:authored:migration-2a7b996f72d6e313-0 --></ins>

<a id="attachments"></a>

## Attachments and output masks

<a id="multiple-render-targets"></a>

### Attachment compatibility

<ins><!-- d3d12-review-inline:begin:output-merger:A17-14:0 -->The pixel shader can render to eight render target views (RTVs) simultaneously. Unless `MismatchingOutputDimensionsSupported` is `TRUE`, all render targets must be of the same resource type: buffer, 1D texture, 2D texture or 3D texture. Under that restriction, the bound views, including the depth/stencil view if present, must have matching dimensions and array or depth extents. Cube faces are 2D array slices. All bound render targets and the depth/stencil buffer must have the same sample count, even when their dimensions differ. Render targets may differ in format and bits per element.<!-- d3d12-review-inline:end:output-merger:A17-14:0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:om-iteration1:0:modified:slot-selection -->The application may bind any subset of the eight render target slots. It must not bind the same view to multiple slots simultaneously. It may bind multiple non-overlapping views of one resource.<!-- d3d12-review-inline:end:output-merger:om-iteration1:0:modified:slot-selection --></ins>

<a id="depth-with-mrt"></a>

<ins><!-- d3d12-review-inline:begin:output-merger:A17-16:0:modified:migration-06123a9c1acc4463-0 -->All active render targets use the same depth/stencil buffer, if one is bound.<!-- d3d12-review-inline:end:output-merger:A17-16:0:modified:migration-06123a9c1acc4463-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-mixed-gate:0:authored:migration-d7b35a8f87270b02-0 -->The [PSO formats and sample configuration](pipeline-state.md#compatibility) must be compatible with the bound views. For a render pass, only the [views bound for rasterization](#surfaces-that-beginrenderpass-binds-for-raster) participate in this check.<!-- d3d12-review-inline:end:output-merger:N-mixed-gate:0:authored:migration-d7b35a8f87270b02-0 --></ins>

<a id="mismatching-output-dimensions"></a>

### Mismatching output dimensions

<ins><!-- d3d12-review-inline:begin:output-merger:N-mixed-dimensions-link:0:authored:migration-f5c9ed4f759f030e-0 -->When `MismatchingOutputDimensionsSupported` is `TRUE`, the [mixed output dimension rules](rasterization.md#output-dimensions) replace the dimensional restrictions in [Attachment compatibility](#multiple-render-targets).<!-- d3d12-review-inline:end:output-merger:N-mixed-dimensions-link:0:authored:migration-f5c9ed4f759f030e-0 --></ins>

<a id="write-masks"></a>

### Output write masks

<ins><!-- d3d12-review-inline:begin:output-merger:A17-15:0 -->The [declared-output rule](pixel-shaders.md#output-writes) applies before the write masks: if an o# register has no components declared for output, the corresponding render target is not modified, regardless of write masks or blend modes.<!-- d3d12-review-inline:end:output-merger:A17-15:0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:A17-15:1 -->The Output Write Masks control on a per-RenderTarget, per-component level what data gets written
to the RenderTarget(s) (assuming all other conditions passed, such as depth/stencil, and the pixel
wasn't discarded).  For a register with declared output components, failure to provide sufficient data to the Output Merger for all of the
RenderTarget(s)/component(s) enabled with the write masks results in undefined values being
written out.  See [Output Writes](pixel-shaders.md#output-writes).<!-- d3d12-review-inline:end:output-merger:A17-15:1 --></ins>

Note that the Output Write Masks do not affect what data may get read from the RenderTarget(s)
in the process of performing Blend operations specified in the Output Merger, depending on the operation
specified.  The masks simply limit writes.

<ins><!-- d3d12-review-inline:begin:output-merger:N-mask-types:0:authored:migration-deaf0d8ab848d53e-0-color -->For a `DXGI_FORMAT_R9G9B9E5_SHAREDEXP` render target, the effective `RenderTargetWriteMask` must be `D3D12_COLOR_WRITE_ENABLE_ALL`. See [shared exponent format support](formats.md#shared-exponent-support) for render target and blending requirements.<!-- d3d12-review-inline:end:output-merger:N-mask-types:0:authored:migration-deaf0d8ab848d53e-0-color --></ins>

| Constant | Behavior |
| --- | --- |
| `D3D12_COLOR_WRITE_ENABLE_RED` | Allow data to be stored in the red component. |
| `D3D12_COLOR_WRITE_ENABLE_GREEN` | Allow data to be stored in the green component. |
| `D3D12_COLOR_WRITE_ENABLE_BLUE` | Allow data to be stored in the blue component. |
| `D3D12_COLOR_WRITE_ENABLE_ALPHA` | Allow data to be stored in the alpha component. |
| `D3D12_COLOR_WRITE_ENABLE_ALL` | Allow data to be stored in all components. |

<a id="sample-mask"></a>

### Sample mask

<ins><!-- d3d12-review-inline:begin:output-merger:A17-17:0:modified:migration-11d78e4d98f3f948-0 -->`SampleMask` is a 32-bit mask common to all render targets. For a supported output sample count `n` from 1 to 32, the low `n` bits select which covered samples can be updated. Bit 0 applies even for single-sample rendering. The mask applies to the output samples, not to the [forced rasterization pattern](rasterization.md#forced-pattern-behavior). With [UAV-only forced-count rasterization](rasterization.md#uav-only), the mask does not affect rasterization.<!-- d3d12-review-inline:end:output-merger:A17-17:0:modified:migration-11d78e4d98f3f948-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-sample-order:0:authored:migration-1eb43271511ac71c-0 -->`SampleMask` is graphics PSO state and has no dynamic command list setter. See [sample patterns](rasterization.md#sample-patterns) and [programmable sample positions](rasterization.md#programmable-samples). See [output coverage](pixel-shaders.md#output-coverage) and [early and late depth/stencil testing](pixel-shaders.md#execution-control). Forced-early depth/stencil updates occur before the pixel shader and are not undone by a later shader discard or coverage output.<!-- d3d12-review-inline:end:output-merger:N-sample-order:0:authored:migration-1eb43271511ac71c-0 --></ins>

<a id="alpha-to-coverage"></a>

### Alpha-to-coverage

The [blend state](pipeline-state.md#blend-state) field `AlphaToCoverageEnable` toggles whether the .a component of output register o0 from the Pixel Shader
is converted to an n-step coverage mask (given an n-sample RenderTarget).  This mask is ANDed with the
usual sample coverage for the pixel in the primitive (in addition to SampleMask) to determine which samples get updated in all the active
RenderTarget(s).

<ins><!-- d3d12-review-inline:begin:output-merger:feature-level-coverage-availability:0:authored:profile-restructure -->All graphics feature levels support alpha-to-coverage.<!-- d3d12-review-inline:end:output-merger:feature-level-coverage-availability:0:authored:profile-restructure --></ins>

If the Pixel Shader outputs [oMask (output coverage)](pixel-shaders.md#output-coverage), Alpha-to-Coverage is disabled.

<ins><!-- d3d12-review-inline:begin:output-merger:A17-18:2 -->Converting `o0.a` to coverage leaves the alpha value supplied to the blender at slot 0 unchanged. Alpha-to-coverage applies whether or not blending is enabled or the render target format supports blending.<!-- d3d12-review-inline:end:output-merger:A17-18:2 --></ins>

There is no precise specification of exactly how Pixel Shader o0.a (alpha) gets converted to a coverage mask by the hardware, except that alpha
of 0 (or less) must map to no coverage and alpha of 1 (or greater) must map to full coverage (before ANDing with actual primitive coverage).
As alpha goes from 0 to 1, the resulting coverages should generally increase monotonically, however hardware may or
may not perform area dithering to provide some better quantization of alpha values at the cost of spatial resolution and
noise. An alpha value of NaN results in a no coverage (zero) mask.

<ins><!-- d3d12-review-inline:begin:output-merger:A17-18:4 -->Alpha-to-coverage is traditionally used for screen-door transparency or defining detailed silhouettes
for otherwise opaque sprites.<!-- d3d12-review-inline:end:output-merger:A17-18:4 --></ins>

<a id="output-ordering"></a>

### Output ordering

<ins><!-- d3d12-review-inline:begin:output-merger:N-ordering:0:authored:migration-e01a1d9aa3832674-0 -->Output merger tests, blending/logic operations and attachment updates preserve the ordering of overlapping primitives established by [primitive retirement](vertex-processing.md#geometry-view-ordering) and [mesh rasterization order](amplification-and-mesh-shaders.md#rasterization-order). This is not a requirement that pixel shaders execute in primitive order. Ordinary UAV side effects do not obtain framebuffer ordering merely because they are issued by a pixel shader. See [rasterizer ordered views](pixel-shaders.md#rov-ordering).<!-- d3d12-review-inline:end:output-merger:N-ordering:0:authored:migration-e01a1d9aa3832674-0 --></ins>

<a id="clear-copy-resolve-interactions"></a>

### Clear, copy and resolve interactions

<ins><!-- d3d12-review-inline:begin:output-merger:N-transfer-boundary:0:authored:migration-dd63d44be0af5478-0 -->`ClearRenderTargetView` and `ClearDepthStencilView` are descriptor-addressed clear operations, not draws. They are not controlled by the currently bound PSO color/depth/stencil write masks, blend state or sample mask. Depth/stencil clear aspect selection comes from the clear flags. Scissor state does not replace the clear rectangles. Both clear methods are forbidden inside an active render pass. For clears inside a pass, see [beginning access clears](#d3d12_render_pass_beginning_access_clear) and [bound clears](resource-operations.md#bound-clears).<!-- d3d12-review-inline:end:output-merger:N-transfer-boundary:0:authored:migration-dd63d44be0af5478-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-transfer-boundary:3:authored:migration-bfc4e6973edbb84b-0 -->`ClearDepthStencilView` must not clear an aspect marked read-only in the descriptor passed to that call. In particular, `D3D12_CLEAR_FLAG_DEPTH` is invalid when that DSV has `D3D12_DSV_FLAG_READ_ONLY_DEPTH`, and `D3D12_CLEAR_FLAG_STENCIL` is invalid when it has `D3D12_DSV_FLAG_READ_ONLY_STENCIL`.<!-- d3d12-review-inline:end:output-merger:N-transfer-boundary:3:authored:migration-bfc4e6973edbb84b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-transfer-boundary:4:authored:migration-f858fd30914b8a42-0 -->The runtime cannot enforce this restriction. The debug layer must report an error for a violating clear.<!-- d3d12-review-inline:end:output-merger:N-transfer-boundary:4:authored:migration-f858fd30914b8a42-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-transfer-boundary:1:authored:migration-31d397078aaceb98-0 -->Copies/resolves address their own resources/subresources, not the currently bound RTV/DSV set. A read-only output view is not a resource-wide prohibition on a later write through another valid operation/view.<!-- d3d12-review-inline:end:output-merger:N-transfer-boundary:1:authored:migration-31d397078aaceb98-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-transfer-boundary:2:authored:migration-fbd7e6deec1b7c84-0 -->The programmed-pattern interactions are [render target clear](rasterization.md#sample-clear-rendertarget), [depth/stencil clear](rasterization.md#sample-clear-depthstencil), [render target draw](rasterization.md#sample-draw-using-rendertarget), [depth/stencil draw](rasterization.md#sample-draw-using-depthstencil), [color resolve](rasterization.md#sample-resolve-rendertarget), [depth/stencil resolve](rasterization.md#sample-resolve-depthstencil), [color copy](rasterization.md#sample-copy-rendertarget), [full depth/stencil copy](rasterization.md#sample-copy-depthstencil-full-subresource), [partial depth/stencil copy](rasterization.md#sample-copy-depthstencil-partial-subresource), and [depth state transitions](rasterization.md#sample-transitioning-out-of-depth_read-or-depth_write-state). Color clears, copies and resolves ignore programmed sample positions. See the linked depth/stencil operation rules for sample position matching and stencil-only exceptions.<!-- d3d12-review-inline:end:output-merger:N-transfer-boundary:2:authored:migration-fbd7e6deec1b7c84-0 --></ins>

<a id="output-apis"></a>

## Attachment binding and dynamic output APIs

<ins><!-- d3d12-review-inline:begin:output-merger:N-api-shared:0:authored:migration-e4474c39eea483cf-0 -->[OMSetRenderTargets](#omsetrendertargets) binds the output views. The other methods in this section set the blend factor, stencil references and depth bounds without changing those bindings.<!-- d3d12-review-inline:end:output-merger:N-api-shared:0:authored:migration-e4474c39eea483cf-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-api-shared:1:authored:migration-f0f2e0028ba9f483-0 -->For recording restrictions, see [command list types](execution.md#list-types-graphics), [render passes](#render-pass-operation-surface) and [command list errors](execution.md#close).<!-- d3d12-review-inline:end:output-merger:N-api-shared:1:authored:migration-f0f2e0028ba9f483-0 --></ins>

<a id="omsetrendertargets"></a>

### ID3D12GraphicsCommandList::OMSetRenderTargets

#### Declaration

```cpp
void OMSetRenderTargets(
    UINT NumRenderTargetDescriptors,
    const D3D12_CPU_DESCRIPTOR_HANDLE* pRenderTargetDescriptors,
    BOOL RTsSingleHandleToDescriptorRange,
    const D3D12_CPU_DESCRIPTOR_HANDLE* pDepthStencilDescriptor
    );
```

#### Behavior

Sets CPU descriptor handles for the render targets and depth stencil.

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetRenderTargets-contract:0:authored:migration-2e928df6dd9f872b-0 -->Descriptors are consumed when the call is recorded. The application can then reuse the CPU descriptor memory as described in [descriptor heaps](binding.md#descriptor-heaps). The [bound resources must outlive their GPU use](execution.md#lifetime). At rendering, the bound views must meet the [attachment compatibility rules](#attachments), including PSO and output format and multisample compatibility. The method cannot be called inside an active render pass.<!-- d3d12-review-inline:end:output-merger:API-OMSetRenderTargets-contract:0:authored:migration-2e928df6dd9f872b-0 --></ins>

#### Parameters

`NumRenderTargetDescriptors`

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetRenderTargets-parameters:2 -->The number of render target descriptors to bind. It must be between 0 and `D3D12_SIMULTANEOUS_RENDER_TARGET_COUNT`, inclusive.<!-- d3d12-review-inline:end:output-merger:API-OMSetRenderTargets-parameters:2 --></ins>

[`pRenderTargetDescriptors`](binding.md#d3d12-cpu-descriptor-handle)

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetRenderTargets-parameters:5 -->For a nonzero count, the caller must supply a pointer to one handle identifying a contiguous range of `NumRenderTargetDescriptors` descriptors if `RTsSingleHandleToDescriptorRange` is `TRUE`, or to an array of exactly `NumRenderTargetDescriptors` handles if it is `FALSE`. If the count is zero and this pointer is `NULL`, no render targets are bound.<!-- d3d12-review-inline:end:output-merger:API-OMSetRenderTargets-parameters:5 --></ins>

`RTsSingleHandleToDescriptorRange`

`TRUE` selects a contiguous descriptor range. For `NumRenderTargetDescriptors = 3`:
![Memory layout with parameter set to true](../images/output-merger/oms_true.png)

`FALSE` selects an array of handles, which may refer to different locations. For `NumRenderTargetDescriptors = 3`:
![Memory layout with parameter set to false](../images/output-merger/oms_false.png)

[`pDepthStencilDescriptor`](binding.md#d3d12-cpu-descriptor-handle)

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetRenderTargets-parameters:14 -->The handle of the depth/stencil view to bind. If this pointer is `NULL`, no depth/stencil view is bound.<!-- d3d12-review-inline:end:output-merger:API-OMSetRenderTargets-parameters:14 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetRenderTargets-return:0 -->None.<!-- d3d12-review-inline:end:output-merger:API-OMSetRenderTargets-return:0 --></ins>

<a id="omsetblendfactor"></a>

### ID3D12GraphicsCommandList::OMSetBlendFactor

#### Declaration

```cpp
void OMSetBlendFactor(
    const FLOAT BlendFactor[ 4 ]
    );
```

#### Behavior

Sets the blend factor that <ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetBlendFactor-behavior:0:modified:source-fad300daab799c9f-0-0 -->modulates<!-- d3d12-review-inline:end:output-merger:API-OMSetBlendFactor-behavior:0:modified:source-fad300daab799c9f-0-0 --></ins> values for a pixel shader, render target, or both.

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetBlendFactor-remarks:0:modified:GRI02 -->The blending stage uses the stored factor when the PSO selects [D3D12_BLEND_BLEND_FACTOR](pipeline-state.md#d3d12-blend), `D3D12_BLEND_INV_BLEND_FACTOR`, `D3D12_BLEND_ALPHA_FACTOR` or `D3D12_BLEND_INV_ALPHA_FACTOR`. The runtime stores the factor even when the current PSO does not use it.<!-- d3d12-review-inline:end:output-merger:API-OMSetBlendFactor-remarks:0:modified:GRI02 --></ins>


<ins><!-- d3d12-review-inline:begin:output-merger:N-factor-alpha:0:authored:migration-c695f307ce305093-0 -->All targets share the constant but perform their own format range clamping as defined in [blending precision](#blending-precision). See [base graphics state](command-list-state.md#base-graphics).<!-- d3d12-review-inline:end:output-merger:N-factor-alpha:0:authored:migration-c695f307ce305093-0 --></ins>

#### Parameters

`BlendFactor`

<ins><!-- d3d12-review-inline:begin:output-merger:om-iteration1:0:modified:null-factor -->One value for each RGBA component. If the application passes `NULL`, the runtime uses or stores `{ 1, 1, 1, 1 }`.<!-- d3d12-review-inline:end:output-merger:om-iteration1:0:modified:null-factor --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetBlendFactor-return:0 -->None.<!-- d3d12-review-inline:end:output-merger:API-OMSetBlendFactor-return:0 --></ins>

<a id="omsetstencilref"></a>

### ID3D12GraphicsCommandList::OMSetStencilRef

#### Declaration

```cpp
void OMSetStencilRef(
    UINT StencilRef
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetStencilRef-contract:0:authored:migration-e07a55eba3e10037-0 -->Sets one reference for both front-facing and back-facing stencil operations. See [stencil testing](#stencil) and [Stencil references](command-list-state.md#stencil-references).<!-- d3d12-review-inline:end:output-merger:API-OMSetStencilRef-contract:0:authored:migration-e07a55eba3e10037-0 --></ins>

#### Parameters

`StencilRef`

<ins><!-- d3d12-review-inline:begin:output-merger:om-iteration1:0:modified:stencil-uses -->The reference value used for the stencil comparison and `REPLACE`, unless the pixel shader supplies the reference.<!-- d3d12-review-inline:end:output-merger:om-iteration1:0:modified:stencil-uses --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetStencilRef-return:0 -->None.<!-- d3d12-review-inline:end:output-merger:API-OMSetStencilRef-return:0 --></ins>

<a id="omsetfrontandbackstencilref"></a>

### ID3D12GraphicsCommandList8::OMSetFrontAndBackStencilRef

#### Declaration

```cpp
void OMSetFrontAndBackStencilRef(
    UINT FrontStencilRef,
    UINT BackStencilRef
);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetFrontAndBackStencilRef-contract:0:authored:migration-fc10be783c2ec63b-0 -->Sets the front-facing and back-facing stencil references independently. The device must report `IndependentFrontAndBackStencilRefMaskSupported` as `TRUE`. Only the stencil bits participate in the [test/update algorithm](#stencil). See [setting a common stencil reference](#omsetstencilref) and [Stencil references](command-list-state.md#stencil-references).<!-- d3d12-review-inline:end:output-merger:API-OMSetFrontAndBackStencilRef-contract:0:authored:migration-fc10be783c2ec63b-0 --></ins>

#### Parameters

`FrontStencilRef`

<ins><!-- d3d12-review-inline:begin:output-merger:API-front-back-parameters:2:authored:migration-bcc39043f6b12122-0 -->The reference value for front-facing stencil operations.<!-- d3d12-review-inline:end:output-merger:API-front-back-parameters:2:authored:migration-bcc39043f6b12122-0 --></ins>

`BackStencilRef`

<ins><!-- d3d12-review-inline:begin:output-merger:API-front-back-parameters:5:authored:migration-3db1662f90c01090-0 -->The reference value for back-facing stencil operations.<!-- d3d12-review-inline:end:output-merger:API-front-back-parameters:5:authored:migration-3db1662f90c01090-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetFrontAndBackStencilRef-return:0:authored:migration-b841a1bab3ea40db-0 -->None.<!-- d3d12-review-inline:end:output-merger:API-OMSetFrontAndBackStencilRef-return:0:authored:migration-b841a1bab3ea40db-0 --></ins>

<a id="omsetdepthbounds"></a>

### ID3D12GraphicsCommandList1::OMSetDepthBounds

#### Declaration

```cpp
void OMSetDepthBounds(
    FLOAT Min,
    FLOAT Max
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetDepthBounds-behavior:0:modified:source-97512d0893d6cc28-0-0 -->Sets the dynamic range used by the [depth bounds test](#depth-bounds) when the PSO enables it.<!-- d3d12-review-inline:end:output-merger:API-OMSetDepthBounds-behavior:0:modified:source-97512d0893d6cc28-0-0 --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetDepthBounds-contract:0:authored:migration-c233f70487d41ef9-0 -->The device must report `DepthBoundsTestSupported` as `TRUE`. See [depth bounds range](command-list-state.md#depth-bounds).<!-- d3d12-review-inline:end:output-merger:API-OMSetDepthBounds-contract:0:authored:migration-c233f70487d41ef9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:requirements-20261218:0:modified:inverted-bounds -->The debug layer issues a warning if `Min > Max`.<!-- d3d12-review-inline:end:output-merger:requirements-20261218:0:modified:inverted-bounds --></ins>

#### Parameters

`Min`

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetDepthBounds-parameters:2 -->Specifies the minimum depth bounds. NaN values silently convert to 0.<!-- d3d12-review-inline:end:output-merger:API-OMSetDepthBounds-parameters:2 --></ins>

`Max`

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetDepthBounds-parameters:5 -->Specifies the maximum depth bounds. NaN values silently convert to 0.<!-- d3d12-review-inline:end:output-merger:API-OMSetDepthBounds-parameters:5 --></ins>


#### Return values

<ins><!-- d3d12-review-inline:begin:output-merger:API-OMSetDepthBounds-return:0 -->None.<!-- d3d12-review-inline:end:output-merger:API-OMSetDepthBounds-return:0 --></ins>

<a id="render-passes"></a>

## Render passes

<ins><!-- d3d12-review-inline:begin:output-merger:N-pass-model:0:authored:migration-6751a9f273f97969-0 -->A render pass fixes the attachments for a sequence of graphics commands. For each render target and each depth/stencil aspect, the application declares a beginning access and an ending access. Beginning access determines how to use prior contents and which [surfaces are bound for rasterization](#surfaces-that-beginrenderpass-binds-for-raster). Ending access determines what happens to the results. The application remains responsible for [synchronizing dependent accesses](synchronization.md#render-pass-barriers).<!-- d3d12-review-inline:end:output-merger:N-pass-model:0:authored:migration-6751a9f273f97969-0 --></ins>

<a id="render-pass-support"></a>

### Availability and tiers

<a id="availability-tiers-and-driver-responsibilities"></a>


<ins><!-- d3d12-review-inline:begin:output-merger:R-support:0 -->Render passes require `CheckFeatureSupport` to report `RenderPassesValid = TRUE` in `D3D12_FEATURE_DATA_D3D12_OPTIONS18`.<!-- d3d12-review-inline:end:output-merger:R-support:0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:R-support:1 -->On older runtimes that do not recognize the query, `CheckFeatureSupport` fails. Using render passes on those runtimes is invalid and can result in undefined behavior.<!-- d3d12-review-inline:end:output-merger:R-support:1 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:R-support:2 -->`D3D12_FEATURE_DATA_D3D12_OPTIONS5::RenderPassesTier` separately describes driver acceleration versus runtime emulation.<!-- d3d12-review-inline:end:output-merger:R-support:2 --></ins>

There are three tiers of support:

- <ins><!-- d3d12-review-inline:begin:output-merger:R-support:4 -->`D3D12_RENDER_PASS_TIER_0` — The runtime emulates render passes when the driver does not implement the render pass DDI table or the device does not support the [minimum driver DDI version](#minimum-driver-ddi-version).<!-- d3d12-review-inline:end:output-merger:R-support:4 --></ins>

- `D3D12_RENDER_PASS_TIER_1` -- Render Passes implemented by
    the user-mode driver (UMD), render-target/depth-buffer writes may be accelerated. UAV writes *not* efficiently
    supported within the Render Pass.

- `D3D12_RENDER_PASS_TIER_2` -- Tier 1, plus that UAV writes
    (pursuant to the read-after-write prohibition) are likely to be
    efficiently supported (more efficient than issuing the same work
    without a Render Pass).


<a id="render-pass-recording"></a>

### Binding and recording

<ins><!-- d3d12-review-inline:begin:output-merger:R-recording:0:modified:source-12691f94a8616296-0-0 -->The application must specify at least one render target view or a depth/stencil view in [ID3D12GraphicsCommandList4::BeginRenderPass](#beginrenderpass). As with [OMSetRenderTargets](#omsetrendertargets), the runtime captures the CPU descriptors when recording the call.<!-- d3d12-review-inline:end:output-merger:R-recording:0:modified:source-12691f94a8616296-0-0 --></ins>

<a id="render-pass-validation"></a>

#### Pass boundaries and dependencies

<ins><!-- d3d12-review-inline:begin:output-merger:R-recording:6:modified:source-086d78e7d75996aa-0-0 -->A direct command list can contain multiple render passes. The application must pair each `BeginRenderPass` with an [EndRenderPass](#endrenderpass) in the same command list. Passes must not nest. To continue a logical pass across command lists, use [suspend and resume](#suspend-and-resume).<!-- d3d12-review-inline:end:output-merger:R-recording:6:modified:source-086d78e7d75996aa-0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:requirements-20261218:0:modified:pass-boundaries -->The runtime checks the command list type and the pairing of `BeginRenderPass` and `EndRenderPass`. Closing a command list with an open pass causes [Close](execution.md#close) to return `E_FAIL`.<!-- d3d12-review-inline:end:output-merger:requirements-20261218:0:modified:pass-boundaries --></ins>


<ins><!-- d3d12-review-inline:begin:output-merger:R-recording:7:modified:source-06c6e696db258e12-0-0 -->Commands must not read data written within the same render pass until the pass ends. The only exceptions are implicit reads for depth testing and render target blending. For example, the application must not transition a bound render target from `RENDER_TARGET` to `SHADER_RESOURCE` to read its new contents. See [render pass barrier dependencies](synchronization.md#render-pass-barriers).<!-- d3d12-review-inline:end:output-merger:R-recording:7:modified:source-06c6e696db258e12-0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:authored:translated-predication -->When the runtime translates beginning clears or ending resolves into ordinary commands, [predication](counters-queries-and-predication.md#commands-that-execute-other-work) applies to those clears or resolves, not to bindings, barriers or pass boundaries.<!-- d3d12-review-inline:end:output-merger:destination:0:authored:translated-predication --></ins>

<a id="render-pass-operation-surface"></a>

#### Commands inside a render pass

<ins><!-- d3d12-review-inline:begin:output-merger:requirements-20261218:0:modified:admission -->The following restrictions apply while a render pass is open on a direct command list. A conditional command must meet the requirements in the last column. The runtime does not reject a “Recording-admitted” command solely because a pass is open. The command must still satisfy the pass dependencies.<!-- d3d12-review-inline:end:output-merger:requirements-20261218:0:modified:admission --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:R-recording:9:modified:nonexhaustive-intro -->The application must not issue commands marked “Forbidden”. For entries marked “Forbidden (recording error)”, the runtime records an error against the command list without calling the corresponding DDI. [Close](execution.md#close) returns the recorded error.<!-- d3d12-review-inline:end:output-merger:R-recording:9:modified:nonexhaustive-intro --></ins>

<!-- d3d12-review-alert:begin:output-merger:N-pass-operation-surface:2:authored:migration-9fef9d712bed4279-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Methods | During a render pass | Conditions |
> | --- | --- | --- |
> | [`DrawInstanced`](vertex-processing.md#drawinstanced), [`DrawIndexedInstanced`](vertex-processing.md#drawindexedinstanced), [`DispatchMesh`](amplification-and-mesh-shaders.md#dispatchmesh) | Conditional | The pipeline and outputs must be compatible with the pass bindings. |
> | [`ExecuteIndirect`](indirect-execution.md#executeindirect) | Conditional | Argument and count buffers must not consume writes from the pass. The [work type restrictions](#pass-indirect) apply. |
> | [`ExecuteBundle`](execution.md#executebundle) | Conditional | The commands in the bundle must be valid in the pass. Bundles cannot select or dispatch work graph programs. |
> | [`DispatchGraph`](work-graphs.md#id3d12graphicscommandlist10dispatchgraph) | Conditional | The [work graph requirements](#pass-work-graphs) apply. |
> | [`SetProgram`](state-objects.md#setprogram) | Conditional | For work graph programs, see [backing memory initialization](#pass-work-graphs). |
> | [`WriteBufferImmediate`](resource-operations.md#id3d12graphicscommandlist2-writebufferimmediate) | Conditional | The [immediate write access and ordering rules](resource-operations.md#writebufferimmediate-contract) apply. |
> | [`ResourceBarrier`](synchronization.md#legacy-resource-barrier), [`Barrier`](synchronization.md#enhanced-barrier) | Conditional | Only [barriers compatible with the pass dependencies](synchronization.md#render-pass-barriers) are permitted. |
> | [`SignalBarrier`](synchronization.md#signal-barrier), [`WaitBarrier`](synchronization.md#wait-barrier) | Conditional | The [fence requirements](synchronization.md#fence-barrier-commands) and pass dependencies apply. |
> | [`BeginQuery`](counters-queries-and-predication.md#graphics-beginquery), [`EndQuery`](counters-queries-and-predication.md#graphics-endquery), [`SetPredication`](counters-queries-and-predication.md#graphics-setpredication) | Conditional | See [queries and predication](counters-queries-and-predication.md#predication-operation-matrix). |
> | [`ClearBoundDepthStencilView`](resource-operations.md#clearbounddepthstencilview), [`ClearBoundRenderTargetViews`](resource-operations.md#clearboundrendertargetviews) | Recording-admitted | The [bound clear requirements](resource-operations.md#bound-clears) apply. |
> | [`SetPipelineState`](pipeline-state.md#id3d12graphicscommandlist-setpipelinestate), [`SetDescriptorHeaps`](binding.md#id3d12graphicscommandlist-setdescriptorheaps) | Recording-admitted | — |
> | [`SetGraphicsRootSignature`](binding.md#id3d12graphicscommandlist-setgraphicsrootsignature), [`SetGraphicsRootDescriptorTable`](binding.md#id3d12graphicscommandlist-setgraphicsrootdescriptortable), [`SetGraphicsRoot32BitConstant`](binding.md#id3d12graphicscommandlist-setgraphicsroot32bitconstant), [`SetGraphicsRoot32BitConstants`](binding.md#id3d12graphicscommandlist-setgraphicsroot32bitconstants) | Recording-admitted | — |
> | [`SetGraphicsRootConstantBufferView`](binding.md#id3d12graphicscommandlist-setgraphicsrootconstantbufferview), [`SetGraphicsRootShaderResourceView`](binding.md#id3d12graphicscommandlist-setgraphicsrootshaderresourceview), [`SetGraphicsRootUnorderedAccessView`](binding.md#id3d12graphicscommandlist-setgraphicsrootunorderedaccessview) | Recording-admitted | — |
> | [`SetComputeRootSignature`](binding.md#id3d12graphicscommandlist-setcomputerootsignature), [`SetComputeRootDescriptorTable`](binding.md#id3d12graphicscommandlist-setcomputerootdescriptortable), [`SetComputeRoot32BitConstant`](binding.md#id3d12graphicscommandlist-setcomputeroot32bitconstant), [`SetComputeRoot32BitConstants`](binding.md#id3d12graphicscommandlist-setcomputeroot32bitconstants) | Recording-admitted | — |
> | [`SetComputeRootConstantBufferView`](binding.md#id3d12graphicscommandlist-setcomputerootconstantbufferview), [`SetComputeRootShaderResourceView`](binding.md#id3d12graphicscommandlist-setcomputerootshaderresourceview), [`SetComputeRootUnorderedAccessView`](binding.md#id3d12graphicscommandlist-setcomputerootunorderedaccessview) | Recording-admitted | — |
> | [`IASetPrimitiveTopology`](vertex-processing.md#iasetprimitivetopology), [`IASetIndexBuffer`](vertex-processing.md#iasetindexbuffer), [`IASetVertexBuffers`](vertex-processing.md#iasetvertexbuffers), [`IASetIndexBufferStripCutValue`](vertex-processing.md#iasetindexbufferstripcutvalue), [`SOSetTargets`](geometry-shaders-and-stream-output.md#sosettargets) | Recording-admitted | — |
> | [`RSSetViewports`](rasterization.md#rssetviewports), [`RSSetScissorRects`](rasterization.md#rssetscissorrects), [`RSSetDepthBias`](rasterization.md#rssetdepthbias), [`RSSetShadingRate`](pixel-shaders.md#rssetshadingrate), [`RSSetShadingRateImage`](pixel-shaders.md#rssetshadingrateimage) | Recording-admitted | — |
> | [`OMSetBlendFactor`](#omsetblendfactor), [`OMSetStencilRef`](#omsetstencilref), [`OMSetFrontAndBackStencilRef`](#omsetfrontandbackstencilref), [`OMSetDepthBounds`](#omsetdepthbounds), [`SetViewInstanceMask`](vertex-processing.md#setviewinstancemask) | Recording-admitted | — |
> | [`SetSamplePositions`](rasterization.md#setsamplepositions) | Recording-admitted | The [depth contents must be compatible with the sample pattern](rasterization.md#sample-draw-using-depthstencil). |
> | [`BeginEvent`](diagnostics.md#id3d12graphicscommandlist-beginevent), [`EndEvent`](diagnostics.md#id3d12graphicscommandlist-endevent), [`SetMarker`](diagnostics.md#id3d12graphicscommandlist-setmarker) | Recording-admitted | — |
> | [`CopyBufferRegion`](resource-operations.md#copybufferregion), [`CopyBufferRegions`](resource-operations.md#copybufferregions), [`AtomicCopyBufferUINT`](resource-operations.md#id3d12graphicscommandlist1-atomiccopybufferuint), [`AtomicCopyBufferUINT64`](resource-operations.md#id3d12graphicscommandlist1-atomiccopybufferuint64) | Forbidden (recording error) | — |
> | [`CopyTextureRegion`](resource-operations.md#copytextureregion), [`CopyTextureRegions`](resource-operations.md#copytextureregions), [`CopyResource`](resource-operations.md#copyresource), [`CopyResources`](resource-operations.md#copyresources), [`CopyTiles`](resource-operations.md#copytiles), [`CopyTilesAsync`](resource-operations.md#copytilesasync) | Forbidden (recording error) | — |
> | [`ClearRenderTargetView`](resource-operations.md#clearrendertargetview), [`ClearDepthStencilView`](resource-operations.md#cleardepthstencilview), [`ClearUnorderedAccessViewUint`](resource-operations.md#clearunorderedaccessviewuint), [`ClearUnorderedAccessViewFloat`](resource-operations.md#clearunorderedaccessviewfloat) | Forbidden (recording error) | — |
> | [`ClearTextureSubresources`](resource-operations.md#cleartexturesubresources), [`FillBuffers`](resource-operations.md#fillbuffers), [`DiscardResource`](resource-operations.md#discardresource) | Forbidden (recording error) | — |
> | [`ResolveSubresource`](resource-operations.md#resolvesubresource), [`ResolveSubresourceRegion`](resource-operations.md#resolvesubresourceregion), [`ResolveSubresourceRegionAsync`](resource-operations.md#resolvesubresourceregionasync) | Forbidden (recording error) | — |
> | [`ResolveQueryData`](counters-queries-and-predication.md#graphics-resolvequerydata), [`ResolveQueryDataAsync`](counters-queries-and-predication.md#resolvequerydataasync) | Forbidden (recording error) | — |
> | [`ConvertLinearAlgebraMatrix`](resource-operations.md#convertlinearalgebramatrix) | Forbidden (recording error) | — |
> | [`Dispatch`](compute.md#dispatch) | Forbidden (recording error) | — |
> | [`ClearState`](execution.md#api-id3d12graphicscommandlist-clearstate), [`OMSetRenderTargets`](#omsetrendertargets), [`SetProtectedResourceSession`](execution.md#api-id3d12graphicscommandlist3-setprotectedresourcesession), [`BeginRenderPass`](#beginrenderpass) | Forbidden (recording error) | — |
> | [`DispatchRays`](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays), [`SetPipelineState1`](state-objects.md#setpipelinestate1) | Forbidden | — |
> | [`BuildRaytracingAccelerationStructure`](acceleration-structures.md#buildraytracingaccelerationstructure), [`CopyRaytracingAccelerationStructure`](acceleration-structures.md#copyraytracingaccelerationstructure), [`EmitRaytracingAccelerationStructurePostbuildInfo`](acceleration-structures.md#emitraytracingaccelerationstructurepostbuildinfo) | Forbidden | — |
> | [`InitializeMetaCommand`](meta-commands.md#initializemetacommand), [`ExecuteMetaCommand`](meta-commands.md#executemetacommand) | Forbidden | — |
> | [`EndRenderPass`](#endrenderpass), [`Close`](execution.md#close), [`Reset`](execution.md#list-reset) | Control-specific | `EndRenderPass` requires an open pass. End the pass before `Close`. `Reset` requires a closed list. |

<!-- d3d12-review-alert:end:output-merger:N-pass-operation-surface:2:authored:migration-9fef9d712bed4279-0 -->

<a id="pass-indirect"></a>

<ins><!-- d3d12-review-inline:begin:output-merger:N-pass-operation-surface:3:authored:migration-44b3a7f71106eb4c-0 -->**Typed indirect work restriction:** signatures ending in `DISPATCH` or `DISPATCH_RAYS` must not be executed inside an open render pass, just as their direct forms are forbidden. `DispatchGraph` is not an indirect command signature operation.<!-- d3d12-review-inline:end:output-merger:N-pass-operation-surface:3:authored:migration-44b3a7f71106eb4c-0 --></ins>

<a id="pass-work-graphs"></a>

<ins><!-- d3d12-review-inline:begin:output-merger:N-pass-operation-surface:4:authored:migration-3a59b7490c7c4bba-0 -->**Work graph qualification:** An open pass alone does not cause the runtime to reject `DispatchGraph` or `SetProgram` during recording. Applications must satisfy the [work graph operation and backing memory](work-graphs.md#dispatchgraph) and [program selection](command-list-state.md#pipeline-selection) requirements, the applicable `ALLOW_UAV_WRITES` and local access conditions, and the pass dependency promises. **Open question:** some interactions of graph-internal UAV communication and program initialization with pass-local preservation need confirmation.<!-- d3d12-review-inline:end:output-merger:N-pass-operation-surface:4:authored:migration-3a59b7490c7c4bba-0 --></ins>

<a id="render-pass-access"></a>

### Access declarations

<ins><!-- d3d12-review-inline:begin:output-merger:N-pass-types:1:authored:migration-a5647c9f82ae91e5-0 -->The `Type` member selects the access and the corresponding union member. Use `Clear` for a beginning clear, `Resolve` for an [ending resolve](#render-pass-resolve) and `PreserveLocal` for [local preservation](#preserve-local-descriptors).<!-- d3d12-review-inline:end:output-merger:N-pass-types:1:authored:migration-a5647c9f82ae91e5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-pass-validation-limits:0:authored:migration-184c5e8c3630ced4-0 -->The debug layer checks attachment access and state, agreement between read-only view and pass flags, local preservation parameters and the [sequence of accesses across passes](#surface-flow-between-passes), including the last access on a command list.<!-- d3d12-review-inline:end:output-merger:N-pass-validation-limits:0:authored:migration-184c5e8c3630ced4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:access-names -->The following descriptions abbreviate the `D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_` and `D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_` prefixes.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:access-names --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:authored:access-flow -->For all access types, see [raster bindings](#surfaces-that-beginrenderpass-binds-for-raster), [surface flow between passes](#surface-flow-between-passes) and [state at the end of a command list](#state-at-end-of-command-list).<!-- d3d12-review-inline:end:output-merger:destination:0:authored:access-flow --></ins>

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE

```cpp
typedef enum D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE
{
    D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_DISCARD,
    D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE,
    D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_CLEAR,
    D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_NO_ACCESS,
    D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE_LOCAL_RENDER,
    D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE_LOCAL_SRV,
    D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE_LOCAL_UAV
} D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE;
```

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_CLEAR_PARAMETERS

```cpp
typedef struct D3D12_RENDER_PASS_BEGINNING_ACCESS_CLEAR_PARAMETERS
{
    D3D12_CLEAR_VALUE ClearValue;
} D3D12_RENDER_PASS_BEGINNING_ACCESS_CLEAR_PARAMETERS;
```

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_PRESERVE_LOCAL_PARAMETERS

```cpp
typedef struct D3D12_RENDER_PASS_BEGINNING_ACCESS_PRESERVE_LOCAL_PARAMETERS
{
    UINT AdditionalWidth;
    UINT AdditionalHeight;
} D3D12_RENDER_PASS_BEGINNING_ACCESS_PRESERVE_LOCAL_PARAMETERS;
```

#### D3D12_RENDER_PASS_BEGINNING_ACCESS

```cpp
typedef struct D3D12_RENDER_PASS_BEGINNING_ACCESS
{
    D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE Type;

    union
    {
        D3D12_RENDER_PASS_BEGINNING_ACCESS_CLEAR_PARAMETERS Clear;
        D3D12_RENDER_PASS_BEGINNING_ACCESS_PRESERVE_LOCAL_PARAMETERS PreserveLocal;
    };
} D3D12_RENDER_PASS_BEGINNING_ACCESS;
```

#### D3D12_RENDER_PASS_ENDING_ACCESS_TYPE

```cpp
typedef enum D3D12_RENDER_PASS_ENDING_ACCESS_TYPE
{
    D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_DISCARD,
    D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_PRESERVE,
    D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_RESOLVE,
    D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_NO_ACCESS,
    D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_PRESERVE_LOCAL_RENDER,
    D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_PRESERVE_LOCAL_SRV,
    D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_PRESERVE_LOCAL_UAV
} D3D12_RENDER_PASS_ENDING_ACCESS_TYPE;
```

#### D3D12_RENDER_PASS_ENDING_ACCESS_PRESERVE_LOCAL_PARAMETERS

```cpp
typedef struct D3D12_RENDER_PASS_ENDING_ACCESS_PRESERVE_LOCAL_PARAMETERS
{
    UINT AdditionalWidth;
    UINT AdditionalHeight;
} D3D12_RENDER_PASS_ENDING_ACCESS_PRESERVE_LOCAL_PARAMETERS;
```

#### D3D12_RENDER_PASS_ENDING_ACCESS

```cpp
typedef struct D3D12_RENDER_PASS_ENDING_ACCESS
{
    D3D12_RENDER_PASS_ENDING_ACCESS_TYPE Type;

    union
    {
        D3D12_RENDER_PASS_ENDING_ACCESS_RESOLVE_PARAMETERS Resolve;
        D3D12_RENDER_PASS_ENDING_ACCESS_PRESERVE_LOCAL_PARAMETERS PreserveLocal;
    };
} D3D12_RENDER_PASS_ENDING_ACCESS;
```

#### D3D12_RENDER_PASS_RENDER_TARGET_DESC

<a id="d3d12-render-pass-render-target-desc"></a>

```cpp
typedef struct D3D12_RENDER_PASS_RENDER_TARGET_DESC
{
    D3D12_CPU_DESCRIPTOR_HANDLE cpuDescriptor;

    D3D12_RENDER_PASS_BEGINNING_ACCESS BeginningAccess;
    D3D12_RENDER_PASS_ENDING_ACCESS EndingAccess;

} D3D12_RENDER_PASS_RENDER_TARGET_DESC;
```

#### D3D12_RENDER_PASS_DEPTH_STENCIL_DESC

<a id="d3d12-render-pass-depth-stencil-desc"></a>

```cpp
typedef struct D3D12_RENDER_PASS_DEPTH_STENCIL_DESC
{
    D3D12_CPU_DESCRIPTOR_HANDLE cpuDescriptor;

    D3D12_RENDER_PASS_BEGINNING_ACCESS DepthBeginningAccess;
    D3D12_RENDER_PASS_BEGINNING_ACCESS StencilBeginningAccess;

    D3D12_RENDER_PASS_ENDING_ACCESS DepthEndingAccess;
    D3D12_RENDER_PASS_ENDING_ACCESS StencilEndingAccess;

} D3D12_RENDER_PASS_DEPTH_STENCIL_DESC;
```

<a id="preserve-local-descriptors"></a>

#### Preserve-local descriptor identity

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:authored:local-access -->The `PRESERVE_LOCAL_*` access types let an implementation keep a surface in local memory between passes. The ending access identifies how the [next pass](#surface-flow-between-passes) will use the surface.<!-- d3d12-review-inline:end:output-merger:destination:0:authored:local-access --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:R-preserve-local-descriptors:0 -->The application must identify a locally preserved surface with the same render target or depth/stencil descriptor in neighboring passes, except for [read-only depth/stencil views](#read-only-depth-stencil-pass). This lets implementations match the surface across passes. Even if all passes access the surface only through UAVs or SRVs, the application must create a dummy render target or depth/stencil descriptor for the pass description. The view used to access the surface may use compatible format casting but must identify the same memory.<!-- d3d12-review-inline:end:output-merger:R-preserve-local-descriptors:0 --></ins>

<a id="d3d12_render_pass_beginning_access_discard"></a>

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_DISCARD

`BEGINNING_DISCARD` signifies that the application does not have any
dependency on the prior contents of the resource. A given implementation
may return the previously-written contents, or it may return
uninitialized data. However, reading from the resource must not produce
a GPU hang. At worst, the read may return undefined data.

A read is defined as a traditional UAV/SRV/CBV/VBV/IBV/IndirectArg
binding/read, or as a blend/depth-testing-induced read.

<ins><!-- d3d12-review-inline:begin:output-merger:requirements-20261218:0:modified:discard -->For a `DISCARD` beginning or ending access, the debug layer substitutes a clear to a random value to expose dependencies on discarded contents.<!-- d3d12-review-inline:end:output-merger:requirements-20261218:0:modified:discard --></ins>

<a id="d3d12_render_pass_beginning_access_preserve"></a>

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE

<ins><!-- d3d12-review-inline:begin:output-merger:R-d3d12_render_pass_beginning_access_preserve:0:modified:source-e297b5c6ee2d8b16-0-0 -->`BEGINNING_PRESERVE`<!-- d3d12-review-inline:end:output-merger:R-d3d12_render_pass_beginning_access_preserve:0:modified:source-e297b5c6ee2d8b16-0-0 --></ins> signifies the application has a dependency on the prior
contents of the resource, and the contents must be loaded from main
memory.

<a id="d3d12_render_pass_beginning_access_clear"></a>

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_CLEAR

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:pass-clear -->At the beginning of the pass, the output merger clears the render target or depth/stencil aspect to the value specified in `Clear.ClearValue` of `D3D12_RENDER_PASS_BEGINNING_ACCESS`. The clear occurs even if the pass makes no further use of the surface. Unlike the [optimized clear value](resources.md#optimized-clear-value) supplied at resource creation, this `D3D12_CLEAR_VALUE` specifies an actual clear.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:pass-clear --></ins>

<a id="d3d12_render_pass_beginning_access_no_access"></a>

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_NO_ACCESS

`NO_ACCESS` signifies the resource will not be read from or written to
during the Render Pass. It is most expected to be used to denote whether
the depth/stencil plane for a DSV is not accessed.

<ins><!-- d3d12-review-inline:begin:output-merger:R-d3d12_render_pass_beginning_access_no_access:1:authored:migration-1b675352bf6cd014-0 -->For each surface or depth/stencil aspect, beginning `NO_ACCESS` and ending `NO_ACCESS` must be paired.<!-- d3d12-review-inline:end:output-merger:R-d3d12_render_pass_beginning_access_no_access:1:authored:migration-1b675352bf6cd014-0 --></ins>

<a id="d3d12_render_pass_beginning_access_preserve_local_render"></a>

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE_LOCAL_RENDER

`PRESERVE_LOCAL_RENDER` signifies:

- The resource was read or written in the preceding pass, and data from that resource that may be in tile memory can stay there for the current pass.
- The current pass will render to the resource in such a way that processing for a given
pixel coordinate will access the same location in the resource that
the previous pass accessed.

AdditionalWidth and AdditionalHeight parameters must be 0 since they don't make sense in the context of rendering.

The end of the previous pass must specify `ENDING_ACCESS_TYPE_PRESERVE_LOCAL_RENDER` and the same AdditionalWidth/AdditionalHeight parameters.

<a id="d3d12_render_pass_beginning_access_preserve_local_srv"></a>

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE_LOCAL_SRV

- The resource was read or written in the preceding pass, and data from that resource that may be in tile memory can stay there for the current pass.
- The current pass will read from the resource via SRV binding(s) in the descriptor heap in such a way that processing for a given pixel coordinate will access the same location in the resource that the previous pass accessed.

If AdditionalWidth/AdditionalHeight parameters for the pass are nonzero, they define a border of additional pixel locations around the current one that can also be read.  For instance AdditionalWidth of 1 and AdditionalHeight of 2 means a region 3 pixels wide and 5 pixels tall around the current pixel can be read by the current pixel.

The end of the previous pass must specify `ENDING_ACCESS_PRESERVE_LOCAL_SRV` and the same
AdditionalWidth/AdditionalHeight parameters.

<a id="d3d12_render_pass_beginning_access_preserve_local_uav"></a>

#### D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE_LOCAL_UAV

- The resource was read or written in the preceding pass, and data from that resource that may be in tile memory can stay there for the current pass.
- The current pass will read/write the resource via UAV binding(s) in the descriptor heap in such a way that processing for a given pixel coordinate will access the same location in the resource that the previous pass accessed.

If AdditionalWidth/AdditionalHeight parameters for the pass are nonzero, they define a border of additional pixel locations around the current one that can also be read/written.  For instance AdditionalWidth of 1 and AdditionalHeight of 2 means a region 3 pixels wide and 5 pixels tall around the current pixel can be read/written by the current pixel.

The end of the previous pass must specify `ENDING_ACCESS_PRESERVE_LOCAL_UAV` and the same
AdditionalWidth/AdditionalHeight parameters.

<a id="d3d12_render_pass_ending_access_discard"></a>

#### D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_DISCARD

`ENDING_ACCESS_DISCARD` signifies the application will have no future
dependency on the data written to the resource during this Render Pass
(may be appropriate for a depth buffer where the depth buffer will never
be textured from prior to future writes).

<a id="d3d12_render_pass_ending_access_preserve"></a>

#### D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_PRESERVE

`ENDING_ACCESS_PRESERVE` signifies the application will have a
dependency on the written contents of this resource in the future (and
they must be preserved).

<a id="d3d12_render_pass_ending_access_preserve_local_render"></a>

#### D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_PRESERVE_LOCAL_RENDER

`ENDING_ACCESS_PRESERVE_LOCAL_RENDER` signifies surface contents must be preserved
for rendering with a local access pattern in the next pass.

<a id="d3d12_render_pass_ending_access_preserve_local_srv"></a>

#### D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_PRESERVE_LOCAL_SRV

`ENDING_ACCESS_PRESERVE_LOCAL_SRV` signifies surface contents must be preserved
for use as an SRV with a local access pattern in the next pass.

<a id="d3d12_render_pass_ending_access_preserve_local_uav"></a>

#### D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_PRESERVE_LOCAL_UAV

<ins><!-- d3d12-review-inline:begin:output-merger:R-d3d12_render_pass_ending_access_preserve_local_uav:0:modified:source-15c4db52b725863c-0-0 -->`ENDING_ACCESS_PRESERVE_LOCAL_UAV`<!-- d3d12-review-inline:end:output-merger:R-d3d12_render_pass_ending_access_preserve_local_uav:0:modified:source-15c4db52b725863c-0-0 --></ins> signifies surface contents must be preserved
for use as a UAV with a local access pattern in the next pass.

<a id="d3d12_render_pass_ending_access_resolve"></a>

#### D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_RESOLVE

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:resolve -->`ENDING_ACCESS_RESOLVE` resolves a multisampled surface at the end of the render pass. A tile-based renderer can perform the resolve while the samples are still in tile memory.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:resolve --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-resolve-mode-capability:1:authored:migration-930390574448dd64-0 -->A render pass resolve always requires a separate destination resource, even when [ResolveSubresourceRegion](resource-operations.md#resolvesubresourceregion) permits an in-place operation. At the end of the pass the destination must be in `RESOLVE_DEST` state with legacy barriers or have the required [resolve destination access and layout](resource-operations.md#recording-and-access) with enhanced barriers.<!-- d3d12-review-inline:end:output-merger:N-resolve-mode-capability:1:authored:migration-930390574448dd64-0 --></ins>

The resolve source will be left in its initial resource state at the time the Render Pass
ends. Resolve operations <ins><!-- d3d12-review-inline:begin:output-merger:R-d3d12_render_pass_ending_access_resolve:2:modified:source-da01909bb2f29fd1-0-0 -->submitted<!-- d3d12-review-inline:end:output-merger:R-d3d12_render_pass_ending_access_resolve:2:modified:source-da01909bb2f29fd1-0-0 --></ins> by a render pass will not implicitly change the state of any resources.

<a id="d3d12_render_pass_ending_access_no_access"></a>

#### D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_NO_ACCESS

See the [paired beginning and ending `NO_ACCESS` rule](#d3d12_render_pass_beginning_access_no_access).

<a id="render-pass-resolve"></a>

### Resolve parameters

#### D3D12_RENDER_PASS_ENDING_ACCESS_RESOLVE_SUBRESOURCE_PARAMETERS

<a id="d3d12-render-pass-ending-access-resolve-subresource-parameters"></a>

```cpp
typedef struct D3D12_RENDER_PASS_ENDING_ACCESS_RESOLVE_SUBRESOURCE_PARAMETERS
{
    UINT SrcSubresource;
    UINT DstSubresource;

    UINT DstX;
    UINT DstY;
    D3D12_RECT SrcRect;

} D3D12_RENDER_PASS_ENDING_ACCESS_RESOLVE_SUBRESOURCE_PARAMETERS;
```

##### Members

`SrcSubresource`

The source subresource.

`DstSubresource`

The destination subresource.

`DstX`

The x coordinate within the destination subresource.

`DstY`

The y coordinate within the destination subresource.

[`SrcRect`](rasterization.md#d3d12-rect)

The rectangle within the source subresource. <ins><!-- d3d12-review-inline:begin:output-merger:om-iteration1:0:modified:sentinel -->The rectangle `(0, 0, 0, 0)` selects the entire source subresource.<!-- d3d12-review-inline:end:output-merger:om-iteration1:0:modified:sentinel --></ins>

#### D3D12_RENDER_PASS_ENDING_ACCESS_RESOLVE_PARAMETERS

```cpp
typedef struct D3D12_RENDER_PASS_ENDING_ACCESS_RESOLVE_PARAMETERS
{
    ID3D12Resource* pSrcResource;
    ID3D12Resource* pDstResource;

    // Can be a subset of RT's array slices, but can't target subresources that weren't part of RTV/DSV.
    UINT SubresourceCount;
    const D3D12_RENDER_PASS_ENDING_ACCESS_RESOLVE_SUBRESOURCE_PARAMETERS *pSubresourceParameters;

    DXGI_FORMAT Format;
    D3D12_RESOLVE_MODE ResolveMode;

    BOOL PreserveResolveSource;

} D3D12_RENDER_PASS_ENDING_ACCESS_RESOLVE_PARAMETERS;
```

##### Members

[`pSrcResource`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:output-merger:N-resolve-invariants:0:authored:migration-9c14060b9c62aa26-0 -->The source resource and subresources must identify the RTV or DSV attachment being resolved. See [format capabilities](formats.md#support) and [depth/stencil resolve](rasterization.md#sample-resolve-depthstencil).<!-- d3d12-review-inline:end:output-merger:N-resolve-invariants:0:authored:migration-9c14060b9c62aa26-0 --></ins>

[`pDstResource`](resources.md#resource-storage)

The destination resource.

`SubresourceCount`

The number of subresources.

[`pSubresourceParameters`](#d3d12-render-pass-ending-access-resolve-subresource-parameters)

<ins><!-- d3d12-review-inline:begin:output-merger:om-iteration1:0:modified:resolve-array -->The array may cover a subset of the render target’s array slices. The application must not specify source subresources outside the RTV or DSV. The command list references the array directly. The application must keep the array alive and intact through [EndRenderPass](#endrenderpass).<!-- d3d12-review-inline:end:output-merger:om-iteration1:0:modified:resolve-array --></ins>

[`Format`](formats.md#dxgi-format)

The data format of the resources.

[`ResolveMode`](resource-operations.md#d3d12-resolve-mode)

The resolve operation.

`PreserveResolveSource`

`TRUE` to preserve the resolve source, otherwise `FALSE`.

<a id="render-pass-resolve-modes"></a>

#### Resolve modes and regional constraints

<ins><!-- d3d12-review-inline:begin:output-merger:S-pass-resolve-modes:0 -->The resolve operation can be specified -- MIN, MAX, AVERAGE (all
following Direct3D arithmetic precision rules):<!-- d3d12-review-inline:end:output-merger:S-pass-resolve-modes:0 --></ins>

- <ins><!-- d3d12-review-inline:begin:output-merger:S-pass-resolve-modes:1 -->MIN or MAX can be used with any RenderTarget or DepthStencil<!-- d3d12-review-inline:end:output-merger:S-pass-resolve-modes:1 --></ins>
    format (depth or stencil plane)

- AVERAGE can be used with any non-integer format -- UNORM, FLOAT,
    SNORM etc, including depth (not stencil)


<ins><!-- d3d12-review-inline:begin:output-merger:S-pass-resolve-modes:2 -->MIN, MAX and AVERAGE require the destination to have a sample count of 1.<!-- d3d12-review-inline:end:output-merger:S-pass-resolve-modes:2 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-resolve-mode-capability:0:authored:migration-f0de998249e8d3f6-0 -->For ordinary regional multisample resolves, see the [programmable sample position tier and region requirements](resource-operations.md#regional-resolve-support). Check the [resolve format and mode requirements](resource-operations.md#resolve-formats) for the selected operation.<!-- d3d12-review-inline:end:output-merger:N-resolve-mode-capability:0:authored:migration-f0de998249e8d3f6-0 --></ins>


<a id="render-pass-flags"></a>

### Pass flags

<a id="d3d12-render-pass-flags"></a>

```cpp
typedef enum D3D12_RENDER_PASS_FLAGS
{
    D3D12_RENDER_PASS_FLAG_NONE                   = 0x0,
    D3D12_RENDER_PASS_FLAG_ALLOW_UAV_WRITES       = 0x1,
    D3D12_RENDER_PASS_FLAG_SUSPENDING_PASS        = 0x2,
    D3D12_RENDER_PASS_FLAG_RESUMING_PASS          = 0x4,
    D3D12_RENDER_PASS_FLAG_BIND_READ_ONLY_DEPTH   = 0x8,
    D3D12_RENDER_PASS_FLAG_BIND_READ_ONLY_STENCIL = 0x10
} D3D12_RENDER_PASS_FLAGS;
```

<a id="uav-writes-within-a-render-pass"></a>

#### UAV writes within a Render Pass

UAV writes are permitted within a Render Pass, but the user must
specifically indicate that they will be issuing UAV writes within the
Render Pass with the `ALLOW_UAV_WRITES` flag, to let UMDs opt out of
tiling if necessary.

<ins><!-- d3d12-review-inline:begin:output-merger:R-uav-writes-within-a-render-pass:1 -->UAV accesses must follow the rule that writes are not valid to read until
the end of the Render Pass. Relatedly, UAV barriers are not permitted
within a Render Pass.<!-- d3d12-review-inline:end:output-merger:R-uav-writes-within-a-render-pass:1 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:uav-local -->For a pass with any `PRESERVE_LOCAL_*` beginning or ending access, `ALLOW_UAV_WRITES` is not required and is ignored. The application must ensure that tiled execution produces the same UAV access behavior as executing each GPU command in full before the next. `ALLOW_UAV_WRITES` concerns UAVs other than the pass surface. `PRESERVE_LOCAL_UAV` describes local UAV access to the pass surface itself.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:uav-local --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:R-uav-writes-within-a-render-pass:2 -->See [render pass state](command-list-state.md#render-pass).<!-- d3d12-review-inline:end:output-merger:R-uav-writes-within-a-render-pass:2 --></ins>

<a id="suspend-and-resume"></a>

#### Suspend and Resume

Applications can suspend/resume a <ins><!-- d3d12-review-inline:begin:output-merger:R-suspend-and-resume:0:modified:source-0f1403ab20dbf7cf-0-0 -->logical render pass across command lists.<!-- d3d12-review-inline:end:output-merger:R-suspend-and-resume:0:modified:source-0f1403ab20dbf7cf-0-0 --></ins> This means suspending at the end of
the last render pass in one command list and resuming with the first render pass in another command list.

<ins><!-- d3d12-review-inline:begin:output-merger:om-iteration1:0:modified:segment-order -->The application may record these command lists in parallel or in any order. It must submit them in the intended order in the same `ExecuteCommandLists` call.<!-- d3d12-review-inline:end:output-merger:om-iteration1:0:modified:segment-order --></ins>

A render pass can be both resuming and suspending if it is the only thing in a command list, connecting a prior command list that suspends
and a subsequent command list that resumes.

<ins><!-- d3d12-review-inline:begin:output-merger:R-suspend-and-resume:4:modified:source-b2c5d3236215569d-0-0 -->The application must not insert GPU work between the suspending and resuming passes. This includes draws, dispatches (including work graph dispatches), discards, clears, copies, tile mapping updates, immediate writes, queries and query resolves. The restriction also covers work issued indirectly or through bundles. Program selection that initializes GPU backing memory counts as work.<!-- d3d12-review-inline:end:output-merger:R-suspend-and-resume:4:modified:source-b2c5d3236215569d-0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-suspend-conflict:0:authored:migration-93791134e574f3fb-0 -->**Draft rule - suspend/resume, confirmation pending:** treat the segments as one logical pass with identical attachment and beginning/ending access declarations. The appropriate `SUSPENDING_PASS` and `RESUMING_PASS` flags distinguish the segments. Under this interpretation, beginning effects apply at the outer beginning and ending effects at the final end: resuming does not repeat beginning clears, and suspending does not perform the deferred ending resolves/discards.<!-- d3d12-review-inline:end:output-merger:N-suspend-conflict:0:authored:migration-93791134e574f3fb-0 --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:N-suspend-conflict:1:authored:migration-d89fbd0c4e057b7d-0 -->The interaction of this rule with local preservation remains unconfirmed.<!-- d3d12-review-inline:end:output-merger:N-suspend-conflict:1:authored:migration-d89fbd0c4e057b7d-0 --></ins>

<a id="read-only-depth-stencil-pass"></a>

#### Read-only depth/stencil bindings

If an application wishes to bind a DSV where one or both of depth/stencil is read only to the rasterizer for a given pass, it can provide the appropriate read-only DSV descriptor to the pass.  It is fine for neighboring passes to use the same surface in read/write mode via read-write DSV descriptor.  This is the one case with render passes where it is valid for adjacent passes to refer to the same surface via different cpu descriptors.

When a read only DSV is specified, the application must include one or both of <ins><!-- d3d12-review-inline:begin:output-merger:R-read-only-depth-stencil-pass:1:modified:source-295c87e9d9fe4ef7-0-0 -->`D3D12_RENDER_PASS_FLAG_BIND_READ_ONLY_DEPTH` and `D3D12_RENDER_PASS_FLAG_BIND_READ_ONLY_STENCIL`<!-- d3d12-review-inline:end:output-merger:R-read-only-depth-stencil-pass:1:modified:source-295c87e9d9fe4ef7-0-0 --></ins> (whichever apply) in render pass flags.  They indicate to the system to bind the read only DSV at the rasterizer.

<ins><!-- d3d12-review-inline:begin:output-merger:R-read-only-depth-stencil-pass:2 -->These flags can only be specified when the depth/stencil surfaces have been initialized before the current pass (by a previous pass or some other way).<!-- d3d12-review-inline:end:output-merger:R-read-only-depth-stencil-pass:2 --></ins>

|`D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_*` |Behavior with <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:read-only-header -->read-only flags<!-- d3d12-review-inline:end:output-merger:destination:0:modified:read-only-header --></ins>|
|--------------------------------------|---------------------------------------------------------------------------------|
|`PRESERVE`|The surface will be bound at the rasterizer for read only access.  The application can still bind an SRV for this surface, and is not promising any pixel local access, which is the `PRESERVE_LOCAL_SRV` option below.|
|`PRESERVE_LOCAL_SRV`|The surface will be bound at the rasterizer for read only access while shaders can also access it via SRV in a local fashion.|
|`PRESERVE_LOCAL_RENDER`|The surface will be bound at the rasterizer for read only access with no access from shaders. This can be done for read/write DSVs as well (no <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:read-only-render -->read-only flags<!-- d3d12-review-inline:end:output-merger:destination:0:modified:read-only-render --></ins> in that case).|

If an application wants to do pixel local access to a depth buffer via SRV while no depth buffer is bound at the rasterizer, it must specify a normal DSV cpu descriptor (not a read only one) in <ins><!-- d3d12-review-inline:begin:output-merger:R-read-only-depth-stencil-pass:5:modified:source-1ce695649ab73b31-0-0 -->BeginRenderPass<!-- d3d12-review-inline:end:output-merger:R-read-only-depth-stencil-pass:5:modified:source-1ce695649ab73b31-0-0 --></ins>, and use `BEGINNING_ACCESS_TYPE_PRESERVE_LOCAL_SRV`. In this case the <ins><!-- d3d12-review-inline:begin:output-merger:R-read-only-depth-stencil-pass:5:modified:source-1ce695649ab73b31-0-1 -->read-only flags<!-- d3d12-review-inline:end:output-merger:R-read-only-depth-stencil-pass:5:modified:source-1ce695649ab73b31-0-1 --></ins> are not specified, and the DSV will not be bound at the rasterizer.

If an application wants to do random access to a depth buffer via SRV that is different from the depth buffer bound at the rasterizer (if any), the pass description doesn't need to mention anything about the surface accessed via SRV binding.  This is just like any other non-pass surface.   It could have been a depth buffer rendered in a previous pass (for example a shadow map) in which that pass ended with `ENDING_ACCESS_TYPE_PRESERVE`.

<a id="surfaces-that-beginrenderpass-binds-for-raster"></a>

### Surfaces bound for rasterization

<ins><!-- d3d12-review-inline:begin:output-merger:R-raster-bindings:1:modified:source-c602b0be2ee14987-0-0 -->The beginning access determines whether [BeginRenderPass](#beginrenderpass) binds each surface for rasterization as if by [OMSetRenderTargets](#omsetrendertargets).<!-- d3d12-review-inline:end:output-merger:R-raster-bindings:1:modified:source-c602b0be2ee14987-0-0 --></ins>

|`D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_*`|`R` == bound for raster,<br>`NR` == not bound for raster|
|-----------|-----------------------------------------------------|
|`DISCARD`|`R`|
|`PRESERVE`|`R`|
|`CLEAR`|`R`|
|`PRESERVE_LOCAL_RENDER`|`R`|
|`PRESERVE_LOCAL_SRV` with <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:read-only-srv -->the matching read-only flags<!-- d3d12-review-inline:end:output-merger:destination:0:modified:read-only-srv --></ins> and matching read-only DSV cpuDescriptor. See [Read Only Depth Stencil](#read-only-depth-stencil-pass).|`R`|
|`PRESERVE_LOCAL_SRV` in all other cases|`NR`|
|`PRESERVE_LOCAL_UAV`|`NR`|
|`NO_ACCESS`|`NR`|

<ins><!-- d3d12-review-inline:begin:output-merger:R-d3d12_render_pass_beginning_access_no_access:2 -->If only one depth/stencil aspect specifies `NO_ACCESS` and the other is bound for rasterization, the DSV is bound with only the latter aspect accessible.<!-- d3d12-review-inline:end:output-merger:R-d3d12_render_pass_beginning_access_no_access:2 --></ins>

Indeed for drivers that don't support render passes, the runtime uses these rules to convert BeginRenderPass() into the equivalent OMSetRenderTargets() call.

Suppose a given BeginRenderPass() call lists a set of RTVs (and DSV) with the following distribution of `R` (bound for raster) and `NR` (not bound for raster) surfaces based on the above:

RTV list:

`[0] PRESERVE_LOCAL_SRV (NR)`<br>
`[1] NO_ACCESS (NR)`<br>
`[2] PRESERVE_LOCAL_RENDER (R)`<br>
`[3] PRESERVE_LOCAL_UAV (NR)`<br>
`[4] PRESERVE (R)`

DSV: `CLEAR (R)`

<ins><!-- d3d12-review-inline:begin:output-merger:R-raster-bindings:8 -->The pass binds the RTVs at indices `[2]` and `[4]` and the DSV, as if the application had called `OMSetRenderTargets` with those three views.<!-- d3d12-review-inline:end:output-merger:R-raster-bindings:8 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:R-raster-bindings:9:modified:source-2de13e8a97190f66-0-0 -->The PSO must specify at least two RTV formats and one DSV format. If a blend description applies, it must have at least two entries. PSO slots `[0]` and `[1]` correspond to `BeginRenderPass` entries `[2]` and `[4]`, respectively. The raster bindings retain the order of the views without gaps. Additional RTV slots in the PSO are unused.<!-- d3d12-review-inline:end:output-merger:R-raster-bindings:9:modified:source-2de13e8a97190f66-0-0 --></ins>

<a id="surface-flow-between-passes"></a>

### Surface flow between passes

<ins><!-- d3d12-review-inline:begin:output-merger:R-surface-flow:1:preserved-repair:drop-conversely -->If a pass ends with a `PRESERVE_LOCAL_*` access for a surface, the application must specify the matching beginning access for that surface in the immediately following pass. Other ending access types allow intervening passes to omit the surface.<!-- d3d12-review-inline:end:output-merger:R-surface-flow:1:preserved-repair:drop-conversely --></ins>

|Previous pass `D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_*`|Next pass `D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_*` options|
|-|-|
|`DISCARD`/`PRESERVE`/`RESOLVE`/`NO_ACCESS` or no previous reference to surface|Any of `DISCARD`/`PRESERVE`/`CLEAR`/`NO_ACCESS` for the next pass that references the surface.  It is also fine for new passes to not use the surface again or until a later pass.  The begin state can differ from the previous end state to allow for non-pass operations on the surface between the passes, such as copying or running a compute shader. |
|`PRESERVE_LOCAL_RENDER`|`PRESERVE_LOCAL_RENDER`|
|`PRESERVE_LOCAL_SRV`|`PRESERVE_LOCAL_SRV`|
|`PRESERVE_LOCAL_UAV`|`PRESERVE_LOCAL_UAV`|

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:local-setup -->Between passes connected by any of the three `PRESERVE_LOCAL_*` modes, the application may only set up rendering state for the next pass. This includes necessary resource transitions and binding shaders and root parameters. Shaders and root parameters may also be bound within the pass.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:local-setup --></ins>

The order that RTV descriptors appear in the list in BeginRenderPass does not have to match the order they are listed in neighboring passes.

These rules <ins><!-- d3d12-review-inline:begin:output-merger:R-surface-flow:4:modified:source-7dd898f988d6b36a-0-0 -->describe flow between distinct passes. They do not grant permission to change declarations between suspended/resumed segments of a single logical pass; the [provisional suspend/resume interpretation](#suspend-and-resume)<!-- d3d12-review-inline:end:output-merger:R-surface-flow:4:modified:source-7dd898f988d6b36a-0-0 --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:R-surface-flow:4:modified:source-7dd898f988d6b36a-0-1 -->applies there<!-- d3d12-review-inline:end:output-merger:R-surface-flow:4:modified:source-7dd898f988d6b36a-0-1 --></ins>.

---

#### State at end of command list

<ins><!-- d3d12-review-inline:begin:output-merger:R-surface-flow:7 -->A command list cannot end with any surface in `PRESERVE_LOCAL_RENDER / PRESERVE_LOCAL_SRV / PRESERVE_LOCAL_UAV` states.  It is also invalid to end a command list with a surface in `NO_ACCESS` if it was in any other state earlier in the sequence of passes. For a previously accessed surface, `NO_ACCESS` is an intermediate-pass declaration within the larger flow, not a terminal declaration; omit that surface from the final pass's declarations rather than declare it `NO_ACCESS`.<!-- d3d12-review-inline:end:output-merger:R-surface-flow:7 --></ins>

The exception is if the last pass in a command list uses flag `D3D12_RENDER_PASS_FLAG_SUSPENDING_PASS`, indicating a subsequent command list in the same ExecuteCommandLists call will have a pass starting with `D3D12_RENDER_PASS_FLAG_RESUMING_PASS`. See [Suspend/Resume](#suspend-and-resume)

<a id="beginrenderpass"></a>

### ID3D12GraphicsCommandList4::BeginRenderPass

#### Declaration

```cpp
void BeginRenderPass(
    UINT NumRenderTargets,
    const D3D12_RENDER_PASS_RENDER_TARGET_DESC* pRenderTargets,
    const D3D12_RENDER_PASS_DEPTH_STENCIL_DESC* pDepthStencil,
    D3D12_RENDER_PASS_FLAGS                          Flags
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:pass-begin -->Begins a render pass and binds the views selected by the [beginning accesses](#surfaces-that-beginrenderpass-binds-for-raster) for rasterization.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:pass-begin --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:API-BeginRenderPass-contract:0:authored:migration-7e57faa4ef5378b8-0 -->The runtime captures the CPU descriptors and outer attachment descriptions during the call. The application must keep the [nested resolve array](#d3d12_render_pass_ending_access_resolve_parameters) alive and intact through `EndRenderPass`. The [referenced resources must outlive their GPU use](execution.md#lifetime).<!-- d3d12-review-inline:end:output-merger:API-BeginRenderPass-contract:0:authored:migration-7e57faa4ef5378b8-0 --></ins>

#### Parameters

`NumRenderTargets`

<ins><!-- d3d12-review-inline:begin:output-merger:om-iteration1:0:modified:pass-count -->The number of entries in `pRenderTargets`, including surfaces not bound for rasterization. It must not exceed `D3D12_SIMULTANEOUS_RENDER_TARGET_COUNT` (8).<!-- d3d12-review-inline:end:output-merger:om-iteration1:0:modified:pass-count --></ins>

[`pRenderTargets`](#d3d12-render-pass-render-target-desc)

<ins><!-- d3d12-review-inline:begin:output-merger:API-BeginRenderPass-parameters:3 -->The array must contain `NumRenderTargets` render target descriptions, each specifying a view and its beginning and ending access. This pointer may be `NULL` when `NumRenderTargets` is zero.<!-- d3d12-review-inline:end:output-merger:API-BeginRenderPass-parameters:3 --></ins>

[`pDepthStencil`](#d3d12-render-pass-depth-stencil-desc)

<ins><!-- d3d12-review-inline:begin:output-merger:API-BeginRenderPass-parameters:5 -->The depth/stencil view and the beginning and ending access for each aspect. This pointer may be `NULL` when no depth/stencil attachment is declared.<!-- d3d12-review-inline:end:output-merger:API-BeginRenderPass-parameters:5 --></ins>

[`Flags`](#d3d12-render-pass-flags)

Pass options, such as suspending or resuming a pass or allowing UAV writes.

#### Return values

<ins><!-- d3d12-review-inline:begin:output-merger:API-BeginRenderPass-return:0 -->None.<!-- d3d12-review-inline:end:output-merger:API-BeginRenderPass-return:0 --></ins>

<a id="endrenderpass"></a>

### ID3D12GraphicsCommandList4::EndRenderPass

#### Declaration

```cpp
void EndRenderPass();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:output-merger:API-EndRenderPass-contract:0:authored:migration-4e5e0ab71cb0bdee-0 -->Ends the currently open render pass and applies its declared ending accesses, subject to the [suspend/resume qualification](#suspend-and-resume). Calling it without a corresponding open pass is invalid. See [Surface flow between passes](#surface-flow-between-passes) and [render pass recording requirements](#render-pass-validation). The command list's [attachment bindings are undefined after the pass](command-list-state.md#render-pass-outputs). Earlier bindings are not restored.<!-- d3d12-review-inline:end:output-merger:API-EndRenderPass-contract:0:authored:migration-4e5e0ab71cb0bdee-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:output-merger:API-EndRenderPass-return:0 -->None.<!-- d3d12-review-inline:end:output-merger:API-EndRenderPass-return:0 --></ins>

<a id="driver-contract"></a>

## Driver interface and hardware responsibilities


### Driver support for output features

<ins><!-- d3d12-review-inline:begin:output-merger:V-alpha-ddi:0:modified:source-febbd3d6baa41433-0-0 -->Drivers that report DDI version 0092 or later must support the alpha blend factor.<!-- d3d12-review-inline:end:output-merger:V-alpha-ddi:0:modified:source-febbd3d6baa41433-0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:V-independent-ddi-version:0:modified:source-ac13e34f6bde72f1-0-0 -->Drivers that report DDI version 0095 or later must support independent front-face and back-face stencil references and masks.<!-- d3d12-review-inline:end:output-merger:V-independent-ddi-version:0:modified:source-ac13e34f6bde72f1-0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:om-iteration1:0:modified:dimensions -->Drivers that report DDI version 0102 or greater must support `MismatchingOutputDimensionsSupported`.<!-- d3d12-review-inline:end:output-merger:om-iteration1:0:modified:dimensions --></ins>

<a id="driver-state"></a>

### Output binding and dynamic state DDIs

<ins><!-- d3d12-review-inline:begin:output-merger:GS-O-roles:1:authored:migration-ac0616ac7151ad12-0 -->The runtime may translate or shadow API handles before calling the driver. Contiguous ranges use the driver descriptor stride.<!-- d3d12-review-inline:end:output-merger:GS-O-roles:1:authored:migration-ac0616ac7151ad12-0 --></ins>

<a id="driver-output-binding-forms"></a>

#### <ins><!-- d3d12-review-inline:begin:output-merger:OB-current-roles:0:authored:migration-1d459f8ded5df993-0 -->Blend, stencil and attachment state<!-- d3d12-review-inline:end:output-merger:OB-current-roles:0:authored:migration-1d459f8ded5df993-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:latest-table:0:modified:output-state -->The following `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` entries participate in [runtime bypass](execution.md#work-command-handles).<!-- d3d12-review-inline:end:output-merger:latest-table:0:modified:output-state --></ins>

<!-- d3d12-review-context:begin:output-merger:latest-table:0:modified:output-slots -->
| Member | Signature | API contract |
| --- | --- | --- |
| `pfnOmSetBlendFactor` | `PFND3D12DDI_OM_SETBLENDFACTOR_0114` | [OMSetBlendFactor](#omsetblendfactor) |
| `pfnOmSetStencilRef` | `PFND3D12DDI_OM_SETSTENCILREF_0114` | [OMSetStencilRef](#omsetstencilref) |
| `pfnOmSetFrontAndBackStencilRef` | `PFND3D12DDI_OM_SETFRONTANDBACKSTENCILREF_0114` | [OMSetFrontAndBackStencilRef](#omsetfrontandbackstencilref) |
| `pfnOMSetRenderTargets` | `PFND3D12DDI_OM_SET_RENDER_TARGETS_0114` | [OMSetRenderTargets](#omsetrendertargets) |
<!-- d3d12-review-context:end:output-merger:latest-table:0:modified:output-slots -->

<a id="pfnd3d12ddi_om_setblendfactor_0114"></a>
<a id="pfnd3d12ddi_om_setstencilref_0114"></a>
<a id="pfnd3d12ddi_om_setfrontandbackstencilref_0114"></a>
<a id="pfnd3d12ddi_om_set_render_targets_0114"></a>

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_OM_SETBLENDFACTOR_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, CONST FLOAT BlendFactor[4] );
typedef VOID ( APIENTRY* PFND3D12DDI_OM_SETSTENCILREF_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, UINT StencilRef );
typedef VOID ( APIENTRY* PFND3D12DDI_OM_SETFRONTANDBACKSTENCILREF_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, UINT FrontStencilRef, UINT BackStencilRef );
typedef VOID ( APIENTRY* PFND3D12DDI_OM_SET_RENDER_TARGETS_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, _In_ UINT NumRenderTargetDescriptors, _In_ CONST D3D12DDI_CPU_DESCRIPTOR_HANDLE* pRenderTargetDescriptors, _In_ BOOL RTsSingleHandleToDescriptorRange, _In_opt_ CONST D3D12DDI_CPU_DESCRIPTOR_HANDLE* pDepthStencilDescriptor);
```

<ins><!-- d3d12-review-inline:begin:output-merger:OB-blend-values:0:authored:migration-7c402fab6650739f-0 -->The driver must accept a null pointer for<!-- d3d12-review-inline:end:output-merger:OB-blend-values:0:authored:migration-7c402fab6650739f-0 --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:ddi-parameters-PFND3D12DDI_OM_SETBLENDFACTOR_0114:0:authored:reference-completion -->`BlendFactor`, which selects `{1,1,1,1}`. It must capture non-null array values during the call.<!-- d3d12-review-inline:end:output-merger:ddi-parameters-PFND3D12DDI_OM_SETBLENDFACTOR_0114:0:authored:reference-completion --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:OB-stencil-values:0:authored:migration-a44f79a3fbdb0570-0 -->The driver must not assume that the runtime has truncated any of the following to eight bits:<!-- d3d12-review-inline:end:output-merger:OB-stencil-values:0:authored:migration-a44f79a3fbdb0570-0 --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:ddi-parameters-PFND3D12DDI_OM_SETSTENCILREF_0114:0:authored:reference-completion -->`StencilRef`<!-- d3d12-review-inline:end:output-merger:ddi-parameters-PFND3D12DDI_OM_SETSTENCILREF_0114:0:authored:reference-completion --></ins>, <ins><!-- d3d12-review-inline:begin:output-merger:ddi-parameters-PFND3D12DDI_OM_SETFRONTANDBACKSTENCILREF_0114:0:authored:reference-completion -->`FrontStencilRef` or `BackStencilRef`.<!-- d3d12-review-inline:end:output-merger:ddi-parameters-PFND3D12DDI_OM_SETFRONTANDBACKSTENCILREF_0114:0:authored:reference-completion --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:OB-capture-interposition:0:authored:migration-501c32acc36798b1-0 -->The driver must capture the handle array contents and the CPU attachment descriptors supplied through<!-- d3d12-review-inline:end:output-merger:OB-capture-interposition:0:authored:migration-501c32acc36798b1-0 --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:ddi-parameters-PFND3D12DDI_OM_SET_RENDER_TARGETS_0114:0:authored:reference-completion -->`pRenderTargetDescriptors` and `pDepthStencilDescriptor` during recording.<!-- d3d12-review-inline:end:output-merger:ddi-parameters-PFND3D12DDI_OM_SET_RENDER_TARGETS_0114:0:authored:reference-completion --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:OB-capture-interposition:1:authored:migration-d63af18e83460fcb-0 -->The runtime must perform any required descriptor adaptation and attachment bookkeeping even when the command list uses runtime bypass.<!-- d3d12-review-inline:end:output-merger:OB-capture-interposition:1:authored:migration-d63af18e83460fcb-0 --></ins>

<a id="driver-depth-bounds-forms"></a>

#### <ins><!-- d3d12-review-inline:begin:output-merger:FC-depth-roles:0:authored:migration-7cb89eedbb94951c-0 -->Depth bounds state<!-- d3d12-review-inline:end:output-merger:FC-depth-roles:0:authored:migration-7cb89eedbb94951c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:latest-table:0:modified:omsetdepthbounds -->`D3D12DDI_COMMAND_LIST_FUNCS_3D_0114::pfnOMSetDepthBounds` implements [OMSetDepthBounds](#omsetdepthbounds) and uses the [runtime bypass](execution.md#work-command-handles) command list handle.<!-- d3d12-review-inline:end:output-merger:latest-table:0:modified:omsetdepthbounds --></ins>

<a id="pfnd3d12ddi_om_setdepthbounds_0114"></a>

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_OM_SETDEPTHBOUNDS_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, FLOAT Min, FLOAT Max);
```

<ins><!-- d3d12-review-inline:begin:output-merger:ddi-parameters-PFND3D12DDI_OM_SETDEPTHBOUNDS_0114:0:authored:reference-completion -->The runtime passes `Min` and `Max` without clamping them.<!-- d3d12-review-inline:end:output-merger:ddi-parameters-PFND3D12DDI_OM_SETDEPTHBOUNDS_0114:0:authored:reference-completion --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:latest-table:0:modified:depth-bounds -->The driver must replace each NaN `Min` or `Max` with zero.<!-- d3d12-review-inline:end:output-merger:latest-table:0:modified:depth-bounds --></ins>

<a id="render-pass-driver-declarations"></a>

### Render pass driver declarations

<ins><!-- d3d12-review-inline:begin:output-merger:DDI-table-discovery:0 -->The runtime requests [D3D12DDI_RENDER_PASS_FUNCS_0053](#d3d12ddi-render-pass-funcs-0053) by calling [pfnFillDditTable](devices-and-capabilities.md#pfnd3d12ddi_fillddittable) with the [D3D12DDI_TABLE_TYPE_0043_RENDER_PASS](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ne-d3d12umddi-d3d12ddi_table_type) table type.<!-- d3d12-review-inline:end:output-merger:DDI-table-discovery:0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:N-ddi-depth-bounds-history:1:authored:migration-189931019041d771-0 -->The `_0053` render pass table and signatures include the `_0101` local-preservation and read-only depth/stencil extensions.<!-- d3d12-review-inline:end:output-merger:N-ddi-depth-bounds-history:1:authored:migration-189931019041d771-0 --></ins>

#### D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0053

<a id="d3d12ddi-render-pass-beginning-access-type-0053"></a>

```cpp
typedef enum D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0053 {
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0053_DISCARD,
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0053_PRESERVE,
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0053_CLEAR,
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0053_NO_ACCESS,
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0101_PRESERVE_LOCAL_RENDER,
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0101_PRESERVE_LOCAL_SRV,
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0101_PRESERVE_LOCAL_UAV
} ;
```

#### D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0053

<a id="d3d12ddi-render-pass-ending-access-type-0053"></a>

```cpp
typedef enum D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0053 {
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0053_DISCARD,
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0053_PRESERVE,
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0053_RESOLVE,
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0053_NO_ACCESS,
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0101_PRESERVE_LOCAL_RENDER,
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0101_PRESERVE_LOCAL_SRV,
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0101_PRESERVE_LOCAL_UAV
} ;
```

#### D3D12DDIARG_RENDER_PASS_FLAGS_0053

<a id="d3d12ddiarg-render-pass-flags-0053"></a>

```cpp
typedef enum D3D12DDIARG_RENDER_PASS_FLAGS_0053 {
  D3D12DDI_RENDER_PASS_FLAG_0053_NONE = 0x0,
  D3D12DDI_RENDER_PASS_FLAG_0053_ALLOW_UAV_WRITES = 0x1,
  D3D12DDI_RENDER_PASS_FLAG_0053_SUSPENDING_PASS = 0x2,
  D3D12DDI_RENDER_PASS_FLAG_0053_RESUMING_PASS = 0x4,
  D3D12DDI_RENDER_PASS_FLAG_0101_BIND_READ_ONLY_DEPTH = 0x8,
  D3D12DDI_RENDER_PASS_FLAG_0101_BIND_READ_ONLY_STENCIL = 0x10
} ;
```

#### D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_CLEAR_PARAMETERS_0053

```cpp
typedef struct D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_CLEAR_PARAMETERS_0053 {
  D3D12DDI_CLEAR_VALUES ClearValue;
} D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_CLEAR_PARAMETERS_0053;
```

#### D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_PRESERVE_LOCAL_PARAMETERS_0101

```cpp
typedef struct D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_PRESERVE_LOCAL_PARAMETERS_0101 {
  UINT AdditionalWidth;
  UINT AdditionalHeight;
} D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_PRESERVE_LOCAL_PARAMETERS_0101;
```

#### D3D12DDI_RENDER_PASS_ENDING_ACCESS_PRESERVE_LOCAL_PARAMETERS_0101

```cpp
typedef struct D3D12DDI_RENDER_PASS_ENDING_ACCESS_PRESERVE_LOCAL_PARAMETERS_0101 {
  UINT AdditionalWidth;
  UINT AdditionalHeight;
} D3D12DDI_RENDER_PASS_ENDING_ACCESS_PRESERVE_LOCAL_PARAMETERS_0101;
```

#### D3D12DDI_RENDER_PASS_ENDING_ACCESS_RESOLVE_SUBRESOURCE_PARAMETERS_0053

```cpp
typedef struct D3D12DDI_RENDER_PASS_ENDING_ACCESS_RESOLVE_SUBRESOURCE_PARAMETERS_0053 {
  UINT          SrcSubresource;
  UINT          DstSubresource;
  UINT          DstX;
  UINT          DstY;
  D3D12DDI_RECT SrcRect;
} D3D12DDI_RENDER_PASS_ENDING_ACCESS_RESOLVE_SUBRESOURCE_PARAMETERS_0053;
```

#### D3D12DDI_RENDER_PASS_ENDING_ACCESS_RESOLVE_PARAMETERS_0053

```cpp
typedef struct D3D12DDI_RENDER_PASS_ENDING_ACCESS_RESOLVE_PARAMETERS_0053 {
  D3D12DDI_HRESOURCE                                                           hSrcResource;
  D3D12DDI_HRESOURCE                                                           hDstResource;
  UINT                                                                         SubresourceCount;
  const D3D12DDI_RENDER_PASS_ENDING_ACCESS_RESOLVE_SUBRESOURCE_PARAMETERS_0053 *pSubresourceParameters;
  DXGI_FORMAT                                                                  Format;
  D3D12DDI_RESOLVE_MODE                                                        ResolveMode;
  BOOL                                                                         PreserveResolveSource;
} D3D12DDI_RENDER_PASS_ENDING_ACCESS_RESOLVE_PARAMETERS_0053;
```

#### D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_0053

```cpp
typedef struct D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_0053 {
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_TYPE_0053 Type;
  union {
    D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_CLEAR_PARAMETERS_0053          Clear;
    D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_PRESERVE_LOCAL_PARAMETERS_0101 PreserveLocal;
  };
} D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_0053;
```

#### D3D12DDI_RENDER_PASS_ENDING_ACCESS_0053

```cpp
typedef struct D3D12DDI_RENDER_PASS_ENDING_ACCESS_0053 {
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_TYPE_0053 Type;
  union {
    D3D12DDI_RENDER_PASS_ENDING_ACCESS_RESOLVE_PARAMETERS_0053        Resolve;
    D3D12DDI_RENDER_PASS_ENDING_ACCESS_PRESERVE_LOCAL_PARAMETERS_0101 PreserveLocal;
  };
} D3D12DDI_RENDER_PASS_ENDING_ACCESS_0053;
```

#### D3D12DDIARG_RENDER_PASS_RENDER_TARGET_DESC_0053

<a id="d3d12ddiarg-render-pass-render-target-desc-0053"></a>

```cpp
typedef struct D3D12DDIARG_RENDER_PASS_RENDER_TARGET_DESC_0053 {
  D3D12DDI_CPU_DESCRIPTOR_HANDLE             cpuDescriptor;
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_0053 BeginningAccess;
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_0053    EndingAccess;
} D3D12DDIARG_RENDER_PASS_RENDER_TARGET_DESC_0053;
```

#### D3D12DDIARG_RENDER_PASS_DEPTH_STENCIL_DESC_0053

<a id="d3d12ddiarg-render-pass-depth-stencil-desc-0053"></a>

```cpp
typedef struct D3D12DDIARG_RENDER_PASS_DEPTH_STENCIL_DESC_0053 {
  D3D12DDI_CPU_DESCRIPTOR_HANDLE             cpuDescriptor;
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_0053 DepthBeginningAccess;
  D3D12DDI_RENDER_PASS_BEGINNING_ACCESS_0053 StencilBeginningAccess;
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_0053    DepthEndingAccess;
  D3D12DDI_RENDER_PASS_ENDING_ACCESS_0053    StencilEndingAccess;
} D3D12DDIARG_RENDER_PASS_DEPTH_STENCIL_DESC_0053;
```

#### D3D12DDI_RENDER_PASS_FUNCS_0053

<a id="d3d12ddi-render-pass-funcs-0053"></a>

```cpp
typedef struct D3D12DDI_RENDER_PASS_FUNCS_0053 {
  PFND3D12DDI_BEGIN_RENDER_PASS_0053 pfnBeginRenderPass;
  PFND3D12DDI_END_RENDER_PASS_0053   pfnEndRenderPass;
} D3D12DDI_RENDER_PASS_FUNCS_0053;
```

<ins><!-- d3d12-review-inline:begin:output-merger:N-ddi-pass-fields:0:authored:fragment-prefix -->Driver render pass descriptions use CPU descriptor handles for attachments and driver resource handles for resolves.<!-- d3d12-review-inline:end:output-merger:N-ddi-pass-fields:0:authored:fragment-prefix --></ins>

<a id="render-pass-driver-contracts"></a>

<a id="current-render-pass-callback-contracts"></a>

### Render pass DDIs

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_BEGIN_RENDER_PASS_0053 ) (
    D3D12DDI_HCOMMANDLIST hCommandList,
    UINT NumRenderTargets,
    _In_reads_opt_(NumRenderTargets) CONST D3D12DDIARG_RENDER_PASS_RENDER_TARGET_DESC_0053* pRenderTargets,
    _In_opt_ CONST D3D12DDIARG_RENDER_PASS_DEPTH_STENCIL_DESC_0053* pDepthStencil,
    D3D12DDIARG_RENDER_PASS_FLAGS_0053 Flags);

typedef VOID ( APIENTRY* PFND3D12DDI_END_RENDER_PASS_0053 ) (
    D3D12DDI_HCOMMANDLIST hCommandList);
```

<ins><!-- d3d12-review-inline:begin:output-merger:RP-current-role-contract:0:authored:migration-26867e99f0a20d37-0 -->`pfnBeginRenderPass` implements [BeginRenderPass](#beginrenderpass) and `pfnEndRenderPass` implements [EndRenderPass](#endrenderpass). Both receive driver command list handles rather than [runtime bypass](execution.md#work-command-handles) handles.<!-- d3d12-review-inline:end:output-merger:RP-current-role-contract:0:authored:migration-26867e99f0a20d37-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:RP-current-role-contract:1:authored:migration-cdc1db3b4ed08e70-0 -->The runtime may instead emulate the two operations using ordinary binding and access DDIs.<!-- d3d12-review-inline:end:output-merger:RP-current-role-contract:1:authored:migration-cdc1db3b4ed08e70-0 --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:translation -->The runtime may use [ResolveSubresource](resource-operations.md#resolvesubresource) for an `AVERAGE` color resolve when it covers both selected subresources in full and the base resolve produces the requested average.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:translation --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:RP-current-role-contract:2:authored:migration-c0ed906dd337de11-0 -->If recording [fails](execution.md#failed-recording) or is abandoned, the driver may receive no matching `pfnEndRenderPass` call.<!-- d3d12-review-inline:end:output-merger:RP-current-role-contract:2:authored:migration-c0ed906dd337de11-0 --></ins>

<a id="pfnd3d12ddi_begin_render_pass_0053"></a>
<a id="render-pass-driver-begin"></a>

#### <ins><!-- d3d12-review-inline:begin:output-merger:GRI09:0:modified:actor -->Runtime translation<!-- d3d12-review-inline:end:output-merger:GRI09:0:modified:actor --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:destination:0:modified:driver-translation -->The runtime passes `hCommandList`, `NumRenderTargets` and [`Flags`](#d3d12ddiarg-render-pass-flags-0053) to `pfnBeginRenderPass`. The optional inputs [`pRenderTargets`](#d3d12ddiarg-render-pass-render-target-desc-0053) and [`pDepthStencil`](#d3d12ddiarg-render-pass-depth-stencil-desc-0053) must describe all declared render target and depth/stencil views, including resources carried over from a suspended pass.<!-- d3d12-review-inline:end:output-merger:destination:0:modified:driver-translation --></ins>

#### Driver recording and storage

<ins><!-- d3d12-review-inline:begin:output-merger:RP-begin-recording-contract:0:authored:migration-44c3bd18ea8c54c5-0 -->When applying [raster binding compaction](#surfaces-that-beginrenderpass-binds-for-raster), the driver must retain the declarations for surfaces not bound for rasterization.<!-- d3d12-review-inline:end:output-merger:RP-begin-recording-contract:0:authored:migration-44c3bd18ea8c54c5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:RP-begin-recording-contract:2:authored:migration-bfc6aac514d9f4b3-0 -->The driver must copy any attachment descriptions and access headers it needs after `pfnBeginRenderPass` returns. For the nested resolve array, it may either copy the array or retain the `pSubresourceParameters` pointer until the matching `pfnEndRenderPass` returns on a normally completed pass.<!-- d3d12-review-inline:end:output-merger:RP-begin-recording-contract:2:authored:migration-bfc6aac514d9f4b3-0 --></ins>

<a id="pfnd3d12ddi_end_render_pass_0053"></a>
<a id="render-pass-driver-end"></a>

<ins><!-- d3d12-review-inline:begin:output-merger:RP-end-recording-contract:1:authored:migration-ccc791bf6a01d23d-0 -->The driver must not rely on the nested array storage after `pfnEndRenderPass` returns. A failed or abandoned recording does not extend the array lifetime while the driver waits for a matching call.<!-- d3d12-review-inline:end:output-merger:RP-end-recording-contract:1:authored:migration-ccc791bf6a01d23d-0 --></ins>

### Render pass capability reporting

<a id="minimum-driver-ddi-version"></a>

<ins><!-- d3d12-review-inline:begin:output-merger:R-support:9:modified:source-781dd1eb87f93b98-0-0 -->If the device does not support DDI revision `D3D12DDI_SUPPORTED_0101` or later, the runtime translates all render pass operations to other DDIs and reports `TIER_0` to the application, even if the driver reports a higher tier.<!-- d3d12-review-inline:end:output-merger:R-support:9:modified:source-781dd1eb87f93b98-0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:output-merger:R-support:5:authored:source-a790565e72b0267f-0-0 -->The driver reports its [render pass tier](#render-pass-support) to the runtime.<!-- d3d12-review-inline:end:output-merger:R-support:5:authored:source-a790565e72b0267f-0-0 --></ins> <ins><!-- d3d12-review-inline:begin:output-merger:R-support:6:modified:source-6657251fbb7187d6-0-0 -->For DDI revision `D3D12DDI_SUPPORTED_0101` and later, the driver must report at least `TIER_1` if it fills the render pass table and `TIER_0` otherwise. The runtime checks both conditions and fails device creation if a driver claims a higher tier without filling the table.<!-- d3d12-review-inline:end:output-merger:R-support:6:modified:source-6657251fbb7187d6-0-0 --></ins>
