<a id="geometry-stream-output"></a>

# Geometry shaders and stream output

<a id="geometry-shader"></a>

## Geometry shader

<ins><!-- d3d12-review-inline:begin:gs-so:feature-level-geometry-availability:0:authored:profile-restructure -->Geometry shaders and stream output are supported at every graphics feature level.<!-- d3d12-review-inline:end:gs-so:feature-level-geometry-availability:0:authored:profile-restructure --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:selection -->The [graphics PSO](pipeline-state.md#d3d12-graphics-pipeline-state-desc) selects the geometry shader (GS) and the [stream output declaration](#so-declarations). The GS receives its input from the vertex shader or, with tessellation enabled, the domain shader. [Stream output](#stream-output) can also capture vertex or domain shader output directly when no GS is active.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:selection --></ins>

<a id="gs-invocation"></a>

### Invocation and primitive inputs

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:invocation -->Without [GS instancing](#gs-instancing), an active Geometry Shader is invoked once for every primitive passed down or generated earlier in the Pipeline.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:invocation --></ins> Each invocation of the Geometry Shader sees as input the data for the invoking primitive, whether that is a single point, a single line, a single triangle, or the Control Points for a Patch (if a Patch arrives with Tessellation disabled). <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:strip-input -->A triangle strip from earlier in the Pipeline supplies each triangle individually, as if the strip were expanded into a triangle list.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:strip-input --></ins> All the input data for each vertex in the individual primitive is available (i.e. 3 verts for triangle), plus [adjacent vertex data](vertex-processing.md#adjacency) if applicable/available. All vertex inputs/Element-layout/adjacency to be read must be declared, and this declaration must be compatible with the data being produced above in the Pipeline. Other inputs include textures, and also Primitive ID as a 32-bit scalar integer input.

<ins><!-- d3d12-review-inline:begin:gs-so:N-identifiers:0:authored:migration-5d065195449b812c-0 -->`SV_PrimitiveID` and `SV_GSInstanceID` identify the invoking primitive and GS instance, not the draw instance. For tessellated input, [patch identity](tessellation.md#tessellated-primitive-id) is preserved across the generated primitives. VertexID and draw InstanceID reach later stages only through the upstream shader outputs as defined by the [generated-identifier contract](vertex-processing.md#generated-identifiers). If a pixel shader consumes PrimitiveID after an active GS, it consumes the value supplied by the GS output.<!-- d3d12-review-inline:end:gs-so:N-identifiers:0:authored:migration-5d065195449b812c-0 --></ins>

<a id="consistent-edge-evaluation"></a>

### Consistent edge evaluation

To ensure consistent order of operations on an edge and primitive level for primitives that show up in multiple invocations of the Geometry Shader (as an adjacent primitive in some invocations, or the root primitive for one invocation), it is up to the application to write Shader code that traverses vertices in a consistent manner. This ordering can be obtained by a variety of methods, including simply sorting of vertices based on position in Shader code. A more robust ordering can be achieved by providing a vertex "coloring" (a number) as vertex attribute, such that for any primitive, the coloring is guaranteed to be unique for each vertex in the primitive. This method has the benefit that the sorting operation in the Geometry Shader is more efficient (and robust) than sorting xyz vertex positions. Colorings can be generated offline by an authoring tool.

<a id="gs-instancing"></a>

### Instancing

An alternate method of invoking the Geometry Shader is via instancing. A GS Instancing [declaration](dxbc.md#inst_vGSInstanceIDDCL) specifies a (fixed) number of times for the GS to be invoked for each primitive. Each instance that executes is identified by a GS instance ID value [0...n-1], and the outputs of each GS instance are appended to the end of the outputs of the previous invocation (with an implicit cut of the topology between instances - see [Emission, cuts and output limits](#gs-output)).

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:instances -->The declared GS instance count is 1 through 32. Instance outputs appear as if instances ran in increasing instance ID order. Implementations need not execute instances serially.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:instances --></ins>

<a id="gs-statistics"></a>

<a id="invocation-statistics"></a>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:statistics -->In [pipeline statistics](counters-queries-and-predication.md#pipeline-statistics), [`GSInvocations`](counters-queries-and-predication.md#pipeline-statistics-gsinvocations) counts the number of input primitives multiplied by the GS instance count per primitive.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:statistics --></ins>

<a id="output-streams"></a>

### Streams and buffers

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:stream -->A **stream** is a sequence of writes of a structure of data out of a shader.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:stream --></ins> A Geometry Shader can output up to 4 streams, each at different rates, with independent data going to each stream.

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:buffer -->A [stream output buffer](#streams-to-buffers) is a bound target view that can receive any subset of the data from one stream. The [stream output declaration](#so-declarations) maps streams to buffers. The mapping is not visible in the geometry shader.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:buffer --></ins>

<a id="gs-output"></a>

### Emission, cuts and output limits

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:notation -->The instruction names here use [DXBC notation](dxbc.md#instruction-reference). [DXIL geometry shaders](#gs-dxil-model) use stream operations to emit vertices and cut strips.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:notation --></ins>

The Geometry Shader outputs data one vertex at a time using the ["emit"](dxbc.md#inst_EMIT) command. The topology of these vertices is determined by a fixed [declaration](dxbc.md#inst_outputTopologyDCL), choosing one of: pointlist, linestrip, or trianglestrip as the output for the GS. Strips can be restarted by using the ["cut"](dxbc.md#inst_CUT) command, which ends the current strip at the last emitted vertex, so that the next emitted vertex begins a new strip. The ["emitThenCut"](dxbc.md#inst_EMITTHENCUT) instruction both emits a vertex, and stops the current strip on this vertex, so that the next vertex that is emitted begins a new strip. For pointlist output, "cut" has no effect (including the "cut" part of "emitThenCut").

The outputs of a given invocation of the Geometry Shader are independent of other invocations (though [ordering](../archive/D3D11_3_FunctionalSpec.htm#FixedOrder) is respected). A Geometry Shader emitting triangle strips will start a new strip on every invocation. In addition, as mentioned above, an invocation of the Geometry Shader can produce multiple separate strips using "cut"s.

![GS output primitive ordering](../archive/images/d3d11/D3D11_3_GSOutputs.png)

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:single-stream -->When outputting to only a single stream, the output from the GS can be a point list, line strip or triangle strip (strips are expanded to lists when streamed to memory).<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:single-stream --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:multi-topology -->When outputting to multiple streams, the GS must output only points. In DXBC the GS output topology [declaration](dxbc.md#inst_outputTopologyDCL) must appear for each stream and must be set to point.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:multi-topology --></ins>

<a id="gs-incomplete"></a>

#### Incomplete primitives

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:incomplete -->Incomplete primitives are silently discarded and no counters for completed output primitives are incremented.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:incomplete --></ins> This is similar to the way the IA treats [Partially Completed Primitives](vertex-processing.md#partial-primitives).

#### Vertex and data limits

The Geometry Shader must declare the [maximum number of vertices](dxbc.md#inst_maxOutputVertexCount) an invocation of the Shader will output. The total amount of data that a Geometry Shader invocation can produce is 1024 32-bit values.

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:instance-product -->The declared maximum output vertex count applies per instance. Its product with the [instance count](#gs-instancing) must not exceed `D3D12_GS_MAX_OUTPUT_VERTEX_COUNT_ACROSS_INSTANCES` (1024). The 1024-value output data limit applies to each instance individually.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:instance-product --></ins>

The limit on Geometry Shader output is based on how many "emit" calls the Shader makes. The limit on Geometry Shader output is not affected in any way by the size of the output buffer(s) that are present or whether or not they have even been bound. Even if no output Buffers happen to be bound to a Stream and a vertex is output (and therefore dropped), it still counts against the limit.

Hardware must enforce the limit above by stopping writes if the Geometry Shader program continues after emitting the declared maximum number of vertices.

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:union -->In the DXBC register model, the calculation of the output record with one or more streams is as follows: Given that each stream declares its outputs in its own clean slate view of the full output register set, the total output record size is the number of scalars in the union of all the stream declarations. This size multiplied by the max output vertex count must not exceed 1024.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:union --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:signature -->For DXIL GS output signatures, the output scalar count is the sum of the row count times column count for every output signature element, including the elements of different streams. The declared maximum vertex count multiplied by that scalar count must not exceed 1024. This signature element sum is not the DXBC cross-stream register location union used in the [worked example](#so-example). Each stream must fit its [output signature capacity](vertex-processing.md#geometry-interface-capacities) independently of this aggregate scalar budget.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:signature --></ins>

<a id="gs-output-data"></a>

### Output attributes

When a Geometry Shader output is identified as a [System Interpreted Value](../archive/D3D11_3_FunctionalSpec.htm#SystemInterpretedValues) (e.g. "renderTargetArrayIndex" or "position"), hardware looks at this data and performs some behavior dependent on the value, in addition to being able to pass the data itself to the next Shader stage for input. When such data output from the Geometry Shader has meaning to the hardware on a per-primitive basis (such as "renderTargetArrayIndex" or "ViewportArrayIndex"), rather than on a per-vertex basis (such as "clipDistance" or "position"), the per-primitive data is taken from the [Leading Vertex](vertex-processing.md#leading-vertex) emitted for the primitive.

<a id="gs-attribute-initialization"></a>

#### Per-primitive attributes and capture

When the application knows that some GS outputs will be treated as per-primitive constant at the subsequent Pixel Shader, the Geometry Shader need only initialize such output registers when they represent the [Leading Vertex](vertex-processing.md#leading-vertex) for a primitive. For example, on the last 2 vertices in a triangle strip, outputs that (on Leading vertices) would have been treated as constant by the Pixel Shader need not be written. If Stream Output is being used, which has no knowledge of what data is per-primitive constant or not, in the expansion of GS output strips to lists, Stream Output simply dumps out all the declared outputs for each vertex for each primitive. If the GS chooses to not write out what it knows is non-Leading-Vertex data for Elements that will be used to drive per-primitive constants in a later pass, uninitialized data gets written to these unwritten Elements in Stream Output. This is fine as long as the application never attempts to later read such uninitialized Stream Output data. If the application later recirculates the Streamed Out data in a way that correctly interprets only per-primitive constant data at Leading Vertices and never interprets the uninitialized data at non-Leading-Vertices (even though it does get read back into the pipeline), no undefined behavior results.

<a id="so-rasterization"></a>

<a id="capture-and-rasterization"></a>

<a id="gs-multiple-streams"></a>

### Multiple streams and rasterizer selection

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:raster -->Stream output can capture a stream whether or not the rasterizer uses it. The application selects the rasterized stream or `D3D12_SO_NO_RASTERIZED_STREAM` in the `RasterizedStream` member of [`D3D12_STREAM_OUTPUT_DESC`](#stream-output-desc).<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:raster --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:default -->If the PSO supplies neither a stream output declaration nor an explicit rasterizer stream selection, stream 0 goes to rasterization if rasterization is enabled. Without a stream output declaration, nothing is streamed out to memory. With an active GS, the rasterized stream must be declared by the GS and provide the position required for rasterization, including depth/stencil rasterization without a pixel shader. An invalid selection fails PSO creation.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:default --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:psos -->Notice that the same shader bytecode can be used by different graphics PSOs with different Stream Output declarations, each time selecting a different Stream to go to Rasterization.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:psos --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:interpretation -->The GS can declare interpolation modes, System Interpreted Values and System Generated Values on any combination of streams. The rasterizer interprets them only on the rasterized stream. Stream output uses semantic names and indices to select data even from streams that do not go to the rasterizer.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:interpretation --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:interpolation -->Interpolation modes declared for the outputs on one Stream don’t have to match those on another Stream. The driver shader compiler only needs to consider interpolation modes and System Interpreted Values (such as "position") for the rasterized stream, if any.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:interpolation --></ins>

<a id="gs-dxbc-interface"></a>

### DXBC logical interface

The following registers are available in the `gs_5_0` model:

<!-- d3d12-review-alert:begin:gs-so:H-registers:1:modified:migration-1062338faec77012-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Register Type | Count | r/w | Dimension | Indexable by r# | Defaults | Requires DCL |
> | --- | --- | --- | --- | --- | --- | --- |
> | 32-bit Input (v[vertex][element]) | 32 | r | 4(comp)*32(vert) | y | none | y |
> | 32-bit Input Primitive ID (vPrim) | 1 | r | 1 | n | none | y |
> | 32-bit Input GS Instance ID (vGSInstanceID) | 1 | r | 1 | n | none | y |
> | 32-bit output Vertex Data Element (o#) | 32 | w | 4 | as declared | none | y |

<!-- d3d12-review-alert:end:gs-so:H-registers:1:modified:migration-1062338faec77012-0 -->

<a id="input-layout"></a>

#### DXBC primitive input layouts

The Geometry Shader must declare which type of primitive it expects as input, out of the set of choices: {point,line,triangle,line_adj,triangle_adj,1-32 control point patch list}. The input primitive type specifies the number of vertices that are present, and the vertices are always fully indexed (there is no declaration for vertex indexing range). Even if strips are being used earlier in the Pipeline, individual primitives cause Geometry Shader Invocations. See the [GS Input Primitive Declaration Statement](dxbc.md#inst_inputPrimitiveDCL) in the instruction reference.

The following diagrams depict the layout of Geometry Shader Input Primitives into the input v# registers:

![DXBC GS input primitive layout](../archive/images/d3d11/D3D11_3_GSInputs1.png)
![DXBC GS input primitive layout](../archive/images/d3d11/D3D11_3_GSInputs2.png)
![DXBC GS input primitive layout](../archive/images/d3d11/D3D11_3_GSInputs3.png)

<ins><!-- d3d12-review-inline:begin:gs-so:N-input-figure-note:0:authored:migration-6568c2e09089441e-0 -->The diagrams use the DXBC logical `v[vertex][element]` notation. In the second invocation of the triangle-strip example, the label printed `v[e][5]` denotes `v[5][e]`. The historical `Draw()` label denotes the corresponding one-instance direct draw. [Direct draw APIs](vertex-processing.md#direct-draws) define the current methods.<!-- d3d12-review-inline:end:gs-so:N-input-figure-note:0:authored:migration-6568c2e09089441e-0 --></ins>

#### DXBC output registers and streams

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:dxbc-59 -->In DXBC, the<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:dxbc-59 --></ins> o# registers to be written by the Geometry Shader must be declared (e.g. "dcl_output o[3].xyz"). The set of these declarations defines which registers are read when an ["emit"](dxbc.md#inst_EMIT) command is issued, defining a vertex. <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:layout -->All vertices emitted to a given stream have the same data layout.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:layout --></ins>

Each time an ["emit"](dxbc.md#inst_EMIT) or ["emitThenCut"](dxbc.md#inst_EMITTHENCUT) is issued the contents of the declared <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:dxbc-63 -->DXBC<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:dxbc-63 --></ins> Geometry Shader output registers are read to produce a vertex, and in addition the Geometry Shader outputs immediately become uninitialized. In other words, if any output data needs to be repeated for consecutive vertices, the Geometry Shader program must write the data over again to the output registers for each vertex.

4 streams can be [declared](dxbc.md#inst_DCL_STREAM) by the GS. Without the GS present, all vertex data is a single stream.

When the GS defines multiple streams, variants of the ["emit"](dxbc.md#inst_EMIT), [cut](dxbc.md#inst_CUT) or ["emitThenCut"](dxbc.md#inst_EMITTHENCUT) instructions which take an immediate stream # [0..4-1] parameter must be used by the GS to indicate which stream is being output. These instructions are ["emit_stream"](dxbc.md#inst_EMIT_STREAM), [cut_stream](dxbc.md#inst_CUT_STREAM) and ["emitThenCut_stream"](dxbc.md#inst_EMITTHENCUT_STREAM), respectively.

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:dxbc-85 -->In DXBC, all the declarations of the GS<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:dxbc-85 --></ins> output registers appear multiple times independently, once per stream. A statement appears in the bytecode setting the current output stream being declared, and subsequent declarations of output registers define what data gets latched when vertex data is emitted to each stream. The set of output registers available to the GS program during execution is the union of all output registers declared for each stream (individual streams can use the same output registers). When a vertex is emitted to a given stream, only the output registers declared for that stream feed the output to the stream, however ALL declared output registers for all streams become uninitialized.

If output register indexing is [declared](dxbc.md#inst_indexRange), specifying a range of output registers that can be dynamically indexed, the register space that can be declared for indexing is the union of all stream output register declarations.

<a id="gs-dxil-model"></a>

### DXIL geometry shader processing

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:properties -->A DXIL geometry shader has an entry function with input and output signatures. Its [geometry shader properties](dxil.md#geometry-shader-properties) specify the input primitive, maximum output vertex count, active stream mask, output topology and GS instance count.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:properties --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:input -->[`LoadInput`](dxil.md#loadinput) addresses a vertex input by input element, row, component and vertex within the declared primitive. DXIL supplies [`SV_PrimitiveID`](dxil.md#primitiveid) and [`SV_GSInstanceID`](dxil.md#gsinstanceid) through operations rather than ordinary input signature elements. See [Invocation and primitive inputs](#gs-invocation).<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:input --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:output -->Output signature elements identify their output stream. The function stores output attributes with [`StoreOutput`](dxil.md#storeoutput) and uses [`EmitStream`](dxil.md#emitstream), [`CutStream`](dxil.md#cutstream) and [`EmitThenCutStream`](dxil.md#emitthencutstream) to produce vertices and terminate strips. Every emitted vertex must define the components later consumed. Attributes stored for a previous vertex are not guaranteed to initialize a later vertex.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:output --></ins>

<a id="stream-output"></a>

## Stream output

The Pipeline can stream vertices out to memory just before clipping and rasterization (even if rasterization is still enabled). Vertices are always written out as complete primitives (e.g. 3 vertices at a time for triangles); incomplete primitives are never written out.

Just before Streaming Out, all topologies are always expanded to lists (i.e. if the topology is a triangle strip, it is expanded to a triangle list, having 3 vertices per primitive).

If the Geometry Shader is active, it is capable of producing outputs with up to 32 Elements per-vertex (each Element up to 4 components) for the Rasterizer, any subset of which can be routed to Stream Output. The presence of the GS allows multiple streams to be generated as well, as described in [Streams and buffers](#output-streams).

In the expansion of strips to lists of primitives on Stream Output from the Geometry Shader, there is no notion of any data being able to be treated as "constant"; for each Geometry Shader output primitive (after expansion from a strip to a list), the vertices each originate from separate ["emit"](dxbc.md#inst_EMIT) instructions. Applications can still take advantage of this behavior to store primitive data, simply by relying on the fact that if streamed out geometry is recirculated back into the Pipeline in another pass, the Rasterizer will treat the [Leading Vertex](vertex-processing.md#leading-vertex) in each primitive as the source for attributes that are declared as constant by the Pixel Shader.

If the Geometry Shader is not active, whatever data arrives at the point in the pipeline where Stream Output appears (just before clipping and rasterization) can be Streamed Out (after expansion to a list topology as described above). Topologies with adjacency discard the "adjacent" vertices and only Stream Out the "interior" vertices. <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:patch -->For untessellated patch capture, the rasterizer must be disabled. See [Untessellated patch routing](tessellation.md#untessellated-patches-rasterizer) for the invalid rasterization configuration and when it causes undefined behavior.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:patch --></ins>

<a id="streams-to-buffers"></a>

### Mapping streams to buffers

Up to 4 [Streams](#output-streams) can be present when the GS is used, otherwise there is a single Stream, Stream 0.

Stream Output can send data from any Stream to up to 4 Buffers simultaneously. The total number of output Buffers across all Streams is also constrained to 4. Data from multiple Streams cannot go to a single Buffer, but each Stream can send its output to multiple Buffers. Stream data cannot be replicated across multiple buffers.

Up to 128 scalar components of data per-vertex can be streamed out across the output Buffers, as long as the total window of data being output per-vertex to any one Buffer is 512 bytes or less. Vertex stride to a given Buffer can be up to 2048 bytes.

<a id="so-format"></a>

### Stored data format

In all cases, the only supported output data formats at Stream Output are 32-bit per component integer and floating point formats, with 1 to 4 components. <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:formats -->This is not as general as the other Resource input/output paths in the D3D12 Pipeline. The [format support query](formats.md#support) reports `D3D12_FORMAT_SUPPORT1_SO_BUFFER` for stream output use.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:formats --></ins> When any given 32-bit component of data in the Pipeline goes out the Stream Output path and gets written to memory, the hardware must simply dump out the 32 bits (per component) of data out unaltered, which is consistent with the sorts of formats supported for Stream Output described here.

<a id="so-declarations"></a>

### Stream output declaration

<ins><!-- d3d12-review-inline:begin:gs-so:N-so-object:0:authored:migration-fa67d918c917802c-0 -->Stream output is described by the graphics PSO's `D3D12_STREAM_OUTPUT_DESC`. Without a GS, stream 0 carries the last active VS or DS output; HS output is not a direct stream output source. Stream output use requires the root signature's `D3D12_ROOT_SIGNATURE_FLAG_ALLOW_STREAM_OUTPUT` permission, as specified by [PSO/root signature validation](pipeline-state.md#input-layout-constraints).<!-- d3d12-review-inline:end:gs-so:N-so-object:0:authored:migration-fa67d918c917802c-0 --></ins>

<a id="so-declaration-entry"></a>

#### D3D12_SO_DECLARATION_ENTRY

<a id="d3d12-so-declaration-entry"></a>

```cpp
typedef struct D3D12_SO_DECLARATION_ENTRY
{
    UINT Stream;
    LPCSTR SemanticName;
    UINT SemanticIndex;
    BYTE StartComponent;
    BYTE ComponentCount;
    BYTE OutputSlot;
} D3D12_SO_DECLARATION_ENTRY;
```

##### Members

| Member | Description |
| --- | --- |
| `Stream` | Zero-based stream number. <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:stream-range -->Valid values are 0 to 3.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:stream-range --></ins> |
| `SemanticName` | Type of output element; possible values include: **"POSITION"**, **"NORMAL"**, or **"<ins><!-- d3d12-review-inline:begin:gs-so:P-D3D12_SO_DECLARATION_ENTRY:4:modified:source-2e96177ec0964fa2-0-0 -->TEXCOORD<!-- d3d12-review-inline:end:gs-so:P-D3D12_SO_DECLARATION_ENTRY:4:modified:source-2e96177ec0964fa2-0-0 --></ins>"**. <ins><!-- d3d12-review-inline:begin:gs-so:P-D3D12_SO_DECLARATION_ENTRY:3:authored:migration-7e52250e8ace3975-0 -->The name is the semantic base name and must not end with a numeric suffix. Supply the numeric index separately through `SemanticIndex`.<!-- d3d12-review-inline:end:gs-so:P-D3D12_SO_DECLARATION_ENTRY:3:authored:migration-7e52250e8ace3975-0 --></ins> |
| `SemanticIndex` | Output element's zero-based index. Use, for example, if you have more than one texture coordinate stored in each vertex. |
| `StartComponent` | The component of the entry to begin writing out to. Valid values are 0 to 3. |
| `ComponentCount` | The number of components of the entry to write out to. Valid values are 1 to 4. For example, if you only wish to output to the y and z components of a position, `StartComponent` is 1 and `ComponentCount` is 2. Note that if `SemanticName` is `NULL` then `ComponentCount` can be greater than 4 and the described entry will be a gap in the stream out where no data will be written. |
| `OutputSlot` | The associated stream output buffer that is bound to the pipeline. The valid range for `OutputSlot` is 0 to 3. |

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:selection-ranges -->For non-gap entries, `StartComponent` and `ComponentCount` select a contiguous subset of the named source signature element. A stream’s source components cannot be replicated into multiple destination buffers or overlap in repeated selections. Separate streams have independent declarations.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:selection-ranges --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:gaps -->Gap entries have zero `SemanticIndex` and `StartComponent` and a nonzero `ComponentCount`. Counts greater than four must fit the [output slot window](#stream-output-desc).<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:gaps --></ins>

<a id="stream-output-desc"></a>

#### D3D12_STREAM_OUTPUT_DESC

<a id="d3d12-stream-output-desc"></a>

```cpp
typedef struct D3D12_STREAM_OUTPUT_DESC
{
    const D3D12_SO_DECLARATION_ENTRY* pSODeclaration;
    UINT NumEntries;
    const UINT* pBufferStrides;
    UINT NumStrides;
    UINT RasterizedStream;
} D3D12_STREAM_OUTPUT_DESC;
```

##### Members

| Member | Description |
| --- | --- |
| [`pSODeclaration`](#d3d12-so-declaration-entry) | An array of `D3D12_SO_DECLARATION_ENTRY` structures. Can't be `NULL` if `NumEntries` &gt; 0. <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:ordering -->Entries are ordered by nondecreasing `Stream`.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:ordering --></ins> |
| `NumEntries` | The number of entries in the stream output declaration array that the `pSODeclaration` member points to. <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:entries -->There are at most 128 entries per stream, including gaps, and at most 512 across four streams.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:entries --></ins> |
| `pBufferStrides` | An array of buffer strides. Each stride is the size of an element for that buffer. |
| `NumStrides` | The number of strides (or buffers) that the `pBufferStrides` member points to. |
| `RasterizedStream` | The index number of the [stream](#gs-multiple-streams) to be sent to the rasterizer stage. <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:disable -->`D3D12_SO_NO_RASTERIZED_STREAM` disables rasterization.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:disable --></ins> |

##### Output slots and strides

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:slots -->Declaration entries for a buffer are laid out consecutively. Each used slot must have a non-gap entry and can receive only one stream. For each output slot, the sum of `ComponentCount` values, including gaps, must not exceed 128 components (512 bytes).<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:slots --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:strides -->When explicit strides are supplied, `NumStrides` is at most four and the array covers every used output slot. Each used stride is a multiple of four bytes, at least that slot's declared structure size including gaps, and at most 2048 bytes. Strides may leave untouched trailing padding. With `NumStrides == 0` and no stride array, tight per-slot strides are derived from the declaration.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:strides --></ins>

<a id="so-target-view"></a>

<a id="target-view"></a>

<a id="d3d12-stream-output-buffer-view"></a>

### D3D12_STREAM_OUTPUT_BUFFER_VIEW

```cpp
typedef struct D3D12_STREAM_OUTPUT_BUFFER_VIEW
{
    D3D12_GPU_VIRTUAL_ADDRESS BufferLocation;
    UINT64 SizeInBytes;
    D3D12_GPU_VIRTUAL_ADDRESS BufferFilledSizeLocation;
} D3D12_STREAM_OUTPUT_BUFFER_VIEW;
```

#### Members

| Member | Description |
| --- | --- |
| `BufferLocation` | A `D3D12_GPU_VIRTUAL_ADDRESS` (a UINT64) that points to the stream output buffer. If `SizeInBytes` is 0, this member isn't used and can be any value. |
| `SizeInBytes` | The size of the stream output buffer in bytes. |
| `BufferFilledSizeLocation` | The location of the value of how much data has been filled into the buffer, as a `D3D12_GPU_VIRTUAL_ADDRESS` (a UINT64). This member can't be NULL; a filled size location must be supplied (which the hardware will increment as data is output). If `SizeInBytes` is 0, this member isn't used and can be any value. |

#### Address ranges

<ins><!-- d3d12-review-inline:begin:gs-so:N-view-validity:0:authored:migration-257e79ed8539f31f-0 -->For a nonempty view, data and filled size GPU addresses must be valid, nonzero, four-byte-aligned addresses in buffer resources, with their referenced ranges contained in the allocations. The application-managed filled size value is a 32-bit quantity. Data and filled size storage may be in the same resource (see [Filled size storage and append](#filled-size)), but the filled size storage must not lie in the target data range.<!-- d3d12-review-inline:end:gs-so:N-view-validity:0:authored:migration-257e79ed8539f31f-0 --></ins>

<a id="sosettargets"></a>

### ID3D12GraphicsCommandList::SOSetTargets

#### Declaration

```cpp
void SOSetTargets(
    UINT StartSlot,
    UINT NumViews,
    const D3D12_STREAM_OUTPUT_BUFFER_VIEW* pViews
    );
```

#### Behavior

Sets the stream output buffer views.

<a id="recording-constraints"></a>

<ins><!-- d3d12-review-inline:begin:gs-so:N-binding:0:authored:migration-22252d4679fbf0ef-0 -->`StartSlot` must be less than four and `NumViews` must not exceed `4 - StartSlot`. A null `pViews` clears the specified range. A valid zero count changes no slots. Slots outside the range are unchanged. This is a DIRECT recording command, not a COMPUTE, COPY or BUNDLE command. Bundle draws can use inherited targets. See [Input and output buffer bindings](command-list-state.md#buffer-bindings) and [Recording and execution lifetime](execution.md#lifetime).<!-- d3d12-review-inline:end:gs-so:N-binding:0:authored:migration-22252d4679fbf0ef-0 --></ins>

#### Parameters

| Parameter | Description |
| --- | --- |
| `StartSlot` | [in] Index into the device's zero-based array to begin setting stream output buffers. |
| `NumViews` | [in] The number of entries in the `pViews` array. |
| [`pViews`](#d3d12-stream-output-buffer-view) | [in, optional] Specifies an array of `D3D12_STREAM_OUTPUT_BUFFER_VIEW` structures. |

#### Return values

None

<a id="filled-size"></a>

### Filled size storage and append

The application is responsible for allocating storage for a 32-bit quantity called the *BufferFilledSize*. This contains the number of bytes of data in the stream output buffer. This storage can be placed in the same, or a different, resource as the one that contains the stream output data. This value is accessed by the GPU in the stream output stage to determine where to append new vertex data in the buffer. Additionally, this value is accessed by the GPU to determine when overflow has occurred.

There are no special ways to manipulate this value, and apps are free to read/write the value with the CPU or GPU.

<ins><!-- d3d12-review-inline:begin:gs-so:N-counter-protocol:0:authored:migration-dee1dc9e316b9227-0 -->The application initializes the filled size value to the byte offset at which capture should begin; initializing it to zero starts at the beginning of the target view. Successive draws append according to that value. Rebinding does not reset the filled size value.<!-- d3d12-review-inline:end:gs-so:N-counter-protocol:0:authored:migration-dee1dc9e316b9227-0 --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:advancement -->For each [complete primitive written](#overflow-and-statistics), the GPU advances each target’s `BufferFilledSize` by the number of vertices in the primitive times that target’s [vertex stride](#stream-output-desc). The stride includes gaps and trailing padding, even though those bytes are not written. If the primitive does not fit in every target of the stream, none of those targets advances for that primitive.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:advancement --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:access -->With enhanced barriers, target data and filled size storage use the stream output [access](synchronization.md#barrier-access) and [synchronization](synchronization.md#barrier-sync) scopes. CPU or GPU updates to the filled size value must be ordered before the capture that consumes it. Later consumers likewise require the appropriate access synchronization.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:access --></ins>

With the legacy resource state model, when a resource is used as a stream output target, the resources used must be in the D3D12\_RESOURCE\_STATE\_STREAM\_OUT state. This applies to both the vertex data and the *BufferFilledSize* (which can be in the same or separate resources).

<a id="overflow-and-statistics"></a>

### Overflow and statistics

<a id="so-statistics-payload"></a>
<a id="d3d12_query_data_so_statistics"></a>

<ins><!-- d3d12-review-inline:begin:gs-so:H-overflow:2 -->The hardware always writes as many complete primitives (e.g. 3 vertices for a triangle) as possible to the Buffer(s) for a Stream; a given primitive is written only if there is enough space for its entire contents (e.g. 3 times the vertex stride for triangles must be available in the Buffer) in all the output Buffers for the Stream. If any Buffer for a Stream becomes full before the draw call has completed (i.e. no more space for a complete primitive to be appended), Shader execution continues, along with sustained incrementing of the PrimitivesStorageNeeded counter for that Stream, but not the NumPrimitivesWritten counter for that Stream. In addition, the Shader's outputs are no longer written to any of the output Buffers for that Stream. Output to other Streams functions independently.<!-- d3d12-review-inline:end:gs-so:H-overflow:2 --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:query -->The [SO statistics query](counters-queries-and-predication.md#stream-output-statistics) reports `NumPrimitivesWritten` and `PrimitivesStorageNeeded` for each queried stream.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:query --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:interval -->The NumPrimitivesWritten and PrimitivesStorageNeeded results will not be equal if the draw calls covered by that query interval generate more primitives than there is space left in the smallest of the currently bound Buffer(s) to store them.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:interval --></ins> Note there is only one NumPrimitivesWritten counter per Stream even though it is possible to have multiple simultaneous Buffers bound for writing by a Stream.

<a id="so-slot-behavior"></a>

### Bound and unused slots

If an output buffer slot (0..3) has data streamed out to it (as indicated by the stream output declaration), but no buffer is attached, then that output buffer slot is treated as if a full buffer is attached, resulting in the overflow behavior described in [Overflow and statistics](#overflow-and-statistics).

If an output buffer slot does not have data being streamed out to it, and a buffer is attached, then that buffer is fully ignored, including having no impact on overflow and output tracking.

<a id="so-example"></a>

### DXBC multi-stream output budget example

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:budget-scope -->This example compares [output data limits](#gs-output) for two point streams. It shows the output layout rather than a complete shader or PSO.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:budget-scope --></ins>

#### Shader outputs

Suppose the GS needs to output:

```hlsl
float2 A;
int4 B;
float3 C;
float3 D;
```

The shader needs {A, B} to be output at one frequency as a point list.

{C, D} are to be output at another frequency as a point list.

A needs to go to buffer 0.

B needs to go to buffer 1.

C and D need to go to buffer 2.

The shader needs to output up to 100 of {A,B} and up to 70 of {C,D}, worst case 170 (100+70) emits total.

#### Stream declarations

The Geometry Shader declares A and B into one stream (say stream 0), so emits of the data to stream 0 are done via emit(0). HLSL declares in the shader IL that A goes to o0.xy, B goes to o1.xyzw.

C and D are declared into another stream (stream 1), so emits to stream 1 are done via emit(1). HLSL declares in the shader IL that C goes to o0.xyz and D goes to o1.xyz.

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:no-raster -->The graphics PSO sets [`RasterizedStream`](#stream-output-desc) to `D3D12_SO_NO_RASTERIZED_STREAM`.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:no-raster --></ins>

Stream 0 and Stream 1 are declared as a point list topology (in fact whenever producing multiple streams, the only available topology is point list for each of them).

Vertices can be emitted to either stream in any order.

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:mapping-example -->The PSO’s stream output declaration maps A and B from stream 0 to separate buffers. C and D from stream 1 share a third buffer. The shader does not specify the buffer layout. PSO creation rejects a mapping that sends different streams to the same buffer.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:mapping-example --></ins>

#### Output record size

The GS output declaration declares the max output vertex count as 170. **As a result, shader compilation fails for this example!** The reason is that the output vertex record size, based on the output declarations for the 2 streams, is the union of the declarations of each. Since stream 0 defines o0.xy and o1.xyzw, and stream 1 defines o0.xyz and o1.xyz, the union is {o0.xyz,o1.xyzw} = 7 scalars. `7 * 170 vertices = 1190`, which is greater than 1024. <ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:modified:six-locations -->If stream 1 instead declared `float2 C` in `o0.xy` and `float4 D` in `o1.xyzw`, both streams would use the same six scalar locations. The product `6 * 170 = 1020` would fit the DXBC output budget.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:modified:six-locations --></ins>

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:example -->For the same two six-component streams, DXIL counts all 12 components, regardless of register overlap. The product is `12 * 170 = 2040`, which exceeds the [1024-value limit](#gs-output).<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:example --></ins>

<a id="gs-so-driver"></a>

## Driver responsibilities

<ins><!-- d3d12-review-inline:begin:gs-so:editorial-20261217:0:authored:driver -->The runtime resolves semantic stream output selections against the last active shader’s output signature before [driver PSO creation](pipeline-state.md#driver-shader-objects). The [device slots](pipeline-state.md#driver-object-slots) identify the geometry shader and stream output creation DDIs.<!-- d3d12-review-inline:end:gs-so:editorial-20261217:0:authored:driver --></ins>

<a id="driver-so-binding"></a>

### Stream output target binding

<!-- d3d12-review-alert:begin:gs-so:SF-current-roles:1:authored:migration-1a7d6ac18e35b964-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Current table member | Signature | API contract |
> |---|---|---|
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0108::pfnSOSetTargets` | `PFND3D12DDI_SO_SET_TARGETS_0003` | [SOSetTargets](#sosettargets) |
> | `D3D12DDI_COMMAND_LIST_FUNCS_3D_0114::pfnSOSetTargets` | `PFND3D12DDI_SO_SET_TARGETS_0114` | [SOSetTargets](#sosettargets) |

<!-- d3d12-review-alert:end:gs-so:SF-current-roles:1:authored:migration-1a7d6ac18e35b964-0 -->

```cpp
typedef struct D3D12DDI_STREAM_OUTPUT_BUFFER_VIEW
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS BufferLocation;
    UINT64 SizeInBytes;
    D3D12DDI_GPU_VIRTUAL_ADDRESS BufferFilledSizeLocation;
} D3D12DDI_STREAM_OUTPUT_BUFFER_VIEW;

typedef VOID ( APIENTRY* PFND3D12DDI_SO_SET_TARGETS_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    _In_ UINT StartSlot,
    _In_ UINT NumViews,
    _In_reads_opt_(NumViews) CONST D3D12DDI_STREAM_OUTPUT_BUFFER_VIEW* pViews );

typedef VOID ( APIENTRY* PFND3D12DDI_SO_SET_TARGETS_0114 )(
    D3D12DDI_API_HCOMMANDLIST hApiCommandList,
    _In_ UINT StartSlot,
    _In_ UINT NumViews,
    _In_reads_opt_(NumViews) CONST D3D12DDI_STREAM_OUTPUT_BUFFER_VIEW* pViews );
```

<ins><!-- d3d12-review-inline:begin:gs-so:SF-view-values:0:authored:migration-11c0fcbec469f94b-0 -->The driver consumes `pViews` during the call and copies any values it needs afterward.<!-- d3d12-review-inline:end:gs-so:SF-view-values:0:authored:migration-11c0fcbec469f94b-0 --></ins>

<a id="pfnd3d12ddi_so_set_targets_0003"></a>

<a id="pfnd3d12ddi_so_set_targets_0114"></a>

<a id="parameters-2"></a>

#### Parameters

<!-- d3d12-review-alert:begin:gs-so:editorial-20261217:0:authored:parameters -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Parameter | Description |
> | --- | --- |
> | `hCommandList` | Driver command list for `_0003`. |
> | `hApiCommandList` | Runtime API command list handle for `_0114` ([runtime bypass](execution.md#work-command-handles)). |

<!-- d3d12-review-alert:end:gs-so:editorial-20261217:0:authored:parameters -->
