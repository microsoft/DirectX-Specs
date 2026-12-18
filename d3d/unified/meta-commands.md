<a id="meta-commands"></a>

# Meta commands

<ins><!-- d3d12-review-inline:begin:meta-command:P-overview:0:modified:migration-94c042c41c55986c-0 -->A meta command is a D3D12 object representing an algorithm that is accelerated by independent hardware vendors (IHVs). It's an opaque reference to a command generator that is implemented by the driver.<!-- d3d12-review-inline:end:meta-command:P-overview:0:modified:migration-94c042c41c55986c-0 --></ins>

A meta command can encapsulate a set of pipeline state objects (PSOs), bindings, intermediate resource states, and Draw/Dispatch calls. You can think of the signature of a meta command as being similar to a C-style function, with multiple in/out parameters, and no return value.

<ins><!-- d3d12-review-inline:begin:meta-command:N-availability:0:authored:migration-1a2f07bbba7e741f-0 -->`ID3D12MetaCommand` is a pageable device object.<!-- d3d12-review-inline:end:meta-command:N-availability:0:authored:migration-1a2f07bbba7e741f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-availability:1:authored:migration-7fe2fbe580b17e9b-0 -->An enumerated `Id` identifies an algorithm that the driver makes available on the device. Enumeration reports that availability, and no feature level guarantees it. Each driver supplies its own implementation of the algorithm. The algorithm's definition supplies the meanings of its parameters. Meta command reflection reports the available commands and their parameter types and layout, but it does not standardize a catalog of algorithms.<!-- d3d12-review-inline:end:meta-command:N-availability:1:authored:migration-7fe2fbe580b17e9b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:query -->For an algorithm-specific query, the application supplies the command GUID, node mask and input and output buffers in [`D3D12_FEATURE_DATA_QUERY_META_COMMAND`](devices-and-capabilities.md#d3d12_feature_data_query_meta_command) to [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:query --></ins>

<a id="approved-meta-commands"></a>

The runtime <ins><!-- d3d12-review-inline:begin:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-0 -->validates<!-- d3d12-review-inline:end:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-0 --></ins> the meta command <ins><!-- d3d12-review-inline:begin:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-1 -->GUID against<!-- d3d12-review-inline:end:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-1 --></ins> an approved list. This check can only be bypassed in developer mode. <ins><!-- d3d12-review-inline:begin:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-2 -->Outside developer mode,<!-- d3d12-review-inline:end:meta-command:P-approved:0:modified:source-403f24642ea83b8b-0-2 --></ins> only predefined meta commands are allowed.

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

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_META_COMMAND_PARAMETER_STAGE_CREATION` | Specifies that the parameter is used at the meta command creation stage. |
| `D3D12_META_COMMAND_PARAMETER_STAGE_INITIALIZATION` | Specifies that the parameter is used at the meta command initialization stage. |
| `D3D12_META_COMMAND_PARAMETER_STAGE_EXECUTION` | Specifies that the parameter is used at the meta command execution stage. |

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

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_META_COMMAND_PARAMETER_TYPE_FLOAT` | Specifies that the parameter is of type `FLOAT`. |
| `D3D12_META_COMMAND_PARAMETER_TYPE_UINT64` | Specifies that the parameter is of type `UINT64`. |
| `D3D12_META_COMMAND_PARAMETER_TYPE_GPU_VIRTUAL_ADDRESS` | Specifies that the parameter is a GPU virtual address. |
| `D3D12_META_COMMAND_PARAMETER_TYPE_CPU_DESCRIPTOR_HANDLE_HEAP_TYPE_CBV_SRV_UAV` | Specifies that the parameter is a CPU descriptor handle to a heap containing either constant buffer views, shader resource views, or unordered access views. |
| `D3D12_META_COMMAND_PARAMETER_TYPE_GPU_DESCRIPTOR_HANDLE_HEAP_TYPE_CBV_SRV_UAV` | Specifies that the parameter is a GPU descriptor handle to a heap containing either constant buffer views, shader resource views, or unordered access views. |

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

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_META_COMMAND_PARAMETER_FLAG_INPUT` | Specifies that the parameter is an input resource. |
| `D3D12_META_COMMAND_PARAMETER_FLAG_OUTPUT` | Specifies that the parameter is an output resource. |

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

#### Members

`Name`

The parameter name.

`Type`

A [`D3D12_META_COMMAND_PARAMETER_TYPE`](#d3d12_meta_command_parameter_type) specifying the parameter type.

`Flags`

A [`D3D12_META_COMMAND_PARAMETER_FLAGS`](#d3d12_meta_command_parameter_flags) specifying the parameter flags.

`RequiredResourceState`

A [`D3D12_RESOURCE_STATES`](synchronization.md#d3d12-resource-states) specifying the expected state of a resource parameter.

`StructureOffset`

The 4-byte aligned offset for this parameter, within the structure containing the parameter values, which you pass when creating/initializing/executing the meta command, as appropriate.

### Parameter value blocks

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:offsets -->The runtime calculates a 4-byte aligned offset for each parameter from the ordered parameter types reported by the driver.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:offsets --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-layout-use:0:authored:migration-2d0b0dad2486e889-0 -->The application must supply each stage's values at the `StructureOffset` positions reported by [`EnumerateMetaCommandParameters`](#enumeratemetacommandparameters) in a block of the reported total byte size. The 4-byte offset alignment does not guarantee 8-byte alignment of a `UINT64`, GPU virtual address or descriptor handle parameter. A native C/C++ structure's padding is not a replacement for the reflected layout.<!-- d3d12-review-inline:end:meta-command:N-layout-use:0:authored:migration-2d0b0dad2486e889-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:blocks -->A stage with parameters requires its parameter value block. A null parameter block pointer is paired with a zero byte size.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:blocks --></ins>

<a id="parameter-validation"></a>

The debug layer validates <ins><!-- d3d12-review-inline:begin:meta-command:P-ddi-debug:0:modified:source-85d57f91e77ba643-0-0 -->parameter block sizes and supplied GPU virtual addresses and descriptor handles during creation, initialization and execution<!-- d3d12-review-inline:end:meta-command:P-ddi-debug:0:modified:source-85d57f91e77ba643-0-0 --></ins>.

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

#### Members

`Id`

A [GUID](https://learn.microsoft.com/en-us/windows/win32/api/guiddef/ns-guiddef-guid) uniquely identifying the meta command.

`Name`

The meta command name.

[`InitializationDirtyState`](command-list-state.md#initializationdirtystate)

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:init-mask -->The [`D3D12_GRAPHICS_STATES`](#d3d12_graphics_states) flags identify the command list states modified by [initialization](#initializemetacommand).<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:init-mask --></ins>

[`ExecutionDirtyState`](command-list-state.md#executiondirtystate)

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:execute-mask -->The [`D3D12_GRAPHICS_STATES`](#d3d12_graphics_states) flags identify the command list states modified by [execution](#executemetacommand).<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:execute-mask --></ins>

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

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_GRAPHICS_STATE_NONE` | Specifies no state. |
| `D3D12_GRAPHICS_STATE_IA_VERTEX_BUFFERS` | Specifies the state of the vertex buffer bindings on the input assembler stage. |
| `D3D12_GRAPHICS_STATE_IA_INDEX_BUFFER` | Specifies the state of the index buffer binding on the input assembler stage. |
| `D3D12_GRAPHICS_STATE_IA_PRIMITIVE_TOPOLOGY` | Specifies the state of the primitive topology value set on the input assembler stage. |
| `D3D12_GRAPHICS_STATE_DESCRIPTOR_HEAP` | Specifies the state of the currently bound descriptor heaps. |
| `D3D12_GRAPHICS_STATE_GRAPHICS_ROOT_SIGNATURE` | Specifies the state of the currently set graphics root signature. |
| `D3D12_GRAPHICS_STATE_COMPUTE_ROOT_SIGNATURE` | Specifies the state of the currently set compute root signature. |
| `D3D12_GRAPHICS_STATE_RS_VIEWPORTS` | Specifies the state of the viewports bound to the rasterizer stage. |
| `D3D12_GRAPHICS_STATE_RS_SCISSOR_RECTS` | Specifies the state of the scissor rectangles bound to the rasterizer stage. |
| `D3D12_GRAPHICS_STATE_PREDICATION` | Specifies the predicate state. |
| `D3D12_GRAPHICS_STATE_OM_RENDER_TARGETS` | Specifies the state of the render targets bound to the output merger stage. |
| `D3D12_GRAPHICS_STATE_OM_STENCIL_REF` | Specifies the state of the reference value for depth stencil tests set on the output merger stage. |
| `D3D12_GRAPHICS_STATE_OM_BLEND_FACTOR` | Specifies the state of the blend factor set on the output merger stage. |
| `D3D12_GRAPHICS_STATE_PIPELINE_STATE` | Specifies the state of the pipeline state object. |
| `D3D12_GRAPHICS_STATE_SO_TARGETS` | Specifies the state of the buffer views bound to the stream output stage. |
| `D3D12_GRAPHICS_STATE_OM_DEPTH_BOUNDS` | Specifies the state of the depth bounds set on the output merger stage. |
| `D3D12_GRAPHICS_STATE_SAMPLE_POSITIONS` | Specifies the state of the sample positions. |
| `D3D12_GRAPHICS_STATE_VIEW_INSTANCE_MASK` | Specifies the state of the view instances mask. |

<a id="discovery-and-creation"></a>

## Enumeration and creation

<ins><!-- d3d12-review-inline:begin:meta-command:N-reflection-storage:0:authored:migration-4c40407ed176f9ee-0 -->The application owns the descriptor array storage supplied to enumeration. Both command description `Name` strings and parameter description `Name` strings are borrowed device lifetime storage. The application must not free these strings.<!-- d3d12-review-inline:end:meta-command:N-reflection-storage:0:authored:migration-4c40407ed176f9ee-0 --></ins>

<a id="enumeration-results"></a>

### Enumeration results

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:capacity -->For a valid query, [`EnumerateMetaCommands`](#enumeratemetacommands) and [`EnumerateMetaCommandParameters`](#enumeratemetacommandparameters) write the total available count to the count parameter, not the number of descriptions copied. If the descriptor array pointer is null, the method ignores the input capacity, writes no descriptors and returns `S_OK`.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:capacity --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:prefix -->Otherwise the input count is the capacity of the array. The method copies the first `min(capacity, total count)` descriptions. If the capacity is insufficient, the method returns `DXGI_ERROR_MORE_DATA` after writing that prefix and the full count. Otherwise it returns `S_OK`. An oversized capacity does not cause extra descriptors to be read or written. If no commands are available or the selected stage has no parameters, the method writes a zero count and no descriptors and returns `S_OK`.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:prefix --></ins>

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

#### Parameters

`pNumMetaCommands`

[in, out] <ins><!-- d3d12-review-inline:begin:meta-command:P-enumerate-parameters:1 -->A pointer to the array capacity on input and total available count on output. With a null `pDescs`, the input capacity is ignored.<!-- d3d12-review-inline:end:meta-command:P-enumerate-parameters:1 --></ins>

`pDescs`

[out, optional] An optional pointer to an array of [`D3D12_META_COMMAND_DESC`](#d3d12_meta_command_desc) containing the descriptions of the available meta commands. Pass `nullptr` to have the number of available meta commands returned in `pNumMetaCommands`.

#### Return values

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:status-enumeratemetacommands -->The method returns `S_OK` or, for an insufficient descriptor array, `DXGI_ERROR_MORE_DATA` as specified in [Enumeration results](#enumeration-results). For other failures, the method returns an [`HRESULT`](devices-and-capabilities.md#api-result-codes) error code.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:status-enumeratemetacommands --></ins>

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

#### Parameters

`CommandId`

[in] A reference to the globally unique identifier (GUID) of the meta command whose parameters you wish to be returned in `pParameterDescs`.

`Stage`

[in] A [`D3D12_META_COMMAND_PARAMETER_STAGE`](#d3d12_meta_command_parameter_stage) specifying the stage of the parameters that you wish to be included in the query.

`pTotalStructureSizeInBytes`

[out, optional] <ins><!-- d3d12-review-inline:begin:meta-command:N-parameter-capacity:2:authored:migration-c0348b45071c4e74-0 -->When supplied, `pTotalStructureSizeInBytes` receives the complete stage's parameter value block size, including on a count query or `DXGI_ERROR_MORE_DATA` result. It is not shortened to match a descriptor prefix. For a valid stage with no parameters, the method writes zero to this output.<!-- d3d12-review-inline:end:meta-command:N-parameter-capacity:2:authored:migration-c0348b45071c4e74-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-stages:0:authored:migration-2047789cb0e00ba1-0 -->`pTotalStructureSizeInBytes` describes the parameter value block, not the array of parameter descriptors and not the size of a [referenced GPU resource](#getrequiredparameterresourcesize).<!-- d3d12-review-inline:end:meta-command:N-stages:0:authored:migration-2047789cb0e00ba1-0 --></ins>

`pParameterCount`

[in, out] <ins><!-- d3d12-review-inline:begin:meta-command:P-parameters-parameters:7 -->A pointer to the array capacity on input and total available count on output. With a null `pParameterDescs`, the input capacity is ignored.<!-- d3d12-review-inline:end:meta-command:P-parameters-parameters:7 --></ins>

`pParameterDescs`

[out, optional] An optional pointer to an array of [`D3D12_META_COMMAND_PARAMETER_DESC`](#d3d12_meta_command_parameter_desc) containing the descriptions of the parameters. Pass `nullptr` to have the parameter count returned in `pParameterCount`.

#### Return values

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:status-enumeratemetacommandparameters -->The method returns `S_OK` or, for an insufficient descriptor array, `DXGI_ERROR_MORE_DATA` as specified in [Enumeration results](#enumeration-results). For other failures, the method returns an [`HRESULT`](devices-and-capabilities.md#api-result-codes) error code.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:status-enumeratemetacommandparameters --></ins>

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

`CommandId`

[in] A reference to the globally unique identifier (GUID) of the meta command that you wish to instantiate.

`NodeMask`

[in] For [single-adapter operation](devices-and-capabilities.md#identity), set this to zero. If there are multiple adapter nodes, set a bit to identify the node (one of the device's physical adapters) to which the meta command applies. Each bit in the mask corresponds to a single node. Only one bit must be set.

`pCreationParametersData`

[in, optional] An optional pointer to a constant structure containing the values of the parameters for creating the meta command.

`CreationParametersDataSizeInBytes`

[in] A `SIZE_T` containing the size of the structure pointed to by `pCreationParametersData`, if set, otherwise 0.

`riid`

A reference to the globally unique identifier (GUID) of the interface that you wish to be returned in `ppMetaCommand`. This is expected to be the GUID of [`ID3D12MetaCommand`](#meta-commands).

`ppMetaCommand`

[out] A pointer to a memory block that receives a pointer to the meta command. This is the address of a pointer to an [`ID3D12MetaCommand`](#meta-commands), representing the meta command created.

<ins><!-- d3d12-review-inline:begin:meta-command:P-lifetime:0:modified:source-12f2d884abbbbdd7-0-0 -->On success, the method writes a caller-owned COM interface reference to `*ppMetaCommand`. The application must keep the meta command object alive for its [recorded](execution.md#command-storage) and [in-flight GPU uses](execution.md#lifetime)<!-- d3d12-review-inline:end:meta-command:P-lifetime:0:modified:source-12f2d884abbbbdd7-0-0 --></ins>.

#### Return values

If this method succeeds, it returns `S_OK`. Otherwise, it returns an [`HRESULT`](devices-and-capabilities.md#api-result-codes) error code.

<!-- d3d12-review-alert:begin:meta-command:P-create-return:1:modified:migration-249b42046af02174-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Return value | Description |
> | --- | --- |
> | `DXGI_ERROR_UNSUPPORTED` | The requested algorithm is unsupported, or a creation parameter combination for a known algorithm is unsupported. |

<!-- d3d12-review-alert:end:meta-command:P-create-return:1:modified:migration-249b42046af02174-0 -->

<a id="parameter-resources"></a>

## Parameter resources and recorded use

<ins><!-- d3d12-review-inline:begin:meta-command:N-cpu-parameter-lifetime:0:authored:migration-3e23ba332aecc67d-0 -->The application owns the CPU parameter value blocks passed to creation, initialization and execution. It must keep each block's bytes valid through the call. After the call returns, that CPU storage may be reused or freed. GPU resources and descriptor storage identified by values in the block have their separate GPU use lifetime. Releasing the CPU block does not release or shorten those obligations.<!-- d3d12-review-inline:end:meta-command:N-cpu-parameter-lifetime:0:authored:migration-3e23ba332aecc67d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:roles -->Persistent cache and temporary or scratch storage roles belong to the selected algorithm's parameter definition, rather than the generic input/output flags. The application must keep storage needed by later executions [valid for those uses](execution.md#lifetime). The algorithm's definition specifies the rules for repeated initialization, persistent storage replacement and scratch reuse.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:roles --></ins>

### Resource synchronization

<ins><!-- d3d12-review-inline:begin:meta-command:P-execute-resources:0 -->For both [initialization](#initializemetacommand) and [execution](#executemetacommand), the application must place each supplied resource in the state required by the algorithm's parameter definition and reflected [`RequiredResourceState`](#d3d12_meta_command_parameter_desc). The application must provide the ordering required by actual resource access hazards under the [common synchronization contract](synchronization.md#foundations), using legacy barriers or the applicable enhanced barrier equivalents. Input resources do not require a UAV barrier merely because they are inputs. The required ordering depends on their preceding and subsequent accesses.<!-- d3d12-review-inline:end:meta-command:P-execute-resources:0 --></ins>

<a id="getrequiredparameterresourcesize"></a>

### ID3D12MetaCommand::GetRequiredParameterResourceSize

#### Declaration

```cpp
UINT64 GetRequiredParameterResourceSize(D3D12_META_COMMAND_PARAMETER_STAGE Stage, UINT ParameterIndex);
```

#### Behavior

Retrieves the amount of memory required for the specified runtime parameter resource for a meta command, for the specified stage.

<ins><!-- d3d12-review-inline:begin:meta-command:N-size-validity:0:authored:migration-29eb32f1262c1ab8-0 -->The application must supply a valid `Stage` and the enumerated ordinal of a resource parameter for this meta command instance. `ParameterIndex` uses the stage's zero-based parameter order, not a resource-only filtered order.<!-- d3d12-review-inline:end:meta-command:N-size-validity:0:authored:migration-29eb32f1262c1ab8-0 --></ins>

#### Parameters

`Stage`

[in] A [`D3D12_META_COMMAND_PARAMETER_STAGE`](#d3d12_meta_command_parameter_stage) specifying the stage to which the parameter belongs.

`ParameterIndex`

[in] The zero-based index of the parameter within the stage.

#### Return values

The number of bytes required for the specified runtime parameter resource.

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:domain -->No result guarantee is specified outside the valid input domain. Zero is not a defined failure indication.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:domain --></ins>

<a id="state-and-execution-context"></a>

<a id="state-and-execution-context-1"></a>

### Recording initialization and execution

<ins><!-- d3d12-review-inline:begin:meta-command:N-recording-admission:0:authored:migration-71cc734ccaa054e8-0 -->Initialization and execution are supported on direct and compute command lists. The application must not record either operation in a bundle or on a copy command list.<!-- d3d12-review-inline:end:meta-command:N-recording-admission:0:authored:migration-71cc734ccaa054e8-0 --></ins>

<a id="recording-errors"></a>

<a id="recording-errors-1"></a>

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:recording -->Both operations follow the [command list recording lifecycle](execution.md#recording-lifecycle). The application must record them outside an [open render pass](output-merger.md#render-pass-operation-surface). [`Close`](execution.md#close) reports recording errors.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:recording --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:predication -->[Predication](counters-queries-and-predication.md#predication-operation-matrix) does not affect [initialization](#initializemetacommand). The selected algorithm defines how predication affects [execution](#executemetacommand).<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:predication --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:state -->The application must [reestablish state required by later work](command-list-state.md#meta-commands) when the corresponding dirty state mask in [`D3D12_META_COMMAND_DESC`](#d3d12_meta_command_desc) affects it.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:state --></ins>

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

`pMetaCommand`

[in] A pointer to an [`ID3D12MetaCommand`](#meta-commands) representing the meta command to initialize.

`pInitializationParametersData`

[in, optional] An optional pointer to a constant structure containing the values of the parameters for initializing the meta command.

`InitializationParametersDataSizeInBytes`

[in] A `SIZE_T` containing the size of the structure pointed to by `pInitializationParametersData`, if set, otherwise 0.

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

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:order -->[Initialization](#initializemetacommand) must precede execution on the GPU timeline.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:order --></ins> During invocation, you can specify overrides for values of any of the runtime parameters. You can execute multiple meta commands on the same graphics command list. You can execute the same meta command multiple times on the same command list.

#### Parameters

`pMetaCommand`

[in] <ins><!-- d3d12-review-inline:begin:meta-command:P-execute-parameters:1 -->A pointer to an [`ID3D12MetaCommand`](#meta-commands) representing the meta command to execute.<!-- d3d12-review-inline:end:meta-command:P-execute-parameters:1 --></ins>

`pExecutionParametersData`

[in, optional] An optional pointer to a constant structure containing the values of the parameters for executing the meta command.

`ExecutionParametersDataSizeInBytes`

[in] A `SIZE_T` containing the size of the structure pointed to by `pExecutionParametersData`, if set, otherwise 0.

#### Output resources and internal barriers

<ins><!-- d3d12-review-inline:begin:meta-command:P-execute-resources:1 -->During an invocation, the driver may insert UAV barriers needed to synchronize the algorithm's internal output resource usage. These internal barriers do not replace the application's [external state transitions and hazard ordering](#resource-synchronization). The application must treat all output and input/output resources, including scratch memory, as written by the meta command.<!-- d3d12-review-inline:end:meta-command:P-execute-resources:1 --></ins>

<a id="driver-interface"></a>

## Published driver interface

<a id="driver-meta-slots"></a>

### Current slot associations

<ins><!-- d3d12-review-inline:begin:meta-commands:latest-table:0:modified:recording -->The six device entries are in `D3D12DDI_DEVICE_FUNCS_CORE_0119`. The two recording entries in `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114` use the `_0052` signatures.<!-- d3d12-review-inline:end:meta-commands:latest-table:0:modified:recording --></ins>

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
> | `pfnGetMetaCommandRequiredParameterInfo` | `PFND3D12DDI_GET_META_COMMAND_REQUIRED_PARAMETER_INFO_0052` | [GetRequiredParameterResourceSize](#getrequiredparameterresourcesize); [resource size output](#driver-meta-resource-info) |
> | `pfnInitializeMetaCommand` | `PFND3D12DDI_INITIALIZE_META_COMMAND_0052` | [InitializeMetaCommand](#initializemetacommand); [initialization DDI](#driver-initialize-meta-command) |
> | `pfnExecuteMetaCommand` | `PFND3D12DDI_EXECUTE_META_COMMAND_0052` | [ExecuteMetaCommand](#executemetacommand); [execution DDI](#driver-execute-meta-command) |

<!-- d3d12-review-alert:end:meta-command:MC-current-slots:1:authored:migration-39098d727077f13c-0 -->

### Driver types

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
```

### Driver-owned command names

<ins><!-- d3d12-review-inline:begin:meta-command:P-driver-string:0:modified:migration-a0145d61c9be2401-0 -->`D3D12DDIARG_META_COMMAND_DESC::Name` is a pointer to a wide string that holds the name of the meta command. The driver allocates and keeps this string for the lifetime of the device.<!-- d3d12-review-inline:end:meta-command:P-driver-string:0:modified:migration-a0145d61c9be2401-0 --></ins>

### Driver enumeration

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:driver-array -->For both enumeration DDIs, the runtime supplies space for the complete array when retrieving descriptions. The driver reports the count for a null array and the number written for a non-null array. The driver must not overrun the supplied capacity. Partial copies and `DXGI_ERROR_MORE_DATA` belong to the API [enumeration protocol](#enumeration-results).<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:driver-array --></ins>

<a id="driver-enumerate-meta-commands"></a>

#### PFND3D12DDI_ENUMERATE_META_COMMANDS_0052

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_ENUMERATE_META_COMMANDS_0052 )(
    D3D12DDI_HDEVICE hDevice,
    _Inout_ UINT* pNumMetaCommands,
    _Out_writes_opt_( *pNumMetaCommands ) D3D12DDIARG_META_COMMAND_DESC* pDescs
);
```

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:driver-commands -->`pNumMetaCommands` [in, out] supplies the capacity of `pDescs` [out, optional] and receives the command count. The runtime may cache descriptions and filter them against its [approved meta command list](#approved-meta-commands).<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:driver-commands --></ins>

<a id="driver-enumerate-meta-parameters"></a>

#### PFND3D12DDI_ENUMERATE_META_COMMAND_PARAMETERS_0052

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_ENUMERATE_META_COMMAND_PARAMETERS_0052 )(
    D3D12DDI_HDEVICE hDevice,
    GUID CommandId,
    D3D12DDI_META_COMMAND_PARAMETER_STAGE Stage,
    _Inout_ UINT* pParameterCount,
    _Out_writes_opt_( *pParameterCount ) D3D12DDIARG_META_COMMAND_PARAMETER_DESC* pParameterDescs
);
```

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:driver-parameters -->`pParameterCount` [in, out] supplies the capacity of `pParameterDescs` [out, optional] and receives the parameter count for `CommandId` and `Stage`. The array order defines parameter ordinals. Names remain valid for the device lifetime.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:driver-parameters --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:N-ddi-route:1:authored:migration-2ff88c1417b29486-0 -->The driver parameter descriptor omits `StructureOffset`. The runtime derives API offsets and total block size from the ordered parameter types under [parameter layout](#parameter-value-blocks).<!-- d3d12-review-inline:end:meta-command:N-ddi-route:1:authored:migration-2ff88c1417b29486-0 --></ins>

<a id="driver-meta-storage"></a>

### Driver-private object storage

<ins><!-- d3d12-review-inline:begin:meta-command:MC-contract-create_meta_command:0:authored:migration-4748ac50ffcad9ab-0 -->The runtime resolves the API node convention to the selected single-node DDI mask.<!-- d3d12-review-inline:end:meta-command:MC-contract-create_meta_command:0:authored:migration-4748ac50ffcad9ab-0 --></ins>

<a id="driver-meta-private-size"></a>

#### PFND3D12DDI_CALC_PRIVATE_META_COMMAND_SIZE_0052

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_META_COMMAND_SIZE_0052 )(
    D3D12DDI_HDEVICE hDevice,
    GUID CommandId,
    UINT NodeMask,
    CONST void* pCreationParameters,
    SIZE_T CreationParametersDataSizeInBytes
);
```

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:sizing -->The driver returns the CPU storage size in bytes for its private object. Sizing and creation use the same creation parameters. The driver borrows the parameter bytes for the duration of each call. The driver reports recoverable rejection through `pfnCreateMetaCommand`, not a size sentinel.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:sizing --></ins>

<a id="driver-create-meta-command"></a>

#### PFND3D12DDI_CREATE_META_COMMAND_0052

```cpp
typedef HRESULT(APIENTRY* PFND3D12DDI_CREATE_META_COMMAND_0052)(
    D3D12DDI_HDEVICE hDevice,
    GUID CommandId,
    UINT NodeMask,
    CONST void* pCreationParameters,
    SIZE_T CreationParametersDataSizeInBytes,
    D3D12DDI_HMETACOMMAND_0052 hMetaCommand,
    D3D12DDI_HRTMETACOMMAND_0052 hRTMetaCommand
);
```

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:handles -->The runtime allocates the reported private bytes and supplies that region through `hMetaCommand`. The driver initializes this storage. `hRTMetaCommand` identifies the runtime object. The driver copies creation parameter bytes needed after the call.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:handles --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:failure -->The driver unwinds failed creation. The runtime calls `pfnDestroyMetaCommand` only after successful creation.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:failure --></ins>

<a id="driver-destroy-meta-command"></a>

#### PFND3D12DDI_DESTROY_META_COMMAND_0052

```cpp
typedef VOID(APIENTRY* PFND3D12DDI_DESTROY_META_COMMAND_0052)(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HMETACOMMAND_0052 hMetaCommand
);
```

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:destroy -->The driver releases its own allocations and must not free the private storage supplied by the runtime.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:destroy --></ins>

<a id="driver-meta-resource-info"></a>

### PFND3D12DDI_GET_META_COMMAND_REQUIRED_PARAMETER_INFO_0052

```cpp
typedef VOID(APIENTRY* PFND3D12DDI_GET_META_COMMAND_REQUIRED_PARAMETER_INFO_0052)(
    D3D12DDI_HMETACOMMAND_0052 hMetaCommand,
    D3D12DDI_META_COMMAND_PARAMETER_STAGE Stage,
    UINT ParameterIndex,
    _Out_ D3D12DDIARG_META_COMMAND_REQUIRED_PARAMETER_INFO* pArgs
);
```

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:size-output -->The driver writes the required resource size in bytes to the `ResourceSize` member of `pArgs` [out] for the specified instance, stage and parameter ordinal.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:size-output --></ins>

### Recording parameter storage

<ins><!-- d3d12-review-inline:begin:meta-command:editorial-20261217:0:authored:retention -->For both recording DDIs, the driver borrows the parameter block only for the duration of the call. The driver copies any bytes it needs after the call.<!-- d3d12-review-inline:end:meta-command:editorial-20261217:0:authored:retention --></ins>

<a id="driver-initialize-meta-command"></a>

#### PFND3D12DDI_INITIALIZE_META_COMMAND_0052

```cpp
typedef VOID(APIENTRY* PFND3D12DDI_INITIALIZE_META_COMMAND_0052)(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HMETACOMMAND_0052 hMetaCommand,
    _In_ CONST void * pInitializationParameters,
    _In_ SIZE_T InitializationParametersDataSizeInBytes
);
```

<a id="driver-execute-meta-command"></a>

#### PFND3D12DDI_EXECUTE_META_COMMAND_0052

```cpp
typedef VOID(APIENTRY* PFND3D12DDI_EXECUTE_META_COMMAND_0052)(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HMETACOMMAND_0052 hMetaCommand,
    _In_ CONST void * pExecutionParameters,
    _In_ SIZE_T ExecutionParametersDataSizeInBytes
);
```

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

<ins><!-- d3d12-review-inline:begin:meta-command:MC-call-results:3:authored:migration-650594bd228439f2-0 -->For these HRESULT-returning calls, the runtime normalizes legacy `D3DERR_OUTOFVIDEOMEMORY` to `E_OUTOFMEMORY`. `D3DDDIERR_DEVICEREMOVED` maps to `DXGI_ERROR_DEVICE_REMOVED`. `D3DDDIERR_APPLICATIONERROR` maps to `DXGI_ERROR_INVALID_CALL` and device failure. Other unsupported result codes cause driver-internal error/device removal. An already removed device can supersede an otherwise recoverable result.<!-- d3d12-review-inline:end:meta-command:MC-call-results:3:authored:migration-650594bd228439f2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:meta-command:MC-call-results:4:authored:migration-c71086bc6d54c49b-0 -->Sizing, destruction and required parameter information have no operation-level recoverable failure. The driver reports initialization and execution recording errors through [`SetCommandListErrorCb`](execution.md#lifecycle-driver-errors).<!-- d3d12-review-inline:end:meta-command:MC-call-results:4:authored:migration-c71086bc6d54c49b-0 --></ins>
