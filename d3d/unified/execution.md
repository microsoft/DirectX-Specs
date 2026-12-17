# Command recording and execution

<a id="execution-objects"></a>

<a id="command-lists-and-queues"></a>

## Command lists, allocators, and queues

D3D12 applications record commands on the CPU and submit the recordings for GPU execution. The device creates three kinds of objects that work together:

- A *command list* records a sequence of commands.
- A *command allocator* provides memory for the recorded commands. An allocator can hold multiple recordings.
- A *command queue* orders work submitted for GPU execution. The application submits command lists to a queue of the corresponding type.

While recording, a command list uses one command allocator. The application calls methods on the command list to record work, then closes the recording and submits it through [`ID3D12CommandQueue::ExecuteCommandLists`](#execute-command-lists). The CPU can continue running while the GPU executes the submitted work. The application uses [fences](#fence-operations) to observe GPU completion and to order work across queues.

The application resets a command list to begin a new recording. It resets a command allocator to reclaim its command storage after the GPU has finished using that storage. Resetting the command list does not reclaim the allocator's storage. See [Recorded commands and allocator storage](#command-storage).

Applications can record different command lists concurrently using separate allocators. Only one command list can record into a given allocator at a time. The application must serialize calls on each individual command list and allocator.

### Bundles

Bundles are a 'second level' of command lists. The purpose of Bundles is to allow apps to
group a small number of API commands together for later execution. At
Bundle creation time, the driver will perform as much pre-processing as
is possible to make these cheap to execute later. Command lists, on the
other hand, are typically executed only a single time (to enable
multi-threaded command buffer recording). However, a command list can be
executed multiple times (as long as the application ensures that the
previous executions have completed before submitting new executions).

<a id="command-list-types"></a>

### Queue types

Command queues can be created by calling [`ID3D12Device::CreateCommandQueue`](command-queues.md#id3d12device-createcommandqueue). The `Type` field of `D3D12_COMMAND_QUEUE_DESC` is a [`D3D12_COMMAND_LIST_TYPE`](#command-list-types) indicating what type of queue should be created, and therefore, what type of commands can be submitted to that queue. Remember that bundles can only be called from direct command lists and can't be submitted directly to a queue. The supported queue types are:

- [`D3D12_COMMAND_LIST_TYPE_DIRECT`](#command-list-types)
- [`D3D12_COMMAND_LIST_TYPE_COMPUTE`](#command-list-types)
- [`D3D12_COMMAND_LIST_TYPE_COPY`](#command-list-types)
- [`D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE`](#command-list-types)
- [`D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS`](#command-list-types)
- [`D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE`](#command-list-types)
- [`D3D12_COMMAND_LIST_TYPE_NONE`](#synchronization-only-queues)

In general, DIRECT queues and command lists accept graphics, compute, and copy commands, COMPUTE queues and command lists accept compute and copy related commands, and COPY queues and command lists accept only copy commands.

The video queue types accept their corresponding [decode](video.md#video-recording-lifetime), [process](video.md#video-processing-model), and [encode](video-encoding.md#encoding-recording) command lists.

<a id="synchronization-only-queues"></a>

### Synchronization-only queues

`D3D12_COMMAND_LIST_TYPE_NONE` selects a runtime-managed synchronization-only
queue. It supports queued fence Signal/Wait operations, but cannot execute
command lists or perform queue tile mapping operations. This queue type does
not make `NONE` a valid type for command list or command allocator creation.

Its Signal and Wait operations are ordered on the queue timeline, as on
other queues. They are queued operations rather than direct CPU fence
updates, and a queued Wait does not require the calling CPU thread to wait
for the fence threshold. The runtime manages the queue's synchronization transport without
a UMD command queue object.

<a id="recording-lifecycle"></a>

## Recording lifecycle

<a id="create-command-allocator"></a>

### ID3D12Device::CreateCommandAllocator

#### Declaration

```cpp
HRESULT CreateCommandAllocator(
    D3D12_COMMAND_LIST_TYPE type,
    REFIID riid,
    void** ppCommandAllocator
);
```

#### Behavior

Creates a command allocator object.

The allocator supplies storage for recordings of the selected command list
type. The same allocator
may store several recordings, but only one command list may be recording to
it at a time. See [allocator storage and reuse](#command-storage),
[allocator Reset](#allocator-reset) and [CPU threading](#threading).

#### Parameters

`type`

Specifies the command list type for the allocator: DIRECT, BUNDLE,
COMPUTE, COPY, VIDEO_DECODE, VIDEO_PROCESS or VIDEO_ENCODE. The type must be
supported by the device. Video types require the corresponding video support.
The allocator type must match the type of the command list that records to it.

`riid`

Identifies the requested interface on the command allocator, normally
`ID3D12CommandAllocator`.

`ppCommandAllocator`

A required output pointer that receives the requested
interface on the created allocator.

#### Return values

Successful object creation returns `S_OK`. An invalid or unsupported
command list type returns `E_INVALIDARG`.

This method returns `E_OUTOFMEMORY` if there is insufficient memory to create the command allocator.

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

<a id="command-list-get-type"></a>

### ID3D12CommandList::GetType

#### Declaration

```cpp
D3D12_COMMAND_LIST_TYPE GetType();
```

#### Behavior

Gets the type of the command list, such as direct, bundle, compute, or copy.

#### Return values

This method returns the type of the command list,
as a `D3D12_COMMAND_LIST_TYPE` enumeration constant,
such as direct, bundle, compute, or copy.

<a id="creation"></a>

### ID3D12Device::CreateCommandList

#### Declaration

```cpp
HRESULT CreateCommandList(
    UINT nodeMask,
    D3D12_COMMAND_LIST_TYPE type,
    ID3D12CommandAllocator* pCommandAllocator,
    ID3D12PipelineState* pInitialState,
    REFIID riid,
    void** ppCommandList
);
```

#### Behavior

This API creates a command list or a bundle. The command list starts out
in the "recording" state.

This API also takes a command allocator as input. A given allocator can
be associated no more than 1 recording command list at a time. The
allocator type must match the type of command
list which is being created.

### ID3D12Device4::CreateCommandList1

#### Declaration

```cpp
HRESULT CreateCommandList1(
    UINT nodeMask,
    D3D12_COMMAND_LIST_TYPE type,
    D3D12_COMMAND_LIST_FLAGS flags,
    REFIID riid,
    void** ppCommandList
);
```

#### Behavior

`CreateCommandList1` creates a command list in the closed state. Also see [ID3D12Device::CreateCommandList](#creation).

<a id="lifecycle"></a>

## Closing and reusing command lists

Closing a recording and then resetting the command list or its allocator lets the application reuse the command list object and the allocator's storage.

<a id="command-storage"></a>

### Recorded commands and allocator storage

You can record multiple lists to the same allocator before it is reset, provided only one list is recording to a given allocator at one time. You can visualise each list as owning a portion of the allocator which indicates what [`ID3D12CommandQueue::ExecuteCommandLists`](#execute-command-lists) will execute.

Resetting a command list object does not reset command allocator storage. After resetting and re-recording a command list object, the new recorded command stream may be submitted while an older stream recorded through the same object executes, provided that allocator storage and referenced resources remain valid for both streams. An unchanged recorded command stream must not be resubmitted while an earlier execution of that stream is still in progress.

`ExecuteBundle` records an execution of the bundle recording selected at that call. Resetting and re-recording the bundle object later does not replace the commands already selected by an earlier `ExecuteBundle` in a parent recording. The application may begin a new bundle recording with the same allocator without resetting that allocator, or use another compatible allocator.

The allocator storage backing the earlier recording must remain valid for every parent recording that will execute it. Resetting the allocator invalidates the recordings stored there, including bundle recordings already referenced by unsubmitted parents. The application must finish all GPU uses before reclaiming that storage and must not subsequently submit or resubmit an invalidated recording. An unsubmitted parent may instead be discarded without executing it.

Use a fence to determine when a given allocator is able to be reused.

<a id="close"></a>

### ID3D12GraphicsCommandList::Close

#### Declaration

```cpp
HRESULT Close();
```

#### Behavior

This API is called to indicate that recording to a command list has
finished.

`Close` ends CPU recording. It does not submit the recorded commands to a queue or wait for GPU execution. Queries begun in the command list must be ended before it is closed. An active render pass must also be ended before closing the list. These unmatched query/render pass cases record an `E_FAIL` error against the list.

#### Return values

Returns `S_OK` if successful; otherwise, returns one of the following values:

- `E_INVALIDARG`: An invalid argument was passed to the command list API
  during recording

- `E_FAIL`: The command list has already been closed, an invalid API was
  called during command list recording, or a query or render pass is still open

- `E_OUTOFMEMORY`: The system ran out of memory during recording or closing

- `DXGI_ERROR_DEVICE_REMOVED`: A device-removing driver error was stored as the command list error.

For a driver-reported device removal failure, the application can query [ID3D12Device::GetDeviceRemovedReason](diagnostics.md#id3d12device-getdeviceremovedreason) for the device's removal reason.

#### Runtime validation

The runtime will validate that the command list has not previously been
closed. If an error was encountered during recording, the error code is
returned here. The runtime will not call the close DDI in this case.

#### Debug layer

Validation failures can generate debug layer errors. A failed `Close`, including a driver-reported failure, does not necessarily produce a corresponding debug layer message.

<a id="list-reset"></a>

### ID3D12GraphicsCommandList::Reset

#### Declaration

```cpp
HRESULT Reset(
    ID3D12CommandAllocator* pAllocator,
    ID3D12PipelineState* pInitialState
);
```

#### Behavior

This API is called to reset a command list back to its initial state (as
if a new command list was just created). This enables command list
tracking structures to be re-used.

After `Reset` succeeds, the command list is left in the "recording" state.

Applications **are allowed** to call this method before the
GPU has finished all previous executions of the command list (unlike
`ID3D12CommandAllocator::Reset`).

This method works for both command lists and bundles.

#### Parameters

`pAllocator`

A pointer to the [`ID3D12CommandAllocator`](#command-storage) object that the device creates command lists from.

This API also takes a command allocator as input. A given allocator can
be associated with no more than 1 recording command list at a time. The
allocator type must match the type of command
list that is being reset.

`pInitialState`

A pointer to the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object that contains the initial pipeline state for the command list. This is optional and can be NULL. If NULL, the runtime sets a dummy initial pipeline state so that drivers don't have to deal with undefined state.

If `pInitialState` is NULL, the runtime selects its default graphics state for direct lists and bundles, or its default compute state for compute lists. This default does not supply an application shader program. The application must establish the pipeline state required by a draw or dispatch. Copy command lists have no pipeline state and do not use `pInitialState`.

<a id="reset-initial-state"></a>

#### Initial recording state

See [command list state](command-list-state.md#state-index).

#### Return values

Returns `S_OK` if successful; otherwise, returns one of the following values:

- `E_FAIL`: The command list was not in the "closed" state when the call
  was made.

- `E_INVALIDARG`: The allocator is currently being used with another
  command list in the "recording" state

- `E_INVALIDARG`: The specified allocator was created with the wrong type

- `E_OUTOFMEMORY`: The system ran out of memory

For a closed command list with a recorded error, `Reset` returns that recorded error. See [Runtime validation](#list-reset-validation) and [Deferred recording errors](#lifecycle-driver-errors).

<a id="list-reset-validation"></a>

#### Runtime validation

Before calling `Reset`, the command list must be in the "closed" state.
The API call will fail if this is not the case. Note that if an error has been recorded against the command list when
`ID3D12GraphicsCommandList::Close` returns, then that command list can never be
reset. Calling `ID3D12GraphicsCommandList::Reset` will result in the recorded error
being returned.

Applications must specify a command list allocator. The runtime will
ensure that an allocator is never associated with more than one
recording command list at the same time.

Calling `Close` on a command list that is already closed returns `E_FAIL` but does not, by itself, prevent a subsequent `Reset`.

<a id="allocator-reset"></a>

### ID3D12CommandAllocator::Reset

#### Declaration

```cpp
HRESULT Reset();
```

#### Behavior

Your app calls `Reset` to re-use the memory that is associated with a command allocator. From this call to `Reset`, the runtime and driver assume that the graphics processing unit (GPU) is no longer executing any command lists that have recorded commands with the command allocator. So you should ensure that you don't call `Reset` until the GPU is done executing command lists associated with the allocator.

It's undefined behavior to call **Reset** on a command allocator while it has a command list still being executed.

#### Return values

Returns `S_OK` on success.

This method returns `E_FAIL` if there is an actively recording command list referencing the command allocator. The debug layer will also issue an error in this case. See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Debug layer

The debug layer will issue an error if it can't prove that there are no pending GPU references to command lists that have recorded commands in the allocator.

The debug layer will issue an error if `Reset` is called concurrently by multiple threads (on the same allocator object).

<a id="recording-time-state-and-bundles"></a>

## Recording-time state and bundles

<a id="api-id3d12graphicscommandlist-clearstate"></a>

### ID3D12GraphicsCommandList::ClearState

#### Declaration

```cpp
void ClearState(
    ID3D12PipelineState* pPipelineState);
```

#### Behavior

Resets the state of a direct or compute command list back to the state it was in when the command list was created.

See [ClearState effects](command-list-state.md#clear-state).

#### Parameters

`pPipelineState`

Supplies the graphics/compute PSO to select. Null selects the
appropriate default state, not an application shader program.

#### Return values

This method returns no value. Recording errors are reported by [Close](#close).

<a id="api-id3d12graphicscommandlist3-setprotectedresourcesession"></a>

### ID3D12GraphicsCommandList3::SetProtectedResourceSession

#### Declaration

```cpp
void SetProtectedResourceSession(
    ID3D12ProtectedResourceSession *pProtectedResourceSession);
```

#### Behavior

Specifies whether or not protected resources can be accessed by subsequent commands in the command list. By default, no protected resources are enabled. After calling **SetProtectedResourceSession** with a valid session, protected resources of the same type can refer to that session. After calling **SetProtectedResourceSession** with **NULL**, no protected resources can be accessed.

Selects only the [protection context](command-list-state.md#protection).
Ordinary pipeline, root, descriptor and output bindings and predication are
preserved. Protected operations retain their no-predication
requirement, so the caller must establish a valid predicate state separately.
End all open query intervals before a supported session change. The session
must be compatible with the device/node and operation. See
[protection context selection](command-list-state.md#protection).

#### Parameters

`pProtectedResourceSession`

An optional session interface. Null disables protected access for subsequent work. The command list does not retain a reference.

#### Return values

This method returns no value. Recording errors are reported by [Close](#close). The method does not report protected content validity. To determine it, query the session or its [status fence](#status-fences).

<a id="executebundle"></a>

### ID3D12GraphicsCommandList::ExecuteBundle

#### Declaration

```cpp
void ExecuteBundle(ID3D12GraphicsCommandList* pCommandList);
```

#### Behavior

Executes a bundle.

`pCommandList` must identify a closed BUNDLE from the same device. The caller must be an open DIRECT recording. A bundle cannot execute another bundle. The bundle's device node selection must include the parent's execution node. Descriptor heaps explicitly set by the bundle must match the parent's corresponding heaps. Recording the call selects the bundle recording at that call, not a later re-recording of the same bundle object.

See [bundle entry/exit state](command-list-state.md#base-bundle-state), [resource binding](command-list-state.md#resource-binding), and [static descriptors](command-list-state.md#static-descriptors). A bundle does not inherit the parent's PSO or primitive topology. `ExecuteBundle` is not predicated, but eligible work inside the bundle uses the inherited predicate under the [operation matrix](counters-queries-and-predication.md#predication-operation-matrix).

The bundle's contents must satisfy the parent's [render pass admission and dependencies](output-merger.md#render-pass-operation-surface).

#### Parameters

##### `pCommandList`

Specifies the [ID3D12GraphicsCommandList](#executebundle) that determines the bundle to be executed.

#### Return values

This method returns no value. Recording failures are reported by the parent's [Close](#close). See [deferred recording errors](#deferred-recording-errors).

#### Runtime validation

The runtime will validate that the "callee" is a bundle and that the
"caller" is a direct command list. The runtime will also validate that
the bundle has been closed. If the contract is violated, the runtime
will silently drop the call.

Validation failure will result in [Close](#close) returning E_INVALIDARG.

#### Debug layer

The debug layer will issue an error if it detects that any resource referenced by the command list has been destroyed.

The debug layer will also validate that the command allocator associated with the bundle has not been reset since [Close](#close) was called on the command list.  This validation occurs at `ExecuteBundle` time, and when the parent command list is executed on a command queue.

<a id="submission"></a>

## Submission and ordering

The submission and completion rules below apply to all supporting D3D12 command queue types, including video decode, process, and encode.

<a id="execute-command-lists"></a>

### ID3D12CommandQueue::ExecuteCommandLists

#### Declaration

```cpp
void ExecuteCommandLists(
    UINT NumCommandLists,
    ID3D12CommandList * const * ppCommandLists
);
```

#### Behavior

`ExecuteCommandLists` submits an array of command lists for execution.

[Synchronization-only queues](#synchronization-only-queues) do not accept this operation.

#### Parameters

`NumCommandLists`

The number of command lists to be executed.

`ppCommandLists`

The array of [ID3D12CommandList](#recording-lifecycle) command lists to be executed.

#### Ordering and recording lifetime

Calling `ExecuteCommandLists` twice in succession on the same queue (from the same thread, or different threads) guarantees that the first workload (A) finishes before the second workload (B). Calling `ExecuteCommandLists` with *two* command lists allows the driver to merge the two command lists such that the second command list (D) may begin executing work before all work from the first (C) has finished. Specifically, your application is allowed to insert a fence signal or wait between A and B, and the driver has no visibility into this, so the driver must ensure that everything in A is complete before the fence operation. There is no such opportunity in a single call to the API, so the driver is able to optimize that scenario.

The driver is free to patch the submitted command lists. It is the calling application’s responsibility to ensure that the graphics processing unit (GPU) is not currently reading any of the submitted recorded command streams from a previous execution.

Applications are encouraged to batch together command list executions to reduce fixed costs associated with submitted commands to the GPU.

The application's responsibility for previous executions concerns each recorded command stream, not the command list object. See [recorded commands and allocator storage](#command-storage).

<a id="validation"></a>

#### Runtime validation

Bundles can't be submitted to a command queue directly. If a bundle is passed to this method, the runtime will drop the call. The runtime will also drop the call if the [Close](#close) function has not successfully closed one or more of the command lists.

The runtime will detect if the command allocators associated with the command lists have been reset after [Close](#close) was called. The runtime will drop the call and remove the device in this situation.

Submitted lists must match the queue's command list type and have compatible node masks. A list created initially closed by `CreateCommandList1` must first begin a recording with `Reset` and successfully close it. An object that has never begun a recording is not executable. An empty but successfully closed recording is distinct from an object that has never begun recording.

Runtime-detected submission failures drop the submission and remove the device. This includes invalid recorded/closed state, allocator generation invalidation, and type/node incompatibility.

#### Debug layer

Debug validation checks previous execution of the recorded stream, deferred resource transition and query requirements, and tracked resource lifetimes. Applications must meet those usage requirements whether or not validation is enabled.

The debug layer issues an error if it detects that any resource referenced by the command lists, including queries, has been destroyed.

<a id="submission-threading"></a>

### Submission threading

Applications can submit command lists to any command queue from multiple threads. The runtime will perform the work of serializing these requests in the order of submission.

Serialization is per queue. It does not establish dependencies between independent queues. Use [queue signals](#queue-signal) and [queue waits](#queue-waits) to express inter-queue dependencies. If CPU threads require a particular submission order, synchronize those threads rather than inferring an order from unsynchronized concurrent calls.

<a id="submission-barriers"></a>

### Submission boundaries and resource barriers

For successive submissions on the same queue, D3D12 requires a full finish and flush of all GPU work at `ExecuteCommandLists` completion. Therefore, any writes to a resource during a preceding `ExecuteCommandLists` scope will be fully completed when that resource is needed in a subsequent `ExecuteCommandLists` scope.  However, drivers are not expected to keep track of when a resource was last written to.  So in addition to sync, a transition from a WRITE state may force a cache flush, even if the resource is already up-to-date from an earlier cache flush.

<a id="legacy-resource-state-rules"></a>
<a id="enhanced-layouts-and-cross-queue-access"></a>

Execution boundaries can have implications on legacy resource states and enhanced barrier access/sync requirements. See [common state promotion and decay](synchronization.md#legacy-promotion-and-decay), [legacy multi-queue state rules](synchronization.md#legacy-common-state-promotion), [layout transitions](synchronization.md#layout-transitions), and [queue compatibility](synchronization.md#queue-compatibility).

Suspended/resumed render passes must be paired within one `ExecuteCommandLists` group. See [render pass recording and execution context](command-list-state.md#render-pass). A list boundary inside a batch is not a new submission boundary. Fine-grained [fence barriers](fence-barriers.md) synchronize selected barrier work within a submission.

<a id="completion"></a>

## Completion and fences

<a id="fence-operations"></a>

### Fence values and timelines

The D3D12 API provides explicit APIs to create and synchronize using fences. A fence is a synchronization construct controlled by a `UINT64` value. Fence values are set by the application. A signal operation modifies the fence value and a wait operation blocks until the fence has reached the requested value or greater. An event can be fired when a fence reaches a certain value.

The [`Signal`](#fence-signal) method on the [`ID3D12Fence`](#completion) interface updates a fence from the CPU side. This update occurs immediately. The [`Signal`](#queue-signal) method on [`ID3D12CommandQueue`](#execution-objects) updates a fence from the GPU side. This update occurs after all preceding operations on the command queue have completed.

A command list can signal a fence before the entire submission finishes. [`SignalBarrier`](fence-barriers.md#signal-barrier) signals the fence when the work and cache operations covered by its barriers have completed. Unrelated work may still be in progress. Successive `SignalBarrier` operations on the same fence must follow the [producer ordering rules](fence-barriers.md#access-and-producer-order).

A [queue wait](#queue-waits) blocks subsequent work on that queue, not the calling CPU thread. The operation that can satisfy it must be able to run: placing the only satisfying signal behind an unsatisfied wait on the same queue does not make progress.

Within an `ExecuteCommandLists` submission, [`WaitBarrier`](fence-barriers.md#wait-barrier) waits for all specified fence values before executing its barriers. At [Tier 1](fence-barriers.md#availability), it accepts only [command list scoped fences](#command-list-scoped-fences). When `SignalBarrier` signals a fence enabled for [queue and CPU synchronization](#allow-queue-and-cpu-sync), another queue can wait for that value using `Wait`, or the CPU can request notification. See [external dependencies](fence-barriers.md#external-dependencies) for the cache coherency requirements.

A fence *may* be *rewound*. This means that the fence value does not need to solely increment. If a `Signal` operation is enqueued on two different command queues, or if two CPU threads are both calling `Signal` on a fence, there may be a race to determine which `Signal` completes last, and therefore which fence value is the one which will remain. If a fence is rewound, any new waits (including `SetEventOnCompletion` requests) will be compared against the new lower fence value, and therefore may not be satisfied, even if the fence value had previously been high enough to satisfy them. If a race does occur, between a value which will satisfy an outstanding wait, and a lower value which will not, the wait *will* be satisfied regardless of which value remains afterwards.

The fence APIs provide powerful synchronization functionality but can create potentially difficult to debug issues. It is recommended that each fence only be used to indicate progress on one timeline to prevent races between signalers.

[`ID3D12Device3::EnqueueMakeResident`](resources.md#enqueue-make-resident) also signals a fence value. Its signal indicates completion of residency work, not completion of the application's GPU accesses to those resources.

When [subregion notifications](video-encoding-controls.md#source-s04-003) are enabled, the video encoder can signal `ppSubregionFences[i]` while `EncodeFrame1` continues. The signal makes the [output byte ranges for subregion `i`](video-encoding-controls.md#source-s04-009) available for readback, not the entire frame.

<a id="status-fences"></a>

### Protected session status fences

The D3D12 protected resource session has a status fence whose fence value is incremented whenever protected content becomes invalid.  The application can query the session status. Content invalidation typically occurs when the system enters a sleep state and wakes back up. Driver or hardware tamper protection can also invalidate the content.

[`ID3D12ProtectedSession::GetStatusFence`](#api-id3d12protectedsession-getstatusfence) returns this read-only fence.

Read-only status fences must not be signaled through `ID3D12Fence::Signal`, `ID3D12CommandQueue::Signal`, or `ID3D12Device3::EnqueueMakeResident`. Their value changes indicate protected content invalidation, not completion of submitted application work.

<a id="api-id3d12protectedsession-getstatusfence"></a>

#### ID3D12ProtectedSession::GetStatusFence

##### Declaration

```cpp
HRESULT GetStatusFence(
    REFIID riid,
    void** ppFence);
```

##### Behavior

Retrieves the fence for the protected session. From the fence, you can retrieve the current uniqueness validity value (using [ID3D12Fence::GetCompletedValue](#id3d12fencegetcompletedvalue)), and add monitors for changes to its value. This is a read-only fence.

##### Parameters

`riid`

Requests an interface on the status fence.

`ppFence`

Receives a caller-owned COM reference, which the caller releases.

##### Return values

Returns `S_OK` on success, or `E_NOINTERFACE` if the status fence does not support `riid`. See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

<a id="fence-flags"></a>

### Fence options and CPU observation

<a id="base-fence-options"></a>
<a id="fence-barrier-options"></a>

#### D3D12_FENCE_FLAGS

```cpp
typedef enum D3D12_FENCE_FLAGS
{
    D3D12_FENCE_FLAG_NONE = 0x0,
    D3D12_FENCE_FLAG_SHARED = 0x1,
    D3D12_FENCE_FLAG_SHARED_CROSS_ADAPTER = 0x2,
    D3D12_FENCE_FLAG_NON_MONITORED = 0x4,
    D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS = 0x8,
    D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC = 0x10,
} D3D12_FENCE_FLAGS;
```

| Flag | Meaning |
| --- | --- |
| `D3D12_FENCE_FLAG_NONE` | No options are specified. |
| `D3D12_FENCE_FLAG_SHARED` | The fence is shared. |
| `D3D12_FENCE_FLAG_SHARED_CROSS_ADAPTER` | The fence is shared with another GPU adapter. |
| `D3D12_FENCE_FLAG_NON_MONITORED` | The fence is of the non-monitored type. Non-monitored fences should only be used when the adapter doesn't support monitored fences, or when a fence is shared with an adapter that doesn't support monitored fences. |
| <a id="allow-command-list-barriers"></a>`D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` | Requests support for [fence barriers](fence-barriers.md#availability). Without `D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC`, this selects a [command list scoped fence](#command-list-scoped-fences) usable with both `SignalBarrier` and `WaitBarrier`. |
| <a id="allow-queue-and-cpu-sync"></a>`D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC` | Enables [external dependencies](fence-barriers.md#external-dependencies) for fence barriers. Requires `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS`. At Tier 1, `SignalBarrier` can signal this fence, but `WaitBarrier` cannot wait on it. Prefer a command list scoped fence for local dependencies because enabling queue and CPU synchronization can significantly reduce barrier performance. |

<a id="fence-observation-requirements"></a>

#### Creation and observation requirements

`D3D12_FENCE_FLAG_SHARED_CROSS_ADAPTER` requires `D3D12_FENCE_FLAG_SHARED`. `D3D12_FENCE_FLAG_NON_MONITORED` creation requires both sharing flags and adapter support for non-monitored fences. Unsupported flag combinations fail with `E_INVALIDARG`.

Adapter fence support is described by [`DXGI_ADAPTER_DESC3::Flags`](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_6/ns-dxgi1_6-dxgi_adapter_desc3), including `DXGI_ADAPTER_FLAG3_SUPPORT_MONITORED_FENCES` and `DXGI_ADAPTER_FLAG3_SUPPORT_NON_MONITORED_FENCES`. When `IDXGIAdapter4` is available, obtain the description through [`IDXGIAdapter4::GetDesc3`](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_6/nf-dxgi1_6-idxgiadapter4-getdesc3).

See [shared fences](sharing-and-interoperability.md#sharing-synchronization).

Non-monitored fences are used for GPU-side synchronization. They do not provide the CPU progress observation operations of monitored fences. `ID3D12Fence::Signal` and `ID3D12Fence::SetEventOnCompletion` reject a non-monitored fence with `E_INVALIDARG`. `GetCompletedValue` is invalid for a non-monitored fence and returns `UINT64_MAX`. That value is not a completed-work measurement. Multi-fence CPU notification/wait also requires CPU-wait-capable fences, not non-monitored fences. Non-monitored instances do not report `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` and are not eligible for command list fence barriers.

To use a shared fence with fence barriers, explicitly request both `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` and `D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC`. Creation can fail if the device or platform cannot supply a GPU-accessible fence. A fence is eligible for fence barriers only if [`GetCreationFlags`](#fence-creation-flags) reports `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS`.

<a id="command-list-scoped-fences"></a>

### Command list scoped fences

Command List Scoped fences are fences created with the `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` bit set but without the `D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC` bit set. Command List Scoped fences are usable with `ID3D12Fence::Signal` and command list `SignalBarrier` and `WaitBarrier` methods, but cannot support `ID3D12CommandQueue::Wait`, `ID3D12CommandQueue::Signal`, or `ID3D12Fence::SetEventOnCompletion`. Command List Scoped fences are designed to efficiently manage barrier dependencies within a single command list or a set of command lists in the same `ExecuteCommandLists` scope. The primary use for Command List Scoped fences is to perform efficient split barrier operations.

`WaitBarrier` values using Command List Scoped fences must already be satisfied either by the most recent preceding `SignalBarrier` operation in the same command queue or by `ID3D12Fence::Signal` called prior to GPU timeline execution of the submitted command list containing the `WaitBarrier`.

`ID3D12Fence::GetCompletedValue` always returns UINT64_MAX for Command List Scoped fences. Signaling a Command List Scoped fence currently in use in an in-execution command list by other command list, CPU or queue is invalid.

Unlike Monitored fences, Command List Scoped fences are not internally signaled to UINT64_MAX upon device removal. However, `ID3D12Fence::GetCompletedValue` for Command List Scoped fences still returns UINT64_MAX while a device is in a removed state.

A CPU `Signal` initializes the scoped fence value before GPU use. Command list scoped fences cannot be used with [`SetEventOnMultipleFenceCompletion`](#multiple-fence-completion).

<a id="create-fence"></a>

### ID3D12Device::CreateFence

#### Declaration

```cpp
HRESULT CreateFence(
    UINT64 InitialValue,
    D3D12_FENCE_FLAGS Flags,
    REFIID riid,
    void** ppFence
);
```

#### Behavior

`CreateFence` creates a fence object.

#### Parameters

`InitialValue`

The initial value for the fence.

`Flags`

A combination of [D3D12_FENCE_FLAGS](#fence-flags)-typed values that are combined by using a bitwise OR operation. The resulting value specifies options for the fence.

`riid`

The globally unique identifier (**GUID**) for the fence interface ([ID3D12Fence](#completion)). The **REFIID**, or **GUID**, of the interface to the fence can be obtained by using the `__uuidof()` macro. For example, `__uuidof(ID3D12Fence)` will get the **GUID** of the interface to a fence.

`ppFence`

[out] A pointer to a memory block that receives a pointer to the [ID3D12Fence](#completion) interface that is used to access the fence.

`ppFence` may be `NULL` to check the fence flags without creating a fence object. This path returns `S_FALSE` when flag validation succeeds.

#### Return values

Returns `S_OK` if a fence is created, or `S_FALSE` if `ppFence` is NULL and flag validation succeeds. Failures return one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="fence-creation-flags"></a>

### ID3D12Fence1::GetCreationFlags

#### Declaration

```cpp
D3D12_FENCE_FLAGS GetCreationFlags();
```

#### Return values

`GetCreationFlags` returns the flags used to create the fence.

The result reports the fence's effective flags, which can omit a requested flag. In particular, a non-monitored instance does not report `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` even if it was requested, and is not eligible for fence barriers.

#### Remarks

The flags returned by `GetCreationFlags` are used mainly for opening a shared fence.

<a id="queue-signal"></a>

### ID3D12CommandQueue::Signal

#### Declaration

```cpp
HRESULT Signal(
    ID3D12Fence* pFence,
    UINT64 Value
);
```

#### Behavior

Use this method to set a fence value on the queue timeline. Use [ID3D12Fence::Signal](#fence-signal) to set a fence from the CPU side.

[Read-only status fences](#status-fences) cannot be signaled. Command list scoped fences cannot be used with queue `Signal`.

#### Parameters

`pFence`

A pointer to the [ID3D12Fence](#completion) object.

`Value`

The value to set the fence to.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<ins><!-- d3d12-review-inline:begin:execution:F-queue-signal-result:0:authored:migration-be169bef254a2f6a-0 -->On a functioning device, success means the runtime queued the signal. The call does not wait for [GPU completion](#fence-operations). A [native driver failure report](#native-queue-errors) need not cause this call to fail.<!-- d3d12-review-inline:end:execution:F-queue-signal-result:0:authored:migration-be169bef254a2f6a-0 --></ins>

<a id="queue-waits"></a>

### ID3D12CommandQueue::Wait

#### Declaration

```cpp
HRESULT Wait(
    ID3D12Fence* pFence,
    UINT64 Value
);
```

#### Behavior

Because a wait is being queued, the API returns immediately. It's the command queue that waits (during which time no work is executed) until the fence specified reaches the requested value.

If you want to perform a CPU-side wait (where the calling thread blocks until a fence reaches a particular value), then you should use the [`ID3D12Fence::SetEventOnCompletion`](#id3d12fenceseteventoncompletion) API in conjunction with [`WaitForSingleObject`](https://learn.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-waitforsingleobject) (or a similar API).

<ins><!-- d3d12-review-inline:begin:execution:F-queue-wait-observation:0:authored:opus-wait-scoped-exclusion -->Command list scoped fences cannot be used with queue `Wait`.<!-- d3d12-review-inline:end:execution:F-queue-wait-observation:0:authored:opus-wait-scoped-exclusion --></ins>

#### Parameters

`pFence`

A pointer to the [ID3D12Fence](#completion) object.

`Value`

The value that the command queue is waiting for the fence to reach or exceed.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<ins><!-- d3d12-review-inline:begin:execution:QF-wait-error-result:0:authored:migration-75a57957a442e24e-0 -->A [native driver failure report](#native-queue-errors) need not cause this call to fail.<!-- d3d12-review-inline:end:execution:QF-wait-error-result:0:authored:migration-75a57957a442e24e-0 --></ins>

<a id="fence-signal"></a>

### ID3D12Fence::Signal

#### Declaration

```cpp
HRESULT Signal(
    UINT64 Value
);
```

#### Behavior

Use this method to set a fence value from the CPU side. Use [ID3D12CommandQueue::Signal](#queue-signal) to set a fence from the GPU side.

<ins><!-- d3d12-review-inline:begin:execution:F-cpu-signal-completion:0:authored:migration-564976ee239c6b0b-0 -->CPU signaling does not wait for GPU work. The application must not signal a [read-only status fence](#status-fences). It may initialize a [command list scoped fence](#command-list-scoped-fences) before GPU use, but must not signal it while it is in use.<!-- d3d12-review-inline:end:execution:F-cpu-signal-completion:0:authored:migration-564976ee239c6b0b-0 --></ins>

#### Parameters

`Value`

The value to set the fence to.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12fencegetcompletedvalue"></a>

### ID3D12Fence::GetCompletedValue

#### Declaration

```cpp
UINT64 GetCompletedValue();
```

<a id="fence-completed-value"></a>

#### Return values

Returns the current value of the fence. If the device has been removed, the return value will be `UINT64_MAX`.

<ins><!-- d3d12-review-inline:begin:execution:F-completed-scope:0:authored:migration-e15bc1867be3224f-0 -->For a [status fence](#status-fences), the value tracks changes in protected content validity. For a [command list scoped fence](#command-list-scoped-fences), the method always returns `UINT64_MAX`. Calling it on a [non-monitored fence](#fence-observation-requirements) is invalid and also returns `UINT64_MAX`. Neither `UINT64_MAX` result measures GPU progress. See [device removal](#completion-lifetime).<!-- d3d12-review-inline:end:execution:F-completed-scope:0:authored:migration-e15bc1867be3224f-0 --></ins>

### Fence event notification

<ins><!-- d3d12-review-inline:begin:execution:F-removal-lifetime:2:authored:migration-0c2ba1b72e47fcfb-0 -->With a non-null `hEvent`, the application supplies and owns the [Windows event handle](https://learn.microsoft.com/en-us/windows/win32/sync/event-objects). Both methods also accept a null handle for a blocking CPU wait.<!-- d3d12-review-inline:end:execution:F-removal-lifetime:2:authored:migration-0c2ba1b72e47fcfb-0 --></ins>

<a id="id3d12fenceseteventoncompletion"></a>

#### ID3D12Fence::SetEventOnCompletion

##### Declaration

```cpp
HRESULT SetEventOnCompletion(
    UINT64 Value,
    HANDLE hEvent
);
```

##### Behavior

<ins><!-- d3d12-review-inline:begin:execution:F-event-behavior:0 -->With a non-null `hEvent`, the method registers the event for notification when the fence reaches or exceeds `Value`.<!-- d3d12-review-inline:end:execution:F-event-behavior:0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:P24:0:modified:migration-5e7648adfc8a8e45-1 -->If `hEvent` is null, the calling thread waits until the fence reaches or exceeds `Value` or the method fails.<!-- d3d12-review-inline:end:execution:P24:0:modified:migration-5e7648adfc8a8e45-1 --></ins>

This method can be safely called from multiple threads at one time.

##### Parameters

`Value`

The fence value when the event is to be signaled.

`hEvent`

A handle to the event object.

##### Return values

This method returns `E_OUTOFMEMORY` if the kernel components don’t have sufficient memory to store the event in a list. See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

<ins><!-- d3d12-review-inline:begin:execution:F-event-results:0:authored:migration-9a79c1a63a5eb695-0 -->[Device removal](#completion-lifetime) can satisfy a notification. [Command list scoped fences](#command-list-scoped-fences) do not support this method. For a [non-monitored fence](#fence-observation-requirements), the method returns `E_INVALIDARG`.<!-- d3d12-review-inline:end:execution:F-event-results:0:authored:migration-9a79c1a63a5eb695-0 --></ins>

<a id="multiple-fence-completion"></a>

#### ID3D12Device1::SetEventOnMultipleFenceCompletion

##### Declaration

```cpp
HRESULT SetEventOnMultipleFenceCompletion(
    ID3D12Fence* const* ppFences,
    const UINT64* pFenceValues,
    UINT NumFences,
    D3D12_MULTIPLE_FENCE_WAIT_FLAGS Flags,
    HANDLE hEvent
);
```

##### Behavior

<ins><!-- d3d12-review-inline:begin:execution:multi-event-behavior:0 -->The method compares each fence in `ppFences` with the corresponding threshold in `pFenceValues`. With a non-null `hEvent`, it registers the event for notification when [all or any](#multiple-fence-flags) of the thresholds are reached.<!-- d3d12-review-inline:end:execution:multi-event-behavior:0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:F-multi-null:0:modified:migration-4c710cc3c3eea8fa-1 -->If `hEvent` is null, the calling thread waits until the selected wait condition is satisfied or the method fails.<!-- d3d12-review-inline:end:execution:F-multi-null:0:modified:migration-4c710cc3c3eea8fa-1 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:F-event-pairs:0:authored:migration-1175546ac8bfc5d6-0 -->The runtime does not retain either array after the call returns.<!-- d3d12-review-inline:end:execution:F-event-pairs:0:authored:migration-1175546ac8bfc5d6-0 --></ins>

##### Parameters

`ppFences`

[in] An array of length `NumFences` that specifies the [ID3D12Fence](#completion) objects.

`pFenceValues`

[in] An array of length `NumFences` that specifies the fence values required for the event to be signaled.

`NumFences`

Specifies the number of fences to be included.

`Flags`

Specifies one of the [D3D12_MULTIPLE_FENCE_WAIT_FLAGS](#multiple-fence-flags) that determines how to proceed.

`hEvent`

A handle to the event object.

<a id="multiple-fence-flags"></a>

##### Wait selection

```cpp
typedef enum D3D12_MULTIPLE_FENCE_WAIT_FLAGS
{
    D3D12_MULTIPLE_FENCE_WAIT_FLAG_NONE = 0x0,
    D3D12_MULTIPLE_FENCE_WAIT_FLAG_ANY = 0x1,

    D3D12_MULTIPLE_FENCE_WAIT_FLAG_ALL = 0x0, // Alias, default behavior is ALL
} D3D12_MULTIPLE_FENCE_WAIT_FLAGS;
```

| Flag | Meaning |
| --- | --- |
| `D3D12_MULTIPLE_FENCE_WAIT_FLAG_NONE` | No flags are being passed. This means to use the default behavior, which is to wait for all fences before signaling the event. |
| `D3D12_MULTIPLE_FENCE_WAIT_FLAG_ANY` | Modifies behavior to indicate that the event should be signaled after any one of the fence values has been reached by its corresponding fence. |
| `D3D12_MULTIPLE_FENCE_WAIT_FLAG_ALL` | An alias for `D3D12_MULTIPLE_FENCE_WAIT_FLAG_NONE`, meaning to use the default behavior and wait for all fences. |

<a id="blocking-and-return-values"></a>

##### Return values

This method returns an `HRESULT` success or error code.

<ins><!-- d3d12-review-inline:begin:execution:F-multi-errors:0:authored:migration-216818c29b2731cb-0 -->The method returns `E_INVALIDARG` for unrecognized `Flags` bits and can return `E_OUTOFMEMORY` if allocation fails. Each fence must support CPU waits. [Non-monitored](#fence-observation-requirements) and [command list scoped](#command-list-scoped-fences) fences are ineligible. As with [single-fence notification](#id3d12fenceseteventoncompletion), device removal can satisfy the wait.<!-- d3d12-review-inline:end:execution:F-multi-errors:0:authored:migration-216818c29b2731cb-0 --></ins>

<a id="completion-lifetime"></a>

### Completion, device removal, and lifetime

<ins><!-- d3d12-review-inline:begin:execution:F-removal:0 -->Device removal signals fences that support CPU waits to `UINT64_MAX`, satisfying all outstanding thresholds on those fences. To receive a notification on removal, register an event at `UINT64_MAX` with [`SetEventOnCompletion`](#id3d12fenceseteventoncompletion).<!-- d3d12-review-inline:end:execution:F-removal:0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:F-removal-lifetime:0:authored:migration-f6f8b21626deaa77-0 -->A signaled event or a value of `UINT64_MAX` alone cannot distinguish normal completion from device removal. Check [`GetDeviceRemovedReason`](diagnostics.md#id3d12device-getdeviceremovedreason) before relying on the results of GPU work.<!-- d3d12-review-inline:end:execution:F-removal-lifetime:0:authored:migration-f6f8b21626deaa77-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:F-removal-lifetime:1:authored:migration-147abd771401b522-0 -->To use a fence value to reclaim [allocator storage](#command-storage) or release a [resource](#lifetime), signal the fence after the last relevant use. Competing CPU or queue signals must not satisfy the threshold earlier.<!-- d3d12-review-inline:end:execution:F-removal-lifetime:1:authored:migration-147abd771401b522-0 --></ins>

<a id="lifetime"></a>

## Object and resource lifetime

### Reference counting

<ins><!-- d3d12-review-inline:begin:execution:P25:0:modified:source-617293af6b81c6cf-0-0 -->Most D3D12 APIs follow COM reference counting conventions. Methods on `ID3D12GraphicsCommandList` do not retain references to the objects passed to them. Applications must not submit a recording that references a destroyed resource.<!-- d3d12-review-inline:end:execution:P25:0:modified:source-617293af6b81c6cf-0-0 --></ins>

### Resource lifetime separated from binding

<ins><!-- d3d12-review-inline:begin:execution:P26:0 -->Before freeing any resource, such as a texture, applications must
make sure the GPU has completed referencing it.<!-- d3d12-review-inline:end:execution:P26:0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:FB-resource-last-use:0:authored:migration-bfbb07032bfd9e63-0 -->The application can release a resource before the entire command list finishes if a [fence barrier](fence-barriers.md) proves that all GPU uses of the resource have completed and no later use remains. The [allocator](#allocator-reset) must still retain storage for every recording in use.<!-- d3d12-review-inline:end:execution:FB-resource-last-use:0:authored:migration-bfbb07032bfd9e63-0 --></ins>

### CPU/GPU access to mapped memory

<ins><!-- d3d12-review-inline:begin:execution:P27:0 -->Applications must synchronize CPU and GPU memory accesses. A CPU thread can [wait for a fence event](#id3d12fenceseteventoncompletion) or [poll the fence](#id3d12fencegetcompletedvalue). Polling can waste CPU time.<!-- d3d12-review-inline:end:execution:P27:0 --></ins>

<!-- d3d12-review-context:begin:execution:editorial-20261217:0:authored:persistent-mapping -->
All CPU-accessible memory types support persistent mapping. The application can call `Map` once after creating the resource and need never call [`Unmap`](resources.md#resource-unmap). It must stop using the returned pointer when it releases the last reference to the resource.

The CPU must finish writing before the GPU executes commands that read or write the same memory. The application can finish its writes before [`ExecuteCommandLists`](#execute-command-lists) or delay GPU execution with a fence.
<!-- d3d12-review-context:end:execution:editorial-20261217:0:authored:persistent-mapping -->

### Command list object destruction

Note that applications are allowed to call <ins><!-- d3d12-review-inline:begin:execution:P29:0:modified:source-8c1c17c32891fd98-0-0 -->ID3D12GraphicsCommandList<!-- d3d12-review-inline:end:execution:P29:0:modified:source-8c1c17c32891fd98-0-0 --></ins>::Reset
before previous executions of the associated command list have
completed. Additionally, applications can destroy command lists before
previous executions have completed.

<a id="recording-state-lifetime-apis"></a>

### Tracked object lifetime APIs

```cpp
typedef
enum D3D12_LIFETIME_STATE
    {
        D3D12_LIFETIME_STATE_IN_USE	= 0,
        D3D12_LIFETIME_STATE_NOT_IN_USE	= ( D3D12_LIFETIME_STATE_IN_USE + 1 )
    } 	D3D12_LIFETIME_STATE;
```

<a id="api-id3d12device5-createlifetimetracker"></a>

#### ID3D12Device5::CreateLifetimeTracker

##### Declaration

```cpp
HRESULT CreateLifetimeTracker(
    ID3D12LifetimeOwner* pOwner,
    REFIID riid,
    void** ppvTracker);
```

##### Behavior

<ins><!-- d3d12-review-inline:begin:execution:AB-id3d12device5-createlifetimetracker-contract:0:authored:migration-2dbfcf2959023275-0 -->A tracker monitors objects associated with it when they are created, including [compatibility resources](sharing-and-interoperability.md#compatibility-creation). The runtime notifies the owner through [`LifetimeStateUpdated`](#api-id3d12lifetimeowner-lifetimestateupdated).<!-- d3d12-review-inline:end:execution:AB-id3d12device5-createlifetimetracker-contract:0:authored:migration-2dbfcf2959023275-0 --></ins>

##### Parameters

<ins><!-- d3d12-review-inline:begin:execution:AB-id3d12device5-createlifetimetracker-contract:2:authored:migration-963b20beff0f89c3-0 -->`pOwner`

Supplies the lifetime callback object retained by the tracker.

`riid`

Selects the tracker interface.

`ppvTracker`

Receives its COM reference.<!-- d3d12-review-inline:end:execution:AB-id3d12device5-createlifetimetracker-contract:2:authored:migration-963b20beff0f89c3-0 --></ins>

##### Return values

<ins><!-- d3d12-review-inline:begin:execution:AB-id3d12device5-createlifetimetracker-contract:4:authored:migration-762d5e1a9f0987e2-0 -->The method returns `S_OK` on success. It can fail if allocation fails or the tracker does not support the requested interface.<!-- d3d12-review-inline:end:execution:AB-id3d12device5-createlifetimetracker-contract:4:authored:migration-762d5e1a9f0987e2-0 --></ins>

<a id="api-id3d12lifetimeowner-lifetimestateupdated"></a>

#### ID3D12LifetimeOwner::LifetimeStateUpdated

##### Declaration

```cpp
void LifetimeStateUpdated(
    D3D12_LIFETIME_STATE NewState);
```

##### Behavior

<!-- d3d12-review-context:begin:execution:AB-id3d12lifetimeowner-lifetimestateupdated-contract:0:authored:migration-d845c4aa6f392a4d-0 -->
The runtime calls the owner when the total number of observed references and uses across the tracker's objects changes from zero to nonzero or back to zero. Notifications are per tracker, not per object or command.

The runtime does not guarantee an initial notification or a dedicated callback thread. The owner and its context must remain valid while the tracker can issue notifications.
<!-- d3d12-review-context:end:execution:AB-id3d12lifetimeowner-lifetimestateupdated-contract:0:authored:migration-d845c4aa6f392a4d-0 -->

##### Parameters

<!-- d3d12-review-context:begin:execution:AB-id3d12lifetimeowner-lifetimestateupdated-contract:2:authored:migration-3e14ed6312b519ed-0 -->
`NewState`

* `D3D12_LIFETIME_STATE_IN_USE`: At least one observed reference or use exists.
* `D3D12_LIFETIME_STATE_NOT_IN_USE`: No observed references or uses remain at this transition.
<!-- d3d12-review-context:end:execution:AB-id3d12lifetimeowner-lifetimestateupdated-contract:2:authored:migration-3e14ed6312b519ed-0 -->

<a id="api-id3d12lifetimetracker-destroyownedobject"></a>

#### ID3D12LifetimeTracker::DestroyOwnedObject

##### Declaration

```cpp
HRESULT DestroyOwnedObject(
    ID3D12DeviceChild* pObject);
```

##### Behavior

<!-- d3d12-review-context:begin:execution:AB-id3d12lifetimetracker-destroyownedobject-contract:0:authored:migration-22974bb0e5fe4fa0-0 -->
Requests destruction of an object owned by this tracker and removes that
ownership association. Outstanding runtime and GPU uses still govern physical cleanup. The method does not wait for GPU work. The application must not reuse the destroyed object even if it still has a COM pointer. Destroying the tracker releases its remaining owned objects.
<!-- d3d12-review-context:end:execution:AB-id3d12lifetimetracker-destroyownedobject-contract:0:authored:migration-22974bb0e5fe4fa0-0 -->

##### Parameters

<!-- d3d12-review-context:begin:execution:AB-id3d12lifetimetracker-destroyownedobject-contract:2:authored:migration-68dc74786c67cf3c-0 -->
`pObject`

The device child owned by this tracker.
<!-- d3d12-review-context:end:execution:AB-id3d12lifetimetracker-destroyownedobject-contract:2:authored:migration-68dc74786c67cf3c-0 -->

##### Return values

<ins><!-- d3d12-review-inline:begin:execution:AB-id3d12lifetimetracker-destroyownedobject-contract:4:authored:migration-801717008a31c8e9-0 -->The method returns `S_OK` for a successful destruction request or `E_INVALIDARG` if the tracker does not own `pObject`. See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).<!-- d3d12-review-inline:end:execution:AB-id3d12lifetimetracker-destroyownedobject-contract:4:authored:migration-801717008a31c8e9-0 --></ins>

<a id="threading"></a>

## CPU threading

<ins><!-- d3d12-review-inline:begin:execution:P30:0 -->All methods on the device interface are free-threaded.<!-- d3d12-review-inline:end:execution:P30:0 --></ins>

Methods on a specific command list object are not free-threaded with
respect to each other. Applications must ensure that they never
concurrently call methods on the same command list.

Methods on a command allocator are not free-threaded with respect to
each other. Applications must ensure that they never concurrently call
methods on the same command list allocator.

All methods on the command queue are free-threaded.

<ins><!-- d3d12-review-inline:begin:execution:P30:4:modified:source-3e8ffd60ccb0c296-0-0 -->The D3D12 threading behavior is not configurable.<!-- d3d12-review-inline:end:execution:P30:4:modified:source-3e8ffd60ccb0c296-0-0 --></ins>

<a id="background-processing"></a>

## Background processing

<ins><!-- d3d12-review-inline:begin:execution:CS-background-api-intro:5:authored:migration-f243e5e87aca284a-0 -->A driver can profile a workload and use the measurements to optimize subsequent execution, for example by recompiling a pipeline state object. `SetBackgroundProcessingMode` controls this optional work. It does not disable processing required for correctness or synchronize GPU queues.<!-- d3d12-review-inline:end:execution:CS-background-api-intro:5:authored:migration-f243e5e87aca284a-0 --></ins>

```cpp
typedef
enum D3D12_BACKGROUND_PROCESSING_MODE
    {
        D3D12_BACKGROUND_PROCESSING_MODE_ALLOWED	= 0,
        D3D12_BACKGROUND_PROCESSING_MODE_ALLOW_INTRUSIVE_MEASUREMENTS	= ( D3D12_BACKGROUND_PROCESSING_MODE_ALLOWED + 1 ) ,
        D3D12_BACKGROUND_PROCESSING_MODE_DISABLE_BACKGROUND_WORK	= ( D3D12_BACKGROUND_PROCESSING_MODE_ALLOW_INTRUSIVE_MEASUREMENTS + 1 ) ,
        D3D12_BACKGROUND_PROCESSING_MODE_DISABLE_PROFILING_BY_SYSTEM	= ( D3D12_BACKGROUND_PROCESSING_MODE_DISABLE_BACKGROUND_WORK + 1 )
    } 	D3D12_BACKGROUND_PROCESSING_MODE;

typedef
enum D3D12_MEASUREMENTS_ACTION
    {
        D3D12_MEASUREMENTS_ACTION_KEEP_ALL	= 0,
        D3D12_MEASUREMENTS_ACTION_COMMIT_RESULTS	= ( D3D12_MEASUREMENTS_ACTION_KEEP_ALL + 1 ) ,
        D3D12_MEASUREMENTS_ACTION_COMMIT_RESULTS_HIGH_PRIORITY	= ( D3D12_MEASUREMENTS_ACTION_COMMIT_RESULTS + 1 ) ,
        D3D12_MEASUREMENTS_ACTION_DISCARD_PREVIOUS	= ( D3D12_MEASUREMENTS_ACTION_COMMIT_RESULTS_HIGH_PRIORITY + 1 )
    } 	D3D12_MEASUREMENTS_ACTION;
```

<a id="id3d12device6-setbackgroundprocessingmode"></a>

### ID3D12Device6::SetBackgroundProcessingMode

#### Declaration

```cpp
HRESULT SetBackgroundProcessingMode(
    D3D12_BACKGROUND_PROCESSING_MODE Mode,
    D3D12_MEASUREMENTS_ACTION MeasurementsAction,
    HANDLE hEventToSignalUponCompletion,
    BOOL* pbFurtherMeasurementsDesired);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:mode-action -->`Mode` controls future profiling and shader recompilation. `MeasurementsAction` selects what the driver should do with the measurements already collected.<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:mode-action --></ins>

<ins><!-- d3d12-review-inline:begin:execution:CS-background-api-tail:2:authored:migration-1274b8d6fe372aa7-0 -->[`D3D12_FEATURE_DATA_D3D12_OPTIONS6::BackgroundProcessingSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6) reports driver support. Without support, a valid call signals the supplied event, if any, and writes `FALSE` to `pbFurtherMeasurementsDesired` if supplied, even when no event was requested. Applications that require an idle GPU must synchronize separately.<!-- d3d12-review-inline:end:execution:CS-background-api-tail:2:authored:migration-1274b8d6fe372aa7-0 --></ins>

#### Background processing modes

`D3D12_BACKGROUND_PROCESSING_MODE_ALLOWED` is the default state, in which drivers may instrument workloads in any manner of their choosing, and may submit CPU tasks (typically PSO recompiles) to the D3D12 runtime for low priority execution.  The goal of this mode is to enable dynamic optimizations, but without impacting foreground rendering performance.

`D3D12_BACKGROUND_PROCESSING_MODE_ALLOW_INTRUSIVE_MEASUREMENTS` hints that the driver should prioritize richness and completeness of instrumentation over avoiding glitches, because the rendering currently taking place is being done specifically for training purposes and does not need to execute with usual smooth performance.  This kind of heavy-weight profiling will be used by analysis tools such as PIX.  It could also be used by benchmarks to warm the optimization state before taking their actual performance measurements, or directly by games at appropriate times (eg. pre-training the driver by rendering invisible content behind a menu).

`D3D12_BACKGROUND_PROCESSING_MODE_DISABLE_BACKGROUND_WORK` prevents the execution of background processing tasks.  When this flag is first turned on, all submitted tasks will be allowed to run to completion.

<ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:disabled-submission -->While background work is disabled, the driver may skip submission. If it calls `QueueProcessingWorkCb`, the runtime cancels the task rather than failing the submission. It invokes `pfnCancel`, if supplied, before returning. The driver need not synchronize submissions with mode changes.<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:disabled-submission --></ins>

<ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:commit-disable -->When the same call requests a commit and disables background work, the driver can submit work for that commit before returning from the mode DDI. The runtime then stops accepting new work for execution. Tasks already accepted, including those submitted for the commit, run to completion.<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:commit-disable --></ins>

The disable flag is only valid when developer mode is enabled.

`D3D12_BACKGROUND_PROCESSING_MODE_DISABLE_PROFILING_BY_SYSTEM` is a superset of the DISABLE_BACKGROUND_WORK mode, and requests a more complete disable of PGO.  In addition to suspending dynamic shader recompilation, this indicates that the driver should avoid making any behavioral changes that would perturb performance, such as dynamically tuning cache policies or compute dispatch patterns.  This is for use during profiling sessions, where an A/B comparison must provide stable timing results.

This flag is only valid when developer mode is enabled.

#### Measurement actions

`D3D12_MEASUREMENTS_ACTION_KEEP_ALL` does not request any specific change of behavior.  Previous results are still valid, and the driver may continue tracking whatever statistics are in the middle of being measured.

`D3D12_MEASUREMENTS_ACTION_COMMIT_RESULTS` hints that the workload seen so far represents the complete set of what is worth optimizing based on, for instance that a scene flythrough has finished in a benchmarking tool, or playback of the single frame being analyzed has completed in PIX. The UMD should kick off any desired background processing based on what it has seen so far, as no different work will be incoming in the near future.  After the UMD returns from a SetBackgroundProcessingMode call that specifies COMMIT_RESULTS, all currently queued background tasks will be considered part of the commit.  Once that set of tasks finishes executing, the provided hEventToSignalUponCompletion will be signaled.

If the UMD has been gathering statistics about eg. commonly used constant values, and is waiting for some threshold amount of data to be recorded before acting on this information, the commit flag should scale up whatever frequency histograms have been recorded so far to give the same result as if the normal act-now threshold had been reached after a longer period of data collection.  This is important to let PIX replay only one single frame capture, but then request a final set of optimized shaders matching that work, without having to waste time repeating a single frame many hundreds of times.

`D3D12_MEASUREMENTS_ACTION_COMMIT_RESULTS_HIGH_PRIORITY` is a superset of the COMMIT_RESULTS mode which modifies the thread scheduling behavior.  This indicates that getting background compiles done fast is more important than avoiding glitches, so the D3D12 runtime will schedule more than one task simultaneously using multiple threads, and execute these at higher than idle priority.  This boost lasts until all tasks generated by the commit have finished executing.

The high priority mode is only valid when developer mode is enabled.

`D3D12_MEASUREMENTS_ACTION_DISCARD_PREVIOUS` hints to the UMD that the workload has changed in a significant way, so any results of previous measurements are no longer meaningful.

#### Further measurements

<ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:measurement-feedback -->The driver reports whether it needs further measurements through `pbFurtherMeasurementsDesired`. For example, playback of a single frame in PIX can identify opportunities for constant folding.<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:measurement-feedback --></ins>  Once the resulting optimized shaders have been applied, further optimizations might be identified by profiling the workload again with that first round of optimization in place. <ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:steady-state -->The driver writes `FALSE` once it reaches a steady state and identifies no further optimizations. Analysis tools that replay a frame until the driver writes `FALSE` should limit the number of attempts in case the driver never reaches a steady state.<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:steady-state --></ins>

#### Parameters

<!-- d3d12-review-context:begin:execution:CS-background-api-tail:1:authored:migration-135a02da869e0a07-0 -->
`Mode`

Selects the [background processing mode](#background-processing-modes).

`MeasurementsAction`

Selects the [action for previous measurements](#measurement-actions).

`hEventToSignalUponCompletion`

Optional event signaled when the commit's background tasks finish. Must be null unless the action is `COMMIT_RESULTS` or `COMMIT_RESULTS_HIGH_PRIORITY`.

`pbFurtherMeasurementsDesired`

Optional output that receives `TRUE` if the driver requests [further measurements](#further-measurements) and `FALSE` at steady state.
<!-- d3d12-review-context:end:execution:CS-background-api-tail:1:authored:migration-135a02da869e0a07-0 -->

#### Return values

<ins><!-- d3d12-review-inline:begin:execution:CS-background-api-tail:4:authored:migration-4d576eec8e4626e9-0 -->The method returns `S_OK` on success. It can fail for invalid mode, action or event combinations, or if the runtime cannot allocate tracking storage. Modes and actions that require developer mode are invalid when developer mode is disabled.<!-- d3d12-review-inline:end:execution:CS-background-api-tail:4:authored:migration-4d576eec8e4626e9-0 --></ins>

<a id="driver-responsibilities"></a>

## Driver responsibilities

### Threading

Drivers are expected to implement the threading model described in this
document. The one exception is the atomicity of command queue operation.
<ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:queue-lock -->The runtime serializes calls on each command queue. Calls on different queues can proceed concurrently, including [`ExecuteCommandLists`](#execute-command-lists-ddi).<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:queue-lock --></ins>
Additionally, the runtime acquires the command queue lock around the
DXGI Present and Blt DDIs. Drivers can thus assume that the following
DDI calls are serialized:

- [ExecuteCommandLists](#execute-command-lists-ddi)
- [UpdateTileMappings](resources.md#update-tile-mappings)
- [CopyTileMappings](resources.md#copy-tile-mappings)

### Command list resource lifetime

<ins><!-- d3d12-review-inline:begin:execution:P32:0:modified:migration-d97db14a47d0fcdb-0 -->The [application lifetime rules](#lifetime) prevent submission of a recording that references a destroyed resource. They do not constrain destruction order. The driver must tolerate destruction of a command list after destruction of the resources, pipeline state objects or queries it references.<!-- d3d12-review-inline:end:execution:P32:0:modified:migration-d97db14a47d0fcdb-0 --></ins>

<a id="driver-recording-objects"></a>

### Driver recording objects and storage

<a id="object-model"></a>

#### Objects and recording lifetime

<ins><!-- d3d12-review-inline:begin:execution:R002:0:authored:migration-50fe45430d46c7a0-0 -->The `_0040` protocol separates command storage from the machinery that records commands. A command pool owns the storage, a command recorder performs CPU recording and a driver command list identifies the list object. The older protocol uses a driver command allocator for recording storage.<!-- d3d12-review-inline:end:execution:R002:0:authored:migration-50fe45430d46c7a0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R003:0:authored:migration-39b7e29624018428-0 -->The driver must support concurrent recording by distinct recorders targeting one pool. Each recorder can serve only one active recording at a time. At the API, [one list at a time](#command-storage) can record into an application allocator, and the application must [serialize calls](#threading) on each list.<!-- d3d12-review-inline:end:execution:R003:0:authored:migration-39b7e29624018428-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R004:0:authored:migration-00aa4b5f40af6e80-0 -->A reset associates the new recording with a recorder. Normally, closing the list releases the recorder for reuse. [Failed recordings](#failed-recording) can release it without a Close DDI. Creating an application list in the recording state can require both creation and initialization DDIs for the same recording.<!-- d3d12-review-inline:end:execution:R004:0:authored:migration-00aa4b5f40af6e80-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R005:0:authored:migration-eccc82fe8f7f5b9b-0 -->After `Close`, the pool still backs the commands. The runtime may reuse, retarget or destroy an idle recorder while those commands execute, provided the pool storage remains valid. Reusing the recorder or resetting the list neither reclaims storage nor proves GPU completion.<!-- d3d12-review-inline:end:execution:R005:0:authored:migration-eccc82fe8f7f5b9b-0 --></ins>

<a id="recording-identifiers"></a>

##### Recording generation identifiers

<ins><!-- d3d12-review-inline:begin:execution:R006:0:authored:migration-b06ba4bf78cb6d86-0 -->The `UINT64 ID` in driver list creation and reset identifies a recording
generation, not the persistent application or driver command list object.
Valid IDs must be unique within the driver device, apart from eventual
64-bit wraparound. Zero and `UINT64_MAX` are reserved; `UINT64_MAX` denotes
no current recording, including initially closed creation.<!-- d3d12-review-inline:end:execution:R006:0:authored:migration-b06ba4bf78cb6d86-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R007:0:authored:migration-19a33936eeb36382-0 -->Creation and an implicit reset that initialize the same recording may use the same ID. A subsequent application `Reset` starts a new recording with a new valid ID. The driver cannot assume a particular starting value, sequence or ordering. IDs need not be unique across devices.<!-- d3d12-review-inline:end:execution:R007:0:authored:migration-19a33936eeb36382-0 --></ins>

<a id="target-and-reclamation"></a>

##### Targets, reset and destruction

<ins><!-- d3d12-review-inline:begin:execution:R008:0:authored:migration-63b8629db96a2016-0 -->The runtime may change a recorder's pool target only while that recorder is
idle. An idle recorder may retain a stale, non-owning target identity. It does
not keep the target pool alive. Before recording resumes, the runtime must
establish a valid target association.<!-- d3d12-review-inline:end:execution:R008:0:authored:migration-63b8629db96a2016-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R009:0:authored:migration-43fe1dac5a1f4798-0 -->The runtime must not reset or destroy a pool while a CPU recording uses it or while any GPU use of its storage remains outstanding. The application must synchronize GPU completion before reclaiming the storage. Neither operation waits for completion. Reset makes the storage available for reuse. Both operations invalidate the old recordings even if the command list objects still exist. An invalidated recording must not be submitted or selected for execution.<!-- d3d12-review-inline:end:execution:R009:0:authored:migration-43fe1dac5a1f4798-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R010:0:authored:migration-37bc09b7523df7c3-0 -->Before destroying a recorder, its associated command list must be closed or
destroyed. Destroying a command list may abandon an open recording without a
preceding Close DDI. The driver must release that recording's CPU recorder
use during abandonment.<!-- d3d12-review-inline:end:execution:R010:0:authored:migration-37bc09b7523df7c3-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R011:0:authored:migration-9889a9435a6925ba-0 -->Destroying a list ends its driver object lifetime, not the lifetime of
pool-backed recordings that are still executing. Driver cleanup must also
obey the [command list resource lifetime rule](execution.md#driver-responsibilities):
referenced resources may already have been destroyed. Cleanup must not
require an implicit Close that accesses those resources.<!-- d3d12-review-inline:end:execution:R011:0:authored:migration-9889a9435a6925ba-0 --></ins>

<a id="failed-recording"></a>

##### Failed recording and recorder reuse

<ins><!-- d3d12-review-inline:begin:execution:R034:0:authored:migration-5f1bda752c08b5c9-0 -->A recording error prevents execution of the recording and further resets of that list object. Application `Close` ends recording and releases the allocator and recorder even if the runtime skips the Close DDI. If the device remains usable, a different compatible list may then use them while the failed list object still exists.<!-- d3d12-review-inline:end:execution:R034:0:authored:migration-5f1bda752c08b5c9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R035:0:authored:migration-6e93564725fe0ab6-0 -->Reporting the error does not release the recorder. Even for an [initialization error](#lifecycle-driver-errors), the runtime must wait for application `Close` or list destruction before assigning the recorder to another recording. The driver may clean up failed recording state earlier if it preserves other recordings and required object lifetimes. Retaining a reference to a recorder is distinct from using it to record commands.<!-- d3d12-review-inline:end:execution:R035:0:authored:migration-6e93564725fe0ab6-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R036:0:authored:migration-37f626e48fb3fd23-0 -->After logical closure, the driver must tolerate reuse, idle retargeting or [destruction of the recorder](#target-and-reclamation) without a Close DDI. Later cleanup of the failed list must not release, reset or invalidate a successor recording or its allocations. It must not dereference a destroyed recorder, pool or referenced resource, or require an implicit `Close`.<!-- d3d12-review-inline:end:execution:R036:0:authored:migration-37f626e48fb3fd23-0 --></ins>

<a id="private-storage"></a>

#### Private storage and errors

<ins><!-- d3d12-review-inline:begin:execution:R012:0:authored:migration-249bf3d5765b2e6c-0 -->For each allocator, pool, recorder or list, the runtime queries and allocates private driver storage before creation.<!-- d3d12-review-inline:end:execution:R012:0:authored:migration-249bf3d5765b2e6c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R013:0:authored:migration-01e3cc90b6d6e922-0 -->The actual supplied private pointer is aligned to `MEMORY_ALLOCATION_ALIGNMENT`:
16 bytes on Win64 and 8 bytes on Win32. The runtime owns this region. The
driver owns auxiliary allocations it makes for the object and must release
them during destruction. The driver's Destroy DDI does not free the supplied
runtime-owned private region.<!-- d3d12-review-inline:end:execution:R013:0:authored:migration-01e3cc90b6d6e922-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R014:0:authored:migration-3eb4b1368daa842a-0 -->Creation returns an `HRESULT`. On failure the driver must clean up its partial
initialization and auxiliary allocations. The runtime does not call Destroy
for a failed creation. After successful creation, subsequent abandonment or
initialization failure requires destruction of that successfully created
object before its supplied storage is released.<!-- d3d12-review-inline:end:execution:R014:0:authored:migration-3eb4b1368daa842a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R015:0:authored:migration-2e8ef53d8444ed12-0 -->Reset and Close DDIs report recording failures through the [deferred error callback](#lifecycle-driver-errors). Pool/allocator Reset must not wait for GPU completion.<!-- d3d12-review-inline:end:execution:R015:0:authored:migration-2e8ef53d8444ed12-0 --></ins>

<a id="recording-descriptions"></a>

#### Common recording descriptions

<a id="shared-recording-descriptions"></a>

<ins><!-- d3d12-review-inline:begin:execution:R017:0:authored:migration-10bdf368021fc950-0 -->`D3D12DDI_COMMAND_LIST_TYPE` distinguishes direct-style recording from bundles.
It is not the application's full `D3D12_COMMAND_LIST_TYPE` enumeration;
compute, copy and video API enum values must not be cast to this DDI enum.
`QueueFlags` identifies the workload capabilities of the recording machinery.
The paging flag is a driver interface flag, not an additional application
command list type.<!-- d3d12-review-inline:end:execution:R017:0:authored:migration-10bdf368021fc950-0 --></ins>

```cpp
typedef enum D3D12DDI_COMMAND_LIST_TYPE
{
    D3D12DDI_COMMAND_LIST_TYPE_DIRECT  = 0,
    D3D12DDI_COMMAND_LIST_TYPE_BUNDLE  = 1,
} D3D12DDI_COMMAND_LIST_TYPE;

typedef enum D3D12DDI_COMMAND_QUEUE_FLAGS
{
    D3D12DDI_COMMAND_QUEUE_FLAG_NONE                = 0x00000000,
    D3D12DDI_COMMAND_QUEUE_FLAG_3D                  = 0x00000001,
    D3D12DDI_COMMAND_QUEUE_FLAG_COMPUTE             = 0x00000002,
    D3D12DDI_COMMAND_QUEUE_FLAG_COPY                = 0x00000004,
    D3D12DDI_COMMAND_QUEUE_FLAG_PAGING              = 0x00000008,
    D3D12DDI_COMMAND_QUEUE_FLAG_0020_VIDEO_LEGACY   = 0x00000010, // Deprecated
    D3D12DDI_COMMAND_QUEUE_FLAG_0022_VIDEO_DECODE   = 0x00000010,
    D3D12DDI_COMMAND_QUEUE_FLAG_0022_VIDEO_PROCESS  = 0x00000020,
    D3D12DDI_COMMAND_QUEUE_FLAG_0053_VIDEO_ENCODE   = 0x00000040,

} D3D12DDI_COMMAND_QUEUE_FLAGS;

typedef enum D3D12DDI_COMMAND_LIST_FLAGS
{
    D3D12DDI_COMMAND_LIST_FLAG_NONE                             = 0x00000000,
    D3D12DDI_COMMAND_LIST_FLAG_ENABLE_MARKERS                   = 0x00000001,
    D3D12DDI_COMMAND_LIST_FLAG_0010_ENABLE_FULLPIPELINE_MARKERS = 0x00000002,
} D3D12DDI_COMMAND_LIST_FLAGS;
```

<ins><!-- d3d12-review-inline:begin:execution:R019:0:authored:migration-4c663d8e4d48a74c-0 -->`CommandListFlags` carries diagnostic-marker controls, including the full-pipeline
marker flag named with the `_0010` suffix. It is not the application's
`D3D12_COMMAND_LIST_FLAGS` creation flags type. `NodeMask` selects the list's
device node under the [device/node model](devices-and-capabilities.md#adapter-identity-and-linked-nodes).<!-- d3d12-review-inline:end:execution:R019:0:authored:migration-4c663d8e4d48a74c-0 --></ins>

<a id="legacy-allocators"></a>

<a id="command-pools"></a>

#### Command pools

```cpp
typedef enum D3D12DDI_COMMAND_POOL_FLAGS
{
    D3D12DDI_COMMAND_POOL_FLAG_NONE          = 0x00000000
} D3D12DDI_COMMAND_POOL_FLAGS;

typedef struct D3D12DDIARG_CREATE_COMMAND_POOL_0040
{
    D3D12DDI_COMMAND_POOL_FLAGS PoolFlags;
} D3D12DDIARG_CREATE_COMMAND_POOL_0040;

typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_COMMAND_POOL_SIZE_0040 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_COMMAND_POOL_0040* pArgs );
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATE_COMMAND_POOL_0040 ) ( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_COMMAND_POOL_0040* pArgs, D3D12DDI_HCOMMANDPOOL_0040 hCommandPool );
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_COMMAND_POOL_0040 ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HCOMMANDPOOL_0040 hCommandPool );
typedef VOID ( APIENTRY* PFND3D12DDI_RESET_COMMAND_POOL_0040 ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HCOMMANDPOOL_0040 hCommandPool );
```

<a id="pfnd3d12ddi_calc_private_command_pool_size_0040"></a>
<a id="pfnd3d12ddi_create_command_pool_0040"></a>
<a id="pfnd3d12ddi_destroy_command_pool_0040"></a>
<a id="pfnd3d12ddi_reset_command_pool_0040"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_COMMAND_POOL_SIZE_0040:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | Driver device receiving the call. |
| `pArgs` | `PFND3D12DDI_CALC_PRIVATE_COMMAND_POOL_SIZE_0040`, `PFND3D12DDI_CREATE_COMMAND_POOL_0040` | [in] Command pool creation description. |
| `hCommandPool` | `PFND3D12DDI_CREATE_COMMAND_POOL_0040`, `PFND3D12DDI_DESTROY_COMMAND_POOL_0040`, `PFND3D12DDI_RESET_COMMAND_POOL_0040` | Driver command pool handle. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_COMMAND_POOL_SIZE_0040:0:authored:reference-completion -->

<a id="command-recorders"></a>

#### Command recorders

<ins><!-- d3d12-review-inline:begin:execution:R022:0:authored:migration-2523247168bfe39d-0 -->Recorder creation does not begin a recording or select a target pool.<!-- d3d12-review-inline:end:execution:R022:0:authored:migration-2523247168bfe39d-0 --></ins>

```cpp
typedef enum D3D12DDI_COMMAND_RECORDER_FLAGS
{
    D3D12DDI_COMMAND_RECORDER_FLAG_NONE = 0x00000000
} D3D12DDI_COMMAND_RECORDER_FLAGS;

typedef struct D3D12DDIARG_CREATE_COMMAND_RECORDER_0040
{
    D3D12DDI_COMMAND_QUEUE_FLAGS QueueFlags;
    D3D12DDI_COMMAND_RECORDER_FLAGS RecorderFlags;
} D3D12DDIARG_CREATE_COMMAND_RECORDER_0040;

typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_COMMAND_RECORDER_SIZE_0040 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_COMMAND_RECORDER_0040* pArgs );
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATE_COMMAND_RECORDER_0040 ) ( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_COMMAND_RECORDER_0040* pArgs, D3D12DDI_HCOMMANDRECORDER_0040 hCommandRecorder );
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_COMMAND_RECORDER_0040 ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HCOMMANDRECORDER_0040 hCommandRecorder );
typedef VOID ( APIENTRY* PFND3D12DDI_COMMAND_RECORDER_SET_COMMAND_POOL_AS_TARGET_0040 ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HCOMMANDRECORDER_0040 hCommandRecorder, D3D12DDI_HCOMMANDPOOL_0040 hCommandPool );
```

<a id="pfnd3d12ddi_calc_private_command_recorder_size_0040"></a>
<a id="pfnd3d12ddi_create_command_recorder_0040"></a>
<a id="pfnd3d12ddi_destroy_command_recorder_0040"></a>
<a id="pfnd3d12ddi_command_recorder_set_command_pool_as_target_0040"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_COMMAND_RECORDER_SIZE_0040:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | Driver device receiving the call. |
| `pArgs` | `PFND3D12DDI_CALC_PRIVATE_COMMAND_RECORDER_SIZE_0040`, `PFND3D12DDI_CREATE_COMMAND_RECORDER_0040` | [in] Command recorder creation description. |
| `hCommandRecorder` | `PFND3D12DDI_CREATE_COMMAND_RECORDER_0040`, `PFND3D12DDI_DESTROY_COMMAND_RECORDER_0040`, `PFND3D12DDI_COMMAND_RECORDER_SET_COMMAND_POOL_AS_TARGET_0040` | Driver command recorder handle. |
| `hCommandPool` | `PFND3D12DDI_COMMAND_RECORDER_SET_COMMAND_POOL_AS_TARGET_0040` | Driver command pool handle. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_COMMAND_RECORDER_SIZE_0040:0:authored:reference-completion -->

<a id="command-lists"></a>

#### Command list creation and recording

<ins><!-- d3d12-review-inline:begin:execution:R025:0:authored:migration-04861f0e2eb5f338-0 -->Driver command list creation receives separate driver and runtime list handles. The creation description does not supply a pool or recorder.<!-- d3d12-review-inline:end:execution:R025:0:authored:migration-04861f0e2eb5f338-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:R026:0:authored:migration-2912c112e40123cc-0 -->`PFND3D12DDI_RESETCOMMANDLIST_0040` supplies the recorder, [recording ID](#recording-identifiers) and marker flags. The recorder must be available and have a valid target pool. The new recording leaves prior pool allocations intact. The runtime establishes [initial command list state](command-list-state.md#state-index) through separate DDIs.<!-- d3d12-review-inline:end:execution:R026:0:authored:migration-2912c112e40123cc-0 --></ins>

```cpp
typedef struct D3D12DDIARG_CREATE_COMMAND_LIST_0040
{
    D3D12DDI_COMMAND_LIST_TYPE   Type;
    D3D12DDI_COMMAND_QUEUE_FLAGS QueueFlags;
    UINT64                       ID;
    D3D12DDI_COMMAND_LIST_FLAGS  CommandListFlags;
    UINT                         NodeMask;
} D3D12DDIARG_CREATE_COMMAND_LIST_0040;

typedef struct D3D12DDIARG_RESETCOMMANDLIST_0040
{
    D3D12DDI_HCOMMANDRECORDER_0040   hDrvCommandRecorder;
    UINT64                           ID;
    D3D12DDI_COMMAND_LIST_FLAGS      CommandListFlags;
} D3D12DDIARG_RESETCOMMANDLIST_0040;

typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_COMMAND_LIST_SIZE_0040 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_COMMAND_LIST_0040* pArgs );
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATE_COMMAND_LIST_0040 ) ( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_COMMAND_LIST_0040* pArgs, D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HRTCOMMANDLIST hRTCommandList );
typedef VOID ( APIENTRY* PFND3D12DDI_RESETCOMMANDLIST_0040 )( D3D12DDI_HCOMMANDLIST hCommandList, _In_ CONST D3D12DDIARG_RESETCOMMANDLIST_0040* pArgs);
typedef VOID ( APIENTRY* PFND3D12DDI_CLOSECOMMANDLIST )( D3D12DDI_HCOMMANDLIST hCommandList );
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYCOMMANDLIST ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HCOMMANDLIST hCommandList );
```

<a id="pfnd3d12ddi_calc_private_command_list_size_0040"></a>
<a id="pfnd3d12ddi_create_command_list_0040"></a>
<a id="pfnd3d12ddi_resetcommandlist_0040"></a>
<a id="pfnd3d12ddi_closecommandlist"></a>
<a id="pfnd3d12ddi_destroycommandlist"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_COMMAND_LIST_SIZE_0040:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | `PFND3D12DDI_CALC_PRIVATE_COMMAND_LIST_SIZE_0040`, `PFND3D12DDI_CREATE_COMMAND_LIST_0040`, `PFND3D12DDI_DESTROYCOMMANDLIST` | Driver device receiving the call. |
| `pArgs` | `PFND3D12DDI_CALC_PRIVATE_COMMAND_LIST_SIZE_0040`, `PFND3D12DDI_CREATE_COMMAND_LIST_0040` | [in] Command list creation description. |
| `hCommandList` | `PFND3D12DDI_CREATE_COMMAND_LIST_0040`, `PFND3D12DDI_RESETCOMMANDLIST_0040`, `PFND3D12DDI_CLOSECOMMANDLIST`, `PFND3D12DDI_DESTROYCOMMANDLIST` | Driver command list for the operation. |
| `hRTCommandList` | `PFND3D12DDI_CREATE_COMMAND_LIST_0040` | Runtime command list handle. |
| `pArgs` | `PFND3D12DDI_RESETCOMMANDLIST_0040` | [in] Command list reset description. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_COMMAND_LIST_SIZE_0040:0:authored:reference-completion -->

<a id="lifecycle-driver"></a>
<a id="driver-responsibilities-and-error-reporting"></a>

### Recording lifecycle and error reporting

<ins><!-- d3d12-review-inline:begin:execution:A11:0:authored:migration-283a6002a66bac09-0 -->The driver may copy commands or reference their storage. When the runtime resets a command list, the driver must preserve earlier recordings and their bundle references for as long as the [allocator storage](#command-storage) remains valid.<!-- d3d12-review-inline:end:execution:A11:0:authored:migration-283a6002a66bac09-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:A13:0:authored:migration-33404920bc8a90d8-0 -->The `_0040` reset arguments identify a [recorder](#object-model) associated with a command pool. Earlier versions identify a command allocator. In both cases the runtime supplies the initial pipeline state through state setting DDIs.<!-- d3d12-review-inline:end:execution:A13:0:authored:migration-33404920bc8a90d8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:A13:1:authored:migration-189e9fefe71991a9-0 -->The runtime calls `PFND3D12DDI_CLOSECOMMANDLIST` unless a recorded error prevents it. Resetting the allocator invokes the storage reset DDI for the command pool or driver allocator.<!-- d3d12-review-inline:end:execution:A13:1:authored:migration-189e9fefe71991a9-0 --></ins>

<a id="lifecycle-driver-errors"></a>

#### Deferred recording errors

##### PFND3D12DDI_SETCOMMANDLISTERROR_CB

```cpp
typedef VOID (APIENTRY CALLBACK *PFND3D12DDI_SETCOMMANDLISTERROR_CB)( D3D12DDI_HRTCOMMANDLIST hRTCommandList, HRESULT Error );
```

<ins><!-- d3d12-review-inline:begin:execution:P42:0 -->`SetCommandListErrorCb` is used for errors encountered while executing
command list recording DDIs. There are only 3 errors which drivers
should pass to this function:<!-- d3d12-review-inline:end:execution:P42:0 --></ins>

- `E_OUTOFMEMORY`
- `D3DDDIERR_DEVICEREMOVED`
- <ins><!-- d3d12-review-inline:begin:execution:P42:1 -->`D3DDDIERR_APPLICATIONERROR`<!-- d3d12-review-inline:end:execution:P42:1 --></ins>

After the `SetCommandListErrorCb` <ins><!-- d3d12-review-inline:begin:execution:WEF-recording-error-actor:0 -->runtime callback<!-- d3d12-review-inline:end:execution:WEF-recording-error-actor:0 --></ins> is called, the runtime will drop all
calls into the driver which record commands on the specified command
list.

<ins><!-- d3d12-review-inline:begin:execution:A12:0:authored:migration-6e47056a30e897b0-0 -->`Reset` can return `S_OK` even if the driver reports an error while initializing the new recording. The runtime stores the error for [`Close`](#close) to report.<!-- d3d12-review-inline:end:execution:A12:0:authored:migration-6e47056a30e897b0-0 --></ins>

<!-- d3d12-review-context:begin:execution:A12:1:authored:migration-36b60a52240c3524-0 -->
The runtime retains the first command list error. `Close` and subsequent attempts to [reset the list](#list-reset-validation) return that error, even if the device is later removed.

The runtime preserves `E_OUTOFMEMORY` unless the device has already been removed. `D3DDDIERR_DEVICEREMOVED` and `D3DDDIERR_APPLICATIONERROR` cause device removal and translate to `DXGI_ERROR_DEVICE_REMOVED`. [`GetDeviceRemovedReason`](diagnostics.md#id3d12device-getdeviceremovedreason) reports the more specific reason.
<!-- d3d12-review-context:end:execution:A12:1:authored:migration-36b60a52240c3524-0 -->

###### Parameters

<ins><!-- d3d12-review-inline:begin:execution:ddi-parameters-PFND3D12DDI_SETCOMMANDLISTERROR_CB:0:authored:reference-completion -->`hRTCommandList`

Runtime command list handle.

`Error`

Failure code reported to the runtime.<!-- d3d12-review-inline:end:execution:ddi-parameters-PFND3D12DDI_SETCOMMANDLISTERROR_CB:0:authored:reference-completion --></ins>

<a id="work-command-handles"></a>
<a id="current-work-command-handle-representations"></a>

### Draw, dispatch and bundle command list handles

```cpp
typedef struct D3D12DDI_RUNTIME_BYPASS_HEADER
{
    const void* pInterfaceVtable;
    void*   pDriverObject;
} D3D12DDI_RUNTIME_BYPASS_HEADER;

D3D10DDI_H( D3D12DDI_API_HCOMMANDLIST )

inline D3D12DDI_HCOMMANDLIST GetDriverCommandListHandle(D3D12DDI_API_HCOMMANDLIST ApiHandle)
{
    D3D12DDI_RUNTIME_BYPASS_HEADER* pBypassHeader = (D3D12DDI_RUNTIME_BYPASS_HEADER*)ApiHandle.pDrvPrivate;
    D3D12DDI_HCOMMANDLIST hCommandList;

    hCommandList.pDrvPrivate = pBypassHeader->pDriverObject;
    return hCommandList;
}
```

<ins><!-- d3d12-review-inline:begin:execution:EF-api-handle-contract:0:authored:migration-da261d2c2fe00661-0 -->The current command list layouts are alternative representations. In `D3D12DDI_COMMAND_LIST_FUNCS_3D_0108`, the ordinary draw/dispatch entries receive `D3D12DDI_HCOMMANDLIST`. Their API-compatible counterparts in `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` instead receive `D3D12DDI_API_HCOMMANDLIST`.<!-- d3d12-review-inline:end:execution:EF-api-handle-contract:0:authored:migration-da261d2c2fe00661-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:EF-api-handle-contract:1:authored:migration-10274074fd374143-0 -->The API handle identifies the application-side object/header, not the driver's ordinary command list storage. The published `GetDriverCommandListHandle` helper obtains `pDriverObject` from that header. The driver must not treat the API handle itself as its ordinary private object pointer.<!-- d3d12-review-inline:end:execution:EF-api-handle-contract:1:authored:migration-10274074fd374143-0 --></ins>

<!-- d3d12-review-alert:begin:execution:EF-api-handle-contract:3:authored:migration-8bf93e4a377ff144-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Current member | Signature | Contract |
> | --- | --- | --- |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0108::pfnDrawInstanced` | `PFND3D12DDI_DRAWINSTANCED` | [Direct draw DDIs](vertex-processing.md#driver-draw) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0108::pfnDrawIndexedInstanced` | `PFND3D12DDI_DRAWINDEXEDINSTANCED` | [Direct draw DDIs](vertex-processing.md#driver-draw) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0108::pfnDispatch` | `PFND3D12DDI_DISPATCH` | [Ordinary dispatch DDI](compute.md#driver-dispatch) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0108::pfnExecuteBundle` | `PFND3D12DDI_EXECUTE_BUNDLE` | [Bundle execution DDI](execution.md#bundle-driver) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114::pfnDrawInstanced` | `PFND3D12DDI_DRAWINSTANCED_0114` | [Direct draw DDIs](vertex-processing.md#driver-draw) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114::pfnDrawIndexedInstanced` | `PFND3D12DDI_DRAWINDEXEDINSTANCED_0114` | [Direct draw DDIs](vertex-processing.md#driver-draw) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114::pfnDispatch` | `PFND3D12DDI_DISPATCH_0114` | [Ordinary dispatch DDI](compute.md#driver-dispatch) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114::pfnExecuteBundle` | `PFND3D12DDI_EXECUTE_BUNDLE` | [Bundle execution DDI](execution.md#bundle-driver) |

<!-- d3d12-review-alert:end:execution:EF-api-handle-contract:3:authored:migration-8bf93e4a377ff144-0 -->

<a id="protected-session-driver"></a>

### Protected session binding DDI

<a id="driver-interface"></a>

#### PFND3D12DDI_SETPROTECTEDRESOURCESESSION_0030

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_SETPROTECTEDRESOURCESESSION_0030 )( D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hProtectedResourceSession );
```

<ins><!-- d3d12-review-inline:begin:execution:CS-recording-error-protection:1:authored:migration-7806e5ee03f91e43-0 -->For [`SetProtectedResourceSession`](#api-id3d12graphicscommandlist3-setprotectedresourcesession), the runtime passes ordinary driver handles in both 3D layouts and in the video tables that support the operation. A null session handle clears the association.<!-- d3d12-review-inline:end:execution:CS-recording-error-protection:1:authored:migration-7806e5ee03f91e43-0 --></ins>

##### Parameters

<ins><!-- d3d12-review-inline:begin:execution:ddi-parameters-PFND3D12DDI_SETPROTECTEDRESOURCESESSION_0030:0:authored:reference-completion -->`hCommandList`

Driver command list for the operation.

`hProtectedResourceSession`

Driver protected resource session handle.<!-- d3d12-review-inline:end:execution:ddi-parameters-PFND3D12DDI_SETPROTECTEDRESOURCESESSION_0030:0:authored:reference-completion --></ins>

<a id="bundle-driver"></a>

### PFND3D12DDI_EXECUTE_BUNDLE

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_EXECUTE_BUNDLE )(
    D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HCOMMANDLIST hBundle );
```

<ins><!-- d3d12-review-inline:begin:execution:EF-bundle-driver-contract:0:authored:migration-860758548cfc7060-0 -->`hCommandList` identifies the parent direct command list and `hBundle` the closed bundle. Both [3D function tables](#work-command-handles) use ordinary driver handles for this DDI.<!-- d3d12-review-inline:end:execution:EF-bundle-driver-contract:0:authored:migration-860758548cfc7060-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:EF-bundle-driver-contract:1:authored:migration-39b83c4ac0464d2c-0 -->The driver chooses how to implement the bundle, for example by CPU expansion or GPU indirection. It must preserve the [recording selected by ExecuteBundle](#executebundle) across subsequent bundle resets. Report failures through the [recording error callback](#lifecycle-driver-errors).<!-- d3d12-review-inline:end:execution:EF-bundle-driver-contract:1:authored:migration-39b83c4ac0464d2c-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:execution:ddi-parameters-PFND3D12DDI_EXECUTE_BUNDLE:0:authored:reference-completion -->`hCommandList`

Driver command list for the operation.

`hBundle`

Driver command list handle of the bundle to execute.<!-- d3d12-review-inline:end:execution:ddi-parameters-PFND3D12DDI_EXECUTE_BUNDLE:0:authored:reference-completion --></ins>

<a id="execute-command-lists-ddi"></a>

### PFND3D12DDI_EXECUTECOMMANDLISTS

UMD's `PFND3D12DDI_EXECUTECOMMANDLISTS` function executes an array of command lists submitted by an application.

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_EXECUTECOMMANDLISTS ) (
    D3D12DDI_HCOMMANDQUEUE hCommandQueue,
    UINT Count,
    _In_reads_(Count) CONST D3D12DDI_HCOMMANDLIST* pCommandLists
    );
```

See [submission ordering and recording lifetime](execution.md#execute-command-lists) and [driver recording objects](execution.md#object-model).

Drivers must implement command list execution DDIs in a free threaded
manner so that multiple queues can accept command lists for execution
concurrently.

<ins><!-- d3d12-review-inline:begin:execution:QT-I03:0:modified:migration-c1350bd416c80220-0 -->On a kernel-mediated submission path, when the command list execution DDI<!-- d3d12-review-inline:end:execution:QT-I03:0:modified:migration-c1350bd416c80220-0 --></ins> is called, the driver must immediately
call the command buffer submission callback. Drivers may not defer
submission of command buffers until a later time.

<ins><!-- d3d12-review-inline:begin:execution:QT-N04:0:authored:migration-2aee6c96187e4490-0 -->If the driver cannot resolve an execution failure during the submission attempt, it must report device failure through [`PFND3D12DDI_SETERROR_CB`](#native-queue-errors). A failed submission callback can be handled during the attempt. The driver cannot return a recoverable execution error to the application or defer it to `Close`.<!-- d3d12-review-inline:end:execution:QT-N04:0:authored:migration-2aee6c96187e4490-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:execution:ddi-parameters-PFND3D12DDI_EXECUTECOMMANDLISTS:0:authored:reference-completion -->`hCommandQueue`

Driver command queue for the operation.

`Count`

Number of entries in `pCommandLists`.

`pCommandLists`

[in] Array of `Count` driver command list handles to execute.<!-- d3d12-review-inline:end:execution:ddi-parameters-PFND3D12DDI_EXECUTECOMMANDLISTS:0:authored:reference-completion --></ins>

<a id="submission-driver"></a>

<a id="driver-submission-transport"></a>

### Driver submission transport

<a id="shared-callback-contract"></a>

#### Common callback contract and handle domains

<a id="shared-callback-contract-and-handle-domains"></a>

<ins><!-- d3d12-review-inline:begin:execution:QT-N05:0:authored:migration-6c0866cc390b6ee2-0 -->The common callbacks are supplied through the device's `pKTCallbacks`
`D3DDDI_DEVICECALLBACKS` table. Their first `HANDLE hDevice` identifies the
runtime device callback context, not a UMD-private `D3D12DDI_HDEVICE` or an
application command queue. See
[runtime callback storage](devices-and-capabilities.md#callback-storage) for table lifetimes and
[driver device creation](devices-and-capabilities.md#pfnd3d12ddi_createdevice_0003-and-pfnd3d12ddi_createdevice_0109) for callback interface selection.<!-- d3d12-review-inline:end:execution:QT-N05:0:authored:migration-6c0866cc390b6ee2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QT-N06:0:authored:migration-f0ae94f4694dbaf6-0 -->Context and hardware queue `HANDLE` values returned by these D3D12 runtime
callbacks are opaque runtime handles. The runtime translates them to kernel
handles when performing the operation. In contrast, returned `D3DKMT_HANDLE`
synchronization object values are OS synchronization object handles. Neither
kind is interchangeable with a UMD private fence handle.<!-- d3d12-review-inline:end:execution:QT-N06:0:authored:migration-f0ae94f4694dbaf6-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QT-N07:0:authored:migration-27870efc7b76f4e5-0 -->Array counts must match the supplied arrays and respect fixed capacities. Reserved flag bits must be zero. Each callback returns an `HRESULT` for its operation. On some device removal paths the callback can still return `S_OK` after device failure.<!-- d3d12-review-inline:end:execution:QT-N07:0:authored:migration-27870efc7b76f4e5-0 --></ins>

<a id="internal-contexts"></a>

#### UMD-internal contexts and hardware queues

```cpp
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_CREATECONTEXTCB)(
    _In_ HANDLE hDevice, _Inout_ D3DDDICB_CREATECONTEXT* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_CREATECONTEXTVIRTUALCB)(
    _In_ HANDLE hDevice, _Inout_ D3DDDICB_CREATECONTEXTVIRTUAL* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_DESTROYCONTEXTCB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_DESTROYCONTEXT* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_CREATEHWQUEUECB)(
    _In_ HANDLE hDevice, _Inout_ D3DDDICB_CREATEHWQUEUE* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_DESTROYHWQUEUECB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_DESTROYHWQUEUE* pArgs);
```

<ins><!-- d3d12-review-inline:begin:execution:QT-N09:0:authored:migration-2496c0c943e10fb6-0 -->The common CreateContext forms create device-associated contexts for driver
internal work. Both supply node ordinal, engine affinity, context flags and
private KMD data, returning `hContext`. The non-virtual form additionally
returns the software submission command buffer and allocation/patch lists.
The virtual form creates a GPU virtual address context. These are distinct
from [queue/group-associated context callbacks](command-queues.md#context-creation-callbacks).<!-- d3d12-review-inline:end:execution:QT-N09:0:authored:migration-2496c0c943e10fb6-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QT-N10:0:authored:migration-9be6fa0ead3b77f2-0 -->CreateHwQueue supplies a context handle and hardware queue flags/private
data, and returns a hardware queue handle plus its progress fence handle and
CPU/GPU addresses. At the `_0050` queue/group interface, the common creation
callback is for internal contexts, not for creating a global hardware queue
against a context owned by an application queue or scheduling group.<!-- d3d12-review-inline:end:execution:QT-N10:0:authored:migration-9be6fa0ead3b77f2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QT-N11:0:authored:migration-bfa7ca8a1db0a897-0 -->The UMD destroys its internal contexts and hardware queues through the matching common Destroy callbacks. Unlike the [legacy compatibility callback](command-queues.md#legacy-destroy-context), these callbacks destroy the objects. `DestroyContext` rejects contexts owned by an application queue or scheduling group. `DestroyHwQueue` rejects both contexts and hardware queues owned by either. The UMD must respect the [creation window](command-queues.md#context-creation-window) and runtime ownership of application-associated objects.<!-- d3d12-review-inline:end:execution:QT-N11:0:authored:migration-bfa7ca8a1db0a897-0 --></ins>

If the specified context has not finished the work that is currently queued to it, the `pfnDestroyContextCb` function blocks until the context finishes its work and then returns.

<a id="pfnd3dddi_createcontextcb"></a>
<a id="pfnd3dddi_createcontextvirtualcb"></a>
<a id="pfnd3dddi_destroycontextcb"></a>
<a id="pfnd3dddi_createhwqueuecb"></a>
<a id="pfnd3dddi_destroyhwqueuecb"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3DDDI_CREATECONTEXTCB:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3DDDI_CREATECONTEXTCB` | [in, out] Context creation inputs and returned context and submission buffer information. |
| `pArgs` | `PFND3DDDI_CREATECONTEXTVIRTUALCB` | [in, out] Virtual-address context creation inputs and returned context handle. |
| `pArgs` | `PFND3DDDI_DESTROYCONTEXTCB` | [in] Context destruction request. |
| `pArgs` | `PFND3DDDI_CREATEHWQUEUECB` | [in, out] Hardware queue creation inputs and returned queue and progress fence information. |
| `pArgs` | `PFND3DDDI_DESTROYHWQUEUECB` | [in] Hardware queue destruction request. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3DDDI_CREATECONTEXTCB:0:authored:reference-completion -->

<a id="kernel-submission"></a>

#### Kernel-mediated command buffer submission

```cpp
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_RENDERCB)(
    _In_ HANDLE hDevice, _Inout_ D3DDDICB_RENDER* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SUBMITCOMMANDCB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SUBMITCOMMAND* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SUBMITCOMMANDTOHWQUEUECB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SUBMITCOMMANDTOHWQUEUE* pArgs);
```

The `pfnRenderCb` function submits the current command buffer for rendering to the display miniport driver.

<ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:gpuva-submission -->For contexts that support GPU virtual addressing, the driver generates commands in user mode, manages its own command buffer pool and uses `pfnSubmitCommandCb`. These contexts do not use the legacy allocation or patch location lists.<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:gpuva-submission --></ins>

`pfnSubmitCommandCb` replaces the old [pfnRenderCb](#kernel-submission) for such contexts and must be used in its place. Contexts that operate in legacy patch mode must continue to use the old `pfnRenderCb`.

Although the user mode driver doesn't generate patch locations it must still generate a list of the primaries that are being written to. <ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:written-primaries -->The video memory manager uses this list of written primaries to identify the primary allocations each command buffer writes.<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:written-primaries --></ins> This information is used to synchronize rendering to the primaries with `Flip` operations.

<!-- d3d12-review-alert:begin:execution:QT-N13:0:authored:migration-3e9f020e9f13d96a-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Callback | Request and result responsibilities |
> |---|---|
> | `PFND3DDDI_RENDERCB` | Supply the context, command offset/byte length, allocation and patch counts, broadcast contexts and any resize requests in `D3DDDICB_RENDER`. The in/out payload returns the next command buffer/list information for continued legacy recording. |
> | `PFND3DDDI_SUBMITCOMMANDCB` | Supply GPU command address/length, broadcast contexts, written primaries and submission private data in `D3DDDICB_SUBMITCOMMAND`. Broadcast contexts must belong to one queue and must not be owned by a scheduling group. |
> | `PFND3DDDI_SUBMITCOMMANDTOHWQUEUECB` | Supply the hardware queue handle, command address/length, progress fence ID, written primaries and private data in `D3DDDICB_SUBMITCOMMANDTOHWQUEUE`. The runtime translates the hardware queue handle and performs the kernel submission. |

<!-- d3d12-review-alert:end:execution:QT-N13:0:authored:migration-3e9f020e9f13d96a-0 -->

<ins><!-- d3d12-review-inline:begin:execution:QT-N14:0:authored:migration-f4d00d8e0f68f7be-0 -->Submission private data is input to the KMD. The runtime may augment the submitted written-primary set with tracked application references.<!-- d3d12-review-inline:end:execution:QT-N14:0:authored:migration-f4d00d8e0f68f7be-0 --></ins>

<a id="pfnd3dddi_rendercb"></a>
<a id="pfnd3dddi_submitcommandcb"></a>
<a id="pfnd3dddi_submitcommandtohwqueuecb"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3DDDI_RENDERCB:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3DDDI_RENDERCB` | [in, out] Command submission inputs and returned recording buffer and list information. |
| `pArgs` | `PFND3DDDI_SUBMITCOMMANDCB` | [in] GPU virtual-address command submission request. |
| `pArgs` | `PFND3DDDI_SUBMITCOMMANDTOHWQUEUECB` | [in] Hardware queue command submission request. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3DDDI_RENDERCB:0:authored:reference-completion -->

<a id="fence-driver-objects"></a>

### Fence driver objects and backing

<a id="fence-creation-descriptions"></a>

#### Fence backing and creation descriptions

```cpp
typedef struct D3D12DDI_FENCE_PLACEMENT
{
    D3DGPU_VIRTUAL_ADDRESS BaseAddress;
} D3D12DDI_FENCE_PLACEMENT;

typedef enum D3D12DDI_FENCE_FLAGS
{
    D3D12DDI_FENCE_FLAG_NONE           = 0x0,
    D3D12DDI_FENCE_FLAG_BOTTOM_OF_PIPE = 0x1,
} D3D12DDI_FENCE_FLAGS;

typedef struct D3D12DDI_FENCE
{
    D3D12DDI_FENCE_PLACEMENT FenceValue;
    D3D12DDI_FENCE_PLACEMENT FenceMonitoredValue;
    D3D12DDI_FENCE_FLAGS Flags;
} D3D12DDI_FENCE;

typedef enum D3D12DDI_FENCE_TYPE_0112 {
   D3D12DDI_FENCE_TYPE_MONITORED = 0,
   D3D12DDI_FENCE_TYPE_NATIVE = 1,
   D3D12DDI_FENCE_TYPE_OPENED_NATIVE = 2,
   D3D12DDI_FENCE_TYPE_COMMAND_LIST_SCOPED = 3,
} D3D12DDI_FENCE_TYPE_0112;
```

<ins><!-- d3d12-review-inline:begin:execution:QF-U02:0:authored:migration-0879b98cbdc4f559-0 -->`FenceValue.BaseAddress` describes the value's GPU placement when supplied.
`FenceMonitoredValue` is a retained, unused placement in this contract. The
runtime supplies a zero `BaseAddress` there. It does not identify a second
usable GPU location.<!-- d3d12-review-inline:end:execution:QF-U02:0:authored:migration-0879b98cbdc4f559-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-U03:0:authored:migration-3e3254200de4203f-0 -->`Flags` is also retained and unused in this contract. Despite its name,
`BOTTOM_OF_PIPE` adds no signal-placement, ordering or completion behavior
beyond the [queue timeline and ordering rules](execution.md#fence-operations).<!-- d3d12-review-inline:end:execution:QF-U03:0:authored:migration-3e3254200de4203f-0 --></ins>

```cpp
typedef struct D3D12DDI_COMMAND_LIST_SCOPED_FENCE
{
    UINT64 **ppFenceValue;
} D3D12DDI_COMMAND_LIST_SCOPED_FENCE;
```

```cpp

typedef struct D3D12DDIARG_CREATE_FENCE_0116
{
   D3D12DDI_FENCE_TYPE_0112 FenceType;
   union {
      D3D12DDI_FENCE MonitoredFenceArgs;
      D3DKMT_CREATENATIVEFENCE *pNativeFenceArgs;
      D3DKMT_OPENNATIVEFENCEFROMNTHANDLE *pNativeFenceOpenArgs;
      D3D12DDI_COMMAND_LIST_SCOPED_FENCE CLScopedFenceArgs;
   };
} D3D12DDIARG_CREATE_FENCE_0116;
```

<ins><!-- d3d12-review-inline:begin:execution:QF-U05:0:authored:migration-d6e9ffb1e829d7d3-0 -->`FenceType` selects the active union member and the
[creation protocol](#fence-creation-lifecycle). Command list scoped creation
requires the applicable [fence barrier support and API flags](execution.md#fence-flags). The [size query rules](#fence-private-sizing) determine which
description fields are valid during sizing, independently of creation.<!-- d3d12-review-inline:end:execution:QF-U05:0:authored:migration-d6e9ffb1e829d7d3-0 --></ins>

<a id="fence-private-sizing"></a>

#### Fence private size queries

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEFENCESIZE_0116 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_FENCE_0116* pArgs );
```

<ins><!-- d3d12-review-inline:begin:execution:QF-S03:0:authored:migration-820d6a265bb94d68-0 -->The runtime supplies only `FenceType` to the `_0116` size query. It zero-initializes the rest of the description. The driver must compute the size without reading the creation payload or dereferencing the null pointers for native creation, native opening or command list scoped output.<!-- d3d12-review-inline:end:execution:QF-S03:0:authored:migration-820d6a265bb94d68-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-S04:0:authored:migration-75bf8382e9a49ac7-0 -->For `D3D12DDI_FENCE_TYPE_OPENED_NATIVE`, the returned size must accommodate
both opened-native and monitored fence creation. The runtime may use that
same private allocation for `D3D12DDI_FENCE_TYPE_MONITORED` creation after a
failed native open attempt, without another size query or reallocation.<!-- d3d12-review-inline:end:execution:QF-S04:0:authored:migration-75bf8382e9a49ac7-0 --></ins>

<a id="pfnd3d12ddi_calcprivatefencesize_0116"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3D12DDI_CALCPRIVATEFENCESIZE_0116:0:authored:reference-completion -->
| Parameter | Description |
| --- | --- |
| `hDevice` | Driver device receiving the call. |
| `pArgs` | [in] Fence creation description. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3D12DDI_CALCPRIVATEFENCESIZE_0116:0:authored:reference-completion -->

<a id="fence-creation-lifecycle"></a>

#### Fence creation and destruction

<ins><!-- d3d12-review-inline:begin:execution:QF-FN03:0:authored:migration-3c2dde70f644169a-0 -->The runtime uses `CreateFence` to initialize driver state for both newly created and opened shared fences. The negotiated device table selects the DDI revision. The application request and OS and device capabilities determine `FenceType`.<!-- d3d12-review-inline:end:execution:QF-FN03:0:authored:migration-3c2dde70f644169a-0 --></ins>

```cpp

typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEFENCE_0116 )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HFENCE hFence, D3D12DDI_HRTFENCE hRTFence, _In_ CONST D3D12DDIARG_CREATE_FENCE_0116* pArgs );

typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYFENCE )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HFENCE hFence );
```

<ins><!-- d3d12-review-inline:begin:execution:QF-FN05:0:authored:migration-6448b71e13625df4-0 -->The runtime supplies private fence storage aligned to 16 bytes on Win64 and 8 bytes on Win32. The driver initializes it and must not free it.<!-- d3d12-review-inline:end:execution:QF-FN05:0:authored:migration-6448b71e13625df4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-FN06:0:authored:migration-3980bf27fea3264e-0 -->In the runtime's
monitored fence creation path, `FenceValue.BaseAddress` supplies the available
GPU address, `FenceMonitoredValue.BaseAddress` is zero and `Flags` is
`D3D12DDI_FENCE_FLAG_BOTTOM_OF_PIPE`. A zero value address supplies no GPU
backing location.<!-- d3d12-review-inline:end:execution:QF-FN06:0:authored:migration-3980bf27fea3264e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-FN07:0:authored:migration-38ebe97c125051e9-0 -->Creation receives `D3D12DDI_HRTFENCE`, the runtime fence association used
by the native callbacks. `FenceType` selects the creation payload.<!-- d3d12-review-inline:end:execution:QF-FN07:0:authored:migration-38ebe97c125051e9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-FN08:0:authored:migration-3256511caa611235-0 -->For the callback that creates or opens this runtime-associated native fence,
the UMD supplies the received `hRTFence`. A null callback association instead
denotes a separate UMD-internal object, with the distinct ownership described
in the [native callback contract](#native-fence-callbacks).<!-- d3d12-review-inline:end:execution:QF-FN08:0:authored:migration-3256511caa611235-0 --></ins>

<!-- d3d12-review-context:begin:execution:QF-FN09:0:authored:migration-19afd8ac24e64ce9-0 -->
| `FenceType` | Creation payload and UMD responsibility |
|---|---|
| `D3D12DDI_FENCE_TYPE_MONITORED` | Consume `MonitoredFenceArgs`, the runtime-supplied monitored backing description. The runtime manages the associated OS synchronization object. |
| `D3D12DDI_FENCE_TYPE_NATIVE` | Use `pNativeFenceArgs` with the native create callback to create the OS object and obtain its handle/mappings. |
| `D3D12DDI_FENCE_TYPE_OPENED_NATIVE` | Use `pNativeFenceOpenArgs` with the [native open callback](#native-fence-callbacks) to open the shared fence. |
| `D3D12DDI_FENCE_TYPE_COMMAND_LIST_SCOPED` | Return the scoped CPU value address through `CLScopedFenceArgs.ppFenceValue`, as defined below. |
<!-- d3d12-review-context:end:execution:QF-FN09:0:authored:migration-19afd8ac24e64ce9-0 -->

<ins><!-- d3d12-review-inline:begin:execution:QF-FN10:0:authored:migration-0e3132105b0b7fe4-0 -->`pNativeFenceOpenArgs` supplies the shared open request, and the UMD
calls the native open callback to perform the open and exchange private data.
The [native callback ownership and failure rules](#native-fence-callbacks)
apply. An opened-native failure and monitored retry must also satisfy the
[sizing envelope](#fence-private-sizing).<!-- d3d12-review-inline:end:execution:QF-FN10:0:authored:migration-0e3132105b0b7fe4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-FN11:0:authored:migration-c8177635598329ef-0 -->The driver unwinds failed fence creation. Successfully created fence objects receive destruction, including when later runtime initialization fails. DestroyFence releases driver-owned state without freeing runtime-supplied storage or runtime-owned OS objects.<!-- d3d12-review-inline:end:execution:QF-FN11:0:authored:migration-c8177635598329ef-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-FN12:0:authored:migration-b801520f175964de-0 -->The runtime calls `DestroyFence` before releasing its ownership of the OS object. Monitored, native and command list scoped fences on these paths have driver objects. The runtime can manage a legacy non-monitored fence without calling the driver to create or destroy a fence object.<!-- d3d12-review-inline:end:execution:QF-FN12:0:authored:migration-b801520f175964de-0 --></ins>

<a id="pfnd3d12ddi_createfence_0116"></a>
<a id="pfnd3d12ddi_destroyfence"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3D12DDI_CREATEFENCE_0116:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | Driver device receiving the call. |
| `hFence` | All | Driver fence handle. |
| `hRTFence` | `PFND3D12DDI_CREATEFENCE_0116` | Runtime fence handle. |
| `pArgs` | `PFND3D12DDI_CREATEFENCE_0116` | [in] Fence creation description. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3D12DDI_CREATEFENCE_0116:0:authored:reference-completion -->

<a id="scoped-fence-output"></a>

#### Command list scoped fence output

Unlike other fence creation DDI args, the `D3D12DDI_COMMAND_LIST_SCOPED_FENCE` arguments have an output parameter, expecting the driver to provide the CPU address of the CL-scoped fence. The driver-provided address contains the most current CL-Scoped fence value at the start and end of command buffer execution. It is not expected that this address is updated as the fence is signaled during command buffer execution on the GPU.

<ins><!-- d3d12-review-inline:begin:execution:QF-FN15:0:authored:migration-8d680db6182022ac-0 -->On success, the driver must write the address of a writable, suitably aligned `UINT64` through `ppFenceValue`. The address must be non-null and remain valid until fence destruction. The runtime writes the initial value after creation and updates it for CPU `Signal` calls. The driver chooses how to allocate the storage and retains ownership of driver-managed backing.<!-- d3d12-review-inline:end:execution:QF-FN15:0:authored:migration-8d680db6182022ac-0 --></ins>

<a id="native-fence-callbacks"></a>

#### Native fence creation and opening callbacks

<ins><!-- d3d12-review-inline:begin:execution:QF-C01:0:authored:migration-eb7a4fba4345b77e-0 -->The native fence callbacks create or open OS synchronization objects and exchange private data with the KMD.<!-- d3d12-review-inline:end:execution:QF-C01:0:authored:migration-eb7a4fba4345b77e-0 --></ins>

```cpp
typedef HRESULT (APIENTRY CALLBACK *PFND3D12DDI_CREATENATIVEFENCE_CB_0112)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HRTFENCE hRTFence,
    _Inout_ D3DKMT_CREATENATIVEFENCE *pArgs
);

typedef HRESULT (APIENTRY CALLBACK *PFND3D12DDI_OPENNATIVEFENCE_CB_0116)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HRTFENCE hRTFence,
    _Inout_ D3DKMT_OPENNATIVEFENCEFROMNTHANDLE *pArgs
);
```

<ins><!-- d3d12-review-inline:begin:execution:QF-C03:0:authored:migration-36a40f919fbd1360-0 -->`hRTDevice` identifies the runtime device. `hRTFence` associates the operation with a runtime fence or is null for a driver-internal fence. `pArgs` supplies a native creation request or a shared NT handle open request. On success it receives the OS synchronization object handle, fence mappings and updated private driver data. The callback returns an `HRESULT` for that operation.<!-- d3d12-review-inline:end:execution:QF-C03:0:authored:migration-36a40f919fbd1360-0 --></ins>

<a id="ownership"></a>

##### Ownership

<ins><!-- d3d12-review-inline:begin:execution:QF-C04:0:authored:migration-dd05adadba454ae1-0 -->With a non-null `hRTFence`, the runtime adopts the created or opened OS
synchronization object and owns its release. The UMD owns its driver-side
state and auxiliary allocations, not independent destruction of that
runtime-associated OS object.<!-- d3d12-review-inline:end:execution:QF-C04:0:authored:migration-dd05adadba454ae1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-C05:0:authored:migration-5041d54a932e3b4b-0 -->With a null `hRTFence`, the UMD creates or opens a native fence for internal use. The UMD must release the returned OS synchronization object through the appropriate destruction path.<!-- d3d12-review-inline:end:execution:QF-C05:0:authored:migration-5041d54a932e3b4b-0 --></ins>

<a id="native-fence-creation-failure"></a>

##### Failure after callback success

<ins><!-- d3d12-review-inline:begin:execution:QF-C06:0:authored:migration-1eccc7d1ab3e0e0a-0 -->A successful runtime callback does not commit CreateFence to success. If CreateFence fails, the driver unwinds its state without relying on DestroyFence.<!-- d3d12-review-inline:end:execution:QF-C06:0:authored:migration-1eccc7d1ab3e0e0a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-C07:0:authored:migration-1809760909d56bde-0 -->The runtime releases adopted OS objects when creation is abandoned and before retrying another representation. A retry must meet the [private sizing requirements](#fence-private-sizing).<!-- d3d12-review-inline:end:execution:QF-C07:0:authored:migration-1809760909d56bde-0 --></ins>

<a id="pfnd3d12ddi_createnativefence_cb_0112"></a>
<a id="pfnd3d12ddi_opennativefence_cb_0116"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3D12DDI_CREATENATIVEFENCE_CB_0112:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hRTDevice` | All | Runtime device callback context. |
| `hRTFence` | All | Runtime fence handle. |
| `pArgs` | `PFND3D12DDI_CREATENATIVEFENCE_CB_0112` | [in, out] Native fence creation inputs and returned OS fence information. |
| `pArgs` | `PFND3D12DDI_OPENNATIVEFENCE_CB_0116` | [in, out] Shared fence NT handle, private data and returned OS fence information. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3D12DDI_CREATENATIVEFENCE_CB_0112:0:authored:reference-completion -->

<a id="native-shared-callback"></a>

#### Native fence callback selection

<ins><!-- d3d12-review-inline:begin:execution:QT-N24:0:authored:migration-a6a144d9688c1d5c-0 -->The common `D3DDDI_DEVICECALLBACKS` table does not supply `PFND3DDDI_CREATENATIVEFENCECB`. For both runtime-associated and driver-internal fences, use the [D3D12 native fence callbacks](#native-fence-callbacks), which take a runtime fence association. The generic signature below is distinct.<!-- d3d12-review-inline:end:execution:QT-N24:0:authored:migration-a6a144d9688c1d5c-0 --></ins>

##### PFND3DDDI_CREATENATIVEFENCECB

```cpp
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_CREATENATIVEFENCECB)(
    _In_ HANDLE hDevice, _Inout_ D3DKMT_CREATENATIVEFENCE* pArgs);
```

###### Parameters

<ins><!-- d3d12-review-inline:begin:execution:ddi-parameters-PFND3DDDI_CREATENATIVEFENCECB:0:authored:reference-completion -->`hDevice`

[in] Runtime device callback context.

`pArgs`

[in, out] Native fence creation inputs and returned OS fence information.<!-- d3d12-review-inline:end:execution:ddi-parameters-PFND3DDDI_CREATENATIVEFENCECB:0:authored:reference-completion --></ins>

<a id="queue-signal-wait"></a>

### Queue Signal and Wait DDIs

<ins><!-- d3d12-review-inline:begin:execution:QF-T01:0:authored:migration-848bc7d31fcecf81-0 -->The runtime passes the driver queue handle and `D3D12DDIARG_FENCE_OPERATION` for [queue `Signal`](#queue-signal) and [queue `Wait`](#queue-waits). `Fence` and `Value` specify the operation. The driver writes `PhysicalAdapterMask` on the non-native broadcast path described below. [Synchronization-only queues](#synchronization-only-queues) have no driver queue object.<!-- d3d12-review-inline:end:execution:QF-T01:0:authored:migration-848bc7d31fcecf81-0 --></ins>

```cpp
typedef struct D3D12DDIARG_FENCE_OPERATION
{
    D3D12DDI_HFENCE Fence;
    UINT64 Value;
    UINT PhysicalAdapterMask;
} D3D12DDIARG_FENCE_OPERATION;

typedef void( APIENTRY* PFND3D12DDI_SIGNAL_FENCE )( D3D12DDI_HCOMMANDQUEUE hCommandQueue, D3D12DDIARG_FENCE_OPERATION* pArgs);
typedef void( APIENTRY* PFND3D12DDI_WAIT_FOR_FENCE )( D3D12DDI_HCOMMANDQUEUE hCommandQueue, D3D12DDIARG_FENCE_OPERATION* pArgs);
```

<ins><!-- d3d12-review-inline:begin:execution:QF-T03:0:authored:migration-4190a55c3e135e65-0 -->For a native fence, the UMD must queue the operation or arrange its submission before returning, without relying on a later application call. Depending on the submission mode, it uses the runtime or OS interface or submits a GPU operation. The runtime ignores `PhysicalAdapterMask` and does not append a second kernel signal or wait.<!-- d3d12-review-inline:end:execution:QF-T03:0:authored:migration-4190a55c3e135e65-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-T04:0:authored:migration-b8b86a83569a0762-0 -->For a non-native fence, the runtime can submit the operation directly. With implicit multi-GPU handling, the runtime can instead call the DDI to obtain a broadcast mask and then submit the operation to the selected kernel contexts or hardware queues.<!-- d3d12-review-inline:end:execution:QF-T04:0:authored:migration-b8b86a83569a0762-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-T05:0:authored:migration-1db76fe807fd7167-0 -->On the broadcast path, `PhysicalAdapterMask` selects physical adapters rather than application nodes. The driver must select at least one eligible context or hardware queue. A zero mask or a mask that selects no eligible target is invalid.<!-- d3d12-review-inline:end:execution:QF-T05:0:authored:migration-1db76fe807fd7167-0 --></ins>

<a id="pfnd3d12ddi_signal_fence"></a>
<a id="pfnd3d12ddi_wait_for_fence"></a>

#### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3D12DDI_SIGNAL_FENCE:0:authored:reference-completion -->
| Parameter | Description |
| --- | --- |
| `hCommandQueue` | Driver command queue for the operation. |
| `pArgs` | Fence handle and value for the queue operation. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3D12DDI_SIGNAL_FENCE:0:authored:reference-completion -->

<a id="native-queue-errors"></a>

#### Failure reporting for native operations

<ins><!-- d3d12-review-inline:begin:execution:QF-E01:0:authored:migration-2b0c878e236238b2-0 -->If the UMD cannot arrange a native fence signal or wait, it must report device failure through `PFND3D12DDI_SETERROR_CB`, including when it runs out of memory. The failure is not a recoverable operation result or a recording error deferred to `Close`.<!-- d3d12-review-inline:end:execution:QF-E01:0:authored:migration-2b0c878e236238b2-0 --></ins>

##### PFND3D12DDI_SETERROR_CB

```cpp
typedef VOID (APIENTRY CALLBACK *PFND3D12DDI_SETERROR_CB)( D3D10DDI_HRTDEVICE hRTDevice, HRESULT Error );
```

<ins><!-- d3d12-review-inline:begin:execution:QF-E03:0:authored:migration-691b6c4338db954e-0 -->The `D3D10DDI_HRTDEVICE` parameter identifies the D3D12 runtime device context.<!-- d3d12-review-inline:end:execution:QF-E03:0:authored:migration-691b6c4338db954e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-E04:0:authored:migration-56ceba67010c0a99-0 -->Reporting device failure synchronously need not cause the application’s `Signal` or `Wait` call to fail. The application observes removal through [`GetDeviceRemovedReason`](diagnostics.md#id3d12device-getdeviceremovedreason) and [completion notifications](#completion-lifetime).<!-- d3d12-review-inline:end:execution:QF-E04:0:authored:migration-56ceba67010c0a99-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QF-E05:0:authored:migration-890f8c01500d0674-0 -->The runtime's own validation and non-native transport work can return
their normal `HRESULT` failures, including recoverable allocation failures.<!-- d3d12-review-inline:end:execution:QF-E05:0:authored:migration-890f8c01500d0674-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:execution:ddi-parameters-PFND3D12DDI_SETERROR_CB:0:authored:reference-completion -->`hRTDevice`

Runtime device callback context.

`Error`

Failure code reported to the runtime.<!-- d3d12-review-inline:end:execution:ddi-parameters-PFND3D12DDI_SETERROR_CB:0:authored:reference-completion --></ins>

<a id="driver-synchronization-transport"></a>

### Driver synchronization transport

<a id="internal-sync-objects"></a>

#### Driver-owned synchronization objects

```cpp
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_CREATESYNCHRONIZATIONOBJECTCB)(
    _In_ HANDLE hDevice, _Inout_ D3DDDICB_CREATESYNCHRONIZATIONOBJECT* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_CREATESYNCHRONIZATIONOBJECT2CB)(
    _In_ HANDLE hDevice, _Inout_ D3DDDICB_CREATESYNCHRONIZATIONOBJECT2* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_DESTROYSYNCHRONIZATIONOBJECTCB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_DESTROYSYNCHRONIZATIONOBJECT* pArgs);
```

<ins><!-- d3d12-review-inline:begin:execution:QT-N16:0:authored:migration-8b35b29a82f84105-0 -->The creation callbacks take `Info` describing the synchronization object
type and attributes and return its OS `hSyncObject`. The `2` form carries
the extended object information, including monitored fence mappings where
applicable. The UMD manages its internal object's lifetime and releases
its OS handle through DestroySynchronizationObject.<!-- d3d12-review-inline:end:execution:QT-N16:0:authored:migration-8b35b29a82f84105-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QT-N17:0:authored:migration-bd2111b98a8510e8-0 -->The UMD must not independently destroy an OS object adopted by a runtime fence, even when
it knows the OS handle. See the
[native fence association and cleanup contract](execution.md#native-fence-callbacks).<!-- d3d12-review-inline:end:execution:QT-N17:0:authored:migration-bd2111b98a8510e8-0 --></ins>

<a id="pfnd3dddi_createsynchronizationobjectcb"></a>
<a id="pfnd3dddi_createsynchronizationobject2cb"></a>
<a id="pfnd3dddi_destroysynchronizationobjectcb"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3DDDI_CREATESYNCHRONIZATIONOBJECTCB:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3DDDI_CREATESYNCHRONIZATIONOBJECTCB`, `PFND3DDDI_CREATESYNCHRONIZATIONOBJECT2CB` | [in, out] Creation inputs and returned OS synchronization object handle. |
| `pArgs` | `PFND3DDDI_DESTROYSYNCHRONIZATIONOBJECTCB` | [in] OS synchronization object to destroy. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3DDDI_CREATESYNCHRONIZATIONOBJECTCB:0:authored:reference-completion -->

<a id="context-sync-callbacks"></a>

#### Context stream and CPU synchronization

```cpp
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECTCB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_WAITFORSYNCHRONIZATIONOBJECT* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECTCB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SIGNALSYNCHRONIZATIONOBJECT* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECT2CB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_WAITFORSYNCHRONIZATIONOBJECT2* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECT2CB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SIGNALSYNCHRONIZATIONOBJECT2* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECTFROMCPUCB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_WAITFORSYNCHRONIZATIONOBJECTFROMCPU* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECTFROMCPUCB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SIGNALSYNCHRONIZATIONOBJECTFROMCPU* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECTFROMGPUCB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_WAITFORSYNCHRONIZATIONOBJECTFROMGPU* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECTFROMGPUCB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SIGNALSYNCHRONIZATIONOBJECTFROMGPU* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECTFROMGPU2CB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SIGNALSYNCHRONIZATIONOBJECTFROMGPU2* pArgs);
```

<!-- d3d12-review-context:begin:execution:QT-N19:0:authored:migration-034ab6b344d1aec9-0 -->
| Family | Input and operation |
|---|---|
| `WaitForSynchronizationObjectCB` / `SignalSynchronizationObjectCB` | Supply `hContext`, an OS object array and `ObjectCount` to wait or signal in that context stream. Signal also carries its operation flags. |
| `WaitForSynchronizationObject2CB` | Adds a `FenceValue` threshold for the specified object type. |
| `SignalSynchronizationObject2CB` | Adds broadcast contexts and a flags-selected fence value or CPU event payload. `Flags.EnqueueCpuEvent` selects `CpuEventHandle`, not `FenceValue`. |
| `WaitForSynchronizationObjectFromCpuCB` | Supply OS object/value arrays, flags and optional `hAsyncEvent`. On a usable device, null selects a blocking CPU wait. A non-null event requests notification when the wait condition is satisfied. This is not a queued GPU wait. |
| `SignalSynchronizationObjectFromCpuCB` | Supply OS object/value arrays for CPU-side signaling. The signal does not wait for prior GPU work. |
| `WaitForSynchronizationObjectFromGpuCB` | Supply `hContext`, OS objects and a scalar threshold or an array of monitored fence thresholds, selected by object type, for a context stream wait. |
| `SignalSynchronizationObjectFromGpuCB` | Supply `hContext`, OS objects and monitored fence values for GPU stream signaling. |
| `SignalSynchronizationObjectFromGpu2CB` | Supply a counted array of broadcast contexts. The object type and flags select a scalar value, an array of monitored values or a CPU event. |
<!-- d3d12-review-context:end:execution:QT-N19:0:authored:migration-034ab6b344d1aec9-0 -->

<a id="pfnd3dddi_waitforsynchronizationobjectcb"></a>
<a id="pfnd3dddi_signalsynchronizationobjectcb"></a>
<a id="pfnd3dddi_waitforsynchronizationobject2cb"></a>
<a id="pfnd3dddi_signalsynchronizationobject2cb"></a>
<a id="pfnd3dddi_waitforsynchronizationobjectfromcpucb"></a>
<a id="pfnd3dddi_signalsynchronizationobjectfromcpucb"></a>
<a id="pfnd3dddi_waitforsynchronizationobjectfromgpucb"></a>
<a id="pfnd3dddi_signalsynchronizationobjectfromgpucb"></a>
<a id="pfnd3dddi_signalsynchronizationobjectfromgpu2cb"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECTCB:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECTCB` | [in] Context and OS synchronization objects for the wait. |
| `pArgs` | `PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECTCB` | [in] Context, OS synchronization objects and signal flags. |
| `pArgs` | `PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECT2CB` | [in] Context, OS synchronization objects and fence threshold. |
| `pArgs` | `PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECT2CB` | [in] Signal request with broadcast contexts and flag-selected fence or event data. |
| `pArgs` | `PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECTFROMCPUCB` | [in] CPU wait request with OS objects, fence values and optional notification event. |
| `pArgs` | `PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECTFROMCPUCB` | [in] CPU signal request with OS objects and fence values. |
| `pArgs` | `PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECTFROMGPUCB` | [in] GPU context wait request with OS objects and fence thresholds. |
| `pArgs` | `PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECTFROMGPUCB` | [in] GPU context signal request with OS objects and fence values. |
| `pArgs` | `PFND3DDDI_SIGNALSYNCHRONIZATIONOBJECTFROMGPU2CB` | [in] GPU signal request with broadcast contexts and flag-selected fence or event data. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3DDDI_WAITFORSYNCHRONIZATIONOBJECTCB:0:authored:reference-completion -->

<a id="hardware-queue-sync"></a>

#### Hardware queue synchronization

```cpp
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SUBMITWAITFORSYNCOBJECTSTOHWQUEUECB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SUBMITWAITFORSYNCOBJECTSTOHWQUEUE* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SUBMITSIGNALSYNCOBJECTSTOHWQUEUECB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SUBMITSIGNALSYNCOBJECTSTOHWQUEUE* pArgs);
```

<ins><!-- d3d12-review-inline:begin:execution:QT-N22:0:authored:migration-27dd8c34d53b0527-0 -->The UMD supplies one hardware queue handle and counted OS object and fence value arrays for a wait. For a signal it supplies a counted array of broadcast hardware queue handles, OS object and value arrays, and signal flags. The runtime translates the handles and inserts the kernel operations. Returning from the callback neither releases the handles nor guarantees GPU completion. See [queue fence routing](#queue-signal-wait).<!-- d3d12-review-inline:end:execution:QT-N22:0:authored:migration-27dd8c34d53b0527-0 --></ins>

<a id="pfnd3dddi_submitwaitforsyncobjectstohwqueuecb"></a>
<a id="pfnd3dddi_submitsignalsyncobjectstohwqueuecb"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3DDDI_SUBMITWAITFORSYNCOBJECTSTOHWQUEUECB:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3DDDI_SUBMITWAITFORSYNCOBJECTSTOHWQUEUECB` | [in] Hardware queue, OS objects and fence values for the wait. |
| `pArgs` | `PFND3DDDI_SUBMITSIGNALSYNCOBJECTSTOHWQUEUECB` | [in] Hardware queues, OS objects and fence values for signaling. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3DDDI_SUBMITWAITFORSYNCOBJECTSTOHWQUEUECB:0:authored:reference-completion -->

<a id="downlevel-sync-callbacks"></a>

#### Downlevel synchronization callback table

```cpp
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3D12DDI_CREATESYNCHRONIZATIONOBJECT2CB)(
    _In_ D3D12DDI_HRTDEVICE hDevice, _Inout_ D3D12DDICB_CREATESYNCHRONIZATIONOBJECT2* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3D12DDI_WAITFORSYNCHRONIZATIONOBJECT2CB)(
    _In_ D3D12DDI_HRTDEVICE hDevice, _In_ CONST D3D12DDICB_WAITFORSYNCHRONIZATIONOBJECT2* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3D12DDI_SIGNALSYNCHRONIZATIONOBJECT2CB)(
    _In_ D3D12DDI_HRTDEVICE hDevice, _In_ CONST D3D12DDICB_SIGNALSYNCHRONIZATIONOBJECT2* pArgs);
```

<ins><!-- d3d12-review-inline:begin:execution:QT-N26:0:authored:migration-bf55ee200ef8ee38-0 -->These three signatures belong to `D3D12DDI_DOWNLEVEL_SUPPORT_CALLBACKS_0054`,
not the ordinary core callback table or the common `D3DDDI_DEVICECALLBACKS`
slots. When that downlevel table is supplied, use its runtime device handle
and `D3D12DDICB_*` payloads rather than substituting the similarly named
common callback types.<!-- d3d12-review-inline:end:execution:QT-N26:0:authored:migration-bf55ee200ef8ee38-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:QT-N27:0:authored:migration-75cd42cb943a8fa0-0 -->Creation supplies `Info` and returns the OS `hSyncObject`. Wait supplies
`hContext`, an object array/count and `FenceValue` for a context stream wait.
Signal supplies context/object arrays, broadcast contexts and flags selecting
a fence value or CPU event. The callbacks return an `HRESULT` for the
requested operation.<!-- d3d12-review-inline:end:execution:QT-N27:0:authored:migration-75cd42cb943a8fa0-0 --></ins>

<a id="pfnd3d12ddi_createsynchronizationobject2cb"></a>
<a id="pfnd3d12ddi_waitforsynchronizationobject2cb"></a>
<a id="pfnd3d12ddi_signalsynchronizationobject2cb"></a>

##### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3D12DDI_CREATESYNCHRONIZATIONOBJECT2CB:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3D12DDI_CREATESYNCHRONIZATIONOBJECT2CB` | [in, out] Creation inputs and returned OS synchronization object handle. |
| `pArgs` | `PFND3D12DDI_WAITFORSYNCHRONIZATIONOBJECT2CB` | [in] Context, OS synchronization objects and fence threshold. |
| `pArgs` | `PFND3D12DDI_SIGNALSYNCHRONIZATIONOBJECT2CB` | [in] Signal request with broadcast contexts and flag-selected fence or event data. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3D12DDI_CREATESYNCHRONIZATIONOBJECT2CB:0:authored:reference-completion -->

<a id="driver-runtime-services"></a>

### Driver presentation services

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_BLT ) ( D3D12DDI_HCOMMANDLIST hCommandList, _In_ CONST D3D12DDIARG_BLT* pArgs );

typedef struct D3D12DDIARG_BLT
{
    D3D12DDI_HRESOURCE          hDstResource;
    UINT                        DstSubresource;
    UINT                        DstLeft;
    UINT                        DstTop;
    UINT                        DstRight;
    UINT                        DstBottom;
    D3D12DDI_HRESOURCE          hSrcResource;
    UINT                        SrcSubresource;
    UINT                        SrcLeft;
    UINT                        SrcTop;
    UINT                        SrcRight;
    UINT                        SrcBottom;
    DXGI_DDI_ARG_BLT_FLAGS      Flags;
    DXGI_DDI_MODE_ROTATION      Rotate;
} D3D12DDIARG_BLT;

typedef UINT ( APIENTRY* PFND3D12DDI_GET_PRESENT_PRIVATE_DRIVER_DATA_SIZE ) ( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_PRESENT_0001* pArgs );

typedef struct D3D12DDI_ARG_PRESENTSURFACE
{
    D3D12DDI_HRESOURCE hSurface;
    UINT               SubResourceIndex;
} D3D12DDI_ARG_PRESENTSURFACE;

typedef struct D3D12DDIARG_PRESENT_0001
{
    CONST D3D12DDI_ARG_PRESENTSURFACE*  phSurfacesToPresent;
    UINT                                SurfacesToPresent;
    D3D12DDI_HRESOURCE                  hDstResource;
    UINT                                DstSubResourceIndex;
    DXGI_DDI_PRESENT_FLAGS              Flags;
    DXGI_DDI_FLIP_INTERVAL_TYPE         FlipInterval;
    D3DDDI_VIDEO_PRESENT_SOURCE_ID      VidPnSourceID;
    CONST RECT*                         pDirtyRects;
    UINT                                DirtyRects;
    UINT                                PrivateDriverDataSize;
    VOID*                               pPrivateDriverData;
    BOOL                                OptimizeForComposition;
} D3D12DDIARG_PRESENT_0001;

typedef VOID ( APIENTRY* PFND3D12DDI_PRESENT_0051 ) ( D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HCOMMANDQUEUE hCommandQueue, _In_ CONST D3D12DDIARG_PRESENT_0001* pArgs,
    _Out_ D3D12DDI_PRESENT_0051* pPresent, _Out_opt_ D3D12DDI_PRESENT_CONTEXTS_0051* pPresentContexts, _Out_opt_ D3D12DDI_PRESENT_HWQUEUES_0051* pPresentHwQueues );

typedef struct D3D12DDI_PRESENT_0051
{
    D3DKMT_HANDLE   BroadcastSrcAllocation[D3DDDI_MAX_BROADCAST_CONTEXT+1];
    D3DKMT_HANDLE   BroadcastDstAllocation[D3DDDI_MAX_BROADCAST_CONTEXT+1];
    BOOL            AddedGpuWork;
    UINT            BackBufferMultiplicity;

    BOOL                        SyncIntervalOverrideValid;
    DXGI_DDI_FLIP_INTERVAL_TYPE SyncIntervalOverride;
} D3D12DDI_PRESENT_0051;

typedef struct D3D12DDI_PRESENT_CONTEXTS_0051
{
    HANDLE          hContext;
    UINT            BroadcastContextCount;
    HANDLE          BroadcastContext[D3DDDI_MAX_BROADCAST_CONTEXT];
} D3D12DDI_PRESENT_CONTEXTS_0051;

typedef struct D3D12DDI_PRESENT_HWQUEUES_0051
{
    UINT            BroadcastQueueCount;
    HANDLE          hHwQueues[D3DDDI_MAX_BROADCAST_CONTEXT+1];
} D3D12DDI_PRESENT_HWQUEUES_0051;

```

<ins><!-- d3d12-review-inline:begin:execution:CS-presentation-services:0:authored:migration-41d8c6a6a944129c-0 -->Blt records the presentation/interoperation transfer specified by its driver resource, region, DXGI flag and rotation inputs.<!-- d3d12-review-inline:end:execution:CS-presentation-services:0:authored:migration-41d8c6a6a944129c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:CS-presentation-services:1:authored:migration-243797c68418a42f-0 -->`GetPresentPrivateDriverDataSize` returns the number of bytes required for the present request. The runtime supplies that storage to `Present` from the allocator. The storage remains valid for the recorded operation. If the size is zero, the runtime supplies no private data storage.<!-- d3d12-review-inline:end:execution:CS-presentation-services:1:authored:migration-243797c68418a42f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:CS-presentation-services:2:authored:migration-b16f81f272a8c9b0-0 -->`Present` writes allocation and broadcast information, `AddedGpuWork`, back buffer multiplicity and any interval override to `pPresent`. For software scheduling the driver writes `pPresentContexts`. For hardware scheduling it writes `pPresentHwQueues`. The runtime passes null for the unused output.<!-- d3d12-review-inline:end:execution:CS-presentation-services:2:authored:migration-b16f81f272a8c9b0-0 --></ins>

<a id="pfnd3d12ddi_blt"></a>
<a id="pfnd3d12ddi_get_present_private_driver_data_size"></a>
<a id="pfnd3d12ddi_present_0051"></a>

#### Parameters

<!-- d3d12-review-context:begin:execution:ddi-parameters-PFND3D12DDI_BLT:0:authored:reference-completion -->
| Parameter | Applies to | Description |
| --- | --- | --- |
| `hCommandList` | `PFND3D12DDI_BLT`, `PFND3D12DDI_PRESENT_0051` | Driver command list for the operation. |
| `pArgs` | `PFND3D12DDI_BLT` | [in] Presentation blit description. |
| `hDevice` | `PFND3D12DDI_GET_PRESENT_PRIVATE_DRIVER_DATA_SIZE` | Driver device receiving the call. |
| `pArgs` | `PFND3D12DDI_GET_PRESENT_PRIVATE_DRIVER_DATA_SIZE`, `PFND3D12DDI_PRESENT_0051` | [in] Presentation inputs. |
| `hCommandQueue` | `PFND3D12DDI_PRESENT_0051` | Driver command queue for the operation. |
| `pPresent` | `PFND3D12DDI_PRESENT_0051` | [out] Receives the driver's presentation result description. |
| `pPresentContexts` | `PFND3D12DDI_PRESENT_0051` | [out, optional] Receives the contexts used for presentation. |
| `pPresentHwQueues` | `PFND3D12DDI_PRESENT_0051` | [out, optional] Receives the hardware queues used for presentation. |
<!-- d3d12-review-context:end:execution:ddi-parameters-PFND3D12DDI_BLT:0:authored:reference-completion -->

<a id="driver-clock-calibration"></a>

### Driver clock calibration

See the [downlevel clock calibration driver interface and data](counters-queries-and-predication.md#ddi-clock-calibration).

<a id="driver-background-scheduling"></a>

### Driver background scheduling

```cpp
typedef enum D3D12DDI_BACKGROUND_PROCESSING_MODE_0062
{
    D3D12DDI_BACKGROUND_PROCESSING_MODE_0062_ALLOWED,
    D3D12DDI_BACKGROUND_PROCESSING_MODE_0062_ALLOW_INTRUSIVE_MEASUREMENTS,
    D3D12DDI_BACKGROUND_PROCESSING_MODE_0062_DISABLE_BACKGROUND_WORK,
    D3D12DDI_BACKGROUND_PROCESSING_MODE_0062_DISABLE_ALL_PROFILING,
} D3D12DDI_BACKGROUND_PROCESSING_MODE_0062;

typedef enum D3D12DDI_MEASUREMENTS_ACTION_0062
{
    D3D12DDI_MEASUREMENTS_ACTION_0062_KEEP_ALL,
    D3D12DDI_MEASUREMENTS_ACTION_0062_COMMIT_RESULTS,
    D3D12DDI_MEASUREMENTS_ACTION_0062_COMMIT_RESULTS_HIGH_PRIORITY,
    D3D12DDI_MEASUREMENTS_ACTION_0062_DISCARD_PREVIOUS,
} D3D12DDI_MEASUREMENTS_ACTION_0062;

typedef void (APIENTRY* PFND3D12DDI_UMD_CALLBACK_METHOD)(void* pContext);

typedef HRESULT (APIENTRY CALLBACK *PFND3D12DDI_QUEUEPROCESSINGWORK_CB_0062)(
    D3D12DDI_HRTDEVICE hRTDevice,
    _In_ PFND3D12DDI_UMD_CALLBACK_METHOD pfnCallback,       // Called from thread where work is being performed.
    _In_opt_ PFND3D12DDI_UMD_CALLBACK_METHOD pfnCancel,     // Called if the device is destroyed before pfnCallback has executed.
    _In_opt_ void* pContext                                 // Passed to pfnCallback or pfnCancel.
);

typedef void (APIENTRY* PFND3D12DDI_SET_BACKGROUND_PROCESSING_MODE_0063)(
    D3D12DDI_HDEVICE hRTDevice,
    D3D12DDI_BACKGROUND_PROCESSING_MODE_0062 Mode,
    D3D12DDI_MEASUREMENTS_ACTION_0062 MeasurementsAction,
    _Out_ BOOL* pbFurtherMeasurementsDesired
);
```

<ins><!-- d3d12-review-inline:begin:execution:CS-background-driver:1:authored:migration-134b9d95d720aa17-0 -->For [`SetBackgroundProcessingMode`](#id3d12device6-setbackgroundprocessingmode), `hRTDevice` is a driver device handle despite its name. API `DISABLE_PROFILING_BY_SYSTEM` maps to DDI `DISABLE_ALL_PROFILING` (3). The driver must write `pbFurtherMeasurementsDesired`. The runtime supplies temporary storage when the application omits that output.<!-- d3d12-review-inline:end:execution:CS-background-driver:1:authored:migration-134b9d95d720aa17-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:CS-background-driver:2:authored:migration-93e844c60c0963b8-0 -->The UMD calls `QueueProcessingWorkCb` with the runtime device handle, work callback, optional cancellation callback and context. The runtime serializes concurrent submissions and selects the worker threads. A successful enqueue makes the context available to the selected callback. Tasks running in parallel can finish out of submission order.<!-- d3d12-review-inline:end:execution:CS-background-driver:2:authored:migration-93e844c60c0963b8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:CS-background-driver:3:authored:migration-420ecc7182f9e2d1-0 -->While background work is disabled, the runtime cancels a submitted task before `QueueProcessingWorkCb` returns and calls `pfnCancel` if supplied. The driver must manage the lifetime of the context and referenced objects, including the case where a PSO is destroyed while its optimization is pending. Enqueuing work does not retain application objects. Mode changes and commit events do not synchronize GPU execution.<!-- d3d12-review-inline:end:execution:CS-background-driver:3:authored:migration-420ecc7182f9e2d1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:worker-cleanup -->During device destruction the runtime cleans up the worker threads. It may execute or cancel queued work.<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:worker-cleanup --></ins> <ins><!-- d3d12-review-inline:begin:execution:CS-background-primary-lifetime:0:modified:migration-212f41f7124afc43-0 -->If a queued work item is canceled (i.e. pfnCallback is skipped), its pfnCancel method will be called instead if one was supplied.<!-- d3d12-review-inline:end:execution:CS-background-primary-lifetime:0:modified:migration-212f41f7124afc43-0 --></ins>  <ins><!-- d3d12-review-inline:begin:execution:CS-background-primary-lifetime:0:modified:migration-fa9a4cd9179a9dd5-1 -->Execution and cancellation are mutually exclusive for each successfully queued work item.<!-- d3d12-review-inline:end:execution:CS-background-primary-lifetime:0:modified:migration-fa9a4cd9179a9dd5-1 --></ins>

<ins><!-- d3d12-review-inline:begin:execution:editorial-20261217:0:authored:worker-teardown -->The runtime must let the driver finish work already in progress. It must not terminate the worker thread with `TerminateThread` and must wait for all in-flight work to finish before calling `pfnDestroyDevice`.<!-- d3d12-review-inline:end:execution:editorial-20261217:0:authored:worker-teardown --></ins>

#### PFND3D12DDI_UMD_CALLBACK_METHOD

##### Parameters

<ins><!-- d3d12-review-inline:begin:execution:ddi-parameters-PFND3D12DDI_UMD_CALLBACK_METHOD:0:authored:reference-completion -->`pContext`

Context supplied to the callback.<!-- d3d12-review-inline:end:execution:ddi-parameters-PFND3D12DDI_UMD_CALLBACK_METHOD:0:authored:reference-completion --></ins>

#### PFND3D12DDI_SET_BACKGROUND_PROCESSING_MODE_0063

##### Parameters

<ins><!-- d3d12-review-inline:begin:execution:ddi-parameters-PFND3D12DDI_SET_BACKGROUND_PROCESSING_MODE_0063:0:authored:reference-completion -->`hRTDevice`

Driver device receiving the call.

`Mode`

Background processing mode.

`MeasurementsAction`

Action to take on previously collected optimization measurements.

`pbFurtherMeasurementsDesired`

[out] Receives whether the driver requests further optimization measurements.<!-- d3d12-review-inline:end:execution:ddi-parameters-PFND3D12DDI_SET_BACKGROUND_PROCESSING_MODE_0063:0:authored:reference-completion --></ins>

#### PFND3D12DDI_QUEUEPROCESSINGWORK_CB_0062

##### Parameters

<ins><!-- d3d12-review-inline:begin:execution:ddi-parameters-PFND3D12DDI_QUEUEPROCESSINGWORK_CB_0062:0:authored:reference-completion -->`hRTDevice`

Runtime device callback context.

`pfnCallback`

[in] Driver method that performs the queued processing work.

`pfnCancel`

[in, optional] Driver method called if queued work is canceled.

`pContext`

[in, optional] Driver context passed to the work or cancellation method.<!-- d3d12-review-inline:end:execution:ddi-parameters-PFND3D12DDI_QUEUEPROCESSINGWORK_CB_0062:0:authored:reference-completion --></ins>

