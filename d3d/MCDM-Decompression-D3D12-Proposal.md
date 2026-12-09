# Proposal: D3D12 Runtime Support for Decompression Command Queues and Lists

---

## 1. Summary

This proposal will add the D3D12 runtime surface needed to create and use dedicated decompression accelerators through the metacommand path described in **[MCDM-Decompression-D3D12]**.

Planned changes:

1. Add the public command-list type `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION`.
2. Add a dedicated command-list interface `ID3D12DecompressionCommandList`.
3. Add a capability query `D3D12_FEATURE_DECOMPRESSION` / `D3D12_FEATURE_DATA_DECOMPRESSION`.
4. Extend the runtime create/validation paths so the new type flows through the create APIs (gated on the driver-reported capability) instead of being rejected with `E_INVALIDARG`.
5. Extend shared barrier validation, the debug layer, and the auto-unit tests to stay complete for the new type.
6. Implement the downstream DirectStorage consumption changes required to use the new surface, tracked as separate Deliverables D7/D8 (§ 4); these are not part of the D3D12 set of changes.

The D3D12-runtime set of changes described in § 3 is D3D12-runtime-only (Deliverable D1): it does not touch the WDK DDI header, DxgKrnl, or DXCore (those are separate work items — see § 7). The proposed WDK DDI (Deliverable D2) is specified in Appendix B. Since no driver advertises the capability, `CheckFeatureSupport(D3D12_FEATURE_DECOMPRESSION)` will report `Supported = FALSE` and all decompression create paths will fail with `E_INVALIDARG`.

---

## 2. Motivation

**[ds-multiadapter-support]** requires DirectStorage to offload decompression onto a separate decompression accelerator so the primary GPU is freed for rendering. Its V1 scope uses an explicit `DecompressionDevice` for Zstd metacommand decompression on a separate accelerator, which requires a D3D12 device on that accelerator to create a queue/list of a decompression type and record metacommand work.

**[MCDM-Decompression-D3D12]** formalizes the driver-model side and calls for the new `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION`, cross-accelerator fence synchronization, and metacommand-based dispatch. The D3D12 runtime currently rejects any decompression command-list type.

---

## 3. Proposed changes

### 3.1 Public API surface — `src/published/gen_d3d12.idl`

The set of changes will add:

- `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION = 7` in `D3D12_COMMAND_LIST_TYPE`, and bump `D3D12_COMMAND_LIST_TYPE_MAX_VALID` from `7` to `8`.
- `D3D12_COMMAND_LIST_SUPPORT_FLAG_DECOMPRESSION = 1 << D3D12_COMMAND_LIST_TYPE_DECOMPRESSION` in `D3D12_COMMAND_LIST_SUPPORT_FLAGS`.
- `D3D12_FEATURE_DECOMPRESSION = 92` in `D3D12_FEATURE`.
- `D3D12_FEATURE_DATA_DECOMPRESSION { [annotation("_Out_")] BOOL Supported; }`.
- `interface ID3D12DecompressionCommandList : ID3D12CommandList` exposing only `Close`, `Reset`, `BeginQuery`, `EndQuery`, `ResolveQueryData`, `SetMarker`, `BeginEvent`, `EndEvent`, `InitializeMetaCommand`, `ExecuteMetaCommand`.

### 3.2 Runtime validation and creation — `src/D3DCore/LowFreq/Device.cpp`

The set of changes will:

- **Fence-barriers init loop:** force `D3D12_FENCE_BARRIERS_TIER_NOT_SUPPORTED` for `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION`, since there is no fence-barriers DDI contract for decompression yet; callers fall back to existing fence APIs.
- **`IsCommandListAllowedInMCDMGenericDevice`:** add a branch that calls `CheckFeatureSupport(D3D12_FEATURE_DECOMPRESSION, ...)` and returns `true` only when `Supported == TRUE`, else reports `D3D12_MESSAGE_ID_GENERIC_DEVICE_OPERATION_UNSUPPORTED` and returns `false`.
- **`CreateCommandQueue1`, `CreateCommandAllocator`, `CreateCommandListImpl`:** each will add an `if (Type == D3D12_COMMAND_LIST_TYPE_DECOMPRESSION)` capability re-probe that throws `E_INVALIDARG` when unsupported, before the existing per-type dispatch. `CreateCommandAllocator` additionally adds a `case D3D12_COMMAND_LIST_TYPE_DECOMPRESSION:` arm to its type switch that reuses the same recorder/pool plumbing as a graphics-only allocator.
- **`CheckFeatureSupport`:** add a `case D3D12_FEATURE_DECOMPRESSION:` arm that validates the struct size and sets `Supported = FALSE` (the runtime does not yet consume the driver DDI capability proposed in Appendix B.3). This is the single place a real capability will later be wired through.

### 3.3 Supporting runtime plumbing

- **`src/D3DCore/LowFreq/CommandList12.cpp`** — the two per-type query helpers will add a `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION` case returning timestamp-only support (`1 << D3D12_QUERY_TYPE_TIMESTAMP` / `1 << D3D12_QUERY_HEAP_TYPE_TIMESTAMP`), with `MAX_VALID == 8` static asserts. This backs the `BeginQuery`/`EndQuery`/`ResolveQueryData` methods on the interface; per **[MCDM-Decompression-D3D12]**, codec-specific timing is the metacommand's responsibility.
- **`src/D3DCore/LowFreq/CommandAllocator.cpp`** — the support-flag switch will map decompression to `D3D12_COMMAND_LIST_SUPPORT_FLAG_DECOMPRESSION`.
- **`src/D3DCore/LowFreq/CommandQueue.cpp`** — the debug-name switch will print `"Decompression"`.
- **`src/D3DCore/Inc/CommandList12.hpp`** — `GetCommandListApiSubsetFromType` will map decompression to `CommandListApiSubset::None`, so no graphics/video method traits validate against it.
- **`src/D3DCore/HighFreq/CommandList12_hf.cpp`** — one `MAX_VALID == 8` static assert bump.

### 3.4 Debug layer — `src/D3DSDKLayers/VCommandList12.hpp`

The set of changes will add a no-op `SyncBitsExpander<D3D12_COMMAND_LIST_TYPE_DECOMPRESSION>` specialization (so the templated `CombineSyncsImpl` path stays compilable) and a `case D3D12_COMMAND_LIST_TYPE_DECOMPRESSION:` arm in the sync-combining switch that asserts. `ID3D12DecompressionCommandList` does not expose the enhanced barrier API (`Barrier`) or legacy `ResourceBarrier` — it derives only from `ID3D12CommandList` — so barrier calls are unreachable at the interface level. The debug-layer arm is defense-in-depth for that unreachable path. (Note: the enhanced-barrier compatibility helpers in `SharedValidation.hpp` (§ 3.5) are permissive for this type, so they are not themselves the rejecting gate; see the open item in § 8.)

### 3.5 Shared validation — `src/Common/Inc/SharedValidation.hpp`

The set of changes will add decompression arms to both enhanced-barrier compatibility helpers (`CommandListTypeCompatibleAccess`/`Sync`), consumed only by `CEnhancedBarrierValidator` (§ 8). Because these helpers are the enhanced-barrier validation gate — not a permissive queue-level sync mask — the decompression arms should return `D3D12_BARRIER_ACCESS_NO_ACCESS` and `D3D12_BARRIER_SYNC_NONE`, so any barrier bits on a decompression list are reported as incompatible. This matches the interface, which does not expose the barrier APIs (§ 3.4), and makes the debug-layer `assert(false)` genuinely unreachable. (The current branch instead returns permissive bits — `UAV | SRV | GLOBAL | NO_ACCESS` and `ALL | SPLIT` — which is the discrepancy tracked in § 8.)

### 3.6 Tests — `src/AutoUnitTests/*`

- **`CommandAllocation.cpp`** — add `CComPtr<ID3D12DecompressionCommandList>` and a QI branch in the generic reset and close helpers (calling `Reset` / `Close`), bump two `MAX_VALID == 8` asserts, and extend the failure message to include "Decompression."
- **`BasicAPI.cpp`** — update the sentinel to `MAX_VALID == D3D12_COMMAND_LIST_TYPE_DECOMPRESSION + 1`.

---

## 4. DirectStorage consumption changes

None of these DirectStorage changes are implemented yet.

Today, DirectStorage runs Zstd/GDeflate GPU decompression through metacommands on a compute (or direct) queue. The relevant creation site is `PerDeviceCommandQueues` in `Src/dstoragecore/lib/PerDeviceQueues.h`, which creates the per-codec decompression queues with:

```cpp
auto computeQueueType = computeQueueEnabled ? D3D12_COMMAND_LIST_TYPE_COMPUTE
                                            : D3D12_COMMAND_LIST_TYPE_DIRECT;
...
m_computeQueueZstd = device.CreateCommandQueue(computeQueueType, creatorId, ...);
```

The metacommand record/execute path already matches the new interface's method set — `ZstdMetaCommandDecompressorInstance` in `Src/dstoragecore/lib/GpuDecompression/ZstdMetaCommandDecompressor.cpp` calls `commandList.InitializeMetaCommand(...)` and `commandList.ExecuteMetaCommand(...)`, both of which exist on `ID3D12DecompressionCommandList`.

### 4.1 Capability probe and queue-type selection

**(a) `gpu::DeviceOptions` — add a decompression-support flag.** The options struct in `Src/dstoragecore/lib/Gpu.h` already carries per-codec capability booleans (`SupportsZstdGpuDecompression`, etc.); add a sibling `SupportsDecompressionQueue` sourced from `D3D12_FEATURE_DECOMPRESSION.Supported`.

**(b) `gpu::Device` — add the probe helper.** Add a `SupportsDecompressionQueue()` helper that calls `CheckFeatureSupport(D3D12_FEATURE_DECOMPRESSION, ...)` and returns the reported `Supported` flag, mirroring the existing `CheckFeatureSupport(D3D12_FEATURE_QUERY_META_COMMAND, ...)` usage on the Zstd `Query` path. It must degrade to `false` (not throw) when the call fails, since a runtime that predates the feature returns `E_INVALIDARG` for the unknown enum. See Appendix A.1.

**(c) `PerDeviceCommandQueues` — select the decompression queue type.** In `Src/dstoragecore/lib/PerDeviceQueues.h`, the per-codec queues are created with `computeQueueType`. Select `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION` for the codec queues when `SupportsDecompressionQueue` is set, otherwise keep the existing `computeQueueType`. See Appendix A.2.

Because `SupportsDecompressionQueue` is `false` on every current adapter (the runtime reports `Supported = FALSE` per § 3.2), this selection is inert today — the codec queues keep their existing `COMPUTE`/`DIRECT` type until a driver ships the capability. Whether GDeflate also moves to the decompression queue is gated by codec support; **[ds-multiadapter-support]** V1 is Zstd-only, so GDeflate can be left on `computeQueueType`.

### 4.2 Command list / allocator type propagation

The decompression command list/allocator type is not chosen at the recording site — it is derived from the queue. The full chain is:

1. `PerDeviceCommandQueues` (`PerDeviceQueues.h`) creates the per-codec queue with a `D3D12_COMMAND_LIST_TYPE` (today `COMPUTE`/`DIRECT`).
2. `GpuDecompressionQueue` (`GpuDecompression/GpuDecompressionQueue.*`) is handed that queue via `PerDeviceCommandQueues::GetDecompressionCommandQueue(format)`.
3. `GpuDecompressionBatch::GpuDecompressionBatch(...)` (`GpuDecompression/GpuDecompressionBatch.cpp:15`) derives the list type directly from the queue via `decompressionQueue.GetType()` and passes it to `CreateClosedCommandList` and `CreateCommandAllocator` for the decompression command list, gacl command list, and both allocators.

Because the type flows from `decompressionQueue.GetType()`, changing only the queue type in `PerDeviceQueues.h` (§ 4.1) automatically propagates to the batch's decompression command list, gacl command list, and both allocators. No edit is required in `GpuDecompressionBatch` for the type to change. (The separate `m_copyCmdList` / `m_copyCmdAllocator` use `copyCmdListType` and are unaffected.)

**`gpu::CommandList` interface hardcoding.** The abstraction in `Gpu.h` cannot currently hold a decompression list:

- `class CommandList` stores `com_ptr<ID3D12GraphicsCommandList4> m_commandList;` (`Gpu.h:635`).
- `Device::CreateCommandList` (`Gpu.h:1091`) and `Device::CreateClosedCommandList` (`Gpu.h:1105`) both create the list as `IID_PPV_ARGS(com_ptr<ID3D12GraphicsCommandList>)` and the `CommandList` constructor further `.as<ID3D12GraphicsCommandList4>()` it (`Gpu.h:640-641`).

Since `ID3D12DecompressionCommandList` derives only from `ID3D12CommandList` (not `ID3D12GraphicsCommandList`), these `CreateCommandList1(..., IID_PPV_ARGS(ID3D12GraphicsCommandList))` calls will fail with `E_NOINTERFACE` for a `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION` list. Therefore, on the decompression path:

- Add a decompression-capable code path in `Gpu.h` that requests `ID3D12DecompressionCommandList` (via `CreateCommandList1`) instead of `ID3D12GraphicsCommandList`, and route the metacommand-only calls (`InitializeMetaCommand`, `ExecuteMetaCommand`, `Close`, `Reset`) through that interface. These four methods exist on `ID3D12DecompressionCommandList`, so the `GpuDecompressionBatch` recording sequence (`m_commandList.Reset(...)` at `GpuDecompressionBatch.cpp:265`, `InitializeMetaCommand`/`ExecuteMetaCommand` via the decompressor, `Close`) needs no logic change — only the underlying interface.

The lowest-churn approach keeps `gpu::CommandList` as the single wrapper but lets it hold either interface via the common `ID3D12CommandList` base, plus a metacommand-capable pointer, and branches on the type in `Device::CreateClosedCommandList` (`Gpu.h:1105`) to request `ID3D12DecompressionCommandList`. See Appendix A.3. The graphics-only methods on `gpu::CommandList` (draw/dispatch/barrier/root signature/etc.) are never called on the decompression path — the Zstd decompressor only records metacommands — so they need no functional change.

**Submission and synchronization paths are already type-safe.** Once D7-T3 gives `gpu::CommandList` a valid decompression interface, the queue-side code needs no logic change:

- `CommandQueue::Execute` (`Gpu.h:958-962`) upcasts to `ID3D12CommandList* commandLists[] = { commandList.Inner() }` and calls `ExecuteCommandLists`. `ID3D12CommandList` is the common base of both `ID3D12GraphicsCommandList4` and `ID3D12DecompressionCommandList`, so the submission call is interface-safe — the only prerequisite is that `CommandList::Inner()` (`Gpu.h:645`) yield a valid pointer for the decompression list, which D7-T3 provides. (If `Inner()` keeps returning `ID3D12GraphicsCommandList4*`, that accessor must additionally expose the `ID3D12CommandList*` base for the decompression variant.)
- `CommandQueue::Signal` / `CommandQueue::Wait` (`Gpu.h:964-972`) operate on `ID3D12Fence` and are entirely command-list-type-agnostic. They already provide the cross-accelerator fence synchronization that **[MCDM-Decompression-D3D12]** item 4 and **[ds-multiadapter-support]** V1 require, with no change.

### 4.3 Explicit `DecompressionDevice` selection (V1, per [ds-multiadapter-support])

The full **[ds-multiadapter-support]** V1 behavior (explicit `DecompressionDevice`, separate accelerator, cross-adapter resources/fences) is out of scope for this proposal's D3D12 work and is tracked as its own Deliverable (§ 7, D8). When implemented it will additionally require:

- **`Src/dstoragecore/lib/Factory.*` / queue-creation API** — accept an explicit `DecompressionDevice` and validate it against the DXCore decompression accelerator list and the required D3D12 caps (GPU upload heaps, the Zstd metacommand, cross-adapter resources and fences, and a queue type accepted by the Zstd metacommand), per **[ds-multiadapter-support]** V1 scope.
- **Cross-adapter synchronization** — `ID3D12CommandQueue::Signal` a shared `ID3D12Fence` on the decompression device's queue and `ID3D12CommandQueue::Wait` on it from the destination GPU's queue, using shared cross-adapter fences/resources. This exercises **[MCDM-Decompression-D3D12]** item 4 and depends on the fence-barriers behavior in § 3.2.
- **Selection rules from [ds-multiadapter-support]** — null `DecompressionDevice` → CPU decompression; same-LUID as `Device` → destination GPU decompression; other GPUs → currently unsupported (custom error). Only Zstd metacommand is supported in V1; GDeflate is not.

### 4.4 What does not change in DirectStorage

- The metacommand structs and GUIDs (`ZstdMetaCommandDecompressor.cpp`, `MetaCommandGuids.*`) are unaffected — decompression still dispatches via `ExecuteMetaCommand`.
- CPU decompression and the HLSL shader fallback paths are unchanged.
- Uncompressed requests and system-memory-destination requests keep their existing paths, per **[ds-multiadapter-support]**.

---

## 5. Non-goals / out of scope

The following are separate work items and are not in the D3D12 set of changes:

- The WDK DDI (Deliverable D2), proposed in Appendix B: the `D3D12DDI_TABLE_TYPE_0132_COMMAND_LIST_DECOMPRESSION` command-list table, a decompression queue flag and a capability. It adds no create/destroy entry points.
- `DXGK_ENGINE_TYPE_DECOMPRESSION` (DxgKrnl). **[MCDM-Decompression-D3D12]** permits `DXGK_ENGINE_TYPE_OTHER` in the interim; the `TrackedWorkload.cpp` in this set of changes therefore needs no change.
- DXCore additions per **[MCDM-Decompression-D3D12]** items 1–2: `DXCORE_ADAPTER_ATTRIBUTE_D3D12_GENERIC_DECOMPRESSION`, `DXCORE_HARDWARE_TYPE_ATTRIBUTE_DECOMPRESSION_ACCELERATOR`, `DXCoreWorkload::Decompression`, `DXCoreHardwareTypeFilterFlags::DecompressionAccelerator`.
- HLK / WHCK conformance tests (DirectStorage-owned per **[MCDM-Decompression-D3D12]**).

---

## 6. Testing plan

### 6.1 Available now — negative and structural

- **T1 — Capability default.** `CheckFeatureSupport(D3D12_FEATURE_DECOMPRESSION)` returns `Supported = FALSE` on all current adapters; wrong `FeatureSupportDataSize` returns `E_INVALIDARG`.
- **T2 — Create rejection.** `CreateCommandQueue`, `CreateCommandAllocator`, and `CreateCommandList` with `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION` fail with `E_INVALIDARG` while `Supported = FALSE`.
- **T3 — Core-device denial.** Decompression is denied on a core MCDM device.
- **T4 — Enum-range coverage.** `BasicAPI.cpp` sweeps (bounded by `MAX_VALID`) walk the new value and still reject out-of-range values.
- **T5 — Generic reset/close fan-out.** `CommandAllocation.cpp` QI coverage for `ID3D12DecompressionCommandList` (added by the D1 set of changes) exercises `Reset`/`Close`.
- **T6 — Interface lockdown.** `ID3D12DecompressionCommandList` QIs succeed and does not QI to `ID3D12GraphicsCommandList`.
- **T7 — Debug-layer completeness.** With the debug layer enabled, no coverage gaps for the new value in the sync-combining switch / `SyncBitsExpander`.
- **T8 — Query support.** Timestamp queries accepted; non-timestamp query types rejected on a decompression list.

### 6.2 Requires a decompression implementation (`Supported = TRUE`)

Run against the WARP decompression implementation (T18/D9), the software-emulated capability (T16), or real hardware.

- **T9 — Positive create paths.** Queue/allocator/list creation succeeds.
- **T10 — Metacommand record/execute.** `InitializeMetaCommand` / `ExecuteMetaCommand` record and submit on a decompression queue.
- **T11 — Cross-accelerator fence sync.** `ID3D12CommandQueue::Signal` a shared `ID3D12Fence` on the decompression queue, `ID3D12CommandQueue::Wait` on it from a consumer queue (**[MCDM-Decompression-D3D12]** item 4), including cross-adapter shared fences per **[ds-multiadapter-support]** V1.
- **T12 — Barrier rejection.** `ID3D12DecompressionCommandList` exposes no `Barrier`/`ResourceBarrier` method (primary gate); additionally, once the §3.5 fix lands, the enhanced-barrier validator reports decompression barrier bits as incompatible (defense-in-depth).
- **T13 — Timestamp resolve.** `BeginQuery`/`EndQuery`/`ResolveQueryData` produce valid timestamps.
- **T14 — DirectStorage V1 integration.** Zstd metacommand decompression on an explicit `DecompressionDevice` per **[ds-multiadapter-support]** V1 (separate accelerator, cross-adapter resources, GPU upload heaps on the decompression device).

### 6.3 Test infrastructure

- **T15 — Test device (WARP).** Run the hardware-independent tests on a WARP device via the existing `gpu::Device::CreateWarpDevice()` path, so CI needs no discrete GPU or decompression accelerator. WARP hosts T1–T8 directly. Until the decompression queue-type/feature work in T18 lands, WARP does not yet report `D3D12_FEATURE_DECOMPRESSION`, so for T9–T13 it must be paired with either T16 (plumbing only) or T18 (full decompression path).
- **T16 — Software-emulated capability.** To run T9–T13 without hardware, force `D3D12_FEATURE_DATA_DECOMPRESSION.Supported = TRUE` via a test-only override in `CheckFeatureSupport` (debug hook / velocity key / environment variable). This gets the positive create paths past the capability gate and validates the runtime create, QI, and query-support plumbing. It does not validate real decompression output: with no DDI table behind the list, `ExecuteMetaCommand` correctness (T10) is covered instead by the WARP decompression implementation (T18).
- **T17 — CI wiring.** Confirm `BasicAPI.cpp` and `CommandAllocation.cpp` are discovered and run in the pipeline (currently build-verified only).
- **T18 — WARP decompression implementation.** WARP already implements a working CPU Zstd decompression metacommand (`GUID_MetaCommand_ZSTD_Decompression` in `src/warp/warp10/UMDriver`, with real `ZSTD_decompressStream` execution, create/init, query, and command-list/queue playback, under `DX_REDIST_BUILD`). Two gaps remain: (1) the metacommand query advertises only `SUPPORTS_COMPUTE_QUEUE` (`Adapter.cpp`), so it must also set the already-defined `ZSTD_META_COMMAND_FLAGS_SUPPORTS_DECOMPRESSION_QUEUE` flag; and (2) WARP must implement the decompression DDI (Appendix B), including the `D3D12DDI_TABLE_TYPE_0132_COMMAND_LIST_DECOMPRESSION` table, and `D3D12_FEATURE_DECOMPRESSION` support once D2 defines them, routing recorded work to the existing `ExecuteZstdDecompression` path. With those in place WARP legitimately reports `D3D12_FEATURE_DATA_DECOMPRESSION.Supported = TRUE` (software support, not dedicated hardware) and exercises the genuine DDI path end-to-end — unlike the T16 override — so `ExecuteMetaCommand` (T10) and timestamp resolve (T13) run against a real decompression implementation without hardware. Scheduled as Deliverable D9.

---

## 7. Work schedule

### Deliverable D1 — D3D12 runtime support for decompression command queues/lists (the § 3 set of changes)

| # | Task | Area / Files | Est. | Depends on |
|---|------|--------------|------|-----------|
| D1-T1 | Add public IDL surface (type, MAX_VALID, support flag, feature, feature-data, interface) | `src/published/gen_d3d12.idl` | 1d | — |
| D1-T2 | Shared enhanced-barrier arms — reject decompression (`NO_ACCESS` / `SYNC_NONE`); see § 8 | `src/Common/Inc/SharedValidation.hpp` | 0.5d | D1-T1 |
| D1-T3 | Runtime gates + fence-barriers branch + `CheckFeatureSupport` arm | `src/D3DCore/LowFreq/Device.cpp` | 2d | D1-T1 |
| D1-T4 | Per-type timestamp query support + asserts | `src/D3DCore/LowFreq/CommandList12.cpp` | 0.5d | D1-T1 |
| D1-T5 | Allocator support-flag mapping | `src/D3DCore/LowFreq/CommandAllocator.cpp` | 0.25d | D1-T1 |
| D1-T6 | Queue debug-name arm | `src/D3DCore/LowFreq/CommandQueue.cpp` | 0.25d | D1-T1 |
| D1-T7 | API-subset classification (`None`) | `src/D3DCore/Inc/CommandList12.hpp` | 0.25d | D1-T1 |
| D1-T8 | HighFreq assert bump | `src/D3DCore/HighFreq/CommandList12_hf.cpp` | 0.25d | D1-T1 |
| D1-T9 | Debug-layer sync expansion + switch arm | `src/D3DSDKLayers/VCommandList12.hpp` | 0.5d | D1-T1, D1-T2 |
| D1-T10 | Auto-unit test QI coverage | `src/AutoUnitTests/CommandAllocation.cpp` | 0.5d | D1-T1..T7 |
| D1-T11 | Enum-range sentinel update | `src/AutoUnitTests/BasicAPI.cpp` | 0.25d | D1-T1 |
| D1-T12 | Full-solution build verification | — | 0.25d | all above |
| D1-T13 | Negative/structural tests T1–T8 | `src/AutoUnitTests/*` | 2d | D1-T12 |
| D1-T14 | Test infrastructure: WARP device (T15) + software-emulated capability (T16) + CI wiring (T17) | test harness / pipeline | 2d | D1-T12 |

**D1 acceptance:** clean build of the set of changes; T1–T8 pass; `Supported = FALSE` default verified; interface method-set lockdown verified.

### Deliverable D2 — WDK DDI: decompression command-list table, queue flag and capability (DDI revision 0132)
Proposed in Appendix B and prototyped in `src/published/d3d12umddi.w`. Adds no create/destroy entry points. Blocks D1 positive paths (T9–T14), D3 and D9.

### Deliverable D3 — Runtime: wire `CheckFeatureSupport(D3D12_FEATURE_DECOMPRESSION)` to the real DDI capability
Fills `Supported` from `D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT` (Appendix B.3) in the `case D3D12_FEATURE_DECOMPRESSION` arm of `Device.cpp`. Also needs the runtime DDI wiring in Appendix B.11. Depends on D2.

### Deliverable D4 — DxgKrnl: `DXGK_ENGINE_TYPE_DECOMPRESSION`
Optional; `DXGK_ENGINE_TYPE_OTHER` is the interim per **[MCDM-Decompression-D3D12]**.

### Deliverable D5 — DXCore decompression enumeration attributes
Per **[MCDM-Decompression-D3D12]** items 1–2. Independent of D1's build/function.

### Deliverable D6 — Positive + integration tests (T9–T14) and HLK/WHCK
Depends on D2/D3 (or the WARP decompression implementation, D9, for CI). HLK is DirectStorage-owned per **[MCDM-Decompression-D3D12]**.

### Deliverable D7 — DirectStorage: decompression-queue consumption (§ 4.1–4.2)

| # | Task | Area / Files | Est. | Depends on |
|---|------|--------------|------|-----------|
| D7-T0 | Consume the D1 public surface via an Agility SDK package that declares the new symbols (bump `packages.config` / `*.vcxproj`); today DirectStorage builds against `Microsoft.Direct3D.D3D12.1.616.1`/`1.619.1`, neither of which has them | `Src/dstoragecore/**/packages.config`, `*.vcxproj` | 0.5d | D1-T1 published to Agility SDK |
| D7-T1 | Add `SupportsDecompressionQueue` to `DeviceOptions` + `D3D12_FEATURE_DECOMPRESSION` probe helper on `gpu::Device` | `Src/dstoragecore/lib/Gpu.h` | 0.5d | D7-T0 |
| D7-T2 | Select `D3D12_COMMAND_LIST_TYPE_DECOMPRESSION` for per-codec queue when supported (else keep COMPUTE/DIRECT) | `Src/dstoragecore/lib/PerDeviceQueues.h` | 1d | D7-T1 |
| D7-T3 | Add decompression-list interface path in `gpu::CommandList` (request `ID3D12DecompressionCommandList` via `CreateCommandList1`, not `ID3D12GraphicsCommandList`; route `Reset`/`Close`/`InitializeMetaCommand`/`ExecuteMetaCommand`). **Root cause: `CommandList` hardcodes `ID3D12GraphicsCommandList4` at `Gpu.h:635` and QIs graphics at `Gpu.h:1098/1109` — QI would `E_NOINTERFACE` on a decompression list.** | `Src/dstoragecore/lib/Gpu.h` | 2d | D7-T2 |
| D7-T4 | Confirm batch type propagation (type flows automatically from `decompressionQueue.GetType()` at `GpuDecompressionBatch.cpp:33` — verify no logic change needed for `m_commandList`/`m_gaclCommandList`/allocators) | `Src/dstoragecore/lib/GpuDecompression/GpuDecompressionBatch.cpp` | 0.5d | D7-T3 |
| D7-T5 | Verify inert behavior while `Supported = FALSE` (no path change on current adapters) | DirectStorage tests | 0.5d | D7-T4 |

*Depends on D1 (public surface) being published to an Agility SDK package (D7-T0). Inert until D2/D3 make a driver report `Supported = TRUE`.*

### Deliverable D8 — DirectStorage: full V1 multi-adapter support (§ 4.3)
Explicit `DecompressionDevice` selection, DXCore accelerator validation, cross-adapter resources/fences, Zstd-only metacommand path per **[ds-multiadapter-support]** V1. *Depends on D5 (DXCore) and D7. Larger, separately scheduled.*

### Deliverable D9 — WARP: implement decompression support (T18)
WARP already has a working CPU Zstd decompression metacommand (`src/warp/warp10/UMDriver`, under `DX_REDIST_BUILD`). Remaining work: advertise `ZSTD_META_COMMAND_FLAGS_SUPPORTS_DECOMPRESSION_QUEUE` in the metacommand query, and implement the decompression DDI (Appendix B.10), including the `D3D12DDI_TABLE_TYPE_0132_COMMAND_LIST_DECOMPRESSION` table, and `D3D12_FEATURE_DECOMPRESSION` support (routing to the existing `ExecuteZstdDecompression` path) so WARP reports `Supported = TRUE` and T9–T13 run through the genuine DDI path without hardware. *Depends on D2 (DDI table type). Early priority — the primary no-hardware validation path; smaller than a from-scratch driver since the codec path already exists.*

### Suggested sequencing

1. **Sprint 1:** D1-T1 → D1-T12 (the § 3 set of changes; review + merge).
2. **Sprint 1–2 (parallel):** D1-T13, D1-T14 (WARP device + software-emulated capability + CI wiring).
3. **Sprint 2+:** D2 (WDK) → D9 (WARP decompression impl) + D3 (runtime wire-up) → D6 positive/integration tests.
4. **Parallel track:** D5 (DXCore), D4 (DxgKrnl) per their owners.
5. **DirectStorage track:** D7 (minimal consumption) after D1; D8 (full V1) after D5 + D7.

---

## 8. Risks / open items

- **No hardware.** Positive paths (T9–T14) cannot run against real silicon until it exists. Mitigation: the WARP decompression implementation (D9) provides an end-to-end no-hardware path once D2 defines the DDI table type; the software-emulated capability (T16) covers create/QI/query plumbing on D1 alone.
- **DDI dispatch until D2.** Until the decompression table type exists, decompression lists rely on the driver-internal dispatch model that **[MCDM-Decompression-D3D12]** describes (the `DXGK_ENGINE_TYPE_OTHER` path).
In practice this is unreachable because `ID3D12DecompressionCommandList` does not expose `Barrier`/`ResourceBarrier`, but the code comments claiming shared validation "rejects these calls first" are inaccurate. A tree-wide search confirms these two validators are the only consumers of either helper — nothing relies on the decompression sync/access mask — so the recommended fix is to make the helpers reject decompression (return `NO_ACCESS` / `SYNC_NONE`), which makes validation reject barrier bits and renders the `assert(false)` genuinely unreachable. The permissive-bits comment in `SharedValidation.hpp` ("the runtime still uses this helper for general sync masking") is likewise unsupported and should be removed.

---

## Appendix A. DirectStorage implementation sketches

Illustrative only; final code lives in the D7 pull request.

### A.1 `gpu::Device` decompression capability probe (§ 4.1b)

```cpp
bool SupportsDecompressionQueue() const
{
    D3D12_FEATURE_DATA_DECOMPRESSION data = {};
    if (FAILED(m_device->CheckFeatureSupport(
            D3D12_FEATURE_DECOMPRESSION, &data, sizeof(data))))
    {
        return false;   // older runtimes: feature enum unknown -> E_INVALIDARG
    }
    return data.Supported != FALSE;
}
```

### A.2 `PerDeviceCommandQueues` queue-type selection (§ 4.1c)

```cpp
auto computeQueueType = computeQueueEnabled ? D3D12_COMMAND_LIST_TYPE_COMPUTE
                                            : D3D12_COMMAND_LIST_TYPE_DIRECT;

// Prefer a dedicated decompression queue when the runtime/driver advertises
// it; otherwise fall back to the existing compute/direct type.
auto decompressionQueueType = options.SupportsDecompressionQueue
                                  ? D3D12_COMMAND_LIST_TYPE_DECOMPRESSION
                                  : computeQueueType;

...
m_computeQueueZstd = device.CreateCommandQueue(
    decompressionQueueType, creatorId,
    OBJECT_NAME(L"zstd_decompression", L"cmdqueue"));
```

### A.3 `gpu::CommandList` dual-interface wrapper (§ 4.2)

```cpp
class CommandList
{
    com_ptr<ID3D12GraphicsCommandList4> m_commandList;    // null on decompression path
    com_ptr<ID3D12DecompressionCommandList> m_decompList; // null on graphics path
    D3D12_COMMAND_LIST_TYPE m_type = D3D12_COMMAND_LIST_TYPE_DIRECT;

public:
    // Common base for submission.
    ID3D12CommandList* Base() const
    {
        return m_commandList ? static_cast<ID3D12CommandList*>(m_commandList.get())
                             : static_cast<ID3D12CommandList*>(m_decompList.get());
    }

    void InitializeMetaCommand(MetaCommand const& mc, void const* p, size_t n) const
    {
        if (m_decompList) m_decompList->InitializeMetaCommand(mc.Inner(), p, n);
        else              m_commandList->InitializeMetaCommand(mc.Inner(), p, n);
    }
    // ExecuteMetaCommand / Close / Reset: same either/or dispatch.
};

inline CommandList Device::CreateClosedCommandList(D3D12_COMMAND_LIST_TYPE type, wchar_t const* name) const
{
    if (type == D3D12_COMMAND_LIST_TYPE_DECOMPRESSION)
    {
        com_ptr<ID3D12DecompressionCommandList> list;
        check_hresult(m_device->CreateCommandList1(
            0, type, D3D12_COMMAND_LIST_FLAG_NONE, IID_PPV_ARGS(list.put())));
        check_hresult(list->SetName(name));
        return CommandList(std::move(list));   // NEW decompression-taking ctor
    }
    // existing ID3D12GraphicsCommandList path unchanged
    ...
}
```

---

## Appendix B. Proposed UMD DDI (Deliverable D2)

This appendix proposes the user-mode driver (UMD) DDI behind decompression command queues and lists (Deliverable D2, § 7). The definitions are prototyped in `src/published/d3d12umddi.w` as DDI build revision 0132, on branch `mkossin/decompression-ddi`. The runtime does not consume them yet; B.11 lists the runtime work that will.

The design reuses existing DDIs wherever their semantics already fit. It adds only what a driver needs to advertise decompression support, recognize decompression objects at creation, and record the `ID3D12DecompressionCommandList` method set.

### B.1 Summary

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
- **New create/destroy DDIs.** Queues, allocators and lists are created through the existing core DDIs (B.6).
- **A decompression command-queue table.** Decompression queues use the core `D3D12DDI_TABLE_TYPE_COMMAND_QUEUE_3D` table (B.7).
- **Fence-barrier, usermode-submission, hardware-scheduling extended-log or global-realtime-priority support** for decompression queues (B.12).

### B.2 Versioning

- A driver that implements this DDI reports `D3D12DDI_SUPPORTED_0132` or later from `pfnGetSupportedVersions`. The prototype maps it to the runtime's `e_DDI_12_8_0132` (`D3D12_DRIVER_DDI_VERSION_3_1`).
- The runtime will accept `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0` only from DDI 0132 on.
- The two build-version defines are untagged, so retail headers contain an empty revision 132 (revision 127 is already empty). B.9 covers the rest of the gating.

### B.3 Capability

```c
// D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT
typedef struct D3D12DDICAPS_DECOMPRESSION_SUPPORT_DATA_0132
{
    UINT NodeIndex; // in
    BOOL Supported; // out
} D3D12DDICAPS_DECOMPRESSION_SUPPORT_DATA_0132;
```

- The runtime calls `pfnGetCaps` with `Type = D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT`, `pInfo = NULL` and `pData` pointing to this struct, once per DDI node.
- The driver sets `Supported = TRUE` if that node can create decompression queues and execute decompression command lists.
- The runtime queries it only when the feature is enabled (B.4). Otherwise decompression is unsupported on every node.
- D3 derives `D3D12_FEATURE_DATA_DECOMPRESSION::Supported` from the per-node results (B.12).

### B.4 Feature negotiation and table fill

Decompression is an extended feature, negotiated through the existing `D3D12DDI_TABLE_TYPE_0096_EXTENDED_FEATURES` table:

1. **`pfnGetSupportedExtendedFeatures`.** The runtime passes `HighestAllowedFeatureNumber = D3D12DDI_FEATURE_0096_MAX` (33 in Preview runtimes, 32 in retail). The driver lists `D3D12DDI_FEATURE_0132_DECOMPRESSION` only if it is within that limit.
2. **`pfnGetSupportedExtendedFeatureVersions`.** The driver reports `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0`. The runtime picks the highest version valid for the negotiated DDI version.
3. **`pfnEnableExtendedFeature`** with `D3D12DDI_FEATURE_0132_DECOMPRESSION` and the chosen version. The feature defines no callbacks table, so `pfnSetExtendedFeatureCallbacks` is not called for it.
4. **`pfnFillDDITable`** for `D3D12DDI_TABLE_TYPE_0132_COMMAND_LIST_DECOMPRESSION`. The table belongs to the feature (`DEFINE_TABLE_FEATURE_MAP`), so it is filled only when the feature is enabled. The runtime will treat it as a command-list table, so the fill receives a non-null `hRTTable`, as the 3D and video command-list tables do.

Steps 1–2 run at device creation. Steps 3–4 run then too, unless the runtime registers the feature as delay-loaded, as it does video; then they run on first use (B.12).

### B.5 Command-list table binding

- While handling `pfnCreateCommandList` for a decompression list, the driver binds the decompression table to the list by calling `pfnSetCommandListDDITableCb(hRTCommandList, hRTTable)` with the `hRTTable` it received when the table was filled. The 3D and video command-list tables already use this mechanism.
- If the driver does not bind a table, the runtime reports a driver error and uses stub DDIs (existing behaviour in `CommandList12.cpp`).
- The runtime will keep stub tables for closed and removed decompression lists, as it does for other list types, so those calls never reach the driver.

### B.6 Object creation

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

### B.7 Command queue

Decompression queues use the core queue table, `D3D12DDI_TABLE_TYPE_COMMAND_QUEUE_3D` (`D3D12DDI_COMMAND_QUEUE_FUNCS_CORE_0001`), which direct, compute, copy and execute-tile-mappings queues already share.

| Entry | On a decompression queue |
|---|---|
| `pfnExecuteCommandLists` | Submits decompression command lists. |
| `pfnSignalFence`, `pfnWaitForFence` | Called only for native fences or on implicit multi-GPU devices, as for other queues. Otherwise the runtime uses kernel synchronization objects (`D3DKMTSignalSynchronizationObjectFromGpu2`, `D3DKMTWaitForSynchronizationObjectFromGpu`, or `D3DKMTSubmitWaitForSyncObjectsToHwQueue` on hardware queues). Cross-accelerator fence sync (T11) therefore needs no new UMD DDI. |
| `pfnUpdateTileMappings`, `pfnCopyTileMappings` | Not used. The runtime should reject tile-mapping calls on decompression queues, as it does on video queues (B.12). |

Fence barriers stay unsupported on decompression queues (§ 3.2).

### B.8 Command-list table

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

### B.9 Gating and tiers

- The build-version defines and the internal `D3D12DDI_TABLE_TYPE` entry are untagged. Everything else is tagged `decompressionqueue`, a Preview tag (`D3D_HSPLIT_TAGS_PREVIEW` in `src/cmakelists.txt`). The matching C++ gate is `DIRECT3D_DECOMPRESSION_QUEUE` (`gen_d3d12constants.dat`).
- The internal enum reserves table type 51 in every tier, so `D3D12DDI_TABLE_TYPE_MAX` is 52 everywhere. The external (WDK) enum entry is tagged.
- `D3D12DDI_FEATURE_0096_MAX` is 33 in Preview and 32 in retail. A retail runtime passes 32 as `HighestAllowedFeatureNumber`, so a driver must not report feature 33 to it.
- Revision 132, feature 33, caps 1119, flag `0x100` and table 51 were the next free values on `main` when prototyped. They may move if other features claim them first.

### B.10 Driver requirements

A driver that supports decompression queues:

1. Reports `D3D12DDI_SUPPORTED_0132` or later, and reports and accepts enabling `D3D12DDI_FEATURE_0132_DECOMPRESSION` at `D3D12DDI_FEATURE_VERSION_DECOMPRESSION_0`.
2. Answers `D3D12DDICAPS_TYPE_0132_DECOMPRESSION_SUPPORT` for every node.
3. On supported nodes, accepts `D3D12DDI_COMMAND_QUEUE_FLAG_0132_DECOMPRESSION` in queue, recorder and list creation, and binds the decompression table to every decompression list.
4. Fills every entry of `D3D12DDI_COMMAND_LIST_FUNCS_DECOMPRESSION_0132`.
5. Exposes at least one metacommand that supports decompression queues (for Zstd, one that sets `ZSTD_META_COMMAND_FLAGS_SUPPORTS_DECOMPRESSION_QUEUE`).
6. If it supports native fences, implements `pfnSignalFence` and `pfnWaitForFence` on decompression queues.
7. Exposes the decompression engine to the kernel: `DXGK_ENGINE_TYPE_DECOMPRESSION` after D4, `DXGK_ENGINE_TYPE_OTHER` until then (**[MCDM-Decompression-D3D12]**).
8. Until the runtime accepts it (B.11), does not report `0x100` in `D3D12DDICAPS_TYPE_0022_CPU_PAGE_TABLE_FALSE_POSITIVES` or in `SupportedQueueFlagsForGlobalRealtimeQueues` (`D3D12DDICAPS_TYPE_0023_UMD_BASED_COMMAND_QUEUE_PRIORITY`). Today's runtime checks both against masks that exclude `0x100`, and fails device creation with `DXGI_ERROR_DRIVER_INTERNAL_ERROR`.

### B.11 Runtime work to consume the DDI

This is not part of D2. It belongs to D3 and the D1 positive-path work.

- **Traits (`src/Common/Inc/DDI12Traits.hpp`).** Replace the placeholder `DEFINE_UNIMPLEMENTED_EXTENDED_FEATURE_TRAITS(D3D12DDI_FEATURE_0132_DECOMPRESSION)` with `DEFINE_EXTENDED_FEATURE_TRAITS` (a new `m_DecompressionFeatureVersion` member) and a `DEFINE_EXTENDED_FEATURE_VERSION_MAP` entry. Declare table 51 as a command-list table with closed/removed stubs (`DECLARE_TABLE_DDI_MAP_COMMANDLIST`, `DEFINE_COMMANDLIST_DDI_TRAIT`, `DEFINE_COMMANDLIST_TABLE_FUNCTION_TRAITS`). Until then the runtime never enables the feature, and table 51 would not be treated as a command-list table (null `hRTTable`).
- **Type conversions (`src/D3DCore/Inc/DDIHelper.inl`).** Map decompression to `D3D12DDI_COMMAND_LIST_TYPE_DIRECT` in `ConvertCommandListTypeToDDI` and to `0x100` in `ConvertCommandListTypeToQueueFlagsDDI`. Both currently hit `ASSUME(0)`. These feed the queue, list and recorder creation arguments.
- **Queue-flag masks (`src/published/d3d12umddi.w`, internal).** Add `0x100` to `D3D12DDI_COMMAND_QUEUE_FLAG_MASK` and `D3D12DDI_COMMAND_QUEUE_FLAG_VALID` under `decompressionqueue`. `ConvertCommandListSupportFlagsToQueueFlagsDDI` asserts against the mask, and device creation validates driver caps against both (B.10).
- **Queue creation (`CreateCommandQueue1`, `Device.cpp`).** Add a decompression case that creates an `e_D3D12GraphicsCommandQueue` with `D3D12DDI_TABLE_TYPE_COMMAND_QUEUE_3D`. Today the type switch has no such case, so even with `Supported = TRUE` creation falls to the default case and fails with `E_INVALIDARG`.
- **List creation (`CommandList12.cpp`).** Create decompression lists against table 51.
- **Capability (D3).** Fill `D3D12_FEATURE_DATA_DECOMPRESSION` from B.3, and check the requested node at queue creation (B.12).
- **Memory architecture (`Device.cpp`).** Add `0x100` to `ExposedCmdQueues` when the feature is enabled, so `IsolatedMMU` accounts for decompression queues.
- **Tile mappings (`CommandQueue.cpp`).** Reject on decompression queues (B.7).
- **No change needed.** Auto-breadcrumbs already apply only to direct and compute lists. D1 already skips decompression in the global-realtime-priority, hardware-scheduling extended-log, usermode-submission and fence-barrier caps paths (`Device.cpp`); their "no DDI queue type exists" comments should be reworded once D2 lands.
- **WARP (D9).** Implement the driver side per B.10.

### B.12 Open items

- **Node aggregation.** `D3D12_FEATURE_DATA_DECOMPRESSION` has no node field. Proposed: `Supported = TRUE` if any node supports decompression, and queue creation rejects nodes that do not, matching the per-node check that video queue creation already does. The alternative is adding a node field to the public struct.
- **Caps node addressing.** The caps struct takes a `NodeIndex`; newer per-queue-type caps (revisions 0123, 0126, 0128) take a `NodeMask`. Either works; DDI review should pick one.
- **Enable timing.** Enable at device creation, or delay-load on first decompression use as video does?
- **Tile mappings.** Reject on decompression queues (proposed), or forward to the driver?
- **Other per-queue capabilities.** Global-realtime priority, usermode submission, hardware-scheduling extended log and fence barriers are off for decompression queues. Each could be enabled later by removing the runtime skip and having drivers answer the existing per-queue-type caps for `0x100`.
- **Future methods.** New list methods need a new table revision (`D3D12DDI_COMMAND_LIST_FUNCS_DECOMPRESSION_0xxx`) and feature version.
- **Value allocation.** See B.9.

[MCDM-Decompression-D3D12]: https://dev.azure.com/cga-exchange/docs/_git/docs?path=/mcdm/MCDM-Decompression-D3D12.md
[ds-multiadapter-support]: https://dev.azure.com/cga-internal/docs/_git/docs/commit/d6048aba9db0c038799786bcb0c3745bdaeec640?refName=refs/heads/user/coopp/ds_multiadapter_support&path=/DirectStorage/DirectStorage-MultiAdapterSupport.md

