<a id="counters-queries-predication"></a>

# Counters, queries, and predication

Counters and queries are mechanisms of measuring GPU work done by other commands. Counters are written directly into application memory, while queries need processing before becoming raw application usable values. Predication uses an application-selected 64-bit buffer value to decide whether eligible GPU operations are skipped, which typically comes from a counter or query.

<a id="application-counters"></a>

## Application-managed counters

Prior versions of D3D provided unspecified hardware-specific counters. D3D12 only provides two counters: stream output buffer filled size, and UAV counters, typically used for append/consume structured buffers.

The application is responsible for allocating storage for a 32-bit
quantity called the BufferFilledSize. This contains the number of bytes
of data in the stream output buffer. This storage may be placed in the resource containing the stream output data or in a different resource. This
value is accessed by the GPU in the stream output stage to determine
where to append new vertex data in the buffer. Additionally, this value
is accessed by the GPU to determine when overflow has occurred.

The application is responsible for allocating 32 bits of storage for each
UAV counter. This storage may be placed in the resource containing the UAV
data or in a different resource.

See [filled size storage and append](geometry-shaders-and-stream-output.md#filled-size) and [counter interactions](resource-operations.md#counter-interactions) for initializing, copying and clearing counter storage.

<a id="query-heaps"></a>

## Query heaps and result types

In D3D12, queries are grouped into arrays of queries called a query
heap. A query heap has a type which defines the valid types of queries
that can be used with that heap.

<a id="d3d12_query_heap_type"></a>

### D3D12_QUERY_HEAP_TYPE

```cpp
typedef enum D3D12_QUERY_HEAP_TYPE
{
    D3D12_QUERY_HEAP_TYPE_OCCLUSION                            = 0,
    D3D12_QUERY_HEAP_TYPE_TIMESTAMP                            = 1,
    D3D12_QUERY_HEAP_TYPE_PIPELINE_STATISTICS                  = 2,
    D3D12_QUERY_HEAP_TYPE_SO_STATISTICS                        = 3,
    D3D12_QUERY_HEAP_TYPE_VIDEO_DECODE_STATISTICS              = 4,
    D3D12_QUERY_HEAP_TYPE_COPY_QUEUE_TIMESTAMP                 = 5,
    D3D12_QUERY_HEAP_TYPE_PIPELINE_STATISTICS1                 = 7,
} D3D12_QUERY_HEAP_TYPE;
```

<a id="d3d12_query_heap_desc"></a>

### D3D12_QUERY_HEAP_DESC

```cpp
typedef struct D3D12_QUERY_HEAP_DESC
{
    D3D12_QUERY_HEAP_TYPE Type;
    UINT Count;
    UINT NodeMask;
} D3D12_QUERY_HEAP_DESC;
```

`Type`

Specifies one member of [D3D12_QUERY_HEAP_TYPE](#d3d12_query_heap_type).

`Count`

Specifies the number of queries the heap should contain.

The application must request at least one query.

`NodeMask`

For single GPU operation, set this to zero. If there are multiple GPU nodes, set a bit to identify the node (the device's physical adapter) to which the query heap applies. Each bit in the mask corresponds to a single node. Only 1 bit must be set. Refer to [Multi-adapter systems](devices-and-capabilities.md#identity).

<a id="d3d12_query_type"></a>

### D3D12_QUERY_TYPE

```cpp
typedef enum D3D12_QUERY_TYPE
{
    D3D12_QUERY_TYPE_OCCLUSION                      = 0,
    D3D12_QUERY_TYPE_BINARY_OCCLUSION               = 1,
    D3D12_QUERY_TYPE_TIMESTAMP                      = 2,
    D3D12_QUERY_TYPE_PIPELINE_STATISTICS            = 3,
    D3D12_QUERY_TYPE_SO_STATISTICS_STREAM0          = 4,
    D3D12_QUERY_TYPE_SO_STATISTICS_STREAM1          = 5,
    D3D12_QUERY_TYPE_SO_STATISTICS_STREAM2          = 6,
    D3D12_QUERY_TYPE_SO_STATISTICS_STREAM3          = 7,
    D3D12_QUERY_TYPE_VIDEO_DECODE_STATISTICS        = 8,
    D3D12_QUERY_TYPE_PIPELINE_STATISTICS1           = 10,
} D3D12_QUERY_TYPE;
```

<a id="d3d12_query_heap_flags"></a>

### D3D12_QUERY_HEAP_FLAGS

```cpp
typedef enum D3D12_QUERY_HEAP_FLAGS
{
    D3D12_QUERY_HEAP_FLAG_NONE = 0,
    D3D12_QUERY_HEAP_FLAG_CPU_RESOLVE = 1,

} D3D12_QUERY_HEAP_FLAGS;
```

<a id="cpu-query-flags"></a>
<a id="cpu-flag-and-path-selection"></a>

#### Members

- **D3D12_QUERY_HEAP_FLAG_NONE** - No special flags. The query heap can only be resolved using the [appropriate command list GPU `ResolveQueryData` method](#gpu-resolve-support).

- **D3D12_QUERY_HEAP_FLAG_CPU_RESOLVE** - Enables CPU-based query resolution for this query heap. When this flag is set, applications can use the `ID3D12Device15::ResolveQueryData()` method to resolve query data directly on the CPU timeline after GPU execution completes.

#### Remarks

Query heaps created without the `D3D12_QUERY_HEAP_FLAG_CPU_RESOLVE` flag cannot be used with the `ID3D12Device15::ResolveQueryData()` method and will return `E_INVALIDARG` if attempted. Conversely, heaps created with the CPU resolve flag cannot be used with the Command List resolve API.

<a id="query-support"></a>

### Query issuance and completion

| Query | Heap | Issuing command list types | Completion |
|---|---|---|---|
| `OCCLUSION`, `BINARY_OCCLUSION` | `OCCLUSION` | DIRECT | Begin/End interval |
| `TIMESTAMP` | `TIMESTAMP` | DIRECT, COMPUTE, VIDEO_DECODE, VIDEO_PROCESS, VIDEO_ENCODE | End only |
| `TIMESTAMP` | `COPY_QUEUE_TIMESTAMP` | COPY, with `OPTIONS3.CopyQueueTimestampQueriesSupported` | End only |
| `PIPELINE_STATISTICS` | `PIPELINE_STATISTICS` | DIRECT | Begin/End interval |
| `PIPELINE_STATISTICS1` | `PIPELINE_STATISTICS1` | DIRECT, with `OPTIONS9.MeshShaderPipelineStatsSupported` | Begin/End interval |
| `SO_STATISTICS_STREAM0` through `STREAM3` | `SO_STATISTICS` | DIRECT | Begin/End interval |
| `VIDEO_DECODE_STATISTICS` | `VIDEO_DECODE_STATISTICS` | VIDEO_DECODE | End only; latest decode in the same list |

No query type is supported in BUNDLE recordings.

<a id="result-layout"></a>

### Result layout

| Query | Result per element | Record size |
|---|---|---|
| Occlusion | `UINT64` sample count | 8 bytes |
| Binary occlusion | `UINT64`, exactly 0 or 1 | 8 bytes |
| Timestamp | `UINT64` GPU ticks | 8 bytes |
| Pipeline statistics | `D3D12_QUERY_DATA_PIPELINE_STATISTICS` | 88 bytes |
| Extended pipeline statistics | `D3D12_QUERY_DATA_PIPELINE_STATISTICS1` | 112 bytes |
| Each SO stream | `D3D12_QUERY_DATA_SO_STATISTICS` | 16 bytes |
| Video decode statistics | `D3D12_QUERY_DATA_VIDEO_DECODE_STATISTICS` | 32 bytes, including structure padding |

GPU resolution writes consecutive records beginning at an eight-byte-aligned destination offset. The destination range must contain every record without overflow. CPU resolution requires a correctly sized CPU output range for the same typed records.

<a id="gpu-resolve-support"></a>

### GPU resolution support

| Resolving list type | Permitted query heaps |
|---|---|
| DIRECT | OCCLUSION, TIMESTAMP, PIPELINE_STATISTICS, SO_STATISTICS, PIPELINE_STATISTICS1 |
| COMPUTE | TIMESTAMP |
| COPY | COPY_QUEUE_TIMESTAMP, with copy-timestamp support |
| VIDEO_DECODE | TIMESTAMP, VIDEO_DECODE_STATISTICS |
| VIDEO_PROCESS, VIDEO_ENCODE | TIMESTAMP |

A CPU-resolve heap cannot use this GPU operation.

<a id="query-lifecycle"></a>

## Query lifecycle and access

`BeginQuery` and `EndQuery` require an index within the query heap. For GPU `ResolveQueryData`, the complete range selected by `StartIndex` and `NumQueries` must lie within that heap. The core runtime validates the index/range, query type/heap/list compatibility, buffer destination, eight-byte destination alignment and output bounds. Recording failures follow the [command list error contract](execution.md#close).

Each individual element within a query heap can be start/stopped separately.

### Recording a query

The application selects a query element by its heap and index. For each recorded use, an interval query is **active** after `BeginQuery` and **issued** after the matching `EndQuery`. Both calls must specify the same heap, index and query type. The GPU measures the work between these commands.

The application must end an active query before beginning another interval at the same element. It may keep intervals at different elements active concurrently, and may end them in any order.

The application must record both ends of an interval in the same command list recording. It must end every active query before calling `Close` or changing the protected resource session. An interval cannot continue across `Reset`.

For an end-only query, the application records `EndQuery` to issue the query without a preceding `BeginQuery`. The [query type table](#query-support) identifies which queries use intervals and which use only `EndQuery`.

### Result readiness and reuse

An issued query's result is **ready** when the GPU has completed the work that produces it. Recording `EndQuery` issues the query in the command stream but does not make its result ready on the CPU.

The application may record GPU `ResolveQueryData` after the corresponding `EndQuery` in the same queue's command stream. The GPU orders the resolve after query production. Resolving an uninitialized element or an interval whose `BeginQuery` has no matching `EndQuery` is undefined and may hang or remove the device.

Before calling [CPU `ResolveQueryData`](#cpu-resolvequerydata), the application must wait for the GPU work that produces the result to complete. It must also use [fence synchronization](execution.md#fence-operations) for cross-queue dependencies and before the CPU reads GPU-resolved results.

The application must order query element reuse after any resolution that still needs the previous result. It must keep the query heap and result buffer [alive](execution.md#lifetime) and [resident](resources.md#residency) for their GPU uses.

### Resource access

With legacy resource states, GPU query result destinations require `D3D12_RESOURCE_STATE_COPY_DEST`, and predicate reads require `D3D12_RESOURCE_STATE_PREDICATION`, an alias of `D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT`. Enhanced barriers use the corresponding [COPY_DEST and PREDICATION access scopes](synchronization.md#barrier-access) and [synchronization scopes](synchronization.md#barrier-sync). A GPU resolve destination cannot be in an UPLOAD heap. Opaque query production followed by resolution on the same queue is ordered by the query commands themselves; no application resource barrier on the opaque query heap is required.

<a id="occlusion"></a>

## Occlusion results

The data associated with this Query Type is a UINT64. This value contains the number of samples which passed depth and stencil testing, also known as "visible" samples, for primitives in the measured query interval. If the rendertarget is not multisampled, then the counter naturally is incremented by the number of whole pixels that are "visible". The counter wraps around if it overflows.

For the purposes of calculating visible samples, disabled depth tests or stencil tests should behave as if the samples pass the disabled test. This produces equivalent results as if the test units were enabled with the test function set to "always". In addition, these values should be tabulated as normal even if there are no render targets bound. There are pipeline configurations where the only effective results that are produced from the pipeline is the tabulation of the occlusion counter. This is intentional.

Binary occlusion returns zero if no sample passed and one if any sample passed. Its upper 63 bits are zero.

### Depth/stencil execution mode

When `ForcedSampleCount` is zero, the pixel shader's depth/stencil execution mode determines which samples contribute to the query.

In the [default mode](pixel-shaders.md#default-depth-stencil), the query counts samples that pass depth and stencil testing and survive `SampleMask`, pixel shader output coverage, alpha-to-coverage and pixel shader discard.

With [forced early depth/stencil](pixel-shaders.md#early-depth-stencil), the query counts a sample when it passes the depth/stencil tests before pixel shader execution. Subsequent pixel shader discard and output masking do not change the count.

### Forced sample count

When [`ForcedSampleCount`](rasterization.md#forced-sample-count) is greater than zero, the query counts covered samples in the rasterizer's forced sample pattern, independently of the output sample count. `SampleMask` applies to the output samples, not the forced rasterizer sample pattern. Recall that a depth buffer cannot be used with `ForcedSampleCount` so all rasterized samples implicitly pass the depth and stencil tests.

If `SampleMask`, pixel shader discard, the output coverage mask or alpha-to-coverage suppresses all output samples for a pixel, the implementation may count either zero or the number of covered rasterizer samples for that pixel. Implementations should count zero in this case, for consistency with established implementations.

<a id="pipeline-statistics"></a>

## Pipeline statistics

Pipeline statistics track application work at each pipeline stage throughout GPU execution. The implementation associates the statistics with the graphics context and preserves them across context switches. The application retrieves statistics for a [query interval](#query-lifecycle) through query resolution.

Pipeline statistics account for application work in the same way whether its commands are issued directly or generated by [`ExecuteIndirect`](indirect-execution.md#recording-contexts). Work suppressed by [predication](#predication-operation-matrix) does not contribute to the corresponding counts.

Driver-internal rendering should not contribute to application statistics. For example, a blit implemented by drawing a textured quad should not add two triangles to the reported counts. The implementation must support efficient suspension of statistics collection for such internal work. Statistics collection should not reduce pipeline execution speed.

[Occlusion queries](#occlusion) and [per-stream stream output statistics queries](#stream-output-statistics) also report pipeline statistics, but use their own result layouts rather than `D3D12_QUERY_DATA_PIPELINE_STATISTICS`.

### Common counting rules

Shader invocation counts must fall between the counts obtained with ideal caching, which reuses every reusable shader result, and with no caching, which recomputes results for every use.

A [partial primitive](vertex-processing.md#partial-primitives) has too few vertices to form a complete primitive for the selected topology. For example, a triangle-list draw with five vertices produces one triangle and leaves two vertices in an incomplete primitive. Statistics for partial primitives should lie between the results for eliminating them before input-assembler counting and eliminating them after clipping but before pixel shading.

View instances contribute to graphics pipeline statistics according to the [view instancing tier and the first stage that references `SV_ViewID`](vertex-processing.md#view-instancing-statistics).

<a id="d3d12-query-data-pipeline-statistics"></a>

### D3D12_QUERY_DATA_PIPELINE_STATISTICS

`D3D12_QUERY_DATA_PIPELINE_STATISTICS` contains per-stage counts for the query interval.

```cpp
typedef struct D3D12_QUERY_DATA_PIPELINE_STATISTICS
{
    UINT64 IAVertices;
    UINT64 IAPrimitives;
    UINT64 VSInvocations;
    UINT64 GSInvocations;
    UINT64 GSPrimitives;
    UINT64 CInvocations;
    UINT64 CPrimitives;
    UINT64 PSInvocations;
    UINT64 HSInvocations;
    UINT64 DSInvocations;
    UINT64 CSInvocations;
} D3D12_QUERY_DATA_PIPELINE_STATISTICS;
```

<a id="pipeline-statistics-iavertices"></a>

#### `IAVertices`

Number of vertices read by input assembler.

See the [vertex-count examples](#pipeline-statistics-vertex-count-examples).

<a id="pipeline-statistics-iaprimitives"></a>

#### `IAPrimitives`

Number of primitives read by the input assembler.

See the [vertex-count examples](#pipeline-statistics-vertex-count-examples).

<a id="pipeline-statistics-vsinvocations"></a>

#### `VSInvocations`

Specifies the number of vertex shader invocations.

With respect to IAVertices and VSInvocations, adjacent vertex processing may be optimized out if the GS does not declare the adjacency vertices as inputs to the GS. So, when the GS does not declare adjacent vertices as inputs, IAVertices and VSInvocations may or may not reflect the work implied by the adjacent vertices. If the GS declares adjacent vertices, then the IAVertices should include the adjacent vertices (with no regard to any post-VS caching); and VSInvocations should include the adjacent vertices (along with any effects of post-VS caching).

<a id="pipeline-statistics-vertex-count-examples"></a>

##### Vertex-count examples

The following examples illustrate the interaction between the IAVertices, IAPrimitives, and VSInvocations with respect to Post-VS caching

- Draw Indexed Tri Strip of 4 prims (with all indices the same value): valid IAVertices only 6, valid IAPrimitives only 4, valid VSInvocations 1 - 12.
- Draw Indexed Tri List of 4 prims (with all indices the same value): valid IAVertices only 12, valid IAPrimitives only 4, valid VSInvocations 1 - 12.
- Draw Tri Strip of 4 prims: valid IAVertices only 6, valid IAPrimitives only 4, valid VSInvocations 6 - 12
- Draw Tri List of 4 prims: valid IAVertices only 12, valid IAPrimitives only 4, valid VSInvocations only 12

<a id="pipeline-statistics-gsinvocations"></a>

#### `GSInvocations`

The GSInvocations [Pipeline Statistics counter](#pipeline-statistics) reports the number of primitives input to the GS multiplied by the instance count per primitive. That is, each "instance" counts as a GSInvocation.

Stream output with no bound geometry shader may or may not increment `GSInvocations`.

<a id="pipeline-statistics-gsprimitives"></a>

#### `GSPrimitives`

Specifies the number of geometry shader output primitives.

In typical pipeline configurations, `GSPrimitives` equals `CInvocations`.

<a id="pipeline-statistics-cinvocations"></a>

#### `CInvocations`

For triangle input, the clipper contributes one invocation to `CInvocations` for each triangle it processes.

If [rasterization is disabled](geometry-shaders-and-stream-output.md#so-rasterization) and the pipeline sends primitives only to stream output, `CInvocations` does not increment even though `GSPrimitives` can increment.

<a id="pipeline-statistics-cprimitives"></a>

#### `CPrimitives`

For triangle input, `CPrimitives` counts the resulting triangles: zero if the input triangle is fully clipped, one if it is unchanged or clips to one triangle, and two or more if clipping produces multiple triangles.

Clipping counts depend on the implementation's guard band. For triangles that extend beyond the viewport, permitted counts lie between those for a guard band large enough to contain the triangles and those for a clipping rectangle tightly enclosing the viewport.

<a id="pipeline-statistics-psinvocations"></a>

#### `PSInvocations`

`PSInvocations` counts invocations at the shader's [execution frequency](pixel-shaders.md#invocation). Sample-frequency execution can produce multiple invocations per fine pixel. With [coarse shading](pixel-shaders.md#vrs), one invocation can shade multiple fine pixels.

The value of PSInvocations may include or exclude [helper pixels](pixel-shaders.md#derivative-flow) for 2x2 stamps.

With [forced early depth/stencil](pixel-shaders.md#early-depth-stencil), depth/stencil tests and updates occur before pixel shader execution, including for shaders that access UAVs. Fragments rejected by those tests do not generate non-helper pixel shader invocations, so they contribute no such invocations to `PSInvocations`.

In the [default mode](pixel-shaders.md#default-depth-stencil), implementations may use early depth/stencil rejection when it preserves shader behavior. If early rejection skips an invocation, it contributes nothing to `PSInvocations`. If the shader executes and its output subsequently fails depth/stencil testing, the invocation still counts.

Several shader features constrain that optimization. A default-mode shader that declares UAV access cannot be skipped on the basis of depth/stencil failure. A depth test that uses arbitrary shader-written depth, or a stencil test that uses a [shader-written stencil reference](pixel-shaders.md#stencil-reference), needs the shader's output before making its final decision. [Conservative depth output](pixel-shaders.md#conservative-depth) can still permit early rejection when its declared bound is compatible with the depth comparison.

<a id="pipeline-statistics-hsinvocations"></a>

#### `HSInvocations`

HSInvocations increments once per patch that causes the Hull Shader to run.

<a id="pipeline-statistics-dsinvocations"></a>

#### `DSInvocations`

`DSInvocations` counts each domain shader invocation, including repeated invocations at identical domain coordinates within a patch. For point output topology, the tessellator generates unique points within each patch, and `DSInvocations` equals the number of those points. At thresholds where points merge as tessellation factors decrease, implementations may generate duplicate points with identical U/V coordinates.

<a id="pipeline-statistics-csinvocations"></a>

#### `CSInvocations`

For a compute shader with thread group size `(3,4,5)`, `Dispatch(2,1,1)` increments `CSInvocations` by `3*4*5*2*1*1 = 120`.

Pipeline statistics report invocations of work graph nodes against the corresponding shader type.  So compute-based node shader invocations increment `CSInvocations`.

<a id="mesh-statistics"></a>

### Mesh and amplification statistics

In order to track the number of invocations of Mesh Shaders and Amplification shaders in a given program, as well as the number of primitives output by a mesh shader,
applications can use the Pipeline Statistics feature.

```cpp
typedef struct D3D12_QUERY_DATA_PIPELINE_STATISTICS1
{
    UINT64 IAVertices;
    UINT64 IAPrimitives;
    UINT64 VSInvocations;
    UINT64 GSInvocations;
    UINT64 GSPrimitives;
    UINT64 CInvocations;
    UINT64 CPrimitives;
    UINT64 PSInvocations;
    UINT64 HSInvocations;
    UINT64 DSInvocations;
    UINT64 CSInvocations;
    UINT64 ASInvocations;
    UINT64 MSInvocations;
    UINT64 MSPrimitives;
} D3D12_QUERY_DATA_PIPELINE_STATISTICS1;
```

<a id="msprimitives-and-view-instancing"></a>

`D3D12_QUERY_HEAP_TYPE_PIPELINE_STATISTICS1` and `D3D12_QUERY_TYPE_PIPELINE_STATISTICS1` select this result. `ASInvocations` and `MSInvocations` count individual shader thread invocations, not thread groups, similar to `CSInvocations`. `MSPrimitives` counts mesh output primitives. See [view-instance counting](vertex-processing.md#view-instancing-statistics) and [culled primitive counting](#culled-primitives). Creating this statistics heap requires `OPTIONS9.MeshShaderPipelineStatsSupported`. The remaining fields have the same meanings as in `D3D12_QUERY_DATA_PIPELINE_STATISTICS`.

<a id="culled-primitives"></a>

#### Culled primitives and MSPrimitives

<a id="d3d12_tri_state"></a>

##### D3D12_TRI_STATE

```cpp
typedef enum D3D12_TRI_STATE {
    D3D12_TRI_STATE_UNKNOWN = -1,
    D3D12_TRI_STATE_FALSE = 0,
    D3D12_TRI_STATE_TRUE = 1,
} D3D12_TRI_STATE;
```

Culled primitives might or might not be included in MSPrimitives, depending on the GPU implementation.

Applications can find out whether the GPU implementation includes culled primitives in the MSPrimitives count, using a queryable capability called MSPrimitivesPipelineStatisticIncludesCulledPrimitives.

If the capability value is FALSE, then culled primitives are not included in the MSPrimitives count.

If the capability value is TRUE, then culled primitives are included in the MSPrimitives count.

If the capability value is UNKNOWN, then the culled primitives might or might not be included in the count.

> ### Remark
>
> At the DDI level, drivers do not return UNKNOWN. At the application level, a capability value of UNKNOWN
> may be returned if the capability can not be queried from the driver. This could be relevant when, for example,
> using a driver which supports the mesh shader feature but has not been updated to support the 0086 DDI
> version.

<a id="stream-output-statistics"></a>

## Stream output statistics

`D3D12_QUERY_DATA_SO_STATISTICS` contains statistics for monitoring the amount of data streamed out to the given Stream at the [Stream Output](geometry-shaders-and-stream-output.md#stream-output) stage of the Pipeline. Only complete primitives (e.g. points, lines or triangles) are Streamed Out, as counted by these stats. Should the primitive type change (e.g. lines to triangles), the counting is not adjusted in any way; the count is always total primitives, regardless of type.

```cpp
typedef struct D3D12_QUERY_DATA_SO_STATISTICS
{
    UINT64 NumPrimitivesWritten;
    UINT64 PrimitivesStorageNeeded;
} D3D12_QUERY_DATA_SO_STATISTICS;
```

`NumPrimitivesWritten`

The number of primitives (that is, points, lines, and triangles) that were actually written to the stream output resource.

`PrimitivesStorageNeeded`

If the stream output resource is large enough, then *PrimitivesStorageNeeded* represents the total number of primitives written to the stream output resource. Otherwise, it represents the total number of primitives that *would* have been written to the stream output resource had there been enough space for them all.

`D3D12_QUERY_TYPE_SO_STATISTICS_STREAM0` through `D3D12_QUERY_TYPE_SO_STATISTICS_STREAM3` select per-stream statistics from a `D3D12_QUERY_HEAP_TYPE_SO_STATISTICS` heap.

These counters measure complete primitives per stream, not filled size bytes. A comparison of the two interval results can detect insufficient storage. See [overflow and statistics](geometry-shaders-and-stream-output.md#overflow-and-statistics) for more details about stream output.

<a id="video-decode-statistics"></a>

## Video decode statistics

```cpp
typedef struct D3D12_QUERY_DATA_VIDEO_DECODE_STATISTICS
{
    UINT64 Status;                      // see D3D12_VIDEO_DECODE_STATUS
    UINT64 NumMacroblocksAffected;
    DXGI_RATIONAL FrameRate;
    UINT BitRate;
} D3D12_QUERY_DATA_VIDEO_DECODE_STATISTICS;
```

<a id="d3d12-video-decode-status"></a>

```cpp
typedef enum D3D12_VIDEO_DECODE_STATUS
{
    D3D12_VIDEO_DECODE_STATUS_OK = 0,
    D3D12_VIDEO_DECODE_STATUS_CONTINUE = 1,
    D3D12_VIDEO_DECODE_STATUS_CONTINUE_SKIP_DISPLAY = 2,
    D3D12_VIDEO_DECODE_STATUS_RESTART = 3,
    D3D12_VIDEO_DECODE_STATUS_RATE_EXCEEDED = 4,
} D3D12_VIDEO_DECODE_STATUS;
```

`Status`

A member of the [D3D12_VIDEO_DECODE_STATUS](#d3d12-video-decode-status) enumeration indicating the video decoding status.

`NumMacroblocksAffected`

If **Status** is not 0, this member contains the accelerator's estimate of the number of super-blocks in the decoded frame that were adversely affected by the reported problem. If the accelerator does not provide an estimate, the value is **D3D12\_VIDEO\_DECODE\_MACROBLOCKS\_AFFECTED\_UNKNOWN** (0xFFFFFFFFFFFFFFFF).

`FrameRate`

The decode frame rate.

`BitRate`

When the **Status** returned is [D3D12_VIDEO_DECODE_STATUS_RATE_EXCEEDED](#d3d12-video-decode-status), this field reports the bitrate that would succeed. This value may be used to recreate the decoder and try again. A value of zero here is valid to indicate that the worst case bit rate should be assumed.

For all other **Status** values, **BitRate** is set to zero.

Use this query type to determine if a video was successfully decoded. If decoding fails due to insufficient BitRate or FrameRate parameters set during creation of the decode heap, then the status field of the query is set to [D3D12_VIDEO_DECODE_STATUS_RATE_EXCEEDED](#d3d12-video-decode-status) and the query also contains new BitRate and FrameRate values that would succeed. This query type can only be performed on video decode command lists [(D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE)](execution.md#command-list-types). This query type does not use [ID3D12VideoDecodeCommandList::BeginQuery](#videodecode-beginquery), only [ID3D12VideoDecodeCommandList::EndQuery](#videodecode-endquery). Statistics are recorded only for the most recent [ID3D12VideoDecodeCommandList::DecodeFrame](video-decode.md#decode-frame) call in the same command list. Decode status structures are defined by the codec specification.

<a id="query-apis"></a>

## Query creation and GPU operations

<a id="createqueryheap"></a>

### ID3D12Device::CreateQueryHeap

#### Declaration

```cpp
HRESULT CreateQueryHeap(
    const D3D12_QUERY_HEAP_DESC* pDesc,
    REFIID riid,
    void** ppvHeap
    );
```

#### Behavior

Creates a query heap. A query heap contains an array of queries.

#### Parameters

[`pDesc`](#d3d12_query_heap_desc)

[in] Specifies the query heap in a [D3D12_QUERY_HEAP_DESC](#d3d12_query_heap_desc) structure.

`riid`

Identifies the requested query heap interface.

`ppvHeap`

[out, optional] Specifies a pointer to the heap, that will be returned on successful completion of the method. *ppvHeap* can be NULL, to enable capability testing. When *ppvHeap* is NULL, no object will be created and S\_FALSE will be returned when *pDesc* is valid.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="createqueryheap1"></a>

### ID3D12Device15::CreateQueryHeap1

#### Declaration

```cpp
HRESULT CreateQueryHeap1(
    const D3D12_QUERY_HEAP_DESC* pDesc,
    D3D12_QUERY_HEAP_FLAGS Flags,
    REFIID riid,
    void** ppvHeap);
```

#### Behavior

Creates a query heap with flags.

#### Parameters

[`pDesc`](#d3d12_query_heap_desc)

Supplies Type, Count and NodeMask.

[`Flags`](#d3d12_query_heap_flags)

`D3D12_QUERY_HEAP_FLAG_NONE` for ordinary GPU resolution or `D3D12_QUERY_HEAP_FLAG_CPU_RESOLVE` for CPU resolution.

`riid`

Identifies the requested heap interface.

`ppvHeap`

Receives the created object. As with CreateQueryHeap, a null `ppvHeap` requests validation without returning an object.

#### Return values

Successful object creation returns `S_OK`; successful null output validation returns `S_FALSE`. Invalid parameters return `E_INVALIDARG`, with allocation and device errors reported by the standard HRESULT contract.

<a id="graphics-beginquery"></a>

### ID3D12GraphicsCommandList::BeginQuery

#### Declaration

```cpp
void BeginQuery(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT Index
    );
```

#### Behavior

Starts a query running.

#### Parameters

[`pQueryHeap`](#query-heaps)

[in] Specifies the [ID3D12QueryHeap](#query-heaps) containing the query.

[`Type`](#d3d12_query_type)

[in] Specifies one member of [D3D12_QUERY_TYPE](#d3d12_query_type).

`Index`

[in] Specifies the index of the query within the query heap.

#### Return values

None

<a id="graphics-endquery"></a>

### ID3D12GraphicsCommandList::EndQuery

#### Declaration

```cpp
void EndQuery(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT Index
    );
```

#### Behavior

Completes an interval query or performs an End-only query according to `Type`.

#### Parameters

[`pQueryHeap`](#query-heaps)

[in] Specifies the [ID3D12QueryHeap](#query-heaps) containing the query.

[`Type`](#d3d12_query_type)

[in] Specifies one member of [D3D12_QUERY_TYPE](#d3d12_query_type).

`Index`

[in] Specifies the index of the query in the query heap.

#### Return values

None

<a id="graphics-resolvequerydata"></a>

### ID3D12GraphicsCommandList::ResolveQueryData

#### Declaration

```cpp
void ResolveQueryData(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT StartIndex,
    UINT NumQueries,
    ID3D12Resource* pDestinationBuffer,
    UINT64 AlignedDestinationBufferOffset
    );
```

#### Behavior

Extracts data from a query.

#### Parameters

[`pQueryHeap`](#query-heaps)

[in] Specifies the [ID3D12QueryHeap](#query-heaps) containing the queries to resolve.

[`Type`](#d3d12_query_type)

[in] Specifies the type of query, one member of [D3D12_QUERY_TYPE](#d3d12_query_type).

`StartIndex`

[in] Specifies an index of the first query to resolve.

`NumQueries`

[in] Specifies the number of queries to resolve.

[`pDestinationBuffer`](resources.md#resource-storage)

[in] Specifies an [ID3D12Resource](resources.md#resource-storage) destination buffer, which must be in the state [D3D12_RESOURCE_STATE_COPY_DEST](synchronization.md#d3d12-resource-states).

`AlignedDestinationBufferOffset`

[in] Specifies an alignment offset into the destination buffer. Must be a multiple of 8 bytes.

#### Return values

None

<a id="videodecode-beginquery"></a>

### ID3D12VideoDecodeCommandList::BeginQuery

#### Declaration

```cpp
void BeginQuery(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT Index
    );
```

#### Behavior

No query type supported on video command lists uses this method.

#### Parameters

`pQueryHeap`

A pointer to an [ID3D12QueryHeap](#query-heaps) specifying the storage for this query.

`Type`

A member of the [D3D12_QUERY_TYPE](#d3d12_query_type) enumeration specifying the type of the query.

`Index`

The index of the query within the query heap.

#### Return values

None

<a id="videodecode-endquery"></a>

### ID3D12VideoDecodeCommandList::EndQuery

#### Declaration

```cpp
void EndQuery(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT Index
    );
```

#### Behavior

Performs an End-only query according to `Type`.

#### Parameters

`pQueryHeap`

A pointer to an [ID3D12QueryHeap](#query-heaps) specifying the storage for this query.

`Type`

A member of the [D3D12_QUERY_TYPE](#d3d12_query_type) enumeration specifying the type of the query.

`Index`

The index of the query within the query heap.

#### Return values

None

#### Constraints

Decode statistics samples only the latest decode operation in this same command list, not an interval.

<a id="videodecode-resolvequerydata"></a>

### ID3D12VideoDecodeCommandList::ResolveQueryData

#### Declaration

```cpp
void ResolveQueryData(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT StartIndex,
    UINT NumQueries,
    ID3D12Resource* pDestinationBuffer,
    UINT64 AlignedDestinationBufferOffset
    );
```

#### Behavior

Extracts data from a query.

#### Parameters

`pQueryHeap`

A pointer to an [ID3D12QueryHeap](#query-heaps) specifying the storage containing the queries to resolve.

`Type`

A member of the [D3D12_QUERY_TYPE](#d3d12_query_type) enumeration specifying the type of the query.

`StartIndex`

The index of the first query to resolve.

`NumQueries`

The number of queries to resolve.

`pDestinationBuffer`

A pointer to an [ID3D12Resource](resources.md#resource-storage) representing the destination buffer. The resource must be in the state [D3D12_RESOURCE_STATE_COPY_DEST](synchronization.md#d3d12-resource-states).

`AlignedDestinationBufferOffset`

The alignment offset into the destination buffer. This must be a multiple of 8 bytes.

#### Return values

None

<a id="videoprocess-beginquery"></a>

### ID3D12VideoProcessCommandList::BeginQuery

#### Declaration

```cpp
void BeginQuery(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT Index
    );
```

#### Behavior

No query type supported on video command lists uses this method.

#### Parameters

`pQueryHeap`

A pointer to an [ID3D12QueryHeap](#query-heaps) specifying the storage for this query.

`Type`

A member of the [D3D12_QUERY_TYPE](#d3d12_query_type) enumeration specifying the type of the query.

`Index`

The index of the query within the query heap.

#### Return values

None

<a id="videoprocess-endquery"></a>

### ID3D12VideoProcessCommandList::EndQuery

#### Declaration

```cpp
void EndQuery(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT Index
    );
```

#### Behavior

Performs an End-only query according to `Type`.

#### Parameters

`pQueryHeap`

A pointer to an [ID3D12QueryHeap](#query-heaps) specifying the storage for this query.

`Type`

A member of the [D3D12_QUERY_TYPE](#d3d12_query_type) enumeration specifying the type of the query.

`Index`

The index of the query within the query heap.

#### Return values

None

<a id="videoprocess-resolvequerydata"></a>

### ID3D12VideoProcessCommandList::ResolveQueryData

#### Declaration

```cpp
void ResolveQueryData(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT StartIndex,
    UINT NumQueries,
    ID3D12Resource* pDestinationBuffer,
    UINT64 AlignedDestinationBufferOffset
    );
```

#### Behavior

Extracts data from a query.

#### Parameters

`pQueryHeap`

A pointer to an [ID3D12QueryHeap](#query-heaps) specifying the storage containing the queries to resolve.

`Type`

A member of the [D3D12_QUERY_TYPE](#d3d12_query_type) enumeration specifying the type of the query.

`StartIndex`

The index of the first query to resolve.

`NumQueries`

The number of queries to resolve.

`pDestinationBuffer`

A pointer to an [ID3D12Resource](resources.md#resource-storage) representing the destination buffer. The resource must be in the state [D3D12_RESOURCE_STATE_COPY_DEST](synchronization.md#d3d12-resource-states).

`AlignedDestinationBufferOffset`

The alignment offset into the destination buffer. This must be a multiple of 8 bytes.

#### Return values

None

<a id="videoencode-beginquery"></a>

### ID3D12VideoEncodeCommandList::BeginQuery

#### Declaration

```cpp
void BeginQuery(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT Index
    );
```

#### Behavior

No query type supported on video command lists uses this method.

#### Parameters

`pQueryHeap`

A pointer to an [ID3D12QueryHeap](#query-heaps) specifying the storage for this query.

`Type`

A member of the [D3D12_QUERY_TYPE](#d3d12_query_type) enumeration specifying the type of the query.

`Index`

The index of the query within the query heap.

#### Return values

None

<a id="videoencode-endquery"></a>

### ID3D12VideoEncodeCommandList::EndQuery

#### Declaration

```cpp
void EndQuery(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT Index
    );
```

#### Behavior

Performs an End-only query according to `Type`.

#### Parameters

`pQueryHeap`

A pointer to an [ID3D12QueryHeap](#query-heaps) specifying the storage for this query.

`Type`

A member of the [D3D12_QUERY_TYPE](#d3d12_query_type) enumeration specifying the type of the query.

`Index`

The index of the query within the query heap.

#### Return values

None

<a id="videoencode-resolvequerydata"></a>

### ID3D12VideoEncodeCommandList::ResolveQueryData

#### Declaration

```cpp
void ResolveQueryData(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT StartIndex,
    UINT NumQueries,
    ID3D12Resource* pDestinationBuffer,
    UINT64 AlignedDestinationBufferOffset
    );
```

#### Behavior

Extracts data from a query.

#### Parameters

`pQueryHeap`

A pointer to an [ID3D12QueryHeap](#query-heaps) specifying the storage containing the queries to resolve.

`Type`

A member of the [D3D12_QUERY_TYPE](#d3d12_query_type) enumeration specifying the type of the query.

`StartIndex`

The index of the first query to resolve.

`NumQueries`

The number of queries to resolve.

`pDestinationBuffer`

A pointer to an [ID3D12Resource](resources.md#resource-storage) representing the destination buffer. The resource must be in the state [D3D12_RESOURCE_STATE_COPY_DEST](synchronization.md#d3d12-resource-states).

`AlignedDestinationBufferOffset`

The alignment offset into the destination buffer. This must be a multiple of 8 bytes.

#### Return values

None

<a id="ddi-cpu-resolution"></a>
<a id="cpu-resolution"></a>

## CPU timeline query resolution

<a id="cpu-resolvequerydata"></a>

### ID3D12Device15::ResolveQueryData

#### Declaration

```cpp
HRESULT ResolveQueryData(
    ID3D12QueryHeap* pQueryHeap,
    D3D12_QUERY_TYPE Type,
    UINT StartIndex,
    UINT NumQueries,
    void* pResolvedQueryData);
```

#### Behavior

Resolves the selected completed query records into CPU memory on the CPU timeline.

#### Parameters

[`pQueryHeap`](#query-heaps)

Identifies a heap created with `D3D12_QUERY_HEAP_FLAG_CPU_RESOLVE`.

[`Type`](#d3d12_query_type)

Selects compatible result records.

`StartIndex`

Selects the first query in the consecutive query range.

`NumQueries`

The nonzero number of queries in the range. The range must fit within the query heap.

`pResolvedQueryData`

Receives the [typed records](#result-layout). The output must be non-null and correctly sized for the selected range.

#### Return values

`S_OK` reports successful resolution. Invalid parameters return `E_INVALIDARG`.

#### Constraints

This method resolves query data on the CPU timeline. Any required post-processing of the raw query data generated on the GPU timeline is performed on the CPU immediately by the runtime and/or driver before this method returns.

**This method does not block on the GPU and performs no implicit synchronization.** It does not wait for, flush, or otherwise track the GPU work that writes the queries being resolved. The runtime associates no implicit fence with the query heap and does not track which queue(s) may write to it.

It is the **application's responsibility** to ensure that all GPU work which writes the queries in the range `[StartIndex, StartIndex + NumQueries)` has completed execution on the GPU *before* calling this method — for example, by waiting on an `ID3D12Fence` that the application signals on the command queue after submitting the command list(s) containing the corresponding `EndQuery` operations. If this method is called before that GPU work has completed, the data written to `pResolvedQueryData` is undefined.

Note that this differs from the GPU-timeline `ID3D12GraphicsCommandList::ResolveQueryData`. On the GPU timeline, a resolve recorded after the corresponding `EndQuery` is implicitly ordered after it within the same command queue — no application synchronization or resource barrier is required between the query and the resolve (for example, `BeginQuery` → `EndQuery` → `ResolveQueryData` recorded in order is well-defined as-is). The CPU-timeline resolve performed by this method is **not** implicitly ordered against the GPU work that writes the queries; the application must perform the explicit CPU/GPU synchronization described above (for example, waiting on a fence) before calling it.

For drivers or hardware that do not support native CPU-based query resolution, the D3D12 runtime provides transparent fallback behavior to ensure the feature works universally across all D3D12-capable hardware.

#### Fallback mechanism

When a query heap is created with the `D3D12_QUERY_HEAP_FLAG_CPU_RESOLVE` flag on hardware or drivers that lack native support:

1. **Automatic GPU Resolution Injection**: The runtime automatically injects GPU-based `ResolveQueryData` operations into command lists at `Close()` time for any query heaps that have been used and marked for CPU resolution.

2. **Internal Buffer Management**: The runtime creates and manages internal GPU-visible destination buffers to store the resolved query results. These buffers are sized appropriately for the query types and counts used.

3. **Transparent Operation**: Applications using `ID3D12Device15::ResolveQueryData()` are unaware of the fallback - the method behaves identically whether using native support or runtime emulation.

<a id="timestamps"></a>

## Queue timestamps and clock calibration

<a id="timestamp-query-timing"></a>

### Timestamp queries, units and clock domains

A timestamp is sampled by the GPU at the moment that the GPU is finished with all of the preceding workload. That means that timestamp queries are a bottom-of-pipe (BOP) operation in D3D12.

Note that GPU and CPU timestamp counters are not necessarily directly related to the clock speed of these processors, but instead work from timestamp ticks.

#### Idle clock qualification.

GPU timestamp clocks can stop ticking on some hardware when the GPU is idle, so the correlation can drift. To prevent this, call [**ID3D12Device::SetStablePowerState**](#setstablepowerstate) during development (requires Developer Mode enabled).

Timestamp frequencies do not change, even if other clock frequencies
on the GPU change.

A timestamp is a 64-bit tick value with unspecified origin. Differences quantify elapsed GPU clock ticks within the supported comparison domain: divide by the corresponding queue frequency for seconds using floating-point arithmetic. CPU calibration values are QueryPerformanceCounter ticks and use that counter's frequency, not the GPU queue frequency. A timestamp is not a fence signal and does not by itself establish CPU visibility or resource synchronization.

Pre-emption can interleave unrelated GPU work between two timestamp samples, even when both queries are recorded in the same command list. The timestamp interval can therefore include time spent on that work, not just execution of the commands between the queries. Comparisons must account for GPU idle intervals and clock domain/calibration behavior. Do not compare raw ticks from different queue clock domains as if they necessarily had a common origin and frequency.

<a id="gettimestampfrequency"></a>

### ID3D12CommandQueue::GetTimestampFrequency

#### Declaration

```cpp
HRESULT GetTimestampFrequency(
    UINT64* pFrequency
    );
```

#### Behavior

This method is used to determine the rate at which the GPU timestamp counter increments.

#### Parameters

`pFrequency`

[out] The GPU timestamp counter frequency (in ticks/second).

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Constraints

Queues that do not support timestamps return `E_FAIL`.

<a id="getclockcalibration"></a>

### ID3D12CommandQueue::GetClockCalibration

#### Declaration

```cpp
HRESULT GetClockCalibration(
    UINT64* pGpuTimestamp,
    UINT64* pCpuTimestamp
    );
```

#### Behavior

This method samples the GPU timestamp counter for a given command queue and samples the CPU counter via `QueryPerformanceCounter` at nearly the same time.

#### Parameters

`pGpuTimestamp`

[out] The value of the GPU timestamp counter.

`pCpuTimestamp`

[out] The value of the CPU timestamp counter.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Constraints

This API fails (returning E\_FAIL) if the specified command queue does not support timestamps (see the table in [Query issuance and completion](#query-support)).

<a id="setstablepowerstate"></a>

### ID3D12Device::SetStablePowerState

#### Declaration

```cpp
HRESULT SetStablePowerState(BOOL Enable);
```

#### Behavior

A development-time aid for certain types of profiling and experimental prototyping.

#### Parameters

`Enable`

Specifies a BOOL that turns the stable power state on or off.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Constraints

This method is only useful during the development of applications. It enables developers to profile GPU usage of multiple algorithms without experiencing artifacts from [dynamic frequency scaling](https://en.wikipedia.org/wiki/Dynamic_frequency_scaling).

Do not call this method in normal execution for a shipped application. This method only works while the machine is in [developer mode](https://learn.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development). If developer mode is not enabled, then device removal will occur.

A stable power state typically fixes GPU clock rates at a slower setting that is significantly lower than that experienced by users under normal application load. This reduction in clock rate affects the entire system. Slow clock rates are required to ensure processors don’t exhaust power, current, and thermal limits. Normal usage scenarios commonly leverage a processor's ability to dynamically over-clock. Any conclusions made by comparing two designs under a stable power state should be double-checked with supporting results from real usage scenarios.

<a id="predication"></a>

## Predication

Predication is decoupled from queries. Predication can be set based on
the value of 64-bits within a buffer.

<a id="d3d12-predication-op"></a>

```cpp
typedef enum D3D12_PREDICATION_OP
{
    D3D12_PREDICATION_OP_EQUAL_ZERO     = 0,
    D3D12_PREDICATION_OP_NOT_EQUAL_ZERO = 1,
} D3D12_PREDICATION_OP;
```

| Operation | Sampled 64-bit value | Eligible work |
|---|---|---|
| `EQUAL_ZERO` | Zero | SKIP |
| `EQUAL_ZERO` | Nonzero | EXECUTE |
| `NOT_EQUAL_ZERO` | Zero | EXECUTE |
| `NOT_EQUAL_ZERO` | Nonzero | SKIP |

These names select the condition for suppressing work, not a condition for executing it. A null predicate buffer disables predication. The GPU samples the selected value when SetPredication executes; recording does not read it, and subsequent writes do not retroactively change that sampled predicate.

Predication state changes themselves are not suppressed by the old predicate.

<a id="predicate-state"></a>

### Predicate state, access and protected resources

DIRECT, COMPUTE and video command lists support `SetPredication`. COPY and BUNDLE command lists do not. Direct/compute/video recordings begin with predication disabled. Reset/ClearState restore disabled state. Bundles inherit the direct list predicate but cannot set it. Executing the bundle is not itself skipped, and its state changes still occur. See [command list state](command-list-state.md#queries) for graphics initialization, reset and bundle boundaries.

When `pBuffer` is null, `AlignedBufferOffset` must be zero and `Operation` must be `D3D12_PREDICATION_OP_EQUAL_ZERO`. A non-null predicate source is an unprotected buffer with an eight-byte-aligned, in-bounds eight-byte range. All 64 bits participate. Writing the predicate value and sampling it require [resource access synchronization](synchronization.md#barrier-access). The application must keep the predicate buffer alive and resident through execution. Commands subject to predication must be valid and receive the same recording validation as other commands. Predication is not supported with operations on [protected resources](../ProtectedResources.md#predication-not-supported).

<a id="graphics-setpredication"></a>

### ID3D12GraphicsCommandList::SetPredication

#### Declaration

```cpp
void SetPredication(
    ID3D12Resource* pBuffer,
    UINT64 AlignedBufferOffset,
    D3D12_PREDICATION_OP Operation
    );
```

#### Behavior

Sets a rendering predicate.

#### Parameters

[`pBuffer`](resources.md#resource-storage)

[in, optional] The buffer, as an [ID3D12Resource](resources.md#resource-storage), which must be in the [**D3D12\_RESOURCE\_STATE\_PREDICATION**](synchronization.md#d3d12-resource-states) or [**D3D12\_RESOURCE\_STATE\_INDIRECT\_ARGUMENT**](synchronization.md#d3d12-resource-states) state (both values are identical, and provided as aliases for clarity), or **NULL** to disable predication.

`AlignedBufferOffset`

[in] The aligned buffer offset, as a UINT64.

[`Operation`](#d3d12-predication-op)

[in] Specifies a [D3D12_PREDICATION_OP](#d3d12-predication-op), such as D3D12\_PREDICATION\_OP\_EQUAL\_ZERO or D3D12\_PREDICATION\_OP\_NOT\_EQUAL\_ZERO.

#### Return values

None

<a id="videodecode-setpredication"></a>

### ID3D12VideoDecodeCommandList::SetPredication

#### Declaration

```cpp
void SetPredication(
    ID3D12Resource* pBuffer,
    UINT64 AlignedBufferOffset,
    D3D12_PREDICATION_OP Operation
    );
```

#### Behavior

Specifies that subsequent commands should not be performed if the predicate value passes the specified operation.

#### Parameters

`pBuffer`

A pointer to an [ID3D12Resource](resources.md#resource-storage) representing the buffer from which to read the 64-bit predication value.

`AlignedBufferOffset`

The UINT64-aligned buffer offset.

`Operation`

A member of the [D3D12_PREDICATION_OP](#d3d12-predication-op) enumeration specifying the predicate operation.

#### Return values

None

<a id="videoprocess-setpredication"></a>

### ID3D12VideoProcessCommandList::SetPredication

#### Declaration

```cpp
void SetPredication(
    ID3D12Resource* pBuffer,
    UINT64 AlignedBufferOffset,
    D3D12_PREDICATION_OP Operation
    );
```

#### Behavior

Specifies that subsequent commands should not be performed if the predicate value passes the specified operation.

#### Parameters

`pBuffer`

A pointer to an [ID3D12Resource](resources.md#resource-storage) representing the buffer from which to read the 64-bit predication value.

`AlignedBufferOffset`

The UINT64-aligned buffer offset.

`Operation`

A member of the [D3D12_PREDICATION_OP](#d3d12-predication-op) enumeration specifying the predicate operation.

#### Return values

None

<a id="videoencode-setpredication"></a>

### ID3D12VideoEncodeCommandList::SetPredication

#### Declaration

```cpp
void SetPredication(
    ID3D12Resource* pBuffer,
    UINT64 AlignedBufferOffset,
    D3D12_PREDICATION_OP Operation
    );
```

#### Behavior

Specifies that subsequent commands should not be performed if the predicate value passes the specified operation.

#### Parameters

`pBuffer`

A pointer to an [ID3D12Resource](resources.md#resource-storage) representing the buffer from which to read the 64-bit predication value.

`AlignedBufferOffset`

The UINT64-aligned buffer offset.

`Operation`

A member of the [D3D12_PREDICATION_OP](#d3d12-predication-op) enumeration specifying the predicate operation.

#### Return values

None

<a id="predication-operation-matrix"></a>

### Operation matrix

A predicated method's work is skipped when the sampled predicate selects SKIP. An unpredicated method is not skipped by the predicate. A wrapper method is not skipped as a whole. Its qualification identifies how the work it contains or generates interacts with the predicate. For a conditional method, the selected algorithm or extension defines the predicate behavior. An unsupported method has no supported use on its command list type.

| Declaring method | Predicate effect | Qualification |
|---|---|---|
| [`ID3D12CommandListFenceBarriers::SignalBarrier`](fence-barriers.md#signal-barrier) | unpredicated | On the independently supported list types. |
| [`ID3D12CommandListFenceBarriers::WaitBarrier`](fence-barriers.md#wait-barrier) | unpredicated | On the independently supported list types. |
| [`ID3D12GraphicsCommandList10::DispatchGraph`](work-graphs.md#dispatchgraph) | predicated | DIRECT/COMPUTE; not BUNDLE. |
| [`ID3D12GraphicsCommandList10::SetProgram`](state-objects.md#setprogram) | unpredicated | Program selection and optional work graph backing memory initialization. |
| [`ID3D12GraphicsCommandList1::AtomicCopyBufferUINT`](resource-operations.md#id3d12graphicscommandlist1-atomiccopybufferuint) | predicated | Predication applies on DIRECT/COMPUTE. COPY does not support predicate selection. |
| [`ID3D12GraphicsCommandList1::AtomicCopyBufferUINT64`](resource-operations.md#id3d12graphicscommandlist1-atomiccopybufferuint64) | predicated | Predication applies on DIRECT/COMPUTE. COPY does not support predicate selection. |
| [`ID3D12GraphicsCommandList1::ResolveSubresourceRegion`](resource-operations.md#resolvesubresourceregion) | predicated | DIRECT. |
| [`ID3D12GraphicsCommandList2::WriteBufferImmediate`](resource-operations.md#id3d12graphicscommandlist2-writebufferimmediate) | predicated | On permitted list types. COPY has no supported predicate selection. |
| [`ID3D12GraphicsCommandList4::BeginRenderPass`](output-merger.md#beginrenderpass) | wrapper | DIRECT. Translated beginning access CLEAR work honors the predicate; binding/barrier/boundary effects remain independent. |
| [`ID3D12GraphicsCommandList4::BuildRaytracingAccelerationStructure`](acceleration-structures.md#buildraytracingaccelerationstructure) | unpredicated | DIRECT/COMPUTE; not BUNDLE. |
| [`ID3D12GraphicsCommandList4::CopyRaytracingAccelerationStructure`](acceleration-structures.md#copyraytracingaccelerationstructure) | unpredicated | DIRECT/COMPUTE; not BUNDLE. |
| [`ID3D12GraphicsCommandList4::DispatchRays`](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays) | predicated | DIRECT/COMPUTE. BUNDLE only when that operation independently permits it. |
| [`ID3D12GraphicsCommandList4::EmitRaytracingAccelerationStructurePostbuildInfo`](acceleration-structures.md#emitraytracingaccelerationstructurepostbuildinfo) | unpredicated | DIRECT/COMPUTE; not BUNDLE. |
| [`ID3D12GraphicsCommandList4::EndRenderPass`](output-merger.md#endrenderpass) | wrapper | DIRECT. Translated ending access RESOLVE work honors the predicate; boundary/synchronization effects remain independent. |
| [`ID3D12GraphicsCommandList4::ExecuteMetaCommand`](meta-commands.md#executemetacommand) | conditional | DIRECT/COMPUTE; not BUNDLE. Execution predicate behavior is defined by the selected algorithm; state-damage flags do not specify it. |
| [`ID3D12GraphicsCommandList4::InitializeMetaCommand`](meta-commands.md#initializemetacommand) | unpredicated | DIRECT/COMPUTE; not BUNDLE. |
| [`ID3D12GraphicsCommandList6::DispatchMesh`](amplification-and-mesh-shaders.md#dispatchmesh) | predicated | DIRECT; permitted BUNDLE operations use the inherited predicate. |
| [`ID3D12GraphicsCommandList7::Barrier`](synchronization.md#enhanced-barrier) | unpredicated | On the independently supported list types. |
| [`ID3D12GraphicsCommandList::BeginQuery`](#graphics-beginquery) | unpredicated | Only the query/list/heap combinations in the support tables. |
| [`ID3D12GraphicsCommandList::ClearDepthStencilView`](resource-operations.md#cleardepthstencilview) | predicated | DIRECT. |
| [`ID3D12GraphicsCommandList::ClearRenderTargetView`](resource-operations.md#clearrendertargetview) | predicated | DIRECT. |
| [`ID3D12GraphicsCommandList::ClearUnorderedAccessViewFloat`](resource-operations.md#clearunorderedaccessviewfloat) | predicated | DIRECT or COMPUTE; not BUNDLE. |
| [`ID3D12GraphicsCommandList::ClearUnorderedAccessViewUint`](resource-operations.md#clearunorderedaccessviewuint) | predicated | DIRECT or COMPUTE; not BUNDLE. |
| [`ID3D12GraphicsCommandList::Close`](execution.md#close) | wrapper | recording; CPU query fallback flush when applicable. |
| [`ID3D12GraphicsCommandList::CopyBufferRegion`](resource-operations.md#copybufferregion) | predicated | Predication applies on DIRECT/COMPUTE. COPY does not support predicate selection. |
| [`ID3D12GraphicsCommandList::CopyResource`](resource-operations.md#copyresource) | predicated | Predication applies on DIRECT/COMPUTE. COPY does not support predicate selection. |
| [`ID3D12GraphicsCommandList::CopyTextureRegion`](resource-operations.md#copytextureregion) | predicated | Predication applies on DIRECT/COMPUTE. COPY does not support predicate selection. |
| [`ID3D12GraphicsCommandList::CopyTiles`](resource-operations.md#copytiles) | predicated | Permitted copy operation contexts; predicate state availability separate. |
| [`ID3D12GraphicsCommandList::DiscardResource`](resource-operations.md#discardresource) | unpredicated | Discard is a hint; no conditional preservation of resource contents is guaranteed. An implementation may ignore the hint. |
| [`ID3D12GraphicsCommandList::Dispatch`](compute.md#dispatch) | predicated | DIRECT/COMPUTE. BUNDLE only when that operation independently permits it. |
| [`ID3D12GraphicsCommandList::DrawIndexedInstanced`](vertex-processing.md#drawindexedinstanced) | predicated | DIRECT; permitted BUNDLE operations use the inherited predicate. |
| [`ID3D12GraphicsCommandList::DrawInstanced`](vertex-processing.md#drawinstanced) | predicated | DIRECT; permitted BUNDLE operations use the inherited predicate. |
| [`ID3D12GraphicsCommandList::EndQuery`](#graphics-endquery) | unpredicated | Only the query/list/heap combinations in the support tables. |
| [`ID3D12GraphicsCommandList::ExecuteBundle`](execution.md#executebundle) | wrapper | DIRECT executes BUNDLE. |
| [`ID3D12GraphicsCommandList::ExecuteIndirect`](indirect-execution.md#recording-contexts) | wrapper | DIRECT/COMPUTE; restricted BUNDLE; signature-dependent. Eligible generated GPU work honors the predicate; required post-call state cleanup still occurs. |
| [`ID3D12GraphicsCommandList::ResolveQueryData`](#graphics-resolvequerydata) | unpredicated | Only the query/list/heap combinations in the GPU resolution support table. |
| [`ID3D12GraphicsCommandList::ResolveSubresource`](resource-operations.md#resolvesubresource) | predicated | DIRECT. |
| [`ID3D12GraphicsCommandList::ResourceBarrier`](synchronization.md#legacy-resource-barrier) | unpredicated | On the independently supported list types. |
| [`ID3D12VideoDecodeCommandList1::DecodeFrame1`](video-decode.md#decode-frame1) | predicated | VIDEO_DECODE; versioned decode operation. |
| [`ID3D12VideoDecodeCommandList2::ExecuteExtensionCommand`](video-extension-commands.md#videodecodecommandlist2-executeextensioncommand) | conditional | VIDEO_DECODE. Predicate behavior is defined by the extension; no API-wide guarantee. |
| [`ID3D12VideoDecodeCommandList2::InitializeExtensionCommand`](video-extension-commands.md#videodecodecommandlist2-initializeextensioncommand) | conditional | VIDEO_DECODE. Predicate behavior is defined by the extension; no API-wide guarantee. |
| [`ID3D12VideoDecodeCommandList3::Barrier`](synchronization.md#decode-enhanced-barrier) | unpredicated | video decode. |
| [`ID3D12VideoDecodeCommandList::BeginQuery`](#videodecode-beginquery) | unsupported | VIDEO_DECODE supports only end-only timestamp/decode statistics query types. |
| [`ID3D12VideoDecodeCommandList::Close`](video-decode.md#decode-close) | wrapper | recording; CPU query fallback flush when applicable. |
| [`ID3D12VideoDecodeCommandList::DecodeFrame`](video-decode.md#decode-frame) | predicated | VIDEO_DECODE. |
| [`ID3D12VideoDecodeCommandList::DiscardResource`](resource-operations.md#id3d12videodecodecommandlist-discardresource) | unpredicated | Discard is a hint; no conditional preservation of resource contents is guaranteed. An implementation may ignore the hint. |
| [`ID3D12VideoDecodeCommandList::EndQuery`](#videodecode-endquery) | unpredicated | VIDEO_DECODE timestamp or decode statistics. |
| [`ID3D12VideoDecodeCommandList::ResolveQueryData`](#videodecode-resolvequerydata) | unpredicated | Only the query/list/heap combinations in the GPU resolution support table. |
| [`ID3D12VideoDecodeCommandList::ResourceBarrier`](synchronization.md#decode-resource-barrier) | unpredicated | video decode. |
| [`ID3D12VideoDecodeCommandList::WriteBufferImmediate`](resource-operations.md#id3d12videodecodecommandlist-writebufferimmediate) | predicated | On permitted list types. COPY has no supported predicate selection. |
| [`ID3D12VideoEncodeCommandList1::ExecuteExtensionCommand`](video-extension-commands.md#videoencodecommandlist1-executeextensioncommand) | conditional | VIDEO_ENCODE. Predicate behavior is defined by the extension; no API-wide guarantee. |
| [`ID3D12VideoEncodeCommandList1::InitializeExtensionCommand`](video-extension-commands.md#videoencodecommandlist1-initializeextensioncommand) | conditional | VIDEO_ENCODE. Predicate behavior is defined by the extension; no API-wide guarantee. |
| [`ID3D12VideoEncodeCommandList2::EncodeFrame`](video-encoding.md#id3d12videoencodecommandlist2--encodeframe) | predicated | VIDEO_ENCODE; codec/support requirements separate. |
| [`ID3D12VideoEncodeCommandList2::ResolveEncoderOutputMetadata`](video-encoding.md#id3d12videoencodecommandlist2--resolveencoderoutputmetadata) | predicated | VIDEO_ENCODE; metadata resolution operation. |
| [`ID3D12VideoEncodeCommandList3::Barrier`](synchronization.md#encode-enhanced-barrier) | unpredicated | video encode. |
| [`ID3D12VideoEncodeCommandList4::EncodeFrame1`](video-encoding.md#id3d12videoencodecommandlist4--encodeframe1) | predicated | VIDEO_ENCODE; supported codec/argument/conversion paths only. |
| [`ID3D12VideoEncodeCommandList4::ResolveEncoderOutputMetadata1`](video-encoding.md#id3d12videoencodecommandlist4--resolveencoderoutputmetadata1) | predicated | VIDEO_ENCODE; supported codec/argument/conversion paths only. |
| [`ID3D12VideoEncodeCommandList4::ResolveInputParamLayout`](video-encoding.md#id3d12videoencodecommandlist4--resolveinputparamlayout) | predicated | VIDEO_ENCODE; supported codec/argument/conversion paths only. |
| [`ID3D12VideoEncodeCommandList::BeginQuery`](#videoencode-beginquery) | unsupported | VIDEO_ENCODE supports timestamp only. |
| [`ID3D12VideoEncodeCommandList::Close`](video-motion-estimation.md#encode-close) | wrapper | recording; CPU query fallback flush when applicable. |
| [`ID3D12VideoEncodeCommandList::DiscardResource`](resource-operations.md#id3d12videoencodecommandlist-discardresource) | unpredicated | Discard is a hint; no conditional preservation of resource contents is guaranteed. An implementation may ignore the hint. |
| [`ID3D12VideoEncodeCommandList::EndQuery`](#videoencode-endquery) | unpredicated | VIDEO_ENCODE timestamp. |
| [`ID3D12VideoEncodeCommandList::EstimateMotion`](video-motion-estimation.md#motion-estimate) | predicated | VIDEO_ENCODE; motion estimation support. |
| [`ID3D12VideoEncodeCommandList::ResolveMotionVectorHeap`](video-motion-estimation.md#motion-resolve) | predicated | VIDEO_ENCODE; motion estimation support. |
| [`ID3D12VideoEncodeCommandList::ResolveQueryData`](#videoencode-resolvequerydata) | unpredicated | Only the query/list/heap combinations in the GPU resolution support table. |
| [`ID3D12VideoEncodeCommandList::ResourceBarrier`](synchronization.md#encode-resource-barrier) | unpredicated | video encode. |
| [`ID3D12VideoEncodeCommandList::WriteBufferImmediate`](resource-operations.md#id3d12videoencodecommandlist-writebufferimmediate) | predicated | On permitted list types. COPY has no supported predicate selection. |
| [`ID3D12VideoProcessCommandList1::ProcessFrames1`](video-processing.md#process-frames1) | predicated | VIDEO_PROCESS; versioned process operation. |
| [`ID3D12VideoProcessCommandList2::ExecuteExtensionCommand`](video-extension-commands.md#videoprocesscommandlist2-executeextensioncommand) | conditional | VIDEO_PROCESS. Predicate behavior is defined by the extension; no API-wide guarantee. |
| [`ID3D12VideoProcessCommandList2::InitializeExtensionCommand`](video-extension-commands.md#videoprocesscommandlist2-initializeextensioncommand) | conditional | VIDEO_PROCESS. Predicate behavior is defined by the extension; no API-wide guarantee. |
| [`ID3D12VideoProcessCommandList3::Barrier`](synchronization.md#process-enhanced-barrier) | unpredicated | video process. |
| [`ID3D12VideoProcessCommandList::BeginQuery`](#videoprocess-beginquery) | unsupported | VIDEO_PROCESS supports timestamp only. |
| [`ID3D12VideoProcessCommandList::Close`](video-processing.md#process-close) | wrapper | recording; CPU query fallback flush when applicable. |
| [`ID3D12VideoProcessCommandList::DiscardResource`](resource-operations.md#id3d12videoprocesscommandlist-discardresource) | unpredicated | Discard is a hint; no conditional preservation of resource contents is guaranteed. An implementation may ignore the hint. |
| [`ID3D12VideoProcessCommandList::EndQuery`](#videoprocess-endquery) | unpredicated | VIDEO_PROCESS timestamp. |
| [`ID3D12VideoProcessCommandList::ProcessFrames`](video-processing.md#process-frames) | predicated | VIDEO_PROCESS. |
| [`ID3D12VideoProcessCommandList::ResolveQueryData`](#videoprocess-resolvequerydata) | unpredicated | Only the query/list/heap combinations in the GPU resolution support table. |
| [`ID3D12VideoProcessCommandList::ResourceBarrier`](synchronization.md#process-resource-barrier) | unpredicated | video process. |
| [`ID3D12VideoProcessCommandList::WriteBufferImmediate`](resource-operations.md#id3d12videoprocesscommandlist-writebufferimmediate) | predicated | On permitted list types. COPY has no supported predicate selection. |

State/recording/annotation methods do not acquire a blanket skip condition from an active predicate. State methods that also schedule maintenance work are classified in the table. Query Begin/End and result resolution are not predicated. Wrappers and their generated work must be distinguished: ExecuteBundle preserves state execution while eligible bundle work uses the inherited predicate. ExecuteIndirect-generated eligible actions honor predication while required state cleanup remains independent.

For render passes translated into ordinary clear/resolve operations, beginning access CLEAR and ending access RESOLVE honor the predicate through those operations. Bindings, barriers and pass boundaries are not themselves skipped. Resuming does not repeat the beginning clear; suspending does not perform ending resolves. See [render pass access declarations](output-merger.md#render-pass-access) for native pass execution. The CLEAR/RESOLVE rule does not assign a blanket conditional behavior to every implicit load, store or discard.

<a id="query-driver"></a>

## Driver and hardware responsibilities

<a id="ddi-query-lifetime"></a>

### Query heap types and lifetime

<a id="d3d12ddi-predication-op"></a>

```cpp
typedef enum D3D12DDI_QUERY_HEAP_TYPE
{
    D3D12DDI_QUERY_HEAP_TYPE_OCCLUSION                      = 0,
    D3D12DDI_QUERY_HEAP_TYPE_TIMESTAMP                      = 1,
    D3D12DDI_QUERY_HEAP_TYPE_PIPELINE_STATISTICS            = 2,
    D3D12DDI_QUERY_HEAP_TYPE_SO_STATISTICS                  = 3,
    D3D12DDI_QUERY_HEAP_TYPE_0020_VIDEO_DECODE_STATISTICS   = 4,
    D3D12DDI_QUERY_HEAP_TYPE_0032_COPY_QUEUE_TIMESTAMP      = 5,
    D3D12DDI_QUERY_HEAP_TYPE_PIPELINE_STATISTICS1           = 7,
} D3D12DDI_QUERY_HEAP_TYPE;

typedef enum D3D12DDI_QUERY_TYPE
{
    D3D12DDI_QUERY_TYPE_OCCLUSION                       = 0,
    D3D12DDI_QUERY_TYPE_BINARY_OCCLUSION                = 1,
    D3D12DDI_QUERY_TYPE_TIMESTAMP                       = 2,
    D3D12DDI_QUERY_TYPE_PIPELINE_STATISTICS             = 3,
    D3D12DDI_QUERY_TYPE_SO_STATISTICS_STREAM0           = 4,
    D3D12DDI_QUERY_TYPE_SO_STATISTICS_STREAM1           = 5,
    D3D12DDI_QUERY_TYPE_SO_STATISTICS_STREAM2           = 6,
    D3D12DDI_QUERY_TYPE_SO_STATISTICS_STREAM3           = 7,
    D3D12DDI_QUERY_TYPE_0020_VIDEO_DECODE_STATISTICS    = 8,
    D3D12DDI_QUERY_TYPE_PIPELINE_STATISTICS1            = 10,

} D3D12DDI_QUERY_TYPE;

typedef enum D3D12DDI_PREDICATION_OP
{
    D3D12DDI_PREDICATION_OP_EQUAL_ZERO     = 0,
    D3D12DDI_PREDICATION_OP_NOT_EQUAL_ZERO = 1,
} D3D12DDI_PREDICATION_OP;

typedef struct D3D12DDIARG_CREATE_QUERY_HEAP_0001
{
    D3D12DDI_QUERY_HEAP_TYPE    Type;
    UINT                        Count;
    UINT                        NodeMask;
} D3D12DDIARG_CREATE_QUERY_HEAP_0001;
```

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_QUERY_HEAP_SIZE_0001 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_QUERY_HEAP_0001* pArgs );

typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_QUERY_HEAP ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HQUERYHEAP hQueryHeap );
```

The runtime allocates the private bytes reported by the sizing DDI and passes that storage through `D3D12DDI_HQUERYHEAP` to Create. The driver owns any additional allocations it makes, but must not free the runtime-supplied private region.

A failed Create must unwind partial driver state and allocations. The runtime calls DestroyQueryHeap only after successful driver creation, including when later API initialization fails. Destroy releases driver-owned state without freeing the runtime-supplied private region.

The driver receives a resolved `NodeMask` at query heap creation.

#### Driver handle storage

`D3D12DDI_HQUERYHEAP`

<ins><!-- d3d12-review-inline:begin:queries:OI6-storage:0:preserved-repair:opaque-heap-relocation -->The handle of a query heap, which represents an array of query results. The underlying data representation of a query result is IHV dependent in query heaps and opaque to applications. Query results are stored in a query heap until they are later “resolved” into the API defined format.<!-- d3d12-review-inline:end:queries:OI6-storage:0:preserved-repair:opaque-heap-relocation --></ins>

`D3D12DDI_HCOMMANDLIST`

<ins><!-- d3d12-review-inline:begin:queries:OI6-storage:1:preserved-repair:command-list-relocation -->A handle to the driver's data for the command list. The driver uses this region of memory to store internal data structures that are related to its command list.<!-- d3d12-review-inline:end:queries:OI6-storage:1:preserved-repair:command-list-relocation --></ins>

#### PFND3D12DDI_CALC_PRIVATE_QUERY_HEAP_SIZE_0001

##### Parameters

`hDevice`

Driver device receiving the call.

`pArgs`

[in] Query heap creation description.



#### PFND3D12DDI_DESTROY_QUERY_HEAP

##### Parameters

`hDevice`

Driver device receiving the call.

`hQueryHeap`

Driver query heap handle.



<a id="ddi-create-query-heap"></a>

### PFND3D12DDI_CREATE_QUERY_HEAP_0001

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATE_QUERY_HEAP_0001 ) ( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_QUERY_HEAP_0001* pArgs, D3D12DDI_HQUERYHEAP hQueryHeap );
```

#### Parameters

`hDevice`

A handle to the display device (graphics context).

`pArgs`

Pointer to a D3D12DDIARG\_CREATE\_QUERY\_HEAP\_0001 structure.

`hQueryHeap`

A query heap handle.

<a id="ddi-recording-contracts"></a>

### Recording API associations and common rules

<a id="recording-api-associations-and-shared-rules"></a>

| Driver slot / operation | Precise API contracts |
|---|---|
| `pfnBeginQuery` using `PFND3D12DDI_BEGIN_END_QUERY_0003` | [Graphics](#graphics-beginquery), [decode](#videodecode-beginquery), [process](#videoprocess-beginquery), [encode](#videoencode-beginquery), subject to the issuance table |
| `pfnEndQuery` using `PFND3D12DDI_BEGIN_END_QUERY_0003` | [Graphics](#graphics-endquery), [decode](#videodecode-endquery), [process](#videoprocess-endquery), [encode](#videoencode-endquery) |
| `PFND3D12DDI_RESOLVE_QUERY_DATA` | [Graphics](#graphics-resolvequerydata), [decode](#videodecode-resolvequerydata), [process](#videoprocess-resolvequerydata), [encode](#videoencode-resolvequerydata) |
| `PFND3D12DDI_SET_PREDICATION` | [Graphics](#graphics-setpredication), [decode](#videodecode-setpredication), [process](#videoprocess-setpredication), [encode](#videoencode-setpredication) |

<a id="ddi-begin-end-query"></a>

### PFND3D12DDI_BEGIN_END_QUERY_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_BEGIN_END_QUERY_0003 )( D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HQUERYHEAP hQueryHeap, D3D12DDI_QUERY_TYPE Type, UINT Index );
```

#### Parameters

`hCommandList`

Driver command list for the operation.

`hQueryHeap`

Driver query heap handle.

`Type`

Query type selecting the interpretation of the heap element.

`Index`

The zero-based index of the single query element.

<a id="ddi-resolve-query"></a>

### PFND3D12DDI_RESOLVE_QUERY_DATA

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RESOLVE_QUERY_DATA )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HQUERYHEAP hQueryHeap,
    D3D12DDI_QUERY_TYPE Type,
    UINT StartElement,
    UINT ElementCount,
    D3D12DDI_HRESOURCE hDrvDestinationBuffer,
    UINT64 DestinationOffset
    );
```

#### Driver behavior

The driver converts opaque query storage into the [API result layout](#result-layout) in the supplied destination resource. The opaque heap's internal representation need not match that layout.

The `CPU_RESOLVE` restriction on application GPU resolution calls does not prohibit the runtime's internal use of this DDI for [CPU resolution fallback](#cpu-resolution).

#### Parameters

`hCommandList`

Driver command list for the operation.

`hQueryHeap`

Driver query heap handle.

`Type`

Query type selecting the interpretation of the heap element.

`StartElement`

Index of the first query element to resolve.

`ElementCount`

Number of query elements to resolve, beginning at `StartElement`.

`hDrvDestinationBuffer`

Driver resource handle receiving the resolved query records.

`DestinationOffset`

Destination byte offset for the resolved query records.



<a id="ddi-set-predication"></a>

### PFND3D12DDI_SET_PREDICATION

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_SET_PREDICATION )( D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HRESOURCE hBuffer, UINT64 AlignedBufferOffset, D3D12DDI_PREDICATION_OP Operation );
```

#### Parameters

`hCommandList`

Driver command list for the operation.

`hBuffer`

Driver handle of the predicate buffer.

`AlignedBufferOffset`

The byte offset of the 64-bit predicate source.

`Operation`

Condition under which the driver suppresses predicated work.

#### Driver behavior

The driver comparison enum names specify when to skip work. Use the [predicate truth table](#predication) when translating the API operation.

<a id="ddi-clock-calibration"></a>

### Driver clock calibration

```cpp
typedef void (APIENTRY* PFND3D12DDI_QUERY_CLOCK_CALIBRATION_0054)(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HCOMMANDQUEUE hCommandQueue, _Out_ D3D12DDI_GPUCLOCKDATA_0054* pClockData);

typedef struct D3D12DDI_GPUCLOCKDATA_0054
{
    ULONGLONG               GpuFrequency;
    ULONGLONG               GpuClockCounter;
    ULONGLONG               CpuClockCounter;
} D3D12DDI_GPUCLOCKDATA_0054;
```

The downlevel [QueryClockCalibration](#getclockcalibration) entry writes GPU frequency and correlated GPU/CPU counters for the specified driver queue.


#### PFND3D12DDI_QUERY_CLOCK_CALIBRATION_0054

##### Parameters

`hDevice`

Driver device receiving the call.

`hCommandQueue`

Driver command queue for the operation.

`pClockData`

[out] Receives GPU frequency and correlated GPU/CPU counter samples.

