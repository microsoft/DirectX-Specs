<a id="unified-direct3d-12-specification"></a>

# Unified D3D12 specification

This specification describes D3D12 from the application programming interface (API) through the device driver interface (DDI) to the behavior of the hardware. Each chapter brings together the application, runtime and driver requirements for one topic.

**Draft:** This specification is incomplete. For topics not yet covered here, consult the [D3D12 feature specifications](../../README.md#direct3d-12) and, for inherited behavior, the [Direct3D 11.3 functional specification](../archive/D3D11_3_FunctionalSpec.htm).

## Scope

The specification describes shipped D3D12 functionality, including supported older paths, capability-dependent behavior, and relevant compatibility history.

## Chapters

<a id="devices-storage-and-execution"></a>

### Devices and execution

An application creates a device, records GPU work in command lists and submits those lists to command queues. Fences let the application coordinate work across queues and track completion on the CPU.

- [Devices, feature levels and capabilities](devices-and-capabilities.md) — create a device, query support and follow [runtime and driver initialization](devices-and-capabilities.md#runtime-driver-initialization).
- [Command queues](command-queues.md) — create queues, group them for scheduling and change their priorities.
- [Command recording and execution](execution.md) — record and submit work, check [command list type compatibility](execution.md#command-list-type-compatibility) and track completion.
- [Command list state initialization](command-list-state.md) — determine which state a command list starts with and which state a bundle inherits.

### Resources and binding

A resource provides storage for data. A view describes how to interpret that data. A root signature defines the layout of the arguments through which shaders access resources.

- [Resources and memory](resources.md)
- [Formats](formats.md)
- [Resource binding and root signatures](binding.md)
- [Resource operations](resource-operations.md) — copy, clear, resolve and discard resource contents.
- [Synchronization and barriers](synchronization.md) — order GPU accesses, make writes visible and manage texture layouts.

<a id="shared-shader-rules-and-compute"></a>
<a id="common-shader-rules-and-compute"></a>

### Shaders and pipeline state

A pipeline state object combines shaders with the fixed-function state needed to execute them. A compute dispatch runs a grid of thread groups. A graphics pipeline connects stages that produce and process primitives.

- [Numeric and data rules](numeric-and-data-rules.md)
- [Common shader internals](common-shader-internals.md)
- [Memory model](memory-model.md) **(provisional and incomplete)**
- [Pipeline state and shader linkage](pipeline-state.md)
- [Compute execution](compute.md)

### Graphics pipeline

The vertex and mesh paths produce primitives in different ways. Both can feed the same rasterizer, pixel shader and output merger.

- **Vertex path**
  - [Input assembly and vertex processing](vertex-processing.md)
  - [Tessellation: hull and domain processing](tessellation.md)
  - [Geometry shaders and stream output](geometry-shaders-and-stream-output.md)
- **Mesh path**
  - [Amplification and mesh shaders](amplification-and-mesh-shaders.md)
- **Rasterization and output**
  - [Rasterization](rasterization.md)
  - [Pixel shaders](pixel-shaders.md)
  - [Output merger](output-merger.md)

<a id="operations-and-observations"></a>

### Queries and command execution

- [Counters, queries, and predication](counters-queries-and-predication.md) — measure GPU work and conditionally execute commands.
- [Indirect execution](indirect-execution.md) — read command arguments from a buffer.
- [Meta commands](meta-commands.md) — discover and execute operations implemented by the driver.

### State objects, raytracing and work graphs

State objects combine shader libraries, exports and configuration into collections or executable programs. Raytracing pipelines and work graphs use this model. Inline raytracing lets a shader traverse an acceleration structure directly.

- [State objects](state-objects.md)
- **Raytracing**
  - [Acceleration structures](acceleration-structures.md)
  - [Ray traversal and inline raytracing](ray-traversal.md)
  - [Raytracing shader pipelines, shader tables and execution reordering](raytracing-pipelines.md)
- [Work graph execution](work-graphs.md)

### Shader delivery

[Shader delivery and caching](shader-delivery-and-caching.md) describes <ins><!-- d3d12-review-inline:begin:index:cache-input:0:modified:scope -->application cache sessions and control of the runtime and driver caches.<!-- d3d12-review-inline:end:index:cache-input:0:modified:scope --></ins>

[Advanced Shader Delivery](advanced-shader-delivery.md) lets an application use code compiled for its GPU before it runs. The process has four stages:

1. [State object databases and application identity](state-object-databases-and-identity.md) — capture creation inputs in the [published database format](state-object-database-format.md).
2. [Offline compilation](offline-compilation.md) — compile those inputs for a target adapter family using a compiler plugin.
3. [Shader cache registration](shader-cache-registration.md) — associate installed databases with an application and its components.
4. [Runtime cache discovery and compatibility selection](runtime-cache-discovery.md) — find compatible databases and look up compiled values during object creation.

### Video

[Video](video.md) introduces the video device, capability queries and the resource and protection rules common to video operations.

- [Decoding](video-decode.md)
- [Processing](video-processing.md)
- [Encoding](video-encoding.md)
  - [Capabilities and controls](video-encoding-controls.md)
  - [H.264, HEVC and AV1 codec contracts](video-encoding-codecs.md)
  - [Encoding type reference](video-encoding-types.md)
- [Motion estimation](video-motion-estimation.md)
- [Extension commands](video-extension-commands.md)

### Diagnostics and interoperability

- [Diagnostics](diagnostics.md) — configure validation, inspect messages and investigate device removal.
- [Sharing and interoperability](sharing-and-interoperability.md) — share resources and heaps across processes, devices and APIs.

### Shader appendices

The shader model determines which instructions a program can use. Individual operations may also require specific device capabilities.

- [DXBC reference](dxbc.md) — tokenized programs and instructions for shader models 4.0, 4.1, 5.0 and 5.1.
- [DXIL reference](dxil.md) — LLVM-based programs, metadata, intrinsic operations and validation for shader model 6.x.
