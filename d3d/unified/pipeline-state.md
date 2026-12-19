# Pipeline state and shader linkage

<a id="ordinary-pipeline-state"></a>

## Pipeline state objects

A pipeline state object (PSO) groups shader programs and the fixed-function state needed to prepare their execution. The pipeline state stored in a PSO is immutable after creation. Selecting a PSO sets the command list's current pipeline state.

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:0:authored:dependencies -->The commands that configure one hardware unit can depend on state from several pipeline stages. For example, configuring the blender can depend on both the blend state and the rasterizer state.<!-- d3d12-review-inline:end:pipeline-state:pso-model:0:authored:dependencies --></ins> Grouping this state into a single PSO lets drivers preprocess hardware commands regardless of dependencies between state settings.

### Pipeline state and command list state

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:1:authored:reuse -->An application can create a PSO once and select it for many draws with [`SetPipelineState`](#id3d12graphicscommandlist-setpipelinestate). For example, the PSO for a textured triangle specifies how to interpret vertex data, which shaders to run and how to blend the resulting colors. The command list supplies the vertex buffers, the texture binding and the render target view.<!-- d3d12-review-inline:end:pipeline-state:pso-model:1:authored:reuse --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:2:authored:layout -->The [root signature](binding.md#pipeline-compatibility) defines the layout of the root arguments through which the shaders access resources. The device uses this layout when creating the PSO. The application sets the root signature and its arguments separately on the command list.<!-- d3d12-review-inline:end:pipeline-state:pso-model:2:authored:layout --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:3:authored:variation -->Suppose the pixel shader accesses the texture through a descriptor table. For the next draw, the application can bind a table that references a different texture and reuse the PSO. To change the pixel shader or the blend operation, the application selects a different PSO.<!-- d3d12-review-inline:end:pipeline-state:pso-model:3:authored:variation --></ins>

### Graphics and compute pipelines

A graphics PSO uses a vertex shader or a [mesh shader](#mesh-pipelines). A compute PSO uses a compute shader.

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:4:authored:vertex-path -->In a vertex-based pipeline, the input assembler supplies vertex attributes from the bound buffers according to the input layout. The vertex shader processes individual vertices. With [tessellation](tessellation.md#tessellation-stage-flow), the hull shader, tessellator and domain shader turn patches into primitives. An optional [geometry shader](geometry-shaders-and-stream-output.md#geometry-shader) can consume and emit whole primitives.<!-- d3d12-review-inline:end:pipeline-state:pso-model:4:authored:vertex-path --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:5:authored:mesh-path -->A [mesh graphics pipeline](amplification-and-mesh-shaders.md#mesh-shading) replaces that path with a mesh shader. The application issues `DispatchMesh` to launch thread groups. If the pipeline includes an amplification shader, its groups launch mesh shader groups and supply their input payload. The mesh shader produces vertices and primitives directly.<!-- d3d12-review-inline:end:pipeline-state:pso-model:5:authored:mesh-path --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:6:authored:raster -->Both graphics paths can feed the rasterizer. It determines which samples a primitive covers and sets up interpolation for the pixel shader. The output merger uses the depth/stencil and blend state to determine which samples to update and how to combine pixel shader output with existing render target values.<!-- d3d12-review-inline:end:pipeline-state:pso-model:6:authored:raster --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:7:authored:compute -->A compute PSO pairs a compute shader with its root signature. A [dispatch](compute.md#dispatch) specifies a grid of thread groups. Each group runs the same shader, which can read and write resources directly without going through rasterization or the output merger.<!-- d3d12-review-inline:end:pipeline-state:pso-model:7:authored:compute --></ins>

<a id="shader-stages-and-linkage"></a>

### Shader stages and linkage

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:8:authored:signature -->A shader signature describes the values a shader receives or produces. Linking two stages determines which outputs of one stage supply the inputs of the next. In the textured triangle example, the vertex shader can output a texture coordinate at each vertex. The rasterizer [interpolates](pixel-shaders.md#interpolation) the coordinates for the pixel shader, which uses them to sample the texture.<!-- d3d12-review-inline:end:pipeline-state:pso-model:8:authored:signature --></ins>

For each input a shader consumes from the preceding stage, that stage must provide an output with compatible semantics, type and components. The two signatures need not be identical, except for hull to domain linkage. [Mesh shader outputs](amplification-and-mesh-shaders.md#signature-linkage) link to pixel shader inputs by semantic rather than by packed location.

<a id="descriptions"></a>

<a id="aggregate-descriptions"></a>

## Pipeline state descriptions

An aggregate description specifies a PSO through the named members of a single, fixed-layout structure: [`D3D12_GRAPHICS_PIPELINE_STATE_DESC`](#graphics-description) for graphics or [`D3D12_COMPUTE_PIPELINE_STATE_DESC`](#compute-description) for compute. A [pipeline state stream](#streams) instead represents each state setting as a tagged subobject and lets the application omit optional subobjects.

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:9:authored:forms -->The application can use either form for a vertex-based graphics PSO or a compute PSO. A mesh graphics PSO uses a stream.<!-- d3d12-review-inline:end:pipeline-state:pso-model:9:authored:forms --></ins>

<a id="shader-data"></a>

### Shader bytecode and cached data

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:10:authored:bytecode -->Shader bytecode supplies the program for an individual stage. A [cached PSO blob](#cached-data) lets the driver reuse work from an earlier creation of the pipeline. The application still supplies the complete pipeline description, including the shaders.<!-- d3d12-review-inline:end:pipeline-state:pso-model:10:authored:bytecode --></ins>

#### D3D12_SHADER_BYTECODE

<a id="d3d12-shader-bytecode"></a>

```cpp
typedef struct D3D12_SHADER_BYTECODE
{
    const void* pShaderBytecode;
    SIZE_T BytecodeLength;
} D3D12_SHADER_BYTECODE;
```

##### Members

`pShaderBytecode`

A pointer to a memory block that contains the shader data.

`BytecodeLength`

The size, in bytes, of the shader data that the **pShaderBytecode** member points to.

#### D3D12_CACHED_PIPELINE_STATE

<a id="d3d12-cached-pipeline-state"></a>

```cpp
typedef struct D3D12_CACHED_PIPELINE_STATE
{
    const void* pCachedBlob;
    SIZE_T CachedBlobSizeInBytes;
} D3D12_CACHED_PIPELINE_STATE;
```

##### Members

`pCachedBlob`

Specifies a pointer that references the memory location of the cache.

`CachedBlobSizeInBytes`

Specifies the size of the cache in bytes.

<a id="contributions"></a>

<a id="feature-contributions-and-dynamic-state"></a>

<a id="pipeline-flags-mesh-pipelines-and-view-instancing"></a>

### D3D12_PIPELINE_STATE_FLAGS

<a id="d3d12-pipeline-state-flags"></a>

```cpp
typedef enum D3D12_PIPELINE_STATE_FLAGS
{
    D3D12_PIPELINE_STATE_FLAG_NONE = 0x0,
    D3D12_PIPELINE_STATE_FLAG_TOOL_DEBUG = 0x1,
    D3D12_PIPELINE_STATE_FLAG_DYNAMIC_DEPTH_BIAS = 0x4,
    D3D12_PIPELINE_STATE_FLAG_DYNAMIC_INDEX_BUFFER_STRIP_CUT = 0x8,
    D3D12_PIPELINE_STATE_FLAG_DISABLE_CACHED_BLOB = 0x10,
    D3D12_PIPELINE_STATE_FLAG_DEBUG_BREAK_ALWAYS_BREAK = 0x20,
    D3D12_PIPELINE_STATE_FLAG_DEBUG_BREAK_FORCE_NOP = 0x40,
} D3D12_PIPELINE_STATE_FLAGS;
```

<ins><!-- d3d12-review-inline:begin:pipeline:N-tool-debug:0:authored:migration-f6c21468294a65f5-0 -->`D3D12_PIPELINE_STATE_FLAG_TOOL_DEBUG` requests additional compilation information for debugging. Applications can use this flag only on WARP devices.<!-- d3d12-review-inline:end:pipeline:N-tool-debug:0:authored:migration-f6c21468294a65f5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-dynamic:0:authored:migration-17379ad2ac97e6d8-0 -->`D3D12_PIPELINE_STATE_FLAG_DYNAMIC_DEPTH_BIAS` permits [`RSSetDepthBias`](rasterization.md#rssetdepthbias) only if the device reports [`DynamicDepthBiasSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options16) as true. `D3D12_PIPELINE_STATE_FLAG_DYNAMIC_INDEX_BUFFER_STRIP_CUT` permits [`IASetIndexBufferStripCutValue`](vertex-processing.md#iasetindexbufferstripcutvalue) only if the device reports [`DynamicIndexBufferStripCutSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options15) as true.<!-- d3d12-review-inline:end:pipeline:N-dynamic:0:authored:migration-17379ad2ac97e6d8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:cache-flag:0:authored:effect -->`D3D12_PIPELINE_STATE_FLAG_DISABLE_CACHED_BLOB` prevents [retrieving a cached blob](shader-delivery-and-caching.md#id3d12pipelinestate-getcachedblob) or [storing the PSO in a pipeline library](shader-delivery-and-caching.md#id3d12pipelinelibrary-storepipeline).<!-- d3d12-review-inline:end:pipeline-state:cache-flag:0:authored:effect --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1187:modified:edit -->`D3D12_PIPELINE_STATE_FLAG_DEBUG_BREAK_ALWAYS_BREAK` and `D3D12_PIPELINE_STATE_FLAG_DEBUG_BREAK_FORCE_NOP` select the [shader debug break policy](diagnostics.md#shader-debug-breaks). The application must not specify both flags. If all three [debug break capabilities](diagnostics.md#d3d12_feature_data_debug_break) are `FALSE`, the application must specify neither flag. Ordinary PSO creation returns `E_INVALIDARG` for either violation.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1187:modified:edit --></ins>

<a id="graphics-description"></a>

### Graphics pipeline description

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:75:modified:edit -->[`ID3D12Device::CreateGraphicsPipelineState`](#id3d12device-creategraphicspipelinestate) takes a [compatible graphics pipeline description](#compatibility).<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:75:modified:edit --></ins>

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

##### Members

`pRootSignature`

<ins><!-- d3d12-review-inline:begin:pipeline-state:architecture:3:modified:graphics-root-signature -->A pointer to the `ID3D12RootSignature` object. See [explicit and embedded root signatures](binding.md#pipeline-compatibility).<!-- d3d12-review-inline:end:pipeline-state:architecture:3:modified:graphics-root-signature --></ins>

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

A [`D3D12_INPUT_LAYOUT_DESC`](#d3d12-input-layout-desc) structure that describes the input-buffer data for the input assembler stage.

<a id="d3d12_index_buffer_strip_cut_value"></a>

`IBStripCutValue`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_GRAPHICS_PIPELINE_STATE_DESC:25 -->Specifies the properties of the index buffer in a [`D3D12_INDEX_BUFFER_STRIP_CUT_VALUE`](vertex-processing.md#d3d12-index-buffer-strip-cut-value) enumeration.<!-- d3d12-review-inline:end:pipeline:P-D3D12_GRAPHICS_PIPELINE_STATE_DESC:25 --></ins>

`PrimitiveTopologyType`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:166:modified:edit -->[`PrimitiveTopologyType`](#d3d12-primitive-topology-type) is the PSO's point/line/triangle/patch class. The command list [primitive topology](vertex-processing.md#topology-enumeration) supplies the corresponding detailed topology.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:166:modified:edit --></ins>

`NumRenderTargets`

The number of [render target formats](#d3d12_rt_format_array) in the **RTVFormats** member.

`RTVFormats`

An array of [DXGI_FORMAT](formats.md#dxgi-format)-typed values for the render target formats.

`DSVFormat`

A [DXGI_FORMAT](formats.md#dxgi-format)-typed value for the depth-stencil format.

`SampleDesc`

A [DXGI_SAMPLE_DESC](https://learn.microsoft.com/en-us/windows/win32/api/dxgicommon/ns-dxgicommon-dxgi_sample_desc) structure that specifies multisampling parameters.

`NodeMask`

For single GPU operation, set this to zero. If there are multiple GPU nodes, set bits to identify the nodes (the device's physical adapters) for which the graphics pipeline state is to apply. Each bit in the mask corresponds to a single node. Refer to [Multi-adapter systems](devices-and-capabilities.md#identity).

`CachedPSO`

A [cached pipeline state object](#cached-data), as a [`D3D12_CACHED_PIPELINE_STATE`](#d3d12-cached-pipeline-state) structure. `pCachedBlob` and `CachedBlobSizeInBytes` may be set to `NULL` and `0`, respectively.

`Flags`

A [`D3D12_PIPELINE_STATE_FLAGS`](#d3d12-pipeline-state-flags) enumeration constant such as for "tool debug".

<a id="compute-description"></a>

### Compute pipeline description

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:198:modified:edit -->[`ID3D12Device::CreateComputePipelineState`](#id3d12device-createcomputepipelinestate) takes a [compatible compute pipeline description](#compatibility).<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:198:modified:edit --></ins>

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

##### Members

`pRootSignature`

<ins><!-- d3d12-review-inline:begin:pipeline-state:architecture:4:modified:compute-root-signature -->A pointer to the `ID3D12RootSignature` object. See [explicit and embedded root signatures](binding.md#pipeline-compatibility).<!-- d3d12-review-inline:end:pipeline-state:architecture:4:modified:compute-root-signature --></ins>

`CS`

A [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) structure that describes the compute shader.

`NodeMask`

For single GPU operation, set this to zero. If there are multiple GPU nodes, set bits to identify the nodes (the device's physical adapters) for which the compute pipeline state is to apply. Each bit in the mask corresponds to a single node. Refer to [Multi-adapter systems](devices-and-capabilities.md#identity).

`CachedPSO`

A [cached pipeline state object](#cached-data), as a [`D3D12_CACHED_PIPELINE_STATE`](#d3d12-cached-pipeline-state) structure. `pCachedBlob` and `CachedBlobSizeInBytes` may be set to `NULL` and `0`, respectively.

`Flags`

A [`D3D12_PIPELINE_STATE_FLAGS`](#d3d12-pipeline-state-flags) enumeration constant such as for "tool debug".

<a id="streams"></a>

### Pipeline state streams

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:241:modified:edit -->Instead of supplying a graphics or compute description, the application can pass a sequence of subobjects to [`ID3D12Device2::CreatePipelineState`](#id3d12device2-createpipelinestate). Each subobject pairs a type tag with its payload.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:241:modified:edit --></ins>

#### D3D12_PIPELINE_STATE_STREAM_DESC

<a id="d3d12-pipeline-state-stream-desc"></a>

```cpp
typedef struct D3D12_PIPELINE_STATE_STREAM_DESC
{
    SIZE_T SizeInBytes;
    void* pPipelineStateSubobjectStream;
} D3D12_PIPELINE_STATE_STREAM_DESC;
```

##### Members

`SizeInBytes`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:259:modified:edit -->[in] The size in bytes of the stream at `pPipelineStateSubobjectStream`.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:259:modified:edit --></ins>

`pPipelineStateSubobjectStream`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:263:modified:edit -->[in] The address of the pipeline state stream. The extent read depends on the sizes of the subobjects.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:263:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:265:modified:edit -->The application must provide non-null storage for a nonempty stream of complete records with supported tags. It may supply the subobjects in any order but must not repeat a subobject, even with a different version tag.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:265:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:P-stream-layout:0 -->The application must lay out each record as a structure containing a [`D3D12_PIPELINE_STATE_SUBOBJECT_TYPE`](#d3d12-pipeline-state-subobject-type) followed by its payload. For example, `D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_RASTERIZER` pairs with [`D3D12_RASTERIZER_DESC`](#d3d12-rasterizer-desc). Each structure must have the natural word alignment of the system. Use `alignas(void*)` on the structure or place the entire structure in a union with a `void*`. The next record starts immediately after the preceding structure, including its padding.<!-- d3d12-review-inline:end:pipeline:P-stream-layout:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:P-stream-layout:1 -->Putting only the tag in a union with a `void*` can corrupt the stream. For example, `D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_PRIMITIVE_TOPOLOGY` is followed by a [`D3D12_PRIMITIVE_TOPOLOGY_TYPE`](#d3d12-primitive-topology-type) enum. On a 64-bit system the union inserts extra padding between these two members.<!-- d3d12-review-inline:end:pipeline:P-stream-layout:1 --></ins>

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

##### Pipeline type

<ins><!-- d3d12-review-inline:begin:pipeline:P-stream-layout:4 -->The runtime selects a traditional graphics, compute or mesh pipeline from the vertex (`VS`), compute (`CS`) or mesh (`MS`) shader, respectively. The application must supply a non-null bytecode pointer for exactly one of these three shaders. Otherwise, pipeline creation fails. For example, a stream may contain both `CS` and `VS` if only one has a non-null bytecode pointer for that call. Empty shader slots and irrelevant subobjects do not add stages to the selected program. The runtime supplies [defaults](#state-defaults) for omitted optional subobjects.<!-- d3d12-review-inline:end:pipeline:P-stream-layout:4 --></ins>

<a id="stream-tags"></a>

#### Stream tags and payloads

##### D3D12_PIPELINE_STATE_SUBOBJECT_TYPE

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
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_PSDB = 30,
    D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_MAX_VALID = 31,
} D3D12_PIPELINE_STATE_SUBOBJECT_TYPE;
```

| Tag suffix | Payload |
|---|---|
| `ROOT_SIGNATURE` | [`ID3D12RootSignature*`](binding.md#pipeline-compatibility) |
| `VS` | [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) |
| `PS` | [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) |
| `DS` | [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) |
| `HS` | [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) |
| `GS` | [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) |
| `CS` | [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) |
| `STREAM_OUTPUT` | [`D3D12_STREAM_OUTPUT_DESC`](geometry-shaders-and-stream-output.md#stream-output-desc) |
| `BLEND` | [`D3D12_BLEND_DESC`](#d3d12-blend-desc) |
| `SAMPLE_MASK` | `UINT` |
| `RASTERIZER` | [`D3D12_RASTERIZER_DESC`](#d3d12-rasterizer-desc) |
| `DEPTH_STENCIL` | [`D3D12_DEPTH_STENCIL_DESC`](#d3d12-depth-stencil-desc) |
| `INPUT_LAYOUT` | [`D3D12_INPUT_LAYOUT_DESC`](#d3d12-input-layout-desc) |
| `IB_STRIP_CUT_VALUE` | [`D3D12_INDEX_BUFFER_STRIP_CUT_VALUE`](vertex-processing.md#d3d12-index-buffer-strip-cut-value) |
| `PRIMITIVE_TOPOLOGY` | [`D3D12_PRIMITIVE_TOPOLOGY_TYPE`](#d3d12-primitive-topology-type) |
| `RENDER_TARGET_FORMATS` | [`D3D12_RT_FORMAT_ARRAY`](#d3d12_rt_format_array) |
| `DEPTH_STENCIL_FORMAT` | [`DXGI_FORMAT`](formats.md#dxgi-format) |
| `SAMPLE_DESC` | [`DXGI_SAMPLE_DESC`](https://learn.microsoft.com/en-us/windows/win32/api/dxgicommon/ns-dxgicommon-dxgi_sample_desc) |
| `NODE_MASK` | `UINT` |
| `CACHED_PSO` | [`D3D12_CACHED_PIPELINE_STATE`](#d3d12-cached-pipeline-state) |
| `FLAGS` | [`D3D12_PIPELINE_STATE_FLAGS`](#d3d12-pipeline-state-flags) |
| `DEPTH_STENCIL1` | [`D3D12_DEPTH_STENCIL_DESC1`](#d3d12_depth_stencil_desc1) |
| `VIEW_INSTANCING` | [`D3D12_VIEW_INSTANCING_DESC`](#d3d12_view_instancing_desc) |
| `AS` | [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) |
| `MS` | [`D3D12_SHADER_BYTECODE`](#d3d12-shader-bytecode) |
| `DEPTH_STENCIL2` | [`D3D12_DEPTH_STENCIL_DESC2`](#d3d12_depth_stencil_desc2) |
| `RASTERIZER1` | [`D3D12_RASTERIZER_DESC1`](#d3d12_rasterizer_desc1) |
| `RASTERIZER2` | [`D3D12_RASTERIZER_DESC2`](#d3d12_rasterizer_desc2) |
| `PSDB` | [D3D12_SHADER_CACHE_SESSION_SUBOBJECT_DESC](shader-delivery-and-caching.md#psdb-subobject) |

<ins><!-- d3d12-review-inline:begin:pipeline:C-stream-defaults:0 -->A versioned payload retains its own declared size. Fields introduced by a newer payload version use their defined defaults when the older version is selected.<!-- d3d12-review-inline:end:pipeline:C-stream-defaults:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1303:modified:edit -->Ordinary PSO creation uses the device’s [PSDB selection](runtime-cache-discovery.md#psdb-selection) unless the application overrides it with a `PSDB` stream record in [CreatePipelineState](#id3d12device2-createpipelinestate).<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1303:modified:edit --></ins>

##### D3D12_RT_FORMAT_ARRAY

```cpp
typedef struct D3D12_RT_FORMAT_ARRAY
{
    DXGI_FORMAT RTFormats[D3D12_SIMULTANEOUS_RENDER_TARGET_COUNT];
    UINT NumRenderTargets;
} D3D12_RT_FORMAT_ARRAY;
```

<a id="state-defaults"></a>

### State description defaults

<ins><!-- d3d12-review-inline:begin:pipeline:N-default-scope:0:authored:migration-a32ae6967ea8604e-0 -->An application that uses an aggregate pipeline description supplies each state description explicitly. The runtime supplies defaults for optional records omitted from a pipeline state stream. Description version upgrade rules determine which additional defaults it supplies when an older version is selected.<!-- d3d12-review-inline:end:pipeline:N-default-scope:0:authored:migration-a32ae6967ea8604e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-zero-init:0:authored:migration-6e9efd8193ee3829-0 -->A zero-initialized graphics description is not the default state description. The application must supply valid specified values for enums, blend factors and masks. Defaults for omitted stream records do not apply to explicit zero-initialized records.<!-- d3d12-review-inline:end:pipeline:N-zero-init:0:authored:migration-6e9efd8193ee3829-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-stream-defaults:0:authored:migration-3df71b6e3aace8bc-0 -->For omitted records, the runtime uses a sample mask with all bits set, a sample description of `{1, 0}`, no input layout or stream output entries, and disabled view instancing. Traditional graphics topology defaults to triangle. For a mesh pipeline, the runtime infers omitted topology from the mesh program. An explicit concrete topology must agree with that program. If the stream omits depth/stencil state, the runtime disables depth testing when no DSV format is supplied and enables it when a DSV format is supplied.<!-- d3d12-review-inline:end:pipeline:N-stream-defaults:0:authored:migration-3df71b6e3aace8bc-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-version-defaults:0:authored:migration-ff56693b76b75501-0 -->Selecting the original `D3D12_DEPTH_STENCIL_DESC` supplies `DepthBoundsTestEnable == FALSE` when it is expanded to the newer description. The common stencil read/write masks in DESC and DESC1 are propagated to both faces of DESC2. Their standard 0xff read/write defaults therefore apply to each face. The standard legacy rasterizer defaults have both line selection BOOLs false, corresponding to `D3D12_LINE_RASTERIZATION_MODE_ALIASED`. Conversion to DESC1 or DESC2 preserves the selected bias and line state.<!-- d3d12-review-inline:end:pipeline:N-version-defaults:0:authored:migration-ff56693b76b75501-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-shared-state-objects-owner:0:authored:migration-f01a555f18a8f454-0 -->See [defaults for missing generic program subobjects](state-objects.md#defaults-for-subobjects-missing-from-a-generic-program). [Generic programs](state-objects.md#generic-programs) reuse the graphics and compute pipeline definitions in this chapter.<!-- d3d12-review-inline:end:pipeline:N-shared-state-objects-owner:0:authored:migration-f01a555f18a8f454-0 --></ins>

#### D3D12_BLEND_DESC defaults

| State | Default Value |
| --- | --- |
| `AlphaToCoverageEnable` | **FALSE** |
| `IndependentBlendEnable` | **FALSE** |
| `RenderTarget[0].BlendEnable` | **FALSE** |
| `RenderTarget[0].LogicOpEnable` | **FALSE** |
| `RenderTarget[0].SrcBlend` | `D3D12_BLEND_ONE` |
| `RenderTarget[0].DestBlend` | `D3D12_BLEND_ZERO` |
| `RenderTarget[0].BlendOp` | `D3D12_BLEND_OP_ADD` |
| `RenderTarget[0].SrcBlendAlpha` | `D3D12_BLEND_ONE` |
| `RenderTarget[0].DestBlendAlpha` | `D3D12_BLEND_ZERO` |
| `RenderTarget[0].BlendOpAlpha` | `D3D12_BLEND_OP_ADD` |
| `RenderTarget[0].LogicOp` | `D3D12_LOGIC_OP_NOOP` |
| `RenderTarget[0].RenderTargetWriteMask` | `D3D12_COLOR_WRITE_ENABLE_ALL` |

#### D3D12_RASTERIZER_DESC defaults

| State | Default Value |
| --- | --- |
| `FillMode` | `D3D12_FILL_MODE_SOLID` |
| `CullMode` | `D3D12_CULL_MODE_BACK` |
| `FrontCounterClockwise` | **FALSE** |
| `DepthBias` | 0 |
| `DepthBiasClamp` | 0.0f |
| `SlopeScaledDepthBias` | 0.0f |
| `DepthClipEnable` | **TRUE** |
| `MultisampleEnable` | **FALSE** |
| `AntialiasedLineEnable` | **FALSE** |
| `ForcedSampleCount` | 0 |
| `ConservativeRaster` | `D3D12_CONSERVATIVE_RASTERIZATION_MODE_OFF` |

#### D3D12_DEPTH_STENCIL_DESC defaults

| State | Default Value |
| --- | --- |
| `DepthEnable` | `TRUE` (see [omitted stream records](#state-defaults)) |
| `DepthWriteMask` | `D3D12_DEPTH_WRITE_MASK_ALL` |
| `DepthFunc` | `D3D12_COMPARISON_FUNC_LESS` |
| `StencilEnable` | FALSE |
| `StencilReadMask` | `D3D12_DEFAULT_STENCIL_READ_MASK` |
| `StencilWriteMask` | `D3D12_DEFAULT_STENCIL_WRITE_MASK` |
| `FrontFace.StencilFailOp` | `D3D12_STENCIL_OP_KEEP` |
| `BackFace.StencilFailOp` | `D3D12_STENCIL_OP_KEEP` |
| `FrontFace.StencilDepthFailOp` | `D3D12_STENCIL_OP_KEEP` |
| `BackFace.StencilDepthFailOp` | `D3D12_STENCIL_OP_KEEP` |
| `FrontFace.StencilPassOp` | `D3D12_STENCIL_OP_KEEP` |
| `BackFace.StencilPassOp` | `D3D12_STENCIL_OP_KEEP` |
| `FrontFace.StencilFunc` | `D3D12_COMPARISON_FUNC_ALWAYS` |
| `BackFace.StencilFunc` | `D3D12_COMPARISON_FUNC_ALWAYS` |

### Offline compilation inputs

<ins><!-- d3d12-review-inline:begin:pipeline:D121-stored-pipeline-inputs:0:authored:migration-01c815fad20e8275-0 -->For recorded offline-compilation inputs, see [database stream and root signature substitutions](state-object-databases-and-identity.md#storage-only-forms). A successful database store or find does not create a PSO or validate the input against driver capabilities.<!-- d3d12-review-inline:end:pipeline:D121-stored-pipeline-inputs:0:authored:migration-01c815fad20e8275-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:D131-offline-pipeline-inputs:0:authored:migration-655dca21ee025aa9-0 -->[ID3D12Compiler::CompilePipelineState](offline-compilation.md#id3d12compiler-compilepipelinestate) uses [serialized root signatures rather than live device root signatures](offline-compilation.md#input-ownership) and does not produce a device PSO.<!-- d3d12-review-inline:end:pipeline:D131-offline-pipeline-inputs:0:authored:migration-655dca21ee025aa9-0 --></ins>

<a id="supporting-state"></a>

<a id="immediate-supporting-state"></a>

## Graphics pipeline state

<ins><!-- d3d12-review-inline:begin:pipeline-state:architecture:5:authored:graphics-inputs -->The [graphics description](#graphics-description) and [stream subobjects](#stream-tags) specify graphics state. For example, in a vertex-based pipeline the PSO specifies the [primitive topology class](#d3d12-primitive-topology-type), while the command list selects the [detailed topology](vertex-processing.md#topology-enumeration).<!-- d3d12-review-inline:end:pipeline-state:architecture:5:authored:graphics-inputs --></ins>

<a id="input-and-stream-output"></a>

### Input layout and stream output

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:11:authored:io -->The input layout maps elements of vertex buffers to vertex shader inputs. [Stream output](geometry-shaders-and-stream-output.md#stream-output) works in the other direction: it selects attributes produced by a shader for storage in buffers.<!-- d3d12-review-inline:end:pipeline-state:pso-model:11:authored:io --></ins>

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

##### Members

`SemanticName`

The HLSL semantic associated with this element in a shader input signature. See [HLSL Semantics](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-semantics).

`SemanticIndex`

The semantic index for the element. A semantic index modifies a semantic, with an integer index number. A semantic index is only needed in a case where there is more than one element with the same semantic. For example, a 4x4 matrix would have four components each with the semantic name **matrix**. Each of the four components would have different semantic indices (0, 1, 2, and 3).

`Format`

A [DXGI_FORMAT](formats.md#dxgi-format)-typed value that specifies the format of the element data.

`InputSlot`

An integer value that identifies the input assembler slot. For more info, see [Input Slots](vertex-processing.md#input-assembly). Valid values are from 0 through 31 (`D3D12_IA_VERTEX_INPUT_RESOURCE_SLOT_COUNT` slots).

`AlignedByteOffset`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:435:modified:edit -->Offset, in bytes, to this element from the start of the vertex. `D3D12_APPEND_ALIGNED_ELEMENT` (`0xffffffff`) places an element after the preceding element in the same input slot, rounded up to the new element format's required alignment. If it is the first element in that slot, its appended offset is zero.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:435:modified:edit --></ins>

`InputSlotClass`

A value that identifies the input data class for a single input slot.

`InstanceDataStepRate`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_INPUT_ELEMENT_DESC:13 -->The number of instances to draw using the same per-instance data before advancing in the buffer by one element. This value must be 0 for an element that contains per-vertex data (the slot class is set to the D3D12\_INPUT\_CLASSIFICATION\_PER\_VERTEX\_DATA member of [`D3D12_INPUT_CLASSIFICATION`](#d3d12-input-classification)).<!-- d3d12-review-inline:end:pipeline:P-D3D12_INPUT_ELEMENT_DESC:13 --></ins> <ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:443:modified:edit -->For per-instance data, a step rate of zero means that the instance data is never advanced.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:443:modified:edit --></ins>

#### D3D12_INPUT_LAYOUT_DESC

<a id="d3d12-input-layout-desc"></a>

```cpp
typedef struct D3D12_INPUT_LAYOUT_DESC
{
    const D3D12_INPUT_ELEMENT_DESC* pInputElementDescs;
    UINT NumElements;
} D3D12_INPUT_LAYOUT_DESC;
```

##### Members

`pInputElementDescs`

An array of [`D3D12_INPUT_ELEMENT_DESC`](#d3d12-input-element-desc) structures that describe the data types of the input assembler stage.

`NumElements`

The number of input-data types in the array of input elements that the **pInputElementDescs** member points to.

<a id="input-layout-constraints"></a>

#### Input layout and stream output constraints

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:515:modified:edit -->The application must supply valid array storage for each nonzero input layout or stream output count. An input layout must contain at most `D3D12_IA_VERTEX_INPUT_STRUCTURE_ELEMENT_COUNT` (32) elements. Elements sharing an `InputSlot` must have the same `InputSlotClass` and `InstanceDataStepRate`. Stream output may use `D3D12_SO_NO_RASTERIZED_STREAM` to select no rasterized stream.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:515:modified:edit --></ins>

<a id="d3d12-so-declaration-entry"></a>

<a id="d3d12_so_declaration_entry"></a>
<a id="d3d12_so_declaration_entry-members"></a>

<a id="d3d12_so_declaration_entrygeometry-shaders-and-stream-outputmdso-declaration-entry"></a>

<a id="d3d12-stream-output-desc"></a>

<a id="d3d12_stream_output_desc"></a>
<a id="d3d12_stream_output_desc-members"></a>

<a id="d3d12_stream_output_descgeometry-shaders-and-stream-outputmdstream-output-desc"></a>

<ins><!-- d3d12-review-inline:begin:pipeline-state:architecture:8:authored:stream-output -->[`D3D12_STREAM_OUTPUT_DESC`](geometry-shaders-and-stream-output.md#stream-output-desc) specifies the buffer strides and an array of [stream output declaration entries](geometry-shaders-and-stream-output.md#so-declaration-entry).<!-- d3d12-review-inline:end:pipeline-state:architecture:8:authored:stream-output --></ins>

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

<a id="blend-state"></a>

<a id="blend-and-output-formats"></a>

### Blend state

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:12:authored:blend -->Blend state determines how the output merger combines the source color from a pixel shader with the destination color in a render target. For example, a [blend factor](output-merger.md#blend-factors) can weight the source color by its alpha before the blend operation adds it to the weighted destination color.<!-- d3d12-review-inline:end:pipeline-state:pso-model:12:authored:blend --></ins>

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

##### Members

`BlendEnable`

Specifies whether to enable (or disable) blending. Set to **TRUE** to enable blending.

`LogicOpEnable`

Specifies whether to enable (or disable) a logical operation. Set to **TRUE** to enable a logical operation.

<ins><!-- d3d12-review-inline:begin:pipeline-state:iteration1-20261218:678:modified:editorial -->The application must not set both `LogicOpEnable` and `BlendEnable` to `TRUE`.<!-- d3d12-review-inline:end:pipeline-state:iteration1-20261218:678:modified:editorial --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:639:modified:edit -->If `RenderTarget[0].LogicOpEnable` is `TRUE`, the application must set `D3D12_BLEND_DESC::IndependentBlendEnable` to `FALSE`. All render targets use the same logic operation. The application cannot mix logic operations with blending across render targets.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:639:modified:edit --></ins>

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

See [R9G9B9E5 write mask restriction](output-merger.md#write-masks).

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

##### Members

`AlphaToCoverageEnable`

Specifies whether to use alpha-to-coverage as a multisampling technique when setting a pixel to a render target. For more info about using alpha-to-coverage, see [Alpha-To-Coverage](output-merger.md#alpha-to-coverage).

`IndependentBlendEnable`

Specifies whether to enable independent blending in simultaneous render targets. Set to **TRUE** to enable independent blending. If set to **FALSE**, only the **RenderTarget**[0] members are used; **RenderTarget**[1..7] are ignored.

`RenderTarget`

An array of [`D3D12_RENDER_TARGET_BLEND_DESC`](#d3d12-render-target-blend-desc) structures that describe the blend states for render targets; these correspond to the eight render targets that can be bound to the [output-merger stage](output-merger.md) at one time.

#### Blend and logic operation support

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:704:modified:edit -->`D3D12_BLEND_ALPHA_FACTOR` and `D3D12_BLEND_INV_ALPHA_FACTOR` use the alpha component of the command list blend factor and require `D3D12_FEATURE_DATA_D3D12_OPTIONS13.AlphaBlendFactorSupported`. [Logic operations](output-merger.md#logic-operations) require the `D3D12_FEATURE_DATA_D3D12_OPTIONS.OutputMergerLogicOp` capability. See [dual source blending](output-merger.md#dual-source-blending) for the restrictions on `SRC1` factors.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:704:modified:edit --></ins>

<a id="rasterizer"></a>

### Rasterizer descriptions

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:13:authored:rasterizer -->Rasterizer state controls how primitives become covered samples. For a triangle, the rasterizer uses the front-face convention and cull mode to decide whether to discard it. The fill mode selects whether to rasterize the interior or the edges.<!-- d3d12-review-inline:end:pipeline-state:pso-model:13:authored:rasterizer --></ins>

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

##### Members

`FillMode`

A [`D3D12_FILL_MODE`](#d3d12-fill-mode)-typed value that specifies the fill mode to use when rendering.

`CullMode`

A [`D3D12_CULL_MODE`](#d3d12-cull-mode)-typed value that specifies that triangles facing the specified direction are not drawn.

`FrontCounterClockwise`

Determines if a triangle is front- or back-facing. If this member is **TRUE**, a triangle will be considered front-facing if its vertices are counter-clockwise on the render target and considered back-facing if they are clockwise. If this parameter is **FALSE**, the opposite is true.

`DepthBias`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:808:modified:edit -->The constant factor in the [depth bias calculation](rasterization.md#depth-bias).<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:808:modified:edit --></ins>

`DepthBiasClamp`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:812:modified:edit -->A positive value sets an upper bound on the computed bias. A negative value sets a lower bound. Zero disables clamping.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:812:modified:edit --></ins>

`SlopeScaledDepthBias`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:816:modified:edit -->The multiplier for the primitive's maximum depth slope.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:816:modified:edit --></ins>

`DepthClipEnable`

Specifies whether to enable clipping based on distance.

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_RASTERIZER_DESC:14 -->Disabling depth clipping does not disable the other required clipping stages. See [Clipping](rasterization.md#clipping).<!-- d3d12-review-inline:end:pipeline:P-D3D12_RASTERIZER_DESC:14 --></ins>

`MultisampleEnable`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_RASTERIZER_DESC:16 -->Selects the line algorithm together with **AntialiasedLineEnable**. This field does not enable or disable point/triangle multisampling. See [line mode selection](rasterization.md#line-mode-selection).<!-- d3d12-review-inline:end:pipeline:P-D3D12_RASTERIZER_DESC:16 --></ins>

`AntialiasedLineEnable`

<ins><!-- d3d12-review-inline:begin:pipeline:P-D3D12_RASTERIZER_DESC:18 -->Enables line antialiasing. This setting applies only to lines when `MultisampleEnable` is `FALSE`. See [line mode selection](rasterization.md#line-mode-selection).<!-- d3d12-review-inline:end:pipeline:P-D3D12_RASTERIZER_DESC:18 --></ins>

<a id="forced-sample-count"></a>

`ForcedSampleCount`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:836:modified:edit -->The sample count to force during UAV rendering or rasterization. `ForcedSampleCount` must be a supported value of 0, 1, 4, 8 or 16. Zero leaves the sample count unforced. The [feature level](rasterization.md#forced-feature-levels), [UAV-only rendering rules](rasterization.md#uav-only) and [sample count in the PSO](#interaction-with-the-forced-sample-count) restrict which values the application may use.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:836:modified:edit --></ins>

<!-- d3d12-review-alert:begin:pipeline:P-D3D12_RASTERIZER_DESC:21:modified:migration-fe1bcfd8ab421e4b-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> When `ForcedSampleCount` is at least 1:
>
> - The application must not bind a depth-stencil view.
> - The application must disable depth and stencil testing.
> - The pixel shader must not output depth.
> - If `ForcedSampleCount` is greater than 1, each bound [render target view](binding.md#d3d12-render-target-view-desc) must refer to a single-sample render target.
> - The pixel shader must not run at sample frequency. [ID3D12ShaderReflection::IsSampleFrequencyShader](https://learn.microsoft.com/en-us/windows/win32/api/d3d12shader/nf-d3d12shader-id3d12shaderreflection-issamplefrequencyshader) returns **FALSE**.

<!-- d3d12-review-alert:end:pipeline:P-D3D12_RASTERIZER_DESC:21:modified:migration-fe1bcfd8ab421e4b-0 -->

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:853:modified:edit -->Violating any of these requirements for a nonzero `ForcedSampleCount` results in undefined rendering behavior.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:853:modified:edit --></ins>

`ConservativeRaster`

A [`D3D12_CONSERVATIVE_RASTERIZATION_MODE`](#d3d12-conservative-rasterization-mode)-typed value that identifies whether conservative rasterization is on or off.

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:906:modified:edit -->Enabling conservative rasterization requires a supported `D3D12_FEATURE_DATA_D3D12_OPTIONS.ConservativeRasterizationTier` and [solid fill](rasterization.md#conservative-fill-modes-interaction).<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:906:modified:edit --></ins>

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

<a id="versioned-rasterizer"></a>

#### Versioned rasterizer fields

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:900:modified:edit -->`D3D12_RASTERIZER_DESC1` declares `DepthBias` as a `FLOAT`. `SetPipelineState` sets the dynamic depth bias state from the rasterizer description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:900:modified:edit --></ins> Providing a non-integral value on unsupported hardware will result in a debug layer warning, as those values will be cast to `INT` before being submitted to the driver.

<ins><!-- d3d12-review-inline:begin:pipeline:C-line-version:0 -->`D3D12_RASTERIZER_DESC2` replaces the two legacy line selection BOOLs with `LineRasterizationMode`. `D3D12_FEATURE_DATA_D3D12_OPTIONS19` reports `RasterizerDesc2Supported` indicating that the struct itself is supported, and `NarrowQuadrilateralLinesSupported` indicating that `D3D12_LINE_RASTERIZATION_MODE_QUADRILATERAL_NARROW` can be used.<!-- d3d12-review-inline:end:pipeline:C-line-version:0 --></ins> <ins><!-- d3d12-review-inline:begin:pipeline:N-line-modes:0:authored:migration-1f40fabb05de18fe-0 -->See [line mode selection](rasterization.md#line-mode-selection).<!-- d3d12-review-inline:end:pipeline:N-line-modes:0:authored:migration-1f40fabb05de18fe-0 --></ins>

<a id="depth-stencil"></a>

### Depth/stencil descriptions

<ins><!-- d3d12-review-inline:begin:pipeline-state:pso-model:14:authored:tests -->Depth/stencil state controls the [tests and updates](output-merger.md#depth-stencil) on covered samples. The application can enable depth testing while disabling depth writes so that a passing sample can contribute color without replacing the stored depth. The results of the stencil and depth tests select the operation that updates the stencil value.<!-- d3d12-review-inline:end:pipeline-state:pso-model:14:authored:tests --></ins>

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

##### Members

`StencilFailOp`

A [`D3D12_STENCIL_OP`](#d3d12-stencil-op)-typed value that identifies the stencil operation to perform when stencil testing fails.

`StencilDepthFailOp`

A [`D3D12_STENCIL_OP`](#d3d12-stencil-op)-typed value that identifies the stencil operation to perform when stencil testing passes and depth testing fails.

`StencilPassOp`

A [`D3D12_STENCIL_OP`](#d3d12-stencil-op)-typed value that identifies the stencil operation to perform when stencil testing and depth testing both pass.

`StencilFunc`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:991:modified:edit -->A [`D3D12_COMPARISON_FUNC`](#d3d12-comparison-func) that [compares the masked reference with the masked stored stencil value](output-merger.md#comparison-functions).<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:991:modified:edit --></ins>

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

##### Members

`DepthEnable`

Specifies whether to enable depth testing. Set this member to **TRUE** to enable depth testing.

`DepthWriteMask`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1033:modified:edit -->[`D3D12_DEPTH_WRITE_MASK_ZERO`](#d3d12-depth-write-mask) disables depth writes. `D3D12_DEPTH_WRITE_MASK_ALL` permits depth writes when the tests pass.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1033:modified:edit --></ins>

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

#### Versioned depth/stencil fields

<ins><!-- d3d12-review-inline:begin:pipeline:N-depth-versions:0:authored:migration-991928b2547f878f-0 -->`D3D12_DEPTH_STENCIL_DESC1` adds `DepthBoundsTestEnable`. Support is reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS2.DepthBoundsTestSupported`. `D3D12_DEPTH_STENCIL_DESC2` moves the read/write masks into its per-face `D3D12_DEPTH_STENCILOP_DESC1` members. Independent front/back support is reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS14.IndependentFrontAndBackStencilRefMaskSupported`. See [Stencil references](command-list-state.md#stencil-references) and [Depth bounds range](command-list-state.md#depth-bounds).<!-- d3d12-review-inline:end:pipeline:N-depth-versions:0:authored:migration-991928b2547f878f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-mask-fallback:0:authored:migration-b22a26697b2e1d89-0 -->When independent front/back stencil masks are unsupported, the front and back read masks must match each other, and the front and back write masks must match each other. The application may use `D3D12_DEPTH_STENCIL_DESC2` when those masks agree.<!-- d3d12-review-inline:end:pipeline:N-mask-fallback:0:authored:migration-b22a26697b2e1d89-0 --></ins>

<a id="view-instancing"></a>

### View instancing

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1213:modified:edit -->View instancing lets a single draw render to multiple views. Each view has a [viewport, paired scissor and render target array slice](rasterization.md#view-locations). See [view-dependent stage storage and work ordering](vertex-processing.md#geometry-view-instancing).<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1213:modified:edit --></ins>

#### D3D12_VIEW_INSTANCING_FLAGS

```cpp
typedef enum D3D12_VIEW_INSTANCING_FLAGS
{
    D3D12_VIEW_INSTANCING_FLAG_NONE = 0x0,
    D3D12_VIEW_INSTANCING_FLAG_ENABLE_VIEW_INSTANCE_MASKING = 0x1,
} D3D12_VIEW_INSTANCING_FLAGS;
```

<a id="view-instance-location"></a>

#### D3D12_VIEW_INSTANCE_LOCATION

```cpp
typedef struct D3D12_VIEW_INSTANCE_LOCATION
{
    UINT ViewportArrayIndex;
    UINT RenderTargetArrayIndex;
} D3D12_VIEW_INSTANCE_LOCATION;
```

##### Members

`ViewportArrayIndex`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1241:modified:edit -->The base array index for the viewport and paired scissor.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1241:modified:edit --></ins>

`RenderTargetArrayIndex`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1245:modified:edit -->The base render target array slice index used by this view instance. This is not an output merger render target slot number.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1245:modified:edit --></ins>

#### D3D12_VIEW_INSTANCING_DESC

```cpp
typedef struct D3D12_VIEW_INSTANCING_DESC
{
    UINT ViewInstanceCount;
    const D3D12_VIEW_INSTANCE_LOCATION* pViewInstanceLocations;
    D3D12_VIEW_INSTANCING_FLAGS Flags;
} D3D12_VIEW_INSTANCING_DESC;
```

##### Members

`ViewInstanceCount`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1262:modified:edit -->The number of views. `ViewInstanceCount` must not exceed `D3D12_MAX_VIEW_INSTANCE_COUNT` (4). A count greater than one requires `D3D12_FEATURE_DATA_D3D12_OPTIONS3.ViewInstancingTier` other than `D3D12_VIEW_INSTANCING_TIER_NOT_SUPPORTED`. A count of one requires device support for Shader Model 6.1 or higher, even if the shaders do not consume `SV_ViewID`. A count of zero disables view instancing and does not impose that creation requirement.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1262:modified:edit --></ins>

`pViewInstanceLocations`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1266:modified:edit -->For a nonzero count, the application must supply an array of `ViewInstanceCount` [`D3D12_VIEW_INSTANCE_LOCATION`](#view-instance-location) structures.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1266:modified:edit --></ins>

`Flags`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1270:modified:edit -->When view instancing is enabled, `D3D12_VIEW_INSTANCING_FLAG_ENABLE_VIEW_INSTANCE_MASKING` makes the PSO honor the command list [view mask](command-list-state.md#view-mask). This flag requires `ViewInstancingTier` other than `D3D12_VIEW_INSTANCING_TIER_NOT_SUPPORTED`.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1270:modified:edit --></ins>

#### View count and device support

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1277:modified:edit -->If the PSO omits the view instancing declaration, view instancing is disabled. With view instancing disabled, a draw produces one view with `SV_ViewID` equal to zero. A count of one produces the same view ID unless the command list mask suppresses that view.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1277:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1291:modified:edit -->Shaders that use `SV_ViewID` require Shader Model 6.1 support. Drivers that support Shader Model 6.1 but do not expose view instancing must still support these shaders with `ViewInstanceCount` set to zero or one. Supported tiers do not introduce an additional prohibition on shader output of viewport/render target array indices.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1291:modified:edit --></ins>

The reason the view instance count is fixed in the PSO is to allow whole
pipeline optimization based on the desired view count.

<a id="compatibility"></a>

<a id="pipeline-compatibility"></a>

## Pipeline composition and compatibility

At creation, the runtime checks the shaders and state specified by the pipeline description. At a draw or dispatch, [execution compatibility](#execution-compatibility) also depends on the current command list state.

### Shader requirements

The compiled shader's stage must match its slot in the aggregate or stream, and its shader model requirements must be supported by the device. Shader resource declarations and root signature layout must satisfy [binding compatibility](binding.md#pipeline-compatibility).

Active shader stages within one graphics PSO must not mix DXBC and DXIL bytecode. If they do, creation returns `E_INVALIDARG`. The stages need not use the same shader model number.

### Vertex-based graphics pipelines

<ins><!-- d3d12-review-inline:begin:pipeline:N-input-context:0:authored:migration-c95020b9d3bb63f4-0 -->Input layout element formats must support vertex input and be compatible with the vertex shader input signature.<!-- d3d12-review-inline:end:pipeline:N-input-context:0:authored:migration-c95020b9d3bb63f4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-root-permissions:0:authored:migration-7d72cd0320a9a548-0 -->A nonempty input layout requires the root signature's `D3D12_ROOT_SIGNATURE_FLAG_ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT` permission. Enabled stream output requires `D3D12_ROOT_SIGNATURE_FLAG_ALLOW_STREAM_OUTPUT`.<!-- d3d12-review-inline:end:pipeline:N-root-permissions:0:authored:migration-7d72cd0320a9a548-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:linkage:1:modified:tessellation -->The hull shader and domain shader must either both be present or both be absent. When present, they enable [tessellation](tessellation.md#tessellation-stage-selection) and require [`D3D12_PRIMITIVE_TOPOLOGY_TYPE_PATCH`](#d3d12-primitive-topology-type). The hull shader's output control point count and tessellator domain must match the domain shader's declarations. Its control point and patch constant output signatures must match the corresponding domain shader input signatures.<!-- d3d12-review-inline:end:pipeline-state:linkage:1:modified:tessellation --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:linkage:2:modified:geometry -->If the PSO includes a geometry shader, its [input primitive](geometry-shaders-and-stream-output.md#gs-invocation) must match the tessellator's output primitive when tessellation is enabled. Otherwise, it must match the primitive supplied by the input assembler.<!-- d3d12-review-inline:end:pipeline-state:linkage:2:modified:geometry --></ins>

<a id="mesh-pipelines"></a>

### Mesh and amplification pipelines

<ins><!-- d3d12-review-inline:begin:pipeline:C-mesh:0 -->[`ID3D12Device2::CreatePipelineState`](#id3d12device2-createpipelinestate) creates a mesh graphics PSO from a pipeline state stream.<!-- d3d12-review-inline:end:pipeline:C-mesh:0 --></ins>

The descriptor:

1.  must have input assembly and stream output disabled

2.  must have a mesh shader attached (`MS`)

3.  may optionally have an amplification shader attached (`AS`)

4.  <ins><!-- d3d12-review-inline:begin:pipeline-state:iteration1-20261218:1191:modified:editorial -->must **not** have a vertex, geometry, hull or domain shader attached (`VS`, `GS`, `HS`, `DS`)<!-- d3d12-review-inline:end:pipeline-state:iteration1-20261218:1191:modified:editorial --></ins>

5.  must use DXIL bytecode for all attached shaders

<ins><!-- d3d12-review-inline:begin:pipeline:N-mesh-cap:0:authored:migration-6b91b355e0a661f0-0 -->Mesh/amplification creation requires `D3D12_FEATURE_DATA_D3D12_OPTIONS7.MeshShaderTier` other than `D3D12_MESH_SHADER_TIER_NOT_SUPPORTED`. A mesh pipeline can also include its pixel shader.<!-- d3d12-review-inline:end:pipeline:N-mesh-cap:0:authored:migration-6b91b355e0a661f0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-mesh-creation-limits:0:authored:migration-f85163f41c846a11-0 -->When an amplification shader is present, its output payload and the mesh shader input payload must agree in size. During PSO creation the runtime checks these sizes and the [combined payload/output storage limits](amplification-and-mesh-shaders.md#amplification-and-mesh-shader). For view instancing, output attributes and shared storage that depend on `SV_ViewID` expand for the declared views under the applicable tier. The expanded values must fit the [mesh output space limit](amplification-and-mesh-shaders.md#mesh-shader-output-size-limits) and [per-view shared storage limits](amplification-and-mesh-shaders.md#sv_viewid). Validation does not detect every violation of the latter limits. See [mesh validation coverage](amplification-and-mesh-shaders.md#mesh-view-validation).<!-- d3d12-review-inline:end:pipeline:N-mesh-creation-limits:0:authored:migration-f85163f41c846a11-0 --></ins>

### Output formats and sample configuration

<ins><!-- d3d12-review-inline:begin:pipeline:N-formats:0:authored:migration-f54e6a37f36ccd02-0 -->`NumRenderTargets` must not exceed eight. It selects the active entries in `RTVFormats` in the graphics description or `RTFormats` in `D3D12_RT_FORMAT_ARRAY`. `DSVFormat`, the active render target formats and `SampleDesc` describe the expected attachments, not bindings of resource views. See [format and sample support](formats.md#support).<!-- d3d12-review-inline:end:pipeline:N-formats:0:authored:migration-f54e6a37f36ccd02-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:requirements-20261218:0:modified:attachment-compatibility -->The blend state and pixel shader output types must be compatible with the render target formats. Each render target and depth/stencil format must support the selected sample count and quality. The runtime checks shader linkage, sample configuration and attachment compatibility during PSO creation.<!-- d3d12-review-inline:end:pipeline-state:requirements-20261218:0:modified:attachment-compatibility --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:requirements-20261218:0:modified:sample-compatibility -->The center MSAA pattern precludes sample-frequency execution and antialiased lines. A nonzero [`ForcedSampleCount`](#forced-sample-count) imposes additional depth, stencil, pixel shader and render target restrictions.<!-- d3d12-review-inline:end:pipeline-state:requirements-20261218:0:modified:sample-compatibility --></ins>

<a id="no-output-samples"></a>

#### Sample configuration without output attachments

<ins><!-- d3d12-review-inline:begin:pipeline:N-no-output-mask:0:authored:migration-d01cac3d23f5383a-0 -->When `NumRenderTargets == 0` and `DSVFormat == DXGI_FORMAT_UNKNOWN`, the valid multisample counts are reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS19.SupportedSampleCountsWithNoOutputs`, not a format-specific quality query. Bit n represents sample count `2^n`. A value of 1 reports single-sample-only support. Counts greater than one require their reported bit. See [no-output samples](rasterization.md#no-output-samples).<!-- d3d12-review-inline:end:pipeline:N-no-output-mask:0:authored:migration-d01cac3d23f5383a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:C-no-output-samples:0:modified:source-f7be39c5867e94fa-0-0 -->When no render targets or depth-stencil view are bound, the application may specify a supported `DXGI_SAMPLE_DESC::Count` greater than 1. In this case, `DXGI_SAMPLE_DESC::Quality` must be 0 or `D3D12_STANDARD_MULTISAMPLE_PATTERN`.<!-- d3d12-review-inline:end:pipeline:C-no-output-samples:0:modified:source-f7be39c5867e94fa-0-0 --></ins> <ins><!-- d3d12-review-inline:begin:pipeline:C-no-output-samples:0:authored:source-f7be39c5867e94fa-0-1 -->With `ForcedSampleCount == 0`, rasterization uses the specified multisample count and the pixel shader may run at sample frequency. Programmable sample positions set on the command list apply to this rendering.<!-- d3d12-review-inline:end:pipeline:C-no-output-samples:0:authored:source-f7be39c5867e94fa-0-1 --></ins>

#### Interaction with the forced sample count

<ins><!-- d3d12-review-inline:begin:pipeline:C-no-output-samples:1:modified:delta-framing-intro -->If `DXGI_SAMPLE_DESC::Count` is greater than 1, `ForcedSampleCount` must be 0 or 1.<!-- d3d12-review-inline:end:pipeline:C-no-output-samples:1:modified:delta-framing-intro --></ins>

- <ins><!-- d3d12-review-inline:begin:pipeline-state:iteration1-20261218:1493:modified:unforced -->`ForcedSampleCount == 0` selects multisample rasterization.<!-- d3d12-review-inline:end:pipeline-state:iteration1-20261218:1493:modified:unforced --></ins>
- <ins><!-- d3d12-review-inline:begin:pipeline-state:iteration1-20261218:1493:modified:broadcast -->`ForcedSampleCount == 1` selects single-sample rasterization. If render target views are bound, the rasterization and pixel shading results are broadcast to all samples of the pixel in each render target. The output sample mask applies to those samples.<!-- d3d12-review-inline:end:pipeline-state:iteration1-20261218:1493:modified:broadcast --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:C-no-output-samples:1:modified:source-21cdc1b21cd916d4-0-0 -->If `DXGI_SAMPLE_DESC::Count` is 1, `ForcedSampleCount` may be greater than 1. For every nonzero `ForcedSampleCount`, see the [rasterizer restrictions](#forced-sample-count) and [target-independent rasterization](rasterization.md#target-independent).<!-- d3d12-review-inline:end:pipeline:C-no-output-samples:1:modified:source-21cdc1b21cd916d4-0-0 --></ins>

<a id="apis"></a>

<a id="creation-and-selection-apis"></a>

## Pipeline creation and retrieval

<a id="creation-validation"></a>

### Creation results and input lifetime

<ins><!-- d3d12-review-inline:begin:pipeline:N-creation-inputs:0:authored:migration-669e886edd89a459-0 -->The application must keep creation descriptions, nested arrays and strings, shader byte buffers and cache input valid while the creation method consumes them. The created PSO maintains its internal shader, state and root signature dependencies.<!-- d3d12-review-inline:end:pipeline:N-creation-inputs:0:authored:migration-669e886edd89a459-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-validation-only:0:authored:migration-6925b56be8216bdc-0 -->If the application passes `NULL` for `ppPipelineState`, the creation method validates the description without returning a PSO. On successful validation the method returns `S_FALSE`. The runtime may allocate memory and call the driver to create internal subobjects during validation. It skips final driver PSO creation.<!-- d3d12-review-inline:end:pipeline:N-validation-only:0:authored:migration-6925b56be8216bdc-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-creation-results:0:authored:migration-bdcd965011c0fea0-0 -->On successful object creation, the method returns `S_OK` and writes the requested interface pointer to `*ppPipelineState`. On failure, the method clears a supplied output pointer. An invalid description or program combination can result in `E_INVALIDARG`. Allocation failure can result in `E_OUTOFMEMORY`. Driver failures can propagate. See [Cached pipeline data](#cached-data).<!-- d3d12-review-inline:end:pipeline:N-creation-results:0:authored:migration-bdcd965011c0fea0-0 --></ins>

The API imposes no fixed limit on the number of live pipeline state objects. Creation is subject to allocation and device constraints.

<a id="cached-data"></a>
<a id="id3d12pipelinestate-getcachedblob"></a>
<a id="legacy-cached-blob-retrieval"></a>

### Cached pipeline data

<ins><!-- d3d12-review-inline:begin:pipeline:P-cache-compat:0 -->The application fills `D3D12_CACHED_PIPELINE_STATE` with data retrieved from [ID3D12PipelineState::GetCachedBlob](shader-delivery-and-caching.md#id3d12pipelinestate-getcachedblob). The data is specific to the hardware, driver and machine that produced it. The application must supply a complete, valid creation description that matches the cached data. A mismatch may cause the creation method to return `E_INVALIDARG`.<!-- d3d12-review-inline:end:pipeline:P-cache-compat:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:P-cache-compat:1 -->A driver or runtime version mismatch can result in `D3D12_ERROR_DRIVER_VERSION_MISMATCH`. A different adapter can result in `D3D12_ERROR_ADAPTER_NOT_FOUND`.<!-- d3d12-review-inline:end:pipeline:P-cache-compat:1 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-cache-owner:0:authored:migration-71c2d4e164947d97-0 -->`CachedPSO.pCachedBlob == nullptr` with `CachedBlobSizeInBytes == 0` supplies no cache input.<!-- d3d12-review-inline:end:pipeline:N-cache-owner:0:authored:migration-71c2d4e164947d97-0 --></ins>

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

The globally unique identifier (**GUID**) for the pipeline state interface ([ID3D12PipelineState](#ordinary-pipeline-state)).

`ppPipelineState`

[out] <ins><!-- d3d12-review-inline:begin:pipeline:Q-id3d12device-creategraphicspipelinestate:6 -->A pointer that receives the requested [ID3D12PipelineState](#ordinary-pipeline-state) interface pointer, or `NULL` for validation only.<!-- d3d12-review-inline:end:pipeline:Q-id3d12device-creategraphicspipelinestate:6 --></ins>

#### Return values

This method returns **E\_OUTOFMEMORY** if there is insufficient memory to create the pipeline state object. See [Creation results and input lifetime](#creation-validation) and [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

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

The globally unique identifier (**GUID**) for the pipeline state interface ([ID3D12PipelineState](#ordinary-pipeline-state)).

`ppPipelineState`

[out] <ins><!-- d3d12-review-inline:begin:pipeline:Q-id3d12device-createcomputepipelinestate:6 -->A pointer that receives the requested [ID3D12PipelineState](#ordinary-pipeline-state) interface pointer, or `NULL` for validation only.<!-- d3d12-review-inline:end:pipeline:Q-id3d12device-createcomputepipelinestate:6 --></ins>

#### Return values

This method returns **E\_OUTOFMEMORY** if there is insufficient memory to create the pipeline state object. See [Creation results and input lifetime](#creation-validation) and [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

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

`ppPipelineState`

[out] <ins><!-- d3d12-review-inline:begin:pipeline-state:iteration1-20261218:1393:modified:editorial -->A pointer that receives the requested [ID3D12PipelineState](#ordinary-pipeline-state) interface pointer, or `NULL` for validation only.<!-- d3d12-review-inline:end:pipeline-state:iteration1-20261218:1393:modified:editorial --></ins>

#### Return values

This method returns **E\_OUTOFMEMORY** if there is insufficient memory to create the pipeline state object. See [Creation results and input lifetime](#creation-validation) and [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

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

`riid`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1437:modified:riid -->Selects an interface.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1437:modified:riid --></ins>

`ppvRootSignature`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1437:modified:ppvRootSignature -->The application must supply a non-null output pointer. On success, the method writes a caller-owned reference to the requested interface through this pointer.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1437:modified:ppvRootSignature --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:pipeline:AB-id3d12pipelinestate1-getrootsignature-contract:4:authored:migration-cb2dfe320be5bedd-0 -->The method returns the `HRESULT` of the interface query. A valid PSO has a root signature. If the root signature is unexpectedly absent, the method fails instead of succeeding with a null output.<!-- d3d12-review-inline:end:pipeline:AB-id3d12pipelinestate1-getrootsignature-contract:4:authored:migration-cb2dfe320be5bedd-0 --></ins>

## Pipeline selection and execution

The application uses [`SetPipelineState`](#id3d12graphicscommandlist-setpipelinestate) to select an ordinary PSO. It uses [`SetProgram`](state-objects.md#setprogram) to select a [generic program](state-objects.md#generic-programs) defined in a state object. Both methods change the [same command list selection](command-list-state.md#pipeline-selection).

Selecting a PSO does not bind root arguments. See [Pipeline compatibility](binding.md#pipeline-compatibility).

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

<ins><!-- d3d12-review-inline:begin:pipeline:N-id3d12graphicscommandlist-setpipelinestate:0:authored:migration-5d2ccee35d959ec4-0 -->Selects an ordinary graphics or compute PSO. See [Pipeline selection](command-list-state.md#pipeline-selection), [binding compatibility](binding.md#pipeline-compatibility), and [dynamic application state](command-list-state.md#dynamic-application-state).<!-- d3d12-review-inline:end:pipeline:N-id3d12graphicscommandlist-setpipelinestate:0:authored:migration-5d2ccee35d959ec4-0 --></ins>

#### Parameters

`pPipelineState`

[in] Pointer to the [ID3D12PipelineState](#ordinary-pipeline-state) containing the pipeline state data.

<ins><!-- d3d12-review-inline:begin:pipeline:N-setter-preconditions:0:authored:migration-8185053fd8a199a2-0 -->`pPipelineState` must be a non-null PSO compatible with the device and command list node. A compute command list can select a graphics PSO. Subsequent work requires a compatible selected program and a command list type that supports that work. See [recording and execution lifetime](execution.md#lifetime).<!-- d3d12-review-inline:end:pipeline:N-setter-preconditions:0:authored:migration-8185053fd8a199a2-0 --></ins>

#### Return values

None

<a id="execution-compatibility"></a>

### Execution compatibility

<ins><!-- d3d12-review-inline:begin:pipeline:N-compatibility:0:authored:migration-79b46b747dfcee09-0 -->The selected program's root signature must satisfy [shader/root signature compatibility](binding.md#pipeline-compatibility), and the selected PSO and command list root signature must match when work is executed. Attachment descriptions require [format/sample support](formats.md#support) and compatible active views.<!-- d3d12-review-inline:end:pipeline:N-compatibility:0:authored:migration-79b46b747dfcee09-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:architecture:6:authored:draw-state -->For draws, see [primitive topology constraints](vertex-processing.md#draw-constraints) and [output attachments](output-merger.md#attachments).<!-- d3d12-review-inline:end:pipeline-state:architecture:6:authored:draw-state --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-indirect-canonical-owner:0:authored:migration-7896600335a14011-0 -->See [Indirect work types](indirect-execution.md#work-types) and [Command signature compatibility](indirect-execution.md#execute-debug).<!-- d3d12-review-inline:end:pipeline:N-indirect-canonical-owner:0:authored:migration-7896600335a14011-0 --></ins>

<a id="driver"></a>

## Driver responsibilities

<ins><!-- d3d12-review-inline:begin:pipeline:N-driver:0:authored:migration-7483c85e98d23fd4-0 -->The runtime translates [graphics](#id3d12device-creategraphicspipelinestate), [compute](#id3d12device-createcomputepipelinestate) and [stream](#id3d12device2-createpipelinestate) creation descriptions into driver component objects and a `D3D12DDIARG_CREATE_PIPELINE_STATE_0119` for [`pfnCreatePipelineState`](#ddi-pfnd3d12ddi-create-pipeline-state-0119). It may share immutable components between PSOs.<!-- d3d12-review-inline:end:pipeline:N-driver:0:authored:migration-7483c85e98d23fd4-0 --></ins>

<a id="driver-object-lifetime"></a>

### Driver object storage and lifetime

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1707:modified:edit -->Each size query returns the number of bytes needed for the driver’s private object. The runtime allocates at least that many bytes. The driver must construct its object in that region and destroy it before the runtime reclaims the storage. The driver must not free runtime-owned private storage.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1707:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-inputs:0:authored:migration-9691aa954dcc9f64-0 -->Creation descriptions and arrays are borrowed for the call unless a specific contract supplies a longer lifetime. The driver must copy any data it needs beyond that lifetime.<!-- d3d12-review-inline:end:pipeline:PC-inputs:0:authored:migration-9691aa954dcc9f64-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-inputs:1:authored:migration-d6e87ae6a49a0209-0 -->A driver PSO retains its shader, state and root signature dependencies until destruction. Components may be shared between PSOs and are destroyed separately. Runtime-held dependencies keep root signature objects alive through dependent shader destruction, but do not extend root signature creation input storage lifetime.<!-- d3d12-review-inline:end:pipeline:PC-inputs:1:authored:migration-d6e87ae6a49a0209-0 --></ins>

<a id="driver-creation-errors"></a>

### Creation results and device error reporting

<ins><!-- d3d12-review-inline:begin:pipeline:PC-errors:0:authored:migration-56dd7d65f49029cf-0 -->Void component creators report failures through [`PFND3D12DDI_SETERROR_CB`](devices-and-capabilities.md#pfnd3d12ddi_seterror_cb). Ordinary PSO creation reports its result through `HRESULT`.<!-- d3d12-review-inline:end:pipeline:PC-errors:0:authored:migration-56dd7d65f49029cf-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1719:modified:edit -->For void component creation calls, `PFND3D12DDI_SETERROR_CB`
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
removal can supersede an otherwise returned creation result.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1719:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-errors:2:authored:migration-c77aaac64650d6ba-0 -->Sizing and destruction have no recoverable allocation error channel.<!-- d3d12-review-inline:end:pipeline:PC-errors:2:authored:migration-c77aaac64650d6ba-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-errors:3:authored:migration-e8cbcb63bc5fc570-0 -->The driver must unwind failed partial initialization. The runtime does not call the matching destroy DDI for an object that was not successfully created.<!-- d3d12-review-inline:end:pipeline:PC-errors:3:authored:migration-e8cbcb63bc5fc570-0 --></ins>

<a id="driver-object-slots"></a>

### Core device slots

| `D3D12DDI_DEVICE_FUNCS_CORE_0119` slot | Signature |
|---|---|
| `pfnCalcPrivateBlendStateSize` | [`PFND3D12DDI_CALCPRIVATEBLENDSTATESIZE_0010`](#ddi-pfnd3d12ddi-calcprivateblendstatesize-0010) |
| `pfnCalcPrivateDepthStencilStateSize` | [`PFND3D12DDI_CALCPRIVATEDEPTHSTENCILSTATESIZE_0095`](#ddi-pfnd3d12ddi-calcprivatedepthstencilstatesize-0095) |
| `pfnCalcPrivateElementLayoutSize` | [`PFND3D12DDI_CALCPRIVATEELEMENTLAYOUTSIZE_0010`](#ddi-pfnd3d12ddi-calcprivateelementlayoutsize-0010) |
| `pfnCalcPrivateGeometryShaderWithStreamOutput` | [`PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026`](#ddi-pfnd3d12ddi-calc-private-geometry-shader-with-stream-output-0026) |
| `pfnCalcPrivateMeshShaderSize` | [`PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026`](#ddi-pfnd3d12ddi-calc-private-shader-size-0026) |
| `pfnCalcPrivatePipelineStateSize` | [`PFND3D12DDI_CALC_PRIVATE_PIPELINE_STATE_SIZE_0119`](#ddi-pfnd3d12ddi-calc-private-pipeline-state-size-0119) |
| `pfnCalcPrivateRasterizerStateSize` | [`PFND3D12DDI_CALCPRIVATERASTERIZERSTATESIZE_0102`](#ddi-pfnd3d12ddi-calcprivaterasterizerstatesize-0102) |
| `pfnCalcPrivateShaderSize` | [`PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026`](#ddi-pfnd3d12ddi-calc-private-shader-size-0026) |
| `pfnCalcPrivateTessellationShaderSize` | [`PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026`](#ddi-pfnd3d12ddi-calc-private-shader-size-0026) |
| `pfnCreateAmplificationShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
| `pfnCreateBlendState` | [`PFND3D12DDI_CREATEBLENDSTATE_0010`](#ddi-pfnd3d12ddi-createblendstate-0010) |
| `pfnCreateComputeShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
| `pfnCreateDepthStencilState` | [`PFND3D12DDI_CREATEDEPTHSTENCILSTATE_0095`](#ddi-pfnd3d12ddi-createdepthstencilstate-0095) |
| `pfnCreateDomainShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
| `pfnCreateElementLayout` | [`PFND3D12DDI_CREATEELEMENTLAYOUT_0010`](#ddi-pfnd3d12ddi-createelementlayout-0010) |
| `pfnCreateGeometryShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
| `pfnCreateGeometryShaderWithStreamOutput` | [`PFND3D12DDI_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026`](#ddi-pfnd3d12ddi-create-geometry-shader-with-stream-output-0026) |
| `pfnCreateHullShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
| `pfnCreateMeshShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
| `pfnCreatePipelineState` | [`PFND3D12DDI_CREATE_PIPELINE_STATE_0119`](#ddi-pfnd3d12ddi-create-pipeline-state-0119) |
| `pfnCreatePixelShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
| `pfnCreateRasterizerState` | [`PFND3D12DDI_CREATERASTERIZERSTATE_0102`](#ddi-pfnd3d12ddi-createrasterizerstate-0102) |
| `pfnCreateVertexShader` | [`PFND3D12DDI_CREATE_SHADER_0026`](#ddi-pfnd3d12ddi-create-shader-0026) |
| `pfnDestroyBlendState` | [`PFND3D12DDI_DESTROYBLENDSTATE`](#ddi-pfnd3d12ddi-destroyblendstate) |
| `pfnDestroyDepthStencilState` | [`PFND3D12DDI_DESTROYDEPTHSTENCILSTATE`](#ddi-pfnd3d12ddi-destroydepthstencilstate) |
| `pfnDestroyElementLayout` | [`PFND3D12DDI_DESTROYELEMENTLAYOUT`](#ddi-pfnd3d12ddi-destroyelementlayout) |
| `pfnDestroyPipelineState` | [`PFND3D12DDI_DESTROY_PIPELINE_STATE`](#ddi-pfnd3d12ddi-destroy-pipeline-state) |
| `pfnDestroyRasterizerState` | [`PFND3D12DDI_DESTROYRASTERIZERSTATE`](#ddi-pfnd3d12ddi-destroyrasterizerstate) |
| `pfnDestroyShader` | [`PFND3D12DDI_DESTROYSHADER`](#ddi-pfnd3d12ddi-destroyshader) |

### Pipeline library references

<ins><!-- d3d12-review-inline:begin:pipeline:PL-pso-library-owner:0:authored:migration-70905f17d66cedd1-0 -->`LibraryReference` identifies the [pipeline library/index association](shader-delivery-and-caching.md#pipeline-library-driver-indices).<!-- d3d12-review-inline:end:pipeline:PL-pso-library-owner:0:authored:migration-70905f17d66cedd1-0 --></ins>

```cpp
typedef struct D3D12DDI_LIBRARY_REFERENCE_0010
{
    D3D12DDI_HPIPELINELIBRARY hLibrary;
    UINT PipelineIndex;
} D3D12DDI_LIBRARY_REFERENCE_0010;
```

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

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2141:modified:edit -->The runtime uses `pfnCalcPrivateTessellationShaderSize` for hull and domain shaders and `pfnCalcPrivateMeshShaderSize` for mesh shaders. For geometry shaders with stream output, it uses `pfnCalcPrivateGeometryShaderWithStreamOutput`. For all other shaders, it uses `pfnCalcPrivateShaderSize`.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2141:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-shader:4:authored:migration-2fce550b32f41c06-0 -->For a geometry shader with stream output, the runtime supplies a nested `CreateShader` description and counts `pOutputStreamDecl` entries and `BufferStridesInBytes` elements independently. The low four bits of `RegisterMask` select the x, y, z and w components of the register identified by `RegisterIndex`. A nonempty capture declaration can use this path without application geometry shader code. With no stream output entries, the runtime uses the ordinary geometry shader size and creation functions. See [Stream output](geometry-shaders-and-stream-output.md#stream-output).<!-- d3d12-review-inline:end:pipeline:PC-arguments-shader:4:authored:migration-2fce550b32f41c06-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-arguments-shader:1:authored:migration-1b989b4458460ccc-0 -->`D3D12DDIARG_SIGNATURE_ENTRY_0012` carries `Stream`. The deprecated union members are layout aliases.<!-- d3d12-review-inline:end:pipeline:PC-arguments-shader:1:authored:migration-1b989b4458460ccc-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2137:modified:edit -->`ShaderCodeHash` identifies the shader for caching.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2137:modified:edit --></ins>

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

### Ordinary PSO arguments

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

<ins><!-- d3d12-review-inline:begin:pipeline:PC-pso:0:authored:migration-57f0fd7f56256d76-0 -->The runtime supplies a null handle for a missing internal component. For stream output capture without an application geometry shader, the runtime can supply a geometry shader handle for the capture operation.<!-- d3d12-review-inline:end:pipeline:PC-pso:0:authored:migration-57f0fd7f56256d76-0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:PC-pso:1:authored:migration-792bdb38aeff0485-0 -->`D3D12DDI_HRTPIPELINESTATE` identifies the runtime object for the permitted [shader cache callbacks](runtime-cache-discovery.md#compiled-value-lookup). It is supplied separately from driver private storage.<!-- d3d12-review-inline:end:pipeline:PC-pso:1:authored:migration-792bdb38aeff0485-0 --></ins>

<a id="driver-creation-entries"></a>

<a id="object-size-creation-and-destruction-ddis"></a>

### Object size DDIs

<a id="ddi-pfnd3d12ddi-calcprivateblendstatesize-0010"></a>

#### PFND3D12DDI_CALCPRIVATEBLENDSTATESIZE_0010

##### Declaration

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEBLENDSTATESIZE_0010 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_BLEND_DESC_0010* pDesc );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2363:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2363:modified:hDevice --></ins>

[`pDesc`](#driver-type-d3d12ddi-blend-desc-0010)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2363:modified:pDesc -->[in] Blend state description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2363:modified:pDesc --></ins>

<a id="ddi-pfnd3d12ddi-calcprivatedepthstencilstatesize-0095"></a>

#### PFND3D12DDI_CALCPRIVATEDEPTHSTENCILSTATESIZE_0095

##### Declaration

```cpp
typedef SIZE_T(APIENTRY* PFND3D12DDI_CALCPRIVATEDEPTHSTENCILSTATESIZE_0095)(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_DEPTH_STENCIL_DESC_0095* pDesc);
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2384:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2384:modified:hDevice --></ins>

[`pDesc`](#driver-type-d3d12ddi-depth-stencil-desc-0095)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2384:modified:pDesc -->[in] Depth/stencil state description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2384:modified:pDesc --></ins>

<a id="ddi-pfnd3d12ddi-calcprivateelementlayoutsize-0010"></a>

#### PFND3D12DDI_CALCPRIVATEELEMENTLAYOUTSIZE_0010

##### Declaration

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALCPRIVATEELEMENTLAYOUTSIZE_0010 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATEELEMENTLAYOUT_0010* pArgs );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2405:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2405:modified:hDevice --></ins>

[`pArgs`](#driver-type-d3d12ddiarg-createelementlayout-0010)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2405:modified:pArgs -->[in] Input layout creation description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2405:modified:pArgs --></ins>

<a id="ddi-pfnd3d12ddi-calcprivaterasterizerstatesize-0102"></a>

#### PFND3D12DDI_CALCPRIVATERASTERIZERSTATESIZE_0102

##### Declaration

```cpp
typedef SIZE_T(APIENTRY* PFND3D12DDI_CALCPRIVATERASTERIZERSTATESIZE_0102)(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_RASTERIZER_DESC_0102* pDesc);
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2426:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2426:modified:hDevice --></ins>

[`pDesc`](#driver-type-d3d12ddi-rasterizer-desc-0102)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2426:modified:pDesc -->[in] Rasterizer state description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2426:modified:pDesc --></ins>

<a id="ddi-pfnd3d12ddi-calc-private-geometry-shader-with-stream-output-0026"></a>

#### PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026

##### Declaration

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026* pArgs );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2447:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2447:modified:hDevice --></ins>

[`pArgs`](#driver-type-d3d12ddiarg-create-geometry-shader-with-stream-output-0026)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2447:modified:pArgs -->[in] Geometry shader and stream output creation description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2447:modified:pArgs --></ins>

<a id="ddi-pfnd3d12ddi-calc-private-shader-size-0026"></a>

#### PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026

##### Declaration

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_SHADER_SIZE_0026 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_SHADER_0026* pArgs );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2488:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2488:modified:hDevice --></ins>

[`pArgs`](#driver-type-d3d12ddiarg-create-shader-0026)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2488:modified:pArgs -->[in] Shader creation description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2488:modified:pArgs --></ins>

<a id="ddi-pfnd3d12ddi-calc-private-pipeline-state-size-0119"></a>

#### PFND3D12DDI_CALC_PRIVATE_PIPELINE_STATE_SIZE_0119

##### Declaration

```cpp
typedef SIZE_T(APIENTRY* PFND3D12DDI_CALC_PRIVATE_PIPELINE_STATE_SIZE_0119)(D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_PIPELINE_STATE_0119* pArgs);
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2467:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2467:modified:hDevice --></ins>

[`pArgs`](#driver-pso-creation)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2467:modified:pArgs -->[in] Pipeline state creation description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2467:modified:pArgs --></ins>

### Object creation DDIs

<a id="ddi-pfnd3d12ddi-createblendstate-0010"></a>

#### PFND3D12DDI_CREATEBLENDSTATE_0010

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CREATEBLENDSTATE_0010 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_BLEND_DESC_0010* pDesc, D3D12DDI_HBLENDSTATE hBlendState );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2509:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2509:modified:hDevice --></ins>

[`pDesc`](#driver-type-d3d12ddi-blend-desc-0010)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2509:modified:pDesc -->[in] Blend state description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2509:modified:pDesc --></ins>

`hBlendState`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2509:modified:hBlendState -->Driver blend state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2509:modified:hBlendState --></ins>

<a id="ddi-pfnd3d12ddi-createdepthstencilstate-0095"></a>

#### PFND3D12DDI_CREATEDEPTHSTENCILSTATE_0095

##### Declaration

```cpp
typedef VOID(APIENTRY* PFND3D12DDI_CREATEDEPTHSTENCILSTATE_0095)(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_DEPTH_STENCIL_DESC_0095* pDesc,
    D3D12DDI_HDEPTHSTENCILSTATE hDepthStencilState);
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2535:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2535:modified:hDevice --></ins>

[`pDesc`](#driver-type-d3d12ddi-depth-stencil-desc-0095)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2535:modified:pDesc -->[in] Depth/stencil state description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2535:modified:pDesc --></ins>

`hDepthStencilState`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2535:modified:hDepthStencilState -->Driver depth/stencil state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2535:modified:hDepthStencilState --></ins>

<a id="ddi-pfnd3d12ddi-createelementlayout-0010"></a>

#### PFND3D12DDI_CREATEELEMENTLAYOUT_0010

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CREATEELEMENTLAYOUT_0010 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATEELEMENTLAYOUT_0010* pArgs, D3D12DDI_HELEMENTLAYOUT hElementLayout );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2560:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2560:modified:hDevice --></ins>

[`pArgs`](#driver-type-d3d12ddiarg-createelementlayout-0010)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2560:modified:pArgs -->[in] Input layout creation description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2560:modified:pArgs --></ins>

`hElementLayout`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2560:modified:hElementLayout -->Driver input layout handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2560:modified:hElementLayout --></ins>

<a id="ddi-pfnd3d12ddi-createrasterizerstate-0102"></a>

#### PFND3D12DDI_CREATERASTERIZERSTATE_0102

##### Declaration

```cpp
typedef VOID(APIENTRY* PFND3D12DDI_CREATERASTERIZERSTATE_0102)(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDI_RASTERIZER_DESC_0102* pDesc, D3D12DDI_HRASTERIZERSTATE hRasterizerState);
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2585:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2585:modified:hDevice --></ins>

[`pDesc`](#driver-type-d3d12ddi-rasterizer-desc-0102)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2585:modified:pDesc -->[in] Rasterizer state description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2585:modified:pDesc --></ins>

`hRasterizerState`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2585:modified:hRasterizerState -->Driver rasterizer state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2585:modified:hRasterizerState --></ins>

<a id="ddi-pfnd3d12ddi-create-geometry-shader-with-stream-output-0026"></a>

#### PFND3D12DDI_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_GEOMETRY_SHADER_WITH_STREAM_OUTPUT_0026* pArgs, D3D12DDI_HSHADER hShader );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2610:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2610:modified:hDevice --></ins>

[`pArgs`](#driver-type-d3d12ddiarg-create-geometry-shader-with-stream-output-0026)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2610:modified:pArgs -->[in] Geometry shader and stream output creation description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2610:modified:pArgs --></ins>

`hShader`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2610:modified:hShader -->Driver shader handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2610:modified:hShader --></ins>

<a id="ddi-pfnd3d12ddi-create-shader-0026"></a>

#### PFND3D12DDI_CREATE_SHADER_0026

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CREATE_SHADER_0026 )(
    D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_SHADER_0026* pArgs, D3D12DDI_HSHADER hShader );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2663:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2663:modified:hDevice --></ins>

[`pArgs`](#driver-type-d3d12ddiarg-create-shader-0026)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2663:modified:pArgs -->[in] Shader creation description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2663:modified:pArgs --></ins>

`hShader`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2663:modified:hShader -->Driver shader handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2663:modified:hShader --></ins>

<a id="ddi-pfnd3d12ddi-create-pipeline-state-0119"></a>

#### PFND3D12DDI_CREATE_PIPELINE_STATE_0119

##### Declaration

```cpp
typedef HRESULT(APIENTRY* PFND3D12DDI_CREATE_PIPELINE_STATE_0119) (D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_PIPELINE_STATE_0119* pArgs, D3D12DDI_HPIPELINESTATE hPipelineState, D3D12DDI_HRTPIPELINESTATE hRTPipelineState);
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2634:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2634:modified:hDevice --></ins>

[`pArgs`](#driver-pso-creation)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2634:modified:pArgs -->[in] Pipeline state creation description.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2634:modified:pArgs --></ins>

`hPipelineState`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2634:modified:hPipelineState -->Driver pipeline state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2634:modified:hPipelineState --></ins>

[`hRTPipelineState`](runtime-cache-discovery.md#compiled-value-lookup)

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2634:modified:hRTPipelineState -->Runtime pipeline state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2634:modified:hRTPipelineState --></ins>

<a id="driver-pso-selection"></a>

### Pipeline state selection

<ins><!-- d3d12-review-inline:begin:pipeline-state:latest-table:0:modified:setpipelinestate -->`D3D12DDI_COMMAND_LIST_FUNCS_3D_0114::pfnSetPipelineState` implements [SetPipelineState](#id3d12graphicscommandlist-setpipelinestate) and uses the [runtime bypass](execution.md#work-command-handles) command list handle.<!-- d3d12-review-inline:end:pipeline-state:latest-table:0:modified:setpipelinestate --></ins>

For drivers, <ins><!-- d3d12-review-inline:begin:pipeline:D-flags:0:modified:source-5628fe04d3b74c29-0-0 -->the dynamic depth bias and strip-cut creation<!-- d3d12-review-inline:end:pipeline:D-flags:0:modified:source-5628fe04d3b74c29-0-0 --></ins> flags are only _hints_ about whether or not state is allowed to be changed. They do not alter the behavior of calls to `pfnSetPipelineState`. When setting the pipeline state, the depth bias state and IB strip cut must be set according to their descriptions in the pipeline state object, regardless of the presence of their corresponding dynamic flags.

Support for dynamic depth bias and index buffer strip cut is implied by, and must be supported on, drivers that report their DDI version to be 0099 or greater.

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

<ins><!-- d3d12-review-inline:begin:pipeline:PS-pso-object-values:0:authored:migration-e0adb61da9bd5879-0 -->`GetDriverPipelineStateHandle` obtains the driver PSO from the API handle's runtime bypass header.<!-- d3d12-review-inline:end:pipeline:PS-pso-object-values:0:authored:migration-e0adb61da9bd5879-0 --></ins> <ins><!-- d3d12-review-inline:begin:pipeline:PS-pso-object-values:1:authored:migration-ab4c0e4e0a6f4837-0 -->The helper requires a non-null `ApiHandle`.<!-- d3d12-review-inline:end:pipeline:PS-pso-object-values:1:authored:migration-ab4c0e4e0a6f4837-0 --></ins>

#### PFND3D12DDI_SET_PIPELINE_STATE_0114

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_SET_PIPELINE_STATE_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, D3D12DDI_API_HPIPELINESTATE hApiPipelineState );
```

##### Parameters

`hApiCommandList`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1670:modified:hApiCommandList -->Runtime API command list handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1670:modified:hApiCommandList --></ins>

`hApiPipelineState`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:1670:modified:hApiPipelineState -->Runtime API pipeline state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:1670:modified:hApiPipelineState --></ins>

### Object destruction DDIs

<a id="ddi-pfnd3d12ddi-destroyblendstate"></a>

#### PFND3D12DDI_DESTROYBLENDSTATE

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYBLENDSTATE )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HBLENDSTATE hBlendState );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2688:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2688:modified:hDevice --></ins>

`hBlendState`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2688:modified:hBlendState -->Driver blend state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2688:modified:hBlendState --></ins>

<a id="ddi-pfnd3d12ddi-destroydepthstencilstate"></a>

#### PFND3D12DDI_DESTROYDEPTHSTENCILSTATE

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYDEPTHSTENCILSTATE )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HDEPTHSTENCILSTATE hDepthStencilState );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2709:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2709:modified:hDevice --></ins>

`hDepthStencilState`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2709:modified:hDepthStencilState -->Driver depth/stencil state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2709:modified:hDepthStencilState --></ins>

<a id="ddi-pfnd3d12ddi-destroyelementlayout"></a>

#### PFND3D12DDI_DESTROYELEMENTLAYOUT

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYELEMENTLAYOUT )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HELEMENTLAYOUT hElementLayout );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2730:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2730:modified:hDevice --></ins>

`hElementLayout`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2730:modified:hElementLayout -->Driver input layout handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2730:modified:hElementLayout --></ins>

<a id="ddi-pfnd3d12ddi-destroyrasterizerstate"></a>

#### PFND3D12DDI_DESTROYRASTERIZERSTATE

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYRASTERIZERSTATE )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HRASTERIZERSTATE hRasterizerState );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2751:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2751:modified:hDevice --></ins>

`hRasterizerState`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2751:modified:hRasterizerState -->Driver rasterizer state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2751:modified:hRasterizerState --></ins>

<a id="ddi-pfnd3d12ddi-destroyshader"></a>

#### PFND3D12DDI_DESTROYSHADER

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROYSHADER )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HSHADER hShader );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2772:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2772:modified:hDevice --></ins>

`hShader`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2772:modified:hShader -->Driver shader handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2772:modified:hShader --></ins>

<a id="ddi-pfnd3d12ddi-destroy-pipeline-state"></a>

#### PFND3D12DDI_DESTROY_PIPELINE_STATE

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_PIPELINE_STATE ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HPIPELINESTATE hPipelineState );
```

##### Parameters

`hDevice`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2792:modified:hDevice -->Driver device receiving the call.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2792:modified:hDevice --></ins>

`hPipelineState`

<ins><!-- d3d12-review-inline:begin:pipeline-state:destination-20261218:2792:modified:hPipelineState -->Driver pipeline state handle.<!-- d3d12-review-inline:end:pipeline-state:destination-20261218:2792:modified:hPipelineState --></ins>
