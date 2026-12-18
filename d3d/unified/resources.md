# Resources and memory

<ins><!-- d3d12-review-inline:begin:resources:introduction:0:authored:model -->A resource is a buffer or texture. A heap supplies storage for resource data. The [storage model](#storage-models) determines how the two are associated: a committed resource has an implicit heap, a placed resource occupies a range of a heap, and a reserved resource can have individual tiles mapped to heap storage.<!-- d3d12-review-inline:end:resources:introduction:0:authored:model --></ins>

<a id="resource-storage"></a>

## Resource identity and storage

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:9:modified:prose -->A resource occupies a range of GPU virtual addresses (VA) through which the GPU accesses physical memory.<!-- d3d12-review-inline:end:resources:editor-20261218:9:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:11:modified:prose -->The driver interface separates virtual address management for resources from physical memory management for heaps. The API can combine both operations, as it does for [committed resources](#committed-resources).<!-- d3d12-review-inline:end:resources:editor-20261218:11:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:13:modified:prose -->Within its [memory budget](#residency), an application can control how much physical memory it allocates and how it maps resource virtual addresses to that memory. The application cannot reference physical addresses (PA) directly.<!-- d3d12-review-inline:end:resources:editor-20261218:13:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:15:modified:prose -->Resource heaps are distinct from descriptor heaps and query heaps.<!-- d3d12-review-inline:end:resources:editor-20261218:15:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:17:modified:prose -->For resources that use the same physical memory, the driver can reuse a GPU virtual address range or map a separate range for each resource.<!-- d3d12-review-inline:end:resources:editor-20261218:17:modified:prose --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:36:modified:prose -->A buffer occupies a contiguous range of GPU virtual addresses. Buffer allocation can exhaust GPU virtual address space, the [memory residency budget](#residency), or system memory. See [IDXGIAdapter3::QueryVideoMemoryInfo](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi1_4/nf-dxgi1_4-idxgiadapter3-queryvideomemoryinfo).<!-- d3d12-review-inline:end:resources:editor-20261218:36:modified:prose --></ins>

### Texture1D

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:40:modified:prose -->A Texture1D is an array of 1D textures with the same format and dimensions, including mip levels. The runtime creates the entire array atomically. The physical backing for the resource need not be contiguous.<!-- d3d12-review-inline:end:resources:editor-20261218:40:modified:prose --></ins>

### Texture2D

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:47:modified:prose -->A Texture2D is an array of 2D textures with the same format and dimensions, including mip levels. The runtime creates the entire array atomically. The physical backing for the resource need not be contiguous.<!-- d3d12-review-inline:end:resources:editor-20261218:47:modified:prose --></ins>

### Texture3D

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:54:modified:prose -->A Texture3D, also called a volume texture, is a 3D grid that supports mipmaps. The runtime creates the entire resource atomically. The physical backing for the resource need not be contiguous.<!-- d3d12-review-inline:end:resources:editor-20261218:54:modified:prose --></ins>

<a id="subresources"></a>

## Subresources

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:62:modified:prose -->A buffer has one subresource, with index 0. A texture subresource is identified by mip, array and plane indices.<!-- d3d12-review-inline:end:resources:editor-20261218:62:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:R-subresource-3d:0:authored:migration-8c6577495d1b6e72-0 -->A 3D texture mip level contains all depth slices of that mip. The depth slices are not array slices and do not have separate subresource indices.<!-- d3d12-review-inline:end:resources:R-subresource-3d:0:authored:migration-8c6577495d1b6e72-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:R-mip-dimensions:0:authored:migration-a01158f2f908310f-0 -->Mip level 0 is the most detailed level. Each subsequent level halves each spatial dimension, rounding down, with a minimum of one texel in each dimension. Array element counts do not shrink with mip level. The resource can contain fewer levels than the full chain.<!-- d3d12-review-inline:end:resources:R-mip-dimensions:0:authored:migration-a01158f2f908310f-0 --></ins>

### Mip slices

A mip slice includes one mipmap level for every texture in an array, as shown in the following image.

![subresource mip slices](https://learn.microsoft.com/en-us/windows/win32/direct3d12/images/subresource-mip-slice.png)

### Array slices

Given an array of textures, each texture with mipmaps, an array slice includes one texture and all of its mip levels, as shown in the following image.

![subresource array slices](https://learn.microsoft.com/en-us/windows/win32/direct3d12/images/subresource-array-slices.png)

### Plane slices

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:82:modified:prose -->A format plane can represent one component or several components. For example, a planar RGB format could store red, green and blue in separate planes. More common examples include subsampled YCbCr and depth-stencil formats. Depth and stencil can occupy separate planes.<!-- d3d12-review-inline:end:resources:editor-20261218:82:modified:prose --></ins>

### Subresource indexing

```cpp
UINT D3D12CalcSubresource(
    UINT MipSlice, UINT ArraySlice, UINT PlaneSlice, UINT MipLevels, UINT ArraySize
    )
{ return MipSlice + ArraySlice * MipLevels + PlaneSlice * MipLevels * ArraySize; }
```

<ins><!-- d3d12-review-inline:begin:resources:R-indexing-definition:0:authored:migration-7c4952f9a98dc75a-0 -->`MipSlice`, `ArraySlice`, and `PlaneSlice` are zero-based indices. `MipLevels` and `ArraySize` are the resource's mip level and array element counts. `ArraySize` is 1 for a 3D texture. Mip indices vary fastest, followed by array indices and then plane indices. This is a logical indexing order, not a portable byte offset formula for opaque texture storage.<!-- d3d12-review-inline:end:resources:R-indexing-definition:0:authored:migration-7c4952f9a98dc75a-0 --></ins>

<a id="storage-models"></a>

## Storage models

<a id="committed-resources"></a>

### Committed resources

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:103:modified:prose -->Creating a committed resource allocates a GPU virtual address range and an implicit heap large enough for the entire resource. The runtime maps the range to the physical memory in that heap.<!-- d3d12-review-inline:end:resources:editor-20261218:103:modified:prose --></ins>

<a id="placed-resources"></a>

### Placed resources

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:109:modified:prose -->An application can place multiple resources in a heap it creates separately. The resources can overlap, and the application need not use reserved resources or tile mappings.<!-- d3d12-review-inline:end:resources:editor-20261218:109:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:R-placement-links:0:authored:migration-8bd8b3f8a3c88069-0 -->Overlapping placement does not synchronize accesses or initialize texture metadata. See [aliasing and metadata initialization](synchronization.md#enhanced-aliasing) and [`CreatePlacedResource`](resources.md#create-placed-resource).<!-- d3d12-review-inline:end:resources:R-placement-links:0:authored:migration-8bd8b3f8a3c88069-0 --></ins>

<a id="reserved-resources"></a>

### Reserved resources

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:117:modified:prose -->A reserved resource starts with a GPU virtual address range and no heap mappings. The application can map individual 64 KiB tiles to heaps with [`UpdateTileMappings`](#update-tile-mappings).<!-- d3d12-review-inline:end:resources:editor-20261218:117:modified:prose --></ins>

<a id="resource-heap-allocation"></a>

### Resource and heap allocation

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:123:modified:prose -->[CreateCommittedResource](#create-committed-resource) allocates an implicit heap. [CreateHeap](#create-heap) allocates backing storage without creating a resource. To use that storage for rendering, the application binds a resource placed in the heap or a reserved resource with tiles mapped to the heap.<!-- d3d12-review-inline:end:resources:editor-20261218:123:modified:prose --></ins>

| Method | Creates resource | Creates heap |
| --- | --- | --- |
| `CreateHeap` | No | Yes |
| `CreatePlacedResource` | Yes | No |
| `CreateReservedResource` | Yes | No |
| `CreateCommittedResource` | Yes | Yes |

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:136:modified:prose -->A heap can contain multiple placed resources, but each placed resource occupies a range in just one heap. A reserved resource can be created without a heap and starts unmapped.<!-- d3d12-review-inline:end:resources:editor-20261218:136:modified:prose --></ins>

A reserved resource describes a region of VA — for example, a texture mip chain — while heaps describe regions of PA. Multiple heaps can back different regions of the same reserved resource, and any region of the reserved resource may be unmapped (i.e. not backed by any heap) at any given time. This many-to-many relationship between resources (VA) and heaps (PA) is the basis for fine-grained, runtime memory management.

<a id="resource-heap-ownership"></a>

### Ownership, destruction and reuse

<ins><!-- d3d12-review-inline:begin:execution:P26:0 -->Before freeing any resource, such as a texture, applications must
make sure the GPU has [completed referencing it](execution.md#lifetime).<!-- d3d12-review-inline:end:execution:P26:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:150:modified:prose -->Destroying a placed resource releases its reference to the heap. If the application retains the heap, it can reuse the storage for another resource.<!-- d3d12-review-inline:end:resources:editor-20261218:150:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:154:modified:prose -->Some hardware stores compression metadata to accelerate operations such as clears. The extra space depends on the hardware and the optimization.<!-- d3d12-review-inline:end:resources:editor-20261218:154:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:156:modified:prose -->For committed and placed resources, the required metadata size is known at creation. The implicit heap includes that space for a committed resource. For a placed resource, the application can query the [allocation size](#get-resource-allocation-info), including metadata, before choosing a placement.<!-- d3d12-review-inline:end:resources:editor-20261218:156:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:158:modified:prose -->A driver may allocate metadata for a reserved resource separately because no heap backs it at creation. The application can compare [memory usage](#residency) before and after creation to estimate the cost.<!-- d3d12-review-inline:end:resources:editor-20261218:158:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-va-overhead:0 -->Creating a new heap (even if it does not contain a resource) can allocate VA. For example, creating a reserved resource of 32MiB and a heap of 32MiB can consume 64MiB of virtual address space.<!-- d3d12-review-inline:end:resources:RH-va-overhead:0 --></ins>

<a id="resource-binding-declarations"></a>

### Resource creation and pipeline bindings

<ins><!-- d3d12-review-inline:begin:resources:RH-buffer-bindings:0 -->Buffer creation does not declare vertex buffer, index buffer, stream output, constant buffer or indirect argument usage. Buffers can be used by the GPU for all these purposes without declaration.<!-- d3d12-review-inline:end:resources:RH-buffer-bindings:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-raw-structured-bindings:0 -->Buffer creation does not declare raw or structured buffer usage. Buffers can be used as raw buffer SRVs without such up-front declaration. The structured buffer stride and the flags related to these features are specified by the view descriptor.<!-- d3d12-review-inline:end:resources:RH-raw-structured-bindings:0 --></ins>

<a id="tiled-resources"></a>

## Reserved resource tile organization

<ins><!-- d3d12-review-inline:begin:resources:TILED-scope:0:authored:migration-4db0dec6ec45e1f7-0 -->Reserved resources separate a resource's virtual address range from its physical backing. Tile mappings select 64-KB pages in heaps. They do not copy resource contents. A resource can simultaneously map tiles from multiple heaps. Changing the heap used for one mapping does not clear unrelated mappings.<!-- d3d12-review-inline:end:resources:TILED-scope:0:authored:migration-4db0dec6ec45e1f7-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-scope:1:authored:migration-18cffef8f8210d64-0 -->Heap memory must be [resident](#residency) when the GPU accesses it. Mapping a page is not a residency operation or a texture metadata initialization.<!-- d3d12-review-inline:end:resources:TILED-scope:1:authored:migration-18cffef8f8210d64-0 --></ins>

<a id="tiled-sparse-storage"></a>

### Virtual reservation and sparse mapping storage

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:182:modified:prose -->A tile mapping identifies the physical location of a logical tile, or `NULL` for an unmapped tile. Applications can change mappings independently and need not back the entire resource at once. Tile mapping is distinct from mapping a resource for CPU access. Reserved resources cannot be mapped with [`ID3D12Resource::Map`](#resource-map).<!-- d3d12-review-inline:end:resources:editor-20261218:182:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:190:modified:prose -->Storage for the reserved resource itself, excluding heap memory, should be roughly proportional to the number of mapped tiles. For example, hardware can use a multilevel page table to keep page table storage proportional to the mapped area.<!-- d3d12-review-inline:end:resources:editor-20261218:190:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:194:modified:prose -->Assume a fully populated page table with 64-bit entries. At 128 bits per pixel, a 64 KiB tile holds 4,096 pixels. A 16,384 × 16,384 texture array with 2,048 slices needs about 1 GiB of page table storage for its most detailed mip level alone. A full mip chain adds about a third, for about 1.3 GiB of page table storage addressing about 10.6 TiB of data.<!-- d3d12-review-inline:end:resources:editor-20261218:194:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:204:modified:prose -->A single 16,384 × 16,384 texture with 32 bits per pixel and a full mip chain needs about 171 KiB of page table storage with the same 64-bit entries.<!-- d3d12-review-inline:end:resources:editor-20261218:204:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:207:modified:prose -->BC7 stores 128 bits per 4 × 4 block, or one byte per pixel. A 16,384 × 16,384 BC7 texture array with 2,048 slices and a full mip chain needs about 85.3 MiB of page table storage for approximately 733 billion texels (683 GiB).<!-- d3d12-review-inline:end:resources:editor-20261218:207:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:210:modified:prose -->The application can reduce physical storage by mapping multiple regions to the same heap tile. For example, large black regions of an image can reuse one black tile. See [shared tiles and compatible data inheritance](#tiled-data-compatibility).<!-- d3d12-review-inline:end:resources:editor-20261218:210:modified:prose --></ins>

The initial contents of the page table are NULL for all entries. Applications also can't pass initial
data for the memory contents of the surface since it starts off with no memory backing.

<ins><!-- d3d12-review-inline:begin:resources:TILED-storage-example-scope:0:authored:migration-d40d510aa6f1f7c4-0 -->Heaps are not resizable. Additional heaps and mapping changes provide independently allocated backing.<!-- d3d12-review-inline:end:resources:TILED-storage-example-scope:0:authored:migration-d40d510aa6f1f7c4-0 --></ins>

<a id="standard-tile-shapes"></a>

### Standard tile shapes

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.8:0 -->When a Tiled Resource is created, the dimensions, format element size and number of mipmaps and/or array slices (if applicable) determine
the number of tiles that would be required to back the entire surface area. For `64KB_UNDEFINED_SWIZZLE`, the pixel/byte layout within tiles is implementation-chosen. The number of pixels that fit in a tile, depending on the format element size, is fixed and identical whether using standard swizzle or not.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.8:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.8:1 -->This means that the number of tiles that will be used by a given surface size and format element width is well defined/predictable based on the following tables.
For Resources that contain mipmaps, or cases where surface dimensions don't fill a tile, however, there are some constraints, discussed in [mipmap packing](#tiled-mipmap-packing).<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.8:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.8:2 -->See [shared tiles and compatible data inheritance](#tiled-data-compatibility).<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.8:2 --></ins>

The layout of data within a tile does not depend on where the tile is mapped in a resource overall. So, for example, a tile can be reused in different locations of a surface at once with consistent behavior in all locations.

#### Texture2D and texture arrays

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.8.2:0 -->Texture2D tile shapes, not counting [packed tail mips](#tiled-mipmap-packing), are:<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.8.2:0 --></ins>

| **Bits/Pixel (1 sample/pixel)** | **Tile Dimensions (Pixels, WxH)** |
| --- | --- |
| 8 | 256x256 |
| 16 | 256x128 |
| 32 | 128x128 |
| 64 | 128x64 |
| 128 | 64x64 |
| BC1,4 | 512x256 |
| BC2,3,5,6,7 | 256x256 |

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.8.2:2 -->Other format bit counts not supported with Tiled Resources: 96bpp formats, video formats, R1_UNORM, R8G8_B8G8_UNORM, G8R8_G8B8_UNORM.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.8.2:2 --></ins>

| **Multisample Count** | **Divide Tile Dimensions Above by (WxH)** |
| --- | --- |
| 1 | 1x1 |
| 2 | 2x1 |
| 4 | 2x2 |
| 8 | 4x2 |
| 16 | 4x4 |

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.8.2:4 -->The supported sample counts and quality levels are reported by the tiled resource multisample query. The table specifies the shape scaling for each listed sample count; it does not assert support for that count.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.8.2:4 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.8.2:5 -->Tiled Resources with sample counts larger than 1 cannot use 128bpp formats.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.8.2:5 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.8.3:1 -->Other format bit counts not supported with Tiled Resources: 96bpp formats, video formats, R1_UNORM, R8G8_B8G8_UNORM, G8R8_G8B8_UNORM.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.8.3:1 --></ins>

<a id="tiled-volume-examples"></a>

#### Three-dimensional traversal examples

In the diagrams below, dark gray represents NULL tiles.

##### Texture 3D tiled resource default mapping (most-detailed mip)

<ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:3 -->![default mapping of a tiled 3-dimensional resource](images/tiled-vtr-tex3d-default-1.png)<!-- d3d12-review-inline:end:resources:TILED-volume-examples:3 --></ins>

##### Texture 3D tiled resource default mapping (second-most-detailed mip)

<ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:5 -->![shows the second-most-detailed mip](images/tiled-vtr-tex3d-default-2.png)<!-- d3d12-review-inline:end:resources:TILED-volume-examples:5 --></ins>

##### Texture 3D tiled resource (most-detailed mip)

<ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:7:modified:opus-selects-tiles -->The following code selects tiles in the most-detailed mip of a 3D tiled resource.<!-- d3d12-review-inline:end:resources:TILED-volume-examples:7:modified:opus-selects-tiles --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:9 -->![most-detailed mip for a three dimensional texture](images/tiled-vtr-tex3d-default-1b.png)<!-- d3d12-review-inline:end:resources:TILED-volume-examples:9 --></ins>

##### Texture 3D tiled resource (second-most-detailed mip)

<ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:11:modified:opus-selects-tiles -->The following code selects tiles in the second-most-detailed mip of a 3D tiled resource.<!-- d3d12-review-inline:end:resources:TILED-volume-examples:11:modified:opus-selects-tiles --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:13 -->![second-most-detailed mip for a three-dimensional texture](images/tiled-vtr-tex3d-default-2b.png)<!-- d3d12-review-inline:end:resources:TILED-volume-examples:13 --></ins>

##### Texture 3D tiled resource (offset box)

The following code <ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:15:modified:source-cd00653a62c5c2c5-0-0 -->selects a 3-by-3-by-3 box of tiles<!-- d3d12-review-inline:end:resources:TILED-volume-examples:15:modified:source-cd00653a62c5c2c5-0-0 --></ins>.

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

<ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:17 -->![a three-by-three-by-three tile box](images/tiled-vtr-tex3d-single.png)<!-- d3d12-review-inline:end:resources:TILED-volume-examples:17 --></ins>

##### Texture 3D tiled resource (uniform box)

<ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:19 -->The following code selects a uniform box of tiles.<!-- d3d12-review-inline:end:resources:TILED-volume-examples:19 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:TILED-volume-examples:21 -->![a uniform box](images/tiled-vtr-tex3d-uniform.png)<!-- d3d12-review-inline:end:resources:TILED-volume-examples:21 --></ins>

#### Buffers

A Buffer Resource is trivially divided into 64KB tiles, with some empty space in the last tile if the size is not a multiple of 64KB.

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.8.4:1:modified:opus-stride-unconstrained -->Tiling places no constraint on Structured Buffer stride. However,<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.8.4:1:modified:opus-stride-unconstrained --></ins> possible performance optimizations in hardware
for using Structured Buffers may be sacrificed by making them Tiled in the first place.

Typed buffer views on a tiled resource don't support 96bpp formats, video formats, R1_UNORM, R8G8_B8G8_UNORM, G8R8_G8B8_UNORM.

<a id="tiled-mipmap-packing"></a>

### Standard mips and packed mip tails

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:380:modified:prose -->The [tiled resource tier](#tiled-tiers) determines which mip levels must use standard tile shapes. An implementation can pack other levels together in an opaque mip tail.<!-- d3d12-review-inline:end:resources:editor-20261218:380:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:384:modified:prose -->[`GetResourceTiling`](#get-resource-tiling) reports one packed mip count and one packed tile count that apply to each array slice. Each packed tile is 64 KiB and can be mapped to a separate heap location. The layout of pixels and mip levels across these tiles is implementation-specific. Applications must map all the packed tiles of a slice or none of them. Access with a partial mapping is undefined.<!-- d3d12-review-inline:end:resources:editor-20261218:384:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:393:modified:prose -->[`CopyTiles`](resource-operations.md#copytiles) cannot access packed mips. Applications can use ordinary copy and rendering operations to populate packed mips and ordinary copy operations to read them.<!-- d3d12-review-inline:end:resources:editor-20261218:393:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:396:modified:prose -->For nonpacked mips, [`CopyTiles`](resource-operations.md#copytiles) defines an implementation-independent layout for upload buffers. The implementation can account for differences in GPU tile layout during the copy.<!-- d3d12-review-inline:end:resources:editor-20261218:396:modified:prose --></ins>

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

##### Members

`X`

The x-coordinate of the tiled resource.

`Y`

The y-coordinate of the tiled resource.

`Z`

The z-coordinate of the tiled resource.

`Subresource`

The index of the subresource for the tiled resource.

<ins><!-- d3d12-review-inline:begin:resources:IF02-packed-coordinate:0:modified:packed-region -->A subresource value identifying any packed mipmap refers to the packed-mip region of that array slice.<!-- d3d12-review-inline:end:resources:IF02-packed-coordinate:0:modified:packed-region --></ins> Additionally, the X coordinate is used to indicate a tile within the packed mip region, rather than a logical region of a single subresource. The Y and Z coordinates must be zero.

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

##### Members

`NumTiles`

The number of tiles in the tiled region.

`UseBox`

Specifies whether the runtime uses the **Width**, **Height**, and **Depth** members to define the region.

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:469:modified:prose -->If `UseBox` is `TRUE`, the runtime uses `Width`, `Height` and `Depth` to define the box. The [box traversal and size requirements](#tile-box-requirements) apply.<!-- d3d12-review-inline:end:resources:editor-20261218:469:modified:prose --></ins>

If **FALSE**, the runtime ignores the **Width**, **Height**, and **Depth** members and uses the **NumTiles** member to traverse tiles in the resource linearly across x, then y, then z (as applicable) and then spills over mipmaps/arrays in subresource order. For example, use this technique to map an entire resource at once.

Regardless of whether you specify **TRUE** or **FALSE** for **UseBox**, you use a [D3D12_TILED_RESOURCE_COORDINATE](#d3d12-tiled-resource-coordinate) structure to specify the starting location for the region within the resource as a separate parameter outside of this structure by using x, y, and z coordinates.

When the region includes mipmaps that are packed with nonstandard tiling, **UseBox** must be **FALSE** because tile dimensions are not standard and the app only knows a count of how many tiles are consumed by the packed area, which is per array slice. The corresponding (separate) starting location parameter uses x to offset into the flat range of tiles in this case, and y and z coordinates must each be 0.

`Width`

The width of the tiled region, in tiles. Used for buffer and 1D, 2D, and 3D textures.

`Height`

The height of the tiled region, in tiles. Used for 2D and 3D textures.

`Depth`

The depth of the tiled region, in tiles. Used for 3D textures or arrays. For arrays, used for advancing in depth jumps to next slice of same mipmap size, which isn't contiguous in the subresource counting space if there are multiple mipmaps.

##### Remarks

This structure is used by the [CopyTiles](resource-operations.md#copytiles), [CopyTileMappings](resources.md#copy-tile-mappings) and [UpdateTileMappings](resources.md#update-tile-mappings) methods.

<a id="tile-box-requirements"></a>

<ins><!-- d3d12-review-inline:begin:resources:TILED-region-invariants:0:authored:migration-f16d749dd7fe13f7-0 -->Coordinates index tiles, not pixels or bytes. Box regions traverse X fastest, then Y, then Z. A box cannot span mip levels. For arrays, `Depth` selects consecutive array slices at the same mip level, so the subresource index stride is the resource's mip count, not one.<!-- d3d12-review-inline:end:resources:TILED-region-invariants:0:authored:migration-f16d749dd7fe13f7-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-region-invariants:2:authored:migration-eee806704659146c-0 -->`NumTiles` must equal `Width * Height * Depth` for a box. The region must fit the selected resource, and dimension/count arithmetic must not overflow. `NumTiles = 0` does not designate the whole resource. The whole-resource default belongs only to the optional-array rules of `UpdateTileMappings`.<!-- d3d12-review-inline:end:resources:TILED-region-invariants:2:authored:migration-eee806704659146c-0 --></ins>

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

This structure is used by the [GetResourceTiling](resources.md#get-resource-tiling) method.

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

The number of standard mipmaps in the tiled resource.

`NumPackedMips`

The number of packed mipmaps in the tiled resource.

This number starts from the least detailed mipmap (either sharing tiles or using non standard tile layout). This number is 0 if no such packing is in the resource. For array surfaces, this value is the number of mipmaps that are packed for a given array slice where each array slice repeats the same packing.

On Tier\_2 tiled resources hardware, mipmaps that fill at least one standard shaped tile in all dimensions are not allowed to be included in the set of packed mipmaps. On Tier\_1 hardware, mipmaps that are an integer multiple of one standard shaped tile in all dimensions are not allowed to be included in the set of packed mipmaps. Mipmaps with at least one dimension less than the standard tile shape may or may not be packed. When a given mipmap needs to be packed, all coarser mipmaps for a given array slice are considered packed as well.

`NumTilesForPackedMips`

The number of tiles for the packed mipmaps in the tiled resource.

If there is no packing, this value is meaningless and is set to 0. Otherwise, it is set to the number of tiles that are needed to represent the set of packed mipmaps. The pixel layout within the packed mipmaps is hardware specific. If apps define only partial mappings for the set of tiles in packed mipmaps, read and write behavior is vendor specific and undefined. <ins><!-- d3d12-review-inline:begin:resources:WEF-packed-tile-count:0 -->For arrays, this value is the number of tiles needed for the packed mipmaps of each array slice.<!-- d3d12-review-inline:end:resources:WEF-packed-tile-count:0 --></ins>

`StartTileIndexInOverallResource`

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:570:modified:prose -->If `NumPackedMips` is 0, this value is unused and set to 0. Otherwise it is the index of the first packed tile in the resource, and 0 means the entire resource is packed. For an array, the index is relative to the start of the first slice. The same offset applies within each slice. The number of tiles per slice is the total tile count divided by the array size.<!-- d3d12-review-inline:end:resources:editor-20261218:570:modified:prose --></ins>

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
| `D3D12_TILE_RANGE_FLAG_NONE` | No tile-mapping flags are specified. |
| `D3D12_TILE_RANGE_FLAG_NULL` | The tile range is **NULL**. |
| `D3D12_TILE_RANGE_FLAG_SKIP` | Skip the tile range. |
| `D3D12_TILE_RANGE_FLAG_REUSE_SINGLE_TILE` | Reuse a single tile in the tile range. |

##### Remarks

Use these flags with [ID3D12CommandQueue::UpdateTileMappings](resources.md#update-tile-mappings).

<ins><!-- d3d12-review-inline:begin:resources:TILED-mapping-flags:1:authored:migration-f2387a47326af61e-0 -->Each range has one interpretation: `NONE` (consecutive heap tiles), `NULL` (unmapped), `SKIP` (leave mappings unchanged), or `REUSE_SINGLE_TILE` (repeat one heap tile). These are range alternatives, not independent composable behaviors. Undeclared flag bits are not valid application flags.<!-- d3d12-review-inline:end:resources:TILED-mapping-flags:1:authored:migration-f2387a47326af61e-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:TILED-tier-contract:0:authored:migration-acdc6598171ccb20-0 -->`D3D12_FEATURE_DATA_D3D12_OPTIONS::TiledResourcesTier` reports the supported cumulative tier. Tier 0 does not permit reserved resources, including buffers. Tier 1 supports reserved buffers and 2D textures but NULL-mapped GPU reads and writes are undefined, including possible device removal. Tier 2 adds defined NULL read/write handling and shader LOD clamp/mapping status instructions. Feature level 12_0 requires Tier 2 or greater. Tier 3 adds volume tiled resources. Tier 4 adds the [arrayed full mip chain](#arrayed-packed-mips) for `64KB_UNDEFINED_SWIZZLE`.<!-- d3d12-review-inline:end:resources:TILED-tier-contract:0:authored:migration-acdc6598171ccb20-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-tier-contract:1:authored:migration-2c5e8b79cd612f63-0 -->On Tier 1, only mips whose dimensions are integer multiples of the standard tile shape are guaranteed nonpacked. The first mip not satisfying that condition and all coarser mips may form an opaque packed tail. Such a resource cannot have more than one array slice. Tier 1 does not expose the tiled shader status/LOD clamp instructions. Heap buffer versus texture restrictions are defined by [heap flags](#heap-flags); updating mappings does not change heap flags.<!-- d3d12-review-inline:end:resources:TILED-tier-contract:1:authored:migration-2c5e8b79cd612f63-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-tier-contract:2:authored:migration-9d637d1f13db79fd-0 -->On Tier 2 and higher, mips at least one standard tile in every dimension are guaranteed nonpacked. Smaller mips may be packed, and once one mip is packed all coarser mips in that array slice are packed. Tiers 2 and 3 do not permit arrayed packed tails. Tier 4 removes that restriction for `64KB_UNDEFINED_SWIZZLE`.<!-- d3d12-review-inline:end:resources:TILED-tier-contract:2:authored:migration-9d637d1f13db79fd-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-tier-contract:3:authored:migration-7f1f729f80123a5d-0 -->Format support is reported by `D3D12_FORMAT_SUPPORT2_TILED` through the [format support query](formats.md#support). Tiled MSAA quality levels use `D3D12_FEATURE_MULTISAMPLE_QUALITY_LEVELS` with `D3D12_MULTISAMPLE_QUALITY_LEVELS_FLAG_TILED_RESOURCE`. Support and quality levels need not equal the non-tiled case.<!-- d3d12-review-inline:end:resources:TILED-tier-contract:3:authored:migration-7f1f729f80123a5d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-tier-contract:4:authored:migration-a5b6694c2f4f7f14-0 -->`D3D12_FEATURE_DATA_D3D12_OPTIONS5::SRVOnlyTiledResourceTier3` independently permits read-only volume tiled resources without full Tier 3 support. This does not permit render target, depth-stencil or unordered access flags on those volumes. Those uses require full Tier 3.<!-- d3d12-review-inline:end:resources:TILED-tier-contract:4:authored:migration-a5b6694c2f4f7f14-0 --></ins>

<a id="arrayed-packed-mips"></a>

#### Arrayed packed mips and Tier 4

<ins><!-- d3d12-review-inline:begin:resources:editor-recheck-20261218:655:modified:prose -->Tiers 2 and 3 support arrayed, mipped tiled resources, but not resources combining more than one array slice with any mipmap having a dimension smaller than the corresponding standard tile extent for its format.<!-- d3d12-review-inline:end:resources:editor-recheck-20261218:655:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TR4-arrayed-packed-mips:1 -->Tiled resources Tier 4 includes Tier 3 behavior and permits `64KB_UNDEFINED_SWIZZLE` texture arrays with a full mip chain, including packed levels. This contribution does not apply to `64KB_STANDARD_SWIZZLE`.<!-- d3d12-review-inline:end:resources:TR4-arrayed-packed-mips:1 --></ins>

<a id="gpu-virtual-address-limits"></a>

<a id="tiled-virtual-address"></a>

#### D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT

<ins><!-- d3d12-review-inline:begin:resources:feature-query-layout-D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_GPU_VIRTUAL_ADDRESS_SUPPORT` with [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).<!-- d3d12-review-inline:end:resources:feature-query-layout-D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT-selector:0:authored:reference-normalization --></ins>

##### Declaration

<a id="d3d12-feature-data-gpu-virtual-address-support"></a>

```cpp
typedef struct D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT {
  UINT MaxGPUVirtualAddressBitsPerResource;
  UINT MaxGPUVirtualAddressBitsPerProcess;
} D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT;
```

<ins><!-- d3d12-review-inline:begin:resources:R-dimension-units:0:authored:opus-va-bit-counts -->These capability fields report address bit counts, not byte sizes or guarantees that an allocation will succeed.<!-- d3d12-review-inline:end:resources:R-dimension-units:0:authored:opus-va-bit-counts --></ins>

##### Members

`MaxGPUVirtualAddressBitsPerResource`

[out] The maximum GPU virtual address bits per resource.

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:733:modified:prose -->The per-resource limit can be lower or higher than the per-process limit. For example, on some UMA adapters a 32-bit process has fewer address bits than an individual resource. Only reserved resources or NULL-mapped pages can take advantage of a per-resource limit greater than the per-process limit.<!-- d3d12-review-inline:end:resources:editor-20261218:733:modified:prose --></ins>

`MaxGPUVirtualAddressBitsPerProcess`

[out] The maximum GPU virtual address bits per process.

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:739:modified:prose -->When the GPU virtual address space available to the process is close in size to the residency budget, [Evict](#evict) is not a feasible way to manage residency. Eviction preserves the [virtual address range](#resident-objects). See [MakeResident](#make-resident).<!-- d3d12-review-inline:end:resources:editor-20261218:739:modified:prose --></ins>


##### Feature-level requirements

<ins><!-- d3d12-review-inline:begin:resources:feature-level-gpu-address-minimum:0:authored:profile-restructure -->Graphics feature levels `12_0`, `12_1` and `12_2` require at least 40 GPU virtual address bits per resource and per process for 64-bit processes. This qualification concerns the process architecture, not the CPU or operating system architecture. The `12_2` guarantee does not establish a particular per-resource or per-process minimum for 32-bit processes.<!-- d3d12-review-inline:end:resources:feature-level-gpu-address-minimum:0:authored:profile-restructure --></ins>

#### Stencil-containing formats

Formats containing stencil are not supported with Tiled Resources.

This includes DXGI_FORMAT_D24_UNORM_S8_UINT (and related formats in the R24G8 family) and DXGI_FORMAT_D32_FLOAT_S8X24_UINT (and related formats in the R32G8X24 family).

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.5.1:2 -->Format availability is governed by [tiled format support](formats.md#support) and the [depth-stencil resource flags](#resource-flags).<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.5.1:2 --></ins>

#### Pipeline access

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4:0 -->Tiled Resources can be used in Shader Resource Views, Render Target Views, Depth Stencil Views and Unordered Access Views, as well
as some bindpoints where Views aren't used, such as Vertex Buffer bindings. See [resource creation and pipeline bindings](#resource-binding-declarations). Copy\* operations also work on Tiled Resources.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4:1 -->If multiple tile coordinates in one or more views are bound to the same memory location, reads and writes from different paths to the same memory will occur in
a nondeterministic/nonrepeatable order of memory accesses.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4:1 --></ins>

If all tiles behind a memory access footprint from a shader are mapped to unique tiles, behavior is identical on all implementations to the surface having the same memory contents in a non-tiled fashion.

#### Shader resource views

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.1:0 -->Behavior for SRV reads that involve non-mapped tiles depends on the level of hardware support - see [tiled resource read requirements](#tiled-tiers). The following summarizes Tier 2 and higher read behavior.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.1:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.1:1 -->Consider a texture filter operation that reads from a set of texels in an SRV. Texels that fall on non-mapped tiles contribute 0 in all non-missing components of the format, and the
[default for missing components](formats.md#missing-components), into the overall filter operation
alongside contributions from mapped texels. The texels are all weighted and combined together independent of whether the data came from mapped or non-mapped tiles.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.1:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.1:2 -->**Compatibility:** Some first generation Tier 2 level hardware does not meet this spec requirement and returns the 0 with defaults described above as the overall filter result if ANY texels (with nonzero weight) fall on non-mapped tiles.
Other hardware must include all nonzero-weight texels in the filter.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.1:2 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-feedback-owners:0:authored:migration-4a12df88eae9c786-0 -->See [shader mapping status feedback](common-shader-internals.md#mapping-feedback), [min/max reduction filtering](common-shader-internals.md#minmax-filtering), and [sampler feedback](common-shader-internals.md#sampler-feedback).<!-- d3d12-review-inline:end:resources:TILED-feedback-owners:0:authored:migration-4a12df88eae9c786-0 --></ins>

#### Unordered access views

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.2:0 -->Behavior of UAV reads and writes depends on the level of hardware support. See [tiled resource read and write requirements](#tiled-tiers).<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.2:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.2:1 -->For accesses to unmapped tiles on Tier 2 and higher (subject to the cache qualification below):<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.2:1 --></ins>

Shader operations that read from a non-mapped tile in a UAV return 0 in all non-missing components of the format, and the
[default for missing components](formats.md#missing-components).

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.2:3 -->Shader operations that attempt to write to a non-mapped tile cause nothing to be written to the non-mapped area (while writes to mapped area
proceed). This ideal definition for write handling is not required by Tier 2 - writes to non-mapped tiles may end up in a cache that subsequent reads could pick up.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.2:3 --></ins>

#### Depth-stencil views

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.3.1:0 -->Behavior of DSV reads and writes depends on the level of hardware support. See [tiled resource read and write requirements](#tiled-tiers).<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.3.1:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.3.1:1 -->For accesses to unmapped tiles on Tier 2 and higher (subject to the cache qualification below):<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.3.1:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.3.1:2 -->If a tile is not mapped in the DepthStencilView, the return value from reading depth is 0, which is then fed into whatever operation(s) are configured for the depth read value. Writes to the missing depth tile are dropped.
This ideal definition for write handling is not required by Tier 2 - writes to non-mapped tiles may end up in a cache that subsequent reads could pick up.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.3.1:2 --></ins>

#### Render target views

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.3.2:0 -->Behavior of RTV reads and writes depends on the level of hardware support. See [tiled resource read and write requirements](#tiled-tiers).<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.3.2:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.3.2:1 -->On all implementations it is valid for different RTVs (and DSV) bound simultaneously to have different areas mapped vs non-mapped and have different sized surface formats (which means different tile shapes).<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.3.2:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.3.2:2 -->For accesses to unmapped tiles on Tier 2 and higher (subject to the cache qualification below):<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.3.2:2 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.3.2:3 -->Reads from unmapped tiles in RenderTargetViews return 0 in all non-missing components of the format, and the [default for missing components](formats.md#missing-components).
Writes to unmapped tiles in RenderTargetViews are dropped. This ideal definition for write handling is not required - writes to non-mapped tiles may end up in a cache that subsequent reads could pick up.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.3.2:3 --></ins>

<a id="tiled-data-compatibility"></a>

### Shared tiles and compatible data inheritance

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.5:0 -->Heaps can be shared with other processes just like traditional resources. Reserved resources (which reference heaps) cannot be shared across devices/processes. However separate processes
can create their own reserved resources that map to heap(s) shared between them.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.5:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.2.5:1 -->Shared Heaps cannot be resized.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.2.5:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-shared-format-family-baseline:0 -->Different Tiled Resources can point to the same memory with different formats as long as applications don't rely on the results of writing to the memory with one format and reading with another,
unless the formats are in the same format family (have the same typeless parent format) - e.g. R8G8B8A8_UNORM and R8G8B8A8_UINT are compatible with each other but not with R16G16_UNORM. There is one exception
where bleeding data from one format aliasing to another is well defined: A tile that completely contains 0 for all its bits can be used with any format that interprets those memory contents as 0 (regardless of memory
layout). So a tile could be cleared to 0x00 with the format R8_UNORM and then used with a format like R32G32_FLOAT and it would appear the contents are still (0.0f,0.0f).<!-- d3d12-review-inline:end:resources:TILED-shared-format-family-baseline:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-shared-format-family-baseline:1 -->The format family and all-zero cases above, and the BC/uncompressed and packed/nonpacked solid-color compatibility cases below, are all subject to the mapping-local metadata and aliasing requirements in this section.<!-- d3d12-review-inline:end:resources:TILED-shared-format-family-baseline:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.4.7:0 -->Suppose multiple Tiled Resources have mappings to the same heap locations and each resource is used to access the same data. This is only valid if problems with hardware
optimization structures are avoided, the applicable D3D12 aliasing synchronization is performed and the Tiled Resources are compatible with each other. The latter is described here (in terms of what it means
for Tiled Resources sharing tiles to be incompatible). The conditions for incompatibility when accessing the same data across duplicate tile mappings are the use of different surface dimensions,
format, or differences in the presence of RenderTarget or DepthStencil resource flags on the
Resources. Writing to the memory with one type of mapping produces undefined results if subsequently reading or rendering via a mapping from an
incompatible Resource. If the other Resource sharing mappings will be first initialized with new data (recycling the memory for a different purpose), that is fine since
data is not bleeding across incompatible interpretations, however the [D3D12 aliasing synchronization](synchronization.md#enhanced-aliasing) must be performed when switching between accessing incompatible mappings like this.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.4.7:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.4.7:1:authored:migration-b51fcfb69421c891-0 -->If the RenderTarget or DepthStencil resource flag is not set on any of the resources sharing mappings with each other, there are far fewer restrictions:
As long as the format and surface types (e.g Texture2D) are the same, tiles can be shared. Some cases of different format are compatible such as BC\* surfaces and the equivalent sized
uncompressed 32 bit or 16 bit per component format, like BC6H and R32G32B32A32. Many 32 bit per element formats can be aliased with R32_\* as well (R10G10B10A2_\*, R8G8B8A8_\*, B8G8R8A8_\*,B8G8R8X8_\*,R16G16_\*) -
this has always been allowed for non Tiled Resources.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.4.7:1:authored:migration-b51fcfb69421c891-0 --></ins>

Sharing between packed and non-packed tiles is fine if the formats are compatible and the tiles are filled with solid color.

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.4.7:3 -->Finally, if nothing is common about the Resources sharing tile mappings except that none have RenderTarget/DepthStencil resource flags, then only memory filled with 0 can
be shared safely - it will appear as whatever 0 decodes to for the definition of the given Resource format (typically just 0).<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.4.7:3 --></ins>

Suppose an Unordered Access View on a Tiled Resource has duplicate tile mappings in its area or with other resources bound to the pipeline. Ordering of accesses to these duplicated tiles is
undefined if performed by different threads, just as any ordering of memory access to UAVs in general is unordered.

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.4.4:0 -->If a Tiled Resource's tile mappings have changed or content in mapped heap tiles have changed via another Tiled Resource's mappings,
and the Tiled Resource is going to be rendered via RenderTargetView or DepthStencilView, the application must initialize the affected mapping-local metadata before rendering, using the applicable [enhanced aliasing and initialization contract](synchronization.md#enhanced-aliasing) or [legacy aliasing path](synchronization.md#legacy-aliasing). The enhanced contract permits the specified full-subresource discard path, as well as the applicable clear/copy initialization paths, subject to that owner's synchronization and discard conditions. Failure to perform the required initialization results in hardware optimization structures for the given
RenderTargetView or DepthStencilView being stale and will result in garbage rendering results on some hardware and inconsistency across different hardware. These hidden optimization data structures
used by hardware may be local to individual mappings, not visible to other mappings to the same memory.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.4.4:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.4.4:1 -->If an application chooses clear-based initialization and needs to preserve existing memory contents of areas in a Tiled Resource where mappings have changed, it has to preserve those contents across the clear. This can be accomplished by
the application by first saving the contents where Tile mappings have changed (by copying them to a temporary surface, for example using CopyTiles()), issuing the Clear and then copying the contents back.
While this would accomplish the task of preserving surface contents for incremental Rendering, the downside is that subsequent rendering performance on the surface may suffer because rendering optimizations may
be lost.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.4.4:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.4.4:2 -->If a tile is mapped into multiple Tiled Resources at the same time and tile contents are manipulated by any means (render, copy etc.) via one of the Tiled Resources then if the same tile is to be rendered via any other
Tiled Resource, the tile's mapping-local metadata must first be initialized under the applicable D3D12 aliasing and initialization contract.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.4.4:2 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.4.5:0:modified:migration-dc76d67d2aca47de-0 -->Suppose an area in a Tiled Resource is being rendered to and the heap tiles referenced by the render area are also mapped to from outside the render area (including via other Tiled Resources, at the same time or not).
Data rendered to these tiles is not
guaranteed to appear correctly when viewed through the other mappings, even though the underlying memory layout is compatible.
This is due to optimization data structures some hardware uses that can be local to individual mappings for renderable surfaces, not visible to other mappings to the same memory location.
This restriction can be worked around by copying from the rendered mapping to all the other mappings to the same memory that might be accessed
(or clearing that memory or copying other data to it if the old contents are no longer needed).
While this seems redundant, it makes all other mappings to the same memory correctly understand how to access its contents, and
at least the memory savings of having only a single physical memory backing remains intact. Also, note that when switching between using different Tiled Resources that share mappings (unless only reading),
the [D3D12 aliasing synchronization](synchronization.md#enhanced-aliasing) must be performed in between.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.4.5:0:modified:migration-dc76d67d2aca47de-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.4.4.6:0 -->If an area in a Tiled Resource is being rendered to and within the render area multiple tiles are mapped to the same heap location, rendering results are undefined on those tiles.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.4.4.6:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-sharing-synchronization:1:authored:migration-931075b2e81f1332-0 -->For reserved textures, the legacy state compatibility requirement for data inheritance is `COMMON`. Per-tile inheritance through either `64KB_UNDEFINED_SWIZZLE` or `64KB_STANDARD_SWIZZLE` also requires `COMMON`. Render target/depth-stencil textures cannot use ordinary per-tile aliasing to inherit their optimization metadata. These requirements apply in addition to format and dimension compatibility.<!-- d3d12-review-inline:end:resources:TILED-sharing-synchronization:1:authored:migration-931075b2e81f1332-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-sharing-synchronization:2:authored:migration-cc9fbc87d6488b55-0 -->See [copy overlap and duplicate-destination rules](resource-operations.md#copy-self-and-alias). The overlapping-region guarantee of [`CopyTileMappings`](#copy-tile-mappings) applies to copied mappings, not tile contents, and does not permit overlapping content copies.<!-- d3d12-review-inline:end:resources:TILED-sharing-synchronization:2:authored:migration-cc9fbc87d6488b55-0 --></ins>

<a id="reserved-resource-apis"></a>

## Reserved resource creation and tiling APIs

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

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource-contract:1 -->[`pDesc`](resources.md#resource-description)<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource-contract:1 --></ins>

A pointer to a **D3D12\_RESOURCE\_DESC** structure that describes the resource.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource-contract:4 -->[`InitialState`](synchronization.md#legacy-states)<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource-contract:4 --></ins>

The initial state of the resource, as a bitwise-OR'd combination of **D3D12\_RESOURCE\_STATES** enumeration constants.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource-contract:7 -->[`pOptimizedClearValue`](resources.md#optimized-clear-value)<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource-contract:7 --></ins>

Specifies a **D3D12\_CLEAR\_VALUE** structure that describes the default value for a clear color.

*pOptimizedClearValue* specifies a value for which clear operations are most optimal. When the created resource is a texture with either the [D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET](resources.md#resource-flags) or **D3D12\_RESOURCE\_FLAG\_ALLOW\_DEPTH\_STENCIL** flags, you should choose the value with which the clear operation will most commonly be called. You can call the clear operation with other values, but those operations won't be as efficient as when the value matches the one passed in to resource creation.

When you use [D3D12_RESOURCE_DIMENSION_BUFFER](resources.md#resource-dimensions), you must set *pOptimizedClearValue* to `nullptr`.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource-contract:12 -->`riid`<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource-contract:12 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource-contract:14 -->A reference to the globally unique identifier (**GUID**) of the resource interface to return in *ppvResource*.<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource-contract:14 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource-contract:15 -->While *riid* is most commonly the **GUID** of [ID3D12Resource](#resource-storage), it may be the **GUID** of any interface. If the resource object doesn't support the interface for this **GUID**, then creation fails with **E\_NOINTERFACE**.<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource-contract:15 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource-contract:16 -->`ppvResource`<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource-contract:16 --></ins>

An optional pointer to a memory block that receives the requested interface pointer to the created resource object.

*ppvResource* can be `nullptr`, to enable capability testing. When *ppvResource* is `nullptr`, no object is created, and **S\_FALSE** is returned when *pDesc* is valid.

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:editor-recheck-20261218:884:modified:prose -->The method returns `S_OK` when it creates the resource and `S_FALSE` on successful validation with a null `ppvResource`. Otherwise, it returns an `HRESULT` error code.<!-- d3d12-review-inline:end:resources:editor-recheck-20261218:884:modified:prose --></ins>

| Return value | Description |
| --- | --- |
| E\_OUTOFMEMORY | There is insufficient memory to create the resource. |

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Operation requirements

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource-contract:26 -->The resource is created with virtual memory only, no backing store.<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource-contract:26 --></ins>

You need to map the resource to physical memory (that is, to a heap) using [CopyTileMappings](resources.md#copy-tile-mappings) and [UpdateTileMappings](resources.md#update-tile-mappings).

These resource types can only be created when the adapter supports tiled resource tier 1 or greater. The tiled resource tier defines the behavior of accessing a resource that is not mapped to a heap.

<ins><!-- d3d12-review-inline:begin:resources:TILED-reserved-creation-validation:0:authored:migration-ee1db96a87a0bf2e-0 -->Reserved textures, including those created by `CreateReservedResource1` and `CreateReservedResource2`, must use `D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE`. Texture1D reserved resources are not supported. Creation does not initialize texture contents.<!-- d3d12-review-inline:end:resources:TILED-reserved-creation-validation:0:authored:migration-ee1db96a87a0bf2e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-reserved-creation-validation:1:authored:opus-reserved-routes -->See [texture layouts](#texture-layout), [resource descriptions](#resource-description), [tiled format support](formats.md#support), [resource flags](#resource-flags), and [tiers](#tiled-tiers). See [creation contracts](#creation-contracts), [optimized clear values](#optimized-clear-value), [initial state/layout rules](#initial-layout-and-format-lists), and [protected creation](#protected-creation).<!-- d3d12-review-inline:end:resources:TILED-reserved-creation-validation:1:authored:opus-reserved-routes --></ins>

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

Creates a resource (optionally for a protected session) that is reserved, and not yet mapped to any pages in a heap. Also see [ID3D12Device::CreateReservedResource](resources.md#create-reserved-resource).

Only tiles from heaps created with the same protected resource session can be mapped into a protected reserved resource.

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource1-contract:1 -->[`pDesc`](resources.md#resource-description)<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource1-contract:1 --></ins>

A pointer to a **D3D12\_RESOURCE\_DESC** structure that describes the resource.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource1-contract:4 -->[`InitialState`](synchronization.md#legacy-states)<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource1-contract:4 --></ins>

The initial state of the resource, as a bitwise-OR'd combination of **D3D12\_RESOURCE\_STATES** enumeration constants.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource1-contract:7 -->[`pOptimizedClearValue`](resources.md#optimized-clear-value)<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource1-contract:7 --></ins>

Specifies a **D3D12\_CLEAR\_VALUE** structure that describes the default value for a clear color.

*pOptimizedClearValue* specifies a value for which clear operations are most optimal. When the created resource is a texture with either the [D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET](resources.md#resource-flags) or **D3D12\_RESOURCE\_FLAG\_ALLOW\_DEPTH\_STENCIL** flags, you should choose the value with which the clear operation will most commonly be called. You can call the clear operation with other values, but those operations won't be as efficient as when the value matches the one passed in to resource creation.

When you use [D3D12_RESOURCE_DIMENSION_BUFFER](resources.md#resource-dimensions), you must set *pOptimizedClearValue* to `nullptr`.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource1-contract:12 -->[`pProtectedSession`](#protected-resource-sessions)<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource1-contract:12 --></ins>

An optional pointer to an object that represents a session for content protection. If provided, this session indicates that the resource should be protected. You can obtain an **ID3D12ProtectedResourceSession** by calling [ID3D12Device4::CreateProtectedResourceSession](#api-id3d12device4-createprotectedresourcesession).

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource1-contract:15 -->`riid`<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource1-contract:15 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource1-contract:17 -->A reference to the globally unique identifier (**GUID**) of the resource interface to return in *ppvResource*.<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource1-contract:17 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource1-contract:18 -->While *riid* is most commonly the **GUID** of [ID3D12Resource](#resource-storage), it may be the **GUID** of any interface. If the resource object doesn't support the interface for this **GUID**, then creation fails with **E\_NOINTERFACE**.<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource1-contract:18 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource1-contract:19 -->`ppvResource`<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource1-contract:19 --></ins>

An optional pointer to a memory block that receives the requested interface pointer to the created resource object.

*ppvResource* can be `nullptr`, to enable capability testing. When *ppvResource* is `nullptr`, no object is created, and **S\_FALSE** is returned when *pDesc* is valid.

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:editor-recheck-20261218:963:modified:prose -->The method returns `S_OK` when it creates the resource and `S_FALSE` on successful validation with a null `ppvResource`. Otherwise, it returns an `HRESULT` error code.<!-- d3d12-review-inline:end:resources:editor-recheck-20261218:963:modified:prose --></ins>

| Return value | Description |
| --- | --- |
| E\_OUTOFMEMORY | There is insufficient memory to create the resource. |

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Operation requirements

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource1-contract:29 -->The resource is created with virtual memory only, no backing store.<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource1-contract:29 --></ins>

You need to map the resource to physical memory (that is, to a heap) using [CopyTileMappings](resources.md#copy-tile-mappings) and [UpdateTileMappings](resources.md#update-tile-mappings).

These resource types can only be created when the adapter supports tiled resource tier 1 or greater. The tiled resource tier defines the behavior of accessing a resource that is not mapped to a heap.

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

Creates a resource that is reserved, and not yet mapped to any pages in a heap.

#### Parameters

[`pDesc`](resources.md#resource-description)

A pointer to a **D3D12\_RESOURCE\_DESC** structure that describes the resource.

`InitialLayout`

The initial layout of the texture resource; **D3D12\_BARRIER\_LAYOUT::D3D12\_BARRIER\_LAYOUT\_UNDEFINED** for buffers.

[`pOptimizedClearValue`](resources.md#optimized-clear-value)

Specifies a **D3D12\_CLEAR\_VALUE** structure that describes the default value for a clear color.

*pOptimizedClearValue* specifies a value for which clear operations are most optimal. When the created resource is a texture with either the [D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET](resources.md#resource-flags) or **D3D12\_RESOURCE\_FLAG\_ALLOW\_DEPTH\_STENCIL** flags, you should choose the value with which the clear operation will most commonly be called. You can call the clear operation with other values, but those operations won't be as efficient as when the value matches the one passed in to resource creation.

When you use [D3D12_RESOURCE_DIMENSION_BUFFER](resources.md#resource-dimensions), you must set *pOptimizedClearValue* to `nullptr`.

[`pProtectedSession`](#protected-resource-sessions)

An optional pointer to an object that represents a session for content protection. If provided, this session indicates that the resource should be protected. You can obtain an **ID3D12ProtectedResourceSession** by calling [ID3D12Device4::CreateProtectedResourceSession](#api-id3d12device4-createprotectedresourcesession).

`NumCastableFormats`

The number of elements in *pCastableFormats*.

`pCastableFormats`

A contiguous array of [DXGI_FORMAT](formats.md#dxgi-format) structures that this resource can be cast to.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource2-contract:18 -->`riid`<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource2-contract:18 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource2-contract:20 -->A reference to the globally unique identifier (**GUID**) of the resource interface to return in *ppvResource*.<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource2-contract:20 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource2-contract:21 -->While *riid* is most commonly the **GUID** of [ID3D12Resource](#resource-storage), it may be the **GUID** of any interface. If the resource object doesn't support the interface for this **GUID**, then creation fails with **E\_NOINTERFACE**.<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource2-contract:21 --></ins>

`ppvResource`

An optional pointer to a memory block that receives the requested interface pointer to the created resource object.

*ppvResource* can be `nullptr`, to enable capability testing. When *ppvResource* is `nullptr`, no object is created, and **S\_FALSE** is returned when *pDesc* is valid.

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:editor-recheck-20261218:1046:modified:prose -->The method returns `S_OK` when it creates the resource and `S_FALSE` on successful validation with a null `ppvResource`. Otherwise, it returns an `HRESULT` error code.<!-- d3d12-review-inline:end:resources:editor-recheck-20261218:1046:modified:prose --></ins>

| Return value | Description |
| --- | --- |
| E\_OUTOFMEMORY | There is insufficient memory to create the resource. |

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Operation requirements

<ins><!-- d3d12-review-inline:begin:resources:TILED-CreateReservedResource2-contract:32 -->See [CreateReservedResource](resources.md#create-reserved-resource).<!-- d3d12-review-inline:end:resources:TILED-CreateReservedResource2-contract:32 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:1105:modified:prose -->`CreateReservedResource2` requires enhanced barrier support and uses the [initial layout](#initial-layout-and-format-lists) instead of a legacy state. Buffers use `D3D12_BARRIER_LAYOUT_UNDEFINED`. See [format list casting](formats.md#cast-lists) for `NumCastableFormats`, `pCastableFormats`, relaxed casting support and validation. A protected reserved resource can map only tiles from heaps created with the same protected resource session, as for [`CreateReservedResource1`](#create-reserved-resource1).<!-- d3d12-review-inline:end:resources:editor-20261218:1105:modified:prose --></ins>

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

Gets info about how a tiled resource is broken into tiles.

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:1 -->[`pTiledResource`](#resource-storage)<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:1 --></ins>

Specifies a tiled [ID3D12Resource](#resource-storage) to get info about.

<ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:4 -->`pNumTilesForEntireResource`<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:4 --></ins>

A pointer to a variable that receives the number of tiles needed to store the entire tiled resource.

<ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:7 -->[`pPackedMipDesc`](resources.md#d3d12-packed-mip-info)<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:7 --></ins>

A pointer to a [D3D12_PACKED_MIP_INFO](resources.md#d3d12-packed-mip-info) structure that **GetResourceTiling** fills with info about how the tiled resource's mipmaps are packed.

<ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:10 -->[`pStandardTileShapeForNonPackedMips`](resources.md#d3d12-tile-shape)<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:10 --></ins>

Specifies a [D3D12_TILE_SHAPE](resources.md#d3d12-tile-shape) structure that **GetResourceTiling** fills with info about the tile shape. This is info about how pixels fit in the tiles, independent of tiled resource's dimensions, not including packed mipmaps. If the entire tiled resource is packed, this parameter is meaningless because the tiled resource has no defined layout for packed mipmaps. In this situation, **GetResourceTiling** sets the members of D3D12\_TILE\_SHAPE to zeros.

<ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:13 -->`pNumSubresourceTilings`<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:13 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:15 -->A pointer to a subresource count variable. On input, this is the number of subresources to query tilings for; on output, this is the number that was actually retrieved at *pSubresourceTilingsForNonPackedMips* (clamped to what's available).<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:15 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:16 -->`FirstSubresourceTilingToGet`<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:16 --></ins>

The index of the first subresource <ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:18:modified:source-cb055e85ad38d09c-0-0 -->whose tiling is requested<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:18:modified:source-cb055e85ad38d09c-0-0 --></ins>. **GetResourceTiling** ignores this parameter if the number that *pNumSubresourceTilings* points to is 0.

<ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:19 -->[`pSubresourceTilingsForNonPackedMips`](resources.md#d3d12-subresource-tiling)<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:19 --></ins>

Specifies a [D3D12_SUBRESOURCE_TILING](resources.md#d3d12-subresource-tiling) structure that **GetResourceTiling** fills with info about subresource tiles. If subresource tiles are part of packed mipmaps, **GetResourceTiling** sets the members of D3D12\_SUBRESOURCE\_TILING to zeros, except the *StartTileIndexInOverallResource* member, which **GetResourceTiling** sets to D3D12\_PACKED\_TILE (0xffffffff). The D3D12\_PACKED\_TILE constant indicates that the whole **D3D12\_SUBRESOURCE\_TILING** structure is meaningless for this situation, and the info that the *pPackedMipDesc* parameter points to applies.

#### Return values

None

#### Operation requirements

To estimate the total resource size of textures needed when calculating heap sizes and calling [CreatePlacedResource](resources.md#create-placed-resource), use [GetResourceAllocationInfo](resources.md#allocation-info) instead of **GetResourceTiling**. **GetResourceTiling** cannot be used for this.

For more information on tiled resources, refer to <ins><!-- d3d12-review-inline:begin:resources:TILED-GetResourceTiling-contract:22:modified:opus-tiled-label -->[reserved resource tile organization](#tiled-resources)<!-- d3d12-review-inline:end:resources:TILED-GetResourceTiling-contract:22:modified:opus-tiled-label --></ins>.

<ins><!-- d3d12-review-inline:begin:resources:TILED-tiling-counts:0:authored:migration-8859dc1d83bc0aee-0 -->The independent summary outputs may be omitted. If `pNumSubresourceTilings` is null, no subresource tiling array is requested. Otherwise the input count is the capacity of `pSubresourceTilingsForNonPackedMips`. The returned count is clamped to the subresources available starting at `FirstSubresourceTilingToGet`. With an input count of zero, the first-subresource parameter is ignored and no array entries are written. A nonzero request requires a valid first subresource and sufficient output storage.<!-- d3d12-review-inline:end:resources:TILED-tiling-counts:0:authored:migration-8859dc1d83bc0aee-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-tiling-counts:1:authored:migration-b7ad3429b6ce439a-0 -->Tile shape dimensions are independent of resource dimensions: even if a nonpacked subresource is smaller than a tile, the full tile shape is reported. For MSAA surfaces, those dimensions count pixels, not individual samples. For untyped buffers, one texel in the shape description is one byte.<!-- d3d12-review-inline:end:resources:TILED-tiling-counts:1:authored:migration-b7ad3429b6ce439a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-tiling-counts:2:authored:migration-fce94d1b9bf0e105-0 -->For arrays, `NumStandardMips` describes one array slice, as do the [packed mip counts](#d3d12-packed-mip-info).<!-- d3d12-review-inline:end:resources:TILED-tiling-counts:2:authored:migration-fce94d1b9bf0e105-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-tiling-counts:3:authored:migration-0480516084204a82-0 -->This method reports tile organization, not the current physical page mappings. Applications track those mappings themselves; no mapping readback operation is defined by this query.<!-- d3d12-review-inline:end:resources:TILED-tiling-counts:3:authored:migration-0480516084204a82-0 --></ins>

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

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:1 -->`pResource`<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:1 --></ins>

A pointer to the reserved resource.

`NumResourceRegions`

The number of reserved resource regions.

<ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:5 -->`pResourceRegionStartCoordinates`<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:5 --></ins>

An array of [D3D12_TILED_RESOURCE_COORDINATE](resources.md#d3d12-tiled-resource-coordinate) structures that describe the starting coordinates of the reserved resource regions. The *NumResourceRegions* parameter specifies the number of **D3D12\_TILED\_RESOURCE\_COORDINATE** structures in the array.

<ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:7 -->`pResourceRegionSizes`<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:7 --></ins>

An array of [D3D12_TILE_REGION_SIZE](resources.md#d3d12-tile-region-size) structures that describe the sizes of the reserved resource regions. The *NumResourceRegions* parameter specifies the number of **D3D12\_TILE\_REGION\_SIZE** structures in the array.

<ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:9 -->`pHeap`<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:9 --></ins>

A pointer to the resource heap.

`NumRanges`

The number of tile ranges.

<ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:13 -->`pRangeFlags`<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:13 --></ins>

A pointer to an array of [D3D12_TILE_RANGE_FLAGS](resources.md#d3d12-tile-range-flags) values that describes each tile range. The *NumRanges* parameter specifies the number of values in the array.

<ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:15 -->`pHeapRangeStartOffsets`<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:15 --></ins>

An array of offsets into the resource heap. These are 0-based tile offsets, counting in tiles (not bytes).

<ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:17 -->`pRangeTileCounts`<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:17 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:18 -->An array of values that specify the number of tiles in each tile range. The *NumRanges* parameter specifies the number of values in the array.<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:18 --></ins>

`Flags`

A combination of [D3D12_TILE_MAPPING_FLAGS](resources.md#d3d12-tile-mapping-flags) values that are combined by using a bitwise OR operation.

#### Return values

None

#### Operation requirements

Use **UpdateTileMappings** to map the virtual pages of a reserved resource to the physical pages of a heap. The mapping does not have to be in order. <ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:24:modified:source-6e71d524bdd7514e-0-0 -->A reserved resource can<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:24:modified:source-6e71d524bdd7514e-0-0 --></ins> have tiles from multiple heaps.

In a single call to **UpdateTileMappings**, you can map one or more ranges of resource tiles to one or more ranges of heap tiles.

You can organize the parameters of **UpdateTileMappings** in these ways to perform an update:

- **Reserved resource whose mappings are updated.** Mappings start off all NULL when a resource is initially created.
- <ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:27:occurrence:d09935a8ea3b-0 -->**Set of tile regions on the reserved resource whose mappings are updated.** You can make one **UpdateTileMappings** call to update many mappings or multiple calls with a bit more API call overhead as well if that is more convenient.<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:27:occurrence:d09935a8ea3b-0 --></ins>
    - *NumResourceRegions* specifies how many regions there are.
    - *pResourceRegionStartCoordinates* and *pResourceRegionSizes* are each arrays that identify the start location and extent of each region. If *NumResourceRegions* is 1, for convenience either or both of the arrays that describe the regions can be NULL. NULL for *pResourceRegionStartCoordinates* means the start coordinate is all 0s, and NULL for both arrays identifies a default region that is the full set of tiles for the entire reserved resource, including all mipmaps, array slices, or both.
    - If *pResourceRegionStartCoordinates* isn't NULL and *pResourceRegionSizes* is NULL, the region size defaults to 1 tile for all regions. This makes it easy to define mappings for a set of individual tiles each at disparate locations by providing an array of locations in *pResourceRegionStartCoordinates* without having to send an array of *pResourceRegionSizes* all set to 1.

    The updates are applied from first region to last; so, if regions overlap in a single call, the updates later in the list overwrite the areas that overlap with previous updates.
- **Heap that provides memory where tile mappings can go.** If **UpdateTileMappings** only defines NULL mappings, you don't need to specify a heap.
- <ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:27:occurrence:271477707924-1 -->**Set of tile ranges where mappings are going.** Each given tile range can specify one of a few types of ranges: a range of tiles in a heap (default), a count of tiles in the reserved resource to map to a single tile in a heap (sharing the tile), a count of tile mappings in the reserved resource to skip and leave as they are, or a count of tiles in the heap to map to NULL. *NumRanges* specifies the number of tile ranges, where the total tiles identified across all ranges must match the total number of tiles in the tile regions from the previously described reserved resource. Mappings are defined by iterating through the tiles in the tile regions in sequential order - x then y then z order for box regions - while walking through the set of tile ranges in sequential order. The breakdown of tile regions doesn't have to line up with the breakdown of tile ranges, but the total number of tiles on both sides must be equal so that each reserved resource tile specified has a mapping specified.<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:27:occurrence:271477707924-1 --></ins>
    *pRangeFlags*, *pHeapRangeStartOffsets*, and *pRangeTileCounts* are all arrays, of size *NumRanges*, that describe the tile ranges. If *pRangeFlags* is NULL, all ranges are sequential tiles in the heap; otherwise, for each range i, *pRangeFlags[i]* identifies how the mappings in that range of tiles work:

    - If *pRangeFlags[i]* is **D3D12\_TILE\_RANGE\_FLAG\_NONE**, that range defines sequential tiles in the heap, with the number of tiles being *pRangeTileCounts[i]* and the starting location *pHeapRangeStartOffsets[i]*. If *NumRanges* is 1, *pRangeTileCounts* can be NULL and defaults to the total number of tiles specified by all the tile regions.
    - If *pRangeFlags[i]* is **D3D12\_TILE\_RANGE\_FLAG\_REUSE\_SINGLE\_TILE**, *pHeapRangeStartOffsets[i]* identifies the single tile in the heap to map to, and *pRangeTileCounts[i]* specifies how many tiles from the tile regions to map to that heap location. If *NumRanges* is 1, *pRangeTileCounts* can be NULL and defaults to the total number of tiles specified by all the tile regions.
    - If *pRangeFlags[i]* is **D3D12\_TILE\_RANGE\_FLAG\_NULL**, *pRangeTileCounts[i]* specifies how many tiles from the tile regions to map to NULL. If *NumRanges* is 1, *pRangeTileCounts* can be NULL and defaults to the total number of tiles specified by all the tile regions. *pHeapRangeStartOffsets[i]* is ignored for NULL mappings.
    - If *pRangeFlags[i]* is **D3D12\_TILE\_RANGE\_FLAG\_SKIP**, *pRangeTileCounts[i]* specifies how many tiles from the tile regions to skip over and leave existing mappings unchanged for. This can be useful if a tile region conveniently bounds an area of tile mappings to update except with some exceptions that need to be left the same as whatever they were mapped to before. *pHeapRangeStartOffsets[i]* is ignored for SKIP mappings.

<ins><!-- d3d12-review-inline:begin:resources:TILED-UpdateTileMappings-contract:28 -->Reserved resources must follow the same rules for tile aliasing, initialization, and data inheritance as placed resources. See [CreatePlacedResource](resources.md#create-placed-resource).<!-- d3d12-review-inline:end:resources:TILED-UpdateTileMappings-contract:28 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-mapping-runtime:0:authored:migration-ca792c3ba0cdeae9-0 -->A null heap offset array defaults heap offsets to zero. When `NumRanges` is greater than one, a null `pRangeTileCounts` defaults each range to one tile. `SKIP` still consumes resource region tiles.<!-- d3d12-review-inline:end:resources:TILED-mapping-runtime:0:authored:migration-ca792c3ba0cdeae9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-mapping-runtime:1:authored:migration-a22bb0c561cca6b7-0 -->A sequential heap range must fit the heap. A reused tile requires one valid heap tile. Tile offsets count 65536-byte tiles, not bytes. Resource region bounds and arithmetic must remain valid even when a range is skipped or NULL-mapped. When no heap is supplied, ranges must not request physical mappings: only NULL and SKIP ranges are applicable.<!-- d3d12-review-inline:end:resources:TILED-mapping-runtime:1:authored:migration-a22bb0c561cca6b7-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-mapping-runtime:2:authored:migration-f101d4b15f01e85f-0 -->The runtime consumes the CPU coordinate, region, flag, offset and count arrays during the call. Their storage need not remain valid until GPU execution. Resource and heap object lifetimes and residency extend through the GPU work that references them under the [execution lifetime contract](execution.md#lifetime).<!-- d3d12-review-inline:end:resources:TILED-mapping-runtime:2:authored:migration-f101d4b15f01e85f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-mapping-runtime:3:authored:migration-499c7bd43c172ef6-0 -->`UpdateTileMappings` and `CopyTileMappings` are supported on `D3D12_COMMAND_LIST_TYPE_DIRECT`, `D3D12_COMMAND_LIST_TYPE_COMPUTE` and `D3D12_COMMAND_LIST_TYPE_COPY` queues. They are not supported on video queues. Mapping changes are queue operations, not command list recordings. They are ordered with operations submitted to the same queue. Access from other queues requires [queue synchronization](synchronization.md#queue-compatibility).<!-- d3d12-review-inline:end:resources:TILED-mapping-runtime:3:authored:migration-499c7bd43c172ef6-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-mapping-runtime:5:authored:migration-8aecd354815bfa61-0 -->The debug layer diagnoses zero `NumResourceRegions`, zero `NumRanges`, zero `NumTiles` in an explicitly supplied region, mismatched stream totals, invalid range flags and out-of-bounds resource/heap ranges.<!-- d3d12-review-inline:end:resources:TILED-mapping-runtime:5:authored:migration-8aecd354815bfa61-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-mapping-runtime:6:authored:migration-e5609449534abdeb-0 -->**Diagnostic compatibility note:** The selected debug layer implementation rejects a null `pRangeTileCounts` when `NumRanges` is greater than one. That diagnostic is stricter than the supported one-tile-per-range default and does not make this usage invalid.<!-- d3d12-review-inline:end:resources:TILED-mapping-runtime:6:authored:migration-e5609449534abdeb-0 --></ins>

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

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:TILED-CopyTileMappings-contract:1 -->`pDstResource`<!-- d3d12-review-inline:end:resources:TILED-CopyTileMappings-contract:1 --></ins>

A pointer to the destination reserved resource.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CopyTileMappings-contract:3 -->`pDstRegionStartCoordinate`<!-- d3d12-review-inline:end:resources:TILED-CopyTileMappings-contract:3 --></ins>

A pointer to a [D3D12_TILED_RESOURCE_COORDINATE](resources.md#d3d12-tiled-resource-coordinate) structure that describes the starting coordinates of the destination reserved resource.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CopyTileMappings-contract:5 -->`pSrcResource`<!-- d3d12-review-inline:end:resources:TILED-CopyTileMappings-contract:5 --></ins>

A pointer to the source reserved resource.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CopyTileMappings-contract:7 -->`pSrcRegionStartCoordinate`<!-- d3d12-review-inline:end:resources:TILED-CopyTileMappings-contract:7 --></ins>

A pointer to a [D3D12_TILED_RESOURCE_COORDINATE](resources.md#d3d12-tiled-resource-coordinate) structure that describes the starting coordinates of the source reserved resource.

<ins><!-- d3d12-review-inline:begin:resources:TILED-CopyTileMappings-contract:9 -->`pRegionSize`<!-- d3d12-review-inline:end:resources:TILED-CopyTileMappings-contract:9 --></ins>

A pointer to a [D3D12_TILE_REGION_SIZE](resources.md#d3d12-tile-region-size) structure that describes the size of the reserved region.

`Flags`

One member of [D3D12_TILE_MAPPING_FLAGS](resources.md#d3d12-tile-mapping-flags).

#### Return values

None

#### Operation requirements

Use **CopyTileMappings** to copy the tile mappings from one reserved resource to another, either to duplicate a resource mapping, or to initialize a new mapping before modifying it using [UpdateTileMappings](resources.md#update-tile-mappings).

**CopyTileMappings** helps with tasks such as shifting mappings around within and across reserved resources, for example, scrolling tiles. The source and destination regions can overlap; the result of the copy in this situation is as if the source was saved to a temporary location and from there written to the destination.

The destination and the source regions must each entirely fit in their resource or behavior is undefined and the debug layer will emit an error.

<ins><!-- d3d12-review-inline:begin:resources:TILED-mapping-copy-context:0:authored:migration-46d20d2e90bfff19-0 -->`pRegionSize` describes both regions using the [common traversal rules](#tile-types). NULL mappings are copied as mappings; no tile contents are transferred. Existing destination mappings outside the region are unchanged, even when source mappings refer to a different heap. The supported flags and CPU/GPU lifetime/queue order requirements are the same as for [UpdateTileMappings](#update-tile-mappings).<!-- d3d12-review-inline:end:resources:TILED-mapping-copy-context:0:authored:migration-46d20d2e90bfff19-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:P-desc-members:1 -->One member of [`D3D12_RESOURCE_DIMENSION`](resources.md#resource-dimensions), specifying the dimensions of the resource (for example, `D3D12_RESOURCE_DIMENSION_TEXTURE1D`), or whether it is a buffer (`D3D12_RESOURCE_DIMENSION_BUFFER`).<!-- d3d12-review-inline:end:resources:P-desc-members:1 --></ins>

### `Alignment`

Specifies the alignment.

### `Width`

Specifies the <ins><!-- d3d12-review-inline:begin:resources:P-desc-members:5:modified:source-4e65ad04ae0e7877-0-0 -->buffer size in bytes or the texture width in texels. The value must be nonzero<!-- d3d12-review-inline:end:resources:P-desc-members:5:modified:source-4e65ad04ae0e7877-0-0 --></ins>.

### `Height`

Specifies the height of the resource.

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

<a id="buffer-description"></a>

### Buffer descriptions

*Height*, *DepthOrArraySize*, and *MipLevels* must be 1.

*Format* must be `DXGI_FORMAT_UNKNOWN`.

*SampleDesc.Count* must be 1 and *Quality* must be 0.

*Layout* must be `D3D12_TEXTURE_LAYOUT_ROW_MAJOR`, as buffer memory layouts are understood by applications and row-major texture data is commonly marshaled through buffers.

*Flags* must still be accurately filled out by applications for buffers, with minor exceptions. However, applications can use the most amount of capability support without concern about the efficiency impact on buffers. The flags field is meant to control properties related to textures.

<ins><!-- d3d12-review-inline:begin:resources:P-buffer-alignment:0:occurrence:66a38004fa5b-0 -->Without `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, *Alignment* must be<!-- d3d12-review-inline:end:resources:P-buffer-alignment:0:occurrence:66a38004fa5b-0 --></ins> 64KB (<ins><!-- d3d12-review-inline:begin:resources:P-buffer-alignment:0:occurrence:14571f24de39-1 -->`D3D12_DEFAULT_RESOURCE_PLACEMENT_ALIGNMENT`<!-- d3d12-review-inline:end:resources:P-buffer-alignment:0:occurrence:14571f24de39-1 --></ins>) or 0, which is effectively 64KB.

<a id="texture-description"></a>

### Texture descriptions

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:1591:modified:prose -->Textures arrange texels in a contiguous range of GPU virtual addresses. The physical backing need not be contiguous. Texture storage is optimized for rendering and sampling, and its size can vary by adapter. Applications must use [ID3D12Device::GetResourceAllocationInfo](resources.md#allocation-info) to determine the allocation size.<!-- d3d12-review-inline:end:resources:editor-20261218:1591:modified:prose --></ins>
TEXTURE1D, TEXTURE2D, and TEXTURE3D are not supported orthogonally on every format. See the use of `D3D12_FORMAT_SUPPORT1_TEXTURE1D`, `D3D12_FORMAT_SUPPORT1_TEXTURE2D`, and `D3D12_FORMAT_SUPPORT1_TEXTURE3D` in [`D3D12_FORMAT_SUPPORT1`](formats.md#d3d12-format-support1).

<ins><!-- d3d12-review-inline:begin:resources:P-texture-fields:1 -->*Width*, *Height*, and *DepthOrArraySize* must be between 1 and the maximum dimension supported for the particular feature level and texture dimension. However, exhaustion of GPU virtual address space, memory residency budget (see [IDXGIAdapter3::QueryVideoMemoryInfo](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi1_4/nf-dxgi1_4-idxgiadapter3-queryvideomemoryinfo)), and/or system memory may easily occur first. For compressed formats, these dimensions are logical texel dimensions rather than compressed block counts. The limits for each texture dimension are:<!-- d3d12-review-inline:end:resources:P-texture-fields:1 --></ins>

- <ins><!-- d3d12-review-inline:begin:resources:P-texture-fields:2 -->For TEXTURE1D:<!-- d3d12-review-inline:end:resources:P-texture-fields:2 --></ins>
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

<ins><!-- d3d12-review-inline:begin:resources:feature-level-fixed-texture-limits:0:authored:profile-restructure -->The following texture-dimension limits are fixed across all graphics feature levels. Cube-map faces use the Texture2D limit: at most 16384 texels in each dimension; the maximum 3D texture extent is 2048 texels per dimension.<!-- d3d12-review-inline:end:resources:feature-level-fixed-texture-limits:0:authored:profile-restructure --></ins>

```cpp
const UINT D3D12_REQ_TEXTURE1D_ARRAY_AXIS_DIMENSION = 2048;
const UINT D3D12_REQ_TEXTURE1D_U_DIMENSION = 16384;
const UINT D3D12_REQ_TEXTURE2D_ARRAY_AXIS_DIMENSION = 2048;
const UINT D3D12_REQ_TEXTURE2D_U_OR_V_DIMENSION = 16384;
const UINT D3D12_REQ_TEXTURE3D_U_V_OR_W_DIMENSION = 2048;
```

### Texture alignment

<ins><!-- d3d12-review-inline:begin:resources:P-texture-alignment:0 -->Without `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, *Alignment* may be<!-- d3d12-review-inline:end:resources:P-texture-alignment:0 --></ins> one of 0, 4KB, 64KB or 4MB.
If *Alignment* is set to 0, the runtime will use 4MB for MSAA textures and 64KB for everything else. The application may choose smaller alignments than these defaults for a couple of texture types when the texture is small. Textures with UNKNOWN layout and MSAA may be created with 64KB alignment (if they pass the small size restriction detailed below).

Textures with UNKNOWN layout without MSAA and without render-target nor depth-stencil flags may be created with 4KB Alignment (again, passing the small size restriction).

Applications can create smaller aligned resources when the estimated size of the most-detailed mip level is a total of the larger alignment restriction or less. The runtime will use an architecture-independent mechanism of size-estimation, that mimics the way standard swizzle and D3D12 tiled resources are sized. However, the tile sizes will be of the smaller alignment restriction for such calculations. Using the non-render-target and non-depth-stencil texture as an example, the runtime will assume near-equilateral tile shapes of 4KB, and calculate the number of tiles needed for the most-detailed mip level. If the number of tiles is equal to or less than 16, then the application can create a 4KB aligned resource. So, a mipped tex2d array of any array size and any number of mip levels can be 4KB, as long as the width and height are small enough for the particular format and MSAA.

<ins><!-- d3d12-review-inline:begin:resources:P-tight-link:0:authored:migration-40f5303a43e6f339-0 -->Tight alignment allocation rules and alignment floors are defined in [Tight resource alignment](resources.md#tight-alignment).<!-- d3d12-review-inline:end:resources:P-tight-link:0:authored:migration-40f5303a43e6f339-0 --></ins>

### Mip levels

*MipLevels* may be 0, or 1 to the maximum mip levels supported by <ins><!-- d3d12-review-inline:begin:resources:P-mips:0:modified:migration-2f955e72607b7b58-0 -->the spatial dimensions (*Width*, *Height*, and, for 3D textures, *DepthOrArraySize*)<!-- d3d12-review-inline:end:resources:P-mips:0:modified:migration-2f955e72607b7b58-0 --></ins>. When 0 is used, the API will automatically calculate the maximum mip levels supported and use that. But, some resource and heap properties preclude mip levels, so the app must specify the value as 1.
Refer to the <ins><!-- d3d12-review-inline:begin:resources:P-mips:0:occurrence:0ef4d4acb773-0 -->`D3D12_FORMAT_SUPPORT1_MIP`<!-- d3d12-review-inline:end:resources:P-mips:0:occurrence:0ef4d4acb773-0 --></ins> field of [`D3D12_FORMAT_SUPPORT1`](formats.md#d3d12-format-support1) for per-format restrictions. MSAA resources, textures with <ins><!-- d3d12-review-inline:begin:resources:P-mips:0:occurrence:8a95e8790c0f-1 -->`D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER`<!-- d3d12-review-inline:end:resources:P-mips:0:occurrence:8a95e8790c0f-1 --></ins>, and heaps with <ins><!-- d3d12-review-inline:begin:resources:P-mips:0:occurrence:c63ba8baaf90-2 -->`D3D12_HEAP_FLAG_ALLOW_DISPLAY`<!-- d3d12-review-inline:end:resources:P-mips:0:occurrence:c63ba8baaf90-2 --></ins> <ins><!-- d3d12-review-inline:begin:resources:P-mips:0:modified:migration-9ec5aa6bdce879ed-4 -->all require *MipLevels* to be 1<!-- d3d12-review-inline:end:resources:P-mips:0:modified:migration-9ec5aa6bdce879ed-4 --></ins>.

### Format and multisampling

*Format* must be a valid format supported at the feature level of the device.

A *SampleDesc.Count* greater than 1 and/or non-zero *Quality* are only supported for TEXTURE2D and when either <ins><!-- d3d12-review-inline:begin:resources:P-format-samples:1:occurrence:84f82a1a1f45-0 -->`D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`<!-- d3d12-review-inline:end:resources:P-format-samples:1:occurrence:84f82a1a1f45-0 --></ins> or <ins><!-- d3d12-review-inline:begin:resources:P-format-samples:1:occurrence:f108e0450f2f-1 -->`D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`<!-- d3d12-review-inline:end:resources:P-format-samples:1:occurrence:f108e0450f2f-1 --></ins> are set.
<ins><!-- d3d12-review-inline:begin:resources:P-format-samples:1:occurrence:2d20f0640bab-2 -->For these multisampled resources, the following are unsupported:<!-- d3d12-review-inline:end:resources:P-format-samples:1:occurrence:2d20f0640bab-2 --></ins>

- <ins><!-- d3d12-review-inline:begin:resources:P-format-samples:2:occurrence:d1c17bf498ce-0 -->`D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`,<!-- d3d12-review-inline:end:resources:P-format-samples:2:occurrence:d1c17bf498ce-0 --></ins>
- <ins><!-- d3d12-review-inline:begin:resources:depth-uav621:0:modified:samples -->`D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` with `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` or without [writable-MSAA texture support](#writable-msaa),<!-- d3d12-review-inline:end:resources:depth-uav621:0:modified:samples --></ins>
- <ins><!-- d3d12-review-inline:begin:resources:P-format-samples:2:occurrence:8c74138f9f00-2 -->`D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS`,<!-- d3d12-review-inline:end:resources:P-format-samples:2:occurrence:8c74138f9f00-2 --></ins>
- <ins><!-- d3d12-review-inline:begin:resources:P-format-samples:2:occurrence:5fbea469b2b7-3 -->`D3D12_HEAP_FLAG_ALLOW_DISPLAY`<!-- d3d12-review-inline:end:resources:P-format-samples:2:occurrence:5fbea469b2b7-3 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:P-desc1:0:authored:migration-4c46d556e8b714bc-0 -->`D3D12_RESOURCE_DESC1` retains the fields and constraints of [`D3D12_RESOURCE_DESC`](#resource-description) and adds `SamplerFeedbackMipRegion`. The `Width`, `Height`, and `Depth` of `D3D12_MIP_REGION` describe the sampler feedback mip region, not the resource's dimensions.<!-- d3d12-review-inline:end:resources:P-desc1:0:authored:migration-4c46d556e8b714bc-0 --></ins>

<a id="sampler-feedback-resources"></a>

### Sampler feedback maps

Each texel of a feedback map corresponds to a **mip region** of the paired texture.

Each <ins><!-- d3d12-review-inline:begin:resources:P-feedback-region-dimensions:0:modified:source-65a3a613e2c43f4e-0-0 -->of the Width and Height fields of a 2D sampler feedback<!-- d3d12-review-inline:end:resources:P-feedback-region-dimensions:0:modified:source-65a3a613e2c43f4e-0-0 --></ins> mip region is
* a power-of-two number
* greater than or equal to 4
* less than or equal to half of the dimension of the most detailed mip of the paired texture.

<ins><!-- d3d12-review-inline:begin:resources:P-feedback-region-depth:0 -->For 2D sampler feedback resources,<!-- d3d12-review-inline:end:resources:P-feedback-region-depth:0 --></ins> applications always <ins><!-- d3d12-review-inline:begin:resources:P-feedback-region-depth:0:modified:migration-85cb48169bf0fd63-1 -->set `Depth`<!-- d3d12-review-inline:end:resources:P-feedback-region-depth:0:modified:migration-85cb48169bf0fd63-1 --></ins> to 0, or equivalently to 1 when sampler feedback is used.

<ins><!-- d3d12-review-inline:begin:resources:P-feedback-nonmap:0:authored:migration-8c2997e76fe6cbff-0 -->For a non-feedback texture, `SamplerFeedbackMipRegion` is zero. Creating opaque sampler feedback maps requires `D3D12_FEATURE_DATA_D3D12_OPTIONS7::SamplerFeedbackTier` other than `D3D12_SAMPLER_FEEDBACK_TIER_NOT_SUPPORTED`.<!-- d3d12-review-inline:end:resources:P-feedback-nonmap:0:authored:migration-8c2997e76fe6cbff-0 --></ins>

Feedback maps can be committed or placed resources.

Feedback maps cannot themselves be tiled (reserved) resources.

<ins><!-- d3d12-review-inline:begin:resources:P-feedback-properties:2:modified:migration-7b5ba36c7100af52-0 -->Their dimension is `D3D12_RESOURCE_DIMENSION_TEXTURE2D`.<!-- d3d12-review-inline:end:resources:P-feedback-properties:2:modified:migration-7b5ba36c7100af52-0 --></ins>

Their width and height come from the paired resource.

They have a mip count which matches the resource with which they are paired.

They have an array size which matches the resource with which they are paired.

Their format is `DXGI_FORMAT_SAMPLER_FEEDBACK_MIN_MIP_OPAQUE` or `DXGI_FORMAT_SAMPLER_FEEDBACK_MIP_REGION_USED_OPAQUE`.

They are single-sampled; that is to say, they have sample count 1. They have sample quality 0.

Their layout is `D3D12_TEXTURE_LAYOUT_UNKNOWN`. The hardware implementation decides their layout.

They are created with the flag `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS`.

<ins><!-- d3d12-review-inline:begin:resources:sf-simultaneous-access:0:modified:flag-name -->They may also use `D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS`; their [legacy resource states and promotion/decay](synchronization.md#sampler-feedback-states) follow the ordinary rules.<!-- d3d12-review-inline:end:resources:sf-simultaneous-access:0:modified:flag-name --></ins>

<ins><!-- d3d12-review-inline:begin:resources:P-feedback-link:0:authored:migration-d1c77d27f7f16797-0 -->See [feedback map interpretation and updating](common-shader-internals.md#feedback-map-interpretation), [feedback UAV creation](binding.md#create-sampler-feedback-uav), and [copy, clear and transcoding](resource-operations.md#feedback-transcoding).<!-- d3d12-review-inline:end:resources:P-feedback-link:0:authored:migration-d1c77d27f7f16797-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:layout621:0:authored:desc -->The members through `SamplerFeedbackMipRegion` follow [`D3D12_RESOURCE_DESC1`](#extended-description). When `Layout` is [`D3D12_TEXTURE_LAYOUT_GUID`](#texture-layout-guid), `LayoutGuid` identifies the storage layout. For other layouts, `LayoutGuid` should be `D3D12_GUID_TEXTURE_LAYOUT_NULL` (all zeros).<!-- d3d12-review-inline:end:resources:layout621:0:authored:desc --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_NONE:0 -->No options are specified.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_NONE:0 --></ins>

### D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET:0 -->Allows a render target view to be created for the resource; and also enables the resource to transition into the state of [`D3D12_RESOURCE_STATE_RENDER_TARGET`](synchronization.md#d3d12-resource-states). Some adapter architectures allocate extra memory for textures with this flag to reduce the effective bandwidth during common rendering. This characteristic may not be beneficial for textures that are never rendered to, nor is it available for textures compressed with BC formats. Your application should avoid setting this flag when rendering will never occur.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET:0 --></ins>

<!-- d3d12-review-alert:begin:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET:1:modified:migration-fd98464180f2759b-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The following restrictions and interactions apply:
> - Either the texture format must support render target capabilities at the current feature level. Or, when the format is a typeless format, a format within the same typeless group must support render target capabilities at the current feature level.
> - Can't be set in conjunction with textures that have [`D3D12_TEXTURE_LAYOUT_ROW_MAJOR`](resources.md#texture-layout) when [`D3D12_FEATURE_DATA_D3D12_OPTIONS::CrossAdapterRowMajorTextureSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) is `FALSE`, nor in conjunction with textures that have [`D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`](resources.md#texture-layout) when [`D3D12_FEATURE_DATA_D3D12_OPTIONS::StandardSwizzle64KBSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) is `FALSE`.
> - Can't be used with 4KB alignment without `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`, nor usage with heaps that have [`D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES`](resources.md#heap-flags).

<!-- d3d12-review-alert:end:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET:1:modified:migration-fd98464180f2759b-0 -->

### D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL:0 -->Allows a depth stencil view to be created for the resource, as well as enables the resource to transition into the state of [`D3D12_RESOURCE_STATE_DEPTH_WRITE`](synchronization.md#d3d12-resource-states) and/or `D3D12_RESOURCE_STATE_DEPTH_READ`. Most adapter architectures allocate extra memory for textures with this flag to reduce the effective bandwidth, and maximize optimizations for early depth-test. Your application should avoid setting this flag when depth operations will never occur.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL:0 --></ins>

<!-- d3d12-review-alert:begin:resources:depth-uav621:0:modified:depth-flags -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The following restrictions and interactions apply:
> - Either the texture format must support depth stencil capabilities at the current feature level. Or, when the format is a typeless format, a format within the same typeless group must support depth stencil capabilities at the current feature level.
> - Can't be used with [`D3D12_RESOURCE_DIMENSION_BUFFER`](resources.md#resource-dimensions), 4KB alignment without `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`, `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS`, [`D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`](resources.md#texture-layout), `D3D12_TEXTURE_LAYOUT_ROW_MAJOR`, nor used with heaps that have [`D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES`](resources.md#heap-flags) or `D3D12_HEAP_FLAG_ALLOW_DISPLAY`.
> - Precludes usage of [WriteToSubresource](#resource-write-to-subresource) and [ReadFromSubresource](#resource-read-from-subresource).
> - See the [CopyTextureRegion depth/stencil requirements](resource-operations.md#copytextureregion) for region copies, including the capability-qualified exceptions to baseline whole-subresource copying, and the [full/partial depth pattern consistency rules](rasterization.md#sample-copy-depthstencil-full-subresource).

<!-- d3d12-review-alert:end:resources:depth-uav621:0:modified:depth-flags -->

<a id="depth-uav-resources"></a>

#### Unordered access to depth/stencil textures

<ins><!-- d3d12-review-inline:begin:resources:depth-uav621:0:authored:resource -->The application may combine `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` and `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` only if [`UAVOfDepthStencilSupported`](formats.md#depth-uav-support) is `TRUE` and `SampleDesc.Count` is 1. The combination is invalid for `DXGI_FORMAT_D24_UNORM_S8_UINT` and its typeless parent `DXGI_FORMAT_R24G8_TYPELESS`.<!-- d3d12-review-inline:end:resources:depth-uav621:0:authored:resource --></ins>

<ins><!-- d3d12-review-inline:begin:resources:depth-uav621:0:authored:depth-only -->For example, subject to the [format casting rules](formats.md#casting), a 1D or 2D texture can have a `DXGI_FORMAT_D16_UNORM` DSV and a `DXGI_FORMAT_R16_UNORM` [UAV](binding.md#texture-uav), or a `DXGI_FORMAT_D32_FLOAT` DSV and a `DXGI_FORMAT_R32_FLOAT` UAV.<!-- d3d12-review-inline:end:resources:depth-uav621:0:authored:depth-only --></ins>

<ins><!-- d3d12-review-inline:begin:resources:d32s8:0:authored:route -->For `DXGI_FORMAT_D32_FLOAT_S8X24_UINT`, [`D32S8Interleaved`](formats.md#d32s8-uavs) determines whether one UAV covers both planes or each plane has a separate UAV.<!-- d3d12-review-inline:end:resources:d32s8:0:authored:route --></ins>

### D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS:0 -->Allows an unordered access view to be created for the resource, as well as enables the resource to transition into the state of [`D3D12_RESOURCE_STATE_UNORDERED_ACCESS`](synchronization.md#d3d12-resource-states). Some adapter architectures must resort to less efficient texture layouts in order to provide this functionality. If a texture is rarely used for unordered access, then it might be worth having two textures around and copying between them. One texture would have this flag, while the other wouldn't. Your application should avoid setting this flag when unordered access operations will never occur.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS:0 --></ins>

<!-- d3d12-review-alert:begin:resources:depth-uav621:0:modified:uav-flags -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The following restrictions and interactions apply:
> - For a texture with `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`, apply the [depth/stencil UAV requirements](#depth-uav-resources). Otherwise, the texture format or, for a typeless texture, a format in its typeless group must support unordered access at the current feature level.
> - Can't be set in conjunction with textures that have [`D3D12_TEXTURE_LAYOUT_ROW_MAJOR`](resources.md#texture-layout) when [`D3D12_FEATURE_DATA_D3D12_OPTIONS::CrossAdapterRowMajorTextureSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) is `FALSE`, nor in conjunction with textures that have [`D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`](resources.md#texture-layout) when [`D3D12_FEATURE_DATA_D3D12_OPTIONS::StandardSwizzle64KBSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) is `FALSE`, nor when the feature level is less than 11_0.
> - Use with MSAA textures requires [writable-MSAA texture support](#writable-msaa).

<!-- d3d12-review-alert:end:resources:depth-uav621:0:modified:uav-flags -->

### D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE:0 -->Disallows a shader resource view from being created for the resource, as well as disables the resource from transitioning into the state of [`D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`](synchronization.md#d3d12-resource-states) or `D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE`. Some adapter architectures gain bandwidth capacity for depth stencil textures when shader resource views are precluded. If a texture is rarely used for shader resources, then it might be worth having two textures around and copying between them. One texture would have this flag, while the other wouldn't. Your application should set this flag when depth stencil textures will never be used from shader resource views.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE:0 --></ins>

<!-- d3d12-review-alert:begin:resources:CONST-D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE:1:modified:migration-54160e5d8371f35d-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The following restrictions and interactions apply:
> - Must be used with `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`.

<!-- d3d12-review-alert:end:resources:CONST-D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE:1:modified:migration-54160e5d8371f35d-0 -->

### D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER:0 -->Allows the resource to be used for cross-adapter data, as well as those features enabled by `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS`. Cross-adapter resources commonly preclude techniques that reduce effective texture bandwidth during usage, and some adapter architectures might require different caching behavior. Your application should avoid setting this flag when the resource data will never be used with another adapter.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER:0 --></ins>

<!-- d3d12-review-alert:begin:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER:1:modified:migration-f3f1154bc4ebeb4e-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The following restrictions and interactions apply:
> - Must be used with heaps that have [`D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`](resources.md#heap-flags).
> - Can't be used with heaps that have [`D3D12_HEAP_FLAG_ALLOW_DISPLAY`](resources.md#heap-flags).

<!-- d3d12-review-alert:end:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER:1:modified:migration-f3f1154bc4ebeb4e-0 -->

### D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS:0 -->Allows a resource to be simultaneously accessed by multiple different queues, devices, or processes (for example, allows a resource to be used with [ResourceBarrier](synchronization.md#legacy-resource-barrier) transitions performed in more than one command list executing at the same time). Simultaneous access allows multiple readers and one writer, as long as the writer doesn't concurrently modify the texels that other readers are accessing. Some adapter architectures can't leverage techniques to reduce effective texture bandwidth during usage.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS:0 --></ins>

However, your application should avoid setting this flag when multiple readers are not required during frequent, non-overlapping writes to textures. Use of this flag can compromise resource fences to perform waits, and prevent any compression being used with a resource.

<!-- d3d12-review-alert:begin:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS:2:modified:migration-e008cb6ffe54c963-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The following restrictions and interactions apply:
> - Can't be used with [`D3D12_RESOURCE_DIMENSION_BUFFER`](resources.md#resource-dimensions); but buffers always have the properties represented by this flag.
> - Can't be used with MSAA textures.
> - Can't be used with `D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`.

<!-- d3d12-review-alert:end:resources:CONST-D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS:2:modified:migration-e008cb6ffe54c963-0 -->

### D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY:0:modified:migration-4ab3cf075e2386bc-0 -->Specifies<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY:0:modified:migration-4ab3cf075e2386bc-0 --></ins> that this resource may be used only as a decode reference frame. It may be written to or read only by the video decode operation.

[`D3D12_VIDEO_DECODE_TIER_1`](video-decode.md#d3d12-video-decode-tier) and [`D3D12_VIDEO_DECODE_TIER_2`](video-decode.md#d3d12-video-decode-tier) may report [`D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_REFERENCE_ONLY_ALLOCATIONS_REQUIRED`](video-decode.md#d3d12-video-decode-configuration-flags) in the [`D3D12_FEATURE_DATA_VIDEO_DECODE_SUPPORT`](video-decode.md#d3d12-feature-data-video-decode-support) structure configuration flag. If that happens, then your application must allocate reference frames with the <ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY:1 -->`D3D12_RESOURCE_FLAGS::D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY`<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY:1 --></ins> resource flag.

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY:2 -->[`D3D12_VIDEO_DECODE_TIER_3`](video-decode.md#d3d12-video-decode-tier) must not set the [`D3D12_VIDEO_DECODE_CONFIGURATION_FLAG_REFERENCE_ONLY_ALLOCATIONS_REQUIRED`](video-decode.md#d3d12-video-decode-configuration-flags) configuration flag, and must not require the use of this resource flag.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY:2 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:D157-decode-reference-allocations:0:authored:migration-e3eb1cad21761787-0 -->See [video decode capabilities and reference resources](video-decode.md#decode-capabilities) and [reference-only copy restrictions](resource-operations.md#reference-only-copy-restrictions).<!-- d3d12-review-inline:end:resources:D157-decode-reference-allocations:0:authored:migration-e3eb1cad21761787-0 --></ins>

### D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY:0 -->Specifies that this resource may be used only as an encode reference frame. It may be written to or read only by the video encode operation.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:D162-encoding-resources-forward:0:authored:migration-ea0052c74ba29839-0 -->Encoding's [readable reconstructed-picture contract](video-encoding-controls.md#control-readable-reconstruction) permits ordinary reconstructed/DPB textures when the supported encoding tuple reports readable-layout support. The reference-only path is also supported. See [full/downscaled DPB allocations](video-encoding-controls.md#family-lowerresolution-2pass).<!-- d3d12-review-inline:end:resources:D162-encoding-resources-forward:0:authored:migration-ea0052c74ba29839-0 --></ins>

### D3D12_RESOURCE_FLAG_RAYTRACING_ACCELERATION_STRUCTURE

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_RESOURCE_FLAG_RAYTRACING_ACCELERATION_STRUCTURE:0 -->Requires the DirectX Agility SDK 1.608.0 or later. Indicates that a buffer is to be used as a raytracing acceleration structure. When using D3D12 Enhanced Barriers, this flag serves as a replacement for `D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE`, since buffers have no layout in the enhanced barrier model. Requires `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` to be set.<!-- d3d12-review-inline:end:resources:CONST-D3D12_RESOURCE_FLAG_RAYTRACING_ACCELERATION_STRUCTURE:0 --></ins>

<a id="video-process-3dlut-only"></a>

### D3D12_RESOURCE_FLAG_VIDEO_PROCESS_3DLUT_ONLY

<ins><!-- d3d12-review-inline:begin:resources:video-lut621:0:authored:cube -->The application must set this flag for the [3D lookup table](video-processing.md#d3d12-video-process-transform-lut) used by `ProcessFrames2`. The resource must be a Texture3D with equal `Width`, `Height` and `DepthOrArraySize`. Each edge must be 17, 33, 45 or 65 texels. Resource creation returns `E_INVALIDARG` for any other dimension or size.<!-- d3d12-review-inline:end:resources:video-lut621:0:authored:cube --></ins>

<ins><!-- d3d12-review-inline:begin:resources:video-lut621:1:authored:cube-cost -->A transition after writing the cube can incur a conversion cost. When possible, generate or load the cube ahead of use. See [lookup table allocation and layout](#video-lut-driver).<!-- d3d12-review-inline:end:resources:video-lut621:1:authored:cube-cost --></ins>

<a id="video-process-1dlut-only"></a>

### D3D12_RESOURCE_FLAG_VIDEO_PROCESS_1DLUT_ONLY

<ins><!-- d3d12-review-inline:begin:resources:video-lut621:2:authored:table -->The application must set this flag for the [1D lookup table](video-processing.md#d3d12-video-process-transform-lut) supplied in `p1DLUTtransform`. Resource creation returns `E_INVALIDARG` unless the resource is a Texture1D. The [LUT support query](video-processing.md#d3d12-video-process-lut-support) reports the required table width.<!-- d3d12-review-inline:end:resources:video-lut621:2:authored:table --></ins>

<ins><!-- d3d12-review-inline:begin:resources:video-lut621:3:authored:table-cost -->When possible, generate or load the table ahead of use because a transition after a write can incur a [layout conversion cost](#video-lut-driver).<!-- d3d12-review-inline:end:resources:video-lut621:3:authored:table-cost --></ins>

### D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT

<ins><!-- d3d12-review-inline:begin:resources:P-tight-flag:0:authored:migration-50dfd321f3cbafa6-0 -->`D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT` selects the [tight alignment allocation contract](resources.md#tight-alignment). The device must report support before the flag can be used.<!-- d3d12-review-inline:end:resources:P-tight-flag:0:authored:migration-50dfd321f3cbafa6-0 --></ins>

<a id="writable-msaa"></a>

### Writable multisampled textures

<ins><!-- d3d12-review-inline:begin:resources:depth-uav621:0:modified:writable-msaa -->When [`WriteableMSAATexturesSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options14) is true, multisampled render targets can be created with `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS`. Such resources also require `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`.<!-- d3d12-review-inline:end:resources:depth-uav621:0:modified:writable-msaa --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:R-navigation:1:authored:migration-ec42a27b86dae5b4-0 -->A resource's storage layout is distinct from its current [legacy state](synchronization.md#legacy-states) or [enhanced barrier layout](synchronization.md#layout-transitions).<!-- d3d12-review-inline:end:resources:R-navigation:1:authored:migration-ec42a27b86dae5b4-0 --></ins>

### D3D12_TEXTURE_LAYOUT_UNKNOWN

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_UNKNOWN:0 -->Indicates that the layout is unknown, and is likely adapter-dependent.<!-- d3d12-review-inline:end:resources:CONST-D3D12_TEXTURE_LAYOUT_UNKNOWN:0 --></ins>

During creation, the driver chooses the most efficient layout based on other resource properties, especially resource size and flags.

Prefer this choice unless certain functionality is required from another texture layout.

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_UNKNOWN:3 -->Zero-copy texture upload optimizations exist for UMA architectures; see [ID3D12Resource::WriteToSubresource](#resource-write-to-subresource).<!-- d3d12-review-inline:end:resources:CONST-D3D12_TEXTURE_LAYOUT_UNKNOWN:3 --></ins>

### D3D12_TEXTURE_LAYOUT_ROW_MAJOR

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_ROW_MAJOR:0 -->Indicates that data for the texture is stored in row-major order (sometimes called "pitch-linear order").<!-- d3d12-review-inline:end:resources:CONST-D3D12_TEXTURE_LAYOUT_ROW_MAJOR:0 --></ins>

This texture layout locates consecutive texels of a row contiguously in memory, before the texels of the next row.

Similarly, consecutive texels of a particular depth or array slice are contiguous in memory before the texels of the next depth or array slice.

Padding may exist between rows and between depth or array slices to align collections of data.

A stride is the distance in memory between rows, depth, or array slices; and it includes any padding.

This texture layout enables sharing of the texture data between multiple adapters, when other layouts aren't available.

<!-- d3d12-review-alert:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_ROW_MAJOR:6:modified:migration-eaf049cfa0179cb5-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> Many restrictions apply, because this layout is generally not efficient for extensive usage:
> - The locality of nearby texels is not rotationally invariant.
> - Only the following texture properties are supported:
>     - [D3D12_RESOURCE_DIMENSION_TEXTURE2D](resources.md#resource-dimensions).
>     - A single mip level.
>     - A single array slice.
>     - 64KB alignment.
>     - Non-MSAA.
>     - No [`D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`](resources.md#resource-flags).
>     - The format cannot be a YUV format.
> - The texture must be created on a heap with [`D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`](resources.md#heap-flags).

<!-- d3d12-review-alert:end:resources:CONST-D3D12_TEXTURE_LAYOUT_ROW_MAJOR:6:modified:migration-eaf049cfa0179cb5-0 -->

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_ROW_MAJOR:7 -->Buffers are created with [`D3D12_TEXTURE_LAYOUT_ROW_MAJOR`](resources.md#texture-layout), because row-major texture data can be located in them without creating a texture object.<!-- d3d12-review-inline:end:resources:CONST-D3D12_TEXTURE_LAYOUT_ROW_MAJOR:7 --></ins>

This is commonly used for uploading or reading back texture data, especially for discrete/NUMA adapters.

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_ROW_MAJOR:9 -->However, `D3D12_TEXTURE_LAYOUT_ROW_MAJOR` can also be used when marshaling texture data between GPUs or adapters.<!-- d3d12-review-inline:end:resources:CONST-D3D12_TEXTURE_LAYOUT_ROW_MAJOR:9 --></ins>



### D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE:0 -->Indicates that the layout within 64KB tiles and tail mip packing is up to the driver.<!-- d3d12-review-inline:end:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE:1:modified:migration-6ce3095ee9e6800c-0 -->There is no standard swizzle pattern.<!-- d3d12-review-inline:end:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE:1:modified:migration-6ce3095ee9e6800c-0 --></ins>

This texture layout is arranged into contiguous 64KB regions, also known as tiles, containing near equilateral amount of consecutive number of texels along each dimension.

Tiles are arranged in row-major order.

While there is no padding between tiles, there are typically unused texels within the last tile in each dimension.

The layout of texels within the tile is undefined.

Each subresource immediately follows where the previous subresource ends, and the subresource order follows the same sequence as subresource ordinals.

However, tail mip packing is adapter-specific.

For more details, see tiled resource tier and [ID3D12Device::GetResourceTiling](#get-resource-tiling).

This texture layout enables partially resident or sparse texture scenarios when used together with virtual memory page mapping functionality.

This texture layout must be used together with [ID3D12Device::CreateReservedResource](#create-reserved-resource) to enable the usage of [ID3D12CommandQueue::UpdateTileMappings](#update-tile-mappings).

<!-- d3d12-review-alert:begin:resources:editor-recheck-20261218:1883:modified:prose -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> Some restrictions apply to textures with this layout:
> - The adapter must support [`D3D12_TILED_RESOURCES_TIER`](#d3d12-tiled-resources-tier) 1 or greater.
> - 64KB alignment must be used.
> - [`D3D12_RESOURCE_DIMENSION_TEXTURE1D`](resources.md#resource-dimensions) is not supported, nor are all formats.
> - For `D3D12_RESOURCE_DIMENSION_TEXTURE3D`, see [Tier 3 and the read-only volume exception](#tiled-tiers).

<!-- d3d12-review-alert:end:resources:editor-recheck-20261218:1883:modified:prose -->

### D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE:0 -->Indicates that a default texture uses the standardized swizzle pattern.<!-- d3d12-review-inline:end:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE:0 --></ins>

This texture layout is arranged the same way that <ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE:1 -->`D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE`<!-- d3d12-review-inline:end:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE:1 --></ins> is, except that the layout of texels within the tile is defined. Tail mip packing is adapter-specific.

This texture layout enables optimizations when marshaling data between multiple adapters or between the CPU and GPU.

The amount of copying can be reduced when multiple components understand the texture memory layout.

This layout is generally more efficient for extensive usage than row-major layout, due to the rotationally invariant locality of neighboring texels.

This layout can typically only be used with adapters that support standard swizzle, but exceptions exist for cross-adapter shared heaps.

<!-- d3d12-review-alert:begin:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE:6:modified:migration-bdfd36cb4a21ce6f-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The restrictions for this layout are that the following aren't supported:
> - [`D3D12_RESOURCE_DIMENSION_TEXTURE1D`](resources.md#resource-dimensions)
> - Multi-sample anti-aliasing (MSAA)
> - [`D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`](resources.md#resource-flags)
> - Formats within the [`DXGI_FORMAT_R32G32B32_TYPELESS`](formats.md#dxgi-format) group

<!-- d3d12-review-alert:end:resources:CONST-D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE:6:modified:migration-bdfd36cb4a21ce6f-0 -->

<a id="texture-layout-guid"></a>

### D3D12_TEXTURE_LAYOUT_GUID

<ins><!-- d3d12-review-inline:begin:resources:layout621:1:authored:selection -->To select a layout, [enumerate the GUIDs](#get-texture-layout-count) that meet the texture’s requirements or [check support](#guid-texture-support) for a known GUID. Set `LayoutGuid` in [`D3D12_RESOURCE_DESC2`](#resource-desc2) to the chosen GUID before querying allocation requirements or creating the texture.<!-- d3d12-review-inline:end:resources:layout621:1:authored:selection --></ins>

<ins><!-- d3d12-review-inline:begin:resources:layout621:2:authored:sharing -->D3D12 defines public layout GUIDs. Vendors define private GUIDs, which must differ from the public GUIDs. A private GUID can have different meanings across vendors. See [sharing GUID layouts across adapters](sharing-and-interoperability.md#cross-adapter-guid-layouts).<!-- d3d12-review-inline:end:resources:layout621:2:authored:sharing --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:layout621:3:authored:public -->This row-major layout requires a 2D texture with `MipLevels` and `DepthOrArraySize` both set to 1, a sample count of 1 and sample quality 0. `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` is prohibited. Without [tight alignment](#tight-alignment), specify 0 or 64 KiB for `Alignment`.<!-- d3d12-review-inline:end:resources:layout621:3:authored:public --></ins>

<ins><!-- d3d12-review-inline:begin:resources:layout621:4:authored:planes -->Unlike `D3D12_TEXTURE_LAYOUT_ROW_MAJOR`, this layout can support packed and planar YUV formats. Each plane’s height after subsampling must be a multiple of `D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_HEIGHT_ALIGNMENT` (4 rows). The implementation rounds each row pitch up to a multiple of `D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_PITCH_ALIGNMENT` (256 bytes). For planar formats, it rounds each plane’s size up to a multiple of `D3D12_GUID_TEXTURE_LAYOUT_ROW_MAJOR_PLANE_ALIGNMENT` (4096 bytes). The planes occupy one allocation, with the chroma plane immediately after the padded luma plane.<!-- d3d12-review-inline:end:resources:layout621:4:authored:planes --></ins>

## GUID layout discovery

<a id="guid-texture-support"></a>

### D3D12_FEATURE_DATA_GUID_TEXTURE_LAYOUT

<ins><!-- d3d12-review-inline:begin:resources:layout621:5:authored:query -->Use `D3D12_FEATURE_GUID_TEXTURE_LAYOUT` with [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).<!-- d3d12-review-inline:end:resources:layout621:5:authored:query --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:layout621:6:authored:pDesc -->Input. Points to the texture description and layout GUID to test. Pass null to query only the device tier.<!-- d3d12-review-inline:end:resources:layout621:6:authored:pDesc --></ins>

`Support1`

<ins><!-- d3d12-review-inline:begin:resources:layout621:7:authored:Support1 -->Output. [Format support flags](formats.md#d3d12-format-support1) for the description. Valid only when `GuidSupported` is true.<!-- d3d12-review-inline:end:resources:layout621:7:authored:Support1 --></ins>

`Support2`

<ins><!-- d3d12-review-inline:begin:resources:layout621:8:authored:Support2 -->Output. [Additional format support flags](formats.md#d3d12-format-support2) for the description. Valid only when `GuidSupported` is true.<!-- d3d12-review-inline:end:resources:layout621:8:authored:Support2 --></ins>

`GuidTextureLayoutTier`

<ins><!-- d3d12-review-inline:begin:resources:layout621:9:authored:GuidTextureLayoutTier -->Output. `D3D12_GUID_TEXTURE_LAYOUT_TIER_NOT_SUPPORTED` indicates no support. `D3D12_GUID_TEXTURE_LAYOUT_TIER_1` supports GUID selection. Support for each public or private GUID is reported separately.<!-- d3d12-review-inline:end:resources:layout621:9:authored:GuidTextureLayoutTier --></ins>

`GuidSupported`

<ins><!-- d3d12-review-inline:begin:resources:layout621:10:authored:GuidSupported -->Output. True if the device supports the GUID for the specified texture. False if the tier is unsupported, `pDesc` is null or `LayoutGuid` is `D3D12_GUID_TEXTURE_LAYOUT_NULL`.<!-- d3d12-review-inline:end:resources:layout621:10:authored:GuidSupported --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:layout621:11:authored:Desc -->Describe the texture with `Layout` set to `D3D12_TEXTURE_LAYOUT_GUID`. `LayoutGuid` can be `D3D12_GUID_TEXTURE_LAYOUT_NULL` during enumeration.<!-- d3d12-review-inline:end:resources:layout621:11:authored:Desc --></ins>

`Support1`

<ins><!-- d3d12-review-inline:begin:resources:layout621:12:authored:Support1 -->Required [format capabilities](formats.md#d3d12-format-support1). A matching layout must provide all capabilities requested in both masks.<!-- d3d12-review-inline:end:resources:layout621:12:authored:Support1 --></ins>

`Support2`

<ins><!-- d3d12-review-inline:begin:resources:layout621:13:authored:Support2 -->Required [additional capabilities](formats.md#d3d12-format-support2).<!-- d3d12-review-inline:end:resources:layout621:13:authored:Support2 --></ins>

`Flags`

<ins><!-- d3d12-review-inline:begin:resources:layout621:14:authored:Flags -->Set to `D3D12_TEXTURE_LAYOUT_FILTER_FLAG_NONE`.<!-- d3d12-review-inline:end:resources:layout621:14:authored:Flags --></ins>

<a id="get-texture-layout-count"></a>

### ID3D12Device16::GetTextureLayoutCount

#### Declaration

```cpp
HRESULT GetTextureLayoutCount(
    const D3D12_TEXTURE_LAYOUT_FILTER* pFilter,
    UINT* pNumGuids);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resources:layout621:15:authored:count -->Counts the supported texture layouts that match the requested texture and capabilities.<!-- d3d12-review-inline:end:resources:layout621:15:authored:count --></ins>

#### Parameters

`pFilter`

<ins><!-- d3d12-review-inline:begin:resources:layout621:16:authored:pFilter -->Required input. The [filter](#texture-layout-filter) to apply.<!-- d3d12-review-inline:end:resources:layout621:16:authored:pFilter --></ins>

`pNumGuids`

<ins><!-- d3d12-review-inline:begin:resources:layout621:17:authored:pNumGuids -->Required output. Receives the number of matching GUIDs.<!-- d3d12-review-inline:end:resources:layout621:17:authored:pNumGuids --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:18:authored:count-results -->The method returns `S_OK` on success. It returns `E_INVALIDARG` if `pFilter` or `pNumGuids` is null, the device lacks GUID layout support, or the filter describes a buffer or specifies a layout other than `D3D12_TEXTURE_LAYOUT_GUID`. The method propagates errors from validating `pFilter->Desc`.<!-- d3d12-review-inline:end:resources:layout621:18:authored:count-results --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:layout621:19:authored:list -->The driver must return matching GUIDs in descending order of performance preference. For the same filter and count on the same device, the driver must return the same list.<!-- d3d12-review-inline:end:resources:layout621:19:authored:list --></ins>

#### Parameters

`pFilter`

<ins><!-- d3d12-review-inline:begin:resources:layout621:20:authored:pFilter -->Required input. The [filter](#texture-layout-filter) to apply.<!-- d3d12-review-inline:end:resources:layout621:20:authored:pFilter --></ins>

`NumGuids`

<ins><!-- d3d12-review-inline:begin:resources:layout621:21:authored:NumGuids -->Input. Number of GUIDs to retrieve. Must not exceed the count returned by [GetTextureLayoutCount](#get-texture-layout-count) for the same filter.<!-- d3d12-review-inline:end:resources:layout621:21:authored:NumGuids --></ins>

`pGuids`

<ins><!-- d3d12-review-inline:begin:resources:layout621:22:authored:pGuids -->Required output. Receives `NumGuids` matching GUIDs.<!-- d3d12-review-inline:end:resources:layout621:22:authored:pGuids --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:23:authored:list-success -->The method returns `S_OK` on success.<!-- d3d12-review-inline:end:resources:layout621:23:authored:list-success --></ins>

<ins><!-- d3d12-review-inline:begin:resources:layout621:24:authored:list-errors -->The method returns `E_INVALIDARG` if `pFilter` or `pGuids` is null. With both pointers supplied, a zero count returns `S_OK` without writing any GUIDs. For a nonzero count, the method propagates errors from `GetTextureLayoutCount` and returns `E_INVALIDARG` if `NumGuids` exceeds the matching count.<!-- d3d12-review-inline:end:resources:layout621:24:authored:list-errors --></ins>

<a id="optimized-clear-value"></a>

## Optimized clear value

<ins><!-- d3d12-review-inline:begin:resources:P-clear-not-init:0:authored:migration-f4c04aa968a4cb59-0 -->An optimized clear value describes an optimization for subsequent clear commands. It is not a command to clear the resource during creation, and it does not replace required initialization of aliased texture metadata.<!-- d3d12-review-inline:end:resources:P-clear-not-init:0:authored:migration-f4c04aa968a4cb59-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:P-clear-validation:0:authored:migration-89f5064ccdb9f946-0 -->`pOptimizedClearValue` must be null for buffers and for textures without either `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET` or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`. For a non-null value, `Format` must be a fully typed, compatible render target or depth-stencil view format, as appropriate for the resource. For a depth-stencil clear value, `DepthStencil.Depth` must lie in the inclusive range [0, 1].<!-- d3d12-review-inline:end:resources:P-clear-validation:0:authored:migration-89f5064ccdb9f946-0 --></ins>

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

*VisibleNodeMask* must have the same bit set that is set in *CreationNodeMask*. *VisibleNodeMask* can *also* have additional bits set for cross-node resources, but doing so can potentially reduce performance for resource accesses, so you should do so only when needed.

Passing zero is equivalent to passing one, in order to simplify the usage of single-GPU adapters.

### Heap type and property combinations

<!-- d3d12-review-alert:begin:resources:P-heap-property-combinations:0:modified:migration-363716f87299166a-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> Valid combinations of struct member values:
> - When **Type** is [`D3D12_HEAP_TYPE_CUSTOM`](resources.md#heap-types), **CPUPageProperty** and **MemoryPoolPreference** must not be `D3D12_CPU_PAGE_PROPERTY_UNKNOWN` and `D3D12_MEMORY_POOL_UNKNOWN`, respectively.
> - When **Type** is not `D3D12_HEAP_TYPE_CUSTOM`, **CPUPageProperty** and **MemoryPoolPreference** must be `D3D12_CPU_PAGE_PROPERTY_UNKNOWN` and `D3D12_MEMORY_POOL_UNKNOWN`, respectively.

<!-- d3d12-review-alert:end:resources:P-heap-property-combinations:0:modified:migration-363716f87299166a-0 -->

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

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_CPU_PAGE_PROPERTY_UNKNOWN:0:modified:migration-ce5c14eb8d469d1e-0 -->The CPU-page property is unknown.<!-- d3d12-review-inline:end:resources:CONST-D3D12_CPU_PAGE_PROPERTY_UNKNOWN:0:modified:migration-ce5c14eb8d469d1e-0 --></ins>

#### D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE:0:modified:migration-2d5ff5eb6fb72aa4-0 -->The CPU cannot access the heap, therefore no page properties are available.<!-- d3d12-review-inline:end:resources:CONST-D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE:0:modified:migration-2d5ff5eb6fb72aa4-0 --></ins>

#### D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE:0:modified:migration-d19332b0b3fb2848-0 -->The CPU-page property is write-combined.<!-- d3d12-review-inline:end:resources:CONST-D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE:0:modified:migration-d19332b0b3fb2848-0 --></ins>

#### D3D12_CPU_PAGE_PROPERTY_WRITE_BACK

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_CPU_PAGE_PROPERTY_WRITE_BACK:0:modified:migration-7656b514cd7b138b-0 -->The CPU-page property is write-back.<!-- d3d12-review-inline:end:resources:CONST-D3D12_CPU_PAGE_PROPERTY_WRITE_BACK:0:modified:migration-7656b514cd7b138b-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_MEMORY_POOL_UNKNOWN:0:modified:migration-e2df2e5a57c5e526-0 -->The memory pool is unknown.<!-- d3d12-review-inline:end:resources:CONST-D3D12_MEMORY_POOL_UNKNOWN:0:modified:migration-e2df2e5a57c5e526-0 --></ins>

#### D3D12_MEMORY_POOL_L0

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_MEMORY_POOL_L0:0:modified:migration-4594a8c98ceac229-0 -->The memory pool is L0. L0 is the physical system memory pool. When the adapter is discrete/NUMA, this pool has greater bandwidth for the CPU and less bandwidth for the GPU. When the adapter is UMA, this pool is the only one which is valid.<!-- d3d12-review-inline:end:resources:CONST-D3D12_MEMORY_POOL_L0:0:modified:migration-4594a8c98ceac229-0 --></ins>

#### D3D12_MEMORY_POOL_L1

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_MEMORY_POOL_L1:0 -->The memory pool is L1. L1 is typically known as the physical video memory pool. L1 is only available when the adapter is discrete/NUMA, and has greater bandwidth for the GPU. When the adapter is UMA, this pool is not available.<!-- d3d12-review-inline:end:resources:CONST-D3D12_MEMORY_POOL_L1:0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_TYPE_DEFAULT:0:modified:migration-16d76c232daf6b32-0 -->Specifies the default heap. This heap type experiences the most bandwidth for the GPU, but cannot provide CPU access. The GPU can read and write to the memory from this pool, and resource transition barriers may be changed. The majority of heaps and resources are expected to be located here, and are typically populated through resources in upload heaps.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_TYPE_DEFAULT:0:modified:migration-16d76c232daf6b32-0 --></ins>

### D3D12_HEAP_TYPE_UPLOAD

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_TYPE_UPLOAD:0 -->Specifies a heap used for uploading. This heap type has CPU access optimized for uploading to the GPU, but does not experience the maximum amount of bandwidth for the GPU. This heap type is best for CPU-write-once, GPU-read-once data; but GPU-read-once is stricter than necessary. GPU-read-once-or-from-cache is an acceptable use-case for the data; but such usages are hard to judge due to differing GPU cache designs and sizes.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_TYPE_UPLOAD:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_TYPE_UPLOAD:1 -->With legacy resource state creation, resources in this heap must be created with [`D3D12_RESOURCE_STATE_GENERIC_READ`](synchronization.md#d3d12-resource-states) and cannot be changed away from this. The CPU address for such heaps is commonly not efficient for CPU reads.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_TYPE_UPLOAD:1 --></ins>

<!-- d3d12-review-alert:begin:resources:CONST-D3D12_HEAP_TYPE_UPLOAD:2:modified:migration-2cd54e5d5fc80cc0-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The following are typical usages for \_UPLOAD heaps:
> - Initializing resources in a \_DEFAULT heap with data from the CPU.
> - Uploading dynamic data in a constant buffer that is read, repeatedly, by each vertex or pixel.
>
> The following are likely not good usages for \_UPLOAD heaps:
> - Re-initializing the contents of a resource every frame.
> - Uploading constant data which is only used every other Draw call, where each Draw uses a non-trivial amount of other data.

<!-- d3d12-review-alert:end:resources:CONST-D3D12_HEAP_TYPE_UPLOAD:2:modified:migration-2cd54e5d5fc80cc0-0 -->

### D3D12_HEAP_TYPE_READBACK

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_TYPE_READBACK:0 -->Specifies a heap used for reading back. This heap type has CPU access optimized for reading data back from the GPU, but does not experience the maximum amount of bandwidth for the GPU. This heap type is best for GPU-write-once, CPU-readable data. The CPU cache behavior is write-back, which is conducive for multiple sub-cache-line CPU reads.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_TYPE_READBACK:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_TYPE_READBACK:1 -->With legacy resource state creation, resources in this heap must be created with [`D3D12_RESOURCE_STATE_COPY_DEST`](synchronization.md#d3d12-resource-states), and cannot be changed away from this.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_TYPE_READBACK:1 --></ins>

### D3D12_HEAP_TYPE_CUSTOM

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_TYPE_CUSTOM:0 -->Specifies a custom heap. The application may specify the memory pool and CPU cache properties directly, which can be useful for UMA optimizations, multi-engine, multi-adapter, or other special cases. To do so, the application is expected to understand the adapter architecture to make the right choice. For more details, see [`D3D12_FEATURE_ARCHITECTURE`](devices-and-capabilities.md#d3d12_feature_data_architecture), [`D3D12_FEATURE_DATA_ARCHITECTURE`](devices-and-capabilities.md#d3d12_feature_data_architecture), and [GetCustomHeapProperties](#get-custom-heap-properties).<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_TYPE_CUSTOM:0 --></ins>

<a id="gpu-upload"></a>

### GPU upload heaps

Like `D3D12_HEAP_TYPE_DEFAULT`, `D3D12_HEAP_TYPE_UPLOAD`, and `D3D12_HEAP_TYPE_READBACK`, when heap type is set to `D3D12_HEAP_TYPE_GPU_UPLOAD`, <ins><!-- d3d12-review-inline:begin:resources:P-gpu-parameters:0:modified:migration-09ba486703429fb3-0 -->`CPUPageProperty` and `MemoryPoolPreference` must be `D3D12_CPU_PAGE_PROPERTY_UNKNOWN` and `D3D12_MEMORY_POOL_UNKNOWN`, respectively.<!-- d3d12-review-inline:end:resources:P-gpu-parameters:0:modified:migration-09ba486703429fb3-0 --></ins>

On discrete GPUs, Upload heaps have `D3D12_MEMORY_POOL_L0` as their memory pool while GPU upload heaps have `D3D12_MEMORY_POOL_L1` as their memory pool. And the page property for GPU upload heaps is the same as upload heaps, which is `D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE`. <ins><!-- d3d12-review-inline:begin:resources:P-gpu-parameters:1 -->CPU reads of this memory are inefficient.<!-- d3d12-review-inline:end:resources:P-gpu-parameters:1 --></ins>

On integrated GPUs, the memory pool is always `D3D12_MEMORY_POOL_L0`.

On discrete GPUs, when the heap type is `D3D12_HEAP_TYPE_CUSTOM`, <ins><!-- d3d12-review-inline:begin:resources:P-gpu-custom:0:modified:migration-a31d686364ca0602-0 -->the application can specify<!-- d3d12-review-inline:end:resources:P-gpu-custom:0:modified:migration-a31d686364ca0602-0 --></ins> the `D3D12_CPU_PAGE_PROPERTY` to be `D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE` and the MemoryPoolPreference to be `D3D12_MEMORY_POOL_L1`. Custom heaps created like this are equivalent to GPU upload heaps.

<ins><!-- d3d12-review-inline:begin:resources:P-gpu-custom:1 -->On integrated GPUs, MemoryPoolPreference needs to be `D3D12_MEMORY_POOL_L0` and `D3D12_CPU_PAGE_PROPERTY` can be `D3D12_CPU_PAGE_PROPERTY_WRITE_COMBINE`/`D3D12_CPU_PAGE_PROPERTY_WRITE_BACK` depending on the adapter architecture.<!-- d3d12-review-inline:end:resources:P-gpu-custom:1 --></ins>

GetCustomHeapProperties supports `D3D12_HEAP_TYPE_GPU_UPLOAD` and it can always be used to get the corresponding CPUPageProperty and MemoryPoolPreference for current adapter architecture.

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:2163:modified:prose -->GPU upload heap creation requires `D3D12_FEATURE_DATA_D3D12_OPTIONS16::GPUUploadHeapSupported` to be true. Otherwise creation fails.<!-- d3d12-review-inline:end:resources:editor-20261218:2163:modified:prose --></ins>

Since GPU upload heaps are CPU-accessible heaps, they do not support shared heap flags such as:
```c++
D3D12_HEAP_FLAG_SHARED
D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER
D3D12_HEAP_FLAG_ALLOW_DISPLAY
```

<a id="generic-resource-model"></a>

### GENERIC accelerator resources

<ins><!-- d3d12-review-inline:begin:resources:feature-level-generic-resource-dimensions:0:authored:profile-restructure -->A device whose maximum supported feature level is [GENERIC](devices-and-capabilities.md#generic-feature-level) supports buffers and Texture2D resources when the driver reports support for the format and resource dimension. Placed resources are optional and use [`D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO`](devices-and-capabilities.md#d3d12_feature_data_placed_resource_support_info). Reserved resources are optional; the reported tiled-resource tier is either `D3D12_TILED_RESOURCES_TIER_NOT_SUPPORTED` or `D3D12_TILED_RESOURCES_TIER_1`. If neither placed nor reserved resources are supported, explicit heaps are optional.<!-- d3d12-review-inline:end:resources:feature-level-generic-resource-dimensions:0:authored:profile-restructure --></ins>

<ins><!-- d3d12-review-inline:begin:resources:feature-level-generic-cpu-transfers:0:authored:profile-restructure -->When a device whose maximum supported feature level is [GENERIC](devices-and-capabilities.md#generic-feature-level) does not support hardware copies, transfers use CPU-accessible backing and the [mapping](#resource-map) and [CPU texture-access APIs](#resource-write-to-subresource). An accelerator with dedicated L1 memory must instead support hardware copies, as defined by [`D3D12_FEATURE_DATA_HARDWARE_COPY`](devices-and-capabilities.md#d3d12_feature_data_hardware_copy).<!-- d3d12-review-inline:end:resources:feature-level-generic-cpu-transfers:0:authored:profile-restructure --></ins>

<a id="core-resource-model"></a>

### CORE compute resources

<ins><!-- d3d12-review-inline:begin:resources:feature-level-core-resource-requirements:0:authored:profile-restructure -->On a device whose maximum supported feature level is [CORE](devices-and-capabilities.md#compute-only-feature-level), shader resources are raw and structured buffers rather than typed buffers or sampled textures. Texture2D resources can also be supported for the accelerator's reported workloads, including video. Reserved-buffer support is optional and reports either no tiled-resource support or Tier 1.<!-- d3d12-review-inline:end:resources:feature-level-core-resource-requirements:0:authored:profile-restructure --></ins>

<ins><!-- d3d12-review-inline:begin:resources:feature-level-core-buffer-alignment:0:authored:profile-restructure -->On a device whose maximum supported feature level is [CORE](devices-and-capabilities.md#compute-only-feature-level), raw-buffer base addresses require 4-byte alignment. Structured-buffer base addresses also require 4-byte alignment; the structure stride is 2 bytes or a multiple of 4 bytes, and must match the stride declared by the shader.<!-- d3d12-review-inline:end:resources:feature-level-core-buffer-alignment:0:authored:profile-restructure --></ins>

<a id="compute-only-heap-support"></a>

### Compute-only heap support

<ins><!-- d3d12-review-inline:begin:resources:N-compute-only-heap-support:0:authored:migration-27cf9ef4428a2ab2-0 -->For a device whose maximum supported feature level is [`D3D_FEATURE_LEVEL_1_0_CORE`](devices-and-capabilities.md#compute-only-feature-level), a `FALSE` value of `D3D12_FEATURE_DATA_D3D12_OPTIONS19::ComputeOnlyCustomHeapSupported` prohibits all `D3D12_HEAP_TYPE_CUSTOM` creation, including implicit heaps for committed resources. A `FALSE` value of `D3D12_FEATURE_DATA_D3D12_OPTIONS20::ComputeOnlyWriteWatchSupported` prohibits all uses of `D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH` on that device class.<!-- d3d12-review-inline:end:resources:N-compute-only-heap-support:0:authored:migration-27cf9ef4428a2ab2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:N-compute-only-heap-support:1:authored:migration-6eefdfe8d4255d08-0 -->These restrictions use the device's maximum supported feature level, not the minimum requested when creating it. See [`D3D12_FEATURE_DATA_D3D12_OPTIONS19`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options19) and [`D3D12_FEATURE_DATA_D3D12_OPTIONS20`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options20).<!-- d3d12-review-inline:end:resources:N-compute-only-heap-support:1:authored:migration-6eefdfe8d4255d08-0 --></ins>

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
| `D3D12_DEFAULT_MSAA_RESOURCE_PLACEMENT_ALIGNMENT` | Defined as 4MB. <ins><!-- d3d12-review-inline:begin:resources:editor-recheck-20261218:2185:modified:prose -->This alignment is required when a resource's allocation alignment exceeds 64KB. Eligible small or tightly aligned MSAA resources do not by themselves require a 4MB-aligned heap.<!-- d3d12-review-inline:end:resources:editor-recheck-20261218:2185:modified:prose --></ins> |

### `Flags`

A combination of [`D3D12_HEAP_FLAGS`](resources.md#heap-flags)-typed values that are combined by using a bitwise-OR operation. The resulting value identifies heap options. When creating heaps to support adapters with resource heap tier 1, an application must choose some flags.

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

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_NONE:0 -->No options are specified.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_NONE:0 --></ins>

### D3D12_HEAP_FLAG_SHARED

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_SHARED:0 -->The heap is shared. Refer to [Shared Heaps](sharing-and-interoperability.md#shared-heaps).<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_SHARED:0 --></ins>

### D3D12_HEAP_FLAG_DENY_BUFFERS

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_DENY_BUFFERS:0:modified:migration-07a956175f7b2e99-0 -->The heap isn't allowed to contain buffers.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_DENY_BUFFERS:0:modified:migration-07a956175f7b2e99-0 --></ins>

### D3D12_HEAP_FLAG_ALLOW_DISPLAY

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_DISPLAY:0:modified:migration-bf4d16790dcfe8e2-0 -->The heap is allowed to contain swap-chain surfaces.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_DISPLAY:0:modified:migration-bf4d16790dcfe8e2-0 --></ins>

### D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER:0 -->The heap is allowed to share resources across adapters. Refer to [Shared Heaps](sharing-and-interoperability.md#cross-adapter-heaps). A protected session cannot be mixed with resources that are shared across adapters.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER:0 --></ins>

### D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES:0:modified:migration-62f2079aa28d8212-0 -->The heap is not allowed to store Render Target (RT) and/or Depth-Stencil (DS) textures.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES:0:modified:migration-62f2079aa28d8212-0 --></ins>

### D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES:0 -->The heap is not allowed to contain resources with `D3D12_RESOURCE_DIMENSION_TEXTURE1D`, `D3D12_RESOURCE_DIMENSION_TEXTURE2D`, or `D3D12_RESOURCE_DIMENSION_TEXTURE3D` unless either `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET` or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` are present. Refer to [`D3D12_RESOURCE_DIMENSION`](resources.md#resource-dimensions) and [`D3D12_RESOURCE_FLAGS`](resources.md#resource-flags).<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES:0 --></ins>

### D3D12_HEAP_FLAG_HARDWARE_PROTECTED

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_HARDWARE_PROTECTED:0 -->Unsupported.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_HARDWARE_PROTECTED:0 --></ins>

### D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH:0 -->The heap supports MEM\_WRITE\_WATCH functionality, which causes the system to track the pages that are written to in the committed memory region. This flag can't be combined with the `D3D12_HEAP_TYPE_DEFAULT` or `D3D12_CPU_PAGE_PROPERTY_UNKNOWN` flags. Applications are discouraged from using this flag themselves because it prevents tools from using this functionality.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH:0 --></ins>

### D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:0 -->Ensures that atomic operations will be atomic on this heap's memory, according to components able to see the memory.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:1 -->Creating a heap with this flag will fail under either of these conditions:<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:1 --></ins>

- <ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:2:occurrence:ed6da3c9155a-0 -->The heap type is `D3D12_HEAP_TYPE_DEFAULT`, and the heap can be visible on multiple nodes, but the device does *not* support [`D3D12_CROSS_NODE_SHARING_TIER_3`](sharing-and-interoperability.md#cross-node-sharing-tier).<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:2:occurrence:ed6da3c9155a-0 --></ins>
- <ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:2:occurrence:5d74ed49feae-1 -->The heap is CPU-visible, but the heap type is *not* `D3D12_HEAP_TYPE_CUSTOM`.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:2:occurrence:5d74ed49feae-1 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:3 -->Note that heaps with this flag might be a limited resource on some systems.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS:3 --></ins>

### D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT:0 -->The heap is created in a non-resident state and must be made resident using [ID3D12Device::MakeResident](#make-resident) or [ID3D12Device3::EnqueueMakeResident](#enqueue-make-resident).<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT:1 -->By default, the final step of heap creation is to make the heap resident, so this flag skips this step and allows the application to decide when to do so.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT:1 --></ins>

### D3D12_HEAP_FLAG_CREATE_NOT_ZEROED

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_CREATE_NOT_ZEROED:0:modified:migration-65e473113d09d3a4-0 -->Allows the OS to not zero the heap created. By default, committed resources and heaps are almost always zeroed upon creation. This flag allows this to be elided in some scenarios. However, it doesn't guarantee it. For example, memory coming from other processes still needs to be zeroed for data protection and process isolation. This can lower the overhead of creating the heap.<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_CREATE_NOT_ZEROED:0:modified:migration-65e473113d09d3a4-0 --></ins>

### D3D12_HEAP_FLAG_ALLOW_ALL_BUFFERS_AND_TEXTURES

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_ALL_BUFFERS_AND_TEXTURES:0 -->The heap is allowed to store all types of buffers and/or textures. This is an alias; for more details, see [Aliases](#aliases).<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_ALL_BUFFERS_AND_TEXTURES:0 --></ins>

### D3D12_HEAP_FLAG_ALLOW_ONLY_BUFFERS

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_ONLY_BUFFERS:0 -->The heap is only allowed to store buffers. This is an alias; for more details, see [Aliases](#aliases).<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_ONLY_BUFFERS:0 --></ins>

### D3D12_HEAP_FLAG_ALLOW_ONLY_NON_RT_DS_TEXTURES

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_ONLY_NON_RT_DS_TEXTURES:0 -->The heap is only allowed to store non-RT, non-DS textures. This is an alias; for more details, see [Aliases](#aliases).<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_ONLY_NON_RT_DS_TEXTURES:0 --></ins>

### D3D12_HEAP_FLAG_ALLOW_ONLY_RT_DS_TEXTURES

<ins><!-- d3d12-review-inline:begin:resources:CONST-D3D12_HEAP_FLAG_ALLOW_ONLY_RT_DS_TEXTURES:0 -->The heap is only allowed to store RT and/or DS textures. This is an alias; for more details, see [Aliases](#aliases).<!-- d3d12-review-inline:end:resources:CONST-D3D12_HEAP_FLAG_ALLOW_ONLY_RT_DS_TEXTURES:0 --></ins>

<a id="resource-heap-tiers"></a>

### Resource heap tiers

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:2340:modified:prose -->For ordinary heaps on [heap tier 1](#resource-heap-tiers), applications must set two of the three category flags below when calling [CreateHeap](resources.md#create-heap). The runtime selects the category flags for implicit heaps created by [CreateCommittedResource](resources.md#create-committed-resource). [Shared cross-adapter heaps](#aliases) use a zero category mask.<!-- d3d12-review-inline:end:resources:editor-20261218:2340:modified:prose --></ins>

| Value | Description |
| --- | --- |
| `D3D12_HEAP_FLAG_DENY_BUFFERS` | The heap isn't allowed to contain resources with `D3D12_RESOURCE_DIMENSION_BUFFER` (which is a [`D3D12_RESOURCE_DIMENSION`](resources.md#resource-dimensions) enumeration constant). |
| `D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES` | The heap isn't allowed to contain resources with `D3D12_RESOURCE_DIMENSION_TEXTURE1D`, `D3D12_RESOURCE_DIMENSION_TEXTURE2D`, or `D3D12_RESOURCE_DIMENSION_TEXTURE3D` together with either `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET` or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`. (The latter two items are [`D3D12_RESOURCE_FLAGS`](resources.md#resource-flags) enumeration constants.) |
| `D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES` | The heap isn't allowed to contain resources with `D3D12_RESOURCE_DIMENSION_TEXTURE1D`, `D3D12_RESOURCE_DIMENSION_TEXTURE2D`, or `D3D12_RESOURCE_DIMENSION_TEXTURE3D` <ins><!-- d3d12-review-inline:begin:resources:editor-recheck-20261218:2305:modified:prose -->unless `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET` or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` is present.<!-- d3d12-review-inline:end:resources:editor-recheck-20261218:2305:modified:prose --></ins> |

### Aliases

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:2349:modified:prose -->On [heap tier 2](#resource-heap-tiers) or higher, applications may leave all three category flags clear. The following aliases name the permitted resource categories.<!-- d3d12-review-inline:end:resources:editor-20261218:2349:modified:prose --></ins>

- <ins><!-- d3d12-review-inline:begin:resources:P-heap-tiers:4:occurrence:e9fc060659f8-0 -->`D3D12_HEAP_FLAG_ALLOW_ALL_BUFFERS_AND_TEXTURES` = 0 and is supported for ordinary heaps on [heap tier 2](#resource-heap-tiers) and greater; shared cross-adapter heaps also use this zero category mask.<!-- d3d12-review-inline:end:resources:P-heap-tiers:4:occurrence:e9fc060659f8-0 --></ins>
- <ins><!-- d3d12-review-inline:begin:resources:P-heap-tiers:4:occurrence:f9b40a8465df-1 -->`D3D12_HEAP_FLAG_ALLOW_ONLY_BUFFERS` = `D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES` | `D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES`<!-- d3d12-review-inline:end:resources:P-heap-tiers:4:occurrence:f9b40a8465df-1 --></ins>
- <ins><!-- d3d12-review-inline:begin:resources:P-heap-tiers:4:occurrence:b9976c1c785e-2 -->`D3D12_HEAP_FLAG_ALLOW_ONLY_NON_RT_DS_TEXTURES` = `D3D12_HEAP_FLAG_DENY_BUFFERS` | `D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES`<!-- d3d12-review-inline:end:resources:P-heap-tiers:4:occurrence:b9976c1c785e-2 --></ins>
- <ins><!-- d3d12-review-inline:begin:resources:P-heap-tiers:4:occurrence:da0477b68ff7-3 -->`D3D12_HEAP_FLAG_ALLOW_ONLY_RT_DS_TEXTURES` = `D3D12_HEAP_FLAG_DENY_BUFFERS` | `D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES`<!-- d3d12-review-inline:end:resources:P-heap-tiers:4:occurrence:da0477b68ff7-3 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:P-cross-adapter-categories:0:authored:migration-5c68db14aa7a8571-0 -->Heaps with `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER` must leave `D3D12_HEAP_FLAG_DENY_BUFFERS`, `D3D12_HEAP_FLAG_DENY_RT_DS_TEXTURES` and `D3D12_HEAP_FLAG_DENY_NON_RT_DS_TEXTURES` clear. This category mask exception does not remove the [cross-adapter resource restrictions](sharing-and-interoperability.md#cross-adapter-heaps).<!-- d3d12-review-inline:end:resources:P-cross-adapter-categories:0:authored:migration-5c68db14aa7a8571-0 --></ins>

### Displayable heaps

Displayable heaps are most commonly created by the swapchain for presentation, to enable scanning out to a monitor.
Displayable heaps are specified with the `D3D12_HEAP_FLAG_ALLOW_DISPLAY` member of the `D3D12_HEAP_FLAGS` enum.

Applications may create displayable heaps outside of a swapchain; but cannot actually present with them. This flag is not supported by [CreateHeap](resources.md#create-heap) and can only be used with [CreateCommittedResource](resources.md#create-committed-resource) with `D3D12_HEAP_TYPE_DEFAULT`.

Additional restrictions to the [`D3D12_RESOURCE_DESC`](resources.md#resource-description) apply to the resource created with displayable heaps.

- <ins><!-- d3d12-review-inline:begin:resources:P-displayable:3:occurrence:ce78e0f57fcd-0 -->The format must not only be supported by the device, but must be supported for scan-out. Refer to the use of the `D3D12_FORMAT_SUPPORT1_DISPLAY` member of [`D3D12_FORMAT_SUPPORT1`](formats.md#d3d12-format-support1).<!-- d3d12-review-inline:end:resources:P-displayable:3:occurrence:ce78e0f57fcd-0 --></ins>
- <ins><!-- d3d12-review-inline:begin:resources:P-displayable:3:occurrence:391aa1c015ee-1 -->*Dimension* must be `D3D12_RESOURCE_DIMENSION_TEXTURE2D`.<!-- d3d12-review-inline:end:resources:P-displayable:3:occurrence:391aa1c015ee-1 --></ins>
- *Alignment* must be 0.
- <ins><!-- d3d12-review-inline:begin:resources:P-displayable:3:occurrence:2a013a74d7ac-2 -->*DepthOrArraySize* may be either 1 or 2.<!-- d3d12-review-inline:end:resources:P-displayable:3:occurrence:2a013a74d7ac-2 --></ins>
- *MipLevels* must be 1.
- *SampleDesc* must have *Count* set to 1 and *Quality* set to 0.
- <ins><!-- d3d12-review-inline:begin:resources:P-displayable:3:occurrence:6fbdfa0ff350-3 -->*Layout* must be `D3D12_TEXTURE_LAYOUT_UNKNOWN`.<!-- d3d12-review-inline:end:resources:P-displayable:3:occurrence:6fbdfa0ff350-3 --></ins>
- <ins><!-- d3d12-review-inline:begin:resources:P-displayable:3:occurrence:1b526b491abe-4 -->`D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` and `D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER` are invalid flags.<!-- d3d12-review-inline:end:resources:P-displayable:3:occurrence:1b526b491abe-4 --></ins>

<a id="manual-write-tracking"></a>

### D3D12_HEAP_FLAG_TOOLS_USE_MANUAL_WRITE_TRACKING

D3D12 sets ManualWriteTrackingResourceSupported to false by default, and tools like Pix will override this value. If this value is false, using `D3D12_HEAP_FLAG_TOOLS_USE_MANUAL_WRITE_TRACKING` is treated as an error by D3D12.

If an ID3D12Heap* is created with the `D3D12_HEAP_FLAG_TOOLS_USE_MANUAL_WRITE_TRACKING` flag, the application is expected to use ID3D12ManualWriteTrackingResource to notify tools about any CPU resource writes that occur on any placed or committed resources in the heap. Nothing needs to be done for reserved/tiled resources, because D3D12 does not allow Map() to be used on reserved/tiled resources.

ID3D12ManualWriteTrackingResource can be used with any type of CPU writeable resource, not just GPU upload heaps.

<ins><!-- d3d12-review-inline:begin:resources:api-remediation-route:0:modified:20261218 -->[`ManualWriteTrackingResourceSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options17) is reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS17`. See [manual write notifications](diagnostics.md#manual-write-notifications) for interface acquisition and [TrackWrite](diagnostics.md#id3d12manualwritetrackingresource-trackwrite) for ranges and notification timing.<!-- d3d12-review-inline:end:resources:api-remediation-route:0:modified:20261218 --></ins>

<a id="residency"></a>

## Residency and memory budgets

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:2393:modified:prose -->The graphics kernel sets a video memory budget for each process to limit thrashing. Budgets are generally large when memory pressure is low. As pressure increases, the kernel reduces budgets and gives the Desktop Window Manager (DWM) and foreground application priority over background applications.<!-- d3d12-review-inline:end:resources:editor-20261218:2393:modified:prose --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RH-budget-not-hard-limit:0:authored:migration-d944d38d2d0162e7-0 -->The residency budget is not a guarantee that an allocation will succeed, nor is it an unconditional prohibition on allocations above the budget. `D3D12_RESIDENCY_FLAG_DENY_OVERBUDGET` selects the stricter queued-residency policy.<!-- d3d12-review-inline:end:resources:RH-budget-not-hard-limit:0:authored:migration-d944d38d2d0162e7-0 --></ins>

<a id="resident-objects"></a>

### Residency ownership

<ins><!-- d3d12-review-inline:begin:resources:RH-resident-objects:0:authored:migration-bff8236426f0afc3-0 -->The following object types support application-controlled residency:<!-- d3d12-review-inline:end:resources:RH-resident-objects:0:authored:migration-bff8236426f0afc3-0 --></ins>

<!-- d3d12-review-alert:begin:resources:RH-resident-objects:1:authored:migration-96a4ab38ae4d13a3-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Object | Memory owner |
> |---|---|
> | `ID3D12Heap` | Explicit heap backing |
> | Committed `ID3D12Resource` | Its implicit heap |
> | `ID3D12DescriptorHeap` | Descriptor storage |
> | `ID3D12QueryHeap` | Query storage |
> | `ID3D12VideoDecoder` | Decoder backing allocations |
> | `ID3D12VideoProcessor` | Processor backing allocations |
> | `ID3D12VideoDecoderHeap` | Decoder heap backing allocations |
> | `ID3D12VideoMotionEstimator` | Motion estimator backing allocations |
> | `ID3D12VideoMotionVectorHeap` | Motion vector backing allocations |
> | `ID3D12VideoExtensionCommand` | Extension command backing allocations |
> | `ID3D12VideoEncoder` | Encoder backing allocations |
> | `ID3D12VideoEncoderHeap` | Encoder heap backing allocations |

<!-- d3d12-review-alert:end:resources:RH-resident-objects:1:authored:migration-96a4ab38ae4d13a3-0 -->

<ins><!-- d3d12-review-inline:begin:resources:RH-resident-objects:2:authored:migration-277e92a7659cb264-0 -->A placed resource borrows its heap's memory. A reserved resource's tile mappings refer to heaps. Residency of that backing memory is managed through its owning heap rather than by treating each mapping as an independent allocation. Inheritance from `ID3D12Pageable` is not by itself permission to call application residency methods: command allocators, command queues, pipeline state objects, meta commands and state objects are not direct application residency targets.<!-- d3d12-review-inline:end:resources:RH-resident-objects:2:authored:migration-277e92a7659cb264-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:D160-motion-residency-forward:0:authored:migration-f983a78927a8f7b5-0 -->See [motion estimator private-object allocation](video-motion-estimation.md#motion-driver-objects) and [motion estimator GPU memory pool sizes](video-motion-estimation.md#d3d12-feature-data-video-motion-estimator-size).<!-- d3d12-review-inline:end:resources:D160-motion-residency-forward:0:authored:migration-f983a78927a8f7b5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:D161-extension-residency-forward:0:authored:migration-3c00749494296170-0 -->See [video extension command objects](video-extension-commands.md#extension-objects) and [allocation size qualifications](video-extension-commands.md#extension-qualifications).<!-- d3d12-review-inline:end:resources:D161-extension-residency-forward:0:authored:migration-3c00749494296170-0 --></ins>

D3D12's heap eviction interface gives applications the ability to reduce their memory footprint by evicting without actually destroying the heap. The application can then "make the heap resident" again to make it available for rendering.

<ins><!-- d3d12-review-inline:begin:resources:RH-residency-counts:0 -->`MakeResident` acquires a residency reference and `Evict` releases one; eviction becomes possible when the residency reference count reaches zero. Objects created resident have an initial residency reference; `D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT` omits that initial residency.<!-- d3d12-review-inline:end:resources:RH-residency-counts:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-enqueue-residency-reference:0:authored:migration-f4ad22b02e470d02-0 -->`EnqueueMakeResident` acquires the same residency reference as `MakeResident`. Its asynchronous completion fence does not replace the matching `Evict` operation.<!-- d3d12-review-inline:end:resources:RH-enqueue-residency-reference:0:authored:migration-f4ad22b02e470d02-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:2464:modified:prose -->Applications must use fences to prevent GPU access to nonresident objects. When making an object resident, the application must order GPU access after [MakeResident](#make-resident) succeeds or after the [EnqueueMakeResident completion signal](#enqueue-make-resident). Applications must wait until the GPU finishes the accesses that require residency before calling [Evict](#evict).<!-- d3d12-review-inline:end:resources:editor-20261218:2464:modified:prose --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RH-API-resident-parameters:4 -->Eligible objects are defined in [Residency ownership](#resident-objects).<!-- d3d12-review-inline:end:resources:RH-API-resident-parameters:4 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:2522:modified:prose -->Releases a [residency reference](#resident-objects). When the count reaches zero, the system can page out the data and the GPU must not access it.<!-- d3d12-review-inline:end:resources:editor-20261218:2522:modified:prose --></ins>

#### Parameters

`NumObjects`

The number of objects in the *ppObjects* array to evict from the device.

`ppObjects`

A pointer to a memory block that contains an array of [ID3D12Pageable](#residency) interface pointers for the objects.

<ins><!-- d3d12-review-inline:begin:resources:RH-API-evict-parameters:4 -->Eligible objects are defined in [Residency ownership](#resident-objects).<!-- d3d12-review-inline:end:resources:RH-API-evict-parameters:4 --></ins>

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Backing storage ownership

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:2542:modified:prose -->For resource data, call `Evict` on the committed resource or on the heap that backs a placed resource or reserved resource tiles. See [residency ownership](#resident-objects) for the other eligible objects.<!-- d3d12-review-inline:end:resources:editor-20261218:2542:modified:prose --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RH-API-enqueue-parameters:6 -->Eligible objects are defined in [Residency ownership](#resident-objects).<!-- d3d12-review-inline:end:resources:RH-API-enqueue-parameters:6 --></ins>

`pFenceToSignal`

A pointer to the fence used to signal when the work is done.

`FenceValueToSignal`

An unsigned 64-bit value signaled to the fence when the work is done.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Completion and ordering

**EnqueueMakeResident** performs the same actions as [MakeResident](#make-resident), but does not wait for the resources to be made resident. Instead, **EnqueueMakeResident** signals a fence when the work is done.

<ins><!-- d3d12-review-inline:begin:resources:RH-enqueue-dependency:0:authored:migration-5de5e1f7a51ca6fd-0 -->A successful return does not itself establish completion of residency work. The application must order GPU access after the residency completion fence, using the [queue wait contract](execution.md#queue-waits).<!-- d3d12-review-inline:end:resources:RH-enqueue-dependency:0:authored:migration-5de5e1f7a51ca6fd-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-enqueue-ordered-signals:0:modified:source-473f646ab4eca463-0-0 -->Calls<!-- d3d12-review-inline:end:resources:RH-enqueue-ordered-signals:0:modified:source-473f646ab4eca463-0-0 --></ins> to this API are guaranteed to signal their corresponding fence in order, so the same fence can be used from call to call.

#### Completion fence eligibility

<ins><!-- d3d12-review-inline:begin:resources:RH-enqueue-fence-kinds:0:authored:migration-99b4ff6c7757f024-0 -->`pFenceToSignal` must be a writable fence that supports queue/CPU synchronization. Ordinary fences and supported [non-monitored fences](execution.md#fence-flags) are eligible. [Command list scoped fences](execution.md#command-list-scoped-fences) and [read-only protected session status fences](execution.md#status-fences) are not eligible.<!-- d3d12-review-inline:end:resources:RH-enqueue-fence-kinds:0:authored:migration-99b4ff6c7757f024-0 --></ins>

### Residency flags

```cpp
typedef enum D3D12_RESIDENCY_FLAGS
{
    D3D12_RESIDENCY_FLAG_NONE = 0x0,
    D3D12_RESIDENCY_FLAG_DENY_OVERBUDGET = 0x1,
} D3D12_RESIDENCY_FLAGS;
```

<ins><!-- d3d12-review-inline:begin:resources:RH-deny-overbudget:0:authored:migration-10c13a2af696eeff-0 -->`D3D12_RESIDENCY_FLAG_NONE` permits the normal over-budget behavior. `D3D12_RESIDENCY_FLAG_DENY_OVERBUDGET` causes an over-budget residency request to fail with `E_OUTOFMEMORY` rather than proceeding with the normal over-budget behavior.<!-- d3d12-review-inline:end:resources:RH-deny-overbudget:0:authored:migration-10c13a2af696eeff-0 --></ins>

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

#### D3D12_RESIDENCY_PRIORITY_HIGH

<ins><!-- d3d12-review-inline:begin:resources:RM-priority-high:0:modified:migration-fa283653c0158ad7-0 -->Indicates a high priority. Applications are discouraged from using priorities greater than this. For more information see `ID3D12Device1::SetResidencyPriority`.<!-- d3d12-review-inline:end:resources:RM-priority-high:0:modified:migration-fa283653c0158ad7-0 --></ins>

#### D3D12_RESIDENCY_PRIORITY_MAXIMUM

<ins><!-- d3d12-review-inline:begin:resources:RM-priority-maximum:0:modified:migration-894f24f193b7825b-0 -->Indicates a maximum priority. Applications are discouraged from using priorities greater than this; `D3D12_RESIDENCY_PRIORITY_MAXIMUM` is not guaranteed to be available. For more information see `ID3D12Device1::SetResidencyPriority`<!-- d3d12-review-inline:end:resources:RM-priority-maximum:0:modified:migration-894f24f193b7825b-0 --></ins>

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

This method sets residency priorities of a specified list of objects.

<ins><!-- d3d12-review-inline:begin:resources:RM-priority-eligibility:0:authored:migration-34e1b347c4db59e8-0 -->Priority settings target heaps and committed resources through their implicit
heaps, not every object admitted by [residency ownership](#resident-objects).
Placed/reserved resources and the other pageable object classes are not
additional priority targets. Presentable backing is not an eligible target.
Objects must belong to the receiving device.<!-- d3d12-review-inline:end:resources:RM-priority-eligibility:0:authored:migration-34e1b347c4db59e8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RM-priority-eligibility:1:authored:migration-ff0645acc2410bad-0 -->Changing priority does not acquire a residency reference or make storage
resident.<!-- d3d12-review-inline:end:resources:RM-priority-eligibility:1:authored:migration-ff0645acc2410bad-0 --></ins>

#### Parameters

`NumObjects`

<ins><!-- d3d12-review-inline:begin:resources:RM-priority-count:0:modified:migration-fa44a77dc0c36d4e-0 -->Specifies the number of objects in the `ppObjects` and `pPriorities` arrays.<!-- d3d12-review-inline:end:resources:RM-priority-count:0:modified:migration-fa44a77dc0c36d4e-0 --></ins>

`ppObjects`

<ins><!-- d3d12-review-inline:begin:resources:RM-priority-objects:0:modified:migration-5e37d4704ad53111-0 -->Specifies an array, of length `NumObjects`, containing references to `ID3D12Pageable` objects.<!-- d3d12-review-inline:end:resources:RM-priority-objects:0:modified:migration-5e37d4704ad53111-0 --></ins>

`pPriorities`

<ins><!-- d3d12-review-inline:begin:resources:RM-priority-values:0:modified:migration-f874177525904702-0 -->Specifies an array, of length `NumObjects`, of `D3D12_RESIDENCY_PRIORITY` values for the list of objects.<!-- d3d12-review-inline:end:resources:RM-priority-values:0:modified:migration-f874177525904702-0 --></ins>

#### Return values

This method returns an HRESULT success or error code.

<ins><!-- d3d12-review-inline:begin:resources:RM-priority-errors:0:authored:migration-57900059f6b70118-0 -->Entries are processed in array order until failure. Earlier successful
priority changes are not rolled back. A failed multi-object call does not
identify the failing index. Separate single-object calls can isolate it.
Unsupported object classes or presentable targets are invalid usage and
can invalidate the device. Pointer/range validation and OS priority failures use the
ordinary error path.<!-- d3d12-review-inline:end:resources:RM-priority-errors:0:authored:migration-57900059f6b70118-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RM-priority-errors:1:authored:migration-3d94e56b8134e448-0 -->The runtime translates the selected heap backing into a kernel resource
priority request.<!-- d3d12-review-inline:end:resources:RM-priority-errors:1:authored:migration-3d94e56b8134e448-0 --></ins>

<a id="cpu-access"></a>

## CPU access and mapping

<ins><!-- d3d12-review-inline:begin:resources:RH-map-api-model:0:modified:opus-api-map-model -->Applications map resources, not heaps: `ID3D12Resource` has a `Map` method, but `ID3D12Heap` does not.<!-- d3d12-review-inline:end:resources:RH-map-api-model:0:modified:opus-api-map-model --></ins>

1. <ins><!-- d3d12-review-inline:begin:resources:RH-mapping-no-discard:0:modified:opus-no-discard -->`Map` has no discard mode. Applications must implement resource renaming themselves.<!-- d3d12-review-inline:end:resources:RH-mapping-no-discard:0:modified:opus-no-discard --></ins>
2. <ins><!-- d3d12-review-inline:begin:resources:RH-mapping-no-discard:0:modified:opus-no-gpu-sync -->`Map` calls are implicitly `NO_OVERWRITE`, can be called from multiple threads and do not synchronize with the GPU.<!-- d3d12-review-inline:end:resources:RH-mapping-no-discard:0:modified:opus-no-gpu-sync --></ins>
    1. The driver does not implicitly flush any command buffers when map is called. It is the application's responsibility to ensure that any relevant work contained in command lists is submitted to the appropriate command queue before relying on completion of that work.
    2. Map does not block waiting for the GPU to finish work. It is the application's responsibility to ensure that the GPU has finished any relevant work before conflicting CPU access to that data.

<a id="cpu-texture-state"></a>

### CPU texture access and state

<ins><!-- d3d12-review-inline:begin:resources:RH-cpu-texture-common:0:modified:source-b9e8f714fcee9055-0-0 -->With the legacy state model, CPU-<!-- d3d12-review-inline:end:resources:RH-cpu-texture-common:0:modified:source-b9e8f714fcee9055-0-0 --></ins>accessible *textures* must be in the <ins><!-- d3d12-review-inline:begin:resources:RH-cpu-texture-common:0:modified:source-b9e8f714fcee9055-1-0 -->`D3D12_RESOURCE_STATE_COMMON`<!-- d3d12-review-inline:end:resources:RH-cpu-texture-common:0:modified:source-b9e8f714fcee9055-1-0 --></ins> state in order to be accessed for read or write from the CPU.

<ins><!-- d3d12-review-inline:begin:resources:RH-cpu-buffer-state:0:authored:migration-4e4c68fbaed0344c-0 -->This legacy `COMMON` state requirement does not apply to buffers, but conflicting CPU and GPU buffer accesses must be synchronized. With enhanced barriers, CPU texture access is subject to the corresponding common layout and CPU visibility requirements.<!-- d3d12-review-inline:end:resources:RH-cpu-buffer-state:0:authored:migration-4e4c68fbaed0344c-0 --></ins>

<a id="cpu-range"></a>

### CPU read/write ranges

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

<ins><!-- d3d12-review-inline:begin:execution:P27:0 -->Applications must synchronize CPU and GPU memory accesses. A CPU thread can [wait for a fence event](execution.md#id3d12fenceseteventoncompletion) or [poll the fence](execution.md#id3d12fencegetcompletedvalue). Polling can waste CPU time.<!-- d3d12-review-inline:end:execution:P27:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-mapping-not-sync:0:authored:migration-a91275a75fc89ef9-0 -->Read/write ranges describe CPU access for cache management and tooling. They are not permissions or synchronization barriers. Mapping or unmapping does not permit races with GPU accesses. See [state and barrier requirements](synchronization.md) and [completion dependencies](execution.md#completion).<!-- d3d12-review-inline:end:resources:RH-mapping-not-sync:0:authored:migration-a91275a75fc89ef9-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:2758:modified:prose -->Maps a subresource for CPU access. When necessary, `Map` invalidates the CPU cache so that CPU reads reflect GPU modifications. Whether the application receives a pointer depends on `ppData` and the resource layout.<!-- d3d12-review-inline:end:resources:editor-20261218:2758:modified:prose --></ins>

#### Parameters

`Subresource`

Specifies the index number of the subresource.

[`pReadRange`](#cpu-range)

A pointer to a [`D3D12_RANGE`](#cpu-range) structure that describes the range of memory to access.

This indicates the region the CPU might read, and the coordinates are subresource-relative. A null pointer indicates the entire subresource might be read by the CPU. It is valid to specify the CPU won't read any data by passing a range where **End** is less than or equal to **Begin**.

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

Resources on CPU-accessible heaps can be persistently mapped, meaning **Map** can be called once, immediately after resource creation. [Unmap](#resource-unmap) never needs to be called, but the address returned from **Map** must no longer be used after the last reference to the resource is released. When using persistent map, the application must ensure the CPU finishes writing data into memory <ins><!-- d3d12-review-inline:begin:resources:RH-persistent-map:0:modified:migration-66733ebcd9daa0a6-0 -->before the GPU reads or writes that memory<!-- d3d12-review-inline:end:resources:RH-persistent-map:0:modified:migration-66733ebcd9daa0a6-0 --></ins>. In common scenarios, the application merely must write to memory before calling [ExecuteCommandLists](execution.md#execute-command-lists); but using a fence to delay command list execution works as well.

<a id="mapping-opaque-textures"></a>

#### Opaque texture layouts

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:2796:modified:prose -->For an opaque layout, `Map` can succeed only if `ppData` is null. This lets the runtime cache information across [CPU subresource copies](#cpu-subresource-transfers). These copies have the following restrictions on opaque resources:<!-- d3d12-review-inline:end:resources:editor-20261218:2796:modified:prose --></ins>

- No MSAA resources
- No depth-stencil resources
- Formats must have a power-of-two element size
- Volume textures must have only a single mip-level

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

<ins><!-- d3d12-review-inline:begin:resources:RH-API-unmap-intro:0:modified:migration-5ac5df3c87116e67-0 -->Releases a mapping reference for the specified subresource. The CPU address lifetime follows the nested-mapping rules of `Map`.<!-- d3d12-review-inline:end:resources:RH-API-unmap-intro:0:modified:migration-5ac5df3c87116e67-0 --></ins>

#### Parameters

`Subresource`

Specifies the index of the subresource.

[`pWrittenRange`](#cpu-range)

A pointer to a [`D3D12_RANGE`](#cpu-range) structure that describes the range of memory to unmap.

This indicates the region the CPU might have modified, and the coordinates are subresource-relative. A null pointer indicates the entire subresource might have been modified by the CPU. It is valid to specify the CPU didn't write any data by passing a range where **End** is less than or equal to **Begin**.

This parameter is only used by tooling, and not for correctness of the actual unmap operation.

#### Return values

None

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

<ins><!-- d3d12-review-inline:begin:resources:A-allocation-parameters:5 -->An array of `D3D12_RESOURCE_DESC` structures that describe the resources to get info about.<!-- d3d12-review-inline:end:resources:A-allocation-parameters:5 --></ins>

#### Return values

A [`D3D12_RESOURCE_ALLOCATION_INFO`](#d3d12-resource-allocation-info) structure that provides info about video memory allocated for the specified array of resources.

If an error occurs, then **`D3D12_RESOURCE_ALLOCATION_INFO::SizeInBytes`** equals `UINT64_MAX`.

#### Allocation rules

When you're using [CreatePlacedResource](resources.md#create-placed-resource), your application must use **GetResourceAllocationInfo** in order to understand the size and alignment characteristics of texture resources. The results of this method vary depending on the particular adapter, and must be treated as unique to this adapter and driver version.

Your application can't use the output of **GetResourceAllocationInfo** to understand packed mip properties of textures. To understand packed mip properties of textures, your application must use [GetResourceTiling](#get-resource-tiling).

Texture resource sizes significantly differ from the information returned by **GetResourceTiling**, because some adapter architectures allocate extra memory for textures to reduce the effective bandwidth during common rendering scenarios. This even includes textures that have constraints on their texture layouts, or have standardized texture layouts. That extra memory can't be sparsely mapped nor remapped by an application using [CreateReservedResource](#create-reserved-resource) and [UpdateTileMappings](#update-tile-mappings), so it isn't reported by **GetResourceTiling**.

Your application can forgo using **GetResourceAllocationInfo** for buffer resources ([`D3D12_RESOURCE_DIMENSION_BUFFER`](resources.md#resource-dimensions)) when not using [Tight Alignment](resources.md#tight-alignment). Buffers that are not tightly aligned have the same size on all adapters, which is merely the smallest multiple of 64KB that's greater or equal to [`D3D12_RESOURCE_DESC::Width`](resources.md#resource-description).

When multiple resource descriptions are passed in, the C++ algorithm for calculating a structure size and alignment are used. For example, a three-element array with two tiny 64KB-aligned resources and a tiny 4MB-aligned resource, reports differing sizes based on the order of the array. If the 4MB aligned resource is in the middle, then the resulting **<ins><!-- d3d12-review-inline:begin:resources:A-allocation-rules:4:modified:source-8161d53d67c8ebbf-0-0 -->SizeInBytes<!-- d3d12-review-inline:end:resources:A-allocation-rules:4:modified:source-8161d53d67c8ebbf-0-0 --></ins>** is 12MB. Otherwise, the resulting **<ins><!-- d3d12-review-inline:begin:resources:A-allocation-rules:4:modified:source-8161d53d67c8ebbf-1-0 -->SizeInBytes<!-- d3d12-review-inline:end:resources:A-allocation-rules:4:modified:source-8161d53d67c8ebbf-1-0 --></ins>** is 8MB. The **Alignment** returned would always be 4MB, because it's the superset of all alignments in the resource array.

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N003:0:authored:migration-2495c72f17337f23-0 -->The extended methods return the same aggregate result as the
[base allocation query](#get-resource-allocation-info), using its ordered
aggregate size/alignment rules. When supplied,
`pResourceAllocationInfo1` has `numResourceDescs` entries. Each entry describes
that resource's aligned offset in the aggregate, required alignment and size.
The output is optional.<!-- d3d12-review-inline:end:resources:RQ-N003:0:authored:migration-2495c72f17337f23-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-N004:0:authored:migration-4d3d8080da87f6be-0 -->The returned aggregate uses `SizeInBytes == UINT64_MAX` to report an error.
Only a successful query establishes usable aggregate and per-resource results;
an error does not promise that every optional array element was cleared.<!-- d3d12-review-inline:end:resources:RQ-N004:0:authored:migration-4d3d8080da87f6be-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-I01:0:modified:migration-e67ea83c733b90b5-0 -->Gets rich info about the size and alignment of memory required for a collection of resources on this adapter.<!-- d3d12-review-inline:end:resources:RQ-I01:0:modified:migration-e67ea83c733b90b5-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:RQ-N006:0:authored:migration-11a8b4011a2d1282-0 -->`visibleMask`

See `visibleMask` in [base query](#get-resource-allocation-info).

`numResourceDescs`

See `numResourceDescs` in [base query](#get-resource-allocation-info).

`pResourceDescs`

See `pResourceDescs` in [base query](#get-resource-allocation-info).

`pResourceAllocationInfo1`

Optional array that receives the [per-resource results](#allocation-info-variants), in input order.<!-- d3d12-review-inline:end:resources:RQ-N006:0:authored:migration-11a8b4011a2d1282-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N007:0:authored:migration-93e408cd1cf71d58-0 -->Returns the aggregate `D3D12_RESOURCE_ALLOCATION_INFO`. See
[extended allocation information](#allocation-info-variants) for the result rules.<!-- d3d12-review-inline:end:resources:RQ-N007:0:authored:migration-93e408cd1cf71d58-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N009:0:authored:migration-d73676b62b5bcea1-0 -->This method extends GetResourceAllocationInfo1 to accept
`D3D12_RESOURCE_DESC1` input descriptions, including their sampler feedback
mip region fields.<!-- d3d12-review-inline:end:resources:RQ-N009:0:authored:migration-d73676b62b5bcea1-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:RQ-N010:0:authored:migration-220a874917db5ad7-0 -->`visibleMask`

See `visibleMask` in [GetResourceAllocationInfo1](#get-resource-allocation-info1).

`numResourceDescs`

See `numResourceDescs` in [GetResourceAllocationInfo1](#get-resource-allocation-info1).

`pResourceDescs`

Input array of `numResourceDescs` [`D3D12_RESOURCE_DESC1`](#extended-description) structures.

`pResourceAllocationInfo1`

See `pResourceAllocationInfo1` in [GetResourceAllocationInfo1](#get-resource-allocation-info1).<!-- d3d12-review-inline:end:resources:RQ-N010:0:authored:migration-220a874917db5ad7-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N011:0:authored:migration-c2936e8e926a06df-0 -->Returns the aggregate `D3D12_RESOURCE_ALLOCATION_INFO`, with optional
`D3D12_RESOURCE_ALLOCATION_INFO1` results. See
[extended allocation information](#allocation-info-variants) for the result rules.<!-- d3d12-review-inline:end:resources:RQ-N011:0:authored:migration-c2936e8e926a06df-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N013:0:authored:migration-b275d94e62c297c6-0 -->This method extends GetResourceAllocationInfo2 with per-resource castable format
lists, so allocation reflection can account for the format list used for
resource creation.<!-- d3d12-review-inline:end:resources:RQ-N013:0:authored:migration-b275d94e62c297c6-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:RQ-N014:0:authored:migration-84a084d4e60a164b-0 -->`visibleMask`

See `visibleMask` in [GetResourceAllocationInfo2](#get-resource-allocation-info2).

`numResourceDescs`

See `numResourceDescs` in [GetResourceAllocationInfo2](#get-resource-allocation-info2).

`pResourceDescs`

See `pResourceDescs` in [GetResourceAllocationInfo2](#get-resource-allocation-info2).

`pNumCastableFormats`

When supplied, has one count per resource description.

`ppCastableFormats`

When supplied, has one pointer to each resource's contiguous `DXGI_FORMAT` list. Each count and list must agree and satisfy the [resource format-casting contract](formats.md#cast-lists). Omitted lists use the ordinary no-explicit-list rules.

`pResourceAllocationInfo1`

See `pResourceAllocationInfo1` in [GetResourceAllocationInfo2](#get-resource-allocation-info2).<!-- d3d12-review-inline:end:resources:RQ-N014:0:authored:migration-84a084d4e60a164b-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N015:0:authored:migration-3838746e8785c224-0 -->Returns the aggregate allocation information and optional per-resource results.
See [extended allocation information](#allocation-info-variants).<!-- d3d12-review-inline:end:resources:RQ-N015:0:authored:migration-3838746e8785c224-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:layout621:25:authored:allocation -->Computes [allocation requirements](#allocation-info-variants) for resources described by `D3D12_RESOURCE_DESC2`, including textures with GUID layouts.<!-- d3d12-review-inline:end:resources:layout621:25:authored:allocation --></ins>

#### Parameters

`visibleMask`

<ins><!-- d3d12-review-inline:begin:resources:layout621:26:authored:visibleMask -->Node visibility mask as in [GetResourceAllocationInfo3](#get-resource-allocation-info3).<!-- d3d12-review-inline:end:resources:layout621:26:authored:visibleMask --></ins>

`numResourceDescs`

<ins><!-- d3d12-review-inline:begin:resources:layout621:27:authored:numResourceDescs -->Number of resource descriptions.<!-- d3d12-review-inline:end:resources:layout621:27:authored:numResourceDescs --></ins>

`pResourceDescs`

<ins><!-- d3d12-review-inline:begin:resources:layout621:28:authored:pResourceDescs -->Input array of `numResourceDescs` [resource descriptions](#resource-desc2). For a GUID layout, supply the same `LayoutGuid` that will be used for placement.<!-- d3d12-review-inline:end:resources:layout621:28:authored:pResourceDescs --></ins>

`pNumCastableFormats`

<ins><!-- d3d12-review-inline:begin:resources:layout621:29:authored:pNumCastableFormats -->Optional input array of format counts, one per description.<!-- d3d12-review-inline:end:resources:layout621:29:authored:pNumCastableFormats --></ins>

`ppCastableFormats`

<ins><!-- d3d12-review-inline:begin:resources:layout621:30:authored:ppCastableFormats -->Optional input array of pointers to [castable format lists](formats.md#cast-lists), one per description. The count and list rules of [GetResourceAllocationInfo3](#get-resource-allocation-info3) apply.<!-- d3d12-review-inline:end:resources:layout621:30:authored:ppCastableFormats --></ins>

`pResourceAllocationInfo1`

<ins><!-- d3d12-review-inline:begin:resources:layout621:31:authored:pResourceAllocationInfo1 -->Optional output array of `numResourceDescs` per-resource allocation results.<!-- d3d12-review-inline:end:resources:layout621:31:authored:pResourceAllocationInfo1 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:32:authored:allocation-results -->Returns the aggregate allocation information. The [GetResourceAllocationInfo3](#get-resource-allocation-info3) result rules apply.<!-- d3d12-review-inline:end:resources:layout621:32:authored:allocation-results --></ins>

<a id="resource-query-helpers"></a>

## Resource query and CPU transfer helpers

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:3068:modified:prose -->[Allocation queries](#allocation-info) report adapter-specific storage requirements. [Copyable footprints](#copyable-footprints) describe an adapter-independent transfer layout. Description and heap property queries report public resource and heap properties. [CPU subresource transfers](#cpu-subresource-transfers) copy bytes synchronously without submitting a GPU copy command.<!-- d3d12-review-inline:end:resources:editor-20261218:3068:modified:prose --></ins>

<a id="copyable-footprints"></a>

### Copyable footprint results

```cpp
typedef struct D3D12_SUBRESOURCE_FOOTPRINT
{
    DXGI_FORMAT Format;
    UINT Width;
    UINT Height;
    UINT Depth;
    UINT RowPitch;
} D3D12_SUBRESOURCE_FOOTPRINT;

typedef struct D3D12_PLACED_SUBRESOURCE_FOOTPRINT
{
    UINT64 Offset;
    D3D12_SUBRESOURCE_FOOTPRINT Footprint;
} D3D12_PLACED_SUBRESOURCE_FOOTPRINT;
```

<ins><!-- d3d12-review-inline:begin:resources:RQ-N017:0:authored:migration-b5fdc260886e4367-0 -->`Format`, `Width`, `Height` and `Depth` describe the copied subresource or
format plane. `RowPitch` is its padded byte stride. `Offset` places that
footprint in the transfer buffer.<!-- d3d12-review-inline:end:resources:RQ-N017:0:authored:migration-b5fdc260886e4367-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-N018:0:authored:migration-d094cb311c7efd1d-0 -->Row pitch is aligned to `D3D12_TEXTURE_DATA_PITCH_ALIGNMENT`; planar formats
can require the larger placement-aligned pitch. Subresource placements are
computed using `D3D12_TEXTURE_DATA_PLACEMENT_ALIGNMENT` before adding
`BaseOffset`. The returned total span excludes that added base offset.<!-- d3d12-review-inline:end:resources:RQ-N018:0:authored:migration-d094cb311c7efd1d-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-I07:0:modified:migration-e9575d5fbe04b8ae-0 -->Gets a resource layout that can be copied.<!-- d3d12-review-inline:end:resources:RQ-I07:0:modified:migration-e9575d5fbe04b8ae-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-N020:0:authored:migration-6625d2208973b303-0 -->The helper supports size-only
queries by allowing each output pointer to be omitted independently.<!-- d3d12-review-inline:end:resources:RQ-N020:0:authored:migration-6625d2208973b303-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:RQ-N021:0:authored:migration-16a1e11ce1a71a9f-0 -->`pResourceDesc`

Supplies the resource description.

`FirstSubresource`

First subresource in the selected range.

`NumSubresources`

Number of entries in the selected range. A nonempty range starting at `FirstSubresource` and containing `NumSubresources` entries must fit the resource's actual [subresource count](#subresources).<!-- d3d12-review-inline:end:resources:RQ-N021:0:authored:migration-16a1e11ce1a71a9f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-N022:0:authored:migration-9f0a6a416de3cf83-0 -->`BaseOffset`

Added to each returned placed offset.

`pLayouts`

Optional output array of `NumSubresources` placed footprints.

`pNumRows`

Optional output array of `NumSubresources` row counts.

`pRowSizeInBytes`

Optional output array of `NumSubresources` unpadded row byte sizes. Block-compressed rows and format planes must not be interpreted as ordinary pixel rows.<!-- d3d12-review-inline:end:resources:RQ-N022:0:authored:migration-9f0a6a416de3cf83-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-N023:0:authored:migration-136ec6b750ac3a7a-0 -->`pRowSizeInBytes` and `RowPitch` are distinct: a 32-pixel-wide row with four
bytes per pixel has 128 unpadded bytes but a 256-byte pitch under the ordinary
pitch alignment rule.

`pTotalBytes`

When supplied, receives the total
[transfer span](#copyable-footprints), not an adapter allocation size.<!-- d3d12-review-inline:end:resources:RQ-N023:0:authored:migration-136ec6b750ac3a7a-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N024:0:authored:migration-d8c2eba40d06da47-0 -->This method returns no value. An invalid or unsupported description, or an
invalid nonempty subresource range, is reported by `UINT64_MAX` in
`pTotalBytes` when that output is supplied.<!-- d3d12-review-inline:end:resources:RQ-N024:0:authored:migration-d8c2eba40d06da47-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N026:0:authored:migration-ce61985694ea44bf-0 -->This method uses the same [copyable-layout contract](#copyable-footprints)
with an extended resource description.<!-- d3d12-review-inline:end:resources:RQ-N026:0:authored:migration-ce61985694ea44bf-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:RQ-N027:0:authored:migration-3973f7af41c32ecf-0 -->`pResourceDesc`

Points to a `D3D12_RESOURCE_DESC1`.

`FirstSubresource`

See `FirstSubresource` in [GetCopyableFootprints](#get-copyable-footprints).

`NumSubresources`

See `NumSubresources` in [GetCopyableFootprints](#get-copyable-footprints).

`BaseOffset`

See `BaseOffset` in [GetCopyableFootprints](#get-copyable-footprints).

`pLayouts`

See `pLayouts` in [GetCopyableFootprints](#get-copyable-footprints).

`pNumRows`

See `pNumRows` in [GetCopyableFootprints](#get-copyable-footprints).

`pRowSizeInBytes`

See `pRowSizeInBytes` in [GetCopyableFootprints](#get-copyable-footprints).

`pTotalBytes`

See `pTotalBytes` in [GetCopyableFootprints](#get-copyable-footprints).<!-- d3d12-review-inline:end:resources:RQ-N027:0:authored:migration-3973f7af41c32ecf-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N028:0:authored:migration-3fec240fad8b0749-0 -->This method returns no value. The same optional `pTotalBytes` error sentinel
applies.<!-- d3d12-review-inline:end:resources:RQ-N028:0:authored:migration-3fec240fad8b0749-0 --></ins>

<a id="get-copyable-footprints2"></a>

### ID3D12Device16::GetCopyableFootprints2

#### Declaration

```cpp
void GetCopyableFootprints2(
    const D3D12_RESOURCE_DESC2*,
    UINT FirstSubresource,
    UINT NumSubresources,
    UINT64 BaseOffset,
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT*,
    UINT* pNumRows,
    UINT64* pRowSizeInBytes,
    UINT64* pTotalBytes);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resources:layout621:33:authored:footprints -->The [GetCopyableFootprints1](#get-copyable-footprints1) rules apply. The results describe the copy buffer. To obtain the texture’s own row pitches and plane offsets for a row-major GUID, use [GetRowMajorTextureLayoutInfo](#get-row-major-texture-layout-info).<!-- d3d12-review-inline:end:resources:layout621:33:authored:footprints --></ins>

#### Parameters

First parameter

<ins><!-- d3d12-review-inline:begin:resources:layout621:34:authored:first-input -->Required input. Points to a [`D3D12_RESOURCE_DESC2`](#resource-desc2).<!-- d3d12-review-inline:end:resources:layout621:34:authored:first-input --></ins>

`FirstSubresource`

<ins><!-- d3d12-review-inline:begin:resources:layout621:35:authored:FirstSubresource -->Index of the first [subresource](#subresources) to copy.<!-- d3d12-review-inline:end:resources:layout621:35:authored:FirstSubresource --></ins>

`NumSubresources`

<ins><!-- d3d12-review-inline:begin:resources:layout621:36:authored:NumSubresources -->Number of consecutive subresources. A nonempty range must fit within the resource.<!-- d3d12-review-inline:end:resources:layout621:36:authored:NumSubresources --></ins>

`BaseOffset`

<ins><!-- d3d12-review-inline:begin:resources:layout621:37:authored:BaseOffset -->Byte offset added to each placed footprint’s offset.<!-- d3d12-review-inline:end:resources:layout621:37:authored:BaseOffset --></ins>

Fifth parameter

<ins><!-- d3d12-review-inline:begin:resources:layout621:38:authored:fifth-output -->Optional output array of `NumSubresources` [placed footprints](#copyable-footprints).<!-- d3d12-review-inline:end:resources:layout621:38:authored:fifth-output --></ins>

`pNumRows`

<ins><!-- d3d12-review-inline:begin:resources:layout621:39:authored:pNumRows -->Optional output array of `NumSubresources` row counts.<!-- d3d12-review-inline:end:resources:layout621:39:authored:pNumRows --></ins>

`pRowSizeInBytes`

<ins><!-- d3d12-review-inline:begin:resources:layout621:40:authored:pRowSizeInBytes -->Optional output array of `NumSubresources` unpadded row sizes in bytes.<!-- d3d12-review-inline:end:resources:layout621:40:authored:pRowSizeInBytes --></ins>

`pTotalBytes`

<ins><!-- d3d12-review-inline:begin:resources:layout621:41:authored:pTotalBytes -->Optional output. Receives the [transfer span](#copyable-footprints), excluding `BaseOffset`.<!-- d3d12-review-inline:end:resources:layout621:41:authored:pTotalBytes --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:42:authored:footprint-results -->The method returns no value. For an invalid or unsupported description or an invalid nonempty subresource range, the method writes `UINT64_MAX` to `*pTotalBytes` if supplied.<!-- d3d12-review-inline:end:resources:layout621:42:authored:footprint-results --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:layout621:43:authored:Offset -->Byte offset of the subresource from the start of the texture.<!-- d3d12-review-inline:end:resources:layout621:43:authored:Offset --></ins>

`RowPitch`

<ins><!-- d3d12-review-inline:begin:resources:layout621:44:authored:RowPitch -->Distance in bytes between successive rows, including padding.<!-- d3d12-review-inline:end:resources:layout621:44:authored:RowPitch --></ins>

`HeightInRows`

<ins><!-- d3d12-review-inline:begin:resources:layout621:45:authored:HeightInRows -->Physical height of this plane in rows.<!-- d3d12-review-inline:end:resources:layout621:45:authored:HeightInRows --></ins>

`SizeInBytes`

<ins><!-- d3d12-review-inline:begin:resources:layout621:46:authored:SizeInBytes -->Storage occupied by the subresource in bytes, including padding.<!-- d3d12-review-inline:end:resources:layout621:46:authored:SizeInBytes --></ins>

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

#### Parameters

`pResourceDesc`

<ins><!-- d3d12-review-inline:begin:resources:layout621:47:authored:pResourceDesc -->Required input. Describes a texture with `Layout` set to `D3D12_TEXTURE_LAYOUT_GUID` and a supported row-major `LayoutGuid`.<!-- d3d12-review-inline:end:resources:layout621:47:authored:pResourceDesc --></ins>

`FirstSubresource`

<ins><!-- d3d12-review-inline:begin:resources:layout621:48:authored:FirstSubresource -->Must be zero.<!-- d3d12-review-inline:end:resources:layout621:48:authored:FirstSubresource --></ins>

`NumSubresources`

<ins><!-- d3d12-review-inline:begin:resources:layout621:49:authored:NumSubresources -->Must be 1, or 2 for a two-plane format.<!-- d3d12-review-inline:end:resources:layout621:49:authored:NumSubresources --></ins>

`pLayoutInfo`

<ins><!-- d3d12-review-inline:begin:resources:layout621:50:authored:pLayoutInfo -->Output. Supply storage for `NumSubresources` [layout records](#row-major-texture-layout-info) in subresource order.<!-- d3d12-review-inline:end:resources:layout621:50:authored:pLayoutInfo --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:51:authored:row-results -->For the public row-major GUID, the method returns `S_OK` on success. The method returns `E_INVALIDARG` for a null pointer, a buffer, a different `Layout`, a null layout GUID, a nonzero `FirstSubresource` or a count outside the range 1 through 2. It propagates texture description validation errors. For other GUIDs, the method returns `E_INVALIDARG` if the driver lacks the row-major layout query and otherwise returns the driver’s result.<!-- d3d12-review-inline:end:resources:layout621:51:authored:row-results --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N030:0:authored:migration-e38759969eb30c75-0 -->`nodeMask`

Selects one API-visible node; zero selects node zero.

`heapType`

Must be a recognized non-custom type, not
`D3D12_HEAP_TYPE_CUSTOM`. The method derives properties from the selected
node's architecture.<!-- d3d12-review-inline:end:resources:RQ-N030:0:authored:migration-e38759969eb30c75-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N031:0:authored:migration-0a37775b0558d1ef-0 -->For valid input, the returned `Type` is `D3D12_HEAP_TYPE_CUSTOM`.
Creation and visibility masks identify the selected node, including normalized
one-bit masks for input zero. The CPU-page property and memory pool are:<!-- d3d12-review-inline:end:resources:RQ-N031:0:authored:migration-0a37775b0558d1ef-0 --></ins>

<!-- d3d12-review-alert:begin:resources:RQ-N032:0:authored:migration-5b6650104206b9b2-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Input heap type | Discrete / non-UMA | UMA, not cache-coherent | Cache-coherent UMA |
> |---|---|---|---|
> | `DEFAULT` | `NOT_AVAILABLE`, `L1` | `NOT_AVAILABLE`, `L0` | `NOT_AVAILABLE`, `L0` |
> | `UPLOAD` | `WRITE_COMBINE`, `L0` | `WRITE_COMBINE`, `L0` | `WRITE_BACK`, `L0` |
> | `READBACK` | `WRITE_BACK`, `L0` | `WRITE_BACK`, `L0` | `WRITE_BACK`, `L0` |
> | `GPU_UPLOAD` | `WRITE_COMBINE`, `L1` | `WRITE_COMBINE`, `L0` | `WRITE_BACK`, `L0` |

<!-- d3d12-review-alert:end:resources:RQ-N032:0:authored:migration-5b6650104206b9b2-0 -->

<ins><!-- d3d12-review-inline:begin:resources:RQ-N033:0:authored:migration-0dd3b72615845b77-0 -->The table uses the corresponding `D3D12_CPU_PAGE_PROPERTY_*` and
`D3D12_MEMORY_POOL_*` values. Reflecting GPU upload properties is separate
from the [capability to create GPU upload heaps](#gpu-upload).<!-- d3d12-review-inline:end:resources:RQ-N033:0:authored:migration-0dd3b72615845b77-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-R01:0:authored:migration-242493ddb28508fb-0 -->Invalid node masks or heap types return an unusable property record rather
than an `HRESULT`. Its `Type` is not `D3D12_HEAP_TYPE_CUSTOM`. Such a result
must not be used as valid custom-heap properties. No valid values for its
other fields are established by the failed query.<!-- d3d12-review-inline:end:resources:RQ-R01:0:authored:migration-242493ddb28508fb-0 --></ins>

<a id="heap-get-desc"></a>

### ID3D12Heap::GetDesc

#### Declaration

```cpp
D3D12_HEAP_DESC GetDesc();
```

#### Behavior

Gets the heap description.

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N035:0:authored:migration-7d9a028957a3e3c1-0 -->Returns its public `D3D12_HEAP_DESC`: size, public heap properties, alignment
and flags. The result can differ from unnormalized creation input. For non-custom heap types it does not
expose hidden effective custom properties. Use
[GetCustomHeapProperties](#get-custom-heap-properties) for that translation.<!-- d3d12-review-inline:end:resources:RQ-N035:0:authored:migration-7d9a028957a3e3c1-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-R04:0:authored:migration-36ece8192a83baf2-0 -->For resources created through the legacy initial state path, the returned
`Flags` omit `D3D12_RESOURCE_FLAG_RAYTRACING_ACCELERATION_STRUCTURE`. This
preserves the legacy API-visible flags rather than exposing the runtime's
internal acceleration structure usage flag.<!-- d3d12-review-inline:end:resources:RQ-R04:0:authored:migration-36ece8192a83baf2-0 --></ins>

<a id="resource-get-desc1"></a>

### ID3D12Resource2::GetDesc1

#### Declaration

```cpp
D3D12_RESOURCE_DESC1 GetDesc1();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resources:RQ-N037:0:authored:migration-687fd4ecfb3cdf43-0 -->Returns the resource's public extended description. It follows
[GetDesc](#resource-get-desc) and additionally reports the sampler feedback
mip region in `D3D12_RESOURCE_DESC1`.<!-- d3d12-review-inline:end:resources:RQ-N037:0:authored:migration-687fd4ecfb3cdf43-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N038:0:authored:migration-824fdf953eab144e-0 -->Returns the stored API-visible description after applicable creation
normalization and compatibility rules.<!-- d3d12-review-inline:end:resources:RQ-N038:0:authored:migration-824fdf953eab144e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-R02:0:authored:migration-467a9ef1fa3bbe9e-0 -->Like `GetDesc`, this method omits
`D3D12_RESOURCE_FLAG_RAYTRACING_ACCELERATION_STRUCTURE` from the returned
`Flags` for resources created through the legacy initial state path.<!-- d3d12-review-inline:end:resources:RQ-R02:0:authored:migration-467a9ef1fa3bbe9e-0 --></ins>

<a id="resource-get-desc2"></a>

### ID3D12Resource3::GetDesc2

#### Declaration

```cpp
D3D12_RESOURCE_DESC2 GetDesc2();
```

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:52:authored:reflection -->Returns the [resource description](#resource-desc2) with the same normalization and flag handling as [GetDesc1](#resource-get-desc1). `LayoutGuid` identifies the texture layout or is `D3D12_GUID_TEXTURE_LAYOUT_NULL` if the resource does not use a GUID layout.<!-- d3d12-review-inline:end:resources:layout621:52:authored:reflection --></ins>

<a id="get-castable-formats-count"></a>

### ID3D12Resource3::GetCastableFormatsCount

#### Declaration

```cpp
UINT32 GetCastableFormatsCount();
```

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:53:authored:cast-count -->Returns the number of entries in the resource’s explicit [castable format list](formats.md#cast-lists), or zero if the resource has no list.<!-- d3d12-review-inline:end:resources:layout621:53:authored:cast-count --></ins>

<a id="get-castable-formats"></a>

### ID3D12Resource3::GetCastableFormats

#### Declaration

```cpp
HRESULT GetCastableFormats(DXGI_FORMAT* pCastableFormats);
```

#### Parameters

`pCastableFormats`

<ins><!-- d3d12-review-inline:begin:resources:layout621:54:authored:pCastableFormats -->Input/output. Supply a non-null array with room for the number of entries returned by [GetCastableFormatsCount](#get-castable-formats-count). The method copies the formats into the array in list order.<!-- d3d12-review-inline:end:resources:layout621:54:authored:pCastableFormats --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:55:authored:cast-results -->The method returns `S_OK` on success or `E_POINTER` if `pCastableFormats` is null.<!-- d3d12-review-inline:end:resources:layout621:55:authored:cast-results --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:layout621:56:authored:IsRowMajor -->If true, the subresource uses row-major storage. If false, ignore the remaining fields.<!-- d3d12-review-inline:end:resources:layout621:56:authored:IsRowMajor --></ins>

`Offset`

<ins><!-- d3d12-review-inline:begin:resources:layout621:57:authored:Offset -->Byte offset of the subresource from the start of the underlying allocation.<!-- d3d12-review-inline:end:resources:layout621:57:authored:Offset --></ins>

`RowPitch`

<ins><!-- d3d12-review-inline:begin:resources:layout621:58:authored:RowPitch -->Distance in bytes between consecutive rows.<!-- d3d12-review-inline:end:resources:layout621:58:authored:RowPitch --></ins>

`Width`

<ins><!-- d3d12-review-inline:begin:resources:layout621:59:authored:Width -->Width in texels after plane subsampling and mip reduction.<!-- d3d12-review-inline:end:resources:layout621:59:authored:Width --></ins>

`Height`

<ins><!-- d3d12-review-inline:begin:resources:layout621:60:authored:Height -->Height in rows after plane subsampling and mip reduction.<!-- d3d12-review-inline:end:resources:layout621:60:authored:Height --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:layout621:61:authored:opaque -->Query the resource for `ID3D12ResourceOpaqueTextureLayout` using `QueryInterface`. For a texture created with `D3D12_TEXTURE_LAYOUT_UNKNOWN`, the method reports whether the implementation can identify row-major storage for each requested subresource. See [mapping opaque textures](#mapping-opaque-textures).<!-- d3d12-review-inline:end:resources:layout621:61:authored:opaque --></ins>

#### Parameters

`FirstSubresource`

<ins><!-- d3d12-review-inline:begin:resources:layout621:62:authored:FirstSubresource -->Index of the first [subresource](#subresources) to inspect.<!-- d3d12-review-inline:end:resources:layout621:62:authored:FirstSubresource --></ins>

`NumSubresources`

<ins><!-- d3d12-review-inline:begin:resources:layout621:63:authored:NumSubresources -->Number of consecutive subresources. The range must be nonempty and within the texture.<!-- d3d12-review-inline:end:resources:layout621:63:authored:NumSubresources --></ins>

`pLayoutInfo`

<ins><!-- d3d12-review-inline:begin:resources:layout621:64:authored:pLayoutInfo -->Output. Supply storage for `NumSubresources` [layout records](#opaque-texture-row-major-layout-info). Entry `i` describes subresource `FirstSubresource + i`.<!-- d3d12-review-inline:end:resources:layout621:64:authored:pLayoutInfo --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:65:authored:opaque-results -->The method returns `S_OK` on success, including when `IsRowMajor` is false. It returns `E_INVALIDARG` for a null output pointer, a buffer, a texture with another `Layout`, a zero count or a range extending beyond `D3D12_REQ_SUBRESOURCES`.<!-- d3d12-review-inline:end:resources:layout621:65:authored:opaque-results --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N040:0:authored:migration-833a0d179fc2ee38-0 -->Either output may be omitted. This follows the public [heap description](#heap-get-desc), not hidden driver properties, and does not return a heap interface.

`pHeapProperties`

On success, receives the public backing heap properties.

`pHeapFlags`

On success, receives the public backing heap flags.<!-- d3d12-review-inline:end:resources:RQ-N040:0:authored:migration-833a0d179fc2ee38-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N041:0:authored:migration-326b6c64e9d04603-0 -->Returns `S_OK` for a placed or committed resource, including when both
outputs are null. A reserved resource returns `E_INVALIDARG`, even if both
outputs are omitted. Its tile mappings do not identify one backing heap.<!-- d3d12-review-inline:end:resources:RQ-N041:0:authored:migration-326b6c64e9d04603-0 --></ins>

<a id="cpu-subresource-transfers"></a>

### Common CPU subresource transfer contract

<a id="shared-cpu-subresource-transfer-contract"></a>

<ins><!-- d3d12-review-inline:begin:resources:RQ-N042:0:authored:migration-2c39b1073702b653-0 -->ReadFromSubresource and WriteToSubresource use the CPU to copy between linear
application memory and a texture subresource. See [CPU access and mapping](#cpu-access).
Buffers, reserved resources and heaps without CPU access are not supported.<!-- d3d12-review-inline:end:resources:RQ-N042:0:authored:migration-2c39b1073702b653-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-N043:0:authored:migration-33319e6f9650346d-0 -->CPU transfers exclude multisampled, depth/stencil, video-reference-only and
sampler feedback resources. The format must support CPU layout conversion.
Opaque volume textures must have only one mip level.<!-- d3d12-review-inline:end:resources:RQ-N043:0:authored:migration-33319e6f9650346d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-R03:0:authored:migration-9f686ea4c3a212c4-0 -->A texture in a custom, CPU-accessible `D3D12_MEMORY_POOL_L1` heap is also
excluded on Resource Heap Tier 1 when GPU upload heaps are not supported.<!-- d3d12-review-inline:end:resources:RQ-R03:0:authored:migration-9f686ea4c3a212c4-0 --></ins>

These routines will rearrange texture data between a row-major layout and an undefined resource layout. The operation is synchronous, <ins><!-- d3d12-review-inline:begin:resources:RQ-I08:0:modified:source-59b7c6004a2f2fba-0-0 -->meaning that<!-- d3d12-review-inline:end:resources:RQ-I08:0:modified:source-59b7c6004a2f2fba-0-0 --></ins> the memory is copied by the time the function <ins><!-- d3d12-review-inline:begin:resources:RQ-I08:0:modified:source-59b7c6004a2f2fba-1-0 -->returns<!-- d3d12-review-inline:end:resources:RQ-I08:0:modified:source-59b7c6004a2f2fba-1-0 --></ins>. So, the application should keep CPU scheduling in mind. The application can always break up the copying into smaller regions or schedule this operation in another task.

<ins><!-- d3d12-review-inline:begin:resources:RQ-N044:0:authored:migration-3fac3a4db27d95af-0 -->Under legacy state tracking, textures must be in `D3D12_RESOURCE_STATE_COMMON`
for these CPU operations.
The resource should first be mapped using Map. Mapping with a null output
pointer can cache information across repeated transfers. The copy helpers
also perform their own internal mapping work. They do not enqueue a GPU copy
or establish completion of outstanding GPU uses.<!-- d3d12-review-inline:end:resources:RQ-N044:0:authored:migration-3fac3a4db27d95af-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-N045:0:authored:migration-d87ad449a4e3c8cc-0 -->An otherwise valid empty box is a no-op. Null box pointers select the entire
source or destination subresource. Nonempty boxes must fit that subresource
and meet its format's coordinate alignment. Application memory and byte
pitches must describe the copied region.<!-- d3d12-review-inline:end:resources:RQ-N045:0:authored:migration-d87ad449a4e3c8cc-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N047:0:authored:migration-62d74a21b807dd3a-0 -->The [common CPU copy requirements](#cpu-subresource-transfers) apply.

`DstSubresource`

Selects the destination texture subresource.

`pDstBox`

Selects its destination region, or null for the full subresource.

`pSrcData`

Points to the linear source data.

`SrcRowPitch`

Byte distance between successive rows.

`SrcDepthPitch`

Byte distance between successive depth slices.<!-- d3d12-review-inline:end:resources:RQ-N047:0:authored:migration-62d74a21b807dd3a-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N048:0:authored:migration-dd82c8568ef01407-0 -->Returns `S_OK` after a successful synchronous copy or valid no-op. Otherwise,
it returns an error [`HRESULT`](devices-and-capabilities.md#api-result-codes).<!-- d3d12-review-inline:end:resources:RQ-N048:0:authored:migration-dd82c8568ef01407-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N050:0:authored:migration-76edd8c404f633ee-0 -->The [common CPU copy requirements](#cpu-subresource-transfers) apply.

`pDstData`

Points to the linear destination.

`DstRowPitch`

Byte distance between successive rows.

`DstDepthPitch`

Byte distance between successive depth slices.

`SrcSubresource`

Selects the source texture subresource.

`pSrcBox`

Optional. Selects the source region. Null selects the full source subresource, not a destination region.<!-- d3d12-review-inline:end:resources:RQ-N050:0:authored:migration-76edd8c404f633ee-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:RQ-N051:0:authored:migration-cd9426e17e787c71-0 -->Returns `S_OK` after a successful synchronous copy or valid no-op. Otherwise,
it returns an error [`HRESULT`](devices-and-capabilities.md#api-result-codes).<!-- d3d12-review-inline:end:resources:RQ-N051:0:authored:migration-cd9426e17e787c71-0 --></ins>

<a id="tight-alignment"></a>

## Tight resource alignment

<ins><!-- d3d12-review-inline:begin:resources:A-tight-intro:0:authored:opus-tight-intro -->With `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, the driver can select a smaller resource alignment than the ordinary [buffer](#buffer-description) and [texture](#texture-description) alignment rules allow.<!-- d3d12-review-inline:end:resources:A-tight-intro:0:authored:opus-tight-intro --></ins>

<ins><!-- d3d12-review-inline:begin:resources:A-tight-gate:0:authored:migration-070ab9023bbca3a8-0 -->`D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT` is valid only when `D3D12_FEATURE_DATA_TIGHT_ALIGNMENT::SupportTier` reports `D3D12_TIGHT_ALIGNMENT_TIER_1`. The query uses `D3D12_FEATURE_D3D12_TIGHT_ALIGNMENT`.<!-- d3d12-review-inline:end:resources:A-tight-gate:0:authored:migration-070ab9023bbca3a8-0 --></ins>

```cpp
typedef enum D3D12_TIGHT_ALIGNMENT_TIER
{
    D3D12_TIGHT_ALIGNMENT_TIER_NOT_SUPPORTED,
    D3D12_TIGHT_ALIGNMENT_TIER_1                // Tight alignment of buffers supported
} D3D12_TIGHT_ALIGNMENT_TIER;
```

### D3D12_FEATURE_DATA_TIGHT_ALIGNMENT

<ins><!-- d3d12-review-inline:begin:resources:feature-query-layout-D3D12_FEATURE_DATA_TIGHT_ALIGNMENT-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_D3D12_TIGHT_ALIGNMENT` with [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).<!-- d3d12-review-inline:end:resources:feature-query-layout-D3D12_FEATURE_DATA_TIGHT_ALIGNMENT-selector:0:authored:reference-normalization --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_TIGHT_ALIGNMENT
{
    D3D12_TIGHT_ALIGNMENT_TIER SupportTier;
} D3D12_FEATURE_DATA_TIGHT_ALIGNMENT;
```

#### Members

`SupportTier`

<ins><!-- d3d12-review-inline:begin:resources:feature-query-layout-tight-alignment-member:0:authored:reference-normalization -->[out] The reported tight-alignment support tier. `D3D12_TIGHT_ALIGNMENT_TIER_1` enables `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`.<!-- d3d12-review-inline:end:resources:feature-query-layout-tight-alignment-member:0:authored:reference-normalization --></ins>

### Small resource alignment

<!-- d3d12-review-alert:begin:resources:A-tight-small:0:modified:migration-1ea0bf0eceacbd99-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> For alignment selection, a "Small resource" is defined as:
> 1. MUST have UNKNOWN layout.
> 1. A non-MSAA texture MUST NOT be RENDER_TARGET or DEPTH_STENCIL.
> 1. The estimated size of the most-detailed mip level MUST be a total of the larger alignment restriction or less.

<!-- d3d12-review-alert:end:resources:A-tight-small:0:modified:migration-1ea0bf0eceacbd99-0 -->

<ins><!-- d3d12-review-inline:begin:resources:A-tight-small:1 -->The runtime will use an architecture-independent mechanism of size-estimation, that mimics the way standard swizzle and D3D12 tiled resources are sized.
However, the tile sizes will be of the smaller alignment restriction for such calculations. Additional data associated with resources, which is typically associated with compression, will not be added into this size.
For a non-MSAA texture, when this calculated size is <= 64 KiB, the alignment of 4 KiB is permitted.
For an MSAA texture, when this calculated size is <= 4 MiB, the alignment of 64 KiB is permitted.<!-- d3d12-review-inline:end:resources:A-tight-small:1 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:A-tight-range-context:0:authored:migration-da68aeeca5828722-0 -->The placed and committed tables below describe tight driver-selected alignment ranges without an application-requested higher floor. [Nonzero alignment floors](#tight-input-floors) have separate input validation.<!-- d3d12-review-inline:end:resources:A-tight-range-context:0:authored:migration-da68aeeca5828722-0 --></ins>

<a id="placed-resources-1"></a>

### Tight alignment for placed resources

|       Type        | MIN | MAX                                                            |
|-------------------|-----|----------------------------------------------------------------|
|      Buffers      | 8B  | 256B                                                           |
|      Textures     | 8B  | 64KiB (4KiB when it meets the definition of a Small Resource)  |
|        MSAA       | 8B  | 4MiB (64KiB when it meets the definition of a Small Resource)  |

<a id="committed-resources-1"></a>

### Tight alignment for committed resources

Committed resources can also benefit from having their minimum alignment reduced, specifically committed buffers.
There is some nuance here though due to the fact that a heap is implicitly created for each committed resource, and <ins><!-- d3d12-review-inline:begin:resources:A-tight-committed:0:modified:migration-80fcb7d552c97386-0 -->the Windows video memory manager's (VidMM's) minimum alignment<!-- d3d12-review-inline:end:resources:A-tight-committed:0:modified:migration-80fcb7d552c97386-0 --></ins> and size granularity for managing memory is 4KiB.
<ins><!-- d3d12-review-inline:begin:resources:A-tight-committed:0:modified:migration-2e15abd140a2a7a5-1 -->Each committed resource creation call results in 1 allocation.<!-- d3d12-review-inline:end:resources:A-tight-committed:0:modified:migration-2e15abd140a2a7a5-1 --></ins>
<ins><!-- d3d12-review-inline:begin:resources:A-tight-committed:0:modified:migration-7d6fdb8426c65a6a-2 -->The minimum alignment for committed resources is 4KiB or larger.<!-- d3d12-review-inline:end:resources:A-tight-committed:0:modified:migration-7d6fdb8426c65a6a-2 --></ins>


|      Type        | MIN  | MAX                                                            |
|------------------|------|----------------------------------------------------------------|
|     Buffers      | 4KiB | 4KiB                                                           |
|     Textures     | 4KiB | 64KiB (4KiB when it meets the definition of a Small Resource)  |
|       MSAA       | 4KiB | 4MiB (64KiB when it meets the definition of a Small Resource)  |

<!-- d3d12-review-context:begin:resources:requirements-20261218:0:modified:tight-alignment -->
### Tight alignment restrictions

With `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT`, resource creation returns `E_INVALIDARG` if the device reports `D3D12_TIGHT_ALIGNMENT_TIER_NOT_SUPPORTED`, if a nonzero `Alignment` is not a power of two or if `Alignment` exceeds the [maximum input floor](#tight-input-floors) for the resource class.

The flag is incompatible with `D3D12_TEXTURE_LAYOUT_64KB_UNDEFINED_SWIZZLE` and `D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`. These layouts require 64 KiB alignment. Specifying either layout with the flag returns `E_INVALIDARG`, so reserved resources cannot use tight alignment.

Combining the flag with `D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER` generates a debug layer warning. Cross-adapter resources still require 64 KiB alignment, or 4 MiB for MSAA.
<!-- d3d12-review-context:end:resources:requirements-20261218:0:modified:tight-alignment -->

### Nonzero alignment floors

When `USE_TIGHT_ALIGNMENT` is set and `Alignment` in the resource desc is non-zero, the runtime treats the value as a *target floor* rather than a hard requirement.
The runtime honors the app-supplied floor when it is a valid value (i.e. a power of two and within the per-type spec maximum) and clamps up to its own required minimum when the floor is too small.

When the runtime has to clamp up, a debug-layer INFO message `D3D12_MESSAGE_ID_CREATERESOURCE_ALIGNMENT_OVERRIDDEN` is emitted so the override is discoverable without the app having to compare `Alignment` against `GetDesc()` afterwards.

<ins><!-- d3d12-review-inline:begin:resources:A-tight-floors:0:modified:opus-present-state -->Because a nonzero `Alignment` is valid with tight alignment,<!-- d3d12-review-inline:end:resources:A-tight-floors:0:modified:opus-present-state --></ins> applications can round-trip a desc through `ID3D12Resource::GetDesc` and pass it back into `CreateCommittedResource*`, `CreatePlacedResource*`, `GetResourceAllocationInfo`, or `GetCopyableFootprints` without needing to reset `Alignment` to `0` first.

<a id="tight-input-floors"></a>

#### Maximum input floors

<ins><!-- d3d12-review-inline:begin:resources:A-tight-input-floors:0:authored:migration-fe9284cbfa48ab77-0 -->For non-cross-adapter resources, a nonzero `Alignment` floor must be a power of two and must not exceed the following input limits:<!-- d3d12-review-inline:end:resources:A-tight-input-floors:0:authored:migration-fe9284cbfa48ab77-0 --></ins>

<!-- d3d12-review-alert:begin:resources:A-tight-input-floors:1:authored:migration-840e7db2c9205b75-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Resource class | Maximum input floor |
> |---|---|
> | Placed buffer | 256 B |
> | Committed buffer | 4 KiB |
> | Non-MSAA texture | 64 KiB |
> | MSAA texture | 4 MiB |

<!-- d3d12-review-alert:end:resources:A-tight-input-floors:1:authored:migration-840e7db2c9205b75-0 -->

<ins><!-- d3d12-review-inline:begin:resources:A-tight-input-floors:2:authored:migration-e1c4e511d01a46d9-0 -->These are input limits, not the driver-selected output ranges in the tables above. Small-resource qualifications do not reduce the texture input limits. A valid requested floor can raise the selected alignment above the no-floor small-resource range.<!-- d3d12-review-inline:end:resources:A-tight-input-floors:2:authored:migration-e1c4e511d01a46d9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:A-tight-use-alignment:0:authored:migration-256b3880dd50ee93-0 -->Resource allocation alignment does not relax the alignment required by a particular use of a buffer. See [buffer use alignment](../D3D12TightPlacedResourceAlignment.md#choosing-an-alignment-floor-for-buffer-use-cases). Explicit heap alignment is a separate requirement from a resource's placement alignment.<!-- d3d12-review-inline:end:resources:A-tight-use-alignment:0:authored:migration-256b3880dd50ee93-0 --></ins>

<a id="creation-contracts"></a>

## Creation contracts

Resource creation is free-threaded. The initial resource state must be valid for the resource type, or `E_INVALIDARG` occurs.

<ins><!-- d3d12-review-inline:begin:resources:A-initial-state-link:0:authored:migration-dd7d0fb3c32faacf-0 -->The legacy creation methods specify an initial state valid for the resource description. The [legacy state model](synchronization.md#legacy-resource-states) and [common state promotion/decay](synchronization.md#legacy-promotion-and-decay) define subsequent state behavior. The [enhanced layout creation alternatives](#versioned-creation) specify `InitialLayout` instead.<!-- d3d12-review-inline:end:resources:A-initial-state-link:0:authored:migration-dd7d0fb3c32faacf-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-recheck-20261218:3588:modified:prose -->For `CreateHeap` and `CreateCommittedResource`, a null output pointer selects parameter validation without object creation.<!-- d3d12-review-inline:end:resources:editor-recheck-20261218:3588:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:recreate-at-creation-request:0:authored:integration -->Capture/replay [fixed-address creation](#recreate-at-placement) consumes the calling thread's pending [`SetNextAllocationAddress`](devices-and-capabilities.md#api-id3d12devicetools-setnextallocationaddress) request when it reaches resource allocation.<!-- d3d12-review-inline:end:resources:recreate-at-creation-request:0:authored:integration --></ins>

<a id="shared-cross-adapter-creation"></a>

### Committed cross-adapter creation

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:3641:modified:prose -->Committed resource creation with `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER` requires `D3D12_RESOURCE_DIMENSION_TEXTURE2D` and `D3D12_TEXTURE_LAYOUT_ROW_MAJOR`. The format must report `D3D12_FORMAT_SUPPORT1_DISPLAY` or `D3D12_FORMAT_SUPPORT2_DISPLAYABLE`, and the selected row-major layout must also support display through one of those support bits. The creation method returns `E_INVALIDARG` if the description fails these conditions.<!-- d3d12-review-inline:end:resources:editor-20261218:3641:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:D113-shared-cross-adapter-creation:1:authored:migration-5c48557bcc0c4397-0 -->Use [CreatePlacedResource](#create-placed-resource) on a shared cross-adapter heap for other supported formats or layouts, subject to the [complete cross-adapter sharing restrictions](sharing-and-interoperability.md#cross-adapter-heaps), [resource flags](#resource-flags) and [texture layout requirements](#texture-layout). The [format support query](formats.md#d3d12-feature-data-format-support) defines the format result bits.<!-- d3d12-review-inline:end:resources:D113-shared-cross-adapter-creation:1:authored:migration-5c48557bcc0c4397-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:D113-shared-cross-adapter-creation:2:authored:migration-16eb2dd26c60ef0f-0 -->The [displayable feature query](devices-and-capabilities.md#d3d12_feature_data_displayable) is separate from these format support bits. See [Shared backing and resource descriptions](sharing-and-interoperability.md#shared-backing).<!-- d3d12-review-inline:end:resources:D113-shared-cross-adapter-creation:2:authored:migration-16eb2dd26c60ef0f-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:API-heap-parameters:4 -->While *riid* is most commonly the **GUID** of [ID3D12Heap](#heap-description), it may be the **GUID** of any interface. If the heap object doesn't support the interface for this **GUID**, then creation fails with `E_NOINTERFACE`.<!-- d3d12-review-inline:end:resources:API-heap-parameters:4 --></ins>

`ppvHeap`

An optional pointer to a memory block that receives the requested interface pointer to the created heap object.

<ins><!-- d3d12-review-inline:begin:resources:API-heap-parameters:7 -->*ppvHeap* can be `nullptr`, for parameter validation. When *ppvHeap* is `nullptr`, no object is created, and `S_FALSE` is returned when the parameters are valid.<!-- d3d12-review-inline:end:resources:API-heap-parameters:7 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:API-heap-returns:0 -->If an object is created successfully, the method returns `S_OK`; successful validation with a null output pointer returns `S_FALSE`. Otherwise, it returns an **HRESULT** error code.<!-- d3d12-review-inline:end:resources:API-heap-returns:0 --></ins>

| Return value | Description |
| --- | --- |
| `E_OUTOFMEMORY` | There is insufficient memory to create the heap. |

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Lifetime

Before releasing the final reference on the heap, your application must ensure that the GPU will no longer read or write to this heap.

A placed resource object holds a reference on the heap it is created on; but a reserved resource doesn't hold a reference for each mapping made to a heap.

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

Heap options, as a bitwise-OR'd combination of `D3D12_HEAP_FLAGS` enumeration constants.

[`pDesc`](#resource-description)

A pointer to a `D3D12_RESOURCE_DESC` structure that describes the resource.

`InitialResourceState`

The initial state of the resource, as a bitwise-OR'd combination of `D3D12_RESOURCE_STATES` enumeration constants.

When you create a resource together with a [`D3D12_HEAP_TYPE_UPLOAD`](resources.md#heap-types) heap, you must set *InitialResourceState* to [`D3D12_RESOURCE_STATE_GENERIC_READ`](synchronization.md#d3d12-resource-states).

When you create a resource together with a [`D3D12_HEAP_TYPE_READBACK`](resources.md#heap-types) heap, you must set *InitialResourceState* to [`D3D12_RESOURCE_STATE_COPY_DEST`](synchronization.md#d3d12-resource-states).

[`pOptimizedClearValue`](#optimized-clear-value)

Specifies a [`D3D12_CLEAR_VALUE`](resources.md#optimized-clear-value) structure that describes the default value for a clear color.

*pOptimizedClearValue* specifies a value for which clear operations are most optimal. When the created resource is a texture with either the [`D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`](resources.md#resource-flags) or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` flags, you should choose the value with which the clear operation will most commonly be called. You can call the clear operation with other values, but those operations won't be as efficient as when the value matches the one passed in to resource creation.

When you use [`D3D12_RESOURCE_DIMENSION_BUFFER`](resources.md#resource-dimensions), you must set *pOptimizedClearValue* to `nullptr`.

`riidResource`

A reference to the globally unique identifier (**GUID**) of the resource interface to return in *ppvResource*.

While *riidResource* is most commonly the **GUID** of [ID3D12Resource](#resource-storage), it may be the **GUID** of any interface. If the resource object doesn't support the interface for this **GUID**, then creation fails with `E_NOINTERFACE`.

`ppvResource`

An optional pointer to a memory block that receives the requested interface pointer to the created resource object.

<ins><!-- d3d12-review-inline:begin:resources:API-committed-parameters:19 -->*ppvResource* can be `nullptr`, for parameter validation. When *ppvResource* is `nullptr`, no object is created, and `S_FALSE` is returned when the parameters are valid.<!-- d3d12-review-inline:end:resources:API-committed-parameters:19 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:API-committed-returns:0 -->If an object is created successfully, the method returns `S_OK`; successful validation with a null output pointer returns `S_FALSE`. Otherwise, it returns an **HRESULT** error code.<!-- d3d12-review-inline:end:resources:API-committed-returns:0 --></ins>

| Return value | Description |
| --- | --- |
| `E_OUTOFMEMORY` | There is insufficient memory to create the resource. |

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Storage, residency and lifetime

This method creates both a resource and a heap, such that the heap is big enough to contain the entire resource, and the resource is mapped to the heap. The created heap is known as an implicit heap, because the heap object can't be obtained by the application. Before releasing the final reference on the resource, your application must ensure that the GPU will no longer read nor write to this resource.

<ins><!-- d3d12-review-inline:begin:resources:A-committed-storage:1 -->Unless `D3D12_HEAP_FLAG_CREATE_NOT_RESIDENT` is specified, the implicit heap is made resident<!-- d3d12-review-inline:end:resources:A-committed-storage:1 --></ins> for GPU access before the method returns control to your application. Also see [Residency](#residency).

The resource GPU VA mapping can't be changed. See [ID3D12CommandQueue::UpdateTileMappings](#update-tile-mappings) and <ins><!-- d3d12-review-inline:begin:resources:A-committed-storage:2:modified:opus-tiled-label -->[reserved resource tile organization](#tiled-resources)<!-- d3d12-review-inline:end:resources:A-committed-storage:2:modified:opus-tiled-label --></ins>.

This method may be called by multiple threads concurrently.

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

<ins><!-- d3d12-review-inline:begin:resources:API-placed-behavior:0 -->Creates a resource that is placed in a specific heap.<!-- d3d12-review-inline:end:resources:API-placed-behavior:0 --></ins>

#### Parameters

`pHeap`

A pointer to the **ID3D12Heap** interface that represents the heap in which the resource is placed.

`HeapOffset`

The offset, in bytes, to the resource. The *HeapOffset* must be a multiple of the resource's alignment, and *HeapOffset* plus the resource size must be smaller than or equal to the heap size. [**GetResourceAllocationInfo**](resources.md#allocation-info) must be used to understand the sizes of texture resources.

[`pDesc`](#resource-description)

A pointer to a `D3D12_RESOURCE_DESC` structure that describes the resource.

`InitialState`

The initial state of the resource, as a bitwise-OR'd combination of `D3D12_RESOURCE_STATES` enumeration constants.

When a resource is created together with a `D3D12_HEAP_TYPE_UPLOAD` heap, *InitialState* must be `D3D12_RESOURCE_STATE_GENERIC_READ`. When a resource is created together with a `D3D12_HEAP_TYPE_READBACK` heap, *InitialState* must be `D3D12_RESOURCE_STATE_COPY_DEST`.

[`pOptimizedClearValue`](#optimized-clear-value)

Specifies a [`D3D12_CLEAR_VALUE`](resources.md#optimized-clear-value) that describes the default value for a clear color.

*pOptimizedClearValue* specifies a value for which clear operations are most optimal. When the created resource is a texture with either the `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET` or `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL` flags, your application should choose the value that the clear operation will most commonly be called with.

Clear operations can be called with other values, but those operations will not be as efficient as when the value matches the one passed into resource creation.

*pOptimizedClearValue* must be NULL when used with `D3D12_RESOURCE_DIMENSION_BUFFER`.

`riid`

The globally unique identifier (**GUID**) for the resource interface. This is an input parameter.

The **REFIID**, or **GUID**, of the interface to the resource can be obtained by using the `__uuidof` macro. For example, `__uuidof(ID3D12Resource)` gets the **GUID** of the interface to a resource. Although **riid** is, most commonly, the GUID for [**ID3D12Resource**](#resource-storage), it may be any **GUID** for any interface. If the resource object doesn't support the interface for this **GUID**, then creation fails with `E_NOINTERFACE`.

`ppvResource`

<ins><!-- d3d12-review-inline:begin:resources:placed-output-20261218:0:modified:optional -->[out, optional] If the application supplies `ppvResource`, the method writes the requested resource interface pointer to `*ppvResource` on successful creation.<!-- d3d12-review-inline:end:resources:placed-output-20261218:0:modified:optional --></ins>

#### Return values

This method returns `E_OUTOFMEMORY` if there is insufficient memory to create the resource. See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Storage and initialization

**CreatePlacedResource** is similar to fully mapping a reserved resource to an offset within a heap; but the virtual address space associated with a heap may be reused as well.

<ins><!-- d3d12-review-inline:begin:resources:A-placed-aliasing:0:authored:migration-ff51a85da8cae4ec-0 -->Placement does not clear the resource's contents. Neither heap zeroing nor an optimized clear value replaces the [metadata initialization and aliasing requirements](synchronization.md#enhanced-aliasing).<!-- d3d12-review-inline:end:resources:A-placed-aliasing:0:authored:migration-ff51a85da8cae4ec-0 --></ins>

<a id="versioned-creation"></a>
<a id="versioned-creation-contributions"></a>

### Versioned creation methods

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:0:authored:failure -->If a method in this section fails and the application supplied an output pointer, the method sets `*ppvHeap` or `*ppvResource` to null.<!-- d3d12-review-inline:end:resources:creation-results-20261218:0:authored:failure --></ins>

<a id="create-heap1"></a>

#### ID3D12Device4::CreateHeap1

##### Declaration

```cpp
HRESULT CreateHeap1(
    const D3D12_HEAP_DESC* pDesc,
    ID3D12ProtectedResourceSession *pProtectedSession,
    REFIID riid,
    void** ppvHeap);
```

##### Behavior

<ins><!-- d3d12-review-inline:begin:resources:CONTRIB-ID3D12Device4-CreateHeap1:0:authored:migration-64c45999cca9dc86-0 -->Adds `pProtectedSession` to [`CreateHeap`](#create-heap). A null session creates an unprotected heap.<!-- d3d12-review-inline:end:resources:CONTRIB-ID3D12Device4-CreateHeap1:0:authored:migration-64c45999cca9dc86-0 --></ins>

##### Return values

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:1:authored:CreateHeap1 -->The success and failure results of [CreateHeap](#create-heap) apply. The method returns `S_FALSE` for successful validation with a null `ppvHeap`. It returns `E_INVALIDARG` if `pProtectedSession` is non-null and `pDesc->Flags` includes `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`.<!-- d3d12-review-inline:end:resources:creation-results-20261218:1:authored:CreateHeap1 --></ins>

<a id="create-committed-resource1"></a>

#### ID3D12Device4::CreateCommittedResource1

##### Declaration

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

##### Behavior

<ins><!-- d3d12-review-inline:begin:resources:CONTRIB-ID3D12Device4-CreateCommittedResource1:0:authored:migration-ec664f6743ce17aa-0 -->Adds `pProtectedSession` to [`CreateCommittedResource`](#create-committed-resource). A null session creates an unprotected resource.<!-- d3d12-review-inline:end:resources:CONTRIB-ID3D12Device4-CreateCommittedResource1:0:authored:migration-ec664f6743ce17aa-0 --></ins>

##### Return values

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:2:authored:CreateCommittedResource1 -->The success and failure results of [CreateCommittedResource](#create-committed-resource) apply. The method returns `S_FALSE` for successful validation with a null `ppvResource`.<!-- d3d12-review-inline:end:resources:creation-results-20261218:2:authored:CreateCommittedResource1 --></ins>

<a id="create-committed-resource2"></a>

#### ID3D12Device8::CreateCommittedResource2

##### Declaration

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

##### Behavior

<ins><!-- d3d12-review-inline:begin:resources:CONTRIB-ID3D12Device8-CreateCommittedResource2:0:authored:migration-b1fa8c95405e436a-0 -->Uses [`D3D12_RESOURCE_DESC1`](resources.md#extended-description) and retains the protected session parameter and legacy initial resource state. The heap, clear value, interface and output parameter contracts are those of [`CreateCommittedResource`](#create-committed-resource); protection is specified by `pProtectedSession` as in [`CreateCommittedResource1`](#create-committed-resource1).<!-- d3d12-review-inline:end:resources:CONTRIB-ID3D12Device8-CreateCommittedResource2:0:authored:migration-b1fa8c95405e436a-0 --></ins>

##### Return values

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:3:authored:CreateCommittedResource2 -->The success and failure results of [CreateCommittedResource](#create-committed-resource) apply. The method returns `S_FALSE` for successful validation with a null `ppvResource`. See also [mip region errors](#creation-mip-region-errors).<!-- d3d12-review-inline:end:resources:creation-results-20261218:3:authored:CreateCommittedResource2 --></ins>

<a id="create-placed-resource1"></a>

#### ID3D12Device8::CreatePlacedResource1

##### Declaration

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

##### Behavior

<ins><!-- d3d12-review-inline:begin:resources:CONTRIB-ID3D12Device8-CreatePlacedResource1:0:authored:migration-a9f5d740ca23818e-0 -->Uses [`D3D12_RESOURCE_DESC1`](resources.md#extended-description) and retains `InitialState`. Placed resources inherit protection from their heap. The heap, offset, clear value, interface and output parameter contracts are those of [`CreatePlacedResource`](#create-placed-resource).<!-- d3d12-review-inline:end:resources:CONTRIB-ID3D12Device8-CreatePlacedResource1:0:authored:migration-a9f5d740ca23818e-0 --></ins>

##### Return values

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:5:authored:CreatePlacedResource1 -->With a non-null `ppvResource`, the method returns `S_OK` and writes the requested interface pointer to `*ppvResource` on success. The `E_NOINTERFACE` and `E_OUTOFMEMORY` results of [CreatePlacedResource](#create-placed-resource) apply. See also [mip region errors](#creation-mip-region-errors).<!-- d3d12-review-inline:end:resources:creation-results-20261218:5:authored:CreatePlacedResource1 --></ins>

<a id="create-committed-resource3"></a>

#### ID3D12Device10::CreateCommittedResource3

##### Declaration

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

##### Behavior

<ins><!-- d3d12-review-inline:begin:resources:CONTRIB-ID3D12Device10-CreateCommittedResource3:0:authored:migration-5fc780c94bb86f76-0 -->Uses [`D3D12_RESOURCE_DESC1`](resources.md#extended-description), retains `pProtectedSession`, and replaces the legacy initial state with `InitialLayout`. Adds `NumCastableFormats` and `pCastableFormats`. The heap, clear value, interface and output parameter contracts are those of [`CreateCommittedResource`](#create-committed-resource). `pProtectedSession` specifies protection as in [`CreateCommittedResource1`](#create-committed-resource1). The initial layout and format list constraints are defined [below](#initial-layout-and-format-lists).<!-- d3d12-review-inline:end:resources:CONTRIB-ID3D12Device10-CreateCommittedResource3:0:authored:migration-5fc780c94bb86f76-0 --></ins>

##### Return values

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:6:authored:CreateCommittedResource3 -->The success and failure results of [CreateCommittedResource](#create-committed-resource) apply. The method returns `S_FALSE` for successful validation with a null `ppvResource`. See also [mip region errors](#creation-mip-region-errors) and [initial layout and format list errors](#creation-layout-format-errors).<!-- d3d12-review-inline:end:resources:creation-results-20261218:6:authored:CreateCommittedResource3 --></ins>

<a id="create-placed-resource2"></a>

#### ID3D12Device10::CreatePlacedResource2

##### Declaration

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

##### Behavior

<ins><!-- d3d12-review-inline:begin:resources:CONTRIB-ID3D12Device10-CreatePlacedResource2:0:authored:migration-7fe474b12f196594-0 -->Uses [`D3D12_RESOURCE_DESC1`](resources.md#extended-description) and replaces the legacy initial state with `InitialLayout`. Adds `NumCastableFormats` and `pCastableFormats`. Protection is inherited from the heap. The heap, offset, clear value, interface and output parameter contracts are those of [`CreatePlacedResource`](#create-placed-resource). The initial layout and format list constraints are defined [below](#initial-layout-and-format-lists).<!-- d3d12-review-inline:end:resources:CONTRIB-ID3D12Device10-CreatePlacedResource2:0:authored:migration-7fe474b12f196594-0 --></ins>

##### Return values

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:8:authored:CreatePlacedResource2 -->With a non-null `ppvResource`, the method returns `S_OK` and writes the requested interface pointer to `*ppvResource` on success. The `E_NOINTERFACE` and `E_OUTOFMEMORY` results of [CreatePlacedResource](#create-placed-resource) apply. See also [mip region errors](#creation-mip-region-errors) and [initial layout and format list errors](#creation-layout-format-errors).<!-- d3d12-review-inline:end:resources:creation-results-20261218:8:authored:CreatePlacedResource2 --></ins>

<a id="create-committed-resource4"></a>

#### ID3D12Device16::CreateCommittedResource4

##### Declaration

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

##### Behavior

<ins><!-- d3d12-review-inline:begin:resources:layout621:66:authored:CreateCommittedResource4 -->The parameters of [CreateCommittedResource3](#create-committed-resource3) apply, except that `pResourceDesc` replaces `pDesc` and points to a [`D3D12_RESOURCE_DESC2`](#resource-desc2).<!-- d3d12-review-inline:end:resources:layout621:66:authored:CreateCommittedResource4 --></ins>

##### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:67:authored:CreateCommittedResource4-results -->The success and failure results of [CreateCommittedResource3](#create-committed-resource3) apply. For `D3D12_TEXTURE_LAYOUT_GUID`, see [GUID layout requirements](#guid-layout-creation).<!-- d3d12-review-inline:end:resources:layout621:67:authored:CreateCommittedResource4-results --></ins>

<a id="create-placed-resource3"></a>

#### ID3D12Device16::CreatePlacedResource3

##### Declaration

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

##### Behavior

<ins><!-- d3d12-review-inline:begin:resources:layout621:68:authored:CreatePlacedResource3 -->The parameters of [CreatePlacedResource2](#create-placed-resource2) apply, except that `pResourceDesc` replaces `pDesc` and points to a [`D3D12_RESOURCE_DESC2`](#resource-desc2).<!-- d3d12-review-inline:end:resources:layout621:68:authored:CreatePlacedResource3 --></ins>

##### Return values

<ins><!-- d3d12-review-inline:begin:resources:layout621:69:authored:CreatePlacedResource3-results -->The success and failure results of [CreatePlacedResource2](#create-placed-resource2) apply. For `D3D12_TEXTURE_LAYOUT_GUID`, see [GUID layout requirements](#guid-layout-creation).<!-- d3d12-review-inline:end:resources:layout621:69:authored:CreatePlacedResource3-results --></ins>

<a id="guid-layout-creation"></a>

#### GUID layout requirements

<ins><!-- d3d12-review-inline:begin:resources:layout621:70:authored:usage -->When `Layout` is `D3D12_TEXTURE_LAYOUT_GUID`, `CreateCommittedResource4` and `CreatePlacedResource3` return `E_INVALIDARG` if the GUID is null or unsupported for the description, or if the description violates the [layout requirements](#texture-layout-guid). The [layout’s `Support1` mask](#guid-texture-support) must include `D3D12_FORMAT_SUPPORT1_TEXTURE1D`, `D3D12_FORMAT_SUPPORT1_TEXTURE2D` or `D3D12_FORMAT_SUPPORT1_TEXTURE3D` for the corresponding texture dimension. Multiple mip levels require `D3D12_FORMAT_SUPPORT1_MIP`. Multisampling requires `D3D12_FORMAT_SUPPORT1_MULTISAMPLE_RENDERTARGET`.<!-- d3d12-review-inline:end:resources:layout621:70:authored:usage --></ins>

<ins><!-- d3d12-review-inline:begin:resources:layout621:71:authored:flags -->The render target and depth-stencil flags require `D3D12_FORMAT_SUPPORT1_RENDER_TARGET` and `D3D12_FORMAT_SUPPORT1_DEPTH_STENCIL`, respectively. Unordered access requires `D3D12_FORMAT_SUPPORT2_UAV_TYPED_LOAD` or `D3D12_FORMAT_SUPPORT2_UAV_TYPED_STORE`. If the layout supports neither `D3D12_FORMAT_SUPPORT1_SHADER_LOAD` nor `D3D12_FORMAT_SUPPORT1_SHADER_SAMPLE`, set `D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE`. Both methods return `E_INVALIDARG` for violations.<!-- d3d12-review-inline:end:resources:layout621:71:authored:flags --></ins>

<ins><!-- d3d12-review-inline:begin:resources:layout621:72:authored:cross -->For `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`, see [sharing GUID layouts across adapters](sharing-and-interoperability.md#cross-adapter-guid-layouts).<!-- d3d12-review-inline:end:resources:layout621:72:authored:cross --></ins>

<a id="creation-mip-region-errors"></a>

#### Mip region errors

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:9:authored:mip -->When creating a texture, `CreateCommittedResource2`, `CreateCommittedResource3`, `CreatePlacedResource1` and `CreatePlacedResource2` return `E_INVALIDARG` if `SamplerFeedbackMipRegion` violates the [mip region dimension requirements](#sampler-feedback-resources). This includes a nonzero mip region for a texture whose format does not support sampler feedback.<!-- d3d12-review-inline:end:resources:creation-results-20261218:9:authored:mip --></ins>

<a id="creation-layout-format-errors"></a>

#### Initial layout and format list errors

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:10:authored:layout -->`CreateCommittedResource3` and `CreatePlacedResource2` return `E_INVALIDARG` if `InitialLayout` violates the [initial layout requirements for buffers or simultaneous-access textures](#initial-layout-and-format-lists), or if the layout requires a resource flag that is absent or prohibits a flag that is present.<!-- d3d12-review-inline:end:resources:creation-results-20261218:10:authored:layout --></ins>

<ins><!-- d3d12-review-inline:begin:resources:creation-results-20261218:11:authored:formats -->If `pCastableFormats` is non-null, both methods return `E_INVALIDARG` if the device does not support [format list casting](formats.md#cast-lists) or the resource format is planar. They also return `E_INVALIDARG` if a listed format is planar, has a different unit size from the resource format, or is block-compressed when the resource format is not.<!-- d3d12-review-inline:end:resources:creation-results-20261218:11:authored:formats --></ins>

<a id="protected-creation"></a>

### Protected creation

<ins><!-- d3d12-review-inline:begin:resources:A-protection-inheritance:0:modified:source-7521205b8d2ff8de-0-0 -->Protected creation methods for<!-- d3d12-review-inline:end:resources:A-protection-inheritance:0:modified:source-7521205b8d2ff8de-0-0 --></ins> heaps, committed resources, and reserved resources <ins><!-- d3d12-review-inline:begin:resources:A-protection-inheritance:0:modified:source-7521205b8d2ff8de-0-1 -->receive a<!-- d3d12-review-inline:end:resources:A-protection-inheritance:0:modified:source-7521205b8d2ff8de-0-1 --></ins> protected session.  Placed resources infer their protection from the heap they are placed on.

<a id="initial-layout-and-format-lists"></a>

### Initial layout and format list parameters

`InitialLayout`

Initial layout of texture resource, `D3D12_BARRIER_LAYOUT_UNDEFINED` for buffers

`NumCastableFormats`

The number of elements in `pCastableFormats`

`pCastableFormats`

A contiguous array of `DXGI_FORMAT`s that this resource may be cast to

<ins><!-- d3d12-review-inline:begin:resources:A-enhanced-support:0:authored:migration-98ef1500cd9dc816-0 -->Creation methods that accept `InitialLayout` require `D3D12_FEATURE_DATA_D3D12_OPTIONS12::EnhancedBarriersSupported`. Buffer resources use `D3D12_BARRIER_LAYOUT_UNDEFINED`; texture resources use a layout compatible with their resource description.<!-- d3d12-review-inline:end:resources:A-enhanced-support:0:authored:migration-98ef1500cd9dc816-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:A-format-list-reference:0:authored:migration-bbac0633b5ff82ca-0 -->The [format list casting contract](formats.md#cast-lists) specifies eligible formats and corresponding view restrictions. This is separate from [fully typed format family casting](formats.md#casting).<!-- d3d12-review-inline:end:resources:A-format-list-reference:0:authored:migration-bbac0633b5ff82ca-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:A-layout-and-casting:0:authored:migration-4bddc1a464cab1cf-0 -->With enhanced layout creation, a texture with `D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS` uses `D3D12_BARRIER_LAYOUT_COMMON` as its initial layout. The absence of a buffer layout does not remove the upload/readback usage restrictions.<!-- d3d12-review-inline:end:resources:A-layout-and-casting:0:authored:migration-4bddc1a464cab1cf-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:A-layout-and-casting:1:authored:migration-2a3cb6e78b4ba387-0 -->Zero-list interpretation and the exception for the resource's own format are defined by the [format list casting contract](formats.md#cast-lists). Format list casting requires `D3D12_FEATURE_DATA_D3D12_OPTIONS12::RelaxedFormatCastingSupported`.<!-- d3d12-review-inline:end:resources:A-layout-and-casting:1:authored:migration-2a3cb6e78b4ba387-0 --></ins>

<a id="existing-memory-heaps"></a>

## Existing system memory diagnostic heaps

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:4061:modified:prose -->These methods wrap existing system memory as a D3D12 heap. They require [D3D12_FEATURE_DATA_EXISTING_HEAPS::Supported](devices-and-capabilities.md#d3d12_feature_data_existing_heaps). [OpenExistingHeapFromAddress](#id3d12device3-openexistingheapfromaddress) imports a complete allocation, [OpenExistingHeapFromAddress1](#api-id3d12device13-openexistingheapfromaddress1) imports an explicit byte range, and [OpenExistingHeapFromFileMapping](#id3d12device3-openexistingheapfromfilemapping) imports a complete file mapping section.<!-- d3d12-review-inline:end:resources:editor-20261218:4061:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:HI-model:1:authored:migration-6ab312de26f225e1-0 -->Persistence through device removal supports diagnostics. It does not
make the removed device/its GPU work usable, guarantee that every last
GPU write is visible, or replace CPU/GPU synchronization.<!-- d3d12-review-inline:end:resources:HI-model:1:authored:migration-6ab312de26f225e1-0 --></ins>

<a id="existing-heap-properties"></a>

### Backing storage requirements and effective properties

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:4076:modified:prose -->For `OpenExistingHeapFromAddress`, the pointer must be non-null and equal the allocation base. The entire allocation must be committed and CPU-writable, with uniform protection and state. `PAGE_NOCACHE` is not supported. See [explicit range requirements](#existing-heap-explicit-range) for `OpenExistingHeapFromAddress1`.<!-- d3d12-review-inline:end:resources:editor-20261218:4076:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:HI-validation:1:authored:migration-501636f8a3a57f8d-0 -->For mapping import, supply a valid file mapping object handle with
query and CPU write access, not an ordinary file handle, CPU pointer
or D3D12 shared object handle. Reserved/uncommitted or uncached section
attributes are not supported. The complete section size is imported.<!-- d3d12-review-inline:end:resources:HI-validation:1:authored:migration-501636f8a3a57f8d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:HI-validation:2:authored:migration-90ee296322a804d7-0 -->On the current 64-bit path, the imported extent must be strictly less
than 2^32 bytes (less than 4 GiB), not an inclusive 4-GiB limit.
This statement is not a larger-section guarantee for a 32-bit process.
Allocation/open can still fail after these description checks.<!-- d3d12-review-inline:end:resources:HI-validation:2:authored:migration-90ee296322a804d7-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:HI-properties:0:authored:migration-cf4e419ee487fcbb-0 -->The effective heap is CUSTOM in memory pool L0; CPU-page properties
reflect write-combine versus write-back backing. The runtime selects
the node scope, alignment and flags rather than receiving application
heap property/flag inputs. Address alignment is derived from the base;
the mapping route reports 64-KiB alignment. Query [GetDesc](#heap-get-desc)
and [allocation information](#allocation-info) for subsequent placement.<!-- d3d12-review-inline:end:resources:HI-properties:0:authored:migration-cf4e419ee487fcbb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:HI-properties:1:authored:migration-4a2e0b0b39d5c664-0 -->Current effective flags include SHARED, SHARED_CROSS_ADAPTER and
ALLOW_SHADER_ATOMICS. The address route can also reflect WRITE_WATCH
backing. These imported properties do not legalize CPU-accessible
[shared flag heap creation](sharing-and-interoperability.md#shared-heaps)
or grant arbitrary resource types, casting, atomics or cross-adapter
usage. Placed and reserved resources in these heaps must meet the ordinary
resource/heap compatibility and mapping requirements for those effective
flags and capabilities.<!-- d3d12-review-inline:end:resources:HI-properties:1:authored:migration-4a2e0b0b39d5c664-0 --></ins>

<a id="existing-heap-lifetime"></a>

### Ownership, validation-only results and driver opening

<ins><!-- d3d12-review-inline:begin:resources:HI-lifetime:0:authored:migration-110763b8873b6862-0 -->The caller retains ownership of the original address allocation and input
file mapping handle.
Windows backing/view lifetimes and [GPU object/backing lifetime](execution.md#lifetime)
must cover the actual accesses. Returned heap interfaces are caller-owned COM references.<!-- d3d12-review-inline:end:resources:HI-lifetime:0:authored:migration-110763b8873b6862-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:4116:modified:prose -->With a null `ppvHeap`, the method validates only the description. It returns `S_FALSE` for a valid description without creating an object, or a validation error `HRESULT` on failure. Validation does not check the requested IID, attempt the kernel allocation or open, or test memory availability.<!-- d3d12-review-inline:end:resources:editor-20261218:4116:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:HI-lifetime:2:authored:migration-eb4794d547efb1e2-0 -->With a non-null output location, failure leaves a null heap pointer,
and success creates a local heap interface. The runtime can construct an
internal buffer and kernel allocation before using the common
[heap/resource open lifecycle](#open-heap-resource-ddi), so API calls need
not correspond one-to-one with DDI calls. No separate application buffer
is returned.<!-- d3d12-review-inline:end:resources:HI-lifetime:2:authored:migration-eb4794d547efb1e2-0 --></ins>

<a id="id3d12device3-openexistingheapfromaddress"></a>

### ID3D12Device3::OpenExistingHeapFromAddress

#### Declaration

```cpp
HRESULT OpenExistingHeapFromAddress( const void* pAddress, REFIID riid, void** ppvHeap );
```

#### Behavior

Creates a special-purpose diagnostic heap in system memory from an address. The created heap can persist even in the event of a GPU-fault or device-removed scenario.

<ins><!-- d3d12-review-inline:begin:resources:HI-OpenExistingHeapFromAddress-shared:0:authored:migration-ed4e3b9d6483e154-0 -->See [backing validation and effective properties](#existing-heap-properties)
and [ownership, validation-only results and driver opening](#existing-heap-lifetime).<!-- d3d12-review-inline:end:resources:HI-OpenExistingHeapFromAddress-shared:0:authored:migration-ed4e3b9d6483e154-0 --></ins>

#### Parameters

`pAddress`

The address used to create the heap.

`riid`

<ins><!-- d3d12-review-inline:begin:resources:HI-OpenExistingHeapFromAddress-iid:0 -->The globally unique identifier (`GUID`) for the heap interface (`ID3D12Heap`).<!-- d3d12-review-inline:end:resources:HI-OpenExistingHeapFromAddress-iid:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:HI-OpenExistingHeapFromAddress-iid:1 -->The `REFIID`, or `GUID`, of the interface to the heap can be obtained by using the `__uuidof()` macro. For example, `__uuidof(ID3D12Heap)` will retrieve the `GUID` of the interface to a heap.<!-- d3d12-review-inline:end:resources:HI-OpenExistingHeapFromAddress-iid:1 --></ins>

`ppvHeap`

<ins><!-- d3d12-review-inline:begin:resources:HI-OpenExistingHeapFromAddress-output:0:modified:migration-e8bb02c9b7f67382-0 -->A pointer to a memory block. On success, the D3D12 runtime will write a pointer to the newly-opened heap into the memory block. The type of the pointer depends on the provided `riid` parameter.<!-- d3d12-review-inline:end:resources:HI-OpenExistingHeapFromAddress-output:0:modified:migration-e8bb02c9b7f67382-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:HI-OpenExistingHeapFromAddress-return:0 -->This method returns `E_OUTOFMEMORY` if there is insufficient memory to open the existing heap. See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).<!-- d3d12-review-inline:end:resources:HI-OpenExistingHeapFromAddress-return:0 --></ins>

#### Backing and resource use

The heap is created in system memory and permits CPU access. It wraps the entire VirtualAlloc region.

Heaps can be used for placed and reserved resources, as orthogonally as other heaps. Restrictions may still exist based on the flags that cannot be app-chosen.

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

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device13-openexistingheapfromaddress1-contract:0:authored:migration-2bc6001b2af9fdd7-0 -->Extends [the address-backed heap model](#id3d12device3-openexistingheapfromaddress)
to a nonzero explicit byte range rather than the entire allocation selected
by `OpenExistingHeapFromAddress`. `pAddress` is a committed readable/writable region base and the
requested size is rounded to the applicable 4096-byte page granularity.
The rounded range must be representable and satisfy the existing backing/
attribute checks. The caller retains ownership of its memory, as described in
[imported-memory lifetime](#existing-heap-lifetime).
The rounded range cannot span multiple VirtualAlloc allocations. Unlike
`OpenExistingHeapFromAddress`, this method does not infer
`D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH` from write-watch backing. This difference
does not reject otherwise valid write-watch memory.<!-- d3d12-review-inline:end:resources:AB-id3d12device13-openexistingheapfromaddress1-contract:0:authored:migration-2bc6001b2af9fdd7-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device13-openexistingheapfromaddress1-contract:2:authored:migration-c058a3d3f7212504-0 -->`pAddress`

Supplies the page/region-aligned address, not necessarily the VirtualAlloc allocation base required by `OpenExistingHeapFromAddress`.

`size`

Nonzero bytes.

`riid`

Selects the heap interface.

`ppvHeap`

Receives it. A null output supports validation-only.<!-- d3d12-review-inline:end:resources:AB-id3d12device13-openexistingheapfromaddress1-contract:2:authored:migration-c058a3d3f7212504-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:4221:modified:prose -->The method returns `E_INVALIDARG` if `size` is zero and a failure `HRESULT` for invalid backing or an invalid range. Successful validation with a null output pointer returns `S_FALSE` without creating an object. On successful opening, the method writes the requested heap interface pointer to `*ppvHeap`.<!-- d3d12-review-inline:end:resources:editor-20261218:4221:modified:prose --></ins>

<a id="id3d12device3-openexistingheapfromfilemapping"></a>

### ID3D12Device3::OpenExistingHeapFromFileMapping

#### Declaration

```cpp
HRESULT OpenExistingHeapFromFileMapping( HANDLE hFileMapping, REFIID riid, void** ppvHeap );
```

#### Behavior

Creates a special-purpose diagnostic heap in system memory from a file mapping object. The created heap can persist even in the event of a GPU-fault or device-removed scenario.

<ins><!-- d3d12-review-inline:begin:resources:HI-OpenExistingHeapFromFileMapping-shared:0:authored:migration-1ebde0ec4c943eee-0 -->See [backing validation and effective properties](#existing-heap-properties)
and [ownership, validation-only results and driver opening](#existing-heap-lifetime).<!-- d3d12-review-inline:end:resources:HI-OpenExistingHeapFromFileMapping-shared:0:authored:migration-1ebde0ec4c943eee-0 --></ins>

#### Parameters

`hFileMapping`

The handle to the file mapping object to use to create the heap.

`riid`

<ins><!-- d3d12-review-inline:begin:resources:HI-OpenExistingHeapFromFileMapping-iid:0 -->The globally unique identifier (**GUID**) for the heap interface (`ID3D12Heap`).<!-- d3d12-review-inline:end:resources:HI-OpenExistingHeapFromFileMapping-iid:0 --></ins>

The **REFIID**, or **GUID**, of the interface to the heap can be obtained by using the **__uuidof()** macro. For example, **__uuidof(ID3D12Heap)** will retrieve the **GUID** of the interface to a heap.

`ppvHeap`

A pointer to a memory block. On success, the D3D12 runtime will write a pointer to the newly-opened heap into the memory block. The type of the pointer depends on the provided **riid** parameter.

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:HI-OpenExistingHeapFromFileMapping-return:0 -->This method returns **E_OUTOFMEMORY** if there is insufficient memory to open the existing heap. See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).<!-- d3d12-review-inline:end:resources:HI-OpenExistingHeapFromFileMapping-return:0 --></ins>

#### Backing and resource use

The heap is created in system memory, and it permits CPU access. It wraps the entire <ins><!-- d3d12-review-inline:begin:resources:HI-OpenExistingHeapFromFileMapping-backing:0:modified:source-71139458cf084133-0-0 -->file mapping object's backing<!-- d3d12-review-inline:end:resources:HI-OpenExistingHeapFromFileMapping-backing:0:modified:source-71139458cf084133-0-0 --></ins>.

Heaps can be used for placed and reserved resources, as orthogonally as other heaps. Restrictions may still exist based on the flags that cannot be app-chosen.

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

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:4284:modified:prose -->For texture resources, this method returns zero.<!-- d3d12-review-inline:end:resources:editor-20261218:4284:modified:prose --></ins>

#### Return values

This method returns the GPU virtual address. `D3D12_GPU_VIRTUAL_ADDRESS` is a typedef'd synonym of UINT64.

<ins><!-- d3d12-review-inline:begin:resources:A-gpu-va-not-completion:0:authored:migration-dd46c48ce33a79d6-0 -->Resource and backing storage lifetime must cover the GPU accesses that use the address under the [execution lifetime rules](execution.md#lifetime).<!-- d3d12-review-inline:end:resources:A-gpu-va-not-completion:0:authored:migration-dd46c48ce33a79d6-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:N-indirect-canonical-owner:0:authored:migration-79a983ff1ca84b85-0 -->For GPU virtual addresses stored in [indirect argument records](indirect-execution.md#argument-records), the application is responsible for the addressed resource's lifetime, residency, alignment and access requirements. See [acceleration structure storage and lifetime](acceleration-structures.md#storage-and-lifetime) and [state object lifetime](state-objects.md#object-model).<!-- d3d12-review-inline:end:resources:N-indirect-canonical-owner:0:authored:migration-79a983ff1ca84b85-0 --></ins>

<a id="protected-resource-sessions"></a>

## Protected resources and sessions

<ins><!-- d3d12-review-inline:begin:resources:AB-protection-model:0:authored:migration-0a8800fd16b763fb-0 -->A protected resource session identifies the protection domain used when
creating protected heaps, resources and supported video objects. Hardware
prevents CPU access to protected contents through protected or encrypted
storage. Reads can combine protected and unprotected inputs, but an operation
reading protected content must write protected outputs.
Protection must apply from creation independently of whether a DRM system
was initialized.<!-- d3d12-review-inline:end:resources:AB-protection-model:0:authored:migration-0a8800fd16b763fb-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:WEF-protected-query-ownership:0:authored:migration-9f73a77a92ee3ecf-0 -->The node-specific capability queries are
[`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT`](devices-and-capabilities.md#d3d12_feature_data_protected_resource_session_support),
[`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT`](devices-and-capabilities.md#d3d12_feature_data_protected_resource_session_type_count)
and [`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPES`](devices-and-capabilities.md#d3d12_feature_data_protected_resource_session_types).<!-- d3d12-review-inline:end:resources:WEF-protected-query-ownership:0:authored:migration-9f73a77a92ee3ecf-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:AB-protection-model:1:authored:migration-534bad95cd0e4759-0 -->The standard `D3D12_PROTECTED_RESOURCES_SESSION_HARDWARE_PROTECTED` type
matches the legacy protected resource session descriptor. Session support
and type enumeration are node-specific CheckFeatureSupport queries. A reported
type does not make every optional video operation available. Retail extension
types require the approved type allow-list; developer mode extension bring-up
does not waive actual hardware support or protection requirements.<!-- d3d12-review-inline:end:resources:AB-protection-model:1:authored:migration-534bad95cd0e4759-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:AB-protection-model:2:authored:migration-cead3e7b01c76452-0 -->Protected content validity is observed through session status and its
[read-only uniqueness fence](execution.md#status-fences). Invalid contents
cannot be reused merely because a CPU getter returned or an unrelated
application fence completed. For a resource session, wait for the uniqueness
bump required for reuse and reestablish valid contents. Predication is not
supported for protected operations. Protection context selection preserves
ordinary bindings under [the canonical state rule](command-list-state.md#protection).
Optional video support and its reference/output/selection rules are defined
by the [protected-video model](video.md#protected-video-support).<!-- d3d12-review-inline:end:resources:AB-protection-model:2:authored:migration-cead3e7b01c76452-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:AB-protection-model:3:authored:migration-6f039cc2175a4572-0 -->Protected resource storage/access does not define license negotiation or a
generic bitstream decryption protocol. Protected resource/session handles do not grant
permission to copy protected contents into unprotected destinations.<!-- d3d12-review-inline:end:resources:AB-protection-model:3:authored:migration-6f039cc2175a4572-0 --></ins>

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

Creates an object that represents a session for content protection. You can then provide that session when you're creating resource or heap objects, to indicate that they should be protected.

<!-- d3d12-review-context:begin:resources:AB-primary-id3d12device4-createprotectedresourcesession:1:modified:migration-8d4b014e96eef63a-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

> **Note:**
> Memory contents can't be transferred from a protected resource to an unprotected resource.

<!-- d3d12-review-context:end:resources:AB-primary-id3d12device4-createprotectedresourcesession:1:modified:migration-8d4b014e96eef63a-0 -->

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device4-createprotectedresourcesession-contract:0:authored:migration-1501b30904c69248-0 -->Creates the standard hardware-protected session described by `pDesc`.
Repeated calls for a node can return the same session rather than a fresh
independent hardware protection domain.<!-- d3d12-review-inline:end:resources:AB-id3d12device4-createprotectedresourcesession-contract:0:authored:migration-1501b30904c69248-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device4-createprotectedresourcesession-contract:2:authored:migration-706fc9c34bfba854-0 -->`pDesc`

Supplies a single-node API NodeMask and the defined flags (`NONE`).

`riid`

Selects the session interface.

`ppSession`

Receives the COM reference. The session can be used with the supported protected creation/sharing paths.<!-- d3d12-review-inline:end:resources:AB-id3d12device4-createprotectedresourcesession-contract:2:authored:migration-706fc9c34bfba854-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device4-createprotectedresourcesession-contract:4:authored:migration-b2728beaccbc0c66-0 -->Returns the creation/interface HRESULT, including unsupported device/type/node configurations and allocation/interface failures.<!-- d3d12-review-inline:end:resources:AB-id3d12device4-createprotectedresourcesession-contract:4:authored:migration-b2728beaccbc0c66-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device7-createprotectedresourcesession1-contract:0:authored:migration-3ce4797fcf38f70c-0 -->Creates a session for the requested node and protection type GUID.
Other reported/approved types retain their own support requirements. The output is
a session association, not allocation of application picture resources.<!-- d3d12-review-inline:end:resources:AB-id3d12device7-createprotectedresourcesession1-contract:0:authored:migration-3ce4797fcf38f70c-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device7-createprotectedresourcesession1-contract:2:authored:migration-44d5530c3ef56a72-0 -->`pDesc`

`D3D12_PROTECTED_RESOURCE_SESSION_DESC1` (NodeMask, Flags, ProtectionType). A zero API NodeMask denotes the single-node/default node convention. Otherwise exactly one applicable node bit is selected.

`riid`

Requests the interface.

`ppSession`

Receives its reference.<!-- d3d12-review-inline:end:resources:AB-id3d12device7-createprotectedresourcesession1-contract:2:authored:migration-44d5530c3ef56a72-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device7-createprotectedresourcesession1-contract:4:authored:migration-2e5c526e2a7fed56-0 -->Returns an HRESULT for creation/interface retrieval. `E_NOINTERFACE` means the requested interface is not supported. No universal mapping from other failure causes to particular HRESULT values is established.<!-- d3d12-review-inline:end:resources:AB-id3d12device7-createprotectedresourcesession1-contract:4:authored:migration-2e5c526e2a7fed56-0 --></ins>

<a id="api-id3d12protectedresourcesession-getdesc"></a>

### ID3D12ProtectedResourceSession::GetDesc

#### Declaration

```cpp
D3D12_PROTECTED_RESOURCE_SESSION_DESC GetDesc();
```

#### Behavior

Retrieves a description of the protected resource session.

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12protectedresourcesession-getdesc-contract:0:authored:migration-ddc3f863fbc1bc92-0 -->Returns the session's immutable creation properties by value.<!-- d3d12-review-inline:end:resources:AB-id3d12protectedresourcesession-getdesc-contract:0:authored:migration-ddc3f863fbc1bc92-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12protectedresourcesession-getdesc-contract:2:authored:migration-d56ffce8c8d952a5-0 -->Returns `D3D12_PROTECTED_RESOURCE_SESSION_DESC`.<!-- d3d12-review-inline:end:resources:AB-id3d12protectedresourcesession-getdesc-contract:2:authored:migration-d56ffce8c8d952a5-0 --></ins>

<a id="api-id3d12protectedresourcesession1-getdesc1"></a>

### ID3D12ProtectedResourceSession1::GetDesc1

#### Declaration

```cpp
D3D12_PROTECTED_RESOURCE_SESSION_DESC1 GetDesc1();
```

#### Behavior

Retrieves a description of the protected resource session.

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12protectedresourcesession1-getdesc1-contract:0:authored:migration-0f76d8e435529ae5-0 -->Returns the session's immutable creation properties by value.<!-- d3d12-review-inline:end:resources:AB-id3d12protectedresourcesession1-getdesc1-contract:0:authored:migration-0f76d8e435529ae5-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12protectedresourcesession1-getdesc1-contract:2:authored:migration-20b10a61d8ab8332-0 -->Returns `D3D12_PROTECTED_RESOURCE_SESSION_DESC1`.<!-- d3d12-review-inline:end:resources:AB-id3d12protectedresourcesession1-getdesc1-contract:2:authored:migration-20b10a61d8ab8332-0 --></ins>

<a id="api-id3d12protectedsession-getsessionstatus"></a>

### ID3D12ProtectedSession::GetSessionStatus

#### Declaration

```cpp
D3D12_PROTECTED_SESSION_STATUS GetSessionStatus();
```

#### Behavior

Gets the status of the protected session.

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12protectedsession-getsessionstatus-contract:0:authored:migration-c655bd18a926929b-0 -->Queries the current validity status. `OK` indicates the session is currently
valid; `INVALID` indicates invalidation or inability to establish validity.
For a protected resource session, the uniqueness fence bump is required before
reuse under the protected resource validity protocol. An invalid status is
not an HRESULT and does not by itself require creating a new session object.<!-- d3d12-review-inline:end:resources:AB-id3d12protectedsession-getsessionstatus-contract:0:authored:migration-c655bd18a926929b-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12protectedsession-getsessionstatus-contract:2:authored:migration-6b894ce3a41064d0-0 -->Returns `D3D12_PROTECTED_SESSION_STATUS_OK` or `INVALID`. The current query path reports invalid status when its underlying status query fails.<!-- d3d12-review-inline:end:resources:AB-id3d12protectedsession-getsessionstatus-contract:2:authored:migration-6b894ce3a41064d0-0 --></ins>

<a id="api-id3d12resource1-getprotectedresourcesession"></a>

### ID3D12Resource1::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
    REFIID riid,
    void** ppProtectedSession);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12resource1-getprotectedresourcesession-contract:0:authored:migration-4829de75a5c1bc8a-0 -->Retrieves the session associated with this object's creation, not the current
command list session. Association does not change when a command list selects
a different protection context.<!-- d3d12-review-inline:end:resources:AB-id3d12resource1-getprotectedresourcesession-contract:0:authored:migration-4829de75a5c1bc8a-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12resource1-getprotectedresourcesession-contract:2:authored:migration-c4b921662e7e55ec-0 -->`riid`

Selects an interface on the associated protected resource session.

`ppProtectedSession`

Receives that interface with a caller-owned COM reference.<!-- d3d12-review-inline:end:resources:AB-id3d12resource1-getprotectedresourcesession-contract:2:authored:migration-c4b921662e7e55ec-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12resource1-getprotectedresourcesession-contract:4:authored:migration-fe4d54a6108679e0-0 -->Returns the interface query's HRESULT. With no associated session it returns
`DXGI_ERROR_NOT_FOUND` and a null output. An unsupported requested interface
returns `E_NOINTERFACE`.<!-- d3d12-review-inline:end:resources:AB-id3d12resource1-getprotectedresourcesession-contract:4:authored:migration-fe4d54a6108679e0-0 --></ins>

<a id="api-id3d12heap1-getprotectedresourcesession"></a>

### ID3D12Heap1::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
    REFIID riid,
    void** ppProtectedSession);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12heap1-getprotectedresourcesession-contract:0:authored:migration-e09fc265c880d0d3-0 -->Retrieves the session associated with this object's creation, not the current
command list session. Association does not change when a command list selects
a different protection context.<!-- d3d12-review-inline:end:resources:AB-id3d12heap1-getprotectedresourcesession-contract:0:authored:migration-e09fc265c880d0d3-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12heap1-getprotectedresourcesession-contract:2:authored:migration-62184f5bc4d043dd-0 -->`riid`

Selects an interface on the associated protected resource session.

`ppProtectedSession`

Receives that interface with a caller-owned COM reference.<!-- d3d12-review-inline:end:resources:AB-id3d12heap1-getprotectedresourcesession-contract:2:authored:migration-62184f5bc4d043dd-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12heap1-getprotectedresourcesession-contract:4:authored:migration-71843d3b1678e3ed-0 -->Returns the interface query's HRESULT. With no associated session it returns
`DXGI_ERROR_NOT_FOUND` and a null output. An unsupported requested interface
returns `E_NOINTERFACE`.<!-- d3d12-review-inline:end:resources:AB-id3d12heap1-getprotectedresourcesession-contract:4:authored:migration-71843d3b1678e3ed-0 --></ins>

<a id="capture-allocation-range"></a>
<a id="capturereplay-allocation-range-query"></a>

## Capture/replay allocation ranges and placement

<a id="recreate-at-placement"></a>

<ins><!-- d3d12-review-inline:begin:resources:recreate-at-placed-buffers:0:authored:integration -->To replay a placed buffer, recreate its underlying heap at the recorded GPU virtual address and reuse the recorded `HeapOffset`. If a fixed address is also requested for the placed buffer, the resulting buffer GPU virtual address must equal that request. The [capture/replay address controls](devices-and-capabilities.md#capture-replay-address-control) configure the startup reservations and per-thread address requests.<!-- d3d12-review-inline:end:resources:recreate-at-placed-buffers:0:authored:integration --></ins>

<a id="api-id3d12pageabletools-getallocation"></a>

### ID3D12PageableTools::GetAllocation

#### Declaration

```cpp
HRESULT GetAllocation(
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE* pAllocation);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:4607:modified:prose -->Query `ID3D12PageableTools` on a resource or heap. `GetAllocation` retrieves the actual GPU virtual address range of an eligible buffer or explicit heap for [capture and replay](#recreate-at-placement).<!-- d3d12-review-inline:end:resources:editor-20261218:4607:modified:prose --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12pageabletools-getallocation-contract:2:authored:migration-5ced831c80daa68e-0 -->`pAllocation`

Receives the StartAddress and byte SizeInBytes of [`D3D12_GPU_VIRTUAL_ADDRESS_RANGE`](raytracing-pipelines.md#d3d12_gpu_virtual_address_range).<!-- d3d12-review-inline:end:resources:AB-id3d12pageabletools-getallocation-contract:2:authored:migration-5ced831c80daa68e-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12pageabletools-getallocation-contract:4:authored:migration-3fe3481d1cc0e585-0 -->Returns `S_OK` on retrieval. Non-buffer resource queries fail (`E_FAIL` in the current validation path). The heap wrapper does not expose implicit heaps through this query.<!-- d3d12-review-inline:end:resources:AB-id3d12pageabletools-getallocation-contract:4:authored:migration-3fe3481d1cc0e585-0 --></ins>

<a id="periodic-trim-notifications"></a>

## Periodic residency trim notifications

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

<ins><!-- d3d12-review-inline:begin:resources:AB-trim-model:0:authored:migration-afd1f442c1a34187-0 -->Periodic trim notifications advise an application/residency layer to reduce
unused or over-budget storage. They do not automatically evict resources or
replace application residency and GPU completion tracking.<!-- d3d12-review-inline:end:resources:AB-trim-model:0:authored:migration-afd1f442c1a34187-0 --></ins>

`D3D12_TRIM_NOTIFICATION_FLAG_PERIODIC_TRIM`

<ins><!-- d3d12-review-inline:begin:resources:AB-trim-periodic:0:modified:opus-flag-heading -->When this flag is set,<!-- d3d12-review-inline:end:resources:AB-trim-periodic:0:modified:opus-flag-heading --></ins> the application is advised to perform the following operations:
- Trim all allocations that were not referenced since the previous periodic trim request by comparing the allocation last referenced fence with the last periodic trim context fence
- Refresh the last periodic trim context fence with the last completed context fence

> Note: "context fence" refers to fence values associated with D3D12 Command Queue contexts, not the callback `pContext` parameter.

`D3D12_TRIM_NOTIFICATION_FLAG_RESTART_PERIODIC_TRIM`

May not be set together with `D3D12_TRIM_NOTIFICATION_FLAG_PERIODIC_TRIM` flag. When this flag is set, the application must reset the last periodic trim context fence to the last completed context fence.

`D3D12_TRIM_NOTIFICATION_FLAG_TRIM_TO_BUDGET`

Indicates that the application usage is over the memory budget, and `NumBytesToTrim` bytes should be trimmed to fit in the new memory budget.

<ins><!-- d3d12-review-inline:begin:resources:AB-trim-callback-lifetime:0:authored:migration-77b3d6d3d4b41fb8-0 -->Callbacks can run on a system thread and registered callbacks are invoked
sequentially. A registration's caller-owned context must survive its possible
invocations. Neither registration nor unregistration may be called from a trim
callback. Notifications carry borrowed callback data; retaining that pointer
does not preserve its stack storage.<!-- d3d12-review-inline:end:resources:AB-trim-callback-lifetime:0:authored:migration-77b3d6d3d4b41fb8-0 --></ins>

<a id="api-id3d12device15-registertrimnotificationcallback"></a>

### ID3D12Device15::RegisterTrimNotificationCallback

#### Declaration

```cpp
HRESULT RegisterTrimNotificationCallback(
    D3D12_REGISTER_TRIM_NOTIFICATION* pData);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device15-registertrimnotificationcallback-contract:0:authored:migration-b819e32c0406df41-0 -->Registers a callback/context and writes its device-local cookie. Multiple
registrations are supported; registering the same callback function twice
without unregistering it returns `DXGI_ERROR_ALREADY_EXISTS`, even if the
context differs.<!-- d3d12-review-inline:end:resources:AB-id3d12device15-registertrimnotificationcallback-contract:0:authored:migration-b819e32c0406df41-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device15-registertrimnotificationcallback-contract:2:authored:migration-ad9123f04135403a-0 -->`pData`

Points to D3D12_REGISTER_TRIM_NOTIFICATION. pfnCallback is required; pContext is opaque caller data. CallbackCookie is output. Valid successful cookies include zero and other values below `DWORD_MAX`.<!-- d3d12-review-inline:end:resources:AB-id3d12device15-registertrimnotificationcallback-contract:2:authored:migration-ad9123f04135403a-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device15-registertrimnotificationcallback-contract:4:authored:migration-b4d79dfc64499958-0 -->Returns `S_OK`, `E_INVALIDARG`, `E_OUTOFMEMORY`, `DXGI_ERROR_ALREADY_EXISTS`, `E_NOTIMPL` when unavailable, or the applicable OS failure. On failure with valid pData, CallbackCookie is zero. Use HRESULT, not cookie zero alone, to distinguish success.<!-- d3d12-review-inline:end:resources:AB-id3d12device15-registertrimnotificationcallback-contract:4:authored:migration-b4d79dfc64499958-0 --></ins>

<a id="api-id3d12device15-unregistertrimnotificationcallback"></a>

### ID3D12Device15::UnregisterTrimNotificationCallback

#### Declaration

```cpp
HRESULT UnregisterTrimNotificationCallback(
    DWORD CallbackCookie);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device15-unregistertrimnotificationcallback-contract:0:authored:migration-b43172e526de9628-0 -->Removes the registration identified by its cookie. Successful removal prevents
later invocations for that registration; synchronize its context lifetime
with outstanding callback activity. Do not call this method inside a callback.<!-- d3d12-review-inline:end:resources:AB-id3d12device15-unregistertrimnotificationcallback-contract:0:authored:migration-b43172e526de9628-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device15-unregistertrimnotificationcallback-contract:2:authored:migration-bfc3876f067ae98a-0 -->`CallbackCookie`

Identifies the device's registration; zero is a valid cookie if registration succeeded.<!-- d3d12-review-inline:end:resources:AB-id3d12device15-unregistertrimnotificationcallback-contract:2:authored:migration-bfc3876f067ae98a-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:resources:AB-id3d12device15-unregistertrimnotificationcallback-contract:4:authored:migration-7a2c32f54b38ac0f-0 -->Returns `S_OK`, `DXGI_ERROR_NOT_FOUND` for a missing registration, or an applicable failure including unavailable-platform `E_NOTIMPL`. Failure is not a guarantee that every intermediate unregistration action was rolled back.<!-- d3d12-review-inline:end:resources:AB-id3d12device15-unregistertrimnotificationcallback-contract:4:authored:migration-7a2c32f54b38ac0f-0 --></ins>

<a id="allocation-driver"></a>

## Runtime, driver and hardware requirements

<a id="heap-resource-driver"></a>

### Heap/resource driver creation model

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:4744:modified:prose -->The runtime can request a heap, a resource or both in one call to [`PFND3D12DDI_CREATEHEAPANDRESOURCE_0111`](#create-heap-resource-ddi).<!-- d3d12-review-inline:end:resources:editor-20261218:4744:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:4746:modified:prose -->Multiple threads can call the resource and heap creation and destruction DDIs concurrently.<!-- d3d12-review-inline:end:resources:editor-20261218:4746:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-ddi-pool-page:0:modified:migration-6eeb4ae021e90dc0-0 -->The runtime chooses<!-- d3d12-review-inline:end:resources:RH-ddi-pool-page:0:modified:migration-6eeb4ae021e90dc0-0 --></ins> CPU access characteristics and location preference of the memory segment. The driver must honor the page & segment request exactly. The runtime understands when a UMA design is available, so will not request `_L1` on UMA designs. The runtime also understands when a cache-coherent UMA design is available, so requests for write-combine will be rare. The runtime will never request `WRITE_BACK` with `_L1`. <ins><!-- d3d12-review-inline:begin:resources:RH-ddi-pool-page:0:modified:migration-4626e4508935b2b5-1 -->The runtime owns<!-- d3d12-review-inline:end:resources:RH-ddi-pool-page:0:modified:migration-4626e4508935b2b5-1 --></ins> any policy related to the functional disparity between integrated and discrete GPU designs.

`_L0` is required to be in system memory segments.

<ins><!-- d3d12-review-inline:begin:resources:RH-ddi-pool-page:2:modified:migration-8f7037fca36efdce-0 -->`_L1` is required to be in video memory segments for discrete GPUs.<!-- d3d12-review-inline:end:resources:RH-ddi-pool-page:2:modified:migration-8f7037fca36efdce-0 --></ins>

Creating a heap is equivalent to creating backing store, just like a section does. The driver is required to call `AllocateCB` <ins><!-- d3d12-review-inline:begin:resources:RH-ddi-allocation-create:0:modified:source-b04e3411f18c5291-0-0 -->during heap creation, supplying `HRTRESOURCE` when associating the allocations with a runtime resource<!-- d3d12-review-inline:end:resources:RH-ddi-allocation-create:0:modified:source-b04e3411f18c5291-0-0 --></ins>.

<ins><!-- d3d12-review-inline:begin:resources:RH-ddi-allocation-destroy:0 -->The driver is required to call `DeallocateCB` during heap destruction, identifying the resource or allocation handles as appropriate.<!-- d3d12-review-inline:end:resources:RH-ddi-allocation-destroy:0 --></ins>

<a id="heap-resource-lifecycle-ddis"></a>

### Heap/resource lifecycle DDIs

<!-- d3d12-review-alert:begin:resources:RL-associations:1:authored:migration-d9a86c2145a53b1a-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Driver entry | Logical API/storage contract |
> |---|---|
> | `PFND3D12DDI_CALCPRIVATEHEAPANDRESOURCESIZES_0111` | Private CPU storage for the heap/resource creation paths below; not [GPU allocation information](#allocation-info) |
> | `PFND3D12DDI_CREATEHEAPANDRESOURCE_0111` | [CreateHeap](#create-heap), [CreateHeap1](#create-heap1); [CreateCommittedResource](#create-committed-resource), [CreateCommittedResource1](#create-committed-resource1), [CreateCommittedResource2](#create-committed-resource2), [CreateCommittedResource3](#create-committed-resource3); [CreatePlacedResource](#create-placed-resource), [CreatePlacedResource1](#create-placed-resource1), [CreatePlacedResource2](#create-placed-resource2); [CreateReservedResource](#create-reserved-resource), [CreateReservedResource1](#create-reserved-resource1), [CreateReservedResource2](#create-reserved-resource2) |
> | `PFND3D12DDI_CALCPRIVATEOPENEDHEAPANDRESOURCESIZES_0043` | Private CPU storage for opening existing heap/resource backing |
> | `PFND3D12DDI_OPENHEAPANDRESOURCE_0043` | Heap/committed resource branches of [OpenSharedHandle](sharing-and-interoperability.md#id3d12device-opensharedhandle); not fence/session opening |
> | `PFND3D12DDI_DESTROYHEAPANDRESOURCE` | [Resource/heap ownership and destruction](#resource-heap-ownership) |

<!-- d3d12-review-alert:end:resources:RL-associations:1:authored:migration-d9a86c2145a53b1a-0 -->

<ins><!-- d3d12-review-inline:begin:resources:RL-associations:2:authored:migration-164ce6638365df54-0 -->The runtime may use an internal resource to represent heap VA storage. An API heap-only result therefore need not correspond to a driver call with a null resource description.<!-- d3d12-review-inline:end:resources:RL-associations:2:authored:migration-164ce6638365df54-0 --></ins>

<a id="heap-resource-private-sizing"></a>

#### Private sizing and runtime-owned storage

```cpp
typedef struct D3D12DDI_HEAP_AND_RESOURCE_SIZES
{
    SIZE_T Heap;
    SIZE_T Resource;
} D3D12DDI_HEAP_AND_RESOURCE_SIZES;
```

```cpp
typedef D3D12DDI_HEAP_AND_RESOURCE_SIZES ( APIENTRY* PFND3D12DDI_CALCPRIVATEHEAPANDRESOURCESIZES_0111)(
    D3D12DDI_HDEVICE hDevice,
    _In_opt_ CONST D3D12DDIARG_CREATEHEAP_0001* pHeapArgs,
    _In_opt_ CONST D3D12DDIARG_CREATERESOURCE_0111* pResourceArgs,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hProtectedResourceSession
);
```

```cpp
typedef D3D12DDI_HEAP_AND_RESOURCE_SIZES ( APIENTRY* PFND3D12DDI_CALCPRIVATEOPENEDHEAPANDRESOURCESIZES_0043 )(
    D3D12DDI_HDEVICE hDevice,
    _In_ CONST D3D12DDIARG_OPENHEAP_0003* pOpenArgs,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hProtectedResourceSession
);
```

<ins><!-- d3d12-review-inline:begin:resources:RL-sizing:1:authored:migration-25a6d35f439e28dc-0 -->`D3D12DDI_HEAP_AND_RESOURCE_SIZES` reports separate private CPU object sizes for the heap and resource.<!-- d3d12-review-inline:end:resources:RL-sizing:1:authored:migration-25a6d35f439e28dc-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-sizing:2:authored:migration-ef2a99c0e968ccf2-0 -->The runtime allocates these private regions. The driver initializes them and must not free them during destruction. Size queries and creation/opening must use matching descriptions and protection contexts.<!-- d3d12-review-inline:end:resources:RL-sizing:2:authored:migration-ef2a99c0e968ccf2-0 --></ins>

<a id="create-heap-resource-ddi"></a>

#### Heap/resource creation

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

<ins><!-- d3d12-review-inline:begin:resources:RL-create:0:authored:migration-dee469b33cd9f3a5-0 -->The runtime resource handle is used for runtime allocation callbacks. A zero protected session handle selects unprotected creation.<!-- d3d12-review-inline:end:resources:RL-create:0:authored:migration-dee469b33cd9f3a5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-create:1:authored:migration-4100fe94126137c7-0 -->Resource-only creation can reserve a new GPU VA range or reuse a buffer's VA placement. Combined creation creates backing and the resource together.<!-- d3d12-review-inline:end:resources:RL-create:1:authored:migration-4100fe94126137c7-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-create:2:authored:migration-91f450cfdfdb6e99-0 -->The driver consumes descriptions, nested layout/format arrays and optional clear values during the call, copying data it needs later.<!-- d3d12-review-inline:end:resources:RL-create:2:authored:migration-91f450cfdfdb6e99-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-create:3:authored:migration-a983fe4edfc9bb10-0 -->On failed creation, the driver releases partial state and additional allocations. A successfully created object receives destruction before its runtime-owned private storage is released, including when later runtime initialization fails.<!-- d3d12-review-inline:end:resources:RL-create:3:authored:migration-a983fe4edfc9bb10-0 --></ins>

<a id="open-heap-resource-ddi"></a>

#### Opening existing backing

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

<ins><!-- d3d12-review-inline:begin:resources:RL-open:1:authored:migration-2bdf8ab03c9043df-0 -->The open description supplies kernel allocation records and driver-private metadata. `InitialResourceState` supplies the initial driver state.<!-- d3d12-review-inline:end:resources:RL-open:1:authored:migration-2bdf8ab03c9043df-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-open:2:authored:migration-8cd0356fae29fa1b-0 -->The driver copies the open metadata it needs for the local object. Open reconstructs a local driver representation of existing backing.<!-- d3d12-review-inline:end:resources:RL-open:2:authored:migration-8cd0356fae29fa1b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-open:3:authored:migration-3582a8c78150b0c4-0 -->Open has the same failed-construction and successful-object cleanup obligations as creation.<!-- d3d12-review-inline:end:resources:RL-open:3:authored:migration-3582a8c78150b0c4-0 --></ins>

<a id="destroy-heap-resource-ddi"></a>

#### Destruction

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYHEAPANDRESOURCE )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HHEAP hHeap,
    D3D12DDI_HRESOURCE hResource
);
```

<ins><!-- d3d12-review-inline:begin:resources:RL-destroy:0:authored:migration-c90de43e972423a3-0 -->Destroy can receive either or both heap/resource handles. It releases driver-owned state without freeing runtime-supplied private regions.<!-- d3d12-review-inline:end:resources:RL-destroy:0:authored:migration-c90de43e972423a3-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-destroy:1:authored:migration-13a7f37d1b058836-0 -->Destroying a locally opened representation must not invalidate backing still owned by another device or process.<!-- d3d12-review-inline:end:resources:RL-destroy:1:authored:migration-13a7f37d1b058836-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RL-payload-roles:0:authored:migration-4b164261a285bfc9-0 -->Driver heap category flags describe admitted resource classes, unlike the API's inverted DENY encoding.<!-- d3d12-review-inline:end:resources:RL-payload-roles:0:authored:migration-4b164261a285bfc9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-payload-roles:1:authored:migration-d2a4f44c192940fa-0 -->Driver resource flags are not numerically interchangeable with API flags. In particular, SHADER_RESOURCE grants shader resource use rather than expressing API DENY_SHADER_RESOURCE.<!-- d3d12-review-inline:end:resources:RL-payload-roles:1:authored:migration-d2a4f44c192940fa-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-payload-roles:2:authored:migration-db2874f1a1e16e74-0 -->`ReuseBufferGPUVA` uses a driver resource handle and byte offset under the [VA reuse contract](#heap-resource-va-reuse).<!-- d3d12-review-inline:end:resources:RL-payload-roles:2:authored:migration-db2874f1a1e16e74-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-payload-roles:3:authored:migration-efcbebbeb619b306-0 -->ROW_MAJOR storage can supply explicit row/slice pitches through `pRowMajorLayout`. GUID storage uses `LayoutGuid`. Neither selects `InitialBarrierLayout`. Without a [capture/replay address request](devices-and-capabilities.md#api-id3d12devicetools-setnextallocationaddress), ordinary creation leaves `CreateAtVirtualAddress` zero; [fixed-address creation](#recreate-at-resource-creation) defines its nonzero meaning.<!-- d3d12-review-inline:end:resources:RL-payload-roles:3:authored:migration-efcbebbeb619b306-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-payload-roles:4:authored:migration-15db2995e4bf9e9e-0 -->The [allocation query](#resource-query-ddis) resolves the storage description before creation. Private CPU object size queries do not replace it.<!-- d3d12-review-inline:end:resources:RL-payload-roles:4:authored:migration-15db2995e4bf9e9e-0 --></ins>

<a id="video-lut-driver"></a>

##### Video processing lookup table flags

<ins><!-- d3d12-review-inline:begin:resources:video-lut621:4:authored:translation -->The runtime maps the [3D table flag](#video-process-3dlut-only) to `D3D12DDI_RESOURCE_FLAG_0106_VIDEO_PROCESS_3DLUT_ONLY` and the [1D table flag](#video-process-1dlut-only) to `D3D12DDI_RESOURCE_FLAG_0106_VIDEO_PROCESS_1DLUT_ONLY`.<!-- d3d12-review-inline:end:resources:video-lut621:4:authored:translation --></ins>

<ins><!-- d3d12-review-inline:begin:resources:video-lut621:5:authored:allocation -->If the hardware requires additional stride or allocation alignment along any axis of a 3D lookup table, the driver must allocate the extra storage. The driver must account for the strides and layout or swizzle so that all accesses within the declared dimensions use the same logical texel coordinates.<!-- d3d12-review-inline:end:resources:video-lut621:5:authored:allocation --></ins>

<ins><!-- d3d12-review-inline:begin:resources:video-lut621:6:authored:transition -->When a [transition](synchronization.md#legacy-resource-barrier) to `D3D12_RESOURCE_STATE_COMMON` follows a write to either table, the driver can convert its layout or compression to a hardware-specific form during that transition.<!-- d3d12-review-inline:end:resources:video-lut621:6:authored:transition --></ins>

<a id="heap-resource-va-reuse"></a>

##### GPU virtual address reservation and capture

<ins><!-- d3d12-review-inline:begin:resources:RL-va-reserve:0:modified:migration-ee70b168bc78637d-0 -->A resource can be created without a heap. When the `ReuseBufferGPUVA.BaseAddress.UMD.hResource` field in the `D3D12DDIARG_CREATERESOURCE_0111` structure is NULL, this reserves GPU virtual memory.<!-- d3d12-review-inline:end:resources:RL-va-reserve:0:modified:migration-ee70b168bc78637d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RL-va-capture:0:modified:source-0f85ff8feba9b5a1-0-0 -->When the `ReuseBufferGPUVA.BaseAddress.UMD.hResource` field in the `D3D12DDIARG_CREATERESOURCE_0111` structure is non-NULL, an aligned offset is passed in `ReuseBufferGPUVA.BaseAddress.UMD.Offset` to the resource creation DDI<!-- d3d12-review-inline:end:resources:RL-va-capture:0:modified:source-0f85ff8feba9b5a1-0-0 --></ins>. A heap will not be created at the same time as creating such a resource.

<ins><!-- d3d12-review-inline:begin:resources:RL-va-address:0:modified:migration-c55f7cff525fc87b-0 -->The driver must capture the effective GPU virtual address of the underlying `ReuseBufferGPUVA.BaseAddress.UMD.hResource`, modified by the `ReuseBufferGPUVA.BaseAddress.UMD.Offset`; and re-use it for the newly created resource. Such a resource cannot be used with [UpdateTileMappings](#update-tile-mappings).<!-- d3d12-review-inline:end:resources:RL-va-address:0:modified:migration-c55f7cff525fc87b-0 --></ins>

<a id="recreate-at-resource-creation"></a>

##### Capture/replay fixed-address creation

<ins><!-- d3d12-review-inline:begin:resources:recreate-at-driver-address:0:authored:integration -->The [capture/replay placement contract](#recreate-at-placement) is conveyed by `CreateAtVirtualAddress` in `D3D12DDIARG_CREATERESOURCE_0111`. Zero selects ordinary creation behavior. A nonzero value is valid only for heaps and buffer resources, and the required GPUVA range must already be reserved. The debug layer validates the non-buffer resource restriction. RecreateAt functionality requires negotiated DDI 0111 or later; the earlier introduction of the field at revision 0109 does not establish support.<!-- d3d12-review-inline:end:resources:recreate-at-driver-address:0:authored:integration --></ins>

<ins><!-- d3d12-review-inline:begin:resources:recreate-at-driver-failure:0:authored:integration -->If the requested address cannot be honored, `PFND3D12DDI_CREATEHEAPANDRESOURCE_0111` must return a failing `HRESULT`. The driver must not substitute another address, fault or trigger a TDR.<!-- d3d12-review-inline:end:resources:recreate-at-driver-failure:0:authored:integration --></ins>

#### PFND3D12DDI_CALCPRIVATEHEAPANDRESOURCESIZES_0111

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CALCPRIVATEHEAPANDRESOURCESIZES_0111:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pHeapArgs`

[in, optional] Heap creation description.

`pResourceArgs`

[in, optional] Resource creation description.

`hProtectedResourceSession`

Driver protected resource session handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CALCPRIVATEHEAPANDRESOURCESIZES_0111:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CALCPRIVATEOPENEDHEAPANDRESOURCESIZES_0043

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CALCPRIVATEOPENEDHEAPANDRESOURCESIZES_0043:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pOpenArgs`

[in] Description of the heap/resource objects being opened.

`hProtectedResourceSession`

Driver protected resource session handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CALCPRIVATEOPENEDHEAPANDRESOURCESIZES_0043:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CREATEHEAPANDRESOURCE_0111

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CREATEHEAPANDRESOURCE_0111:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pHeapArgs`

[in, optional] Heap creation description.

`hHeap`

Driver heap handle.

`hRTResource`

Runtime resource handle.

`pResourceArgs`

[in, optional] Resource creation description.

`pClearValues`

[in, optional] Optimized clear values associated with the resource.

`hProtectedResourceSession`

Driver protected resource session handle.

`hResource`

Driver resource handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CREATEHEAPANDRESOURCE_0111:0:authored:reference-completion --></ins>



#### PFND3D12DDI_OPENHEAPANDRESOURCE_0043

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_OPENHEAPANDRESOURCE_0043:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pOpenArgs`

[in] Description of the heap/resource objects being opened.

`hHeap`

Driver heap handle.

`hRTResource`

Runtime resource handle.

`hProtectedResourceSession`

Driver protected resource session handle.

`hResource`

Driver resource handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_OPENHEAPANDRESOURCE_0043:0:authored:reference-completion --></ins>



#### PFND3D12DDI_DESTROYHEAPANDRESOURCE

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_DESTROYHEAPANDRESOURCE:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hHeap`

Driver heap handle.

`hResource`

Driver resource handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_DESTROYHEAPANDRESOURCE:0:authored:reference-completion --></ins>



<a id="allocation-reflection-driver"></a>

### Allocation reflection and resolved layouts

<ins><!-- d3d12-review-inline:begin:resources:RH-ddi-two-stage:0:modified:opus-present-state -->Creation of a resource goes through two steps.<!-- d3d12-review-inline:end:resources:RH-ddi-two-stage:0:modified:opus-present-state --></ins> These steps are most obviously needed for textures, but buffers must be supported for orthogonality.

1. <ins><!-- d3d12-review-inline:begin:resources:RH-ddi-two-stage:1 -->First, the sizes and alignments of the resource data, additional data header, and additional data are determined along with the parameterized swizzle patterns, using [`CheckResourceAllocationInfo`](#resource-query-ddis). When the resource description is passed into `CheckResourceAllocationInfo`, the `Layout` of the resource description may be set to `_UNDEFINED`. When the `Layout` of the resource description is `STANDARD_SWIZZLE` or `ROW_MAJOR`, the driver must return the corresponding layout.<!-- d3d12-review-inline:end:resources:RH-ddi-two-stage:1 --></ins>
2. Second, the resource is created using the properties derived from this method. During resource creation, the `Layout` will never be set to `_UNDEFINED`, since the driver will have returned a resolved swizzle pattern.

<ins><!-- d3d12-review-inline:begin:resources:RH-ddi-two-stage:1:modified:section-pass-runtime-actor -->The runtime also uses this DDI to answer application [allocation information queries](#allocation-info) before resource creation.<!-- d3d12-review-inline:end:resources:RH-ddi-two-stage:1:modified:section-pass-runtime-actor --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-storage-layout-context:0:authored:migration-949710d58fa31e40-0 -->The driver's texture storage `Layout` here is distinct from the enhanced barrier `InitialLayout` parameter. In particular, the no-layout value required for buffer creation with enhanced barriers does not request an unresolved driver texture layout.<!-- d3d12-review-inline:end:resources:RH-storage-layout-context:0:authored:migration-949710d58fa31e40-0 --></ins>

This method enables applications to calculate the size of resources and understand alignment requirements. The size of a resource needs to include any additional data necessary that the application may not expect. For example, depth stencil textures may need additional data for early depth fail optimizations.

This method can be called from multiple threads and must return the same result when the same input resource and flag parameters are passed.

Sizes must be <ins><!-- d3d12-review-inline:begin:resources:RH-ddi-full-allocation-size:2:modified:source-f61eead8750088e3-0-0 -->nondecreasing<!-- d3d12-review-inline:end:resources:RH-ddi-full-allocation-size:2:modified:source-f61eead8750088e3-0-0 --></ins> with respect to dimensions. A resource descriptor with the same parameters but greater or equal dimensions must return a size that is greater or equal to the other resource descriptor.

The alignment fields must be a power of two, and the alignment requirements must not be larger than 64KiB, unless the number of MSAA samples is greater than 1.

<ins><!-- d3d12-review-inline:begin:resources:RH-ddi-optimization:0:modified:source-bf63ad901547dac5-0-0 -->Resource optimization flags<!-- d3d12-review-inline:end:resources:RH-ddi-optimization:0:modified:source-bf63ad901547dac5-0-0 --></ins> are intentionally separated from resource creation flags to highlight how they are intended to be used by the driver. They should only influence the driver's choice of device-dependent swizzle pattern. <ins><!-- d3d12-review-inline:begin:resources:RH-ddi-optimization:0:modified:source-bf63ad901547dac5-1-0 -->Resource optimization flags<!-- d3d12-review-inline:end:resources:RH-ddi-optimization:0:modified:source-bf63ad901547dac5-1-0 --></ins> cannot choose a resource layout which would preclude orthogonally supporting such other resource properties, like resource misc flags, in general.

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

<ins><!-- d3d12-review-inline:begin:resources:IF04-tight-driver-gate:0:authored:migration-a83a48018c74db3d-0 -->The runtime forwards `D3D12_RESOURCE_FLAG_USE_TIGHT_ALIGNMENT` as
`D3D12DDI_RESOURCE_FLAG_0111_USE_TIGHT_ALIGNMENT` only after the driver reports
tight alignment support through `D3D12DDICAPS_TYPE_TIGHT_ALIGNMENT_TIER_0111`
(1089), using `D3D12DDI_TIGHT_ALIGNMENT_TIER_DATA_0111`.<!-- d3d12-review-inline:end:resources:IF04-tight-driver-gate:0:authored:migration-a83a48018c74db3d-0 --></ins>

The `AlignmentRestriction` parameter of the DDI <ins><!-- d3d12-review-inline:begin:resources:A-tight-ddi:0:modified:migration-e8316ed009a04eba-0 -->is set<!-- d3d12-review-inline:end:resources:A-tight-ddi:0:modified:migration-e8316ed009a04eba-0 --></ins> to the minimum acceptable alignment value based on <ins><!-- d3d12-review-inline:begin:resources:A-tight-ddi:0:occurrence:95122b9a3aa0-0 -->the [tight alignment tables](#tight-alignment)<!-- d3d12-review-inline:end:resources:A-tight-ddi:0:occurrence:95122b9a3aa0-0 --></ins> during resource creation (varies based on placed vs committed resource requirements, which can't be inferred in the `CheckResourceAllocationInfo` call the way it can in `CreateHeapAndResource`).
<ins><!-- d3d12-review-inline:begin:resources:A-tight-ddi:0:occurrence:d34125704401-1 -->Drivers must return an alignment between the `AlignmentRestriction` and the max alignment value in the [tight alignment tables](#tight-alignment), subject to a valid requested alignment floor.<!-- d3d12-review-inline:end:resources:A-tight-ddi:0:occurrence:d34125704401-1 --></ins>

IMPORTANT: Drivers should size buffers appropriately (`desc.width`) rather than assume 64KiB size when `D3D12DDI_RESOURCE_FLAG_0111_USE_TIGHT_ALIGNMENT` is set.
`CheckExistingResourceAllocationInfo_*` should also return appropriate values for resources that were created with tight alignment.

<ins><!-- d3d12-review-inline:begin:resources:A-tight-committed:0:modified:opus-driver-suballocation -->Drivers do not need to manage suballocations for committed resources.<!-- d3d12-review-inline:end:resources:A-tight-committed:0:modified:opus-driver-suballocation --></ins>

**Note: For drivers that report LargePageSupport for VidMM allocations, it is acceptable and optimal for allocations that are a multiple of the LargePage size to be aligned to the large page size instead of using the 4KiB alignment.**

Starting in DDI 0115, the runtime <ins><!-- d3d12-review-inline:begin:resources:A-tight-implicit-ddi:0:modified:migration-c9bd38dc8f9446cd-0 -->sets<!-- d3d12-review-inline:end:resources:A-tight-implicit-ddi:0:modified:migration-c9bd38dc8f9446cd-0 --></ins> the `D3D12DDI_HEAP_FLAG_0115_IMPLICIT` bit to true in the `D3D12DDIARG_CREATEHEAP_0001::Flags` parameter of `CreateHeapAndResource` calls for committed resources.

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

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_MAKERESIDENT_0001 )(
     D3D12DDI_HDEVICE hDevice, D3D12DDIARG_MAKERESIDENT_0001* pArgs );
```

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_EVICT2 )(
     D3D12DDI_HDEVICE hDevice, CONST D3D12DDIARG_EVICT* pArgs );
```

```cpp
typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_MAKERESIDENT_CB)(
    _In_    D3D12DDI_HRTDEVICE hRTDevice,
    _In_    D3D12DDI_HRTPAGINGQUEUE hRTPagingQueue,
    _Inout_ D3DDDI_MAKERESIDENT* pArgs
    );
```

```cpp
typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_EVICT_CB)(
    _In_    D3D12DDI_HRTDEVICE hRTDevice,
    _In_ const D3DDDICB_EVICT* pArgs
    );
```

<ins><!-- d3d12-review-inline:begin:resources:RM-residency-roles:0:authored:migration-4a4c6ec35792e3a9-0 -->`pObjects` pairs driver-private handles with `D3D12DDI_HANDLETYPE` discriminators. The runtime may replace committed resources with their owning heap and batch residency work.<!-- d3d12-review-inline:end:resources:RM-residency-roles:0:authored:migration-4a4c6ec35792e3a9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RM-residency-roles:1:authored:migration-53c278c6ce0f5349-0 -->MakeResident receives `NumAdapters` runtime paging queue handles and an
equally sized output paging fence array. Handles are opaque runtime
associations. The UMD passes the corresponding handle to MakeResidentCb,
not as a UMD command queue or a directly dereferenceable OS handle.
The callback separately receives `hRTDevice` and the kernel allocation
request. EvictCb instead receives `hRTDevice` and a const eviction
request. It has no paging queue argument or paging fence output.<!-- d3d12-review-inline:end:resources:RM-residency-roles:1:authored:migration-53c278c6ce0f5349-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RM-residency-roles:2:authored:migration-07a804265c1a12bd-0 -->The driver translates its objects into kernel allocation lists and converts the residency flags to their kernel meanings.<!-- d3d12-review-inline:end:resources:RM-residency-roles:2:authored:migration-07a804265c1a12bd-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RM-pending:0:authored:migration-6c76a55c48b13c68-0 -->`E_PENDING` from the MakeResident DDI reports accepted paging work,
not an ordinary failed residency request. `WaitMask` must identify at
least one affected paging queue. Only the indicated elements of
`pPagingFenceValue` are valid, and only on this return path.
Bit `i` selects element `i` in both the paging queue and fence value arrays;
only bits below `NumAdapters` are valid. Values from
different paging queues are distinct domains and must not be compared
as one global counter. Other successful returns require no reported
paging wait. Other failed `HRESULT`s report failure.<!-- d3d12-review-inline:end:resources:RM-pending:0:authored:migration-6c76a55c48b13c68-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:5374:modified:prose -->The runtime combines pending dependencies separately for each paging queue. [MakeResident](#make-resident) waits for those dependencies. [EnqueueMakeResident](#enqueue-make-resident) orders them before the application fence signal.<!-- d3d12-review-inline:end:resources:editor-20261218:5374:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RM-pending-batch-maximum:0 -->The `MakeResident` DDI call will specify an array of handles that must be translated to an array of `D3DKMT_HANDLE`s. Because the driver may group multiple allocations in a resource, it is possible that multiple calls to `MakeResidentCb` may be required to satisfy the request. It is imperative that drivers that need to do this are able to return the proper fence value to user mode. If VidMm detects that an array of allocations is already made resident, it may return `STATUS_PENDING` while also providing a fence value that is older than the current batch. The runtime translates the kernel status into the callback's `HRESULT`; pending is reported as `E_PENDING`. The driver must detect this condition, and return not the "newest" fence, but instead must use the "max" fence across callbacks for the same paging queue that return `E_PENDING` (using the applicable paging counter width and wraparound ordering).<!-- d3d12-review-inline:end:resources:RM-pending-batch-maximum:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-ddi-residency-flags:0:modified:migration-74caa7af6b90b18f-0 -->The driver `MakeResident` and `Evict` entry points<!-- d3d12-review-inline:end:resources:RH-ddi-residency-flags:0:modified:migration-74caa7af6b90b18f-0 --></ins> support multiple threads calling into them simultaneously, so the driver must use fine-grained synchronization when appropriate. The driver must forward the flags passed in to both `MakeResident` and `Evict` to the callback routines, <ins><!-- d3d12-review-inline:begin:resources:RH-ddi-residency-flags:0 -->and report MakeResident's resulting paging fence dependencies through its pending outputs.<!-- d3d12-review-inline:end:resources:RH-ddi-residency-flags:0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-ddi-resident-all-or-nothing:0:modified:migration-35b76389b614f2b9-0 -->For a driver `MakeResident` residency batch, drivers must obey the "all or nothing" policy.<!-- d3d12-review-inline:end:resources:RH-ddi-resident-all-or-nothing:0:modified:migration-35b76389b614f2b9-0 --></ins> That is, a call to `MakeResident` must fully succeed, or fully fail, and cannot return to the caller with a partially resident state. The runtime manages return values from kernel in the callback routine, as well as cleanup involved with batching during the runtime's `MakeResident` call. When the driver translates the driver objects to the appropriate `D3DKMT_HANDLE` array for the callback routine, it may process resources that contain more than one allocation per resource. Therefore the driver is required to do one of two things:

- Ensure that the array used to hold the `D3DKMT_HANDLE`s is large enough to accommodate all allocations in one batch. All failure cases will then be handled in the callback routine in the runtime.
- The other option is to batch calls internally to the callback routine. While this is discouraged if the previous method can be done, it may be unavoidable to achieve optimal performance requirements. In this case it is absolutely critical that the driver cleanup all failure cases. This means that if the array is translated to two batches, and the callback routine returns an error on the second batch, the driver must manually call `EvictCb` on the first batch.

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:5385:modified:prose -->The requirement to roll back earlier batches when a residency batch fails covers the residency work, not a later failure to submit an asynchronous completion signal.<!-- d3d12-review-inline:end:resources:editor-20261218:5385:modified:prose --></ins>



##### PFND3D12DDI_MAKERESIDENT_CB

###### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_MAKERESIDENT_CB:0:authored:reference-completion -->`hRTDevice`

[in] Runtime device callback context.

`hRTPagingQueue`

[in] Runtime paging queue for the allocation residency work.

`pArgs`

[in, out] Kernel allocation residency request and returned paging fence information.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_MAKERESIDENT_CB:0:authored:reference-completion --></ins>



##### PFND3D12DDI_EVICT_CB

###### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_EVICT_CB:0:authored:reference-completion -->`hRTDevice`

[in] Runtime device callback context.

`pArgs`

[in] Kernel allocation eviction request.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_EVICT_CB:0:authored:reference-completion --></ins>

#### PFND3D12DDI_MAKERESIDENT_0001

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_MAKERESIDENT_0001:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

Residency request and result storage.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_MAKERESIDENT_0001:0:authored:reference-completion --></ins>



#### PFND3D12DDI_EVICT2

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_EVICT2:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

Eviction request.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_EVICT2:0:authored:reference-completion --></ins>



<a id="resident-destruction-driver"></a>

### Resident object destruction

The driver must set the `AssumeNotInUse` and `SynchronousDestroy` flags when calling `DeallocateCB` for any DXGK allocations associated with the DDI handles that support residency operations. Heaps and resources are the DDI handle types most commonly associated with residency operations.

The driver should be able to set these flags for all DXGK allocations; but it's possible a few internal UMD allocations may still require different flag settings.

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:5455:modified:prose -->Applications synchronize CPU and GPU access to persistently mapped resources and manage [residency](#resident-objects) and [object lifetime](execution.md#lifetime).<!-- d3d12-review-inline:end:resources:editor-20261218:5455:modified:prose --></ins>

The application expects the residency budget to be immediately affected by the destruction of heaps & resources, and keeps tighter control of CPU work with these flags always set. If the flags are not used, a two-second compute task can cause large heap destructions to be wastefully deferred when that compute task is known to not use those heaps. And, DXGK asynchronous processing for deallocation can cause glitches on the render thread.

<a id="hardware-memory-access"></a>

### Hardware memory access requirements

1. <ins><!-- d3d12-review-inline:begin:resources:RH-hardware-page-access:0 -->The GPU must read and write data to and from memory pages. When such pages are accessible by the CPU, they must be able to be marked as write-back or write-combine for the CPU.<!-- d3d12-review-inline:end:resources:RH-hardware-page-access:0 --></ins>
    1. The GPU must be able to read and write single-dimensional buffer data & multi-dimensional texture data to and from such pages for all GPU operations, like copying, constant reads, vertex reads, index reads, indirect draw reads, buffer & texture loading and sampling, buffer & texture rendering, UAV processing, and even depth-stencil. Resource restrictions and undefined behavior still apply.

<!-- d3d12-review-alert:begin:resources:RH-hardware-write-bytes:0:modified:migration-ad71b87c2b63d2cd-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The following GPU write operations are well-defined, such that the CPU and/ or other GPU engines can guarantee writes to heaps without losing memory write operations. Bytes within row padding must not be modified.
> 1. Copy, resolve, stream output, decoder, encoder, and capture GPU-write operations modify only the bytes in the destination resource where each copied texel data resides, as specified by the operation.
> 2. UAV write operations modify only the bytes in the destination resource in which the modified UAV element resides.

<!-- d3d12-review-alert:end:resources:RH-hardware-write-bytes:0:modified:migration-ad71b87c2b63d2cd-0 -->

<ins><!-- d3d12-review-inline:begin:resources:N-resource-operations-memory-boundary:0:authored:migration-37bd2589abb94598-0 -->These write boundaries apply to the [ordinary resource operations](resource-operations.md#resource-operations), including their copy, clear, resolve and discard regions. See [formatted transfer footprints](resource-operations.md#copy-representation) and [pitch/dimension capabilities](resource-operations.md#copy-pitch). Transfer footprints do not expose opaque texture allocation layout.<!-- d3d12-review-inline:end:resources:N-resource-operations-memory-boundary:0:authored:migration-37bd2589abb94598-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-hardware-io-coherence:0 -->GPUs capable of I/O coherence must use it when write-back is required or chosen for pages that reside in physical system memory.<!-- d3d12-review-inline:end:resources:RH-hardware-io-coherence:0 --></ins>

D3D12 allows metadata on all textures, not just those with `RENDER_TARGET` or `DEPTH_STENCIL` flags. However, any metadata on non-RT/DS textures must not require full subresource copies for initialization. Instead, the metadata must be robust enough to honor the app initializing each texel, discretely, from all possible initial physical memory values.

<a id="tiled-driver"></a>

### Tiled resource driver contract

<ins><!-- d3d12-review-inline:begin:resources:TILED-ddi-introduction:0:authored:migration-29da2cfefc9db32d-0 -->`GetMipPacking` reports the packed mip count and packed tile count. The runtime combines them with standard tile shapes and subresource traversal to answer GetResourceTiling.<!-- d3d12-review-inline:end:resources:TILED-ddi-introduction:0:authored:migration-29da2cfefc9db32d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-ddi-introduction:1:authored:migration-cb89ff87ea0de2dd-0 -->Reserved creation uses the common heap/resource DDIs without allocating physical heap storage.<!-- d3d12-review-inline:end:resources:TILED-ddi-introduction:1:authored:migration-cb89ff87ea0de2dd-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:5484:modified:prose -->For `UpdateTileMappings`, the runtime supplies the origin for omitted coordinates. When both API region arrays are null, it supplies an explicit region size covering the whole resource. A null DDI region size array denotes single-tile regions. For one range, the runtime replaces a null API tile count array with the total selected tile count. For multiple ranges, a null DDI tile count array denotes one tile per range.<!-- d3d12-review-inline:end:resources:editor-20261218:5484:modified:prose --></ins>

<a id="tile-driver-roles"></a>

#### Logical API associations and driver parameters

<!-- d3d12-review-alert:begin:resources:TD-associations:0:authored:migration-a8acec70c0564b85-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Driver entry | API operation / query use |
> |---|---|
> | `PFND3D12DDI_UPDATETILEMAPPINGS` | [UpdateTileMappings](#update-tile-mappings) |
> | `PFND3D12DDI_COPYTILEMAPPINGS` | [CopyTileMappings](#copy-tile-mappings) |
> | `PFND3D12DDI_GETMIPPACKING` | Packed mip and tile counts used by [GetResourceTiling](#get-resource-tiling) |

<!-- d3d12-review-alert:end:resources:TD-associations:0:authored:migration-a8acec70c0564b85-0 -->

<ins><!-- d3d12-review-inline:begin:resources:TD-associations:1:authored:migration-b22edc3d3e8e42c4-0 -->The video queue table contains mapping slots, but this does not add application tile mapping support on video queues.<!-- d3d12-review-inline:end:resources:TD-associations:1:authored:migration-b22edc3d3e8e42c4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TD-lifetime-errors:0:authored:migration-f003bf3727096fe9-0 -->The driver captures the CPU coordinate, region and range arrays needed for later queue processing before returning.<!-- d3d12-review-inline:end:resources:TD-lifetime-errors:0:authored:migration-f003bf3727096fe9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TD-mip-query:1:authored:migration-12d44220fb5a8dfe-0 -->The runtime can cache GetMipPacking results. GetResourceTiling need not issue this DDI on every call.<!-- d3d12-review-inline:end:resources:TD-mip-query:1:authored:migration-12d44220fb5a8dfe-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:5502:modified:prose -->For mapping updates and copies, the driver reports errors through [`pfnSetErrorCb`](devices-and-capabilities.md#pfnd3d12ddi_seterror_cb). Valid errors are out of memory and device removed. On an out-of-memory error, for example when allocating page table storage, the driver must leave the mappings unchanged.<!-- d3d12-review-inline:end:resources:editor-20261218:5502:modified:prose --></ins>


<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.5.4:2 -->For a given tiled resource, `PFND3D12DDI_GETMIPPACKING` returns how many mips
are packed and how many tiles are needed to store all the packed mips.
Packed mips include cases where multiple small mips share tile(s) and
also mips for which a given device cannot use standard tile shapes.  It is possible
for an entire resource to be considered packed.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.5.4:2 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:5514:modified:prose -->The driver reports counts rather than the pixel layout of the packed tiles. See [packed mip mapping requirements](#tiled-mipmap-packing).<!-- d3d12-review-inline:end:resources:editor-20261218:5514:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:TILED-archive-5.9.5.4:4 -->For array surfaces, the returned values are the counts for a single array slice,
given the tile breakdown is identical for the mipmaps of each array slice.<!-- d3d12-review-inline:end:resources:TILED-archive-5.9.5.4:4 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:5521:modified:prose -->On Tier 2 and higher, the driver must not pack a mip level that fills at least one standard tile in every dimension. The runtime removes the device if the driver violates this rule. For a mip level at least one tile wide but less than one tile high, the driver can use custom packing. Standard tiling is preferable when possible because it lets the application manage individual tiles.<!-- d3d12-review-inline:end:resources:editor-20261218:5521:modified:prose --></ins>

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

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_COPYTILEMAPPINGS )( D3D12DDI_HCOMMANDQUEUE hCommandQueue,
    D3D12DDI_HRESOURCE hDstResource, _In_ const D3D12DDI_TILED_RESOURCE_COORDINATE* pDstRegionStartCoord,
    D3D12DDI_HRESOURCE hSrcResource, _In_ const D3D12DDI_TILED_RESOURCE_COORDINATE* pSrcRegionStartCoord,
    _In_ const D3D12DDI_TILE_REGION_SIZE* pRegionSize, D3D12DDI_TILE_MAPPING_FLAGS Flags );
```

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_GETMIPPACKING )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HRESOURCE hTiledResource,
    _Out_ UINT* pNumPackedMips,
    _Out_ UINT* pNumTilesForPackedMips
);
```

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

<ins><!-- d3d12-review-inline:begin:resources:TR4-arrayed-packed-mips:2:modified:opus-driver-tier-report -->Drivers report Tier 4 through `D3D12DDI_TILED_RESOURCES_TIER_0117_4` starting at DDI version 0117. Reporting Tier 4 requires supporting and testing the [arrayed packed mip](#arrayed-packed-mips) resource shape.<!-- d3d12-review-inline:end:resources:TR4-arrayed-packed-mips:2:modified:opus-driver-tier-report --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:N-shared-driver-options:0:authored:migration-b17d56898e960c5c-0 -->The common driver options payload, including `TiledResourcesTier`, is [`D3D12DDI_D3D12_OPTIONS_DATA_0089`](devices-and-capabilities.md#d3d12ddi_d3d12_options_data_0089).<!-- d3d12-review-inline:end:resources:N-shared-driver-options:0:authored:migration-b17d56898e960c5c-0 --></ins>

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CHECKMULTISAMPLEQUALITYLEVELS )(
    D3D12DDI_HDEVICE hDevice,
    DXGI_FORMAT Format,
    UINT SampleCount,
    D3D12DDI_MULTISAMPLE_QUALITY_LEVEL_FLAGS Flags,
    _Out_ UINT* pNumQualityLevels
);
```

```cpp
typedef enum D3D12DDI_MULTISAMPLE_QUALITY_LEVEL_FLAGS
{
    D3D12DDI_MULTISAMPLE_QUALITY_LEVEL_FLAG_NONE            = 0,
    D3D12DDI_MULTISAMPLE_QUALITY_LEVEL_FLAG_TILED_RESOURCE  = 0x1
} D3D12DDI_MULTISAMPLE_QUALITY_LEVEL_FLAGS;
```

<ins><!-- d3d12-review-inline:begin:resources:RL-tiled-creation-forward:0:authored:migration-a5c3aa286bfeeed7-0 -->Tiled resource creation uses the common [creation payload](#heap-resource-driver-types), [lifecycle](#heap-resource-lifecycle-ddis) and [allocation query](#resource-query-ddis).<!-- d3d12-review-inline:end:resources:RL-tiled-creation-forward:0:authored:migration-a5c3aa286bfeeed7-0 --></ins>

#### PFND3D12DDI_UPDATETILEMAPPINGS

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_UPDATETILEMAPPINGS:0:authored:reference-completion -->`hCommandQueue`

Driver command queue for the operation.

`hResource`

Driver resource handle.

`NumTiledResourceRegions`

Number of tiled-resource regions.

`pResourceRegionStartCoords`

[in] Starting coordinate of each tiled-resource region.

`pResourceRegionSizes`

[in, optional] Extent of each tiled-resource region.

`hHeap`

Driver heap handle.

`NumRanges`

Number of heap tile ranges.

`pRangeFlags`

[in, optional] Tile range flags for each heap range.

`pHeapStartOffsets`

[in, optional] Starting heap tile offset for each range.

`pRangeTileCounts`

[in, optional] Number of tiles in each heap range.

`Flags`

Tile mapping flags.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_UPDATETILEMAPPINGS:0:authored:reference-completion --></ins>



#### PFND3D12DDI_COPYTILEMAPPINGS

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_COPYTILEMAPPINGS:0:authored:reference-completion -->`hCommandQueue`

Driver command queue for the operation.

`hDstResource`

Driver resource handle.

`pDstRegionStartCoord`

[in] Starting coordinate of the destination tiled-resource region.

`hSrcResource`

Driver resource handle.

`pSrcRegionStartCoord`

[in] Starting coordinate of the source tiled-resource region.

`pRegionSize`

[in] Extent of the tiled-resource region.

`Flags`

Tile mapping flags.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_COPYTILEMAPPINGS:0:authored:reference-completion --></ins>



#### PFND3D12DDI_GETMIPPACKING

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_GETMIPPACKING:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hTiledResource`

Driver resource handle.

`pNumPackedMips`

[out] Receives the number of packed mip levels.

`pNumTilesForPackedMips`

[out] Receives the number of tiles occupied by packed mip levels.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_GETMIPPACKING:0:authored:reference-completion --></ins>



<a id="heap-mapping-ddis"></a>

### Heap mapping driver interfaces

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_MAPHEAP )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HHEAP hHeap, _Out_ VOID** ppData );
```

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_UNMAPHEAP )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HHEAP hHeap );
```

<ins><!-- d3d12-review-inline:begin:resources:editor-20261218:5779:modified:prose -->The runtime caches successful heap mappings and serializes updates to the mapping reference count. Nested [`Map`](#resource-map) calls need not repeat `MapHeap`. The runtime calls `UnmapHeap` when [`Unmap`](#resource-unmap) releases the final mapping reference.<!-- d3d12-review-inline:end:resources:editor-20261218:5779:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RM-map-roles:2:authored:migration-385ea3711ad0434e-0 -->MapHeap receives no application read/write range, subresource index or discard/DO_NOT_WAIT mode.<!-- d3d12-review-inline:end:resources:RM-map-roles:2:authored:migration-385ea3711ad0434e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RH-map-busy-heap:0:modified:source-84c44bd8c813a5a7-0-0 -->CPU-accessible heaps can<!-- d3d12-review-inline:end:resources:RH-map-busy-heap:0:modified:source-84c44bd8c813a5a7-0-0 --></ins> be mapped at the DDI level, even while the GPU is busy reading or writing to the resource. The runtime will understand how to handle the lack of I/O coherence.

#### PFND3D12DDI_MAPHEAP

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_MAPHEAP:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hHeap`

Driver heap handle.

`ppData`

[out] Receives the CPU address of the mapped heap.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_MAPHEAP:0:authored:reference-completion --></ins>



#### PFND3D12DDI_UNMAPHEAP

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_UNMAPHEAP:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hHeap`

Driver heap handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_UNMAPHEAP:0:authored:reference-completion --></ins>



<a id="resource-query-ddis"></a>

### Allocation query driver interface

<ins><!-- d3d12-review-inline:begin:resources:RQ-N052:0:authored:migration-07830c675689e890-0 -->The runtime queries per-resource driver information and combines it into the API's aggregate size, alignment and placement offset results.<!-- d3d12-review-inline:end:resources:RQ-N052:0:authored:migration-07830c675689e890-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N054:0:authored:migration-dbd6ee03be91f7b1-0 -->This query also prepares resource creation. Its output describes resource storage and optional additional-data regions, including resolved layout and swizzle transitions.<!-- d3d12-review-inline:end:resources:RQ-N054:0:authored:migration-dbd6ee03be91f7b1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:RQ-N055:0:authored:migration-d2a28bbc73c67ce3-0 -->The query shares `D3D12DDIARG_CREATERESOURCE_0111` with creation and receives a 32-bit alignment restriction.<!-- d3d12-review-inline:end:resources:RQ-N055:0:authored:migration-d2a28bbc73c67ce3-0 --></ins>

#### PFND3D12DDI_CHECKRESOURCEALLOCATIONINFO_0111

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CHECKRESOURCEALLOCATIONINFO_0111:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pResourceArgs`

[in] Resource creation description.

`OptimizationFlags`

Resource optimization flags used for the allocation query.

`AlignmentRestriction`

Alignment restriction for the resource allocation query.

`VisibleNodeMask`

Visibility mask for the allocation query.

`pAllocationInfo`

[out] Receives the resource allocation requirements.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CHECKRESOURCEALLOCATIONINFO_0111:0:authored:reference-completion --></ins>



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

<ins><!-- d3d12-review-inline:begin:resources:RQ-N057:0:authored:migration-b0dd290d3295c75c-0 -->The runtime supplies the UMD device, an existing driver resource handle and
the subresource index. The UMD returns its actual resource-relative offset,
row/depth strides and pre-swizzle offsets, consistent with the resource's
chosen layout. These are backing layout facts, not an adapter-independent
copyable footprint. The runtime uses them for mapping and CPU re-layout;
the DDI does not perform the CPU transfer and returns no `HRESULT`. There is
no corresponding one-to-one ReadFromSubresource or WriteToSubresource copy DDI.<!-- d3d12-review-inline:end:resources:RQ-N057:0:authored:migration-b0dd290d3295c75c-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CHECKSUBRESOURCEINFO:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hResource`

Driver resource handle.

`Subresource`

Subresource index being queried.

`pSubresourceInfo`

[out] Receives the subresource layout information.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CHECKSUBRESOURCEINFO:0:authored:reference-completion --></ins>



<a id="driver-allocation-services"></a>

### Driver allocation, offer/reclaim and allocation queries

```cpp
typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_ALLOCATE_CB_0022)(
    _In_ D3D12DDI_HRTDEVICE hRTDevice, _Inout_ D3D12DDICB_ALLOCATE_0022* pArgs );

typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_DEALLOCATE_CB_0022)(
    _In_ D3D12DDI_HRTDEVICE hRTDevice, _In_ CONST D3D12DDICB_DEALLOCATE_0022* pArgs );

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

typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_OFFERALLOCATIONS_CB)(
    _In_ D3D12DDI_HRTDEVICE hRTDevice,
    _In_ CONST D3D12DDICB_OFFERALLOCATIONS* pArgs
    );

typedef _Check_return_ HRESULT(APIENTRY CALLBACK *PFND3D12DDI_RECLAIMALLOCATIONS2_CB)(
    _In_    D3D12DDI_HRTDEVICE hRTDevice,
    _In_    D3D12DDI_HRTPAGINGQUEUE hRTPagingQueue,
    _Inout_ D3D12DDICB_RECLAIMALLOCATIONS2* pArgs
    );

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

typedef HRESULT ( APIENTRY* PFND3D12DDI_OFFERRESOURCES )(
     D3D12DDI_HDEVICE hDevice, CONST D3D12DDIARG_OFFERRESOURCES* pArgs );

typedef HRESULT ( APIENTRY* PFND3D12DDI_RECLAIMRESOURCES_0001 )(
     D3D12DDI_HDEVICE hDevice, D3D12DDIARG_RECLAIMRESOURCES_0001* pArgs );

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

typedef D3D12DDI_GPU_VIRTUAL_ADDRESS ( APIENTRY* PFND3D12DDI_CHECKRESOURCEVIRTUALADDRESS )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HRESOURCE hResource  );

typedef VOID ( APIENTRY* PFND3D12DDI_CHECKEXISITINGRESOURCEALLOCATIONINFO_0022 )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HRESOURCE hResource, _Out_ D3D12DDI_RESOURCE_ALLOCATION_INFO_0022* pAllocationInfo );

typedef D3DKMT_HANDLE ( APIENTRY* PFND3D12DDI_CHECKRESOURCEALLOCATIONHANDLE )( D3D12DDI_HDEVICE hDevice, D3D10DDI_HRESOURCE hResource );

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

typedef void (APIENTRY* PFND3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054)(
    D3D12DDI_HDEVICE hDevice, UINT NodeIndex, D3D12DDI_MEMORY_SEGMENT_GROUP_0054 MemorySegmentGroup, _Out_ D3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054* pVideoMemoryInfo);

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

<ins><!-- d3d12-review-inline:begin:resources:CS-allocation-boundary:0:authored:migration-d05e49f6ab3c637b-0 -->Allocation, deallocation and allocation-offer/reclaim callbacks run from driver to runtime. They use runtime device/paging queue handles and kernel allocation packets.<!-- d3d12-review-inline:end:resources:CS-allocation-boundary:0:authored:migration-d05e49f6ab3c637b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CS-allocation-boundary:1:authored:migration-86363fa8eb66f22d-0 -->`AllocateCb` uses `NumAllocations` and the allocation info array, with
driver-private byte payloads, optional supplied system memory and per-allocation
outputs. Deallocation
identifies the runtime resource/allocation handle list and flags. Packet/private metadata consumption is separate from the
lifetime of backing system memory and the resulting allocation objects.<!-- d3d12-review-inline:end:resources:CS-allocation-boundary:1:authored:migration-86363fa8eb66f22d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CS-allocation-boundary:2:authored:migration-fe3a506f2d57b63b-0 -->Driver `OfferResources` and `ReclaimResources` operate on tagged driver
objects. Their allocation callbacks instead use kernel handle lists.
Offering storage permits its contents to be discarded; reclaim reports
per-object/per-allocation discard results rather than reconstructing lost
data. Before subsequent use, discarded contents must be reestablished.
The reclaim resource packet associates paging queues/fence values with
adapter entries and reports valid waits through its mask; paging counters
from different queues are not one globally ordered sequence.
[Residency](#residency-driver-interfaces) ordering and lifetime rules
are separate from whether contents survived an offer.<!-- d3d12-review-inline:end:resources:CS-allocation-boundary:2:authored:migration-fe3a506f2d57b63b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CS-allocation-queries:0:authored:migration-c6edcf181d6b5ca1-0 -->CheckResourceVirtualAddress returns a driver resource's GPU address. CheckExistingResourceAllocationInfo reports the existing allocation's resolved sizes, alignments, layout and swizzle transitions.<!-- d3d12-review-inline:end:resources:CS-allocation-queries:0:authored:migration-c6edcf181d6b5ca1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:recreate-at-capture-size:0:authored:integration -->For capture/replay, `ResourceDataSize` returned by `PFND3D12DDI_CHECKEXISITINGRESOURCEALLOCATIONINFO_0022` supplies the allocation size recorded for [startup GPUVA reservation](devices-and-capabilities.md#api-id3d12tools1-reservegpuvarangesatcreate).<!-- d3d12-review-inline:end:resources:recreate-at-capture-size:0:authored:integration --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CS-allocation-queries:1:authored:migration-0f20b6727a9b3553-0 -->CheckResourceAllocationHandle returns a kernel allocation handle and retains the published `D3D10DDI_HRESOURCE` parameter type.<!-- d3d12-review-inline:end:resources:CS-allocation-queries:1:authored:migration-0f20b6727a9b3553-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:CS-allocation-queries:2:authored:migration-457c0892bf74c268-0 -->The downlevel QueryVideoMemoryInfo output consists of `Budget` and `CurrentUsage` byte counts, rather than the larger DXGI result structure.<!-- d3d12-review-inline:end:resources:CS-allocation-queries:2:authored:migration-457c0892bf74c268-0 --></ins>

#### PFND3D12DDI_OFFERRESOURCES

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_OFFERRESOURCES:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

Resource offer request.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_OFFERRESOURCES:0:authored:reference-completion --></ins>



#### PFND3D12DDI_RECLAIMRESOURCES_0001

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_RECLAIMRESOURCES_0001:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

Resource reclaim request and result storage.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_RECLAIMRESOURCES_0001:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CHECKRESOURCEVIRTUALADDRESS

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CHECKRESOURCEVIRTUALADDRESS:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hResource`

Driver resource handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CHECKRESOURCEVIRTUALADDRESS:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CHECKEXISITINGRESOURCEALLOCATIONINFO_0022

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CHECKEXISITINGRESOURCEALLOCATIONINFO_0022:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hResource`

Driver resource handle.

`pAllocationInfo`

[out] Receives the resource allocation requirements.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CHECKEXISITINGRESOURCEALLOCATIONINFO_0022:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CHECKRESOURCEALLOCATIONHANDLE

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CHECKRESOURCEALLOCATIONHANDLE:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hResource`

Driver resource handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CHECKRESOURCEALLOCATIONHANDLE:0:authored:reference-completion --></ins>



#### PFND3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`NodeIndex`

Node whose video memory information is queried.

`MemorySegmentGroup`

Memory segment group whose budget and usage are queried.

`pVideoMemoryInfo`

[out] Receives video memory budget and usage information.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_QUERY_VIDEO_MEMORY_INFO_0054:0:authored:reference-completion --></ins>

#### PFND3D12DDI_ALLOCATE_CB_0022

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_ALLOCATE_CB_0022:0:authored:reference-completion -->`hRTDevice`

[in] Runtime device callback context.

`pArgs`

[in, out] Allocation inputs and returned kernel allocation information.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_ALLOCATE_CB_0022:0:authored:reference-completion --></ins>



#### PFND3D12DDI_DEALLOCATE_CB_0022

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_DEALLOCATE_CB_0022:0:authored:reference-completion -->`hRTDevice`

[in] Runtime device callback context.

`pArgs`

[in] Resource and allocation handles and deallocation flags.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_DEALLOCATE_CB_0022:0:authored:reference-completion --></ins>



#### PFND3D12DDI_OFFERALLOCATIONS_CB

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_OFFERALLOCATIONS_CB:0:authored:reference-completion -->`hRTDevice`

[in] Runtime device callback context.

`pArgs`

[in] Allocation handles and offer priority.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_OFFERALLOCATIONS_CB:0:authored:reference-completion --></ins>



#### PFND3D12DDI_RECLAIMALLOCATIONS2_CB

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_RECLAIMALLOCATIONS2_CB:0:authored:reference-completion -->`hRTDevice`

[in] Runtime device callback context.

`hRTPagingQueue`

[in] Runtime paging queue for the allocation residency work.

`pArgs`

[in, out] Allocation handles and returned discard and paging fence information.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_RECLAIMALLOCATIONS2_CB:0:authored:reference-completion --></ins>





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

typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEPROTECTEDRESOURCESESSIONSIZE_0074 )(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_CREATE_PROTECTED_RESOURCE_SESSION_0074* pArgs
    );

typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEPROTECTEDRESOURCESESSION_0074 )(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_CREATE_PROTECTED_RESOURCE_SESSION_0074* pArgs,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession,
    D3D12DDI_HRTPROTECTEDSESSION_0030 hRtProtectedSession
    );

typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEOPENEDPROTECTEDRESOURCESESSIONSIZE_0030)(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_OPEN_PROTECTED_RESOURCE_SESSION_0030* pArgs
    );

typedef HRESULT ( APIENTRY* PFND3D12DDI_OPENPROTECTEDRESOURCESESSION_0030 )(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_OPEN_PROTECTED_RESOURCE_SESSION_0030* pArgs,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession
    );

typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYPROTECTEDRESOURCESESSION_0030 )(
    D3D12DDI_HDEVICE hDrvDevice,
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession
    );

typedef HRESULT(APIENTRY CALLBACK* PFND3D12DDI_CREATE_PROTECTED_SESSION_CB_0030)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HRTPROTECTEDSESSION_0030 hRTProtectedSession,
    _In_ D3D12DDICB_CREATE_PROTECTED_SESSION_0030* pArgs );
```

<ins><!-- d3d12-review-inline:begin:resources:AB-protected-driver-roles:0:authored:migration-24867d39d81819d8-0 -->The effective resource protection table is
`D3D12DDI_DEVICE_FUNCS_CONTENT_PROTECTION_RESOURCES_0074`. Its size/create
entries use the `_0074` creation arguments; opened-size, open and destruction
retain their `_0030` declarations.
The separate `D3D12DDI_CONTENT_PROTECTION_CALLBACKS_0030` table supplies
`pfnCreateProtectedSessionCB` in the opposite direction.<!-- d3d12-review-inline:end:resources:AB-protected-driver-roles:0:authored:migration-24867d39d81819d8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:AB-protected-driver-roles:1:authored:migration-d0e39b0e10a86bec-0 -->The adapter queries report node-specific session support, type count and type GUIDs. Protected resource support includes `D3D12DDI_PROTECTED_RESOURCES_SESSION_HARDWARE_PROTECTED` and requires the storage/CPU read/flow guarantees for graphics, compute and copy. Video support is reported separately.<!-- d3d12-review-inline:end:resources:AB-protected-driver-roles:1:authored:migration-d0e39b0e10a86bec-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:AB-protected-driver-lifetime:0:authored:migration-8e4ce25935b0586f-0 -->The runtime allocates the private storage reported by the size query. It translates API node conventions into the DDI NodeMask and supplies ProtectionType.<!-- d3d12-review-inline:end:resources:AB-protected-driver-lifetime:0:authored:migration-8e4ce25935b0586f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:AB-protected-driver-lifetime:1:authored:migration-b95f57fcf10eb82b-0 -->During creation, the driver calls `CreateProtectedSessionCB` with the runtime device/session handles and its private bytes to create the graphics kernel session. It must propagate failure. Successful session creation/opening returns `S_OK`.<!-- d3d12-review-inline:end:resources:AB-protected-driver-lifetime:1:authored:migration-b95f57fcf10eb82b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:AB-protected-driver-lifetime:2:authored:migration-da015889de7e8a97-0 -->The driver copies call-borrowed metadata needed afterward. It unwinds failed construction. Successfully constructed objects receive destruction, which releases driver-owned state without freeing runtime-provided private storage.<!-- d3d12-review-inline:end:resources:AB-protected-driver-lifetime:2:authored:migration-da015889de7e8a97-0 --></ins>

<ins><!-- d3d12-review-inline:begin:resources:AB-protected-driver-lifetime:3:authored:migration-154071f08eb67baa-0 -->Opening uses the shared session's kernel-provided private bytes to reconstruct a local driver object for that session.<!-- d3d12-review-inline:end:resources:AB-protected-driver-lifetime:3:authored:migration-154071f08eb67baa-0 --></ins>


#### PFND3D12DDI_CALCPRIVATEPROTECTEDRESOURCESESSIONSIZE_0074

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CALCPRIVATEPROTECTEDRESOURCESESSIONSIZE_0074:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`pArgs`

[in] Protected resource session creation description.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CALCPRIVATEPROTECTEDRESOURCESESSIONSIZE_0074:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CREATEPROTECTEDRESOURCESESSION_0074

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CREATEPROTECTEDRESOURCESESSION_0074:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`pArgs`

[in] Protected resource session creation description.

`hDrvProtectedResourceSession`

Driver protected resource session handle.

`hRtProtectedSession`

Runtime protected resource session handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CREATEPROTECTEDRESOURCESESSION_0074:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CALCPRIVATEOPENEDPROTECTEDRESOURCESESSIONSIZE_0030

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CALCPRIVATEOPENEDPROTECTEDRESOURCESESSIONSIZE_0030:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`pArgs`

[in] Protected resource session opening description.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CALCPRIVATEOPENEDPROTECTEDRESOURCESESSIONSIZE_0030:0:authored:reference-completion --></ins>



#### PFND3D12DDI_OPENPROTECTEDRESOURCESESSION_0030

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_OPENPROTECTEDRESOURCESESSION_0030:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`pArgs`

[in] Protected resource session opening description.

`hDrvProtectedResourceSession`

Driver protected resource session handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_OPENPROTECTEDRESOURCESESSION_0030:0:authored:reference-completion --></ins>



#### PFND3D12DDI_DESTROYPROTECTEDRESOURCESESSION_0030

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_DESTROYPROTECTEDRESOURCESESSION_0030:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`hDrvProtectedResourceSession`

Driver protected resource session handle.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_DESTROYPROTECTEDRESOURCESESSION_0030:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CREATE_PROTECTED_SESSION_CB_0030

##### Parameters

<ins><!-- d3d12-review-inline:begin:resources:ddi-parameters-PFND3D12DDI_CREATE_PROTECTED_SESSION_CB_0030:0:authored:reference-completion -->`hRTDevice`

Runtime device callback context.

`hRTProtectedSession`

Runtime protected resource session handle.

`pArgs`

[in] Protected session creation inputs and returned OS session information.<!-- d3d12-review-inline:end:resources:ddi-parameters-PFND3D12DDI_CREATE_PROTECTED_SESSION_CB_0030:0:authored:reference-completion --></ins>

