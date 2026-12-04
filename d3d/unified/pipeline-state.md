# Pipeline state and shader linkage

<a id="ordinary-pipeline-state"></a>

## Ordinary pipeline state

<ins><!-- d3d12-review-inline:begin:pipeline:N-intro:0:authored:migration-c019b8550870dae9-0 -->A pipeline state object (PSO) groups shader programs and the fixed-function state needed to prepare their execution. The pipeline state stored in a PSO is immutable after creation. Selecting a PSO sets the command list's current pipeline state.<!-- d3d12-review-inline:end:pipeline:N-intro:0:authored:migration-c019b8550870dae9-0 --></ins>

Grouping this large amount of state into a single PSO enables drivers to
perform as much pre-processing of hardware commands as possible, no
matter what the particular state-mapping dependencies are for a
particular hardware. The intended usage model is for applications to
create Pipeline State Objects up-front (on the order of hundreds) where
driver pre-processing can happen, and then use those PSOs to change the
rendering state during the course of rendering.

<ins><!-- d3d12-review-inline:begin:pipeline:C-count:0:modified:migration-53fba76e2aed653a-0 -->The API imposes no fixed limit on the number of live pipeline state objects. Creation is subject to allocation and device constraints.<!-- d3d12-review-inline:end:pipeline:C-count:0:modified:migration-53fba76e2aed653a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-state-owners:0:authored:migration-5f1cd8a0fd6a1dce-0 -->Selecting a PSO does not bind root arguments. See [Pipeline compatibility](binding.md#pipeline-compatibility) for root signature compatibility between a PSO and the command list.<!-- d3d12-review-inline:end:pipeline:N-state-owners:0:authored:migration-5f1cd8a0fd6a1dce-0 --></ins>

<a id="descriptions"></a>

## Aggregate descriptions

<a id="shader-data"></a>

### Shader bytecode and cached data

#### D3D12_SHADER_BYTECODE

<a id="d3d12-shader-bytecode"></a>

```cpp
typedef struct D3D12_SHADER_BYTECODE
{
    const void* pShaderBytecode;
    SIZE_T BytecodeLength;
} D3D12_SHADER_BYTECODE;
```

`pShaderBytecode`

A pointer to a memory block that contains the shader data.

`BytecodeLength`

The size, in bytes, of the shader data that the **pShaderBytecode** member points to.

<ins><!-- d3d12-review-inline:begin:pipeline:N-bytecode:0:authored:migration-fe70feef195dd008-0 -->The compiled shader's stage must match its slot in the aggregate or stream, and its shader model requirements must be supported by the device. Shader resource declarations and root signature layout must satisfy [binding compatibility](binding.md#pipeline-compatibility).<!-- d3d12-review-inline:end:pipeline:N-bytecode:0:authored:migration-fe70feef195dd008-0 --></ins>

#### D3D12_CACHED_PIPELINE_STATE

<a id="d3d12-cached-pipeline-state"></a>

```cpp
typedef struct D3D12_CACHED_PIPELINE_STATE
{
    const void* pCachedBlob;
    SIZE_T CachedBlobSizeInBytes;
} D3D12_CACHED_PIPELINE_STATE;
```

`pCachedBlob`

Specifies pointer that references the memory location of the cache.

`CachedBlobSizeInBytes`

Specifies the size of the cache in bytes.

<a id="graphics-description"></a>

### Graphics pipeline description

#### D3D12_GRAPHICS_PIPELINE_STATE_DESC

<a id="d3d12-graphics-pipeline-state-desc"></a>

```cpp
typedef struct D3D12_GRAPHICS_PIPELINE_STATE_DESC
{
    ID3D12RootSignature*          pRootSignature;
    D3D12_SHADER_BYTECODE         VS;
    D3D12_SHADER_BYTECODE         PS;
    D3D12_SHADER_BYTECODE         DS;
    D3D12_SHADER_BYTECODE         HS;
    D3D12_SHADER_BYTECODE         GS;
    D3D12_STREAM_OUTPUT_DESC      StreamOutput;
    D3D12_BLEND_DESC              BlendState;
    UINT                          SampleMask;
    D3D12_RASTERIZER_DESC         RasterizerState;
    D3D12_DEPTH_STENCIL_DESC      DepthStencilState;
    D3D12_INPUT_LAYOUT_DESC       InputLayout;
    D3D12_INDEX_BUFFER_STRIP_CUT_VALUE IBStripCutValue;
    D3D12_PRIMITIVE_TOPOLOGY_TYPE PrimitiveTopologyType;
    UINT                          NumRenderTargets;
    DXGI_FORMAT                   RTVFormats[ D3D12_SIMULTANEOUS_RENDER_TARGET_COUNT ];
    DXGI_FORMAT                   DSVFormat;
    DXGI_SAMPLE_DESC              SampleDesc;
    UINT                          NodeMask;
    D3D12_CACHED_PIPELINE_STATE   CachedPSO;
    D3D12_PIPELINE_STATE_FLAGS    Flags;
} D3D12_GRAPHICS_PIPELINE_STATE_DESC;
```

`pRootSignature`

A pointer to the [ID3D12RootSignature](binding.md#root-signatures) object.

`VS`

A [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) structure that describes the vertex shader.

`PS`

A [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) structure that describes the pixel shader.

`DS`

A [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) structure that describes the domain shader.

`HS`

A [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) structure that describes the hull shader.

`GS`

A [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) structure that describes the geometry shader.

`StreamOutput`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_GRAPHICS_PIPELINE_STATE_DESC:13 -->A [`D3D12_STREAM_OUTPUT_DESC`](geometry-shaders-and-stream-output.md#d3d12-stream-output-desc) structure that describes stream output declarations and buffer strides.<!-- d3d12-review-inline:end:pipeline:P-D3D12_GRAPHICS_PIPELINE_STATE_DESC:13 --></ins>

`BlendState`

A [`D3D12_BLEND_DESC`](#d3d12-blend-desc) structure that describes the blend state.

`SampleMask`

The sample mask for the blend state.

`RasterizerState`

A [`D3D12_RASTERIZER_DESC`](#d3d12-rasterizer-desc) structure that describes the rasterizer state.

`DepthStencilState`

A [`D3D12_DEPTH_STENCIL_DESC`](#d3d12-depth-stencil-desc) structure that describes the depth-stencil state.

`InputLayout`

A [`D3D12_INPUT_LAYOUT_DESC`](#d3d12-input-layout-desc) structure that describes the input-buffer data for the <ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_GRAPHICS_PIPELINE_STATE_DESC:23:modified:SG2 -->input assembler<!-- d3d12-review-inline:end:pipeline:P-D3D12_GRAPHICS_PIPELINE_STATE_DESC:23:modified:SG2 --></ins> stage.

`IBStripCutValue`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_GRAPHICS_PIPELINE_STATE_DESC:25 -->Specifies the properties of the index buffer in a [`D3D12_INDEX_BUFFER_STRIP_CUT_VALUE`](vertex-processing.md#d3d12-index-buffer-strip-cut-value) enumeration.<!-- d3d12-review-inline:end:pipeline:P-D3D12_GRAPHICS_PIPELINE_STATE_DESC:25 --></ins>

`PrimitiveTopologyType`

A [`D3D12_PRIMITIVE_TOPOLOGY_TYPE`](#d3d12-primitive-topology-type)-typed value for the type of primitive, and ordering of the primitive data.

<ins><!-- d3d12-review-inline:begin:pipeline:N-input-context:0:authored:migration-c95020b9d3bb63f4-topology -->`PrimitiveTopologyType` is the PSO's point/line/triangle/patch class. The command list [primitive topology](vertex-processing.md#topology-enumeration) supplies the corresponding detailed list/strip/fan/adjacency/patch selection.<!-- d3d12-review-inline:end:pipeline:N-input-context:0:authored:migration-c95020b9d3bb63f4-topology --></ins>

`NumRenderTargets`

The number of render target formats in the **RTVFormats** member.

`RTVFormats[8]`

An array of [DXGI_FORMAT](formats.md#dxgi-format)-typed values for the render target formats.

`DSVFormat`

A [DXGI_FORMAT](formats.md#dxgi-format)-typed value for the depth-stencil format.

`SampleDesc`

A [DXGI_SAMPLE_DESC](https://learn.microsoft.com/en-us/windows/win32/api/dxgicommon/ns-dxgicommon-dxgi_sample_desc) structure that specifies multisampling parameters.

`NodeMask`

For single GPU operation, set this to zero. If there are multiple GPU nodes, set bits to identify the nodes (the device's physical adapters) for which the graphics pipeline state is to apply. Each bit in the mask corresponds to a single node. Refer to [Multi-adapter systems](devices-and-capabilities.md#identity).

`CachedPSO`

A cached pipeline state object, as a [`D3D12_CACHED_PIPELINE_STATE`](#d3d12-cached-pipeline-state) structure. pCachedBlob and CachedBlobSizeInBytes may be set to NULL and 0 respectively.

`Flags`

A [`D3D12_PIPELINE_STATE_FLAGS`](#d3d12-pipeline-state-flags) enumeration constant such as for "tool debug".

<a id="compute-description"></a>

### Compute pipeline description

#### D3D12_COMPUTE_PIPELINE_STATE_DESC

<a id="d3d12-compute-pipeline-state-desc"></a>

```cpp
typedef struct D3D12_COMPUTE_PIPELINE_STATE_DESC
{
    ID3D12RootSignature*   pRootSignature;
    D3D12_SHADER_BYTECODE  CS;
    UINT                   NodeMask;
    D3D12_CACHED_PIPELINE_STATE   CachedPSO;
    D3D12_PIPELINE_STATE_FLAGS    Flags;
} D3D12_COMPUTE_PIPELINE_STATE_DESC;
```

`pRootSignature`

A pointer to the [ID3D12RootSignature](binding.md#root-signatures) object.

`CS`

A [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) structure that describes the compute shader.

`NodeMask`

For single GPU operation, set this to zero. If there are multiple GPU nodes, set bits to identify the nodes (the device's physical adapters) for which the compute pipeline state is to apply. Each bit in the mask corresponds to a single node. Refer to [Multi-adapter systems](devices-and-capabilities.md#identity).

`CachedPSO`

A cached pipeline state object, as a [`D3D12_CACHED_PIPELINE_STATE`](#d3d12-cached-pipeline-state) structure. pCachedBlob and CachedBlobSizeInBytes may be set to NULL and 0 respectively.

`Flags`

A [`D3D12_PIPELINE_STATE_FLAGS`](#d3d12-pipeline-state-flags) enumeration constant such as for "tool debug".

<a id="streams"></a>

## Pipeline state streams

<ins><!-- d3d12-review-inline:begin:pipeline:C-stream-model:0:modified:migration-96f4d879886e4c62-0 -->Subobjects are the constituent components of a pipeline state
object. A pipeline state stream is constructed from a grouping (within a
struct) of these subobjects, which from a technical perspective are
structs that contain a pair of subobject type enum followed by the
respective subobject desc. The D3DX12 stream elements
represent these pairs, and allow short-form construction of custom
streams. The runtime assumes the stream is
constructed from structs of enum+desc pairs, which defines the padding
expected by the runtime.<!-- d3d12-review-inline:end:pipeline:C-stream-model:0:modified:migration-96f4d879886e4c62-0 --></ins>

### D3D12_PIPELINE_STATE_STREAM_DESC

<a id="d3d12-pipeline-state-stream-desc"></a>

```cpp
typedef struct D3D12_PIPELINE_STATE_STREAM_DESC
{
    SIZE_T SizeInBytes;
    void* pPipelineStateSubobjectStream;
} D3D12_PIPELINE_STATE_STREAM_DESC;
```

`SizeInBytes`

Specifies the size of the opaque data structure pointed to by the pPipelineStateSubobjectStream member, in bytes.

`pPipelineStateSubobjectStream`

Specifies the address of a data structure that describes as a bytestream an arbitrary pipeline state subobject.

<ins><!-- d3d12-review-inline:begin:pipeline:P-stream-layout:0 -->The format of the provided stream should consist of an alternating set of **[`D3D12_PIPELINE_STATE_SUBOBJECT_TYPE`](#d3d12-pipeline-state-subobject-type)**, and the corresponding subobject types for them (for example, **D3D12\_PIPELINE\_STATE\_SUBOBJECT\_TYPE\_RASTERIZER** pairs with **[`D3D12_RASTERIZER_DESC`](#d3d12-rasterizer-desc)**). In terms of alignment, the D3D12 runtime expects subobjects to be individual struct pairs of enum-struct, rather than a continuous set of fields. It also expects them to be aligned to the natural word alignment of the system. This can be achieved either using `alignas(void*)`, or making a `union` of the enum + subobject and a `void*`.<!-- d3d12-review-inline:end:pipeline:P-stream-layout:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:P-stream-layout:1 -->It isn't sufficient to simply union the **D3D12\_PIPELINE\_STATE\_SUBOBJECT\_TYPE** with a **void\***, because this will result in certain subobjects being misaligned. For example, **D3D12\_PIPELINE\_STATE\_SUBOBJECT\_TYPE\_PRIMITIVE\_TOPOLOGY** is followed by a **[`D3D12_PRIMITIVE_TOPOLOGY_TYPE`](#d3d12-primitive-topology-type)** enum. If the subobject type is unioned with a **void\***, then there will be additional padding between these 2 members, resulting in corruption of the stream.<!-- d3d12-review-inline:end:pipeline:P-stream-layout:1 --></ins>

An example of a suitable subobject for use with **[`D3D12_RASTERIZER_DESC`](#d3d12-rasterizer-desc)** is shown here:

```cpp
struct alignas(void*) StreamingRasterizerDesc
{
private:
  D3D12_PIPELINE_STATE_SUBOBJECT_TYPE Type = D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_RASTERIZER;
public:
  D3D12_RASTERIZER_DESC Desc;
};
```

<ins><!-- d3d12-review-inline:begin:pipeline:P-stream-layout:4 -->The runtime will determine the type of a pipeline stream (valid types being **COMPUTE**, **GRAPHICS**, and **MESH**), by which subobject type, out of **VS** (vertex shader), **CS** (compute shader), and **MS** (mesh shader), is found. If the runtime finds none of these shaders, it will fail pipeline creation. If it finds multiple of these shaders which are not null, it will also fail. This means it is legal to have both, for example, a **CS** and **VS** in your stream object, provided only one has a non-null pointer for the shader bytecode for any given call to **[ID3D12Device2::CreatePipelineState](#id3d12device2-createpipelinestate)**. Empty shader slots and other irrelevant subobjects do not add stages to the selected program. If a subobject is not provided (excluding the above required subobjects), the runtime will provide a default value for it.<!-- d3d12-review-inline:end:pipeline:P-stream-layout:4 --></ins>

<a id="stream-tags"></a>

### Stream tags and payloads

#### D3D12_PIPELINE_STATE_SUBOBJECT_TYPE

<a id="d3d12-pipeline-state-subobject-type"></a>

```cpp
typedef enum D3D12_PIPELINE_STATE_SUBOBJECT_TYPE
{
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_ROOT_SIGNATURE,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_VS,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_PS,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_DS,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_HS,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_GS,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_CS,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_STREAM_OUTPUT,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_BLEND,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_SAMPLE_MASK,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_RASTERIZER,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_INPUT_LAYOUT,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_IB_STRIP_CUT_VALUE,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_PRIMITIVE_TOPOLOGY,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_RENDER_TARGET_FORMATS,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL_FORMAT,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_SAMPLE_DESC,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_NODE_MASK,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_CACHED_PSO,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_FLAGS,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL1,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_VIEW_INSTANCING,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_AS = 24,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_MS = 25,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL2 = 26,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_RASTERIZER1 = 27,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_RASTERIZER2 = 28,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_MAX_VALID = 30,
} D3D12_PIPELINE_STATE_SUBOBJECT_TYPE;
```

<!-- d3d12-review-alert:begin:pipeline:N-tag-table:1:authored:migration-30e96b1b9f88c534-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Tag suffix | Payload |
> |---|---|
> | `ROOT_SIGNATURE` | `ID3D12RootSignature*` |
> | `VS` | `D3D12_SHADER_BYTECODE` |
> | `PS` | `D3D12_SHADER_BYTECODE` |
> | `DS` | `D3D12_SHADER_BYTECODE` |
> | `HS` | `D3D12_SHADER_BYTECODE` |
> | `GS` | `D3D12_SHADER_BYTECODE` |
> | `CS` | `D3D12_SHADER_BYTECODE` |
> | `STREAM_OUTPUT` | `D3D12_STREAM_OUTPUT_DESC` |
> | `BLEND` | `D3D12_BLEND_DESC` |
> | `SAMPLE_MASK` | `UINT` |
> | `RASTERIZER` | `D3D12_RASTERIZER_DESC` |
> | `DEPTH_STENCIL` | `D3D12_DEPTH_STENCIL_DESC` |
> | `INPUT_LAYOUT` | `D3D12_INPUT_LAYOUT_DESC` |
> | `IB_STRIP_CUT_VALUE` | `D3D12_INDEX_BUFFER_STRIP_CUT_VALUE` |
> | `PRIMITIVE_TOPOLOGY` | `D3D12_PRIMITIVE_TOPOLOGY_TYPE` |
> | `RENDER_TARGET_FORMATS` | `D3D12_RT_FORMAT_ARRAY` |
> | `DEPTH_STENCIL_FORMAT` | `DXGI_FORMAT` |
> | `SAMPLE_DESC` | `DXGI_SAMPLE_DESC` |
> | `NODE_MASK` | `UINT` |
> | `CACHED_PSO` | `D3D12_CACHED_PIPELINE_STATE` |
> | `FLAGS` | `D3D12_PIPELINE_STATE_FLAGS` |
> | `DEPTH_STENCIL1` | `D3D12_DEPTH_STENCIL_DESC1` |
> | `VIEW_INSTANCING` | `D3D12_VIEW_INSTANCING_DESC` |
> | `AS` | `D3D12_SHADER_BYTECODE` |
> | `MS` | `D3D12_SHADER_BYTECODE` |
> | `DEPTH_STENCIL2` | `D3D12_DEPTH_STENCIL_DESC2` |
> | `RASTERIZER1` | `D3D12_RASTERIZER_DESC1` |
> | `RASTERIZER2` | `D3D12_RASTERIZER_DESC2` |

<!-- d3d12-review-alert:end:pipeline:N-tag-table:1:authored:migration-30e96b1b9f88c534-0 -->

<ins><!-- d3d12-review-inline:begin:pipeline:C-stream-defaults:0 -->A versioned payload retains its own declared size; fields introduced by a newer payload version use their defined defaults when the older version is selected.<!-- d3d12-review-inline:end:pipeline:C-stream-defaults:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-stream-validity:0:authored:migration-f7ca829f2787a93a-0 -->A stream must have nonempty, non-null storage containing complete supported records. An unknown tag or repeated subobject is invalid. Different versions of the same logical state, such as DEPTH_STENCIL/DEPTH_STENCIL1/DEPTH_STENCIL2 or the rasterizer versions, are alternatives, not additive independent records. Record order does not select precedence or authorize duplicates.<!-- d3d12-review-inline:end:pipeline:N-stream-validity:0:authored:migration-f7ca829f2787a93a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-stream-defaults:0:authored:migration-3df71b6e3aace8bc-0 -->Omitted common stream members include an all-bits sample mask, sample description `{1, 0}`, no input layout/stream output entries, and disabled view instancing. Ordinary graphics topology defaults to triangle. Mesh topology omission is instead inferred from the mesh program. An explicit concrete topology must agree with that program. When depth/stencil state is omitted, depth is disabled if no DSV format is supplied, and enabled by the default state when a DSV format is supplied.<!-- d3d12-review-inline:end:pipeline:N-stream-defaults:0:authored:migration-3df71b6e3aace8bc-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-zero-init:0:authored:migration-6e9efd8193ee3829-0 -->A zero-initialized graphics description is not the default state description. The application must supply valid specified values for enums, blend factors and masks. Defaults for omitted stream records do not apply to explicit zero-initialized records.<!-- d3d12-review-inline:end:pipeline:N-zero-init:0:authored:migration-6e9efd8193ee3829-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:D121-stored-pipeline-inputs:0:authored:migration-01c815fad20e8275-0 -->For recorded offline-compilation inputs, see [database stream and root signature substitutions](state-object-databases-and-identity.md#storage-only-forms) for how a database stores and reconstructs a pipeline state stream independently of pipeline creation. A successful database store or find does not create a PSO or validate the input against driver capabilities.<!-- d3d12-review-inline:end:pipeline:D121-stored-pipeline-inputs:0:authored:migration-01c815fad20e8275-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:D131-offline-pipeline-inputs:0:authored:migration-655dca21ee025aa9-0 -->[ID3D12Compiler::CompilePipelineState](compiler-invocation-and-cache-output.md#id3d12compiler-compilepipelinestate) uses [serialized root signatures rather than live device root signatures](compiler-invocation-and-cache-output.md#input-ownership) and does not produce a device PSO.<!-- d3d12-review-inline:end:pipeline:D131-offline-pipeline-inputs:0:authored:migration-655dca21ee025aa9-0 --></ins>

<a id="supporting-state"></a>

## Immediate supporting state

<a id="input-and-stream-output"></a>

### Input layout and stream output

#### D3D12_INPUT_CLASSIFICATION

<a id="d3d12-input-classification"></a>

```cpp
typedef enum D3D12_INPUT_CLASSIFICATION
{
    D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA = 0,
    D3D12_INPUT_CLASSIFICATION_PER_INSTANCE_DATA = 1
} D3D12_INPUT_CLASSIFICATION;
```

#### D3D12_INPUT_ELEMENT_DESC

<a id="d3d12-input-element-desc"></a>

```cpp
typedef struct D3D12_INPUT_ELEMENT_DESC
{
    LPCSTR SemanticName;
    UINT SemanticIndex;
    DXGI_FORMAT Format;
    UINT InputSlot;
    UINT AlignedByteOffset;
    D3D12_INPUT_CLASSIFICATION InputSlotClass;
    UINT InstanceDataStepRate;
} D3D12_INPUT_ELEMENT_DESC;
```

#### D3D12_INPUT_LAYOUT_DESC

<a id="d3d12-input-layout-desc"></a>

```cpp
typedef struct D3D12_INPUT_LAYOUT_DESC
{
    const D3D12_INPUT_ELEMENT_DESC* pInputElementDescs;
    UINT NumElements;
} D3D12_INPUT_LAYOUT_DESC;
```

#### D3D12_INDEX_BUFFER_STRIP_CUT_VALUE

```cpp
typedef enum D3D12_INDEX_BUFFER_STRIP_CUT_VALUE
{
    D3D12_INDEX_BUFFER_STRIP_CUT_VALUE_DISABLED = 0,
    D3D12_INDEX_BUFFER_STRIP_CUT_VALUE_0xFFFF = 1,
    D3D12_INDEX_BUFFER_STRIP_CUT_VALUE_0xFFFFFFFF = 2
} D3D12_INDEX_BUFFER_STRIP_CUT_VALUE;
```

#### D3D12_PRIMITIVE_TOPOLOGY_TYPE

<a id="d3d12-primitive-topology-type"></a>

```cpp
typedef enum D3D12_PRIMITIVE_TOPOLOGY_TYPE
{
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_UNDEFINED = 0,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_POINT     = 1,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_LINE      = 2,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE  = 3,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_PATCH     = 4
} D3D12_PRIMITIVE_TOPOLOGY_TYPE;
```

#### D3D12_INPUT_ELEMENT_DESC members

`SemanticName`

The HLSL semantic associated with this element in a shader input-signature. See [HLSL Semantics](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-semantics) for more info.

`SemanticIndex`

The semantic index for the element. A semantic index modifies a semantic, with an integer index number. A semantic index is only needed in a case where there is more than one element with the same semantic. For example, a 4x4 matrix would have four components each with the semantic name **matrix**, however each of the four <ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_INPUT_ELEMENT_DESC:3:modified:source-1ad94f3863cf3c55-0-0 -->components<!-- d3d12-review-inline:end:pipeline:P-D3D12_INPUT_ELEMENT_DESC:3:modified:source-1ad94f3863cf3c55-0-0 --></ins> would have different semantic indices (0, 1, 2, and 3).

`Format`

A [DXGI_FORMAT](formats.md#dxgi-format)-typed value that specifies the format of the element data.

`InputSlot`

An integer value that identifies the <ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_INPUT_ELEMENT_DESC:7:modified:SG2 -->input assembler<!-- d3d12-review-inline:end:pipeline:P-D3D12_INPUT_ELEMENT_DESC:7:modified:SG2 --></ins> slot. For more info, see [Input Slots](vertex-processing.md#input-assembly). Valid values are from 0 through 31 (`D3D12_IA_VERTEX_INPUT_RESOURCE_SLOT_COUNT` slots).

`AlignedByteOffset`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_INPUT_ELEMENT_DESC:9:modified:challenge-p1 -->Offset, in bytes, to this element from the start of the vertex.<!-- d3d12-review-inline:end:pipeline:P-D3D12_INPUT_ELEMENT_DESC:9:modified:challenge-p1 --></ins> Use D3D12\_APPEND\_ALIGNED\_ELEMENT (0xffffffff) for convenience to define the current element directly after the previous one, including any packing if necessary.

`InputSlotClass`

A value that identifies the input data class for a single input slot.

`InstanceDataStepRate`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_INPUT_ELEMENT_DESC:13 -->The number of instances to draw using the same per-instance data before advancing in the buffer by one element. This value must be 0 for an element that contains per-vertex data (the slot class is set to the D3D12\_INPUT\_CLASSIFICATION\_PER\_VERTEX\_DATA member of [`D3D12_INPUT_CLASSIFICATION`](#d3d12-input-classification)).<!-- d3d12-review-inline:end:pipeline:P-D3D12_INPUT_ELEMENT_DESC:13 --></ins>

#### D3D12_INPUT_LAYOUT_DESC members

`pInputElementDescs`

An array of [`D3D12_INPUT_ELEMENT_DESC`](#d3d12-input-element-desc) structures that describe the data types of the <ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_INPUT_LAYOUT_DESC:1:modified:SG2 -->input assembler<!-- d3d12-review-inline:end:pipeline:P-D3D12_INPUT_LAYOUT_DESC:1:modified:SG2 --></ins> stage.

`NumElements`

The number of input-data types in the array of input elements that the **pInputElementDescs** member points to.

<a id="d3d12-so-declaration-entry"></a>

#### D3D12_SO_DECLARATION_ENTRY

<a id="d3d12_so_declaration_entry-members"></a>

<ins><!-- d3d12-review-inline:begin:pipeline:F-T-D3D12_SO_DECLARATION_ENTRY:0:authored:migration-71b195ea5aaed084-0 -->Defined in [D3D12_SO_DECLARATION_ENTRY](geometry-shaders-and-stream-output.md#so-declaration-entry).<!-- d3d12-review-inline:end:pipeline:F-T-D3D12_SO_DECLARATION_ENTRY:0:authored:migration-71b195ea5aaed084-0 --></ins>

<a id="d3d12-stream-output-desc"></a>

#### D3D12_STREAM_OUTPUT_DESC

<a id="d3d12_stream_output_desc-members"></a>

<ins><!-- d3d12-review-inline:begin:pipeline:F-T-D3D12_STREAM_OUTPUT_DESC:0:authored:migration-5876c81123d2a5f4-0 -->Defined in [D3D12_STREAM_OUTPUT_DESC](geometry-shaders-and-stream-output.md#stream-output-desc).<!-- d3d12-review-inline:end:pipeline:F-T-D3D12_STREAM_OUTPUT_DESC:0:authored:migration-5876c81123d2a5f4-0 --></ins>

<a id="input-layout-constraints"></a>

#### Input layout and stream output constraints

<ins><!-- d3d12-review-inline:begin:pipeline:N-input-context:0:authored:migration-c95020b9d3bb63f4-0 -->Element formats must support vertex input and be compatible with the vertex shader input signature.<!-- d3d12-review-inline:end:pipeline:N-input-context:0:authored:migration-c95020b9d3bb63f4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-input-storage:0:authored:migration-e0b29702a3b0093a-0 -->A nonempty input layout or stream output count requires the corresponding valid array storage. Stream output may use `D3D12_SO_NO_RASTERIZED_STREAM` to select no rasterized stream. Input layout elements cannot exceed `D3D12_IA_VERTEX_INPUT_STRUCTURE_ELEMENT_COUNT` (32). Elements sharing an `InputSlot` must have the same `InputSlotClass` and `InstanceDataStepRate`. For per-instance data, a step rate of zero means that the instance data is never advanced. `D3D12_APPEND_ALIGNED_ELEMENT` places an element after the preceding element in the same input slot, rounded up to the new element format's required alignment. If it is the first element in that slot, its appended offset is zero.<!-- d3d12-review-inline:end:pipeline:N-input-storage:0:authored:migration-e0b29702a3b0093a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-root-permissions:0:authored:migration-7d72cd0320a9a548-0 -->A nonempty input layout requires the root signature's `D3D12_ROOT_SIGNATURE_FLAG_ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT` permission. Enabled stream output requires `D3D12_ROOT_SIGNATURE_FLAG_ALLOW_STREAM_OUTPUT`.<!-- d3d12-review-inline:end:pipeline:N-root-permissions:0:authored:migration-7d72cd0320a9a548-0 --></ins>

<a id="blend-state"></a>

### Blend and output formats

#### D3D12_BLEND

<a id="d3d12-blend"></a>

```cpp
typedef enum D3D12_BLEND
{
    D3D12_BLEND_ZERO = 1,
    D3D12_BLEND_ONE = 2,
    D3D12_BLEND_SRC_COLOR = 3,
    D3D12_BLEND_INV_SRC_COLOR = 4,
    D3D12_BLEND_SRC_ALPHA = 5,
    D3D12_BLEND_INV_SRC_ALPHA = 6,
    D3D12_BLEND_DEST_ALPHA = 7,
    D3D12_BLEND_INV_DEST_ALPHA = 8,
    D3D12_BLEND_DEST_COLOR = 9,
    D3D12_BLEND_INV_DEST_COLOR = 10,
    D3D12_BLEND_SRC_ALPHA_SAT = 11,
    D3D12_BLEND_BLEND_FACTOR = 14,
    D3D12_BLEND_INV_BLEND_FACTOR = 15,
    D3D12_BLEND_SRC1_COLOR = 16,
    D3D12_BLEND_INV_SRC1_COLOR = 17,
    D3D12_BLEND_SRC1_ALPHA = 18,
    D3D12_BLEND_INV_SRC1_ALPHA = 19,
    D3D12_BLEND_ALPHA_FACTOR = 20,
    D3D12_BLEND_INV_ALPHA_FACTOR = 21
} D3D12_BLEND;
```

#### D3D12_BLEND_OP

<a id="d3d12-blend-op"></a>

```cpp
typedef enum D3D12_BLEND_OP
{
    D3D12_BLEND_OP_ADD = 1,
    D3D12_BLEND_OP_SUBTRACT = 2,
    D3D12_BLEND_OP_REV_SUBTRACT = 3,
    D3D12_BLEND_OP_MIN = 4,
    D3D12_BLEND_OP_MAX = 5,
} D3D12_BLEND_OP;
```

#### D3D12_LOGIC_OP

```cpp
typedef enum D3D12_LOGIC_OP
{
    D3D12_LOGIC_OP_CLEAR = 0,
    D3D12_LOGIC_OP_SET,
    D3D12_LOGIC_OP_COPY,
    D3D12_LOGIC_OP_COPY_INVERTED,
    D3D12_LOGIC_OP_NOOP,
    D3D12_LOGIC_OP_INVERT,
    D3D12_LOGIC_OP_AND,
    D3D12_LOGIC_OP_NAND,
    D3D12_LOGIC_OP_OR,
    D3D12_LOGIC_OP_NOR,
    D3D12_LOGIC_OP_XOR,
    D3D12_LOGIC_OP_EQUIV,
    D3D12_LOGIC_OP_AND_REVERSE,
    D3D12_LOGIC_OP_AND_INVERTED,
    D3D12_LOGIC_OP_OR_REVERSE,
    D3D12_LOGIC_OP_OR_INVERTED,
} D3D12_LOGIC_OP;
```

#### D3D12_COLOR_WRITE_ENABLE

<a id="d3d12-color-write-enable"></a>

```cpp
typedef enum D3D12_COLOR_WRITE_ENABLE
{
    D3D12_COLOR_WRITE_ENABLE_RED = 1,
    D3D12_COLOR_WRITE_ENABLE_GREEN = 2,
    D3D12_COLOR_WRITE_ENABLE_BLUE = 4,
    D3D12_COLOR_WRITE_ENABLE_ALPHA = 8,
    D3D12_COLOR_WRITE_ENABLE_ALL = (D3D12_COLOR_WRITE_ENABLE_RED|D3D12_COLOR_WRITE_ENABLE_GREEN|
        D3D12_COLOR_WRITE_ENABLE_BLUE|D3D12_COLOR_WRITE_ENABLE_ALPHA),
} D3D12_COLOR_WRITE_ENABLE;
```

#### D3D12_RENDER_TARGET_BLEND_DESC

<a id="d3d12-render-target-blend-desc"></a>

```cpp
typedef struct D3D12_RENDER_TARGET_BLEND_DESC
{
    BOOL BlendEnable;
    BOOL LogicOpEnable;
    D3D12_BLEND SrcBlend;
    D3D12_BLEND DestBlend;
    D3D12_BLEND_OP BlendOp;
    D3D12_BLEND SrcBlendAlpha;
    D3D12_BLEND DestBlendAlpha;
    D3D12_BLEND_OP BlendOpAlpha;
    D3D12_LOGIC_OP LogicOp;
    UINT8 RenderTargetWriteMask;
} D3D12_RENDER_TARGET_BLEND_DESC;
```

#### D3D12_BLEND_DESC

<a id="d3d12-blend-desc"></a>

```cpp
typedef struct D3D12_BLEND_DESC
{
    BOOL AlphaToCoverageEnable;
    BOOL IndependentBlendEnable;
    D3D12_RENDER_TARGET_BLEND_DESC RenderTarget[D3D12_SIMULTANEOUS_RENDER_TARGET_COUNT];
} D3D12_BLEND_DESC;
```

#### D3D12_RT_FORMAT_ARRAY

```cpp
typedef struct D3D12_RT_FORMAT_ARRAY
{
    DXGI_FORMAT RTFormats[D3D12_SIMULTANEOUS_RENDER_TARGET_COUNT];
    UINT NumRenderTargets;
} D3D12_RT_FORMAT_ARRAY;
```

#### D3D12_BLEND_DESC members

`AlphaToCoverageEnable`

Specifies whether to use alpha-to-coverage as a multisampling technique when setting a pixel to a render target. For more info about using alpha-to-coverage, see [Alpha-To-Coverage](output-merger.md#alpha-to-coverage).

`IndependentBlendEnable`

Specifies whether to enable independent blending in simultaneous render targets. Set to **TRUE** to enable independent blending. If set to **FALSE**, only the **RenderTarget**[0] members are used; **RenderTarget**[1..7] are ignored.

`RenderTarget[8]`

An array of [`D3D12_RENDER_TARGET_BLEND_DESC`](#d3d12-render-target-blend-desc) structures that describe the blend states for render targets; these correspond to the eight render targets that can be bound to the [output-merger stage](output-merger.md) at one time.

#### D3D12_RENDER_TARGET_BLEND_DESC members

`BlendEnable`

Specifies whether to enable (or disable) blending. Set to **TRUE** to enable blending.

Note

It's not valid for *LogicOpEnable* and *BlendEnable* to both be **TRUE**.

`LogicOpEnable`

Specifies whether to enable (or disable) a logical operation. Set to **TRUE** to enable a logical operation.

Note

It's not valid for *LogicOpEnable* and *BlendEnable* to both be **TRUE**.

`SrcBlend`

A [`D3D12_BLEND`](#d3d12-blend)-typed value that specifies the operation to perform on the RGB value that the pixel shader outputs. The **BlendOp** member defines how to combine the **SrcBlend** and **DestBlend** operations.

`DestBlend`

A [`D3D12_BLEND`](#d3d12-blend)-typed value that specifies the operation to perform on the current RGB value in the render target. The **BlendOp** member defines how to combine the **SrcBlend** and **DestBlend** operations.

`BlendOp`

A [`D3D12_BLEND_OP`](#d3d12-blend-op)-typed value that defines how to combine the **SrcBlend** and **DestBlend** operations.

`SrcBlendAlpha`

A [`D3D12_BLEND`](#d3d12-blend)-typed value that specifies the operation to perform on the alpha value that the pixel shader outputs. Blend options that end in \_COLOR are not allowed. The **BlendOpAlpha** member defines how to combine the **SrcBlendAlpha** and **DestBlendAlpha** operations.

`DestBlendAlpha`

A [`D3D12_BLEND`](#d3d12-blend)-typed value that specifies the operation to perform on the current alpha value in the render target. Blend options that end in \_COLOR are not allowed. The **BlendOpAlpha** member defines how to combine the **SrcBlendAlpha** and **DestBlendAlpha** operations.

`BlendOpAlpha`

A [`D3D12_BLEND_OP`](#d3d12-blend-op)-typed value that defines how to combine the **SrcBlendAlpha** and **DestBlendAlpha** operations.

`LogicOp`

A [`D3D12_LOGIC_OP`](output-merger.md#d3d12-logic-op)-typed value that specifies the logical operation to configure for the render target.

`RenderTargetWriteMask`

A combination of [`D3D12_COLOR_WRITE_ENABLE`](#d3d12-color-write-enable)-typed values that are combined by using a bitwise OR operation. The resulting value specifies a write mask.

<ins><!-- d3d12-review-inline:begin:pipeline:P-logic-exclusion:0:modified:migration-5670fda5de76d32d-0 -->When you set the **LogicOpEnable** member of the first element of the **RenderTarget** array (**RenderTarget**[0]) to **TRUE**, you must also set the **BlendEnable** member of **RenderTarget**[0] to **FALSE**, and the **IndependentBlendEnable** member of `D3D12_BLEND_DESC` to **FALSE**. This reflects the limitation in hardware that you can't mix logic operations with blending across multiple render targets, and that when you use a logic operation, you must apply the same logic operation to all render targets.<!-- d3d12-review-inline:end:pipeline:P-logic-exclusion:0:modified:migration-5670fda5de76d32d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-alpha-factor:0:authored:migration-a2e3bffcaa50b558-0 -->`D3D12_BLEND_ALPHA_FACTOR` and `D3D12_BLEND_INV_ALPHA_FACTOR` use the alpha component of the command list blend factor and require `D3D12_FEATURE_DATA_D3D12_OPTIONS13.AlphaBlendFactorSupported`. Logic operations require the `D3D12_FEATURE_DATA_D3D12_OPTIONS.OutputMergerLogicOp` capability. The two feature conditions are independent.<!-- d3d12-review-inline:end:pipeline:N-alpha-factor:0:authored:migration-a2e3bffcaa50b558-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-formats:0:authored:migration-f54e6a37f36ccd02-0 -->`NumRenderTargets` selects the active `RTVFormats` entries and cannot exceed eight. `DSVFormat`, active render target formats and `SampleDesc` describe the attachments expected by the pipeline, not bindings of resource views. [Formats](formats.md#support) defines per-format and sample support. See [R9G9B9E5 write mask restriction](../D3D12R9G9B9E5Format.md#interaction-with-rendertargetwritemask) for the `RenderTargetWriteMask` restriction on the R9G9B9E5 format.<!-- d3d12-review-inline:end:pipeline:N-formats:0:authored:migration-f54e6a37f36ccd02-0 --></ins>

<a id="rasterizer"></a>

### Rasterizer descriptions

#### D3D12_FILL_MODE

<a id="d3d12-fill-mode"></a>

```cpp
typedef enum D3D12_FILL_MODE
{
    D3D12_FILL_MODE_WIREFRAME = 2,
    D3D12_FILL_MODE_SOLID = 3
} D3D12_FILL_MODE;
```

#### D3D12_CULL_MODE

<a id="d3d12-cull-mode"></a>

```cpp
typedef enum D3D12_CULL_MODE
{
    D3D12_CULL_MODE_NONE = 1,
    D3D12_CULL_MODE_FRONT = 2,
    D3D12_CULL_MODE_BACK = 3
} D3D12_CULL_MODE;
```

#### D3D12_CONSERVATIVE_RASTERIZATION_MODE

<a id="d3d12-conservative-rasterization-mode"></a>

```cpp
typedef enum D3D12_CONSERVATIVE_RASTERIZATION_MODE
{
    D3D12_CONSERVATIVE_RASTERIZATION_MODE_OFF       = 0,
    D3D12_CONSERVATIVE_RASTERIZATION_MODE_ON        = 1,
} D3D12_CONSERVATIVE_RASTERIZATION_MODE;
```

#### D3D12_LINE_RASTERIZATION_MODE

```cpp
typedef enum D3D12_LINE_RASTERIZATION_MODE
{
    D3D12_LINE_RASTERIZATION_MODE_ALIASED,
    D3D12_LINE_RASTERIZATION_MODE_ALPHA_ANTIALIASED,
    D3D12_LINE_RASTERIZATION_MODE_QUADRILATERAL_WIDE,
    D3D12_LINE_RASTERIZATION_MODE_QUADRILATERAL_NARROW,
} D3D12_LINE_RASTERIZATION_MODE;
```

#### D3D12_RASTERIZER_DESC

<a id="d3d12-rasterizer-desc"></a>

```cpp
typedef struct D3D12_RASTERIZER_DESC
{
    D3D12_FILL_MODE FillMode;
    D3D12_CULL_MODE CullMode;
    BOOL FrontCounterClockwise;
    INT DepthBias;
    FLOAT DepthBiasClamp;
    FLOAT SlopeScaledDepthBias;
    BOOL DepthClipEnable;
    BOOL MultisampleEnable;
    BOOL AntialiasedLineEnable;
    UINT ForcedSampleCount;
    D3D12_CONSERVATIVE_RASTERIZATION_MODE ConservativeRaster;
} D3D12_RASTERIZER_DESC;
```

#### D3D12_RASTERIZER_DESC1

```cpp
typedef struct D3D12_RASTERIZER_DESC1
{
    D3D12_FILL_MODE FillMode;
    D3D12_CULL_MODE CullMode;
    BOOL FrontCounterClockwise;
    FLOAT DepthBias;
    FLOAT DepthBiasClamp;
    FLOAT SlopeScaledDepthBias;
    BOOL DepthClipEnable;
    BOOL MultisampleEnable;
    BOOL AntialiasedLineEnable;
    UINT ForcedSampleCount;
    D3D12_CONSERVATIVE_RASTERIZATION_MODE ConservativeRaster;
} D3D12_RASTERIZER_DESC1;
```

#### D3D12_RASTERIZER_DESC2

```cpp
typedef struct D3D12_RASTERIZER_DESC2
{
    D3D12_FILL_MODE FillMode;
    D3D12_CULL_MODE CullMode;
    BOOL FrontCounterClockwise;
    FLOAT DepthBias;
    FLOAT DepthBiasClamp;
    FLOAT SlopeScaledDepthBias;
    BOOL DepthClipEnable;
    D3D12_LINE_RASTERIZATION_MODE LineRasterizationMode;
    UINT ForcedSampleCount;
    D3D12_CONSERVATIVE_RASTERIZATION_MODE ConservativeRaster;
} D3D12_RASTERIZER_DESC2;
```

`FillMode`

A [`D3D12_FILL_MODE`](#d3d12-fill-mode)-typed value that specifies the fill mode to use when rendering.

`CullMode`

A [`D3D12_CULL_MODE`](#d3d12-cull-mode)-typed value that specifies that triangles facing the specified direction are not drawn.

`FrontCounterClockwise`

Determines if a triangle is front- or back-facing. If this member is **TRUE**, a triangle will be considered front-facing if its vertices are counter-clockwise on the render target and considered back-facing if they are clockwise. If this parameter is **FALSE**, the opposite is true.

`DepthBias`

Depth value added to a given pixel. For info about depth bias, see [Depth Bias](rasterization.md#depth-bias).

`DepthBiasClamp`

Maximum depth bias of a pixel. For info about depth bias, see [Depth Bias](rasterization.md#depth-bias).

`SlopeScaledDepthBias`

Scalar on a given pixel's slope. For info about depth bias, see [Depth Bias](rasterization.md#depth-bias).

`DepthClipEnable`

Specifies whether to enable clipping based on distance.

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_RASTERIZER_DESC:14 -->Disabling depth clipping does not disable the other required clipping stages. See [Clipping](rasterization.md#clipping) for clipping behavior.<!-- d3d12-review-inline:end:pipeline:P-D3D12_RASTERIZER_DESC:14 --></ins>

`MultisampleEnable`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_RASTERIZER_DESC:16 -->Selects the line algorithm together with **AntialiasedLineEnable**. This field does not enable or disable point/triangle multisampling. See [line mode selection](rasterization.md#line-mode-selection).<!-- d3d12-review-inline:end:pipeline:P-D3D12_RASTERIZER_DESC:16 --></ins>

`AntialiasedLineEnable`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_RASTERIZER_DESC:18 -->Specifies whether to enable line antialiasing; only applies if doing line drawing and **MultisampleEnable** is **FALSE**. See [line mode selection](rasterization.md#line-mode-selection).<!-- d3d12-review-inline:end:pipeline:P-D3D12_RASTERIZER_DESC:18 --></ins>

`ForcedSampleCount`

<!-- d3d12-review-alert:begin:pipeline:P-D3D12_RASTERIZER_DESC:21:modified:migration-fe1bcfd8ab421e4b-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> The sample count that is forced while UAV rendering or rasterizing. Valid values are 0, 1, 4, 8, and optionally 16. 0 indicates that the sample count is not forced.
> **Note** If you want to render with **ForcedSampleCount** set to 1 or greater, you must follow these guidelines:
> - Don't bind depth-stencil views.
> - Disable depth testing.
> - Ensure the shader doesn't output depth.
> - If you have any render target views bound ([`D3D12_DESCRIPTOR_HEAP_TYPE_RTV`](binding.md#d3d12-descriptor-heap-type)) and **ForcedSampleCount** is greater than 1, ensure that every render target has only a single sample.
> - Don't operate the shader at sample frequency. Therefore, [ID3D12ShaderReflection::IsSampleFrequencyShader](https://learn.microsoft.com/en-us/windows/win32/api/d3d12shader/nf-d3d12shader-id3d12shaderreflection-issamplefrequencyshader) returns **FALSE**.

<!-- d3d12-review-alert:end:pipeline:P-D3D12_RASTERIZER_DESC:21:modified:migration-fe1bcfd8ab421e4b-0 -->

Otherwise, rendering behavior is undefined.

`ConservativeRaster`

A [`D3D12_CONSERVATIVE_RASTERIZATION_MODE`](#d3d12-conservative-rasterization-mode)-typed value that identifies whether conservative rasterization is on or off.

<a id="versioned-rasterizer"></a>

#### Versioned rasterizer fields

To set the initial dynamic depth bias state, `D3D12_RASTERIZER_DESC1` has a `FLOAT` declared `DepthBias`. The value is part of the rasterizer payload supplied during pipeline creation<ins><!-- d3d12-review-inline:begin:pipeline:C-float-bias:0:modified:GRI04 -->. `SetPipelineState` sets the dynamic depth bias state from this payload<!-- d3d12-review-inline:end:pipeline:C-float-bias:0:modified:GRI04 --></ins>. Providing a non-integral value on unsupported hardware will result in a debug layer warning, as those values will be cast to `INT` before being submitted to the driver.

<ins><!-- d3d12-review-inline:begin:pipeline:C-line-version:0 -->`D3D12_RASTERIZER_DESC2` replaces the two legacy line selection BOOLs with `LineRasterizationMode`. `D3D12_FEATURE_DATA_D3D12_OPTIONS19` reports `RasterizerDesc2Supported` indicating that the struct itself is supported, and `NarrowQuadrilateralLinesSupported` indicating that `D3D12_LINE_RASTERIZATION_MODE_QUADRILATERAL_NARROW` can be used.<!-- d3d12-review-inline:end:pipeline:C-line-version:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-line-modes:0:authored:migration-1f40fabb05de18fe-0 -->See [line mode selection](rasterization.md#line-mode-selection) for the legacy Boolean combinations, explicit `LineRasterizationMode` selection and wide/narrow coverage.<!-- d3d12-review-inline:end:pipeline:N-line-modes:0:authored:migration-1f40fabb05de18fe-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-conservative:0:authored:migration-8cd36d4518319eea-0 -->Enabling conservative rasterization requires a supported `D3D12_FEATURE_DATA_D3D12_OPTIONS.ConservativeRasterizationTier`.<!-- d3d12-review-inline:end:pipeline:N-conservative:0:authored:migration-8cd36d4518319eea-0 --></ins>

<a id="depth-stencil"></a>

### Depth/stencil descriptions

#### D3D12_DEPTH_WRITE_MASK

<a id="d3d12-depth-write-mask"></a>

```cpp
typedef enum D3D12_DEPTH_WRITE_MASK
{
    D3D12_DEPTH_WRITE_MASK_ZERO = 0,
    D3D12_DEPTH_WRITE_MASK_ALL = 1
} D3D12_DEPTH_WRITE_MASK;
```

#### D3D12_COMPARISON_FUNC

<a id="d3d12-comparison-func"></a>

```cpp
typedef enum D3D12_COMPARISON_FUNC
{
    D3D12_COMPARISON_FUNC_NONE = 0,
    D3D12_COMPARISON_FUNC_NEVER = 1,
    D3D12_COMPARISON_FUNC_LESS = 2,
    D3D12_COMPARISON_FUNC_EQUAL = 3,
    D3D12_COMPARISON_FUNC_LESS_EQUAL = 4,
    D3D12_COMPARISON_FUNC_GREATER = 5,
    D3D12_COMPARISON_FUNC_NOT_EQUAL = 6,
    D3D12_COMPARISON_FUNC_GREATER_EQUAL = 7,
    D3D12_COMPARISON_FUNC_ALWAYS = 8
} D3D12_COMPARISON_FUNC;
```

#### D3D12_STENCIL_OP

<a id="d3d12-stencil-op"></a>

```cpp
typedef enum D3D12_STENCIL_OP
{
    D3D12_STENCIL_OP_KEEP = 1,
    D3D12_STENCIL_OP_ZERO = 2,
    D3D12_STENCIL_OP_REPLACE = 3,
    D3D12_STENCIL_OP_INCR_SAT = 4,
    D3D12_STENCIL_OP_DECR_SAT = 5,
    D3D12_STENCIL_OP_INVERT = 6,
    D3D12_STENCIL_OP_INCR = 7,
    D3D12_STENCIL_OP_DECR = 8
} D3D12_STENCIL_OP;
```

#### D3D12_DEPTH_STENCILOP_DESC

<a id="d3d12-depth-stencilop-desc"></a>

```cpp
typedef struct D3D12_DEPTH_STENCILOP_DESC
{
    D3D12_STENCIL_OP StencilFailOp;
    D3D12_STENCIL_OP StencilDepthFailOp;
    D3D12_STENCIL_OP StencilPassOp;
    D3D12_COMPARISON_FUNC StencilFunc;
} D3D12_DEPTH_STENCILOP_DESC;
```

#### D3D12_DEPTH_STENCILOP_DESC1

```cpp
typedef struct D3D12_DEPTH_STENCILOP_DESC1
{
    D3D12_STENCIL_OP StencilFailOp;
    D3D12_STENCIL_OP StencilDepthFailOp;
    D3D12_STENCIL_OP StencilPassOp;
    D3D12_COMPARISON_FUNC StencilFunc;
    UINT8 StencilReadMask;
    UINT8 StencilWriteMask;
} D3D12_DEPTH_STENCILOP_DESC1;
```

#### D3D12_DEPTH_STENCIL_DESC

<a id="d3d12-depth-stencil-desc"></a>

```cpp
typedef struct D3D12_DEPTH_STENCIL_DESC
{
    BOOL DepthEnable;
    D3D12_DEPTH_WRITE_MASK DepthWriteMask;
    D3D12_COMPARISON_FUNC DepthFunc;
    BOOL StencilEnable;
    UINT8 StencilReadMask;
    UINT8 StencilWriteMask;
    D3D12_DEPTH_STENCILOP_DESC FrontFace;
    D3D12_DEPTH_STENCILOP_DESC BackFace;
} D3D12_DEPTH_STENCIL_DESC;
```

#### D3D12_DEPTH_STENCIL_DESC1

```cpp
typedef struct D3D12_DEPTH_STENCIL_DESC1
{
    BOOL DepthEnable;
    D3D12_DEPTH_WRITE_MASK DepthWriteMask;
    D3D12_COMPARISON_FUNC DepthFunc;
    BOOL StencilEnable;
    UINT8 StencilReadMask;
    UINT8 StencilWriteMask;
    D3D12_DEPTH_STENCILOP_DESC FrontFace;
    D3D12_DEPTH_STENCILOP_DESC BackFace;
    BOOL DepthBoundsTestEnable;
} D3D12_DEPTH_STENCIL_DESC1;
```

#### D3D12_DEPTH_STENCIL_DESC2

```cpp
typedef struct D3D12_DEPTH_STENCIL_DESC2
{
    BOOL DepthEnable;
    D3D12_DEPTH_WRITE_MASK DepthWriteMask;
    D3D12_COMPARISON_FUNC DepthFunc;
    BOOL StencilEnable;
    D3D12_DEPTH_STENCILOP_DESC1 FrontFace;
    D3D12_DEPTH_STENCILOP_DESC1 BackFace;
    BOOL DepthBoundsTestEnable;
} D3D12_DEPTH_STENCIL_DESC2;
```

#### D3D12_DEPTH_STENCILOP_DESC members

`StencilFailOp`

A [`D3D12_STENCIL_OP`](#d3d12-stencil-op)-typed value that identifies the stencil operation to perform when stencil testing fails.

`StencilDepthFailOp`

A [`D3D12_STENCIL_OP`](#d3d12-stencil-op)-typed value that identifies the stencil operation to perform when stencil testing passes and depth testing fails.

`StencilPassOp`

A [`D3D12_STENCIL_OP`](#d3d12-stencil-op)-typed value that identifies the stencil operation to perform when stencil testing and depth testing both pass.

`StencilFunc`

A [`D3D12_COMPARISON_FUNC`](#d3d12-comparison-func)-typed value that identifies the function that compares stencil data against existing stencil data.

#### D3D12_DEPTH_STENCIL_DESC members

`DepthEnable`

Specifies whether to enable depth testing. Set this member to **TRUE** to enable depth testing.

`DepthWriteMask`

A [`D3D12_DEPTH_WRITE_MASK`](#d3d12-depth-write-mask)-typed value that identifies a portion of the depth-stencil buffer that can be modified by depth data.

`DepthFunc`

A [`D3D12_COMPARISON_FUNC`](#d3d12-comparison-func)-typed value that identifies a function that compares depth data against existing depth data.

`StencilEnable`

Specifies whether to enable stencil testing. Set this member to **TRUE** to enable stencil testing.

`StencilReadMask`

Identify a portion of the depth-stencil buffer for reading stencil data.

`StencilWriteMask`

Identify a portion of the depth-stencil buffer for writing stencil data.

`FrontFace`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_DEPTH_STENCIL_DESC:13 -->A [`D3D12_DEPTH_STENCILOP_DESC`](#d3d12-depth-stencilop-desc) structure that describes how to use the results of the depth test and the stencil test for front-facing primitives as defined by rasterizer winding state.<!-- d3d12-review-inline:end:pipeline:P-D3D12_DEPTH_STENCIL_DESC:13 --></ins>

`BackFace`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_DEPTH_STENCIL_DESC:15 -->A [`D3D12_DEPTH_STENCILOP_DESC`](#d3d12-depth-stencilop-desc) structure that describes how to use the results of the depth test and the stencil test for back-facing primitives as defined by rasterizer winding state.<!-- d3d12-review-inline:end:pipeline:P-D3D12_DEPTH_STENCIL_DESC:15 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-depth-versions:0:authored:migration-991928b2547f878f-0 -->`D3D12_DEPTH_STENCIL_DESC1` adds `DepthBoundsTestEnable`. Support is reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS2.DepthBoundsTestSupported`. `D3D12_DEPTH_STENCIL_DESC2` moves the read/write masks into its per-face `D3D12_DEPTH_STENCILOP_DESC1` members. Independent front/back support is reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS14.IndependentFrontAndBackStencilRefMaskSupported`. See [Stencil references](command-list-state.md#stencil-references) and [Depth bounds range](command-list-state.md#depth-bounds) for the corresponding dynamic command list state.<!-- d3d12-review-inline:end:pipeline:N-depth-versions:0:authored:migration-991928b2547f878f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-mask-fallback:0:authored:migration-b22a26697b2e1d89-0 -->When independent front/back stencil masks are unsupported, the front and back read masks must match each other, and the front and back write masks must match each other. This does not prohibit the DESC2 representation when those masks agree.<!-- d3d12-review-inline:end:pipeline:N-mask-fallback:0:authored:migration-b22a26697b2e1d89-0 --></ins>

<a id="state-defaults"></a>

### State description defaults

<ins><!-- d3d12-review-inline:begin:pipeline:N-default-scope:0:authored:migration-a32ae6967ea8604e-0 -->An application that uses an aggregate pipeline description supplies each state description explicitly. The runtime supplies defaults for optional records omitted from a pipeline state stream. Description version upgrade rules determine which additional defaults it supplies when an older version is selected.<!-- d3d12-review-inline:end:pipeline:N-default-scope:0:authored:migration-a32ae6967ea8604e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-shared-state-objects-owner:0:authored:migration-f01a555f18a8f454-0 -->See [Defaults for subobjects missing from a generic program](state-objects.md#defaults-for-subobjects-missing-from-a-generic-program) for the defaults used by [generic programs](state-objects.md#generic-programs), which reuse the graphics and compute pipeline definitions in this chapter.<!-- d3d12-review-inline:end:pipeline:N-shared-state-objects-owner:0:authored:migration-f01a555f18a8f454-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-version-defaults:0:authored:migration-ff56693b76b75501-0 -->Selecting the original `D3D12_DEPTH_STENCIL_DESC` supplies `DepthBoundsTestEnable == FALSE` when it is expanded to the newer description. The common stencil read/write masks in DESC and DESC1 are propagated to both faces of DESC2. Their standard 0xff read/write defaults therefore apply to each face. The standard legacy rasterizer defaults have both line selection BOOLs false, corresponding to `D3D12_LINE_RASTERIZATION_MODE_ALIASED`. Conversion to DESC1 or DESC2 preserves the selected bias and line state.<!-- d3d12-review-inline:end:pipeline:N-version-defaults:0:authored:migration-ff56693b76b75501-0 --></ins>

#### D3D12_BLEND_DESC defaults

Here are the default values for blend state.

| State | Default Value |
| --- | --- |
| AlphaToCoverageEnable | **FALSE** |
| IndependentBlendEnable | **FALSE** |
| RenderTarget[0].BlendEnable | **FALSE** |
| RenderTarget[0].LogicOpEnable | **FALSE** |
| RenderTarget[0].SrcBlend | `D3D12_BLEND_ONE` |
| RenderTarget[0].DestBlend | `D3D12_BLEND_ZERO` |
| RenderTarget[0].BlendOp | `D3D12_BLEND_OP_ADD` |
| RenderTarget[0].SrcBlendAlpha | `D3D12_BLEND_ONE` |
| RenderTarget[0].DestBlendAlpha | `D3D12_BLEND_ZERO` |
| RenderTarget[0].BlendOpAlpha | `D3D12_BLEND_OP_ADD` |
| RenderTarget[0].LogicOp | `D3D12_LOGIC_OP_NOOP` |
| RenderTarget[0].RenderTargetWriteMask | `D3D12_COLOR_WRITE_ENABLE_ALL` |

#### D3D12_RASTERIZER_DESC defaults

| State | Default Value |
| --- | --- |
| **FillMode** | `D3D12_FILL_MODE_SOLID` |
| **CullMode** | `D3D12_CULL_MODE_BACK` |
| **FrontCounterClockwise** | **FALSE** |
| **DepthBias** | 0 |
| **DepthBiasClamp** | 0.0f |
| **SlopeScaledDepthBias** | 0.0f |
| **DepthClipEnable** | **TRUE** |
| **MultisampleEnable** | **FALSE** |
| **AntialiasedLineEnable** | **FALSE** |
| **ForcedSampleCount** | 0 |
| **ConservativeRaster** | `D3D12_CONSERVATIVE_RASTERIZATION_MODE_OFF` |

#### D3D12_DEPTH_STENCIL_DESC defaults

This table shows the default values of depth-stencil states.

| State | Default Value |
| --- | --- |
| DepthEnable | TRUE |
| DepthWriteMask | `D3D12_DEPTH_WRITE_MASK_ALL` |
| DepthFunc | `D3D12_COMPARISON_FUNC_LESS` |
| StencilEnable | FALSE |
| StencilReadMask | `D3D12_DEFAULT_STENCIL_READ_MASK` |
| StencilWriteMask | `D3D12_DEFAULT_STENCIL_WRITE_MASK` |
| FrontFace.StencilFailOp <br>and<br><br>BackFace.StencilFailOp | `D3D12_STENCIL_OP_KEEP` |
| FrontFace.StencilDepthFailOp <br>and<br><br>BackFace.StencilDepthFailOp | `D3D12_STENCIL_OP_KEEP` |
| FrontFace.StencilPassOp <br>and<br><br>BackFace.StencilPassOp | `D3D12_STENCIL_OP_KEEP` |
| FrontFace.StencilFunc <br>and<br><br>BackFace.StencilFunc | `D3D12_COMPARISON_FUNC_ALWAYS` |

<a id="contributions"></a>

## Feature contributions and dynamic state

### D3D12_PIPELINE_STATE_FLAGS

<a id="d3d12-pipeline-state-flags"></a>

```cpp
typedef enum D3D12_PIPELINE_STATE_FLAGS
{
    D3D12_PIPELINE_STATE_FLAG_NONE = 0x0,
    D3D12_PIPELINE_STATE_FLAG_TOOL_DEBUG = 0x1,
    D3D12_PIPELINE_STATE_FLAG_DYNAMIC_DEPTH_BIAS = 0x4,
    D3D12_PIPELINE_STATE_FLAG_DYNAMIC_INDEX_BUFFER_STRIP_CUT = 0x8,
} D3D12_PIPELINE_STATE_FLAGS;
```

<ins><!-- d3d12-review-inline:begin:pipeline:N-tool-debug:0:authored:migration-f6c21468294a65f5-0 -->`D3D12_PIPELINE_STATE_FLAG_TOOL_DEBUG` requests additional compilation information for debugging. Applications can use this flag only on WARP devices.<!-- d3d12-review-inline:end:pipeline:N-tool-debug:0:authored:migration-f6c21468294a65f5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-dynamic:0:authored:migration-17379ad2ac97e6d8-0 -->`D3D12_PIPELINE_STATE_FLAG_DYNAMIC_DEPTH_BIAS` permits [`RSSetDepthBias`](rasterization.md#rssetdepthbias) only if the device reports [`DynamicDepthBiasSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options16) as true. `D3D12_PIPELINE_STATE_FLAG_DYNAMIC_INDEX_BUFFER_STRIP_CUT` permits [`IASetIndexBufferStripCutValue`](vertex-processing.md#iasetindexbufferstripcutvalue) only if the device reports [`DynamicIndexBufferStripCutSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options15) as true.<!-- d3d12-review-inline:end:pipeline:N-dynamic:0:authored:migration-17379ad2ac97e6d8-0 --></ins>

<a id="mesh-pipelines"></a>

### Mesh and amplification pipelines

<ins><!-- d3d12-review-inline:begin:pipeline:C-mesh:0 -->`ID3D12Device2::CreatePipelineState`, along with a pipeline state stream descriptor that has a mesh shader
and (optionally) an amplification shader attached,
creates a graphics pipeline state object.<!-- d3d12-review-inline:end:pipeline:C-mesh:0 --></ins>

The descriptor:

1.  must have IA and streamout disabled

2.  must have a mesh shader attached (`MS`)

3.  may optionally have an amplification shader attached (`AS`)

4.  must **not** have any other shader types attached (`VS`, `GS`, `HS`, `DS`)

5.  must use DXIL bytecode for all attached shaders

<ins><!-- d3d12-review-inline:begin:pipeline:N-mesh-cap:0:authored:migration-6b91b355e0a661f0-0 -->Mesh/amplification creation requires `D3D12_FEATURE_DATA_D3D12_OPTIONS7.MeshShaderTier` other than `D3D12_MESH_SHADER_TIER_NOT_SUPPORTED`. A mesh pipeline can also include its pixel shader.<!-- d3d12-review-inline:end:pipeline:N-mesh-cap:0:authored:migration-6b91b355e0a661f0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-mesh-creation-limits:0:authored:migration-f85163f41c846a11-0 -->PSO creation validates the AS-produced and MS-consumed payload sizes for agreement and checks the [combined payload/output storage limits](amplification-and-mesh-shaders.md#amplification-and-mesh-shader). View instancing also imposes storage requirements: output attributes and shared storage that depend on `SV_ViewID` are expanded for the declared views under the applicable tier, and must fit the [mesh output space limit](amplification-and-mesh-shaders.md#mesh-shader-output-size-limits) and [per-view shared storage rules](amplification-and-mesh-shaders.md#sv_viewid). This is not satisfied merely by each shader validating independently with one view. Automatic validation does not detect every violation of the ViewID-dependent groupshared storage limits. The limits apply whether or not validation detects a violation. See [mesh validation coverage](amplification-and-mesh-shaders.md#mesh-view-validation).<!-- d3d12-review-inline:end:pipeline:N-mesh-creation-limits:0:authored:migration-f85163f41c846a11-0 --></ins>

<a id="view-instancing"></a>

### View instancing

#### D3D12_VIEW_INSTANCING_FLAGS

```cpp
typedef enum D3D12_VIEW_INSTANCING_FLAGS
{
    D3D12_VIEW_INSTANCING_FLAG_NONE = 0x0,
    D3D12_VIEW_INSTANCING_FLAG_ENABLE_VIEW_INSTANCE_MASKING = 0x1,
} D3D12_VIEW_INSTANCING_FLAGS;
```

#### D3D12_VIEW_INSTANCE_LOCATION

```cpp
typedef struct D3D12_VIEW_INSTANCE_LOCATION
{
    UINT ViewportArrayIndex;
    UINT RenderTargetArrayIndex;
} D3D12_VIEW_INSTANCE_LOCATION;
```

#### D3D12_VIEW_INSTANCING_DESC

```cpp
typedef struct D3D12_VIEW_INSTANCING_DESC
{
    UINT ViewInstanceCount;
    const D3D12_VIEW_INSTANCE_LOCATION* pViewInstanceLocations;
    D3D12_VIEW_INSTANCING_FLAGS Flags;
} D3D12_VIEW_INSTANCING_DESC;
```

The reason the view instance count is fixed in the PSO is to allow whole
pipeline optimization based on the desired view count.

The absence of a view instancing declaration or ViewInstanceCount set to
0 in a PSO means view instancing is disabled. What disabled really means
is rendering behaves the same as having ViewInstanceCount set to 1.
Shaders that input SV_ViewID will only see the value 0 and whether or
not they input SV_ViewID, only one view instance is produced. In this
way an application can author shaders that are view instancing aware
that can function even in PSOs that have view instancing disabled.
Drivers that support shader model 6.1 (which exposes SV_ViewID ) but
which do not expose support for view instancing must still support
running shaders that input SV_ViewID in PSOs that declare
ViewInstanceCount as 0 (disabled) or 1 (the same).

---

`ViewportArrayIndex`

The index of the viewport in the viewports array to be used by the view instance associated with this location.

`RenderTargetArrayIndex`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_VIEW_INSTANCE_LOCATION:3 -->The render target array slice index used by this view instance; this is not an output merger render target slot number.<!-- d3d12-review-inline:end:pipeline:P-D3D12_VIEW_INSTANCE_LOCATION:3 --></ins>

`ViewInstanceCount`

Specifies the number of views to be used, up to D3D12\_MAX\_VIEW\_INSTANCE\_COUNT.

`pViewInstanceLocations`

The address of a memory location that contains **ViewInstanceCount** view instance location structures that specify the location of viewport/scissor and render target details of each view instance.

`Flags`

Configures view instancing with additional options.

<ins><!-- d3d12-review-inline:begin:pipeline:N-view-gate:0:authored:migration-2174bcbb4e474bdb-0 -->`ViewInstanceCount` cannot exceed `D3D12_MAX_VIEW_INSTANCE_COUNT` (4). `D3D12_FEATURE_DATA_D3D12_OPTIONS3.ViewInstancingTier` reports the supported tier. The view mask is command list state, not PSO state. See [View mask](command-list-state.md#view-mask).<!-- d3d12-review-inline:end:pipeline:N-view-gate:0:authored:migration-2174bcbb4e474bdb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-view-support:0:authored:migration-dd0b3cbd2de2a8a1-0 -->A view count greater than one or `D3D12_VIEW_INSTANCING_FLAG_ENABLE_VIEW_INSTANCE_MASKING` requires `ViewInstancingTier` other than `D3D12_VIEW_INSTANCING_TIER_NOT_SUPPORTED`. A count of one additionally requires device support for Shader Model 6.1 or higher, even if the shaders do not consume `SV_ViewID`. A count of zero disables view instancing and does not impose that creation requirement. Shaders that use `SV_ViewID` require Shader Model 6.1 support. Supported tiers do not introduce an additional prohibition on shader output of viewport/render target array indices. See [view-dependent stage storage and work ordering](vertex-processing.md#geometry-view-instancing) for how view instances execute across stages.<!-- d3d12-review-inline:end:pipeline:N-view-support:0:authored:migration-dd0b3cbd2de2a8a1-0 --></ins>

<a id="apis"></a>

## Creation and selection APIs

<a id="creation-validation"></a>

### Common creation validation and results

<ins><!-- d3d12-review-inline:begin:pipeline:N-creation-inputs:0:authored:migration-669e886edd89a459-0 -->Creation descriptions, their nested arrays/strings, shader byte buffers and cache input must be valid while the creation call consumes them. The created PSO maintains its internal shader/state/root signature dependencies.<!-- d3d12-review-inline:end:pipeline:N-creation-inputs:0:authored:migration-669e886edd89a459-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-validation-only:0:authored:migration-6925b56be8216bdc-0 -->For successful validation-only creation, a null `ppPipelineState` returns `S_FALSE` rather than a pipeline object. This is not an allocation-free or driver-call-free probe: runtime/shader/state validation can create internal subobjects, and it does not exercise final driver PSO creation.<!-- d3d12-review-inline:end:pipeline:N-validation-only:0:authored:migration-6925b56be8216bdc-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-creation-results:0:authored:migration-bdcd965011c0fea0-0 -->Successful object creation returns `S_OK`. Failed creation clears a supplied output pointer. Invalid descriptions/program combinations can return `E_INVALIDARG`; allocation failure can return `E_OUTOFMEMORY`, and driver failures can propagate. See [Cached pipeline data](#cached-data) for the additional cache compatibility errors.<!-- d3d12-review-inline:end:pipeline:N-creation-results:0:authored:migration-bdcd965011c0fea0-0 --></ins>

<a id="id3d12device-creategraphicspipelinestate"></a>

### ID3D12Device::CreateGraphicsPipelineState

#### Declaration

```cpp
HRESULT CreateGraphicsPipelineState(
    const D3D12_GRAPHICS_PIPELINE_STATE_DESC* pDesc,
    REFIID riid,
    void** ppPipelineState
    );
```

#### Behavior

Creates a graphics pipeline state object.

#### Parameters

`pDesc`

[in] A pointer to a [`D3D12_GRAPHICS_PIPELINE_STATE_DESC`](#d3d12-graphics-pipeline-state-desc) structure that describes graphics pipeline state.

`riid`

The globally unique identifier (**GUID**) for the pipeline state interface ([ID3D12PipelineState](#ordinary-pipeline-state)). The **REFIID**, or **GUID**, of the interface to the pipeline state can be obtained by using the \_\_uuidof() macro. For example, \_\_uuidof(ID3D12PipelineState) will get the **GUID** of the interface to a pipeline state.

`ppPipelineState`

[out] <ins><!-- d3d12-review-inline:begin:pipeline:Q-id3d12device-creategraphicspipelinestate:6 -->A pointer to a memory block that receives a pointer to the [ID3D12PipelineState](#ordinary-pipeline-state) interface for the pipeline state object. The pipeline state object is an immutable state object.<!-- d3d12-review-inline:end:pipeline:Q-id3d12device-creategraphicspipelinestate:6 --></ins>

#### Return values

This method returns **E\_OUTOFMEMORY** if there is insufficient memory to create the pipeline state object. See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes) for other possible return values.

<a id="id3d12device-createcomputepipelinestate"></a>

### ID3D12Device::CreateComputePipelineState

#### Declaration

```cpp
HRESULT CreateComputePipelineState(
    const D3D12_COMPUTE_PIPELINE_STATE_DESC* pDesc,
    REFIID riid,
    void** ppPipelineState
    );
```

#### Behavior

Creates a compute pipeline state object.

#### Parameters

`pDesc`

[in] A pointer to a [`D3D12_COMPUTE_PIPELINE_STATE_DESC`](#d3d12-compute-pipeline-state-desc) structure that describes compute pipeline state.

`riid`

The globally unique identifier (**GUID**) for the pipeline state interface ([ID3D12PipelineState](#ordinary-pipeline-state)). The **REFIID**, or **GUID**, of the interface to the pipeline state can be obtained by using the \_\_uuidof() macro. For example, \_\_uuidof(ID3D12PipelineState) will get the **GUID** of the interface to a pipeline state.

`ppPipelineState`

[out] <ins><!-- d3d12-review-inline:begin:pipeline:Q-id3d12device-createcomputepipelinestate:6 -->A pointer to a memory block that receives a pointer to the [ID3D12PipelineState](#ordinary-pipeline-state) interface for the pipeline state object. The pipeline state object is an immutable state object.<!-- d3d12-review-inline:end:pipeline:Q-id3d12device-createcomputepipelinestate:6 --></ins>

#### Return values

This method returns **E\_OUTOFMEMORY** if there is insufficient memory to create the pipeline state object. See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes) for other possible return values.

<a id="id3d12device2-createpipelinestate"></a>

### ID3D12Device2::CreatePipelineState

#### Declaration

```cpp
HRESULT CreatePipelineState(
    const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc,
    REFIID riid,
    void** ppPipelineState
    );
```

#### Behavior

Creates a pipeline state object from a pipeline state stream description.

#### Parameters

`pDesc`

The address of a [`D3D12_PIPELINE_STATE_STREAM_DESC`](#d3d12-pipeline-state-stream-desc) structure that describes the pipeline state.

`riid`

The globally unique identifier (**GUID**) for the pipeline state interface ([ID3D12PipelineState](#ordinary-pipeline-state)).

The **REFIID**, or **GUID**, of the interface to the pipeline state can be obtained by using the \_\_uuidof() macro. For example, \_\_uuidof(ID3D12PipelineState) will get the **GUID** of the interface to a pipeline state.

`ppPipelineState`

[out] A pointer to a memory block that receives a pointer to the [ID3D12PipelineState](#ordinary-pipeline-state) interface for the pipeline state object.

The pipeline state object is an immutable state object.

#### Return values

This method returns **E\_OUTOFMEMORY** if there is insufficient memory to create the pipeline state object. See [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes) for other possible return values.

<a id="pipeline-root-signature-retrieval"></a>
<a id="retrieving-a-pipeline-states-root-signature"></a>

<a id="api-id3d12pipelinestate1-getrootsignature"></a>

### ID3D12PipelineState1::GetRootSignature

#### Declaration

```cpp
HRESULT GetRootSignature(
    REFIID riid,
    void** ppvRootSignature);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:pipeline:AB-id3d12pipelinestate1-getrootsignature-contract:0:authored:migration-248d35d435d50950-0 -->Retrieves the root signature associated with the PSO.<!-- d3d12-review-inline:end:pipeline:AB-id3d12pipelinestate1-getrootsignature-contract:0:authored:migration-248d35d435d50950-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline:AB-id3d12pipelinestate1-getrootsignature-contract:2:authored:migration-60eea2d96a579b31-0 -->`riid`

Selects an interface.

`ppvRootSignature`

Receives the caller-owned COM reference.<!-- d3d12-review-inline:end:pipeline:AB-id3d12pipelinestate1-getrootsignature-contract:2:authored:migration-60eea2d96a579b31-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:pipeline:AB-id3d12pipelinestate1-getrootsignature-contract:4:authored:migration-cb2dfe320be5bedd-0 -->Returns the interface query HRESULT; null output is invalid. A valid PSO has a root signature. If the root signature is unexpectedly absent, the method fails instead of succeeding with a null output.<!-- d3d12-review-inline:end:pipeline:AB-id3d12pipelinestate1-getrootsignature-contract:4:authored:migration-cb2dfe320be5bedd-0 --></ins>

<a id="id3d12pipelinestate-getcachedblob"></a>

### Legacy cached blob retrieval

<ins><!-- d3d12-review-inline:begin:pipeline:D117-cached-blob-forward:0:authored:migration-e286918a3abad616-0 -->See [ID3D12PipelineState::GetCachedBlob](shader-delivery-and-caching.md#id3d12pipelinestate-getcachedblob) for retrieving a PSO's cached data.<!-- d3d12-review-inline:end:pipeline:D117-cached-blob-forward:0:authored:migration-e286918a3abad616-0 --></ins>

<a id="id3d12graphicscommandlist-setpipelinestate"></a>

### ID3D12GraphicsCommandList::SetPipelineState

#### Declaration

```cpp
void SetPipelineState(
    ID3D12PipelineState* pPipelineState
    );
```

#### Behavior

Sets all shaders and <ins><!-- d3d12-review-inline:begin:pipeline:GRI05:0:modified:grammar -->most<!-- d3d12-review-inline:end:pipeline:GRI05:0:modified:grammar --></ins> of the fixed-function state of the graphics processing unit (GPU) pipeline.

<ins><!-- d3d12-review-inline:begin:pipeline:N-id3d12graphicscommandlist-setpipelinestate:0:authored:migration-5d2ccee35d959ec4-0 -->Selects an ordinary graphics or compute PSO. See [Pipeline selection](command-list-state.md#pipeline-selection) for initial/reset and bundle effects, [binding compatibility](binding.md#pipeline-compatibility) for root signature independence, and [dynamic application state](command-list-state.md#dynamic-application-state) for the depth bias and strip-cut values established by PSO selection.<!-- d3d12-review-inline:end:pipeline:N-id3d12graphicscommandlist-setpipelinestate:0:authored:migration-5d2ccee35d959ec4-0 --></ins>

#### Parameters

`pPipelineState`

[in] Pointer to the [ID3D12PipelineState](#ordinary-pipeline-state) containing the pipeline state data.

#### Return values

None

#### Recording preconditions and lifetime

<ins><!-- d3d12-review-inline:begin:pipeline:N-setter-preconditions:0:authored:migration-8185053fd8a199a2-0 -->`pPipelineState` must be a non-null compatible PSO for the device and command list node. This method has no null-unbind operation. It is valid on DIRECT, COMPUTE and BUNDLE recordings, not COPY. On COMPUTE recordings, selection is not restricted to compute PSOs. Work recorded afterward requires a compatible selected program and a recording type that supports that work. See [recording/execution lifetime rules](execution.md#lifetime) for the lifetime of the recorded PSO reference.<!-- d3d12-review-inline:end:pipeline:N-setter-preconditions:0:authored:migration-8185053fd8a199a2-0 --></ins>

<a id="compatibility"></a>

## Compatibility and validation

The runtime validates:

- Whether the linkage between the shader stages is correct.
- <ins><!-- d3d12-review-inline:begin:pipeline:P-validation:1:modified:section-20261117-1 -->If the **HS** and **DS** members are specified, the **PrimitiveTopologyType** member for topology type must be set to [`D3D12_PRIMITIVE_TOPOLOGY_TYPE_PATCH`](#d3d12-primitive-topology-type).<!-- d3d12-review-inline:end:pipeline:P-validation:1:modified:section-20261117-1 --></ins>
- Whether sample frequency execution isn't allowed with the center multi-sample anti-aliasing (MSAA) pattern.
- Whether anti-aliasing lines aren't allowed with the center MSAA pattern.
- <ins><!-- d3d12-review-inline:begin:pipeline:P-validation:1:modified:section-20261117-2 -->If the **ForcedSampleCount** member of [`D3D12_RASTERIZER_DESC`](#d3d12-rasterizer-desc) that **RasterizerState** specifies isn't zero:<!-- d3d12-review-inline:end:pipeline:P-validation:1:modified:section-20261117-2 --></ins>
    - Depth/stencil must be disabled.
    - Pixel shader can't output depth.
    - Pixel shader can't run at sample frequency.
    - For ForcedSampleCount greater than one, render target sample count must be 1.
- Whether blend state is compatible with render target formats.
- Whether pixel shader output type is compatible with render target format.
- Whether the sample count and quality are supported for the render target/depth stencil formats.

<ins><!-- d3d12-review-inline:begin:pipeline:N-linkage:0:authored:fragment-prefix -->Traditional graphics creation requires a vertex shader. Compute creation requires a compute shader. Hull and domain shaders occur together and use patch topology. The hull shader's output control point count and tessellator domain must match the domain shader's declarations. Both their control point and patch constant signatures must match. A geometry shader's input primitive must agree with the preceding topology or tessellator output. Other stage linkages check consumed inputs and their compatible semantics/types/components, not identical complete signatures. See <!-- d3d12-review-inline:end:pipeline:N-linkage:0:authored:fragment-prefix --></ins><ins><!-- d3d12-review-inline:begin:pipeline:XC02:0:modified:reference -->[Vertex processing](vertex-processing.md#vertex-processing) for stage execution. See the tessellation [hull shader](tessellation.md#hull-shader), [factor output](tessellation.md#tessellation-factor-output) and [domain shader](tessellation.md#domain-shader) sections<!-- d3d12-review-inline:end:pipeline:XC02:0:modified:reference --></ins><ins><!-- d3d12-review-inline:begin:pipeline:N-linkage:0:authored:fragment-suffix --> for tessellation factors and patch identity.<!-- d3d12-review-inline:end:pipeline:N-linkage:0:authored:fragment-suffix --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-bytecode-family:0:authored:migration-1d0f3399873785cf-0 -->Active shader stages within one graphics PSO must not mix DXBC and DXIL bytecode. If they do, creation returns `E_INVALIDARG`. The stages need not use the same shader model number.<!-- d3d12-review-inline:end:pipeline:N-bytecode-family:0:authored:migration-1d0f3399873785cf-0 --></ins>

<a id="no-output-samples"></a>

### Sample configuration without output attachments

<ins><!-- d3d12-review-inline:begin:pipeline:N-no-output-mask:0:authored:migration-d01cac3d23f5383a-0 -->When `NumRenderTargets == 0` and `DSVFormat == DXGI_FORMAT_UNKNOWN`, the valid multisample counts are reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS19.SupportedSampleCountsWithNoOutputs`, not a format-specific quality query. Bit n represents sample count `2^n`. A value of 1 reports single-sample-only support. Counts greater than one require their reported bit. See [no-output samples](rasterization.md#no-output-samples) for the sample-frequency path and mandatory capability floor.<!-- d3d12-review-inline:end:pipeline:N-no-output-mask:0:authored:migration-d01cac3d23f5383a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:C-no-output-samples:0:modified:source-f7be39c5867e94fa-0-0 -->D3D12 allows<!-- d3d12-review-inline:end:pipeline:C-no-output-samples:0:modified:source-f7be39c5867e94fa-0-0 --></ins> `DXGI_SAMPLE_DESC::Count` to be > 1 when no render targets or depth stencil are bound. <ins><!-- d3d12-review-inline:begin:pipeline:C-no-output-samples:0:authored:source-f7be39c5867e94fa-0-1 -->In this case, rasterization behaves as with<!-- d3d12-review-inline:end:pipeline:C-no-output-samples:0:authored:source-f7be39c5867e94fa-0-1 --></ins> setting `ForcedSampleCount` > 1, except that sample-frequency pixel shader execution is allowed and well-defined. `DXGI_SAMPLE_DESC::Quality` must be 0 or `D3D12_STANDARD_MULTISAMPLE_PATTERN`. When programmable sample positions are set on the command list, those sample positions are used by this type of rendering as well.

<ins><!-- d3d12-review-inline:begin:pipeline:C-no-output-samples:1:modified:delta-framing-intro -->The following interactions with `ForcedSampleCount` apply:<!-- d3d12-review-inline:end:pipeline:C-no-output-samples:1:modified:delta-framing-intro --></ins>
* If `DXGI_SAMPLE_DESC::Count` > 1, `ForcedSampleCount` must be 0 or 1. 0 indicates multisample rasterization, while 1 indicates single-sample rasterization. If there are render targets or depth stencil bound, the results of rasterization and pixel shading are broadcast to all samples for the pixel.
* If `DXGI_SAMPLE_DESC::Count` == 1, `ForcedSampleCount` may be larger, but <ins><!-- d3d12-review-inline:begin:pipeline:C-no-output-samples:1:modified:source-21cdc1b21cd916d4-0-0 -->the target-independent rasterization restrictions apply<!-- d3d12-review-inline:end:pipeline:C-no-output-samples:1:modified:source-21cdc1b21cd916d4-0-0 --></ins>.

<a id="execution-compatibility"></a>

### Execution compatibility

<ins><!-- d3d12-review-inline:begin:pipeline:N-compatibility:0:authored:migration-79b46b747dfcee09-0 -->The selected program's root signature must satisfy [shader/root signature compatibility](binding.md#pipeline-compatibility), and the selected PSO and command list root signature must match when work is executed. Attachment descriptions require [format/sample support](formats.md#support) and compatible active views.<!-- d3d12-review-inline:end:pipeline:N-compatibility:0:authored:migration-79b46b747dfcee09-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-indirect-canonical-owner:0:authored:migration-7896600335a14011-0 -->See [Indirect work types](indirect-execution.md#work-types) for graphics or compute root argument bind point selection and workload pipeline requirements, and [Command signature compatibility](indirect-execution.md#execute-debug) for root signature matching requirements.<!-- d3d12-review-inline:end:pipeline:N-indirect-canonical-owner:0:authored:migration-7896600335a14011-0 --></ins>

<a id="cached-data"></a>

## Cached pipeline data

<ins><!-- d3d12-review-inline:begin:pipeline:P-cache-compat:0 -->`D3D12_CACHED_PIPELINE_STATE` is filled with the data retrieved from [ID3D12PipelineState::GetCachedBlob](shader-delivery-and-caching.md#id3d12pipelinestate-getcachedblob). This cached PSO contains data specific to the hardware, driver, and machine that it was retrieved from. The complete creation description is required alongside the cached data. The rest of the data in the PSO needs to still be valid, and needs to match the cached PSO, otherwise E\_INVALIDARG might be returned.<!-- d3d12-review-inline:end:pipeline:P-cache-compat:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:P-cache-compat:1 -->Driver/runtime version incompatibility can be reported as `D3D12_ERROR_DRIVER_VERSION_MISMATCH`; a different adapter can be reported as `D3D12_ERROR_ADAPTER_NOT_FOUND`.<!-- d3d12-review-inline:end:pipeline:P-cache-compat:1 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-cache-owner:0:authored:migration-71c2d4e164947d97-0 -->`CachedPSO.pCachedBlob == nullptr` with `CachedBlobSizeInBytes == 0` supplies no cache input.<!-- d3d12-review-inline:end:pipeline:N-cache-owner:0:authored:migration-71c2d4e164947d97-0 --></ins>

<a id="driver"></a>

## Driver responsibilities

<ins><!-- d3d12-review-inline:begin:pipeline:N-driver:0:authored:migration-7483c85e98d23fd4-0 -->The runtime translates API pipeline descriptions into driver component objects and the aggregate below. It may share immutable components between PSOs.<!-- d3d12-review-inline:end:pipeline:N-driver:0:authored:migration-7483c85e98d23fd4-0 --></ins>

```cpp
typedef enum D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE
{
    D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE_UNDEFINED = 0,
    D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE_POINT = 1,
    D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE_LINE = 2,
    D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE = 3,
    D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE_PATCH = 4,
} D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE;
```

```cpp
typedef struct D3D12DDI_LIBRARY_REFERENCE_0010
{
    D3D12DDI_HPIPELINELIBRARY hLibrary;
    UINT PipelineIndex;
} D3D12DDI_LIBRARY_REFERENCE_0010;
```

```cpp
typedef struct D3D12DDI_VIEW_INSTANCE_LOCATION
{
    UINT ViewportArrayIndex;
    UINT RenderTargetArrayIndex;
} D3D12DDI_VIEW_INSTANCE_LOCATION;
```

```cpp
typedef enum D3D12DDI_VIEW_INSTANCING_FLAGS
{
    D3D12DDI_VIEW_INSTANCING_FLAG_NONE = 0x0,
    D3D12DDI_VIEW_INSTANCING_FLAG_ENABLE_VIEW_INSTANCE_MASKING = 0x1,
} D3D12DDI_VIEW_INSTANCING_FLAGS;
```

```cpp
typedef struct D3D12DDI_VIEW_INSTANCING_DESC
{
    UINT ViewInstanceCount;
    _Field_size_full_(ViewInstanceCount) const D3D12DDI_VIEW_INSTANCE_LOCATION* pViewInstanceLocations;
    D3D12DDI_VIEW_INSTANCING_FLAGS Flags;
} D3D12DDI_VIEW_INSTANCING_DESC;
```

```cpp
typedef enum D3D12DDI_PIPELINE_STATE_FLAGS
{
    D3D12DDI_PIPELINE_STATE_FLAG_NONE = 0x0,
    D3D12DDI_PIPELINE_STATE_FLAG_DYNAMIC_DEPTH_BIAS = 0x4,
    D3D12DDI_PIPELINE_STATE_FLAG_DYNAMIC_INDEX_BUFFER_STRIP_CUT = 0x8,
} D3D12DDI_PIPELINE_STATE_FLAGS;
```

```cpp
typedef struct D3D12DDIARG_CREATE_PIPELINE_STATE_0119
{
    D3D12DDI_HSHADER hComputeShader;
    D3D12DDI_HSHADER hVertexShader;
    D3D12DDI_HSHADER hPixelShader;
    D3D12DDI_HSHADER hDomainShader;
    D3D12DDI_HSHADER hHullShader;
    D3D12DDI_HSHADER hGeometryShader;
    D3D12DDI_HROOTSIGNATURE hRootSignature;
    D3D12DDI_HBLENDSTATE hBlendState;
    UINT SampleMask;
    D3D12DDI_HRASTERIZERSTATE hRasterizerState;
    D3D12DDI_HDEPTHSTENCILSTATE hDepthStencilState;
    D3D12DDI_HELEMENTLAYOUT hElementLayout;
    D3D12DDI_INDEX_BUFFER_STRIP_CUT_VALUE IBStripCutValue;
    D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE PrimitiveTopologyType;
    UINT NumRenderTargets;
    DXGI_FORMAT RTVFormats[8];
    DXGI_FORMAT DSVFormat;
    DXGI_SAMPLE_DESC SampleDesc;
    UINT NodeMask;
    D3D12DDI_LIBRARY_REFERENCE_0010 LibraryReference;
    D3D12DDI_VIEW_INSTANCING_DESC ViewInstancingDesc;
    D3D12DDI_HSHADER hMeshShader;
    D3D12DDI_HSHADER hAmplificationShader;
    D3D12DDI_PIPELINE_STATE_FLAGS Flags;
    CONST UINT* pComputeShaderCode;
    CONST UINT* pVertexShaderCode;
    CONST UINT* pPixelShaderCode;
    CONST UINT* pDomainShaderCode;
    CONST UINT* pHullShaderCode;
    CONST UINT* pGeometryShaderCode;
    CONST UINT* pMeshShaderCode;
    CONST UINT* pAmplificationShaderCode;
} D3D12DDIARG_CREATE_PIPELINE_STATE_0119;
```

For drivers, <ins><!-- d3d12-review-inline:begin:pipeline:D-flags:0:modified:source-5628fe04d3b74c29-0-0 -->the dynamic depth bias and strip-cut creation<!-- d3d12-review-inline:end:pipeline:D-flags:0:modified:source-5628fe04d3b74c29-0-0 --></ins> flags are only _hints_ about whether or not state is allowed to be changed; it does not alter the behavior of calls to `pfnSetPipelineState`. When setting the pipeline state, the depth bias state and IB strip cut must still be set according to their descriptions in the pipeline state object, regardless of the presence of their corresponding dynamic flags.

Support for dynamic depth bias and index buffer strip cut is implied by, and must be supported on, drivers that report their DDI version to be 0099 or greater.

<a id="driver-pso-selection"></a>

### Current ordinary PSO selection

<ins><!-- d3d12-review-inline:begin:pipeline:PS-pso-roles:0:authored:migration-1eb45a6c281f4a04-0 -->The `_0114` form of [SetPipelineState](#id3d12graphicscommandlist-setpipelinestate) participates in [runtime bypass](execution.md#work-command-handles).<!-- d3d12-review-inline:end:pipeline:PS-pso-roles:0:authored:migration-1eb45a6c281f4a04-0 --></ins>

<!-- d3d12-review-alert:begin:pipeline:PS-pso-roles:1:authored:migration-358b1dd58b2d220c-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Current table member | Signature | Object argument |
> |---|---|---|
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0108::pfnSetPipelineState` | `PFND3D12DDI_SET_PIPELINE_STATE` | `D3D12DDI_HPIPELINESTATE` |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114::pfnSetPipelineState` | `PFND3D12DDI_SET_PIPELINE_STATE_0114` | `D3D12DDI_API_HPIPELINESTATE` |

<!-- d3d12-review-alert:end:pipeline:PS-pso-roles:1:authored:migration-358b1dd58b2d220c-0 -->

```cpp
D3D10DDI_H( D3D12DDI_API_HPIPELINESTATE )

inline D3D12DDI_HPIPELINESTATE GetDriverPipelineStateHandle(D3D12DDI_API_HPIPELINESTATE ApiHandle)
{
    D3D12DDI_RUNTIME_BYPASS_HEADER* pBypassHeader = (D3D12DDI_RUNTIME_BYPASS_HEADER*)ApiHandle.pDrvPrivate;
    D3D12DDI_HPIPELINESTATE hPipelineState;

    hPipelineState.pDrvPrivate = pBypassHeader->pDriverObject;
    return hPipelineState;
}
```

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_SET_PIPELINE_STATE )(
    D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HPIPELINESTATE hPipelineState );

typedef VOID ( APIENTRY* PFND3D12DDI_SET_PIPELINE_STATE_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, D3D12DDI_API_HPIPELINESTATE hApiPipelineState );
```

<ins><!-- d3d12-review-inline:begin:pipeline:PS-pso-object-values:0:authored:migration-e0adb61da9bd5879-0 -->`GetDriverPipelineStateHandle` obtains the driver PSO from the API handle's runtime bypass header.<!-- d3d12-review-inline:end:pipeline:PS-pso-object-values:0:authored:migration-e0adb61da9bd5879-0 --></ins> <ins><!-- d3d12-review-inline:begin:pipeline:PS-pso-object-values:1:authored:migration-ab4c0e4e0a6f4837-0 -->The helper requires a non-null `ApiHandle`.<!-- d3d12-review-inline:end:pipeline:PS-pso-object-values:1:authored:migration-ab4c0e4e0a6f4837-0 --></ins>

#### PFND3D12DDI_SET_PIPELINE_STATE

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_SET_PIPELINE_STATE:0:authored:reference-completion -->`hCommandList`

Driver command list for the operation.

`hPipelineState`

Driver pipeline state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_SET_PIPELINE_STATE:0:authored:reference-completion --></ins>



#### PFND3D12DDI_SET_PIPELINE_STATE_0114

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_SET_PIPELINE_STATE_0114:0:authored:reference-completion -->`hApiCommandList`

Runtime API command list handle.

`hApiPipelineState`

Runtime API pipeline state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_SET_PIPELINE_STATE_0114:0:authored:reference-completion --></ins>



<a id="driver-object-lifetime"></a>

### Driver object storage and lifetime

<ins><!-- d3d12-review-inline:begin:pipeline:PC-storage:1:authored:migration-4555a284c558d9de-0 -->The runtime allocates at least the private byte size returned by the corresponding size query. The driver constructs its object in that region and destroys it before the runtime reclaims the storage. The driver must not free runtime-owned private storage.<!-- d3d12-review-inline:end:pipeline:PC-storage:1:authored:migration-4555a284c558d9de-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-inputs:0:authored:migration-9691aa954dcc9f64-0 -->Creation descriptions and arrays are borrowed for the call unless a specific contract supplies a longer lifetime. The driver copies any data it needs afterward.<!-- d3d12-review-inline:end:pipeline:PC-inputs:0:authored:migration-9691aa954dcc9f64-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-inputs:1:authored:migration-d6e87ae6a49a0209-0 -->A driver PSO retains its shader, state and root signature dependencies until destruction. Components may be shared between PSOs and are destroyed separately. Runtime-held dependencies keep root signature objects alive through dependent shader destruction, but do not extend root signature creation input storage lifetime.<!-- d3d12-review-inline:end:pipeline:PC-inputs:1:authored:migration-d6e87ae6a49a0209-0 --></ins>

<a id="driver-creation-errors"></a>

### Creation results and device error reporting

<ins><!-- d3d12-review-inline:begin:pipeline:PC-errors:0:authored:migration-56dd7d65f49029cf-0 -->Void component creators report failures through `PFND3D12DDI_SETERROR_CB`. Ordinary PSO creation reports its result through `HRESULT`.<!-- d3d12-review-inline:end:pipeline:PC-errors:0:authored:migration-56dd7d65f49029cf-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-errors:1:authored:migration-cdff26d2d6aeab3c-0 -->For the selected component creation calls, `PFND3D12DDI_SETERROR_CB`
reports failure within the active calling thread's creation context.
`E_OUTOFMEMORY` is the recoverable allocation failure on this path. The
runtime consumes that result before returning from creation. An
out-of-context report is not a delayed recoverable result for an earlier
call. The runtime handles the `HRESULT` returned by ordinary PSO creation under
the same policy. `S_OK` is the successful driver creation result.
The runtime also normalizes legacy `D3DERR_OUTOFVIDEOMEMORY` to `E_OUTOFMEMORY`.
`D3DDDIERR_DEVICEREMOVED` maps to `DXGI_ERROR_DEVICE_REMOVED`;
`D3DDDIERR_APPLICATIONERROR` maps to `DXGI_ERROR_INVALID_CALL`. Both are
device failure paths. Unexpected failures become
`DXGI_ERROR_DRIVER_INTERNAL_ERROR` and invalidate the device. Existing
removal can supersede an otherwise returned creation result.<!-- d3d12-review-inline:end:pipeline:PC-errors:1:authored:migration-cdff26d2d6aeab3c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-errors:2:authored:migration-c77aaac64650d6ba-0 -->Sizing and destruction have no recoverable allocation error channel. These device creation rules are distinct from [recording errors](execution.md#lifecycle-driver-errors) and [native queue failures](execution.md#native-queue-errors).<!-- d3d12-review-inline:end:pipeline:PC-errors:2:authored:migration-c77aaac64650d6ba-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-errors:3:authored:migration-e8cbcb63bc5fc570-0 -->The driver unwinds failed partial initialization. The runtime does not call the matching destroy DDI for an object that was not successfully created.<!-- d3d12-review-inline:end:pipeline:PC-errors:3:authored:migration-e8cbcb63bc5fc570-0 --></ins>

<a id="driver-object-slots"></a>

### Current core device slot associations

<!-- d3d12-review-alert:begin:pipeline:PC-slots:0:authored:migration-b8eef73b7576f63f-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Current slot | Published signature and contract |
> |---|---|
> | `pfnCalcPrivateBlendStateSize` | [`PFND3D12DDI_CALCPRIVATEBLENDSTATESIZE_0010`](#ddi-pfnd3d12ddi-calcprivateblendstatesize-0010) |
> | `pfnCalcPrivateDepthStencilStateSize` | [`PFND3D12DDI_CALCPRIVATEDEPTHSTENCILSTATESIZE_0095`](#ddi-pfnd3d12ddi-calcprivatedepthstencilstatesize-0095) |
> | `pfnCalcPrivateElementLayoutSize` | [`PFND3D12DDI_CALCPRIVATEELEMENTLAYOUTSIZE_0010`](#ddi-pfnd3d12ddi-calcprivateelementlayoutsize-0010) |
> | `pfnCalcPrivateGeometryShaderWithStreamOutput` | [`PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026`](#ddi-pfnd3d12ddi-calc-private-geometry-shader-with-stream-output-0026) |
> | `pfnCalcPrivateMeshShaderSize` | [`PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026`](#ddi-pfnd3d12ddi-calc-private-shader-size-0026) |
> | `pfnCalcPrivatePipelineStateSize` | [`PFND3D12DDI_CALC_PRIVATE_PIPELINE_STATE_SIZE_0119`](#ddi-pfnd3d12ddi-calc-private-pipeline-state-size-0119) |
> | `pfnCalcPrivateRasterizerStateSize` | [`PFND3D12DDI_CALCPRIVATERASTERIZERSTATESIZE_0102`](#ddi-pfnd3d12ddi-calcprivaterasterizerstatesize-0102) |
> | `pfnCalcPrivateShaderSize` | [`PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026`](#ddi-pfnd3d12ddi-calc-private-shader-size-0026) |
> | `pfnCalcPrivateTessellationShaderSize` | [`PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026`](#ddi-pfnd3d12ddi-calc-private-shader-size-0026) |
> | `pfnCreateAmplificationShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
> | `pfnCreateBlendState` | [`PFND3D12DDI_CREATEBLENDSTATE_0010`](#ddi-pfnd3d12ddi-createblendstate-0010) |
> | `pfnCreateComputeShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
> | `pfnCreateDepthStencilState` | [`PFND3D12DDI_CREATEDEPTHSTENCILSTATE_0095`](#ddi-pfnd3d12ddi-createdepthstencilstate-0095) |
> | `pfnCreateDomainShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
> | `pfnCreateElementLayout` | [`PFND3D12DDI_CREATEELEMENTLAYOUT_0010`](#ddi-pfnd3d12ddi-createelementlayout-0010) |
> | `pfnCreateGeometryShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
> | `pfnCreateGeometryShaderWithStreamOutput` | [`PFND3D12DDI_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026`](#ddi-pfnd3d12ddi-create-geometry-shader-with-stream-output-0026) |
> | `pfnCreateHullShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
> | `pfnCreateMeshShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
> | `pfnCreatePipelineState` | [`PFND3D12DDI_CREATE_PIPELINE_STATE_0119`](#ddi-pfnd3d12ddi-create-pipeline-state-0119) |
> | `pfnCreatePixelShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
> | `pfnCreateRasterizerState` | [`PFND3D12DDI_CREATERASTERIZERSTATE_0102`](#ddi-pfnd3d12ddi-createrasterizerstate-0102) |
> | `pfnCreateVertexShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
> | `pfnDestroyBlendState` | [`PFND3D12DDI_DESTROYBLENDSTATE`](#ddi-pfnd3d12ddi-destroyblendstate) |
> | `pfnDestroyDepthStencilState` | [`PFND3D12DDI_DESTROYDEPTHSTENCILSTATE`](#ddi-pfnd3d12ddi-destroydepthstencilstate) |
> | `pfnDestroyElementLayout` | [`PFND3D12DDI_DESTROYELEMENTLAYOUT`](#ddi-pfnd3d12ddi-destroyelementlayout) |
> | `pfnDestroyPipelineState` | [`PFND3D12DDI_DESTROY_PIPELINE_STATE`](#ddi-pfnd3d12ddi-destroy-pipeline-state) |
> | `pfnDestroyRasterizerState` | [`PFND3D12DDI_DESTROYRASTERIZERSTATE`](#ddi-pfnd3d12ddi-destroyrasterizerstate) |
> | `pfnDestroyShader` | [`PFND3D12DDI_DESTROYSHADER`](#ddi-pfnd3d12ddi-destroyshader) |

<!-- d3d12-review-alert:end:pipeline:PC-slots:0:authored:migration-b8eef73b7576f63f-0 -->

<a id="driver-element-layout"></a>

### Element layout arguments

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-element:0:authored:migration-609de86769344105-0 -->The runtime resolves input semantics and linkage into register-oriented `D3D12DDIARG_INPUT_ELEMENT_DESC` entries. Unused shader inputs can result in no driver element layout object.<!-- d3d12-review-inline:end:pipeline:PC-arguments-element:0:authored:migration-609de86769344105-0 --></ins>

<a id="driver-type-d3d12ddi-input-classification"></a>

#### D3D12DDI_INPUT_CLASSIFICATION

```cpp
typedef enum D3D12DDI_INPUT_CLASSIFICATION
{
    D3D12DDI_INPUT_CLASSIFICIATION_PER_VERTEX_DATA = 0,
    D3D12DDI_INPUT_CLASSIFICIATION_PER_INSTANCE_DATA = 1
} D3D12DDI_INPUT_CLASSIFICATION;
```

<a id="driver-type-d3d12ddiarg-input-element-desc"></a>

#### D3D12DDIARG_INPUT_ELEMENT_DESC

```cpp
typedef struct D3D12DDIARG_INPUT_ELEMENT_DESC
{
    UINT InputSlot;
    UINT AlignedByteOffset;
    DXGI_FORMAT Format;
    D3D12DDI_INPUT_CLASSIFICATION InputSlotClass;
    UINT InstanceDataStepRate;
    UINT InputRegister;
} D3D12DDIARG_INPUT_ELEMENT_DESC;
```

<a id="driver-type-d3d12ddiarg-createelementlayout-0010"></a>

#### D3D12DDIARG_CREATEELEMENTLAYOUT_0010

```cpp
typedef struct D3D12DDIARG_CREATEELEMENTLAYOUT_0010
{
    CONST D3D12DDIARG_INPUT_ELEMENT_DESC* pVertexElements;
    UINT                                  NumElements;
    D3D12DDI_LIBRARY_REFERENCE_0010       LibraryReference;
} D3D12DDIARG_CREATEELEMENTLAYOUT_0010;
```

<a id="driver-blend-state"></a>

### Blend state arguments

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-blend:0:authored:migration-86b9f05dd928b71e-0 -->The runtime passes [blend state](#blend-state) to the driver in `D3D12DDI_BLEND_DESC_0010`.<!-- d3d12-review-inline:end:pipeline:PC-arguments-blend:0:authored:migration-86b9f05dd928b71e-0 --></ins>

<a id="driver-type-d3d12ddi-blend-op"></a>

#### D3D12DDI_BLEND_OP

```cpp
typedef enum D3D12DDI_BLEND_OP
{
    D3D12DDI_BLEND_OP_ADD = 1,
    D3D12DDI_BLEND_OP_SUBTRACT = 2,
    D3D12DDI_BLEND_OP_REV_SUBTRACT = 3,
    D3D12DDI_BLEND_OP_MIN = 4, // min semantics are like min shader instruction
    D3D12DDI_BLEND_OP_MAX = 5, // max semantics are like max shader instruction
} D3D12DDI_BLEND_OP;
```

<a id="driver-type-d3d12ddi-blend"></a>

#### D3D12DDI_BLEND

```cpp
typedef enum D3D12DDI_BLEND
{
    D3D12DDI_BLEND_ZERO = 1,
    D3D12DDI_BLEND_ONE = 2,
    D3D12DDI_BLEND_SRC_COLOR = 3, // PS output oN.rgb (N is current RT being blended)
    D3D12DDI_BLEND_INV_SRC_COLOR = 4, // 1.0f - PS output oN.rgb
    D3D12DDI_BLEND_SRC_ALPHA = 5, // PS output oN.a
    D3D12DDI_BLEND_INV_SRC_ALPHA = 6, // 1.0f - PS output oN.a
    D3D12DDI_BLEND_DEST_ALPHA = 7, // RT(N).a (N is current RT being blended)
    D3D12DDI_BLEND_INV_DEST_ALPHA = 8, // 1.0f - RT(N).a
    D3D12DDI_BLEND_DEST_COLOR = 9, // RT(N).rgb
    D3D12DDI_BLEND_INV_DEST_COLOR = 10,// 1.0f - RT(N).rgb
    D3D12DDI_BLEND_SRC_ALPHASAT = 11,// (f,f,f,1), f = min(1 - RT(N).a, oN.a)
    // 12 reserved (was BOTHSRCALPHA)
    // 13 reserved (was BOTH_INV_SRC_ALPHA)
    D3D12DDI_BLEND_BLEND_FACTOR = 14,
    D3D12DDI_BLEND_INVBLEND_FACTOR = 15,
    D3D12DDI_BLEND_SRC1_COLOR = 16, // PS output o1.rgb
    D3D12DDI_BLEND_INV_SRC1_COLOR = 17, // 1.0f - PS output o1.rgb
    D3D12DDI_BLEND_SRC1_ALPHA = 18, // PS output o1.a
    D3D12DDI_BLEND_INV_SRC1_ALPHA = 19, // 1.0f - PS output o1.a
    D3D12DDI_BLEND_ALPHA_FACTOR = 20,
    D3D12DDI_BLEND_INV_ALPHA_FACTOR = 21
} D3D12DDI_BLEND;
```

<a id="driver-type-d3d12ddi-logic-op"></a>

#### D3D12DDI_LOGIC_OP

```cpp
typedef enum D3D12DDI_LOGIC_OP
{
                                   // Operation:
                                   // (s == PS output, d = RTV contents)
    D3D12DDI_LOGIC_OP_CLEAR = 0,      // 0
    D3D12DDI_LOGIC_OP_SET,            // 1
    D3D12DDI_LOGIC_OP_COPY,           // s
    D3D12DDI_LOGIC_OP_COPY_INVERTED,  // ~s
    D3D12DDI_LOGIC_OP_NOOP,           // d
    D3D12DDI_LOGIC_OP_INVERT,         // ~d
    D3D12DDI_LOGIC_OP_AND,            // s & d
    D3D12DDI_LOGIC_OP_NAND,           // ~(s & d)
    D3D12DDI_LOGIC_OP_OR,             // s | d
    D3D12DDI_LOGIC_OP_NOR,            // ~(s | d)
    D3D12DDI_LOGIC_OP_XOR,            // s ^ d
    D3D12DDI_LOGIC_OP_EQUIV,          // ~(s ^ d)
    D3D12DDI_LOGIC_OP_AND_REVERSE,    // s & ~d
    D3D12DDI_LOGIC_OP_AND_INVERTED,   // ~s & d
    D3D12DDI_LOGIC_OP_OR_REVERSE,     // s | ~d
    D3D12DDI_LOGIC_OP_OR_INVERTED,    // ~s | d
} D3D12DDI_LOGIC_OP;
```

<a id="driver-type-d3d12ddi-color-write-enable"></a>

#### D3D12DDI_COLOR_WRITE_ENABLE

```cpp
typedef enum D3D12DDI_COLOR_WRITE_ENABLE
{
    D3D12DDI_COLOR_WRITE_ENABLE_RED = 1,
    D3D12DDI_COLOR_WRITE_ENABLE_GREEN = 2,
    D3D12DDI_COLOR_WRITE_ENABLE_BLUE = 4,
    D3D12DDI_COLOR_WRITE_ENABLE_ALPHA = 8,
    D3D12DDI_COLOR_WRITE_ENABLE_ALL = (D3D12DDI_COLOR_WRITE_ENABLE_RED|D3D12DDI_COLOR_WRITE_ENABLE_GREEN|
        D3D12DDI_COLOR_WRITE_ENABLE_BLUE|D3D12DDI_COLOR_WRITE_ENABLE_ALPHA),
} D3D12DDI_COLOR_WRITE_ENABLE;
```

<a id="driver-type-d3d12ddi-render-target-blend-desc"></a>

#### D3D12DDI_RENDER_TARGET_BLEND_DESC

```cpp
typedef struct D3D12DDI_RENDER_TARGET_BLEND_DESC
{
    BOOL BlendEnable;
    BOOL LogicOpEnable; // LogicOpEnable and BlendEnable can't both be true
    D3D12DDI_BLEND SrcBlend;
    D3D12DDI_BLEND DestBlend;
    D3D12DDI_BLEND_OP BlendOp;
    D3D12DDI_BLEND SrcBlendAlpha;
    D3D12DDI_BLEND DestBlendAlpha;
    D3D12DDI_BLEND_OP BlendOpAlpha;
    D3D12DDI_LOGIC_OP LogicOp;
    UINT8 RenderTargetWriteMask; // D3D12DDI_COLOR_WRITE_ENABLE
} D3D12DDI_RENDER_TARGET_BLEND_DESC;
```

<a id="driver-type-d3d12ddi-blend-desc-0010"></a>

#### D3D12DDI_BLEND_DESC_0010

```cpp
typedef struct D3D12DDI_BLEND_DESC_0010
{
    BOOL AlphaToCoverageEnable; // relevant to multisample antialiasing only
    BOOL IndependentBlendEnable; // if FALSE, then first entry in RenderTarget array is replicated to other entries
    D3D12DDI_RENDER_TARGET_BLEND_DESC RenderTarget[D3D12DDI_SIMULTANEOUS_RENDER_TARGET_COUNT];
    D3D12DDI_LIBRARY_REFERENCE_0010  LibraryReference;
} D3D12DDI_BLEND_DESC_0010;
```

<a id="driver-depth-stencil"></a>

### Depth/stencil arguments

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-depth:0:authored:migration-100b63bdbd07e1b9-0 -->The runtime passes [depth/stencil state](#depth-stencil) to the driver in `D3D12DDI_DEPTH_STENCIL_DESC_0095`. `FrontEnable` and `BackEnable` are driver-only controls. The runtime may normalize a disabled or always-pass/keep stencil face to a disabled face with neutral operations and zero masks.<!-- d3d12-review-inline:end:pipeline:PC-arguments-depth:0:authored:migration-100b63bdbd07e1b9-0 --></ins>

<a id="driver-type-d3d12ddi-depth-write-mask"></a>

#### D3D12DDI_DEPTH_WRITE_MASK

```cpp
typedef enum D3D12DDI_DEPTH_WRITE_MASK
{
    D3D12DDI_DEPTH_WRITE_MASK_ZERO = 0,
    D3D12DDI_DEPTH_WRITE_MASK_ALL = 1
} D3D12DDI_DEPTH_WRITE_MASK;
```

<a id="driver-type-d3d12ddi-comparison-func"></a>

#### D3D12DDI_COMPARISON_FUNC

```cpp
typedef enum D3D12DDI_COMPARISON_FUNC
{
    D3D12DDI_COMPARISON_FUNC_NEVER = 1,
    D3D12DDI_COMPARISON_FUNC_LESS = 2,
    D3D12DDI_COMPARISON_FUNC_EQUAL = 3,
    D3D12DDI_COMPARISON_FUNC_LESS_EQUAL = 4,
    D3D12DDI_COMPARISON_FUNC_GREATER = 5,
    D3D12DDI_COMPARISON_FUNC_NOT_EQUAL = 6,
    D3D12DDI_COMPARISON_FUNC_GREATER_EQUAL = 7,
    D3D12DDI_COMPARISON_FUNC_ALWAYS = 8
} D3D12DDI_COMPARISON_FUNC;
```

<a id="driver-type-d3d12ddi-stencil-op"></a>

#### D3D12DDI_STENCIL_OP

```cpp
typedef enum D3D12DDI_STENCIL_OP
{
    D3D12DDI_STENCIL_OP_KEEP = 1,
    D3D12DDI_STENCIL_OP_ZERO = 2,
    D3D12DDI_STENCIL_OP_REPLACE = 3,
    D3D12DDI_STENCIL_OP_INCR_SAT = 4,
    D3D12DDI_STENCIL_OP_DECR_SAT = 5,
    D3D12DDI_STENCIL_OP_INVERT = 6,
    D3D12DDI_STENCIL_OP_INCR = 7,
    D3D12DDI_STENCIL_OP_DECR = 8
} D3D12DDI_STENCIL_OP;
```

<a id="driver-type-d3d12ddi-depth-stencilop-desc"></a>

#### D3D12DDI_DEPTH_STENCILOP_DESC

```cpp
typedef struct D3D12DDI_DEPTH_STENCILOP_DESC
{
    D3D12DDI_STENCIL_OP StencilFailOp;
    D3D12DDI_STENCIL_OP StencilDepthFailOp;
    D3D12DDI_STENCIL_OP StencilPassOp;
    D3D12DDI_COMPARISON_FUNC StencilFunc;
} D3D12DDI_DEPTH_STENCILOP_DESC;
```

<a id="driver-type-d3d12ddi-depth-stencil-desc-0095"></a>

#### D3D12DDI_DEPTH_STENCIL_DESC_0095

```cpp
typedef struct D3D12DDI_DEPTH_STENCIL_DESC_0095
{
    BOOL DepthEnable;
    D3D12DDI_DEPTH_WRITE_MASK DepthWriteMask;
    D3D12DDI_COMPARISON_FUNC DepthFunc;
    BOOL StencilEnable;
    BOOL FrontEnable;
    BOOL BackEnable;
    UINT8 FrontFaceStencilReadMask;
    UINT8 FrontFaceStencilWriteMask;
    D3D12DDI_DEPTH_STENCILOP_DESC FrontFace;
    D3D12DDI_DEPTH_STENCILOP_DESC BackFace;
    D3D12DDI_LIBRARY_REFERENCE_0010 LibraryReference;
    BOOL DepthBoundsTestEnable;
    UINT8 BackFaceStencilReadMask;
    UINT8 BackFaceStencilWriteMask;
} D3D12DDI_DEPTH_STENCIL_DESC_0095;
```

<a id="driver-rasterizer"></a>

### Rasterizer arguments

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-raster:0:authored:migration-48353b24d3f96e91-0 -->The runtime passes the [versioned rasterizer state](#versioned-rasterizer) to the driver in `D3D12DDI_RASTERIZER_DESC_0102`. The runtime supplies `ScissorEnable = TRUE`. Scissor rectangles are selected on the command list.<!-- d3d12-review-inline:end:pipeline:PC-arguments-raster:0:authored:migration-48353b24d3f96e91-0 --></ins>

<a id="driver-type-d3d12ddi-fill-mode"></a>

#### D3D12DDI_FILL_MODE

```cpp
typedef enum D3D12DDI_FILL_MODE
{
    // 1 was POINT, unused in D3D10+
    D3D12DDI_FILL_MODE_WIREFRAME = 2,
    D3D12DDI_FILL_MODE_SOLID     = 3
} D3D12DDI_FILL_MODE;
```

<a id="driver-type-d3d12ddi-cull-mode"></a>

#### D3D12DDI_CULL_MODE

```cpp
typedef enum D3D12DDI_CULL_MODE
{
    D3D12DDI_CULL_MODE_NONE  = 1,
    D3D12DDI_CULL_MODE_FRONT = 2,
    D3D12DDI_CULL_MODE_BACK  = 3
} D3D12DDI_CULL_MODE;
```

<a id="driver-type-d3d12ddi-line-rasterization-mode"></a>

#### D3D12DDI_LINE_RASTERIZATION_MODE

```cpp
typedef enum D3D12DDI_LINE_RASTERIZATION_MODE
{
    D3D12DDI_LINE_RASTERIZATION_MODE_ALIASED,
    D3D12DDI_LINE_RASTERIZATION_MODE_ALPHA_ANTIALIASED,
    D3D12DDI_LINE_RASTERIZATION_MODE_QUADRILATERAL_WIDE,
    D3D12DDI_LINE_RASTERIZATION_MODE_QUADRILATERAL_NARROW,
} D3D12DDI_LINE_RASTERIZATION_MODE;
```

<a id="driver-type-d3d12ddi-conservative-rasterization-mode"></a>

#### D3D12DDI_CONSERVATIVE_RASTERIZATION_MODE

```cpp
typedef enum D3D12DDI_CONSERVATIVE_RASTERIZATION_MODE
{
    D3D12DDI_CONSERVATIVE_RASTERIZATION_MODE_OFF = 0, // Default
    D3D12DDI_CONSERVATIVE_RASTERIZATION_MODE_ON  = 1
} D3D12DDI_CONSERVATIVE_RASTERIZATION_MODE;
```

<a id="driver-type-d3d12ddi-rasterizer-desc-0102"></a>

#### D3D12DDI_RASTERIZER_DESC_0102

```cpp
typedef struct D3D12DDI_RASTERIZER_DESC_0102
{
    D3D12DDI_FILL_MODE FillMode;
    D3D12DDI_CULL_MODE CullMode;
    BOOL FrontCounterClockwise;
    FLOAT DepthBias;
    FLOAT DepthBiasClamp;
    FLOAT SlopeScaledDepthBias;
    BOOL DepthClipEnable;
    BOOL ScissorEnable;
    D3D12DDI_LINE_RASTERIZATION_MODE LineRasterizationMode;
    UINT ForcedSampleCount;
    D3D12DDI_CONSERVATIVE_RASTERIZATION_MODE ConservativeRasterizationMode;
    D3D12DDI_LIBRARY_REFERENCE_0010 LibraryReference;
} D3D12DDI_RASTERIZER_DESC_0102;
```

<a id="driver-shader-objects"></a>

### Shader and stream output arguments

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-shader:1:authored:migration-1b989b4458460ccc-0 -->Current `_0012` entries carry `Stream`. Deprecated union member names remain layout aliases.<!-- d3d12-review-inline:end:pipeline:PC-arguments-shader:1:authored:migration-1b989b4458460ccc-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-shader:2:authored:migration-5e567fba1ef88d5b-0 -->The published full-signature descriptions can include registers unused by a particular shader.<!-- d3d12-review-inline:end:pipeline:PC-arguments-shader:2:authored:migration-5e567fba1ef88d5b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-shader:3:authored:migration-db833395dec66f0a-0 -->`ShaderCodeHash` contains 16 bytes used for shader/cache identity.<!-- d3d12-review-inline:end:pipeline:PC-arguments-shader:3:authored:migration-db833395dec66f0a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-shader:4:authored:migration-2fce550b32f41c06-0 -->GS/SO arguments nest `CreateShader` and count `pOutputStreamDecl` entries and
`BufferStridesInBytes` elements independently. `RegisterMask` selects the low
xyzw bits of `RegisterIndex`, not a semantic name pointer. See
[Stream output](geometry-shaders-and-stream-output.md#stream-output) for
`RasterizedStream`, buffer strides and capture behavior.
A nonempty capture declaration can use the GS/SO path without application
GS code. With no SO entries the ordinary GS size/create path is used.<!-- d3d12-review-inline:end:pipeline:PC-arguments-shader:4:authored:migration-2fce550b32f41c06-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-shader:4:authored:migration-2fce550b32f41c06-slots -->HS/DS use the tessellation size slot; MS uses the mesh size slot; VS/PS/CS/AS
and ordinary GS use the ordinary shader size slot. Stage-specific create
slots are distinct even though eight share one function pointer type.<!-- d3d12-review-inline:end:pipeline:PC-arguments-shader:4:authored:migration-2fce550b32f41c06-slots --></ins>

<a id="driver-type-d3d12ddi-create-shader-flags"></a>

#### D3D12DDI_CREATE_SHADER_FLAGS

```cpp
typedef enum D3D12DDI_CREATE_SHADER_FLAGS
{
    D3D12DDI_CREATE_SHADER_FLAG_NONE = 0x0,
    D3D12DDI_CREATE_SHADER_FLAG_ENABLE_SHADER_TRACING = 0x1,
    D3D12DDI_CREATE_SHADER_FLAG_DISABLE_OPTIMIZATION_0024 = 0x2,
} D3D12DDI_CREATE_SHADER_FLAGS;
```

<a id="driver-type-d3d12ddi-shadercache-hash"></a>

#### D3D12DDI_SHADERCACHE_HASH

```cpp
typedef struct D3D12DDI_SHADERCACHE_HASH
{
    BYTE Hash[16];
} D3D12DDI_SHADERCACHE_HASH;
```

<a id="driver-type-d3d12ddiarg-signature-entry"></a>

#### D3D12DDIARG_SIGNATURE_ENTRY

```cpp
typedef struct D3D12DDIARG_SIGNATURE_ENTRY
{
    D3D10_SB_NAME SystemValue; // D3D10_SB_NAME_UNDEFINED if the particular entry doesn't have a system name.
    UINT Register;
    BYTE Mask;// (D3D10_SB_OPERAND_4_COMPONENT_MASK >> 4), meaning 4 LSBs are xyzw respectively
    D3D10_SB_REGISTER_COMPONENT_TYPE RegisterComponentType;
    D3D11_SB_OPERAND_MIN_PRECISION   MinPrecision;
} D3D12DDIARG_SIGNATURE_ENTRY;
```

<a id="driver-type-d3d12ddiarg-signature-entry-0012"></a>

#### D3D12DDIARG_SIGNATURE_ENTRY_0012

```cpp
typedef struct D3D12DDIARG_SIGNATURE_ENTRY_0012
{
    D3D10_SB_NAME SystemValue; // D3D10_SB_NAME_UNDEFINED if the particular entry doesn't have a system name.
    UINT Register;
    BYTE Mask;// (D3D10_SB_OPERAND_4_COMPONENT_MASK >> 4), meaning 4 LSBs are xyzw respectively
    BYTE Stream; // This field was inserted in _0012 and will not break old drivers since it doesn't change struct size.
                 // It is used to help drivers that use a DXBC->DXIL converter, for GS output signatures
    D3D10_SB_REGISTER_COMPONENT_TYPE RegisterComponentType;
    D3D11_SB_OPERAND_MIN_PRECISION   MinPrecision;
} D3D12DDIARG_SIGNATURE_ENTRY_0012;
```

<a id="driver-type-d3d12ddiarg-stage-io-signatures"></a>

#### D3D12DDIARG_STAGE_IO_SIGNATURES

```cpp
typedef struct D3D12DDIARG_STAGE_IO_SIGNATURES
{
// A signature is basically the union of all registers input and output by any
// shader sharing the signature.  Thus, a signature may be a superset of what a
// given shader may happen to actually input or output.  Another way to think
// of a signature is that hardware should assume for an input signature that
// the upstream stage in the pipeline may provide some or all the data in the
// signature laid out as specified.  Similarly, hardware should assume for an output
// signature that the downstream stage in the pipeline may consume some or all
// of the data in the signature laid out as specified.
//
// The reason this full signature is passed to the driver is to assist in the event
// input/output registers need to be reordered during shader compilation.
// Such reordering may depend on knowing all of the registers in the signature,
// as well as which ones have system names ("position", "clipDistance" etc),
// including registers that don't happen to be present in the current shader.
//
// The declarations within the shader code itself will show which registers
// are actually used by a particular shader (possibly a subset of these signatures).
// If some hardware doesn't need to reorder input/output registers at
// compile-time, the full signatures provided by this structure can be
// completely ignored.  The reference rasterizer, for example, doesn't
// need the information provided here at all.
//
    union
    {
        D3D12DDIARG_SIGNATURE_ENTRY*        pInputSignatureDeprecated;
        D3D12DDIARG_SIGNATURE_ENTRY_0012*   pInputSignature; // new field inserted in padding area
    };
    UINT                                    NumInputSignatureEntries;
    union
    {
        D3D12DDIARG_SIGNATURE_ENTRY*        pOutputSignatureDeprecated;
        D3D12DDIARG_SIGNATURE_ENTRY_0012*   pOutputSignature; // new field inserted in padding area
    };
    UINT                                    NumOutputSignatureEntries;
} D3D12DDIARG_STAGE_IO_SIGNATURES;
```

<a id="driver-type-d3d12ddiarg-tessellation-io-signatures"></a>

#### D3D12DDIARG_TESSELLATION_IO_SIGNATURES

```cpp
typedef struct D3D12DDIARG_TESSELLATION_IO_SIGNATURES
{
// A signature is basically the union of all registers input and output by any
// shader sharing the signature.  Thus, a signature may be a superset of what a
// given shader may happen to actually input or output.  Another way to think
// of a signature is that hardware should assume for an input signature that
// the upstream stage in the pipeline may provide some or all the data in the
// signature laid out as specified.  Similarly, hardware should assume for an output
// signature that the downstream stage in the pipeline may consume some or all
// of the data in the signature laid out as specified.
//
// The reason this full signature is passed to the driver is to assist in the event
// input/output registers need to be reordered during shader compilation.
// Such reordering may depend on knowing all of the registers in the signature,
// as well as which ones have system names ("position", "clipDistance" etc),
// including registers that don't happen to be present in the current shader.
//
// The declarations within the shader code itself will show which registers
// are actually used by a particular shader (possibly a subset of these signatures).
// If some hardware doesn't need to reorder input/output registers at
// compile-time, the full signatures provided by this structure can be
// completely ignored.  The reference rasterizer, for example, doesn't
// need the information provided here at all.
//
    union
    {
        D3D12DDIARG_SIGNATURE_ENTRY*        pInputSignatureDeprecated;
        D3D12DDIARG_SIGNATURE_ENTRY_0012*   pInputSignature; // new field inserted in padding area
    };
    UINT                                    NumInputSignatureEntries;
    union
    {
        D3D12DDIARG_SIGNATURE_ENTRY*        pOutputSignatureDeprecated;
        D3D12DDIARG_SIGNATURE_ENTRY_0012*   pOutputSignature; // new field inserted in padding area
    };
    UINT                                    NumOutputSignatureEntries;
    union
    {
        D3D12DDIARG_SIGNATURE_ENTRY*        pPatchConstantSignatureDeprecated;
        D3D12DDIARG_SIGNATURE_ENTRY_0012*   pPatchConstantSignature; // new field inserted in padding area
    };
    UINT                                    NumPatchConstantSignatureEntries;
} D3D12DDIARG_TESSELLATION_IO_SIGNATURES;
```

<a id="driver-type-d3d12ddiarg-mesh-io-signatures"></a>

#### D3D12DDIARG_MESH_IO_SIGNATURES

```cpp
typedef struct D3D12DDIARG_MESH_IO_SIGNATURES
{
// A signature is basically the union of all registers input and output by any
// shader sharing the signature.  Thus, a signature may be a superset of what a
// given shader may happen to actually input or output.  Another way to think
// of a signature is that hardware should assume for an input signature that
// the upstream stage in the pipeline may provide some or all the data in the
// signature laid out as specified.  Similarly, hardware should assume for an output
// signature that the downstream stage in the pipeline may consume some or all
// of the data in the signature laid out as specified.
//
// The reason this full signature is passed to the driver is to assist in the event
// input/output registers need to be reordered during shader compilation.
// Such reordering may depend on knowing all of the registers in the signature,
// as well as which ones have system names ("position", "clipDistance" etc),
// including registers that don't happen to be present in the current shader.
//
// The declarations within the shader code itself will show which registers
// are actually used by a particular shader (possibly a subset of these signatures).
// If some hardware doesn't need to reorder input/output registers at
// compile-time, the full signatures provided by this structure can be
// completely ignored.  The reference rasterizer, for example, doesn't
// need the information provided here at all.
//
    D3D12DDIARG_SIGNATURE_ENTRY_0012*       pPrimitiveOutputSignature;
    UINT                                    NumPrimitiveOutputSignatureEntries;
    D3D12DDIARG_SIGNATURE_ENTRY_0012*       pVertexOutputSignature;
    UINT                                    NumVertexOutputSignatureEntries;
} D3D12DDIARG_MESH_IO_SIGNATURES;
```

<a id="driver-type-d3d12ddiarg-stream-output-declaration-entry"></a>

#### D3D12DDIARG_STREAM_OUTPUT_DECLARATION_ENTRY

```cpp
typedef struct D3D12DDIARG_STREAM_OUTPUT_DECLARATION_ENTRY
{
    UINT Stream;
    UINT OutputSlot;
    UINT RegisterIndex;
    BYTE RegisterMask; // (D3D10_SB_OPERAND_4_COMPONENT_MASK >> 4), meaning 4 LSBs are xyzw respectively
} D3D12DDIARG_STREAM_OUTPUT_DECLARATION_ENTRY;
```

<a id="driver-type-d3d12ddiarg-create-shader-0026"></a>

#### D3D12DDIARG_CREATE_SHADER_0026

```cpp
typedef struct D3D12DDIARG_CREATE_SHADER_0026
{
    D3D12DDI_HROOTSIGNATURE hRootSignature;
    CONST UINT* pShaderCode;
    union
    {
        CONST D3D12DDIARG_STAGE_IO_SIGNATURES* Standard;
        CONST D3D12DDIARG_TESSELLATION_IO_SIGNATURES* Tessellation;
        CONST D3D12DDIARG_MESH_IO_SIGNATURES* Mesh;
    } IOSignatures;
    D3D12DDI_CREATE_SHADER_FLAGS Flags;
    D3D12DDI_LIBRARY_REFERENCE_0010 LibraryReference;
    D3D12DDI_SHADERCACHE_HASH ShaderCodeHash;
} D3D12DDIARG_CREATE_SHADER_0026;
```

<a id="driver-type-d3d12ddiarg-create-geometry-shader-with-stream-output-0026"></a>

#### D3D12DDIARG_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026

```cpp
typedef struct D3D12DDIARG_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026
{
    D3D12DDIARG_CREATE_SHADER_0026                      CreateShader;
    CONST D3D12DDIARG_STREAM_OUTPUT_DECLARATION_ENTRY*  pOutputStreamDecl;
    UINT                                                NumEntries;
    CONST UINT*                                         BufferStridesInBytes;
    UINT                                                NumStrides;
    UINT                                                RasterizedStream;
} D3D12DDIARG_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026;
```

<a id="driver-pso-creation"></a>

### Current ordinary PSO arguments

<ins><!-- d3d12-review-inline:begin:pipeline:PC-pso:0:authored:migration-57f0fd7f56256d76-0 -->A null internal component supplies a null handle. API shader absence does not always imply a null driver shader handle, as in stream output capture without an application GS.<!-- d3d12-review-inline:end:pipeline:PC-pso:0:authored:migration-57f0fd7f56256d76-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-pso:1:authored:migration-792bdb38aeff0485-0 -->`D3D12DDI_HRTPIPELINESTATE` identifies the runtime object for the permitted [shader cache callbacks](runtime-cache-discovery.md#compiled-value-lookup). It is supplied separately from driver private storage.<!-- d3d12-review-inline:end:pipeline:PC-pso:1:authored:migration-792bdb38aeff0485-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PL-pso-library-owner:0:authored:migration-70905f17d66cedd1-0 -->`LibraryReference` identifies the [pipeline library/index association](shader-delivery-and-caching.md#pipeline-library-driver-indices).<!-- d3d12-review-inline:end:pipeline:PL-pso-library-owner:0:authored:migration-70905f17d66cedd1-0 --></ins>

<a id="driver-creation-entries"></a>

### Current creation entry reference

<a id="ddi-pfnd3d12ddi-calcprivateblendstatesize-0010"></a>

#### PFND3D12DDI_CALCPRIVATEBLENDSTATESIZE_0010

##### Declaration

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEBLENDSTATESIZE_0010 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_BLEND_DESC_0010* pDesc );
```

##### Behavior

The CalcPrivateBlendStateSize function determines the size of the user-mode display driver's private region of memory (that is, the size of internal driver structures, not the size of the resource video memory) for a blend state.

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CALCPRIVATEBLENDSTATESIZE_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pDesc`

[in] Blend state description.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CALCPRIVATEBLENDSTATESIZE_0010:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-calcprivatedepthstencilstatesize-0095"></a>

#### PFND3D12DDI_CALCPRIVATEDEPTHSTENCILSTATESIZE_0095

##### Declaration

```cpp
typedef SIZE_T(APIENTRY* PFND3D12DDI_CALCPRIVATEDEPTHSTENCILSTATESIZE_0095)(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_DEPTH_STENCIL_DESC_0095* pDesc);
```

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CALCPRIVATEDEPTHSTENCILSTATESIZE_0095:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pDesc`

[in] Depth/stencil state description.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CALCPRIVATEDEPTHSTENCILSTATESIZE_0095:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-calcprivateelementlayoutsize-0010"></a>

#### PFND3D12DDI_CALCPRIVATEELEMENTLAYOUTSIZE_0010

##### Declaration

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEELEMENTLAYOUTSIZE_0010 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATEELEMENTLAYOUT_0010* pArgs );
```

##### Behavior

The CalcPrivateElementLayoutSize function determines the size of the user-mode display driver's private region of memory (that is, the size of internal driver structures, not the size of the resource video memory) for an element layout.

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CALCPRIVATEELEMENTLAYOUTSIZE_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Input layout creation description.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CALCPRIVATEELEMENTLAYOUTSIZE_0010:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-calcprivaterasterizerstatesize-0102"></a>

#### PFND3D12DDI_CALCPRIVATERASTERIZERSTATESIZE_0102

##### Declaration

```cpp
typedef SIZE_T(APIENTRY* PFND3D12DDI_CALCPRIVATERASTERIZERSTATESIZE_0102)(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_RASTERIZER_DESC_0102* pDesc);
```

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CALCPRIVATERASTERIZERSTATESIZE_0102:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pDesc`

[in] Rasterizer state description.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CALCPRIVATERASTERIZERSTATESIZE_0102:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-calc-private-geometry-shader-with-stream-output-0026"></a>

#### PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026

##### Declaration

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026* pArgs );
```

##### Behavior

Calculates the <ins><!-- d3d12-review-inline:begin:pipeline:PC-primary-PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026:0:authored:source-d04883676065374f-0-0 -->private size for a <!-- d3d12-review-inline:end:pipeline:PC-primary-PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026:0:authored:source-d04883676065374f-0-0 --></ins>geometry shader with stream output.

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Geometry shader and stream output creation description.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-calc-private-pipeline-state-size-0119"></a>

#### PFND3D12DDI_CALC_PRIVATE_PIPELINE_STATE_SIZE_0119

##### Declaration

```cpp
typedef SIZE_T(APIENTRY* PFND3D12DDI_CALC_PRIVATE_PIPELINE_STATE_SIZE_0119)(D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_PIPELINE_STATE_0119* pArgs);
```

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_PIPELINE_STATE_SIZE_0119:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Pipeline state creation description.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_PIPELINE_STATE_SIZE_0119:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-calc-private-shader-size-0026"></a>

#### PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026

##### Declaration

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_SHADER_0026* pArgs );
```

##### Behavior

Determines the size of the user-mode display driver's private region of memory (that is, the size of internal driver structures, not the size of the resource video memory) for a shader.

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Shader creation description.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-createblendstate-0010"></a>

#### PFND3D12DDI_CREATEBLENDSTATE_0010

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CREATEBLENDSTATE_0010 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_BLEND_DESC_0010* pDesc, D3D12DDI_HBLENDSTATE hBlendState );
```

##### Behavior

Creates a blend state.

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CREATEBLENDSTATE_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pDesc`

[in] Blend state description.

`hBlendState`

Driver blend state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CREATEBLENDSTATE_0010:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-createdepthstencilstate-0095"></a>

#### PFND3D12DDI_CREATEDEPTHSTENCILSTATE_0095

##### Declaration

```cpp
typedef VOID(APIENTRY* PFND3D12DDI_CREATEDEPTHSTENCILSTATE_0095)(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_DEPTH_STENCIL_DESC_0095* pDesc,
    D3D12DDI_HDEPTHSTENCILSTATE hDepthStencilState);
```

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CREATEDEPTHSTENCILSTATE_0095:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pDesc`

[in] Depth/stencil state description.

`hDepthStencilState`

Driver depth/stencil state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CREATEDEPTHSTENCILSTATE_0095:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-createelementlayout-0010"></a>

#### PFND3D12DDI_CREATEELEMENTLAYOUT_0010

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CREATEELEMENTLAYOUT_0010 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATEELEMENTLAYOUT_0010* pArgs, D3D12DDI_HELEMENTLAYOUT hElementLayout );
```

##### Behavior

Creates an element layout.

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CREATEELEMENTLAYOUT_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Input layout creation description.

`hElementLayout`

Driver input layout handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CREATEELEMENTLAYOUT_0010:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-createrasterizerstate-0102"></a>

#### PFND3D12DDI_CREATERASTERIZERSTATE_0102

##### Declaration

```cpp
typedef VOID(APIENTRY* PFND3D12DDI_CREATERASTERIZERSTATE_0102)(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_RASTERIZER_DESC_0102* pDesc, D3D12DDI_HRASTERIZERSTATE hRasterizerState);
```

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CREATERASTERIZERSTATE_0102:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pDesc`

[in] Rasterizer state description.

`hRasterizerState`

Driver rasterizer state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CREATERASTERIZERSTATE_0102:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-create-geometry-shader-with-stream-output-0026"></a>

#### PFND3D12DDI_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026* pArgs, D3D12DDI_HSHADER hShader );
```

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Geometry shader and stream output creation description.

`hShader`

Driver shader handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-create-pipeline-state-0119"></a>

#### PFND3D12DDI_CREATE_PIPELINE_STATE_0119

##### Declaration

```cpp
typedef HRESULT(APIENTRY* PFND3D12DDI_CREATE_PIPELINE_STATE_0119) (D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_PIPELINE_STATE_0119* pArgs, D3D12DDI_HPIPELINESTATE hPipelineState, D3D12DDI_HRTPIPELINESTATE hRTPipelineState);
```

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CREATE_PIPELINE_STATE_0119:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Pipeline state creation description.

`hPipelineState`

Driver pipeline state handle.

`hRTPipelineState`

Runtime pipeline state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CREATE_PIPELINE_STATE_0119:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-create-shader-0026"></a>

#### PFND3D12DDI_CREATE_SHADER_0026

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CREATE_SHADER_0026 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_SHADER_0026* pArgs, D3D12DDI_HSHADER hShader );
```

##### Behavior

The user-mode display driver's **PFND3D12DDI_CREATE_SHADER_0026** function creates a shader.

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_CREATE_SHADER_0026:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Shader creation description.

`hShader`

Driver shader handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_CREATE_SHADER_0026:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-destroyblendstate"></a>

#### PFND3D12DDI_DESTROYBLENDSTATE

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYBLENDSTATE )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HBLENDSTATE hBlendState );
```

##### Behavior

Destroys a blend state.

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYBLENDSTATE:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hBlendState`

Driver blend state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYBLENDSTATE:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-destroydepthstencilstate"></a>

#### PFND3D12DDI_DESTROYDEPTHSTENCILSTATE

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYDEPTHSTENCILSTATE )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HDEPTHSTENCILSTATE hDepthStencilState );
```

##### Behavior

<ins><!-- d3d12-review-inline:begin:pipeline:PC-destroy-behavior:0:preserved-repair:depth-stencil -->Destroys a depth stencil state.<!-- d3d12-review-inline:end:pipeline:PC-destroy-behavior:0:preserved-repair:depth-stencil --></ins>

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYDEPTHSTENCILSTATE:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hDepthStencilState`

Driver depth/stencil state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYDEPTHSTENCILSTATE:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-destroyelementlayout"></a>

#### PFND3D12DDI_DESTROYELEMENTLAYOUT

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYELEMENTLAYOUT )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HELEMENTLAYOUT hElementLayout );
```

##### Behavior

<ins><!-- d3d12-review-inline:begin:pipeline:PC-destroy-behavior:0:preserved-repair:element-layout -->Destroys an element layout.<!-- d3d12-review-inline:end:pipeline:PC-destroy-behavior:0:preserved-repair:element-layout --></ins>

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYELEMENTLAYOUT:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hElementLayout`

Driver input layout handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYELEMENTLAYOUT:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-destroyrasterizerstate"></a>

#### PFND3D12DDI_DESTROYRASTERIZERSTATE

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYRASTERIZERSTATE )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HRASTERIZERSTATE hRasterizerState );
```

##### Behavior

<ins><!-- d3d12-review-inline:begin:pipeline:PC-destroy-behavior:0:preserved-repair:rasterizer -->Destroys a rasterizer state.<!-- d3d12-review-inline:end:pipeline:PC-destroy-behavior:0:preserved-repair:rasterizer --></ins>

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYRASTERIZERSTATE:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hRasterizerState`

Driver rasterizer state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYRASTERIZERSTATE:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-destroyshader"></a>

#### PFND3D12DDI_DESTROYSHADER

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYSHADER )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HSHADER hShader );
```

##### Behavior

<ins><!-- d3d12-review-inline:begin:pipeline:PC-destroy-behavior:0:preserved-repair:shader -->Destroys a shader.<!-- d3d12-review-inline:end:pipeline:PC-destroy-behavior:0:preserved-repair:shader --></ins>

##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYSHADER:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hShader`

Driver shader handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROYSHADER:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-destroy-pipeline-state"></a>

#### PFND3D12DDI_DESTROY_PIPELINE_STATE

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_PIPELINE_STATE ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HPIPELINESTATE hPipelineState );
```

##### Behavior

Destroys the pipeline state.


##### Parameters

<ins><!-- d3d12-review-inline:begin:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROY_PIPELINE_STATE:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hPipelineState`

Driver pipeline state handle.<!-- d3d12-review-inline:end:pipeline-state:ddi-parameters-PFND3D12DDI_DESTROY_PIPELINE_STATE:0:authored:reference-completion --></ins>

