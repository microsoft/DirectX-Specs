# D3D12 Decompression Command Queues

**Status:** Draft proposal. Names, values and behaviour may change.

---

## Background

Applications that stream compressed assets can decompress that data on the GPU. In D3D12 today, that work is recorded on direct or compute command lists
and executed on direct or compute queues. Dedicated decompression command queues will support future MCDM decompression accelerators, and offers
potential for cleaner, extensible API developments.  

This proposal introduces a new command queue type for efficient decompression operations. It adds:

- A command-list type, `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION`, for creating decompression command queues, command allocators and command lists.
- A command-list interface, `ID3D12DecompressionCommandList`, that records decompression work as metacommands.
- A capability query, `D3D12_FEATURE_DECOMPRESSION`, that reports, per node, what backs decompression queues: dedicated hardware, compute emulation with the driver's own implementation, or a generic compute-shader fallback. Support is optional.

Decompression queues synchronize with the application's other queues through fences, as any queue does.

Here, dedicated means supporting only decompression. Decompression queues are dedicated in that sense, but they don't require dedicated hardware: a driver may emulate them on its compute engine, either with its own decompression implementation or, as a fallback, with generic compute shaders like the Zstd and GDeflate shaders DirectStorage uses. A GPU without dedicated hardware can therefore still support decompression queues. Emulated queues share the GPU's execution resources with rendering, so applications use the capability query to tell dedicated hardware, compute and fallback apart.

This proposal specifies the [API](#api) and the user-mode driver (UMD) [DDI](#ddi) that implements it.

---

## API

### Definitions

```c
typedef enum D3D12_COMMAND_LIST_TYPE
{
    // ...
    D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE    = 6,
    D3D12_COMMAND_LIST_TYPE_DECOMPRESSION   = 7,

    D3D12_COMMAND_LIST_TYPE_NONE            = -1,
} D3D12_COMMAND_LIST_TYPE;

typedef enum D3D12_COMMAND_LIST_SUPPORT_FLAGS
{
    // ...
    D3D12_COMMAND_LIST_SUPPORT_FLAG_VIDEO_ENCODE        = 1 << D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE,
    D3D12_COMMAND_LIST_SUPPORT_FLAG_DECOMPRESSION       = 1 << D3D12_COMMAND_LIST_TYPE_DECOMPRESSION,
} D3D12_COMMAND_LIST_SUPPORT_FLAGS;

typedef enum D3D12_FEATURE
{
    // ...
    D3D12_FEATURE_DECOMPRESSION                         = 92,
} D3D12_FEATURE;

typedef enum D3D12_DECOMPRESSION_IMPLEMENTATION
{
    D3D12_DECOMPRESSION_IMPLEMENTATION_NONE                 = 0,
    D3D12_DECOMPRESSION_IMPLEMENTATION_FALLBACK             = 1,
    D3D12_DECOMPRESSION_IMPLEMENTATION_COMPUTE              = 2,
    D3D12_DECOMPRESSION_IMPLEMENTATION_DEDICATED_HARDWARE   = 3,
} D3D12_DECOMPRESSION_IMPLEMENTATION;

// D3D12_FEATURE_DECOMPRESSION
typedef struct D3D12_FEATURE_DATA_DECOMPRESSION
{
    [annotation("_In_")] UINT NodeIndex;
    [annotation("_Out_")] D3D12_DECOMPRESSION_IMPLEMENTATION Implementation;
} D3D12_FEATURE_DATA_DECOMPRESSION;

[uuid(95a34189-4a2f-42e9-936a-fa6e6df3a6d4), object, local, pointer_default(unique)]
interface ID3D12DecompressionCommandList
    : ID3D12CommandList
{
    HRESULT Close();

    HRESULT Reset(
        [annotation("_In_")] ID3D12CommandAllocator* pAllocator
        );

    void BeginQuery(
        [annotation("_In_")] ID3D12QueryHeap* pQueryHeap,
        [annotation("_In_")] D3D12_QUERY_TYPE Type,
        [annotation("_In_")] UINT Index
        );

    void EndQuery(
        [annotation("_In_")] ID3D12QueryHeap* pQueryHeap,
        [annotation("_In_")] D3D12_QUERY_TYPE Type,
        [annotation("_In_")] UINT Index
        );

    void ResolveQueryData(
        [annotation("_In_")] ID3D12QueryHeap* pQueryHeap,
        [annotation("_In_")] D3D12_QUERY_TYPE Type,
        [annotation("_In_")] UINT StartIndex,
        [annotation("_In_")] UINT NumQueries,
        [annotation("_In_")] ID3D12Resource* pDestinationBuffer,
        [annotation("_In_")] UINT64 AlignedDestinationBufferOffset
        );

    void SetMarker(
        UINT Metadata,
        [annotation("_In_reads_bytes_opt_(Size)")] const void* pData,
        UINT Size);

    void BeginEvent(
        UINT Metadata,
        [annotation("_In_reads_bytes_opt_(Size)")] const void* pData,
        UINT Size);

    void EndEvent();

    void InitializeMetaCommand(
        [annotation("_In_")] ID3D12MetaCommand* pMetaCommand,
        [annotation("_In_reads_bytes_opt_(InitializationParametersDataSizeInBytes)")] const void* pInitializationParametersData,
        [annotation("_In_")] SIZE_T InitializationParametersDataSizeInBytes
        );

    void ExecuteMetaCommand(
        [annotation("_In_")] ID3D12MetaCommand* pMetaCommand,
        [annotation("_In_reads_bytes_opt_(ExecutionParametersDataSizeInBytes)")] const void* pExecutionParametersData,
        [annotation("_In_")] SIZE_T ExecutionParametersDataSizeInBytes
        );
}
```

### Checking support

```cpp
D3D12_FEATURE_DATA_DECOMPRESSION DecompressionData = {};
DecompressionData.NodeIndex = 0;
D3D12_DECOMPRESSION_IMPLEMENTATION Implementation =
    SUCCEEDED(pDevice->CheckFeatureSupport(D3D12_FEATURE_DECOMPRESSION, &DecompressionData, sizeof(DecompressionData))) ?
    DecompressionData.Implementation : D3D12_DECOMPRESSION_IMPLEMENTATION_NONE;
```

`NodeIndex` selects the node to query. The query fails with `E_INVALIDARG` if `NodeIndex` isn't less than the device's node count. `Implementation` reports what backs decompression queues on that node:

| `Implementation` | Decompression queues on the node |
|---|---|
| `D3D12_DECOMPRESSION_IMPLEMENTATION_NONE` | Aren't supported. |
| `D3D12_DECOMPRESSION_IMPLEMENTATION_FALLBACK` | Are emulated by the driver on its compute engine with generic compute shaders: hardware-independent D3D12 decompression shaders, like the Zstd and GDeflate shaders DirectStorage uses, rather than an implementation specific to the hardware. |
| `D3D12_DECOMPRESSION_IMPLEMENTATION_COMPUTE` | Are emulated by the driver on its compute engine with its own decompression implementation. |
| `D3D12_DECOMPRESSION_IMPLEMENTATION_DEDICATED_HARDWARE` | Run on dedicated hardware, which supports only decompression. |

- Decompression queues behave the same for every value other than `NONE`: the same methods, validation and metacommand rules apply. Only what runs the work differs. With fallback or compute, decompression shares execution resources with the device's graphics and compute work, so a decompression queue doesn't free that device for rendering; only dedicated hardware does.
- Runtimes without this feature fail the query with `E_INVALIDARG`. Treat that as unsupported.

### Creating queues, allocators and command lists

Pass `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION` to the existing creation methods:

| Object | Methods |
|---|---|
| Command queue | `ID3D12Device::CreateCommandQueue`, `ID3D12Device9::CreateCommandQueue1` |
| Command allocator | `ID3D12Device::CreateCommandAllocator` |
| Command list | `ID3D12Device::CreateCommandList`, `ID3D12Device4::CreateCommandList1` |

- Queue and command-list creation fail with `E_INVALIDARG` on a node that reports `D3D12_DECOMPRESSION_IMPLEMENTATION_NONE`.
- Allocators have no node. Allocator creation fails with `E_INVALIDARG` if every node reports `D3D12_DECOMPRESSION_IMPLEMENTATION_NONE`.
- `CreateCommandList` requires `pInitialState` to be NULL.
- Decompression command lists implement `ID3D12DecompressionCommandList`, not any `ID3D12GraphicsCommandList` interface.
- As with other types, decompression command lists use only decompression allocators and execute only on decompression queues.

### Recording

`ID3D12DecompressionCommandList` derives from `ID3D12CommandList` and adds only the methods listed in [Definitions](#definitions). Except as noted, each behaves like the `ID3D12GraphicsCommandList` method of the same name.

- `Reset` takes only the allocator. There is no initial pipeline state.
- `BeginQuery`, `EndQuery` and `ResolveQueryData` support only timestamp queries: `D3D12_QUERY_TYPE_TIMESTAMP` in a `D3D12_QUERY_HEAP_TYPE_TIMESTAMP` heap. Timestamps use `EndQuery` only, so `BeginQuery` currently has no valid use.
- `InitializeMetaCommand` and `ExecuteMetaCommand` record decompression work.

Decompression command lists have no draw, dispatch, copy, barrier or clear methods.

Metacommands are enumerated and created through `ID3D12Device5`, as for other command lists. Each metacommand's definition says whether it can run on decompression queues and, if so, how a driver reports that it supports this. On a decompression command list, `InitializeMetaCommand` and `ExecuteMetaCommand` reject a metacommand whose definition doesn't allow decompression queues: the runtime reports an error and `Close` returns `E_INVALIDARG`, as for other invalid arguments. The runtime doesn't check whether the driver supports an allowed metacommand on decompression queues, so callers must check the support that the metacommand reports. That support says only that the metacommand can run on decompression queues, not what backs them; see [Checking support](#checking-support).

### Queue behaviour

On a decompression queue:

- `ExecuteCommandLists`, `Signal`, `Wait`, `SetMarker`, `BeginEvent`, `EndEvent`, `GetTimestampFrequency`, `GetClockCalibration` and `GetDesc` work as on other queues. Use `GetTimestampFrequency` and `GetClockCalibration` to convert timestamps recorded on decompression command lists.
- `UpdateTileMappings` and `CopyTileMappings` are invalid. The runtime reports an error and removes the device with `DXGI_ERROR_INVALID_CALL`.
- Fence barriers aren't supported. `D3D12_FEATURE_FENCE_BARRIERS` reports `D3D12_FENCE_BARRIERS_TIER_NOT_SUPPORTED` for `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION`.
- To check for `D3D12_COMMAND_QUEUE_PRIORITY_GLOBAL_REALTIME` support, query `D3D12_FEATURE_COMMAND_QUEUE_PRIORITY` with `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION`, as for other types.

---

## DDI

This section specifies the UMD DDI behind decompression queues. It reuses existing DDIs wherever their semantics fit. It adds only what a driver needs to report decompression support, recognize decompression objects at creation and record the `ID3D12DecompressionCommandList` methods.

### Summary

| Item | Definition | Value |
|---|---|---|
| DDI build revision | `D3D12DDI_BUILD_VERSION_0132`, `D3D12DDI_SUPPORTED_0132` | 132 |
| Extended feature | `D3D12DDI_FEATURE_0132_DECOMPRESSION` | 33 |
| Feature version | `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0132_0` | 1 |
| Capability | `D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT` (`D3D12DDICAPS_DECOMPRESSION_SUPPORT_DATA_0132`) | 1119 |
| Implementation enum | `D3D12DDI_DECOMPRESSION_IMPLEMENTATION_0132` | 0–3 |
| Queue flag | `D3D12DDI_COMMAND_QUEUE_FLAG_0132_DECOMPRESSION` | `0x100` |
| Command-list table | `D3D12DDI_TABLE_TYPE_0132_COMMAND_LIST_DECOMPRESSION` (`D3D12DDI_COMMAND_LIST_FUNCS_DECOMPRESSION_0132`) | 51 |

Not added, by design:

- **A `D3D12DDI_COMMAND_LIST_TYPE` value.** Decompression lists use `D3D12DDI_COMMAND_LIST_TYPE_DIRECT` and are identified by their queue flag, as compute, copy and video lists already are.
- **New create or destroy DDIs.** Queues, allocators and lists are created through the existing core DDIs (see [Object creation](#object-creation)).
- **A decompression command-queue table.** Decompression queues use the core `D3D12DDI_TABLE_TYPE_COMMAND_QUEUE_3D` table (see [Command queue](#command-queue)).
- **Tile-mapping support** on decompression queues (see [Command queue](#command-queue)).
- **Fence-barrier, usermode-submission, hardware-scheduling extended-log or UMD-based global-realtime-priority support** on decompression queues. The runtime doesn't query `D3D12DDICAPS_TYPE_0126_FENCE_BARRIERS_SUPPORT`, `D3D12DDICAPS_TYPE_0123_USERMODE_SUBMISSION_SUPPORT` or `D3D12DDICAPS_TYPE_0128_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT` with `QueueType = 0x100`, and doesn't use `D3D12DDICAPS_TYPE_0023_UMD_BASED_COMMAND_QUEUE_PRIORITY` for decompression queues (see [Driver requirements](#driver-requirements) and [Future revisions](#future-revisions)).

### Versioning

- A driver that implements this DDI reports `D3D12DDI_SUPPORTED_0132` or later from `pfnGetSupportedVersions`.
- The runtime accepts `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0132_0` only from DDI revision 132 on.

### Capability

```c
typedef enum D3D12DDI_DECOMPRESSION_IMPLEMENTATION_0132
{
    D3D12DDI_DECOMPRESSION_IMPLEMENTATION_NONE               = 0,
    D3D12DDI_DECOMPRESSION_IMPLEMENTATION_FALLBACK           = 1,
    D3D12DDI_DECOMPRESSION_IMPLEMENTATION_COMPUTE            = 2,
    D3D12DDI_DECOMPRESSION_IMPLEMENTATION_DEDICATED_HARDWARE = 3,
} D3D12DDI_DECOMPRESSION_IMPLEMENTATION_0132;

// D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT
typedef struct D3D12DDICAPS_DECOMPRESSION_SUPPORT_DATA_0132
{
    UINT                                       NodeMask;       // in
    D3D12DDI_DECOMPRESSION_IMPLEMENTATION_0132 Implementation; // out
} D3D12DDICAPS_DECOMPRESSION_SUPPORT_DATA_0132;
```

- The runtime calls `pfnGetCaps` with `Type = D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT`, `pInfo = NULL` and `pData` pointing to this struct, once per node. `NodeMask` has exactly one bit set, for that node, as in the per-queue-type capabilities of revisions 0123, 0126 and 0128.
- The driver sets `Implementation` to what backs that node's decompression queues, with the meanings in [Checking support](#checking-support), or to `D3D12DDI_DECOMPRESSION_IMPLEMENTATION_NONE` if the node can't create decompression queues and execute decompression command lists. A node without dedicated hardware may still report support by emulating decompression queues on its compute engine (see [Command queue](#command-queue)). The runtime treats any value outside the enum as `NONE`.
- The runtime queries it once, right after [enabling the feature](#feature-negotiation-and-table-fill), and caches the per-node results. If the driver doesn't report the feature, or enabling it fails, decompression is unsupported on every node.
- `D3D12_FEATURE_DATA_DECOMPRESSION::Implementation` is the value cached for the node that `NodeIndex` selects. The runtime rejects queue and list creation on nodes that report `NONE`, so the driver sees decompression queues and lists only on nodes that report an implementation.

### Feature negotiation and table fill

Decompression is an extended feature, negotiated through the existing `D3D12DDI_TABLE_TYPE_0096_EXTENDED_FEATURES` table:

1. **`pfnGetSupportedExtendedFeatures`.** The driver lists `D3D12DDI_FEATURE_0132_DECOMPRESSION` only if it is within the `HighestAllowedFeatureNumber` limit.
2. **`pfnGetSupportedExtendedFeatureVersions`.** The driver reports `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0132_0`. The runtime picks the highest version valid for the negotiated DDI version.
3. **`pfnEnableExtendedFeature`** with `D3D12DDI_FEATURE_0132_DECOMPRESSION` and the chosen version. The feature defines no callbacks table, so `pfnSetExtendedFeatureCallbacks` isn't called for it.
4. **`pfnFillDDITable`** for `D3D12DDI_TABLE_TYPE_0132_COMMAND_LIST_DECOMPRESSION`. The table belongs to the feature, so it is filled only when the feature is enabled. It is a command-list table, so the fill receives a non-null table handle (`D3D12DDI_HRTTABLE`), as for the 3D and video command-list tables.

Steps 1–2 run at device creation. As for video, the feature is enabled on first use: steps 3–4, then the [capability query](#capability), run once, on the first `CheckFeatureSupport(D3D12_FEATURE_DECOMPRESSION)` or the first decompression queue, allocator or list creation. A device that never uses decompression never enables it, so the driver sees the enable at any time after device creation, or not at all.

### Command-list table binding

- While handling `pfnCreateCommandList` for a decompression list, the driver binds the decompression table to the list by calling `pfnSetCommandListDDITableCb` with the list's runtime handle (`D3D12DDI_HRTCOMMANDLIST`) and the table handle it received when the table was filled. The 3D and video command-list tables already use this mechanism.
- If the driver doesn't bind a table, the runtime reports a driver error and uses stub DDIs, as for other command-list tables.
- The runtime uses its own stub tables for closed and removed decompression lists, as for other list types, so calls on those lists never reach the driver.

### Object creation

All creation uses existing core DDIs. A decompression object is identified by `QueueFlags = D3D12DDI_COMMAND_QUEUE_FLAG_0132_DECOMPRESSION`.

| API | DDI | Decompression-specific arguments |
|---|---|---|
| `CreateCommandQueue`, `CreateCommandQueue1` | `pfnCreateCommandQueue` (`D3D12DDIARG_CREATECOMMANDQUEUE_0050`) | `QueueFlags = 0x100` |
| `CreateCommandAllocator` | `pfnCreateCommandPool` (`D3D12DDIARG_CREATE_COMMAND_POOL_0040`) and `pfnCreateCommandRecorder` (`D3D12DDIARG_CREATE_COMMAND_RECORDER_0040`) | Recorder `QueueFlags = 0x100`; the pool has no queue flags |
| `CreateCommandList`, `CreateCommandList1` | `pfnCreateCommandList` (`D3D12DDIARG_CREATE_COMMAND_LIST_0040`) | `Type = D3D12DDI_COMMAND_LIST_TYPE_DIRECT`, `QueueFlags = 0x100` |
| `ID3D12DecompressionCommandList::Reset` | `pfnResetCommandList` in the decompression table (`D3D12DDIARG_RESETCOMMANDLIST_0040`) | `hDrvCommandRecorder` is a decompression recorder |

- `QueueFlags` is exactly `0x100`; it is never combined with other queue flags.
- There are no decompression bundles.
- The destroy, pool-reset and recorder-targeting DDIs are unchanged.
- The runtime rejects allocators, lists and queues whose API types don't match, so drivers never see a decompression list paired with an allocator or queue of another type, or the reverse, even though decompression lists use `D3D12DDI_COMMAND_LIST_TYPE_DIRECT`.

### Command queue

Decompression queues use the core queue table, `D3D12DDI_TABLE_TYPE_COMMAND_QUEUE_3D` (`D3D12DDI_COMMAND_QUEUE_FUNCS_CORE_0001`), which direct, compute and copy queues also use.

| Entry | On a decompression queue |
|---|---|
| `pfnExecuteCommandLists` | Submits decompression command lists. |
| `pfnSignalFence`, `pfnWaitForFence` | Called only for native fences or on implicit multi-GPU devices, as for other queues. Otherwise the runtime uses kernel synchronization objects (`D3DKMTSignalSynchronizationObjectFromGpu2`, `D3DKMTWaitForSynchronizationObjectFromGpu`, or `D3DKMTSubmitWaitForSyncObjectsToHwQueue` on hardware queues). Fence synchronization therefore needs no new UMD DDI. |
| `pfnUpdateTileMappings`, `pfnCopyTileMappings` | Never called. The runtime rejects tile-mapping calls on decompression queues, so drivers need not support tile mappings on them. |

`GetTimestampFrequency` and `GetClockCalibration` need no UMD DDI. As for other queues, the runtime gets both from the kernel (`D3DKMTQueryClockCalibration`) for the GPU context that backs the queue.

Queue-level `SetMarker`, `BeginEvent` and `EndEvent` behave as on other queues. In `D3D12_USER_DEFINED_ANNOTATION_MODE_DRIVER_RETAIL`, the runtime passes them, and `SetName` on the queue, to the `D3D12DDI_TABLE_TYPE_0121_USER_DEFINED_ANNOTATION` entries (`pfnCommandQueueSetMarker`, `pfnCommandQueueBeginEvent`, `pfnCommandQueueEndEvent`, `pfnSetName`) with the decompression queue's handle.

**Emulated queues.** A node that reports `D3D12DDI_DECOMPRESSION_IMPLEMENTATION_COMPUTE` or `D3D12DDI_DECOMPRESSION_IMPLEMENTATION_FALLBACK` emulates its decompression queues on its compute engine: the driver creates their GPU contexts there and runs the metacommands recorded through the decompression command-list table as compute work, with its own decompression implementation (compute) or generic compute shaders (fallback). The DDI is the same as for dedicated hardware, and timestamps and clock calibration come from the compute engine's contexts.

### Command-list table

```c
typedef struct D3D12DDI_COMMAND_LIST_FUNCS_DECOMPRESSION_0132
{
    PFND3D12DDI_CLOSECOMMANDLIST                pfnCloseCommandList;
    PFND3D12DDI_RESETCOMMANDLIST_0040           pfnResetCommandList;
    PFND3D12DDI_SET_MARKER                      pfnSetMarker;
    PFND3D12DDI_BEGIN_END_QUERY_0003            pfnBeginQuery;
    PFND3D12DDI_BEGIN_END_QUERY_0003            pfnEndQuery;
    PFND3D12DDI_RESOLVE_QUERY_DATA              pfnResolveQueryData;
    PFND3D12DDI_INITIALIZE_META_COMMAND_0052    pfnInitializeMetaCommand;
    PFND3D12DDI_EXECUTE_META_COMMAND_0052       pfnExecuteMetaCommand;
} D3D12DDI_COMMAND_LIST_FUNCS_DECOMPRESSION_0132;
```

Every entry reuses an existing PFN type with unchanged semantics, so drivers can reuse their 3D-table implementations. Drivers must fill every entry; the runtime doesn't check for null entries.

| `ID3D12DecompressionCommandList` method | DDI |
|---|---|
| `Close` | `pfnCloseCommandList` |
| `Reset` | `pfnResetCommandList` |
| `BeginQuery` | `pfnBeginQuery`. Not called: decompression lists support only timestamp queries, which are end-only, so the runtime rejects `BeginQuery` before it reaches the driver. The entry exists so that a future query type needs no new table revision; a no-op implementation is acceptable. |
| `EndQuery` | `pfnEndQuery` (timestamps only) |
| `ResolveQueryData` | `pfnResolveQueryData` (timestamps only) |
| `SetMarker` | The app's marker data never reaches this table. As in the 3D table, `pfnSetMarker` carries only the runtime's API sequence number: while a tool is tracing GPU markers (the list was created or reset with `D3D12DDI_COMMAND_LIST_FLAG_0010_ENABLE_FULLPIPELINE_MARKERS`), the runtime calls it for each instrumented call, including `SetMarker`, `BeginEvent` and `EndEvent`. In `D3D12_USER_DEFINED_ANNOTATION_MODE_DRIVER_RETAIL`, the runtime also passes `SetMarker`, `BeginEvent` and `EndEvent` to the `D3D12DDI_TABLE_TYPE_0121_USER_DEFINED_ANNOTATION` entries (`pfnCommandListSetMarker`, `pfnCommandListBeginEvent`, `pfnCommandListEndEvent`), so drivers that support that mode must accept decompression list handles there. In other modes the runtime only logs the app's data (ETW). |
| `BeginEvent`, `EndEvent` | No entry in this table; see the `SetMarker` row. |
| `InitializeMetaCommand` | `pfnInitializeMetaCommand` |
| `ExecuteMetaCommand` | `pfnExecuteMetaCommand` |

**Excluded:** draw and dispatch, copies, barriers, root signatures and descriptors, clears, resolves, predication, render passes, ray tracing, work graphs, video operations, and `pfnWriteBufferImmediate` (the runtime injects auto-breadcrumbs only on direct and compute lists).

**Metacommands.** The device-level `pfnEnumerateMetaCommands`, `pfnEnumerateMetaCommandParameters` and `pfnCreateMetaCommand` are unchanged. The runtime calls this table's `pfnInitializeMetaCommand` and `pfnExecuteMetaCommand` only for metacommands whose definitions allow decompression queues, and rejects others before they reach the driver (see [Recording](#recording)). A driver reports whether it supports such a metacommand on decompression queues as that metacommand's definition specifies. The runtime doesn't check that support, so callers must. That support says only that the metacommand can run on decompression queues, not what backs them; the [capability](#capability) says that.

### Driver requirements

A driver that supports decompression queues:

1. Reports `D3D12DDI_SUPPORTED_0132` or later, and reports `D3D12DDI_FEATURE_0132_DECOMPRESSION` at `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0132_0`. Accepts [enabling it](#feature-negotiation-and-table-fill) at any time after device creation.
2. Answers `D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT` for every node with the implementation that backs that node's decompression queues (see [Capability](#capability)). Reports `D3D12DDI_DECOMPRESSION_IMPLEMENTATION_DEDICATED_HARDWARE` only if dedicated hardware runs them, and `D3D12DDI_DECOMPRESSION_IMPLEMENTATION_FALLBACK` rather than `D3D12DDI_DECOMPRESSION_IMPLEMENTATION_COMPUTE` if they run generic compute shaders (see [Checking support](#checking-support)).
3. Accepts `D3D12DDI_COMMAND_QUEUE_FLAG_0132_DECOMPRESSION` in recorder creation, and in queue and list creation on nodes that report support. Binds the decompression table to every decompression list.
4. Fills every entry of `D3D12DDI_COMMAND_LIST_FUNCS_DECOMPRESSION_0132`, with timestamp support in `pfnEndQuery` and `pfnResolveQueryData`.
5. Supports clock calibration for the GPU contexts that back decompression queues, in the same clock as its decompression timestamps, so that `GetTimestampFrequency` and `GetClockCalibration` succeed.
6. Exposes at least one metacommand whose definition allows decompression queues, and reports its support for decompression queues as that definition specifies.
7. If it supports native fences or implicit multi-GPU, implements `pfnSignalFence` and `pfnWaitForFence` on decompression queues.
8. If it supports `D3D12DDI_FEATURE_0121_USER_DEFINED_ANNOTATION`, accepts decompression queue and command-list handles in that feature's entries.
9. Doesn't report `0x100` in `D3D12DDICAPS_TYPE_0022_CPU_PAGE_TABLE_FALSE_POSITIVES` or in `SupportedQueueFlagsForGlobalRealtimeQueues` (`D3D12DDICAPS_TYPE_0023_UMD_BASED_COMMAND_QUEUE_PRIORITY`).

### Future revisions

New `ID3D12DecompressionCommandList` methods need a new command-list table revision (`D3D12DDI_COMMAND_LIST_FUNCS_DECOMPRESSION_0xxx`) and a new feature version.

A later revision can enable fence barriers, usermode submission, the hardware-scheduling extended log or UMD-based global-realtime priority on decompression queues through their existing capabilities, without new capability types. The runtime will query those capabilities with `QueueType = 0x100`, or honor `0x100` in `SupportedQueueFlagsForGlobalRealtimeQueues`, only for drivers that report that revision.
