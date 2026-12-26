<a id="video"></a>

# Video

<ins><!-- d3d12-review-inline:begin:video:introduction:0:authored:model -->D3D12 exposes separate operations for [decoding](video-decode.md), [processing](video-processing.md) and [encoding](video-encoding.md) video. For example, a transcoder can decode a compressed frame into a texture, scale the picture with a video processor and encode the result at a lower resolution. Each operation has its own command list type and capability queries.<!-- d3d12-review-inline:end:video:introduction:0:authored:model --></ins>

<a id="decode-model"></a>

<a id="decode-objects-and-one-frame"></a>

## Decoders, decoder heaps and frame decoding

<ins><!-- d3d12-review-inline:begin:video:architecture:0:authored:decode -->The [decoder and decoder heap](video-decode.md#decode-model) hold the state for [frame decoding](video-decode.md#decode-frame-apis).<!-- d3d12-review-inline:end:video:architecture:0:authored:decode --></ins>

<a id="video-recording-lifetime"></a>

### Decode recording, ordering and lifetime

<a id="recording-ordering-and-lifetime"></a>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-recording:0:authored:migration-a5109b03ad5aa0d3-0 -->A video decode command list has type `D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE`.
The core device creates the command allocator, command list and queue. The
video interface creates the decoder and decoder heap. See
[Decode list lifecycle](video-decode.md#decode-list-lifecycle) for `ClearState`, `Close` and `Reset`.<!-- d3d12-review-inline:end:video-foundation:N-recording:0:authored:migration-a5109b03ad5aa0d3-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video:architecture:1:authored:ordering -->See [decoder ordering and lifetime](video-decode.md#video-recording-lifetime) and [decode submission and status](video-decode.md#decode-submission).<!-- d3d12-review-inline:end:video:architecture:1:authored:ordering --></ins>

<a id="video-processing-model"></a>

## Video processing

<ins><!-- d3d12-review-inline:begin:video-foundation:D158-processing-route:0:authored:migration-cd72d6a269910155-0 -->A [video processor](video-processing.md#process-model) fixes the [input and output stream descriptions](video-processing.md#process-stream-types) at creation. Each [processing call](video-processing.md#process-argument-rules) supplies the current pictures, reference pictures and operation arguments. Query [Processing capabilities](video-processing.md#process-discovery) for the supported combinations and stream limits.<!-- d3d12-review-inline:end:video-foundation:D158-processing-route:0:authored:migration-cd72d6a269910155-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:D158-processing-route:1:authored:migration-08c69cec1fb1d6f4-0 -->A video process command list has type `D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS` and is submitted to a compatible video process queue.<!-- d3d12-review-inline:end:video-foundation:D158-processing-route:1:authored:migration-08c69cec1fb1d6f4-0 --></ins>

<a id="video-encoding-model"></a>

## Encoding

<ins><!-- d3d12-review-inline:begin:video-foundation:section-encoding-model:0:authored:section-20261117-reread -->Encoding produces codec payloads from input pictures. The application codes
the remaining bitstream headers and manages reconstructed reference pictures
in the decoded picture buffer (DPB). See [Video encoding](video-encoding.md#encoding-objects) and [video encoding recording](video-encoding.md#encoding-recording).<!-- d3d12-review-inline:end:video-foundation:section-encoding-model:0:authored:section-20261117-reread --></ins>

<a id="video-motion-model"></a>

## Motion estimation and vector resolution

<ins><!-- d3d12-review-inline:begin:video-foundation:D160-motion-route:0:authored:migration-75e287dec13ad99d-0 -->A [motion estimator](video-motion-estimation.md#motion-model) compares current and reference pictures. An opaque vector heap holds its output, and a resolve writes the published vector representation into an application texture. Motion estimation and resolution use `VIDEO_ENCODE` lists, allocators and queues. See [Encode list lifecycle](#encode-list-lifecycle).<!-- d3d12-review-inline:end:video-foundation:D160-motion-route:0:authored:migration-75e287dec13ad99d-0 --></ins>

<a id="video-extension-model"></a>

## Extension commands

<ins><!-- d3d12-review-inline:begin:video-foundation:D161-extension-route:0:authored:migration-0ff860bb1a517834-0 -->A GUID identifies each [extension command](video-extension-commands.md#extension-discovery). The command defines separate parameters for creation, GPU initialization and execution, capability queries and CPU execution. For [GPU recording](video-extension-commands.md#extension-recording), use a video command list type supported by the command. [Device execution](video-extension-commands.md#videodevice2-executeextensioncommand) completes before the method returns. Each extension defines its algorithm and any additional ordering requirements.<!-- d3d12-review-inline:end:video-foundation:D161-extension-route:0:authored:migration-0ff860bb1a517834-0 --></ins>

<a id="video-device-model"></a>

## Device and capability model

<ins><!-- d3d12-review-inline:begin:video-foundation:N-discovery:0:authored:migration-9c5305079ce5e2e7-0 -->Obtain `ID3D12VideoDevice` by calling `QueryInterface` on the D3D12 device. This interface derives directly from `IUnknown`. Use its [`CheckFeatureSupport`](#video-check-feature-support) method for `D3D12_FEATURE_VIDEO` selectors and video query structures. Use [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport) for core device features.<!-- d3d12-review-inline:end:video-foundation:N-discovery:0:authored:migration-9c5305079ce5e2e7-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:D160-family-availability:0:authored:migration-29ce7529301be73c-0 -->The common [command family availability query](#video-feature-area-support-api) reports decode, process and encode availability separately. Operation-specific capability queries determine support for each requested configuration.<!-- d3d12-review-inline:end:video-foundation:D160-family-availability:0:authored:migration-29ce7529301be73c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video:architecture:2:authored:lists -->See [Video command lists](execution.md#video-list-types) for the methods available on each command list type.<!-- d3d12-review-inline:end:video:architecture:2:authored:lists --></ins>

<a id="video-check-feature-support"></a>

### ID3D12VideoDevice::CheckFeatureSupport

#### Declaration

```cpp
HRESULT CheckFeatureSupport(
  D3D12_FEATURE_VIDEO FeatureVideo,
  void                *pFeatureSupportData,
  UINT                FeatureSupportDataSize
);
```

#### Behavior

Gets information about the features that are supported by the current video driver.

#### Parameters

`FeatureVideo`

A member of the [D3D12_FEATURE_VIDEO](https://learn.microsoft.com/en-us/windows/win32/api/d3d12video/ne-d3d12video-d3d12_feature_video) enumeration that specifies the feature to query for support.

`pFeatureSupportData`

A structure that contains data that describes the configuration details of the feature for which support is requested and, upon the completion of the call, is populated with details about the level of support available. For information on the structure that is associated with each type of feature support request, see the field descriptions for [D3D12_FEATURE_VIDEO](https://learn.microsoft.com/en-us/windows/win32/api/d3d12video/ne-d3d12video-d3d12_feature_video).

`FeatureSupportDataSize`

The size of the structure passed to the *pFeatureSupportData* parameter.

#### Return values

Returns **S\_OK** if successful; otherwise, returns **E\_INVALIDARG** if an unsupported data type is passed to the *pFeatureSupportData* parameter or a size mismatch is detected for the *FeatureSupportDataSize* parameter.

<a id="other-video-queries"></a>

#### Operation-specific queries

<ins><!-- d3d12-review-inline:begin:video-foundation:N-discovery:1:authored:migration-467f66b65c68d8fa-0 -->[Decode discovery](video-decode.md#decode-discovery), for example, distinguishes support for a profile from support for a particular decode configuration, size, format and rates. Conversion and histogram support have their own queries.<!-- d3d12-review-inline:end:video-foundation:N-discovery:1:authored:migration-467f66b65c68d8fa-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:processing -->See [Video processing capabilities](video-processing.md#process-discovery) for the processing payloads and their input and result rules.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:processing --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:D160-motion-query-forward:0:authored:migration-9565fd5a552feacf-0 -->See [Command family and motion estimation capability cases](video-motion-estimation.md#motion-capabilities).<!-- d3d12-review-inline:end:video-decode:D160-motion-query-forward:0:authored:migration-9565fd5a552feacf-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:D161-extension-query-forward:0:authored:migration-f51c14fbc0890431-0 -->See [Extension command discovery, parameter stage reflection, support and size queries](video-extension-commands.md#extension-discovery).<!-- d3d12-review-inline:end:video-decode:D161-extension-query-forward:0:authored:migration-f51c14fbc0890431-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:D162-encoding-query-forward:0:authored:migration-fd769d6bf81f1e72-0 -->Encoding uses the [fixed query selectors and payloads](video-encoding-controls.md#encoding-query-selectors) and [combined tuple/count/size/version rules](video-encoding.md#encoding-capabilities).<!-- d3d12-review-inline:end:video-decode:D162-encoding-query-forward:0:authored:migration-fd769d6bf81f1e72-0 --></ins>

<a id="video-feature-area-support-api"></a>

### D3D12_FEATURE_DATA_VIDEO_FEATURE_AREA_SUPPORT

<ins><!-- d3d12-review-inline:begin:video-foundation:weekend-family-query-protocol:0 -->Query: `D3D12_FEATURE_VIDEO_FEATURE_AREA_SUPPORT` (19) with [`ID3D12VideoDevice::CheckFeatureSupport`](#video-check-feature-support).<!-- d3d12-review-inline:end:video-foundation:weekend-family-query-protocol:0 --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_FEATURE_AREA_SUPPORT
{
    UINT NodeIndex;                                                     // input
    BOOL VideoDecodeSupport;                                            // output
    BOOL VideoProcessSupport;                                           // output
    BOOL VideoEncodeSupport;                                            // output
} D3D12_FEATURE_DATA_VIDEO_FEATURE_AREA_SUPPORT;
```

#### Members

`NodeIndex`

<ins><!-- d3d12-review-inline:begin:video:destination-20261218:2:authored:revision -->[in] The index of the physical adapter to query.<!-- d3d12-review-inline:end:video:destination-20261218:2:authored:revision --></ins>

`VideoDecodeSupport`

<ins><!-- d3d12-review-inline:begin:video:destination-20261218:3:authored:revision -->[out] Whether the node supports the video decode command family.<!-- d3d12-review-inline:end:video:destination-20261218:3:authored:revision --></ins>

`VideoProcessSupport`

<ins><!-- d3d12-review-inline:begin:video:destination-20261218:4:authored:revision -->[out] Whether the node supports the video process command family.<!-- d3d12-review-inline:end:video:destination-20261218:4:authored:revision --></ins>

`VideoEncodeSupport`

<ins><!-- d3d12-review-inline:begin:video:destination-20261218:5:authored:revision -->[out] Whether the node supports the video encode command family.<!-- d3d12-review-inline:end:video:destination-20261218:5:authored:revision --></ins>

<a id="d3d12-feature-data-video-architecture"></a>

### D3D12_FEATURE_DATA_VIDEO_ARCHITECTURE

<ins><!-- d3d12-review-inline:begin:video-decode:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_ARCHITECTURE-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_ARCHITECTURE` with [`ID3D12VideoDevice::CheckFeatureSupport`](#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_ARCHITECTURE-selector:0:authored:reference-normalization --></ins>

| `D3D12_FEATURE_VIDEO` case | Value | Payload | Inputs | Outputs |
|---|---|---|---|---|
| `D3D12_FEATURE_VIDEO_ARCHITECTURE` | 17 | [`D3D12_FEATURE_DATA_VIDEO_ARCHITECTURE`](#d3d12-feature-data-video-architecture) | <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:architecture-None -->None<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:architecture-None --></ins> | <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:architecture-IOCoherent -->`IOCoherent`<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:architecture-IOCoherent --></ins> |

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_ARCHITECTURE
{
    BOOL IOCoherent;
} D3D12_FEATURE_DATA_VIDEO_ARCHITECTURE;
```

#### Members

`IOCoherent`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:coherence -->[out] Indicates video I/O coherence. See [CPU/GPU access and heap properties](resources.md#cpu-access) and [Completion](execution.md#completion-lifetime).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:coherence --></ins>

<a id="video-resource-contract"></a>

## Resources, states and formats

<a id="video-decode-resources"></a>

<a id="decode-resources-states-and-formats"></a>

<ins><!-- d3d12-review-inline:begin:video-foundation:D162-common-video-resource-owners:0:authored:migration-ff05bfd010b53a3f-0 -->Video object backing allocations follow [application-controlled residency](resources.md#residency) and [object/resource lifetime](execution.md#lifetime). Workload-specific resource roles and capability constraints are defined by [decode](video-decode.md#video-decode-resources), [processing](video-processing.md#process-model), [motion estimation](video-motion-estimation.md#motion-model), [extension parameters](video-extension-commands.md#extension-resources) and [encoding](video-encoding.md#encoding-recording).<!-- d3d12-review-inline:end:video-foundation:D162-common-video-resource-owners:0:authored:migration-ff05bfd010b53a3f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-states:2:authored:migration-f43aab781580f988-0 -->See [Video format views](formats.md#video-views), [Logical planes](formats.md#planes), and [Format support](formats.md#support).
Video color space labels do not change the stored DXGI format.<!-- d3d12-review-inline:end:video-foundation:N-states:2:authored:migration-f43aab781580f988-0 --></ins>

<a id="d3d12-video-format"></a>

### D3D12_VIDEO_FORMAT

#### Declaration

```cpp
typedef struct D3D12_VIDEO_FORMAT
{
    DXGI_FORMAT Format;
    DXGI_COLOR_SPACE_TYPE ColorSpace;
} D3D12_VIDEO_FORMAT;
```

Defines the combination of a pixel format and color space for a resource content description.

#### Members

`Format`

A value from the [DXGI_FORMAT](formats.md#dxgi-format) enumeration, specifying the DXGI format of the data.

`ColorSpace`

A value from the [DXGI_COLOR_SPACE_TYPE](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ne-dxgicommon-dxgi_color_space_type) enumeration, specifying the color space of the data.

<a id="d3d12-video-sample"></a>

### D3D12_VIDEO_SAMPLE

#### Declaration

```cpp
typedef struct D3D12_VIDEO_SAMPLE
{
    UINT Width;
    UINT Height;
    D3D12_VIDEO_FORMAT Format;
} D3D12_VIDEO_SAMPLE;
```

Describes the width, height, format, and color space of a picture buffer.

#### Members

`Width`

The width of the sample.

`Height`

The height of the sample.

`Format`

A [D3D12_VIDEO_FORMAT](#d3d12-video-format) structure describing the format and colorspace of the sample.

<a id="d3d12-video-size-range"></a>

### D3D12_VIDEO_SIZE_RANGE

#### Declaration

```cpp
typedef struct D3D12_VIDEO_SIZE_RANGE
{
    UINT MaxWidth;
    UINT MaxHeight;
    UINT MinWidth;
    UINT MinHeight;
} D3D12_VIDEO_SIZE_RANGE;
```

Describes the range of supported sizes for a video scaler.

#### Members

`MaxWidth`

The largest output width to which content can be scaled. The largest value allowed is **D3D12\_REQ\_TEXTURE2D\_U\_OR\_V\_DIMENSION** (16384).

`MaxHeight`

The largest output height to which content can be scaled. The largest value allowed is **D3D12\_REQ\_TEXTURE2D\_U\_OR\_V\_DIMENSION** (16384).

`MinWidth`

The smallest output width to which content can be scaled. The smallest allowed value is 1.

`MinHeight`

The smallest output height to which content can be scaled. The smallest allowed value is 1.

<a id="d3d12-video-scale-support"></a>

### D3D12_VIDEO_SCALE_SUPPORT

#### Declaration

```cpp
typedef struct D3D12_VIDEO_SCALE_SUPPORT
{
    D3D12_VIDEO_SIZE_RANGE OutputSizeRange;
    D3D12_VIDEO_SCALE_SUPPORT_FLAGS Flags;
} D3D12_VIDEO_SCALE_SUPPORT;
```

Describes the supported scaling range of output sizes for a video scaler.

#### Members

`OutputSizeRange`

A [D3D12_VIDEO_SIZE_RANGE](#d3d12-video-size-range) structure describing the supported output size range for the scaler.

`Flags`

A member of the [D3D12_VIDEO_SCALE_SUPPORT_FLAGS](#d3d12-video-scale-support-flags) enumeration specifying the supported scaling capabilities of the scaler.

#### Remarks

By default, all possible output size combinations that exist between the maximum size and minimum size for the extent, inclusive, are supported. <ins><!-- d3d12-review-inline:begin:video-decode:P-video_scale_support-remarks:1:modified:migration-15d0a35fb371495c-0 -->`Flags`<!-- d3d12-review-inline:end:video-decode:P-video_scale_support-remarks:1:modified:migration-15d0a35fb371495c-0 --></ins> may add additional restrictions to the supported scale sizes. When scaling is not supported, the minimum and maximum sizes should both be set to the input size and no flags should be specified.

<a id="d3d12-video-scale-support-flags"></a>

### D3D12_VIDEO_SCALE_SUPPORT_FLAGS

#### Declaration

```cpp
typedef enum D3D12_VIDEO_SCALE_SUPPORT_FLAGS
{
    D3D12_VIDEO_SCALE_SUPPORT_FLAG_NONE = 0x0,
    D3D12_VIDEO_SCALE_SUPPORT_FLAG_POW2_ONLY = 0x1,
    D3D12_VIDEO_SCALE_SUPPORT_FLAG_EVEN_DIMENSIONS_ONLY = 0x2,
    D3D12_VIDEO_SCALE_SUPPORT_FLAG_DPB_ENCODER_RESOURCES = 0x4,

} D3D12_VIDEO_SCALE_SUPPORT_FLAGS;
```

Specifies the scaling capabilities of the video scaler.

#### Constants

##### `D3D12_VIDEO_SCALE_SUPPORT_FLAG_NONE`

All possible output size width/height combinations that exist between the maximum size and minimum size for the extent, inclusive, are supported.

##### `D3D12_VIDEO_SCALE_SUPPORT_FLAG_POW2_ONLY`

The scaler only supports output sizes at a power of two scale factors within the range. The x and y scale factors must be the same for both dimensions when this flag is set.

##### `D3D12_VIDEO_SCALE_SUPPORT_FLAG_EVEN_DIMENSIONS_ONLY`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_scale_support_flags-members:6 -->The scaler only supports output sizes with even output dimensions.<!-- d3d12-review-inline:end:video-decode:P-video_scale_support_flags-members:6 --></ins>

##### `D3D12_VIDEO_SCALE_SUPPORT_FLAG_DPB_ENCODER_RESOURCES`

<ins><!-- d3d12-review-inline:begin:video-decode:weekend-dpb-scale-route:0 -->The [reference-only DPB scaling contract](video-encoding-controls.md#source-s08-031) defines this capability and its [processing requirements](video-processing.md#source-s08-032).<!-- d3d12-review-inline:end:video-decode:weekend-dpb-scale-route:0 --></ins>

<a id="protected-video-support"></a>

## Protected video capability and access model

<ins><!-- d3d12-review-inline:begin:video-foundation:AB-primary-protected-video-requirements:0:modified:source-7e94914d7d055c4c-0-0 -->Decode, video processing and motion estimation/vector resolution each have a protected resource capability check with a support flag so drivers can indicate if that operation supports protected resources.<!-- d3d12-review-inline:end:video-foundation:AB-primary-protected-video-requirements:0:modified:source-7e94914d7d055c4c-0-0 --></ins>  Indicating support means that operation can read/write protected resources and supports Cross-API sharing if the resource type supports it. Operation support for protected resources is orthogonal to other operation capabilities with the exception of decode profile and interlace type for decode.  Once protected resource support is reported, it must be supported by all the existing non-protected resource capabilities of that operation.  For example, if Decode reports protected resource support and reports decode histogram support for a given format, the decoder must support decode histogram for both non-protected and protected resources.

<a id="d3d12-video-protected-resource-support-flags"></a>

```cpp
typedef
enum D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS
    {
        D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_NONE	= 0,
        D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_SUPPORTED	= 0x1
    } 	D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS;

```

Decoder and motion estimation references must be protected resources when the output is a protected resource.  Video processing may read from a combination of protected and unprotected resources when writing to a protected resource.

<ins><!-- d3d12-review-inline:begin:video-foundation:AB-protected-video-discovery:0:authored:migration-cbb55bb10c5d33ad-0 -->The application queries protected resource support by calling
[`ID3D12VideoDevice::CheckFeatureSupport`](#video-check-feature-support)
with a feature from the following table. `pFeatureSupportData` addresses the
corresponding payload, and `FeatureSupportDataSize` is the size of that payload in bytes.
The application initializes the input fields of the payload. A successful
query writes `SupportFlags`.<!-- d3d12-review-inline:end:video-foundation:AB-protected-video-discovery:0:authored:migration-cbb55bb10c5d33ad-0 --></ins>

| API feature | Value | Payload |
|---|---|---|
| `D3D12_FEATURE_VIDEO_DECODE_PROTECTED_RESOURCES` | 28 | [`D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES`](#d3d12-feature-data-video-decode-protected-resources) |
| `D3D12_FEATURE_VIDEO_PROCESS_PROTECTED_RESOURCES` | 29 | [`D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES`](#d3d12-feature-data-video-process-protected-resources) |
| `D3D12_FEATURE_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES` | 30 | [`D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES`](video-motion-estimation.md#d3d12-feature-data-video-motion-estimator-protected-resources) |

<ins><!-- d3d12-review-inline:begin:video-foundation:AB-protected-video-discovery:4:authored:migration-2f408c62857b6fb8-0 -->See [protected resource sessions](resources.md#protected-resource-sessions) for session support.<!-- d3d12-review-inline:end:video-foundation:AB-protected-video-discovery:4:authored:migration-2f408c62857b6fb8-0 --></ins>

<a id="d3d12-feature-data-video-decode-protected-resources"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES

<ins><!-- d3d12-review-inline:begin:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_DECODE_PROTECTED_RESOURCES` with [`ID3D12VideoDevice::CheckFeatureSupport`](#video-check-feature-support).<!-- d3d12-review-inline:end:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-selector:0:authored:reference-normalization --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES
    {
    UINT NodeIndex;
    D3D12_VIDEO_DECODE_CONFIGURATION Configuration;
    D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS SupportFlags;
    } 	D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES;
```

#### Members

`NodeIndex`

<ins><!-- d3d12-review-inline:begin:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-NodeIndex:0:authored:reference-normalization -->[in] The device node index, not a node mask.<!-- d3d12-review-inline:end:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-NodeIndex:0:authored:reference-normalization --></ins>

[`Configuration`](video-decode.md#d3d12-video-decode-configuration)

<ins><!-- d3d12-review-inline:begin:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-Configuration:0:authored:reference-normalization -->[in] Selects the decode profile and interlace/encryption configuration.<!-- d3d12-review-inline:end:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-Configuration:0:authored:reference-normalization --></ins>

`SupportFlags`

<ins><!-- d3d12-review-inline:begin:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-SupportFlags:0:authored:reference-normalization -->[out] Reports protected-resource support for that decode configuration under the [protected video capability and access model](#protected-video-support).<!-- d3d12-review-inline:end:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-SupportFlags:0:authored:reference-normalization --></ins>

<a id="d3d12-feature-data-video-process-protected-resources"></a>

### D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES

<ins><!-- d3d12-review-inline:begin:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_PROCESS_PROTECTED_RESOURCES` with [`ID3D12VideoDevice::CheckFeatureSupport`](#video-check-feature-support).<!-- d3d12-review-inline:end:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES-selector:0:authored:reference-normalization --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES
    {
    UINT NodeIndex;
    D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS SupportFlags;
    } 	D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES;
```

#### Members

`NodeIndex`

<ins><!-- d3d12-review-inline:begin:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES-NodeIndex:0:authored:reference-normalization -->[in] The device node index, not a node mask.<!-- d3d12-review-inline:end:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES-NodeIndex:0:authored:reference-normalization --></ins>

`SupportFlags`

<ins><!-- d3d12-review-inline:begin:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES-SupportFlags:0:authored:reference-normalization -->[out] Reports protected-resource support for processing on the selected node under the [protected video capability and access model](#protected-video-support).<!-- d3d12-review-inline:end:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES-SupportFlags:0:authored:reference-normalization --></ins>

<a id="encode-list-lifecycle"></a>

## <ins><!-- d3d12-review-inline:begin:video:architecture:3:authored:lifecycle -->Encode list lifecycle<!-- d3d12-review-inline:end:video:architecture:3:authored:lifecycle --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion:N-recording:0:authored:migration-ddb90077b69dadb0-0 -->`ClearState` resets video recording state without beginning a new recording.
`Reset` starts recording with the supplied encode allocator after a successful
close. Submission and allocator
reuse follow [recording and storage](execution.md#command-storage) and
[completion](execution.md#completion-lifetime).<!-- d3d12-review-inline:end:video-motion:N-recording:0:authored:migration-ddb90077b69dadb0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:19:modified:revision -->`Reset` and `ClearState` disable predication (null predicate, zero offset, `EQUAL_ZERO`) and clear the
protected session binding on a protection-capable node.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:19:modified:revision --></ins>

<a id="encode-clear-state"></a>

### ID3D12VideoEncodeCommandList::ClearState

#### Declaration

```cpp
void ClearState();
```

#### Behavior

Resets the state of a <ins><!-- d3d12-review-inline:begin:video-motion:A7-behavior:0:modified:source-30b405a035a90708-0-0 -->video encode<!-- d3d12-review-inline:end:video-motion:A7-behavior:0:modified:source-30b405a035a90708-0-0 --></ins> command list back to the state it was in when the command list was created.

#### Return values

None

<a id="encode-close"></a>

### ID3D12VideoEncodeCommandList::Close

#### Declaration

```cpp
HRESULT Close();
```

#### Behavior

Indicates that recording to the command list has finished.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:close-error -->If recording failed, `Close` returns the recorded error without calling the driver’s Close DDI.<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:close-error --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:20:modified:revision -->The method returns `S_OK` on success. Failure codes include:<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:20:modified:revision --></ins>

- `E_FAIL` if the command list has already been closed, or an invalid API was called during command list recording.
- `E_OUTOFMEMORY` if the operating system ran out of memory during recording.
- `E_INVALIDARG` if an invalid argument was passed to the command list API during recording.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:23:authored:revision -->`Close` and subsequent attempts to reset a list closed with a recording error return the [first recorded error](execution.md#lifecycle-driver-errors), including `DXGI_ERROR_DEVICE_REMOVED` for driver errors that cause device removal.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:23:authored:revision --></ins>

See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="encode-reset"></a>

### ID3D12VideoEncodeCommandList::Reset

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

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:21:modified:revision -->The method returns `S_OK` on success. Failure codes include:<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:21:modified:revision --></ins>

- `E_FAIL` if the command list was not in the "closed" state when the `Reset` call <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:22:modified:revision -->was made<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:22:modified:revision --></ins>.
- `E_OUTOFMEMORY` if the operating system ran out of memory.
- `E_INVALIDARG` if the allocator is currently being used with another command list in the "recording" state or if the specified allocator was created with the wrong type.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:24:modified:revision -->If `Close` reported a recording error, `Reset` returns that error. `Reset` can return `S_OK` even if the driver reports an error while initializing the new recording. The runtime stores the error for [`Close`](#encode-close) to report. See [command list errors](execution.md#lifecycle-driver-errors).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:24:modified:revision --></ins>

See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Recording storage

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:25:modified:revision -->The allocator must have type `D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE`.
The list can be reset while an earlier execution is in flight, but the
allocator's memory cannot be reclaimed until its GPU uses finish.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:25:modified:revision --></ins>

<a id="protected-video-api-contracts"></a>

<a id="protected-session-video-api-contracts"></a>

<a id="api-id3d12videoencodecommandlist-setprotectedresourcesession"></a>

### ID3D12VideoEncodeCommandList::SetProtectedResourceSession

#### Declaration

```cpp
void SetProtectedResourceSession(
    ID3D12ProtectedResourceSession *pProtectedResourceSession);
```

#### Behavior

Specifies whether or not protected resources can be accessed by subsequent commands in the command list. By default, no protected resources are enabled.

#### Parameters

`pProtectedResourceSession`

After calling `SetProtectedResourceSession` with a valid session, protected resources of the same type can refer to that session. After calling `SetProtectedResourceSession` with `NULL`, no protected resources can be accessed.

<ins><!-- d3d12-review-inline:begin:video-encoding:AB-id3d12videoencodecommandlist-setprotectedresourcesession-contract:0:authored:migration-0f298097fb45e592-0 -->See [Protected video](#protected-video-support), [Protection state](command-list-state.md#protection), and [Predication policies](counters-queries-and-predication.md#predication-operation-matrix).<!-- d3d12-review-inline:end:video-encoding:AB-id3d12videoencodecommandlist-setprotectedresourcesession-contract:0:authored:migration-0f298097fb45e592-0 --></ins>

<a id="driver-shared-object-contracts"></a>

## Video driver objects and recording

<ins><!-- d3d12-review-inline:begin:video-foundation:CS-video-shared:0:authored:migration-74a48cc3400822ac-0 -->Video uses its own [`pfnGetCaps`](#pfnd3d12ddi_video_getcaps). See [decode driver capabilities](video-decode.md#ddi-capability-payloads), [processing DDI associations](video-processing.md#process-ddi-associations), [motion estimation driver capabilities](video-motion-estimation.md#motion-driver-capabilities), [extension command driver capabilities](video-extension-commands.md#extension-ddi-capabilities), and [encoding driver capabilities](video-encoding.md#encoding-driver-capabilities).<!-- d3d12-review-inline:end:video-foundation:CS-video-shared:0:authored:migration-74a48cc3400822ac-0 --></ins>

<a id="pfnd3d12ddi_video_getcaps"></a>

### Video capability query

The D3D12 runtime calls a client driver's **PFND3D12DDI\_VIDEO\_GETCAPS** function to query for video-related support provided by the driver for a specified type.

By reporting any video feature version, the driver must support the `pfnGetCaps` member of `D3D12DDI_DEVICE_FUNCS_VIDEO`.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:cache -->The runtime can cache and translate the driver’s capability results for [`ID3D12VideoDevice::CheckFeatureSupport`](#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:cache --></ins>

| Table | Member | DDI typedef |
|---|---|---|
| `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnGetCaps` | `PFND3D12DDI_VIDEO_GETCAPS` |

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_VIDEO_GETCAPS)(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_VIDEO_GETCAPS_0020* pArgs
    );
```

#### Parameters

`hDrvDevice`

[in] The handle of a device.

`pArgs`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:wrapper -->[in] Pointer to a caller-allocated [`D3D12DDIARG_VIDEO_GETCAPS_0020`](#video-getcaps-arguments) structure describing the request. The driver writes results to the selected payload or its output arrays.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:wrapper --></ins>

#### Return values

If this function succeeds, it returns **S\_OK**. Otherwise, it returns an **HRESULT** error code.

<a id="video-getcaps-arguments"></a>

#### D3D12DDIARG_VIDEO_GETCAPS_0020

```cpp
typedef struct D3D12DDIARG_VIDEO_GETCAPS_0020
{
    D3D12DDICAPS_TYPE_VIDEO_0020 Type;
    VOID* pInfo;
    VOID* pData;
    UINT DataSize;
} D3D12DDIARG_VIDEO_GETCAPS_0020;
```

<a id="video-feature-area-support-driver"></a>

### D3D12DDI_VIDEO_FEATURE_AREA_SUPPORT_DATA_0053

<ins><!-- d3d12-review-inline:begin:video-foundation:weekend-family-ddi-protocol:0 -->`D3D12DDICAPS_TYPE_VIDEO_0053_FEATURE_AREA_SUPPORT` (19) uses this payload with null `pInfo`, `pData` addressing the payload and `DataSize` equal to its `sizeof`, under the [video driver capability protocol](#pfnd3d12ddi_video_getcaps).<!-- d3d12-review-inline:end:video-foundation:weekend-family-ddi-protocol:0 --></ins>

```cpp
typedef struct D3D12DDI_VIDEO_FEATURE_AREA_SUPPORT_DATA_0053
{
    UINT NodeIndex;                                                     // input
    BOOL VideoDecodeSupport;                                            // output
    BOOL VideoProcessSupport;                                           // output
    BOOL VideoEncodeSupport;                                            // output
} D3D12DDI_VIDEO_FEATURE_AREA_SUPPORT_DATA_0053;
```

The driver must report support for at least one video command type if the video feature version is supported.

#### Members

`NodeIndex`

[in] In multi-adapter operation, this indicates which physical adapter of the device this operation applies to.

`VideoDecodeSupport`

[out] If `VideoDecodeSupport` is `TRUE`:

- Predication, timestamp queries, and history buffers must be supported with the decode queue type.

- The table corresponding to the following table types for the reported video feature must be fully populated:
  - `D3D12DDI_TABLE_TYPE_0022_COMMAND_LIST_VIDEO_DECODE`
  - `D3D12DDI_TABLE_TYPE_0022_COMMAND_QUEUE_VIDEO_DECODE`

- Also, the following members of the table type corresponding to `D3D12DDI_TABLE_TYPE_0020_DEVICE_VIDEO` and the reported video feature version must be populated:
  - `pfnCalcPrivateVideoDecoderSize`
  - `pfnCreateVideoDecoder`
  - `pfnDestroyVideoDecoder`
  - `pfnCalcPrivateVideoDecoderHeapSize`
  - `pfnCreateVideoDecoderHeap`
  - `pfnDestroyVideoDecoderHeap`

When the flag is not set, all of these functions may be set to `nullptr`.

`VideoProcessSupport`

[out] If `VideoProcessSupport` is `TRUE`:

- Predication, timestamp queries, and history buffers must be supported with the video process queue type.

- The table corresponding to the following table types for the reported video feature must be fully populated:
  - `D3D12DDI_TABLE_TYPE_0022_COMMAND_LIST_VIDEO_PROCESS`
  - `D3D12DDI_TABLE_TYPE_0022_COMMAND_QUEUE_VIDEO_PROCESS`

- Also, the following members of the table type corresponding to `D3D12DDI_TABLE_TYPE_0020_DEVICE_VIDEO` and the reported video feature version must be populated:
  - `pfnCalcPrivateVideoProcessorSize`
  - `pfnCreateVideoProcessor`
  - `pfnDestroyVideoProcessor`

When the flag is not set, all of these functions may be set to `nullptr`.

`VideoEncodeSupport`

[out] If `VideoEncodeSupport` is `TRUE`:

- Predication, timestamp queries, and history buffers must be supported with the video encode queue type.

- The table corresponding to the following table types for the reported video feature must be fully populated:
  - <ins><!-- d3d12-review-inline:begin:video-motion:R-150:0:occurrence:2f1dd3770f9f-0 -->`D3D12DDI_TABLE_TYPE_0053_COMMAND_LIST_VIDEO_ENCODE`<!-- d3d12-review-inline:end:video-motion:R-150:0:occurrence:2f1dd3770f9f-0 --></ins>
  - `D3D12DDI_TABLE_TYPE_0053_COMMAND_QUEUE_VIDEO_ENCODE`

- Also, the following members of the table type corresponding to `D3D12DDI_TABLE_TYPE_0020_DEVICE_VIDEO` and the reported video feature version must be populated:
  - <ins><!-- d3d12-review-inline:begin:video-motion:R-154:0:occurrence:6e076c2ce1ea-0 -->`pfnCalcPrivateVideoMotionEstimatorSize`<!-- d3d12-review-inline:end:video-motion:R-154:0:occurrence:6e076c2ce1ea-0 --></ins>
  - <ins><!-- d3d12-review-inline:begin:video-motion:R-154:0:occurrence:d8688520668a-1 -->`pfnCreateVideoMotionEstimator`<!-- d3d12-review-inline:end:video-motion:R-154:0:occurrence:d8688520668a-1 --></ins>
  - <ins><!-- d3d12-review-inline:begin:video-motion:R-154:0:occurrence:c482da8367dd-2 -->`pfnDestroyVideoMotionEstimator`<!-- d3d12-review-inline:end:video-motion:R-154:0:occurrence:c482da8367dd-2 --></ins>

When the flag is not set, all of these functions may be set to `nullptr`.

<ins><!-- d3d12-review-inline:begin:video-foundation:weekend-codec-table-contribution:0 -->Codec encoding's [current table associations](video-encoding.md#encoding-ddi-table-associations) define its additional encoder and encoder-heap device functions and versioned recording functions.<!-- d3d12-review-inline:end:video-foundation:weekend-codec-table-contribution:0 --></ins>

<a id="encode-list-driver"></a>

### <ins><!-- d3d12-review-inline:begin:video:architecture:4:authored:encode-ddis -->Encode list lifecycle DDIs<!-- d3d12-review-inline:end:video:architecture:4:authored:encode-ddis --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:47:modified:revision -->In `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_ENCODE_0117`, [`pfnCloseCommandList`](#encode-close) and [`pfnResetCommandList`](#encode-reset) use the common
`PFND3D12DDI_CLOSECOMMANDLIST` and `PFND3D12DDI_RESETCOMMANDLIST_0040`.
[`ClearState`](#encode-clear-state) is not a dedicated slot in this table.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:47:modified:revision --></ins>

<a id="video-driver-picture-types"></a>

### Picture formats, samples and scaling

```cpp
typedef struct D3D12DDI_VIDEO_FORMAT_DESCRIPTION_0020
{
    DXGI_FORMAT Format;
    DXGI_COLOR_SPACE_TYPE ColorSpace;
} D3D12DDI_VIDEO_FORMAT_DESCRIPTION_0020;
```

```cpp
typedef struct D3D12DDI_VIDEO_SAMPLE_DESCRIPTION_0020
{
    UINT Width;
    UINT Height;
    D3D12DDI_VIDEO_FORMAT_DESCRIPTION_0020 Format;
} D3D12DDI_VIDEO_SAMPLE_DESCRIPTION_0020;
```

```cpp
typedef struct D3D12DDI_VIDEO_SIZE_RANGE_0032
{
    UINT MaxWidth;
    UINT MaxHeight;
    UINT MinWidth;
    UINT MinHeight;
} D3D12DDI_VIDEO_SIZE_RANGE_0032;
```

```cpp
typedef enum D3D12DDI_VIDEO_SCALE_SUPPORT_FLAGS_0022
{
    D3D12DDI_VIDEO_SCALE_SUPPORT_FLAG_0022_NONE = 0x0,
    D3D12DDI_VIDEO_SCALE_SUPPORT_FLAG_0022_POW2_ONLY = 0x1,
    D3D12DDI_VIDEO_SCALE_SUPPORT_FLAG_0022_EVEN_DIMENSIONS_ONLY = 0x2,
    D3D12DDI_VIDEO_SCALE_SUPPORT_FLAG_0110_DPB_ENCODER_RESOURCES = 0x4,

} D3D12DDI_VIDEO_SCALE_SUPPORT_FLAGS_0022;
```

```cpp
typedef struct D3D12DDI_VIDEO_SCALE_SUPPORT_0032
{
    D3D12DDI_VIDEO_SIZE_RANGE_0032 OutputSizeRange;
    D3D12DDI_VIDEO_SCALE_SUPPORT_FLAGS_0022 Flags;
} D3D12DDI_VIDEO_SCALE_SUPPORT_0032;
```

<a id="video-driver-storage"></a>

### Private object storage and extension command results

<ins><!-- d3d12-review-inline:begin:video-foundation:CS-video-shared:1:authored:migration-d758997e8d59af04-0 -->The runtime allocates the private CPU storage requested by the driver. If creation fails, the driver must release any state it acquired. At destruction, the driver releases its own state and the runtime frees the private storage. Picture allocations and the L0 and L1 sizes reported by the [decoder heap size query](video-decode.md#d3d12-feature-data-video-decoder-heap-size) are separate from this CPU storage.<!-- d3d12-review-inline:end:video-foundation:CS-video-shared:1:authored:migration-d758997e8d59af04-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:CS-video-shared:2:authored:migration-15c54b1c9bab358b-0 -->Extension command initialization/execution has a distinct [HRESULT error protocol](video-extension-commands.md#pfnd3d12ddi_initialize_video_extension_command_0063). Device CPU execution uses its [synchronous output contract](video-extension-commands.md#videodevice2-executeextensioncommand).<!-- d3d12-review-inline:end:video-foundation:CS-video-shared:2:authored:migration-15c54b1c9bab358b-0 --></ins>

<a id="protected-video-driver-support"></a>

### Protected video driver support

<ins><!-- d3d12-review-inline:begin:video:protection-fixes:0:authored:gate -->Protected decode, video processing and motion estimation are optional starting with `D3D12DDI_FEATURE_VERSION_VIDEO_0072_0` (WDDM 2.7). The runtime treats earlier video feature versions as not supporting protected resources for these operations, including motion estimation on WDDM 2.6 drivers.<!-- d3d12-review-inline:end:video:protection-fixes:0:authored:gate --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:AB-protected-video-discovery:3:authored:migration-b58997c474674913-0 -->The driver reports [protected video support](#protected-video-support) through `pfnGetCaps` with
`D3D12DDICAPS_TYPE_VIDEO_0072_DECODE_PROTECTED_RESOURCES` (28),
`D3D12DDICAPS_TYPE_VIDEO_0072_PROCESS_PROTECTED_RESOURCES` (29) or
`D3D12DDICAPS_TYPE_VIDEO_0072_MOTION_ESTIMATOR_PROTECTED_RESOURCES` (30).
Each query uses null `pInfo`, the corresponding payload in `pData` and
the size of that payload in bytes as `DataSize`. The driver writes `SupportFlags`.<!-- d3d12-review-inline:end:video-foundation:AB-protected-video-discovery:3:authored:migration-b58997c474674913-0 --></ins>

```cpp
typedef enum D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS_0072
{
    D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_0072_NONE                    = 0,
    D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_0072_SUPPORTED               = 0x1,

} D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS_0072;

typedef struct D3D12DDI_VIDEO_DECODE_PROTECTED_RESOURCES_DATA_0072
{
    UINT NodeIndex;                                                         // input
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020 Configuration;                 // input
    D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS_0072 SupportFlags;      // output
} D3D12DDI_VIDEO_DECODE_PROTECTED_RESOURCES_DATA_0072;

typedef struct D3D12DDI_VIDEO_PROCESS_PROTECTED_RESOURCES_DATA_0072
{
    UINT NodeIndex;                                                                           // input
    D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS_0072 SupportFlags;                        // output
} D3D12DDI_VIDEO_PROCESS_PROTECTED_RESOURCES_DATA_0072;

typedef struct D3D12DDI_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES_DATA_0072
{
    UINT NodeIndex;                                                                           // input
    D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS_0072 SupportFlags;                        // output
} D3D12DDI_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES_DATA_0072;
```

<ins><!-- d3d12-review-inline:begin:video:destination-20261218:25:modified:revision -->For decode, the runtime translates `Configuration` to `D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020`. Its `BitstreamEncryption` member is a GUID rather than the API enum.<!-- d3d12-review-inline:end:video:destination-20261218:25:modified:revision --></ins>

#### Object creation and recording

<ins><!-- d3d12-review-inline:begin:video-foundation:AB-primary-protected-video-requirements:1:modified:vi04-driver-creation -->For decode, video processing and motion estimation/vector resolution, the creation arguments include an optional `hDrvProtectedResourceSession` handle of type `D3D12DDI_HPROTECTEDRESOURCESESSION_0030`. The driver uses this handle for setup and allocations. A non-null handle indicates that the operation will write to protected resources.<!-- d3d12-review-inline:end:video-foundation:AB-primary-protected-video-requirements:1:modified:vi04-driver-creation --></ins>  To write to an unprotected resource, the operation object must be recreated.

<ins><!-- d3d12-review-inline:begin:video:protection-fixes:1:authored:budget -->The `Protected` input specifies whether to budget for protected resources in the [decoder heap](video-decode.md#d3d12-feature-data-video-decoder-heap-size1), [processor](video-processing.md#d3d12-feature-data-video-processor-size1), [processor with LUT configuration](video-processing.md#d3d12-feature-data-video-processor-size2) and [motion estimator](video-motion-estimation.md#d3d12-feature-data-video-motion-estimator-size) size queries.<!-- d3d12-review-inline:end:video:protection-fixes:1:authored:budget --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:AB-primary-protected-video-requirements:3:modified:vi04-runtime-to-driver -->Before recording one or more operations that write to a protected resource, the runtime must call the driver through `PFND3D12DDI_SETPROTECTEDRESOURCESESSION_0030` with a non-null protected resource session. The runtime must call this DDI with `NULL` before recording one or more operations that write to non-protected resources.<!-- d3d12-review-inline:end:video-foundation:AB-primary-protected-video-requirements:3:modified:vi04-runtime-to-driver --></ins>
