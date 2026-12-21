<a id="video-decode"></a>

# Video: decode reference

<ins><!-- d3d12-review-inline:begin:video-decode:introduction:0:authored:model -->Video decoding reconstructs a picture from a compressed bitstream. For each [decode operation](#decode-frame-apis), the application supplies the bitstream range, codec-specific frame arguments, any reference pictures and an output texture. The [decoder and decoder heap](#decode-objects) hold the state needed to perform the operation.<!-- d3d12-review-inline:end:video-decode:introduction:0:authored:model --></ins>

<a id="decode-model"></a>

<a id="decode-objects-and-one-frame"></a>

## Decoders, decoder heaps and frame decoding

<ins><!-- d3d12-review-inline:begin:video-foundation:P-decoder-role:0:modified:migration-99e971bdcb7b3b08-0 -->A D3D12 video decoder<!-- d3d12-review-inline:end:video-foundation:P-decoder-role:0:modified:migration-99e971bdcb7b3b08-0 --></ins> contains resolution-independent resources and state for performing the decode operation.

<ins><!-- d3d12-review-inline:begin:video-foundation:P-heap-role:0:modified:migration-6a23a29f23d415e6-0 -->A D3D12 video decoder heap<!-- d3d12-review-inline:end:video-foundation:P-heap-role:0:modified:migration-6a23a29f23d415e6-0 --></ins> contains resolution-dependent resources and state for performing the decode operation.

<ins><!-- d3d12-review-inline:begin:video-foundation:N-discovery:0:authored:section-20261117-decode-objects -->Decoder and decoder heap objects derive from `ID3D12Pageable`.<!-- d3d12-review-inline:end:video-foundation:N-discovery:0:authored:section-20261117-decode-objects --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-frame-route:0:authored:migration-eab8ae4983a40411-0 -->The decoder's [configuration](#d3d12-video-decode-configuration) selects a decode profile, bitstream encryption
type and coded-frame interlace type. The ordinary unencrypted configuration uses
`D3D12_BITSTREAM_ENCRYPTION_TYPE_NONE`. The [heap description](#d3d12-video-decoder-heap-desc) specifies the
native decode dimensions, format, rates and maximum decode picture buffer
count. The decoder heap is not an application `ID3D12Heap` or the decoded picture allocation.
The [heap size query](#d3d12-feature-data-video-decoder-heap-size)
reports allocation sizes in memory pools L0 and L1.<!-- d3d12-review-inline:end:video-foundation:N-frame-route:0:authored:migration-eab8ae4983a40411-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-frame-route:2:authored:migration-4ca5bd799e7d0a1a-0 -->Changing resolution alone does not require recreating the
resolution-independent decoder. See [`ppHeaps`](#d3d12-video-decode-reference-frames) for the use of previous-resolution heaps with reference pictures.<!-- d3d12-review-inline:end:video-foundation:N-frame-route:2:authored:migration-4ca5bd799e7d0a1a-0 --></ins>

<a id="decode-discovery"></a>

## Discovery and query protocol

See [Video device acquisition](video.md#video-device-model) and [video feature area support](video.md#video-feature-area-support-api).

<a id="video-check-feature-support"></a>

<a id="id3d12videodevicecheckfeaturesupport"></a>

<a id="d3d12-feature-data-video-architecture"></a>

<a id="d3d12_feature_data_video_architecture"></a>

<a id="other-video-queries"></a>

<ins><!-- d3d12-review-inline:begin:video-decode:architecture:0:authored:queries -->[`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support) handles [operation-specific queries](video.md#other-video-queries) and reports video I/O coherence through [`D3D12_FEATURE_DATA_VIDEO_ARCHITECTURE`](video.md#d3d12-feature-data-video-architecture).<!-- d3d12-review-inline:end:video-decode:architecture:0:authored:queries --></ins>

<a id="decode-query-payloads"></a>

<a id="selected-query-payloads"></a>

### Decode queries

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:protocol -->For the queries in the table, `FeatureSupportDataSize` must equal `sizeof` the named payload, excluding any pointed-to arrays. The caller initializes the input fields before the call. On success, the output fields describe that request. For the profile and format lists, the caller must allocate the result array and supply the exact count from the corresponding count query. The runtime returns `E_INVALIDARG` for a mismatch rather than truncating the list.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:protocol --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:N-cfs-protocol:1:authored:migration-7991d37ade124624-0 -->`NodeIndex` is a zero-based node index in these payloads, not a node mask.
`NodeMask` in creation descriptors is a different field: zero for single-node
operation, or one selected node bit.<!-- d3d12-review-inline:end:video-decode:N-cfs-protocol:1:authored:migration-7991d37ade124624-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:N-cfs-protocol:2:authored:migration-cc2c08c6badc53ae-0 -->`S_OK` means the query completed, not that every requested operation is
supported. For DECODE_SUPPORT and DECODE_CONVERSION_SUPPORT the returned
support flag makes that distinction. Profiles, formats, conversion support and histograms are not universally
guaranteed by device feature level.<!-- d3d12-review-inline:end:video-decode:N-cfs-protocol:2:authored:migration-cc2c08c6badc53ae-0 --></ins>

| `D3D12_FEATURE_VIDEO` case | Value | Payload | Inputs | Outputs |
|---|---|---|---|---|
| `D3D12_FEATURE_VIDEO_DECODE_PROFILE_COUNT` | 10 | [`D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILE_COUNT`](#d3d12-feature-data-video-decode-profile-count) | `NodeIndex` | `ProfileCount` |
| `D3D12_FEATURE_VIDEO_DECODE_PROFILES` | 1 | [`D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILES`](#d3d12-feature-data-video-decode-profiles) | `NodeIndex`, `ProfileCount` | `pProfiles[ProfileCount]` |
| `D3D12_FEATURE_VIDEO_DECODE_FORMAT_COUNT` | 11 | [`D3D12_FEATURE_DATA_VIDEO_DECODE_FORMAT_COUNT`](#d3d12-feature-data-video-decode-format-count) | `NodeIndex`, `Configuration` | `FormatCount` |
| `D3D12_FEATURE_VIDEO_DECODE_FORMATS` | 2 | [`D3D12_FEATURE_DATA_VIDEO_DECODE_FORMATS`](#d3d12-feature-data-video-decode-formats) | `NodeIndex`, `Configuration`, `FormatCount` | `pOutputFormats[FormatCount]` |
| `D3D12_FEATURE_VIDEO_DECODE_SUPPORT` | 0 | [`D3D12_FEATURE_DATA_VIDEO_DECODE_SUPPORT`](#d3d12-feature-data-video-decode-support) | `NodeIndex`, `Configuration`, `Width`, `Height`, `DecodeFormat`, `FrameRate`, `BitRate` | `SupportFlags`, `ConfigurationFlags`, `DecodeTier` |
| `D3D12_FEATURE_VIDEO_DECODE_CONVERSION_SUPPORT` | 3 | [`D3D12_FEATURE_DATA_VIDEO_DECODE_CONVERSION_SUPPORT`](#d3d12-feature-data-video-decode-conversion-support) | `NodeIndex`, `Configuration`, `DecodeSample`, `OutputFormat`, `FrameRate`, `BitRate` | `SupportFlags`, `ScaleSupport` |
| `D3D12_FEATURE_VIDEO_DECODER_HEAP_SIZE` | 8 | [`D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE`](#d3d12-feature-data-video-decoder-heap-size) | `VideoDecoderHeapDesc` | `MemoryPoolL0Size`, `MemoryPoolL1Size` |
| `D3D12_FEATURE_VIDEO_DECODER_HEAP_SIZE1` | 31 | [`D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE1`](#d3d12-feature-data-video-decoder-heap-size1) | `VideoDecoderHeapDesc`, `Protected` | `MemoryPoolL0Size`, `MemoryPoolL1Size` |
| `D3D12_FEATURE_VIDEO_DECODE_HISTOGRAM` | 18 | [`D3D12_FEATURE_DATA_VIDEO_DECODE_HISTOGRAM`](#d3d12-feature-data-video-decode-histogram) | `NodeIndex`, `DecodeProfile`, `Width`, `Height`, `DecodeFormat` | `Components`, `BinCount`, `CounterBitDepth` |

See also [protected decode support](video.md#d3d12-feature-data-video-decode-protected-resources).

## Decode profiles

<a id="d3d12-feature-data-video-decode-profile-count"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILE_COUNT

<ins><!-- d3d12-review-inline:begin:video-decode:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILE_COUNT-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_DECODE_PROFILE_COUNT` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILE_COUNT-selector:0:authored:reference-normalization --></ins>

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILE_COUNT
{
    UINT NodeIndex;                                             // input
    UINT ProfileCount;                                          // output
} D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILE_COUNT;
```

#### Members

<!-- d3d12-review-context:begin:video-decode:N-feature_data_video_decode_profile_count:0:authored:migration-53f470b9ffde8062-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**

`NodeIndex`

[in] The device node index.

`ProfileCount`

[out] The number of supported decoder profiles for that node.

<!-- d3d12-review-context:end:video-decode:N-feature_data_video_decode_profile_count:0:authored:migration-53f470b9ffde8062-0 -->

<a id="d3d12-feature-data-video-decode-profiles"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILES

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_PROFILES -->Query: `D3D12_FEATURE_VIDEO_DECODE_PROFILES` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_PROFILES --></ins>

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILES
{
    UINT NodeIndex;                                                   // input
    UINT ProfileCount;                                                // input
    GUID *pProfiles;  // output. The list of supported profiles. The caller allocates storage for the profile list before calling CheckFeatureSupport.
} D3D12_FEATURE_DATA_VIDEO_DECODE_PROFILES;
```

#### Members

`NodeIndex`

[in] <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_profiles-members:2 -->The zero-based index of the device node to query. For a single-node device, this is zero.<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_profiles-members:2 --></ins>

`ProfileCount`

[in] The number of profiles to retrieve. This number must match the value <ins><!-- d3d12-review-inline:begin:video-decode:recheck-20261218:0:modified:profiles -->written by<!-- d3d12-review-inline:end:video-decode:recheck-20261218:0:modified:profiles --></ins> [ID3D12VideoDevice::CheckFeatureSupport](video.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_DECODE_PROFILE_COUNT](#d3d12-feature-data-video-decode-profile-count).

`pProfiles`

[out] A list of GUIDs representing the supported profiles. The calling application must allocate storage for the profile list before calling **CheckFeatureSupport**.

<a id="decode-arguments"></a>

## Decoder configuration and supported formats

<a id="decoder-configuration-and-inputoutput-types"></a>

<a id="d3d12-video-decode-configuration"></a>

### D3D12_VIDEO_DECODE_CONFIGURATION

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_CONFIGURATION
{
    GUID DecodeProfile;
    D3D12_BITSTREAM_ENCRYPTION_TYPE BitstreamEncryption;
    D3D12_VIDEO_FRAME_CODED_INTERLACE_TYPE InterlaceType;
} D3D12_VIDEO_DECODE_CONFIGURATION;
```

Describes the configuration for a video decoder.

#### Members

`DecodeProfile`

A GUID identifying the profile for the decoder, such as D3D12\_VIDEO\_DECODE\_PROFILE\_H264 or D3D12\_VIDEO\_DECODE\_PROFILE\_HEVC\_MAIN. For a list of supported GUIDs, see [Direct3D 12 Video GUIDs](https://learn.microsoft.com/en-us/windows/desktop/medfound/direct3d-12-video-guids).

`BitstreamEncryption`

A member of the [D3D12_BITSTREAM_ENCRYPTION_TYPE](#d3d12-bitstream-encryption-type) enumeration specifying the type of bitstream encryption. For no encryption, use D3D12\_BITSTREAM\_ENCRYPTION\_TYPE\_NONE.

`InterlaceType`

A member of the [D3D12_VIDEO_FRAME_CODED_INTERLACE_TYPE](#d3d12-video-frame-coded-interlace-type) enumeration specifying the desired interlace type used by the coded frames.

<a id="d3d12-bitstream-encryption-type"></a>

### D3D12_BITSTREAM_ENCRYPTION_TYPE

#### Declaration

```cpp
typedef enum D3D12_BITSTREAM_ENCRYPTION_TYPE
{
    D3D12_BITSTREAM_ENCRYPTION_TYPE_NONE = 0,
} D3D12_BITSTREAM_ENCRYPTION_TYPE;
```

Specifies a bitstream encryption type. This enumeration is used by the [D3D12_VIDEO_DECODE_CONFIGURATION](#d3d12-video-decode-configuration) which describes the configuration for a video decoder.

#### Constants

##### `D3D12_BITSTREAM_ENCRYPTION_TYPE_NONE`

<ins><!-- d3d12-review-inline:begin:video-decode:P-bitstream_encryption_type-members:2 -->The bitstream is not encrypted.<!-- d3d12-review-inline:end:video-decode:P-bitstream_encryption_type-members:2 --></ins>

<a id="d3d12-video-frame-coded-interlace-type"></a>

### D3D12_VIDEO_FRAME_CODED_INTERLACE_TYPE

#### Declaration

```cpp
typedef enum D3D12_VIDEO_FRAME_CODED_INTERLACE_TYPE
{
    D3D12_VIDEO_FRAME_CODED_INTERLACE_TYPE_NONE = 0,
    D3D12_VIDEO_FRAME_CODED_INTERLACE_TYPE_FIELD_BASED = 1,
} D3D12_VIDEO_FRAME_CODED_INTERLACE_TYPE;
```

Specifies the interlace type of coded video frames.

#### Constants

##### `D3D12_VIDEO_FRAME_CODED_INTERLACE_TYPE_NONE`

The coded frames are not interlaced, often referred to as "progressive".

##### `D3D12_VIDEO_FRAME_CODED_INTERLACE_TYPE_FIELD_BASED`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_frame_coded_interlace_type-members:4 -->The coded frames may be interlaced.<!-- d3d12-review-inline:end:video-decode:P-video_frame_coded_interlace_type-members:4 --></ins>

<a id="d3d12-feature-data-video-decode-format-count"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODE_FORMAT_COUNT

<ins><!-- d3d12-review-inline:begin:video-decode:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_FORMAT_COUNT-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_DECODE_FORMAT_COUNT` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODE_FORMAT_COUNT-selector:0:authored:reference-normalization --></ins>

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODE_FORMAT_COUNT
{
    UINT NodeIndex;                                                             // input
    D3D12_VIDEO_DECODE_CONFIGURATION Configuration;                             // input
    UINT FormatCount;                                                           // output
} D3D12_FEATURE_DATA_VIDEO_DECODE_FORMAT_COUNT;
```

#### Members

<!-- d3d12-review-context:begin:video-decode:N-feature_data_video_decode_format_count:0:authored:migration-b64308853dc542e4-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**

`NodeIndex`

[in] The device node index.

`Configuration`

[in] The decode configuration to query.

`FormatCount`

[out] The number of output formats for that decode configuration.

<!-- d3d12-review-context:end:video-decode:N-feature_data_video_decode_format_count:0:authored:migration-b64308853dc542e4-0 -->

<a id="d3d12-feature-data-video-decode-formats"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODE_FORMATS

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_FORMATS -->Query: `D3D12_FEATURE_VIDEO_DECODE_FORMATS` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_FORMATS --></ins>

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODE_FORMATS
{
    UINT NodeIndex;                                                              // input
    D3D12_VIDEO_DECODE_CONFIGURATION Configuration;                              // input
    UINT FormatCount;                                                            // input
    DXGI_FORMAT *pOutputFormats;  // output. The list of supported video formats. The caller allocates storage for the format list before calling CheckFeatureSupport.
} D3D12_FEATURE_DATA_VIDEO_DECODE_FORMATS;
```

#### Members

`NodeIndex`

[in] <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_formats-members:2 -->The zero-based index of the device node to query. For a single-node device, this is zero.<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_formats-members:2 --></ins>

`Configuration`

[in] A [D3D12_VIDEO_DECODE_CONFIGURATION](#d3d12-video-decode-configuration) structure describing the decode configuration for the list of formats.

`FormatCount`

[in] The number of formats to retrieve. This number must match the value <ins><!-- d3d12-review-inline:begin:video-decode:recheck-20261218:0:modified:formats -->written by<!-- d3d12-review-inline:end:video-decode:recheck-20261218:0:modified:formats --></ins> [ID3D12VideoDevice::CheckFeatureSupport](video.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_DECODE_FORMAT_COUNT](#d3d12-feature-data-video-decode-format-count).

`pOutputFormats`

[out] A list of [DXGI_FORMAT](formats.md#dxgi-format) <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_formats-members:8 -->values representing the supported formats.<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_formats-members:8 --></ins>

<a id="d3d12-feature-data-video-decode-support"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODE_SUPPORT

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_SUPPORT -->Query: `D3D12_FEATURE_VIDEO_DECODE_SUPPORT` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_SUPPORT --></ins>

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODE_SUPPORT
{
    UINT NodeIndex;                                            // input
    D3D12_VIDEO_DECODE_CONFIGURATION Configuration;            // input
    UINT Width;                                                // input
    UINT Height;                                               // input
    DXGI_FORMAT DecodeFormat;                                  // input
    DXGI_RATIONAL FrameRate;                                   // input
    UINT BitRate;                                              // input
    D3D12_VIDEO_DECODE_SUPPORT_FLAGS SupportFlags;             // output
    D3D12_VIDEO_DECODE_CONFIGURATION_FLAGS ConfigurationFlags; // output
    D3D12_VIDEO_DECODE_TIER DecodeTier;                        // output
} D3D12_FEATURE_DATA_VIDEO_DECODE_SUPPORT;
```

#### Members

`NodeIndex`

[in] <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_support-members:2 -->The zero-based index of the device node to query. For a single-node device, this is zero.<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_support-members:2 --></ins>

`Configuration`

[in] A [D3D12_VIDEO_DECODE_CONFIGURATION](#d3d12-video-decode-configuration) structure specifying the decode profile, bitstream encryption, and interlace type of the source stream.

`Width`

[in] The decode width of the source stream.

`Height`

[in] The decode height of the source stream

`DecodeFormat`

[in] The [DXGI_FORMAT](formats.md#dxgi-format) to use as the decode format. This format is the output format if no decoder conversion is specified.

`FrameRate`

[in] The frame rate of the video format. A value of 0 means the frame rate is unknown.

`BitRate`

[in] The average bits per second data compression rate for the compressed video stream. This information is used by the driver to determine whether the video can be decoded in real-time. A value of 0 means the bit rate is unknown.

`SupportFlags`

[out] A combination of values from the [D3D12_VIDEO_DECODE_SUPPORT_FLAGS](#d3d12-video-decode-support-flags) enumeration indicating the support for video decoding. This value is populated by the call to <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_support-members:16 -->**ID3D12VideoDevice::CheckFeatureSupport**<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_support-members:16 --></ins>.

`ConfigurationFlags`

[out] A combination of values from the [D3D12_VIDEO_DECODE_CONFIGURATION_FLAGS](#d3d12-video-decode-configuration-flags) enumeration describing the video decode configuration. This value is populated by the call to <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_support-members:18 -->**ID3D12VideoDevice::CheckFeatureSupport**<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_support-members:18 --></ins>.

`DecodeTier`

[out] A member of the [D3D12_VIDEO_DECODE_TIER](#d3d12-video-decode-tier) enumeration specifying the decoding tier of a hardware video decoder.

<a id="decode-capabilities"></a>

## Capability enums and tier constraints

<a id="d3d12-video-decode-support-flags"></a>

### D3D12_VIDEO_DECODE_SUPPORT_FLAGS

#### Declaration

```cpp
typedef enum D3D12_VIDEO_DECODE_SUPPORT_FLAGS
{
    D3D12_VIDEO_DECODE_SUPPORT_FLAG_NONE = 0x0,
    D3D12_VIDEO_DECODE_SUPPORT_FLAG_SUPPORTED = 0x1,

} D3D12_VIDEO_DECODE_SUPPORT_FLAGS;
```

Specifies whether a video decoding operation is supported.

#### Constants

##### `D3D12_VIDEO_DECODE_SUPPORT_FLAG_NONE`

The video decoding operation isn't supported.

##### `D3D12_VIDEO_DECODE_SUPPORT_FLAG_SUPPORTED`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_support_flags-members:4 -->The video decoding operation is supported.<!-- d3d12-review-inline:end:video-decode:P-video_decode_support_flags-members:4 --></ins>

#### Remarks

This enumeration is used by the [D3D12_FEATURE_DATA_VIDEO_DECODE_SUPPORT](#d3d12-feature-data-video-decode-support) structure.

<a id="d3d12-video-decode-configuration-flags"></a>

### D3D12_VIDEO_DECODE_CONFIGURATION_FLAGS

<a id="declaration-43"></a>

#### Declaration

```cpp
typedef enum D3D12_VIDEO_DECODE_CONFIGURATION_FLAGS
{
    D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_NONE                                      = 0x0,
    D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_HEIGHT_ALIGNMENT_MULTIPLE_32_REQUIRED     = 0x1,
    D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_POST_PROCESSING_SUPPORTED                 = 0x2,
    D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_REFERENCE_ONLY_ALLOCATIONS_REQUIRED       = 0x4,
    D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_ALLOW_RESOLUTION_CHANGE_ON_NON_KEY_FRAME  = 0x8,

} D3D12_VIDEO_DECODE_CONFIGURATION_FLAGS;
```

Specifies the configuration for video decoding.

#### Constants

##### `D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_NONE`

No configuration flags.

##### `D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_HEIGHT_ALIGNMENT_MULTIPLE_32_REQUIRED`

The height of the output decoded surfaces must be a multiple of 32.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:height -->**Qualification:** The inspected runtime validation compares the native reference height against the stream height rounded up to a multiple of 32. Its treatment of non-multiple allocations and the height requirement for converted output remain unresolved.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:height --></ins>

##### `D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_POST_PROCESSING_SUPPORTED`

The driver supports post processing. If this flag is set, the host decoder can set up post-processing by <ins><!-- d3d12-review-inline:begin:video-decode:recheck-20261218:0:modified:enable -->setting `Enable` in<!-- d3d12-review-inline:end:video-decode:recheck-20261218:0:modified:enable --></ins> [D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS](#d3d12-video-decode-conversion-arguments).

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:postprocess -->The [conversion support query](#d3d12-feature-data-video-decode-conversion-support) determines whether a particular conversion is supported. The inspected runtime validation rejects post-processing switches in codec picture parameters.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:postprocess --></ins>

##### `D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_REFERENCE_ONLY_ALLOCATIONS_REQUIRED`

Reference resources must be allocated with the [D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY](resources.md#d3d12-resource-flags) resource flag. Reference textures must be separate from output textures, similar to performing a format conversion or downscale. This flag must not be set for [D3D12_VIDEO_DECODE_TIER_3](#d3d12-video-decode-tier) or greater.

##### `D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_ALLOW_RESOLUTION_CHANGE_ON_NON_KEY_FRAME`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_configuration_flags-members:10 -->The decode resolution can be changed on a non-key frame.<!-- d3d12-review-inline:end:video-decode:P-video_decode_configuration_flags-members:10 --></ins>

<a id="d3d12-video-decode-tier"></a>

### D3D12_VIDEO_DECODE_TIER

<a id="declaration-49"></a>

#### Declaration

```cpp
typedef enum D3D12_VIDEO_DECODE_TIER
{
    D3D12_VIDEO_DECODE_TIER_NOT_SUPPORTED = 0,
    D3D12_VIDEO_DECODE_TIER_1 = 1,
    D3D12_VIDEO_DECODE_TIER_2 = 2,
    D3D12_VIDEO_DECODE_TIER_3 = 3,
} D3D12_VIDEO_DECODE_TIER;
```

#### D3D12_VIDEO_DECODE_TIER_NOT_SUPPORTED

Video decoding is not supported.

#### D3D12_VIDEO_DECODE_TIER_1

In tier 1, the hardware decoder requires that the application allocate reference textures as a texture array. This is to accommodate hardware requirements that the textures be "close" in address space because the hardware doesn't support a full size pointer for each individual picture buffer. Instead it has one pointer and a more limited bit offset. For more information on texture arrays, see [Resource dimensions](resources.md#resource-dimensions).

<ins><!-- d3d12-review-inline:begin:video-decode:P-tier-1:1:modified:source-6fba5ba94425727c-0-0 -->If the decoder hardware requires a unique memory layout that is not supported for operations on other engines or different video operations, the decoder may set the [D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_REFERENCE_ONLY_ALLOCATIONS_REQUIRED](#d3d12-video-decode-configuration-flags) configuration flag in the [D3D12_FEATURE_DATA_VIDEO_DECODE_SUPPORT](#d3d12-feature-data-video-decode-support) structure when queried for profile support. This flag indicates<!-- d3d12-review-inline:end:video-decode:P-tier-1:1:modified:source-6fba5ba94425727c-0-0 --></ins> that the application <ins><!-- d3d12-review-inline:begin:video-decode:P-tier-1:1:modified:source-6fba5ba94425727c-0-1 -->must allocate references with the [D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY](resources.md#d3d12-resource-flags) flag. The application should use the [D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS](#d3d12-video-decode-conversion-arguments) structure to set a reference-only output if the output is needed as a future reference frame. The output frame passed to [ID3D12VideoDecodeCommandList::DecodeFrame](#decode-frame) is a D3D12 resource that can be consumed by other portions of the pipeline and must not have the D3D12\_RESOURCE\_FLAG\_VIDEO\_DECODE\_REFERENCE\_ONLY flag<!-- d3d12-review-inline:end:video-decode:P-tier-1:1:modified:source-6fba5ba94425727c-0-1 --></ins>.

##### Tier 1 requirements for compressed input buffers

-  <ins><!-- d3d12-review-inline:begin:video-decode:P-tier-1:3 -->All slices for a given frame must be placed in order and must be contiguous, i.e. there must be no gaps between slices. Slice control buffers must specify offset and size parameters that meet this requirement.<!-- d3d12-review-inline:end:video-decode:P-tier-1:3 --></ins>
- The first slice must begin on a 128-byte boundary. <ins><!-- d3d12-review-inline:begin:video-decode:source-first-video-core-fixes:0:modified:tier -->The runtime applies a stricter [alignment check](#decode-frame-resources) to `D3D12_VIDEO_DECODE_COMPRESSED_BITSTREAM::Offset`.<!-- d3d12-review-inline:end:video-decode:source-first-video-core-fixes:0:modified:tier --></ins>
- Decoding is supported from buffers allocated with [D3D12_MEMORY_POOL_L0](resources.md#d3d12-memory-pool). This is always system memory, but still a D3D12 buffer.
- Decoding is supported from buffers allocated with <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:default-pool -->[`D3D12_MEMORY_POOL_L1`](resources.md#d3d12-memory-pool) where available<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:default-pool --></ins>, including those allocated with D3D12\_CPU\_PAGE\_PROPERTY\_NOT\_AVAILABLE.

#### D3D12_VIDEO_DECODE_TIER_2

<ins><!-- d3d12-review-inline:begin:video-decode:P-tier-2:0 -->In decode tier 2, textures can be referenced as a texture array or as an array of separate texture 2D resources (each resource having array size of 1). This is more flexible for the caller and is important in scenarios where the resolution changes frequently such as in streaming video, because a texture array can only be allocated and deallocated as a single unit, but separate texture 2D resources can be allocated and deallocated individually. If decode hardware requires a unique tiling format that is not supported for operations on other engines or different video operations, the decoder may set the [D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_REFERENCE_ONLY_ALLOCATIONS_REQUIRED](#d3d12-video-decode-configuration-flags) configuration flag in the [D3D12_FEATURE_DATA_VIDEO_DECODE_SUPPORT](#d3d12-feature-data-video-decode-support) structure when queried for profile support. This flag indicates that the application must allocate references with the [D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY](resources.md#d3d12-resource-flags) flag. The application should use the [D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS](#d3d12-video-decode-conversion-arguments) structure to set a reference only output if the output is needed as a future reference frame. The output frame passed to [ID3D12VideoDecodeCommandList::DecodeFrame](#decode-frame) is a D3D12 resource that can be consumed by other portions of the pipeline and must not have the D3D12\_RESOURCE\_FLAG\_VIDEO\_DECODE\_REFERENCE\_ONLY flag.<!-- d3d12-review-inline:end:video-decode:P-tier-2:0 --></ins>

##### Tier 2 requirements for compressed input buffers

<ins><!-- d3d12-review-inline:begin:video-decode:weekend-tier2-input-route:0 -->These requirements are identical to the [tier 1 requirements for compressed input buffers](#tier-1-requirements-for-compressed-input-buffers).<!-- d3d12-review-inline:end:video-decode:weekend-tier2-input-route:0 --></ins>

#### D3D12_VIDEO_DECODE_TIER_3

<ins><!-- d3d12-review-inline:begin:video-decode:N-tier-qualification:0:authored:migration-f292ebc3a1545771-0 -->See [reference-only resource restriction](resources.md#d3d12_resource_flag_video_decode_reference_only).<!-- d3d12-review-inline:end:video-decode:N-tier-qualification:0:authored:migration-f292ebc3a1545771-0 --></ins>

<a id="decode-objects"></a>

## Decoder and decoder heap

<a id="d3d12-video-decoder-desc"></a>

### D3D12_VIDEO_DECODER_DESC

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODER_DESC
{
    UINT NodeMask;
    D3D12_VIDEO_DECODE_CONFIGURATION Configuration;
} D3D12_VIDEO_DECODER_DESC;
```

Describes a [ID3D12VideoDecoder](#decode-objects). Pass this structure into [ID3D12VideoDevice::CreateVideoDecoder](#create-video-decoder) to create an instance of **ID3D12VideoDecoder**.

#### Members

`NodeMask`

The node mask specifying the physical adapter on which the video <ins><!-- d3d12-review-inline:begin:video-decode:P-video_decoder_desc-members:2:modified:source-2538d79c459cef5a-0-0 -->decoder<!-- d3d12-review-inline:end:video-decode:P-video_decoder_desc-members:2:modified:source-2538d79c459cef5a-0-0 --></ins> will be used. For single GPU operation, set this to zero. If there are multiple GPU nodes, set a bit to identify the node, i.e. the device's physical adapter, <ins><!-- d3d12-review-inline:begin:video-decode:P-video_decoder_desc-members:2:modified:source-2538d79c459cef5a-0-1 -->on which the video decoder will be used<!-- d3d12-review-inline:end:video-decode:P-video_decoder_desc-members:2:modified:source-2538d79c459cef5a-0-1 --></ins>. Each bit in the mask corresponds to a single node. Only 1 bit may be set.

`Configuration`

A [D3D12_VIDEO_DECODE_CONFIGURATION](#d3d12-video-decode-configuration) structure specifying the configuration of the video decoder.

<a id="create-video-decoder"></a>

### ID3D12VideoDevice::CreateVideoDecoder

#### Declaration

```cpp
HRESULT CreateVideoDecoder(
  const D3D12_VIDEO_DECODER_DESC *pDesc,
  REFIID                         riid,
  void                           **ppVideoDecoder
);
```

#### Behavior

Creates a video decoder instance that contains the resolution-independent driver resources and state.

#### Parameters

`pDesc`

A pointer to a [D3D12_VIDEO_DECODER_DESC](#d3d12-video-decoder-desc) structure describing the decode profile and bitstream encryption for the decoder.

`riid`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoder-iid -->[in] The identifier of the requested interface. To obtain [`ID3D12VideoDecoder`](#decode-objects), specify `IID_ID3D12VideoDecoder`.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoder-iid --></ins>

`ppVideoDecoder`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoder-output -->[out] On success, receives the requested interface pointer.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoder-output --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:CreateVideoDecoder-success -->`CreateVideoDecoder` returns `S_OK` on success.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:CreateVideoDecoder-success --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:requirements-20261218:0:modified:decoder-errors -->`CreateVideoDecoder` returns `E_INVALIDARG` for an invalid node selection, an unsupported decode profile or encryption choice, or an invalid coded interlace value. Allocation, interface selection and device removal failures can also propagate.<!-- d3d12-review-inline:end:video-decode:requirements-20261218:0:modified:decoder-errors --></ins>

#### Remarks

Decoding a new stream requires instantiating a new decoder object.

<a id="protected-video-api-contracts"></a>

<a id="protected-session-video-api-contracts"></a>

<a id="api-id3d12videodevice2-createvideodecoder1"></a>

### ID3D12VideoDevice2::CreateVideoDecoder1

#### Declaration

```cpp
HRESULT CreateVideoDecoder1(
    const D3D12_VIDEO_DECODER_DESC* pDesc,
    ID3D12ProtectedResourceSession *pProtectedResourceSession,
    REFIID riid,
    void** ppVideoDecoder);
```

#### Behavior

Creates a video decoder instance that contains the resolution-independent driver resources and state, with support for protected resources.

#### Parameters

`pDesc`

<ins><!-- d3d12-review-inline:begin:video-decode:five621:0:modified:pDesc -->[in] The [decoder description](#d3d12-video-decoder-desc).<!-- d3d12-review-inline:end:video-decode:five621:0:modified:pDesc --></ins>

`pProtectedResourceSession`

<ins><!-- d3d12-review-inline:begin:video-decode:five621:1:authored:pProtectedResourceSession -->[in, optional]<!-- d3d12-review-inline:end:video-decode:five621:1:authored:pProtectedResourceSession --></ins> Associates the decoder with a protected session.
Null selects an unprotected object. Non-null requires the
[supported protected decode configuration](video.md#protected-video-support)
and compatible device/node/type.

`riid`

<ins><!-- d3d12-review-inline:begin:video-decode:five621:2:authored:riid -->[in] The identifier of the requested interface. To obtain [`ID3D12VideoDecoder1`](#api-id3d12videodecoder1-getprotectedresourcesession), specify its IID.<!-- d3d12-review-inline:end:video-decode:five621:2:authored:riid --></ins>

`ppVideoDecoder`

<ins><!-- d3d12-review-inline:begin:video-decode:five621:3:authored:ppVideoDecoder -->[out] On success, receives the requested interface pointer.<!-- d3d12-review-inline:end:video-decode:five621:3:authored:ppVideoDecoder --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:five621:4:authored:CreateVideoDecoder-results -->`CreateVideoDecoder1` returns `S_OK` on success. The [failure results of `CreateVideoDecoder`](#create-video-decoder) also apply.<!-- d3d12-review-inline:end:video-decode:five621:4:authored:CreateVideoDecoder-results --></ins>

<a id="protected-decode-creation-results"></a>

<ins><!-- d3d12-review-inline:begin:video-decode:five621:5:authored:CreateVideoDecoder-protected -->For a non-null session, the runtime checks [protected decode support](video.md#d3d12-feature-data-video-decode-protected-resources). If the query fails, the method returns its failure code. If the query succeeds without `D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_SUPPORTED`, the method returns `E_INVALIDARG`.<!-- d3d12-review-inline:end:video-decode:five621:5:authored:CreateVideoDecoder-protected --></ins>

<a id="video-decoder-get-desc"></a>

### ID3D12VideoDecoder::GetDesc

#### Declaration

```cpp
D3D12_VIDEO_DECODER_DESC GetDesc();
```

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoder-desc -->Returns the [D3D12_VIDEO_DECODER_DESC](#d3d12-video-decoder-desc) supplied to [`CreateVideoDecoder`](#create-video-decoder) or [`CreateVideoDecoder1`](#api-id3d12videodevice2-createvideodecoder1).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoder-desc --></ins>

<a id="api-id3d12videodecoder1-getprotectedresourcesession"></a>

### ID3D12VideoDecoder1::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
    REFIID riid,
    void** ppProtectedSession);
```

#### Behavior

Gets the [ID3D12ProtectedResourceSession](resources.md#protected-resource-sessions) that was passed into [ID3D12VideoDevice2::CreateVideoDecoder1](#api-id3d12videodevice2-createvideodecoder1) when the [ID3D12VideoDecoder1](#protected-video-api-contracts) was created.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoder-association -->Selecting a different [command list protection context](#api-id3d12videodecodecommandlist2-setprotectedresourcesession) does not change this association.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoder-association --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:video-decode:AB-id3d12videodecoder1-getprotectedresourcesession-contract:2:authored:migration-b0397b7ea2d90e3c-0 -->`riid`

Selects an interface on the associated protected resource session.

`ppProtectedSession`

Receives that interface with a caller-owned COM reference.<!-- d3d12-review-inline:end:video-decode:AB-id3d12videodecoder1-getprotectedresourcesession-contract:2:authored:migration-b0397b7ea2d90e3c-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:AB-id3d12videodecoder1-getprotectedresourcesession-contract:4:authored:migration-6a3f927b8176d169-0 -->Returns the interface query's HRESULT. With no associated session it returns
`DXGI_ERROR_NOT_FOUND` and a null output. An unsupported requested interface
returns `E_NOINTERFACE`.<!-- d3d12-review-inline:end:video-decode:AB-id3d12videodecoder1-getprotectedresourcesession-contract:4:authored:migration-6a3f927b8176d169-0 --></ins>

<a id="d3d12-video-decoder-heap-desc"></a>

### D3D12_VIDEO_DECODER_HEAP_DESC

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODER_HEAP_DESC
{
    UINT NodeMask;
    D3D12_VIDEO_DECODE_CONFIGURATION Configuration;
    UINT DecodeWidth;
    UINT DecodeHeight;
    DXGI_FORMAT Format;
    DXGI_RATIONAL FrameRate;
    UINT BitRate;
    UINT MaxDecodePictureBufferCount;
} D3D12_VIDEO_DECODER_HEAP_DESC;
```

Describes a [ID3D12VideoDecoderHeap](#decode-objects). Pass this structure into [ID3D12VideoDevice::CreateVideoDecoderHeap](#create-video-decoder-heap) to create an instance of **ID3D12VideoDecoderHeap**.

#### Members

`NodeMask`

The node mask specifying the physical adapter on which the video <ins><!-- d3d12-review-inline:begin:video-decode:P-video_decoder_heap_desc-members:2:modified:source-2538d79c459cef5a-0-0 -->decoder heap<!-- d3d12-review-inline:end:video-decode:P-video_decoder_heap_desc-members:2:modified:source-2538d79c459cef5a-0-0 --></ins> will be used. For single GPU operation, set this to zero. If there are multiple GPU nodes, set a bit to identify the node, i.e. the device's physical adapter, <ins><!-- d3d12-review-inline:begin:video-decode:P-video_decoder_heap_desc-members:2:modified:source-2538d79c459cef5a-0-1 -->on which the video decoder heap will be used<!-- d3d12-review-inline:end:video-decode:P-video_decoder_heap_desc-members:2:modified:source-2538d79c459cef5a-0-1 --></ins>. Each bit in the mask corresponds to a single node. Only 1 bit may be set.

`Configuration`

A [D3D12_VIDEO_DECODE_CONFIGURATION](#d3d12-video-decode-configuration) structure specifying the configuration of the video decoder.

`DecodeWidth`

The decode width of the bitstream to be decoded.

`DecodeHeight`

The decode height of the bitstream to be decoded.

`Format`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decoder_heap_desc-members:10 -->A value from [DXGI_FORMAT](formats.md#dxgi-format) specifying the native decoded picture format.<!-- d3d12-review-inline:end:video-decode:P-video_decoder_heap_desc-members:10 --></ins>

`FrameRate`

The frame rate of the input video stream. For more information, see the Remarks section.

`BitRate`

The average bits per second data compression rate for the compressed video stream. For more information, see the Remarks section.

`MaxDecodePictureBufferCount`

The maximum number of decode picture buffers this stream can have.

#### Remarks

The *BitRate* and *FrameRate* parameters may be used by drivers to inform heuristics such as intermediate allocation sizes. Decoding a frame may fail if these values are insufficient for the video stream. Use [D3D12_QUERY_DATA_VIDEO_DECODE_STATISTICS](counters-queries-and-predication.md#video-decode-statistics) to determine if the video decode succeeded. If decode fails due to insufficient *BitRate* and *FrameRate* parameters, the *Status* field of this query is set to [D3D12_VIDEO_DECODE_STATUS_RATE_EXCEEDED](counters-queries-and-predication.md#video-decode-statistics). This query also returns new *BitRate* and *FrameRate* values that would succeed.

The *BitRate* and *FrameRate* parameters may also be set to zero. Drivers make worst-case assumptions when these values are used which may result in higher memory consumption with some adapters.

<a id="d3d12-feature-data-video-decoder-heap-size"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE

<ins><!-- d3d12-review-inline:begin:video-decode:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_DECODER_HEAP_SIZE` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE-selector:0:authored:reference-normalization --></ins>

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE
{
    D3D12_VIDEO_DECODER_HEAP_DESC VideoDecoderHeapDesc;         // input
    UINT64 MemoryPoolL0Size;                                    // output
    UINT64 MemoryPoolL1Size;                                    // output
} D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE;
```

<ins><!-- d3d12-review-inline:begin:video-decode:protection-fixes:4:modified:base -->Describes the allocation size of an unprotected video decoder heap. For a protected heap, use [`D3D12_FEATURE_VIDEO_DECODER_HEAP_SIZE1`](#d3d12-feature-data-video-decoder-heap-size1).<!-- d3d12-review-inline:end:video-decode:protection-fixes:4:modified:base --></ins>

#### Members

`VideoDecoderHeapDesc`

[in] A [D3D12_VIDEO_DECODER_HEAP_DESC](#d3d12-video-decoder-heap-desc) describing a [ID3D12VideoDecoderHeap](#decode-objects).

`MemoryPoolL0Size`

[out] The allocation size of the video decoder heap in the [L0 memory pool](resources.md#d3d12-memory-pool). L0 is the physical system memory pool. When the adapter is discrete/NUMA, this pool has greater bandwidth for the CPU and less bandwidth for the GPU. When the adapter is UMA, this pool is the only one which is valid. For more information, see [Residency](resources.md#residency).

`MemoryPoolL1Size`

[out] The allocation size of the video decoder heap in the L1 memory pool. L1 is typically known as the physical video memory pool. <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:l1 -->On discrete/NUMA adapters, [L1](resources.md#d3d12-memory-pool) has greater bandwidth for the GPU.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:l1 --></ins> When the adapter is UMA, this pool is not available. For more information, see [Residency](resources.md#residency).

<a id="d3d12-feature-data-video-decoder-heap-size1"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE1

<ins><!-- d3d12-review-inline:begin:video-decode:protection-fixes:0:authored:query -->Query: `D3D12_FEATURE_VIDEO_DECODER_HEAP_SIZE1` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support). The common members have the meanings and directions defined by [D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE](#d3d12-feature-data-video-decoder-heap-size).<!-- d3d12-review-inline:end:video-decode:protection-fixes:0:authored:query --></ins>

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE1
{
    D3D12_VIDEO_DECODER_HEAP_DESC VideoDecoderHeapDesc;         // input
    BOOL Protected;                                             // input
    UINT64 MemoryPoolL0Size;                                    // output
    UINT64 MemoryPoolL1Size;                                    // output
} D3D12_FEATURE_DATA_VIDEO_DECODER_HEAP_SIZE1;
```

#### Members

`Protected`

<ins><!-- d3d12-review-inline:begin:video-decode:protection-fixes:1:authored:protected -->[in] Set to `TRUE` to query the allocation size for a heap created with a non-null `pProtectedResourceSession` in [`CreateVideoDecoderHeap1`](#api-id3d12videodevice2-createvideodecoderheap1). Set to `FALSE` for an unprotected heap.<!-- d3d12-review-inline:end:video-decode:protection-fixes:1:authored:protected --></ins>

<a id="create-video-decoder-heap"></a>

### ID3D12VideoDevice::CreateVideoDecoderHeap

#### Declaration

```cpp
HRESULT CreateVideoDecoderHeap(
  const D3D12_VIDEO_DECODER_HEAP_DESC *pVideoDecoderHeapDesc,
  REFIID                              riid,
  void                                **ppVideoDecoderHeap
);
```

#### Behavior

Allocates a video decoder heap that contains the resolution-dependent driver resources and state.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:heap-support -->The heap configuration must be [supported for decoding](#d3d12-feature-data-video-decode-support). Heap allocation does not allocate the application's reference or output pictures.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:heap-support --></ins>

#### Parameters

`pVideoDecoderHeapDesc`

A pointer to a [D3D12_VIDEO_DECODER_HEAP_DESC](#d3d12-video-decoder-heap-desc) describing the decoding configuration.

`riid`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-iid -->[in] The identifier of the requested interface. To obtain [`ID3D12VideoDecoderHeap`](#decode-objects), specify `IID_ID3D12VideoDecoderHeap`.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-iid --></ins>

`ppVideoDecoderHeap`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-output -->[out] On success, receives the requested interface pointer.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-output --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:CreateVideoDecoderHeap-success -->`CreateVideoDecoderHeap` returns `S_OK` on success.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:CreateVideoDecoderHeap-success --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:requirements-20261218:0:modified:heap-errors -->The runtime checks the node mask. `CreateVideoDecoderHeap` returns `E_INVALIDARG` if the decode support query fails or the result lacks the `SUPPORTED` flag. Allocation, interface selection and device removal failures can also propagate.<!-- d3d12-review-inline:end:video-decode:requirements-20261218:0:modified:heap-errors --></ins>

<a id="api-id3d12videodevice2-createvideodecoderheap1"></a>

### ID3D12VideoDevice2::CreateVideoDecoderHeap1

#### Declaration

```cpp
HRESULT CreateVideoDecoderHeap1(
    const D3D12_VIDEO_DECODER_HEAP_DESC* pVideoDecoderHeapDesc,
    ID3D12ProtectedResourceSession *pProtectedResourceSession,
    REFIID riid,
    void** ppVideoDecoderHeap);
```

#### Behavior

Allocates a video decoder heap that contains the resolution-dependent driver resources and state, with support for protected resources.

#### Parameters

`pVideoDecoderHeapDesc`

<ins><!-- d3d12-review-inline:begin:video-decode:five621:6:modified:pVideoDecoderHeapDesc -->[in] The [decoder heap description](#d3d12-video-decoder-heap-desc).<!-- d3d12-review-inline:end:video-decode:five621:6:modified:pVideoDecoderHeapDesc --></ins>

`pProtectedResourceSession`

<ins><!-- d3d12-review-inline:begin:video-decode:five621:7:authored:pProtectedResourceSession -->[in, optional]<!-- d3d12-review-inline:end:video-decode:five621:7:authored:pProtectedResourceSession --></ins> Associates the heap with a protected session.
Null selects an unprotected object. Non-null requires the
[supported protected decode configuration](video.md#protected-video-support)
and compatible device/node/type.

`riid`

<ins><!-- d3d12-review-inline:begin:video-decode:five621:8:authored:riid -->[in] The identifier of the requested interface. To obtain [`ID3D12VideoDecoderHeap1`](#api-id3d12videodecoderheap1-getprotectedresourcesession), specify its IID.<!-- d3d12-review-inline:end:video-decode:five621:8:authored:riid --></ins>

`ppVideoDecoderHeap`

<ins><!-- d3d12-review-inline:begin:video-decode:five621:9:authored:ppVideoDecoderHeap -->[out] On success, receives the requested interface pointer.<!-- d3d12-review-inline:end:video-decode:five621:9:authored:ppVideoDecoderHeap --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:five621:10:authored:CreateVideoDecoderHeap-results -->`CreateVideoDecoderHeap1` returns `S_OK` on success. The [failure results of `CreateVideoDecoderHeap`](#create-video-decoder-heap) also apply.<!-- d3d12-review-inline:end:video-decode:five621:10:authored:CreateVideoDecoderHeap-results --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:five621:11:authored:CreateVideoDecoderHeap-protected -->For a non-null session, the [protected decode query results](#protected-decode-creation-results) also apply.<!-- d3d12-review-inline:end:video-decode:five621:11:authored:CreateVideoDecoderHeap-protected --></ins>

<a id="video-decoder-heap-get-desc"></a>

### ID3D12VideoDecoderHeap::GetDesc

#### Declaration

```cpp
D3D12_VIDEO_DECODER_HEAP_DESC GetDesc();
```

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-desc -->Returns the [D3D12_VIDEO_DECODER_HEAP_DESC](#d3d12-video-decoder-heap-desc) supplied to [`CreateVideoDecoderHeap`](#create-video-decoder-heap) or [`CreateVideoDecoderHeap1`](#api-id3d12videodevice2-createvideodecoderheap1).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-desc --></ins>

<a id="api-id3d12videodecoderheap1-getprotectedresourcesession"></a>

### ID3D12VideoDecoderHeap1::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
    REFIID riid,
    void** ppProtectedSession);
```

#### Behavior

Gets the [ID3D12ProtectedResourceSession](resources.md#protected-resource-sessions) that was passed into [ID3D12VideoDevice2::CreateVideoDecoderHeap1](#api-id3d12videodevice2-createvideodecoderheap1) when the [ID3D12VideoDecoderHeap1](#api-id3d12videodevice2-createvideodecoderheap1) was created.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-association -->Selecting a different [command list protection context](#api-id3d12videodecodecommandlist2-setprotectedresourcesession) does not change this association.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-association --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:video-decode:AB-id3d12videodecoderheap1-getprotectedresourcesession-contract:2:authored:migration-170b8a969556fe0c-0 -->`riid`

Selects an interface on the associated protected resource session.

`ppProtectedSession`

Receives that interface with a caller-owned COM reference.<!-- d3d12-review-inline:end:video-decode:AB-id3d12videodecoderheap1-getprotectedresourcesession-contract:2:authored:migration-170b8a969556fe0c-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:AB-id3d12videodecoderheap1-getprotectedresourcesession-contract:4:authored:migration-4545e9fb7c0e3453-0 -->Returns the interface query's HRESULT. With no associated session it returns
`DXGI_ERROR_NOT_FOUND` and a null output. An unsupported requested interface
returns `E_NOINTERFACE`.<!-- d3d12-review-inline:end:video-decode:AB-id3d12videodecoderheap1-getprotectedresourcesession-contract:4:authored:migration-4545e9fb7c0e3453-0 --></ins>

<a id="decode-list-lifecycle"></a>

## Decode command list lifecycle

<ins><!-- d3d12-review-inline:begin:video-decode:architecture:1:authored:setup -->See [decode command list creation](video.md#video-recording-lifetime) for the list type and device interfaces.<!-- d3d12-review-inline:end:video-decode:architecture:1:authored:setup --></ins>

<a id="video-recording-lifetime"></a>

<a id="recording-ordering-and-lifetime"></a>

<ins><!-- d3d12-review-inline:begin:video-foundation:N-recording:2:authored:migration-587eb4624483c22e-0 -->Creation and `Reset` start with predication disabled. `ClearState` also
disables predication, without resetting the allocator or starting a new
recording. `DecodeFrame` and `DecodeFrame1` are [predicated operations](counters-queries-and-predication.md#predication-operation-matrix).
See [video `SetPredication`](counters-queries-and-predication.md#videodecode-setpredication) for the predicate.<!-- d3d12-review-inline:end:video-foundation:N-recording:2:authored:migration-587eb4624483c22e-0 --></ins>

The decoder may be used to record commands with multiple command lists, but commands cannot be recorded simultaneously. The application is responsible for synchronizing access to the decoder while recording commands.

<ins><!-- d3d12-review-inline:begin:video-foundation:P-ordering:1 -->Commands recorded against the decoder must also be executed in the order they were recorded. [Decode frame](#decode-frame) operations may modify the contents of the decoder’s internal resources when they are executed on the GPU and subsequent decode frame operations may depend upon those modifications.<!-- d3d12-review-inline:end:video-foundation:P-ordering:1 --></ins>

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

<ins><!-- d3d12-review-inline:begin:video-decode:LA-video-annotation-owner:0:authored:migration-d19af4d2525c6898-0 -->See [Command list annotations](diagnostics.md#command-list-annotations).
See [Annotation state](command-list-state.md#annotations).<!-- d3d12-review-inline:end:video-decode:LA-video-annotation-owner:0:authored:migration-d19af4d2525c6898-0 --></ins>

<a id="decode-clear-state"></a>

### ID3D12VideoDecodeCommandList::ClearState

#### Declaration

```cpp
void ClearState();
```

#### Behavior

Resets the state of a <ins><!-- d3d12-review-inline:begin:video-decode:P-clear-summary:0:modified:source-30b405a035a90708-0-0 -->video decode<!-- d3d12-review-inline:end:video-decode:P-clear-summary:0:modified:source-30b405a035a90708-0-0 --></ins> command list back to the state it was in when the command list was created.

<ins><!-- d3d12-review-inline:begin:video-decode:N-clear:0:authored:migration-4a4f1e6805248d1e-0 -->ClearState disables predication on the existing recording. It is not Reset
and does not reclaim command allocator storage or erase earlier recorded
decode work.<!-- d3d12-review-inline:end:video-decode:N-clear:0:authored:migration-4a4f1e6805248d1e-0 --></ins>

#### Return values

None

<a id="decode-close"></a>

### ID3D12VideoDecodeCommandList::Close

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

<ins><!-- d3d12-review-inline:begin:video-decode:N-close:0:authored:migration-5de93a6fabebafa7-0 -->Pending [query resolution](counters-queries-and-predication.md#videodecode-resolvequerydata)
work can be emitted while closing.<!-- d3d12-review-inline:end:video-decode:N-close:0:authored:migration-5de93a6fabebafa7-0 --></ins>

<a id="decode-reset"></a>

### ID3D12VideoDecodeCommandList::Reset

#### Declaration

```cpp
HRESULT Reset(
  ID3D12CommandAllocator *pAllocator
);
```

#### Behavior

Resets a command list back to its initial state as if a new command list was just created.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:reset-effects -->Successful `Reset` puts the list into the recording state and disables predication. `Reset` does not wait for GPU completion. See [`ID3D12CommandAllocator::Reset`](execution.md#allocator-reset) for the separate reuse and completion requirements of the allocator’s recorded storage.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:reset-effects --></ins>

#### Parameters

`pAllocator`

A pointer to the [ID3D12CommandAllocator](execution.md#command-storage) object that the device creates command lists from.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:allocator -->`pAllocator` must have the video decode type and must be available for recording with this list.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:allocator --></ins>

#### Return values

Returns **S\_OK** if successful; otherwise, returns one of the following values:

- **E\_FAIL** if the command list was not in the "closed" state when the **Reset** call was made, or the per-device limit would have been exceeded.
- **E\_OUTOFMEMORY** if the operating system ran out of memory.
- **E\_INVALIDARG** if the allocator is currently being used with another command list in the "recording" state or if the specified allocator was created with the wrong type.

See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="api-id3d12videodecodecommandlist2-setprotectedresourcesession"></a>

### ID3D12VideoDecodeCommandList2::SetProtectedResourceSession

#### Declaration

```cpp
void SetProtectedResourceSession(
    ID3D12ProtectedResourceSession *pProtectedResourceSession);
```

#### Behavior

Specifies whether or not protected resources can be accessed by subsequent commands in the video decode command list. By default, no protected resources are enabled. After calling **SetProtectedResourceSession** with a valid session, protected resources of the same type can refer to that session. After calling **SetProtectedResourceSession** with **NULL**, no protected resources can be accessed.

<ins><!-- d3d12-review-inline:begin:video-decode:AB-id3d12videodecodecommandlist2-setprotectedresourcesession-contract:0:authored:migration-e6ba4c8c91a66a9b-0 -->This changes the command list's protection context and preserves ordinary
bindings. See [Protected video](video.md#protected-video-support), [Protection state](command-list-state.md#protection), and [Predication policies](counters-queries-and-predication.md#predication-operation-matrix).<!-- d3d12-review-inline:end:video-decode:AB-id3d12videodecodecommandlist2-setprotectedresourcesession-contract:0:authored:migration-e6ba4c8c91a66a9b-0 --></ins>

## Decode inputs and resources

<a id="decode-frame-resources"></a>

### Frame arguments and resources

<!-- d3d12-review-context:begin:video-decode:source-first-video-core-fixes:1:modified:decode-inputs -->
The decoder and current heap configurations must match. The runtime rejects reserved resources for the compressed bitstream, reference pictures, output pictures and histogram buffers.

The compressed bitstream must occupy a nonempty buffer range. The runtime rejects an `Offset` that is not a multiple of `D3D12_VIDEO_DECODE_MIN_BITSTREAM_OFFSET_ALIGNMENT` (256 bytes). `Offset + Size` must fit in the buffer without overflow.

Reference and output pictures must be 2D textures with one mip level. Each subresource index must select plane 0 of the chosen array slice. Reference formats must match their respective heaps, and the native decode picture format must match the current heap’s `Format`. When conversion is enabled, the application must supply a native reference destination.
<!-- d3d12-review-context:end:video-decode:source-first-video-core-fixes:1:modified:decode-inputs -->

<ins><!-- d3d12-review-inline:begin:video-decode:N-resource-validation:1:authored:migration-4f05cf25c5402cb2-0 -->The normal output texture must not be reference-only. When separate
reference-only allocations are required, output conversion supplies the native
reference destination separately from the interoperable output.<!-- d3d12-review-inline:end:video-decode:N-resource-validation:1:authored:migration-4f05cf25c5402cb2-0 --></ins>

<a id="video-decode-resources"></a>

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
native reference allocations. See [decode capabilities](#decode-capabilities).
Reference-only allocations are restricted by
[`VIDEO_DECODE_REFERENCE_ONLY`](resources.md#d3d12_resource_flag_video_decode_reference_only)
and the [ordinary-copy prohibition](resource-operations.md#copy-self-and-alias).<!-- d3d12-review-inline:end:video-foundation:N-states:1:authored:migration-a4576329a063c838-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video:destination-20261218:18:modified:revision -->Decode capability does not by itself establish shader, RTV or UAV view support.
Codec bitstream grammar and codec-specific DXVA payload layouts are [external decode inputs](#codec-input-boundary).<!-- d3d12-review-inline:end:video:destination-20261218:18:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:recording -->The runtime checks frame argument types, picture parameter sizes, resource ranges, decoder and heap compatibility, references, outputs and conversion. For [`DecodeFrame1`](#decode-frame1), it also checks histogram arguments. The debug layer checks resource states. [`Close`](#decode-close) reports deferred recording errors.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:recording --></ins>

<a id="codec-input-boundary"></a>

### Codec input boundary

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:codec -->The DXVA specification for the codec and profile determines which frame arguments apply and the layout, version and meaning of each buffer. See the [DXVA declarations](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/dxva/), the [H.264/AVC DXVA specification](https://www.microsoft.com/en-us/download/details.aspx?id=11323) and the [HEVC DXVA specification](https://www.microsoft.com/en-us/download/details.aspx?id=39947).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:codec --></ins>

<a id="d3d12-video-decode-argument-type"></a>

### D3D12_VIDEO_DECODE_ARGUMENT_TYPE

<a id="declaration-46"></a>

#### Declaration

```cpp
typedef enum D3D12_VIDEO_DECODE_ARGUMENT_TYPE
{
    D3D12_VIDEO_DECODE_ARGUMENT_TYPE_PICTURE_PARAMETERS = 0,
    D3D12_VIDEO_DECODE_ARGUMENT_TYPE_INVERSE_QUANTIZATION_MATRIX = 1,
    D3D12_VIDEO_DECODE_ARGUMENT_TYPE_SLICE_CONTROL = 2,
    D3D12_VIDEO_DECODE_ARGUMENT_TYPE_HUFFMAN_TABLE = 3,
} D3D12_VIDEO_DECODE_ARGUMENT_TYPE;
```

Specifies the argument type of a [D3D12_VIDEO_DECODE_FRAME_ARGUMENT](#d3d12-video-decode-frame-argument).

#### Constants

##### `D3D12_VIDEO_DECODE_ARGUMENT_TYPE_PICTURE_PARAMETERS`

The argument is a picture decoding parameter buffer.

##### `D3D12_VIDEO_DECODE_ARGUMENT_TYPE_INVERSE_QUANTIZATION_MATRIX`

The argument is an inverse quantization matrix buffer.

##### `D3D12_VIDEO_DECODE_ARGUMENT_TYPE_SLICE_CONTROL`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_argument_type-members:6 -->The argument is a slice control buffer.<!-- d3d12-review-inline:end:video-decode:P-video_decode_argument_type-members:6 --></ins>

##### `D3D12_VIDEO_DECODE_ARGUMENT_TYPE_HUFFMAN_TABLE`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:huffman -->For MJPEG decoding, the argument is a [`DXVA_HuffmanTable_MJPEG`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/dxva/ns-dxva-dxva_huffmantable_mjpeg) buffer.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:huffman --></ins>

#### Remarks

The values used with the argument type are defined by the DXVA specification for a given codec.

<a id="d3d12-video-decode-frame-argument"></a>

### D3D12_VIDEO_DECODE_FRAME_ARGUMENT

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_FRAME_ARGUMENT
{
    D3D12_VIDEO_DECODE_ARGUMENT_TYPE Type;
    UINT Size;
    void *pData;
} D3D12_VIDEO_DECODE_FRAME_ARGUMENT;
```

Represents the decode parameters for a frame. Parameter definitions are specified by the [codec specification](#codec-input-boundary) for each decode profile.

#### Members

`Type`

A member of the [D3D12_VIDEO_DECODE_ARGUMENT_TYPE](#d3d12-video-decode-argument-type) enumeration specifying the type of argument.

`Size`

The size of the data in *<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_frame_argument-members:4:modified:source-9d465afe1ea59189-0-0 -->pData<!-- d3d12-review-inline:end:video-decode:P-video_decode_frame_argument-members:4:modified:source-9d465afe1ea59189-0-0 --></ins>*, in bytes.

`pData`

A pointer to the argument data.

<a id="d3d12-video-decode-compressed-bitstream"></a>

### D3D12_VIDEO_DECODE_COMPRESSED_BITSTREAM

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_COMPRESSED_BITSTREAM
{
    ID3D12Resource* pBuffer;
    UINT64 Offset;
    UINT64 Size;
} D3D12_VIDEO_DECODE_COMPRESSED_BITSTREAM;
```

Represents a compressed bitstream from which video is decoded.

#### Members

`pBuffer`

A pointer to an [ID3D12Resource](resources.md#resource-storage) representing the source buffer containing the compressed bitstream to decode.

`Offset`

The offset to the beginning of the first slice. <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:alignment -->See [Frame arguments and resources](#decode-frame-resources) for alignment and range requirements and [decode tiers](#d3d12-video-decode-tier) for slice layout.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:alignment --></ins>

`Size`

The size of the subregion of *pBuffer* that contains the bitstream.

<a id="d3d12-video-decode-reference-frames"></a>

### D3D12_VIDEO_DECODE_REFERENCE_FRAMES

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_REFERENCE_FRAMES
{
    UINT NumTexture2Ds;
    ID3D12Resource** ppTexture2Ds;
    UINT* pSubresources;
    ID3D12VideoDecoderHeap** ppHeaps; // If null, assume single decoder heap from input args.
} D3D12_VIDEO_DECODE_REFERENCE_FRAMES;
```

Contains the list of reference frames for the current decode operation. Either a texture array or an array of textures can be specified.

#### Members

`NumTexture2Ds`

The number of references specified in the *ppTexture2Ds* field.

`ppTexture2Ds`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_reference_frames-members:4 -->A list of reference textures. When specifying texture arrays, each entry will point to the same resource. When specifying an array of textures, each entry will point to a separate resource.<!-- d3d12-review-inline:end:video-decode:P-video_decode_reference_frames-members:4 --></ins>

`pSubresources`

An array of subresource indices for the reference textures specified in *ppTexture2Ds*. NULL indicates that subresource 0 should be assumed for each resource.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:subresources -->**Qualification:** For non-null references, the inspected runtime validation path dereferences `pSubresources` despite the documented null default. Whether it is safe to omit the array in this case is unresolved. See [Frame arguments and resources](#decode-frame-resources) for the picture and plane requirements.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:subresources --></ins>

With texture arrays within a single resource, the subresource indices point to the array index of the first resource plane. With an array of textures in individual resources, the subresource index is typically zero.

The video device driver uses the "PicEntry" indices defined in the DXVA spec for the codec to dereference this array to find the subresource index to use with the corresponding resource. For example, in HEVC, the Driver uses [DXVA_PicEntry_HEVC::Index7Bits](https://learn.microsoft.com/en-us/windows/win32/medfound/dxva-picentry-hevc) as an index for this array.

`ppHeaps`

An array of [ID3D12VideoDecoderHeap](#decode-objects) objects. This field is used with formats that support non-key frame resolution changes, allowing the caller to pass in the previous resolution's heap, relative to the reference it's being used for, in addition to the current resolution heap.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:heaps -->If `ppHeaps` is null, the input’s current decoder heap is the default for the references. Use of previous-resolution heaps depends on the [resolution change flag](#d3d12-video-decode-configuration-flags) and the codec contract.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:heaps --></ins>

#### Remarks

Reference textures may have limitations such as a requirement to allocate reference buffers as a texture array. For information on the requirements for different decoder configurations, see [D3D12_VIDEO_DECODE_TIER](#d3d12-video-decode-tier).

<a id="d3d12-video-decode-input-stream-arguments"></a>

### D3D12_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS
{
    UINT NumFrameArguments;
    D3D12_VIDEO_DECODE_FRAME_ARGUMENT FrameArguments[D3D12_VIDEO_DECODE_MAX_ARGUMENTS];
    D3D12_VIDEO_DECODE_REFERENCE_FRAMES ReferenceFrames;
    D3D12_VIDEO_DECODE_COMPRESSED_BITSTREAM CompressedBitstream;
    ID3D12VideoDecoderHeap *pHeap;
} D3D12_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS;
```

Specifies the parameters for the input stream for a video decode operation.

#### Members

`NumFrameArguments`

The count of frame parameters provided in the *FrameArguments* field. The maximum number of frame arguments is 10.

`FrameArguments[10]`

An array of [D3D12_VIDEO_DECODE_FRAME_ARGUMENT](#d3d12-video-decode-frame-argument) structures containing the parameters to decode a frame.

`ReferenceFrames`

A [D3D12_VIDEO_DECODE_REFERENCE_FRAMES](#d3d12-video-decode-reference-frames) structure containing the reference frames needed to decode a frame.

`CompressedBitstream`

A [D3D12_VIDEO_DECODE_COMPRESSED_BITSTREAM](#d3d12-video-decode-compressed-bitstream) structure representing the compressed bitstream in a single continuous buffer.

`pHeap`

An [ID3D12VideoDecoderHeap](#decode-objects) representing a pointer to the heap for the current decode resolution.

## Conversion and output pictures

<a id="d3d12-feature-data-video-decode-conversion-support"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODE_CONVERSION_SUPPORT

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_CONVERSION_SUPPORT -->Query: `D3D12_FEATURE_VIDEO_DECODE_CONVERSION_SUPPORT` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_CONVERSION_SUPPORT --></ins>

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODE_CONVERSION_SUPPORT
{
    UINT NodeIndex;                                             // input
    D3D12_VIDEO_DECODE_CONFIGURATION Configuration;             // input
    D3D12_VIDEO_SAMPLE DecodeSample;                            // input
    D3D12_VIDEO_FORMAT OutputFormat;                            // input
    DXGI_RATIONAL FrameRate;                                    // input
    UINT BitRate;                                               // input
    D3D12_VIDEO_DECODE_CONVERSION_SUPPORT_FLAGS SupportFlags;   // output
    D3D12_VIDEO_SCALE_SUPPORT ScaleSupport;                     // output
} D3D12_FEATURE_DATA_VIDEO_DECODE_CONVERSION_SUPPORT;
```

#### Members

`NodeIndex`

[in] <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_conversion_support-members:2 -->The zero-based index of the device node to query. For a single-node device, this is zero.<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_conversion_support-members:2 --></ins>

`Configuration`

[in] A [D3D12_VIDEO_DECODE_CONFIGURATION](#d3d12-video-decode-configuration) structure describing the decode configuration.

<a id="d3d12-video-sample"></a>
<a id="d3d12_video_sample"></a>

`DecodeSample`

[in] A [D3D12_VIDEO_SAMPLE](video.md#d3d12-video-sample) structure <ins><!-- d3d12-review-inline:begin:video-decode:recheck-20261218:0:modified:sample -->describing the decoded sample before conversion<!-- d3d12-review-inline:end:video-decode:recheck-20261218:0:modified:sample --></ins>.

<a id="d3d12-video-format"></a>
<a id="d3d12_video_format"></a>

`OutputFormat`

[in] A [D3D12_VIDEO_FORMAT](video.md#d3d12-video-format) structure containing the output sample description.

`FrameRate`

[in] The frame rate of the video content. This is used by the driver to determine whether the video can be decoded in real-time.

`BitRate`

[in] The average bits per second data compression rate for the compressed video stream. This is used by the driver to determine whether the video can be decoded in real-time.

`SupportFlags`

[out] A combination of values from the [D3D12_VIDEO_DECODE_CONVERSION_SUPPORT_FLAGS](#d3d12-video-decode-conversion-support-flags) indicating the support for the specified conversion.

<a id="d3d12-video-scale-support"></a>
<a id="d3d12_video_scale_support"></a>

`ScaleSupport`

[out] A [D3D12_VIDEO_SCALE_SUPPORT](video.md#d3d12-video-scale-support) structure representing the output size range for decode conversion.

#### Remarks

<a id="d3d12-video-size-range"></a>
<a id="d3d12_video_size_range"></a>

<a id="d3d12-video-scale-support-flags"></a>
<a id="d3d12_video_scale_support_flags"></a>
<a id="declaration-45"></a>
<a id="d3d12_video_scale_support_flag_none"></a>
<a id="d3d12_video_scale_support_flag_pow2_only"></a>
<a id="d3d12_video_scale_support_flag_even_dimensions_only"></a>
<a id="d3d12_video_scale_support_flag_dpb_encoder_resources"></a>

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:scale -->`SupportFlags` indicates whether the requested color space and format conversion is supported. For a supported conversion, callers should check both [`ScaleSupport.OutputSizeRange`](video.md#d3d12-video-size-range) and any restrictions in [`ScaleSupport.Flags`](video.md#d3d12-video-scale-support-flags) to determine whether the requested scale is supported.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:scale --></ins>

<a id="d3d12-video-decode-conversion-support-flags"></a>

### D3D12_VIDEO_DECODE_CONVERSION_SUPPORT_FLAGS

<a id="declaration-44"></a>

#### Declaration

```cpp
typedef enum D3D12_VIDEO_DECODE_CONVERSION_SUPPORT_FLAGS
{
    D3D12_VIDEO_DECODE_CONVERSION_SUPPORT_FLAG_NONE = 0x0,
    D3D12_VIDEO_DECODE_CONVERSION_SUPPORT_FLAG_SUPPORTED = 0x1,

} D3D12_VIDEO_DECODE_CONVERSION_SUPPORT_FLAGS;
```

Specifies whether a video decode conversion operation is supported.

#### Constants

##### `D3D12_VIDEO_DECODE_CONVERSION_SUPPORT_FLAG_NONE`

The video decode conversion operation isn't supported.

##### `D3D12_VIDEO_DECODE_CONVERSION_SUPPORT_FLAG_SUPPORTED`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_conversion_support_flags-members:4 -->The video decode conversion operation is supported.<!-- d3d12-review-inline:end:video-decode:P-video_decode_conversion_support_flags-members:4 --></ins>

#### Remarks

This enumeration is used by the [D3D12_FEATURE_DATA_VIDEO_DECODE_CONVERSION_SUPPORT](#d3d12-feature-data-video-decode-conversion-support) structure.

<a id="d3d12-video-decode-conversion-arguments"></a>

### D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS
{
    BOOL Enable;
    ID3D12Resource* pReferenceTexture2D;
    UINT ReferenceSubresource;
    DXGI_COLOR_SPACE_TYPE OutputColorSpace;
    DXGI_COLOR_SPACE_TYPE DecodeColorSpace;
} D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS;
```

Specifies the parameters for decode output conversion. [D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS1](#d3d12-video-decode-conversion-arguments1) is used for the same purpose, but provides additional fields for output width and output height.

<a id="members-20"></a>

#### Members

`Enable`

A boolean value indicating whether decode conversion should be used.

`pReferenceTexture2D`

A pointer to an [ID3D12Resource](resources.md#resource-storage) containing the native decoding output. When downsampling is enabled, the output at native decode resolution, color space, and format may be required for future decode submissions (as reference frames, for instance).

`ReferenceSubresource`

The subresource index of the resource provided in <ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_conversion_arguments-members:6 -->*pReferenceTexture2D*<!-- d3d12-review-inline:end:video-decode:P-video_decode_conversion_arguments-members:6 --></ins> to use.

`OutputColorSpace`

A value from the [DXGI_COLOR_SPACE_TYPE](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ne-dxgicommon-dxgi_color_space_type) enumeration specifying the target color space of the output.

`DecodeColorSpace`

A value from the [DXGI_COLOR_SPACE_TYPE](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ne-dxgicommon-dxgi_color_space_type) enumeration specifying the source-decoded color space before conversion.

#### Remarks

Scaling is specified by the difference between the native decode texture size and the output texture size.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:legacy -->**Qualification:** The inspected runtime translates [`DecodeFrame`](#decode-frame) using the native heap dimensions for the version-1 conversion arguments. Whether different texture sizes alone enable legacy downscaling is unresolved. [`DecodeFrame1`](#decode-frame1) supplies explicit [`OutputWidth` and `OutputHeight`](#d3d12-video-decode-conversion-arguments1).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:legacy --></ins>

Use [D3D12_FEATURE_VIDEO_DECODE_CONVERSION_SUPPORT](#d3d12-feature-data-video-decode-conversion-support) to determine if a conversion combination is supported.

The source and destination resolution and format are communicated by the resource properties of decode textures and the output buffer specified in <ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_conversion_arguments-remarks:3 -->[ID3D12VideoDecodeCommandList::DecodeFrame](#decode-frame)<!-- d3d12-review-inline:end:video-decode:P-video_decode_conversion_arguments-remarks:3 --></ins>.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:conversion -->Conversion support depends on the configuration, formats, color spaces and reported scaling range and flags. See [Frame arguments and resources](#decode-frame-resources) for the native reference destination requirements.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:conversion --></ins>

<a id="d3d12-video-decode-conversion-arguments1"></a>

### D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS1

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS1
{
    BOOL Enable;
    ID3D12Resource* pReferenceTexture2D;
    UINT ReferenceSubresource;
    DXGI_COLOR_SPACE_TYPE OutputColorSpace;
    DXGI_COLOR_SPACE_TYPE DecodeColorSpace;
    UINT OutputWidth;
    UINT OutputHeight;
} D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS1;
```

Specifies the parameters for decode output conversion. [D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS](#d3d12-video-decode-conversion-arguments) is used for the same purpose, but does not contain fields for output width and output height.

<a id="members-22"></a>

#### Members

`Enable`

A boolean value indicating whether decode conversion should be used.

`pReferenceTexture2D`

A pointer to an [ID3D12Resource](resources.md#resource-storage) containing the native decoding output. When downsampling is enabled, the output at native decode resolution, color space, and format may be required for future decode submissions (as reference frames, for instance).

`ReferenceSubresource`

The subresource index of the resource provided in <ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_conversion_arguments1-members:6 -->*pReferenceTexture2D*<!-- d3d12-review-inline:end:video-decode:P-video_decode_conversion_arguments1-members:6 --></ins> to use.

`OutputColorSpace`

A value from the [DXGI_COLOR_SPACE_TYPE](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ne-dxgicommon-dxgi_color_space_type) enumeration specifying the target color space of the output.

`DecodeColorSpace`

A value from the [DXGI_COLOR_SPACE_TYPE](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ne-dxgicommon-dxgi_color_space_type) enumeration specifying the source-decoded color space before conversion.

`OutputWidth`

The output width, in pixels.

`OutputHeight`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_conversion_arguments1-members:14 -->The output height, in pixels.<!-- d3d12-review-inline:end:video-decode:P-video_decode_conversion_arguments1-members:14 --></ins>

<a id="d3d12-video-decode-output-stream-arguments"></a>

### D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS
{
    ID3D12Resource* pOutputTexture2D;
    UINT OutputSubresource;
    D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS ConversionArguments;
} D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS;
```

Specifies the parameters for the output stream for a video decode operation. [D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS1](#d3d12-video-decode-output-stream-arguments1) is used for the same purpose, but provides an additional field for histograms.

<a id="members-21"></a>

#### Members

`pOutputTexture2D`

An [ID3D12Resource](resources.md#resource-storage) representing the output texture. If decode conversion is enabled, this texture will contain the post-conversion output. If decode conversion is not enabled, this texture will contain the decode output.

`OutputSubresource`

The index of the output subresource of *pOutputTexture2D* to use. This allows you to specify array indices if the output is an array.

`ConversionArguments`

An optional [D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS](#d3d12-video-decode-conversion-arguments) structure containing output conversion parameters.

## Histogram support and versioned output

<a id="d3d12-feature-data-video-decode-histogram"></a>

### D3D12_FEATURE_DATA_VIDEO_DECODE_HISTOGRAM

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_HISTOGRAM -->Query: `D3D12_FEATURE_VIDEO_DECODE_HISTOGRAM` with [`ID3D12VideoDevice::CheckFeatureSupport`](video.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:D3D12_FEATURE_VIDEO_DECODE_HISTOGRAM --></ins>

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_DECODE_HISTOGRAM
{
    UINT NodeIndex;                                                       // in
    GUID DecodeProfile;                                                   // in
    UINT Width;                                                           // in
    UINT Height;                                                          // in
    DXGI_FORMAT DecodeFormat;                                             // in
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAGS Components;              // out
    UINT BinCount;                                                        // out
    UINT CounterBitDepth;                                                 // out
} D3D12_FEATURE_DATA_VIDEO_DECODE_HISTOGRAM;
```

#### Members

`NodeIndex`

[in] <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_histogram-members:2 -->The zero-based index of the device node to query. For a single-node device, this is zero.<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_histogram-members:2 --></ins>

`DecodeProfile`

[in] A GUID representing the decode profile for which histogram capabilities will be queried. Get a list of available profile GUIDs by calling [ID3D12VideoDevice::CheckFeatureSupport](video.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_DECODE_PROFILES](#d3d12-feature-data-video-decode-profiles).

`Width`

[in] The decode width of the source stream.

`Height`

[in] The decode height of the source stream.

`DecodeFormat`

[in] The [DXGI_FORMAT](formats.md#dxgi-format) representing the decode format.

`Components`

[out] A bitwise OR combination of values from the [D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAGS](#d3d12-video-decode-histogram-component-flags) enumeration <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_histogram-members:12 -->reporting the components of a DXGI\_FORMAT for which histograms are supported.<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_histogram-members:12 --></ins>

`BinCount`

[out] The number of per component bins supported. <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_histogram-members:14:modified:source-cf90ab8f934b38b4-0-0 -->When histograms are supported, this<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_histogram-members:14:modified:source-cf90ab8f934b38b4-0-0 --></ins> value must be greater than or equal to 64 and must be a power of 2 (e.g. 64, 128, 256, 512...).

`CounterBitDepth`

[out] The bit depth of the bin counter. The counter is always stored in a 32-bit value and therefore this value must specify 32 bits or less. The counter is stored in the lower bits of the 32-bit storage. The upper bits are set to zero. <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_histogram-members:16:modified:migration-3eb7415d9dbfbd98-0 -->If a bin's counter exceeds this bit depth<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_histogram-members:16:modified:migration-3eb7415d9dbfbd98-0 --></ins>, the value is set to the maximum counter value. <ins><!-- d3d12-review-inline:begin:video-decode:P-feature_data_video_decode_histogram-members:16:modified:migration-909b327048644148-1 -->When histograms are supported, valid values for *CounterBitDepth* are 16, 24, and 32.<!-- d3d12-review-inline:end:video-decode:P-feature_data_video_decode_histogram-members:16:modified:migration-909b327048644148-1 --></ins>

<a id="d3d12-video-decode-histogram-component"></a>

### D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT

<a id="declaration-47"></a>

#### Declaration

```cpp
typedef enum D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT
{
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_Y = 0,
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_U = 1,
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_V = 2,

    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_R = 0,
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_G = 1,
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_B = 2,

    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_A = 3,
} D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT;
```

Specifies indices for arrays of per component histogram information.

#### Constants

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_Y`

If the format is a YUV format, indicates a histogram for the Y component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_U`

If the format is a YUV format, indicates a histogram for the U component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_V`

If the format is a YUV format, indicates a histogram for the V component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_R`

If the format is an RGB/BGR format, indicates a histogram for the R component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_G`

If the format is an RGB/BGR format, indicates a histogram for the G component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_B`

If the format is an RGB/BGR format, indicates a histogram for the B component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_A`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_histogram_component-members:14 -->If the format has an alpha channel, indicates a histogram for the A component.<!-- d3d12-review-inline:end:video-decode:P-video_decode_histogram_component-members:14 --></ins>

<a id="remarks-12"></a>

#### Remarks

The [D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAGS](#d3d12-video-decode-histogram-component-flags) is the flags enumeration used by [D3D12_FEATURE_DATA_VIDEO_DECODE_HISTOGRAM](#d3d12-feature-data-video-decode-histogram) <ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_histogram_component-remarks:1:modified:migration-1e7a8c0c8e140707-0 -->to report the components for which histograms are supported.<!-- d3d12-review-inline:end:video-decode:P-video_decode_histogram_component-remarks:1:modified:migration-1e7a8c0c8e140707-0 --></ins>

<a id="d3d12-video-decode-histogram-component-flags"></a>

### D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAGS

<a id="declaration-48"></a>

#### Declaration

```cpp
typedef enum D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAGS
{
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_NONE = 0x0,

    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_Y = (1 << D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_Y),
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_U = (1 << D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_U),
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_V = (1 << D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_V),

    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_R = (1 << D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_R),
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_G = (1 << D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_G),
    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_B = (1 << D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_B),

    D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_A = (1 << D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_A),
} D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAGS;
```

Flags for indicating a subset of components used with video decode histogram. This enumeration is used by the [D3D12_FEATURE_DATA_VIDEO_DECODE_HISTOGRAM](#d3d12-feature-data-video-decode-histogram) structure.

<a id="constants-8"></a>

#### Constants

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_NONE`

No associated component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_Y`

If the format is a YUV format, indicates the Y component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_U`

If the format is a YUV format, indicates the U component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_V`

If the format is a YUV format, indicates the V component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_R`

If the format is an RGB/BGR format, indicates the R component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_G`

If the format is an RGB/BGR format, indicates the G component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_B`

If the format is an RGB/BGR format, indicates the B component.

##### `D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_A`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_histogram_component_flags-members:16 -->If the format is an RGB/BGR format, indicates the A component.<!-- d3d12-review-inline:end:video-decode:P-video_decode_histogram_component_flags-members:16 --></ins>

<a id="d3d12-video-decode-output-histogram"></a>

### D3D12_VIDEO_DECODE_OUTPUT_HISTOGRAM

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_OUTPUT_HISTOGRAM
{
    UINT64 Offset;
    ID3D12Resource* pBuffer;
} D3D12_VIDEO_DECODE_OUTPUT_HISTOGRAM;
```

Represents the histogram output buffer for a single component.

<a id="members-23"></a>

#### Members

`Offset`

The offset location in *pBuffer* to write the component histogram. Must be 256-byte aligned. Set to zero when a component is disabled.

`pBuffer`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_output_histogram-members:4 -->An [ID3D12Resource](resources.md#resource-storage)<!-- d3d12-review-inline:end:video-decode:P-video_decode_output_histogram-members:4 --></ins> representing the target buffer for hardware to write the components histogram. Set to a nullptr when the component histogram is disabled.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:range -->For an enabled component, the buffer must hold [`BinCount`](#d3d12-feature-data-video-decode-histogram) 32-bit counters starting at `Offset`. `Offset + 4 * BinCount` must fit in the buffer without integer overflow.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:range --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:allocation -->The application allocates histogram buffers under the [resource and heap requirements](resources.md#resource-contracts).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:allocation --></ins>

#### Remarks

Histogram output buffers are provided in the *Histograms* field of the [D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS1](#d3d12-video-decode-output-stream-arguments1) structure.

<a id="d3d12-video-decode-output-stream-arguments1"></a>

### D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS1

#### Declaration

```cpp
typedef struct D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS1
{
    ID3D12Resource* pOutputTexture2D;
    UINT OutputSubresource;
    D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS1 ConversionArguments;
    D3D12_VIDEO_DECODE_OUTPUT_HISTOGRAM Histograms[D3D12_VIDEO_DECODE_MAX_HISTOGRAM_COMPONENTS];
} D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS1;
```

Specifies the parameters for the output stream for a video decode operation. [D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS](#d3d12-video-decode-output-stream-arguments) is used for the same purpose, but does not provide a field for histograms.

<a id="members-24"></a>

#### Members

`pOutputTexture2D`

An [ID3D12Resource](resources.md#resource-storage) representing the output texture. If decode conversion is enabled, this texture will contain the post-conversion output. If decode conversion is not enabled, this texture will contain the decode output.

`OutputSubresource`

The index of the output subresource of *pOutputTexture2D* to use. This allows you to specify array indices if the output is an array.

`ConversionArguments`

<ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_output_stream_arguments1-members:6 -->An optional [D3D12_VIDEO_DECODE_CONVERSION_ARGUMENTS1](#d3d12-video-decode-conversion-arguments1) structure containing output conversion parameters.<!-- d3d12-review-inline:end:video-decode:P-video_decode_output_stream_arguments1-members:6 --></ins>

`Histograms[4]`

An array of [D3D12_VIDEO_DECODE_OUTPUT_HISTOGRAM](#d3d12-video-decode-output-histogram) <ins><!-- d3d12-review-inline:begin:video-decode:P-video_decode_output_stream_arguments1-members:8 -->structures specifying destinations for histogram data.<!-- d3d12-review-inline:end:video-decode:P-video_decode_output_stream_arguments1-members:8 --></ins> The maximum size of the array is 4.

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:indices -->[`D3D12_VIDEO_DECODE_HISTOGRAM_COMPONENT`](#d3d12-video-decode-histogram-component) gives the array index for each component.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:indices --></ins>

<a id="decode-frame-apis"></a>

## Recording a decode

<ins><!-- d3d12-review-inline:begin:video-foundation:N-frame-route:1:authored:migration-a111aa1e3400d4d9-0 -->Each [`DecodeFrame`](#decode-frame) operation supplies the current
decoder heap, compressed bitstream buffer range, codec-specific CPU frame
arguments, explicit reference picture resources/subresources, and output
texture/subresource. The application manages the reference frames and sets
them for every decode. Conversion can produce an ordinary output separately
from the native picture retained for future references.
[`DecodeFrame1`](#decode-frame1) uses the same input type, with
explicit conversion dimensions and per-component histogram destinations in
its version-1 output type.<!-- d3d12-review-inline:end:video-foundation:N-frame-route:1:authored:migration-a111aa1e3400d4d9-0 --></ins>

<a id="decode-frame"></a>

### ID3D12VideoDecodeCommandList::DecodeFrame

#### Declaration

```cpp
void DecodeFrame(
  ID3D12VideoDecoder                               *pDecoder,
  const D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS *pOutputArguments,
  const D3D12_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS  *pInputArguments
);
```

#### Behavior

Records a decode frame operation to the command list. Inputs, outputs, and parameters for the decode are specified as arguments to this method.

See [Frame arguments and resources](#decode-frame-resources).

#### Parameters

`pDecoder`

A pointer to an [ID3D12VideoDecoder](#decode-objects) interface representing a decoder instance.

`pOutputArguments`

A [D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS](#d3d12-video-decode-output-stream-arguments) structure specifying the output surface and output arguments.

`pInputArguments`

A [D3D12_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS](#d3d12-video-decode-input-stream-arguments) structure specifying the input bitstream, reference frames, and other input parameters.

#### Return values

None

#### Remarks

The [ID3D12VideoDecodeCommandList1::DecodeFrame1](#decode-frame1) method provides the same functionality as this method, but adds support for decode histograms.

<a id="decode-frame1"></a>

### ID3D12VideoDecodeCommandList1::DecodeFrame1

#### Declaration

```cpp
void DecodeFrame1(
  ID3D12VideoDecoder                                *pDecoder,
  const D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS1 *pOutputArguments,
  const D3D12_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS   *pInputArguments
);
```

<a id="behavior-12"></a>

#### Behavior

Records a decode frame operation to the command list. Inputs, outputs, and parameters for the decode are specified as arguments to this method. Takes a [D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS1](#d3d12-video-decode-output-stream-arguments1) structure to support video decode histograms.

See [Frame arguments and resources](#decode-frame-resources).

#### Parameters

`pDecoder`

A pointer to an [ID3D12VideoDecoder](#decode-objects) interface representing a decoder instance.

`pOutputArguments`

A [D3D12_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS1](#d3d12-video-decode-output-stream-arguments1) structure specifying the output surface and output arguments.

`pInputArguments`

A [D3D12_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS](#d3d12-video-decode-input-stream-arguments) structure specifying the input bitstream, reference frames, and other input parameters.

#### Return values

None

<a id="decode-submission"></a>

### Submission and decode status

<ins><!-- d3d12-review-inline:begin:video-foundation:N-recording:1:authored:migration-5ea01e0663627a5e-0 -->The application submits a video decode list to a compatible video decode queue with
[`ExecuteCommandLists`](execution.md#execute-command-lists).
Successful `Close` is a recording result, not a decoded picture success status.
The [video decode statistics](counters-queries-and-predication.md#video-decode-statistics)
query reports GPU decode status and rate feedback. It uses `EndQuery` and
`ResolveQueryData` without `BeginQuery`.<!-- d3d12-review-inline:end:video-foundation:N-recording:1:authored:migration-5ea01e0663627a5e-0 --></ins>

<a id="decode-driver"></a>

<a id="published-driver-and-hardware-responsibilities"></a>

## Driver responsibilities

<a id="pfnd3d12ddi_video_getcaps"></a>

<a id="video-capability-query"></a>

<ins><!-- d3d12-review-inline:begin:video-decode:architecture:2:authored:driver -->The runtime queries decode support through the video device table’s [`pfnGetCaps` slot](video.md#pfnd3d12ddi_video_getcaps).<!-- d3d12-review-inline:end:video-decode:architecture:2:authored:driver --></ins>

<a id="ddi-table-members"></a>

### Driver table members

| Table | Member | DDI typedef |
|---|---|---|
| `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnCalcPrivateVideoDecoderSize` | `PFND3D12DDI_CALCPRIVATEVIDEODECODERSIZE_0072` |
| `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnCreateVideoDecoder` | `PFND3D12DDI_CREATEVIDEODECODER_0072` |
| `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnDestroyVideoDecoder` | `PFND3D12DDI_DESTROYVIDEODECODER_0021` |
| `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnCalcPrivateVideoDecoderHeapSize` | `PFND3D12DDI_CALCPRIVATEVIDEODECODERHEAPSIZE_0072` |
| `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnCreateVideoDecoderHeap` | `PFND3D12DDI_CREATEVIDEODECODERHEAP_0072` |
| `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnDestroyVideoDecoderHeap` | `PFND3D12DDI_DESTROYVIDEODECODERHEAP_0032` |
| `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_DECODE_0094` | `pfnDecodeFrame` | `PFND3D12DDI_VIDEO_DECODE_FRAME_0041_1` |

<a id="ddi-argument-layouts"></a>

### Driver argument layouts

<a id="configuration-and-creation"></a>

#### <ins><!-- d3d12-review-inline:begin:video-decode:architecture:4:modified:configuration -->Configuration and heap size query<!-- d3d12-review-inline:end:video-decode:architecture:4:modified:configuration --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:N-ddi-layout-roles:1:authored:migration-37751b6ea9b930ad-0 -->`D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020.BitstreamEncryption` uses a GUID rather than the API enum. The unencrypted value is `D3D12DDI_VIDEO_DECODE_BITSTREAM_ENCRYPTION_NONE`.<!-- d3d12-review-inline:end:video-decode:N-ddi-layout-roles:1:authored:migration-37751b6ea9b930ad-0 --></ins>

```cpp
typedef enum D3D12DDI_VIDEO_CODED_INTERLACE_TYPE_0020
{
    D3D12DDI_VIDEO_CODED_INTERLACE_TYPE_0020_NONE = 0,
    D3D12DDI_VIDEO_CODED_INTERLACE_TYPE_0020_FIELD_BASED = 1,
} D3D12DDI_VIDEO_CODED_INTERLACE_TYPE_0020;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020
{
    GUID DecodeProfile;
    GUID BitstreamEncryption;
    D3D12DDI_VIDEO_CODED_INTERLACE_TYPE_0020 InterlaceType;
} D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020;
```

```cpp
DEFINE_GUID(D3D12DDI_VIDEO_DECODE_BITSTREAM_ENCRYPTION_NONE, 0x1b81beD0, 0xa0c7, 0x11d3, 0xb9, 0x84, 0x00, 0xc0, 0x4f, 0x2e, 0x73, 0xc5);
```

<ins><!-- d3d12-review-inline:begin:video-decode:protection-fixes:5:authored:legacy -->The earlier `_0033` size payload embeds the heap description and has no protection input. The [current size payload](#ddi-capability-payloads) takes `Protected` rather than the session handle used for [private object sizing and heap creation](#current-driver-declarations-and-table-members).<!-- d3d12-review-inline:end:video-decode:protection-fixes:5:authored:legacy --></ins>

```cpp
typedef struct D3D12DDIARG_CREATE_VIDEO_DECODER_HEAP_0033
{
    UINT NodeMask;
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020    Configuration;
    UINT                                        DecodeWidth;
    UINT                                        DecodeHeight;
    DXGI_FORMAT                                 Format;
    DXGI_RATIONAL                               FrameRate;
    UINT                                        BitRate;
    UINT                                        MaxDecodePictureBufferCount;
} D3D12DDIARG_CREATE_VIDEO_DECODER_HEAP_0033;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODER_HEAP_SIZE_DATA_0033
{
    D3D12DDIARG_CREATE_VIDEO_DECODER_HEAP_0033 VideoDecoderHeapDesc;    // input
    UINT64 MemoryPoolL0Size;                                            // output
    UINT64 MemoryPoolL1Size;                                            // output
} D3D12DDI_VIDEO_DECODER_HEAP_SIZE_DATA_0033;
```

<a id="ddi-capability-payloads"></a>

### Decode capability payloads

<ins><!-- d3d12-review-inline:begin:video-decode:architecture:3:authored:payloads -->For the request structure, see [`D3D12DDIARG_VIDEO_GETCAPS_0020`](video.md#video-getcaps-arguments). The conversion support payload uses the common [picture and scaling types](video.md#video-driver-picture-types).<!-- d3d12-review-inline:end:video-decode:architecture:3:authored:payloads --></ins>

| Capability (`D3D12DDICAPS_TYPE_VIDEO_0020`) | Value | Payload |
|---|---|---|
| `D3D12DDICAPS_TYPE_VIDEO_0020_DECODE_SUPPORT` | 0 | <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:payload-DECODE_SUPPORT_DATA_0020 -->`D3D12DDI_VIDEO_DECODE_SUPPORT_DATA_0020`<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:payload-DECODE_SUPPORT_DATA_0020 --></ins> |
| `D3D12DDICAPS_TYPE_VIDEO_0020_DECODE_PROFILES` | 1 | <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:payload-DECODE_PROFILES_DATA_0020 -->`D3D12DDI_VIDEO_DECODE_PROFILES_DATA_0020`<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:payload-DECODE_PROFILES_DATA_0020 --></ins> |
| `D3D12DDICAPS_TYPE_VIDEO_0020_DECODE_FORMATS` | 2 | <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:payload-DECODE_FORMATS_DATA_0020 -->`D3D12DDI_VIDEO_DECODE_FORMATS_DATA_0020`<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:payload-DECODE_FORMATS_DATA_0020 --></ins> |
| `D3D12DDICAPS_TYPE_VIDEO_0020_DECODE_CONVERSION_SUPPORT` | 3 | <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:payload-DECODE_CONVERSION_SUPPORT_DATA_0032 -->`D3D12DDI_VIDEO_DECODE_CONVERSION_SUPPORT_DATA_0032`<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:payload-DECODE_CONVERSION_SUPPORT_DATA_0032 --></ins> |
| `D3D12DDICAPS_TYPE_VIDEO_0032_DECODER_HEAP_SIZE` | 8 | <ins><!-- d3d12-review-inline:begin:video-decode:protection-fixes:2:authored:payload -->`D3D12DDI_VIDEO_DECODER_HEAP_SIZE_DATA_0072`<!-- d3d12-review-inline:end:video-decode:protection-fixes:2:authored:payload --></ins> |
| `D3D12DDICAPS_TYPE_VIDEO_0032_DECODE_PROFILE_COUNT` | 10 | <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:payload-DECODE_PROFILE_COUNT_DATA_0032 -->`D3D12DDI_VIDEO_DECODE_PROFILE_COUNT_DATA_0032`<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:payload-DECODE_PROFILE_COUNT_DATA_0032 --></ins> |
| `D3D12DDICAPS_TYPE_VIDEO_0032_DECODE_FORMAT_COUNT` | 11 | <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:payload-DECODE_FORMAT_COUNT_DATA_0032 -->`D3D12DDI_VIDEO_DECODE_FORMAT_COUNT_DATA_0032`<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:payload-DECODE_FORMAT_COUNT_DATA_0032 --></ins> |
| `D3D12DDICAPS_TYPE_VIDEO_0040_DECODE_HISTOGRAM` | 18 | <ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:payload-DECODE_HISTOGRAM_DATA_0041 -->`D3D12DDI_VIDEO_DECODE_HISTOGRAM_DATA_0041`<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:payload-DECODE_HISTOGRAM_DATA_0041 --></ins> |

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_PROFILE_COUNT_DATA_0032
{
    UINT NodeIndex;                                             // input
    UINT ProfileCount;                                          // output
} D3D12DDI_VIDEO_DECODE_PROFILE_COUNT_DATA_0032;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_PROFILES_DATA_0020
{
    UINT NodeIndex;                                  // input
    UINT ProfileCount;                               // input
    GUID *pProfiles;                                 // output
} D3D12DDI_VIDEO_DECODE_PROFILES_DATA_0020;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_FORMAT_COUNT_DATA_0032
{
    UINT NodeIndex;                                                             // input
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020 Configuration;                     // input
    UINT FormatCount;                                                           // output
} D3D12DDI_VIDEO_DECODE_FORMAT_COUNT_DATA_0032;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_FORMATS_DATA_0020
{
    UINT NodeIndex;                                          // input
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020 Configuration;  // input
    UINT FormatCount;                                        // input
    DXGI_FORMAT *pOutputFormats;                             // output
} D3D12DDI_VIDEO_DECODE_FORMATS_DATA_0020;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_SUPPORT_DATA_0020
{
    UINT NodeIndex;                                                         // input
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020 Configuration;                 // input
    UINT Width;                                                             // input
    UINT Height;                                                            // input
    DXGI_FORMAT DecodeFormat;                                               // input
    DXGI_RATIONAL FrameRate;                                                // input
    UINT BitRate;                                                           // input
    D3D12DDI_VIDEO_DECODE_SUPPORT_FLAGS_0020 SupportFlags;                  // output
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_FLAGS_0020 ConfigurationFlags;      // output
    D3D12DDI_VIDEO_DECODE_TIER_0020 DecodeTier;                             // output
} D3D12DDI_VIDEO_DECODE_SUPPORT_DATA_0020;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_CONVERSION_SUPPORT_DATA_0032
{
    UINT NodeIndex;                                                            // input
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020 Configuration;                    // input
    D3D12DDI_VIDEO_SAMPLE_DESCRIPTION_0020 DecodeSample;                       // input
    D3D12DDI_VIDEO_FORMAT_DESCRIPTION_0020 OutputFormat;                       // input
    DXGI_RATIONAL FrameRate;                                                   // input
    UINT BitRate;                                                              // input
    D3D12DDI_VIDEO_DECODE_CONVERSION_SUPPORT_FLAGS_0020 SupportFlags;          // output
    D3D12DDI_VIDEO_SCALE_SUPPORT_0032 ScaleSupport;                            // output
} D3D12DDI_VIDEO_DECODE_CONVERSION_SUPPORT_DATA_0032;
```

<ins><!-- d3d12-review-inline:begin:video-decode:protection-fixes:3:authored:transport -->For both [decoder heap size](#d3d12-feature-data-video-decoder-heap-size) queries, the runtime translates the node mask and decode configuration and passes the heap description fields directly in `D3D12DDI_VIDEO_DECODER_HEAP_SIZE_DATA_0072`. It sets `Protected` to `FALSE` for `DECODER_HEAP_SIZE` and passes the application's `Protected` value for [`DECODER_HEAP_SIZE1`](#d3d12-feature-data-video-decoder-heap-size1). `pInfo` is null and `DataSize` is `sizeof(D3D12DDI_VIDEO_DECODER_HEAP_SIZE_DATA_0072)`.<!-- d3d12-review-inline:end:video-decode:protection-fixes:3:authored:transport --></ins>

```cpp
typedef struct D3D12DDI_VIDEO_DECODER_HEAP_SIZE_DATA_0072
{
    UINT NodeMask;                                            // input
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020 Configuration;    // input
    UINT DecodeWidth;                                         // input
    UINT DecodeHeight;                                        // input
    DXGI_FORMAT Format;                                       // input
    DXGI_RATIONAL FrameRate;                                  // input
    UINT BitRate;                                             // input
    UINT MaxDecodePictureBufferCount;                         // input
    BOOL Protected;                                           // input
    UINT64 MemoryPoolL0Size;                                  // output
    UINT64 MemoryPoolL1Size;                                  // output
} D3D12DDI_VIDEO_DECODER_HEAP_SIZE_DATA_0072;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_HISTOGRAM_DATA_0041
{
    UINT NodeIndex;                                                         // in
    GUID DecodeProfile;                                                     // in
    UINT Width;                                                             // in
    UINT Height;                                                            // in
    DXGI_FORMAT DecodeFormat;                                               // in
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAGS_0041 Components;        // out
    UINT BinCount;                                                          // out
    UINT CounterBitDepth;                                                   // out
} D3D12DDI_VIDEO_DECODE_HISTOGRAM_DATA_0041;
```

```cpp
typedef enum D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041
{
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_Y = 0,
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_U = 1,
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_V = 2,

    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_R = 0,
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_G = 1,
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_B = 2,

    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_A = 3,
} D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041;
```

```cpp
typedef enum D3D12DDI_VIDEO_DECODE_SUPPORT_FLAGS_0020
{
    D3D12DDI_VIDEO_DECODE_SUPPORT_FLAG_0020_NONE                    = 0,
    D3D12DDI_VIDEO_DECODE_SUPPORT_FLAG_0020_SUPPORTED               = 0x1,

} D3D12DDI_VIDEO_DECODE_SUPPORT_FLAGS_0020;
```

```cpp
typedef enum D3D12DDI_VIDEO_DECODE_CONFIGURATION_FLAGS_0020
{
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_FLAG_0020_NONE                                     = 0x0,
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_FLAG_0020_HEIGHT_ALIGNMENT_MULTIPLE_32_REQUIRED    = 0x1,
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_FLAG_0020_POST_PROCESSING_SUPPORTED                = 0x2,
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_FLAG_0020_REFERENCE_ONLY_ALLOCATIONS_REQUIRED      = 0x4,
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_FLAG_0032_ALLOW_RESOLUTION_CHANGE_ON_NON_KEY_FRAME = 0x8,

} D3D12DDI_VIDEO_DECODE_CONFIGURATION_FLAGS_0020;
```

```cpp
typedef enum D3D12DDI_VIDEO_DECODE_TIER_0020
{
    D3D12DDI_VIDEO_DECODE_TIER_0020_NOT_SUPPORTED = 0,
    D3D12DDI_VIDEO_DECODE_TIER_0020_1 = 1,
    D3D12DDI_VIDEO_DECODE_TIER_0020_2 = 2,
    D3D12DDI_VIDEO_DECODE_TIER_0020_3 = 3,
} D3D12DDI_VIDEO_DECODE_TIER_0020;
```

```cpp
typedef enum D3D12DDI_VIDEO_DECODE_CONVERSION_SUPPORT_FLAGS_0020
{
    D3D12DDI_VIDEO_DECODE_CONVERSION_SUPPORT_FLAG_0020_NONE = 0,
    D3D12DDI_VIDEO_DECODE_CONVERSION_SUPPORT_FLAG_0020_SUPPORTED = 0x1,

} D3D12DDI_VIDEO_DECODE_CONVERSION_SUPPORT_FLAGS_0020;
```

```cpp
typedef enum D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAGS_0041
{
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_0041_NONE = 0x0,

    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_0041_Y = (1 << D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_Y),
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_0041_U = (1 << D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_U),
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_0041_V = (1 << D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_V),

    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_0041_R = (1 << D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_R),
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_0041_G = (1 << D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_G),
    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_0041_B = (1 << D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_B),

    D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAG_0041_A = (1 << D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_0041_A),

} D3D12DDI_VIDEO_DECODE_HISTOGRAM_COMPONENT_FLAGS_0041;
```

<a id="current-driver-declarations-and-table-members"></a>

### Decoder and decoder heap creation arguments

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:authored:session -->For both creation structures, `hDrvProtectedResourceSession` is the driver handle for the associated protected resource session, or null for unprotected creation. See [Protected video driver support](video.md#protected-video-driver-support).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:authored:session --></ins>

```cpp
typedef struct D3D12DDIARG_CREATE_VIDEO_DECODER_HEAP_0072
{
    UINT NodeMask;
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020    Configuration;
    UINT                                        DecodeWidth;
    UINT                                        DecodeHeight;
    DXGI_FORMAT                                 Format;
    DXGI_RATIONAL                               FrameRate;
    UINT                                        BitRate;
    UINT                                        MaxDecodePictureBufferCount;
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030     hDrvProtectedResourceSession;
} D3D12DDIARG_CREATE_VIDEO_DECODER_HEAP_0072;
```

```cpp
typedef struct D3D12DDIARG_CREATE_VIDEO_DECODER_0072
{
    UINT NodeMask;
    D3D12DDI_VIDEO_DECODE_CONFIGURATION_0020    Configuration;
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030     hDrvProtectedResourceSession;
} D3D12DDIARG_CREATE_VIDEO_DECODER_0072;
```

<a id="pfnd3d12ddi_calcprivatevideodecodersize_0072"></a>

### Decoder private CPU object sizing

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoder-pair -->The runtime uses this sizing function and the [decoder creation DDI](#decoder-creation) for [`CreateVideoDecoder`](#create-video-decoder) and [`CreateVideoDecoder1`](#api-id3d12videodevice2-createvideodecoder1).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoder-pair --></ins>

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:storage -->See [Video driver objects and recording](video.md#video-driver-storage) for private storage, creation failure and destruction of both decoders and decoder heaps.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:storage --></ins>

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEVIDEODECODERSIZE_0072 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_DECODER_0072* pArgs);
```

#### Parameters

`hDrvDevice`

The hardware device being processed.

`pArgs`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:args-2127 -->[in] The [decoder creation arguments](#current-driver-declarations-and-table-members).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:args-2127 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:size-2131 -->Returns the size in bytes of the driver’s private CPU object for the decoder.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:size-2131 --></ins>

<a id="pfnd3d12ddi_createvideodecoder_0072"></a>

### Decoder creation

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEVIDEODECODER_0072 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_DECODER_0072* pArgs, D3D12DDI_HVIDEODECODER_0020 hDrvVideoDecoder );
```

#### Parameters

`hDrvDevice`

The hardware device being processed.

`pArgs`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:args-2203 -->[in] The [decoder creation arguments](#current-driver-declarations-and-table-members).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:args-2203 --></ins>

`hDrvVideoDecoder`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:handle-2207 -->Driver video decoder handle.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:handle-2207 --></ins>

### PFND3D12DDI_DESTROYVIDEODECODER_0021

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYVIDEODECODER_0021 )( D3D12DDI_HDEVICE hDrvDevice, D3D12DDI_HVIDEODECODER_0020 hDrvVideoDecoder );
```

<a id="parameters-16"></a>

#### Parameters

<ins><!-- d3d12-review-inline:begin:video-decode:ddi-parameters-PFND3D12DDI_DESTROYVIDEODECODER_0021:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`hDrvVideoDecoder`

Driver video decoder handle.<!-- d3d12-review-inline:end:video-decode:ddi-parameters-PFND3D12DDI_DESTROYVIDEODECODER_0021:0:authored:reference-completion --></ins>

<a id="pfnd3d12ddi_calcprivatevideodecoderheapsize_0072"></a>

### Decoder heap private CPU object sizing

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-pair -->The runtime uses this sizing function and the [decoder heap creation DDI](#decoder-heap-creation) for [`CreateVideoDecoderHeap`](#create-video-decoder-heap) and [`CreateVideoDecoderHeap1`](#api-id3d12videodevice2-createvideodecoderheap1).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:CreateVideoDecoderHeap-pair --></ins>

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEVIDEODECODERHEAPSIZE_0072 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_DECODER_HEAP_0072* pArgs);
```

#### Parameters

`hDrvDevice`

The hardware device being processed.

`pArgs`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:args-2167 -->[in] The [decoder heap creation arguments](#current-driver-declarations-and-table-members).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:args-2167 --></ins>

<a id="return-values-16"></a>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:size-2171 -->Returns the size in bytes of the driver’s private CPU object for the decoder heap.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:size-2171 --></ins>

<a id="pfnd3d12ddi_createvideodecoderheap_0072"></a>

### Decoder heap creation

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEVIDEODECODERHEAP_0072 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_DECODER_HEAP_0072* pArgs, D3D12DDI_HVIDEODECODERHEAP_0032 hDrvVideoDecoderHeap );
```

#### Parameters

`hDrvDevice`

The hardware device being processed.

`pArgs`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:args-2243 -->[in] The [decoder heap creation arguments](#current-driver-declarations-and-table-members).<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:args-2243 --></ins>

`hDrvVideoDecoderHeap`

<ins><!-- d3d12-review-inline:begin:video-decode:destination-20261218:0:modified:handle-2247 -->Driver video decoder heap handle.<!-- d3d12-review-inline:end:video-decode:destination-20261218:0:modified:handle-2247 --></ins>

### PFND3D12DDI_DESTROYVIDEODECODERHEAP_0032

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYVIDEODECODERHEAP_0032 )( D3D12DDI_HDEVICE hDrvDevice, D3D12DDI_HVIDEODECODERHEAP_0032 hDrvVideoDecoderHeap );
```

#### Parameters

<ins><!-- d3d12-review-inline:begin:video-decode:ddi-parameters-PFND3D12DDI_DESTROYVIDEODECODERHEAP_0032:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`hDrvVideoDecoderHeap`

Driver video decoder heap handle.<!-- d3d12-review-inline:end:video-decode:ddi-parameters-PFND3D12DDI_DESTROYVIDEODECODERHEAP_0032:0:authored:reference-completion --></ins>

<a id="decode-driver-frame-layouts"></a>

### Decode frame argument layouts

#### Frame input

```cpp
typedef enum D3D12DDI_VIDEO_DECODE_PARAMETER_TYPE_0020
{
    D3D12DDI_VIDEO_DECODE_PARAMETER_TYPE_0020_PICTURE_PARAMETERS = 0,
    D3D12DDI_VIDEO_DECODE_PARAMETER_TYPE_0020_INVERSE_QUANTIZATION_MATRIX = 1,
    D3D12DDI_VIDEO_DECODE_PARAMETER_TYPE_0020_SLICE_CONTROL = 2,
    D3D12DDI_VIDEO_DECODE_PARAMETER_TYPE_0097_HUFFMAN_TABLE = 3,
} D3D12DDI_VIDEO_DECODE_PARAMETER_TYPE_0020;
```

```cpp
#define D3D12DDI_VIDEO_DECODE_MAX_ARGUMENTS_0020 10
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_FRAME_ARGUMENT_0020
{
    D3D12DDI_VIDEO_DECODE_PARAMETER_TYPE_0020 Type;
    void *pData;
    UINT Size;
} D3D12DDI_VIDEO_DECODE_FRAME_ARGUMENT_0020;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_REFERENCE_FRAMES_0032
{
    D3D12DDI_HRESOURCE* hDrvTexture2Ds;
    UINT* pSubresources;
    D3D12DDI_HVIDEODECODERHEAP_0032* hDrvVideoDecoderHeaps;
    UINT NumTexture2Ds;
} D3D12DDI_VIDEO_DECODE_REFERENCE_FRAMES_0032;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_COMPRESSED_BITSTREAM_0032
{
    D3D12DDI_HRESOURCE hDrvBuffer;
    UINT64 Offset;
    UINT64 Size;
} D3D12DDI_VIDEO_DECODE_COMPRESSED_BITSTREAM_0032;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_DECRYPTION_ARGUMENTS_0030
{
    D3D12DDI_HCRYPTOSESSIONPOLICY_0030 hDrvCryptoSessionPolicy;
    CONST VOID* pIV;
    UINT IVSize;
    CONST VOID* pSubSampleMappingBlock;
    UINT SubSampleMappingCount;
} D3D12DDI_VIDEO_DECODE_DECRYPTION_ARGUMENTS_0030;
```

<ins><!-- d3d12-review-inline:begin:video-decode:architecture:5:modified:decryption -->For an unencrypted bitstream, the handle, pointers, sizes and counts in `D3D12DDI_VIDEO_DECODE_DECRYPTION_ARGUMENTS_0030` are zero.<!-- d3d12-review-inline:end:video-decode:architecture:5:modified:decryption --></ins>

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS_0032
{
    D3D12DDI_VIDEO_DECODE_FRAME_ARGUMENT_0020 FrameArguments[D3D12DDI_VIDEO_DECODE_MAX_ARGUMENTS_0020];
    UINT NumFrameArguments;
    D3D12DDI_VIDEO_DECODE_REFERENCE_FRAMES_0032 ReferenceFrames;
    D3D12DDI_VIDEO_DECODE_COMPRESSED_BITSTREAM_0032 CompressedBitstream;
    D3D12DDI_VIDEO_DECODE_DECRYPTION_ARGUMENTS_0030 DecryptionParameters;
    D3D12DDI_HVIDEODECODERHEAP_0032 hDrvVideoDecoderHeap;
} D3D12DDI_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS_0032;
```

#### Output, conversion and histogram variants

```cpp
#define D3D12DDI_VIDEO_DECODE_MAX_HISTOGRAM_COMPONENTS 4
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_COMPONENT_HISTOGRAM_0041
{
    UINT64 Offset;
    D3D12DDI_HRESOURCE hDrvBuffer;
} D3D12DDI_VIDEO_DECODE_COMPONENT_HISTOGRAM_0041;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_CONVERSION_ARGUMENTS_0041
{
    BOOL Enable;
    D3D12DDI_HRESOURCE hDrvReferenceTexture2D;
    UINT ReferenceSubresource;
    DXGI_COLOR_SPACE_TYPE OutputColorSpace;
    DXGI_COLOR_SPACE_TYPE DecodeColorSpace;
    UINT OutputWidth;
    UINT OutputHeight;
} D3D12DDI_VIDEO_DECODE_CONVERSION_ARGUMENTS_0041;
```

```cpp
typedef struct D3D12DDI_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS_0041_1
{
    D3D12DDI_HRESOURCE hDrvOutputTexture2D;
    UINT OutputSubresource;
    D3D12DDI_VIDEO_DECODE_CONVERSION_ARGUMENTS_0041 ConversionArguments;
    D3D12DDI_VIDEO_DECODE_COMPONENT_HISTOGRAM_0041 Histograms[D3D12DDI_VIDEO_DECODE_MAX_HISTOGRAM_COMPONENTS];
} D3D12DDI_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS_0041_1;
```

<a id="decode-frame-recording-callback"></a>

<a id="pfnd3d12ddi_video_decode_frame_0041_1"></a>

### Decode frame recording DDI

<a id="versioned-decode-frame-recording-callback"></a>

<a id="versioned-decode-frame-recording-ddi"></a>

<ins><!-- d3d12-review-inline:begin:video-decode:weekend-decode-ddi-route:0 -->`PFND3D12DDI_VIDEO_DECODE_FRAME_0041_1` implements [DecodeFrame](#decode-frame) and [DecodeFrame1](#decode-frame1).<!-- d3d12-review-inline:end:video-decode:weekend-decode-ddi-route:0 --></ins>

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_VIDEO_DECODE_FRAME_0041_1 )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    D3D12DDI_HVIDEODECODER_0020 hDrvDecoder,
    const D3D12DDI_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS_0041_1* pOutputStreamParameters,
    const D3D12DDI_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS_0032* pInputStreamParameters
    );
```

<a id="parameters-17"></a>

#### Parameters

`hDrvCommandList`

A handle to the driver's data for the command list. The driver uses this region of memory to store internal data structures that are related to its command list.

`hDrvDecoder`

The video decoder that contains internal state for this decode session. Examples include motion vectors, internal temporary allocations, etc. <ins><!-- d3d12-review-inline:begin:video-decode:E-decoder-creation-route:0:modified:opus-application -->See [Decoder creation](#decoder-creation).<!-- d3d12-review-inline:end:video-decode:E-decoder-creation-route:0:modified:opus-application --></ins>

`pOutputStreamParameters`

Specifies the output surface and output parameters. See [D3D12DDI_VIDEO_DECODE_OUTPUT_STREAM_ARGUMENTS](#decode-driver-frame-layouts).

`pInputStreamParameters`

Specifies the input bit stream, parameters, reference frames, and other input parameters for the decode operation. See [D3D12DDI_VIDEO_DECODE_INPUT_STREAM_ARGUMENTS](#decode-driver-frame-layouts).

<a id="return-values-17"></a>

#### Return values

None
