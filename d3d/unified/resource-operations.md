<a id="resource-operations"></a>

# Resource operations

<a id="recording-and-access"></a>

## Recording, access and availability

<ins><!-- d3d12-review-inline:begin:resource-operations:queue-matrix:0:authored:opus-chapter-intro -->Resource operations are recorded GPU commands that copy, clear, resolve, discard, convert or directly write resource contents. See [command list type compatibility](execution.md#list-types-resources) for the supported recording types.<!-- d3d12-review-inline:end:resource-operations:queue-matrix:0:authored:opus-chapter-intro --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:queue-matrix:2:authored:migration-b9e7677c4db98c0a-0 -->Ordinary copy, clear, resolve, discard and matrix conversion methods must not be called inside an open render pass. Render pass beginning/ending clear, resolve and discard accesses are different operations, governed by the [pass access types](output-merger.md#render-pass-access).<!-- d3d12-review-inline:end:resource-operations:queue-matrix:2:authored:migration-b9e7677c4db98c0a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:queue-matrix:3:authored:migration-308223624edccf3f-0 -->Recording failure and `Close` results follow [command list errors](execution.md#close).<!-- d3d12-review-inline:end:resource-operations:queue-matrix:3:authored:migration-308223624edccf3f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:28:modified:offline -->See [atomic buffer copies](#atomic-buffer-copies), [immediate buffer writes](#immediate-buffer-writes) and video discard ([decode](#id3d12videodecodecommandlist-discardresource), [process](#id3d12videoprocesscommandlist-discardresource), [encode](#id3d12videoencodecommandlist-discardresource)) for the recording rules for those commands.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:28:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:200:authored:ordinary-route -->[Asynchronous commands](#async-commands) have separate [recording and synchronization requirements](#async-recording). The legacy alternative below applies only to operations with defined legacy states.<!-- d3d12-review-inline:end:resource-operations:async621:200:authored:ordinary-route --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:access-table:0:authored:migration-dedd9c8d8afe6be8-0 -->The application must supply the access/layout appropriate to the operation under [enhanced barriers](synchronization.md#barrier-access). The legacy alternative uses [resource states](synchronization.md#legacy-resource-states), including [promotion/decay](synchronization.md#legacy-promotion-and-decay).<!-- d3d12-review-inline:end:resource-operations:access-table:0:authored:migration-dedd9c8d8afe6be8-0 --></ins>

<!-- d3d12-review-alert:begin:resource-operations:access-table:1:authored:migration-c51fb10121d06b48-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Operation/use | Enhanced access | Texture layout where applicable | Legacy state |
> |---|---|---|---|
> | Copy source / destination, including the direction selected by `CopyTiles` | `COPY_SOURCE` / `COPY_DEST` | Copy-compatible source/destination layout, or a [common layout](synchronization.md#barrier-free-access) | `COPY_SOURCE` / `COPY_DEST` |
> | RTV clear | `RENDER_TARGET` | `RENDER_TARGET` | `RENDER_TARGET` |
> | DSV clear, selected aspect | `DEPTH_STENCIL_WRITE` | `DEPTH_STENCIL_WRITE` | `DEPTH_WRITE` |
> | UAV clear | `UNORDERED_ACCESS` | UAV-compatible layout | `UNORDERED_ACCESS` |
> | Resolve source / destination | `RESOLVE_SOURCE` / `RESOLVE_DEST` | Resolve-compatible source/destination layout | `RESOLVE_SOURCE` / `RESOLVE_DEST` |
> | [Matrix conversion](#convertlinearalgebramatrix) source / destination | `SHADER_RESOURCE` / `UNORDERED_ACCESS` | Not applicable (buffers) | `NON_PIXEL_SHADER_RESOURCE` / `UNORDERED_ACCESS` |

<!-- d3d12-review-alert:end:resource-operations:access-table:1:authored:migration-c51fb10121d06b48-0 -->

<ins><!-- d3d12-review-inline:begin:resource-operations:access-table:2:authored:migration-3018dc997c21ec28-0 -->The access names in this table have the `D3D12_BARRIER_ACCESS_` prefix, layouts have `D3D12_BARRIER_LAYOUT_`, and legacy states have `D3D12_RESOURCE_STATE_`. Buffers have no transitionable texture layout. See [queue/layout/access compatibility](synchronization.md#queue-compatibility) and [legacy COMMON state](synchronization.md#d3d12-resource-states).<!-- d3d12-review-inline:end:resource-operations:access-table:2:authored:migration-3018dc997c21ec28-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:53:modified:offline -->See [DiscardResource](#discardresource) for access requirements by command list type and resource flags. In-place [decompression](#regional-resolve-support) uses resolve-source access for both the source and destination.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:53:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:sync-links:0:authored:migration-28409a11efd95aca-0 -->The copy, resolve and clear scopes are [`D3D12_BARRIER_SYNC_COPY`, `D3D12_BARRIER_SYNC_RESOLVE`, `D3D12_BARRIER_SYNC_RENDER_TARGET`, `D3D12_BARRIER_SYNC_DEPTH_STENCIL`, and `D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW`](synchronization.md#barrier-sync). The UAV-clear scope is not the compute shading scope. See [matrix conversion synchronization](synchronization.md#matrix-conversion-sync) for conversion reads and writes. [Barrier-free access](synchronization.md#barrier-free-access) and [model interoperation](synchronization.md#model-interoperation) determine which dependencies require barriers; ordinary UAV clears do not obtain an implicit dispatch ordering guarantee.<!-- d3d12-review-inline:end:resource-operations:sync-links:0:authored:migration-28409a11efd95aca-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:protected-interactions:0:authored:migration-5aa36772b37136bf-0 -->For protected resource operations, the [output protection rule](resources.md#protected-resource-sessions) requires the output to be protected whenever an operation reads protected input. This includes ordinary copies and resolves. Copying protected contents to an unprotected destination is not permitted. See [command list protection](command-list-state.md#protection) and [protected resource creation](resources.md#protected-creation).<!-- d3d12-review-inline:end:resource-operations:protected-interactions:0:authored:migration-5aa36772b37136bf-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:owners:2:authored:migration-1dadebcee542a3e4-0 -->See [predicate state](counters-queries-and-predication.md#predicate-state) and [predication operation matrix](counters-queries-and-predication.md#predication-operation-matrix).<!-- d3d12-review-inline:end:resource-operations:owners:2:authored:migration-1dadebcee542a3e4-0 --></ins>

<a id="async-commands"></a>

## Asynchronous commands

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:8:authored:intro -->`ID3D12GraphicsCommandList12` extends `ID3D12GraphicsCommandList11` with copy, resolve, clear and fill commands. Independent operations can overlap. The application must not assume that ordinary copy, clear or resolve commands serialize with these commands.<!-- d3d12-review-inline:end:resource-operations:async621:8:authored:intro --></ins>

<a id="d3d12_async_commands_impl"></a>

### D3D12_ASYNC_COMMANDS_IMPL

#### Declaration

```cpp
typedef enum D3D12_ASYNC_COMMANDS_IMPL
{
    D3D12_ASYNC_COMMANDS_IMPL_NOT_SUPPORTED    = 0,
    D3D12_ASYNC_COMMANDS_IMPL_FALLBACK         = 1,
    D3D12_ASYNC_COMMANDS_IMPL_NATIVE           = 2,
} D3D12_ASYNC_COMMANDS_IMPL;
```

#### Constants

`D3D12_ASYNC_COMMANDS_IMPL_NOT_SUPPORTED`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:9:authored:d3d12_async_commands_impl-D3D12_ASYNC_COMMANDS_IMPL_NOT_SUPPORTED -->The device does not support asynchronous commands.<!-- d3d12-review-inline:end:resource-operations:async621:9:authored:d3d12_async_commands_impl-D3D12_ASYNC_COMMANDS_IMPL_NOT_SUPPORTED --></ins>

`D3D12_ASYNC_COMMANDS_IMPL_FALLBACK`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:10:authored:d3d12_async_commands_impl-D3D12_ASYNC_COMMANDS_IMPL_FALLBACK -->The device uses the [runtime fallback](#async-runtime-fallback).<!-- d3d12-review-inline:end:resource-operations:async621:10:authored:d3d12_async_commands_impl-D3D12_ASYNC_COMMANDS_IMPL_FALLBACK --></ins>

`D3D12_ASYNC_COMMANDS_IMPL_NATIVE`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:11:authored:d3d12_async_commands_impl-D3D12_ASYNC_COMMANDS_IMPL_NATIVE -->The device supports the commands natively.<!-- d3d12-review-inline:end:resource-operations:async621:11:authored:d3d12_async_commands_impl-D3D12_ASYNC_COMMANDS_IMPL_NATIVE --></ins>

<a id="d3d12_feature_data_async_commands"></a>

### D3D12_FEATURE_DATA_ASYNC_COMMANDS

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_ASYNC_COMMANDS
{
    D3D12_ASYNC_COMMANDS_IMPL Impl;
} D3D12_FEATURE_DATA_ASYNC_COMMANDS;
```

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:13:authored:selector -->[ID3D12Device::CheckFeatureSupport](devices-and-capabilities.md#id3d12device-checkfeaturesupport) uses this structure with `D3D12_FEATURE_ASYNC_COMMANDS`.<!-- d3d12-review-inline:end:resource-operations:async621:13:authored:selector --></ins>

#### Members

[`Impl`](#d3d12_async_commands_impl)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:12:authored:d3d12_feature_data_async_commands-Impl -->Output. Identifies the implementation selected for this device.<!-- d3d12-review-inline:end:resource-operations:async621:12:authored:d3d12_feature_data_async_commands-Impl --></ins>

<a id="async-runtime-fallback"></a>

### Runtime fallback

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:222:authored:fallback -->If the driver supports asynchronous commands natively, the device uses the native implementation. Otherwise, the runtime can implement these commands on devices that support enhanced barriers if the application [enables fallback before device creation](devices-and-capabilities.md#async-fallback).<!-- d3d12-review-inline:end:resource-operations:async621:222:authored:fallback --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:17:authored:bundle -->The fallback implementation requires a direct command list for [`ClearBoundDepthStencilView`](#clearbounddepthstencilview) and [`ClearBoundRenderTargetViews`](#clearboundrendertargetviews). Recording either command in a bundle with fallback causes [Close](execution.md#close) to fail with `E_FAIL`.<!-- d3d12-review-inline:end:resource-operations:async621:17:authored:bundle --></ins>

<a id="async-recording"></a>

### Recording and dependencies

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:14:authored:recording -->In an otherwise valid recording context, if `Impl` is `D3D12_ASYNC_COMMANDS_IMPL_NOT_SUPPORTED`, recording an asynchronous command invalidates the command list with `E_INVALIDARG`. See [command list errors](execution.md#close).<!-- d3d12-review-inline:end:resource-operations:async621:14:authored:recording --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:15:authored:matrix -->The table lists render pass restrictions and the [synchronization](synchronization.md#barrier-sync) and [access](synchronization.md#barrier-access) scopes. The prefixes are `D3D12_BARRIER_SYNC_` and `D3D12_BARRIER_ACCESS_`.<!-- d3d12-review-inline:end:resource-operations:async621:15:authored:matrix --></ins>

<!-- d3d12-review-alert:begin:resource-operations:async621:16:authored:contexts -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Method | Inside a render pass on DIRECT | Sync scope | Resource access |
> |---|---|---|---|
> | [CopyBufferRegions](#copybufferregions), [CopyTextureRegions](#copytextureregions), [CopyResources](#copyresources), [CopyTilesAsync](#copytilesasync) | No | `COPY` | `COPY_SOURCE`, `COPY_DEST` |
> | [ResolveSubresourceRegionAsync](#resolvesubresourceregionasync) | No | `RESOLVE` | `RESOLVE_SOURCE`, `RESOLVE_DEST` except for in-place decompression |
> | [ResolveQueryDataAsync](counters-queries-and-predication.md#resolvequerydataasync) | No | `COPY` | `COPY_DEST` on the result buffer |
> | [ClearTextureSubresources](#cleartexturesubresources), [FillBuffers](#fillbuffers) | No | `COPY` | `COPY_DEST` |
> | [ClearBoundDepthStencilView](#clearbounddepthstencilview) | Yes | `DEPTH_STENCIL` | `DEPTH_STENCIL_WRITE` on selected aspects |
> | [ClearBoundRenderTargetViews](#clearboundrendertargetviews) | Yes | `RENDER_TARGET` | `RENDER_TARGET` |

<!-- d3d12-review-alert:end:resource-operations:async621:16:authored:contexts -->

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:210:authored:predicate-route -->The [predication operation matrix](counters-queries-and-predication.md#predication-operation-matrix) identifies which asynchronous operations use the active predicate.<!-- d3d12-review-inline:end:resource-operations:async621:210:authored:predicate-route --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:18:authored:ordering -->The application must use enhanced barriers to synchronize dependent accesses for these copies, resolves, texture clears and fills. It may use aggregate scopes that cover the required operations and accesses. [Bound clears](#bound-clears) follow raster order.<!-- d3d12-review-inline:end:resource-operations:async621:18:authored:ordering --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:19:authored:protection -->For `CopyBufferRegions`, `CopyResources` and `ResolveSubresourceRegionAsync`, the runtime records `E_INVALIDARG` if the source has a protected resource session but the destination does not.<!-- d3d12-review-inline:end:resource-operations:async621:19:authored:protection --></ins>

<a id="async-layouts"></a>

#### Texture layouts for asynchronous copies and clears

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:20:authored:layouts -->For `CopyTextureRegions` and `CopyResources`, the texture layout must allow the corresponding access on the [executing queue](synchronization.md#queue-compatibility). `ClearTextureSubresources` uses the destination layouts. The following names omit `D3D12_BARRIER_LAYOUT_`.<!-- d3d12-review-inline:end:resource-operations:async621:20:authored:layouts --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:21:authored:common -->Sources and destinations can use `COMMON`, `DIRECT_QUEUE_COMMON` or `COMPUTE_QUEUE_COMMON`. On a copy queue use `COMMON`.<!-- d3d12-review-inline:end:resource-operations:async621:21:authored:common --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:22:authored:destination -->Destinations can also use `COPY_DEST`, `DIRECT_QUEUE_COPY_DEST` or `COMPUTE_QUEUE_COPY_DEST`.<!-- d3d12-review-inline:end:resource-operations:async621:22:authored:destination --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:23:authored:source -->Sources can also use `COPY_SOURCE`, `DIRECT_QUEUE_COPY_SOURCE`, `COMPUTE_QUEUE_COPY_SOURCE`, `GENERIC_READ`, `DIRECT_QUEUE_GENERIC_READ` or `DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE`.<!-- d3d12-review-inline:end:resource-operations:async621:23:authored:source --></ins>

<a id="copy-representation"></a>

## Locations, regions and copy representation

<ins><!-- d3d12-review-inline:begin:resource-operations:index-and-footprints:0:authored:migration-87b33573ff2ad475-0 -->A texture copy location selects either a texture subresource or a placed footprint in a buffer. Texture subresources identify a mip, array slice and plane using the [canonical indexing rule](resources.md#subresources). A 3D texture's depth slices are not array subresources. Coordinates are relative to the selected mip/plane, not implicitly to mip zero.<!-- d3d12-review-inline:end:resource-operations:index-and-footprints:0:authored:migration-87b33573ff2ad475-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:index-and-footprints:1:authored:migration-918e9c50ab7b02ec-0 -->[`ID3D12Device::GetCopyableFootprints`](resources.md#get-copyable-footprints) computes adapter-independent transfer footprints, row counts, unpadded row sizes and the required total size, not an opaque GPU texture's physical layout.<!-- d3d12-review-inline:end:resource-operations:index-and-footprints:1:authored:migration-918e9c50ab7b02ec-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:index-and-footprints:2:authored:migration-64853a923eaec6d7-0 -->`D3D12_RECT` is the canonical signed, half-open [rectangle type](rasterization.md#d3d12-rect). A copy box uses unsigned coordinates and excludes its right, bottom and back bounds.<!-- d3d12-review-inline:end:resource-operations:index-and-footprints:2:authored:migration-64853a923eaec6d7-0 --></ins>

<a id="d3d12-texture-copy-type"></a>

### D3D12_TEXTURE_COPY_TYPE

#### Declaration

```cpp
typedef enum D3D12_TEXTURE_COPY_TYPE {
  D3D12_TEXTURE_COPY_TYPE_SUBRESOURCE_INDEX = 0,
  D3D12_TEXTURE_COPY_TYPE_PLACED_FOOTPRINT = 1
} D3D12_TEXTURE_COPY_TYPE;
```

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_TEXTURE_COPY_TYPE_SUBRESOURCE_INDEX` | Indicates a subresource, identified by an index, is to be copied. |
| `D3D12_TEXTURE_COPY_TYPE_PLACED_FOOTPRINT` | Indicates a placed footprint, identified by a [D3D12_PLACED_SUBRESOURCE_FOOTPRINT](#d3d12-placed-subresource-footprint) structure, is to be copied. |

#### Remarks

This enum is used by the [D3D12_TEXTURE_COPY_LOCATION](#d3d12-texture-copy-location) structure.

<a id="d3d12-texture-copy-location"></a>

### D3D12_TEXTURE_COPY_LOCATION

#### Declaration

```cpp
typedef struct D3D12_TEXTURE_COPY_LOCATION {
  ID3D12Resource          *pResource;
  D3D12_TEXTURE_COPY_TYPE Type;
  union {
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT PlacedFootprint;
    UINT                               SubresourceIndex;
  };
} D3D12_TEXTURE_COPY_LOCATION;
```

#### Members

`pResource`

Specifies the resource which will be used for the copy operation.
When **Type** is D3D12\_TEXTURE\_COPY\_TYPE\_PLACED\_FOOTPRINT, **pResource** must point to a buffer <ins><!-- d3d12-review-inline:begin:resource-operations:type-D3D12_TEXTURE_COPY_LOCATION:4:modified:migration-6e1a78fc1be329de-0 -->resource. When<!-- d3d12-review-inline:end:resource-operations:type-D3D12_TEXTURE_COPY_LOCATION:4:modified:migration-6e1a78fc1be329de-0 --></ins> **Type** is D3D12\_TEXTURE\_COPY\_TYPE\_SUBRESOURCE\_INDEX, **pResource** must point to a texture resource.

`Type`

Specifies which type of resource location this is: a subresource of a texture, or a description of a texture layout which can be applied to a buffer. This [D3D12_TEXTURE_COPY_TYPE](#d3d12-texture-copy-type) enum indicates which union member to use.

`PlacedFootprint`

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:132:modified:offline -->The texture layout, including the offset, dimensions and pitches, that describes part of a buffer for [CopyTextureRegion](#copytextureregion). See [D3D12_PLACED_SUBRESOURCE_FOOTPRINT](#d3d12-placed-subresource-footprint).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:132:modified:offline --></ins>

`SubresourceIndex`

Specifies the index of the subresource of an arrayed, mip-mapped, or planar texture <ins><!-- d3d12-review-inline:begin:resource-operations:type-D3D12_TEXTURE_COPY_LOCATION:10:authored:source-360e49116b080f18-0-0 -->that <!-- d3d12-review-inline:end:resource-operations:type-D3D12_TEXTURE_COPY_LOCATION:10:authored:source-360e49116b080f18-0-0 --></ins>should be used for the copy operation.

#### Remarks

Use this structure with [CopyTextureRegion](#copytextureregion).

<a id="d3d12-box"></a>

### D3D12_BOX

#### Declaration

```cpp
typedef struct D3D12_BOX {
  UINT left;
  UINT top;
  UINT front;
  UINT right;
  UINT bottom;
  UINT back;
} D3D12_BOX;
```

#### Members

`left`

The x position of the left hand side of the box.

`top`

The y position of the top of the box.

`front`

The z position of the front of the box.

`right`

The x position of the right hand side of the box, plus 1. This means that `right - left` equals the width of the box.

`bottom`

The y position of the bottom of the box, plus 1. This means that `bottom - top` equals the height of the box.

`back`

The z position of the back of the box, plus 1. This means that `back - front` equals the depth of the box.

#### Remarks

This structure is used by the methods [WriteToSubresource](resources.md#resource-write-to-subresource), [ReadFromSubresource](resources.md#resource-read-from-subresource) and [CopyTextureRegion](#copytextureregion).

<a id="d3d12-subresource-footprint"></a>

### D3D12_SUBRESOURCE_FOOTPRINT

#### Declaration

```cpp
typedef struct D3D12_SUBRESOURCE_FOOTPRINT {
  DXGI_FORMAT Format;
  UINT        Width;
  UINT        Height;
  UINT        Depth;
  UINT        RowPitch;
} D3D12_SUBRESOURCE_FOOTPRINT;
```

#### Members

`Format`

A [DXGI_FORMAT](formats.md#dxgi-format)-typed value that specifies the viewing format.

`Width`

The width of the subresource.

`Height`

The height of the subresource.

`Depth`

The depth of the subresource.

`RowPitch`

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:225:modified:offline -->The distance in bytes between successive rows. It must be at least the size of the data in one row. Unless `UnrestrictedBufferTextureCopyPitchSupported` is TRUE, it must be a multiple of `D3D12_TEXTURE_DATA_PITCH_ALIGNMENT` (256). See [pitch and placement](#copy-pitch).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:225:modified:offline --></ins>

#### Remarks

Use this structure in the [D3D12_PLACED_SUBRESOURCE_FOOTPRINT](#d3d12-placed-subresource-footprint) structure.

The helper structure is [CD3DX12_SUBRESOURCE_FOOTPRINT](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/cd3dx12-subresource-footprint).

<a id="d3d12-placed-subresource-footprint"></a>

### D3D12_PLACED_SUBRESOURCE_FOOTPRINT

#### Declaration

```cpp
typedef struct D3D12_PLACED_SUBRESOURCE_FOOTPRINT {
  UINT64                      Offset;
  D3D12_SUBRESOURCE_FOOTPRINT Footprint;
} D3D12_PLACED_SUBRESOURCE_FOOTPRINT;
```

#### Members

`Offset`

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:250:modified:offline -->The byte offset from the start of the parent resource to the start of the subresource.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:250:modified:offline --></ins>

This value must be aligned to D3D12\_TEXTURE\_DATA\_PLACEMENT\_ALIGNMENT (512) unless [D3D12_FEATURE_DATA_D3D12_OPTIONS13::UnrestrictedBufferTextureCopyPitchSupported](devices-and-capabilities.md#d3d12_feature_data_d3d12_options13) is TRUE.

`Footprint`

The format, width, height, depth, and row-pitch of the subresource, as a [D3D12_SUBRESOURCE_FOOTPRINT](#d3d12-subresource-footprint) structure.

#### Remarks

This structure is used in the [D3D12_TEXTURE_COPY_LOCATION](#d3d12-texture-copy-location) structure, and by [ID3D12Device::GetCopyableFootprints](resources.md#get-copyable-footprints).

All the data referenced by the footprint structure must fit within the bounds of the parent resource. If you use [GetCopyableFootprints](resources.md#get-copyable-footprints) to fill out the structure, the *pTotalBytes* output field indicates the required size of the resource.

This structure is <ins><!-- d3d12-review-inline:begin:resource-operations:type-D3D12_PLACED_SUBRESOURCE_FOOTPRINT:11 -->also used in a number<!-- d3d12-review-inline:end:resource-operations:type-D3D12_PLACED_SUBRESOURCE_FOOTPRINT:11 --></ins> of helper functions (refer to [Helper Structures and Functions for D3D12](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/helper-structures-and-functions-for-d3d12)).

<a id="copy-pitch"></a>

### Pitch, placement and unequal dimensions

```cpp
const UINT D3D12_TEXTURE_DATA_PITCH_ALIGNMENT = 256;
const UINT D3D12_TEXTURE_DATA_PLACEMENT_ALIGNMENT = 512;
```

<ins><!-- d3d12-review-inline:begin:resource-operations:pitch-constants:1:authored:migration-f633e3c9567f9f63-0 -->`D3D12_FEATURE_DATA_D3D12_OPTIONS13.UnrestrictedBufferTextureCopyPitchSupported` selects the relaxed buffer/texture copy alignment contract.<!-- d3d12-review-inline:end:resource-operations:pitch-constants:1:authored:migration-f633e3c9567f9f63-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:279:modified:offline -->With this feature, the offset and row pitch must be aligned to the size of a whole format unit. For example, `DXGI_FORMAT_R32G32B32A32_FLOAT` requires 16-byte alignment for both, the size of one texel.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:279:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:pitch-constants:1:authored:opus-otherwise-availability -->Otherwise the 256-byte row pitch and 512-byte placed footprint offset alignments apply. In both cases the footprint must fit the buffer, and the pitch must cover each complete row. The public OPTIONS13 capability structure is available with Windows 11 version 22H2 or DirectX Agility SDK 1.6 or later.<!-- d3d12-review-inline:end:resource-operations:pitch-constants:1:authored:opus-otherwise-availability --></ins>

#### Copies between dimensions

<ins><!-- d3d12-review-inline:begin:resource-operations:dimensions-gate:0:authored:migration-1eb7b0f35db46f88-0 -->`D3D12_FEATURE_DATA_D3D12_OPTIONS13.TextureCopyBetweenDimensionsSupported` reports support for `CopyTextureRegion` between textures of different dimensions. It does not apply to `CopyResource`, whose source and destination must be the same resource type.<!-- d3d12-review-inline:end:resource-operations:dimensions-gate:0:authored:migration-1eb7b0f35db46f88-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:dimensions-feature:0:modified:source-a27be58817f2903a-0-0 -->Examples include copying a slice of a 3D resource to a 2D resource or a row of a 3D or 2D resource to a 1D resource<!-- d3d12-review-inline:end:resource-operations:dimensions-feature:0:modified:source-a27be58817f2903a-0-0 --></ins>.

<a id="copy-formats"></a>

### Format, block and plane rules

<ins><!-- d3d12-review-inline:begin:resource-operations:copy-format-route:0:authored:migration-43075bdac4ee85ae-0 -->Ordinary copies preserve bits between identical formats or formats in the same typeless family. [Reinterpret copy](#reinterpret-copy) defines the equal-bit-width exceptions and 1:4 block/texel scaling. View format casting and explicit resource cast lists are separate [format casting](formats.md#casting) rules.<!-- d3d12-review-inline:end:resource-operations:copy-format-route:0:authored:migration-43075bdac4ee85ae-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:295:modified:offline -->For [CopyTextureRegion](#copytextureregion), block-compressed copy origins and box endpoints must be block-aligned. Pitches describe rows of blocks. See [BC logical dimensions, tails and outer edges](#bc-copy-edges).<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:295:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:copy-format-route:2:authored:migration-41bbf80b859471c8-0 -->For planar copies, the selected plane determines its element format, dimensions and subsampling alignment. See [buffer staging representations](formats.md#plane-buffer-layouts). A copy does not interleave the depth and stencil planes.<!-- d3d12-review-inline:end:resource-operations:copy-format-route:2:authored:migration-41bbf80b859471c8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:299:modified:offline -->`GetCopyableFootprints` returns row counts separately from unpadded row sizes. Within a footprint, the address of row `y` of depth slice `z` is the buffer base plus `Offset + z * slicePitch + y * RowPitch`. The slice pitch is the row pitch times the number of rows in a slice. Row padding is not additional texel data. See [resource write boundaries](resources.md#hardware-memory-access).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:299:modified:offline --></ins>

<a id="bc-copy-edges"></a>

#### BC logical dimensions, tails and outer edges

The [BC format and dimension contract](formats.md#bc-dimensions) defines the `UnalignedBlockTexturesSupported` capability and logical mip dimensions.

<ins><!-- d3d12-review-inline:begin:resource-operations:bc-tail-copies:0:authored:migration-007dc49d05db0546-0 -->`D3D12_FEATURE_D3D12_OPTIONS8` reports `UnalignedBlockTexturesSupported`. This is a texture dimension capability, not a general permission for unaligned interior copy offsets. Even when it is FALSE, less-detailed BC mips may have logical dimensions such as 6×6, 2×2 or 1×1. A whole selected small mip can be copied to a matching destination mip with zero destination offsets and a null source box.<!-- d3d12-review-inline:end:resource-operations:bc-tail-copies:0:authored:migration-007dc49d05db0546-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:bc-tail-copies:1:authored:migration-7cda4896726ba153-0 -->For BC1 a 2×2 mip occupies one 8-byte block; for BC7 a 1×1 mip occupies one 16-byte block. A 6-texel-wide BC mip has two stored blocks per row, with only the first two texels of the final block inside the logical width. Its logical right edge is 6, while its padded copy boundary is 8.<!-- d3d12-review-inline:end:resource-operations:bc-tail-copies:1:authored:migration-7cda4896726ba153-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:311:modified:offline -->For BC transfers, padded width and height are `4 * ceil(logical dimension / 4)`. For `CopyTextureRegion`, explicit source box endpoints and the sums of destination offsets and transfer extents are checked against those padded whole-block bounds, not just the logical texture width and height. Origins and endpoints must remain block-aligned. For a logical width of 6, copying the last block from `left = 4` uses `right = 8`, not 6. An explicit full 2×2 BC mip uses `left = top = 0` and `right = bottom = 4`. Its 2D box still uses `front = 0`, `back = 1`. The whole block is copied even where it exceeds the logical texture bounds. The same padded destination bounds permit the corresponding full block at a texture edge.<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:311:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:bc-tail-copies:3:authored:migration-75099198522983df-0 -->The padded block payload and buffer footprint pitch must not be substituted for logical mip dimensions. Conversely, the texture-edge exception does not extend the actual byte bounds of a backing buffer: every complete compressed block referenced by a placed footprint must fit that buffer. See [pitch and placement](#copy-pitch). A null source box selecting the whole mip and an explicit padded full-mip box both retain whole-block transfer behavior.<!-- d3d12-review-inline:end:resource-operations:bc-tail-copies:3:authored:migration-75099198522983df-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:209:authored:bc-route -->For block-compressed regions in `CopyTextureRegions`, see [D3D12_TEXTURE_COPY_REGION](#d3d12_texture_copy_region).<!-- d3d12-review-inline:end:resource-operations:async621:209:authored:bc-route --></ins>

<a id="plane-copy-layouts"></a>

#### Copyable plane and format unit layouts

<ins><!-- d3d12-review-inline:begin:resource-operations:plane-copy-table:0:authored:migration-7bfde44bcdea3c5d-0 -->For a supported planar resource format, the copyable plane layout uses the following dimensions and format families. `W` and `H` are the selected mip's dimensions; `ceil` rounds up.<!-- d3d12-review-inline:end:resource-operations:plane-copy-table:0:authored:migration-7bfde44bcdea3c5d-0 --></ins>

<!-- d3d12-review-alert:begin:resource-operations:plane-copy-table:1:authored:migration-ff408eab7600f2dd-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Resource format family | Plane | Transfer format family | Plane width | Plane height | Minimum pitch width in plane elements |
> |---|---:|---|---|---|---|
> | `NV12` | 0 | `R8_TYPELESS` | W | H | W |
> | `NV12` | 1 | `R8G8_TYPELESS` | ceil(W/2) | ceil(H/2) | ceil(W/2) |
> | `P010`, `P016` | 0 | `R16_TYPELESS` | W | H | W |
> | `P010`, `P016` | 1 | `R16G16_TYPELESS` | ceil(W/2) | ceil(H/2) | ceil(W/2) |
> | `P208` | 0 | `R8_TYPELESS` | W | H | W |
> | `P208` | 1 | `R8G8_TYPELESS` | ceil(W/2) | H | ceil(W/2) |
> | `V208` | 0 | `R8_TYPELESS` | W | H | W |
> | `V208` | 1, 2 | `R8_TYPELESS` | W | ceil(H/2) | W |
> | `V408` | 0, 1, 2 | `R8_TYPELESS` | W | H | W |
> | `NV11` | 0 | `R8_TYPELESS` | W | H | W |
> | `NV11` | 1 | `R8G8_TYPELESS` | ceil(W/4) | H | ceil(W/2) |
> | `R24G8_TYPELESS`, `R32G8X24_TYPELESS` | 0 | `R32_TYPELESS` | W | H | W |
> | `R24G8_TYPELESS`, `R32G8X24_TYPELESS` | 1 | `R8_TYPELESS` | W | H | W |

<!-- d3d12-review-alert:end:resource-operations:plane-copy-table:1:authored:migration-ff408eab7600f2dd-0 -->

<ins><!-- d3d12-review-inline:begin:resource-operations:plane-copy-table:2:authored:migration-27166eb01ed28e37-0 -->The format identifiers in this table have the `DXGI_FORMAT_` prefix. `NV11` chroma pitch deliberately includes unused right-side padding. Byte row pitch must cover that minimum pitch width times the transfer element size, then satisfy the selected alignment rule. The footprint's plane dimensions and its minimum storage pitch are therefore not interchangeable.<!-- d3d12-review-inline:end:resource-operations:plane-copy-table:2:authored:migration-27166eb01ed28e37-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:plane-copy-table:3:authored:migration-ba1edfc32f7d5da9-0 -->For ordinary BC formats, the block is 4×4 texels: BC1/BC4 use 8 bytes per block, and BC2/BC3/BC5/BC6H/BC7 use 16. The buffer footprint row pitch counts bytes per block row, not bytes times four logical texel rows. For relaxed alignment, the whole format unit is the compression block: the corresponding alignment is 8 or 16 bytes.<!-- d3d12-review-inline:end:resource-operations:plane-copy-table:3:authored:migration-ba1edfc32f7d5da9-0 --></ins>

<a id="copy-self-and-alias"></a>

### Self-copy, overlap and alias initialization

<ins><!-- d3d12-review-inline:begin:resource-operations:self-copy-route:0:authored:migration-12b92c63bb0b08c5-0 -->See [non-overlapping self copy](synchronization.md#self-copy). Buffers have no transitionable texture layout. Enhanced same-buffer copies use that non-intersection rule rather than legacy read/write state exclusivity.<!-- d3d12-review-inline:end:resource-operations:self-copy-route:0:authored:migration-12b92c63bb0b08c5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:self-copy-route:1:authored:migration-04c518730cf0bc74-0 -->The [legacy state model](synchronization.md#legacy-states) cannot combine `COPY_SOURCE` and `COPY_DEST` on the same subresource, including by implicit promotion. `CopyResource` separately requires different resources.<!-- d3d12-review-inline:end:resource-operations:self-copy-route:1:authored:migration-04c518730cf0bc74-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:self-copy-route:2:authored:migration-d00a10d28035d2b5-0 -->[Enhanced alias initialization](synchronization.md#enhanced-aliasing) and [legacy activation/initialization](synchronization.md#legacy-aliasing) define when clear, full copy or discard initializes reused storage. Permission to initialize an alias is not blanket permission for arbitrary intersecting source and destination mappings. See [duplicate tile mappings in CopyTiles](#copytiles).<!-- d3d12-review-inline:end:resource-operations:self-copy-route:2:authored:migration-d00a10d28035d2b5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:tile-inheritance-source:0:authored:migration-ef180f65f62ec3a8-0 -->For reserved resource tile sharing, [data compatibility across tiled resources sharing tiles](resources.md#tiled-data-compatibility) defines the dimension/format/render target/depth-stencil compatibility cases, compatible block/uncompressed aliases, solid-color packed/non-packed case and all-zero inheritance case.<!-- d3d12-review-inline:end:resource-operations:tile-inheritance-source:0:authored:migration-ef180f65f62ec3a8-0 --></ins>

<a id="reference-only-copy-restrictions"></a>

### Reference-only allocations

<ins><!-- d3d12-review-inline:begin:resource-operations:tile-inheritance-source:1:authored:migration-1488945df128e27f-0 -->Ordinary copies must not use allocations created with `D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY` or `D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY`, including when the source and destination flags match.<!-- d3d12-review-inline:end:resource-operations:tile-inheritance-source:1:authored:migration-1488945df128e27f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:D162-dpb-scaling-copy-boundary:0:authored:migration-45d2288bb01946b3-0 -->The specialized [reference-only DPB video processing scaling route](video-encoding-controls.md#source-s08-032) is a video processing operation, not an ordinary `CopyResource` or `CopyTextureRegion` operation, and does not lift their reference-only allocation restrictions. Readable reconstructed-picture support uses appropriately created ordinary textures. An allocation with `D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY` is not a general copy or shader resource.<!-- d3d12-review-inline:end:resource-operations:D162-dpb-scaling-copy-boundary:0:authored:migration-45d2288bb01946b3-0 --></ins>

<a id="copy-commands"></a>

## Copy commands

<a id="copybufferregion"></a>

### ID3D12GraphicsCommandList::CopyBufferRegion

#### Declaration

```cpp
void CopyBufferRegion(
    ID3D12Resource* pDstBuffer,
    UINT64 DstOffset,
    ID3D12Resource* pSrcBuffer,
    UINT64 SrcOffset,
    UINT64 NumBytes
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:390:modified:offline -->Copies `NumBytes` bytes from the source buffer range to the destination buffer range.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:390:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyBufferRegion-integration:0:authored:migration-831b0037f2514a80-0 -->Both resources must be buffers. `SrcOffset` and `DstOffset` are byte offsets. The complete `NumBytes` ranges must fit without unsigned overflow. Unlike atomic copy operations, ordinary byte copies do not impose a natural 4- or 8-byte alignment. A zero-byte copy transfers no data. See [self-copy, overlap and alias initialization](#copy-self-and-alias). Legacy state limitations do not invalidate enhanced same-buffer copies of non-intersecting ranges.<!-- d3d12-review-inline:end:resource-operations:CopyBufferRegion-integration:0:authored:migration-831b0037f2514a80-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyBufferRegion-integration:1:authored:migration-81e8a9068ac51e49-0 -->Structured/raw/typed interpretations are view properties of a buffer, not buffer creation strides. A buffer copy is a byte copy, with no structure stride or whole-structure region requirement. Counter storage is also ordinary application buffer storage. See [counter interactions](#counter-interactions).<!-- d3d12-review-inline:end:resource-operations:CopyBufferRegion-integration:1:authored:migration-81e8a9068ac51e49-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyBufferRegion-parameters:1 -->[`pDstBuffer`](resources.md#resource-storage)<!-- d3d12-review-inline:end:resource-operations:CopyBufferRegion-parameters:1 --></ins>

Specifies the destination [ID3D12Resource](resources.md#resource-storage).

`DstOffset`

Specifies a UINT64 offset (in bytes) into the destination resource.

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyBufferRegion-parameters:7 -->[`pSrcBuffer`](resources.md#resource-storage)<!-- d3d12-review-inline:end:resource-operations:CopyBufferRegion-parameters:7 --></ins>

Specifies the source [ID3D12Resource](resources.md#resource-storage).

`SrcOffset`

Specifies a UINT64 offset (in bytes) into the source resource, to start the copy from.

`NumBytes`

Specifies the number of bytes to copy.

#### Return values

None

#### Operation requirements

Consider using the [CopyResource](#copyresource) method when copying an entire resource, and use this method for copying regions of a resource.

**CopyBufferRegion** may be used to initialize resources which alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

#### Examples

The [D3D12HelloTriangle](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/working-samples) sample uses **ID3D12GraphicsCommandList::CopyBufferRegion** as follows:

```cpp
inline UINT64 UpdateSubresources(
    _In_ ID3D12GraphicsCommandList* pCmdList,
    _In_ ID3D12Resource* pDestinationResource,
    _In_ ID3D12Resource* pIntermediate,
    _In_range_(0,D3D12_REQ_SUBRESOURCES) UINT FirstSubresource,
    _In_range_(0,D3D12_REQ_SUBRESOURCES-FirstSubresource) UINT NumSubresources,
    UINT64 RequiredSize,
    _In_reads_(NumSubresources) const D3D12_PLACED_SUBRESOURCE_FOOTPRINT* pLayouts,
    _In_reads_(NumSubresources) const UINT* pNumRows,
    _In_reads_(NumSubresources) const UINT64* pRowSizesInBytes,
    _In_reads_(NumSubresources) const D3D12_SUBRESOURCE_DATA* pSrcData)
{
    // Minor validation
    D3D12_RESOURCE_DESC IntermediateDesc = pIntermediate->GetDesc();
    D3D12_RESOURCE_DESC DestinationDesc = pDestinationResource->GetDesc();
    if (IntermediateDesc.Dimension != D3D12_RESOURCE_DIMENSION_BUFFER ||
        IntermediateDesc.Width < RequiredSize + pLayouts[0].Offset ||
        RequiredSize > (SIZE_T)-1 ||
        (DestinationDesc.Dimension == D3D12_RESOURCE_DIMENSION_BUFFER &&
            (FirstSubresource != 0 || NumSubresources != 1)))
    {
        return 0;
    }

    BYTE* pData;
    HRESULT hr = pIntermediate->Map(0, NULL, reinterpret_cast<void**>(&pData));
    if (FAILED(hr))
    {
        return 0;
    }

    for (UINT i = 0; i < NumSubresources; ++i)
    {
        if (pRowSizesInBytes[i] > (SIZE_T)-1) return 0;
        D3D12_MEMCPY_DEST DestData = { pData + pLayouts[i].Offset, pLayouts[i].Footprint.RowPitch, pLayouts[i].Footprint.RowPitch * pNumRows[i] };
        MemcpySubresource(&DestData, &pSrcData[i], (SIZE_T)pRowSizesInBytes[i], pNumRows[i], pLayouts[i].Footprint.Depth);
    }
    pIntermediate->Unmap(0, NULL);

    if (DestinationDesc.Dimension == D3D12_RESOURCE_DIMENSION_BUFFER)
    {
        CD3DX12_BOX SrcBox( UINT( pLayouts[0].Offset ), UINT( pLayouts[0].Offset + pLayouts[0].Footprint.Width ) );
        pCmdList->CopyBufferRegion(
            pDestinationResource, 0, pIntermediate, pLayouts[0].Offset, pLayouts[0].Footprint.Width);
    }
    else
    {
        for (UINT i = 0; i < NumSubresources; ++i)
        {
            CD3DX12_TEXTURE_COPY_LOCATION Dst(pDestinationResource, i + FirstSubresource);
            CD3DX12_TEXTURE_COPY_LOCATION Src(pIntermediate, pLayouts[i]);
            pCmdList->CopyTextureRegion(&Dst, 0, 0, 0, &Src, nullptr);
        }
    }
    return RequiredSize;
}

```

See [Example Code in the D3D12 Reference](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/notes-on-example-code).

<a id="copytextureregion"></a>

### ID3D12GraphicsCommandList::CopyTextureRegion

#### Declaration

```cpp
void CopyTextureRegion(
    const D3D12_TEXTURE_COPY_LOCATION* pDst,
    UINT DstX, UINT DstY, UINT DstZ,
    const D3D12_TEXTURE_COPY_LOCATION* pSrc,
    const D3D12_BOX* pSrcBox
    );
```

#### Behavior

This method uses the GPU to copy texture data between two locations. Both the source and the destination may reference texture data located within either a buffer resource or a texture resource.

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:513:modified:offline -->A null `pSrcBox` selects the full source subresource or footprint. A non-null box describes half-open source coordinates. When any extent is empty (`right <= left`, `bottom <= top`, or `back <= front`), no data is copied. A box does not select a mip, array slice or plane. The copy location does.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:513:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:515:modified:offline -->A 2D source box uses `front = 0`, `back = 1`. A 1D box also uses `top = 0`, `bottom = 1`. See [pitch and placement](#copy-pitch) and [format, block and plane rules](#copy-formats).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:515:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTextureRegion-integration:2:authored:migration-4958b1f053f0bfb9-0 -->For baseline devices without programmable sample position support, depth/stencil or multisampled copies require the complete subresource rectangle, zero destination offsets and equal subresource dimensions. `pSrcBox` is null or explicitly covers the complete source subresource. Source and destination sample counts must match; multisampled quality levels must match as well. With programmable sample position support, partial depth/stencil and multisampled copies are supported subject to [the full/partial sample pattern contracts](rasterization.md#sample-copy-depthstencil-full-subresource) and ordinary bounds/format requirements. Color copies ignore sample positions; depth copies must preserve the source pattern association, and partial depth copies retain the uncovered-destination compatibility requirement. Stencil-only partial copies have the canonical exception.<!-- d3d12-review-inline:end:resource-operations:CopyTextureRegion-integration:2:authored:migration-4958b1f053f0bfb9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:519:modified:offline -->`CopyTextureRegion` cannot copy feedback maps. See [feedback map copies](#feedback-transcoding).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:519:modified:offline --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTextureRegion-parameters:1 -->[`pDst`](#d3d12-texture-copy-location)<!-- d3d12-review-inline:end:resource-operations:CopyTextureRegion-parameters:1 --></ins>

Specifies the destination [D3D12_TEXTURE_COPY_LOCATION](#d3d12-texture-copy-location). <ins><!-- d3d12-review-inline:begin:resource-operations:CopyTextureRegion-parameters:3 -->The destination requires [copy destination access](#recording-and-access), which is `D3D12_RESOURCE_STATE_COPY_DEST` in the legacy state model.<!-- d3d12-review-inline:end:resource-operations:CopyTextureRegion-parameters:3 --></ins>

`DstX`

The x-coordinate of the upper left corner of the destination region.

`DstY`

The y-coordinate of the upper left corner of the destination region. For a 1D subresource, this must be zero.

`DstZ`

The z-coordinate of the upper left corner of the destination region. For a 1D or 2D subresource, this must be zero.

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTextureRegion-parameters:13 -->[`pSrc`](#d3d12-texture-copy-location)<!-- d3d12-review-inline:end:resource-operations:CopyTextureRegion-parameters:13 --></ins>

Specifies the source [D3D12_TEXTURE_COPY_LOCATION](#d3d12-texture-copy-location). <ins><!-- d3d12-review-inline:begin:resource-operations:CopyTextureRegion-parameters:15 -->The source requires [copy source access](#recording-and-access), which is `D3D12_RESOURCE_STATE_COPY_SOURCE` in the legacy state model.<!-- d3d12-review-inline:end:resource-operations:CopyTextureRegion-parameters:15 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTextureRegion-parameters:16 -->[`pSrcBox`](#d3d12-box)<!-- d3d12-review-inline:end:resource-operations:CopyTextureRegion-parameters:16 --></ins>

Specifies an optional D3D12\_BOX that sets the size of the source texture to copy.

#### Return values

None

#### Operation requirements

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:553:modified:offline -->For a nonempty region, the source box must fit the selected source transfer bounds. The destination offsets plus the transfer extents must fit the selected destination transfer bounds. For BC textures the [padded whole-block bounds](#bc-copy-edges) can extend past the logical mip width or height, but not past the backing buffer. The [debug layer](diagnostics.md#debug-configuration) reports an error for out-of-bounds copies. Invalid parameters cause undefined behavior and can result in incorrect rendering, clipping, no copy or device removal.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:553:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTextureRegion-remarks:1 -->Coordinates are in texels of the selected texture or buffer footprint format; format block/subsampling alignment still applies. `CopyBufferRegion` separately uses byte offsets.<!-- d3d12-review-inline:end:resource-operations:CopyTextureRegion-remarks:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:557:modified:offline -->The source and destination locations:<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:557:modified:offline --></ins>

- <ins><!-- d3d12-review-inline:begin:resource-operations:CopyTextureRegion-remarks:3 -->Must be different subresources (although they can be from the same resource), except for the [enhanced self-copy case](#copy-self-and-alias).<!-- d3d12-review-inline:end:resource-operations:CopyTextureRegion-remarks:3 --></ins>
- <ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:560:modified:offline -->Must have compatible [DXGI formats](formats.md#dxgi-format). The formats must be identical, belong to the same type group or form a permitted [reinterpret copy](#reinterpret-copy) pair. For example, `DXGI_FORMAT_R32G32B32_FLOAT` and `DXGI_FORMAT_R32G32B32_UINT` belong to the `DXGI_FORMAT_R32G32B32_TYPELESS` group.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:560:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:562:modified:offline -->`CopyTextureRegion` does not support stretching, color keying or blending.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:562:modified:offline --></ins>
Note that for a depth-stencil <ins><!-- d3d12-review-inline:begin:resource-operations:OI7-copy-plane:0:preserved-repair:resource-kind -->texture<!-- d3d12-review-inline:end:resource-operations:OI7-copy-plane:0:preserved-repair:resource-kind --></ins>, the depth and stencil planes are [separate subresources](formats.md#planes) within the <ins><!-- d3d12-review-inline:begin:resource-operations:OI7-copy-plane:1:preserved-repair:antecedent -->texture<!-- d3d12-review-inline:end:resource-operations:OI7-copy-plane:1:preserved-repair:antecedent --></ins>.

To copy an entire resource, rather than just a region of a subresource, we recommend to use [CopyResource](#copyresource) instead.
**CopyTextureRegion** may be used to initialize resources which alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

#### Example

The following code snippet copies the box (located at (120,100),(200,220)) from a source texture into the region (10,20),(90,140) in a destination texture.

```cpp
D3D12_BOX sourceRegion;
sourceRegion.left = 120;
sourceRegion.top = 100;
sourceRegion.right = 200;
sourceRegion.bottom = 220;
sourceRegion.front = 0;
sourceRegion.back = 1;

CD3DX12_TEXTURE_COPY_LOCATION dest(pDestTexture, 0);
CD3DX12_TEXTURE_COPY_LOCATION src(pSourceTexture, 0);
pCmdList -> CopyTextureRegion(&dest, 10, 20, 0, &src, &sourceRegion);

```

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:585:modified:offline -->For this 2D texture, `front` is 0 and `back` is 1.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:585:modified:offline --></ins>

<a id="copyresource"></a>

### ID3D12GraphicsCommandList::CopyResource

#### Declaration

```cpp
void CopyResource(
    ID3D12Resource* pDstResource,
    ID3D12Resource* pSrcResource
    );
```

#### Behavior

Copies the entire contents of the source resource to the destination resource.

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-integration:0:authored:migration-c4555550dd2fffc4-0 -->The complete resource is copied, including every mip, array slice and plane rather than a selected region. Source and destination must have the same actual mip level count, array slice count and plane count, and therefore the same subresource cardinality. Corresponding `(mip, array slice, plane)` subresources are paired. For a texture this count is `MipLevels * ArraySize * PlaneCount`. A 3D texture has array size one, and its mip depth slices belong to that mip's subresource, not additional array subresources. Buffer resources have one subresource and must have equal `Width` in bytes.<!-- d3d12-review-inline:end:resource-operations:CopyResource-integration:0:authored:migration-c4555550dd2fffc4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-integration:1:authored:migration-813bc71547b5b88b-0 -->For textures, depth must match and width/height must be equivalent under the permitted format interpretation. In the reinterpret cases, compare complete format unit rows and row byte sizes, not unequal logical BC texel dimensions: a BC block covers 4×4 texels, and one matching uncompressed element holds its 8- or 16-byte payload. For example, an 8×8 uncompressed texture with four mips and a 32×32 BC texture with four mips have paired chains down to 1×1 elements and 4×4 texels. Their respective natural full chains of four and six mips cannot be copied wholesale to each other: the extra BC mips are not implicitly skipped or synthesized.<!-- d3d12-review-inline:end:resource-operations:CopyResource-integration:1:authored:migration-813bc71547b5b88b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-integration:2:authored:migration-74a5a01318e909d1-0 -->The logical copy payload of a resource includes its mip/array/plane data and format unit rounding, not heap allocation size, `GetResourceAllocationInfo` size, metadata, row placement padding or transfer buffer footprint padding. For BC formats, that payload includes the complete compression blocks covering each mip, including block portions past the logical edge. `CopyResource` is not a byte-for-byte clone of driver-private allocation or row stride padding. See [resource write boundaries](resources.md#hardware-memory-access).<!-- d3d12-review-inline:end:resource-operations:CopyResource-integration:2:authored:migration-74a5a01318e909d1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-integration:3:authored:migration-a03767fb7e2aba5f-0 -->The [reinterpret-copy table](#reinterpret-copy) gives the exact format exceptions. See also [heap restrictions](resources.md#heap-types), [copy access](#recording-and-access), [programmed depth pattern requirements](rasterization.md#sample-copy-depthstencil-full-subresource), [alias initialization](#copy-self-and-alias) and [feedback map copies](#feedback-transcoding).<!-- d3d12-review-inline:end:resource-operations:CopyResource-integration:3:authored:migration-a03767fb7e2aba5f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-integration:4:authored:migration-b23c0bcbec1ba9fd-0 -->Copies of a data buffer do not carry an associated UAV counter by descriptor association. If counter bytes themselves lie inside the copied resource, they are copied like any other bytes. A separate counter resource is not copied implicitly.<!-- d3d12-review-inline:end:resource-operations:CopyResource-integration:4:authored:migration-b23c0bcbec1ba9fd-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-parameters:1 -->`pDstResource`<!-- d3d12-review-inline:end:resource-operations:CopyResource-parameters:1 --></ins>

A pointer to the [ID3D12Resource](resources.md#resource-storage) interface that represents the destination resource.

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-parameters:4 -->`pSrcResource`<!-- d3d12-review-inline:end:resource-operations:CopyResource-parameters:4 --></ins>

A pointer to the [ID3D12Resource](resources.md#resource-storage) interface that represents the source resource.

#### Return values

None

#### Operation requirements

**CopyResource** operations are performed on the GPU, and do not incur a significant CPU workload linearly dependent on the size of the data to copy.

**CopyResource** can be used to initialize resources that alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:copy-states -->With [legacy barriers](synchronization.md#d3d12-resource-states), the source subresources must be in `D3D12_RESOURCE_STATE_COPY_SOURCE` and the destination subresources in `D3D12_RESOURCE_STATE_COPY_DEST`. The debug layer reports an error for an incorrect state.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:copy-states --></ins>

#### Restrictions

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:638:modified:offline -->The source and destination resources:<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:638:modified:offline --></ins>

- Must be different resources.
- Must be the same type.
- <ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-remarks:7 -->Must have the same logical copy payload size, under the complete mip/array/plane and format unit [shape requirements](#copyresource); allocation and placement padding are not the copied payload.<!-- d3d12-review-inline:end:resource-operations:CopyResource-remarks:7 --></ins>
- Must have identical dimensions (width, height, depth) or be a compatible Reinterpret Copy.
- <ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:644:modified:offline -->Must have compatible [DXGI formats](formats.md#dxgi-format). The formats must be identical, belong to the same type group or form a permitted [reinterpret copy](#reinterpret-copy) pair. For example, `DXGI_FORMAT_R32G32B32_FLOAT` and `DXGI_FORMAT_R32G32B32_UINT` belong to the `DXGI_FORMAT_R32G32B32_TYPELESS` group.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:644:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-remarks:7:modified:opus-persistent-mapping -->Either resource can be [persistently mapped](resources.md#resource-map). CPU access to mapped memory follows the resource's mapping and CPU/GPU synchronization rules.<!-- d3d12-review-inline:end:resource-operations:CopyResource-remarks:7:modified:opus-persistent-mapping --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:648:modified:offline -->`CopyResource` does not support stretching, color keying or blending.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:648:modified:offline --></ins>

You can use a [depth-stencil](resources.md#resource-flags) resource as either a source or a destination. Resources created with multi-sampling capability (see [DXGI_SAMPLE_DESC](https://learn.microsoft.com/en-us/windows/win32/api/dxgicommon/ns-dxgicommon-dxgi_sample_desc)) can be used as source and destination only if both source and destination have identical multi-sampled count and quality. If source and destination differ in multi-sampled count and quality or if one is multi-sampled and the other is not multi-sampled, the call to **CopyResource** fails. Use [ResolveSubresource](#resolvesubresource) to resolve a multi-sampled resource to a resource that is not multi-sampled.

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:654:modified:offline -->The GPU executes the recorded copy after submission.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:654:modified:offline --></ins>

Consider using [CopyTextureRegion](#copytextureregion) or [CopyBufferRegion](#copybufferregion) if you only need to copy a portion of the data in a resource.

<a id="reinterpret-copy"></a>

#### Reinterpret copy

The following table lists the allowable source and destination formats that you can use in the reinterpretation type of format conversion. <ins><!-- d3d12-review-inline:begin:resource-operations:OI8-reinterpret-intro:0:preserved-repair:self-link-removal -->The underlying data values are not converted or compressed/decompressed and must be encoded properly for the reinterpretation to work as expected.<!-- d3d12-review-inline:end:resource-operations:OI8-reinterpret-intro:0:preserved-repair:self-link-removal --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:664:modified:offline -->For `DXGI_FORMAT_R9G9B9E5_SHAREDEXP`, the source and destination widths must match, and their heights must match (one texel per element).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:664:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-reinterpret:2:modified:migration-92fda7d44dd57edf-0 -->Block-compressed padded transfer width and height must be 4 times the matching uncompressed element extents (16 texels per block). Logical BC mip dimensions may end inside the final block under the [padded-transfer rule](#bc-copy-edges).<!-- d3d12-review-inline:end:resource-operations:CopyResource-reinterpret:2:modified:migration-92fda7d44dd57edf-0 --></ins> For example, <ins><!-- d3d12-review-inline:begin:resource-operations:CopyResource-reinterpret:2:modified:migration-71984f071dc428ff-1 -->an uncompressed<!-- d3d12-review-inline:end:resource-operations:CopyResource-reinterpret:2:modified:migration-71984f071dc428ff-1 --></ins> 256x256 DXGI\_FORMAT\_R32G32B32A32\_UINT texture will map to a 1024x1024 DXGI\_FORMAT\_BC5\_UNORM compressed texture.

| Bit width | Uncompressed resource | <ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:634:modified:offline -->Reinterpreted format<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:634:modified:offline --></ins> | <ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:635:modified:offline -->Ratio for width and for height<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:635:modified:offline --></ins> |
| --- | --- | --- | --- |
| 32 | DXGI\_FORMAT\_R32\_UINT DXGI\_FORMAT\_R32\_SINT | `DXGI_FORMAT_R9G9B9E5_SHAREDEXP` | 1:1 |
| 64 | DXGI\_FORMAT\_R16G16B16A16\_UINT DXGI\_FORMAT\_R16G16B16A16\_SINT DXGI\_FORMAT\_R32G32\_UINT DXGI\_FORMAT\_R32G32\_SINT | DXGI\_FORMAT\_BC1\_UNORM[\_SRGB] DXGI\_FORMAT\_BC4\_UNORM DXGI\_FORMAT\_BC4\_SNORM | 1:4 |
| 128 | DXGI\_FORMAT\_R32G32B32A32\_UINT DXGI\_FORMAT\_R32G32B32A32\_SINT | DXGI\_FORMAT\_BC2\_UNORM[\_SRGB] DXGI\_FORMAT\_BC3\_UNORM[\_SRGB] DXGI\_FORMAT\_BC5\_UNORM DXGI\_FORMAT\_BC5\_SNORM <ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:638:authored:offline -->DXGI\_FORMAT\_BC6H\_UF16 DXGI\_FORMAT\_BC6H\_SF16 DXGI\_FORMAT\_BC7\_UNORM[\_SRGB]<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:638:authored:offline --></ins> | 1:4 |

#### Examples

The [D3D12HeterogeneousMultiadapter](https://learn.microsoft.com/en-us/windows/win32/direct3d12/working-samples) sample uses **CopyResource** in the following way:

```cpp
	// Command list to copy the render target to the shared heap on the primary adapter.
 	{
 		const GraphicsAdapter adapter = Primary;

 		// Reset the copy command allocator and command list.
 		ThrowIfFailed(m_copyCommandAllocators[m_frameIndex]->Reset());
 		ThrowIfFailed(m_copyCommandList->Reset(m_copyCommandAllocators[m_frameIndex].Get(), nullptr));

 		// Copy the intermediate render target to the cross-adapter shared resource.
 		// Resource state/layout requirements still apply; fences guard against
 		// concurrent read/write access to the shared heap.
 		if (m_crossAdapterTextureSupport)
 		{
 			// If cross-adapter row-major textures are supported by the adapter,
 			// simply copy the texture into the cross-adapter texture.
 			m_copyCommandList->CopyResource(m_crossAdapterResources[adapter][m_frameIndex].Get(), m_renderTargets[adapter][m_frameIndex].Get());
 		}
 		else
 		{
 			// If cross-adapter row-major textures are not supported by the adapter,
 			// the texture will be copied over as a buffer so that the texture row
 			// pitch can be explicitly managed.

 			// Copy the intermediate render target into the shared buffer using the
 			// memory layout prescribed by the render target.
 			D3D12_RESOURCE_DESC renderTargetDesc = m_renderTargets[adapter][m_frameIndex]->GetDesc();
 			D3D12_PLACED_SUBRESOURCE_FOOTPRINT renderTargetLayout;

 			m_devices[adapter]->GetCopyableFootprints(&renderTargetDesc, 0, 1, 0, &renderTargetLayout, nullptr, nullptr, nullptr);

 			CD3DX12_TEXTURE_COPY_LOCATION dest(m_crossAdapterResources[adapter][m_frameIndex].Get(), renderTargetLayout);
 			CD3DX12_TEXTURE_COPY_LOCATION src(m_renderTargets[adapter][m_frameIndex].Get(), 0);
 			CD3DX12_BOX box(0, 0, m_width, m_height);

 			m_copyCommandList->CopyTextureRegion(&dest, 0, 0, 0, &src, &box); 	}

 	ThrowIfFailed(m_copyCommandList->Close()); }

```

<a id="copytiles"></a>

### ID3D12GraphicsCommandList::CopyTiles

#### Declaration

```cpp
void CopyTiles(
    ID3D12Resource* pTiledResource,
    const D3D12_TILED_RESOURCE_COORDINATE* pTileRegionStartCoordinate,
    const D3D12_TILE_REGION_SIZE* pTileRegionSize,
    ID3D12Resource* pBuffer,
    UINT64 BufferStartOffsetInBytes,
    D3D12_TILE_COPY_FLAGS Flags
    );
```

#### Behavior

Copies tiles from buffer to tiled resource or vice versa.

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:747:modified:offline -->Tile payloads have size `D3D12_TILED_RESOURCE_TILE_SIZE_IN_BYTES` (65536). `BufferStartOffsetInBytes` is a byte offset into the linear buffer and has no alignment requirement. The buffer range from that offset must contain the complete sequence of 64-KB tiles selected by the region, without overflow. The [copy direction](#tile-copy-combinations) determines which resource needs source access and which needs destination access.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:747:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTiles-integration:1:authored:migration-cea9b9b884f88b07-0 -->The common coordinate and region types are defined in [Resources](resources.md#tile-types). Their common packed mip representation is useful to tile mapping APIs, but `CopyTiles` itself cannot transfer packed mip tiles. For ordinary copies involving reserved resources, duplicate mappings that create hidden source/destination overlap yield undefined results; duplicated destination tiles produce undefined results unless the written data is identical.<!-- d3d12-review-inline:end:resource-operations:CopyTiles-integration:1:authored:migration-cea9b9b884f88b07-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTiles-integration:2:authored:migration-b3036c6277502648-0 -->On COPY command lists, the debug layer reports an invalid layout if the tiled resource uses `D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE` and `D3D12_FEATURE_DATA_D3D12_OPTIONS.StandardSwizzle64KBSupported` is FALSE. Cross-adapter resource creation exceptions do not remove this checked COPY list restriction.<!-- d3d12-review-inline:end:resource-operations:CopyTiles-integration:2:authored:migration-b3036c6277502648-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTiles-parameters:1 -->`pTiledResource`<!-- d3d12-review-inline:end:resource-operations:CopyTiles-parameters:1 --></ins>

A pointer to a tiled resource.

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTiles-parameters:4 -->[`pTileRegionStartCoordinate`](#d3d12-tiled-resource-coordinate)<!-- d3d12-review-inline:end:resource-operations:CopyTiles-parameters:4 --></ins>

A pointer to a [D3D12_TILED_RESOURCE_COORDINATE](#d3d12-tiled-resource-coordinate) structure that describes the starting coordinates of the tiled resource.

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTiles-parameters:7 -->[`pTileRegionSize`](#d3d12-tile-region-size)<!-- d3d12-review-inline:end:resource-operations:CopyTiles-parameters:7 --></ins>

A pointer to a [D3D12_TILE_REGION_SIZE](#d3d12-tile-region-size) structure that describes the size of the tiled region.

<ins><!-- d3d12-review-inline:begin:resource-operations:CopyTiles-parameters:10 -->`pBuffer`<!-- d3d12-review-inline:end:resource-operations:CopyTiles-parameters:10 --></ins>

A pointer to an [ID3D12Resource](resources.md#resource-storage) <ins><!-- d3d12-review-inline:begin:resource-operations:CopyTiles-parameters:12 -->that represents the linear buffer. Its permitted heap usage is defined by [heap types](resources.md#heap-types).<!-- d3d12-review-inline:end:resource-operations:CopyTiles-parameters:12 --></ins>

`BufferStartOffsetInBytes`

The offset in bytes into the buffer at *pBuffer* to start the operation.

[`Flags`](#d3d12-tile-copy-flags)

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:777:modified:offline -->Selects the [copy direction](#tile-copy-combinations).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:777:modified:offline --></ins>

#### Return values

None

#### Operation requirements

**CopyTiles** drops write operations to unmapped areas and handles read operations from unmapped areas (except on Tier\_1 tiled resources, where reading and writing unmapped areas is invalid - refer to [D3D12_TILED_RESOURCES_TIER](resources.md#d3d12-tiled-resources-tier)).

If a copy operation involves writing to the same memory location multiple times because multiple locations in the destination resource are mapped to the same tile memory, the resulting write operations to multi-mapped tiles are non-deterministic and non-repeatable; that is, accesses to the tile memory happen in whatever order the hardware happens to execute the copy operation.

The tiles involved in the copy operation can't include tiles that contain packed mipmaps or results of the copy operation are undefined. To transfer data to and from mipmaps that the hardware packs into the one-or-more tiles that constitute the packed mips, you must use the standard (that is, non-tile specific) copy APIs like [CopyTextureRegion](#copytextureregion).

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:793:modified:offline -->Each 64 KB tile has a linear layout in the buffer. The hardware and driver swizzle or deswizzle each tile as needed. For multisample antialiasing (MSAA) surfaces, they traverse each pixel’s samples in sample-index order before moving to the next pixel. At a partially filled right edge, the row pitch is still the byte width of a full tile row. This can leave a gap between rows. The linear layout does not pack small mipmaps together. Use [CopyTextureRegion](#copytextureregion) to copy those mipmaps individually.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:793:modified:offline --></ins>

If the <ins><!-- d3d12-review-inline:begin:resource-operations:tile-direction-states:0:modified:migration-b86d4625d8f08385-0 -->`D3D12_TILE_COPY_FLAG_LINEAR_BUFFER_TO_SWIZZLED_TILED_RESOURCE`<!-- d3d12-review-inline:end:resource-operations:tile-direction-states:0:modified:migration-b86d4625d8f08385-0 --></ins>
flag is set, then the buffer must be in the COPY_SOURCE <ins><!-- d3d12-review-inline:begin:resource-operations:tile-direction-states:0:occurrence:cc98ed5069f4-0 -->legacy state<!-- d3d12-review-inline:end:resource-operations:tile-direction-states:0:occurrence:cc98ed5069f4-0 --></ins>, and the
tiled resource must be in the COPY_DEST <ins><!-- d3d12-review-inline:begin:resource-operations:tile-direction-states:0:occurrence:cc98ed5069f4-1 -->legacy state<!-- d3d12-review-inline:end:resource-operations:tile-direction-states:0:occurrence:cc98ed5069f4-1 --></ins>.

<ins><!-- d3d12-review-inline:begin:resource-operations:tile-direction-states:1:modified:migration-d908d55f467056f5-0 -->If `D3D12_TILE_COPY_FLAG_SWIZZLED_TILED_RESOURCE_TO_LINEAR_BUFFER` is set, the buffer<!-- d3d12-review-inline:end:resource-operations:tile-direction-states:1:modified:migration-d908d55f467056f5-0 --></ins> must be in the COPY_DEST <ins><!-- d3d12-review-inline:begin:resource-operations:tile-direction-states:1:occurrence:0ca95f9cde4f-0 -->legacy state<!-- d3d12-review-inline:end:resource-operations:tile-direction-states:1:occurrence:0ca95f9cde4f-0 --></ins>, and the tiled
resource must be in the COPY_SOURCE <ins><!-- d3d12-review-inline:begin:resource-operations:tile-direction-states:1:occurrence:0ca95f9cde4f-1 -->legacy state<!-- d3d12-review-inline:end:resource-operations:tile-direction-states:1:occurrence:0ca95f9cde4f-1 --></ins>.

<a id="tile-copy-combinations"></a>

#### CopyTiles flag combinations

<ins><!-- d3d12-review-inline:begin:resource-operations:tile-copy-combinations:0:authored:migration-e2ec35c96bc1f6a0-0 -->Exactly one of `D3D12_TILE_COPY_FLAG_LINEAR_BUFFER_TO_SWIZZLED_TILED_RESOURCE` (buffer to tiled resource) and `D3D12_TILE_COPY_FLAG_SWIZZLED_TILED_RESOURCE_TO_LINEAR_BUFFER` (tiled resource to buffer) must be specified, whether or not `D3D12_TILE_COPY_FLAG_NO_HAZARD` is also present.<!-- d3d12-review-inline:end:resource-operations:tile-copy-combinations:0:authored:migration-e2ec35c96bc1f6a0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:808:modified:offline -->`NONE` (zero) and `NO_HAZARD` alone are invalid because neither specifies a direction. Both direction flags together are invalid. The runtime need not reject every invalid combination during recording.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:808:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:810:modified:offline -->`D3D12_TILE_COPY_FLAG_NO_HAZARD` is deprecated. It does not relax synchronization requirements or promise that hazards are absent. Applications must not set bits outside the declared flags.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:810:modified:offline --></ins>

<a id="tile-types"></a>

### Tile coordinates, extents and flags

<a id="d3d12-tiled-resource-coordinate"></a>
<a id="d3d12_tiled_resource_coordinate"></a>
<a id="d3d12-tile-region-size"></a>
<a id="d3d12_tile_region_size"></a>

<ins><!-- d3d12-review-inline:begin:resource-operations:TILED-forward-D3D12_TILED_RESOURCE_COORDINATE:0:authored:opus-combined-tile-type-route -->See [`D3D12_TILED_RESOURCE_COORDINATE`](resources.md#d3d12-tiled-resource-coordinate) and [`D3D12_TILE_REGION_SIZE`](resources.md#d3d12-tile-region-size).<!-- d3d12-review-inline:end:resource-operations:TILED-forward-D3D12_TILED_RESOURCE_COORDINATE:0:authored:opus-combined-tile-type-route --></ins>

<a id="d3d12-tile-copy-flags"></a>

#### D3D12_TILE_COPY_FLAGS

##### Declaration

```cpp
typedef enum D3D12_TILE_COPY_FLAGS {
  D3D12_TILE_COPY_FLAG_NONE = 0,
  D3D12_TILE_COPY_FLAG_NO_HAZARD = 0x1,
  D3D12_TILE_COPY_FLAG_LINEAR_BUFFER_TO_SWIZZLED_TILED_RESOURCE = 0x2,
  D3D12_TILE_COPY_FLAG_SWIZZLED_TILED_RESOURCE_TO_LINEAR_BUFFER = 0x4
} D3D12_TILE_COPY_FLAGS;
```

##### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_TILE_COPY_FLAG_NONE` | No tile-copy flags are specified. |
| `D3D12_TILE_COPY_FLAG_NO_HAZARD` | <ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:800:modified:offline -->Deprecated. The value remains declared; it does not establish an application hazard promise or synchronization relaxation.<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:800:modified:offline --></ins> |
| `D3D12_TILE_COPY_FLAG_LINEAR_BUFFER_TO_SWIZZLED_TILED_RESOURCE` | Indicates that the [ID3D12GraphicsCommandList::CopyTiles](#copytiles) operation involves copying a linear buffer to a swizzled tiled resource. This means to copy tile data from the specified buffer location, reading tiles sequentially, to the specified tile region (in x,y,z order if the region is a box), swizzling to optimal hardware memory layout as needed. In this **ID3D12GraphicsCommandList::CopyTiles** call, you specify the source data with the *pBuffer* parameter and the destination with the *pTiledResource* parameter. |
| `D3D12_TILE_COPY_FLAG_SWIZZLED_TILED_RESOURCE_TO_LINEAR_BUFFER` | Indicates that the [ID3D12GraphicsCommandList::CopyTiles](#copytiles) operation involves copying a swizzled tiled resource to a linear buffer. This means to copy tile data from the tile region, reading tiles sequentially (in x,y,z order if the region is a box), to the specified buffer location, deswizzling to linear memory layout as needed. In this **ID3D12GraphicsCommandList::CopyTiles** call, you specify the source data with the *pTiledResource* parameter and the destination with the *pBuffer* parameter. |

##### Remarks

This enum is used by the [CopyTiles](#copytiles) method.

<a id="copybufferregions"></a>

### ID3D12GraphicsCommandList12::CopyBufferRegions

#### Declaration

```cpp
void CopyBufferRegions(
    UINT NumRegions,
    ID3D12Resource* const* ppDestBuffers,
    const UINT64* pDestOffsets,
    ID3D12Resource* const* ppSourceBuffers,
    const UINT64* pSourceOffsets,
    const UINT64* pSizes
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:24:authored:copybufferregions -->Copies a set of buffer regions from source buffers to destination buffers. Entries at the same index in all five arrays describe one copy. Both byte ranges must fit in their respective buffers. The [copies](#async-recording) have no guaranteed order. Overlapping destination regions produce nondeterministic data. The debug layer reports destination overlaps and source conflicts with other destinations.<!-- d3d12-review-inline:end:resource-operations:async621:24:authored:copybufferregions --></ins>

#### Parameters

`NumRegions`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:25:authored:copybufferregions-NumRegions -->[in] The number of regions to copy.<!-- d3d12-review-inline:end:resource-operations:async621:25:authored:copybufferregions-NumRegions --></ins>

[`ppDestBuffers`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:26:authored:copybufferregions-ppDestBuffers -->[in] Pointer to an array of `NumRegions` destination `ID3D12Resource` pointers.<!-- d3d12-review-inline:end:resource-operations:async621:26:authored:copybufferregions-ppDestBuffers --></ins>

`pDestOffsets`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:27:authored:copybufferregions-pDestOffsets -->[in] Pointer to an array of `NumRegions` byte offsets into the destination buffers.<!-- d3d12-review-inline:end:resource-operations:async621:27:authored:copybufferregions-pDestOffsets --></ins>

[`ppSourceBuffers`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:28:authored:copybufferregions-ppSourceBuffers -->[in] Pointer to an array of `NumRegions` source `ID3D12Resource` pointers.<!-- d3d12-review-inline:end:resource-operations:async621:28:authored:copybufferregions-ppSourceBuffers --></ins>

`pSourceOffsets`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:29:authored:copybufferregions-pSourceOffsets -->[in] Pointer to an array of `NumRegions` byte offsets into the source buffers.<!-- d3d12-review-inline:end:resource-operations:async621:29:authored:copybufferregions-pSourceOffsets --></ins>

`pSizes`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:30:authored:copybufferregions-pSizes -->[in] Pointer to an array of `NumRegions` sizes in bytes.<!-- d3d12-review-inline:end:resource-operations:async621:30:authored:copybufferregions-pSizes --></ins>

#### Return values

None

<a id="d3d12_texture_copy_desc_type"></a>

### D3D12_TEXTURE_COPY_DESC_TYPE

#### Declaration

```cpp
typedef enum D3D12_TEXTURE_COPY_DESC_TYPE
{
    D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_TEXTURE,
    D3D12_TEXTURE_COPY_DESC_TYPE_BUFFER_TO_TEXTURE,
    D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_BUFFER
} D3D12_TEXTURE_COPY_DESC_TYPE;
```

#### Constants

`D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_TEXTURE`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:31:authored:d3d12_texture_copy_desc_type-D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_TEXTURE -->Copy between texture subresources.<!-- d3d12-review-inline:end:resource-operations:async621:31:authored:d3d12_texture_copy_desc_type-D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_TEXTURE --></ins>

`D3D12_TEXTURE_COPY_DESC_TYPE_BUFFER_TO_TEXTURE`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:32:authored:d3d12_texture_copy_desc_type-D3D12_TEXTURE_COPY_DESC_TYPE_BUFFER_TO_TEXTURE -->Copy from a buffer to a texture subresource.<!-- d3d12-review-inline:end:resource-operations:async621:32:authored:d3d12_texture_copy_desc_type-D3D12_TEXTURE_COPY_DESC_TYPE_BUFFER_TO_TEXTURE --></ins>

`D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_BUFFER`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:33:authored:d3d12_texture_copy_desc_type-D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_BUFFER -->Copy from a texture subresource to a buffer.<!-- d3d12-review-inline:end:resource-operations:async621:33:authored:d3d12_texture_copy_desc_type-D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_BUFFER --></ins>

<a id="d3d12_texture_copy_region"></a>

### D3D12_TEXTURE_COPY_REGION

#### Declaration

```cpp
typedef struct D3D12_TEXTURE_COPY_REGION
{
    UINT DestX;
    UINT DestY;
    UINT DestZ;
    const D3D12_BOX *pSourceBox;
} D3D12_TEXTURE_COPY_REGION;
```

#### Members

`DestX`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:34:authored:d3d12_texture_copy_region-DestX -->X coordinate of the top-left-front corner of the destination region.<!-- d3d12-review-inline:end:resource-operations:async621:34:authored:d3d12_texture_copy_region-DestX --></ins>

`DestY`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:35:authored:d3d12_texture_copy_region-DestY -->Y coordinate of the top-left-front corner of the destination region.<!-- d3d12-review-inline:end:resource-operations:async621:35:authored:d3d12_texture_copy_region-DestY --></ins>

`DestZ`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:36:authored:d3d12_texture_copy_region-DestZ -->Z coordinate of the top-left-front corner of the destination region.<!-- d3d12-review-inline:end:resource-operations:async621:36:authored:d3d12_texture_copy_region-DestZ --></ins>

[`pSourceBox`](#d3d12-box)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:37:authored:d3d12_texture_copy_region-pSourceBox -->The source region to copy. `NULL` selects the entire source subresource or footprint at the destination coordinates specified by `DestX`, `DestY` and `DestZ`.<!-- d3d12-review-inline:end:resource-operations:async621:37:authored:d3d12_texture_copy_region-pSourceBox --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:38:authored:bc -->For block-compressed textures, `DestX` and `DestY` must be multiples of 4. If `pSourceBox` is non-null, `left` and `top` must also be multiples of 4. Every complete compressed block referenced by a placed footprint must fit in the backing buffer.<!-- d3d12-review-inline:end:resource-operations:async621:38:authored:bc --></ins>

<a id="d3d12_texture_texture_copy_desc"></a>

### D3D12_TEXTURE_TEXTURE_COPY_DESC

#### Declaration

```cpp
typedef struct D3D12_TEXTURE_TEXTURE_COPY_DESC
{
    ID3D12Resource* pDest;
    UINT DestSubresourceIndex;
    ID3D12Resource* pSource;
    UINT SourceSubresourceIndex;
} D3D12_TEXTURE_TEXTURE_COPY_DESC;
```

#### Members

[`pDest`](resources.md#resource-storage)

Pointer to the destination texture.

`DestSubresourceIndex`

Index of the destination subresource.

[`pSource`](resources.md#resource-storage)

Pointer to the source texture.

`SourceSubresourceIndex`

Index of the source subresource.

<a id="d3d12_buffer_texture_copy_desc"></a>

### D3D12_BUFFER_TEXTURE_COPY_DESC

#### Declaration

```cpp
typedef struct D3D12_BUFFER_TEXTURE_COPY_DESC
{
    ID3D12Resource* pBuffer;
    ID3D12Resource* pTexture;
    UINT SubresourceIndex;
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT PlacedFootprint;
} D3D12_BUFFER_TEXTURE_COPY_DESC;
```

#### Members

[`pBuffer`](resources.md#resource-storage)

Buffer involved in the copy operation.

[`pTexture`](resources.md#resource-storage)

Pointer to the texture resource involved in the copy operation.

`SubresourceIndex`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:45:authored:d3d12_buffer_texture_copy_desc-SubresourceIndex -->Index of the texture subresource used in the copy operation.<!-- d3d12-review-inline:end:resource-operations:async621:45:authored:d3d12_buffer_texture_copy_desc-SubresourceIndex --></ins>

[`PlacedFootprint`](#d3d12-placed-subresource-footprint)

Placed footprint for the data in the buffer resource.

<a id="d3d12_texture_copy_desc"></a>

### D3D12_TEXTURE_COPY_DESC

#### Declaration

```cpp
typedef struct D3D12_TEXTURE_COPY_DESC
{
    D3D12_TEXTURE_COPY_DESC_TYPE Type;
    UINT NumRegions;
    const D3D12_TEXTURE_COPY_REGION *pCopyRegions;
    union
    {
        D3D12_TEXTURE_TEXTURE_COPY_DESC TextureTextureCopy;
        D3D12_BUFFER_TEXTURE_COPY_DESC BufferTextureCopy;
    };
} D3D12_TEXTURE_COPY_DESC;
```

#### Members

[`Type`](#d3d12_texture_copy_desc_type)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:47:authored:d3d12_texture_copy_desc-Type -->Type and direction of the copy operation.<!-- d3d12-review-inline:end:resource-operations:async621:47:authored:d3d12_texture_copy_desc-Type --></ins>

`NumRegions`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:48:authored:d3d12_texture_copy_desc-NumRegions -->Number of regions in `pCopyRegions`. Zero selects the entire source subresource or footprint and places it at destination coordinates `(0, 0, 0)`.<!-- d3d12-review-inline:end:resource-operations:async621:48:authored:d3d12_texture_copy_desc-NumRegions --></ins>

[`pCopyRegions`](#d3d12_texture_copy_region)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:49:authored:d3d12_texture_copy_desc-pCopyRegions -->Use `NULL` for zero regions. Otherwise the pointer must identify an array of `NumRegions` copy regions.<!-- d3d12-review-inline:end:resource-operations:async621:49:authored:d3d12_texture_copy_desc-pCopyRegions --></ins>

[`TextureTextureCopy`](#d3d12_texture_texture_copy_desc)

Used when `Type` is `D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_TEXTURE`. Describes a region copy between two texture subresources.

[`BufferTextureCopy`](#d3d12_buffer_texture_copy_desc)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:51:authored:d3d12_texture_copy_desc-BufferTextureCopy -->Used when `Type` is `D3D12_TEXTURE_COPY_DESC_TYPE_BUFFER_TO_TEXTURE` or `D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_BUFFER`. Describes a copy of a texture subresource region to or from a buffer.<!-- d3d12-review-inline:end:resource-operations:async621:51:authored:d3d12_texture_copy_desc-BufferTextureCopy --></ins>

<a id="copytextureregions"></a>

### ID3D12GraphicsCommandList12::CopyTextureRegions

#### Declaration

```cpp
void CopyTextureRegions(
    UINT NumCopyDescs,
    const D3D12_TEXTURE_COPY_DESC* pCopyDescs
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:52:authored:copytextureregions -->Performs a batched copy of texture regions. The footprint and format constraints of [CopyTextureRegion](#copytextureregion) apply. For block-compressed regions, see [D3D12_TEXTURE_COPY_REGION](#d3d12_texture_copy_region). Other regions must fit the source and destination transfer bounds. Each texture must use an [asynchronous copy layout](#async-layouts). Source regions may overlap. The order of individual region copies is not guaranteed. Overlapping destination regions produce nondeterministic data.<!-- d3d12-review-inline:end:resource-operations:async621:52:authored:copytextureregions --></ins>

#### Parameters

`NumCopyDescs`

Number of `D3D12_TEXTURE_COPY_DESC` elements pointed to by `pCopyDescs`.

[`pCopyDescs`](#d3d12_texture_copy_desc)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:54:authored:copytextureregions-pCopyDescs -->[in] Pointer to an array of `NumCopyDescs` `D3D12_TEXTURE_COPY_DESC` elements.<!-- d3d12-review-inline:end:resource-operations:async621:54:authored:copytextureregions-pCopyDescs --></ins>

#### Return values

None

#### Debug layer

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:201:authored:copy-conflicts -->The debug layer checks for conflicts between descriptors. For texture destinations it checks the same subresource when at least one descriptor specifies zero regions. For buffer destinations it checks overlapping byte ranges only when both descriptors specify zero regions.<!-- d3d12-review-inline:end:resource-operations:async621:201:authored:copy-conflicts --></ins>

<a id="copyresources"></a>

### ID3D12GraphicsCommandList12::CopyResources

#### Declaration

```cpp
void CopyResources(
    UINT NumSourceDestPairs,
    ID3D12Resource* const* ppDestResources,
    ID3D12Resource* const* ppSourceResources
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:55:authored:copyresources -->Copies the entire contents of each source resource to the destination at the same array index. Each pair must satisfy the resource and format compatibility requirements of [CopyResource](#copyresource). The copies use [asynchronous copy layouts](#async-layouts) and can overlap other copy operations. The debug layer reports repeated destinations in a batch.<!-- d3d12-review-inline:end:resource-operations:async621:55:authored:copyresources --></ins>

#### Parameters

`NumSourceDestPairs`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:56:authored:copyresources-NumSourceDestPairs -->[in] Number of resource pointers in the `ppDestResources` and `ppSourceResources` arrays. The debug layer requires a positive count.<!-- d3d12-review-inline:end:resource-operations:async621:56:authored:copyresources-NumSourceDestPairs --></ins>

[`ppDestResources`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:57:authored:copyresources-ppDestResources -->[in] A pointer to an array of `NumSourceDestPairs` destination `ID3D12Resource` pointers.<!-- d3d12-review-inline:end:resource-operations:async621:57:authored:copyresources-ppDestResources --></ins>

[`ppSourceResources`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:58:authored:copyresources-ppSourceResources -->[in] A pointer to an array of `NumSourceDestPairs` source `ID3D12Resource` pointers.<!-- d3d12-review-inline:end:resource-operations:async621:58:authored:copyresources-ppSourceResources --></ins>

#### Return values

None

<a id="copytilesasync"></a>

### ID3D12GraphicsCommandList12::CopyTilesAsync

#### Declaration

```cpp
void CopyTilesAsync(
    ID3D12Resource* pTiledResource,
    const D3D12_TILED_RESOURCE_COORDINATE* pTileRegionStartCoordinate,
    const D3D12_TILE_REGION_SIZE* pTileRegionSize,
    ID3D12Resource* pBuffer,
    UINT64 BufferOffset,
    D3D12_TILE_COPY_FLAGS Flags
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:59:authored:copytilesasync -->Copies tiles from a buffer to a tiled resource or vice versa asynchronously with other copy operations. The [CopyTiles](#copytiles) tile mapping, transfer size and alignment requirements apply. The direction determines which resource requires source or destination [access](#async-recording).<!-- d3d12-review-inline:end:resource-operations:async621:59:authored:copytilesasync --></ins>

#### Parameters

[`pTiledResource`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:60:authored:copytilesasync-pTiledResource -->[in] A pointer to a tiled resource.<!-- d3d12-review-inline:end:resource-operations:async621:60:authored:copytilesasync-pTiledResource --></ins>

[`pTileRegionStartCoordinate`](#d3d12-tiled-resource-coordinate)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:61:authored:copytilesasync-pTileRegionStartCoordinate -->[in] Starting coordinates of the tiled region.<!-- d3d12-review-inline:end:resource-operations:async621:61:authored:copytilesasync-pTileRegionStartCoordinate --></ins>

[`pTileRegionSize`](#d3d12-tile-region-size)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:62:authored:copytilesasync-pTileRegionSize -->[in] Size of the tiled region.<!-- d3d12-review-inline:end:resource-operations:async621:62:authored:copytilesasync-pTileRegionSize --></ins>

[`pBuffer`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:63:authored:copytilesasync-pBuffer -->[in] Buffer involved in the copy operation.<!-- d3d12-review-inline:end:resource-operations:async621:63:authored:copytilesasync-pBuffer --></ins>

`BufferOffset`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:64:authored:copytilesasync-BufferOffset -->[in] Byte offset in `pBuffer` at which the transfer begins.<!-- d3d12-review-inline:end:resource-operations:async621:64:authored:copytilesasync-BufferOffset --></ins>

[`Flags`](#d3d12-tile-copy-flags)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:65:authored:copytilesasync-Flags -->Specify exactly one [copy direction](#tile-copy-combinations). `D3D12_TILE_COPY_FLAG_NO_HAZARD` is deprecated and has no effect on `CopyTilesAsync`.<!-- d3d12-review-inline:end:resource-operations:async621:65:authored:copytilesasync-Flags --></ins>

#### Return values

None

<a id="atomic-buffer-copies"></a>

## Atomic buffer copies

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:862:modified:offline -->[AtomicCopyBufferUINT](#id3d12graphicscommandlist1-atomiccopybufferuint) and [AtomicCopyBufferUINT64](#id3d12graphicscommandlist1-atomiccopybufferuint64) copy one 32-bit or 64-bit primary element, respectively. The primary element typically holds an address, index or other handle that identifies the dependent resources indirectly. Updates to the listed payload ranges precede publication of the primary element. The operation does not copy the dependent data.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:862:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:AC-scope:1:authored:migration-845d86d69933675d-0 -->Both methods require an open command list. They are forbidden
inside an [open render pass](output-merger.md#render-pass-recording).
The `UINT64` form requires `UMA` on every node selected by the command list.
Natural alignment and in-bounds primary extents are required: both
source and destination addresses must align to the copied width.<!-- d3d12-review-inline:end:resource-operations:AC-scope:1:authored:migration-845d86d69933675d-0 --></ins>

<a id="atomic-copy-validation"></a>

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:atomic-recording -->The source and destination must be non-null buffers. The runtime checks the primary buffers, offset alignment, range bounds and overflow, `UMA` support for the 64-bit operation, and the [dependency arrays and ranges](#atomic-copy-dependencies). Invalid arguments and allocation failures are [recording errors](execution.md#recording-lifecycle). The debug layer also checks copy states and residency.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:atomic-recording --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:879:modified:offline -->Source and destination use the [copy access rules](#recording-and-access). The runtime consumes the CPU argument arrays during recording. The resources must meet the [recorded use and GPU lifetime requirements](execution.md#lifetime). The application must record the copy on an open command list. Resetting the command list for a new recording does not modify previously submitted commands. See the [predication matrix](counters-queries-and-predication.md#predication-operation-matrix).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:879:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1022:modified:offline -->For example, an application can compute a view matrix from the latest sensor input from a head-mounted display. An atomic copy can publish a handle to that matrix for rendering already dispatched to the GPU, reducing the latency between input and rendering.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1022:modified:offline --></ins>

<!-- d3d12-review-context:begin:resource-operations:AC-publication-qualification:0:authored:migration-311a6ec0dd0fa49d-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**

> **Draft qualification:** The published logical-publication guarantee
> below is an operation contract, not independently established hardware
> conformance. It does not define a general shader/CPU memory model,
> arbitrary concurrent writer protocol or a GPU completion guarantee.

<!-- d3d12-review-context:end:resource-operations:AC-publication-qualification:0:authored:migration-311a6ec0dd0fa49d-0 -->

<a id="atomic-copy-dependencies"></a>

### Dependency ranges

```cpp
typedef struct D3D12_RANGE_UINT64
{
    UINT64 Begin;
    UINT64 End; // One past end, so (End - Begin) = Size
} D3D12_RANGE_UINT64;

typedef struct D3D12_SUBRESOURCE_RANGE_UINT64
{
    UINT Subresource;
    D3D12_RANGE_UINT64 Range;
} D3D12_SUBRESOURCE_RANGE_UINT64;
```

<a id="d3d12-range-uint64"></a>

#### D3D12_RANGE_UINT64

##### Members

`Begin`

The offset, in bytes, denoting the beginning of a memory range.

`End`

<ins><!-- d3d12-review-inline:begin:resource-operations:AC-range-fields:3 -->The offset, in bytes, denoting the end of a memory range.
**End** is one-past-the-end.<!-- d3d12-review-inline:end:resource-operations:AC-range-fields:3 --></ins>

<a id="d3d12-subresource-range-uint64"></a>

#### D3D12_SUBRESOURCE_RANGE_UINT64

##### Members

`Subresource`

The index of the subresource.

`Range`

A memory range within the subresource.

#### Dependency selection

<ins><!-- d3d12-review-inline:begin:resource-operations:AC-range-rules:0:authored:migration-3406bc44341085c0-0 -->`Dependencies` counts corresponding entries in both arrays. A nonzero
count requires both arrays and a non-null resource at every index.
A zero count supplies no dependency entries and does not synchronize unspecified payload
data. The debug layer warns for a zero count, but that warning is not a
retail failure.<!-- d3d12-review-inline:end:resource-operations:AC-range-rules:0:authored:migration-3406bc44341085c0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:AC-range-rules:1:authored:migration-3e46ff1890c75aae-0 -->`Range` is a byte interval [`Begin`, `End`), not texel coordinates. Generic
ranges can be empty, but an atomic copy dependency requires `Begin` < `End`.
`UINT64_MAX` as `End` denotes the end of the selected subresource.
`D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES` requires the whole-resource
sentinel `Begin` = 0, `End` = `UINT64_MAX`. It is not a literal memory extent.<!-- d3d12-review-inline:end:resource-operations:AC-range-rules:1:authored:migration-3e46ff1890c75aae-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:AC-range-rules:2:authored:migration-56f91ee6ae1123b1-0 -->The layout names below have the `D3D12_TEXTURE_LAYOUT_` prefix.
For a buffer, a single selected `Subresource` is 0, and a finite `End`
cannot exceed the buffer size. A selected texture subresource must be
in range. Packed mip subresources and textures with `UNKNOWN` or `ROW_MAJOR`
layout require `Begin` = 0, `End` = `UINT64_MAX`. For a standard mip of a
64KB-tiled texture, a finite `End` cannot exceed its tile allocation size.
For `64KB_UNDEFINED_SWIZZLE`, `Begin` and finite `End` must align to the
64-KiB tile size. A `UINT64_MAX` `End` is exempt from that alignment as the
end-of-subresource sentinel.
`64KB_STANDARD_SWIZZLE` does not acquire that extra tile alignment rule.
These are byte ranges of the resource's representation, not of a tightly
packed texture footprint.<!-- d3d12-review-inline:end:resource-operations:AC-range-rules:2:authored:migration-56f91ee6ae1123b1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:AC-validation:1:authored:migration-0e3666594b172fe2-0 -->For a dependency texture with a 64KB-tiled layout, current validation
also rejects the resource if `GetResourceTiling` returns no selected
subresource record or reports neither standard nor packed mips.<!-- d3d12-review-inline:end:resource-operations:AC-validation:1:authored:migration-0e3666594b172fe2-0 --></ins>

<a id="id3d12graphicscommandlist1-atomiccopybufferuint"></a>

### ID3D12GraphicsCommandList1::AtomicCopyBufferUINT

#### Declaration

```cpp
void AtomicCopyBufferUINT( ID3D12Resource* pDstBuffer, UINT64 DstOffset, ID3D12Resource* pSrcBuffer, UINT64 SrcOffset, UINT Dependencies, ID3D12Resource*const* ppDependentResources, const D3D12_SUBRESOURCE_RANGE_UINT64* pDependentSubresourceRanges );
```

#### Behavior

Atomically copies a primary data element of type UINT from one resource to another <ins><!-- d3d12-review-inline:begin:resource-operations:OI2-atomic-uint:0:modified:dependency-summary -->after updates to the specified dependent ranges<!-- d3d12-review-inline:end:resource-operations:OI2-atomic-uint:0:modified:dependency-summary --></ins>.

#### Parameters

`pDstBuffer`

The resource that the UINT primary data element is copied into.

`DstOffset`

An offset into the destination resource buffer that specifies where the primary data element is copied into, in bytes. This offset combined with the base address of the resource buffer must result in a memory address that's naturally aligned for UINT values.

`pSrcBuffer`

The resource that the UINT primary data element is copied from. This data is typically an address, index, or other handle that shader code can use to locate the most-recent version of latency-sensitive information.

`SrcOffset`

An offset into the source resource buffer that specifies where the primary data element is copied from, in bytes. This offset combined with the base address of the resource buffer must result in a memory address that's naturally aligned for UINT values.

`Dependencies`

The number of dependent resources.

`ppDependentResources`

An array of resources that contain the dependent elements of the data payload.

[`pDependentSubresourceRanges`](#d3d12-subresource-range-uint64)

An array of subresource ranges that specify the dependent elements of the data payload. These elements are completely updated before the primary data element is itself atomically copied. This ensures that the entire operation is logically atomic; that is, the primary data element never refers to an incomplete data payload.

#### Return values

None

<a id="id3d12graphicscommandlist1-atomiccopybufferuint64"></a>

### ID3D12GraphicsCommandList1::AtomicCopyBufferUINT64

#### Declaration

```cpp
void AtomicCopyBufferUINT64( ID3D12Resource* pDstBuffer, UINT64 DstOffset, ID3D12Resource* pSrcBuffer, UINT64 SrcOffset, UINT Dependencies, ID3D12Resource*const* ppDependentResources, const D3D12_SUBRESOURCE_RANGE_UINT64* pDependentSubresourceRanges );
```

#### Behavior

Atomically copies a primary data element of type UINT64 from one resource to another <ins><!-- d3d12-review-inline:begin:resource-operations:OI2-atomic-uint64:0:modified:dependency-summary -->after updates to the specified dependent ranges<!-- d3d12-review-inline:end:resource-operations:OI2-atomic-uint64:0:modified:dependency-summary --></ins>.

#### Parameters

`pDstBuffer`

The resource that the UINT64 primary data element is copied into.

`DstOffset`

An offset into the destination resource buffer that specifies where the primary data element is copied into, in bytes. This offset combined with the base address of the resource buffer must result in a memory address that's naturally aligned for UINT64 values.

`pSrcBuffer`

The resource that the UINT64 primary data element is copied from. This data is typically an address, index, or other handle that shader code can use to locate the most-recent version of latency-sensitive information.

`SrcOffset`

An offset into the source resource buffer that specifies where the primary data element is copied from, in bytes. This offset combined with the base address of the resource buffer must result in a memory address that's naturally aligned for UINT64 values.

`Dependencies`

The number of dependent resources.

`ppDependentResources`

An array of resources that contain the dependent elements of the data payload.

[`pDependentSubresourceRanges`](#d3d12-subresource-range-uint64)

An array of subresource ranges that specify the dependent elements of the data payload. These elements are completely updated before the primary data element is itself atomically copied. This ensures that the entire operation is logically atomic; that is, the primary data element never refers to an incomplete data payload.

#### Return values

None

<a id="immediate-buffer-writes"></a>

## Immediate buffer writes

<a id="writebufferimmediate-contract"></a>

### Parameters, access and availability

```cpp
typedef struct D3D12_WRITEBUFFERIMMEDIATE_PARAMETER
{
    D3D12_GPU_VIRTUAL_ADDRESS Dest;
    UINT32 Value;
} D3D12_WRITEBUFFERIMMEDIATE_PARAMETER;

typedef enum D3D12_WRITEBUFFERIMMEDIATE_MODE
{
    D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT = 0,
    D3D12_WRITEBUFFERIMMEDIATE_MODE_MARKER_IN = 0x1,
    D3D12_WRITEBUFFERIMMEDIATE_MODE_MARKER_OUT = 0x2
} D3D12_WRITEBUFFERIMMEDIATE_MODE;
```

Immediate write operations use 4-byte aligned GPU virtual addresses to designate write destinations.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-write-contract:0:authored:migration-813a367a8b0f68c5-0 -->Each entry supplies a 32-bit value and a GPU virtual destination address
in buffer storage. There is no source resource or deferred CPU data read.
`Count` gives the number of entries. The optional mode array has the same
element count. A null mode pointer selects DEFAULT for every entry.
The address/alignment and valid-mode requirements apply even when modes
are omitted. A zero count writes no values. Invalid-input diagnosis is
not guaranteed for every malformed address or mode. Reported recording
errors follow the
[common callback/deferred-Close contract](execution.md#lifecycle-driver-errors).<!-- d3d12-review-inline:end:resource-operations:ROF-write-contract:0:authored:migration-813a367a8b0f68c5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-write-contract:1:authored:migration-e4a6958027ddade7-0 -->The parameter/mode arrays are consumed during recording. Their CPU memory
need not remain valid until GPU execution, whereas the destination storage
must remain valid and resident for the GPU use under
[execution lifetime](execution.md#lifetime).<!-- d3d12-review-inline:end:resource-operations:ROF-write-contract:1:authored:migration-e4a6958027ddade7-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-write-contract:2:authored:migration-b6fbb09d4265c5cd-0 -->The receiving buffer requires legacy `D3D12_RESOURCE_STATE_COPY_DEST`, or
the corresponding enhanced `D3D12_BARRIER_ACCESS_COPY_DEST` access and
`D3D12_BARRIER_SYNC_COPY` dependency scopes under
[the synchronization contract](synchronization.md#barrier-sync).
The operation does not itself transition the resource.<!-- d3d12-review-inline:end:resource-operations:ROF-write-contract:2:authored:migration-b6fbb09d4265c5cd-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-write-contract:3:authored:migration-cc08a3111c2249d1-0 -->Support for the recording list's type is reported by
[`OPTIONS3.WriteBufferImmediateSupportFlags`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options3).
See [queue compatibility](synchronization.md#queue-compatibility) for the
queue and command list types that must support immediate writes. Supported
immediate writes may be recorded inside an open pass without
consuming that pass's writes. See
[render pass operations](output-merger.md#render-pass-operation-surface)
for recording restrictions and the
[predication matrix](counters-queries-and-predication.md#predication-operation-matrix)
for conditional execution.<!-- d3d12-review-inline:end:resource-operations:ROF-write-contract:3:authored:migration-cc08a3111c2249d1-0 --></ins>

<a id="writebufferimmediate-modes"></a>

### Modes and marker ordering

`D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT`

The write operation behaves the same as normal copy write operations.

`D3D12_WRITEBUFFERIMMEDIATE_MODE_MARKER_IN`

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-mode-in:1 -->The write operation is guaranteed to occur after any preceding commands in the stream have started, including previous WriteBufferImmediate operations.<!-- d3d12-review-inline:end:resource-operations:ROF-mode-in:1 --></ins>

`D3D12_WRITEBUFFERIMMEDIATE_MODE_MARKER_OUT`

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1148:modified:offline -->The write waits until all preceding commands in the stream have completed execution in the GPU pipeline, including previous `MARKER_IN` writes. It may occur before other caches are flushed, so earlier data need not be globally visible. A `MARKER_OUT` write does not block later operations from starting. If there are no preceding operations, it behaves like a `MARKER_IN` write.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1148:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1150:modified:offline -->The GPU may reorder a `MARKER_OUT` write after subsequent operations except other `MARKER_OUT` writes.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1150:modified:offline --></ins>

Immediate writes are not intended to force cache flushing and are not expected to introduce significant performance losses. Drivers should avoid stalling the GPU pipeline, regardless of write mode.

GPU schedulers must not move <ins><!-- d3d12-review-inline:begin:resource-operations:ROF-hw-scheduler:0:modified:source-f753198f306ce523-0-0 -->WriteBufferImmediate<!-- d3d12-review-inline:end:resource-operations:ROF-hw-scheduler:0:modified:source-f753198f306ce523-0-0 --></ins> operations using MARKER_IN or MARKER_OUT ahead of previous commands. However, subsequent commands can be moved ahead of these <ins><!-- d3d12-review-inline:begin:resource-operations:ROF-hw-scheduler:0:modified:source-f753198f306ce523-0-1 -->WriteBufferImmediate<!-- d3d12-review-inline:end:resource-operations:ROF-hw-scheduler:0:modified:source-f753198f306ce523-0-1 --></ins> operations. This may help tile-based deferred renderers with batching commands in tiles.

<a id="writebufferimmediate-multicontext"></a>

### Tiled and multi-context execution

Tile-based renderers may repeatedly run commands or ranges of commands on multiple tiles, potentially resulting in “later” commands being completed on one tile while “earlier” commands are started on the next tile. If a GPU-fault occurs during this period, coinciding MARKER_IN and MARKER_OUT writes may appear to be written out-of-sequence. To address this<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-multicontext-acronyms:0:modified:opus-expand-tbdr -->, tile-based deferred rendering (TBDR)<!-- d3d12-review-inline:end:resource-operations:ROF-multicontext-acronyms:0:modified:opus-expand-tbdr --></ins> drivers can keep the marker writes in sync by reporting marker writes as they complete on a given tile. If a GPU fault occurs, the marker writes must reflect the status of the commands being executed for the faulting tile. If no fault occurs, then the last executed tile markers are expected to be written.

There are cases (such as <ins><!-- d3d12-review-inline:begin:resource-operations:ROF-multicontext-acronyms:1:modified:opus-expand-lda -->an implicit linked display adapter<!-- d3d12-review-inline:end:resource-operations:ROF-multicontext-acronyms:1:modified:opus-expand-lda --></ins>) where command lists distribute some operations across multiple <ins><!-- d3d12-review-inline:begin:resource-operations:ROF-multicontext:0:modified:source-aa14726bee64fcfa-0-0 -->GPUs<!-- d3d12-review-inline:end:resource-operations:ROF-multicontext:0:modified:source-aa14726bee64fcfa-0-0 --></ins> concurrently. Like TBDR, the marker writes must reflect the status of the commands being executed for the faulting context. If no fault occurs, then the order of WriteBufferImmediate writes is undetermined until completion of ExecuteCommandLists.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-write-contract:4:authored:migration-2393ebf1beb80d44-0 -->Here, completion of ExecuteCommandLists means completion of the submitted
GPU work, not return of the CPU submission method. MARKER_IN and MARKER_OUT
constrain local command stream timing. They do not replace required access
dependencies, fences or CPU/GPU completion synchronization.<!-- d3d12-review-inline:end:resource-operations:ROF-write-contract:4:authored:migration-2393ebf1beb80d44-0 --></ins>

<a id="id3d12graphicscommandlist2-writebufferimmediate"></a>

### ID3D12GraphicsCommandList2::WriteBufferImmediate

#### Declaration

```cpp
void WriteBufferImmediate(
    UINT Count,
    const D3D12_WRITEBUFFERIMMEDIATE_PARAMETER *pParams,
    const D3D12_WRITEBUFFERIMMEDIATE_MODE *pModes
);
```

#### Behavior

Writes a number of 32-bit immediate values to the specified buffer locations directly from the command stream.

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:0 -->`Count`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:1 -->The number of entries in the `pParams` and optional `pModes` arrays.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:2 -->`pParams`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:2 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:3 -->The address of an array containing a number of [D3D12_WRITEBUFFERIMMEDIATE_PARAMETER](#writebufferimmediate-contract) structures equal to `Count`.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:3 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:4 -->`pModes`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:4 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:5 -->The address of an array containing a number of  [D3D12_WRITEBUFFERIMMEDIATE_MODE](#writebufferimmediate-modes) elements equal to `Count`. The default value is `null`; passing `null` causes the system to write all immediate values using `D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT`.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12GraphicsCommandList2-parameters:5 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12GraphicsCommandList2-return:0:authored:migration-489fadaa35f6421e-0 -->This method does not return a value.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12GraphicsCommandList2-return:0:authored:migration-489fadaa35f6421e-0 --></ins>

<a id="id3d12videodecodecommandlist-writebufferimmediate"></a>

### ID3D12VideoDecodeCommandList::WriteBufferImmediate

#### Declaration

```cpp
void WriteBufferImmediate(
    UINT Count,
    const D3D12_WRITEBUFFERIMMEDIATE_PARAMETER *pParams,
    const D3D12_WRITEBUFFERIMMEDIATE_MODE *pModes
);
```

#### Behavior

Writes a number of 32-bit immediate values to the specified buffer locations directly from the command stream.

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-parameters:0 -->`Count`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-parameters:0 --></ins>

The number of elements in the *pParams* and *pModes* arrays.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-parameters:2 -->`pParams`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-parameters:2 --></ins>

The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_PARAMETER](#writebufferimmediate-contract) structures of size *Count*.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-parameters:4 -->`pModes`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-parameters:4 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-parameters:5 -->The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_MODE](#writebufferimmediate-modes) elements of size *Count*. The default value is `null`. Passing `null` causes the system to write all immediate values using **D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT**.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-parameters:5 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-return:0:authored:migration-32ba4b4d43d8e4af-0 -->This method does not return a value.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-return:0:authored:migration-32ba4b4d43d8e4af-0 --></ins>

<a id="id3d12videoprocesscommandlist-writebufferimmediate"></a>

### ID3D12VideoProcessCommandList::WriteBufferImmediate

#### Declaration

```cpp
void WriteBufferImmediate(
    UINT Count,
    const D3D12_WRITEBUFFERIMMEDIATE_PARAMETER *pParams,
    const D3D12_WRITEBUFFERIMMEDIATE_MODE *pModes
);
```

#### Behavior

Writes a number of 32-bit immediate values to the specified buffer locations directly from the command stream.

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoProcessCommandList-parameters:0 -->`Count`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoProcessCommandList-parameters:0 --></ins>

The number of elements in the *pParams* and *pModes* arrays.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoProcessCommandList-parameters:2 -->`pParams`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoProcessCommandList-parameters:2 --></ins>

The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_PARAMETER](#writebufferimmediate-contract) structures of size *Count*.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoProcessCommandList-parameters:4 -->`pModes`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoProcessCommandList-parameters:4 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoProcessCommandList-parameters:5 -->The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_MODE](#writebufferimmediate-modes) elements of size *Count*. The default value is `null`. Passing `null` causes the system to write all immediate values using **D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT**.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoProcessCommandList-parameters:5 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoProcessCommandList-return:0:authored:migration-2d704c3aec798b89-0 -->This method does not return a value.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoProcessCommandList-return:0:authored:migration-2d704c3aec798b89-0 --></ins>

<a id="id3d12videoencodecommandlist-writebufferimmediate"></a>

### ID3D12VideoEncodeCommandList::WriteBufferImmediate

#### Declaration

```cpp
void WriteBufferImmediate(
    UINT Count,
    const D3D12_WRITEBUFFERIMMEDIATE_PARAMETER *pParams,
    const D3D12_WRITEBUFFERIMMEDIATE_MODE *pModes
);
```

#### Behavior

Writes a number of 32-bit immediate values to the specified buffer locations directly from the command stream.

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-parameters:0 -->`Count`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-parameters:0 --></ins>

The number of elements in the *pParams* and *pModes* arrays.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-parameters:2 -->`pParams`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-parameters:2 --></ins>

The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_PARAMETER](#writebufferimmediate-contract) structures of size *Count*.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-parameters:4 -->`pModes`<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-parameters:4 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-parameters:5 -->The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_MODE](#writebufferimmediate-modes) elements of size *Count*. The default value is `null`. Passing `null` causes the system to write all immediate values using **D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT**.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-parameters:5 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-return:0:authored:migration-d8163ca95aa36f62-0 -->This method does not return a value.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-return:0:authored:migration-d8163ca95aa36f62-0 --></ins>

<a id="clear-commands"></a>

## Clear commands

<a id="clear-regions"></a>

### Rectangles, view interpretation and draw state

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:84:authored:clear-scope -->The following view selection and rectangle rules apply to methods that take descriptors. [Bound clears](#bound-clears) use the current output bindings and boxes. [ClearTextureSubresources](#cleartexturesubresources) selects the texture directly.<!-- d3d12-review-inline:end:resource-operations:async621:84:authored:clear-scope --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1321:modified:offline -->The supplied view, not the currently bound RTV/DSV or descriptor table, selects the clear destination. The directly supplied RTV/DSV must be an initialized descriptor of the required view kind referencing the destination resource. A null descriptor is not a clear destination. Draw write masks, blending, sample masks and scissor state do not constrain the clear. See [restrictions on clearing read-only depth/stencil aspects](output-merger.md#clear-copy-resolve-interactions).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1321:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1323:modified:offline -->With `NumRects == 0`, the clear covers the full view. With a nonzero count, `pRects` must supply that many rectangles. Rectangles are in the coordinate space of the view format. The same rectangles apply to the view's selected array slices. Empty rectangles do not select pixels. Subsampled formats retain whole-sample alignment constraints. A view on a planar format addresses its selected plane, not an implicit whole YUV image. [Feedback map clears](#feedback-transcoding) ignore rectangles.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1323:modified:offline --></ins>

```text
Color Mappings for RTVs and UAVs:
Color[0]: R
Color[1]: G
Color[2]: B
Color[3]: A
(e.g. An RTV of the Y plane of an NV12 surface, of format R8_*, would take the color from R.  An RTV of the UV plane of an NV12 surface, of format R8G8_*, would take the color from RG.)
```

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1334:modified:offline -->For example, a 64×64 YUYV surface viewed through an `R8G8B8A8_UINT` RTV has dimensions of 32×64 in shaders and for `RSSetViewports`. Clear rectangles use those same dimensions. The clear color maps to the RGBA channels of the view without interpreting the video layout. A single color can therefore produce stripes when interpreted as video.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1334:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:clear-regions:2:authored:migration-190a6ee3a41bd9b4-0 -->The [programmed-pattern rules](rasterization.md#sample-clear-depthstencil) distinguish depth from stencil: the depth clear pattern must match future depth rendering; uncovered depth contents generated with a different pattern become undefined. Stencil-only and color clears ignore sample positions.<!-- d3d12-review-inline:end:resource-operations:clear-regions:2:authored:migration-190a6ee3a41bd9b4-0 --></ins>

The driver or hardware is responsible for clamping rects to the surface extents.

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:clear-inputs -->For `ClearRenderTargetView`, `ClearDepthStencilView` and `ClearUnorderedAccessViewFloat`, the runtime converts denormalized floating-point inputs to zero and preserves NaNs before conversion to the destination format. The debug layer reports denormalized render target colors and depth values as errors.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:clear-inputs --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:clear-states -->With [legacy barriers](synchronization.md#d3d12-resource-states), the subresources selected by the view must be in `D3D12_RESOURCE_STATE_RENDER_TARGET` for a render target clear, `D3D12_RESOURCE_STATE_DEPTH_WRITE` for a depth/stencil clear or `D3D12_RESOURCE_STATE_UNORDERED_ACCESS` for either UAV clear. The debug layer reports an error for an incorrect state.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:clear-states --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:1347:authored:offline -->For `ClearDepthStencilView`, the `D3D12_RESOURCE_STATE_DEPTH_WRITE` requirement applies only to the aspects selected by `ClearFlags`, even when the view includes both depth and stencil.<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:1347:authored:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:clear-results -->If the runtime rejects the arguments to any of these four clear methods, [Close](execution.md#close) returns `E_INVALIDARG`.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:clear-results --></ins>

<a id="clear-conversion"></a>

### Render target conversion precision

<ins><!-- d3d12-review-inline:begin:resource-operations:archive-clear-conversion:0 -->The floating point values passed in through the DDI must be converted to the
fully qualified format type of the View desired to be cleared. The
standard [type conversion rules](numeric-and-data-rules.md#numeric-3-2) indicate how to convert
to most values; but these conversion rules do not explicitly handle the case where the
destination fixed point format contains more integer bits than the floating point format
mantissa. When converting these floating point values to a format such as
DXGI\_FORMAT\_R32G32B32A32\_UINT or \_SINT, the closest value is chosen. When the original floating
point absolute value is larger than 2<sup>24</sup>, the least significant bits of the destination
are to be filled with 0's for \_UINT and positive \_SINT; or 1's for negative \_SINT values.<!-- d3d12-review-inline:end:resource-operations:archive-clear-conversion:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:clear-integer-note:0:authored:migration-55623e3180702a9d-0 -->An RTV floating-point clear is a numeric conversion, not a request for an arbitrary integer bit pattern. The conversion precision above applies to integer RTV components as well. `ClearUnorderedAccessViewUint` has the separate bitwise UAV-clear contract.<!-- d3d12-review-inline:end:resource-operations:clear-integer-note:0:authored:migration-55623e3180702a9d-0 --></ins>

Color values are converted/clamped to the destination format as appropriate per Direct3D conversion rules. E.g. if the format of the view is R8G8B8A8\_UNORM, inputs are clamped to 0.0f to 1.0f (NaN to 0).

If the format is integer, such as R8G8B8A8\_UINT, inputs are taken as integral floats, so 235.0f maps to 235 (fractions rounded to zero, out of range/INF values clamped to target range, NaN to 0).

<a id="clearrendertargetview"></a>

### ID3D12GraphicsCommandList::ClearRenderTargetView

#### Declaration

```cpp
void ClearRenderTargetView(
    D3D12_CPU_DESCRIPTOR_HANDLE RenderTargetView,
    const FLOAT ColorRGBA[4],
    UINT NumRects,
    const D3D12_RECT* pRects
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1388:modified:offline -->Sets the selected elements of the render target view to one color.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1388:modified:offline --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearRenderTargetView-parameters:1 -->[`RenderTargetView`](binding.md#descriptor-heaps)<!-- d3d12-review-inline:end:resource-operations:ClearRenderTargetView-parameters:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearRenderTargetView-parameters:3 -->Specifies the CPU descriptor handle identifying the render target view to be cleared.<!-- d3d12-review-inline:end:resource-operations:ClearRenderTargetView-parameters:3 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearRenderTargetView-parameters:4 -->`ColorRGBA`<!-- d3d12-review-inline:end:resource-operations:ClearRenderTargetView-parameters:4 --></ins>

A 4-component array that represents the color to fill the render target with.

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearRenderTargetView-parameters:7 -->`NumRects`<!-- d3d12-review-inline:end:resource-operations:ClearRenderTargetView-parameters:7 --></ins>

The number of rectangles in the array that the *pRects* parameter specifies.

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearRenderTargetView-parameters:10 -->`pRects`<!-- d3d12-review-inline:end:resource-operations:ClearRenderTargetView-parameters:10 --></ins>

An array of **D3D12\_RECT** structures for the rectangles in the resource view to clear. <ins><!-- d3d12-review-inline:begin:resource-operations:ClearRenderTargetView-parameters:12 -->If `NumRects` is zero, the entire resource view is cleared; otherwise `pRects` supplies the counted rectangle array.<!-- d3d12-review-inline:end:resource-operations:ClearRenderTargetView-parameters:12 --></ins>

#### Return values

None

#### Operation requirements

**ClearRenderTargetView** may be used to initialize resources which alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

#### Examples

The [D3D12HelloTriangle](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/working-samples) sample uses **ID3D12GraphicsCommandList::ClearRenderTargetView** as follows:

```cpp
D3D12_VIEWPORT m_viewport;
D3D12_RECT m_scissorRect;
ComPtr<IDXGISwapChain3> m_swapChain;
ComPtr<ID3D12Device> m_device;
ComPtr<ID3D12Resource> m_renderTargets[FrameCount];
ComPtr<ID3D12CommandAllocator> m_commandAllocator;
ComPtr<ID3D12CommandQueue> m_commandQueue;
ComPtr<ID3D12RootSignature> m_rootSignature;
ComPtr<ID3D12DescriptorHeap> m_rtvHeap;
ComPtr<ID3D12PipelineState> m_pipelineState;
ComPtr<ID3D12GraphicsCommandList> m_commandList;
UINT m_rtvDescriptorSize;

```

```cpp
void D3D12HelloTriangle::PopulateCommandList()
{
    // Command list allocators can only be reset when the associated
    // command lists have finished execution on the GPU; apps should use
    // fences to determine GPU execution progress.
    ThrowIfFailed(m_commandAllocator->Reset());

    // However, when ExecuteCommandLists() is called on a particular command
    // list, that command list can then be reset at any time and must be before
    // re-recording.
    ThrowIfFailed(m_commandList->Reset(m_commandAllocator.Get(), m_pipelineState.Get()));

    // Set necessary state.
    m_commandList->SetGraphicsRootSignature(m_rootSignature.Get());
    m_commandList->RSSetViewports(1, &m_viewport);
    m_commandList->RSSetScissorRects(1, &m_scissorRect);

    // Indicate that the back buffer will be used as a render target.
    m_commandList->ResourceBarrier(1, &CD3DX12_RESOURCE_BARRIER::Transition(m_renderTargets[m_frameIndex].Get(), D3D12_RESOURCE_STATE_PRESENT, D3D12_RESOURCE_STATE_RENDER_TARGET));

    CD3DX12_CPU_DESCRIPTOR_HANDLE rtvHandle(m_rtvHeap->GetCPUDescriptorHandleForHeapStart(), m_frameIndex, m_rtvDescriptorSize);
    m_commandList->OMSetRenderTargets(1, &rtvHandle, FALSE, nullptr);

    // Record commands.
    const float clearColor[] = { 0.0f, 0.2f, 0.4f, 1.0f };
    m_commandList->ClearRenderTargetView(rtvHandle, clearColor, 0, nullptr);
    m_commandList->IASetPrimitiveTopology(D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST);
    m_commandList->IASetVertexBuffers(0, 1, &m_vertexBufferView);
    m_commandList->DrawInstanced(3, 1, 0, 0);

    // Indicate that the back buffer will now be used to present.
    m_commandList->ResourceBarrier(1, &CD3DX12_RESOURCE_BARRIER::Transition(m_renderTargets[m_frameIndex].Get(), D3D12_RESOURCE_STATE_RENDER_TARGET, D3D12_RESOURCE_STATE_PRESENT));

    ThrowIfFailed(m_commandList->Close());
}

```

The [D3D12Multithreading](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/working-samples) sample uses **ID3D12GraphicsCommandList::ClearRenderTargetView** as follows:

```cpp
// Frame resources.
FrameResource* m_frameResources[FrameCount];
FrameResource* m_pCurrentFrameResource;
int m_currentFrameResourceIndex;

```

```cpp
// Assemble the CommandListPre command list.
void D3D12Multithreading::BeginFrame()
{
    m_pCurrentFrameResource->Init();

    // Indicate that the back buffer will be used as a render target.
    m_pCurrentFrameResource->m_commandLists[CommandListPre]->ResourceBarrier(1, &CD3DX12_RESOURCE_BARRIER::Transition(m_renderTargets[m_frameIndex].Get(), D3D12_RESOURCE_STATE_PRESENT, D3D12_RESOURCE_STATE_RENDER_TARGET));

    // Clear the render target and depth stencil.
    const float clearColor[] = { 0.0f, 0.0f, 0.0f, 1.0f };
    CD3DX12_CPU_DESCRIPTOR_HANDLE rtvHandle(m_rtvHeap->GetCPUDescriptorHandleForHeapStart(), m_frameIndex, m_rtvDescriptorSize);
    m_pCurrentFrameResource->m_commandLists[CommandListPre]->ClearRenderTargetView(rtvHandle, clearColor, 0, nullptr);
    m_pCurrentFrameResource->m_commandLists[CommandListPre]->ClearDepthStencilView(m_dsvHeap->GetCPUDescriptorHandleForHeapStart(), D3D12_CLEAR_FLAG_DEPTH, 1.0f, 0, 0, nullptr);

    ThrowIfFailed(m_pCurrentFrameResource->m_commandLists[CommandListPre]->Close());
}

// Assemble the CommandListMid command list.
void D3D12Multithreading::MidFrame()
{
    // Transition our shadow map from the shadow pass to readable in the scene pass.
    m_pCurrentFrameResource->SwapBarriers();

    ThrowIfFailed(m_pCurrentFrameResource->m_commandLists[CommandListMid]->Close());
}

```

See [Example Code in the D3D12 Reference](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/notes-on-example-code).

<a id="cleardepthstencilview"></a>

### ID3D12GraphicsCommandList::ClearDepthStencilView

#### Declaration

```cpp
void ClearDepthStencilView(
    D3D12_CPU_DESCRIPTOR_HANDLE DepthStencilView,
    D3D12_CLEAR_FLAGS ClearFlags,
    FLOAT Depth,
    UINT8 Stencil,
    UINT NumRects,
    const D3D12_RECT* pRects
    );
```

#### Behavior

Clears the depth-stencil resource.

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearDepthStencilView-parameters:1 -->[`DepthStencilView`](binding.md#descriptor-heaps)<!-- d3d12-review-inline:end:resource-operations:ClearDepthStencilView-parameters:1 --></ins>

Describes the CPU descriptor handle <ins><!-- d3d12-review-inline:begin:resource-operations:ClearDepthStencilView-parameters:3:modified:source-89a2c93d45d47dc9-0-0 -->identifying the depth-stencil view<!-- d3d12-review-inline:end:resource-operations:ClearDepthStencilView-parameters:3:modified:source-89a2c93d45d47dc9-0-0 --></ins> to be cleared.

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearDepthStencilView-parameters:4 -->[`ClearFlags`](#d3d12-clear-flags)<!-- d3d12-review-inline:end:resource-operations:ClearDepthStencilView-parameters:4 --></ins>

A combination of [D3D12_CLEAR_FLAGS](#d3d12-clear-flags) values that are combined by using a bitwise OR operation. The resulting value identifies the type of data to clear (depth buffer, stencil buffer, or both).

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearDepthStencilView-parameters:7 -->`Depth`<!-- d3d12-review-inline:end:resource-operations:ClearDepthStencilView-parameters:7 --></ins>

A value to clear the depth buffer with. This value will be clamped between 0 and 1.

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearDepthStencilView-parameters:10 -->`Stencil`<!-- d3d12-review-inline:end:resource-operations:ClearDepthStencilView-parameters:10 --></ins>

A value to clear the stencil buffer with.

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearDepthStencilView-parameters:13 -->`NumRects`<!-- d3d12-review-inline:end:resource-operations:ClearDepthStencilView-parameters:13 --></ins>

The number of rectangles in the array that the *pRects* parameter specifies.

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearDepthStencilView-parameters:16 -->`pRects`<!-- d3d12-review-inline:end:resource-operations:ClearDepthStencilView-parameters:16 --></ins>

An array of **D3D12\_RECT** structures for the rectangles in the resource view to clear. <ins><!-- d3d12-review-inline:begin:resource-operations:ClearDepthStencilView-parameters:18 -->If `NumRects` is zero, the entire resource view is cleared; otherwise `pRects` supplies the counted rectangle array.<!-- d3d12-review-inline:end:resource-operations:ClearDepthStencilView-parameters:18 --></ins>

#### Return values

None

#### Operation requirements

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearDepthStencilView-remarks:0:modified:migration-2dc200a4d27e5073-0 -->Only direct command lists support this operation.<!-- d3d12-review-inline:end:resource-operations:ClearDepthStencilView-remarks:0:modified:migration-2dc200a4d27e5073-0 --></ins>

**ClearDepthStencilView** may be used to initialize resources which alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

#### Examples

The [D3D12Bundles](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/working-samples) sample uses **ID3D12GraphicsCommandList::ClearDepthStencilView** as follows:

```cpp
// Pipeline objects.
D3D12_VIEWPORT m_viewport;
ComPtr<IDXGISwapChain3> m_swapChain;
ComPtr<ID3D12Device> m_device;
ComPtr<ID3D12Resource> m_renderTargets[FrameCount];
ComPtr<ID3D12Resource> m_depthStencil;
ComPtr<ID3D12CommandAllocator> m_commandAllocator;
ComPtr<ID3D12GraphicsCommandList> m_commandList;
ComPtr<ID3D12CommandQueue> m_commandQueue;
ComPtr<ID3D12RootSignature >m_rootSignature;
ComPtr<ID3D12DescriptorHeap> m_rtvHeap;
ComPtr<ID3D12DescriptorHeap> m_cbvSrvHeap;
ComPtr<ID3D12DescriptorHeap> m_dsvHeap;
ComPtr<ID3D12DescriptorHeap> m_samplerHeap;
ComPtr<ID3D12PipelineState> m_pipelineState1;
ComPtr<ID3D12PipelineState> m_pipelineState2;
D3D12_RECT m_scissorRect;
```

```cpp
void D3D12Bundles::PopulateCommandList(FrameResource* pFrameResource)
{
    // Command list allocators can only be reset when the associated
    // command lists have finished execution on the GPU; apps should use
    // fences to determine GPU execution progress.
    ThrowIfFailed(m_pCurrentFrameResource->m_commandAllocator->Reset());

    // However, when ExecuteCommandLists() is called on a particular command
    // list, that command list can then be reset at any time and must be before
    // re-recording.
    ThrowIfFailed(m_commandList->Reset(m_pCurrentFrameResource->m_commandAllocator.Get(), m_pipelineState1.Get()));

    // Set necessary state.
    m_commandList->SetGraphicsRootSignature(m_rootSignature.Get());

    ID3D12DescriptorHeap* ppHeaps[] = { m_cbvSrvHeap.Get(), m_samplerHeap.Get() };
    m_commandList->SetDescriptorHeaps(_countof(ppHeaps), ppHeaps);

    m_commandList->RSSetViewports(1, &m_viewport);
    m_commandList->RSSetScissorRects(1, &m_scissorRect);

    // Indicate that the back buffer will be used as a render target.
    m_commandList->ResourceBarrier(1, &CD3DX12_RESOURCE_BARRIER::Transition(m_renderTargets[m_frameIndex].Get(), D3D12_RESOURCE_STATE_PRESENT, D3D12_RESOURCE_STATE_RENDER_TARGET));

    CD3DX12_CPU_DESCRIPTOR_HANDLE rtvHandle(m_rtvHeap->GetCPUDescriptorHandleForHeapStart(), m_frameIndex, m_rtvDescriptorSize);
    CD3DX12_CPU_DESCRIPTOR_HANDLE dsvHandle(m_dsvHeap->GetCPUDescriptorHandleForHeapStart());
    m_commandList->OMSetRenderTargets(1, &rtvHandle, FALSE, &dsvHandle);

    // Record commands.
    const float clearColor[] = { 0.0f, 0.2f, 0.4f, 1.0f };
    m_commandList->ClearRenderTargetView(rtvHandle, clearColor, 0, nullptr);
    m_commandList->ClearDepthStencilView(m_dsvHeap->GetCPUDescriptorHandleForHeapStart(), D3D12_CLEAR_FLAG_DEPTH, 1.0f, 0, 0, nullptr);

    if (UseBundles)
    {
        // Execute the prebuilt bundle.
        m_commandList->ExecuteBundle(pFrameResource->m_bundle.Get());
    }
    else
    {
        // Populate a new command list.
        pFrameResource->PopulateCommandList(m_commandList.Get(), m_pipelineState1.Get(), m_pipelineState2.Get(), m_currentFrameResourceIndex, m_numIndices, &m_indexBufferView,
            &m_vertexBufferView, m_cbvSrvHeap.Get(), m_cbvSrvDescriptorSize, m_samplerHeap.Get(), m_rootSignature.Get());
    }

    // Indicate that the back buffer will now be used to present.
    m_commandList->ResourceBarrier(1, &CD3DX12_RESOURCE_BARRIER::Transition(m_renderTargets[m_frameIndex].Get(), D3D12_RESOURCE_STATE_RENDER_TARGET, D3D12_RESOURCE_STATE_PRESENT));

    ThrowIfFailed(m_commandList->Close());
}
```

The [D3D12Multithreading](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/working-samples) sample uses **ID3D12GraphicsCommandList::ClearDepthStencilView** as follows:

```cpp
void FrameResource::Init()
{
    // Reset the command allocators and lists for the main thread.
    for (int i = 0; i < CommandListCount; i++)
    {
        ThrowIfFailed(m_commandAllocators[i]->Reset());
        ThrowIfFailed(m_commandLists[i]->Reset(m_commandAllocators[i].Get(), m_pipelineState.Get()));
    }

    // Clear the depth stencil buffer in preparation for rendering the shadow map.
    m_commandLists[CommandListPre]->ClearDepthStencilView(m_shadowDepthView, D3D12_CLEAR_FLAG_DEPTH, 1.0f, 0, 0, nullptr);

    // Reset the worker command allocators and lists.
    for (int i = 0; i < NumContexts; i++)
    {
        ThrowIfFailed(m_shadowCommandAllocators[i]->Reset());
        ThrowIfFailed(m_shadowCommandLists[i]->Reset(m_shadowCommandAllocators[i].Get(), m_pipelineStateShadowMap.Get()));

        ThrowIfFailed(m_sceneCommandAllocators[i]->Reset());
        ThrowIfFailed(m_sceneCommandLists[i]->Reset(m_sceneCommandAllocators[i].Get(), m_pipelineState.Get()));
    }
}
```

```cpp
// Assemble the CommandListPre command list.
void D3D12Multithreading::BeginFrame()
{
    m_pCurrentFrameResource->Init();

    // Indicate that the back buffer will be used as a render target.
    m_pCurrentFrameResource->m_commandLists[CommandListPre]->ResourceBarrier(1, &CD3DX12_RESOURCE_BARRIER::Transition(m_renderTargets[m_frameIndex].Get(), D3D12_RESOURCE_STATE_PRESENT, D3D12_RESOURCE_STATE_RENDER_TARGET));

    // Clear the render target and depth stencil.
    const float clearColor[] = { 0.0f, 0.0f, 0.0f, 1.0f };
    CD3DX12_CPU_DESCRIPTOR_HANDLE rtvHandle(m_rtvHeap->GetCPUDescriptorHandleForHeapStart(), m_frameIndex, m_rtvDescriptorSize);
    m_pCurrentFrameResource->m_commandLists[CommandListPre]->ClearRenderTargetView(rtvHandle, clearColor, 0, nullptr);
    m_pCurrentFrameResource->m_commandLists[CommandListPre]->ClearDepthStencilView(m_dsvHeap->GetCPUDescriptorHandleForHeapStart(), D3D12_CLEAR_FLAG_DEPTH, 1.0f, 0, 0, nullptr);

    ThrowIfFailed(m_pCurrentFrameResource->m_commandLists[CommandListPre]->Close());
}

// Assemble the CommandListMid command list.
void D3D12Multithreading::MidFrame()
{
    // Transition our shadow map from the shadow pass to readable in the scene pass.
    m_pCurrentFrameResource->SwapBarriers();

    ThrowIfFailed(m_pCurrentFrameResource->m_commandLists[CommandListMid]->Close());
}
```

See [Example code in the D3D12 reference](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/notes-on-example-code).

<a id="d3d12-clear-flags"></a>

### D3D12_CLEAR_FLAGS

#### Declaration

```cpp
typedef enum D3D12_CLEAR_FLAGS {
  D3D12_CLEAR_FLAG_DEPTH = 0x1,
  D3D12_CLEAR_FLAG_STENCIL = 0x2
} D3D12_CLEAR_FLAGS;
```

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_CLEAR_FLAG_DEPTH` | Indicates the depth buffer should be cleared. |
| `D3D12_CLEAR_FLAG_STENCIL` | Indicates the stencil buffer should be cleared. |

#### Remarks

This enum is used by [ID3D12GraphicsCommandList::ClearDepthStencilView](#cleardepthstencilview). The flags can be combined to clear all.

<ins><!-- d3d12-review-inline:begin:resource-operations:clear-flag-validity:0:authored:migration-10ddf9e365ff0aea-0 -->`ClearFlags` must select depth, stencil, or both.<!-- d3d12-review-inline:end:resource-operations:clear-flag-validity:0:authored:migration-10ddf9e365ff0aea-0 --></ins>

<a id="uav-clear-values"></a>

### UAV clear values, descriptors and counter storage

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1744:modified:offline -->`ClearRenderTargetView` and `ClearDepthStencilView` identify the view with a CPU descriptor handle. Both UAV clear methods require a CPU descriptor handle, a GPU descriptor handle and the resource pointer. Implementations use different combinations of these inputs to perform the clear.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1744:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:uav-match:0:authored:migration-340cda3ee4be647f-0 -->The CPU and GPU UAV descriptors must describe the same view of `pResource`. The GPU descriptor is initialized in the currently bound shader-visible CBV/SRV/UAV heap. The CPU descriptor is initialized in a separate non-shader-visible heap. They are not interchangeable numerical handles. See [descriptor population](binding.md#descriptor-population) and [descriptor heaps](binding.md#descriptor-heaps).<!-- d3d12-review-inline:end:resource-operations:uav-match:0:authored:migration-340cda3ee4be647f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1819:modified:offline -->A fixed-function clear may require the driver to read the CPU descriptor. Shader-visible heaps can use `WRITE_COMBINE` memory, as upload heaps do, which makes CPU reads prohibitively slow.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1819:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1807:modified:offline -->UAV clears are not implicitly ordered with surrounding work such as `Dispatch` calls. The application must issue [barriers](#recording-and-access) before or after the clear, or both, as needed to order dependent operations. In contrast, `ClearDepthStencilView` and `ClearRenderTargetView` respect command list ordering like draw commands.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1807:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1762:modified:offline -->`ClearUnorderedAccessViewUint` copies the low bits of each `Values[i]` to the corresponding channel without format conversion. The number of bits copied is the channel width. For example, each channel of `R8G8B8A8_UNORM` receives eight bits. A raw buffer view uses only `Values[0]`, repeated in 32-bit elements.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1762:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:d32s8:0:authored:padding -->For an [interleaved D32S8 UAV](formats.md#d32s8-uavs), the application must set the upper 24 bits of `Values[1]` to zero when calling `ClearUnorderedAccessViewUint`.<!-- d3d12-review-inline:end:resource-operations:d32s8:0:authored:padding --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1767:modified:offline -->`ClearUnorderedAccessViewFloat` accepts only FLOAT, UNORM and SNORM UAVs. It converts floating-point values to the normalized format where applicable.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1767:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1770:modified:offline -->Neither UAV clear method accepts structured buffer UAVs. For an `R8_UNORM` UAV, `ClearUnorderedAccessViewUint` with `Values[0] == 0xff` writes the bit pattern `0xff`.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1770:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:structured-dispute:1:authored:migration-b25aef07a9968d79-0 -->Float clears convert the values to the destination format, including clamping to the destination UNORM or SNORM range. An out-of-range value for a UNORM or SNORM destination is clamped rather than treated as invalid usage. The runtime's denormal-to-zero conversion is defined behavior, even when the debug layer reports a denormal diagnostic.<!-- d3d12-review-inline:end:resource-operations:structured-dispute:1:authored:migration-b25aef07a9968d79-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearUnorderedAccessViewUint-remarks:3 -->**Unresolved diagnostic source qualification (human review pending).** The short reference's normalized range error claim is not reconciled with the bit-precise Uint and defined Float-clamping contracts. It does not impose an additional normalized input validity restriction.<!-- d3d12-review-inline:end:resource-operations:ClearUnorderedAccessViewUint-remarks:3 --></ins>

<a id="counter-interactions"></a>

#### Counter interactions

<ins><!-- d3d12-review-inline:begin:resource-operations:counter-lifetime-link:0:authored:migration-f2a78fa818681e2d-0 -->[Counter association and placement](binding.md#buffer-uav) identifies ordinary application-owned 32-bit storage, which may be in a separate resource from the UAV data. Clearing a UAV data view does not implicitly reset the associated counter. To initialize, copy, or read a counter, the application operates on its actual four backing bytes. If a separately selected ordinary view covers those same bytes, clearing that view modifies the bytes as data.<!-- d3d12-review-inline:end:resource-operations:counter-lifetime-link:0:authored:migration-f2a78fa818681e2d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:counter-lifetime-link:1:authored:migration-fa50973dd36af5fd-0 -->Copying the data resource does not implicitly copy a separate `pCounterResource`. Copying a buffer range that includes counter storage does copy those bytes. See [buffer UAVs](binding.md#buffer-uav).<!-- d3d12-review-inline:end:resource-operations:counter-lifetime-link:1:authored:migration-fa50973dd36af5fd-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:N-indirect-canonical-owner:0:authored:migration-c832ab52ab4ae046-0 -->Using copied counter bytes to produce indirect control data follows [argument initialization](indirect-execution.md#argument-initialization). An [indirect command count](indirect-execution.md#executeindirect) counts command records.<!-- d3d12-review-inline:end:resource-operations:N-indirect-canonical-owner:0:authored:migration-c832ab52ab4ae046-0 --></ins>

<a id="clearunorderedaccessviewuint"></a>

### ID3D12GraphicsCommandList::ClearUnorderedAccessViewUint

#### Declaration

```cpp
void ClearUnorderedAccessViewUint(
    D3D12_GPU_DESCRIPTOR_HANDLE ViewGPUHandleInCurrentHeap,
    D3D12_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    ID3D12Resource* pResource,
    const UINT Values[4],
    UINT NumRects,
    const D3D12_RECT* pRects
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1805:modified:offline -->Sets the selected elements of the unordered access view to the specified integer values. See [UAV clear values, descriptors and ordering](#uav-clear-values). For [feedback maps](#feedback-transcoding), the method ignores `Values` and `pRects`.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1805:modified:offline --></ins>

#### Parameters

[`ViewGPUHandleInCurrentHeap`](binding.md#descriptor-heaps)

A [D3D12_GPU_DESCRIPTOR_HANDLE](binding.md#descriptor-heaps) that references an initialized descriptor for the <ins><!-- d3d12-review-inline:begin:resource-operations:STYLE-O1-uint:0:preserved-repair:gpu-view-name -->unordered access<!-- d3d12-review-inline:end:resource-operations:STYLE-O1-uint:0:preserved-repair:gpu-view-name --></ins> view (UAV) that is to be cleared. This descriptor must be in a shader-visible descriptor heap, which must be set on the command list via [SetDescriptorHeaps](binding.md#descriptor-heaps).

[`ViewCPUHandle`](binding.md#descriptor-heaps)

A [D3D12_CPU_DESCRIPTOR_HANDLE](binding.md#descriptor-heaps) in a non-shader visible descriptor heap that references an initialized descriptor for the <ins><!-- d3d12-review-inline:begin:resource-operations:STYLE-O1-uint:1:preserved-repair:cpu-view-name -->unordered access<!-- d3d12-review-inline:end:resource-operations:STYLE-O1-uint:1:preserved-repair:cpu-view-name --></ins> view (UAV) that is to be cleared.

[`pResource`](resources.md#resource-storage)

A pointer to the [ID3D12Resource](resources.md#resource-storage) interface that represents the <ins><!-- d3d12-review-inline:begin:resource-operations:STYLE-O1-uint:2:preserved-repair:resource-view-name -->unordered access view<!-- d3d12-review-inline:end:resource-operations:STYLE-O1-uint:2:preserved-repair:resource-view-name --></ins> (UAV) resource to clear.

`Values`

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearUnorderedAccessViewUint-parameters:13 -->A 4-component array containing the values<!-- d3d12-review-inline:end:resource-operations:ClearUnorderedAccessViewUint-parameters:13 --></ins> to fill the <ins><!-- d3d12-review-inline:begin:resource-operations:STYLE-O1-uint:3:preserved-repair:values-view-name -->unordered access view<!-- d3d12-review-inline:end:resource-operations:STYLE-O1-uint:3:preserved-repair:values-view-name --></ins> resource with.

`NumRects`

The number of rectangles in the array that the *pRects* parameter specifies.

[`pRects`](rasterization.md#d3d12-rect)

An array of **D3D12\_RECT** structures for the rectangles in the resource view to clear. <ins><!-- d3d12-review-inline:begin:resource-operations:ClearUnorderedAccessViewUint-parameters:19 -->If `NumRects` is zero, the entire resource view is cleared; otherwise `pRects` supplies the counted rectangle array.<!-- d3d12-review-inline:end:resource-operations:ClearUnorderedAccessViewUint-parameters:19 --></ins>

#### Return values

None

<a id="clearunorderedaccessviewfloat"></a>

### ID3D12GraphicsCommandList::ClearUnorderedAccessViewFloat

#### Declaration

```cpp
void ClearUnorderedAccessViewFloat(
    D3D12_GPU_DESCRIPTOR_HANDLE ViewGPUHandleInCurrentHeap,
    D3D12_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    ID3D12Resource* pResource,
    const FLOAT Values[4],
    UINT NumRects,
    const D3D12_RECT* pRects
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:1860:modified:offline -->Sets the selected elements of the unordered access view to the specified floating-point values. See [UAV clear values, descriptors and ordering](#uav-clear-values).<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:1860:modified:offline --></ins>

#### Parameters

[`ViewGPUHandleInCurrentHeap`](binding.md#descriptor-heaps)

A [D3D12_GPU_DESCRIPTOR_HANDLE](binding.md#descriptor-heaps) that references an initialized descriptor for the <ins><!-- d3d12-review-inline:begin:resource-operations:STYLE-O1-float:1:preserved-repair:gpu-view-name -->unordered access<!-- d3d12-review-inline:end:resource-operations:STYLE-O1-float:1:preserved-repair:gpu-view-name --></ins> view (UAV) that is to be cleared. This descriptor must be in a shader-visible descriptor heap, which must be set on the command list via [SetDescriptorHeaps](binding.md#descriptor-heaps).

[`ViewCPUHandle`](binding.md#descriptor-heaps)

A [D3D12_CPU_DESCRIPTOR_HANDLE](binding.md#descriptor-heaps) in a non-shader visible descriptor heap that references an initialized descriptor for the <ins><!-- d3d12-review-inline:begin:resource-operations:STYLE-O1-float:2:preserved-repair:cpu-view-name -->unordered access<!-- d3d12-review-inline:end:resource-operations:STYLE-O1-float:2:preserved-repair:cpu-view-name --></ins> view (UAV) that is to be cleared.

[`pResource`](resources.md#resource-storage)

A pointer to the [ID3D12Resource](resources.md#resource-storage) interface that represents the <ins><!-- d3d12-review-inline:begin:resource-operations:STYLE-O1-float:3:preserved-repair:resource-view-name -->unordered access view<!-- d3d12-review-inline:end:resource-operations:STYLE-O1-float:3:preserved-repair:resource-view-name --></ins> (UAV) resource to clear.

`Values`

<ins><!-- d3d12-review-inline:begin:resource-operations:ClearUnorderedAccessViewFloat-parameters:13 -->A 4-component array containing the values<!-- d3d12-review-inline:end:resource-operations:ClearUnorderedAccessViewFloat-parameters:13 --></ins> to fill the <ins><!-- d3d12-review-inline:begin:resource-operations:STYLE-O1-float:4:preserved-repair:values-view-name -->unordered access view<!-- d3d12-review-inline:end:resource-operations:STYLE-O1-float:4:preserved-repair:values-view-name --></ins> resource with.

If you want to clear the UAV to a specific bit pattern, consider using [ID3D12GraphicsCommandList::ClearUnorderedAccessViewUint](#clearunorderedaccessviewuint).

`NumRects`

The number of rectangles in the array that the *pRects* parameter specifies.

[`pRects`](rasterization.md#d3d12-rect)

An array of **D3D12\_RECT** structures for the rectangles in the resource view to clear. <ins><!-- d3d12-review-inline:begin:resource-operations:ClearUnorderedAccessViewFloat-parameters:19 -->If `NumRects` is zero, the entire resource view is cleared; otherwise `pRects` supplies the counted rectangle array.<!-- d3d12-review-inline:end:resource-operations:ClearUnorderedAccessViewFloat-parameters:19 --></ins>

#### Return values

None

<a id="d3d12_clear_data"></a>

### D3D12_CLEAR_DATA

#### Declaration

```cpp
typedef struct D3D12_CLEAR_DATA
{
    union
    {
        FLOAT Floats[4];
        UINT Uints[4];
        INT Sints[4];
        BYTE Bytes[16];
    };
} D3D12_CLEAR_DATA;
```

#### Members

`Floats`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:85:authored:d3d12_clear_data-Floats -->Values for floating-point and normalized components. Apply the [data conversion rules](https://learn.microsoft.com/en-us/windows/win32/direct3d10/d3d10-graphics-programming-guide-resources-data-conversion).<!-- d3d12-review-inline:end:resource-operations:async621:85:authored:d3d12_clear_data-Floats --></ins>

`Uints`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:86:authored:d3d12_clear_data-Uints -->Values for unsigned integer components. Copy the low bits of each value up to the width of the corresponding channel.<!-- d3d12-review-inline:end:resource-operations:async621:86:authored:d3d12_clear_data-Uints --></ins>

`Sints`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:87:authored:d3d12_clear_data-Sints -->Signed integer values with the same bit selection as `Uints`.<!-- d3d12-review-inline:end:resource-operations:async621:87:authored:d3d12_clear_data-Sints --></ins>

`Bytes`

Array of 16 bytes used for clearing to raw values.

#### Component mapping

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:89:authored:component-map -->The format determines which components a clear or formatted fill uses. These tables map values to channels for supported operations.<!-- d3d12-review-inline:end:resource-operations:async621:89:authored:component-map --></ins>

| DXGI_FORMAT                            | R           | G           | B           | A           |
|----------------------------------------|-------------|-------------|-------------|-------------|
| `DXGI_FORMAT_R32G32B32A32_FLOAT`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R32G32B32A32_UINT`        | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | `Uints[3]`  |
| `DXGI_FORMAT_R32G32B32A32_SINT`        | `Sints[0]`  | `Sints[1]`  | `Sints[2]`  | `Sints[3]`  |
| `DXGI_FORMAT_R32G32B32_FLOAT`          | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_R32G32B32_UINT`           | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | N/A         |
| `DXGI_FORMAT_R32G32B32_SINT`           | `Sints[0]`  | `Sints[1]`  | `Sints[2]`  | N/A         |
| `DXGI_FORMAT_R16G16B16A16_FLOAT`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R16G16B16A16_UNORM`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R16G16B16A16_UINT`        | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | `Uints[3]`  |
| `DXGI_FORMAT_R16G16B16A16_SNORM`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R16G16B16A16_SINT`        | `Sints[0]`  | `Sints[1]`  | `Sints[2]`  | `Sints[3]`  |
| `DXGI_FORMAT_R32G32_FLOAT`             | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R32G32_UINT`              | `Uints[0]`  | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R32G32_SINT`              | `Sints[0]`  | `Sints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R32_FLOAT_X8X24_TYPELESS` | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_X32_TYPELESS_G8X24_UINT`  | N/A         | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R10G10B10A2_UNORM`        | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R10G10B10A2_UINT`         | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | `Uints[3]`  |
| `DXGI_FORMAT_R11G11B10_FLOAT`          | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_R8G8B8A8_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`      | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R8G8B8A8_UINT`            | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | `Uints[3]`  |
| `DXGI_FORMAT_R8G8B8A8_SNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R8G8B8A8_SINT`            | `Sints[0]`  | `Sints[1]`  | `Sints[2]`  | `Sints[3]`  |
| `DXGI_FORMAT_R16G16_FLOAT`             | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R16G16_UNORM`             | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R16G16_UINT`              | `Uints[0]`  | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R16G16_SNORM`             | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R16G16_SINT`              | `Sints[0]`  | `Sints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R32_FLOAT`                | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R32_UINT`                 | `Uints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R32_SINT`                 | `Sints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R24_UNORM_X8_TYPELESS`    | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_X24_TYPELESS_G8_UINT`     | N/A         | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R8G8_UNORM`               | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R8G8_UINT`                | `Uints[0]`  | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R8G8_SNORM`               | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R8G8_SINT`                | `Sints[0]`  | `Sints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R16_FLOAT`                | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R16_UNORM`                | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R16_UINT`                 | `Uints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R16_SNORM`                | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R16_SINT`                 | `Sints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R8_UNORM`                 | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R8_UINT`                  | `Uints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R8_SNORM`                 | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R8_SINT`                  | `Sints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_A8_UNORM`                 | N/A         | N/A         | N/A         | `Floats[3]` |
| `DXGI_FORMAT_R1_UNORM`                 | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R9G9B9E5_SHAREDEXP`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_R8G8_B8G8_UNORM`          | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_G8R8_G8B8_UNORM`          | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_B5G6R5_UNORM`             | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_B5G5R5A1_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_B8G8R8A8_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_B8G8R8X8_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_B8G8R8A8_UNORM_SRGB`      | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_B8G8R8X8_UNORM_SRGB`      | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_B4G4R4A4_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |

Floating point values for `DXGI_FORMAT_R9G9B9E5_SHAREDEXP` must be converted per specified [FLOAT -> RGBE Conversion rules](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm#19.3.2.2%20FLOAT%20-%3E%20RGBE%20Conversion).

Depth stencil formats use the same `D3D12_CLEAR_DATA` members and indices as the corresponding RGBA format in the same typeless families.

| DXGI_FORMAT                        | D           | S          |
|------------------------------------|-------------|------------|
| `DXGI_FORMAT_D32_FLOAT_S8X24_UINT` | `Floats[0]` | `Uints[1]` |
| `DXGI_FORMAT_D32_FLOAT`            | `Floats[0]` | N/A        |
| `DXGI_FORMAT_D24_UNORM_S8_UINT`    | `Floats[0]` | `Uints[1]` |
| `DXGI_FORMAT_D16_UNORM`            | `Floats[0]` | N/A        |

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:94:authored:yuv -->For YUV formats the caller must convert components to normalized values and supply their raw bits in `Uints`. Each stored component uses the low bits up to its width. Only one value per channel is needed regardless of interleaving.<!-- d3d12-review-inline:end:resource-operations:async621:94:authored:yuv --></ins>

| YUV DXGI_FORMATS   | Y          | U          | V          | A          |
|--------------------|------------|------------|------------|------------|
| `DXGI_FORMAT_AYUV` | `Uints[0]` | `Uints[1]` | `Uints[2]` | `Uints[3]` |
| `DXGI_FORMAT_Y410` | `Uints[0]` | `Uints[1]` | `Uints[2]` | `Uints[3]` |
| `DXGI_FORMAT_Y416` | `Uints[0]` | `Uints[1]` | `Uints[2]` | `Uints[3]` |
| `DXGI_FORMAT_NV12` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_P010` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_P016` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_YUY2` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_Y210` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_Y216` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:96:authored:blocks -->For block-compressed formats use the low bytes of `Bytes` up to the size of one encoded block. Palettized formats, video decode output-only formats and sampler feedback formats are not supported.<!-- d3d12-review-inline:end:resource-operations:async621:96:authored:blocks --></ins>

<a id="bound-clears"></a>

### Clearing bound outputs

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:97:authored:binding -->The bound clear methods use the [current output bindings](command-list-state.md#output-bindings), including the attachments of an [open render pass](output-merger.md#render-pass-operation-surface). In an array view, `front` and `back` are offsets from `FirstArraySlice`. `front` selects the first slice to clear and `back` is one past the last.<!-- d3d12-review-inline:end:resource-operations:async621:97:authored:binding --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:98:authored:raster -->At each pixel, bound clears follow raster order with other bound clears, draws and draw-type `ExecuteIndirect` commands. Consecutive raster writes to the same output need no intervening barrier. Render targets use `D3D12_BARRIER_LAYOUT_RENDER_TARGET`. Depth/stencil aspects being cleared use `D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_WRITE`.<!-- d3d12-review-inline:end:resource-operations:async621:98:authored:raster --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:202:authored:bound-sync -->For other dependent accesses, the application must use enhanced barriers with the [depth/stencil or render target synchronization and access scopes](#async-recording) for the affected output, or aggregates that cover them.<!-- d3d12-review-inline:end:resource-operations:async621:202:authored:bound-sync --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:99:authored:init -->Neither method initializes a tiled or placed resource. Before clearing an aliased or tiled output, the application must initialize its render target or depth metadata using an enhanced barrier with `D3D12_TEXTURE_BARRIER_FLAG_DISCARD`.<!-- d3d12-review-inline:end:resource-operations:async621:99:authored:init --></ins>

<a id="clearbounddepthstencilview"></a>

### ID3D12GraphicsCommandList12::ClearBoundDepthStencilView

#### Declaration

```cpp
void ClearBoundDepthStencilView(
    D3D12_CLEAR_FLAGS ClearFlags,
    FLOAT Depth,
    UINT8 Stencil,
    UINT NumRegions,
    const D3D12_BOX* pRegions
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:100:authored:clearbounddepthstencilview -->Clears the selected aspects of the [bound depth/stencil view](#bound-clears). The application must bind the view before clearing it. The selected aspects require [depth/stencil write access](#async-recording).<!-- d3d12-review-inline:end:resource-operations:async621:100:authored:clearbounddepthstencilview --></ins>

#### Parameters

[`ClearFlags`](#d3d12-clear-flags)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:101:authored:clearbounddepthstencilview-ClearFlags -->[in] Specify `D3D12_CLEAR_FLAG_DEPTH`, `D3D12_CLEAR_FLAG_STENCIL` or their bitwise OR.<!-- d3d12-review-inline:end:resource-operations:async621:101:authored:clearbounddepthstencilview-ClearFlags --></ins>

`Depth`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:102:authored:clearbounddepthstencilview-Depth -->[in] A value to clear the depth buffer with. This value is clamped between 0 and 1.<!-- d3d12-review-inline:end:resource-operations:async621:102:authored:clearbounddepthstencilview-Depth --></ins>

`Stencil`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:103:authored:clearbounddepthstencilview-Stencil -->[in] A value to clear the stencil buffer with. This value is ignored if the view format does not include stencil.<!-- d3d12-review-inline:end:resource-operations:async621:103:authored:clearbounddepthstencilview-Stencil --></ins>

`NumRegions`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:104:authored:clearbounddepthstencilview-NumRegions -->[in] Number of boxes in `pRegions`. Use zero for a full clear.<!-- d3d12-review-inline:end:resource-operations:async621:104:authored:clearbounddepthstencilview-NumRegions --></ins>

[`pRegions`](#d3d12-box)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:105:authored:clearbounddepthstencilview-pRegions -->[in, optional] Array of regions in the view. Regions are clamped to the dimensions of the subresource. This pointer must be `NULL` exactly when `NumRegions` is zero. In that case the method clears the entire view.<!-- d3d12-review-inline:end:resource-operations:async621:105:authored:clearbounddepthstencilview-pRegions --></ins>

#### Return values

None

#### Debug layer

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:207:authored:dsv-overlap -->The debug layer reports overlapping boxes within the depth/stencil view.<!-- d3d12-review-inline:end:resource-operations:async621:207:authored:dsv-overlap --></ins>

<a id="clearboundrendertargetviews"></a>

### ID3D12GraphicsCommandList12::ClearBoundRenderTargetViews

#### Declaration

```cpp
void ClearBoundRenderTargetViews(
    UINT RenderTargetMask,
    const D3D12_CLEAR_DATA* pClearValues,
    const UINT* pNumRegions,
    const D3D12_BOX* const* ppRegions
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:106:authored:clearboundrendertargetviews -->Clears the selected [bound render target views](#bound-clears) in one command. Each selected slot must have a render target bound with [render target access](#async-recording). The slot index selects the corresponding entries in all arrays. For example, mask `0x5` uses entries 0 and 2, not entries 0 and 1.<!-- d3d12-review-inline:end:resource-operations:async621:106:authored:clearboundrendertargetviews --></ins>

#### Parameters

`RenderTargetMask`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:107:authored:clearboundrendertargetviews-RenderTargetMask -->[in] Bits 0–7 correspond to slots 0–7. The application must select at least one slot and set bits 8–31 to zero.<!-- d3d12-review-inline:end:resource-operations:async621:107:authored:clearboundrendertargetviews-RenderTargetMask --></ins>

[`pClearValues`](#d3d12_clear_data)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:108:authored:clearboundrendertargetviews-pClearValues -->[in] Clear values indexed by slot. The declared array extent is eight entries. Integer components require `Uints` or `Sints`, not `Floats`.<!-- d3d12-review-inline:end:resource-operations:async621:108:authored:clearboundrendertargetviews-pClearValues --></ins>

`pNumRegions`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:109:authored:clearboundrendertargetviews-pNumRegions -->[in, optional] Region counts indexed by slot, with a declared extent of eight entries. If `NULL`, all selected views are cleared in full and `ppRegions` must be `NULL`.<!-- d3d12-review-inline:end:resource-operations:async621:109:authored:clearboundrendertargetviews-pNumRegions --></ins>

[`ppRegions`](#d3d12-box)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:110:authored:clearboundrendertargetviews-ppRegions -->[in, optional] Pointers to box arrays indexed by slot, with a declared extent of eight entries. A positive count for a selected slot requires both `ppRegions` and the corresponding pointer to be non-null. Use a zero count and a null entry to clear a selected view in full.<!-- d3d12-review-inline:end:resource-operations:async621:110:authored:clearboundrendertargetviews-ppRegions --></ins>

#### Return values

None

#### Debug layer

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:208:authored:rtv-overlap -->For each selected render target, the debug layer reports overlapping boxes in that target’s region array.<!-- d3d12-review-inline:end:resource-operations:async621:208:authored:rtv-overlap --></ins>

<a id="d3d12_clear_texture_desc"></a>

### D3D12_CLEAR_TEXTURE_DESC

#### Declaration

```cpp
typedef struct D3D12_CLEAR_TEXTURE_DESC
{
    ID3D12Resource* pTexture;
    UINT SubresourceIndex;
    D3D12_CLEAR_DATA ClearValue;
    DXGI_FORMAT Format;
    const D3D12_BOX* pRegion;
} D3D12_CLEAR_TEXTURE_DESC;
```

#### Members

[`pTexture`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:111:authored:d3d12_clear_texture_desc-pTexture -->[in] Pointer to the texture containing the subresource being cleared.<!-- d3d12-review-inline:end:resource-operations:async621:111:authored:d3d12_clear_texture_desc-pTexture --></ins>

`SubresourceIndex`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:112:authored:d3d12_clear_texture_desc-SubresourceIndex -->[in] Index of the subresource to clear. A single index can select an individual plane. Use `0xFFFFFFFF` with the full resource format to select all subresources, including all planes.<!-- d3d12-review-inline:end:resource-operations:async621:112:authored:d3d12_clear_texture_desc-SubresourceIndex --></ins>

[`ClearValue`](#d3d12_clear_data)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:113:authored:d3d12_clear_texture_desc-ClearValue -->[in] Value to set in the cleared data. Interpretation of this data depends on the value of `Format`.<!-- d3d12-review-inline:end:resource-operations:async621:113:authored:d3d12_clear_texture_desc-ClearValue --></ins>

`Format`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:114:authored:d3d12_clear_texture_desc-Format -->[in] `DXGI_FORMAT_UNKNOWN` selects the resource creation format. The effective clear format must be typed. The debug layer checks that it belongs to the resource format family or appears in the explicit cast list.<!-- d3d12-review-inline:end:resource-operations:async621:114:authored:d3d12_clear_texture_desc-Format --></ins>

[`pRegion`](#d3d12-box)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:115:authored:d3d12_clear_texture_desc-pRegion -->[in, optional] Box to clear, or `NULL` for the entire selected subresource or subresources. The box cannot select a range of array slices. For an all-subresource clear a non-null box requires identical logical dimensions across all subresources, even if their physical plane sizes differ. Do not supply a box across multiple mip levels.<!-- d3d12-review-inline:end:resource-operations:async621:115:authored:d3d12_clear_texture_desc-pRegion --></ins>

#### Region alignment

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:116:authored:region-align -->Each horizontal and vertical boundary must align to the largest corresponding block dimension among the selected subresources or equal the logical dimension. Block-compressed textures use 4 by 4 blocks. For video formats the most subsampled plane determines alignment. The table gives alignment for all planes together.<!-- d3d12-review-inline:end:resource-operations:async621:116:authored:region-align --></ins>

| Format             | Horiz Alignment | Vert Alignment |
|--------------------|-----------------|----------------|
| `DXGI_FORMAT_AYUV` | 1               | 1              |
| `DXGI_FORMAT_Y410` | 1               | 1              |
| `DXGI_FORMAT_Y416` | 1               | 1              |
| `DXGI_FORMAT_NV12` | 2               | 2              |
| `DXGI_FORMAT_P010` | 2               | 2              |
| `DXGI_FORMAT_P016` | 2               | 2              |
| `DXGI_FORMAT_YUY2` | 2               | 1              |
| `DXGI_FORMAT_Y210` | 2               | 1              |
| `DXGI_FORMAT_Y216` | 2               | 1              |

<a id="cleartexturesubresources"></a>

### ID3D12GraphicsCommandList12::ClearTextureSubresources

#### Declaration

```cpp
void ClearTextureSubresources(
    UINT NumClearDescs,
    const D3D12_CLEAR_TEXTURE_DESC* pClearDescs
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:118:authored:cleartexturesubresources -->Clears a set of texture subresource regions. The texture need not allow render target or unordered access use. Each selected subresource must use an [asynchronous copy destination layout](#async-layouts). When descriptors use different layouts, barriers must cover the accesses for all affected layouts in the command buffer execution scope. The debug layer reports overlapping destinations.<!-- d3d12-review-inline:end:resource-operations:async621:118:authored:cleartexturesubresources --></ins>

#### Parameters

`NumClearDescs`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:119:authored:cleartexturesubresources-NumClearDescs -->[in] Number of descriptors. Must be greater than zero.<!-- d3d12-review-inline:end:resource-operations:async621:119:authored:cleartexturesubresources-NumClearDescs --></ins>

[`pClearDescs`](#d3d12_clear_texture_desc)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:120:authored:cleartexturesubresources-pClearDescs -->[in] Pointer to an array of `NumClearDescs` clear descriptors.<!-- d3d12-review-inline:end:resource-operations:async621:120:authored:cleartexturesubresources-pClearDescs --></ins>

#### Return values

None

<a id="d3d12_fill_buffer_desc"></a>

### D3D12_FILL_BUFFER_DESC

#### Declaration

```cpp
typedef struct D3D12_FILL_BUFFER_DESC
{
    ID3D12Resource* pBuffer;
    UINT64 Offset;
    D3D12_CLEAR_DATA FillValue;
    DXGI_FORMAT Format;
    UINT RawPatternSizeInBytes;
    UINT RepeatCount;
} D3D12_FILL_BUFFER_DESC;
```

#### Members

[`pBuffer`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:121:authored:d3d12_fill_buffer_desc-pBuffer -->[in] Pointer to the buffer to fill.<!-- d3d12-review-inline:end:resource-operations:async621:121:authored:d3d12_fill_buffer_desc-pBuffer --></ins>

`Offset`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:122:authored:d3d12_fill_buffer_desc-Offset -->[in] Byte offset to the start of the fill region. Align to one byte for a one-byte pattern, two bytes for a two-byte pattern and four bytes for larger patterns.<!-- d3d12-review-inline:end:resource-operations:async621:122:authored:d3d12_fill_buffer_desc-Offset --></ins>

[`FillValue`](#d3d12_clear_data)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:123:authored:d3d12_fill_buffer_desc-FillValue -->[in] Value to use for the fill pattern. `DXGI_FORMAT_UNKNOWN` selects the least significant `RawPatternSizeInBytes` bytes in `FillValue.Bytes`. Otherwise the value is interpreted according to `Format`.<!-- d3d12-review-inline:end:resource-operations:async621:123:authored:d3d12_fill_buffer_desc-FillValue --></ins>

`Format`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:124:authored:d3d12_fill_buffer_desc-Format -->[in] Use `DXGI_FORMAT_UNKNOWN` for raw data or a typed format with `D3D12_FORMAT_SUPPORT1_BUFFER`. Formatted fills of tiled buffers require a texel size of 1, 2, 4, 8 or 16 bytes.<!-- d3d12-review-inline:end:resource-operations:async621:124:authored:d3d12_fill_buffer_desc-Format --></ins>

`RawPatternSizeInBytes`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:125:authored:d3d12_fill_buffer_desc-RawPatternSizeInBytes -->[in] For raw data the size must be 1, 2, 4, 8, 12 or 16 bytes. Tiled buffers exclude 12-byte patterns. For formatted data this member must be zero.<!-- d3d12-review-inline:end:resource-operations:async621:125:authored:d3d12_fill_buffer_desc-RawPatternSizeInBytes --></ins>

`RepeatCount`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:126:authored:d3d12_fill_buffer_desc-RepeatCount -->[in] The number of times to repeat the fill pattern contiguously, starting at `Offset`. The debug layer reports `D3D12_MESSAGE_ID_FILLBUFFERS_INVALID_FILL_RANGE` if the requested range extends beyond the buffer.<!-- d3d12-review-inline:end:resource-operations:async621:126:authored:d3d12_fill_buffer_desc-RepeatCount --></ins>

<a id="fillbuffers"></a>

### ID3D12GraphicsCommandList12::FillBuffers

#### Declaration

```cpp
void FillBuffers(
    UINT NumFillDescs,
    const D3D12_FILL_BUFFER_DESC* pFillDescs
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:127:authored:fillbuffers -->Fills buffer memory with repeating patterns. Overlapping buffer fill regions in a single `FillBuffers` operation can result in nondeterministic data. The debug layer may report overlapping regions.<!-- d3d12-review-inline:end:resource-operations:async621:127:authored:fillbuffers --></ins>

#### Parameters

`NumFillDescs`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:128:authored:fillbuffers-NumFillDescs -->[in] Number of descriptors. Must be greater than zero.<!-- d3d12-review-inline:end:resource-operations:async621:128:authored:fillbuffers-NumFillDescs --></ins>

[`pFillDescs`](#d3d12_fill_buffer_desc)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:129:authored:fillbuffers-pFillDescs -->[in] Pointer to an array of `NumFillDescs` `D3D12_FILL_BUFFER_DESC` elements.<!-- d3d12-review-inline:end:resource-operations:async621:129:authored:fillbuffers-pFillDescs --></ins>

#### Return values

None

<a id="matrix-layout-conversion"></a>

## Matrix layout conversion

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:0:authored:intro -->[ConvertLinearAlgebraMatrix](#convertlinearalgebramatrix) converts the layout of matrices in GPU buffers. [GetLinearAlgebraMatrixConversionDestinationInfo](#getlinearalgebramatrixconversiondestinationinfo) determines the destination storage requirement.<!-- d3d12-review-inline:end:resource-operations:matrix621:0:authored:intro --></ins>

<a id="matrix-layout"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT

```cpp
typedef enum D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT
{
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_ROW_MAJOR,
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_COLUMN_MAJOR,
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_MUL_OPTIMAL,
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_OUTER_PRODUCT_OPTIMAL
} D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT;
```

#### Constants

`D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_ROW_MAJOR`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:1:authored:D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_ROW_MAJOR -->Elements of each row are consecutive.<!-- d3d12-review-inline:end:resource-operations:matrix621:1:authored:D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_ROW_MAJOR --></ins>

`D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_COLUMN_MAJOR`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:2:authored:D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_COLUMN_MAJOR -->Elements of each column are consecutive.<!-- d3d12-review-inline:end:resource-operations:matrix621:2:authored:D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_COLUMN_MAJOR --></ins>

`D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_MUL_OPTIMAL`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:3:authored:D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_MUL_OPTIMAL -->An implementation-dependent layout for multiplication.<!-- d3d12-review-inline:end:resource-operations:matrix621:3:authored:D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_MUL_OPTIMAL --></ins>

`D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_OUTER_PRODUCT_OPTIMAL`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:4:authored:D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_OUTER_PRODUCT_OPTIMAL -->An implementation-dependent layout for outer products.<!-- d3d12-review-inline:end:resource-operations:matrix621:4:authored:D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_OUTER_PRODUCT_OPTIMAL --></ins>

<a id="matrix-dest-info"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO
{
    UINT DestSize;
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT DestLayout;
    UINT DestStride;
    UINT NumRows;
    UINT NumColumns;
    D3D12_LINEAR_ALGEBRA_DATATYPE DestDataType;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO;
```

#### Members

`DestSize`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:5:authored:DestSize -->Input/output. The size query writes the required number of bytes. For conversion, this field specifies the destination size in bytes.<!-- d3d12-review-inline:end:resource-operations:matrix621:5:authored:DestSize --></ins>

[`DestLayout`](#matrix-layout)

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:6:authored:DestLayout -->Input. Layout of the destination matrix.<!-- d3d12-review-inline:end:resource-operations:matrix621:6:authored:DestLayout --></ins>

`DestStride`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:7:authored:DestStride -->Input. Stride in bytes between successive rows for row-major layout or columns for column-major layout.<!-- d3d12-review-inline:end:resource-operations:matrix621:7:authored:DestStride --></ins>

`NumRows`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:8:authored:NumRows -->Input. Number of rows in the matrix.<!-- d3d12-review-inline:end:resource-operations:matrix621:8:authored:NumRows --></ins>

`NumColumns`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:9:authored:NumColumns -->Input. Number of columns in the matrix.<!-- d3d12-review-inline:end:resource-operations:matrix621:9:authored:NumColumns --></ins>

[`DestDataType`](devices-and-capabilities.md#d3d12_feature_data_linear_algebra_matrix_operation_support)

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:10:authored:DestDataType -->Input. Element type of the destination matrix.<!-- d3d12-review-inline:end:resource-operations:matrix621:10:authored:DestDataType --></ins>

<a id="getlinearalgebramatrixconversiondestinationinfo"></a>

### ID3D12Device17::GetLinearAlgebraMatrixConversionDestinationInfo

#### Declaration

```cpp
void GetLinearAlgebraMatrixConversionDestinationInfo(
    D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO* pDesc);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:11:authored:size -->The method writes the required destination size in bytes to `DestSize`. If the [linear algebra tier](devices-and-capabilities.md#d3d12_feature_data_linear_algebra_support) is below `D3D12_LINEAR_ALGEBRA_TIER_1_0`, the method writes zero to `DestSize`.<!-- d3d12-review-inline:end:resource-operations:matrix621:11:authored:size --></ins>

#### Parameters

[`pDesc`](#matrix-dest-info)

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:12:authored:query-param -->Input/output. Pointer to the destination description.<!-- d3d12-review-inline:end:resource-operations:matrix621:12:authored:query-param --></ins>

<a id="matrix-src-info"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO
{
    UINT SrcSize;
    D3D12_LINEAR_ALGEBRA_DATATYPE SrcDataType;
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT SrcLayout;
    UINT SrcStride;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO;
```

#### Members

`SrcSize`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:13:authored:SrcSize -->Input. Length of the source data in bytes.<!-- d3d12-review-inline:end:resource-operations:matrix621:13:authored:SrcSize --></ins>

[`SrcDataType`](devices-and-capabilities.md#d3d12_feature_data_linear_algebra_matrix_operation_support)

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:14:authored:SrcDataType -->Input. Element type of the source matrix.<!-- d3d12-review-inline:end:resource-operations:matrix621:14:authored:SrcDataType --></ins>

[`SrcLayout`](#matrix-layout)

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:15:authored:SrcLayout -->Input. Layout of the source matrix.<!-- d3d12-review-inline:end:resource-operations:matrix621:15:authored:SrcLayout --></ins>

`SrcStride`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:16:authored:SrcStride -->Input. Stride in bytes between successive rows for row-major layout or columns for column-major layout.<!-- d3d12-review-inline:end:resource-operations:matrix621:16:authored:SrcStride --></ins>

<a id="matrix-conversion-data"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA
{
    D3D12_GPU_VIRTUAL_ADDRESS DestVA;
    D3D12_GPU_VIRTUAL_ADDRESS SrcVA;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA;
```

#### Members

`DestVA`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:17:authored:DestVA -->Input/output. GPU virtual address of the destination matrix.<!-- d3d12-review-inline:end:resource-operations:matrix621:17:authored:DestVA --></ins>

`SrcVA`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:18:authored:SrcVA -->Input. GPU virtual address of the source matrix.<!-- d3d12-review-inline:end:resource-operations:matrix621:18:authored:SrcVA --></ins>

<a id="matrix-conversion-info"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO {
    D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO      DestInfo;
    D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO       SrcInfo;
    D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA           DataDesc;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO;
```

#### Members

[`DestInfo`](#matrix-dest-info)

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:19:authored:DestInfo -->Destination description and dimensions of both matrices.<!-- d3d12-review-inline:end:resource-operations:matrix621:19:authored:DestInfo --></ins>

[`SrcInfo`](#matrix-src-info)

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:20:authored:SrcInfo -->Source description for those dimensions.<!-- d3d12-review-inline:end:resource-operations:matrix621:20:authored:SrcInfo --></ins>

[`DataDesc`](#matrix-conversion-data)

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:21:authored:DataDesc -->Buffer addresses. The application must keep the referenced storage valid [until GPU use completes](execution.md#lifetime).<!-- d3d12-review-inline:end:resource-operations:matrix621:21:authored:DataDesc --></ins>

<a id="convertlinearalgebramatrix"></a>

### ID3D12GraphicsCommandList13::ConvertLinearAlgebraMatrix

#### Declaration

```cpp
void ConvertLinearAlgebraMatrix(
    const D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO* pDesc,
    UINT DescCount);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:22:authored:command -->The method records a batch of matrix layout conversions. Each conversion reads a source buffer and writes a destination buffer. See [buffer access and states](#recording-and-access).<!-- d3d12-review-inline:end:resource-operations:matrix621:22:authored:command --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:23:authored:errors -->The runtime records `E_FAIL` if the [command list type](execution.md#list-types-resources) is incompatible, a [render pass](output-merger.md#render-pass-operation-surface) is open or a pass is suspended. Otherwise, the runtime records `E_INVALIDARG` if the device does not support [linear algebra tier 1.0](devices-and-capabilities.md#d3d12_feature_data_linear_algebra_support) or higher. [Close](execution.md#close) reports the recording error.<!-- d3d12-review-inline:end:resource-operations:matrix621:23:authored:errors --></ins>

#### Parameters

[`pDesc`](#matrix-conversion-info)

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:24:authored:array -->Input. Pointer to an array of `DescCount` conversion descriptions.<!-- d3d12-review-inline:end:resource-operations:matrix621:24:authored:array --></ins>

`DescCount`

<ins><!-- d3d12-review-inline:begin:resource-operations:matrix621:25:authored:count -->Input. Number of descriptions in the array.<!-- d3d12-review-inline:end:resource-operations:matrix621:25:authored:count --></ins>

<a id="resolve-commands"></a>

## Resolve commands

<a id="resolve-formats"></a>

### Multisample formats, precision and sample patterns

Multisample resolve is performed in linear space, so conversion to linear for sRGB formats is
performed prior to any arithmetic operations on the resource data, similar to the requirement for
conversion to linear prior to filtering and blending arithmetic operations.

<ins><!-- d3d12-review-inline:begin:resource-operations:resolve-patterns:0:authored:migration-c1ef4311c17813df-0 -->For the fixed standard/center sample patterns, resolving is a simple average of the samples within each pixel. Other multisample quality modes use an implementation-dependent resolve algorithm. The regional modes specify minimum, maximum, average or decompression explicitly. They do not perform arbitrary color format conversion.<!-- d3d12-review-inline:end:resource-operations:resolve-patterns:0:authored:migration-c1ef4311c17813df-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:resolve-patterns:1:authored:migration-0f673902e3cc4809-0 -->[Color resolves](rasterization.md#sample-resolve-rendertarget) ignore sample positions and operate on stored samples. [Depth resolves](rasterization.md#sample-resolve-depthstencil) require the currently set positions to match the source contents; stencil resolves ignore positions. [Depth decompression/transitions](rasterization.md#sample-transitioning-out-of-depth_read-or-depth_write-state) retain that same pattern association.<!-- d3d12-review-inline:end:resource-operations:resolve-patterns:1:authored:migration-0f673902e3cc4809-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:resolve-patterns:2:authored:migration-bab2773b65b3d744-0 -->Format support is per operation: multisample rendering or load support does not by itself imply resolve support. See [`D3D12_FORMAT_SUPPORT1_MULTISAMPLE_RESOLVE` and multisample quality support](formats.md#support) and [resolve modes](#resolve-modes). [`ResolveSubresource`](#resolvesubresource) gives the ordinary typed/typeless format cases. The [fully typed casting restrictions](formats.md#casting), including the FLOAT/non-FLOAT and SNORM/UNORM exclusions, are separate from raw copy reinterpretation.<!-- d3d12-review-inline:end:resource-operations:resolve-patterns:2:authored:migration-bab2773b65b3d744-0 --></ins>

<a id="resolvesubresource"></a>

### ID3D12GraphicsCommandList::ResolveSubresource

#### Declaration

```cpp
void ResolveSubresource(
    ID3D12Resource* pDstResource,
    UINT DstSubresource,
    ID3D12Resource* pSrcResource,
    UINT SrcSubresource,
    DXGI_FORMAT Format
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:resolve -->`ResolveSubresource` resolves a multisampled source subresource into a single-sampled destination. The runtime checks the subresource indices, resource dimension types, selected extents, formats and sample counts when the application records the command.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:resolve --></ins>

#### Parameters

`pDstResource`

Destination resource. <ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresource-parameters:3 -->Must be created on<!-- d3d12-review-inline:end:resource-operations:ResolveSubresource-parameters:3 --></ins> a [D3D12_HEAP_TYPE_DEFAULT](resources.md#d3d12-heap-type) heap and be single-sampled. See [ID3D12Resource](resources.md#resource-storage).

`DstSubresource`

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:destination-index -->A valid zero-based subresource index in `pDstResource`. Use [D3D12CalcSubresource](resources.md#subresources) to calculate the index.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:destination-index --></ins>

`pSrcResource`

Source resource. Must be multisampled.

`SrcSubresource`

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:source-index -->A valid zero-based subresource index in `pSrcResource`.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:source-index --></ins>

`Format`

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:resolve-format -->The [format](formats.md#dxgi-format) must support multisample resolve and meet the [format requirements](#resolve-format-compatibility) for both resources.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:resolve-format --></ins>

#### Return values

None

<a id="resolve-format-compatibility"></a>

#### Format requirements

The source and destination resources must <ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresource-remarks:3:modified:source-e4f0b1786fdd021a-0-0 -->have<!-- d3d12-review-inline:end:resource-operations:ResolveSubresource-remarks:3:modified:source-e4f0b1786fdd021a-0-0 --></ins> the same resource <ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresource-remarks:3:modified:source-e4f0b1786fdd021a-0-1 -->dimension type. The selected source and destination subresources must<!-- d3d12-review-inline:end:resource-operations:ResolveSubresource-remarks:3:modified:source-e4f0b1786fdd021a-0-1 --></ins> have the same dimensions<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresource-remarks:3:modified:source-e4f0b1786fdd021a-0-2 -->; their parent resource dimensions need not match<!-- d3d12-review-inline:end:resource-operations:ResolveSubresource-remarks:3:modified:source-e4f0b1786fdd021a-0-2 --></ins>. In addition, they must have compatible formats. There are three scenarios for this:

<!-- d3d12-review-alert:begin:resource-operations:operations-editorial-20261218:1968:modified:offline -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Resource formats | Compatibility requirement | `Format` argument |
> |---|---|---|
> | Both typed | The formats must be identical. | Specify that format. |
> | One typed and one typeless | The typed format must be compatible with the typeless format, for example `DXGI_FORMAT_R32_FLOAT` and `DXGI_FORMAT_R32_TYPELESS`. | Specify the typed format. |
> | Both typeless | The typeless formats must be identical. | Specify a compatible format, for example `DXGI_FORMAT_R32_FLOAT` for `DXGI_FORMAT_R32_TYPELESS`. |

<!-- d3d12-review-alert:end:resource-operations:operations-editorial-20261218:1968:modified:offline -->

#### Selected-subresource shape

<ins><!-- d3d12-review-inline:begin:resource-operations:whole-resolve-shape:0:authored:migration-74fa8246fab00cd3-0 -->`ResolveSubresource` resolves the complete selected source subresource into the complete selected destination subresource. Unlike `CopyResource`, it does not require identical total mip/array/plane cardinalities. The source MSAA resource has mip zero. The destination may select a mip of a larger single-sampled texture, provided the selected subresource extents and the format/sample requirements match. For example, a 128×128 multisampled source can resolve into mip 2 of a 512×512 single-sampled destination texture, whose selected mip is 128×128. Other destination mips are not resolved by this call.<!-- d3d12-review-inline:end:resource-operations:whole-resolve-shape:0:authored:migration-74fa8246fab00cd3-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:resolve-states -->With [legacy barriers](synchronization.md#d3d12-resource-states), the source subresource must be in `D3D12_RESOURCE_STATE_RESOLVE_SOURCE` and the destination subresource in `D3D12_RESOURCE_STATE_RESOLVE_DEST`. The debug layer reports an error for an incorrect state.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:resolve-states --></ins>

<a id="resolvesubresourceregion"></a>

### ID3D12GraphicsCommandList1::ResolveSubresourceRegion

#### Declaration

```cpp
void ResolveSubresourceRegion(
    ID3D12Resource* pDstResource,
    UINT DstSubresource,
    UINT DstX,
    UINT DstY,
    ID3D12Resource* pSrcResource,
    UINT SrcSubresource,
    D3D12_RECT* pSrcRect,
    DXGI_FORMAT Format,
    D3D12_RESOLVE_MODE ResolveMode
);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2009:modified:offline -->`ResolveSubresourceRegion` resolves multisampled data, decompresses hardware metadata or [transcodes sampler feedback](#feedback-transcoding). The operation can cover a region or an entire subresource. Feedback transcoding can also cover the whole resource.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2009:modified:offline --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:1 -->`pDstResource`<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2015:modified:offline -->The destination resource. For an ordinary multisample resolve it must be single-sampled and created on a `D3D12_HEAP_TYPE_DEFAULT` heap. For `DECOMPRESS`, its sample count must match the source. See [compatible transcode resources](#feedback-transcoding) for the feedback modes.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2015:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:4 -->`DstSubresource`<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:4 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2019:modified:offline -->The zero-based destination subresource index. See [subresource indexing](resources.md#subresources) and the [feedback indexing rules](#feedback-indices) for uses of `UINT_MAX`.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2019:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:7 -->`DstX`<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:7 --></ins>

The X coordinate of the left-most edge of the destination region. The width of the destination region is the same as the width of the source rect.

<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:10 -->`DstY`<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:10 --></ins>

The Y coordinate of the top-most edge of the destination region. The height of the destination region is the same as the height of the source rect.

<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:13 -->`pSrcResource`<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:13 --></ins>

Source resource. <ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:15:modified:source-5867955982043c42-0-0 -->For ordinary resolve/decompression it must<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:15:modified:source-5867955982043c42-0-0 --></ins> be multisampled or <ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:15:modified:source-5867955982043c42-0-1 -->metadata-compressed; [feedback transcoding](#feedback-transcoding) has its own opaque/decoded source requirements<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:15:modified:source-5867955982043c42-0-1 --></ins>.

<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:16 -->`SrcSubresource`<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:16 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2035:modified:offline -->The zero-based source subresource index. See [feedback indexing](#feedback-indices) for uses of `UINT_MAX`.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2035:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:19 -->`pSrcRect`<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:19 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2039:modified:offline -->The source rectangle. A null pointer selects the entire subresource. See [feedback indexing](#feedback-indices) for restrictions on source rectangles when transcoding.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2039:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:22 -->`Format`<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:22 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2043:modified:offline -->The [format](formats.md#dxgi-format) for the resolve. For feedback transcoding, specify `DXGI_FORMAT_R8_UINT`.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2043:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:ResolveSubresourceRegion-parameters:25 -->[`ResolveMode`](#d3d12-resolve-mode)<!-- d3d12-review-inline:end:resource-operations:ResolveSubresourceRegion-parameters:25 --></ins>

Specifies the operation used to resolve the source samples.

When using the **D3D12\_RESOLVE\_MODE\_DECOMPRESS** operation, the sample count can be larger than 1 as long as the source and destination have the same sample count, and source and destination may specify the same resource as long as the source rect aligns with the destination X and Y coordinates, in which case decompression occurs in place.

When using the **D3D12\_RESOLVE\_MODE\_MIN**, **D3D12\_RESOLVE\_MODE\_MAX**, or **D3D12\_RESOLVE\_MODE\_AVERAGE** operation, the destination must have a sample count of 1.

#### Return values

None

#### Operation requirements

ResolveSubresourceRegion operates like [ResolveSubresource](#resolvesubresource) but allows for only part of a resource to be resolved and for source samples to be resolved in several ways. Partial resolves can be useful in multi-adapter scenarios; for example, when the rendered area has been partitioned across adapters, each adapter might only need to resolve the portion of a subresource that corresponds to its assigned partition.

<a id="resolve-modes"></a>

#### Resolve modes and decompression

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2065:modified:offline -->`MIN`, `MAX` and `AVERAGE` follow the Direct3D arithmetic precision rules. See [resolve modes](#d3d12-resolve-mode) for supported formats and [region requirements](#regional-resolve-support) for rectangle bounds and sample position tiers.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2065:modified:offline --></ins>
<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2082:modified:offline -->`DECOMPRESS` decompresses hardware metadata as needed, not BC texture data. The source and destination must have the same sample count. For [in-place decompression](#regional-resolve-support), use `RESOLVE_SOURCE` for the matching region. Even when the surfaces differ, some implementations also decompress the source. An implementation may decompress a larger region than requested. For depth content, the application must set the same sample positions on the command list that it used to generate the source content.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2082:modified:offline --></ins>

Implementations can often perform Multisample resolve faster than an
application writing its own shader, but in the worst case an
implementation may need to simply use the same sort of shader an
application would use to perform the resolve.

<a id="d3d12-resolve-mode"></a>

#### D3D12_RESOLVE_MODE

##### Declaration

```cpp
typedef enum D3D12_RESOLVE_MODE {
  D3D12_RESOLVE_MODE_DECOMPRESS = 0,
  D3D12_RESOLVE_MODE_MIN = 1,
  D3D12_RESOLVE_MODE_MAX = 2,
  D3D12_RESOLVE_MODE_AVERAGE = 3,
  D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK,
  D3D12_RESOLVE_MODE_DECODE_SAMPLER_FEEDBACK
} D3D12_RESOLVE_MODE;
```

##### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_RESOLVE_MODE_DECOMPRESS` | Resolves compressed source samples to their uncompressed values. When using this operation, the source and destination resources must have the same sample count, unlike the min, max, and average operations that require the destination to have a sample count of 1. |
| `D3D12_RESOLVE_MODE_MIN` | Resolves the source samples to their minimum value. It can be used with any render target or depth stencil format. |
| `D3D12_RESOLVE_MODE_MAX` | Resolves the source samples to their maximum value. It can be used with any render target or depth stencil format. |
| `D3D12_RESOLVE_MODE_AVERAGE` | Resolves the source samples to their average value. It can be used with any non-integer render target format, including the depth plane. It can't be used with integer render target formats, including the stencil plane. |
| `D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK` | <ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:1989:authored:offline -->Writes an opaque feedback map from its decoded representation.<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:1989:authored:offline --></ins> |
| `D3D12_RESOLVE_MODE_DECODE_SAMPLER_FEEDBACK` | <ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:1990:authored:offline -->Writes the application-usable representation of an opaque feedback map.<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:1990:authored:offline --></ins> |

<ins><!-- d3d12-review-inline:begin:resource-operations:resolve-feedback-modes:0:authored:migration-742ee9b96bd1dee2-0 -->The feedback modes follow the [sampler feedback transcoding](#feedback-transcoding) prerequisites, indexing, rectangles and value meanings, not the ordinary MSAA sample count rules.<!-- d3d12-review-inline:end:resource-operations:resolve-feedback-modes:0:authored:migration-742ee9b96bd1dee2-0 --></ins>

<a id="regional-resolve-support"></a>

#### Feature support and region requirements

<ins><!-- d3d12-review-inline:begin:resource-operations:regional-resolve-availability:0:authored:migration-41f3e7d79c17a274-0 -->Ordinary regional multisample resolve/decompression is supported with programmable sample position Tier 1 or Tier 2, reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS2.ProgrammableSamplePositionsTier`. Tier 0 does not support these ordinary regional modes. Feedback encode/decode instead follows `D3D12_FEATURE_DATA_D3D12_OPTIONS7.SamplerFeedbackTier` and its [feedback constraints](#feedback-transcoding). It does not require the ordinary programmable position capability.<!-- d3d12-review-inline:end:resource-operations:regional-resolve-availability:0:authored:migration-41f3e7d79c17a274-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:regions -->The source and destination rectangles must have the same width and height and lie within their selected subresources. A null source rectangle selects the entire source subresource. An ordinary resolve requires `left < right` and `top < bottom`. For an in-place `DECOMPRESS`, the source and destination must identify the same subresource and region. Both use resolve-source access.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:regions --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:requirements-20261218:0:modified:regional-errors -->The runtime checks the resources, subresources, formats, sample counts and rectangles for compatibility. Invalid parameters cause a [recording error](execution.md#close). Using an ordinary regional resolve mode without Tier 1 or higher support causes device removal. The debug layer also checks resolve accesses.<!-- d3d12-review-inline:end:resource-operations:requirements-20261218:0:modified:regional-errors --></ins>

<a id="resolvesubresourceregionasync"></a>

### ID3D12GraphicsCommandList12::ResolveSubresourceRegionAsync

#### Declaration

```cpp
void ResolveSubresourceRegionAsync(
    ID3D12Resource* pDestResource,
    UINT DestSubresource,
    UINT DestX,
    UINT DestY,
    ID3D12Resource* pSourceResource,
    UINT SourceSubresource,
    const D3D12_RECT* pSourceRect,
    DXGI_FORMAT Format,
    D3D12_RESOLVE_MODE ResolveMode
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:66:authored:resolvesubresourceregionasync -->Resolves a region without implied serialization with other resolve operations. The [mode and format rules](#d3d12-resolve-mode) for `MIN`, `MAX`, `AVERAGE` and `DECOMPRESS` apply. The debug layer reports an error if programmable sample positions are unsupported. For in-place `D3D12_RESOLVE_MODE_DECOMPRESS`, the destination coordinates must match the source origin. The common subresource uses `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE` instead of both [resolve accesses](#async-recording).<!-- d3d12-review-inline:end:resource-operations:async621:66:authored:resolvesubresourceregionasync --></ins>

#### Parameters

[`pDestResource`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:67:authored:resolvesubresourceregionasync-pDestResource -->[in] Destination resource. It must be single-sampled for `MIN`, `MAX` and `AVERAGE`. For `DECOMPRESS` its sample count must match the source.<!-- d3d12-review-inline:end:resource-operations:async621:67:authored:resolvesubresourceregionasync-pDestResource --></ins>

`DestSubresource`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:68:authored:resolvesubresourceregionasync-DestSubresource -->[in] A zero-based index that identifies the destination subresource.<!-- d3d12-review-inline:end:resource-operations:async621:68:authored:resolvesubresourceregionasync-DestSubresource --></ins>

`DestX`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:69:authored:resolvesubresourceregionasync-DestX -->[in] X coordinate of the left edge of the destination region. The width equals the source rectangle width.<!-- d3d12-review-inline:end:resource-operations:async621:69:authored:resolvesubresourceregionasync-DestX --></ins>

`DestY`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:70:authored:resolvesubresourceregionasync-DestY -->[in] Y coordinate of the top edge of the destination region. The height equals the source rectangle height.<!-- d3d12-review-inline:end:resource-operations:async621:70:authored:resolvesubresourceregionasync-DestY --></ins>

[`pSourceResource`](resources.md#resource-storage)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:71:authored:resolvesubresourceregionasync-pSourceResource -->[in] Multisampled or compressed source resource.<!-- d3d12-review-inline:end:resource-operations:async621:71:authored:resolvesubresourceregionasync-pSourceResource --></ins>

`SourceSubresource`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:72:authored:resolvesubresourceregionasync-SourceSubresource -->[in] A zero-based index that identifies the source subresource.<!-- d3d12-review-inline:end:resource-operations:async621:72:authored:resolvesubresourceregionasync-SourceSubresource --></ins>

[`pSourceRect`](rasterization.md#d3d12-rect)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:73:authored:resolvesubresourceregionasync-pSourceRect -->[in, optional] Rectangular region of the source resource to resolve. `NULL` selects the entire source subresource.<!-- d3d12-review-inline:end:resource-operations:async621:73:authored:resolvesubresourceregionasync-pSourceRect --></ins>

`Format`

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:74:authored:resolvesubresourceregionasync-Format -->[in] Specifies how the source and destination resource formats are consolidated.<!-- d3d12-review-inline:end:resource-operations:async621:74:authored:resolvesubresourceregionasync-Format --></ins>

[`ResolveMode`](#d3d12-resolve-mode)

<ins><!-- d3d12-review-inline:begin:resource-operations:async621:75:authored:resolvesubresourceregionasync-ResolveMode -->[in] Specifies the operation used to resolve the source samples. `D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK` and `D3D12_RESOLVE_MODE_DECODE_SAMPLER_FEEDBACK` are not supported by `ResolveSubresourceRegionAsync`.<!-- d3d12-review-inline:end:resource-operations:async621:75:authored:resolvesubresourceregionasync-ResolveMode --></ins>

#### Return values

None

<a id="feedback-transcoding"></a>

### Sampler feedback copy, clear and transcoding

<ins><!-- d3d12-review-inline:begin:resource-operations:feedback-owner-links:0:authored:migration-acdcbfb72150f1d3-0 -->The opaque feedback formats are `DXGI_FORMAT_SAMPLER_FEEDBACK_MIN_MIP_OPAQUE` and `DXGI_FORMAT_SAMPLER_FEEDBACK_MIP_REGION_USED_OPAQUE`.<!-- d3d12-review-inline:end:resource-operations:feedback-owner-links:0:authored:migration-acdcbfb72150f1d3-0 --></ins>

When a feedback map is said to be "cleared", it does not have feedback written for any mip. Generally, applications can clear feedback maps using a command list API.

If the implementation's interpretation of a cleared feedback map is equivalent to all-zero allocations for the resource, and the resource has not been created with the D3D12_HEAP_FLAG_CREATE_NOT_ZEROED flag, then it can be said that "committed feedback maps are created cleared".

Placed feedback maps have undefined contents upon creation. To clear them, applications can use a clear or discard command list API.

#### Copying
Applications can copy feedback maps using CopyResource.

Copying feedback maps using CopyTextureRegion is not supported.

#### Transcoding
Feedback maps are transcoded to and from an application-usable format using the API ResolveSubresourceRegion with resolve modes D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK and D3D12_RESOLVE_MODE_DECODE_SAMPLER_FEEDBACK.

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2174:modified:offline -->The source and destination rectangles have the same size. Both use the coordinate space of the decoded resource, not the opaque feedback map.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2174:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2178:modified:offline -->`ResolveSubresourceRegion` can transcode one subresource or the whole resource. For one subresource, use the [indices for the feedback map type](#feedback-indices). For the whole resource, set both subresource indices to `UINT_MAX`.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2178:modified:offline --></ins>

Applications can transcode all subresources using UINT_MAX subresource indices, or use sub-rectangle semantics, but not both at the same time.

##### Compatible transcode resources

###### General semantics

When transcoding an opaque feedback resource to or from a non-opaque one, the non-opaque resource has the following properties:
* It is dimension TEXTURE2D.
* For a feedback map of texture size {FeedbackWidth, FeedbackHeight}, and mip region of {MipRegionWidth, MipRegionHeight}
  * It has a width of at least ceil(FeedbackWidth / MipRegionWidth).
  * It has a height of at least ceil(FeedbackHeight / MipRegionHeight).
* It has the same DepthOrArraySize of the feedback resource.
  * If the feedback resource is of MIN_MIP type, it has mip count 1.
  * If the feedback resource is of MIP_REGION_USED type, it has the mip count of the paired resource.
    * There may be a requirement of padding the transcode resource in order to have the necessary number of mips.
* It has format DXGI_FORMAT_R8_UINT.
* It, like the feedback texture, has sample count 1, sample quality 0.

The following properties are free to be decided by the application for its purposes:
* alignment
* flags
* allocation type (e.g., <ins><!-- d3d12-review-inline:begin:resource-operations:feedback-copy-transcode:11:modified:source-f6feb01727eab2e6-0-0 -->committed<!-- d3d12-review-inline:end:resource-operations:feedback-copy-transcode:11:modified:source-f6feb01727eab2e6-0-0 --></ins>, placed or reserved).

###### Additional semantics for encoding and decoding MinMip feedback maps

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2205:modified:offline -->For a MinMip feedback map with array size 1, the application can use a buffer instead of a texture for the decoded data.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2205:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:2207:modified:offline -->When using this buffer alternative, the non-opaque resource has the following properties:<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:2207:modified:offline --></ins>
* It is a BUFFER.
* For a feedback map of <ins><!-- d3d12-review-inline:begin:resource-operations:feedback-copy-transcode:14:modified:source-e4b44c28fe5d29c1-0-0 -->texture<!-- d3d12-review-inline:end:resource-operations:feedback-copy-transcode:14:modified:source-e4b44c28fe5d29c1-0-0 --></ins> size {FeedbackWidth, FeedbackHeight}
  * It has a size of at least ceil(FeedbackWidth / MipRegionWidth) * ceil(FeedbackHeight / MipRegionHeight).
* It, like all buffers, has format DXGI_FORMAT_UNKNOWN.
* It, like all buffers, has sample count 1, sample quality 0.

###### Deciding whether to transcode MinMip feedback maps to a texture or buffer

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2216:modified:offline -->An application can decode to a texture for subsequent texture operations or to a buffer for direct CPU readback.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2216:modified:offline --></ins>

##### Transcode resources and padding
A resource used with transcoding may have padding compared to what is strictly required to store feedback.

When transcoding using a non-opaque texture, if the subresource of the transcode resource is larger than necessary, the unused padding is located at the right and bottom. That is to say, when a resource used for transcoding is larger than necessary, the start of the data is locked to the top-left corner.

When transcoding using a non-opaque buffer, if the buffer is larger than necessary, the unused padding is located at the end. That is to say, if the buffer is larger than necessary, then the start of the data is locked to the start of the buffer.

##### Encoding cleared feedback
With a MinMip feedback map, encoding a value of 0xFF is taken to mean "no feedback is requested" for that mip region.

With a MipRegionUsed feedback map, encoding values of 0x0 is taken to mean "no feedback is requested" for a given mip level and mip region.

##### Transitivity for MipRegionUsed feedback maps
<!-- d3d12-review-alert:begin:resource-operations:feedback-copy-transcode:25:modified:migration-42624e242c28d7fb-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> If an application
> * has opaque feedback map A
> * decodes A into a non-opaque resource B
> * encodes B into feedback map C

<!-- d3d12-review-alert:end:resource-operations:feedback-copy-transcode:25:modified:migration-42624e242c28d7fb-0 -->

then A and C contain equivalent feedback.

If an application
* has non-opaque resource A
* encodes A into a feedback map B
* decodes B into resource C

then A and C contain the same data.

Note that this section describes MipRegionUsed feedback maps. Transitivity is not guaranteed for MinMip feedback maps in general.

This is related to the conservative behavior of sampler feedback: for example, suppose you're encoding a MinMip feedback map with 5 mips, and the last paired mip is size 1x1.
  * The source buffer you encode contains no mip (0xff) everywhere except a single texel containing index 4.
  * When you decode that feedback, there won't be any feedback which points to no mip (0xff). All the returned mip levels contained in the resulting buffer will be 4.

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2258:modified:offline -->If a sampling operation instead accesses the tail mip in this example, all decoded mip levels are at most 4. Sampler feedback is most precise at mip zero and becomes less precise at higher mip indices.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2258:modified:offline --></ins>

#### Feedback maps for texture arrays
Feedback maps for paired texture arrays are supported, but the feedback map and the paired texture array need to have the same array size.

#### Heap serialization of feedback maps
Feedback maps are eligible for heap serialization on platforms that support it (i.e., heap serialization tier greater than D3D12_HEAP_SERIALIZATION_TIER_0). Applications can serialize and de-serialize feedback maps' contents using CopyResource, and forego transcoding if the GPU and driver stay consistent and they do not wish to understand the feedback maps' contents.

<a id="heap-serialization-capability"></a>
<a id="d3d12-heap-serialization-tier"></a>

<ins><!-- d3d12-review-inline:begin:resource-operations:heap-serialization-gate:0:authored:opus-tier10-route -->Feedback map heap serialization requires a reported [`D3D12_HEAP_SERIALIZATION_TIER_10`](devices-and-capabilities.md#d3d12-heap-serialization-tier), discovered through [`D3D12_FEATURE_DATA_SERIALIZATION`](devices-and-capabilities.md#d3d12_feature_data_serialization).<!-- d3d12-review-inline:end:resource-operations:heap-serialization-gate:0:authored:opus-tier10-route --></ins>

<a id="feedback-indices"></a>

#### Transcode indexing and clear operations

<ins><!-- d3d12-review-inline:begin:resource-operations:feedback-api-contributions:0:modified:source-8e0beb9a93d07b9f-0-0 -->For feedback transcoding, nonzero destination X and<!-- d3d12-review-inline:end:resource-operations:feedback-api-contributions:0:modified:source-8e0beb9a93d07b9f-0-0 --></ins> Y are permitted.

When transcoding, the consolidated format is DXGI_FORMAT_R8_UINT.

Source rect semantics are permitted for MipRegionUsed feedback maps. They are not permitted for MinMip feedback maps. This applies to both encode and decode.

When using source rect semantics with MipRegionUsed feedback maps the co-ordinates of the source rectangle, and the destination X and Y are in the space of a *transcoded resource*. Applications do not use co-ordinate systems of any opaque, vendor-specific resources.

To transcode the <ins><!-- d3d12-review-inline:begin:resource-operations:feedback-api-contributions:4:modified:source-e837f29e7061102a-0-0 -->whole resource<!-- d3d12-review-inline:end:resource-operations:feedback-api-contributions:4:modified:source-e837f29e7061102a-0-0 --></ins> at once, specify UINT_MAX as the source and dest subresource indices.

Some specific semantics are required for MIN_MIP type feedback maps since their transcoded representation has a flattened mip chain:
* For resolve mode DECODE where a MinMip map is a source, SrcSubresource should be UINT_MAX, or -1
* For resolve mode ENCODE where a MinMip map is a dest, DstSubresource should be UINT_MAX <ins><!-- d3d12-review-inline:begin:resource-operations:feedback-api-contributions:5:modified:source-13236b64d71daac0-0-0 -->(that is, -1)<!-- d3d12-review-inline:end:resource-operations:feedback-api-contributions:5:modified:source-13236b64d71daac0-0-0 --></ins>

When resolving arrays:
* The non-opaque transcode array size equals the feedback map array size.
* The subresource index used with the resolve corresponds to the desired array slice to transcode (unless it is -1). Namely:
   * When decoding a MinMip array, the source subresource is -1 and the destination subresource is the desired array slice.
   * When decoding a MipRegionUsed array, the source and destination subresources match the desired subresource (factor of mip and array slice).
   * When encoding a MinMip array, the source subresource is the desired array slice and the destination subresource is -1.
   * When encoding a MipRegionUsed array, the source and destination subresources match the desired subresource (factor of mip and array slice).

For clearing, ClearUnorderedAccessViewUint is used. The four number values passed to it, ordinarily used for specifying what to clear each channel to, are ignored. A cleared feedback map can be thought of as meaning "no mips have been requested for any mip region."
* If transcoded, a cleared MinMip feedback map consists of all 255 (0xFF) values.
* If transcoded, a cleared MipRegionUsed feedback map consists of all 0 values.

Sub-rectangle semantics are not supported, and are ignored when clearing feedback maps.

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2301:modified:offline -->To set specific feedback values, use [ResolveSubresourceRegion](#resolvesubresourceregion) with `D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK`.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2301:modified:offline --></ins>

#### Example: a non-power-of-two paired texture

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2315:modified:offline -->Each texel of a decoded feedback map represents a mip region of the paired texture. Mip region dimensions must be powers of two. A 4×4 region covers 16 texels, but a texture dimension need not be a multiple of four.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2315:modified:offline --></ins>

Consider a mip region size of 4x4, with a 15x15 paired texture that has two mips. For this, a 4x4 feedback map (in transcoded space) is used. Suppose the feedback map already had some data written to it:

![Npot0](../images/SamplerFeedback/Npot0.png "Npot0")

In this figure, blue feedback map texels indicate they came from a sample of the blue region of the paired texture, and so on for different colors.

Suppose that there was feedback that needed to be written for a sample at mip level 1:

![Npot1](../images/SamplerFeedback/Npot1.png "Npot1")

In this case, a “grid” should be considered <ins><!-- d3d12-review-inline:begin:resource-operations:feedback-npot:9:modified:source-fa7d5f077d940b3d-0-0 -->spatially<!-- d3d12-review-inline:end:resource-operations:feedback-npot:9:modified:source-fa7d5f077d940b3d-0-0 --></ins> projected over-top of the feedback map, to determine the co-ordinate (i.e., in transcoded space) of where to write the feedback.

![Npot2](../images/SamplerFeedback/Npot2.png "Npot2")


Feedback is written to the appropriate spot.

![Npot3](../images/SamplerFeedback/Npot3.png "Npot3")

In this way, there is predictability of where feedback will be written for non-power-of-two texture cases.

<a id="discard-commands"></a>

## Resource discard

<a id="discardresource"></a>

### ID3D12GraphicsCommandList::DiscardResource

#### Declaration

```cpp
void DiscardResource(
    ID3D12Resource* pResource,
    const D3D12_DISCARD_REGION* pRegion
    );
```

#### Behavior

Indicates that the contents of a resource don't need to be preserved. <ins><!-- d3d12-review-inline:begin:resource-operations:command-tables:0:modified:discard-hint -->The implementation may ignore this hint.<!-- d3d12-review-inline:end:resource-operations:command-tables:0:modified:discard-hint --></ins> The function may re-initialize resource metadata in some cases.

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2363:modified:offline -->Discard does not request a fill with zero or the optimized clear value. Contents in a discarded region are undefined until written or initialized by an appropriate later operation. See [feedback maps](#feedback-transcoding) for the special case of clearing a placed feedback map by discarding it.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2363:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:DiscardResource-integration:1:authored:migration-ffd418cf241c8e3f-0 -->The selected enhanced access follows the direct/compute and resource flag cases in the operation requirements: render target access/layout for render target resources, writable depth/stencil access/layout for depth/stencil resources, and unordered access for compute discard. [Barrier discard initialization](synchronization.md#enhanced-aliasing) is a separate mechanism with its own layout transition flexibility.<!-- d3d12-review-inline:end:resource-operations:DiscardResource-integration:1:authored:migration-ffd418cf241c8e3f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-recheck-20261218:2367:modified:offline -->Rectangular discard supports buffer resources and 2D texture subresources. A buffer's width is measured in bytes. Its other dimensions retain the [one-dimensional buffer extent](resources.md#buffer-description). Rectangle bounds and the selected subresource interval must be valid. If rectangles are supplied, all selected subresources must have the same dimensions. If the resource also has multiple mip levels, `NumSubresources` must be one. This is a strict usage restriction, including when two array slices would have equal dimensions.<!-- d3d12-review-inline:end:resource-operations:operations-recheck-20261218:2367:modified:offline --></ins>

#### Parameters

[`pResource`](resources.md#resource-storage)

A pointer to the [ID3D12Resource](resources.md#resource-storage) interface for the resource to discard.

[`pRegion`](#d3d12-discard-region)

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2377:modified:offline -->A null `pRegion` selects the whole resource. Otherwise the [discard region](#d3d12-discard-region) selects a contiguous, in-range interval of `NumSubresources` starting at `FirstSubresource`, without integer overflow. A zero `NumSubresources` selects no subresources, subject to the rectangular discard restrictions. With `NumRects == 0`, the method discards the complete selected subresources. A nonzero count requires that many rectangles in `pRects`.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2377:modified:offline --></ins>

#### Return values

None

#### Operation requirements

The semantics of **DiscardResource** change based on the command list type.

For [D3D12_COMMAND_LIST_TYPE_DIRECT](execution.md#command-list-types), the following two rules apply:

- When a resource has the [D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET](resources.md#d3d12-resource-flags) flag, **DiscardResource** must be called when the discarded subresource regions are in the [D3D12_RESOURCE_STATE_RENDER_TARGET](synchronization.md#d3d12-resource-states) resource barrier state.
- <ins><!-- d3d12-review-inline:begin:resource-operations:DiscardResource-remarks:2 -->When a resource has the [D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL](resources.md#d3d12-resource-flags) flag, **DiscardResource** must be called when the discarded subresource regions are in the [D3D12_RESOURCE_STATE_DEPTH_WRITE](synchronization.md#d3d12-resource-states).<!-- d3d12-review-inline:end:resource-operations:DiscardResource-remarks:2 --></ins>

For [D3D12_COMMAND_LIST_TYPE_COMPUTE](execution.md#command-list-types), the following rule applies:
- The resource must have the [D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS](resources.md#d3d12-resource-flags) flag, and **DiscardResource** must be called when the discarded subresource regions are in the [D3D12_RESOURCE_STATE_UNORDERED_ACCESS](synchronization.md#d3d12-resource-states) resource barrier state.

<a id="id3d12videodecodecommandlist-discardresource"></a>

### ID3D12VideoDecodeCommandList::DiscardResource

#### Declaration

```cpp
void DiscardResource(
    ID3D12Resource* pResource,
    const D3D12_DISCARD_REGION* pRegion
);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-behavior:0:modified:source-e62b2435ea49cbc1-0-0 -->Indicates<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-behavior:0:modified:source-e62b2435ea49cbc1-0-0 --></ins> that the current contents of a resource can be discarded.  The current contents of the resource are no longer valid allowing optimizations for subsequent operations such as <ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-behavior:0:modified:source-e62b2435ea49cbc1-0-1 -->[ResourceBarrier](synchronization.md#decode-resource-barrier)<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-behavior:0:modified:source-e62b2435ea49cbc1-0-1 --></ins>.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-rules:0:authored:migration-852d86c0a15c73f0-0 -->This is the same discard hint and undefined content/initialization
contract as [ordinary discard](#discardresource), on the matching video
command list type. The graphics entry's DIRECT/COMPUTE resource flag/state
cases are not additional video state requirements.
[Predication policy](counters-queries-and-predication.md#predication-operation-matrix)
classifies video discard as unpredicated.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-rules:0:authored:migration-852d86c0a15c73f0-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-parameters:0:authored:migration-ff84ac36c9e9697e-0 -->`pResource`

Identifies the resource.

`pRegion`

Optional. Selects the rectangle/subresource range; null selects the whole resource. The [discard region contract](#d3d12-discard-region) defines counted arrays, subresource bounds and buffer/2D rectangular restrictions.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-parameters:0:authored:migration-ff84ac36c9e9697e-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-return:0:authored:migration-d074d604764eb365-0 -->This method does not return a value.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoDecodeCommandList-discard-return:0:authored:migration-d074d604764eb365-0 --></ins>

<a id="id3d12videoprocesscommandlist-discardresource"></a>

### ID3D12VideoProcessCommandList::DiscardResource

#### Declaration

```cpp
void DiscardResource(
    ID3D12Resource* pResource,
    const D3D12_DISCARD_REGION* pRegion
);
```

#### Behavior

Indicates that the current contents of a resource can be discarded.  The current contents of the resource are no longer valid allowing optimizations for subsequent operations such as [ResourceBarrier](synchronization.md#process-resource-barrier).

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoProcessCommandList-discard-rules:0:authored:migration-e513a6b5298cf118-0 -->This is the same discard hint and undefined content/initialization
contract as [ordinary discard](#discardresource), on the matching video
command list type. The graphics entry's DIRECT/COMPUTE resource flag/state
cases are not additional video state requirements.
[Predication policy](counters-queries-and-predication.md#predication-operation-matrix)
classifies video discard as unpredicated.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoProcessCommandList-discard-rules:0:authored:migration-e513a6b5298cf118-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoProcessCommandList-discard-parameters:0:authored:migration-368b672027d3a435-0 -->`pResource`

Identifies the resource.

`pRegion`

Optional. Selects the rectangle/subresource range; null selects the whole resource. The [discard region contract](#d3d12-discard-region) defines counted arrays, subresource bounds and buffer/2D rectangular restrictions.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoProcessCommandList-discard-parameters:0:authored:migration-368b672027d3a435-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoProcessCommandList-discard-return:0:authored:migration-1414369030c08af0-0 -->This method does not return a value.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoProcessCommandList-discard-return:0:authored:migration-1414369030c08af0-0 --></ins>

<a id="id3d12videoencodecommandlist-discardresource"></a>

### ID3D12VideoEncodeCommandList::DiscardResource

#### Declaration

```cpp
void DiscardResource(
    ID3D12Resource* pResource,
    const D3D12_DISCARD_REGION* pRegion
);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-behavior:0:modified:source-e62b2435ea49cbc1-0-0 -->Indicates<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-behavior:0:modified:source-e62b2435ea49cbc1-0-0 --></ins> that the current contents of a resource can be discarded.  The current contents of the resource are no longer valid allowing optimizations for subsequent operations such as <ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-behavior:0:modified:source-e62b2435ea49cbc1-0-1 -->[ResourceBarrier](synchronization.md#encode-resource-barrier)<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-behavior:0:modified:source-e62b2435ea49cbc1-0-1 --></ins>.

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-rules:0:authored:migration-e462dbc79f83724f-0 -->This is the same discard hint and undefined content/initialization
contract as [ordinary discard](#discardresource), on the matching video
command list type. The graphics entry's DIRECT/COMPUTE resource flag/state
cases are not additional video state requirements.
[Predication policy](counters-queries-and-predication.md#predication-operation-matrix)
classifies video discard as unpredicated.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-rules:0:authored:migration-e462dbc79f83724f-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-parameters:0:authored:migration-8347f4c9959336bb-0 -->`pResource`

Identifies the resource.

`pRegion`

Optional. Selects the rectangle/subresource range; null selects the whole resource. The [discard region contract](#d3d12-discard-region) defines counted arrays, subresource bounds and buffer/2D rectangular restrictions.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-parameters:0:authored:migration-8347f4c9959336bb-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-return:0:authored:migration-703a86722adf6226-0 -->This method does not return a value.<!-- d3d12-review-inline:end:resource-operations:ROF-ID3D12VideoEncodeCommandList-discard-return:0:authored:migration-703a86722adf6226-0 --></ins>

<a id="d3d12-discard-region"></a>

### D3D12_DISCARD_REGION

#### Declaration

```cpp
typedef struct D3D12_DISCARD_REGION {
  UINT             NumRects;
  const D3D12_RECT *pRects;
  UINT             FirstSubresource;
  UINT             NumSubresources;
} D3D12_DISCARD_REGION;
```

#### Members

`NumRects`

The number of rectangles in the array that the **pRects** member specifies.

`pRects`

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2534:modified:offline -->An array of `NumRects` [rectangles](rasterization.md#d3d12-rect). If `NumRects` is zero, `pRects` may be null and [DiscardResource](#discardresource) discards the entire selected subresource range. A nonzero count requires the array.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2534:modified:offline --></ins>

`FirstSubresource`

Index of the first subresource in the resource to discard.

`NumSubresources`

The number of subresources in the resource to discard.

#### Remarks

This structure is used by the [ID3D12GraphicsCommandList::DiscardResource](#discardresource) method.

If rectangles are supplied<ins><!-- d3d12-review-inline:begin:resource-operations:type-discard-region:13:modified:source-a4a124e5b9bf8a65-0-0 -->, the resource must be a buffer or have 2D texture subresources, and all specified subresources must have the same dimensions. Buffer width is measured in bytes. For a resource with multiple mip levels, a rectangular discard must select exactly one subresource<!-- d3d12-review-inline:end:resource-operations:type-discard-region:13:modified:source-a4a124e5b9bf8a65-0-0 --></ins>.

<a id="discard-initialization"></a>

### Discard rationale and initialization

On some GPUs with tile based deferred rendering (TBDR) architectures, binding RenderTargets that already have contents in them (from previous rendering) incurs a cost for having to
copy the RenderTarget contents back into tile memory for rendering. If the application knows it is going to cover the entire surface anyway with new data, the copy is not needed.

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2557:modified:offline -->A tile-based renderer can also avoid copying data out of tile memory. If the application resolves a multisampled render target and immediately discards it, the implementation may resolve each tile as it finishes without writing out the multisampled tile data. An immediate discard requires less driver look-ahead than a discard at the next binding.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2557:modified:offline --></ins>

Multi-GPU systems can also benefit from discard semantics, such as in cases where separate frames are rendered on different GPUs, avoiding the need for cross-GPU data copies.

<ins><!-- d3d12-review-inline:begin:resource-operations:discard-initialize:0:authored:migration-90d81504c59681be-0 -->A full-resource/subresource discard can establish the initialization required for reused render target/depth-stencil storage under the [canonical aliasing initialization rules](synchronization.md#legacy-aliasing). It does not establish a particular pixel value. Rectangular discard does not promise initialization of untouched regions.<!-- d3d12-review-inline:end:resource-operations:discard-initialize:0:authored:migration-90d81504c59681be-0 --></ins>

<a id="driver-contract"></a>

## Driver and hardware contract

<a id="driver-copy-types"></a>

### Copy placement and region structures

```cpp
typedef struct D3D12DDIARG_HRESOURCE_PLACEMENT
{
    D3D12DDI_HRESOURCE hResource;
    UINT64             Offset;
} D3D12DDIARG_HRESOURCE_PLACEMENT;
```

```cpp
typedef struct D3D12DDIARG_BUFFER_PLACEMENT
{
    union
    {
        D3D12DDIARG_HRESOURCE_PLACEMENT UMD;
    } BaseAddress;
} D3D12DDIARG_BUFFER_PLACEMENT;
```

```cpp
typedef enum D3D12DDI_RESOURCE_LAYOUT
{
    D3D12DDI_RL_UNDEFINED                           =     0,
    D3D12DDI_RL_PLACED_PHYSICAL_SUBRESOURCE_PITCHED =     1,
    D3D12DDI_RL_PLACED_VIRTUAL_SUBRESOURCE_PITCHED  =     2,

    // D3D11 compatibility:
    D3D12DDI_RL_SELECT_SUBRESOURCE                  =  0x40,
} D3D12DDI_RESOURCE_LAYOUT;
```

```cpp
typedef struct D3D12DDIARG_PLACED_RESOURCE
{
    D3D12DDI_RESOURCE_LAYOUT Layout; // Cannot be D3D12DDI_RL_UNDEFINED.
    CONST VOID*              pLayout;
} D3D12DDIARG_PLACED_RESOURCE;
```

```cpp
typedef struct D3D12DDIARG_PHYSICAL_SUBRESOURCE_PITCHED_LAYOUT
{
    DXGI_FORMAT Format;
    UINT        PhysicalWidth;  // Block dimensions
    UINT        PhysicalHeight; // Block dimensions
    UINT        PhysicalDepth;  // Block dimensions
    UINT        Pitch;
    UINT        SlicePitch;
} D3D12DDIARG_PHYSICAL_SUBRESOURCE_PITCHED_LAYOUT;
```

```cpp
typedef struct D3D12DDIARG_VIRTUAL_SUBRESOURCE_PITCHED_LAYOUT
{
    DXGI_FORMAT Format;
    UINT        VirtualWidth;
    UINT        VirtualHeight;
    UINT        VirtualDepth;
    UINT        PhysicalWidth;  // Block dimensions
    UINT        PhysicalHeight; // Block dimensions
    UINT        PhysicalDepth;  // Block dimensions
    UINT        Pitch;
    UINT        SlicePitch;
} D3D12DDIARG_VIRTUAL_SUBRESOURCE_PITCHED_LAYOUT;
```

```cpp
typedef struct D3D12DDIARG_DISCARD_RESOURCE_0003
{
    UINT NumRects;
    CONST D3D12DDI_RECT *pRects;
    UINT FirstSubresource;
    UINT NumSubresources;
} D3D12DDIARG_DISCARD_RESOURCE_0003;
```

<ins><!-- d3d12-review-inline:begin:resource-operations:TILED-forward-ddi-type-D3D12DDI_TILED_RESOURCE_COORDINATE:0:authored:migration-18f31e490c13d354-0 -->See [tiled resource driver types](resources.md#tiled-driver-types).<!-- d3d12-review-inline:end:resource-operations:TILED-forward-ddi-type-D3D12DDI_TILED_RESOURCE_COORDINATE:0:authored:migration-18f31e490c13d354-0 --></ins>

```cpp
typedef enum D3D12DDI_TILE_COPY_FLAGS
{
    D3D12DDI_TILE_COPY_FLAG_NONE = 0x0, // Constant for no flags
    D3D12DDI_TILE_COPY_FLAG_NO_HAZARD = 0x1,
    D3D12DDI_TILE_COPY_FLAG_LINEAR_BUFFER_TO_SWIZZLED_TILED_RESOURCE = 0x2,
    D3D12DDI_TILE_COPY_FLAG_SWIZZLED_TILED_RESOURCE_TO_LINEAR_BUFFER = 0x4,
} D3D12DDI_TILE_COPY_FLAGS;
```

<ins><!-- d3d12-review-inline:begin:resource-operations:ddi-layout-members:0:authored:migration-0847063399bc3de9-0 -->`D3D12DDIARG_PLACED_RESOURCE.Layout` selects the representation addressed by `pLayout` and must not be `D3D12DDI_RL_UNDEFINED`.<!-- d3d12-review-inline:end:resource-operations:ddi-layout-members:0:authored:migration-0847063399bc3de9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:2664:modified:offline -->For `D3D12DDI_RL_SELECT_SUBRESOURCE`, placement `Offset` is a subresource index. For pitched buffer layouts it is a byte offset. The physical pitched description supplies block dimensions and row and slice pitches. The virtual pitched form also supplies logical dimensions. For buffer copies, `Dst` and `Src` pair driver buffer handles with byte offsets, and `SrcBytes` gives the byte count.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:2664:modified:offline --></ins>

<a id="driver-callbacks"></a>

### Ordinary operation DDIs

#### PFND3D12DDI_COPYBUFFERREGION_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_COPYBUFFERREGION_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDIARG_BUFFER_PLACEMENT Dst,
    D3D12DDIARG_BUFFER_PLACEMENT Src,
    UINT64 SrcBytes );
```

#### PFND3D12DDI_COPYTEXTUREREGION_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_COPYTEXTUREREGION_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    CONST D3D12DDIARG_BUFFER_PLACEMENT* pDst, D3D12DDIARG_PLACED_RESOURCE DstLayout, UINT DstX, UINT DstY, UINT DstZ,
    CONST D3D12DDIARG_BUFFER_PLACEMENT* pSrc, D3D12DDIARG_PLACED_RESOURCE SrcLayout, CONST D3D12DDI_BOX* pSrcBox );
```

#### PFND3D12DDI_RESOURCECOPY

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RESOURCECOPY )(
    D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HRESOURCE DstResource, D3D12DDI_HRESOURCE SrcResource );
```

#### PFND3D12DDI_COPYTILES

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_COPYTILES )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HRESOURCE hResource,
    const D3D12DDI_TILED_RESOURCE_COORDINATE* pRegionStartCoord,
    const D3D12DDI_TILE_REGION_SIZE* pRegionSize,
    D3D12DDI_HRESOURCE hBuffer, // buffer
    UINT64 BufferStartOffsetInBytes,
    D3D12DDI_TILE_COPY_FLAGS Flags );
```

#### PFND3D12DDI_CLEAR_RENDER_TARGET_VIEW_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_RENDER_TARGET_VIEW_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    CONST FLOAT Values[4],
    UINT NumRects,
    CONST D3D12DDI_RECT* pRects );
```

#### PFND3D12DDI_CLEAR_DEPTH_STENCIL_VIEW_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_DEPTH_STENCIL_VIEW_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    UINT ClearFlags, FLOAT Depth, UINT8 Stencil,
    UINT NumRects,
    CONST D3D12DDI_RECT* pRects );
```

#### PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_UINT_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_UINT_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_GPU_DESCRIPTOR_HANDLE ViewGPUHandleInCurrentHeap,
    D3D12DDI_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    D3D12DDI_HRESOURCE hDrvResource,
    CONST UINT Values[4],
    UINT NumRects,
    CONST D3D12DDI_RECT* pRects );
```

#### PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_FLOAT_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_FLOAT_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_GPU_DESCRIPTOR_HANDLE ViewGPUHandleInCurrentHeap,
    D3D12DDI_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    D3D12DDI_HRESOURCE hDrvResource,
    CONST FLOAT Values[4],
    UINT NumRects,
    CONST D3D12DDI_RECT* pRects );
```

#### PFND3D12DDI_RESOURCERESOLVESUBRESOURCE

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RESOURCERESOLVESUBRESOURCE )(
    D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HRESOURCE DstResource, UINT DstSubresource, D3D12DDI_HRESOURCE SrcResource, UINT SrcSubresource, DXGI_FORMAT Format );
```

#### PFND3D12DDI_RESOURCERESOLVESUBRESOURCEREGION_0027

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RESOURCERESOLVESUBRESOURCEREGION_0027 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HRESOURCE DstResource,
    UINT DstSubresource,
    UINT DstX,
    UINT DstY,
    D3D12DDI_HRESOURCE SrcResource,
    UINT SrcSubresource,
    D3D12DDI_RECT* pSrcRect,
    DXGI_FORMAT Format,
    D3D12DDI_RESOLVE_MODE ResolveMode
);
```

#### PFND3D12DDI_DISCARD_RESOURCE_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DISCARD_RESOURCE_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HRESOURCE hDrvResource,
    CONST D3D12DDIARG_DISCARD_RESOURCE_0003* pRegion );
```

<a id="ddi-writebufferimmediate"></a>

#### PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032

```cpp
typedef struct D3D12DDI_WRITEBUFFERIMMEDIATE_PARAMETER_0032
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS                            Dst;
    UINT32                                                  Value;
} D3D12DDI_WRITEBUFFERIMMEDIATE_PARAMETER_0032;

typedef enum D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_0032
{
    D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_DEFAULT               = 0x0,
    D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_MARKER_IN             = 0x1,
    D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_MARKER_OUT            = 0x2,
} D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_0032;

typedef VOID ( APIENTRY* PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    UINT Count,
    _In_reads_(Count) CONST D3D12DDI_WRITEBUFFERIMMEDIATE_PARAMETER_0032 *pParams,
    _In_reads_opt_(Count) CONST D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_0032 *pModes
    );
```

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-write-driver-roles:0:authored:migration-131cc67af9261b13-0 -->The API `Dest` field is named `Dst` in the driver write record.<!-- d3d12-review-inline:end:resource-operations:ROF-write-driver-roles:0:authored:migration-131cc67af9261b13-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:3134:modified:offline -->The driver consumes the parameter and mode arrays during recording.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:3134:modified:offline --></ins>

##### Parameters

<ins><!-- d3d12-review-inline:begin:resource-operations:ddi-parameters-PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032:0:authored:reference-completion -->`hCommandList`

Driver command list for the operation.

`Count`

Number of entries in `pParams`.

`pParams`

[in] Array of `Count` immediate address/value writes.

`pModes`

[in, optional] Write modes corresponding to the `Count` entries in `pParams`.<!-- d3d12-review-inline:end:resource-operations:ddi-parameters-PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032:0:authored:reference-completion --></ins>

<a id="driver-api-associations"></a>

### API associations and recording responsibilities

<!-- d3d12-review-alert:begin:resource-operations:operations-editorial-20261218:3160:authored:offline -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Table | Slot | Signature | API operation |
> |---|---|---|---|
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnCopyBufferRegion` | `PFND3D12DDI_COPYBUFFERREGION_0003` | [CopyBufferRegion](#copybufferregion) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnAtomicCopyBufferRegion` | `PFND3D12DDI_COPYBUFFERREGION_0003` | [AtomicCopyBufferUINT](#id3d12graphicscommandlist1-atomiccopybufferuint), [AtomicCopyBufferUINT64](#id3d12graphicscommandlist1-atomiccopybufferuint64) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnCopyTextureRegion` | `PFND3D12DDI_COPYTEXTUREREGION_0003` | [CopyTextureRegion](#copytextureregion) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnResourceCopy` | `PFND3D12DDI_RESOURCECOPY` | [CopyResource](#copyresource) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnCopyTiles` | `PFND3D12DDI_COPYTILES` | [CopyTiles](#copytiles) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnClearRenderTargetView` | `PFND3D12DDI_CLEAR_RENDER_TARGET_VIEW_0003` | [ClearRenderTargetView](#clearrendertargetview) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnClearDepthStencilView` | `PFND3D12DDI_CLEAR_DEPTH_STENCIL_VIEW_0003` | [ClearDepthStencilView](#cleardepthstencilview) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnClearUnorderedAccessViewUint` | `PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_UINT_0003` | [ClearUnorderedAccessViewUint](#clearunorderedaccessviewuint) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnClearUnorderedAccessViewFloat` | `PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_FLOAT_0003` | [ClearUnorderedAccessViewFloat](#clearunorderedaccessviewfloat) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnResourceResolveSubresource` | `PFND3D12DDI_RESOURCERESOLVESUBRESOURCE` | [ResolveSubresource](#resolvesubresource) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnResourceResolveSubresourceRegion` | `PFND3D12DDI_RESOURCERESOLVESUBRESOURCEREGION_0027` | [ResolveSubresourceRegion](#resolvesubresourceregion) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnDiscardResource` | `PFND3D12DDI_DISCARD_RESOURCE_0003` | [DiscardResource](#discardresource) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_DECODE_0094` | `pfnDiscardResource` | `PFND3D12DDI_DISCARD_RESOURCE_0003` | [decode DiscardResource](#id3d12videodecodecommandlist-discardresource) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_PROCESS_0106` | `pfnDiscardResource` | `PFND3D12DDI_DISCARD_RESOURCE_0003` | [process DiscardResource](#id3d12videoprocesscommandlist-discardresource) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_ENCODE_0103` | `pfnDiscardResource` | `PFND3D12DDI_DISCARD_RESOURCE_0003` | [encode DiscardResource](#id3d12videoencodecommandlist-discardresource) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` | `pfnWriteBufferImmediate` | `PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032` | [WriteBufferImmediate](#id3d12graphicscommandlist2-writebufferimmediate) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_DECODE_0094` | `pfnWriteBufferImmediate` | `PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032` | [decode WriteBufferImmediate](#id3d12videodecodecommandlist-writebufferimmediate) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_PROCESS_0106` | `pfnWriteBufferImmediate` | `PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032` | [process WriteBufferImmediate](#id3d12videoprocesscommandlist-writebufferimmediate) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_ENCODE_0103` | `pfnWriteBufferImmediate` | `PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032` | [encode WriteBufferImmediate](#id3d12videoencodecommandlist-writebufferimmediate) |

<!-- d3d12-review-alert:end:resource-operations:operations-editorial-20261218:3160:authored:offline -->

<ins><!-- d3d12-review-inline:begin:resource-operations:ROF-driver-roles:1:authored:migration-0d6a419f864f0b31-0 -->CPU layouts, boxes, rectangles and value arrays are borrowed for the DDI call. The driver copies any recording inputs it needs before returning.<!-- d3d12-review-inline:end:resource-operations:ROF-driver-roles:1:authored:migration-0d6a419f864f0b31-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:3184:modified:offline -->The runtime [normalizes the RTV and DSV clear values](#clear-regions) before passing them to the driver. For UAV clears, the runtime passes both driver descriptor handles and the driver resource handle.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:3184:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:hardware-responsibilities:0:authored:migration-fcaa14ece78d4b2a-0 -->The driver must not perform significant CPU work proportional to the size of the copied data.<!-- d3d12-review-inline:end:resource-operations:hardware-responsibilities:0:authored:migration-fcaa14ece78d4b2a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:N-specialized-as-copy-owner:0:authored:migration-153831cce5b00e13-0 -->Opaque acceleration structure cloning, compaction, serialization and deserialization use [CopyRaytracingAccelerationStructure](acceleration-structures.md#copyraytracingaccelerationstructure), not the ordinary copy operation definitions in this chapter.<!-- d3d12-review-inline:end:resource-operations:N-specialized-as-copy-owner:0:authored:migration-153831cce5b00e13-0 --></ins>

### Unrestricted copy alignment driver availability

<a id="driver-availability"></a>

Driver support for unrestricted copy alignments is reported via `UnrestrictedBufferTextureCopyPitchSupported` in `D3D12DDI_OPTIONS_DATA_0091` when `GetCaps` is called with `D3D12DDICAPS_TYPE_OPTIONS_0091`. This query is available starting with DDI version 0091.

### Cross-dimension copy driver availability

<a id="driver-availability-1"></a>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:3200:modified:offline -->Drivers that report DDI version 0091 or greater must support copies between textures of different dimensions.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:3200:modified:offline --></ins>

<a id="atomic-copy-driver"></a>
<a id="current-driver-atomic-copy-association"></a>

### Driver atomic copy association

<ins><!-- d3d12-review-inline:begin:resource-operations:AC-driver:0:authored:migration-35040a16ff7060aa-0 -->`pfnAtomicCopyBufferRegion` shares `PFND3D12DDI_COPYBUFFERREGION_0003` with ordinary buffer copy. The runtime passes resource-relative placements and `SrcBytes` of 4 or 8. Dependency information is supplied through barriers, not additional copy arguments.<!-- d3d12-review-inline:end:resource-operations:AC-driver:0:authored:migration-35040a16ff7060aa-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:operations-editorial-20261218:3209:modified:offline -->On the enhanced barrier path, the runtime issues a [ranged acquire barrier](synchronization.md#enhanced-driver) for each dependency. It then acquires the primary source range with `D3D12DDI_RANGED_BARRIER_FLAG_ATOMIC_COPY_0094`, invokes the atomic copy slot and releases the primary destination range with the same flag. Each primary range uses subresource 0 and the half-open interval `[offset, offset + copied width)`. Dependency ranges retain their selected resource, subresource and bounds.<!-- d3d12-review-inline:end:resource-operations:operations-editorial-20261218:3209:modified:offline --></ins>

<ins><!-- d3d12-review-inline:begin:resource-operations:AC-driver:2:authored:migration-4d2331a654d64a86-0 -->The atomic copy path also supports legacy barriers.<!-- d3d12-review-inline:end:resource-operations:AC-driver:2:authored:migration-4d2331a654d64a86-0 --></ins>
