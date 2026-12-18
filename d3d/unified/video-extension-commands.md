<a id="video-extension-commands"></a>

# Video extension commands

<ins><!-- d3d12-review-inline:begin:video-extension-commands:introduction:0:authored:model -->Video extension commands let a driver expose hardware-specific video operations through a common D3D12 interface.<!-- d3d12-review-inline:end:video-extension-commands:introduction:0:authored:model --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension:N-route:0:authored:migration-2a0e5003d0a0d664-0 -->Opaque extension commands are identified by a command GUID. Each command defines its own parameter structure for each parameter stage. An application creates an `ID3D12VideoExtensionCommand` object for a command. It then records the command on a compatible video command list or executes it on the device.<!-- d3d12-review-inline:end:video-extension:N-route:0:authored:migration-2a0e5003d0a0d664-0 --></ins>

<a id="extension-discovery"></a>

## Discovery and parameter structures

<ins><!-- d3d12-review-inline:begin:video-extension:N-query:0:authored:migration-8d146d5d1e4fe2d6-0 -->Applications discover extension commands and their parameters with
[`ID3D12VideoDevice::CheckFeatureSupport`](video-decode.md#video-check-feature-support)
and the following feature cases. `NodeIndex` is a zero-based node index,
not the single-node creation `NodeMask`.<!-- d3d12-review-inline:end:video-extension:N-query:0:authored:migration-8d146d5d1e4fe2d6-0 --></ins>

<!-- d3d12-review-alert:begin:video-extension-commands:destination-20261218:0:authored:revision -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Case suffix after `D3D12_FEATURE_VIDEO_` | Value | Input fields | Output fields |
> |---|---|---|---|
> | [`EXTENSION_COMMAND_COUNT`](#d3d12-feature-data-video-extension-command-count) | 22 | `NodeIndex` | `CommandCount` |
> | [`EXTENSION_COMMANDS`](#d3d12-feature-data-video-extension-commands) | 23 | `NodeIndex`, `CommandCount`, caller array | `pCommandInfos` elements |
> | [`EXTENSION_COMMAND_PARAMETER_COUNT`](#d3d12-feature-data-video-extension-command-parameter-count) | 24 | `CommandId`, `Stage` | `ParameterCount`, `ParameterPacking` |
> | [`EXTENSION_COMMAND_PARAMETERS`](#d3d12-feature-data-video-extension-command-parameters) | 25 | `CommandId`, `Stage`, `ParameterCount`, caller array | `pParameterInfos` elements |
> | [`EXTENSION_COMMAND_SUPPORT`](#d3d12-feature-data-video-extension-command-support) | 26 | `NodeIndex`, `CommandId`, input blob and both sizes | output blob |
> | [`EXTENSION_COMMAND_SIZE`](#d3d12-feature-data-video-extension-command-size) | 27 | `NodeIndex`, `CommandId`, creation blob and size | `MemoryPoolL0Size`, `MemoryPoolL1Size` |

<!-- d3d12-review-alert:end:video-extension-commands:destination-20261218:0:authored:revision -->

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:1:modified:revision -->Query the command count for a node before filling the command info array.
For each command GUID and [parameter stage](#d3d12-video-extension-command-parameter-stage), query the parameter count and packing before filling the parameter info array.
Caller arrays and blobs must accommodate their declared counts or byte sizes.
A successful support query HRESULT is not itself a command-defined support result.
The size query describes residency allocations, not the size of the private driver object.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:1:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension:N-query:3:authored:migration-b4154af9a045e1bf-0 -->The driver must allocate and retain the wide strings referenced by command info
`Name` and parameter info `Name` for the device lifetime. Ownership of neither string transfers to the caller.
The arrays themselves are allocated by the caller at the API boundary and
by the runtime at the driver boundary.<!-- d3d12-review-inline:end:video-extension:N-query:3:authored:migration-b4154af9a045e1bf-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:2:modified:revision -->In the inspected runtime, the count, enumeration, support and size queries return `E_INVALIDARG` for an out-of-range `NodeIndex`. Invalid driver packing or
metadata, or a driver failure for an asserted supported parameter set, can
produce `DXGI_ERROR_DRIVER_INTERNAL_ERROR`. On a negotiated video DDI older
than `_0076_0`, the inspected parameter count query for the CPU device
execution stages returns zero count and packing.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:2:modified:revision --></ins>

<a id="extension-packing"></a>

### Parameter packing

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:3:modified:revision -->Each stage has its own ordered parameter list and packing. The runtime translates `RESOURCE` parameters from `ID3D12Resource*` to `D3D12DDI_HRESOURCE`.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:3:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension:N-packing:1:authored:migration-bf2786b46148f377-0 -->**Inspected runtime packing:** the inspected runtime accepts packing
values 1, 2, 4 or 8 from the driver. Starting at byte offset zero, each member
is aligned to `min(natural_alignment(type), ParameterPacking)`, then occupies
its scalar size (or pointer size for `RESOURCE`). In notation,
`offset[i] = align_up(end[i-1], min(alignment[i], packing))` and
`end[i] = offset[i] + size[i]`, with `end[-1] = 0`.
The helper copies the supplied byte range, zeroes inter-member and remaining
padding, and translates resource members.<!-- d3d12-review-inline:end:video-extension:N-packing:1:authored:migration-bf2786b46148f377-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:4:modified:revision -->Simple data parameters use `FLAG_NONE`. Resource flags describe read and
write usage. The inspected runtime metadata validation requires a nonzero read
or write flag for a resource parameter and rejects resource types in
`CAPS_INPUT`, `CAPS_OUTPUT` and `DEVICE_EXECUTE_OUTPUT`. It also rejects
non-resource parameters with nonzero flags.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:4:modified:revision --></ins>

<a id="extension-resources"></a>

### Resource parameters and execution context

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:5:modified:revision -->GPU recording uses a video family compatible with the command's reported
`CommandListSupportFlags`. Use that family's command list, allocator and
queue on a compatible device/node. At most one family flag may be set in
`CommandListSupportFlags`. The creation description selects one node. Use the command enumeration for that node.
See [List/queue types](execution.md#command-list-types), [creation](execution.md#creation), and [submission validation](execution.md#validation).<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:5:modified:revision --></ins>

| API support flag | Expression | Value |
|---|---|---|
| `D3D12_COMMAND_LIST_SUPPORT_FLAG_VIDEO_DECODE` | `1 << D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE` | <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:6:authored:revision -->`0x10`<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:6:authored:revision --></ins> |
| `D3D12_COMMAND_LIST_SUPPORT_FLAG_VIDEO_PROCESS` | `1 << D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS` | <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:7:authored:revision -->`0x20`<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:7:authored:revision --></ins> |
| `D3D12_COMMAND_LIST_SUPPORT_FLAG_VIDEO_ENCODE` | `1 << D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE` | <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:8:authored:revision -->`0x40`<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:8:authored:revision --></ins> |

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:9:modified:revision -->For GPU use, the application must use resource barriers to transition resource parameters to the video read or write state for the command family:<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:9:modified:revision --></ins>

| Command family | Resource read state | Resource write state |
|---|---|---|
| `D3D12_COMMAND_LIST_SUPPORT_FLAG_VIDEO_DECODE` | `D3D12_RESOURCE_STATE_VIDEO_DECODE_READ` | `D3D12_RESOURCE_STATE_VIDEO_DECODE_WRITE` |
| `D3D12_COMMAND_LIST_SUPPORT_FLAG_VIDEO_PROCESS` | `D3D12_RESOURCE_STATE_VIDEO_PROCESS_READ` | `D3D12_RESOURCE_STATE_VIDEO_PROCESS_WRITE` |
| `D3D12_COMMAND_LIST_SUPPORT_FLAG_VIDEO_ENCODE` | `D3D12_RESOURCE_STATE_VIDEO_ENCODE_READ` | `D3D12_RESOURCE_STATE_VIDEO_ENCODE_WRITE` |

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:10:modified:revision -->See [Video resources](video.md#video-resource-contract). See
[enhanced decode](synchronization.md#decode-enhanced-barrier),
[enhanced process](synchronization.md#process-enhanced-barrier),
[enhanced encode](synchronization.md#encode-enhanced-barrier) barriers,
[access scopes](synchronization.md#barrier-access),
[synchronization scopes](synchronization.md#barrier-sync), and
[barrier model interoperation](synchronization.md#model-interoperation)
for resource synchronization. Resource dimensions, formats,
subresources, read/write aliasing and any simultaneous read/write use must
be established by the particular command contract.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:10:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:11:modified:revision -->GPU family flags do not indicate whether the command supports CPU device execution. Validity rules for zero `CommandListSupportFlags` masks and CPU-only commands remain unresolved, as do CPU resource access and synchronization requirements.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:11:modified:revision --></ins>

<a id="extension-objects"></a>

## Objects and CPU execution

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:12:modified:revision -->`ID3D12VideoExtensionCommand` derives from `ID3D12Pageable`. The lifetime of parameter storage is distinct from that of the resources named in it.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:12:modified:revision --></ins>

<a id="videodevice2-createvideoextensioncommand"></a>

### ID3D12VideoDevice2::CreateVideoExtensionCommand

#### Declaration

```cpp
HRESULT CreateVideoExtensionCommand(
  const D3D12_VIDEO_EXTENSION_COMMAND_DESC *pDesc,
  const void                               *pCreationParameters,
  SIZE_T                                   CreationParametersDataSizeInBytes,
  ID3D12ProtectedResourceSession           *pProtectedResourceSession,
  REFIID                                   riid,
  void                                     **ppVideoExtensionCommand
);
```

#### Behavior

Creates a video extension command.

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:13:modified:revision -->The runtime copies the creation description. In the inspected runtime, creation translates a temporary copy of a nonempty creation blob before calling the driver.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:13:modified:revision --></ins>

#### Parameters

`pDesc`

The [D3D12_VIDEO_EXTENSION_COMMAND_DESC](#d3d12-video-extension-command-desc) describing the command to be created.

`pCreationParameters`

A pointer to the creation parameters structure, which is defined by the command. The parameters structure must match the parameters enumerated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature value of [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) and a parameter stage value of [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CREATION](#d3d12-video-extension-command-parameter-stage).

`CreationParametersDataSizeInBytes`

The size of the *pCreationParameters* parameter structure, in bytes.

`pProtectedResourceSession`

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:14:modified:revision -->[in, optional] A non-null [`ID3D12ProtectedResourceSession`](resources.md#protected-resource-sessions) associates the command with that session. Pass null for unprotected operation.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:14:modified:revision --></ins>

`riid`

The globally unique identifier (GUID) for the [ID3D12VideoExtensionCommand](#extension-objects) interface.

`ppVideoExtensionCommand`

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:15:modified:revision -->[out] On successful creation, the method writes a caller-owned reference to the interface identified by `riid`. The caller releases it under the [object lifetime rules](execution.md#lifetime).<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:15:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:16:modified:revision -->In the inspected runtime, an invalid node selection or a command GUID not enumerated on that node causes `E_INVALIDARG`. Creation parameter translation rejects swap chain resources with `E_INVALIDARG`. The method propagates validation and driver failures.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:16:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:17:modified:revision -->With a null result pointer, the inspected runtime takes a validation-only path. On successful description validation, the method returns `S_FALSE` and creates no object. This path does not guarantee complete validation of the creation parameters.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:17:modified:revision --></ins>

<a id="videodevice2-executeextensioncommand"></a>

### ID3D12VideoDevice2::ExecuteExtensionCommand

#### Declaration

```cpp
HRESULT ExecuteExtensionCommand(
  ID3D12VideoExtensionCommand *pExtensionCommand,
  const void                  *pExecutionParameters,
  SIZE_T                      ExecutionParametersSizeInBytes,
  void                        *pOutputData,
  SIZE_T                      OutputDataSizeInBytes
);
```

#### Behavior

Executes a video extension command.

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:21:modified:revision -->The inspected runtime copies and translates the input, calls the driver, then copies the output on success.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:21:modified:revision --></ins>

Video extension commands executed through this method must complete before this method returns. For efficiency, extension implementations should schedule work in command lists instead of using this method, whenever possible. Each video command list type provides an `ExecuteExtensionCommand` for scheduled work. These include:

- [ID3D12VideoDecodeCommandList2::ExecuteExtensionCommand](#videodecodecommandlist2-executeextensioncommand)
- [ID3D12VideoEncodeCommandList1::ExecuteExtensionCommand](#videoencodecommandlist1-executeextensioncommand)
- [ID3D12VideoProcessCommandList2::ExecuteExtensionCommand](#videoprocesscommandlist2-executeextensioncommand)

#### Parameters

`pExtensionCommand`

Pointer to an [ID3D12VideoExtensionCommand](#extension-objects) representing the video extension command to execute. The caller is responsible for maintaining object lifetime until command execution is complete.

`pExecutionParameters`

A pointer to the execution input parameters structure, which is defined by the command. The parameters structure must match the parameters enumerated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature value of [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) and a parameter stage value of [<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:18:modified:revision -->D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_DEVICE_EXECUTE_INPUT<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:18:modified:revision --></ins>](#d3d12-video-extension-command-parameter-stage).

`ExecutionParametersSizeInBytes`

The size of the *pExecutionParameters* parameter structure, in bytes.

`pOutputData`

A pointer to the execution output parameters structure, which is defined by the command <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:19:authored:revision -->and matches the `DEVICE_EXECUTE_OUTPUT` parameter stage<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:19:authored:revision --></ins>.

`OutputDataSizeInBytes`

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:20:modified:revision -->The size of the *pOutputData* output allocation<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:20:modified:revision --></ins>, in bytes.

#### Return values

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:22:modified:revision -->In the inspected runtime, the method returns `E_INVALIDARG` if the negotiated video DDI is older than `_0076_0` or if allocation fails. It propagates driver and conversion failures.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:22:modified:revision --></ins>

<a id="videoextensioncommand-getdesc"></a>

### ID3D12VideoExtensionCommand::GetDesc

#### Declaration

```cpp
D3D12_VIDEO_EXTENSION_COMMAND_DESC GetDesc();
```

#### Return values

The [D3D12_VIDEO_EXTENSION_COMMAND_DESC](#d3d12-video-extension-command-desc) provided when the interface was created.

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:23:modified:revision -->The method returns a value copy of this immutable description.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:23:modified:revision --></ins>

<a id="videoextensioncommand-getprotectedresourcesession"></a>

### ID3D12VideoExtensionCommand::GetProtectedResourceSession

#### Declaration

```cpp
HRESULT GetProtectedResourceSession(
  REFIID riid,
  void   **ppProtectedSession
);
```

#### Behavior

Gets the [ID3D12ProtectedResourceSession](resources.md#protected-resource-sessions) that was passed into [ID3D12VideoDevice2::CreateVideoExtensionCommand](#videodevice2-createvideoextensioncommand) when the [ID3D12VideoExtensionCommand](#extension-objects) was created.

#### Parameters

`riid`

The globally unique identifier (GUID) for the `ID3D12ProtectedResourceSession` interface.

`ppProtectedSession`

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:24:modified:revision -->[out, optional] If the caller supplies output storage, the method writes a caller-owned reference to the requested session interface on success. The caller releases it under the [object lifetime rules](execution.md#lifetime).<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:24:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:25:modified:revision -->The `HRESULT` and output value when no protected session is associated with the command are unresolved.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:25:modified:revision --></ins>

<a id="extension-recording"></a>

## GPU initialization and execution

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:26:modified:revision -->The extension’s contract must establish when initialization is required, which state can be reused, the ordering of re-initialization and any restrictions on concurrent use.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:26:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension:N-record:1:authored:migration-dc1ccfddfb8f574a-0 -->All six GPU methods use the [extension-defined predication policy](counters-queries-and-predication.md#predication-operation-matrix).
Initialization is not specified to ignore predication. No generic dirty state
mask or automatic ClearState policy is imposed by these methods.
See [Recording storage](execution.md#command-storage), [object/resource lifetime](execution.md#lifetime), [completion and lifetime](execution.md#completion-lifetime), [submission and ordering](execution.md#submission), [CPU threading](execution.md#threading), and [submission threading](execution.md#submission-threading).
The command and all resources needed by recorded uses that will execute
must remain alive while recorded but unsubmitted, and through completion of
those GPU uses. Recording is not an automatic `AddRef` guarantee.<!-- d3d12-review-inline:end:video-extension:N-record:1:authored:migration-dc1ccfddfb8f574a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:27:modified:revision -->The inspected runtime copies nonempty parameter blobs into command list temporary storage and translates resource pointers before calling the recording DDI.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:27:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:28:modified:revision -->The inspected runtime puts the command list in error with `E_INVALIDARG` for an unsupported family. Translation storage exhaustion uses `E_OUTOFMEMORY`. The inspected debug layer translates resource pointers to the next layer.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:28:modified:revision --></ins>

<a id="videodecodecommandlist2-initializeextensioncommand"></a>

### ID3D12VideoDecodeCommandList2::InitializeExtensionCommand

#### Declaration

```cpp
void InitializeExtensionCommand(
  ID3D12VideoExtensionCommand *pExtensionCommand,
  const void                  *pInitializationParameters,
  SIZE_T                      InitializationParametersSizeInBytes
);
```

#### Behavior

Records a command to initialize or re-initialize a video extension command into a video decode command list.

Errors initializing the extension command are reported via debug layers and the return value of the command list's [Close](video-decode.md#decode-close) method.

#### Parameters

`pExtensionCommand`

Pointer to an [ID3D12VideoExtensionCommand](#extension-objects) representing the video extension command to initialize.

`pInitializationParameters`

A pointer to the <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:29:modified:revision -->initialization<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:29:modified:revision --></ins> parameters structure, which is defined by the command. The parameters structure must match the parameters enumerated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature value of [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) and a parameter stage value of [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_INITIALIZATION](#d3d12-video-extension-command-parameter-stage).

`InitializationParametersSizeInBytes`

The size of the *pInitializationParameters* parameter structure, in bytes.

#### Return values

None

<a id="videodecodecommandlist2-executeextensioncommand"></a>

### ID3D12VideoDecodeCommandList2::ExecuteExtensionCommand

#### Declaration

```cpp
void ExecuteExtensionCommand(
  ID3D12VideoExtensionCommand *pExtensionCommand,
  const void                  *pExecutionParameters,
  SIZE_T                      ExecutionParametersSizeInBytes
);
```

#### Behavior

Records a command to execute a video extension command into a decode command list.

Errors <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:32:modified:revision -->executing<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:32:modified:revision --></ins> the extension command are reported via debug layers and the return value of the command list's [Close](video-decode.md#decode-close) method.

#### Parameters

`pExtensionCommand`

Pointer to an [ID3D12VideoExtensionCommand](#extension-objects) representing the video extension command to execute.

`pExecutionParameters`

A pointer to the execution parameters structure, which is defined by the command. The parameters structure must match the parameters enumerated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature value of [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) and a parameter stage value of [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_EXECUTION](#d3d12-video-extension-command-parameter-stage).

`ExecutionParametersSizeInBytes`

The size of the *pExecutionParameters* parameter structure, in bytes.

#### Return values

None

<a id="videoprocesscommandlist2-initializeextensioncommand"></a>

### ID3D12VideoProcessCommandList2::InitializeExtensionCommand

#### Declaration

```cpp
void InitializeExtensionCommand(
  ID3D12VideoExtensionCommand *pExtensionCommand,
  const void                  *pInitializationParameters,
  SIZE_T                      InitializationParametersSizeInBytes
);
```

#### Behavior

Records a command to initialize or re-initialize a video extension command into a video processor command list.

Errors initializing the extension command are reported via debug layers and the return value of the command list's [Close](video-processing.md#process-close) method.

#### Parameters

`pExtensionCommand`

Pointer to an [ID3D12VideoExtensionCommand](#extension-objects) representing the video extension command to initialize.

`pInitializationParameters`

A pointer to the <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:30:modified:revision -->initialization<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:30:modified:revision --></ins> parameters structure, which is defined by the command. The parameters structure must match the parameters enumerated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature value of [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) and a parameter stage value of [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_INITIALIZATION](#d3d12-video-extension-command-parameter-stage).

`InitializationParametersSizeInBytes`

The size of the *pInitializationParameters* parameter structure, in bytes.

#### Return values

None

<a id="videoprocesscommandlist2-executeextensioncommand"></a>

### ID3D12VideoProcessCommandList2::ExecuteExtensionCommand

#### Declaration

```cpp
void ExecuteExtensionCommand(
  ID3D12VideoExtensionCommand *pExtensionCommand,
  const void                  *pExecutionParameters,
  SIZE_T                      ExecutionParametersSizeInBytes
);
```

#### Behavior

Records a command to execute a video extension command into a video process command list.

Errors <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:33:modified:revision -->executing<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:33:modified:revision --></ins> the extension command are reported via debug layers and the return value of the command list's [Close](video-processing.md#process-close) method.

#### Parameters

`pExtensionCommand`

Pointer to an [ID3D12VideoExtensionCommand](#extension-objects) representing the video extension command to execute.

`pExecutionParameters`

A pointer to the execution parameters structure, which is defined by the command. The parameters structure must match the parameters enumerated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature value of [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) and a parameter stage value of [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_EXECUTION](#d3d12-video-extension-command-parameter-stage).

`ExecutionParametersSizeInBytes`

The size of the *pExecutionParameters* parameter structure, in bytes.

#### Return values

None

<a id="videoencodecommandlist1-initializeextensioncommand"></a>

### ID3D12VideoEncodeCommandList1::InitializeExtensionCommand

#### Declaration

```cpp
void InitializeExtensionCommand(
  ID3D12VideoExtensionCommand *pExtensionCommand,
  const void                  *pInitializationParameters,
  SIZE_T                      InitializationParametersSizeInBytes
);
```

#### Behavior

Records a command to initialize or re-initialize a video extension command into a video encode command list.

Errors initializing the extension command are reported via debug layers and the return value of the command list's [Close](video-motion-estimation.md#encode-close) method.

#### Parameters

`pExtensionCommand`

Pointer to an [ID3D12VideoExtensionCommand](#extension-objects) representing the video extension command to initialize.

`pInitializationParameters`

A pointer to the <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:31:modified:revision -->initialization<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:31:modified:revision --></ins> parameters structure, which is defined by the command. The parameters structure must match the parameters enumerated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature value of [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) and a parameter stage value of [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_INITIALIZATION](#d3d12-video-extension-command-parameter-stage).

`InitializationParametersSizeInBytes`

The size of the *pInitializationParameters* parameter structure, in bytes.

#### Return values

None

<a id="videoencodecommandlist1-executeextensioncommand"></a>

### ID3D12VideoEncodeCommandList1::ExecuteExtensionCommand

#### Declaration

```cpp
void ExecuteExtensionCommand(
  ID3D12VideoExtensionCommand *pExtensionCommand,
  const void                  *pExecutionParameters,
  SIZE_T                      ExecutionParametersSizeInBytes
);
```

#### Behavior

Records a command to execute a video extension command into an encode command list.

Errors <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:34:modified:revision -->executing<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:34:modified:revision --></ins> the extension command are reported via debug layers and the return value of the command list's [Close](video-motion-estimation.md#encode-close) method.

#### Parameters

`pExtensionCommand`

Pointer to an [ID3D12VideoExtensionCommand](#extension-objects) representing the video extension command to execute.

`pExecutionParameters`

A pointer to the execution parameters structure, which is defined by the command. The parameters structure must match the parameters enumerated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature value of [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) and a parameter stage value of [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_EXECUTION](#d3d12-video-extension-command-parameter-stage).

`ExecutionParametersSizeInBytes`

The size of the *pExecutionParameters* parameter structure, in bytes.

#### Return values

None

<a id="extension-types"></a>

## API type reference

<a id="d3d12-feature-data-video-extension-command-count"></a>

### D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_COUNT

Provides data for calls to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_COUNT](#extension-discovery). Retrieves the supported number of video extension commands.

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_COUNT {
  UINT NodeIndex;
  UINT CommandCount;
} D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_COUNT;
```

#### Members

`NodeIndex`

[in] In multi-adapter operation, this indicates which physical adapter of the device this operation applies to.

`CommandCount`

[out] The supported number of video extension commands.

<a id="d3d12-video-extension-command-info"></a>

### D3D12_VIDEO_EXTENSION_COMMAND_INFO

Describes a video extension command.

#### Declaration

```cpp
typedef struct D3D12_VIDEO_EXTENSION_COMMAND_INFO {
  GUID                             CommandId;
  LPCWSTR                          Name;
  D3D12_COMMAND_LIST_SUPPORT_FLAGS CommandListSupportFlags;
} D3D12_VIDEO_EXTENSION_COMMAND_INFO;
```

#### Members

`CommandId`

The unique identifier for the video extension command.

`Name`

A pointer to a wide string containing the name of the command.

`CommandListSupportFlags`

A member of the [D3D12_COMMAND_LIST_SUPPORT_FLAGS](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/ne-d3d12-d3d12_command_list_support_flags) enumeration. Indicates the video command queue that the video extension targets. Only one value from the enumeration can be set.

#### Behavior

An array of this structure is provided in a [D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMANDS](#d3d12-feature-data-video-extension-commands) structure returned from a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_EXTENSION_COMMANDS](#extension-discovery).

<a id="d3d12-feature-data-video-extension-commands"></a>

### D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMANDS

Provides data for calls to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_EXTENSION_COMMANDS](#extension-discovery). Retrieves the list of video extension commands from the driver.

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMANDS {
  UINT                               NodeIndex;
  UINT                               CommandCount;
  D3D12_VIDEO_EXTENSION_COMMAND_INFO *pCommandInfos;
} D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMANDS;
```

#### Members

`NodeIndex`

[in] In multi-adapter operation, this indicates which physical adapter of the device this operation applies to.

`CommandCount`

[in] The supported number of video extension commands. This value must be the count returned by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_COUNT](#d3d12-feature-data-video-extension-command-count) specified as the feature.

`pCommandInfos`

[out] Receives a list of [D3D12_VIDEO_EXTENSION_COMMAND_INFO](#d3d12-video-extension-command-info) structures describing video extension commands.

<a id="d3d12-feature-data-video-extension-command-parameter-count"></a>

### D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT

Provides data for calls to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT](#extension-discovery). Retrieves the number of video extension command parameters for the specified parameter stage.

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT {
  GUID                                          CommandId;
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE Stage;
  UINT                                          ParameterCount;
  UINT                                          ParameterPacking;
} D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT;
```

#### Members

`CommandId`

[in] The unique identifier for the video extension command for which the parameter count is queried.

`Stage`

[in] A member of the [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE](#d3d12-video-extension-command-parameter-stage) enumeration specifying the parameter stage for which the parameter count is retrieved.

`ParameterCount`

[out] Receives the number of parameters in the parameter stage.

`ParameterPacking`

[out] Receives the parameter packing for the parameter stage.

See [Parameter packing](#extension-packing).

<a id="d3d12-video-extension-command-parameter-info"></a>

### D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO

Describes a video extension command parameter.

#### Declaration

```cpp
typedef struct D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO {
  LPCWSTR                                       Name;
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE  Type;
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS Flags;
} D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO;
```

#### Members

`Name`

A pointer to a wide string containing the name of the <ins><!-- d3d12-review-inline:begin:video-extension:T-D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO:5:modified:source-ba31dd4e92ef31e7-0-0 -->parameter<!-- d3d12-review-inline:end:video-extension:T-D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO:5:modified:source-ba31dd4e92ef31e7-0-0 --></ins>.

`Type`

A member of the [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE](#d3d12-video-extension-command-parameter-type) specifying the type of the parameter.

`Flags`

A member of the [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS](#d3d12-video-extension-command-parameter-flags) enumeration specifying the usage of the parameter.

#### Behavior

An array of this structure is provided in a [D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) structure returned from a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#extension-discovery).

<a id="d3d12-feature-data-video-extension-command-parameters"></a>

### D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_PARAMETERS

Provides data for calls to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#extension-discovery). Retrieves the list of video extension command parameters for the specified parameter stage.

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_PARAMETERS {
  GUID                                          CommandId;
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE Stage;
  UINT                                          ParameterCount;
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO  *pParameterInfos;
} D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_PARAMETERS;
```

#### Members

`CommandId`

[in] The unique identifier for the video extension command for which parameters are retrieved.

`Stage`

[in] A member of the [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE](#d3d12-video-extension-command-parameter-stage) enumeration specifying the parameter stage for which the parameters are retrieved.

`ParameterCount`

[in] The supported number of video extension command parameters. This value must be the count returned by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT](#d3d12-feature-data-video-extension-command-parameter-count) specified as the feature.

`pParameterInfos`

[out] Receives a list of [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO](#d3d12-video-extension-command-parameter-info) structures describing video extension command parameters.

<a id="d3d12-feature-data-video-extension-command-support"></a>

### D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_SUPPORT

Provides data for calls to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_SUPPORT](#extension-discovery). Retrieves video extension command support using command-defined input and output structures.

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_SUPPORT {
  UINT       NodeIndex;
  GUID       CommandId;
  const void *pInputData;
  SIZE_T     InputDataSizeInBytes;
  void       *pOutputData;
  SIZE_T     OutputDataSizeInBytes;
} D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_SUPPORT;
```

#### Members

`NodeIndex`

[in] In multi-adapter operation, this indicates which physical adapter of the device this operation applies to.

`CommandId`

[in] The unique identifier for the video extension command for which support is queried.

`pInputData`

[in, <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:35:authored:revision -->optional<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:35:authored:revision --></ins>] Data for the capability query allocated by the caller with a size of `InputDataSizeInBytes`. This struct is enumerable as the [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CAPS_INPUT](#d3d12-video-extension-command-parameter-stage) parameter stage.

`InputDataSizeInBytes`

[in] The byte size of the input data allocation.

`pOutputData`

[out, <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:36:authored:revision -->optional<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:36:authored:revision --></ins>] Data for the capability query allocated by the caller with a size of `OutputDataSizeInBytes`. This struct is enumerable as the [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CAPS_OUTPUT](#d3d12-video-extension-command-parameter-stage) parameter stage.

`OutputDataSizeInBytes`

[in] The byte size of the output data allocation.

<a id="d3d12-feature-data-video-extension-command-size"></a>

### D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_SIZE

Provides data for calls to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) when the feature specified is [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_SIZE](#extension-discovery). Checks the allocation size of a video extension command. See [Residency size qualification](#extension-qualifications).

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_SIZE {
  UINT       NodeIndex;
  GUID       CommandId;
  const void *pCreationParameters;
  SIZE_T     CreationParametersSizeInBytes;
  UINT64     MemoryPoolL0Size;
  UINT64     MemoryPoolL1Size;
} D3D12_FEATURE_DATA_VIDEO_EXTENSION_COMMAND_SIZE;
```

#### Members

`NodeIndex`

[in] In multi-adapter operation, this indicates which physical adapter of the device this operation applies to.

`CommandId`

[in] The unique identifier for the video extension command for which size is queried.

`pCreationParameters`

[in] A pointer to the creation parameters structure, which is defined by the command. The parameters structure must match the parameters enumerated by a call to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature value of [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) and a parameter stage value of [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CREATION](#d3d12-video-extension-command-parameter-stage).

`CreationParametersSizeInBytes`

[in] The size of the *pCreationParameters* parameter structure, in bytes.

`MemoryPoolL0Size`

[out] The allocation size of the video extension command in the L0 memory pool. L0 is the physical system memory pool. When the adapter is discrete/NUMA, this pool has greater bandwidth for the CPU and less bandwidth for the GPU. When the adapter is UMA, this pool is the only one which is valid. For more information, see [Residency](resources.md#residency).

`MemoryPoolL1Size`

[out] The allocation size of the video extension command heap in the L1 memory pool. L1 is typically known as the physical video memory pool. L1 is only available when the adapter is discrete/NUMA, <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:47:modified:revision -->and has greater bandwidth for the GPU.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:47:modified:revision --></ins> When the adapter is UMA, this pool is not available. For more information, see [Residency](resources.md#residency).

<a id="extension-qualifications"></a>
<a id="qualifications-and-validation-limits"></a>

#### Residency size qualification

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:48:authored:revision -->The inspected runtime does not forward the creation parameters or their size to the driver for this query. The accuracy of the returned sizes when allocations depend on those parameters is unresolved.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:48:authored:revision --></ins>

<a id="d3d12-video-extension-command-desc"></a>

### D3D12_VIDEO_EXTENSION_COMMAND_DESC

Describes a video extension command.

#### Declaration

```cpp
typedef struct D3D12_VIDEO_EXTENSION_COMMAND_DESC {
  UINT NodeMask;
  GUID CommandId;
} D3D12_VIDEO_EXTENSION_COMMAND_DESC;
```

#### Members

`NodeMask`

For single GPU operation, set this to zero. If there are multiple GPU nodes, set a bit to identify the node (the device's physical adapter) to which the <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:37:modified:revision -->video extension command object<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:37:modified:revision --></ins> applies. Each bit in the mask corresponds to a single node. Only 1 bit may be set.

`CommandId`

The unique identifier for the video extension command.

#### Behavior

Pass this structure to [ID3D12VideoDevice2::CreateVideoExtensionCommand](#videodevice2-createvideoextensioncommand) to create an instance of [ID3D12VideoExtensionCommand](#extension-objects).

<a id="d3d12-video-extension-command-parameter-stage"></a>

### D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE

Specifies the parameter stages for video extension commands.

#### Declaration

```cpp
typedef enum D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE {
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CREATION = 0,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_INITIALIZATION = 1,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_EXECUTION = 2,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CAPS_INPUT = 3,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CAPS_OUTPUT = 4,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_DEVICE_EXECUTE_INPUT = 5,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_DEVICE_EXECUTE_OUTPUT = 6
} D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE;
```

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CREATION` | The parameter stage is in video extension command creation. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_INITIALIZATION` | The parameter stage is in video extension command initialization. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_EXECUTION` | The parameter stage is in video extension command execution. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CAPS_INPUT` | The parameter stage is input parameters passed to capabilities queries. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_CAPS_OUTPUT` | The parameter stage is output parameters passed to capabilities queries. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_DEVICE_EXECUTE_INPUT` | The parameter stage is device execution input. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_DEVICE_EXECUTE_OUTPUT` | The parameter stage is device execution output. |

#### Behavior

Values from this enumeration are used when querying for video extension parameter information with calls to [ID3D12VideoDevice::CheckFeatureSupport](video-decode.md#video-check-feature-support) with the feature specified as [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETERS](#d3d12-feature-data-video-extension-command-parameters) or [D3D12_FEATURE_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT](#d3d12-feature-data-video-extension-command-parameter-count). The results of these parameter queries may be different for different parameter stages.

<a id="d3d12-video-extension-command-parameter-type"></a>

### D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE

Specifies the types of parameters for video extension commands.

#### Declaration

```cpp
typedef enum D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE {
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_UINT8 = 0,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_UINT16 = 1,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_UINT32 = 2,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_UINT64 = 3,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_SINT8 = 4,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_SINT16 = 5,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_SINT32 = 6,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_SINT64 = 7,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_FLOAT = 8,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_DOUBLE = 9,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_RESOURCE = 10
} D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE;
```

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_UINT8` | Unsigned 8-bit integer. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_UINT16` | Unsigned 16-bit integer. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_UINT32` | Unsigned 32-bit integer. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_UINT64` | Unsigned 64-bit integer. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_SINT8` | Signed 8-bit integer. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_SINT16` | Signed 16-bit integer. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_SINT32` | Signed 32-bit integer. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_SINT64` | Signed 64-bit integer. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_FLOAT` | IEEE 32-bit floating point number |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_DOUBLE` | IEEE 64-bit floating point number |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_RESOURCE` | <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:39:modified:revision -->An `ID3D12Resource*` at the API boundary<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:39:modified:revision --></ins>; see [resource parameters and states](#extension-resources). |

#### Behavior

Values from this enumeration are used by the [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO](#d3d12-video-extension-command-parameter-info) structure.

<a id="d3d12-video-extension-command-parameter-flags"></a>

### D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS

Specifies the usage of the associated video extension command parameter.

#### Declaration

```cpp
typedef enum D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS {
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_NONE = 0,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_READ = 0x1,
  D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_WRITE = 0x2
} D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS;
```

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_NONE` | None. Set for simple data type parameters. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_READ` | The resource parameter is read. This flag is for `ID3D12Resource` only and is not valid for simple data type parameters. |
| `D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_WRITE` | The resource parameter is written. This flag is for `ID3D12Resource` only and is not valid for simple data type parameters. |

#### Behavior

Values from this enumeration are used by the [D3D12_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO](#d3d12-video-extension-command-parameter-info) structure.

<a id="extension-driver"></a>

## Driver reference

<ins><!-- d3d12-review-inline:begin:video-extension:N-ddi:1:authored:migration-018e299b1f2d1061-0 -->Video feature `_0063_0` (15) supplies discovery, object lifecycle and GPU initialization/execution. `_0076_0` (17) adds device CPU execution. Both require at least `D3D12DDI_SUPPORTED_0043`.<!-- d3d12-review-inline:end:video-extension:N-ddi:1:authored:migration-018e299b1f2d1061-0 --></ins>

<ins><!-- d3d12-review-inline:begin:video-extension:N-ddi:2:authored:migration-d43dfb77e39aa43a-0 -->`D3D12DDI_TABLE_TYPE_0020_DEVICE_VIDEO` selects the device-video function
table. The DECODE, PROCESS and ENCODE command list table types are `D3D12DDI_TABLE_TYPE_0022_COMMAND_LIST_VIDEO_DECODE`
(12), `D3D12DDI_TABLE_TYPE_0022_COMMAND_LIST_VIDEO_PROCESS` (14) and
`D3D12DDI_TABLE_TYPE_0053_COMMAND_LIST_VIDEO_ENCODE` (21), respectively.
The extension's handle type is `D3D12DDI_HT_0061_VIDEO_EXTENSION_COMMAND`
(47).
Queue flags use `_0022_VIDEO_DECODE = 0x10`, `_0022_VIDEO_PROCESS = 0x20`
and `_0053_VIDEO_ENCODE = 0x40` in `D3D12DDI_COMMAND_QUEUE_FLAGS`.<!-- d3d12-review-inline:end:video-extension:N-ddi:2:authored:migration-d43dfb77e39aa43a-0 --></ins>

<a id="extension-ddi-associations"></a>

<a id="extension-callback-associations"></a>

### Extension DDI associations

<!-- d3d12-review-alert:begin:video-extension-commands:destination-20261218:50:authored:revision -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Current table | Extension member | DDI typedef | API operation |
> |---|---|---|---|
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_DECODE_0094` | `pfnInitializeVideoExtensionCommand` | `PFND3D12DDI_INITIALIZE_VIDEO_EXTENSION_COMMAND_0063` | [`ID3D12VideoDecodeCommandList2::InitializeExtensionCommand`](#videodecodecommandlist2-initializeextensioncommand) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_DECODE_0094` | `pfnExecuteVideoExtensionCommand` | `PFND3D12DDI_EXECUTE_VIDEO_EXTENSION_COMMAND_0063` | [`ID3D12VideoDecodeCommandList2::ExecuteExtensionCommand`](#videodecodecommandlist2-executeextensioncommand) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_ENCODE_0103` | `pfnInitializeVideoExtensionCommand` | `PFND3D12DDI_INITIALIZE_VIDEO_EXTENSION_COMMAND_0063` | [`ID3D12VideoEncodeCommandList1::InitializeExtensionCommand`](#videoencodecommandlist1-initializeextensioncommand) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_ENCODE_0103` | `pfnExecuteVideoExtensionCommand` | `PFND3D12DDI_EXECUTE_VIDEO_EXTENSION_COMMAND_0063` | [`ID3D12VideoEncodeCommandList1::ExecuteExtensionCommand`](#videoencodecommandlist1-executeextensioncommand) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_PROCESS_0106` | `pfnInitializeVideoExtensionCommand` | `PFND3D12DDI_INITIALIZE_VIDEO_EXTENSION_COMMAND_0063` | [`ID3D12VideoProcessCommandList2::InitializeExtensionCommand`](#videoprocesscommandlist2-initializeextensioncommand) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_PROCESS_0106` | `pfnExecuteVideoExtensionCommand` | `PFND3D12DDI_EXECUTE_VIDEO_EXTENSION_COMMAND_0063` | [`ID3D12VideoProcessCommandList2::ExecuteExtensionCommand`](#videoprocesscommandlist2-executeextensioncommand) |
> | `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnCalcPrivateVideoExtensionCommandSize` | `PFND3D12DDI_CALCPRIVATEVIDEOEXTENSIONCOMMANDSIZE_0061` | Private object size for [`CreateVideoExtensionCommand`](#videodevice2-createvideoextensioncommand) |
> | `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnCreateVideoExtensionCommand` | `PFND3D12DDI_CREATEVIDEOEXTENSIONCOMMAND_0063` | [`ID3D12VideoDevice2::CreateVideoExtensionCommand`](#videodevice2-createvideoextensioncommand) |
> | `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnDestroyVideoExtensionCommand` | `PFND3D12DDI_DESTROYVIDEOEXTENSIONCOMMAND_0063` | Driver object destruction |
> | `D3D12DDI_DEVICE_FUNCS_VIDEO_0110` | `pfnExecuteDeviceVideoExtensionCommand` | `PFND3D12DDI_EXECUTEDEVICEVIDEOEXTENSIONCOMMAND_0076` | [`ID3D12VideoDevice2::ExecuteExtensionCommand`](#videodevice2-executeextensioncommand) |

<!-- d3d12-review-alert:end:video-extension-commands:destination-20261218:50:authored:revision -->

<a id="extension-ddi-capabilities"></a>

### Driver capability requests

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:49:modified:revision -->For the six extension queries, [`D3D12DDIARG_VIDEO_GETCAPS_0020`](video-decode.md#ddi-capability-payloads) identifies the payload in `pData`. `DataSize` is the size of that payload, not a nested array or blob size.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:49:modified:revision --></ins>

<!-- d3d12-review-alert:begin:video-extension:N-ddi-capabilities:1:authored:migration-f35b86df53b0a961-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | API feature suffix after `D3D12_FEATURE_VIDEO_` | Driver case suffix after `D3D12DDICAPS_TYPE_VIDEO_0063_` | Value | `pData` payload (`DataSize = sizeof(payload)`) | Input fields | Output fields |
> |---|---|---|---|---|---|
> | `EXTENSION_COMMAND_COUNT` | `EXTENSION_COMMAND_COUNT` | 22 | `D3D12DDI_VIDEO_EXTENSION_COMMAND_COUNT_DATA_0063` | `NodeIndex` | `CommandCount` |
> | `EXTENSION_COMMANDS` | `EXTENSION_COMMANDS` | 23 | `D3D12DDI_VIDEO_EXTENSION_COMMANDS_DATA_0063` | `NodeIndex`, `CommandCount`, `pCommandInfos` storage | `pCommandInfos` elements |
> | `EXTENSION_COMMAND_PARAMETER_COUNT` | `EXTENSION_COMMAND_PARAMETER_COUNT` | 24 | `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT_DATA_0063` | `CommandId`, `Stage` | `ParameterCount`, `ParameterPacking` |
> | `EXTENSION_COMMAND_PARAMETERS` | `EXTENSION_COMMAND_PARAMETERS` | 25 | `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETERS_DATA_0063` | `CommandId`, `Stage`, `ParameterCount`, `pParameterInfos` storage | `pParameterInfos` elements |
> | `EXTENSION_COMMAND_SUPPORT` | `EXTENSION_COMMAND_CAPS` | 26 | `D3D12DDI_VIDEO_EXTENSION_COMMAND_CAPS_DATA_0063` | `NodeIndex`, `CommandId`, `pInputData`, `InputDataSizeInBytes`, output allocation and `OutputDataSizeInBytes` | `pOutputData` bytes |
> | `EXTENSION_COMMAND_SIZE` | `EXTENSION_COMMAND_SIZE` | 27 | `D3D12DDI_VIDEO_EXTENSION_COMMAND_SIZE_DATA_0063` | `NodeIndex`, `CommandId`, `pCreationParameters`, `CreationParametersSizeInBytes` | `MemoryPoolL0Size`, `MemoryPoolL1Size` |

<!-- d3d12-review-alert:end:video-extension:N-ddi-capabilities:1:authored:migration-f35b86df53b0a961-0 -->

<a id="extension-ddi-declarations"></a>

### Published declarations

<a id="extension-ddi-stages"></a>

#### Feature version, handle and stages

<a id="d3d12ddi-video-extension-command-parameter-stage-0063"></a>

```cpp
// Version: D3D12DDI_FEATURE_VERSION_VIDEO_0063
// Usermode DDI Min Version: D3D12DDI_SUPPORTED_0043

#define D3D12DDI_FEATURE_VERSION_VIDEO_0063_0 15u

// UMD handle types
D3D10DDI_H( D3D12DDI_HVIDEOEXTENSIONCOMMAND_0063 )

typedef enum D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063
{
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_CREATION = 0,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_INITIALIZATION = 1,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_EXECUTION = 2,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_CAPS_INPUT = 3,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_CAPS_OUTPUT = 4,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0076_DEVICE_EXECUTE_INPUT = 5,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0076_DEVICE_EXECUTE_OUTPUT = 6,
} D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063;
```

<a id="extension-ddi-parameter-types"></a>

#### Parameter types and usage flags

<a id="d3d12ddi-video-extension-command-parameter-flags-0063"></a>
<a id="d3d12ddi-video-extension-command-parameter-type-0063"></a>

```cpp
typedef enum D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063
{
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_UINT8 = 0,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_UINT16 = 1,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_UINT32 = 2,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_UINT64 = 3,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_SINT8 = 4,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_SINT16 = 5,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_SINT32 = 6,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_SINT64 = 7,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_FLOAT = 8,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_DOUBLE = 9,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_RESOURCE = 10,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_MAX_VALID,
} D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063;

typedef enum D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS_0063
{
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_NONE = 0x00000000,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_READ = 0x00000001,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_WRITE = 0x00000002,
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_MASK = D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_READ | D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_WRITE,
} D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS_0063;
DEFINE_ENUM_FLAG_OPERATORS( D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS_0063 )
```

<a id="extension-ddi-command-enumeration"></a>

#### Command enumeration

<a id="d3d12ddi-video-extension-command-count-data-0063"></a>

```cpp
// D3D12DDICAPS_TYPE_VIDEO_0063_EXTENSION_COMMAND_COUNT
typedef struct D3D12DDI_VIDEO_EXTENSION_COMMAND_COUNT_DATA_0063
{
    UINT NodeIndex;        // in
    UINT CommandCount;    // out
} D3D12DDI_VIDEO_EXTENSION_COMMAND_COUNT_DATA_0063;

typedef struct D3D12DDI_VIDEO_EXTENSION_COMMAND_INFO_0063
{
    GUID CommandId;
    LPCWSTR Name;
    D3D12DDI_COMMAND_QUEUE_FLAGS CommandQueueFlags;
} D3D12DDI_VIDEO_EXTENSION_COMMAND_INFO_0063;


// D3D12DDICAPS_TYPE_VIDEO_0063_EXTENSION_COMMANDS
typedef struct D3D12DDI_VIDEO_EXTENSION_COMMANDS_DATA_0063
{
    UINT NodeIndex; // input
    UINT CommandCount; // input
    _Field_size_full_(CommandCount) D3D12DDI_VIDEO_EXTENSION_COMMAND_INFO_0063* pCommandInfos; // Output, allocated by runtime.
} D3D12DDI_VIDEO_EXTENSION_COMMANDS_DATA_0063;
```

<a id="extension-ddi-parameter-enumeration"></a>

#### Parameter enumeration

```cpp
typedef struct D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO_0063
{
    LPCWSTR Name;
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063 Type;
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS_0063 Flags;
} D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO_0063;
```

<a id="d3d12ddi-video-extension-command-parameter-count-data-0063"></a>

```cpp
// D3D12DDICAPS_TYPE_VIDEO_0063_EXTENSION_COMMAND_PARAMETER_COUNT
typedef struct D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT_DATA_0063
{
    GUID CommandId;                                                 // input
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063 Stage;    // input
    UINT ParameterCount;                                            // output
    UINT ParameterPacking;                                          // output
} D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT_DATA_0063;

// D3D12DDICAPS_TYPE_VIDEO_0063_EXTENSION_COMMAND_PARAMETERS
typedef struct D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETERS_DATA_0063
{
    GUID CommandId;                                                                                             // input
    D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063 Stage;                                                // input
    UINT ParameterCount;                                                                                        // input
    _Field_size_full_(ParameterCount) D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO_0063* pParameterInfos;    // output
} D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETERS_DATA_0063;
```

<a id="extension-ddi-support-size"></a>

#### Support and residency size payloads

```cpp
// D3D12DDICAPS_TYPE_VIDEO_0063_EXTENSION_COMMAND_CAPS
typedef struct D3D12DDI_VIDEO_EXTENSION_COMMAND_CAPS_DATA_0063
{
    UINT NodeIndex;
    GUID CommandId;
    _Field_size_bytes_full_opt_(InputDataSizeInBytes) const void *pInputData;
    SIZE_T InputDataSizeInBytes;
    _Field_size_bytes_full_(OutputDataSizeInBytes) void *pOutputData;
    SIZE_T OutputDataSizeInBytes;
} D3D12DDI_VIDEO_EXTENSION_COMMAND_CAPS_DATA_0063;

// D3D12DDICAPS_TYPE_VIDEO_0063_EXTENSION_COMMAND_SIZE
typedef struct D3D12DDI_VIDEO_EXTENSION_COMMAND_SIZE_DATA_0063
{
    UINT NodeIndex;                                                                                     // input
    GUID CommandId;                                                                                     // input
    _Field_size_bytes_full_(CreationParametersDataSizeInBytes) CONST void *pCreationParameters;         // input
    SIZE_T CreationParametersSizeInBytes;                                                               // input
    UINT64 MemoryPoolL0Size;                                                                            // output
    UINT64 MemoryPoolL1Size;                                                                            // output
} D3D12DDI_VIDEO_EXTENSION_COMMAND_SIZE_DATA_0063;
```

<a id="extension-ddi-object-callbacks"></a>

#### Object creation and destruction

<a id="d3d12ddiarg-create-video-extension-command-0063"></a>

```cpp
typedef struct D3D12DDIARG_CREATE_VIDEO_EXTENSION_COMMAND_0063
{
    UINT NodeMask;
    GUID CommandId;
    CONST void* pCreationParameters;
    SIZE_T CreationParametersDataSizeInBytes;
    D3D12DDI_HPROTECTEDRESOURCESESSION_0030 hDrvProtectedResourceSession;
} D3D12DDIARG_CREATE_VIDEO_EXTENSION_COMMAND_0063;

typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEVIDEOEXTENSIONCOMMANDSIZE_0061 )(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_CREATE_VIDEO_EXTENSION_COMMAND_0063* pArgs);

typedef HRESULT(APIENTRY* PFND3D12DDI_CREATEVIDEOEXTENSIONCOMMAND_0063) (
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_CREATE_VIDEO_EXTENSION_COMMAND_0063* pArgs,
    D3D12DDI_HVIDEOEXTENSIONCOMMAND_0063 hDrvVideoExtensionCommand);

typedef VOID(APIENTRY* PFND3D12DDI_DESTROYVIDEOEXTENSIONCOMMAND_0063) (
    D3D12DDI_HDEVICE hDrvDevice,
    D3D12DDI_HVIDEOEXTENSIONCOMMAND_0063 hDrvVideoExtensionCommand);
```

<a id="extension-ddi-gpu-callbacks"></a>

<a id="gpu-recording-callbacks"></a>

#### GPU recording DDIs

<ins><!-- d3d12-review-inline:begin:video-extension:N-ddi:0:authored:migration-ca82eaa8e2d6b100-0 -->The GPU extension DDIs return HRESULT even though their API recording methods return void.<!-- d3d12-review-inline:end:video-extension:N-ddi:0:authored:migration-ca82eaa8e2d6b100-0 --></ins>

```cpp
typedef HRESULT(APIENTRY* PFND3D12DDI_INITIALIZE_VIDEO_EXTENSION_COMMAND_0063)(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    D3D12DDI_HVIDEOEXTENSIONCOMMAND_0063 hDrvVideoExtensionCommand,
    _In_reads_bytes_(InitializationParametersSizeInBytes) CONST void *pInitializationParameters,
    _In_ SIZE_T InitializationParametersSizeInBytes);

typedef HRESULT(APIENTRY* PFND3D12DDI_EXECUTE_VIDEO_EXTENSION_COMMAND_0063)(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    D3D12DDI_HVIDEOEXTENSIONCOMMAND_0063 hDrvVideoExtensionCommand,
    _In_reads_bytes_ (ExecutionParametersSizeInBytes) CONST void *pExecutionParameters,
    _In_ SIZE_T ExecutionParametersSizeInBytes);
```

<a id="extension-ddi-cpu-callback"></a>

<a id="cpu-execution-callback"></a>

#### CPU execution DDI

```cpp
// D3D12 Extended Feature Video
// Version: D3D12DDI_FEATURE_VERSION_VIDEO_0076_0
// Usermode DDI Min Version: D3D12DDI_SUPPORTED_0043

#define D3D12DDI_FEATURE_VERSION_VIDEO_0076_0 17u

typedef HRESULT(APIENTRY* PFND3D12DDI_EXECUTEDEVICEVIDEOEXTENSIONCOMMAND_0076)(
    D3D12DDI_HDEVICE hDrvDevice,
    D3D12DDI_HVIDEOEXTENSIONCOMMAND_0063 hDrvVideoExtensionCommand,
    _In_reads_bytes_ (ExecutionParametersSizeInBytes) CONST void *pExecutionParameters,
    _In_ SIZE_T ExecutionParametersSizeInBytes,
    _Out_writes_bytes_(OutputDataSizeInBytes) void *pOutputData,
    SIZE_T OutputDataSizeInBytes);
```

<a id="extension-ddi-behavior"></a>

### Driver behavior and payload responsibilities

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_COUNT_DATA_0063

Retrieves the number of supported video extension commands.

##### Members

`NodeIndex`

[in] <ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_count_data_0063:3 -->Zero-based physical node index, not a bit mask.<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_count_data_0063:3 --></ins>

`CommandCount`

[out] The number of video extension commands supported.

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_INFO_0063

Describes an extension.

##### Members

`CommandId`

The unique identifier for the video extension command.

`Name`

Pointer to a wide string<ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_info_0063:5:modified:source-d1184def547dbcaf-0-0 --> that the<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_info_0063:5:modified:source-d1184def547dbcaf-0-0 --></ins> driver allocates and <ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_info_0063:5:modified:source-d1184def547dbcaf-0-1 -->keeps<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_info_0063:5:modified:source-d1184def547dbcaf-0-1 --></ins> for the lifetime of the device.

`CommandQueueFlags`

Indicates the Video Command Queue that the video extension targets. Only one of the following bits may be set:

- `D3D12DDI_COMMAND_QUEUE_FLAG_0022_VIDEO_DECODE`
- `D3D12DDI_COMMAND_QUEUE_FLAG_0022_VIDEO_PROCESS`
- `D3D12DDI_COMMAND_QUEUE_FLAG_0053_VIDEO_ENCODE`

#### D3D12DDI_VIDEO_EXTENSION_COMMANDS_DATA_0063

Retrieves the array of video extension command info for <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:45:modified:revision -->a node<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:45:modified:revision --></ins>.

##### Members

`NodeIndex`

[in] <ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_commands_data_0063:3 -->Zero-based physical node index, not a bit mask.<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_commands_data_0063:3 --></ins>

`CommandCount`

[in] The number of video extension commands supported. This count must match the `CommandCount` returned by [D3D12DDI_VIDEO_EXTENSION_COMMAND_COUNT_DATA_0063](#d3d12ddi-video-extension-command-count-data-0063).

`pCommandInfos`

[out] An array allocated by the runtime for the driver to fill with command info. `CommandCount` indicates the number of array elements.

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_COUNT_DATA_0063

Retrieves the number of parameters for a parameter stage.

##### Members

`CommandId`

[in] The unique identifier for the video extension command.

`Stage`

[in] The parameter stage to query.

`ParameterCount`

[out] The number of parameters in the stage parameter structure.

`ParameterPacking`

[out] Indicates struct member packing.

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_INFO_0063

<ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_parameter_info_0063:0 -->Describes a video extension command parameter.<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_parameter_info_0063:0 --></ins>

##### Members

`Name`

Pointer to a wide string name of the parameter. The driver allocates <ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_parameter_info_0063:3:modified:source-43ae22ccdea4b98e-0-0 -->the string and keeps it<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_parameter_info_0063:3:modified:source-43ae22ccdea4b98e-0-0 --></ins> for the lifetime of the device.

`Type`

The parameter type. See [D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE](#d3d12ddi-video-extension-command-parameter-type-0063).

`Flags`

Parameter flags. See [D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS](#d3d12ddi-video-extension-command-parameter-flags-0063).

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETERS_DATA_0063

Retrieves the array of parameter info for a parameter stage.

##### Members

`CommandId`

[in] The unique identifier for the video extension command.

`Stage`

[in] The parameter stage to query.

`ParameterCount`

[in] This must match the `ParameterCount` returned by the [<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:57:modified:revision -->D3D12DDICAPS_TYPE_VIDEO_0063_EXTENSION_COMMAND_PARAMETER_COUNT<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:57:modified:revision --></ins>](#d3d12ddi-video-extension-command-parameter-count-data-0063) query.

`pParameterInfos`

[out] An array allocated by the runtime for the driver to fill with parameter info. `ParameterCount` indicates the number of array elements.

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_CAPS_DATA_0063

Input and output structures are defined by the particular video command extension. These structures may only be used for querying capabilities and only support <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:43:modified:revision -->plain old data<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:43:modified:revision --></ins> (POD) data types.

##### Members

`NodeIndex`

[in] <ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_caps_data_0063:3 -->Zero-based physical node index, not a bit mask.<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_caps_data_0063:3 --></ins>

`CommandId`

[in] The unique identifier for the video extension command.

`pInputData`

[in, <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:51:authored:revision -->optional<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:51:authored:revision --></ins>] Input data for the capability query allocated by the caller with a size of `InputDataSizeInBytes`. This struct is enumerable as the `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_CAPS_INPUT` parameter stage of the [D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063](#d3d12ddi-video-extension-command-parameter-stage-0063) enumeration.

`InputDataSizeInBytes`

[in] The byte size of the input data allocation.

`pOutputData`

[out] Output data for the capability query allocated by the caller with a size of `OutputDataSizeInBytes`. This struct is enumerable as the `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_CAPS_OUTPUT` parameter stage of the [D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063](#d3d12ddi-video-extension-command-parameter-stage-0063) enumeration.

<ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_caps_data_0063:12:modified:source-cdc5a61cc29aa1d2-0-0 -->`OutputDataSizeInBytes`<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_caps_data_0063:12:modified:source-cdc5a61cc29aa1d2-0-0 --></ins>

[in] The byte size of the output data allocation.

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_SIZE_DATA_0063

Queries the residency size information for a video extension command.

##### Members

`NodeIndex`

[in] <ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:3 -->Zero-based physical node index, not a bit mask.<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:3 --></ins>

`CommandId`

[in] The unique identifier for the video extension command.

`pCreationParameters`

[in] Pointer to the <ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:7:modified:source-c56519914730273f-0-0 -->creation parameters structure, matching the CREATION stage<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:7:modified:source-c56519914730273f-0-0 --></ins>.

`CreationParametersSizeInBytes`

[in] The size of the <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:46:modified:revision -->creation<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:46:modified:revision --></ins> parameters structure in bytes.

`MemoryPoolL0Size`

[out] <ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:11 -->Allocation size in L0; see the [API size payload](#d3d12-feature-data-video-extension-command-size) and [residency size qualification](#extension-qualifications).<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:11 --></ins>

`MemoryPoolL1Size`

[out] <ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:13 -->Allocation size in L1; see the [API size payload](#d3d12-feature-data-video-extension-command-size) and [residency size qualification](#extension-qualifications).<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:13 --></ins>

##### Behavior

<ins><!-- d3d12-review-inline:begin:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:15 -->Drivers must support `pfnMakeResident` and `pfnEvict` with `D3D12DDI_HVIDEOEXTENSIONCOMMAND_0063`.<!-- d3d12-review-inline:end:video-extension:D-ns-d3d12umddi-d3d12ddi_video_extension_command_size_data_0063:15 --></ins>

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063

`D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063` specifies the parameter stages for video extension commands.

##### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_CREATION` | The parameter stage is in video extension command creation. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_INITIALIZATION` | The parameter stage is in video extension command initialization. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_EXECUTION` | The parameter stage is in video extension command execution. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_CAPS_INPUT` | The parameter stage is input parameters passed to capabilities queries. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_CAPS_OUTPUT` | The parameter stage is output parameters passed to capabilities queries. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0076_DEVICE_EXECUTE_INPUT` | The parameter stage is device execution input. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0076_DEVICE_EXECUTE_OUTPUT` | The parameter stage is <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:40:modified:revision -->device execution output<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:40:modified:revision --></ins>. |

##### Behavior

Video Extensions support different parameterization at creation, initialization, and execution. Values from this enumeration are used when querying for video extension parameter information.

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063

Parameter types are used to enumerate the members of each parameter stage parameter structure. <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:52:modified:revision -->The supported types are fixed.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:52:modified:revision --></ins>

##### Constants

| Constant | Meaning |
|---|---|
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_UINT8` | Unsigned 8-bit integer. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_UINT16` | Unsigned 16-bit integer. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_UINT32` | Unsigned 32-bit integer. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_UINT64` | Unsigned 64-bit integer. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_SINT8` | Signed 8-bit integer. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_SINT16` | Signed 16-bit integer. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_SINT32` | Signed 32-bit integer. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_SINT64` | Signed 64-bit integer. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_FLOAT` | IEEE 32-bit floating point number. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_DOUBLE` | IEEE <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:41:modified:revision -->64-bit floating<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:41:modified:revision --></ins> point number. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_RESOURCE` | A `D3D12DDI_HRESOURCE` handle. See the resource state table below. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_TYPE_0063_MAX_VALID` | <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:42:modified:revision -->One past the last supported parameter type; a sentinel, not a parameter type.<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:42:modified:revision --></ins> |

##### Behavior

<ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:53:modified:revision -->The following driver states correspond to the [application’s resource transitions](#extension-resources) for GPU `RESOURCE` parameters:<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:53:modified:revision --></ins>

| Command queue family | Read | Write |
| --- | --- | --- |
| `D3D12DDI_COMMAND_QUEUE_FLAG_0022_VIDEO_DECODE` | `D3D12DDI_RESOURCE_STATE_0020_VIDEO_DECODE_READ` | `D3D12DDI_RESOURCE_STATE_0020_VIDEO_DECODE_WRITE` |
| `D3D12DDI_COMMAND_QUEUE_FLAG_0022_VIDEO_PROCESS` | `D3D12DDI_RESOURCE_STATE_0020_VIDEO_PROCESS_READ` | `D3D12DDI_RESOURCE_STATE_0020_VIDEO_PROCESS_WRITE` |
| `D3D12DDI_COMMAND_QUEUE_FLAG_0053_VIDEO_ENCODE` | `D3D12DDI_RESOURCE_STATE_0060_VIDEO_ENCODE_READ` | `D3D12DDI_RESOURCE_STATE_0060_VIDEO_ENCODE_WRITE` |

#### D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAGS_0063

Video Extensions must specify a command parameter flag.

##### Constants

| Constant | Meaning |
|---|---|
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_NONE` | Set for <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:44:modified:revision -->plain old data<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:44:modified:revision --></ins> (POD) parameters. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_READ` | Indicates that a GPU resource is read. Not valid for POD parameters. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_WRITE` | Indicates that a GPU resource is written. Not valid for POD parameters. |
| `D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_FLAG_0063_MASK` | Indicates read/write. |

#### PFND3D12DDI_CALCPRIVATEVIDEOEXTENSIONCOMMANDSIZE_0061

<ins><!-- d3d12-review-inline:begin:video-extension:D-nc-d3d12umddi-pfnd3d12ddi_calcprivatevideoextensioncommandsize_0061:0 -->Returns the driver object size for the video extension command. D3D12 runtime allocates space for this driver object. On creation, the driver places the object into the allocation that was provided by the runtime.<!-- d3d12-review-inline:end:video-extension:D-nc-d3d12umddi-pfnd3d12ddi_calcprivatevideoextensioncommandsize_0061:0 --></ins>

##### Parameters

`hDrvDevice`

Handle for the D3D12 device.

`pArgs`

Pointer to a [D3D12DDIARG_CREATE_VIDEO_EXTENSION_COMMAND_0063](#d3d12ddiarg-create-video-extension-command-0063) structure.

#### PFND3D12DDI_CREATEVIDEOEXTENSIONCOMMAND_0063

Creates a video extension command. All significant internal resource allocations used by the extension command should be created during video extension creation.

##### Parameters

`hDrvDevice`

Handle for the D3D12 device.

`pArgs`

Pointer to a [D3D12DDIARG_CREATE_VIDEO_EXTENSION_COMMAND_0063](#d3d12ddiarg-create-video-extension-command-0063) structure that contains arguments.

`hDrvVideoExtensionCommand`

A handle to a video extension command `D3D12DDI_HVIDEOEXTENSIONCOMMAND_0063`.

#### PFND3D12DDI_DESTROYVIDEOEXTENSIONCOMMAND_0063

Destroys the video extension command.

##### Parameters

`hDrvDevice`

Handle for the D3D12 device.

`hDrvVideoExtensionCommand`

Handle to the `D3D12DDI_HVIDEOEXTENSIONCOMMAND_0063` to be destroyed.

##### Return values

None

#### PFND3D12DDI_INITIALIZE_VIDEO_EXTENSION_COMMAND_0063

##### Return values

The following error codes are allowed:

| Return value | Description |
| --- | --- |
| `S_OK` | Initialization succeeded. |
| `D3DDDIERR_APPLICATIONERROR` | The caller has attempted to initialize the command incorrectly. For example, provided an invalid argument. This error puts the command list in error and an error code is returned from the Close method on the API command list. |
| `D3DDDIERR_DEVICEREMOVED` | Cannot initialize the command because the device is in a device removed state. If the runtime has not already realized that the device was removed, this will set the device and command list in error. |

#### PFND3D12DDI_EXECUTE_VIDEO_EXTENSION_COMMAND_0063

##### Return values

The following error codes are allowed:

| Return value | Description |
| --- | --- |
| `S_OK` | <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:54:modified:revision -->Execution<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:54:modified:revision --></ins> succeeded. |
| `D3DDDIERR_APPLICATIONERROR` | The caller has attempted to <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:55:modified:revision -->execute<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:55:modified:revision --></ins> the command incorrectly. For example, provided an invalid argument. This error puts the command list in error and an error code is returned from the Close method on the API command list. |
| `D3DDDIERR_DEVICEREMOVED` | Cannot <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:56:modified:revision -->execute<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:56:modified:revision --></ins> the command because the device is in a device removed state. If the runtime has not already realized that the device was removed, this will set the device and command list in error. |

#### D3D12DDIARG_CREATE_VIDEO_EXTENSION_COMMAND_0063

Contains arguments used to create a video extension command.

##### Members

`NodeMask`

[in] For single GPU operation, set this to zero. If there are multiple GPU nodes, set a bit to identify the node (the device's physical adapter) to which the <ins><!-- d3d12-review-inline:begin:video-extension-commands:destination-20261218:38:modified:revision -->video extension command object<!-- d3d12-review-inline:end:video-extension-commands:destination-20261218:38:modified:revision --></ins> applies. Each bit in the mask corresponds to a single node. Only 1 bit may be set.

`CommandId`

[in] The unique identifier for the video extension command.

`pCreationParameters`

[in] Pointer to the creation parameters structure. Parameters for this structure must match the parameter enumeration for [D3D12DDI_VIDEO_EXTENSION_COMMAND_PARAMETER_STAGE_0063_CREATION](#d3d12ddi-video-extension-command-parameter-stage-0063).

`CreationParametersDataSizeInBytes`

The size of the creation parameters structure in bytes.

`hDrvProtectedResourceSession`

Handle to the `D3D12DDI_HPROTECTEDRESOURCESESSION_0030`.
