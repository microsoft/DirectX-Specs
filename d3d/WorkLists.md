<h1>D3D12 Work Lists</h1>
<h2>GPU-Driven Rendering with Dynamic Program Selection</h2>

v0.862 12/17/2026

---

- [Motivation](#motivation)
- [Work Lists Overview](#work-lists-overview)
  - [Work List Sketches](#work-list-sketches)
- [System Overview](#system-overview)
  - [Terminology](#terminology)
  - [Components](#components)
  - [Workflow](#workflow)
  - [Binding sources at record execution](#binding-sources-at-record-execution)
- [Dispatch Model](#dispatch-model)
  - [Dispatch input layout](#dispatch-input-layout)
  - [Primary record layout](#primary-record-layout)
  - [Primary-record limits](#primary-record-limits)
- [Work List Signature](#work-list-signature)
  - [Secondary-list shape](#secondary-list-shape)
  - [Per-binding source: primary list vs secondary list](#per-binding-source-primary-list-vs-secondary-list)
  - [Argument layouts and the signature objects](#argument-layouts-and-the-signature-objects)
  - [Record byte layouts](#record-byte-layouts)
    - [Per-arg natural alignment](#per-arg-natural-alignment)
    - [Record argument footprint limit](#record-argument-footprint-limit)
    - [Stride derivation](#stride-derivation)
    - [Divergence from ExecuteIndirect](#divergence-from-executeindirect)
  - [Program table slot layout](#program-table-slot-layout)
  - [Supported argument types](#supported-argument-types)
    - [Dispatch-trigger position](#dispatch-trigger-position)
  - [Per-argument-type layouts](#per-argument-type-layouts)
    - [\_INCREMENTING\_CONSTANT](#_incrementing_constant)
    - [\_DESCRIPTOR\_TABLE](#_descriptor_table)
    - [\_DISPATCH\_RAYS\_DIMENSIONS](#_dispatch_rays_dimensions)
    - [\_FIXED\_DISPATCH](#_fixed_dispatch)
    - [\_INLINE\_ROOT\_PARAMETER](#_inline_root_parameter)
    - [\_INLINE\_STATIC\_SAMPLER](#_inline_static_sampler)
    - [\_DISPATCH\_LIST\_HEADER\_POINTER](#_dispatch_list_header_pointer)
    - [\_PROGRAM\_TABLE\_POINTER](#_program_table_pointer)
    - [\_PRIMARY\_LIST\_POINTER](#_primary_list_pointer)
    - [\_PRIMARY\_RECORD\_POINTER](#_primary_record_pointer)
    - [\_SECONDARY\_LIST\_POINTER](#_secondary_list_pointer)
    - [\_SECONDARY\_RECORD\_POINTER](#_secondary_record_pointer)
    - [\_LIST\_SCOPE\_INSTRUMENTATION\_POINTER](#_list_scope_instrumentation_pointer)
    - [\_WRITE\_BUFFER\_IMMEDIATE](#_write_buffer_immediate)
    - [\_TIMESTAMP\_QUERY](#_timestamp_query)
    - [Other argument types](#other-argument-types)
  - [Root signature bindings](#root-signature-bindings)
  - [Input Assembler bindings](#input-assembler-bindings)
  - [Record strides](#record-strides)
  - [State leakage and reset](#state-leakage-and-reset)
  - [Incrementing constant semantics](#incrementing-constant-semantics)
- [Program Table](#program-table)
  - [Program table record layout](#program-table-record-layout)
  - [Subobject variation mask](#subobject-variation-mask)
  - [Program table entries](#program-table-entries)
  - [State object integration for program-table programs](#state-object-integration-for-program-table-programs)
  - [Local root signatures](#local-root-signatures)
    - [Two authoring paths](#two-authoring-paths)
    - [Why no implicit-args path for the global root signature](#why-no-implicit-args-path-for-the-global-root-signature)
    - [Storage of local root arguments](#storage-of-local-root-arguments)
    - [Rules](#rules)
  - [Raytracing pipeline programs](#raytracing-pipeline-programs)
    - [Local root arguments in raytracing-class signatures](#local-root-arguments-in-raytracing-class-signatures)
    - [Using the same RTPSO with and without Work Lists](#using-the-same-rtpso-with-and-without-work-lists)
    - [App-side flow](#app-side-flow)
  - [Populating the program table](#populating-the-program-table)
- [Binding via SetProgram](#binding-via-setprogram)
  - [Compatibility of bind type with dispatch method](#compatibility-of-bind-type-with-dispatch-method)
- [Tier 2 Dispatch Features](#tier-2-dispatch-features)
  - [MaxGraphicsPrimaryLists](#maxgraphicsprimarylists)
- [Signature Selection](#signature-selection)
  - [Uniformity constraints across program command signatures](#uniformity-constraints-across-program-command-signatures)
- [Dispatch List Continuations](#dispatch-list-continuations)
  - [Next-list pointer semantics](#next-list-pointer-semantics)
  - [Effect of continuations on per-list state](#effect-of-continuations-on-per-list-state)
- [Execution Order and State Scoping](#execution-order-and-state-scoping)
- [Compatibility and Validation](#compatibility-and-validation)
- [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks)
  - [Validation hook areas](#validation-hook-areas)
  - [Validation program table](#validation-program-table)
  - [System-generated validator pointer arg types](#system-generated-validator-pointer-arg-types)
    - [Pointer argument validation stages](#pointer-argument-validation-stages)
  - [Binding the validation program table](#binding-the-validation-program-table)
  - [Validator invocation order and barriers](#validator-invocation-order-and-barriers)
  - [Validator defensive neutralization patterns](#validator-defensive-neutralization-patterns)
    - [Instrumentation neutralization](#instrumentation-neutralization)
  - [Validation hooks in continuation chains](#validation-hooks-in-continuation-chains)
  - [Validation hooks limitations](#validation-hooks-limitations)
- [Interaction with other command-list features](#interaction-with-other-command-list-features)
  - [Predication](#predication)
  - [Bundles](#bundles)
  - [Command queue type](#command-queue-type)
  - [Render passes](#render-passes)
  - [Queries and counters](#queries-and-counters)
  - [Object lifetime](#object-lifetime)
  - [PIX and debug](#pix-and-debug)
  - [Instrumentation resources](#instrumentation-resources)
- [Resource States and Synchronization](#resource-states-and-synchronization)
- [Example](#example)
  - [GPU culling and work list emission](#gpu-culling-and-work-list-emission)
- [Progress and Timing Instrumentation](#progress-and-timing-instrumentation)
  - [Instrumentation operations](#instrumentation-operations)
  - [Timestamp domains](#timestamp-domains)
  - [Instrumentation scope](#instrumentation-scope)
  - [Empty record scopes](#empty-record-scopes)
  - [BEGIN and END semantics](#begin-and-end-semantics)
  - [List END availability](#list-end-availability)
  - [Multiple operations](#multiple-operations)
  - [Timestamp query binding and resolution](#timestamp-query-binding-and-resolution)
  - [Interaction with graphics ordering](#interaction-with-graphics-ordering)
  - [Fully ordered boundaries are not part of the feature](#fully-ordered-boundaries-are-not-part-of-the-feature)
- [Feature Tiers and Capability Queries](#feature-tiers-and-capability-queries)
  - [Tier 1](#tier-1)
  - [Tier 2](#tier-2)
- [API](#api)
  - [Device methods](#device-methods)
    - [CheckFeatureSupport](#checkfeaturesupport)
      - [CheckFeatureSupport Structures](#checkfeaturesupport-structures)
        - [D3D12\_FEATURE\_DATA\_WORK\_LISTS](#d3d12_feature_data_work_lists)
        - [D3D12\_WORK\_LISTS\_TIER](#d3d12_work_lists_tier)
    - [CreateProgramCommandSignature](#createprogramcommandsignature)
      - [CreateProgramCommandSignature Structures](#createprogramcommandsignature-structures)
        - [D3D12\_PROGRAM\_COMMAND\_SIGNATURE\_DESC](#d3d12_program_command_signature_desc)
        - [D3D12\_PROGRAM\_COMMAND\_SIGNATURE\_ARGUMENT\_DESC](#d3d12_program_command_signature_argument_desc)
        - [D3D12\_INDIRECT\_ARGUMENT\_SOURCE](#d3d12_indirect_argument_source)
        - [D3D12\_INDIRECT\_ARGUMENT\_BINDING](#d3d12_indirect_argument_binding)
    - [CreateWorkListSignature](#createworklistsignature)
      - [CreateWorkListSignature Structures](#createworklistsignature-structures)
        - [D3D12\_WORK\_LIST\_SIGNATURE\_DESC](#d3d12_work_list_signature_desc)
        - [D3D12\_WORK\_LIST\_SIGNATURE\_FLAGS](#d3d12_work_list_signature_flags)
    - [CreateWorkListSignatureArray](#createworklistsignaturearray)
      - [CreateWorkListSignatureArray Structures](#createworklistsignaturearray-structures)
        - [D3D12\_WORK\_LIST\_SIGNATURE\_ARRAY\_DESC](#d3d12_work_list_signature_array_desc)
  - [Command list methods](#command-list-methods)
    - [SetProgram](#setprogram)
      - [SetProgram Structures](#setprogram-structures)
        - [D3D12\_PROGRAM\_TYPE](#d3d12_program_type)
        - [D3D12\_WORK\_LIST\_BINDING\_TYPE](#d3d12_work_list_binding_type)
        - [D3D12\_DISPATCH\_RAYS\_DIMENSIONS](#d3d12_dispatch_rays_dimensions)
        - [D3D12\_WORK\_LIST\_RAYTRACING\_BINDING](#d3d12_work_list_raytracing_binding)
        - [D3D12\_WORK\_LIST\_BINDING](#d3d12_work_list_binding)
        - [D3D12\_WORK\_LIST\_PROGRAM\_TABLE\_BINDING](#d3d12_work_list_program_table_binding)
        - [D3D12\_WORK\_LIST\_TIMESTAMP\_QUERY\_BINDING](#d3d12_work_list_timestamp_query_binding)
        - [D3D12\_SET\_WORK\_LIST\_DESC](#d3d12_set_work_list_desc)
        - [D3D12\_SET\_WORK\_LIST\_DESC1](#d3d12_set_work_list_desc1)
    - [DispatchList](#dispatchlist)
      - [DispatchList Structures](#dispatchlist-structures)
        - [D3D12\_DISPATCH\_LIST\_DESC](#d3d12_dispatch_list_desc)
        - [D3D12\_DISPATCH\_LIST\_INPUT](#d3d12_dispatch_list_input)
        - [D3D12\_DISPATCH\_LIST\_FLAGS](#d3d12_dispatch_list_flags)
        - [Primary record headers](#primary-record-headers)
        - [D3D12\_WORK\_LIST\_PRIMARY\_RECORD](#d3d12_work_list_primary_record)
        - [D3D12\_WORK\_LIST\_INLINE\_PRIMARY\_RECORD](#d3d12_work_list_inline_primary_record)
        - [D3D12\_WORK\_LIST\_RAYTRACING\_RECORD](#d3d12_work_list_raytracing_record)
        - [D3D12\_WORK\_LIST\_INLINE\_RAYTRACING\_RECORD](#d3d12_work_list_inline_raytracing_record)
        - [Instrumentation structures](#instrumentation-structures)
    - [DispatchList1](#dispatchlist1)
      - [DispatchList1 Structures](#dispatchlist1-structures)
        - [D3D12\_DISPATCH\_LIST\_DESC1](#d3d12_dispatch_list_desc1)
        - [D3D12\_DISPATCH\_LIST\_INPUT1](#d3d12_dispatch_list_input1)
  - [Interfaces](#interfaces)
    - [ID3D12ProgramCommandSignature](#id3d12programcommandsignature)
    - [ID3D12WorkListSignature](#id3d12worklistsignature)
    - [ID3D12WorkListSignatureArray](#id3d12worklistsignaturearray)
  - [Additional state object subobjects](#additional-state-object-subobjects)
    - [Program command signature state-object subobject](#program-command-signature-state-object-subobject)
  - [Constants](#constants)
    - [D3D12\_PROGRAM\_TABLE\_MAX\_BYTE\_STRIDE](#d3d12_program_table_max_byte_stride)
- [DDI Design](#ddi-design)
  - [DDI entry points](#ddi-entry-points)
    - [Native CPU query resolution prerequisite](#native-cpu-query-resolution-prerequisite)
    - [Shared between Tier 1 and Tier 2](#shared-between-tier-1-and-tier-2)
    - [Tier 1 DDI](#tier-1-ddi)
    - [Tier 2 additions](#tier-2-additions)
    - [GPU-resident structs](#gpu-resident-structs)
    - [Per-signature binding](#per-signature-binding)
  - [Validation hooks DDI](#validation-hooks-ddi)
  - [DDI capability reporting](#ddi-capability-reporting)
- [Open Issues](#open-issues)
- [Change Log](#change-log)

---

# Motivation

D3D [ExecuteIndirect](IndirectDrawing.md) cannot switch pipeline state objects (PSOs) or programs within a call. Other graphics APIs support this often-requested capability. It matters when an algorithm uses many PSOs and only the GPU can determine which ones are active.

With `ExecuteIndirect`, the application must issue one call per possible PSO and use an indirect-argument count of 0 for each inactive PSO. This works, but processing many empty calls can starve the GPU of useful work.

> This feature is early in development.  While the spec is public, implementations are not ready.  Hopefully a preview can be available some time in 2027.

---

# Work Lists Overview

Work Lists execute GPU-resident records in one API call. Graphics and compute records can select different pipelines without CPU-side bucketing by PSO.

A [work list signature](#work-list-signature) groups the [program command signatures](#argument-layouts-and-the-signature-objects) a list can use. Each program command signature specifies where a program's arguments come from and how to read them. The application uses these layouts to write transparent argument buffers.

`WORK_LISTS_TIER_1` and above support:

- **GPU-driven program selection.** Each graphics or compute primary record indexes a GPU-resident table of program identifiers. One [`DispatchList`](#dispatchlist) call can use any mix of hundreds of PSOs of the list's executable class, without `ExecuteIndirect`-style worst-case empty calls. The application can populate the table by CPU upload, `CopyBufferRegion`, or shader UAV writes. Raytracing lists run `DispatchRays` work using the [bound RTPSO and shader tables](#raytracing-pipeline-programs) instead of a program table.

- **Per-PSO indirect-argument layouts.** PSOs in the same dispatch can use different record layouts. For example, one can update a root SRV per draw and another a per-material root constant, or they can touch different sets of root parameter slots subject to the [uniformity rules](#uniformity-constraints-across-program-command-signatures). Associating each program with its [program command signature](#createprogramcommandsignature) at state-object creation lets the driver specialize argument unpacking and root-binding updates at compile time.

- **Per-binding source choice.** Each argument declares its source. Vertex and instance counts or per-execution root parameters can vary per draw. A per-material CBV or per-batch root constant can be stored once for a batch using the same PSO, rather than duplicated in every `ExecuteIndirect` record. See [Per-binding source](#per-binding-source-primary-list-vs-secondary-list).

- **GPU-resident work description.** Record counts, records, program-table contents, and the [dispatch input header](#dispatch-input-layout) live in GPU memory. The CPU-side call descriptor gives the initial header's GPU address and the [bounds](#primary-record-limits), not the actual counts. A compute shader can generate the work within those bounds without CPU readback.

Program table entries can store **local root arguments** alongside the program identifier, like raytracing shader records. This stores per-program bindings once per PSO instead of in every record.

Every tier supports optional [instrumentation](#progress-and-timing-instrumentation): progress markers and duration measurements for an execution, a batch, or a list. Durations measured separately in different lists can be compared. Individual timestamps from those lists are not guaranteed to share a timeline.

`WORK_LISTS_TIER_2` adds two features for fully GPU-resident multi-phase pipelines, e.g. a compute culling pass that produces a draw list whose record count isn't known on the CPU:

- **Cross-class chaining.** A work list signature covers one executable class: graphics, compute, or raytracing. For a chain that mixes classes, such as a compute culling list followed by a graphics draw list, put two or more **work list signatures** (not per-PSO program command signatures) in an [`ID3D12WorkListSignatureArray`](#id3d12worklistsignaturearray). Each list selects its signature through [`SignatureIndex`](#d3d12_dispatch_list_input1), without a separate CPU call at each class transition.

- **GPU-driven chaining.** Without continuations, the CPU must either determine the number of lists up front (reading back GPU intermediate counts) or issue the maximum and let unused lists do no work. The GPU follows the current list's [`NextDispatchList`](#d3d12_dispatch_list_input1) only if [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) is set and the pointer is non-null. Shaders in one list can write the successor's record buffers and header, including that header's counts and `NextDispatchList` pointer to the following list. For an enabled continuation, the current list must set [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) and [publish the writes](#next-list-pointer-semantics) if its shaders write its own `NextDispatchList` (even to a prebuilt successor) or write the successor's inputs or data it consumes. Lists with prebuilt pointers and inputs and no such dependencies can launch without waiting for earlier lists to retire.

Together these capabilities let one [`DispatchList1`](#dispatchlist1) call run a pipeline such as several compute phases followed by drawing. Command-list state outside the per-record argument layout (render-target bindings, viewport, scissor, and depth-stencil state) is set on the CPU before the call and stays fixed across the chain. Phases that need different render-target setups still require separate dispatches.

---

## Work List Sketches

These diagrams show three workload shapes and omit the setup objects that describe each shape to the implementation. In every case, the primary records immediately follow the [dispatch input header](#dispatch-input-layout).

In this primary-only graphics list, each record selects a program table entry and carries the pipeline's arguments. The list contains two indexed draws and two mesh dispatches. The two mesh records select different entries for the same pipeline, with different local root arguments.

![Basic Work List with a Primary List](images/worklists/WorkListsPrimary.png)

A primary record can hold shared state, such as the vertex and index buffer views in the first record below, and point to secondary records with arguments for individual executions. This stores the shared state once. Each program's command signature determines which arguments are shared. Here, two programs take the dispatch-trigger arguments from secondary records. The third stores those arguments once in the primary record and reuses them for each secondary execution. The constant buffer and descriptor table are shared in one program and per-execution in another. Secondary-sourced draw, indexed-draw, or mesh-dispatch arguments must follow [other secondary arguments and precede any instrumentation](#dispatch-trigger-position).

![Work List with Secondary Lists](images/worklists/WorkListsSecondary.png)

One [`DispatchList1`](#dispatchlist1) call runs the compute, graphics, and raytracing passes shown here. Each list selects a work list signature and its paired binding. The signature determines the executable class. Compute and graphics use a program table, and raytracing uses the bound RTPSO and shader tables. The GPU advances only when the current list enables [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) and its `NextDispatchList` is non-null. For an enabled continuation, the current list must set [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) and [publish the writes](#next-list-pointer-semantics) if its shaders write that pointer (even to a prebuilt successor) or write the successor's inputs or data it consumes. Prebuilt pointers and inputs with no such dependencies need no wait.

![Work List with Continuations](images/worklists/WorkListsContinuations.png)

---

# System Overview

This section defines the dispatch components (signatures, signature arrays, program tables, and primary lists), their use on the CPU and GPU timelines, and the sources of shader-visible bindings at record execution.

---

## Terminology

Each term links to its full definition.

- **Program command signature** ([`ID3D12ProgramCommandSignature`](#createprogramcommandsignature)). The per-PSO indirect-argument layout associated with a generic program at state-object creation. It is the unit of compile-time hardware specialization. See [Argument layouts and the signature objects](#argument-layouts-and-the-signature-objects).

- **Program** (interchangeably, **PSO**). A [generic program](WorkGraphs.md#generic-programs) declared inside an [`ID3D12StateObject`](Raytracing.md#state-objects), with a [program command signature](#createprogramcommandsignature) associated to it as a subobject. Free-standing `ID3D12PipelineState*` objects are not programs in this spec. See [Program Table](#program-table) and [State object integration for program-table programs](#state-object-integration-for-program-table-programs).

- **Program table.** GPU-resident table that graphics-class and compute-class records use to select a program identifier for execution. It is distinct from raytracing **shader tables**, though the [slot layout](#program-table-slot-layout) is similar. See [Program Table](#program-table).

- **Executable class.** Each [program command signature](#createprogramcommandsignature) is classified by its dispatch-trigger argument as **graphics-class** (`_DRAW` / `_DRAW_INDEXED` / `_DISPATCH_MESH`), **compute-class** (`_DISPATCH` / `_FIXED_DISPATCH`), or **raytracing-class** (`_DISPATCH_RAYS_DIMENSIONS`). See [Dispatch Model](#dispatch-model) and [Root signature bindings](#root-signature-bindings).

- **Primary record / primary list.** A [`DispatchList`](#dispatchlist) consumes a **primary list** of **primary records** immediately following its fixed [dispatch input header](#dispatch-input-layout). Each primary record's contents depend on its work list signature's executable class and secondary-list shape, and its program command signature's per-arg source choices. See [Primary record layout](#primary-record-layout).

- **Secondary record / secondary list.** When a [program command signature](#createprogramcommandsignature) has arguments with `Source == SOURCE_SECONDARY_RECORD`, each primary record points to a **secondary list**. Each **secondary record** supplies those arguments for one execution. With no secondary-sourced arguments there is no secondary list, and [instrumentation](#instrumentation-scope) cannot create one on its own. See [Per-binding source](#per-binding-source-primary-list-vs-secondary-list).

- **LRA (local root arguments).** Values for a program's local root signature. For graphics and compute, the program table slot stores default bytes after the program identifier. Primary records, secondary records, or system-supplied values can override them per execution. Raytracing uses shader-table records without Work Lists per-record overrides. See [Local root signatures](#local-root-signatures).

- **Work list signature** ([`ID3D12WorkListSignature`](#createworklistsignature)). Per-list container that aggregates one or more program command signatures under a shared global root signature. See [Work List Signature](#work-list-signature).

- **Continuation / continuation chain** (Tier 2). The GPU follows a list's `NextDispatchList` pointer to start a continuation. The sequence of lists in one CPU-issued [`DispatchList1`](#dispatchlist1) call is the **continuation chain**. See [Dispatch List Continuations](#dispatch-list-continuations).

- **Signature array** ([`ID3D12WorkListSignatureArray`](#id3d12worklistsignaturearray), Tier 2). Aggregates one or more work list signatures. Each dispatch list in a chain picks which to use via its `SignatureIndex`. See [Signature Selection](#signature-selection).

- **GPU Timeline Validation Hooks** (Tier 2 only, debug-layer mechanism). The hooks let the implementation invoke validation compute programs on the GPU before dispatch-list record processing. They reach continuations that the GPU follows autonomously, but the CPU can record validation work only for the head list. See [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks).

---

## Components

The diagrams show CPU-created objects and the GPU-resident data consumed at execution by [`DispatchList`](#dispatchlist) or [`DispatchList1`](#dispatchlist1). The Tier 2 example uses multiple signatures. Tier 1 binds one signature and has neither per-list signature selection nor continuations. Local root arguments and the shader-record-style program table layout are available at Tier 1. See [Feature Tiers and Capability Queries](#feature-tiers-and-capability-queries).

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        CREATION-TIME OBJECTS (CPU)                         │
│                                                                            │
│ ┌──────────────────────────────┐                                           │
│ │ ID3D12WorkListSignature      │                                           │
│ │ - pProgramCommandSignatures  │                                           │
│ │   (one or more)              │                                           │
│ │ - SubobjectMask              │                                           │
│ │                              │                                           │
│ │ (primary-record stride is in │                                           │
│ │  the dispatch input; table   │                                           │
│ │  stride + slot count are in  │                                           │
│ │  the SetProgram binding)     │                                           │
│ └──────────────┬───────────────┘                                           │
│                │                                                           │
│  ┌─────────────▼──────────────────┐     ┌────────────────────────────┐     │
│  │ ID3D12ProgramCommandSignatures │     │ Generic Program(s)         │     │
│  │ "PCS" (one per PSO arg shape)  │     │  /  RTPSO shaders          │     │
│  │  - pArgumentDescs[]            │     │                            │     │
│  │ - SecondaryRecordStrideInBytes │◄────┤  + ProgramCommandSig assoc │     │
│  │  - pGlobalRootSignature        │     │  + (opt) LocalRootsig,     │     │
│  │    (optional; uniform across   │     │    declared in PCS' args   │     │
│  │     all PCSes in the WLS)      │     │    for convenience, or in  │     │
│  │                                │     │    a state-object subobject│     │
│  │                                │     │    + association           │     │
│  │                                │     │  (defined in               │     │
│  │                                │     │   ID3D12StateObject(s))    │     │
│  └────────────────────────────────┘     └────────────────────────────┘     │
│                                                                            │
│  Direct-bind path (Tier 1+; Tier 2 when no validation hooks attached):     │
│      bind ID3D12WorkListSignature directly via SetProgram                  │
│      (D3D12_PROGRAM_TYPE_WORK_LIST)                                        │
│                                                                            │
│  Array bind path (Tier 2 only; required for multi-signature, also          │
│  required for single-signature with GPU Timeline Validation Hooks):        │
│      CreateWorkListSignatureArray(                                         │
│          { NumSignatures, pSignatures[] } )    (NumSignatures >= 1)        │
│              │                                                             │
│              ▼                                                             │
│      ID3D12WorkListSignatureArray                                          │
│      (then bind via SetProgram,                                            │
│       D3D12_PROGRAM_TYPE_WORK_LIST1)                                       │
│                                                                            │
│  (Lists in a Tier 2 continuation chain pick from pSignatures via           │
│   SignatureIndex, switching modes between continuations.)                  │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

> Abbreviations in diagram: PCS = program command signature; WLS = work list signature; PSO = pipeline state object; RTPSO = raytracing pipeline state object.

Legend for the components diagram:

- **Generic Program(s) / RTPSO shaders**: each is a shader entity declared in an `ID3D12StateObject` that carries a program command signature association. Graphics-class / compute-class: a generic-program subobject, reached into a program table by program identifier. Raytracing-class: the raytracing shaders a dispatch invokes (raygen / miss / hit-group / callable), reached through the standard shader tables in the SetProgram-bound [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding). Other shaders in the same RTPSO may carry a different association or none. The diagram draws one box for compactness. See [State object integration for program-table programs](#state-object-integration-for-program-table-programs) and [Raytracing pipeline programs](#raytracing-pipeline-programs).
- **`ID3D12WorkListSignature`**: the per-list container. References one or more `ID3D12ProgramCommandSignature`s via `pProgramCommandSignatures[]` plus a `SubobjectMask` that selects which state-object subobjects may vary across the associated programs. The contained PCSes must agree on their [secondary-list shape](#secondary-list-shape). Primary-list stride travels with each [`DispatchList`](#dispatchlist) call in [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input). Program-table per-slot stride and slot count travel with each [`SetProgram`](#setprogram) bind in [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding) (for non-raytracing signatures).
- **`ID3D12ProgramCommandSignature`**: the per-PSO equivalent of `ExecuteIndirect`'s `ID3D12CommandSignature`, not a globally bound layout. It carries `pArgumentDescs[]` (including each argument's `Type`, `Source`, and `Binding`), `SecondaryRecordStrideInBytes`, and an optional `pGlobalRootSignature`. When present, the global root signature is shared within the work list signature. See [Uniformity constraints](#uniformity-constraints-across-program-command-signatures). The arguments declare the sources and destination root signature slots. The global and local root signatures supply the rest of the binding layout. Declare the local root signature inline with [`_INLINE_*` args](#supported-argument-types), or explicitly through a `D3D12_LOCAL_ROOT_SIGNATURE` subobject and `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`. See [Local root signatures](#local-root-signatures).
- **`+ ProgramCommandSig assoc`** (arrow `◄─────`): the `ID3D12StateObject` associates a program command signature with the shaders Work Lists dispatches, through `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`. See [Default associations](Raytracing.md#default-associations) for the shorthand commonly used to cover all shaders in an RTPSO. The association supplies the layout for compile-time hardware specialization. Graphics-class and compute-class programs with this association are exclusive to Work Lists. The same RTPSO can serve Work Lists and ordinary `DispatchRays`, but only raytracing shaders a work list dispatch actually invokes need the selected program command signature. See [State object integration for program-table programs](#state-object-integration-for-program-table-programs) and [Using the same RTPSO with and without Work Lists](#using-the-same-rtpso-with-and-without-work-lists).
- **`+ (opt) LocalRootsig`**: optional per-PSO binding space, separate from the shared global root signature. For graphics and compute, the runtime can synthesize a local root signature from [`_INLINE_*` args](#supported-argument-types) and add a subobject covering the associated shaders. The explicit `D3D12_LOCAL_ROOT_SIGNATURE` and `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION` path works for all classes, with the usual per-export and default associations. Raytracing supports only the explicit path ([rule 21](#compatibility-and-validation)). Graphics and compute store local root arguments in the program table slot after the program identifier. See [Local root signatures](#local-root-signatures) for which bytes go there. Raytracing uses standard shader-table records in the bound [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding).
- **`pSignature` / `pSignatures[i]`**: the bound work list signature (single in the direct-bind path, or selected by `SignatureIndex` from the bound signature array in the array-bind path). See [Binding via SetProgram](#binding-via-setprogram) for the two bind paths and [Uniformity constraints](#uniformity-constraints-across-program-command-signatures) for what signatures in an array must share.

Once these objects are bound with [`SetProgram`](#setprogram), [`DispatchList`](#dispatchlist) or [`DispatchList1`](#dispatchlist1) reads the per-list inputs from GPU memory. The diagram shows the Tier 2 header:

```
┌────────────────────────────────────────────────────────────────────────────┐
│                       GPU-RESIDENT DATA                                    │
│                                                                            │
│                                 ┌────────────────────────────────────────┐ │
│                                 │ D3D12_DISPATCH_LIST_INPUT1 header      │ │
│                                 │   NumPrimaryRecords                    │ │
│                                 │   PrimaryRecordStrideInBytes           │ │
│                                 │   Flags                                │ │
│                                 │   SignatureIndex = i (Tier 2)          │ │
│                                 │   NextDispatchList (Tier 2)            │ │
│                                 │   NumListScopeInstrumentationOperations│ │
│                                 │   ReservedPadding = 0                  │ │
│                                 │   ListScopeInstrumentationOperations   │ │
│                                 ├────────────────────────────────────────┤ │
│   ┌──────────────────────────┐  │ Primary List (immediately at byte 40)  │ │
│   │ Program Table[i]         │  │                                        │ │
│   │ (SetProgram-bound;       │  │ (D3D12_WORK_LIST_PRIMARY_RECORD[])     │ │
│   │  pBindings[i])           │  │                                        │ │
│   │ ┌──────────────────────┐ │  │ ┌────────────────────────────────────┐ │ │
│   │ │ slot 0: id(A) │ args │ │  │ │ [0] ProgramTableIndex      = 0     │ │ │
│   │ │ slot 1: id(B) │ args │ │  │ │     NumSecondaryRecords    = 12    │ │ │
│   │ │ slot 2: stale record │ │  │ │     SecondaryRecords ──┐           │ │ │
│   │ │ slot 3: id(C) │ args │ │  │ ├────────────────────────┼───────────┤ │ │
│   │ └──────────────────────┘ │  │ │ [1] ProgramTableIndex  │  = 3      │ │ │
│   └──────────────────────────┘  │ │     NumSecondaryRecords│  = 8      │ │ │
│                                 │ │     SecondaryRecords ──┼──┐        │ │ │
│                                 │ │     MyMaterialSRV      │  │= 0xFFFF│ │ │
│                                 │ └────────────────────────┼──┼────────┘ │ │
│                                 └──────────────────────────┼──┼──────────┘ │
│                                                            │  │            │
│            ┌───────────────────────────────────────────────┘  │            │
│            │                                  ┌───────────────┘            │
│   ┌────────▼─────────────────────┐  ┌─────────▼────────────────────┐       │
│   │ Secondary list (12 entries)  │  │ Secondary list (8 entries)   │       │
│   │ ┌──────────────────────────┐ │  │ ┌──────────────────────────┐ │       │
│   │ │ [0]                      │ │  │ │ [0]                      │ │       │
│   │ │   MyMaterialSRV= 0xAAAA  │ │  │ │   VertexCount  = 32      │ │       │
│   │ │   VertexCount  = 64      │ │  │ │   InstanceCount= 4       │ │       │
│   │ │   InstanceCount= 1       │ │  │ │   StartVertex  = 0       │ │       │
│   │ │   StartVertex  = 0       │ │  │ │   StartInstance= 0       │ │       │
│   │ │   StartInstance= 0       │ │  │ ├──────────────────────────┤ │       │
│   │ │   MyTintColor  = 0xC0FFEE│ │  │ │ [1]                      │ │       │
│   │ ├──────────────────────────┤ │  │ │   ... (and 6 more)       │ │       │
│   │ │ [1]                      │ │  │ └──────────────────────────┘ │       │
│   │ │   ... (and 10 more)      │ │  └──────────────────────────────┘       │
│   │ └──────────────────────────┘ │                                         │
│   └──────────────────────────────┘                                         │
└────────────────────────────────────────────────────────────────────────────┘
```

Legend for the GPU-resident diagram:

- **`id(A)`, `id(B)`, `id(C)`**: program identifiers obtained via `ID3D12StateObjectProperties1::GetProgramIdentifier`. Slot 2's "stale record" may hold an invalid identifier, such as one whose program has been deleted, provided no executing list references that slot.
- **Program table stride**: the per-slot stride is the `Table.StrideInBytes` field of the [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding) supplied at [`SetProgram`](#setprogram) time, app-chosen as `0` or at least `sizeof(D3D12_PROGRAM_IDENTIFIER) = 32` bytes. A `0` stride is the broadcast form (every index resolves to the single record at the table's start address). When the stride is `32`, the table reduces to identifier-only records (no local root arguments).
- **`args`** in each slot: the local root arguments payload, packed exactly per the local root signature associated (in the state object) with the program identified by that slot. See [Local root signatures](#local-root-signatures).
- **Primary list**: starts immediately after the [dispatch input header](#dispatch-input-layout), at byte 40 for the Tier 2 header shown (byte 24 for Tier 1). Each entry is a [primary record](#primary-record-layout) using the [`D3D12_WORK_LIST_PRIMARY_RECORD`](#d3d12_work_list_primary_record) hybrid header (`ProgramTableIndex`, `NumSecondaryRecords`, `SecondaryRecords`). Every PCS in this work list signature has secondary-sourced arguments. Some entries (like `[1]` in this diagram) also carry inline primary-sourced arg payload after the record header (the `MyMaterialSRV = 0xFFFF` shown), packed in the signature's `pArgumentDescs` order.
- **Secondary lists**: each `SecondaryRecords` pointer resolves to a buffer of secondary records whose layout (`SecondaryRecordStrideInBytes` and the per-arg byte packing) comes from the [program command signature](#createprogramcommandsignature) associated with the PSO that primary record's `ProgramTableIndex` selects. **Different primary records pointing at different PSOs can have secondary lists with different shapes and strides.** The example uses this freedom:
  - Primary record `[0]` selects a PSO whose program command signature sources `MyMaterialSRV` per-execution (it appears in every secondary record) and also has an extra `MyTintColor` arg unique to this PSO (via [`Binding == LOCAL_ROOT_SIGNATURE`](#d3d12_indirect_argument_binding), which doesn't participate in cross-program command signature uniformity).
  - Primary record `[1]` selects a PSO whose program command signature sources `MyMaterialSRV` from the primary record (the inline `MyMaterialSRV = 0xFFFF` shown there), so its secondary records don't carry that arg at all and the secondary stride is smaller.
  - Both program command signatures share the same global root signature and touch the same global root parameters (uniformity satisfied for global-bound args), but they differ in per-arg `Source` choice and in their local-root-sig-bound extra args.

  Each buffer holds `NumSecondaryRecords` records. Primary record `[0]` carries 12 secondary records (only the first two are drawn), and primary record `[1]` carries 8. The buffers are app-allocated GPU memory.
- **Tier 2 markers**: the diagram shows the Tier 2 [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) header. The Tier 1 [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input) header lacks the fields marked `(Tier 2)`, `SignatureIndex` and `NextDispatchList`. Tier 1 binds a single signature, so there is no index to read.
- **`= i`** (next to `SignatureIndex`, Tier 2, also shown as `[i]` on the Program Table box): `i` is this list's `SignatureIndex`. It selects both the signature from the SetProgram-bound `pSignatures[]` and the matching [tagged binding](#d3d12_work_list_binding) from `pBindings[]`. The binding is the `ProgramTable` member shown here for graphics or compute, or the `pRaytracing` member for raytracing, which supplies an RTPSO and shader tables instead of a program table. See [Signature Selection](#signature-selection) for the array-bind setup. Tier 1 and Tier 2 direct bind have a single signature and binding: Tier 1's header has no `SignatureIndex` field, and Tier 2 direct bind requires `SignatureIndex == 0`.
- **Continuation** (Tier 2, not drawn): when `Flags` includes [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) and `NextDispatchList` is non-null, the GPU continues with the [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) header at that address and repeats the diagram for it. That header may select a different signature, including one of a different executable class. See [Dispatch List Continuations](#dispatch-list-continuations). The Tier 1 header has no `NextDispatchList` field.

---

## Workflow

The diagram below shows the order of operations across the CPU and GPU timelines.

```
                    ┌──────────────────────────────────────────┐
                    │           Application (CPU)              │
                    │                                          │
                    │  1. Create one or more                   │
                    │     ID3D12ProgramCommandSignatures (per- │
                    │     PSO arg layouts, per-arg Source +    │
                    │     Binding, optional GlobalRootSig and  │
                    │     LocalRootSig via inline args or      │
                    │     subobject).                          │
                    │  2. Create one or more                   │
                    │     ID3D12WorkListSignatures, each       │
                    │     wrapping a set of ProgramCommand-    │
                    │     Signatures plus a SubobjectMask      │
                    │     (compile-time HW spec input).        │
                    │  3. Create State Object(s) containing    │
                    │     generic programs (VS/PS, CS, MS)     │
                    │     each associated with one Program-    │
                    │     CommandSignature subobject.          │
                    │     GlobalRootSig: one, shared across    │
                    │     all ProgramCommandSigs in the        │
                    │     WorkListSig. LocalRootSig: per       │
                    │     ProgramCommandSig, declared inline   │
                    │     via _INLINE_* args or via state-     │
                    │     object subobject.                    │
                    │     For RT, build an RTPSO with the      │
                    │     program command signature subobject  │
                    │     associated with the raytracing       │
                    │     shaders the dispatch invokes.        │
                    │  4. (Tier 2 array bind path only)        │
                    │     CreateWorkListSignatureArray with    │
                    │     ID3D12WorkListSignature*s in         │
                    │     pSignatures[]. Required for multi-   │
                    │     signature dispatch and for single-   │
                    │     signature dispatch with GPU Timeline │
                    │     Validation Hooks. Skip on Tier 1 or  │
                    │     when binding one signature directly  │
                    │     with no validation hooks.            │
                    │  5. Source GPU memory for the dispatch   │
                    │     header + trailing primary list,      │
                    │     secondary lists                      │
                    │     (if any), and program table (non-RT  │
                    │     only; RT uses SetProgram-bound RTPSO │
                    │     + shader tables instead). Either CPU │
                    │     pre-allocation or GPU-timeline sub-  │
                    │     allocation works; step 7 fills the   │
                    │     memory.                              │
                    └──────────────┬───────────────────────────┘
                                   │
                    ┌──────────────▼───────────────────────────┐
                    │  6. Command List Recording (CPU)         │
                    │                                          │
                    │  SetProgram (bind signature or array).   │
                    │  Record GPU passes that write program    │
                    │  tables or RT shader tables before this  │
                    │  SetProgram (see step 7).                │
                    │                                          │
                    │  Set persistent global root params and   │
                    │  IA bindings the records do not          │
                    │  override (CPU-state inherited per the   │
                    │  class-separated binding sets).          │
                    └──────────────┬───────────────────────────┘
                                   │
                    ┌──────────────▼───────────────────────────┐
                    │  7. Populate GPU-Resident Inputs         │
                    │                                          │
                    │  Each input is app-owned GPU memory and  │
                    │  may be filled however the app wants,    │
                    │  CPU map+copy, CopyBufferRegion upload,  │
                    │  shader UAV writes, or any mix.          │
                    │  Inputs the implementation reads:        │
                    │   - program table (non-RT signatures;    │
                    │     often CPU-uploaded once at init;     │
                    │     can be shader-written too) OR        │
                    │     RTPSO + shader tables (raytracing-   │
                    │     class signatures; bound at SetProgram│
                    │     time, no per-call upload)            │
                    │   - secondary lists (per-execution arg   │
                    │     bytes per the signature)             │
                    │   - primary list (records pointing at    │
                    │     the secondary lists and selecting    │
                    │     program-table slots)                 │
                    │   - the outer D3D12_DISPATCH_LIST_INPUT  │
                    │     header: NumPrimaryRecords,           │
                    │     PrimaryRecordStrideInBytes, Flags;   │
                    │     Tier 2 adds SignatureIndex and       │
                    │     NextDispatchList. Both carry the     │
                    │     list-scope instrumentation fields    │
                    │     (see Dispatch input layout below).   │
                    │                                          │
                    │  Before DispatchList, make each input    │
                    │  available for dispatch reads and any    │
                    │  shader accesses it needs. Writes        │
                    │  to program tables and RT shader tables  │
                    │  must finish before SetProgram executes  │
                    │  on the GPU (rules 14 and 18).           │
                    └──────────────┬───────────────────────────┘
                                   │
                    ┌──────────────▼───────────────────────────┐
                    │  8. DispatchList / DispatchList1 (GPU)   │
                    │                                          │
                    │  Implementation reads the dispatch list  │
                    │  input, selects the work list signature  │
                    │  (bound on Tier 1, or via SignatureIndex │
                    │  on Tier 2) and its SetProgram-bound     │
                    │  binding (program table for graphics or  │
                    │  compute, RTPSO + shader tables for      │
                    │  raytracing), walks the primary list,    │
                    │  fetches each primary record's secondary │
                    │  records (when applicable), and executes │
                    │  them with the program command           │
                    │  signature's argument layout for each.   │
                    │                                          │
                    │  (Tier 2) If _ALLOW_NEXT_DISPATCH_LIST_  │
                    │  CONTINUATION is set, the GPU reads      │
                    │  NextDispatchList and, if non-null,      │
                    │  starts the next list under the original │
                    │  call's bounds. The read may happen at   │
                    │  any time unless _END_WITH_WAIT_FOR_     │
                    │  COMPLETION is set, which defers it      │
                    │  until this list and all earlier lists   │
                    │  in the call retire and any requested    │
                    │  flush completes. The next list's data   │
                    │  must already be valid. Shaders here may │
                    │  write that data, or this list's own     │
                    │  NextDispatchList, only if the wait is   │
                    │  set and their writes are published      │
                    │  (globally coherent writes or            │
                    │  _END_WITH_MEMORY_FLUSH). The            │
                    │  SetProgram-bound bindings (program      │
                    │  tables, raytracing bindings, validation │
                    │  program table) are immutable for the    │
                    │  entire chain (Compatibility rules 14    │
                    │  and 18).                                │
                    └──────────────────────────────────────────┘
```

> Abbreviations in diagram: PSO = pipeline state object; RT = raytracing; RTPSO = raytracing pipeline state object; HW = hardware; IA = input assembler.

At command-list recording time, the application supplies a CPU-side [`D3D12_DISPATCH_LIST_DESC`](#d3d12_dispatch_list_desc) or [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1) to the dispatch method. Its values are copied during the call. The GPU-resident work in steps 7 and 8 uses the recorded header address and bounds without retaining the caller's descriptor storage.

---

## Binding sources at record execution

A **program command signature**'s argument list identifies the slots that records or the system override, where those bytes come from, and which root signature each targets. On the implicit path, it also declares the local root signature. The root signatures complete the binding layout:

- `pGlobalRootSignature` declares every global slot. Slots that no argument overrides take their values from command-list state.
- On the explicit path, a separate state-object subobject declares the local root signature.
- On the implicit path, the arguments declare every local slot, including slots whose values come from the program-table record (`Source == _PROGRAM_TABLE_RECORD`). The program-table record supplies their values, not their declarations.

Every shader-visible binding slot lives in one of two root signatures, and gets its per-execution value from one of two sources for that scope:

```
                            ┌──────────────────────────────┬──────────────────────────────┐
                            │  PER-EXECUTION OVERRIDE      │  STATIC DEFAULT              │
                            │  (per-record arg present)    │  (no per-record arg)         │
┌───────────────────────────┼──────────────────────────────┼──────────────────────────────┤
│ GlobalRootSig             │  per-record arg's bytes,     │  command-list root state     │
│ (shared across all        │  from primary/secondary      │  (set via SetGraphicsRoot*   │
│ ProgramCommandSigs in the │  record or system;           │  or SetComputeRoot* before   │
│ WorkListSig)              │  Binding == GlobalRootSig    │  DispatchList; preserved     │
│                           │                              │  at end-of-call)             │
├───────────────────────────┼──────────────────────────────┼──────────────────────────────┤
│ LocalRootSig (per-program;│  per-record arg's bytes, from│  program-table record bytes  │
│ each program owns its own;│  primary/secondary record or │  (LRA tail in program-table  │
│ authored inline via       │  system; Binding ==          │  slot). Implicit-LRS:        │
│ _INLINE_ROOT_PARAMETER /  │  LocalRootSig (or            │  _INLINE_ROOT_PARAMETER +    │
│ _INLINE_STATIC_SAMPLER    │  _INLINE_ROOT_PARAMETER with │  Source=_PROGRAM_TABLE_RECORD│
│ args, OR via state-object │  non-_PROGRAM_TABLE_RECORD   │  or _INLINE_STATIC_SAMPLER + │
│ D3D12_LOCAL_ROOT_SIGNATURE│  Source)                     │  Source=_STATIC for baked-in │
│ subobject + association)  │                              │  static samplers.            │
├───────────────────────────┼──────────────────────────────┼──────────────────────────────┤
│ LocalRootSig (raytracing) │  not available; RT-class     │  shader-table record bytes   │
│ (RT-class shaders use the │  PCSes cannot have LRS args  │  (standard raytracing        │
│ explicit-LRS path via     │                              │  shader-record layout, see   │
│ state-object subobject +  │                              │  Local root arguments in     │
│ association)              │                              │  raytracing-class signatures)│
└───────────────────────────┴──────────────────────────────┴──────────────────────────────┘
```

> Abbreviations in diagram: PCS = program command signature; LRA = local root arguments; RT = raytracing.

At record execution, the program sees the resolved values of the global and local root signature slots it uses, not the sources of those values.

Notes on each cell:

- **global root signature / per-execution override**: a program command signature arg with `Binding == _GLOBAL_ROOT_SIGNATURE` and `Source == _PRIMARY_RECORD` / `_SECONDARY_RECORD` / `_SYSTEM` provides the bytes for that global root signature slot per execution. The arg's `RootParameterIndex` selects the slot in the shared `pGlobalRootSignature`.

- **global root signature / static default**: slots without per-record overrides retain the command-list values set before [`DispatchList`](#dispatchlist) through `SetGraphicsRoot*` or `SetComputeRoot*`. `DispatchList` does not modify them. See [State leakage and reset](#state-leakage-and-reset) for slots that records do update.

- **local root signature / per-execution override**: an argument targeting the local root signature with `Source == _PRIMARY_RECORD` / `_SECONDARY_RECORD` / `_SYSTEM` provides that local slot's bytes for each execution. On the explicit path, this is a conventional argument type (`_CONSTANT`, `_CONSTANT_BUFFER_VIEW`, and so on) with `Binding == _LOCAL_ROOT_SIGNATURE`. On the implicit path, it is an [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) argument. Because each program has its own local root signature, these overrides let bindings vary per PSO, the central capability that local root signatures provide. A conventional local argument occupies the same record bytes as its global counterpart (see [Record byte layouts](#record-byte-layouts)). It is never zero-sized.

- **local root signature / static default (graphics-class and compute-class, explicit path):** Bytes not overridden by a conventional per-execution argument come automatically from the program-table slot's LRA tail. There is no per-argument `_PROGRAM_TABLE_RECORD` source on this path.

- **local root signature / static default (graphics-class and compute-class, implicit path):** The program command signature declares every local slot inline. An [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) argument with `Source == _PROGRAM_TABLE_RECORD` takes its value from the LRA tail. For root constants, it takes only its declared DWORD sub-range. Other sub-ranges of the same slot can use per-execution overrides. An [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) with `Source == _STATIC` is baked into the local root signature at program command signature creation and has no per-execution byte payload.

- **local root signature / static default (raytracing-class):** Local root arguments come from shader-table records, as shown in the bottom row of the diagram. Work Lists provides no per-execution overrides (validation rule 21).

> Vertex/index buffer bindings follow the same partition: per-record args feed the slots a signature explicitly binds, and command-list state (whatever the application set via `IASetVertexBuffers` / `IASetIndexBuffer` before [`DispatchList`](#dispatchlist)) feeds the rest. See [Input Assembler bindings](#input-assembler-bindings).

The [uniformity constraints](#uniformity-constraints-across-program-command-signatures) keep the same set of global slots overridden, within each binding set, across every program command signature one call can use, including every signature in a Tier 2 array. Compute and raytracing share the compute root binding set and must agree on that set of slots. Graphics uses an independent binding set. Signatures can still choose independently whether each override comes from the primary record, the secondary record, or the system.

Within a work list signature, each program can have its own local root signature contents and size, even when programs share a program command signature. Each program command signature sets its own split between per-execution overrides and static defaults.

---

# Dispatch Model

[`DispatchList`](#dispatchlist) (Tier 1) and [`DispatchList1`](#dispatchlist1) (Tier 2) execute per-program batches described in GPU memory. Each method requires a pointer to a CPU-side [`D3D12_DISPATCH_LIST_DESC`](#d3d12_dispatch_list_desc) or [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1), respectively. The application supplies the initial GPU header address and sizing bounds in the descriptor. At execution, the implementation reads the counts, records, program selection, and (at Tier 2) signature selection and continuations from GPU memory. An upstream compute pass can supply that data without CPU readback.

The command list must have a [work list signature](#work-list-signature) bound via [`SetProgram`](#setprogram) before the call. Tier 1 binds a single signature directly via [`D3D12_PROGRAM_TYPE_WORK_LIST`](#d3d12_program_type). Tier 2 additionally supports the array bind path ([`D3D12_PROGRAM_TYPE_WORK_LIST1`](#d3d12_program_type) with [`ID3D12WorkListSignatureArray`](#createworklistsignaturearray)) for multi-signature dispatch and for single-signature dispatch with [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks). The global root signature on the bound signature applies to every record.

The primary list immediately follows a fixed header containing its record count, byte stride, and per-list [`D3D12_DISPATCH_LIST_FLAGS`](#d3d12_dispatch_list_flags). Tier 1 uses [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input). Tier 2 uses [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1), which adds `SignatureIndex` and `NextDispatchList`. Either header can reference [list-scope instrumentation](#progress-and-timing-instrumentation). The program table remains in the binding supplied by [`SetProgram`](#setprogram).

---

## Dispatch input layout

The `DispatchListInput` member of [`D3D12_DISPATCH_LIST_DESC`](#d3d12_dispatch_list_desc) / [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1) addresses the fixed GPU header, not the first primary record. Each header starts at an 8-byte-aligned GPU virtual address. The primary-record array follows immediately at `DispatchListInput + sizeof(header)`, with no intervening gap or separately supplied primary-list address:

| Field | Tier 1 byte offset | Tier 2 byte offset | Size |
|---|---|---|---|
| [`NumPrimaryRecords`](#d3d12_dispatch_list_input) (`UINT`) | 0 | 0 | 4 bytes |
| [`PrimaryRecordStrideInBytes`](#d3d12_dispatch_list_input) (`UINT`) | 4 | 4 | 4 bytes |
| [`Flags`](#d3d12_dispatch_list_flags) (shared enum) | 8 | 8 | 4 bytes |
| [`SignatureIndex`](#d3d12_dispatch_list_input1) (`UINT`) | absent | 12 | 4 bytes |
| [`NextDispatchList`](#d3d12_dispatch_list_input1) | absent | 16 | 8 bytes |
| [`NumListScopeInstrumentationOperations`](#d3d12_dispatch_list_input) (`UINT`) | 12 | 24 | 4 bytes |
| [`ReservedPadding`](#d3d12_dispatch_list_input1) (must be 0) | absent | 28 | 4 bytes |
| [`ListScopeInstrumentationOperations`](#d3d12_dispatch_list_input) | 16 | 32 | 8 bytes |
| **End of header / first primary record** | **24** | **40** | |

[`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input) is exactly 24 bytes. [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) is exactly 40. Both start with the same count, stride, and flags. In Tier 1, the list operation count follows the flags and aligns the following GPU address without padding. In Tier 2, [`SignatureIndex`](#d3d12_dispatch_list_input1) precedes the naturally aligned 8-byte [`NextDispatchList`](#d3d12_dispatch_list_input1), and [`ReservedPadding`](#d3d12_dispatch_list_input1) aligns the operation-array address. Both header sizes are multiples of 8, so the first primary record is aligned without a gap. C++, HLSL, and the [DDI mirrors](#gpu-resident-structs) use these same offsets and sizes.

[`PrimaryRecordStrideInBytes`](#d3d12_dispatch_list_input) is a 32-bit `UINT` field (`uint32_t` in HLSL). Its value directly specifies the byte stride between primary records. There is no separate effective-stride extraction.

For primary-record index `i` in `[0, NumPrimaryRecords)`, the GPU virtual address is `DispatchListInput + sizeof(header) + UINT64(i) * PrimaryRecordStrideInBytes`, using the header type of the dispatch entry point. The header and trailing primary records occupy a contiguous GPU virtual address span. The primary-record stride includes each record's own [header](#primary-record-layout), inline argument bytes, and trailing padding, not the dispatch input header.

When [`NumPrimaryRecords`](#d3d12_dispatch_list_input) is `0`, the implementation reads no primary records and requires no trailing record storage. It ignores [`PrimaryRecordStrideInBytes`](#d3d12_dispatch_list_input), whose value is unconstrained. The [list-scope instrumentation requirements](#instrumentation-scope), Tier 2's zero [`ReservedPadding`](#d3d12_dispatch_list_input1), and Tier 2 [continuation rules](#dispatch-list-continuations) still apply. Synthesizing a [validator pointer](#_primary_list_pointer) to the nominal array start neither reads nor requires storage there.

Each Tier 2 continuation starts at its own header, addressed by [`NextDispatchList`](#d3d12_dispatch_list_input1), and has its own immediately following primary list. Headers in a chain need not be adjacent to each other. [Secondary lists](#per-binding-source-primary-list-vs-secondary-list) remain independently addressed by their primary records, and [program-table storage](#program-table) is unchanged.

---

## Primary record layout

Each entry of the primary list immediately following the [dispatch input header](#dispatch-input-layout) is a **primary record**. For non-raytracing-class signatures, a primary record carries the program-table index for the program to execute, optionally a pointer to a secondary list of secondary records, and optionally inline primary-sourced argument bytes. For raytracing-class signatures, the RTPSO is bound at [`SetProgram`](#setprogram) time so the program-table-index field is dropped. For raytracing-class signatures, the primary record carries just the optional secondary-list pointer plus inline primary-sourced argument bytes. The work list signature's executable class and [secondary-list shape](#secondary-list-shape) select one fixed header for every primary record in the list. The selected program's PCS determines its inline argument layout.

| Signature class | Secondary-list shape | Primary record struct |
|---|---|---|
| Graphics / Compute | Fully inline | [`D3D12_WORK_LIST_INLINE_PRIMARY_RECORD`](#primary-record-headers) |
| Graphics / Compute | Hybrid | [`D3D12_WORK_LIST_PRIMARY_RECORD`](#primary-record-headers) |
| Raytracing | Fully inline | [`D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD`](#primary-record-headers) |
| Raytracing | Hybrid | [`D3D12_WORK_LIST_RAYTRACING_RECORD`](#primary-record-headers) |

For each layout, the inline arg payload (when present) follows the fixed header in memory, packed in `pArgumentDescs` order. The total size of each primary record (header plus any inline tail plus trailing pad) is `PrimaryRecordStrideInBytes`.

The byte layouts are:

**Hybrid** uses the [`D3D12_WORK_LIST_PRIMARY_RECORD`](#primary-record-headers) header when the program command signature for the selected PSO is [hybrid](#secondary-list-shape), with at least one non-instrumentation `SOURCE_SECONDARY_RECORD` arg.

| Bytes | Field |
|---|---|
| `[0..3]`   | `ProgramTableIndex` (UINT) |
| `[4..7]`   | `NumSecondaryRecords` (UINT) |
| `[8..15]`  | `SecondaryRecords` (`D3D12_GPU_VIRTUAL_ADDRESS`) |
| `[16..]`   | inline primary-sourced arg payload (in `pArgumentDescs` order, filtered to `SOURCE_PRIMARY_RECORD`). Omitted when no args are `SOURCE_PRIMARY_RECORD` |

**Fully inline** uses the [`D3D12_WORK_LIST_INLINE_PRIMARY_RECORD`](#primary-record-headers) header when the program command signature for the selected PSO has no `SOURCE_SECONDARY_RECORD` args.

| Bytes | Field |
|---|---|
| `[0..3]`  | `ProgramTableIndex` (UINT) |
| `[4..]`   | inline primary-sourced arg payload (in `pArgumentDescs` order, filtered to `SOURCE_PRIMARY_RECORD`). Omitted when no args are `SOURCE_PRIMARY_RECORD` |

**Raytracing-class hybrid** uses the [`D3D12_WORK_LIST_RAYTRACING_RECORD`](#primary-record-headers) header when the raytracing-class program command signature is [hybrid](#secondary-list-shape), with at least one non-instrumentation `SOURCE_SECONDARY_RECORD` arg. There is no `ProgramTableIndex`. Raytracing-class signatures use the RTPSO bound at [`SetProgram`](#setprogram) rather than a program table.

| Bytes | Field |
|---|---|
| `[0..3]`   | `NumSecondaryRecords` (UINT) |
| `[4..7]`   | (padding for 8-byte alignment of the next field) |
| `[8..15]`  | `SecondaryRecords` (`D3D12_GPU_VIRTUAL_ADDRESS`) |
| `[16..]`   | inline primary-sourced arg payload (in `pArgumentDescs` order, filtered to `SOURCE_PRIMARY_RECORD`). Omitted when no args are `SOURCE_PRIMARY_RECORD` |

**Raytracing-class fully inline** uses the layout-only marker type [`D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD`](#primary-record-headers) when the raytracing-class program command signature has no `SOURCE_SECONDARY_RECORD` args. No fixed header at all.

| Bytes | Field |
|---|---|
| `[0..]`   | inline primary-sourced arg payload (in `pArgumentDescs` order, filtered to `SOURCE_PRIMARY_RECORD`). Omitted when no args are `SOURCE_PRIMARY_RECORD` |

App responsibility: when `NumPrimaryRecords > 0`, set [`D3D12_DISPATCH_LIST_INPUT::PrimaryRecordStrideInBytes`](#d3d12_dispatch_list_input) to fit the chosen header + inline tail + any trailing pad, 8-byte aligned. (The dispatch input declares this stride so the implementation can walk the primary list without inspecting individual records.)

---

## Primary-record limits

The CPU-side dispatch descriptor supplies upper bounds on the GPU-resident [`NumPrimaryRecords`](#d3d12_dispatch_list_input). Implementations may use these bounds to size internal resources at command-list recording time. Exceeding the applicable bound at execution time is undefined behavior.

For [`DispatchList`](#dispatchlist), [`D3D12_DISPATCH_LIST_DESC::MaxPrimaryRecords`](#d3d12_dispatch_list_desc) bounds the one primary list, whether its executable class is graphics, compute or raytracing. The class is known at recording time from the work list signature bound by [`SetProgram`](#binding-via-setprogram): all of its eligible program command signatures belong to that class. Determining the class requires no inspection of GPU-resident headers, records or program-table contents. The actual `NumPrimaryRecords` is GPU-resident and need not be known at recording time, so the application supplies the bound separately.

For [`DispatchList1`](#dispatchlist1), [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1) supplies one bound per executable class, since GPU-resident [`SignatureIndex`](#signature-selection) can select a different class for each list:

| Selected signature's executable class | Bound on that list's `NumPrimaryRecords` |
|---|---|
| Graphics | `MaxGraphicsPrimaryRecordsPerList` |
| Compute | `MaxComputePrimaryRecordsPerList` |
| Raytracing | `MaxRaytracingPrimaryRecordsPerList` |

Each bound applies to **each individual list** of its class, including the head and every [continuation](#dispatch-list-continuations), not the chain-wide sum. These bounds count primary records, not secondary records, shader threads or total executions. All descriptor maxima remain fixed for the complete recorded call and all continuations. [`MaxGraphicsPrimaryLists`](#maxgraphicsprimarylists) separately bounds the number of graphics-class lists. Compute-class and raytracing-class list counts have no corresponding cap.

A primary-record bound of `0` permits only empty lists of the corresponding class. A bound for a class that never executes may be zero or nonzero. An empty graphics-class list still counts against `MaxGraphicsPrimaryLists`, even when `MaxGraphicsPrimaryRecordsPerList` is zero.

---

# Work List Signature

A **work list signature** ([`ID3D12WorkListSignature`](#createworklistsignature)) groups one or more [**program command signatures**](#createprogramcommandsignature) (per-PSO indirect-argument layouts). Its `SubobjectMask` specifies which state-object subobjects may vary among the associated programs. At creation, the runtime checks that the program command signatures use the same **global root signature** and [secondary-list shape](#secondary-list-shape). The [`DispatchList`](#dispatchlist) input header ([`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input)) supplies the primary-record stride. The program table's per-slot stride and slot count come from its [`SetProgram`](#setprogram) binding. Applications can change these values without recreating the signature.

The driver specializes the program command signature, not the enclosing work list signature. At state-object creation, each [generic program](#state-object-integration-for-program-table-programs) eligible for the program table is associated with exactly one program command signature. The driver therefore knows the PSO's argument sources and destination root parameters at compile time.

A work list signature with a single program command signature is the common case (all PSOs in the list share one arg layout). Graphics-class and compute-class work list signatures may contain multiple program command signatures, letting different PSOs in the same list use different per-record arg layouts. For graphics-class and compute-class work list signatures, each primary record selects the program and its associated signature through `ProgramTableIndex`. A raytracing-class work list signature contains exactly one program command signature because raytracing records have no `ProgramTableIndex` or other PCS selector. Tier 2 changes the raytracing PCS only by selecting a different one-PCS work list signature through `SignatureIndex`. Cross-class chaining likewise uses separate work list signatures. A single work list signature cannot mix executable classes.

---

## Secondary-list shape

[`CreateWorkListSignature`](#createworklistsignature) determines the secondary-list shape from the enclosed `pProgramCommandSignatures[]`. Every contained PCS must agree on whether its argument list contains any argument with `Source == D3D12_INDIRECT_ARGUMENT_SOURCE_SECONDARY_RECORD`:

- If **every** PCS has **no** such argument, all primary records use the fully-inline shape.
- If **every** PCS has **at least one** such argument, all primary records use the hybrid shape.

[`CreateWorkListSignature`](#createworklistsignature) rejects a mixture of fully-inline and hybrid program command signatures. The shape is inferred from the PCS set. No separate mode flag or description field is supplied. Both shapes are supported at every Work Lists tier, with no additional capability query.

This invariant concerns only the presence of secondary-sourced arguments. Corresponding arguments need not have identical sources, layouts and secondary strides may differ per PCS, and the dispatch trigger need not be secondary-sourced: a primary-sourced trigger with a secondary-sourced binding is hybrid too.

A hybrid PCS needs at least one secondary-sourced argument other than instrumentation. Secondary-sourced [instrumentation](#_write_buffer_immediate) alone cannot create a secondary list, and [`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects a PCS whose only secondary-sourced arguments are instrumentation ([rule 29](#compatibility-and-validation)). Every valid PCS is therefore either fully inline, with no secondary-sourced arguments, or hybrid, with at least one non-instrumentation secondary-sourced argument.

The consistency requirement is per **work list signature**, not per signature array or continuation chain. Different work list signatures in a Tier 2 array may have different shapes while retaining the existing array-wide [global-root-signature and binding uniformity constraints](#uniformity-constraints-across-program-command-signatures).

---

## Per-binding source: primary list vs secondary list

Each [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc) in a [program command signature](#createprogramcommandsignature) has a **source**. See [`D3D12_INDIRECT_ARGUMENT_SOURCE`](#d3d12_indirect_argument_source) for the full set. Three common sources are:

- `SOURCE_PRIMARY_RECORD`: bytes shared by every execution driven by that primary record.
- `SOURCE_SECONDARY_RECORD`: per-execution bytes in the secondary list.
- `SOURCE_SYSTEM`: a value the implementation synthesizes at invocation time without reading record bytes.

Most argument types accept either record source. System-supplied arguments, such as [`_INCREMENTING_CONSTANT`](#_incrementing_constant) and the [validation pointer argument types](#gpu-timeline-validation-hooks), require `SOURCE_SYSTEM`.

Use `SOURCE_PRIMARY_RECORD` to store a shared binding, such as a per-material root constant or CBV, once per primary record rather than once per secondary record. If no argument is `SOURCE_SECONDARY_RECORD`, a primary record using that program command signature has no secondary list and supplies the arguments for one execution. See [Primary record layout](#primary-record-layout).

Within the work list signature's consistent [secondary-list shape](#secondary-list-shape), different program command signatures can independently choose per-arg sources, so one PSO's secondary record can be small (few `SOURCE_SECONDARY_RECORD` args) while another's is large. Each program command signature carries its own `SecondaryRecordStrideInBytes`.

---

## Argument layouts and the signature objects

[`CreateProgramCommandSignature`](#createprogramcommandsignature) takes a [`D3D12_PROGRAM_COMMAND_SIGNATURE_DESC`](#d3d12_program_command_signature_desc). Its [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc) array defines the per-record layout. Each entry supplies a `Type` (from the shared `D3D12_INDIRECT_ARGUMENT_TYPE`), a `Source` ([`D3D12_INDIRECT_ARGUMENT_SOURCE`](#d3d12_indirect_argument_source)), a `Binding` ([`D3D12_INDIRECT_ARGUMENT_BINDING`](#d3d12_indirect_argument_binding)), and a type-specific payload, such as a root parameter index or vertex buffer slot.

Each program command signature specifies its own `SecondaryRecordStrideInBytes` and an optional `pGlobalRootSignature`. When non-null, `pGlobalRootSignature` must match across the work list signature. See [Uniformity constraints](#uniformity-constraints-across-program-command-signatures). The implicit path uses one or both of the [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) and [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) argument types in `pArgumentDescs`. The explicit path uses a `D3D12_LOCAL_ROOT_SIGNATURE` state-object subobject and association. See [Local root signatures](#local-root-signatures).

[`CreateWorkListSignature`](#createworklistsignature) creates an [`ID3D12WorkListSignature`](#id3d12worklistsignature) from a [`D3D12_WORK_LIST_SIGNATURE_DESC`](#d3d12_work_list_signature_desc), which lists the program command signatures one list may use and the `SubobjectMask` of state-object subobjects that may vary. The work list signature does not contain the primary-record stride, program-table stride, or slot count: the [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input) header supplies the primary-record stride, and the [`SetProgram`](#setprogram) binding supplies the program-table stride and slot count. Compile-time hardware specialization happens when a state object associates each program command signature with generic programs, so the driver sees the per-PSO indirect-argument layout while it is still compiling the program. See [State object integration for program-table programs](#state-object-integration-for-program-table-programs).

---

## Record byte layouts

The program command signature's argument list determines the primary and secondary argument layouts at execution. For graphics and compute, it also determines which local root arguments come from the program table:

- **Primary record**: a fixed header ([`D3D12_WORK_LIST_PRIMARY_RECORD`](#d3d12_work_list_primary_record), [`D3D12_WORK_LIST_INLINE_PRIMARY_RECORD`](#d3d12_work_list_inline_primary_record), [`D3D12_WORK_LIST_RAYTRACING_RECORD`](#d3d12_work_list_raytracing_record), or [`D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD`](#d3d12_work_list_inline_raytracing_record), as specified in [Primary record layout](#primary-record-layout)) plus an inline tail containing the program command signature's `Source == _PRIMARY_RECORD` args in `pArgumentDescs[]` order.
- **Secondary record**: the program command signature's `Source == _SECONDARY_RECORD` args in `pArgumentDescs[]` order, one record per execution.
- **Program-table record**: for graphics-class and compute-class, the LRA tail in each program-table slot holds the local root argument bytes not overridden per record. These bytes follow local root signature slot order: first appearance of the `_INLINE_*` arguments on the implicit path, or declared slot order on the explicit path.

Raytracing uses the standard shader-table record layout for local root arguments, not a program table. [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) supplies the shader tables at `SetProgram`.

### Per-arg natural alignment

Each arg occupies the size below and is placed at its natural alignment within its record, with the implementation adding any necessary padding between args to satisfy alignment:

| Arg payload | Size | Alignment |
|---|---|---|
| Root descriptor (CBV / SRV / UAV, `D3D12_GPU_VIRTUAL_ADDRESS`) | 8 bytes | 8-byte |
| Descriptor table (`D3D12_GPU_DESCRIPTOR_HANDLE`) | 8 bytes | 8-byte |
| Root constants (a single `_CONSTANT` arg, `N` tightly packed DWORDs) | `N * 4` bytes | 4-byte |
| `D3D12_VERTEX_BUFFER_VIEW` / `D3D12_INDEX_BUFFER_VIEW` | 16 bytes | 4-byte (struct alignment of the contained members) |
| `D3D12_DRAW_ARGUMENTS` | 16 bytes | 4-byte |
| `D3D12_DRAW_INDEXED_ARGUMENTS` | 20 bytes | 4-byte |
| `D3D12_DISPATCH_ARGUMENTS` / `D3D12_DISPATCH_MESH_ARGUMENTS` | 12 bytes | 4-byte |
| `D3D12_DISPATCH_RAYS_DIMENSIONS` (per-execution raytracing payload) | 12 bytes | 4-byte |
| `_INLINE_ROOT_PARAMETER` | wrapped root parameter's size (recurse) | wrapped root parameter's alignment |
| `_INCREMENTING_CONSTANT` / validator pointer types / `_INLINE_STATIC_SAMPLER` / `_FIXED_DISPATCH` | 0 (no per-execution byte payload) | N/A |
| [`_WRITE_BUFFER_IMMEDIATE`](#_write_buffer_immediate) (`Dest`, `Value`) | 12 bytes | 8-byte |
| [`_TIMESTAMP_QUERY`](#_timestamp_query) (`QueryIndex`) | 4 bytes | 4-byte |

### Record argument footprint limit

The **record-argument footprint** is the storage needed for one packed primary record plus, for a hybrid program command signature (PCS), one packed secondary record. It is calculated separately for each PCS:

1. The primary record begins with its [class- and shape-specific header](#primary-record-layout), which is zero bytes for fully-inline raytracing. The `SOURCE_PRIMARY_RECORD` payloads follow in their `pArgumentDescs[]` order at [natural alignment](#per-arg-natural-alignment), with the resulting size rounded up to a multiple of 8 bytes.
2. For a hybrid PCS, the `SOURCE_SECONDARY_RECORD` payloads are packed independently from offset zero in their filtered descriptor order, with natural alignment and final rounding to a multiple of 8 bytes. A fully-inline PCS contributes zero secondary bytes.
3. The footprint is the sum of the two sizes. System-generated and other zero-byte arguments add no payload. Program-table records, shader-table records, and the dispatch input header are excluded.

[`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects a footprint above the device's selected limit:

| Device mode | Combined packed-argument limit |
|---|---|
| Normal | **7,168 bytes (7 KiB)** |
| Shader instrumentation enabled | **8,192 bytes (8 KiB) total**, including app and instrumentation arguments |

The extra 1,024 bytes give tools room to add arguments. Drivers must support the full enabled-mode limit. This mode is selected through `ID3D12Tools::EnableShaderInstrumentation(TRUE)`, using the same effective per-device state and device-creation rules as [root-signature instrumentation capacity](ResourceBinding.md#additional-root-argument-capacity-for-system-instrumentation). It is not the empty-record observation flag.

`ID3D12Tools::ShaderInstrumentationEnabled()` queries the controller's state. Changing that controller after device creation changes neither the device's selected limit nor existing PCSes. On an enabled device, any PCS may use the larger limit, whether authored by an app or a tool. No capability field or global-root-signature flag selects it.

**The limit is on packed arguments, not strides.** It does not cap `PrimaryRecordStrideInBytes + SecondaryRecordStrideInBytes`. Larger strides remain legal under [Stride derivation](#stride-derivation). App-owned data may follow the packed arguments if accessible storage backs it. It cannot go between declared payloads.

Apps and tools can read that trailing data through [`_PRIMARY_RECORD_POINTER`](#_primary_record_pointer) and, for hybrid executions, [`_SECONDARY_RECORD_POINTER`](#_secondary_record_pointer). These root descriptors add no record bytes. Reads must stay inside the actual backing storage and meet the normal [root-binding](#system-generated-validator-pointer-arg-types), [resource-state](#resource-states-and-synchronization), and [lifetime](#compatibility-and-validation) requirements.

### Stride derivation

The [PCS footprint calculation](#record-argument-footprint-limit) also gives the minimum size of each record class: each arg is placed at its next natural-alignment boundary, and the result is rounded up to a multiple of 8 bytes. **User-specified strides must not be less than the minimum size.** A larger stride adds trailing padding per record.

- [`PrimaryRecordStrideInBytes`](#d3d12_dispatch_list_input) (per dispatch): when `NumPrimaryRecords > 0`, must be ≥ the minimum primary-record size (header + inline tail) and 8-byte aligned.
- `SecondaryRecordStrideInBytes` (per program command signature, on [`D3D12_PROGRAM_COMMAND_SIGNATURE_DESC`](#d3d12_program_command_signature_desc)): a hybrid PCS must specify a nonzero, 8-byte-aligned stride at least as large as the minimum packed secondary-record size. A fully-inline PCS must specify `0`. These requirements are checked at [`CreateProgramCommandSignature`](#createprogramcommandsignature).

Apps can compute the resulting per-arg offsets with the same rule. For `_INLINE_*` args, apply it in declaration order, which is also the order the runtime uses to synthesize the local root signature. [`GetSynthesizedLocalRootSignature`](#id3d12programcommandsignature) returns the synthesized [`ID3D12RootSignature*`](#id3d12programcommandsignature) for inspection, reuse, or association with a different state object.

### Divergence from ExecuteIndirect

`ExecuteIndirect` packs arguments without per-argument padding ("Indirect argument structures have no padding" in [IndirectDrawing.md](IndirectDrawing.md)). Work Lists uses natural alignment to match the raytracing shader-record convention used by the local root argument tail. The implementation handles the two layouts. Applications that read or write record bytes directly must use the layout for the dispatch method.

---

## Program table slot layout

The [`SetProgram`](#setprogram) binding's [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING::Table.StrideInBytes`](#d3d12_work_list_program_table_binding) supplies the slot stride, written `ByteStride` below. With a nonzero `ByteStride`, slot N occupies bytes `[N * ByteStride .. (N+1) * ByteStride - 1]`. With a zero `ByteStride`, every index resolves to the single broadcast record at the table's start address. Each record has this layout:

| Bytes | Field |
|---|---|
| `[0..31]`              | `D3D12_PROGRAM_IDENTIFIER` (system) |
| `[32..32 + LRA_N - 1]` | Program-table-record local root arguments (system). `LRA_N` is the size of program N's program-table-record LRA portion (the LRA bytes not overridden per-record by program command signature args), or 0 if program N has no LRS |
| `[32 + LRA_N..]`       | App-defined padding (ignored by the system) |

The application sets the stride to either:

- `0`, the broadcast form: every index resolves to the single record at the table's start address, which holds one program identifier and that program's LRA; or
- at least `32 + max(program-table-record LRA size across all program identifiers actually present in the bound table)`, 8-byte aligned. A larger stride leaves room for application data the system ignores.

Full validation of the stride requires per-dispatch GPU validation by the debug layer against the program identifiers actually present. See [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks) and [Compatibility and Validation](#compatibility-and-validation) rule 6.

---

## Supported argument types

Work Lists supports these argument types:

| Argument Type | Description |
|---|---|
| `D3D12_INDIRECT_ARGUMENT_TYPE_DRAW` | Draw arguments (vertex count, instance count, etc.) |
| `D3D12_INDIRECT_ARGUMENT_TYPE_DRAW_INDEXED` | Indexed draw arguments |
| `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH` | Compute dispatch arguments |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_FIXED_DISPATCH`](#_fixed_dispatch) | Compute dispatch trigger whose thread-group counts are fixed on the arg (not read from a record). This general-purpose trigger was motivated by GPU-based validation (GBV). Work-Lists-specific and not in the `ExecuteIndirect` arg set. |
| `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_MESH` | Mesh shader dispatch arguments |
| `D3D12_INDIRECT_ARGUMENT_TYPE_CONSTANT` | Root constant values |
| `D3D12_INDIRECT_ARGUMENT_TYPE_CONSTANT_BUFFER_VIEW` | Root CBV |
| `D3D12_INDIRECT_ARGUMENT_TYPE_SHADER_RESOURCE_VIEW` | Root SRV |
| `D3D12_INDIRECT_ARGUMENT_TYPE_UNORDERED_ACCESS_VIEW` | Root UAV |
| `D3D12_INDIRECT_ARGUMENT_TYPE_VERTEX_BUFFER_VIEW` | Vertex buffer binding |
| `D3D12_INDIRECT_ARGUMENT_TYPE_INDEX_BUFFER_VIEW` | Index buffer binding |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_INCREMENTING_CONSTANT`](#_incrementing_constant) | Auto-incrementing constant per shader invocation. See [`_INCREMENTING_CONSTANT` layout](#_incrementing_constant) for the payload and [Incrementing constant semantics](#incrementing-constant-semantics) for the runtime behavior. |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_DESCRIPTOR_TABLE`](#_descriptor_table) | Update a descriptor-table root parameter per record. See [Per-argument-type layouts](#per-argument-type-layouts). Work-Lists-specific and not in the `ExecuteIndirect` argument set. |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) | Work-Lists-specific raytracing dispatch trigger. Its record payload is only [`D3D12_DISPATCH_RAYS_DIMENSIONS`](#d3d12_dispatch_rays_dimensions) (`Width`, `Height`, `Depth`). The RTPSO and shader tables are bound separately via [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding). Supported only on devices that report `D3D12_FEATURE_DATA_WORK_LISTS::DispatchRaysSupported == TRUE`. |
| `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS` | ExecuteIndirect full-descriptor raytracing argument (`D3D12_DISPATCH_RAYS_DESC`). This existing argument type is not valid in a Work Lists program command signature. Work Lists uses `_DISPATCH_RAYS_DIMENSIONS` so its 12-byte record payload is unambiguous. |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) | Inline declaration of a local root signature root parameter. The payload wraps `D3D12_ROOT_PARAMETER1`. Triggers implicit local root signature synthesis on the containing program command signature (see [Local root signatures](#local-root-signatures)). Graphics-class and compute-class only. See [validation rule 21](#compatibility-and-validation). |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) | Inline declaration of a local root signature static sampler. The payload wraps `D3D12_STATIC_SAMPLER_DESC1`. Baked into the synthesized local root signature at program command signature creation. Graphics-class and compute-class only. See [validation rule 21](#compatibility-and-validation). |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_LIST_HEADER_POINTER`](#_dispatch_list_header_pointer) | System-generated [validator pointer arg](#system-generated-validator-pointer-arg-types). Valid only for primary-list or signature-selection validators (Tier 2 GPU Timeline Validation Hooks). |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_PROGRAM_TABLE_POINTER`](#_program_table_pointer) | System-generated [pointer arg](#system-generated-validator-pointer-arg-types). Valid in a primary-list-validator program command signature (Tier 2) and in a program command signature not used as a validator (Tier 1, for GBV / conformance testing). Graphics/compute only. |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_PRIMARY_LIST_POINTER`](#_primary_list_pointer) | System-generated [validator pointer arg](#system-generated-validator-pointer-arg-types). Valid only in primary-list-validator program command signatures (Tier 2). |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_PRIMARY_RECORD_POINTER`](#_primary_record_pointer) | System-generated [pointer arg](#system-generated-validator-pointer-arg-types). Valid in a secondary-list-validator program command signature (Tier 2) and in a program command signature not used as a validator (Tier 1+, bound per execution and available to applications and tools). |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_SECONDARY_LIST_POINTER`](#_secondary_list_pointer) | System-generated [validator pointer arg](#system-generated-validator-pointer-arg-types). Valid only in secondary-list-validator program command signatures (Tier 2). |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_SECONDARY_RECORD_POINTER`](#_secondary_record_pointer) | System-generated [pointer arg](#system-generated-validator-pointer-arg-types). Valid only in a program command signature not used as a validator (Tier 1+, bound per execution to the current secondary record and available to applications and tools in hybrid lists). |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_LIST_SCOPE_INSTRUMENTATION_POINTER`](#_list_scope_instrumentation_pointer) | Gives a primary list validator the current list's operation-array address. Tier 2 only. |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_WRITE_BUFFER_IMMEDIATE`](#_write_buffer_immediate) | Writes a progress marker at the declared `BEGIN` or `END` point. The record supplies the `UINT32` value and a 4-byte-aligned destination GPU VA. Work-Lists-specific. |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_TIMESTAMP_QUERY`](#_timestamp_query) | Takes a timestamp at the declared `BEGIN` or `END` point. The record supplies an index into the query range bound through [`SetProgram`](#setprogram). Work-Lists-specific. |

Each program command signature must contain exactly one **dispatch-trigger argument** from this set: `D3D12_INDIRECT_ARGUMENT_TYPE_DRAW`, `D3D12_INDIRECT_ARGUMENT_TYPE_DRAW_INDEXED`, `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH`, `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_MESH`, [`D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions), or [`D3D12_INDIRECT_ARGUMENT_TYPE_FIXED_DISPATCH`](#_fixed_dispatch). This argument's type determines the program command signature's executable class (see [Root signature bindings](#root-signature-bindings)). Except for [`_FIXED_DISPATCH`](#_fixed_dispatch), whose dimensions are fixed on the arg and read no record bytes, the trigger may use either `Source` (`SOURCE_PRIMARY_RECORD` or `SOURCE_SECONDARY_RECORD`) per the signature's per-binding source choices. Its position follows the class-specific rules below.

[`D3D12_INDIRECT_ARGUMENT_TYPE_DESCRIPTOR_TABLE`](#_descriptor_table) is part of the `D3D12_INDIRECT_ARGUMENT_TYPE` enumeration. Its [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc) payload identifies which root parameter slot the per-record handle targets:

```c++
struct
{
    UINT RootParameterIndex; // must reference a descriptor-table root parameter
} DescriptorTable;
```

### Dispatch-trigger position

If a graphics program command signature takes its draw, indexed-draw, or mesh-dispatch arguments from the secondary record (`SOURCE_SECONDARY_RECORD`), each secondary record must store its arguments in this order:

1. Other arguments, such as constants, descriptors, and buffer views.
2. The draw, indexed-draw, or mesh-dispatch arguments.
3. Instrumentation, if any.

This requirement applies only to the bytes stored in that secondary record. It adds no position rule for primary records, fully-inline graphics signatures, or hybrid signatures whose graphics trigger comes from the primary record. Primary- and secondary-sourced arguments may be interleaved in `pArgumentDescs[]`. Arguments that occupy no record bytes are outside this order. The existing [instrumentation packing rules](#multiple-operations) and other argument validation still apply.

[`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects a signature that violates this order. The rule does not apply to compute or raytracing signatures or list-scope operation arrays. Instrumentation observes its declared [`BEGIN` or `END`](#begin-and-end-semantics) point, not its position in the record.

---

## Per-argument-type layouts

---

### _INCREMENTING_CONSTANT

`_INCREMENTING_CONSTANT` is system-supplied and takes no bytes in either record. Its `D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC::IncrementingConstant` payload adds `Flags` to the `ExecuteIndirect` fields `{RootParameterIndex, DestOffsetIn32BitValues}`. See [Incrementing constant semantics](#incrementing-constant-semantics) for the counting unit and the per-list and per-secondary-list indices.

```c++
struct
{
    UINT                                 RootParameterIndex;
    UINT                                 DestOffsetIn32BitValues;
    D3D12_INCREMENTING_CONSTANT_FLAGS    Flags;
} IncrementingConstant;
```

```c++
typedef enum D3D12_INCREMENTING_CONSTANT_FLAGS
{
    D3D12_INCREMENTING_CONSTANT_FLAG_NONE                      = 0x0,
    D3D12_INCREMENTING_CONSTANT_FLAG_RESET_PER_SECONDARY_LIST  = 0x1,
} D3D12_INCREMENTING_CONSTANT_FLAGS;
DEFINE_ENUM_FLAG_OPERATORS(D3D12_INCREMENTING_CONSTANT_FLAGS);
```

| Flag | Description |
|---|---|
| `_NONE` | Supplies the execution's zero-based structural index across the current list, including executions of every program command signature whether or not they have an incrementing constant. |
| `_RESET_PER_SECONDARY_LIST` | The shader sees the execution's zero-based index within the current primary record's secondary list instead of its list-wide index. Selecting this mode does not reset the list-wide index used by other program command signatures. Valid only when the program command signature is hybrid, which takes a non-instrumentation `SOURCE_SECONDARY_RECORD` arg ([rule 29](#compatibility-and-validation)). [`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects it on a fully-inline signature, which has no secondary list ([rule 25(i)](#compatibility-and-validation)). |

The `Source` field on the `_INCREMENTING_CONSTANT` arg desc must be `SOURCE_SYSTEM`: the value is system-supplied (an incrementing per-execution counter), not record-supplied. Any other `Source` value is rejected at [`CreateProgramCommandSignature`](#createprogramcommandsignature).

Each program command signature may contain at most one `_INCREMENTING_CONSTANT` argument **total**, regardless of `Flags`, destination (`RootParameterIndex` / `DestOffsetIn32BitValues`), or `Binding`. Additional arguments of this type are rejected at [`CreateProgramCommandSignature`](#createprogramcommandsignature). A work list signature may contain multiple counter-bearing program command signatures, each choosing its `Flags` independently, subject to the existing [secondary-list shape](#secondary-list-shape) and [uniformity constraints](#uniformity-constraints-across-program-command-signatures).

---

### _DESCRIPTOR_TABLE

For `_DESCRIPTOR_TABLE`, the in-buffer record layout is:

| Argument Type | Per-record bytes | In-buffer payload |
|---|---|---|
| `D3D12_INDIRECT_ARGUMENT_TYPE_DESCRIPTOR_TABLE` | 8 | A `D3D12_GPU_DESCRIPTOR_HANDLE` (8-byte aligned) for the start of the descriptor table, the same value passed to `SetGraphicsRootDescriptorTable` / `SetComputeRootDescriptorTable`. It must address the currently bound descriptor heap of the appropriate type. |

This is the same 8-byte `D3D12_GPU_DESCRIPTOR_HANDLE` used in `SetGraphicsRootDescriptorTable`, `SetComputeRootDescriptorTable`, and raytracing shader records. Unlike a `D3D12_GPU_VIRTUAL_ADDRESS` root argument, the handle resolves within a heap. Bind the required heap type (CBV/SRV/UAV or sampler) through `SetDescriptorHeaps` before [`DispatchList`](#dispatchlist) executes.

> The 1-DWORD [root signature cost](ResourceBinding.md) counts against the root signature budget. The record payload is still the application's 8-byte handle.

> Different records in the same list may freely use different handles and may target different sub-tables of the same bound heap. If, at [`DispatchList`](#dispatchlist) time, no descriptor heap of the required type is bound on the command list, behavior for any record that actually executes a `DESCRIPTOR_TABLE` argument is undefined. If both a CBV/SRV/UAV heap and a sampler heap are bound, the implementation routes each record's handle to whichever bound heap matches the root parameter's declared type.

> **Local descriptor tables.** A descriptor table that is a local root argument (an [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) with `ParameterType == DESCRIPTOR_TABLE`, or an explicit-path conventional `_DESCRIPTOR_TABLE` arg with `Binding == _LOCAL_ROOT_SIGNATURE`) uses this same 8-byte `D3D12_GPU_DESCRIPTOR_HANDLE`, whether it comes from a record or from the program-table LRA tail, matching how raytracing local root signatures store descriptor tables.

---

### _DISPATCH_RAYS_DIMENSIONS

> **Capability gate.** Use of `_DISPATCH_RAYS_DIMENSIONS` requires `D3D12_FEATURE_DATA_WORK_LISTS::DispatchRaysSupported == TRUE` on the device, orthogonal to `D3D12_WORK_LISTS_TIER`. See [Raytracing pipeline programs](#raytracing-pipeline-programs) for the full RT-class authoring story.

For `_DISPATCH_RAYS_DIMENSIONS`, the in-buffer per-execution payload is a [`D3D12_DISPATCH_RAYS_DIMENSIONS`](#d3d12_dispatch_rays_dimensions) value:

| Argument Type | Per-execution bytes | In-buffer payload |
|---|---|---|
| `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS_DIMENSIONS` | 12 | A [`D3D12_DISPATCH_RAYS_DIMENSIONS`](#d3d12_dispatch_rays_dimensions): `UINT Width`, `UINT Height`, `UINT Depth`. |

This Work-Lists-specific type is distinct from the existing `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS`, whose ExecuteIndirect payload is the full `D3D12_DISPATCH_RAYS_DESC`. The distinct enum values make record size and interpretation explicit: Work Lists supplies only dimensions per execution because the RTPSO and four shader tables are bound at command-list level via [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding).

The dispatch-trigger behavior otherwise matches the other dispatch-trigger types ([`_DRAW`](#supported-argument-types), [`_DRAW_INDEXED`](#supported-argument-types), [`_DISPATCH`](#supported-argument-types), [`_DISPATCH_MESH`](#supported-argument-types)): the signature's other arguments update root parameters of the active raytracing pipeline's global root signature, and the dimensions then launch one ray dispatch. The `Source` field may be `SOURCE_PRIMARY_RECORD` or `SOURCE_SECONDARY_RECORD` per the signature's per-binding source choices.

---

### _FIXED_DISPATCH

> Tier 1+.

`_FIXED_DISPATCH` is a compute dispatch-trigger whose thread-group counts are **declared on the arg** (fixed at [`CreateProgramCommandSignature`](#createprogramcommandsignature)) rather than read from a record. It makes the program command signature compute-class, exactly like [`_DISPATCH`](#supported-argument-types), except the grid is a compile-time constant on the signature instead of a per-execution [`D3D12_DISPATCH_ARGUMENTS`](#supported-argument-types) value pulled from the record. It reads **no per-execution record bytes**. Its `Source` must be `_STATIC`.

**GPU-Based Validation** motivated this trigger: a validator can launch with a fixed grid such as `(1,1,1)` independently of the application's potentially invalid dimensions, which it reads as data through [`_SECONDARY_RECORD_POINTER`](#_secondary_record_pointer). Any work list can use the trigger for fixed-grid compute.

Payload in [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc)'s union:

```c++
struct
{
    UINT ThreadGroupCountX;
    UINT ThreadGroupCountY;
    UINT ThreadGroupCountZ;
} FixedDispatch;
```

[`CreateProgramCommandSignature`](#createprogramcommandsignature) checks `ThreadGroupCountX` / `Y` / `Z` against the device's compute `Dispatch` limits. Each dimension is at most `D3D12_CS_DISPATCH_MAX_THREAD_GROUPS_PER_DIMENSION` (65,535). For a 1D grid (`ThreadGroupCountY == 1` and `ThreadGroupCountZ == 1`), `ThreadGroupCountX` may instead use the driver-reported `D3D12_FEATURE_DATA_D3D12_OPTIONS22::Max1DDispatchSize`. This limit is at least 65,535, and exactly 65,535 on devices without [increased 1D dispatch dimensions](D3D12IncreasedDispatchDimension.md).

Creation rejects any dimension above its limit or below `1`: a fixed zero dimension would never dispatch. By contrast, a record-sourced [`_DISPATCH`](#supported-argument-types) may have a zero dimension at execution. The driver launches the declared `(X, Y, Z)` grid without reading dimensions from the record. Other arguments still source and update root parameters normally. The Work-Lists-specific type appears in the shared `D3D12_INDIRECT_ARGUMENT_TYPE` / `D3D12DDI_INDIRECT_ARGUMENT_TYPE` enum but is not part of `ExecuteIndirect`.

---

### _INLINE_ROOT_PARAMETER

> Tier 1+. Local root signature root parameter declared inline. See [Local root signatures](#local-root-signatures).

`_INLINE_ROOT_PARAMETER` declares a slot in the [program command signature](#createprogramcommandsignature)'s **synthesized local root signature**. The argument supplies both the full `D3D12_ROOT_PARAMETER1` and the value's `Source`. For root constants it also supplies `DestOffsetIn32BitValues` / `Num32BitValuesToSet`. The runtime synthesizes the local root signature and adds it to the state object for the associated shaders. No separate `ID3D12RootSignature*` or `D3D12_LOCAL_ROOT_SIGNATURE` association is needed. See [Local root signatures](#local-root-signatures) for the two authoring paths.

Payload in [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc)'s union:

```c++
typedef struct D3D12_WORK_LIST_INLINE_ROOT_PARAMETER
{
    D3D12_ROOT_PARAMETER1 RootParameter;     // slot definition: ParameterType (CBV/SRV/UAV/
                                             // CONSTANTS/DESCRIPTOR_TABLE), register binding,
                                             // descriptor ranges, flags, ShaderVisibility
    // For ParameterType == D3D12_ROOT_PARAMETER_TYPE_32BIT_CONSTANTS only: the DWORD
    // sub-range [DestOffsetIn32BitValues, DestOffsetIn32BitValues + Num32BitValuesToSet)
    // of the slot this arg fills, from whichever Source the arg specifies. Both must be 0
    // for other ParameterTypes. A whole-slot fill is DestOffset 0, Num = the slot's
    // Num32BitValues; the footprint is always explicit (no implicit whole-slot default).
    UINT DestOffsetIn32BitValues;
    UINT Num32BitValuesToSet;
} D3D12_WORK_LIST_INLINE_ROOT_PARAMETER;
```

The arg's [`Binding`](#d3d12_indirect_argument_binding) must be `_LOCAL_ROOT_SIGNATURE`. There is no global-root-signature form because the global root signature is shared across the program command signatures in a work list signature. See [Why no implicit-args path for the global root signature](#why-no-implicit-args-path-for-the-global-root-signature).

The arg's [`Source`](#d3d12_indirect_argument_source) says where this slot's bytes come from:
- `_PRIMARY_RECORD` / `_SECONDARY_RECORD` / `_SYSTEM`: per-record byte override (same semantics as existing arg types)
- `_PROGRAM_TABLE_RECORD`: the value (for root constants, the arg's DWORD sub-range) comes from the LRA tail of the program-table slot. Each program-table record holds one copy, shared by every execution that selects that record. The tail holds exactly the bytes sourced this way.

The wrapped `RootParameter.ShaderVisibility` must be `_ALL` (local root signature slots are always visible to all shader stages per [Raytracing.md's Note on shader visibility](Raytracing.md#note-on-shader-visibility)).

Multiple `_INLINE_ROOT_PARAMETER` args may target the same local root signature slot (matching `ShaderRegister + RegisterSpace + ParameterType`) only when `ParameterType == _32BIT_CONSTANTS`, and only if their wrapped `RootParameter` content is identical (apart from `DestOffsetIn32BitValues` / `Num32BitValuesToSet` and `Source`). This composes one constants slot from multiple sources at non-overlapping DWORD sub-ranges, in any mix (e.g., DWORDs 0-3 from the program-table record for a custom per-program arg, DWORDs 4-7 from a secondary record). No DWORD may be sourced more than once. For non-constant `ParameterType`s, only one inline arg per slot is valid. See [validation rule 23](#compatibility-and-validation).

Raytracing-class signatures cannot use this arg type (see [validation rule 21](#compatibility-and-validation)).

---

### _INLINE_STATIC_SAMPLER

> Tier 1+. Local root signature inline static-sampler declaration. See [Local root signatures](#local-root-signatures).

`_INLINE_STATIC_SAMPLER` declares one sampler in the [program command signature](#createprogramcommandsignature)'s **synthesized local root signature**. As with `_INLINE_ROOT_PARAMETER`, no separate `ID3D12RootSignature*` or `D3D12_LOCAL_ROOT_SIGNATURE` association is needed. Creation fixes the sampler in the local root signature. There is no per-execution payload. See [Local root signatures](#local-root-signatures) for the two authoring paths.

Payload in [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc)'s union:

```c++
D3D12_STATIC_SAMPLER_DESC1 InlineStaticSampler;     // full static-sampler definition
                                                    // (filter, address modes, comparison
                                                    // func, register binding, flags,
                                                    // etc.); ShaderVisibility must be _ALL
```

The arg's [`Binding`](#d3d12_indirect_argument_binding) must be `_LOCAL_ROOT_SIGNATURE`.

The arg's [`Source`](#d3d12_indirect_argument_source) must be `_STATIC`, meaning no per-execution byte payload: the sampler is baked into the local root signature when the program command signature is created.

The standard static-sampler uniformity constraints from raytracing local root signatures apply: multiple LRSes (across multiple program command signatures) defining the same `(ShaderRegister, RegisterSpace)` static sampler must define it identically. The total unique static samplers across the global root signature and all LRSes in a state object must fit the binding-model static-sampler limit. See [Local root signatures vs global root signatures](Raytracing.md#local-root-signatures-vs-global-root-signatures) in Raytracing.md.

Raytracing-class signatures cannot use this arg type (see [validation rule 21](#compatibility-and-validation)).

---

### _DISPATCH_LIST_HEADER_POINTER

> Tier 2 only. Validation hooks API.

System-generated GPU virtual address bound as a root descriptor in the [primary list validator](#validation-hook-areas) or the [signature-selection validator](#validation-hook-areas). The value is the GPU virtual address of the current dispatch list's [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1). It takes no record bytes. The implementation synthesizes the value at invocation.

`Source` must be `SOURCE_SYSTEM`, because the value is system-supplied. `Binding` must be `GLOBAL_ROOT_SIGNATURE`, because the value is invocation-level context, not a per-record local root argument. [`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects any other `Source` and a `LOCAL_ROOT_SIGNATURE` binding. `RootParameterIndex` must identify a root-descriptor slot in the validation program's global root signature, typed as a UAV if the validator writes back through the [Validator defensive neutralization patterns](#validator-defensive-neutralization-patterns).

This arg type is only valid for a [primary list validator](#validation-hook-areas) (selected by a non-zero `ListValidationProgramTableIndex`) or a [signature-selection validator](#validation-hook-areas) (selected by a non-zero `SignatureSelectionValidationProgramTableIndex` on [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1)). A structurally valid description can be created before either use is selected. [Pointer argument validation stages](#pointer-argument-validation-stages) defines its record-enrollment and selected-validator-stage checks.

---

### _PROGRAM_TABLE_POINTER

> Validation hooks require Tier 2. Record execution use is available at Tier 1.

System-generated GPU virtual address bound as a root descriptor in the [primary list validator](#validation-hook-areas) or in a [program command signature](#createprogramcommandsignature) not used as a validator (see [availability](#system-generated-validator-pointer-arg-types)). The value is the program-table start address from the current list's [`SetProgram`](#setprogram) binding ([`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding)): `pBindings[SignatureIndex].ProgramTable.StartAddress` for Tier 2 array bind, or the single binding's `ProgramTable.StartAddress` for direct bind. It takes no record bytes. During record execution, including GBV or conformance testing, the executing shader receives the same address and can locate the current program's slot from the primary record's `ProgramTableIndex` and the bound stride. Only graphics-class and compute-class signatures use a program table. [`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects this arg on a raytracing-class program command signature.

`Source` must be `SOURCE_SYSTEM` and `Binding` must be `GLOBAL_ROOT_SIGNATURE`, as for [`_DISPATCH_LIST_HEADER_POINTER`](#_dispatch_list_header_pointer). Valid for a primary list validator and for record execution. See [System-generated pointer arg types](#system-generated-validator-pointer-arg-types) for availability and [Pointer argument validation stages](#pointer-argument-validation-stages) for enforcement timing.

---

### _PRIMARY_LIST_POINTER

> Tier 2 only. Validation hooks API.

System-generated GPU virtual address bound as a root descriptor in the [primary list validator](#validation-hook-areas). The value is the current dispatch list header's GPU virtual address plus `sizeof(D3D12_DISPATCH_LIST_INPUT1)` (40 bytes per [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1)), the start of its trailing primary-record array. It is synthesized from the header address, not read from a field. This synthesis does not access the array. When `NumPrimaryRecords == 0`, the nominal array address need not have storage behind it and must not be dereferenced. Per-record byte count: `0`.

`Source` must be `SOURCE_SYSTEM` and `Binding` must be `GLOBAL_ROOT_SIGNATURE`, as for [`_DISPATCH_LIST_HEADER_POINTER`](#_dispatch_list_header_pointer). Only valid for a primary list validator. Checks follow [Pointer argument validation stages](#pointer-argument-validation-stages).

---

### _PRIMARY_RECORD_POINTER

> Validation hooks require Tier 2. Record execution use is available at Tier 1.

System-generated GPU virtual address bound as a root descriptor in the [secondary list validator](#validation-hook-areas) or in a [program command signature](#createprogramcommandsignature) not used as a validator (see [availability](#system-generated-validator-pointer-arg-types)). The value is the GPU virtual address of the primary record currently driving the invocation. For a secondary list validator, that is the record driving secondary list validation. During record execution, it is the record driving the current execution. Applications and tools can use this pointer to read backed bytes beyond the declared arguments, subject to the [record footprint and backing rules](#record-argument-footprint-limit). Per-record byte count: `0`. It applies to all executable classes (graphics-class, compute-class, and raytracing-class) since every list has primary records.

`Source` must be `SOURCE_SYSTEM` and `Binding` must be `GLOBAL_ROOT_SIGNATURE`, as for [`_DISPATCH_LIST_HEADER_POINTER`](#_dispatch_list_header_pointer). Valid for a secondary list validator (selected through the bound validation program table by a non-zero `RecordValidationProgramTableIndex`) and for record execution. See [System-generated pointer arg types](#system-generated-validator-pointer-arg-types) for availability and [Pointer argument validation stages](#pointer-argument-validation-stages) for enforcement timing.

---

### _SECONDARY_LIST_POINTER

> Tier 2 only. Validation hooks API.

System-generated GPU virtual address bound as a root descriptor in [validation programs](#gpu-timeline-validation-hooks). The value is the GPU virtual address read from the current primary record's `SecondaryRecords` field, or null when that record is fully-inline and so has no such field. It may be declared on a validator program command signature of any executable class. Declaring it does not require the validated records to be hybrid. Per-record byte count: `0`.

`Source` must be `SOURCE_SYSTEM` and `Binding` must be `GLOBAL_ROOT_SIGNATURE`, as for [`_DISPATCH_LIST_HEADER_POINTER`](#_dispatch_list_header_pointer). Only valid for a secondary list validator (selected through the bound validation program table by a non-zero `RecordValidationProgramTableIndex`). Checks follow [Pointer argument validation stages](#pointer-argument-validation-stages).

---

### _SECONDARY_RECORD_POINTER

> Tier 1. Not valid in validator program command signatures.

System-generated GPU virtual address bound as a root descriptor in a [program command signature](#createprogramcommandsignature) not used as a validator. The value is the GPU virtual address of the secondary record driving the current execution. Per-record byte count: `0`. Defined only for executions driven by a secondary record (hybrid lists of any executable class, including raytracing-class hybrid lists). For a primary-only list it has no defined value and must not appear in the program command signature.

`Source` must be `SOURCE_SYSTEM` and `Binding` must be `GLOBAL_ROOT_SIGNATURE`, as for [`_DISPATCH_LIST_HEADER_POINTER`](#_dispatch_list_header_pointer). Valid only for hybrid record execution, including application and tool use to read backed bytes beyond the declared secondary arguments under the [record footprint and backing rules](#record-argument-footprint-limit). It has no validator use, because a secondary list validator processes the whole secondary list via [`_SECONDARY_LIST_POINTER`](#_secondary_list_pointer) rather than a single record. See [System-generated pointer arg types](#system-generated-validator-pointer-arg-types) for availability and [Pointer argument validation stages](#pointer-argument-validation-stages) for enforcement timing.

---

### _LIST_SCOPE_INSTRUMENTATION_POINTER

> Tier 2 only. Validation hooks API.

This argument gives a [primary list validator](#validation-hook-areas) a root descriptor pointing to the current list's instrumentation array. The implementation supplies the address from `ListScopeInstrumentationOperations`. It supplies null if neither list operation type is enabled or the operation count is zero.

Creating the binding does not read the array or prove its range valid. The validator must check the range before accessing it. To disable an invalid array without reading it, the validator can instead repair the header as described under [Instrumentation neutralization](#instrumentation-neutralization).

The argument requires [`Source == _SYSTEM`](#d3d12_indirect_argument_source) and [`Binding == _GLOBAL_ROOT_SIGNATURE`](#d3d12_indirect_argument_binding). It takes no record bytes. `ListScopeInstrumentationPointer.RootParameterIndex` selects the root-descriptor slot. Writeback requires a UAV. Only primary list validators may use this argument, not signature-selection validators, secondary list validators, or executing records. [Pointer argument validation stages](#pointer-argument-validation-stages) defines when these uses are checked.

---

### _WRITE_BUFFER_IMMEDIATE

> Tier 1+.

`D3D12_INDIRECT_ARGUMENT_TYPE_WRITE_BUFFER_IMMEDIATE` writes a progress marker when a record scope begins or finishes. The PCS declares `Trigger` as [`BEGIN` or `END`](#begin-and-end-semantics). The record supplies the destination address and the `UINT32` value to write.

```c++
struct
{
    D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER Trigger;
} WriteBufferImmediate;
```

The record payload is:

```c++
typedef struct D3D12_WORK_LIST_WRITE_BUFFER_IMMEDIATE_PARAMETER
{
    D3D12_GPU_VIRTUAL_ADDRESS Dest;
    UINT32                    Value;
} D3D12_WORK_LIST_WRITE_BUFFER_IMMEDIATE_PARAMETER;
```

The packed payload is **12 bytes**: `Dest` starts at an 8-byte-aligned record offset, and `Value` follows 8 bytes later. C/C++ trailing struct padding is not part of the payload. The next argument follows the normal [alignment rules](#per-arg-natural-alignment). The address *stored in* `Dest` has a different requirement: it must be 4-byte aligned and address four writable bytes with copy-destination access.

[`Source == _PRIMARY_RECORD`](#d3d12_indirect_argument_source) selects one fully-inline execution or an entire hybrid batch. `_SECONDARY_RECORD` selects each hybrid secondary execution. A primary batch writes once, not once per secondary. [`Binding` must be `_NOT_APPLICABLE`](#d3d12_indirect_argument_binding). Signature creation validates it.

The [scope rules](#instrumentation-scope) explain what each source observes. The [operation semantics](#instrumentation-operations) explain how these markers relate to command-list `WriteBufferImmediate` modes and why visible progress can lag execution.

---

### _TIMESTAMP_QUERY

> Tier 1+.

`D3D12_INDIRECT_ARGUMENT_TYPE_TIMESTAMP_QUERY` samples a record scope at [`BEGIN` or `END`](#begin-and-end-semantics). The PCS declares the point. The record selects a slot in the bound timestamp heap. Samples from one list execution share a timeline. Different list executions on the same queue share the tick rate, allowing comparison of valid, separately measured durations, but not individual cross-list timestamps. See [Timestamp domains](#timestamp-domains).

```c++
struct
{
    D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER Trigger;
} TimestampQuery;
```

The record payload is one `UINT`:

```c++
typedef struct D3D12_WORK_LIST_TIMESTAMP_QUERY_PARAMETER
{
    UINT QueryIndex; // relative to TimestampQueryBinding.StartIndex
} D3D12_WORK_LIST_TIMESTAMP_QUERY_PARAMETER;
```

The payload is **4 bytes**, with 4-byte alignment. `QueryIndex` is relative to the binding's `StartIndex`, not the start of the heap.

[`Source == _PRIMARY_RECORD`](#d3d12_indirect_argument_source) selects a fully-inline execution or a whole hybrid batch. `_SECONDARY_RECORD` selects each hybrid secondary execution. A primary batch samples once at the declared point, not once per secondary. [`Binding` must be `_NOT_APPLICABLE`](#d3d12_indirect_argument_binding). Signature creation validates it.

[Timestamp query binding and resolution](#timestamp-query-binding-and-resolution) covers the heap, valid indices, initialization, and result handling. An index alone does not establish that the slot contains a completed sample from the intended execution.

---

### Other argument types

For all other argument types in the table above, the per-record byte layout is the one specified in [IndirectDrawing.md](IndirectDrawing.md#indirect-argument-buffer-structures). That layout is normative for Work Lists too and is not redefined here.

---

## Root signature bindings

- For an argument with a `RootParameterIndex`, `Binding` selects which root signature the index addresses. `_GLOBAL_ROOT_SIGNATURE` selects the shared global root signature defined in [Uniformity constraints across signatures](#uniformity-constraints-across-program-command-signatures). `_LOCAL_ROOT_SIGNATURE` selects the program's explicit local root signature for graphics-class and compute-class overrides. Inline local root arguments declare their slots instead.
- Each program command signature's [dispatch-trigger argument](#dispatch-trigger-position) determines its executable class and command-list binding set. **Graphics-class** signatures ([`_DRAW`](#supported-argument-types) / [`_DRAW_INDEXED`](#supported-argument-types) / [`_DISPATCH_MESH`](#supported-argument-types)) write the *graphics* root bindings and IA bindings. **Compute-class** ([`_DISPATCH`](#supported-argument-types) / [`_FIXED_DISPATCH`](#_fixed_dispatch)) and **raytracing-class** ([`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions)) signatures write the *compute* root bindings, the same binding set used by standalone `DispatchRays`. The graphics and compute binding sets are independent, including across continuations. The [Uniformity constraints](#uniformity-constraints-across-program-command-signatures) on the set of updated global root parameters apply within each binding set, not across the two.
- Entries in the global root signature that are *not* updated by any work list signature retain their command-list-level bindings unmodified throughout the entire [`DispatchList`](#dispatchlist) call (and every continuation list inside it).
- Entries that **are** updated by a work list signature follow the [state leakage and reset](#state-leakage-and-reset) rules below.

---

## Input Assembler bindings

`VertexBuffer` and `IndexBuffer` bindings work the same way they do under [`ExecuteIndirect`](IndirectDrawing.md). For each VB slot (and the IB), if a signature includes a `VERTEX_BUFFER_VIEW` / `INDEX_BUFFER_VIEW` argument that targets the slot, every record's per-record bytes supply that binding. Otherwise the binding the application set on the command list before [`DispatchList`](#dispatchlist) (via `IASetVertexBuffers` / `IASetIndexBuffer`) is used. Touched slots reset at end-of-call (after the chain finishes) per [State leakage and reset](#state-leakage-and-reset). Untouched slots are preserved unchanged. In multi-signature Tier 2 dispatch, all graphics-class signatures in a [signature array](#createworklistsignaturearray) must touch the same set of VB slots and agree on IB presence, see the IA-uniformity rule in [Uniformity constraints](#uniformity-constraints-across-program-command-signatures), so the per-record-vs-command-list partition is stable across the call regardless of which signature is active.

---

## Record strides

Two strides describe the in-memory layout of records, both 8-byte aligned:

- [`PrimaryRecordStrideInBytes`](#d3d12_dispatch_list_input) is the stride between primary records immediately following the [dispatch input header](#dispatch-input-layout). When `NumPrimaryRecords > 0`, it must fit the chosen primary record header, one of [`D3D12_WORK_LIST_PRIMARY_RECORD`](#d3d12_work_list_primary_record), [`D3D12_WORK_LIST_INLINE_PRIMARY_RECORD`](#d3d12_work_list_inline_primary_record), [`D3D12_WORK_LIST_RAYTRACING_RECORD`](#d3d12_work_list_raytracing_record), or [`D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD`](#d3d12_work_list_inline_raytracing_record) per the work list signature's executable class and secondary-list shape, plus any inline arg payload plus trailing pad.
- `SecondaryRecordStrideInBytes`, on each [`D3D12_PROGRAM_COMMAND_SIGNATURE_DESC`](#d3d12_program_command_signature_desc), is the stride between secondary records in each secondary list (pointed at by `D3D12_WORK_LIST_PRIMARY_RECORD::SecondaryRecords`). A hybrid PCS requires a nonzero stride that fits the packed `SOURCE_SECONDARY_RECORD` args plus trailing pad. A fully-inline PCS requires `0`.

If natural arg packing yields a non-8-byte-multiple size (e.g. a signature containing `D3D12_INDIRECT_ARGUMENT_TYPE_CONSTANT` / [`_DISPATCH`](#supported-argument-types) / [`_DISPATCH_MESH`](#supported-argument-types) / [`_DRAW_INDEXED`](#supported-argument-types) in some combinations), the app pads up to the next 8-byte boundary. The implementation walks the primary list using the dispatch header's stride and each secondary list using its PCS's stride. Individual records do not override those strides.

---

## State leakage and reset

The implementation resets touched bindings once, after the original list and any continuations in the [`DispatchList`](#dispatchlist) call have retired. It does not reset them between lists, which would clear slots that the next list rebinds:

- If any signature in the chain binds a VB to a particular slot, that VB slot is reset to NULL.
- If any signature in the chain binds an IB, the IB is reset to NULL.
- If any signature in the chain sets a root constant (literal or incrementing), the root constant value is reset to 0.
- If any signature in the chain sets a root view (CBV/SRV/UAV), the root view is reset to NULL.
- If any signature in the chain sets a descriptor table root parameter, that parameter is reset to a NULL descriptor table handle.

Resets apply to the binding set each signature touches: graphics root and IA bindings for graphics-class signatures, and compute root bindings for compute-class and raytracing-class signatures. See [Root signature bindings](#root-signature-bindings).

**Within the chain**, [uniformity constraints](#uniformity-constraints-across-program-command-signatures) ensure that each execution uses its own record arguments, not bindings left by another record or list. Where [execution order](#execution-order-and-state-scoping) is unspecified, there is no defined previous record anyway. Deferring the reset affects only the end state seen by later non-Work-Lists commands. See [Dispatch List Continuations](#dispatch-list-continuations).

> The reset matches [`ExecuteIndirect`](IndirectDrawing.md#state-leakage), except that a Work Lists call can cover a continuation chain rather than a single dispatch.

Reset-to-zero vs. restore-original is an open question, see [Open Issues](#open-issues).

---

## Incrementing constant semantics

[`D3D12_INDIRECT_ARGUMENT_TYPE_INCREMENTING_CONSTANT`](#_incrementing_constant) supplies a 32-bit unsigned structural index as an ordinary shader root constant. The implementation resolves it at execution time and writes it to the slot and offset declared in `D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC::IncrementingConstant` (`{ RootParameterIndex, DestOffsetIn32BitValues, Flags }`). It takes no bytes in either record buffer.

**Counting unit.** The list's zero-based structural sequence counts every logical execution (one PSO launch, not one shader thread), regardless of program command signature or whether it declares an incrementing constant. An incrementing constant selects a structural index. It does not use a mutable counter per program command signature.

- For **hybrid** signatures (signatures with a secondary list, see [Secondary-list shape](#secondary-list-shape)), one secondary record = one logical execution. List-wide indices run `0, 1, 2, ...` across the secondary records, in array order, across all primary records in primary-list order. Primary records themselves add no executions. They only delimit batches of secondary records.
- For **fully-inline** signatures (no `SOURCE_SECONDARY_RECORD` args), each primary record *is* one logical execution (no secondary list under it). List-wide indices run `0, 1, 2, ...` across the primary records in primary-list order.

Within a list:

- With `D3D12_INCREMENTING_CONSTANT_FLAG_NONE`, the argument supplies the execution's list-wide index. This index is 0 for the first logical execution and continues across primary record boundaries and program command signature changes, including executions whose signature has no incrementing constant.
- With [`D3D12_INCREMENTING_CONSTANT_FLAG_RESET_PER_SECONDARY_LIST`](#_incrementing_constant), a hybrid signature's argument instead supplies the execution's zero-based index within the current primary record's secondary list. This selects a different structural index for that argument. It does **not** reset or otherwise alter the list-wide index.
- Program command signatures in the same work list signature choose their `Flags` independently: one may use `NONE` and another `RESET_PER_SECONDARY_LIST`. They still obey the existing class, [secondary-list shape](#secondary-list-shape), and [root-binding uniformity](#uniformity-constraints-across-program-command-signatures) rules.

For example, a legal hybrid work list signature contains program command signatures A (`NONE`) and B (`RESET_PER_SECONDARY_LIST`), each writing the same global root constant slot. Three primary records select A, B, A with 2, 3, 2 secondary executions respectively. A's first batch observes `0, 1`, B observes `0, 1, 2`, and A's final batch observes `5, 6`, not `2, 3`. A compatible third signature with no incrementing constant (for example, one that writes a literal constant to the same global root slot) also contributes all its executions to subsequent list-wide indices. This does not relax the requirement that signatures of the same class update the same set of global root parameter slots.

Across lists:

- Every new list, including a [continuation](#dispatch-list-continuations), starts a fresh structural execution sequence at 0.
- Any given list may or may not use incrementing constants. Counter-bearing program command signatures independently choose their `Flags` and destinations (`RootParameterIndex` / `DestOffsetIn32BitValues`), subject to the existing [uniformity constraints](#uniformity-constraints-across-program-command-signatures) across signatures used together.

The cardinality limit is **at most one incrementing-constant argument per program command signature**, not per work list signature, even when two arguments would use different flags, destinations, or `Binding` values.

> **Other indexing variations via primary-sourced constants.** The system provides only the list-wide and per-secondary-list indices above. For any other per-invocation index, write a primary-sourced constant in each primary record. Examples are a primary-record index (`0, 1, 2, ...` written at authoring time); a prefix sum of secondary-record counts, so a shader can recover the list-wide index as `prefix + per_secondary_index` even with [`_RESET_PER_SECONDARY_LIST`](#_incrementing_constant); and a per-program or per-batch tag identifying the logical bucket. The implementation has to count invocations anyway, but only the application knows which structural metadata its workload needs. If a structural value such as a system-computed prefix sum becomes a consistent cost driver across applications, it could become a system-provided value. The current spec leaves it to the application.

> **Numbering versus scheduling.** The incrementing-constant value is the execution's *position* in the list-wide sequence (`NONE`) or in its primary record's secondary list (`RESET_PER_SECONDARY_LIST`), in the array order described above. Numbering is deterministic regardless of physical scheduling: [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) relaxes *execution* ordering, not *numbering*, and compute-class and raytracing-class execution order is never guaranteed. With `NONE`, execution N's shader always sees index N, but execution N may begin or retire before execution N-1. Shaders that rely on the index as a stable structural key (e.g. as a UAV index) therefore work unchanged with out-of-order execution. Shaders that interpret it as an execution-order index do not.

> The single-list counter behavior (modulo Work Lists' primary/secondary record split and the per-secondary-list reset flag) matches the same argument type in `ExecuteIndirect` (see [Incrementing constant in IndirectDrawing.md](IndirectDrawing.md#incrementing-constant)). The cross-list reset and per-secondary-list reset behaviors are specific to Work Lists.

---

# Program Table

The program table is a GPU-resident record array that maps `UINT32` indices to programs for graphics-class and compute-class signatures. Raytracing-class signatures instead bind the RTPSO and shader tables at [`SetProgram`](#setprogram). See [Raytracing pipeline programs](#raytracing-pipeline-programs). The application allocates and populates the buffer directly by CPU upload, `CopyBufferRegion`, or shader UAV writes. There is no opaque per-slot data or dedicated update API. The application can repopulate slots between bindings, subject to the immutability window for [`DispatchList`](#dispatchlist) work in [rule 14](#compatibility-and-validation).

[`SetProgram`](#setprogram) binds each program table with one [`ID3D12WorkListSignature*`](#work-list-signature). At Tier 2, the bound `pBindings[]` array may hold multiple program tables, one for each array entry whose binding `Type` is `_PROGRAM_TABLE`. Each list in the continuation chain uses the signature/binding pair its `SignatureIndex` selects. Two array entries may pair the same signature with different program tables, for example a per-list table of currently active programs, and each list picks the pair that fits its workload.

---

## Program table record layout

Each program table slot is a `D3D12_PROGRAM_IDENTIFIER` followed by the slot's program-table-record local root arguments, the local-root-argument bytes not overridden per record by program command signature args (see [rule 6](#compatibility-and-validation)):

```
record = { D3D12_PROGRAM_IDENTIFIER (32 bytes) | local root arguments }
```

- `D3D12_PROGRAM_IDENTIFIER` is a 32-byte opaque identifier (the same value type used by [Work Graphs](WorkGraphs.md) and [Raytracing](Raytracing.md) for the same purpose), obtained via `ID3D12StateObjectProperties1::GetProgramIdentifier`.
- The local root arguments are packed in local root signature order with the per-field packing rules raytracing uses for [shader records](Raytracing.md#shader-record): root descriptors and descriptor handles are each 8 bytes and 8-byte aligned and root constants are an array of DWORD values with no extra padding. Only the bytes not overridden per record are packed. An overridden arg contributes zero tail bytes and leaves no placeholder, so the tail is compressed rather than the full local root signature layout with holes.
- The per-slot stride is the binding's `Table.StrideInBytes`: `0` for the broadcast form, or at least `sizeof(D3D12_PROGRAM_IDENTIFIER) = 32` bytes and 8-byte aligned (see [Program table slot layout](#program-table-slot-layout)). Because [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING::Table.StartAddress`](#d3d12_work_list_program_table_binding) is also 8-byte aligned, every slot starts at an 8-byte-aligned offset (slot `N` lives at `N * ByteStride`). Whether HW needs more alignment for program-identifier fetch is an [open question](#open-issues).

When no program in the table uses a local root signature, every slot is just the 32-byte identifier (apps may still set `ByteStride > 32` for app-side padding).

> The per-field packing of local root arguments matches raytracing's [shader records](Raytracing.md#shader-record), so apps already familiar with shader-table authoring should find this natural. Per-slot and per-buffer alignment requirements are looser (8 bytes vs. raytracing's 32/64). Whether they should be tightened is an [open question](#open-issues).

---

## Subobject variation mask

Programs reachable through a table may differ only in the subobjects identified by `SubobjectMask` on [`D3D12_WORK_LIST_SIGNATURE_DESC`](#d3d12_work_list_signature_desc). The mask selects `D3D12_PIPELINE_STATE_SUBOBJECT_TYPE` values and must cover the intended variants (for example, different VS/PS combinations). Full validation is GPU-side because the table is app-authored. See the subobject-mask-adherence rule in [Compatibility and Validation](#compatibility-and-validation).

```c++
typedef enum D3D12_PIPELINE_STATE_SUBOBJECT_MASK
{
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_VS              = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_VS),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_PS              = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_PS),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_DS              = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_DS),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_HS              = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_HS),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_GS              = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_GS),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_CS              = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_CS),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_STREAM_OUTPUT   = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_STREAM_OUTPUT),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_BLEND           = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_BLEND),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_SAMPLE_MASK     = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_SAMPLE_MASK),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_RASTERIZER      = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_RASTERIZER),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_DEPTH_STENCIL   = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_INPUT_LAYOUT    = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_INPUT_LAYOUT),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_IB_STRIP_CUT_VALUE = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_IB_STRIP_CUT_VALUE),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_PRIMITIVE_TOPOLOGY = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_PRIMITIVE_TOPOLOGY),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_SAMPLE_DESC     = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_SAMPLE_DESC),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_VIEW_INSTANCING = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_VIEW_INSTANCING),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_AS              = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_AS),
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK_MS              = (1 << D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_MS),
} D3D12_PIPELINE_STATE_SUBOBJECT_MASK;
```

> Note: This enum lists only the pipeline-state subobject types that are permitted to vary across program-table entries. States that must be uniform across the table (e.g. the global root signature) aren't included. Local root signatures and program command signatures are outside the mask: programs in one table may use different ones, subject to [rules 1, 6, and 36](#compatibility-and-validation).

> A mask of 0 is valid but uncommon. It suits a table whose entries share one `D3D12_PROGRAM_IDENTIFIER` and differ only in their local root arguments. Applications that need program variation typically set at least one bit.

---

## Program table entries

Each program table slot holds a single `D3D12_PROGRAM_IDENTIFIER` followed by the configured local-root-arguments payload. Identifiers are obtained from state-object generic programs via:

```c++
D3D12_PROGRAM_IDENTIFIER ID3D12StateObjectProperties1::GetProgramIdentifier(
    LPCWSTR pProgramName
);
```

The application is free to obtain identifiers once at state-object creation time and reuse them, or to look them up on demand.

Initialize every entry used for a program lookup, even if no draw or dispatch work results. For example, an empty hybrid primary can still need to look up its program command signature for [opt-in batch instrumentation](#empty-record-scopes). Unused entries need not be initialized.

Every referenced program must meet the [state object eligibility rules](#state-object-integration-for-program-table-programs) and be compatible with the signature. Differences between programs must be covered by [`SubobjectMask`](#subobject-variation-mask). When `ByteStride` is nonzero, each program's [local root argument bytes not overridden by records](#local-root-signatures) must fit within `ByteStride - sizeof(D3D12_PROGRAM_IDENTIFIER)`. With a zero stride, the per-slot limit does not apply, but the bound range must still hold the single broadcast record's identifier and stored local root arguments.

---

## State object integration for program-table programs

Programs whose identifiers may appear in a program table are sourced exclusively from [generic programs](WorkGraphs.md#generic-programs) declared in an [`ID3D12StateObject`](Raytracing.md#state-objects). Free-standing `ID3D12PipelineState*` objects created via `CreateGraphicsPipelineState` / `CreateComputePipelineState` are not eligible. (This section covers the graphics-class and compute-class case. Raytracing-class shaders are also state-object-resident and use the same `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION` mechanism to attach a program command signature, but they live inside an RTPSO and are reached via shader-table records rather than program-table slots. See [Raytracing pipeline programs](#raytracing-pipeline-programs) for that path.)

Associating a [program command signature](#createprogramcommandsignature) at state object creation gives the driver the fixed indirect-argument layout when it compiles each participating program. The driver compiles binding access directly into the program with fixed offsets. At execution, the system supplies the base addresses of the records and program-table slot. The program fetches each stored value at its fixed offset. System-supplied values, such as an incrementing constant, are computed at invocation instead.

For each root-binding argument, the program command signature's `Binding` selects the global or local root signature. Its [`Source`](#d3d12_indirect_argument_source) determines where the value comes from and how often it can vary, not when it is resolved. Every binding it supplies is resolved per execution, including `_PROGRAM_TABLE_RECORD` values.

The association uses a Program Command Signature subobject ([`D3D12_STATE_SUBOBJECT_TYPE_PROGRAM_COMMAND_SIGNATURE`](#program-command-signature-state-object-subobject)) and the standard `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION` mechanism.

A single program command signature subobject can be associated with one or many generic programs in the state object via `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`, the same way Root Signatures are associated. Programs that share the same per-PSO arg layout naturally share one program command signature. The association lets the program command signature supply two pieces of root state to each associated program automatically, with different override rules for each:

- **Global root signature** (`pGlobalRootSignature`): required when any arg with a `RootParameterIndex` has `Binding == _GLOBAL_ROOT_SIGNATURE` or any associated shader has a global root signature in scope ([validation rule 26](#compatibility-and-validation)). When supplied, it applies to every associated program, and args with `Binding == _GLOBAL_ROOT_SIGNATURE` may override some, all, or none of its bindings per record. A program may declare its own global root signature association in the state object only if it matches the program command signature's `pGlobalRootSignature`. Declaring a different one is invalid. All program command signatures referenced by the same [`ID3D12WorkListSignature`](#createworklistsignature) must share this `pGlobalRootSignature` when it is non-null. The global root signature is optional so that apps that don't need common bindings across PSOs can skip it.
- **Local root signature**: optional, per program, so that apps that don't need per-program bindings can skip it. The program command signature supplies it only on the implicit path. On the implicit path, [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) / [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) args declare it, and the runtime adds the synthesized local root signature as a state-object subobject covering the program command signature's associated programs. On the explicit path, a standard `D3D12_LOCAL_ROOT_SIGNATURE` subobject and `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION` supply it, using per-export associations, a default association for everything else, or any mix. Graphics-class and compute-class generic programs can use either path. Raytracing-class shaders can use only the explicit path ([validation rule 21](#compatibility-and-validation)). Their local root arguments come from shader tables, which program command signatures do not touch. See [Local root signatures](#local-root-signatures) for the resulting per-slot local-root-arguments layout.

Most programs need some resource bindings, so a typical program command signature supplies a global root signature (via `pGlobalRootSignature`), a local root signature (via inline args or a separate state-object subobject + association), or both. A program command signature with neither is valid, but is useful only for shaders that declare no typical resource bindings, such as shaders that use only vertex buffer inputs.

Requirements:

- Every generic program whose identifier may appear in a program table **must** have a program command signature subobject associated with it.
- When a list references the slot, the associated program command signature must be one of the [`ID3D12ProgramCommandSignature`](#createprogramcommandsignature)s in `pProgramCommandSignatures[]` of the list's [`ID3D12WorkListSignature`](#id3d12worklistsignature): the directly bound work list signature in the direct-bind path, or the one selected by `SignatureIndex` from the bound [`ID3D12WorkListSignatureArray`](#id3d12worklistsignaturearray) in the array bind path.
- A generic program with a program command signature association is **exclusive to Work Lists**. It can be referenced only by its program identifier in a program table. Binding it directly via [`SetProgram`](#setprogram), using it as a work-graph node, or invoking it through any non-[`DispatchList`](#dispatchlist) path is invalid.
  - If the same shader configuration is needed both inside and outside Work Lists, declare it as **two** generic programs: one with the program command signature associated (for Work Lists) and one without (for direct use). The two can live in different state objects, or in the same state object under different program names.

**Mixing state objects in a single table.** A program table may hold identifiers for programs sourced from more than one `ID3D12StateObject`. The only constraints are the per-program requirements above, each program must have a program command signature associated that is one of those referenced by the bound work list signature, and each program must satisfy the table's `SubobjectMask`. Apps may freely partition their programs across state objects for build-time or lifetime reasons without affecting program table eligibility.

**Partial graphics programs.** A program command signature is a compile-time specialization input in the same sense as a local or global root signature: the driver compiles its argument-unpack semantics directly into the shader code, and the program command signature is associated with the shaders via `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`. Like a root signature, it must be associated with the shaders at [partial-program](PartialGraphicsPrograms.md) construction for them to be usable with Work Lists. Shaders compiled without one are not Work-Lists-capable. The construction-time association is carried into any generic program that references those shaders by name, via the underlying export. A program command signature association is only valid on shader exports: the state-object validator rejects any attempt to declare one at the link step, so there is no link-time program command signature that could differ from the construction-time association. A program command signature has no in-shader form (unlike a root signature), so it is specified purely by association with the shaders.

---

## Local root signatures

The **local root signature (LRS)** defines each program's own binding space. Unlike the shared global root signature (GRS), it lets PSOs in one work list signature have different local layouts and per-record binding behavior. On the implicit path, the program command signature synthesizes one local root signature for all its programs. On the explicit path, each program resolves its own through state-object associations, so programs that share a program command signature may use different ones ([rule 36](#compatibility-and-validation)). See [Uniformity constraints](#uniformity-constraints-across-program-command-signatures) for the shared global root signature.

### Two authoring paths

A program command signature can author its local root signature one of two ways:

1. **Implicit (graphics-class and compute-class only).** Declare [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) arguments, [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) arguments, or both in `pArgumentDescs[]` with `Binding == _LOCAL_ROOT_SIGNATURE`. Each gives a complete `D3D12_ROOT_PARAMETER1` or `D3D12_STATIC_SAMPLER_DESC1` and a `Source`. The runtime synthesizes the local root signature and inserts a `D3D12_LOCAL_ROOT_SIGNATURE` subobject covering every shader associated with the program command signature. No separate `ID3D12RootSignature*` or association is needed. To inspect or share the synthesized root signature, optionally retrieve it through [`ID3D12ProgramCommandSignature::GetSynthesizedLocalRootSignature`](#id3d12programcommandsignature). See [rules 22-23](#compatibility-and-validation).

2. **Explicit (all three executable classes).** Create an `ID3D12RootSignature*` with `D3D12_ROOT_SIGNATURE_FLAG_LOCAL_ROOT_SIGNATURE` and wrap it in a `D3D12_STATE_SUBOBJECT_TYPE_LOCAL_ROOT_SIGNATURE` subobject. Associate it with shaders through `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`, using per-export associations, a default for the remaining exports, or both. Conventional arguments (`_CONSTANT`, `_CONSTANT_BUFFER_VIEW`, and so on) with `Binding == _LOCAL_ROOT_SIGNATURE` select local slots by `RootParameterIndex` where those arguments are supported. The program command signature does not reference this local root signature, so [rule 36](#compatibility-and-validation) checks those arguments against it when a state object resolves the association, not at [`CreateProgramCommandSignature`](#createprogramcommandsignature). Raytracing-class signatures support only the explicit path.

Within a single program command signature, the two paths are mutually exclusive (mixing `_INLINE_*` local root signature args with conventional `Binding == _LOCAL_ROOT_SIGNATURE` args is rejected, as described in [validation rule 22](#compatibility-and-validation)). Different program command signatures in the same work list signature can independently pick different paths.

### Why no implicit-args path for the global root signature

When present, the global root signature is authored as a separate `ID3D12RootSignature*` and shared across every program command signature in a work list signature (see [Uniformity constraints](#uniformity-constraints-across-program-command-signatures)). Inline root signature declarations apply only to the per-program-command-signature local root signature. The global root signature has no implicit-args authoring path.

### Storage of local root arguments

Byte storage of local root arguments differs by class:

- **Graphics-class and compute-class**: the local-root-argument bytes not overridden per record follow the program identifier in each program-table slot, the way local root arguments do in a raytracing [shader record](Raytracing.md#shader-record). Overridden bytes come from the records instead (see [Record byte layouts](#record-byte-layouts)) and leave no placeholder in the tail.
- **Raytracing-class**: local root arguments live in shader-table records inside the SetProgram-bound [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) using the standard raytracing shader-record layout. See [Local root arguments in raytracing-class signatures](#local-root-arguments-in-raytracing-class-signatures).

The argument-packing layout is the same in both: each argument is placed at its individual alignment (8-byte alignment for root descriptors and descriptor handles, and tightly packed DWORDs for root constants) in declaration order, matching the layout specified for raytracing local root signatures. See [Record byte layouts](#record-byte-layouts) for how the program command signature arg list determines record byte layouts (primary record, secondary record, LRA tail).

> A nice-to-have follow-on, HLSL inline syntax for declaring a local root signature next to a non-library-target shader, analogous to the `RootSignature("...")` attribute that already works for global root signatures and lib-target locals, is captured under [Open Issues](#open-issues). It is not required for Work Lists to be usable. The programmatic associations above are sufficient.

### Rules

- **Binding completeness (uniform across all classes).** The combination of a shader's **global** root signature (the one shared across every program command signature in a bound work list signature) and its applicable **local** root signature must define all resource bindings the shader declares, with no overlap, exactly as in raytracing.

Rules for the graphics-class and compute-class program-table storage path (for raytracing-class shaders see [Local root arguments in raytracing-class signatures](#local-root-arguments-in-raytracing-class-signatures)):

- Different programs in the same table may have different local root signatures (or none). On the explicit path, this includes separate programs that share one program command signature, provided each program's local root signature is compatible with that signature's local-binding args ([rule 36](#compatibility-and-validation)). Each slot's LRA bytes are interpreted per the local root signature of the program identifier the slot currently holds, and span only that program's bytes not overridden per record (see [rule 6](#compatibility-and-validation)).
- With a non-zero stride, every program that may appear in the table must fit its non-overridden local root arguments, sized with the raytracing local-root-signature size calculations over that subset, within `Table.StrideInBytes - sizeof(D3D12_PROGRAM_IDENTIFIER)`. A program with no local root signature is always compatible. The broadcast form (`Table.StrideInBytes == 0`) has no such ceiling: every index resolves to the single record at the table's start address, which holds the identifier plus that program's LRA with no next-slot boundary.
- If no program command signature in the work list signature has a local root signature (neither inline-args nor associated state-object subobject) and no programs in the table have a local root signature association, every slot's LRA portion is empty. In that case, `ByteStride` only needs to fit the program identifier (32 bytes, plus any app-side padding), or be `0` for the broadcast form.

> The hardware-specialization story is the same as for raytracing: the driver sees the local root signature (along with the program command signature's per-arg layout) at state-object compile time and can emit specialized argument unpack code.

> **What the local root signature carries vs. what the program command signature args carry.** The two are orthogonal, and the driver needs both to emit the unpack code. The local root signature is the binding *structure*: which local slots exist and what each is (type, register binding, descriptor ranges, size), the targets of the unpacked values. The program command signature args are the per-record *sourcing partition*: whether each local slot is overridden per record or takes its static default from the LRA tail, which record holds each overridden slot, and, for `_32BIT_CONSTANTS` slots, the DWORD sub-range split. The local root signature does not describe this partition, so the args, not the local root signature, determine each local slot's record bytes. Every per-record-sourced local arg, including non-constant CBV, SRV, UAV, and descriptor table args, therefore contributes to the record byte layout and counts when sizing the record ([rule 25(e)](#compatibility-and-validation)). It is never zero-sized. The driver does not receive the root-parameter structure a second time through the args: it arrives once via the local root signature, and the args carry only the sourcing partition and the constant sub-range split.

---

## Raytracing pipeline programs

Raytracing is a separate executable class from compute and graphics (including mesh via `_DISPATCH_MESH`). A raytracing list uses one RTPSO and its four shader tables, not a [program table](#program-table). Bind them on the command list through [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) at [`SetProgram`](#setprogram). The [`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) payload contains only the per-execution dimensions ([`D3D12_DISPATCH_RAYS_DIMENSIONS`](#d3d12_dispatch_rays_dimensions): `Width`, `Height`, `Depth`).

> **Capability gate.** Check [`D3D12_FEATURE_DATA_WORK_LISTS::DispatchRaysSupported`](#d3d12_feature_data_work_lists) through [`CheckFeatureSupport`](#checkfeaturesupport) before authoring a raytracing-class program command signature. This capability is independent of [`D3D12_WORK_LISTS_TIER`](#d3d12_work_lists_tier). A Tier 1 device can report either value. Without it, [`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects [`D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions).

The RTPSO is bound directly as `ID3D12StateObject*` in the raytracing binding's `pRaytracingStateObject` member. There is no Work-Lists-specific identifier the app must extract from the RTPSO. Each raytracing-class binding in a Tier 2 signature array may reference a different RTPSO and shader-table set. `SignatureIndex` selects the one-PCS raytracing work list signature and its paired RTPSO/shader-table binding together, so continuation lists may switch RTPSO and program command signature. The array-wide shared-global-root-signature rule applies: every PCS in every work list signature in the array references the same `pGlobalRootSignature`, matching the single command-list compute-root binding state across the full dispatch and continuation chain.

Every raytracing shader that a work list dispatch actually invokes must have the selected work list signature's single program command signature associated with it, through the standard `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION` resolution rules. Shaders that sit in a bound shader table but are never invoked are unconstrained, and other shaders in the same RTPSO may use a different program command signature or none. This is the same scoping raytracing already uses for global root signatures (see [Raytracing.md](Raytracing.md)), which likewise constrains only the shaders a dispatch invokes. A missing or mismatched association on an invoked shader is invalid and results in undefined behavior. The core runtime cannot validate it. Diagnosing it requires GPU-based validation, a sub-feature of the debug layer: the shader identifiers live in GPU memory, and which shaders a dispatch invokes is only knowable as it executes.

Shader-table records (raygen, miss, hit groups, callables) are populated using `ID3D12StateObjectProperties1::GetShaderIdentifier(LPCWSTR shaderName)`. Those shader tables are then named in the [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) at SetProgram time.

---

### Local root arguments in raytracing-class signatures

Raytracing-class shaders associate a local root signature through the standard `D3D12_LOCAL_ROOT_SIGNATURE` subobject and `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`, using per-export associations, a default association for everything else, or any mix. See [Local root signatures](#local-root-signatures). Their local root arguments live in standard raytracing shader-table records referenced by the bound [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding), not in the per-slot space after a program identifier as for graphics-class and compute-class.

**Raytracing-class program command signatures cannot override local root arguments per invocation.** Graphics-class and compute-class arguments with `Binding == _LOCAL_ROOT_SIGNATURE` can override fields per record and omit those fields from the program table slot. Raytracing uses standard **shader-table records** as written. The program command signature cannot substitute fields. Geometry, instance, and hit-group selection can still vary local arguments by selecting different shader-table records. Program command signature arguments can still vary global root bindings per invocation. See [validation rule 21](#compatibility-and-validation).

### Using the same RTPSO with and without Work Lists

The same RTPSO can serve both Work Lists and ordinary raytracing. An RTPSO may hold shaders associated with different program command signatures, and shaders with no association at all. A work list dispatch constrains only the shaders it actually invokes: those must carry the selected work list signature's program command signature. Violating that is undefined behavior. Diagnosing it requires GPU-based validation, a sub-feature of the debug layer, and validation never changes command-list execution.

Every valid raytracing-class PCS preserves the standard RTPSO shader-table local-root layout. [Validation rule 21](#compatibility-and-validation) rejects every raytracing-class PCS arg with `Binding == _LOCAL_ROOT_SIGNATURE` and rejects `_INLINE_ROOT_PARAMETER` and `_INLINE_STATIC_SAMPLER`, so a PCS cannot alter or synthesize the RTPSO's local root signature layout or source local-root bytes outside standard shader-table records.

PCS associations do not change ordinary `DispatchRays` or `ExecuteIndirect` ray-dispatch semantics. Direct and indirect ray dispatch obtain dimensions, shader tables, and root state through their ordinary APIs. No Work Lists record sourcing or argument-unpack behavior is applied. Shader identifiers and shader-table records may be reused across ordinary and Work Lists invocation, provided that on the Work Lists path every invoked shader satisfies the program command signature and global root signature requirements above (rules 1 and 19). Outside Work Lists, the PCS does not execute and performs no root-parameter updates, including for system-sourced args.

This specification does not require one program command signature across an entire RTPSO and does not prescribe how a driver represents this internally. Within a single work list, every raytracing shader the dispatch invokes shares one program command signature, the one on the selected work list signature. Across a [continuation](#dispatch-list-continuations) chain the program command signature can still vary, because each list selects its own work list signature and paired binding through `SignatureIndex`.

---

### App-side flow

```c++
// 1. Create a PCS with _DISPATCH_RAYS_DIMENSIONS (Width, Height, Depth)
// and any per-execution global root arguments. Rule 21 prohibits local
// overrides. Associate D3D12_LOCAL_ROOT_SIGNATURE in the RTPSO and store
// the local arguments in shader-table records.
ComPtr<ID3D12ProgramCommandSignature> pPCS = /* CreateProgramCommandSignature(...) */;

// 2. In the RTPSO, associate D3D12_STATE_SUBOBJECT_TYPE_PROGRAM_COMMAND_SIGNATURE
// (pPCS) with every shader this list invokes. Use a per-export or default
// D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION. Other shaders may use another PCS or none.
ComPtr<ID3D12StateObject> pRTPipelineSO = /* CreateStateObject(...) */;

// 3. Create a work list signature containing only pPCS. A SOURCE_SECONDARY_RECORD
// argument makes it hybrid. With only PRIMARY_RECORD ray dimensions it is fully inline.
ComPtr<ID3D12WorkListSignature> pWLS = /* CreateWorkListSignature with pPCS */;

// 4. Bind the RTPSO and four shader tables using _RAYTRACING. The table
// fields match D3D12_DISPATCH_RAYS_DESC.
D3D12_WORK_LIST_RAYTRACING_BINDING rtBinding = {};
rtBinding.pRaytracingStateObject    = pRTPipelineSO.Get();
rtBinding.RayGenerationShaderRecord = /* ... */;
rtBinding.MissShaderTable           = /* ... */;
rtBinding.HitGroupTable             = /* ... */;
rtBinding.CallableShaderTable       = /* ... */;

D3D12_SET_WORK_LIST_DESC setDesc    = {};
setDesc.pSignature                  = pWLS.Get();
setDesc.Binding.Type                = D3D12_WORK_LIST_BINDING_TYPE_RAYTRACING;
setDesc.Binding.pRaytracing         = &rtBinding;

D3D12_SET_PROGRAM_DESC progDesc = {};
progDesc.Type     = D3D12_PROGRAM_TYPE_WORK_LIST;
progDesc.WorkList = setDesc;
pCmdList->SetProgram(&progDesc);

// 5. Store D3D12_DISPATCH_RAYS_DIMENSIONS ({Width, Height, Depth}, 12 bytes)
// in the primary or secondary record as declared by Source. Every execution
// uses the bound RTPSO and shader tables. The primary list starts immediately
// after D3D12_DISPATCH_LIST_INPUT.
D3D12_DISPATCH_LIST_DESC dispatchDesc = {};
dispatchDesc.DispatchListInput = /* GPU VA of D3D12_DISPATCH_LIST_INPUT */;
dispatchDesc.MaxPrimaryRecords = /* upper bound on emitted primary records */;
pCmdList->DispatchList(&dispatchDesc);
```

---

## Populating the program table

The program table is just an ordinary buffer. There is no dedicated update API. The application writes records into the buffer using whatever mechanism best fits the data flow:

- **CPU upload**, `memcpy` into a mapped upload-heap buffer, optionally followed by `CopyBufferRegion` to a default-heap buffer.
- **GPU copy**, `CopyBufferRegion` from a staging buffer that already holds records.
- **Shader writes**, UAV writes from any shader stage, e.g. a per-frame compute culling/binning pass that picks active programs on the GPU and authors their local root arguments.

Slot `N` is at byte offset `N * ByteStride`, using the stride bound by [`SetProgram`](#setprogram) in [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding). The application can update only the slots that change. Unwritten slots do not affect a [`DispatchList`](#dispatchlist) that never indexes them.

Complete table writes and any required synchronization before [`SetProgram`](#setprogram) executes on the GPU. This can include a barrier from `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS` / `_COPY_DEST` to `D3D12_BARRIER_ACCESS_COMMON` or `_SHADER_RESOURCE` plus any [additional shader access](#resource-states-and-synchronization). Keep the contents unchanged until all referencing [`DispatchList`](#dispatchlist) or [`DispatchList1`](#dispatchlist1) chains retire, per [rule 14](#compatibility-and-validation). An upstream compute pass can populate active programs between bindings, outside this immutability window.

At [`DispatchList`](#dispatchlist) execution, the implementation uses the bound [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING::Table.StartAddress`](#d3d12_work_list_program_table_binding) and each primary record's `ProgramTableIndex` to find the program and local root arguments for its executions.

---

# Binding via SetProgram

Before calling [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1), the application binds the work list signature (or signature array) and its paired [tagged binding](#d3d12_work_list_binding) on the command list via [`SetProgram`](#setprogram). The tagged binding is a program table (for graphics-class and compute-class signatures) or an RTPSO + shader tables (for raytracing-class signatures). Both Work Lists descriptions may also supply an optional [timestamp query-heap binding](#d3d12_work_list_timestamp_query_binding).

The direct-bind path uses [`D3D12_PROGRAM_TYPE_WORK_LIST`](#d3d12_program_type) and [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) (one signature + one tagged binding, no validation hooks), valid on every Tier 1+ device. The array bind path uses [`D3D12_PROGRAM_TYPE_WORK_LIST1`](#d3d12_program_type) and [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1) (`pSignatureArray` with one or more signatures + parallel `pBindings[]` + optional `ValidationProgramTable`), only valid on devices reporting `WORK_LISTS_TIER_2`.

For [`DispatchList`](#dispatchlist), the directly bound work list signature determines the executable class at command-list recording time, so [`MaxPrimaryRecords`](#d3d12_dispatch_list_desc) bounds that single list for any class. For [`DispatchList1`](#dispatchlist1), the selected signature determines which [per-class primary-record bound](#primary-record-limits) applies to each list.

Each signature's paired binding is a [`D3D12_WORK_LIST_BINDING`](#d3d12_work_list_binding): one for the direct-bind path, or one per signature for the array bind path. For graphics-class and compute-class signatures, its `ProgramTable` member ([`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding)) names the program-table buffer, stride, and slot count. For raytracing-class signatures, its `pRaytracing` member ([`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding)) names the RTPSO and four shader tables. All bindings persist across continuations and are shared by every list in the chain ([Compatibility rules 14 and 18](#compatibility-and-validation)). Changing a binding requires another [`SetProgram`](#setprogram). The signature or signature array remains bound until [`SetProgram`](#setprogram) or `SetPipelineState` sets a different program or pipeline state.

---

## Compatibility of bind type with dispatch method

| Bound | [`DispatchList`](#dispatchlist) (Tier 1) | [`DispatchList1`](#dispatchlist1) (Tier 2) |
|---|---|---|
| single binding (`WORK_LIST`) | valid | valid, `SignatureIndex` must be 0 |
| array binding (`WORK_LIST1`) | invalid (array bindings are Tier 2 only) | valid, `SignatureIndex` indexes the bound array |

A Tier 2 caller can bind one signature through [`D3D12_PROGRAM_TYPE_WORK_LIST`](#d3d12_program_type) and use [`DispatchList1`](#dispatchlist1) for [continuations](#dispatch-list-continuations) without per-list signature selection or [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks). The common wait and flush flags do not require `DispatchList1`. Tools attaching validation hooks to one signature must use [`D3D12_PROGRAM_TYPE_WORK_LIST1`](#d3d12_program_type), with `NumSignatures == 1` and `SignatureIndex == 0` in every input. [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) has no `ValidationProgramTable` field.

---

# Tier 2 Dispatch Features

Tier 2 adds GPU-driven continuation chains, multi-signature dispatch, and the [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks) mechanism. The added surface:

- **[`DispatchList1`](#dispatchlist1)**, the Tier 2 dispatch entry point. It takes a CPU-side [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1) with the GPU address of the first [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1), [per-class primary-record bounds](#primary-record-limits), and the [`MaxGraphicsPrimaryLists`](#maxgraphicsprimarylists) bound.
- **[`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1)**, per-list input adding `SignatureIndex` (multi-signature selection) and `NextDispatchList` (continuation pointer).
- **[`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags)**, the `DispatchList1`-only bit in the shared `D3D12_DISPATCH_LIST_FLAGS` enum. Out-of-order graphics, wait, and memory-flush controls are common to both tiers.
- **[`CreateWorkListSignatureArray`](#createworklistsignaturearray)**, creates the multi-signature aggregation object [`ID3D12WorkListSignatureArray`](#id3d12worklistsignaturearray), bound for dispatch via [`SetProgram`](#setprogram) with `D3D12_PROGRAM_TYPE_WORK_LIST1`.
- **[GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks)**, validation-program-table mechanism for catching corrupted dispatch list contents on the GPU timeline (debug-layer use case, with the mechanism and array-binding requirement described in the linked section).

Continuation chains use [`_INPUT1`](#d3d12_dispatch_list_input1) throughout. Every continuation target is another [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1). Tier 1 implements none of this added API.

---

## MaxGraphicsPrimaryLists

The `MaxGraphicsPrimaryLists` member of [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1) is the application's upper bound on the number of graphics-class primary lists in this call's continuation chain (including the head list when it is graphics-class). Empty graphics-class lists count too. A value of `0` permits no graphics-class lists, even empty ones. Graphics-class includes signatures whose dispatch-trigger argument is [`_DRAW`](#supported-argument-types), [`_DRAW_INDEXED`](#supported-argument-types), or [`_DISPATCH_MESH`](#supported-argument-types). Implementations may use this bound to size resources allocated at command-list recording time. Exceeding the bound at execution time is undefined behavior.

Examples:

| Chain | `MaxGraphicsPrimaryLists` |
|---|---|
| single graphics primary list, no chain | 1 |
| single compute primary list, no chain | 0 |
| compute → graphics → compute → graphics → compute | 2 |
| compute → compute → compute → compute | 0 |
| graphics → graphics → graphics | 3 |
| mesh → graphics → mesh | 3 |
| compute → mesh → graphics → raytracing | 2 |

---

# Signature Selection

> Tier 2 only. **Signature selection** lets each list choose its work list signature through [`SignatureIndex`](#d3d12_dispatch_list_input1). This supports phases with different signatures, such as variable compute phases followed by graphics. Create an [`ID3D12WorkListSignatureArray`](#createworklistsignaturearray) with [`CreateWorkListSignatureArray`](#createworklistsignaturearray), bind it with [`SetProgram`](#setprogram) and `D3D12_PROGRAM_TYPE_WORK_LIST1`, and dispatch with [`DispatchList1`](#dispatchlist1). See [Binding via SetProgram](#binding-via-setprogram) for the two bind paths.

A signature array carries one or more [work list signatures](#work-list-signature). Each dispatch list selects exactly one of them via `D3D12_DISPATCH_LIST_INPUT1::SignatureIndex` (which must be `0` when `NumSignatures == 1`). Different lists in a [continuation](#dispatch-list-continuations) chain may freely pick different signatures (when there are multiple).

When the array carries multiple signatures, a single GPU-driven multi-list pipeline can switch among logical modes between continuation lists, for example, alternating between a draw-shaped signature and a dispatch-shaped one, or between two draw signatures that update different incidental state, without any CPU intervention between phases.

---

## Uniformity constraints across program command signatures

These constraints apply to the **set of [program command signatures](#createprogramcommandsignature) used together within a single [`DispatchList`](#dispatchlist) or [`DispatchList1`](#dispatchlist1) call**. That set is:

- For a single [`ID3D12WorkListSignature`](#createworklistsignature) bound directly: its own `pProgramCommandSignatures[]`. Validated at [`CreateWorkListSignature`](#createworklistsignature).
- For Tier 2 multi-signature dispatch via [`ID3D12WorkListSignatureArray`](#createworklistsignaturearray): the union of `pProgramCommandSignatures[]` across every bound work list signature in the array. Validated at [`CreateWorkListSignatureArray`](#createworklistsignaturearray). Within a single work list signature it's already validated by the constructor.

The [secondary-list shape](#secondary-list-shape) is uniform within each work list signature, but need not match across work list signatures in an array. The following constraints apply to the relevant set:

1. **Shared global root signature.** Every program command signature in the set must reference the same `pGlobalRootSignature`. Within a single work list signature this is validated by [`CreateWorkListSignature`](#createworklistsignature), which sources the shared root signature from `pProgramCommandSignatures[0]->pGlobalRootSignature` and validates that every other program command signature in the work list signature uses the same one. Across work list signatures in a signature array, [`CreateWorkListSignatureArray`](#createworklistsignaturearray) validates that `pSignatures[0]->pProgramCommandSignatures[0]->pGlobalRootSignature` matches the same field for every other program command signature reachable from every other work list signature in the array. This remains one shared GRS even when continuation slots select different RTPSOs: the command list has one compute-root binding state across the complete `DispatchList1` call and its continuations, and command-list-provided global arguments not overridden by records come from that state.
2. **Identical set of updated root parameters within a class.** Graphics-class program command signatures ([`_DRAW`](#supported-argument-types) / [`_DRAW_INDEXED`](#supported-argument-types) / [`_DISPATCH_MESH`](#supported-argument-types)) all write the same set of graphics root parameter indices. Compute-class ([`_DISPATCH`](#supported-argument-types) / [`_FIXED_DISPATCH`](#_fixed_dispatch)) and raytracing-class ([`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions)) program command signatures all write the same set of compute root parameter indices. Graphics-class may touch a completely different set of `RootParameterIndex` values than compute-class, because the two classes write to independent binding sets, see [Root signature bindings](#root-signature-bindings). Within a class, different program command signatures may use different argument *types* for a given root parameter (e.g. one updates root constant 3 with `INCREMENTING_CONSTANT`, another with a literal `CONSTANT`), but each must update exactly the same set of root parameter slots in its class's binding set. The rule applies *per `Binding`*: args declared with [`Binding == GLOBAL_ROOT_SIGNATURE`](#d3d12_indirect_argument_binding) participate in this uniformity check on the shared global root signature. Args declared with `Binding == LOCAL_ROOT_SIGNATURE` are program-local and need not match across program command signatures. This guarantees that no global root parameter is unexpectedly carried over from a previous list when a new list of the same class with a different program command signature starts.
3. **Identical set of touched IA slots across graphics-class program command signatures.** Graphics-class program command signatures must agree on the set of vertex-buffer slot indices touched by their [`_VERTEX_BUFFER_VIEW`](#supported-argument-types) args and on the presence/absence of an [`_INDEX_BUFFER_VIEW`](#supported-argument-types) arg, see [Input Assembler bindings](#input-assembler-bindings). Same rationale as the root-parameter-uniformity constraint above, but applied to the IA binding state (which is independent of the root parameter binding state). Without this, an IA slot a previous program command signature wrote per-record would leak into a later graphics-class program command signature's executions that expect to inherit the slot from command-list state (`IASetVertexBuffers` / `IASetIndexBuffer`). Compute-class and raytracing-class program command signatures do not use IA bindings, so this constraint is vacuous for them.
4. **Class compatibility within a chain.** A single list operates against records of one executable class (all graphics, all compute, or all raytracing), as described in [Compatibility and Validation](#compatibility-and-validation). Different lists in a [continuation](#dispatch-list-continuations) chain may select work list signatures whose referenced program command signatures are of different classes, e.g. a compute list (GPU-side culling) followed by a graphics list that consumes the records it produced. The command list must satisfy the bind requirements of every class actually used (e.g. render targets bound for graphics lists, a descriptor heap of matching type for descriptor-table records).
5. **Exactly one raytracing-class PCS per work list signature.** A raytracing-class work list signature must contain exactly one program command signature. Raytracing records carry no `ProgramTableIndex`, so no per-record selector can choose among multiple PCSes. The one PCS also supplies that signature's `RecordValidationProgramTableIndex`. Tier 2 switches PCS only by selecting a different raytracing work list signature through `SignatureIndex`. Graphics-class and compute-class work list signatures may contain multiple PCSes because each primary record selects a program and its associated PCS through `ProgramTableIndex`. Validated at [`CreateWorkListSignature`](#createworklistsignature).

Incrementing-constant `Flags` are **not** a uniformity constraint: multiple program command signatures in a work list signature may each contain one incrementing constant and choose different flags. Their destinations remain subject to the root-binding rules above. This does not permit incompatible global root update sets. See [Incrementing constant semantics](#incrementing-constant-semantics).

---

# Dispatch List Continuations

> Tier 2 only. **Continuations** let the GPU follow each list's `NextDispatchList` pointer. The GPU can determine both the number and contents of the phases, for example when variable producer/consumer compute phases precede graphics. Use [`DispatchList1`](#dispatchlist1) with [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1). A Tier 1 [`DispatchList`](#dispatchlist) call executes one list.

The [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) flag (in [`D3D12_DISPATCH_LIST_FLAGS`](#d3d12_dispatch_list_flags)) lets the GPU-resident work of one list determine the *next* list to run, all inside a single CPU-issued [`DispatchList1`](#dispatchlist1) call.

---

## Next-list pointer semantics

When a list is issued with [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) set:

1. The GPU reads `D3D12_DISPATCH_LIST_INPUT1::NextDispatchList` from GPU memory. The timing of this read depends on [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) (see below).
2. If the value is null, traversal stops and no further list starts. The [`DispatchList1`](#dispatchlist1) call completes only after every list it ran has retired, including earlier lists that did not set [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags).
3. If the value is non-null, the GPU starts another list at that GPU header address under the original call's recorded [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1) bounds. It re-evaluates `NumPrimaryRecords`, `Flags`, `SignatureIndex`, `PrimaryRecordStrideInBytes`, the primary records immediately following that header, any [enabled list-scope instrumentation](#instrumentation-scope), and (potentially) another `NextDispatchList`. The selected signature determines which [primary-record bound](#primary-record-limits) applies. [`MaxGraphicsPrimaryLists`](#maxgraphicsprimarylists) continues to bound the graphics-list count across the whole chain. No CPU descriptor is read or modified by following the pointer. There is no recursion limit imposed by the API beyond that graphics-list bound. Each chained list follows the [state-leakage and reset rules](#effect-of-continuations-on-per-list-state) and may itself opt into further continuation.

[`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) controls when `NextDispatchList` can be read. [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) controls graphics record *retirement* order, not continuation *launch* order.

**No wait: the next list may launch before this one retires.** With [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) and no wait, the implementation may read `NextDispatchList` at any time, including at launch. Setting [`_END_WITH_MEMORY_FLUSH`](#d3d12_dispatch_list_flags) or [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) on this list does not change that. The next [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1), its trailing records, and their referenced inputs must already be valid when this list runs. The CPU, appropriately synchronized GPU work before [`DispatchList1`](#dispatchlist1), or an earlier list that set the wait can supply those inputs. Shaders in this list must not write this list's `NextDispatchList`, those inputs, or other data the next list consumes unless this list sets the wait ([rule 13](#compatibility-and-validation)). The continuation itself adds no execution barrier, so the implementation may overlap the lists as capacity permits. Without the wait, the continuation does not order the launch of the two lists' records. The implementation may start launching the next list's records before it has launched all of this list's records, and may interleave them. The next list's graphics ordering still applies: a graphics-class next list that leaves [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) clear keeps its rasterization and output-merger results after those of this list's graphics records, including records not yet launched, as described under that flag's graphics retirement ordering across a list boundary.

**Wait: the next list launches after this and all earlier lists in the call retire.** The app sets [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags). The implementation defers reading `NextDispatchList` until the current list and all earlier lists in the same `DispatchList1` call have retired, including earlier lists that did not set the flag. This lets shaders in the current list write into the memory holding the next [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) (its header, trailing primary records, and referenced record buffers) and then publish the pointer by writing it into the `NextDispatchList` field. Any list whose shaders author the next list's input needs this, whatever its class. An in-order graphics-class list is no exception: its records retire in order, but that says nothing about when the implementation reads the pointer, and the shader that wrote it may belong to any record.

The deferral covers the whole of the *next* [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) header and its trailing primary-record array, not just the current list's `NextDispatchList` field that points at it. Step 3 above re-evaluates the next list's `NumPrimaryRecords`, `Flags`, `SignatureIndex`, `PrimaryRecordStrideInBytes` and primary records as a consequence of following the pointer, so none of them is read before the retire point and a producer shader may author any of them. Those reads occur after any [`_END_WITH_MEMORY_FLUSH`](#d3d12_dispatch_list_flags) the producing list also requested. `NextDispatchList` is named on its own in step 1 only because it is the field whose read timing the flag controls.

**Example: two ways for A to continue to the same prebuilt B.** In both cases, A sets `_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`, B's header and inputs are already valid, and no other dependency or operation requires a wait.

- If A's `NextDispatchList` is prebuilt to point to B and A does not write it, no wait is needed for the continuation.
- If a shader in A writes B's address to A's own `NextDispatchList`, A must set `_END_WITH_WAIT_FOR_COMPLETION` and publish the pointer write, either with a globally coherent UAV write or with `_END_WITH_MEMORY_FLUSH`.

List instrumentation follows the same input-read timing: the deferral also covers the next list's instrumentation fields and operation array. With the wait set, available list `END` operations complete before the next list's `BEGIN` operations. Without it, list `END` is unavailable, and list `BEGIN` or record observations add no cross-list ordering. The wait orders work, but [does not establish a shared timestamp timeline across lists](#timestamp-domains).

**Per-list wait boundary.** For `A(wait) -> B(no-wait)` within one `DispatchList1` call, the wait at `A`'s end is satisfied once `A` and all earlier lists in that call have retired. `B`'s input reads and execution follow that boundary and any requested flush. The wait does not include ordinary commands recorded before the call. If they must complete before the head list consumes its inputs, an appropriately scoped command-list barrier is required before the call. An ordinary command `C` recorded after the call is not ordered after `A` or `B` by either list's wait flag. It may overlap the call where other execution-order and dependency rules permit. When normal ordering does not already supply it, a command-list barrier recorded after the call supplies the required post-call dependency when `C` must wait for work in the call. A wait on a later or final list does not change this distinction.

The application must publish the producer's writes so the next list does not read stale values. It has two options:

- **Shader-managed:** producer shaders use globally coherent UAV writes, which make each value visible beyond the local cache. `DeviceMemoryBarrier` orders writes against other operations in the same shader. It does not publish them. With the wait required by [rule 13](#compatibility-and-validation), no barrier after the final store is needed for the next list to observe it. Paying the coherence cost on each write can be significantly less efficient than a list-end flush for a producer with many writes.
- **Implementation-managed:** the application also sets [`_END_WITH_MEMORY_FLUSH`](#d3d12_dispatch_list_flags), allowing normal cached writes. The implementation publishes those writes at list end. With many writes this can cost less: stores can hit in cache, and the cost is paid once at list end.

Without either mechanism, the next list's reads are undefined ([rule 28](#compatibility-and-validation)). [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) orders the continuation but does not publish writes.

With either publication mechanism, the producer need not order its writes relative to one another for the next list's benefit. For example, it need not write record bodies, insert a barrier, and then write the fields that trigger consumption. The wait required by [rule 13](#compatibility-and-validation) prevents the next list from seeing intermediate state. The flush changes publication cost, not this ordering. Dependencies within the producing list still apply.

The memory holding the next [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) header, its trailing primary records, and every input array they reference is subject to the same resource-state and alignment requirements as the original list's input, see [Resource States and Synchronization](#resource-states-and-synchronization).

> **Chain length and termination.** [`D3D12_DISPATCH_LIST_DESC1::MaxGraphicsPrimaryLists`](#maxgraphicsprimarylists) caps the number of graphics-class lists the chain may execute. Compute-class and raytracing-class lists do not count, and there is no spec-level cap on how many of them the chain may follow. Each continuation runs a fresh per-list dispatch under the original call's fixed bounds. The [primary-record limits](#primary-record-limits) bound each list individually, not the number of compute-class or raytracing-class lists. Chains do not accumulate driver state and do not require unbounded internal storage.
>
> A compute-class or raytracing-class list with [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) set and a non-null `NextDispatchList` always continues, including in pathological cases such as a producer-shader bug that writes a self-referencing `NextDispatchList`, in which case only GPU-engine TDR bounds the chain. Treat producer code that authors `NextDispatchList` values as correctness-critical: it alone decides whether the chain terminates.
>
> Normal command-list execution timing still applies. A [`DispatchList1`](#dispatchlist1) call (one list or a long chain) executes inside the GPU scheduler's preemption / TDR (Timeout Detection and Recovery) window. A multi-second chain may be killed by TDR exactly as an oversized `Dispatch` or `ExecuteIndirect` would be. This is a host/scheduler property, not a Work-Lists-specific limit. Apps needing long-running chains must disable the timeout through their environment's mechanism. This spec does not include one.

---

## Effect of continuations on per-list state

Each continuation starts a fresh list. The [state-leakage and reset rules](#state-leakage-and-reset) apply only at the end of the complete chain. The [uniformity constraints](#uniformity-constraints-across-program-command-signatures) ensure records supply their own overrides. Shaders do not inherit bindings from earlier records or lists. Deferring the reset avoids per-list overhead without changing what shaders observe.

- [Incrementing-constant indices](#incrementing-constant-semantics) start fresh at every list. The list-wide sequence counts every logical execution regardless of program command signature or presence of an incrementing constant: every primary record for fully-inline signatures, every secondary record (but not the primary itself) for hybrid signatures. `NONE` selects that list-wide index. A hybrid signature's `RESET_PER_SECONDARY_LIST` selects the index within the current primary's secondary list without altering the list-wide sequence.
- The selected `SignatureIndex` is re-evaluated per list in the chain, picking the per-list signature and its paired [tagged binding](#d3d12_work_list_binding) from the SetProgram-bound `pSignatureArray` and `pBindings[]` arrays. Different lists may select different `SignatureIndex` values, picking different signatures or different bindings as needed. Raytracing-class slots may select different RTPSO, PCS, and shader-table combinations. The bindings themselves (program tables, raytracing bindings, validation program table) are immutable for the entire chain per Compatibility rules 14 and 18. What varies per list is which one is selected, not the contents of the bound things.
- Command-list-level bindings (descriptor heaps, render targets, viewport/scissor, root parameters not touched by any signature) persist across the chain unchanged. The application supplies them once on the CPU before [`DispatchList`](#dispatchlist) is called. The GPU never alters them between lists.
- Bindings touched by any signature in the chain are reset once at end-of-call per [state leakage and reset](#state-leakage-and-reset). The set of bindings that get reset is the union of bindings touched by every signature actually used in the chain, partitioned by class (graphics-class touches → graphics binding state + IA; compute-class and raytracing-class touches → compute binding state).

Debug-layer validation of continuation chains is handled by the [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks) mechanism (Tier 2).

---

# Execution Order and State Scoping

This section summarizes execution order and binding lifetime. The links point to the normative rules.

- Graphics-class records (`DRAW`, `DRAW_INDEXED`, `DISPATCH_MESH`) execute in array order: primary records in primary-list order, and within each primary record its secondary records in array order. The [`D3D12_DISPATCH_LIST_FLAG_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) flag opts the list out of this ordering, in which case graphics records may launch and retire in any order across primary records and across the secondary records within a primary record.
- For graphics record ordering at a list boundary, only the next list's graphics-ordering flag is consulted. A graphics-class list without [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) lands after work already in flight, and its rasterization and output-merger results follow those of every earlier graphics record, including records not yet launched, so they stay in submission order across the boundary. One that sets the flag may overtake it. Within a continuation chain, shader-data dependencies on earlier-list work require [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) on the producing list. Dependencies on ordinary commands outside the call use appropriately scoped command-list barriers. See [Ordering across a list boundary](#d3d12_dispatch_list_flags) in the flag description, and [rule 13](#compatibility-and-validation).
- A list's `_END_WITH_WAIT_FOR_COMPLETION` orders later continuation work in the same call after its completion boundary. It adds no execution dependency to ordinary commands recorded after the call. Such commands remain subject to normal command-list ordering, resource dependencies, and explicitly recorded barriers.
- Compute records (`DISPATCH`, `FIXED_DISPATCH`) and raytracing records ([`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions)) are never guaranteed to be launched or to execute in primary-list order, with or without the flag above, matching standalone `Dispatch` and `DispatchRays` which have no inter-invocation ordering.
- For graphics-class and compute-class records, the program is selected once per primary record based on its `ProgramTableIndex` and applies to every execution that primary record drives (one execution in the fully-inline case or `NumSecondaryRecords` executions in the hybrid case). Local root arguments are sourced from the same program-table slot, alongside the program identifier. For raytracing-class records (whose primary record headers have no `ProgramTableIndex`), the RTPSO is fixed for the entire list, bound at [`SetProgram`](#setprogram) time via [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding). Per-shader local root arguments come from the shader-table records named in that binding, per the standard raytracing model.
- Within a list, each record's shader invocation receives the per-record arg values supplied by its own record's bytes. The [Uniformity constraints](#uniformity-constraints-across-program-command-signatures) ensure complete coverage so no record "inherits" from another. Records may execute in any order (always for compute-class and raytracing-class, with opt-in via [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) for graphics-class), so "previous record" has no defined meaning at the per-execution view.
- At end of the entire [`DispatchList`](#dispatchlist) call (after every continuation list has retired), bindings touched by any signature in the chain are reset per [State leakage and reset](#state-leakage-and-reset). There is no reset between lists within the chain, because no in-flight binding state is observable to any shader invocation (each gets a fully configured set from its own record's bytes).
- Entries in the global root signature that are not updated by any work list signature retain their command-list-level bindings throughout the entire [`DispatchList`](#dispatchlist) call.
- Every logical execution contributes to a list-wide structural sequence, regardless of program command signature or presence of an incrementing constant. For hybrid signatures, each secondary record contributes one execution and the primary contributes none. For fully-inline signatures, each primary record contributes one execution. An incrementing-constant argument with `NONE` selects that list-wide index. [`_RESET_PER_SECONDARY_LIST`](#_incrementing_constant) on a hybrid signature instead selects the current primary's secondary-list index **without resetting or altering the list-wide sequence**. Program command signatures independently choose their flags and destinations subject to the existing [Uniformity constraints](#uniformity-constraints-across-program-command-signatures). Every new list (including a continuation) starts a fresh sequence. See [Incrementing constant semantics](#incrementing-constant-semantics).

---

# Compatibility and Validation

Who can validate a rule depends on when its inputs are available.

- **Object creation** ([`CreateProgramCommandSignature`](#createprogramcommandsignature), [`CreateWorkListSignature`](#createworklistsignature), [`CreateWorkListSignatureArray`](#createworklistsignaturearray), state-object creation). The core runtime checks the creation-time rules from the supplied descriptors and objects and fails the creation call on a violation. The debug layer reports a matching message. Most rules below are creation-time rules.
- **Command list recording** ([`SetProgram`](#setprogram), [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1)). The core runtime generally does not validate recording methods. The debug layer reports invalid use with a message, without changing command-list behavior.
- **Execution.** Some checks need GPU data that can be written after recording, such as program-table or shader-table records. Others depend on what actually executes, such as which program a record selects or which raytracing shaders run. Violations are undefined behavior. Diagnosis requires the debug layer's GPU-based validation. Invocation-dependent checks must observe execution, not just scan the bound buffers.

Each rule below states which point it applies at. The program tables themselves are opaque buffers of records from the runtime's perspective. Misuse at dispatch time (an out-of-range or never-written slot index, a bad continuation pointer, an invalid signature index) falls under the [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks) mechanism for the structural-error cases, plus the GPU-validation rules tracked in [Open Issues](#open-issues) for cases the validation hooks don't cover.

[Pointer argument validation stages](#pointer-argument-validation-stages) distinguishes description checks at `CreateProgramCommandSignature`, record-use checks at `CreateWorkListSignature`, and compatibility with the validator stage selecting a program from the GPU-resident validation table.

Per-program / per-table:

1. **Program command signature association.** Every program or RTPSO shader invoked by a Work Lists dispatch must have a program command signature associated with it as a state-object subobject (see [State object integration for program-table programs](#state-object-integration-for-program-table-programs) for the graphics-class and compute-class case, [Raytracing pipeline programs](#raytracing-pipeline-programs) for the raytracing-class case). For graphics-class and compute-class: every program whose identifier may appear in work list signature `i`'s program table must have one of `pSignatures[i]->pProgramCommandSignatures[]` associated with it via `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION` in its `ID3D12StateObject`. For raytracing-class: the work list signature contains exactly one program command signature, and every shader the dispatch actually invokes must have that one associated through `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`. Shaders present in a bound shader table but never invoked are unconstrained, and other shaders in the same RTPSO may carry a different program command signature or none. A missing or mismatched association on an invoked shader is invalid and results in undefined behavior. The core runtime cannot validate it. Diagnosing it requires GPU-based validation, a sub-feature of the debug layer. Because the requirement is scoped to invocation rather than to table contents, scanning the bound shader tables is not sufficient: validation must observe the shaders the dispatch actually invokes. This requirement does not restrict ordinary `DispatchRays` or `ExecuteIndirect` ray-dispatch use of the RTPSO.
2. **Global root signature compatibility.** Every such program must use a global root signature that matches its associated program command signature's `pGlobalRootSignature`, which by construction matches the shared global root signature of the containing work list signature (and, in a Tier 2 array, every other work list signature too). For raytracing-class, an invoked shader may alternatively use no global root signature at all. See [rule 19](#compatibility-and-validation). See [Uniformity constraints](#uniformity-constraints-across-program-command-signatures) for how the shared global root signature is sourced.
3. **Program-class compatibility.** Every program (graphics-class / compute-class) or RTPSO shader (raytracing-class) carrying a program command signature association must be compatible with that program command signature's dispatch-trigger argument type: [`_DRAW`](#supported-argument-types) / [`_DRAW_INDEXED`](#supported-argument-types) requires graphics programs, [`_DISPATCH`](#supported-argument-types) requires compute, [`_DISPATCH_MESH`](#supported-argument-types) requires mesh, and [`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) requires raytracing-pipeline shaders (raygen / miss / hit-group / callable, in an RTPSO bound via [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) at [`SetProgram`](#setprogram) time).
4. **Program class uniformity within a table.** All programs reachable through a given program table must be of one executable class, all graphics or all compute. Mixing classes within the same table is not supported. (Raytracing-class signatures do not use a program table at all. See [Raytracing pipeline programs](#raytracing-pipeline-programs).) Different *work list signatures* may use different classes (Tier 2). Within graphics-class, a single table is allowed to mix mesh and non-mesh PSOs (VS+PS, MS+PS, etc.) provided the table's [`SubobjectMask`](#subobject-variation-mask) covers every subobject that varies across the programs (e.g. `_VS | _PS | _MS`).
5. **Subobject variation mask adherence.** Programs reachable through a given program table may differ only in the subobjects identified by that table's `SubobjectMask`. Local root signatures and program command signatures are outside the mask and may differ per program, subject to rules 1, 6, and 36. Violations are invalid. Full CPU-side diagnosis isn't possible (the table is app-authored GPU memory), so the debug layer / GPU validation may catch them, otherwise behavior is undefined.
6. **Program-table-record LRA footprint.** The program table is fixed-stride and array-indexable: slot `N` lives at byte offset `N * ByteStride` (`Table.StrideInBytes` in the bound [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding)), and with a non-zero stride every slot occupies `ByteStride` bytes. A non-zero `ByteStride` must accommodate the worst-case program that could appear in the bound table. For every such program with a local root signature, whether declared inline through [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) / [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) args or associated as a state-object `D3D12_LOCAL_ROOT_SIGNATURE` subobject, the local-root-argument bytes NOT overridden per record, sized with the raytracing local-root-signature rules, must be ≤ `Table.StrideInBytes - sizeof(D3D12_PROGRAM_IDENTIFIER)`. A `0` stride is the broadcast form: every index resolves to the single record at the table's start address, which holds the identifier plus the program's LRA, so this per-slot ceiling does not apply. Bytes overridden per record take no program-table bytes. They come from the args at execution time. Override granularity is per DWORD for root constants (some DWORDs of a slot can come from the program-table record and others from records) and whole-slot for other parameter types, so the program-table tail carries exactly the bytes sourced from it. The runtime can validate this only partially on the CPU, because it does not know which state objects' identifiers the app writes into the table. The full check against the program identifiers actually present requires per-dispatch GPU validation by the debug layer via [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks). Without that validation, a mismatch is undefined behavior.

Across program command signatures (within a work list signature, and across work list signatures in a Tier 2 array):

7. **Shared global root signature.** Every program command signature in the set used together must reference the same global root signature. See [Uniformity constraints](#uniformity-constraints-across-program-command-signatures) for sourcing.
8. **Identical set of updated root parameters within a class.** Graphics-class program command signatures write the same set of `RootParameterIndex` values (for args with `Binding == GLOBAL_ROOT_SIGNATURE`). Compute-class program command signatures (including raytracing-class) write the same set. Cross-class sets may differ (the two classes write to independent binding sets). Args with `Binding == LOCAL_ROOT_SIGNATURE` are program-local and need not match. See [Uniformity constraints](#uniformity-constraints-across-program-command-signatures) for the underlying rule.
9. **Identical set of touched IA slots across graphics-class program command signatures.** Graphics-class program command signatures used together must touch the same set of vertex-buffer slot indices (via [`_VERTEX_BUFFER_VIEW`](#supported-argument-types) args) and agree on the presence/absence of an [`_INDEX_BUFFER_VIEW`](#supported-argument-types) arg. See [Uniformity constraints](#uniformity-constraints-across-program-command-signatures) for the underlying rule.

Dispatch bounds and Tier 2 chains:

10. **Continuation chains use [`_INPUT1`](#d3d12_dispatch_list_input1) throughout.** Every `D3D12_DISPATCH_LIST_INPUT1::NextDispatchList` in a Tier 2 chain must point at another [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) (not a Tier 1 [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input)). The implementation reads chain entries as [`_INPUT1`](#d3d12_dispatch_list_input1).
11. **[`MaxGraphicsPrimaryLists`](#maxgraphicsprimarylists) upper bound.** The number of graphics-class lists actually executed by a [`DispatchList1`](#dispatchlist1) call's chain must not exceed the `MaxGraphicsPrimaryLists` value recorded from [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1). A list counts whether or not it executes any records, since in a produced chain the app cannot know which links will turn out empty and so could not evaluate a bound that excluded them. Exceeding the bound is undefined behavior.
12. **[Primary-record upper bounds](#primary-record-limits).** For [`DispatchList`](#dispatchlist), the single list's `NumPrimaryRecords` must not exceed [`D3D12_DISPATCH_LIST_DESC::MaxPrimaryRecords`](#d3d12_dispatch_list_desc), regardless of executable class. For [`DispatchList1`](#dispatchlist1), each list's `NumPrimaryRecords` must not exceed the original [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1)'s `MaxGraphicsPrimaryRecordsPerList`, `MaxComputePrimaryRecordsPerList` or `MaxRaytracingPrimaryRecordsPerList`, according to the selected signature's class. The bounds apply per list, not to sums across continuations. Exceeding a bound is undefined behavior. Actual counts are GPU-resident, so this is an execution-time requirement, not a check made by reading GPU memory during command-list recording. No normal-path GPU validation is required.
13. **A list whose shaders author the next list must set the wait.** Record ordering does not sequence a continuation. [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) describes *retirement* order within a graphics-class list, and compute-class and raytracing-class records never have a defined order at all. Reading `NextDispatchList` and launching the next list is *launch* order, which the implementation is free to run ahead on. A list that sets [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) and whose shaders write its own `NextDispatchList`, any part of the next [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1), or data the next list consumes, must set [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags), whatever its class. Without the wait, the implementation may read the pointer and launch the next list before the shader that wrote it has retired. With continuation disabled, `NextDispatchList` is ignored, so writing it does not by itself require the wait.

Program table binding stability:

14. **Bound program tables are immutable from `SetProgram` (GPU execution) until every referencing [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1) call has completed.** Neither the GPU nor the CPU may write these buffers during this window: the buffer at `binding.ProgramTable.Table.StartAddress` for each [`D3D12_WORK_LIST_BINDING`](#d3d12_work_list_binding) with `Type == _PROGRAM_TABLE` (the single binding in the direct-bind case, or every such entry in the Tier 2 `pBindings[]` array), and the buffer at [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1)'s `ValidationProgramTable.Table.StartAddress` if present. The window opens when [`SetProgram`](#setprogram) executes on the GPU and closes when every dispatch chain that references the binding, including all its continuations, has fully retired. Chain retirement closes the window, not a subsequent [`SetProgram`](#setprogram): apps may modify the buffer as soon as every referencing chain finishes, even if a `SetProgram` that replaces the binding is still in flight. This lets a debug layer or other consumer transparently swap a bound table for a debug variant, with no producer cooperation, and see stable contents until the chain finishes. Apps that need to change a table must complete those writes, with appropriate barriers, before the next [`SetProgram`](#setprogram) or after every referencing chain completes. The rule therefore forbids a compute pass inside the same chain from populating the next phase's program table. GPU-side table generation between phases requires separate [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1) calls, with `SetProgram` rebinding between them. GPU-driven [continuations](#dispatch-list-continuations) cannot rebind the program table mid-chain because [`SetProgram`](#setprogram) is a command-list-recording operation, not something the GPU executes between continuation lists. (Raytracing-class bindings have an analogous immutability requirement. See rule 18.)

Raytracing-class:

15. **Raytracing-class local root arguments live in shader-table records.** Raytracing-class shaders associate local root signatures through the standard `D3D12_LOCAL_ROOT_SIGNATURE` subobject and `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`. See [Local root signatures](#local-root-signatures). Graphics-class and compute-class store local root arguments after the program identifier in each program-table slot. Raytracing-class stores them in standard raytracing shader-table records referenced by the SetProgram-bound [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding). Raytracing-class signatures do not support per-invocation local root signature arg overrides (see rule 21).
16. **DispatchRays capability requirement.** Any program command signature with a dispatch-trigger argument of [`D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) requires `D3D12_FEATURE_DATA_WORK_LISTS::DispatchRaysSupported == TRUE` on the device. [`CreateProgramCommandSignature`](#createprogramcommandsignature) fails on devices that don't support it.

SetProgram binding-class matching:

17. **[`D3D12_WORK_LIST_BINDING`](#d3d12_work_list_binding) `Type` must match the bound signature's executable class.** For [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc): `Binding.Type == _PROGRAM_TABLE` when `pSignature` is graphics-class or compute-class and `Binding.Type == _RAYTRACING` when `pSignature` is raytracing-class. For [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1): for every `i`, `pBindings[i].Type` must match the executable class of `pSignatureArray->pSignatures[i]` by the same rule. A mismatch is invalid. The debug layer reports it at [`SetProgram`](#setprogram).

18. **Bound raytracing-class state is immutable from `SetProgram` (GPU execution) until every referencing [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1) call has completed.** When a [`D3D12_WORK_LIST_BINDING`](#d3d12_work_list_binding) with `Type == _RAYTRACING` is selected (directly in [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc), or via `SignatureIndex` into [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1)'s `pBindings[]`), the [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding)'s `pRaytracingStateObject` reference and its four shader-table address/range/stride values must not change during this window. The window opens when [`SetProgram`](#setprogram) executes on the GPU and closes when every dispatch chain that references the binding has fully retired (including all continuations within each such chain). Parallels rule 14 for program tables and enables debug-layer consumers to substitute the binding transparently to the producer shader (no producer cooperation needed).

19. **Raytracing-class global root signature match.** When `Binding.Type == _RAYTRACING`, every raytracing shader the dispatch actually invokes must use either no global root signature or the shared `pGlobalRootSignature` of the program command signatures used together in this [`DispatchList`](#dispatchlist) call (the set defined under [Uniformity constraints](#uniformity-constraints-across-program-command-signatures), for both bind paths). This ensures the per-execution arg payloads update the same root parameter space the invoked shaders read. As elsewhere in raytracing (see [Raytracing.md](Raytracing.md)), one state object may hold shaders using different global root signatures, and only the shaders a dispatch invokes are constrained. Unused shaders in a bound shader table impose no requirement. The core runtime cannot validate this at [`SetProgram`](#setprogram), because the shader identifiers live in GPU memory and which shaders a dispatch invokes is knowable only as it executes. Diagnosing it requires GPU-based validation, a sub-feature of the debug layer, that observes the shaders actually invoked rather than scanning the bound tables.

20. **Independent RTPSO bindings across continuation slots.** Each `_RAYTRACING` entry in [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1)'s `pBindings[]` may reference an independent RTPSO and shader-table set. `SignatureIndex` selects the work list signature and paired binding together, so continuation lists may switch RTPSO and program command signature. Each selected RTPSO and shader-table set must satisfy rules 1, 18, and 19 with its paired one-PCS raytracing work list signature. This flexibility does not relax the array-wide shared-global-root-signature rule: every PCS across the signature array still references the same `pGlobalRootSignature`, and all command-list-provided global arguments come from the one compute-root binding state for the complete dispatch chain.

21. **Raytracing-class signatures cannot customize local root signature args per invocation.** No arg in a raytracing-class [program command signature](#createprogramcommandsignature)'s `pArgumentDescs[]` may have `Binding == _LOCAL_ROOT_SIGNATURE`, and no arg may use the [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) or [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) arg types, which are also local-root-signature-only. Rationale: raytracing shaders take local root signature values from shader-table records, and the raytracing dispatch machinery has no per-record override path. Inline local root signature declarations have nowhere to go either, because a raytracing shader's local root signature lives in shader-table-record bytes that the runtime cannot synthesize when it creates the program command signature. Raytracing apps that need per-invocation variation must use different shader-table records for different invocations or use the global root signature. Raytracing apps that need a fixed local root signature use the standard [`D3D12_LOCAL_ROOT_SIGNATURE`](Raytracing.md#d3d12_local_root_signature) state-object subobject and association. Rejected at [`CreateProgramCommandSignature`](#createprogramcommandsignature).

22. **Implicit local root signature path: the args define the local root signature, with no resolved overlap with a state-object association.** When any [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) or [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) arg appears in a [program command signature](#createprogramcommandsignature)'s `pArgumentDescs[]`, the program command signature synthesizes the local root signature from those args. The runtime injects it as a per-export [`D3D12_LOCAL_ROOT_SIGNATURE`](Raytracing.md#d3d12_local_root_signature) association covering every shader associated with the program command signature through [`D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`](Raytracing.md#d3d12_subobject_to_exports_association). It *defines* those shaders' local root signature and is not a default. State-object creation rejects any explicit `D3D12_LOCAL_ROOT_SIGNATURE` association that still resolves to one of those shaders after standard preemption, where a per-export association beats a default. A default `D3D12_LOCAL_ROOT_SIGNATURE` association covering other exports is not rejected. The synthesized per-export association preempts it for the program command signature's shaders. Separately, [`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects mixing `_INLINE_*` arg types with conventional args having `Binding == _LOCAL_ROOT_SIGNATURE` in one program command signature. Each program command signature uses one local root signature authoring path.

23. **Implicit local root signature arg constraints (`_INLINE_*` arg types).** For `_INLINE_ROOT_PARAMETER` and `_INLINE_STATIC_SAMPLER` args with `Binding == _LOCAL_ROOT_SIGNATURE`: (a) Multiple `_INLINE_ROOT_PARAMETER` args may target the same local root signature slot (matching `ShaderRegister + RegisterSpace + ParameterType`) only when `RootParameter.ParameterType == _32BIT_CONSTANTS` and only if their wrapped `D3D12_ROOT_PARAMETER1` content is identical apart from per-arg `DestOffsetIn32BitValues` / `Num32BitValuesToSet`. Non-constant `ParameterType`s require a single inline arg per slot. (b) `_INLINE_STATIC_SAMPLER` args sharing the same `ShaderRegister + RegisterSpace` are rejected (one inline static-sampler arg per register binding). (c) `_INLINE_ROOT_PARAMETER` requires `RootParameter.ShaderVisibility == _ALL` (local root signature slots are always visible to all shader stages per [Raytracing.md's Note on shader visibility](Raytracing.md#note-on-shader-visibility)). (d) `_INLINE_STATIC_SAMPLER` requires `Source == _STATIC`. (e) For `_INLINE_ROOT_PARAMETER` constants slots (`RootParameter.ParameterType == _32BIT_CONSTANTS`), `DestOffsetIn32BitValues` / `Num32BitValuesToSet` select the DWORD sub-range of the slot the arg covers, independent of the arg's `Source`: a `_PROGRAM_TABLE_RECORD` arg's sub-range is sourced from the program-table record's LRA tail (the same bytes for every execution that selects that program-table record), while a per-execution-source (`_PRIMARY_RECORD` / `_SECONDARY_RECORD` / `_SYSTEM`) arg's sub-range is sourced from the driving record or a system value (which can vary per execution). A single constants slot may be composed from any mix of these sources at different sub-ranges (e.g. DWORDs 0-3 from the program-table record for a custom per-program arg, DWORDs 4-7 from a secondary record). The only sourcing constraint is that no DWORD is sourced more than once (see (f)). Each arg requires `Num32BitValuesToSet > 0`, `DestOffsetIn32BitValues <= RootParameter.Constants.Num32BitValues`, and `Num32BitValuesToSet <= RootParameter.Constants.Num32BitValues - DestOffsetIn32BitValues` for the slot it declares, so the range fits without integer wraparound. A whole-slot fill is `DestOffsetIn32BitValues == 0` with `Num32BitValuesToSet ==` the slot size. The program-table footprint is always stated explicitly: the author declares how many DWORDs the program-table record carries. There is no implicit whole-slot default. (f) When multiple `_INLINE_ROOT_PARAMETER` args target the same constants slot, they must be placed adjacent in `pArgumentDescs[]` in ascending order of `DestOffsetIn32BitValues`, with no overlap between their `[DestOffsetIn32BitValues, DestOffsetIn32BitValues + Num32BitValuesToSet)` write ranges (mirrors [rule 24(c)](#compatibility-and-validation) for the conventional path). All checks at [`CreateProgramCommandSignature`](#createprogramcommandsignature).

24. **Program command signature arg list well-formedness.** Within `pArgumentDescs[]`:
    (a) **Sort by `RootParameterIndex` within each `Binding` scope.** Args with `Binding == _GLOBAL_ROOT_SIGNATURE` that have a `RootParameterIndex` field must appear in ascending order of `RootParameterIndex`. The same rule applies to args with `Binding == _LOCAL_ROOT_SIGNATURE` using conventional types (explicit local root signature path). The two `Binding` scopes can be freely interleaved within the arg list (each scope's sort is enforced independently). Argument types without a `RootParameterIndex`, including instrumentation args and the [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) / [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) arg types, are exempt from this sort requirement (inline multi-arg-per-slot layout is governed by [rule 23](#compatibility-and-validation)). Instrumentation args instead follow the [per-source order and payload-block rule](#multiple-operations). Sorting eases driver-side parsing of the arg list (adopted from `ExecuteIndirect`'s convention).
    (b) **Single arg per non-constants slot.** This rule applies only to argument types that carry a `RootParameterIndex`. Instrumentation args do not participate. Each `(Binding, RootParameterIndex)` tuple may be referenced by multiple args only when the targeted root parameter is a root constants slot (`D3D12_ROOT_PARAMETER_TYPE_32BIT_CONSTANTS`). For other root parameter types (CBV / SRV / UAV / descriptor table / validator pointer types), each `(Binding, RootParameterIndex)` is referenced by at most one arg. Note: a `_CONSTANT` arg and an `_INCREMENTING_CONSTANT` arg are both legal multi-arg participants on the same constants slot at non-overlapping `DestOffsetIn32BitValues` ranges (see (c) below). Inline local root signature multi-arg-per-slot is governed by [rule 23](#compatibility-and-validation). For conventional args with `Binding == _LOCAL_ROOT_SIGNATURE`, [`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects a shared `(Binding, RootParameterIndex)` unless every arg sharing it is `_CONSTANT` or `_INCREMENTING_CONSTANT`. Whether that slot is in fact a root constants slot depends on the program's explicit local root signature and is checked under [rule 36](#compatibility-and-validation).
    (c) **Multi-arg-per-constants-slot sub-update ordering.** When multiple args share a `(Binding, RootParameterIndex)` tuple targeting a root constants slot (any mix of `_CONSTANT` and `_INCREMENTING_CONSTANT`), they must appear in ascending order of `DestOffsetIn32BitValues` (placed adjacent in `pArgumentDescs[]`) with no overlap between their write ranges. `_CONSTANT` writes `Num32BitValuesToSet` DWORDs starting at `DestOffsetIn32BitValues`. `_INCREMENTING_CONSTANT` implicitly writes 1 DWORD at `DestOffsetIn32BitValues`. Adopted from `ExecuteIndirect`'s convention for ease of driver parsing.
    (d) **Secondary-sourced graphics triggers.** When a graphics trigger declares `Source == D3D12_INDIRECT_ARGUMENT_SOURCE_SECONDARY_RECORD`, its secondary record must use the [argument order described above](#dispatch-trigger-position).
    Rejected at [`CreateProgramCommandSignature`](#createprogramcommandsignature), except the part of (b) that depends on the program's explicit local root signature. [Rule 36](#compatibility-and-validation) performs that check when a state object resolves the program's associations.

25. **Per-arg integrity.** Each arg in `pArgumentDescs[]`:
    (a) **Sizing**: for `_CONSTANT` args, `Num32BitValuesToSet > 0` AND the range fits the targeted root constant slot without integer wraparound: `DestOffsetIn32BitValues <= Num32BitValues` and `Num32BitValuesToSet <= Num32BitValues - DestOffsetIn32BitValues`. For `_INCREMENTING_CONSTANT` args, `DestOffsetIn32BitValues < Num32BitValues` of the targeted root constant slot (writes one DWORD per invocation). Inline-declared constants slots (`_INLINE_ROOT_PARAMETER` with `ParameterType == _32BIT_CONSTANTS`) have their per-arg DWORD-sub-range sizing covered by [rule 23](#compatibility-and-validation) (the same bound, applied to the slot the inline arg declares, for every `Source`). `Num32BitValuesToSet > 0` is checked at [`CreateProgramCommandSignature`](#createprogramcommandsignature) for every `_CONSTANT` arg. For a conventional arg with `Binding == _LOCAL_ROOT_SIGNATURE`, the slot bounds are checked against the program's explicit local root signature under [rule 36](#compatibility-and-validation).
    (b) **Range**: `RootParameterIndex` must be a valid index into the targeted root signature: `pGlobalRootSignature` for `Binding == _GLOBAL_ROOT_SIGNATURE`, or, for a conventional arg with `Binding == _LOCAL_ROOT_SIGNATURE`, the program's explicit local root signature, checked under [rule 36](#compatibility-and-validation). Implicit-path args declare their local slots and carry no `RootParameterIndex`, and [rule 22](#compatibility-and-validation) forbids mixing the two paths. For `_VERTEX_BUFFER_VIEW` args, the VB slot index must be within valid D3D12 VB slot range.
    (c) **IA arg validity per executable class**: compute-class and raytracing-class program command signatures (dispatch-trigger `_DISPATCH` / `_FIXED_DISPATCH` / `_DISPATCH_RAYS_DIMENSIONS`) must not contain `_VERTEX_BUFFER_VIEW` or `_INDEX_BUFFER_VIEW` args (no IA bindings in these classes). `_INDEX_BUFFER_VIEW` further requires the program command signature's dispatch-trigger to be `_DRAW_INDEXED`, and at most one such arg per program command signature.
    (d) **VB slot uniqueness**: no single VB slot may be touched by more than one `_VERTEX_BUFFER_VIEW` arg in a single program command signature.
    (e) **Stride sizing**: when `NumPrimaryRecords > 0`, `PrimaryRecordStrideInBytes` on [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input) / [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) must be 8-byte aligned AND at least the minimum-required-size for that record class (computed using the per-arg natural alignment packing rules in [Record byte layouts](#record-byte-layouts)). `SecondaryRecordStrideInBytes` (per program command signature, on [`D3D12_PROGRAM_COMMAND_SIGNATURE_DESC`](#d3d12_program_command_signature_desc)) must be nonzero, 8-byte aligned, and at least the minimum packed secondary-record size for a hybrid PCS. A fully-inline PCS must use `0`.
    (f) **Combined record-argument footprint**: the PCS-derived packed primary and secondary sizes must satisfy the [device's mode-specific creation limit](#record-argument-footprint-limit).
    (g) **Root parameter type match**: each arg with a `RootParameterIndex` must target a root parameter of the matching type. `_CONSTANT` and `_INCREMENTING_CONSTANT` require `D3D12_ROOT_PARAMETER_TYPE_32BIT_CONSTANTS`. `_CONSTANT_BUFFER_VIEW`, `_SHADER_RESOURCE_VIEW`, and `_UNORDERED_ACCESS_VIEW` require `_CBV`, `_SRV`, and `_UAV` respectively. `_DESCRIPTOR_TABLE` requires `_DESCRIPTOR_TABLE`. [System-generated pointer args](#system-generated-validator-pointer-arg-types) accept any root-descriptor slot (`_CBV`, `_SRV`, or `_UAV`). A validator that writes back through the pointer needs a `_UAV` slot. See that section for the descriptor-specific address and access requirements at execution.
    (h) **Binding value**: each arg's `Binding` must match its type. Dispatch-trigger args (`_DRAW`, `_DRAW_INDEXED`, `_DISPATCH`, `_DISPATCH_MESH`, `_DISPATCH_RAYS_DIMENSIONS`, `_FIXED_DISPATCH`), IA bindings (`_VERTEX_BUFFER_VIEW`, `_INDEX_BUFFER_VIEW`), and [instrumentation args](#_write_buffer_immediate) have no root-signature target and require `_NOT_APPLICABLE`. `_INLINE_ROOT_PARAMETER` and `_INLINE_STATIC_SAMPLER` require `_LOCAL_ROOT_SIGNATURE`. [System-generated pointer args](#system-generated-validator-pointer-arg-types) require `_GLOBAL_ROOT_SIGNATURE`. The other root-binding args (`_CONSTANT`, `_INCREMENTING_CONSTANT`, `_CONSTANT_BUFFER_VIEW`, `_SHADER_RESOURCE_VIEW`, `_UNORDERED_ACCESS_VIEW`, `_DESCRIPTOR_TABLE`) require `_GLOBAL_ROOT_SIGNATURE` or `_LOCAL_ROOT_SIGNATURE`, with `_LOCAL_ROOT_SIGNATURE` limited by [rule 21](#compatibility-and-validation).
    (i) **Incrementing-constant flags**: `_RESET_PER_SECONDARY_LIST` requires a hybrid program command signature. Under [rule 29](#compatibility-and-validation), that takes at least one non-instrumentation `SOURCE_SECONDARY_RECORD` arg, since instrumentation alone cannot create a secondary list. [`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects it on a fully-inline signature, which has no secondary list.
    Per-PCS violations are rejected at [`CreateProgramCommandSignature`](#createprogramcommandsignature), except the checks in (a), (b), and (g) that need the explicit local root signature of a conventional `Binding == _LOCAL_ROOT_SIGNATURE` arg. [Rule 36](#compatibility-and-validation) performs those checks when a state object resolves that signature. The per-dispatch stride and [contiguous input addressing requirements](#dispatch-input-layout) apply at execution, since the header is GPU-authored. Violations are undefined behavior and require GPU-based validation to diagnose.

26. **`pGlobalRootSignature` presence.** [`D3D12_PROGRAM_COMMAND_SIGNATURE_DESC::pGlobalRootSignature`](#d3d12_program_command_signature_desc) must be non-null when either condition holds:
    - the program command signature has an arg with a `RootParameterIndex` and `Binding == _GLOBAL_ROOT_SIGNATURE`, which references a root-parameter slot in it ([rule 25(b)](#compatibility-and-validation)); or
    - any program or shader associated with the program command signature has a global root signature in scope (an explicit `D3D12_GLOBAL_ROOT_SIGNATURE` subobject or a DXIL-embedded root signature, whether or not the shader references any of its parameters), so the runtime can bind it on the command list for those shaders.

    It may be null only when neither condition holds. The program command signature may override some, all, or none of the global bindings per record through args with `Binding == _GLOBAL_ROOT_SIGNATURE`. When non-null, it must equal the `pGlobalRootSignature` of every other program command signature in the same work list signature ([Uniformity constraints](#uniformity-constraints-across-program-command-signatures)). Rejected at [`CreateProgramCommandSignature`](#createprogramcommandsignature) for presence or absence based on arg content, or at state-object creation when an associated program has a global root signature in scope that the program command signature doesn't supply.
27. **A fully-inline raytracing-class signature takes no secondary list validator.** [`D3D12_PROGRAM_COMMAND_SIGNATURE_DESC::RecordValidationProgramTableIndex`](#d3d12_program_command_signature_desc) must be `0` when a **raytracing-class** program command signature has no `SOURCE_SECONDARY_RECORD` args. The restriction is raytracing-specific because the validator fires only for raytracing-class *hybrid* primary records, so a fully-inline raytracing-class signature would designate a validator that can never be invoked. Graphics-class and compute-class signatures invoke it once per primary record whether or not that record has a secondary list, so a fully-inline signature of those classes may legitimately designate one to validate its primary records. Rejected at [`CreateProgramCommandSignature`](#createprogramcommandsignature).
28. **Producer writes must be published, and the consumer must be sequenced after them.** A producer shader whose writes are consumed by a later list in a [continuation chain](#dispatch-list-continuations) must publish them. It does that either by using globally coherent writes, or by the list setting [`_END_WITH_MEMORY_FLUSH`](#d3d12_dispatch_list_flags). Doing neither is undefined behavior. Publication alone is not sufficient: the consumer must also not read early, which comes only from [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) on the producing list (see [rule 13](#compatibility-and-validation)). `DeviceMemoryBarrier` is not a third mechanism and does not substitute for either: it orders writes within a shader rather than making them visible. Unlike the other rules here this one is undiagnosable: the flush is visible to the debug layer as a flag, but whether a shader used globally coherent writes is a shader-authoring property that no API-entry check and no GPU-timeline validator observes.
29. **Instrumentation arguments: checked at PCS creation.** [`_WRITE_BUFFER_IMMEDIATE`](#_write_buffer_immediate) and [`_TIMESTAMP_QUERY`](#_timestamp_query) require a valid `BEGIN` or `END` trigger and [`Binding == _NOT_APPLICABLE`](#d3d12_indirect_argument_binding). A fully-inline PCS uses primary-sourced instrumentation. A hybrid PCS may use primary-sourced operations for its batch, secondary-sourced operations for each execution, or both. Another, non-instrumentation secondary-sourced argument must make the PCS hybrid. Instrumentation alone cannot create a secondary list.

    The runtime checks [pair uniqueness, relative order, and payload contiguity](#multiple-operations) separately for each source. Instrumentation does not take part in root-parameter binding or uniformity checks, but its bytes count toward that source's [packed footprint and minimum record size](#record-argument-footprint-limit). `CreateProgramCommandSignature` rejects violations.

30. **Record payloads: checked when used.** A record operation skipped by the [empty-record rule](#empty-record-scopes) does not interpret or validate its instrumentation payload values and accesses no output. Fetches of its payload bytes are permitted only as described in that rule. This includes the primary-sourced instrumentation of a hybrid primary with zero secondary records. For an immediate write that executes, `Dest` must be 4-byte aligned, address four bytes in a live buffer, and meet the ordinary [WriteBufferImmediate access requirements](D3D12WriteBufferImmediate.md).

    Unordered timestamp writes to one query index, or an out-of-range index, leave the affected result undefined without invalidating the rest of the dispatch. Ordered writes preserve the last sample.

    Payloads live in GPU memory and may be written after command recording. GPU-based validation can check destination addresses against its GPUVA metadata without reading the destination contents. This does not require [Dynamic Buffer Objects](https://github.com/microsoft/hlsl-specs/pull/579).

31. **Timestamp binding: checked at SetProgram.** For a non-null `pTimestampQueryBinding` on either Work Lists description, the core runtime requires a non-null `pQueryHeap` of timestamp type compatible with the command-list type. The range must fit without overflow: for a heap of `HeapCount` slots, `StartIndex <= HeapCount` and `Count <= HeapCount - StartIndex` are required.

    A null binding skips timestamp payload reads and slot accesses, not immediate writes or other work. It does not clear the signature's list-scope type flags or bypass the structural checks in rule 32.

32. **List arrays: checked from consumed GPU data.** Array accesses follow the [signature flags and read order](#instrumentation-scope). Ignored fields are unconstrained and are not validated. If either list operation type is enabled, a zero count requires `ListScopeInstrumentationOperations == 0`. A nonzero count requires an 8-byte-aligned pointer to the complete array of 24-byte operations. Every `Type` read must be valid.

    For enabled types, `Trigger` and [pair uniqueness](#multiple-operations) must be validated before payload access. List `END` requires `_END_WITH_WAIT_FOR_COMPLETION` in the current header on either dispatch path. Flush alone or an external barrier is insufficient. This check still applies with zero primary records or a null timestamp binding. Disabled types' triggers and payloads remain ignored. A null timestamp binding skips `QueryIndex` access and range validation only. Other executing payloads must meet rule 30.

    Tier 2's header `ReservedPadding` must be zero. Tier 1 has no such field. Unused bytes in operation payloads are ignored. Violations in non-ignored fields are invalid execution-time input and have undefined behavior unless neutralized.

    The array may be GPU-authored after command recording, so CPU API-entry checks cannot diagnose its future contents. The debug layer checks consumed data through [pre-dispatch validation or Tier 2 hooks](#gpu-timeline-validation-hooks) and can [neutralize invalid inputs](#instrumentation-neutralization) before operations execute. It reports an observed unsupported enabled `END` as a validation error. The implementation must not silently ignore it or invent a wait.

33. **Storage lifetime and reuse.** Every input struct, record buffer, and list-operation array that the implementation or shaders read must remain alive from its earliest possible read until the associated list completes. Its contents must remain unchanged over that interval, with the documented exceptions below. Structural record-size, stride, and backing-storage requirements still apply, including backing for trailing bytes actually read through [record pointers](#record-argument-footprint-limit).

    Ignored list fields and payload bytes, and [skipped empty-record payloads](#empty-record-scopes), need neither initialization nor immutability. Permitted fetches of skipped record instrumentation bytes do not change this exemption or add synchronization requirements for those bytes. Unread arrays and skipped operations' output destinations need not be valid. When the current list's wait flag defers reading `NextDispatchList`, its shaders may write that field before retiring under the [publication rules](#next-list-pointer-semantics). Validators may make the repairs allowed by the [validation stages](#validator-invocation-order-and-barriers) and [neutralization patterns](#validator-defensive-neutralization-patterns).

    Executing immediate-write destinations must remain alive until the **complete call** finishes, not just their list. The timestamp heap must remain alive until every dispatch using its binding and every resolve consuming its results has completed. Reuse of a timestamp slot whose value is needed must follow the [resolve-before-reuse rules](#timestamp-query-binding-and-resolution).
34. **Work list signature shape consistency.** [`CreateWorkListSignature`](#createworklistsignature) rejects a mixture of fully-inline and hybrid PCSes under the [secondary-list shape](#secondary-list-shape) rule. Shape is inferred from secondary-source presence in the contained PCSes, not supplied through an additional field. This is a per-work-list-signature check, not an array-wide shape constraint.
35. **Dispatch input flag validity.** Both input headers use [`D3D12_DISPATCH_LIST_FLAGS`](#d3d12_dispatch_list_flags), but `DispatchList` accepts only the common bits (`0xD`), while `DispatchList1` also accepts continuation (`0xF` total). `DispatchList` rejects `_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION` even on a Tier 2 device. Its input has no `NextDispatchList`, and the shared enum does not authorize reading a continuation pointer from that header or its trailing records. Any bit outside the respective valid mask is invalid input with undefined behavior, diagnosed as a validation error by GPU-based validation against the consumed header. These GPU-resident flags cannot be validated by inspecting future values at CPU command recording. [List `END` validation](#list-end-availability) separately requires the current header's wait bit. Neither flush nor an external barrier supplies it.
36. **Explicit local root signature compatibility.** On the [explicit path](#two-authoring-paths), a program command signature does not reference its local root signature. That signature is a separate local root signature subobject, defined through the API or in a DXIL library, that subobject-to-exports associations ([`D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`](Raytracing.md#d3d12_subobject_to_exports_association) or the DXIL equivalent) resolve to shaders, so checks that depend on it cannot run at [`CreateProgramCommandSignature`](#createprogramcommandsignature). Instead, for each generic program or partial program whose program command signature has conventional args with `Binding == _LOCAL_ROOT_SIGNATURE`, the runtime checks those args against the program's **effective local root signature**: the local root signature that the state object's association rules finally resolve for its shaders, whether the association is defined through the API or in a DXIL library ([resource binding](WorkGraphs.md#resource-binding)). Shaders in one program that have a local root signature must already use the same one ([generic program subobjects](WorkGraphs.md#subobjects-that-can-be-listed-in-a-generic-program)). Separate programs that share a program command signature may use different local root signatures. Each program is checked against its own. The checks are:
    (a) **Presence**: the program must have an effective local root signature. Without one, no `RootParameterIndex` can satisfy (b).
    (b) **Range**: each arg's `RootParameterIndex` must be a valid index into that local root signature ([rule 25(b)](#compatibility-and-validation)).
    (c) **Type match**: each arg must target a root parameter of the matching type ([rule 25(g)](#compatibility-and-validation)). With [rule 24(b)](#compatibility-and-validation), args that share a `RootParameterIndex` must therefore target a root constants slot.
    (d) **Sizing**: each `_CONSTANT` and `_INCREMENTING_CONSTANT` arg must fit within the targeted slot's `Num32BitValues` ([rule 25(a)](#compatibility-and-validation)).
    The checks run in the `CreateStateObject` or `AddToStateObject` call that resolves the program's associations, including [partial-program](PartialGraphicsPrograms.md) construction. A partial program's local root signature, like its program command signature, is an input to partial compilation and must be associated with its shaders when the partial program is constructed ([partial graphics programs](#state-object-integration-for-program-table-programs)), so its checks run then. A generic program is defined only in an executable state object. Its shaders may come from a collection created with `D3D12_STATE_OBJECT_FLAG_ALLOW_LOCAL_DEPENDENCIES_ON_EXTERNAL_DEFINITIONS` that leaves their local root signature association to the containing state object. That deferred association is not absent: the checks run when the executable state object that defines the generic program resolves it. The core runtime fails that call on a violation, and the debug layer reports a matching message identifying the program and argument. The implicit path needs no check here: the program command signature synthesizes its local root signature when it is created, and [rule 22](#compatibility-and-validation) rejects explicit associations that would resolve to its shaders. Raytracing-class signatures have no local-binding args ([rule 21](#compatibility-and-validation)).

---

# GPU Timeline Validation Hooks

> Tier 2 only. **GPU Timeline Validation Hooks** let the debug layer validate GPU-resident record contents at dispatch time, including [continuations](#dispatch-list-continuations) reached autonomously by the GPU. They complement API-entry checks on descriptors and objects (such as signature shape and immutability windows). Invocation-dependent checks under [rules 1 and 19](#compatibility-and-validation) instead require GPU-based validation that observes the shaders actually invoked.
>
> The debug layer can validate a directly dispatched list (Tier 1 [`DispatchList`](#dispatchlist) or a Tier 2 chain's head) without hooks. During command-list recording it inserts a compute [`DispatchList`](#dispatchlist) immediately before the application's dispatch. The GPU validates the same inputs before executing the application work. This uses ordinary command-list recording and cannot reach subsequent continuations.
>
> At Tier 1, record execution still supports [`_PROGRAM_TABLE_POINTER`](#_program_table_pointer), [`_PRIMARY_RECORD_POINTER`](#_primary_record_pointer), and [`_SECONDARY_RECORD_POINTER`](#_secondary_record_pointer). GPU-based validation can use these pointers in patched list shaders while using the recorded validation dispatch for pre-launch checks.

A **validator program command signature** is a program command signature associated with a validation program invoked through the structural validation hooks. This describes its use, not a distinct API type, flag, or creation mode. A program command signature does not become a validator program command signature merely because its record-executed shaders contain injected GPU-based validation code.

Most rules in [Compatibility and Validation](#compatibility-and-validation) can be checked at API entry from the descriptors and objects. Those checks cannot see producer-written values or GPU addresses in primary records, secondary records, dispatch headers, or program table slots. Structural validation checks those bytes at dispatch time: the debug layer records validation for the head, and the hooks reach continuations.

The debug layer and tools such as PIX-style profilers, frame-capture tools, and validation suites can attach validation programs. At each validation stage, the implementation supplies the applicable GPU virtual address bindings (header, primary list, current primary record, current secondary list, or program table). The validator can then read those inputs without relying on application-bound descriptors. The command-list binding persists across continuations without producer cooperation.

**Applications must not populate validation hook fields.** Leave the validation indices on program command signatures and work list signatures, and `SignatureSelectionValidationProgramTableIndex` on [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1), to the debug layer and tools. Do not bind a `ValidationProgramTable` through [`SetProgram`](#setprogram). Otherwise the debug layer and tools may be unable to attach their validation compute shaders and function correctly.

---

## Validation hook areas

Each of the four validation areas is independently optional. Signature-selection validation runs before `SignatureIndex` selects a signature. Primary list and secondary list validation complete before record processing. Shader validation runs inside each execution in code the debug layer injects. This order lets the structural validators detect and, if they choose, neutralize invalid indices, headers, and primary or secondary records before processing begins. See [Validator invocation order and barriers](#validator-invocation-order-and-barriers).

Signature-selection, primary list, and secondary list validation use the validation program table. Shader validation is debug-layer behavior with no API surface.

1. **Signature-selection validation**, designated by [`D3D12_SET_WORK_LIST_DESC1::SignatureSelectionValidationProgramTableIndex`](#d3d12_set_work_list_desc1). Invoked once per dispatch list, before the work list signature is selected from the bound array (that is, before the per-signature [primary list validation](#validation-hook-areas), which runs after selection). Binding: [`DISPATCH_LIST_HEADER_POINTER`](#system-generated-validator-pointer-arg-types) only. Although the trailing primary list's address is derivable from the header address, its decoding context and the program-table binding depend on the signature not yet selected. No other pointer arg is exposed at this stage. The GPU validation shader reads `SignatureIndex` from the [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) header and range-checks it against the bound `NumBindings`, which the GPU validation implementation delivers via additional bindings on the validation shader, sourced from tracking structures the debug layer maintains (the same way the other areas receive non-header context). On an out-of-range index it neutralizes the list, clamping `SignatureIndex` to `0` and zeroing `NumPrimaryRecords` (see [Validator defensive neutralization patterns](#validator-defensive-neutralization-patterns)), so the following selection dereferences a valid slot and processes no records. This is the only area not reached through `pSignatures[SignatureIndex]`, which is exactly why it is the only place `SignatureIndex` itself can be validated. Unlike the primary-list and secondary-list validators, which loop over variable-length lists and declare their grid via a `_FIXED_DISPATCH` arg on their own program command signature, this validator inspects only the fixed-size header, so it declares a `(1, 1, 1)` grid.

2. **Primary list validation**, designated by [`D3D12_WORK_LIST_SIGNATURE_DESC::ListValidationProgramTableIndex`](#d3d12_work_list_signature_desc). Invoked once per dispatch list, before any record processing. Bindings: [`DISPATCH_LIST_HEADER_POINTER`](#system-generated-validator-pointer-arg-types), [`PROGRAM_TABLE_POINTER`](#system-generated-validator-pointer-arg-types), [`PRIMARY_LIST_POINTER`](#system-generated-validator-pointer-arg-types), and [`_LIST_SCOPE_INSTRUMENTATION_POINTER`](#_list_scope_instrumentation_pointer). The GPU validation shader can read the [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) header at the header pointer, the trailing primary list bytes at the synthesized primary-list pointer, and bytes at the program-table pointer. For a nonzero count, the primary-list span is `UINT64(NumPrimaryRecords) * PrimaryRecordStrideInBytes`, computable from the header. The validator must establish valid, non-overflowing addressing and accessible storage before reading records. For zero count it ignores the stride and does not read any trailing record bytes. State not present in those bytes (the recorded [primary-record bound](#primary-record-limits) for the selected signature's class, the SetProgram-bound `SlotCount` and `ByteStride`, the argument layout each program command signature defines, descriptor heap bases) is not directly visible. The GPU validation implementation delivers any such context via additional bindings on the validation shader, sourced from tracking structures the debug layer maintains (whether those bindings live in the validation shader's global root signature or local root signature is an implementation detail). Dispatched at the grid declared by a [`_FIXED_DISPATCH`](#_fixed_dispatch) arg on the primary list validator's own program command signature (typically `(N, 1, 1)`). The validation shader picks a convenient `[numthreads(...)]` size and loops internally over `NumPrimaryRecords` primary records as needed. The implementation does not scale the grid by the data.

3. **Secondary list validation**, designated by [`D3D12_PROGRAM_COMMAND_SIGNATURE_DESC::RecordValidationProgramTableIndex`](#d3d12_program_command_signature_desc). Invoked per primary record whose program command signature declares a non-zero index, after the primary list validation shader and a barrier, before that primary record's program executions. A graphics-class or compute-class record selects its program command signature via its `ProgramTableIndex`. Raytracing-class records carry no `ProgramTableIndex`: the selected work list signature's single raytracing-class program command signature, bound with the RTPSO, supplies the index, and no per-record selection picks among program command signatures (see [Uniformity constraints](#uniformity-constraints-across-program-command-signatures)).
   - **Graphics-class and compute-class:** the validator is invoked per primary record, so a fully-inline signature may designate one to validate its primary records. For a fully-inline signature the secondary-list pointer is null and there are no secondary records to step. The validator runs once for that primary record and validates the record itself.
   - **Raytracing-class:** the validator fires once per hybrid primary record, over that record's secondary list. A program command signature whose records are fully-inline (no `SOURCE_SECONDARY_RECORD` args) can never invoke it and must set the index to 0 per [rule 27](#compatibility-and-validation).

   Bindings: [`PRIMARY_RECORD_POINTER`](#system-generated-validator-pointer-arg-types), [`SECONDARY_LIST_POINTER`](#system-generated-validator-pointer-arg-types). The GPU validation shader can read the primary record at the primary-record pointer and bytes at the secondary-list pointer. State not present in those bytes (the program command signature's secondary-record stride needed to step record-to-record, the program command signature's argument layout needed to interpret each record's contents, descriptor heap bases) is not directly visible. The GPU validation implementation delivers any such context via additional bindings on the validation shader, sourced from tracking structures the debug layer maintains (root-signature placement is an implementation detail). Dispatched at the grid declared by a [`_FIXED_DISPATCH`](#_fixed_dispatch) arg on the secondary list validator's own program command signature (typically `(N, 1, 1)`). The validation shader picks a convenient `[numthreads(...)]` size and loops internally over `NumSecondaryRecords` secondary records as needed, or over none in the fully-inline case. The implementation does not scale the grid by the data.

4. **Shader validation** (debug-layer mechanism with no API surface). Unlike the primary list and secondary list validators, this area is not a separate compute dispatch around record processing. The debug layer intercepts state object creation and rewrites or wraps the user's shaders, prepending (or interleaving) validation code that runs inside each execution. The injected code can check what HLSL can express inside the patched shader, using any extra debug-layer-bound resources the rewrite plumbs into the shader's root signatures. The spec intentionally defines only this area's existence and intent: the debug layer accomplishes it purely through shader rewriting and PSO substitution, so there is no API surface. It is listed to complete the four-area model. Concrete checks belong to the debug-layer implementation. To let patched shaders read record data (for example, to validate descriptor handles), the three record pointers available during record execution, [`_PROGRAM_TABLE_POINTER`](#_program_table_pointer), [`_PRIMARY_RECORD_POINTER`](#_primary_record_pointer), and [`_SECONDARY_RECORD_POINTER`](#_secondary_record_pointer), are bound per execution as for unpatched list shaders, and the rewrite plumbs them into the patched shader's root signature. These pointers are available at **Tier 1**, unlike the Tier 2 validator hooks, so this style of GBV works on Tier 1 dispatch lists: the debug layer records its own validation dispatch before `DispatchList` for the pre-launch structural checks (see the [section intro](#gpu-timeline-validation-hooks)) and reads records inside the patched list shaders through these pointers.

After all secondary list validator invocations complete for the dispatch list and a barrier, the implementation re-reads the (possibly modified) header to determine which records to actually process. See [Validator defensive neutralization patterns](#validator-defensive-neutralization-patterns).

---

## Validation program table

The **validation program table** is a GPU-resident [program table](#program-table). Each slot has a 32-byte `D3D12_PROGRAM_IDENTIFIER` followed by any local root arguments, as in [Program table slot layout](#program-table-slot-layout). Slot `0` is reserved. A zero index disables the corresponding validation stage for that signature.

Validation programs are regular generic compute programs declared in `ID3D12StateObject`s. Their identifiers are obtained via `ID3D12StateObjectProperties1::GetProgramIdentifier`, written into the validation program table by the consumer (typically the debug layer). The associated local root signature, if any, gives each validator slot-specific bindings beyond the system-generated pointer args (e.g., a per-validator debug log buffer, per-validator severity thresholds).

The validation program table is bound at command-list level alongside the work list signature. See [Binding the validation program table](#binding-the-validation-program-table). Once bound, it persists for the duration of the [`SetProgram`](#setprogram) binding, including across every continuation in the chain. Producers writing continuation [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) entries are unaware of the validation table. The implementation looks it up from the bound command-list state regardless of which signature the continuation selects.

---

## System-generated validator pointer arg types

Validation programs receive context through system-generated argument types. Each appears in the validator's [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc) list, with `RootParameterIndex` identifying the validator's root-signature slot the implementation should bind to. `Binding` must be `GLOBAL_ROOT_SIGNATURE`: these args carry invocation-level context (a system-synthesized GPU virtual address), not per-record or per-slot data, so `LOCAL_ROOT_SIGNATURE` is not meaningful for them and is rejected at [`CreateProgramCommandSignature`](#createprogramcommandsignature). The validator's own local root signature (see [Validation program table](#validation-program-table)) still carries its slot-specific bindings. Those are separate from these pointer args. Each is a root descriptor (8-byte GPU virtual address). The value is synthesized by the implementation at invocation time.

All system-generated pointers follow the normal [root-descriptor requirements](ResourceBinding.md#using-descriptors-directly-in-the-root-arguments) for the selected descriptor type. Only when bound as a root CBV must each actual non-null synthesized GPU virtual address be aligned to `D3D12_CONSTANT_BUFFER_DATA_PLACEMENT_ALIGNMENT` (256 bytes), as for [indirect root CBVs](IndirectDrawing.md#command-signature-creation). Reads through that CBV must stay within both the backing allocation and the first 64 KiB starting at the bound address. This limits the accessible span from that address, not the size of the entire buffer.

For example, Tier 2's `DISPATCH_LIST_HEADER_POINTER` and `PRIMARY_LIST_POINTER` are exactly 40 bytes apart and cannot both be 256-byte aligned. [`CreateProgramCommandSignature`](#createprogramcommandsignature) therefore rejects a PCS that binds both as root CBVs. Validators handling arbitrary legal Work Lists layouts use root SRVs for reads or root UAVs for writeback, with suitable raw or structured buffer declarations, such as `StructuredBuffer<uint>` or `RWStructuredBuffer<uint>`. See [Resource States and Synchronization](#resource-states-and-synchronization) for the access required by each binding.

For otherwise valid PCS descriptions, address alignment and access requirements apply at execution to the actual synthesized addresses, not just buffer bases or record strides. The implementation neither rounds the addresses nor inserts padding between the header and primary-record array. There is no universal 256-byte alignment requirement on Work Lists inputs and no requirement to inspect GPU-only values on the CPU.

Most of these are validator-only. Three are also valid in [program command signatures](#createprogramcommandsignature) not used as validators: [`_PROGRAM_TABLE_POINTER`](#_program_table_pointer) and [`_PRIMARY_RECORD_POINTER`](#_primary_record_pointer), which also have validator uses, and [`_SECONDARY_RECORD_POINTER`](#_secondary_record_pointer), which is not valid in validator program command signatures. During record execution, the implementation binds them per execution as the list shader runs: the program-table start address, the current primary record, and the current secondary record. Applications and tools can use the record pointers to read backed record bytes beyond the declared arguments under the [footprint and backing rules](#record-argument-footprint-limit). The pointers also let the [shader-validation area](#validation-hook-areas) (GBV) read record data in patched list shaders and make the system-supplied values directly conformance-testable. During record execution they occupy `GLOBAL_ROOT_SIGNATURE` root-parameter slots like any other such arg and are subject to the same uniformity rules (see [Compatibility and Validation](#compatibility-and-validation)). `DISPATCH_LIST_HEADER_POINTER`, `PRIMARY_LIST_POINTER`, `SECONDARY_LIST_POINTER`, and [`_LIST_SCOPE_INSTRUMENTATION_POINTER`](#_list_scope_instrumentation_pointer) remain validator-only. Record-execution use of the three pointers is available at **Tier 1** (validator use and validator dispatches are Tier 2), so Tier 1 GPU-Based Validation can read records inside patched list shaders.

| Argument Type | What the implementation binds | Available to |
|---|---|---|
| [`D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_LIST_HEADER_POINTER`](#_dispatch_list_header_pointer) | GPU virtual address of the current dispatch list's [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) | Primary list validator and signature-selection validator |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_PROGRAM_TABLE_POINTER`](#_program_table_pointer) | GPU virtual address of the program table (the `StartAddress` field of the SetProgram-bound binding for the current signature, graphics/compute only) | Primary list validator and record execution (GBV / conformance testing) |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_PRIMARY_LIST_POINTER`](#_primary_list_pointer) | GPU virtual address of the trailing primary list, synthesized as the current header GPUVA + `sizeof(D3D12_DISPATCH_LIST_INPUT1)` without accessing record storage | Primary list validator |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_PRIMARY_RECORD_POINTER`](#_primary_record_pointer) | GPU virtual address of the primary record driving the current invocation | Secondary list validator and record execution (applications and tools) |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_SECONDARY_LIST_POINTER`](#_secondary_list_pointer) | GPU virtual address of the secondary list (from the current primary record's `SecondaryRecords` field), or null for a fully-inline primary record | Secondary list validation |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_SECONDARY_RECORD_POINTER`](#_secondary_record_pointer) | GPU virtual address of the secondary record driving the current execution (hybrid lists) | Record execution only (applications and tools) |
| [`D3D12_INDIRECT_ARGUMENT_TYPE_LIST_SCOPE_INSTRUMENTATION_POINTER`](#_list_scope_instrumentation_pointer) | Current list's instrumentation operation-array GPU virtual address, or null when disabled or empty | Primary list validator |

Each contributes a same-shape payload member to the [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc) union, one per type (matching the per-type pattern used by `DescriptorTable`, `IncrementingConstant`, etc.):

```c++
struct { UINT RootParameterIndex; } DispatchListHeaderPointer;   // _DISPATCH_LIST_HEADER_POINTER
struct { UINT RootParameterIndex; } ProgramTablePointer;         // _PROGRAM_TABLE_POINTER
struct { UINT RootParameterIndex; } PrimaryListPointer;          // _PRIMARY_LIST_POINTER
struct { UINT RootParameterIndex; } PrimaryRecordPointer;        // _PRIMARY_RECORD_POINTER
struct { UINT RootParameterIndex; } SecondaryListPointer;        // _SECONDARY_LIST_POINTER
struct { UINT RootParameterIndex; } SecondaryRecordPointer;      // _SECONDARY_RECORD_POINTER
struct { UINT RootParameterIndex; } ListScopeInstrumentationPointer; // _LIST_SCOPE_INSTRUMENTATION_POINTER
```

`RootParameterIndex` on each selects the validator's root-descriptor slot the synthesized GPU virtual address is written to.

The table above gives each pointer's permitted uses. The signature-selection validator runs before a signature is chosen and exposes only `DISPATCH_LIST_HEADER_POINTER`, as specified under [Validation hook areas](#validation-hook-areas). Deriving the trailing array address does not expand this stage's pointer-arg availability. The checks below enforce these use restrictions without assigning a role at PCS description creation.

### Pointer argument validation stages

- **Description creation.** [`CreateProgramCommandSignature`](#createprogramcommandsignature) checks supported argument types, `Source == SOURCE_SYSTEM`, `Binding == GLOBAL_ROOT_SIGNATURE`, and the declared root-parameter index and root-descriptor requirements. Executable-class, record-shape, and capability requirements that are knowable from the description and supplied objects remain creation-time checks. The declared argument set must be legal in at least one permitted context in the pointer availability matrix. Creation rejects intrinsically incompatible sets, including the dual-CBV header/primary-list combination above, without assigning a future role. For example, `_DISPATCH_LIST_HEADER_POINTER` permits signature-selection or primary-list validation, while `_PRIMARY_RECORD_POINTER` permits secondary-list validation or record execution: combining them has no legal context and is rejected at creation. Combining a validator-only pointer with `_SECONDARY_RECORD_POINTER` likewise has no legal context. Fixed-compute requirements for structural validators remain creation-time checks where inferable from the description. Creation does not select a future validator stage or reject an otherwise structurally valid pointer declaration merely because its eventual use is not yet known.
- **Record enrollment.** Membership in [`CreateWorkListSignature`](#createworklistsignature)'s `pProgramCommandSignatures[]` establishes record-execution use. The runtime rejects a member PCS containing `_DISPATCH_LIST_HEADER_POINTER`, `_PRIMARY_LIST_POINTER`, `_SECONDARY_LIST_POINTER`, or `_LIST_SCOPE_INSTRUMENTATION_POINTER` at this enrollment point. This is not a blanket rejection of system-supplied arguments or programs with injected GBV code: `_PROGRAM_TABLE_POINTER` and `_PRIMARY_RECORD_POINTER` remain valid for record execution, and `_SECONDARY_RECORD_POINTER` remains valid for hybrid record execution, subject to their existing class, shape, root-binding, and uniformity requirements.
- **Selected validator use.** The applicable validation-index field (`SignatureSelectionValidationProgramTableIndex`, `ListValidationProgramTableIndex`, or `RecordValidationProgramTableIndex`) identifies the stage. The consumed entry in the bound validation program table identifies the program and its associated PCS. That use must satisfy the availability matrix above. When the program/PCS and intended context are CPU-known, compatibility is checked at the corresponding enrollment or binding point under the [object-creation and command-recording validation conventions](#compatibility-and-validation). The validation table contains opaque program identifiers in GPU memory. `SetProgram` CPU recording cannot inspect future table contents or prove compatibility of every selected PCS. Incompatible stage/program use knowable only from the consumed entry is execution-time invalid input, diagnosed by GPU-based validation when observed under the same conventions. This does not require a normal-path GPU validation pass or alter the documented observation and repair sequence.

---

## Binding the validation program table

The validation program table is provided alongside the work list signature binding via the [`SetProgram`](#setprogram) extended desc. Only [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1) (Tier 2 only) carries the `ValidationProgramTable` field. The direct-bind [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) does not. When `ValidationProgramTable` is non-null on `D3D12_SET_WORK_LIST_DESC1`, every validation index field on every signature in the bound array (and on every program command signature referenced), plus the `SignatureSelectionValidationProgramTableIndex` on `D3D12_SET_WORK_LIST_DESC1` itself, is interpreted against this table. The table memory must be accessible as a shader resource (same access rules as the regular program table, as described in [Resource States and Synchronization](#resource-states-and-synchronization)) and must remain valid for the duration of the binding. The binding persists across continuations within the bound [`SetProgram`](#setprogram) scope.

Validator invocations select programs exclusively through slots in the bound validation program table, not through a work list signature's `pProgramCommandSignatures[]`. Record enrollment and selected-validator use follow [Pointer argument validation stages](#pointer-argument-validation-stages). Neither use is a separate PCS creation mode. A validation program uses its own global root signature, while the [record-program uniformity requirements](#uniformity-constraints-across-program-command-signatures) apply to the members of work list signatures. Validator-only pointer declarations cannot be enrolled for record execution. Each validator program command signature declares its dispatch grid with a [`_FIXED_DISPATCH`](#_fixed_dispatch) arg (`Source == _STATIC`), the same fixed-grid compute trigger available to program command signatures executing records. The debug layer sets it when it creates the validator program command signature. There are no dedicated validation-grid fields on the app-facing descs.

When `ValidationProgramTable` is null on `D3D12_SET_WORK_LIST_DESC1`, the implementation ignores all validation index fields on the bound signatures. No validators are invoked in that case. This is the steady-state retail-build behavior. The binding has zero cost when validation is off. When binding via the direct-bind path (`D3D12_SET_WORK_LIST_DESC`, no `ValidationProgramTable` field), no validators are invoked regardless of any index fields the signature carries. The debug layer covers this path via its [CPU-side validation injection](#gpu-timeline-validation-hooks) instead.

---

## Validator invocation order and barriers

The order is a strict pipeline: signature-selection validation runs first (guarding the `SignatureIndex` that selects everything else), then the two structural validators (primary list and secondary list) complete before any record processing begins. Once validation passes, the work list executes. Shader validation is woven into each execution by the debug layer's shader rewriting and so runs automatically as the executions fire. This separation guarantees that bad inputs are caught before they reach the implementation's record-processing path.

For each dispatch list (the head list of a [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1) call and every continuation list in the chain) **when a [`ValidationProgramTable`](#binding-the-validation-program-table) is bound** (Tier 2 array-bind via [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1) with non-null `ValidationProgramTable`), the implementation:

1. **Signature-selection validation.** If the bound [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1)'s `SignatureSelectionValidationProgramTableIndex` is non-zero, dispatches the signature-selection validator with a `DISPATCH_LIST_HEADER_POINTER` binding synthesized from the header, before `SignatureIndex` is read for selection. The dispatch grid is declared by a `_FIXED_DISPATCH` arg on the signature-selection validator's own program command signature, typically `(1, 1, 1)` since the check inspects only the fixed-size header. When the index field is zero, no signature-selection validator runs and an out-of-range `SignatureIndex` is undefined behavior.
2. Waits for signature-selection validation to complete and makes its writes visible before re-reading the header. The validator may have clamped `SignatureIndex` and/or zeroed `NumPrimaryRecords`. From this point `SignatureIndex` is in range `[0, NumBindings)` and is treated as fixed for selection.
3. Reads the dispatch list header to identify the work list signature via `pSignatures[SignatureIndex]`. Any validator invocation requires an array bind. Direct bind never enters this cycle because [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) has no `ValidationProgramTable` field.
4. **Primary list validation.** If the signature's `ListValidationProgramTableIndex` is non-zero, dispatches the primary list validator with [`DISPATCH_LIST_HEADER_POINTER`](#_dispatch_list_header_pointer) bound to the current header GPUVA, [`PROGRAM_TABLE_POINTER`](#_program_table_pointer) from the selected binding, [`PRIMARY_LIST_POINTER`](#_primary_list_pointer) synthesized as header GPUVA + 40, the size of [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1), and [`_LIST_SCOPE_INSTRUMENTATION_POINTER`](#_list_scope_instrumentation_pointer) from the current list's instrumentation fields. Synthesizing these bindings does not read the primary records or instrumentation-operation array. The dispatch grid comes from the `_FIXED_DISPATCH` arg on the primary list validator's own program command signature, as described under [Validation hook areas](#validation-hook-areas). The implementation does not scale the grid by the data.
5. Waits for primary list validation to complete and makes its writes visible. The validator may have written to the header to neutralize the list.
6. Re-reads the header and uses its current [`NumPrimaryRecords`](#d3d12_dispatch_list_input1) and [`PrimaryRecordStrideInBytes`](#d3d12_dispatch_list_input1) to traverse the trailing primary list for secondary validation. Zero count means no primary records are read, regardless of the stride. Subsequent modifications are restricted by [rule 33](#compatibility-and-validation).
7. **Secondary list validation (all primary records in parallel).** For each primary record whose program command signature has a non-zero `RecordValidationProgramTableIndex`, dispatches the secondary list validator with `PRIMARY_RECORD_POINTER` and `SECONDARY_LIST_POINTER` bindings. For raytracing-class records, the program command signature is the single RTPSO-bound one. Only hybrid raytracing primary records have a secondary list to dispatch against. For a fully-inline graphics-class or compute-class record, the secondary-list pointer is null and there are no secondary records. The dispatch grid comes from the `_FIXED_DISPATCH` arg on the secondary list validator's own program command signature, as described under [Validation hook areas](#validation-hook-areas). The implementation does not scale the grid by the data. Per-primary-record secondary list validation invocations are independent and the implementation may run them concurrently.
8. Waits for **all** secondary list validator invocations to complete and makes their writes visible. Validators may have truncated `NumSecondaryRecords` in their primary records or applied other [defensive neutralization patterns](#validator-defensive-neutralization-patterns).
9. Re-reads the header and per-primary-record fields, consuming the current count and record contents rather than values cached before validation. If the count is zero, no trailing primary-record storage is read. From this point on, the primary list and each primary record's `NumSecondaryRecords` / `SecondaryRecords` are treated as immutable for execution purposes.
10. Proceeds with record processing as defined by [Dispatch Model](#dispatch-model). **Shader validation** runs automatically: if the debug layer has wrapped or rewritten the user's shaders to inject validation code, each execution carries that validation code with it. The implementation does not explicitly invoke a separate shader-validation dispatch.

**Instrumentation sees the repaired inputs.** The implementation must defer reading list-operation array contents until scheduled signature-selection and primary list validation have completed and the header has been re-read. Validators themselves may access the array during those stages. Instrumentation, including list `BEGIN`, must not execute until all structural validators for that list have completed and their writes are visible. It must consume the repaired header, array, and record payloads. Permitted record-payload prefetches do not authorize an executing operation to consume values superseded by validation repairs. Validation itself is outside the measured scopes.

Before executing a record's instrumentation, the implementation must determine whether [the record scope is empty](#empty-record-scopes) from the argument values used for execution. The relevant values are `NumSecondaryRecords` for a hybrid batch, or the trigger arguments for a fully-inline primary or secondary execution. Any input corrections made by [GPU-based validation](#instrumentation-neutralization), when enabled, must be included. Subject to the ordinary input-read and structural-validation requirements, record instrumentation payload bytes may be fetched before this decision or when the operation is skipped. Such reads are limited to the valid backing storage already required for that record. If the operation is skipped, the fetched values must be ignored and must not cause payload validation or output access. The [skipped-payload rules](#empty-record-scopes) define the remaining restrictions.

The per-record secondary list validator can be invoked either per primary record (one dispatch per record) or batched per `(program command signature, set of records using it)` pair (one dispatch per pair, with internal thread fan-out across records). The choice is an implementation detail. Either way, all secondary list validation invocations together must complete and their writes be visible before any record processing begins.

For [continuation chains](#dispatch-list-continuations), the entire ten-step cycle above repeats per list. Each list in the chain gets its own full structural validation (primary list and secondary list) using the validators looked up via that list's selected signature, before any of its own records execute. The validation program table binding does not need re-issuing. It persists for the entire chain (and across all chains within the same [`SetProgram`](#setprogram) scope).

**Within each list**, any scheduled signature-selection, primary-list, and secondary-list validation must complete before record processing begins. The barriers above make their writes visible.

**Across continuation boundaries**, if the current list does not set [`D3D12_DISPATCH_LIST_FLAG_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags), the GPU may overlap its record processing with the successor's input reads and structural validation. If the flag is set, the successor's reads and validation follow [Next-list pointer semantics](#next-list-pointer-semantics): the current list and all earlier lists in the same call must retire, and any requested flush must complete. The wait does not order ordinary commands before or after the call.

---

## Validator defensive neutralization patterns

A validator can use read-only bindings to inspect inputs or UAV root descriptors to write repairs. On an unrecoverable error, it can zero a count that the implementation re-reads or a work-count field in the dispatch trigger to suppress shader work. Choose a scope that leaves valid input for the remaining work. These repairs do not necessarily suppress [instrumentation](#instrumentation-neutralization).

- **Signature selection.** The signature-selection validator, with a UAV-bound `DISPATCH_LIST_HEADER_POINTER`, clamps an out-of-range `SignatureIndex` into range (e.g. to `0`) and writes `NumPrimaryRecords = 0`, so selection lands on a valid slot and the list executes no records. The implementation re-reads the header after signature-selection validation, before selecting the signature.
- **Whole list.** A primary list validator with a UAV-bound `DISPATCH_LIST_HEADER_POINTER` writes `NumPrimaryRecords = 0` (or a smaller value, to truncate processing at the first invalid record). An invalid stride or inaccessible trailing-record range can therefore be neutralized without accessing any primary-record storage. There is no primary-list address field to repair or redirect. The primary list stays immediately after the same header. The implementation re-reads the header before record processing.
- **One primary record's secondary list** (hybrid records only). A secondary list validator with a UAV-bound `PRIMARY_RECORD_POINTER` writes `NumSecondaryRecords = 0` on its dispatched-against primary record (or a smaller value, to truncate processing at the first invalid secondary record). A fully-inline primary record has no such field, and offset 4 there is inline arg payload, so a validator must not write it and should neutralize through the per-execution pattern below instead. The implementation re-reads the affected primary record's fields before processing it.
- **Dispatch-trigger work count.** Any validator with UAV access to the record carrying a dispatch-trigger argument (the primary record via `PRIMARY_LIST_POINTER` or `PRIMARY_RECORD_POINTER`, or a secondary record via `SECONDARY_LIST_POINTER`) can zero a work-count field: `VertexCountPerInstance = 0` / `InstanceCount = 0` for `_DRAW`, `IndexCountPerInstance = 0` / `InstanceCount = 0` for `_DRAW_INDEXED`, `ThreadGroupCountX/Y/Z = 0` for `_DISPATCH` / `_DISPATCH_MESH`, `Width = 0` / `Height = 0` / `Depth = 0` for `_DISPATCH_RAYS_DIMENSIONS`. The implementation still invokes the trigger, but executions that use the repaired value produce no shader work. This can suppress just one execution if it alone uses the trigger. If the trigger is shared from a hybrid primary, all its secondary executions use the repaired value, but the primary batch remains nonempty if `NumSecondaryRecords` is positive.

The implementation guarantees that the re-reads in steps 2, 6, and 9 of [Validator invocation order and barriers](#validator-invocation-order-and-barriers) see the documented repairs to the header, primary and secondary record payloads, and [list-operation arrays](#instrumentation-neutralization). Writing other header fields (e.g., `NextDispatchList`) has implementation-defined effect. Validators should restrict modifications to these documented patterns.

These patterns let validation **prevent** bad execution rather than only detect it after the fact. That matters most for continuation chains, where a corrupted intermediate list could otherwise crash the GPU and lose the entire chain's debug context.

### Instrumentation neutralization

GPU-based validation (GBV) can repair instrumentation inputs before operations use them. Removing shader work does not always remove its observations:

| Repair | Instrumentation that remains |
|---|---|
| Zeroing `NumPrimaryRecords` | No record operations, but enabled list operations still run. |
| Zeroing a hybrid primary's `NumSecondaryRecords` | No secondary executions or observations. The primary batch is empty: its operations are skipped by default, or retained with the [empty-record opt-in](#empty-record-scopes). |
| Zeroing a fully-inline or secondary execution's trigger arguments | That scope's operations are skipped by default, or retained with the empty-record opt-in. |
| Zeroing a trigger shared from a hybrid primary | Its secondary executions request no shader work, but the batch stays nonempty if its secondary count is positive. Its primary batch operations still run. |

Operations that remain can be neutralized by repairing their inputs:

- **Immediate-write redirection.** A validator with UAV access to the record payload or list array may replace `Dest` with a 4-byte-aligned address in a GBV-owned buffer. The buffer must provide four writable bytes and the required [copy-destination access](#instrumentation-resources). It must remain alive through dispatch completion and writable for every redirected write.
- **Timestamp redirection.** A validator may replace `QueryIndex` with an index in the [bound range](#d3d12_work_list_timestamp_query_binding). Zero is valid only if `Count > 0`. For an empty range, GBV must record `SetProgram` with either a null binding or a valid nonempty GBV-owned range. A validation shader cannot change the binding. Redirected samples follow the ordinary overwrite and collision rules and need not retain useful measurement values.
- **List-array replacement or disabling.** A signature-selection or primary list validator can write both the operation count and pointer to zero through `DISPATCH_LIST_HEADER_POINTER`. This needs no access to the invalid array. A primary list validator can instead repair entries through [`_LIST_SCOPE_INSTRUMENTATION_POINTER`](#_list_scope_instrumentation_pointer), or replace the count and pointer with a valid GBV-owned array. Enabled entries must satisfy [rule 32](#compatibility-and-validation). Ignored fields stay ignored.

**An unsupported enabled list `END` must be reported before repair.** Validation may disable the array or replace it with a valid one that omits unsupported entries. Supported entries may be retained. A repair must not change `END` to `BEGIN` or add the wait flag. A null timestamp binding or zero primary count does not repair this structural error. Other record operations and processing retain their normal behavior.

Repairs must be visible through the [validation barriers and re-reads](#validator-invocation-order-and-barriers) before instrumentation executes. Directly issued lists need the same visibility from the debug layer's pre-dispatch validation. Validation injected into the work's own shaders runs too late to repair `BEGIN`.

---

## Validation hooks in continuation chains

Each list in a [continuation](#dispatch-list-continuations) chain triggers its own set of validators based on the signature it selects via `SignatureIndex`. This requires a bound `ValidationProgramTable` (see [Binding the validation program table](#binding-the-validation-program-table)). The direct-bind path runs no validators. The bound validation program table persists for all continuations within the same [`SetProgram`](#setprogram) scope. The implementation looks up validators in it for each continuation list independently.

A continuation chain that crosses [executable classes](#uniformity-constraints-across-program-command-signatures) (e.g., a compute list followed by a graphics list selected via `SignatureIndex`) gets per-class validation automatically: the compute list's signature selects compute-class validators, the graphics list's signature selects graphics-class validators. No producer involvement is required at any continuation boundary.

A GPU validation shader has no implicit knowledge of where in a chain its list sits (head, first continuation, etc.). If the validation implementation needs that context, it derives it from external state the implementation maintains (e.g., a per-chain UAV counter the debug layer increments). How that state is plumbed into the validation shader (global vs local root sig, root constant vs root descriptor) is an implementation detail.

---

## Validation hooks limitations

The validators can reach the buffers the implementation knows how to synthesize as root descriptors: the dispatch list header, the primary list buffer, the current primary record, the current secondary list buffer, the program table, and the [list-scope instrumentation array](#_list_scope_instrumentation_pointer). They cannot follow GPU virtual addresses stored *inside* records (e.g., a Root SRV virtual address contained in a secondary record), because HLSL does not support dereferencing arbitrary GPU virtual addresses bound as values rather than as descriptors.

GPU-based validation can check a record-stored address against its GPUVA and resource-state metadata without dereferencing that address. Reading the resource contents through that address is a separate operation that requires [Dynamic Buffer Objects](https://github.com/microsoft/hlsl-specs/pull/579) or an appropriate resource descriptor.

---

# Interaction with other command-list features

These requirements govern [`DispatchList`](#dispatchlist) use with other command-list features, including predication, bundles, queue types, queries, object lifetime, and debugging. Comparisons with `ExecuteIndirect` are explanatory.

---

## Predication

When command-list predication is active and the predicate evaluates to "skip," the entire [`DispatchList`](#dispatchlist) or [`DispatchList1`](#dispatchlist1) call is dropped, including every list in any [continuation](#dispatch-list-continuations) chain and every instrumentation operation. The predicate is sampled once at the start of the call. The chain is not re-predicated per list.

---

## Bundles

[`DispatchList`](#dispatchlist) is **not** allowed inside a bundle command list. The GPU-resident indirection (signatures, program tables, continuation pointers) is not bundle-friendly, and there is no compelling use case for it in the recorded-state model that bundles support. Recording [`DispatchList`](#dispatchlist) into a bundle is invalid.

---

## Command queue type

[`DispatchList`](#dispatchlist) and [`DispatchList1`](#dispatchlist1) are valid on direct command lists for any class of signature. On compute command lists they are valid when every signature actually used by the call is compute-class or raytracing-class, the single bound signature in the Tier 1 case, or every signature reached via `SignatureIndex` across the continuation chain in the Tier 2 case. A compute-class or raytracing-class signature is one whose dispatch-trigger argument is `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH`, [`D3D12_INDIRECT_ARGUMENT_TYPE_FIXED_DISPATCH`](#_fixed_dispatch), or [`D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions). This mirrors standalone `Dispatch` and `DispatchRays`, both of which are legal on compute queues. Both methods are invalid on copy or video command lists. Tier 2 multi-signature chains that mix graphics with anything else therefore require a direct command list.

---

## Render passes

Work Lists does not require a [render pass](RenderPasses.md). Between `ID3D12GraphicsCommandList4::BeginRenderPass` and `EndRenderPass`:

- **Graphics-class lists** are permitted, as outside the pass.
- **Compute-class and raytracing-class lists** are prohibited, as are other `Dispatch*` calls inside a render pass.

For Tier 2 mixed-class chains the call is rejected inside a render pass if *any* signature reachable via `SignatureIndex` across the chain is compute-class or raytracing-class, even when the first list is graphics-class.

---

## Queries and counters

Occlusion and pipeline-statistics queries around a [`DispatchList`](#dispatchlist) call account for the complete call, including continuations, as for other GPU work. Instrumentation does not add per-record versions of those queries.

[Work Lists timestamps](#progress-and-timing-instrumentation) instead measure selected executions, batches, or lists. Ordinary command-list timestamps around the call and these internal samples are not guaranteed to share a timeline. Valid durations measured separately in each domain can be compared. Individual timestamp values from different domains are not directly comparable. See [Timestamp domains](#timestamp-domains).

---

## Object lifetime

[`CreateWorkListSignatureArray`](#createworklistsignaturearray) takes references on each `ID3D12WorkListSignature*` in its `pSignatures[]`. The shared global root signature is reachable transitively through the signatures (each signature holds a reference to its root signature from [`CreateWorkListSignature`](#createworklistsignature)), so the signature array does not take an additional reference on it directly. In the single-signature direct-bind case (Tier 1 and Tier 2 with `D3D12_PROGRAM_TYPE_WORK_LIST`), no aggregating object exists. The command-list bind does not take a reference on the signature.

A bound work list signature or signature array does not hold references to the state objects that supplied program identifiers. The runtime treats identifiers in the table as opaque values. As with other [`SetProgram`](#setprogram) consumers, the application must keep those state objects alive while outstanding [`DispatchList`](#dispatchlist) work can use their identifiers.

The CPU-side [`D3D12_DISPATCH_LIST_DESC`](#d3d12_dispatch_list_desc) / [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1) storage need only remain valid for the API call. Its values are copied during command recording. This does not shorten the lifetimes of the GPU input, record or resource storage used by the recorded dispatch.

---

## PIX and debug

[`DispatchList`](#dispatchlist) is markable like any other command-list operation (`BeginEvent` / `EndEvent`). Tools may surface signatures, continuation chains, and per-list flags as part of the trace. The exact UX is tool-specific and out of scope for this spec.

---

## Instrumentation resources

Instrumentation has separate **inputs** and **outputs**. The record bytes holding destination addresses and query indices, and list-operation arrays, are inputs. The immediate-write destinations and timestamp heap slots are outputs that the implementation writes.

Before an immediate write can execute, its destination buffer must have [`D3D12_BARRIER_ACCESS_COPY_DEST`](D3D12EnhancedBarriers.md#d3d12_barrier_access_copy_dest) access, or legacy `D3D12_RESOURCE_STATE_COPY_DEST`, just as for ordinary [WriteBufferImmediate](D3D12WriteBufferImmediate.md). That memory must remain alive until the complete dispatch chain retires. The application is responsible for any required transition. Work Lists performs no implicit transition.

The timestamp heap must remain alive through all dispatches using it and all resolves consuming its results. [Timestamp query binding and resolution](#timestamp-query-binding-and-resolution) explains initialization and slot reuse. Marker visibility does not establish query completion.

A skipped empty-record operation, including one on a zero-child primary batch, does not consume instrumentation payload values and accesses no output. Permitted [record-payload fetches](#empty-record-scopes) do not impose an instrumentation-specific lifetime or transition on its unused destination. This does not remove requirements for record headers, backing storage, or other accesses. [Rule 33](#compatibility-and-validation) defines the lifetimes and immutability of inputs, including the exemption for skipped payload bytes.

---

# Resource States and Synchronization

Before [`DispatchList`](#dispatchlist) or [`DispatchList1`](#dispatchlist1), the application must provide the access below for dispatch inputs and immediate-write destinations, plus any access its shaders require. These requirements apply until all referencing dispatches, including continuations, retire. The runtime does not implicitly transition resources for the application.

The table lists the minimum [enhanced barrier](D3D12EnhancedBarriers.md) access or equivalent legacy state for the dispatch itself. **Shader-resource access** means `D3D12_BARRIER_ACCESS_COMMON` or access including `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`, or legacy `D3D12_RESOURCE_STATE_COMMON` or a state including `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`.

| Resource | Required State |
|---|---|
| [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input) / [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) header (including continuation targets) | Shader-resource access |
| Primary list (primary records, plus any secondary lists they reference) | Shader-resource access |
| Record buffers, including any backed trailing bytes read via record pointers | Shader-resource access |
| Program table buffer(s) bound at [`SetProgram`](#setprogram) (via [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING::Table.StartAddress`](#d3d12_work_list_program_table_binding), one per non-raytracing signature in the array case). Contents must be immutable from when [`SetProgram`](#setprogram) executes on the GPU until every referencing [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1) chain completes (per Compatibility rule 14). | Shader-resource access |
| Raytracing-class shader-table buffers (`RayGenerationShaderRecord`, `MissShaderTable`, `HitGroupTable`, `CallableShaderTable`) bound at [`SetProgram`](#setprogram) via [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) for raytracing-class signatures. Contents must be immutable from when [`SetProgram`](#setprogram) executes on the GPU until every referencing [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1) chain completes (per Compatibility rule 18). | Accessible as a shader resource per the standard raytracing shader-table rules (see [Raytracing.md](Raytracing.md)). |
| Dispatch input `ListScopeInstrumentationOperations` arrays read under the [signature opt-in flags](#instrumentation-scope) | Shader-resource access |
| Destination buffers of immediate writes that execute | `D3D12_BARRIER_ACCESS_COPY_DEST`, or legacy `D3D12_RESOURCE_STATE_COPY_DEST` |

**Application shader reads.** If an application shader reads a program table or record through a [system-generated pointer](#system-generated-validator-pointer-arg-types) bound as a root CBV, the application must also provide `D3D12_BARRIER_ACCESS_CONSTANT_BUFFER` or legacy `D3D12_RESOURCE_STATE_VERTEX_AND_CONSTANT_BUFFER`. For explicit read masks, combine that bit with the shader-resource bit above. A pixel shader reading through a root SRV also needs `D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE` under legacy barriers. `COMMON` suffices where the normal access or state promotion rules cover all required reads.

**Validator access.** The implementation must handle any transitions or equivalent synchronization needed for validation, including constant-buffer access for CBV reads. Before a validator writes, the implementation must order conflicting accesses and establish unordered access to UAV-capable storage. A UAV barrier alone does not transition a buffer out of a read-only state. At each [validation boundary](#validator-invocation-order-and-barriers), the implementation must make repairs visible and establish the access needed by subsequent validators, dispatch reads, and shaders. It must preserve the application-visible resource state. Enabling validation does not require the application to create UAV-capable inputs or issue barriers between stages.

Each dispatch input header and its trailing primary-record array must remain alive and GPU-addressable until all dispatches referencing them retire. If a shader uses a [primary](#_primary_record_pointer) or [secondary record pointer](#_secondary_record_pointer) to read app-owned trailing bytes, those bytes need actual backing storage. The declared root descriptor, readable resource state, and [input lifetime](#compatibility-and-validation) requirements still apply.

The [packed footprint limit](#record-argument-footprint-limit) changes none of those requirements and permits no gaps between declared payloads. An empty list needs no trailing primary-record storage, but enabled list operations still need their own valid inputs and outputs. Contiguous storage changes neither producer publication nor validator writeback timing.

Complete program table writes with the required synchronization before [`SetProgram`](#setprogram) executes on the GPU. Keep the table unchanged until all referencing chains retire. The buffer must be in a readable state when [`DispatchList`](#dispatchlist) reads it. Any required barrier depends on how the table was populated (UAV writes, copies, or initial CPU upload). See [Populating the program table](#populating-the-program-table).

For other shader-produced dispatch inputs, the application must insert appropriate barriers between the producer and `DispatchList` or `DispatchList1`. This applies to headers, primary and secondary lists, other record buffers, and operation arrays that will be read. Any shader, not just a compute shader, can use UAV writes to populate program tables and these other inputs.

**Continuation inputs must stay in usable states throughout the chain.** There is no CPU opportunity to issue transitions between lists. Before the original `DispatchList1`, the application must provide the dispatch and shader access described above for every next-list input. This includes each header and trailing primary array, referenced records, the bound program-table or raytracing shader-table buffers, and any operation array that will be read.

Bound program tables (including the validation table) and raytracing shader tables must remain immutable as specified above. An earlier list cannot produce them within the chain. For inputs an earlier list's shaders can produce, the buffers must also allow UAV writes, typically through `_COMMON`. The producing list needs the explicit wait, plus a way to publish the writes: either globally coherent shader writes or `_END_WITH_MEMORY_FLUSH`. Using neither publication mechanism is undefined behavior under [rule 28](#compatibility-and-validation). The [continuation rules](#next-list-pointer-semantics) define when the implementation can read the published inputs.

---

# Example

A compute shader culls and groups visible instances by material. One [`DispatchList`](#dispatchlist) then draws the instances with their per-material pipelines. The example binds a work list signature and program table, emits primary and secondary lists, and declares per-material state with [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) and [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler). It also shows how to inspect the resulting root signature with [`GetSynthesizedLocalRootSignature`](#id3d12programcommandsignature).

---

## GPU culling and work list emission

The GPU performs frustum culling, writes a secondary list per program, and builds the primary list and [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input) header. The example uses one Tier 1 signature with no continuations and works on Tier 1 and above. It declares an [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) for the tint stored per program in the program table's local root argument tail, and an [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) for the material pixel shader's linear/wrap sampler.

Each secondary record supplies a root SRV followed by [`_DRAW`](#supported-argument-types), per the [secondary-record argument order](#dispatch-trigger-position). Both use `SOURCE_SECONDARY_RECORD`, so the primary list consists of hybrid [`D3D12_WORK_LIST_PRIMARY_RECORD`](#primary-record-headers) headers with no inline argument tail. The tint constant uses `Source == _PROGRAM_TABLE_RECORD` and contributes 16 bytes to the slot's local root argument tail. The sampler uses `Source == _STATIC` and is baked into the synthesized local root signature, with no per-program or per-execution bytes. Neither inline declaration takes secondary record space, so secondary record order does not restrict its position in the signature.

**HLSL, culling shader:**

```hlsl
struct SecondaryRecord
{
    // Matches the signature's SOURCE_SECONDARY_RECORD args:
    //   Root SRV   (8 bytes)
    //   _DRAW args (16 bytes)
    uint64_t MaterialBufferSRV;
    uint VertexCountPerInstance;
    uint InstanceCount;
    uint StartVertexLocation;
    uint StartInstanceLocation;
};

struct ObjectData
{
    float3 BoundsCenter;
    float BoundsRadius;
    uint VertexCount;
    uint StartVertex;
    uint ProgramTableIndex;  // Which PSO to use
    uint64_t MaterialSRV;
};

// Application-defined capacity per program in g_SecondaryBuffer.
#define MAX_RECORDS_PER_PIPELINE 256

cbuffer Constants : register(b0)
{
    float4x4 g_ViewProjection;
    uint g_ObjectCount;
};

StructuredBuffer<ObjectData> g_Objects : register(t0);

// One contiguous region per ProgramTableIndex. Clear each count to zero and
// make the clears visible before CullAndEmit runs. Each object that emits a
// record must select a populated slot (0-2 below). This example assumes at
// most MAX_RECORDS_PER_PIPELINE visible objects per program.
RWStructuredBuffer<SecondaryRecord> g_SecondaryBuffer : register(u0);
RWByteAddressBuffer g_SecondaryCounts : register(u1);

[numthreads(64, 1, 1)]
void CullAndEmit(uint3 dtid : SV_DispatchThreadID)
{
    if (dtid.x >= g_ObjectCount) return;

    ObjectData obj = g_Objects[dtid.x];

    // Frustum cull
    float4 clipPos = mul(float4(obj.BoundsCenter, 1.0), g_ViewProjection);
    bool visible = (abs(clipPos.x) - obj.BoundsRadius <= clipPos.w) &&
                   (abs(clipPos.y) - obj.BoundsRadius <= clipPos.w) &&
                   (clipPos.z + obj.BoundsRadius >= 0) &&
                   (clipPos.z - obj.BoundsRadius <= clipPos.w);
    if (!visible) return;

    // Atomically allocate a slot for this program's secondary list.
    uint slotInList;
    g_SecondaryCounts.InterlockedAdd(obj.ProgramTableIndex * 4, 1, slotInList);

    // Write the secondary record into the per-program region.
    uint globalSlot = obj.ProgramTableIndex * MAX_RECORDS_PER_PIPELINE + slotInList;

    SecondaryRecord rec;
    rec.MaterialBufferSRV       = obj.MaterialSRV;
    rec.VertexCountPerInstance  = obj.VertexCount;
    rec.InstanceCount           = 1;
    rec.StartVertexLocation     = obj.StartVertex;
    rec.StartInstanceLocation   = 0;

    g_SecondaryBuffer[globalSlot] = rec;
}

// Not shown: after CullAndEmit's writes are visible, GPU work reads the
// counts and writes the header and primary list:
//
//   1. D3D12_DISPATCH_LIST_INPUT at byte 0 of pDispatchInputBuffer:
//        {
//          NumPrimaryRecords          = count of active primary records,
//          PrimaryRecordStrideInBytes = sizeof(D3D12_WORK_LIST_PRIMARY_RECORD),   // 16
//          Flags                      = D3D12_DISPATCH_LIST_FLAG_NONE,
//          NumListScopeInstrumentationOperations = 0,
//          ListScopeInstrumentationOperations    = 0,
//        }
//      (program table GPU VA, stride, and slot count are not in the input because
//       they are bound at SetProgram time below.)
//
//   2. One D3D12_WORK_LIST_PRIMARY_RECORD per active program in the same
//      buffer, at byte 24 + uint64_t(primaryIndex) * 16:
//        ProgramTableIndex   = i
//        NumSecondaryRecords = g_SecondaryCounts.Load(4 * i)
//        SecondaryRecords    = GPU VA of i's region inside g_SecondaryBuffer
//      No inline argument tail: no argument uses SOURCE_PRIMARY_RECORD.
//      With zero active programs, write only the header.
//
// Neither write requires CPU readback.
```

**CPU-side setup:**

```c++
// 1. Create the PCS. The root SRV and draw arguments come from the secondary
// record. The two inline arguments synthesize the local root signature for
// the associated shaders, without a separate ID3D12RootSignature*.

D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC args[4] = {};

// args[0]: Root SRV (GRS) - material buffer pointer, per-execution
args[0].Type    = D3D12_INDIRECT_ARGUMENT_TYPE_SHADER_RESOURCE_VIEW;
args[0].Source  = D3D12_INDIRECT_ARGUMENT_SOURCE_SECONDARY_RECORD;
args[0].Binding = D3D12_INDIRECT_ARGUMENT_BINDING_GLOBAL_ROOT_SIGNATURE;
args[0].ShaderResourceView.RootParameterIndex = 1;

// args[1]: 16-byte tint (float4) in local slot 0 (b0, space 1).
// The program-table slot stores one copy.
args[1].Type    = D3D12_INDIRECT_ARGUMENT_TYPE_INLINE_ROOT_PARAMETER;
args[1].Source  = D3D12_INDIRECT_ARGUMENT_SOURCE_PROGRAM_TABLE_RECORD;
args[1].Binding = D3D12_INDIRECT_ARGUMENT_BINDING_LOCAL_ROOT_SIGNATURE;
args[1].InlineRootParameter.RootParameter.ParameterType        = D3D12_ROOT_PARAMETER_TYPE_32BIT_CONSTANTS;
args[1].InlineRootParameter.RootParameter.Constants.ShaderRegister = 0;
args[1].InlineRootParameter.RootParameter.Constants.RegisterSpace  = 1;
args[1].InlineRootParameter.RootParameter.Constants.Num32BitValues = 4;     // float4 tint
args[1].InlineRootParameter.RootParameter.ShaderVisibility     = D3D12_SHADER_VISIBILITY_ALL;
// Inline local root arguments require _ALL. The table supplies all 4 DWORDs
// (offset 0, count 4). A mixed slot could take DWORDs 0-1 from the table and
// 2-3 from the secondary record. The ranges must not overlap.
args[1].InlineRootParameter.DestOffsetIn32BitValues = 0;
args[1].InlineRootParameter.Num32BitValuesToSet     = 4;   // whole slot, explicit footprint

// args[2]: linear/wrap sampler (s0, space 1), fixed at PCS creation.
// _STATIC uses no per-program or per-execution bytes.
args[2].Type    = D3D12_INDIRECT_ARGUMENT_TYPE_INLINE_STATIC_SAMPLER;
args[2].Source  = D3D12_INDIRECT_ARGUMENT_SOURCE_STATIC;
args[2].Binding = D3D12_INDIRECT_ARGUMENT_BINDING_LOCAL_ROOT_SIGNATURE;
args[2].InlineStaticSampler.Filter           = D3D12_FILTER_MIN_MAG_MIP_LINEAR;
args[2].InlineStaticSampler.AddressU         = D3D12_TEXTURE_ADDRESS_MODE_WRAP;
args[2].InlineStaticSampler.AddressV         = D3D12_TEXTURE_ADDRESS_MODE_WRAP;
args[2].InlineStaticSampler.AddressW         = D3D12_TEXTURE_ADDRESS_MODE_WRAP;
args[2].InlineStaticSampler.ShaderRegister   = 0;
args[2].InlineStaticSampler.RegisterSpace    = 1;
args[2].InlineStaticSampler.MaxLOD           = D3D12_FLOAT32_MAX;  // zero-init would leave 0.0, restricting the sampler to mip 0 only
args[2].InlineStaticSampler.ShaderVisibility = D3D12_SHADER_VISIBILITY_ALL;  // inline LRS args are always _ALL

// args[3]: _DRAW dispatch trigger, after the secondary root SRV
args[3].Type    = D3D12_INDIRECT_ARGUMENT_TYPE_DRAW;
args[3].Source  = D3D12_INDIRECT_ARGUMENT_SOURCE_SECONDARY_RECORD;
args[3].Binding = D3D12_INDIRECT_ARGUMENT_BINDING_NOT_APPLICABLE;

D3D12_PROGRAM_COMMAND_SIGNATURE_DESC pcsDesc = {};
pcsDesc.NumArgumentDescs           = 4;
pcsDesc.pArgumentDescs             = args;
pcsDesc.SecondaryRecordStrideInBytes  = sizeof(SecondaryRecord);             // 24 bytes
pcsDesc.pGlobalRootSignature       = pRootSig;
// args[1]/args[2] declare the implicit local root signature for this PCS.
// The explicit path uses a separate D3D12_LOCAL_ROOT_SIGNATURE state-object
// subobject + association (not used here).

ComPtr<ID3D12ProgramCommandSignature> pPCS;
device->CreateProgramCommandSignature(&pcsDesc, IID_PPV_ARGS(&pPCS));

// 1b. Optional: inspect the synthesized local root signature or reuse it in
// another state object through D3D12_LOCAL_ROOT_SIGNATURE and
// D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION. S_OK returns the synthesized
// ID3D12RootSignature*. S_FALSE means the PCS has no inline local declaration.
ComPtr<ID3D12RootSignature> pSynthesizedLRS;
HRESULT hr = pPCS->GetSynthesizedLocalRootSignature(IID_PPV_ARGS(&pSynthesizedLRS));
// hr == S_OK; pSynthesizedLRS holds the synthesized root signature with:
//   - 1 root parameter (32BIT_CONSTANTS, 4 dwords, b0 space1, all-stages visible per rule 23(c))
//   - 1 static sampler (linear/wrap, s0 space1, all-stages visible per static-sampler rules)

// 2. Create the work list signature. SubobjectMask allows VS and PS to vary.

ID3D12ProgramCommandSignature* pcsArray[1] = { pPCS.Get() };
D3D12_WORK_LIST_SIGNATURE_DESC wlsDesc = {};
wlsDesc.NumProgramCommandSignatures = 1;
wlsDesc.pProgramCommandSignatures   = pcsArray;
wlsDesc.SubobjectMask               = D3D12_PIPELINE_STATE_SUBOBJECT_MASK_VS
                                    | D3D12_PIPELINE_STATE_SUBOBJECT_MASK_PS;

ComPtr<ID3D12WorkListSignature> pWlSig;
device->CreateWorkListSignature(&wlsDesc, IID_PPV_ARGS(&pWlSig));

// The dispatch input supplies the primary stride. No _PRIMARY_RECORD
// argument is declared, so each primary record consists of its hybrid header.
const UINT kPrimaryRecordStrideInBytes = sizeof(D3D12_WORK_LIST_PRIMARY_RECORD);    // 16 bytes
const UINT64 kDispatchInputBufferSize = sizeof(D3D12_DISPATCH_LIST_INPUT)
                                       + UINT64(3) * kPrimaryRecordStrideInBytes; // 24 + 3 * 16 = 72
// Allocate pDispatchInputBuffer with kDispatchInputBufferSize bytes for the
// fixed header and up to three primary records. No separate primary-list buffer.
// SetProgram supplies the table's slot count and stride: a 32-byte identifier
// plus the 16-byte tint from args[1], already a multiple of 8.
const UINT64 kPerProgramRecordLRAStride = 16;                                        // 4 dwords = float4 tint
const UINT64 kProgramTableByteStride    = sizeof(D3D12_PROGRAM_IDENTIFIER)           // 32 (identifier)
                                        + kPerProgramRecordLRAStride;                // + 16 (LRA tail) = 48
const UINT   kProgramTableSlotCount   = 64;

// 3. Allocate the program table buffer.
//    UPLOAD heap here so the Map() below works without a staging copy. A
//    production app would typically place the table in a DEFAULT heap and
//    upload via a staging buffer + CopyBufferRegion for faster GPU reads.
//    Size = SlotCount * ByteStride.

UINT64 tableSize = kProgramTableSlotCount * kProgramTableByteStride;
// ... CreateCommittedResource with D3D12_HEAP_TYPE_UPLOAD,
//     D3D12_RESOURCE_STATE_GENERIC_READ, size tableSize, into pProgramTableBuffer ...

// 4. Populate the program table. Each slot is laid out as:
//      [0..31]   D3D12_PROGRAM_IDENTIFIER
//      [32..47]  per-program LRA tail bytes (16 bytes = float4 tint), consumed
//                by args[1]'s _INLINE_ROOT_PARAMETER (Source = _PROGRAM_TABLE_RECORD)
//    Each referenced state object was created with pPCS associated with its
//    programs via D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION. The runtime's
//    auto-injected synthesized-LRS subobject covers those programs as well.

ComPtr<ID3D12StateObjectProperties1> pMaterialProps, pShadowProps;
pMaterialStateObject->QueryInterface(IID_PPV_ARGS(&pMaterialProps));
pShadowStateObject  ->QueryInterface(IID_PPV_ARGS(&pShadowProps));

struct ProgramSlot {
    D3D12_PROGRAM_IDENTIFIER id;
    float                    tint[4];   // matches args[1]'s float4 LRA
};
static_assert(sizeof(ProgramSlot) == 48, "ProgramSlot must match ByteStride");

ProgramSlot slots[3] = {};
slots[0].id      = pMaterialProps->GetProgramIdentifier(L"OpaqueProgram");
slots[0].tint[0] = 1.0f; slots[0].tint[1] = 1.0f; slots[0].tint[2] = 1.0f; slots[0].tint[3] = 1.0f;  // white
slots[1].id      = pMaterialProps->GetProgramIdentifier(L"TransparentProgram");
slots[1].tint[0] = 0.5f; slots[1].tint[1] = 0.7f; slots[1].tint[2] = 1.0f; slots[1].tint[3] = 0.5f;  // blue-ish, 50% alpha
slots[2].id      = pShadowProps  ->GetProgramIdentifier(L"ShadowProgram");
slots[2].tint[0] = 0.0f; slots[2].tint[1] = 0.0f; slots[2].tint[2] = 0.0f; slots[2].tint[3] = 1.0f;  // black (shadow caster)

void* pMapped = nullptr;
pProgramTableBuffer->Map(0, nullptr, &pMapped);
memcpy(pMapped, slots, sizeof(slots));
pProgramTableBuffer->Unmap(0, nullptr);

// 5. Barrier: program table buffer -> SHADER_RESOURCE.
//    UPLOAD heap: no transition needed (resource stays in GENERIC_READ).
//    DEFAULT heap with staging copy: transition COPY_DEST -> NON_PIXEL_SHADER_RESOURCE
//    (or D3D12_BARRIER_ACCESS_SHADER_RESOURCE under the enhanced-barrier API).

// 6. Dispatch CullAndEmit to fill the secondary lists and counts.
cmdList->SetPipelineState(pCullPSO);
cmdList->Dispatch((maxObjectCount + 63) / 64, 1, 1);
// Not shown: synchronize those writes with the GPU work that reads the
// counts to fill the primary list and D3D12_DISPATCH_LIST_INPUT.

// 7. Barriers: compute UAV writes -> shader-resource reads for DispatchList.
//    Each producer buffer (g_SecondaryBuffer, pDispatchInputBuffer with its trailing primary list)
//    transitions UNORDERED_ACCESS -> NON_PIXEL_SHADER_RESOURCE (or, under enhanced
//    barriers, ACCESS_UNORDERED_ACCESS -> ACCESS_SHADER_RESOURCE with SYNC_COMPUTE_SHADING
//    -> SYNC_EXECUTE_INDIRECT).

// 8. Bind the signature and program table directly (no wrapper program).
// Tier 2 multi-signature dispatch or validation hooks instead use
// CreateWorkListSignatureArray, D3D12_PROGRAM_TYPE_WORK_LIST1, and one
// D3D12_WORK_LIST_BINDING per signature in the ID3D12WorkListSignatureArray.

D3D12_SET_WORK_LIST_DESC setWorkListDesc = {};
setWorkListDesc.pSignature = pWlSig.Get();
// Signature is graphics-class, so Binding.Type is PROGRAM_TABLE. The
// union's ProgramTable member carries the GPU VA, stride, and slot count.
setWorkListDesc.Binding.Type                             = D3D12_WORK_LIST_BINDING_TYPE_PROGRAM_TABLE;
setWorkListDesc.Binding.ProgramTable.Table.StartAddress  = pProgramTableBuffer->GetGPUVirtualAddress();
setWorkListDesc.Binding.ProgramTable.Table.SizeInBytes   = tableSize;
setWorkListDesc.Binding.ProgramTable.Table.StrideInBytes = kProgramTableByteStride;
setWorkListDesc.Binding.ProgramTable.SlotCount           = kProgramTableSlotCount;

D3D12_SET_PROGRAM_DESC setProgramDesc = {};
setProgramDesc.Type     = D3D12_PROGRAM_TYPE_WORK_LIST;
setProgramDesc.WorkList = setWorkListDesc;
cmdList->SetProgram(&setProgramDesc);

// 9. Pass the GPU address of the header (count, flags, stride), followed by
// its primary records. The GPU emits one primary record per active program
// (Opaque, Transparent, Shadow), so the CPU supplies the bound 3 even
// though the GPU writes the actual count (0-3).
D3D12_DISPATCH_LIST_DESC dispatchDesc = {};
dispatchDesc.DispatchListInput = pDispatchInputBuffer->GetGPUVirtualAddress();
dispatchDesc.MaxPrimaryRecords = 3;
cmdList->DispatchList(&dispatchDesc);
```

---

# Progress and Timing Instrumentation

Work Lists instrumentation reports which work has started or finished and measures intervals within a list. Observations can cover one execution, a batch of secondary executions, or a whole list.

| What the app needs | Operation |
|---|---|
| A progress marker | An immediate-write operation stores an application-chosen 32-bit value in a buffer at `BEGIN` or `END`. |
| A duration | Timestamp operations sample each end of an interval. Subtracting the two valid samples from the same list execution gives the interval's duration. |

**Durations can be compared across lists.** All Work Lists timestamp domains on the same command queue use the tick rate returned by that queue's `GetTimestampFrequency`. An application can measure draw A with its own pair and draw B with its own pair, then compare their durations, even if they ran in different lists. This does **not** make individual timestamps from different lists comparable: subtracting A's `END` from B's `BEGIN` does not measure the gap. [Timestamp domains](#timestamp-domains) explains the distinction between a shared tick rate and a shared timeline.

Work Lists implementations support progress markers and timestamps at all three scopes. Record operations are declared in the [program command signature](#d3d12_program_command_signature_argument_desc). Whole-list observations require the operation types to be [enabled in the work list signature](#d3d12_work_list_signature_flags) and an [operation array](#instrumentation-structures) to be supplied in the dispatch input. List `END` also needs that list's [explicit wait flag](#list-end-availability), on either dispatch path. Instrumentation may affect performance.

List instrumentation covers one list, not the complete continuation chain. Ordinary command-list timestamps around [`DispatchList`](#dispatchlist) or [`DispatchList1`](#dispatchlist1) are not directly comparable with its internal Work Lists timestamps because they are not guaranteed to share a timeline.

An ordinary [WriteBufferImmediate](D3D12WriteBufferImmediate.md) in `MARKER_OUT` mode after the dispatch reports execution completion of the entire call. Its normal guarantee places the marker after all previous commands complete execution, without an extra barrier for the observation. It neither flushes caches nor guarantees global visibility. An arbitrary pair of immediate writes does not by itself bracket the call. To bracket it with ordinary timestamp queries, use appropriately scoped barriers on both sides. Those timestamps are not guaranteed to share a timeline with Work Lists timestamps.

## Instrumentation operations

An **immediate write** stores an application-supplied `UINT32` value at a 4-byte-aligned GPU virtual address. The destination follows the ordinary [WriteBufferImmediate](D3D12WriteBufferImmediate.md) rules, including copy-destination access. A marker can become visible later than the work it reports. The absence of the value does not prove the work has not reached that point.

A **timestamp query** stores a clock sample in a slot of a timestamp query heap. The application binds the [heap and a range of slots](#d3d12_work_list_timestamp_query_binding) through [`SetProgram`](#setprogram). Records and list operations supply indices relative to that range, not heap pointers. Results are extracted through ordinary [`ResolveQueryData`](#timestamp-query-binding-and-resolution). Instrumentation does not resolve them implicitly. A valid same-domain timestamp difference divided by the originating queue's `GetTimestampFrequency` gives a duration in seconds.

Both operations observe their own list or record scope, rather than all preceding commands in the command stream. Their `BEGIN` and `END` points serve the purposes of `MARKER_IN` and `MARKER_OUT` in [WriteBufferImmediate](D3D12WriteBufferImmediate.md#33-d3d12ddi_writebufferimmediate_mode). There is no equivalent of its `DEFAULT` mode here: that mode does not order the write against surrounding work and cannot identify a scope's beginning or completion. The exact guarantees are below under [BEGIN and END semantics](#begin-and-end-semantics).

## Timestamp domains

Timestamps from one list execution share a timeline, or logical timestamp domain. [Valid samples](#timestamp-query-binding-and-resolution) on that timeline can be compared directly or subtracted to measure intervals. Different list executions are not guaranteed to share a timeline, even on the same queue. Durations measured from valid endpoints within each list's domain can still be compared using the tick rates described below:

| Comparison | Guarantee |
|---|---|
| Two valid Work Lists samples from one list execution | They share one timeline. The values can be compared directly or subtracted to measure an interval. |
| Durations measured separately in different list executions on the same queue | They use the same tick rate. Their lengths can be compared directly in ticks, or divided by that queue's frequency for comparison in seconds. |
| Durations measured separately on different queues of the device | Their lengths can be compared in seconds after conversion using each duration's originating queue frequency. Work Lists does not require those queues to have identical frequencies. |
| Individual timestamps from different domains | No shared timeline is guaranteed. Direct comparison or subtraction does not establish order, a gap, or overlap. |

**Within one list execution**, all timestamps actually written by Work Lists share one logical domain. This includes list `BEGIN` and `END`, fully-inline primary executions, hybrid primary batches, and every secondary execution. It applies to graphics, compute, and raytracing lists. The [observation and containment rules](#begin-and-end-semantics) determine which points are ordered. Timestamps for those ordered points must be nondecreasing: an actually written scope `END` cannot be earlier than its `BEGIN`. Equal values, including a zero measured duration, are legal at the clock's resolution. This does not serialize sibling executions.

**Across list executions on the same queue**, the common tick rate (ticks per second) is the value returned by [`ID3D12CommandQueue::GetTimestampFrequency`](CountersAndQueries.md#timestamp-frequency) for that queue. For example, an application can measure draw A in list A using A's own `BEGIN` and `END`, and draw B in list B using B's own pair. The two durations can be compared. Subtracting the cross-domain samples from A's `END` and B's `BEGIN` does not measure the gap between them. Each duration measures its own observation interval, at the clock's resolution. It is not a promise of isolated shader execution time or exact scheduling attribution.

The shared-timeline guarantee is limited to one list execution. Reusing a header address, signature, executable class, heap, or query range does not extend it. Continuations in one call are separate list executions too. A continuation wait orders work but does not put their samples on a shared timeline. Neither `ResolveQueryData`, `GetTimestampFrequency`, nor query-slot initialization puts samples from separate list executions on a common timeline or maps them to ordinary command-list timestamps, CPU time, or another adapter's clock. The common rate is a duration scale, not a calibration.

The implementation provides the per-list logical domain regardless of which hardware units produce the samples. Applications need no domain ID or mapping API. These guarantees cover only valid samples actually written by instrumentation. They do not create skipped observations or make undefined results usable. The application must track which execution and operation produced each value. In particular, an ordinary `EndQuery` initializer left in an untouched slot is not a Work Lists sample. The [slot reuse and collision rules](#multiple-operations) and [sample-validity rules](#timestamp-query-binding-and-resolution) still apply when comparing durations.

## Instrumentation scope

An operation's **scope** is the work whose beginning or completion it reports. For record operations, [`Source`](#d3d12_indirect_argument_source) chooses the scope, not the location of the dispatch trigger.

| Where the operation is supplied | Scope |
|---|---|
| PCS argument with `Source == D3D12_INDIRECT_ARGUMENT_SOURCE_PRIMARY_RECORD` | Once per primary record: one execution for a fully-inline PCS, or the whole batch of secondary executions for a hybrid PCS. |
| PCS argument with `Source == D3D12_INDIRECT_ARGUMENT_SOURCE_SECONDARY_RECORD` | One secondary execution. Valid only in a hybrid PCS, including when its dispatch-trigger arguments are shared from the primary. |
| Dispatch input's `ListScopeInstrumentationOperations` array | One whole list. Tier 1 supplies one array through [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input). Tier 2 supplies an independent array through each list's [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1). |

A hybrid primary's `BEGIN` precedes all its secondary executions. Its `END` follows completion of all of them. Sharing the dispatch trigger from the primary does not turn its batch operation into a per-secondary operation.

Record `END` needs no list wait. List `BEGIN` also needs no wait, but [list `END` does](#list-end-availability), at both tiers. Enabling an operation type and making its `END` point available are separate controls.

**Enabling list operations.** The work list signature's [flags](#d3d12_work_list_signature_flags) enable immediate writes and timestamps independently. A continuation uses the flags of the signature selected by its own [`SignatureIndex`](#signature-selection). Unless predication drops the complete call, the implementation reads and checks a list's operations in this order:

1. **Signature flags.** If neither list operation type is enabled, the implementation ignores the count and pointer and does not read the array. Their values are unconstrained. `_ENABLE_EMPTY_RECORD_INSTRUMENTATION` alone enables neither list type.
2. **Count and pointer.** A zero count opts this list out and requires a zero pointer. Otherwise, the pointer must address the complete array. The implementation reads and validates each entry's `Type`.
3. **Type enablement.** For a disabled type, the implementation ignores its `Trigger` and payload. Their values are unconstrained. It performs no `END`-availability check or output access for that entry.
4. **Enabled-entry validation before payload access.** The per-type `Trigger`, the list `END` prerequisite, and the [pair-uniqueness rule](#multiple-operations) must be validated before payload access. A [null timestamp binding](#d3d12_work_list_timestamp_query_binding) then skips `QueryIndex` reads and query-slot accesses. It does not excuse an invalid trigger, unsupported `END`, or duplicate enabled pair. Other executing operations read their payloads under the normal resource and validation rules.

**Combining record sources.** A hybrid PCS can instrument its primary batch and each secondary execution independently. Each source follows the [combination and packing rules](#multiple-operations). At least one non-instrumentation secondary-sourced argument must make the PCS hybrid. Instrumentation alone cannot create a secondary list. Signature creation checks these requirements. They do not apply to the separate list-operation array.

## Empty record scopes

By default, Work Lists skips an empty record scope's `BEGIN` and `END` instrumentation, for both immediate writes and timestamps.

For a **fully-inline primary or a hybrid secondary**, the scope is empty when its draw or dispatch arguments request no work. The conditions below apply whether the trigger arguments come from that record or are shared from a hybrid primary:

| Dispatch trigger | Empty when |
|---|---|
| `_DRAW` | `VertexCountPerInstance == 0` or `InstanceCount == 0` |
| `_DRAW_INDEXED` | `IndexCountPerInstance == 0` or `InstanceCount == 0` |
| `_DISPATCH` / `_DISPATCH_MESH` | Any of `ThreadGroupCountX`, `ThreadGroupCountY`, or `ThreadGroupCountZ` is zero |
| `_DISPATCH_RAYS_DIMENSIONS` | Any of `Width`, `Height`, or `Depth` is zero |
| `_FIXED_DISPATCH` | Never empty: all three signature-defined dimensions must be at least one at [PCS creation](#_fixed_dispatch) |

A **hybrid primary batch** is empty exactly when `NumSecondaryRecords == 0`. A positive count makes the batch nonempty even if every secondary execution requests zero shader work. A zero count creates no secondary executions or secondary observations, even when empty-record instrumentation is enabled.

Culling and shader output do not determine whether a scope is empty. A draw whose arguments request work remains nonempty if it is later culled or produces no output.

Setting [`D3D12_WORK_LIST_SIGNATURE_FLAG_ENABLE_EMPTY_RECORD_INSTRUMENTATION`](#d3d12_work_list_signature_flags) at work list signature creation enables the declared instrumentation on empty record scopes. This applies to every eligible primary and secondary record using the selected signature, including in continuations. The flag does not declare operations, override a null timestamp binding, or bypass predication.

When [GPU-based validation](#instrumentation-neutralization) is enabled, it may correct invalid arguments before execution. Empty-scope behavior is determined by the argument values used for execution.

**When record instrumentation is skipped**, the implementation must ignore its `Dest`, `Value`, or `QueryIndex`: do not interpret or validate the values or access any output, including an immediate-write destination or a timestamp query slot. It may fetch the payload bytes from the valid backing storage already required for the record, even before deciding to skip the operation.

Skipped payload bytes need not be initialized or remain unchanged. Their unused output destinations need not be valid. Permitted fetches impose no additional initialization, immutability, or synchronization requirements on those bytes and must not cause an otherwise valid dispatch to be diagnosed as invalid. This includes the primary-sourced instrumentation of an empty hybrid primary batch.

The existing header, count, record-size, stride, backing-storage, and input-read requirements still apply. This permission does not authorize reading records outside the consumed counts, following a secondary-list pointer when no secondary records exist, or accessing bytes outside the required valid record backing. It does not relax the independent read-suppression rules for a null timestamp binding, disabled list operations, or command-list predication.

Creation-time checks and `SetProgram` binding checks still apply. A skipped operation performs no immediate write, writes no timestamp, and initializes no query slot. Any later resolve must still meet the [query initialization rules](#timestamp-query-binding-and-resolution).

**With the flag set**, declared `BEGIN` and `END` operations can observe empty record scopes without shader work. All normal payload, ordering, destination, and query-slot requirements apply. A zero-child primary can report an empty batch, but it still has no secondary observations.

The flag changes only whether empty scopes are observed. Dispatch-trigger processing, other arguments, record layout, minimum strides, and required record-buffer extent are unchanged.

An empty **list** is different from an empty record. Enabled list operations can run when `NumPrimaryRecords == 0`, regardless of the empty-record instrumentation flag.

## BEGIN and END semantics

```c++
typedef enum D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER
{
    D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER_BEGIN = 0,
    D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER_END   = 1,
} D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER;
```

`BEGIN` reports that processing of the scope has begun. `END` reports that every dispatch-trigger execution in the scope has completed.

For a fully-inline primary or a secondary record, that is one execution. For a hybrid primary, it is the entire batch: `BEGIN` precedes processing any secondary execution, and `END` follows completion of all of them. For a list, `BEGIN` comes after all [structural validation](#validator-invocation-order-and-barriers). Its `END` follows all its record executions at the [explicitly requested list wait](#list-end-availability). A zero-child batch can be observed with the [empty-record opt-in](#empty-record-scopes). An empty list can also be observed, but still needs the wait for list `END`.

**Observations do not serialize work.** A `BEGIN` immediate write cannot occur before its scope starts. The write need not finish before work in the scope or later work can proceed. A `BEGIN` timestamp samples the start in the list's logical domain. An `END` operation cannot occur before its scope completes, but record `END` does not delay an independent later scope. The explicit wait flag, not the observation, synchronizes list `END`.

**Nested scopes keep their boundaries in order.** For operations that are available, requested, and actually execute:

- List `BEGIN` precedes each record `BEGIN`, and each record `END` precedes list `END`.
- A hybrid primary's `BEGIN` precedes every contained secondary `BEGIN`, and every contained secondary `END` precedes that primary's `END`.
- Within one scope, every `BEGIN` operation precedes every `END` operation, even for very short or opted-in empty work.

These are containment guarantees, not waits between siblings. One primary batch or secondary execution may begin while another is still in flight wherever the Work Lists ordering rules allow overlap. Asking for both points adds no `END`-to-next-`BEGIN` edge and creates no operations that would otherwise be skipped.

All those timestamps use the list execution's [common domain](#timestamp-domains). They must reflect the ordered points without decreasing, but may be equal at the clock's resolution. A valid scope's `END` minus `BEGIN` measures its observation interval and may be zero.

Instrumentation has no separate predicate. If command-list predication drops the complete dispatch, none of its operations run. Otherwise, the signature opt-ins, empty-record rule, and timestamp binding still determine which operations execute.

## List END availability

List `END` requires [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) (`0x4`) in **that list's input header**. This rule applies to both operation types and both dispatch paths, including a head, continuation, final, or empty list. The signature flags enable operation types. They do not request the wait.

| Scope and point | Tier 1 `DispatchList` path | Tier 2 `DispatchList1` path |
|---|---|---|
| Primary- and secondary-record `BEGIN` and `END` | Supported, subject to the [empty-record rule](#empty-record-scopes). No list wait required | Supported under the same rule. No list wait required |
| List `BEGIN` | Supported | Supported. No list wait required |
| List `END` | Requires the current list's `_END_WITH_WAIT_FOR_COMPLETION` | Same requirement |

There is no implicit wait. Ordered graphics retirement, `_END_WITH_MEMORY_FLUSH` alone, and barriers outside the call do not satisfy this requirement. On both dispatch paths, the current header's wait establishes the same completion boundary over that list and any earlier lists in the call. It does not include ordinary commands recorded before the call or order ordinary commands after it. Use appropriately scoped barriers before or after the call for required dependencies on ordinary commands. Neither barrier replaces the current-header wait for list `END`. Instrumentation changes neither Tier 2's [next-input read timing](#next-list-pointer-semantics) nor memory publication or resource transitions.

An **enabled** list `END` without the flag is invalid GPU input, even on an empty list or with a null timestamp binding. GPU-based validation reports the error. The implementation must not silently skip it or add a wait. [Rule 32](#compatibility-and-validation) and [neutralization](#instrumentation-neutralization) describe the checks and safe repairs. A disabled type's entry remains ignored. No entry check arises when the array is unread or predication drops the call.

For a single-list Tier 1 call, ordinary command-list [WriteBufferImmediate](D3D12WriteBufferImmediate.md) operations can report progress outside `DispatchList`. A following `MARKER_OUT` reports completion by its normal guarantee that all previous commands have completed execution. It does not imply a cache flush or global visibility. Ordinary timestamp queries can measure their own same-domain interval around the call when appropriately synchronized on both sides. Those timestamp values are not directly comparable with internal Work Lists timestamps. Valid durations measured separately in each domain can be compared.

## Multiple operations

Each primary-record, secondary-record, and list scope permits at most one instrumentation operation for each `(Type, Trigger)` pair:

| Type | Trigger |
|---|---|
| Immediate write | `BEGIN` |
| Timestamp query | `BEGIN` |
| Immediate write | `END` |
| Timestamp query | `END` |

Any subset of these four pairs is permitted, subject to the [scope and enablement rules](#instrumentation-scope). An immediate write and a timestamp may share the same point. A duplicate pair is invalid even with a different destination, value, or index.

A hybrid PCS has two independent record sources, observing its primary batch and each secondary execution respectively. It may declare up to four operations per source, eight in total. The same pair once in each source is legal. Each declaration runs for every eligible record of its source, not just once for the list.

**Packing record operations.** The following rules apply separately to each record's payloads, in the order obtained by filtering `pArgumentDescs[]` by record source:

1. Selected instrumentation arguments must follow the table's order: immediate-write `BEGIN`, timestamp `BEGIN`, immediate-write `END`, timestamp `END`.
2. Only declared payloads are packed, using [natural alignment](#per-arg-natural-alignment). Omitted pairs take no bytes and leave no placeholders. There is no fixed four-slot record structure.
3. The instrumentation payloads must form one contiguous block. Alignment padding is allowed, but another payload from the same record cannot interrupt the block.

Arguments from the other record source, system-sourced arguments, and other zero-byte arguments may interleave in the original descriptor array. They must leave each filtered record's instrumentation block contiguous and in the required relative order. The two sources' blocks need not be adjacent in the descriptor array. Other packing rules still apply, including the [secondary-sourced graphics trigger position](#dispatch-trigger-position).

For example, a graphics PCS can declare `_CONSTANT, _DRAW, _WRITE_BUFFER_IMMEDIATE BEGIN, _TIMESTAMP_QUERY BEGIN, _WRITE_BUFFER_IMMEDIATE END, _TIMESTAMP_QUERY END`, all secondary-sourced. The `BEGIN` operations still observe the beginning, even though their descriptors follow `_DRAW`. Declaration order does not order operations at the same point.

For a compact example, a record source can declare only immediate-write `END` and timestamp `END`. The block is 16 bytes: the 12-byte (`Dest`, `Value`) payload followed by the 4-byte `QueryIndex`, starting at an 8-byte-aligned offset. Neither omitted `BEGIN` reserves space. `Type` and `Trigger` live in the PCS, not these record bytes. Surrounding arguments and final record-stride rounding retain their normal packing.

`CreateProgramCommandSignature` rejects a duplicate pair within either source, the wrong relative order, or an interrupted block.

**List arrays are different.** Each entry is a complete [24-byte operation](#instrumentation-structures), not a packed record payload. Entries can appear in any order. There is no canonical-order or block-contiguity rule. Only [types enabled by the selected signature](#d3d12_work_list_signature_flags) count toward pair uniqueness. Duplicate enabled pairs are invalid GPU input, reported by GPU-based validation after type and trigger checks and before payload access. This still applies to an empty list or null timestamp binding. Disabled types remain ignored and add no uniqueness or ordering constraint.

The four-effective-operation limit is not a limit on the raw array count: disabled entries may coexist with enabled pairs. Validation may [disable or replace an invalid array](#instrumentation-neutralization) before execution.

**Sharing output locations.** A distinct query slot is needed for each timestamp operation execution whose value the application needs to retain. Unordered writes to one slot leave that slot undefined. Other slots and the rest of the dispatch remain valid. Ordered writes leave the last sample intact. This includes ordered graphics `END` operations and continuation operations separated by a wait, but does not order overlapping `BEGIN` operations.

Immediate writes may deliberately share a destination. Its final value comes from whichever write becomes visible last. It does not say which other records executed. Per-record history requires distinct destinations. An immediate write and timestamp at the same scope and point share a boundary but are not ordered against each other.

## Timestamp query binding and resolution

**Heap and range binding.** [D3D12_WORK_LIST_TIMESTAMP_QUERY_BINDING](#d3d12_work_list_timestamp_query_binding) specifies the heap and range through [`SetProgram`](#setprogram). The heap must be a timestamp heap compatible with the command-list type. Both direct and compute command lists support ordinary timestamp heaps. The binding is shared across signatures, subsequent Work Lists dispatches, and their continuations.

Each Work Lists `SetProgram` call replaces the binding. A null pointer clears it: timestamp payloads and slots are not accessed, while immediate writes and other work continue. Enabled list entries still undergo their [structural checks](#instrumentation-scope). `SetProgram` copies the description during recording, so its CPU storage need not outlive the call. Rebinding does not change already recorded dispatches. The heap's slots are writable outputs, unlike immutable program-table inputs.

**Relative slot indices.** A record or list operation's `QueryIndex` selects slot `StartIndex + QueryIndex` and must be less than `Count`. An out-of-range index makes the targeted timestamp result undefined, not the rest of the dispatch. A skipped empty-record operation, including one on a zero-child primary batch, does not use or validate the index and leaves the slots unchanged. Permitted [record-payload fetches](#empty-record-scopes) do not change this rule.

Work Lists timestamp operations are predicated with the complete dispatch. If the call is dropped, they do not run. Ordinary command-list `EndQuery` is different: it is not predicated.

**Resolution before reuse.** If the application needs a slot's current value, `ResolveQueryData` for that value must complete before reuse. Track each sample's provenance: the list execution and operation that wrote it. Resolving or reusing a slot changes neither the sample's timestamp domain nor the [rules for comparing samples and durations](#timestamp-domains).

Every slot included in a [query resolve](CountersAndQueries.md#resolvequerydata) must first have been initialized by a completed query. Resolving an uninitialized query is invalid. GPU-authored control flow, empty-record skipping, null bindings, and predication can all leave slots unsampled. The application must ensure one of the following:

- The resolve includes only slots known to contain completed samples.
- Every potentially resolved slot is initialized with an ordinary timestamp `EndQuery` before the Work Lists dispatch. Initialization must complete before instrumentation can reuse the slots, and every possible instrumentation writer must complete before the resolve.

**Resolvable does not mean sampled by Work Lists.** Initialization makes a slot safe to resolve. It does not prove instrumentation reached it. An untouched initializer remains an ordinary command-list timestamp, outside the list's domain. There is no built-in validity bit, and the resolved value alone cannot tell an initializer from a Work Lists sample.

The application must establish independently from its control flow or progress that the intended operation ran. For a known non-skipped, non-predicated operation with a valid binding, normal list or dispatch completion and resolve rules apply. Completion alone does not prove that an unknown GPU-authored scope was reached or observed. Without established execution, the value is ambiguous and must not be interpreted as that Work Lists observation or used in a duration.

An immediate write can report a reached boundary, but is not a timestamp-validity flag. The two operations at that boundary are [not mutually ordered](#multiple-operations). Seeing the marker during an unfinished or hung dispatch does not prove the paired timestamp has completed. Immediate-write visibility and ordering rules are unchanged.

## Interaction with graphics ordering

Leaving [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) clear preserves graphics retirement order, not serial execution. Work may overlap. Attached `END` operations retire in record order because they follow their scopes' completion. They do not become waits between records. A later record's `BEGIN` may occur while an earlier record is still in flight.

Setting the flag lets observations follow the order scopes begin or complete, which may differ from array order. Applications can associate results with particular records through distinct destinations or query indices.

Compute and raytracing executions remain unordered with either flag setting. The flag also does not sequence continuation launch. A list that produces the next list's input, or data it reads, still needs the explicit wait required by [rule 13](#compatibility-and-validation).

## Fully ordered boundaries are not part of the feature

Requesting `BEGIN` and `END` observes one scope. It does not make the next scope wait. A fully ordered boundary would instead finish one scope, finish its instrumentation, and only then allow the next scope to begin. Work Lists provides no such per-record wait.

[`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) waits at a list boundary only.

---

# Feature Tiers and Capability Queries

Query [`D3D12_FEATURE_DATA_WORK_LISTS`](#d3d12_feature_data_work_lists) through [`CheckFeatureSupport`](#checkfeaturesupport). [`D3D12_WORK_LISTS_TIER`](#d3d12_work_lists_tier) reports the tier. `DispatchRaysSupported` independently reports support for [`D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) at either tier.

Every supported tier includes [progress markers and timestamps](#progress-and-timing-instrumentation). There is no separate instrumentation capability query. Before reporting any Work Lists support, the runtime also requires the driver's [native CPU query resolution contract](#native-cpu-query-resolution-prerequisite). Runtime emulation of CPU query resolution alone does not qualify. Apps are not required to use CPU resolution.

Tier 2 retains the Tier 1 API. Both bind paths use [`SetProgram`](#setprogram). See [Compatibility of bind type with dispatch method](#compatibility-of-bind-type-with-dispatch-method).

| Capability | Tier 1 | Tier 2 |
|---|---|---|
| Dispatch methods | [`DispatchList`](#dispatchlist) | `DispatchList` and [`DispatchList1`](#dispatchlist1) |
| Direct bind (`D3D12_PROGRAM_TYPE_WORK_LIST`) | `DispatchList` | Either method. `DispatchList1` requires `SignatureIndex == 0`. |
| Array bind (`D3D12_PROGRAM_TYPE_WORK_LIST1`) | Not supported | `DispatchList1` only. `SignatureIndex` selects a signature and its binding. |
| [Continuations](#dispatch-list-continuations) | Not supported | `DispatchList1` with either bind path. |
| [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks) | No hook API. Debug-layer injection is separate. | Array bind required, even for one signature. |
| Raytracing | Requires `DispatchRaysSupported == TRUE`. | Requires `DispatchRaysSupported == TRUE`. |

---

## Tier 1

Use [`CreateProgramCommandSignature`](#createprogramcommandsignature) to create the per-program layouts and [`CreateWorkListSignature`](#createworklistsignature) to group one or more of them. The baseline includes GPU-driven program table selection for graphics and compute, [`D3D12_INDIRECT_ARGUMENT_TYPE_DESCRIPTOR_TABLE`](#_descriptor_table) (not in `ExecuteIndirect`), and the [shared out-of-order graphics, wait, and memory-flush flags](#d3d12_dispatch_list_flags). The program table's [`Table.StrideInBytes`](#d3d12_work_list_program_table_binding), set at [`SetProgram`](#setprogram), can exceed the identifier size to hold local root arguments in the shader-record-style layout.

The CPU-side [`D3D12_DISPATCH_LIST_DESC`](#d3d12_dispatch_list_desc) supplies `MaxPrimaryRecords`, which bounds the single list for any executable class. In [progress and timing instrumentation](#progress-and-timing-instrumentation), list `END` requires the current header's explicit wait.

Tier 1 devices that additionally report `DispatchRaysSupported` can also create and bind raytracing-class program command signatures (those with a [`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) dispatch-trigger argument) via the same direct-bind path, with the RTPSO and shader tables bound as a [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) in [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) instead of a program table. See [Raytracing pipeline programs](#raytracing-pipeline-programs).

> The separate capability bit for raytracing support from Work Lists isn't expected to be permanent.   By the time the feature ships the hope is this can just be a requirement of Tier 1.

Without hooks, the debug layer records its own compute [`DispatchList`](#dispatchlist) immediately before the application's `DispatchList`. The GPU runs validation first, then the application's work. This uses ordinary command-list recording and requires no hook API.

---

## Tier 2

See [Tier 2 Dispatch Features](#tier-2-dispatch-features) for the added API. For [`DispatchList1`](#dispatchlist1), the CPU-side [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1) supplies [per-class primary-record bounds](#primary-record-limits) and [`MaxGraphicsPrimaryLists`](#maxgraphicsprimarylists). The GPU-side [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) adds `SignatureIndex` and `NextDispatchList`. The shared [`D3D12_DISPATCH_LIST_FLAGS`](#d3d12_dispatch_list_flags) adds the continuation bit alongside the common controls. [`CreateWorkListSignatureArray`](#createworklistsignaturearray) takes a `D3D12_WORK_LIST_SIGNATURE_ARRAY_DESC`.

Validation hooks use index fields on the signature descriptors, a `ValidationProgramTable` field only on [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1), and [system-generated pointer argument types](#system-generated-validator-pointer-arg-types). Bound program tables and raytracing bindings must remain immutable for the duration of dispatch, as specified in [rules 14 and 18](#compatibility-and-validation).

---

# API

This reference defines each method followed by its parameter and result types, from the method outward rather than in header-include order. For the execution model, see [Dispatch Model](#dispatch-model), [Work List Signature](#work-list-signature), [Program Table](#program-table), [Binding via SetProgram](#binding-via-setprogram), [Tier 2 Dispatch Features](#tier-2-dispatch-features), [Signature Selection](#signature-selection), and [Dispatch List Continuations](#dispatch-list-continuations).

---

## Device methods

These `ID3D12Device14` methods report capabilities or create immutable signatures and signature arrays. They do not operate on a command list. Subsequent command-list calls bind the objects for dispatch.

---

### CheckFeatureSupport

The standard D3D12 `ID3D12Device::CheckFeatureSupport` method, queried with `D3D12_FEATURE_WORK_LISTS` and a [`D3D12_FEATURE_DATA_WORK_LISTS`](#d3d12_feature_data_work_lists) output, reports the device's Work Lists support level. See [Feature tiers and capability queries](#feature-tiers-and-capability-queries) for the conceptual overview.

---

#### CheckFeatureSupport Structures

---

##### D3D12_FEATURE_DATA_WORK_LISTS

```c++
typedef struct D3D12_FEATURE_DATA_WORK_LISTS
{
    D3D12_WORK_LISTS_TIER Tier;
    BOOL DispatchRaysSupported;         // independent of Tier; may be TRUE on either
                                        // Tier 1 or Tier 2 devices
} D3D12_FEATURE_DATA_WORK_LISTS;
```

| Field | Description |
|---|---|
| `Tier` | The supported Work Lists tier. [`_NOT_SUPPORTED`](#d3d12_work_lists_tier) indicates Work Lists are unavailable. |
| `DispatchRaysSupported` | `TRUE` if the device supports [`D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) as a signature's dispatch-trigger argument and accepts a [`D3D12_WORK_LIST_BINDING`](#d3d12_work_list_binding) with `Type == _RAYTRACING` at [`SetProgram`](#setprogram). Independent of `Tier`, a Tier 1 device may report `TRUE` (a single RT-class signature is fully usable at Tier 1, as multi-signature dispatch and continuations are not required for `DispatchRays` support), and a Tier 2 device may report either value. The two axes are reported independently. |

Queried via:

```c++
D3D12_FEATURE_DATA_WORK_LISTS data = {};
device->CheckFeatureSupport(D3D12_FEATURE_WORK_LISTS, &data, sizeof(data));
```

Used by:

- [CheckFeatureSupport](#checkfeaturesupport) - `pFeatureSupportData` parameter

---

##### D3D12_WORK_LISTS_TIER

```c++
typedef enum D3D12_WORK_LISTS_TIER
{
    D3D12_WORK_LISTS_TIER_NOT_SUPPORTED = 0,
    D3D12_WORK_LISTS_TIER_1             = 10,
    D3D12_WORK_LISTS_TIER_2             = 20,
} D3D12_WORK_LISTS_TIER;
```

| Tier | Capabilities |
|---|---|
| `_NOT_SUPPORTED` | Work Lists are not available on this device. |
| `_TIER_1` | The core Work List API surface: [`CreateProgramCommandSignature`](#createprogramcommandsignature) (per-PSO arg layout); [`CreateWorkListSignature`](#createworklistsignature) (per-list container wrapping one or more program command signatures plus the `SubobjectMask`); direct signature binding via [`SetProgram`](#setprogram) with `D3D12_PROGRAM_TYPE_WORK_LIST`; [`DispatchList`](#dispatchlist), with [`D3D12_DISPATCH_LIST_DESC::MaxPrimaryRecords`](#d3d12_dispatch_list_desc) bounding the single list for its executable class; GPU-driven program selection from a program table; local root arguments in the baseline shader-record-style record layout (the [`Table.StrideInBytes`](#d3d12_work_list_program_table_binding) declared at [`SetProgram`](#setprogram) time may exceed the identifier size to hold them); [`D3D12_INDIRECT_ARGUMENT_TYPE_DESCRIPTOR_TABLE`](#_descriptor_table), a Work-Lists-specific argument type not in the `ExecuteIndirect` argument set; the [shared out-of-order graphics, wait, and memory-flush flags](#d3d12_dispatch_list_flags); and primary-record, secondary-record, and list `BEGIN` / `END` [progress and timing instrumentation](#progress-and-timing-instrumentation), with list `END` requiring the current header's wait. |
| `_TIER_2` | Covers everything in `_TIER_1` plus the entire [Tier 2 Dispatch Features](#tier-2-dispatch-features) surface: [`DispatchList1`](#dispatchlist1) (with [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1)'s [per-class primary-record bounds](#primary-record-limits) and [`MaxGraphicsPrimaryLists`](#maxgraphicsprimarylists)), [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1), the continuation bit of the shared [`D3D12_DISPATCH_LIST_FLAGS`](#d3d12_dispatch_list_flags), and [`CreateWorkListSignatureArray`](#createworklistsignaturearray) with `D3D12_WORK_LIST_SIGNATURE_ARRAY_DESC` (multi-signature dispatch via `SignatureIndex`). Enables [multi-signature dispatch](#signature-selection) and [GPU-driven continuations](#dispatch-list-continuations), with each continuation list supplying its own instrumentation array. |

The Tier 1 API surface (program command signature + work list signature creation + direct binding + [`DispatchList`](#dispatchlist)) is available on every Tier 1+ device. Tier 2 additionally exposes the `_1` dispatch surface plus [`CreateWorkListSignatureArray`](#createworklistsignaturearray) (the array bind path, used for multi-signature dispatch and for single-signature dispatch with [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks)). Tier 1 devices don't expose these entry points. Calling a Tier 2 entry point on a Tier 1 device fails at the API boundary.

Used by:

- [D3D12_FEATURE_DATA_WORK_LISTS](#d3d12_feature_data_work_lists) - `Tier` member

---

### CreateProgramCommandSignature

```c++
interface ID3D12ProgramCommandSignature : ID3D12DeviceChild { };

HRESULT ID3D12DeviceN::CreateProgramCommandSignature(
    _In_  const D3D12_PROGRAM_COMMAND_SIGNATURE_DESC* pDesc,
          REFIID                                        riid,
    _Out_ void**                                        ppCommandSignature
);
```

A **program command signature** describes the per-PSO arg layout: how each argument is sourced (primary record vs secondary record), which root signature binding each updates, and, on the implicit path, the program's local root signature (if any). A [work list signature](#work-list-signature) carries one or more of these. Each [generic program](#state-object-integration-for-program-table-programs) eligible to appear in this list's program table is associated with exactly one of them at state-object creation time, so the driver knows the per-PSO arg layout while it is still compiling the program.

Instrumentation arguments use this same layout mechanism, but do not update root bindings. Creation checks their trigger, source, and `Binding`, then checks uniqueness and packing separately for each record source. Their payload bytes count toward the [record footprint](#record-argument-footprint-limit). See [rule 29](#compatibility-and-validation).

All command signatures bound together inside a single [`ID3D12WorkListSignature`](#id3d12worklistsignature) must reference the same `pGlobalRootSignature` when non-null (see [Uniformity constraints](#uniformity-constraints-across-program-command-signatures)). Within the work list signature's consistent [secondary-list shape](#secondary-list-shape), what CAN vary across them: whether each overriding arg comes from the primary record, the secondary record, or the system (the set of overridden global root parameters must still match, per the [uniformity constraints](#uniformity-constraints-across-program-command-signatures)); the per-PSO secondary record stride; the [`IncrementingConstant.Flags`](#incrementing-constant-semantics) choice (with at most one such argument per program command signature); and which local root signature arguments are overridden per record. The local root signature itself is declared inline via [`_INLINE_*`](#_inline_root_parameter) args on the program command signature, or per program via a state-object subobject and association, as described in [Local root signatures](#local-root-signatures).

See [Work List Signature](#work-list-signature) for the conceptual overview of the two-level signature object model (work list signature + program command signatures).

---

#### CreateProgramCommandSignature Structures

---

##### D3D12_PROGRAM_COMMAND_SIGNATURE_DESC

Desc input to [`CreateProgramCommandSignature`](#createprogramcommandsignature).

```c++
typedef struct D3D12_PROGRAM_COMMAND_SIGNATURE_DESC
{
    // Argument layout (includes _INLINE_ROOT_PARAMETER + _INLINE_STATIC_SAMPLER args
    // with Binding = _LOCAL_ROOT_SIGNATURE when using the implicit-LRS path).
    UINT NumArgumentDescs;
    const D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC* pArgumentDescs;
    UINT SecondaryRecordStrideInBytes;      // hybrid: nonzero, 8-byte aligned, at least
                                           // the minimum packed secondary-record size
                                           // fully inline: 0 (no secondary-sourced args)

    // Global root signature. Optional: may be null only when no arg with a
    // RootParameterIndex has Binding = _GLOBAL_ROOT_SIGNATURE AND no associated
    // shader has a GRS in scope (validation rule 26). When non-null, must match the
    // pGlobalRootSignature of every other program command sig in a given
    // ID3D12WorkListSignature
    ID3D12RootSignature* pGlobalRootSignature;

    // Local root signature: authored either inline via _INLINE_ROOT_PARAMETER /
    // _INLINE_STATIC_SAMPLER args in pArgumentDescs above (implicit-LRS path; PCS
    // synthesizes the LRS and auto-injects it as a state-object subobject covering
    // its associated shaders), OR via a standard D3D12_LOCAL_ROOT_SIGNATURE state-
    // object subobject + D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION (explicit-LRS path).
    // No PCS field for either path. See Local root signatures section.

    // List validation (optional; 0 = no record validator). See GPU Timeline Validation Hooks.
    UINT RecordValidationProgramTableIndex;
} D3D12_PROGRAM_COMMAND_SIGNATURE_DESC;
```

| Member | Description |
|---|---|
| `NumArgumentDescs` / `pArgumentDescs` | Array describing the associated programs' argument layout. Creation checks the [secondary-record order when the graphics trigger is secondary-sourced](#dispatch-trigger-position), each source's [instrumentation pairs and packing](#multiple-operations), and the [combined packed-size limit](#record-argument-footprint-limit). Each entry is a [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc). |
| `SecondaryRecordStrideInBytes` | Byte stride of each secondary record under a primary record selecting this program command sig. Its minimum size is derived from secondary-sourced arg sizes with alignment and final 8-byte rounding. The explicit stride lets the implementation walk secondary lists without re-deriving. A hybrid PCS requires a nonzero, 8-byte-aligned stride at least as large as that minimum packed size. A fully-inline PCS requires `0`. [`CreateProgramCommandSignature`](#createprogramcommandsignature) rejects violations. |
| `pGlobalRootSignature` | Optional. Required when the program command signature has any arg with a `RootParameterIndex` and `Binding == _GLOBAL_ROOT_SIGNATURE`, or when any associated shader has a global root signature in scope. Otherwise, it may be null. When non-null, must match the `pGlobalRootSignature` of every other program command sig held by the same [`ID3D12WorkListSignature`](#id3d12worklistsignature) per [Uniformity constraints](#uniformity-constraints-across-program-command-signatures). Args declared in `pArgumentDescs` with a `RootParameterIndex` and `Binding == _GLOBAL_ROOT_SIGNATURE` update root-parameter slots in this root signature. There is no inline global root signature path on the program command signature: the global root signature is shared across program command signatures, so defining it inline per program command signature would be redundant. Apps pass the same `ID3D12RootSignature*` to every program command signature in the work list signature through this field. |
| `RecordValidationProgramTableIndex` | (Tier 2 only, with 0 required at Tier 1) Optional. If non-zero, identifies the slot in the bound [validation program table](#validation-program-table) of the [secondary list validator](#validation-hook-areas) the implementation invokes for each primary record selecting this program command signature. `0` disables this validation area for this program command signature. Must be `0` for a *raytracing-class* program command signature with no `SOURCE_SECONDARY_RECORD` args. See [rule 27](#compatibility-and-validation) for the rationale and enforcement point. Raytracing-class records carry no `ProgramTableIndex`, so the work list signature's single program command signature supplies this index, per [Uniformity constraints](#uniformity-constraints-across-program-command-signatures). [`CreateWorkListSignature`](#createworklistsignature) enforces that a raytracing-class signature has exactly one. The validator's dispatch grid is declared by a [`_FIXED_DISPATCH`](#_fixed_dispatch) arg on the validator's own program command signature, not here. See [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks). |

Used by:

- [CreateProgramCommandSignature](#createprogramcommandsignature) - `pDesc` parameter

---

##### D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC

Describes a single argument in a [program command signature](#createprogramcommandsignature)'s arg list. See [Argument layouts and the signature object](#argument-layouts-and-the-signature-objects) for the conceptual overview and [Supported argument types](#supported-argument-types) for the type enum.

```c++
typedef struct D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC
{
    D3D12_INDIRECT_ARGUMENT_TYPE    Type;       // shared enum with ExecuteIndirect
    D3D12_INDIRECT_ARGUMENT_SOURCE  Source;     // where the arg's bytes come from
    D3D12_INDIRECT_ARGUMENT_BINDING Binding;    // which root sig the arg targets
    union {
        // ... existing per-arg-type payload structs ...

        // Progress/timing instrumentation payloads.
        struct {
            D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER Trigger;
        } WriteBufferImmediate;
        struct {
            D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER Trigger;
        } TimestampQuery;
    };
} D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC;
```

| Member | Description |
|---|---|
| `Type` | Argument kind. Uses the `D3D12_INDIRECT_ARGUMENT_TYPE` enum shared with `ExecuteIndirect`. See [Supported argument types](#supported-argument-types). |
| `Source` | Where this arg's value comes from. `_PRIMARY_RECORD` / `_SECONDARY_RECORD` for arg types that read from a record; `_SYSTEM` for arg types the implementation synthesizes at invocation time; `_PROGRAM_TABLE_RECORD` for [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) args whose DWORD sub-range is sourced from the program-table record's LRA tail (fixed per program-table record); `_STATIC` for [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) and [`_FIXED_DISPATCH`](#_fixed_dispatch) args (value fixed on the arg with no per-execution byte payload). See [`D3D12_INDIRECT_ARGUMENT_SOURCE`](#d3d12_indirect_argument_source). |
| `Binding` | Which root signature this arg targets. `_GLOBAL_ROOT_SIGNATURE` updates a slot in the program command signature's `pGlobalRootSignature`. `_LOCAL_ROOT_SIGNATURE` (**graphics-class and compute-class only**, with raytracing-class program command signatures rejected under [validation rule 21](#compatibility-and-validation)) updates a slot in the applicable local root signature, declared either inline via [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) / [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) args on the same program command signature or as a `D3D12_LOCAL_ROOT_SIGNATURE` state-object subobject associated with the program command signature's shaders (see [Local root signatures](#local-root-signatures)). `_NOT_APPLICABLE` means the arg has no root-signature target. [Rule 25(h)](#compatibility-and-validation) gives the required value for each arg type, and creation rejects any other value. The dispatch-trigger args (`_DRAW`, `_DRAW_INDEXED`, `_DISPATCH`, `_DISPATCH_MESH`, `_DISPATCH_RAYS_DIMENSIONS`, `_FIXED_DISPATCH`), the IA bindings (`_VERTEX_BUFFER_VIEW`, `_INDEX_BUFFER_VIEW`), and immediate-write and timestamp operation args use `_NOT_APPLICABLE`. The instrumentation args also take no part in root-parameter binding or uniformity checks. `_INLINE_ROOT_PARAMETER` and `_INLINE_STATIC_SAMPLER` use `_LOCAL_ROOT_SIGNATURE`. The [validator pointer types](#system-generated-validator-pointer-arg-types) (`_DISPATCH_LIST_HEADER_POINTER`, `_PROGRAM_TABLE_POINTER`, `_PRIMARY_LIST_POINTER`, `_PRIMARY_RECORD_POINTER`, `_SECONDARY_LIST_POINTER`, `_SECONDARY_RECORD_POINTER`, `_LIST_SCOPE_INSTRUMENTATION_POINTER`) use `_GLOBAL_ROOT_SIGNATURE`. The other root-binding arg types (`_CONSTANT`, `_CONSTANT_BUFFER_VIEW`, `_SHADER_RESOURCE_VIEW`, `_UNORDERED_ACCESS_VIEW`, `_DESCRIPTOR_TABLE`, `_INCREMENTING_CONSTANT`) use either root signature. See [`D3D12_INDIRECT_ARGUMENT_BINDING`](#d3d12_indirect_argument_binding). |

Used by:

- [D3D12_PROGRAM_COMMAND_SIGNATURE_DESC](#d3d12_program_command_signature_desc) - `pArgumentDescs` member

---

##### D3D12_INDIRECT_ARGUMENT_SOURCE

```c++
typedef enum D3D12_INDIRECT_ARGUMENT_SOURCE
{
    D3D12_INDIRECT_ARGUMENT_SOURCE_PRIMARY_RECORD   = 1,   // per-primary-record bytes;
                                                           // shared across every execution
                                                           // under that primary record
    D3D12_INDIRECT_ARGUMENT_SOURCE_SECONDARY_RECORD = 2,   // per-execution bytes in the
                                                           // secondary list
    D3D12_INDIRECT_ARGUMENT_SOURCE_SYSTEM           = 3,   // value is system-supplied;
                                                           // no per-execution record bytes
                                                           // are read for this arg
    D3D12_INDIRECT_ARGUMENT_SOURCE_PROGRAM_TABLE_RECORD   = 4,   // bytes from per-program
                                                           // record (LRA tail in the program-
                                                           // table slot); valid only on
                                                           // _INLINE_ROOT_PARAMETER with
                                                           // Binding = _LOCAL_ROOT_SIGNATURE
                                                           // when the slot has no per-execution
                                                           // override
    D3D12_INDIRECT_ARGUMENT_SOURCE_STATIC           = 5,   // no per-execution byte payload; the value is
                                                           // fixed on the arg. Valid on _INLINE_STATIC_SAMPLER
                                                           // (baked static sampler) and _FIXED_DISPATCH
                                                           // (fixed dispatch grid).
} D3D12_INDIRECT_ARGUMENT_SOURCE;
```

| Value | Description |
|---|---|
| `_PRIMARY_RECORD` | The arg's bytes are sourced from the primary record (an entry of the primary list immediately following the [dispatch input header](#dispatch-input-layout)). One copy per primary record, shared across every execution that primary record drives. |
| `_SECONDARY_RECORD` | The arg's bytes are sourced from the secondary record (the per-execution entry of the secondary list the primary record points at). One copy per execution. |
| `_SYSTEM` | The arg's value is synthesized by the implementation at invocation time. No record bytes are read for this arg. Required for arg types whose value is system-supplied (e.g. [`_INCREMENTING_CONSTANT`](#_incrementing_constant), [validator pointer arg types](#system-generated-validator-pointer-arg-types)). |
| `_PROGRAM_TABLE_RECORD` | The arg's bytes are sourced from the program-table record's LRA storage (LRA tail bytes in the program-table slot). One copy per program-table record, shared by every execution that selects that record. Valid only on [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) args with `Binding == _LOCAL_ROOT_SIGNATURE`. The arg's `DestOffsetIn32BitValues` / `Num32BitValuesToSet` DWORD sub-range of a constants slot (or a whole non-constants slot) comes from the program-table record's LRA bytes set when populating the program table. Composable with per-execution sources at other sub-ranges of the same constants slot. See [Local root signatures](#local-root-signatures). |
| `_STATIC` | No per-execution byte payload at all: the value is fixed on the arg at program command signature creation. Required on [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) args (the static sampler is baked into the synthesized local root signature) and on [`_FIXED_DISPATCH`](#_fixed_dispatch) args (the thread-group counts are declared on the arg). |

`SOURCE_PRIMARY_RECORD` stores a shared binding, such as a per-material root constant or CBV, once per primary record rather than in every secondary record. If no argument is `SOURCE_SECONDARY_RECORD`, only the primary record is used. See [Primary record layout](#primary-record-layout).

`SOURCE_SYSTEM` is the source for arg types whose value the implementation synthesizes at invocation time (e.g., [`_INCREMENTING_CONSTANT`](#_incrementing_constant), and the [validation pointer arg types](#gpu-timeline-validation-hooks)). No bytes for the arg are read from the primary or secondary record. Arg types that require `SOURCE_SYSTEM` will say so in their per-arg-type definition. Using a different source on such an arg is rejected at [`CreateProgramCommandSignature`](#createprogramcommandsignature). Arg types that allow record-sourced data must not use `SOURCE_SYSTEM`.

Used by:

- [D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC](#d3d12_program_command_signature_argument_desc) - `Source` member

---

##### D3D12_INDIRECT_ARGUMENT_BINDING

```c++
typedef enum D3D12_INDIRECT_ARGUMENT_BINDING
{
    D3D12_INDIRECT_ARGUMENT_BINDING_NOT_APPLICABLE        = 0,
    D3D12_INDIRECT_ARGUMENT_BINDING_GLOBAL_ROOT_SIGNATURE = 1,   // arg updates a
                                                                 // slot in the program command
                                                                 // signature's pGlobalRootSignature
    D3D12_INDIRECT_ARGUMENT_BINDING_LOCAL_ROOT_SIGNATURE  = 2,   // arg updates a slot in the
                                                                 // applicable local root signature
                                                                 // (declared inline on the PCS
                                                                 // via _INLINE_* args, or via
                                                                 // D3D12_LOCAL_ROOT_SIGNATURE
                                                                 // state-object subobject +
                                                                 // association). Graphics-class
                                                                 // and compute-class only.
} D3D12_INDIRECT_ARGUMENT_BINDING;
```

| Value | Description |
|---|---|
| `_NOT_APPLICABLE` | No root-signature target. Required for dispatch-trigger, IA-binding, immediate-write, and timestamp operation arguments. Invalid for arguments that require a root-signature binding. |
| `_GLOBAL_ROOT_SIGNATURE` | The arg's `RootParameterIndex` indexes into the program command signature's `pGlobalRootSignature`, updating one of its slots for this invocation. Matches the `ExecuteIndirect` convention. |
| `_LOCAL_ROOT_SIGNATURE` | The arg's `RootParameterIndex` indexes into the program's applicable local root signature, updating one of its slots for this invocation. The per-record value takes the place of a program-table default. The program-table LRA tail holds no bytes for the overridden slot or DWORD range. Graphics-class and compute-class only. Raytracing-class signatures cannot use this binding (RT shaders' local root signature values come from shader-table records with no per-invocation override path, as described in [Local root arguments in raytracing-class signatures](#local-root-arguments-in-raytracing-class-signatures) and rule 21). |

Selects which root signature a [`D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC`](#d3d12_program_command_signature_argument_desc)'s `RootParameterIndex` is interpreted against, the program command signature's global root signature or the per-program local root signature. Arguments that require a root-signature binding must select it explicitly. `_NOT_APPLICABLE` is rejected for them at [`CreateProgramCommandSignature`](#createprogramcommandsignature). Arguments with no root-signature target must use `_NOT_APPLICABLE`, and any other value is rejected there too ([rule 25(h)](#compatibility-and-validation)).

`LOCAL_ROOT_SIGNATURE` is useful when the per-record indirect args want to update bindings that vary per program rather than across all programs in a list. Examples: a per-material descriptor table or root constant that the local root signature already declares as part of the program-specific binding shape. Without `LOCAL_ROOT_SIGNATURE`, the same effect requires either parking those args on the global root signature (forcing them on every program in the list) or storing them as static bytes in the program-table slot (no per-execution variation).

> **Tier note.** `LOCAL_ROOT_SIGNATURE` overriding via per-record args uses infrastructure beyond plain local root signature support, especially for graphics-class on HW that tracks global-root-table values in dedicated state. This binding option is available at Tier 1. Apps that only use `GLOBAL_ROOT_SIGNATURE` update global binding state without local root argument overrides.

Used by:

- [D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC](#d3d12_program_command_signature_argument_desc) - `Binding` member

---

### CreateWorkListSignature

```c++
interface ID3D12WorkListSignature : ID3D12DeviceChild { };

HRESULT ID3D12DeviceN::CreateWorkListSignature(
    _In_  const D3D12_WORK_LIST_SIGNATURE_DESC* pDesc,
          REFIID                                riid,
    _Out_ void**                                ppSignature
);
```

A **work list signature** is the per-list container for one or more [program command signatures](#createprogramcommandsignature) plus a `SubobjectMask` that selects which state-object subobjects may vary across the associated programs. Creation checks [secondary-list shape consistency](#secondary-list-shape) across the contained PCSes and rejects [validator-only pointer arguments at record enrollment](#pointer-argument-validation-stages). The driver sees the full set of per-PSO arg layouts at signature creation time and can infer their common shape. It also sees the per-PSO arg layouts at state-object association time, enabling compile-time specialization.

See [Work List Signature](#work-list-signature) for the conceptual overview.

---

#### CreateWorkListSignature Structures

---

##### D3D12_WORK_LIST_SIGNATURE_DESC

Desc input to [`CreateWorkListSignature`](#createworklistsignature).

```c++
typedef struct D3D12_WORK_LIST_SIGNATURE_DESC
{
    // Per-PSO command signatures
    UINT NumProgramCommandSignatures;
    ID3D12ProgramCommandSignature* const* pProgramCommandSignatures;

    // Subobject variation mask (compile-time HW spec input)
    D3D12_PIPELINE_STATE_SUBOBJECT_MASK SubobjectMask;

    // List validation (optional; 0 = no validator). See GPU Timeline Validation Hooks.
    UINT ListValidationProgramTableIndex;

    D3D12_WORK_LIST_SIGNATURE_FLAGS Flags;
} D3D12_WORK_LIST_SIGNATURE_DESC;
```

| Member | Description |
|---|---|
| `NumProgramCommandSignatures` / `pProgramCommandSignatures` | The set of [`ID3D12ProgramCommandSignature`](#createprogramcommandsignature)s this signature contains. Every program command sig must reference the same `pGlobalRootSignature`. The runtime sources the shared global root signature from `pProgramCommandSignatures[0]->pGlobalRootSignature` and validates that every other program command sig uses the same one. Each generic program eligible to appear in this signature's program table is associated with exactly one of these program command sigs at state-object creation time. Raytracing-class signatures differ: they contain exactly one program command signature, use no program table, and constrain only the raytracing shaders a dispatch actually invokes, which must carry that association (see [Raytracing pipeline programs](#raytracing-pipeline-programs)). |
| `SubobjectMask` | Standard state-object subobject variation mask narrowing the set of state-object subobjects used by associated generic programs. See [Subobject variation mask](#subobject-variation-mask). |
| `ListValidationProgramTableIndex` | (Tier 2 only, with 0 required at Tier 1) Optional. If non-zero, identifies the slot in the bound [validation program table](#validation-program-table) of the [primary list validator](#validation-hook-areas) the implementation invokes once per dispatch list (before any record processing) for every dispatch list whose selected work list signature is this one. The primary list validator covers both header-level checks and primary-list-level checks in a single dispatch. The validator's dispatch grid is declared by a [`_FIXED_DISPATCH`](#_fixed_dispatch) arg on the validator's own program command signature, not here. `0` disables this validation area for this work list signature. See [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks). |
| `Flags` | Selects which list operation types are allowed and whether empty records are observed. These [controls](#d3d12_work_list_signature_flags) are fixed at creation. `_NONE` disables list operations and skips empty-record observations. It leaves declared nonempty record operations enabled. |

> **Strides and table size are per-call**, not per-signature. The primary-record stride travels with each [`DispatchList`](#dispatchlist) call in [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input). The program-table per-slot stride and slot count travel with each [`SetProgram`](#setprogram) bind in [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding) (for non-raytracing signatures). See [Raytracing pipeline programs](#raytracing-pipeline-programs) for why raytracing-class signatures do not use a program table. Apps can grow or shrink the program table or change the primary-record / per-slot strides between calls without recreating the signature, the same way raytracing apps can resize a shader table without rebuilding the RTPSO.

Used by:

- [CreateWorkListSignature](#createworklistsignature) - `pDesc` parameter

---

##### D3D12_WORK_LIST_SIGNATURE_FLAGS

```c++
typedef enum D3D12_WORK_LIST_SIGNATURE_FLAGS
{
    D3D12_WORK_LIST_SIGNATURE_FLAG_NONE                               = 0x0,
    D3D12_WORK_LIST_SIGNATURE_FLAG_ENABLE_LIST_WRITE_BUFFER_IMMEDIATE = 0x1,
    D3D12_WORK_LIST_SIGNATURE_FLAG_ENABLE_LIST_TIMESTAMP_QUERY        = 0x2,
    D3D12_WORK_LIST_SIGNATURE_FLAG_ENABLE_EMPTY_RECORD_INSTRUMENTATION = 0x4,
} D3D12_WORK_LIST_SIGNATURE_FLAGS;
DEFINE_ENUM_FLAG_OPERATORS(D3D12_WORK_LIST_SIGNATURE_FLAGS);
```

These flags are specified in [`CreateWorkListSignature`](#createworklistsignature). The driver receives them at creation. They enable list operation types and optionally observations of empty records. They do not declare record operations: the PCSes do that. Each list, including a continuation, uses its selected signature's flags. Creation rejects unrecognized bits.

| Flag | Description |
|---|---|
| `_NONE` | The list-operation count and pointer are ignored. Empty-record operations are skipped. Nonempty record operations remain enabled. |
| `_ENABLE_LIST_WRITE_BUFFER_IMMEDIATE` | Enables list progress markers. `BEGIN` needs no wait. `END` needs the [current header's wait flag](#list-end-availability). Both tiers use this rule. |
| `_ENABLE_LIST_TIMESTAMP_QUERY` | Enables list timestamps, using the [`SetProgram` query binding](#d3d12_work_list_timestamp_query_binding). `BEGIN` needs no wait. `END` needs the current header's wait flag. Both tiers use this rule. A null binding still skips timestamp payloads and slot accesses, not enabled entries' structural checks. |
| `_ENABLE_EMPTY_RECORD_INSTRUMENTATION` | Enables declared progress and timestamp operations on [empty records](#empty-record-scopes), including zero-child primary batches. Adds no secondary executions and changes no list-type opt-in, even on an empty list. |

A list can omit list operations by supplying a zero operation count and pointer. [Instrumentation scope](#instrumentation-scope) defines which array fields are read and which are ignored.

---

### CreateWorkListSignatureArray

> Tier 2 only.

`CreateWorkListSignatureArray` creates an [`ID3D12WorkListSignatureArray`](#id3d12worklistsignaturearray) carrying an array of one or more signatures. The array path enables per-list signature selection via [`SignatureIndex`](#signature-selection) (Tier 2 multi-signature dispatch) and is also the entry point for attaching [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks) (a debug-layer Tier 2 mechanism whose binding field lives only on [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1)). Apps that don't need either capability should bind a single signature directly via [`SetProgram`](#binding-via-setprogram) with `D3D12_PROGRAM_TYPE_WORK_LIST`. No array object is needed.

```c++
HRESULT ID3D12DeviceN::CreateWorkListSignatureArray(
    _In_  const D3D12_WORK_LIST_SIGNATURE_ARRAY_DESC* pDesc,
    REFIID                                            riid,
    _Out_ void**                                      ppSignatureArray
);
```

The implementation can do per-signature-set work once when the array is created, such as precomputation, uniformity validation, or building a signature-selection dispatch table, and reuse it across every [`SetProgram`](#setprogram) binding and every [`DispatchList1`](#dispatchlist1) call against the array.

---

#### CreateWorkListSignatureArray Structures

---

##### D3D12_WORK_LIST_SIGNATURE_ARRAY_DESC

Desc input to [`CreateWorkListSignatureArray`](#createworklistsignaturearray).

```c++
typedef struct D3D12_WORK_LIST_SIGNATURE_ARRAY_DESC
{
    UINT                            NumSignatures;
    ID3D12WorkListSignature*const*  pSignatures;
} D3D12_WORK_LIST_SIGNATURE_ARRAY_DESC;
```

| Member | Description |
|---|---|
| `NumSignatures` | Number of entries in `pSignatures`. Must be >= 1. The single-signature direct-bind path ([`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc)) is the simpler choice for `NumSignatures == 1` and is what apps typically use. `NumSignatures == 1` here is also legitimate, for example when the debug layer transparently rewraps a single-signature app binding into the array path to attach a [`ValidationProgramTable`](#gpu-timeline-validation-hooks) for the chain's continuation lists. |
| `pSignatures` | Array of [`ID3D12WorkListSignature*`](#work-list-signature). Each `D3D12_DISPATCH_LIST_INPUT1::SignatureIndex` selects one of these by index. The signatures must satisfy the [Uniformity constraints across signatures](#uniformity-constraints-across-program-command-signatures). The same `ID3D12WorkListSignature` pointer may appear at multiple slots. This is the intended way to pair one signature with different per-slot bindings, such as different program tables or, for raytracing-class signatures, different shader-table bindings (subject to [validation rule 20](#compatibility-and-validation)), and select among them per list via `SignatureIndex`. From the [`SetProgram`](#setprogram) perspective, each slot is an independent `(signature, per-slot binding)` tuple. |

Used by:

- [CreateWorkListSignatureArray](#createworklistsignaturearray) - `pDesc` parameter

---

## Command list methods

During recording on `ID3D12GraphicsCommandListN`, [`SetProgram`](#setprogram) binds a signature or signature array. [`DispatchList`](#dispatchlist) and [`DispatchList1`](#dispatchlist1) record the dispatch with its input pointer and, for Tier 2's `DispatchList1`, the graphics-list cap.

---

### SetProgram

The standard D3D12 `ID3D12GraphicsCommandList::SetProgram` method, called with a [`D3D12_PROGRAM_TYPE`](#d3d12_program_type) of [`_WORK_LIST`](#d3d12_program_type) (with a [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) payload) or [`_WORK_LIST1`](#d3d12_program_type) (with a [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1) payload, Tier 2 only), binds either a single work list signature or a signature array. The signature (or array) remains bound until `SetProgram` or `SetPipelineState` is called with a different program. See [Binding via SetProgram](#binding-via-setprogram) for the conceptual overview, including the bind-vs-dispatch-method compatibility matrix.

---

#### SetProgram Structures

---

##### D3D12_PROGRAM_TYPE

```c++
typedef enum D3D12_PROGRAM_TYPE
{
    D3D12_PROGRAM_TYPE_GENERIC_PIPELINE          = 1,
    D3D12_PROGRAM_TYPE_RAYTRACING_PIPELINE       = 4,
    D3D12_PROGRAM_TYPE_WORK_GRAPH                = 5,
    D3D12_PROGRAM_TYPE_WORK_LIST           = 7,   // bind one signature + its tagged binding
                                                  // (program table OR raytracing); Tier 1+
    D3D12_PROGRAM_TYPE_WORK_LIST1          = 8,   // bind a signature array + per-signature
                                                  // tagged bindings + optional validation
                                                  // program table; Tier 2 only
} D3D12_PROGRAM_TYPE;
```

`_GENERIC_PIPELINE`, `_RAYTRACING_PIPELINE`, and `_WORK_GRAPH` name other program kinds. `_WORK_LIST` and `_WORK_LIST1` select these Work Lists bind paths:

| Value | Description |
|---|---|
| `_WORK_LIST` | Direct-bind path. Pairs with a [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) that carries one [`ID3D12WorkListSignature*`](#id3d12worklistsignature) plus its single tagged [`D3D12_WORK_LIST_BINDING`](#d3d12_work_list_binding) (program-table or raytracing). Available on Tier 1+. |
| `_WORK_LIST1` | Array-bind path. Pairs with a [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1) that carries an [`ID3D12WorkListSignatureArray*`](#id3d12worklistsignaturearray) plus a parallel `pBindings[]` of tagged bindings and an optional `ValidationProgramTable` for [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks). Tier 2 only. |

Used by:

- [SetProgram](#setprogram) - `Type` member of `D3D12_SET_PROGRAM_DESC`

---

##### D3D12_WORK_LIST_BINDING_TYPE

```c++
typedef enum D3D12_WORK_LIST_BINDING_TYPE
{
    D3D12_WORK_LIST_BINDING_TYPE_PROGRAM_TABLE = 0,  // non-RT signatures: program table holds program identifiers
    D3D12_WORK_LIST_BINDING_TYPE_RAYTRACING    = 1,  // RT signatures: RTPSO + shader tables bound directly
} D3D12_WORK_LIST_BINDING_TYPE;
```

| Value | Description |
|---|---|
| `_PROGRAM_TABLE` | The bound signature is graphics-class or compute-class. The binding's `ProgramTable` union member is read. The implementation looks up program identifiers in the program table at dispatch time. |
| `_RAYTRACING` | The bound signature is raytracing-class. The binding's `pRaytracing` union member is read. The implementation dispatches against the bound RTPSO + its four shader tables. No program table is read. |

Discriminator for the per-signature [`D3D12_WORK_LIST_BINDING`](#d3d12_work_list_binding) payload. The value must match the executable class of the signature it pairs with: a `PROGRAM_TABLE` binding pairs with a graphics-class or compute-class signature. A `RAYTRACING` binding pairs with a raytracing-class signature. A mismatch is invalid. The debug layer reports it at [`SetProgram`](#setprogram).

Used by:

- [D3D12_WORK_LIST_BINDING](#d3d12_work_list_binding) - `Type` member

---

##### D3D12_DISPATCH_RAYS_DIMENSIONS

```c++
typedef struct D3D12_DISPATCH_RAYS_DIMENSIONS
{
    UINT Width;
    UINT Height;
    UINT Depth;
} D3D12_DISPATCH_RAYS_DIMENSIONS;   // 12 bytes
```

The per-execution payload for the [`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) dispatch-trigger argument in a Work Lists raytracing-class program command signature. Matches the dimensions fields at the tail of the standard `D3D12_DISPATCH_RAYS_DESC` (the shader-table fields are bound separately via [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) at [`SetProgram`](#setprogram) time, so they do not appear per-record).

| Member | Description |
|---|---|
| `Width` / `Height` / `Depth` | Ray dispatch grid dimensions for this invocation, identical in meaning to the same fields on `D3D12_DISPATCH_RAYS_DESC`. |

Used by:

- [`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) - per-execution payload for the dispatch-trigger argument in raytracing-class program command signatures

---

##### D3D12_WORK_LIST_RAYTRACING_BINDING

```c++
typedef struct D3D12_WORK_LIST_RAYTRACING_BINDING
{
    ID3D12StateObject*                          pRaytracingStateObject;
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE             RayGenerationShaderRecord;
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE  MissShaderTable;
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE  HitGroupTable;
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE  CallableShaderTable;
} D3D12_WORK_LIST_RAYTRACING_BINDING;
```

Describes the RTPSO + shader-table bundle the command list will dispatch against for a raytracing-class signature. Bound at command-list level via [`SetProgram`](#setprogram), persists across continuations, and may be substituted by a consumer (debug layer, profiler) transparently to the producer shader. The shader-table fields have the same shape (and same semantics) as the corresponding fields on the standard `D3D12_DISPATCH_RAYS_DESC`. Only the grid dimensions (`Width` / `Height` / `Depth`) are not part of this binding, those are per-execution and supplied by the [`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) arg's payload.

| Member | Description |
|---|---|
| `pRaytracingStateObject` | The raytracing pipeline state object whose shaders are dispatched per-record. Must be `D3D12_STATE_OBJECT_TYPE_RAYTRACING_PIPELINE`. Any other type is invalid and the debug layer reports it at [`SetProgram`](#setprogram), as for `Binding.Type` in [rule 17](#compatibility-and-validation). Every raytracing shader the dispatch actually invokes must use either no global root signature or the shared `pGlobalRootSignature` of the program command signatures used together in this [`DispatchList`](#dispatchlist) call. Other shaders in the same RTPSO are unconstrained. The core runtime cannot check this at [`SetProgram`](#setprogram), since which shaders a dispatch invokes is knowable only as it executes. A violation is undefined behavior, diagnosable only by GPU-based validation. See [validation rule 19](#compatibility-and-validation). When one `SetProgram` carries multiple raytracing-class bindings, each entry may reference a different RTPSO and shader-table set. `SignatureIndex` selects the work list signature and paired binding together. See [validation rule 20](#compatibility-and-validation). |
| `RayGenerationShaderRecord` / `MissShaderTable` / `HitGroupTable` / `CallableShaderTable` | Shader tables in the standard raytracing shader-table format. Same address-range and stride semantics as the corresponding fields on `D3D12_DISPATCH_RAYS_DESC`. Memory must be accessible as a shader resource for the duration of the binding. |

Contents (RTPSO pointer and shader-table addresses/strides) must not be mutated from when [`SetProgram`](#setprogram) executes on the GPU until every referencing [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1) chain completes. See [Resource States and Synchronization](#resource-states-and-synchronization) and Compatibility and Validation rule 18.

Used by:

- [D3D12_WORK_LIST_BINDING](#d3d12_work_list_binding) - `pRaytracing` union member (when `Type == RAYTRACING`)

---

##### D3D12_WORK_LIST_BINDING

```c++
typedef struct D3D12_WORK_LIST_BINDING
{
    D3D12_WORK_LIST_BINDING_TYPE Type;
    union {
        D3D12_WORK_LIST_PROGRAM_TABLE_BINDING            ProgramTable;  // when Type == PROGRAM_TABLE
        const D3D12_WORK_LIST_RAYTRACING_BINDING*        pRaytracing;   // when Type == RAYTRACING
    };
} D3D12_WORK_LIST_BINDING;
```

| Member | Description |
|---|---|
| `Type` | A [`D3D12_WORK_LIST_BINDING_TYPE`](#d3d12_work_list_binding_type) discriminator selecting which union member is consumed. Must match the executable class of the signature this binding pairs with (graphics or compute → `PROGRAM_TABLE`; raytracing → `RAYTRACING`). A mismatch is invalid and the debug layer reports it at [`SetProgram`](#setprogram). |
| `ProgramTable` | When `Type == _PROGRAM_TABLE`, the by-value [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding) carrying the program table's physical byte range, per-slot stride, and logical slot count. |
| `pRaytracing` | When `Type == _RAYTRACING`, non-null pointer to a [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) carrying the RTPSO pointer and the four shader-table ranges. The descriptor pointer must remain valid for the duration of the synchronous [`SetProgram`](#setprogram) call. The implementation consumes or copies the descriptor there. The referenced RTPSO and GPU resources retain their separately documented execution-lifetime requirements. |

Tagged per-signature binding. `Type` selects the consumed union member, as described above.

[`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) carries one `D3D12_WORK_LIST_BINDING`. [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1) carries `pBindings[]` parallel to the signatures. Each entry's `Type` must match its signature's class.

Used by:

- [D3D12_SET_WORK_LIST_DESC](#d3d12_set_work_list_desc) - `Binding` member
- [D3D12_SET_WORK_LIST_DESC1](#d3d12_set_work_list_desc1) - `pBindings[]` member (one per signature in the array)

---

##### D3D12_WORK_LIST_PROGRAM_TABLE_BINDING

```c++
typedef struct D3D12_WORK_LIST_PROGRAM_TABLE_BINDING
{
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE       Table;        // physical byte range + per-slot stride
    UINT                                             SlotCount;    // logical valid-index count
} D3D12_WORK_LIST_PROGRAM_TABLE_BINDING;
```

Describes a single program-table binding the command list will dispatch against. The program table is bound at command-list level via [`SetProgram`](#setprogram) so the binding persists across continuations and so a consumer (debug layer, profiler, etc.) can substitute the program table transparently to the producer shader.

| Member | Description |
|---|---|
| `Table` | Physical program-table buffer range and per-slot stride. `Table.StartAddress` must be 8-byte aligned. `Table.StrideInBytes` must be `0` or at least `sizeof(D3D12_PROGRAM_IDENTIFIER) = 32` (and at most [`D3D12_PROGRAM_TABLE_MAX_BYTE_STRIDE`](#d3d12_program_table_max_byte_stride)), and a multiple of 8 bytes when non-zero. A `0` stride is the broadcast form: every logical index resolves to the single record at `Table.StartAddress`. For a non-zero stride, `Table.SizeInBytes` must be at least `SlotCount * Table.StrideInBytes`. For a zero stride, `Table.SizeInBytes` must hold the single broadcast record (one program identifier plus that program's program-table-record LRA). Extra trailing bytes are allowed. The application populates this shader-resource-accessible range with records (see [Populating the program table](#populating-the-program-table)). Contents must remain immutable from when [`SetProgram`](#setprogram) executes on the GPU until every referencing dispatch chain completes. |
| `SlotCount` | Logical valid-index count, independent of the physical `Table.SizeInBytes`. Every primary record's `ProgramTableIndex` must be in `[0, SlotCount)`. Keeping this separate is necessary for stride-0 broadcast, where many logical indices resolve to one physical record. Apps can change this between `SetProgram` binds without recreating the signature. |

Used by:

- [D3D12_WORK_LIST_BINDING](#d3d12_work_list_binding) - `ProgramTable` union member (when `Type == PROGRAM_TABLE`)
- [D3D12_SET_WORK_LIST_DESC1](#d3d12_set_work_list_desc1) - `ValidationProgramTable` member

---

##### D3D12_WORK_LIST_TIMESTAMP_QUERY_BINDING

```c++
typedef struct D3D12_WORK_LIST_TIMESTAMP_QUERY_BINDING
{
    ID3D12QueryHeap* pQueryHeap; // non-null when the binding is supplied
    UINT             StartIndex;
    UINT             Count;
} D3D12_WORK_LIST_TIMESTAMP_QUERY_BINDING;
```

This optional binding, supplied through either Work Lists [`SetProgram`](#setprogram) description, selects the heap and range for timestamp results.

| Member | Description |
|---|---|
| `pQueryHeap` | Non-null timestamp heap compatible with the command-list type. |
| `StartIndex` | First heap slot in the bound range. An operation's `QueryIndex` is relative to this slot. |
| `Count` | Number of bound slots. An executing operation requires `QueryIndex < Count`. A zero count is permitted but provides no valid index. |

`SetProgram` checks that the range fits the heap without overflow, as specified by [rule 31](#compatibility-and-validation). Passing a null **binding pointer** clears the binding. Passing this structure with a null **heap** is invalid. Binding a range does not initialize its slots. See [Timestamp query binding and resolution](#timestamp-query-binding-and-resolution) for initialization, lifetime, and reuse.

---

##### D3D12_SET_WORK_LIST_DESC

```c++
typedef struct D3D12_SET_WORK_LIST_DESC
{
    ID3D12WorkListSignature* pSignature;
    D3D12_WORK_LIST_BINDING  Binding;  // tagged: program table OR raytracing, must match pSignature's class
    const D3D12_WORK_LIST_TIMESTAMP_QUERY_BINDING* pTimestampQueryBinding; // optional
} D3D12_SET_WORK_LIST_DESC;
```

Tier 1+ single-signature SetProgram payload. Carries the precreated signature plus a single tagged binding whose contents (and `Type` discriminator) depend on the signature's executable class. No validation-hook field appears here. The [`ValidationProgramTable`](#gpu-timeline-validation-hooks) binding lives on [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1) only (see [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks) for why).

| Member | Description |
|---|---|
| `pSignature` | The [`ID3D12WorkListSignature`](#work-list-signature) this command list will dispatch against. The signature is static and precreated, with a lifetime independent of the per-call `Binding`. |
| `Binding` | The [tagged binding](#d3d12_work_list_binding) for this signature. `Binding.Type` must match `pSignature`'s executable class: `_PROGRAM_TABLE` for graphics-class and compute-class signatures (the union's `ProgramTable` member is consumed) and `_RAYTRACING` for raytracing-class signatures (the union's `pRaytracing` member is consumed). A mismatch is invalid. The debug layer reports it at [`SetProgram`](#setprogram). The binding persists across continuations and may be substituted by a consumer (debug layer, profiler) transparently to the producer shader. |
| `pTimestampQueryBinding` | Optional [heap and range for timestamps](#d3d12_work_list_timestamp_query_binding), copied during recording. Null clears the binding and skips timestamp payloads and slot accesses, not immediate writes or enabled list entries' structural checks. See [rule 31](#compatibility-and-validation). |

Used by:

- [SetProgram](#setprogram) - `WorkList` union member of `D3D12_SET_PROGRAM_DESC`

---

##### D3D12_SET_WORK_LIST_DESC1

> Tier 2 only.

Payload for [`SetProgram`](#setprogram) when binding a signature array, when using [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks), or both. See [Signature Selection](#signature-selection) for the conceptual overview.

```c++
typedef struct D3D12_SET_WORK_LIST_DESC1
{
    ID3D12WorkListSignatureArray*         pSignatureArray;

    // Per-signature tagged bindings, parallel to pSignatureArray->pSignatures[]:
    // pBindings[i].Type must match the executable class of pSignatures[i] (the
    // signature and binding for index i are selected together by
    // D3D12_DISPATCH_LIST_INPUT1::SignatureIndex). NumBindings must equal
    // pSignatureArray->NumSignatures.
    UINT                                  NumBindings;
    const D3D12_WORK_LIST_BINDING*        pBindings;
    const D3D12_WORK_LIST_TIMESTAMP_QUERY_BINDING* pTimestampQueryBinding; // optional, shared across signatures

    // List validation table (optional; ProgramTable == 0 means no validation).
    // Shared across all signatures in the array. See GPU Timeline Validation Hooks.
    D3D12_WORK_LIST_PROGRAM_TABLE_BINDING ValidationProgramTable;

    // Signature-selection validation (optional; 0 = no validator). Runs before
    // SignatureIndex selects a signature. See GPU Timeline Validation Hooks.
    UINT                                  SignatureSelectionValidationProgramTableIndex;
} D3D12_SET_WORK_LIST_DESC1;
```

| Member | Description |
|---|---|
| `pSignatureArray` | The [`ID3D12WorkListSignatureArray`](#createworklistsignaturearray) to bind. Each `D3D12_DISPATCH_LIST_INPUT1::SignatureIndex` indexes into this array and, in parallel, into `pBindings[]`. Apps that need one signature paired with several different bindings put the same signature pointer at more than one slot in the array passed to [`CreateWorkListSignatureArray`](#createworklistsignaturearray), and give each of those slots its own `pBindings[]` entry. A continuation chain uses this to swap program tables between phases, or, for raytracing-class, to swap the RTPSO and shader tables while keeping the one program command signature that signature carries. A signature array of size 1 is allowed. The array form is also the way to attach a `ValidationProgramTable` to a single-signature Tier 2 setup. |
| `NumBindings` / `pBindings` | Per-signature [tagged bindings](#d3d12_work_list_binding), parallel to `pSignatureArray->pSignatures[]`. Must satisfy `NumBindings == pSignatureArray->NumSignatures`, and `pBindings[i].Type` must match the executable class of `pSignatureArray->pSignatures[i]` (a non-RT signature pairs with a `PROGRAM_TABLE` binding and an RT signature pairs with a `RAYTRACING` binding). Bindings persist across continuations. Apps that need the same binding paired with multiple different signatures may simply repeat the same binding values at multiple slots. Each array slot may pair a different one-PCS raytracing work list signature with a different RTPSO and shader-table binding. The binding itself carries no program command signature. That comes from the parallel `pSignatureArray->pSignatures[i]` slot (see [validation rule 20](#compatibility-and-validation)). |
| `pTimestampQueryBinding` | Optional [heap and range for timestamps](#d3d12_work_list_timestamp_query_binding), shared across signatures and continuations and copied during recording. Null clears the binding and skips timestamp payloads and slot accesses, not immediate writes or enabled list entries' structural checks. See [rule 31](#compatibility-and-validation). |
| `ValidationProgramTable` | Optional [validation program table binding](#d3d12_work_list_program_table_binding). `ValidationProgramTable.Table.StartAddress == 0` means no validation, in which case `Table.StrideInBytes` and `SlotCount` must also be 0. When non-null, every non-zero validation index field on every signature in the array (and on every program command signature referenced by any signature in the array), plus the `SignatureSelectionValidationProgramTableIndex` on this struct, is interpreted against this table. Slot `0` is reserved as the "no validator" sentinel. See [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks). |
| `SignatureSelectionValidationProgramTableIndex` | (Tier 2 only.) Optional. `0` disables this validator. If non-zero, the slot in the bound `ValidationProgramTable` of the [signature-selection validator](#validation-hook-areas), dispatched once per dispatch list before `SignatureIndex` selects a signature, to range-check `SignatureIndex` against `NumBindings` and neutralize a bad list (clamp the index to `0`, zero `NumPrimaryRecords`). Interpreted against `ValidationProgramTable` and ignored when that table is null. See [GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks). |

Used by:

- [SetProgram](#setprogram) - `WorkList1` union member of `D3D12_SET_PROGRAM_DESC`

---

### DispatchList

`DispatchList` is a command list method that executes one primary list across one or more programs. The CPU-side descriptor supplies the GPU input header address and a bound on primary records. Actual counts and records are read from GPU memory at execution time. [`DispatchList1`](#tier-2-dispatch-features) is the Tier 2 dispatch entry point. It adds support for multi-signature dispatch and GPU-driven continuation chains.

```c++
void ID3D12GraphicsCommandList::DispatchList(
    _In_ const D3D12_DISPATCH_LIST_DESC* pDesc
);
```

| Parameter | Description |
|---|---|
| `pDesc` | Required CPU pointer to a [`D3D12_DISPATCH_LIST_DESC`](#d3d12_dispatch_list_desc). The descriptor is copied during command recording and need only remain valid for this API call. |

The command list must have a single [work list signature](#work-list-signature) bound directly via [`SetProgram`](#setprogram) with [`D3D12_PROGRAM_TYPE_WORK_LIST`](#d3d12_program_type) before calling `DispatchList`. Its executable class is known at command-list recording time and `MaxPrimaryRecords` bounds that list for whichever class the signature uses. The global root signature on the bound signature applies to every record. Array bindings require [`DispatchList1`](#dispatchlist1). See [Compatibility of bind type with dispatch method](#compatibility-of-bind-type-with-dispatch-method).

---

#### DispatchList Structures

---

##### D3D12_DISPATCH_LIST_DESC

```c++
typedef struct D3D12_DISPATCH_LIST_DESC
{
    D3D12_GPU_VIRTUAL_ADDRESS DispatchListInput;
    UINT                      MaxPrimaryRecords;
} D3D12_DISPATCH_LIST_DESC;
```

CPU-side call descriptor for [`DispatchList`](#dispatchlist). Its values are copied during command recording. It is not part of the GPU input layout or an HLSL payload.

| Member | Description |
|---|---|
| `DispatchListInput` | GPU virtual address of a [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input) header, not of this CPU descriptor. Must be 8-byte aligned. The buffer requires [shader-resource access plus any access required by application shaders](#resource-states-and-synchronization). |
| `MaxPrimaryRecords` | Upper bound on the single list's `NumPrimaryRecords`, for the executable class of the directly bound work list signature. `0` permits an empty list. See [Primary-record limits](#primary-record-limits). |

Used by:

- [DispatchList](#dispatchlist) - `pDesc` parameter

---

##### D3D12_DISPATCH_LIST_INPUT

```c++
typedef struct D3D12_DISPATCH_LIST_INPUT
{
    UINT                       NumPrimaryRecords;
    UINT                       PrimaryRecordStrideInBytes;
    D3D12_DISPATCH_LIST_FLAGS  Flags;
    UINT                       NumListScopeInstrumentationOperations;
    D3D12_GPU_VIRTUAL_ADDRESS  ListScopeInstrumentationOperations;
    // Primary records immediately follow this fixed header at byte 24.
} D3D12_DISPATCH_LIST_INPUT;    // 24 bytes; GPU address must be 8-byte aligned
```

GPU-side fixed header for [`DispatchList`](#dispatchlist), followed immediately by its primary-record array as defined in [Dispatch input layout](#dispatch-input-layout). This struct definition shown from `d3d12.h` can be copied to HLSL with the following definitions. Shader byte-buffer loads and stores use the same field offsets:

```c++
typedef uint32_t UINT;
typedef uint32_t D3D12_DISPATCH_LIST_FLAGS;
typedef uint64_t UINT64;
typedef uint64_t D3D12_GPU_VIRTUAL_ADDRESS;
```

| Member | Description |
|---|---|
| `NumPrimaryRecords` | Number of primary records immediately following the header, subject to the [primary-record limits](#primary-record-limits). Read from GPU memory at `DispatchList` time. `0` is legal: the list executes no records, with the empty-list storage and stride rules in [Dispatch input layout](#dispatch-input-layout). In a Tier 2 continuation chain this includes a list in the middle of the chain, which continues into the next list if it sets [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) with a non-null `NextDispatchList` (this use of the shared flag and the pointer are restricted to [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1)). The Tier 2 [signature-selection validator](#validation-hook-areas) depends on `0` being legal, since it neutralizes a list it rejects by zeroing this field alone. Neutralizing a list that way suppresses its records but not its continuation: a list rejected for an out-of-range `SignatureIndex` still follows its `NextDispatchList`, authored by the same producer, which is part of why that producer code is [correctness-critical](#dispatch-list-continuations). |
| `PrimaryRecordStrideInBytes` | 32-bit byte stride between [primary records](#primary-record-layout) in the trailing array. When `NumPrimaryRecords > 0`, the stride must be 8-byte aligned and fit the worst-case primary record across every program command signature this dispatch will reference (primary-record header + inline primary-sourced tail + trailing pad). The array's address is derived from the header address, not stored in this field. Its memory has the same shader-resource access requirements as the header. See [Dispatch input layout](#dispatch-input-layout) for the wide address/range arithmetic and zero-count rules. |
| `Flags` | A bitwise OR of shared [`D3D12_DISPATCH_LIST_FLAGS`](#d3d12_dispatch_list_flags) values controlling per-list options. The valid mask is `0xD`. Continuation is invalid on this input path. |
| `NumListScopeInstrumentationOperations` | Number of entries in the list-operation array. Ignored if neither list type is enabled by the [signature flags](#d3d12_work_list_signature_flags). Otherwise, `0` opts this list out. |
| `ListScopeInstrumentationOperations` | Address of the complete [`D3D12_WORK_LIST_INSTRUMENTATION_OPERATION`](#instrumentation-structures) array. Ignored if neither list type is enabled. Otherwise, a zero count requires zero, and a nonzero count requires an 8-byte-aligned address backing all `NumListScopeInstrumentationOperations` entries. |

A list can omit list operations enabled by its signature by supplying a zero count and pointer, whether its header is produced on the CPU or GPU. An empty primary list does not itself disable list operations.

> The SetProgram-bound tagged binding (either a program-table binding's GPU VA / per-slot stride / slot count, or a raytracing binding's RTPSO + shader tables) is bound at command-list level via [`SetProgram`](#setprogram) and persists across continuations. See [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) (Tier 1+, single signature + single binding, direct-bind path) and [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1) (Tier 2, signature array + parallel bindings keyed by `SignatureIndex`).

> Multi-signature dispatch (selecting a signature per list) and continuation chains (a list reading the next list's address from GPU memory) are [Tier 2 additions](#tier-2-dispatch-features). The additional per-list fields they need live on [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1).

> A single-program dispatch is just `NumPrimaryRecords == 1`. There is no separate single-input flavor. The struct is named `D3D12_DISPATCH_LIST_INPUT` (singular) because it describes a single list.

Used by:

- [D3D12_DISPATCH_LIST_DESC](#d3d12_dispatch_list_desc) - `DispatchListInput` member

---

##### D3D12_DISPATCH_LIST_FLAGS

One shared per-list flags enum, used by both `D3D12_DISPATCH_LIST_INPUT::Flags` and `D3D12_DISPATCH_LIST_INPUT1::Flags`.

```c++
typedef enum D3D12_DISPATCH_LIST_FLAGS
{
    D3D12_DISPATCH_LIST_FLAG_NONE                                  = 0x0,
    D3D12_DISPATCH_LIST_FLAG_ALLOW_OUT_OF_ORDER_GRAPHICS           = 0x1,
    D3D12_DISPATCH_LIST_FLAG_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION = 0x2,
    D3D12_DISPATCH_LIST_FLAG_END_WITH_WAIT_FOR_COMPLETION          = 0x4,
    D3D12_DISPATCH_LIST_FLAG_END_WITH_MEMORY_FLUSH                 = 0x8,
} D3D12_DISPATCH_LIST_FLAGS;
DEFINE_ENUM_FLAG_OPERATORS(D3D12_DISPATCH_LIST_FLAGS);
```

Both dispatch paths support the common `_ALLOW_OUT_OF_ORDER_GRAPHICS` (`0x1`), `_END_WITH_WAIT_FOR_COMPLETION` (`0x4`), and `_END_WITH_MEMORY_FLUSH` (`0x8`) controls with identical semantics. Continuation (`0x2`) is legal only for `DispatchList1`. Tier 1's header wait enables [list `END`](#list-end-availability) under the same prerequisite as Tier 2. No implicit wait is inserted.

`_NONE` requests none of these controls. The valid-bit mask is `0xD` for `DispatchList` and `0xF` for `DispatchList1`: setting the continuation bit on `DispatchList`, even on a Tier 2 device, or any unrecognized bit on either path is invalid GPU input reported by GPU-based validation. A shared enum does not add a continuation pointer or continuation support to the Tier 1 input. See [rule 35](#compatibility-and-validation).

When normal ordering does not already supply the required edge, dependencies on ordinary commands outside a `DispatchList` or `DispatchList1` call use appropriately scoped command-list barriers: before the call when preceding ordinary work must complete before the head list consumes its inputs, and after the call when later work depends on the complete dispatch, including all continuations. The per-list header wait covers the current list and all earlier lists in the same call. It does not order ordinary commands before or after the call. It remains required in the current header to enable list `END`, and an external barrier does not satisfy that requirement.

| Flag | Description |
|---|---|
| `_ALLOW_OUT_OF_ORDER_GRAPHICS` | Permits the implementation to launch and retire graphics-class records (`DRAW`, `DRAW_INDEXED`, `DISPATCH_MESH`) out of primary-list order and out of per-program record order. Apps that need rasterization order across the records of a list (e.g. for blending or stencil correctness) must leave this flag clear. Compute-class (`_DISPATCH`, `_FIXED_DISPATCH`) and raytracing-class (`_DISPATCH_RAYS_DIMENSIONS`) records are never guaranteed to be launched or retired in primary-list order, with or without this flag. Leaving the flag clear also carries a cost at a list boundary: the list lands after work already in flight, and the implementation may retire that work first, so the boundary may serialize. Setting it gives that up in both directions. See [Execution Order and State Scoping](#execution-order-and-state-scoping), and the note below on ordering across a list boundary. |
| `_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION` | Valid only on `DispatchList1`, not `DispatchList`. The GPU reads `NextDispatchList` and, if non-null, starts another list at that GPU header address under the original call's recorded bounds. See [Dispatch List Continuations](#dispatch-list-continuations) for read-timing semantics. |
| `_END_WITH_WAIT_FOR_COMPLETION` | Establishes a completion boundary at the end of this list. The before-scope includes this list and all earlier lists in the same dispatch call, in logical continuation order, including earlier lists that did not set the flag. It excludes ordinary commands recorded before the call. If they must complete before the head list consumes its inputs, use an appropriately scoped command-list barrier before the call. Scope follows command-list and continuation order, not whether work happened to start executing early. The flag transitions no access and flushes nothing. See `_END_WITH_MEMORY_FLUSH` for publication of shader writes. On `DispatchList1`, subsequent continuation work in this call cannot begin before this boundary. Reading `NextDispatchList`, the successor's header and trailing primary records, and its instrumentation inputs is deferred until the wait and any requested `_END_WITH_MEMORY_FLUSH` have completed, as defined in [Next-list pointer semantics](#next-list-pointer-semantics). The boundary still applies when continuation is disabled or `NextDispatchList` is null, and to the sole list of `DispatchList`. It makes that list's enabled [list `END`](#list-end-availability) operations available under the existing observation rules. It does not order ordinary commands recorded after `DispatchList` or `DispatchList1`. Use an appropriately scoped command-list barrier after the call for a later dependency on the complete dispatch. Record ordering does not substitute for a required continuation wait or a shader-data dependency. |
| `_END_WITH_MEMORY_FLUSH` | Makes the covered shader UAV writes visible at the end of this list, including writes still held in caches that later work would not otherwise see. Visibility only: it does not order a consumer after those writes or hold subsequent work back. A list whose shaders produce input for a continuation sets `_END_WITH_WAIT_FOR_COMPLETION` whether publication uses this flush or globally coherent shader writes. See [rule 13](#compatibility-and-validation) and [Next-list pointer semantics](#next-list-pointer-semantics). A consumer recorded after `DispatchList` or `DispatchList1` still requires appropriate command-list synchronization. Neither header flag supplies that ordering. This visibility applies across the whole command list rather than only this list's shaders. In barrier terms this is the *access* half, over shader UAV writes (`D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`). The precise access scope is tracked in [Open Issues](#open-issues). [Rasterizer-ordered view](RasterOrderViews.md#semantics) writes are included too, since those are UAV writes as well. `D3D12_BARRIER_ACCESS_RENDER_TARGET` and `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_WRITE` are **not** covered, and do not need to be. Later lists draw into the same bound targets, blending and depth/stencil testing against earlier output. When the next list is an in-order graphics-class list, it lands after work already in flight and its results follow those of every earlier graphics record, including records not yet launched, so those results stay coherent across lists as they do across draws. What output-merger results need at a list boundary is *ordering*, not visibility, and the next list provides it whenever it is an in-order graphics-class list (see [Execution Order and State Scoping](#execution-order-and-state-scoping)). Independent of `_END_WITH_WAIT_FOR_COMPLETION`: the flush supplies publication and the wait supplies the list completion boundary and continuation ordering. Setting both makes the covered writes visible before subsequent continuation work can read them. It does not create an execution dependency to ordinary commands after the call. Flush alone does not authorize list `END` instrumentation. |

> **Scope: the in-order guarantee covers records and the executions they drive, not what happens inside an execution.** A list without this flag runs its records in order, and where a record has secondary records, those run in order too. The guarantee follows the order the records are walked. It stops at the execution: one execution is one `DRAW`, one `DRAW_INDEXED`, or one `DispatchMesh`, and this flag does not change what happens inside it. The same holds for [rasterizer-ordered views](RasterOrderViews.md#semantics), whose ordering guarantee covers overlapping pixel shader invocations generated by a single draw, and so by a single execution. Whether *setting* the flag should additionally relax rasterization order within an execution is an [open issue](#open-issues).

> **Mesh and amplification shaders inside an execution.** Thread group ordering within a `DispatchMesh` is defined by [MeshShader.md's Rasterization order](MeshShader.md#rasterization-order), and this flag does not reach it. That ordering is already only partial when an amplification shader is present, since the child mesh shader thread groups produced by a single amplification shader thread group may retire rasterized output in any order. So an in-order list implies no change to existing mesh and amplification shader semantics.

> **Graphics retirement ordering across a list boundary.** Without an explicit wait or barrier, the graphics-ordering behavior at a boundary is decided by `_ALLOW_OUT_OF_ORDER_GRAPHICS` on the *next* list, not the one it follows. The implementation need not remember the previous list's graphics-ordering bit. This does not override an earlier list's explicit wait.

> A graphics-class list that does not set `_ALLOW_OUT_OF_ORDER_GRAPHICS` retires its records in order among themselves, and lands after work already in flight. Its rasterization and output-merger results follow those of every earlier graphics record, including records of an earlier list in the call that have not launched yet. An implementation may retire that outstanding work first, whatever produced it and whatever flags it carried. A list that does set `_ALLOW_OUT_OF_ORDER_GRAPHICS` may instead overtake work still in flight, and may itself still be in flight when what follows begins.

> The four transitions, each following from that rule:
>
> - **Ordered list followed by an ordered list.** The new list lands after the earlier list's records, so rasterization and output-merger results stay in submission order across the boundary. This is the back-to-back case, and it needs no wait/flush flags on either list.
> - **Ordered list followed by an unordered list.** The new list may begin launching and retiring before the earlier list's records have retired, so results may interleave. The earlier list being ordered does not hold it back: the second list's flag is what decides.
> - **Unordered list followed by an ordered list.** The new list lands after all outstanding work, the earlier list's included, and the implementation may retire that work first even though the earlier list never asked to be ordered. Again the second list's flag decides.
> - **Unordered list followed by an unordered list.** Neither is contained, and nothing is ordered across the boundary.
>
> Longer chains need no separate rule, since each boundary is decided by the list starting at it. Ordered, then unordered, then ordered gives a third list that lands after everything outstanding from both of the first two, while those two remain unordered with respect to each other.
>
> Ordinary graphics commands recorded after [`DispatchList`](#dispatchlist) or [`DispatchList1`](#dispatchlist1) retain the normal ordered-graphics and output-merger behavior at the call boundary. This behavior is separate from the header wait and does not order shader-data dependencies. A list that produces work for a later continuation sets `_END_WITH_WAIT_FOR_COMPLETION` on that list. Other dependencies on ordinary commands after the call use an appropriately scoped command-list barrier when normal ordering does not already supply the edge.

> What does not carry is ordering for shader data dependencies. Launch order can run ahead of earlier work's retirement, so a UAV write may complete after a consumer shader has read that memory, regardless of graphics retirement order. Within a continuation chain, the producing list's wait holds later continuation work until the current and all earlier lists in the call have retired. A shader-data consumer recorded after the call instead requires an appropriately scoped command-list barrier. The relevant publication and resource-state requirements apply in either case. A list whose shaders produce the next list's input is a continuation dependency (see [rule 13](#compatibility-and-validation) and [Next-list pointer semantics](#next-list-pointer-semantics)).

> Only [`_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) is restricted to the [Tier 2 dispatch path](#tier-2-dispatch-features). The shared wait and flush controls are available on both paths.

Used by:

- [D3D12_DISPATCH_LIST_INPUT](#d3d12_dispatch_list_input) - `Flags` member
- [D3D12_DISPATCH_LIST_INPUT1](#d3d12_dispatch_list_input1) - `Flags` member

---

##### Primary record headers

Each entry of the primary list immediately following the [dispatch input header](#dispatch-input-layout) is a **primary record**. For non-raytracing-class signatures, a primary record carries the program-table index, optionally a pointer to a secondary list, and optionally inline primary-sourced argument bytes. For raytracing-class signatures, the RTPSO is bound at [`SetProgram`](#setprogram) time so the program-table-index field is absent. The work list signature's executable class and [secondary-list shape](#secondary-list-shape) determine the fixed header for every primary record. The selected PCS determines the inline payload.

| Signature class | Secondary-list shape | Primary record struct |
|---|---|---|
| Graphics / Compute | Fully inline | [`D3D12_WORK_LIST_INLINE_PRIMARY_RECORD`](#d3d12_work_list_inline_primary_record) |
| Graphics / Compute | Hybrid | [`D3D12_WORK_LIST_PRIMARY_RECORD`](#d3d12_work_list_primary_record) |
| Raytracing | Fully inline | [`D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD`](#d3d12_work_list_inline_raytracing_record) |
| Raytracing | Hybrid | [`D3D12_WORK_LIST_RAYTRACING_RECORD`](#d3d12_work_list_raytracing_record) |

For each layout, the inline arg payload (when present) follows the fixed header in memory, packed in `pArgumentDescs` order. The total size of each primary record (header plus any inline tail plus trailing pad) is `PrimaryRecordStrideInBytes`.

Used by:

- [D3D12_DISPATCH_LIST_INPUT](#d3d12_dispatch_list_input) / [D3D12_DISPATCH_LIST_INPUT1](#d3d12_dispatch_list_input1) - trailing primary-record array (element type)

---

##### D3D12_WORK_LIST_PRIMARY_RECORD

Header used when the signature is [hybrid](#secondary-list-shape), with at least one non-instrumentation `SOURCE_SECONDARY_RECORD` arg.

```c++
typedef struct D3D12_WORK_LIST_PRIMARY_RECORD
{
    UINT                      ProgramTableIndex;
    UINT                      NumSecondaryRecords;
    D3D12_GPU_VIRTUAL_ADDRESS SecondaryRecords;     // stride = signature's
                                                    // SecondaryRecordStrideInBytes
    // Followed in memory by inline primary-sourced arg payload (variable size),
    // packed per the signature's SOURCE_PRIMARY_RECORD args in pArgumentDescs order.
    // Padded so total primary record size == PrimaryRecordStrideInBytes.
} D3D12_WORK_LIST_PRIMARY_RECORD;
```

| Member | Description |
|---|---|
| `ProgramTableIndex` | Index into the program table identifying which program to use for the executions this primary record drives. Must be a valid index within the bound program table's `SlotCount` (from [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding) at [`SetProgram`](#setprogram) time). |
| `NumSecondaryRecords` | Number of entries in the secondary list. Each secondary record drives one execution with the program selected by `ProgramTableIndex`. |
| `SecondaryRecords` | GPU virtual address of the secondary list, an array of `NumSecondaryRecords` secondary records, each `SecondaryRecordStrideInBytes` bytes (from the signature). The address must be 8-byte aligned. The buffer requires [shader-resource access plus any access required by application shaders](#resource-states-and-synchronization). |

Multiple primary records may reference the same `ProgramTableIndex`. This allows batching of executions with the same program from different contiguous secondary-list buffers.

Used by:

- [D3D12_DISPATCH_LIST_INPUT](#d3d12_dispatch_list_input) / [D3D12_DISPATCH_LIST_INPUT1](#d3d12_dispatch_list_input1) - trailing primary-record array (hybrid-signature element type)

---

##### D3D12_WORK_LIST_INLINE_PRIMARY_RECORD

Header used when no signature arg is `SOURCE_SECONDARY_RECORD` (no secondary list).

```c++
typedef struct D3D12_WORK_LIST_INLINE_PRIMARY_RECORD
{
    UINT ProgramTableIndex;
    // Followed in memory by inline arg payload (variable size),
    // packed per every signature arg in pArgumentDescs order.
    // Padded so total primary record size == PrimaryRecordStrideInBytes.
} D3D12_WORK_LIST_INLINE_PRIMARY_RECORD;
```

| Member | Description |
|---|---|
| `ProgramTableIndex` | Index into the program table identifying which program to use for the single execution this primary record drives. Must be a valid index within the bound program table's `SlotCount` (from [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING`](#d3d12_work_list_program_table_binding) at [`SetProgram`](#setprogram) time). |

Each primary record drives exactly one execution. `NumSecondaryRecords` and `SecondaryRecords` are absent: with no secondary list there is nothing to count or point at, and there is no "batch", one primary record, one execution.

Used by:

- [D3D12_DISPATCH_LIST_INPUT](#d3d12_dispatch_list_input) / [D3D12_DISPATCH_LIST_INPUT1](#d3d12_dispatch_list_input1) - trailing primary-record array (fully-inline-signature element type)

---

##### D3D12_WORK_LIST_RAYTRACING_RECORD

Header used when a raytracing-class signature is [hybrid](#secondary-list-shape), with at least one non-instrumentation `SOURCE_SECONDARY_RECORD` arg. Mirrors [`D3D12_WORK_LIST_PRIMARY_RECORD`](#d3d12_work_list_primary_record) with the `ProgramTableIndex` field dropped. Raytracing-class signatures bind their RTPSO and shader tables via [`D3D12_WORK_LIST_RAYTRACING_BINDING`](#d3d12_work_list_raytracing_binding) at [`SetProgram`](#setprogram) time. There is no program table for raytracing.

```c++
typedef struct D3D12_WORK_LIST_RAYTRACING_RECORD
{
    UINT                      NumSecondaryRecords;
    UINT                      ReservedPadding;      // must be 0; aligns the GPUVA field below
    D3D12_GPU_VIRTUAL_ADDRESS SecondaryRecords;     // stride = signature's
                                                    // SecondaryRecordStrideInBytes
    // Followed in memory by inline primary-sourced arg payload (variable size),
    // packed per the signature's SOURCE_PRIMARY_RECORD args in pArgumentDescs order.
    // Padded so total primary record size == PrimaryRecordStrideInBytes.
} D3D12_WORK_LIST_RAYTRACING_RECORD;
```

| Member | Description |
|---|---|
| `NumSecondaryRecords` | Number of entries in the secondary list. Each secondary record drives one ray-dispatch execution against the bound RTPSO + shader tables. |
| `SecondaryRecords` | GPU virtual address of the secondary list, an array of `NumSecondaryRecords` secondary records, each `SecondaryRecordStrideInBytes` bytes (from the signature). The address must be 8-byte aligned. The buffer requires [shader-resource access plus any access required by application shaders](#resource-states-and-synchronization). |

For a raytracing-class signature with a single `_DISPATCH_RAYS_DIMENSIONS` arg whose `Source` is `SECONDARY_RECORD`, each secondary record is a [`D3D12_DISPATCH_RAYS_DIMENSIONS`](#d3d12_dispatch_rays_dimensions) value (12 bytes). The same primary record can drive many ray dispatches with varying grid dimensions, batched under one entry in the primary list.

Used by:

- [D3D12_DISPATCH_LIST_INPUT](#d3d12_dispatch_list_input) / [D3D12_DISPATCH_LIST_INPUT1](#d3d12_dispatch_list_input1) - trailing primary-record array (raytracing-class hybrid-signature element type)

---

##### D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD

**This type is shown only to illustrate that a raytracing-class fully-inline record has no header.** When a raytracing-class signature has no `SOURCE_SECONDARY_RECORD` args (no secondary list), the record mirrors [`D3D12_WORK_LIST_INLINE_PRIMARY_RECORD`](#d3d12_work_list_inline_primary_record) with the `ProgramTableIndex` field dropped (the RTPSO is bound at [`SetProgram`](#setprogram) time, so there is no program-table index to carry): each primary record is just the inline arg payload, starting at byte 0.

> **Not a real struct.** `D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD` is not defined in the D3D12 headers. It is named here only to mark this degenerate case, a raytracing-class fully-inline record with no per-record header.

```c++
typedef struct D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD
{
    // empty - no per-record header
} D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD;
```

For a raytracing-class signature with a single `_DISPATCH_RAYS_DIMENSIONS` arg whose `Source` is `PRIMARY_RECORD`, each primary record is a [`D3D12_DISPATCH_RAYS_DIMENSIONS`](#d3d12_dispatch_rays_dimensions) value (12 bytes). This is the most compact ray-dispatch list shape: each primary list entry is one ray dispatch with `Width` / `Height` / `Depth` directly in the record.

Each primary record drives exactly one execution. `NumSecondaryRecords` and `SecondaryRecords` are absent: with no secondary list there is nothing to count or point at.

Used by:

- [D3D12_DISPATCH_LIST_INPUT](#d3d12_dispatch_list_input) / [D3D12_DISPATCH_LIST_INPUT1](#d3d12_dispatch_list_input1) - trailing primary-record array (raytracing-class fully-inline-signature element type)

---

##### Instrumentation structures

These structures describe whole-list observations. The dispatch input addresses an array of complete entries. The [work list signature flags](#d3d12_work_list_signature_flags) determine which entry types are enabled. The array is independent of record operations.

Both `DispatchList` and `DispatchList1` use this format. Both support list `BEGIN`. List `END` needs the [current header's wait flag](#list-end-availability). [Progress and Timing Instrumentation](#progress-and-timing-instrumentation) defines the observation points.

```c++
typedef enum D3D12_WORK_LIST_INSTRUMENTATION_TYPE
{
    D3D12_WORK_LIST_INSTRUMENTATION_TYPE_WRITE_BUFFER_IMMEDIATE = 0,
    D3D12_WORK_LIST_INSTRUMENTATION_TYPE_TIMESTAMP_QUERY        = 1,
} D3D12_WORK_LIST_INSTRUMENTATION_TYPE;

typedef struct D3D12_WORK_LIST_INSTRUMENTATION_WRITE_BUFFER_IMMEDIATE_PARAMETERS
{
    D3D12_GPU_VIRTUAL_ADDRESS Dest;
    UINT32                    Value;
    D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER Trigger;
} D3D12_WORK_LIST_INSTRUMENTATION_WRITE_BUFFER_IMMEDIATE_PARAMETERS;

typedef struct D3D12_WORK_LIST_INSTRUMENTATION_TIMESTAMP_QUERY_PARAMETERS
{
    UINT QueryIndex;
    D3D12_WORK_LIST_INSTRUMENTATION_TRIGGER Trigger;
} D3D12_WORK_LIST_INSTRUMENTATION_TIMESTAMP_QUERY_PARAMETERS;

typedef struct D3D12_WORK_LIST_INSTRUMENTATION_OPERATION
{
    D3D12_WORK_LIST_INSTRUMENTATION_TYPE Type;
    union
    {
        D3D12_WORK_LIST_INSTRUMENTATION_WRITE_BUFFER_IMMEDIATE_PARAMETERS WriteBufferImmediate;
        D3D12_WORK_LIST_INSTRUMENTATION_TIMESTAMP_QUERY_PARAMETERS TimestampQuery;
    };
} D3D12_WORK_LIST_INSTRUMENTATION_OPERATION; // 24 bytes, 8-byte alignment
```

Each **list entry** is 24 bytes with 8-byte alignment. It carries its own `Type`, which selects the union member and that member's `Trigger`. The immediate-write parameters occupy 16 bytes. The timestamp parameters occupy 8 bytes.

Record instrumentation has a different layout. A [record payload](#_write_buffer_immediate) uses the separate `*_PARAMETER` type and stores neither `Type` nor `Trigger`. The PCS already declares them.

| Field | Byte offset | Size |
|---|---|---|
| `Type` | 0 | 4 |
| Ignored alignment padding | 4 | 4 |
| `WriteBufferImmediate.Dest` / `TimestampQuery.QueryIndex` | 8 | 8 / 4 |
| `TimestampQuery.Trigger` | 12 | 4 |
| `WriteBufferImmediate.Value` | 16 | 4 |
| `WriteBufferImmediate.Trigger` | 20 | 4 |

For timestamp entries, bytes 16 through 23 are ignored. Padding and unused bytes need not be zero. Fields must be read in the [defined order](#instrumentation-scope). `Type` is validated first. Disabled types are skipped, and an enabled type's trigger is validated before its payload is accessed. The current header's wait is required for list `END`, not for record `END`.

GPU producers can use the following HLSL helpers. Each is one complete 24-byte, 8-byte-aligned list entry with the offsets above. Neither is a compact record payload. The same enablement and `END` rules apply:

```hlsl
struct D3D12_WORK_LIST_INSTRUMENTATION_WRITE_BUFFER_IMMEDIATE_OPERATION
{
    uint     Type;
    uint     IgnoredPadding;
    uint64_t Dest;
    uint     Value;
    uint     Trigger;
};

struct D3D12_WORK_LIST_INSTRUMENTATION_TIMESTAMP_QUERY_OPERATION
{
    uint     Type;
    uint     IgnoredPadding0;
    uint     QueryIndex;
    uint     Trigger;
    uint64_t IgnoredPadding1;
};
```

The first helper requires `Type == D3D12_WORK_LIST_INSTRUMENTATION_TYPE_WRITE_BUFFER_IMMEDIATE`. The second requires `Type == D3D12_WORK_LIST_INSTRUMENTATION_TYPE_TIMESTAMP_QUERY`. All `IgnoredPadding*` values are unconstrained. The timestamp helper reserves bytes 16 through 23 only to keep the common array stride.

The array may mix the two entry types in any order. [Pair uniqueness](#multiple-operations) still applies to enabled entries. The canonical packing order for record payloads does not apply to this array.

---

### DispatchList1

> Tier 2 only.

```c++
void ID3D12GraphicsCommandListN::DispatchList1(
    _In_ const D3D12_DISPATCH_LIST_DESC1* pDesc
);
```

| Parameter | Description |
|---|---|
| `pDesc` | Required CPU pointer to a [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1). The descriptor is copied during command recording and need only remain valid for this API call. Its maxima apply unchanged to the head list and all continuations. |

The command list must have a work list signature or signature array bound through one of the [compatible `SetProgram` bind paths](#compatibility-of-bind-type-with-dispatch-method). Each list uses the primary-record bound for its selected signature's executable class.

Mixing Tier 1 inputs ([`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input)) into a Tier 2 chain is invalid. See [Dispatch List Continuations](#dispatch-list-continuations) for chain semantics.

---

#### DispatchList1 Structures

---

##### D3D12_DISPATCH_LIST_DESC1

> Tier 2 only.

```c++
typedef struct D3D12_DISPATCH_LIST_DESC1
{
    D3D12_GPU_VIRTUAL_ADDRESS DispatchListInput;
    UINT                      MaxGraphicsPrimaryRecordsPerList;
    UINT                      MaxComputePrimaryRecordsPerList;
    UINT                      MaxRaytracingPrimaryRecordsPerList;
    UINT                      MaxGraphicsPrimaryLists;
} D3D12_DISPATCH_LIST_DESC1;
```

CPU-side call descriptor for [`DispatchList1`](#dispatchlist1). Its values are copied during command recording. It is not part of the GPU input layout or an HLSL payload. Each continuation follows another GPU header while retaining the original call's bounds.

| Member | Description |
|---|---|
| `DispatchListInput` | GPU virtual address of the first [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1) header. Must be 8-byte aligned, with the same resource-state requirements as [`D3D12_DISPATCH_LIST_DESC::DispatchListInput`](#d3d12_dispatch_list_desc). |
| `MaxGraphicsPrimaryRecordsPerList` | Upper bound on `NumPrimaryRecords` in each individual graphics-class list, including the head and any continuations. See [Primary-record limits](#primary-record-limits). |
| `MaxComputePrimaryRecordsPerList` | Upper bound on `NumPrimaryRecords` in each individual compute-class list, including the head and any continuations. See [Primary-record limits](#primary-record-limits). |
| `MaxRaytracingPrimaryRecordsPerList` | Upper bound on `NumPrimaryRecords` in each individual raytracing-class list, including the head and any continuations. See [Primary-record limits](#primary-record-limits). |
| `MaxGraphicsPrimaryLists` | Upper bound on the number of graphics-class lists in the complete chain, including empty graphics-class lists. See [MaxGraphicsPrimaryLists](#maxgraphicsprimarylists). |

For example, a chain with any number of compute lists of at most 8 primary records each, at most one graphics list of at most 3 primary records, and any number of raytracing lists of at most 2 primary records uses:

```c++
D3D12_DISPATCH_LIST_DESC1 dispatchDesc = {};
dispatchDesc.DispatchListInput                  = firstDispatchInputVA;
dispatchDesc.MaxGraphicsPrimaryRecordsPerList   = 3;
dispatchDesc.MaxComputePrimaryRecordsPerList    = 8;
dispatchDesc.MaxRaytracingPrimaryRecordsPerList = 2;
dispatchDesc.MaxGraphicsPrimaryLists            = 1;
cmdList->DispatchList1(&dispatchDesc);
```

Used by:

- [DispatchList1](#dispatchlist1) - `pDesc` parameter

---

##### D3D12_DISPATCH_LIST_INPUT1

> Tier 2 only.

```c++
typedef struct D3D12_DISPATCH_LIST_INPUT1
{
    UINT                       NumPrimaryRecords;
    UINT                       PrimaryRecordStrideInBytes;
    D3D12_DISPATCH_LIST_FLAGS  Flags;
    UINT                       SignatureIndex;   // selects both the signature and its paired
                                                 // binding (program table or raytracing) from
                                                 // the SetProgram-bound parallel arrays
    D3D12_GPU_VIRTUAL_ADDRESS  NextDispatchList; // GPU VA of another INPUT1 header, or 0
    UINT                       NumListScopeInstrumentationOperations;
    UINT                       ReservedPadding; // must be 0; aligns the GPU VA below
    D3D12_GPU_VIRTUAL_ADDRESS  ListScopeInstrumentationOperations;
    // Primary records immediately follow this fixed header at byte 40.
} D3D12_DISPATCH_LIST_INPUT1;    // 40 bytes; GPU address must be 8-byte aligned
```

GPU-side fixed header for [`DispatchList1`](#dispatchlist1), followed immediately by its primary-record array. [Dispatch input layout](#dispatch-input-layout) defines the shared count/stride/flags prefix, naturally aligned [`NextDispatchList`](#d3d12_dispatch_list_input1), and instrumentation fields. Copy this declaration to HLSL with the same aliases as [`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input), including its single `uint32_t` alias for `D3D12_DISPATCH_LIST_FLAGS`. No Tier 2 flags type is needed.

| Member | Description |
|---|---|
| `NumPrimaryRecords` | Same as [`D3D12_DISPATCH_LIST_INPUT::NumPrimaryRecords`](#d3d12_dispatch_list_input). |
| `PrimaryRecordStrideInBytes` | Same 32-bit stride and empty-list rules as [`D3D12_DISPATCH_LIST_INPUT::PrimaryRecordStrideInBytes`](#d3d12_dispatch_list_input). For a nonempty list the stride must fit the worst-case primary record across every program command signature reachable from the work list signature selected by [`SignatureIndex`](#signature-selection). |
| `Flags` | A bitwise OR of shared [`D3D12_DISPATCH_LIST_FLAGS`](#d3d12_dispatch_list_flags) values. The valid mask is `0xF`, including the continuation bit restricted to this input path. |
| `SignatureIndex` | Selects the signature (`pSignatureArray->pSignatures[SignatureIndex]`) and its paired [binding](#d3d12_work_list_binding) (`pBindings[SignatureIndex]`) from the bound [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1). Repeat a signature pointer or binding value in multiple slots to reuse it with different bindings or signatures across continuations. Must be 0 for a direct [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) bind, which supplies one signature and one binding. See [Signature Selection](#signature-selection). |
| `NextDispatchList` | GPU virtual address of another [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1), or 0 (no continuation). Must be 0 or 8-byte aligned. Ignored unless [`D3D12_DISPATCH_LIST_FLAG_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION`](#d3d12_dispatch_list_flags) is set in `Flags`. See [Dispatch List Continuations](#dispatch-list-continuations). |
| `NumListScopeInstrumentationOperations` | Number of entries in this list's operation array. Ignored if neither list type is enabled by the [flags](#d3d12_work_list_signature_flags) of the signature selected by `SignatureIndex`. Otherwise, `0` opts this list out. |
| `ReservedPadding` | Must be 0. Aligns `ListScopeInstrumentationOperations` to 8 bytes. |
| `ListScopeInstrumentationOperations` | Address of the complete [`D3D12_WORK_LIST_INSTRUMENTATION_OPERATION`](#instrumentation-structures) array. Ignored if neither list type is enabled. Otherwise, a zero count requires zero, and a nonzero count requires an 8-byte-aligned address backing all entries. Producer writes follow [rule 13](#compatibility-and-validation). |

A list can omit list operations enabled by its signature by supplying a zero count and pointer, whether its header is produced on the CPU or GPU. Each continuation supplies its own array. An empty primary list does not disable that array. `ReservedPadding` must still be zero.

Used by:

- [D3D12_DISPATCH_LIST_DESC1](#d3d12_dispatch_list_desc1) - `DispatchListInput` member

---

## Interfaces

---

### ID3D12ProgramCommandSignature

The per-PSO command-signature object created by [`CreateProgramCommandSignature`](#createprogramcommandsignature). Opaque to apps after creation. It carries the per-PSO indirect-argument layout, secondary record stride, optional shared global root signature, and (when the implicit local root signature path is used) a runtime-synthesized local root signature. Associated with one or more generic programs via the [Program command signature state-object subobject](#program-command-signature-state-object-subobject), and referenced inside an [`ID3D12WorkListSignature`](#id3d12worklistsignature) via `D3D12_WORK_LIST_SIGNATURE_DESC::pProgramCommandSignatures[]`. See [Work List Signature](#work-list-signature) for the conceptual overview of the two-level signature object model (work list signature + program command signatures) and [Local root signatures](#local-root-signatures) for the local root signature authoring options.

Derives from `ID3D12DeviceChild`. Methods:

```c++
interface ID3D12ProgramCommandSignature : ID3D12DeviceChild
{
    // Returns the LRS the PCS synthesized from its inline _INLINE_ROOT_PARAMETER /
    // _INLINE_STATIC_SAMPLER args (implicit-LRS path). Returns S_FALSE with *ppLocalRootSignature
    // set to nullptr when the PCS does not use the implicit-LRS path (i.e., LRS comes from a
    // state-object subobject + association, or the PCS has no LRS at all).
    //
    // Apps don't need to call this in the common case; the runtime feeds the synthesized
    // LRS into the state-object infra automatically. Provided as a convenience for apps
    // that want to inspect, reuse, or compare the synthesized LRS (e.g., for debugging,
    // migration from explicit-LRS, or sharing the LRS with another state object).
    //
    // The returned interface is AddRef'd (the caller owns the reference and must Release it).
    // Its lifetime is independent of the program command signature (it survives the PCS's
    // release), and repeated calls return the same underlying object (identity-stable).
    HRESULT GetSynthesizedLocalRootSignature(
        REFIID                              riid,
        _COM_Outptr_opt_ void**             ppLocalRootSignature
    );

    // Returns the immutable creation description retained by this PCS.
    // The returned pointer and all nested pointers remain valid while this PCS is alive.
    const D3D12_PROGRAM_COMMAND_SIGNATURE_DESC* GetDesc();
};
```

Used by:

- [CreateProgramCommandSignature](#createprogramcommandsignature)
- [D3D12_WORK_LIST_SIGNATURE_DESC](#d3d12_work_list_signature_desc) - `pProgramCommandSignatures` member
- [Program command signature state-object subobject](#program-command-signature-state-object-subobject) - `pProgramCommandSignature` member

---

### ID3D12WorkListSignature

The per-list signature object created by [`CreateWorkListSignature`](#createworklistsignature). Opaque to apps after creation. It references one or more [`ID3D12ProgramCommandSignature`](#id3d12programcommandsignature)s (the per-PSO arg layouts) plus a `SubobjectMask` that selects which state-object subobjects may vary across associated programs. Its [secondary-list shape](#secondary-list-shape) is inferred from the contained PCSes and checked for consistency at creation. The dispatch input ([`D3D12_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input)) supplies the primary-record stride. The `SetProgram` binding supplies the program-table stride and slot count. Bound for dispatch directly via [`SetProgram`](#setprogram) with `D3D12_PROGRAM_TYPE_WORK_LIST`, and referenced inside an [`ID3D12WorkListSignatureArray`](#id3d12worklistsignaturearray) for Tier 2 multi-signature dispatch. See [Work List Signature](#work-list-signature) for the conceptual overview.

Derives from `ID3D12DeviceChild`. No own methods.

Used by:

- [CreateWorkListSignature](#createworklistsignature)
- [D3D12_WORK_LIST_SIGNATURE_ARRAY_DESC](#d3d12_work_list_signature_array_desc) - `pSignatures` member
- [D3D12_SET_WORK_LIST_DESC](#d3d12_set_work_list_desc) - `pSignature` member

---

### ID3D12WorkListSignatureArray

> Tier 2 only.

The signature-array object created by [`CreateWorkListSignatureArray`](#createworklistsignaturearray). Holds one or more `ID3D12WorkListSignature*` plus any implementation-side precompute (uniformity validation, signature-selection dispatch table) for the array path. Bound via [`SetProgram`](#setprogram) with `D3D12_PROGRAM_TYPE_WORK_LIST1`. Indexed at dispatch time by [`D3D12_DISPATCH_LIST_INPUT1::SignatureIndex`](#d3d12_dispatch_list_input1). See [Signature Selection](#signature-selection) for the conceptual overview.

Derives from `ID3D12DeviceChild`. No own methods. Tier 2 only.

Used by:

- [D3D12_SET_WORK_LIST_DESC1](#d3d12_set_work_list_desc1) - `pSignatureArray` member

---

## Additional state object subobjects

---

### Program command signature state-object subobject

A state object subobject type that associates an `ID3D12ProgramCommandSignature*` with one or more generic programs declared in the same state object. The association uses the standard `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION` mechanism. See [State object integration for program-table programs](#state-object-integration-for-program-table-programs) for full semantics, including how the program command signature's `pGlobalRootSignature` and (when the implicit local root signature path is used) its synthesized local root signature auto-propagate to associated programs.

```c++
enum D3D12_STATE_SUBOBJECT_TYPE
{
    ...
    D3D12_STATE_SUBOBJECT_TYPE_PROGRAM_COMMAND_SIGNATURE,
};

typedef struct D3D12_PROGRAM_COMMAND_SIGNATURE_SUBOBJECT
{
    ID3D12ProgramCommandSignature* pProgramCommandSignature;
} D3D12_PROGRAM_COMMAND_SIGNATURE_SUBOBJECT;
```

| Member | Description |
|---|---|
| `pProgramCommandSignature` | The [`ID3D12ProgramCommandSignature*`](#id3d12programcommandsignature) this subobject carries. The subobject is associated with one or more shaders in the same `ID3D12StateObject` via [`D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`](Raytracing.md#d3d12_subobject_to_exports_association) (the standard state-object association mechanism). |

Used by:

- [CreateProgramCommandSignature](#createprogramcommandsignature) - state-object association mechanism

---

## Constants

---

### D3D12_PROGRAM_TABLE_MAX_BYTE_STRIDE

```c++
#define D3D12_PROGRAM_TABLE_MAX_BYTE_STRIDE 4096
```

Maximum allowed value of [`D3D12_WORK_LIST_PROGRAM_TABLE_BINDING::Table.StrideInBytes`](#d3d12_work_list_program_table_binding). Matches raytracing's max shader-record stride. Whether Work Lists actually needs this cap (vs. dropping it entirely) is tracked as an [open issue](#open-issues).

Used by:

- [D3D12_WORK_LIST_PROGRAM_TABLE_BINDING](#d3d12_work_list_program_table_binding) - `Table.StrideInBytes` member

---

# DDI Design

The DDI mirrors the API's tier split. Tier 1 provides the base entry points and GPU-resident structures. Tier 2 adds the signature-array entry points and `DispatchList1`. Both tiers require [native CPU query resolution](#native-cpu-query-resolution-prerequisite).

---

## DDI entry points

---

### Native CPU query resolution prerequisite

**The driver must support native CPU query resolution before the runtime can expose Work Lists.** The runtime needs both the negotiated feature `D3D12DDI_FEATURE_0119_CPU_QUERY_RESOLVE` at `D3D12DDI_FEATURE_VERSION_CPU_QUERY_RESOLVE_0119_0` or later and the loaded `D3D12DDI_TABLE_TYPE_0119_CPU_QUERY_RESOLVE` table. The loaded table's `D3D12DDI_CPU_QUERY_RESOLVE_FUNCS_0119` must provide non-null `pfnCalcPrivateQueryHeapSize`, `pfnCreateQueryHeap`, and `pfnResolveQueryData`. A capability advertisement or runtime emulation alone does not qualify.

The runtime must check this before enabling, filling, or reading the Work Lists experiment table, and before determining the capabilities returned by `CheckFeatureSupport`. If the prerequisite is missing or malformed, the runtime must cache `Tier == D3D12_WORK_LISTS_TIER_NOT_SUPPORTED` and `DispatchRaysSupported == FALSE` in `D3D12_FEATURE_DATA_WORK_LISTS`, and reject Work Lists creation and entry through their existing validation paths. The device, other features, and ordinary CPU query resolution remain available under their own contracts.

The prerequisite applies to every tier, even if an app enables no timestamps, binds no timestamp heap, or uses no `CPU_RESOLVE` heap. It is a **driver eligibility rule**, not a requirement for apps to use CPU resolution. Apps may still use a normal `NONE` timestamp heap with GPU `ResolveQueryData`, or a null timestamp binding.

Outside Work Lists, CPU query resolution retains both native and runtime-emulated paths. Native support does not imply zero-copy resolution and changes none of the Work Lists [binding, initialization, sample-validity, domain, or ordering rules](#timestamp-query-binding-and-resolution).

---

### Shared between Tier 1 and Tier 2

```c++
// Creates a program command signature: per-PSO arg layout (with per-binding
// SOURCE_PRIMARY_RECORD / SOURCE_SECONDARY_RECORD / SOURCE_PROGRAM_TABLE_RECORD /
// SOURCE_SYSTEM / SOURCE_STATIC choice and per-arg GLOBAL/LOCAL root sig
// Binding; inline LRS root params/static samplers via the _INLINE_*
// arg types), SecondaryRecordStrideInBytes, optional pGlobalRootSignature
// (uniform across all program command signatures in the parent work list signature).
typedef HRESULT (APIENTRY* PFND3D12DDI_CREATEPROGRAMCOMMANDSIGNATURE)(
    D3D12DDI_HDEVICE                                  hDevice,
    const D3D12DDI_PROGRAM_COMMAND_SIGNATURE_DESC*    pDesc,
    D3D12DDI_HPROGRAMCOMMANDSIGNATURE                 hProgramCommandSignature
);

// Creates the work list signature: contains one or more hProgramCommandSignatures
// plus the SubobjectMask (compile-time HW spec input).
// Secondary-list shape is inferred from the contained PCSes.
// Primary-record stride is per-dispatch in D3D12DDI_DISPATCH_LIST_INPUT(_1);
// program-table stride and slot count are per-binding in the
// D3D12DDI_WORK_LIST_BINDING the runtime forwards at SetProgram time
// (raytracing-class signatures don't use a program table; the binding's
// raytracing-variant carries an RTPSO + shader tables instead).
typedef HRESULT (APIENTRY* PFND3D12DDI_CREATEWORKLISTSIGNATURE)(
    D3D12DDI_HDEVICE                         hDevice,
    const D3D12DDI_WORK_LIST_SIGNATURE_DESC* pDesc,
    D3D12DDI_HWORKLISTSIGNATURE              hWorkListSignature
);

typedef struct D3D12DDI_WORK_LIST_TIMESTAMP_QUERY_BINDING_0125
{
    D3D12DDI_HQUERYHEAP hQueryHeap;
    UINT                StartIndex;
    UINT                Count;
} D3D12DDI_WORK_LIST_TIMESTAMP_QUERY_BINDING_0125;
```

The runtime validates [secondary-list shape consistency](#secondary-list-shape) at `CreateWorkListSignature`. The driver derives the same shape from the forwarded PCS set: secondary-source presence determines the shape. At `CreateProgramCommandSignature`, the runtime requires a hybrid PCS's `SecondaryRecordStrideInBytes` to be nonzero, 8-byte aligned, and at least the minimum packed secondary-record size. A fully-inline PCS requires zero. No DDI shape flag or description field is used. Shape need not be uniform across a Tier 2 signature array.

Before forwarding a PCS, the runtime checks its [combined packed record footprint](#record-argument-footprint-limit) against the device's selected limit. The effective device shader-instrumentation state selects the limit, not a DDI capability field or whether a tool authored the PCS.

**Synthesized local root signature handoff.** When a program command signature uses the implicit local root signature path (its `pArgumentDescs[]` contains `_INLINE_*` args), the *runtime* synthesizes an `ID3D12RootSignature` from those args. Through the existing state-object-creation DDI, it injects that root signature as an ordinary `D3D12_LOCAL_ROOT_SIGNATURE` subobject associated (via [`D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`](Raytracing.md#d3d12_subobject_to_exports_association)) with the same shaders as the program command signature. The driver sees it exactly as it would an app-authored explicit local root signature: the local-root-signature slot structure arrives through that association, and the driver does not synthesize the local root signature object itself. The `_INLINE_*` args forwarded separately in `D3D12DDI_PROGRAM_COMMAND_SIGNATURE_DESC` convey only the per-record byte layout (which local-root-signature bytes are sourced per record versus from the program-table record), not a request to construct the local root signature object. Each forwarded `_INLINE_ROOT_PARAMETER` carries its `Source` and, for constants slots, `DestOffsetIn32BitValues` / `Num32BitValuesToSet`, so the driver can place each DWORD sub-range. A single constants slot may be split across the program-table record and per-record sources.

```c++
typedef enum D3D12DDI_WORK_LIST_SIGNATURE_FLAGS_0125
{
    D3D12DDI_WORK_LIST_SIGNATURE_FLAG_NONE_0125                               = 0x0,
    D3D12DDI_WORK_LIST_SIGNATURE_FLAG_ENABLE_LIST_WRITE_BUFFER_IMMEDIATE_0125 = 0x1,
    D3D12DDI_WORK_LIST_SIGNATURE_FLAG_ENABLE_LIST_TIMESTAMP_QUERY_0125        = 0x2,
    D3D12DDI_WORK_LIST_SIGNATURE_FLAG_ENABLE_EMPTY_RECORD_INSTRUMENTATION_0125 = 0x4,
} D3D12DDI_WORK_LIST_SIGNATURE_FLAGS_0125;
DEFINE_ENUM_FLAG_OPERATORS(D3D12DDI_WORK_LIST_SIGNATURE_FLAGS_0125);
```

`D3D12DDI_WORK_LIST_SIGNATURE_DESC::Flags` uses `D3D12DDI_WORK_LIST_SIGNATURE_FLAGS_0125`, with the same meanings as the [API flags](#d3d12_work_list_signature_flags). The runtime forwards the value unchanged at `PFND3D12DDI_CREATEWORKLISTSIGNATURE`. For each list, the driver uses the selected signature's flags to decide which list operation types to enable and whether to observe empty records.

Without `_ENABLE_EMPTY_RECORD_INSTRUMENTATION_0125`, the driver must skip both points for zero-child primary batches and zero-work fully-inline or secondary executions. Subject to [Empty record scopes](#empty-record-scopes), the driver may fetch skipped payload bytes within the record's existing valid backing, but must not consume or validate the values or access the skipped operations' outputs. The flag changes neither record eligibility nor layouts, and it does not control empty-list operations.

---

### Tier 1 DDI

```c++
typedef struct D3D12DDI_DISPATCH_LIST_DESC_0125
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS DispatchListInput;
    UINT                         MaxPrimaryRecords;
} D3D12DDI_DISPATCH_LIST_DESC_0125;

typedef void (APIENTRY* PFND3D12DDI_DISPATCHLIST)(
    D3D12DDI_HCOMMANDLIST                        hCommandList,
    _In_ const D3D12DDI_DISPATCH_LIST_DESC_0125* pDesc
);
```

`pDesc` is a required CPU pointer, consumed during command recording. Its storage need only remain valid for the DDI call. `D3D12DDI_DISPATCH_LIST_DESC_0125` mirrors [`D3D12_DISPATCH_LIST_DESC`](#d3d12_dispatch_list_desc): `DispatchListInput` directly addresses the GPU-resident `D3D12DDI_DISPATCH_LIST_INPUT_0125` header, and `MaxPrimaryRecords` bounds the one list for the executable class of the bound work list signature. The driver may use the bound for resource sizing without knowing the GPU-resident actual count.

Tier 1 has no separate program-object create DDI. A work list signature is bound directly via the runtime's [`SetProgram`](#setprogram) plumbing (with the runtime forwarding `hWorkListSignature` to the driver).

---

### Tier 2 additions

```c++
// CreateWorkListSignatureArray: takes a desc carrying an array of one or more
// hWorkListSignatures. Implementations do their per-(signature-set) precompute
// (uniformity validation, dispatch table, ...) here, once, reused across all
// binds of the resulting array.
typedef HRESULT (APIENTRY* PFND3D12DDI_CREATEWORKLISTSIGNATUREARRAY)(
    D3D12DDI_HDEVICE                                 hDevice,
    const D3D12DDI_WORK_LIST_SIGNATURE_ARRAY_DESC*   pDesc,
    D3D12DDI_HWORKLISTSIGNATUREARRAY                 hWorkListSignatureArray
);

typedef struct D3D12DDI_DISPATCH_LIST_DESC1_0125
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS DispatchListInput;
    UINT                         MaxGraphicsPrimaryRecordsPerList;
    UINT                         MaxComputePrimaryRecordsPerList;
    UINT                         MaxRaytracingPrimaryRecordsPerList;
    UINT                         MaxGraphicsPrimaryLists;
} D3D12DDI_DISPATCH_LIST_DESC1_0125;

typedef void (APIENTRY* PFND3D12DDI_DISPATCHLIST_1)(
    D3D12DDI_HCOMMANDLIST                         hCommandList,
    _In_ const D3D12DDI_DISPATCH_LIST_DESC1_0125* pDesc
);
```

`pDesc` is a required CPU pointer, consumed during command recording. Its storage need only remain valid for the DDI call. `D3D12DDI_DISPATCH_LIST_DESC1_0125` mirrors [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1): `DispatchListInput` directly addresses the first GPU-resident `D3D12DDI_DISPATCH_LIST_INPUT1_0125` header. Each class-specific maximum bounds `NumPrimaryRecords` in each individual list of that class, while `MaxGraphicsPrimaryLists` separately bounds the number of graphics-class lists, including empty ones. The driver may use the recorded bounds for resource sizing. They remain fixed across the complete call and all continuations, with the same [zero-count and execution-validity rules](#primary-record-limits) as the API.

---

### GPU-resident structs

The GPU-resident input and record structs (`D3D12DDI_DISPATCH_LIST_INPUT_0125`, `D3D12DDI_DISPATCH_LIST_INPUT1_0125`, `D3D12DDI_WORK_LIST_PRIMARY_RECORD_0125`, `D3D12DDI_WORK_LIST_INLINE_PRIMARY_RECORD_0125`, `D3D12DDI_WORK_LIST_RAYTRACING_RECORD_0125`, and `D3D12DDI_WORK_LIST_INSTRUMENTATION_OPERATION_0125`) have the same byte layout as their API counterparts. The API's `D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD` is a specification-only marker for the absence of a fixed header, so it has no DDI struct counterpart. Drivers walk the concrete structs directly from GPU memory at dispatch time. The runtime does not transform them between API and DDI.

Both DDI input headers use the same flags type below, with the API's bit values and semantics. The wait and flush have identical per-list semantics on both dispatch DDIs. The wait covers the current list and all earlier lists in the same call, but not ordinary commands recorded before or after it. Dependencies on such commands use appropriately scoped barriers where needed. Its after-scope is limited to continuation work in that call. Continuation is valid only for `PFND3D12DDI_DISPATCHLIST1`. Its bit is rejected on `PFND3D12DDI_DISPATCHLIST` under [rule 35](#compatibility-and-validation). Tier 2 next-header/input reads follow the [continuation wait and publication rules](#next-list-pointer-semantics).

```c++
typedef enum D3D12DDI_DISPATCH_LIST_FLAGS_0125
{
    D3D12DDI_DISPATCH_LIST_FLAG_NONE_0125                                  = 0x0,
    D3D12DDI_DISPATCH_LIST_FLAG_ALLOW_OUT_OF_ORDER_GRAPHICS_0125           = 0x1,
    D3D12DDI_DISPATCH_LIST_FLAG_ALLOW_NEXT_DISPATCH_LIST_CONTINUATION_0125 = 0x2,
    D3D12DDI_DISPATCH_LIST_FLAG_END_WITH_WAIT_FOR_COMPLETION_0125          = 0x4,
    D3D12DDI_DISPATCH_LIST_FLAG_END_WITH_MEMORY_FLUSH_0125                 = 0x8,
} D3D12DDI_DISPATCH_LIST_FLAGS_0125;
DEFINE_ENUM_FLAG_OPERATORS(D3D12DDI_DISPATCH_LIST_FLAGS_0125);

typedef struct D3D12DDI_DISPATCH_LIST_INPUT_0125
{
    UINT                                NumPrimaryRecords;
    UINT                                PrimaryRecordStrideInBytes;
    D3D12DDI_DISPATCH_LIST_FLAGS_0125   Flags;
    UINT                                NumListScopeInstrumentationOperations;
    D3D12DDI_GPU_VIRTUAL_ADDRESS        ListScopeInstrumentationOperations;
} D3D12DDI_DISPATCH_LIST_INPUT_0125;    // 24 bytes; GPU address must be 8-byte aligned

typedef struct D3D12DDI_DISPATCH_LIST_INPUT1_0125
{
    UINT                                NumPrimaryRecords;
    UINT                                PrimaryRecordStrideInBytes;
    D3D12DDI_DISPATCH_LIST_FLAGS_0125   Flags;
    UINT                                SignatureIndex;
    D3D12DDI_GPU_VIRTUAL_ADDRESS        NextDispatchList;
    UINT                                NumListScopeInstrumentationOperations;
    UINT                                ReservedPadding; // must be 0
    D3D12DDI_GPU_VIRTUAL_ADDRESS        ListScopeInstrumentationOperations;
} D3D12DDI_DISPATCH_LIST_INPUT1_0125;   // 40 bytes; GPU address must be 8-byte aligned
```

The DDI input GPUVA and [`NextDispatchList`](#d3d12_dispatch_list_input1) address the 8-byte-aligned headers above. Primary records start immediately at header GPUVA + 24 or + 40, respectively, with the exact offsets and addressing rules in [Dispatch input layout](#dispatch-input-layout). No independently addressed primary-list pointer or range is forwarded or read. Validator [`PRIMARY_LIST_POINTER`](#_primary_list_pointer) bindings are synthesized from the current header GPUVA, not fetched from a header field. All existing validation scheduling, header re-read, and continuation wait/publication rules apply to this trailing storage.

Progress and timing instrumentation is part of `D3D12DDI_FEATURE_VERSION_WORK_LISTS_EXPERIMENT_0125_0`.

```c++
D3D12_INDIRECT_ARGUMENT_TYPE_WRITE_BUFFER_IMMEDIATE    = 23;
D3D12_INDIRECT_ARGUMENT_TYPE_TIMESTAMP_QUERY           = 24;
D3D12DDI_INDIRECT_ARGUMENT_TYPE_WRITE_BUFFER_IMMEDIATE = 23;
D3D12DDI_INDIRECT_ARGUMENT_TYPE_TIMESTAMP_QUERY        = 24;
D3D12_INDIRECT_ARGUMENT_TYPE_LIST_SCOPE_INSTRUMENTATION_POINTER    = 25;
D3D12DDI_INDIRECT_ARGUMENT_TYPE_LIST_SCOPE_INSTRUMENTATION_POINTER = 25;

typedef enum D3D12DDI_WORK_LIST_INSTRUMENTATION_TRIGGER_0125
{
    D3D12DDI_WORK_LIST_INSTRUMENTATION_TRIGGER_BEGIN_0125 = 0,
    D3D12DDI_WORK_LIST_INSTRUMENTATION_TRIGGER_END_0125   = 1,
} D3D12DDI_WORK_LIST_INSTRUMENTATION_TRIGGER_0125;

typedef enum D3D12DDI_WORK_LIST_INSTRUMENTATION_TYPE_0125
{
    D3D12DDI_WORK_LIST_INSTRUMENTATION_TYPE_WRITE_BUFFER_IMMEDIATE_0125 = 0,
    D3D12DDI_WORK_LIST_INSTRUMENTATION_TYPE_TIMESTAMP_QUERY_0125        = 1,
} D3D12DDI_WORK_LIST_INSTRUMENTATION_TYPE_0125;

typedef struct D3D12DDI_WORK_LIST_WRITE_BUFFER_IMMEDIATE_PARAMETER_0125
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS Dest;
    UINT32                       Value;
} D3D12DDI_WORK_LIST_WRITE_BUFFER_IMMEDIATE_PARAMETER_0125;

typedef struct D3D12DDI_WORK_LIST_INSTRUMENTATION_WRITE_BUFFER_IMMEDIATE_PARAMETERS_0125
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS Dest;
    UINT32                       Value;
    D3D12DDI_WORK_LIST_INSTRUMENTATION_TRIGGER_0125 Trigger;
} D3D12DDI_WORK_LIST_INSTRUMENTATION_WRITE_BUFFER_IMMEDIATE_PARAMETERS_0125;

typedef struct D3D12DDI_WORK_LIST_INSTRUMENTATION_TIMESTAMP_QUERY_PARAMETERS_0125
{
    UINT QueryIndex;
    D3D12DDI_WORK_LIST_INSTRUMENTATION_TRIGGER_0125 Trigger;
} D3D12DDI_WORK_LIST_INSTRUMENTATION_TIMESTAMP_QUERY_PARAMETERS_0125;

typedef struct D3D12DDI_WORK_LIST_INSTRUMENTATION_OPERATION_0125
{
    D3D12DDI_WORK_LIST_INSTRUMENTATION_TYPE_0125 Type;
    union
    {
        D3D12DDI_WORK_LIST_INSTRUMENTATION_WRITE_BUFFER_IMMEDIATE_PARAMETERS_0125 WriteBufferImmediate;
        D3D12DDI_WORK_LIST_INSTRUMENTATION_TIMESTAMP_QUERY_PARAMETERS_0125 TimestampQuery;
    };
} D3D12DDI_WORK_LIST_INSTRUMENTATION_OPERATION_0125; // 24 bytes, 8-byte alignment
```

The DDI list entry has the [API entry's layout](#instrumentation-structures), including each type's `Trigger` offset and ignored padding. The driver must validate `Type`, then check whether the [signature enables it](#d3d12_work_list_signature_flags) before reading its trigger or payload. These are full list entries, not compact record payloads.

The `D3D12DDI_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC_0125` union includes `WriteBufferImmediate.Trigger`, `TimestampQuery.Trigger`, and `ListScopeInstrumentationPointer.RootParameterIndex`.

**List `END` needs the current header's wait.** Both dispatch paths require [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) (`0x4`). Record `END` does not require the wait. An enabled list entry without the required wait is invalid GPU input under [rule 32](#compatibility-and-validation). Validation diagnoses the consumed data, not future array contents at command recording. The driver must not silently skip the entry or insert a wait. Flush alone and an external barrier are not substitutes.

Disabled types keep their ignored trigger and payload fields. A [null timestamp binding](#per-signature-binding) skips query payloads and slot accesses only after structural checks on enabled entries, including trigger validity, `END` availability, and pair uniqueness. These rules also apply to empty lists.

**Timestamp samples share a timeline within one list execution.** The rate comes from the queue. Drivers must provide the [common logical domain](#timestamp-domains) for every actually written list, primary, and secondary sample in that execution, including raytracing. Values must be nondecreasing at ordered points and containment boundaries, with equal values allowed. All Work Lists domains on one queue use that queue's `GetTimestampFrequency` tick rate, so independently measured same-domain durations can be compared across those executions. Different queues' durations use their respective frequencies for conversion to seconds. The common rate does not establish a shared timeline or make individual cross-domain timestamps directly comparable.

The contract is observable through query results, without domain IDs, calibration, or new binding fields. [Slot overwrites and collisions](#multiple-operations), plus [initialization and sample provenance](#timestamp-query-binding-and-resolution), still determine which results are usable.

**Record payloads are packed per source.** Before forwarding a PCS, the runtime checks the [secondary-record order when the graphics trigger is secondary-sourced](#dispatch-trigger-position) and each source's [pair uniqueness, canonical order, and contiguous instrumentation block](#multiple-operations). A hybrid PCS can observe both its primary batch and each secondary execution. Instrumentation alone cannot make it hybrid. The driver reads each source's packed payload for that source's scope. The primary batch is still observed once.

The `D3D12DDI_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC_0125::Binding` field uses the following values, matching [D3D12_INDIRECT_ARGUMENT_BINDING](#d3d12_indirect_argument_binding):

```c++
typedef enum D3D12DDI_INDIRECT_ARGUMENT_BINDING_0125
{
    D3D12DDI_INDIRECT_ARGUMENT_BINDING_NOT_APPLICABLE_0125        = 0,
    D3D12DDI_INDIRECT_ARGUMENT_BINDING_GLOBAL_ROOT_SIGNATURE_0125 = 1,
    D3D12DDI_INDIRECT_ARGUMENT_BINDING_LOCAL_ROOT_SIGNATURE_0125  = 2,
} D3D12DDI_INDIRECT_ARGUMENT_BINDING_0125;
```

The per-execution payload of [`_DISPATCH_RAYS_DIMENSIONS`](#_dispatch_rays_dimensions) in a raytracing-class program command signature is a `D3D12DDI_DISPATCH_RAYS_DIMENSIONS_0125` (1:1 mirror of `D3D12_DISPATCH_RAYS_DIMENSIONS`: `Width`, `Height`, `Depth`, 12 bytes). The RTPSO and shader tables are bound separately at command-list level (see the per-signature binding subsection below).

### Per-signature binding

Both Work Lists `SetProgram` DDI descriptions include optional `const D3D12DDI_WORK_LIST_TIMESTAMP_QUERY_BINDING_0125* pTimestampQueryBinding`. The runtime translates the API's `pQueryHeap` to `hQueryHeap` and forwards `StartIndex` and `Count` unchanged.

The driver must record this binding with the [API's semantics](#timestamp-query-binding-and-resolution): the binding is shared across signatures and continuations, replaced on each Work Lists `SetProgram`, and cleared for a null pointer. Clearing it skips timestamp payloads and slot accesses, not enabled list entries' structural checks. Previously recorded dispatches keep their recorded binding.

Each `D3D12DDI_WORK_LIST_BINDING` mirrors the API structure. Its `D3D12DDI_WORK_LIST_BINDING_TYPE` selects the union member: `D3D12DDI_WORK_LIST_PROGRAM_TABLE_BINDING` for graphics and compute, or a pointer to `D3D12DDI_WORK_LIST_RAYTRACING_BINDING` for raytracing.

At [`SetProgram`](#setprogram), the runtime passes the driver a signature handle and its binding, or, for the Tier 2 array path, a signature array handle and parallel binding array. Each entry's `Type` matches the executable class of its signature. Drivers must treat bound contents as immutable from GPU execution of `SetProgram` until all referencing [`DispatchList`](#dispatchlist) or [`DispatchList1`](#dispatchlist1) chains complete. See [rules 14 and 18](#compatibility-and-validation) for program tables and raytracing bindings, respectively.

---

## Validation hooks DDI

[GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks) use the same fields in the API and DDI:

- `D3D12DDI_PROGRAM_COMMAND_SIGNATURE_DESC` carries `RecordValidationProgramTableIndex`.
- `D3D12DDI_WORK_LIST_SIGNATURE_DESC` carries `ListValidationProgramTableIndex`.
- The DDI equivalent of [`D3D12_SET_WORK_LIST_DESC1`](#d3d12_set_work_list_desc1) carries `SignatureSelectionValidationProgramTableIndex` and `ValidationProgramTable`. The table uses `D3D12DDI_WORK_LIST_PROGRAM_TABLE_BINDING`, the same structure as a regular program table. The direct-bind DDI equivalent of [`D3D12_SET_WORK_LIST_DESC`](#d3d12_set_work_list_desc) carries neither field.

No additional entry points are needed. Validation programs are generic compute programs declared in state objects and use the existing program-identifier DDI. `SetProgram` binds the validation program table, and the driver reads it from opaque GPU memory at dispatch time.

The system-generated [argument types](#supported-argument-types) (`_DISPATCH_LIST_HEADER_POINTER`, `_PROGRAM_TABLE_POINTER`, `_PRIMARY_LIST_POINTER`, `_PRIMARY_RECORD_POINTER`, `_SECONDARY_LIST_POINTER`, `_SECONDARY_RECORD_POINTER`, `_LIST_SCOPE_INSTRUMENTATION_POINTER`) appear in the same `D3D12DDI_INDIRECT_ARGUMENT_TYPE` enum as the existing arg types. The driver synthesizes the GPU virtual address values at dispatch time from the current header and record addresses, relevant header / record fields, and the selected SetProgram binding as specified under [System-generated validator pointer arg types](#system-generated-validator-pointer-arg-types). It binds them as root descriptors at the declared `RootParameterIndex`: into the validation program's root signature for the validator-context args, and into the executing list shader's root signature (per-execution) for the three record pointers (`_PROGRAM_TABLE_POINTER`, `_PRIMARY_RECORD_POINTER`, `_SECONDARY_RECORD_POINTER`) declared in a program command signature used for record execution.

The driver follows [Validator invocation order and barriers](#validator-invocation-order-and-barriers) for signature-selection, primary list, and secondary list validation, including instrumentation writeback and visibility requirements. Secondary list validation applies per eligible primary record and may be batched as described there.

Capability reporting for GPU Timeline Validation Hooks support is unconditional within Tier 2: every Tier 2 implementation supports the validation hooks. Tier 1 has no validation-hook surface (no validators, no validation program table) and uses CPU-side debug-layer validation instead (see the section's opening callout). Program command signatures executing records at Tier 1 also expose `_PROGRAM_TABLE_POINTER`, `_PRIMARY_RECORD_POINTER`, and `_SECONDARY_RECORD_POINTER` for applications and tools, including tier-1 GPU-Based Validation's patched list shaders.

---

## DDI capability reporting

`D3D12DDICAPS_TYPE_WORK_LISTS` reads the following capability data:

```c++
typedef struct D3D12DDI_OPTIONS_DATA_WORK_LISTS
{
    D3D12DDI_WORK_LISTS_TIER Tier;                  // _TIER_1 or _TIER_2
    BOOL                     DispatchRaysSupported; // orthogonal to Tier
} D3D12DDI_OPTIONS_DATA_WORK_LISTS;
```

A driver reporting [`_TIER_2`](#d3d12_work_lists_tier) must implement every entry point listed above (Tier 1 + Tier 2 additions). A driver reporting [`_TIER_1`](#d3d12_work_lists_tier) implements only the Tier 1 set. `DispatchRaysSupported` is a separate cap and may be reported at either tier.

The runtime reports Work Lists support at the API only after the [native `CPU_QUERY_RESOLVE_0119` feature and loaded table prerequisite](#native-cpu-query-resolution-prerequisite) is satisfied. Availability of CPU query resolution through runtime emulation is not sufficient.

Reporting either tier includes progress markers and timestamps for primary records, secondary records, and lists. Both points are supported, but list `END` still needs the [current header's explicit wait](#list-end-availability). There is no separate instrumentation capability query.

---

# Open Issues

- **Ability for Work List records to set additional state, in particular graphics state.**  The more state that Work Lists can modify, the lower the likelihood that apps will have to break batches because an unsupported state change is needed. Below are some candidates to consider - just listing the command list API name for which a Work List equivalent command argument could be defined.  Even if a bunch of these turn out to be easy, it's also possible that supporting too many at once will have unique overhead, so we may want to limit to the most important + cheapest.  We might also defer these additions to a future Tier and/or limit to the most critical states, mostly to allow the rest of the feature to be shipped first:

  - `IASetPrimitiveTopology`
  - `OMSetStencilRef` / `OMSetFrontAndBackStencilRef`
  - `OMSetDepthBounds`
  - `RSSetShadingRate`
  - `OMSetRenderTargets` - expected to be hard
  - `RSSetScissorRects` - expected to be hard
  - `RSSetViewports` - expected to be hard

- **Ordinary RTPSO and program command signature binding.** Work Lists selects the raytracing program command signature through the bound work list signature, but the ordinary `DispatchRays` and `ExecuteIndirect` paths have no equivalent selector: `SetPipelineState1` names an RTPSO only. Implementations whose specialization is program-command-signature-agnostic need nothing here. If some implementations do need to name a program command signature explicitly on the non-Work-Lists paths, the cleanest shape is a new additive `SetProgram` variant pairing an RTPSO with a program command signature rather than changing the existing identifier-only payload. IHV input is requested, and the issue remains under active discussion.

- **Graphics-class and compute-class program portability.** A raytracing shader carrying a program command signature association stays usable on ordinary ray-dispatch paths, because [validation rule 21](#compatibility-and-validation) keeps such a program command signature from altering the shader-table local-root layout. The graphics-class and compute-class analogue is unresolved: those programs are reached through a program table and may carry per-record local root argument overrides and Work-Lists-only system-sourced args, so whether an equivalent portability guarantee is possible (and what would have to be excluded to get it) has not been investigated.

- **High-frequency shader-table fields.** Whether the raytracing binding should let some shader-table state vary at a higher frequency than currently defined at [`SetProgram`](#setprogram), or list continuations picking from an array of settings at `SetProgram`.  Should primary/secondary records be able to pick some/all shader table entries?  Implications on GPU based validation's ability to debug would need to be thought through.

- **Capability limits.** The [mode-specific combined record-argument footprint limits](#record-argument-footprint-limit) are defined. Are other per-call / per-table size limits needed? If so, the spec should define guaranteed minimums apps can rely on without querying (so a cap field becomes opt-in headroom, not mandatory plumbing). The Program Table `ByteStride` cap is fixed at 4096 bytes (see also the *Program table max stride* open issue). If devices need a per-device override, that's the most likely cap to come back, with a guaranteed minimum.

- **Shared graphics/compute global root binding state flag.** The spec keeps graphics-class and compute/raytracing-class global root binding state strictly separate ([Root signature bindings](#root-signature-bindings), [Uniformity constraints](#uniformity-constraints-across-program-command-signatures) per-class). A convenience flag analogous to Work Graphs' `D3D12_STATE_OBJECT_FLAG_WORK_GRAPHS_USE_GRAPHICS_STATE_FOR_GLOBAL_ROOT_SIGNATURE` could opt a chain into treating the two as a single shared set, sparing apps the need to issue paired `SetGraphicsRoot...` + `SetComputeRoot...` calls when they want identical bindings on both sides. This is mostly a developer convenience (apps can issue both calls themselves, and an implementation may even fold them under the hood). Deferred pending feedback on whether the strict-separation default holds up across real engines. The flag is straightforward to add if demand emerges.

- **Program table buffer / per-slot alignment.** 8 bytes for both the buffer's GPU VA and the per-slot stride (`sizeof(D3D12_PROGRAM_IDENTIFIER) + roundup(LRA, 8)`). 8 is sufficient for per-field packing of local root args. Whether HW needs more for program-identifier fetch is unverified. Raytracing's analogous shader-table values are 64-byte buffer base / 32-byte per-record (the raytracing spec doesn't state the rationale, so we can't predict whether the same constraints apply here). Open question for IHV review: are the 8-byte values right? Tightening to 32-byte per-slot wastes memory for small LRA (e.g., LRA=8 → stride 40→64), so the answer should be evidence-driven.

- **Program table max stride.** [`D3D12_PROGRAM_TABLE_MAX_BYTE_STRIDE`](#d3d12_program_table_max_byte_stride) is 4096, matching raytracing's max shader-record stride. Whether Work Lists actually needs a maximum-stride cap (and if so, whether 4096 is the right value) is unverified.

- **HLSL inline syntax for local root signatures on non-library generic programs.** Local root signatures already work for Work Lists via two runtime paths (declaring inline args on the program command signature via [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) / [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler), or declaring `D3D12_LOCAL_ROOT_SIGNATURE` and associating via `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`) on every shader profile. What's missing is an HLSL-source-level *convenience* syntax for "this entry point's root signature is local," analogous to the `[RootSignature("...")]` attribute that works for global root sigs everywhere and for local root sigs on `lib_6_*`-only. **Not a blocker**. Work Lists is fully usable via the programmatic association in [Local root signatures](#local-root-signatures). Quality-of-life ask for HLSL/DXC. Options: (a) extend `[RootSignature(...)]` (or add `[LocalRootSignature(...)]`) to non-library targets; (b) define a state-object subobject opting a generic program's root sig into "local" semantics with no compiler change. Out of scope for the Work Lists API itself.

- **End-of-call reset policy.** Whether bindings touched by any signature in the chain reset to zero/NULL (current EI behavior) at the end of the entire [`DispatchList`](#dispatchlist) call, or restore to the command-list-level state the application had set before the call. Restore-original helps engines with stable per-frame root-binding setup but costs more state tracking.

- **Preprocess.** Whether a preprocess step (analogous to the one in the opaque command model) is needed for [`DispatchList`](#dispatchlist). The transparent record model may simplify this, but implementations that need to translate records to native command packets may benefit from an explicit preprocess API.

- **Preemption granularity scope.** Devices report a preemption granularity (the smallest GPU work unit they're willing to preempt at, instruction / dispatch / draw / command-buffer / etc.). How does it compose with [`DispatchList`](#dispatchlist): per record, per list, or only per [`DispatchList`](#dispatchlist) invocation?

- **Does out-of-order graphics relax rasterization order within an execution?** [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) is currently defined as relaxing order across the records of a list and across the executions a record drives, stopping at the execution. An app that sets it is declaring it does not depend on rasterization order in that list, which suggests the same freedom could reasonably extend inside a single execution, letting an implementation retire one draw's primitives, or one `DispatchMesh`'s thread groups, out of order as well. That would hand implementations more scheduling freedom, at the cost of a draw behaving differently inside a work list than the same draw issued outside one, and it would interact with the partial ordering amplification shaders already have (see [Rasterization order](MeshShader.md#rasterization-order)). It would also have to settle what happens to [rasterizer-ordered views](RasterOrderViews.md#semantics), whose whole purpose is ordering overlapping pixel shader invocations within a draw: either that guarantee is carved out and preserved, or setting the flag quietly makes ROVs meaningless for the records of that list. Whether this flag should carry that broader meaning, whether a separate opt-in is cleaner, and how much of the freedom hardware could actually use, is TBD with IHVs.

- **Barrier expression for each flag used alone.** The wait supplies a completion boundary for the current and all earlier lists in the same call, with continuation-only after-scope. It does not include ordinary commands before the call or order commands after it. The flush independently publishes the covered shader UAV writes. These semantics do not, on their own, specify legal ordinary `D3D12_BARRIER` expressions. `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS` requires compatible sync bits, and `D3D12_BARRIER_ACCESS_NO_ACCESS` pairs only with `D3D12_BARRIER_SYNC_NONE`. The precise access/synchronization mapping for each standalone operation remains TBD with IHVs. Ordinary command-list barriers before or after the call have their normal scopes. They are not the GPU header wait.
- **Exact access scope of [`_END_WITH_MEMORY_FLUSH`](#d3d12_dispatch_list_flags).** The flag publishes shader UAV writes independently of the wait's list-completion and continuation-ordering scope. The mapping to `D3D12_BARRIER_ACCESS` bits is not settled. On the available side, whether it is exactly `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS` or also reaches other shader-reachable writes such as `D3D12_BARRIER_ACCESS_STREAM_OUTPUT`. On the visible side, what the consumer's access is at all, since a continuation reads the next list's records as dispatch input rather than binding them as a resource. The current prose states the publication behavior and names UAV writes without claiming an exhaustive bit set. TBD with IHVs.

- **App-provided sort-key hint.** The work list signature can declare the location of its payload to act as a sort key: `{argument index, byte offset, bit count (up to 32)}`.  The implementation may choose to use this key to sort work (similar to [Shader Execution Reordering](Raytracing.md#shader-execution-reordering) in raytracing). Requires [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) when used with graphics-class records. A cap bit could indicate whether the implementation actually uses the hint, mirroring SER's `ShaderExecutionReorderingActuallyReorders`.

- **Convenience path from `ID3D12PipelineState` to a state-object generic program.** Many existing engines build PSOs via `CreateGraphicsPipelineState` / `CreateComputePipelineState` and would benefit from a way to use them with Work Lists without manually authoring a state object. Options to investigate:
  - A `d3dx12.h` helper that, given an `ID3D12PipelineState*` plus a work list signature, produces an `ID3D12StateObject` containing a single equivalent generic program with the requested association already in place. Pure header-only convenience, no runtime changes.
  - Runtime support for accepting an `ID3D12PipelineState*` (along with a work list signature) at program-identifier-acquisition time and synthesizing the equivalent state-object generic program internally, so apps never have to touch state objects for this case.
  - Doing nothing and requiring apps to use state objects directly.
  TBD which (if any) is worth the cost.

---

# Change Log

Version|Date|Description
-|-|-
v0.1|4/21/2025|<ul><li>Initial writeup.</li></ul>
v0.2|4/24/2025|<ul><li>Reframed as Command Signatures + Work Lists.</li></ul>
v0.3|10/24/2025|<ul><li>Removed tiered capability system; single flag for Work Lists support.</li></ul>
v0.4|2/25/2026|<ul><li>Resolved TODOs: diagram descriptions, SV_Draw status, expanded PIX section.</li></ul>
v0.5|4/14/2026|<ul><li>Rewritten around a [`WorkList`](#dispatch-model) dispatch model.</li><li>GPU-driven dispatch input.</li><li>Pipeline table for program identifiers.</li><li>Defined [Execution Order and State Scoping](#execution-order-and-state-scoping) and [Compatibility and Validation](#compatibility-and-validation) sections.</li></ul>
v0.6|4/22/2026|<ul><li>State-object-only program sourcing (RT-style compile-time HW specialization).</li><li>Pipeline table renamed to **[program table](#program-table)** throughout (avoids collision with raytracing [shader tables](Raytracing.md#shader-record)).</li><li>Dispatch verb renamed `WorkList` -> [`DispatchList`](#dispatchlist).</li><li>Dispatch input fully GPU-resident, count included.</li><li>Program table simplified to an app-managed buffer of `D3D12_PROGRAM_IDENTIFIER`s.</li></ul>
v0.7|5/15/2026|<ul><li>Bindings not touched by a config's cmd sig inherit command-list state (matches `ExecuteIndirect`).</li><li>New arg types [`_DESCRIPTOR_TABLE`](#_descriptor_table) and `_DISPATCH_RAYS` (raytracing becomes a fourth executable class).</li><li>Per-slot [local root arguments](#local-root-signatures) (raytracing-shader-record style).</li><li>[Tier 2](#tier-2-dispatch-features): GPU-resident [continuations](#dispatch-list-continuations) + multi-config dispatch + [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags).</li><li>New [Interaction with other command-list features](#interaction-with-other-command-list-features) section.</li><li>`DispatchRaysSupported` is an independent capability orthogonal to tier.</li></ul>
v0.75|5/27/2026|<ul><li>Work List Signature consolidation: single [`ID3D12WorkListSignature`](#id3d12worklistsignature) replaces v0.7's three-object model.</li><li>Per-binding source choice ([`_PRIMARY_RECORD`](#d3d12_indirect_argument_source) vs [`_SECONDARY_RECORD`](#d3d12_indirect_argument_source)).</li><li>Program table layout absorbed into the signature desc.</li><li>Root signatures absorbed: `pGlobalRootSignature` required, `pDefaultLocalRootSignature` optional.</li><li>[Tier 1](#tier-1) / [Tier 2](#tier-2) dispatch surface split: [`DispatchList`](#dispatchlist) + [`_INPUT`](#d3d12_dispatch_list_input) + [`_FLAGS`](#d3d12_dispatch_list_flags) at Tier 1; [`DispatchList1`](#dispatchlist1) + [`_INPUT1`](#d3d12_dispatch_list_input1) + [`_FLAGS1`](#d3d12_dispatch_list_flags) ([continuations](#dispatch-list-continuations), [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags), [`_END_WITH_MEMORY_FLUSH`](#d3d12_dispatch_list_flags)) at Tier 2.</li><li>Multi-signature Tier 2 dispatch via [`ID3D12WorkListSignatureArray`](#id3d12worklistsignaturearray).</li><li>End-of-call reset is once per [`DispatchList`](#dispatchlist) call (not per continuation list).</li><li>[Class-separated binding sets](#root-signature-bindings) called out (graphics-class vs compute / raytracing-class).</li><li>Fresh type isolates from `ExecuteIndirect`.</li></ul>
v0.76|6/9/2026|<ul><li>Two-level signature split: new [`ID3D12ProgramCommandSignature`](#id3d12programcommandsignature) (per-PSO arg layout, secondary record stride, global root signature, optional default local root signature); [`ID3D12WorkListSignature`](#id3d12worklistsignature) becomes the per-list container wrapping one or more.</li><li>Per-arg override of which root signature an arg targets ([`_GLOBAL_ROOT_SIGNATURE`](#d3d12_indirect_argument_binding) vs [`_LOCAL_ROOT_SIGNATURE`](#d3d12_indirect_argument_binding)), so each PSO may have a different number of local-root args.</li><li>[Uniformity constraints](#uniformity-constraints-across-program-command-signatures) rewritten to apply across the set of program command signatures used together.</li><li>[`MaxGraphicsProgramInputsPerPrimaryList`](#primary-record-limits) added to [`DispatchList`](#dispatchlist) / [`DispatchList1`](#dispatchlist1).</li><li>Primary-list and program-table shape (stride, slot count) moved from the signature desc to per-dispatch.</li><li>[Program table](#program-table) moved from [`_DISPATCH_LIST_INPUT`](#d3d12_dispatch_list_input) to [`SetProgram`](#setprogram) time, with contents immutable for the binding's lifetime ([rule 14](#compatibility-and-validation)).</li><li>New tagged [`D3D12_WORK_LIST_BINDING`](#d3d12_work_list_binding) ([`_PROGRAM_TABLE`](#d3d12_work_list_binding_type), [`_RAYTRACING`](#d3d12_work_list_binding_type)); [`SetProgram`](#setprogram) types unified as [`_WORK_LIST`](#d3d12_program_type) / [`_WORK_LIST1`](#d3d12_program_type).</li><li>Program command signatures must be associated with RTPSO shaders as they are with generic programs.</li><li>[Raytracing redesign](#raytracing-pipeline-programs): RTPSO and four shader tables move out of the program table into a `SetProgram`-bound [`_RAYTRACING`](#d3d12_work_list_raytracing_binding) binding; `_DISPATCH_RAYS` payload shrinks 100 to 12 bytes ([dimensions only](#d3d12_dispatch_rays_dimensions)). Two raytracing-class [primary record headers](#primary-record-headers) added, [`D3D12_WORK_LIST_RAYTRACING_RECORD`](#d3d12_work_list_raytracing_record) and [`D3D12_WORK_LIST_INLINE_RAYTRACING_RECORD`](#d3d12_work_list_inline_raytracing_record).</li><li>[GPU Timeline Validation Hooks](#gpu-timeline-validation-hooks) (Tier 2): three-area validation model, [`_SYSTEM`](#d3d12_indirect_argument_source) arg source, five [validator pointer arg types](#system-generated-validator-pointer-arg-types), `RecordValidationProgramTableIndex` / `ListValidationProgramTableIndex` with per-area `DispatchGridX`, `ValidationProgramTable` on [`_DESC1`](#d3d12_set_work_list_desc1), [neutralization patterns](#validator-defensive-neutralization-patterns).</li><li>[Validation rules](#compatibility-and-validation) 14 to 20 added.</li></ul>
v0.77|6/14/2026|<ul><li>**Implicit local root signature authoring via inline args** (graphics-class and compute-class only). New [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) / [`_INLINE_STATIC_SAMPLER`](#_inline_static_sampler) arg types declare a local root signature inline; the runtime synthesizes it and auto-injects it as a state-object subobject. The explicit path is preserved. No implicit-global analog.</li><li>New [`_PROGRAM_TABLE_RECORD`](#d3d12_indirect_argument_source) source: bytes from the program-table record's LRA tail, valid only on `_INLINE_ROOT_PARAMETER` args with `Binding == _LOCAL_ROOT_SIGNATURE`. New [`_STATIC`](#d3d12_indirect_argument_source) source: no per-execution payload, required on `_INLINE_STATIC_SAMPLER` args.</li><li>`pDefaultLocalRootSignature` **removed**; [`pGlobalRootSignature`](#d3d12_program_command_signature_desc) is now optional.</li><li>New [`GetSynthesizedLocalRootSignature`](#id3d12programcommandsignature), returning `S_FALSE` on the explicit path.</li><li>**Raytracing-class signatures cannot customize local root signature args per invocation** ([rule 21](#compatibility-and-validation)): RT local root values come from shader-table records, so both `Binding == _LOCAL_ROOT_SIGNATURE` and the `_INLINE_*` types are forbidden there. Documentation correction; earlier text implied otherwise.</li><li>Validation rules 22 to 26 added: implicit local root signature semantics, inline arg constraints, arg-list well-formedness, per-arg integrity, `pGlobalRootSignature` presence.</li><li>**Per-arg natural alignment** in [record byte layouts](#record-byte-layouts), deliberately unlike `ExecuteIndirect`'s tight packing.</li></ul>
v0.78|6/17/2026|<ul><li>**`_PROGRAM_TABLE_RECORD` generalized to a composable sub-range source.** Previously it claimed the whole constants slot (`DestOffsetIn32BitValues` / `Num32BitValuesToSet` forced to 0, no mixing with per-execution sources on the slot). Now an [`_INLINE_ROOT_PARAMETER`](#_inline_root_parameter) arg with `Source == _PROGRAM_TABLE_RECORD` fills an explicit `DestOffset` / `Num` DWORD sub-range like any other constants source, so a single constants slot can compose per-program (program-table-record) and per-execution sub-ranges, non-overlapping. The program-table footprint is always stated explicitly (no implicit whole-slot default). See [validation rules 23 and 25](#compatibility-and-validation).</li><li>[`GetSynthesizedLocalRootSignature`](#id3d12programcommandsignature) return-object contract specified: the returned `ID3D12RootSignature*` is AddRef'd (caller releases), its lifetime is independent of the program command signature, and repeated calls are identity-stable.</li><li>[`pGlobalRootSignature`](#d3d12_program_command_signature_desc) presence condition completed ([validation rule 26](#compatibility-and-validation)): non-null is also required when any arg targets the global root signature, not only when associated shaders use global root signature bindings.</li><li>DDI: the synthesized local root signature handoff is documented. The runtime synthesizes the `ID3D12RootSignature` from the inline args and injects it as an ordinary `D3D12_LOCAL_ROOT_SIGNATURE` subobject; the driver treats it like an app-authored explicit local root signature.</li><li>Internal-consistency reconciliation: program-table local root arguments are described uniformly as the per-program-record portion (the bytes not overridden per-record) across all sites; inline multi-arg constants ordering and sizing rules completed ([validation rules 23-25](#compatibility-and-validation)); cross-references tidied.</li></ul>
v0.79|6/24/2026|<ul><li>**Rule 26 (`pGlobalRootSignature` presence) disambiguation.** Replaced the ambiguous 'uses global root signature bindings' phrasing with a precise 'has a global root signature in scope (an explicit `D3D12_GLOBAL_ROOT_SIGNATURE` subobject or a DXIL-embedded root signature, whether or not the shader references any of its parameters)' definition, applied across [validation rule 26](#compatibility-and-validation), the state-object-integration global-root-signature bullet, and the [`pGlobalRootSignature`](#d3d12_program_command_signature_desc) member-table row. Normative-text-only; the in-scope reading matches the state-object-association-overrides-DXIL semantics and the shared global-root-signature uniformity constraint.</li><li>**Program table [`ByteStride`](#d3d12_work_list_program_table_binding) 8-byte alignment.** `ByteStride` must now be a multiple of 8 bytes, so every array-indexed slot at `N * ByteStride` keeps its `D3D12_PROGRAM_IDENTIFIER` 8-byte aligned.</li><li>**Record-class determination made complementary.** A primary record is fully-inline when the program command signature has **no** `SOURCE_SECONDARY_RECORD` args (the exact complement of the hybrid condition), replacing the 'every arg is `SOURCE_PRIMARY_RECORD`' phrasing that left a record-byte-transparent `SOURCE_SYSTEM` arg such as `_INCREMENTING_CONSTANT` falling between fully-inline and hybrid. Both determination tables and the fully-inline byte-layout rows (now filtered to `SOURCE_PRIMARY_RECORD`, matching hybrid) updated. Clarification only; matches shipping behavior.</li></ul>
v0.80|7/4/2026|<ul><li>**Raytracing-class secondary-list validators defined.** The validator fires once per raytracing-class hybrid primary record using the single RTPSO-bound signature's `RecordValidationProgramTableIndex`, which must be `0` when that signature has no `SOURCE_SECONDARY_RECORD` args and uniform across the raytracing-class signatures reachable together.</li><li>**Broadcast strides.** `SecondaryRecordStrideInBytes == 0` and program-table `Table.StrideInBytes == 0` now both mean every index resolves to the record at the start address, matching raytracing shader tables. Non-zero strides keep their existing floors.</li><li>**Signature-selection validation area added** ([`SignatureSelectionValidationProgramTableIndex`](#d3d12_set_work_list_desc1)), running once per list before selection to range-check `SignatureIndex` and neutralize a bad list. Array-level because a per-signature validator is itself selected by the index it would check.</li><li>**Record pointers usable in data shaders** for GBV and conformance testing: [`_PROGRAM_TABLE_POINTER`](#_program_table_pointer), [`_PRIMARY_RECORD_POINTER`](#_primary_record_pointer) and the new [`_SECONDARY_RECORD_POINTER`](#_secondary_record_pointer) are valid in a data program command signature, bound per-execution, available at **Tier 1**. The header, primary-list and secondary-list pointers stay validator-only.</li><li>**Record-pointer executable-class scope.** `_PROGRAM_TABLE_POINTER` is graphics-class and compute-class only; the record pointers are valid on all classes.</li><li>**New [`_FIXED_DISPATCH`](#_fixed_dispatch) compute dispatch-trigger**, thread-group counts fixed on the arg. Validator dispatch grids are now declared this way, replacing the removed `RecordValidationDispatchGridX` and `ListValidationDispatchGridX` fields.</li><li>**Program command signatures are a compile-time specialization input**, associated with shader exports via `D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION`; link-step association is rejected.</li><li>**Local root argument sourcing clarified.** A descriptor table's record payload is the 8-byte `D3D12_GPU_DESCRIPTOR_HANDLE`; conventional local args on the explicit path are record or system sourced and draw un-overridden bytes from the LRA tail, with `_PROGRAM_TABLE_RECORD` implicit-path-only.</li><li>**Record-class complement completed** at `SecondaryRecordStrideInBytes`, and the [per-arg alignment table](#per-arg-natural-alignment) now lists each arg's record size alongside its alignment.</li></ul>
v0.81|7/9/2026|<ul><li>**Public contract corrections.** Documented `ID3D12ProgramCommandSignature::GetDesc()` and its object-lifetime-bound returned description; adopted the canonical `D3D12DDI_OPTIONS_DATA_WORK_LISTS` capability-data name; made the raytracing binding union arm an indirect `pRaytracing` payload for stable array-element extensibility; and reused standard GPU-VA meta-types for program-table, primary-list, and raytracing shader-table bindings.</li></ul>
v0.82|7/24/2026|<ul><li>**Raytracing continuation and program command signature scoping.** Tier 2 continuation slots may bind different RTPSO, PCS, and shader-table combinations; `SignatureIndex` selects each one-PCS raytracing work list signature and its paired binding. Every PCS across the signature array still shares one `pGlobalRootSignature`, matching the command list's single compute-root binding state across the full chain. PCS compatibility is scoped to the shaders a dispatch actually invokes, leaving unused shader-table entries unconstrained; mismatch is undefined behavior and diagnosing it requires GPU-based validation. Whole-RTPSO PCS uniformity is not required. This supersedes the v0.80 constraint that `RecordValidationProgramTableIndex` be uniform across the raytracing-class program command signatures reachable together: a raytracing work list signature now contains exactly one program command signature, and that one supplies the index. PCS associations do not change ordinary direct or indirect ray-dispatch semantics, so compatible shader identifiers and shader tables remain reusable.</li><li>**Work-Lists-specific ray dimensions argument.** Added `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS_DIMENSIONS` with a 12-byte `D3D12_DISPATCH_RAYS_DIMENSIONS` record payload. The existing `D3D12_INDIRECT_ARGUMENT_TYPE_DISPATCH_RAYS` remains the ExecuteIndirect full-`D3D12_DISPATCH_RAYS_DESC` argument and is not valid in a Work Lists PCS.</li></ul>
v0.83|8/20/2026|<ul><li>**Restatement corrections.** `RecordValidationProgramTableIndex` no longer equates having no `SOURCE_SECONDARY_RECORD` args with `SecondaryRecordStrideInBytes == 0`, which v0.80 separated by making a `0` stride the broadcast form. The condition becomes [rule 27](#compatibility-and-validation), scoped to raytracing-class because the validator fires only for *hybrid* raytracing-class records; graphics-class and compute-class signatures invoke it once per primary record and may designate one even when fully-inline, in which case the secondary-list pointer is null and the validator validates the primary record. The [`pRaytracingStateObject`](#d3d12_work_list_raytracing_binding) row and rule 19 attribute the shared global root signature to the program command signatures used together in one [`DispatchList`](#dispatchlist) call, covering the direct-bind and array-bind paths alike, name their enforcement points, and drop the description of `pGlobalRootSignature` as a work list signature member. Completes the v0.81 `pRaytracing` union-arm rename.</li><li>**Continuation clarifications.** [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) defers the whole of the *next* [`D3D12_DISPATCH_LIST_INPUT1`](#d3d12_dispatch_list_input1), not just the `NextDispatchList` field pointing at it, and that read happens after any [`_END_WITH_MEMORY_FLUSH`](#d3d12_dispatch_list_flags) the list requested. Zero `NumPrimaryRecords` is legal anywhere in a chain: no records execute, `ProgramInputs` is unread and unconstrained, and the list still counts against [`MaxGraphicsPrimaryLists`](#maxgraphicsprimarylists). Publishing to the next list never requires ordering a producer's own writes under either visibility option, since the wait rather than the flush is what stops the next list observing intermediate state; neither speaks to ordering within the current list. New [rule 28](#compatibility-and-validation): a producer must publish by coherent writes or by the flush, and doing neither is undefined and undiagnosable. The coherent write is what publishes; `DeviceMemoryBarrier` orders within a shader, and is neither a publication mechanism nor required after the final store.</li></ul>
v0.84|8/21/2026|<ul><li>Added introductory diagrams.</li><li>In [Open Issues](#open-issues) listed we need to consider the option for Work Lists to change states like primitive topology, stencil ref etc., perhaps in a future release to give more time, and/or scoped to the most critical to limit complexity.</li></ul>
v0.85|8/22/2026|<ul><li>**Moving to the next list does not always need a barrier.** *(Withdrawn in v0.851; retained for history. Record retirement does not sequence a continuation, and a producer sets the wait whatever its class, per [rule 13](#compatibility-and-validation).)* If a graphics-class list runs its records in order, the next list starts once the last record finishes, and `NextDispatchList` is read at that point. Nothing else has to finish first, so work that was already running when [`DispatchList1`](#dispatchlist1) was called keeps going. A list whose records have no defined order still needs [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags). Applications set the same flags as before. What changed is why: an in-order list is sequenced by its own last record retiring, rather than by a wait the spec supplied on its behalf.</li><li>**The wait is no longer implied, and covers more when set.** *(The clause "and does not need it, since the sequencing above already orders the chain" was withdrawn in v0.851; the rest of this bullet stands.)* An in-order graphics-class list no longer supplies [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) implicitly, and does not need it, since the sequencing above already orders the chain. A list that sets it explicitly gets a wider barrier than v0.84 described: v0.84 scoped it to the work the list itself launched, and it now covers all preceding work in the command list, which is what [`D3D12_BARRIER_SYNC_ALL`](D3D12EnhancedBarriers.md#d3d12_barrier_sync_all) describes.</li><li>**The flush no longer requires the wait.** [`_END_WITH_MEMORY_FLUSH`](#d3d12_dispatch_list_flags) may now be set on its own. It says when this list's writes become visible. The wait says what is ordered after them. It now states that it applies to shader writes, including [ROVs](RasterOrderViews.md#semantics), and not to output-merger results.</li><li>**Out-of-order scope.** [`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) is now stated to apply across records and the executions they drive, and not within an execution.</li><li>**Producer code.** Authoring `NextDispatchList` is now described as correctness-critical rather than security-critical.</li><li>**New [Open Issues](#open-issues).** Whether the flag should also relax ordering within an execution, and whether output-merger results stay coherent across a list boundary.</li></ul>
v0.851|8/25/2026|<ul><li>**In-order no longer advances the chain.** v0.85 said an in-order graphics list's `NextDispatchList` is read after its last record retires, so the chain moved on with no barrier. Withdrawn. Record ordering says when records *retire*, while a continuation is about when the next list *launches*. A list whose shaders write the next list, or data it reads, now sets [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags), whatever its class. A chain already in place needs no wait.</li><li>**The next list's flags decide what happens at a boundary.** An implementation reads only the flags of the list it is starting. An ordered list lands after work already in flight and may retire it first, so rasterization and output-merger results stay in submission order with no flag. An unordered list may overtake, and is pinned only where what follows is itself ordered. Anything a shader reads is the exception and still needs the wait. All four transitions are spelled out in the flag description. Because the next list, when ordered, may retire outstanding work, the guarantee holds without knowing what the previous list did, so the v0.85 open issue asking whether hardware provides it is removed.</li><li>**[`_ALLOW_OUT_OF_ORDER_GRAPHICS`](#d3d12_dispatch_list_flags) also decides whether a boundary may serialize**, where it used to be about rasterization order within a list only.</li><li>**The flags are the two halves of a barrier.** The wait is the sync half, with [`D3D12_BARRIER_SYNC_ALL`](D3D12EnhancedBarriers.md#d3d12_barrier_sync_all) on both sides. The flush is the access half, over shader UAV writes. Setting both is a global barrier at the end of the list. Two new [Open Issues](#open-issues) cover the exact access scope and how each flag alone would be expressed.</li><li>**Follow-through.** The overview stated the producer requirement correctly and then contradicted it in the sketch walkthrough; the walkthrough now matches. The shader-managed publication note credits the wait that sequences a producer, and the v0.85 row above is marked where it still read as current.</li></ul>
v0.852|9/11/2026|<ul><li>**Consistent record shape.** [`CreateWorkListSignature`](#createworklistsignature) requires all contained program command signatures to be fully inline or all hybrid, without a new flag. Different work list signatures may use different shapes.</li><li>**Contiguous primary records.** [Dispatch input headers](#dispatch-input-layout) use `NumPrimaryRecords` and 32-bit `PrimaryRecordStrideInBytes`, with primary records immediately following the 16-byte Tier 1 or 24-byte Tier 2 header. API, HLSL, DDI and validation follow the new layout.</li><li>**CPU-side dispatch descriptors.** [`DispatchList`](#dispatchlist) and [`DispatchList1`](#dispatchlist1) take [`D3D12_DISPATCH_LIST_DESC`](#d3d12_dispatch_list_desc) and [`D3D12_DISPATCH_LIST_DESC1`](#d3d12_dispatch_list_desc1) pointers instead of scalar arguments; DDI entry points mirror the change.</li><li>**Primary-record limits.** [Bounds](#primary-record-limits) are `MaxPrimaryRecords` for Tier 1 and per-list graphics, compute and raytracing maxima for Tier 2, fixed across continuations. [`MaxGraphicsPrimaryLists`](#maxgraphicsprimarylists) remains a separate graphics-list-count bound.</li></ul>
v0.853|9/28/2026|<ul><li>**[PCS-owned argument description.](#d3d12_program_command_signature_argument_desc)** Renamed `D3D12_WORK_LIST_ARGUMENT_DESC` to `D3D12_PROGRAM_COMMAND_SIGNATURE_ARGUMENT_DESC` and its DDI mirror to reflect PCS ownership; no argument-layout change.</li><li>**[Progress and timing.](#progress-and-timing-instrumentation)** Added record and list `_WRITE_BUFFER_IMMEDIATE` / `_TIMESTAMP_QUERY` observations. Fully-inline primaries observe one execution; hybrid primaries observe the entire batch and secondaries each observe one execution. Both sources may coexist, with [per-source unique, ordered, contiguous diagnostics](#multiple-operations); enabled list-array pairs remain unique without an order restriction. Empty record scopes skip by default unless the work list signature opts in; list `END` requires the current header wait. Actually written samples within one list share a logical timebase; query binding, validity, and neutralization rules are specified.</li><li>**[Dispatch layouts and controls.](#dispatch-input-layout)** List instrumentation extends Tier 1 and Tier 2 GPU headers to 24 and 40 bytes. Both use [shared out-of-order, wait, and flush flags](#d3d12_dispatch_list_flags), with continuation legal only on `DispatchList1`; per-list waits and next-input publication/deferral retain their defined scope.</li><li>**Record size and tool headroom.** The combined minimum packed primary-plus-secondary footprint follows the [device's shader-instrumentation mode](#record-argument-footprint-limit), using the existing `ID3D12Tools::EnableShaderInstrumentation` control for expanded capacity. Larger app-selected strides and backed trailing record data remain legal.</li></ul>
v0.854|10/19/2026|<ul><li>**[Incrementing constants are limited per PCS, not per work list signature.](#incrementing-constant-semantics)** Lifted the work-list-signature-wide restriction: multiple program command signatures may each contain one incrementing constant and independently choose `NONE` or `RESET_PER_SECONDARY_LIST`, subject to existing class, shape, and root-binding uniformity. Each PCS still permits at most one incrementing-constant argument total, regardless of flags, destination, or binding.</li><li>**Structural indexing clarified.** Every logical execution contributes to the list-wide index, including executions with no incrementing constant. Reset mode selects the current secondary-list index without resetting the global ordinal; mixed A/B/A batches illustrate this. Array-order numbering is independent of scheduling, and every new list starts fresh. No API/DDI layout or feature-version change.</li></ul>
v0.855|10/21/2026|<ul><li>**[Instrumentation subset packing clarified.](#multiple-operations)** Omitted record instrumentation pairs reserve no payload bytes or slots. Aligned the allowed-pair table with the existing canonical relative record order and added a compact immediate-write `END` plus timestamp `END` example. Natural alignment, per-source filtering and contiguity, record-stride rounding, and unordered list-scope operation arrays are unchanged; no API/DDI layout or behavior change.</li></ul>
v0.856|11/2/2026|<ul><li>Clarified instrumentation and timestamp-duration comparisons, and defined the argument order for secondary-sourced draw, indexed-draw, and mesh-dispatch arguments.</li></ul>
v0.857|11/13/2026|<ul><li>Permitted non-consuming fetches of skipped record instrumentation payloads within valid record backing.</li><li>Scoped header waits to the current and earlier lists of the same call, with continuation-only after-scope; command-list barriers express dependencies on ordinary work outside the call.</li></ul>
v0.858|11/30/2026|<ul><li>Explicit local root signatures are checked when a state object resolves them, per program: presence, `RootParameterIndex` range, argument/slot type, and constant sizing ([rule 36](#compatibility-and-validation)). [Rule 25](#compatibility-and-validation) now requires argument types to match their root parameter types, and limits its creation-time checks to root signatures the program command signature can see.</li><li>Separate programs that share a program command signature or program table may use different compatible explicit local root signatures. Local root signatures are outside `SubobjectMask`. Rule 36 checks the finally resolved association, whether API- or DXIL-defined. Partial programs are checked when constructed. A generic program whose shaders' association a collection defers is checked where the generic program is defined.</li><li>Constant ranges are bounded without integer wraparound, and duplicate explicit-local indices on non-constant args are rejected at program command signature creation.</li></ul>
v0.859|12/3/2026|<ul><li>Dispatch-trigger and IA-binding arguments now require `Binding == _NOT_APPLICABLE`, as instrumentation arguments already did, instead of ignoring `Binding`. [Rule 25(h)](#compatibility-and-validation) lists the required `Binding` for every argument type. The example's `_DRAW` argument now uses `_NOT_APPLICABLE`.</li></ul>
v0.86|12/4/2026|<ul><li>Clarified that a continuation without [`_END_WITH_WAIT_FOR_COMPLETION`](#d3d12_dispatch_list_flags) does not order the launch of the two lists' records. The next list's records may start launching before all of the current list's records have launched. See [Next-list pointer semantics](#next-list-pointer-semantics).</li><li>A graphics-class list that leaves `_ALLOW_OUT_OF_ORDER_GRAPHICS` clear keeps its rasterization and output-merger results after those of every earlier graphics record, including records of an earlier list that have not launched yet. The boundary rule previously named only work already in flight.</li><li>A null `NextDispatchList` stops traversal. The `DispatchList1` call completes only after every list it ran has retired, not just the final one.</li><li>`D3D12_INCREMENTING_CONSTANT_FLAG_RESET_PER_SECONDARY_LIST` on a fully-inline program command signature is now rejected at creation ([rule 25(i)](#compatibility-and-validation)). The spec previously said both that the flag is valid only on hybrid signatures and that it has no effect on fully-inline ones.</li></ul>
v0.861|12/9/2026|<ul><li>Readability pass with no normative changes. Dense prose is shorter and plainer, and summaries, diagram captions, and example comments now match the rules they describe. The in-text ASCII diagrams are corrected, and one comment in the API declarations is fixed. Rules, API and DDI declarations, and example code are otherwise unchanged.</li></ul>
v0.862|12/17/2026|<ul><li>Hybrid program command signatures now require a nonzero, 8-byte-aligned secondary-record stride at least as large as the minimum packed size, checked at creation. Fully-inline signatures still require zero. Program-table and validation-table broadcast are unchanged.</li><li>Clarified descriptor-specific alignment and access requirements for system-generated pointers, including root CBVs' 256-byte address alignment and 64 KiB read span. Creation rejects the dual-CBV combination of Tier 2 header and primary-list pointers because they are 40 bytes apart. Validators support arbitrary legal layouts with root SRVs or UAVs.</li><li>Distinguished [application shader reads from implementation-managed validator access](#resource-states-and-synchronization), including UAV repairs.</li></ul>
