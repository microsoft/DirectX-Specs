# Command recording and execution

<a id="execution-objects"></a>

<a id="command-lists-and-queues"></a>

## Command lists, allocators, and queues

D3D12 applications record commands on the CPU and submit the recordings for GPU execution. The device creates three kinds of objects that work together:

- A *command list* records a sequence of [commands](#command-list-type-compatibility).
- A *command allocator* provides memory for the recorded commands. An allocator can hold multiple recordings.
- A *command queue* orders work submitted for GPU execution. The application submits command lists to a queue of the corresponding type.

While recording, a command list uses one command allocator. The application calls methods on the command list to record work, then closes the recording and submits it through [`ID3D12CommandQueue::ExecuteCommandLists`](#execute-command-lists). The CPU can continue running while the GPU executes the submitted work. The application uses [fences](#fence-operations) to observe GPU completion and to order work across queues.

The application resets a command list to begin a new recording. It resets a command allocator to reclaim its command storage after the GPU has finished using that storage. Resetting the command list does not reclaim the allocator's storage. See [Recorded commands and allocator storage](#command-storage).

<a id="threading"></a>

### Threading

Applications can record different command lists concurrently using separate allocators.

| Object | Concurrent calls on the same object |
| --- | --- |
| Command list | The application must serialize calls on the same command list. |
| Command allocator | The application must serialize calls on the same allocator. Only one command list can record into a given allocator at a time. |
| Command queue | All methods on the command queue are free-threaded. See [submission threading](#submission-threading) for ordering across threads. |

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

#### Parameters

`nodeMask`

[in] For single-GPU operation, set this to zero. For multiple [nodes](devices-and-capabilities.md#identity), set one bit to select the node on which to create the command list. The runtime interprets zero as node 0.

`type`

[in] Selects a [command list type](#create-command-allocator) supported by the device. For a video command list, the selected node must support the corresponding video operation.

`pCommandAllocator`

[in] The [command allocator](#command-storage) for the recording. The allocator type must match the command list type. The allocator must not be associated with another recording command list.

`pInitialState`

[in, optional] The [initial pipeline state](command-list-state.md#pipeline-selection) for a direct, compute or bundle command list. For video command lists, the application must pass `NULL`.

`riid`

[in] Identifies the requested interface on the command list, such as `ID3D12CommandList`.

`ppCommandList`

[out] Required. On success, the method stores the requested interface pointer in `*ppCommandList`.

#### Return values

<a id="command-list-creation-results"></a>

The method returns `S_OK` on success. It returns `E_INVALIDARG` for an invalid node mask or an invalid or unsupported command list type. It returns `E_OUTOFMEMORY` if there is insufficient memory to create the list. Interface selection and device removal failures can also propagate.

`CreateCommandList` also returns `E_INVALIDARG` if `pCommandAllocator` is `NULL`, has the wrong type or is already in use by another recording command list, or if `pInitialState` is non-null for a video command list.

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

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

`CreateCommandList1` creates a command list in the closed state. To begin recording, call `Reset` with a command allocator of the correct type.

#### Parameters

`nodeMask`

[in] Selects the node as in [`CreateCommandList`](#creation).

`type`

[in] The [command list type](#create-command-allocator) to create.

`flags`

[in] The application must specify `D3D12_COMMAND_LIST_FLAG_NONE` (0).

`riid`

[in] The identifier of the requested command list interface.

`ppCommandList`

[out] Required. Receives the requested interface pointer on success.

#### Return values

`CreateCommandList1` has the same [success and common failure results](#command-list-creation-results) as `CreateCommandList`.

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

<a id="lifecycle"></a>

## Closing and reusing command lists

Closing a recording and then resetting the command list or its allocator lets the application reuse the command list object and the allocator's storage.

<a id="command-storage"></a>

### Recorded commands and allocator storage

Methods on `ID3D12GraphicsCommandList` do not retain references to the objects passed to them. Applications must not submit a recording that references a destroyed resource.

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

`Close` ends CPU recording. It does not submit the recorded commands to a queue or wait for GPU execution. Queries begun in the command list must be ended before it is closed. An active render pass must also be ended before closing the list. These unmatched query/render pass cases record an `E_FAIL` error against the list.

If the runtime recorded an error, `Close` returns that error without calling the driver’s Close DDI.

#### Return values

Returns `S_OK` if successful; otherwise, returns one of the following values:

- `E_INVALIDARG`: An invalid argument was passed to the command list API
  during recording

- `E_FAIL`: The command list has already been closed, an invalid API was
  called during command list recording, or a query or render pass is still open

- `E_OUTOFMEMORY`: The system ran out of memory during recording or closing

- `DXGI_ERROR_DEVICE_REMOVED`: A device-removing driver error was stored as the command list error.

For a driver-reported device removal failure, the application can query [ID3D12Device::GetDeviceRemovedReason](diagnostics.md#id3d12device-getdeviceremovedreason) for the device's removal reason.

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

<a id="list-reset-validation"></a>

The command list must be in the closed state before `Reset`. If [Close](#close) reports an error recorded against the list, the application can never reset that list.

After `Reset` succeeds, the command list is left in the "recording" state.

Applications **are allowed** to call this method before the
GPU has finished all previous executions of the command list (unlike
`ID3D12CommandAllocator::Reset`).

This method works for both command lists and bundles.

Applications can destroy command lists before previous executions have completed. See [recorded commands and allocator storage](#command-storage).

#### Parameters

`pAllocator`

The application must supply a [command allocator](#command-storage) of the same type as the command list. The allocator must not be associated with another command list that is recording.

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

For a closed command list with a recorded error, `Reset` returns that recorded error. See [Deferred recording errors](#lifecycle-driver-errors).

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

The debug layer will issue an error if it can't prove that there are no pending GPU references to command lists that have recorded commands in the allocator.

The debug layer will issue an error if `Reset` is called concurrently by multiple threads (on the same allocator object).

<a id="recording-time-state-and-bundles"></a>

## Recording-time state and bundles

See [command list state](command-list-state.md#state-index) for the state established during recording, [ExecuteIndirect recording contexts](indirect-execution.md#recording-contexts) for indirect commands, and [meta command initialization and execution](meta-commands.md#state-and-execution-context) for the state those operations can change.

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

The debug layer reports destroyed resources referenced by the bundle. It checks that the bundle’s allocator has not been reset since the bundle was closed, both when the application records `ExecuteBundle` and when it submits the parent command list.

#### Parameters

`pCommandList`

Specifies the [ID3D12GraphicsCommandList](#executebundle) that determines the bundle to be executed.

#### Return values

This method returns no value. If the caller is not a direct command list or `pCommandList` is not a closed bundle, the runtime drops the call and the parent’s [Close](#close) returns `E_INVALIDARG`. See [deferred recording errors](#lifecycle-driver-errors).

<a id="command-list-type-compatibility"></a>

## Command list type compatibility

✅ means the command list type supports the method. An em dash (—) means it does not. A linked condition identifies a restriction specific to that type. The device must support the feature and the application must meet the method's parameter and state requirements.

See [render pass restrictions](output-merger.md#render-pass-operation-surface) for commands recorded inside a render pass and [predication](counters-queries-and-predication.md#predication-operation-matrix) for the effect of an active predicate.

<a id="list-types-recording"></a>

### Recording and instrumentation

| Method | DIRECT | COMPUTE | COPY | BUNDLE |
| --- | :---: | :---: | :---: | :---: |
| [`GetType`](#command-list-get-type) | ✅ | ✅ | ✅ | ✅ |
| [`Reset`](#list-reset), [`Close`](#close) | ✅ | ✅ | ✅ | ✅ |
| [`ClearState`](#api-id3d12graphicscommandlist-clearstate) | ✅ | ✅ | — | — |
| [`SetMarker`](diagnostics.md#id3d12graphicscommandlist-setmarker), [`BeginEvent`](diagnostics.md#id3d12graphicscommandlist-beginevent), [`EndEvent`](diagnostics.md#id3d12graphicscommandlist-endevent) | ✅ | ✅ | ✅ | ✅ |
| [`SetProtectedResourceSession`](#api-id3d12graphicscommandlist3-setprotectedresourcesession) | ✅ | ✅ | ✅ | — |
| [`SetPredication`](counters-queries-and-predication.md#graphics-setpredication) | ✅ | ✅ | — | — |
| [`ExecuteBundle`](#executebundle) | ✅ | — | — | — |

<a id="list-types-bindings"></a>

### Pipeline state and bindings

| Method | DIRECT | COMPUTE | COPY | BUNDLE |
| --- | :---: | :---: | :---: | :---: |
| [`SetPipelineState`](pipeline-state.md#id3d12graphicscommandlist-setpipelinestate), [`SetPipelineState1`](state-objects.md#setpipelinestate1) | ✅ | ✅ | — | ✅ |
| [`SetProgram`](state-objects.md#setprogram) | ✅ | ✅ | — | [No work graphs](state-objects.md#setprogram) |
| [`SetDescriptorHeaps`](binding.md#id3d12graphicscommandlist-setdescriptorheaps) | ✅ | ✅ | — | [Matching heaps](command-list-state.md#bundle-bindings) |
| [`SetGraphicsRootSignature`](binding.md#id3d12graphicscommandlist-setgraphicsrootsignature), [`SetGraphicsRootDescriptorTable`](binding.md#id3d12graphicscommandlist-setgraphicsrootdescriptortable) | ✅ | — | — | ✅ |
| [`SetGraphicsRoot32BitConstant`](binding.md#id3d12graphicscommandlist-setgraphicsroot32bitconstant), [`SetGraphicsRoot32BitConstants`](binding.md#id3d12graphicscommandlist-setgraphicsroot32bitconstants) | ✅ | — | — | ✅ |
| [`SetGraphicsRootConstantBufferView`](binding.md#id3d12graphicscommandlist-setgraphicsrootconstantbufferview), [`SetGraphicsRootShaderResourceView`](binding.md#id3d12graphicscommandlist-setgraphicsrootshaderresourceview), [`SetGraphicsRootUnorderedAccessView`](binding.md#id3d12graphicscommandlist-setgraphicsrootunorderedaccessview) | ✅ | — | — | ✅ |
| [`SetComputeRootSignature`](binding.md#id3d12graphicscommandlist-setcomputerootsignature), [`SetComputeRootDescriptorTable`](binding.md#id3d12graphicscommandlist-setcomputerootdescriptortable) | ✅ | ✅ | — | ✅ |
| [`SetComputeRoot32BitConstant`](binding.md#id3d12graphicscommandlist-setcomputeroot32bitconstant), [`SetComputeRoot32BitConstants`](binding.md#id3d12graphicscommandlist-setcomputeroot32bitconstants) | ✅ | ✅ | — | ✅ |
| [`SetComputeRootConstantBufferView`](binding.md#id3d12graphicscommandlist-setcomputerootconstantbufferview), [`SetComputeRootShaderResourceView`](binding.md#id3d12graphicscommandlist-setcomputerootshaderresourceview), [`SetComputeRootUnorderedAccessView`](binding.md#id3d12graphicscommandlist-setcomputerootunorderedaccessview) | ✅ | ✅ | — | ✅ |

<a id="list-types-graphics"></a>

### Graphics state and render passes

| Method | DIRECT | COMPUTE | COPY | BUNDLE |
| --- | :---: | :---: | :---: | :---: |
| [`IASetPrimitiveTopology`](vertex-processing.md#iasetprimitivetopology), [`IASetIndexBufferStripCutValue`](vertex-processing.md#iasetindexbufferstripcutvalue) | ✅ | — | — | ✅ |
| [`IASetIndexBuffer`](vertex-processing.md#iasetindexbuffer), [`IASetVertexBuffers`](vertex-processing.md#iasetvertexbuffers) | ✅ | — | — | ✅ |
| [`SOSetTargets`](geometry-shaders-and-stream-output.md#sosettargets) | ✅ | — | — | — |
| [`RSSetViewports`](rasterization.md#rssetviewports), [`RSSetScissorRects`](rasterization.md#rssetscissorrects) | ✅ | — | — | — |
| [`RSSetDepthBias`](rasterization.md#rssetdepthbias), [`SetSamplePositions`](rasterization.md#setsamplepositions), [`SetViewInstanceMask`](vertex-processing.md#setviewinstancemask) | ✅ | — | — | ✅ |
| [`RSSetShadingRate`](pixel-shaders.md#rssetshadingrate), [`RSSetShadingRateImage`](pixel-shaders.md#rssetshadingrateimage) | ✅ | — | — | ✅ |
| [`OMSetRenderTargets`](output-merger.md#omsetrendertargets) | ✅ | — | — | — |
| [`OMSetBlendFactor`](output-merger.md#omsetblendfactor), [`OMSetDepthBounds`](output-merger.md#omsetdepthbounds) | ✅ | — | — | ✅ |
| [`OMSetStencilRef`](output-merger.md#omsetstencilref), [`OMSetFrontAndBackStencilRef`](output-merger.md#omsetfrontandbackstencilref) | ✅ | — | — | ✅ |
| [`BeginRenderPass`](output-merger.md#beginrenderpass), [`EndRenderPass`](output-merger.md#endrenderpass) | ✅ | — | — | — |

<a id="list-types-dispatch"></a>

### Draw, dispatch and indirect execution

| Method | DIRECT | COMPUTE | COPY | BUNDLE |
| --- | :---: | :---: | :---: | :---: |
| [`DrawInstanced`](vertex-processing.md#drawinstanced), [`DrawIndexedInstanced`](vertex-processing.md#drawindexedinstanced) | ✅ | — | — | ✅ |
| [`DispatchMesh`](amplification-and-mesh-shaders.md#dispatchmesh) | ✅ | — | — | ✅ |
| [`Dispatch`](compute.md#dispatch), [`DispatchRays`](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays) | ✅ | ✅ | — | ✅ |
| [`DispatchGraph`](work-graphs.md#id3d12graphicscommandlist10dispatchgraph) | ✅ | ✅ | — | — |
| [`ExecuteIndirect`](indirect-execution.md#executeindirect) | ✅ | [Work type](indirect-execution.md#recording-contexts) | — | [Signature](indirect-execution.md#recording-contexts) |
| [`BuildRaytracingAccelerationStructure`](acceleration-structures.md#buildraytracingaccelerationstructure), [`CopyRaytracingAccelerationStructure`](acceleration-structures.md#copyraytracingaccelerationstructure) | ✅ | ✅ | — | — |
| [`EmitRaytracingAccelerationStructurePostbuildInfo`](acceleration-structures.md#emitraytracingaccelerationstructurepostbuildinfo) | ✅ | ✅ | — | — |
| [`InitializeMetaCommand`](meta-commands.md#initializemetacommand), [`ExecuteMetaCommand`](meta-commands.md#executemetacommand) | ✅ | ✅ | — | — |

<a id="list-types-resources"></a>

### Resource operations

| Method | DIRECT | COMPUTE | COPY | BUNDLE |
| --- | :---: | :---: | :---: | :---: |
| [`CopyBufferRegion`](resource-operations.md#copybufferregion), [`CopyBufferRegions`](resource-operations.md#copybufferregions) | ✅ | ✅ | ✅ | — |
| [`AtomicCopyBufferUINT`](resource-operations.md#id3d12graphicscommandlist1-atomiccopybufferuint), [`AtomicCopyBufferUINT64`](resource-operations.md#id3d12graphicscommandlist1-atomiccopybufferuint64) | ✅ | ✅ | ✅ | — |
| [`CopyTextureRegion`](resource-operations.md#copytextureregion), [`CopyTextureRegions`](resource-operations.md#copytextureregions) | ✅ | ✅ | ✅ | — |
| [`CopyResource`](resource-operations.md#copyresource), [`CopyResources`](resource-operations.md#copyresources) | ✅ | ✅ | ✅ | — |
| [`CopyTiles`](resource-operations.md#copytiles), [`CopyTilesAsync`](resource-operations.md#copytilesasync) | ✅ | ✅ | ✅ | — |
| [`WriteBufferImmediate`](resource-operations.md#id3d12graphicscommandlist2-writebufferimmediate) | ✅ | ✅ | ✅ | ✅ |
| [`FillBuffers`](resource-operations.md#fillbuffers) | ✅ | ✅ | — | — |
| [`ConvertLinearAlgebraMatrix`](resource-operations.md#convertlinearalgebramatrix) | ✅ | ✅ | — | — |
| [`ClearRenderTargetView`](resource-operations.md#clearrendertargetview), [`ClearDepthStencilView`](resource-operations.md#cleardepthstencilview) | ✅ | — | — | — |
| [`ClearBoundRenderTargetViews`](resource-operations.md#clearboundrendertargetviews), [`ClearBoundDepthStencilView`](resource-operations.md#clearbounddepthstencilview) | ✅ | — | — | [No fallback](resource-operations.md#async-runtime-fallback) |
| [`ClearUnorderedAccessViewFloat`](resource-operations.md#clearunorderedaccessviewfloat), [`ClearUnorderedAccessViewUint`](resource-operations.md#clearunorderedaccessviewuint) | ✅ | ✅ | — | — |
| [`ClearTextureSubresources`](resource-operations.md#cleartexturesubresources), [`DiscardResource`](resource-operations.md#discardresource) | ✅ | ✅ | — | — |
| [`ResolveSubresource`](resource-operations.md#resolvesubresource), [`ResolveSubresourceRegion`](resource-operations.md#resolvesubresourceregion), [`ResolveSubresourceRegionAsync`](resource-operations.md#resolvesubresourceregionasync) | ✅ | — | — | — |

<a id="list-types-queries"></a>

### Queries and synchronization

| Method | DIRECT | COMPUTE | COPY | BUNDLE |
| --- | :---: | :---: | :---: | :---: |
| [`BeginQuery`](counters-queries-and-predication.md#graphics-beginquery) | ✅ | — | — | — |
| [`EndQuery`](counters-queries-and-predication.md#graphics-endquery) | ✅ | [Timestamps](counters-queries-and-predication.md#query-support) | [Timestamps](counters-queries-and-predication.md#query-support) | — |
| [`ResolveQueryData`](counters-queries-and-predication.md#graphics-resolvequerydata), [`ResolveQueryDataAsync`](counters-queries-and-predication.md#resolvequerydataasync) | ✅ | [Timestamps](counters-queries-and-predication.md#gpu-resolve-support) | [Timestamps](counters-queries-and-predication.md#gpu-resolve-support) | — |
| [`ResourceBarrier`](synchronization.md#legacy-resource-barrier), [`Barrier`](synchronization.md#enhanced-barrier) | ✅ | ✅ | ✅ | — |
| [`SignalBarrier`](synchronization.md#signal-barrier), [`WaitBarrier`](synchronization.md#wait-barrier) | [Tier 1](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) | [Tier 1](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) | [Tier 1](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) | — |

<a id="video-list-types"></a>

### Video command lists

The columns correspond to `VIDEO_DECODE`, `VIDEO_PROCESS` and `VIDEO_ENCODE`. Linked checkmarks lead to the method on the corresponding video interface. All [video queries](counters-queries-and-predication.md#query-support) use `EndQuery` without `BeginQuery`.

#### Recording and state

| Method | DECODE | PROCESS | ENCODE |
| --- | :---: | :---: | :---: |
| [`GetType`](#command-list-get-type) | ✅ | ✅ | ✅ |
| `Reset` | [✅](video-decode.md#decode-reset) | [✅](video-processing.md#process-reset) | [✅](video.md#encode-reset) |
| `Close` | [✅](video-decode.md#decode-close) | [✅](video-processing.md#process-close) | [✅](video.md#encode-close) |
| `ClearState` | [✅](video-decode.md#decode-clear-state) | [✅](video-processing.md#process-clear-state) | [✅](video.md#encode-clear-state) |
| `SetMarker` | [✅](diagnostics.md#id3d12videodecodecommandlist-setmarker) | [✅](diagnostics.md#id3d12videoprocesscommandlist-setmarker) | [✅](diagnostics.md#id3d12videoencodecommandlist-setmarker) |
| `BeginEvent` | [✅](diagnostics.md#id3d12videodecodecommandlist-beginevent) | [✅](diagnostics.md#id3d12videoprocesscommandlist-beginevent) | [✅](diagnostics.md#id3d12videoencodecommandlist-beginevent) |
| `EndEvent` | [✅](diagnostics.md#id3d12videodecodecommandlist-endevent) | [✅](diagnostics.md#id3d12videoprocesscommandlist-endevent) | [✅](diagnostics.md#id3d12videoencodecommandlist-endevent) |
| `SetProtectedResourceSession` | [✅](video-decode.md#api-id3d12videodecodecommandlist2-setprotectedresourcesession) | [✅](video-processing.md#api-id3d12videoprocesscommandlist2-setprotectedresourcesession) | [✅](video.md#api-id3d12videoencodecommandlist-setprotectedresourcesession) |
| `SetPredication` | [✅](counters-queries-and-predication.md#videodecode-setpredication) | [✅](counters-queries-and-predication.md#videoprocess-setpredication) | [✅](counters-queries-and-predication.md#videoencode-setpredication) |

#### Video operations

| Method | DECODE | PROCESS | ENCODE |
| --- | :---: | :---: | :---: |
| `DecodeFrame` | [✅](video-decode.md#decode-frame) | — | — |
| `DecodeFrame1` | [✅](video-decode.md#decode-frame1) | — | — |
| `ProcessFrames` | — | [✅](video-processing.md#process-frames) | — |
| `ProcessFrames1` | — | [✅](video-processing.md#process-frames1) | — |
| `ProcessFrames2` | — | [✅](video-processing.md#process-frames2) | — |
| `EstimateMotion` | — | — | [✅](video-motion-estimation.md#motion-estimate) |
| `ResolveMotionVectorHeap` | — | — | [✅](video-motion-estimation.md#motion-resolve) |
| `EncodeFrame` | — | — | [✅](video-encoding.md#id3d12videoencodecommandlist2--encodeframe) |
| `EncodeFrame1` | — | — | [✅](video-encoding.md#id3d12videoencodecommandlist4--encodeframe1) |
| `ResolveEncoderOutputMetadata` | — | — | [✅](video-encoding.md#id3d12videoencodecommandlist2--resolveencoderoutputmetadata) |
| `ResolveEncoderOutputMetadata1` | — | — | [✅](video-encoding.md#id3d12videoencodecommandlist4--resolveencoderoutputmetadata1) |
| `ResolveInputParamLayout` | — | — | [✅](video-encoding.md#id3d12videoencodecommandlist4--resolveinputparamlayout) |
| `InitializeExtensionCommand` | [✅](video-extension-commands.md#videodecodecommandlist2-initializeextensioncommand) | [✅](video-extension-commands.md#videoprocesscommandlist2-initializeextensioncommand) | [✅](video-extension-commands.md#videoencodecommandlist1-initializeextensioncommand) |
| `ExecuteExtensionCommand` | [✅](video-extension-commands.md#videodecodecommandlist2-executeextensioncommand) | [✅](video-extension-commands.md#videoprocesscommandlist2-executeextensioncommand) | [✅](video-extension-commands.md#videoencodecommandlist1-executeextensioncommand) |

#### Resource operations, queries and synchronization

| Method | DECODE | PROCESS | ENCODE |
| --- | :---: | :---: | :---: |
| `DiscardResource` | [✅](resource-operations.md#id3d12videodecodecommandlist-discardresource) | [✅](resource-operations.md#id3d12videoprocesscommandlist-discardresource) | [✅](resource-operations.md#id3d12videoencodecommandlist-discardresource) |
| [`WriteBufferImmediate`](resource-operations.md#writebufferimmediate-contract) | [✅](resource-operations.md#id3d12videodecodecommandlist-writebufferimmediate) [if supported](devices-and-capabilities.md#d3d12_feature_data_d3d12_options3) | [✅](resource-operations.md#id3d12videoprocesscommandlist-writebufferimmediate) [if supported](devices-and-capabilities.md#d3d12_feature_data_d3d12_options3) | [✅](resource-operations.md#id3d12videoencodecommandlist-writebufferimmediate) [if supported](devices-and-capabilities.md#d3d12_feature_data_d3d12_options3) |
| [`BeginQuery`](counters-queries-and-predication.md#query-support) | — | — | — |
| `EndQuery` | [✅](counters-queries-and-predication.md#videodecode-endquery) | [✅](counters-queries-and-predication.md#videoprocess-endquery) | [✅](counters-queries-and-predication.md#videoencode-endquery) |
| `ResolveQueryData` | [✅](counters-queries-and-predication.md#videodecode-resolvequerydata) | [✅](counters-queries-and-predication.md#videoprocess-resolvequerydata) | [✅](counters-queries-and-predication.md#videoencode-resolvequerydata) |
| `ResourceBarrier` | [✅](synchronization.md#decode-resource-barrier) | [✅](synchronization.md#process-resource-barrier) | [✅](synchronization.md#encode-resource-barrier) |
| `Barrier` | [✅](synchronization.md#decode-enhanced-barrier) | [✅](synchronization.md#process-enhanced-barrier) | [✅](synchronization.md#encode-enhanced-barrier) |
| [`SignalBarrier`](synchronization.md#signal-barrier) | [Tier 1](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) | [Tier 1](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) | [Tier 1](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) |
| [`WaitBarrier`](synchronization.md#wait-barrier) | [Tier 1](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) | [Tier 1](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) | [Tier 1](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) |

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

<a id="validation"></a>

`ppCommandLists`

An array of [command lists](#recording-lifecycle). Each list must have a successfully closed recording, match the queue type and have a compatible node mask. The application must not submit a bundle directly or reset a recording’s allocator between [Close](#close) and submission. For a list created closed by `CreateCommandList1`, the application must first call `Reset` and successfully close the recording. An empty recording is valid.

If the runtime detects a violation of these requirements, it drops the entire submission and removes the device.

#### Ordering and recording lifetime

Calling `ExecuteCommandLists` twice in succession on the same queue (from the same thread, or different threads) guarantees that the first workload (A) finishes before the second workload (B). Calling `ExecuteCommandLists` with *two* command lists allows the driver to merge the two command lists such that the second command list (D) may begin executing work before all work from the first (C) has finished. Specifically, your application is allowed to insert a fence signal or wait between A and B, and the driver has no visibility into this, so the driver must ensure that everything in A is complete before the fence operation. There is no opportunity to insert a queue `Signal` or `Wait` between lists submitted in a single call, so the driver is able to optimize that scenario.

The driver is free to patch the submitted command lists. It is the calling application’s responsibility to ensure that the graphics processing unit (GPU) is not currently reading any of the submitted recorded command streams from a previous execution.

Applications are encouraged to batch together command list executions to reduce fixed costs associated with submitted commands to the GPU.

The application's responsibility for previous executions concerns each recorded command stream, not the command list object. See [recorded commands and allocator storage](#command-storage).

The debug layer checks for pending executions of the recorded commands, deferred resource transition and query requirements, and resource lifetime violations. It reports an error if a referenced resource or query has been destroyed.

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

Suspended/resumed render passes must be paired within one `ExecuteCommandLists` group. See [render pass recording and execution context](command-list-state.md#render-pass). A list boundary inside a batch is not a new submission boundary. Fine-grained [fence barriers](synchronization.md#fence-barriers) synchronize selected barrier work within a submission.

<a id="completion"></a>

## Completion and fences

<a id="fence-operations"></a>

### Fence values and timelines

The D3D12 API provides explicit APIs to create and synchronize using fences. A fence is a synchronization construct controlled by a `UINT64` value. Fence values are set by the application. A signal operation modifies the fence value and a wait operation blocks until the fence has reached the requested value or greater. An event can be fired when a fence reaches a certain value.

The [`Signal`](#fence-signal) method on the [`ID3D12Fence`](#completion) interface updates a fence from the CPU side. This update occurs immediately. The [`Signal`](#queue-signal) method on [`ID3D12CommandQueue`](#execution-objects) updates a fence from the GPU side. This update occurs after all preceding operations on the command queue have completed.

A command list can signal a fence before the entire submission finishes. [`SignalBarrier`](synchronization.md#signal-barrier) signals the fence when the work and cache operations covered by its barriers have completed. Unrelated work may still be in progress. Successive `SignalBarrier` operations on the same fence must follow the [producer ordering rules](synchronization.md#access-and-producer-order).

A [queue wait](#queue-waits) blocks subsequent work on that queue, not the calling CPU thread. The operation that can satisfy it must be able to run: placing the only satisfying signal behind an unsatisfied wait on the same queue does not make progress.

Within an `ExecuteCommandLists` submission, [`WaitBarrier`](synchronization.md#wait-barrier) waits for all specified fence values before executing its barriers. At [Tier 1](devices-and-capabilities.md#fence-barrier-availability), it accepts only [command list scoped fences](#command-list-scoped-fences). When `SignalBarrier` signals a fence enabled for [queue and CPU synchronization](#allow-queue-and-cpu-sync), another queue can wait for that value using `Wait`, or the CPU can request notification. See [external dependencies](synchronization.md#external-dependencies) for the cache coherency requirements.

A fence *may* be *rewound*. This means that the fence value does not need to solely increment. If a `Signal` operation is enqueued on two different command queues, or if two CPU threads are both calling `Signal` on a fence, there may be a race to determine which `Signal` completes last, and therefore which fence value is the one which will remain. If a fence is rewound, any new waits (including `SetEventOnCompletion` requests) will be compared against the new lower fence value, and therefore may not be satisfied, even if the fence value had previously been high enough to satisfy them. If a race does occur, between a value which will satisfy an outstanding wait, and a lower value which will not, the wait *will* be satisfied regardless of which value remains afterwards.

The fence APIs provide powerful synchronization functionality but can create potentially difficult to debug issues. It is recommended that each fence only be used to indicate progress on one timeline to prevent races between signalers.

[`ID3D12Device3::EnqueueMakeResident`](resources.md#enqueue-make-resident) also signals a fence value. Its signal indicates completion of residency work, not completion of the application's GPU accesses to those resources.

When [subregion notifications](video-encoding-controls.md#source-s04-003) are enabled, the video encoder can signal `ppSubregionFences[i]` while `EncodeFrame1` continues. The signal makes the [output byte ranges for subregion `i`](video-encoding.md#source-s04-009) available for readback, not the entire frame.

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
| <a id="allow-command-list-barriers"></a>`D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` | Requests support for [fence barriers](devices-and-capabilities.md#fence-barrier-availability). Without `D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC`, this selects a [command list scoped fence](#command-list-scoped-fences) usable with both `SignalBarrier` and `WaitBarrier`. |
| <a id="allow-queue-and-cpu-sync"></a>`D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC` | Enables [external dependencies](synchronization.md#external-dependencies) for fence barriers. Requires `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS`. At Tier 1, `SignalBarrier` can signal this fence, but `WaitBarrier` cannot wait on it. Prefer a command list scoped fence for local dependencies because enabling queue and CPU synchronization can significantly reduce barrier performance. |

<a id="fence-observation-requirements"></a>

#### Creation and observation requirements

`D3D12_FENCE_FLAG_SHARED_CROSS_ADAPTER` requires `D3D12_FENCE_FLAG_SHARED`. `D3D12_FENCE_FLAG_NON_MONITORED` creation requires both sharing flags and adapter support for non-monitored fences. Unsupported flag combinations fail with `E_INVALIDARG`.

Adapter fence support is described by [`DXGI_ADAPTER_DESC3::Flags`](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_6/ns-dxgi1_6-dxgi_adapter_desc3), including `DXGI_ADAPTER_FLAG3_SUPPORT_MONITORED_FENCES` and `DXGI_ADAPTER_FLAG3_SUPPORT_NON_MONITORED_FENCES`. When `IDXGIAdapter4` is available, obtain the description through [`IDXGIAdapter4::GetDesc3`](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_6/nf-dxgi1_6-idxgiadapter4-getdesc3).

See [shared fences](sharing-and-interoperability.md#sharing-synchronization).

Non-monitored fences are used for GPU-side synchronization. They do not provide the CPU progress observation operations of monitored fences. `ID3D12Fence::Signal` and `ID3D12Fence::SetEventOnCompletion` reject a non-monitored fence with `E_INVALIDARG`. `GetCompletedValue` is invalid for a non-monitored fence and returns `UINT64_MAX`. That value is not a completed-work measurement. Multi-fence CPU notification/wait also requires CPU-wait-capable fences, not non-monitored fences. Non-monitored instances do not report `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` and are not eligible for command list fence barriers.

Creating a shared fence for fence barriers requires [`D3D12_FENCE_BARRIERS_SUPPORT_FLAG_SHARED_FENCES`](devices-and-capabilities.md#d3d12-fence-barriers-support-flags). The application must request both `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` and `D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC`. Creation can fail if the device or platform cannot supply a GPU-accessible fence. A fence is eligible for fence barriers only if [`GetCreationFlags`](#fence-creation-flags) reports `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS`.

<a id="command-list-scoped-fences"></a>

### Command list scoped fences

Command List Scoped fences are fences created with the `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` bit set but without the `D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC` bit set. Command List Scoped fences are usable with `ID3D12Fence::Signal` and command list `SignalBarrier` and `WaitBarrier` methods, but cannot support `ID3D12CommandQueue::Wait`, `ID3D12CommandQueue::Signal`, or `ID3D12Fence::SetEventOnCompletion`. Command List Scoped fences are designed to efficiently manage barrier dependencies within a single command list or a set of command lists in the same `ExecuteCommandLists` scope. The primary use for Command List Scoped fences is to perform efficient split barrier operations.

Within a single `ExecuteCommandLists` submission, [`WaitBarrier`](synchronization.md#wait-barrier) can wait for an earlier [`SignalBarrier`](synchronization.md#signal-barrier) to complete. The signal and wait can be in the same command list or in different command lists in that submission.

A signal from outside that submission can also satisfy the wait. This includes `ID3D12Fence::Signal` on the CPU and `SignalBarrier` on another queue. In these cases, the application must independently guarantee that the wait condition is already satisfied when the GPU reaches `WaitBarrier`. A command list scoped fence therefore cannot by itself synchronize work across queues.

> For example, submitting work to queue A before submitting work to queue B does not guarantee that A's `SignalBarrier` completes before B reaches `WaitBarrier`. The application can establish that order by signaling a separate queue fence on A after the producing submission and issuing a [queue wait](#queue-waits) on B before the consuming submission.

At [fence barriers Tier 1](devices-and-capabilities.md#fence-barrier-availability), the system cannot distinguish a command list stalled in `WaitBarrier` from a GPU hang. An earlier `SignalBarrier` in the same submission can complete without another queue having to run. If the wait instead depends on a pending signal from another queue, the system cannot guarantee that the other queue will run in time. The stall can trigger Windows timeout detection and recovery (TDR) and cause device removal.

`ID3D12Fence::GetCompletedValue` always returns UINT64_MAX for Command List Scoped fences. While a command list is executing and using a command list scoped fence, another command list, the CPU or another queue must not concurrently signal that fence.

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

<a id="status-fences"></a>

### Protected session status fences

The D3D12 protected resource session has a status fence whose fence value is incremented whenever protected content becomes invalid.  The application can query the session status. Content invalidation typically occurs when the system enters a sleep state and wakes back up. Driver or hardware tamper protection can also invalidate the content.

[`ID3D12ProtectedSession::GetStatusFence`](#api-id3d12protectedsession-getstatusfence) returns this read-only fence.

Read-only status fences must not be signaled through `ID3D12Fence::Signal`, `ID3D12CommandQueue::Signal`, or `ID3D12Device3::EnqueueMakeResident`. Their values track protected content validity, not completion of submitted application work.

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

On a functioning device, success means the runtime queued the signal. The call does not wait for [GPU completion](#fence-operations). If the driver reports a [device failure](#queue-fence-failures) for a native fence, this call need not fail.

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

Command list scoped fences cannot be used with queue `Wait`.

#### Parameters

`pFence`

A pointer to the [ID3D12Fence](#completion) object.

`Value`

The value that the command queue is waiting for the fence to reach or exceed.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

If the driver reports a [device failure](#queue-fence-failures) for a native fence, this call need not fail.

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

CPU signaling does not wait for GPU work. The application must not signal a [read-only status fence](#status-fences). It may initialize a [command list scoped fence](#command-list-scoped-fences) before GPU use, but must not signal it while it is in use.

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

For a [status fence](#status-fences), the value tracks changes in protected content validity. For a [command list scoped fence](#command-list-scoped-fences), the method always returns `UINT64_MAX`. Calling it on a [non-monitored fence](#fence-observation-requirements) is invalid and also returns `UINT64_MAX`. Neither `UINT64_MAX` result measures GPU progress. See [device removal](#completion-lifetime).

### Fence event notification

With a non-null `hEvent`, the application supplies and owns the [Windows event handle](https://learn.microsoft.com/en-us/windows/win32/sync/event-objects). Both methods also accept a null handle for a blocking CPU wait.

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

With a non-null `hEvent`, the method registers the event for notification when the fence reaches or exceeds `Value`.

If `hEvent` is null, the calling thread waits until the fence reaches or exceeds `Value` or the method fails.

This method can be safely called from multiple threads at one time.

##### Parameters

`Value`

The fence value when the event is to be signaled.

`hEvent`

A handle to the event object.

##### Return values

This method returns `E_OUTOFMEMORY` if the kernel components don’t have sufficient memory to store the event in a list. See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

[Device removal](#completion-lifetime) can satisfy a notification. [Command list scoped fences](#command-list-scoped-fences) do not support this method. For a [non-monitored fence](#fence-observation-requirements), the method returns `E_INVALIDARG`.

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

The method compares each fence in `ppFences` with the corresponding threshold in `pFenceValues`. With a non-null `hEvent`, it registers the event for notification when [all or any](#multiple-fence-flags) of the thresholds are reached.

If `hEvent` is null, the calling thread waits until the selected wait condition is satisfied or the method fails.

The runtime does not retain either array after the call returns.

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

The method returns `E_INVALIDARG` for unrecognized `Flags` bits and can return `E_OUTOFMEMORY` if allocation fails. Each fence must support CPU waits. [Non-monitored](#fence-observation-requirements) and [command list scoped](#command-list-scoped-fences) fences are ineligible. As with [single-fence notification](#id3d12fenceseteventoncompletion), device removal can satisfy the wait.

<a id="completion-lifetime"></a>

### Completion, device removal, and lifetime

Device removal signals fences that support CPU waits to `UINT64_MAX`, satisfying all outstanding thresholds on those fences. To receive a notification on removal, register an event at `UINT64_MAX` with [`SetEventOnCompletion`](#id3d12fenceseteventoncompletion).

A signaled event or a value of `UINT64_MAX` alone cannot distinguish normal completion from device removal. Check [`GetDeviceRemovedReason`](diagnostics.md#id3d12device-getdeviceremovedreason) before relying on the results of GPU work.

<a id="lifetime"></a>

#### Reclaiming storage after GPU use

To use a fence value to reclaim [allocator storage](#command-storage) or release a [resource](resources.md#resource-heap-ownership), signal the fence after the last relevant use. Competing CPU or queue signals must not satisfy the threshold earlier.

The application can release a resource before the entire command list finishes if a [fence barrier](synchronization.md#fence-barriers) proves that all GPU uses of the resource have completed and no later use remains. The [allocator](#allocator-reset) must still retain storage for every recording in use.

Before the application reuses storage, every GPU use of that storage must have completed. Fence storage must remain valid while GPU work references it.

<a id="background-processing"></a>

## Background processing

A driver can profile a workload and use the measurements to optimize subsequent execution, for example by recompiling a pipeline state object. `SetBackgroundProcessingMode` controls this optional work. It does not disable processing required for correctness or synchronize GPU queues.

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

`Mode` controls future profiling and shader recompilation. `MeasurementsAction` selects what the driver should do with the measurements already collected.

[`D3D12_FEATURE_DATA_D3D12_OPTIONS6::BackgroundProcessingSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6) reports driver support. Without support, a valid call signals the supplied event, if any, and writes `FALSE` to `pbFurtherMeasurementsDesired` if supplied, even when no event was requested.

If an app (eg. PIX) wishes to change mode with completely deterministic behavior, they must drain all GPU queues and wait for idle before calling `SetBackgroundProcessingMode`.

#### Background processing modes

`D3D12_BACKGROUND_PROCESSING_MODE_ALLOWED` is the default state, in which drivers may instrument workloads in any manner of their choosing, and may submit CPU tasks (typically PSO recompiles) to the D3D12 runtime for execution at idle priority by default.  The goal of this mode is to enable dynamic optimizations, but without impacting foreground rendering performance.

`D3D12_BACKGROUND_PROCESSING_MODE_ALLOW_INTRUSIVE_MEASUREMENTS` hints that the driver should prioritize richness and completeness of instrumentation over avoiding glitches, because the rendering currently taking place is being done specifically for training purposes and does not need to execute with usual smooth performance.  This kind of heavy-weight profiling will be used by analysis tools such as PIX.  It could also be used by benchmarks to warm the optimization state before taking their actual performance measurements, or directly by games at appropriate times (eg. pre-training the driver by rendering invisible content behind a menu).

`D3D12_BACKGROUND_PROCESSING_MODE_DISABLE_BACKGROUND_WORK` prevents the execution of background processing tasks.  When this flag is first turned on, all submitted tasks will be allowed to run to completion.

While background work is disabled, the driver may skip submission. If it calls `QueueProcessingWorkCb`, the runtime cancels the task rather than failing the submission. It invokes `pfnCancel`, if supplied, before returning. The driver need not synchronize submissions with mode changes.

When the same call requests a commit and disables background work, the driver can submit work for that commit before returning from the mode DDI. The runtime then stops accepting new work for execution. Tasks already accepted, including those submitted for the commit, run to completion.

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

The driver reports whether it needs further measurements through `pbFurtherMeasurementsDesired`. For example, playback of a single frame in PIX can identify opportunities for constant folding.  Once the resulting optimized shaders have been applied, further optimizations might be identified by profiling the workload again with that first round of optimization in place. The driver writes `FALSE` once it reaches a steady state and identifies no further optimizations. Analysis tools that replay a frame until the driver writes `FALSE` should limit the number of attempts in case the driver never reaches a steady state.

#### Parameters


`Mode`

Selects the [background processing mode](#background-processing-modes).

`MeasurementsAction`

Selects the [action for previous measurements](#measurement-actions).

`hEventToSignalUponCompletion`

Optional event signaled when the commit's background tasks finish. Must be null unless the action is `COMMIT_RESULTS` or `COMMIT_RESULTS_HIGH_PRIORITY`.

`pbFurtherMeasurementsDesired`

Optional output that receives `TRUE` if the driver requests [further measurements](#further-measurements) and `FALSE` at steady state.


#### Return values

The method returns `S_OK` on success. It can fail for invalid mode, action or event combinations, or if the runtime cannot allocate tracking storage. Modes and actions that require developer mode are invalid when developer mode is disabled.

<a id="driver-responsibilities"></a>

## Driver responsibilities

### Driver threading

Drivers are expected to implement the threading model described in this
document. The one exception is the atomicity of command queue operation.
The runtime serializes calls on each command queue. Calls on different queues can proceed concurrently, including [`ExecuteCommandLists`](#execute-command-lists-ddi).
Additionally, the runtime acquires the command queue lock around the
DXGI Present and Blt DDIs. Drivers can thus assume that the following
DDI calls are serialized:

- [ExecuteCommandLists](#execute-command-lists-ddi)
- [UpdateTileMappings](resources.md#update-tile-mappings)
- [CopyTileMappings](resources.md#copy-tile-mappings)

### Command list resource lifetime

The [recording lifetime rules](#command-storage) prevent submission of a recording that references a destroyed resource. They do not constrain destruction order. The driver must tolerate destruction of a command list after destruction of the resources, pipeline state objects or queries it references.

<a id="driver-recording-objects"></a>

### Driver recording objects and storage

<a id="object-model"></a>

#### Objects and recording lifetime

The `_0040` protocol separates command storage from the machinery that records commands. A command pool owns the storage, a command recorder performs CPU recording and a driver command list identifies the list object. The older protocol uses a driver command allocator for recording storage.

The driver must support concurrent recording by distinct recorders targeting one pool. Each recorder can serve only one active recording at a time. At the API, [one list at a time](#command-storage) can record into an application allocator, and the application must [serialize calls](#threading) on each list.

A reset associates the new recording with a recorder. Normally, closing the list releases the recorder for reuse. [Failed recordings](#failed-recording) can release it without a Close DDI. Creating an application list in the recording state can require both creation and initialization DDIs for the same recording.

After `Close`, the pool still backs the commands. The runtime may reuse, retarget or destroy an idle recorder while those commands execute, provided the pool storage remains valid. Reusing the recorder or resetting the list neither reclaims storage nor proves GPU completion.

<a id="recording-identifiers"></a>

##### Recording generation identifiers

The `UINT64 ID` in driver list creation and reset identifies a recording
generation, not the persistent application or driver command list object.
Valid IDs must be unique within the driver device, apart from eventual
64-bit wraparound. Zero and `UINT64_MAX` are reserved; `UINT64_MAX` denotes
no current recording, including initially closed creation.

Creation and an implicit reset that initialize the same recording may use the same ID. A subsequent application `Reset` starts a new recording with a new valid ID. The driver cannot assume a particular starting value, sequence or ordering. IDs need not be unique across devices.

<a id="target-and-reclamation"></a>

##### Targets, reset and destruction

The runtime may change a recorder's pool target only while that recorder is
idle. An idle recorder may retain a stale, non-owning target identity. It does
not keep the target pool alive. Before recording resumes, the runtime must
establish a valid target association.

The runtime must not reset or destroy a pool while a CPU recording uses it or while any GPU use of its storage remains outstanding. The application must synchronize GPU completion before reclaiming the storage. Neither operation waits for completion. Reset makes the storage available for reuse. Both operations invalidate the old recordings even if the command list objects still exist. An invalidated recording must not be submitted or selected for execution.

Before destroying a recorder, its associated command list must be closed or
destroyed. Destroying a command list may abandon an open recording without a
preceding Close DDI. The driver must release that recording's CPU recorder
use during abandonment.

Destroying a list ends its driver object lifetime, not the lifetime of
pool-backed recordings that are still executing. Driver cleanup must also
obey the [command list resource lifetime rule](execution.md#driver-responsibilities):
referenced resources may already have been destroyed. Cleanup must not
require an implicit Close that accesses those resources.

<a id="failed-recording"></a>

##### Failed recording and recorder reuse

A recording error prevents execution of the recording and further resets of that list object. Application `Close` ends recording and releases the allocator and recorder even if the runtime skips the Close DDI. If the device remains usable, a different compatible list may then use them while the failed list object still exists.

Reporting the error does not release the recorder. Even for an [initialization error](#lifecycle-driver-errors), the runtime must wait for application `Close` or list destruction before assigning the recorder to another recording. The driver may clean up failed recording state earlier if it preserves other recordings and required object lifetimes. Retaining a reference to a recorder is distinct from using it to record commands.

After logical closure, the driver must tolerate reuse, idle retargeting or [destruction of the recorder](#target-and-reclamation) without a Close DDI. Later cleanup of the failed list must not release, reset or invalidate a successor recording or its allocations. It must not dereference a destroyed recorder, pool or referenced resource, or require an implicit `Close`.

<a id="private-storage"></a>

#### Private storage and errors

For each allocator, pool, recorder or list, the runtime queries and allocates private driver storage before creation.

The actual supplied private pointer is aligned to `MEMORY_ALLOCATION_ALIGNMENT`:
16 bytes on Win64 and 8 bytes on Win32. The runtime owns this region. The
driver owns auxiliary allocations it makes for the object and must release
them during destruction. The driver's Destroy DDI does not free the supplied
runtime-owned private region.

Creation returns an `HRESULT`. On failure the driver must clean up its partial
initialization and auxiliary allocations. The runtime does not call Destroy
for a failed creation. After successful creation, subsequent abandonment or
initialization failure requires destruction of that successfully created
object before its supplied storage is released.

Reset and Close DDIs report recording failures through the [deferred error callback](#lifecycle-driver-errors). Pool/allocator Reset must not wait for GPU completion.

<a id="recording-descriptions"></a>

#### Common recording descriptions

<a id="shared-recording-descriptions"></a>

`D3D12DDI_COMMAND_LIST_TYPE` distinguishes direct-style recording from bundles.
It is not the application's full `D3D12_COMMAND_LIST_TYPE` enumeration;
compute, copy and video API enum values must not be cast to this DDI enum.
`QueueFlags` identifies the workload capabilities of the recording machinery.
The paging flag is a driver interface flag, not an additional application
command list type.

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

`CommandListFlags` carries diagnostic-marker controls, including the full-pipeline
marker flag named with the `_0010` suffix. It is not the application's
`D3D12_COMMAND_LIST_FLAGS` creation flags type. `NodeMask` selects the list's
device node under the [device/node model](devices-and-capabilities.md#adapter-identity-and-linked-nodes).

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


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | Driver device receiving the call. |
| `pArgs` | `PFND3D12DDI_CALC_PRIVATE_COMMAND_POOL_SIZE_0040`, `PFND3D12DDI_CREATE_COMMAND_POOL_0040` | [in] Command pool creation description. |
| `hCommandPool` | `PFND3D12DDI_CREATE_COMMAND_POOL_0040`, `PFND3D12DDI_DESTROY_COMMAND_POOL_0040`, `PFND3D12DDI_RESET_COMMAND_POOL_0040` | Driver command pool handle. |


<a id="command-recorders"></a>

#### Command recorders

Recorder creation does not begin a recording or select a target pool.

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


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | Driver device receiving the call. |
| `pArgs` | `PFND3D12DDI_CALC_PRIVATE_COMMAND_RECORDER_SIZE_0040`, `PFND3D12DDI_CREATE_COMMAND_RECORDER_0040` | [in] Command recorder creation description. |
| `hCommandRecorder` | `PFND3D12DDI_CREATE_COMMAND_RECORDER_0040`, `PFND3D12DDI_DESTROY_COMMAND_RECORDER_0040`, `PFND3D12DDI_COMMAND_RECORDER_SET_COMMAND_POOL_AS_TARGET_0040` | Driver command recorder handle. |
| `hCommandPool` | `PFND3D12DDI_COMMAND_RECORDER_SET_COMMAND_POOL_AS_TARGET_0040` | Driver command pool handle. |


<a id="command-lists"></a>

#### Command list creation and recording

Driver command list creation receives separate driver and runtime list handles. The creation description does not supply a pool or recorder.

`PFND3D12DDI_RESETCOMMANDLIST_0040` supplies the recorder, [recording ID](#recording-identifiers) and marker flags. The recorder must be available and have a valid target pool. The new recording leaves prior pool allocations intact. The runtime establishes [initial command list state](command-list-state.md#state-index) through separate DDIs.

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


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | `PFND3D12DDI_CALC_PRIVATE_COMMAND_LIST_SIZE_0040`, `PFND3D12DDI_CREATE_COMMAND_LIST_0040`, `PFND3D12DDI_DESTROYCOMMANDLIST` | Driver device receiving the call. |
| `pArgs` | `PFND3D12DDI_CALC_PRIVATE_COMMAND_LIST_SIZE_0040`, `PFND3D12DDI_CREATE_COMMAND_LIST_0040` | [in] Command list creation description. |
| `hCommandList` | `PFND3D12DDI_CREATE_COMMAND_LIST_0040`, `PFND3D12DDI_RESETCOMMANDLIST_0040`, `PFND3D12DDI_CLOSECOMMANDLIST`, `PFND3D12DDI_DESTROYCOMMANDLIST` | Driver command list for the operation. |
| `hRTCommandList` | `PFND3D12DDI_CREATE_COMMAND_LIST_0040` | Runtime command list handle. |
| `pArgs` | `PFND3D12DDI_RESETCOMMANDLIST_0040` | [in] Command list reset description. |


<a id="lifecycle-driver"></a>
<a id="driver-responsibilities-and-error-reporting"></a>

### Recording lifecycle and error reporting

The driver may copy commands or reference their storage. When the runtime resets a command list, the driver must preserve earlier recordings and their bundle references for as long as the [allocator storage](#command-storage) remains valid.

The `_0040` reset arguments identify a [recorder](#object-model) associated with a command pool. Earlier versions identify a command allocator. In both cases the runtime supplies the initial pipeline state through state setting DDIs.

The runtime calls `PFND3D12DDI_CLOSECOMMANDLIST` unless a recorded error prevents it. Resetting the allocator invokes the storage reset DDI for the command pool or driver allocator.

<a id="lifecycle-driver-errors"></a>

#### Deferred recording errors

##### PFND3D12DDI_SETCOMMANDLISTERROR_CB

```cpp
typedef VOID (APIENTRY CALLBACK *PFND3D12DDI_SETCOMMANDLISTERROR_CB)( D3D12DDI_HRTCOMMANDLIST hRTCommandList, HRESULT Error );
```

`SetCommandListErrorCb` is used for errors encountered while executing
command list recording DDIs. There are only 3 errors which drivers
should pass to this function:

- `E_OUTOFMEMORY`
- `D3DDDIERR_DEVICEREMOVED`
- `D3DDDIERR_APPLICATIONERROR`

After the `SetCommandListErrorCb` runtime callback is called, the runtime will drop all
calls into the driver which record commands on the specified command
list.

`Reset` can return `S_OK` even if the driver reports an error while initializing the new recording. The runtime stores the error for [`Close`](#close) to report.


The runtime retains the first command list error. `Close` and subsequent attempts to [reset the list](#list-reset-validation) return that error, even if the device is later removed.

The runtime preserves `E_OUTOFMEMORY` unless the device has already been removed. `D3DDDIERR_DEVICEREMOVED` and `D3DDDIERR_APPLICATIONERROR` cause device removal and translate to `DXGI_ERROR_DEVICE_REMOVED`. [`GetDeviceRemovedReason`](diagnostics.md#id3d12device-getdeviceremovedreason) reports the more specific reason.


###### Parameters

`hRTCommandList`

Runtime command list handle.

`Error`

Failure code reported to the runtime.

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

In `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124`, the draw and dispatch entries below receive `D3D12DDI_API_HCOMMANDLIST` for runtime bypass. `pfnExecuteBundle` receives `D3D12DDI_HCOMMANDLIST` for both command lists.

Enabling the debug layer disables runtime bypass. The driver receives the same handle type whether the application calls the driver directly or through the runtime.

The API handle identifies the application-side object/header, not the driver's ordinary command list storage. The published `GetDriverCommandListHandle` helper obtains `pDriverObject` from that header. The driver must not treat the API handle itself as its ordinary private object pointer.

| Current member | Signature | Contract |
| --- | --- | --- |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124::pfnDrawInstanced` | `PFND3D12DDI_DRAWINSTANCED_0114` | [Direct draw DDIs](vertex-processing.md#driver-draw) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124::pfnDrawIndexedInstanced` | `PFND3D12DDI_DRAWINDEXEDINSTANCED_0114` | [Direct draw DDIs](vertex-processing.md#driver-draw) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124::pfnDispatch` | `PFND3D12DDI_DISPATCH_0114` | [Dispatch DDI](compute.md#driver-dispatch) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124::pfnExecuteBundle` | `PFND3D12DDI_EXECUTE_BUNDLE` | [Bundle execution DDI](execution.md#bundle-driver) |

<a id="protected-session-driver"></a>

### Protected session binding DDI

<a id="driver-interface"></a>

#### PFND3D12DDI_SETPROTECTEDRESOURCESESSION_0030

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_SETPROTECTEDRESOURCESESSION_0030 )( D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hProtectedResourceSession );
```

For [`SetProtectedResourceSession`](#api-id3d12graphicscommandlist3-setprotectedresourcesession), the runtime passes ordinary driver handles in the 3D table and in the video tables that support the operation. A null session handle clears the association.

##### Parameters

`hCommandList`

Driver command list for the operation.

`hProtectedResourceSession`

Driver protected resource session handle.

<a id="bundle-driver"></a>

### PFND3D12DDI_EXECUTE_BUNDLE

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_EXECUTE_BUNDLE )(
    D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HCOMMANDLIST hBundle );
```

`hCommandList` identifies the parent direct command list and `hBundle` the closed bundle. Both are [driver command list handles](#work-command-handles).

The driver chooses how to implement the bundle, for example by CPU expansion or GPU indirection. It must preserve the [recording selected by ExecuteBundle](#executebundle) across subsequent bundle resets. Report failures through the [recording error callback](#lifecycle-driver-errors).

#### Parameters

`hCommandList`

Driver command list for the operation.

`hBundle`

Driver command list handle of the bundle to execute.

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

On a kernel-mediated submission path, when the command list execution DDI is called, the driver must immediately
call the command buffer submission callback. Drivers may not defer
submission of command buffers until a later time.

If the driver cannot resolve an execution failure during the submission attempt, it must report device failure through [`PFND3D12DDI_SETERROR_CB`](devices-and-capabilities.md#pfnd3d12ddi_seterror_cb). A failed submission callback can be handled during the attempt. The driver cannot return a recoverable execution error to the application or defer it to `Close`.

#### Parameters

`hCommandQueue`

Driver command queue for the operation.

`Count`

Number of entries in `pCommandLists`.

`pCommandLists`

[in] Array of `Count` driver command list handles to execute.

<a id="submission-driver"></a>

<a id="driver-submission-transport"></a>

### Driver submission transport

<a id="shared-callback-contract"></a>

#### Common callback contract and handle domains

<a id="shared-callback-contract-and-handle-domains"></a>

The common callbacks are supplied through the device's `pKTCallbacks`
`D3DDDI_DEVICECALLBACKS` table. Their first `HANDLE hDevice` identifies the
runtime device callback context, not a UMD-private `D3D12DDI_HDEVICE` or an
application command queue. See
[runtime callback storage](devices-and-capabilities.md#callback-storage) for table lifetimes and
[driver device creation](devices-and-capabilities.md#pfnd3d12ddi_createdevice_0003-and-pfnd3d12ddi_createdevice_0109) for callback interface selection.

Context and hardware queue `HANDLE` values returned by these D3D12 runtime
callbacks are opaque runtime handles. The runtime translates them to kernel
handles when performing the operation. In contrast, returned `D3DKMT_HANDLE`
synchronization object values are OS synchronization object handles. Neither
kind is interchangeable with a UMD private fence handle.

Array counts must match the supplied arrays and respect fixed capacities. Reserved flag bits must be zero. Each callback returns an `HRESULT` for its operation. On some device removal paths the callback can still return `S_OK` after device failure.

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

The common CreateContext forms create device-associated contexts for driver
internal work. Both supply node ordinal, engine affinity, context flags and
private KMD data, returning `hContext`. The non-virtual form additionally
returns the software submission command buffer and allocation/patch lists.
The virtual form creates a GPU virtual address context. These are distinct
from [queue/group-associated context callbacks](command-queues.md#context-creation-callbacks).

CreateHwQueue supplies a context handle and hardware queue flags/private
data, and returns a hardware queue handle plus its progress fence handle and
CPU/GPU addresses. At the `_0050` queue/group interface, the common creation
callback is for internal contexts, not for creating a global hardware queue
against a context owned by an application queue or scheduling group.

The UMD destroys its internal contexts and hardware queues through the matching common Destroy callbacks. Unlike the [legacy compatibility callback](command-queues.md#legacy-destroy-context), these callbacks destroy the objects. `DestroyContext` rejects contexts owned by an application queue or scheduling group. `DestroyHwQueue` rejects both contexts and hardware queues owned by either. The UMD must respect the [creation window](command-queues.md#context-creation-window) and runtime ownership of application-associated objects.

If the specified context has not finished the work that is currently queued to it, the `pfnDestroyContextCb` function blocks until the context finishes its work and then returns.

<a id="pfnd3dddi_createcontextcb"></a>
<a id="pfnd3dddi_createcontextvirtualcb"></a>
<a id="pfnd3dddi_destroycontextcb"></a>
<a id="pfnd3dddi_createhwqueuecb"></a>
<a id="pfnd3dddi_destroyhwqueuecb"></a>

##### Parameters


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3DDDI_CREATECONTEXTCB` | [in, out] Context creation inputs and returned context and submission buffer information. |
| `pArgs` | `PFND3DDDI_CREATECONTEXTVIRTUALCB` | [in, out] Virtual-address context creation inputs and returned context handle. |
| `pArgs` | `PFND3DDDI_DESTROYCONTEXTCB` | [in] Context destruction request. |
| `pArgs` | `PFND3DDDI_CREATEHWQUEUECB` | [in, out] Hardware queue creation inputs and returned queue and progress fence information. |
| `pArgs` | `PFND3DDDI_DESTROYHWQUEUECB` | [in] Hardware queue destruction request. |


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

For contexts that support GPU virtual addressing, the driver generates commands in user mode, manages its own command buffer pool and uses `pfnSubmitCommandCb`. These contexts do not use the legacy allocation or patch location lists.

`pfnSubmitCommandCb` replaces the old [pfnRenderCb](#kernel-submission) for such contexts and must be used in its place. Contexts that operate in legacy patch mode must continue to use the old `pfnRenderCb`.

Although the user mode driver doesn't generate patch locations it must still generate a list of the primaries that are being written to. The video memory manager uses this list of written primaries to identify the primary allocations each command buffer writes. This information is used to synchronize rendering to the primaries with `Flip` operations.

| Callback | Request and result responsibilities |
|---|---|
| `PFND3DDDI_RENDERCB` | Supply the context, command offset/byte length, allocation and patch counts, broadcast contexts and any resize requests in `D3DDDICB_RENDER`. The in/out payload returns the next command buffer/list information for continued legacy recording. |
| `PFND3DDDI_SUBMITCOMMANDCB` | Supply GPU command address/length, broadcast contexts, written primaries and submission private data in `D3DDDICB_SUBMITCOMMAND`. Broadcast contexts must belong to one queue and must not be owned by a scheduling group. |
| `PFND3DDDI_SUBMITCOMMANDTOHWQUEUECB` | Supply the hardware queue handle, command address/length, progress fence ID, written primaries and private data in `D3DDDICB_SUBMITCOMMANDTOHWQUEUE`. The runtime translates the hardware queue handle and performs the kernel submission. |

Submission private data is input to the KMD. The runtime may augment the submitted written-primary set with tracked application references.

<a id="pfnd3dddi_rendercb"></a>
<a id="pfnd3dddi_submitcommandcb"></a>
<a id="pfnd3dddi_submitcommandtohwqueuecb"></a>

##### Parameters


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3DDDI_RENDERCB` | [in, out] Command submission inputs and returned recording buffer and list information. |
| `pArgs` | `PFND3DDDI_SUBMITCOMMANDCB` | [in] GPU virtual-address command submission request. |
| `pArgs` | `PFND3DDDI_SUBMITCOMMANDTOHWQUEUECB` | [in] Hardware queue command submission request. |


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

Blt is deprecated and unused.

`GetPresentPrivateDriverDataSize` returns the number of bytes required for the present request. The runtime supplies that storage to `Present` from the allocator. The storage remains valid for the recorded operation. If the size is zero, the runtime supplies no private data storage.

`Present` writes allocation and broadcast information, `AddedGpuWork`, back buffer multiplicity and any interval override to `pPresent`. For software scheduling the driver writes `pPresentContexts`. For hardware scheduling it writes `pPresentHwQueues`. The runtime passes null for the unused output. The driver may or may not record work into the command list as part of the `Present` operation. If no work was recorded, an otherwise-empty command list does not need to be submitted by the runtime/application to the queue prior to sending a present history token to the OS.

<a id="pfnd3d12ddi_blt"></a>
<a id="pfnd3d12ddi_get_present_private_driver_data_size"></a>
<a id="pfnd3d12ddi_present_0051"></a>

#### Parameters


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


<a id="fence-driver-objects"></a>

### Fence driver objects and backing

<a id="ddi-fence-barrier-support"></a>

#### D3D12DDICAPS_FENCE_BARRIERS_SUPPORT_DATA_0126

Starting at core DDI revision 0126, the runtime calls [GetCaps](devices-and-capabilities.md#pfnd3d12ddi_getcaps) with `D3D12DDICAPS_TYPE_0126_FENCE_BARRIERS_SUPPORT` for each node and command list type. The result supplies the driver tier for [D3D12_FEATURE_DATA_FENCE_BARRIERS](devices-and-capabilities.md#d3d12-feature-data-fence-barriers).

```cpp
typedef enum D3D12DDI_FENCE_BARRIERS_TIER
{
    D3D12DDI_FENCE_BARRIERS_TIER_NOT_SUPPORTED = 0,
    D3D12DDI_FENCE_BARRIERS_TIER_1             = 1,
    D3D12DDI_FENCE_BARRIERS_TIER_2             = 2,
} D3D12DDI_FENCE_BARRIERS_TIER;

typedef struct D3D12DDICAPS_FENCE_BARRIERS_SUPPORT_DATA_0126
{
    UINT                            NodeMask;
    D3D12DDI_COMMAND_QUEUE_FLAGS    QueueType;
    D3D12DDI_FENCE_BARRIERS_TIER    FenceBarriersTier;
} D3D12DDICAPS_FENCE_BARRIERS_SUPPORT_DATA_0126;
```

##### Members

| Member | Description |
| --- | --- |
| `NodeMask` | [in] A single bit identifying the driver node corresponding to the API node. |
| [`QueueType`](#recording-descriptions) | [in] Direct command lists and bundles use `3D`, `COMPUTE` and `COPY` together. Compute uses `COMPUTE` and `COPY`. Copy uses `COPY`. Video decode, process and encode each use their corresponding video queue flag. |
| `FenceBarriersTier` | [out] The driver's [fence barrier tier](devices-and-capabilities.md#fence-barrier-availability) for this node and queue type. |

##### Remarks

The driver must support enhanced barriers and 64-bit atomic operations to report either tier. Reporting support for a video queue also requires the [video command list fence barrier entries](synchronization.md#driver-current-barrier-roles) at video feature version 48 or later. If the query fails or the driver reports support without these prerequisites, device creation fails with `DXGI_ERROR_DRIVER_INTERNAL_ERROR`.

The runtime reports `D3D12_FENCE_BARRIERS_SUPPORT_FLAG_SHARED_FENCES` device-wide if at least one node and queue type supports fence barriers and the device supports native GPU fences.

<a id="ddi-extended-log-support"></a>

#### D3D12DDICAPS_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_DATA_0128

The runtime queries [GetCaps](devices-and-capabilities.md#pfnd3d12ddi_getcaps) with `D3D12DDICAPS_TYPE_0128_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT` when native GPU fences are supported, hardware scheduling extended logging is enabled and supported by the OS, and the driver supports WDDM 3.2 or later and core DDI revision 0128 or later. A failed query causes device creation to fail with `DXGI_ERROR_DRIVER_INTERNAL_ERROR`.

```cpp
typedef enum D3D12DDI_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_FLAGS_0128
{
    D3D12DDI_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_FLAG_0128_NONE = 0x0,
    D3D12DDI_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_FLAG_0128_SUPPORTED = 0x1,
} D3D12DDI_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_FLAGS_0128;

typedef struct D3D12DDICAPS_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_DATA_0128
{
    UINT NodeMask;
    D3D12DDI_COMMAND_QUEUE_FLAGS QueueType;
    D3D12DDI_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_FLAGS_0128 SupportFlags;
} D3D12DDICAPS_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_DATA_0128;
```

##### Members

| Member | Description |
| --- | --- |
| `NodeMask` | [in] The single driver node bit used for [fence barrier support](#ddi-fence-barrier-support). |
| `QueueType` | [in] The same combination of queue flags as for [fence barrier support](#ddi-fence-barrier-support). |
| `SupportFlags` | [out] `D3D12DDI_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_FLAG_0128_SUPPORTED` indicates extended log support for this node and queue type. Without that support, the runtime limits the reported [fence barrier tier](devices-and-capabilities.md#fence-barrier-availability) to Tier 1. |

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

`FenceValue.BaseAddress` describes the value's GPU placement when supplied.
`FenceMonitoredValue` is a retained, unused placement in this contract. The
runtime supplies a zero `BaseAddress` there. It does not identify a second
usable GPU location.

`Flags` is also retained and unused in this contract. Despite its name,
`BOTTOM_OF_PIPE` adds no signal-placement, ordering or completion behavior
beyond the [queue timeline and ordering rules](execution.md#fence-operations).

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

`FenceType` selects the active union member and the
[creation protocol](#fence-creation-lifecycle). Command list scoped creation
requires the applicable [fence barrier support and API flags](execution.md#fence-flags). The [size query rules](#fence-private-sizing) determine which
description fields are valid during sizing, independently of creation.

<a id="fence-private-sizing"></a>

#### Fence private size queries

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEFENCESIZE_0116 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_FENCE_0116* pArgs );
```

The runtime supplies only `FenceType` to the `_0116` size query. It zero-initializes the rest of the description. The driver must compute the size without reading the creation payload or dereferencing the null pointers for native creation, native opening or command list scoped output.

For `D3D12DDI_FENCE_TYPE_OPENED_NATIVE`, the returned size must accommodate
both opened-native and monitored fence creation. The runtime may use that
same private allocation for `D3D12DDI_FENCE_TYPE_MONITORED` creation after a
failed native open attempt, without another size query or reallocation.

<a id="pfnd3d12ddi_calcprivatefencesize_0116"></a>

##### Parameters


`hDevice`

Driver device receiving the call.

`pArgs`

[in] Fence creation description.


<a id="fence-creation-lifecycle"></a>

#### Fence creation and destruction

The runtime uses `CreateFence` to initialize driver state for both newly created and opened shared fences. The negotiated device table selects the DDI revision. The application request and OS and device capabilities determine `FenceType`.

```cpp

typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEFENCE_0116 )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HFENCE hFence, D3D12DDI_HRTFENCE hRTFence, _In_ CONST D3D12DDIARG_CREATE_FENCE_0116* pArgs );

typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYFENCE )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HFENCE hFence );
```

The runtime supplies private fence storage aligned to 16 bytes on Win64 and 8 bytes on Win32. The driver initializes it and must not free it.

In the runtime's
monitored fence creation path, `FenceValue.BaseAddress` supplies the available
GPU address, `FenceMonitoredValue.BaseAddress` is zero and `Flags` is
`D3D12DDI_FENCE_FLAG_BOTTOM_OF_PIPE`. A zero value address supplies no GPU
backing location.

Creation receives `D3D12DDI_HRTFENCE`, the runtime fence association used
by the native callbacks. `FenceType` selects the creation payload.

For the callback that creates or opens this runtime-associated native fence,
the UMD supplies the received `hRTFence`. A null callback association instead
denotes a separate UMD-internal object, with the distinct ownership described
in the [native callback contract](#native-fence-callbacks).


| `FenceType` | Creation payload and UMD responsibility |
|---|---|
| `D3D12DDI_FENCE_TYPE_MONITORED` | Consume `MonitoredFenceArgs`, the runtime-supplied monitored backing description. The runtime manages the associated OS synchronization object. |
| `D3D12DDI_FENCE_TYPE_NATIVE` | Use `pNativeFenceArgs` with the native create callback to create the OS object and obtain its handle/mappings. |
| `D3D12DDI_FENCE_TYPE_OPENED_NATIVE` | Use `pNativeFenceOpenArgs` with the [native open callback](#native-fence-callbacks) to open the shared fence. |
| `D3D12DDI_FENCE_TYPE_COMMAND_LIST_SCOPED` | Return the scoped CPU value address through `CLScopedFenceArgs.ppFenceValue`, as defined below. |


`pNativeFenceOpenArgs` supplies the shared open request, and the UMD
calls the native open callback to perform the open and exchange private data.
The [native callback ownership and failure rules](#native-fence-callbacks)
apply. An opened-native failure and monitored retry must also satisfy the
[sizing envelope](#fence-private-sizing).

The driver unwinds failed fence creation. Successfully created fence objects receive destruction, including when later runtime initialization fails. DestroyFence releases driver-owned state without freeing runtime-supplied storage or runtime-owned OS objects.

The runtime calls `DestroyFence` before releasing its ownership of the OS object. Monitored, native and command list scoped fences on these paths have driver objects. The runtime can manage a legacy non-monitored fence without calling the driver to create or destroy a fence object.

<a id="pfnd3d12ddi_createfence_0116"></a>
<a id="pfnd3d12ddi_destroyfence"></a>

##### Parameters


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | Driver device receiving the call. |
| `hFence` | All | Driver fence handle. |
| `hRTFence` | `PFND3D12DDI_CREATEFENCE_0116` | Runtime fence handle. |
| `pArgs` | `PFND3D12DDI_CREATEFENCE_0116` | [in] Fence creation description. |


<a id="scoped-fence-output"></a>

#### Command list scoped fence output

Unlike other fence creation DDI args, the `D3D12DDI_COMMAND_LIST_SCOPED_FENCE` arguments have an output parameter, expecting the driver to provide the CPU address of the CL-scoped fence. The driver-provided address contains the most current CL-Scoped fence value at the start and end of command buffer execution. It is not expected that this address is updated as the fence is signaled during command buffer execution on the GPU.

On success, the driver must write the address of a writable, suitably aligned `UINT64` through `ppFenceValue`. The address must be non-null and remain valid until fence destruction. The runtime writes the initial value after creation and updates it for CPU `Signal` calls. The driver chooses how to allocate the storage and retains ownership of driver-managed backing.

<a id="native-fence-callbacks"></a>

#### Native fence creation and opening callbacks

The native fence callbacks create or open OS synchronization objects and exchange private data with the KMD.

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

`hRTDevice` identifies the runtime device. `hRTFence` associates the operation with a runtime fence or is null for a driver-internal fence. `pArgs` supplies a native creation request or a shared NT handle open request. On success it receives the OS synchronization object handle, fence mappings and updated private driver data. The callback returns an `HRESULT` for that operation.

<a id="ownership"></a>

##### Ownership

With a non-null `hRTFence`, the runtime adopts the created or opened OS
synchronization object and owns its release. The UMD owns its driver-side
state and auxiliary allocations, not independent destruction of that
runtime-associated OS object.

With a null `hRTFence`, the UMD creates or opens a native fence for internal use. The UMD must release the returned OS synchronization object through the appropriate destruction path.

<a id="native-fence-creation-failure"></a>

##### Failure after callback success

A successful runtime callback does not commit CreateFence to success. If CreateFence fails, the driver unwinds its state without relying on DestroyFence.

The runtime releases adopted OS objects when creation is abandoned and before retrying another representation. A retry must meet the [private sizing requirements](#fence-private-sizing).

<a id="pfnd3d12ddi_createnativefence_cb_0112"></a>
<a id="pfnd3d12ddi_opennativefence_cb_0116"></a>

##### Parameters


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hRTDevice` | All | Runtime device callback context. |
| `hRTFence` | All | Runtime fence handle. |
| `pArgs` | `PFND3D12DDI_CREATENATIVEFENCE_CB_0112` | [in, out] Native fence creation inputs and returned OS fence information. |
| `pArgs` | `PFND3D12DDI_OPENNATIVEFENCE_CB_0116` | [in, out] Shared fence NT handle, private data and returned OS fence information. |


<a id="native-shared-callback"></a>

#### Native fence callback selection

The common `D3DDDI_DEVICECALLBACKS` table does not supply `PFND3DDDI_CREATENATIVEFENCECB`. For both runtime-associated and driver-internal fences, use the [D3D12 native fence callbacks](#native-fence-callbacks), which take a runtime fence association. The generic signature below is distinct.

##### PFND3DDDI_CREATENATIVEFENCECB

```cpp
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_CREATENATIVEFENCECB)(
    _In_ HANDLE hDevice, _Inout_ D3DKMT_CREATENATIVEFENCE* pArgs);
```

###### Parameters

`hDevice`

[in] Runtime device callback context.

`pArgs`

[in, out] Native fence creation inputs and returned OS fence information.

<a id="queue-signal-wait"></a>

### Queue Signal and Wait DDIs

The runtime passes the driver queue handle and `D3D12DDIARG_FENCE_OPERATION` for [queue `Signal`](#queue-signal) and [queue `Wait`](#queue-waits). `Fence` and `Value` specify the operation. The driver writes `PhysicalAdapterMask` on the non-native broadcast path described below. [Synchronization-only queues](#synchronization-only-queues) have no driver queue object.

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

For a native fence, the UMD must queue the operation or arrange its submission before returning, without relying on a later application call. Depending on the submission mode, it uses the runtime or OS interface or submits a GPU operation. The runtime ignores `PhysicalAdapterMask` and does not append a second kernel signal or wait.

For a non-native fence, the runtime can submit the operation directly. With implicit multi-GPU handling, the runtime can instead call the DDI to obtain a broadcast mask and then submit the operation to the selected kernel contexts or hardware queues.

On the broadcast path, `PhysicalAdapterMask` selects physical adapters rather than application nodes. The driver must select at least one eligible context or hardware queue. A zero mask or a mask that selects no eligible target is invalid.

<a id="pfnd3d12ddi_signal_fence"></a>
<a id="pfnd3d12ddi_wait_for_fence"></a>

#### Parameters


`hCommandQueue`

Driver command queue for the operation.

`pArgs`

Fence handle and value for the queue operation.


<a id="queue-fence-failures"></a>

#### Queue fence failures

If the UMD cannot arrange a native fence signal or wait, it must report device failure through [`PFND3D12DDI_SETERROR_CB`](devices-and-capabilities.md#pfnd3d12ddi_seterror_cb), including when it runs out of memory. The failure is not a recoverable operation result or a recording error deferred to `Close`.

Reporting device failure synchronously need not cause the application’s `Signal` or `Wait` call to fail. The application observes removal through [`GetDeviceRemovedReason`](diagnostics.md#id3d12device-getdeviceremovedreason) and [completion notifications](#completion-lifetime).

The runtime's own validation and non-native transport work can return
their normal `HRESULT` failures, including recoverable allocation failures.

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

The creation callbacks take `Info` describing the synchronization object
type and attributes and return its OS `hSyncObject`. The `2` form carries
the extended object information, including monitored fence mappings where
applicable. The UMD manages its internal object's lifetime and releases
its OS handle through DestroySynchronizationObject.

The UMD must not independently destroy an OS object adopted by a runtime fence, even when
it knows the OS handle. See the
[native fence association and cleanup contract](execution.md#native-fence-callbacks).

<a id="pfnd3dddi_createsynchronizationobjectcb"></a>
<a id="pfnd3dddi_createsynchronizationobject2cb"></a>
<a id="pfnd3dddi_destroysynchronizationobjectcb"></a>

##### Parameters


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3DDDI_CREATESYNCHRONIZATIONOBJECTCB`, `PFND3DDDI_CREATESYNCHRONIZATIONOBJECT2CB` | [in, out] Creation inputs and returned OS synchronization object handle. |
| `pArgs` | `PFND3DDDI_DESTROYSYNCHRONIZATIONOBJECTCB` | [in] OS synchronization object to destroy. |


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


<a id="hardware-queue-sync"></a>

#### Hardware queue synchronization

```cpp
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SUBMITWAITFORSYNCOBJECTSTOHWQUEUECB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SUBMITWAITFORSYNCOBJECTSTOHWQUEUE* pArgs);
typedef _Check_return_ HRESULT (APIENTRY CALLBACK *PFND3DDDI_SUBMITSIGNALSYNCOBJECTSTOHWQUEUECB)(
    _In_ HANDLE hDevice, _In_ CONST D3DDDICB_SUBMITSIGNALSYNCOBJECTSTOHWQUEUE* pArgs);
```

The UMD supplies one hardware queue handle and counted OS object and fence value arrays for a wait. For a signal it supplies a counted array of broadcast hardware queue handles, OS object and value arrays, and signal flags. The runtime translates the handles and inserts the kernel operations. Returning from the callback neither releases the handles nor guarantees GPU completion. See [queue fence routing](#queue-signal-wait).

<a id="pfnd3dddi_submitwaitforsyncobjectstohwqueuecb"></a>
<a id="pfnd3dddi_submitsignalsyncobjectstohwqueuecb"></a>

##### Parameters


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3DDDI_SUBMITWAITFORSYNCOBJECTSTOHWQUEUECB` | [in] Hardware queue, OS objects and fence values for the wait. |
| `pArgs` | `PFND3DDDI_SUBMITSIGNALSYNCOBJECTSTOHWQUEUECB` | [in] Hardware queues, OS objects and fence values for signaling. |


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

These three signatures belong to `D3D12DDI_DOWNLEVEL_SUPPORT_CALLBACKS_0054`,
not the ordinary core callback table or the common `D3DDDI_DEVICECALLBACKS`
slots. When that downlevel table is supplied, use its runtime device handle
and `D3D12DDICB_*` payloads rather than substituting the similarly named
common callback types.

Creation supplies `Info` and returns the OS `hSyncObject`. Wait supplies
`hContext`, an object array/count and `FenceValue` for a context stream wait.
Signal supplies context/object arrays, broadcast contexts and flags selecting
a fence value or CPU event. The callbacks return an `HRESULT` for the
requested operation.

<a id="pfnd3d12ddi_createsynchronizationobject2cb"></a>
<a id="pfnd3d12ddi_waitforsynchronizationobject2cb"></a>
<a id="pfnd3d12ddi_signalsynchronizationobject2cb"></a>

##### Parameters


| Parameter | Applies to | Description |
| --- | --- | --- |
| `hDevice` | All | [in] Runtime device callback context. |
| `pArgs` | `PFND3D12DDI_CREATESYNCHRONIZATIONOBJECT2CB` | [in, out] Creation inputs and returned OS synchronization object handle. |
| `pArgs` | `PFND3D12DDI_WAITFORSYNCHRONIZATIONOBJECT2CB` | [in] Context, OS synchronization objects and fence threshold. |
| `pArgs` | `PFND3D12DDI_SIGNALSYNCHRONIZATIONOBJECT2CB` | [in] Signal request with broadcast contexts and flag-selected fence or event data. |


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

For [`SetBackgroundProcessingMode`](#id3d12device6-setbackgroundprocessingmode), `hRTDevice` is a driver device handle despite its name. API `DISABLE_PROFILING_BY_SYSTEM` maps to DDI `DISABLE_ALL_PROFILING` (3). The driver must write `pbFurtherMeasurementsDesired`. The runtime supplies temporary storage when the application omits that output.

The driver must use background processing work only for optimization. Functional correctness must not depend on this work. The driver must tolerate mode changes at any time, including while GPU work is in flight. It need not base optimization decisions on unfinished GPU work.

The UMD calls `QueueProcessingWorkCb` with the runtime device handle, work callback, optional cancellation callback and context. The runtime serializes concurrent submissions and selects the worker threads. A successful enqueue makes the context available to the selected callback. The runtime takes tasks from the queue in the order it received them. Tasks running in parallel can finish out of submission order.

If background tasks have been disabled by the application, the runtime will invoke the cancel callback (if provided) on the calling thread before returning back to the driver. The driver must manage the lifetime of the context and referenced objects, including the case where a PSO is destroyed while its optimization is pending. Enqueuing work does not retain application objects. Mode changes and commit events do not synchronize GPU execution.

During device destruction the runtime cleans up the worker threads. It may execute or cancel queued work. If a queued work item is canceled (i.e. pfnCallback is skipped), its pfnCancel method will be called instead if one was supplied.  Execution and cancellation are mutually exclusive for each successfully queued work item.

The runtime must let the driver finish work already in progress. It must not terminate the worker thread with `TerminateThread` and must wait for all in-flight work to finish before calling `pfnDestroyDevice`.

#### PFND3D12DDI_UMD_CALLBACK_METHOD

##### Parameters

`pContext`

Context supplied to the callback.

#### PFND3D12DDI_SET_BACKGROUND_PROCESSING_MODE_0063

##### Parameters

`hRTDevice`

Driver device receiving the call.

`Mode`

Background processing mode.

`MeasurementsAction`

Action to take on previously collected optimization measurements.

`pbFurtherMeasurementsDesired`

[out] Receives whether the driver requests further optimization measurements.

#### PFND3D12DDI_QUEUEPROCESSINGWORK_CB_0062

##### Parameters

`hRTDevice`

Runtime device callback context.

`pfnCallback`

[in] Driver method that performs the queued processing work.

`pfnCancel`

[in, optional] Driver method called if queued work is canceled.

`pContext`

[in, optional] Driver context passed to the work or cancellation method.

