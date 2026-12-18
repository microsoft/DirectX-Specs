<a id="video-motion-estimation"></a>

# Video: motion estimation reference

<ins><!-- d3d12-review-inline:begin:video-motion:R-purpose:0 -->This feature exposes a motion search operation to produce motion vectors for the purpose of extrapolating future frames.<!-- d3d12-review-inline:end:video-motion:R-purpose:0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:0:modified:revision -->A motion estimator maintains operation context. [`EstimateMotion`](#motion-estimate) writes hardware-dependent motion vectors to a motion vector heap. [`ResolveMotionVectorHeap`](#motion-resolve) converts them to an application texture.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:0:modified:revision --></ins>

<a id="motion-model"></a>

## Motion search and execution

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:1:modified:revision -->The operation performs a luma-only motion search between the current input
frame and a reference (past) frame. Microsoft does not specify the details
of the search algorithm. Search block sizes are 8×8 or 16×16 pixels, as
reported for the node and input format. Vector precision is
quarter-pixel. The block size is not a search window radius.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:1:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:2:modified:revision -->Motion estimation uses a list and allocator of
`D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE`, submitted to a `VIDEO_ENCODE` queue.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:2:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:3:modified:revision -->Operations against the same motion estimator may be recorded to command lists in a different order than execution. No two API queue instances may be executing command lists containing the same motion estimator at the same time and expect valid results. The application is responsible for synchronizing access across multiple queue instances.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:3:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion:N-search:3:authored:migration-54e43a80756075ad-0 -->Both motion objects derive from `ID3D12Pageable`.
The estimator, output and hint heaps, and input, reference and resolved output
[resources](video.md#video-resource-contract) must [remain alive](execution.md#lifetime)
for their recorded uses that will execute and until [those GPU uses finish](execution.md#completion-lifetime).
CPU descriptions and argument structures are [recording inputs](execution.md#command-storage).<!-- d3d12-review-inline:end:video-motion:N-search:3:authored:migration-54e43a80756075ad-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion:N-search:4:authored:migration-eaccf3a92d4d05c5-0 -->Input and reference pictures are read in motion estimation. The legacy states
are `D3D12_RESOURCE_STATE_VIDEO_ENCODE_READ` for those pictures and
`D3D12_RESOURCE_STATE_VIDEO_ENCODE_WRITE` for the resolve destination texture.
The opaque heap is not an `ID3D12Resource` to which an application applies
resource barriers. See [Enhanced encode barriers](synchronization.md#encode-enhanced-barrier), [Legacy encode barriers](synchronization.md#encode-resource-barrier), [access](synchronization.md#barrier-access), [synchronization scopes](synchronization.md#barrier-sync), and [barrier model interoperation](synchronization.md#model-interoperation).
The application supplies any resource transitions and cross-queue fence waits
required by `EstimateMotion` and `ResolveMotionVectorHeap`. Neither call
inserts them.<!-- d3d12-review-inline:end:video-motion:N-search:4:authored:migration-eaccf3a92d4d05c5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:4:modified:revision -->Both `EstimateMotion` and `ResolveMotionVectorHeap` are predicated.
See [Encode predication](counters-queries-and-predication.md#videoencode-setpredication) and [predication operation matrix](counters-queries-and-predication.md#predication-operation-matrix).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:4:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:5:modified:revision -->Video encode command lists support timestamp queries, not motion estimation statistics or completion queries. Use [`EndQuery`](counters-queries-and-predication.md#videoencode-endquery) for timestamps. See [`ResolveQueryData`](counters-queries-and-predication.md#videoencode-resolvequerydata).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:5:modified:revision --></ins>

<a id="motion-capabilities"></a>

## Capability queries

<ins><!-- d3d12-review-inline:begin:video-motion:N-query:0:authored:migration-81a7f0aae8ba9426-0 -->Each motion [`CheckFeatureSupport`](video-decode.md#video-check-feature-support) query
uses a fixed payload and `FeatureSupportDataSize` equal to `sizeof` that payload.<!-- d3d12-review-inline:end:video-motion:N-query:0:authored:migration-81a7f0aae8ba9426-0 --></ins>

<!-- d3d12-review-alert:begin:video-motion-estimation:destination-20261218:6:modified:revision -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | `D3D12_FEATURE_VIDEO` case | Value | Payload |
> |---|---|---|
> | `FEATURE_AREA_SUPPORT` | 19 | [`D3D12_FEATURE_DATA_VIDEO_FEATURE_AREA_SUPPORT`](#d3d12-feature-data-video-feature-area-support) |
> | `MOTION_ESTIMATOR` | 20 | [`D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR`](#d3d12-feature-data-video-motion-estimator) |
> | `MOTION_ESTIMATOR_SIZE` | 21 | [`D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_SIZE`](#d3d12-feature-data-video-motion-estimator-size) |
> | `MOTION_ESTIMATOR_PROTECTED_RESOURCES` | 30 | [`D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES`](#d3d12-feature-data-video-motion-estimator-protected-resources) |

<!-- d3d12-review-alert:end:video-motion-estimation:destination-20261218:6:modified:revision -->

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:7:modified:revision -->The case names in this table have prefix `D3D12_FEATURE_VIDEO_`.
`NodeIndex` is a zero-based index, not the creation `NodeMask`.
Feature area encode support makes the queue/list family available. It is
not itself support for every motion estimation format or block size.
`MOTION_ESTIMATOR` establishes the supported tuple: at least one block size
bit and precision bit must be set, and the size range must contain the inputs. A successful query alone is not support.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:7:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:8:modified:revision -->The size query reports residency allocations for both the context and opaque
output heap using the supplied creation parameters.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:8:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:9:modified:revision -->An out-of-range node index causes `CheckFeatureSupport` to return `E_INVALIDARG`. For `MOTION_ESTIMATOR`, an unavailable encode path or unsupported input format yields a negative support result. Invalid driver capability flags, inconsistent support results or malformed size ranges can cause `DXGI_ERROR_DRIVER_INTERNAL_ERROR`. For `MOTION_ESTIMATOR_SIZE`, the runtime rejects a size report with both motion vector heap pool sizes set to zero.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:9:modified:revision --></ins>

<a id="motion-objects"></a>

## Object creation and reflection

<ins><!-- d3d12-review-inline:begin:video-motion:N-object:0:authored:migration-09a59cfacd8ae1aa-0 -->Both creation descriptions are input-only. Their `NodeMask` selects one
physical node: zero for single-GPU operation, or one bit for the selected
node in multi-node operation. Input format, block size, precision and size
range must be supported for that node. The selected size range may be a
subset of supported sizes to reduce allocation requirements. It must
accommodate each actual input and reference.<!-- d3d12-review-inline:end:video-motion:N-object:0:authored:migration-09a59cfacd8ae1aa-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion:N-object:1:authored:migration-c0b4a4d0009c62d6-0 -->Each creation method
copies its CPU description during the call. The caller need not retain the
description's storage after the call returns.<!-- d3d12-review-inline:end:video-motion:N-object:1:authored:migration-c0b4a4d0009c62d6-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion:N-object:2:authored:migration-127d10e91c026ec5-0 -->Each `GetDesc` returns a value copy of the immutable creation description.
Changing that returned copy does not reconfigure the object. Different
creation parameters require a new object.<!-- d3d12-review-inline:end:video-motion:N-object:2:authored:migration-127d10e91c026ec5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:10:modified:revision -->`pProtectedResourceSession` may be null for unprotected operation.
For [protected input](video.md#protected-video-support), the estimator and vector heap must be created with a
protected resource session and the output must be protected.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:10:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:creation-results -->The runtime checks the node, size range, block size, precision and protected session support at creation. The creation methods return an `HRESULT` for validation or creation failures. The runtime also accepts a null result pointer for a description check and returns `S_FALSE` on success without creating an object. The published declarations mark the output pointers as required.<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:creation-results --></ins>

<a id="motion-create-estimator"></a>

### ID3D12VideoDevice1::CreateVideoMotionEstimator

#### Declaration

```cpp
HRESULT CreateVideoMotionEstimator(
  const D3D12_VIDEO_MOTION_ESTIMATOR_DESC *pDesc,
  ID3D12ProtectedResourceSession          *pProtectedResourceSession,
  REFIID                                  riid,
  void                                    **ppVideoMotionEstimator
);
```

#### Behavior

Creates an [ID3D12VideoMotionEstimator](#motion-objects), which maintains context for video motion estimation operations.

#### Parameters

`pDesc`

<ins><!-- d3d12-review-inline:begin:video-motion:A1-parameters:1 -->A [D3D12_VIDEO_MOTION_ESTIMATOR_DESC](#d3d12-video-motion-estimator-desc) describing the parameters used for motion estimation.<!-- d3d12-review-inline:end:video-motion:A1-parameters:1 --></ins>

`pProtectedResourceSession`

A [ID3D12ProtectedResourceSession](resources.md#protected-resource-sessions) for managing access to protected resources.

`riid`

The globally unique identifier (GUID) for the `ID3D12VideoMotionEstimator` interface.

`ppVideoMotionEstimator`

A pointer to a memory block that receives a pointer to the `ID3D12VideoMotionEstimator` interface.

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:11:modified:revision -->See [creation validation and results](#motion-objects).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:11:modified:revision --></ins>

<a id="motion-create-heap"></a>

### ID3D12VideoDevice1::CreateVideoMotionVectorHeap

#### Declaration

```cpp
HRESULT CreateVideoMotionVectorHeap(
  const D3D12_VIDEO_MOTION_VECTOR_HEAP_DESC *pDesc,
  ID3D12ProtectedResourceSession            *pProtectedResourceSession,
  REFIID                                    riid,
  void                                      **ppVideoMotionVectorHeap
);
```

#### Behavior

Allocates a heap that contains motion vectors for video motion estimation.

#### Parameters

`pDesc`

<ins><!-- d3d12-review-inline:begin:video-motion:A2-parameters:1 -->A pointer to a [D3D12_VIDEO_MOTION_VECTOR_HEAP_DESC](#d3d12-video-motion-vector-heap-desc) describing the format of the heap.<!-- d3d12-review-inline:end:video-motion:A2-parameters:1 --></ins>

`pProtectedResourceSession`

A [ID3D12ProtectedResourceSession](resources.md#protected-resource-sessions) for managing access to protected resources.

`riid`

The globally unique identifier (GUID) for the `ID3D12VideoMotionVectorHeap` interface.

`ppVideoMotionVectorHeap`

A pointer to a memory block that receives a pointer to the `ID3D12VideoMotionVectorHeap` interface.

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:12:modified:revision -->See [creation validation and results](#motion-objects).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:12:modified:revision --></ins>

<a id="motion-estimator-get-desc"></a>

### ID3D12VideoMotionEstimator::GetDesc

#### Declaration

```cpp
D3D12_VIDEO_MOTION_ESTIMATOR_DESC GetDesc();
```

#### Behavior

Gets the [D3D12_VIDEO_MOTION_ESTIMATOR_DESC](#d3d12-video-motion-estimator-desc) structure that was passed into [ID3D12VideoDevice1::CreateVideoMotionEstimator](#motion-create-estimator) when the [ID3D12VideoMotionEstimator](#motion-objects) was created.

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:13:modified:revision -->The method returns a value copy of the [creation description](#motion-objects).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:13:modified:revision --></ins>

<a id="motion-estimator-get-session"></a>

### ID3D12VideoMotionEstimator::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
  REFIID riid,
  void   **ppProtectedSession
);
```

#### Behavior

Gets the [ID3D12ProtectedResourceSession](resources.md#protected-resource-sessions) that was passed into [ID3D12VideoDevice1::CreateVideoMotionEstimator](#motion-create-estimator) when the [ID3D12VideoMotionEstimator](#motion-objects) was created.

#### Parameters

`riid`

The globally unique identifier (GUID) for the `ID3D12ProtectedResourceSession` interface.

`ppProtectedSession`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:15:modified:revision -->[out, optional] If the caller supplies `ppProtectedSession` and the method retrieves the session, the method writes an owned reference to the interface identified by `riid` through this pointer.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:15:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:17:modified:revision -->See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:17:modified:revision --></ins>

<a id="motion-heap-get-desc"></a>

### ID3D12VideoMotionVectorHeap::GetDesc

#### Declaration

```cpp
D3D12_VIDEO_MOTION_VECTOR_HEAP_DESC GetDesc();
```

#### Behavior

Gets the [D3D12_VIDEO_MOTION_VECTOR_HEAP_DESC](#d3d12-video-motion-vector-heap-desc) structure that was passed into <ins><!-- d3d12-review-inline:begin:video-motion:A5-behavior:0:occurrence:f51f5778c5a6-1 -->[ID3D12VideoDevice1::CreateVideoMotionVectorHeap](#motion-create-heap)<!-- d3d12-review-inline:end:video-motion:A5-behavior:0:occurrence:f51f5778c5a6-1 --></ins> when the <ins><!-- d3d12-review-inline:begin:video-motion:A5-behavior:0:occurrence:e296dc6e81f3-2 -->[ID3D12VideoMotionVectorHeap](#motion-objects)<!-- d3d12-review-inline:end:video-motion:A5-behavior:0:occurrence:e296dc6e81f3-2 --></ins> was created.

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:14:modified:revision -->The method returns a value copy of the [creation description](#motion-objects).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:14:modified:revision --></ins>

<a id="motion-heap-get-session"></a>

### ID3D12VideoMotionVectorHeap::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
  REFIID riid,
  void   **ppProtectedSession
);
```

#### Behavior

Gets the [ID3D12ProtectedResourceSession](resources.md#protected-resource-sessions) that was passed into <ins><!-- d3d12-review-inline:begin:video-motion:A6-behavior:0:occurrence:bd0146456050-1 -->[ID3D12VideoDevice1::CreateVideoMotionVectorHeap](#motion-create-heap)<!-- d3d12-review-inline:end:video-motion:A6-behavior:0:occurrence:bd0146456050-1 --></ins> when the <ins><!-- d3d12-review-inline:begin:video-motion:A6-behavior:0:occurrence:12e6d21afcac-2 -->[ID3D12VideoMotionVectorHeap](#motion-objects)<!-- d3d12-review-inline:end:video-motion:A6-behavior:0:occurrence:12e6d21afcac-2 --></ins> was created.

#### Parameters

`riid`

The globally unique identifier (GUID) for the `ID3D12ProtectedResourceSession` interface.

`ppProtectedSession`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:16:modified:revision -->[out, optional] If the caller supplies `ppProtectedSession` and the method retrieves the session, the method writes an owned reference to the interface identified by `riid` through this pointer.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:16:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:18:modified:revision -->See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:18:modified:revision --></ins>

<a id="motion-recording"></a>

## Encode list lifecycle and motion recording

<ins><!-- d3d12-review-inline:begin:video-motion:N-recording:0:authored:migration-ddb90077b69dadb0-0 -->`ClearState` resets video recording state without beginning a new recording.
`Reset` starts recording with the supplied encode allocator after a successful
close. Submission and allocator
reuse follow [recording and storage](execution.md#command-storage) and
[completion](execution.md#completion-lifetime).<!-- d3d12-review-inline:end:video-motion:N-recording:0:authored:migration-ddb90077b69dadb0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:19:modified:revision -->`Reset` and `ClearState` disable predication (null predicate, zero offset, `EQUAL_ZERO`) and clear the
protected session binding on a protection-capable node. They do not clear
motion vector heap contents or recreate a motion estimator.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:19:modified:revision --></ins>

<a id="encode-clear-state"></a>

### ID3D12VideoEncodeCommandList::ClearState

#### Declaration

```cpp
void ClearState();
```

#### Behavior

Resets the state of a <ins><!-- d3d12-review-inline:begin:video-motion:A7-behavior:0:modified:source-30b405a035a90708-0-0 -->video encode<!-- d3d12-review-inline:end:video-motion:A7-behavior:0:modified:source-30b405a035a90708-0-0 --></ins> command list back to the state it was in when the command list was created.

#### Return values

None

<a id="encode-close"></a>

### ID3D12VideoEncodeCommandList::Close

#### Declaration

```cpp
HRESULT Close();
```

#### Behavior

Indicates that recording to the command list has finished.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:close-error -->If recording failed, `Close` returns the recorded error without calling the driver’s Close DDI.<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:close-error --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:20:modified:revision -->The method returns `S_OK` on success. Failure codes include:<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:20:modified:revision --></ins>

- `E_FAIL` if the command list has already been closed, or an invalid API was called during command list recording.
- `E_OUTOFMEMORY` if the operating system ran out of memory during recording.
- `E_INVALIDARG` if an invalid argument was passed to the command list API during recording.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:23:authored:revision -->`Close` and subsequent attempts to reset a list closed with a recording error return the [first recorded error](execution.md#lifecycle-driver-errors), including `DXGI_ERROR_DEVICE_REMOVED` for driver errors that cause device removal.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:23:authored:revision --></ins>

See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="encode-reset"></a>

### ID3D12VideoEncodeCommandList::Reset

#### Declaration

```cpp
HRESULT Reset(
  ID3D12CommandAllocator *pAllocator
);
```

#### Behavior

Resets a command list back to its initial state as if a new command list was just created.

#### Parameters

`pAllocator`

A pointer to the [ID3D12CommandAllocator](execution.md#command-storage) object that the device creates command lists from.

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:21:modified:revision -->The method returns `S_OK` on success. Failure codes include:<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:21:modified:revision --></ins>

- `E_FAIL` if the command list was not in the "closed" state when the `Reset` call <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:22:modified:revision -->was made<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:22:modified:revision --></ins>.
- `E_OUTOFMEMORY` if the operating system ran out of memory.
- `E_INVALIDARG` if the allocator is currently being used with another command list in the "recording" state or if the specified allocator was created with the wrong type.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:24:modified:revision -->If `Close` reported a recording error, `Reset` returns that error. `Reset` can return `S_OK` even if the driver reports an error while initializing the new recording. The runtime stores the error for [`Close`](#encode-close) to report. See [command list errors](execution.md#lifecycle-driver-errors).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:24:modified:revision --></ins>

See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Recording storage

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:25:modified:revision -->The allocator must have type `D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE`.
The list can be reset while an earlier execution is in flight, but the
allocator's memory cannot be reclaimed until its GPU uses finish.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:25:modified:revision --></ins>

<a id="motion-estimate"></a>

### ID3D12VideoEncodeCommandList::EstimateMotion

#### Declaration

```cpp
void EstimateMotion(
  ID3D12VideoMotionEstimator                *pMotionEstimator,
  const D3D12_VIDEO_MOTION_ESTIMATOR_OUTPUT *pOutputArguments,
  const D3D12_VIDEO_MOTION_ESTIMATOR_INPUT  *pInputArguments
);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:estimate -->`EstimateMotion` records a motion search over the entire current frame using the reference frame. The GPU writes the motion vectors to `pOutputArguments->pMotionVectorHeap`. The application can supply a previous heap as a source of search hints.<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:estimate --></ins>

#### Parameters

`pMotionEstimator`

An [ID3D12VideoMotionEstimator](#motion-objects) representing the video motion estimator context object.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:estimator -->The estimator and output heap must agree on input format, block size and precision. Their node selections must be compatible with the command list. The runtime diagnoses incompatible nodes without recording an error for the node mismatch alone.<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:estimator --></ins>

`pOutputArguments`

A [D3D12_VIDEO_MOTION_ESTIMATOR_OUTPUT](#d3d12-video-motion-estimator-output) structure representing the video motion estimation output arguments.

`pInputArguments`

A [D3D12_VIDEO_MOTION_ESTIMATOR_INPUT](#d3d12-video-motion-estimator-input) structure representing the video motion estimation input arguments.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:26:modified:revision -->The current and reference pictures must be non-reserved 2D textures with one mip level and the input format specified by the estimator and output heap. The subresource indices must select plane 0 of the chosen array slices. The pictures must have the same dimensions and fit the creation ranges of the estimator and output heap.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:26:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:27:authored:revision -->The runtime checks the input format, picture dimensions, output heap size range, subresources and video heap properties. It checks protected session compatibility for the estimator, output heap, both pictures and any hint heap.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:27:authored:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:estimate-errors -->None. Invalid arguments can cause a recording error reported by [Close](#encode-close).<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:estimate-errors --></ins>

<a id="motion-resolve"></a>

### ID3D12VideoEncodeCommandList::ResolveMotionVectorHeap

#### Declaration

```cpp
void ResolveMotionVectorHeap(
  const D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT *pOutputArguments,
  const D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT  *pInputArguments
);
```

#### Behavior

Translates the motion vector output of the [EstimateMotion](#motion-estimate) method from hardware-dependent formats into a consistent format defined by the video motion estimation APIs.

#### Parameters

`pOutputArguments`

A [D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT](#d3d12-resolve-video-motion-vector-heap-output) structure <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:28:modified:revision -->identifying the destination texture and origin<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:28:modified:revision --></ins>.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:resolve-output -->The destination must be a non-reserved 2D texture with one mip level. The runtime checks the destination subresource and protected session compatibility of the heap and texture.<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:resolve-output --></ins>

`pInputArguments`

A [D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT](#d3d12-resolve-video-motion-vector-heap-input) structure <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:29:modified:revision -->identifying the source heap and picture dimensions<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:29:modified:revision --></ins>.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:resolve-input -->The heap must contain the motion search result for the specified picture dimensions. The runtime checks `PixelWidth` and `PixelHeight` against the heap’s size range.<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:resolve-input --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:resolve-errors -->None. [Close](#encode-close) reports recording errors. The runtime diagnoses a nonzero Z coordinate, an out-of-bounds destination region or an incompatible heap node without recording an error for those conditions alone.<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:resolve-errors --></ins>

<a id="motion-types"></a>

## API types and layout

<a id="d3d12-video-motion-estimator-search-block-size"></a>

### D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE

```cpp
typedef enum D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE
{
    D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_8X8       = 0,
    D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_16X16     = 1,
} D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE;
```

| Constant | Meaning |
|---|---|
| `D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_8X8` | The search block size is 8x8 pixels. |
| `D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_16X16` | The search block size is 16x16 pixels. |

<a id="d3d12-video-motion-estimator-search-block-size-flags"></a>

### D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAGS

```cpp
typedef enum D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAGS
{
    D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAG_NONE  = 0,
    D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAG_8X8        = (1 << D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_8X8),
    D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAG_16X16      = (1 << D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_16X16),

} D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAGS;
```

| Constant | Meaning |
|---|---|
| `D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAG_NONE` | Search block size is not supported by the encoder. |
| `D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAG_8X8` | The encoder supports a search block size of 8x8 pixels. |
| `D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAG_16X16` | The encoder supports a search block size of 16x16 pixels. |

<a id="d3d12-video-motion-estimator-vector-precision"></a>

### D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION

```cpp
typedef enum D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION
{
    D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_QUARTER_PEL       = 0,
} D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION;
```

| Constant | Meaning |
|---|---|
| `D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_QUARTER_PEL` | The vector precision is quarter-pixel motion. |

<a id="d3d12-video-motion-estimator-vector-precision-flags"></a>

### D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAGS

```cpp
typedef enum D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAGS
{
    D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAG_NONE           = 0,
    D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAG_QUARTER_PEL    = (1 << D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_QUARTER_PEL),

} D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAGS;
```

| Constant | Meaning |
|---|---|
| `D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAG_NONE` | Vector precision is not supported by the encoder. |
| `D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAG_QUARTER_PEL` | The vector precision is quarter-pixel motion. |

<a id="d3d12-feature-data-video-feature-area-support"></a>

### D3D12_FEATURE_DATA_VIDEO_FEATURE_AREA_SUPPORT

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_FEATURE_AREA_SUPPORT-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_FEATURE_AREA_SUPPORT` with [`ID3D12VideoDevice::CheckFeatureSupport`](video-decode.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-motion-estimation:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_FEATURE_AREA_SUPPORT-selector:0:authored:reference-normalization --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion:weekend-shared-area-api-route:0 -->See [command family availability payload](video.md#video-feature-area-support-api).<!-- d3d12-review-inline:end:video-motion:weekend-shared-area-api-route:0 --></ins>

<a id="d3d12-feature-data-video-motion-estimator"></a>

### D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_MOTION_ESTIMATOR` with [`ID3D12VideoDevice::CheckFeatureSupport`](video-decode.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-motion-estimation:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR-selector:0:authored:reference-normalization --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR
{
    UINT NodeIndex;                                                                 // input
    DXGI_FORMAT InputFormat;                                                        // input
    D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAGS BlockSizeFlags;            // output
    D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAGS PrecisionFlags;             // output
    D3D12_VIDEO_SIZE_RANGE SizeRange;                                               // output
} D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR;
```

#### Members

`NodeIndex`

[in] In multi-adapter operation, identifies the physical adapter of the device this operation applies to.

`InputFormat`

[in] <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:30:modified:revision -->A value from the [DXGI_FORMAT](formats.md#dxgi-format) enumeration<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:30:modified:revision --></ins> specifying the format of the input resources. <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:32:modified:revision -->Only `DXGI_FORMAT_NV12` is allowed for the input and reference frames of the motion search.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:32:modified:revision --></ins>

`BlockSizeFlags`

[out] A bitwise OR combination of values from the [D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAGS](#d3d12-video-motion-estimator-search-block-size-flags) enumeration specifying the encoder's supported search block sizes for motion estimation. <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:33:modified:revision -->The driver sets this field to `NONE` if the format is unsupported.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:33:modified:revision --></ins>

`PrecisionFlags`

[out] A bitwise OR combination of values from the [D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAGS](#d3d12-video-motion-estimator-vector-precision-flags) enumeration specifying the encoder's supported vector precision for motion estimation. <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:34:modified:revision -->The driver sets this field to `NONE` if the format is unsupported.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:34:modified:revision --></ins>

`SizeRange`

[out] A [D3D12_VIDEO_SIZE_RANGE](video-decode.md#d3d12-video-size-range) structure representing the minimum and maximum input size supported by the driver. The driver sets the fields of this structure to zero if motion estimation is unsupported.

<a id="d3d12-feature-data-video-motion-estimator-size"></a>

### D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_SIZE

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_SIZE-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_MOTION_ESTIMATOR_SIZE` with [`ID3D12VideoDevice::CheckFeatureSupport`](video-decode.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-motion-estimation:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_SIZE-selector:0:authored:reference-normalization --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_SIZE
{
    UINT NodeIndex;                                                     // input
    DXGI_FORMAT InputFormat;                                            // input
    D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE BlockSize;           // input
    D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION Precision;            // input
    D3D12_VIDEO_SIZE_RANGE SizeRange;                                   // input
    BOOL Protected;                                                     // input
    UINT64 MotionVectorHeapMemoryPoolL0Size;                            // output
    UINT64 MotionVectorHeapMemoryPoolL1Size;                            // output
    UINT64 MotionEstimatorMemoryPoolL0Size;                             // output
    UINT64 MotionEstimatorMemoryPoolL1Size;                             // output
} D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_SIZE;
```

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:39:modified:revision -->L0 is the physical system memory pool. On discrete/NUMA adapters it has greater bandwidth for the CPU and less bandwidth for the GPU. L1 is local video memory and has greater bandwidth for the GPU. On UMA adapters only L0 is available. See [Residency](resources.md#residency).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:39:modified:revision --></ins>

#### Members

`NodeIndex`

[in] In multi-adapter operation, identifies the physical adapter of the device this operation applies to.

`InputFormat`

[in] <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:31:modified:revision -->A value from the [DXGI_FORMAT](formats.md#dxgi-format) enumeration<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:31:modified:revision --></ins> specifying the format of the input and reference resources.

`BlockSize`

[in] A value from the [D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE](#d3d12-video-motion-estimator-search-block-size) specifying the search block size for motion estimation.

`Precision`

[in] A value from the <ins><!-- d3d12-review-inline:begin:video-motion:M-D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_SIZE:7:modified:source-9cbccac0493394a7-0-0 -->[D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION](#d3d12-video-motion-estimator-vector-precision) specifying the vector precision<!-- d3d12-review-inline:end:video-motion:M-D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_SIZE:7:modified:source-9cbccac0493394a7-0-0 --></ins> for motion estimation.

`SizeRange`

[in] A [D3D12_VIDEO_SIZE_RANGE](video-decode.md#d3d12-video-size-range) structure representing the minimum and maximum input and reference frame size, in pixels, used by the motion estimator.

`Protected`

[in] TRUE if the motion estimator operates on protected resource input and produces protected output; otherwise, FALSE.

`MotionVectorHeapMemoryPoolL0Size`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:35:modified:revision -->[out] The allocation size of the motion vector heap in the L0 memory pool.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:35:modified:revision --></ins>

`MotionVectorHeapMemoryPoolL1Size`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:36:modified:revision -->[out] The allocation size of the motion vector heap in the L1 memory pool.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:36:modified:revision --></ins>

`MotionEstimatorMemoryPoolL0Size`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:37:modified:revision -->[out] The allocation size of the motion estimator in the L0 memory pool.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:37:modified:revision --></ins>

`MotionEstimatorMemoryPoolL1Size`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:38:modified:revision -->[out] The allocation size of the motion estimator in the L1 memory pool.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:38:modified:revision --></ins>

<a id="d3d12-video-protected-resource-support-flags"></a>

### D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS

```cpp
typedef enum D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS
{
    D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_NONE                  = 0x0,
    D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_SUPPORTED             = 0x1,

} D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS;
```

<ins><!-- d3d12-review-inline:begin:video-motion:N-protected-flags:0:authored:migration-f65558199441ee4a-0 -->The [protected video capability and access model](video.md#protected-video-support)
defines these flags and their decode, processing and motion contributions.<!-- d3d12-review-inline:end:video-motion:N-protected-flags:0:authored:migration-f65558199441ee4a-0 --></ins>

<a id="d3d12-feature-data-video-motion-estimator-protected-resources"></a>

### D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES-selector:0:authored:reference-normalization -->Query: `D3D12_FEATURE_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES` with [`ID3D12VideoDevice::CheckFeatureSupport`](video-decode.md#video-check-feature-support).<!-- d3d12-review-inline:end:video-motion-estimation:feature-query-layout-D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES-selector:0:authored:reference-normalization --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES
{
    UINT NodeIndex;                                                                 // input
    D3D12_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS SupportFlags;                      // output
} D3D12_FEATURE_DATA_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES;
```

#### Members

`NodeIndex`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:40:authored:revision -->[in] The index of the physical adapter to query.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:40:authored:revision --></ins>

`SupportFlags`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:41:authored:revision -->[out] Reports motion estimator protected resource support. To create a motion estimator or motion vector heap with a non-null `pProtectedResourceSession`, the application must select a node that reports `SUPPORTED`.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:41:authored:revision --></ins>

<a id="d3d12-video-motion-estimator-desc"></a>

### D3D12_VIDEO_MOTION_ESTIMATOR_DESC

```cpp
typedef struct D3D12_VIDEO_MOTION_ESTIMATOR_DESC
{
    UINT NodeMask;
    DXGI_FORMAT InputFormat;
    D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE BlockSize;
    D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION Precision;
    D3D12_VIDEO_SIZE_RANGE SizeRange;

} D3D12_VIDEO_MOTION_ESTIMATOR_DESC;
```

#### Members

`NodeMask`

<ins><!-- d3d12-review-inline:begin:video-motion:M-D3D12_VIDEO_MOTION_ESTIMATOR_DESC:1 -->The node mask specifying the physical adapter on which the motion object will be used. For single GPU operation, set this to zero. If there are multiple GPU nodes, set a bit to identify the node, i.e. the device's physical adapter, on which the motion object will be used. Each bit in the mask corresponds to a single node. Only 1 bit may be set.<!-- d3d12-review-inline:end:video-motion:M-D3D12_VIDEO_MOTION_ESTIMATOR_DESC:1 --></ins>

`InputFormat`

A value from the [DXGI_FORMAT](formats.md#dxgi-format) enumeration specifying the format of the input and reference frames.

`BlockSize`

A value from the [D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE](#d3d12-video-motion-estimator-search-block-size) enumeration specifying the search block size the video motion estimator will use.

`Precision`

A value from the [D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION](#d3d12-video-motion-estimator-vector-precision) enumeration specifying the vector precision the video motion estimator will use.

`SizeRange`

A [D3D12_VIDEO_SIZE_RANGE](video-decode.md#d3d12-video-size-range) structure representing the minimum and maximum input and reference frame size, in pixels, that the motion estimator will accept.

<a id="d3d12-video-motion-vector-heap-desc"></a>

### D3D12_VIDEO_MOTION_VECTOR_HEAP_DESC

```cpp
typedef struct D3D12_VIDEO_MOTION_VECTOR_HEAP_DESC
{
    UINT NodeMask;
    DXGI_FORMAT InputFormat;
    D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE BlockSize;
    D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION Precision;
    D3D12_VIDEO_SIZE_RANGE SizeRange;

} D3D12_VIDEO_MOTION_VECTOR_HEAP_DESC;
```

#### Members

`NodeMask`

<ins><!-- d3d12-review-inline:begin:video-motion:M-D3D12_VIDEO_MOTION_VECTOR_HEAP_DESC:1 -->The node mask specifying the physical adapter on which the motion object will be used. For single GPU operation, set this to zero. If there are multiple GPU nodes, set a bit to identify the node, i.e. the device's physical adapter, on which the motion object will be used. Each bit in the mask corresponds to a single node. Only 1 bit may be set.<!-- d3d12-review-inline:end:video-motion:M-D3D12_VIDEO_MOTION_VECTOR_HEAP_DESC:1 --></ins>

`InputFormat`

A value from the [DXGI_FORMAT](formats.md#dxgi-format) enumeration specifying the format of the input and reference frames.

`BlockSize`

A value from the [D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE](#d3d12-video-motion-estimator-search-block-size) enumeration specifying the search block size the video motion estimator will use.

`Precision`

A value from the [D3D12_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION](#d3d12-video-motion-estimator-vector-precision) enumeration specifying the vector precision the video motion estimator will use.

`SizeRange`

A [D3D12_VIDEO_SIZE_RANGE](video-decode.md#d3d12-video-size-range) structure representing the minimum and maximum input and reference frame size, in pixels, that the motion estimator will accept.

<a id="d3d12-resource-coordinate"></a>

### D3D12_RESOURCE_COORDINATE

```cpp
typedef struct D3D12_RESOURCE_COORDINATE
{
    // Coordinate values below index pixels.
    UINT64 X; // Used for buffer, 1D, 2D, 3D
    UINT Y; // Used for 2D, 3D
    UINT Z; // Used for 3D
    UINT SubresourceIndex; // indexes into mips, arrays, and planes. Used for 1D, 2D, 3D
} D3D12_RESOURCE_COORDINATE;
```

#### Members

`X`

The x-coordinate of the resource.

`Y`

The y-coordinate of the resource.

`Z`

The z-coordinate of the resource.

`SubresourceIndex`

The index of the subresource for the resource.

<a id="d3d12-video-motion-estimator-output"></a>

### D3D12_VIDEO_MOTION_ESTIMATOR_OUTPUT

```cpp
typedef struct D3D12_VIDEO_MOTION_ESTIMATOR_OUTPUT
{
    ID3D12VideoMotionVectorHeap* pMotionVectorHeap;
} D3D12_VIDEO_MOTION_ESTIMATOR_OUTPUT;
```

#### Members

`pMotionVectorHeap`

An [ID3D12VideoMotionVectorHeap](#motion-objects) <ins><!-- d3d12-review-inline:begin:video-motion:M-D3D12_VIDEO_MOTION_ESTIMATOR_OUTPUT:1:modified:migration-49b8bd67f417337a-1 -->containing the hardware-dependent motion estimation output.<!-- d3d12-review-inline:end:video-motion:M-D3D12_VIDEO_MOTION_ESTIMATOR_OUTPUT:1:modified:migration-49b8bd67f417337a-1 --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion:N-heap-resolve-link:0:authored:migration-8c31f310b0903195-0 -->The resolved texture representation is defined by [resolve output](#d3d12-resolve-video-motion-vector-heap-output).<!-- d3d12-review-inline:end:video-motion:N-heap-resolve-link:0:authored:migration-8c31f310b0903195-0 --></ins>

<a id="d3d12-video-motion-estimator-input"></a>

### D3D12_VIDEO_MOTION_ESTIMATOR_INPUT

```cpp
typedef struct D3D12_VIDEO_MOTION_ESTIMATOR_INPUT
{
    ID3D12Resource*                     pInputTexture2D;
    UINT                                InputSubresourceIndex;
    ID3D12Resource*                     pReferenceTexture2D;
    UINT                                ReferenceSubresourceIndex;
    ID3D12VideoMotionVectorHeap*        pHintMotionVectorHeap;
} D3D12_VIDEO_MOTION_ESTIMATOR_INPUT;
```

#### Members

`pInputTexture2D`

An [ID3D12Resource](resources.md#resource-storage) representing the current frame. The motion estimation operation applies to the entire frame.

`InputSubresourceIndex`

The base plane of the MIP and array slice to use for the input.

`pReferenceTexture2D`

An [ID3D12Resource](resources.md#resource-storage) representing the reference frame, or past frame, used for motion estimation.

`ReferenceSubresourceIndex`

The base plane of the MIP and array slice to use for the reference.

`pHintMotionVectorHeap`

An [ID3D12VideoMotionVectorHeap](#motion-objects) representing the buffer containing the hardware-dependent output of the previous motion estimator operation which may be used for hinting the current operation. This parameter may be NULL, indicating that previous motion estimator output should not be considered for the current operation.

<a id="d3d12-resolve-video-motion-vector-heap-output"></a>

### D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT

```cpp
typedef struct D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT
{
    ID3D12Resource*             pMotionVectorTexture2D;
    D3D12_RESOURCE_COORDINATE   MotionVectorCoordinate;
} D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT;
```

#### Members

`pMotionVectorTexture2D`

An [ID3D12Resource](resources.md#resource-storage) representing the output resource for resolved motion vectors. Motion vectors are resolved to [DXGI_FORMAT_R16G16_SINT](formats.md#dxgi-format) 2D textures. The resolved data is a <ins><!-- d3d12-review-inline:begin:video-motion:M-D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT:1:modified:source-995fa70416704599-2-0 -->pair of signed 16-bit integers<!-- d3d12-review-inline:end:video-motion:M-D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT:1:modified:source-995fa70416704599-2-0 --></ins> with quarter PEL units with the X vector component stored in the R component and the Y vector component stored in the G component. Motion vectors are stored in a 2D layout that corresponds to the pixel layout of the original input textures.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:requirements-20261218:0:modified:resolve-format -->The runtime also accepts `DXGI_FORMAT_R16G16_SNORM` during argument checking. The specified output format is `DXGI_FORMAT_R16G16_SINT`.<!-- d3d12-review-inline:end:video-motion-estimation:requirements-20261218:0:modified:resolve-format --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:43:modified:revision -->The signed 16-bit representation can encode integer
components −32768 through 32767, corresponding arithmetically to −8192
through 8191.75 pixels at that scale. This is a representation range, not a
guaranteed search displacement.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:43:modified:revision --></ins>

`MotionVectorCoordinate`

A [D3D12_RESOURCE_COORDINATE](#d3d12-resource-coordinate) structure specifying the output origin of the motion vectors. The remaining sub-region must be large enough to store all motion vectors per block specified by the input pixel width and pixel height and the specified [D3D12_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE](#d3d12-video-motion-estimator-search-block-size).

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:42:modified:revision -->The runtime checks the destination region using integer division of `PixelWidth` and `PixelHeight` by the block size.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:42:modified:revision --></ins>

<a id="d3d12-resolve-video-motion-vector-heap-input"></a>

### D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT

```cpp
typedef struct D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT
{
    ID3D12VideoMotionVectorHeap*                    pMotionVectorHeap;
    UINT                                            PixelWidth;
    UINT                                            PixelHeight;
} D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT;
```

#### Members

`pMotionVectorHeap`

The [ID3D12VideoMotionVectorHeap](#motion-objects) containing the hardware-dependent data layout of the motion search.

`PixelWidth`

The pixel width of the texture that the motion estimation operation was performed on. The motion <ins><!-- d3d12-review-inline:begin:video-motion:M-D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT:3:modified:source-f4e5c207e86635c6-0-0 -->vector<!-- d3d12-review-inline:end:video-motion:M-D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT:3:modified:source-f4e5c207e86635c6-0-0 --></ins> heap may be allocated to support a <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:44:modified:revision -->size range. This parameter identifies the size<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:44:modified:revision --></ins> of the last motion estimation operation.

`PixelHeight`

The pixel height of the texture that the motion estimation operation was performed on. The motion <ins><!-- d3d12-review-inline:begin:video-motion:M-D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT:5:modified:source-9dff5b03fa6de537-0-0 -->vector<!-- d3d12-review-inline:end:video-motion:M-D3D12_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT:5:modified:source-9dff5b03fa6de537-0-0 --></ins> heap may be allocated to support a <ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:45:modified:revision -->size range. This parameter identifies the size<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:45:modified:revision --></ins> of the last motion estimation operation.

<a id="motion-driver"></a>

## Driver reference

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:46:modified:revision -->`D3D12DDI_DEVICE_FUNCS_VIDEO_0110` contains the private size, creation and destruction slots for [`CreateVideoMotionEstimator`](#motion-create-estimator) and [`CreateVideoMotionVectorHeap`](#motion-create-heap):
`pfnCalcPrivateVideoMotionEstimatorSize`, `pfnCreateVideoMotionEstimator`,
`pfnDestroyVideoMotionEstimator`, `pfnCalcPrivateVideoMotionVectorHeapSize`,
`pfnCreateVideoMotionVectorHeap`, and `pfnDestroyVideoMotionVectorHeap`.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:46:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:47:modified:revision -->Motion work uses the video encode queue table. In `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_ENCODE_0103`, `pfnEstimateMotion` maps [`EstimateMotion`](#motion-estimate) to `PFND3D12DDI_ESTIMATE_MOTION_0053` and `pfnResolveVideoMotionVectorHeap` maps [`ResolveMotionVectorHeap`](#motion-resolve) to `PFND3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_0060`. `pfnCloseCommandList` and `pfnResetCommandList` use the common
`PFND3D12DDI_CLOSECOMMANDLIST` and `PFND3D12DDI_RESETCOMMANDLIST_0040`.
`ClearState` is not a dedicated slot in this table.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:47:modified:revision --></ins>

<a id="motion-driver-types"></a>

### Driver block size, precision and coordinate types

```cpp
typedef enum D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053
{
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053_8X8       = 0,
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053_16X16     = 1,
} D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053;
```

```cpp
typedef enum D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAGS_0053
{
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAG_0053_NONE  = 0,
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAG_0053_8X8        = (1 << D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053_8X8),
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAG_0053_16X16      = (1 << D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053_16X16),

} D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAGS_0053;
```

```cpp
typedef enum D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_0053
{
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_0053_QUARTER_PEL       = 0,
} D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_0053;
```

```cpp
typedef enum D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAGS_0053
{
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAG_0053_NONE           = 0,
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAG_0053_QUARTER_PEL    = (1 << D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_0053_QUARTER_PEL),

} D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAGS_0053;
```

```cpp
typedef struct D3D12DDI_RESOURCE_COORDINATE_0053
{
    // Coordinate values below index pixels.
    UINT64 X; // Used for buffer, 1D, 2D, 3D
    UINT Y; // Used for 2D, 3D
    UINT Z; // Used for 3D
    UINT SubresourceIndex; // indexes into mips, arrays. Used for 1D, 2D, 3D
} D3D12DDI_RESOURCE_COORDINATE_0053;
```

<ins><!-- d3d12-review-inline:begin:video-motion:N-driver-shared-range:0:authored:migration-0abd3bbe77fe9939-0 -->The common [driver capability definitions](video-decode.md#ddi-capability-payloads) supply `D3D12DDI_VIDEO_SIZE_RANGE_0032`.<!-- d3d12-review-inline:end:video-motion:N-driver-shared-range:0:authored:migration-0abd3bbe77fe9939-0 --></ins>

<a id="motion-driver-capabilities"></a>

### Driver capability payloads

<ins><!-- d3d12-review-inline:begin:video-motion:N-driver-query-protocol:0:authored:migration-ccfcd5f868c7e317-0 -->The common
[driver capability protocol](video-decode.md#ddi-capability-payloads) defines
`D3D12DDIARG_VIDEO_GETCAPS_0020` and the
[video driver entry](video-decode.md#decode-driver) defines
`PFND3D12DDI_VIDEO_GETCAPS`. For the motion cases, `pInfo` is null,
`pData` addresses the named payload and `DataSize` is `sizeof` that payload:<!-- d3d12-review-inline:end:video-motion:N-driver-query-protocol:0:authored:migration-ccfcd5f868c7e317-0 --></ins>

* <ins><!-- d3d12-review-inline:begin:video-motion:N-driver-query-protocol:1:authored:migration-3b53d220ea04af5c-0 -->`D3D12DDICAPS_TYPE_VIDEO_0053_FEATURE_AREA_SUPPORT` (19) uses<!-- d3d12-review-inline:end:video-motion:N-driver-query-protocol:1:authored:migration-3b53d220ea04af5c-0 --></ins>
  `D3D12DDI_VIDEO_FEATURE_AREA_SUPPORT_DATA_0053`.
* <ins><!-- d3d12-review-inline:begin:video-motion:N-driver-query-protocol:1:authored:migration-9b67fb05d2c0558a-1 -->`D3D12DDICAPS_TYPE_VIDEO_0053_MOTION_ESTIMATOR` (20) uses<!-- d3d12-review-inline:end:video-motion:N-driver-query-protocol:1:authored:migration-9b67fb05d2c0558a-1 --></ins>
  `D3D12DDI_VIDEO_MOTION_ESTIMATOR_DATA_0060`.
* <ins><!-- d3d12-review-inline:begin:video-motion:N-driver-query-protocol:1:authored:migration-98aff82d702bb38c-2 -->`D3D12DDICAPS_TYPE_VIDEO_0053_MOTION_ESTIMATOR_SIZE` (21) uses<!-- d3d12-review-inline:end:video-motion:N-driver-query-protocol:1:authored:migration-98aff82d702bb38c-2 --></ins>
  `D3D12DDI_VIDEO_MOTION_ESTIMATOR_SIZE_DATA_0060`.
* <ins><!-- d3d12-review-inline:begin:video-motion:N-driver-query-protocol:1:authored:migration-a3e31706eb380994-3 -->`D3D12DDICAPS_TYPE_VIDEO_0072_MOTION_ESTIMATOR_PROTECTED_RESOURCES` (30)<!-- d3d12-review-inline:end:video-motion:N-driver-query-protocol:1:authored:migration-a3e31706eb380994-3 --></ins>
  uses `D3D12DDI_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES_DATA_0072`.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:48:modified:revision -->The negotiated video DDI version selects the payload layout.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:48:modified:revision --></ins>

<a id="video-feature-area-support"></a>

#### D3D12DDI_VIDEO_FEATURE_AREA_SUPPORT_DATA_0053

<ins><!-- d3d12-review-inline:begin:video-motion:weekend-shared-area-ddi-route:0 -->The common [driver command family capability contract](video.md#video-feature-area-support-driver) defines this payload and every decode/process/encode table, predication, timestamp and history-buffer obligation.<!-- d3d12-review-inline:end:video-motion:weekend-shared-area-ddi-route:0 --></ins>

#### D3D12DDI_VIDEO_MOTION_ESTIMATOR_DATA_0060

```cpp
typedef struct D3D12DDI_VIDEO_MOTION_ESTIMATOR_DATA_0060
{
    UINT NodeIndex;                                                                           // input
    DXGI_FORMAT InputFormat;                                                                  // input
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAGS_0053 BlockSizeFlags;              // output
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAGS_0053 PrecisionFlags;               // output
    D3D12DDI_VIDEO_SIZE_RANGE_0032 SizeRange;                                                 // output
} D3D12DDI_VIDEO_MOTION_ESTIMATOR_DATA_0060;
```

##### Members

`NodeIndex`

In multi-adapter operation, this indicates which physical adapter of the device this operation applies to.

`InputFormat`

The DXGI_FORMAT of the input frame and reference frame. Currently only DXGI_FORMAT_NV12 is allowed.

`BlockSizeFlags`

The block sizes supported by driver. At least one bit must be set to support the motion estimation operation. Set to NONE if not supported. See `D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_FLAGS_0053` for more details.

`PrecisionFlags`

The precision supported by driver. At least one bit must be set to support the motion estimation operation. Set to NONE if not supported. See `D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_FLAGS_0053` for more details.

`SizeRange`

Sets the minimum and maximum input and reference size in Pixels supported by driver. Set to zeros when motion estimation is not supported.

#### D3D12DDI_VIDEO_MOTION_ESTIMATOR_SIZE_DATA_0060

```cpp
typedef struct D3D12DDI_VIDEO_MOTION_ESTIMATOR_SIZE_DATA_0060
{
    UINT NodeMask;                                                              // input
    DXGI_FORMAT InputFormat;                                                    // input
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053 BlockSize;           // input
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_0053 Precision;            // input
    D3D12DDI_VIDEO_SIZE_RANGE_0032 SizeRange;                                   // input
    BOOL Protected;                                                             // input
    UINT64 MotionEstimatorMemoryPoolL0Size;                                     // output
    UINT64 MotionEstimatorMemoryPoolL1Size;                                     // output
    UINT64 MotionVectorHeapMemoryPoolL0Size;                                    // output
    UINT64 MotionVectorHeapMemoryPoolL1Size;                                    // output
} D3D12DDI_VIDEO_MOTION_ESTIMATOR_SIZE_DATA_0060;
```

This cap determines the residency size for the motion estimator and the hardware dependent output buffer when called with the same creation parameters.

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:49:modified:revision -->The [API size query](#d3d12-feature-data-video-motion-estimator-size) uses `NodeIndex` and lists the heap sizes first. The DDI uses `NodeMask` and lists the estimator sizes first.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:49:modified:revision --></ins>

##### Members

`NodeMask`

In multi-adapter operation, this indicates which physical adapter of the device this operation applies to.

`InputFormat`

The DXGI_FORMAT of the input frame and reference frame. Currently only DXGI_FORMAT_NV12 is allowed.

`BlockSize`

The block size to use with the motion estimator. See `D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053` for details.

`Precision`

The precision to use with the motion estimator. See `D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_0053` for more details.

`SizeRange`

The size range allowed with the Motion Estimator. This may be a subset of the size range supported by the driver to optimize memory usage.

`Protected`

TRUE if the motion estimator operates on protected resource input and produces protected output. The driver must also support protected resources for D3D12 to set TRUE. FALSE otherwise.

`MotionEstimatorMemoryPoolL0Size`

<ins><!-- d3d12-review-inline:begin:video-motion:R-237:1:modified:migration-6c75a404d895b177-0 -->Driver outputs the L0 size of the motion estimator object. L0 is system memory.<!-- d3d12-review-inline:end:video-motion:R-237:1:modified:migration-6c75a404d895b177-0 --></ins>

`MotionEstimatorMemoryPoolL1Size`

<ins><!-- d3d12-review-inline:begin:video-motion:R-240:1:modified:migration-3ce4f804cad3190a-0 -->Driver outputs the L1 size of the motion estimator object. L1 is local video memory for discrete/NUMA adapters and unavailable for UMA adapters.<!-- d3d12-review-inline:end:video-motion:R-240:1:modified:migration-3ce4f804cad3190a-0 --></ins>

`MotionVectorHeapMemoryPoolL0Size`

<ins><!-- d3d12-review-inline:begin:video-motion:R-243:1:modified:migration-39c4a97f469a7f78-0 -->Driver outputs the L0 size of the motion vector heap object. L0 is system memory.<!-- d3d12-review-inline:end:video-motion:R-243:1:modified:migration-39c4a97f469a7f78-0 --></ins>

`MotionVectorHeapMemoryPoolL1Size`

<ins><!-- d3d12-review-inline:begin:video-motion:R-246:1:modified:migration-6cbc71c5eee9c373-0 -->Driver outputs the L1 size of the motion vector heap object. L1 is local video memory for discrete/NUMA adapters and unavailable for UMA adapters.<!-- d3d12-review-inline:end:video-motion:R-246:1:modified:migration-6cbc71c5eee9c373-0 --></ins>

#### D3D12DDI_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES_DATA_0072

```cpp
typedef enum D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS_0072
{
    D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_0072_NONE                    = 0,
    D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAG_0072_SUPPORTED               = 0x1,

} D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS_0072;
```

```cpp
typedef struct D3D12DDI_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES_DATA_0072
{
    UINT NodeIndex;                                                                           // input
    D3D12DDI_VIDEO_PROTECTED_RESOURCE_SUPPORT_FLAGS_0072 SupportFlags;                        // output
} D3D12DDI_VIDEO_MOTION_ESTIMATOR_PROTECTED_RESOURCES_DATA_0072;
```

<a id="motion-driver-objects"></a>

### Driver object lifetime and allocation

The motion estimation operation has a context object to associate the lifetime of internal allocations needed to perform the operation. All allocations associated with this object should be allocated when the object is created and deallocated when the object is de-allocated. This should include any buffers used as temporary/scratch storage.

#### Make Resident and Evict

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:50:modified:revision -->Both the motion estimator and the motion vector heap must support `PFND3D12DDI_MAKERESIDENT` and `PFND3D12DDI_EVICT`.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:50:modified:revision --></ins>

#### Get Debug Allocation Info

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:51:modified:revision -->Both objects<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:51:modified:revision --></ins> must support the `PFND3D12DDI_GET_DEBUG_ALLOCATION_INFO` DDI. <ins><!-- d3d12-review-inline:begin:video-motion-estimation:E-estimator-debug:0:modified:opus-application -->This DDI returns the associated kernel mode allocation handles and GPU Virtual Address ranges.<!-- d3d12-review-inline:end:video-motion-estimation:E-estimator-debug:0:modified:opus-application --></ins>

#### Handle

<ins><!-- d3d12-review-inline:begin:video-motion:N-handle-266:0:authored:migration-b0e264bfa1ca0d96-0 -->`D3D12DDI_HVIDEOMOTIONESTIMATOR_0053` is the driver handle. Its `D3D12DDI_HANDLETYPE` value is `D3D12DDI_HT_0053_VIDEO_MOTION_ESTIMATOR = 45`.<!-- d3d12-review-inline:end:video-motion:N-handle-266:0:authored:migration-b0e264bfa1ca0d96-0 --></ins>

#### Creating the Motion Estimator

##### D3D12DDIARG_CREATE_VIDEO_MOTION_ESTIMATOR_0060

```cpp
typedef struct D3D12DDIARG_CREATE_VIDEO_MOTION_ESTIMATOR_0060
{
    UINT NodeMask;
    DXGI_FORMAT InputFormat;
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053 BlockSize;
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_0053 Precision;
    D3D12DDI_VIDEO_SIZE_RANGE_0032 SizeRange;
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession;
} D3D12DDIARG_CREATE_VIDEO_MOTION_ESTIMATOR_0060;
```

###### Members

`SizeRange`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:53:modified:revision -->The driver should allocate storage when creating the motion estimator to support any size within the range.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:53:modified:revision --></ins>

`hDrvProtectedResourceSession`

Indicates the protected resource session to use for the motion estimator. This can inform internal allocations for the motion estimator. This value is NULL if the motion estimator will operate on unprotected resources.

##### PFND3D12DDI_CALCPRIVATEVIDEOMOTIONESTIMATORSIZE_0060

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEVIDEOMOTIONESTIMATORSIZE_0060 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_MOTION_ESTIMATOR_0060* pArgs);
```

The D3D12 runtime allocates memory for storing the <ins><!-- d3d12-review-inline:begin:video-motion:R-325:0:modified:source-972a2c14126e86d4-0-0 -->driver's CPU<!-- d3d12-review-inline:end:video-motion:R-325:0:modified:source-972a2c14126e86d4-0-0 --></ins> object representing the motion estimator. This method is used to calculate the driver object size.

###### Parameters

`hDrvDevice`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:55:authored:revision -->Driver device receiving the call.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:55:authored:revision --></ins>

`pArgs`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:56:authored:revision -->[in] Motion estimator creation description.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:56:authored:revision --></ins>

##### PFND3D12DDI_CREATEVIDEOMOTIONESTIMATOR_0060

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEVIDEOMOTIONESTIMATOR_0060 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_MOTION_ESTIMATOR_0060* pArgs, D3D12DDI_HVIDEOMOTIONESTIMATOR_0053 hDrvMotionEstimator);
```

###### Parameters

`hDrvDevice`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:57:authored:revision -->Driver device receiving the call.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:57:authored:revision --></ins>

`pArgs`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:58:authored:revision -->[in] Motion estimator creation description.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:58:authored:revision --></ins>

`hDrvMotionEstimator`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:59:authored:revision -->Driver motion estimator handle.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:59:authored:revision --></ins>

#### Destroy the Motion Estimator

##### PFND3D12DDI_DESTROYVIDEOMOTIONESTIMATOR_0053

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYVIDEOMOTIONESTIMATOR_0053 )( D3D12DDI_HDEVICE hDrvDevice, D3D12DDI_HVIDEOMOTIONESTIMATOR_0053 hDrvMotionEstimator );
```

###### Parameters

`hDrvDevice`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:60:authored:revision -->Driver device receiving the call.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:60:authored:revision --></ins>

`hDrvMotionEstimator`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:61:authored:revision -->Driver motion estimator handle.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:61:authored:revision --></ins>

### Motion Estimation Output Object

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:52:modified:revision -->The driver determines the motion vector heap size reported by `D3D12DDICAPS_TYPE_VIDEO_0053_MOTION_ESTIMATOR_SIZE`.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:52:modified:revision --></ins>

#### Handle

<ins><!-- d3d12-review-inline:begin:video-motion:N-handle-359:0:authored:migration-011c47b68f9df794-0 -->`D3D12DDI_HVIDEOMOTIONVECTORHEAP_0053` is the driver handle. Its `D3D12DDI_HANDLETYPE` value is `D3D12DDI_HT_0053_VIDEO_MOTION_VECTOR_HEAP = 46`.<!-- d3d12-review-inline:end:video-motion:N-handle-359:0:authored:migration-011c47b68f9df794-0 --></ins>

#### Creating the Motion Vector Heap

##### D3D12DDIARG_CREATE_VIDEO_MOTION_VECTOR_HEAP_0060

```cpp
typedef struct D3D12DDIARG_CREATE_VIDEO_MOTION_VECTOR_HEAP_0060
{
    UINT NodeMask;
    DXGI_FORMAT InputFormat;
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_SEARCH_BLOCK_SIZE_0053 BlockSize;
    D3D12DDI_VIDEO_MOTION_ESTIMATOR_VECTOR_PRECISION_0053 Precision;
    D3D12DDI_VIDEO_SIZE_RANGE_0032 SizeRange;
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession;
} D3D12DDIARG_CREATE_VIDEO_MOTION_VECTOR_HEAP_0060;
```

###### Members

`SizeRange`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:54:modified:revision -->The driver should allocate storage when creating the motion vector heap to support any size within the range.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:54:modified:revision --></ins>

`hDrvProtectedResourceSession`

Indicates the protected resource session to use for the motion vector heap. This can inform if internal allocations must be allocated as protected. This value is NULL if the motion estimation operation will operate on only unprotected resources.

##### PFND3D12DDI_CALCPRIVATEVIDEOMOTIONVECTORHEAPSIZE_0060

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEVIDEOMOTIONVECTORHEAPSIZE_0060 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_MOTION_VECTOR_HEAP_0060* pArgs);
```

The D3D12 runtime allocates memory for storing the <ins><!-- d3d12-review-inline:begin:video-motion:R-418:0:modified:source-6ecf5036c73e12ff-0-0 -->driver's CPU<!-- d3d12-review-inline:end:video-motion:R-418:0:modified:source-6ecf5036c73e12ff-0-0 --></ins> object representing the motion vector heap. This method is used to calculate the driver object size.

###### Parameters

`hDrvDevice`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:62:authored:revision -->Driver device receiving the call.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:62:authored:revision --></ins>

`pArgs`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:63:authored:revision -->[in] Motion vector heap creation description.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:63:authored:revision --></ins>

##### PFND3D12DDI_CREATEVIDEOMOTIONVECTORHEAP_0060

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATEVIDEOMOTIONVECTORHEAP_0060 )( D3D12DDI_HDEVICE hDrvDevice, _In_ CONST D3D12DDIARG_CREATE_VIDEO_MOTION_VECTOR_HEAP_0060* pArgs, D3D12DDI_HVIDEOMOTIONVECTORHEAP_0053 hDrvMotionEstimator);
```

###### Parameters

`hDrvDevice`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:64:authored:revision -->Driver device receiving the call.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:64:authored:revision --></ins>

`pArgs`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:65:authored:revision -->[in] Motion vector heap creation description.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:65:authored:revision --></ins>

`hDrvMotionEstimator`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:66:authored:revision -->Driver motion vector heap handle.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:66:authored:revision --></ins>

#### Destroy the Motion Vector Heap

##### PFND3D12DDI_DESTROYVIDEOMOTIONVECTORHEAP_0053

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYVIDEOMOTIONVECTORHEAP_0053 )( D3D12DDI_HDEVICE hDrvDevice, D3D12DDI_HVIDEOMOTIONVECTORHEAP_0053 hDrvMotionEstimator );
```

###### Parameters

`hDrvDevice`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:67:authored:revision -->Driver device receiving the call.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:67:authored:revision --></ins>

`hDrvMotionEstimator`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:68:authored:revision -->Driver motion vector heap handle.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:68:authored:revision --></ins>

### Motion Estimation Operation

#### D3D12DDI_VIDEO_MOTION_ESTIMATOR_OUTPUT_0053

```cpp
typedef struct D3D12DDI_VIDEO_MOTION_ESTIMATOR_OUTPUT_0053
{
    D3D12DDI_HVIDEOMOTIONVECTORHEAP_0053                  hDrvMotionVectorHeap;
} D3D12DDI_VIDEO_MOTION_ESTIMATOR_OUTPUT_0053;
```

#### D3D12DDI_VIDEO_MOTION_ESTIMATOR_INPUT_0053

```cpp
typedef struct D3D12DDI_VIDEO_MOTION_ESTIMATOR_INPUT_0053
{
    D3D12DDI_HRESOURCE                          hDrvInputTexture2D;
    UINT                                        InputSubresourceIndex;
    D3D12DDI_HRESOURCE                          hDrvReferenceTexture2D;
    UINT                                        ReferenceSubresourceIndex;
    D3D12DDI_HVIDEOMOTIONVECTORHEAP_0053        hDrvPreviousMotionVectorHeap;
} D3D12DDI_VIDEO_MOTION_ESTIMATOR_INPUT_0053;
```

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:70:modified:revision -->The runtime passes `pHintMotionVectorHeap` as `hDrvPreviousMotionVectorHeap`. A null handle indicates that the driver should not use previous motion estimator output.<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:70:modified:revision --></ins>

#### PFND3D12DDI_ESTIMATE_MOTION_0053

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_ESTIMATE_MOTION_0053 )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    D3D12DDI_HVIDEOMOTIONESTIMATOR_0053 hDrvMotionEstimator,
    CONST D3D12DDI_VIDEO_MOTION_ESTIMATOR_OUTPUT_0053* pOutputArguments,
    CONST D3D12DDI_VIDEO_MOTION_ESTIMATOR_INPUT_0053* pInputArguments
    );
```

##### Parameters

`hDrvCommandList`

Driver handle for a video encode command list.

`hDrvMotionEstimator`

Handle to the motion estimator context object. <ins><!-- d3d12-review-inline:begin:video-motion:R-498:1:modified:migration-3cb1cb41736fe831-0 -->See [driver object lifetime and allocation](#motion-driver-objects)<!-- d3d12-review-inline:end:video-motion:R-498:1:modified:migration-3cb1cb41736fe831-0 --></ins>.

`pOutputArguments`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:71:modified:revision -->The driver arguments for the [API output](#d3d12-video-motion-estimator-output).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:71:modified:revision --></ins>

`pInputArguments`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:72:modified:revision -->The driver arguments for the [API input](#d3d12-video-motion-estimator-input).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:72:modified:revision --></ins>

### Resolving hardware-dependent output

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:69:modified:revision -->The resolve operation is expected to be a lightweight translation of the hardware-dependent output to the [resolved texture format](#d3d12-resolve-video-motion-vector-heap-output).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:69:modified:revision --></ins>

#### D3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT_0060

```cpp
typedef struct D3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT_0060
{
    D3D12DDI_HRESOURCE hDrvMotionVectorTexture2D;
    D3D12DDI_RESOURCE_COORDINATE_0053 MotionVectorCoordinate;
} D3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT_0060;
```

#### D3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT_0053

```cpp
typedef struct D3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT_0053
{
    D3D12DDI_HVIDEOMOTIONVECTORHEAP_0053                    hDrvMotionVectorHeap;
    UINT                                                    PixelWidth;
    UINT                                                    PixelHeight;
} D3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT_0053;
```

#### PFND3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_0060

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_0060 )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    CONST D3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_OUTPUT_0060* pOutputArguments,
    CONST D3D12DDI_RESOLVE_VIDEO_MOTION_VECTOR_HEAP_INPUT_0053* pInputArguments
    );
```

##### Parameters

`hDrvCommandList`

<ins><!-- d3d12-review-inline:begin:video-motion:R-570:1:modified:migration-892cf5dada411eed-0 -->The video encode command list used<!-- d3d12-review-inline:end:video-motion:R-570:1:modified:migration-892cf5dada411eed-0 --></ins> to record the resolve operation.

`pOutputArguments`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:73:modified:revision -->The driver arguments for the [API output](#d3d12-resolve-video-motion-vector-heap-output).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:73:modified:revision --></ins>

`pInputArguments`

<ins><!-- d3d12-review-inline:begin:video-motion-estimation:destination-20261218:74:modified:revision -->The driver arguments for the [API input](#d3d12-resolve-video-motion-vector-heap-input).<!-- d3d12-review-inline:end:video-motion-estimation:destination-20261218:74:modified:revision --></ins>

