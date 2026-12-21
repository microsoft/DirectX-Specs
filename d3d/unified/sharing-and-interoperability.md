# Sharing and interoperability

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-introduction:0:authored:migration-7d9bf282df9a60d1-0 -->Sharing exposes the same resource or heap backing, fence, or protected resource session to more than one device or process. A shared NT handle identifies the shared kernel object; opening it obtains an interface associated with the opening D3D12 device. It does not transfer the exporting device's COM object or GPU virtual address.<!-- d3d12-review-inline:end:sharing-interop:SH-introduction:0:authored:migration-7d9bf282df9a60d1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-introduction:1:authored:migration-cd27ff1dc8bc859d-0 -->Sharing storage does not permit an application to pass one device's resource object or descriptors directly to another device, including an [independent device](devices-and-capabilities.md#independent-devices) that uses the same adapter.<!-- d3d12-review-inline:end:sharing-interop:SH-introduction:1:authored:migration-cd27ff1dc8bc859d-0 --></ins>

<a id="shared-backing"></a>

## Shared backing and resource descriptions

Shared heaps enable two things: sharing data in a heap across one or more processes, and precluding a non-deterministic choice of undefined texture layout for resources placed within the heap.

Both heaps and committed resources can be shared. Sharing a committed resource actually shares the implicit heap along with the committed resource description, such that a compatible resource description can be mapped to the heap from another device.

When thinking of shared resources, two limiting factors impact support:

- <ins><!-- d3d12-review-inline:begin:sharing-interop:SH-page-tables:1:modified:source-0ff46c71dcb958db-0-0 -->D3D12 sharing does not share<!-- d3d12-review-inline:end:sharing-interop:SH-page-tables:1:modified:source-0ff46c71dcb958db-0-0 --></ins> page tables between multiple processes.
- The runtime and driver private data must be known at kernel resource creation time.

<ins><!-- d3d12-review-inline:begin:sharing-and-interoperability:protection-fixes:0:authored:versioning -->Processes sharing resources, synchronization objects or protected resource sessions can use different runtime versions. The runtime must version the private data it exchanges between processes, maintain backward compatibility with all supported runtime releases and check for incompatible data.<!-- d3d12-review-inline:end:sharing-and-interoperability:protection-fixes:0:authored:versioning --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-local-identity:0:authored:migration-bce131f2062500fb-0 -->The shared backing can have different GPU virtual address mappings on different devices and in different processes. An application must use the opening device's resource object and that object's GPU virtual address, where the resource has one. It must not exchange GPU virtual addresses as a substitute for sharing the backing.<!-- d3d12-review-inline:end:sharing-interop:SH-local-identity:0:authored:migration-bce131f2062500fb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:placed -->A raw shared heap carries storage, not an application's placed resource arrangement. When sharing placed resources, each participating device creates its own placed resources on the opened heap. The application must communicate heap offsets and compatible resource descriptions separately. See [legacy aliasing](synchronization.md#legacy-aliasing), [enhanced aliasing](synchronization.md#enhanced-aliasing), and [shared tiles and compatible data inheritance](resources.md#tiled-data-compatibility).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:placed --></ins>

<a id="shared-objects"></a>

| Object | Creation requirement | What is shared or opened |
|---|---|---|
| [`ID3D12Heap`](resources.md#heap-description) | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:creation-0 -->`D3D12_HEAP_FLAG_SHARED`<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:creation-0 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:object-0 -->Heap backing.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:object-0 --></ins> |
| Committed [`ID3D12Resource`](resources.md#resource-storage) | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:creation-1 -->Its implicit heap has `D3D12_HEAP_FLAG_SHARED`<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:creation-1 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:object-1 -->Implicit heap and committed resource description. Open as a resource, not as a raw heap.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:object-1 --></ins> |
| [`ID3D12Fence`](execution.md#fence-operations) | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:creation-2 -->`D3D12_FENCE_FLAG_SHARED`<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:creation-2 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:object-2 -->The fence, with its existing value and creation properties.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:object-2 --></ins> |
| [`ID3D12ProtectedResourceSession`](../ProtectedResources.md#interface-id3d12protectedresourcesession) | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:session-shared -->Protected resource sessions are always shared; heap and fence `SHARED` flags do not apply to the session.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:session-shared --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:object-3 -->The protected resource session on a compatible device, not an ordinary shared fence export of its status timeline.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:object-3 --></ins> |

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-object-kinds:2:authored:migration-f01ca919b91546a2-0 -->An application must not export a placed or reserved resource object with `CreateSharedHandle`. A placed resource uses its explicitly created heap's sharing path. Separate devices or processes can create their own reserved resources and map them to a shared heap, subject to [tiled resource compatibility](resources.md#tiled-data-compatibility). This does not share the reserved resource's mappings or allow cross-adapter reserved resource sharing.<!-- d3d12-review-inline:end:sharing-interop:SH-object-kinds:2:authored:migration-f01ca919b91546a2-0 --></ins>

<a id="adapter-domains"></a>

## Same adapter, linked nodes, and different adapters

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:count -->Same-adapter sharing between devices is distinct from visibility between linked nodes of a device and from sharing between separate adapters. [GetNodeCount](devices-and-capabilities.md#id3d12device-getnodecount) reports the number of nodes in the adapter. The heap's [creation and visible node masks](resources.md#heap-properties) determine node placement and visibility.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:count --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:node-queries -->For a heap, [ID3D12Heap::GetDesc](resources.md#heap-get-desc) supplies the node masks in `D3D12_HEAP_DESC::Properties`. For a committed or placed resource, [ID3D12Resource::GetHeapProperties](resources.md#resource-get-heap-properties) supplies them in `D3D12_HEAP_PROPERTIES`. These masks are also available for [opened objects](#id3d12device-opensharedhandle).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:node-queries --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-domain-distinction:1:authored:migration-319dfa90b56e1393-0 -->`D3D12_CROSS_NODE_SHARING_TIER` describes sharing across linked nodes of an adapter. Its values are reported by [D3D12_FEATURE_DATA_D3D12_OPTIONS::CrossNodeSharingTier](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) and [D3D12_FEATURE_DATA_CROSS_NODE::SharingTier](devices-and-capabilities.md#d3d12_feature_data_cross_node). It is not a tier for arbitrary unlinked adapters. [D3D12_FEATURE_DATA_CROSS_NODE::AtomicShaderInstructions](devices-and-capabilities.md#d3d12_feature_data_cross_node) and [D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS](resources.md#heap-flags) define the additional linked node atomic capability and heap requirements.<!-- d3d12-review-inline:end:sharing-interop:SH-domain-distinction:1:authored:migration-319dfa90b56e1393-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-domain-distinction:2:authored:migration-653a99df43d57a82-0 -->Cross-adapter sharing instead uses the [cross-adapter heap and resource flags](#cross-adapter-heaps), compatible layouts, and shared cross-adapter fences. The [cross-API compatibility tier](#cross-api-compatibility) is a third, independent capability: it governs resource formats shared between Direct3D API versions, not linked node visibility or unlinked-adapter support.<!-- d3d12-review-inline:end:sharing-interop:SH-domain-distinction:2:authored:migration-653a99df43d57a82-0 --></ins>

<a id="cross-node-sharing-tier"></a>

### D3D12_CROSS_NODE_SHARING_TIER

```cpp
typedef enum D3D12_CROSS_NODE_SHARING_TIER {
  D3D12_CROSS_NODE_SHARING_TIER_NOT_SUPPORTED = 0,
  D3D12_CROSS_NODE_SHARING_TIER_1_EMULATED = 1,
  D3D12_CROSS_NODE_SHARING_TIER_1 = 2,
  D3D12_CROSS_NODE_SHARING_TIER_2 = 3,
  D3D12_CROSS_NODE_SHARING_TIER_3 = 4
} D3D12_CROSS_NODE_SHARING_TIER;
```

| Tier | Linked node support |
|---|---|
| `D3D12_CROSS_NODE_SHARING_TIER_NOT_SUPPORTED` | If an adapter has only 1 node, then cross-node sharing doesn't apply, so the **CrossNodeSharingTier** member of the [D3D12_FEATURE_DATA_D3D12_OPTIONS](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) structure is set to `D3D12_CROSS_NODE_SHARING_TIER_NOT_SUPPORTED`. |
| `D3D12_CROSS_NODE_SHARING_TIER_1` | Tier 1. Devices that set the **CrossNodeSharingTier** member of the [D3D12_FEATURE_DATA_D3D12_OPTIONS](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) structure to `D3D12_CROSS_NODE_SHARING_TIER_1` only support the following cross-node copy operations:<br>- [ID3D12GraphicsCommandList::CopyBufferRegion](resource-operations.md#copybufferregion)<br>- [ID3D12GraphicsCommandList::CopyTextureRegion](resource-operations.md#copytextureregion)<br>- [ID3D12GraphicsCommandList::CopyResource](resource-operations.md#copyresource)<br><br>Additionally, the cross-node resource must be the destination of the copy operation. |
| `D3D12_CROSS_NODE_SHARING_TIER_1_EMULATED` | Tier 1 Emulated. Devices that set the **CrossNodeSharingTier** member of the [D3D12_FEATURE_DATA_D3D12_OPTIONS](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) structure to `D3D12_CROSS_NODE_SHARING_TIER_1_EMULATED` have Tier 1 support. However, drivers stage these copy operations through a driver-internal system memory allocation. This will cause these copy operations to consume time on the destination GPU as well as the source. |
| `D3D12_CROSS_NODE_SHARING_TIER_2` | Tier 2. Devices that set the **CrossNodeSharingTier** member of the [D3D12_FEATURE_DATA_D3D12_OPTIONS](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) structure to `D3D12_CROSS_NODE_SHARING_TIER_2` support all operations across nodes, except for the following:<br>- Render target views.<br>- Depth stencil views.<br>- UAV atomic operations. Similar to CPU/GPU interop, shaders may perform UAV atomic operations; however, no atomicity across <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:atomicity -->linked nodes<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:atomicity --></ins> is guaranteed. |
| `D3D12_CROSS_NODE_SHARING_TIER_3` | Indicates support for [**`D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS`**](resources.md#heap-flags) on heaps that are visible to multiple nodes. |

<a id="shared-heaps"></a>

## Sharing heaps across processes

Shared heaps are specified with the `D3D12_HEAP_FLAG_SHARED` member of the [**`D3D12_HEAP_FLAGS`**](resources.md#heap-flags) enum.

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-process-cpu:0:modified:migration-30747ffb6823553f-0 -->Creating shared heaps with `D3D12_HEAP_FLAG_SHARED` is not supported on CPU-accessible heaps:<!-- d3d12-review-inline:end:sharing-interop:SH-process-cpu:0:modified:migration-30747ffb6823553f-0 --></ins> <ins><!-- d3d12-review-inline:begin:sharing-interop:SH-process-cpu:0:modified:migration-296442405167b46b-1 -->`D3D12_HEAP_TYPE_UPLOAD`<!-- d3d12-review-inline:end:sharing-interop:SH-process-cpu:0:modified:migration-296442405167b46b-1 --></ins>, <ins><!-- d3d12-review-inline:begin:sharing-interop:SH-process-cpu:0:modified:migration-6f0e9453db242804-2 -->`D3D12_HEAP_TYPE_READBACK`<!-- d3d12-review-inline:end:sharing-interop:SH-process-cpu:0:modified:migration-6f0e9453db242804-2 --></ins>, and <ins><!-- d3d12-review-inline:begin:sharing-interop:SH-process-cpu:0:modified:migration-947f684205e5fc61-3 -->`D3D12_HEAP_TYPE_CUSTOM`<!-- d3d12-review-inline:end:sharing-interop:SH-process-cpu:0:modified:migration-947f684205e5fc61-3 --></ins> without <ins><!-- d3d12-review-inline:begin:sharing-interop:SH-process-cpu:0:modified:migration-0ffed037f09ac83a-4 -->`D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE`<!-- d3d12-review-inline:end:sharing-interop:SH-process-cpu:0:modified:migration-0ffed037f09ac83a-4 --></ins>.

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-gpu-upload-forward:0:authored:migration-38c0df37d3b56e66-0 -->The CPU-accessible [GPU upload heap](resources.md#gpu-upload) likewise does not support creation with shared heap flags.<!-- d3d12-review-inline:end:sharing-interop:SH-gpu-upload-forward:0:authored:migration-38c0df37d3b56e66-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-shared-creation-scope:0:authored:migration-909d82eafc4b4cae-0 -->These CPU access restrictions apply when creating heaps with shared flags. They are not a blanket prohibition on opening [compatible existing or imported CPU-accessible backing](resources.md#existing-memory-heaps).<!-- d3d12-review-inline:end:sharing-interop:SH-shared-creation-scope:0:authored:migration-909d82eafc4b4cae-0 --></ins>

Precluding a non-deterministic choice of undefined texture layout can significantly impair deferred rendering scenarios on some GPUs, so it is not the default behavior for placed and committed resources. Deferred rendering is impaired on some GPU architectures because deterministic texture layouts decrease the effective memory bandwidth achieved when rendering simultaneously to multiple render target textures of the same format and size. GPU architectures are evolving away from leveraging non-deterministic texture layouts in order to support standardized swizzle patterns and standardized layouts efficiently for deferred rendering.

Shared heaps come with other minor costs as well:

- Shared heap data can't be recycled as flexibly as in-process heaps due to information disclosure concerns, so physical memory is zero'ed more often.
- There is a minor additional CPU overhead and increased system memory usage during creation and destruction of shared heaps.

<a id="cross-adapter-heaps"></a>

## Sharing heaps across adapters

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-cross-flag:0:modified:migration-02f1398a1a3ec3ac-0 -->Sharing heaps across adapters is specified<!-- d3d12-review-inline:end:sharing-interop:SH-cross-flag:0:modified:migration-02f1398a1a3ec3ac-0 --></ins> with the `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER` member of the <ins><!-- d3d12-review-inline:begin:sharing-interop:SH-cross-flag:0 -->[**`D3D12_HEAP_FLAGS`**](resources.md#heap-flags)<!-- d3d12-review-inline:end:sharing-interop:SH-cross-flag:0 --></ins> enum.

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:gpu-copy -->Cross-adapter shared heaps enable multiple adapters to share data without the CPU marshaling the data between them. While adapter capabilities determine how efficiently adapters can pass data between them, merely enabling GPU copies increases the effective bandwidth achieved.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:gpu-copy --></ins>

Cross-adapter sharing works with heaps created by calling [**ID3D12Device::CreateHeap**](resources.md#create-heap). Your application can then create resources via [**CreatePlacedResource**](resources.md#create-placed-resource). It is also allowed by resources/heaps created by <ins><!-- d3d12-review-inline:begin:sharing-and-interoperability:architecture:0:modified:committed-links -->[**CreateCommittedResource**](resources.md#create-committed-resource) but only for [row-major `D3D12_RESOURCE_DIMENSION_TEXTURE2D` resources](resources.md#shared-cross-adapter-creation)<!-- d3d12-review-inline:end:sharing-and-interoperability:architecture:0:modified:committed-links --></ins> (refer to [**`D3D12_RESOURCE_DIMENSION`**](resources.md#resource-dimensions)). Cross-adapter sharing does not work with [**CreateReservedResource**](resources.md#create-reserved-resource).

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:adapter-storage -->Cross-adapter shared resources are only supported in system memory. There is no mechanism to share cross-adapter resources across Direct3D API versions.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:adapter-storage --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:pool -->Applications should use cross-adapter heaps only when needed. Cross-adapter heaps are located in `D3D12_MEMORY_POOL_L0`, which is not always what [GetCustomHeapProperties](resources.md#get-custom-heap-properties) suggests. That memory pool is inefficient for discrete or NUMA adapter architectures. The most efficient texture layouts are not always available.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:pool --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:creation -->When creating a cross-adapter heap, including the implicit heap of a committed resource, the following restrictions apply. For imported backing, see [existing memory heaps](resources.md#existing-memory-heaps).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:creation --></ins>

- The heap flags related to heap tiers must be `D3D12_HEAP_FLAG_ALLOW_ALL_BUFFERS_AND_TEXTURES`.
- `D3D12_HEAP_FLAG_SHARED` must also be set.
- Either `D3D12_HEAP_TYPE_DEFAULT` must be set or `D3D12_HEAP_TYPE_CUSTOM` with `D3D12_MEMORY_POOL_L0` and `D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE` must be set.
- A protected session can't be passed into the creation of the heap when `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER` is specified.

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:pair -->`D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER` is required if and only if the heap has `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`. The resource flag also enables the simultaneous access behavior defined in [resource flags](resources.md#resource-flags) and [simultaneous access](synchronization.md#simultaneous-access).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:pair --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:layouts -->Cross-adapter placed resources can use `D3D12_TEXTURE_LAYOUT_ROW_MAJOR` or `D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`. Cross-adapter textures in these layouts require one mip level and do not use YUV or planar formats. See [texture layout restrictions](resources.md#texture-layout). The standard swizzle exception for cross-adapter shared heaps does not make a copy-only layout usable as a render target, depth-stencil, or UAV layout.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:layouts --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-cross-layouts:2:authored:migration-f3ef303cc9528ca5-0 -->[CrossAdapterRowMajorTextureSupported](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) distinguishes shader resource, unordered access, and render target views of cross-adapter textures with `D3D12_TEXTURE_LAYOUT_ROW_MAJOR` from copy-only support. An application must not infer those view capabilities from successful creation or from `CrossNodeSharingTier`.<!-- d3d12-review-inline:end:sharing-interop:SH-cross-layouts:2:authored:migration-f3ef303cc9528ca5-0 --></ins>

<a id="cross-adapter-guid-layouts"></a>

<ins><!-- d3d12-review-inline:begin:sharing-and-interoperability:layout621:2:authored:guid-placed -->Cross-adapter sharing with [`D3D12_TEXTURE_LAYOUT_GUID`](resources.md#texture-layout-guid) requires placed resources. Both adapters must support the chosen GUID and agree on its storage layout. Use [CreatePlacedResource3](resources.md#create-placed-resource3) on each adapter. The texture must have one mip level. Supported YUV and planar formats are allowed. [CreateCommittedResource4](resources.md#create-committed-resource4) returns `E_INVALIDARG` for a GUID layout with `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`.<!-- d3d12-review-inline:end:sharing-and-interoperability:layout621:2:authored:guid-placed --></ins>

<a id="nt-handles"></a>

## NT handles, names, security, and lifetime

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:nt-routes -->An NT handle and a COM interface reference are separate references. [CreateSharedHandle](#id3d12device-createsharedhandle) exports an existing shared object. [OpenSharedHandleByName](#id3d12device-opensharedhandlebyname) obtains another NT handle. [OpenSharedHandle](#id3d12device-opensharedhandle) obtains an interface on the opening device. Neither export nor open copies resource contents.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:nt-routes --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-handle-lifetime:1:authored:migration-8771784445e82893-0 -->The application owns each successfully returned NT handle and must close it with [CloseHandle](https://learn.microsoft.com/en-us/windows/win32/api/handleapi/nf-handleapi-closehandle) when it no longer needs that handle. The application must release each returned COM interface reference separately. Closing a handle does not release an independently opened interface, and releasing an interface does not close an exported NT handle. A live shared handle can retain shared backing after the exporting interface is released. Backing lifetime, device-local object lifetime, and completion of GPU uses are separate. As [execution lifetime](execution.md#lifetime) requires, the application must keep referenced objects and storage valid until GPU use completes.<!-- d3d12-review-inline:end:sharing-interop:SH-handle-lifetime:1:authored:migration-8771784445e82893-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-handle-lifetime:2:authored:migration-79ec19cf6b435b1a-0 -->An NT handle value is process-local. To give another process a handle, an application must use an applicable Windows transfer mechanism, such as [DuplicateHandle](https://learn.microsoft.com/en-us/windows/win32/api/handleapi/nf-handleapi-duplicatehandle), permitted handle inheritance, or reopening the object's name with the required access. Copying the numeric value to another process is not duplication. A duplicated or inherited handle refers to the same shared object, not a snapshot of its data.<!-- d3d12-review-inline:end:sharing-interop:SH-handle-lifetime:2:authored:migration-79ec19cf6b435b1a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-handle-lifetime:3:authored:migration-33b6da33ee2f6e4e-0 -->`SECURITY_ATTRIBUTES` separates the object's security descriptor from the returned handle's inheritance attribute. Handle inheritance also depends on the child process creation rules. The [Windows handle and security contracts](https://learn.microsoft.com/en-us/windows/win32/api/wtypesbase/ns-wtypesbase-security_attributes) define duplication, inheritance, and access checks.<!-- d3d12-review-inline:end:sharing-interop:SH-handle-lifetime:3:authored:migration-33b6da33ee2f6e4e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-names:0:authored:migration-3f26d78bdd089034-0 -->A name denotes an object in a Windows object namespace. The name and security descriptor must remain valid for the duration of the API call. The returned handle does not borrow the caller's string or security descriptor storage. Use of a name can conflict with a name already created by another participant. A name alone does not authenticate its creator.<!-- d3d12-review-inline:end:sharing-interop:SH-names:0:authored:migration-3f26d78bdd089034-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:namespace -->`Global\` and `Local\` select the global and session namespaces respectively, with case-sensitive prefixes. An unprefixed name uses the applicable Windows default namespace. The [kernel object namespace contract](https://learn.microsoft.com/en-us/windows/win32/termserv/kernel-object-namespaces) defines session and global namespace behavior.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:namespace --></ins>

<a id="id3d12device-createsharedhandle"></a>

## ID3D12Device::CreateSharedHandle

### Declaration

```cpp
HRESULT CreateSharedHandle(
    ID3D12DeviceChild* pObject,
    const SECURITY_ATTRIBUTES* pAttributes,
    DWORD Access,
    LPCWSTR Name,
    HANDLE* pHandle);
```

### Behavior

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:export -->Creates an NT handle for an existing [shared object](#shared-objects).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:export --></ins>

### Parameters

[`pObject`](devices-and-capabilities.md#common-object-interfaces)

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:object -->A valid object that meets the [sharing requirements for its kind](#shared-objects).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:object --></ins>

[`pAttributes`](https://learn.microsoft.com/en-us/windows/win32/api/wtypesbase/ns-wtypesbase-security_attributes)

[in, optional] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:attributes -->Pointer to a structure with an optional security descriptor and a Boolean specifying whether child processes can inherit the handle. If `pAttributes` is null, the handle is not inheritable and the object receives a default security descriptor.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:attributes --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:security -->The optional `lpSecurityDescriptor` member of the structure specifies a [SECURITY_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-security_descriptor) for the object. If this member is null, the runtime assigns a default security descriptor. The ACLs in the default security descriptor come from the primary or impersonation token of the creator. For more info, see [Synchronization Object Security and Access Rights](https://learn.microsoft.com/en-us/windows/desktop/Sync/synchronization-object-security-and-access-rights).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:security --></ins>

`Access`

[in] Currently the only value this parameter accepts is `GENERIC_ALL`.

`Name`

[in, optional] A **NULL**-terminated **UNICODE** string that contains the name to associate with the <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHandle-parameters:14:modified:migration-ef7551c97616bc7d-0 -->shared object<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHandle-parameters:14:modified:migration-ef7551c97616bc7d-0 --></ins>. The name is limited to <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHandle-parameters:14:modified:migration-6d31d88e74f8dc4c-1 -->`MAX_PATH`<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHandle-parameters:14:modified:migration-6d31d88e74f8dc4c-1 --></ins> characters. Name comparison is case-sensitive. <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:unnamed -->A null `Name` requests an unnamed handle.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:unnamed --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:prefix -->See [namespace selection](#nt-handles). The remainder of the name after any prefix can contain any character except a backslash (`\`).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:prefix --></ins>

The object can be created in a private namespace. For more information, see [Object Namespaces](https://learn.microsoft.com/en-us/windows/desktop/Sync/object-namespaces).

`pHandle`

[out] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:handle -->Required pointer to writable storage that receives the NT handle.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:handle --></ins>

### Return values

Returns `S_OK` if successful; otherwise, returns one of the following values:

- <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHandle-returns:2:occurrence:d9bd3ccb1d33-0 -->`E_INVALIDARG` for null required object/output pointers, unsupported object kinds, missing shared creation flags, or an unsupported access value. Other invalid calls can fail with [DXGI_ERROR_INVALID_CALL](devices-and-capabilities.md#api-result-codes).<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHandle-returns:2:occurrence:d9bd3ccb1d33-0 --></ins>
- [DXGI_ERROR_NAME_ALREADY_EXISTS](devices-and-capabilities.md#api-result-codes) if the supplied name of the resource to share is already associated with another resource.
- <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHandle-returns:2:occurrence:cc97a7b42d48-1 -->`E_ACCESSDENIED` if the object is being created in a protected namespace.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHandle-returns:2:occurrence:cc97a7b42d48-1 --></ins>
- <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHandle-returns:2:occurrence:a069968a70b6-2 -->`E_OUTOFMEMORY` if sufficient memory is not available to create the handle.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHandle-returns:2:occurrence:a069968a70b6-2 --></ins>
- Possibly other error codes that are described in the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes) topic.

<a id="id3d12device-opensharedhandlebyname"></a>

## ID3D12Device::OpenSharedHandleByName

### Declaration

```cpp
HRESULT OpenSharedHandleByName(
    LPCWSTR Name,
    DWORD Access,
    HANDLE* pNTHandle);
```

### Behavior

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:lookup -->The method opens an existing shared object by name and writes a non-inheritable NT handle to `*pNTHandle`. Windows duplication can create an inheritable handle when permitted. [OpenSharedHandle](#id3d12device-opensharedhandle) obtains the corresponding interface.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:lookup --></ins>

### Parameters

`Name`

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:name -->The null-terminated Unicode name of an existing shared object, using the [case-sensitive naming rules of CreateSharedHandle](#id3d12device-createsharedhandle).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:name --></ins>

`Access`

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:access -->Must be `GENERIC_ALL`. The caller must have the required access.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:access --></ins>

`pNTHandle`

[out] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:named-output -->Required pointer to writable `HANDLE` storage. A null pointer is not a validation-only request.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:named-output --></ins>

### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:lookup-result -->A successful call returns `S_OK`. A missing name, access denial, or invalid access request fails rather than creating a new object. On failure the Windows implementation sets `*pNTHandle` to null.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:lookup-result --></ins>

<a id="id3d12device-opensharedhandle"></a>

## ID3D12Device::OpenSharedHandle

### Declaration

```cpp
HRESULT OpenSharedHandle(
    HANDLE NTHandle,
    REFIID riid,
    void** ppvObj);
```

### Behavior

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:open -->The runtime opens the shared object on this device and writes the requested interface pointer to `*ppvObj` unless the caller requests validation only.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:open --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-OpenSharedHandle-context:3:authored:migration-e3002d586736b81e-0 -->For linked node resources and heaps, node masks are inherited from the shared objects, with the runtime translating driver node remappings as needed.<!-- d3d12-review-inline:end:sharing-interop:API-OpenSharedHandle-context:3:authored:migration-e3002d586736b81e-0 --></ins>

### Parameters

`NTHandle`

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:nt-input -->A compatible [NT handle](#nt-handles) valid in the caller’s process. This can include a resource or fence handle exported by a compatible D3D11 sharing path. The caller retains ownership of the handle.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:nt-input --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:iid -->The IID of the [interface](#shared-objects) supported by the object represented by `NTHandle`.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:iid --></ins>

`ppvObj`

[out, optional] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:output -->Pointer to writable storage for the requested interface pointer, or null for validation only.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:output --></ins>

### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-OpenSharedHandle-result-context:0:authored:migration-3ff05d19f1ad9473-0 -->The method returns `E_NOINTERFACE` if the shared object is valid but does not support `riid`. Other failures include an invalid or inaccessible shared handle and an incompatible opening device or description. Failure need not clear `*ppvObj` on every path.<!-- d3d12-review-inline:end:sharing-interop:API-OpenSharedHandle-result-context:0:authored:migration-3ff05d19f1ad9473-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:validation -->For a null `ppvObj`, the runtime must validate the applicable handle, object kind, requested `riid`, opening-device compatibility, and other opening conditions for every supported shared object kind. Successful validation must return `S_FALSE` without returning a COM interface reference to the application. Failed validation returns the appropriate failure code.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:validation --></ins>

<a id="sharing-synchronization"></a>

## Synchronization is separate from sharing

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-sync:0:authored:migration-be8783564adae694-0 -->Exporting, opening, duplicating, naming, or closing a shared handle does not signal or wait for a fence, submit work, transfer resource ownership, perform a resource barrier, or acquire or release a keyed mutex.<!-- d3d12-review-inline:end:sharing-interop:SH-sync:0:authored:migration-be8783564adae694-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:ordering -->Applications must coordinate conflicting accesses with fences and barriers. See [queue submission](execution.md#submission), [queue signal](execution.md#queue-signal), [queue wait](execution.md#queue-waits), [fence observation](execution.md#fence-observation-requirements), and [queue, layout, and access compatibility](synchronization.md#queue-compatibility). See [enhanced barriers](synchronization.md#enhanced-barriers), [legacy barriers](synchronization.md#legacy-barriers), and [aliasing](synchronization.md#enhanced-aliasing). A fence value orders only the work established by its signal and wait. Sharing a fence does not automatically associate it with a particular resource.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:ordering --></ins>

For cross-adapter sharing, all of the usual cross-queue resource sharing rules still apply. Your application must issue the appropriate barriers to ensure proper synchronization and coherence between the two adapters. Your application should use cross-adapter fences to coordinate the scheduling of command lists submitted to multiple adapters.

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-sync:3:authored:migration-8c9a5ab6d704177f-0 -->When the application uses a fence to synchronize work across adapters, the fence must be created for cross-adapter sharing under the [full fence creation flag requirements](execution.md#fence-observation-requirements). Before a consumer uses shared bytes, the producer's writes must be made available using the applicable barrier and queue ordering rules. After consumption, a separate return signal can make reuse safe.<!-- d3d12-review-inline:end:sharing-interop:SH-sync:3:authored:migration-8c9a5ab6d704177f-0 --></ins>

<a id="cross-api-compatibility"></a>
<a id="sharing-between-d3d-api-versions"></a>

## Sharing between Direct3D API versions

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:storage-only -->Of the resources and heaps that D3D12 can share, only committed resources and certain heaps can be shared with earlier runtimes. D3D11 can open a shared D3D12 resource only if it supports sharing with a [D3D11 resource description](#d3d11-description-baseline) that converts to the shared D3D12 description.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:storage-only --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:tile-pool -->D3D11 can open default shared heaps and their custom heap equivalents as shared tile pools. This requires `L1` heaps on discrete adapters or `L0` heaps on UMA adapters, in both cases without CPU access. Heaps that do not match these D3D11-compatible default heap properties can only be opened by D3D12.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:tile-pool --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:tier-query -->The [D3D12_FEATURE_DATA_D3D12_OPTIONS4](devices-and-capabilities.md#d3d12_feature_data_d3d12_options4) payload reports the cross-API sharing tier as a `D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER` value. Each tier includes the formats of the lower tiers. The separate [D3D12_FEATURE_DATA_DISPLAYABLE](devices-and-capabilities.md#d3d12_feature_data_displayable) query uses the same enum for a different capability.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:tier-query --></ins>

The resource data formats mentioned are members of the [DXGI_FORMAT enumeration](formats.md#dxgi-format).

```cpp
typedef enum D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER {
  D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_0 = 0,
  D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_1,
  D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_2
} D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER;
```

<a id="sharing-formats"></a>

<!-- d3d12-review-context:begin:sharing-interop:SH-tier-dispute:0:authored:migration-7cf3a9f55bab63eb-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**

> **Draft qualification — format tier reconciliation:** The following table remains qualified pending feature owner clarification. It preserves the owning D3D12 public reference, with its nonexistent format identifier corrected. Its tier-1 format family coverage and tier-2 addition require reconciliation: the owning D3D11 tier-3 reference identifies `DXGI_FORMAT_R11G11B10_FLOAT`, whereas this D3D12 table names `NV12`. The table is not a verified exhaustive acceptance matrix. Resource shape, format support, and the consuming API's creation restrictions remain required.

<!-- d3d12-review-context:end:sharing-interop:SH-tier-dispute:0:authored:migration-7cf3a9f55bab63eb-0 -->

| Tier | Related D3D11 tier | Formats added at this tier |
|---|---|---|
| `D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_0` | [D3D11_SHARED_RESOURCE_TIER::D3D11_SHARED_RESOURCE_TIER_1](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_shared_resource_tier) | • `DXGI_FORMAT_R8G8B8A8_UNORM`<br>• `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`<br>• `DXGI_FORMAT_B8G8R8A8_UNORM`<br>• `DXGI_FORMAT_B8G8R8A8_UNORM_SRGB`<br>• `DXGI_FORMAT_B8G8R8X8_UNORM`<br>• `DXGI_FORMAT_B8G8R8X8_UNORM_SRGB`<br>• `DXGI_FORMAT_R10G10B10A2_UNORM`<br>• `DXGI_FORMAT_R16G16B16A16_FLOAT` |
| `D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_1` | [D3D11_SHARED_RESOURCE_TIER::D3D11_SHARED_RESOURCE_TIER_2](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_shared_resource_tier) | • `DXGI_FORMAT_R16G16B16A16_TYPELESS`<br>• `DXGI_FORMAT_R10G10B10A2_TYPELESS`<br>• `DXGI_FORMAT_R8G8B8A8_TYPELESS`<br>• <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:format -->`DXGI_FORMAT_B8G8R8X8_TYPELESS`<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:format --></ins><br>• `DXGI_FORMAT_R16G16_TYPELESS`<br>• `DXGI_FORMAT_R8G8_TYPELESS`<br>• `DXGI_FORMAT_R32_TYPELESS`<br>• `DXGI_FORMAT_R16_TYPELESS`<br>• `DXGI_FORMAT_R8_TYPELESS`<br>This level of support is built into WDDM 2.4. Also see [Extended support for shared Texture2D resources](https://learn.microsoft.com/en-us/windows/win32/direct3d11/direct3d-11-1-features#extended-support-for-shared-texture2d-resources). |
| `D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_2` | [D3D11_SHARED_RESOURCE_TIER::D3D11_SHARED_RESOURCE_TIER_3](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_shared_resource_tier) | • `DXGI_FORMAT_NV12` (also see [Extended NV12 texture support](https://learn.microsoft.com/en-us/windows/win32/direct3d11/direct3d-11-4-features#extended-nv12-texture-support)) |

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-cross-api-tier-qualification:0:authored:migration-97688c89704dd07a-0 -->The table's D3D11 tiers are related capability reports, not numeric aliases for the D3D12 tier values. In particular, the D3D11 tier's own definition has additional NT handle format qualifications.<!-- d3d12-review-inline:end:sharing-interop:SH-cross-api-tier-qualification:0:authored:migration-97688c89704dd07a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-cross-api-tier-qualification:1:authored:migration-59e69e4041554045-0 -->For NT handle interoperation, D3D11 opens a shared resource through [ID3D11Device1::OpenSharedResource1](https://learn.microsoft.com/en-us/windows/win32/api/d3d11_1/nf-d3d11_1-id3d11device1-opensharedresource1) and a shared fence through [ID3D11Device5::OpenSharedFence](https://learn.microsoft.com/en-us/windows/win32/api/d3d11_4/nf-d3d11_4-id3d11device5-opensharedfence).<!-- d3d12-review-inline:end:sharing-interop:SH-cross-api-tier-qualification:1:authored:migration-59e69e4041554045-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-and-interoperability:protection-fixes:1:authored:mapping -->For formats that support cross-API sharing, a heap or resource created with the [standard hardware protection type](resources.md#protected-resource-sessions) in D3D12 maps to `D3D11_RESOURCE_MISC_HW_PROTECTED` in D3D11. Conversely, a D3D11 resource shared with this flag uses the standard hardware-protected session in D3D12. Starting with WDDM 2.4, hardware protection is required in both APIs even when no DRM system has been initialized.<!-- d3d12-review-inline:end:sharing-and-interoperability:protection-fixes:1:authored:mapping --></ins>

<a id="d3d11-description-baseline"></a>

### D3D11 description baseline

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-d3d11-description-guarantee:0:modified:migration-35f32135cc479440-0 -->D3D11.1 guarantees<!-- d3d12-review-inline:end:sharing-interop:SH-d3d11-description-guarantee:0:modified:migration-35f32135cc479440-0 --></ins> <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:guarantee -->sharing for<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:guarantee --></ins> <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:baseline-shape -->single-sample `Texture2D` resources in the eight formats listed for [tier 0](#sharing-formats)<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:baseline-shape --></ins><ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:creation-conditions -->. For this guarantee, the resources must be created with one mip level, an array size of 1, bind flags of<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:creation-conditions --></ins> <ins><!-- d3d12-review-inline:begin:sharing-interop:SH-d3d11-description-guarantee:0:occurrence:a0ea7c17d498-0 -->[**`D3D11_BIND_SHADER_RESOURCE`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_bind_flag)<!-- d3d12-review-inline:end:sharing-interop:SH-d3d11-description-guarantee:0:occurrence:a0ea7c17d498-0 --></ins> and <ins><!-- d3d12-review-inline:begin:sharing-interop:SH-d3d11-description-guarantee:0:occurrence:73ee736ad853-1 -->[**`D3D11_BIND_RENDER_TARGET`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_bind_flag)<!-- d3d12-review-inline:end:sharing-interop:SH-d3d11-description-guarantee:0:occurrence:73ee736ad853-1 --></ins> combined, usage default (<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-d3d11-description-guarantee:0:occurrence:3b766f99d214-2 -->[**`D3D11_USAGE_DEFAULT`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_usage)<!-- d3d12-review-inline:end:sharing-interop:SH-d3d11-description-guarantee:0:occurrence:3b766f99d214-2 --></ins>), and only these <ins><!-- d3d12-review-inline:begin:sharing-interop:SH-d3d11-description-guarantee:0:occurrence:04fc8833a95a-3 -->[**`D3D11_RESOURCE_MISC_FLAG`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag)<!-- d3d12-review-inline:end:sharing-interop:SH-d3d11-description-guarantee:0:occurrence:04fc8833a95a-3 --></ins> values:

- [**`D3D11_RESOURCE_MISC_SHARED`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag)
- [**`D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag)
- [**`D3D11_RESOURCE_MISC_SHARED_NTHANDLE`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag)
- [**`D3D11_RESOURCE_MISC_GDI_COMPATIBLE`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag)

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:baseline-mode -->For this guarantee, specify `D3D11_RESOURCE_MISC_SHARED`, `D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX`, or `D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX` together with `D3D11_RESOURCE_MISC_SHARED_NTHANDLE`. `D3D11_RESOURCE_MISC_GDI_COMPATIBLE` is not a sharing mode.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:baseline-mode --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-d3d11-guarantee-scope:0:authored:migration-31faa32041d66451-0 -->This is a baseline guaranteed sharing shape, not an exhaustive list of legal descriptions for every sharing tier. The applicable extended sharing capabilities and consuming API's creation rules can permit additional shapes. The guarantee does not override the [qualified cross-API tier table](#cross-api-compatibility).<!-- d3d12-review-inline:end:sharing-interop:SH-d3d11-guarantee-scope:0:authored:migration-31faa32041d66451-0 --></ins>

<a id="compatibility-creation"></a>

## Compatibility creation and stored properties

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:compat -->API implementations layered on D3D12 use [CreateSharedResource](#id3d12compatibilitydevice-createsharedresource) and [CreateSharedHeap](#id3d12compatibilitydevice-createsharedheap) to record sharing properties at creation. [ReflectSharedProperties](#id3d12compatibilitydevice-reflectsharedproperties) copies a selected property into caller-provided storage.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:compat --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-compatibility-purpose:0:authored:migration-777cdf1dde9d86f1-0 -->`ID3D12CompatibilityDevice` is an `IUnknown`-derived interface obtained from a D3D12 device using `QueryInterface`.<!-- d3d12-review-inline:end:sharing-interop:SH-compatibility-purpose:0:authored:migration-777cdf1dde9d86f1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:retrofit -->Compatibility creation cannot add a keyed mutex, change NT versus non-NT sharing, or add D3D11 creation flags to an already-created resource. The compatibility flags must agree with the resource's actual capabilities. Ordinary D3D12 sharing uses the [NT handle methods](#id3d12device-createsharedhandle) and does not implicitly acquire keyed mutex behavior.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:retrofit --></ins>

<a id="compatibility-flags"></a>

### D3D12_COMPATIBILITY_SHARED_FLAGS

```cpp
typedef enum D3D12_COMPATIBILITY_SHARED_FLAGS
{
    D3D12_COMPATIBILITY_SHARED_FLAG_NONE          = 0,
    D3D12_COMPATIBILITY_SHARED_FLAG_NON_NT_HANDLE = 0x1,
    D3D12_COMPATIBILITY_SHARED_FLAG_KEYED_MUTEX = 0x2,
    D3D12_COMPATIBILITY_SHARED_FLAG_9_ON_12 = 0x4,

} D3D12_COMPATIBILITY_SHARED_FLAGS;
```

| Flag | Meaning |
|---|---|
| `D3D12_COMPATIBILITY_SHARED_FLAG_NONE` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:flag-0 -->Default NT handle sharing mode; no keyed mutex or 9-on-12 allocation attribution is requested.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:flag-0 --></ins> |
| `D3D12_COMPATIBILITY_SHARED_FLAG_NON_NT_HANDLE` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:flag-1 -->Requests legacy non-NT shared handle compatibility rather than NT handle export.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:flag-1 --></ins> |
| `D3D12_COMPATIBILITY_SHARED_FLAG_KEYED_MUTEX` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:flag-2 -->Requests keyed mutex compatibility metadata and backing synchronization objects. This flag does not itself acquire or release the mutex.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:flag-2 --></ins> |
| `D3D12_COMPATIBILITY_SHARED_FLAG_9_ON_12` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:flag-3 -->Identifies allocation compatibility for a resource created by 9-on-12.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:flag-3 --></ins> |

<a id="non-nt-lifetime"></a>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-compat-flags:1:authored:migration-241dce690623b227-0 -->An application must not set undeclared flag bits. The application must not call `CloseHandle` or `DuplicateHandle` on a reflected non-NT handle. Its validity is tied to the backing's lifetime. The creator must keep the shared resource alive until intended consumers have opened it.<!-- d3d12-review-inline:end:sharing-interop:SH-compat-flags:1:authored:migration-241dce690623b227-0 --></ins>

<a id="d3d11-resource-flags"></a>

### D3D11_RESOURCE_FLAGS metadata

```cpp
typedef struct D3D11_RESOURCE_FLAGS {
  UINT BindFlags;
  UINT MiscFlags;
  UINT CPUAccessFlags;
  UINT StructureByteStride;
} D3D11_RESOURCE_FLAGS;
```

| Field | Stored meaning | Compatibility constraint |
|---|---|---|
| `BindFlags` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:metadata-0 -->A `D3D11_BIND_FLAG` mask.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:metadata-0 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:constraint-0 -->Requested binds must be supported by the D3D12 resource, not merely by the D3D11 enum. Buffers can carry vertex, index, constant buffer, and stream output attribution. Shader resource binding requires that `D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE` is clear; render target, depth-stencil, and UAV binds require `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`, `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`, and `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS`, respectively. Decoder and video encoder attribution is permitted for a shared `Texture2D` with `D3D12_HEAP_FLAG_ALLOW_DISPLAY`. Otherwise it requires that `ALLOW_DISPLAY` is absent and the format is shareable across Direct3D API versions.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:constraint-0 --></ins> |
| `MiscFlags` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:metadata-1 -->A `D3D11_RESOURCE_MISC_FLAG` mask retained with the resource.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:metadata-1 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:constraint-1 -->Shared and keyed mutex/NT handle declarations must agree with `CompatibilityFlags`. See [CreateSharedResource](#id3d12compatibilitydevice-createsharedresource).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:constraint-1 --></ins> |
| `CPUAccessFlags` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:metadata-2 -->A `D3D11_CPU_ACCESS_FLAG` mask.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:metadata-2 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:constraint-2 -->The requested access must be supported by the D3D12 heap. Ordinary shared creation uses CPU-inaccessible heaps, so it cannot gain CPU access through this metadata.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:constraint-2 --></ins> |
| `StructureByteStride` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:metadata-3 -->Size in bytes of each element when the buffer is a D3D11 structured buffer.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:metadata-3 --></ins> | — |

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:wrapping -->The [D3D11 bind flags](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_bind_flag), [miscellaneous flags](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_resource_misc_flag), and [CPU access flags](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_cpu_access_flag) retain their D3D11 meanings. The flag inference and `Map` behavior of [CreateWrappedResource](https://learn.microsoft.com/en-us/windows/win32/api/d3d11on12/nf-d3d11on12-id3d11on12device-createwrappedresource) do not apply to `CreateSharedResource`.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:wrapping --></ins>

<a id="id3d12compatibilitydevice-createsharedresource"></a>

## ID3D12CompatibilityDevice::CreateSharedResource

### Declaration

```cpp
HRESULT CreateSharedResource(
    const D3D12_HEAP_PROPERTIES* pHeapProperties,
    D3D12_HEAP_FLAGS HeapFlags,
    const D3D12_RESOURCE_DESC* pDesc,
    D3D12_RESOURCE_STATES InitialResourceState,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    const D3D11_RESOURCE_FLAGS* pFlags11,
    D3D12_COMPATIBILITY_SHARED_FLAGS CompatibilityFlags,
    ID3D12LifetimeTracker* pLifetimeTracker,
    ID3D12SwapChainAssistant* pOwningSwapchain,
    REFIID riid,
    void** ppResource);
```

### Behavior

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-behavior:0:authored:migration-9a9255d9cd15dcf4-0 -->Creates a committed resource and its implicit heap, with compatibility sharing properties and optional D3D11 creation metadata. Resource creation follows the full [committed resource creation contract](resources.md#create-committed-resource), [common creation validation](resources.md#creation-contracts), [optimized clear value requirements](resources.md#optimized-clear-value), and [initial resource state rules](synchronization.md#legacy-initial-state).<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-behavior:0:authored:migration-9a9255d9cd15dcf4-0 --></ins>

### Parameters

[`pHeapProperties`](resources.md#heap-properties)

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-460 -->Required heap properties for the implicit heap. The [shared heap CPU access restrictions](#shared-heaps) apply.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-460 --></ins>

[`HeapFlags`](resources.md#heap-flags)

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-464 -->Flags for the implicit heap.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-464 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:heap-flags -->`HeapFlags` must contain `D3D12_HEAP_FLAG_SHARED`. If it contains `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`, `CompatibilityFlags` must be `D3D12_COMPATIBILITY_SHARED_FLAG_NONE`. The [cross-adapter heap restrictions](#cross-adapter-heaps) and [committed resource restrictions](resources.md#shared-cross-adapter-creation) also apply.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:heap-flags --></ins>

[`pDesc`](resources.md#resource-description)

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-468 -->Required pointer to the resource description.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-468 --></ins>

[`InitialResourceState`](synchronization.md#legacy-states)

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-472 -->The resource's initial state.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-472 --></ins>

[`pOptimizedClearValue`](resources.md#optimized-clear-value)

[in, optional] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-476 -->Pointer to the optimized clear value.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-476 --></ins>

[`pFlags11`](#d3d11-resource-flags)

[in, optional] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-480 -->D3D11 creation metadata. The caller owns this input storage. The resource retains the metadata value, not the caller’s pointer.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-480 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-behavior:2:authored:migration-cc5cb17060cb8b5c-0 -->When `pFlags11` is non-null:<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-behavior:2:authored:migration-cc5cb17060cb8b5c-0 --></ins>

- <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-3e4e7afa19d2a1d8-0 -->`D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX` must be present if and only if `D3D12_COMPATIBILITY_SHARED_FLAG_KEYED_MUTEX` is present.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-3e4e7afa19d2a1d8-0 --></ins>
- <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-cb1c39e8786ed5ad-1 -->`D3D11_RESOURCE_MISC_SHARED_NTHANDLE` must be present if and only if `D3D12_COMPATIBILITY_SHARED_FLAG_NON_NT_HANDLE` is absent.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-cb1c39e8786ed5ad-1 --></ins>
- <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-5bd4628ca1a37160-2 -->At least one of `D3D11_RESOURCE_MISC_SHARED` and `D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX` must be present.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-5bd4628ca1a37160-2 --></ins>
- <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-4613de59b418088e-3 -->Requested bind flags and CPU access flags must be supported by the D3D12 resource and heap, as defined by [the metadata fields](#d3d11-resource-flags).<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-4613de59b418088e-3 --></ins>
- <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-6ac804a32406e693-4 -->A non-buffer resource must have a D3D11-shareable format for the applicable D3D11 feature/capability set, unless `D3D12_COMPATIBILITY_SHARED_FLAG_9_ON_12` is set. That compatibility flag changes the applicable D3D11-format validation, not the D3D12 resource creation rules or the consuming API's actual format support.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-behavior:3:authored:migration-6ac804a32406e693-4 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-behavior:4:authored:migration-68d29571c808b2eb-0 -->The metadata is retained with the shared resource for [ReflectSharedProperties](#id3d12compatibilitydevice-reflectsharedproperties). Passing a null `pFlags11` does not guarantee that D3D11 creation flags can later be reflected.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-behavior:4:authored:migration-68d29571c808b2eb-0 --></ins>

[`CompatibilityFlags`](#compatibility-flags)

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-484 -->Compatibility sharing properties to retain with the resource.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-484 --></ins>

[`pLifetimeTracker`](devices-and-capabilities.md#api-id3d12device5-createlifetimetracker)

[in, optional] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-488 -->A lifetime tracker to associate with the resource. The tracker is an `ID3D12DeviceChild` with an owning D3D12 device.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-488 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-parameters:16:authored:migration-fb4ceac2dda1970c-0 -->The runtime notifies the owner through [`ID3D12LifetimeOwner::LifetimeStateUpdated`](devices-and-capabilities.md#api-id3d12lifetimeowner-lifetimestateupdated) when the tracker’s aggregate state changes. This notification does not indicate GPU completion. See [`DestroyOwnedObject`](devices-and-capabilities.md#api-id3d12lifetimetracker-destroyownedobject) for destruction of a tracked resource.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-parameters:16:authored:migration-fb4ceac2dda1970c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:tracker -->The supplied interface must be valid during the call. Passing it does not transfer the caller's COM reference.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:tracker --></ins>

<a id="external-api-boundaries"></a>

[`pOwningSwapchain`](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nn-d3d12-id3d12swapchainassistant)

[in, optional] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-498 -->The assistant for the resource’s owning swap chain.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-498 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-parameters:20:authored:migration-450f4fc2d2ef32d1-0 -->The association allows the runtime to track writes to the resource for presentation and scan-out synchronization.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-parameters:20:authored:migration-450f4fc2d2ef32d1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:assistant -->The supplied interface must be valid during the call, and its implementation must keep any state used by its callbacks valid for those uses. Passing the assistant does not transfer the caller's COM reference.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:assistant --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-parameters:23:authored:migration-50286a4e9e24a9ff-0 -->The requested resource interface IID.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-parameters:23:authored:migration-50286a4e9e24a9ff-0 --></ins>

`ppResource`

[out, optional] <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-parameters:25:authored:migration-cfe0a8dedfbaa4a4-0 -->Pointer to writable storage for the requested resource interface. On successful creation, the application owns the returned COM reference. A null pointer requests validation only.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-parameters:25:authored:migration-cfe0a8dedfbaa4a4-0 --></ins>

### Return values

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-returns:0:authored:migration-2b8bbbdc809cf11f-0 -->Successful creation returns `S_OK`. With `ppResource = nullptr`, successful validation returns `S_FALSE`; failed validation returns its failure code. Invalid sharing/compatibility flag combinations, inconsistent D3D11 metadata, and incompatible descriptions fail, including with `E_INVALIDARG`. Interface and allocation failures are also possible.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-returns:0:authored:migration-2b8bbbdc809cf11f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedResource-returns:1:authored:migration-ec674379ec10f94e-0 -->For a non-null output, validation failure cleanup sets `*ppResource` to null.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedResource-returns:1:authored:migration-ec674379ec10f94e-0 --></ins>

<a id="id3d12compatibilitydevice-createsharedheap"></a>

## ID3D12CompatibilityDevice::CreateSharedHeap

### Declaration

```cpp
HRESULT CreateSharedHeap(
    const D3D12_HEAP_DESC* pHeapDesc,
    D3D12_COMPATIBILITY_SHARED_FLAGS CompatibilityFlags,
    REFIID riid,
    void** ppHeap);
```

### Behavior

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHeap-behavior:0:authored:migration-789fb1369dc28b9d-0 -->Creates a shared heap with compatibility sharing properties under the [CreateHeap contract](resources.md#create-heap).<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHeap-behavior:0:authored:migration-789fb1369dc28b9d-0 --></ins>

### Parameters

[`pHeapDesc`](resources.md#heap-description)

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-544 -->Required pointer to the heap description.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-544 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:heap-only -->`pHeapDesc->Flags` must contain `D3D12_HEAP_FLAG_SHARED` and must not contain `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:heap-only --></ins>

[`CompatibilityFlags`](#compatibility-flags)

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-548 -->Compatibility sharing properties to retain with the heap.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-548 --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHeap-parameters:5:authored:migration-a313468cb7c1c229-0 -->IID of the requested heap interface.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHeap-parameters:5:authored:migration-a313468cb7c1c229-0 --></ins>

`ppHeap`

[out, optional] <ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHeap-parameters:7:authored:migration-cb525c45470bc3f2-0 -->Pointer to writable storage for the returned heap interface. The application owns the returned COM reference. A null pointer requests validation only.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHeap-parameters:7:authored:migration-cb525c45470bc3f2-0 --></ins>

### Return values

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHeap-returns:0:authored:migration-000d974f5910c513-0 -->Successful creation returns `S_OK`. With `ppHeap = nullptr`, successful validation returns `S_FALSE`; failed validation returns its failure code. Missing `SHARED`, present `SHARED_CROSS_ADAPTER`, undeclared compatibility flag bits, or an invalid heap description fail with `E_INVALIDARG`. Interface and allocation failures are also possible.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHeap-returns:0:authored:migration-000d974f5910c513-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-CreateSharedHeap-returns:1:authored:migration-a5119cf83bd4e1a3-0 -->For a non-null output, validation failure cleanup sets `*ppHeap` to null.<!-- d3d12-review-inline:end:sharing-interop:API-CreateSharedHeap-returns:1:authored:migration-a5119cf83bd4e1a3-0 --></ins>

<a id="reflection-selectors"></a>

## D3D12_REFLECT_SHARED_PROPERTY

```cpp
typedef enum D3D12_REFLECT_SHARED_PROPERTY
{
    D3D12_REFLECT_SHARED_PROPERTY_D3D11_RESOURCE_FLAGS,       // D3D11_RESOURCE_FLAGS
    D3D12_REFELCT_SHARED_PROPERTY_COMPATIBILITY_SHARED_FLAGS, // D3D12_COMPATIBILITY_SHARED_FLAGS
    D3D12_REFLECT_SHARED_PROPERTY_NON_NT_SHARED_HANDLE,       // HANDLE
} D3D12_REFLECT_SHARED_PROPERTY;
```

| Selector | Payload | Exact `DataSize` | Applicable object | Value written |
|---|---|---|---|---|
| `D3D12_REFLECT_SHARED_PROPERTY_D3D11_RESOURCE_FLAGS` | `D3D11_RESOURCE_FLAGS` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:size-0 -->`sizeof(D3D11_RESOURCE_FLAGS)` (four `UINT` fields, 16 bytes)<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:size-0 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:applicable-0 -->Resource created/opened with retained D3D11 creation metadata.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:applicable-0 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:value-0 -->A copy of the retained flags, not inferred flags or a pointer to runtime storage.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:value-0 --></ins> |
| `D3D12_REFELCT_SHARED_PROPERTY_COMPATIBILITY_SHARED_FLAGS` | `D3D12_COMPATIBILITY_SHARED_FLAGS` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:size-1 -->`sizeof(D3D12_COMPATIBILITY_SHARED_FLAGS)`<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:size-1 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:applicable-1 -->Shared heap or committed resource's shared implicit heap.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:applicable-1 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:value-1 -->The retained compatibility bit mask by value.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:value-1 --></ins> |
| `D3D12_REFLECT_SHARED_PROPERTY_NON_NT_SHARED_HANDLE` | `HANDLE` | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:size-2 -->`sizeof(HANDLE)` in the caller's ABI<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:size-2 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:applicable-2 -->Shared heap or committed resource with non-NT handle compatibility.<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:applicable-2 --></ins> | <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:value-2 -->A [borrowed non-NT shared handle](#non-nt-lifetime).<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:value-2 --></ins> |

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:placed-reflection -->An explicit heap can supply heap sharing properties, but it does not have resource-specific D3D11 creation metadata. A placed resource is not its heap and does not acquire heap reflection properties merely by residing in shared storage.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:placed-reflection --></ins>

<a id="id3d12compatibilitydevice-reflectsharedproperties"></a>

## ID3D12CompatibilityDevice::ReflectSharedProperties

### Declaration

```cpp
HRESULT ReflectSharedProperties(
    ID3D12Object* pHeapOrResource,
    D3D12_REFLECT_SHARED_PROPERTY ReflectType,
    void* pData,
    UINT DataSize);
```

### Behavior

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-ReflectSharedProperties-behavior:0:authored:migration-744d3323dff0ace5-0 -->Copies the selected [retained property](#reflection-selectors) into caller-owned storage.<!-- d3d12-review-inline:end:sharing-interop:API-ReflectSharedProperties-behavior:0:authored:migration-744d3323dff0ace5-0 --></ins>

### Parameters

`pHeapOrResource`

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:API-ReflectSharedProperties-parameters:1:authored:migration-2a091a92ee1550cb-0 -->Required pointer to a resource or heap that supports the selected property. The [selector table](#reflection-selectors) specifies the required object kinds.<!-- d3d12-review-inline:end:sharing-interop:API-ReflectSharedProperties-parameters:1:authored:migration-2a091a92ee1550cb-0 --></ins>

[`ReflectType`](#reflection-selectors)

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:param-592 -->One declared property selector.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:param-592 --></ins>

`pData`

[out] <ins><!-- d3d12-review-inline:begin:sharing-interop:API-ReflectSharedProperties-parameters:5:authored:migration-1a508fcd35c891ea-0 -->Required pointer to writable, suitably aligned caller-owned storage for that selector's payload. The caller must keep the buffer valid until the call returns. The runtime does not retain the buffer.<!-- d3d12-review-inline:end:sharing-interop:API-ReflectSharedProperties-parameters:5:authored:migration-1a508fcd35c891ea-0 --></ins>

`DataSize`

[in] <ins><!-- d3d12-review-inline:begin:sharing-interop:API-ReflectSharedProperties-parameters:7:authored:migration-dc29541b67f7ae7b-0 -->The exact byte size of the selected payload.<!-- d3d12-review-inline:end:sharing-interop:API-ReflectSharedProperties-parameters:7:authored:migration-dc29541b67f7ae7b-0 --></ins>

### Return values

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-ReflectSharedProperties-returns:0:authored:migration-2f4cd8573b1447cb-0 -->Returns `S_OK` when the selected property is copied. An undeclared selector or a `DataSize` different from the selected payload's exact size returns `E_INVALIDARG`. An incompatible object kind or sharing mode fails; resource flags reflection also fails if the resource has no retained D3D11 creation metadata.<!-- d3d12-review-inline:end:sharing-interop:API-ReflectSharedProperties-returns:0:authored:migration-2f4cd8573b1447cb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:API-ReflectSharedProperties-returns:1:authored:migration-5525760f8a401e17-0 -->The method does not initialize a generic result on failure.<!-- d3d12-review-inline:end:sharing-interop:API-ReflectSharedProperties-returns:1:authored:migration-5525760f8a401e17-0 --></ins>

<a id="creator-identity"></a>

## Creator identity

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:grouping -->Creator identifiers in `d3d12compatibility.h` identify components that implement APIs on D3D12. [ID3D12Device9::CreateCommandQueue1](command-queues.md#id3d12device9-createcommandqueue1) accepts a [`CreatorID`](command-queues.md#creator-ids) independently of the `riid` for the returned queue.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:grouping --></ins>

| Identifier | GUID |
|---|---|
| `D3D11On12CreatorID` | `edbf5678-2960-4e81-8429-99d4b2630c4e` |
| `D3D9On12CreatorID` | `fffcbb7f-15d3-42a2-841e-9d8d32f37ddd` |
| `OpenGLOn12CreatorID` | `6bb3cd34-0d19-45ab-97ed-d720ba3dfc80` |
| `OpenCLOn12CreatorID` | `3f76bb74-91b5-4a88-b126-20ca0331cd60` |
| `VulkanOn12CreatorID` | `bc806e01-3052-406c-a3e8-9fc07f048f98` |
| `DirectMLTensorFlowCreatorID` | `cb7490ac-8a0f-44ec-9b7b-6f4cafe8e9ab` |
| `DirectMLPyTorchCreatorID` | `af029192-fba1-4b05-9116-235e06560354` |
| `DirectMLWebNNCreatorID` | `fdf01a76-1e11-450f-902b-74f04ea08094` |

<a id="sharing-driver"></a>

## Driver responsibilities and shared private data

Drivers must be sure that GPU read/write operations to cross-adapter shared heaps are coherent with other GPUs on the system. For example, the driver may need to exclude the heap data from residing in GPU caches that typically don’t need to be flushed when the CPU can't directly access the heap data.

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:authored:other-opens -->For a shared fence, the runtime uses [CreateFence](execution.md#fence-creation-lifecycle) to initialize driver state. Opening a protected resource session uses the [protected session driver lifecycle](resources.md#protected-session-driver-lifecycle).<!-- d3d12-review-inline:end:sharing-interop:destination:0:authored:other-opens --></ins>

<a id="published-open-ddi"></a>
<a id="published-heapresource-open-abi"></a>

### Opening shared heaps and resources

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:heap-open -->When the runtime opens a shared heap or resource, the driver receives the kernel allocation information and driver-private metadata.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:heap-open --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-driver-boundary:0:authored:migration-029ebb7fa86a4c6f-0 -->Cross-DDI opening requires compatible resource properties and allocation/private data representations.<!-- d3d12-review-inline:end:sharing-interop:SH-driver-boundary:0:authored:migration-029ebb7fa86a4c6f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:destination:0:modified:private-data -->For a [D3D11-compatible default heap](#cross-api-compatibility), the driver must construct private data that its D3D11 driver can interpret as a shared tile pool.<!-- d3d12-review-inline:end:sharing-interop:destination:0:modified:private-data --></ins>

<ins><!-- d3d12-review-inline:begin:sharing-interop:SH-open-ddi-payload:0:authored:migration-96eb4bddb52282f7-0 -->Heap and resource opening uses the [common open lifecycle](resources.md#open-heap-resource-ddi) and [private storage sizing](resources.md#heap-resource-private-sizing).<!-- d3d12-review-inline:end:sharing-interop:SH-open-ddi-payload:0:authored:migration-96eb4bddb52282f7-0 --></ins>
