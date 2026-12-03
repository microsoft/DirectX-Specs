<a id="unified-direct3d-12-specification"></a>

# Unified D3D12 specification

**Status: incomplete.** The chapters are bounded, source-preserving drafts.
Existing specifications remain the reference material for functionality not
yet consolidated.

This specification describes the D3D12 API, device driver interface
(DDI), and hardware contract in chapterized Markdown. It incorporates
applicable hardware behavior from the
[Direct3D 11.3 functional specification](../archive/D3D11_3_FunctionalSpec.htm)
and integrates incremental feature specifications into an explicit description
of supported behavior.

## Scope

The specification describes shipped D3D12 functionality, including supported older
paths, capability-dependent behavior, and relevant compatibility history.

<ins><!-- d3d12-review-inline:begin:index:dxbc-scope:0:authored:corrective-scope -->DXBC shader models 4.0, 4.1, 5.0 and 5.1 are in scope.<!-- d3d12-review-inline:end:index:dxbc-scope:0:authored:corrective-scope --></ins>
Shader model availability and D3D12 applicability are distinct.

The DXIL specification and its shader model 6.x contracts are also in scope as
a supporting appendix. Common API, DDI, and hardware requirements have canonical
definitions in the main chapters, referenced by the shader appendices.
Main stage chapters describe overall behavior for both shader representations;
the DXIL appendix supplies the complete behavior reference for every intrinsic.

## Chapters

### Devices, storage and execution

| Chapter | Current coverage |
|---|---|
| [Devices, feature levels and capabilities](devices-and-capabilities.md) | Common API result codes; adapter/device/node identity; ordinary and independent creation/configuration; runtime selection and SDK lifetime; feature queries, capability catalog and driver reporting; integrated [runtime and driver initialization](devices-and-capabilities.md#runtime-driver-initialization) |
| [Resources and memory](resources.md) | Resource/heap ownership, creation/allocation and residency; reserved/tiled resource shapes, packed mips, tier access, tiling queries and queue mappings; CPU mapping and current driver sizing/create/open/destroy contracts |
| [Formats](formats.md) | Format interpretation/casting and BC1-BC7 layout/decoding; opaque sampler feedback formats; logical planes and staging representations; format support queries and selected driver reporting contracts |
| [Resource binding and root signatures](binding.md) | Descriptor heaps/tables/handles, view descriptions and creation, root arguments and signature versions, static/data promises, direct indexing, sampler extensions, APIs and selected driver contracts |
| [Command queues](command-queues.md) | <ins><!-- d3d12-review-inline:begin:index:command-queue-route:0:authored:coverage -->Queue creation, grouping and dynamic priorities; runtime and driver queue lifetimes<!-- d3d12-review-inline:end:index:command-queue-route:0:authored:coverage --></ins> |
| [Command recording and execution](execution.md) | Application and driver recording/storage lifecycle, submission transport and fence contracts, completion/lifetime and barrier interactions; [command queues](command-queues.md) and [meta commands](meta-commands.md) retain their conceptual references |
| [Command list state initialization](command-list-state.md) | Canonical creation/Reset state, bundle entry/exit, and explicit feature/operation contributions for the pinned graphics interfaces |
| [Synchronization and barriers](synchronization.md) | Common foundations; enhanced barriers first; legacy states/barriers and promotion/decay; model interoperation and driver translation |
| [Fence barriers](fence-barriers.md) | Barrier signals, scoped waits, capability and cache-coherency requirements, with common fence kinds defined in execution |

### Common shader rules and compute

<a id="shared-shader-rules-and-compute"></a>

| Chapter | Current coverage |
|---|---|
| [Numeric and data rules](numeric-and-data-rules.md) | Inherited floating-point representations/arithmetic, ULP/tolerances, normalized/integer/fixed-point/sRGB and packed-float conversions; native FP16 and scoped shader FP32 denormal control |
| [Common shader internals](common-shader-internals.md) | Common execution and DXBC/DXIL program/storage/resource models; texture addressing/filtering/LOD/anisotropy/comparison/gather, precision and shader-visible feedback; stage-specific groups/quads/helpers retain their owners |
| [Compute execution](compute.md) | Thread groups and IDs, DXBC/DXIL models, per-group TGSM allocation/lifetime, waves and quad derivatives; full Dispatch API and common grid limits |
| [Memory model](memory-model.md) | **Provisional; substantial revision required.** Relocated shader memory consistency, atomics/coherency, shader barriers and shared-access rules; not a complete general model |

### Graphics pipeline

| Chapter | Current coverage |
|---|---|
| [Pipeline state and shader linkage](pipeline-state.md) | Ordinary graphics/compute PSO descriptions and streams, supporting state, shader compatibility with root signatures, cache blobs, selection and selected driver contracts |
| [Input assembly and vertex processing](vertex-processing.md) | IA/direct draws, fetching and primitive assembly, generated IDs, VS, common interface capacities and view instancing rules, and selected driver responsibilities |
| [Tessellation: hull and domain processing](tessellation.md) | DXIL/DXBC HS models, fixed-function patterns and factor processing, precision/watertightness, patch routing, DS and selected driver responsibilities |
| [Geometry shaders and stream output](geometry-shaders-and-stream-output.md) | Invocation/streams/emission and output budgets, DXBC/DXIL models, PSO capture declarations, SO target/counter binding, whole-primitive overflow, canonical query links and selected driver responsibilities |
| [Amplification and mesh shaders](amplification-and-mesh-shaders.md) | AS/MS groups, payloads, output/connectivity/attribute/storage rules, DXIL model, DispatchMesh, view/culling/order, canonical statistics links and selected driver responsibilities |
| [Rasterization](rasterization.md) | Clipping/transforms and view selection, snapping/culling/depth bias, primitive/sample coverage, conservative rasterization and programmable sample patterns; four full setters and selected driver contracts |
| [Pixel shaders](pixel-shaders.md) | Invocation/input/interpolation and barycentric models, derivatives/quads, outputs/early tests/helpers, ROV ordering and VRS; two full setters and selected driver DDIs |
| [Output merger](output-merger.md) | Depth/stencil/bounds tests and updates, blending/logic/output masks, seven attachment/dynamic/render-pass APIs, complete selected pass access/flow and published driver contracts |

### Operations and observations

| Chapter | Current coverage |
|---|---|
| [Counters, queries, and predication](counters-queries-and-predication.md) | Query heaps/types/lifecycle and graphics/video APIs, canonical pipeline/SO statistics, GPU/CPU result resolution, queue clocks, buffer predicates and explicit current operation policies |
| [Resource operations](resource-operations.md) | Buffer/texture/tile copies, immediate buffer writes, view clears, whole/regional resolves and graphics/video discard; eighteen API entries, formatted transfer regions, marker timing and clear/feedback conversion, with selected driver contracts |
| [Indirect execution](indirect-execution.md) | Command signatures and ExecuteIndirect, inherited draw/indexed/dispatch argument behavior, tightly packed records/counts, root binding and typed-work constraints, incrementing constants, argument producers, state/context links and published driver contracts |

### State objects, raytracing and work graphs

| Chapter | Current coverage |
|---|---|
| [State objects](state-objects.md) | Common collections/libraries/exports, subobjects and association/link rules; raytracing, work graph and generic program construction, incremental addition, selected properties/program identifiers, selection and published driver contracts |
| [Acceleration structures](acceleration-structures.md) | BLAS/TLAS geometry and instances, representation/determinism, build/update/sizing, opaque storage and specialized copy/postbuild/serialization/matching; opacity-micromap construction/encoding/linkage, five APIs and published driver contracts |
| [Ray traversal and inline raytracing](ray-traversal.md) | Ray descriptions/extents, fixed-function intersection/watertightness, mask/flag/opacity/OMM behavior, complete RayQuery state/operation model and common stored-result concepts |
| [Raytracing shader pipelines, tables and execution reordering](raytracing-pipelines.md) | Six shader stages, dynamic calls/payload qualifiers, identifiers/records/table indexing, DispatchRays, recursion/stack properties and full shipped HitObject/SER behavior, with published driver responsibilities |
| [Work graph execution](work-graphs.md) | Compute node launch modes, typed/empty records, allocation/completion/sharing, graph budgets, CPU/GPU dispatch inputs, node/entrypoint reflection, published handoff and driver scheduling |

### Shader delivery

| Chapter | Current coverage |
|---|---|
| [Shader delivery and caching](shader-delivery-and-caching.md) | Application cache sessions and driver cache control; supported legacy pipeline libraries and cached blob retrieval, with storage/lifetime/compatibility and published driver contracts |
| [Advanced Shader Delivery](advanced-shader-delivery.md) | SODB inputs, offline compilation, cache delivery/registration and runtime consumption, with subordinate API, compiler plugin DDI and database format references |

### Video

| Chapter | Current coverage |
|---|---|
| [Video](video.md) | Video device/query model; decode, processing, motion estimation, opaque extensions and H.264/HEVC/AV1 encoding; subordinate API/control/codec/type/DDI references with specialist qualifications |

### Diagnostics and interoperability

| Chapter | Current coverage |
|---|---|
| [Diagnostics](diagnostics.md) | Device removal reporting/recovery and DRED settings/records; debug controller configuration, object names, InfoQueue/messages; object-scoped feature/parameter controls, live object reports and resource assertions |
| [Sharing and interoperability](sharing-and-interoperability.md) | Shared backing and NT handles; process/device/adapter and cross-API compatibility; shared resource/heap metadata creation and reflection; canonical resource/fence/state forwards and published open ABI |

### Shader appendices

| Appendix | Current coverage |
|---|---|
| [DXBC reference](dxbc.md) | Rounding instruction mappings, sampling operand layouts, LOD control forms, mapping status and clamp encodings, gather selectors and programmable gather offsets |
| [DXIL reference](dxil.md) | Fixed/ranged wave size properties and helper participation feature flag; floating-point classification overload availability; sampler feedback intrinsics and metadata; native vector buffer intrinsics, generic intrinsic forms, supported overloads, vector reductions and dot products |
