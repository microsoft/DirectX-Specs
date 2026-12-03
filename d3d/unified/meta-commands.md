<a id="meta-commands"></a>

# Meta commands

<ins><!-- d3d12-review-inline:begin:meta-command:P-overview:0:modified:migration-94c042c41c55986c-0 -->A meta command is a D3D12 object representing an algorithm that is accelerated by independent hardware vendors (IHVs). It's an opaque reference to a command generator that is implemented by the driver.<!-- d3d12-review-inline:end:meta-command:P-overview:0:modified:migration-94c042c41c55986c-0 --></ins>

A meta command can encapsulate a set of pipeline state objects (PSOs), bindings, intermediate resource states, and Draw/Dispatch calls. You can think of the signature of a meta command as being similar to a C-style function, with multiple in/out parameters, and no return value.

<ins><!-- d3d12-review-inline:begin:meta-command:N-availability:0:authored:migration-1a2f07bbba7e741f-0 -->`ID3D12MetaCommand` is a pageable device object.<!-- d3d12-review-inline:end:meta-command:N-availability:0:authored:migration-1a2f07bbba7e741f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-availability:1:authored:migration-7fe2fbe580b17e9b-0 -->An enumerated `Id` identifies an algorithm that the driver makes available on the device. Enumeration reports that availability, and no feature level guarantees it. Each driver supplies its own implementation of the algorithm. The algorithm's definition supplies the meanings of its parameters. Meta command reflection reports the available commands and their parameter types and layout, but it does not standardize a catalog of algorithms.<!-- d3d12-review-inline:end:meta-command:N-availability:1:authored:migration-7fe2fbe580b17e9b-0 --></ins>

<a id="approved-meta-commands"></a>

The runtime <ins><!-- d3d12-review-inline:begin:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-0 -->validates<!-- d3d12-review-inline:end:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-0 --></ins> the meta-command <ins><!-- d3d12-review-inline:begin:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-1 -->GUID against<!-- d3d12-review-inline:end:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-1 --></ins> an approved list. This check can only be bypassed in developer mode. <ins><!-- d3d12-review-inline:begin:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-2 -->Outside developer mode,<!-- d3d12-review-inline:end:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-2 --></ins> only predefined meta-commands are allowed.

<a id="parameter-layout"></a>

## Reflection and parameter layout

<a id="d3d12_meta_command_parameter_stage"></a>

### D3D12_META_COMMAND_PARAMETER_STAGE

```cpp
typedef enum D3D12_META_COMMAND_PARAMETER_STAGE
{
    D3D12_META_COMMAND_PARAMETER_STAGE_CREATION = 0,
    D3D12_META_COMMAND_PARAMETER_STAGE_INITIALIZATION = 1,
    D3D12_META_COMMAND_PARAMETER_STAGE_EXECUTION = 2,
} D3D12_META_COMMAND_PARAMETER_STAGE;
```

<!-- d3d12-review-alert:begin:meta-command:P-stage:0:modified:migration-e67c95920cfbd62a-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Constant | Meaning |
> | --- | --- |
> | `D3D12_META_COMMAND_PARAMETER_STAGE_CREATION` | Specifies that the parameter is used at the meta command creation stage. |
> | `D3D12_META_COMMAND_PARAMETER_STAGE_INITIALIZATION` | Specifies that the parameter is used at the meta command initialization stage. |
> | `D3D12_META_COMMAND_PARAMETER_STAGE_EXECUTION` | Specifies that the parameter is used at the meta command execution stage. |

<!-- d3d12-review-alert:end:meta-command:P-stage:0:modified:migration-e67c95920cfbd62a-0 -->

<a id="d3d12_meta_command_parameter_type"></a>

### D3D12_META_COMMAND_PARAMETER_TYPE

```cpp
typedef enum D3D12_META_COMMAND_PARAMETER_TYPE
{
    D3D12_META_COMMAND_PARAMETER_TYPE_FLOAT = 0,
    D3D12_META_COMMAND_PARAMETER_TYPE_UINT64 = 1,
    D3D12_META_COMMAND_PARAMETER_TYPE_GPU_VIRTUAL_ADDRESS = 2,
    D3D12_META_COMMAND_PARAMETER_TYPE_CPU_DESCRIPTOR_HANDLE_HEAP_TYPE_CBV_SRV_UAV = 3,
    D3D12_META_COMMAND_PARAMETER_TYPE_GPU_DESCRIPTOR_HANDLE_HEAP_TYPE_CBV_SRV_UAV = 4,
} D3D12_META_COMMAND_PARAMETER_TYPE;
```

<!-- d3d12-review-alert:begin:meta-command:P-type:0:modified:migration-35da7a626ec94056-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Constant | Meaning |
> | --- | --- |
> | `D3D12_META_COMMAND_PARAMETER_TYPE_FLOAT` | Specifies that the parameter is of type [FLOAT](https://learn.microsoft.com/en-us/windows/desktop/WinProg/windows-data-types). |
> | `D3D12_META_COMMAND_PARAMETER_TYPE_UINT64` | Specifies that the parameter is of type [UINT64](https://learn.microsoft.com/en-us/windows/desktop/WinProg/windows-data-types). |
> | `D3D12_META_COMMAND_PARAMETER_TYPE_GPU_VIRTUAL_ADDRESS` | Specifies that the parameter is a GPU virtual address. |
> | `D3D12_META_COMMAND_PARAMETER_TYPE_CPU_DESCRIPTOR_HANDLE_HEAP_TYPE_CBV_SRV_UAV` | Specifies that the parameter is a CPU descriptor handle to a heap containing either constant buffer views, shader resource views, or unordered access views. |
> | `D3D12_META_COMMAND_PARAMETER_TYPE_GPU_DESCRIPTOR_HANDLE_HEAP_TYPE_CBV_SRV_UAV` | Specifies that the parameter is a GPU descriptor handle to a heap containing either constant buffer views, shader resource views, or unordered access views. |

<!-- d3d12-review-alert:end:meta-command:P-type:0:modified:migration-35da7a626ec94056-0 -->

<a id="d3d12_meta_command_parameter_flags"></a>

### D3D12_META_COMMAND_PARAMETER_FLAGS

```cpp
typedef enum D3D12_META_COMMAND_PARAMETER_FLAGS
{
    D3D12_META_COMMAND_PARAMETER_FLAG_INPUT = 0x00000001,
    D3D12_META_COMMAND_PARAMETER_FLAG_OUTPUT = 0x00000002
} D3D12_META_COMMAND_PARAMETER_FLAGS;
```

Defines constants that specify the flags for a parameter to a meta command. Values can be bitwise OR'd together.

<!-- d3d12-review-alert:begin:meta-command:P-flags:0:modified:migration-3612eaf562e17ee0-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Constant | Meaning |
> | --- | --- |
> | `D3D12_META_COMMAND_PARAMETER_FLAG_INPUT` | Specifies that the parameter is an input resource. |
> | `D3D12_META_COMMAND_PARAMETER_FLAG_OUTPUT` | Specifies that the parameter is an output resource. |

<!-- d3d12-review-alert:end:meta-command:P-flags:0:modified:migration-3612eaf562e17ee0-0 -->

<a id="d3d12_meta_command_parameter_desc"></a>

### D3D12_META_COMMAND_PARAMETER_DESC

```cpp
typedef struct D3D12_META_COMMAND_PARAMETER_DESC
{
    LPCWSTR Name;
    D3D12_META_COMMAND_PARAMETER_TYPE Type;
    D3D12_META_COMMAND_PARAMETER_FLAGS Flags;
    D3D12_RESOURCE_STATES RequiredResourceState;
    UINT StructureOffset;
} D3D12_META_COMMAND_PARAMETER_DESC;
```

`Name`

The parameter name.

`Type`

A [D3D12_META_COMMAND_PARAMETER_TYPE](#d3d12_meta_command_parameter_type) specifying the parameter type.

`Flags`

A [D3D12_META_COMMAND_PARAMETER_FLAGS](#d3d12_meta_command_parameter_flags) specifying the parameter flags.

`RequiredResourceState`

A [D3D12_RESOURCE_STATES](synchronization.md#d3d12-resource-states) specifying the expected state of a resource parameter.

`StructureOffset`

The 4-byte aligned offset for this parameter, within the structure containing the parameter values, which you pass when creating/initializing/executing the meta command, as appropriate.

The driver reports the list of parameters and their type and the runtime calculates a 4-byte aligned offset in a structure that <ins><!-- d3d12-review-inline:begin:meta-command:P-layout-responsibility:0:modified:opus-application-actor -->the application<!-- d3d12-review-inline:end:meta-command:P-layout-responsibility:0:modified:opus-application-actor --></ins> passes these parameters in.

<ins><!-- d3d12-review-inline:begin:meta-command:N-layout-use:0:authored:migration-2d0b0dad2486e889-0 -->The application must supply each stage's values at the returned `StructureOffset` positions in a block of the returned total byte size. The 4-byte offset alignment does not imply 8-byte alignment of a `UINT64`, GPU virtual address or descriptor handle parameter. A native C/C++ structure's padding is not a replacement for the reflected layout.<!-- d3d12-review-inline:end:meta-command:N-layout-use:0:authored:migration-2d0b0dad2486e889-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-layout-use:1:authored:migration-047a156f3cc89626-0 -->A parameter's input/output flags describe resource usage. A stage with parameters requires its parameter value block. A null parameter block pointer is paired with a zero byte size.<!-- d3d12-review-inline:end:meta-command:N-layout-use:1:authored:migration-047a156f3cc89626-0 --></ins>

<a id="d3d12_meta_command_desc"></a>

### D3D12_META_COMMAND_DESC

```cpp
typedef struct D3D12_META_COMMAND_DESC
{
    GUID Id;
    LPCWSTR Name;
    D3D12_GRAPHICS_STATES InitializationDirtyState;
    D3D12_GRAPHICS_STATES ExecutionDirtyState;
} D3D12_META_COMMAND_DESC;
```

`Id`

A [GUID](https://learn.microsoft.com/en-us/windows/win32/api/guiddef/ns-guiddef-guid) uniquely identifying the meta command.

`Name`

The meta command name.

<ins><!-- d3d12-review-inline:begin:meta-command:N-desc-state:0:authored:migration-a338b325ade16645-0 -->`InitializationDirtyState` and `ExecutionDirtyState` use [`D3D12_GRAPHICS_STATES`](#d3d12_graphics_states). See [meta command state effects](command-list-state.md#meta-commands) for reestablishing affected state.<!-- d3d12-review-inline:end:meta-command:N-desc-state:0:authored:migration-a338b325ade16645-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-reflection-storage:0:authored:migration-4c40407ed176f9ee-0 -->The application owns the descriptor array storage supplied to enumeration. Both command description `Name` strings and parameter description `Name` strings are borrowed device lifetime storage. The application must not free these strings.<!-- d3d12-review-inline:end:meta-command:N-reflection-storage:0:authored:migration-4c40407ed176f9ee-0 --></ins>

<a id="d3d12_graphics_states"></a>

### D3D12_GRAPHICS_STATES

```cpp
typedef enum D3D12_GRAPHICS_STATES
{
    D3D12_GRAPHICS_STATE_NONE = 0,
    D3D12_GRAPHICS_STATE_IA_VERTEX_BUFFERS = (1 << 0),
    D3D12_GRAPHICS_STATE_IA_INDEX_BUFFER = (1 << 1),
    D3D12_GRAPHICS_STATE_IA_PRIMITIVE_TOPOLOGY = (1 << 2),
    D3D12_GRAPHICS_STATE_DESCRIPTOR_HEAP = (1 << 3),
    D3D12_GRAPHICS_STATE_GRAPHICS_ROOT_SIGNATURE = (1 << 4),
    D3D12_GRAPHICS_STATE_COMPUTE_ROOT_SIGNATURE = (1 << 5),
    D3D12_GRAPHICS_STATE_RS_VIEWPORTS = (1 << 6),
    D3D12_GRAPHICS_STATE_RS_SCISSOR_RECTS = (1 << 7),
    D3D12_GRAPHICS_STATE_PREDICATION = (1 << 8),
    D3D12_GRAPHICS_STATE_OM_RENDER_TARGETS = (1 << 9),
    D3D12_GRAPHICS_STATE_OM_STENCIL_REF = (1 << 10),
    D3D12_GRAPHICS_STATE_OM_BLEND_FACTOR = (1 << 11),
    D3D12_GRAPHICS_STATE_PIPELINE_STATE = (1 << 12),
    D3D12_GRAPHICS_STATE_SO_TARGETS = (1 << 13),
    D3D12_GRAPHICS_STATE_OM_DEPTH_BOUNDS = (1 << 14),
    D3D12_GRAPHICS_STATE_SAMPLE_POSITIONS = (1 << 15),
    D3D12_GRAPHICS_STATE_VIEW_INSTANCE_MASK = (1 << 16),

} D3D12_GRAPHICS_STATES;
```

Defines flags that specify states related to a graphics command list. Values can be bitwise OR'd together.

<!-- d3d12-review-alert:begin:meta-command:P-states:0:modified:migration-8ed4213f47f1e273-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Constant | Meaning |
> | --- | --- |
> | `D3D12_GRAPHICS_STATE_NONE` | Specifies no state. |
> | `D3D12_GRAPHICS_STATE_IA_VERTEX_BUFFERS` | Specifies the state of the vertex buffer bindings on the input assembler stage. |
> | `D3D12_GRAPHICS_STATE_IA_INDEX_BUFFER` | Specifies the state of the index buffer binding on the input assembler stage. |
> | `D3D12_GRAPHICS_STATE_IA_PRIMITIVE_TOPOLOGY` | Specifies the state of the primitive topology value set on the input assembler stage. |
> | `D3D12_GRAPHICS_STATE_DESCRIPTOR_HEAP` | Specifies the state of the currently bound descriptor heaps. |
> | `D3D12_GRAPHICS_STATE_GRAPHICS_ROOT_SIGNATURE` | Specifies the state of the currently set graphics root signature. |
> | `D3D12_GRAPHICS_STATE_COMPUTE_ROOT_SIGNATURE` | Specifies the state of the currently set compute root signature. |
> | `D3D12_GRAPHICS_STATE_RS_VIEWPORTS` | Specifies the state of the viewports bound to the rasterizer stage. |
> | `D3D12_GRAPHICS_STATE_RS_SCISSOR_RECTS` | Specifies the state of the scissor rectangles bound to the rasterizer stage. |
> | `D3D12_GRAPHICS_STATE_PREDICATION` | Specifies the predicate state. |
> | `D3D12_GRAPHICS_STATE_OM_RENDER_TARGETS` | Specifies the state of the render targets bound to the output merger stage. |
> | `D3D12_GRAPHICS_STATE_OM_STENCIL_REF` | Specifies the state of the reference value for depth stencil tests set on the output merger stage. |
> | `D3D12_GRAPHICS_STATE_OM_BLEND_FACTOR` | Specifies the state of the blend factor set on the output merger stage. |
> | `D3D12_GRAPHICS_STATE_PIPELINE_STATE` | Specifies the state of the pipeline state object. |
> | `D3D12_GRAPHICS_STATE_SO_TARGETS` | Specifies the state of the buffer views bound to the stream output stage. |
> | `D3D12_GRAPHICS_STATE_OM_DEPTH_BOUNDS` | Specifies the state of the depth bounds set on the output merger stage. |
> | `D3D12_GRAPHICS_STATE_SAMPLE_POSITIONS` | Specifies the state of the sample positions. |
> | `D3D12_GRAPHICS_STATE_VIEW_INSTANCE_MASK` | Specifies the state of the view instances mask. |

<!-- d3d12-review-alert:end:meta-command:P-states:0:modified:migration-8ed4213f47f1e273-0 -->

<a id="discovery-and-creation"></a>

## Enumeration and creation

<a id="enumeratemetacommands"></a>

### ID3D12Device5::EnumerateMetaCommands

#### Declaration

```cpp
HRESULT EnumerateMetaCommands(
    UINT* pNumMetaCommands,
    D3D12_META_COMMAND_DESC* pDescs
);
```

#### Behavior

Queries reflection metadata about available meta commands.

<ins><!-- d3d12-review-inline:begin:meta-command:N-enumerate-capacity:0:authored:migration-f48953a59f259aa9-0 -->For a valid query, on entry `*pNumMetaCommands` is the capacity of the caller's descriptor array. On return, it is the total number of available commands, not the number copied. With a null `pDescs`, the input capacity is ignored and the method returns the full count and `S_OK` without writing descriptors.<!-- d3d12-review-inline:end:meta-command:N-enumerate-capacity:0:authored:migration-f48953a59f259aa9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-enumerate-capacity:1:authored:migration-feae02c16846126c-0 -->With a non-null `pDescs`, the method copies the first `min(capacity, total count)` descriptions. An insufficient capacity returns `DXGI_ERROR_MORE_DATA` after writing that prefix and the full count. A capacity at least as large as the total returns `S_OK`. An oversized capacity does not cause extra descriptors to be read or written. If no commands are available, the returned count is zero, no descriptors are written, and the method returns `S_OK`.<!-- d3d12-review-inline:end:meta-command:N-enumerate-capacity:1:authored:migration-feae02c16846126c-0 --></ins>

#### Parameters

`pNumMetaCommands`

<ins><!-- d3d12-review-inline:begin:meta-command:P-enumerate-parameters:1 -->A pointer to the array capacity on input and total available count on output. With a null *pDescs*, the input capacity is ignored.<!-- d3d12-review-inline:end:meta-command:P-enumerate-parameters:1 --></ins>

`pDescs`

An optional pointer to an array of [D3D12_META_COMMAND_DESC](#d3d12_meta_command_desc) containing the descriptions of the available meta commands. Pass `nullptr` to have the number of available meta commands returned in *pNumMetaCommands*.

#### Return values

If this method succeeds, it returns **S\_OK**. Otherwise, it returns an [HRESULT](devices-and-capabilities.md#api-result-codes) error code.

<a id="enumeratemetacommandparameters"></a>

### ID3D12Device5::EnumerateMetaCommandParameters

#### Declaration

```cpp
HRESULT EnumerateMetaCommandParameters(
    REFGUID CommandId,
    D3D12_META_COMMAND_PARAMETER_STAGE Stage,
    UINT* pTotalStructureSizeInBytes,
    UINT* pParameterCount,
    D3D12_META_COMMAND_PARAMETER_DESC* pParameterDescs
);
```

#### Behavior

Queries reflection metadata about the parameters of the specified meta command.

<ins><!-- d3d12-review-inline:begin:meta-command:N-parameter-capacity:0:authored:migration-b48e3b87186e2ef2-0 -->For a valid query, on entry `*pParameterCount` is the capacity of the caller's descriptor array. On return, it is the total number of parameters for `CommandId` and `Stage`, not the number copied. With a null `pParameterDescs`, the input capacity is ignored and the method returns the full count and `S_OK` without writing descriptors.<!-- d3d12-review-inline:end:meta-command:N-parameter-capacity:0:authored:migration-b48e3b87186e2ef2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-parameter-capacity:1:authored:migration-9105ab84233856b4-0 -->With a non-null `pParameterDescs`, the method copies the first `min(capacity, total count)` descriptions. An insufficient capacity returns `DXGI_ERROR_MORE_DATA` after writing that prefix and the full count. A capacity at least as large as the total returns `S_OK`. An oversized capacity does not cause extra descriptors to be read or written. For a valid stage with no parameters, the returned count is zero, no descriptors are written, and the method returns `S_OK`.<!-- d3d12-review-inline:end:meta-command:N-parameter-capacity:1:authored:migration-9105ab84233856b4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-parameter-capacity:2:authored:migration-c0348b45071c4e74-0 -->When supplied, `pTotalStructureSizeInBytes` receives the complete stage's parameter value block size, including on a count query or `DXGI_ERROR_MORE_DATA` result. It is not shortened to match a descriptor prefix. A valid stage with no parameters returns zero through this output.<!-- d3d12-review-inline:end:meta-command:N-parameter-capacity:2:authored:migration-c0348b45071c4e74-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-command:P-parameters-parameters:0 -->`CommandId`<!-- d3d12-review-inline:end:meta-command:P-parameters-parameters:0 --></ins>

A reference to the globally unique identifier (GUID) of the meta command whose parameters you wish to be returned in *pParameterDescs*.

<ins><!-- d3d12-review-inline:begin:meta-command:P-parameters-parameters:2 -->`Stage`<!-- d3d12-review-inline:end:meta-command:P-parameters-parameters:2 --></ins>

A [D3D12_META_COMMAND_PARAMETER_STAGE](#d3d12_meta_command_parameter_stage) specifying the stage of the parameters that you wish to be included in the query.

<ins><!-- d3d12-review-inline:begin:meta-command:P-parameters-parameters:4 -->`pTotalStructureSizeInBytes`<!-- d3d12-review-inline:end:meta-command:P-parameters-parameters:4 --></ins>

An optional pointer to a [UINT](https://learn.microsoft.com/en-us/windows/desktop/WinProg/windows-data-types) containing the size of the structure containing the parameter values, which you pass when creating/initializing/executing the meta command, as appropriate.

<ins><!-- d3d12-review-inline:begin:meta-command:N-stages:0:authored:migration-2047789cb0e00ba1-0 -->`pTotalStructureSizeInBytes` describes the parameter value block, not the array of parameter descriptors and not the size of a referenced GPU resource.<!-- d3d12-review-inline:end:meta-command:N-stages:0:authored:migration-2047789cb0e00ba1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:P-parameters-parameters:6 -->`pParameterCount`<!-- d3d12-review-inline:end:meta-command:P-parameters-parameters:6 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:P-parameters-parameters:7 -->A pointer to the array capacity on input and total available count on output. With a null *pParameterDescs*, the input capacity is ignored.<!-- d3d12-review-inline:end:meta-command:P-parameters-parameters:7 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:P-parameters-parameters:8 -->`pParameterDescs`<!-- d3d12-review-inline:end:meta-command:P-parameters-parameters:8 --></ins>

An optional pointer to an array of [D3D12_META_COMMAND_PARAMETER_DESC](#d3d12_meta_command_parameter_desc) containing the descriptions of the parameters. Pass **nullptr** to have the parameter count returned in *pParameterCount*.

#### Return values

If this method succeeds, it returns **S\_OK**. Otherwise, it returns an **HRESULT** error code.

<a id="createmetacommand"></a>

### ID3D12Device5::CreateMetaCommand

#### Declaration

```cpp
HRESULT CreateMetaCommand(
    REFGUID CommandId,
    UINT NodeMask,
    const void * pCreationParametersData,
    SIZE_T CreationParametersDataSizeInBytes,
    REFIID riid,
    void** ppMetaCommand
);
```

#### Behavior

Creates an instance of the specified meta command.

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-command:P-create-parameters:0 -->`CommandId`<!-- d3d12-review-inline:end:meta-command:P-create-parameters:0 --></ins>

A reference to the globally unique identifier (GUID) of the meta command that you wish to instantiate.

<ins><!-- d3d12-review-inline:begin:meta-command:P-create-parameters:2 -->`NodeMask`<!-- d3d12-review-inline:end:meta-command:P-create-parameters:2 --></ins>

For single-adapter operation, set this to zero. If there are multiple adapter nodes, set a bit to identify the node (one of the device's physical adapters) to which the meta command applies. Each bit in the mask corresponds to a single node. Only one bit must be set. See [Multi-adapter systems](devices-and-capabilities.md#identity).

<ins><!-- d3d12-review-inline:begin:meta-command:P-create-parameters:4 -->`pCreationParametersData`<!-- d3d12-review-inline:end:meta-command:P-create-parameters:4 --></ins>

An optional pointer to a constant structure containing the values of the parameters for creating the meta command.

<ins><!-- d3d12-review-inline:begin:meta-command:P-create-parameters:6 -->`CreationParametersDataSizeInBytes`<!-- d3d12-review-inline:end:meta-command:P-create-parameters:6 --></ins>

A [SIZE_T](https://learn.microsoft.com/en-us/windows/win32/WinProg/windows-data-types) containing the size of the structure pointed to by *pCreationParametersData*, if set, otherwise 0.

`riid`

A reference to the globally unique identifier (GUID) of the interface that you wish to be returned in *ppMetaCommand*. This is expected to be the GUID of [ID3D12MetaCommand](#meta-commands).

<ins><!-- d3d12-review-inline:begin:meta-command:P-create-parameters:10 -->`ppMetaCommand`<!-- d3d12-review-inline:end:meta-command:P-create-parameters:10 --></ins>

A pointer to a memory block that receives a pointer to the meta command. This is the address of a pointer to an [ID3D12MetaCommand](#meta-commands), representing the meta command created.

#### Return values

If this method succeeds, it returns **S\_OK**. Otherwise, it returns an **HRESULT** error code.

<!-- d3d12-review-alert:begin:meta-command:P-create-return:1:modified:migration-249b42046af02174-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Return value | Description |
> | --- | --- |
> | `DXGI_ERROR_UNSUPPORTED` | The requested algorithm is unsupported, or a creation parameter combination for a known algorithm is unsupported |

<!-- d3d12-review-alert:end:meta-command:P-create-return:1:modified:migration-249b42046af02174-0 -->

<a id="parameter-resources"></a>

## Parameter resources and recorded use

<ins><!-- d3d12-review-inline:begin:meta-command:N-recording-admission:0:authored:migration-71cc734ccaa054e8-0 -->Initialization and execution are supported on direct and compute command lists. The application must not record either operation in a bundle or on a copy command list.<!-- d3d12-review-inline:end:meta-command:N-recording-admission:0:authored:migration-71cc734ccaa054e8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:P-lifetime:0:modified:source-12f2d884abbbbdd7-0-0 -->Creation returns a caller-owned COM interface reference. The application must keep the meta command object alive for its recorded and in-flight GPU uses under the [execution lifetime contract](execution.md#lifetime)<!-- d3d12-review-inline:end:meta-command:P-lifetime:0:modified:source-12f2d884abbbbdd7-0-0 --></ins>.

<ins><!-- d3d12-review-inline:begin:meta-command:N-cpu-parameter-lifetime:0:authored:migration-3e23ba332aecc67d-0 -->The application owns the CPU parameter value blocks passed to creation, initialization and execution. It must keep each block's bytes valid through the call; after the call returns, that CPU storage may be reused or freed. GPU resources and descriptor storage identified by values in the block have their separate GPU use lifetime; releasing the CPU block does not release or shorten those obligations.<!-- d3d12-review-inline:end:meta-command:N-cpu-parameter-lifetime:0:authored:migration-3e23ba332aecc67d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-resource-roles:0:authored:migration-d2f7a71d96ffe4f1-0 -->Persistent-cache and temporary/scratch roles belong to the selected algorithm's parameter definition, rather than the generic input/output flags. The application must keep storage needed by later executions valid for those uses. The algorithm's definition specifies the rules for repeated initialization, persistent-storage replacement and scratch reuse. See [resource lifetime](execution.md#lifetime) and [synchronization](synchronization.md) for the GPU lifetime and access ordering that such reuse also requires.<!-- d3d12-review-inline:end:meta-command:N-resource-roles:0:authored:migration-d2f7a71d96ffe4f1-0 --></ins>

<a id="parameter-validation"></a>

The debug layer validates <ins><!-- d3d12-review-inline:begin:meta-command:P-ddi-debug:0:modified:source-85d57f91e77ba643-0-0 -->parameter block sizes and supplied GPU virtual addresses and descriptor handles during creation, initialization and execution<!-- d3d12-review-inline:end:meta-command:P-ddi-debug:0:modified:source-85d57f91e77ba643-0-0 --></ins>.

<a id="getrequiredparameterresourcesize"></a>

### ID3D12MetaCommand::GetRequiredParameterResourceSize

#### Declaration

```cpp
UINT64 GetRequiredParameterResourceSize(D3D12_META_COMMAND_PARAMETER_STAGE Stage, UINT ParameterIndex);
```

#### Behavior

Retrieves the amount of memory required for the specified runtime parameter resource for a meta command, for the specified stage.

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-command:P-size-parameters:0 -->`Stage`<!-- d3d12-review-inline:end:meta-command:P-size-parameters:0 --></ins>

A **D3D12\_META\_COMMAND\_PARAMETER\_STAGE** specifying the stage to which the parameter belongs.

<ins><!-- d3d12-review-inline:begin:meta-command:P-size-parameters:2 -->`ParameterIndex`<!-- d3d12-review-inline:end:meta-command:P-size-parameters:2 --></ins>

The zero-based index of the parameter within the stage.

#### Return values

The number of bytes required for the specified runtime parameter resource.

<ins><!-- d3d12-review-inline:begin:meta-command:N-size-validity:0:authored:migration-29eb32f1262c1ab8-0 -->The application must supply a valid `Stage` and the enumerated ordinal of a resource parameter for this meta command instance. `ParameterIndex` uses the stage's zero-based parameter order, not a resource-only filtered order. No result guarantee is specified outside the valid input domain. Zero is not a defined failure indication.<!-- d3d12-review-inline:end:meta-command:N-size-validity:0:authored:migration-29eb32f1262c1ab8-0 --></ins>

<a id="initializemetacommand"></a>

### ID3D12GraphicsCommandList4::InitializeMetaCommand

#### Declaration

```cpp
void InitializeMetaCommand(
    ID3D12MetaCommand * pMetaCommand,
    const void * pInitializationParametersData,
    SIZE_T InitializationParametersDataSizeInBytes
);
```

#### Behavior

You must initialize a meta command at least once prior (on the GPU's timeline) to executing it. Initializing gives the implementation the chance to perform any work necessary to accelerate the invocation of the meta command. You must supply <ins><!-- d3d12-review-inline:begin:meta-command:P-initialize-behavior:0:modified:source-0af90c87988d5b6a-0-0 -->sufficient resource parameters declared by the algorithm, including a persistent cache resource when the algorithm requires one<!-- d3d12-review-inline:end:meta-command:P-initialize-behavior:0:modified:source-0af90c87988d5b6a-0-0 --></ins>.

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-command:P-initialize-parameters:0 -->`pMetaCommand`<!-- d3d12-review-inline:end:meta-command:P-initialize-parameters:0 --></ins>

A pointer to an [ID3D12MetaCommand](#meta-commands) representing the meta command to initialize.

<ins><!-- d3d12-review-inline:begin:meta-command:P-initialize-parameters:2 -->`pInitializationParametersData`<!-- d3d12-review-inline:end:meta-command:P-initialize-parameters:2 --></ins>

An optional pointer to a constant structure containing the values of the parameters for initializing the meta command.

<ins><!-- d3d12-review-inline:begin:meta-command:P-initialize-parameters:4 -->`InitializationParametersDataSizeInBytes`<!-- d3d12-review-inline:end:meta-command:P-initialize-parameters:4 --></ins>

A [SIZE_T](https://learn.microsoft.com/en-us/windows/desktop/WinProg/windows-data-types) containing the size of the structure pointed to by *pInitializationParametersData*, if set, otherwise 0.

#### Recording errors

<ins><!-- d3d12-review-inline:begin:meta-command:N-initialize-void:0:authored:migration-d357e12d957134ba-0 -->Recording failures follow the [command list error contract](execution.md#deferred-recording-errors).<!-- d3d12-review-inline:end:meta-command:N-initialize-void:0:authored:migration-d357e12d957134ba-0 --></ins>

#### State and execution context

<ins><!-- d3d12-review-inline:begin:meta-command:N-initialize-context:0:authored:migration-935528a24abc5de0-0 -->The initialization state contribution is [`InitializationDirtyState`](command-list-state.md#meta-commands). Initialization ordering is on the GPU timeline, not merely the order of CPU calls recording different lists. The [render pass operation admission table](output-merger.md#render-pass-operation-surface) forbids initialization inside an open render pass. Initialization ignores predication, as defined in the [predication matrix](counters-queries-and-predication.md#predication-operation-matrix).<!-- d3d12-review-inline:end:meta-command:N-initialize-context:0:authored:migration-935528a24abc5de0-0 --></ins>

<a id="executemetacommand"></a>

### ID3D12GraphicsCommandList4::ExecuteMetaCommand

#### Declaration

```cpp
void ExecuteMetaCommand(
    ID3D12MetaCommand * pMetaCommand,
    const void * pExecutionParametersData,
    SIZE_T ExecutionParametersDataSizeInBytes
);
```

#### Behavior

Records the execution (or invocation) of the specified meta command into a graphics command list.

Call [ID3D12GraphicsCommandList4::InitializeMetaCommand](#initializemetacommand) before executing a meta command. During invocation, you can specify overrides for values of any of the runtime parameters. You can execute multiple meta commands on the same graphics command list. And you can execute the same meta command multiple times on the same command list.

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-command:P-execute-parameters:0 -->`pMetaCommand`<!-- d3d12-review-inline:end:meta-command:P-execute-parameters:0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:P-execute-parameters:1 -->A pointer to an **ID3D12MetaCommand** representing the meta command to execute.<!-- d3d12-review-inline:end:meta-command:P-execute-parameters:1 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:P-execute-parameters:2 -->`pExecutionParametersData`<!-- d3d12-review-inline:end:meta-command:P-execute-parameters:2 --></ins>

An optional pointer to a constant structure containing the values of the parameters for executing the meta command.

<ins><!-- d3d12-review-inline:begin:meta-command:P-execute-parameters:4 -->`ExecutionParametersDataSizeInBytes`<!-- d3d12-review-inline:end:meta-command:P-execute-parameters:4 --></ins>

A [SIZE_T](https://learn.microsoft.com/en-us/windows/desktop/WinProg/windows-data-types) containing the size of the structure pointed to by *pExecutionParametersData*, if set, otherwise 0.

#### Resource synchronization

<ins><!-- d3d12-review-inline:begin:meta-command:P-execute-resources:0 -->The application must place each supplied resource in the state required by the algorithm's parameter definition and reflected `RequiredResourceState`. The application must provide the ordering required by actual resource access hazards under the [common synchronization contract](synchronization.md), using legacy barriers or the applicable enhanced barrier equivalents. Input resources do not require a UAV barrier merely because they are inputs; the required ordering depends on their preceding and subsequent accesses.<!-- d3d12-review-inline:end:meta-command:P-execute-resources:0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:P-execute-resources:1 -->During an invocation, the driver may insert UAV barriers needed to synchronize the algorithm's internal output resource usage. These internal barriers do not replace the application's external state transitions and hazard ordering. The application must treat all output and input/output resources, including scratch memory, as written by the meta command.<!-- d3d12-review-inline:end:meta-command:P-execute-resources:1 --></ins>

#### Recording errors

<ins><!-- d3d12-review-inline:begin:meta-command:N-execute-void:0:authored:migration-6683aed187f2e593-0 -->Recording failures follow the [command list error contract](execution.md#deferred-recording-errors).<!-- d3d12-review-inline:end:meta-command:N-execute-void:0:authored:migration-6683aed187f2e593-0 --></ins>

#### State and execution context

<ins><!-- d3d12-review-inline:begin:meta-command:N-execute-context:0:authored:migration-eb4130052a31e031-0 -->The execution state contribution is [`ExecutionDirtyState`](command-list-state.md#meta-commands). The [render pass operation admission table](output-merger.md#render-pass-operation-surface) forbids execution inside an open render pass. The [predication matrix](counters-queries-and-predication.md#predication-operation-matrix) defines execution predication as algorithm-defined.<!-- d3d12-review-inline:end:meta-command:N-execute-context:0:authored:migration-eb4130052a31e031-0 --></ins>

<a id="driver-interface"></a>

## Published driver interface

<ins><!-- d3d12-review-inline:begin:meta-command:N-ddi-route:0:authored:migration-c16b82e08a76b71a-0 -->Private sizing reports CPU object storage. GetMetaCommandRequiredParameterInfo separately reports parameter resource memory requirements.<!-- d3d12-review-inline:end:meta-command:N-ddi-route:0:authored:migration-c16b82e08a76b71a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-ddi-route:1:authored:migration-2ff88c1417b29486-0 -->The driver parameter descriptor omits `StructureOffset`. The runtime derives API offsets from the ordered parameter types under [parameter layout](#d3d12_meta_command_parameter_desc).<!-- d3d12-review-inline:end:meta-command:N-ddi-route:1:authored:migration-2ff88c1417b29486-0 --></ins>

```cpp
typedef enum D3D12DDI_META_COMMAND_PARAMETER_TYPE
{
    D3D12DDI_META_COMMAND_PARAMETER_TYPE_FLOAT = 0,
    D3D12DDI_META_COMMAND_PARAMETER_TYPE_UINT64 = 1,
    D3D12DDI_META_COMMAND_PARAMETER_TYPE_GPU_VIRTUAL_ADDRESS = 2,
    D3D12DDI_META_COMMAND_PARAMETER_TYPE_CPU_DESCRIPTOR_HANDLE_HEAP_TYPE_CBV_SRV_UAV = 3,
    D3D12DDI_META_COMMAND_PARAMETER_TYPE_GPU_DESCRIPTOR_HANDLE_HEAP_TYPE_CBV_SRV_UAV = 4,
} D3D12DDI_META_COMMAND_PARAMETER_TYPE;

typedef enum D3D12DDI_META_COMMAND_PARAMETER_FLAGS
{
    D3D12DDI_META_COMMAND_PARAMETER_FLAG_INPUT = 0x00000001,
    D3D12DDI_META_COMMAND_PARAMETER_FLAG_OUTPUT = 0x00000002
} D3D12DDI_META_COMMAND_PARAMETER_FLAGS;
DEFINE_ENUM_FLAG_OPERATORS( D3D12DDI_META_COMMAND_PARAMETER_FLAGS )


typedef enum D3D12DDI_META_COMMAND_PARAMETER_STAGE
{
    D3D12DDI_META_COMMAND_PARAMETER_STAGE_CREATION = 0,
    D3D12DDI_META_COMMAND_PARAMETER_STAGE_INITIALIZATION = 1,
    D3D12DDI_META_COMMAND_PARAMETER_STAGE_EXECUTION = 2,
} D3D12DDI_META_COMMAND_PARAMETER_STAGE;

typedef struct D3D12DDIARG_META_COMMAND_PARAMETER_DESC
{
    LPCWSTR Name;
    D3D12DDI_META_COMMAND_PARAMETER_TYPE Type;
    D3D12DDI_META_COMMAND_PARAMETER_FLAGS Flags;
    D3D12DDI_RESOURCE_STATES RequiredResourceState;
} D3D12DDIARG_META_COMMAND_PARAMETER_DESC;

typedef struct D3D12DDIARG_META_COMMAND_REQUIRED_PARAMETER_INFO
{
    UINT64 ResourceSize;
} D3D12DDIARG_META_COMMAND_REQUIRED_PARAMETER_INFO;

typedef enum D3D12DDI_GRAPHICS_STATES
{
    D3D12DDI_GRAPHICS_STATE_NONE                    =        0,
    D3D12DDI_GRAPHICS_STATE_IA_VERTEX_BUFFERS       = (1 <<  0),
    D3D12DDI_GRAPHICS_STATE_IA_INDEX_BUFFER         = (1 <<  1),
    D3D12DDI_GRAPHICS_STATE_IA_PRIMITIVE_TOPOLOGY   = (1 <<  2),
    D3D12DDI_GRAPHICS_STATE_DESCRIPTOR_HEAP         = (1 <<  3),
    D3D12DDI_GRAPHICS_STATE_GRAPHICS_ROOT_SIGNATURE = (1 <<  4),
    D3D12DDI_GRAPHICS_STATE_COMPUTE_ROOT_SIGNATURE  = (1 <<  5),
    D3D12DDI_GRAPHICS_STATE_RS_VIEWPORTS            = (1 <<  6),
    D3D12DDI_GRAPHICS_STATE_RS_SCISSOR_RECTS        = (1 <<  7),
    D3D12DDI_GRAPHICS_STATE_PREDICATION             = (1 <<  8),
    D3D12DDI_GRAPHICS_STATE_OM_RENDER_TARGETS       = (1 <<  9),
    D3D12DDI_GRAPHICS_STATE_OM_STENCIL_REF          = (1 <<  10),
    D3D12DDI_GRAPHICS_STATE_OM_BLEND_FACTOR         = (1 <<  11),
    D3D12DDI_GRAPHICS_STATE_PIPELINE_STATE          = (1 << 12),
    D3D12DDI_GRAPHICS_STATE_SO_TARGETS              = (1 << 13),
    D3D12DDI_GRAPHICS_STATE_OM_DEPTH_BOUNDS         = (1 << 14),
    D3D12DDI_GRAPHICS_STATE_SAMPLE_POSITIONS        = (1 << 15),
    D3D12DDI_GRAPHICS_STATE_VIEW_INSTANCE_MASK      = (1 << 16),

} D3D12DDI_GRAPHICS_STATES;
DEFINE_ENUM_FLAG_OPERATORS( D3D12DDI_GRAPHICS_STATES )

typedef struct D3D12DDIARG_META_COMMAND_DESC
{
    GUID Id;
    LPCWSTR Name;
    D3D12DDI_GRAPHICS_STATES InitializationDirtyState;
    D3D12DDI_GRAPHICS_STATES ExecutionDirtyState;
} D3D12DDIARG_META_COMMAND_DESC;


typedef HRESULT ( APIENTRY* PFND3D12DDI_ENUMERATE_META_COMMANDS_0052 ) ( D3D12DDI_HDEVICE hDevice, _Inout_ UINT* pNumMetaCommands, _Out_writes_opt_( *pNumMetaCommands ) D3D12DDIARG_META_COMMAND_DESC* pDescs);
typedef HRESULT ( APIENTRY* PFND3D12DDI_ENUMERATE_META_COMMAND_PARAMETERS_0052 ) ( D3D12DDI_HDEVICE hDevice, GUID CommandId, D3D12DDI_META_COMMAND_PARAMETER_STAGE Stage, _Inout_ UINT* pParameterCount, _Out_writes_opt_( *pParameterCount ) D3D12DDIARG_META_COMMAND_PARAMETER_DESC* pParameterDescs);

typedef HRESULT(APIENTRY* PFND3D12DDI_CREATE_META_COMMAND_0052) (D3D12DDI_HDEVICE hDevice, GUID CommandId, UINT NodeMask, CONST void* pCreationParameters, SIZE_T CreationParametersDataSizeInBytes, D3D12DDI_HMETACOMMAND_0052 hMetaCommand, D3D12DDI_HRTMETACOMMAND_0052 hRTMetaCommand);
typedef VOID(APIENTRY* PFND3D12DDI_DESTROY_META_COMMAND_0052) (D3D12DDI_HDEVICE hDevice, D3D12DDI_HMETACOMMAND_0052 hMetaCommand);
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_META_COMMAND_SIZE_0052 )( D3D12DDI_HDEVICE hDevice,  GUID CommandId, UINT NodeMask, CONST void* pCreationParameters, SIZE_T CreationParametersDataSizeInBytes);
typedef VOID(APIENTRY* PFND3D12DDI_GET_META_COMMAND_REQUIRED_PARAMETER_INFO_0052) (D3D12DDI_HMETACOMMAND_0052 hMetaCommand, D3D12DDI_META_COMMAND_PARAMETER_STAGE Stage, UINT ParameterIndex, _Out_ D3D12DDIARG_META_COMMAND_REQUIRED_PARAMETER_INFO* pArgs);
```

```cpp
typedef VOID(APIENTRY* PFND3D12DDI_INITIALIZE_META_COMMAND_0052)(
    D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HMETACOMMAND_0052 hMetaCommand, _In_ CONST void * pInitializationParameters, _In_ SIZE_T InitializationParametersDataSizeInBytes );
typedef VOID(APIENTRY* PFND3D12DDI_EXECUTE_META_COMMAND_0052)(
    D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HMETACOMMAND_0052 hMetaCommand, _In_ CONST void * pExecutionParameters, _In_ SIZE_T ExecutionParametersDataSizeInBytes );
```

### Driver-owned command names

<ins><!-- d3d12-review-inline:begin:meta-command:P-driver-string:0:modified:migration-a0145d61c9be2401-0 -->`D3D12DDIARG_META_COMMAND_DESC::Name` is a pointer to a wide string that holds the name of the meta-command. The driver allocates and keeps this string for the lifetime of the device.<!-- d3d12-review-inline:end:meta-command:P-driver-string:0:modified:migration-a0145d61c9be2401-0 --></ins>

<a id="driver-meta-slots"></a>

### Current slot associations

<ins><!-- d3d12-review-inline:begin:meta-command:MC-current-slots:0:authored:migration-350e7e1c1daeae7d-0 -->The six device entries are in `D3D12DDI_DEVICE_FUNCS_CORE_0119`. The two recording entries retain their `_0052` signatures in both `_0108` and `_0114` command list tables.<!-- d3d12-review-inline:end:meta-command:MC-current-slots:0:authored:migration-350e7e1c1daeae7d-0 --></ins>

<!-- d3d12-review-alert:begin:meta-command:MC-current-slots:1:authored:migration-39098d727077f13c-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Member | Signature | API and driver contract |
> | --- | --- | --- |
> | `pfnEnumerateMetaCommands` | `PFND3D12DDI_ENUMERATE_META_COMMANDS_0052` | [EnumerateMetaCommands](#enumeratemetacommands); [driver enumeration protocol](#driver-enumerate-meta-commands) |
> | `pfnEnumerateMetaCommandParameters` | `PFND3D12DDI_ENUMERATE_META_COMMAND_PARAMETERS_0052` | [EnumerateMetaCommandParameters](#enumeratemetacommandparameters); [driver enumeration protocol](#driver-enumerate-meta-parameters) |
> | `pfnCalcPrivateMetaCommandSize` | `PFND3D12DDI_CALC_PRIVATE_META_COMMAND_SIZE_0052` | [Driver-private sizing](#driver-meta-private-size) |
> | `pfnCreateMetaCommand` | `PFND3D12DDI_CREATE_META_COMMAND_0052` | [CreateMetaCommand](#createmetacommand); [driver construction](#driver-create-meta-command) |
> | `pfnDestroyMetaCommand` | `PFND3D12DDI_DESTROY_META_COMMAND_0052` | [Driver destruction](#driver-destroy-meta-command) |
> | <a id="driver-meta-resource-info"></a>`pfnGetMetaCommandRequiredParameterInfo` | `PFND3D12DDI_GET_META_COMMAND_REQUIRED_PARAMETER_INFO_0052` | [GetRequiredParameterResourceSize](#getrequiredparameterresourcesize) |
> | `pfnInitializeMetaCommand` | `PFND3D12DDI_INITIALIZE_META_COMMAND_0052` | [InitializeMetaCommand](#initializemetacommand); [retained parameter bytes](#driver-initialize-meta-command) |
> | `pfnExecuteMetaCommand` | `PFND3D12DDI_EXECUTE_META_COMMAND_0052` | [ExecuteMetaCommand](#executemetacommand); [retained parameter bytes](#driver-execute-meta-command) |

<!-- d3d12-review-alert:end:meta-command:MC-current-slots:1:authored:migration-39098d727077f13c-0 -->

<a id="driver-meta-storage"></a>

### Driver-private object storage

<ins><!-- d3d12-review-inline:begin:meta-command:MC-private-storage:0:authored:migration-945edcb8c59e799e-0 -->The runtime allocates the reported private bytes and supplies that region through `D3D12DDI_HMETACOMMAND_0052`. The driver initializes it and must not free it. The driver cleans up its own additional allocations.<!-- d3d12-review-inline:end:meta-command:MC-private-storage:0:authored:migration-945edcb8c59e799e-0 --></ins>

<a id="driver-enumerate-meta-commands"></a>

### PFND3D12DDI_ENUMERATE_META_COMMANDS_0052

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-enumerate_meta_commands:0:authored:migration-41b1a38c14e94583-0 -->With null `pDescs`, the driver reports the available count. For retrieval, the runtime supplies enough storage for the complete array and the driver returns the written count.<!-- d3d12-review-inline:end:meta-command:MC-contract-enumerate_meta_commands:0:authored:migration-41b1a38c14e94583-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-enumerate_meta_commands:1:authored:migration-1ae3687830832b77-0 -->Description names remain valid for the device lifetime. The runtime may cache descriptions and filter them against its [approved meta command list](#approved-meta-commands).<!-- d3d12-review-inline:end:meta-command:MC-contract-enumerate_meta_commands:1:authored:migration-1ae3687830832b77-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-enumerate_meta_commands:2:authored:migration-1a6bdec3ba971c17-0 -->The DDI requires full-array capacity. It does not expose the API's partial-prefix or `DXGI_ERROR_MORE_DATA` protocol.<!-- d3d12-review-inline:end:meta-command:MC-contract-enumerate_meta_commands:2:authored:migration-1a6bdec3ba971c17-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-commands:ddi-parameters-PFND3D12DDI_ENUMERATE_META_COMMANDS_0052:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pNumMetaCommands`

[in, out] Input array capacity and returned meta-command count.

`pDescs`

[out, optional] Receives the supported meta-command descriptions.<!-- d3d12-review-inline:end:meta-commands:ddi-parameters-PFND3D12DDI_ENUMERATE_META_COMMANDS_0052:0:authored:reference-completion --></ins>



<a id="driver-enumerate-meta-parameters"></a>

### PFND3D12DDI_ENUMERATE_META_COMMAND_PARAMETERS_0052

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-enumerate_meta_command_parameters:0:authored:migration-2f0bd557209aafa5-0 -->With null `pParameterDescs`, the driver reports the stage's parameter count. For retrieval, the runtime supplies enough storage for the complete ordered array. The driver returns the written count through `pParameterCount`.<!-- d3d12-review-inline:end:meta-command:MC-contract-enumerate_meta_command_parameters:0:authored:migration-2f0bd557209aafa5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-enumerate_meta_command_parameters:1:authored:migration-1b4777e78ffefff6-0 -->The array order defines parameter ordinals. Names remain valid for the device lifetime. The runtime derives offsets and total block size from the ordered types.<!-- d3d12-review-inline:end:meta-command:MC-contract-enumerate_meta_command_parameters:1:authored:migration-1b4777e78ffefff6-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-commands:ddi-parameters-PFND3D12DDI_ENUMERATE_META_COMMAND_PARAMETERS_0052:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`CommandId`

GUID identifying the meta-command.

`Stage`

Meta-command parameter stage.

`pParameterCount`

[in, out] Input array capacity and returned meta-command parameter count.

`pParameterDescs`

[out, optional] Receives the parameter descriptions for the selected meta-command stage.<!-- d3d12-review-inline:end:meta-commands:ddi-parameters-PFND3D12DDI_ENUMERATE_META_COMMAND_PARAMETERS_0052:0:authored:reference-completion --></ins>



<a id="driver-meta-private-size"></a>

### PFND3D12DDI_CALC_PRIVATE_META_COMMAND_SIZE_0052

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-calc_private_meta_command_size:1:authored:migration-426b4e04a7cdd95a-0 -->Sizing and creation use the same creation parameters. Recoverable rejection is reported by Create, not a size sentinel.<!-- d3d12-review-inline:end:meta-command:MC-contract-calc_private_meta_command_size:1:authored:migration-426b4e04a7cdd95a-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-commands:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_META_COMMAND_SIZE_0052:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`CommandId`

GUID identifying the meta-command.

`NodeMask`

Node mask for the meta-command instance.

`pCreationParameters`

Meta-command creation parameter data.

`CreationParametersDataSizeInBytes`

Size of `pCreationParameters`, in bytes.<!-- d3d12-review-inline:end:meta-commands:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_META_COMMAND_SIZE_0052:0:authored:reference-completion --></ins>



<a id="driver-create-meta-command"></a>

### PFND3D12DDI_CREATE_META_COMMAND_0052

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-create_meta_command:0:authored:migration-4748ac50ffcad9ab-0 -->The runtime resolves the API node convention to the selected single-node DDI mask.<!-- d3d12-review-inline:end:meta-command:MC-contract-create_meta_command:0:authored:migration-4748ac50ffcad9ab-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-create_meta_command:1:authored:migration-787064316bbc0207-0 -->Creation receives separate driver and runtime meta command handles. The driver copies creation parameter bytes needed after the call.<!-- d3d12-review-inline:end:meta-command:MC-contract-create_meta_command:1:authored:migration-787064316bbc0207-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-create_meta_command:2:authored:migration-b98af00d81c1a6ea-0 -->The driver unwinds failed creation. Destruction is called only after successful creation. Allowed results are defined under [per-call results](#driver-meta-results).<!-- d3d12-review-inline:end:meta-command:MC-contract-create_meta_command:2:authored:migration-b98af00d81c1a6ea-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-commands:ddi-parameters-PFND3D12DDI_CREATE_META_COMMAND_0052:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`CommandId`

GUID identifying the meta-command.

`NodeMask`

Node mask for the meta-command instance.

`pCreationParameters`

Meta-command creation parameter data.

`CreationParametersDataSizeInBytes`

Size of `pCreationParameters`, in bytes.

`hMetaCommand`

Driver meta-command handle.

`hRTMetaCommand`

Runtime meta-command handle.<!-- d3d12-review-inline:end:meta-commands:ddi-parameters-PFND3D12DDI_CREATE_META_COMMAND_0052:0:authored:reference-completion --></ins>



<a id="driver-destroy-meta-command"></a>

### PFND3D12DDI_DESTROY_META_COMMAND_0052

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-destroy_meta_command:0:authored:migration-cd4e339dc30def29-0 -->Destroy releases driver-owned allocations without freeing runtime-provided private storage.<!-- d3d12-review-inline:end:meta-command:MC-contract-destroy_meta_command:0:authored:migration-cd4e339dc30def29-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-commands:ddi-parameters-PFND3D12DDI_DESTROY_META_COMMAND_0052:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hMetaCommand`

Driver meta-command handle.<!-- d3d12-review-inline:end:meta-commands:ddi-parameters-PFND3D12DDI_DESTROY_META_COMMAND_0052:0:authored:reference-completion --></ins>



<a id="driver-initialize-meta-command"></a>

### PFND3D12DDI_INITIALIZE_META_COMMAND_0052

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-initialize_meta_command:0:authored:migration-f27cfc38e237abd9-0 -->The driver copies initialization parameter bytes needed after the recording call.<!-- d3d12-review-inline:end:meta-command:MC-contract-initialize_meta_command:0:authored:migration-f27cfc38e237abd9-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-commands:ddi-parameters-PFND3D12DDI_INITIALIZE_META_COMMAND_0052:0:authored:reference-completion -->`hCommandList`

Driver command list for the operation.

`hMetaCommand`

Driver meta-command handle.

`pInitializationParameters`

[in] Initialization parameter data.

`InitializationParametersDataSizeInBytes`

[in] Size of `pInitializationParameters`, in bytes.<!-- d3d12-review-inline:end:meta-commands:ddi-parameters-PFND3D12DDI_INITIALIZE_META_COMMAND_0052:0:authored:reference-completion --></ins>



<a id="driver-execute-meta-command"></a>

### PFND3D12DDI_EXECUTE_META_COMMAND_0052

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-execute_meta_command:0:authored:migration-4dcb4681b31465be-0 -->The driver copies execution parameter bytes needed after the recording call.<!-- d3d12-review-inline:end:meta-command:MC-contract-execute_meta_command:0:authored:migration-4dcb4681b31465be-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-commands:ddi-parameters-PFND3D12DDI_EXECUTE_META_COMMAND_0052:0:authored:reference-completion -->`hCommandList`

Driver command list for the operation.

`hMetaCommand`

Driver meta-command handle.

`pExecutionParameters`

[in] Execution parameter data.

`ExecutionParametersDataSizeInBytes`

[in] Size of `pExecutionParameters`, in bytes.<!-- d3d12-review-inline:end:meta-commands:ddi-parameters-PFND3D12DDI_EXECUTE_META_COMMAND_0052:0:authored:reference-completion --></ins>



<a id="driver-meta-results"></a>

### Per-call results and failure reporting

<!-- d3d12-review-alert:begin:meta-command:MC-call-results:1:authored:migration-571e6fa4c2888eab-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | DDI | Successful result | Recoverable failure |
> | --- | --- | --- |
> | `pfnEnumerateMetaCommands` | `S_OK` | `E_OUTOFMEMORY` |
> | `pfnEnumerateMetaCommandParameters` | `S_OK` | `E_OUTOFMEMORY`, `DXGI_ERROR_UNSUPPORTED` |
> | `pfnCreateMetaCommand` | `S_OK` | `E_OUTOFMEMORY`, `DXGI_ERROR_UNSUPPORTED` |

<!-- d3d12-review-alert:end:meta-command:MC-call-results:1:authored:migration-571e6fa4c2888eab-0 -->

<ins><!-- d3d12-review-inline:begin:meta-command:MC-call-results:2:authored:migration-fa3676bc8602a97a-0 -->`E_OUTOFMEMORY` covers driver allocation failures during parameter enumeration and creation. `E_INVALIDARG` and `DXGI_ERROR_MORE_DATA` are not recoverable driver results here.<!-- d3d12-review-inline:end:meta-command:MC-call-results:2:authored:migration-fa3676bc8602a97a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:MC-call-results:3:authored:migration-650594bd228439f2-0 -->For these HRESULT-returning calls, the runtime normalizes legacy `D3DERR_OUTOFVIDEOMEMORY` to `E_OUTOFMEMORY`. `D3DDDIERR_DEVICEREMOVED` maps to `DXGI_ERROR_DEVICE_REMOVED`; `D3DDDIERR_APPLICATIONERROR` maps to `DXGI_ERROR_INVALID_CALL` and device failure. Other unsupported result codes cause driver-internal error/device removal. An already removed device can supersede an otherwise recoverable result.<!-- d3d12-review-inline:end:meta-command:MC-call-results:3:authored:migration-650594bd228439f2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:MC-call-results:4:authored:migration-c71086bc6d54c49b-0 -->Sizing, destruction and required parameter information have no operation level recoverable failure. Initialization/execution use [recording errors](execution.md#deferred-recording-errors).<!-- d3d12-review-inline:end:meta-command:MC-call-results:4:authored:migration-c71086bc6d54c49b-0 --></ins>


### PFND3D12DDI_GET_META_COMMAND_REQUIRED_PARAMETER_INFO_0052

#### Parameters

<ins><!-- d3d12-review-inline:begin:meta-commands:ddi-parameters-PFND3D12DDI_GET_META_COMMAND_REQUIRED_PARAMETER_INFO_0052:0:authored:reference-completion -->`hMetaCommand`

Driver meta-command handle.

`Stage`

Meta-command parameter stage.

`ParameterIndex`

Index of the meta-command parameter within the selected stage.

`pArgs`

[out] Receives the selected meta-command parameter's requirements.<!-- d3d12-review-inline:end:meta-commands:ddi-parameters-PFND3D12DDI_GET_META_COMMAND_REQUIRED_PARAMETER_INFO_0052:0:authored:reference-completion --></ins>

