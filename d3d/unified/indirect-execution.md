<a id="indirect-execution"></a>

# Indirect execution

For a "direct" draw or dispatch, the application supplies the arguments when it records the command. With [`ExecuteIndirect`](#executeindirect), a single call can issue multiple draws or dispatches. The GPU reads the argument records and the optional count from buffers at execution time. Either the CPU or the GPU can write these buffers.

For example, a compute shader can cull objects, write one draw record for each visible object and write the number of records to a count buffer. Once those writes are visible to `ExecuteIndirect`, the GPU can draw the visible objects without a CPU readback.

A [command signature](#command-signatures) defines the layout of every [argument record](#argument-records) in the call. It specifies one work command and any state changes that precede it. The values for those arguments can vary from record to record.

<a id="command-signatures"></a>

## Command signatures and argument descriptions

The command signature specifies which state each record sets. Each command inherits the remaining state from the command list. For example, successive indexed draws can bind different index buffers while using the same graphics pipeline, render targets and descriptor heaps.

The command signature retains its root signature object, if any. The application must keep the command signature, argument and count buffers, and resources addressed by argument GPU virtual addresses alive and resident for their GPU use, following [execution lifetime](execution.md#lifetime) and [residency](resources.md#residency).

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
| `ByteStride` | The number of bytes between successive [argument records](#argument-records). |
| `NumArgumentDescs` | Specifies the number of arguments in the command signature. |
| [`pArgumentDescs`](#indirect-argument-desc) | An array of `NumArgumentDescs` argument descriptions in record order. |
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

Exactly one work argument is required, and it must be the last argument description. The remaining argument descriptions update state for that work.

| Final work argument | Root argument bind point | Operation | Requirements |
|---|---|---|---|
| `DRAW` | Graphics | [`DrawInstanced`](vertex-processing.md#drawinstanced) | [Draw state](vertex-processing.md#recording-requirements), [graphics pipeline](pipeline-state.md#graphics-description) |
| `DRAW_INDEXED` | Graphics | [`DrawIndexedInstanced`](vertex-processing.md#drawindexedinstanced) | [Draw state](vertex-processing.md#recording-requirements), [graphics pipeline](pipeline-state.md#graphics-description) |
| `DISPATCH` | Compute | [`Dispatch`](compute.md#dispatch) | [Compute stage](compute.md#stage-model), [grid dimensions](compute.md#shared-grid-limits) |
| `DISPATCH_MESH` | Graphics | [`DispatchMesh`](amplification-and-mesh-shaders.md#dispatchmesh) | [Mesh shader tier and shader requirements](amplification-and-mesh-shaders.md#availability), [amplification shader payload and child grid](amplification-and-mesh-shaders.md#payload-and-amplification), [common grid limits](compute.md#shared-grid-limits) |
| `DISPATCH_RAYS` | Compute | [`DispatchRays`](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays) | [Raytracing tier 1.1](devices-and-capabilities.md#d3d12_raytracing_tier), [descriptor and shader table limits](raytracing-pipelines.md#d3d12_dispatch_rays_desc) |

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
| `IncrementingConstant.RootParameterIndex` | Specifies the [root constant](#incrementing-constant) parameter index. |
| `IncrementingConstant.DestOffsetIn32BitValues` | Specifies the single 32-bit constant to update within that parameter. |

<a id="argument-records"></a>

## Argument records and packing

The ordering of arguments within an indirect argument buffer is defined
to exactly match the order of arguments specified in
`D3D12_COMMAND_SIGNATURE_DESC::pArgumentDescs`. All of the arguments for 1
draw/dispatch call within an indirect argument buffer are tightly
packed.

Each record stores only the payload for each argument description, not the description itself.

| Argument type (prefix `D3D12_INDIRECT_ARGUMENT_TYPE_`) | Payload in one record | Bytes |
|---|---|---:|
| `DRAW` | [`D3D12_DRAW_ARGUMENTS`](#draw-arguments) | 16 |
| `DRAW_INDEXED` | [`D3D12_DRAW_INDEXED_ARGUMENTS`](#draw-indexed-arguments) | 20 |
| `DISPATCH` | [`D3D12_DISPATCH_ARGUMENTS`](#dispatch-arguments) | 12 |
| `VERTEX_BUFFER_VIEW` | [`D3D12_VERTEX_BUFFER_VIEW`](vertex-processing.md#d3d12_vertex_buffer_view) | 16 |
| `INDEX_BUFFER_VIEW` | [`D3D12_INDEX_BUFFER_VIEW`](vertex-processing.md#d3d12_index_buffer_view) | 16 |
| `CONSTANT` | `Constant.Num32BitValuesToSet` consecutive 32-bit values | `4 * Num32BitValuesToSet` |
| `CONSTANT_BUFFER_VIEW`, `SHADER_RESOURCE_VIEW`, `UNORDERED_ACCESS_VIEW` | One `D3D12_GPU_VIRTUAL_ADDRESS` | 8 each |
| `DISPATCH_RAYS` | [`D3D12_DISPATCH_RAYS_DESC`](#ray-arguments), including its trailing structure padding | 104 |
| `DISPATCH_MESH` | [`D3D12_DISPATCH_MESH_ARGUMENTS`](#mesh-arguments) | 12 |
| `INCREMENTING_CONSTANT` | [No argument buffer payload](#incrementing-constant) | 0 |

Argument offsets are the prefix sum of these payload sizes in descriptor order. There is no implicit alignment gap between arguments, including before an eight-byte GPU virtual address. [`ByteStride`](#command-signature-desc) must be four-byte aligned and at least the sum of the payload sizes. Additional bytes may occur after the argument payload and before the next record.

<a id="execute-validation"></a>

### Argument and count buffer sizes

For a nonzero `MaxCommandCount`, the argument buffer must hold the payload of the last record allowed by that count, even if the count buffer specifies fewer records. The final record needs no trailing padding.

Let `S` be `ByteStride`, `P` the sum of the [payload byte sizes](#argument-records), `M` be `MaxCommandCount`, `A` be `ArgumentBufferOffset` and `W` the argument buffer's byte width. For nonzero `M`, the argument range must satisfy:

```text
A + (M - 1) * S + P <= W
```

The calculation must not overflow. When `MaxCommandCount` is zero, the runtime skips the argument range check. The buffer type, offset alignment and recording requirements still apply. If the application supplies a count buffer, `CountBufferOffset + 4` must fit within its byte width without overflow, even when `MaxCommandCount` is zero.

### Vertex and index buffer arguments

`VERTEX_BUFFER_VIEW` sets the [vertex buffer view](vertex-processing.md#d3d12_vertex_buffer_view) in the slot specified by `VertexBuffer.Slot`. `INDEX_BUFFER_VIEW` sets the [index buffer view](vertex-processing.md#d3d12_index_buffer_view) for the indexed draw.

`VertexBuffer.Slot` must be in the range 0 through 31. A command signature may set each vertex buffer slot at most once. Signatures ending in `DISPATCH` or `DISPATCH_RAYS` must not set vertex buffers. Only a signature ending in `DRAW_INDEXED` may set the index buffer, and it may do so at most once.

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

<a id="signature-validation"></a>

### Root arguments

`CONSTANT` sets `Num32BitValuesToSet` consecutive 32-bit values starting at `DestOffsetIn32BitValues` in the selected root parameter. `CONSTANT_BUFFER_VIEW`, `SHADER_RESOURCE_VIEW` and `UNORDERED_ACCESS_VIEW` each set a [root descriptor](binding.md#root-descriptors) to the GPU virtual address in the record. The [final work argument](#work-types) determines whether these updates and the [incrementing constant](#incrementing-constant) apply to graphics or compute root arguments.


Each root argument must identify a parameter in the root signature supplied to [`CreateCommandSignature`](#createcommandsignature). The application must order root arguments by nondecreasing `RootParameterIndex`.

- Each root descriptor argument must match the parameter's descriptor type. A command signature may set each root descriptor at most once.
- A `CONSTANT` argument must target a root constant parameter. `Num32BitValuesToSet` must be greater than zero.
- Each destination range must fit within its root constant parameter. If multiple arguments target the same parameter, they must appear in increasing order of `DestOffsetIn32BitValues` and their ranges must not overlap. These rules also apply to the [incrementing constant](#incrementing-constant).


<a id="incrementing-constant"></a>

#### ExecuteIndirect tiers and incrementing constant

```cpp
typedef enum D3D12_EXECUTE_INDIRECT_TIER
{
    D3D12_EXECUTE_INDIRECT_TIER_1_0 = 10,
    D3D12_EXECUTE_INDIRECT_TIER_1_1 = 11,
} D3D12_EXECUTE_INDIRECT_TIER;
```

All D3D12 devices support tier 1.0.

Tier 1.1 adds support for an incrementing constant. Device support for tier 1.1 is reported in [`D3D12_FEATURE_DATA_D3D12_OPTIONS21::ExecuteIndirectTier`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options21), queried with `D3D12_FEATURE_D3D12_OPTIONS21` via [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).

`D3D12_INDIRECT_ARGUMENT_TYPE_INCREMENTING_CONSTANT` makes the system update a specified root constant for each executed command.  The configuration of the update is in the `IncrementingConstant` union entry of [`D3D12_INDIRECT_ARGUMENT_DESC`](#indirect-argument-desc).

The counter is a 32-bit `UINT`. For a given `ExecuteIndirect` call, the value starts at `0` for the first command and increments by `1` for each subsequent command.

From the shader point of view, accessing this is simply a matter of accessing the corresponding root constant.

A command signature can contain at most one incrementing constant.

`RootParameterIndex` must name a root constant parameter, and `DestOffsetIn32BitValues` selects one value within it. The incrementing constant occupies no [argument buffer space](#argument-records) but counts as one argument description.

### Draw record semantics

Each draw record has the semantics of [DrawInstanced](vertex-processing.md#drawinstanced) or [DrawIndexedInstanced](vertex-processing.md#drawindexedinstanced) with the field values in the record. A zero per-instance count or zero `InstanceCount` generates no primitives, but counts as a record in the indirect command sequence. These draws use the same [address generation](vertex-processing.md#address-generation), [generated identifiers](vertex-processing.md#generated-identifiers), [input fetching and bounds](vertex-processing.md#fetching-rules) and [format conversion](vertex-processing.md#conversion) as direct draws. Argument buffer fetch bounds are distinct from vertex/index data fetch bounds.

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

`DRAW` consumes the following `D3D12_DRAW_ARGUMENTS` fields, in order:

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

`DRAW_INDEXED` consumes the following `D3D12_DRAW_INDEXED_ARGUMENTS` fields, in order:

| Field | Meaning |
|---|---|
| `IndexCountPerInstance` | How many indices to read sequentially from the Index Buffer (same set repeated for each Instance). |
| `InstanceCount` | How many Instances to render. |
| `StartIndexLocation` | Which Index to start at in the Index Buffer (for each Instance). |
| `BaseVertexLocation` | Which Vertex in each buffer marked as Vertex Data to consider as Index "0". Note that this value is signed. A negative BaseVertexLocation allows, for example, the first vertex to be referenced by an index value > 0. |
| `StartInstanceLocation` | Which Instance to start sequentially fetching from in each Buffer marked as Instance Data. |

<a id="dispatch-arguments"></a>

### Dispatch arguments

```cpp
typedef struct D3D12_DISPATCH_ARGUMENTS
{
    UINT ThreadGroupCountX;
    UINT ThreadGroupCountY;
    UINT ThreadGroupCountZ;
} D3D12_DISPATCH_ARGUMENTS;
```

At the dispatch argument offset, the GPU reads `ThreadGroupCountX`, `ThreadGroupCountY` and `ThreadGroupCountZ` as the numbers of thread groups along the three axes.

If any of the dispatch arguments are 0, the dispatch does nothing. The [ordinary limit](compute.md#shared-grid-limits) is 65,535 groups per axis. Devices that support expanded one-dimensional dispatch allow a larger X dimension when `Y=Z=1`. Values larger than the applicable dimension bound produce undefined behavior. The pipeline and root arguments must satisfy the requirements of [Dispatch](compute.md#dispatch).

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

`ThreadGroupCountX`, `ThreadGroupCountY` and `ThreadGroupCountZ` give the group counts along each axis for [DispatchMesh](amplification-and-mesh-shaders.md#dispatchmesh). Each record must satisfy the [mesh grid limits](compute.md#shared-grid-limits), including `X*Y*Z < 2^22`. The expanded X limit requires `Y=Z=1`. An [amplification shader child grid](amplification-and-mesh-shaders.md#payload-and-amplification) is distinct from the indirect parent grid.

<a id="ray-arguments"></a>

### Ray dispatch arguments

Indirect [DispatchRays](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays) requires [raytracing tier 1.1](devices-and-capabilities.md#d3d12_raytracing_tier). Each record must meet the [D3D12_DISPATCH_RAYS_DESC](raytracing-pipelines.md#d3d12_dispatch_rays_desc) shader table alignment, stride and extent requirements and its `Width*Height*Depth` limits. `ExecuteIndirect` uses the most recent [pipeline stack size setting](raytracing-pipelines.md#id3d12stateobjectpropertiessetpipelinestacksize-behavior) at the time the call is recorded.

Within `D3D12_DISPATCH_RAYS_DESC`, `RayGenerationShaderRecord` occupies bytes 0–15. `MissShaderTable`, `HitGroupTable` and `CallableShaderTable` occupy 16–39, 40–63 and 64–87. `Width`, `Height` and `Depth` occupy 88–91, 92–95 and 96–99. Bytes 100–103 are trailing structure padding. The ranges store `StartAddress`, then `SizeInBytes`, and, where present, `StrideInBytes`, each as 64-bit values. Tightly packed argument concatenation does not remove padding *inside* the public payload structure. A host C++ aggregate can also introduce padding *between* its members. Such padding must not be mistaken for the signature-defined layout. Serialize to the prescribed offsets or make the host layout match them.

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

`CreateCommandSignature` creates an [`ID3D12CommandSignature`](#command-signatures) from the ordered argument descriptions. The runtime validates the [command signature description](#command-signature-desc) and copies the [argument descriptions](#indirect-argument-desc) during creation.

### Parameters

[`pDesc`](#command-signature-desc)

[in] Describes the command signature to be created.

[`pRootSignature`](binding.md#root-signatures)

[in, optional] Specifies the root signature that the command signature applies to. The root signature must be specified if and only if the command signature changes one of the root arguments. Vertex buffer or index buffer changes alone do not require a root signature.

`riid`

The globally unique identifier (GUID) for the command signature interface. For example, `__uuidof(ID3D12CommandSignature)` gives the GUID of [`ID3D12CommandSignature`](#command-signatures).

[`ppvCommandSignature`](#command-signatures)

[out, optional] If non-null, receives a pointer to the created command signature on success.

### Return values

The method returns `S_OK` on successful object creation and `E_INVALIDARG` for an invalid command signature description. Other object allocation/device errors follow the [D3D12 return code contract](devices-and-capabilities.md#api-result-codes).

When `ppvCommandSignature` is null, the method performs all command signature description checks without creating an object. It returns `S_FALSE` for a valid description and fails with `E_INVALIDARG` for an invalid one.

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

`ExecuteIndirect` records a sequence of commands described by [`pCommandSignature`](#command-signatures). The GPU reads the [argument records](#argument-records) and the optional count when it executes the sequence.

If `pCountBuffer` is `NULL`, `MaxCommandCount` specifies the exact number of records to execute. Otherwise the number is the minimum of `MaxCommandCount` and the 32-bit unsigned integer in `pCountBuffer` at `CountBufferOffset`.

`MaxCommandCount` counts records, not vertices, instances, compute groups, amplification shader child groups or rays. For example, a GPU count of `0xffffffff` with `MaxCommandCount=3` executes at most three records.

When recording `ExecuteIndirect`, the runtime checks the buffer types, offset alignment, [buffer sizes](#execute-validation), command list type and node compatibility. The debug layer also checks indirect argument access, pipeline state and root bindings.

### Parameters

[`pCommandSignature`](#command-signatures)

Required command signature that defines the interpretation of every record, the final work type and the affected bind point.

`MaxCommandCount`

Maximum number of records, or the exact record count when there is no count buffer.

`pArgumentBuffer`

Required buffer resource containing the signature-defined records.

`ArgumentBufferOffset`

Byte offset to the first record. Must be four-byte aligned.

`pCountBuffer`

Optional buffer resource containing one 32-bit unsigned command count at `CountBufferOffset`. It may be the same resource as `pArgumentBuffer`.

`CountBufferOffset`

Byte offset to the four-byte count value. Must be four-byte aligned. Must be zero when `pCountBuffer` is null.

### Return values

None. The command list reports recording errors through [`Close`](execution.md#close).

<a id="recording-contexts"></a>

<a id="recording-contexts-predication-and-statistics"></a>

### Recording contexts

`ExecuteIndirect` is recorded on DIRECT or COMPUTE command lists, with the restricted BUNDLE form below. It is not supported on COPY or video command lists. A COMPUTE list accepts the compute work types `DISPATCH` and supported `DISPATCH_RAYS`, not graphics draw or mesh work. DIRECT lists require the pipeline appropriate to the signature's final command.

The executing command list must be compatible with the command signature’s [`NodeMask`](#command-signature-desc).

<a id="execute-debug"></a>
<a id="debug-layer-validation-and-gpu-data"></a>

If the signature changes root arguments, the root signature set on the command list at the corresponding graphics or compute bind point must match the root signature of the command signature. This match requirement is distinct from the work pipeline's root signature compatibility requirement. A signature with no root changes has no associated root signature, but its work command still requires its normal pipeline and root bindings.

In a [bundle](command-list-state.md#indirect), `pCountBuffer` must be null and the command signature must contain exactly one argument description: the work operation alone. An incrementing constant counts as a second description even though it occupies no bytes. The [work operation](#work-types) must itself support bundles.

Inside an open [render pass](output-merger.md#render-pass-operation-surface), argument and count reads must not consume writes from that pass. Indirect `DISPATCH` and `DISPATCH_RAYS` are forbidden, like their direct forms.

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

A command count of zero skips the loop entirely. A draw that produces no primitives or a dispatch that launches no thread groups or rays still counts as one record. If the signature includes an [incrementing constant](#incrementing-constant), each record advances it. For example, if the first draw has `InstanceCount` set to zero, the constant for the second draw is still 1.

[Predication](counters-queries-and-predication.md#predication-operation-matrix) applies to the draws and dispatches generated by `ExecuteIndirect`. The [64-bit predicate](counters-queries-and-predication.md#predicate-state) determines whether that work executes, independently of the 32-bit command count.

After `ExecuteIndirect`, the runtime [resets the bindings specified by the command signature](command-list-state.md#indirect) and leaves all other bindings unchanged. This reset occurs even if the command count is zero or the predicate suppresses all work.

Queries account for each draw or dispatch that executes just as if the application had issued it directly. This applies to [occlusion](counters-queries-and-predication.md#occlusion), [pipeline statistics](counters-queries-and-predication.md#pipeline-statistics), [mesh statistics](counters-queries-and-predication.md#mesh-statistics), [culled primitives](counters-queries-and-predication.md#culled-primitives) and [stream output statistics](counters-queries-and-predication.md#stream-output-statistics). Queries exclude work done by shaders the runtime or driver uses to implement `ExecuteIndirect`.

<a id="gpu-argument-data"></a>

### GPU argument data

[Vertex and index buffer views](vertex-processing.md#buffer-views) in a record use the same fields as direct bindings. Index buffer payloads must specify a valid [index format](vertex-processing.md#d3d12_index_buffer_view). Signature creation cannot inspect GPU-resident `Format` values. The [root descriptor rules](binding.md#root-descriptors) determine the permitted interpretations and address alignment for each root view, including [acceleration structure SRVs](binding.md#acceleration-structure-srv).

The application must ensure that each non-null GPU address in a record identifies accessible storage and satisfies the operation’s subresource, access and lifetime requirements. Null bindings have the same meaning and requirements as the corresponding direct view or root binding. [GetGPUVirtualAddress](resources.md#resource-gpu-address) supplies buffer addresses. Offsets added to these addresses must preserve the alignment required for the [vertex or index buffer view](vertex-processing.md#buffer-views) or [root descriptor](binding.md#root-descriptors). The argument buffer’s four-byte offset alignment is separate from the alignment of the GPU addresses stored in it. Shader table addresses must meet the [raytracing alignment and bounds](raytracing-pipelines.md#d3d12_dispatch_rays_desc) requirements.

<a id="argument-initialization"></a>

### Argument initialization and synchronization

Argument and count buffers hold control data in ordinary D3D12 buffer resources. No special indirect argument resource creation flag is required.

Argument and count storage must support indirect argument reads under the [heap access rules](resources.md#heap-types). In particular, a `READBACK` heap's fixed `COPY_DEST` usage does not satisfy indirect argument access. Protected argument and count buffers are prohibited.

Parameters to indirect draws/dispatches can be initialized via standard ways of writing data into buffers, such as copy commands or rendering.

CPU writes use [Map/Unmap and CPU access rules](resources.md#cpu-access). GPU producers use the applicable copy or shader write contracts. For work on different queues, [queue waits](execution.md#queue-waits) can order production before indirect reads. Neither a command count nor CPU recording order alone synchronizes those accesses.

With enhanced [buffer barriers](synchronization.md#d3d12_buffer_barrier), argument and count buffers use [`D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT`](synchronization.md#barrier-access) and the [compatible](synchronization.md#access-sync-compatibility) [`D3D12_BARRIER_SYNC_EXECUTE_INDIRECT`](synchronization.md#barrier-sync) scope on [supporting queues](synchronization.md#queue-compatibility). Buffers have no [texture layout transition](synchronization.md#layout-access-compatibility).

The legacy alternative uses `D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT` for argument and count reads, with applicable [transition/UAV barriers](synchronization.md#legacy-barriers) and [promotion/decay](synchronization.md#legacy-promotion-and-decay).

<a id="examples"></a>

## Worked command signature layouts

### Generating draw counts on the GPU


Suppose a compute shader writes one item per visible object. Before the dispatch, the application initializes a 32-bit unsigned integer in a buffer to zero. For each visible object, the shader uses `InterlockedAdd` to increment that integer by one. The previous value gives the shader a unique index at which to write the item.

- **One draw per object.** Write one argument record per object and increment the integer at `CountBufferOffset` in `pCountBuffer`. Set `MaxCommandCount` to the number of records the argument buffer can hold.
- **One draw for all objects.** Write one instance per object and increment [`D3D12_DRAW_ARGUMENTS::InstanceCount`](#draw-arguments) directly in a single `DRAW` record. Set `MaxCommandCount` to 1 and `pCountBuffer` to `NULL`.

In both cases, [synchronize the writes](#argument-initialization) before consuming the data. If the index exceeds the available storage, the counter still advances even if the shader skips the write. `MaxCommandCount` limits the number of records read, but it does not limit `InstanceCount` within a record. Allocate space for every possible instance or clamp `InstanceCount` to the instance buffer capacity in a subsequent dispatch.

> [!NOTE]
> Some earlier GPUs accelerated [UAV counters](binding.md#buffer-uav) with specialized hardware. A shader can use an associated UAV counter instead of an explicit atomic add. The application can use the [counter storage](counters-queries-and-predication.md#application-counters) as the command count or copy the value into `InstanceCount` with [`CopyBufferRegion`](resource-operations.md#copybufferregion).

For data produced by stream output, the [filled size](geometry-shaders-and-stream-output.md#filled-size) is in bytes. For example, if a buffer starts empty and holds one fixed-stride record per vertex, divide the filled size by the stride to obtain the vertex count.


### One root constant per draw

For example, suppose an application wants a unique root constant to be
specified per draw call in the indirect argument buffer. The application
would create a command signature that enables the indirect argument
buffer to specify the following parameters per draw call:

- The value of 1 root constant

- Draw arguments (Vertex Count, Instance Count, ...)

The indirect argument buffer generated by the application would contain
an array of fixed-size records. Each structure corresponds to 1 draw
call. Each structure contains the value of the root constant followed by
the drawing arguments. The number of draw calls can be specified in a separate
GPU-visible buffer or by `MaxCommandCount`.


| Draw record | First argument | Draw arguments in order |
| --- | --- | --- |
| 1 | Root constant at parameter index 1 | `VertexCountPerInstance`, `InstanceCount`, `StartVertexLocation`, `StartInstanceLocation` |
| 2 | Root constant at parameter index 1 | `VertexCountPerInstance`, `InstanceCount`, `StartVertexLocation`, `StartInstanceLocation` |
| 3 | Root constant at parameter index 1 | `VertexCountPerInstance`, `InstanceCount`, `StartVertexLocation`, `StartInstanceLocation` |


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

This command signature must be created with a null root signature since it updates no root bindings.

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

| Bytes | Field |
| --- | --- |
| 0–3 | Data for root parameter index 2 |
| 4–7 | Data for root parameter index 6 |
| 8–15 | Virtual address of VB (64-bit) |
| 16–19 | VB size |
| 20–23 | VB stride |
| 24–27 | `VertexCountPerInstance` |
| 28–31 | `InstanceCount` |
| 32–35 | `StartVertexLocation` |
| 36–39 | `StartInstanceLocation` |

The root constant parameters at indices 2 and 6 must each have at least one value. Creating this signature requires that root signature.

<a id="driver-contract"></a>

## Driver and hardware responsibilities

The runtime translates [CreateCommandSignature](#createcommandsignature) inputs into `D3D12DDIARG_CREATE_COMMAND_SIGNATURE_0001`. The DDI descriptor uses a driver root signature handle and resolved node mask.

The `_0001` command signature creation DDIs and unversioned `PFND3D12DDI_EXECUTE_INDIRECT`, implementing [ExecuteIndirect](#executeindirect), are also used for ray dispatch, mesh dispatch and incrementing constant arguments.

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

The runtime supplies the private storage reported by the sizing DDI through `D3D12DDI_HCOMMANDSIGNATURE`. The driver initializes that storage and must not free it.

<a id="parameters-3"></a>

#### PFND3D12DDI_CREATE_COMMAND_SIGNATURE_0001

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATE_COMMAND_SIGNATURE_0001 ) ( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_COMMAND_SIGNATURE_0001* pArgs, D3D12DDI_HCOMMANDSIGNATURE hCommandSignature );
```

The driver copies any command signature creation metadata needed after the call. It must not retain `pArgumentDescs`. On failed creation, the driver unwinds its partial state and additional allocations.

<a id="parameters-4"></a>

#### PFND3D12DDI_DESTROY_COMMAND_SIGNATURE

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_COMMAND_SIGNATURE ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HCOMMANDSIGNATURE hCommandSignature );
```

The runtime calls `DestroyCommandSignature` only after successful creation. The driver releases driver-owned allocations without freeing runtime-supplied private storage. The runtime keeps the associated root signature alive for the command signature's lifetime.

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

`PFND3D12DDI_EXECUTE_INDIRECT` receives argument and count buffer placements by value. `BaseAddress.UMD` contains a driver resource handle and resource-relative byte offset. The no-count-buffer form has a null resource handle and zero offset.

During command list recording, the runtime calls `PFND3D12DDI_EXECUTE_INDIRECT` and then issues the [DDIs that reset the affected bindings](command-list-state.md#indirect).

Both of the following implementations are acceptable:

- Make the GPU command processor interpret the indirect argument
    buffer contents in the application-defined format

- Allocate enough storage in the current command buffer to hold
    `MaxCommandCount` draws. Execute a compute shader to transform from
    the application-specified format to a hardware-specific format in
    the allocated command buffer space.
