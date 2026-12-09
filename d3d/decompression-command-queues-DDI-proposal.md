This spec proposes the user-mode driver (UMD) DDI behind decompression command queues and lists. 

The design reuses existing DDIs wherever their semantics already fit. It adds only what a driver needs to advertise decompression support, recognize decompression objects at creation, and record the `ID3D12DecompressionCommandList` method set.

### Section 1 Summary

| Item | Definition | Value |
|---|---|---|
| DDI build revision | `D3D12DDI_BUILD_VERSION_0132`, `D3D12DDI_SUPPORTED_0132` | 132 |
| Extended feature | `D3D12DDI_FEATURE_0132_DECOMPRESSION` | 33 |
| Feature version | `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0` | 1 |
| Capability | `D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT` (`D3D12DDICAPS_DECOMPRESSION_SUPPORT_DATA_0132`) | 1119 |
| Queue flag | `D3D12DDI_COMMAND_QUEUE_FLAG_0132_DECOMPRESSION` | `0x100` |
| Command-list table | `D3D12DDI_TABLE_TYPE_0132_COMMAND_LIST_DECOMPRESSION` (`D3D12DDI_COMMAND_LIST_FUNCS_DECOMPRESSION_0132`) | 51 |

Not added, by design:

- **A `D3D12DDI_COMMAND_LIST_TYPE` value.** Decompression lists use `D3D12DDI_COMMAND_LIST_TYPE_DIRECT` and are identified by their queue flag, as compute, copy and video lists already are.
- **New create/destroy DDIs.** Queues, allocators and lists are created through the existing core DDIs (Section 6).
- **A decompression command-queue table.** Decompression queues use the core `D3D12DDI_TABLE_TYPE_COMMAND_QUEUE_3D` table (Section 7).
- **Fence-barrier, usermode-submission, hardware-scheduling extended-log or global-realtime-priority support** for decompression queues (Section 12).
- **Tile-mapping support** for decompression queues. The runtime rejects `UpdateTileMappings` and `CopyTileMappings` on them (Section 7).

### Section 2 Versioning

- A driver that implements this DDI reports `D3D12DDI_SUPPORTED_0132` or later from `pfnGetSupportedVersions`. The prototype maps it to the runtime's `e_DDI_12_8_0132` (`D3D12_DRIVER_DDI_VERSION_3_1`).
- The runtime will accept `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0` only from DDI 0132 on.
- The two build-version defines are untagged, so retail headers contain an empty revision 132 (revision 127 is already empty). Section 9 covers the rest of the gating.

### Section 3 Capability

```c
// D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT
typedef struct D3D12DDICAPS_DECOMPRESSION_SUPPORT_DATA_0132
{
    UINT NodeMask;  // in
    BOOL Supported; // out
} D3D12DDICAPS_DECOMPRESSION_SUPPORT_DATA_0132;
```

- The runtime calls `pfnGetCaps` with `Type = D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT`, `pInfo = NULL` and `pData` pointing to this struct, once per DDI node. `NodeMask` has exactly one bit set, for that node (`1u << DDINode`), as in the per-queue-type caps of revisions 0123, 0126 and 0128.
- The driver sets `Supported = TRUE` if that node can create decompression queues and execute decompression command lists.
- The runtime queries it once, right after enabling the feature on first use (Section 4), and caches the per-node results, as `CacheVideoCaps` does for video. If the driver does not report the feature, or enabling it fails, decompression is unsupported on every node.
- D3 sets `D3D12_FEATURE_DATA_DECOMPRESSION::Supported` to TRUE if any node reports support.

### Section 4 Feature negotiation and table fill

Decompression is an extended feature, negotiated through the existing `D3D12DDI_TABLE_TYPE_0096_EXTENDED_FEATURES` table:

1. **`pfnGetSupportedExtendedFeatures`.** The runtime passes `HighestAllowedFeatureNumber = D3D12DDI_FEATURE_0096_MAX` (33 in Preview runtimes, 32 in retail). The driver lists `D3D12DDI_FEATURE_0132_DECOMPRESSION` only if it is within that limit.
2. **`pfnGetSupportedExtendedFeatureVersions`.** The driver reports `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0`. The runtime picks the highest version valid for the negotiated DDI version.
3. **`pfnEnableExtendedFeature`** with `D3D12DDI_FEATURE_0132_DECOMPRESSION` and the chosen version. The feature defines no callbacks table, so `pfnSetExtendedFeatureCallbacks` is not called for it.
4. **`pfnFillDDITable`** for `D3D12DDI_TABLE_TYPE_0132_COMMAND_LIST_DECOMPRESSION`. The table belongs to the feature (`DEFINE_TABLE_FEATURE_MAP`), so it is filled only when the feature is enabled. The runtime will treat it as a command-list table, so the fill receives a non-null `hRTTable`, as the 3D and video command-list tables do.

Steps 1–2 run at device creation. The feature is delay-loaded: steps 3–4, then the caps query (Section 3), run once on first decompression use, meaning the first `CheckFeatureSupport(D3D12_FEATURE_DECOMPRESSION)` or the first decompression queue, allocator or list creation. A device that never uses decompression never enables it, so the driver sees the enable at any time after device creation, or not at all.

### Section 5 Command-list table binding

- While handling `pfnCreateCommandList` for a decompression list, the driver binds the decompression table to the list by calling `pfnSetCommandListDDITableCb(hRTCommandList, hRTTable)` with the `hRTTable` it received when the table was filled. The 3D and video command-list tables already use this mechanism.
- If the driver does not bind a table, the runtime reports a driver error and uses stub DDIs (existing behaviour in `CommandList12.cpp`).
- The runtime will keep stub tables for closed and removed decompression lists, as it does for other list types, so those calls never reach the driver.

### Section 6 Object creation

All creation uses existing core DDIs. A decompression object is identified by `QueueFlags = D3D12DDI_COMMAND_QUEUE_FLAG_0132_DECOMPRESSION`.

| API | DDI | Decompression-specific arguments |
|---|---|---|
| `CreateCommandQueue`, `CreateCommandQueue1` | `pfnCreateCommandQueue` (`D3D12DDIARG_CREATECOMMANDQUEUE_0050`) | `QueueFlags = 0x100` |
| `CreateCommandAllocator` | `pfnCreateCommandPool` (`D3D12DDIARG_CREATE_COMMAND_POOL_0040`) and `pfnCreateCommandRecorder` (`D3D12DDIARG_CREATE_COMMAND_RECORDER_0040`) | Recorder `QueueFlags = 0x100`; the pool has no queue flags |
| `CreateCommandList`, `CreateCommandList1` | `pfnCreateCommandList` (`D3D12DDIARG_CREATE_COMMAND_LIST_0040`) | `Type = D3D12DDI_COMMAND_LIST_TYPE_DIRECT`, `QueueFlags = 0x100` |
| `ID3D12DecompressionCommandList::Reset` | `pfnResetCommandList` in table 51 (`D3D12DDIARG_RESETCOMMANDLIST_0040`) | `hDrvCommandRecorder` is a decompression recorder |

- `QueueFlags` is exactly `0x100`; it is never combined with other queue flags.
- There are no decompression bundles.
- The destroy, pool-reset and recorder-targeting DDIs are unchanged.
- Existing API validation that list, allocator and queue types match applies unchanged.

### Section 7 Command queue

Decompression queues use the core queue table, `D3D12DDI_TABLE_TYPE_COMMAND_QUEUE_3D` (`D3D12DDI_COMMAND_QUEUE_FUNCS_CORE_0001`), which direct, compute, copy and execute-tile-mappings queues already share.

| Entry | On a decompression queue |
|---|---|
| `pfnExecuteCommandLists` | Submits decompression command lists. |
| `pfnSignalFence`, `pfnWaitForFence` | Called only for native fences or on implicit multi-GPU devices, as for other queues. Otherwise the runtime uses kernel synchronization objects (`D3DKMTSignalSynchronizationObjectFromGpu2`, `D3DKMTWaitForSynchronizationObjectFromGpu`, or `D3DKMTSubmitWaitForSyncObjectsToHwQueue` on hardware queues). Cross-accelerator fence sync (T11) therefore needs no new UMD DDI. |
| `pfnUpdateTileMappings`, `pfnCopyTileMappings` | Never called. The runtime rejects tile-mapping calls on decompression queues, so drivers need not support tile mappings on them. |

Fence barriers stay unsupported on decompression queues (§ 3.2).

### Section 8 Command-list table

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

Every entry reuses an existing PFN type with unchanged semantics, so drivers can reuse their 3D-table implementations. Drivers must fill every entry; the runtime does not check for null entries.

| `ID3D12DecompressionCommandList` method | DDI |
|---|---|
| `Close` | `pfnCloseCommandList` |
| `Reset` | `pfnResetCommandList` |
| `BeginQuery` | `pfnBeginQuery`. Not reached today: decompression lists allow only timestamp queries, which are end-only, so the runtime rejects `BeginQuery` first. Kept so a future query type needs no new table revision; a no-op implementation is acceptable. |
| `EndQuery` | `pfnEndQuery` (timestamps only) |
| `ResolveQueryData` | `pfnResolveQueryData` (timestamps only) |
| `SetMarker`, `BeginEvent`, `EndEvent` | No entry in this table. In `D3D12_USER_DEFINED_ANNOTATION_MODE_DRIVER_RETAIL` the runtime calls the `D3D12DDI_TABLE_TYPE_0121_USER_DEFINED_ANNOTATION` entries (`pfnCommandListSetMarker`, `pfnCommandListBeginEvent`, `pfnCommandListEndEvent`), so drivers that support that mode must accept decompression list handles there. Otherwise the runtime only logs them (ETW). |
| `InitializeMetaCommand` | `pfnInitializeMetaCommand` |
| `ExecuteMetaCommand` | `pfnExecuteMetaCommand` |

The API's `SetMarker` does not reach `pfnSetMarker`; the runtime uses that entry for its own API-sequence markers, as in the 3D table.

**Excluded:** draw and dispatch, copies, barriers, root signatures and descriptors, clears, resolves, predication, render passes, ray tracing, work graphs, video operations, and `pfnWriteBufferImmediate` (the runtime injects auto-breadcrumbs only on direct and compute lists).

**Metacommands.** The device-level `pfnEnumerateMetaCommands`, `pfnEnumerateMetaCommandParameters` and `pfnCreateMetaCommand` are unchanged. A metacommand that can run on decompression queues says so in its own query data; for Zstd, that is `ZSTD_META_COMMAND_FLAGS_SUPPORTS_DECOMPRESSION_QUEUE` (`0x4`). The runtime cannot check this, so callers must (for DirectStorage, § 4.3).

### Section 9 Gating and tiers

- The build-version defines and the internal `D3D12DDI_TABLE_TYPE` entry are untagged. Everything else is tagged `decompressionqueue`, a Preview tag (`D3D_HSPLIT_TAGS_PREVIEW` in `src/cmakelists.txt`). The matching C++ gate is `DIRECT3D_DECOMPRESSION_QUEUE` (`gen_d3d12constants.dat`).
- The internal enum reserves table type 51 in every tier, so `D3D12DDI_TABLE_TYPE_MAX` is 52 everywhere. The external (WDK) enum entry is tagged.
- `D3D12DDI_FEATURE_0096_MAX` is 33 in Preview and 32 in retail. A retail runtime passes 32 as `HighestAllowedFeatureNumber`, so a driver must not report feature 33 to it.
- Revision 132, feature 33, caps 1119, flag `0x100` and table 51 were the next free values on `main` when prototyped. They may move if other features claim them first.

### Section 10 Driver requirements

A driver that supports decompression queues:

1. Reports `D3D12DDI_SUPPORTED_0132` or later, and reports `D3D12DDI_FEATURE_0132_DECOMPRESSION` at `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0`. Accepts enabling it at any time after device creation, as for video (Section 4).
2. Answers `D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT` for every node.
3. On supported nodes, accepts `D3D12DDI_COMMAND_QUEUE_FLAG_0132_DECOMPRESSION` in queue, recorder and list creation, and binds the decompression table to every decompression list.
4. Fills every entry of `D3D12DDI_COMMAND_LIST_FUNCS_DECOMPRESSION_0132`.
5. Exposes at least one metacommand that supports decompression queues (for Zstd, one that sets `ZSTD_META_COMMAND_FLAGS_SUPPORTS_DECOMPRESSION_QUEUE`).
6. If it supports native fences, implements `pfnSignalFence` and `pfnWaitForFence` on decompression queues.
7. Exposes the decompression engine to the kernel: `DXGK_ENGINE_TYPE_DECOMPRESSION` after D4, `DXGK_ENGINE_TYPE_OTHER` until then (**[MCDM-Decompression-D3D12]**).
8. Until the runtime accepts it, does not report `0x100` in `D3D12DDICAPS_TYPE_0022_CPU_PAGE_TABLE_FALSE_POSITIVES` or in `SupportedQueueFlagsForGlobalRealtimeQueues` (`D3D12DDICAPS_TYPE_0023_UMD_BASED_COMMAND_QUEUE_PRIORITY`). Today's runtime checks both against masks that exclude `0x100`, and fails device creation with `DXGI_ERROR_DRIVER_INTERNAL_ERROR`.
