<a id="video-processing"></a>

# Video: processing reference

<ins><!-- d3d12-review-inline:begin:video-processing:introduction:0:authored:model -->Video processing transforms one or more input picture streams into an output stream. For example, a processor can scale a decoded picture, convert its color space or composite it with another input stream.<!-- d3d12-review-inline:end:video-processing:introduction:0:authored:model --></ins>

<ins><!-- d3d12-review-inline:begin:video-process:N-entry:0:authored:migration-05ae9c3d48234999-0 -->A processor fixes the input and output
stream descriptions. Each processing call supplies the current surfaces,
reference surfaces and operation arguments. Capability results apply to the
queried format, color space, size, field, stereo and rate combination, not to
arbitrary combinations of individually reported features.<!-- d3d12-review-inline:end:video-process:N-entry:0:authored:migration-05ae9c3d48234999-0 --></ins>

<a id="process-model"></a>

## Processing model and common contracts

<a id="processing-model-and-shared-contracts"></a>

<ins><!-- d3d12-review-inline:begin:video-process:N-route:2:authored:migration-3146418e9760fe45-0 -->Processing uses a command list and allocator of type
`D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS`, submitted to a queue of that type.
Recording and submission must use compatible device/node associations for
the processor, list, allocator, queue and picture resource objects. See [creation](execution.md#creation) and [submission validation](execution.md#validation).<!-- d3d12-review-inline:end:video-process:N-route:2:authored:migration-3146418e9760fe45-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-process:N-route:3:authored:migration-83b9de45b66c0c81-0 -->The processor is an `ID3D12Pageable` object.
The application must keep its processor and all referenced resources [alive](execution.md#lifetime) for every recorded use that will execute,
including uses in unsubmitted recordings, and until the corresponding GPU
uses [finish](execution.md#completion-lifetime). Residency for GPU use follows
the [video resource contract](video.md#video-resource-contract).
CPU argument structures and arrays are recording inputs. See the
[nested CPU pointer qualification](#process-nested-arrays) for their
unresolved retention and null-array behavior.<!-- d3d12-review-inline:end:video-process:N-route:3:authored:migration-83b9de45b66c0c81-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:23:modified:frames -->Processing reads current and reference pictures and writes output pictures.
The corresponding legacy states are `D3D12_RESOURCE_STATE_VIDEO_PROCESS_READ`
and `D3D12_RESOURCE_STATE_VIDEO_PROCESS_WRITE`. See
[Enhanced process barriers](synchronization.md#process-enhanced-barrier) for access and layouts
and [Legacy process barriers](synchronization.md#process-resource-barrier) for transitions.
The application supplies resource transitions and cross-queue synchronization
for [processing calls](#process-frames). See
[Queue waits](execution.md#queue-waits) for ordering with decode, graphics,
compute or another queue.<!-- d3d12-review-inline:end:video-processing:retailvideo621:23:modified:frames --></ins>

<ins><!-- d3d12-review-inline:begin:video-process:N-route:5:authored:migration-5a95f5fe1ba0f959-0 -->See [SetPredication](counters-queries-and-predication.md#videoprocess-setpredication) and [video processing predication policies](counters-queries-and-predication.md#predication-operation-matrix). See [Process queries](counters-queries-and-predication.md#videoprocess-beginquery) and [ResolveQueryData](counters-queries-and-predication.md#videoprocess-resolvequerydata).<!-- d3d12-review-inline:end:video-process:N-route:5:authored:migration-5a95f5fe1ba0f959-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-process:D162-reference-only-dpb-processing-forward:0:authored:migration-6331d25699e9e27f-0 -->Video processing can downscale reference-only encoder DPB pictures for lower-resolution frame analysis when [`D3D12_VIDEO_SCALE_SUPPORT_FLAG_DPB_ENCODER_RESOURCES`](video.md#d3d12-video-scale-support-flags) is supported. See [Reference-only DPB scaling](#source-s08-032) for restrictions, including the unresolved destination extent. Readable reconstructed textures use the ordinary processing path.<!-- d3d12-review-inline:end:video-process:D162-reference-only-dpb-processing-forward:0:authored:migration-6331d25699e9e27f-0 --></ins>

<a id="process-discovery"></a>

## Capability queries

<ins><!-- d3d12-review-inline:begin:video-process:N-query-protocol:0:authored:migration-4192c9f0f19ff45b-0 -->See
[`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support)
for the query protocol and return values. For each processing case below,
`FeatureSupportDataSize` must equal `sizeof` the named payload. Initialize its
input fields before the call. Inspect output fields only on success.
`NodeIndex` is a zero-based node index, whereas the processor size queries and
creation take a `NodeMask`. A successful query does not itself mean that the
requested processing operation is supported.<!-- d3d12-review-inline:end:video-process:N-query-protocol:0:authored:migration-4192c9f0f19ff45b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:26:modified:queries -->These cases use fixed-size payloads. Each processor size query takes an input array of exactly `NumInputStreamDescs` descriptions and reports allocation sizes.<!-- d3d12-review-inline:end:video-processing:retailvideo621:26:modified:queries --></ins>

<!-- d3d12-review-alert:begin:video-processing:retailvideo621:27:modified:queries -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | `D3D12_FEATURE_VIDEO` case | Value | Payload |
> |---|---|---|
> | `D3D12_FEATURE_VIDEO_PROCESS_SUPPORT` | 5 | [`D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT`](#d3d12-feature-data-video-process-support) |
> | `D3D12_FEATURE_VIDEO_PROCESS_MAX_INPUT_STREAMS` | 6 | [`D3D12_FEATURE_DATA_VIDEO_PROCESS_MAX_INPUT_STREAMS`](#d3d12-feature-data-video-process-max-input-streams) |
> | `D3D12_FEATURE_VIDEO_PROCESS_REFERENCE_INFO` | 7 | [`D3D12_FEATURE_DATA_VIDEO_PROCESS_REFERENCE_INFO`](#d3d12-feature-data-video-process-reference-info) |
> | `D3D12_FEATURE_VIDEO_PROCESSOR_SIZE` | 9 | [`D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE`](#d3d12-feature-data-video-processor-size) |
> | `D3D12_FEATURE_VIDEO_PROCESSOR_SIZE1` | 32 | [`D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE1`](#d3d12-feature-data-video-processor-size1) |
> | `D3D12_FEATURE_VIDEO_PROCESS_SUPPORT1` | 53 | [`D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT1`](#d3d12-feature-data-video-process-support1) |
> | `D3D12_FEATURE_VIDEO_PROCESSOR_SIZE2` | 54 | [`D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE2`](#d3d12-feature-data-video-processor-size2) |

<!-- d3d12-review-alert:end:video-processing:retailvideo621:27:modified:queries -->

<ins><!-- d3d12-review-inline:begin:video-process:N-query-tuple:0:authored:migration-e0afe79f6d4d8cdd-0 -->For `PROCESS_SUPPORT` and `PROCESS_SUPPORT1`, the `SUPPORTED` bit in `SupportFlags` establishes support for the queried conversion tuple.
`ScaleSupport.OutputSizeRange` and its flags constrain output sizes. Supported filter bits and `FilterRangeSupport` constrain enabled filters and their levels.
`PROCESS_MAX_INPUT_STREAMS` limits simultaneously enabled streams on the node.
`PROCESS_REFERENCE_INFO` determines the processor's past and future reference requirements.<!-- d3d12-review-inline:end:video-process:N-query-tuple:0:authored:migration-e0afe79f6d4d8cdd-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:requirements-20261218:0:modified:query-results -->The runtime returns `E_INVALIDARG` for an invalid node index or malformed query input. For conversion queries, an unsupported input or output format can instead produce `S_OK` with the `SUPPORTED` bit clear. Invalid support masks or invalid scaling data returned for a supported conversion can cause the runtime to return `DXGI_ERROR_DRIVER_INTERNAL_ERROR`.<!-- d3d12-review-inline:end:video-processing:requirements-20261218:0:modified:query-results --></ins>

<a id="process-query-payloads"></a>

<a id="processing-query-payload-reference"></a>

## <ins><!-- d3d12-review-inline:begin:video-processing:architecture:1:modified:payloads -->Conversion support and input stream limit<!-- d3d12-review-inline:end:video-processing:architecture:1:modified:payloads --></ins>

<ins><!-- d3d12-review-inline:begin:video-process:N-array-constants:0:authored:migration-c35064a66af9dabe-0 -->`D3D12_VIDEO_PROCESS_STEREO_VIEWS` is 2 and
`D3D12_VIDEO_PROCESS_MAX_FILTERS` is 32. The 32-element filter arrays reserve
positions beyond the eight defined filter indices.<!-- d3d12-review-inline:end:video-process:N-array-constants:0:authored:migration-c35064a66af9dabe-0 --></ins>

<a id="d3d12-feature-data-video-process-support"></a>

### D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT

Provides data for calls to [ID3D12VideoDevice::CheckFeatureSupport](video.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_PROCESS_SUPPORT](#process-discovery).

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT
{
    UINT NodeIndex;                                                                         // input
    D3D12_VIDEO_SAMPLE InputSample;                                                         // input
    D3D12_VIDEO_FIELD_TYPE InputFieldType;                                                  // input
    D3D12_VIDEO_FRAME_STEREO_FORMAT InputStereoFormat;                                      // input
    DXGI_RATIONAL InputFrameRate;                                                           // input
    D3D12_VIDEO_FORMAT OutputFormat;                                                        // input
    D3D12_VIDEO_FRAME_STEREO_FORMAT OutputStereoFormat;                                     // input
    DXGI_RATIONAL OutputFrameRate;                                                          // input
    D3D12_VIDEO_PROCESS_SUPPORT_FLAGS SupportFlags;                                         // output
    D3D12_VIDEO_SCALE_SUPPORT ScaleSupport;                                                 // output
    D3D12_VIDEO_PROCESS_FEATURE_FLAGS FeatureSupport;                                       // output
    D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS DeinterlaceSupport;                               // output
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS AutoProcessingSupport;                        // output
    D3D12_VIDEO_PROCESS_FILTER_FLAGS FilterSupport;                                         // output
    D3D12_VIDEO_PROCESS_FILTER_RANGE FilterRangeSupport[D3D12_VIDEO_PROCESS_MAX_FILTERS];   // output
} D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT;
```

#### Members

`NodeIndex`

[in] An integer indicating which physical adapter of the device the operation applies to, in a multi-adapter operation.

`InputSample`

[in] A [D3D12_VIDEO_SAMPLE](video.md#d3d12-video-sample) structure defining the width, height, and format of the input sample.

`InputFieldType`

[in] A member of the [D3D12_VIDEO_FIELD_TYPE](#d3d12-video-field-type) enumeration specifying the interlaced field type of the input sample.

`InputStereoFormat`

[in] A member of the [D3D12_VIDEO_FRAME_STEREO_FORMAT](#d3d12-video-frame-stereo-format) enumeration specifying the stereo format of the input sample.

`InputFrameRate`

[in] The input frame rate.

`OutputFormat`

[in] A [D3D12_VIDEO_FORMAT](video.md#d3d12-video-format) structure specifying the output DXGI format and color space.

`OutputStereoFormat`

[in] A member of the [D3D12_VIDEO_FRAME_STEREO_FORMAT](#d3d12-video-frame-stereo-format) enumeration specifying the stereo format of the output.

`OutputFrameRate`

[in] The output frame rate.

`SupportFlags`

[out] A member of the [D3D12_VIDEO_PROCESS_SUPPORT_FLAGS](#d3d12-video-process-support-flags) indicating whether the requested format and colorspace conversion is supported.

`ScaleSupport`

[out] A [D3D12_VIDEO_SCALE_SUPPORT](video.md#d3d12-video-scale-support) structure specifying the supported scaling capabilities.

`FeatureSupport`

[out] A bitwise OR combination of values from the [D3D12_VIDEO_PROCESS_FEATURE_FLAGS](#d3d12-video-process-feature-flags) enumeration specifying the supported video processing features.

`DeinterlaceSupport`

[out] A member of the [D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS](#d3d12-video-process-deinterlace-flags) enumeration specifying the supported deinterlacing capabilities.

`AutoProcessingSupport`

[out] A member of the [D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS](#d3d12-video-process-auto-processing-flags) specifying the supported automatic processing capabilities.

`FilterSupport`

[out] A bitwise OR combination of values from the [D3D12_VIDEO_PROCESS_FILTER_FLAGS](#d3d12-video-process-filter-flags) enumeration specifying the supported video filtering features.

`FilterRangeSupport`

[out] An array of [D3D12_VIDEO_PROCESS_FILTER_RANGE](#d3d12-video-process-filter-range) structures representing the filter range values.<ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_feature_data_video_process_support-members:29:occurrence:60c2706a67fd-1 --> The filter range list is embedded in this structure.<!-- d3d12-review-inline:end:video-process:P-d3d12_feature_data_video_process_support-members:29:occurrence:60c2706a67fd-1 --></ins>

<a id="d3d12-feature-data-video-process-support1"></a>

### D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT1

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:28:authored:queries -->Query: `D3D12_FEATURE_VIDEO_PROCESS_SUPPORT1` (53) with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support). All members except `SupportLUT` have the meanings and directions defined by [D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT](#d3d12-feature-data-video-process-support).<!-- d3d12-review-inline:end:video-processing:retailvideo621:28:authored:queries --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT1
{
    UINT NodeIndex;
    D3D12_VIDEO_SAMPLE InputSample;
    D3D12_VIDEO_FIELD_TYPE InputFieldType;
    D3D12_VIDEO_FRAME_STEREO_FORMAT InputStereoFormat;
    DXGI_RATIONAL InputFrameRate;
    D3D12_VIDEO_FORMAT OutputFormat;
    D3D12_VIDEO_FRAME_STEREO_FORMAT OutputStereoFormat;
    DXGI_RATIONAL OutputFrameRate;
    D3D12_VIDEO_PROCESS_SUPPORT_FLAGS SupportFlags;
    D3D12_VIDEO_SCALE_SUPPORT ScaleSupport;
    D3D12_VIDEO_PROCESS_FEATURE_FLAGS FeatureSupport;
    D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS DeinterlaceSupport;
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS AutoProcessingSupport;
    D3D12_VIDEO_PROCESS_FILTER_FLAGS FilterSupport;
    D3D12_VIDEO_PROCESS_FILTER_RANGE FilterRangeSupport[32];
    D3D12_VIDEO_PROCESS_LUT_SUPPORT SupportLUT;
} D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT1;
```

#### Members

[`SupportLUT`](#d3d12-video-process-lut-support)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:29:authored:queries -->[in, out] Lookup table (LUT) formats, output color space and support for this conversion. The driver reports LUT support only for `InputSample.Format.ColorSpace` equal to `DXGI_COLOR_SPACE_CUSTOM`. A successful query indicates LUT support for the selected configuration only if `SupportFlags` and `SupportLUT.Flags` both include `SUPPORTED` and the reported cube sizes and interpolation modes include the selected values.<!-- d3d12-review-inline:end:video-processing:retailvideo621:29:authored:queries --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:26:authored:revision -->The runtime can leave LUT outputs unchanged when it queries only the base conversion or encounters an unsupported format. Initializing `SupportLUT.Flags` to `D3D12_VIDEO_PROCESS_LUT_SUPPORT_FLAG_NONE` before the call prevents a stale support indication.<!-- d3d12-review-inline:end:video-processing:destination-20261218:26:authored:revision --></ins>

<a id="d3d12-video-process-lut-support"></a>

### D3D12_VIDEO_PROCESS_LUT_SUPPORT

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:30:authored:queries -->The `SupportLUT` member of [D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT1](#d3d12-feature-data-video-process-support1) describes the LUT capabilities for one processing configuration.<!-- d3d12-review-inline:end:video-processing:retailvideo621:30:authored:queries --></ins>

```cpp
typedef enum D3D12_VIDEO_PROCESS_LUT_SUPPORT_FLAGS
{
    D3D12_VIDEO_PROCESS_LUT_SUPPORT_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_LUT_SUPPORT_FLAG_SUPPORTED = 0x1,
    D3D12_VIDEO_PROCESS_LUT_SUPPORT_FLAG_1DLUT_SPACING_CURVE = 0x2,
    D3D12_VIDEO_PROCESS_LUT_SUPPORT_FLAG_1DLUT_NON_MONOTONICALLY_INCREASING_CURVE = 0x4,
} D3D12_VIDEO_PROCESS_LUT_SUPPORT_FLAGS;

typedef enum D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE
{
    D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_TRILINEAR = 0,
    D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_TETRAHEDRAL = 1,
} D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE;

typedef enum D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION
{
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_17x17x17 = 0,
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_33x33x33 = 1,
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_45x45x45 = 2,
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_65x65x65 = 3,
} D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION;

typedef enum D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_SUPPORT_FLAGS
{
    D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_SUPPORT_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_SUPPORT_FLAG_TRILINEAR = (1 << D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_TRILINEAR),
    D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_SUPPORT_FLAG_TETRAHEDRAL = (1 << D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_TETRAHEDRAL),
} D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_SUPPORT_FLAGS;

typedef enum D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_SUPPORT_FLAGS
{
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_SUPPORT_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_SUPPORT_FLAG_17x17x17 = (1 << D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_17x17x17),
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_SUPPORT_FLAG_33x33x33 = (1 << D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_33x33x33),
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_SUPPORT_FLAG_45x45x45 = (1 << D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_45x45x45),
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_SUPPORT_FLAG_65x65x65 = (1 << D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_65x65x65),
} D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_SUPPORT_FLAGS;

typedef struct D3D12_VIDEO_PROCESS_LUT_SUPPORT
{
    DXGI_FORMAT Format1DLUT;
    DXGI_FORMAT Format3DLUT;
    DXGI_COLOR_SPACE_TYPE ColorSpace3DLUTOutput;
    D3D12_VIDEO_PROCESS_LUT_SUPPORT_FLAGS Flags;
    UINT Native1DLUTSize;
    D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_SUPPORT_FLAGS Interpolation3DLUTFlags;
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_SUPPORT_FLAGS Dimension3DLUTFlags;
} D3D12_VIDEO_PROCESS_LUT_SUPPORT;
```

#### Members

`Format1DLUT`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:31:authored:queries -->[in] Format of the 1D table.<!-- d3d12-review-inline:end:video-processing:retailvideo621:31:authored:queries --></ins>

`Format3DLUT`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:32:authored:queries -->[in] Format of the 3D table.<!-- d3d12-review-inline:end:video-processing:retailvideo621:32:authored:queries --></ins>

`ColorSpace3DLUTOutput`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:33:authored:queries -->[in] Color space produced by the 3D table, before blending or output conversion.<!-- d3d12-review-inline:end:video-processing:retailvideo621:33:authored:queries --></ins>

`Flags`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:34:authored:queries -->[out] `SUPPORTED` indicates support for the compound transform. `1DLUT_SPACING_CURVE` permits a custom input spacing curve. `1DLUT_NON_MONOTONICALLY_INCREASING_CURVE` permits 1D curves that do not increase monotonically.<!-- d3d12-review-inline:end:video-processing:retailvideo621:34:authored:queries --></ins>

`Native1DLUTSize`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:35:authored:queries -->[out] Required width of the 1D table when supported.<!-- d3d12-review-inline:end:video-processing:retailvideo621:35:authored:queries --></ins>

`Interpolation3DLUTFlags`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:36:authored:queries -->[out] Supported interpolation modes. Bit `1 << Interpolation3DLUT` corresponds to the selected mode.<!-- d3d12-review-inline:end:video-processing:retailvideo621:36:authored:queries --></ins>

`Dimension3DLUTFlags`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:37:authored:queries -->[out] Supported cube sizes. Bit `1 << Dimension3DLUT` corresponds to the selected dimension.<!-- d3d12-review-inline:end:video-processing:retailvideo621:37:authored:queries --></ins>

<a id="d3d12-feature-data-video-process-max-input-streams"></a>

### D3D12_FEATURE_DATA_VIDEO_PROCESS_MAX_INPUT_STREAMS

Provides data for calls to [ID3D12VideoDevice::CheckFeatureSupport](video.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_PROCESS_MAX_INPUT_STREAMS](#process-discovery). Retrieves the maximum number of enabled input streams supported by the video processor.

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_PROCESS_MAX_INPUT_STREAMS
{
    UINT NodeIndex;                                             // input
    UINT MaxInputStreams;                                       // output
} D3D12_FEATURE_DATA_VIDEO_PROCESS_MAX_INPUT_STREAMS;
```

#### Members

`NodeIndex`

[in] An integer indicating which physical adapter of the device the operation applies to, in a multi-adapter operation.

`MaxInputStreams`

[out] The maximum number of streams that can be enabled for the video processor at the same time.

<a id="process-capability-types"></a>

## Capability and option values

<a id="d3d12-video-field-type"></a>

### D3D12_VIDEO_FIELD_TYPE

Specifies how a video frame is interlaced.

```cpp
typedef enum D3D12_VIDEO_FIELD_TYPE
{
    D3D12_VIDEO_FIELD_TYPE_NONE = 0,
    D3D12_VIDEO_FIELD_TYPE_INTERLACED_TOP_FIELD_FIRST = 1,
    D3D12_VIDEO_FIELD_TYPE_INTERLACED_BOTTOM_FIELD_FIRST = 2,
} D3D12_VIDEO_FIELD_TYPE;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_FIELD_TYPE_NONE` | The frame is progressive. |
| `D3D12_VIDEO_FIELD_TYPE_INTERLACED_TOP_FIELD_FIRST` | The frame is interlaced. The top field of each frame is displayed first. |
| `D3D12_VIDEO_FIELD_TYPE_INTERLACED_BOTTOM_FIELD_FIRST` | The frame is interlaced. The bottom field of each frame is displayed first. |

<a id="d3d12-video-frame-stereo-format"></a>

### D3D12_VIDEO_FRAME_STEREO_FORMAT

Defines the layout in memory of a stereo 3D video frame. All drivers that support stereo must support all of the defined formats.

```cpp
typedef enum D3D12_VIDEO_FRAME_STEREO_FORMAT
{
    D3D12_VIDEO_FRAME_STEREO_FORMAT_NONE = 0,
    D3D12_VIDEO_FRAME_STEREO_FORMAT_MONO = 1,
    D3D12_VIDEO_FRAME_STEREO_FORMAT_HORIZONTAL = 2,
    D3D12_VIDEO_FRAME_STEREO_FORMAT_VERTICAL = 3,
    D3D12_VIDEO_FRAME_STEREO_FORMAT_SEPARATE = 4,
} D3D12_VIDEO_FRAME_STEREO_FORMAT;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_FRAME_STEREO_FORMAT_NONE` | No stereo format is specified. |
| `D3D12_VIDEO_FRAME_STEREO_FORMAT_MONO` | <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:48:modified:revision -->The sample does not contain stereo data.<!-- d3d12-review-inline:end:video-processing:destination-20261218:48:modified:revision --></ins> |
| `D3D12_VIDEO_FRAME_STEREO_FORMAT_HORIZONTAL` | <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:49:modified:revision -->Frame 0 and frame 1 are packed side-by-side, with frame 0 on the left and frame 1 on the right.<!-- d3d12-review-inline:end:video-processing:destination-20261218:49:modified:revision --></ins> |
| `D3D12_VIDEO_FRAME_STEREO_FORMAT_VERTICAL` | <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:50:modified:revision -->Frame 0 and frame 1 are packed top-to-bottom, with frame 0 at the top and frame 1 at the bottom.<!-- d3d12-review-inline:end:video-processing:destination-20261218:50:modified:revision --></ins> |
| `D3D12_VIDEO_FRAME_STEREO_FORMAT_SEPARATE` | Frame 0 and frame 1 are placed in separate resources |

<a id="d3d12-video-process-support-flags"></a>

### D3D12_VIDEO_PROCESS_SUPPORT_FLAGS

Specifies whether a video format and colorspace conversion operation is supported.

```cpp
typedef enum D3D12_VIDEO_PROCESS_SUPPORT_FLAGS
{
    D3D12_VIDEO_PROCESS_SUPPORT_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_SUPPORT_FLAG_SUPPORTED = 0x1,

} D3D12_VIDEO_PROCESS_SUPPORT_FLAGS;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_PROCESS_SUPPORT_FLAG_NONE` | The conversion from the source format and colorspace to destination format and colorspace is not supported. |
| `D3D12_VIDEO_PROCESS_SUPPORT_FLAG_SUPPORTED` | The conversion from the source format and colorspace to destination format and colorspace is supported. |

#### Remarks

This enumeration is used by the [D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT](#d3d12-feature-data-video-process-support) structure.

<a id="d3d12-video-process-feature-flags"></a>

### D3D12_VIDEO_PROCESS_FEATURE_FLAGS

Specifies the features that a video processor can support.

```cpp
typedef enum D3D12_VIDEO_PROCESS_FEATURE_FLAGS
{
    D3D12_VIDEO_PROCESS_FEATURE_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_FEATURE_FLAG_ALPHA_FILL = 0x1,
    D3D12_VIDEO_PROCESS_FEATURE_FLAG_LUMA_KEY = 0x2,
    D3D12_VIDEO_PROCESS_FEATURE_FLAG_STEREO = 0x4,
    D3D12_VIDEO_PROCESS_FEATURE_FLAG_ROTATION = 0x8,
    D3D12_VIDEO_PROCESS_FEATURE_FLAG_FLIP = 0x10,
    D3D12_VIDEO_PROCESS_FEATURE_FLAG_ALPHA_BLENDING = 0x20,
    D3D12_VIDEO_PROCESS_FEATURE_FLAG_PIXEL_ASPECT_RATIO = 0x40,

} D3D12_VIDEO_PROCESS_FEATURE_FLAGS;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_PROCESS_FEATURE_FLAG_NONE` | No features are supported. |
| `D3D12_VIDEO_PROCESS_FEATURE_FLAG_ALPHA_FILL` | The video processor can set alpha values on the output pixels. The alpha fill mode is used in [D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC](#d3d12-video-process-output-stream-desc). <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:51:modified:revision -->See [alpha fill mode support](#d3d12-video-process-alpha-fill-mode).<!-- d3d12-review-inline:end:video-processing:destination-20261218:51:modified:revision --></ins> |
| `D3D12_VIDEO_PROCESS_FEATURE_FLAG_LUMA_KEY` | The video processor can perform luma keying. Luma keying is configured via the <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:52:modified:revision -->**LumaKey** member of the [D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC](#d3d12-video-process-input-stream-desc)<!-- d3d12-review-inline:end:video-processing:destination-20261218:52:modified:revision --></ins> structure. For more information see [D3D12_VIDEO_PROCESS_LUMA_KEY](#d3d12-video-process-luma-key). |
| `D3D12_VIDEO_PROCESS_FEATURE_FLAG_STEREO` | The video processor can support 3D stereo video. For more information, see [D3D12_VIDEO_FRAME_STEREO_FORMAT](#d3d12-video-frame-stereo-format). All drivers setting this capability must support the following stereo formats: <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:53:modified:revision -->D3D12\_VIDEO\_FRAME\_STEREO\_FORMAT\_HORIZONTAL, D3D12\_VIDEO\_FRAME\_STEREO\_FORMAT\_VERTICAL, and D3D12\_VIDEO\_FRAME\_STEREO\_FORMAT\_SEPARATE<!-- d3d12-review-inline:end:video-processing:destination-20261218:53:modified:revision --></ins>. |
| `D3D12_VIDEO_PROCESS_FEATURE_FLAG_ROTATION` | The driver can rotate the input data either 90, 180, or 270 degrees clockwise as part of the video processing operation. |
| `D3D12_VIDEO_PROCESS_FEATURE_FLAG_FLIP` | The driver can flip the input data horizontally or vertically, together or separately with a video rotation operation. |
| `D3D12_VIDEO_PROCESS_FEATURE_FLAG_ALPHA_BLENDING` | Alpha blending and a planar alpha may be set in the **AlphaBlending** member of the [D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS](#d3d12-video-process-input-stream-arguments) structure. For more information see [D3D12_VIDEO_PROCESS_ALPHA_BLENDING](#d3d12-video-process-alpha-blending). |
| `D3D12_VIDEO_PROCESS_FEATURE_FLAG_PIXEL_ASPECT_RATIO` | The driver supports changing the pixel aspect ratio. If the driver does not report this capability, then the **SourceAspectRatio** and **DestinationAspectRatio** members of <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:54:modified:revision -->[D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC](#d3d12-video-process-input-stream-desc)<!-- d3d12-review-inline:end:video-processing:destination-20261218:54:modified:revision --></ins> structure must indicate a 1:1 aspect ratio. |

<ins><!-- d3d12-review-inline:begin:video-process:N-feature-qualification:0:authored:migration-d641ac09f5e282e5-0 -->**Aspect-ratio qualification:** When PIXEL_ASPECT_RATIO is unavailable, the
inspected creation validation compares the source and destination rational
fields for equality. That check does not establish that arbitrary equal
non-unit ratios are universally legal. The published 1:1 restriction does not
further define 1:1 or rational equivalence.<!-- d3d12-review-inline:end:video-process:N-feature-qualification:0:authored:migration-d641ac09f5e282e5-0 --></ins>

<a id="d3d12-video-process-filter"></a>

### D3D12_VIDEO_PROCESS_FILTER

<ins><!-- d3d12-review-inline:begin:video-process:N-filter-index:0:authored:migration-aa94ba5d65dab672-0 -->The filter enumeration supplies zero-based indices for the filter level and
filter range arrays. The corresponding filter flag is `1 << filter_index`.<!-- d3d12-review-inline:end:video-process:N-filter-index:0:authored:migration-aa94ba5d65dab672-0 --></ins>

```cpp
typedef enum  D3D12_VIDEO_PROCESS_FILTER
{
    D3D12_VIDEO_PROCESS_FILTER_BRIGHTNESS = 0,
    D3D12_VIDEO_PROCESS_FILTER_CONTRAST = 1,
    D3D12_VIDEO_PROCESS_FILTER_HUE = 2,
    D3D12_VIDEO_PROCESS_FILTER_SATURATION = 3,
    D3D12_VIDEO_PROCESS_FILTER_NOISE_REDUCTION = 4,
    D3D12_VIDEO_PROCESS_FILTER_EDGE_ENHANCEMENT = 5,
    D3D12_VIDEO_PROCESS_FILTER_ANAMORPHIC_SCALING = 6,
    D3D12_VIDEO_PROCESS_FILTER_STEREO_ADJUSTMENT = 7,
} D3D12_VIDEO_PROCESS_FILTER;
```

<a id="d3d12-video-process-filter-flags"></a>

### D3D12_VIDEO_PROCESS_FILTER_FLAGS

Specifies support for the image filters.

```cpp
typedef enum  D3D12_VIDEO_PROCESS_FILTER_FLAGS
{
    D3D12_VIDEO_PROCESS_FILTER_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_FILTER_FLAG_BRIGHTNESS = (1 << D3D12_VIDEO_PROCESS_FILTER_BRIGHTNESS),
    D3D12_VIDEO_PROCESS_FILTER_FLAG_CONTRAST = (1 << D3D12_VIDEO_PROCESS_FILTER_CONTRAST),
    D3D12_VIDEO_PROCESS_FILTER_FLAG_HUE = (1 << D3D12_VIDEO_PROCESS_FILTER_HUE),
    D3D12_VIDEO_PROCESS_FILTER_FLAG_SATURATION = (1 << D3D12_VIDEO_PROCESS_FILTER_SATURATION),
    D3D12_VIDEO_PROCESS_FILTER_FLAG_NOISE_REDUCTION = (1 << D3D12_VIDEO_PROCESS_FILTER_NOISE_REDUCTION),
    D3D12_VIDEO_PROCESS_FILTER_FLAG_EDGE_ENHANCEMENT = (1 << D3D12_VIDEO_PROCESS_FILTER_EDGE_ENHANCEMENT),
    D3D12_VIDEO_PROCESS_FILTER_FLAG_ANAMORPHIC_SCALING = (1 << D3D12_VIDEO_PROCESS_FILTER_ANAMORPHIC_SCALING),
    D3D12_VIDEO_PROCESS_FILTER_FLAG_STEREO_ADJUSTMENT = (1 << D3D12_VIDEO_PROCESS_FILTER_STEREO_ADJUSTMENT),

} D3D12_VIDEO_PROCESS_FILTER_FLAGS;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_PROCESS_FILTER_FLAG_NONE` | The video processor doesn't support any filters. |
| `D3D12_VIDEO_PROCESS_FILTER_FLAG_BRIGHTNESS` | The video processor can adjust the brightness level. |
| `D3D12_VIDEO_PROCESS_FILTER_FLAG_CONTRAST` | The video processor can adjust the contrast level. |
| `D3D12_VIDEO_PROCESS_FILTER_FLAG_HUE` | The video processor can adjust hue. |
| `D3D12_VIDEO_PROCESS_FILTER_FLAG_SATURATION` | The video processor can adjust the saturation level. |
| `D3D12_VIDEO_PROCESS_FILTER_FLAG_NOISE_REDUCTION` | The video processor can perform noise reduction. |
| `D3D12_VIDEO_PROCESS_FILTER_FLAG_EDGE_ENHANCEMENT` | The video processor can perform edge enhancement. |
| `D3D12_VIDEO_PROCESS_FILTER_FLAG_ANAMORPHIC_SCALING` | The video processor can perform anamorphic scaling. Anamorphic scaling can be used to stretch 4:3 content to a widescreen 16:9 aspect ratio. |
| `D3D12_VIDEO_PROCESS_FILTER_FLAG_STEREO_ADJUSTMENT` | For stereo 3D video, the video processor can adjust the offset between the left and right views, allowing the user to reduce potential eye strain. |

#### Remarks

See [D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC](#d3d12-video-process-input-stream-desc).

<a id="d3d12-video-process-filter-range"></a>

### D3D12_VIDEO_PROCESS_FILTER_RANGE

Defines the range of supported values for an image filter.

```cpp
typedef struct D3D12_VIDEO_PROCESS_FILTER_RANGE
{
    INT   Minimum;
    INT   Maximum;
    INT   Default;
    FLOAT Multiplier;
} D3D12_VIDEO_PROCESS_FILTER_RANGE;
```

#### Members

`Minimum`

The minimum value of the filter.

`Maximum`

The maximum value of the filter.

`Default`

The default value of the filter.

`Multiplier`

A multiplier. Use the following formula to translate the filter setting into the actual filter value:

`Actual Value = Set Value × Multiplier.`

#### Remarks

The multiplier enables the filter range to have a fractional step value. For example, a hue filter might have an actual range of [–180.0 ... +180.0] with a step size of 0.25. The device would report the following range and multiplier:

- Minimum: –720
- Maximum: +720
- Multiplier: 0.25

In this case, a filter value of 2 would be interpreted by the device as 0.50 (or 2 × 0.25).

The device should use a multiplier that can be represented exactly as a base-2 fraction.

<a id="d3d12-video-process-auto-processing-flags"></a>

### D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS

Specifies the automatic processing features that a video processor can support.

```cpp
typedef enum D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS
{
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_DENOISE = 0x01,
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_DERINGING = 0x02,
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_EDGE_ENHANCEMENT = 0x04,
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_COLOR_CORRECTION = 0x08,
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_FLESH_TONE_MAPPING = 0x10,
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_IMAGE_STABILIZATION = 0x20,
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_SUPER_RESOLUTION = 0x40,
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_ANAMORPHIC_SCALING = 0x80,
    D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_CUSTOM = 0x80000000,

} D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_NONE` | No automatic processing features are supported. |
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_DENOISE` | Denoise is supported. |
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_DERINGING` | Deringing is supported. |
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_EDGE_ENHANCEMENT` | Edge enhancement is supported. |
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_COLOR_CORRECTION` | Color correction is supported. |
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_FLESH_TONE_MAPPING` | Flesh tone mapping is supported. |
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_IMAGE_STABILIZATION` | Image stabilization is supported. |
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_SUPER_RESOLUTION` | Enhanced image resolution is supported. |
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_ANAMORPHIC_SCALING` | Anamorphic scaling is supported. |
| `D3D12_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_CUSTOM` | Additional processing features, not described by the other flags, are available. |

#### Remarks

This enumeration is used by the [D3D12_FEATURE_DATA_VIDEO_PROCESS_SUPPORT](#d3d12-feature-data-video-process-support) structure.

<a id="d3d12-feature-data-video-process-reference-info"></a>

### D3D12_FEATURE_DATA_VIDEO_PROCESS_REFERENCE_INFO

Provides data for calls to [ID3D12VideoDevice::CheckFeatureSupport](video.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_PROCESS_REFERENCE_INFO](#process-discovery). Retrieves the number of past and future reference frames required for the specified deinterlace mode, filter, rate conversion, or auto processing features.

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_PROCESS_REFERENCE_INFO
{
    UINT NodeIndex;                                             // input
    D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS DeinterlaceMode;      // input
    D3D12_VIDEO_PROCESS_FILTER_FLAGS Filters;                   // input
    D3D12_VIDEO_PROCESS_FEATURE_FLAGS FeatureSupport;           // input
    DXGI_RATIONAL InputFrameRate;                               // input
    DXGI_RATIONAL OutputFrameRate;                              // input
    BOOL EnableAutoProcessing;                                  // input
    UINT PastFrames;                                            // output
    UINT FutureFrames;                                          // output
} D3D12_FEATURE_DATA_VIDEO_PROCESS_REFERENCE_INFO;
```

#### Members

`NodeIndex`

[in] An integer indicating which physical adapter of the device the operation applies to, in a multi-adapter operation.

`DeinterlaceMode`

[in] A member of the [D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS](#d3d12-video-process-deinterlace-flags) enumeration specifying the deinterlacing mode for which the required past and future reference frame counts are retrieved.

`Filters`

[in] A bitwise OR combination of values from the [D3D12_VIDEO_PROCESS_FILTER_FLAGS](#d3d12-video-process-filter-flags) enumeration specifying the filters for which the required past and future reference frame counts are retrieved.

`FeatureSupport`

[in] A bitwise OR combination of values from the [D3D12_VIDEO_PROCESS_FEATURE_FLAGS](#d3d12-video-process-feature-flags) enumeration specifying the features for which the required past and future reference frame counts are retrieved.

`InputFrameRate`

[in] The input frame rate of the stream for which the required past and future reference frame counts are retrieved.

`OutputFrameRate`

[in] The output frame rate of the stream for which the required past and future reference frame counts are retrieved.

`EnableAutoProcessing`

[in] True if autoprocessing will be used; otherwise, false.

`PastFrames`

[out] The number of past frames required to support the specified processing features.

`FutureFrames`

[out] The number of future frames required to support the specified processing features.

<a id="d3d12-video-process-deinterlace-flags"></a>

### D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS

Specifies the deinterlacing video processor capabilities.

```cpp
typedef enum D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS
{
    D3D12_VIDEO_PROCESS_DEINTERLACE_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_DEINTERLACE_FLAG_BOB = 0x1,
    D3D12_VIDEO_PROCESS_DEINTERLACE_FLAG_CUSTOM = 0x80000000,

} D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_PROCESS_DEINTERLACE_FLAG_NONE` | No deinterlacing capabilities are available. |
| `D3D12_VIDEO_PROCESS_DEINTERLACE_FLAG_BOB` | The video processor can perform bob deinterlacing. In bob deinterlacing, missing field lines are interpolated from the lines above and below. Bob deinterlacing does not require reference frames. |
| `D3D12_VIDEO_PROCESS_DEINTERLACE_FLAG_CUSTOM` | The video processor can perform a custom high-quality deinterlacing, which requires the number of reference frames indicated in *PastFrames* and *FutureFrames* output fields of the [D3D12_FEATURE_DATA_VIDEO_PROCESS_REFERENCE_INFO](#d3d12-feature-data-video-process-reference-info) populated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_PROCESS_REFERENCE_INFO](#d3d12-feature-data-video-process-reference-info). If the video processor doesn’t have the necessary number of reference frames, it falls back to bob deinterlacing. |

<a id="process-reference-limits"></a>

<ins><!-- d3d12-review-inline:begin:video-process:N-deinterlace-qualification:0:authored:migration-349d211313fdc75f-0 -->**Reference qualification:** Processor creation declares the queried required
counts. The selected public material does not completely define short or null
per-call reference arrays, temporal array ordering, stream start and end
padding or the boundary between bob fallback and invalid usage. The bob
fallback is not permission to pass arbitrary missing or malformed references.<!-- d3d12-review-inline:end:video-process:N-deinterlace-qualification:0:authored:migration-349d211313fdc75f-0 --></ins>

<a id="process-stream-types"></a>

<a id="stream-descriptions-and-operation-arguments"></a>

## Stream descriptions and processor sizing

<a id="d3d12-video-process-input-stream-desc"></a>

### D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC

Specifies the parameters for the input stream for a video process operation.

```cpp
typedef struct D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC
{
    DXGI_FORMAT Format;
    DXGI_COLOR_SPACE_TYPE ColorSpace;
    DXGI_RATIONAL SourceAspectRatio;
    DXGI_RATIONAL DestinationAspectRatio;
    DXGI_RATIONAL FrameRate;
    D3D12_VIDEO_SIZE_RANGE SourceSizeRange;
    D3D12_VIDEO_SIZE_RANGE DestinationSizeRange;
    BOOL EnableOrientation;
    D3D12_VIDEO_PROCESS_FILTER_FLAGS FilterFlags;
    D3D12_VIDEO_FRAME_STEREO_FORMAT StereoFormat;
    D3D12_VIDEO_FIELD_TYPE FieldType;
    D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS DeinterlaceMode;
    BOOL EnableAlphaBlending;
    D3D12_VIDEO_PROCESS_LUMA_KEY LumaKey;
    UINT NumPastFrames;
    UINT NumFutureFrames;
    BOOL EnableAutoProcessing;
} D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC;
```

#### Members

`Format`

A value from the [DXGI_FORMAT](formats.md#dxgi-format) enumeration specifying the format of the input stream. In the case of stereo, this format is the format of both inputs.

`ColorSpace`

A value from the [DXGI_COLOR_SPACE_TYPE](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ne-dxgicommon-dxgi_color_space_type) enumeration specifying the color space of the video processor input and reference surfaces.

`SourceAspectRatio`

A [DXGI_RATIONAL](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ns-dxgicommon-dxgi_rational) structure specifying the source aspect ratio.

`DestinationAspectRatio`

A [DXGI_RATIONAL](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ns-dxgicommon-dxgi_rational) structure specifying the destination aspect ratio.

`FrameRate`

A [DXGI_RATIONAL](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ns-dxgicommon-dxgi_rational) structure specifying the frame rate of the input video stream.

`SourceSizeRange`

A [D3D12_VIDEO_SIZE_RANGE](video.md#d3d12-video-size-range) structure representing the size of the source rectangle. This argument specifies the input range size this video processor must support for [ProcessFrames](#process-frames). If a source size exceeds the range, the video processor must be recreated.

`DestinationSizeRange`

A [D3D12_VIDEO_SIZE_RANGE](video.md#d3d12-video-size-range) structure representing the size of the destination rectangle. This argument specifies the destination range size this video processor must support for [ProcessFrames](#process-frames). <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:32:modified:revision -->If a destination size exceeds the range, the video processor must be recreated.<!-- d3d12-review-inline:end:video-processing:destination-20261218:32:modified:revision --></ins>

`EnableOrientation`

<ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_input_stream_desc-members:15 -->A boolean value specifying whether orientation is enabled for [ProcessFrames](#process-frames).<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_input_stream_desc-members:15 --></ins>

`FilterFlags`

A bitwise OR combination of one or more flags from the [D3D12_VIDEO_PROCESS_FILTER_FLAGS](#d3d12-video-process-filter-flags) enumeration specifying the filters to enable.

`StereoFormat`

A value from the [D3D12_VIDEO_FRAME_STEREO_FORMAT](#d3d12-video-frame-stereo-format) enumeration specifies whether the stream is stereo or not. A value of <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_input_stream_desc-members:19 -->**D3D12\_VIDEO\_FRAME\_STEREO\_FORMAT\_SEPARATE**<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_input_stream_desc-members:19 --></ins> indicates that there will be two sets of input textures, and two sets of references for the stereo interlaced case.

`FieldType`

A value from the [D3D12_VIDEO_FIELD_TYPE](#d3d12-video-field-type) enumeration specifying the interlaced field type of the input source. When working with mixed content, use [ID3D12VideoProcessCommandList1::ProcessFrames1](#process-frames1) which supports changing the field type for each call.

`DeinterlaceMode`

A value from the [D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS](#d3d12-video-process-deinterlace-flags) enumeration specifying the deinterlace mode to use.

`EnableAlphaBlending`

A boolean value specifying whether alpha blending is enabled. Alpha blending settings are provided to [ProcessFrames](#process-frames) with the *AlphaBlending* field of the [D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS](#d3d12-video-process-input-stream-arguments) structure.

`LumaKey`

A [D3D12_VIDEO_PROCESS_LUMA_KEY](#d3d12-video-process-luma-key) structure specifying the luma key for an input stream on the video processor.

[`NumPastFrames`](#d3d12-feature-data-video-process-reference-info)

An integer specifying the number of past reference frames.

[`NumFutureFrames`](#d3d12-feature-data-video-process-reference-info)

An integer specifying the number of future reference frames.

`EnableAutoProcessing`

A boolean value specifying whether automatic processing features are enabled for the video processor.

<a id="d3d12-video-process-input-stream-desc1"></a>

### D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC1

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:46:authored:configuration -->The common members have the meanings defined by [D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC](#d3d12-video-process-input-stream-desc).<!-- d3d12-review-inline:end:video-processing:retailvideo621:46:authored:configuration --></ins>

```cpp
typedef struct D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC1
{
    DXGI_FORMAT Format;
    DXGI_COLOR_SPACE_TYPE ColorSpace;
    DXGI_RATIONAL SourceAspectRatio;
    DXGI_RATIONAL DestinationAspectRatio;
    DXGI_RATIONAL FrameRate;
    D3D12_VIDEO_SIZE_RANGE SourceSizeRange;
    D3D12_VIDEO_SIZE_RANGE DestinationSizeRange;
    BOOL EnableOrientation;
    D3D12_VIDEO_PROCESS_FILTER_FLAGS FilterFlags;
    D3D12_VIDEO_FRAME_STEREO_FORMAT StereoFormat;
    D3D12_VIDEO_FIELD_TYPE FieldType;
    D3D12_VIDEO_PROCESS_DEINTERLACE_FLAGS DeinterlaceMode;
    BOOL EnableAlphaBlending;
    D3D12_VIDEO_PROCESS_LUMA_KEY LumaKey;
    UINT NumPastFrames;
    UINT NumFutureFrames;
    BOOL EnableAutoProcessing;
    D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION ConfigurationLUT;
} D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC1;
```

#### Members

[`ConfigurationLUT`](#d3d12-video-process-lut-transform-configuration)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:47:authored:configuration -->Configures LUT processing for this input. See the [restrictions on reference-only encoder picture scaling](#source-s08-032).<!-- d3d12-review-inline:end:video-processing:retailvideo621:47:authored:configuration --></ins>

<a id="d3d12-video-process-lut-transform-configuration"></a>

### D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:48:authored:configuration -->For an enabled transform, select a combination reported by [SupportLUT](#d3d12-video-process-lut-support).<!-- d3d12-review-inline:end:video-processing:retailvideo621:48:authored:configuration --></ins>

```cpp
typedef enum D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAGS
{
    D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAG_ENABLE = 0x1,
} D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAGS;

typedef struct D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION
{
    D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAGS ConfigFlags;
    DXGI_COLOR_SPACE_TYPE UpsampledChromaInput;
    DXGI_FORMAT Format1DLUT;
    DXGI_FORMAT Format3DLUT;
    DXGI_COLOR_SPACE_TYPE ColorSpace3DLUTOutput;
    D3D12_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE Interpolation3DLUT;
    D3D12_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION Dimension3DLUT;
} D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION;
```

#### Members

`ConfigFlags`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:49:authored:configuration -->`ENABLE` permits the [LUT stages](#process-frames2) at creation and selects them for the current stream at processing time. An enabled stream must use `DXGI_COLOR_SPACE_CUSTOM` as its input color space. `NONE` selects ordinary processing.<!-- d3d12-review-inline:end:video-processing:retailvideo621:49:authored:configuration --></ins>

`UpsampledChromaInput`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:50:authored:configuration -->Chroma siting for upsampling a subsampled input. The driver ignores this member for other inputs.<!-- d3d12-review-inline:end:video-processing:retailvideo621:50:authored:configuration --></ins>

`Format1DLUT`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:51:authored:configuration -->1D table format.<!-- d3d12-review-inline:end:video-processing:retailvideo621:51:authored:configuration --></ins>

`Format3DLUT`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:52:authored:configuration -->3D table format.<!-- d3d12-review-inline:end:video-processing:retailvideo621:52:authored:configuration --></ins>

`ColorSpace3DLUTOutput`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:53:authored:configuration -->Color space of the 3D table output.<!-- d3d12-review-inline:end:video-processing:retailvideo621:53:authored:configuration --></ins>

`Interpolation3DLUT`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:54:authored:configuration -->Supported trilinear or tetrahedral interpolation mode.<!-- d3d12-review-inline:end:video-processing:retailvideo621:54:authored:configuration --></ins>

`Dimension3DLUT`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:55:authored:configuration -->Supported cube size. The enumerator specifies the edge length in texels along each axis.<!-- d3d12-review-inline:end:video-processing:retailvideo621:55:authored:configuration --></ins>

<a id="d3d12-video-process-luma-key"></a>

### D3D12_VIDEO_PROCESS_LUMA_KEY

Specifies the settings used for luma keying. This value is used with the [D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC](#d3d12-video-process-input-stream-desc) structure.

```cpp
typedef struct D3D12_VIDEO_PROCESS_LUMA_KEY
{
    BOOL Enable;
    FLOAT Lower;
    FLOAT Upper;
} D3D12_VIDEO_PROCESS_LUMA_KEY;
```

#### Members

`Enable`

A boolean value specifying whether luma keying is enabled.

`Lower`

The lower bound for the luma key. The valid range is [0…1]. If *Enable* is FALSE, this parameter is ignored.

`Upper`

The upper bound for the luma key. The valid range is [0…1]. If *Enable* is FALSE, this parameter is ignored.

#### Remarks

The values of *Lower* and *Upper* give the lower and upper bounds of the luma key, using a nominal range of [0...1]. Given a format with n bits per channel, these values are converted to luma values as follows:

`val = f * ((1 << n)-1)`

Any pixel whose luma value falls within the upper and lower bounds (inclusive) is treated as transparent. For example, if the pixel format uses 8-bit luma, the upper bound is calculated as follows:

`BYTE Y = BYTE(max(min(1.0, Upper), 0.0) * 255.0)`

Note that the value is clamped to the range [0...1] before multiplying by 255.

<a id="d3d12-video-process-output-stream-desc"></a>

### D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:34:modified:revision -->Describes the output stream specified at [processor creation](#create-video-processor).<!-- d3d12-review-inline:end:video-processing:destination-20261218:34:modified:revision --></ins>

```cpp
typedef struct D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC
{
    DXGI_FORMAT Format;
    DXGI_COLOR_SPACE_TYPE ColorSpace;
    D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE AlphaFillMode;
    UINT AlphaFillModeSourceStreamIndex;
    FLOAT BackgroundColor[4];
    DXGI_RATIONAL FrameRate;
    BOOL EnableStereo;
} D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC;
```

#### Members

`Format`

A <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_output_stream_desc-members:1:modified:source-9f1446ef417f3f3a-0-0 -->[DXGI_FORMAT](formats.md#dxgi-format) enumeration<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_output_stream_desc-members:1:modified:source-9f1446ef417f3f3a-0-0 --></ins> specifying the format of the output resources.

`ColorSpace`

A [DXGI_COLOR_SPACE_TYPE](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ne-dxgicommon-dxgi_color_space_type) value that specifies the colorspace for the video processor output surface.

`AlphaFillMode`

A value from the [D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE](#d3d12-video-process-alpha-fill-mode) enumeration specifying the alpha fill mode for data that the video processor writes to the render target.

`AlphaFillModeSourceStreamIndex`

The zero-based index of an input stream. This parameter is used if *AlphaFillMode* is [D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_SOURCE_STREAM](#d3d12-video-process-alpha-fill-mode). Otherwise, the parameter is ignored.

`BackgroundColor[4]`

The video processor uses the background color to fill areas of the target rectangle that do not contain a video image. Areas outside the target rectangle are not affected. The meaning of the values is specified by the *ColorSpace* parameter.

| BackgroundColor | YCbCrA | RGBA |
| --- | --- | --- |
| BackgroundColor[0] | Y | R |
| BackgroundColor[1] | Cb | G |
| BackgroundColor[2] | Cr | B |
| BackgroundColor[3] | A | A |

`FrameRate`

A [DXGI_RATIONAL](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ns-dxgicommon-dxgi_rational) structure specifying the frame rate of the output video stream.

`EnableStereo`

If TRUE, stereo output is enabled. Otherwise, the video processor produces mono video frames.

<a id="d3d12-video-process-alpha-fill-mode"></a>

### D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE

Specifies the alpha fill mode for video processing. This value is used by the [D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC](#d3d12-video-process-output-stream-desc) structure.

```cpp
typedef enum D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE
{
    D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_OPAQUE = 0,
    D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_BACKGROUND = 1,
    D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_DESTINATION = 2,
    D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_SOURCE_STREAM = 3,
} D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_OPAQUE` | Alpha values inside the target rectangle are set to opaque. |
| `D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_BACKGROUND` | Alpha values inside the target rectangle are set to the alpha value specified in the background color. |
| `D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_DESTINATION` | Existing alpha values remain unchanged in the output surface. |
| `D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_SOURCE_STREAM` | Alpha values are taken from an input stream, scaled, and copied to the corresponding destination rectangle for that stream. The input stream is specified in the *AlphaFillModeSourceStreamIndex* member of <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:55:modified:revision -->[D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC](#d3d12-video-process-output-stream-desc)<!-- d3d12-review-inline:end:video-processing:destination-20261218:55:modified:revision --></ins>. If the input stream does not have alpha data, the video processor sets the alpha values in the target rectangle to opaque. If the input stream is disabled or the source rectangle is empty, the alpha values in the target rectangle are not modified. |

#### Remarks

**D3D12\_VIDEO\_PROCESS\_ALPHA\_FILL\_MODE\_OPAQUE** must be always supported. The background, destination, and source stream modes are only supported when the driver reports [D3D12_VIDEO_PROCESS_FEATURE_FLAG_ALPHA_FILL](#d3d12-video-process-feature-flags).

<a id="d3d12-feature-data-video-processor-size"></a>

### D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE

<ins><!-- d3d12-review-inline:begin:video-processing:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_PROCESSOR_SIZE` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-processing:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE-selector:0:authored:reference-normalization --></ins>

Describes the allocation size of an <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:27:authored:revision -->unprotected<!-- d3d12-review-inline:end:video-processing:destination-20261218:27:authored:revision --></ins> video <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_feature_data_video_processor_size-summary:0:modified:source-1f76c48a6d6e06ef-0-0 -->processor<!-- d3d12-review-inline:end:video-process:P-d3d12_feature_data_video_processor_size-summary:0:modified:source-1f76c48a6d6e06ef-0-0 --></ins>.

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE
{
    UINT NodeMask;
    const D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC* pOutputStreamDesc;    // input
    UINT NumInputStreamDescs;                                           // input
    const D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC *pInputStreamDescs;     // input
    UINT64 MemoryPoolL0Size;                                            // output
    UINT64 MemoryPoolL1Size;                                            // output
} D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE;
```

#### Members

`NodeMask`

[in] For single GPU operation, set this to zero. If there are multiple GPU nodes, set a bit to identify the node (the device's physical adapter) <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_feature_data_video_processor_size-members:1:modified:source-4a62c9ffdd897bec-0-0 -->on which the video processor will be used<!-- d3d12-review-inline:end:video-process:P-d3d12_feature_data_video_processor_size-members:1:modified:source-4a62c9ffdd897bec-0-0 --></ins>. Each bit in the mask corresponds to a single node. Only 1 bit may be set.

`pOutputStreamDesc`

[in] A pointer to a [D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC](#d3d12-video-process-output-stream-desc) structure describing the output stream.

`NumInputStreamDescs`

[in] The number of input streams provided in the *pInputStreamDescs* parameter.

`pInputStreamDescs`

[in] A pointer to a list of [D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC](#d3d12-video-process-input-stream-desc) structures describing the input streams.

`MemoryPoolL0Size`

[out] The allocation size of the video processor in the L0 memory pool. L0 is the physical system memory pool. When the adapter is discrete/NUMA, this pool has greater bandwidth for the CPU and less bandwidth for the GPU. When the adapter is UMA, this pool is the only one which is valid. For more information, see [Residency](resources.md#residency).

`MemoryPoolL1Size`

[out] The allocation size of the video processor in the L1 memory pool. L1 is typically known as the physical video memory pool. <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:28:modified:revision -->L1 is only available when the adapter is discrete/NUMA, and has greater bandwidth for the GPU.<!-- d3d12-review-inline:end:video-processing:destination-20261218:28:modified:revision --></ins> When the adapter is UMA, this pool is not available. For more information, see [Residency](resources.md#residency).

<a id="d3d12-feature-data-video-processor-size1"></a>

### D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE1

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:29:authored:revision -->Query: `D3D12_FEATURE_VIDEO_PROCESSOR_SIZE1` (32) with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support). The common members have the meanings and directions defined by [D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE](#d3d12-feature-data-video-processor-size).<!-- d3d12-review-inline:end:video-processing:destination-20261218:29:authored:revision --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE1
{
    UINT NodeMask;
    const D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC* pOutputStreamDesc;
    UINT NumInputStreamDescs;
    const D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC *pInputStreamDescs;
    BOOL Protected;
    UINT64 MemoryPoolL0Size;
    UINT64 MemoryPoolL1Size;
} D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE1;
```

#### Members

`Protected`

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:30:authored:revision -->[in] `TRUE` if `pProtectedResourceSession` will be non-null at creation, `FALSE` otherwise.<!-- d3d12-review-inline:end:video-processing:destination-20261218:30:authored:revision --></ins>

<a id="d3d12-feature-data-video-processor-size2"></a>

### D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE2

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:38:authored:queries -->Query: `D3D12_FEATURE_VIDEO_PROCESSOR_SIZE2` (54) with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-processing:retailvideo621:38:authored:queries --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE2
{
    UINT NodeMask;
    const D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC* pOutputStreamDesc;
    UINT NumInputStreamDescs;
    const D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC1* pInputStreamDescs;
    BOOL Protected;
    UINT64 MemoryPoolL0Size;
    UINT64 MemoryPoolL1Size;
} D3D12_FEATURE_DATA_VIDEO_PROCESSOR_SIZE2;
```

#### Members

`NodeMask`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:39:authored:queries -->[in] Processing node.<!-- d3d12-review-inline:end:video-processing:retailvideo621:39:authored:queries --></ins>

[`pOutputStreamDesc`](#d3d12-video-process-output-stream-desc)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:40:authored:queries -->[in] Output stream description.<!-- d3d12-review-inline:end:video-processing:retailvideo621:40:authored:queries --></ins>

`NumInputStreamDescs`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:41:authored:queries -->[in] Number of input stream descriptions.<!-- d3d12-review-inline:end:video-processing:retailvideo621:41:authored:queries --></ins>

[`pInputStreamDescs`](#d3d12-video-process-input-stream-desc1)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:42:authored:queries -->[in] Array of `NumInputStreamDescs` descriptions for [CreateVideoProcessor2](#create-video-processor2).<!-- d3d12-review-inline:end:video-processing:retailvideo621:42:authored:queries --></ins>

`Protected`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:43:authored:queries -->[in] `TRUE` if `pProtectedResourceSession` will be non-null at creation, `FALSE` otherwise.<!-- d3d12-review-inline:end:video-processing:retailvideo621:43:authored:queries --></ins>

`MemoryPoolL0Size`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:44:authored:queries -->[out] Processor allocation size in bytes in memory pool L0.<!-- d3d12-review-inline:end:video-processing:retailvideo621:44:authored:queries --></ins>

`MemoryPoolL1Size`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:45:authored:queries -->[out] Processor allocation size in bytes in memory pool L1.<!-- d3d12-review-inline:end:video-processing:retailvideo621:45:authored:queries --></ins>

<a id="process-objects"></a>

## Processor creation and immutable reflection

<ins><!-- d3d12-review-inline:begin:video-processing:architecture:0:authored:dpb-creation -->See [processor creation restrictions for scaling reference-only DPB pictures](#source-s08-032).<!-- d3d12-review-inline:end:video-processing:architecture:0:authored:dpb-creation --></ins>

<a id="create-video-processor"></a>

### ID3D12VideoDevice::CreateVideoProcessor

#### Declaration

```cpp
HRESULT CreateVideoProcessor(
  UINT                                         NodeMask,
  const D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC *pOutputStreamDesc,
  UINT                                         NumInputStreamDescs,
  const D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC  *pInputStreamDescs,
  REFIID                                       riid,
  void                                         **ppVideoProcessor
);
```

#### Behavior

Creates a video processor instance.

#### Parameters

`NodeMask`

The node mask specifying the physical adapter on which the video processor will be used. For single GPU operation, set this to zero. If there are multiple GPU nodes, set a bit to identify the node, i.e. the device's physical adapter, <ins><!-- d3d12-review-inline:begin:video-process:P-create-processor-parameters:1:modified:source-2538d79c459cef5a-0-0 -->on which the video processor will be used<!-- d3d12-review-inline:end:video-process:P-create-processor-parameters:1:modified:source-2538d79c459cef5a-0-0 --></ins>. Each bit in the mask corresponds to a single node. Only 1 bit may be set.

`pOutputStreamDesc`

A pointer to a [D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC](#d3d12-video-process-output-stream-desc) structure describing the output stream.

`NumInputStreamDescs`

The number of input streams provided in the *pInputStreamDescs* parameter.

`pInputStreamDescs`

A pointer to a list of [D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC](#d3d12-video-process-input-stream-desc) structures describing the input streams. The number of structures provided should match the value specified in the *NumInputStreamDescs* parameter.

`riid`

The globally unique identifier (GUID) for the video processor interface.

`ppVideoProcessor`

A pointer to a memory block that receives a pointer to the [ID3D12VideoProcessor](#process-objects) interface.

#### Return values

<ins><!-- d3d12-review-inline:begin:video-processing:requirements-20261218:0:modified:processor-errors -->`CreateVideoProcessor` returns `E_INVALIDARG` for an invalid node selection, zero input streams, invalid size ranges, a failed or unsupported conversion or scaling query, unsupported requested features or incorrect reference counts. Interface selection, allocation and device removal failures can propagate.<!-- d3d12-review-inline:end:video-processing:requirements-20261218:0:modified:processor-errors --></ins>

#### Remarks

To change the parameters set during creation, you must recreate the video processor object.

<ins><!-- d3d12-review-inline:begin:video-process:N-creation-validation:0:authored:migration-dcf2f398041fcc23-0 -->The application must provide at least one input stream description and no more
simultaneously enabled streams than the node's reported limit.
The input/reference and output resources are supplied later, not allocated
by this call. The runtime copies the creation descriptions. Their caller-owned
storage is not retained as mutable processor state.<!-- d3d12-review-inline:end:video-process:N-creation-validation:0:authored:migration-dcf2f398041fcc23-0 --></ins>

<a id="protected-video-api-contracts"></a>

<a id="protected-session-video-api-contracts"></a>

<a id="api-id3d12videodevice2-createvideoprocessor1"></a>

### ID3D12VideoDevice2::CreateVideoProcessor1

#### Declaration

```cpp
HRESULT CreateVideoProcessor1(
    UINT NodeMask,
    const D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC* pOutputStreamDesc,
    UINT NumInputStreamDescs,
    const D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC *pInputStreamDescs,
    ID3D12ProtectedResourceSession *pProtectedResourceSession,
    REFIID riid,
    void **ppVideoProcessor);
```

#### Behavior

Creates a video processor instance with support for protected resources.

#### Parameters

`NodeMask`

<ins><!-- d3d12-review-inline:begin:video-processing:five621:0:modified:NodeMask -->Selects the node as in [`CreateVideoProcessor`](#create-video-processor).<!-- d3d12-review-inline:end:video-processing:five621:0:modified:NodeMask --></ins>

`pOutputStreamDesc`

<ins><!-- d3d12-review-inline:begin:video-processing:five621:1:authored:pOutputStreamDesc -->[in] The [output stream description](#d3d12-video-process-output-stream-desc).<!-- d3d12-review-inline:end:video-processing:five621:1:authored:pOutputStreamDesc --></ins>

`NumInputStreamDescs`

<ins><!-- d3d12-review-inline:begin:video-processing:five621:2:authored:NumInputStreamDescs -->The number of input streams.<!-- d3d12-review-inline:end:video-processing:five621:2:authored:NumInputStreamDescs --></ins>

`pInputStreamDescs`

<ins><!-- d3d12-review-inline:begin:video-processing:five621:3:authored:pInputStreamDescs -->[in] An array of `NumInputStreamDescs` [input stream descriptions](#d3d12-video-process-input-stream-desc).<!-- d3d12-review-inline:end:video-processing:five621:3:authored:pInputStreamDescs --></ins>

`pProtectedResourceSession`

<ins><!-- d3d12-review-inline:begin:video-processing:five621:4:authored:pProtectedResourceSession -->[in, optional]<!-- d3d12-review-inline:end:video-processing:five621:4:authored:pProtectedResourceSession --></ins> Associates the processor with a protected session.
Null creates an unprotected processor. A non-null session requires compatible
device/node/type and [protected processing support](video.md#protected-video-support).

`riid`

<ins><!-- d3d12-review-inline:begin:video-processing:five621:5:authored:riid -->[in] The identifier of the requested interface. To obtain [`ID3D12VideoProcessor1`](#api-id3d12videoprocessor1-getprotectedresourcesession), specify its IID.<!-- d3d12-review-inline:end:video-processing:five621:5:authored:riid --></ins>

`ppVideoProcessor`

<ins><!-- d3d12-review-inline:begin:video-processing:five621:6:authored:ppVideoProcessor -->[out] On success, receives the requested interface pointer.<!-- d3d12-review-inline:end:video-processing:five621:6:authored:ppVideoProcessor --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-processing:five621:7:authored:CreateVideoProcessor-results -->`CreateVideoProcessor1` returns `S_OK` on success. The [failure results of `CreateVideoProcessor`](#create-video-processor) also apply.<!-- d3d12-review-inline:end:video-processing:five621:7:authored:CreateVideoProcessor-results --></ins>

<a id="protected-process-creation-results"></a>

<ins><!-- d3d12-review-inline:begin:video-processing:five621:8:authored:CreateVideoProcessor-protected -->For a non-null session, the runtime checks [protected processing support](video.md#d3d12-feature-data-video-process-protected-resources). If the query fails, the method returns its failure code. If the query succeeds without `D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_SUPPORTED`, the method returns `E_INVALIDARG`.<!-- d3d12-review-inline:end:video-processing:five621:8:authored:CreateVideoProcessor-protected --></ins>

<a id="create-video-processor2"></a>

### ID3D12VideoDevice5::CreateVideoProcessor2

#### Declaration

```cpp
HRESULT CreateVideoProcessor2(
    UINT NodeMask,
    const D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC* pOutputStreamDesc,
    UINT NumInputStreamDescs,
    const D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC1* pInputStreamDescs,
    ID3D12ProtectedResourceSession* pProtectedResourceSession,
    REFIID riid,
    void** ppVideoProcessor);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:0:authored:creation -->Creates a video processor with a lookup table (LUT) configuration for each input stream. The [processor creation rules](#create-video-processor) and [protected session rules](#api-id3d12videodevice2-createvideoprocessor1) apply.<!-- d3d12-review-inline:end:video-processing:retailvideo621:0:authored:creation --></ins>

#### Parameters

`NodeMask`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:1:authored:creation -->Selects the processing node.<!-- d3d12-review-inline:end:video-processing:retailvideo621:1:authored:creation --></ins>

[`pOutputStreamDesc`](#d3d12-video-process-output-stream-desc)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:2:authored:creation -->[in] Output stream description.<!-- d3d12-review-inline:end:video-processing:retailvideo621:2:authored:creation --></ins>

`NumInputStreamDescs`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:3:authored:creation -->Number of input stream descriptions.<!-- d3d12-review-inline:end:video-processing:retailvideo621:3:authored:creation --></ins>

[`pInputStreamDescs`](#d3d12-video-process-input-stream-desc1)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:4:authored:creation -->[in] Array of `NumInputStreamDescs` descriptions. Each enabled LUT configuration must be supported for the [queried conversion](#d3d12-feature-data-video-process-support1).<!-- d3d12-review-inline:end:video-processing:retailvideo621:4:authored:creation --></ins>

[`pProtectedResourceSession`](resources.md#protected-resource-sessions)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:5:authored:creation -->[in, optional] Session for protected processing, or `NULL` for unprotected processing.<!-- d3d12-review-inline:end:video-processing:retailvideo621:5:authored:creation --></ins>

`riid`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:6:authored:creation -->[in] Requested interface identifier. Use `IID_ID3D12VideoProcessor2` for the extended processor interface.<!-- d3d12-review-inline:end:video-processing:retailvideo621:6:authored:creation --></ins>

`ppVideoProcessor`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:7:authored:creation -->[out] Receives the requested interface pointer on success.<!-- d3d12-review-inline:end:video-processing:retailvideo621:7:authored:creation --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:8:authored:creation -->The method returns `S_OK` on success. In addition to the [common creation failures](#create-video-processor) and [protected session failures](#protected-process-creation-results), it returns `E_INVALIDARG` for an unsupported LUT configuration, including an unsupported cube dimension or interpolation mode.<!-- d3d12-review-inline:end:video-processing:retailvideo621:8:authored:creation --></ins>

<a id="video-processor-get-node-mask"></a>

### ID3D12VideoProcessor::GetNodeMask

#### Declaration

```cpp
UINT GetNodeMask();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:video-process:P-get-node-mask-summary:0:modified:source-7a82d3d6a7f7d1bb-0-0 -->Gets the<!-- d3d12-review-inline:end:video-process:P-get-node-mask-summary:0:modified:source-7a82d3d6a7f7d1bb-0-0 --></ins> node mask specifying the physical adapter on which the video processor will be used.

<a id="video-processor-get-num-input-stream-descs"></a>

### ID3D12VideoProcessor::GetNumInputStreamDescs

#### Declaration

```cpp
UINT GetNumInputStreamDescs();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:10:modified:revision -->Gets the number of input stream descriptions provided when the video processor was created.<!-- d3d12-review-inline:end:video-processing:destination-20261218:10:modified:revision --></ins>

Use this value to determine the correct size of the array you pass in the *pInputStreamDescs* parameter to [ID3D12VideoProcessor::GetInputStreamDescs](#video-processor-get-input-stream-descs).

<a id="video-processor-get-input-stream-descs"></a>

### ID3D12VideoProcessor::GetInputStreamDescs

#### Declaration

```cpp
HRESULT GetInputStreamDescs(
  UINT                                  NumInputStreamDescs,
  D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC *pInputStreamDescs
);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:11:modified:revision -->Copies the original input stream fields in creation order. Use [GetInputStreamDescs1](#video-processor-get-input-stream-descs1) to retrieve `ConfigurationLUT`.<!-- d3d12-review-inline:end:video-processing:destination-20261218:11:modified:revision --></ins>

#### Parameters

`NumInputStreamDescs`

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:12:modified:revision -->Must equal the count returned by [GetNumInputStreamDescs](#video-processor-get-num-input-stream-descs).<!-- d3d12-review-inline:end:video-processing:destination-20261218:12:modified:revision --></ins>

`pInputStreamDescs`

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:13:modified:revision -->A writable array of `NumInputStreamDescs` [input stream descriptions](#d3d12-video-process-input-stream-desc).<!-- d3d12-review-inline:end:video-processing:destination-20261218:13:modified:revision --></ins>

#### Return values

<a id="reflection-contract"></a>

<ins><!-- d3d12-review-inline:begin:video-process:N-reflection-count:0:authored:migration-541cbf83912d3050-0 -->On the inspected reflection path, the runtime returns `E_INVALIDARG` for a mismatched count or null output pointer. Otherwise it writes the descriptions and returns `S_OK`.<!-- d3d12-review-inline:end:video-process:N-reflection-count:0:authored:migration-541cbf83912d3050-0 --></ins>

<a id="video-processor-get-input-stream-descs1"></a>

### ID3D12VideoProcessor2::GetInputStreamDescs1

#### Declaration

```cpp
HRESULT GetInputStreamDescs1(
    UINT NumInputStreamDescs,
    D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC1* pInputStreamDescs);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:9:authored:reflection -->Copies the processor’s input stream descriptions, including `ConfigurationLUT`, in creation order. For processors created with `CreateVideoProcessor` or `CreateVideoProcessor1`, LUT processing is disabled in the returned descriptions.<!-- d3d12-review-inline:end:video-processing:retailvideo621:9:authored:reflection --></ins>

#### Parameters

`NumInputStreamDescs`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:10:authored:reflection -->Must equal the count returned by [GetNumInputStreamDescs](#video-processor-get-num-input-stream-descs).<!-- d3d12-review-inline:end:video-processing:retailvideo621:10:authored:reflection --></ins>

[`pInputStreamDescs`](#d3d12-video-process-input-stream-desc1)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:11:authored:reflection -->[out] Writable array of `NumInputStreamDescs` descriptions.<!-- d3d12-review-inline:end:video-processing:retailvideo621:11:authored:reflection --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:12:authored:reflection -->As for [GetInputStreamDescs](#video-processor-get-input-stream-descs), the method returns `E_INVALIDARG` for a mismatched count or a null output pointer. Otherwise it returns `S_OK`.<!-- d3d12-review-inline:end:video-processing:retailvideo621:12:authored:reflection --></ins>

<a id="video-processor-get-output-stream-desc"></a>

### ID3D12VideoProcessor::GetOutputStreamDesc

#### Declaration

```cpp
D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC GetOutputStreamDesc();
```

#### Return values

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:16:modified:revision -->Returns the [output stream description](#d3d12-video-process-output-stream-desc) supplied at creation.<!-- d3d12-review-inline:end:video-processing:destination-20261218:16:modified:revision --></ins>

<a id="reflection-contract-1"></a>

<a id="api-id3d12videoprocessor1-getprotectedresourcesession"></a>

### ID3D12VideoProcessor1::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
    REFIID riid,
    void** ppProtectedSession);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:video-process:AB-id3d12videoprocessor1-getprotectedresourcesession-contract:0:authored:migration-3882a3011e685de2-0 -->Retrieves the [protected resource session](resources.md#protected-resource-sessions) associated with this object at creation. The association does not change when a command list selects a different protection context.<!-- d3d12-review-inline:end:video-process:AB-id3d12videoprocessor1-getprotectedresourcesession-contract:0:authored:migration-3882a3011e685de2-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:video-process:AB-id3d12videoprocessor1-getprotectedresourcesession-contract:2:authored:migration-8bd70e5deebd23e7-0 -->`riid`

Selects an interface on the associated protected resource session.

`ppProtectedSession`

Receives that interface with a caller-owned COM reference.<!-- d3d12-review-inline:end:video-process:AB-id3d12videoprocessor1-getprotectedresourcesession-contract:2:authored:migration-8bd70e5deebd23e7-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-process:AB-id3d12videoprocessor1-getprotectedresourcesession-contract:4:authored:migration-9a454cb07437c167-0 -->Returns the interface query's HRESULT. With no associated session it returns
`DXGI_ERROR_NOT_FOUND` and a null output. An unsupported requested interface
returns `E_NOINTERFACE`.<!-- d3d12-review-inline:end:video-process:AB-id3d12videoprocessor1-getprotectedresourcesession-contract:4:authored:migration-9a454cb07437c167-0 --></ins>

<a id="process-recording"></a>

<a id="recording-lifecycle-and-processing-calls"></a>

## Recording lifecycle

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:13:modified:frames -->`ID3D12VideoProcessCommandList` records video process work. `Reset` selects a compatible process allocator
and opens a new recording. `ClearState` changes state within the recording, without reclaiming
allocator storage or submitting work.
Both reset predication to disabled (null buffer, zero offset,
`D3D12_PREDICATION_OP_EQUAL_ZERO`).<!-- d3d12-review-inline:end:video-processing:retailvideo621:13:modified:frames --></ins>

<ins><!-- d3d12-review-inline:begin:video-process:N-recording:1:authored:migration-84fbe69c38d7f57b-0 -->See [Recording boundaries](command-list-state.md#recording-boundaries), [allocator storage](execution.md#command-storage), and [threading rules](execution.md#threading).
During [Close](#process-close), the runtime can perform queued
[query resolution](counters-queries-and-predication.md#videoprocess-resolvequerydata) work before it calls the close DDI.<!-- d3d12-review-inline:end:video-process:N-recording:1:authored:migration-84fbe69c38d7f57b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-process:LA-video-annotation-owner:0:authored:migration-e3b1864c01851463-0 -->See [Command list annotations](diagnostics.md#command-list-annotations).
See [Annotation state](command-list-state.md#annotations).<!-- d3d12-review-inline:end:video-process:LA-video-annotation-owner:0:authored:migration-e3b1864c01851463-0 --></ins>

<a id="process-clear-state"></a>

### ID3D12VideoProcessCommandList::ClearState

#### Declaration

```cpp
void ClearState();
```

#### Behavior

Resets the state of a <ins><!-- d3d12-review-inline:begin:video-process:P-clear-summary:0:modified:source-30b405a035a90708-0-0 -->video process<!-- d3d12-review-inline:end:video-process:P-clear-summary:0:modified:source-30b405a035a90708-0-0 --></ins> command list back to the state it was in when the command list was created.

#### Return values

None

<a id="process-close"></a>

### ID3D12VideoProcessCommandList::Close

#### Declaration

```cpp
HRESULT Close();
```

#### Behavior

Indicates that recording to the command list has finished.

#### Return values

Returns **S\_OK** if successful; otherwise, returns one of the following values:

- **E\_FAIL** if the command list has already been closed, or an invalid API was called during command list recording.
- **E\_OUTOFMEMORY** if the operating system ran out of memory during recording.
- **E\_INVALIDARG** if an invalid argument was passed to the command list API during recording.

See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Remarks

The runtime will validate that the command list has not previously been closed. If an error was encountered during recording, the error code is returned here. The runtime won't call the close device driver interface (DDI) in this case.

<a id="process-reset"></a>

### ID3D12VideoProcessCommandList::Reset

#### Declaration

```cpp
HRESULT Reset(
  ID3D12CommandAllocator *pAllocator
);
```

#### Behavior

Resets a command list back to its initial state as if a new command list was just created.

#### Parameters

`pAllocator`

A pointer to the [ID3D12CommandAllocator](execution.md#command-storage) object that the device creates command lists from.

#### Return values

Returns **S\_OK** if successful; otherwise, returns one of the following values:

- **E\_FAIL** if the command list was not in the "closed" state when the **Reset** call was made, or the per-device limit would have been exceeded.
- **E\_OUTOFMEMORY** if the operating system ran out of memory.
- **E\_INVALIDARG** if the allocator is currently being used with another command list in the "recording" state or if the specified allocator was created with the wrong type.

See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="api-id3d12videoprocesscommandlist2-setprotectedresourcesession"></a>

### ID3D12VideoProcessCommandList2::SetProtectedResourceSession

#### Declaration

```cpp
void SetProtectedResourceSession(
    ID3D12ProtectedResourceSession *pProtectedResourceSession);
```

#### Behavior

Specifies whether or not protected resources can be accessed by subsequent commands in the video process command list. By default, no protected resources are enabled.

<ins><!-- d3d12-review-inline:begin:video-process:AB-id3d12videoprocesscommandlist2-setprotectedresourcesession-contract:0:authored:migration-b486de2c6a7588d8-0 -->This changes the command list's protection context and preserves ordinary
bindings. See [Protected video](video.md#protected-video-support), [Protection state](command-list-state.md#protection), and [Predication policies](counters-queries-and-predication.md#predication-operation-matrix).<!-- d3d12-review-inline:end:video-process:AB-id3d12videoprocesscommandlist2-setprotectedresourcesession-contract:0:authored:migration-b486de2c6a7588d8-0 --></ins>

#### Parameters

`pProtectedResourceSession`

After calling **SetProtectedResourceSession** with a valid session, protected resources of the same type can refer to that session. After calling **SetProtectedResourceSession** with **NULL**, no protected resources can be accessed.

## Processing arguments and calls

<a id="process-argument-rules"></a>

### Common processing argument rules

<a id="shared-processing-argument-rules"></a>

<ins><!-- d3d12-review-inline:begin:video-process:N-call-contract:0:authored:migration-18b1e28eed2fbec5-0 -->`pVideoProcessor` supplies the immutable configuration.
`NumInputStreams` must match its number of input stream descriptions.
`pInputArguments[i]` corresponds to creation description `i`.
`pOutputArguments` describes the output views and target rectangle.
Input, reference and output picture formats must match the corresponding processor descriptions.<!-- d3d12-review-inline:end:video-process:N-call-contract:0:authored:migration-18b1e28eed2fbec5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:14:modified:frames -->`ProcessFrames` uses each creation description's `FieldType`.
`ProcessFrames1` and `ProcessFrames2` use the `FieldType` in each
[`D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS1`](#d3d12-video-process-input-stream-arguments1) or
[`D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS2`](#d3d12-video-process-input-stream-arguments2) entry for that call, respectively. This permits mixed
progressive/interlaced content without recreating the processor merely to
change field type. It does not remove capability requirements for the actual
field type and processing tuple.<!-- d3d12-review-inline:end:video-processing:retailvideo621:14:modified:frames --></ins>

<!-- d3d12-review-context:begin:video-processing:requirements-20261218:0:modified:picture-requirements -->
Input, reference and output pictures must be non-reserved 2D textures with one mip level. Subresource indices must be in range and select plane 0 for planar pictures. The runtime checks the stream count, picture dimensions and formats, subresources, video architecture and heap restrictions. When [`IOCoherent`](video.md#d3d12-feature-data-video-architecture) is false, the runtime’s video heap check for pictures and LUT resources accepts `DEFAULT`, `UPLOAD` and `GPU_UPLOAD` heaps, and `CUSTOM` heaps whose CPU page property is not `WRITE_BACK`.

Rectangle coordinates must be nonnegative and the rectangles must not be inverted. The runtime checks source sizes and nonempty destination sizes against the configured ranges. It also checks input flags and whether the processor enables the requested orientation and blending operations.

The recording methods report errors through [Close](#process-close).
<!-- d3d12-review-context:end:video-processing:requirements-20261218:0:modified:picture-requirements -->

<a id="process-nested-arrays"></a>

<ins><!-- d3d12-review-inline:begin:video-process:N-call-contract:3:authored:migration-136f732ed0d47197-0 -->**Nested CPU pointer qualification:** The published reference-set contract
allows null subresource arrays to mean subresource zero. The inspected runtime
validation path indexes these arrays directly, and recording forwards some
subresource pointers to the driver. It is not established that every
implementation honors the published default. No universal post-call release
point is established for every nested CPU array. See
[Processing model and common contracts](#process-model) for resource and object
lifetime through GPU completion.<!-- d3d12-review-inline:end:video-process:N-call-contract:3:authored:migration-136f732ed0d47197-0 --></ins>

<a id="source-s08-032"></a>

### Scaling reference-only DPB pictures

The following rules <ins><!-- d3d12-review-inline:begin:video-encoding-controls:S08-032:1:modified:source-0c5e96a40768596e-0-0 -->apply to<!-- d3d12-review-inline:end:video-encoding-controls:S08-032:1:modified:source-0c5e96a40768596e-0-0 --></ins> <ins><!-- d3d12-review-inline:begin:video-encoding-controls:retailvideo621:70:modified:dpb -->`ID3D12VideoProcessCommandList::ProcessFrames` for this feature. They also apply to [ProcessFrames1](#process-frames1) and [ProcessFrames2](#process-frames2):<!-- d3d12-review-inline:end:video-encoding-controls:retailvideo621:70:modified:dpb --></ins>

- <ins><!-- d3d12-review-inline:begin:video-encoding-controls:S08-032:2 -->`D3D12_VIDEO_SCALE_SUPPORT_FLAG_DPB_ENCODER_RESOURCES` needs to be reported for the command arguments passed to `ProcessFrames`.<!-- d3d12-review-inline:end:video-encoding-controls:S08-032:2 --></ins>
- Only 1 input stream with `D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY` passed to `ProcessFrames` (e.g no blending)
- The `ID3D12Resource` objects for input/output streams must have the same `D3D12_RESOURCE_DESC` properties:
    - `Dimension`
    - `MipLevels`
    - `Format`
    - Both must have `D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY` in `Flags`
- `D3D12_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS.TargetRectangle` must cover the entire `D3D12_VIDEO_PROCESS_OUTPUT_STREAM` texture dimensions. (e.g no additional transforms)
- Restrictions to other transforms in `D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS`:
    - `D3D12_VIDEO_PROCESS_TRANSFORM` must contain `D3D12_VIDEO_PROCESS_ORIENTATION_DEFAULT`
    - `SourceRectangle` must cover the entire input texture. The canonical [transform contract](#d3d12-video-process-transform) defines source coordinates relative to the input surface and `DestinationRectangle` coordinates relative to the output surface.
    - **Local source conflict:** the encoding source also says `DestinationRectangle` must cover the input dimensions. That destination-extent requirement is withheld because it conflicts with output-relative placement and meaningful downscaling. This does not substitute a new special-path requirement that the destination cover the full output texture; the permitted destination extent for reference-only DPB scaling needs specialist reconciliation. The separate full-output `TargetRectangle` requirement above and all other restrictions in this list remain.
    - `D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAGS`, `D3D12_VIDEO_PROCESS_INPUT_STREAM_RATE` are ignored by the driver.
    - `FilterLevels` is ignored (since `D3D12_VIDEO_PROCESS_FILTER_FLAGS` are restricted in `ID3D12VideoProcessor` objects to use this feature)
    - <ins><!-- d3d12-review-inline:begin:video-encoding-controls:weekend-alpha-enable-member:0 -->`D3D12_VIDEO_PROCESS_ALPHA_BLENDING.Enable`<!-- d3d12-review-inline:end:video-encoding-controls:weekend-alpha-enable-member:0 --></ins> must be `FALSE`.

- <ins><!-- d3d12-review-inline:begin:video-encoding-controls:retailvideo621:71:modified:dpb -->Processor creation restrictions for reference-only picture scaling:<!-- d3d12-review-inline:end:video-encoding-controls:retailvideo621:71:modified:dpb --></ins>
    - `D3D12_VIDEO_PROCESS_OUTPUT_STREAM_DESC.AlphaFillMode` must be `D3D12_VIDEO_PROCESS_ALPHA_FILL_MODE_OPAQUE`
    - `D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC.EnableOrientation` must be `FALSE`.
    - `D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC.FilterFlags` must be `D3D12_VIDEO_PROCESS_FILTER_FLAG_NONE`.
    - `D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC.DeinterlaceMode` must be `D3D12_VIDEO_PROCESS_DEINTERLACE_FLAG_NONE`.
    - `D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC.EnableAlphaBlending` must be `FALSE`.
    - <ins><!-- d3d12-review-inline:begin:video-encoding-controls:weekend-luma-enable-member:0 -->`D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC.LumaKey.Enable`<!-- d3d12-review-inline:end:video-encoding-controls:weekend-luma-enable-member:0 --></ins> must be `FALSE`.
    - `D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC.EnableAutoProcessing` must be `FALSE`.
    - <ins><!-- d3d12-review-inline:begin:video-encoding-controls:retailvideo621:72:authored:dpb -->For [`D3D12_VIDEO_PROCESS_INPUT_STREAM_DESC1`](#d3d12-video-process-input-stream-desc1), `ConfigurationLUT.ConfigFlags` must be `D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAG_NONE`.<!-- d3d12-review-inline:end:video-encoding-controls:retailvideo621:72:authored:dpb --></ins>

- For drivers requiring texture array DPB allocations, `ID3D12VideoProcessCommandList::ProcessFrames` will allow the input/output streams to be downscaled from `{RegularSizeDPBTexArray + RegularSizeSubres}` into `{DownscaledDPBTexArray + DownscaledSubres}` in `D3D12_VIDEO_PROCESS_INPUT_STREAM` and `D3D12_VIDEO_PROCESS_OUTPUT_STREAM` arguments respectively.

<a id="d3d12-video-process-reference-set"></a>

### D3D12_VIDEO_PROCESS_REFERENCE_SET

Contains the reference frames needed to perform video processing. <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:35:authored:revision -->See [reference counts and bob fallback](#process-reference-limits).<!-- d3d12-review-inline:end:video-processing:destination-20261218:35:authored:revision --></ins>

```cpp
typedef struct D3D12_VIDEO_PROCESS_REFERENCE_SET
{
    UINT NumPastFrames;
    ID3D12Resource **ppPastFrames;
    UINT *pPastSubresources;
    UINT NumFutureFrames;
    ID3D12Resource **ppFutureFrames;
    UINT *pFutureSubresources;
} D3D12_VIDEO_PROCESS_REFERENCE_SET;
```

#### Members

`NumPastFrames`

The number of past reference frames provided in *ppPastFrames*.

`ppPastFrames`

A pointer to an array of [ID3D12Resource](resources.md#resource-storage) surfaces. The number of elements in the array is *NumPastFrames*.

`pPastSubresources`

An array of subresource indices for the list of *ppPastFrames* textures. <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:36:modified:revision -->The published default for `NULL` is subresource 0 for each resource, but [runtime handling and array lifetime](#process-nested-arrays) remain unresolved.<!-- d3d12-review-inline:end:video-processing:destination-20261218:36:modified:revision --></ins>

`NumFutureFrames`

The number of future reference frames provided in *<ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_reference_set-members:7:modified:source-82d7a8f9a882aae4-0-0 -->ppFutureFrames<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_reference_set-members:7:modified:source-82d7a8f9a882aae4-0-0 --></ins>*.

`ppFutureFrames`

A pointer to an array of [ID3D12Resource](resources.md#resource-storage) surfaces. The number of elements in the array is *NumFutureFrames*.

`pFutureSubresources`

An array of subresource indices for the list of *ppFutureFrames* textures. <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:37:modified:revision -->The published default for `NULL` is subresource 0 for each resource, but [runtime handling and array lifetime](#process-nested-arrays) remain unresolved.<!-- d3d12-review-inline:end:video-processing:destination-20261218:37:modified:revision --></ins>

<a id="d3d12-video-process-input-stream"></a>

### D3D12_VIDEO_PROCESS_INPUT_STREAM

Contains input information for the video processor blend functionality.

```cpp
typedef struct D3D12_VIDEO_PROCESS_INPUT_STREAM
{
    ID3D12Resource *pTexture2D;
    UINT Subresource;
    D3D12_VIDEO_PROCESS_REFERENCE_SET ReferenceSet;
} D3D12_VIDEO_PROCESS_INPUT_STREAM;
```

#### Members

`pTexture2D`

An [ID3D12Resource](resources.md#resource-storage) representing the current input field or frame.

`Subresource`

The subresource index to use within *pTexture2D*.

`ReferenceSet`

A [D3D12_VIDEO_PROCESS_REFERENCE_SET](#d3d12-video-process-reference-set) containing the set of references for video processing. Some video processing algorithms require forward or backward frame references. For more information, see [D3D12_FEATURE_VIDEO_PROCESS_REFERENCE_INFO](#d3d12-feature-data-video-process-reference-info).

<a id="d3d12-video-process-transform"></a>

### D3D12_VIDEO_PROCESS_TRANSFORM

Specifies transform parameters for video processing. Used by the [D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS](#d3d12-video-process-input-stream-arguments) structure.

```cpp
typedef struct D3D12_VIDEO_PROCESS_TRANSFORM
{
    D3D12_RECT SourceRectangle;
    D3D12_RECT DestinationRectangle;
    D3D12_VIDEO_PROCESS_ORIENTATION Orientation;
} D3D12_VIDEO_PROCESS_TRANSFORM;
```

#### Members

`SourceRectangle`

Specifies the source rectangle of the transform. This is the portion of the input surface that is blitted to the destination surface. The source rectangle is given in pixel coordinates, relative to the input surface.

`DestinationRectangle`

Specifies the destination rectangle of the transform. This is the portion of the output surface that receives the blit for this stream. The destination rectangle is given in pixel coordinates, relative to the output surface.

`Orientation`

The rotation and flip operation to apply to the source. Source and Destination rectangles are specified in post orientation coordinates.

#### Remarks

For stereo formats, the orientation is applied before the stereo format is applied.

<ins><!-- d3d12-review-inline:begin:video-process:N-rect-qualification:0:authored:migration-dfb1f428e9d44e96-0 -->The per-stream `DestinationRectangle`
positions that stream. The output `TargetRectangle` bounds the region that is
drawn or background-filled. **Coordinate qualification:** This reference does not define chroma-edge
alignment, clipping, interpolation, sample positions or a vendor-independent
coordinate or precision algorithm.<!-- d3d12-review-inline:end:video-process:N-rect-qualification:0:authored:migration-dfb1f428e9d44e96-0 --></ins>

<a id="d3d12-video-process-orientation"></a>

### D3D12_VIDEO_PROCESS_ORIENTATION

Specifies an orientation operation to be performed by a video processor.

```cpp
typedef enum D3D12_VIDEO_PROCESS_ORIENTATION
{
    D3D12_VIDEO_PROCESS_ORIENTATION_DEFAULT = 0,
    D3D12_VIDEO_PROCESS_ORIENTATION_FLIP_HORIZONTAL = 1,
    D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_90 = 2,
    D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_90_FLIP_HORIZONTAL = 3,
    D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_180 = 4,
    D3D12_VIDEO_PROCESS_ORIENTATION_FLIP_VERTICAL = 5,
    D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_270 = 6,
    D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_270_FLIP_HORIZONTAL = 7,
} D3D12_VIDEO_PROCESS_ORIENTATION;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_PROCESS_ORIENTATION_DEFAULT` | No change in orientation. 0 degrees. |
| `D3D12_VIDEO_PROCESS_ORIENTATION_FLIP_HORIZONTAL` | The image is flipped horizontally. |
| `D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_90` | The image is rotated 90 degrees clockwise. |
| `D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_90_FLIP_HORIZONTAL` | The image is rotated 90 degrees clockwise and then flipped horizontally. |
| `D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_180` | The image is rotated 180 degrees clockwise. |
| `D3D12_VIDEO_PROCESS_ORIENTATION_FLIP_VERTICAL` | The image is flipped vertically. |
| `D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_270` | The image is rotated 270 degrees clockwise. |
| `D3D12_VIDEO_PROCESS_ORIENTATION_CLOCKWISE_270_FLIP_HORIZONTAL` | The image is rotated 270 degrees clockwise and then flipped horizontally. |

<a id="d3d12-video-process-input-stream-rate"></a>

### D3D12_VIDEO_PROCESS_INPUT_STREAM_RATE

Provides information about the stream rate.

```cpp
typedef struct D3D12_VIDEO_PROCESS_INPUT_STREAM_RATE
{
    UINT OutputIndex;
    UINT InputFrameOrField;
} D3D12_VIDEO_PROCESS_INPUT_STREAM_RATE;
```

#### Members

`OutputIndex`

The zero-based index number of the output frame. The OutputIndex member is a zero-based cyclic number that indicates the frame index number of the output. The driver uses this output-index information to perform the video processing in a certain pattern or cycle, especially when the driver performs deinterlacing or frame-rate conversion. For example, with the following output-index pattern, the driver performs the indicated video processing:

- Progressive format at normal and half rate:
    - *OutputIndex* = 0, 0,...
- Progressive format at 2/1 custom rate (double frame-rate conversion, OutputFrames=2):
    - *OutputIndex* = 0, 1, 0, 1,...
- Interlaced format at normal rate:
    - *OutputIndex* = 0, 1, 0, 1,... (0: first field, 1: second field)
- Interlaced format at half rate:
    - *OutputIndex* = 0, 0,... (for example, first and second fields are blended to one frame)
- Interlaced at 4/5 custom rate (3:2 inverse telecine, OutputFrames=4):
    - *OutputIndex* = 0, 1, 2, 3, 0, 1, 2, 3,... (0:A, 1:B, 2:C, 3:D film frame)

`InputFrameOrField`

The zero-based index number of the input frame or field. The InputFrameOrField member is a zero-based number that indicates the frame or the field number of the input surface. For example, with the following <ins><!-- d3d12-review-inline:begin:video-process:weekend-style-input-frame-or-field:0 -->input frame or field<!-- d3d12-review-inline:end:video-process:weekend-style-input-frame-or-field:0 --></ins> number, the driver can perform the indicated video processing:

- Progressive format and interlaced format at normal rate:
    - *InputFrameOrField* = 0, 1, 2,...
- Progressive format and interlaced format at half rate:
    - *InputFrameOrField* = 0, 2, 4,...
- Interlaced format at 4/5 custom rate (3:2 inverse telecine, OutputFrames=4 and InputFrameOrField=10):
    - *InputFrameOrField* = 0, 0, 0, 0, 10, 10, 10, 10, 20, 20, 20, 20,...
- Interlaced format at 4/15 custom rate (8:7 inverse telecine, OutputFrames=2 and InputFrameOrField=15):
    - *InputFrameOrField* = 0, 0, 15, 15, 30, 30,...

<a id="d3d12-video-process-input-stream-flags"></a>

### D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAGS

Specifies flags for video processing input streams. Used by the [D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS](#d3d12-video-process-input-stream-arguments) structure.

```cpp
typedef enum D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAGS
{
    D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAG_FRAME_DISCONTINUITY = 0x1,
    D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAG_FRAME_REPEAT = 0x2,

} D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAGS;
```

#### Constants

| Value | Meaning |
|---|---|
| `D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAG_NONE` | No flags specified. |
| `D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAG_FRAME_DISCONTINUITY` | Set this flag when not processing frames in order, such as seeking between frames |
| `D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAG_FRAME_REPEAT` | Set this flag when applying video process operation to the same set of inputs. |

<a id="d3d12-video-process-alpha-blending"></a>

### D3D12_VIDEO_PROCESS_ALPHA_BLENDING

Specifies alpha blending parameters for video processing. Used by the [D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS](#d3d12-video-process-input-stream-arguments) structure.

```cpp
typedef struct D3D12_VIDEO_PROCESS_ALPHA_BLENDING
{
    BOOL Enable;
    FLOAT Alpha;
} D3D12_VIDEO_PROCESS_ALPHA_BLENDING;
```

#### Members

`Enable`

A boolean value specifying whether alpha blending is enabled.

`Alpha`

The planar alpha value. The value can range from 0.0 (transparent) to 1.0 (opaque). If *Enable* is FALSE, this parameter is ignored.

#### Remarks

For each pixel, the destination color value is computed as follows:

`Cd = Cs * (As * Ap * Ae) + Cd * (1.0 - As * Ap * Ae)`

where:

- Cd = The color value of the destination pixel
- Cs = The color value of the source pixel
- As = The per-pixel source alpha
- Ap = The planar alpha value
- Ae = The palette-entry alpha value, or 1.0 (palette-entry alpha values apply only to palettized color formats)

<ins><!-- d3d12-review-inline:begin:video-process:N-blend-qualification:0:authored:migration-3f4d89dda8f3eb4b-0 -->**Numeric qualification:** The expression describes color blending. It is not
a complete precision, rounding, saturation or color space conversion
specification. The palette entry term does not establish support for any
palettized resource format. For the linear-light blending sequence with LUTs, see [ProcessFrames2](#process-frames2).<!-- d3d12-review-inline:end:video-process:N-blend-qualification:0:authored:migration-3f4d89dda8f3eb4b-0 --></ins>

<a id="d3d12-video-process-input-stream-arguments"></a>

### D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS

Specifies input stream arguments for an input stream passed to <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_input_stream_arguments-summary:0:modified:source-3c9c624d4a92cdb8-0-0 -->[ID3D12VideoProcessCommandList::ProcessFrames](#process-frames)<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_input_stream_arguments-summary:0:modified:source-3c9c624d4a92cdb8-0-0 --></ins>.

```cpp
typedef struct D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS
{
    D3D12_VIDEO_PROCESS_INPUT_STREAM InputStream[D3D12_VIDEO_PROCESS_STEREO_VIEWS];
    D3D12_VIDEO_PROCESS_TRANSFORM Transform;
    D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAGS Flags;
    D3D12_VIDEO_PROCESS_INPUT_STREAM_RATE RateInfo;
    INT FilterLevels[D3D12_VIDEO_PROCESS_MAX_FILTERS];
    D3D12_VIDEO_PROCESS_ALPHA_BLENDING AlphaBlending;
} D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS;
```

#### Members

`InputStream[2]`

An array of [D3D12_VIDEO_PROCESS_INPUT_STREAM](#d3d12-video-process-input-stream) structures containing the set of references for video processing. If the stereo format is <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_input_stream_arguments-members:1 -->[D3D12_VIDEO_FRAME_STEREO_FORMAT_SEPARATE](#d3d12-video-frame-stereo-format)<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_input_stream_arguments-members:1 --></ins>, then two sets of input streams must be supplied. For all other stereo formats, the first set of references must be supplied, and the second should be zero initialized.

`Transform`

A [D3D12_VIDEO_PROCESS_TRANSFORM](#d3d12-video-process-transform) structure specifying the flip, rotation, scale and destination translation for the video input.

`Flags`

A value from the [D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAGS](#d3d12-video-process-input-stream-flags) enumeration specifying the options for the input stream.

`RateInfo`

A [D3D12_VIDEO_PROCESS_INPUT_STREAM_RATE](#d3d12-video-process-input-stream-rate) structure specifying the framerate and input and output indices for framerate conversion and deinterlacing.

`FilterLevels[32]`

The level to apply for each enabled filter. <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:39:modified:revision -->Index the array by [D3D12_VIDEO_PROCESS_FILTER](#d3d12-video-process-filter).<!-- d3d12-review-inline:end:video-processing:destination-20261218:39:modified:revision --></ins> Specify 0<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:40:modified:revision -->, not the reported `Default` value,<!-- d3d12-review-inline:end:video-processing:destination-20261218:40:modified:revision --></ins> if a filter is not enabled or the filter index is reserved.

`AlphaBlending`

A [D3D12_VIDEO_PROCESS_ALPHA_BLENDING](#d3d12-video-process-alpha-blending) structure specifying the planar alpha for an input stream on the video processor.

<a id="d3d12-video-process-input-stream-arguments1"></a>

### D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS1

Specifies input stream arguments for an input stream passed to [ID3D12VideoProcessCommandList1::ProcessFrames1](#process-frames1), which supports changing the field type for each call.

```cpp
typedef struct D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS1
{
    D3D12_VIDEO_PROCESS_INPUT_STREAM InputStream[D3D12_VIDEO_PROCESS_STEREO_VIEWS];
    D3D12_VIDEO_PROCESS_TRANSFORM Transform;
    D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAGS Flags;
    D3D12_VIDEO_PROCESS_INPUT_STREAM_RATE RateInfo;
    INT FilterLevels[D3D12_VIDEO_PROCESS_MAX_FILTERS];
    D3D12_VIDEO_PROCESS_ALPHA_BLENDING AlphaBlending;
    D3D12_VIDEO_FIELD_TYPE FieldType;
} D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS1;
```

<ins><!-- d3d12-review-inline:begin:video-process:N-args1-common:0:authored:migration-eb07afbdf3af7349-0 -->The common members have the same meanings as
[`D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS`](#d3d12-video-process-input-stream-arguments).
<!-- d3d12-review-inline:end:video-process:N-args1-common:0:authored:migration-eb07afbdf3af7349-0 --></ins>

#### Members

`FieldType`

A value from the [D3D12_VIDEO_FIELD_TYPE](#d3d12-video-field-type) enumeration specifying the interlaced field type of the input source.

<a id="d3d12-video-process-input-stream-arguments2"></a>

### D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS2

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:56:authored:transform -->The common members, including the per-call `FieldType`, have the meanings defined by [D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS1](#d3d12-video-process-input-stream-arguments1).<!-- d3d12-review-inline:end:video-processing:retailvideo621:56:authored:transform --></ins>

```cpp
typedef struct D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS2
{
    D3D12_VIDEO_PROCESS_INPUT_STREAM InputStream[D3D12_VIDEO_PROCESS_STEREO_VIEWS];
    D3D12_VIDEO_PROCESS_TRANSFORM Transform;
    D3D12_VIDEO_PROCESS_INPUT_STREAM_FLAGS Flags;
    D3D12_VIDEO_PROCESS_INPUT_STREAM_RATE RateInfo;
    INT FilterLevels[D3D12_VIDEO_PROCESS_MAX_FILTERS];
    D3D12_VIDEO_PROCESS_ALPHA_BLENDING AlphaBlending;
    D3D12_VIDEO_FIELD_TYPE FieldType;
    D3D12_VIDEO_PROCESS_TRANSFORM_LUT LUTMode;
} D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS2;
```

#### Members

[`LUTMode`](#d3d12-video-process-transform-lut)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:57:authored:transform -->Transform and lookup tables for this stream in [ProcessFrames2](#process-frames2).<!-- d3d12-review-inline:end:video-processing:retailvideo621:57:authored:transform --></ins>

<a id="d3d12-video-process-transform-lut"></a>

### D3D12_VIDEO_PROCESS_TRANSFORM_LUT

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:58:authored:transform -->For an enabled transform, the application must supply non-reserved textures with valid subresource indices. The tables and any spacing curve must be available for video processing reads (`D3D12_RESOURCE_STATE_VIDEO_PROCESS_READ` with legacy barriers).<!-- d3d12-review-inline:end:video-processing:retailvideo621:58:authored:transform --></ins>

```cpp
typedef enum D3D12_VIDEO_PROCESS_LUT_UPDATE_FLAGS
{
    D3D12_VIDEO_PROCESS_LUT_UPDATE_FLAG_NONE = 0x0,
    D3D12_VIDEO_PROCESS_LUT_UPDATE_FLAG_CSC = 0x1,
    D3D12_VIDEO_PROCESS_LUT_UPDATE_FLAG_1DLUT = 0x2,
    D3D12_VIDEO_PROCESS_LUT_UPDATE_FLAG_1DLUT_SPACING = 0x4,
    D3D12_VIDEO_PROCESS_LUT_UPDATE_FLAG_3DLUT = 0x8,
} D3D12_VIDEO_PROCESS_LUT_UPDATE_FLAGS;

typedef struct D3D12_VIDEO_PROCESS_TRANSFORM_LUT
{
    D3D12_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION Configuration;

    D3D12_VIDEO_PROCESS_LUT_UPDATE_FLAGS UpdateFlags;

    float pCSCMatrix[4][3];

    ID3D12Resource* p1DLUTtransform;
    UINT Subresource1DLUT;
    ID3D12Resource* p1DLUTInputSpacing;
    UINT Subresource1DLUTInputSpacing;

    ID3D12Resource* p3DLUTTransform;
} D3D12_VIDEO_PROCESS_TRANSFORM_LUT;
```

#### Members

[`Configuration`](#d3d12-video-process-lut-transform-configuration)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:59:authored:transform -->To enable the transform, the processor must have LUT processing enabled for this stream. Chroma siting, both table formats, output color space, interpolation mode and cube size must match its configuration.<!-- d3d12-review-inline:end:video-processing:retailvideo621:59:authored:transform --></ins>

`UpdateFlags`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:60:authored:transform -->Set `CSC`, `1DLUT`, `1DLUT_SPACING` or `3DLUT` for each changed matrix, table, spacing curve or cube, respectively. On later calls, the application must supply unchanged data for each component whose flag is clear.<!-- d3d12-review-inline:end:video-processing:retailvideo621:60:authored:transform --></ins>

`pCSCMatrix`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:61:authored:transform -->Color conversion matrix applied before the 1D lookup. For example, for input channels `x`, output component `j` before clamping is `x[0] * pCSCMatrix[0][j] + x[1] * pCSCMatrix[1][j] + x[2] * pCSCMatrix[2][j] + pCSCMatrix[3][j]`.<!-- d3d12-review-inline:end:video-processing:retailvideo621:61:authored:transform --></ins>

`p1DLUTtransform`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:62:authored:transform -->Required Texture1D with width `Native1DLUTSize`, format `Format1DLUT` and `D3D12_RESOURCE_FLAG_VIDEO_PROCESS_1DLUT_ONLY`.<!-- d3d12-review-inline:end:video-processing:retailvideo621:62:authored:transform --></ins>

`Subresource1DLUT`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:63:authored:transform -->Index of the 1D table subresource.<!-- d3d12-review-inline:end:video-processing:retailvideo621:63:authored:transform --></ins>

`p1DLUTInputSpacing`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:64:authored:transform -->Each spacing texel gives the input position of the corresponding 1D table entry. `NULL` selects uniform spacing. A spacing curve requires `1DLUT_SPACING_CURVE` support and a `DXGI_FORMAT_R16_FLOAT` Texture1D of width `Native1DLUTSize`. For example, with uniform spacing and `N` entries, entry `i` is at `i / (N - 1)`.<!-- d3d12-review-inline:end:video-processing:retailvideo621:64:authored:transform --></ins>

`Subresource1DLUTInputSpacing`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:65:authored:transform -->Index of the spacing curve subresource when supplied.<!-- d3d12-review-inline:end:video-processing:retailvideo621:65:authored:transform --></ins>

`p3DLUTTransform`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:66:authored:transform -->Required Texture3D with format `Format3DLUT` and `D3D12_RESOURCE_FLAG_VIDEO_PROCESS_3DLUT_ONLY`. Width, height and depth must each equal the edge length selected by `Dimension3DLUT`. For example, for RGB input to the cube, R, G and B address X, Y and Z, respectively.<!-- d3d12-review-inline:end:video-processing:retailvideo621:66:authored:transform --></ins>

<a id="d3d12-video-process-output-stream"></a>

### D3D12_VIDEO_PROCESS_OUTPUT_STREAM

Represents the output stream for video processing commands. Points to the target surface for the processing operation.

```cpp
typedef struct D3D12_VIDEO_PROCESS_OUTPUT_STREAM
{
    ID3D12Resource* pTexture2D;
    UINT Subresource;
} D3D12_VIDEO_PROCESS_OUTPUT_STREAM;
```

#### Members

`pTexture2D`

A pointer to a [ID3D12Resource](resources.md#resource-storage) representing the output surfaces for the video process command.

`Subresource`

The subresource <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_output_stream-members:3:modified:source-a289d897a41439ee-0-0 -->index<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_output_stream-members:3:modified:source-a289d897a41439ee-0-0 --></ins> to use within the resource specified <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_output_stream-members:3:modified:source-a289d897a41439ee-0-1 -->by *pTexture2D*<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_output_stream-members:3:modified:source-a289d897a41439ee-0-1 --></ins>.

<a id="d3d12-video-process-output-stream-arguments"></a>

### D3D12_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS

Specifies output stream arguments for the output passed to <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_output_stream_arguments-summary:0 -->[ID3D12VideoProcessCommandList::ProcessFrames](#process-frames)<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_output_stream_arguments-summary:0 --></ins>.

```cpp
typedef struct D3D12_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS
{
    D3D12_VIDEO_PROCESS_OUTPUT_STREAM OutputStream[D3D12_VIDEO_PROCESS_STEREO_VIEWS];
    D3D12_RECT TargetRectangle;
} D3D12_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS;
```

#### Members

`OutputStream[2]`

An array of [D3D12_VIDEO_PROCESS_OUTPUT_STREAM](#d3d12-video-process-output-stream) structures representing the output surfaces for the video process command. If stereo output is enabled, index zero contains the left output while <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_output_stream_arguments-members:1:modified:migration-acbc0fa54017b90c-0 -->index 1 contains the right output<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_output_stream_arguments-members:1:modified:migration-acbc0fa54017b90c-0 --></ins>. If stereo output is not enabled, only index 0 is used to specify the output while <ins><!-- d3d12-review-inline:begin:video-process:P-d3d12_video_process_output_stream_arguments-members:1:modified:migration-8372db8e82832a5e-1 -->index 1 should be zero initialized<!-- d3d12-review-inline:end:video-process:P-d3d12_video_process_output_stream_arguments-members:1:modified:migration-8372db8e82832a5e-1 --></ins>. <ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:44:authored:revision -->For mono output, the runtime rejects a non-null `OutputStream[1].pTexture2D` or a nonzero `OutputStream[1].Subresource`.<!-- d3d12-review-inline:end:video-processing:destination-20261218:44:authored:revision --></ins>

`TargetRectangle`

The target rectangle is the area within the destination surface where the output will be drawn. The target rectangle is given in pixel coordinates, relative to the destination surface.

<a id="process-frames"></a>

### ID3D12VideoProcessCommandList::ProcessFrames

#### Declaration

```cpp
void ProcessFrames(
  ID3D12VideoProcessor                              *pVideoProcessor,
  const D3D12_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS *pOutputArguments,
  UINT                                              NumInputStreams,
  const D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS  *pInputArguments
);
```

#### Behavior

Records a video processing operation to the command list, operating on one or more input samples and writing the result to an output surface.

<ins><!-- d3d12-review-inline:begin:video-process:N-process-forward:0:authored:migration-ff7cbe5647d14044-0 -->See [Common processing argument rules](#process-argument-rules).<!-- d3d12-review-inline:end:video-process:N-process-forward:0:authored:migration-ff7cbe5647d14044-0 --></ins>

#### Parameters

`pVideoProcessor`

A pointer to an [ID3D12VideoProcessor](#process-objects) interface representing a video processor instance.

`pOutputArguments`

A [D3D12_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS](#d3d12-video-process-output-stream-arguments) structure specifying the output surface and output arguments.

`NumInputStreams`

The count of input streams.

`pInputArguments`

A pointer to an array of [D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS](#d3d12-video-process-input-stream-arguments) structures specifying the input parameters.

#### Return values

None

<a id="process-frames1"></a>

### ID3D12VideoProcessCommandList1::ProcessFrames1

#### Declaration

```cpp
void ProcessFrames1(
  ID3D12VideoProcessor                              *pVideoProcessor,
  const D3D12_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS *pOutputArguments,
  UINT                                              NumInputStreams,
  const D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS1 *pInputArguments
);
```

#### Behavior

Records a video processing operation to the command list, operating on one or more input samples and writing the result to an output surface. This version of the method supports changing the [D3D12_VIDEO_FIELD_TYPE](#d3d12-video-field-type) for each call, unlike [ID3D12VideoProcessCommandList::ProcessFrames](#process-frames).

<ins><!-- d3d12-review-inline:begin:video-processing:destination-20261218:19:authored:revision -->See [Common processing argument rules](#process-argument-rules).<!-- d3d12-review-inline:end:video-processing:destination-20261218:19:authored:revision --></ins>

#### Parameters

`pVideoProcessor`

A pointer to an [ID3D12VideoProcessor](#process-objects) interface representing a video processor instance.

`pOutputArguments`

A [D3D12_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS](#d3d12-video-process-output-stream-arguments) structure specifying the output surface and output arguments.

`NumInputStreams`

The count of input streams.

`pInputArguments`

A pointer to an array of [D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS1](#d3d12-video-process-input-stream-arguments1) structures specifying the input parameters.

#### Return values

None

<a id="process-frames2"></a>

### ID3D12VideoProcessCommandList5::ProcessFrames2

#### Declaration

```cpp
void ProcessFrames2(
    ID3D12VideoProcessor2* pVideoProcessor,
    const D3D12_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS* pOutputArguments,
    UINT NumInputStreams,
    const D3D12_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS2* pInputArguments);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:15:authored:frames -->Records a [video processing operation](#process-frames1) with per-stream LUT arguments. The [common processing argument rules](#process-argument-rules) apply.<!-- d3d12-review-inline:end:video-processing:retailvideo621:15:authored:frames --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:video-predicate621:0:authored:unconfirmed-lut -->The effect of [predication on frame processing and LUT updates](counters-queries-and-predication.md#process-frames2-predication) is unconfirmed.<!-- d3d12-review-inline:end:video-processing:video-predicate621:0:authored:unconfirmed-lut --></ins>

#### Parameters

`pVideoProcessor`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:16:authored:frames -->[in] Processor that defines the stream configurations.<!-- d3d12-review-inline:end:video-processing:retailvideo621:16:authored:frames --></ins>

[`pOutputArguments`](#d3d12-video-process-output-stream-arguments)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:17:authored:frames -->[in] Output views and target rectangle.<!-- d3d12-review-inline:end:video-processing:retailvideo621:17:authored:frames --></ins>

`NumInputStreams`

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:18:authored:frames -->Number of input streams configured on the processor.<!-- d3d12-review-inline:end:video-processing:retailvideo621:18:authored:frames --></ins>

[`pInputArguments`](#d3d12-video-process-input-stream-arguments2)

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:19:authored:frames -->[in] Array of `NumInputStreams` entries in processor input order.<!-- d3d12-review-inline:end:video-processing:retailvideo621:19:authored:frames --></ins>

#### Return values

None

#### LUT processing

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:20:authored:frames -->On an enabled stream, color space conversion (CSC), a 1D LUT and a 3D LUT replace the ordinary degamma and color conversion stages. The processor applies all three stages together, in that order. Other processing operations, such as rotation, scaling and blending, keep their order relative to the replaced stages.<!-- d3d12-review-inline:end:video-processing:retailvideo621:20:authored:frames --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:source-first-video-core-fixes:0:modified:channels -->`DXGI_FORMAT` specifies channel packing. The color space determines the meaning of the values. Before CSC, the processor upsamples subsampled inputs to 4:4:4 at the channel precision of `Format1DLUT`. For 4:4:4 inputs and subsampled inputs with a single view, the [DXGI_FORMAT shader view rules](https://learn.microsoft.com/en-us/windows/win32/api/dxgiformat/ne-dxgiformat-dxgi_format) determine the channel mapping. For subsampled YUV inputs with multiple views, the processor maps the upsampled values to a single RGBA view with V in R, U in G and Y in B. The CSC matrix takes R, G and B in that order and ignores alpha.<!-- d3d12-review-inline:end:video-processing:source-first-video-core-fixes:0:modified:channels --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:source-first-video-core-fixes:1:modified:clipping -->The processor clamps the CSC output and the 1D LUT output to `[0, 1]` before the next lookup. For input values outside `[0, 1]`, the application must use the CSC matrix to scale them into that range to avoid clipping.<!-- d3d12-review-inline:end:video-processing:source-first-video-core-fixes:1:modified:clipping --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:source-first-video-core-fixes:2:modified:interpolation -->The 1D LUT maps the three color channels independently. When `Native1DLUTSize` is smaller than the `2^bitdepth` entries of a full table, the hardware interpolates between entries for intermediate input values. `Format1DLUT` specifies the output format of this stage and the input format of the 3D LUT.<!-- d3d12-review-inline:end:video-processing:source-first-video-core-fixes:2:modified:interpolation --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:source-first-video-core-fixes:3:modified:precision -->The 3D LUT transforms the three channels together, using `Interpolation3DLUT` between cube entries. Both lookups ignore alpha. For a floating-point `Format3DLUT`, the hardware may use reduced precision or range internally. It must support the range needed for typical display output, including HDR displays, and maintain acceptable visual quality for the target use cases.<!-- d3d12-review-inline:end:video-processing:source-first-video-core-fixes:3:modified:precision --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:source-first-video-core-fixes:4:modified:output -->The 3D LUT produces values in `ColorSpace3DLUTOutput`. When this color space is YUV and `Format3DLUT` is RGB, the table stores V in R, U in G and Y in B. The processor blends streams in linear light, converting to linear light first if necessary. With or without blending, it converts the result to the output stream’s color space and format.<!-- d3d12-review-inline:end:video-processing:source-first-video-core-fixes:4:modified:output --></ins>

<a id="process-driver"></a>

<a id="published-driver-contracts"></a>

## Driver reference

<a id="process-ddi-associations"></a>

<a id="callback-responsibilities-and-table-associations"></a>

### DDI responsibilities and table associations

<!-- d3d12-review-alert:begin:video-process:N-ddi-table:0:authored:migration-ef56a55287b7ff2b-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Current table | Member | DDI typedef |
> |---|---|---|
> | `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnCalcPrivateVideoProcessorSize` | [`PFND3D12DDI_CALCPRIVATEVIDEOPROCESSORSIZE_0106`](#driver-processor-sizing) |
> | `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnCreateVideoProcessor` | [`PFND3D12DDI_CREATEVIDEOPROCESSOR_0106`](#driver-processor-creation) |
> | `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnDestroyVideoProcessor` | [`PFND3D12DDI_DESTROYVIDEOPROCESSOR_0021`](#pfnd3d12ddi-destroyvideoprocessor-0021) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_PROCESS_0106` | `pfnProcessFrame` | [`PFND3D12DDI_VIDEO_PROCESS_FRAME_0106`](#current-process-frame-ddi) |

<!-- d3d12-review-alert:end:video-process:N-ddi-table:0:authored:migration-ef56a55287b7ff2b-0 -->

### Capability queries and representations

<ins><!-- d3d12-review-inline:begin:video-process:N-ddi-intro:0:authored:migration-ad1a931abe7f5c5d-0 -->Private processor sizing reports CPU object storage. The separate processor size capability query reports memory pool requirements.<!-- d3d12-review-inline:end:video-process:N-ddi-intro:0:authored:migration-ad1a931abe7f5c5d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-process:N-ddi-table:1:authored:migration-9434527b82b2ce92-0 -->The runtime queries video processing capabilities through `pfnGetCaps` in the device table.
`D3D12DDICAPS_TYPE_VIDEO_0020_PROCESS_SUPPORT` uses [D3D12DDI_VIDEO_PROCESS_SUPPORT_DATA_0032](#d3d12ddi-video-process-support-data-0032).
For LUT support the runtime uses `D3D12DDICAPS_TYPE_VIDEO_0106_PROCESS_SUPPORT1` with `D3D12DDI_VIDEO_PROCESS_SUPPORT1_DATA_0106`.
`D3D12DDICAPS_TYPE_VIDEO_0020_PROCESS_REFERENCE_INFO` uses [D3D12DDI_VIDEO_PROCESS_REFERENCE_INFO_DATA_0020](#d3d12ddi-video-process-reference-info-data-0020).
`D3D12DDICAPS_TYPE_VIDEO_0020_PROCESS_MAX_INPUT_STREAMS` uses [D3D12DDI_VIDEO_PROCESS_MAX_INPUT_STREAMS_DATA_0020](#d3d12ddi-video-process-max-input-streams-data-0020).<!-- d3d12-review-inline:end:video-process:N-ddi-table:1:authored:migration-9434527b82b2ce92-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:protection-fixes:0:authored:transport -->The runtime uses `D3D12DDICAPS_TYPE_VIDEO_0032_PROCESSOR_SIZE` for [`PROCESSOR_SIZE`](#d3d12-feature-data-video-processor-size) and [`PROCESSOR_SIZE1`](#d3d12-feature-data-video-processor-size1). Starting with `D3D12DDI_FEATURE_VERSION_VIDEO_0072_0`, it uses [`D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0072`](#d3d12ddi-video-processor-size-data-0072) and sets `Protected` to `FALSE` for `PROCESSOR_SIZE` or to the application's value for `PROCESSOR_SIZE1`. Earlier layouts omit `Protected`: the runtime uses `_0043` starting with `D3D12DDI_FEATURE_VERSION_VIDEO_0043_0` and `_0032` before that.<!-- d3d12-review-inline:end:video-processing:protection-fixes:0:authored:transport --></ins>

<ins><!-- d3d12-review-inline:begin:video-processing:protection-fixes:1:authored:size2 -->For [`PROCESSOR_SIZE2`](#d3d12-feature-data-video-processor-size2), the runtime passes `Protected` and the converted input stream descriptions in [`D3D12DDI_VIDEO_PROCESSOR_SIZE2_DATA_0106`](#d3d12ddi-video-processor-size2-data-0106) with `D3D12DDICAPS_TYPE_VIDEO_0106_PROCESSOR_SIZE2`. For all three queries, `pInfo` is null and `DataSize` is the size in bytes of the selected payload.<!-- d3d12-review-inline:end:video-processing:protection-fixes:1:authored:size2 --></ins>

<ins><!-- d3d12-review-inline:begin:video-process:N-ddi-shared:0:authored:migration-01c75846824167a7-0 -->DDI stereo uses `MONO = 0`, whereas the API distinguishes `NONE = 0` and `MONO = 1`. The DDI automatic-processing `CUSTOM` bit is `0x100`, not API `0x80000000`. DDI orientation names the value-5 180-degree/horizontal-flip alias. `D3D12DDI_VIDEO_PROCESS_MAX_FILTERS_0020` is 32.<!-- d3d12-review-inline:end:video-process:N-ddi-shared:0:authored:migration-01c75846824167a7-0 --></ins>

<a id="d3d12ddi-video-field-type-0020"></a>

#### D3D12DDI_VIDEO_FIELD_TYPE_0020

```cpp
typedef enum D3D12DDI_VIDEO_FIELD_TYPE_0020
{
    D3D12DDI_VIDEO_FIELD_TYPE_0020_NONE = 0,
    D3D12DDI_VIDEO_FIELD_TYPE_0020_INTERLACED_TOP_FIELD_FIRST = 1,
    D3D12DDI_VIDEO_FIELD_TYPE_0020_INTERLACED_BOTTOM_FIELD_FIRST = 2
} D3D12DDI_VIDEO_FIELD_TYPE_0020;
```

<a id="d3d12ddi-video-frame-stereo-format-0020"></a>

#### D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020

```cpp
typedef enum D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020
{
    D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020_MONO = 0,
    D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020_HORIZONTAL = 1,
    D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020_VERTICAL = 2,
    D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020_SEPARATE = 3
} D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020;
```

<a id="d3d12ddi-video-process-feature-support-flags-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAGS_0020

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAGS_0020
{
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAG_0022_NONE = 0x0,
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAG_0020_ALPHA_FILL = 0x1,
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAG_0020_LUMA_KEY = 0x2,
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAG_0020_STEREO = 0x4,
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAG_0020_ROTATION = 0x8,
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAG_0020_FLIP = 0x10,
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAG_0020_ALPHA_BLENDING = 0x20,
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAG_0020_PIXEL_ASPECT_RATIO  = 0x40,

} D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAGS_0020;
```

<a id="d3d12ddi-video-process-deinterlace-flags-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAGS_0020

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAGS_0020
{
    D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAG_0020_NONE = 0x0,
    D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAG_0020_BOB = 0x1,
    D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAG_0020_CUSTOM = 0x80000000,

} D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAGS_0020;
```

<a id="d3d12ddi-video-process-filter-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_FILTER_0020

```cpp
typedef enum  D3D12DDI_VIDEO_PROCESS_FILTER_0020
{
    D3D12DDI_VIDEO_PROCESS_FILTER_0020_BRIGHTNESS         = 0,
    D3D12DDI_VIDEO_PROCESS_FILTER_0020_CONTRAST           = 1,
    D3D12DDI_VIDEO_PROCESS_FILTER_0020_HUE                = 2,
    D3D12DDI_VIDEO_PROCESS_FILTER_0020_SATURATION         = 3,
    D3D12DDI_VIDEO_PROCESS_FILTER_0020_NOISE_REDUCTION    = 4,
    D3D12DDI_VIDEO_PROCESS_FILTER_0020_EDGE_ENHANCEMENT   = 5,
    D3D12DDI_VIDEO_PROCESS_FILTER_0020_ANAMORPHIC_SCALING = 6,
    D3D12DDI_VIDEO_PROCESS_FILTER_0020_STEREO_ADJUSTMENT  = 7,
} D3D12DDI_VIDEO_PROCESS_FILTER_0020;
```

<a id="d3d12ddi-video-process-filter-flags-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_FILTER_FLAGS_0020

```cpp
typedef enum  D3D12DDI_VIDEO_PROCESS_FILTER_FLAGS_0020
{
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAG_0020_NONE                = 0,
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAG_0020_BRIGHTNESS          = (1 << D3D12DDI_VIDEO_PROCESS_FILTER_0020_BRIGHTNESS),
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAG_0020_CONTRAST            = (1 << D3D12DDI_VIDEO_PROCESS_FILTER_0020_CONTRAST),
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAG_0020_HUE                 = (1 << D3D12DDI_VIDEO_PROCESS_FILTER_0020_HUE),
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAG_0020_SATURATION          = (1 << D3D12DDI_VIDEO_PROCESS_FILTER_0020_SATURATION),
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAG_0020_NOISE_REDUCTION     = (1 << D3D12DDI_VIDEO_PROCESS_FILTER_0020_NOISE_REDUCTION),
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAG_0020_EDGE_ENHANCEMENT    = (1 << D3D12DDI_VIDEO_PROCESS_FILTER_0020_EDGE_ENHANCEMENT),
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAG_0020_ANAMORPHIC_SCALING  = (1 << D3D12DDI_VIDEO_PROCESS_FILTER_0020_ANAMORPHIC_SCALING),
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAG_0020_STEREO_ADJUSTMENT   = (1 << D3D12DDI_VIDEO_PROCESS_FILTER_0020_STEREO_ADJUSTMENT),

} D3D12DDI_VIDEO_PROCESS_FILTER_FLAGS_0020;
```

<a id="d3d12ddi-video-process-support-flags-0022"></a>

#### D3D12DDI_VIDEO_PROCESS_SUPPORT_FLAGS_0022

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_SUPPORT_FLAGS_0022
{
    D3D12DDI_VIDEO_PROCESS_SUPPORT_FLAG_0022_NONE                   = 0x0,
    D3D12DDI_VIDEO_PROCESS_SUPPORT_FLAG_0022_SUPPORTED              = 0x1,

} D3D12DDI_VIDEO_PROCESS_SUPPORT_FLAGS_0022;
```

<a id="d3d12ddi-video-process-auto-processing-flags-0022"></a>

#### D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS_0022

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS_0022
{
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_NONE = 0x0,
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_DENOISE = 0x01,
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_DERINGING = 0x02,
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_EDGE_ENHANCEMENT = 0x04,
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_COLOR_CORRECTION = 0x08,
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_FLESH_TONE_MAPPING = 0x10,
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_IMAGE_STABILIZATION = 0x20,
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_SUPER_RESOLUTION = 0x40,
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_ANAMORPHIC_SCALING = 0x80,
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAG_0022_CUSTOM = 0x100,

} D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS_0022;
```

<a id="d3d12ddi-video-process-filter-range-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_FILTER_RANGE_0020

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_FILTER_RANGE_0020
{
    INT   Minimum;
    INT   Maximum;
    INT   Default;
    FLOAT Multiplier;
} D3D12DDI_VIDEO_PROCESS_FILTER_RANGE_0020;
```

<a id="d3d12ddi-video-process-support-data-0032"></a>

#### D3D12DDI_VIDEO_PROCESS_SUPPORT_DATA_0032

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_SUPPORT_DATA_0032
{
    UINT NodeIndex;                                                                                                 // input
    D3D12DDI_VIDEO_SAMPLE_DESCRIPTION_0020 InputSample;                                                             // input
    D3D12DDI_VIDEO_FIELD_TYPE_0020 InputFieldType;                                                                  // input
    D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020 InputStereoFormat;                                                      // input
    DXGI_RATIONAL InputFrameRate;                                                                                   // input
    D3D12DDI_VIDEO_FORMAT_DESCRIPTION_0020 OutputFormat;                                                            // input
    D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020 OutputStereoFormat;                                                     // input
    DXGI_RATIONAL OutputFrameRate;                                                                                  // input
    D3D12DDI_VIDEO_PROCESS_SUPPORT_FLAGS_0022 SupportFlags;                                                         // output
    D3D12DDI_VIDEO_SCALE_SUPPORT_0032 ScaleSupport;                                                                 // output
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAGS_0020 FeatureSupport;                                               // output
    D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAGS_0020 DeinterlaceSupport;                                               // output
    D3D12DDI_VIDEO_PROCESS_AUTO_PROCESSING_FLAGS_0022 AutoProcessingSupport;                                        // output
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAGS_0020 FilterSupport;                                                         // output
    D3D12DDI_VIDEO_PROCESS_FILTER_RANGE_0020 FilterRangeSupport[D3D12DDI_VIDEO_PROCESS_MAX_FILTERS_0020];           // output
} D3D12DDI_VIDEO_PROCESS_SUPPORT_DATA_0032;
```

<a id="d3d12ddi-video-process-max-input-streams-data-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_MAX_INPUT_STREAMS_DATA_0020

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_MAX_INPUT_STREAMS_DATA_0020
{
    UINT NodeIndex;                                                     // input
    UINT MaxInputStreams;                                               // output
} D3D12DDI_VIDEO_PROCESS_MAX_INPUT_STREAMS_DATA_0020;
```

<a id="d3d12ddi-video-process-reference-info-data-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_REFERENCE_INFO_DATA_0020

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_REFERENCE_INFO_DATA_0020
{
    UINT NodeIndex;                                                     // input
    D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAGS_0020 DeinterlaceMode;      // input
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAGS_0020 Filters;                   // input
    D3D12DDI_VIDEO_PROCESS_FEATURE_SUPPORT_FLAGS_0020 FeatureSupport;   // input
    DXGI_RATIONAL InputFrameRate;                                       // input
    DXGI_RATIONAL OutputFrameRate;                                      // input
    BOOL EnableAutoProcessing;                                          // input
    UINT PastFrames;                                                    // output
    UINT FutureFrames;                                                  // output
} D3D12DDI_VIDEO_PROCESS_REFERENCE_INFO_DATA_0020;
```

### Processor descriptions and allocation sizes

<a id="d3d12ddi-video-process-alpha-fill-mode-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_ALPHA_FILL_MODE_0020

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_ALPHA_FILL_MODE_0020
{
  D3D12DDI_VIDEO_PROCESS_ALPHA_FILL_MODE_0020_OPAQUE         = 0,
  D3D12DDI_VIDEO_PROCESS_ALPHA_FILL_MODE_0020_BACKGROUND     = 1,
  D3D12DDI_VIDEO_PROCESS_ALPHA_FILL_MODE_0020_DESTINATION    = 2,
  D3D12DDI_VIDEO_PROCESS_ALPHA_FILL_MODE_0020_SOURCE_STREAM  = 3
} D3D12DDI_VIDEO_PROCESS_ALPHA_FILL_MODE_0020;
```

<a id="d3d12ddi-video-process-luma-key-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_LUMA_KEY_0020

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_LUMA_KEY_0020
{
    BOOL Enable;
    FLOAT Lower;
    FLOAT Upper;
} D3D12DDI_VIDEO_PROCESS_LUMA_KEY_0020;
```

<a id="d3d12ddi-video-process-output-stream-desc-0032"></a>

#### D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_DESC_0032

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_DESC_0032
{
    DXGI_FORMAT Format;
    DXGI_COLOR_SPACE_TYPE ColorSpace;
    D3D12DDI_VIDEO_PROCESS_ALPHA_FILL_MODE_0020 AlphaFillMode;
    UINT AlphaFillModeSourceStreamIndex;
    FLOAT BackgroundColor[4];
    DXGI_RATIONAL FrameRate;
    BOOL EnableStereo;
} D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_DESC_0032;
```

<a id="d3d12ddi-video-processor-input-stream-desc-0032"></a>

#### D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0032

```cpp
typedef struct D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0032
{
    DXGI_FORMAT Format;
    DXGI_COLOR_SPACE_TYPE ColorSpace;
    DXGI_RATIONAL SourceAspectRatio;
    DXGI_RATIONAL DestinationAspectRatio;
    DXGI_RATIONAL FrameRate;
    D3D12DDI_VIDEO_SIZE_RANGE_0032 SourceSizeRange;
    D3D12DDI_VIDEO_SIZE_RANGE_0032 DestinationSizeRange;
    BOOL EnableOrientation;
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAGS_0020 FilterFlags;
    D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020 StereoFormat;
    D3D12DDI_VIDEO_FIELD_TYPE_0020 FieldType;
    D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAGS_0020 DeinterlaceMode;
    BOOL EnableAlphaBlending;
    D3D12DDI_VIDEO_PROCESS_LUMA_KEY_0020 LumaKey;
    UINT NumPastFrames;
    UINT NumFutureFrames;
    BOOL EnableAutoProcessing;
} D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0032;
```

<a id="d3d12ddiarg-create-video-processor-0032"></a>

#### D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0032

```cpp
typedef struct D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0032
{
    UINT NodeMask;
    D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_DESC_0032 OutputStream;
    D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0032* pInputStreams;
    UINT NumInputStreams;
} D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0032;
```

<a id="d3d12ddi-video-processor-size-data-0032"></a>

#### D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0032

```cpp
typedef struct D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0032
{
    D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0032 VideoProcessorDesc;         // input
    UINT64 MemoryPoolL0Size;                                            // output
    UINT64 MemoryPoolL1Size;                                            // output
} D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0032;
```

<a id="d3d12ddi-video-processor-input-stream-desc-0043"></a>

#### D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0043

```cpp
typedef struct D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0043
{
    DXGI_FORMAT Format;
    DXGI_COLOR_SPACE_TYPE ColorSpace;
    DXGI_RATIONAL SourceAspectRatio;
    DXGI_RATIONAL DestinationAspectRatio;
    DXGI_RATIONAL FrameRate;
    D3D12DDI_VIDEO_SIZE_RANGE_0032 SourceSizeRange;
    D3D12DDI_VIDEO_SIZE_RANGE_0032 DestinationSizeRange;
    BOOL EnableOrientation;
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAGS_0020 FilterFlags;
    D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020 StereoFormat;
    D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAGS_0020 DeinterlaceMode;
    BOOL EnableAlphaBlending;
    D3D12DDI_VIDEO_PROCESS_LUMA_KEY_0020 LumaKey;
    UINT NumPastFrames;
    UINT NumFutureFrames;
    BOOL EnableAutoProcessing;
} D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0043;
```

<a id="d3d12ddiarg-create-video-processor-0043"></a>

#### D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0043

```cpp
typedef struct D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0043
{
    UINT NodeMask;
    D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_DESC_0032 OutputStream;
    D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0043* pInputStreams;
    UINT NumInputStreams;
} D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0043;
```

<a id="d3d12ddi-video-processor-size-data-0043"></a>

#### D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0043

```cpp
typedef struct D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0043
{
    D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0043 VideoProcessorDesc;         // input
    UINT64 MemoryPoolL0Size;                                            // output
    UINT64 MemoryPoolL1Size;                                            // output
} D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0043;
```

<a id="d3d12ddi-video-processor-size-data-0072"></a>

#### D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0072

```cpp
typedef struct D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0072
{
    UINT NodeMask;                                                   // input
    D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_DESC_0032 OutputStream;     // input
    D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0043* pInputStreams;  // input
    UINT NumInputStreams;                                            // input
    BOOL Protected;                                                  // input
    UINT64 MemoryPoolL0Size;                                         // output
    UINT64 MemoryPoolL1Size;                                         // output
} D3D12DDI_VIDEO_PROCESSOR_SIZE_DATA_0072;
```

<a id="d3d12ddi-video-processor-size2-data-0106"></a>

#### D3D12DDI_VIDEO_PROCESSOR_SIZE2_DATA_0106

```cpp
typedef struct D3D12DDI_VIDEO_PROCESSOR_SIZE2_DATA_0106
{
    UINT NodeMask;                                                   // input
    D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_DESC_0032 OutputStream;     // input
    D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0106* pInputStreams;  // input
    UINT NumInputStreams;                                            // input
    BOOL Protected;                                                  // input
    UINT64 MemoryPoolL0Size;                                         // output
    UINT64 MemoryPoolL1Size;                                         // output
} D3D12DDI_VIDEO_PROCESSOR_SIZE2_DATA_0106;
```

<a id="current-processor-abi"></a>

<a id="current-processor-creation-and-argument-layouts"></a>

### Processor creation, private storage and destruction

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAGS_0111_0
{
    D3D12DDI_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAG_0111_0_NONE = 0x0,
    D3D12DDI_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAG_0111_0_ENABLE = 0x1,
} D3D12DDI_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAGS_0111_0;
```

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_0106
{
    D3D12DDI_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_0106_TRILINEAR = 0,
    D3D12DDI_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_0106_TETRAHEDRAL = 1,
} D3D12DDI_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_0106;
```

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_0106
{
    D3D12DDI_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_0106_17x17x17 = 0,
    D3D12DDI_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_0106_33x33x33 = 1,
    D3D12DDI_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_0106_45x45x45 = 2,
    D3D12DDI_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_0106_65x65x65 = 3,
} D3D12DDI_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_0106;
```

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_0111_0
{
    D3D12DDI_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_FLAGS_0111_0 ConfigFlags;
    DXGI_COLOR_SPACE_TYPE UpsampledChromaInput;
    DXGI_FORMAT Format1DLUT;
    DXGI_FORMAT Format3DLUT;
    DXGI_COLOR_SPACE_TYPE ColorSpace3DLUTOutput;
    D3D12DDI_VIDEO_PROCESS_3DLUT_INTERPOLATION_MODE_0106 Interpolation3DLUT;
    D3D12DDI_VIDEO_PROCESS_3DLUT_TABLE_DIMENSION_0106 Dimension3DLUT;
} D3D12DDI_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_0111_0;
```

```cpp
typedef struct D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0106
{
    DXGI_FORMAT Format;
    DXGI_COLOR_SPACE_TYPE ColorSpace;
    DXGI_RATIONAL SourceAspectRatio;
    DXGI_RATIONAL DestinationAspectRatio;
    DXGI_RATIONAL FrameRate;
    D3D12DDI_VIDEO_SIZE_RANGE_0032 SourceSizeRange;
    D3D12DDI_VIDEO_SIZE_RANGE_0032 DestinationSizeRange;
    BOOL EnableOrientation;
    D3D12DDI_VIDEO_PROCESS_FILTER_FLAGS_0020 FilterFlags;
    D3D12DDI_VIDEO_FRAME_STEREO_FORMAT_0020 StereoFormat;
    D3D12DDI_VIDEO_PROCESS_DEINTERLACE_FLAGS_0020 DeinterlaceMode;
    BOOL EnableAlphaBlending;
    D3D12DDI_VIDEO_PROCESS_LUMA_KEY_0020 LumaKey;
    UINT NumPastFrames;
    UINT NumFutureFrames;
    BOOL EnableAutoProcessing;
    D3D12DDI_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_0111_0 ConfigurationLUT;
} D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0106;
```

```cpp
typedef struct D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0106
{
    UINT NodeMask;
    D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_DESC_0032 OutputStream;
    D3D12DDI_VIDEO_PROCESSOR_INPUT_STREAM_DESC_0106* pInputStreams;
    UINT NumInputStreams;
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession;
} D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0106;
```

<a id="pfnd3d12ddi-calcprivatevideoprocessorsize-0032"></a>

<a id="pfnd3d12ddi-calcprivatevideoprocessorsize-0043"></a>

#### PFND3D12DDI_CALCPRIVATEVIDEOPROCESSORSIZE_0106

<a id="driver-processor-sizing"></a>

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEVIDEOPROCESSORSIZE_0106 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0106* pArgs);
```

<ins><!-- d3d12-review-inline:begin:video-process:P-ddi-size-summary:0:modified:source-07fb10e0933b44e4-0-0 -->The *pfnCalcPrivateVideoProcessorSize* function calculates the driver object size. The D3D12 runtime allocates memory for storing the driver's<!-- d3d12-review-inline:end:video-process:P-ddi-size-summary:0:modified:source-07fb10e0933b44e4-0-0 --></ins> CPU object that represents the video processor.

##### Parameters

<ins><!-- d3d12-review-inline:begin:video-processing:ddi-parameters-PFND3D12DDI_CALCPRIVATEVIDEOPROCESSORSIZE_0106:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`pArgs`

[in] Video processor creation description.<!-- d3d12-review-inline:end:video-processing:ddi-parameters-PFND3D12DDI_CALCPRIVATEVIDEOPROCESSORSIZE_0106:0:authored:reference-completion --></ins>

##### Return values

Returns the size of the video processor in bytes.

<a id="pfnd3d12ddi-createvideoprocessor-0032"></a>

<a id="pfnd3d12ddi-createvideoprocessor-0043"></a>

#### PFND3D12DDI_CREATEVIDEOPROCESSOR_0106

<a id="driver-processor-creation"></a>

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEVIDEOPROCESSOR_0106 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_PROCESSOR_0106* pArgs, D3D12DDI_HVIDEOPROCESSOR_0020 hDrvVideoProcessor);
```

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:25:modified:creation-ddi -->`PFND3D12DDI_CREATEVIDEOPROCESSOR_0106` and `PFND3D12DDI_CALCPRIVATEVIDEOPROCESSORSIZE_0106` implement [CreateVideoProcessor](#create-video-processor), [CreateVideoProcessor1](#api-id3d12videodevice2-createvideoprocessor1) and [CreateVideoProcessor2](#create-video-processor2).<!-- d3d12-review-inline:end:video-processing:retailvideo621:25:modified:creation-ddi --></ins>

##### Parameters

<ins><!-- d3d12-review-inline:begin:video-processing:ddi-parameters-PFND3D12DDI_CREATEVIDEOPROCESSOR_0106:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`pArgs`

[in] Video processor creation description.

`hDrvVideoProcessor`

Driver video processor handle.<!-- d3d12-review-inline:end:video-processing:ddi-parameters-PFND3D12DDI_CREATEVIDEOPROCESSOR_0106:0:authored:reference-completion --></ins>

<a id="pfnd3d12ddi-destroyvideoprocessor-0021"></a>

#### PFND3D12DDI_DESTROYVIDEOPROCESSOR_0021

<a id="driver-processor-destruction"></a>

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYVIDEOPROCESSOR_0021 )( D3D12DDI_HDEVICE hDrvDevice, D3D12DDI_HVIDEOPROCESSOR_0020 hDrvVideoProcessor );
```

The *pfnDestroyVideoProcessor* function destroys a video processor.

##### Parameters

<ins><!-- d3d12-review-inline:begin:video-processing:ddi-parameters-PFND3D12DDI_DESTROYVIDEOPROCESSOR_0021:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`hDrvVideoProcessor`

Driver video processor handle.<!-- d3d12-review-inline:end:video-processing:ddi-parameters-PFND3D12DDI_DESTROYVIDEOPROCESSOR_0021:0:authored:reference-completion --></ins>

##### Return values

None

### Frame processing

<a id="d3d12ddi-video-process-references-info-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_REFERENCES_INFO_0020

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_REFERENCES_INFO_0020
{
    UINT NumPastFrames;
    D3D12DDI_HRESOURCE *hDrvPastFrames;
    UINT *pPastSubresources;
    UINT NumFutureFrames;
    D3D12DDI_HRESOURCE *hDrvFutureFrames;
    UINT *pFutureSubresources;
} D3D12DDI_VIDEO_PROCESS_REFERENCES_INFO_0020;
```

<a id="d3d12ddi-video-process-input-stream-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_0020

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_0020
{
    D3D12DDI_HRESOURCE hDrvInputTexture;
    UINT Subresource;
    D3D12DDI_VIDEO_PROCESS_REFERENCES_INFO_0020 ReferenceInfo;
} D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_0020;
```

<a id="d3d12ddi-video-process-output-stream-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_0020

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_0020
{
    D3D12DDI_HRESOURCE hDrvTexture2D;
    UINT Subresource;
} D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_0020;
```

<a id="d3d12ddi-video-process-orientation-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020
{
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020_DEFAULT = 0,
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020_FLIP_HORIZONTAL = 1,
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020_CLOCKWISE_90 = 2,
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020_CLOCKWISE_90_FLIP_HORIZONTAL = 3,
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020_CLOCKWISE_180 = 4,
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020_FLIP_VERTICAL = 5,
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020_CLOCKWISE_180_FLIP_HORIZONTAL = 5,
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020_CLOCKWISE_270 = 6,
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020_CLOCKWISE_270_FLIP_HORIZONTAL = 7
} D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020;
```

<a id="d3d12ddi-video-process-input-stream-flags-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_FLAGS_0020

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_FLAGS_0020
{
    D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_FLAG_0020_NONE = 0x0,
    D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_FLAG_0020_FRAME_DISCONTINUITY = 0x1,
    D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_FLAG_0020_FRAME_REPEAT = 0x2,
} D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_FLAGS_0020;
```

<a id="d3d12ddi-video-process-alpha-blending-0020"></a>

#### D3D12DDI_VIDEO_PROCESS_ALPHA_BLENDING_0020

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_ALPHA_BLENDING_0020
{
    BOOL Enable;
    FLOAT Alpha;
} D3D12DDI_VIDEO_PROCESS_ALPHA_BLENDING_0020;
```

<a id="d3d12ddi-video-process-transform-0032"></a>

#### D3D12DDI_VIDEO_PROCESS_TRANSFORM_0032

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_TRANSFORM_0032
{
    D3D12DDI_RECT SourceRectangle;
    D3D12DDI_RECT DestinationRectangle;
    D3D12DDI_VIDEO_PROCESS_ORIENTATION_0020 Orientation;
} D3D12DDI_VIDEO_PROCESS_TRANSFORM_0032;
```

<a id="d3d12ddi-video-process-input-stream-rate-info-0032"></a>

#### D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_RATE_INFO_0032

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_RATE_INFO_0032
{
    UINT OutputIndex;
    UINT InputFrameOrField;
} D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_RATE_INFO_0032;
```

<a id="d3d12ddiarg-video-process-output-stream-arguments-0032"></a>

#### D3D12DDIARG_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS_0032

```cpp
typedef struct D3D12DDIARG_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS_0032
{
    D3D12DDI_VIDEO_PROCESS_OUTPUT_STREAM_0020 OutputStream[2];
    D3D12DDI_RECT TargetRectangle;
} D3D12DDIARG_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS_0032;
```

#### LUT updates and input arguments

```cpp
typedef enum D3D12DDI_VIDEO_PROCESS_LUT_UPDATE_FLAGS_0111_0
{
    D3D12DDI_VIDEO_PROCESS_LUT_UPDATE_FLAG_0111_0_NONE = 0x0,
    D3D12DDI_VIDEO_PROCESS_LUT_UPDATE_FLAG_0111_0_CSC = 0x1,
    D3D12DDI_VIDEO_PROCESS_LUT_UPDATE_FLAG_0111_0_1DLUT = 0x2,
    D3D12DDI_VIDEO_PROCESS_LUT_UPDATE_FLAG_0111_0_1DLUT_SPACING = 0x4,
    D3D12DDI_VIDEO_PROCESS_LUT_UPDATE_FLAG_0111_0_3DLUT = 0x8,
} D3D12DDI_VIDEO_PROCESS_LUT_UPDATE_FLAGS_0111_0;
```

```cpp
typedef struct D3D12DDI_VIDEO_PROCESS_TRANSFORM_LUT_0111_0
{
    // LUT Compound config
    D3D12DDI_VIDEO_PROCESS_LUT_TRANSFORM_CONFIGURATION_0111_0 Configuration;

    // LUT Compound flags
    D3D12DDI_VIDEO_PROCESS_LUT_UPDATE_FLAGS_0111_0 UpdateFlags;

    // CSC
    float pCSCMatrix[4][3];

    // 1DLUT
    D3D12DDI_HRESOURCE hDrv1DLUTtransform;
    UINT Subresource1DLUT;
    D3D12DDI_HRESOURCE hDrv1DLUTInputSpacing;
    UINT Subresource1DLUTInputSpacing;

    // 3DLUT
    D3D12DDI_HRESOURCE hDrv3DLUTTransform; // No subresource for Texture3D
} D3D12DDI_VIDEO_PROCESS_TRANSFORM_LUT_0111_0;
```

<a id="d3d12ddiarg-video-process-input-stream-arguments-0032"></a>

<a id="d3d12ddiarg-video-process-input-stream-arguments-0043"></a>

<a id="process-input-arguments"></a>

```cpp
typedef struct D3D12DDIARG_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS_0106
{
    D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_0020 InputStream[2];
    D3D12DDI_VIDEO_PROCESS_TRANSFORM_0032 Transform;
    D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_FLAGS_0020 Flags;
    D3D12DDI_VIDEO_PROCESS_INPUT_STREAM_RATE_INFO_0032 RateInfo;
    INT FilterLevels[D3D12DDI_VIDEO_PROCESS_MAX_FILTERS_0020];
    D3D12DDI_VIDEO_PROCESS_ALPHA_BLENDING_0020 AlphaBlending;
    D3D12DDI_VIDEO_FIELD_TYPE_0020 FieldType;
    D3D12DDI_VIDEO_PROCESS_TRANSFORM_LUT_0111_0 LUTMode;
} D3D12DDIARG_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS_0106;
```

<a id="pfnd3d12ddi-video-process-frame-0032"></a>

<a id="pfnd3d12ddi-video-process-frame-0043"></a>

<a id="current-process-frame-ddi"></a>

<a id="driver-frame-processing"></a>

#### PFND3D12DDI_VIDEO_PROCESS_FRAME_0106

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_VIDEO_PROCESS_FRAME_0106) (
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    D3D12DDI_HVIDEOPROCESSOR_0020 hDrvVideoProcessor,
    const D3D12DDIARG_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS_0032*   pOutputParameters,
    const D3D12DDIARG_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS_0106*    pInputStreamParameters,
    UINT NumInputStreams
    );
```

<ins><!-- d3d12-review-inline:begin:video-processing:retailvideo621:24:modified:frames -->`PFND3D12DDI_VIDEO_PROCESS_FRAME_0106` implements
[ProcessFrames](#process-frames), [ProcessFrames1](#process-frames1) and [ProcessFrames2](#process-frames2).<!-- d3d12-review-inline:end:video-processing:retailvideo621:24:modified:frames --></ins>

##### Parameters

`hDrvCommandList`

The command list used to record this process frames command.

`hDrvVideoProcessor`

The video processor instance to use for this video process call. The video processor holds state for a video processing session, including required intermediate memory, cached processing data, or other temporary working space.

`pOutputParameters`

<ins><!-- d3d12-review-inline:begin:video-process:P-ddi-process-Parameters:5 -->The output arguments for the video process. The available parameters are in the [D3D12DDIARG_VIDEO_PROCESS_OUTPUT_STREAM_ARGUMENTS_0032](#d3d12ddiarg-video-process-output-stream-arguments-0032) structure.<!-- d3d12-review-inline:end:video-process:P-ddi-process-Parameters:5 --></ins>

`pInputStreamParameters`

<ins><!-- d3d12-review-inline:begin:video-process:P-ddi-process-Parameters:7 -->An array of `NumInputStreams` [D3D12DDIARG_VIDEO_PROCESS_INPUT_STREAM_ARGUMENTS_0106](#process-input-arguments) structures. The runtime supplies `FieldType` for each input from the creation description for `ProcessFrames` and from the per-call arguments for `ProcessFrames1` and `ProcessFrames2`.<!-- d3d12-review-inline:end:video-process:P-ddi-process-Parameters:7 --></ins>

`NumInputStreams`

The count of input streams.

##### Return values

None
