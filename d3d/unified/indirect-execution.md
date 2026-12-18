<a id="indirect-execution"></a>

# Indirect execution

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-overview:0:authored:migration-e3975ec366d763f8-0 -->A command signature describes a fixed-format record of arguments and state changes followed by one work command. [`ExecuteIndirect`](#executeindirect) interprets an array of these records on the GPU. Recording the call does not capture the argument buffer or count buffer contents.<!-- d3d12-review-inline:end:indirect-execution:N-overview:0:authored:migration-e3975ec366d763f8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-overview:1:authored:migration-1a36dd67f592c330-0 -->The command signature selects the record format, not a pipeline, shaders, render targets or descriptor heaps. State not supplied by the signature is inherited from the command list.<!-- d3d12-review-inline:end:indirect-execution:N-overview:1:authored:migration-1a36dd67f592c330-0 --></ins>

<a id="command-signatures"></a>

## Command signatures and argument descriptions

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-object:0:authored:migration-4c9af3b34fdd78b8-0 -->`ID3D12CommandSignature` is a pageable object.<!-- d3d12-review-inline:end:indirect-execution:N-object:0:authored:migration-4c9af3b34fdd78b8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-object:1:authored:migration-bd1fdf8bda6db240-0 -->The command signature retains its root signature object, if any. The application must keep the command signature, argument and count buffers, and resources addressed by argument GPU virtual addresses alive and resident for their GPU use, following [execution lifetime](execution.md#lifetime) and [residency](resources.md#residency).<!-- d3d12-review-inline:end:indirect-execution:N-object:1:authored:migration-bd1fdf8bda6db240-0 --></ins>

<a id="command-signature-desc"></a>

### D3D12_COMMAND_SIGNATURE_DESC

```cpp
typedef struct D3D12_COMMAND_SIGNATURE_DESC
{
    // The number of bytes between each drawing structure
    UINT ByteStride;
    UINT NumArgumentDescs;
    const D3D12_INDIRECT_ARGUMENT_DESC* pArgumentDescs;
    UINT NodeMask;
} D3D12_COMMAND_SIGNATURE_DESC;
```

#### Members

| Member | Description |
| --- | --- |
| `ByteStride` | <ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:modified:stride -->The number of bytes between successive [argument records](#argument-records).<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:modified:stride --></ins> |
| `NumArgumentDescs` | Specifies the number of arguments in the command signature. |
| [`pArgumentDescs`](#indirect-argument-desc) | <ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:modified:descriptions -->An array of `NumArgumentDescs` argument descriptions in record order.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:modified:descriptions --></ins> |
| `NodeMask` | For single GPU operation, set this to zero. If there are multiple [GPU nodes](devices-and-capabilities.md#identity), set bits to identify the nodes (the device's physical adapters) for which the command signature is to apply. Each bit in the mask corresponds to a single node. |

<a id="indirect-argument-type"></a>

### D3D12_INDIRECT_ARGUMENT_TYPE

```cpp
typedef enum D3D12_INDIRECT_ARGUMENT_TYPE
{
    D3D12_INDIRECT_ARGUMENT_TYPE_DRAW,
    D3D12_INDIRECT_ARGUMENT_TYPE_DRAW_INDEXED,
    D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH,
    D3D12_INDIRECT_ARGUMENT_TYPE_VERTEX_BUFFER_VIEW,
    D3D12_INDIRECT_ARGUMENT_TYPE_INDEX_BUFFER_VIEW,
    D3D12_INDIRECT_ARGUMENT_TYPE_CONSTANT,
    D3D12_INDIRECT_ARGUMENT_TYPE_CONSTANT_BUFFER_VIEW,
    D3D12_INDIRECT_ARGUMENT_TYPE_SHADER_RESOURCE_VIEW,
    D3D12_INDIRECT_ARGUMENT_TYPE_UNORDERED_ACCESS_VIEW,
    D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS,
    D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_MESH,
    D3D12_INDIRECT_ARGUMENT_TYPE_INCREMENTING_CONSTANT,
} D3D12_INDIRECT_ARGUMENT_TYPE;
```

<a id="work-types"></a>

### Work types, capabilities and selected state

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-work-types:0:authored:migration-936f88f24a759c7a-0 -->Exactly one work argument is required, and it must be the last argument description. The remaining argument descriptions update state for that work.<!-- d3d12-review-inline:end:indirect-execution:N-work-types:0:authored:migration-936f88f24a759c7a-0 --></ins>

<!-- d3d12-review-alert:begin:indirect-execution:N-work-types:1:authored:migration-767dc7f7d9a88ed5-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Final work argument | Root argument bind point | Operation and requirements |
> |---|---|---|
> | `DRAW` / `DRAW_INDEXED` | Graphics | [Direct draws and IA/VS state](vertex-processing.md#direct-draws), [graphics pipelines](pipeline-state.md#graphics-description) |
> | `DISPATCH` | Compute | [Compute stage](compute.md#stage-model), [Dispatch](compute.md#dispatch), [grid dimensions](compute.md#shared-grid-limits) |
> | `DISPATCH_MESH` | Graphics | [MeshShaderTier and shader requirements](amplification-and-mesh-shaders.md#availability), [DispatchMesh](amplification-and-mesh-shaders.md#dispatchmesh), [Amplification shader payload and child grid](amplification-and-mesh-shaders.md#payload-and-amplification), [common grid limits](compute.md#shared-grid-limits) |
> | `DISPATCH_RAYS` | Compute | [Raytracing tier 1.1](devices-and-capabilities.md#d3d12_raytracing_tier), [DispatchRays](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays), [descriptor and shader table limits](raytracing-pipelines.md#d3d12_dispatch_rays_desc) |

<!-- d3d12-review-alert:end:indirect-execution:N-work-types:1:authored:migration-767dc7f7d9a88ed5-0 -->

<a id="indirect-argument-desc"></a>

### D3D12_INDIRECT_ARGUMENT_DESC

```cpp
typedef struct D3D12_INDIRECT_ARGUMENT_DESC
{
    D3D12_INDIRECT_ARGUMENT_TYPE Type;

    union
    {
        struct
        {
            UINT Slot;
        } VertexBuffer;

        struct
        {
            UINT RootParameterIndex;
            UINT DestOffsetIn32BitValues;
            UINT Num32BitValuesToSet;
        } Constant;

        struct
        {
            UINT RootParameterIndex;
        } ConstantBufferView;

        struct
        {
            UINT RootParameterIndex;
        } ShaderResourceView;

        struct
        {
            UINT RootParameterIndex;
        } UnorderedAccessView;

        // Tier 1.1 support
        struct
        {
            UINT RootParameterIndex;
            UINT DestOffsetIn32BitValues;
        } IncrementingConstant;
    };
} D3D12_INDIRECT_ARGUMENT_DESC;
```

#### Members

| Member | Description |
| --- | --- |
| [`Type`](#indirect-argument-type) | A single `D3D12_INDIRECT_ARGUMENT_TYPE` enumeration constant. |
| `VertexBuffer.Slot` | Specifies the slot containing the vertex buffer address. |
| `Constant.RootParameterIndex` | Specifies the root index of the constant. |
| `Constant.DestOffsetIn32BitValues` | The offset, in 32-bit values, to set the first constant of the group. Supports multi-value constants at a given root index. |
| `Constant.Num32BitValuesToSet` | The number of 32-bit constants that are set at the given root index. |
| `ConstantBufferView.RootParameterIndex` | Specifies the root index of the CBV. |
| `ShaderResourceView.RootParameterIndex` | Specifies the root index of the SRV. |
| `UnorderedAccessView.RootParameterIndex` | Specifies the root index of the UAV. |
| `IncrementingConstant.RootParameterIndex` | <ins><!-- d3d12-review-inline:begin:indirect-execution:P-argument-members:18 -->Specifies the [root constant](#incrementing-constant) parameter index.<!-- d3d12-review-inline:end:indirect-execution:P-argument-members:18 --></ins> |
| `IncrementingConstant.DestOffsetIn32BitValues` | <ins><!-- d3d12-review-inline:begin:indirect-execution:P-argument-members:20:authored:migration-327cf168c0863df5-0 -->Specifies the single 32-bit constant to update within that parameter.<!-- d3d12-review-inline:end:indirect-execution:P-argument-members:20:authored:migration-327cf168c0863df5-0 --></ins> |

<a id="incrementing-constant"></a>

### ExecuteIndirect tiers and incrementing constant

```cpp
typedef enum D3D12_EXECUTE_INDIRECT_TIER
{
    D3D12_EXECUTE_INDIRECT_TIER_1_0 = 10,
    D3D12_EXECUTE_INDIRECT_TIER_1_1 = 11,
} D3D12_EXECUTE_INDIRECT_TIER;
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:D-feature-tiers:0 -->All D3D12 devices support tier 1.0.<!-- d3d12-review-inline:end:indirect-execution:D-feature-tiers:0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:D-feature-tiers:1 -->Tier 1.1 adds support for an incrementing constant. Device support for tier 1.1 is reported in [`D3D12_FEATURE_DATA_D3D12_OPTIONS21::ExecuteIndirectTier`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options21), queried with `D3D12_FEATURE_D3D12_OPTIONS21` via [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).<!-- d3d12-review-inline:end:indirect-execution:D-feature-tiers:1 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:D-increment:1:modified:opus-increment-opening -->`D3D12_INDIRECT_ARGUMENT_TYPE_INCREMENTING_CONSTANT` makes the system update a specified root constant for each executed command.<!-- d3d12-review-inline:end:indirect-execution:D-increment:1:modified:opus-increment-opening --></ins>  The configuration of the update is in the `IncrementingConstant` union entry of [`D3D12_INDIRECT_ARGUMENT_DESC`](#indirect-argument-desc).

The counter is a 32-bit `UINT`. For a given `ExecuteIndirect` call, the value starts at `0` for the first command and increments by `1` for each subsequent command.

From the shader point of view, accessing this is simply a matter of accessing the corresponding root constant.

A command signature can contain at most one incrementing constant.

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:constant-destination -->`RootParameterIndex` must name a root constant parameter, and `DestOffsetIn32BitValues` selects one value within it. The incrementing constant occupies no [argument buffer space](#argument-records) but counts as one argument description.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:constant-destination --></ins>

<a id="argument-records"></a>

## Argument records and packing

<ins><!-- d3d12-review-inline:begin:indirect-execution:D-packing:0 -->The ordering of arguments within an indirect argument buffer is defined
to exactly match the order of arguments specified in
`D3D12_COMMAND_SIGNATURE_DESC::pArgumentDescs`. All of the arguments for 1
draw/dispatch call within an indirect argument buffer are tightly
packed.<!-- d3d12-review-inline:end:indirect-execution:D-packing:0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-layout-table:0:authored:migration-28df9e353f0c1722-0 -->Each record stores only the payload for each argument description, not the description itself.<!-- d3d12-review-inline:end:indirect-execution:N-layout-table:0:authored:migration-28df9e353f0c1722-0 --></ins>

<!-- d3d12-review-alert:begin:indirect-execution:N-layout-table:1:authored:migration-7caa6784cfb975b1-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Argument type (prefix `D3D12_INDIRECT_ARGUMENT_TYPE_`) | Payload in one record | Bytes |
> |---|---|---:|
> | `DRAW` | [`D3D12_DRAW_ARGUMENTS`](#draw-arguments) | 16 |
> | `DRAW_INDEXED` | [`D3D12_DRAW_INDEXED_ARGUMENTS`](#draw-indexed-arguments) | 20 |
> | `DISPATCH` | [`D3D12_DISPATCH_ARGUMENTS`](#dispatch-arguments) | 12 |
> | `VERTEX_BUFFER_VIEW` | [`D3D12_VERTEX_BUFFER_VIEW`](vertex-processing.md#d3d12_vertex_buffer_view) | 16 |
> | `INDEX_BUFFER_VIEW` | [`D3D12_INDEX_BUFFER_VIEW`](vertex-processing.md#d3d12_index_buffer_view) | 16 |
> | `CONSTANT` | `Constant.Num32BitValuesToSet` consecutive 32-bit values | `4 * Num32BitValuesToSet` |
> | `CONSTANT_BUFFER_VIEW`, `SHADER_RESOURCE_VIEW`, `UNORDERED_ACCESS_VIEW` | One `D3D12_GPU_VIRTUAL_ADDRESS` | 8 each |
> | `DISPATCH_RAYS` | [`D3D12_DISPATCH_RAYS_DESC`](#ray-arguments), including its trailing structure padding | 104 |
> | `DISPATCH_MESH` | [`D3D12_DISPATCH_MESH_ARGUMENTS`](#mesh-arguments) | 12 |
> | `INCREMENTING_CONSTANT` | [No argument buffer payload](#incrementing-constant) | 0 |

<!-- d3d12-review-alert:end:indirect-execution:N-layout-table:1:authored:migration-7caa6784cfb975b1-0 -->

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-layout-table:2:authored:migration-1c5c895f2f3b4b5f-0 -->Argument offsets are the prefix sum of these payload sizes in descriptor order. There is no implicit alignment gap between arguments, including before an eight-byte GPU virtual address. [`ByteStride`](#command-signature-desc) must be four-byte aligned and at least the sum of the payload sizes. Additional bytes may occur after the argument payload and before the next record.<!-- d3d12-review-inline:end:indirect-execution:N-layout-table:2:authored:migration-1c5c895f2f3b4b5f-0 --></ins>

### Vertex and index buffer arguments

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:buffer-views -->`VERTEX_BUFFER_VIEW` sets the [vertex buffer view](vertex-processing.md#d3d12_vertex_buffer_view) in the slot specified by `VertexBuffer.Slot`. `INDEX_BUFFER_VIEW` sets the [index buffer view](vertex-processing.md#d3d12_index_buffer_view) for the indexed draw.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:buffer-views --></ins>

```cpp
typedef struct D3D12_VERTEX_BUFFER_VIEW
{
    D3D12_GPU_VIRTUAL_ADDRESS BufferLocation;
    UINT SizeInBytes;
    UINT StrideInBytes;
} D3D12_VERTEX_BUFFER_VIEW;
```

```cpp
typedef struct D3D12_INDEX_BUFFER_VIEW
{
    D3D12_GPU_VIRTUAL_ADDRESS BufferLocation;
    UINT SizeInBytes;
    DXGI_FORMAT Format;
} D3D12_INDEX_BUFFER_VIEW;
```

### Root arguments

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:root-payload -->`CONSTANT` sets `Num32BitValuesToSet` consecutive 32-bit values starting at `DestOffsetIn32BitValues` in the selected root parameter. `CONSTANT_BUFFER_VIEW`, `SHADER_RESOURCE_VIEW` and `UNORDERED_ACCESS_VIEW` each set a [root descriptor](binding.md#root-descriptors) to the GPU virtual address in the record. The [final work argument](#work-types) determines whether these updates and the [incrementing constant](#incrementing-constant) apply to graphics or compute root arguments.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:root-payload --></ins>

### Draw record semantics

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-draw-equivalence:0:authored:migration-1272f23b764a4c18-0 -->Each draw record has the semantics of [DrawInstanced](vertex-processing.md#drawinstanced) or [DrawIndexedInstanced](vertex-processing.md#drawindexedinstanced) with the field values in the record. A zero per-instance count or zero `InstanceCount` generates no primitives, but counts as a record in the indirect command sequence. These draws use the same [address generation](vertex-processing.md#address-generation), [generated identifiers](vertex-processing.md#generated-identifiers), [input fetching and bounds](vertex-processing.md#fetching-rules) and [format conversion](vertex-processing.md#conversion) as direct draws. Argument buffer fetch bounds are distinct from vertex/index data fetch bounds.<!-- d3d12-review-inline:end:indirect-execution:N-draw-equivalence:0:authored:migration-1272f23b764a4c18-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-8.7:3 -->If the address range in the buffer where the draw or indexed draw parameters will be fetched from would go out of bounds of the buffer, behavior is undefined. D3D12's [recording time extent validation](#execute-validation) checks the range selected by `MaxCommandCount`. A smaller GPU count is not a substitute for that validation.<!-- d3d12-review-inline:end:indirect-execution:A-8.7:3 --></ins>

<a id="draw-arguments"></a>

#### Non-indexed draw fields

```cpp
typedef struct D3D12_DRAW_ARGUMENTS
{
    UINT VertexCountPerInstance;
    UINT InstanceCount;
    UINT StartVertexLocation;
    UINT StartInstanceLocation;
} D3D12_DRAW_ARGUMENTS;
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-8.7:0 -->`DRAW` consumes the following `D3D12_DRAW_ARGUMENTS` fields, in order:<!-- d3d12-review-inline:end:indirect-execution:A-8.7:0 --></ins>

| Field | Meaning |
|---|---|
| `VertexCountPerInstance` | How many vertices to read sequentially from Buffer(s) marked as Vertex Data (same set repeated for each Instance). |
| `InstanceCount` | How many Instances to render. |
| `StartVertexLocation` | Which Vertex to start at in each Buffer marked as Vertex Data (for each Instance). |
| `StartInstanceLocation` | Which Instance to start sequentially fetching from in each Buffer marked as Instance Data. |

<a id="draw-indexed-arguments"></a>

#### Indexed draw fields

```cpp
typedef struct D3D12_DRAW_INDEXED_ARGUMENTS
{
    UINT IndexCountPerInstance;
    UINT InstanceCount;
    UINT StartIndexLocation;
    INT  BaseVertexLocation;
    UINT StartInstanceLocation;
} D3D12_DRAW_INDEXED_ARGUMENTS;
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-8.8:0 -->`DRAW_INDEXED` consumes the following `D3D12_DRAW_INDEXED_ARGUMENTS` fields, in order:<!-- d3d12-review-inline:end:indirect-execution:A-8.8:0 --></ins>

| Field | Meaning |
|---|---|
| `IndexCountPerInstance` | How many indices to read sequentially from the Index Buffer (same set repeated for each Instance). |
| `InstanceCount` | How many Instances to render. |
| `StartIndexLocation` | Which Index to start at in the Index Buffer (for each Instance). |
| `BaseVertexLocation` | Which Vertex in each buffer marked as Vertex Data to consider as Index "0". Note that this value is signed. A negative BaseVertexLocation allows, for example, the first vertex to be referenced by an index value > 0. |
| `StartInstanceLocation` | Which Instance to start sequentially fetching from in each Buffer marked as Instance Data. |

<a id="dispatch-arguments"></a>

### Dispatch fields and deferred reads

```cpp
typedef struct D3D12_DISPATCH_ARGUMENTS
{
    UINT ThreadGroupCountX;
    UINT ThreadGroupCountY;
    UINT ThreadGroupCountZ;
} D3D12_DISPATCH_ARGUMENTS;
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5:0 -->`DISPATCH` takes the information about how many thread groups to dispatch from a buffer on the GPU. The GPU reads the parameters when it executes the command. Another GPU operation may have written them after the CPU recorded `ExecuteIndirect`.<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5:0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5:1 -->At the dispatch argument offset, the GPU reads `ThreadGroupCountX`, `ThreadGroupCountY` and `ThreadGroupCountZ` as the numbers of thread groups along the three axes.<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5:1 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5:2 -->If any of the dispatch arguments are 0, the dispatch does nothing. The [ordinary limit](compute.md#shared-grid-limits) is 65,535 groups per axis. Devices that support expanded one-dimensional dispatch allow a larger X dimension when `Y=Z=1`. Values larger than the applicable dimension bound produce undefined behavior. The pipeline and root arguments must satisfy the requirements of [Dispatch](compute.md#dispatch).<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5:2 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5:3 -->If the address range in the buffer where dispatch parameters will be fetched from goes out of bounds of the buffer, or the starting offset is not 4-byte aligned, behavior is undefined. The runtime [validates the offset and extent](#execute-validation) at recording time.<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5:3 --></ins>

<a id="mesh-arguments"></a>

### Mesh dispatch arguments

```cpp
typedef struct D3D12_DISPATCH_MESH_ARGUMENTS
{
    UINT ThreadGroupCountX;
    UINT ThreadGroupCountY;
    UINT ThreadGroupCountZ;
} D3D12_DISPATCH_MESH_ARGUMENTS;
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:mesh -->`ThreadGroupCountX`, `ThreadGroupCountY` and `ThreadGroupCountZ` give the group counts along each axis for [DispatchMesh](amplification-and-mesh-shaders.md#dispatchmesh). Each record must satisfy the [mesh grid limits](compute.md#shared-grid-limits), including `X*Y*Z < 2^22`. The expanded X limit requires `Y=Z=1`. An [amplification shader child grid](amplification-and-mesh-shaders.md#payload-and-amplification) is distinct from the indirect parent grid.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:mesh --></ins>

<a id="ray-arguments"></a>

### Ray dispatch arguments

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:rays -->Indirect [DispatchRays](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays) requires [raytracing tier 1.1](devices-and-capabilities.md#d3d12_raytracing_tier). Each record must meet the [D3D12_DISPATCH_RAYS_DESC](raytracing-pipelines.md#d3d12_dispatch_rays_desc) shader table alignment, stride and extent requirements and its `Width*Height*Depth` limits. `ExecuteIndirect` uses the most recent [pipeline stack size setting](raytracing-pipelines.md#id3d12stateobjectpropertiessetpipelinestacksize-behavior) at the time the call is recorded.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:rays --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-layout-table:3:authored:migration-dbbe3f6b28affe36-0 -->Within `D3D12_DISPATCH_RAYS_DESC`, `RayGenerationShaderRecord` occupies bytes 0–15. `MissShaderTable`, `HitGroupTable` and `CallableShaderTable` occupy 16–39, 40–63 and 64–87. `Width`, `Height` and `Depth` occupy 88–91, 92–95 and 96–99. Bytes 100–103 are trailing structure padding. The ranges store `StartAddress`, then `SizeInBytes`, and, where present, `StrideInBytes`, each as 64-bit values. Tightly packed argument concatenation does not remove padding *inside* the public payload structure. A host C++ aggregate can also introduce padding *between* its members. Such padding must not be mistaken for the signature-defined layout. Serialize to the prescribed offsets or make the host layout match them.<!-- d3d12-review-inline:end:indirect-execution:N-layout-table:3:authored:migration-dbbe3f6b28affe36-0 --></ins>

When a command signature configured for `DispatchRays` is passed to `ExecuteIndirect`, a raytracing pipeline state must be currently set on the command list. Otherwise behavior is undefined.

It is invalid for an application to modify the contents of [shader tables](raytracing-pipelines.md#shader-tables) from an `ExecuteIndirect` call if that `ExecuteIndirect` call references the same shader tables (e.g. via `DispatchRays`).

<a id="createcommandsignature"></a>

## ID3D12Device::CreateCommandSignature

### Declaration

```cpp
HRESULT CreateCommandSignature(
    const D3D12_COMMAND_SIGNATURE_DESC* pDesc,
    ID3D12RootSignature* pRootSignature,
    REFIID riid,
    void** ppvCommandSignature
    );
```

### Behavior

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-create-behavior:0:authored:migration-e2c964b8a0e60a95-0 -->`CreateCommandSignature` creates an [`ID3D12CommandSignature`](#command-signatures) from the ordered argument descriptions. The runtime copies the argument descriptions during creation.<!-- d3d12-review-inline:end:indirect-execution:N-create-behavior:0:authored:migration-e2c964b8a0e60a95-0 --></ins>

### Parameters

| Parameter | Description |
| --- | --- |
| [`pDesc`](#command-signature-desc) | [in] Describes the command signature to be created. |
| [`pRootSignature`](binding.md#root-signatures) | [in, optional] Specifies the root signature that the command signature applies to. <ins><!-- d3d12-review-inline:begin:indirect-execution:P-create-parameters:7 -->The root signature must be specified if and only if the command signature changes one of the root arguments. Vertex buffer or index buffer changes alone do not require a root signature.<!-- d3d12-review-inline:end:indirect-execution:P-create-parameters:7 --></ins> |
| `riid` | <ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:modified:iid -->The globally unique identifier (GUID) for the command signature interface. For example, `__uuidof(ID3D12CommandSignature)` gives the GUID of [`ID3D12CommandSignature`](#command-signatures).<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:modified:iid --></ins> |
| [`ppvCommandSignature`](#command-signatures) | <ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:modified:object-output -->[out, optional] If non-null, receives a pointer to the created command signature on success.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:modified:object-output --></ins> |

### Return values

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-create-return:0:authored:migration-25a863b4c0548df4-0 -->The method returns `S_OK` on successful object creation and `E_INVALIDARG` for an invalid command signature description. Other object allocation/device errors follow the [D3D12 return code contract](devices-and-capabilities.md#api-result-codes).<!-- d3d12-review-inline:end:indirect-execution:N-create-return:0:authored:migration-25a863b4c0548df4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-create-return:1:authored:migration-49967b6eff16b6a9-0 -->When `ppvCommandSignature` is null, the method performs all command signature description checks without creating an object. It returns `S_FALSE` for a valid description and fails with `E_INVALIDARG` for an invalid one.<!-- d3d12-review-inline:end:indirect-execution:N-create-return:1:authored:migration-49967b6eff16b6a9-0 --></ins>

<a id="signature-validation"></a>

### Runtime validation

The runtime validates the following:

- <ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:modified:work-validation -->Exactly one entry defines the [work operation](#work-types). This entry must come last.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:modified:work-validation --></ins>

- `ByteStride` is 4-byte aligned and large enough to hold all [argument payloads](#argument-records).

- The root signature is specified if and only if the command signature
    indicates that one of the root arguments changes.

- All resource bindings are compatible with the root signature.

- Root parameter slots do not exceed the range defined by the root signature.

- Entries that reference root parameter slots are sorted from smallest to largest root parameter index.

- <ins><!-- d3d12-review-inline:begin:indirect-execution:D-validation:1:occurrence:e43a0c2dfde3-1 -->Each root view parameter slot is defined no more than once. Multiple constant entries may target non-overlapping ranges of one root constant parameter.<!-- d3d12-review-inline:end:indirect-execution:D-validation:1:occurrence:e43a0c2dfde3-1 --></ins>

- <ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:root-validation -->A root CBV, SRV or UAV entry must target the corresponding [root descriptor](binding.md#root-descriptors) type, not a descriptor table. Root index ordering applies to entries that reference root parameters, not to the numeric enum values or vertex buffer slot numbers.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:root-validation --></ins>

- <ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:ranges -->Constant and incrementing constant entries must target a root constant parameter. Within each such parameter, entries are sorted from smallest to largest `DestOffsetIn32BitValues` and must not overlap. `DestOffsetIn32BitValues + Num32BitValuesToSet` must fit within the parameter. An [incrementing constant](#incrementing-constant) occupies one destination value, requires tier 1.1 and may occur at most once per signature.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:ranges --></ins>

- `Num32BitValuesToSet` must be greater than 0.

- <ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:slots -->Vertex buffer slots are in the range 0–31. No vertex buffer slot is changed more than once.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:slots --></ins>

- Only one index buffer change per command signature is allowed.

- <ins><!-- d3d12-review-inline:begin:indirect-execution:D-validation:1:occurrence:0fcea1a56f6a-0 -->A `D3D12_INDIRECT_ARGUMENT_TYPE_INDEX_BUFFER_VIEW` entry can only be<!-- d3d12-review-inline:end:indirect-execution:D-validation:1:occurrence:0fcea1a56f6a-0 --></ins>
    present if there is also a
    `D3D12_INDIRECT_ARGUMENT_TYPE_DRAW_INDEXED` present.

- <ins><!-- d3d12-review-inline:begin:indirect-execution:D-validation:1:occurrence:198ac4fbc066-2 -->If `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH` or `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS` is used, then vertex and index buffer<!-- d3d12-review-inline:end:indirect-execution:D-validation:1:occurrence:198ac4fbc066-2 --></ins>
    bindings cannot be changed.

<a id="executeindirect"></a>

## ID3D12GraphicsCommandList::ExecuteIndirect

### Declaration

```cpp
void ExecuteIndirect(
    ID3D12CommandSignature* pCommandSignature,
    UINT MaxCommandCount,
    ID3D12Resource* pArgumentBuffer,
    UINT64 ArgumentBufferOffset,
    ID3D12Resource* pCountBuffer,
    UINT64 CountBufferOffset
    );
```

### Behavior

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:record -->`ExecuteIndirect` records a sequence of commands described by [`pCommandSignature`](#command-signatures). The GPU reads the [argument records](#argument-records) and the optional count when it executes the sequence.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:record --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:modified:count -->If `pCountBuffer` is `NULL`, `MaxCommandCount` specifies the exact number of records to execute. Otherwise the number is the minimum of `MaxCommandCount` and the 32-bit unsigned integer in `pCountBuffer` at `CountBufferOffset`.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:modified:count --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-execute-parameters:1:authored:migration-6808179873361f4a-0 -->`MaxCommandCount` counts records, not vertices, instances, compute groups, amplification shader child groups or rays. For example, a GPU count of `0xffffffff` with `MaxCommandCount=3` executes at most three records.<!-- d3d12-review-inline:end:indirect-execution:N-execute-parameters:1:authored:migration-6808179873361f4a-0 --></ins>

### Parameters

<!-- d3d12-review-context:begin:indirect-execution:editorial-20261217:0:authored:execute-parameters -->
| Parameter | Description |
| --- | --- |
| [`pCommandSignature`](#command-signatures) | Required command signature that defines the interpretation of every record, the final work type and the affected bind point. |
| `MaxCommandCount` | Maximum number of records, or the exact record count when there is no count buffer. |
| `pArgumentBuffer` | Required buffer resource containing the signature-defined records. |
| `ArgumentBufferOffset` | Byte offset to the first record. Must be four-byte aligned. |
| `pCountBuffer` | Optional buffer resource containing one 32-bit unsigned command count at `CountBufferOffset`. It may be the same resource as `pArgumentBuffer`. |
| `CountBufferOffset` | Byte offset to the four-byte count value. Must be four-byte aligned. Must be zero when `pCountBuffer` is null. |
<!-- d3d12-review-context:end:indirect-execution:editorial-20261217:0:authored:execute-parameters -->

### Return values

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:record-errors -->None. The command list reports recording errors through [`Close`](execution.md#close).<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:record-errors --></ins>

<a id="recording-contexts"></a>

<a id="recording-contexts-predication-and-statistics"></a>

### Recording contexts

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-contexts:0:authored:migration-7bdcf131da1ff9f0-0 -->`ExecuteIndirect` is recorded on DIRECT or COMPUTE command lists, with the restricted BUNDLE form below. It is not supported on COPY or video command lists. A COMPUTE list accepts the compute work types `DISPATCH` and supported `DISPATCH_RAYS`, not graphics draw or mesh work. DIRECT lists require the pipeline appropriate to the signature's final command.<!-- d3d12-review-inline:end:indirect-execution:N-contexts:0:authored:migration-7bdcf131da1ff9f0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:node -->The executing command list must be compatible with the command signature’s [`NodeMask`](#command-signature-desc).<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:node --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-debug:0:authored:migration-2c081dd9a4180611-0 -->If the signature changes root arguments, the root signature set on the command list at the corresponding graphics or compute bind point must match the root signature of the command signature. This match requirement is distinct from the work pipeline's root signature compatibility requirement. A signature with no root changes has no associated root signature, but its work command still requires its normal pipeline and root bindings.<!-- d3d12-review-inline:end:indirect-execution:N-debug:0:authored:migration-2c081dd9a4180611-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:bundle -->In a [bundle](command-list-state.md#indirect), `pCountBuffer` must be null and the command signature must contain exactly one argument description: the work operation alone. An incrementing constant counts as a second description even though it occupies no bytes. The [work operation](#work-types) must itself support bundles.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:bundle --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:pass -->Inside an open [render pass](output-merger.md#render-pass-operation-surface), argument and count reads must not consume writes from that pass. Indirect `DISPATCH` and `DISPATCH_RAYS` are forbidden, like their direct forms.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:pass --></ins>

<a id="execution-algorithm"></a>

### Execution algorithm

The semantics of this API are defined with the following pseudo-code:

Non-`NULL` `pCountBuffer`:

```cpp
// Read command count out of count buffer
UINT CommandCount = pCountBuffer->ReadUINT32(CountBufferOffset);
CommandCount = min(CommandCount, MaxCommandCount);

// Get pointer to first command argument
BYTE* Arguments = pArgumentBuffer->GetBase() + ArgumentBufferOffset;

for(UINT CommandIndex = 0; CommandIndex < CommandCount; CommandIndex++)
{
    // Interpret the data contained in *Arguments
    // according to the command signature
    pCommandSignature->Interpret(Arguments);
    Arguments += pCommandSignature->GetByteStride();
}
```

`NULL` `pCountBuffer`:

```cpp

// Get pointer to first command argument
BYTE* Arguments = pArgumentBuffer->GetBase() + ArgumentBufferOffset;

for(UINT CommandIndex = 0; CommandIndex < MaxCommandCount;CommandIndex++)
{
  // Interpret the data contained in *Arguments
  // according to the command signature
  pCommandSignature->Interpret(Arguments);
  Arguments += pCommandSignature->GetByteStride();
}
```

### State effects, predication and statistics

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-zero-state:0:authored:migration-b867edcd6379349b-0 -->A command count of zero executes no records. A record whose direct workload launches no primitives, groups or rays occupies its place in the sequence and advances the [incrementing constant](#incrementing-constant) for the next record. After the call, [the bindings affected by the signature are reset](command-list-state.md#indirect) even when no records execute or generated work is predicated off. Unaffected bindings are unchanged.<!-- d3d12-review-inline:end:indirect-execution:N-zero-state:0:authored:migration-b867edcd6379349b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-contexts:3:authored:migration-8abbabfbb3240b2a-0 -->[Predication's operation matrix](counters-queries-and-predication.md#predication-operation-matrix) classifies `ExecuteIndirect` as a wrapper: eligible generated GPU work honors the predicate. The 64-bit predicate value and comparison are defined by [predicate state](counters-queries-and-predication.md#predicate-state), separately from the 32-bit command count.<!-- d3d12-review-inline:end:indirect-execution:N-contexts:3:authored:migration-8abbabfbb3240b2a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:statistics -->Queries measure generated work according to their type: [occlusion](counters-queries-and-predication.md#occlusion), [pipeline statistics](counters-queries-and-predication.md#pipeline-statistics), [mesh statistics](counters-queries-and-predication.md#mesh-statistics), [culled primitives](counters-queries-and-predication.md#culled-primitives) or [stream output statistics](counters-queries-and-predication.md#stream-output-statistics). They do not count a single aggregate `ExecuteIndirect` invocation. Runtime or driver implementation shaders do not count as application draws or dispatches.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:statistics --></ins>

<a id="execute-validation"></a>

### Runtime validation and byte extents

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-execute-validation:0:authored:migration-1d463c761f4e2b02-0 -->The runtime validates four-byte alignment of both byte offsets, buffer resource dimensions, the argument buffer extent implied by the maximum command count and signature stride, count buffer extent when present, command list type and command signature node compatibility.<!-- d3d12-review-inline:end:indirect-execution:N-execute-validation:0:authored:migration-1d463c761f4e2b02-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-execute-validation:1:authored:migration-ab691565f73cefbc-0 -->Let `S` be `ByteStride`, `P` the sum of the [payload byte sizes](#argument-records), `M` be `MaxCommandCount`, `A` be `ArgumentBufferOffset` and `W` the argument buffer's byte width. For nonzero `M`, the argument range must satisfy:<!-- d3d12-review-inline:end:indirect-execution:N-execute-validation:1:authored:migration-ab691565f73cefbc-0 --></ins>

```text
A + (M - 1) * S + P <= W
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-execute-validation:3:authored:migration-7d2b2fa934d9e84f-0 -->The arithmetic must not overflow. The payload of the last record must fit. Record-end padding after that final payload need not exist. For a present count buffer of width `C`, the selected four bytes require `CountBufferOffset + 4 <= C`, without overflow. These checks use the maximum API count, not `min(MaxCommandCount, GPUCount)`. When `MaxCommandCount` is zero, the runtime skips argument range size validation. Alignment, buffer type and recording context requirements remain. A present count buffer still designates a valid four-byte count.<!-- d3d12-review-inline:end:indirect-execution:N-execute-validation:3:authored:migration-7d2b2fa934d9e84f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-execute-validation:5:authored:migration-0de0462ef396ca23-0 -->Argument and count storage must support indirect argument reads under the [heap access rules](resources.md#heap-types). In particular, a `READBACK` heap's fixed `COPY_DEST` usage does not satisfy indirect argument access. Protected argument and count buffers are prohibited.<!-- d3d12-review-inline:end:indirect-execution:N-execute-validation:5:authored:migration-0de0462ef396ca23-0 --></ins>

<a id="execute-debug"></a>
<a id="debug-layer-validation-and-gpu-data"></a>

### Debug layer validation

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:debug -->The debug layer checks the argument and count resources for indirect argument access and checks the selected pipeline and root state.<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:debug --></ins>

<a id="gpu-argument-data"></a>

### GPU argument data

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:gpu-views -->[Vertex and index buffer views](vertex-processing.md#buffer-views) in a record use the same fields as direct bindings. Index buffer payloads must specify a valid [index format](vertex-processing.md#d3d12_index_buffer_view). Signature creation cannot inspect GPU-resident `Format` values. The [root descriptor rules](binding.md#root-descriptors) determine the permitted interpretations and address alignment for each root view, including [acceleration structure SRVs](binding.md#acceleration-structure-srv).<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:gpu-views --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-debug:2:authored:migration-cfa092988c8ee078-0 -->The application must ensure that each non-null GPU address in a record identifies accessible storage and satisfies the operation’s subresource, access and lifetime requirements. Null bindings have the same meaning and requirements as the corresponding direct view or root binding. [GetGPUVirtualAddress](resources.md#resource-gpu-address) supplies buffer addresses. Offsets added to these addresses must preserve the alignment required for the [vertex or index buffer view](vertex-processing.md#buffer-views) or [root descriptor](binding.md#root-descriptors). The argument buffer’s four-byte offset alignment is separate from the alignment of the GPU addresses stored in it. Shader table addresses must meet the [raytracing alignment and bounds](raytracing-pipelines.md#d3d12_dispatch_rays_desc) requirements.<!-- d3d12-review-inline:end:indirect-execution:N-debug:2:authored:migration-cfa092988c8ee078-0 --></ins>

<a id="argument-initialization"></a>

### Argument initialization and synchronization

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-sync:0:authored:migration-06a02f3be9c9c4b8-0 -->Argument and count buffers hold control data in ordinary D3D12 buffer resources. No special indirect argument resource creation flag is required.<!-- d3d12-review-inline:end:indirect-execution:N-sync:0:authored:migration-06a02f3be9c9c4b8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5.1:0 -->Parameters to indirect draws/dispatches can be initialized via standard ways of writing data into buffers, such as copy commands or rendering.<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5.1:0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-sync:1:authored:migration-ddccb24d6d4856fb-0 -->CPU writes use [Map/Unmap and CPU access rules](resources.md#cpu-access). GPU producers use the applicable copy or shader write contracts. For work on different queues, [queue waits](execution.md#queue-waits) can order production before indirect reads. Neither a command count nor CPU recording order alone synchronizes those accesses.<!-- d3d12-review-inline:end:indirect-execution:N-sync:1:authored:migration-ddccb24d6d4856fb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:enhanced -->With enhanced [buffer barriers](synchronization.md#d3d12_buffer_barrier), argument and count buffers use [`D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT`](synchronization.md#barrier-access) and the [compatible](synchronization.md#access-sync-compatibility) [`D3D12_BARRIER_SYNC_EXECUTE_INDIRECT`](synchronization.md#barrier-sync) scope on [supporting queues](synchronization.md#queue-compatibility). Buffers have no [texture layout transition](synchronization.md#layout-access-compatibility).<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:enhanced --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:editorial-20261217:0:authored:legacy -->The legacy alternative uses `D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT` for argument and count reads, with applicable [transition/UAV barriers](synchronization.md#legacy-barriers) and [promotion/decay](synchronization.md#legacy-promotion-and-decay).<!-- d3d12-review-inline:end:indirect-execution:editorial-20261217:0:authored:legacy --></ins>

#### Variable-length data

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5.1:1 -->Counter-based scenarios involve a variable amount of data that has been written to a buffer, via pixel shader/compute shader unordered access views with append or counter semantics. One might want to issue an indirect draw/dispatch in such a way that all of the entries in a variable length array of structures written to a buffer are fed back into the pipeline.<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5.1:1 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5.1:2 -->The application allocates the [32-bit UAV counter storage](counters-queries-and-predication.md#application-counters) and supplies its [counter resource association](binding.md#buffer-uav). The application can copy the counter bytes with [CopyBufferRegion](resource-operations.md#copybufferregion), place them in a count buffer, or use shader work to produce workload arguments.<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5.1:2 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5.1:3 -->When a copied UAV count is used as a way to recirculate variable length arrays of structures back into the pipeline, the application must be aware that there is no indication of whether the buffer holding the variable length data ran out of space. If the count is too high for the amount of space in the buffer, it means that during initialization when the buffer got full, subsequent writes were discarded, yet the counter continues going. The intent here is to efficiently enable scenarios where the application knows the worst case amount of data that could be written and allocates appropriately (or is otherwise somehow robust to having the last elements missing due to buffer full). Calling an indirect draw with a vertex count that is too high behaves predictably — attempts to read past the end of a vertex buffer have well defined [input fetch bounds semantics](vertex-processing.md#bounds).<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5.1:3 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5.1:4 -->The indirect command count clamp limits the number of *records*, not a vertex/group/ray count in one record. Fetching an indirect argument record beyond its argument buffer is a different invalid range.<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5.1:4 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:A-18.6.5.1:5 -->[Stream output filled size storage](geometry-shaders-and-stream-output.md#filled-size) counts bytes, not command records. The application must produce the correctly interpreted draw or dispatch field values.<!-- d3d12-review-inline:end:indirect-execution:A-18.6.5.1:5 --></ins>

<a id="examples"></a>

## Worked command signature layouts

### One root constant per draw

For example, suppose an application wants a unique root constant to be
specified per draw call in the indirect argument buffer. The application
would create a command signature that enables the indirect argument
buffer to specify the following parameters per draw call:

- The value of 1 root constant

- Draw arguments (Vertex Count, Instance Count, ...)

<ins><!-- d3d12-review-inline:begin:indirect-execution:D-overview-example:2 -->The indirect argument buffer generated by the application would contain
an array of fixed-size records. Each structure corresponds to 1 draw
call. Each structure contains the value of the root constant followed by
the drawing arguments. The number of draw calls can be specified in a separate
GPU-visible buffer or by `MaxCommandCount`.<!-- d3d12-review-inline:end:indirect-execution:D-overview-example:2 --></ins>

<!-- d3d12-review-context:begin:indirect-execution:editorial-20261217:0:modified:overview-layout -->
| Draw record | First argument | Draw arguments in order |
| --- | --- | --- |
| 1 | Root constant at parameter index 1 | `VertexCountPerInstance`, `InstanceCount`, `StartVertexLocation`, `StartInstanceLocation` |
| 2 | Root constant at parameter index 1 | `VertexCountPerInstance`, `InstanceCount`, `StartVertexLocation`, `StartInstanceLocation` |
| 3 | Root constant at parameter index 1 | `VertexCountPerInstance`, `InstanceCount`, `StartVertexLocation`, `StartInstanceLocation` |
<!-- d3d12-review-context:end:indirect-execution:editorial-20261217:0:modified:overview-layout -->

<a id="example-indexed"></a>

### Indexed multidraw with record-end padding

In this example, the indirect argument buffer generated by the
application holds an array of 36-byte structures. Each structure only
contains the 5 parameters passed to `DrawIndexedInstanced` (plus padding).

The code to create the command signature description is:

```cpp
D3D12_INDIRECT_ARGUMENT_DESC Args[1] = {};
Args[0].Type = D3D12_INDIRECT_ARGUMENT_TYPE_DRAW_INDEXED;

D3D12_COMMAND_SIGNATURE_DESC ProgramDesc = {};
ProgramDesc.ByteStride = 36;
ProgramDesc.NumArgumentDescs = 1;
ProgramDesc.pArgumentDescs = Args;
```

The layout of a single structure within an indirect argument buffer is:

| Bytes | Field |
| --- | --- |
| 0–3 | `IndexCountPerInstance` |
| 4–7 | `InstanceCount` |
| 8–11 | `StartIndexLocation` |
| 12–15 | `BaseVertexLocation` |
| 16–19 | `StartInstanceLocation` |
| 20–35 | `Padding` |

<a id="example-root-vb"></a>

### Root constants and vertex buffer

In this example, each structure in an indirect argument buffer changes 2
root constants, changes 1 vertex buffer binding, and performs 1 non-indexed
draw. There is no padding between structures.

The code to create the command signature description is:

```cpp
D3D12_INDIRECT_ARGUMENT_DESC Args[4] = {};
Args[0].Type = D3D12_INDIRECT_ARGUMENT_TYPE_CONSTANT;
Args[0].Constant.RootParameterIndex = 2;
Args[0].Constant.DestOffsetIn32BitValues = 0;
Args[0].Constant.Num32BitValuesToSet = 1;
Args[1].Type = D3D12_INDIRECT_ARGUMENT_TYPE_CONSTANT;
Args[1].Constant.RootParameterIndex = 6;
Args[1].Constant.DestOffsetIn32BitValues = 0;
Args[1].Constant.Num32BitValuesToSet = 1;
Args[2].Type = D3D12_INDIRECT_ARGUMENT_TYPE_VERTEX_BUFFER_VIEW;
Args[2].VertexBuffer.Slot = 3;
Args[3].Type = D3D12_INDIRECT_ARGUMENT_TYPE_DRAW;

D3D12_COMMAND_SIGNATURE_DESC ProgramDesc = {};
ProgramDesc.ByteStride = 40;
ProgramDesc.NumArgumentDescs = 4;
ProgramDesc.pArgumentDescs = Args;
```

The layout of a single structure within the indirect argument buffer is:

<!-- d3d12-review-alert:begin:indirect-execution:D-example-root-vb:4:modified:migration-5053159f7c74bb93-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Bytes | Field |
> | --- | --- |
> | 0–3 | Data for root parameter index 2 |
> | 4–7 | Data for root parameter index 6 |
> | 8–15 | Virtual address of VB (64-bit) |
> | 16–19 | VB size |
> | 20–23 | VB stride |
> | 24–27 | `VertexCountPerInstance` |
> | 28–31 | `InstanceCount` |
> | 32–35 | `StartVertexLocation` |
> | 36–39 | `StartInstanceLocation` |

<!-- d3d12-review-alert:end:indirect-execution:D-example-root-vb:4:modified:migration-5053159f7c74bb93-0 -->

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-example-root:0:authored:migration-71f6091f4dcd5da3-0 -->The root constant parameters at indices 2 and 6 must each have at least one value. Creating this signature requires that root signature. The [indexed draw signature](#example-indexed) requires null `pRootSignature`.<!-- d3d12-review-inline:end:indirect-execution:N-example-root:0:authored:migration-71f6091f4dcd5da3-0 --></ins>

<a id="driver-contract"></a>

## Driver and hardware responsibilities

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-ddi-intro:0:authored:migration-520ba17c883353f1-0 -->The runtime translates [CreateCommandSignature](#createcommandsignature) inputs into `D3D12DDIARG_CREATE_COMMAND_SIGNATURE_0001`. The DDI descriptor uses a driver root signature handle and resolved node mask.<!-- d3d12-review-inline:end:indirect-execution:N-ddi-intro:0:authored:migration-520ba17c883353f1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-ddi-intro:1:authored:migration-af6093c974c816c2-0 -->The `_0001` command signature creation DDIs and unversioned `PFND3D12DDI_EXECUTE_INDIRECT`, implementing [ExecuteIndirect](#executeindirect), are also used for ray dispatch, mesh dispatch and incrementing constant arguments.<!-- d3d12-review-inline:end:indirect-execution:N-ddi-intro:1:authored:migration-af6093c974c816c2-0 --></ins>

### Command signature creation

```cpp
typedef enum D3D12DDI_INDIRECT_ARGUMENT_TYPE
{
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_DRAW,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_DRAW_INDEXED,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_DISPATCH,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_VERTEX_BUFFER_VIEW,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_INDEX_BUFFER_VIEW,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_CONSTANT,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_CONSTANT_BUFFER_VIEW,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_SHADER_RESOURCE_VIEW,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_UNORDERED_ACCESS_VIEW,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_DISPATCH_MESH,
    D3D12DDI_INDIRECT_ARGUMENT_TYPE_INCREMENTING_CONSTANT,
} D3D12DDI_INDIRECT_ARGUMENT_TYPE;

typedef struct D3D12DDI_INDIRECT_ARGUMENT_DESC
{
    D3D12DDI_INDIRECT_ARGUMENT_TYPE Type;

    union
    {
        struct
        {
            UINT Slot;
        } VertexBuffer;

        struct
        {
            UINT RootParameterIndex;
            UINT DestOffsetIn32BitValues;
            UINT Num32BitValuesToSet;
        } Constant;

        struct
        {
            UINT RootParameterIndex;
        } ConstantBufferView;

        struct
        {
            UINT RootParameterIndex;
        } ShaderResourceView;

        struct
        {
            UINT RootParameterIndex;
        } UnorderedAccessView;

        // Tier 1.1 support
        struct
        {
            UINT RootParameterIndex;
            UINT DestOffsetIn32BitValues;
        } IncrementingConstant;
    };
} D3D12DDI_INDIRECT_ARGUMENT_DESC;

typedef struct D3D12DDIARG_CREATE_COMMAND_SIGNATURE_0001
{
    UINT ByteStride;
    UINT NumArgumentDescs;
    const D3D12DDI_INDIRECT_ARGUMENT_DESC* pArgumentDescs;
    D3D12DDI_HROOTSIGNATURE hRootSignature;
    UINT NodeMask;
} D3D12DDIARG_CREATE_COMMAND_SIGNATURE_0001;
```

<a id="driver-lifetime"></a>

<a id="driver-object-lifetime-and-execution-inputs"></a>

### Driver object lifetime

<a id="parameters-2"></a>

#### PFND3D12DDI_CALC_PRIVATE_COMMAND_SIGNATURE_SIZE_0001

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_COMMAND_SIGNATURE_SIZE_0001 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_COMMAND_SIGNATURE_0001* pArgs );
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:WE-signature-lifetime:0:authored:migration-bf010fc9f684bf0b-0 -->The runtime supplies the private storage reported by the sizing DDI through `D3D12DDI_HCOMMANDSIGNATURE`. The driver initializes that storage and must not free it.<!-- d3d12-review-inline:end:indirect-execution:WE-signature-lifetime:0:authored:migration-bf010fc9f684bf0b-0 --></ins>

<a id="parameters-3"></a>

#### PFND3D12DDI_CREATE_COMMAND_SIGNATURE_0001

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATE_COMMAND_SIGNATURE_0001 ) ( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_COMMAND_SIGNATURE_0001* pArgs, D3D12DDI_HCOMMANDSIGNATURE hCommandSignature );
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:WE-signature-inputs:0:authored:migration-6452626d7cbfe3c4-0 -->The driver copies any command signature creation metadata needed after the call. It must not retain `pArgumentDescs`. On failed creation, the driver unwinds its partial state and additional allocations.<!-- d3d12-review-inline:end:indirect-execution:WE-signature-inputs:0:authored:migration-6452626d7cbfe3c4-0 --></ins>

<a id="parameters-4"></a>

#### PFND3D12DDI_DESTROY_COMMAND_SIGNATURE

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_COMMAND_SIGNATURE ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HCOMMANDSIGNATURE hCommandSignature );
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:WE-signature-lifetime:1:authored:migration-f279f53238e0d6d4-0 -->The runtime calls `DestroyCommandSignature` only after successful creation. The driver releases driver-owned allocations without freeing runtime-supplied private storage. The runtime keeps the associated root signature alive for the command signature's lifetime.<!-- d3d12-review-inline:end:indirect-execution:WE-signature-lifetime:1:authored:migration-f279f53238e0d6d4-0 --></ins>

<a id="parameters-5"></a>

### PFND3D12DDI_EXECUTE_INDIRECT

```cpp
typedef struct D3D12DDIARG_HRESOURCE_PLACEMENT
{
    D3D12DDI_HRESOURCE hResource;
    UINT64             Offset;
} D3D12DDIARG_HRESOURCE_PLACEMENT;

typedef struct D3D12DDIARG_BUFFER_PLACEMENT
{
    union
    {
        D3D12DDIARG_HRESOURCE_PLACEMENT UMD;
    } BaseAddress;
} D3D12DDIARG_BUFFER_PLACEMENT;
```

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_EXECUTE_INDIRECT )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HCOMMANDSIGNATURE hCommandSignature,
    UINT MaxCommandCount,
    D3D12DDIARG_BUFFER_PLACEMENT ArgumentBuffer,
    D3D12DDIARG_BUFFER_PLACEMENT CountBuffer
    );
```

<ins><!-- d3d12-review-inline:begin:indirect-execution:WE-indirect-roles:0:authored:migration-b524fa1a8a4ddba2-0 -->`PFND3D12DDI_EXECUTE_INDIRECT` receives argument and count buffer placements by value. `BaseAddress.UMD` contains a driver resource handle and resource-relative byte offset. The no-count-buffer form has a null resource handle and zero offset.<!-- d3d12-review-inline:end:indirect-execution:WE-indirect-roles:0:authored:migration-b524fa1a8a4ddba2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:indirect-execution:N-ddi-execution:0:authored:migration-4233375c702aa525-0 -->During command list recording, the runtime calls `PFND3D12DDI_EXECUTE_INDIRECT` and then issues the [DDIs that reset the affected bindings](command-list-state.md#indirect).<!-- d3d12-review-inline:end:indirect-execution:N-ddi-execution:0:authored:migration-4233375c702aa525-0 --></ins>

Both of the following implementations are acceptable:

- Make the GPU command processor interpret the indirect argument
    buffer contents in the application-defined format

- Allocate enough storage in the current command buffer to hold
    `MaxCommandCount` draws. Execute a compute shader to transform from
    the application-specified format to a hardware-specific format in
    the allocated command buffer space.
