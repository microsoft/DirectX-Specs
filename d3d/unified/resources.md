# Resources and memory

A resource is a buffer or texture. A heap supplies storage for resource data. The [storage model](#storage-models) determines how the two are associated: a committed resource has an implicit heap, a placed resource occupies a range of a heap, and a reserved resource can have individual tiles mapped to heap storage.

<a id="resource-storage"></a>

## Resource identity and storage

Resources require GPU virtual address (VA) space to access physical memory.

The driver interface separates virtual address management for resources from physical memory management for heaps. The API can combine both operations, as it does for [committed resources](#committed-resources).

Within its [memory budget](#residency), an application can control how much physical memory it allocates and how it maps resource virtual addresses to that memory. The application cannot reference physical addresses (PA) directly.

The concept of "Heaps" in "Resource Heaps" is not to be confused with the other D3D12 concepts of "Heaps" in the "Descriptor Heaps" or "Query Heaps" features.

The driver can choose whether each resource reuses both the virtual address range and physical memory, or if each resource has its own virtual address range mapped to the same physical memory.

<a id="gpu-virtual-address-limits"></a>

<a id="tiled-virtual-address"></a>

### D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT

Query: `D3D12_FEATURE_GPU_VIRTUAL_ADDRESS_SUPPORT` with [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).

#### Declaration

<a id="d3d12-feature-data-gpu-virtual-address-support"></a>

```cpp
typedef struct D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT {
  UINT MaxGPUVirtualAddressBitsPerResource;
  UINT MaxGPUVirtualAddressBitsPerProcess;
} D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT;
```

These capability fields report address bit counts, not byte sizes or guarantees that an allocation will succeed.

#### Members

`MaxGPUVirtualAddressBitsPerResource`

[out] The maximum GPU virtual address bits per resource.

The per-resource limit can be lower or higher than the per-process limit. For example, on some UMA adapters a 32-bit process has fewer address bits than an individual resource. Only reserved resources or NULL-mapped pages can take advantage of a per-resource limit greater than the per-process limit.

`MaxGPUVirtualAddressBitsPerProcess`

[out] The maximum GPU virtual address bits per process.

When the GPU virtual address space available to the process is close in size to the residency budget, [Evict](#evict) is not a feasible way to manage residency. Eviction preserves the [virtual address range](#resident-objects). See [MakeResident](#make-resident).

#### Feature-level requirements

On feature level `12_2` devices, the two capabilities `MaxGPUVirtualAddressBitsPerResource` and `MaxGPUVirtualAddressBitsPerProcess` are guaranteed to be at least 40 for programs running in 64-bit processes (for example, x64-based processes are considered 64-bit processes). This idea pertains to process architecture which is not necessarily the same as CPU or operating system architecture.

There are no guarantees in particular regarding `MaxGPUVirtualAddressBitsPerResource` and `MaxGPUVirtualAddressBitsPerProcess` for 32-bit processes.

<a id="resource-dimensions"></a>

## Resource dimensions

```cpp
typedef enum D3D12_RESOURCE_DIMENSION
{
    D3D12_RESOURCE_DIMENSION_UNKNOWN = 0,
    D3D12_RESOURCE_DIMENSION_BUFFER = 1,
    D3D12_RESOURCE_DIMENSION_TEXTURE1D = 2,
    D3D12_RESOURCE_DIMENSION_TEXTURE2D = 3,
    D3D12_RESOURCE_DIMENSION_TEXTURE3D = 4,
} D3D12_RESOURCE_DIMENSION;
```

### Buffers

Buffers occupy a contiguous range of GPU virtual addresses. Exhaustion of GPU virtual address space, the [memory residency budget](#residency) (see [IDXGIAdapter3::QueryVideoMemoryInfo](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi1_4/nf-dxgi1_4-idxgiadapter3-queryvideomemoryinfo)), or system memory may occur.

### Texture1D

A Texture1D is a homogeneous array of 1D Textures. The array is homogeneous in the sense that each Texture has the same data format and dimensions (including mip levels). The entire array of Textures is created atomically. The physical memory for the entire resource need not be contiguous.

### Texture2D

A Texture2D is a homogeneous array of 2D Textures. The array is homogeneous in the sense that each Texture has the same data format and dimensions (including mip levels). The entire array of Textures is created atomically. The physical memory for the entire resource need not be contiguous.

### Texture3D

A Texture3D is a 3D grid data layout, supporting mipmaps, and is also known as a Volume Texture. The entire Resource is created atomically. The physical memory for the entire resource need not be contiguous.

<a id="subresources"></a>

## Subresources

If a resource contains a buffer, then it simply contains one subresource with an index of 0. A texture subresource is identified by mip, array and plane indices.

A 3D texture mip level contains all depth slices of that mip. The depth slices are not array slices and do not have separate subresource indices.

Mip level 0 is the most detailed level. Each subsequent level halves each spatial dimension, rounding down, with a minimum of one texel in each dimension. Array element counts do not shrink with mip level. The resource can contain fewer levels than the full chain.

### Mip slices

A mip slice includes one mipmap level for every texture in an array, as shown in the following image.

![subresource mip slices](https://learn.microsoft.com/en-us/windows/win32/direct3d12/images/subresource-mip-slice.png)

### Array slices

Given an array of textures, each texture with mipmaps, an array slice includes one texture and all of its mip levels, as shown in the following image.

![subresource array slices](https://learn.microsoft.com/en-us/windows/win32/direct3d12/images/subresource-array-slices.png)

### Plane slices

A format plane can represent one component or several components. For example, a planar RGB format could store red, green and blue in separate planes. More common examples include subsampled YCbCr and depth-stencil formats. Depth and stencil can occupy separate planes.

### Subresource indexing

```cpp
UINT D3D12CalcSubresource(
    UINT MipSlice, UINT ArraySlice, UINT PlaneSlice, UINT MipLevels, UINT ArraySize
    )
{ return MipSlice + ArraySlice * MipLevels + PlaneSlice * MipLevels * ArraySize; }
```

`MipSlice`, `ArraySlice`, and `PlaneSlice` are zero-based indices. `MipLevels` and `ArraySize` are the resource's mip level and array element counts. `ArraySize` is 1 for a 3D texture. Mip indices vary fastest, followed by array indices and then plane indices. This is a logical indexing order, not a portable byte offset formula for opaque texture storage.

<a id="storage-models"></a>

## Storage models

<a id="committed-resources"></a>

### Committed resources

Creating a committed resource allocates a GPU virtual address range and an implicit heap large enough to fit the whole resource, and commits the virtual address range to the physical memory encapsulated by the heap.

<a id="placed-resources"></a>

### Placed resources

Applications may create heaps separate from resources. Afterward, the application may locate multiple resources within a single heap. This can be done without creating tiled or reserved resources. Multiple resources may overlap.

Overlapping placement does not synchronize accesses or initialize texture metadata. See [aliasing and metadata initialization](synchronization.md#enhanced-aliasing) and [`CreatePlacedResource`](resources.md#create-placed-resource).

<a id="reserved-resources"></a>

### Reserved resources

On creation of a reserved resource, only a virtual address range is allocated and not mapped to any heap. Such resources can be mapped to a heap at a 64KB tile granularity with [`UpdateTileMappings`](#update-tile-mappings).

<a id="resource-heap-allocation"></a>

### Resource and heap allocation

[CreateHeap](#create-heap) allocates backing storage without creating a resource. To use that storage for rendering, the application binds a resource placed in the heap or a reserved resource with tiles mapped to the heap.

| Method | Creates resource | Creates heap |
| --- | --- | --- |
| `CreateHeap` | No | Yes |
| `CreatePlacedResource` | Yes | No |
| `CreateReservedResource` | Yes | No |
| `CreateCommittedResource` | Yes | Yes |

A heap can contain multiple placed resources, but each placed resource occupies a range in just one heap.

A reserved resource describes a region of VA — for example, a texture mip chain — while heaps describe regions of PA. Multiple heaps can back different regions of the same reserved resource, and any region of the reserved resource may be unmapped (i.e. not backed by any heap) at any given time. This many-to-many relationship between resources (VA) and heaps (PA) is the basis for fine-grained, runtime memory management.

<a id="generic-resource-model"></a>
<a id="core-resource-model"></a>
<a id="accelerator-resource-support"></a>

### Accelerator resource support

The following requirements depend on the device's maximum supported feature level. For both profiles, resource creation is subject to reported format and dimension support.

| Resource creation | [GENERIC](devices-and-capabilities.md#generic-feature-level) | [CORE](devices-and-capabilities.md#compute-only-feature-level) |
| --- | --- | --- |
| Buffers | Supported | Supported |
| Texture2D | Supported for advertised workloads, including video | Supported for advertised workloads, including video |
| [Placed resources](#placed-resources) | Optional. Query [`D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO`](devices-and-capabilities.md#d3d12_feature_data_placed_resource_support_info) for the format, dimension and destination heap properties. | Required for valid combinations of supported formats, dimensions and heap properties |
| [Reserved resources](#reserved-resources) | Optional, up to [tiled resources Tier 1](#tiled-tiers) | Optional for buffers only, up to Tier 1 |
| [Explicit heaps](#create-heap) | Optional if neither placed nor reserved resources are supported | Required |

<a id="resource-heap-ownership"></a>

### Ownership, destruction and reuse

Before freeing any resource, such as a texture, applications must
make sure the GPU has [completed referencing it](execution.md#lifetime).

A placed resource object holds a reference on the heap it is created on; but a reserved resource doesn't hold a reference for each mapping made to a heap.

Destroying a placed resource releases its reference to the heap. If the application retains the heap, it can reuse the storage for another resource.

Compression metadata is used by some hardware to provide performance benefits when accessing certain resources (e.g. fast clears). The amount of memory required is dependent on the hardware and implementation of specific optimizations.

For committed and placed resources, the required metadata size is known at creation. The implicit heap includes that space for a committed resource. For a placed resource, the application can query the [allocation size](#get-resource-allocation-info), including metadata, before choosing a placement.

A driver may allocate metadata for a reserved resource separately because no heap backs it at creation. The application can compare [memory usage](#residency) before and after creation to estimate the cost.

Creating a new heap (even if it does not contain a resource) can allocate VA. For example, creating a reserved resource of 32MiB and a heap of 32MiB can consume 64MiB of virtual address space.

<a id="resource-contracts"></a>
<a id="descriptions-creation-and-synchronization"></a>
<a id="resource-description"></a>

## D3D12_RESOURCE_DESC

```cpp
typedef struct D3D12_RESOURCE_DESC
{
    D3D12_RESOURCE_DIMENSION Dimension;
    UINT64 Alignment;
    UINT64 Width;
    UINT Height;
    UINT16 DepthOrArraySize;
    UINT16 MipLevels;
    DXGI_FORMAT Format;
    DXGI_SAMPLE_DESC SampleDesc;
    D3D12_TEXTURE_LAYOUT Layout;
    D3D12_RESOURCE_FLAGS Flags;
} D3D12_RESOURCE_DESC;
```

### `Dimension`

One member of [`D3D12_RESOURCE_DIMENSION`](resources.md#resource-dimensions), specifying the dimensions of the resource (for example, `D3D12_RESOURCE_DIMENSION_TEXTURE1D`), or whether it is a buffer (`D3D12_RESOURCE_DIMENSION_BUFFER`).

### `Alignment`

Specifies the [resource alignment](#resource-alignment) in bytes.

### `Width`

Specifies the buffer size in bytes or the texture width in texels. The value must be nonzero.

### `Height`

Specifies the height of the resource. The value must be nonzero.

### `DepthOrArraySize`

Specifies the depth of the resource, if it is 3D, or the array size if it is an array of 1D or 2D resources.

### `MipLevels`

Specifies the number of MIP levels.

### `Format`

Specifies one member of [`DXGI_FORMAT`](formats.md#dxgi-format).

### `SampleDesc`

Specifies a [`DXGI_SAMPLE_DESC`](https://learn.microsoft.com/en-us/windows/desktop/api/dxgicommon/ns-dxgicommon-dxgi_sample_desc) structure.

### `Layout`

Specifies one member of [`D3D12_TEXTURE_LAYOUT`](resources.md#texture-layout).

### `Flags`

Bitwise-OR'd flags, as [`D3D12_RESOURCE_FLAGS`](resources.md#resource-flags) enumeration constants.

<a id="resource-binding-declarations"></a>
<a id="buffer-description"></a>

### Buffer descriptions

*Height*, *DepthOrArraySize*, and *MipLevels* must be 1.

*Format* must be `DXGI_FORMAT_UNKNOWN`. A [typed buffer view](binding.md#buffer-view-kinds) specifies its own format.

*SampleDesc.Count* must be 1 and *Quality* must be 0.

*Layout* must be `D3D12_TEXTURE_LAYOUT_ROW_MAJOR`, as buffer memory layouts are understood by applications and row-major texture data is commonly marshaled through buffers.

For the *Flags* and initial state or layout required when creating a buffer to store raytracing acceleration structures, see [Acceleration structure storage and lifetime](acceleration-structures.md#storage-and-lifetime).

<a id="texture-description"></a>

### Texture descriptions

Textures are a multi-dimensional arrangement of texels in a contiguous range of GPU virtual addresses, heavily optimized to maximize bandwidth for rendering and sampling. Texture sizes are hard to predict and vary from adapter to adapter. Applications must use [ID3D12Device::GetResourceAllocationInfo](resources.md#allocation-info) to determine the allocation size.
TEXTURE1D, TEXTURE2D, and TEXTURE3D are not supported orthogonally on every format. See the use of `D3D12_FORMAT_SUPPORT1_TEXTURE1D`, `D3D12_FORMAT_SUPPORT1_TEXTURE2D`, and `D3D12_FORMAT_SUPPORT1_TEXTURE3D` in [`D3D12_FORMAT_SUPPORT1`](formats.md#d3d12-format-support1).

*Width*, *Height*, and *DepthOrArraySize* must be between 1 and the maximum dimension supported for the particular feature level and texture dimension. However, exhaustion of GPU virtual address space, memory residency budget (see [IDXGIAdapter3::QueryVideoMemoryInfo](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi1_4/nf-dxgi1_4-idxgiadapter3-queryvideomemoryinfo)), and/or system memory may easily occur first. For compressed formats, these dimensions are logical texel dimensions rather than compressed block counts. The limits for each texture dimension are:

- For TEXTURE1D:
    - *Width* must be less than or equal to `D3D12_REQ_TEXTURE1D_U_DIMENSION`.
    - *Height* must be 1.
    - *DepthOrArraySize* is interpreted as array size and must be less than or equal to `D3D12_REQ_TEXTURE1D_ARRAY_AXIS_DIMENSION`.
- For TEXTURE2D:
    - *Width* and *Height* must be less than or equal to `D3D12_REQ_TEXTURE2D_U_OR_V_DIMENSION`.
    - *DepthOrArraySize* is interpreted as array size and must be less than or equal to `D3D12_REQ_TEXTURE2D_ARRAY_AXIS_DIMENSION`.
- For TEXTURE3D:
    - *Width* and *Height* and *DepthOrArraySize* must be less than or equal to `D3D12_REQ_TEXTURE3D_U_V_OR_W_DIMENSION`.
    - *DepthOrArraySize* is interpreted as depth.

### Texture dimension limits

The following texture-dimension limits are fixed across all graphics feature levels. Cube-map faces use the Texture2D limit: at most 16384 texels in each dimension. The maximum 3D texture extent is 2048 texels per dimension.

```cpp
const UINT D3D12_REQ_TEXTURE1D_ARRAY_AXIS_DIMENSION = 2048;
const UINT D3D12_REQ_TEXTURE1D_U_DIMENSION = 16384;
const UINT D3D12_REQ_TEXTURE2D_ARRAY_AXIS_DIMENSION = 2048;
const UINT D3D12_REQ_TEXTURE2D_U_OR_V_DIMENSION = 16384;
const UINT D3D12_REQ_TEXTURE3D_U_V_OR_W_DIMENSION = 2048;
```

### Mip levels

*MipLevels* may be 0, or 1 to the maximum mip levels supported by the spatial dimensions (*Width*, *Height*, and, for 3D textures, *DepthOrArraySize*). When 0 is used, the API will automatically calculate the maximum mip levels supported and use that. But, some resource and heap properties preclude mip levels, so the app must specify the value as 1.
Refer to the `D3D12_FORMAT_SUPPORT1_MIP` field of [`D3D12_FORMAT_SUPPORT1`](formats.md#d3d12-format-support1) for per-format restrictions. MSAA resources, textures with `D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER`, and heaps with `D3D12_HEAP_FLAG_ALLOW_DISPLAY` all require *MipLevels* to be 1.

### Format and multisampling

*Format* must be a valid format supported at the feature level of the device.

A *SampleDesc.Count* greater than 1 and/or non-zero *Quality* are only supported for TEXTURE2D and when either `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET` or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` are set.
For these multisampled resources, the following are unsupported:

- `D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`,
- `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` with `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` or without [writable-MSAA texture support](#writable-msaa),
- `D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS`,
- `D3D12_HEAP_FLAG_ALLOW_DISPLAY`

See [multisample count and quality support](formats.md#d3d12-feature-data-multisample-quality-levels).

<a id="extended-description"></a>

## D3D12_RESOURCE_DESC1

```cpp
typedef struct D3D12_MIP_REGION
{
    UINT Width;
    UINT Height;
    UINT Depth;
} D3D12_MIP_REGION;
```

```cpp
typedef struct D3D12_RESOURCE_DESC1
{
    D3D12_RESOURCE_DIMENSION Dimension;
    UINT64 Alignment;
    UINT64 Width;
    UINT Height;
    UINT16 DepthOrArraySize;
    UINT16 MipLevels;
    DXGI_FORMAT Format;
    DXGI_SAMPLE_DESC SampleDesc;
    D3D12_TEXTURE_LAYOUT Layout;
    D3D12_RESOURCE_FLAGS Flags;
    D3D12_MIP_REGION SamplerFeedbackMipRegion;
} D3D12_RESOURCE_DESC1;
```

`D3D12_RESOURCE_DESC1` retains the fields and constraints of [`D3D12_RESOURCE_DESC`](#resource-description) and adds `SamplerFeedbackMipRegion`. The `Width`, `Height`, and `Depth` of `D3D12_MIP_REGION` describe the sampler feedback mip region, not the resource's dimensions.

<a id="sampler-feedback-resources"></a>

### Sampler feedback map creation

[Sampler feedback](common-shader-internals.md#sampler-feedback) writes record the texture footprint that a sampling operation would use, rather than returning filtered color. The application [pairs the feedback map with the sampled texture](binding.md#create-sampler-feedback-uav).

The [sampler feedback format](formats.md#sampler-feedback-formats) is `DXGI_FORMAT_SAMPLER_FEEDBACK_MIN_MIP_OPAQUE` or `DXGI_FORMAT_SAMPLER_FEEDBACK_MIP_REGION_USED_OPAQUE`.

Each texel of a feedback map corresponds to a **mip region** of the paired texture.

Each of the Width and Height fields of a 2D sampler feedback mip region is
* a power-of-two number
* greater than or equal to 4
* less than or equal to half of the dimension of the most detailed mip of the paired texture.

For 2D sampler feedback resources, applications always set `Depth` to 0, or equivalently to 1 when sampler feedback is used.

For a non-feedback texture, `SamplerFeedbackMipRegion` is zero. Creating opaque sampler feedback maps requires `D3D12_FEATURE_DATA_D3D12_OPTIONS7::SamplerFeedbackTier` other than `D3D12_SAMPLER_FEEDBACK_TIER_NOT_SUPPORTED`.

Feedback maps can be committed or placed resources.

Feedback maps cannot themselves be tiled (reserved) resources.

Their dimension is `D3D12_RESOURCE_DIMENSION_TEXTURE2D`.

Their width and height come from the paired resource.

They have a mip count which matches the resource with which they are paired.

They have an array size which matches the resource with which they are paired. Feedback maps for paired texture arrays are supported.

They are single-sampled; that is to say, they have sample count 1. They have sample quality 0.

Their layout is `D3D12_TEXTURE_LAYOUT_UNKNOWN`. The hardware implementation decides their layout.

They are created with the flag `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS`.

They may also use `D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS`; their [legacy resource states and promotion/decay](synchronization.md#sampler-feedback-states) follow the ordinary rules.

If the implementation's interpretation of a cleared feedback map is equivalent to all-zero allocations for the resource, and the resource has not been created with the D3D12_HEAP_FLAG_CREATE_NOT_ZEROED flag, then it can be said that "committed feedback maps are created cleared".

Placed feedback maps have undefined contents upon creation.

See [feedback map interpretation and updating](common-shader-internals.md#feedback-map-interpretation) and [copy, clear and transcoding](resource-operations.md#feedback-transcoding).

<a id="resource-desc2"></a>

## D3D12_RESOURCE_DESC2

```cpp
typedef struct D3D12_RESOURCE_DESC2
{
    D3D12_RESOURCE_DIMENSION Dimension;
    UINT64 Alignment;
    UINT64 Width;
    UINT Height;
    UINT16 DepthOrArraySize;
    UINT16 MipLevels;
    DXGI_FORMAT Format;
    DXGI_SAMPLE_DESC SampleDesc;
    D3D12_TEXTURE_LAYOUT Layout;
    D3D12_RESOURCE_FLAGS Flags;
    D3D12_MIP_REGION SamplerFeedbackMipRegion;
    GUID LayoutGuid;
} D3D12_RESOURCE_DESC2;
```

The members through `SamplerFeedbackMipRegion` follow [`D3D12_RESOURCE_DESC1`](#extended-description). When `Layout` is [`D3D12_TEXTURE_LAYOUT_GUID`](#texture-layout-guid), `LayoutGuid` identifies the storage layout. For other layouts, `LayoutGuid` should be `D3D12_GUID_TEXTURE_LAYOUT_NULL` (all zeros).

<a id="resource-flags"></a>

## Resource usage flags

<a id="d3d12-resource-flags"></a>

```cpp
typedef enum D3D12_RESOURCE_FLAGS
{
    D3D12_RESOURCE_FLAG_NONE = 0x0,
    D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET = 0x1,
    D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL = 0x2,
    D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS = 0x4,
    D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE = 0x8,
    D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER = 0x10,
    D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS = 0x20,
    D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY = 0x40,
    D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY = 0x80,
    D3D12_RESOURCE_FLAG_RAYTRACING_ACCELERATION_STRUCTURE = 0x100,
    D3D12_RESOURCE_FLAG_VIDEO_PROCESS_3DLUT_ONLY = 0x200,
    D3D12_RESOURCE_FLAG_VIDEO_PROCESS_1DLUT_ONLY = 0x800,
    D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT = 0x400,

} D3D12_RESOURCE_FLAGS;
```

### D3D12_RESOURCE_FLAG_NONE

No options are specified.

### D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET

Allows a render target view to be created for the resource; and also enables the resource to transition into the state of [`D3D12_RESOURCE_STATE_RENDER_TARGET`](synchronization.md#d3d12-resource-states). Some adapter architectures allocate extra memory for textures with this flag to reduce the effective bandwidth during common rendering. This characteristic may not be beneficial for textures that are never rendered to, nor is it available for textures compressed with BC formats. Your application should avoid setting this flag when rendering will never occur.

The following restrictions and interactions apply:
- Either the texture format must support render target capabilities at the current feature level. Or, when the format is a typeless format, a format within the same typeless group must support render target capabilities at the current feature level.
- Can't be set in conjunction with textures that have [`D3D12_TEXTURE_LAYOUT_ROW_MAJOR`](resources.md#texture-layout) when [`D3D12_FEATURE_DATA_D3D12_OPTIONS::CrossAdapterRowMajorTextureSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) is `FALSE`, nor in conjunction with textures that have [`D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`](resources.md#texture-layout) when [`D3D12_FEATURE_DATA_D3D12_OPTIONS::StandardSwizzle64KBSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) is `FALSE`.
- Can't be used with 4KB alignment without `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`, nor usage with heaps that have [`D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES`](resources.md#heap-flags).

### D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL

Allows a depth stencil view to be created for the resource, as well as enables the resource to transition into the state of [`D3D12_RESOURCE_STATE_DEPTH_WRITE`](synchronization.md#d3d12-resource-states) and/or `D3D12_RESOURCE_STATE_DEPTH_READ`. Most adapter architectures allocate extra memory for textures with this flag to reduce the effective bandwidth, and maximize optimizations for early depth-test. Your application should avoid setting this flag when depth operations will never occur.

The following restrictions and interactions apply:
- The texture format or, for a typeless texture, a format in its typeless group must support depth stencil views at the current feature level. Alternatively, an [explicit castable format list](formats.md#cast-lists) can supply a format that supports depth stencil views.
- Can't be used with [`D3D12_RESOURCE_DIMENSION_BUFFER`](resources.md#resource-dimensions), 4KB alignment without `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`, `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS`, [`D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`](resources.md#texture-layout), `D3D12_TEXTURE_LAYOUT_ROW_MAJOR`, nor used with heaps that have [`D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES`](resources.md#heap-flags) or `D3D12_HEAP_FLAG_ALLOW_DISPLAY`.
- Precludes usage of [WriteToSubresource](#resource-write-to-subresource) and [ReadFromSubresource](#resource-read-from-subresource).
- See the [CopyTextureRegion depth/stencil requirements](resource-operations.md#copytextureregion) for region copies, including the capability-qualified exceptions to baseline whole-subresource copying, and the [full/partial depth pattern consistency rules](rasterization.md#sample-copy-depthstencil-full-subresource).

<a id="depth-uav-resources"></a>

#### Unordered access to depth/stencil textures

The application may combine `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` and `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` only if [`UAVOfDepthStencilSupported`](formats.md#depth-uav-support) is `TRUE` and `SampleDesc.Count` is 1. The combination is invalid for `DXGI_FORMAT_D24_UNORM_S8_UINT` and its typeless parent `DXGI_FORMAT_R24G8_TYPELESS`.

For example, subject to the [format casting rules](formats.md#casting), a 1D or 2D texture can have a `DXGI_FORMAT_D16_UNORM` DSV and a `DXGI_FORMAT_R16_UNORM` [UAV](binding.md#texture-uav), or a `DXGI_FORMAT_D32_FLOAT` DSV and a `DXGI_FORMAT_R32_FLOAT` UAV.

For `DXGI_FORMAT_D32_FLOAT_S8X24_UINT` and `DXGI_FORMAT_R32G8X24_TYPELESS`, see [D32S8 UAV formats and planes](formats.md#d32s8-uavs).

### D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS

Allows an unordered access view to be created for the resource, as well as enables the resource to transition into the state of [`D3D12_RESOURCE_STATE_UNORDERED_ACCESS`](synchronization.md#d3d12-resource-states). Some adapter architectures must resort to less efficient texture layouts in order to provide this functionality. If a texture is rarely used for unordered access, then it might be worth having two textures around and copying between them. One texture would have this flag, while the other wouldn't. Your application should avoid setting this flag when unordered access operations will never occur.

The following restrictions and interactions apply:
- For a texture with `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`, apply the [depth/stencil UAV requirements](#depth-uav-resources). Otherwise, the texture format or, for a typeless texture, a format in its typeless group must support unordered access at the current feature level.
- Can't be set in conjunction with textures that have [`D3D12_TEXTURE_LAYOUT_ROW_MAJOR`](resources.md#texture-layout) when [`D3D12_FEATURE_DATA_D3D12_OPTIONS::CrossAdapterRowMajorTextureSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) is `FALSE`, nor in conjunction with textures that have [`D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`](resources.md#texture-layout) when [`D3D12_FEATURE_DATA_D3D12_OPTIONS::StandardSwizzle64KBSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) is `FALSE`, nor when the feature level is less than 11_0.
- Use with MSAA textures requires [writable-MSAA texture support](#writable-msaa).

<a id="writable-msaa"></a>

#### Writable multisampled textures

When [`WriteableMSAATexturesSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options14) is true, multisampled render targets can be created with `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS`. Such resources also require `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`.

<a id="d3d12_resource_flag_deny_shader_resource"></a>

### D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE

Disallows a shader resource view from being created for the resource, as well as disables the resource from transitioning into the state of [`D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`](synchronization.md#d3d12-resource-states) or `D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE`. Some adapter architectures gain bandwidth capacity for depth stencil textures when shader resource views are precluded. If a texture is rarely used for shader resources, then it might be worth having two textures around and copying between them. One texture would have this flag, while the other wouldn't. Your application should set this flag when depth stencil textures will never be used from shader resource views.

Unless `Layout` is [`D3D12_TEXTURE_LAYOUT_GUID`](#texture-layout-guid), this flag requires `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`, `D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY` or `D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY`.

### D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER

Allows the resource to be used for cross-adapter data, as well as those features enabled by `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS`. Cross-adapter resources commonly preclude techniques that reduce effective texture bandwidth during usage, and some adapter architectures might require different caching behavior. Your application should avoid setting this flag when the resource data will never be used with another adapter.

The following restrictions and interactions apply:
- Must be used with [heaps](sharing-and-interoperability.md#cross-adapter-heaps) that have [`D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`](resources.md#heap-flags).
- Can't be used with heaps that have [`D3D12_HEAP_FLAG_ALLOW_DISPLAY`](resources.md#heap-flags).

### D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS

Allows a resource to be simultaneously accessed by multiple different queues, devices, or processes (for example, allows a resource to be used with [ResourceBarrier](synchronization.md#legacy-resource-barrier) transitions performed in more than one command list executing at the same time). Simultaneous access allows multiple readers and one writer, as long as the writer doesn't concurrently modify the texels that other readers are accessing. Some adapter architectures can't leverage techniques to reduce effective texture bandwidth during usage.

However, your application should avoid setting this flag when multiple readers are not required during frequent, non-overlapping writes to textures. Use of this flag can compromise resource fences to perform waits, and prevent any compression being used with a resource.

The following restrictions and interactions apply:
- Can't be used with [`D3D12_RESOURCE_DIMENSION_BUFFER`](resources.md#resource-dimensions); but buffers always have the properties represented by this flag.
- Can't be used with MSAA textures.
- Can't be used with `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`.

### D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY

Specifies that this resource may be used only as a decode reference frame. It may be written to or read only by the video decode operation.

[`D3D12_VIDEO_DECODE_TIER_1`](video-decode.md#d3d12-video-decode-tier) and [`D3D12_VIDEO_DECODE_TIER_2`](video-decode.md#d3d12-video-decode-tier) may report [`D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_REFERENCE_ONLY_ALLOCATIONS_REQUIRED`](video-decode.md#d3d12-video-decode-configuration-flags) in the [`D3D12_FEATURE_DATA_VIDEO_DECODE_SUPPORT`](video-decode.md#d3d12-feature-data-video-decode-support) structure configuration flag. If that happens, then your application must allocate reference frames with the `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY` resource flag.

[`D3D12_VIDEO_DECODE_TIER_3`](video-decode.md#d3d12-video-decode-tier) must not set the [`D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_REFERENCE_ONLY_ALLOCATIONS_REQUIRED`](video-decode.md#d3d12-video-decode-configuration-flags) configuration flag, and must not require the use of this resource flag.

See [video decode capabilities and reference resources](video-decode.md#decode-capabilities) and [reference-only copy restrictions](resource-operations.md#reference-only-copy-restrictions).

### D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY

Specifies that this resource may be used only as an encode reference frame. It may be written to or read only by the video encode operation.

Encoding's [readable reconstructed-picture contract](video-encoding-controls.md#control-readable-reconstruction) permits ordinary reconstructed/DPB textures when the supported encoding tuple reports readable-layout support. The reference-only path is also supported. See [full/downscaled DPB allocations](video-encoding-controls.md#family-lowerresolution-2pass).

### D3D12_RESOURCE_FLAG_RAYTRACING_ACCELERATION_STRUCTURE

Requires the DirectX Agility SDK 1.608.0 or later. Indicates that a buffer is to be used as a raytracing acceleration structure. When using D3D12 Enhanced Barriers, this flag serves as a replacement for `D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE`, since buffers have no layout in the enhanced barrier model. Requires `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` to be set.

<a id="video-process-3dlut-only"></a>

### D3D12_RESOURCE_FLAG_VIDEO_PROCESS_3DLUT_ONLY

The application must set this flag for the [3D lookup table](video-processing.md#d3d12-video-process-transform-lut) used by `ProcessFrames2`. The resource must be a Texture3D with equal `Width`, `Height` and `DepthOrArraySize`. Each edge must be 17, 33, 45 or 65 texels. Resource creation returns `E_INVALIDARG` for any other dimension or size.

A transition after writing the cube can incur a conversion cost. When possible, generate or load the cube ahead of use. See [lookup table allocation and layout](#video-lut-driver).

<a id="video-process-1dlut-only"></a>

### D3D12_RESOURCE_FLAG_VIDEO_PROCESS_1DLUT_ONLY

The application must set this flag for the [1D lookup table](video-processing.md#d3d12-video-process-transform-lut) supplied in `p1DLUTtransform`. Resource creation returns `E_INVALIDARG` unless the resource is a Texture1D. The [LUT support query](video-processing.md#d3d12-video-process-lut-support) reports the required table width.

When possible, generate or load the table ahead of use because a transition after a write can incur a [layout conversion cost](#video-lut-driver).

### D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT

`D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT` selects the [tight alignment allocation contract](resources.md#tight-alignment). The device must report support before the flag can be used.

<a id="texture-layout"></a>

## Texture storage layouts

<a id="d3d12-texture-layout"></a>

```cpp
typedef enum D3D12_TEXTURE_LAYOUT
{
    D3D12_TEXTURE_LAYOUT_UNKNOWN = 0,
    D3D12_TEXTURE_LAYOUT_ROW_MAJOR = 1, // Must be used with buffers.  Can be used with cross-adapter shared textures.
    D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE = 2,
    D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE = 3,
    D3D12_TEXTURE_LAYOUT_GUID = 4,
} D3D12_TEXTURE_LAYOUT;
```

A resource's storage layout is distinct from its current [legacy state](synchronization.md#legacy-states) or [enhanced barrier layout](synchronization.md#layout-transitions).

### D3D12_TEXTURE_LAYOUT_UNKNOWN

Indicates that the layout is unknown, and is likely adapter-dependent.

During creation, the driver chooses the most efficient layout based on other resource properties, especially resource size and flags.

Prefer this choice unless certain functionality is required from another texture layout.

Zero-copy texture upload optimizations exist for UMA architectures; see [ID3D12Resource::WriteToSubresource](#resource-write-to-subresource).

### D3D12_TEXTURE_LAYOUT_ROW_MAJOR

Indicates that data for the texture is stored in row-major order (sometimes called "pitch-linear order").

This texture layout locates consecutive texels of a row contiguously in memory, before the texels of the next row.

Similarly, consecutive texels of a particular depth or array slice are contiguous in memory before the texels of the next depth or array slice.

Padding may exist between rows and between depth or array slices to align collections of data.

A stride is the distance in memory between rows, depth, or array slices; and it includes any padding.

This texture layout enables sharing of the texture data between multiple adapters, when other layouts aren't available.

Many restrictions apply, because this layout is generally not efficient for extensive usage:
- The locality of nearby texels is not rotationally invariant.
- Only the following texture properties are supported:
    - [D3D12_RESOURCE_DIMENSION_TEXTURE2D](resources.md#resource-dimensions).
    - A single mip level.
    - A single array slice.
    - 64KB alignment.
    - Non-MSAA.
    - No [`D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`](resources.md#resource-flags).
    - The format cannot be a YUV format.
- The texture must be created on a heap with [`D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`](resources.md#heap-flags).

Buffers are created with [`D3D12_TEXTURE_LAYOUT_ROW_MAJOR`](resources.md#texture-layout), because row-major texture data can be located in them without creating a texture object.

This is commonly used for uploading or reading back texture data, especially for discrete/NUMA adapters.

However, `D3D12_TEXTURE_LAYOUT_ROW_MAJOR` can also be used when marshaling texture data between GPUs or adapters.

### D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE

Indicates that the layout within 64KB tiles and tail mip packing is up to the driver.

There is no standard swizzle pattern.

This texture layout is arranged into contiguous 64KB regions, also known as tiles, containing near equilateral amount of consecutive number of texels along each dimension.

Tiles are arranged in row-major order.

While there is no padding between tiles, there are typically unused texels within the last tile in each dimension.

The layout of texels within the tile is undefined.

Each subresource immediately follows where the previous subresource ends, and the subresource order follows the same sequence as subresource ordinals.

However, tail mip packing is adapter-specific.

For more details, see tiled resource tier and [ID3D12Device::GetResourceTiling](#get-resource-tiling).

This texture layout enables partially resident or sparse texture scenarios when used together with virtual memory page mapping functionality.

This texture layout must be used together with [ID3D12Device::CreateReservedResource](#create-reserved-resource) to enable the usage of [ID3D12CommandQueue::UpdateTileMappings](#update-tile-mappings).

Some restrictions apply to textures with this layout:
- The adapter must support [`D3D12_TILED_RESOURCES_TIER`](#d3d12-tiled-resources-tier) 1 or greater.
- 64KB alignment must be used.
- [`D3D12_RESOURCE_DIMENSION_TEXTURE1D`](resources.md#resource-dimensions) is not supported, nor are all formats.
- For `D3D12_RESOURCE_DIMENSION_TEXTURE3D`, see [Tier 3 and the read-only volume exception](#tiled-tiers).

### D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE

Indicates that a default texture uses the standardized swizzle pattern.

This texture layout is arranged the same way that `D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE` is, except that the layout of texels within the tile is defined. Tail mip packing is adapter-specific.

This texture layout enables optimizations when marshaling data between multiple adapters or between the CPU and GPU.

The amount of copying can be reduced when multiple components understand the texture memory layout.

This layout is generally more efficient for extensive usage than row-major layout, due to the rotationally invariant locality of neighboring texels.

This layout can typically only be used with adapters that support standard swizzle, but exceptions exist for cross-adapter shared heaps.

The restrictions for this layout are that the following aren't supported:
- [`D3D12_RESOURCE_DIMENSION_TEXTURE1D`](resources.md#resource-dimensions)
- Multi-sample anti-aliasing (MSAA)
- [`D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`](resources.md#resource-flags)
- Formats within the [`DXGI_FORMAT_R32G32B32_TYPELESS`](formats.md#dxgi-format) group

<a id="texture-layout-guid"></a>

### D3D12_TEXTURE_LAYOUT_GUID

To select a layout, [enumerate the GUIDs](#get-texture-layout-count) that meet the texture’s requirements or [check support](#guid-texture-support) for a known GUID. Set `LayoutGuid` in [`D3D12_RESOURCE_DESC2`](#resource-desc2) to the chosen GUID before querying allocation requirements or creating the texture.

D3D12 defines public layout GUIDs. Vendors define private GUIDs, which must differ from the public GUIDs. A private GUID can have different meanings across vendors. See [sharing GUID layouts across adapters](sharing-and-interoperability.md#cross-adapter-guid-layouts).

```cpp
DEFINE_GUID(D3D12_GUID_TEXTURE_LAYOUT_NULL, 0x00000000, 0x0000, 0x0000, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00);
DEFINE_GUID(D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_WITH_RENDER_AND_VPBLT_CAPABILITY, 0x451b3cc7, 0x91ce, 0x49fa, 0xba, 0x67, 0x0d, 0xca, 0x71, 0x9c, 0xcb, 0xb8);
```

#### D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_WITH_RENDER_AND_VPBLT_CAPABILITY

```cpp
const UINT D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_HEIGHT_ALIGNMENT = 4;
const UINT D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_PITCH_ALIGNMENT = 256;
const UINT D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_PLANE_ALIGNMENT = 4096;
```

This row-major layout requires a 2D texture with `MipLevels` and `DepthOrArraySize` both set to 1, a sample count of 1 and sample quality 0. `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` is prohibited. Without [tight alignment](#tight-alignment), specify 0 or 64 KiB for `Alignment`.

Unlike `D3D12_TEXTURE_LAYOUT_ROW_MAJOR`, this layout can support packed and planar YUV formats. Each plane’s height after subsampling must be a multiple of `D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_HEIGHT_ALIGNMENT` (4 rows). The implementation rounds each row pitch up to a multiple of `D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_PITCH_ALIGNMENT` (256 bytes). For planar formats, it rounds each plane’s size up to a multiple of `D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_PLANE_ALIGNMENT` (4096 bytes). The planes occupy one allocation, with the chroma plane immediately after the padded luma plane.

## GUID layout discovery

<a id="guid-texture-support"></a>

### D3D12_FEATURE_DATA_GUID_TEXTURE_LAYOUT

Use `D3D12_FEATURE_GUID_TEXTURE_LAYOUT` with [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).

```cpp
typedef enum D3D12_GUID_TEXTURE_LAYOUT_TIER
{
    D3D12_GUID_TEXTURE_LAYOUT_TIER_NOT_SUPPORTED = 0,
    D3D12_GUID_TEXTURE_LAYOUT_TIER_1 = 1,
} D3D12_GUID_TEXTURE_LAYOUT_TIER;
```

```cpp
typedef struct D3D12_FEATURE_DATA_GUID_TEXTURE_LAYOUT
{
    const D3D12_RESOURCE_DESC2* pDesc;
    D3D12_FORMAT_SUPPORT1 Support1;
    D3D12_FORMAT_SUPPORT2 Support2;
    D3D12_GUID_TEXTURE_LAYOUT_TIER GuidTextureLayoutTier;
    BOOL GuidSupported;
} D3D12_FEATURE_DATA_GUID_TEXTURE_LAYOUT;
```

#### Members

`pDesc`

Input. Points to the texture description and layout GUID to test. Pass null to query only the device tier.

`Support1`

Output. [Format support flags](formats.md#d3d12-format-support1) for the description. Valid only when `GuidSupported` is true.

The layout must report `D3D12_FORMAT_SUPPORT1_TEXTURE1D`, `D3D12_FORMAT_SUPPORT1_TEXTURE2D` or `D3D12_FORMAT_SUPPORT1_TEXTURE3D` for the corresponding texture dimension. Multiple mip levels require `D3D12_FORMAT_SUPPORT1_MIP`. Multisampling requires `D3D12_FORMAT_SUPPORT1_MULTISAMPLE_RENDERTARGET`.

The render target and depth-stencil flags require `D3D12_FORMAT_SUPPORT1_RENDER_TARGET` and `D3D12_FORMAT_SUPPORT1_DEPTH_STENCIL`, respectively.

`Support2`

Output. [Additional format support flags](formats.md#d3d12-format-support2) for the description. Valid only when `GuidSupported` is true.

`D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` requires at least one of `D3D12_FORMAT_SUPPORT2_UAV_TYPED_LOAD` and `D3D12_FORMAT_SUPPORT2_UAV_TYPED_STORE`. Check the bit for each operation the application needs. This query does not report `D3D12_FORMAT_SUPPORT1_TYPED_UNORDERED_ACCESS_VIEW` in `Support1`.

`GuidTextureLayoutTier`

Output. `D3D12_GUID_TEXTURE_LAYOUT_TIER_NOT_SUPPORTED` indicates no support. `D3D12_GUID_TEXTURE_LAYOUT_TIER_1` supports GUID selection. Support for each public or private GUID is reported separately.

`GuidSupported`

Output. True if the device supports the GUID for the specified texture. False if the tier is unsupported, `pDesc` is null or `LayoutGuid` is `D3D12_GUID_TEXTURE_LAYOUT_NULL`.

When `GuidSupported` is true, check `Support1` and `Support2` to determine which [uses of the texture](#guid-layout-creation) the layout supports.

<a id="texture-layout-filter"></a>

### D3D12_TEXTURE_LAYOUT_FILTER

```cpp
typedef enum D3D12_TEXTURE_LAYOUT_FILTER_FLAGS
{
    D3D12_TEXTURE_LAYOUT_FILTER_FLAG_NONE = 0x0,
} D3D12_TEXTURE_LAYOUT_FILTER_FLAGS;
```

```cpp
typedef struct D3D12_TEXTURE_LAYOUT_FILTER
{
    D3D12_RESOURCE_DESC2 Desc;
    D3D12_FORMAT_SUPPORT1 Support1;
    D3D12_FORMAT_SUPPORT2 Support2;
    D3D12_TEXTURE_LAYOUT_FILTER_FLAGS Flags;
} D3D12_TEXTURE_LAYOUT_FILTER;
```

#### Members

`Desc`

Describe the texture with `Layout` set to `D3D12_TEXTURE_LAYOUT_GUID`. `LayoutGuid` can be `D3D12_GUID_TEXTURE_LAYOUT_NULL` during enumeration.

`Support1`

Required [format capabilities](formats.md#d3d12-format-support1). A matching layout must provide all capabilities requested in both masks.

`Support2`

Required [additional capabilities](formats.md#d3d12-format-support2).

`Flags`

Set to `D3D12_TEXTURE_LAYOUT_FILTER_FLAG_NONE`.

<a id="get-texture-layout-count"></a>

### ID3D12Device16::GetTextureLayoutCount

#### Declaration

```cpp
HRESULT GetTextureLayoutCount(
    const D3D12_TEXTURE_LAYOUT_FILTER* pFilter,
    UINT* pNumGuids);
```

#### Behavior

Counts the supported texture layouts that match the requested texture and capabilities.

#### Parameters

`pFilter`

Required input. The [filter](#texture-layout-filter) to apply.

`pNumGuids`

Required output. Receives the number of matching GUIDs.

#### Return values

The method returns `S_OK` on success. It returns `E_INVALIDARG` if `pFilter` or `pNumGuids` is null, the device lacks GUID layout support, or the filter describes a buffer or specifies a layout other than `D3D12_TEXTURE_LAYOUT_GUID`. The method propagates errors from validating `pFilter->Desc`.

<a id="get-texture-layouts"></a>

### ID3D12Device16::GetTextureLayouts

#### Declaration

```cpp
HRESULT GetTextureLayouts(
    const D3D12_TEXTURE_LAYOUT_FILTER* pFilter,
    UINT NumGuids,
    GUID* pGuids
);
```

#### Behavior

The driver must return matching GUIDs in descending order of performance preference. For the same filter and count on the same device, the driver must return the same list.

#### Parameters

`pFilter`

Required input. The [filter](#texture-layout-filter) to apply.

`NumGuids`

Input. Number of GUIDs to retrieve. Must not exceed the count returned by [GetTextureLayoutCount](#get-texture-layout-count) for the same filter.

`pGuids`

Required output. Receives `NumGuids` matching GUIDs.

#### Return values

The method returns `S_OK` on success.

The method returns `E_INVALIDARG` if `pFilter` or `pGuids` is null. With both pointers supplied, a zero count returns `S_OK` without writing any GUIDs. For a nonzero count, the method propagates errors from `GetTextureLayoutCount` and returns `E_INVALIDARG` if `NumGuids` exceeds the matching count.

<a id="row-major-texture-layout-info"></a>

### D3D12_ROW_MAJOR_TEXTURE_LAYOUT_INFO

```cpp
typedef struct D3D12_ROW_MAJOR_TEXTURE_LAYOUT_INFO
{
    UINT64 Offset;
    UINT RowPitch;
    UINT HeightInRows;
    UINT64 SizeInBytes;
} D3D12_ROW_MAJOR_TEXTURE_LAYOUT_INFO;
```

#### Members

`Offset`

Byte offset of the subresource from the start of the texture.

`RowPitch`

Physical row pitch in bytes, including padding.

`HeightInRows`

Physical height in rows.

`SizeInBytes`

Storage occupied by the subresource in bytes, including padding.

<a id="get-row-major-texture-layout-info"></a>

### ID3D12Device16::GetRowMajorTextureLayoutInfo

#### Declaration

```cpp
HRESULT GetRowMajorTextureLayoutInfo(
    const D3D12_RESOURCE_DESC2* pResourceDesc,
    UINT FirstSubresource,
    UINT NumSubresources,
    D3D12_ROW_MAJOR_TEXTURE_LAYOUT_INFO* pLayoutInfo);
```

#### Behavior

Reports the texture’s physical row pitches and subresource offsets, not [copy buffer footprints](#copyable-footprints).

#### Parameters

`pResourceDesc`

Required input. Describes a texture with `Layout` set to `D3D12_TEXTURE_LAYOUT_GUID` and a supported row-major `LayoutGuid`.

`FirstSubresource`

Must be zero.

`NumSubresources`

Must be 1, or 2 for a two-plane format.

`pLayoutInfo`

Output. Supply storage for `NumSubresources` [layout records](#row-major-texture-layout-info) in subresource order.

#### Return values

For the public row-major GUID, the method returns `S_OK` on success. The method returns `E_INVALIDARG` for a null pointer, a buffer, a different `Layout`, a null layout GUID, a nonzero `FirstSubresource` or a count outside the range 1 through 2. It propagates texture description validation errors. For other GUIDs, the method returns `E_INVALIDARG` if the driver lacks the row-major layout query and otherwise returns the driver’s result.

<a id="optimized-clear-value"></a>

## Optimized clear value

An optimized clear value describes an optimization for subsequent clear commands. It is not a command to clear the resource during creation, and it does not replace required initialization of aliased texture metadata.

<a id="d3d12-depth-stencil-value"></a>

```cpp
typedef struct D3D12_DEPTH_STENCIL_VALUE
{
    FLOAT Depth;
    UINT8 Stencil;
} D3D12_DEPTH_STENCIL_VALUE;
```

```cpp
typedef struct D3D12_CLEAR_VALUE
{
    DXGI_FORMAT Format;
    union
    {
        FLOAT Color[4];
        D3D12_DEPTH_STENCIL_VALUE DepthStencil;
    };
} D3D12_CLEAR_VALUE;
```

### `Format`

Specifies one member of the [`DXGI_FORMAT`](formats.md#dxgi-format) enum.

The format of the commonly cleared color follows the same validation rules as a view/descriptor creation. In general, the format of the clear color can be any format in the same typeless group that the resource format belongs to.

This *Format* must match the format of the view used during the clear operation. It indicates whether the *Color* or the *DepthStencil* member is valid and how to convert the values for usage with the resource.

### `Color[4]`

Specifies a 4-entry array of float values, determining the RGBA value. The order of RGBA matches the order used with [ClearRenderTargetView](resource-operations.md#clearrendertargetview).

### `DepthStencil`

Specifies one member of [`D3D12_DEPTH_STENCIL_VALUE`](#d3d12-depth-stencil-value). These values match the semantics of *Depth* and *Stencil* in [ClearDepthStencilView](resource-operations.md#cleardepthstencilview).

### Creation requirements

`pOptimizedClearValue` must be null for buffers and for textures without either `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET` or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`. For a non-null value, `Format` must be a fully typed, compatible render target or depth-stencil view format, as appropriate for the resource. For a depth-stencil clear value, `DepthStencil.Depth` must lie in the inclusive range [0, 1].

*pOptimizedClearValue* specifies a value for which clear operations are most optimal. When the created resource is a texture with either the [`D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`](resources.md#resource-flags) or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` flags, you should choose the value with which the clear operation will most commonly be called. You can call the clear operation with other values, but those operations won't be as efficient as when the value matches the one passed in to resource creation.

<a id="heap-properties"></a>

## Heap properties

```cpp
typedef struct D3D12_HEAP_PROPERTIES
{
    D3D12_HEAP_TYPE Type;
    D3D12_CPU_PAGE_PROPERTY CPUPageProperty;
    D3D12_MEMORY_POOL MemoryPoolPreference;
    UINT CreationNodeMask;
    UINT VisibleNodeMask;
} D3D12_HEAP_PROPERTIES;
```

### `Type`

A [`D3D12_HEAP_TYPE`](resources.md#heap-types)-typed value that specifies the type of heap.

### `CPUPageProperty`

A [`D3D12_CPU_PAGE_PROPERTY`](resources.md#cpu-page-property)-typed value that specifies the CPU-page properties for the heap.

### `MemoryPoolPreference`

A [`D3D12_MEMORY_POOL`](resources.md#memory-pools)-typed value that specifies the memory pool for the heap.

### `CreationNodeMask`

For multi-adapter operation, this indicates the node where the resource should be created.

Exactly one bit of this UINT must be set. See [Multi-adapter systems](devices-and-capabilities.md#identity).

Passing zero is equivalent to passing one, in order to simplify the usage of single-GPU adapters.

### `VisibleNodeMask`

For multi-adapter operation, this indicates the set of nodes where the resource is visible.

*VisibleNodeMask* must have the same bit set that is set in *CreationNodeMask*. *VisibleNodeMask* can *also* have additional bits set for [cross-node resources](sharing-and-interoperability.md#cross-node-sharing-tier), but doing so can potentially reduce performance for resource accesses, so you should do so only when needed.

Passing zero is equivalent to passing one, in order to simplify the usage of single-GPU adapters.

### Heap type and property combinations

Valid combinations of struct member values:
- When **Type** is [`D3D12_HEAP_TYPE_CUSTOM`](resources.md#heap-types), **CPUPageProperty** and **MemoryPoolPreference** must not be `D3D12_CPU_PAGE_PROPERTY_UNKNOWN` and `D3D12_MEMORY_POOL_UNKNOWN`, respectively.
- When **Type** is not `D3D12_HEAP_TYPE_CUSTOM`, **CPUPageProperty** and **MemoryPoolPreference** must be `D3D12_CPU_PAGE_PROPERTY_UNKNOWN` and `D3D12_MEMORY_POOL_UNKNOWN`, respectively.

<a id="cpu-page-property"></a>

### CPU page properties

```cpp
typedef enum D3D12_CPU_PAGE_PROPERTY
{
    D3D12_CPU_PAGE_PROPERTY_UNKNOWN = 0,
    D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE = 1,
    D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE = 2,
    D3D12_CPU_PAGE_PROPERTY_WRITE_BACK = 3,
} D3D12_CPU_PAGE_PROPERTY;
```

#### D3D12_CPU_PAGE_PROPERTY_UNKNOWN

The CPU-page property is unknown.

#### D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE

The CPU cannot access the heap, therefore no page properties are available.

#### D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE

The CPU-page property is write-combined.

#### D3D12_CPU_PAGE_PROPERTY_WRITE_BACK

The CPU-page property is write-back.

<a id="memory-pools"></a>

### Memory pools

<a id="d3d12-memory-pool"></a>

```cpp
typedef enum D3D12_MEMORY_POOL
{
    D3D12_MEMORY_POOL_UNKNOWN = 0,
    D3D12_MEMORY_POOL_L0 = 1, // Maximum bandwidth for CPU
    D3D12_MEMORY_POOL_L1 = 2, // More bandwidth for GPU, less for CPU
} D3D12_MEMORY_POOL;
```

#### D3D12_MEMORY_POOL_UNKNOWN

The memory pool is unknown.

#### D3D12_MEMORY_POOL_L0

The memory pool is L0. L0 is the physical system memory pool. When the adapter is discrete/NUMA, this pool has greater bandwidth for the CPU and less bandwidth for the GPU. When the adapter is UMA, this pool is the only one which is valid.

#### D3D12_MEMORY_POOL_L1

The memory pool is L1. L1 is typically known as the physical video memory pool. L1 is only available when the adapter is discrete/NUMA, and has greater bandwidth for the GPU. When the adapter is UMA, this pool is not available.

<a id="heap-types"></a>

## Heap types

<a id="d3d12-heap-type"></a>

```cpp
typedef enum D3D12_HEAP_TYPE
{
    D3D12_HEAP_TYPE_DEFAULT   = 1,
    D3D12_HEAP_TYPE_UPLOAD    = 2,
    D3D12_HEAP_TYPE_READBACK  = 3,
    D3D12_HEAP_TYPE_CUSTOM    = 4,
    D3D12_HEAP_TYPE_GPU_UPLOAD = 5,
} D3D12_HEAP_TYPE;
```

Note that textures (unlike buffers) can't be heap type UPLOAD or READBACK.

### D3D12_HEAP_TYPE_DEFAULT

Specifies the default heap. This heap type experiences the most bandwidth for the GPU, but cannot provide CPU access. The GPU can read and write to the memory from this pool, and resource transition barriers may be changed. The majority of heaps and resources are expected to be located here, and are typically populated through resources in upload heaps.

### D3D12_HEAP_TYPE_UPLOAD

Specifies a heap used for uploading. This heap type has CPU access optimized for uploading to the GPU, but does not experience the maximum amount of bandwidth for the GPU. This heap type is best for CPU-write-once, GPU-read-once data; but GPU-read-once is stricter than necessary. GPU-read-once-or-from-cache is an acceptable use-case for the data; but such usages are hard to judge due to differing GPU cache designs and sizes.

With legacy resource state creation, resources in this heap must be created with [`D3D12_RESOURCE_STATE_GENERIC_READ`](synchronization.md#d3d12-resource-states) and cannot be changed away from this. The CPU address for such heaps is commonly not efficient for CPU reads.

The following are typical usages for \_UPLOAD heaps:
- Initializing resources in a \_DEFAULT heap with data from the CPU.
- Uploading dynamic data in a constant buffer that is read, repeatedly, by each vertex or pixel.

The following are likely not good usages for \_UPLOAD heaps:
- Re-initializing the contents of a resource every frame.
- Uploading constant data which is only used every other Draw call, where each Draw uses a non-trivial amount of other data.

### D3D12_HEAP_TYPE_READBACK

Specifies a heap used for reading back. This heap type has CPU access optimized for reading data back from the GPU, but does not experience the maximum amount of bandwidth for the GPU. This heap type is best for GPU-write-once, CPU-readable data. The CPU cache behavior is write-back, which is conducive for multiple sub-cache-line CPU reads.

With legacy resource state creation, resources in this heap must be created with [`D3D12_RESOURCE_STATE_COPY_DEST`](synchronization.md#d3d12-resource-states), and cannot be changed away from this.

### D3D12_HEAP_TYPE_CUSTOM

Specifies a custom heap. The application may specify the memory pool and CPU cache properties directly, which can be useful for UMA optimizations, multi-engine, multi-adapter, or other special cases. To do so, the application is expected to understand the adapter architecture to make the right choice. For more details, see [`D3D12_FEATURE_ARCHITECTURE`](devices-and-capabilities.md#d3d12_feature_data_architecture), [`D3D12_FEATURE_DATA_ARCHITECTURE`](devices-and-capabilities.md#d3d12_feature_data_architecture), and [GetCustomHeapProperties](#get-custom-heap-properties).

When `MemoryPoolPreference` is `D3D12_MEMORY_POOL_L1`, `CPUPageProperty` must be `D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE` or `D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE`. The latter requires [GPU upload heap support](#gpu-upload) and is unavailable on devices whose maximum feature level is `D3D_FEATURE_LEVEL_1_0_CORE` or `D3D_FEATURE_LEVEL_1_0_GENERIC`.

<a id="gpu-upload"></a>

### D3D12_HEAP_TYPE_GPU_UPLOAD

On discrete GPUs, Upload heaps have `D3D12_MEMORY_POOL_L0` as their memory pool while GPU upload heaps have `D3D12_MEMORY_POOL_L1` as their memory pool. And the page property for GPU upload heaps is the same as upload heaps, which is `D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE`. CPU reads of this memory are inefficient.

GPU upload heap creation requires `D3D12_FEATURE_DATA_D3D12_OPTIONS16::GPUUploadHeapSupported` to be true. Otherwise creation fails. The debug layer reports an error if the application tries to create a GPU upload heap without this support.

On discrete GPUs, use `DXGI_MEMORY_SEGMENT_GROUP_LOCAL` with `IDXGIAdapter3::QueryVideoMemoryInfo` to query the video memory budget for GPU upload heaps. If the application exceeds the budget, GPU upload heaps may fall back to system memory, which can reduce performance.

On a discrete GPU that supports GPU upload heaps, a custom heap with `D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE` and `D3D12_MEMORY_POOL_L1` is equivalent to a GPU upload heap.

[GetCustomHeapProperties](#get-custom-heap-properties) reports the equivalent custom heap properties for the adapter even when GPU upload heap creation is unsupported.

Since GPU upload heaps are CPU-accessible heaps, they do not support shared heap flags such as:
```c++
D3D12_HEAP_FLAG_SHARED
D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER
D3D12_HEAP_FLAG_ALLOW_DISPLAY
```

<a id="compute-only-heap-support"></a>

### Compute-only heap support

For a device whose maximum supported feature level is [`D3D_FEATURE_LEVEL_1_0_CORE`](devices-and-capabilities.md#compute-only-feature-level), a `FALSE` value of `D3D12_FEATURE_DATA_D3D12_OPTIONS19::ComputeOnlyCustomHeapSupported` prohibits all `D3D12_HEAP_TYPE_CUSTOM` creation, including implicit heaps for committed resources. A `FALSE` value of `D3D12_FEATURE_DATA_D3D12_OPTIONS20::ComputeOnlyWriteWatchSupported` prohibits all uses of `D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH` on that device class.

These restrictions use the device's maximum supported feature level, not the minimum requested when creating it. See [`D3D12_FEATURE_DATA_D3D12_OPTIONS19`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options19) and [`D3D12_FEATURE_DATA_D3D12_OPTIONS20`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options20).

<a id="get-custom-heap-properties"></a>

### ID3D12Device::GetCustomHeapProperties

#### Declaration

```cpp
D3D12_HEAP_PROPERTIES GetCustomHeapProperties(
    UINT nodeMask,
    D3D12_HEAP_TYPE heapType);
```

#### Behavior

Divulges the equivalent custom heap properties that are used for non-custom heap types, based on the adapter's architectural properties.

#### Parameters

`nodeMask`

Selects one API-visible node; zero selects node zero.

`heapType`

Must be a recognized non-custom type, not
`D3D12_HEAP_TYPE_CUSTOM`. The method derives properties from the selected
node's architecture.

#### Return values

For valid input, the returned `Type` is `D3D12_HEAP_TYPE_CUSTOM`.
Creation and visibility masks identify the selected node, including normalized
one-bit masks for input zero. The CPU-page property and memory pool are:

| Input heap type | Discrete / non-UMA | UMA, not cache-coherent | Cache-coherent UMA |
|---|---|---|---|
| `DEFAULT` | `NOT_AVAILABLE`, `L1` | `NOT_AVAILABLE`, `L0` | `NOT_AVAILABLE`, `L0` |
| `UPLOAD` | `WRITE_COMBINE`, `L0` | `WRITE_COMBINE`, `L0` | `WRITE_BACK`, `L0` |
| `READBACK` | `WRITE_BACK`, `L0` | `WRITE_BACK`, `L0` | `WRITE_BACK`, `L0` |
| `GPU_UPLOAD` | `WRITE_COMBINE`, `L1` | `WRITE_COMBINE`, `L0` | `WRITE_BACK`, `L0` |

The table uses the corresponding `D3D12_CPU_PAGE_PROPERTY_*` and
`D3D12_MEMORY_POOL_*` values. Reflecting GPU upload properties is separate
from the [capability to create GPU upload heaps](#gpu-upload).

Invalid node masks or heap types return an unusable property record rather
than an `HRESULT`. Its `Type` is not `D3D12_HEAP_TYPE_CUSTOM`. Such a result
must not be used as valid custom-heap properties. No valid values for its
other fields are established by the failed query.

<a id="heap-description"></a>

## Heap description

```cpp
typedef struct D3D12_HEAP_DESC
{
    UINT64 SizeInBytes;
    D3D12_HEAP_PROPERTIES Properties;
    UINT64 Alignment;
    D3D12_HEAP_FLAGS Flags;
} D3D12_HEAP_DESC;
```

### `SizeInBytes`

The size, in bytes, of the heap. To avoid wasting memory, applications should pass *SizeInBytes* values which are multiples of the effective *Alignment*; but non-aligned *SizeInBytes* is also supported, for convenience. To find out how large a heap must be to support textures with undefined layouts and adapter-specific sizes, call [ID3D12Device::GetResourceAllocationInfo](resources.md#allocation-info).

### `Properties`

A [`D3D12_HEAP_PROPERTIES`](resources.md#heap-properties) structure that describes the heap properties.

### `Alignment`

The alignment value for the heap. Valid values:

| Value | Description |
| --- | --- |
| 0 | An alias for 64KB. |
| `D3D12_DEFAULT_RESOURCE_PLACEMENT_ALIGNMENT` | Defined as 64KB. |
| `D3D12_DEFAULT_MSAA_RESOURCE_PLACEMENT_ALIGNMENT` | Defined as 4MB. This alignment is required when a resource's allocation alignment exceeds 64KB. Eligible small or tightly aligned MSAA resources do not by themselves require a 4MB-aligned heap. |

### `Flags`

A combination of [`D3D12_HEAP_FLAGS`](resources.md#heap-flags)-typed values that are combined by using a bitwise-OR operation. The resulting value identifies heap options. See [resource heap tiers](#resource-heap-tiers) for the category flags and the cross-adapter exception.

<a id="heap-flags"></a>

## Heap flags and resource categories

```cpp
typedef enum D3D12_HEAP_FLAGS
{
    D3D12_HEAP_FLAG_NONE = 0x0,
    D3D12_HEAP_FLAG_SHARED = 0x1,
    D3D12_HEAP_FLAG_DENY_BUFFERS = 0x4,
    D3D12_HEAP_FLAG_ALLOW_DISPLAY = 0x8,
    D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER = 0x20,
    D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES = 0x40,
    D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES = 0x80,
    D3D12_HEAP_FLAG_HARDWARE_PROTECTED = 0x100,
    D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH = 0x200,
    D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS = 0x400,
    D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT = 0x800,
    D3D12_HEAP_FLAG_CREATE_NOT_ZEROED = 0x1000,
    D3D12_HEAP_FLAG_TOOLS_USE_MANUAL_WRITE_TRACKING = 0x2000,

    // These are convenience aliases to manage resource heap tier restrictions. They cannot be bitwise OR'ed together cleanly.
    D3D12_HEAP_FLAG_ALLOW_ALL_BUFFERS_AND_TEXTURES = 0x0,
    D3D12_HEAP_FLAG_ALLOW_ONLY_BUFFERS = 0xC0,
    D3D12_HEAP_FLAG_ALLOW_ONLY_NON_RT_DS_TEXTURES = 0x44,
    D3D12_HEAP_FLAG_ALLOW_ONLY_RT_DS_TEXTURES = 0x84,


} D3D12_HEAP_FLAGS;
```

### D3D12_HEAP_FLAG_NONE

No options are specified.

### D3D12_HEAP_FLAG_SHARED

The heap is shared. Refer to [Shared Heaps](sharing-and-interoperability.md#shared-heaps).

### D3D12_HEAP_FLAG_DENY_BUFFERS

The heap isn't allowed to contain buffers.

### D3D12_HEAP_FLAG_ALLOW_DISPLAY

The heap is allowed to contain swap-chain surfaces.

#### Displayable heaps

Displayable heaps are most commonly created by the swapchain for presentation, to enable scanning out to a monitor.
Displayable heaps are specified with the `D3D12_HEAP_FLAG_ALLOW_DISPLAY` member of the `D3D12_HEAP_FLAGS` enum.

Applications may create displayable heaps outside of a swapchain; but cannot actually present with them. This flag is not supported by [CreateHeap](resources.md#create-heap) and can only be used with [CreateCommittedResource](resources.md#create-committed-resource) with `D3D12_HEAP_TYPE_DEFAULT`.

Additional restrictions to the [`D3D12_RESOURCE_DESC`](resources.md#resource-description) apply to the resource created with displayable heaps.

- The device must support the format for scanout. [`D3D12_FORMAT_SUPPORT2_DISPLAYABLE`](formats.md#d3d12-format-support2) reports scanout support. [`D3D12_FORMAT_SUPPORT1_DISPLAY`](formats.md#d3d12-format-support1) reports swap chain support, which is possible without scanout.
- *Dimension* must be `D3D12_RESOURCE_DIMENSION_TEXTURE2D`.
- *Alignment* must be 0.
- *DepthOrArraySize* may be either 1 or 2.
- *MipLevels* must be 1.
- *SampleDesc* must have *Count* set to 1 and *Quality* set to 0.
- *Layout* must be `D3D12_TEXTURE_LAYOUT_UNKNOWN`.
- `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` and `D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER` are invalid flags.

### D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER

The heap is allowed to share resources across adapters. Refer to [Shared Heaps](sharing-and-interoperability.md#cross-adapter-heaps). A protected session cannot be mixed with resources that are shared across adapters.

### D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES

The heap is not allowed to store Render Target (RT) and/or Depth-Stencil (DS) textures.

### D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES

The heap is not allowed to contain resources with `D3D12_RESOURCE_DIMENSION_TEXTURE1D`, `D3D12_RESOURCE_DIMENSION_TEXTURE2D`, or `D3D12_RESOURCE_DIMENSION_TEXTURE3D` unless either `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET` or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` are present. Refer to [`D3D12_RESOURCE_DIMENSION`](resources.md#resource-dimensions) and [`D3D12_RESOURCE_FLAGS`](resources.md#resource-flags).

### D3D12_HEAP_FLAG_HARDWARE_PROTECTED

Unsupported.

### D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH

The heap supports MEM\_WRITE\_WATCH functionality, which causes the system to track the pages that are written to in the committed memory region. This flag can't be combined with the `D3D12_HEAP_TYPE_DEFAULT` or `D3D12_CPU_PAGE_PROPERTY_UNKNOWN` flags. Applications are discouraged from using this flag themselves because it prevents tools from using this functionality.

### D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS

Ensures that atomic operations will be atomic on this heap's memory, according to components able to see the memory.

Creating a heap with this flag will fail under either of these conditions:

- The heap type is `D3D12_HEAP_TYPE_DEFAULT`, and the heap can be visible on multiple nodes, but the device does *not* support [`D3D12_CROSS_NODE_SHARING_TIER_3`](sharing-and-interoperability.md#cross-node-sharing-tier).
- The heap is CPU-visible, but the heap type is *not* `D3D12_HEAP_TYPE_CUSTOM`.

Note that heaps with this flag might be a limited resource on some systems.

### D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT

The heap is created in a non-resident state and must be made resident using [ID3D12Device::MakeResident](#make-resident) or [ID3D12Device3::EnqueueMakeResident](#enqueue-make-resident).

By default, the final step of heap creation is to make the heap resident, so this flag skips this step and allows the application to decide when to do so.

### D3D12_HEAP_FLAG_CREATE_NOT_ZEROED

Allows the OS to not zero the heap created. By default, committed resources and heaps are almost always zeroed upon creation. This flag allows this to be elided in some scenarios. However, it doesn't guarantee it. For example, memory coming from other processes still needs to be zeroed for data protection and process isolation. This can lower the overhead of creating the heap.

<a id="manual-write-tracking"></a>

### D3D12_HEAP_FLAG_TOOLS_USE_MANUAL_WRITE_TRACKING

D3D12 sets ManualWriteTrackingResourceSupported to false by default, and tools like Pix will override this value. If this value is false, using `D3D12_HEAP_FLAG_TOOLS_USE_MANUAL_WRITE_TRACKING` is treated as an error by D3D12.

If an ID3D12Heap* is created with the `D3D12_HEAP_FLAG_TOOLS_USE_MANUAL_WRITE_TRACKING` flag, the application is expected to use ID3D12ManualWriteTrackingResource to notify tools about any CPU resource writes that occur on any placed or committed resources in the heap. Nothing needs to be done for reserved/tiled resources, because D3D12 does not allow Map() to be used on reserved/tiled resources.

ID3D12ManualWriteTrackingResource can be used with any type of CPU writeable resource, not just GPU upload heaps.

[`ManualWriteTrackingResourceSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options17) is reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS17`. See [manual write notifications](diagnostics.md#manual-write-notifications) for interface acquisition and [TrackWrite](diagnostics.md#id3d12manualwritetrackingresource-trackwrite) for ranges and notification timing.

### D3D12_HEAP_FLAG_ALLOW_ALL_BUFFERS_AND_TEXTURES

The heap is allowed to store all types of buffers and/or textures. This is an alias; for more details, see [Aliases](#aliases).

### D3D12_HEAP_FLAG_ALLOW_ONLY_BUFFERS

The heap is only allowed to store buffers. This is an alias; for more details, see [Aliases](#aliases).

### D3D12_HEAP_FLAG_ALLOW_ONLY_NON_RT_DS_TEXTURES

The heap is only allowed to store non-RT, non-DS textures. This is an alias; for more details, see [Aliases](#aliases).

### D3D12_HEAP_FLAG_ALLOW_ONLY_RT_DS_TEXTURES

The heap is only allowed to store RT and/or DS textures. This is an alias; for more details, see [Aliases](#aliases).

<a id="resource-heap-tiers"></a>

### Resource heap tiers

On [resource heap tier 1](devices-and-capabilities.md#d3d12_feature_data_d3d12_options), applications must set two of the three category denial flags for an ordinary heap created with [CreateHeap](#create-heap). The runtime selects the category flags for implicit heaps created by [CreateCommittedResource](#create-committed-resource). On tier 2 or higher, applications may leave all three flags clear.

Heaps with `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER` must leave `D3D12_HEAP_FLAG_DENY_BUFFERS`, `D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES` and `D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES` clear. This category mask exception does not remove the [cross-adapter resource restrictions](sharing-and-interoperability.md#cross-adapter-heaps).

### Aliases

- `D3D12_HEAP_FLAG_ALLOW_ALL_BUFFERS_AND_TEXTURES` = 0
- `D3D12_HEAP_FLAG_ALLOW_ONLY_BUFFERS` = `D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES` | `D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES`
- `D3D12_HEAP_FLAG_ALLOW_ONLY_NON_RT_DS_TEXTURES` = `D3D12_HEAP_FLAG_DENY_BUFFERS` | `D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES`
- `D3D12_HEAP_FLAG_ALLOW_ONLY_RT_DS_TEXTURES` = `D3D12_HEAP_FLAG_DENY_BUFFERS` | `D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES`

<a id="resource-alignment"></a>

## Resource alignment

<a id="buffer-alignment"></a>

### Buffer alignment

Without `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, *Alignment* must be 64 KiB (`D3D12_DEFAULT_RESOURCE_PLACEMENT_ALIGNMENT`) or 0, which is effectively 64 KiB.

<a id="texture-alignment"></a>

### Texture alignment

Without `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, *Alignment* may be one of 0, 4 KiB, 64 KiB or 4 MiB. In this case, 0 selects 4 MiB for MSAA textures and 64 KiB for other textures. [Small resources](#small-resource-alignment) can use a smaller alignment.

<a id="small-resource-alignment"></a>

### Small resource alignment

A "Small resource" is defined as:
1. MUST have UNKNOWN layout.
1. A non-MSAA texture MUST NOT be RENDER_TARGET or DEPTH_STENCIL.
1. The estimated size of the most-detailed mip level MUST be a total of the larger alignment restriction or less.

The runtime uses an architecture-independent size estimate based on the way standard swizzle and [tiled resources](#standard-tile-shapes) are sized.
However, the tile sizes will be of the smaller alignment restriction for such calculations. Additional data associated with resources, which is typically associated with compression, will not be added into this size.
So for a non-MSAA texture, when this calculated size is <= 64 KiB, you can use the alignment of 4 KiB.
For an MSAA texture, when this calculated size is <= 4 MiB, you can use the alignment of 64 KiB.

For example, for a non-MSAA texture without render target or depth-stencil flags, the runtime assumes near-equilateral 4 KiB tiles. If the most detailed mip level requires at most 16 tiles, the application can use 4 KiB alignment. For a Texture2D array, this test depends on the width, height and format of the most detailed mip, not the array size or mip count.

<a id="tight-alignment"></a>

### Tight resource alignment

With `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, the driver can select a smaller resource alignment than the ordinary [buffer](#buffer-alignment) and [texture](#texture-alignment) alignment rules allow.

```cpp
typedef enum D3D12_TIGHT_ALIGNMENT_TIER
{
    D3D12_TIGHT_ALIGNMENT_TIER_NOT_SUPPORTED,
    D3D12_TIGHT_ALIGNMENT_TIER_1                // Tight alignment of buffers supported
} D3D12_TIGHT_ALIGNMENT_TIER;
```

#### D3D12_FEATURE_DATA_TIGHT_ALIGNMENT

Query: `D3D12_FEATURE_D3D12_TIGHT_ALIGNMENT` with [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_TIGHT_ALIGNMENT
{
    D3D12_TIGHT_ALIGNMENT_TIER SupportTier;
} D3D12_FEATURE_DATA_TIGHT_ALIGNMENT;
```

##### Members

`SupportTier`

[out] The reported tight-alignment support tier. `D3D12_TIGHT_ALIGNMENT_TIER_1` enables `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`.

#### Driver-selected alignment ranges

The placed and committed tables below describe tight driver-selected alignment ranges without an application-requested higher floor. [Nonzero alignment floors](#tight-input-floors) have separate input validation.

<a id="placed-resources-1"></a>

##### Tight alignment for placed resources

|       Type        | MIN | MAX                                                            |
|-------------------|-----|----------------------------------------------------------------|
|      Buffers      | 8B  | 256B                                                           |
|      Textures     | 8B  | 64KiB (4KiB when it meets the definition of a Small Resource)  |
|        MSAA       | 8B  | 4MiB (64KiB when it meets the definition of a Small Resource)  |

<a id="committed-resources-1"></a>

##### Tight alignment for committed resources

Committed resources can also benefit from having their minimum alignment reduced, specifically committed buffers.
There is some nuance here though due to the fact that a heap is implicitly created for each committed resource, and the Windows video memory manager's (VidMM's) minimum alignment and size granularity for managing memory is 4KiB.
Each committed resource creation call results in at least 1 allocation.
The minimum alignment for committed resources is 4KiB or larger.

|      Type        | MIN  | MAX                                                            |
|------------------|------|----------------------------------------------------------------|
|     Buffers      | 4KiB | 4KiB                                                           |
|     Textures     | 4KiB | 64KiB (4KiB when it meets the definition of a Small Resource)  |
|       MSAA       | 4KiB | 4MiB (64KiB when it meets the definition of a Small Resource)  |

#### Tight alignment restrictions

* Cases where `E_INVALIDARG` will be returned when `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT` is set:
  * Used with `D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE` or `D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE` resource layouts, as alignment must be 64KiB. **Note that this means that Reserved Resources are not supported**.
  * Used when `D3D12_FEATURE_D3D12_TIGHT_ALIGNMENT` is reported as `D3D12_TIGHT_ALIGNMENT_TIER_NOT_SUPPORTED`
  * The app-supplied `Alignment` is non-zero and not a power of two
  * The app-supplied `Alignment` exceeds the per-type spec maximum (see [maximum input floors](#tight-input-floors))

* Cases where a warning will be issued via debug layer when `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT` is set:
  * Used alongside `D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER`, as alignment MUST be 64 KiB, or 4MiB for MSAA

#### Nonzero alignment floors

When `USE_TIGHT_ALIGNMENT` is set and `Alignment` in the resource desc is non-zero, the runtime treats the value as a *target floor* rather than a hard requirement.
The runtime honors the app-supplied floor when it is a valid value (i.e. a power of two and within the per-type spec maximum) and clamps up to its own required minimum when the floor is too small.

When the runtime has to clamp up, a debug-layer INFO message `D3D12_MESSAGE_ID_CREATERESOURCE_ALIGNMENT_OVERRIDDEN` is emitted so the override is discoverable without the app having to compare `Alignment` against `GetDesc()` afterwards.

When a tight-alignment buffer will be used for a purpose that carries its own hardware alignment requirement, apps can pass that requirement as `Alignment` in the resource desc so the runtime clamps up front. A buffer that will be used for multiple purposes should use the maximum of all applicable floors.

Applications can reuse a description returned by `ID3D12Resource::GetDesc` for creation, allocation queries or copyable footprints without resetting `Alignment` to zero if the description is otherwise compatible and the floor is valid for the destination operation.

<a id="tight-input-floors"></a>

##### Maximum input floors

For non-cross-adapter resources, a nonzero `Alignment` floor must be a power of two and must not exceed the following input limits. The texture limits also apply to [small resources](#small-resource-alignment).

| Resource class | Maximum input floor |
|---|---|
| Placed buffer | 256 B |
| Committed buffer | 4 KiB |
| Non-MSAA texture | 64 KiB |
| MSAA texture | 4 MiB |

<a id="allocation-info"></a>

## Allocation size and alignment

<a id="d3d12-resource-allocation-info"></a>

```cpp
typedef struct D3D12_RESOURCE_ALLOCATION_INFO
{
    UINT64 SizeInBytes;
    UINT64 Alignment;
} D3D12_RESOURCE_ALLOCATION_INFO;
```

<a id="get-resource-allocation-info"></a>

### ID3D12Device::GetResourceAllocationInfo

#### Declaration

```cpp
D3D12_RESOURCE_ALLOCATION_INFO GetResourceAllocationInfo(
    UINT visibleMask,
    UINT numResourceDescs,
    const D3D12_RESOURCE_DESC* pResourceDescs);
```

#### Behavior

Gets the size and alignment of memory required for a collection of resources on this adapter.

#### Parameters

`visibleMask`

For single-GPU operation, set this to zero. If there are multiple GPU nodes, then set bits to identify the nodes (the device's physical adapters). Each bit in the mask corresponds to a single node. Also see [Multi-adapter systems](devices-and-capabilities.md#identity).

`numResourceDescs`

The number of resource descriptors in the *pResourceDescs* array.

`pResourceDescs`

An array of `D3D12_RESOURCE_DESC` structures that describe the resources to get info about.

#### Return values

A [`D3D12_RESOURCE_ALLOCATION_INFO`](#d3d12-resource-allocation-info) structure that provides info about video memory allocated for the specified array of resources.

If an error occurs, then **`D3D12_RESOURCE_ALLOCATION_INFO::SizeInBytes`** equals `UINT64_MAX`.

#### Allocation rules

When you're using [CreatePlacedResource](resources.md#create-placed-resource), your application must use **GetResourceAllocationInfo** in order to understand the size and alignment characteristics of texture resources. The results of this method vary depending on the particular adapter, and must be treated as unique to this adapter and driver version.

Your application can't use the output of **GetResourceAllocationInfo** to understand packed mip properties of textures. To understand packed mip properties of textures, your application must use [GetResourceTiling](#get-resource-tiling).

Texture resource sizes significantly differ from the information returned by **GetResourceTiling**, because some adapter architectures allocate extra memory for textures to reduce the effective bandwidth during common rendering scenarios. This even includes textures that have constraints on their texture layouts, or have standardized texture layouts. That extra memory can't be sparsely mapped nor remapped by an application using [CreateReservedResource](#create-reserved-resource) and [UpdateTileMappings](#update-tile-mappings), so it isn't reported by **GetResourceTiling**.

Your application can forgo using **GetResourceAllocationInfo** for buffer resources ([`D3D12_RESOURCE_DIMENSION_BUFFER`](resources.md#resource-dimensions)) when not using [Tight Alignment](resources.md#tight-alignment). Buffers that are not tightly aligned have the same size on all adapters, which is merely the smallest multiple of 64KB that's greater or equal to [`D3D12_RESOURCE_DESC::Width`](resources.md#resource-description).

When multiple resource descriptions are passed in, the C++ algorithm for calculating a structure size and alignment are used. For example, a three-element array with two tiny 64KB-aligned resources and a tiny 4MB-aligned resource, reports differing sizes based on the order of the array. If the 4MB aligned resource is in the middle, then the resulting **SizeInBytes** is 12MB. Otherwise, the resulting **SizeInBytes** is 8MB. The **Alignment** returned would always be 4MB, because it's the superset of all alignments in the resource array.

<a id="allocation-info-variants"></a>

### Extended allocation information

```cpp
typedef struct D3D12_RESOURCE_ALLOCATION_INFO1
{
    UINT64 Offset;
    UINT64 Alignment;
    UINT64 SizeInBytes;
} D3D12_RESOURCE_ALLOCATION_INFO1;
```

The extended methods return the same aggregate result as the
[base allocation query](#get-resource-allocation-info), using its ordered
aggregate size/alignment rules. When supplied,
`pResourceAllocationInfo1` has `numResourceDescs` entries in input order. Each entry describes
that resource's aligned offset in the aggregate, required alignment and size.
The output is optional.

The returned aggregate uses `SizeInBytes == UINT64_MAX` to report an error.
Only a successful query establishes usable aggregate and per-resource results;
an error does not promise that every optional array element was cleared.

<a id="get-resource-allocation-info1"></a>

### ID3D12Device4::GetResourceAllocationInfo1

#### Declaration

```cpp
D3D12_RESOURCE_ALLOCATION_INFO GetResourceAllocationInfo1(
    UINT visibleMask,
    UINT numResourceDescs,
    const D3D12_RESOURCE_DESC* pResourceDescs,
    D3D12_RESOURCE_ALLOCATION_INFO1* pResourceAllocationInfo1);
```

#### Behavior

Gets rich info about the size and alignment of memory required for a collection of resources on this adapter.

#### Parameters

`visibleMask`

See `visibleMask` in [base query](#get-resource-allocation-info).

`numResourceDescs`

See `numResourceDescs` in [base query](#get-resource-allocation-info).

`pResourceDescs`

See `pResourceDescs` in [base query](#get-resource-allocation-info).

`pResourceAllocationInfo1`

Optional array that receives the [per-resource results](#allocation-info-variants).

#### Return values

See [extended allocation information](#allocation-info-variants).

<a id="get-resource-allocation-info2"></a>

### ID3D12Device8::GetResourceAllocationInfo2

#### Declaration

```cpp
D3D12_RESOURCE_ALLOCATION_INFO GetResourceAllocationInfo2(
    UINT visibleMask,
    UINT numResourceDescs,
    const D3D12_RESOURCE_DESC1* pResourceDescs,
    D3D12_RESOURCE_ALLOCATION_INFO1* pResourceAllocationInfo1);
```

#### Behavior

This method extends GetResourceAllocationInfo1 to accept
`D3D12_RESOURCE_DESC1` input descriptions, including their sampler feedback
mip region fields.

#### Parameters

`visibleMask`

See `visibleMask` in [base query](#get-resource-allocation-info).

`numResourceDescs`

See `numResourceDescs` in [base query](#get-resource-allocation-info).

`pResourceDescs`

Input array of `numResourceDescs` [`D3D12_RESOURCE_DESC1`](#extended-description) structures.

`pResourceAllocationInfo1`

Optional array that receives the [per-resource results](#allocation-info-variants).

#### Return values

See [extended allocation information](#allocation-info-variants).

<a id="get-resource-allocation-info3"></a>

### ID3D12Device12::GetResourceAllocationInfo3

#### Declaration

```cpp
D3D12_RESOURCE_ALLOCATION_INFO GetResourceAllocationInfo3(
    UINT visibleMask,
    UINT numResourceDescs,
    const D3D12_RESOURCE_DESC1* pResourceDescs,
    const UINT32* pNumCastableFormats,
    const DXGI_FORMAT *const *ppCastableFormats,
    D3D12_RESOURCE_ALLOCATION_INFO1* pResourceAllocationInfo1);
```

#### Behavior

This method extends GetResourceAllocationInfo2 with per-resource castable format
lists, so allocation reflection can account for the format list used for
resource creation.

#### Parameters

`visibleMask`

See `visibleMask` in [base query](#get-resource-allocation-info).

`numResourceDescs`

See `numResourceDescs` in [base query](#get-resource-allocation-info).

`pResourceDescs`

See `pResourceDescs` in [GetResourceAllocationInfo2](#get-resource-allocation-info2).

`pNumCastableFormats`

When supplied, has one count per resource description.

`ppCastableFormats`

When supplied, has one pointer to each resource's contiguous `DXGI_FORMAT` list. Each count and list must agree and satisfy the [resource format-casting contract](formats.md#cast-lists). Omitted lists use the ordinary no-explicit-list rules.

`pResourceAllocationInfo1`

Optional array that receives the [per-resource results](#allocation-info-variants).

#### Return values

See [extended allocation information](#allocation-info-variants).

<a id="get-resource-allocation-info4"></a>

### ID3D12Device16::GetResourceAllocationInfo4

#### Declaration

```cpp
D3D12_RESOURCE_ALLOCATION_INFO GetResourceAllocationInfo4(
    UINT visibleMask,
    UINT numResourceDescs,
    const D3D12_RESOURCE_DESC2* pResourceDescs,
    const UINT32* pNumCastableFormats,
    const DXGI_FORMAT* const* ppCastableFormats,
    D3D12_RESOURCE_ALLOCATION_INFO1* pResourceAllocationInfo1);
```

#### Behavior

Computes [allocation requirements](#allocation-info-variants) for resources described by `D3D12_RESOURCE_DESC2`, including textures with GUID layouts.

#### Parameters

`visibleMask`

Node visibility mask as in [GetResourceAllocationInfo](#get-resource-allocation-info).

`numResourceDescs`

Number of resource descriptions.

`pResourceDescs`

Input array of `numResourceDescs` [resource descriptions](#resource-desc2). For a GUID layout, supply the same `LayoutGuid` that will be used for placement.

`pNumCastableFormats`

Optional input array of format counts, one per description.

`ppCastableFormats`

Optional input array of pointers to [castable format lists](formats.md#cast-lists), one per description. The count and list rules of [GetResourceAllocationInfo3](#get-resource-allocation-info3) apply.

`pResourceAllocationInfo1`

Optional output array of `numResourceDescs` per-resource allocation results.

#### Return values

See [extended allocation information](#allocation-info-variants).

<a id="protected-resource-sessions"></a>

## Protected resources and sessions

A protected resource session identifies the protection domain used when
creating protected heaps, resources and supported video objects. Hardware
prevents CPU reads of protected contents through protected or encrypted
storage. Reads can combine protected and unprotected inputs, but an operation
reading protected content must write protected outputs.
Protection must apply from creation independently of whether a DRM system
was initialized.

<a id="d3d12-protected-resource-session-support-flags"></a>

```cpp
typedef
enum D3D12_PROTECTED_SESSION_STATUS
    {
        D3D12_PROTECTED_SESSION_STATUS_OK	= 0,
        D3D12_PROTECTED_SESSION_STATUS_INVALID	= 1
    } 	D3D12_PROTECTED_SESSION_STATUS;

typedef
enum D3D12_PROTECTED_RESOURCE_SESSION_FLAGS
    {
        D3D12_PROTECTED_RESOURCE_SESSION_FLAG_NONE	= 0
    } 	D3D12_PROTECTED_RESOURCE_SESSION_FLAGS;

typedef struct D3D12_PROTECTED_RESOURCE_SESSION_DESC
    {
    UINT NodeMask;
    D3D12_PROTECTED_RESOURCE_SESSION_FLAGS Flags;
    } 	D3D12_PROTECTED_RESOURCE_SESSION_DESC;

typedef struct D3D12_PROTECTED_RESOURCE_SESSION_DESC1
    {
    UINT NodeMask;
    D3D12_PROTECTED_RESOURCE_SESSION_FLAGS Flags;
    GUID ProtectionType;
    } 	D3D12_PROTECTED_RESOURCE_SESSION_DESC1;

typedef
enum D3D12_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAGS
    {
        D3D12_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAG_NONE	= 0,
        D3D12_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAG_SUPPORTED	= 0x1
    } 	D3D12_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAGS;

```

The node-specific capability queries are
[`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT`](devices-and-capabilities.md#d3d12_feature_data_protected_resource_session_support),
[`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT`](devices-and-capabilities.md#d3d12_feature_data_protected_resource_session_type_count)
and [`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPES`](devices-and-capabilities.md#d3d12_feature_data_protected_resource_session_types).

The standard `D3D12_PROTECTED_RESOURCES_SESSION_HARDWARE_PROTECTED` type (`62B0084E-C70E-4DAA-A109-30FF8D5A0482`) corresponds to `D3D12_PROTECTED_RESOURCE_SESSION_DESC`. Additional type GUIDs require Microsoft approval for retail use. Developer mode bypasses the GUID allow-list check for extension development. The device must still support the requested type and enforce its protection requirements.

Protected content validity is observed through session status and its
[read-only uniqueness fence](execution.md#status-fences). Invalid contents
cannot be reused merely because a CPU getter returned or an unrelated
application fence completed. For a resource session, wait for the uniqueness
bump required for reuse and reestablish valid contents. Predication is not
supported for protected operations. Protection context selection preserves
ordinary bindings under [the canonical state rule](command-list-state.md#protection).
Optional video support and its reference/output/selection rules are defined
by the [protected-video model](video.md#protected-video-support).

<a id="api-id3d12device4-createprotectedresourcesession"></a>

### ID3D12Device4::CreateProtectedResourceSession

#### Declaration

```cpp
HRESULT CreateProtectedResourceSession(
    const D3D12_PROTECTED_RESOURCE_SESSION_DESC* pDesc,
    REFIID riid,
    void** ppSession);
```

#### Behavior

Creates a standard hardware-protected session for the node specified by `pDesc`.

#### Parameters

`pDesc`

[in] A `D3D12_PROTECTED_RESOURCE_SESSION_DESC`. Set `Flags` to `D3D12_PROTECTED_RESOURCE_SESSION_FLAG_NONE`. For a single GPU, set `NodeMask` to zero. To select a node on a device with multiple nodes, set only the bit for that node. The runtime interprets a zero mask as selecting node 0.

`riid`

[in] The GUID of the interface to a protected session.

`ppSession`

[out] Receives a reference to the requested interface on success. The session can be used for [protected creation](#protected-creation) and [sharing](sharing-and-interoperability.md#shared-objects).

#### Return values

The method returns `S_OK` on success and `E_NOINTERFACE` if the session does not support `riid`. Creation can also fail for an unsupported device, protection type or node, or if allocation fails.

<a id="api-id3d12device7-createprotectedresourcesession1"></a>

### ID3D12Device7::CreateProtectedResourceSession1

#### Declaration

```cpp
HRESULT CreateProtectedResourceSession1(
    const D3D12_PROTECTED_RESOURCE_SESSION_DESC1* pDesc,
    REFIID riid,
    void** ppSession);
```

#### Behavior

**CreateProtectedResourceSession1** revises the [**ID3D12Device4::CreateProtectedResourceSession**](#api-id3d12device4-createprotectedresourcesession) method with provision (in the structure passed via the *pDesc* parameter) for a globally unique identifier (**GUID**) that indicates the type of protected resource session.

Calling **ID3D12Device4::CreateProtectedResourceSession** is equivalent to calling **ID3D12Device7::CreateProtectedResourceSession1** with the **D3D12_PROTECTED_RESOURCES_SESSION_HARDWARE_PROTECTED** GUID.

#### Parameters

`pDesc`

[in] A `D3D12_PROTECTED_RESOURCE_SESSION_DESC1`. Set `NodeMask` and `Flags` as for [`CreateProtectedResourceSession`](#api-id3d12device4-createprotectedresourcesession). `ProtectionType` must be a [session type supported on that node](devices-and-capabilities.md#d3d12_feature_data_protected_resource_session_types).

`riid`

[in] The GUID of the interface to a protected session.

`ppSession`

[out] Receives a reference to the requested interface on success.

#### Return values

Returns an HRESULT for creation/interface retrieval. `E_NOINTERFACE` means the requested interface is not supported.

<a id="api-id3d12protectedresourcesession-getdesc"></a>

### ID3D12ProtectedResourceSession::GetDesc

#### Declaration

```cpp
D3D12_PROTECTED_RESOURCE_SESSION_DESC GetDesc();
```

#### Behavior

Retrieves the immutable creation properties for the protected resource session.

<a id="api-id3d12protectedresourcesession1-getdesc1"></a>

### ID3D12ProtectedResourceSession1::GetDesc1

#### Declaration

```cpp
D3D12_PROTECTED_RESOURCE_SESSION_DESC1 GetDesc1();
```

#### Behavior

Retrieves the immutable creation properties for the protected resource session.

<a id="api-id3d12protectedsession-getsessionstatus"></a>

### ID3D12ProtectedSession::GetSessionStatus

#### Declaration

```cpp
D3D12_PROTECTED_SESSION_STATUS GetSessionStatus();
```

#### Behavior

Queries the current validity status. `OK` indicates the session is currently
valid; `INVALID` indicates invalidation or inability to establish validity.
For a protected resource session, the uniqueness fence bump is required before
reuse under the protected resource validity protocol. An invalid status is
not an HRESULT and does not by itself require creating a new session object.

#### Return values

Returns `D3D12_PROTECTED_SESSION_STATUS_OK` or `INVALID`. The current query path reports invalid status when its underlying status query fails.

<a id="api-id3d12resource1-getprotectedresourcesession"></a>

### ID3D12Resource1::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
    REFIID riid,
    void** ppProtectedSession);
```

#### Behavior

Gets the protected session used to create the resource. Association does not change when a command list selects a different protection context.

#### Parameters

`riid`

Selects an interface on the associated protected resource session.

`ppProtectedSession`

Receives that interface with a caller-owned COM reference.

#### Return values

Returns the interface query's HRESULT. With no associated session it returns
`DXGI_ERROR_NOT_FOUND` and a null output. An unsupported requested interface
returns `E_NOINTERFACE`.

<a id="api-id3d12heap1-getprotectedresourcesession"></a>

### ID3D12Heap1::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
    REFIID riid,
    void** ppProtectedSession);
```

#### Behavior

Gets the protected session used to create the heap. Association does not change when a command list selects a different protection context.

#### Parameters

`riid`

Selects an interface on the associated protected resource session.

`ppProtectedSession`

Receives that interface with a caller-owned COM reference.

#### Return values

Returns the interface query's HRESULT. With no associated session it returns
`DXGI_ERROR_NOT_FOUND` and a null output. An unsupported requested interface
returns `E_NOINTERFACE`.

<a id="creation-contracts"></a>

## Creation contracts

Resource creation is free-threaded. The initial resource state must be valid for the resource type, or `E_INVALIDARG` occurs.

If heap or resource creation fails and the application supplied an output location, the method writes a null interface pointer to that location.

The legacy creation methods specify an initial state valid for the resource description. The [legacy state model](synchronization.md#legacy-resource-states) and [common state promotion/decay](synchronization.md#legacy-promotion-and-decay) define subsequent state behavior. The [enhanced layout creation alternatives](#initial-layout-and-format-lists) specify `InitialLayout` instead.

<a id="protected-creation"></a>

Protected creation methods for heaps, committed resources, and reserved resources receive a protected session.  Placed resources infer their protection from the heap they are placed on.

<a id="initial-layout-and-format-lists"></a>

### Initial layout and format list parameters

`InitialLayout`

Initial layout of texture resource, `D3D12_BARRIER_LAYOUT_UNDEFINED` for buffers

`NumCastableFormats`

The number of elements in `pCastableFormats`

`pCastableFormats`

A contiguous array of `DXGI_FORMAT`s that this resource may be cast to

Creation methods that accept `InitialLayout` require `D3D12_FEATURE_DATA_D3D12_OPTIONS12::EnhancedBarriersSupported`. Buffer resources use `D3D12_BARRIER_LAYOUT_UNDEFINED`; texture resources use a layout compatible with their resource description.

The [format list casting contract](formats.md#cast-lists) specifies eligible formats and corresponding view restrictions. This is separate from [fully typed format family casting](formats.md#casting).

With enhanced layout creation, a texture with `D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS` uses `D3D12_BARRIER_LAYOUT_COMMON` as its initial layout. The absence of a buffer layout does not remove the upload/readback usage restrictions.

Zero-list interpretation and the exception for the resource's own format are defined by the [format list casting contract](formats.md#cast-lists). Format list casting requires `D3D12_FEATURE_DATA_D3D12_OPTIONS12::RelaxedFormatCastingSupported`.

<a id="versioned-creation"></a>
<a id="versioned-creation-contributions"></a>

### Versioned creation methods

<a id="guid-layout-creation"></a>

#### GUID layout requirements

When `Layout` is `D3D12_TEXTURE_LAYOUT_GUID`, `CreateCommittedResource4` and `CreatePlacedResource3` return `E_INVALIDARG` if `LayoutGuid` is `D3D12_GUID_TEXTURE_LAYOUT_NULL`, the description violates the [layout requirements](#texture-layout-guid), or the [layout support query](#guid-texture-support) reports an unsupported GUID or usage.

If `Support1` includes neither `D3D12_FORMAT_SUPPORT1_SHADER_LOAD` nor `D3D12_FORMAT_SUPPORT1_SHADER_SAMPLE`, the application must set [`D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE`](#d3d12_resource_flag_deny_shader_resource). Omitting the flag in this case causes either creation method to return `E_INVALIDARG`.

<a id="creation-mip-region-errors"></a>

#### Mip region errors

When creating a texture from `D3D12_RESOURCE_DESC1` or `D3D12_RESOURCE_DESC2`, the committed and placed creation methods return `E_INVALIDARG` if `SamplerFeedbackMipRegion` violates the [mip region dimension requirements](#sampler-feedback-resources). This includes a nonzero mip region for a texture whose format does not support sampler feedback.

<a id="creation-layout-format-errors"></a>

#### Initial layout and format list errors

Committed and placed creation methods that accept `InitialLayout` return `E_INVALIDARG` if `InitialLayout` violates the [initial layout requirements for buffers or simultaneous-access textures](#initial-layout-and-format-lists), or if the layout requires a resource flag that is absent or prohibits a flag that is present.

If `pCastableFormats` is non-null, these methods return `E_INVALIDARG` if the device does not support [format list casting](formats.md#cast-lists) or the resource format is planar. They also return `E_INVALIDARG` if a listed format is planar, has a different unit size from the resource format, or is block-compressed when the resource format is not.

<a id="create-heap"></a>

### ID3D12Device::CreateHeap

#### Declaration

```cpp
HRESULT CreateHeap(
    const D3D12_HEAP_DESC* pDesc,
    REFIID riid,
    void** ppvHeap);
```

#### Behavior

Creates a heap that can be used with placed resources and reserved resources.

#### Parameters

[`pDesc`](#heap-description)

A pointer to a constant `D3D12_HEAP_DESC` structure that describes the heap.

`riid`

A reference to the globally unique identifier (**GUID**) of the heap interface to return in *ppvHeap*.

While *riid* is most commonly the **GUID** of [ID3D12Heap](#heap-description), it may be the **GUID** of any interface. If the heap object doesn't support the interface for this **GUID**, then creation fails with `E_NOINTERFACE`.

`ppvHeap`

An optional pointer to a memory block that receives the requested interface pointer to the created heap object.

*ppvHeap* can be `nullptr`, for parameter validation. When *ppvHeap* is `nullptr`, no object is created, and `S_FALSE` is returned when the parameters are valid.

#### Return values

If an object is created successfully, the method returns `S_OK`. Successful validation with a null output pointer returns `S_FALSE`. Otherwise, it returns an **HRESULT** error code.

| Return value | Description |
| --- | --- |
| `E_OUTOFMEMORY` | There is insufficient memory to create the heap. |

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Lifetime

Before releasing the final reference on the heap, your application must ensure that the GPU will no longer read or write to this heap.

<a id="create-heap1"></a>

### ID3D12Device4::CreateHeap1

#### Declaration

```cpp
HRESULT CreateHeap1(
    const D3D12_HEAP_DESC* pDesc,
    ID3D12ProtectedResourceSession *pProtectedSession,
    REFIID riid,
    void** ppvHeap);
```

#### Behavior

Adds `pProtectedSession` to [`CreateHeap`](#create-heap). A null session creates an unprotected heap.

#### Return values

The success and failure results of [CreateHeap](#create-heap) apply. The method returns `S_FALSE` for successful validation with a null `ppvHeap`. It returns `E_INVALIDARG` if `pProtectedSession` is non-null and `pDesc->Flags` includes `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`.

<a id="shared-cross-adapter-creation"></a>

### Committed cross-adapter creation

Committed resource creation with `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER` requires `D3D12_RESOURCE_DIMENSION_TEXTURE2D` and `D3D12_TEXTURE_LAYOUT_ROW_MAJOR`. The format must report `D3D12_FORMAT_SUPPORT1_DISPLAY` or `D3D12_FORMAT_SUPPORT2_DISPLAYABLE`, and the selected row-major layout must also support display through one of those support bits. The creation method returns `E_INVALIDARG` if the description fails these conditions.

Use [CreatePlacedResource](#create-placed-resource) or, for [GUID layouts](sharing-and-interoperability.md#cross-adapter-guid-layouts), [CreatePlacedResource3](#create-placed-resource3) on a shared cross-adapter heap for other supported formats or layouts, subject to the [complete cross-adapter sharing restrictions](sharing-and-interoperability.md#cross-adapter-heaps), [resource flags](#resource-flags) and [texture layout requirements](#texture-layout). The [format support query](formats.md#d3d12-feature-data-format-support) defines the format result bits.

The [displayable feature query](devices-and-capabilities.md#d3d12_feature_data_displayable) is separate from these format support bits. See [Shared backing and resource descriptions](sharing-and-interoperability.md#shared-backing).

<a id="create-committed-resource"></a>

### ID3D12Device::CreateCommittedResource

#### Declaration

```cpp
HRESULT CreateCommittedResource(
    const D3D12_HEAP_PROPERTIES* pHeapProperties,
    D3D12_HEAP_FLAGS HeapFlags,
    const D3D12_RESOURCE_DESC* pDesc,
    D3D12_RESOURCE_STATES InitialResourceState,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    REFIID riidResource,
    void** ppvResource);
```

#### Behavior

Creates both a resource and an implicit heap, such that the heap is big enough to contain the entire resource, and the resource is mapped to the heap.

#### Parameters

[`pHeapProperties`](#heap-properties)

A pointer to a `D3D12_HEAP_PROPERTIES` structure that provides properties for the resource's heap.

[`HeapFlags`](#heap-flags)

Heap options, as a bitwise-OR'd combination of `D3D12_HEAP_FLAGS` enumeration constants. See [committed cross-adapter creation](#shared-cross-adapter-creation).

[`pDesc`](#resource-description)

A pointer to a `D3D12_RESOURCE_DESC` structure that describes the resource.

`InitialResourceState`

The initial state of the resource, as a bitwise-OR'd combination of `D3D12_RESOURCE_STATES` enumeration constants.

When you create a resource together with a [`D3D12_HEAP_TYPE_UPLOAD`](resources.md#heap-types) heap, you must set *InitialResourceState* to [`D3D12_RESOURCE_STATE_GENERIC_READ`](synchronization.md#d3d12-resource-states).

When you create a resource together with a [`D3D12_HEAP_TYPE_READBACK`](resources.md#heap-types) heap, you must set *InitialResourceState* to [`D3D12_RESOURCE_STATE_COPY_DEST`](synchronization.md#d3d12-resource-states).

[`pOptimizedClearValue`](#optimized-clear-value)

The optimized value for subsequent clears, or null.

`riidResource`

A reference to the globally unique identifier (**GUID**) of the resource interface to return in *ppvResource*.

While *riidResource* is most commonly the **GUID** of [ID3D12Resource](#resource-storage), it may be the **GUID** of any interface. If the resource object doesn't support the interface for this **GUID**, then creation fails with `E_NOINTERFACE`.

`ppvResource`

An optional pointer to a memory block that receives the requested interface pointer to the created resource object.

*ppvResource* can be `nullptr`, for parameter validation. When *ppvResource* is `nullptr`, no object is created, and `S_FALSE` is returned when the parameters are valid.

#### Return values

If an object is created successfully, the method returns `S_OK`. Successful validation with a null output pointer returns `S_FALSE`. Otherwise, it returns an **HRESULT** error code.

| Return value | Description |
| --- | --- |
| `E_OUTOFMEMORY` | There is insufficient memory to create the resource. |

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Storage, residency and lifetime

The created heap is known as an implicit heap, because the heap object can't be obtained by the application. Before releasing the final reference on the resource, your application must ensure that the GPU will no longer read nor write to this resource.

Unless `D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT` is specified, the implicit heap is made resident for GPU access before the method returns control to your application. Also see [Residency](#residency).

The resource GPU VA mapping can't be changed. See [ID3D12CommandQueue::UpdateTileMappings](#update-tile-mappings) and [reserved resource tile organization](#tiled-resources).

<a id="create-committed-resource1"></a>

### ID3D12Device4::CreateCommittedResource1

#### Declaration

```cpp
HRESULT CreateCommittedResource1(
    const D3D12_HEAP_PROPERTIES* pHeapProperties,
    D3D12_HEAP_FLAGS HeapFlags,
    const D3D12_RESOURCE_DESC* pDesc,
    D3D12_RESOURCE_STATES InitialResourceState,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    ID3D12ProtectedResourceSession *pProtectedSession,
    REFIID riidResource,
    void** ppvResource);
```

#### Behavior

Adds `pProtectedSession` to [`CreateCommittedResource`](#create-committed-resource). A null session creates an unprotected resource.

#### Return values

The success and failure results of [CreateCommittedResource](#create-committed-resource) apply. The method returns `S_FALSE` for successful validation with a null `ppvResource`.

<a id="create-committed-resource2"></a>

### ID3D12Device8::CreateCommittedResource2

#### Declaration

```cpp
HRESULT CreateCommittedResource2(
    const D3D12_HEAP_PROPERTIES* pHeapProperties,
    D3D12_HEAP_FLAGS HeapFlags,
    const D3D12_RESOURCE_DESC1* pDesc,
    D3D12_RESOURCE_STATES InitialResourceState,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    ID3D12ProtectedResourceSession* pProtectedSession,
    REFIID riidResource,
    void** ppvResource);
```

#### Behavior

Uses [`D3D12_RESOURCE_DESC1`](resources.md#extended-description) and retains the protected session parameter and legacy initial resource state. The heap, clear value, interface and output parameter contracts are those of [`CreateCommittedResource`](#create-committed-resource); protection is specified by `pProtectedSession` as in [`CreateCommittedResource1`](#create-committed-resource1).

#### Return values

The success and failure results of [CreateCommittedResource](#create-committed-resource) apply. The method returns `S_FALSE` for successful validation with a null `ppvResource`. See also [mip region errors](#creation-mip-region-errors).

<a id="create-committed-resource3"></a>

### ID3D12Device10::CreateCommittedResource3

#### Declaration

```cpp
HRESULT CreateCommittedResource3(
    const D3D12_HEAP_PROPERTIES* pHeapProperties,
    D3D12_HEAP_FLAGS HeapFlags,
    const D3D12_RESOURCE_DESC1* pDesc,
    D3D12_BARRIER_LAYOUT InitialLayout,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    ID3D12ProtectedResourceSession* pProtectedSession,
    UINT32 NumCastableFormats,
    const DXGI_FORMAT *pCastableFormats,
    REFIID riidResource,
    void** ppvResource);
```

#### Behavior

Uses [`D3D12_RESOURCE_DESC1`](resources.md#extended-description), retains `pProtectedSession`, and replaces the legacy initial state with `InitialLayout`. Adds `NumCastableFormats` and `pCastableFormats`. The heap, clear value, interface and output parameter contracts are those of [`CreateCommittedResource`](#create-committed-resource). `pProtectedSession` specifies protection as in [`CreateCommittedResource1`](#create-committed-resource1). The initial layout and format list constraints are defined in [Initial layout and format list parameters](#initial-layout-and-format-lists).

#### Return values

The success and failure results of [CreateCommittedResource](#create-committed-resource) apply. The method returns `S_FALSE` for successful validation with a null `ppvResource`. See also [mip region errors](#creation-mip-region-errors) and [initial layout and format list errors](#creation-layout-format-errors).

<a id="create-committed-resource4"></a>

### ID3D12Device16::CreateCommittedResource4

#### Declaration

```cpp
HRESULT CreateCommittedResource4(
    const D3D12_HEAP_PROPERTIES* pHeapProperties,
    D3D12_HEAP_FLAGS HeapFlags,
    const D3D12_RESOURCE_DESC2* pResourceDesc,
    D3D12_BARRIER_LAYOUT InitialLayout,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    ID3D12ProtectedResourceSession* pProtectedSession,
    UINT32 NumCastableFormats,
    const DXGI_FORMAT* pCastableFormats,
    REFIID riidResource,
    void** ppvResource);
```

#### Behavior

The parameters of [CreateCommittedResource3](#create-committed-resource3) apply, except that `pResourceDesc` replaces `pDesc` and points to a [`D3D12_RESOURCE_DESC2`](#resource-desc2).

#### Return values

The success and failure results of [CreateCommittedResource3](#create-committed-resource3) apply. For `D3D12_TEXTURE_LAYOUT_GUID`, see [GUID layout requirements](#guid-layout-creation).

<a id="create-placed-resource"></a>

### ID3D12Device::CreatePlacedResource

#### Declaration

```cpp
HRESULT CreatePlacedResource(
    ID3D12Heap* pHeap,
    UINT64 HeapOffset,
    const D3D12_RESOURCE_DESC* pDesc,
    D3D12_RESOURCE_STATES InitialState,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    REFIID riid,
    void** ppvResource);
```

#### Behavior

Creates a resource that is placed in a specific heap.

#### Parameters

`pHeap`

A pointer to the **ID3D12Heap** interface that represents the heap in which the resource is placed.

`HeapOffset`

The offset, in bytes, to the resource. The *HeapOffset* must be a multiple of the resource's alignment, and *HeapOffset* plus the resource size must be smaller than or equal to the heap size. [**GetResourceAllocationInfo**](resources.md#allocation-info) must be used to understand the sizes of texture resources.

[`pDesc`](#resource-description)

A pointer to a `D3D12_RESOURCE_DESC` structure that describes the resource.

`InitialState`

The initial state of the resource, as a bitwise-OR'd combination of `D3D12_RESOURCE_STATES` enumeration constants.

When a resource is placed in a `D3D12_HEAP_TYPE_UPLOAD` heap, *InitialState* must be `D3D12_RESOURCE_STATE_GENERIC_READ`. When a resource is placed in a `D3D12_HEAP_TYPE_READBACK` heap, *InitialState* must be `D3D12_RESOURCE_STATE_COPY_DEST`.

[`pOptimizedClearValue`](#optimized-clear-value)

The optimized value for subsequent clears, or null.

`riid`

The globally unique identifier (**GUID**) for the resource interface. This is an input parameter.

The **REFIID**, or **GUID**, of the interface to the resource can be obtained by using the `__uuidof` macro. For example, `__uuidof(ID3D12Resource)` gets the **GUID** of the interface to a resource. Although **riid** is, most commonly, the GUID for [**ID3D12Resource**](#resource-storage), it may be any **GUID** for any interface. If the resource object doesn't support the interface for this **GUID**, then creation fails with `E_NOINTERFACE`.

`ppvResource`

[out, optional] If the application supplies `ppvResource`, the method writes the requested resource interface pointer to `*ppvResource` on successful creation.

#### Return values

The method returns `S_OK` when it creates the resource. If `ppvResource` is null, the method validates the parameters without creating a resource and returns `S_FALSE` on successful validation.

This method returns `E_OUTOFMEMORY` if there is insufficient memory to create the resource. See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Storage and initialization

**CreatePlacedResource** is similar to fully mapping a reserved resource to an offset within a heap; but the virtual address space associated with a heap may be reused as well.

Placement does not clear the resource's contents. Neither heap zeroing nor an optimized clear value replaces the [metadata initialization and aliasing requirements](synchronization.md#enhanced-aliasing).

<a id="create-placed-resource1"></a>

### ID3D12Device8::CreatePlacedResource1

#### Declaration

```cpp
HRESULT CreatePlacedResource1(
    ID3D12Heap* pHeap,
    UINT64 HeapOffset,
    const D3D12_RESOURCE_DESC1* pDesc,
    D3D12_RESOURCE_STATES InitialState,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    REFIID riid,
    void** ppvResource);
```

#### Behavior

Uses [`D3D12_RESOURCE_DESC1`](resources.md#extended-description) and retains `InitialState`. Placed resources inherit protection from their heap. The heap, offset, clear value, interface and non-null output parameter contracts are those of [`CreatePlacedResource`](#create-placed-resource).

#### Return values

With a non-null `ppvResource`, the method returns `S_OK` and writes the requested interface pointer to `*ppvResource` on success. The `E_NOINTERFACE` and `E_OUTOFMEMORY` results of [CreatePlacedResource](#create-placed-resource) apply. See also [mip region errors](#creation-mip-region-errors).

<a id="create-placed-resource2"></a>

### ID3D12Device10::CreatePlacedResource2

#### Declaration

```cpp
HRESULT CreatePlacedResource2(
    ID3D12Heap* pHeap,
    UINT64 HeapOffset,
    const D3D12_RESOURCE_DESC1* pDesc,
    D3D12_BARRIER_LAYOUT InitialLayout,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    UINT32 NumCastableFormats,
    const DXGI_FORMAT *pCastableFormats,
    REFIID riid,
    void** ppvResource);
```

#### Behavior

Uses [`D3D12_RESOURCE_DESC1`](resources.md#extended-description) and replaces the legacy initial state with `InitialLayout`. Adds `NumCastableFormats` and `pCastableFormats`. Protection is inherited from the heap. The heap, offset, clear value, interface and non-null output parameter contracts are those of [`CreatePlacedResource`](#create-placed-resource). The initial layout and format list constraints are defined in [Initial layout and format list parameters](#initial-layout-and-format-lists).

#### Return values

With a non-null `ppvResource`, the method returns `S_OK` and writes the requested interface pointer to `*ppvResource` on success. The `E_NOINTERFACE` and `E_OUTOFMEMORY` results of [CreatePlacedResource](#create-placed-resource) apply. See also [mip region errors](#creation-mip-region-errors) and [initial layout and format list errors](#creation-layout-format-errors).

<a id="create-placed-resource3"></a>

### ID3D12Device16::CreatePlacedResource3

#### Declaration

```cpp
HRESULT CreatePlacedResource3(
    ID3D12Heap* pHeap,
    UINT64 HeapOffset,
    const D3D12_RESOURCE_DESC2* pResourceDesc,
    D3D12_BARRIER_LAYOUT InitialLayout,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    UINT32 NumCastableFormats,
    const DXGI_FORMAT* pCastableFormats,
    REFIID riid,
    void** ppvResource);
```

#### Behavior

The parameters of [CreatePlacedResource2](#create-placed-resource2) apply, except that `pResourceDesc` replaces `pDesc` and points to a [`D3D12_RESOURCE_DESC2`](#resource-desc2).

#### Return values

The success and failure results of [CreatePlacedResource2](#create-placed-resource2) apply. For `D3D12_TEXTURE_LAYOUT_GUID`, see [GUID layout requirements](#guid-layout-creation).

<a id="reserved-resource-apis"></a>
<a id="reserved-resource-creation-and-tiling-apis"></a>
<a id="create-reserved-resource"></a>

### ID3D12Device::CreateReservedResource

#### Declaration

```cpp
HRESULT CreateReservedResource(
    const D3D12_RESOURCE_DESC *pDesc,
    D3D12_RESOURCE_STATES InitialState,
    const D3D12_CLEAR_VALUE *pOptimizedClearValue,
    REFIID riid,
    void **ppvResource
    );
```

#### Behavior

Creates a resource that is reserved, and not yet mapped to any pages in a heap.

#### Parameters

[`pDesc`](resources.md#resource-description)

A pointer to a **D3D12\_RESOURCE\_DESC** structure that describes the resource.

[`InitialState`](synchronization.md#legacy-states)

The initial state of the resource, as a bitwise-OR'd combination of **D3D12\_RESOURCE\_STATES** enumeration constants.

[`pOptimizedClearValue`](resources.md#optimized-clear-value)

The optimized value for subsequent clears, or null.

`riid`

A reference to the globally unique identifier (**GUID**) of the resource interface to return in *ppvResource*.

While *riid* is most commonly the **GUID** of [ID3D12Resource](#resource-storage), it may be the **GUID** of any interface. If the resource object doesn't support the interface for this **GUID**, then creation fails with **E\_NOINTERFACE**.

`ppvResource`

An optional pointer to a memory block that receives the requested interface pointer to the created resource object.

Pass `nullptr` to validate the parameters without creating an object.

#### Return values

The method returns `S_OK` when it creates the resource and `S_FALSE` on successful validation with a null `ppvResource`. Otherwise, it returns an `HRESULT` error code.

| Return value | Description |
| --- | --- |
| E\_OUTOFMEMORY | There is insufficient memory to create the resource. |

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Operation requirements

These resource types can only be created when the adapter supports [tiled resource tier](#tiled-tiers) 1 or greater. The tiled resource tier defines the behavior of accessing a resource that is not mapped to a heap.

Reserved textures can only be created with [`D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE`](#texture-layout). Texture1D reserved resources are not supported. Creation does not initialize texture contents.

See [tiled format support](formats.md#support) and [creation contracts](#creation-contracts).

<a id="create-reserved-resource1"></a>

### ID3D12Device4::CreateReservedResource1

#### Declaration

```cpp
HRESULT CreateReservedResource1(
    const D3D12_RESOURCE_DESC *pDesc,
    D3D12_RESOURCE_STATES InitialState,
    const D3D12_CLEAR_VALUE *pOptimizedClearValue,
    ID3D12ProtectedResourceSession *pProtectedSession,
    REFIID riid,
    void **ppvResource
    );
```

#### Behavior

Extends [CreateReservedResource](#create-reserved-resource) with an optional protected resource session.

Only tiles from heaps created with the same protected resource session can be mapped into a protected reserved resource.

#### Parameters

[`pDesc`](resources.md#resource-description)

A pointer to a **D3D12\_RESOURCE\_DESC** structure that describes the resource.

[`InitialState`](synchronization.md#legacy-states)

The initial state of the resource, as a bitwise-OR'd combination of **D3D12\_RESOURCE\_STATES** enumeration constants.

[`pOptimizedClearValue`](resources.md#optimized-clear-value)

The optimized value for subsequent clears, or null.

[`pProtectedSession`](#protected-resource-sessions)

An optional pointer to an object that represents a session for content protection. If provided, this session indicates that the resource should be protected. You can obtain an **ID3D12ProtectedResourceSession** by calling [ID3D12Device4::CreateProtectedResourceSession](#api-id3d12device4-createprotectedresourcesession).

`riid`

A reference to the globally unique identifier (**GUID**) of the resource interface to return in *ppvResource*.

`ppvResource`

An optional pointer to a memory block that receives the requested interface pointer to the created resource object.

#### Return values

The [CreateReservedResource](#create-reserved-resource) results apply, including validation without creation when `ppvResource` is null.

<a id="create-reserved-resource2"></a>

### ID3D12Device10::CreateReservedResource2

#### Declaration

```cpp
HRESULT CreateReservedResource2(
    const D3D12_RESOURCE_DESC *pDesc,
    D3D12_BARRIER_LAYOUT InitialLayout,
    const D3D12_CLEAR_VALUE *pOptimizedClearValue,
    ID3D12ProtectedResourceSession *pProtectedSession,
    UINT32 NumCastableFormats,
    const DXGI_FORMAT *pCastableFormats,
    REFIID riid,
    void **ppvResource
    );
```

#### Behavior

Extends [CreateReservedResource1](#create-reserved-resource1) with an initial layout instead of a legacy state and an optional castable format list. The same protected session restriction applies to mapped tiles.

#### Parameters

[`pDesc`](resources.md#resource-description)

A pointer to a **D3D12\_RESOURCE\_DESC** structure that describes the resource.

`InitialLayout`

The initial layout of the texture resource; **D3D12\_BARRIER\_LAYOUT::D3D12\_BARRIER\_LAYOUT\_UNDEFINED** for buffers.

[`pOptimizedClearValue`](resources.md#optimized-clear-value)

The optimized value for subsequent clears, or null.

[`pProtectedSession`](#protected-resource-sessions)

An optional pointer to an object that represents a session for content protection. If provided, this session indicates that the resource should be protected. You can obtain an **ID3D12ProtectedResourceSession** by calling [ID3D12Device4::CreateProtectedResourceSession](#api-id3d12device4-createprotectedresourcesession).

`NumCastableFormats`

The number of elements in *pCastableFormats*.

`pCastableFormats`

A contiguous array of [DXGI_FORMAT](formats.md#dxgi-format) values that this resource can be cast to.

`riid`

A reference to the globally unique identifier (**GUID**) of the resource interface to return in *ppvResource*.

`ppvResource`

An optional pointer to a memory block that receives the requested interface pointer to the created resource object.

#### Return values

The [CreateReservedResource](#create-reserved-resource) results apply, including validation without creation when `ppvResource` is null.

#### Operation requirements

`CreateReservedResource2` requires enhanced barrier support. See [initial layout and format list requirements](#initial-layout-and-format-lists).

<a id="existing-memory-heaps"></a>

## Existing system memory diagnostic heaps

These methods wrap existing system memory as a D3D12 heap. They require [D3D12_FEATURE_DATA_EXISTING_HEAPS::Supported](devices-and-capabilities.md#d3d12_feature_data_existing_heaps). [OpenExistingHeapFromAddress](#id3d12device3-openexistingheapfromaddress) imports a complete allocation, [OpenExistingHeapFromAddress1](#api-id3d12device13-openexistingheapfromaddress1) imports an explicit byte range, and [OpenExistingHeapFromFileMapping](#id3d12device3-openexistingheapfromfilemapping) imports a complete file mapping section.

These heaps permit CPU access and can persist after a GPU fault or device removal.

In a 64-bit process, the imported size must be less than 4 GiB.

<a id="existing-heap-properties"></a>

### Imported heap properties

[ID3D12Heap::GetDesc](#heap-get-desc) reports the following [heap description](#heap-description) for imported memory:

| Member | Value |
| --- | --- |
| `SizeInBytes` | The number of bytes imported, including any rounding by [OpenExistingHeapFromAddress1](#existing-heap-explicit-range). |
| `Properties.Type` | `D3D12_HEAP_TYPE_CUSTOM` |
| `Properties.CPUPageProperty` | `D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE` for write-combined memory, otherwise `D3D12_CPU_PAGE_PROPERTY_WRITE_BACK`. |
| `Properties.MemoryPoolPreference` | `D3D12_MEMORY_POOL_L0` |
| `Properties.CreationNodeMask` | `1` |
| `Properties.VisibleNodeMask` | All nodes on the device. |
| `Alignment` | For either address method, the largest of 4 KiB, 64 KiB and 4 MiB to which `pAddress` is aligned. For a file mapping, 64 KiB. |
| `Flags` | `D3D12_HEAP_FLAG_SHARED`, `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER` and `D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS`. Only `OpenExistingHeapFromAddress` also sets `D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH` for memory allocated with `MEM_WRITE_WATCH`. |

Unlike [cross-adapter heaps created by the application](sharing-and-interoperability.md#cross-adapter-heaps), imported heaps retain CPU access. The [placement](#create-placed-resource) and [tile mapping](#update-tile-mappings) requirements apply to resources that use these heaps.

<a id="existing-heap-lifetime"></a>

### Ownership and return values

The application retains ownership of the original allocation or file mapping handle. The system prevents the backing memory from being freed while a resource using it is alive.

If `ppvHeap` is non-null, the method returns `S_OK` on success and writes the interface pointer requested by `riid` to `*ppvHeap`. The caller must release the interface. On failure, the method sets `*ppvHeap` to null.

If `ppvHeap` is null, the method validates the backing memory without opening a heap. It returns `S_FALSE` if validation succeeds or the validation error if it fails. Validation skips the interface query and the allocation, so it does not test memory availability.

<a id="id3d12device3-openexistingheapfromaddress"></a>

### ID3D12Device3::OpenExistingHeapFromAddress

#### Declaration

```cpp
HRESULT OpenExistingHeapFromAddress( const void* pAddress, REFIID riid, void** ppvHeap );
```

#### Behavior

<a id="backing-and-resource-use"></a>

Wraps the entire VirtualAlloc allocation as a diagnostic heap in system memory.

#### Parameters

`pAddress`

The address must be non-null and equal the base of the `VirtualAlloc` allocation. The entire allocation must be committed and CPU-writable, with uniform protection and state. `PAGE_NOCACHE` is not supported.

`riid`

The globally unique identifier (`GUID`) for the heap interface (`ID3D12Heap`).

`ppvHeap`

Receives the requested heap interface pointer. Pass null for [validation only](#existing-heap-lifetime).

#### Return values

This method returns `E_OUTOFMEMORY` if there is insufficient memory to open the existing heap. See [ownership and return values](#existing-heap-lifetime) and [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="existing-heap-explicit-range"></a>
<a id="api-id3d12device13-openexistingheapfromaddress1"></a>

### ID3D12Device13::OpenExistingHeapFromAddress1

#### Declaration

```cpp
HRESULT OpenExistingHeapFromAddress1(
    const void* pAddress,
    SIZE_T size,
    REFIID riid,
    void** ppvHeap);
```

#### Behavior

Imports a byte range of a `VirtualAlloc` allocation instead of the entire allocation imported by [OpenExistingHeapFromAddress](#id3d12device3-openexistingheapfromaddress).

#### Parameters

`pAddress`

The non-null base address of a committed, readable and writable region, as reported by `VirtualQuery`. The region may start within the allocation.

`size`

The number of bytes to import. `size` must be nonzero. The runtime rounds it up to a multiple of 4096 bytes. The rounded range must fit within a single allocation without address overflow. All pages in the range must be committed, readable and writable, with the same protection. `PAGE_NOCACHE` is not supported.

`riid`

Selects the heap interface.

`ppvHeap`

Receives the requested heap interface pointer. Pass null for [validation only](#existing-heap-lifetime).

#### Return values

The method returns `E_INVALIDARG` if `size` is zero and a failure `HRESULT` for invalid backing or an invalid range. See [import results and ownership](#existing-heap-lifetime).

<a id="id3d12device3-openexistingheapfromfilemapping"></a>

### ID3D12Device3::OpenExistingHeapFromFileMapping

#### Declaration

```cpp
HRESULT OpenExistingHeapFromFileMapping( HANDLE hFileMapping, REFIID riid, void** ppvHeap );
```

#### Behavior

<a id="backing-and-resource-use-1"></a>

Wraps the entire file mapping section as a diagnostic heap in system memory.

#### Parameters

`hFileMapping`

The handle to the file mapping object to use to create the heap. The handle must permit querying the section and mapping a view for CPU read and write access. The section must be committed. `SEC_RESERVE` and `SEC_NOCACHE` are not supported.

`riid`

The globally unique identifier (**GUID**) for the heap interface (`ID3D12Heap`).

`ppvHeap`

Receives the requested heap interface pointer. Pass null for [validation only](#existing-heap-lifetime).

#### Return values

This method returns **E_OUTOFMEMORY** if there is insufficient memory to open the existing heap. See [ownership and return values](#existing-heap-lifetime) and [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

## Heap and resource inspection

<a id="heap-get-desc"></a>

### ID3D12Heap::GetDesc

#### Declaration

```cpp
D3D12_HEAP_DESC GetDesc();
```

#### Behavior

Gets the heap description.

#### Return values

Returns its public `D3D12_HEAP_DESC`: size, public heap properties, alignment
and flags. The result can differ from unnormalized creation input. For non-custom heap types it does not
expose hidden effective custom properties. Use
[GetCustomHeapProperties](#get-custom-heap-properties) for that translation.

<a id="resource-get-desc"></a>

### ID3D12Resource::GetDesc

#### Declaration

```cpp
D3D12_RESOURCE_DESC GetDesc();
```

#### Behavior

Gets the resource description.

#### Return values

A D3D12 resource description structure.

For resources created through the legacy initial state path, the returned
`Flags` omit `D3D12_RESOURCE_FLAG_RAYTRACING_ACCELERATION_STRUCTURE`. This
preserves the legacy API-visible flags, even if the driver requires this description to appear differently.

<a id="resource-get-desc1"></a>

### ID3D12Resource2::GetDesc1

#### Declaration

```cpp
D3D12_RESOURCE_DESC1 GetDesc1();
```

#### Behavior

Returns the resource's public extended description. It follows
[GetDesc](#resource-get-desc) and additionally reports the sampler feedback
mip region in `D3D12_RESOURCE_DESC1`.

#### Return values

Returns the stored API-visible description after applicable creation
normalization and compatibility rules.

Like `GetDesc`, this method omits
`D3D12_RESOURCE_FLAG_RAYTRACING_ACCELERATION_STRUCTURE` from the returned
`Flags` for resources created through the legacy initial state path.

<a id="resource-get-desc2"></a>

### ID3D12Resource3::GetDesc2

#### Declaration

```cpp
D3D12_RESOURCE_DESC2 GetDesc2();
```

#### Return values

Returns the [resource description](#resource-desc2) with the same normalization and flag handling as [GetDesc1](#resource-get-desc1). `LayoutGuid` identifies the texture layout or is `D3D12_GUID_TEXTURE_LAYOUT_NULL` if the resource does not use a GUID layout.

<a id="get-castable-formats-count"></a>

### ID3D12Resource3::GetCastableFormatsCount

#### Declaration

```cpp
UINT32 GetCastableFormatsCount();
```

#### Return values

Returns the number of entries in the resource’s explicit [castable format list](formats.md#cast-lists), or zero if the resource has no list.

<a id="get-castable-formats"></a>

### ID3D12Resource3::GetCastableFormats

#### Declaration

```cpp
HRESULT GetCastableFormats(DXGI_FORMAT* pCastableFormats);
```

#### Behavior

Copies the resource’s [castable formats](formats.md#cast-lists) into the supplied array in list order.

The cast list is fixed at creation and does not change for the lifetime of the resource.

#### Parameters

`pCastableFormats`

Input/output. Supply a non-null array with room for the number of entries returned by [GetCastableFormatsCount](#get-castable-formats-count).

This method does not take an element count, so the runtime cannot validate the size of the caller's array. Passing an array with fewer than `GetCastableFormatsCount()` elements results in undefined behavior.

#### Return values

The method returns `S_OK` on success or `E_POINTER` if `pCastableFormats` is null.

<a id="opaque-texture-row-major-layout-info"></a>

### D3D12_OPAQUE_TEXTURE_ROW_MAJOR_LAYOUT_INFO

```cpp
typedef struct D3D12_OPAQUE_TEXTURE_ROW_MAJOR_LAYOUT_INFO
{
    BOOL IsRowMajor;
    UINT64 Offset;
    UINT64 RowPitch;
    UINT Width;
    UINT Height;
} D3D12_OPAQUE_TEXTURE_ROW_MAJOR_LAYOUT_INFO;
```

#### Members

`IsRowMajor`

If true, the subresource uses row-major storage. If false, ignore the remaining fields.

`Offset`

Byte offset of the subresource from the start of the underlying allocation.

`RowPitch`

Distance in bytes between consecutive rows.

`Width`

Width in texels after plane subsampling and mip reduction.

`Height`

Height in rows after plane subsampling and mip reduction.

<a id="get-opaque-texture-row-major-layout-info"></a>

### ID3D12ResourceOpaqueTextureLayout::GetOpaqueTextureRowMajorLayoutInfo

#### Declaration

```cpp
HRESULT GetOpaqueTextureRowMajorLayoutInfo(
    UINT FirstSubresource,
    UINT NumSubresources,
    D3D12_OPAQUE_TEXTURE_ROW_MAJOR_LAYOUT_INFO* pLayoutInfo);
```

#### Behavior

Query the resource for `ID3D12ResourceOpaqueTextureLayout` using `QueryInterface`. For a texture created with `D3D12_TEXTURE_LAYOUT_UNKNOWN`, the method reports whether the implementation can identify row-major storage for each requested subresource. See [mapping opaque textures](#mapping-opaque-textures).

#### Parameters

`FirstSubresource`

Index of the first [subresource](#subresources) to inspect.

`NumSubresources`

Number of consecutive subresources. The range must be nonempty and within the texture.

`pLayoutInfo`

Output. Supply storage for `NumSubresources` [layout records](#opaque-texture-row-major-layout-info). Entry `i` describes subresource `FirstSubresource + i`.

#### Return values

The method returns `S_OK` on success, including when `IsRowMajor` is false. It returns `E_INVALIDARG` for a null output pointer, a buffer, a texture with another `Layout`, a zero count or a range extending beyond `D3D12_REQ_SUBRESOURCES`.

<a id="resource-get-heap-properties"></a>

### ID3D12Resource::GetHeapProperties

#### Declaration

```cpp
HRESULT GetHeapProperties(
    D3D12_HEAP_PROPERTIES* pHeapProperties,
    D3D12_HEAP_FLAGS* pHeapFlags);
```

#### Behavior

Retrieves the properties of the resource heap, for placed and committed resources.

#### Parameters

Either output may be omitted. This follows the public [heap description](#heap-get-desc), not hidden driver properties, and does not return a heap interface.

`pHeapProperties`

On success, receives the public backing heap properties.

`pHeapFlags`

On success, receives the public backing heap flags.

#### Return values

Returns `S_OK` for a placed or committed resource, including when both
outputs are null. A reserved resource returns `E_INVALIDARG`, even if both
outputs are omitted.

<a id="resource-queries"></a>

## Resource address queries

<a id="resource-gpu-address"></a>

### ID3D12Resource::GetGPUVirtualAddress

#### Declaration

```cpp
D3D12_GPU_VIRTUAL_ADDRESS GetGPUVirtualAddress();
```

#### Behavior

This method returns the GPU virtual address of a buffer resource.

It will return zero for all texture resources.

#### Return values

This method returns the GPU virtual address. `D3D12_GPU_VIRTUAL_ADDRESS` is a typedef'd synonym of UINT64.

Resource and backing storage lifetime must cover the GPU accesses that use the address under the [execution lifetime rules](execution.md#lifetime).

For GPU virtual addresses stored in [indirect argument records](indirect-execution.md#argument-records), the application is responsible for the addressed resource's lifetime, residency, alignment and access requirements. See [acceleration structure storage and lifetime](acceleration-structures.md#storage-and-lifetime) and [state object lifetime](state-objects.md#object-model).

<a id="capture-allocation-range"></a>
<a id="capturereplay-allocation-range-query"></a>

## Capture/replay allocation ranges and placement

<a id="recreate-at-placement"></a>

To replay a placed buffer, recreate its underlying heap at the recorded GPU virtual address and reuse the recorded `HeapOffset`. If a fixed address is also requested for the placed buffer, the resulting buffer GPU virtual address must equal that request. The [capture/replay address controls](devices-and-capabilities.md#capture-replay-address-control) configure the startup reservations and [per-thread address requests](devices-and-capabilities.md#api-id3d12devicetools-setnextallocationaddress).

<a id="api-id3d12pageabletools-getallocation"></a>

### ID3D12PageableTools::GetAllocation

#### Declaration

```cpp
HRESULT GetAllocation(
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE* pAllocation);
```

#### Behavior

Query `ID3D12PageableTools` on a resource or heap. `GetAllocation` retrieves the actual GPU virtual address range of an eligible buffer or explicit heap for [capture and replay](#recreate-at-placement).

#### Parameters

`pAllocation`

Receives the StartAddress and byte SizeInBytes of [`D3D12_GPU_VIRTUAL_ADDRESS_RANGE`](raytracing-pipelines.md#d3d12_gpu_virtual_address_range).

#### Return values

Returns `S_OK` on retrieval. Non-buffer resource queries fail (`E_FAIL` in the current validation path). The heap wrapper does not expose implicit heaps through this query.

<a id="tiled-resources"></a>

## Reserved resource tile organization

Reserved resources separate a resource's virtual address range from its physical backing. Tile mappings select 64-KB pages in heaps. They do not copy resource contents. A resource can simultaneously map tiles from multiple heaps. Changing the heap used for one mapping does not clear unrelated mappings.

[`GetResourceTiling`](#get-resource-tiling) reports how a reserved resource is divided into tiles. The application can map tiles with [UpdateTileMappings](#update-tile-mappings) or copy existing mappings with [CopyTileMappings](#copy-tile-mappings).

Heap memory must be [resident](#residency) when the GPU accesses it. Mapping a page is not a residency operation or a texture metadata initialization.

<a id="tiled-sparse-storage"></a>

### Virtual reservation and sparse mapping storage

A tile mapping identifies the physical location of a logical tile, or `NULL` for an unmapped tile. Applications can change mappings independently and need not back the entire resource at once. Tile mapping is distinct from mapping a resource for CPU access. Reserved resources cannot be mapped with [`ID3D12Resource::Map`](#resource-map).

Storage for the reserved resource itself, excluding heap memory, should be roughly proportional to the number of mapped tiles. For example, hardware can use a multilevel page table to keep page table storage proportional to the mapped area.

Assume a fully populated page table with 64-bit entries. At 128 bits per pixel, a 64 KiB tile holds 4,096 pixels. A 16,384 × 16,384 texture array with 2,048 slices needs about 1 GiB of page table storage for its most detailed mip level alone. A full mip chain adds about a third, for about 1.3 GiB of page table storage addressing about 10.6 TiB of data.

The application can reduce physical storage by mapping multiple regions to the same heap tile. For example, large black regions of an image can reuse one black tile. See [shared tiles and compatible data inheritance](#tiled-data-compatibility).

The initial contents of the page table are NULL for all entries. Applications also can't pass initial
data for the memory contents of the surface since it starts off with no memory backing.

Heaps are not resizable. Additional heaps and mapping changes provide independently allocated backing.

<a id="tiled-tiers"></a>

### Tiers and access behavior

#### Declaration

<a id="d3d12-tiled-resources-tier"></a>

```cpp
typedef enum D3D12_TILED_RESOURCES_TIER {
  D3D12_TILED_RESOURCES_TIER_NOT_SUPPORTED = 0,
  D3D12_TILED_RESOURCES_TIER_1 = 1,
  D3D12_TILED_RESOURCES_TIER_2 = 2,
  D3D12_TILED_RESOURCES_TIER_3 = 3,
  D3D12_TILED_RESOURCES_TIER_4 = 4
} D3D12_TILED_RESOURCES_TIER;
```

`D3D12_FEATURE_DATA_D3D12_OPTIONS::TiledResourcesTier` reports the supported cumulative tier. Tier 0 does not permit reserved resources, including buffers. Tier 1 supports reserved buffers and 2D textures but NULL-mapped GPU reads and writes are undefined, including possible device removal. Tier 2 adds defined [NULL read/write handling](#pipeline-access) and shader LOD clamp/mapping status instructions. Feature level 12_0 requires Tier 2 or greater. Tier 3 adds volume tiled resources. Tier 4 adds the [arrayed full mip chain](#arrayed-packed-mips) for `64KB_UNDEFINED_SWIZZLE`.

On Tier 1, only mips whose dimensions are integer multiples of the standard tile shape are guaranteed nonpacked. The first mip not satisfying that condition and all coarser mips may form an opaque packed tail. Such a resource cannot have more than one array slice. Tier 1 does not expose the tiled shader status/LOD clamp instructions. Heap buffer versus texture restrictions are defined by [heap flags](#heap-flags); updating mappings does not change heap flags.

On Tier 2 and higher, mips at least one standard tile in every dimension are guaranteed nonpacked. Smaller mips may be packed, and once one mip is packed all coarser mips in that array slice are packed.

<a id="arrayed-packed-mips"></a>

On Tiers 2 and 3, a tiled resource with more than one array slice cannot have any mip level with a dimension smaller than the corresponding standard tile extent. Tier 4 lifts this restriction for `64KB_UNDEFINED_SWIZZLE` texture arrays, allowing a full mip chain including packed levels. The restriction remains for `64KB_STANDARD_SWIZZLE`.

Format support is reported by `D3D12_FORMAT_SUPPORT2_TILED` through the [format support query](formats.md#support). Tiled resources do not support [planar formats](formats.md#planes), including planar YUV formats and the `DXGI_FORMAT_R24G8_TYPELESS` and `DXGI_FORMAT_R32G8X24_TYPELESS` families. Packed YUV formats are also unsupported.

Tiled MSAA quality levels use `D3D12_FEATURE_MULTISAMPLE_QUALITY_LEVELS` with `D3D12_MULTISAMPLE_QUALITY_LEVELS_FLAG_TILED_RESOURCE`. Support and quality levels need not equal the non-tiled case.

`D3D12_FEATURE_DATA_D3D12_OPTIONS5::SRVOnlyTiledResourceTier3` independently permits read-only volume tiled resources without full Tier 3 support. This does not permit render target, depth-stencil or unordered access flags on those volumes. Those uses require full Tier 3.

<a id="standard-tile-shapes"></a>

### Standard tile shapes

When a Tiled Resource is created, the dimensions, format element size and number of mipmaps and/or array slices (if applicable) determine
the number of tiles that would be required to back the entire surface area. For `64KB_UNDEFINED_SWIZZLE`, the pixel/byte layout within tiles is implementation-chosen. The number of pixels that fit in a tile, depending on the format element size, is fixed and identical whether using standard swizzle or not.

This means that the number of tiles that will be used by a given surface size and format element width is well defined/predictable based on the following tables.
For Resources that contain mipmaps, or cases where surface dimensions don't fill a tile, however, there are some constraints, discussed in [mipmap packing](#tiled-mipmap-packing).

See [shared tiles and compatible data inheritance](#tiled-data-compatibility).

The layout of data within a tile does not depend on where the tile is mapped in a resource overall. So, for example, a tile can be reused in different locations of a surface at once with consistent behavior in all locations.

#### Texture2D and texture arrays

Texture2D tile shapes, not counting [packed tail mips](#tiled-mipmap-packing), are:

| **Bits/Pixel (1 sample/pixel)** | **Tile Dimensions (Pixels, WxH)** |
| --- | --- |
| 8 | 256x256 |
| 16 | 256x128 |
| 32 | 128x128 |
| 64 | 128x64 |
| 128 | 64x64 |
| BC1,4 | 512x256 |
| BC2,3,5,6,7 | 256x256 |

Other format bit counts not supported with Tiled Resources: 96bpp formats, video formats, R1_UNORM, R8G8_B8G8_UNORM, G8R8_G8B8_UNORM.

| **Multisample Count** | **Divide Tile Dimensions Above by (WxH)** |
| --- | --- |
| 1 | 1x1 |
| 2 | 2x1 |
| 4 | 2x2 |
| 8 | 4x2 |
| 16 | 4x4 |

The supported sample counts and quality levels are reported by the [tiled resource multisample query](formats.md#d3d12-feature-data-multisample-quality-levels). The table specifies the shape scaling for each listed sample count; it does not assert support for that count.

Tiled Resources with sample counts larger than 1 cannot use 128bpp formats.

#### Texture3D

| **Bits/Pixel (1 sample/pixel)** | **Tile Dimensions (Pixels, WxHxD)** |
| --- | --- |
| 8 | 64x32x32 |
| 16 | 32x32x32 |
| 32 | 32x32x16 |
| 64 | 32x16x16 |
| 128 | 16x16x16 |
| BC1,4 | 128x64x16 |
| BC2,3,5,6,7 | 64x64x16 |

Other format bit counts not supported with Tiled Resources: 96bpp formats, video formats, R1_UNORM, R8G8_B8G8_UNORM, G8R8_G8B8_UNORM.

#### Buffers

A Buffer Resource is trivially divided into 64KB tiles, with some empty space in the last tile if the size is not a multiple of 64KB.

Tiling places no constraint on Structured Buffer stride.

Typed buffer views on a tiled resource don't support 96bpp formats, video formats, R1_UNORM, R8G8_B8G8_UNORM, G8R8_G8B8_UNORM.

<a id="tiled-mipmap-packing"></a>

### Standard mips and packed mip tails

The [tiled resource tier](#tiled-tiers) determines which mip levels must use standard tile shapes. An implementation can pack other levels together in an opaque mip tail.

[`GetResourceTiling`](#get-resource-tiling) reports one packed mip count and one packed tile count that apply to each array slice. Each packed tile is 64 KiB and can be mapped to a separate heap location. The layout of pixels and mip levels across these tiles is implementation-specific. Applications must map all the packed tiles of a slice or none of them. Access with a partial mapping is undefined.

[`CopyTiles`](resource-operations.md#copytiles) cannot access packed mips. Applications can use ordinary copy and rendering operations to populate packed mips and ordinary copy operations to read them.

For nonpacked mips, [`CopyTiles`](resource-operations.md#copytiles) defines an implementation-independent layout for upload buffers. The implementation can account for differences in GPU tile layout during the copy.

<a id="tiling-metadata"></a>

### Tiling metadata

<a id="d3d12-tile-shape"></a>

#### D3D12_TILE_SHAPE

##### Declaration

```cpp
typedef struct D3D12_TILE_SHAPE {
  UINT WidthInTexels;
  UINT HeightInTexels;
  UINT DepthInTexels;
} D3D12_TILE_SHAPE;
```

##### Members

`WidthInTexels`

The width in texels of the tile.

`HeightInTexels`

The height in texels of the tile.

`DepthInTexels`

The depth in texels of the tile.

##### Remarks

For buffers, one texel is one byte. For MSAA textures, tile dimensions are in pixels, not samples.

[GetResourceTiling](#get-resource-tiling) reports the full standard tile dimensions even when a nonpacked subresource is smaller than a tile.

<a id="d3d12-packed-mip-info"></a>

#### D3D12_PACKED_MIP_INFO

##### Declaration

```cpp
typedef struct D3D12_PACKED_MIP_INFO {
  UINT8 NumStandardMips;
  UINT8 NumPackedMips;
  UINT  NumTilesForPackedMips;
  UINT  StartTileIndexInOverallResource;
} D3D12_PACKED_MIP_INFO;
```

##### Members

`NumStandardMips`

The number of standard mipmaps in the tiled resource, counted per array slice for texture arrays.

`NumPackedMips`

The number of packed mipmaps in the tiled resource.

This number starts from the least detailed mipmap (either sharing tiles or using non standard tile layout). This number is 0 if no such packing is in the resource. For array surfaces, this value is the number of mipmaps that are packed for a given array slice where each array slice repeats the same packing.

See [tiled resource tiers](#tiled-tiers) for the mip levels eligible for packing.

`NumTilesForPackedMips`

The number of tiles for the packed mipmaps in the tiled resource.

If there is no packing, this value is meaningless and is set to 0. Otherwise, it is set to the number of tiles that are needed to represent the set of packed mipmaps. The pixel layout within the packed mipmaps is hardware specific. If apps define only partial mappings for the set of tiles in packed mipmaps, read and write behavior is vendor specific and undefined. For arrays, this value is the number of tiles needed for the packed mipmaps of each array slice.

`StartTileIndexInOverallResource`

If `NumPackedMips` is 0, this value is unused and set to 0. Otherwise it is the index of the first packed tile in the resource, and 0 means the entire resource is packed. For an array, the index is relative to the start of the first slice. The same offset applies within each slice. The number of tiles per slice is the total tile count divided by the array size.

##### Remarks

This structure is used by the [GetResourceTiling](resources.md#get-resource-tiling) method.

<a id="d3d12-subresource-tiling"></a>

#### D3D12_SUBRESOURCE_TILING

##### Declaration

```cpp
typedef struct D3D12_SUBRESOURCE_TILING {
  UINT   WidthInTiles;
  UINT16 HeightInTiles;
  UINT16 DepthInTiles;
  UINT   StartTileIndexInOverallResource;
} D3D12_SUBRESOURCE_TILING;
```

##### Members

`WidthInTiles`

The width in tiles of the subresource.

`HeightInTiles`

The height in tiles of the subresource.

`DepthInTiles`

The depth in tiles of the subresource.

`StartTileIndexInOverallResource`

The index of the tile in the overall tiled subresource to start with.

##### Remarks

This structure is used by the [GetResourceTiling](resources.md#get-resource-tiling) method.

<a id="get-resource-tiling"></a>

### ID3D12Device::GetResourceTiling

#### Declaration

```cpp
void GetResourceTiling(
    ID3D12Resource *pTiledResource,
    UINT *pNumTilesForEntireResource,
    D3D12_PACKED_MIP_INFO *pPackedMipDesc,
    D3D12_TILE_SHAPE *pStandardTileShapeForNonPackedMips,
    UINT *pNumSubresourceTilings,
    UINT FirstSubresourceTilingToGet,
    D3D12_SUBRESOURCE_TILING *pSubresourceTilingsForNonPackedMips
    );
```

#### Behavior

Reports how a tiled resource is divided into tiles.

#### Parameters

[`pTiledResource`](#resource-storage)

[in] The tiled resource to query.

`pNumTilesForEntireResource`

[out, optional] Receives the number of tiles needed to store the entire tiled resource.

[`pPackedMipDesc`](resources.md#d3d12-packed-mip-info)

[out, optional] Receives information about how the tiled resource's mipmaps are packed.

[`pStandardTileShapeForNonPackedMips`](resources.md#d3d12-tile-shape)

[out, optional] Receives the standard tile shape for nonpacked mip levels. If the entire resource is packed, `GetResourceTiling` sets all three members to zero.

`pNumSubresourceTilings`

[in, out, optional] On input, the capacity of `pSubresourceTilingsForNonPackedMips` in entries. On output, the number of entries written, limited to the number of subresources remaining from `FirstSubresourceTilingToGet`. If `pNumSubresourceTilings` is null or the input count is zero, the method ignores `FirstSubresourceTilingToGet` and writes no array entries.

`FirstSubresourceTilingToGet`

[in] The index of the first subresource whose tiling is requested. When requesting entries, the application must specify a valid subresource index.

[`pSubresourceTilingsForNonPackedMips`](resources.md#d3d12-subresource-tiling)

[out] The application supplies space for the requested number of entries. Each entry describes one subresource, starting at `FirstSubresourceTilingToGet`. For a packed mip, `GetResourceTiling` sets `StartTileIndexInOverallResource` to `D3D12_PACKED_TILE` (`0xffffffff`) and the other members to zero. Use `pPackedMipDesc` for the packing information.

#### Return values

None

#### Operation requirements

To determine the heap space required for [CreatePlacedResource](resources.md#create-placed-resource), use [GetResourceAllocationInfo](resources.md#allocation-info) instead of `GetResourceTiling`.

<a id="tile-types"></a>

### Tile coordinates and regions

<a id="d3d12-tiled-resource-coordinate"></a>

#### D3D12_TILED_RESOURCE_COORDINATE

##### Declaration

```cpp
typedef struct D3D12_TILED_RESOURCE_COORDINATE {
  UINT X;
  UINT Y;
  UINT Z;
  UINT Subresource;
} D3D12_TILED_RESOURCE_COORDINATE;
```

`X`, `Y` and `Z` are measured in tiles.

##### Members

`X`

The x-coordinate of the tiled resource.

`Y`

The y-coordinate of the tiled resource.

`Z`

The z-coordinate of the tiled resource.

`Subresource`

The index of the subresource for the tiled resource.

A subresource value identifying any packed mipmap refers to the packed-mip region of that array slice. Additionally, the X coordinate is used to indicate a tile within the packed mip region, rather than a logical region of a single subresource. The Y and Z coordinates must be zero.

##### Remarks

This structure is used by the [CopyTiles](resource-operations.md#copytiles), [CopyTileMappings](resources.md#copy-tile-mappings) and [UpdateTileMappings](resources.md#update-tile-mappings) methods.

<a id="d3d12-tile-region-size"></a>

#### D3D12_TILE_REGION_SIZE

##### Declaration

```cpp
typedef struct D3D12_TILE_REGION_SIZE {
  UINT   NumTiles;
  BOOL   UseBox;
  UINT   Width;
  UINT16 Height;
  UINT16 Depth;
} D3D12_TILE_REGION_SIZE;
```

A separate [D3D12_TILED_RESOURCE_COORDINATE](#d3d12-tiled-resource-coordinate) specifies the starting tile. The entire region must fit within the resource.

##### Members

`NumTiles`

The number of tiles in the tiled region. If `UseBox` is `TRUE`, `NumTiles` must equal `Width * Height * Depth`. The product must fit in a `UINT`.

<a id="tile-box-requirements"></a>

`UseBox`

If `UseBox` is `TRUE`, the runtime uses `Width`, `Height` and `Depth` to define the box. Within the box, X varies fastest, then Y, then Z. A box cannot span mip levels.

If `UseBox` is `FALSE`, the runtime ignores `Width`, `Height` and `Depth`. It traverses `NumTiles` tiles across X, then Y, then Z, continuing in subresource order.

If the region includes packed mips, `UseBox` must be `FALSE`.

`Width`

The width of the tiled region, in tiles. Used for buffers, 2D textures and 3D textures.

`Height`

The height of the tiled region, in tiles. Used for 2D and 3D textures.

`Depth`

For a 3D texture, the depth of the box in tiles. For a texture array, the number of consecutive array slices at the same mip level.

##### Remarks

This structure is used by the [CopyTiles](resource-operations.md#copytiles), [CopyTileMappings](resources.md#copy-tile-mappings) and [UpdateTileMappings](resources.md#update-tile-mappings) methods.

<a id="tiled-volume-examples"></a>

#### Three-dimensional traversal examples

See [tile coordinates and regions](#tile-types) for the traversal order. In the diagrams below, dark gray represents NULL tiles.

##### Texture 3D tiled resource default mapping (most-detailed mip)

![default mapping of a tiled 3-dimensional resource](images/tiled-vtr-tex3d-default-1.png)

##### Texture 3D tiled resource default mapping (second-most-detailed mip)

![shows the second-most-detailed mip](images/tiled-vtr-tex3d-default-2.png)

##### Texture 3D tiled resource (most-detailed mip)

```cpp
D3D12_TILED_RESOURCE_COORDINATE trCoord{};
trCoord.X = 1;
trCoord.Y = 0;
trCoord.Z = 0;
trCoord.Subresource = 0;

D3D12_TILE_REGION_SIZE trSize{};
trSize.UseBox = false;
trSize.NumTiles = 63;
```

![most-detailed mip for a three dimensional texture](images/tiled-vtr-tex3d-default-1b.png)

##### Texture 3D tiled resource (second-most-detailed mip)

```cpp
D3D12_TILED_RESOURCE_COORDINATE trCoord{};
trCoord.X = 1;
trCoord.Y = 0;
trCoord.Z = 0;
trCoord.Subresource = 1;

D3D12_TILE_REGION_SIZE trSize{};
trSize.UseBox = false;
trSize.NumTiles = 6;
```

![second-most-detailed mip for a three-dimensional texture](images/tiled-vtr-tex3d-default-2b.png)

##### Texture 3D tiled resource (offset box)

The following code selects a 3-by-3-by-3 box of tiles.

```cpp
D3D12_TILED_RESOURCE_COORDINATE trCoord{};
trCoord.X = 1;
trCoord.Y = 1;
trCoord.Z = 1;
trCoord.Subresource = 0;

D3D12_TILE_REGION_SIZE trSize{};
trSize.UseBox = true;
trSize.NumTiles = 27;
trSize.Width = 3;
trSize.Height = 3;
trSize.Depth = 3;
```

![a three-by-three-by-three tile box](images/tiled-vtr-tex3d-single.png)

##### Texture 3D tiled resource (uniform box)

```cpp
D3D12_TILED_RESOURCE_COORDINATE trCoord{};
trCoord.X = 0;
trCoord.Y = 1;
trCoord.Z = 0;
trCoord.Subresource = 0;

D3D12_TILE_REGION_SIZE trSize{};
trSize.UseBox = true;
trSize.NumTiles = 27;
trSize.Width = 3;
trSize.Height = 3;
trSize.Depth = 3;
```

![a uniform box](images/tiled-vtr-tex3d-uniform.png)

<a id="d3d12-tile-range-flags"></a>

#### D3D12_TILE_RANGE_FLAGS

##### Declaration

```cpp
typedef enum D3D12_TILE_RANGE_FLAGS {
  D3D12_TILE_RANGE_FLAG_NONE = 0,
  D3D12_TILE_RANGE_FLAG_NULL = 1,
  D3D12_TILE_RANGE_FLAG_SKIP = 2,
  D3D12_TILE_RANGE_FLAG_REUSE_SINGLE_TILE = 4
} D3D12_TILE_RANGE_FLAGS;
```

##### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_TILE_RANGE_FLAG_NONE` | Map consecutive heap tiles. |
| `D3D12_TILE_RANGE_FLAG_NULL` | Unmap the tiles. |
| `D3D12_TILE_RANGE_FLAG_SKIP` | Leave the mappings unchanged. |
| `D3D12_TILE_RANGE_FLAG_REUSE_SINGLE_TILE` | Map every tile in the range to the same heap tile. |

##### Remarks

Use these flags with [ID3D12CommandQueue::UpdateTileMappings](resources.md#update-tile-mappings).

Each range must specify a single interpretation. Undeclared flag bits are not valid application flags.

<a id="d3d12-tile-mapping-flags"></a>

#### D3D12_TILE_MAPPING_FLAGS

##### Declaration

```cpp
typedef enum D3D12_TILE_MAPPING_FLAGS {
  D3D12_TILE_MAPPING_FLAG_NONE = 0,
  D3D12_TILE_MAPPING_FLAG_NO_HAZARD = 0x1
} D3D12_TILE_MAPPING_FLAGS;
```

##### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_TILE_MAPPING_FLAG_NONE` | No tile-mapping flags are specified. |
| `D3D12_TILE_MAPPING_FLAG_NO_HAZARD` | Unsupported, do not use. |

##### Remarks

This enum is used by the following methods:

- [CopyTileMappings](resources.md#copy-tile-mappings)
- [UpdateTileMappings](resources.md#update-tile-mappings)

<a id="update-tile-mappings"></a>

### ID3D12CommandQueue::UpdateTileMappings

#### Declaration

```cpp
void UpdateTileMappings(
    ID3D12Resource *pResource,
    UINT NumResourceRegions,
    const D3D12_TILED_RESOURCE_COORDINATE *pResourceRegionStartCoordinates,
    const D3D12_TILE_REGION_SIZE *pResourceRegionSizes,
    ID3D12Heap *pHeap,
    UINT NumRanges,
    const D3D12_TILE_RANGE_FLAGS *pRangeFlags,
    const UINT *pHeapRangeStartOffsets,
    const UINT *pRangeTileCounts,
    D3D12_TILE_MAPPING_FLAGS Flags
    );
```

#### Behavior

Updates mappings of tile locations in reserved resources to memory locations in a resource heap.

Each call specifies at least one [resource region](#tile-types) and at least one [tile range](#d3d12-tile-range-flags).

#### Parameters

`pResource`

[in] A pointer to the reserved resource.

`NumResourceRegions`

The number of reserved resource regions.

[`pResourceRegionStartCoordinates`](#d3d12-tiled-resource-coordinate)

[in, optional] The starting coordinates of each of the `NumResourceRegions` regions. If this array is null, `NumResourceRegions` must be 1 and the region starts at (0, 0, 0) in subresource 0.

[`pResourceRegionSizes`](#d3d12-tile-region-size)

[in, optional] The size of each of the `NumResourceRegions` regions. Each region must contain at least one tile. If this array is null, each supplied starting coordinate selects one tile. If both region arrays are null, the update covers the entire resource, including all mip levels and array slices.

`pHeap`

[in, optional] A pointer to the resource heap. All heap tiles used by the update must lie within this heap. If `pHeap` is null, every range must specify `D3D12_TILE_RANGE_FLAG_NULL` or `D3D12_TILE_RANGE_FLAG_SKIP`.

`NumRanges`

The number of tile ranges.

[`pRangeFlags`](#d3d12-tile-range-flags)

[in, optional] One flag for each of the `NumRanges` ranges. If this array is null, every range uses `D3D12_TILE_RANGE_FLAG_NONE`.

`pHeapRangeStartOffsets`

[in, optional] An array of offsets into the resource heap. These are 0-based tile offsets, counting in tiles (not bytes).

Each of the `NumRanges` offsets identifies the first heap tile of a consecutive range or the single tile to reuse. Offsets can appear in any order and default to zero if the array is null. The runtime ignores offsets for `NULL` and `SKIP` ranges.

`pRangeTileCounts`

[in, optional] An array of values that specify the number of tiles in each tile range. The *NumRanges* parameter specifies the number of values in the array.

If this array is null and `NumRanges` is 1, the range covers all selected resource tiles. If this array is null and `NumRanges` is greater than 1, each range covers one tile.

`Flags`

A combination of [D3D12_TILE_MAPPING_FLAGS](resources.md#d3d12-tile-mapping-flags) values that are combined by using a bitwise OR operation.

#### Return values

None

#### Operation requirements

`UpdateTileMappings` processes both regions and ranges in array order. A range can span several regions, and a region can contain several ranges. The total tile counts must match, including skipped and unmapped tiles. Where regions overlap, later updates overwrite earlier updates.

<a id="tile-mapping-queue-requirements"></a>

Direct, compute and copy queues support `UpdateTileMappings` and [`CopyTileMappings`](#copy-tile-mappings). Mapping changes take effect in queue order. The application must [synchronize other queues](execution.md#queue-waits) before they use the new mappings.

The application can reuse the input arrays when the method returns. The [lifetime](#resource-heap-ownership) and [residency](#resident-objects) requirements apply until the GPU finishes using the resource and heap.

See [shared tiles and compatible data inheritance](#tiled-data-compatibility) for aliasing and initialization requirements.

#### Examples

Clearing an entire surface's mappings to NULL:

```cpp
// - NULL for pResourceRegionStartCoordinates and pResourceRegionSizes defaults to the entire resource
// - NULL for pHeapRangeStartOffsets since it isn't needed for mapping tiles to NULL
// - NULL for pRangeTileCounts when NumRanges is 1 defaults to the same number of tiles as the resource region (which is
//   the entire surface in this case)
//
D3D12_TILE_RANGE_FLAGS RangeFlags = D3D12_TILE_RANGE_FLAG_NULL;
pCommandQueue->UpdateTileMappings(pResource, 1, NULL, NULL, NULL, 1, &RangeFlags, NULL, NULL, D3D12_TILE_MAPPING_FLAG_NONE);

```

Mapping a region of tiles to a single tile:

```cpp
// - This maps a 2x3 tile region at tile offset (1,1) in a resource to tile [12] in a heap
//
D3D12_TILED_RESOURCE_COORDINATE TRC{};
TRC.X = 1;
TRC.Y = 1;
TRC.Z = 0;
TRC.Subresource = 0;

D3D12_TILE_REGION_SIZE TRS{};
TRS.UseBox = TRUE;
TRS.Width = 2;
TRS.Height = 3;
TRS.Depth = 1;
TRS.NumTiles = TRS.Width * TRS.Height * TRS.Depth;

D3D12_TILE_RANGE_FLAGS RangeFlags = D3D12_TILE_RANGE_FLAG_REUSE_SINGLE_TILE;
UINT StartOffset = 12;

pCommandQueue->UpdateTileMappings(pResource,1,&TRC,&TRS,pHeap,1,&RangeFlags,&StartOffset,NULL,D3D12_TILE_MAPPING_FLAG_NONE);

```

Defining mappings for a set of disjoint individual tiles:

```cpp
// - This can also be accomplished in multiple calls.
//   A single call to define multiple mapping updates can reduce CPU call overhead slightly,
//   at the cost of having to pass arrays as parameters.
// - Passing NULL for pResourceRegionSizes defaults to each region in the resource
//   being a single tile.  So all that is needed are the coordinates of each one.
// - Passing NULL for pRangeFlags defaults to no flags (since none are needed in this case)
// - Passing nullptr for pRangeTileCounts defaults each heap range to one tile.
//
D3D12_TILED_RESOURCE_COORDINATE TRC[3]{};
UINT StartOffsets[3];
UINT NumSingleTiles = 3;
TRC[0].X = 1;
TRC[0].Y = 1;
TRC[0].Subresource = 0;

StartOffsets[0] = 1;
TRC[1].X = 4;
TRC[1].Y = 7;
TRC[1].Subresource = 0;
StartOffsets[1] = 4;

TRC[2].X = 2;
TRC[2].Y = 3;
TRC[2].Subresource = 0;
StartOffsets[2] = 7;

pCommandQueue->UpdateTileMappings(pResource,NumSingleTiles,TRC,NULL,pHeap,NumSingleTiles,NULL,StartOffsets,
nullptr,D3D12_TILE_MAPPING_FLAG_NONE);

```

Complex example - defining mappings for regions with some skips, some NULL mappings.

```cpp
// - This complex example hard codes the parameter arrays, whereas in practice the
//   application would likely configure the parameters programmatically or in a data driven way.
// - Suppose we have 3 regions in a resource to configure mappings for, 2x3 at coordinate (1,1),
//   3x3 at coordinate (4,7), and 7x1 at coordinate (20,30)
// - The tiles in the regions are walked from first to last, in X then Y then Z order,
//   while stepping forward through the specified Tile Ranges to determine each mapping.
//   In this example, 22 tile mappings need to be defined.
// - Suppose we want the first 3 tiles to be mapped to a contiguous range in the heap starting at
//   heap location [9], the next 8 to be skipped (left unchanged), the next 2 to map to NULL,
//   the next 5 to share a single tile (heap location [17]) and the remaining
//   4 tiles to each map to unique heap locations, [2], [9], [4] and [17]:
//
D3D12_TILED_RESOURCE_COORDINATE TRC[3]{};
D3D12_TILE_REGION_SIZE TRS[3]{};
UINT NumRegions = 3;

TRC[0].X = 1;
TRC[0].Y = 1;
TRC[0].Subresource = 0;
TRS[0].UseBox = TRUE;
TRS[0].Depth = 1;
TRS[0].Width = 2;
TRS[0].Height = 3;
TRS[0].NumTiles = TRS[0].Width * TRS[0].Height;

TRC[1].X = 4;
TRC[1].Y = 7;
TRC[1].Subresource = 0;
TRS[1].UseBox = TRUE;
TRS[1].Depth = 1;
TRS[1].Width = 3;
TRS[1].Height = 3;
TRS[1].NumTiles = TRS[1].Width * TRS[1].Height;

TRC[2].X = 20;
TRC[2].Y = 30;
TRC[2].Subresource = 0;
TRS[2].UseBox = TRUE;
TRS[2].Depth = 1;
TRS[2].Width = 7;
TRS[2].Height = 1;
TRS[2].NumTiles = TRS[2].Width * TRS[2].Height;

UINT NumRanges = 8;
D3D12_TILE_RANGE_FLAGS RangeFlags[8];
UINT HeapRangeStartOffsets[8];
UINT RangeTileCounts[8];

RangeFlags[0] = D3D12_TILE_RANGE_FLAG_NONE;
HeapRangeStartOffsets[0] = 9;
RangeTileCounts[0] = 3;

RangeFlags[1] = D3D12_TILE_RANGE_FLAG_SKIP;
HeapRangeStartOffsets[1] = 0; // offset is ignored for skip mappings
RangeTileCounts[1] = 8;

RangeFlags[2] = D3D12_TILE_RANGE_FLAG_NULL;
HeapRangeStartOffsets[2] = 0; // offset is ignored for NULL mappings
RangeTileCounts[2] = 2;

RangeFlags[3] = D3D12_TILE_RANGE_FLAG_REUSE_SINGLE_TILE;
HeapRangeStartOffsets[3] = 17;
RangeTileCounts[3] = 5;

RangeFlags[4] = D3D12_TILE_RANGE_FLAG_NONE;
HeapRangeStartOffsets[4] = 2;
RangeTileCounts[4] = 1;

RangeFlags[5] = D3D12_TILE_RANGE_FLAG_NONE;
HeapRangeStartOffsets[5] = 9;
RangeTileCounts[5] = 1;

RangeFlags[6] = D3D12_TILE_RANGE_FLAG_NONE;
HeapRangeStartOffsets[6] = 4;
RangeTileCounts[6] = 1;

RangeFlags[7] = D3D12_TILE_RANGE_FLAG_NONE;
HeapRangeStartOffsets[7] = 17;
RangeTileCounts[7] = 1;

pCommandQueue->UpdateTileMappings(pResource,NumRegions,TRC,TRS,pHeap,NumRanges,RangeFlags,
HeapRangeStartOffsets,RangeTileCounts,D3D12_TILE_MAPPING_FLAG_NONE);

```

<a id="copy-tile-mappings"></a>

### ID3D12CommandQueue::CopyTileMappings

#### Declaration

```cpp
void CopyTileMappings(
    ID3D12Resource *pDstResource,
    const D3D12_TILED_RESOURCE_COORDINATE *pDstRegionStartCoordinate,
    ID3D12Resource *pSrcResource,
    const D3D12_TILED_RESOURCE_COORDINATE *pSrcRegionStartCoordinate,
    const D3D12_TILE_REGION_SIZE *pRegionSize,
    D3D12_TILE_MAPPING_FLAGS Flags
    );
```

#### Behavior

Copies mappings from a source reserved resource to a destination reserved resource.

For each mapped source tile, `CopyTileMappings` maps the corresponding destination tile to the same heap tile. For each unmapped source tile, it unmaps the corresponding destination tile. The method copies no tile contents.

#### Parameters

`pDstResource`

A pointer to the destination reserved resource.

`pDstRegionStartCoordinate`

A pointer to a [D3D12_TILED_RESOURCE_COORDINATE](resources.md#d3d12-tiled-resource-coordinate) structure that describes the starting coordinates of the destination reserved resource.

`pSrcResource`

A pointer to the source reserved resource.

`pSrcRegionStartCoordinate`

A pointer to a [D3D12_TILED_RESOURCE_COORDINATE](resources.md#d3d12-tiled-resource-coordinate) structure that describes the starting coordinates of the source reserved resource.

[`pRegionSize`](#d3d12-tile-region-size)

[in] The size and traversal order of both the source and destination regions.

`Flags`

One member of [D3D12_TILE_MAPPING_FLAGS](resources.md#d3d12-tile-mapping-flags).

#### Return values

None

#### Operation requirements

The destination and the source regions must each entirely fit in their resource or behavior is undefined and the debug layer will emit an error.

The source and destination regions can overlap; the result of the copy in this situation is as if the source was saved to a temporary location and from there written to the destination.

Mappings outside the destination region remain unchanged, even when the copied mappings refer to a different heap.

See [queue ordering and lifetime requirements for tile mappings](#tile-mapping-queue-requirements).

<a id="pipeline-access"></a>

### Pipeline access

Tiled Resources can be used in Shader Resource Views, Render Target Views, Depth Stencil Views and Unordered Access Views, as well
as some bindpoints where Views aren't used, such as Vertex Buffer bindings. Copy\* operations also work on Tiled Resources.

If multiple tile coordinates in one or more views are bound to the same memory location, reads and writes from different paths to the same memory will occur in
a nondeterministic/nonrepeatable order of memory accesses.

If all tiles behind a memory access footprint from a shader are mapped to unique tiles, behavior is identical on all implementations to the surface having the same memory contents in a non-tiled fashion.

#### Shader resource views

Behavior for SRV reads that involve non-mapped tiles depends on the level of hardware support - see [tiled resource read requirements](#tiled-tiers). The following summarizes Tier 2 and higher read behavior.

Consider a texture filter operation that reads from a set of texels in an SRV. Texels that fall on non-mapped tiles contribute 0 in all non-missing components of the format, and the
[default for missing components](formats.md#missing-components), into the overall filter operation
alongside contributions from mapped texels. The texels are all weighted and combined together independent of whether the data came from mapped or non-mapped tiles.

**Compatibility:** Some first generation Tier 2 level hardware does not meet this spec requirement and returns the 0 with defaults described above as the overall filter result if ANY texels (with nonzero weight) fall on non-mapped tiles.
Other hardware must include all nonzero-weight texels in the filter.

See [shader mapping status feedback](common-shader-internals.md#mapping-feedback), [min/max reduction filtering](common-shader-internals.md#minmax-filtering), and [sampler feedback](common-shader-internals.md#sampler-feedback).

#### Unordered access views

Behavior of UAV reads and writes depends on the level of hardware support. See [tiled resource read and write requirements](#tiled-tiers).

For accesses to unmapped tiles on Tier 2 and higher (subject to the cache qualification below):

Shader operations that read from a non-mapped tile in a UAV return 0 in all non-missing components of the format, and the
[default for missing components](formats.md#missing-components).

Shader operations that attempt to write to a non-mapped tile cause nothing to be written to the non-mapped area (while writes to mapped area
proceed). This ideal definition for write handling is not required by Tier 2 - writes to non-mapped tiles may end up in a cache that subsequent reads could pick up.

Suppose an Unordered Access View on a Tiled Resource has duplicate tile mappings in its area or with other resources bound to the pipeline. Ordering of accesses to these duplicated tiles is
undefined if performed by different threads, just as any ordering of memory access to UAVs in general is unordered.

#### Depth-stencil views

Behavior of DSV reads and writes depends on the level of hardware support. See [tiled resource read and write requirements](#tiled-tiers).

For accesses to unmapped tiles on Tier 2 and higher (subject to the cache qualification below):

If a tile is not mapped in the DepthStencilView, the return value from reading depth is 0, which is then fed into whatever operation(s) are configured for the depth read value. Writes to the missing depth tile are dropped.
This ideal definition for write handling is not required by Tier 2 - writes to non-mapped tiles may end up in a cache that subsequent reads could pick up.

#### Render target views

Behavior of RTV reads and writes depends on the level of hardware support. See [tiled resource read and write requirements](#tiled-tiers).

On all implementations it is valid for different RTVs (and DSV) bound simultaneously to have different areas mapped vs non-mapped and have different sized surface formats (which means different tile shapes).

For accesses to unmapped tiles on Tier 2 and higher (subject to the cache qualification below):

Reads from unmapped tiles in RenderTargetViews return 0 in all non-missing components of the format, and the [default for missing components](formats.md#missing-components).
Writes to unmapped tiles in RenderTargetViews are dropped. This ideal definition for write handling is not required - writes to non-mapped tiles may end up in a cache that subsequent reads could pick up.

<a id="tiled-data-compatibility"></a>

### Shared tiles and compatible data inheritance

Multiple reserved resources can map tiles to the same heap tile. To inherit data written through one mapping, the other mapping must be compatible with it. Reading or rendering through an incompatible mapping produces undefined results unless the application first initializes the memory with new data.

Separate devices or processes can [share the heap](sharing-and-interoperability.md#shared-objects). Each creates its own reserved resources and tile mappings.

When switching between resources that map the same heap tiles, follow the [enhanced aliasing rules](synchronization.md#enhanced-aliasing) or the [legacy aliasing and data inheritance rules](synchronization.md#legacy-aliasing). With legacy barriers, reserved textures must be in `COMMON` to inherit data. This state is also required for per-tile inheritance through `64KB_UNDEFINED_SWIZZLE` or `64KB_STANDARD_SWIZZLE`.

#### Data compatibility

In general, resources that inherit tile data must have the same dimensions, compatible formats and matching `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET` and `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` flags. Formats with the same typeless parent are compatible. For example, `R8G8B8A8_UNORM` and `R8G8B8A8_UINT` are compatible with each other but not with `R16G16_UNORM`.

If none of the resources has either flag, textures of the same type (for example, `Texture2D`) and format can share tile data even when their sizes differ. Some different formats are also compatible:

- Some block-compressed formats are compatible with uncompressed formats that have 16 or 32 bits per component and an element the size of a compressed block. One example is `BC6H` and `R32G32B32A32`.
- Many 32 bit per element formats can be aliased with `R32_*` as well (`R10G10B10A2_*`, `R8G8B8A8_*`, `B8G8R8A8_*`, `B8G8R8X8_*`, `R16G16_*`).

Sharing between packed and non-packed tiles is fine if the formats are compatible and the tiles are filled with solid color.

A tile whose bits are all zero can be used with any format that interprets those bits as zero, regardless of layout. For example, a tile filled with zero bits as `R8_UNORM` reads as `(0.0f, 0.0f)` in `R32G32_FLOAT`. If the resources have neither flag and are otherwise incompatible, only all-zero tiles can be inherited. Each format decodes the zero bits according to its own encoding.

#### Rendering through shared mappings

Render target and depth/stencil metadata can be local to a mapping. Even when the formats and layouts are compatible, another mapping of the same heap tile may not see the rendered data correctly. This applies even if the other mapping is outside the render area.

Before rendering to a tile whose mapping changed or whose contents changed through another mapping, the application must initialize the affected metadata. A clear or copy must cover the entire affected tile. With enhanced barriers, the application can also [discard the full subresource](synchronization.md#enhanced-aliasing) when the discard requirements are met.

To preserve rendered data for use through another mapping, the application can copy it from the rendered mapping to [nonoverlapping temporary storage](resource-operations.md#copy-self-and-alias), then copy it back through the other mapping. If a clear is required, perform it between the copies. [`CopyTiles`](resource-operations.md#copytiles) can be used only for [nonpacked mips](#tiled-mipmap-packing).

If multiple tiles within the render area map to the same heap tile, rendering results are undefined for those tiles.

<a id="residency"></a>

## Residency and memory budgets

D3D12's heap eviction interface gives applications the ability to reduce their memory footprint by evicting without actually destroying the heap. The application can then "make the heap resident" again to make it available for rendering.

The graphics kernel sets a video memory budget for each process to limit thrashing. Budgets are generally large when memory pressure is low. As pressure increases, the kernel reduces budgets and gives the Desktop Window Manager (DWM) and foreground application priority over background applications.

Windows' DirectX Graphics Infrastructure (DXGI) provides two means of allowing applications to monitor their memory usage: `QueryVideoMemoryInfo` and `RegisterVideoMemoryBudgetChangeNotificationEvent`.

`QueryVideoMemoryInfo` is a way for the application to poll the graphics kernel for information about how much memory they are using, how much video memory their process is budgeted, and information about video memory reservation.

In contrast to the polling method, `RegisterVideoMemoryBudgetChangeNotificationEvent` allows the application to map an event object to budget changes, allowing the graphics kernel to inform the application when their budget changes. This notification should be combined with the use of `QueryVideoMemoryInfo` (after the event is signaled) to refresh the application's view of video memory.

```cpp
typedef enum DXGI_MEMORY_SEGMENT_GROUP
{
    // Local to the video adapter; fastest available memory to the GPU.
    // Applications should target this group as their working-set size.
    DXGI_MEMORY_SEGMENT_GROUP_LOCAL     = 0,
    // Non-local to the video adapter; may have slower performance than LOCAL.
    DXGI_MEMORY_SEGMENT_GROUP_NON_LOCAL = 1
} DXGI_MEMORY_SEGMENT_GROUP;

typedef struct DXGI_QUERY_VIDEO_MEMORY_INFO
{
    // OS-provided video-memory budget, in bytes, that the application
    // should target. Exceeding Budget may incur stuttering or performance
    // penalties as the OS gives other applications fair use of video memory.
    UINT64 Budget;
    // Application's current video-memory usage, in bytes.
    UINT64 CurrentUsage;
    // Bytes the application has available to reserve via
    // IDXGIAdapter3::SetVideoMemoryReservation.
    UINT64 AvailableForReservation;
    // Bytes reserved by the application. The OS uses this as a hint for
    // the application's minimum working set; the application should ensure
    // its usage can be trimmed to this amount.
    UINT64 CurrentReservation;
} DXGI_QUERY_VIDEO_MEMORY_INFO;
```

The residency budget is not a guarantee that an allocation will succeed, nor is it an unconditional prohibition on allocations above the budget. `D3D12_RESIDENCY_FLAG_DENY_OVERBUDGET` selects the stricter queued-residency policy.

<a id="residency-placement"></a>

### Residency and physical memory placement

An object is considered to be *resident* when it is accessible by the GPU.

On a discrete adapter, a heap can be resident in local video memory or in GPU-accessible system memory. When local memory is under pressure, the Windows video memory manager (VidMM) can move eligible allocations from video memory to system memory (*demotion*). As space becomes available, VidMM can move them back (*promotion*). On a UMA adapter, system memory is the only [memory pool](#memory-pools).

A demoted allocation remains accessible to the GPU, typically at lower bandwidth. Demotion leaves the heap's [residency reference count](#resident-objects) unchanged. By contrast, releasing the last residency reference with [`Evict`](#evict) requires the application to make the heap resident again before the GPU accesses it.

Some allocations require local memory. For example, an L1 heap created with `D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS` and visible to a node other than the creation node must stay in L1 while resident to support peer-to-peer shader atomics.

<a id="backing-storage-ownership"></a>
<a id="resident-objects"></a>

### Residency ownership

Only the following `ID3D12Pageable` objects support application-controlled residency:

| Object | Memory owner |
|---|---|
| `ID3D12Heap` | Explicit heap backing |
| Committed `ID3D12Resource` | Its implicit heap |
| `ID3D12DescriptorHeap` | Descriptor storage |
| `ID3D12QueryHeap` | Query storage |
| `ID3D12VideoDecoder` | Decoder backing allocations |
| `ID3D12VideoProcessor` | Processor backing allocations |
| `ID3D12VideoDecoderHeap` | Decoder heap backing allocations |
| `ID3D12VideoMotionEstimator` | Motion estimator backing allocations |
| `ID3D12VideoMotionVectorHeap` | Motion vector backing allocations |
| `ID3D12VideoExtensionCommand` | Extension command backing allocations |
| `ID3D12VideoEncoder` | Encoder backing allocations |
| `ID3D12VideoEncoderHeap` | Encoder heap backing allocations |

For a placed resource, the application manages residency of the heap that contains it. For a reserved resource, the application manages residency of each heap to which its tiles are mapped.

`MakeResident` acquires a residency reference and `Evict` releases one; eviction becomes possible when the residency reference count reaches zero. Objects created resident have an initial residency reference; `D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT` omits that initial residency.

`EnqueueMakeResident` acquires the same residency reference as `MakeResident`. Its asynchronous completion fence does not replace the matching `Evict` operation.

Applications must use fences to prevent GPU access to nonresident objects. When making an object resident, the application must order GPU access after [MakeResident](#make-resident) succeeds or after the [EnqueueMakeResident completion signal](#enqueue-make-resident). Applications must wait until the GPU finishes the accesses that require residency before calling [Evict](#evict).

Evicted objects still consume the same GPU virtual address and same amount of GPU virtual address space. Therefore, resource descriptors and other GPU virtual address references are not invalidated after [Evict](#evict).

In D3D12, applications must tightly understand all GPU-accessible memory lifespans, including residency. The resource binding model enables applications to build large descriptor heaps for resources. Some entries can refer to resources/ heaps that are no longer alive or resident. The application must ensure such entries are not referenced to keep the application running normally.

<a id="make-resident"></a>

### ID3D12Device::MakeResident

#### Declaration

```cpp
HRESULT MakeResident(
    UINT NumObjects,
    ID3D12Pageable* const* ppObjects);
```

#### Behavior

Makes objects resident for the device.

#### Parameters

`NumObjects`

The number of objects in the *ppObjects* array to make resident for the device.

`ppObjects`

A pointer to a memory block that contains an array of [ID3D12Pageable](#residency) interface pointers for the objects.

Eligible objects are defined in [Residency ownership](#resident-objects).

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Allocation and paging

**MakeResident** and [Evict](#evict) can help applications manage the residency budget on many adapters. **MakeResident** explicitly pages-in data and, then, precludes page-out so the GPU can access the data. **Evict** enables page-out.

Applications must handle **MakeResident** failures, even if there appears to be enough residency budget available. Physical memory fragmentation and adapter architecture quirks can preclude the utilization of large contiguous ranges. Applications should free up more residency budget before trying again.

<a id="evict"></a>

### ID3D12Device::Evict

#### Declaration

```cpp
HRESULT Evict(
    UINT NumObjects,
    ID3D12Pageable* const* ppObjects);
```

#### Behavior

Releases a [residency reference](#resident-objects). When the count reaches zero, the system can page out the data and the GPU must not access it.

#### Parameters

`NumObjects`

The number of objects in the *ppObjects* array to evict from the device.

`ppObjects`

A pointer to a memory block that contains an array of [ID3D12Pageable](#residency) interface pointers for the objects.

Eligible objects are defined in [Residency ownership](#resident-objects).

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

### Residency flags

```cpp
typedef enum D3D12_RESIDENCY_FLAGS
{
    D3D12_RESIDENCY_FLAG_NONE = 0x0,
    D3D12_RESIDENCY_FLAG_DENY_OVERBUDGET = 0x1,
} D3D12_RESIDENCY_FLAGS;
```

With `D3D12_RESIDENCY_FLAG_NONE`, a request can succeed even if it exceeds the memory budget. With `D3D12_RESIDENCY_FLAG_DENY_OVERBUDGET`, `EnqueueMakeResident` returns `E_OUTOFMEMORY` if the request would exceed the budget.

<a id="enqueue-make-resident"></a>

### ID3D12Device3::EnqueueMakeResident

#### Declaration

```cpp
HRESULT EnqueueMakeResident(
    D3D12_RESIDENCY_FLAGS Flags,
    UINT NumObjects,
    ID3D12Pageable* const* ppObjects,
    ID3D12Fence* pFenceToSignal,
    UINT64 FenceValueToSignal);
```

#### Behavior

Asynchronously makes objects resident for the device.

#### Parameters

[`Flags`](#residency-flags)

Controls whether the objects should be made resident if the application is over its memory budget.

`NumObjects`

The number of objects in the *ppObjects* array to make resident for the device.

`ppObjects`

A pointer to a memory block; contains an array of [ID3D12Pageable](#residency) interface pointers for the objects.

Eligible objects are defined in [Residency ownership](#resident-objects).

`pFenceToSignal`

A pointer to the fence used to signal when the work is done.

The fence must be writable and support synchronization between queues and the CPU. The application can use a [non-monitored fence](execution.md#fence-flags) where supported, but not a [command list scoped fence](execution.md#command-list-scoped-fences) or a [protected session status fence](execution.md#status-fences).

`FenceValueToSignal`

An unsigned 64-bit value signaled to the fence when the work is done.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Completion and ordering

**EnqueueMakeResident** performs the same actions as [MakeResident](#make-resident), but does not wait for the resources to be made resident. Instead, **EnqueueMakeResident** signals a fence when the work is done.

The application can use [`ID3D12CommandQueue::Wait`](execution.md#queue-waits) to delay GPU access to the objects until the fence reaches `FenceValueToSignal`.

Calls to this API are guaranteed to signal their corresponding fence in order, so the same fence can be used from call to call.

<a id="residency-priorities"></a>

### Residency priorities

```cpp
typedef enum D3D12_RESIDENCY_PRIORITY
{
    D3D12_RESIDENCY_PRIORITY_MINIMUM = 0x28000000,
    D3D12_RESIDENCY_PRIORITY_LOW = 0x50000000,
    D3D12_RESIDENCY_PRIORITY_NORMAL = 0x78000000,
    D3D12_RESIDENCY_PRIORITY_HIGH = 0xa0010000,
    D3D12_RESIDENCY_PRIORITY_MAXIMUM = 0xc8000000
} D3D12_RESIDENCY_PRIORITY;
```

Specifies broad residency priority buckets useful for quickly establishing an application priority scheme.

Applications can assign priority values other than the five values present in this enumeration.

When allocations compete for the same memory, VidMM favors keeping higher-priority allocations in their preferred memory pool. For example, an application can raise the priority of a frequently accessed render target to make it less likely to be [demoted](#residency-placement). Even the highest priority does not guarantee local memory placement.

#### Default priorities

The runtime assigns `D3D12_RESIDENCY_PRIORITY_NORMAL` to most heaps and committed resources. It gives higher priority to allocations that the GPU is likely to write frequently so those writes can benefit from the higher bandwidth of local video memory. The runtime estimates write frequency from the creation flags.

For heaps created with `D3D12_HEAP_FLAG_ALLOW_ONLY_RT_DS_TEXTURES`, the priority starts at `0xa0000000` and increases by one for each full 10 MiB of heap size, up to `0xa000ffff`. The same rule applies to committed resources created with `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`, `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` or `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS`.

The size adjustment helps VidMM deal with fragmentation. A large allocation may not fit in any of the gaps between smaller allocations, even when the total free space is sufficient. VidMM can demote smaller allocations to make room for the larger one, then promote smaller allocations back into the remaining gaps.

[GPU upload heaps](#gpu-upload) receive `D3D12_RESIDENCY_PRIORITY_NORMAL - 1` regardless of the creation flags. This gives ordinary default heaps preference over GPU upload heaps when they compete for local memory.

#### D3D12_RESIDENCY_PRIORITY_HIGH

Indicates a high priority. Applications are discouraged from using priorities greater than this. For more information see `ID3D12Device1::SetResidencyPriority`.

Setting `D3D12_RESIDENCY_PRIORITY_HIGH` (`0xa0010000`) places the heap above the entire range of size-based defaults.

#### D3D12_RESIDENCY_PRIORITY_MAXIMUM

Indicates a maximum priority. Applications are discouraged from using priorities greater than this; `D3D12_RESIDENCY_PRIORITY_MAXIMUM` is not guaranteed to be available. For more information see `ID3D12Device1::SetResidencyPriority`

<a id="set-residency-priority"></a>

### ID3D12Device1::SetResidencyPriority

#### Declaration

```cpp
HRESULT SetResidencyPriority(
    UINT NumObjects,
    ID3D12Pageable* const* ppObjects,
    const D3D12_RESIDENCY_PRIORITY* pPriorities);
```

#### Behavior

For each index `i`, the method sets the [residency priority](#residency-priorities) of `ppObjects[i]` to `pPriorities[i]`. The priority applies to the entire heap, including all placed resources and reserved resource tiles backed by it.

Only heaps and committed resources belonging to this device are eligible. For a committed resource, the priority applies to its implicit heap. The application must not specify presentable allocations.

Changing the priority leaves the residency reference count and current residency unchanged.

#### Parameters

`NumObjects`

Specifies the number of objects in the `ppObjects` and `pPriorities` arrays.

`ppObjects`

Specifies an array, of length `NumObjects`, containing references to `ID3D12Pageable` objects.

`pPriorities`

Specifies an array, of length `NumObjects`, of `D3D12_RESIDENCY_PRIORITY` values for the list of objects.

#### Return values

This method returns an HRESULT success or error code.

If the address range of either input array overflows, the method returns `E_INVALIDARG` before processing any entries.

The runtime processes the entries in array order and stops at the first failure. Earlier priority changes remain in effect. The method does not report the failing index. To isolate a failure, the application can submit one object per call.

If an entry specifies an unsupported object type or a presentable allocation, the runtime removes the device and the method returns `E_INVALIDARG`. If the operating system fails to set a priority, the method returns the corresponding error.

<a id="periodic-trim-notifications"></a>

## Periodic residency trim notifications

Applications can register callback functions to receive notifications when the system determines memory trimming is advisable. The application decides which objects to [evict](#evict) and must wait for the GPU to finish using them.

```cpp
typedef
enum D3D12_TRIM_NOTIFICATION_FLAGS
    {
        D3D12_TRIM_NOTIFICATION_FLAG_NONE	= 0,
        D3D12_TRIM_NOTIFICATION_FLAG_PERIODIC_TRIM	= 0x1,
        D3D12_TRIM_NOTIFICATION_FLAG_RESTART_PERIODIC_TRIM	= 0x2,
        D3D12_TRIM_NOTIFICATION_FLAG_TRIM_TO_BUDGET	= 0x4
    } 	D3D12_TRIM_NOTIFICATION_FLAGS;

typedef struct D3D12_TRIM_NOTIFICATION
    {
    void *pContext;
    D3D12_TRIM_NOTIFICATION_FLAGS Flags;
    UINT64 NumBytesToTrim;
    } 	D3D12_TRIM_NOTIFICATION;

typedef void ( __stdcall *D3D12_PFN_TRIM_NOTIFICATION_CALLBACK )(
    _In_  const D3D12_TRIM_NOTIFICATION *__MIDL____MIDL_itf_d3d12_0000_00640000);

typedef struct D3D12_REGISTER_TRIM_NOTIFICATION
    {
    D3D12_PFN_TRIM_NOTIFICATION_CALLBACK pfnCallback;
    void *pContext;
    DWORD CallbackCookie;
    } 	D3D12_REGISTER_TRIM_NOTIFICATION;
```

`D3D12_TRIM_NOTIFICATION_FLAG_PERIODIC_TRIM`

When this flag is set, the application is advised to perform the following operations:
- Trim all allocations that were not referenced since the previous periodic trim request by comparing the allocation last referenced fence with the last periodic trim context fence
- Refresh the last periodic trim context fence with the last completed context fence

> Note: "context fence" refers to fence values associated with D3D12 Command Queue contexts, not the callback `pContext` parameter.

`D3D12_TRIM_NOTIFICATION_FLAG_RESTART_PERIODIC_TRIM`

May not be set together with `D3D12_TRIM_NOTIFICATION_FLAG_PERIODIC_TRIM` flag. When this flag is set, the application must reset the last periodic trim context fence to the last completed context fence.

`D3D12_TRIM_NOTIFICATION_FLAG_TRIM_TO_BUDGET`

Indicates that the application usage is over the memory budget, and `NumBytesToTrim` bytes should be trimmed to fit in the new memory budget.

The runtime invokes registered callbacks sequentially. A callback can run on any system thread. It must not call `RegisterTrimNotificationCallback` or `UnregisterTrimNotificationCallback`.

The `D3D12_TRIM_NOTIFICATION` structure is valid only during the callback. The application must keep `pContext` valid until it has removed the registration and all outstanding calls have returned.

<a id="api-id3d12device15-registertrimnotificationcallback"></a>

### ID3D12Device15::RegisterTrimNotificationCallback

#### Declaration

```cpp
HRESULT RegisterTrimNotificationCallback(
    D3D12_REGISTER_TRIM_NOTIFICATION* pData);
```

#### Behavior

Registers a trim notification callback on the device. The application can register multiple callbacks, but it must unregister a function before registering it again, even with a different context.

#### Parameters

`pData`

The application must supply a callback in `pfnCallback`. The runtime passes `pContext` to the callback unchanged. On success, the runtime writes a cookie in the range `[0, DWORD_MAX)` to `CallbackCookie`. On failure, it sets `CallbackCookie` to zero if `pData` is valid. Since zero is a valid cookie, use the return value to determine whether registration succeeded.

#### Return values

The method returns `S_OK` on success, `DXGI_ERROR_ALREADY_EXISTS` if the function is already registered on this device, or `E_NOTIMPL` if the system does not support trim notifications. Other failures include `E_INVALIDARG`, `E_OUTOFMEMORY` and errors reported by the operating system.

<a id="api-id3d12device15-unregistertrimnotificationcallback"></a>

### ID3D12Device15::UnregisterTrimNotificationCallback

#### Declaration

```cpp
HRESULT UnregisterTrimNotificationCallback(
    DWORD CallbackCookie);
```

#### Behavior

Removes a trim notification callback from the device. After successful removal, the runtime makes no further calls to that registration.

#### Parameters

`CallbackCookie`

The cookie that [`RegisterTrimNotificationCallback`](#api-id3d12device15-registertrimnotificationcallback) wrote to `CallbackCookie` on this device.

#### Return values

The method returns `S_OK` on success, `DXGI_ERROR_NOT_FOUND` if the cookie identifies no registration on this device, or `E_NOTIMPL` if the system does not support trim notifications.

When removing the last callback, the runtime removes the registration from the device before it unregisters with the operating system. If that step fails, the method returns the operating system error and the callback remains unregistered on the device.

<a id="cpu-access"></a>

## CPU access and mapping

[`ID3D12Resource::Map`](#resource-map) maps a subresource for CPU access. Applications map resources, not heaps.

`Map` neither submits pending command lists nor waits for GPU execution to complete. The application must synchronize conflicting CPU and GPU accesses to the same memory.

<a id="cpu-texture-state"></a>

### CPU texture access and state

With the legacy state model, CPU-accessible *textures* must be in the `D3D12_RESOURCE_STATE_COMMON` state in order to be accessed for read or write from the CPU.

Buffers need not be in `COMMON` for CPU access. With enhanced barriers, CPU access to a texture requires a common layout and visibility of prior writes to the CPU.

<a id="cpu-range"></a>

### CPU read/write ranges

[`Map`](#resource-map) and [`Unmap`](#resource-unmap) accept optional byte ranges describing what the CPU might read and what it might have written, respectively. These ranges are advisory. On supported D3D12 systems, they have no effect on cache coherency or synchronization. Applications can pass `nullptr` for both `pReadRange` and `pWrittenRange`.

**Historical note:** The ranges were designed to let the runtime invalidate or flush CPU cache lines on systems that required explicit cache maintenance. D3D12 never shipped on such systems. Applications have not consistently reported accurate ranges, so PIX tracks CPU writes independently of `Map` and `Unmap` ranges. Applications that opt into [manual write tracking](diagnostics.md#id3d12manualwritetrackingresource-trackwrite) report writes explicitly with `TrackWrite`.

```cpp
typedef struct D3D12_RANGE
{
    SIZE_T Begin;
    SIZE_T End; // One past end, so (End - Begin) = Size
} D3D12_RANGE;
```

#### `Begin`

The offset, in bytes, denoting the beginning of a memory range.

#### `End`

The offset, in bytes, denoting the end of a memory range. **End** is one-past-the-end.

<a id="mapping-synchronization"></a>

### Mapping, ranges and synchronization

Applications must synchronize CPU and GPU memory accesses. A CPU thread can [wait for a fence event](execution.md#id3d12fenceseteventoncompletion) or [poll the fence](execution.md#id3d12fencegetcompletedvalue). Polling can waste CPU time.

<a id="resource-map"></a>

### ID3D12Resource::Map

#### Declaration

```cpp
HRESULT Map(
    UINT Subresource,
    const D3D12_RANGE* pReadRange,
    void** ppData);
```

#### Behavior

Maps a subresource for CPU access. Whether the application receives a pointer depends on `ppData` and the resource layout.

#### Parameters

`Subresource`

Specifies the index number of the subresource.

[`pReadRange`](#cpu-range)

[in, optional] The byte range the CPU might read, relative to the start of the subresource. A null pointer indicates that the CPU might read the entire subresource. A range with `End` less than or equal to `Begin` indicates no reads.

`ppData`

A pointer to a memory block that receives a pointer to the resource data.

A null pointer is valid and is useful to cache a CPU virtual address range for methods like [WriteToSubresource](#resource-write-to-subresource). When *ppData* is not NULL, the pointer returned is never offset by any values in *pReadRange*.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Nested mapping and address lifetime

**Map** and [Unmap](#resource-unmap) can be called by multiple threads safely. Nested **Map** calls are supported and are ref-counted. The first call to **Map** allocates a CPU virtual address range for the resource. The last call to **Unmap** deallocates the CPU virtual address range. The CPU virtual address is commonly returned to the application; but manipulating the contents of textures with unknown layouts precludes disclosing the CPU virtual address. See [WriteToSubresource](#resource-write-to-subresource). Applications cannot rely on the address being consistent, unless **Map** is persistently nested.

Pointers returned by **Map** are not guaranteed to have all the capabilities of normal pointers, but most applications won't notice a difference in normal usage. For example, pointers with WRITE\_COMBINE behavior have weaker CPU memory ordering guarantees than WRITE\_BACK behavior. Memory accessible by both CPU and GPU are not guaranteed to share the same atomic memory guarantees that the CPU has, due to PCIe limitations. Use fences for synchronization.

<a id="persistent-mapping"></a>

#### Persistent mapping

Resources on CPU-accessible heaps can be persistently mapped, meaning **Map** can be called once, immediately after resource creation. [Unmap](#resource-unmap) never needs to be called, but the address returned from **Map** must no longer be used after the last reference to the resource is released. When using persistent map, the application must ensure the CPU finishes writing data into memory before the GPU reads or writes that memory. In common scenarios, the application merely must write to memory before calling [ExecuteCommandLists](execution.md#execute-command-lists); but using a fence to delay command list execution works as well.

<a id="mapping-opaque-textures"></a>

#### Opaque texture layouts

`Map` will succeed on opaque resource layouts only if `ppData` is null. This is useful to cache information for the [CPU subresource copies](#cpu-subresource-transfers) across multiple copy operations.

Ranges must be NULL or empty when the layout is opaque.

<a id="resource-unmap"></a>

### ID3D12Resource::Unmap

#### Declaration

```cpp
void Unmap(
    UINT Subresource,
    const D3D12_RANGE* pWrittenRange);
```

#### Behavior

Releases a mapping reference for the specified subresource. The CPU address lifetime follows the nested-mapping rules of `Map`.

#### Parameters

`Subresource`

Specifies the index of the subresource.

[`pWrittenRange`](#cpu-range)

[in, optional] The byte range the CPU might have modified, relative to the start of the subresource. A null pointer indicates that the CPU might have modified the entire subresource. A range with `End` less than or equal to `Begin` indicates no writes.

#### Return values

None

<a id="cpu-subresource-transfers"></a>

### Copying texture data with the CPU

<a id="shared-cpu-subresource-transfer-contract"></a>

`ReadFromSubresource` and `WriteToSubresource` copy data between linear application memory and a texture subresource. The texture must be [CPU-accessible](#cpu-access) and cannot be a reserved resource.

CPU transfers exclude multisampled resources, resources created with `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`, video-reference-only resources and sampler feedback resources. The format must support CPU layout conversion and have a power-of-two element size. Volume textures with opaque layouts must have only one mip level.

These routines will rearrange texture data between a row-major layout and an undefined resource layout. The operation is synchronous, meaning that the memory is copied by the time the function returns. So, the application should keep CPU scheduling in mind. The application can always break up the copying into smaller regions or schedule this operation in another task.

The [CPU texture access requirements](#cpu-texture-state) apply. The application should call [`Map`](#resource-map) before the transfer. Passing null for `ppData` lets the runtime cache the mapping across repeated transfers. Both methods map the resource internally. The application must synchronize conflicting GPU accesses before the transfer.

A null box selects the entire subresource. An otherwise valid empty box is a no-op. A nonempty box must fit within the subresource and satisfy the coordinate alignment requirements of its format. The application must provide enough memory and sufficient row and depth pitches for the selected region.

<a id="resource-write-to-subresource"></a>

### ID3D12Resource::WriteToSubresource

#### Declaration

```cpp
HRESULT WriteToSubresource(
    UINT DstSubresource,
    const D3D12_BOX* pDstBox,
    const void* pSrcData,
    UINT SrcRowPitch,
    UINT SrcDepthPitch);
```

#### Behavior

Uses the CPU to copy data into a subresource, enabling the CPU to modify the contents of most textures with undefined layouts.

#### Parameters

The [common CPU copy requirements](#cpu-subresource-transfers) apply.

`DstSubresource`

The destination texture subresource.

`pDstBox`

Optional. The destination region, or null for the entire subresource.

`pSrcData`

A pointer to the linear source data.

`SrcRowPitch`

The distance in bytes between successive rows.

`SrcDepthPitch`

The distance in bytes between successive depth slices.

#### Return values

The method returns `S_OK` on success, including for a valid empty box. On failure, it returns an [error code](devices-and-capabilities.md#api-result-codes).

<a id="resource-read-from-subresource"></a>

### ID3D12Resource::ReadFromSubresource

#### Declaration

```cpp
HRESULT ReadFromSubresource(
    void* pDstData,
    UINT DstRowPitch,
    UINT DstDepthPitch,
    UINT SrcSubresource,
    const D3D12_BOX* pSrcBox);
```

#### Behavior

Uses the CPU to copy data from a subresource, enabling the CPU to read the contents of most textures with undefined layouts.

#### Parameters

The [common CPU copy requirements](#cpu-subresource-transfers) apply.

`pDstData`

A pointer to the linear destination data.

`DstRowPitch`

The distance in bytes between successive rows.

`DstDepthPitch`

The distance in bytes between successive depth slices.

`SrcSubresource`

The source texture subresource.

`pSrcBox`

Optional. The source region, or null for the entire subresource.

#### Return values

The method returns `S_OK` on success, including for a valid empty box. On failure, it returns an [error code](devices-and-capabilities.md#api-result-codes).

<a id="resource-query-helpers"></a>

<a id="resource-query-and-cpu-transfer-helpers"></a>

## Copyable footprint queries

[Allocation queries](#allocation-info) report adapter-specific storage requirements. [Copyable footprints](#copyable-footprints) describe an adapter-independent transfer layout.

<a id="copyable-footprints"></a>

### Copyable footprint results

Each [`D3D12_PLACED_SUBRESOURCE_FOOTPRINT`](resource-operations.md#d3d12-placed-subresource-footprint) contains an `Offset` and a [`D3D12_SUBRESOURCE_FOOTPRINT`](resource-operations.md#d3d12-subresource-footprint).

`Format`, `Width`, `Height` and `Depth` describe the subresource or format plane. `Offset` is the byte offset of its first row in the transfer buffer. `RowPitch` is the distance in bytes between rows, including padding.

The runtime aligns row pitches to `D3D12_TEXTURE_DATA_PITCH_ALIGNMENT`. Planar formats can require `D3D12_TEXTURE_DATA_PLACEMENT_ALIGNMENT` for the row pitch. The runtime aligns each subresource offset to `D3D12_TEXTURE_DATA_PLACEMENT_ALIGNMENT` before adding `BaseOffset`.

<a id="get-copyable-footprints"></a>

### ID3D12Device::GetCopyableFootprints

#### Declaration

```cpp
void GetCopyableFootprints(
    const D3D12_RESOURCE_DESC* pResourceDesc,
    UINT FirstSubresource,
    UINT NumSubresources,
    UINT64 BaseOffset,
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT* pLayouts,
    UINT* pNumRows,
    UINT64* pRowSizeInBytes,
    UINT64* pTotalBytes);
```

#### Behavior

Gets a resource layout that can be copied.

For an example of the footprint calculation, see [`D3DX12GetCopyableFootprints`](https://github.com/microsoft/DirectX-Headers/blob/364a2f4446b845e2046b3121a5d315e9e4e12f78/include/directx/d3dx12_resource_helpers.h#L441). The helper assumes valid inputs and omits some of the runtime's validation.

The application can omit any output independently. To query only the required buffer size, supply `pTotalBytes` and pass null for the other outputs.

#### Parameters

[`pResourceDesc`](#resource-description)

The resource description.

`FirstSubresource`

The index of the first [subresource](#subresources) to copy.

`NumSubresources`

The number of consecutive subresources to copy. A nonempty range must fit within the resource.

`BaseOffset`

The byte offset the runtime adds to each subresource offset.

`pLayouts`

Optional output array of `NumSubresources` [placed footprints](#copyable-footprints).

`pNumRows`

Optional output array of `NumSubresources` row counts.

`pRowSizeInBytes`

Optional output array of `NumSubresources` unpadded row sizes in bytes. For block-compressed formats, each row consists of blocks. For planar formats, the row size describes the selected plane.

For example, a row of 32 pixels at four bytes per pixel has 128 bytes of data. With 256-byte pitch alignment, `pRowSizeInBytes` reports 128 and `RowPitch` is 256.

`pTotalBytes`

Optional output. Receives the total number of bytes required for the selected subresources, excluding `BaseOffset`.

#### Return values

If the resource description is invalid or unsupported, or a nonempty subresource range is invalid, the method writes `UINT64_MAX` to `*pTotalBytes` when supplied.

<a id="get-copyable-footprints1"></a>

### ID3D12Device8::GetCopyableFootprints1

#### Declaration

```cpp
void GetCopyableFootprints1(
    const D3D12_RESOURCE_DESC1* pResourceDesc,
    UINT FirstSubresource,
    UINT NumSubresources,
    UINT64 BaseOffset,
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT* pLayouts,
    UINT* pNumRows,
    UINT64* pRowSizeInBytes,
    UINT64* pTotalBytes);
```

#### Behavior

Computes [copyable footprints](#copyable-footprints) for a resource described by `D3D12_RESOURCE_DESC1`.

#### Parameters

[`pResourceDesc`](#extended-description)

The extended resource description.

The remaining parameters have the same meanings as in [`GetCopyableFootprints`](#get-copyable-footprints).

#### Return values

As with [`GetCopyableFootprints`](#get-copyable-footprints), the method writes `UINT64_MAX` to `*pTotalBytes` on error if the application supplies that output.

<a id="get-copyable-footprints2"></a>

### ID3D12Device16::GetCopyableFootprints2

#### Declaration

```cpp
void GetCopyableFootprints2(
    const D3D12_RESOURCE_DESC2* pDesc,
    UINT FirstSubresource,
    UINT NumSubresources,
    UINT64 BaseOffset,
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT*,
    UINT* pNumRows,
    UINT64* pRowSizeInBytes,
    UINT64* pTotalBytes);
```

#### Behavior

Computes [copyable footprints](#copyable-footprints) for a resource described by [`D3D12_RESOURCE_DESC2`](#resource-desc2). For the row pitches and plane offsets of the texture itself with a row-major GUID layout, use [`GetRowMajorTextureLayoutInfo`](#get-row-major-texture-layout-info).

#### Parameters

`pDesc`

Required input. Points to a [`D3D12_RESOURCE_DESC2`](#resource-desc2).

The remaining parameters have the same meanings as in [`GetCopyableFootprints`](#get-copyable-footprints).

#### Return values

If the resource description is invalid or unsupported, or a nonempty subresource range is invalid, the method writes `UINT64_MAX` to `*pTotalBytes` when supplied.

<a id="allocation-driver"></a>

## Runtime, driver and hardware requirements

<a id="heap-resource-driver"></a>

### Heap/resource driver creation model

The runtime can request a heap, a resource or both in one call to [`PFND3D12DDI_CREATEHEAPANDRESOURCE_0111`](#create-heap-resource-ddi).

The resource and heap creation and destruction DDIs are able to be called by multiple threads concurrently.

The runtime chooses CPU access characteristics and location preference of the memory segment. The driver must honor the page & segment request exactly. The runtime understands when a UMA design is available, so will not request `_L1` on UMA designs. The runtime also understands when a cache-coherent UMA design is available, so requests for write-combine will be rare. The runtime will never request `WRITE_BACK` with `_L1`. The runtime owns any policy related to the functional disparity between integrated and discrete GPU designs.

`_L0` is required to be in system memory segments.

`_L1` is required to be in video memory segments for discrete GPUs.

For `D3D12DDICAPS_TYPE_OPTIONS_0098`, the driver reports `D3D12DDI_OPTIONS_DATA_0098::L1MemoryFullyCpuAccessible`. On discrete GPUs, the driver sets this field to true only if the entire frame buffer is CPU-visible. On integrated GPUs, the driver always sets it to true. The runtime also requires operating system support to report [GPU upload heap support](devices-and-capabilities.md#d3d12_feature_data_d3d12_options16).

Creating a heap is equivalent to creating backing store, just like a section does. The driver is required to call `AllocateCB` during heap creation, supplying `HRTRESOURCE` when associating the allocations with a runtime resource.

The driver is required to call `DeallocateCB` during heap destruction, identifying the resource or allocation handles as appropriate.

<a id="heap-resource-driver-types"></a>

#### Creation payloads and parameter domains

```cpp
typedef enum D3D12DDI_MEMORY_POOL
{
    D3D12DDI_MEMORY_POOL_L0 = 0, // Always system memory
    D3D12DDI_MEMORY_POOL_L1 = 1, // Typically local video memory
} D3D12DDI_MEMORY_POOL;
```

```cpp
typedef enum D3D12DDI_CPU_PAGE_PROPERTY
{
    D3D12DDI_CPU_PAGE_PROPERTY_NOT_AVAILABLE = 0,
    D3D12DDI_CPU_PAGE_PROPERTY_WRITE_COMBINE = 1,
    D3D12DDI_CPU_PAGE_PROPERTY_WRITE_BACK = 2,
} D3D12DDI_CPU_PAGE_PROPERTY;
```

```cpp
typedef enum D3D12DDI_HEAP_FLAGS
{
    D3D12DDI_HEAP_FLAG_NONE = 0x0, // Constant for no flags
    D3D12DDI_HEAP_FLAG_NON_RT_DS_TEXTURES = 0x2,
    D3D12DDI_HEAP_FLAG_BUFFERS = 0x4,
    D3D12DDI_HEAP_FLAG_COHERENT_SYSTEMWIDE = 0x8,
    D3D12DDI_HEAP_FLAG_PRIMARY = 0x10,
    D3D12DDI_HEAP_FLAG_RT_DS_TEXTURES = 0x20,
    D3D12DDI_HEAP_FLAG_0041_DENY_L0_DEMOTION = 0x40,
    D3D12DDI_HEAP_FLAG_0115_IMPLICIT = 0x80,
} D3D12DDI_HEAP_FLAGS;
```

For an L1 heap that requires [peer-to-peer shader atomics](#residency-placement), the runtime sets `D3D12DDI_HEAP_FLAG_0041_DENY_L0_DEMOTION`. The driver must exclude system memory segments from the allocation's placement preferences.

```cpp
typedef struct D3D12DDIARG_CREATEHEAP_0001
{
    UINT64 ByteSize;
    UINT64 Alignment;
    D3D12DDI_MEMORY_POOL MemoryPool;
    D3D12DDI_CPU_PAGE_PROPERTY CPUPageProperty;
    D3D12DDI_HEAP_FLAGS Flags;
    UINT CreationNodeMask;
    UINT VisibleNodeMask;
} D3D12DDIARG_CREATEHEAP_0001;
```

```cpp
typedef enum D3D12DDI_RESOURCE_TYPE
{
    D3D12DDI_RT_BUFFER = 1,
    D3D12DDI_RT_TEXTURE1D = 2,
    D3D12DDI_RT_TEXTURE2D = 3,
    D3D12DDI_RT_TEXTURE3D = 4,
} D3D12DDI_RESOURCE_TYPE;
```

```cpp
typedef enum D3D12DDI_RESOURCE_FLAGS_0003
{
    D3D12DDI_RESOURCE_FLAG_0003_NONE = 0x0, // Constant for no flags
    D3D12DDI_RESOURCE_FLAG_0003_RENDER_TARGET = 0x1,
    D3D12DDI_RESOURCE_FLAG_0003_DEPTH_STENCIL = 0x2,
    D3D12DDI_RESOURCE_FLAG_0003_CROSS_ADAPTER = 0x4,
    D3D12DDI_RESOURCE_FLAG_0003_SIMULTANEOUS_ACCESS = 0x8,
    D3D12DDI_RESOURCE_FLAG_0003_SHADER_RESOURCE = 0x10,
    D3D12DDI_RESOURCE_FLAG_0020_VIDEO_DECODE_REFERENCE_ONLY = 0x20,
    D3D12DDI_RESOURCE_FLAG_0020_CONTENT_PROTECTION = 0x40,
    D3D12DDI_RESOURCE_FLAG_0022_UNORDERED_ACCESS = 0x80,
    D3D12DDI_RESOURCE_FLAG_0041_ONLY_NON_RT_DS_TEXTURE_PLACEMENT = 0x100, // Unused
    D3D12DDI_RESOURCE_FLAG_0041_ONLY_RT_DS_TEXTURE_PLACEMENT = 0x200, // Unused
    D3D12DDI_RESOURCE_FLAG_0041_4MB_ALIGNED = 0x400, // Unused
    D3D12DDI_RESOURCE_FLAG_0073_SAMPLER_FEEDBACK = 0x800,
    D3D12DDI_RESOURCE_FLAG_0080_VIDEO_ENCODE_REFERENCE_ONLY = 0x1000,
    D3D12DDI_RESOURCE_FLAG_0088_RAYTRACING_ACCELERATION_STRUCTURE = 0x2000,
    D3D12DDI_RESOURCE_FLAG_0106_VIDEO_PROCESS_3DLUT_ONLY = 0x4000,
    D3D12DDI_RESOURCE_FLAG_0111_USE_TIGHT_ALIGNMENT = 0x8000,
    D3D12DDI_RESOURCE_FLAG_0106_VIDEO_PROCESS_1DLUT_ONLY = 0x10000,
} D3D12DDI_RESOURCE_FLAGS_0003;
```

```cpp
typedef enum D3D12DDI_TEXTURE_LAYOUT
{
    D3D12DDI_TL_UNDEFINED = 0,
    D3D12DDI_TL_ROW_MAJOR = 1,
    D3D12DDI_TL_64KB_TILE_UNDEFINED_SWIZZLE = 2,
    D3D12DDI_TL_64KB_TILE_STANDARD_SWIZZLE = 3,
    D3D12DDI_TL_GUID = 4,
    D3D12DDI_TL_DEVICE_DEPENDENT_SWIZZLE_0 = 0x100,
} D3D12DDI_TEXTURE_LAYOUT;
```

```cpp
typedef struct D3D12DDIARG_ROW_MAJOR_RESOURCE_LAYOUT
{
    UINT RowPitch;
    UINT SlicePitch;
} D3D12DDIARG_ROW_MAJOR_RESOURCE_LAYOUT;
```

```cpp
typedef struct D3D12DDI_MIP_REGION_0075
{
    UINT Width;
    UINT Height;
    UINT Depth;
} D3D12DDI_MIP_REGION_0075;
```

```cpp
typedef struct D3D12DDI_DEPTH_STENCIL_VALUES
{
    FLOAT Depth;
    UINT8 Stencil;
} D3D12DDI_DEPTH_STENCIL_VALUES;
```

```cpp
typedef struct D3D12DDI_CLEAR_VALUES
{
    DXGI_FORMAT Format;
    union
    {
        FLOAT Color[4];
        D3D12DDI_DEPTH_STENCIL_VALUES DepthStencil;
    };
} D3D12DDI_CLEAR_VALUES;
```

```cpp
typedef struct D3D12DDIARG_CREATERESOURCE_0111
{
    D3D12DDIARG_BUFFER_PLACEMENT    ReuseBufferGPUVA;
    D3D12DDI_RESOURCE_TYPE          ResourceType;
    UINT64                          Width; // Virtual coords
    UINT                            Height; // Virtual coords
    UINT16                          DepthOrArraySize;
    UINT16                          MipLevels;
    DXGI_FORMAT                     Format;
    DXGI_SAMPLE_DESC                SampleDesc;
    D3D12DDI_TEXTURE_LAYOUT         Layout; // See standard swizzle spec
    D3D12DDI_RESOURCE_FLAGS_0003    Flags;
    D3D12DDI_BARRIER_LAYOUT         InitialBarrierLayout;

    // When Layout = D3D12DDI_TL_ROW_MAJOR and pRowMajorLayout is non-null
    // then *pRowMajorLayout specifies the layout of the resource
    CONST D3D12DDIARG_ROW_MAJOR_RESOURCE_LAYOUT* pRowMajorLayout;

    D3D12DDI_MIP_REGION_0075        SamplerFeedbackMipRegion;
    UINT32                          NumCastableFormats;
    const DXGI_FORMAT *             pCastableFormats;

    D3D12DDI_GPU_VIRTUAL_ADDRESS    CreateAtVirtualAddress;

    // When Layout = D3D12DDI_TL_GUID, LayoutGuid specifies the layout of the resource
    GUID                            LayoutGuid;
} D3D12DDIARG_CREATERESOURCE_0111;
```

The [API heap flags](#heap-flags) specify which resource classes the heap excludes. The driver heap flags specify which classes the heap allows.

The runtime translates resource flags rather than copying their bit values. For example, `D3D12DDI_RESOURCE_FLAG_0003_SHADER_RESOURCE` allows shader resource views, whereas `D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE` prohibits them.

For [buffer GPU virtual address reuse](#heap-resource-va-reuse), `ReuseBufferGPUVA` identifies the source buffer and byte offset.

`Layout` specifies how the driver stores the resource. For row-major storage, `pRowMajorLayout` can specify the row and slice pitches. For a GUID layout, `LayoutGuid` identifies the layout. `InitialBarrierLayout` specifies the initial layout for enhanced barriers.

For [capture and replay](devices-and-capabilities.md#api-id3d12devicetools-setnextallocationaddress), the runtime specifies the [requested GPU virtual address](#recreate-at-resource-creation) in `CreateAtVirtualAddress`.

<a id="allocation-reflection-driver"></a>

### Allocation reflection and resolved layouts

Creation of a resource goes through two steps. These steps are most obviously needed for textures, but buffers must be supported for orthogonality.

1. First, the sizes and alignments of the resource data, additional data header, and additional data are determined along with the parameterized swizzle patterns, using [`CheckResourceAllocationInfo`](#resource-query-ddis). When the resource description is passed into `CheckResourceAllocationInfo`, the `Layout` of the resource description may be set to `_UNDEFINED`. When the `Layout` of the resource description is `STANDARD_SWIZZLE` or `ROW_MAJOR`, the driver must return the corresponding layout.
2. Second, the resource is created using the properties derived from this method. During resource creation, the `Layout` will never be set to `_UNDEFINED`, since the driver will have returned a resolved swizzle pattern.

The runtime also uses this DDI to answer application [allocation information queries](#allocation-info) before resource creation.

This method enables applications to calculate the size of resources and understand alignment requirements. The size of a resource needs to include any additional data necessary that the application may not expect. For example, depth stencil textures may need additional data for early depth fail optimizations.

This method can be called from multiple threads and must return the same result when the same input resource and flag parameters are passed.

Sizes must be nondecreasing with respect to dimensions. A resource descriptor with the same parameters but greater or equal dimensions must return a size that is greater or equal to the other resource descriptor.

The alignment fields must be a power of two, and the alignment requirements must not be larger than 64KiB, unless the number of MSAA samples is greater than 1.

Resource optimization flags are intentionally separated from resource creation flags to highlight how they are intended to be used by the driver. They should only influence the driver's choice of device-dependent swizzle pattern. Resource optimization flags cannot choose a resource layout which would preclude orthogonally supporting such other resource properties, like resource misc flags, in general.

<a id="resource-query-ddis"></a>

### Allocation query driver interface

The runtime combines the results for individual resources to compute the total size, alignment and placement offsets reported by the [allocation information queries](#allocation-info).

```cpp
typedef struct D3D12DDI_RESOURCE_ALLOCATION_INFO_0022
{
    UINT64 ResourceDataSize;
    UINT64 AdditionalDataHeaderSize;
    UINT64 AdditionalDataSize;
    UINT32 ResourceDataAlignment;
    UINT32 AdditionalDataHeaderAlignment;
    UINT32 AdditionalDataAlignment;
    D3D12DDI_TEXTURE_LAYOUT Layout;
    UINT8 MipLevelSwizzleTransition[5];
    UINT8 PlaneSliceSwizzleTransition[2];
} D3D12DDI_RESOURCE_ALLOCATION_INFO_0022;
```

#### PFND3D12DDI_CHECKRESOURCEALLOCATIONINFO_0111

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CHECKRESOURCEALLOCATIONINFO_0111)(
    D3D12DDI_HDEVICE hDevice,
    _In_ CONST D3D12DDIARG_CREATERESOURCE_0111* pResourceArgs,
    D3D12DDI_RESOURCE_OPTIMIZATION_FLAGS OptimizationFlags,
    UINT32 AlignmentRestriction,
    UINT VisibleNodeMask,
    _Out_ D3D12DDI_RESOURCE_ALLOCATION_INFO_0022* pAllocationInfo
);
```

### Tight alignment DDI requirements

<a id="tight-alignment-driver-support"></a>

```cpp
typedef enum D3D12DDI_TIGHT_ALIGNMENT_TIER
{
    D3D12DDI_TIGHT_ALIGNMENT_TIER_NOT_SUPPORTED = 0,
    D3D12DDI_TIGHT_ALIGNMENT_TIER_1 = 1,
} D3D12DDI_TIGHT_ALIGNMENT_TIER;

typedef struct D3D12DDI_TIGHT_ALIGNMENT_TIER_DATA_0111
{
    D3D12DDI_TIGHT_ALIGNMENT_TIER SupportTier;
} D3D12DDI_TIGHT_ALIGNMENT_TIER_DATA_0111;
```

The runtime forwards `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT` as
`D3D12DDI_RESOURCE_FLAG_0111_USE_TIGHT_ALIGNMENT` only after the driver reports
tight alignment support through `D3D12DDICAPS_TYPE_TIGHT_ALIGNMENT_TIER_0111`
(1089), using `D3D12DDI_TIGHT_ALIGNMENT_TIER_DATA_0111`.

The `AlignmentRestriction` parameter of the DDI is set to the minimum acceptable alignment value based on the [tight alignment tables](#tight-alignment) during resource creation (varies based on placed vs committed resource requirements, which can't be inferred in the `CheckResourceAllocationInfo` call the way it can in `CreateHeapAndResource`).
Drivers must return an alignment between the `AlignmentRestriction` and the max alignment value in the [tight alignment tables](#tight-alignment), taking into account any valid [minimum alignment requested by the application](#tight-input-floors).

IMPORTANT: Drivers should size buffers appropriately (`desc.width`) rather than assume 64KiB size when `D3D12DDI_RESOURCE_FLAG_0111_USE_TIGHT_ALIGNMENT` is set.
`CheckExistingResourceAllocationInfo_*` should also return appropriate values for resources that were created with tight alignment.

Drivers do not need to manage suballocations for committed resources.

**Note: For drivers that report LargePageSupport for VidMM allocations, it is acceptable and optimal for allocations that are a multiple of the LargePage size to be aligned to the large page size instead of using the 4KiB alignment.**

Starting in DDI 0115, the runtime sets the `D3D12DDI_HEAP_FLAG_0115_IMPLICIT` bit to true in the `D3D12DDIARG_CREATEHEAP_0001::Flags` parameter of `CreateHeapAndResource` calls for committed resources.

### Driver queries for existing resources

#### PFND3D12DDI_CHECKRESOURCEVIRTUALADDRESS

```cpp
typedef D3D12DDI_GPU_VIRTUAL_ADDRESS ( APIENTRY* PFND3D12DDI_CHECKRESOURCEVIRTUALADDRESS )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HRESOURCE hResource  );
```

CheckResourceVirtualAddress returns a driver resource's GPU address.

#### PFND3D12DDI_CHECKEXISITINGRESOURCEALLOCATIONINFO_0022

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CHECKEXISITINGRESOURCEALLOCATIONINFO_0022 )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HRESOURCE hResource, _Out_ D3D12DDI_RESOURCE_ALLOCATION_INFO_0022* pAllocationInfo );
```

CheckExistingResourceAllocationInfo reports the existing allocation's resolved sizes, alignments, layout and swizzle transitions.

For capture and replay, the runtime records `ResourceDataSize` as the allocation size for [GPU virtual address reservation at startup](devices-and-capabilities.md#api-id3d12tools1-reservegpuvarangesatcreate).

#### PFND3D12DDI_CHECKRESOURCEALLOCATIONHANDLE

```cpp
typedef D3DKMT_HANDLE ( APIENTRY* PFND3D12DDI_CHECKRESOURCEALLOCATIONHANDLE )( D3D12DDI_HDEVICE hDevice, D3D10DDI_HRESOURCE hResource );
```

Returns the kernel allocation handle for `hResource`.

<a id="heap-resource-lifecycle-ddis"></a>

### Heap/resource lifecycle DDIs

| Driver entry | Logical API/storage contract |
|---|---|
| `PFND3D12DDI_CALCPRIVATEHEAPANDRESOURCESIZES_0111` | Private CPU storage for the heap/resource creation paths below; not [GPU allocation information](#allocation-info) |
| `PFND3D12DDI_CREATEHEAPANDRESOURCE_0111` | [Heap](#create-heap), [committed](#create-committed-resource), [placed](#create-placed-resource) and [reserved resource creation](#reserved-resource-apis), including [versioned creation methods](#versioned-creation) |
| `PFND3D12DDI_CALCPRIVATEOPENEDHEAPANDRESOURCESIZES_0043` | Private CPU storage for opening existing heap/resource backing |
| `PFND3D12DDI_OPENHEAPANDRESOURCE_0043` | Heap and committed resource branches of [OpenSharedHandle](sharing-and-interoperability.md#id3d12device-opensharedhandle) and [imported heap opening](#existing-heap-lifetime) |
| `PFND3D12DDI_DESTROYHEAPANDRESOURCE` | [Resource/heap ownership and destruction](#resource-heap-ownership) |

When the application creates a heap without a resource, the runtime may still supply a resource description to represent the heap in the GPU virtual address space.

<a id="heap-resource-private-sizing"></a>

#### Private sizing and runtime-owned storage

```cpp
typedef struct D3D12DDI_HEAP_AND_RESOURCE_SIZES
{
    SIZE_T Heap;
    SIZE_T Resource;
} D3D12DDI_HEAP_AND_RESOURCE_SIZES;
```

`Heap` and `Resource` give the sizes in bytes of the private CPU storage the driver needs for each object.

The runtime allocates this storage and the driver initializes it. The runtime must use the same descriptions and protection context for the size query and the corresponding creation or open call.

##### PFND3D12DDI_CALCPRIVATEHEAPANDRESOURCESIZES_0111

```cpp
typedef D3D12DDI_HEAP_AND_RESOURCE_SIZES ( APIENTRY* PFND3D12DDI_CALCPRIVATEHEAPANDRESOURCESIZES_0111)(
    D3D12DDI_HDEVICE hDevice,
    _In_opt_ CONST D3D12DDIARG_CREATEHEAP_0001* pHeapArgs,
    _In_opt_ CONST D3D12DDIARG_CREATERESOURCE_0111* pResourceArgs,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hProtectedResourceSession
);
```

##### PFND3D12DDI_CALCPRIVATEOPENEDHEAPANDRESOURCESIZES_0043

```cpp
typedef D3D12DDI_HEAP_AND_RESOURCE_SIZES ( APIENTRY* PFND3D12DDI_CALCPRIVATEOPENEDHEAPANDRESOURCESIZES_0043 )(
    D3D12DDI_HDEVICE hDevice,
    _In_ CONST D3D12DDIARG_OPENHEAP_0003* pOpenArgs,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hProtectedResourceSession
);
```

<a id="create-heap-resource-ddi"></a>

#### Heap/resource creation

##### PFND3D12DDI_CREATEHEAPANDRESOURCE_0111

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEHEAPANDRESOURCE_0111)(
    D3D12DDI_HDEVICE hDevice,
    _In_opt_ CONST D3D12DDIARG_CREATEHEAP_0001* pHeapArgs,
    D3D12DDI_HHEAP hHeap,
    D3D12DDI_HRTRESOURCE hRTResource,
    _In_opt_ CONST D3D12DDIARG_CREATERESOURCE_0111* pResourceArgs,
    _In_opt_ CONST D3D12DDI_CLEAR_VALUES* pClearValues,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hProtectedResourceSession,
    D3D12DDI_HRESOURCE hResource
);
```

The driver uses `hRTResource` for allocation callbacks. A zero `hProtectedResourceSession` selects unprotected creation.

Before returning, the driver must copy any descriptions, layout data, castable formats or clear values it needs later.

If creation fails, the driver must release any state and allocations it acquired. If creation succeeds, the runtime calls the [destruction DDI](#destroy-heap-resource-ddi) before freeing the private storage, even if subsequent runtime initialization fails.

<a id="video-lut-driver"></a>

##### Video processing lookup table flags

If the hardware requires additional stride or allocation alignment along any axis of a 3D lookup table, the driver must allocate the extra storage. The driver must account for the strides and layout or swizzle so that all accesses within the declared dimensions use the same logical texel coordinates.

When a [transition](synchronization.md#legacy-resource-barrier) to `D3D12_RESOURCE_STATE_COMMON` follows a write to a [1D](#video-process-1dlut-only) or [3D](#video-process-3dlut-only) lookup table, the driver can convert its layout or compression to a hardware-specific form during that transition.

<a id="heap-resource-va-reuse"></a>

##### GPU virtual address reservation and capture

A resource can be created without a heap. When the `ReuseBufferGPUVA.BaseAddress.UMD.hResource` field in the `D3D12DDIARG_CREATERESOURCE_0111` structure is NULL, this reserves GPU virtual memory.

When the `ReuseBufferGPUVA.BaseAddress.UMD.hResource` field in the `D3D12DDIARG_CREATERESOURCE_0111` structure is non-NULL, an aligned offset is passed in `ReuseBufferGPUVA.BaseAddress.UMD.Offset` to the resource creation DDI. A heap will not be created at the same time as creating such a resource.

The driver must capture the effective GPU virtual address of the underlying `ReuseBufferGPUVA.BaseAddress.UMD.hResource`, modified by the `ReuseBufferGPUVA.BaseAddress.UMD.Offset`; and re-use it for the newly created resource. Such a resource cannot be used with [UpdateTileMappings](#update-tile-mappings).

<a id="recreate-at-resource-creation"></a>

##### Capture/replay fixed-address creation

The runtime and driver must negotiate DDI version 0111 or later for [fixed-address creation](#recreate-at-placement). `CreateAtVirtualAddress` was introduced in 0109. A value of zero selects ordinary creation. For a heap or buffer, the runtime can specify a nonzero address in a GPU virtual address range it has already reserved.

If the driver cannot create the object at the requested address, it must return a failing `HRESULT`. It must not substitute another address, fault or trigger a TDR.

<a id="open-heap-resource-ddi"></a>

#### Opening existing backing

```cpp
typedef struct D3D12DDIARG_OPENHEAP_0003
{
    UINT                           NumAllocations;             // in : Number of open allocation structs
    D3DDDI_OPENALLOCATIONINFO*     pOpenAllocationInfo;        // in : Array of open allocation structs
    D3D12DDI_HKMRESOURCE           hKMResource;                // in : Kernel resource handle
    VOID*                          pPrivateDriverData;         // in : Ptr to per reosurce PrivateDriverData
    UINT                           PrivateDriverDataSize;      // in : Size of resource pPrivateDriverData
    D3D12DDI_RESOURCE_STATES       InitialResourceState;       // in : Initial resource state
} D3D12DDIARG_OPENHEAP_0003;
```

##### PFND3D12DDI_OPENHEAPANDRESOURCE_0043

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_OPENHEAPANDRESOURCE_0043 )(
    D3D12DDI_HDEVICE hDevice,
    _In_ CONST D3D12DDIARG_OPENHEAP_0003* pOpenArgs,
    D3D12DDI_HHEAP hHeap,
    D3D12DDI_HRTRESOURCE hRTResource,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hProtectedResourceSession,
    D3D12DDI_HRESOURCE hResource
);
```

The driver uses the kernel allocation records and private data in `pOpenArgs` to open the existing allocation on this device. It must copy any metadata it needs after the call returns.

The [creation cleanup rules](#create-heap-resource-ddi) also apply when opening an object.

<a id="destroy-heap-resource-ddi"></a>

#### Destruction

##### PFND3D12DDI_DESTROYHEAPANDRESOURCE

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYHEAPANDRESOURCE )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HHEAP hHeap,
    D3D12DDI_HRESOURCE hResource
);
```

The runtime can request destruction of the heap, the resource or both. The driver must release its own state and leave the runtime to free the private storage.

Destroying an object opened on one device must preserve the storage still in use by another device or process.

<a id="driver-allocation-services"></a>

<a id="driver-allocation-offerreclaim-and-allocation-queries"></a>

### Allocation and deallocation callbacks

The driver calls the runtime to allocate, deallocate, [offer or reclaim](#offering-and-reclaiming-storage) memory.

`AllocateCb` processes the `NumAllocations` entries in `pAllocationInfo`. Each entry can supply driver-private data and an optional `pSystemMem` pointer and receives its own allocation handle. The lifetime of the supplied system memory is independent of the lifetime of the callback arguments.

```cpp
typedef struct D3D12DDICB_ALLOCATE_0022
{
    CONST VOID* pPrivateDriverData;
    UINT PrivateDriverDataSize;
    HANDLE hResource;
    D3DKMT_HANDLE hKMResource; // Reserved
    UINT NumAllocations;
    D3D12DDI_ALLOCATION_INFO_0022* pAllocationInfo;
} D3D12DDICB_ALLOCATE_0022;

typedef enum D3D12DDI_ALLOCATION_INFO_FLAGS_0022
{
    D3D12DDI_ALLOCATION_INFO_FLAGS_0022_NONE = 0x0,
    D3D12DDI_ALLOCATION_INFO_FLAGS_0022_PRIMARY = 0x1,
    D3D12DDI_ALLOCATION_INFO_FLAGS_0022_STEREO = 0x2,
    D3D12DDI_ALLOCATION_INFO_FLAGS_0022_OVERRIDE_PRIORITY = 0x4,
    D3D12DDI_ALLOCATION_INFO_FLAGS_0022_SHARED = 0x8, // Added in 0114 but UMDs that report DDI version >= 0106 may use

} D3D12DDI_ALLOCATION_INFO_FLAGS_0022;

typedef struct D3D12DDI_ALLOCATION_INFO_0022
{
    D3DKMT_HANDLE hAllocation;
    CONST VOID* pSystemMem;
    VOID* pPrivateDriverData;
    UINT PrivateDriverDataSize;
    D3DDDI_VIDEO_PRESENT_SOURCE_ID VidPnSourceId;
    D3D12DDI_ALLOCATION_INFO_FLAGS_0022 Flags;
    D3DGPU_VIRTUAL_ADDRESS GpuVirtualAddress;
    UINT Priority;
    ULONG_PTR Reserved[5];
} D3D12DDI_ALLOCATION_INFO_0022;

typedef struct D3D12DDICB_DEALLOCATE_0022
{
    HANDLE hResource;
    UINT NumAllocations;
    CONST D3DKMT_HANDLE* HandleList;
    D3D12DDI_DEALLOCATE_FLAGS_0022 Flags;
} D3D12DDICB_DEALLOCATE_0022;

typedef enum D3D12DDI_DEALLOCATE_FLAGS_0022
{
    D3D12DDI_DEALLOCATE_FLAGS_0022_NONE = 0x0,
    D3D12DDI_DEALLOCATE_FLAGS_0022_ASSUME_NOT_IN_USE = 0x1,
    D3D12DDI_DEALLOCATE_FLAGS_0022_SYNCHRONOUS_DESTROY = 0x2,

} D3D12DDI_DEALLOCATE_FLAGS_0022;
```

#### PFND3D12DDI_ALLOCATE_CB_0022

```cpp
typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_ALLOCATE_CB_0022)(
    _In_ D3D12DDI_HRTDEVICE hRTDevice, _Inout_ D3D12DDICB_ALLOCATE_0022* pArgs );
```

##### Parameters

`pArgs`

[in, out] Allocation inputs and returned kernel allocation information.

For each allocation associated with a runtime resource, the runtime supplies the heap's [default priority](#residency-priorities) to the kernel. If the driver sets `D3D12DDI_ALLOCATION_INFO_FLAGS_0022_OVERRIDE_PRIORITY` in an allocation's `Flags`, the runtime uses that entry's `Priority` instead.

#### PFND3D12DDI_DEALLOCATE_CB_0022

```cpp
typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_DEALLOCATE_CB_0022)(
    _In_ D3D12DDI_HRTDEVICE hRTDevice, _In_ CONST D3D12DDICB_DEALLOCATE_0022* pArgs );
```

##### Parameters

`pArgs`

[in] Resource and allocation handles and deallocation flags.

<a id="protected-session-driver-lifecycle"></a>

### Protected session driver capability and lifecycle contracts

```cpp
typedef enum D3D12DDI_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAGS_0030
{
    D3D12DDI_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAG_0030_NONE = 0x0,
    D3D12DDI_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAG_0030_SUPPORTED = 0x1,
} D3D12DDI_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAGS_0030;

typedef struct D3D12DDI_PROTECTED_RESOURCE_SESSION_SUPPORT_DATA_0030
{
    UINT                                                    NodeIndex;      // input
    D3D12DDI_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAGS_0030  Support;        // output
} D3D12DDI_PROTECTED_RESOURCE_SESSION_SUPPORT_DATA_0030;

typedef struct D3D12DDI_PROTECTED_RESOURCE_SESSION_TYPE_COUNT_DATA_0074
{
    UINT                                        NodeIndex;              // input
    UINT                                        Count;                  // output
} D3D12DDI_PROTECTED_RESOURCE_SESSION_TYPE_COUNT_DATA_0074;

typedef struct D3D12DDI_PROTECTED_RESOURCE_SESSION_TYPES_DATA_0074
{
    UINT                                        NodeIndex;              // input
    UINT                                        Count;                  // input
    GUID*                                       pTypes;                 // output
} D3D12DDI_PROTECTED_RESOURCE_SESSION_TYPES_DATA_0074;

typedef struct D3D12DDIARG_CREATE_PROTECTED_RESOURCE_SESSION_0074
{
    UINT                                        NodeMask;
    GUID                                        ProtectionType;
} D3D12DDIARG_CREATE_PROTECTED_RESOURCE_SESSION_0074;

typedef struct D3D12DDIARG_OPEN_PROTECTED_RESOURCE_SESSION_0030
{
    CONST VOID*                                 pPrivateDriverData;
    UINT                                        PrivateDriverDataSize;
} D3D12DDIARG_OPEN_PROTECTED_RESOURCE_SESSION_0030;

typedef struct D3D12DDICB_CREATE_PROTECTED_SESSION_0030
{
    CONST VOID*                                 pPrivateDriverData;
    UINT                                        PrivateDriverDataSize;
} D3D12DDICB_CREATE_PROTECTED_SESSION_0030;
```

The runtime calls the driver through `D3D12DDI_DEVICE_FUNCS_CONTENT_PROTECTION_RESOURCES_0074`. The size query for a new session and the creation DDI use the `_0074` arguments. The size query for an existing session, open and destroy DDIs use the `_0030` declarations.

The driver calls `pfnCreateProtectedSessionCB` through the runtime's `D3D12DDI_CONTENT_PROTECTION_CALLBACKS_0030` table.

The runtime queries [protected resource support](devices-and-capabilities.md#d3d12_feature_data_protected_resource_session_support) for each node. Starting with `D3D12DDI_FEATURE_VERSION_CONTENT_PROTECTION_RESOURCES_0074_0`, if the driver reports support on a node, the runtime queries `D3D12DDICAPS_TYPE_0074_PROTECTED_RESOURCE_SESSION_TYPE_COUNT` and then `D3D12DDICAPS_TYPE_0074_PROTECTED_RESOURCE_SESSION_TYPES` for that node. The driver must report at least one type. The runtime sets `Count` to the exact count returned by the first query. The driver must include `D3D12DDI_PROTECTED_RESOURCES_SESSION_HARDWARE_PROTECTED` in `pTypes`.

The runtime allocates the amount of private storage reported by the driver. For a new session, it converts the application node selection to `NodeMask` and supplies the requested `ProtectionType`.

To create the kernel session, the driver calls `pfnCreateProtectedSessionCB` with the runtime device and session handles and the driver-private data. If the callback fails, the driver must return that failure. The creation and open DDIs return `S_OK` on success.

When opening a shared session, the driver uses the private data supplied by the kernel to construct its local session object.

The driver must copy any metadata it needs after the call returns. If creation or opening fails, the driver must release any state it acquired. When destroying a session, the runtime calls the destruction DDI to release the driver's state and then frees the private storage.

#### PFND3D12DDI_CALCPRIVATEPROTECTEDRESOURCESESSIONSIZE_0074

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEPROTECTEDRESOURCESESSIONSIZE_0074 )(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_CREATE_PROTECTED_RESOURCE_SESSION_0074* pArgs
    );
```

#### PFND3D12DDI_CREATEPROTECTEDRESOURCESESSION_0074

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEPROTECTEDRESOURCESESSION_0074 )(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_CREATE_PROTECTED_RESOURCE_SESSION_0074* pArgs,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession,
    D3D12DDI_HRTPROTECTEDSESSION_0030 hRtProtectedSession
    );
```

#### PFND3D12DDI_CALCPRIVATEOPENEDPROTECTEDRESOURCESESSIONSIZE_0030

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEOPENEDPROTECTEDRESOURCESESSIONSIZE_0030)(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_OPEN_PROTECTED_RESOURCE_SESSION_0030* pArgs
    );
```

#### PFND3D12DDI_OPENPROTECTEDRESOURCESESSION_0030

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_OPENPROTECTEDRESOURCESESSION_0030 )(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_OPEN_PROTECTED_RESOURCE_SESSION_0030* pArgs,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession
    );
```

#### PFND3D12DDI_DESTROYPROTECTEDRESOURCESESSION_0030

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYPROTECTEDRESOURCESESSION_0030 )(
    D3D12DDI_HDEVICE hDrvDevice,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession
    );
```

#### PFND3D12DDI_CREATE_PROTECTED_SESSION_CB_0030

```cpp
typedef HRESULT(APIENTRY CALLBACK* PFND3D12DDI_CREATE_PROTECTED_SESSION_CB_0030)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HRTPROTECTEDSESSION_0030 hRTProtectedSession,
    _In_ D3D12DDICB_CREATE_PROTECTED_SESSION_0030* pArgs );
```

##### Parameters

`pArgs`

[in] Driver-private data and its byte count for kernel session creation.

<a id="tiled-driver"></a>

### Tiled resource driver contract

The runtime combines the results of `GetMipPacking` with standard tile shapes and subresource traversal to answer [GetResourceTiling](#get-resource-tiling).

The runtime uses the [heap and resource creation DDIs](#create-heap-resource-ddi) to reserve GPU virtual address space without allocating physical storage for the tiles.

For `UpdateTileMappings`, the runtime supplies the origin for omitted coordinates. When both API region arrays are null, it supplies an explicit region size covering the whole resource. A null DDI region size array denotes single-tile regions. For one range, the runtime replaces a null API tile count array with the total selected tile count. For multiple ranges, a null DDI tile count array denotes one tile per range.

<a id="tile-driver-roles"></a>

#### Logical API associations and driver parameters

| Driver entry | API operation / query use |
|---|---|
| `PFND3D12DDI_UPDATETILEMAPPINGS` | [UpdateTileMappings](#update-tile-mappings) |
| `PFND3D12DDI_COPYTILEMAPPINGS` | [CopyTileMappings](#copy-tile-mappings) |
| `PFND3D12DDI_GETMIPPACKING` | Packed mip and tile counts used by [GetResourceTiling](#get-resource-tiling) |

The video queue table includes tile mapping entries, but applications can submit [tile mapping operations](#tile-mapping-queue-requirements) only on direct, compute and copy queues.

Before returning, the driver must copy any coordinates, region sizes and range data it needs for later queue operations.

The runtime can cache `GetMipPacking` results across calls to `GetResourceTiling`.

For mapping updates and copies, the driver reports errors through [`pfnSetErrorCb`](devices-and-capabilities.md#pfnd3d12ddi_seterror_cb). Valid errors are out of memory and device removed. On an out-of-memory error, for example when allocating page table storage, the driver must leave the mappings unchanged.

Packed mips include cases where multiple small mips share tiles and mips for which a device cannot use standard tile shapes. An entire resource can be packed.

The driver reports counts rather than the pixel layout of the packed tiles. See [packed mip mapping requirements](#tiled-mipmap-packing).

For array surfaces, the returned values are the counts for a single array slice,
given the tile breakdown is identical for the mipmaps of each array slice.

On Tier 2 and higher, the driver must not pack a mip level that fills at least one standard tile in every dimension. The runtime removes the device if the driver violates this rule. For a mip level at least one tile wide but less than one tile high, the driver can use custom packing. Standard tiling is preferable when possible because it lets the application manage individual tiles.

<a id="tiled-driver-types"></a>

#### Common driver tile coordinates and regions

<a id="shared-driver-tile-coordinates-and-regions"></a>

```cpp
typedef struct D3D12DDI_TILED_RESOURCE_COORDINATE
{
    // Coordinate values below index tiles (not pixels or bytes).
    UINT X; // Used for buffer, 1D, 2D, 3D
    UINT Y; // Used for 2D, 3D
    UINT Z; // Used for 3D
    UINT Subresource; // indexes into mips, arrays. Used for 1D, 2D, 3D
    // For mipmaps that are packed into a single tile, any subresource
    // value that indicates any of the packed mips all refer to the same tile.
} D3D12DDI_TILED_RESOURCE_COORDINATE;
```

```cpp
typedef struct D3D12DDI_TILE_REGION_SIZE
{
    UINT NumTiles;
    BOOL UseBox;  // TRUE: Uses width/height/depth parameters below to define the region.
                  //   Width*Height*Depth must match NumTiles above.  (While
                  //   this looks like redundant information, the application likely has to know
                  //   how many tiles are involved anyway.)
                  //   The downside to using the box parameters is that one update region cannot
                  //   span mipmaps (though it can span array slices via the depth parameter).
                  //
                  // FALSE: Ignores width/height/depth parameters - NumTiles just traverses tiles in
                  //   the resource linearly across x, then y, then z (as applicable) then spilling over
                  //   mips/arrays in subresource order.  Useful for just mapping an entire resource
                  //   at once.
                  //
                  // In either case, the starting location for the region within the resource
                  // is specified as a separate parameter outside this struct.

    UINT Width;   // Used for buffer, 1D, 2D, 3D
    UINT16 Height; // Used for 2D, 3D
    UINT16 Depth; // For 3D or arrays.  For arrays, advancing in depth skips to next slice of same mip size.
} D3D12DDI_TILE_REGION_SIZE;
```

<a id="tiled-driver-callbacks"></a>

#### Mapping, mip packing and capability DDIs

```cpp
typedef enum D3D12DDI_TILED_RESOURCES_TIER
{
    D3D12DDI_TILED_RESOURCES_TIER_NOT_SUPPORTED  = 0,
    D3D12DDI_TILED_RESOURCES_TIER_1              = 1,
    D3D12DDI_TILED_RESOURCES_TIER_2              = 2,
    D3D12DDI_TILED_RESOURCES_TIER_3              = 3,
    D3D12DDI_TILED_RESOURCES_TIER_0117_4         = 4,
} D3D12DDI_TILED_RESOURCES_TIER;
```

Drivers report Tier 4 through `D3D12DDI_TILED_RESOURCES_TIER_0117_4` starting at DDI version 0117. Reporting Tier 4 requires supporting and testing the [arrayed packed mip](#arrayed-packed-mips) resource shape.

```cpp
typedef enum D3D12DDI_TILE_MAPPING_FLAGS
{
    D3D12DDI_TILE_MAPPING_FLAG_NONE = 0x0, // Constant for no flags
    D3D12DDI_TILE_MAPPING_FLAG_NO_HAZARD = 0x1,
} D3D12DDI_TILE_MAPPING_FLAGS;
```

```cpp
typedef enum D3D12DDI_TILE_RANGE_FLAGS
{
    D3D12DDI_TILE_RANGE_FLAG_NONE = 0x0, // Constant for no flags
    D3D12DDI_TILE_RANGE_FLAG_NULL = 0x1,
    D3D12DDI_TILE_RANGE_FLAG_SKIP = 0x2,
    D3D12DDI_TILE_RANGE_FLAG_REUSE_SINGLE_TILE = 0x4,
} D3D12DDI_TILE_RANGE_FLAGS;
```

The common driver options payload, including `TiledResourcesTier`, is [`D3D12DDI_D3D12_OPTIONS_DATA_0089`](devices-and-capabilities.md#d3d12ddi_d3d12_options_data_0089).

For tiled multisample quality levels, see [`PFND3D12DDI_CHECKMULTISAMPLEQUALITYLEVELS`](formats.md#driver-multisample-quality) and its `D3D12DDI_MULTISAMPLE_QUALITY_LEVEL_FLAG_TILED_RESOURCE` flag.

Tiled resource creation uses the common [creation payload](#heap-resource-driver-types), [lifecycle](#heap-resource-lifecycle-ddis) and [allocation query](#resource-query-ddis).

##### PFND3D12DDI_UPDATETILEMAPPINGS

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_UPDATETILEMAPPINGS )( D3D12DDI_HCOMMANDQUEUE hCommandQueue, D3D12DDI_HRESOURCE hResource,
    UINT NumTiledResourceRegions,
    _In_reads_(NumTiledResourceRegions) const D3D12DDI_TILED_RESOURCE_COORDINATE* pResourceRegionStartCoords,
    _In_reads_opt_(NumTiledResourceRegions) const D3D12DDI_TILE_REGION_SIZE* pResourceRegionSizes,
    D3D12DDI_HHEAP hHeap, UINT NumRanges,
    _In_reads_opt_(NumRanges) const D3D12DDI_TILE_RANGE_FLAGS* pRangeFlags,
    _In_reads_opt_(NumRanges) const UINT* pHeapStartOffsets,
    _In_reads_opt_(NumRanges) const UINT* pRangeTileCounts,
    D3D12DDI_TILE_MAPPING_FLAGS Flags );
```

##### PFND3D12DDI_COPYTILEMAPPINGS

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_COPYTILEMAPPINGS )( D3D12DDI_HCOMMANDQUEUE hCommandQueue,
    D3D12DDI_HRESOURCE hDstResource, _In_ const D3D12DDI_TILED_RESOURCE_COORDINATE* pDstRegionStartCoord,
    D3D12DDI_HRESOURCE hSrcResource, _In_ const D3D12DDI_TILED_RESOURCE_COORDINATE* pSrcRegionStartCoord,
    _In_ const D3D12DDI_TILE_REGION_SIZE* pRegionSize, D3D12DDI_TILE_MAPPING_FLAGS Flags );
```

##### PFND3D12DDI_GETMIPPACKING

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_GETMIPPACKING )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HRESOURCE hTiledResource,
    _Out_ UINT* pNumPackedMips,
    _Out_ UINT* pNumTilesForPackedMips
);
```

<a id="residency-driver"></a>

### Driver residency responsibilities

<a id="residency-driver-interfaces"></a>

#### Current residency calls and runtime callbacks

```cpp
typedef enum D3D12DDI_HANDLETYPE
{
    D3D12DDI_HT_COMMAND_QUEUE                       = 19,
    D3D12DDI_HT_COMMAND_ALLOCATOR                   = 20,
    D3D12DDI_HT_PIPELINE_STATE                      = 21,
    D3D12DDI_HT_COMMAND_LIST                        = 22,
    D3D12DDI_HT_FENCE                               = 23,
    D3D12DDI_HT_DESCRIPTOR_HEAP                     = 24,
    D3D12DDI_HT_HEAP                                = 25,
    D3D12DDI_HT_QUERY_HEAP                          = 27,
    D3D12DDI_HT_COMMAND_SIGNATURE                   = 28,
    D3D12DDI_HT_0010_PIPELINE_LIBRARY               = 29,
    D3D12DDI_HT_0020_VIDEO_DECODER                  = 30,
    D3D12DDI_HT_0020_VIDEO_PROCESSOR                = 32,
    D3D12DDI_HT_0012_RESOURCE                       = 34,
    D3D12DDI_HT_PASS                                = 35,
    D3D12DDI_HT_0030_CRYPTOSESSION                  = 36,
    D3D12DDI_HT_0030_CRYPTOSESSIONPOLICY            = 37,
    D3D12DDI_HT_0030_PROTECTEDRESOURCESESSION       = 38,
    D3D12DDI_HT_0032_VIDEO_DECODER_HEAP             = 39,
    D3D12DDI_HT_0040_COMMAND_POOL                   = 40,
    D3D12DDI_HT_0040_COMMAND_RECORDER               = 41,
    D3D12DDI_HT_0054_STATE_OBJECT                   = 42,
    D3D12DDI_HT_METACOMMAND                         = 43,
    D3D12DDI_HT_0050_SCHEDULINGGROUP                = 44,
    D3D12DDI_HT_0053_VIDEO_MOTION_ESTIMATOR         = 45,
    D3D12DDI_HT_0053_VIDEO_MOTION_VECTOR_HEAP       = 46,
    D3D12DDI_HT_0061_VIDEO_EXTENSION_COMMAND        = 47,

    D3D12DDI_HT_0080_VIDEO_ENCODER                  = 48,
    D3D12DDI_HT_0080_VIDEO_ENCODER_HEAP             = 49,

} D3D12DDI_HANDLETYPE;
```

```cpp
typedef struct D3D12DDI_HANDLE_AND_TYPE
{
    VOID* Handle;
    D3D12DDI_HANDLETYPE Type;
} D3D12DDI_HANDLE_AND_TYPE;
```

```cpp
typedef struct D3D12DDIARG_MAKERESIDENT_0001
{
    UINT NumAdapters;
    _Field_size_(NumAdapters) CONST D3D12DDI_HRTPAGINGQUEUE* pRTPagingQueue;
    UINT NumObjects;
    _Field_size_(NumObjects) CONST D3D12DDI_HANDLE_AND_TYPE* pObjects;
    D3DDDI_MAKERESIDENT_FLAGS Flags;

    _Field_size_(NumAdapters) UINT64* pPagingFenceValue;    // out: Fence to wait on
    UINT WaitMask;                                          // out: Bit "i" is set if PagingFenceValue[i] is valid.  Only if MakeResident returns E_PENDING.
} D3D12DDIARG_MAKERESIDENT_0001;
```

```cpp
typedef struct D3D12DDIARG_EVICT
{
    UINT NumObjects;
    _Field_size_(NumObjects) CONST D3D12DDI_HANDLE_AND_TYPE* pObjects;
    D3DDDI_EVICT_FLAGS Flags;

} D3D12DDIARG_EVICT;
```

Each `pObjects` entry identifies a driver object by its handle and type. The runtime may batch requests and substitute the implicit heap for a committed resource.

`pRTPagingQueue` contains one opaque runtime paging queue handle per adapter. The driver passes the handle for the corresponding adapter to `MakeResidentCb` along with `hRTDevice` and the allocation request. `EvictCb` takes the device handle and eviction request without a paging queue.

The driver translates the objects and residency flags into kernel allocation handles and flags.

If the driver accepts a `MakeResident` request but paging is still in progress, it returns `E_PENDING`. It must set at least one bit in `WaitMask`. Each set bit `i` identifies a paging queue in `pRTPagingQueue[i]` and the fence value to wait for in `pPagingFenceValue[i]`. Only bits below `NumAdapters` are valid.

The runtime uses only the fence values selected by `WaitMask`, and only on `E_PENDING`. Fence values from different paging queues cannot be compared. A successful return requires no paging wait.

The runtime combines pending dependencies separately for each paging queue. [MakeResident](#make-resident) waits for those dependencies. [EnqueueMakeResident](#enqueue-make-resident) orders them before the application fence signal.

The `MakeResident` DDI call specifies an array of handles that must be translated to an array of `D3DKMT_HANDLE`s. Because the driver may group multiple allocations in a resource, it is possible that multiple calls to `MakeResidentCb` may be required to satisfy the request. It is imperative that drivers that need to do this are able to return the proper fence value to user mode. If VidMm detects that an array of allocations is already made resident, it may return `STATUS_PENDING` while also providing a fence value that is older than the current batch. The runtime translates the kernel status into the callback's `HRESULT`; pending is reported as `E_PENDING`. The driver must detect this condition, and return not the "newest" fence, but instead must use the "max" fence across callbacks for the same paging queue that return `E_PENDING` (using the applicable paging counter width and wraparound ordering).

The driver `MakeResident` and `Evict` entry points support multiple threads calling into them simultaneously, so the driver must use fine-grained synchronization when appropriate. The driver must forward the flags passed in to both `MakeResident` and `Evict` to the callback routines, and report MakeResident's resulting paging fence dependencies through its pending outputs.

For a driver `MakeResident` residency batch, drivers must obey the "all or nothing" policy. That is, a call to `MakeResident` must fully succeed, or fully fail, and cannot return to the caller with a partially resident state. The runtime manages return values from kernel in the callback routine, as well as cleanup involved with batching during the runtime's `MakeResident` call. When the driver translates the driver objects to the appropriate `D3DKMT_HANDLE` array for the callback routine, it may process resources that contain more than one allocation per resource. Therefore the driver is required to do one of two things:

- Ensure that the array used to hold the `D3DKMT_HANDLE`s is large enough to accommodate all allocations in one batch. All failure cases will then be handled in the callback routine in the runtime.
- The other option is to batch calls internally to the callback routine. While this is discouraged if the previous method can be done, it may be unavoidable to achieve optimal performance requirements. In this case it is absolutely critical that the driver cleanup all failure cases. This means that if the array is translated to two batches, and the callback routine returns an error on the second batch, the driver must manually call `EvictCb` on the first batch.

The requirement to roll back earlier batches when a residency batch fails covers the residency work, not a later failure to submit an asynchronous completion signal.

##### PFND3D12DDI_MAKERESIDENT_0001

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_MAKERESIDENT_0001 )(
     D3D12DDI_HDEVICE hDevice, D3D12DDIARG_MAKERESIDENT_0001* pArgs );
```

##### PFND3D12DDI_EVICT2

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_EVICT2 )(
     D3D12DDI_HDEVICE hDevice, CONST D3D12DDIARG_EVICT* pArgs );
```

##### PFND3D12DDI_MAKERESIDENT_CB

```cpp
typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_MAKERESIDENT_CB)(
    _In_    D3D12DDI_HRTDEVICE hRTDevice,
    _In_    D3D12DDI_HRTPAGINGQUEUE hRTPagingQueue,
    _Inout_ D3DDDI_MAKERESIDENT* pArgs
    );
```

###### Parameters

`pArgs`

[in, out] Kernel allocation residency request and returned paging fence information.

##### PFND3D12DDI_EVICT_CB

```cpp
typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_EVICT_CB)(
    _In_    D3D12DDI_HRTDEVICE hRTDevice,
    _In_ const D3DDDICB_EVICT* pArgs
    );
```

<a id="resident-destruction-driver"></a>

### Resident object destruction

The driver must set the `AssumeNotInUse` and `SynchronousDestroy` flags when calling `DeallocateCB` for any DXGK allocations associated with the DDI handles that support residency operations. Heaps and resources are the DDI handle types most commonly associated with residency operations.

The driver should be able to set these flags for all DXGK allocations; but it's possible a few internal UMD allocations may still require different flag settings.

The application expects the residency budget to be immediately affected by the destruction of heaps & resources, and keeps tighter control of CPU work with these flags always set. If the flags are not used, a two-second compute task can cause large heap destructions to be wastefully deferred when that compute task is known to not use those heaps. And, DXGK asynchronous processing for deallocation can cause glitches on the render thread.

### Downlevel video memory budget query

```cpp
typedef struct D3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054
{
    UINT64 Budget;
    UINT64 CurrentUsage;
} D3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054;

typedef enum D3D12DDI_MEMORY_SEGMENT_GROUP_0054
{
    D3D12DDI_MEMORY_SEGMENT_GROUP_0054_LOCAL,
    D3D12DDI_MEMORY_SEGMENT_GROUP_0054_NON_LOCAL,
} D3D12DDI_MEMORY_SEGMENT_GROUP_0054;
```

#### PFND3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054

```cpp
typedef void (APIENTRY* PFND3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054)(
    D3D12DDI_HDEVICE hDevice, UINT NodeIndex, D3D12DDI_MEMORY_SEGMENT_GROUP_0054 MemorySegmentGroup, _Out_ D3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054* pVideoMemoryInfo);
```

The downlevel `QueryVideoMemoryInfo` DDI reports `Budget` and `CurrentUsage` in bytes.

##### Parameters

`pVideoMemoryInfo`

[out] Receives video memory budget and usage information.

### Offering and reclaiming storage

The runtime passes driver object handles and types to `OfferResources` and `ReclaimResources`. The driver passes the corresponding kernel allocation handles to the allocation callbacks.

The system may discard the contents of offered allocations. On reclaim, the callback can report discarded allocations and the driver reports discarded objects in `pDiscarded`. Discarded contents must be restored before use.

If `ReclaimResources` returns `E_PENDING`, the runtime must wait for the paging fences selected by `WaitMask` before submitting work that uses the objects. Each fence value belongs to its own paging queue. The [residency ordering and lifetime rules](#residency-driver-interfaces) apply whether or not the system discarded the contents.

```cpp
typedef struct _D3D12DDICB_OFFERALLOCATIONS
{
    _In_ UINT                                       NumAllocations;
    _In_reads_(NumAllocations) CONST D3DKMT_HANDLE* HandleList;            // in:  array of allocation handles.
    _In_ D3DDDI_OFFER_PRIORITY                      Priority;              // in:  priority with which to offer the allocations
} D3D12DDICB_OFFERALLOCATIONS;

typedef struct _D3D12DDICB_RECLAIMALLOCATIONS2
{
    _In_ UINT                                       NumAllocations;
    _In_reads_(NumAllocations) CONST D3DKMT_HANDLE* HandleList;
    _Out_writes_all_opt_(NumAllocations) BOOL*      pDiscarded;            // out: optional array of booleans specifying whether each resource or allocation was discarded.
    _Out_ UINT64                                    PagingFenceValue;      // out: The paging fence to synchronize against before submitting work to the GPU which
                                                                           //      references any of the resources or allocations in the provided arrays
} D3D12DDICB_RECLAIMALLOCATIONS2;
```

```cpp
typedef struct D3D12DDIARG_OFFERRESOURCES
{
    UINT NumObjects;
    _Field_size_(NumObjects) CONST D3D12DDI_HANDLE_AND_TYPE* pObjects;
#if D3D_UMD_INTERFACE_VERSION >= D3D_UMD_INTERFACE_VERSION_WDDM1_3
    D3DDDI_OFFER_PRIORITY Priority;
#else
    UINT Reserved;
#endif
} D3D12DDIARG_OFFERRESOURCES;

typedef struct D3D12DDIARG_RECLAIMRESOURCES_0001
{
    UINT NumAdapters;
    _Field_size_(NumAdapters) CONST D3D12DDI_HRTPAGINGQUEUE* pRTPagingQueue;
    UINT NumObjects;
    _Field_size_(NumObjects) CONST D3D12DDI_HANDLE_AND_TYPE* pObjects;
    _Field_size_(NumObjects) BOOL* pDiscarded;
    _Field_size_(NumAdapters) UINT64* pPagingFenceValue;    // out: Fence to wait on
    UINT WaitMask;                                          // out: Bit "i" is set if PagingFenceValue[i] is valid.  Valid when ReclaimResources returns E_PENDING.
} D3D12DDIARG_RECLAIMRESOURCES_0001;
```

#### PFND3D12DDI_OFFERALLOCATIONS_CB

```cpp
typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_OFFERALLOCATIONS_CB)(
    _In_ D3D12DDI_HRTDEVICE hRTDevice,
    _In_ CONST D3D12DDICB_OFFERALLOCATIONS* pArgs
    );
```

##### Parameters

`pArgs`

[in] Allocation handles and offer priority.

#### PFND3D12DDI_RECLAIMALLOCATIONS2_CB

```cpp
typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_RECLAIMALLOCATIONS2_CB)(
    _In_    D3D12DDI_HRTDEVICE hRTDevice,
    _In_    D3D12DDI_HRTPAGINGQUEUE hRTPagingQueue,
    _Inout_ D3D12DDICB_RECLAIMALLOCATIONS2* pArgs
    );
```

##### Parameters

`pArgs`

[in, out] Allocation handles and returned discard and paging fence information.

#### PFND3D12DDI_OFFERRESOURCES

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_OFFERRESOURCES )(
     D3D12DDI_HDEVICE hDevice, CONST D3D12DDIARG_OFFERRESOURCES* pArgs );
```

#### PFND3D12DDI_RECLAIMRESOURCES_0001

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_RECLAIMRESOURCES_0001 )(
     D3D12DDI_HDEVICE hDevice, D3D12DDIARG_RECLAIMRESOURCES_0001* pArgs );
```

<a id="heap-mapping-ddis"></a>

### Heap mapping driver interfaces

The runtime caches successful heap mappings and serializes updates to the mapping reference count. Nested [`Map`](#resource-map) calls need not repeat `MapHeap`. The runtime calls `UnmapHeap` when [`Unmap`](#resource-unmap) releases the final mapping reference.

CPU-accessible heaps can be mapped at the DDI level, even while the GPU is busy reading or writing to the resource.

#### PFND3D12DDI_MAPHEAP

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_MAPHEAP )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HHEAP hHeap, _Out_ VOID** ppData );
```

##### Parameters

`ppData`

[out] Receives the CPU address of the mapped heap.

#### PFND3D12DDI_UNMAPHEAP

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_UNMAPHEAP )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HHEAP hHeap );
```

<a id="subresource-info-ddi"></a>

### PFND3D12DDI_CHECKSUBRESOURCEINFO

```cpp
typedef struct D3D12DDI_SUBRESOURCE_INFO
{
    UINT64 Offset;
    UINT64 RowStride;
    UINT64 DepthStride;
    UINT16 RowBytePreSwizzleOffset;
    UINT16 ColumnPreSwizzleOffset;
    UINT16 DepthPreSwizzleOffset;
} D3D12DDI_SUBRESOURCE_INFO;

typedef VOID ( APIENTRY* PFND3D12DDI_CHECKSUBRESOURCEINFO )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HRESOURCE hResource, UINT Subresource, _Out_ D3D12DDI_SUBRESOURCE_INFO* pSubresourceInfo );
```

The driver reports the subresource offset relative to the start of the resource, the row and depth strides, and the offsets before swizzling. The runtime uses this information to map the resource and convert its layout for [CPU transfers](#cpu-subresource-transfers). These values describe the actual resource layout rather than the [copyable footprint](#copyable-footprints).

<a id="hardware-memory-access"></a>

### Hardware memory access requirements

The GPU must read and write data to and from memory pages. When such pages are accessible by the CPU, they must be able to be marked as write-back or write-combine for the CPU. The GPU must support single-dimensional buffer and multidimensional texture accesses on these pages for all GPU operations, subject to resource restrictions and undefined behavior.

The following GPU write operations are well-defined, such that the CPU and/ or other GPU engines can guarantee writes to heaps without losing memory write operations. Bytes within row padding must not be modified.
1. Copy, resolve, stream output, decoder, encoder, and capture GPU-write operations modify only the bytes in the destination resource where each copied texel data resides, as specified by the operation.
2. UAV write operations modify only the bytes in the destination resource in which the modified UAV element resides.

For the regions affected by copies, clears, resolves and discards, see [Resource operations](resource-operations.md#resource-operations). The [transfer footprint](resource-operations.md#copy-representation) and [pitch requirements](resource-operations.md#copy-pitch) describe the transfer layout, not the internal layout of an opaque texture.

GPUs capable of I/O coherence must use it when write-back is required or chosen for pages that reside in physical system memory.

D3D12 allows metadata on all textures, not just those with `RENDER_TARGET` or `DEPTH_STENCIL` flags. However, any metadata on non-RT/DS textures must not require full subresource copies for initialization. Instead, the metadata must be robust enough to honor the app initializing each texel, discretely, from all possible initial physical memory values.
