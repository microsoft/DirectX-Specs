<a id="video"></a>

# Video

<ins><!-- d3d12-review-inline:begin:video:introduction:0:authored:model -->D3D12 exposes separate operations for [decoding](video-decode.md), [processing](video-processing.md) and [encoding](video-encoding.md) video. For example, a transcoder can decode a compressed frame into a texture, scale the picture with a video processor and encode the result at a lower resolution. Each operation has its own command list type and capability queries.<!-- d3d12-review-inline:end:video:introduction:0:authored:model --></ins>

<a id="video-device-model"></a>

## Device and capability model

<ins><!-- d3d12-review-inline:begin:video-foundation:N-discovery:0:authored:migration-9c5305079ce5e2e7-0 -->`ID3D12VideoDevice` is obtained through `QueryInterface` on the D3D12
device and derives directly from `IUnknown`. Its
[`CheckFeatureSupport`](video-decode.md#video-check-feature-support) takes
`D3D12_FEATURE_VIDEO` and video-specific payloads. It is not
[`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).<!-- d3d12-review-inline:end:video-foundation:N-discovery:0:authored:migration-9c5305079ce5e2e7-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:D160-family-availability:0:authored:migration-29ce7529301be73c-0 -->The common [command family availability query](#video-feature-area-support-api) reports decode, process and encode availability separately. Operation-specific capability queries determine support for each requested configuration.<!-- d3d12-review-inline:end:video-foundation:D160-family-availability:0:authored:migration-29ce7529301be73c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-discovery:1:authored:migration-467f66b65c68d8fa-0 -->[Decode discovery](video-decode.md#decode-discovery), for example, distinguishes support for a profile from support for a particular decode configuration, size, format and rates. Conversion and histogram support have their own queries.<!-- d3d12-review-inline:end:video-foundation:N-discovery:1:authored:migration-467f66b65c68d8fa-0 --></ins>

<a id="video-feature-area-support-api"></a>

### D3D12_FEATURE_DATA_VIDEO_FEATURE_AREA_SUPPORT

<ins><!-- d3d12-review-inline:begin:video-foundation:weekend-family-query-protocol:0 -->Query: `D3D12_FEATURE_VIDEO_FEATURE_AREA_SUPPORT` (19) with [`ID3D12VideoDevice::CheckFeatureSupport`](video-decode.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-foundation:weekend-family-query-protocol:0 --></ins>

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

<a id="decode-model"></a>

<a id="decode-objects-and-one-frame"></a>

## Decoders, decoder heaps and frame decoding

<ins><!-- d3d12-review-inline:begin:video-foundation:N-frame-route:1:authored:migration-a111aa1e3400d4d9-0 -->Each [`DecodeFrame`](video-decode.md#decode-frame) operation supplies the current
decoder heap, compressed bitstream buffer range, codec-specific CPU frame
arguments, explicit reference picture resources/subresources, and output
texture/subresource. The application manages the reference frames and sets
them for every decode. Conversion can produce an ordinary output separately
from the native picture retained for future references.
[`DecodeFrame1`](video-decode.md#decode-frame1) uses the same input type, with
explicit conversion dimensions and per-component histogram destinations in
its version-1 output type.<!-- d3d12-review-inline:end:video-foundation:N-frame-route:1:authored:migration-a111aa1e3400d4d9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:P-decoder-role:0:modified:migration-99e971bdcb7b3b08-0 -->A D3D12 video decoder<!-- d3d12-review-inline:end:video-foundation:P-decoder-role:0:modified:migration-99e971bdcb7b3b08-0 --></ins> <ins><!-- d3d12-review-inline:begin:video-foundation:P-decoder-role:0:modified:migration-1beb11135b15fe9d-1 -->contains<!-- d3d12-review-inline:end:video-foundation:P-decoder-role:0:modified:migration-1beb11135b15fe9d-1 --></ins> resolution-independent resources and state for performing the decode operation.

<ins><!-- d3d12-review-inline:begin:video-foundation:P-heap-role:0:modified:migration-6a23a29f23d415e6-0 -->A D3D12 video decoder heap<!-- d3d12-review-inline:end:video-foundation:P-heap-role:0:modified:migration-6a23a29f23d415e6-0 --></ins> <ins><!-- d3d12-review-inline:begin:video-foundation:P-heap-role:0:modified:migration-dddea14732078a71-1 -->contains<!-- d3d12-review-inline:end:video-foundation:P-heap-role:0:modified:migration-dddea14732078a71-1 --></ins> resolution-dependent resources and state for performing the decode operation.

<ins><!-- d3d12-review-inline:begin:video-foundation:N-discovery:0:authored:section-20261117-decode-objects -->Decoder and decoder heap objects derive from `ID3D12Pageable`.<!-- d3d12-review-inline:end:video-foundation:N-discovery:0:authored:section-20261117-decode-objects --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-frame-route:0:authored:migration-eab8ae4983a40411-0 -->The decoder's [configuration](video-decode.md#d3d12-video-decode-configuration) selects a decode profile, bitstream encryption
type and coded-frame interlace type. The ordinary unencrypted configuration uses
`D3D12_BITSTREAM_ENCRYPTION_TYPE_NONE`. The [heap description](video-decode.md#d3d12-video-decoder-heap-desc) specifies the
native decode dimensions, format, rates and maximum decode picture buffer
count. The decoder heap is not an application `ID3D12Heap` or the decoded picture allocation.
The [heap size query](video-decode.md#d3d12-feature-data-video-decoder-heap-size)
reports allocation sizes in memory pools L0 and L1.<!-- d3d12-review-inline:end:video-foundation:N-frame-route:0:authored:migration-eab8ae4983a40411-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-frame-route:2:authored:migration-4ca5bd799e7d0a1a-0 -->Changing resolution alone does not require recreating the
resolution-independent decoder. See [`ppHeaps`](video-decode.md#d3d12-video-decode-reference-frames) for the use of previous-resolution heaps with reference pictures.<!-- d3d12-review-inline:end:video-foundation:N-frame-route:2:authored:migration-4ca5bd799e7d0a1a-0 --></ins>

<a id="video-recording-lifetime"></a>

## Decode recording, ordering and lifetime

<a id="recording-ordering-and-lifetime"></a>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-recording:0:authored:migration-a5109b03ad5aa0d3-0 -->A video decode command list has type `D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE`.
The core device creates the command allocator, command list and queue. The
video interface creates the decoder and decoder heap. See
[Decode list lifecycle](video-decode.md#decode-list-lifecycle) for `ClearState`, `Close` and `Reset`.<!-- d3d12-review-inline:end:video-foundation:N-recording:0:authored:migration-a5109b03ad5aa0d3-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-recording:1:authored:migration-5ea01e0663627a5e-0 -->The application submits a video decode list to a compatible video decode queue with
[`ExecuteCommandLists`](execution.md#execute-command-lists).
Successful `Close` is a recording result, not a decoded picture success status.
The [video decode statistics](counters-queries-and-predication.md#video-decode-statistics)
query reports GPU decode status and rate feedback. It uses `EndQuery` and
`ResolveQueryData` without `BeginQuery`.<!-- d3d12-review-inline:end:video-foundation:N-recording:1:authored:migration-5ea01e0663627a5e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-recording:2:authored:migration-587eb4624483c22e-0 -->Creation and `Reset` start with predication disabled. `ClearState` also
disables predication, without resetting the allocator or starting a new
recording. `DecodeFrame` and `DecodeFrame1` are [predicated operations](counters-queries-and-predication.md#predication-operation-matrix).
See [video `SetPredication`](counters-queries-and-predication.md#videodecode-setpredication) for the predicate.<!-- d3d12-review-inline:end:video-foundation:N-recording:2:authored:migration-587eb4624483c22e-0 --></ins>

The decoder may be used to record commands with multiple command lists, but commands cannot be recorded simultaneously. The application is responsible for synchronizing access to the decoder while recording commands.

<ins><!-- d3d12-review-inline:begin:video-foundation:P-ordering:1 -->Commands recorded against the decoder must also be executed in the order they were recorded. [Decode frame](video-decode.md#decode-frame) operations may modify the contents of the decoder’s internal resources when they are executed on the GPU and subsequent decode frame operations may depend upon those modifications.<!-- d3d12-review-inline:end:video-foundation:P-ordering:1 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:P-ordering:2 -->On a single queue, the application is responsible for calling `ExecuteCommandLists` in the order that decode frame commands were recorded with the decoder object. When the application does so, the driver is then responsible for synchronizing decode frame operations’ access to decoder resources.<!-- d3d12-review-inline:end:video-foundation:P-ordering:2 --></ins>

When the application uses multiple queues with a single decoder object, the application is responsible for synchronizing and ordering the commands using fences.

<ins><!-- d3d12-review-inline:begin:video-foundation:N-lifetime:0:authored:migration-1b2c5298d6e0374b-0 -->CPU argument structures and arrays are distinct from the GPU resources and
objects they name. `FrameArguments[i].pData` addresses codec argument bytes.
`CompressedBitstream.pBuffer` names a D3D12 buffer, not those CPU bytes.
Both descriptions and CPU argument data are consumed as recording inputs.<!-- d3d12-review-inline:end:video-foundation:N-lifetime:0:authored:migration-1b2c5298d6e0374b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-lifetime:1:authored:migration-1c8262936eb58f7d-0 -->The application must keep the decoder, current and referenced decoder heaps,
bitstream, reference pictures, native conversion picture, output picture and
enabled histogram buffers valid for every recorded/submitted use. Reuse of
GPU storage follows [completion and lifetime](execution.md#completion-lifetime),
[resource lifetime and CPU/GPU access](execution.md#lifetime), and
[residency](resources.md#residency).
Cross-queue producer/decode/consumer dependencies use
[queue waits and completion fences](execution.md#queue-waits).<!-- d3d12-review-inline:end:video-foundation:N-lifetime:1:authored:migration-1c8262936eb58f7d-0 --></ins>

<a id="video-processing-model"></a>

## Video processing

<ins><!-- d3d12-review-inline:begin:video-foundation:D158-processing-route:0:authored:migration-cd72d6a269910155-0 -->A [video processor](video-processing.md#process-model) fixes [input and output stream descriptions](video-processing.md#process-objects). Each [processing call](video-processing.md#process-recording) supplies current/reference pictures and per-call operation arguments. [Processing capabilities](video-processing.md#process-discovery) define the supported tuple and stream limits.<!-- d3d12-review-inline:end:video-foundation:D158-processing-route:0:authored:migration-cd72d6a269910155-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:D158-processing-route:1:authored:migration-08c69cec1fb1d6f4-0 -->A video process command list has type `D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS` and is submitted to a compatible video process queue.<!-- d3d12-review-inline:end:video-foundation:D158-processing-route:1:authored:migration-08c69cec1fb1d6f4-0 --></ins>

<a id="video-motion-model"></a>

## Motion estimation and vector resolution

<ins><!-- d3d12-review-inline:begin:video-foundation:D160-motion-route:0:authored:migration-75e287dec13ad99d-0 -->A [motion estimator](video-motion-estimation.md#motion-model) compares current and reference pictures. An opaque vector heap holds its output, and a resolve writes the published vector representation into an application texture. Motion estimation and resolution use `VIDEO_ENCODE` lists, allocators and queues. See [Encode list lifecycle](video-motion-estimation.md#motion-recording).<!-- d3d12-review-inline:end:video-foundation:D160-motion-route:0:authored:migration-75e287dec13ad99d-0 --></ins>

<a id="video-extension-model"></a>

## Extension commands

<ins><!-- d3d12-review-inline:begin:video-foundation:D161-extension-route:0:authored:migration-0ff860bb1a517834-0 -->An [extension command](video-extension-commands.md#extension-discovery) is identified by a command GUID and command-defined parameter structures. Its reflected stages distinguish creation, GPU initialization/execution, capability queries and CPU device execution. [GPU recording](video-extension-commands.md#extension-recording) uses the reported compatible video family. [Device execution](video-extension-commands.md#videodevice2-executeextensioncommand) completes before return. The extension's own contract defines its algorithm and additional sequencing requirements.<!-- d3d12-review-inline:end:video-foundation:D161-extension-route:0:authored:migration-0ff860bb1a517834-0 --></ins>

<a id="video-encoding-model"></a>

## Encoding

<ins><!-- d3d12-review-inline:begin:video-foundation:section-encoding-model:0:authored:section-20261117-reread -->Encoding produces codec payloads from input pictures. The application codes
the remaining bitstream headers and manages reconstructed reference pictures
in the decoded picture buffer (DPB). See [Video encoding](video-encoding.md#encoding-objects) and [video encoding recording](video-encoding.md#encoding-recording).<!-- d3d12-review-inline:end:video-foundation:section-encoding-model:0:authored:section-20261117-reread --></ins>

<a id="video-resource-contract"></a>

## Resources, states and formats

<ins><!-- d3d12-review-inline:begin:video-foundation:D162-common-video-resource-owners:0:authored:migration-ff05bfd010b53a3f-0 -->Video object backing allocations follow [application-controlled residency](resources.md#residency) and [object/resource lifetime](execution.md#lifetime). Workload-specific resource roles and capability constraints are defined by [decode](video-decode.md#decode-capabilities), [processing](video-processing.md#process-model), [motion estimation](video-motion-estimation.md#motion-model), [extension parameters](video-extension-commands.md#extension-resources) and [encoding](video-encoding.md#encoding-recording).<!-- d3d12-review-inline:end:video-foundation:D162-common-video-resource-owners:0:authored:migration-ff05bfd010b53a3f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-states:2:authored:migration-f43aab781580f988-0 -->See [Video format views](formats.md#video-views), [Logical planes](formats.md#planes), and [Format support](formats.md#support).
Video color space labels do not change the stored DXGI format.<!-- d3d12-review-inline:end:video-foundation:N-states:2:authored:migration-f43aab781580f988-0 --></ins>

<a id="video-decode-resources"></a>

### Decode resources, states and formats

<ins><!-- d3d12-review-inline:begin:video-foundation:N-states:0:authored:migration-3c4bf3c08d5a15de-0 -->The compressed bitstream and reference pictures actually read by the codec are
decode reads. The output,
native conversion destination and enabled histogram buffers are decode writes.
Their legacy states are `D3D12_RESOURCE_STATE_VIDEO_DECODE_READ` and
`D3D12_RESOURCE_STATE_VIDEO_DECODE_WRITE`, respectively. See
[legacy video states](synchronization.md#legacy-states) and the
[enhanced barrier model](synchronization.md#enhanced-barriers) for transitions,
access/layout combinations and queue compatibility.
For planar pictures, decoding selects the first plane for the chosen array
slice and accesses the picture's planes. See
[Subresources](resources.md#subresources) for plane and array slice numbering.
An entry in the codec's picture table is not by itself a simultaneous read:
the current output picture has the write role, even when that table also
identifies it.<!-- d3d12-review-inline:end:video-foundation:N-states:0:authored:migration-3c4bf3c08d5a15de-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-states:1:authored:migration-a4576329a063c838-0 -->The reported decode tier and configuration flags constrain texture array
references, compressed input alignment/packing, output height and separate
native reference allocations. See [decode capabilities](video-decode.md#decode-capabilities).
Reference-only allocations are restricted by
[`VIDEO_DECODE_REFERENCE_ONLY`](resources.md#d3d12_resource_flag_video_decode_reference_only)
and the [ordinary-copy prohibition](resource-operations.md#copy-self-and-alias).<!-- d3d12-review-inline:end:video-foundation:N-states:1:authored:migration-a4576329a063c838-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video:destination-20261218:18:modified:revision -->Decode capability does not by itself establish shader, RTV or UAV view support.
Codec bitstream grammar and codec-specific DXVA payload layouts are [external decode inputs](video-decode.md#codec-input-boundary).<!-- d3d12-review-inline:end:video:destination-20261218:18:modified:revision --></ins>

<a id="protected-video-support"></a>

## Protected video capability and access model

<ins><!-- d3d12-review-inline:begin:video-foundation:AB-primary-protected-video-requirements:0:modified:source-7e94914d7d055c4c-0-0 -->Decode, video processing and motion estimation/vector resolution each have a protected resource capability check with a support flag so drivers can indicate if that operation supports protected resources.<!-- d3d12-review-inline:end:video-foundation:AB-primary-protected-video-requirements:0:modified:source-7e94914d7d055c4c-0-0 --></ins>  Indicating support means that operation can read/write protected resources and supports Cross-API sharing if the resource type supports it. Operation support for protected resources is orthogonal to other operation capabilities with the exception of decode profile and interlace type for decode.  Once protected resource support is reported, it must be supported by all the existing non-protected resource capabilities of that operation.  For example, if Decode reports protected resource support and reports decode histogram support for a given format, the decoder must support decode histogram for both non-protected and protected resources.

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
[`ID3D12VideoDevice::CheckFeatureSupport`](video-decode.md#video-check-feature-support)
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

<ins><!-- d3d12-review-inline:begin:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_DECODE_PROTECTED_RESOURCES` with [`ID3D12VideoDevice::CheckFeatureSupport`](video-decode.md#video-check-feature-support).<!-- d3d12-review-inline:end:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROTECTED_RESOURCES-selector:0:authored:reference-normalization --></ins>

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

<ins><!-- d3d12-review-inline:begin:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_PROCESS_PROTECTED_RESOURCES` with [`ID3D12VideoDevice::CheckFeatureSupport`](video-decode.md#video-check-feature-support).<!-- d3d12-review-inline:end:video:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_PROCESS_PROTECTED_RESOURCES-selector:0:authored:reference-normalization --></ins>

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

<a id="driver-shared-object-contracts"></a>

## Video driver objects and recording

<ins><!-- d3d12-review-inline:begin:video-foundation:CS-video-shared:0:authored:migration-74a48cc3400822ac-0 -->Video uses its own [`pfnGetCaps`](video-decode.md#decode-driver). See [decode driver capabilities](video-decode.md#ddi-capability-payloads), [processing DDI associations](video-processing.md#process-ddi-associations), [motion estimation driver capabilities](video-motion-estimation.md#motion-driver-capabilities), [extension command driver capabilities](video-extension-commands.md#extension-ddi-capabilities), and [encoding driver capabilities](video-encoding.md#encoding-driver-capabilities).<!-- d3d12-review-inline:end:video-foundation:CS-video-shared:0:authored:migration-74a48cc3400822ac-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:CS-video-shared:1:authored:migration-d758997e8d59af04-0 -->The runtime allocates the reported private CPU object storage. The driver unwinds failed creation and destroys successfully created objects without freeing runtime-provided storage. Picture allocations and L0/L1 memory requirements are separate. The driver-private CPU object sizing DDIs are distinct from the [decoder heap size query](video-decode.md#d3d12-feature-data-video-decoder-heap-size).<!-- d3d12-review-inline:end:video-foundation:CS-video-shared:1:authored:migration-d758997e8d59af04-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:CS-video-shared:2:authored:migration-15c54b1c9bab358b-0 -->Extension command initialization/execution has a distinct [HRESULT error protocol](video-extension-commands.md#extension-ddi-behavior). Device CPU execution uses its [synchronous output contract](video-extension-commands.md#videodevice2-executeextensioncommand).<!-- d3d12-review-inline:end:video-foundation:CS-video-shared:2:authored:migration-15c54b1c9bab358b-0 --></ins>

<a id="video-feature-area-support-driver"></a>

### D3D12DDI_VIDEO_FEATURE_AREA_SUPPORT_DATA_0053

By reporting any video feature version, the driver must support the `pfnGetCaps` member of `D3D12DDI_DEVICE_FUNCS_VIDEO`.

<ins><!-- d3d12-review-inline:begin:video-foundation:weekend-family-ddi-protocol:0 -->`D3D12DDICAPS_TYPE_VIDEO_0053_FEATURE_AREA_SUPPORT` (19) uses this payload with null `pInfo`, `pData` addressing the payload and `DataSize` equal to its `sizeof`, under the [video driver capability protocol](video-decode.md#ddi-capability-payloads).<!-- d3d12-review-inline:end:video-foundation:weekend-family-ddi-protocol:0 --></ins>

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

### Protected video driver support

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

<ins><!-- d3d12-review-inline:begin:video:E-protected-budget:0:modified:opus-application -->Protection-aware memory budget checks indicate whether the operation will use protected resources.<!-- d3d12-review-inline:end:video:E-protected-budget:0:modified:opus-application --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:AB-primary-protected-video-requirements:3:modified:vi04-runtime-to-driver -->Before recording one or more operations that write to a protected resource, the runtime must call the driver through `PFND3D12DDI_SETPROTECTEDRESOURCESESSION_0030` with a non-null protected resource session. The runtime must call this DDI with `NULL` before recording one or more operations that write to non-protected resources.<!-- d3d12-review-inline:end:video-foundation:AB-primary-protected-video-requirements:3:modified:vi04-runtime-to-driver --></ins>
