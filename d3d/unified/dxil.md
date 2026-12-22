<a id="dxil"></a>

# DXIL reference

DXIL is the intermediate representation consumed by driver shader compilers.
It uses a subset of LLVM intermediate representation (IR), encoded as LLVM
bitcode. Shader operations use LLVM instructions and `dx.op` function calls.
Metadata describes shader models, entry points, signatures, resources and
additional shader properties.

- [Versioning](#versioning)
- [General issues](#program-organization)
- [Type system](#type-system)
- [Shader properties](#shader-properties)
- [Signatures](#signatures)
- [Resources](#shader-resources)
- [Operations](#operations)
  - [Opcode and availability index](#opcode-index)
- [Validation](#validation)
- [Libraries and linking](#modules-and-linking)
- [Container format](#container-format)

<a id="versioning"></a>

## Versioning

There are three versioning mechanisms in DXIL shaders: shader model, DXIL version, and LLVM bitcode version.

At a high-level, the shader model describes the target execution model and environment.

DXIL defines the rules for expressing Direct3D shader programs using a subset of standard LLVM IR. LLVM IR has three equivalent forms: human-readable, binary (bitcode), and in-memory. DXIL programs are encoded using a subset of LLVM IR bitcode format. This document uses only human-readable form to describe DXIL.

DXIL versioning allows for changes to the rules over time. The LLVM bitcode version is currently fixed at LLVM 3.7 for all DXIL versions.

A given DXIL version can support up to the latest shader model defined at the time that DXIL version was finalized. However, the DXIL version for a shader is typically set based on the shader model to ensure that any device supporting that particular shader model will be able to interpret the DXIL properly, without needing to know about any newer DXIL versions.

<a id="shader-model"></a>

### Shader model

The shader model in DXIL is similar to DXBC shader model. A shader model specifies the execution model, the set of capabilities that shader instructions can use and the constraints that a shader program must adhere to.

The shader model is specified as a named metadata in DXIL:

```llvm
!dx.shaderModel = !{ !0 }
!0 = !{ !"<shaderModelName>", i32 <major>, i32 <minor> }
```

The shader model metadata uses these profile names:

| Shader kind | Profile name | Minimum shader model |
| --- | --- | --- |
| Vertex | `vs` | 6.0 |
| Hull | `hs` | 6.0 |
| Domain | `ds` | 6.0 |
| Geometry | `gs` | 6.0 |
| Pixel | `ps` | 6.0 |
| Compute | `cs` | 6.0 |
| Library | `lib` | 6.3 |
| Mesh | `ms` | 6.5 |
| Amplification | `as` | 6.5 |

Raytracing and node entry functions are represented in libraries. Their
entry function properties identify the shader kind.

The DXIL validator ensures that DXIL conforms to the specified shader model.

<a id="dxil-version"></a>

### DXIL version

DXIL version has major and minor versions that are specified as named metadata:

```llvm
!dx.version = !{ !0 }
!0 = !{ i32 <major>, i32 <minor> }
```

DXIL version must be declared exactly once per LLVM module (translation unit) and is valid for the entire module.

For Shader Models 6.0 through 6.10, the corresponding DXIL versions are 1.0
through 1.10. The module declares its DXIL version in `dx.version`.
The validator version is recorded separately in `dx.valver`:

```llvm
!dx.valver = !{!0}
!0 = !{i32 <major>, i32 <minor>}
```

The validator version identifies the validation rules used for the module.
[Shader model support](devices-and-capabilities.md#shader-model-negotiation) and the
capabilities required by the shader determine D3D12 device acceptance.
The bitcode version is not a D3D12 capability version.

<a id="dxil-1-1-changes"></a>
<a id="dxil-1-2-changes"></a>
<a id="version-contributions"></a>

### Version contributions

The following table locates the principal representation additions. The
[operation index](#opcode-and-availability-index) and individual references
give operation and overload availability.

| DXIL | Shader model | Representation contributions |
| --- | --- | --- |
| 1.0 | 6.0 | LLVM-based program representation, signatures, resource operations, wave operations and 64-bit integer operations. |
| 1.1 | 6.1 | [`ViewID`](#viewid), [`AttributeAtVertex`](#attributeatvertex), barycentric inputs and the `ILDN` debug-name part. |
| 1.2 | 6.2 | [Native 16-bit mode](#native-low-precision), [`RawBufferLoad`](#rawbufferload), [`RawBufferStore`](#rawbufferstore) and the [FP32 denormal-mode attribute](#function-attributes). |
| 1.3 | 6.3 | [Library representation](#modules-and-linking), [raytracing operations](#raytracing-operations-and-system-values) and 64-bit raw buffer load/store overloads. |
| 1.4 | 6.4 | Packed integer and half dot products, and the shading-rate semantic. |
| 1.5 | 6.5 | [Mesh and amplification operations](#compute-amplification-and-mesh-operations), [inline ray queries](#inline-ray-query), [sampler feedback](#sampler-feedback-instructions), wave matching and multiprefix operations. |
| 1.6 | 6.6 | 64-bit atomic operations, [direct descriptor heap handles](#createhandlefromheap), [requested wave size](#wave-size-properties) and compute-model derivatives. |
| 1.7 | 6.7 | Advanced texture operations, multisampled UAV stores and native [`QuadVote`](#quad-vote). |
| 1.8 | 6.8 | [Node metadata](#node-metadata) and [record operations](#node-records-and-output-allocation), ranged wave size, comparison sampling with gradient or bias, and extended draw identifiers. |
| 1.9 | 6.9 | [Native vectors](#native-vectors), [shader execution reordering](#shader-execution-reordering) and [`AllocateRayQuery2`](#allocaterayquery2). |
| 1.10 | 6.10 | [Linear algebra](#linear-algebra-operations), [group wave queries](#getgroupwaveindex), cluster IDs, [triangle positions](#triangle-position-results), [debugging operations](#debugging-operations) and the [groupshared limit property](#groupshared-limit). |

<a id="llvm-bitcode-version"></a>

### LLVM bitcode version

The current version of DXIL is based on LLVM bitcode v3.7. This encoding is necessarily implied by something outside the DXIL module.

<a id="program-organization"></a>

## General issues

<a id="terminology"></a>

### Terminology
Resource refers to one of the following:

* SRV - shader resource view (read-only)
* UAV - unordered access view (read-write)
* CBV - constant buffer view (read-only)
* Sampler

Intrinsics typically refer to operations missing in the core LLVM IR. DXIL represents HLSL built-in functions (also called intrinsics) not as LLVM intrinsics, but rather as external function calls.

The [common DXIL program model](common-shader-internals.md#dxil-model)
defines values, storage and control flow. Stage execution is described by
[vertex processing](vertex-processing.md),
[hull and domain processing](tessellation.md#dxil-hull-processing),
[geometry processing](geometry-shaders-and-stream-output.md),
[pixel processing](pixel-shaders.md#representations),
[compute](compute.md#dxil-compute),
[amplification and mesh processing](amplification-and-mesh-shaders.md#dxil-stage-model),
[raytracing](raytracing-pipelines.md#shaders) and
[work graph nodes](work-graphs.md#node-and-record-object-semantics-in-dxil).

<a id="storage-representation"></a>
<a id="address-spaces"></a>

### Memory accesses and address spaces

DXIL uses typed LLVM pointers for thread-local allocations, groupshared
allocations and node records. `alloca` creates thread-local storage in
address space 0. Global variables represent groupshared storage in address
space 3. `GetNodeRecordPtr` returns a record pointer in address space 6.
Pointers use the 32-bit representation.

Shader resource access uses handles and the resource intrinsics.
`getelementptr` computes addresses within pointer-addressable storage.
`ptrtoint` and `inttoptr` are not permitted DXIL instructions.

The [native vector storage and indexing rules](common-shader-internals.md#dxil-vector-storage)
apply to vector-containing allocations.

<a id="immediate-constant-buffer"></a>

#### Immediate constant buffer


There is no immediate constant buffer in DXIL. Instead, indexable constants are represented via LLVM global initialized constants.


<a id="groupshared-memory"></a>

#### Groupshared memory


Groupshared variables are linear allocations declared as globals in `addrspace(3)`. The optimizer leaves the allocations separate. The driver compiler may group them. Loads and stores use pointers into these allocations. See [groupshared allocation limits](#groupshared-limit).


<a id="indexable-threadlocal-memory"></a>

#### Indexable threadlocal memory

Indexable threadlocal memory (DXBC x-registers) is linear in DXIL. Threadlocal variables are "declared" via alloca instructions. Threadlocal variables are assumed to reside in addrspace(0). The variables are not allocated into some memory pool; the driver compiler can do this, if desired. Accesses to threadlocal variables occur via pointer load/store instructions.

<a id="ir-control-flow"></a>

### SSA values and control flow

There is no limit on the number of virtual values in DXIL. The IR is guaranteed to be in an SSA form. For optimized shaders, the optimizer will run -mem2reg LLVM pass as well as perform other memory to register promotions if profitable.

<a id="control-flow-restrictions"></a>

### Control-flow restrictions

The DXIL control-flow graph must be reducible, as checked by T1-T2 test.
DXIL allows fall-through for switch label blocks.

<a id="functions"></a>

### Functions

DXIL supports functions and call instructions. Recursion is not allowed.
The DXIL validator enforces this.

The functions are regular LLVM functions. Parameters can be passed by-value or by-reference. The functions are to facilitate separate compilation for big, complex shaders. However, driver compilers are free to inline functions as they see fit.

<a id="function-attributes"></a>

#### Function attributes

In DXIL, only two string function attributes are permitted: 'waveops-include-helper-lanes' and 'fp32-denorm-mode'.

'fp32-denorm-mode' is employed to define the denorm mode for the function. The possible values for this attribute can be 'any', 'preserve', or 'ftz'.

<a id="helper-feature"></a>

The [`WaveOpsIncludeHelperLanes`](pixel-shaders.md#helper-attribute) attribute is recorded as the `waveops-include-helper-lanes` DXIL function attribute.

See [Wave helper participation](pixel-shaders.md#wave-helper-participation).

<a id="identifiers"></a>

### Identifiers

DXIL identifiers must conform to LLVM IR identifier rules.

Identifier mangling rules are the ones used by Clang 3.7 with the HLSL target.

The following identifier prefixes are reserved:

* dx.*, dxil.*
* llvm.dx.*, llvm.dxil.*

<a id="shader-restrictions"></a>

### Shader restrictions

There is no support for the following in DXIL:

* recursion
* exceptions
* indirect function calls and dynamic dispatch

<a id="entry-points"></a>

### Entry points

The `dx.entryPoints` metadata specifies a list of entry point records,
one for each entry point. Non-library shader modules specify exactly one
entry point.

Each entry point metadata record specifies:

* reference to the entry point function global symbol
* unmangled name
* list of signatures
* list of resources
* list of tag-value pairs of shader capabilities and other properties

A `null` value specifies absence of a particular node.

```llvm
!dx.entryPoints = !{!0}
!0 = !{void ()* @main, !"main", !1, !2, !3}
```

Shader capabilities are properties that are additional to properties dictated
by shader model. The list is organized as pairs of `i32` tag, followed
immediately by the value itself.

<a id="hull-shader-representation"></a>

### Hull shader function references

The hull entry record references the control point function. Its
[`kDxilHSStateTag` property](#hull-shader-properties) references the patch
constant function. The [hull data-flow model](tessellation.md#dxil-hull-data-flow)
defines the relationship between the two functions.
Signature element IDs in `LoadInput`, `StoreOutput`,
`LoadOutputControlPoint`, `LoadPatchConstant` and `StorePatchConstant`
refer to the corresponding input, output or patch constant signature.

<a id="type-system"></a>

## Type system

<a id="primitive-types"></a>

### Primitive types

The following types are supported:

* `void`
* `metadata`
* `i1`, `i8`, `i16`, `i32`, `i64`
* `half`, `float`, `double`

<a id="native-vectors"></a>

### Native vector intrinsics

Vector representation, storage, indexing and availability are defined in [Common shader internals](common-shader-internals.md#dxil-vectors).

- [RawBufferVectorLoad](#rawbuffervectorload) and [RawBufferVectorStore](#rawbuffervectorstore)
- [Intrinsic overloads](#dxil-vector-elementwise)
- [VectorReduceAnd](#vectorreduceand), [VectorReduceOr](#vectorreduceor) and [FDot](#fdot)
- [Validation](#dxil-vector-validation)

<a id="aggregate-types"></a>

### Aggregates and conversions

Ordinary HLSL matrices are lowered before scalar DXIL operations.
[Linear algebra matrices](#linear-algebra-matrix-types) use typed matrix
values. Original
matrix and user-defined layouts may remain in declarations and type
annotations for reflection and debugging. Resource operations use helper
structures to group results. `extractvalue` decomposes these results.

Ordinary scalar array accesses use one-dimensional arrays of primitive types.
The [native vector storage rules](common-shader-internals.md#dxil-vector-storage)
also permit arrays of native vectors. Complex source layouts may remain in
declarations for reflection and debugging.

Explicit conversions between types are supported via LLVM instructions.

<a id="linear-algebra-matrix-types"></a>

### Linear algebra matrix types

SM6.10 linear algebra operations use typed matrix values. A matrix type
identifies its component format, row and column dimensions, use and scope.
The type name encodes these parameters after `C`, `M`, `N`, `U` and `S`,
respectively. For example:

```llvm
%dx.types.LinAlgMatrixC8M16N16U0S1 = type { i8* }
!dx.targetTypes = !{!0}
!0 = !{%dx.types.LinAlgMatrixC8M16N16U0S1 undef,
       i32 8, i32 16, i32 16, i32 0, i32 1}
```

This example describes a 16-by-16 matrix with `F16` components, use `A`
and scope `Wave`. Each `dx.targetTypes` record starts with an `undef` value
of the matrix type, followed by its component type, M dimension, N
dimension, use and scope.

The pointer field represents an opaque matrix value. The driver compiler
replaces that representation during lowering.

Copying a matrix copies its value.
[Operations](#linear-algebra-operations) that create or modify a matrix
return a new matrix value and do not modify their operands. A matrix
must not be bitcast to another type. Implementations must track matrix
values through array storage and selection, `phi` and `select`. Each
matrix operand and result type requires a `dx.targetTypes` record.

The [use](#matrixuse) determines which dimension of a factor is the
inner dimension `K` of a matrix product. It is the column count of an
`A` matrix and the row count of a `B` matrix. For `Thread` and `Wave`
[scope](#matrixscope), `K` must be in the range 4 through 128. For
`ThreadGroup` scope the range is 1 through 1024. These limits do not
apply to an `Accumulator` matrix. Supported dimensions and
[component combinations](#linear-algebra-arithmetic) depend on the device.

A `Thread` matrix behaves as a separate value for each thread. Its
operations can execute in divergent control flow in any shader stage.
A `Wave` or `ThreadGroup` matrix represents one value uniform across
the wave or thread group, respectively. Operations on these matrices
require a compute shader. Unless an operation specifies an exception,
all threads in the matrix scope must participate in uniform control
flow. The operation implicitly synchronizes execution within that scope.
Calling it in divergent control flow within the scope is undefined.
Cross-thread dependencies on memory can still require explicit barriers.

<a id="matrixuse"></a>

#### MatrixUse

```cpp
enum class MatrixUse : uint32_t {
  A = 0,
  B = 1,
  Accumulator = 2,
};
```

<a id="matrixscope"></a>

#### MatrixScope

```cpp
enum class MatrixScope : uint32_t {
  Thread = 0,
  Wave = 1,
  ThreadGroup = 2,
};
```

<a id="matrixlayout"></a>

#### MatrixLayout

```cpp
enum class MatrixLayout : uint32_t {
  RowMajor = 0,
  ColumnMajor = 1,
  MulOptimal = 2,
  MulOptimalTranspose = 3,
  OuterProductOptimal = 4,
  OuterProductOptimalTranspose = 5,
};
```

<a id="metadata-enumerations"></a>
<a id="componenttype"></a>

### Component type encodings

```cpp
enum class ComponentType : uint32_t {
  Invalid = 0,
  I1 = 1,
  I16 = 2,
  U16 = 3,
  I32 = 4,
  U32 = 5,
  I64 = 6,
  U64 = 7,
  F16 = 8,
  F32 = 9,
  F64 = 10,
  SNormF16 = 11,
  UNormF16 = 12,
  SNormF32 = 13,
  UNormF32 = 14,
  SNormF64 = 15,
  UNormF64 = 16,
  PackedS8x32 = 17,
  PackedU8x32 = 18,
  I8 = 19,
  U8 = 20,
  F8_E4M3FN = 21,
  F8_E5M2 = 22,
  BFloat16 = 23,
  LastEntry
};
```

<a id="type-annotations"></a>

### Type annotations

User-defined types are annotated in DXIL to 'attach' additional properties to structure fields. For example, DXIL may contain type annotations of structures and functions for reflection purposes:

```hlsl
namespace MyNameSpace {
  struct MyType {
      float field1;
      int2 field2;
  };
}

float main(float col : COLOR) : SV_Target {
  return col;
}
```

```llvm
!dx.typeAnnotations = !{!3, !7}
!3 = !{i32 0, %"struct.MyNameSpace::MyType" undef, !4}
!4 = !{i32 12, !5, !6}
!5 = !{i32 6, !"field1", i32 3, i32 0, i32 7, i32 9}
!6 = !{i32 6, !"field2", i32 3, i32 4, i32 7, i32 4}
!7 = !{i32 1, void (float, float*)* @"main", !8}
!8 = !{!9, !11, !14}
!9 = !{i32 0, !10, !10}
!10 = !{}
!11 = !{i32 0, !12, !13}
!12 = !{i32 4, !"COLOR", i32 7, i32 9}
!13 = !{i32 0}
!14 = !{i32 1, !15, !13}
!15 = !{i32 4, !"SV_Target", i32 7, i32 9}
```

The type/field annotation metadata hierarchy recursively mimics LLVM type hierarchy.
dx.typeAnnotations is a metadata of type annotation nodes, where each node represents type annotation of a certain type:

```llvm
!dx.typeAnnotations = !{!3, !7}
```

For each **type annotation** node, the first value represents the type of the annotation:

```llvm
!3 = !{i32 0, %"struct.MyNameSpace::MyType" undef, !4}
!7 = !{i32 1, void (float, float*)* @"main", !8}
```

| Idx | Type |
| --- | --- |
| 0 | Structure Annotation |
| 1 | Function Annotation |


The second operand identifies the annotated structure or function. In the example, `!3` uses an `undef` value of the structure type and `!7` references `main`. The third operand contains the annotation.


#### Structure annotation

A structure annotation starts with the size of the structure in bytes, followed by the list of field annotations:

```llvm
!4 = !{i32 12, !5, !6}
!5 = !{i32 6, !"field1", i32 3, i32 0, i32 7, i32 9}
!6 = !{i32 6, !"field2", i32 3, i32 4, i32 7, i32 4}
```

For DXIL 1.5 and later, structure annotations may append a template argument
property list. Type template arguments carry an `undef` value of that
type. Integral template arguments carry an `i64` value.

#### Field annotation


Each field annotation consists of tag-value pairs. The tag identifies the property that follows it. For example, `!5` above gives the field name (6), constant buffer offset (3) and component type (7).


| Tag | `DxilMDHelper` constant | Meaning |
| --- | --- | --- |
| 0 | `kDxilFieldAnnotationSNormTag` | SNorm |
| 1 | `kDxilFieldAnnotationUNormTag` | UNorm |
| 2 | `kDxilFieldAnnotationMatrixTag` | Matrix |
| 3 | `kDxilFieldAnnotationCBufferOffsetTag` | Constant buffer offset |
| 4 | `kDxilFieldAnnotationSemanticStringTag` | Semantic string |
| 5 | `kDxilFieldAnnotationInterpolationModeTag` | Interpolation mode |
| 6 | `kDxilFieldAnnotationFieldNameTag` | Field name |
| 7 | `kDxilFieldAnnotationCompTypeTag` | Component type |
| 8 | `kDxilFieldAnnotationPreciseTag` | Precise |
| 9 | `kDxilFieldAnnotationCBUsedTag` | Constant buffer usage |
| 10 | `kDxilFieldAnnotationResPropTag` | Resource properties |
| 11 | `kDxilFieldAnnotationBitFieldsTag` | Bit fields |
| 12 | `kDxilFieldAnnotationBitFieldWidthTag` | Bit field width |
| 13 | `kDxilFieldAnnotationVectorSizeTag` | Vector size |

#### Function annotation

A function annotation is a series of parameter annotations:

```llvm
!7 = !{i32 1, void (float, float*)* @"main", !8}
!8 = !{!9, !11, !14}
```

#### Parameter annotation

Each parameter annotation contains Input/Output type, field annotation, and semantic index:

```llvm
!9 = !{i32 0, !10, !10}
!10 = !{}
!11 = !{i32 0, !12, !13}
!12 = !{i32 4, !"COLOR", i32 7, i32 9}
!13 = !{i32 0}
!14 = !{i32 1, !15, !13}
!15 = !{i32 4, !"SV_Target", i32 7, i32 9}
```

#### Payload annotations

Payload annotations use `dx.dxrPayloadAnnotations` metadata.
Their access masks encode the
[payload access qualifiers](raytracing-pipelines.md#payload-access-qualifiers).

<a id="shader-properties"></a>

## Shader properties and capabilities

<a id="entry-point-properties"></a>


The last field of an [entry point record](#entry-points) contains the shader properties as tag-value pairs.


<a id="property-tags"></a>

### Property tag encoding

| Tag | `DxilMDHelper` constant | Value |
| --- | --- | --- |
| 0 | `kDxilShaderFlagsTag` | [Shader flags](#shader-flags) |
| 1 | `kDxilGSStateTag` | [Geometry shader state](#geometry-shader-properties) |
| 2 | `kDxilDSStateTag` | [Domain shader state](#domain-shader-properties) |
| 3 | `kDxilHSStateTag` | [Hull shader state](#hull-shader-properties) |
| 4 | `kDxilNumThreadsTag` | [Thread group dimensions](#group-stage-properties) |
| 5 | `kDxilAutoBindingSpaceTag` | Register space for automatic resource binding (a tuple containing one `i32`) |
| 6 | `kDxilRayPayloadSizeTag` | Ray payload size in bytes (`i32`) |
| 7 | `kDxilRayAttribSizeTag` | Intersection attribute size in bytes (`i32`) |
| 8 | `kDxilShaderKindTag` | [Shader kind](#shaderkind) of a library entry (`i32`) |
| 9 | `kDxilMSStateTag` | [Mesh shader state](#group-stage-properties) |
| 10 | `kDxilASStateTag` | [Amplification shader state](#group-stage-properties) |
| 11 | `kDxilWaveSizeTag` | [Fixed wave size](#wave-size-properties) |
| 12 | `kDxilEntryRootSigTag` | Serialized [root signature](binding.md#root-signatures) bytes |
| 13 | `kDxilNodeLaunchTypeTag` | [Node launch type](#nodelaunchtype) |
| 14 | `kDxilNodeIsProgramEntryTag` | [Whether the node is a program entry](#node-metadata) |
| 15 | `kDxilNodeIdTag` | [Node ID](#node-metadata) |
| 16 | `kDxilNodeLocalRootArgumentsTableIndexTag` | [Local root arguments table index](#node-metadata) |
| 17 | `kDxilShareInputOfTag` | [ID of the node whose input is shared](#node-metadata) |
| 18 | `kDxilNodeDispatchGridTag` | [Dispatch grid dimensions](#node-metadata) |
| 19 | `kDxilNodeMaxRecursionDepthTag` | [Maximum node recursion depth](#node-metadata) |
| 20 | `kDxilNodeInputsTag` | [Node inputs](#node-inputs-and-outputs) |
| 21 | `kDxilNodeOutputsTag` | [Node outputs](#node-inputs-and-outputs) |
| 22 | `kDxilNodeMaxDispatchGridTag` | [Maximum dispatch grid dimensions](#node-metadata) |
| 23 | `kDxilRangedWaveSizeTag` | [Wave size range](#wave-size-properties) |
| 24 | `kDxilGroupSharedLimitTag` | [Groupshared allocation limit](#groupshared-limit) |

<a id="shaderkind"></a>

#### ShaderKind

```cpp
enum class ShaderKind {
  Pixel = 0,
  Vertex,
  Geometry,
  Hull,
  Domain,
  Compute,
  Library,
  RayGeneration,
  Intersection,
  AnyHit,
  ClosestHit,
  Miss,
  Callable,
  Mesh,
  Amplification,
  Node,
  Invalid,

  // Last* values identify the last shader kind recognized by the highest
  // validator version before additional kinds were added.
  Last_1_2 = Compute,
  Last_1_4 = Callable,
  Last_1_7 = Amplification,
  Last_1_8 = Node,
  LastValid = Last_1_8,
};
```

<a id="shader-flags"></a>

### Shader flags

Shaders have additional flags that convey their capabilities via a tag-value pair with tag kDxilShaderFlagsTag (0), followed by an i64 bitmask integer. The bits have the following meaning, Shader Model requirements, and criteria for being set:

| Bit | SM | Description | Criteria to set shader flag |
| --- | --- | --- | --- |
| 0 |  | Disable shader optimizations | Command-line flag `/Od` is provided to DXC |
| 1 |  | Disable math refactoring | Only used in Dxilconv; corresponds to `~D3D10_SB_GLOBAL_FLAG_REFACTORING_ALLOWED` in DXBC |
| 2 |  | Double-precision floating point | Use of the double data type |
| 3 |  | Force early depth-stencil test | Shader is a pixel shader, and the `[earlydepthstencil]` attribute is present in the HLSL source |
| 4 |  | Raw and Structured buffers | Use of RawBuffer or StructuredBuffer resource types |
| 5 |  | Low-precision data types present | Use of half or i16 data types |
| 6 |  | Double-precision extensions for 11.1 | Use of FDiv, UIToFP, SIToFP, FPToUI, FPToSI, or Fma instructions with a double type |
| 7 |  | Shader extensions for 11.1 | Use of the Msad instruction |
| 8 |  | [All resources bound](binding.md#all-resources-bound) for the duration of shader execution | Command-line flag `/all_resources_bound` provided to DXC |
| 9 |  | SV_RenderTargetArrayIndex or SV_ViewportArrayIndex from any shader feeding rasterizer | ViewPortArrayIndex or RenderTargetArrayIndex semantics occur in geometry, hull or domain input signatures, or vertex, hull or domain output signatures. Before validator 1.4, only geometry inputs and vertex, hull or domain outputs contributed. |
| 10 |  | PS Inner Coverage | Use of the InnerCoverage instruction |
| 11 |  | PS Output Stencil Ref | The StencilRef semantic is present in the output signature of a pixel shader |
| 12 |  | Tiled resources | Use of the CheckAccessFullyMapped instruction, or the use of LodClamp in any of the instructions: SampleGrad, SampleCmpGrad, Sample, SampleBias, SampleCmp, or SampleCmpBias |
| 13 |  | Typed UAV load additional formats | Use of TextureLoad or BufferLoad on a UAV with a multi-component data type. |
| 14 |  | Comparison filtering for feature level 9 | Not set; unused legacy feature requirement flag |
| 15 |  | 64 UAV slots | More than 8 UAVs are declared, enabling the extended (64-slot) UAV register space. Each UAV array (range) contributes its range size to the count |
| 16 |  | UAVs at every shader stage | This is set when a vertex, hull, domain, or geometry shader declares one or more UAVs |
| 17 |  | CS4 raw and structured buffers | Use of RawBuffer or StructuredBuffer in a Shader Model 4.x compute shader |
| 18 |  | Raster Ordered UAVs | Global presence of a rasterizer ordered view (ROV) |
| 19 |  | Wave level operations | Use of any [wave or quad intrinsic](#wave-and-quad-operations), including [group wave queries](#group-wave-queries) |
| 20 |  | 64-Bit integers | Use of i64 data types |
| 21 | 6.1+ | View Instancing | Use of the ViewID instruction |
| 22 | 6.1+ | Barycentrics | Use of the AttributeAtVertex instruction, or the Barycentrics semantic is present in the shader input signature |
| 23 | 6.2+ | Enable native low-precision data types | Command-line flag `-enable-16bit-types` is provided to DXC |
| 24 | 6.4+ | ShadingRate | The ShadingRate semantic is present in the shader input or output signature |
| 25 | 6.5+ | Raytracing tier 1.1 features | Use of the AllocateRayQuery, AllocateRayQuery2, or GeometryIndex instruction |
| 26 | 6.5+ | Sampler feedback | For modules targeting validator 1.9 or later, use of WriteSamplerFeedback, WriteSamplerFeedbackBias, WriteSamplerFeedbackLevel or WriteSamplerFeedbackGrad. Earlier validator targets did not set this flag. |
| 27 | 6.6+ | 64-bit Atomics on Typed Resources | Use of i64 AtomicBinOp or AtomicCompareExchange instructions on a typed resource |
| 28 | 6.6+ | 64-bit atomics on groupshared memory | Use of i64 LLVM atomic instructions on groupshared memory |
| 29 | 6.6+ | Derivatives in mesh and amplification shaders | Use of instructions DerivFineX, DerivFineY, DerivCoarseX, DerivCoarseY, CalculateLOD, Sample, SampleBias, SampleCmp, or SampleCmpBias in a mesh or amplification shader |
| 30 | 6.6+ | Resource descriptor heap indexing | Use of the CreateHandleFromHeap instruction on a resource descriptor heap |
| 31 | 6.6+ | Sampler descriptor heap indexing | Use of the CreateHandleFromHeap instruction on a sampler descriptor heap |
| 32 | 6.6+ | 64-bit Atomics on Heap Resources | Use of i64 AtomicBinOp or AtomicCompareExchange instructions on a descriptor heap resource |
| 33 | 6.7+ | Any UAV may not alias any other UAV | Use of a UAV in any function, unless the `-res-may-alias` command-line flag is provided to DXC |
| 34 | 6.7+ | Advanced Texture Ops | Use of SampleCmpLevel or TextureGatherRaw instructions, or the use of TextureLoad, SampleLevel, SampleCmpLevelZero, SampleGrad, SampleCmpGrad, Sample, SampleBias, SampleCmp, or SampleCmpBias with non-constant offsets |
| 35 | 6.7+ | Writeable MSAA Textures | Set by use of the TextureStoreSample instruction or the presence of writeable MSAA texture resources accessed via a CreateHandle, CreateHandleForLib, or AnnotateHandle instruction |
| 36 | 6.9+ | Reserved | Unused |
| 37 | 6.8+ | SampleCmp with gradient or bias | Use of the instructions SampleCmpGrad or SampleCmpBias |
| 38 | 6.8+ | Extended command info | Use of the instructions StartVertexLocation or StartInstanceLocation |
| 39 | | Derivative use | The function uses derivatives. Recorded from validator version 1.8. |
| 40 | | Visible thread group required | The function requires a visible thread group. This distinguishes [node launch modes](#node-metadata) with different execution resources. Recorded from validator version 1.8. |
| 41 | 6.10+ | Linear algebra | Use of a [linear algebra intrinsic](#linear-algebra-operations) |

<a id="native-low-precision"></a>

### Native low precision

The `i64` shader flags value carried by entry function property tag `kDxilShaderFlagsTag` (0) uses bit 23 for `UseNativeLowPrecision` (SM6.2 and later). This flag selects [native rather than minimum-precision semantics](common-shader-internals.md#dxil-minimum-precision) for `half` and `i16`. `LowPrecisionPresent` (bit 5) records the presence of low-precision types. `LowPrecisionPresent` without `UseNativeLowPrecision` implies that minimum precision is used, and `UseNativeLowPrecision` without `LowPrecisionPresent` is invalid.

<a id="geometry-shader-properties"></a>

### Geometry shader properties

`kDxilGSStateTag` identifies a tuple with these fields:

| Index | LLVM representation | Meaning |
| --- | --- | --- |
| 0 | `i32` | Input primitive (`InputPrimitive`). |
| 1 | `i32` | Maximum output vertex count. |
| 2 | `i32` | Active output stream mask. |
| 3 | `i32` | Output stream topology (`PrimitiveTopology`). |
| 4 | `i32` | Geometry shader instance count. |

[Geometry shader execution](geometry-shaders-and-stream-output.md) defines
the corresponding primitive, stream and invocation behavior.

<a id="inputprimitive"></a>

#### InputPrimitive

```cpp
enum class InputPrimitive : unsigned {
  Undefined = 0,
  Point = 1,
  Line = 2,
  Triangle = 3,
  Reserved4 = 4,
  Reserved5 = 5,
  LineWithAdjacency = 6,
  TriangleWithAdjacency = 7,
  ControlPointPatch1 = 8,
  ControlPointPatch2 = 9,
  ControlPointPatch3 = 10,
  ControlPointPatch4 = 11,
  ControlPointPatch5 = 12,
  ControlPointPatch6 = 13,
  ControlPointPatch7 = 14,
  ControlPointPatch8 = 15,
  ControlPointPatch9 = 16,
  ControlPointPatch10 = 17,
  ControlPointPatch11 = 18,
  ControlPointPatch12 = 19,
  ControlPointPatch13 = 20,
  ControlPointPatch14 = 21,
  ControlPointPatch15 = 22,
  ControlPointPatch16 = 23,
  ControlPointPatch17 = 24,
  ControlPointPatch18 = 25,
  ControlPointPatch19 = 26,
  ControlPointPatch20 = 27,
  ControlPointPatch21 = 28,
  ControlPointPatch22 = 29,
  ControlPointPatch23 = 30,
  ControlPointPatch24 = 31,
  ControlPointPatch25 = 32,
  ControlPointPatch26 = 33,
  ControlPointPatch27 = 34,
  ControlPointPatch28 = 35,
  ControlPointPatch29 = 36,
  ControlPointPatch30 = 37,
  ControlPointPatch31 = 38,
  ControlPointPatch32 = 39,

  LastEntry,
};
```

<a id="primitivetopology"></a>

#### PrimitiveTopology

```cpp
enum class PrimitiveTopology : unsigned {
  Undefined = 0,
  PointList = 1,
  LineList = 2,
  LineStrip = 3,
  TriangleList = 4,
  TriangleStrip = 5,

  LastEntry,
};
```

<a id="domain-shader-properties"></a>

### Domain shader properties

Domain shader properties are specified via tag-value pair with tag kDxilDSStateTag (2), followed by a list of DS properties. The format of this list is the following.

| Idx | Type | Description |
| --- | --- | --- |
| 0 | i32 | Tessellator domain (TessellatorDomain enum value). |
| 1 | i32 | Input control point count. |

<a id="tessellatordomain"></a>

#### TessellatorDomain

```cpp
enum class TessellatorDomain {
  Undefined = 0,
  IsoLine = 1,
  Tri = 2,
  Quad = 3,

  LastEntry,
};
```

<a id="hull-shader-properties"></a>

### Hull shader properties

Hull shader properties are specified via tag-value pair with tag kDxilHSStateTag (3), followed by a list of HS properties. The format of this list is the following.

| Idx | Type | Description |
| --- | --- | --- |
| 0 | MDValue | Patch constant function (global symbol). |
| 1 | i32 | Input control point count. |
| 2 | i32 | Output control point count. |
| 3 | i32 | Tessellator domain (TessellatorDomain enum value). |
| 4 | i32 | Tessellator partitioning (TessellatorPartitioning enum value). |
| 5 | i32 | Tessellator output primitive (TessellatorOutputPrimitive enum value). |
| 6 | float | Max tessellation factor. |

<a id="tessellatorpartitioning"></a>

#### TessellatorPartitioning

```cpp
enum class TessellatorPartitioning : unsigned {
  Undefined = 0,
  Integer,
  Pow2,
  FractionalOdd,
  FractionalEven,

  LastEntry,
};
```

<a id="tessellatoroutputprimitive"></a>

#### TessellatorOutputPrimitive

```cpp
enum class TessellatorOutputPrimitive {
  Undefined = 0,
  Point = 1,
  Line = 2,
  TriangleCW = 3,
  TriangleCCW = 4,

  LastEntry,
};
```

<a id="group-stage-properties"></a>

### Thread group properties


The thread group dimensions are a tuple of three `i32` constants in X, Y, Z order.

| Entry | Property | Fields in order |
| --- | --- | --- |
| Compute or node | `kDxilNumThreadsTag` | Thread group dimensions |
| Amplification | `kDxilASStateTag` | Thread group dimensions, payload size in bytes (`i32`) |
| Mesh | `kDxilMSStateTag` | Thread group dimensions, maximum vertex count, maximum primitive count, output topology, payload size in bytes. Each field after the dimensions is `i32`. |

See [compute group dimensions](compute.md#thread-groups) and [mesh shader interfaces](amplification-and-mesh-shaders.md#thread-groups).


<a id="groupshared-limit"></a>

#### Groupshared allocation limit

In SM6.10 and later, `kDxilGroupSharedLimitTag` (24) carries an `i32` byte
limit for a compute, amplification or mesh entry. The compiler emits
this property for an explicit `GroupSharedLimit` attribute.

The static groupshared allocation must fit the declared limit. When the
property is absent, the validation limit is 32,768 bytes for compute and
amplification shaders, and 28,672 bytes for mesh shaders. The
runtime checks the shader's actual allocation against device capacity.

The attribute's byte count is a positive compile-time `uint` constant and a
multiple of four. The attribute constrains static allocation rather than
reserving that amount of memory.

<a id="wave-size-properties"></a>

### Wave size

See [Requested wave size](compute.md#wave-size).

DXIL before SM6.8 uses `kDxilWaveSizeTag` (11) for a fixed-size request. SM6.8 and later use `kDxilRangedWaveSizeTag` (23), with three integers `(minimum,maximum,preferred)`: absent optional values are zero, and `(size,0,0)` encodes the single-size form. The old tag is invalid for SM6.8 and later. The ranged tag is invalid for earlier shader models.

<a id="node-metadata"></a>

### Node metadata


Node shaders are supported in SM6.8 and SM6.9. SM6.10 does not support node shaders.



A node entry specifies its [launch mode and attributes](work-graphs.md#shader-function-attributes) in the entry point property list.

| Property | Value |
| --- | --- |
| `kDxilNodeLaunchTypeTag` | [`NodeLaunchType`](#nodelaunchtype): broadcasting, coalescing or thread launch |
| `kDxilNodeIsProgramEntryTag` | Boolean |
| `kDxilNodeIdTag`, `kDxilShareInputOfTag` | Node name (string) and array index (`i32`) |
| `kDxilNodeLocalRootArgumentsTableIndexTag`, `kDxilNodeMaxRecursionDepthTag` | `i32` |
| `kDxilNodeDispatchGridTag`, `kDxilNodeMaxDispatchGridTag` | Three `i32` dimensions |
| `kDxilNodeInputsTag`, `kDxilNodeOutputsTag` | Lists of input or output records |


#### Node inputs and outputs


Each input or output is a list of tag-value pairs describing a [node object](work-graphs.md#node-and-record-object-semantics-in-dxil).

| Tag | Property | Value |
| --- | --- | --- |
| 0 | `kDxilNodeOutputIDTag` | Node name and array index |
| 1 | `kDxilNodeIOFlagsTag` | [`NodeIOFlags`](#nodeioflags) (`i32`) |
| 2 | `kDxilNodeRecordTypeTag` | [Record type properties](#node-record-properties) |
| 3 | `kDxilNodeMaxRecordsTag` | `i32` |
| 4 | `kDxilNodeMaxRecordsSharedWithTag` | `i32` |
| 5 | `kDxilNodeOutputArraySizeTag` | `i32` |
| 6 | `kDxilNodeAllowSparseNodesTag` | Boolean |


<a id="node-record-properties"></a>

#### Node record properties


The value of `kDxilNodeRecordTypeTag` describes the [record layout](work-graphs.md#record-struct) using its own tag-value pairs.

| Tag | Property | Value |
| --- | --- | --- |
| 0 | `kDxilNodeRecordSizeTag` | Size in bytes (`i32`) |
| 1 | `kDxilNodeSVDispatchGridTag` | Byte offset of the dispatch grid field, component type and component count (three `i32` values) |
| 2 | `kDxilNodeRecordAlignmentTag` | Alignment in bytes (`i32`) |


<a id="nodelaunchtype"></a>

#### NodeLaunchType

```cpp
enum class NodeLaunchType {
  Invalid = 0,
  Broadcasting,
  Coalescing,
  Thread,

};
```

<a id="nodeioflags"></a>

#### NodeIOFlags

```cpp
enum class NodeIOFlags : uint32_t {
  None = 0x0,
  Input = 0x1,
  Output = 0x2,
  ReadWrite = 0x4,
  EmptyRecord = 0x8, // EmptyNodeOutput[Array], EmptyNodeInput
  NodeArray = 0x10,  // NodeOutputArray, EmptyNodeOutputArray

  // Record granularity (enum in 2 bits)
  ThreadRecord = 0x20,   // [RW]ThreadNodeInputRecord, ThreadNodeOutputRecords
  GroupRecord = 0x40,    // [RW]GroupNodeInputRecord, GroupNodeOutputRecords
  DispatchRecord = 0x60, // [RW]DispatchNodeInputRecord
  RecordGranularityMask = 0x60,

  NodeIOKindMask = 0x7F,

  TrackRWInputSharing = 0x100, // TrackRWInputSharing tracked on all non-empty
                               // input/output record/node types
  GloballyCoherent = 0x200,    // applies to RWDispatchNodeInputRecord

  // Mask for node/record properties beyond NodeIOKind
  RecordFlagsMask = 0x300,
  NodeFlagsMask = 0x100,
};
```

<a id="nodeiokind"></a>

#### NodeIOKind

```cpp
enum class NodeIOKind : uint32_t {
  Invalid = 0,

  EmptyInput =
      (uint32_t)NodeIOFlags::EmptyRecord | (uint32_t)NodeIOFlags::Input,
  NodeOutput = (uint32_t)NodeIOFlags::ReadWrite | (uint32_t)NodeIOFlags::Output,
  NodeOutputArray = (uint32_t)NodeIOFlags::ReadWrite |
                    (uint32_t)NodeIOFlags::Output |
                    (uint32_t)NodeIOFlags::NodeArray,
  EmptyOutput =
      (uint32_t)NodeIOFlags::EmptyRecord | (uint32_t)NodeIOFlags::Output,
  EmptyOutputArray = (uint32_t)NodeIOFlags::EmptyRecord |
                     (uint32_t)NodeIOFlags::Output |
                     (uint32_t)NodeIOFlags::NodeArray,

  DispatchNodeInputRecord =
      (uint32_t)NodeIOFlags::Input | (uint32_t)NodeIOFlags::DispatchRecord,
  GroupNodeInputRecords =
      (uint32_t)NodeIOFlags::Input | (uint32_t)NodeIOFlags::GroupRecord,
  ThreadNodeInputRecord =
      (uint32_t)NodeIOFlags::Input | (uint32_t)NodeIOFlags::ThreadRecord,

  RWDispatchNodeInputRecord = (uint32_t)NodeIOFlags::ReadWrite |
                              (uint32_t)NodeIOFlags::Input |
                              (uint32_t)NodeIOFlags::DispatchRecord,
  RWGroupNodeInputRecords = (uint32_t)NodeIOFlags::ReadWrite |
                            (uint32_t)NodeIOFlags::Input |
                            (uint32_t)NodeIOFlags::GroupRecord,
  RWThreadNodeInputRecord = (uint32_t)NodeIOFlags::ReadWrite |
                            (uint32_t)NodeIOFlags::Input |
                            (uint32_t)NodeIOFlags::ThreadRecord,

  GroupNodeOutputRecords = (uint32_t)NodeIOFlags::ReadWrite |
                           (uint32_t)NodeIOFlags::Output |
                           (uint32_t)NodeIOFlags::GroupRecord,
  ThreadNodeOutputRecords = (uint32_t)NodeIOFlags::ReadWrite |
                            (uint32_t)NodeIOFlags::Output |
                            (uint32_t)NodeIOFlags::ThreadRecord,
};
```

<a id="signatures"></a>

## Shader parameters and signatures


Formal parameters of a shader entry function in HLSL specify how the shader interacts with the graphics pipeline. Input parameters, referred to as an input signature, specify values received by the shader. Output parameters, referred to as an output signature, specify values produced by the shader. The shader compiler maps HLSL input and output signatures into DXIL signatures that conform to the stage's interface constraints and the [signature packing rules](#signature-packing).


Signature mapping is a complex process, as there are many constraints. All signature parameters must fit into a finite space of N 4x32-bit registers. For efficiency reasons, parameters are packed together in a way that does not violate specification constraints. The process is called signature packing. Most signatures are tightly packed; however, the VS input signature is not packed, as the values are coming from the Input Assembler (IA) stage rather than the graphics pipeline. Alternately, the PS output signature is allocated to align the SV_Target semantic index with the output register index.

Each HLSL signature parameter is defined via C-like type, interpolation mode, and semantic name and index. The type defines parameter shape, which may be quite complex. Interpolation mode adds to the packing constraints, namely that parameters packed together must have compatible interpolation modes. Semantics are extra names associated with parameters for the following purposes: (1) to specify whether a parameter is a special System Value (SV) or not, (2) to link parameters to IA or StreamOut API streams, (3) to link [mesh shader outputs to pixel shader inputs](#mesh-signature-linkage), and (4) to aid debugging. Semantic index is used to disambiguate parameters that use the same semantic name, or span multiple rows of the register space.

SV semantics add specific meanings and constraints to associated parameters. A parameter may be supplied by the hardware, and is then known as a System Generated Value (SGV). Alternatively, a parameter may be interpreted by the hardware and is then known as System Interpreted Value (SIV).  SGVs and SIVs are pipeline-stage dependent; moreover, some participate in signature packing and some do not. Non-SV semantics always participate in signature packing.


Most system-generated values are read through dedicated DXIL intrinsics and have no signature element. A value that the preceding stage can supply, such as `SV_PrimitiveID` or `SV_IsFrontFace` written by a geometry shader, is read from the packed signature instead.

A shadow element records a value in the signature for compatibility even though the shader reads it through an intrinsic. Examples are `SV_PrimitiveID` on geometry shader input and `SV_SampleIndex` on pixel shader input.



A signature point (`SigPointKind`) identifies a set of inputs or outputs of a shader function. The combination of signature point and semantic (`SemanticKind`) determines how the shader accesses the value (`SemanticInterpretationKind`).


Each SigPointKind also has a corresponding element allocation (or packing) behavior called PackingKind.  Some SigPointKinds do not result in a signature at all, which corresponds to the packing kind of PackingKind::None.

### Signature points

| ID | SigPoint | Related | ShaderKind | PackingKind | SignatureKind | Description |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | VSIn | Invalid | Vertex | InputAssembler | Input | Ordinary Vertex Shader input from Input Assembler |
| 1 | VSOut | Invalid | Vertex | Vertex | Output | Ordinary Vertex Shader output that may feed Rasterizer |
| 2 | PCIn | HSCPIn | Hull | None | Invalid | Patch Constant function non-patch inputs |
| 3 | HSIn | HSCPIn | Hull | None | Invalid | Hull Shader function non-patch inputs |
| 4 | HSCPIn | Invalid | Hull | Vertex | Input | Hull Shader patch inputs - Control Points |
| 5 | HSCPOut | Invalid | Hull | Vertex | Output | Hull Shader function output - Control Point |
| 6 | PCOut | Invalid | Hull | PatchConstant | PatchConstOrPrim | Patch Constant function output - Patch Constant data passed to Domain Shader |
| 7 | DSIn | Invalid | Domain | PatchConstant | PatchConstOrPrim | Domain Shader regular input - Patch Constant data plus system values |
| 8 | DSCPIn | Invalid | Domain | Vertex | Input | Domain Shader patch input - Control Points |
| 9 | DSOut | Invalid | Domain | Vertex | Output | Domain Shader output - vertex data that may feed Rasterizer |
| 10 | GSVIn | Invalid | Geometry | Vertex | Input | Geometry Shader vertex input - qualified with primitive type |
| 11 | GSIn | GSVIn | Geometry | None | Invalid | Geometry Shader non-vertex inputs (system values) |
| 12 | GSOut | Invalid | Geometry | Vertex | Output | Geometry Shader output - vertex data that may feed Rasterizer |
| 13 | PSIn | Invalid | Pixel | Vertex | Input | Pixel Shader input |
| 14 | PSOut | Invalid | Pixel | Target | Output | Pixel Shader output |
| 15 | CSIn | Invalid | Compute | None | Invalid | Compute Shader input |
| 16 | MSIn | Invalid | Mesh | None | Invalid | Mesh Shader input |
| 17 | MSOut | Invalid | Mesh | Vertex | Output | Mesh Shader vertices output |
| 18 | MSPOut | Invalid | Mesh | Vertex | PatchConstOrPrim | Mesh Shader primitives output |
| 19 | ASIn | Invalid | Amplification | None | Invalid | Amplification Shader input |

#### Semantic interpretations

| ID | Name | Description |
| --- | --- | --- |
| 0 | NA | Not Available |
| 1 | SV | Normal System Value |
| 2 | SGV | System Generated Value (sorted last) |
| 3 | Arb | Treated as Arbitrary |
| 4 | NotInSig | Not included in signature (intrinsic access) |
| 5 | NotPacked | Included in signature, but does not contribute to packing |
| 6 | Target | Special handling for SV_Target |
| 7 | TessFactor | Special handling for tessellation factors |
| 8 | Shadow | Shadow element must be added to a signature for compatibility |
| 9 | ClipCull | Special packing rules for SV_ClipDistance or SV_CullDistance |

#### Interpretation by signature point

| Semantic | VSIn | VSOut | PCIn | HSIn | HSCPIn | HSCPOut | PCOut | DSIn | DSCPIn | DSOut | GSVIn | GSIn | GSOut | PSIn | PSOut | CSIn | MSIn | MSOut | MSPOut | ASIn |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Arbitrary | Arb | Arb | NA | NA | Arb | Arb | Arb | Arb | Arb | Arb | Arb | NA | Arb | Arb | NA | NA | NA | Arb | Arb | NA |
| VertexID | SV | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA |
| InstanceID | SV | Arb | NA | NA | Arb | Arb | NA | NA | Arb | Arb | Arb | NA | Arb | Arb | NA | NA | NA | NA | NA | NA |
| Position | Arb | SV | NA | NA | SV | SV | Arb | Arb | SV | SV | SV | NA | SV | SV | NA | NA | NA | SV | NA | NA |
| RenderTargetArrayIndex | Arb | SV | NA | NA | SV | SV | Arb | Arb | SV | SV | SV | NA | SV | SV | NA | NA | NA | NA | SV | NA |
| ViewPortArrayIndex | Arb | SV | NA | NA | SV | SV | Arb | Arb | SV | SV | SV | NA | SV | SV | NA | NA | NA | NA | SV | NA |
| ClipDistance | Arb | ClipCull | NA | NA | ClipCull | ClipCull | Arb | Arb | ClipCull | ClipCull | ClipCull | NA | ClipCull | ClipCull | NA | NA | NA | ClipCull | NA | NA |
| CullDistance | Arb | ClipCull | NA | NA | ClipCull | ClipCull | Arb | Arb | ClipCull | ClipCull | ClipCull | NA | ClipCull | ClipCull | NA | NA | NA | ClipCull | NA | NA |
| OutputControlPointID | NA | NA | NA | NotInSig | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA |
| DomainLocation | NA | NA | NA | NA | NA | NA | NA | NotInSig | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA |
| PrimitiveID | NA | NA | NotInSig | NotInSig | NA | NA | NA | NotInSig | NA | NA | NA | Shadow | SGV | SGV | NA | NA | NA | NA | SV | NA |
| GSInstanceID | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotInSig | NA | NA | NA | NA | NA | NA | NA | NA |
| SampleIndex | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | Shadow | NA | NA | NA | NA | NA | NA |
| IsFrontFace | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | SGV | SGV | NA | NA | NA | NA | NA | NA |
| Coverage | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotInSig | NotPacked | NA | NA | NA | NA | NA |
| InnerCoverage | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotInSig | NA | NA | NA | NA | NA | NA |
| Target | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | Target | NA | NA | NA | NA | NA |
| Depth | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotPacked | NA | NA | NA | NA | NA |
| DepthLessEqual | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotPacked | NA | NA | NA | NA | NA |
| DepthGreaterEqual | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotPacked | NA | NA | NA | NA | NA |
| StencilRef | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotPacked | NA | NA | NA | NA | NA |
| DispatchThreadID | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotInSig | NotInSig | NA | NA | NotInSig |
| GroupID | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotInSig | NotInSig | NA | NA | NotInSig |
| GroupIndex | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotInSig | NotInSig | NA | NA | NotInSig |
| GroupThreadID | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotInSig | NotInSig | NA | NA | NotInSig |
| TessFactor | NA | NA | NA | NA | NA | NA | TessFactor | TessFactor | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA |
| InsideTessFactor | NA | NA | NA | NA | NA | NA | TessFactor | TessFactor | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA |
| ViewID | NotInSig (SM6.1+) | NA | NotInSig (SM6.1+) | NotInSig (SM6.1+) | NA | NA | NA | NotInSig (SM6.1+) | NA | NA | NA | NotInSig (SM6.1+) | NA | NotInSig (SM6.1+) | NA | NA | NotInSig | NA | NA | NA |
| Barycentrics | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotPacked (SM6.1+) | NA | NA | NA | NA | NA | NA |
| ShadingRate | NA | SV (SM6.4+) | NA | NA | SV (SM6.4+) | SV (SM6.4+) | NA | NA | SV (SM6.4+) | SV (SM6.4+) | SV (SM6.4+) | NA | SV (SM6.4+) | SV (SM6.4+) | NA | NA | NA | NA | SV | NA |
| CullPrimitive | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NotInSig | NA | NA | NA | NA | NotPacked | NA |
| StartVertexLocation | NotInSig (SM6.8+) | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA |
| StartInstanceLocation | NotInSig (SM6.8+) | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA | NA |

<a id="signature-element-record"></a>

### Signature element record

Each signature element is represented in DXIL as a metadata record.

A record contains the following fields.

| Idx | Type | Description |
| --- | --- | --- |
| 0 | i32 | Unique signature element record ID, used to identify the element in operations. |
| 1 | String metadata | Semantic name. |
| 2 | i8 | ComponentType (enum value). |
| 3 | i8 | SemanticKind (enum value). |
| 4 | Metadata | Metadata list that enumerates all semantic indexes of the flattened parameter. |
| 5 | i8 | InterpolationMode (enum value). |
| 6 | i32 | Number of element rows. |
| 7 | i8 | Number of element columns. |
| 8 | i32 | Starting row of element packing location. |
| 9 | i8 | Starting column of element packing location. |
| 10 | Metadata | Metadata list of additional tag-value pairs; can be 'null' or empty. |

Semantic name system values always start with 'S', 'V', '_' , and it is illegal to start a user semantic with this prefix. Drivers may ignore user-defined semantic names for interstage linkage except when [linking a mesh shader to a pixel shader](#mesh-signature-linkage). Debug layers may use these names to help validate signature compatibility between stages.

```cpp
static const unsigned kDxilSignatureElementOutputStreamTag = 0;
static const unsigned kDxilSignatureElementDynIdxCompMaskTag = 2;
static const unsigned kDxilSignatureElementUsageCompMaskTag = 3;
```


Field 10 holds the signature element's extension list. Each tag has an `i32` value.

* `kDxilSignatureElementOutputStreamTag` selects the output stream. If omitted, the stream is 0.
* `kDxilSignatureElementDynIdxCompMaskTag` identifies dynamically indexed components.
* `kDxilSignatureElementUsageCompMaskTag` records component use. The compiler emits it for validator version 1.5 or later.


<a id="semantickind"></a>

#### SemanticKind

```cpp
enum class SemanticKind {
  Arbitrary = 0,
  VertexID = 1,
  InstanceID = 2,
  Position = 3,
  RenderTargetArrayIndex = 4,
  ViewPortArrayIndex = 5,
  ClipDistance = 6,
  CullDistance = 7,
  OutputControlPointID = 8,
  DomainLocation = 9,
  PrimitiveID = 10,
  GSInstanceID = 11,
  SampleIndex = 12,
  IsFrontFace = 13,
  Coverage = 14,
  InnerCoverage = 15,
  Target = 16,
  Depth = 17,
  DepthLessEqual = 18,
  DepthGreaterEqual = 19,
  StencilRef = 20,
  DispatchThreadID = 21,
  GroupID = 22,
  GroupIndex = 23,
  GroupThreadID = 24,
  TessFactor = 25,
  InsideTessFactor = 26,
  ViewID = 27,
  Barycentrics = 28,
  ShadingRate = 29,
  CullPrimitive = 30,
  StartVertexLocation = 31,
  StartInstanceLocation = 32,
  Invalid = 33
};
```

<a id="interpolationmode"></a>

#### InterpolationMode

```cpp
enum class InterpolationMode : uint8_t {
  Undefined = 0,
  Constant = 1,
  Linear = 2,
  LinearCentroid = 3,
  LinearNoperspective = 4,
  LinearNoperspectiveCentroid = 5,
  LinearSample = 6,
  LinearNoperspectiveSample = 7,
  Invalid = 8
};
```

<a id="signature-record-metadata"></a>

### Signature record metadata


The entry point record for a graphics shader references its signatures. Most shaders have two signatures. Hull and domain shaders also have a patch constant signature. Mesh shaders use the third signature for primitive outputs. Each signature is a list of [signature element records](#signature-element-record).


<a id="vertex-shader-hlsl"></a>

#### Vertex shader HLSL

```hlsl
struct Foo
{
  float a;
  float b[2];
};

struct VSIn
{
  uint    vid     : SV_VertexID;
  float3  pos     : Position;
  Foo     foo[3]  : SemIn1;
    // semantic index assignment:
    // foo[0].a     : SemIn1
    // foo[0].b[0]  : SemIn2
    // foo[0].b[1]  : SemIn3
    // foo[1].a     : SemIn4
    // foo[1].b[0]  : SemIn5
    // foo[1].b[1]  : SemIn6
    // foo[2].a     : SemIn7
    // foo[2].b[0]  : SemIn8
    // foo[2].b[1]  : SemIn9
  float   f       : SemIn10;
};

struct VSOut
{
  float   f       : SemOut1;
  Foo     foo[3]  : SemOut2;
    // semantic index assignment:
    // foo[0].a     : SemOut2
    // foo[0].b[0]  : SemOut3
    // foo[0].b[1]  : SemOut4
    // foo[1].a     : SemOut5
    // foo[1].b[0]  : SemOut6
    // foo[1].b[1]  : SemOut7
    // foo[2].a     : SemOut8
    // foo[2].b[0]  : SemOut9
    // foo[2].b[1]  : SemOut10
  float4  pos     : SV_Position;
};

void main(in  VSIn  In, 	// input  signature
          out VSOut Out)	// output signature
{
  ...
}
```

<a id="semantic-index-assignment"></a>

#### Semantic index assignment
Semantic index assignment in DXIL is exactly the same as for DXBC. Semantic index assignment, abbreviated `s.idx` in the DXIL example below, is a consecutive enumeration of all fields under the same semantic name as if the signature were packed for the IA stage. That is, given a complex signature element, e.g., VSOut's foo[3] with semantic name SemOut and starting index 2, the element is flattened into individual fields: foo[0].a, foo[0].b[0], ..., foo[2].b[1], and the fields receive consecutive semantic indexes 2, 3, ..., 10, respectively. Semantic-index pairs are used to set up the IA stage and to capture values of individual signature registers via the StreamOut API.

#### Packing the vertex signatures


The compiler flattens structures and groups successive occurrences of each field into a contiguous signature element. In `Out.foo`, the three `a` values form a 3-by-1 element and the six `b` values form a 6-by-1 element. `Out.f` occupies one component and `Out.pos` occupies a full row. The semantic indices still follow declaration order.

Signature packing must be efficient. It should use as few registers as possible, and the packing algorithm should run in reasonable time.


The input signature is packed to be compatible with the IA stage. A packing algorithm must assign the following starting positions to the input signature elements:

| Input element | Rows | Columns | Start row | Start column |
| --- | --- | --- | --- | --- |
| uint VSIn.vid | 1 | 1 | 0 | 0 |
| float3 VSIn.pos | 1 | 3 | 1 | 0 |
| float VSIn.foo.a[3] | 3 | 1 | 2 | 0 |
| float VSIn.foo.b[6] | 6 | 1 | 5 | 0 |
| float VSIn.f | 1 | 1 | 11 | 0 |

A reasonable packing algorithm would assign the following starting positions to the output signature elements:

| Output element | Rows | Columns | Start row | Start column |
| --- | --- | --- | --- | --- |
| float VSOut.f | 1 | 1 | 1 | 2 |
| float VSOut.foo.a[3] | 3 | 1 | 1 | 1 |
| float VSOut.foo.b[6] | 6 | 1 | 1 | 0 |
| float VSOut.pos | 1 | 4 | 0 | 0 |

<a id="dxil-for-vs-signatures"></a>

#### DXIL for VS signatures

The corresponding DXIL metadata is presented below:


```llvm
!dx.entryPoints = !{ !1 }
!1 = !{ void ()* @main, !"main", !2, null, null }
; Signatures: In,   Out,  Patch Constant (optional)
!2 = !{       !3,   !4,   null }

; Input signature (packed according to IA rules)
!3 = !{ !10, !11, !12, !13, !14 }
; element idx, semantic name, etype, sv, s.idx, interp,  rows, cols, start row, col, ext. list
!10 = !{i32 0, !"SV_VertexID", i8 5, i8 1, !30,  i8 0, i32 1, i8 1, i32 0,    i8 0, null}
!11 = !{i32 1, !"Position",    i8 9, i8 0, !30,  i8 0, i32 1, i8 3, i32 1,    i8 0, null}
!12 = !{i32 2, !"SemIn",       i8 9, i8 0, !32,  i8 0, i32 3, i8 1, i32 2,    i8 0, null}
!13 = !{i32 3, !"SemIn",       i8 9, i8 0, !33,  i8 0, i32 6, i8 1, i32 5,    i8 0, null}
!14 = !{i32 4, !"SemIn",       i8 9, i8 0, !34,  i8 0, i32 1, i8 1, i32 11,   i8 0, null}
; semantic index assignment:
!30 = !{ i32 0 }
!32 = !{ i32 1, i32 4, i32 7 }
!33 = !{ i32 2, i32 3, i32 5, i32 6, i32 8, i32 9 }
!34 = !{ i32 10 }

; Output signature (tightly packed according to pipeline stage packing rules)
!4 = !{ !20, !21, !22, !23 }
;  element ID, semantic name, etype, sv, s.idx, interp,  rows, cols, start row, col, ext. list
!20 = !{i32 0, !"SemOut",      i8 9, i8 0, !40,  i8 2, i32 1, i8 1, i32 1,    i8 2, null}
!21 = !{i32 1, !"SemOut",      i8 9, i8 0, !41,  i8 2, i32 3, i8 1, i32 1,    i8 1, null}
!22 = !{i32 2, !"SemOut",      i8 9, i8 0, !42,  i8 2, i32 6, i8 1, i32 1,    i8 0, null}
!23 = !{i32 3, !"SV_Position", i8 9, i8 3, !43,  i8 2, i32 1, i8 4, i32 0,    i8 0, null}
; semantic index assignment:
!40 = !{ i32 1 }
!41 = !{ i32 2, i32 5, i32 8 }
!42 = !{ i32 3, i32 4, i32 6, i32 7, i32 9, i32 10 }
!43 = !{ i32 0 }
```


<a id="hull-shader-example"></a>

#### Hull shader example
A hull shader (HS) has two functions: control point (CP) function to compute control points, and patch constant (PC) function to compute patch constant data, including the tessellation factors. The inputs to both functions are the input control points for an entire patch, and therefore each element may be indexed by row and, in addition, is indexed by vertex.

Here is an HS example entry point metadata and signature list:


```llvm
; !105 is extended parameter list containing reference to HS State:
!101 = !{ void ()* @HSMain, !"HSMain", !102, null, !105 }
; Signatures: In,   Out,  Patch Constant
!102 = !{     !103, !104, !204 }
```



The entry point record names `HSMain` as the control point function. Its property list `!105` references the hull shader state `!201`, which names `PCMain` as the patch constant function.


CP-input signature describing one input control point:


```llvm
!103 = !{ !110, !111 }
;  element ID, semantic name, etype, sv, s.idx, interp,  rows, cols, start row, col, ext. list
!110= !{i32 0, !"SV_Position", i8 9, i8 3, !130, i8 0, i32 1, i8 4, i32 0,    i8 0, null}
!111= !{i32 1, !"array",       i8 9, i8 0, !131, i8 0, i32 4, i8 3, i32 1,    i8 0, null}
; semantic indexing for flattened elements:
!130 = !{ i32 0 }
!131 = !{ i32 0, i32 1, i32 2, i32 3 }
```


Note that SV_OutputControlPointID and SV_PrimitiveID input elements are SGVs loaded through special Dxil intrinsics, and are not present in the signature at all.  These have a semantic interpretation of SemanticInterpretationKind::NotInSig.

CP-output signature describing one output control point:


```llvm
!104 = !{ !120, !121 }
;  element ID, semantic name, etype, sv, s.idx, interp,  rows, cols, start row, col, ext. list
!120= !{i32 0, !"SV_Position", i8 9, i8 3, !130, i8 0, i32 1, i8 4, i32 0,    i8 0, null}
!121= !{i32 1, !"array",       i8 9, i8 0, !131, i8 0, i32 4, i8 3, i32 1,    i8 0, null}
```


Hull shaders require an extended parameter that defines extra state:


```llvm
; extended parameter HS State
!105 = !{ i32 3, !201 }

; HS State record defines patch constant function and other properties
; Patch Constant Function, in CP count, out CP count, tess domain, tess part, out prim, max tess factor
!201 = !{  void ()* @PCMain, i32 4, i32 4, i32 3, i32 1, i32 3, float 1.600000e+01 }
```


PC-output signature:


```llvm
!204 = !{ !220, !221, !222 }
;  element ID, semantic name,         etype,   sv, s.idx,  interp, rows, cols, start row, col, ext. list
!220= !{i32 0, !"SV_TessFactor",       i8 9, i8 25, !130,  i8 0, i32 4, i8 1, i32 0, i8 3, null}
!221= !{i32 1, !"SV_InsideTessFactor", i8 9, i8 26, !231,  i8 0, i32 2, i8 1, i32 4, i8 3, null}
!222= !{i32 2, !"array",               i8 9, i8 0,  !131,  i8 0, i32 4, i8 3, i32 0, i8 0, null}
; semantic indexing for flattened elements:
!231 = !{ i32 0, i32 1 }
```


<a id="accessing-signature-value-in-operations"></a>

### Accessing signature values

`LoadInput` and `StoreOutput` access signature values by element ID.
The [intrinsic reference](#graphics-signatures-and-system-values) gives
their declarations and overloads.

The row operand is relative to the element's starting row. The column
operand is relative to its starting column. Adding those starts produces
the packed register location. `LoadInput` uses an additional vertex
index for hull control point inputs, domain control point inputs and
geometry vertex inputs. It uses `undef` where no vertex index applies.

<a id="signature-packing"></a>

### Signature packing


A packed signature must fit in the available registers, each with four 32-bit components. The driver compiler may rearrange elements while preserving compatibility between connected stages. The row and column operands of `LoadInput` and `StoreOutput` are relative to the start of each element, so they do not change when the element moves.

A pipeline state object must not mix DXBC and DXIL shader stages. See [pipeline state compatibility](pipeline-state.md#compatibility).


<a id="packingkind"></a>

#### PackingKind

```cpp
enum class PackingKind {
  None = 0,
  InputAssembler = 1,
  Vertex = 2,
  PatchConstant = 3,
  Target = 4,
  Invalid = 5
};
```

<a id="signature-packing-types"></a>

#### Signature packing types

Two pipeline stages can connect in four different ways, resulting in four packing types.

1. Input Assembly: VS input only
   * Elements all map to unique registers, they may not be packed together.
   * Interpolation mode is not used.
2. Connects to Rasterizer: VS output, HS CP-input/output and PC-input, DS CP-input/output, GS input/output, [mesh vertex and primitive outputs](#mesh-signature-linkage), PS input
   * Elements can be packed according to constraints.
   * The pixel shader input signature specifies the [interpolation mode](pixel-shaders.md#interpolation). For linkage, the corresponding output may omit the mode or specify a different one.
   * While HS CP-output and DS CP-input signatures do not go through the rasterizer, they are still treated as such. The reason is the pass-through HS case, in which HS CP-input and HS CP-output must have identical packing for efficiency.
3. Patch Constant: HS PC-output, DS PC-input
   * SV_TessFactor and SV_InsideTessFactor are the only SVs relevant here, and this is the only location where they are legal. These have special packing considerations.
   * Interpolation mode is not used.
4. Pixel Shader Output: PS output only
   * Only SV_Target maps to output register space.
   * No packing is performed, semantic index corresponds to render target index.

<a id="mesh-signature-linkage"></a>

#### Mesh shader to pixel shader linkage


The driver links pixel shader inputs to mesh shader vertex and primitive
outputs by semantic name and index. For system values, it matches the
system value type and semantic index instead. The driver must not use
packed register locations to match these elements.

Mesh shader vertex and primitive outputs occupy separate rows, so their
packed locations can differ from those of the corresponding pixel shader
inputs. See [mesh shader signature linkage](amplification-and-mesh-shaders.md#signature-linkage)
for the packing order and combined row limit.


<a id="packing-constraints"></a>

#### Packing constraints


Array signature elements are not broken up into scalars, even if each array access can be disambiguated to a literal index.


The row dimension of a signature element represents an index range. If constraints permit, two adjacent or overlapping index ranges are coalesced into a single index range.

Packing constraints are as follows:

1. Within a signature, a register must have only one interpolation mode for all 4 components.
2. Register components containing SVs must be to the right of components containing non-SVs.
3. SV_ClipDistance and SV_CullDistance have additional constraints:
   a. May be packed together
   b. Must occupy a maximum of 2 registers (8-components)
   c. SV_ClipDistance must have linear interpolation mode
4. Registers containing SVs may not be within an index range, with the exception of Tessellation Factors (TessFactors).
5. If an index range R1 overlaps with a TessFactor index range R2, R1 must be contained within R2. As a consequence, outside and inside TessFactors occupy disjoint index ranges when packed.
6. Non-TessFactor index ranges are combined into a larger range, if they overlap.
7. SGVs must be packed after all non-SGVs have been packed. If there are several SGVs, they are packed in the order of HLSL declaration.

<a id="packing-for-sgvs"></a>

#### Packing for SGVs

Non-SGV portions of two connecting signatures must match; however, SGV portions don't have to. An example would be a PS declaring SV_PrimitiveID as an input. If VS connects to PS, PS's SV_PrimitiveID value is synthesized by hardware; moreover, it is illegal to output SV_PrimitiveID from a VS. If GS connects to PS, GS may declare SV_PrimitiveID as its output.

The driver compiler has access to both connecting shaders during pipeline
state compilation. The HLSL compiler ensures that declared SGVs fit into
the packed signature and sets each SGV's starting row and column to
`(-1,0)`. The driver compiler resolves SGV placement during pipeline state
compilation.

<a id="shader-resources"></a>

## Shader resources

See [resource bindings and register spaces](binding.md#register-spaces).

All global resources referenced by entry points of an LLVM module are described via named metadata dx.resources, which consists of four metadata lists of resource records:


```llvm
!dx.resources = !{ !0 }
!0 = !{ !1, !2, !3, !4 }
```


Resource lists are as follows.

| Idx | Type | Description |
| --- | --- | --- |
| 0 | Metadata | SRVs - shader resource views. |
| 1 | Metadata | UAVs - unordered access views. |
| 2 | Metadata | CBVs - constant buffer views. |
| 3 | Metadata | Samplers. |

### Resource and sampler encodings

<a id="resourceclass"></a>

#### ResourceClass

```cpp
enum class ResourceClass { SRV = 0, UAV, CBuffer, Sampler, Invalid };
```

<a id="resourcekind"></a>

#### ResourceKind

```cpp
enum class ResourceKind : unsigned {
  Invalid = 0,
  Texture1D,
  Texture2D,
  Texture2DMS,
  Texture3D,
  TextureCube,
  Texture1DArray,
  Texture2DArray,
  Texture2DMSArray,
  TextureCubeArray,
  TypedBuffer,
  RawBuffer,
  StructuredBuffer,
  CBuffer,
  Sampler,
  TBuffer,
  RTAccelerationStructure,
  FeedbackTexture2D,
  FeedbackTexture2DArray,
  NumEntries,
};
```

<a id="samplerkind"></a>

#### SamplerKind

```cpp
enum class SamplerKind : unsigned {
  Default = 0,
  Comparison,
  Mono,
  Invalid,
};
```

<a id="samplerfeedbacktype"></a>

#### SamplerFeedbackType

```cpp
enum class SamplerFeedbackType : uint8_t {
  MinMip = 0,
  MipRegionUsed = 1,
  LastEntry = 2
};
```

<a id="metadata-resource-records"></a>

### Metadata resource records

Each resource list contains resource records. Each resource record contains fields that are common for each resource type, followed by fields specific to each resource type, followed by a metadata list of tag/value pairs, which can be used to specify additional properties or future extensions and may be null or empty.

Common fields:

| Idx | Type | Description |
| --- | --- | --- |
| 0 | i32 | Unique resource record ID, used to identify the resource record in createHandle operation. |
| 1 | Pointer | Pointer to a global constant symbol with the original shape of resource and element type. |
| 2 | Metadata string | Name of resource variable. |
| 3 | i32 | Bind space ID of the root signature range that corresponds to this resource. |
| 4 | i32 | Bind lower bound of the root signature range that corresponds to this resource. |
| 5 | i32 | Range size of the root signature range that corresponds to this resource. |

When the shader has reflection information, the name is the original, unmangled HLSL name. If reflection is stripped, the name is empty string.

#### Resource metadata extension tags

```cpp
static const unsigned kDxilTypedBufferElementTypeTag = 0;
static const unsigned kDxilStructuredBufferElementStrideTag = 1;
static const unsigned kDxilSamplerFeedbackKindTag = 2;
static const unsigned kDxilAtomic64UseTag = 3;
static const unsigned kDxilReorderCoherentTag = 4;
```

#### SRV records

| Idx | Type | Description |
| --- | --- | --- |
| 6 | i32 | SRV resource shape (enum value). |
| 7 | i32 | SRV sample count. |
| 8 | Metadata | Metadata list of additional tag-value pairs. |

SRV-specific tag/value pairs:

| Idx | Tag | Type | Resource Type | Description |
| --- | --- | --- | --- | --- |
| 0 | 0 | i32 | Any resource, except RawBuffer and StructuredBuffer | Element type. |
| 1 | 1 | i32 | StructuredBuffer | Element stride of StructuredBuffer, in bytes. |

#### UAV records

| Idx | Type | Description |
| --- | --- | --- |
| 6 | i32 | UAV resource shape (enum value). |
| 7 | i1 | 1 - globally-coherent UAV; 0 - otherwise. |
| 8 | i1 | 1 - UAV has counter; 0 - otherwise. |
| 9 | i1 | 1 - UAV is ROV (rasterizer ordered view); 0 - otherwise. |
| 10 | Metadata | Metadata list of additional tag-value pairs. |

UAV-specific tag/value pairs:

| Idx | Tag | Type | Resource Type | Description |
| --- | --- | --- | --- | --- |
| 0 | 0 | i32 | RW resource, except RWRawBuffer and RWStructuredBuffer | Element type. |
| 1 | 1 | i32 | RWStructuredBuffer | Element stride of StructuredBuffer, in bytes. |

#### CBV records

| Idx | Type | Description |
| --- | --- | --- |
| 6 | i32 | Constant buffer size in bytes. |
| 7 | Metadata | Metadata list of additional tag-value pairs. |

<a id="samplers"></a>

#### Sampler records


Sampler state is consumed by sampling and gather operations. Sampler reflection data is represented like other resources.


| Idx | Type | Description |
| --- | --- | --- |
| 6 | i32 | Sampler type (enum value). |
| 7 | Metadata | Metadata list of additional tag-value pairs. |

#### SRV metadata example


```llvm
%Texture2D = type { <4 x float> }
@MyTexture2D = external constant %Texture2D
!dx.resources = !{!0}
!0 = !{!1, null, null, null}
!1 = !{!2}
!2 = !{i32 0, %Texture2D* @MyTexture2D, !"MyTexture2D",
       i32 0, i32 0, i32 1, i32 2, i32 0, !3}
!3 = !{i32 0, i32 9}
```


<a id="reflection-information"></a>

### Reflection information

The resource record associates the original HLSL name and register range with a global variable. Its declaration gives the range shape, resource type and element type. [`dx.typeAnnotations`](#type-annotations) supplies structure and field information.

Reflection information may be stripped while retaining the metadata required to validate and execute the shader.

<a id="texture-buffers"></a>

#### Texture buffers

A texture buffer is mapped to RawBuffer. Texture buffer variable declarations are present for reflection purposes only.

<a id="operations"></a>

## Operations

DXIL operations are represented in two ways: using LLVM instructions and using LLVM external functions.

- [LLVM instructions](#operations-via-instructions), [precise operations](#precise-qualifier) and [floating-point behavior](#floating-point-instructions)
- [External functions](#external-functions), [declaration notation](#declaration-notation), [helper types](#helper-types) and [native vector overloads](#dxil-vector-elementwise)
- [Opcode and availability index](#opcode-index)
- [Resource operands and results](#resource-operation-representation), [handles](#handle-operations), [resource access](#resource-operations), [sampler feedback](#sampler-feedback-instructions) and [atomics](#atomic-and-barrier-operations)
- [Conversion helpers](#conversion-helpers), [graphics signatures and system values](#graphics-signatures-and-system-values) and [arithmetic, bit operations and conversions](#arithmetic-operations)
- [Memory barriers](#memory-barrier-operations), [pixel operations and derivatives](#pixel-operations-and-derivatives), [compute, amplification and mesh operations](#compute-amplification-and-mesh-operations) and [wave and quad operations](#wave-and-quad-operations)
- [Raytracing](#raytracing-operations-and-system-values), [inline ray queries](#inline-ray-query) and [shader execution reordering](#shader-execution-reordering)
- [Node records and output allocation](#node-records-and-output-allocation), [linear algebra](#linear-algebra-operations) and [debugging](#debugging-operations)

<a id="operations-via-instructions"></a>

### Operations via instructions

DXIL uses a subset of core LLVM IR instructions that make sense for HLSL, where the meaning of the LLVM IR operation matches the meaning of the HLSL operation.


The following LLVM instructions are valid in DXIL. In the operand column, `v` denotes `void`, `h`, `f` and `d` denote `half`, `float` and `double`, and `1`, `8`, `w`, `i` and `l` denote `i1`, `i8`, `i16`, `i32` and `i64`, respectively.


| Instruction | Action | Operand overloads |
| --- | --- | --- |
| Ret | returns a value (possibly void), from a function. | vhfd1wil |
| Br | branches (conditional or unconditional) |  |
| Switch | performs a multiway switch |  |
| Add | returns the sum of its two operands | wil |
| FAdd | returns the sum of its two operands | hfd |
| Sub | returns the difference of its two operands | wil |
| FSub | returns the difference of its two operands | hfd |
| Mul | returns the product of its two operands | wil |
| FMul | returns the product of its two operands | hfd |
| UDiv | returns the quotient of its two unsigned operands | wil |
| SDiv | returns the quotient of its two signed operands | wil |
| FDiv | returns the quotient of its two operands | hfd |
| URem | returns the remainder from the unsigned division of its two operands | wil |
| SRem | returns the remainder from the signed division of its two operands | wil |
| FRem | returns the remainder from the division of its two operands | hfd |
| Shl | shifts left (logical) | wil |
| LShr | shifts right (logical), with zero bit fill | wil |
| AShr | shifts right (arithmetic), with 'a' operand sign bit fill | wil |
| And | returns a  bitwise logical and of its two operands | 1wil |
| Or | returns a bitwise logical or of its two operands | 1wil |
| Xor | returns a bitwise logical xor of its two operands | 1wil |
| Alloca | allocates memory on the stack frame of the currently executing function |  |
| Load | reads from memory |  |
| Store | writes to memory |  |
| GetElementPtr | gets the address of a subelement of an aggregate value |  |
| AtomicCmpXchg | atomically modifies memory |  |
| AtomicRMW | atomically modifies memory |  |
| Trunc | truncates an integer | 1wil |
| ZExt | zero extends an integer | 1wil |
| SExt | sign extends an integer | 1wil |
| FPToUI | converts a floating point to UInt | hfd1wil |
| FPToSI | converts a floating point to SInt | hfd1wil |
| UIToFP | converts a UInt to floating point | hfd1wil |
| SIToFP | converts a SInt to floating point | hfd1wil |
| FPTrunc | truncates a floating point | hfd |
| FPExt | extends a floating point | hfd |
| BitCast | performs a bit-preserving type cast | hfd1wil |
| AddrSpaceCast | casts a value addrspace |  |
| ICmp | compares integers | 1wil |
| FCmp | compares floating points | hfd |
| PHI | is a PHI node instruction |  |
| Call | calls a function |  |
| Select | selects an instruction |  |
| ExtractElement | extracts from vector |  |
| InsertElement | inserts into vector |  |
| ShuffleVector | Shuffle two vectors |  |
| ExtractValue | extracts from aggregate |  |
| InsertValue | inserts into aggregate |  |

<a id="precise-qualifier"></a>

### Precise operations

By default, all floating-point HLSL operations are considered 'fast' or non-precise. HLSL and driver compilers are allowed to refactor such operations. Non-precise LLVM instructions: fadd, fsub, fmul, fdiv, frem, fcmp are marked with 'fast' math flags.

HLSL precise type qualifier requires that all operations contributing to the value be IEEE compliant with respect to optimizations. The /Gis compiler switch implicitly declares all variables and values as precise.

Precise behavior is represented in LLVM instructions: fadd, fsub, fmul, fdiv, frem, fcmp by not having 'fast' math flags set. Each relevant call instruction that contributes to computation of a precise value is annotated with dx.precise metadata that indicates that it is illegal for the driver compiler to perform IEEE-unsafe optimizations.

<a id="floating-point-instructions"></a>

### Floating-point instruction behavior

<a id="fadd"></a>
<a id="fdiv"></a>

| LLVM instruction | Common numeric rules |
| --- | --- |
| `fadd`, `fsub`, `fmul`, `fdiv` | [16-bit](numeric-and-data-rules.md#numeric-3-1-5), [32-bit](numeric-and-data-rules.md#fp32-results) and [64-bit floating point](numeric-and-data-rules.md#numeric-3-1-4) |
| `frem` | [Floating-point remainder](numeric-and-data-rules.md#floating-point-remainder) |
| `fcmp` | [Floating-point comparisons](numeric-and-data-rules.md#floating-point-comparisons) |

The `fp32-denorm-mode` [function attribute](#function-attributes) selects the [FP32 denormal mode](numeric-and-data-rules.md#shader-denorm-mode).

With fast math enabled, the implementation may replace `src0 / src1` with `src0 * (1 / src1)`. Even with denormals preserved, the reciprocal of a nonzero denormal can overflow to signed infinity. Multiplying by that infinity gives NaN for a zero numerator and signed infinity for a finite nonzero numerator.

```llvm
%quotient = fdiv fast float %src0, %src1
```

The `fcmp` predicate selects the comparison. For example, `one` (ordered and not equal) and `une` (unordered or not equal) differ when either operand is NaN. In that case `one` returns false and `une` returns true.

<a id="external-functions"></a>

### External functions

Operations missing in core LLVM IR, such as `abs`, `fma` and `discard`, are represented by external functions prefixed with `dx.op`. See [Declaration notation](#declaration-notation).

<a id="declaration-notation"></a>

### Declaration notation

An overloaded intrinsic has a type suffix in its name. For example,
`dx.op.unary.f32` takes a `float` operand. The declarations use `T` for
the overload type and `TY` for its suffix.

| Symbol | Meaning |
| --- | --- |
| `N` | The number of vector elements. |
| `E` | The scalar element type of a vector overload. |
| `B` | `i1` for scalar `T`, or `<N x i1>` for `T = <N x E>`. |
| `I` | `i32` for scalar `T`, or `<N x i32>` for `T = <N x E>`. |
| `U` | A user-defined structure. In declarations using `U*`, the pointer type selects the overload. |
| `P` | The typed record pointer in address space 6 returned by [`GetNodeRecordPtr`](#getnoderecordptr). |
| `O` | A resource object type in a library declaration. |

The same suffixes appear in helper type names. Scalar integer suffixes match their LLVM type names. Floating-point
suffixes use the following spellings:

| LLVM type | Suffix |
| --- | --- |
| `half` | `f16` |
| `float` | `f32` |
| `double` | `f64` |

In declarations that explicitly write a vector as `<N x T>`, `T` is
the scalar element type. The suffix `vNTY` combines `v`, the element
count `N` and the scalar element suffix `TY`. For example, `<4 x float>`
uses `v4f32`. The scalar and vector forms of `dx.op.unary.TY` include:

```llvm
declare float @dx.op.unary.f32(i32 %opcode, float %value)
declare <4 x float> @dx.op.unary.v4f32(i32 %opcode, <4 x float> %value)
```

The first argument of each `dx.op` call is an `i32` constant that selects an operation within the intrinsic class. For example, `dx.op.unary.f32` with opcode 6 computes the absolute value of its `float` operand. Opcode 7 selects saturation instead.

```llvm
%a = call float @dx.op.unary.f32(i32 6, float %x)
%b = call float @dx.op.unary.f32(i32 7, float %x)
```

Operands marked constant require compile-time constants. The [opcode index](#opcode-index) lists the operations, overloads and stages.

<a id="helper-types"></a>

### Intrinsic helper types

```llvm
%dx.types.Handle = type { i8* }
%dx.types.HitObject = type { i8* }
%dx.types.NodeHandle = type { i8* }
%dx.types.NodeRecordHandle = type { i8* }
%dx.types.ResourceProperties = type { i32, i32 }
%dx.types.ResBind = type { i32, i32, i32, i8 }
%dx.types.NodeInfo = type { i32, i32 }
%dx.types.NodeRecordInfo = type { i32, i32 }
%dx.types.ResRet.TY = type { T, T, T, T, i32 }
%dx.types.ResRet.vNTY = type { <N x T>, i32 }
%dx.types.CBufRet.f32 = type { float, float, float, float }
%dx.types.CBufRet.i32 = type { i32, i32, i32, i32 }
%dx.types.CBufRet.f64 = type { double, double }
%dx.types.CBufRet.i64 = type { i64, i64 }
%dx.types.CBufRet.f16 = type { half, half, half, half }
%dx.types.CBufRet.i16 = type { i16, i16, i16, i16 }
%dx.types.CBufRet.f16.8 = type { half, half, half, half, half, half, half, half }
%dx.types.CBufRet.i16.8 = type { i16, i16, i16, i16, i16, i16, i16, i16 }
%dx.types.Dimensions = type { i32, i32, i32, i32 }
%dx.types.SamplePos = type { float, float }
%dx.types.i32c = type { i32, i1 }
%dx.types.twoi32 = type { i32, i32 }
%dx.types.fouri32 = type { i32, i32, i32, i32 }
%dx.types.fouri16 = type { i16, i16, i16, i16 }
%dx.types.splitdouble = type { i32, i32 }
```

`CBufferLoadLegacy` returns one 16-byte row. Its helper type contains two
64-bit components, four 32-bit components, four minimum-precision
components or eight native 16-bit components. The native 16-bit helper
type has the additional `.8` suffix. Its declaration schema uses
`%dx.types.CBufRet.TY` for the selected concrete helper.

The `%dx.types.fourTY` schema used by `Unpack4x8` denotes
`%dx.types.fouri16` or `%dx.types.fouri32`, according to the overload.

<a id="dxil-vector-elementwise"></a>

### Native vector intrinsic overloads

The generic unary, binary and tertiary native vector forms are:

```llvm
declare <N x T> @dx.op.unary.vNTY(i32 %opcode, <N x T> %operand1)
declare <N x T> @dx.op.binary.vNTY(i32 %opcode, <N x T> %operand1, <N x T> %operand2)
declare <N x T> @dx.op.tertiary.vNTY(i32 %opcode, <N x T> %operand1, <N x T> %operand2, <N x T> %operand3)
```

The following operations have native vector overloads:

| Opcode | Name | Class |
|---|---|---|
| 6 | FAbs | Unary |
| 7 | Saturate | Unary |
| 8 | [IsNaN](#special-float-classifications) | IsSpecialFloat |
| 9 | [IsInf](#special-float-classifications) | IsSpecialFloat |
| 10 | [IsFinite](#special-float-classifications) | IsSpecialFloat |
| 11 | [IsNormal](#special-float-classifications) | IsSpecialFloat |
| 12 | Cos | Unary |
| 13 | Sin | Unary |
| 14 | Tan | Unary |
| 15 | Acos | Unary |
| 16 | Asin | Unary |
| 17 | Atan | Unary |
| 18 | Hcos | Unary |
| 19 | Hsin | Unary |
| 20 | Htan | Unary |
| 21 | Exp | Unary |
| 22 | Frc | Unary |
| 23 | Log | Unary |
| 24 | Sqrt | Unary |
| 25 | Rsqrt | Unary |
| 26 | Round_ne | Unary |
| 27 | Round_ni | Unary |
| 28 | Round_pi | Unary |
| 29 | Round_z | Unary |
| 30 | Bfrev | Unary |
| 31 | Countbits | UnaryBits |
| 32 | FirstbitLo | UnaryBits |
| 33 | FirstbitHi | UnaryBits |
| 34 | FirstbitSHi | UnaryBits |
| 35 | FMax | Binary |
| 36 | FMin | Binary |
| 37 | IMax | Binary |
| 38 | IMin | Binary |
| 39 | UMax | Binary |
| 40 | UMin | Binary |
| 46 | FMad | Tertiary |
| 47 | Fma | Tertiary |
| 48 | IMad | Tertiary |
| 49 | UMad | Tertiary |
| 83 | DerivCoarseX | Unary |
| 84 | DerivCoarseY | Unary |
| 85 | DerivFineX | Unary |
| 86 | DerivFineY | Unary |
| 115 | WaveActiveAllEqual | WaveActiveAllEqual |
| 117 | WaveReadLaneAt | WaveReadLaneAt |
| 118 | WaveReadLaneFirst | WaveReadLaneFirst |
| 119 | WaveActiveOp | WaveActiveOp |
| 120 | WaveActiveBit | WaveActiveBit |
| 121 | WavePrefixOp | WavePrefixOp |
| 122 | QuadReadLaneAt | QuadReadLaneAt |
| 123 | QuadOp | QuadOp |
| 165 | WaveMatch | WaveMatch |
| 166 | WaveMultiPrefixOp | WaveMultiPrefixOp |

<a id="opcode-index"></a>

### Opcode and availability index


**Minimum SM** gives the first shader model for the operation. Individual overloads may require a later model. Native vector overloads require SM6.9 or later. See also [FP16 classification](#special-float-classifications), [64-bit raw access](#rawbufferload), [64-bit atomics](#atomic-and-barrier-operations) and [integer sampling](common-shader-internals.md#integer-sampling).

The overload columns distinguish non-vector types from vector element types. `—` means no overload of that form. For linear algebra, the columns list the type categories across all overload parameters. `matrix` denotes a [typed matrix](#linear-algebra-matrix-types).

**Stages** lists the stage mask. `all` means the opcode imposes no further stage restriction. The validator checks calls reachable from each entry point against its stage and shader model, including calls through libraries. [Node shaders](#node-metadata) are limited to SM6.8 and SM6.9.

**Properties** lists operation attributes. `readnone` excludes memory access. `readonly` excludes writes. `convergent` marks convergence-sensitive calls. `uniform-inputs` requires wave-uniform inputs. `noduplicate` prohibits duplicating the call.


| Opcode | Operation | Minimum SM | Non-vector overloads | Vector elements | Stages | Properties | Effect |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | [`TempRegLoad`](#tempregload) | 6.0 | half, float, i16, i32 | — | all | readonly | Helper load operation |
| 1 | [`TempRegStore`](#tempregstore) | 6.0 | half, float, i16, i32 | — | all | — | Helper store operation |
| 2 | [`MinPrecXRegLoad`](#minprecxregload) (deprecated) | 6.0 | half, i16 | — | all | readonly | Helper load operation for minprecision |
| 3 | [`MinPrecXRegStore`](#minprecxregstore) (deprecated) | 6.0 | half, i16 | — | all | — | Helper store operation for minprecision |
| 4 | [`LoadInput`](#loadinput) | 6.0 | half, float, i16, i32 | — | all | readnone | Loads the value from shader input |
| 5 | [`StoreOutput`](#storeoutput) | 6.0 | half, float, i16, i32 | — | all | — | Stores the value to shader output |
| 6 | [`FAbs`](#fabs) | 6.0 | half, float, double | half, float, double | all | readnone | returns the absolute value of the input value. |
| 7 | [`Saturate`](#saturate) | 6.0 | half, float, double | half, float, double | all | readnone | clamps the result of a single or double precision floating point value to [0.0f...1.0f] |
| 8 | [`IsNaN`](#isnan) | 6.0 | half, float | half, float | all | readnone | Returns true if x is NAN or QNAN, false otherwise. |
| 9 | [`IsInf`](#isinf) | 6.0 | half, float | half, float | all | readnone | Returns true if x is +INF or -INF, false otherwise. |
| 10 | [`IsFinite`](#isfinite) | 6.0 | half, float | half, float | all | readnone | Returns true if x is finite, false otherwise. |
| 11 | [`IsNormal`](#isnormal) | 6.0 | half, float | half, float | all | readnone | [Behavior](#isnormal) |
| 12 | [`Cos`](#cos) | 6.0 | half, float | half, float | all | readnone | returns cosine(theta) for theta in radians. |
| 13 | [`Sin`](#sin) | 6.0 | half, float | half, float | all | readnone | returns sine(theta) for theta in radians. |
| 14 | [`Tan`](#tan) | 6.0 | half, float | half, float | all | readnone | returns tan(theta) for theta in radians. |
| 15 | [`Acos`](#acos) | 6.0 | half, float | half, float | all | readnone | Returns the arccosine of the specified value. Input should be a floating-point value within the range of -1 to 1. |
| 16 | [`Asin`](#asin) | 6.0 | half, float | half, float | all | readnone | [Behavior](#asin) |
| 17 | [`Atan`](#atan) | 6.0 | half, float | half, float | all | readnone | Returns the arctangent of the specified value. The return value is within the range of -PI/2 to PI/2. |
| 18 | [`Hcos`](#hcos) | 6.0 | half, float | half, float | all | readnone | returns the hyperbolic cosine of the specified value. |
| 19 | [`Hsin`](#hsin) | 6.0 | half, float | half, float | all | readnone | returns the hyperbolic sine of the specified value. |
| 20 | [`Htan`](#htan) | 6.0 | half, float | half, float | all | readnone | returns the hyperbolic tangent of the specified value. |
| 21 | [`Exp`](#exp) | 6.0 | half, float | half, float | all | readnone | returns 2^exponent |
| 22 | [`Frc`](#frc) | 6.0 | half, float | half, float | all | readnone | extract fractional component. |
| 23 | [`Log`](#log) | 6.0 | half, float | half, float | all | readnone | returns log base 2. |
| 24 | [`Sqrt`](#sqrt) | 6.0 | half, float | half, float | all | readnone | returns square root |
| 25 | [`Rsqrt`](#rsqrt) | 6.0 | half, float | half, float | all | readnone | returns reciprocal square root (1 / sqrt(src)) |
| 26 | [`Round_ne`](#round_ne) | 6.0 | half, float | half, float | all | readnone | floating-point round to integral float. |
| 27 | [`Round_ni`](#round_ni) | 6.0 | half, float | half, float | all | readnone | floating-point round to integral float. |
| 28 | [`Round_pi`](#round_pi) | 6.0 | half, float | half, float | all | readnone | floating-point round to integral float. |
| 29 | [`Round_z`](#round_z) | 6.0 | half, float | half, float | all | readnone | floating-point round to integral float. |
| 30 | [`Bfrev`](#bfrev) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | Reverses the order of the bits. |
| 31 | [`Countbits`](#countbits) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | Counts the number of bits in the input integer. |
| 32 | [`FirstbitLo`](#firstbitlo) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | Returns the location of the first set bit starting from the lowest order bit and working upward. |
| 33 | [`FirstbitHi`](#firstbithi) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | Returns the location of the first set bit starting from the highest order bit and working downward. |
| 34 | [`FirstbitSHi`](#firstbitshi) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | Returns the location of the first set bit from the highest order bit based on the sign. |
| 35 | [`FMax`](#fmax) | 6.0 | half, float, double | half, float, double | all | readnone | returns a if a >= b, else b |
| 36 | [`FMin`](#fmin) | 6.0 | half, float, double | half, float, double | all | readnone | returns a if a < b, else b |
| 37 | [`IMax`](#imax) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | IMax(a,b) returns a if a > b, else b |
| 38 | [`IMin`](#imin) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | IMin(a,b) returns a if a < b, else b |
| 39 | [`UMax`](#umax) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | unsigned integer maximum. UMax(a,b) = a > b ? a : b |
| 40 | [`UMin`](#umin) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | unsigned integer minimum. UMin(a,b) = a < b ? a : b |
| 41 | [`IMul`](#imul) | 6.0 | i32 | — | all | readnone | multiply of 32-bit operands to produce the correct full 64-bit result. |
| 42 | [`UMul`](#umul) | 6.0 | i32 | — | all | readnone | multiply of 32-bit operands to produce the correct full 64-bit result. |
| 43 | [`UDiv`](#udiv) | 6.0 | i32 | — | all | readnone | unsigned divide of the 32-bit operand src0 by the 32-bit operand src1. |
| 44 | [`UAddc`](#uaddc) | 6.0 | i32 | — | all | readnone | unsigned add of 32-bit operand with the carry |
| 45 | [`USubb`](#usubb) | 6.0 | i32 | — | all | readnone | unsigned subtract of 32-bit operands with the borrow |
| 46 | [`FMad`](#fmad) | 6.0 | half, float, double | half, float, double | all | readnone | floating point multiply & add |
| 47 | [`Fma`](#fma) | 6.0 | double | double | all | readnone | fused multiply-add |
| 48 | [`IMad`](#imad) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | Signed integer multiply & add |
| 49 | [`UMad`](#umad) | 6.0 | i16, i32, i64 | i16, i32, i64 | all | readnone | Unsigned integer multiply & add |
| 50 | [`Msad`](#msad) | 6.0 | i32 | — | all | readnone | masked Sum of Absolute Differences. |
| 51 | [`Ibfe`](#ibfe) | 6.0 | i32 | — | all | readnone | Integer bitfield extract |
| 52 | [`Ubfe`](#ubfe) | 6.0 | i32 | — | all | readnone | Unsigned integer bitfield extract |
| 53 | [`Bfi`](#bfi) | 6.0 | i32 | — | all | readnone | Given a bit range from the LSB of a number, places that number of bits in another number at any offset |
| 54 | [`Dot2`](#dot2) | 6.0 | half, float | — | all | readnone | Two-dimensional vector dot-product |
| 55 | [`Dot3`](#dot3) | 6.0 | half, float | — | all | readnone | Three-dimensional vector dot-product |
| 56 | [`Dot4`](#dot4) | 6.0 | half, float | — | all | readnone | Four-dimensional vector dot-product |
| 57 | [`CreateHandle`](#createhandle) | 6.0 | — | — | all | readonly | creates the handle to a resource |
| 58 | [`CBufferLoad`](#cbufferload) | 6.0 | half, float, double, i8, i16, i32, i64 | — | all | readonly | Byte-offset load. [Not emitted by DXC](#cbufferload). |
| 59 | [`CBufferLoadLegacy`](#cbufferloadlegacy) | 6.0 | half, float, double, i16, i32, i64 | — | all | readonly | loads a value from a constant buffer resource |
| 60 | [`Sample`](#sample) | 6.0 | half, float, i16, i32 | — | library, pixel, compute, amplification, mesh, node | readonly | samples a texture |
| 61 | [`SampleBias`](#samplebias) | 6.0 | half, float, i16, i32 | — | library, pixel, compute, amplification, mesh, node | readonly | samples a texture after applying the input bias to the mipmap level |
| 62 | [`SampleLevel`](#samplelevel) | 6.0 | half, float, i16, i32 | — | all | readonly | [Behavior](#samplelevel) |
| 63 | [`SampleGrad`](#samplegrad) | 6.0 | half, float, i16, i32 | — | all | readonly | samples a texture using a gradient to influence the way the sample location is calculated |
| 64 | [`SampleCmp`](#samplecmp) | 6.0 | half, float | — | library, pixel, compute, amplification, mesh, node | readonly | samples a texture and compares a single component against the specified comparison value |
| 65 | [`SampleCmpLevelZero`](#samplecmplevelzero) | 6.0 | half, float | — | all | readonly | samples a texture and compares a single component against the specified comparison value |
| 66 | [`TextureLoad`](#textureload) | 6.0 | half, float, i16, i32 | — | all | readonly | reads texel data without any filtering or sampling |
| 67 | [`TextureStore`](#texturestore) | 6.0 | half, float, i16, i32 | — | all | — | [Behavior](#texturestore) |
| 68 | [`BufferLoad`](#bufferload) | 6.0 | half, float, i16, i32 | — | all | readonly | reads from a TypedBuffer |
| 69 | [`BufferStore`](#bufferstore) | 6.0 | half, float, i16, i32 | — | all | — | writes to a RWTypedBuffer |
| 70 | [`BufferUpdateCounter`](#bufferupdatecounter) | 6.0 | — | — | all | — | atomically increments or decrements the 32-bit counter associated with a structured UAV |
| 71 | [`CheckAccessFullyMapped`](#checkaccessfullymapped) | 6.0 | i32 | — | all | readonly | determines whether all values from a Sample, Gather, or Load operation accessed mapped tiles in a tiled resource |
| 72 | [`GetDimensions`](#getdimensions) | 6.0 | — | — | all | readonly | gets texture size information |
| 73 | [`TextureGather`](#texturegather) | 6.0 | half, float, i16, i32 | — | all | readonly | gathers the four texels that would be used in a bi-linear filtering operation |
| 74 | [`TextureGatherCmp`](#texturegathercmp) | 6.0 | half, float, i16, i32 | — | all | readonly | same as TextureGather, except this instruction performs comparison on texels, similar to SampleCmp |
| 75 | [`Texture2DMSGetSamplePosition`](#texture2dmsgetsampleposition) | 6.0 | — | — | all | readonly | gets the position of the specified sample |
| 76 | [`RenderTargetGetSamplePosition`](#rendertargetgetsampleposition) | 6.0 | — | — | pixel | readonly | gets the position of the specified sample |
| 77 | [`RenderTargetGetSampleCount`](#rendertargetgetsamplecount) | 6.0 | — | — | pixel | readonly | gets the number of samples for a render target |
| 78 | [`AtomicBinOp`](#atomicbinop) | 6.0 | i64, i32 | — | all | — | performs an atomic operation on two operands |
| 79 | [`AtomicCompareExchange`](#atomiccompareexchange) | 6.0 | i64, i32 | — | all | — | atomic compare and exchange to memory |
| 80 | [`Barrier`](#barrier) | 6.0 | — | — | all | — | inserts a memory barrier in the shader |
| 81 | [`CalculateLOD`](#calculatelod) | 6.0 | float | — | library, pixel, compute, amplification, mesh, node | readonly | calculates the level of detail |
| 82 | [`Discard`](#discard) | 6.0 | — | — | pixel | — | discard the current pixel |
| 83 | [`DerivCoarseX`](#derivcoarsex) | 6.0 | half, float | half, float | library, pixel, compute, amplification, mesh, node | readnone, convergent | computes the rate of change per stamp in x direction. |
| 84 | [`DerivCoarseY`](#derivcoarsey) | 6.0 | half, float | half, float | library, pixel, compute, amplification, mesh, node | readnone, convergent | computes the rate of change per stamp in y direction. |
| 85 | [`DerivFineX`](#derivfinex) | 6.0 | half, float | half, float | library, pixel, compute, amplification, mesh, node | readnone, convergent | computes the rate of change per pixel in x direction. |
| 86 | [`DerivFineY`](#derivfiney) | 6.0 | half, float | half, float | library, pixel, compute, amplification, mesh, node | readnone, convergent | computes the rate of change per pixel in y direction. |
| 87 | [`EvalSnapped`](#evalsnapped) | 6.0 | half, float | — | pixel | readnone | evaluates an input attribute at pixel center with an offset |
| 88 | [`EvalSampleIndex`](#evalsampleindex) | 6.0 | half, float | — | pixel | readnone | evaluates an input attribute at a sample location |
| 89 | [`EvalCentroid`](#evalcentroid) | 6.0 | half, float | — | pixel | readnone | [Behavior](#evalcentroid) |
| 90 | [`SampleIndex`](#sampleindex) | 6.0 | i32 | — | pixel | readnone | returns the sample index in a sample-frequency pixel shader |
| 91 | [`Coverage`](#coverage) | 6.0 | i32 | — | pixel | readnone | returns the coverage mask input in a pixel shader |
| 92 | [`InnerCoverage`](#innercoverage) | 6.0 | i32 | — | pixel | readnone | returns underestimated coverage input from conservative rasterization in a pixel shader |
| 93 | [`ThreadId`](#threadid) | 6.0 | i32 | — | compute, mesh, amplification, node | readnone | reads the thread ID |
| 94 | [`GroupId`](#groupid) | 6.0 | i32 | — | compute, mesh, amplification, node | readnone | reads the group ID (SV_GroupID) |
| 95 | [`ThreadIdInGroup`](#threadidingroup) | 6.0 | i32 | — | compute, mesh, amplification, node | readnone | reads the thread ID within the group (SV_GroupThreadID) |
| 96 | [`FlattenedThreadIdInGroup`](#flattenedthreadidingroup) | 6.0 | i32 | — | compute, mesh, amplification, node | readnone | provides a flattened index for a given thread within a given group (SV_GroupIndex) |
| 97 | [`EmitStream`](#emitstream) | 6.0 | — | — | geometry | — | emits a vertex to a given stream |
| 98 | [`CutStream`](#cutstream) | 6.0 | — | — | geometry | — | completes the current primitive topology at the specified stream |
| 99 | [`EmitThenCutStream`](#emitthencutstream) | 6.0 | — | — | geometry | — | equivalent to an EmitStream followed by a CutStream |
| 100 | [`GSInstanceID`](#gsinstanceid) | 6.0 | i32 | — | geometry | readnone | [Geometry shader instance ID](geometry-shaders-and-stream-output.md#gs-invocation) |
| 101 | [`MakeDouble`](#makedouble) | 6.0 | double | — | all | readnone | creates a double value |
| 102 | [`SplitDouble`](#splitdouble) | 6.0 | double | — | all | readnone | splits a double into low and high parts |
| 103 | [`LoadOutputControlPoint`](#loadoutputcontrolpoint) | 6.0 | half, float, i16, i32 | — | domain, hull | readnone | [Read an output control point](tessellation.md#dxil-hull-data-flow) |
| 104 | [`LoadPatchConstant`](#loadpatchconstant) | 6.0 | half, float, i16, i32 | — | domain, hull | readnone | [Read patch constant data](tessellation.md#dxil-hull-data-flow) |
| 105 | [`DomainLocation`](#domainlocation) | 6.0 | float | — | domain | readnone | [Read a domain coordinate](tessellation.md#domain-system-values) |
| 106 | [`StorePatchConstant`](#storepatchconstant) | 6.0 | half, float, i16, i32 | — | hull | — | [Write patch constant data](tessellation.md#dxil-hull-data-flow) |
| 107 | [`OutputControlPointID`](#outputcontrolpointid) | 6.0 | i32 | — | hull | readnone | [Output control point ID](tessellation.md#dxil-hull-data-flow) |
| 108 | [`PrimitiveID`](#primitiveid) | 6.0 | i32 | — | geometry, domain, hull | readnone | [Primitive ID](geometry-shaders-and-stream-output.md#gs-invocation) or [patch ID](tessellation.md#domain-system-values) |
| 109 | [`CycleCounterLegacy`](#cyclecounterlegacy) (historical) | — | — | — | — | — | Historical cycle-counter read |
| 110 | [`WaveIsFirstLane`](#waveisfirstlane) | 6.0 | — | — | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns 1 for the first lane in the wave |
| 111 | [`WaveGetLaneIndex`](#wavegetlaneindex) | 6.0 | — | — | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | readonly | returns the index of the current lane in the wave |
| 112 | [`WaveGetLaneCount`](#wavegetlanecount) | 6.0 | — | — | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | readnone | returns the number of lanes in the wave |
| 113 | [`WaveAnyTrue`](#waveanytrue) | 6.0 | — | — | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns 1 if any of the lane evaluates the value to true |
| 114 | [`WaveAllTrue`](#wavealltrue) | 6.0 | — | — | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns 1 if all the lanes evaluate the value to true |
| 115 | [`WaveActiveAllEqual`](#waveactiveallequal) | 6.0 | half, float, double, i1, i8, i16, i32, i64 | half, float, double, i1, i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns 1 if all the lanes have the same value |
| 116 | [`WaveActiveBallot`](#waveactiveballot) | 6.0 | — | — | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns a struct with a bit set for each lane where the condition is true |
| 117 | [`WaveReadLaneAt`](#wavereadlaneat) | 6.0 | half, float, double, i1, i8, i16, i32, i64 | half, float, double, i1, i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns the value from the specified lane |
| 118 | [`WaveReadLaneFirst`](#wavereadlanefirst) | 6.0 | half, float, double, i1, i8, i16, i32, i64 | half, float, double, i1, i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns the value from the first lane |
| 119 | [`WaveActiveOp`](#waveactiveop) | 6.0 | half, float, double, i1, i8, i16, i32, i64 | half, float, double, i1, i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | [Behavior](#waveactiveop) |
| 120 | [`WaveActiveBit`](#waveactivebit) | 6.0 | i8, i16, i32, i64 | i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns the result of the operation across all lanes |
| 121 | [`WavePrefixOp`](#waveprefixop) | 6.0 | half, float, double, i8, i16, i32, i64 | half, float, double, i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns the result of the operation on prior lanes |
| 122 | [`QuadReadLaneAt`](#quadreadlaneat) | 6.0 | half, float, double, i1, i8, i16, i32, i64 | half, float, double, i1, i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, node | — | reads from a lane in the quad |
| 123 | [`QuadOp`](#quadop) | 6.0 | half, float, double, i8, i16, i32, i64 | half, float, double, i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, node | — | returns the result of a quad-level operation |
| 124 | [`BitcastI16toF16`](#bitcasti16tof16) | 6.0 | — | — | all | readnone | Bit-preserving reinterpretation between same-width integer and floating-point values. |
| 125 | [`BitcastF16toI16`](#bitcastf16toi16) | 6.0 | — | — | all | readnone | Bit-preserving reinterpretation between same-width integer and floating-point values. |
| 126 | [`BitcastI32toF32`](#bitcasti32tof32) | 6.0 | — | — | all | readnone | Bit-preserving reinterpretation between same-width integer and floating-point values. |
| 127 | [`BitcastF32toI32`](#bitcastf32toi32) | 6.0 | — | — | all | readnone | Bit-preserving reinterpretation between same-width integer and floating-point values. |
| 128 | [`BitcastI64toF64`](#bitcasti64tof64) | 6.0 | — | — | all | readnone | Bit-preserving reinterpretation between same-width integer and floating-point values. |
| 129 | [`BitcastF64toI64`](#bitcastf64toi64) | 6.0 | — | — | all | readnone | Bit-preserving reinterpretation between same-width integer and floating-point values. |
| 130 | [`LegacyF32ToF16`](#legacyf32tof16) | 6.0 | — | — | all | readnone | legacy function to convert float (f32) to half (f16) (this is not related to min-precision) |
| 131 | [`LegacyF16ToF32`](#legacyf16tof32) | 6.0 | — | — | all | readnone | legacy function to convert half (f16) to float (f32) (this is not related to min-precision) |
| 132 | [`LegacyDoubleToFloat`](#legacydoubletofloat) | 6.0 | — | — | all | readnone | legacy function to convert double to float |
| 133 | [`LegacyDoubleToSInt32`](#legacydoubletosint32) | 6.0 | — | — | all | readnone | legacy function to convert double to int32 |
| 134 | [`LegacyDoubleToUInt32`](#legacydoubletouint32) | 6.0 | — | — | all | readnone | legacy function to convert double to uint32 |
| 135 | [`WaveAllBitCount`](#waveallbitcount) | 6.0 | — | — | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns the count of bits set to 1 across the wave |
| 136 | [`WavePrefixBitCount`](#waveprefixbitcount) | 6.0 | — | — | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns the count of bits set to 1 on prior lanes |
| 137 | [`AttributeAtVertex`](#attributeatvertex) | 6.1 | half, float, i32, i16 | — | pixel | readnone | returns the values of the attributes at the vertex. |
| 138 | [`ViewID`](#viewid) | 6.1 | i32 | — | vertex, hull, domain, geometry, pixel, mesh | readnone | returns the view index |
| 139 | [`RawBufferLoad`](#rawbufferload) | 6.2 | half, float, i16, i32, double, i64 | — | all | readonly | reads from a raw buffer and structured buffer |
| 140 | [`RawBufferStore`](#rawbufferstore) | 6.2 | half, float, i16, i32, double, i64 | — | all | — | writes to a RWByteAddressBuffer or RWStructuredBuffer |
| 141 | [`InstanceID`](#instanceid) | 6.3 | i32 | — | library, intersection, anyhit, closesthit | readnone | The user-provided InstanceID on the bottom-level acceleration structure instance within the top-level structure |
| 142 | [`InstanceIndex`](#instanceindex) | 6.3 | i32 | — | library, intersection, anyhit, closesthit | readnone | The autogenerated index of the current instance in the top-level structure |
| 143 | [`HitKind`](#hitkind) | 6.3 | i32 | — | library, intersection, anyhit, closesthit | readnone | Returns the value passed as HitKind in ReportIntersection().  If intersection was reported by fixed-function triangle intersection, HitKind will be one of HIT_KIND_TRIANGLE_FRONT_FACE or HIT_KIND_TRIANGLE_BACK_FACE. |
| 144 | [`RayFlags`](#rayflags) | 6.3 | i32 | — | library, intersection, anyhit, closesthit, miss | readnone | uint containing the current ray flags. |
| 145 | [`DispatchRaysIndex`](#dispatchraysindex) | 6.3 | i32 | — | library, raygeneration, intersection, anyhit, closesthit, miss, callable | readnone | [Common behavior](raytracing-pipelines.md#dispatchraysindex) |
| 146 | [`DispatchRaysDimensions`](#dispatchraysdimensions) | 6.3 | i32 | — | library, raygeneration, intersection, anyhit, closesthit, miss, callable | readnone | [Common behavior](raytracing-pipelines.md#dispatchraysdimensions) |
| 147 | [`WorldRayOrigin`](#worldrayorigin) | 6.3 | float | — | library, intersection, anyhit, closesthit, miss | readnone | The world-space origin for the current ray. |
| 148 | [`WorldRayDirection`](#worldraydirection) | 6.3 | float | — | library, intersection, anyhit, closesthit, miss | readnone | The world-space direction for the current ray. |
| 149 | [`ObjectRayOrigin`](#objectrayorigin) | 6.3 | float | — | library, intersection, anyhit, closesthit | readnone | Object-space origin for the current ray. |
| 150 | [`ObjectRayDirection`](#objectraydirection) | 6.3 | float | — | library, intersection, anyhit, closesthit | readnone | Object-space direction for the current ray. |
| 151 | [`ObjectToWorld`](#objecttoworld) | 6.3 | float | — | library, intersection, anyhit, closesthit | readnone | Matrix for transforming from object-space to world-space. |
| 152 | [`WorldToObject`](#worldtoobject) | 6.3 | float | — | library, intersection, anyhit, closesthit | readnone | Matrix for transforming from world-space to object-space. |
| 153 | [`RayTMin`](#raytmin) | 6.3 | float | — | library, intersection, anyhit, closesthit, miss | readnone | float representing the parametric starting point for the ray. |
| 154 | [`RayTCurrent`](#raytcurrent) | 6.3 | float | — | library, intersection, anyhit, closesthit, miss | readonly | float representing the current parametric ending point for the ray |
| 155 | [`IgnoreHit`](#ignorehit) | 6.3 | — | — | anyhit | — | Used in an any hit shader to reject an intersection and terminate the shader |
| 156 | [`AcceptHitAndEndSearch`](#accepthitandendsearch) | 6.3 | — | — | anyhit | — | Used in an any hit shader to abort the ray query and the intersection shader (if any). The current hit is committed and execution passes to the closest hit shader with the closest hit recorded so far |
| 157 | [`TraceRay`](#traceray) | 6.3 | U | — | library, raygeneration, closesthit, miss | — | initiates raytrace |
| 158 | [`ReportHit`](#reporthit) | 6.3 | U | — | library, intersection | — | returns true if hit was accepted |
| 159 | [`CallShader`](#callshader) | 6.3 | U | — | library, closesthit, raygeneration, miss, callable | — | Call a shader in the callable shader table supplied through the DispatchRays() API |
| 160 | [`CreateHandleForLib`](#createhandleforlib) | 6.3 | O | — | all | readonly | create resource handle from resource struct for library |
| 161 | [`PrimitiveIndex`](#primitiveindex) | 6.3 | i32 | — | library, intersection, anyhit, closesthit | readnone | PrimitiveIndex for raytracing shaders |
| 162 | [`Dot2AddHalf`](#dot2addhalf) | 6.4 | float | — | all | readnone | 2D half dot product with accumulate to float |
| 163 | [`Dot4AddI8Packed`](#dot4addi8packed) | 6.4 | i32 | — | all | readnone | signed dot product of 4 x i8 vectors packed into i32, with accumulate to i32 |
| 164 | [`Dot4AddU8Packed`](#dot4addu8packed) | 6.4 | i32 | — | all | readnone | unsigned dot product of 4 x u8 vectors packed into i32, with accumulate to i32 |
| 165 | [`WaveMatch`](#wavematch) | 6.5 | half, float, double, i8, i16, i32, i64 | half, float, double, i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns the bitmask of active lanes that have the same value |
| 166 | [`WaveMultiPrefixOp`](#wavemultiprefixop) | 6.5 | half, float, double, i8, i16, i32, i64 | half, float, double, i8, i16, i32, i64 | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns the result of the operation on groups of lanes identified by a bitmask |
| 167 | [`WaveMultiPrefixBitCount`](#wavemultiprefixbitcount) | 6.5 | — | — | library, compute, amplification, mesh, pixel, vertex, hull, domain, geometry, raygeneration, intersection, anyhit, closesthit, miss, callable, node | — | returns the count of bits set to 1 on groups of lanes identified by a bitmask |
| 168 | [`SetMeshOutputCounts`](#setmeshoutputcounts) | 6.5 | — | — | mesh | — | Mesh shader intrinsic SetMeshOutputCounts |
| 169 | [`EmitIndices`](#emitindices) | 6.5 | — | — | mesh | — | emit a primitive's vertex indices in a mesh shader |
| 170 | [`GetMeshPayload`](#getmeshpayload) | 6.5 | U | — | mesh | readonly | get the mesh payload which is from amplification shader |
| 171 | [`StoreVertexOutput`](#storevertexoutput) | 6.5 | half, float, i16, i32 | — | mesh | — | stores the value to mesh shader vertex output |
| 172 | [`StorePrimitiveOutput`](#storeprimitiveoutput) | 6.5 | half, float, i16, i32 | — | mesh | — | stores the value to mesh shader primitive output |
| 173 | [`DispatchMesh`](#dispatchmesh) | 6.5 | U | — | amplification | — | Amplification shader intrinsic DispatchMesh |
| 174 | [`WriteSamplerFeedback`](#writesamplerfeedback) | 6.5 | — | — | library, pixel, compute (SM6.6+) | — | updates a feedback texture for a sampling operation |
| 175 | [`WriteSamplerFeedbackBias`](#writesamplerfeedbackbias) | 6.5 | — | — | library, pixel, compute (SM6.6+) | — | updates a feedback texture for a sampling operation with a bias on the mipmap level |
| 176 | [`WriteSamplerFeedbackLevel`](#writesamplerfeedbacklevel) | 6.5 | — | — | all | — | updates a feedback texture for a sampling operation with a mipmap-level offset |
| 177 | [`WriteSamplerFeedbackGrad`](#writesamplerfeedbackgrad) | 6.5 | — | — | all | — | updates a feedback texture for a sampling operation with explicit gradients |
| 178 | [`AllocateRayQuery`](#allocaterayquery) | 6.5 | — | — | all | — | allocates space for RayQuery and return handle |
| 179 | [`RayQuery_TraceRayInline`](#rayquery_tracerayinline) | 6.5 | — | — | all | — | initializes RayQuery for raytrace |
| 180 | [`RayQuery_Proceed`](#rayquery_proceed) | 6.5 | i1 | — | all | — | advances a ray query |
| 181 | [`RayQuery_Abort`](#rayquery_abort) | 6.5 | — | — | all | — | aborts a ray query |
| 182 | [`RayQuery_CommitNonOpaqueTriangleHit`](#rayquery_commitnonopaquetrianglehit) | 6.5 | — | — | all | — | commits a non opaque triangle hit |
| 183 | [`RayQuery_CommitProceduralPrimitiveHit`](#rayquery_commitproceduralprimitivehit) | 6.5 | — | — | all | — | commits a procedural primitive hit |
| 184 | [`RayQuery_CommittedStatus`](#rayquery_committedstatus) | 6.5 | i32 | — | all | readonly | returns uint status (COMMITTED_STATUS) of the committed hit in a ray query |
| 185 | [`RayQuery_CandidateType`](#rayquery_candidatetype) | 6.5 | i32 | — | all | readonly | returns uint candidate type (CANDIDATE_TYPE) of the current hit candidate in a ray query, after Proceed() has returned true |
| 186 | [`RayQuery_CandidateObjectToWorld3x4`](#rayquery_candidateobjecttoworld3x4) | 6.5 | float | — | all | readonly | returns matrix for transforming from object-space to world-space for a candidate hit. |
| 187 | [`RayQuery_CandidateWorldToObject3x4`](#rayquery_candidateworldtoobject3x4) | 6.5 | float | — | all | readonly | returns matrix for transforming from world-space to object-space for a candidate hit. |
| 188 | [`RayQuery_CommittedObjectToWorld3x4`](#rayquery_committedobjecttoworld3x4) | 6.5 | float | — | all | readonly | returns matrix for transforming from object-space to world-space for a Committed hit. |
| 189 | [`RayQuery_CommittedWorldToObject3x4`](#rayquery_committedworldtoobject3x4) | 6.5 | float | — | all | readonly | returns matrix for transforming from world-space to object-space for a Committed hit. |
| 190 | [`RayQuery_CandidateProceduralPrimitiveNonOpaque`](#rayquery_candidateproceduralprimitivenonopaque) | 6.5 | i1 | — | all | readonly | returns if current candidate procedural primitive is non opaque |
| 191 | [`RayQuery_CandidateTriangleFrontFace`](#rayquery_candidatetrianglefrontface) | 6.5 | i1 | — | all | readonly | returns if current candidate triangle is front facing |
| 192 | [`RayQuery_CommittedTriangleFrontFace`](#rayquery_committedtrianglefrontface) | 6.5 | i1 | — | all | readonly | returns if current committed triangle is front facing |
| 193 | [`RayQuery_CandidateTriangleBarycentrics`](#rayquery_candidatetrianglebarycentrics) | 6.5 | float | — | all | readonly | returns candidate triangle hit barycentrics |
| 194 | [`RayQuery_CommittedTriangleBarycentrics`](#rayquery_committedtrianglebarycentrics) | 6.5 | float | — | all | readonly | returns committed triangle hit barycentrics |
| 195 | [`RayQuery_RayFlags`](#rayquery_rayflags) | 6.5 | i32 | — | all | readonly | returns ray flags |
| 196 | [`RayQuery_WorldRayOrigin`](#rayquery_worldrayorigin) | 6.5 | float | — | all | readonly | returns world ray origin |
| 197 | [`RayQuery_WorldRayDirection`](#rayquery_worldraydirection) | 6.5 | float | — | all | readonly | returns world ray direction |
| 198 | [`RayQuery_RayTMin`](#rayquery_raytmin) | 6.5 | float | — | all | readonly | returns float representing the parametric starting point for the ray. |
| 199 | [`RayQuery_CandidateTriangleRayT`](#rayquery_candidatetrianglerayt) | 6.5 | float | — | all | readonly | returns float representing the parametric point on the ray for the current candidate triangle hit. |
| 200 | [`RayQuery_CommittedRayT`](#rayquery_committedrayt) | 6.5 | float | — | all | readonly | returns float representing the parametric point on the ray for the current committed hit. |
| 201 | [`RayQuery_CandidateInstanceIndex`](#rayquery_candidateinstanceindex) | 6.5 | i32 | — | all | readonly | returns candidate hit instance index |
| 202 | [`RayQuery_CandidateInstanceID`](#rayquery_candidateinstanceid) | 6.5 | i32 | — | all | readonly | returns candidate hit instance ID |
| 203 | [`RayQuery_CandidateGeometryIndex`](#rayquery_candidategeometryindex) | 6.5 | i32 | — | all | readonly | returns candidate hit geometry index |
| 204 | [`RayQuery_CandidatePrimitiveIndex`](#rayquery_candidateprimitiveindex) | 6.5 | i32 | — | all | readonly | [Common behavior](ray-traversal.md#rayquery-candidateprimitiveindex) |
| 205 | [`RayQuery_CandidateObjectRayOrigin`](#rayquery_candidateobjectrayorigin) | 6.5 | float | — | all | readonly | returns candidate hit object ray origin |
| 206 | [`RayQuery_CandidateObjectRayDirection`](#rayquery_candidateobjectraydirection) | 6.5 | float | — | all | readonly | returns candidate object ray direction |
| 207 | [`RayQuery_CommittedInstanceIndex`](#rayquery_committedinstanceindex) | 6.5 | i32 | — | all | readonly | returns committed hit instance index |
| 208 | [`RayQuery_CommittedInstanceID`](#rayquery_committedinstanceid) | 6.5 | i32 | — | all | readonly | returns committed hit instance ID |
| 209 | [`RayQuery_CommittedGeometryIndex`](#rayquery_committedgeometryindex) | 6.5 | i32 | — | all | readonly | returns committed hit geometry index |
| 210 | [`RayQuery_CommittedPrimitiveIndex`](#rayquery_committedprimitiveindex) | 6.5 | i32 | — | all | readonly | [Common behavior](ray-traversal.md#rayquery-committedprimitiveindex) |
| 211 | [`RayQuery_CommittedObjectRayOrigin`](#rayquery_committedobjectrayorigin) | 6.5 | float | — | all | readonly | returns committed hit object ray origin |
| 212 | [`RayQuery_CommittedObjectRayDirection`](#rayquery_committedobjectraydirection) | 6.5 | float | — | all | readonly | returns committed object ray direction |
| 213 | [`GeometryIndex`](#geometryindex) | 6.5 | i32 | — | library, intersection, anyhit, closesthit | readnone | The autogenerated index of the current geometry in the bottom-level structure |
| 214 | [`RayQuery_CandidateInstanceContributionToHitGroupIndex`](#rayquery_candidateinstancecontributiontohitgroupindex) | 6.5 | i32 | — | all | readonly | returns candidate hit InstanceContributionToHitGroupIndex |
| 215 | [`RayQuery_CommittedInstanceContributionToHitGroupIndex`](#rayquery_committedinstancecontributiontohitgroupindex) | 6.5 | i32 | — | all | readonly | returns committed hit InstanceContributionToHitGroupIndex |
| 216 | [`AnnotateHandle`](#annotatehandle) | 6.6 | — | — | all | readnone | annotate handle with resource properties |
| 217 | [`CreateHandleFromBinding`](#createhandlefrombinding) | 6.6 | — | — | all | readnone | create resource handle from binding |
| 218 | [`CreateHandleFromHeap`](#createhandlefromheap) | 6.6 | — | — | all | readnone | create resource handle from heap |
| 219 | [`Unpack4x8`](#unpack4x8) | 6.6 | i32, i16 | — | all | readnone | unpacks 4 8-bit signed or unsigned values into int32 or int16 vector |
| 220 | [`Pack4x8`](#pack4x8) | 6.6 | i32, i16 | — | all | readnone | packs vector of 4 signed or unsigned values into a packed datatype, drops or clamps unused bits |
| 221 | [`IsHelperLane`](#ishelperlane) | 6.6 | i1 | — | all | readonly | returns true on helper lanes in pixel shaders |
| 222 | [`QuadVote`](#quadvote) | 6.7 | i1 | — | library, compute, amplification, mesh, pixel, node | — | compares boolean across a quad |
| 223 | [`TextureGatherRaw`](#texturegatherraw) | 6.7 | i16, i32, i64 | — | all | readonly | Gather raw elements from 4 texels with no type conversions (SRV type is constrained) |
| 224 | [`SampleCmpLevel`](#samplecmplevel) | 6.7 | half, float | — | all | readonly | samples a texture and compares a single component against the specified comparison value |
| 225 | [`TextureStoreSample`](#texturestoresample) | 6.7 | half, float, i16, i32 | — | all | — | stores texel data at specified sample index |
| 238 | [`AllocateNodeOutputRecords`](#allocatenodeoutputrecords) | 6.8 | — | — | node | — | returns a handle for the output records |
| 239 | [`GetNodeRecordPtr`](#getnoderecordptr) | 6.8 | P | — | node | readnone | retrieve node input/output record pointer in address space 6 |
| 240 | [`IncrementOutputCount`](#incrementoutputcount) | 6.8 | — | — | node | — | Select the next logical output count for an EmptyNodeOutput for the whole group or per thread. |
| 241 | [`OutputComplete`](#outputcomplete) | 6.8 | — | — | node | — | indicates all outputs for a given records are complete |
| 242 | [`GetInputRecordCount`](#getinputrecordcount) | 6.8 | — | — | node | readonly | returns the number of records that have been coalesced into the current thread group |
| 243 | [`FinishedCrossGroupSharing`](#finishedcrossgroupsharing) | 6.8 | — | — | node | — | returns true if the current thread group is the last to access the input |
| 244 | [`BarrierByMemoryType`](#barrierbymemorytype) | 6.8 | — | — | all | — | Request a barrier for a set of memory types and/or thread group execution sync |
| 245 | [`BarrierByMemoryHandle`](#barrierbymemoryhandle) | 6.8 | — | — | all | — | Request a barrier for just the memory used by the specified object |
| 246 | [`BarrierByNodeRecordHandle`](#barrierbynoderecordhandle) | 6.8 | — | — | node | — | Request a barrier for just the memory used by the node record |
| 247 | [`CreateNodeOutputHandle`](#createnodeoutputhandle) | 6.8 | — | — | node | readnone | Creates a handle to a NodeOutput |
| 248 | [`IndexNodeHandle`](#indexnodehandle) | 6.8 | — | — | node | readnone | returns the handle for the location in the output node array at the indicated index |
| 249 | [`AnnotateNodeHandle`](#annotatenodehandle) | 6.8 | — | — | node | readnone | annotate handle with node properties |
| 250 | [`CreateNodeInputRecordHandle`](#createnodeinputrecordhandle) | 6.8 | — | — | node | readnone | create a handle for an InputRecord |
| 251 | [`AnnotateNodeRecordHandle`](#annotatenoderecordhandle) | 6.8 | — | — | node | readnone | annotate handle with node record properties |
| 252 | [`NodeOutputIsValid`](#nodeoutputisvalid) | 6.8 | — | — | node | readonly | returns true if the specified output node is present in the work graph |
| 253 | [`GetRemainingRecursionLevels`](#getremainingrecursionlevels) | 6.8 | — | — | node | readonly | returns how many levels of recursion remain |
| 254 | [`SampleCmpGrad`](#samplecmpgrad) | 6.8 | half, float | — | all | readonly | samples a texture using a gradient and compares a single component against the specified comparison value |
| 255 | [`SampleCmpBias`](#samplecmpbias) | 6.8 | half, float | — | library, pixel, compute, amplification, mesh, node | readonly | samples a texture after applying the input bias to the mipmap level and compares a single component against the specified comparison value |
| 256 | [`StartVertexLocation`](#startvertexlocation) | 6.8 | i32 | — | vertex | readnone | returns the BaseVertexLocation from DrawIndexedInstanced or StartVertexLocation from DrawInstanced |
| 257 | [`StartInstanceLocation`](#startinstancelocation) | 6.8 | i32 | — | vertex | readnone | returns the StartInstanceLocation from Draw*Instanced |
| 258 | [`AllocateRayQuery2`](#allocaterayquery2) | 6.9 | — | — | all | — | allocates space for RayQuery and return handle |
| 262 | [`HitObject_TraceRay`](#hitobject_traceray) | 6.9 | U | — | library, raygeneration, closesthit, miss | — | Analogous to TraceRay but without invoking CH/MS and returns the intermediate state as a HitObject |
| 263 | [`HitObject_FromRayQuery`](#hitobject_fromrayquery) | 6.9 | — | — | library, raygeneration, closesthit, miss | readonly | Creates a new HitObject representing a committed hit from a RayQuery |
| 264 | [`HitObject_FromRayQueryWithAttrs`](#hitobject_fromrayquerywithattrs) | 6.9 | U | — | library, raygeneration, closesthit, miss | readonly | Creates a new HitObject representing a committed hit from a RayQuery and committed attributes |
| 265 | [`HitObject_MakeMiss`](#hitobject_makemiss) | 6.9 | — | — | library, raygeneration, closesthit, miss | readnone | Creates a new HitObject representing a miss |
| 266 | [`HitObject_MakeNop`](#hitobject_makenop) | 6.9 | — | — | library, raygeneration, closesthit, miss | readnone | Creates an empty nop HitObject |
| 267 | [`HitObject_Invoke`](#hitobject_invoke) | 6.9 | U | — | library, raygeneration, closesthit, miss | — | Represents the invocation of the CH/MS shader represented by the HitObject |
| 268 | [`MaybeReorderThread`](#maybereorderthread) | 6.9 | — | — | library, raygeneration | — | [Common behavior](raytracing-pipelines.md#maybereorderthread) |
| 269 | [`HitObject_IsMiss`](#hitobject_ismiss) | 6.9 | i1 | — | library, raygeneration, closesthit, miss | readnone | Returns `true` if the HitObject represents a miss |
| 270 | [`HitObject_IsHit`](#hitobject_ishit) | 6.9 | i1 | — | library, raygeneration, closesthit, miss | readnone | [Common behavior](raytracing-pipelines.md#hitobject-ishit) |
| 271 | [`HitObject_IsNop`](#hitobject_isnop) | 6.9 | i1 | — | library, raygeneration, closesthit, miss | readnone | Returns `true` if the HitObject represents a nop |
| 272 | [`HitObject_RayFlags`](#hitobject_rayflags) | 6.9 | i32 | — | library, raygeneration, closesthit, miss | readnone | Returns the ray flags set in the HitObject |
| 273 | [`HitObject_RayTMin`](#hitobject_raytmin) | 6.9 | float | — | library, raygeneration, closesthit, miss | readnone | Returns the TMin value set in the HitObject |
| 274 | [`HitObject_RayTCurrent`](#hitobject_raytcurrent) | 6.9 | float | — | library, raygeneration, closesthit, miss | readnone | Returns the current T value set in the HitObject |
| 275 | [`HitObject_WorldRayOrigin`](#hitobject_worldrayorigin) | 6.9 | float | — | library, raygeneration, closesthit, miss | readnone | Returns the ray origin in world space |
| 276 | [`HitObject_WorldRayDirection`](#hitobject_worldraydirection) | 6.9 | float | — | library, raygeneration, closesthit, miss | readnone | Returns the ray direction in world space |
| 277 | [`HitObject_ObjectRayOrigin`](#hitobject_objectrayorigin) | 6.9 | float | — | library, raygeneration, closesthit, miss | readnone | Returns the ray origin in object space |
| 278 | [`HitObject_ObjectRayDirection`](#hitobject_objectraydirection) | 6.9 | float | — | library, raygeneration, closesthit, miss | readnone | Returns the ray direction in object space |
| 279 | [`HitObject_ObjectToWorld3x4`](#hitobject_objecttoworld3x4) | 6.9 | float | — | library, raygeneration, closesthit, miss | readnone | Returns the object to world space transformation matrix in 3x4 form |
| 280 | [`HitObject_WorldToObject3x4`](#hitobject_worldtoobject3x4) | 6.9 | float | — | library, raygeneration, closesthit, miss | readnone | Returns the world to object space transformation matrix in 3x4 form |
| 281 | [`HitObject_GeometryIndex`](#hitobject_geometryindex) | 6.9 | i32 | — | library, raygeneration, closesthit, miss | readnone | Returns the geometry index committed on hit |
| 282 | [`HitObject_InstanceIndex`](#hitobject_instanceindex) | 6.9 | i32 | — | library, raygeneration, closesthit, miss | readnone | Returns the instance index committed on hit |
| 283 | [`HitObject_InstanceID`](#hitobject_instanceid) | 6.9 | i32 | — | library, raygeneration, closesthit, miss | readnone | Returns the instance id committed on hit |
| 284 | [`HitObject_PrimitiveIndex`](#hitobject_primitiveindex) | 6.9 | i32 | — | library, raygeneration, closesthit, miss | readnone | Returns the primitive index committed on hit |
| 285 | [`HitObject_HitKind`](#hitobject_hitkind) | 6.9 | i32 | — | library, raygeneration, closesthit, miss | readnone | Returns the HitKind of the hit |
| 286 | [`HitObject_ShaderTableIndex`](#hitobject_shadertableindex) | 6.9 | i32 | — | library, raygeneration, closesthit, miss | readnone | Returns the shader table index set for this HitObject |
| 287 | [`HitObject_SetShaderTableIndex`](#hitobject_setshadertableindex) | 6.9 | — | — | library, raygeneration, closesthit, miss | readnone | Returns a HitObject with updated shader table index |
| 288 | [`HitObject_LoadLocalRootTableConstant`](#hitobject_loadlocalroottableconstant) | 6.9 | — | — | library, raygeneration, closesthit, miss | readonly | Returns the root table constant for this HitObject and offset |
| 289 | [`HitObject_Attributes`](#hitobject_attributes) | 6.9 | U | — | library, raygeneration, closesthit, miss | — | Returns the attributes set for this HitObject |
| 303 | [`RawBufferVectorLoad`](#rawbuffervectorload) | 6.9 | half, float, i16, i32, double, i64 | half, float, i16, i32, double, i64 | all | readonly | reads from a raw buffer and structured buffer |
| 304 | [`RawBufferVectorStore`](#rawbuffervectorstore) | 6.9 | half, float, i16, i32, double, i64 | half, float, i16, i32, double, i64 | all | — | writes to a RWByteAddressBuffer or RWStructuredBuffer |
| 309 | [`VectorReduceAnd`](#vectorreduceand) | 6.9 | — | i1, i8, i16, i32, i64 | all | readnone | Bitwise AND reduction of the vector returning a scalar |
| 310 | [`VectorReduceOr`](#vectorreduceor) | 6.9 | — | i1, i8, i16, i32, i64 | all | readnone | Bitwise OR reduction of the vector returning a scalar |
| 311 | [`FDot`](#fdot) | 6.9 | — | half, float | all | readnone | computes the n-dimensional vector dot-product |
| 312 | [`GetGroupWaveIndex`](#getgroupwaveindex) | 6.10 | — | — | compute, mesh, amplification | readnone | returns the index of the wave in the thread group |
| 313 | [`GetGroupWaveCount`](#getgroupwavecount) | 6.10 | — | — | compute, mesh, amplification | readnone | returns the number of waves in the thread group |
| 314 | [`ClusterID`](#clusterid) | 6.10 | — | — | library, anyhit, closesthit | readnone | returns the user-defined ClusterID of the intersected CLAS |
| 315 | [`RayQuery_CandidateClusterID`](#rayquery_candidateclusterid) | 6.10 | i32 | — | all | readonly | returns candidate hit cluster ID |
| 316 | [`RayQuery_CommittedClusterID`](#rayquery_committedclusterid) | 6.10 | i32 | — | all | readonly | returns committed hit cluster ID |
| 317 | [`HitObject_ClusterID`](#hitobject_clusterid) | 6.10 | i32 | — | library, raygeneration, closesthit, miss | readnone | returns the cluster ID of this committed hit |
| 318 | [`TriangleObjectPosition`](#triangleobjectposition) | 6.10 | float | — | library, anyhit, closesthit | readnone | returns triangle vertices in object space as <9 x float> |
| 319 | [`RayQuery_CandidateTriangleObjectPosition`](#rayquery_candidatetriangleobjectposition) | 6.10 | float | — | all | readonly | returns candidate triangle vertices in object space as <9 x float> |
| 320 | [`RayQuery_CommittedTriangleObjectPosition`](#rayquery_committedtriangleobjectposition) | 6.10 | float | — | all | readonly | returns committed triangle vertices in object space as <9 x float> |
| 321 | [`HitObject_TriangleObjectPosition`](#hitobject_triangleobjectposition) | 6.10 | float | — | library, raygeneration, closesthit, miss | readnone | returns triangle vertices in object space as <9 x float> |
| 322 | [`LinAlgMatrixMultiplyAccumulate`](#linalgmatrixmultiplyaccumulate) | 6.10 | matrix | — | compute | — | Returns the resulting matrix from multiplying A and B and accumulating into C. |
| 323 | [`LinAlgFillMatrix`](#linalgfillmatrix) | 6.10 | half, float, double, i16, i32, i64, matrix | — | compute | — | fills a matrix with a scalar value. |
| 324 | [`LinAlgCopyConvertMatrix`](#linalgcopyconvertmatrix) | 6.10 | matrix | — | compute | — | Converts and copies the element and use type of the source matrix to the destination matrix with optional transpose. |
| 325 | [`LinAlgMatrixLoadFromDescriptor`](#linalgmatrixloadfromdescriptor) | 6.10 | matrix | — | all | — | fills a matrix with data from a [RW]ByteAddressBuffer. |
| 326 | [`LinAlgMatrixLoadFromMemory`](#linalgmatrixloadfrommemory) | 6.10 | half, float, double, i16, i32, i64, matrix | half, float, double, i16, i32, i64 | compute | — | fills a matrix with data from a groupshared array. |
| 327 | [`LinAlgMatrixLength`](#linalgmatrixlength) | 6.10 | matrix | — | compute | — | returns the number of elements stored in thread-local storage on the active thread for the provided matrix. |
| 328 | [`LinAlgMatrixGetCoordinate`](#linalgmatrixgetcoordinate) | 6.10 | matrix | — | compute | — | returns the matrix coordinates `(row, column)` for the thread-local index. |
| 329 | [`LinAlgMatrixGetElement`](#linalgmatrixgetelement) | 6.10 | half, float, double, i16, i32, i64, matrix | — | compute | — | returns the element of the matrix corresponding to the provided thread-local index. |
| 330 | [`LinAlgMatrixSetElement`](#linalgmatrixsetelement) | 6.10 | half, float, double, i16, i32, i64, matrix | — | compute | — | sets the element of the matrix corresponding to the provided thread-local index. |
| 331 | [`LinAlgMatrixStoreToDescriptor`](#linalgmatrixstoretodescriptor) | 6.10 | matrix | — | compute | — | stores a matrix to a RWByteAddressBuffer. |
| 332 | [`LinAlgMatrixStoreToMemory`](#linalgmatrixstoretomemory) | 6.10 | half, float, double, i16, i32, i64, matrix | half, float, double, i16, i32, i64 | compute | — | stores a matrix to groupshared memory. |
| 333 | [`LinAlgMatrixQueryAccumulatorLayout`](#linalgmatrixqueryaccumulatorlayout) | 6.10 | — | — | all | — | [Accumulator layout](#linalgmatrixqueryaccumulatorlayout) |
| 334 | [`LinAlgMatrixMultiply`](#linalgmatrixmultiply) | 6.10 | matrix | — | compute | — | Returns the resulting matrix from multiplying A and B. |
| 335 | [`LinAlgMatrixAccumulate`](#linalgmatrixaccumulate) | 6.10 | matrix | — | compute | — | accumulate A or B matrix into Accumulator matrix following LHS += RHS. |
| 336 | [`LinAlgMatVecMul`](#linalgmatvecmul) | 6.10 | matrix | half, float, double, i16, i32, i64 | all | — | Multiplies a MxK dimension matrix and a K sized input vector. |
| 337 | [`LinAlgMatVecMulAdd`](#linalgmatvecmuladd) | 6.10 | matrix | half, float, double, i16, i32, i64 | all | — | Multiplies a MxK dimension matrix and a K sized input vector then adds a M sized bias vector. |
| 338 | [`LinAlgMatrixAccumulateToDescriptor`](#linalgmatrixaccumulatetodescriptor) | 6.10 | matrix | — | all | — | accumulates a matrix to a RWByteAddressBuffer. |
| 339 | [`LinAlgMatrixAccumulateToMemory`](#linalgmatrixaccumulatetomemory) | 6.10 | half, float, double, i16, i32, i64, matrix | half, float, double, i16, i32, i64 | compute | — | accumulates a matrix to groupshared memory. |
| 340 | [`LinAlgMatrixOuterProduct`](#linalgmatrixouterproduct) | 6.10 | matrix | half, float, double, i16, i32, i64 | all | — | Outer products an M sized vector and a N sized vector producing an MxN matrix. |
| 341 | [`LinAlgConvert`](#linalgconvert) | 6.10 | — | half, float, double, i16, i32, i64 | all | — | Convert vector components from one interpretation to another. |
| 342 | [`LinAlgVectorAccumulateToDescriptor`](#linalgvectoraccumulatetodescriptor) | 6.10 | — | half, float, double, i16, i32, i64 | all | — | Accumulates given vector to the buffer at the given offset. |
| 343 | [`DebugBreak`](#debugbreak) | 6.10 | — | — | all | noduplicate | triggers a breakpoint if debugging is enabled |
| 344 | [`IsDebuggingEnabled`](#isdebuggingenabled) | 6.10 | — | — | all | — | returns true if debugging is enabled |

<a id="resource-operation-representation"></a>

### Resource operation representation


Resource and sampler operands have type `%dx.types.Handle`. Sampling and gather operations take separate handles for the texture and sampler. Coordinates and offsets are separate scalar operands. Use typed `undef` for inactive operands where required by the operation.

Operations that return a [`%dx.types.ResRet` structure](#helper-types) place the data first and the `i32` [mapping status](common-shader-internals.md#dxil-mapping-status) last. For example, [`Sample`](#sample) returns four data components followed by the status. Use `extractvalue` to select the required fields. Only data components defined for the resource may be used. To test whether the access was fully mapped, pass the status to [`CheckAccessFullyMapped`](#checkaccessfullymapped).


<a id="handle-operations"></a>

### Resource handle operations


For a [declared resource](#metadata-resource-records), the handle creation operation depends on the target profile:

| Target | Operation | How the resource is identified |
| --- | --- | --- |
| Non-library, SM6.0–6.5 | [`CreateHandle`](#createhandle) | Resource class, range ID and register index |
| Non-library, SM6.6 and later | [`CreateHandleFromBinding`](#createhandlefrombinding) | Register range, register space, resource class and register index |
| Library, SM6.3 and later | [`CreateHandleForLib`](#createhandleforlib) | Resource object from the library |

SM6.6 and later also support [`CreateHandleFromHeap`](#createhandlefromheap) for [direct descriptor heap indexing](binding.md#direct-indexing). This form selects a descriptor by heap and index rather than by register binding.

In SM6.6 and later, [`AnnotateHandle`](#annotatehandle) supplies the resource properties before the handle is used for a resource operation. This also applies to handles created by `CreateHandleForLib`.


<a id="handle-properties"></a>

#### SM6.6 handle properties


`AnnotateHandle` associates a two-word `%dx.types.ResourceProperties` value with the handle. The first word identifies the resource kind, alignment and flags.

| Bits | Meaning |
| --- | --- |
| 0–7 | [Resource kind](#resourcekind) |
| 8–11 | Base alignment exponent |
| 12 | UAV |
| 13 | Rasterizer ordered view |
| 14 | Globally coherent |
| 15 | Comparison sampler or structured buffer with a counter |
| 16 | [Reorder coherent](raytracing-pipelines.md#reorder-points---memory-coherence-and-visibility) |
| 17–31 | Reserved |

The resource kind determines the contents of the second word.

| Kind | Meaning |
| --- | --- |
| Typed resource | Component type, component count and sample count in successive bytes |
| Structured buffer | Element stride in bytes |
| Constant buffer | Used size in bytes |
| Feedback texture | [Sampler feedback kind](common-shader-internals.md#sampler-feedback) |


<a id="createhandle"></a>

#### CreateHandle (opcode 57)

```llvm
declare %dx.types.Handle @dx.op.createHandle(
    i32 %opcode,
    i8 %resourceClass,
    i32 %rangeId,
    i32 %index,
    i1 %nonUniformIndex)
```

##### Parameters

- `resourceClass`: Constant [resource class](#resourceclass) (SRV, UAV, CBuffer or Sampler).
- `rangeId`: Constant identifier of the declared resource range.
- `index`: Register index within the selected [binding](binding.md#foundations). For example, `t35` in the range `t32` through `t35` uses `35`, not `3`.
- `nonUniformIndex`: non-uniform resource index Constant.

##### Result

the handle to the resource

<a id="createhandleforlib"></a>

#### CreateHandleForLib (opcode 160)

```llvm
declare %dx.types.Handle @dx.op.createHandleForLib.TY(
    i32 %opcode,
    O %Resource)
```

##### Parameters

- `Resource`: Library resource object. Its type selects the overload.

##### Result

A [handle](#handle-operations) for the library resource object `Resource`.

<a id="annotatehandle"></a>

#### AnnotateHandle (opcode 216)

```llvm
declare %dx.types.Handle @dx.op.annotateHandle(
    i32 %opcode,
    %dx.types.Handle %res,
    %dx.types.ResourceProperties %props)
```

##### Parameters

- `res`: input handle
- `props`: Constant [resource properties](#handle-properties).

##### Result

annotated handle

<a id="createhandlefrombinding"></a>

#### CreateHandleFromBinding (opcode 217)

```llvm
declare %dx.types.Handle @dx.op.createHandleFromBinding(
    i32 %opcode,
    %dx.types.ResBind %bind,
    i32 %index,
    i1 %nonUniformIndex)
```

##### Parameters

- `bind`: Constant `%dx.types.ResBind` containing the lower register bound, upper register bound, register space and [resource class](#resourceclass), in that order. The class selects the SRV, UAV, constant buffer or sampler list.
- `index`: Register index of the resource selected from `bind`.
- `nonUniformIndex`: non-uniform resource index Constant.

##### Result

A [handle](#handle-operations) for the register at `index` in the range specified by `bind`.

<a id="createhandlefromheap"></a>

#### CreateHandleFromHeap (opcode 218)

```llvm
declare %dx.types.Handle @dx.op.createHandleFromHeap(
    i32 %opcode,
    i32 %index,
    i1 %samplerHeap,
    i1 %nonUniformIndex)
```

##### Parameters

- `index`: heap index
- `samplerHeap`: If samplerHeap is 1, the heap indexed is the sampler descriptor heap, otherwise it is the CBV_SRV_UAV (resource) descriptor heap Constant.
- `nonUniformIndex`: non-uniform resource index Constant.

##### Result

A [handle](#handle-operations) for the descriptor at `index` in the heap selected by `samplerHeap`.

<a id="resource-operations"></a>

### Resource access operations

See [texture loads](common-shader-internals.md#texture-loads), [sampling](common-shader-internals.md#sampler-model), [comparison sampling](common-shader-internals.md#comparison-sampling) and [gather](common-shader-internals.md#gather-details).

<a id="cbufferload"></a>

#### CBufferLoad (opcode 58)


DXC cannot emit `CBufferLoad`. It uses
[`CBufferLoadLegacy`](#cbufferloadlegacy) (opcode 59) for all constant buffer
loads, addressing 16-byte rows rather than individual byte offsets.


```llvm
declare T @dx.op.cbufferLoad.TY(
    i32 %opcode,
    %dx.types.Handle %handle,
    i32 %byteOffset,
    i32 %alignment)
```

##### Parameters

- `handle`: cbuffer handle
- `byteOffset`: linear byte offset of value
- `alignment`: load access alignment Constant.

##### Result

the value for the constant buffer variable

Valid resource types: ConstantBuffer.

The operation loads a value from a constant buffer, which has linear layout, using 1D index: byte offset from the beginning of the buffer memory. The operation respects SM5.1 and earlier OOB behavior for cbuffers.

Read alignment is a constant value identifying what the byte offset alignment is. If the actual byte offset does not have this alignment, the results of this operation are undefined.

<a id="cbufferloadlegacy"></a>

#### CBufferLoadLegacy (opcode 59)

```llvm
declare %dx.types.CBufRet.TY @dx.op.cbufferLoadLegacy.TY(
    i32 %opcode,
    %dx.types.Handle %handle,
    i32 %regIndex)
```

##### Parameters

- `handle`: cbuffer handle
- `regIndex`: 0-based index into cbuffer instance

##### Result

the value for the constant buffer variable

The operation loads a constant buffer using 16-byte row indexing. The result shape follows the [selected helper type](#helper-types).

<a id="sample-operands"></a>

#### Sampling coordinates and offsets


The [Sample](#sample) and [SampleCmp](#samplecmp) tables give the number of coordinates and offsets for each texture kind. `c0` through `c3` denote `coord0` through `coord3`. `o0` through `o2` denote the optional X, Y and Z [texel offsets](common-shader-internals.md#sample-offsets). Use `undef` for unused components. An array slice takes a coordinate but no offset. Cube textures take no offsets.

See [programmable offsets](common-shader-internals.md#programmable-offsets) for nonconstant operands and [gather offsets](common-shader-internals.md#gather-programmable-offsets) for the distinct gather rules.


<a id="sample"></a>

#### Sample (opcode 60)

```llvm
declare %dx.types.ResRet.TY @dx.op.sample.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    float %clamp)
```

##### Parameters

- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`: coordinate
- `coord1`: coordinate, `undef` for Texture1D
- `coord2`: coordinate, `undef` for Texture1D, Texture1DArray or Texture2D
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`, `offset2`: [Optional texel offsets](#sample-operands).
- `clamp`: clamp value

##### Result

the sampled value

| Valid resource type | # of active coordinates | # of active offsets |
| --- | --- | --- |
| Texture1D | 1 (c0) | 1 (o0) |
| Texture1DArray | 2 (c0, c1 = array slice) | 1 (o0) |
| Texture2D | 2 (c0, c1) | 2 (o0, o1) |
| Texture2DArray | 3 (c0, c1, c2 = array slice) | 2 (o0, o1) |
| Texture3D | 3 (c0, c1, c2) | 3 (o0, o1, o2) |
| TextureCube | 3 (c0, c1, c2) | 0 |
| TextureCubeArray | 4 (c0, c1, c2, c3 = array slice) | 0 |

<a id="samplebias"></a>

#### SampleBias (opcode 61)

```llvm
declare %dx.types.ResRet.TY @dx.op.sampleBias.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    float %bias,
    float %clamp)
```

##### Parameters

- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`: coordinate
- `coord1`: coordinate, `undef` for Texture1D
- `coord2`: coordinate, `undef` for Texture1D, Texture1DArray or Texture2D
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`, `offset2`: [Optional texel offsets](#sample-operands).
- `bias`: [LOD bias](common-shader-internals.md#bias-input-bounds).
- `clamp`: clamp value

##### Result

the sampled value

Valid resource types and active coordinates/offsets are the same as for the [Sample](#sample) operation.

<a id="samplelevel"></a>

#### SampleLevel (opcode 62)

Samples a texture using an explicit mipmap level.

```llvm
declare %dx.types.ResRet.TY @dx.op.sampleLevel.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    float %LOD)
```

##### Parameters

- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`: coordinate
- `coord1`: coordinate, `undef` for Texture1D
- `coord2`: coordinate, `undef` for Texture1D, Texture1DArray or Texture2D
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`, `offset2`: [Optional texel offsets](#sample-operands).
- `LOD`: level of detail, biggest map if less than or equal to zero; fraction used to interpolate across levels

##### Result

the sampled value

Valid resource types and active coordinates/offsets are the same as for the [Sample](#sample) operation.

<a id="samplegrad"></a>

#### SampleGrad (opcode 63)

```llvm
declare %dx.types.ResRet.TY @dx.op.sampleGrad.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    float %ddx0,
    float %ddx1,
    float %ddx2,
    float %ddy0,
    float %ddy1,
    float %ddy2,
    float %clamp)
```

##### Parameters

- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`: coordinate
- `coord1`: coordinate, `undef` for Texture1D
- `coord2`: coordinate, `undef` for Texture1D, Texture1DArray or Texture2D
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`, `offset2`: [Optional texel offsets](#sample-operands).
- `ddx0`: rate of change of the texture coordinate in the x direction
- `ddx1`: rate of change of the texture coordinate in the x direction
- `ddx2`: rate of change of the texture coordinate in the x direction
- `ddy0`: rate of change of the texture coordinate in the y direction
- `ddy1`: rate of change of the texture coordinate in the y direction
- `ddy2`: rate of change of the texture coordinate in the y direction
- `clamp`: clamp value

##### Result

the sampled value

| Valid resource type | # of active coordinates | # of active offsets | # of active gradients |
| --- | --- | --- | --- |
| Texture1D | 1 (c0) | 1 (o0) | 1 (ddx0/ddy0) |
| Texture1DArray | 2 (c0, c1 = array slice) | 1 (o0) | 1 (ddx0/ddy0) |
| Texture2D | 2 (c0, c1) | 2 (o0, o1) | 2 (ddx0/ddy0, ddx1/ddy1) |
| Texture2DArray | 3 (c0, c1, c2 = array slice) | 2 (o0, o1) | 2 (ddx0/ddy0, ddx1/ddy1) |
| Texture3D | 3 (c0, c1, c2) | 3 (o0, o1, o2) | 3 (ddx0/ddy0, ddx1/ddy1, ddx2,ddy2) |
| TextureCube | 3 (c0, c1, c2) | 0 | 3 (ddx0/ddy0, ddx1/ddy1, ddx2,ddy2) |
| TextureCubeArray | 4 (c0, c1, c2, c3 = array slice) | 0 | 3 (ddx0/ddy0, ddx1/ddy1, ddx2,ddy2) |

<a id="samplecmp"></a>

#### SampleCmp (opcode 64)

```llvm
declare %dx.types.ResRet.TY @dx.op.sampleCmp.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    float %compareValue,
    float %clamp)
```

##### Parameters

- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`: coordinate
- `coord1`: coordinate, `undef` for Texture1D
- `coord2`: coordinate, `undef` for Texture1D, Texture1DArray or Texture2D
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`, `offset2`: [Optional texel offsets](#sample-operands).
- `compareValue`: the value to compare with
- `clamp`: clamp value

##### Result

The filtered comparison result and resource mapping status.

| Valid resource type | # of active coordinates | # of active offsets |
| --- | --- | --- |
| Texture1D | 1 (c0) | 1 (o0) |
| Texture1DArray | 2 (c0, c1 = array slice) | 1 (o0) |
| Texture2D | 2 (c0, c1) | 2 (o0, o1) |
| Texture2DArray | 3 (c0, c1, c2 = array slice) | 2 (o0, o1) |
| TextureCube | 3 (c0, c1, c2) | 0 |
| TextureCubeArray | 4 (c0, c1, c2, c3 = array slice) | 0 |

<a id="samplecmplevelzero"></a>

#### SampleCmpLevelZero (opcode 65)

```llvm
declare %dx.types.ResRet.TY @dx.op.sampleCmpLevelZero.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    float %compareValue)
```

##### Parameters

- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`: coordinate
- `coord1`: coordinate, `undef` for Texture1D
- `coord2`: coordinate, `undef` for Texture1D, Texture1DArray or Texture2D
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`, `offset2`: [Optional texel offsets](#sample-operands).
- `compareValue`: the value to compare with

##### Result

The filtered comparison result and resource mapping status.

Valid resource types and active coordinates/offsets are the same as for the [SampleCmp](#samplecmp) operation.

<a id="samplecmplevel"></a>

#### SampleCmpLevel (opcode 224)

```llvm
declare %dx.types.ResRet.TY @dx.op.sampleCmpLevel.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    float %compareValue,
    float %lod)
```

##### Parameters

- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`: coordinate
- `coord1`: coordinate, `undef` for Texture1D
- `coord2`: coordinate, `undef` for Texture1D, Texture1DArray or Texture2D
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`, `offset2`: [Optional texel offsets](#sample-operands).
- `compareValue`: the value to compare with
- `lod`: level of detail, biggest map if less than or equal to zero; fraction used to interpolate across levels

##### Result

the result of the filtered comparisons

<a id="samplecmpgrad"></a>

#### SampleCmpGrad (opcode 254)

```llvm
declare %dx.types.ResRet.TY @dx.op.sampleCmpGrad.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    float %compareValue,
    float %ddx0,
    float %ddx1,
    float %ddx2,
    float %ddy0,
    float %ddy1,
    float %ddy2,
    float %clamp)
```

##### Parameters

- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`: coordinate
- `coord1`: coordinate, `undef` for Texture1D
- `coord2`: coordinate, `undef` for Texture1D, Texture1DArray or Texture2D
- `coord3`: `undef`. [SampleCmpGrad](common-shader-internals.md#expanded-comparison-sampling) excludes `TextureCubeArray`.
- `offset0`, `offset1`, `offset2`: [Optional texel offsets](#sample-operands).
- `compareValue`: the value to compare with
- `ddx0`: rate of change of coordinate c0 in the x direction
- `ddx1`: rate of change of coordinate c1 in the x direction
- `ddx2`: rate of change of coordinate c2 in the x direction
- `ddy0`: rate of change of coordinate c0 in the y direction
- `ddy1`: rate of change of coordinate c1 in the y direction
- `ddy2`: rate of change of coordinate c2 in the y direction
- `clamp`: clamp value

##### Result

the result of the filtered comparisons

<a id="samplecmpbias"></a>

#### SampleCmpBias (opcode 255)

```llvm
declare %dx.types.ResRet.TY @dx.op.sampleCmpBias.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    float %compareValue,
    float %bias,
    float %clamp)
```

##### Parameters

- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`: coordinate
- `coord1`: coordinate, `undef` for Texture1D
- `coord2`: coordinate, `undef` for Texture1D, Texture1DArray or Texture2D
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`, `offset2`: [Optional texel offsets](#sample-operands).
- `compareValue`: the value to compare with
- `bias`: [LOD bias](common-shader-internals.md#bias-input-bounds).
- `clamp`: clamp value

##### Result

the result of the filtered comparisons

<a id="textureload"></a>

#### TextureLoad (opcode 66)

```llvm
declare %dx.types.ResRet.TY @dx.op.textureLoad.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    i32 %mipLevelOrSampleCount,
    i32 %coord0,
    i32 %coord1,
    i32 %coord2,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2)
```

##### Parameters

- `srv`: handle of SRV or UAV to sample
- `mipLevelOrSampleCount`: Sample index for a multisampled texture. Mip level for a non-multisampled SRV. `undef` for a non-multisampled UAV.
- `coord0`: coordinate
- `coord1`: coordinate
- `coord2`: coordinate
- `offset0`: optional offset
- `offset1`: optional offset
- `offset2`: optional offset

##### Result

the loaded value

| Valid resource type | MIP level | # of active coordinates | # of active offsets |
| --- | --- | --- | --- |
| Texture1D | yes | 1 (c0) | 1 (o0) |
| RWTexture1D | undef | 1 (c0) | undef |
| Texture1DArray | yes | 2 (c0, c1 = array slice) | 1 (o0) |
| RWTexture1DArray | undef | 2 (c0, c1 = array slice) | undef |
| Texture2D | yes | 2 (c0, c1) | 2 (o0, o1) |
| RWTexture2D | undef | 2 (c0, c1) | undef |
| Texture2DArray | yes | 3 (c0, c1, c2 = array slice) | 2 (o0, o1) |
| RWTexture2DArray | undef | 3 (c0, c1, c2 = array slice) | undef |
| Texture3D | yes | 3 (c0, c1, c2) | 3 (o0, o1, o2) |
| RWTexture3D | undef | 3 (c0, c1, c2) | undef |

For multisampled textures:


| Valid resource type | Sample index | # of active coordinates | # of active offsets |
| --- | --- | --- | --- |
| Texture2DMS | yes | 2 (c0, c1) | 2 (o0, o1) |
| RWTexture2DMS | yes | 2 (c0, c1) | undef |
| Texture2DMSArray | yes | 3 (c0, c1, c2 = array slice) | 2 (o0, o1) |
| RWTexture2DMSArray | yes | 3 (c0, c1, c2 = array slice) | undef |


<a id="texturestore"></a>

#### TextureStore (opcode 67)

Writes texel data without filtering or sampling.

```llvm
declare void @dx.op.textureStore.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    i32 %coord0,
    i32 %coord1,
    i32 %coord2,
    T %value0,
    T %value1,
    T %value2,
    T %value3,
    i8 %mask)
```

##### Parameters

- `srv`: handle of UAV to store to
- `coord0`: coordinate
- `coord1`: coordinate
- `coord2`: coordinate
- `value0`: value
- `value1`: value
- `value2`: value
- `value3`: value
- `mask`: written value mask

The write mask indicates which components are written (x - 1, y - 2, z - 4, w - 8), similar to DXBC. The mask must cover all resource components.

| Valid resource type | # of active coordinate components |
| --- | --- |
| RWTexture1D | 1 (c0) |
| RWTexture1DArray | 2 (c0, c1 = array slice) |
| RWTexture2D | 2 (c0, c1) |
| RWTexture2DArray | 3 (c0, c1, c2 = array slice) |
| RWTexture3D | 3 (c0, c1, c2) |

<a id="texturestoresample"></a>

#### TextureStoreSample (opcode 225)

```llvm
declare void @dx.op.textureStoreSample.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    i32 %coord0,
    i32 %coord1,
    i32 %coord2,
    T %value0,
    T %value1,
    T %value2,
    T %value3,
    i8 %mask,
    i32 %sampleIdx)
```

##### Parameters

- `srv`: handle of Texture2DMS[Array] UAV to store to
- `coord0`: coordinate
- `coord1`: coordinate
- `coord2`: coordinate
- `value0`: value
- `value1`: value
- `value2`: value
- `value3`: value
- `mask`: written value mask Constant.
- `sampleIdx`: sample index

<a id="bufferload"></a>

#### BufferLoad (opcode 68)

```llvm
declare %dx.types.ResRet.TY @dx.op.bufferLoad.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    i32 %index,
    i32 %wot)
```

##### Parameters

- `srv`: Handle of an SRV or UAV buffer.
- `index`: Byte offset for a raw buffer, or element index for a typed or structured buffer.
- `wot`: Byte offset within the structured element, or `undef` for a raw or typed buffer.


##### Result

the loaded value

| Valid resource type | # of active coordinates |
| --- | --- |
| [RW]TypedBuffer | 1 (c0 in elements) |
| [RW]RawBuffer | 1 (c0 in bytes) |
| [RW]StructuredBuffer | 2 (c0 in elements, c1 = byte offset into the element) |

<a id="bufferstore"></a>

#### BufferStore (opcode 69)

```llvm
declare void @dx.op.bufferStore.TY(
    i32 %opcode,
    %dx.types.Handle %uav,
    i32 %coord0,
    i32 %coord1,
    T %value0,
    T %value1,
    T %value2,
    T %value3,
    i8 %mask)
```

##### Parameters

- `uav`: handle of UAV to store to
- `coord0`: Byte offset for a raw buffer, or element index for a typed or structured buffer.
- `coord1`: Byte offset within a structured element. `undef` for typed or raw buffers.
- `value0`: value
- `value1`: value
- `value2`: value
- `value3`: value
- `mask`: written value mask

The write mask indicates which components are written (x - 1, y - 2, z - 4, w - 8), similar to DXBC. For RWTypedBuffer, the mask must cover all resource components. For RWRawBuffer and RWStructuredBuffer, valid masks are: x, xy, xyz, xyzw.

| Valid resource type | # of active coordinates |
| --- | --- |
| RWTypedBuffer | 1 (c0 in elements) |
| RWRawBuffer | 1 (c0 in bytes) |
| RWStructuredBuffer | 2 (c0 in elements, c1 = byte offset into the element) |

<a id="rawbufferload"></a>

#### RawBufferLoad (opcode 139)

The `i64` and `double` overloads of `RawBufferLoad` and `RawBufferStore` require SM6.3 or later. For vector operands, see [raw and structured buffer access](#dxil-vector-buffer-access).

```llvm
declare %dx.types.ResRet.TY @dx.op.rawBufferLoad.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    i32 %index,
    i32 %elementOffset,
    i8 %mask,
    i32 %alignment)
```

##### Parameters

- `srv`: Handle of a raw or structured SRV or UAV buffer.
- `index`: element index for StructuredBuffer, or byte offset for ByteAddressBuffer
- `elementOffset`: offset into element for StructuredBuffer, or undef for ByteAddressBuffer
- `mask`: loading value mask Constant.
- `alignment`: relative load access alignment Constant.

##### Result

the loaded value

| Valid resource type | # of active coordinates |
| --- | --- |
| [RW]RawBuffer | 1 (c0 in bytes) |
| [RW]StructuredBuffer | 2 (c0 in elements, c1 = byte offset into the element) |

<a id="rawbufferstore"></a>

#### RawBufferStore (opcode 140)

```llvm
declare void @dx.op.rawBufferStore.TY(
    i32 %opcode,
    %dx.types.Handle %uav,
    i32 %index,
    i32 %elementOffset,
    T %value0,
    T %value1,
    T %value2,
    T %value3,
    i8 %mask,
    i32 %alignment)
```

##### Parameters

- `uav`: handle of UAV to store to
- `index`: element index for StructuredBuffer, or byte offset for ByteAddressBuffer
- `elementOffset`: offset into element for StructuredBuffer, or undef for ByteAddressBuffer
- `value0`: value
- `value1`: value
- `value2`: value
- `value3`: value
- `mask`: mask of contiguous components stored starting at first component (valid: 1, 3, 7, 15) Constant.
- `alignment`: relative store access alignment Constant.

| Valid resource type | # of active coordinates |
| --- | --- |
| RWRawBuffer | 1 (c0 in bytes) |
| RWStructuredBuffer | 2 (c0 in elements, c1 = byte offset into the element) |

<a id="dxil-vector-buffer-access"></a>
<a id="rawbuffervectorload"></a>

#### RawBufferVectorLoad (opcode 303)

`RawBufferVectorLoad` and [`RawBufferVectorStore`](#rawbuffervectorstore) support vectors of `half`, `float`, `double`, `i16`, `i32` and `i64`, subject to the conditions in [Scalar type support](common-shader-internals.md#primitive-types).

```llvm
%dx.types.ResRet.vNTY = type { <N x T>, i32 }

declare %dx.types.ResRet.vNTY @dx.op.rawBufferVectorLoad.vNTY(
    i32 %opcode,
    %dx.types.Handle %resource,
    i32 %index,
    i32 %elementOffset,
    i32 %alignment)
```

##### Parameters


- `resource`: Handle of a raw or structured SRV or UAV buffer.
- `index`: Byte offset for a raw buffer or element index for a structured buffer.
- `elementOffset`: `undef` for a raw buffer or byte offset within the selected element for a structured buffer.
- `alignment`: Constant specifying the relative load access alignment.


##### Result

The load result contains the vector followed by an `i32` [mapping status](common-shader-internals.md#dxil-mapping-status), consumed by `dx.op.checkAccessFullyMapped`.

<a id="rawbuffervectorstore"></a>

#### RawBufferVectorStore (opcode 304)


```llvm
declare void @dx.op.rawBufferVectorStore.vNTY(
    i32 %opcode,
    %dx.types.Handle %resource,
    i32 %index,
    i32 %elementOffset,
    <N x T> %value,
    i32 %alignment)
```



##### Parameters


- `resource`: Handle of a raw or structured UAV buffer.
- `index`: Byte offset for a raw buffer or element index for a structured buffer.
- `elementOffset`: `undef` for a raw buffer or byte offset within the selected element for a structured buffer.
- `value`: Vector to store. Must not be `undef`.
- `alignment`: Constant specifying the relative store access alignment.


<a id="bufferupdatecounter"></a>

#### BufferUpdateCounter (opcode 70)

```llvm
declare i32 @dx.op.bufferUpdateCounter(
    i32 %opcode,
    %dx.types.Handle %uav,
    i8 %inc)
```

##### Parameters

- `uav`: Structured UAV with an [associated counter](binding.md#uav-counter-offset).
- `inc`: Constant `1` to increment or `-1` to decrement.

##### Result


Increment returns the counter value before the update. Decrement returns the value after the update.


<a id="checkaccessfullymapped"></a>

#### CheckAccessFullyMapped (opcode 71)

```llvm
declare i1 @dx.op.checkAccessFullyMapped.TY(
    i32 %opcode,
    T %status)
```

##### Parameters

- `status`: status result from the Sample, Gather or Load operation

##### Result

nonzero if all values accessed mapped tiles in a tiled resource

<a id="getdimensions"></a>

#### GetDimensions (opcode 72)

```llvm
declare %dx.types.Dimensions @dx.op.getDimensions(
    i32 %opcode,
    %dx.types.Handle %handle,
    i32 %mipLevel)
```

##### Parameters

- `handle`: resource handle to query
- `mipLevel`: mip level to query

##### Result


The four fields of `%dx.types.Dimensions` depend on the resource type.


| Valid resource types | c0 | c1 | c2 | c3 |
| --- | --- | --- | --- | --- |
| [RW]Texture1D | width | undef | undef | MIP levels |
| [RW]Texture1DArray | width | array size | undef | MIP levels |
| [RW]Texture2D | width | height | undef | MIP levels |
| [RW]Texture2DArray | width | height | array size | MIP levels |
| [RW]Texture3D | width | height | depth | MIP levels |
| [RW]Texture2DMS | width | height | undef | samples |
| [RW]Texture2DMSArray | width | height | array size | samples |
| TextureCube | width | height | undef | MIP levels |
| TextureCubeArray | width | height | array size | MIP levels |
| [RW]TypedBuffer | width | undef | undef | undef |
| [RW]RawBuffer | width | undef | undef | undef |
| [RW]StructuredBuffer | width | undef | undef | undef |


The mip count is `undef` for RW resources. The validator checks that the shader does not use `undef` components.

There is no GetDimensions that returns float values.

<a id="texturegather"></a>

#### TextureGather (opcode 73)

```llvm
declare %dx.types.ResRet.TY @dx.op.textureGather.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %channel)
```

##### Parameters


- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`, `coord1`: X and Y coordinates.
- `coord2`: Array slice for `Texture2DArray`, Z direction for cube textures, or `undef` for `Texture2D`.
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`: Optional X and Y texel offsets for `Texture2D` and `Texture2DArray`. Cube textures use `undef`.
- `channel`: Component to gather.


##### Result

The four gathered values and resource mapping status.

| Valid resource type | # of active coordinates | # of active offsets |
| --- | --- | --- |
| Texture2D | 2 (c0, c1) | 2 (o0, o1) |
| Texture2DArray | 3 (c0, c1, c2 = array slice) | 2 (o0, o1) |
| TextureCube | 3 (c0, c1, c2) | 0 |
| TextureCubeArray | 4 (c0, c1, c2, c3 = array slice) | 0 |

<a id="texturegathercmp"></a>

#### TextureGatherCmp (opcode 74)

```llvm
declare %dx.types.ResRet.TY @dx.op.textureGatherCmp.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1,
    i32 %channel,
    float %compareValue)
```

##### Parameters


- `srv`: handle of SRV to sample
- `sampler`: handle of sampler to use
- `coord0`, `coord1`: X and Y coordinates.
- `coord2`: Array slice for `Texture2DArray`, Z direction for cube textures, or `undef` for `Texture2D`.
- `coord3`: Array slice for `TextureCubeArray`, otherwise `undef`.
- `offset0`, `offset1`: Optional X and Y texel offsets for `Texture2D` and `Texture2DArray`. Cube textures use `undef`.
- `channel`: Component to gather.
- `compareValue`: Reference value for each comparison.


##### Result


Four [comparison results](common-shader-internals.md#gather) and mapping status.


Valid resource types and active coordinates/offsets are the same as for the [TextureGather](#texturegather) operation.

<a id="texturegatherraw"></a>

#### TextureGatherRaw (opcode 223)

```llvm
declare %dx.types.ResRet.TY @dx.op.textureGatherRaw.TY(
    i32 %opcode,
    %dx.types.Handle %srv,
    %dx.types.Handle %sampler,
    float %coord0,
    float %coord1,
    float %coord2,
    float %coord3,
    i32 %offset0,
    i32 %offset1)
```

##### Parameters


- `srv`: handle of type-matched SRV to gather from
- `sampler`: handle of sampler to use
- `coord0`, `coord1`: X and Y coordinates.
- `coord2`: Array slice for `Texture2DArray`, or `undef` for `Texture2D`.
- `coord3`: `undef`.
- `offset0`, `offset1`: Optional X and Y texel offsets.


##### Result


Four [raw texels](common-shader-internals.md#raw-gather) and mapping status.


<a id="texture2dmsgetsampleposition"></a>

#### Texture2DMSGetSamplePosition (opcode 75)

```llvm
declare %dx.types.SamplePos @dx.op.texture2DMSGetSamplePosition(
    i32 %opcode,
    %dx.types.Handle %srv,
    i32 %index)
```

##### Parameters

- `srv`: handle of SRV to sample
- `index`: zero-based sample index

##### Result

Returns the sample position for the texture. See the [restriction on querying programmable sample positions](rasterization.md#sample-shader-samplepos).

<a id="rendertargetgetsampleposition"></a>

#### RenderTargetGetSamplePosition (opcode 76)

```llvm
declare %dx.types.SamplePos @dx.op.renderTargetGetSamplePosition(
    i32 %opcode,
    i32 %index)
```

##### Parameters

- `index`: zero-based sample index

##### Result

Returns the sample position for the render target. See the [restriction on querying programmable sample positions](rasterization.md#sample-shader-samplepos).

<a id="rendertargetgetsamplecount"></a>

#### RenderTargetGetSampleCount (opcode 77)

```llvm
declare i32 @dx.op.renderTargetGetSampleCount(
    i32 %opcode)
```

##### Result

Returns the sample count of the render target.

<a id="calculatelod"></a>

#### CalculateLOD (opcode 81)

```llvm
declare float @dx.op.calculateLOD.TY(
    i32 %opcode,
    %dx.types.Handle %handle,
    %dx.types.Handle %sampler,
    T %coord0,
    T %coord1,
    T %coord2,
    i1 %clamped)
```

##### Parameters

- `handle`: resource handle
- `sampler`: sampler handle
- `coord0`: coordinate
- `coord1`: coordinate
- `coord2`: coordinate
- `clamped`: 1 if clamped LOD should be calculated, 0 for unclamped

##### Result

level of detail

| Valid resource type | # of active coordinates |
| --- | --- |
| Texture1D, Texture1DArray | 1 (c0) |
| Texture2D, Texture2DArray | 2 (c0, c1) |
| Texture3D | 3 (c0, c1, c2) |
| TextureCube, TextureCubeArray | 3 (c0, c1, c2) |

<a id="sampler-feedback-instructions"></a>

### Sampler feedback instructions

The [common sampler feedback contract](common-shader-internals.md#sampler-feedback) defines map updates, stage and capability requirements, paired-resource identity and the zero-offset footprint.

For `Texture2D`, the active coordinates are `c0` and `c1`. For `Texture2DArray`, `c2` additionally selects the array slice. These resource kinds and active components apply to all four instructions.

For modules targeting validator 1.9 or later, use of any sampler feedback instruction sets bit 26 of the `i64` shader flags value carried by entry function property tag `kDxilShaderFlagsTag` (0).

<a id="writesamplerfeedback"></a>

#### WriteSamplerFeedback (opcode 174)

```llvm
declare void @dx.op.writeSamplerFeedback(
    i32 %opcode,
    %dx.types.Handle %feedbackTex,
    %dx.types.Handle %sampledTex,
    %dx.types.Handle %sampler,
    float %c0,
    float %c1,
    float %c2,
    float %c3,
    float %clamp)
```

##### Parameters

- `feedbackTex`: Handle of the feedback texture UAV.
- `sampledTex`: Handle of the sampled texture SRV.
- `sampler`: Sampler handle.
- `c0`, `c1`, `c2`, `c3`: Texture coordinates.
- `clamp`: LOD clamp.

<a id="writesamplerfeedbackbias"></a>

#### WriteSamplerFeedbackBias (opcode 175)

```llvm
declare void @dx.op.writeSamplerFeedbackBias(
    i32 %opcode,
    %dx.types.Handle %feedbackTex,
    %dx.types.Handle %sampledTex,
    %dx.types.Handle %sampler,
    float %c0,
    float %c1,
    float %c2,
    float %c3,
    float %bias,
    float %clamp)
```

##### Parameters

- `feedbackTex`: Handle of the feedback texture UAV.
- `sampledTex`: Handle of the sampled texture SRV.
- `sampler`: Sampler handle.
- `c0`, `c1`, `c2`, `c3`: Texture coordinates.
- `bias`: LOD bias in `[-16.f, 15.99f]`.
- `clamp`: LOD clamp.

<a id="writesamplerfeedbacklevel"></a>

#### WriteSamplerFeedbackLevel (opcode 176)

```llvm
declare void @dx.op.writeSamplerFeedbackLevel(
    i32 %opcode,
    %dx.types.Handle %feedbackTex,
    %dx.types.Handle %sampledTex,
    %dx.types.Handle %sampler,
    float %c0,
    float %c1,
    float %c2,
    float %c3,
    float %lod)
```

##### Parameters

- `feedbackTex`: Handle of the feedback texture UAV.
- `sampledTex`: Handle of the sampled texture SRV.
- `sampler`: Sampler handle.
- `c0`, `c1`, `c2`, `c3`: Texture coordinates.
- `lod`: Explicit mip level.

<a id="writesamplerfeedbackgrad"></a>

#### WriteSamplerFeedbackGrad (opcode 177)

```llvm
declare void @dx.op.writeSamplerFeedbackGrad(
    i32 %opcode,
    %dx.types.Handle %feedbackTex,
    %dx.types.Handle %sampledTex,
    %dx.types.Handle %sampler,
    float %c0,
    float %c1,
    float %c2,
    float %c3,
    float %ddx0,
    float %ddx1,
    float %ddx2,
    float %ddy0,
    float %ddy1,
    float %ddy2,
    float %clamp)
```

##### Parameters

- `feedbackTex`: Handle of the feedback texture UAV.
- `sampledTex`: Handle of the sampled texture SRV.
- `sampler`: Sampler handle.
- `c0`, `c1`, `c2`, `c3`: Texture coordinates.
- `ddx0`, `ddx1`, `ddx2`: Rates of change of the texture coordinates in the x direction.
- `ddy0`, `ddy1`, `ddy2`: Rates of change of the texture coordinates in the y direction.
- `clamp`: LOD clamp.

<a id="atomic-and-barrier-operations"></a>

### Resource atomic operations

The `i64` overloads of `AtomicBinOp` and `AtomicCompareExchange` require
SM6.6 or later. They support raw and structured buffers bound through root
descriptors. Typed-resource and groupshared 64-bit atomic support is reported
by [`D3D12_FEATURE_DATA_D3D12_OPTIONS9`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options9).
Descriptor heap resources require the corresponding
[`OPTIONS11` capability](devices-and-capabilities.md#d3d12_feature_data_d3d12_options11).

<a id="atomicbinopcode"></a>

#### AtomicBinOpCode

```cpp
enum class AtomicBinOpCode : unsigned {
  Add,
  And,
  Or,
  Xor,
  IMin,
  IMax,
  UMin,
  UMax,
  Exchange,
  Invalid // Must be last.
};
```

<a id="atomicbinop"></a>

#### AtomicBinOp (opcode 78)

```llvm
declare T @dx.op.atomicBinOp.TY(
    i32 %opcode,
    %dx.types.Handle %handle,
    i32 %atomicOp,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    T %newValue)
```

##### Parameters

- `handle`: UAV handle.
- `atomicOp`: atomic operation as per DXIL::AtomicBinOpCode
- `offset0`: Byte offset for a raw buffer, element index for other buffers, or the first texture coordinate.
- `offset1`: Byte offset within a structure for structured buffers, or the second texture coordinate.
- `offset2`: offset
- `newValue`: new value

##### Result

the original value in the location updated

| Valid resource type | # of active coordinates |
| --- | --- |
| RWTexture1D | 1 (c0) |
| RWTexture1DArray | 2 (c0, c1 = array slice) |
| RWTexture2D | 2 (c0, c1) |
| RWTexture2DArray | 3 (c0, c1, c2 = array slice) |
| RWTexture3D | 3 (c0, c1, c2) |
| RWTypedBuffer | 1 (c0 in elements) |
| RWRawBuffer | 1 (c0 in bytes) |
| RWStructuredBuffer | 2 (c0 in elements, c1 - byte offset into the element) |

The driver compiler is free to specialize the corresponding GPU instruction if the return value is unused.

<a id="atomiccompareexchange"></a>

#### AtomicCompareExchange (opcode 79)

```llvm
declare T @dx.op.atomicCompareExchange.TY(
    i32 %opcode,
    %dx.types.Handle %handle,
    i32 %offset0,
    i32 %offset1,
    i32 %offset2,
    T %compareValue,
    T %newValue)
```

##### Parameters

- `handle`: UAV handle.
- `offset0`: Byte offset for a raw buffer, element index for other buffers, or the first texture coordinate.
- `offset1`: Byte offset within a structure for structured buffers, or the second texture coordinate.
- `offset2`: offset
- `compareValue`: value to compare for exchange
- `newValue`: new value

##### Result

the original value in the location updated

| Valid resource type | # of active coordinates |
| --- | --- |
| RWTexture1D | 1 (c0) |
| RWTexture1DArray | 2 (c0, c1 = array slice) |
| RWTexture2D | 2 (c0, c1) |
| RWTexture2DArray | 3 (c0, c1, c2 = array slice) |
| RWTexture3D | 3 (c0, c1, c2) |
| RWTypedBuffer | 1 (c0 in elements) |
| RWRawBuffer | 1 (c0 in bytes) |
| RWStructuredBuffer | 2 (c0 in elements, c1 - byte offset into the element) |

The driver compiler is free to specialize the corresponding GPU instruction if the return value is unused.

<a id="conversion-helpers"></a>

### Conversion helpers

`TempRegLoad` and `TempRegStore` read and write one component of a [DXBC temporary register](dxbc.md#inst_tempDCL). The DXBC-to-DXIL converter uses these calls while translating register accesses. By default, its cleanup pass replaces the calls with LLVM loads and stores and promotes eligible variables to SSA values, unless callers explicitly disable that cleanup.

For both operations, the converter encodes `index` as `4 * register number + component`, where `x`, `y`, `z` and `w` correspond to 0 through 3. For example, `r2.z` has index 10.

<a id="tempregload"></a>

#### TempRegLoad (opcode 0)

```llvm
declare T @dx.op.tempRegLoad.TY(
    i32 %opcode,
    i32 %index)
```

##### Parameters

- `index`: linearized register index

##### Result

register value

<a id="tempregstore"></a>

#### TempRegStore (opcode 1)

```llvm
declare void @dx.op.tempRegStore.TY(
    i32 %opcode,
    i32 %index,
    T %value)
```

##### Parameters

- `index`: linearized register index
- `value`: value to store

<a id="minprecxregload"></a>

#### MinPrecXRegLoad (opcode 2, deprecated)

```llvm
declare T @dx.op.minPrecXRegLoad.TY(
    i32 %opcode,
    float* %regIndex,
    i32 %index,
    i8 %component)
```

##### Parameters

- `regIndex`: pointer to indexable register
- `index`: Element of the indexable register array.
- `component`: Component of the selected element.

##### Result

register value

Old DXBC-to-DXIL converters used this instruction, and then the DXIL cleanup pass replaced it. It has not been emitted since 2017.

<a id="minprecxregstore"></a>

#### MinPrecXRegStore (opcode 3, deprecated)

```llvm
declare void @dx.op.minPrecXRegStore.TY(
    i32 %opcode,
    float* %regIndex,
    i32 %index,
    i8 %component,
    T %value)
```

##### Parameters

- `regIndex`: pointer to indexable register
- `index`: Element of the indexable register array.
- `component`: Component of the selected element.
- `value`: value to store

Old DXBC-to-DXIL converters used this instruction, and then the DXIL cleanup pass replaced it. It has not been emitted since 2017.

<a id="cyclecounterlegacy"></a>

#### CycleCounterLegacy (opcode 109, historical)


`CycleCounterLegacy` is a historical operation unsupported in D3D12.


```llvm
declare %dx.types.twoi32 @dx.op.cycleCounterLegacy(
    i32 %opcode)
```

<a id="graphics-signatures-and-system-values"></a>

### Graphics signatures and system values

See [signature metadata](#signatures), [hull data flow](tessellation.md#dxil-hull-data-flow), [domain inputs](tessellation.md#domain-inputs) and [geometry processing](geometry-shaders-and-stream-output.md).

<a id="loadinput"></a>

#### LoadInput (opcode 4)

```llvm
declare T @dx.op.loadInput.TY(
    i32 %opcode,
    i32 %inputSigId,
    i32 %rowIndex,
    i8 %colIndex,
    i32 %gsVertexAxis)
```

##### Parameters

- `inputSigId`: input signature element ID
- `rowIndex`: row index relative to element
- `colIndex`: column index relative to element
- `gsVertexAxis`: Vertex index for hull and domain control point inputs and geometry shader vertex inputs. Use `undef` for [other inputs](#accessing-signature-value-in-operations).

##### Result

input value

<a id="storeoutput"></a>

#### StoreOutput (opcode 5)

```llvm
declare void @dx.op.storeOutput.TY(
    i32 %opcode,
    i32 %outputSigId,
    i32 %rowIndex,
    i8 %colIndex,
    T %value)
```

##### Parameters

- `outputSigId`: output signature element ID
- `rowIndex`: row index relative to element
- `colIndex`: column index relative to element
- `value`: value to store

<a id="emitstream"></a>

#### EmitStream (opcode 97)

```llvm
declare void @dx.op.emitStream(
    i32 %opcode,
    i8 %streamId)
```

##### Parameters

- `streamId`: target stream ID for operation

<a id="cutstream"></a>

#### CutStream (opcode 98)

```llvm
declare void @dx.op.cutStream(
    i32 %opcode,
    i8 %streamId)
```

##### Parameters

- `streamId`: target stream ID for operation

<a id="emitthencutstream"></a>

#### EmitThenCutStream (opcode 99)

```llvm
declare void @dx.op.emitThenCutStream(
    i32 %opcode,
    i8 %streamId)
```

##### Parameters

- `streamId`: target stream ID for operation

<a id="gsinstanceid"></a>

#### GSInstanceID (opcode 100)

See [geometry shader instance ID](geometry-shaders-and-stream-output.md#gs-invocation).

```llvm
declare T @dx.op.gsInstanceID.TY(
    i32 %opcode)
```

<a id="loadoutputcontrolpoint"></a>

#### LoadOutputControlPoint (opcode 103)

[Read an output control point](tessellation.md#dxil-hull-data-flow).

```llvm
declare T @dx.op.loadOutputControlPoint.TY(
    i32 %opcode,
    i32 %inputSigId,
    i32 %row,
    i8 %col,
    i32 %index)
```

##### Parameters

- `inputSigId`: Output control point signature element ID.
- `row`: row, relative to the element
- `col`: column, relative to the element
- `index`: vertex/point index

<a id="loadpatchconstant"></a>

#### LoadPatchConstant (opcode 104)

[Read patch constant data](tessellation.md#dxil-hull-data-flow).

```llvm
declare T @dx.op.loadPatchConstant.TY(
    i32 %opcode,
    i32 %inputSigId,
    i32 %row,
    i8 %col)
```

##### Parameters

- `inputSigId`: input signature element ID
- `row`: row, relative to the element
- `col`: column, relative to the element

<a id="domainlocation"></a>

#### DomainLocation (opcode 105)

[Read a domain coordinate](tessellation.md#domain-system-values).

```llvm
declare T @dx.op.domainLocation.TY(
    i32 %opcode,
    i8 %component)
```

##### Parameters

- `component`: Constant index of the [domain coordinate](tessellation.md#domain-system-values) to read.

<a id="storepatchconstant"></a>

#### StorePatchConstant (opcode 106)

[Write patch constant data](tessellation.md#dxil-hull-data-flow).

```llvm
declare void @dx.op.storePatchConstant.TY(
    i32 %opcode,
    i32 %outputSigID,
    i32 %row,
    i8 %col,
    T %value)
```

##### Parameters

- `outputSigID`: output signature element ID
- `row`: row, relative to the element
- `col`: column, relative to the element
- `value`: value to store

<a id="outputcontrolpointid"></a>

#### OutputControlPointID (opcode 107)

See [output control point ID](tessellation.md#dxil-hull-data-flow).

```llvm
declare T @dx.op.outputControlPointID.TY(
    i32 %opcode)
```

<a id="primitiveid"></a>

#### PrimitiveID (opcode 108)

See [primitive ID](geometry-shaders-and-stream-output.md#gs-invocation) or [patch ID](tessellation.md#domain-system-values).

```llvm
declare T @dx.op.primitiveID.TY(
    i32 %opcode)
```

<a id="viewid"></a>

#### ViewID (opcode 138)

```llvm
declare T @dx.op.viewID.TY(
    i32 %opcode)
```

##### Result

The [view index](vertex-processing.md#geometry-view-id) (`SV_ViewID`).

<a id="startvertexlocation"></a>

#### StartVertexLocation (opcode 256)

```llvm
declare T @dx.op.startVertexLocation.TY(
    i32 %opcode)
```

##### Result

`BaseVertexLocation` for [`DrawIndexedInstanced`](vertex-processing.md#drawindexedinstanced) or `StartVertexLocation` for [`DrawInstanced`](vertex-processing.md#drawinstanced).

<a id="startinstancelocation"></a>

#### StartInstanceLocation (opcode 257)

```llvm
declare T @dx.op.startInstanceLocation.TY(
    i32 %opcode)
```

##### Result

`StartInstanceLocation` for [`DrawIndexedInstanced`](vertex-processing.md#drawindexedinstanced) or [`DrawInstanced`](vertex-processing.md#drawinstanced).

<a id="arithmetic-operations"></a>

### Arithmetic, bit operations and conversions

In the behavioral pseudocode, `src0`, `src1` and subsequent source names
denote data operands in declaration order after `opcode`. Aggregate result
fields are selected with `extractvalue`.

See [FP32 shader functions](numeric-and-data-rules.md#fp32-functions) for precision requirements and exceptional values. [Native 16-bit](numeric-and-data-rules.md#native16)
and [double-precision](numeric-and-data-rules.md#numeric-3-1-4) operations use
their type-specific numeric requirements. For FP32 operations, see [Denormals and data movement](numeric-and-data-rules.md#shader-denorm-mode).

See [numeric rules](numeric-and-data-rules.md#numeric-3-1), [integer operations](common-shader-internals.md#integer-instructions) and [rounding](common-shader-internals.md#float-rounding).

<a id="fabs"></a>

#### FAbs (opcode 6)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

The FAbs instruction simply forces the sign of the number(s) on the source operand positive, including on INF and denorm values.
Applying FAbs on NaN preserves NaN, although the particular NaN bit pattern that results is not defined.

<a id="saturate"></a>

#### Saturate (opcode 7)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

The Saturate instruction performs the following operation on its input value:

min(1.0f, max(0.0f, value))

where min() and max() in the above expression behave in the way Min and Max behave.

Saturate(NaN) returns 0, by the rules for min and max.

<a id="special-float-classifications"></a>

#### Floating-point classification

`IsNaN`, `IsInf`, `IsFinite` and `IsNormal` select the predicates of the `IsSpecialFloat` class.

<a id="special-float-fp16-availability"></a>

The `f16` overloads of `IsNaN`, `IsInf`, `IsFinite` and `IsNormal` require Shader Model 6.9 or later.

<a id="isnan"></a>

#### IsNaN (opcode 8)

```llvm
declare B @dx.op.isSpecialFloat.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

Returns true if x is NAN or QNAN, false otherwise.

<a id="isinf"></a>

#### IsInf (opcode 9)

```llvm
declare B @dx.op.isSpecialFloat.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

Returns true if x is +INF or -INF, false otherwise.

<a id="isfinite"></a>

#### IsFinite (opcode 10)

```llvm
declare B @dx.op.isSpecialFloat.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

Returns true if x is finite, false otherwise.

<a id="isnormal"></a>

#### IsNormal (opcode 11)

Returns true for a normal, finite, nonzero floating-point value. Returns false for zero, subnormal values, infinities and NaNs.

```llvm
declare B @dx.op.isSpecialFloat.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

<a id="cos"></a>

#### Cos (opcode 12)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Cosine](numeric-and-data-rules.md#fp32-trigonometric) of `value`.

<a id="sin"></a>

#### Sin (opcode 13)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Sine](numeric-and-data-rules.md#fp32-trigonometric) of `value`.

<a id="tan"></a>

#### Tan (opcode 14)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Tangent](numeric-and-data-rules.md#fp32-trigonometric) of `value`.

<a id="acos"></a>

#### Acos (opcode 15)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Arccosine](numeric-and-data-rules.md#fp32-inverse-trigonometric) of `value`.

<a id="asin"></a>

#### Asin (opcode 16)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Arcsine](numeric-and-data-rules.md#fp32-inverse-trigonometric) of `value`.

<a id="atan"></a>

#### Atan (opcode 17)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Arctangent](numeric-and-data-rules.md#fp32-inverse-trigonometric) of `value`.

<a id="hcos"></a>

#### Hcos (opcode 18)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Hyperbolic cosine](numeric-and-data-rules.md#fp32-hyperbolic) of `value`.

<a id="hsin"></a>

#### Hsin (opcode 19)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Hyperbolic sine](numeric-and-data-rules.md#fp32-hyperbolic) of `value`.

<a id="htan"></a>

#### Htan (opcode 20)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Hyperbolic tangent](numeric-and-data-rules.md#fp32-hyperbolic) of `value`.

<a id="exp"></a>

#### Exp (opcode 21)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Base-2 exponential](numeric-and-data-rules.md#fp32-exponential-logarithm) of `value`.

<a id="frc"></a>

#### Frc (opcode 22)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Fractional part](numeric-and-data-rules.md#fp32-rounding) of `value`.

<a id="log"></a>

#### Log (opcode 23)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Base-2 logarithm](numeric-and-data-rules.md#fp32-exponential-logarithm) of `value`. The HLSL `log` intrinsic returns the natural logarithm.

<a id="sqrt"></a>

#### Sqrt (opcode 24)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Square root](numeric-and-data-rules.md#fp32-roots-reciprocals) of `value`.

<a id="rsqrt"></a>

#### Rsqrt (opcode 25)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

[Reciprocal square root](numeric-and-data-rules.md#fp32-roots-reciprocals) of `value`.

<a id="round_ne"></a>

#### Round_ne (opcode 26)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

`value` [rounded to nearest, ties to even](numeric-and-data-rules.md#fp32-rounding).

<a id="round_ni"></a>

#### Round_ni (opcode 27)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

`value` [rounded toward negative infinity](numeric-and-data-rules.md#fp32-rounding).

<a id="round_pi"></a>

#### Round_pi (opcode 28)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

`value` [rounded toward positive infinity](numeric-and-data-rules.md#fp32-rounding).

<a id="round_z"></a>

#### Round_z (opcode 29)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

`value` [rounded toward zero](numeric-and-data-rules.md#fp32-rounding).

<a id="bfrev"></a>

#### Bfrev (opcode 30)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

Reverses the order of the bits. For example given 0x12345678 the result would be 0x1e6a2c48.

<a id="countbits"></a>

#### Countbits (opcode 31)

```llvm
declare I @dx.op.unaryBits.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

Counts the number of bits in the input integer.

<a id="firstbitlo"></a>

#### FirstbitLo (opcode 32)

```llvm
declare I @dx.op.unaryBits.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

Returns the integer position of the first bit set in the 32-bit input starting from the LSB. For example, 0x00000002 would return 1. Returns 0xffffffff if no match was found.

<a id="firstbithi"></a>

#### FirstbitHi (opcode 33)

```llvm
declare I @dx.op.unaryBits.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

Returns the integer position of the first bit set in the 32-bit input starting from the MSB. For example, 0x10000000 would return 3. Returns 0xffffffff if no match was found.

<a id="firstbitshi"></a>

#### FirstbitSHi (opcode 34)

```llvm
declare I @dx.op.unaryBits.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

Returns the first 0 from the MSB if the number is negative, else the first 1 from the MSB. Returns 0xffffffff if no match was found.

<a id="fmax"></a>

#### FMax (opcode 35)

```llvm
declare T @dx.op.binary.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

##### Result

[Maximum](numeric-and-data-rules.md#fp32-minimum-maximum) of `a` and `b`.

<a id="fmin"></a>

#### FMin (opcode 36)

```llvm
declare T @dx.op.binary.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

##### Result

[Minimum](numeric-and-data-rules.md#fp32-minimum-maximum) of `a` and `b`.

<a id="imax"></a>

#### IMax (opcode 37)

```llvm
declare T @dx.op.binary.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

IMax(a,b) returns a if a > b, else b.

<a id="imin"></a>

#### IMin (opcode 38)

```llvm
declare T @dx.op.binary.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

IMin(a,b) returns a if a < b, else b.

<a id="umax"></a>

#### UMax (opcode 39)

```llvm
declare T @dx.op.binary.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

unsigned integer maximum. UMax(a,b) = a > b ? a : b

<a id="umin"></a>

#### UMin (opcode 40)

```llvm
declare T @dx.op.binary.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

unsigned integer minimum. UMin(a,b) = a < b ? a : b

<a id="imul"></a>

#### IMul (opcode 41)

```llvm
declare %dx.types.twoi32 @dx.op.binaryWithTwoOuts.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

IMul multiplies two signed 32-bit operands to produce the full 64-bit result. The first aggregate field contains the high 32 bits. The second contains the low 32 bits.

<a id="umul"></a>

#### UMul (opcode 42)

```llvm
declare %dx.types.twoi32 @dx.op.binaryWithTwoOuts.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

Unsigned multiplication of `src0` and `src1` produces a full 64-bit result.

As for [`IMul`](#imul), the first result field contains the high 32 bits and the second contains the low 32 bits.

Unused aggregate result fields need not be extracted.

<a id="udiv"></a>

#### UDiv (opcode 43)

```llvm
declare %dx.types.twoi32 @dx.op.binaryWithTwoOuts.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

destQUOT, destREM = UDiv(src0, src1);

unsigned divide of the 32-bit operand src0 by the 32-bit operand src1.

The results of the divides are the 32-bit quotients (placed in destQUOT) and 32-bit remainders (placed in destREM).

Divide by zero returns 0xffffffff for both quotient and remainder.

Unused aggregate result fields need not be extracted.

<a id="uaddc"></a>

#### UAddc (opcode 44)

```llvm
declare %dx.types.i32c @dx.op.binaryWithCarryOrBorrow.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

##### Result

operation result with carry/borrow value

dest0, dest1 = UAddc(src0, src1)

unsigned add of 32-bit operands src0 and src1, placing the LSB part of the 32-bit result in dest0.
The second result is true when the addition produces a carry.

<a id="usubb"></a>

#### USubb (opcode 45)

```llvm
declare %dx.types.i32c @dx.op.binaryWithCarryOrBorrow.TY(
    i32 %opcode,
    T %a,
    T %b)
```

##### Parameters

- `a`: input value
- `b`: input value

##### Result

operation result with carry/borrow value

The first result is the low 32 bits of `src0 - src1`. The second result is true when the subtraction produces a borrow.

<a id="fmad"></a>

#### FMad (opcode 46)

```llvm
declare T @dx.op.tertiary.TY(
    i32 %opcode,
    T %a,
    T %b,
    T %c)
```

##### Parameters

- `a`: first factor
- `b`: second factor
- `c`: addend

##### Result

The result is `a * b + c`. The implementation may round the product separately or fuse the multiplication and addition. For `precise` operations, the driver must make the same choice at every instance of this instruction and must not reassociate the operations. See [FP32 compound arithmetic](numeric-and-data-rules.md#compound-arithmetic).

<a id="fma"></a>

#### Fma (opcode 47)

```llvm
declare T @dx.op.tertiary.TY(
    i32 %opcode,
    T %a,
    T %b,
    T %c)
```

##### Parameters

- `a`: first factor
- `b`: second factor
- `c`: addend

##### Result

The result is `a * b + c` in double precision, with a single rounding after the addition. The product is not rounded separately. The result must be accurate to 0.5 ULP.

<a id="imad"></a>

#### IMad (opcode 48)

```llvm
declare T @dx.op.tertiary.TY(
    i32 %opcode,
    T %a,
    T %b,
    T %c)
```

##### Parameters

- `a`: first value for FMA, the first factor
- `b`: second value for FMA, the second factor
- `c`: third value for FMA, the addend

Signed integer multiply & add

IMad(a,b,c) = a * b + c

<a id="umad"></a>

#### UMad (opcode 49)

```llvm
declare T @dx.op.tertiary.TY(
    i32 %opcode,
    T %a,
    T %b,
    T %c)
```

##### Parameters

- `a`: first value for FMA, the first factor
- `b`: second value for FMA, the second factor
- `c`: third value for FMA, the addend

Unsigned integer multiply & add.

Umad(a,b,c) = a * b + c

<a id="msad"></a>

#### Msad (opcode 50)

```llvm
declare T @dx.op.tertiary.TY(
    i32 %opcode,
    T %a,
    T %b,
    T %c)
```

##### Parameters

- `a`: packed reference bytes
- `b`: packed source bytes
- `c`: accumulator

Returns the masked Sum of Absolute Differences.

dest = msad(ref, src, accum)

ref: contains 4 packed 8-bit unsigned integers in 32 bits.

src: contains 4 packed 8-bit unsigned integers in 32 bits.

accum: a 32-bit unsigned integer, providing an existing accumulation.

dest receives the result of the masked SAD operation added to the accumulation value.

```c++
    UINT msad( UINT ref, UINT src, UINT accum )
    {
        for (UINT i = 0; i < 4; i++)
        {
            BYTE refByte, srcByte, absDiff;

            refByte = (BYTE)(ref >> (i * 8));
            if (!refByte)
            {
                continue;
            }

            srcByte = (BYTE)(src >> (i * 8));
            if (refByte >= srcByte)
            {
                absDiff = refByte - srcByte;
            }
            else
            {
                absDiff = srcByte - refByte;
            }

            // The recommended overflow behavior for MSAD is
            // to do a 32-bit saturate. This is not
            // required, however, and wrapping is allowed.
            // So from an application point of view,
            // overflow behavior is undefined.
            if (UINT_MAX - accum < absDiff)
            {
                accum = UINT_MAX;
                break;
            }

            accum += absDiff;
        }

        return accum;
    }
```

<a id="ibfe"></a>

#### Ibfe (opcode 51)

```llvm
declare T @dx.op.tertiary.TY(
    i32 %opcode,
    T %a,
    T %b,
    T %c)
```

##### Parameters

- `a`: bit-field width
- `b`: bit-field offset
- `c`: value to extract from

dest = Ibfe(src0, src1, src2)

Given a range of bits in a number, shift those bits to the LSB and sign extend the MSB of the range.

width : The LSB 5 bits of src0 (0-31).

offset: The LSB 5 bits of src1 (0-31)

```text
    if( width == 0 )
    {
        dest = 0
    }
    else if( width + offset < 32 )
    {
        shl dest, src2, 32-(width+offset)
        ishr dest, dest, 32-width
    }
    else
    {
        ishr dest, src2, offset
    }
```

<a id="ubfe"></a>

#### Ubfe (opcode 52)

```llvm
declare T @dx.op.tertiary.TY(
    i32 %opcode,
    T %a,
    T %b,
    T %c)
```

##### Parameters

- `a`: bit-field width
- `b`: bit-field offset
- `c`: value to extract from

dest = ubfe(src0, src1, src2)

Given a range of bits in a number, shift those bits to the LSB and set remaining bits to 0.

width : The LSB 5 bits of src0 (0-31).

offset: The LSB 5 bits of src1 (0-31).

Given width, offset:

```text
    if( width == 0 )
    {
        dest = 0
    }
    else if( width + offset < 32 )
    {
        shl dest, src2, 32-(width+offset)
        ushr dest, dest, 32-width
    }
    else
    {
        ushr dest, src2, offset
    }
```

<a id="bfi"></a>

#### Bfi (opcode 53)

```llvm
declare T @dx.op.quaternary.TY(
    i32 %opcode,
    T %width,
    T %offset,
    T %value,
    T %replacedValue)
```

##### Parameters

- `width`: the bitfield width to take from the value
- `offset`: the bitfield offset to replace in the value
- `value`: the number the bits are taken from
- `replacedValue`: the number with bits to be replaced

Given a bit range from the LSB of a number, place that number of bits in another number at any offset.

dst = Bfi(src0, src1, src2, src3);

The LSB 5 bits of src0 provide the bitfield width (0-31) to take from src2.
The LSB 5 bits of src1 provide the bitfield offset (0-31) to start replacing bits in the  number read from src3.
Given width, offset: `bitmask = (((1 << width)-1) << offset) & 0xffffffff`, `dest = ((src2 << offset) & bitmask) | (src3 & ~bitmask)`

<a id="dot2"></a>

#### Dot2 (opcode 54)

```llvm
declare T @dx.op.dot2.TY(
    i32 %opcode,
    T %ax,
    T %ay,
    T %bx,
    T %by)
```

##### Parameters

- `ax`: the first component of the first vector
- `ay`: the second component of the first vector
- `bx`: the first component of the second vector
- `by`: the second component of the second vector

##### Result

Two-dimensional vector dot-product

<a id="dot3"></a>

#### Dot3 (opcode 55)

```llvm
declare T @dx.op.dot3.TY(
    i32 %opcode,
    T %ax,
    T %ay,
    T %az,
    T %bx,
    T %by,
    T %bz)
```

##### Parameters

- `ax`: the first component of the first vector
- `ay`: the second component of the first vector
- `az`: the third component of the first vector
- `bx`: the first component of the second vector
- `by`: the second component of the second vector
- `bz`: the third component of the second vector

##### Result

Three-dimensional vector dot-product

<a id="dot4"></a>

#### Dot4 (opcode 56)

```llvm
declare T @dx.op.dot4.TY(
    i32 %opcode,
    T %ax,
    T %ay,
    T %az,
    T %aw,
    T %bx,
    T %by,
    T %bz,
    T %bw)
```

##### Parameters

- `ax`: the first component of the first vector
- `ay`: the second component of the first vector
- `az`: the third component of the first vector
- `aw`: the fourth component of the first vector
- `bx`: the first component of the second vector
- `by`: the second component of the second vector
- `bz`: the third component of the second vector
- `bw`: the fourth component of the second vector

##### Result

Four-dimensional vector dot-product

<a id="makedouble"></a>

#### MakeDouble (opcode 101)

```llvm
declare T @dx.op.makeDouble.TY(
    i32 %opcode,
    i32 %lo,
    i32 %hi)
```

##### Parameters

- `lo`: low part of double
- `hi`: high part of double

##### Result

The `double` whose bit pattern has `lo` in bits 0–31 and `hi` in bits 32–63. For example, `lo = 0` and `hi = 0x3ff00000` produce `1.0`.

<a id="splitdouble"></a>

#### SplitDouble (opcode 102)

```llvm
declare %dx.types.splitdouble @dx.op.splitDouble.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: value to split

##### Result

Field 0 of `%dx.types.splitdouble` contains bits 0–31 of `value`. Field 1 contains bits 32–63. Passing these fields in order to [`MakeDouble`](#makedouble) reconstructs the original bit pattern.

<a id="bitcasti16tof16"></a>

#### BitcastI16toF16 (opcode 124)

```llvm
declare half @dx.op.bitcastI16toF16(
    i32 %opcode,
    i16 %value)
```

##### Parameters

- `value`: input value

##### Result

The 16 bits of `value` reinterpreted as `half`.

<a id="bitcastf16toi16"></a>

#### BitcastF16toI16 (opcode 125)

```llvm
declare i16 @dx.op.bitcastF16toI16(
    i32 %opcode,
    half %value)
```

##### Parameters

- `value`: input value

##### Result

The 16 bits of `value` reinterpreted as `i16`.

<a id="bitcasti32tof32"></a>

#### BitcastI32toF32 (opcode 126)

```llvm
declare float @dx.op.bitcastI32toF32(
    i32 %opcode,
    i32 %value)
```

##### Parameters

- `value`: input value

##### Result

The 32 bits of `value` reinterpreted as `float`.

<a id="bitcastf32toi32"></a>

#### BitcastF32toI32 (opcode 127)

```llvm
declare i32 @dx.op.bitcastF32toI32(
    i32 %opcode,
    float %value)
```

##### Parameters

- `value`: input value

##### Result

The 32 bits of `value` reinterpreted as `i32`.

<a id="bitcasti64tof64"></a>

#### BitcastI64toF64 (opcode 128)

```llvm
declare double @dx.op.bitcastI64toF64(
    i32 %opcode,
    i64 %value)
```

##### Parameters

- `value`: input value

##### Result

The 64 bits of `value` reinterpreted as `double`.

<a id="bitcastf64toi64"></a>

#### BitcastF64toI64 (opcode 129)

```llvm
declare i64 @dx.op.bitcastF64toI64(
    i32 %opcode,
    double %value)
```

##### Parameters

- `value`: input value

##### Result

The 64 bits of `value` reinterpreted as `i64`.

<a id="legacyf32tof16"></a>

#### LegacyF32ToF16 (opcode 130)

```llvm
declare i32 @dx.op.legacyF32ToF16(
    i32 %opcode,
    float %value)
```

##### Parameters

- `value`: float value to convert

##### Result

Bits 0–15 contain the [float16 conversion](numeric-and-data-rules.md#numeric-3-2-2) of `value`. Bits 16–31 are zero.

<a id="legacyf16tof32"></a>

#### LegacyF16ToF32 (opcode 131)

```llvm
declare float @dx.op.legacyF16ToF32(
    i32 %opcode,
    i32 %value)
```

##### Parameters

- `value`: half value to convert

##### Result

The [float32 conversion](numeric-and-data-rules.md#numeric-3-2-2) of the float16 value encoded in bits 0–15 of `value`.

<a id="legacydoubletofloat"></a>

#### LegacyDoubleToFloat (opcode 132)

```llvm
declare float @dx.op.legacyDoubleToFloat(
    i32 %opcode,
    double %value)
```

##### Parameters

- `value`: double value to convert

##### Result

`value` rounded to single precision using round-to-nearest-even. A denormal result may be preserved or flushed to zero. See [`dtof`](dxbc.md#inst_DTOF).

<a id="legacydoubletosint32"></a>

#### LegacyDoubleToSInt32 (opcode 133)

```llvm
declare i32 @dx.op.legacyDoubleToSInt32(
    i32 %opcode,
    double %value)
```

##### Parameters

- `value`: double value to convert

##### Result

`value` converted to a signed 32-bit integer using the [legacy `dtoi` rules](dxbc.md#inst_DTOI). The conversion clamps out-of-range inputs and rounds toward zero. NaN produces zero.

<a id="legacydoubletouint32"></a>

#### LegacyDoubleToUInt32 (opcode 134)

```llvm
declare i32 @dx.op.legacyDoubleToUInt32(
    i32 %opcode,
    double %value)
```

##### Parameters

- `value`: double value to convert

##### Result

`value` converted to an unsigned 32-bit integer using the [legacy `dtou` rules](dxbc.md#inst_DTOU). The conversion clamps out-of-range inputs and rounds toward zero. NaN produces zero.

<a id="dot2addhalf"></a>

#### Dot2AddHalf (opcode 162)

```llvm
declare T @dx.op.dot2AddHalf.TY(
    i32 %opcode,
    T %acc,
    half %ax,
    half %ay,
    half %bx,
    half %by)
```

##### Parameters

- `acc`: input accumulator
- `ax`: the first component of the first vector
- `ay`: the second component of the first vector
- `bx`: the first component of the second vector
- `by`: the second component of the second vector

##### Result

The sum of `acc` and the dot product `ax * bx + ay * by`, accumulated in single precision.

<a id="dot4addi8packed"></a>

#### Dot4AddI8Packed (opcode 163)

```llvm
declare T @dx.op.dot4AddPacked.TY(
    i32 %opcode,
    T %acc,
    i32 %a,
    i32 %b)
```

##### Parameters

- `acc`: input accumulator
- `a`: first packed 4 x i8 for dot product
- `b`: second packed 4 x i8 for dot product

##### Result

The sum of `acc` and the dot product of the four signed 8-bit components of `a` and `b`. Each byte of `a` is multiplied by the byte at the same position in `b`.

<a id="dot4addu8packed"></a>

#### Dot4AddU8Packed (opcode 164)

```llvm
declare T @dx.op.dot4AddPacked.TY(
    i32 %opcode,
    T %acc,
    i32 %a,
    i32 %b)
```

##### Parameters

- `acc`: input accumulator
- `a`: first packed 4 x u8 for dot product
- `b`: second packed 4 x u8 for dot product

##### Result

The sum of `acc` and the dot product of the four unsigned 8-bit components of `a` and `b`. Each byte of `a` is multiplied by the byte at the same position in `b`.

<a id="unpack4x8"></a>

#### Unpack4x8 (opcode 219)

```llvm
declare %dx.types.fourTY @dx.op.unpack4x8.TY(
    i32 %opcode,
    i8 %unpackMode,
    i32 %pk)
```

##### Parameters

- `unpackMode`: signed/unsigned
- `pk`: packed 4 x i8

##### Result

The four fields contain the bytes of `pk` in order from least to most significant. [`Unsigned`](#unpackmode) zero-extends each byte to the overload width. `Signed` sign-extends it.

<a id="unpackmode"></a>

##### UnpackMode

```cpp
enum class UnpackMode : uint8_t {
  Unsigned = 0, // not sign extended
  Signed = 1,   // sign extended
};
```

<a id="pack4x8"></a>

#### Pack4x8 (opcode 220)

```llvm
declare i32 @dx.op.pack4x8.TY(
    i32 %opcode,
    i8 %packMode,
    T %x,
    T %y,
    T %z,
    T %w)
```

##### Parameters

- `packMode`: trunc/unsigned clamp/signed clamp
- `x`: the first component of the vector
- `y`: the second component of the vector
- `z`: the third component of the vector
- `w`: the fourth component of the vector

##### Result

The four bytes from least to most significant are `x`, `y`, `z` and `w`, respectively, after [truncation or clamping](#packmode).

<a id="packmode"></a>

##### PackMode

```cpp
enum class PackMode : uint8_t {
  Trunc = 0,  // Pack low bits, drop the rest
  UClamp = 1, // Unsigned clamp - [0, 255] for 8-bits
  SClamp = 2, // Signed clamp - [-128, 127] for 8-bits
};
```

<a id="dxil-vector-reductions"></a>
<a id="vectorreduceand"></a>

#### VectorReduceAnd (opcode 309)

`VectorReduceAnd` and [`VectorReduceOr`](#vectorreduceor) use the same `dx.op.vectorReduce` declaration. The opcode selects the bitwise operation.

```llvm
declare T @dx.op.vectorReduce.vNTY(i32 %opcode, <N x T> %operand)
```

##### Parameters

- `operand`: Vector of `i1`, `i8`, `i16`, `i32` or `i64` elements.

##### Result

The bitwise AND of all elements of `operand`, returned as a scalar of the vector's element type.

<a id="vectorreduceor"></a>

#### VectorReduceOr (opcode 310)

```llvm
declare T @dx.op.vectorReduce.vNTY(i32 %opcode, <N x T> %operand)
```

##### Parameters

- `operand`: Vector of `i1`, `i8`, `i16`, `i32` or `i64` elements.

##### Result

The bitwise OR of all elements of `operand`, returned as a scalar of the vector's element type.

<a id="fdot"></a>

#### FDot (opcode 311)

```llvm
declare T @dx.op.dot.vNTY(i32 %opcode, <N x T> %operand1, <N x T> %operand2)
```

##### Parameters

- `operand1`: Vector of `half` or `float` elements.
- `operand2`: Vector with the same element count and element type as `operand1`.

##### Result

The dot product is a scalar of the vector's element type: `operand1[0] * operand2[0] + operand1[1] * operand2[1] + ... + operand1[N - 1] * operand2[N - 1]`.

<a id="memory-barrier-operations"></a>

### Memory barriers

See [Memory consistency](memory-model.md#memory-consistency), [shader barriers](memory-model.md#shader-barriers) and [node barriers](work-graphs.md#barrier).

<a id="barriermode"></a>

#### BarrierMode

```cpp
enum class BarrierMode : unsigned {
  Invalid = 0,
  SyncThreadGroup = 0x00000001,
  UAVFenceGlobal = 0x00000002,
  UAVFenceThreadGroup = 0x00000004,
  TGSMFence = 0x00000008,
};
```

<a id="memorytypeflag"></a>

#### MemoryTypeFlag

```cpp
enum class MemoryTypeFlag : uint32_t {
  UavMemory = 0x00000001,         // UAV_MEMORY
  GroupSharedMemory = 0x00000002, // GROUP_SHARED_MEMORY
  NodeInputMemory = 0x00000004,   // NODE_INPUT_MEMORY
  NodeOutputMemory = 0x00000008,  // NODE_OUTPUT_MEMORY
  AllMemory = 0x0000000F,         // ALL_MEMORY
  ValidMask = 0x0000000F,
  NodeFlags = NodeInputMemory | NodeOutputMemory,
  LegacyFlags = UavMemory | GroupSharedMemory,
  GroupFlags = GroupSharedMemory,
};
```

<a id="barriersemanticflag"></a>

#### BarrierSemanticFlag

```cpp
enum class BarrierSemanticFlag : uint32_t {
  GroupSync = 0x00000001,   // GROUP_SYNC
  GroupScope = 0x00000002,  // GROUP_SCOPE
  DeviceScope = 0x00000004, // DEVICE_SCOPE
  LegacyFlags = 0x00000007,
  ReorderScope = 0x00000008, // REORDER_SCOPE
  ValidMask = 0x0000000F,
  GroupFlags = GroupSync | GroupScope,
};
```

<a id="barrier"></a>

#### Barrier (opcode 80)

```llvm
declare void @dx.op.barrier(
    i32 %opcode,
    i32 %barrierMode)
```

##### Parameters

- `barrierMode`: a mask of DXIL::BarrierMode values Constant.

<a id="barrierbymemorytype"></a>

#### BarrierByMemoryType (opcode 244)

```llvm
declare void @dx.op.barrierByMemoryType(
    i32 %opcode,
    i32 %MemoryTypeFlags,
    i32 %SemanticFlags)
```

##### Parameters

- `MemoryTypeFlags`: memory type flags Constant.
- `SemanticFlags`: semantic flags Constant.

<a id="barrierbymemoryhandle"></a>

#### BarrierByMemoryHandle (opcode 245)

```llvm
declare void @dx.op.barrierByMemoryHandle(
    i32 %opcode,
    %dx.types.Handle %object,
    i32 %SemanticFlags)
```

##### Parameters

- `object`: handle of object
- `SemanticFlags`: semantic flags Constant.

<a id="barrierbynoderecordhandle"></a>

#### BarrierByNodeRecordHandle (opcode 246)

```llvm
declare void @dx.op.barrierByNodeRecordHandle(
    i32 %opcode,
    %dx.types.NodeRecordHandle %object,
    i32 %SemanticFlags)
```

##### Parameters

- `object`: handle of object
- `SemanticFlags`: semantic flags Constant.

<a id="pixel-operations-and-derivatives"></a>

### Pixel operations and derivatives

See [Interpolation](pixel-shaders.md#interpolation), [coverage](pixel-shaders.md#input-coverage) and [helper lanes](pixel-shaders.md#helper-lanes).


The derivative descriptions below use [pixel shader quads](pixel-shaders.md#derivatives). The alignment and tiling of 2-by-2 pixel quads over a primitive are unspecified. From SM6.6, compute, amplification and mesh shaders use [thread group quad formation and control flow](compute.md#compute-quads) for explicit and implicit derivatives. Amplification and mesh shaders also require [device support](amplification-and-mesh-shaders.md#derivatives).


<a id="discard"></a>

#### Discard (opcode 82)

```llvm
declare void @dx.op.discard(
    i32 %opcode,
    i1 %condition)
```

##### Parameters

- `condition`: If `true`, discard the current pixel shader invocation. If `false`, leave its discard state unchanged.

##### Semantics


A discarded invocation continues as a [helper lane](pixel-shaders.md#helper-lanes) so that other lanes can compute derivatives. Its pixel shader outputs are discarded, including those written before `Discard`. Earlier UAV writes complete. Subsequent UAV operations do not modify memory.


<a id="derivcoarsex"></a>

#### DerivCoarseX (opcode 83)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input to rate of change

##### Result

rate of change in value with regards to RenderTarget x direction

dst = DerivCoarseX(src);

Computes the rate of change per stamp in x direction. Only a single x derivative pair is computed for each 2x2 stamp of pixels.
The data in the current Pixel Shader invocation may or may not participate in the calculation of the requested derivative, given the derivative will be calculated only once per 2x2 quad:
As an example, the x derivative could be a delta from the top row of pixels.
The exact calculation is up to the hardware vendor.

<a id="derivcoarsey"></a>

#### DerivCoarseY (opcode 84)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input to rate of change

##### Result

rate of change in value with regards to RenderTarget y direction

dst = DerivCoarseY(src);

Computes the rate of change per stamp in y direction. Only a single y derivative pair is computed for each 2x2 stamp of pixels.
The data in the current Pixel Shader invocation may or may not participate in the calculation of the requested derivative, given the derivative will be calculated only once per 2x2 quad:
As an example, the y derivative could be a delta from the left column of pixels.
The exact calculation is up to the hardware vendor.

<a id="derivfinex"></a>

#### DerivFineX (opcode 85)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input to rate of change

##### Result

rate of change in value with regards to RenderTarget x direction

dst = DerivFineX(src);

Computes the rate of change per pixel in x direction. Each pixel in the 2x2 stamp gets a unique pair of x derivative calculations
The data in the current Pixel Shader invocation always participates in the calculation of the requested derivative.

<a id="derivfiney"></a>

#### DerivFineY (opcode 86)

```llvm
declare T @dx.op.unary.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input to rate of change

##### Result

rate of change in value with regards to RenderTarget y direction

dst = DerivFineY(src);

Computes the rate of change per pixel in y direction. Each pixel in the 2x2 stamp gets a unique pair of y derivative calculations
The data in the current Pixel Shader invocation always participates in the calculation of the requested derivative.

<a id="evalsnapped"></a>

#### EvalSnapped (opcode 87)

```llvm
declare T @dx.op.evalSnapped.TY(
    i32 %opcode,
    i32 %inputSigId,
    i32 %inputRowIndex,
    i8 %inputColIndex,
    i32 %offsetX,
    i32 %offsetY)
```

##### Parameters

- `inputSigId`: input signature element ID
- `inputRowIndex`: row index of an input attribute
- `inputColIndex`: column index of an input attribute
- `offsetX`: Horizontal offset from the fine or coarse pixel center in sixteenths of a fine pixel.
- `offsetY`: Vertical offset from the fine or coarse pixel center in sixteenths of a fine pixel.

##### Result

The selected input component evaluated at (`offsetX`, `offsetY`) on a grid of 16 steps per fine pixel along each axis. The [offset range](pixel-shaders.md#pull-offsets) grows with the extent of the shaded region on that axis.

<a id="evalsampleindex"></a>

#### EvalSampleIndex (opcode 88)

```llvm
declare T @dx.op.evalSampleIndex.TY(
    i32 %opcode,
    i32 %inputSigId,
    i32 %inputRowIndex,
    i8 %inputColIndex,
    i32 %sampleIndex)
```

##### Parameters

- `inputSigId`: input signature element ID
- `inputRowIndex`: row index of an input attribute
- `inputColIndex`: column index of an input attribute
- `sampleIndex`: sample location

##### Result

The selected input component [evaluated at the sample location](pixel-shaders.md#pull-bounds) specified by `sampleIndex`.

<a id="evalcentroid"></a>

#### EvalCentroid (opcode 89)

```llvm
declare T @dx.op.evalCentroid.TY(
    i32 %opcode,
    i32 %inputSigId,
    i32 %inputRowIndex,
    i8 %inputColIndex)
```

##### Parameters

- `inputSigId`: input signature element ID
- `inputRowIndex`: row index of an input attribute
- `inputColIndex`: column index of an input attribute

##### Result

The selected input component evaluated at the [centroid location](pixel-shaders.md#centroid).

<a id="sampleindex"></a>

#### SampleIndex (opcode 90)

```llvm
declare T @dx.op.sampleIndex.TY(
    i32 %opcode)
```

##### Result

The sample index in a [sample-frequency pixel shader](pixel-shaders.md#pixel-quads).

<a id="coverage"></a>

#### Coverage (opcode 91)

```llvm
declare T @dx.op.coverage.TY(
    i32 %opcode)
```

##### Result

The [input coverage mask](pixel-shaders.md#input-coverage) (`SV_Coverage`).

<a id="innercoverage"></a>

#### InnerCoverage (opcode 92)

```llvm
declare T @dx.op.innerCoverage.TY(
    i32 %opcode)
```

##### Result

The [inner coverage mask](rasterization.md#conservative-innercoverage) (`SV_InnerCoverage`). See also [inner coverage with variable rate shading](rasterization.md#conservative-vrs).

<a id="attributeatvertex"></a>

#### AttributeAtVertex (opcode 137)

```llvm
declare T @dx.op.attributeAtVertex.TY(
    i32 %opcode,
    i32 %inputSigId,
    i32 %inputRowIndex,
    i8 %inputColIndex,
    i8 %VertexID)
```

##### Parameters

- `inputSigId`: input signature element ID
- `inputRowIndex`: row index of an input attribute
- `inputColIndex`: column index of an input attribute
- `VertexID`: Vertex Index

returns the values of the attributes at the vertex. VertexID ranges from 0 to 2.

<a id="ishelperlane"></a>

#### IsHelperLane (opcode 221)

```llvm
declare T @dx.op.isHelperLane.TY(
    i32 %opcode)
```

##### Result

True if the current lane is a [helper lane](pixel-shaders.md#helper-query).

<a id="compute-amplification-and-mesh-operations"></a>

### Compute, amplification and mesh operations

See [generated compute identifiers](compute.md#generated-identifiers), [mesh outputs](amplification-and-mesh-shaders.md#mesh-outputs) and [amplification payloads](amplification-and-mesh-shaders.md#payload-and-amplification).

<a id="threadid"></a>

#### ThreadId (opcode 93)

```llvm
declare T @dx.op.threadId.TY(
    i32 %opcode,
    i32 %component)
```

##### Parameters

- `component`: component to read (x,y,z)

##### Result

thread ID component

<a id="groupid"></a>

#### GroupId (opcode 94)

```llvm
declare T @dx.op.groupId.TY(
    i32 %opcode,
    i32 %component)
```

##### Parameters

- `component`: component to read

##### Result

group ID component

<a id="threadidingroup"></a>

#### ThreadIdInGroup (opcode 95)

```llvm
declare T @dx.op.threadIdInGroup.TY(
    i32 %opcode,
    i32 %component)
```

##### Parameters

- `component`: component to read (x,y,z)

##### Result

thread ID in group component

<a id="flattenedthreadidingroup"></a>

#### FlattenedThreadIdInGroup (opcode 96)

```llvm
declare T @dx.op.flattenedThreadIdInGroup.TY(
    i32 %opcode)
```

##### Result

The [flattened index within the thread group](compute.md#generated-identifiers) (`SV_GroupIndex`).

<a id="group-wave-queries"></a>
<a id="getgroupwaveindex"></a>

#### GetGroupWaveIndex (opcode 312)


In SM6.10 and later, compute, mesh and amplification shaders can query the number of waves in a thread group and the index of the current wave. Both queries set [shader flags](#shader-flags) 19 and 40.


```llvm
declare i32 @dx.op.getGroupWaveIndex(i32 %opcode)
```

##### Result

Returns the unsigned index of the current wave within the thread group.
The value is in `[0,N-1]`, where `N` is the result of [`GetGroupWaveCount`](#getgroupwavecount). All lanes in
a wave receive the same index. The implementation assigns wave indices
while preserving the shader's wave and quad layout requirements.

<a id="getgroupwavecount"></a>

#### GetGroupWaveCount (opcode 313)

```llvm
declare i32 @dx.op.getGroupWaveCount(i32 %opcode)
```

##### Result

Returns the unsigned number of waves executing the thread group. All
threads in the group receive the same count. The count is at least
`ceil(threadGroupSize / WaveGetLaneCount())`. An implementation may launch
additional waves, which must be included in the count.

The count remains consistent throughout the thread group's execution
and is the same for all thread groups in a dispatch.

<a id="setmeshoutputcounts"></a>

#### SetMeshOutputCounts (opcode 168)

```llvm
declare void @dx.op.setMeshOutputCounts(
    i32 %opcode,
    i32 %numVertices,
    i32 %numPrimitives)
```

##### Parameters

- `numVertices`: number of output vertices
- `numPrimitives`: number of output primitives

<a id="emitindices"></a>

#### EmitIndices (opcode 169)

```llvm
declare void @dx.op.emitIndices(
    i32 %opcode,
    i32 %PrimitiveIndex,
    i32 %VertexIndex0,
    i32 %VertexIndex1,
    i32 %VertexIndex2)
```

##### Parameters

- `PrimitiveIndex`: a primitive's index
- `VertexIndex0`: a primitive's first vertex index
- `VertexIndex1`: a primitive's second vertex index
- `VertexIndex2`: a primitive's third vertex index

<a id="getmeshpayload"></a>

#### GetMeshPayload (opcode 170)

```llvm
declare T @dx.op.getMeshPayload.TY(
    i32 %opcode)
```

##### Result

A pointer to the [payload structure supplied by the amplification shader](amplification-and-mesh-shaders.md#payload-and-amplification).

<a id="storevertexoutput"></a>

#### StoreVertexOutput (opcode 171)

```llvm
declare void @dx.op.storeVertexOutput.TY(
    i32 %opcode,
    i32 %outputSigId,
    i32 %rowIndex,
    i8 %colIndex,
    T %value,
    i32 %vertexIndex)
```

##### Parameters

- `outputSigId`: vertex output signature element ID
- `rowIndex`: row index relative to element
- `colIndex`: column index relative to element
- `value`: value to store
- `vertexIndex`: vertex index

<a id="storeprimitiveoutput"></a>

#### StorePrimitiveOutput (opcode 172)

```llvm
declare void @dx.op.storePrimitiveOutput.TY(
    i32 %opcode,
    i32 %outputSigId,
    i32 %rowIndex,
    i8 %colIndex,
    T %value,
    i32 %primitiveIndex)
```

##### Parameters

- `outputSigId`: primitive output signature element ID
- `rowIndex`: row index relative to element
- `colIndex`: column index relative to element
- `value`: value to store
- `primitiveIndex`: primitive index

<a id="dispatchmesh"></a>

#### DispatchMesh (opcode 173)

```llvm
declare void @dx.op.dispatchMesh.TY(
    i32 %opcode,
    i32 %threadGroupCountX,
    i32 %threadGroupCountY,
    i32 %threadGroupCountZ,
    T %payload)
```

##### Parameters

- `threadGroupCountX`: thread group count x
- `threadGroupCountY`: thread group count y
- `threadGroupCountZ`: thread group count z
- `payload`: [Data passed to all mesh shader groups](amplification-and-mesh-shaders.md#payload-and-amplification) launched by this call.

<a id="wave-and-quad-operations"></a>

### Wave and quad operations

See [wave queries](common-shader-internals.md#wave-query-intrinsics), [votes](common-shader-internals.md#wave-votes), [broadcasts](common-shader-internals.md#wave-broadcasts), [reductions](common-shader-internals.md#wave-reductions), [prefixes](common-shader-internals.md#wave-prefixes), [matching](common-shader-internals.md#wave-matching), [quad shuffles](common-shader-internals.md#quad-wide-shuffle-operations) and [quad votes](common-shader-internals.md#quad-votes).

<a id="intrinsic-enumerations"></a>

#### Wave and quad selectors

<a id="signedopkind"></a>

##### SignedOpKind

```cpp
enum class SignedOpKind {
  Signed = 0,
  Unsigned = 1
};
```

<a id="waveopkind"></a>

##### WaveOpKind

```cpp
enum class WaveOpKind {
  Sum = 0,
  Product = 1,
  Min = 2,
  Max = 3
};
```

<a id="wavebitopkind"></a>

##### WaveBitOpKind

```cpp
enum class WaveBitOpKind {
  And = 0,
  Or = 1,
  Xor = 2
};
```

<a id="quadopkind"></a>

##### QuadOpKind

```cpp
enum class QuadOpKind {
  ReadAcrossX = 0,
  ReadAcrossY = 1,
  ReadAcrossDiagonal = 2
};
```

<a id="wavemultiprefixopkind"></a>

##### WaveMultiPrefixOpKind

```cpp
enum class WaveMultiPrefixOpKind {
  Sum = 0,
  And = 1,
  Or = 2,
  Xor = 3,
  Product = 4
};
```

<a id="waveisfirstlane"></a>

#### WaveIsFirstLane (opcode 110)

```llvm
declare i1 @dx.op.waveIsFirstLane(
    i32 %opcode)
```

##### Result

True only for the [participating lane with the smallest index](common-shader-internals.md#wave-query-intrinsics) in the wave.

<a id="wavegetlaneindex"></a>

#### WaveGetLaneIndex (opcode 111)

```llvm
declare i32 @dx.op.waveGetLaneIndex(
    i32 %opcode)
```

##### Result

The [index of the current lane](common-shader-internals.md#wave-query-intrinsics) within the current wave.

<a id="wavegetlanecount"></a>

#### WaveGetLaneCount (opcode 112)

```llvm
declare i32 @dx.op.waveGetLaneCount(
    i32 %opcode)
```

##### Result

The [number of lanes in the wave](common-shader-internals.md#wave-query-intrinsics), including inactive and helper lanes.

<a id="waveanytrue"></a>

#### WaveAnyTrue (opcode 113)

```llvm
declare i1 @dx.op.waveAnyTrue(
    i32 %opcode,
    i1 %cond)
```

##### Parameters

- `cond`: condition to test

##### Result

True if `cond` is true in [any participating lane](common-shader-internals.md#wave-votes) in the wave.

<a id="wavealltrue"></a>

#### WaveAllTrue (opcode 114)

```llvm
declare i1 @dx.op.waveAllTrue(
    i32 %opcode,
    i1 %cond)
```

##### Parameters

- `cond`: condition to test

##### Result

True if `cond` is true in [all participating lanes](common-shader-internals.md#wave-votes) in the wave.

<a id="waveactiveallequal"></a>

#### WaveActiveAllEqual (opcode 115)

```llvm
declare B @dx.op.waveActiveAllEqual.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: value to compare

##### Result

True if `value` is [equal across all participating lanes](common-shader-internals.md#wave-reductions). For a vector, each result component compares the corresponding input component across lanes.

<a id="waveactiveballot"></a>

#### WaveActiveBallot (opcode 116)

```llvm
declare %dx.types.fouri32 @dx.op.waveActiveBallot(
    i32 %opcode,
    i1 %cond)
```

##### Parameters

- `cond`: condition to ballot on

##### Result

A [128-bit ballot mask](common-shader-internals.md#wave-votes) in four 32-bit words. Bit `i` is set if lane `i` participates and its `cond` is true. Lane 0 corresponds to the low bit of field 0.

<a id="wavereadlaneat"></a>

#### WaveReadLaneAt (opcode 117)

```llvm
declare T @dx.op.waveReadLaneAt.TY(
    i32 %opcode,
    T %value,
    i32 %lane)
```

##### Parameters

- `value`: value to read
- `lane`: lane index

##### Result

The `value` from the [lane of the current wave](common-shader-internals.md#wave-broadcasts) selected by `lane`.

<a id="wavereadlanefirst"></a>

#### WaveReadLaneFirst (opcode 118)

```llvm
declare T @dx.op.waveReadLaneFirst.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: value to read

##### Result

The `value` from the [participating lane with the smallest index](common-shader-internals.md#wave-broadcasts) in the current wave.

<a id="waveactiveop"></a>

#### WaveActiveOp (opcode 119)

```llvm
declare T @dx.op.waveActiveOp.TY(
    i32 %opcode,
    T %value,
    i8 %op,
    i8 %sop)
```

##### Parameters

- `value`: input value
- `op`: kind of operation to perform Constant. [`WaveOpKind`](#waveopkind).
- `sop`: sign of operands Constant. [`SignedOpKind`](#signedopkind).

##### Result

The [reduction](common-shader-internals.md#wave-reductions) of `value` across participating lanes of the current wave using the operation selected by `op`. All participating lanes receive the same result.

<a id="waveactivebit"></a>

#### WaveActiveBit (opcode 120)

```llvm
declare T @dx.op.waveActiveBit.TY(
    i32 %opcode,
    T %value,
    i8 %op)
```

##### Parameters

- `value`: input value
- `op`: kind of operation to perform Constant. [`WaveBitOpKind`](#wavebitopkind).

##### Result

The [bitwise reduction](common-shader-internals.md#wave-reductions) of `value` across participating lanes of the current wave using the AND, OR or XOR operation selected by `op`.

<a id="waveprefixop"></a>

#### WavePrefixOp (opcode 121)

```llvm
declare T @dx.op.wavePrefixOp.TY(
    i32 %opcode,
    T %value,
    i8 %op,
    i8 %sop)
```

##### Parameters

- `value`: input value
- `op`: Sum or product. Constant. [`WaveOpKind`](#waveopkind).
- `sop`: sign of operands Constant. [`SignedOpKind`](#signedopkind).

##### Result

The [sum or product](common-shader-internals.md#wave-prefixes) selected by `op` over `value` from participating lanes with indices less than the current lane index.

<a id="quadreadlaneat"></a>

#### QuadReadLaneAt (opcode 122)

```llvm
declare T @dx.op.quadReadLaneAt.TY(
    i32 %opcode,
    T %value,
    i32 %quadLane)
```

##### Parameters

- `value`: value to read
- `quadLane`: Lane to read from, in the inclusive range [0,3].

##### Result

The `value` from the [lane of the current quad](common-shader-internals.md#quad-wide-shuffle-operations) selected by `quadLane`.

<a id="quadop"></a>

#### QuadOp (opcode 123)

```llvm
declare T @dx.op.quadOp.TY(
    i32 %opcode,
    T %value,
    i8 %op)
```

##### Parameters

- `value`: value for operation
- `op`: operation Constant. [`QuadOpKind`](#quadopkind).

##### Result

The `value` from the [lane opposite the current lane](common-shader-internals.md#quad-wide-shuffle-operations) along X, along Y or diagonally, as selected by `op`.

<a id="waveallbitcount"></a>

#### WaveAllBitCount (opcode 135)

```llvm
declare i32 @dx.op.waveAllOp(
    i32 %opcode,
    i1 %value)
```

##### Parameters

- `value`: input value

##### Result

The [number of participating lanes](common-shader-internals.md#wave-reductions) in the wave for which `value` is true.

<a id="waveprefixbitcount"></a>

#### WavePrefixBitCount (opcode 136)

```llvm
declare i32 @dx.op.wavePrefixOp(
    i32 %opcode,
    i1 %value)
```

##### Parameters

- `value`: input value

##### Result

The [number of participating lanes](common-shader-internals.md#wave-prefixes) with a lower lane index for which `value` is true.

<a id="wavematch"></a>

#### WaveMatch (opcode 165)

```llvm
declare %dx.types.fouri32 @dx.op.waveMatch.TY(
    i32 %opcode,
    T %value)
```

##### Parameters

- `value`: input value

##### Result

A [128-bit mask](common-shader-internals.md#wave-matching) in four 32-bit words identifying the participating lanes whose `value` matches that of the current lane.

<a id="wavemultiprefixop"></a>

#### WaveMultiPrefixOp (opcode 166)

```llvm
declare T @dx.op.waveMultiPrefixOp.TY(
    i32 %opcode,
    T %value,
    i32 %mask0,
    i32 %mask1,
    i32 %mask2,
    i32 %mask3,
    i8 %op,
    i8 %sop)
```

##### Parameters

- `value`: input value
- `mask0`, `mask1`, `mask2`, `mask3`: The four words of the 128-bit [lane mask](common-shader-internals.md#wave-matching) identifying the subset for this prefix operation.
- `op`: operation Constant. [`WaveMultiPrefixOpKind`](#wavemultiprefixopkind).
- `sop`: sign of operands Constant. [`SignedOpKind`](#signedopkind).

##### Result

The [exclusive prefix](common-shader-internals.md#wave-matching) selected by `op` over `value` from participating lanes in the specified subset with indices less than the current lane index.

<a id="wavemultiprefixbitcount"></a>

#### WaveMultiPrefixBitCount (opcode 167)

```llvm
declare i32 @dx.op.waveMultiPrefixBitCount(
    i32 %opcode,
    i1 %value,
    i32 %mask0,
    i32 %mask1,
    i32 %mask2,
    i32 %mask3)
```

##### Parameters

- `value`: input value
- `mask0`, `mask1`, `mask2`, `mask3`: The four words of the 128-bit [lane mask](common-shader-internals.md#wave-matching) identifying the subset for this prefix operation.

##### Result

The [number of participating lanes in the specified subset](common-shader-internals.md#wave-matching) with a lower lane index for which `value` is true.

<a id="quad-vote"></a>
<a id="quadvote"></a>

#### QuadVote (opcode 222)

`QuadVote` implements the [common quad vote operations](common-shader-internals.md#quad-votes). Native support was introduced in Shader Model 6.7. Earlier Shader Model 6.0–6.6 profiles support [quad read lowering](common-shader-internals.md#quad-vote-lowering).

Use of `QuadVote` sets bit 19 (wave level operations) of the `i64` shader flags value carried by entry function property tag `kDxilShaderFlagsTag` (0).

```llvm
declare i1 @dx.op.quadVote.i1(i32 %opcode, i1 %cond, i8 %op)
```

##### Parameters

- `cond`: The lane's Boolean predicate.
- `op`: Constant `QuadVoteOpKind` selecting the vote operation.

| `op` | Operation |
| --- | --- |
| 0 | `Any`, corresponding to [`QuadAny`](common-shader-internals.md#quadany) |
| 1 | `All`, corresponding to [`QuadAll`](common-shader-internals.md#quadall) |

##### Result

All four lanes receive the same result. `Any` returns true if `cond` is true in at least one lane. `All` returns true if `cond` is true in all four lanes.

<a id="raytracing-operations-and-system-values"></a>

### Raytracing operations and system values

See [raytracing intrinsics](raytracing-pipelines.md#intrinsics) and [system values](raytracing-pipelines.md#system-value-intrinsics).

<a id="clustered-geometry-flags"></a>
<a id="raytracing-flag-encodings"></a>

#### Raytracing flag encodings


The meaning of a flag bit depends on which of three masks contains it:

- `RayFlag`: [Flags for an individual ray](ray-traversal.md#ray-flags). For inline traversal, [`RayQuery_TraceRayInline`](#rayquery_tracerayinline) combines `rayFlags` and the allocation's `constRayFlags` with a bitwise OR.
- `RayQueryFlag`: [Query configuration](ray-traversal.md#rayquery-flags) in the `constRayQueryFlags` operand of [`AllocateRayQuery2`](#allocaterayquery2).
- `RaytracingPipelineFlags`: [Pipeline configuration](ray-traversal.md#pipeline-flag-traversal-behavior) in the `Flags` field of the [`RaytracingPipelineConfig1`](state-objects.md#dxil-raytracing-pipeline-config1) subobject in [RDAT](#container-parts).


| Flag | `RayFlag` | `RayQueryFlag` | `RaytracingPipelineFlags` |
| --- | --- | --- | --- |
| `None` | `0x0` | `0x0` | `0x0` |
| `ForceOpaque` | `0x1` | — | — |
| `ForceNonOpaque` | `0x2` | — | — |
| `AcceptFirstHitAndEndSearch` | `0x4` | — | — |
| `SkipClosestHitShader` | `0x8` | — | — |
| `CullBackFacingTriangles` | `0x10` | — | — |
| `CullFrontFacingTriangles` | `0x20` | — | — |
| `CullOpaque` | `0x40` | — | — |
| `CullNonOpaque` | `0x80` | — | — |
| `SkipTriangles` | `0x100` | — | `0x100` |
| `SkipProceduralPrimitives` | `0x200` | — | `0x200` |
| [`ForceOMM2State`](ray-traversal.md#shader-target-metadata) | `0x400` | — | — |
| [`AllowOpacityMicromaps`](ray-traversal.md#opacity-micromaps) | — | `0x1` | `0x400` |
| `AllowClusteredGeometry` | — | `0x2` | `0x800` |


`AllowOpacityMicromaps` requires SM6.9 or later. `AllowClusteredGeometry` requires SM6.10 or later. In `RaytracingPipelineConfig1`, these requirements apply to the library target. Neither flag changes `RuntimeDataFunctionInfo::MinShaderTarget` for individual functions. In `AllocateRayQuery2`, the flags apply to the calling function. For example, setting `AllowClusteredGeometry` requires SM6.10 even if the shader never reads a cluster ID.

Traversal behavior is undefined if the pipeline or query mask omits a required flag:

- `AllowOpacityMicromaps` is required when traversal encounters a [triangle with an opacity micromap](ray-traversal.md#opacity-micromaps). For `RayQuery` objects declared in SM6.5 through SM6.8 shaders, the [pipeline creation flags](ray-traversal.md#pre-sm69-rayquery-flags) supply the equivalent opt-in.
- `AllowClusteredGeometry` is required when traversing an acceleration structure containing clusters.

A driver that supports the required shader model but not the corresponding feature must ignore that feature's flag in both masks.


<a id="triangle-position-results"></a>

#### Triangle position results


The following operations return the [object-space triangle positions](ray-traversal.md#triangle-object-space-positions) as a single `<9 x float>` vector. Each vertex occupies three consecutive elements in X, Y, Z order: 0–2 for vertex 0, 3–5 for vertex 1 and 6–8 for vertex 2.

| Hit | Operation |
| --- | --- |
| Current shader hit | [`TriangleObjectPosition`](#triangleobjectposition) |
| Ray query candidate | [`RayQuery_CandidateTriangleObjectPosition`](#rayquery_candidatetriangleobjectposition) |
| Committed ray query hit | [`RayQuery_CommittedTriangleObjectPosition`](#rayquery_committedtriangleobjectposition) |
| Hit object | [`HitObject_TriangleObjectPosition`](#hitobject_triangleobjectposition) |


<a id="instanceid"></a>

#### InstanceID (opcode 141)

```llvm
declare T @dx.op.instanceID.TY(
    i32 %opcode)
```

##### Result

The user-provided [InstanceID](raytracing-pipelines.md#instanceid) of the current instance in the top-level acceleration structure.

<a id="instanceindex"></a>

#### InstanceIndex (opcode 142)

```llvm
declare T @dx.op.instanceIndex.TY(
    i32 %opcode)
```

##### Result

The autogenerated [index of the current instance](raytracing-pipelines.md#instanceindex) in the top-level acceleration structure.

<a id="hitkind"></a>

#### HitKind (opcode 143)

```llvm
declare T @dx.op.hitKind.TY(
    i32 %opcode)
```

##### Result

The [hit kind](raytracing-pipelines.md#hitkind) supplied to `ReportHit` or the front-face or back-face hit kind for a built-in triangle intersection.

<a id="rayflags"></a>

#### RayFlags (opcode 144)

```llvm
declare T @dx.op.rayFlags.TY(
    i32 %opcode)
```

##### Result

The current [ray flags](raytracing-pipelines.md#rayflags).

<a id="dispatchraysindex"></a>

#### DispatchRaysIndex (opcode 145)

```llvm
declare T @dx.op.dispatchRaysIndex.TY(
    i32 %opcode,
    i8 %col)
```

##### Parameters

- `col`: column, relative to the element

##### Result

Component `col` of the [current dispatch coordinates](raytracing-pipelines.md#dispatchraysindex). Columns 0, 1 and 2 select x, y and z, respectively.

<a id="dispatchraysdimensions"></a>

#### DispatchRaysDimensions (opcode 146)

```llvm
declare T @dx.op.dispatchRaysDimensions.TY(
    i32 %opcode,
    i8 %col)
```

##### Parameters

- `col`: column, relative to the element

##### Result

Component `col` of the [dispatch dimensions](raytracing-pipelines.md#dispatchraysdimensions). Columns 0, 1 and 2 select width, height and depth, respectively.

<a id="worldrayorigin"></a>

#### WorldRayOrigin (opcode 147)

```llvm
declare T @dx.op.worldRayOrigin.TY(
    i32 %opcode,
    i8 %col)
```

##### Parameters

- `col`: column, relative to the element

##### Result

Component `col` of the [world-space ray origin](raytracing-pipelines.md#worldrayorigin). Columns 0, 1 and 2 select x, y and z, respectively.

<a id="worldraydirection"></a>

#### WorldRayDirection (opcode 148)

```llvm
declare T @dx.op.worldRayDirection.TY(
    i32 %opcode,
    i8 %col)
```

##### Parameters

- `col`: column, relative to the element

##### Result

Component `col` of the [world-space ray direction](raytracing-pipelines.md#worldraydirection). Columns 0, 1 and 2 select x, y and z, respectively.

<a id="objectrayorigin"></a>

#### ObjectRayOrigin (opcode 149)

```llvm
declare T @dx.op.objectRayOrigin.TY(
    i32 %opcode,
    i8 %col)
```

##### Parameters

- `col`: column, relative to the element

##### Result

Component `col` of the [object-space ray origin](raytracing-pipelines.md#objectrayorigin). Columns 0, 1 and 2 select x, y and z, respectively.

<a id="objectraydirection"></a>

#### ObjectRayDirection (opcode 150)

```llvm
declare T @dx.op.objectRayDirection.TY(
    i32 %opcode,
    i8 %col)
```

##### Parameters

- `col`: column, relative to the element

##### Result

Component `col` of the [object-space ray direction](raytracing-pipelines.md#objectraydirection). Columns 0, 1 and 2 select x, y and z, respectively.

<a id="objecttoworld"></a>

#### ObjectToWorld (opcode 151)

```llvm
declare T @dx.op.objectToWorld.TY(
    i32 %opcode,
    i32 %row,
    i8 %col)
```

##### Parameters

- `row`: row, relative to the element
- `col`: column, relative to the element

##### Result

The element at row `row` and column `col` of the 3-by-4 [object-to-world](raytracing-pipelines.md#objecttoworld3x4) transformation matrix.

<a id="worldtoobject"></a>

#### WorldToObject (opcode 152)

```llvm
declare T @dx.op.worldToObject.TY(
    i32 %opcode,
    i32 %row,
    i8 %col)
```

##### Parameters

- `row`: row, relative to the element
- `col`: column, relative to the element

##### Result

The element at row `row` and column `col` of the 3-by-4 [world-to-object](raytracing-pipelines.md#worldtoobject3x4) transformation matrix.

<a id="raytmin"></a>

#### RayTMin (opcode 153)

```llvm
declare T @dx.op.rayTMin.TY(
    i32 %opcode)
```

##### Result

The [parametric starting point](raytracing-pipelines.md#raytmin) of the ray.

<a id="raytcurrent"></a>

#### RayTCurrent (opcode 154)

```llvm
declare T @dx.op.rayTCurrent.TY(
    i32 %opcode)
```

##### Result

The [current parametric endpoint](raytracing-pipelines.md#raytcurrent) of the ray.

<a id="ignorehit"></a>

#### IgnoreHit (opcode 155)

```llvm
declare void @dx.op.ignoreHit(
    i32 %opcode)
```

<a id="accepthitandendsearch"></a>

#### AcceptHitAndEndSearch (opcode 156)

```llvm
declare void @dx.op.acceptHitAndEndSearch(
    i32 %opcode)
```

<a id="traceray"></a>

#### TraceRay (opcode 157)

```llvm
declare void @dx.op.traceRay.TY(
    i32 %opcode,
    %dx.types.Handle %AccelerationStructure,
    i32 %RayFlags,
    i32 %InstanceInclusionMask,
    i32 %RayContributionToHitGroupIndex,
    i32 %MultiplierForGeometryContributionToShaderIndex,
    i32 %MissShaderIndex,
    float %Origin_X,
    float %Origin_Y,
    float %Origin_Z,
    float %TMin,
    float %Direction_X,
    float %Direction_Y,
    float %Direction_Z,
    float %TMax,
    U* %payload)
```

##### Parameters

- `AccelerationStructure`: Top-level acceleration structure to use
- `RayFlags`: Combination of [`RayFlag`](#raytracing-flag-encodings) values.
- `InstanceInclusionMask`: Bottom 8 bits of InstanceInclusionMask are used to include/reject geometry instances based on the InstanceMask in each instance: if(!((InstanceInclusionMask & InstanceMask) & 0xff)) { ignore intersection }
- `RayContributionToHitGroupIndex`: Offset to add into Addressing calculations within shader tables for hit group indexing.  Only the bottom 4 bits of this value are used
- `MultiplierForGeometryContributionToShaderIndex`: Stride to multiply by per-geometry GeometryContributionToHitGroupIndex in Addressing calculations within shader tables for hit group indexing.  Only the bottom 4 bits of this value are used
- `MissShaderIndex`: Miss shader index in Addressing calculations within shader tables.  Only the bottom 16 bits of this value are used
- `Origin_X`: Origin x of the ray
- `Origin_Y`: Origin y of the ray
- `Origin_Z`: Origin z of the ray
- `TMin`: Tmin of the ray
- `Direction_X`: Direction x of the ray
- `Direction_Y`: Direction y of the ray
- `Direction_Z`: Direction z of the ray
- `TMax`: Tmax of the ray
- `payload`: User-defined ray payload structure.

<a id="reporthit"></a>

#### ReportHit (opcode 158)

```llvm
declare i1 @dx.op.reportHit.TY(
    i32 %opcode,
    float %THit,
    i32 %HitKind,
    U* %Attributes)
```

##### Parameters

- `THit`: parametric distance of the intersection
- `HitKind`: User-specified value in range of 0-127 to identify the type of hit. Read by any hit or closest hit shaders with HitKind()
- `Attributes`: User-defined intersection attribute structure

##### Result

True if the reported hit was [accepted](raytracing-pipelines.md#reporthit).

<a id="callshader"></a>

#### CallShader (opcode 159)

```llvm
declare void @dx.op.callShader.TY(
    i32 %opcode,
    i32 %ShaderIndex,
    U* %Parameter)
```

##### Parameters

- `ShaderIndex`: Provides index into the callable shader table supplied through the DispatchRays() API
- `Parameter`: User-defined parameters to pass to the callable shader. This parameter structure must match the parameter structure used in the callable shader pointed to in the shader table

<a id="primitiveindex"></a>

#### PrimitiveIndex (opcode 161)

```llvm
declare T @dx.op.primitiveIndex.TY(
    i32 %opcode)
```

##### Result

The autogenerated [index of the primitive](raytracing-pipelines.md#primitiveindex) within the current geometry.

<a id="geometryindex"></a>

#### GeometryIndex (opcode 213)

```llvm
declare T @dx.op.geometryIndex.TY(
    i32 %opcode)
```

##### Result

The autogenerated [index of the current geometry](raytracing-pipelines.md#geometryindex) in the bottom-level acceleration structure.

<a id="clusterid"></a>

#### ClusterID (opcode 314)

```llvm
declare i32 @dx.op.clusterID(i32 %opcode)
```

Returns the user-defined ID of the intersected cluster. If the hit is in
a non-clustered BLAS, the result is `CLUSTER_ID_INVALID` (`0xffffffff`).
The ID is the value assigned at construction, not an index into the BLAS's
clusters.

The operation requires SM6.10 or later and is available in any hit and
closest hit shaders.

<a id="triangleobjectposition"></a>

#### TriangleObjectPosition (opcode 318)

```llvm
declare <9 x float> @dx.op.triangleObjectPosition.f32(i32 %opcode)
```

Returns the [object-space triangle positions](#triangle-position-results)
for the current hit. The hit kind must be
`HIT_KIND_TRIANGLE_FRONT_FACE` (254) or `HIT_KIND_TRIANGLE_BACK_FACE` (255).
Results are undefined for other hit kinds.

The operation requires SM6.10 or later and is available in any hit and
closest hit shaders.

<a id="inline-ray-query"></a>

### Inline ray query

See [RayQuery operations](ray-traversal.md#rayquery-operations).

<a id="allocaterayquery"></a>

#### AllocateRayQuery (opcode 178)

```llvm
declare i32 @dx.op.allocateRayQuery(
    i32 %opcode,
    i32 %constRayFlags)
```

See [ray query flags and target metadata](ray-traversal.md#shader-target-metadata).

##### Parameters

- `constRayFlags`: Constant combination of [`RayFlag`](#raytracing-flag-encodings) values.

##### Result

handle to RayQuery state

<a id="allocaterayquery2"></a>

#### AllocateRayQuery2 (opcode 258)

```llvm
declare i32 @dx.op.allocateRayQuery2(
    i32 %opcode,
    i32 %constRayFlags,
    i32 %constRayQueryFlags)
```

See [ray query flags and target metadata](ray-traversal.md#shader-target-metadata).

##### Parameters

- `constRayFlags`: Constant combination of [`RayFlag`](#raytracing-flag-encodings) values.
- `constRayQueryFlags`: Constant combination of [`RayQueryFlag`](#raytracing-flag-encodings) values. These bits are separate from `constRayFlags`.

##### Result

handle to RayQuery state

<a id="rayquery_tracerayinline"></a>

#### RayQuery_TraceRayInline (opcode 179)

```llvm
declare void @dx.op.rayQuery_TraceRayInline(
    i32 %opcode,
    i32 %rayQueryHandle,
    %dx.types.Handle %accelerationStructure,
    i32 %rayFlags,
    i32 %instanceInclusionMask,
    float %origin_X,
    float %origin_Y,
    float %origin_Z,
    float %tMin,
    float %direction_X,
    float %direction_Y,
    float %direction_Z,
    float %tMax)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-tracerayinline).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `accelerationStructure`: Top-level acceleration structure to use
- `rayFlags`: Dynamic [`RayFlag`](#raytracing-flag-encodings) values OR'd with `constRayFlags` from [`AllocateRayQuery`](#allocaterayquery) or [`AllocateRayQuery2`](#allocaterayquery2).
- `instanceInclusionMask`: Bottom 8 bits of InstanceInclusionMask are used to include/reject geometry instances based on the InstanceMask in each instance: if(!((InstanceInclusionMask & InstanceMask) & 0xff)) { ignore intersection }
- `origin_X`: Origin x of the ray
- `origin_Y`: Origin y of the ray
- `origin_Z`: Origin z of the ray
- `tMin`: Tmin of the ray
- `direction_X`: Direction x of the ray
- `direction_Y`: Direction y of the ray
- `direction_Z`: Direction z of the ray
- `tMax`: Tmax of the ray

<a id="rayquery_proceed"></a>

#### RayQuery_Proceed (opcode 180)

```llvm
declare T @dx.op.rayQuery_Proceed.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-proceed).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_abort"></a>

#### RayQuery_Abort (opcode 181)

```llvm
declare void @dx.op.rayQuery_Abort(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-abort).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_commitnonopaquetrianglehit"></a>

#### RayQuery_CommitNonOpaqueTriangleHit (opcode 182)

```llvm
declare void @dx.op.rayQuery_CommitNonOpaqueTriangleHit(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-commitnonopaquetrianglehit).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_commitproceduralprimitivehit"></a>

#### RayQuery_CommitProceduralPrimitiveHit (opcode 183)

```llvm
declare void @dx.op.rayQuery_CommitProceduralPrimitiveHit(
    i32 %opcode,
    i32 %rayQueryHandle,
    float %t)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-commitproceduralprimitivehit).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `t`: Procedural primitive hit distance (t) to commit.

<a id="rayquery_committedstatus"></a>

#### RayQuery_CommittedStatus (opcode 184)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedstatus).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidatetype"></a>

#### RayQuery_CandidateType (opcode 185)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidatetype).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidateobjecttoworld3x4"></a>

#### RayQuery_CandidateObjectToWorld3x4 (opcode 186)

```llvm
declare T @dx.op.rayQuery_StateMatrix.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i32 %row,
    i8 %col)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidateobjecttoworld3x4).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `row`: row [0..2], relative to the element
- `col`: column [0..3], relative to the element

<a id="rayquery_candidateworldtoobject3x4"></a>

#### RayQuery_CandidateWorldToObject3x4 (opcode 187)

```llvm
declare T @dx.op.rayQuery_StateMatrix.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i32 %row,
    i8 %col)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidateworldtoobject3x4).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `row`: row [0..2], relative to the element
- `col`: column [0..3], relative to the element

<a id="rayquery_committedobjecttoworld3x4"></a>

#### RayQuery_CommittedObjectToWorld3x4 (opcode 188)

```llvm
declare T @dx.op.rayQuery_StateMatrix.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i32 %row,
    i8 %col)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedobjecttoworld3x4).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `row`: row [0..2], relative to the element
- `col`: column [0..3], relative to the element

<a id="rayquery_committedworldtoobject3x4"></a>

#### RayQuery_CommittedWorldToObject3x4 (opcode 189)

```llvm
declare T @dx.op.rayQuery_StateMatrix.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i32 %row,
    i8 %col)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedworldtoobject3x4).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `row`: row [0..2], relative to the element
- `col`: column [0..3], relative to the element

<a id="rayquery_candidateproceduralprimitivenonopaque"></a>

#### RayQuery_CandidateProceduralPrimitiveNonOpaque (opcode 190)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidateproceduralprimitivenonopaque).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidatetrianglefrontface"></a>

#### RayQuery_CandidateTriangleFrontFace (opcode 191)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidatetrianglefrontface).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_committedtrianglefrontface"></a>

#### RayQuery_CommittedTriangleFrontFace (opcode 192)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedtrianglefrontface).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidatetrianglebarycentrics"></a>

#### RayQuery_CandidateTriangleBarycentrics (opcode 193)

```llvm
declare T @dx.op.rayQuery_StateVector.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i8 %component)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidatetrianglebarycentrics).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `component`: Barycentric component, 0 or 1. Constant.

<a id="rayquery_committedtrianglebarycentrics"></a>

#### RayQuery_CommittedTriangleBarycentrics (opcode 194)

```llvm
declare T @dx.op.rayQuery_StateVector.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i8 %component)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedtrianglebarycentrics).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `component`: Barycentric component, 0 or 1. Constant.

<a id="rayquery_rayflags"></a>

#### RayQuery_RayFlags (opcode 195)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-rayflags).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_worldrayorigin"></a>

#### RayQuery_WorldRayOrigin (opcode 196)

```llvm
declare T @dx.op.rayQuery_StateVector.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i8 %component)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-worldrayorigin).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `component`: component [0..2] Constant.

<a id="rayquery_worldraydirection"></a>

#### RayQuery_WorldRayDirection (opcode 197)

```llvm
declare T @dx.op.rayQuery_StateVector.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i8 %component)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-worldraydirection).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `component`: component [0..2] Constant.

<a id="rayquery_raytmin"></a>

#### RayQuery_RayTMin (opcode 198)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-raytmin).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidatetrianglerayt"></a>

#### RayQuery_CandidateTriangleRayT (opcode 199)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidatetrianglerayt).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_committedrayt"></a>

#### RayQuery_CommittedRayT (opcode 200)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedrayt).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidateinstanceindex"></a>

#### RayQuery_CandidateInstanceIndex (opcode 201)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidateinstanceindex).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidateinstanceid"></a>

#### RayQuery_CandidateInstanceID (opcode 202)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidateinstanceid).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidategeometryindex"></a>

#### RayQuery_CandidateGeometryIndex (opcode 203)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidategeometryindex).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidateprimitiveindex"></a>

#### RayQuery_CandidatePrimitiveIndex (opcode 204)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidateprimitiveindex).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidateobjectrayorigin"></a>

#### RayQuery_CandidateObjectRayOrigin (opcode 205)

```llvm
declare T @dx.op.rayQuery_StateVector.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i8 %component)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidateobjectrayorigin).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `component`: component [0..2] Constant.

<a id="rayquery_candidateobjectraydirection"></a>

#### RayQuery_CandidateObjectRayDirection (opcode 206)

```llvm
declare T @dx.op.rayQuery_StateVector.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i8 %component)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidateobjectraydirection).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `component`: component [0..2] Constant.

<a id="rayquery_committedinstanceindex"></a>

#### RayQuery_CommittedInstanceIndex (opcode 207)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedinstanceindex).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_committedinstanceid"></a>

#### RayQuery_CommittedInstanceID (opcode 208)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedinstanceid).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_committedgeometryindex"></a>

#### RayQuery_CommittedGeometryIndex (opcode 209)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedgeometryindex).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_committedprimitiveindex"></a>

#### RayQuery_CommittedPrimitiveIndex (opcode 210)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedprimitiveindex).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_committedobjectrayorigin"></a>

#### RayQuery_CommittedObjectRayOrigin (opcode 211)

```llvm
declare T @dx.op.rayQuery_StateVector.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i8 %component)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedobjectrayorigin).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `component`: component [0..2] Constant.

<a id="rayquery_committedobjectraydirection"></a>

#### RayQuery_CommittedObjectRayDirection (opcode 212)

```llvm
declare T @dx.op.rayQuery_StateVector.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i8 %component)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedobjectraydirection).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `component`: component [0..2] Constant.

<a id="rayquery_candidateinstancecontributiontohitgroupindex"></a>

#### RayQuery_CandidateInstanceContributionToHitGroupIndex (opcode 214)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-candidateinstancecontributiontohitgroupindex).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_committedinstancecontributiontohitgroupindex"></a>

#### RayQuery_CommittedInstanceContributionToHitGroupIndex (opcode 215)

```llvm
declare T @dx.op.rayQuery_StateScalar.TY(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`RayQuery` behavior](ray-traversal.md#rayquery-committedinstancecontributiontohitgroupindex).

##### Parameters

- `rayQueryHandle`: RayQuery handle

<a id="rayquery_candidateclusterid"></a>

#### RayQuery_CandidateClusterID (opcode 315)

The operation requires SM6.10 or later.

```llvm
declare i32 @dx.op.rayQuery_StateScalar.i32(
    i32 %opcode,
    i32 %rayQueryHandle)
```

##### Parameters

- `rayQueryHandle`: Handle of a ray query suspended after `Proceed` returned true with a non-opaque triangle candidate.

##### Result

Returns the user-defined cluster ID of the current hit candidate, or
`CLUSTER_ID_INVALID` (`0xffffffff`) for a non-clustered BLAS.

<a id="rayquery_committedclusterid"></a>

#### RayQuery_CommittedClusterID (opcode 316)

The operation requires SM6.10 or later.

```llvm
declare i32 @dx.op.rayQuery_StateScalar.i32(
    i32 %opcode,
    i32 %rayQueryHandle)
```

##### Parameters

- `rayQueryHandle`: Handle of a ray query with committed status `COMMITTED_TRIANGLE_HIT`. This applies whether `Proceed` returned true or false.

##### Result

Returns the user-defined cluster ID of the closest hit committed so far,
or `CLUSTER_ID_INVALID` (`0xffffffff`) for a non-clustered BLAS.

<a id="rayquery_candidatetriangleobjectposition"></a>

#### RayQuery_CandidateTriangleObjectPosition (opcode 319)

The operation requires SM6.10 or later.

```llvm
declare <9 x float> @dx.op.rayQuery_CandidateTriangleObjectPosition.f32(
    i32 %opcode,
    i32 %rayQueryHandle)
```

##### Parameters

- `rayQueryHandle`: Handle of a ray query suspended after `Proceed` returned true with a non-opaque triangle candidate.

##### Result

Returns the [object-space triangle positions](#triangle-position-results)
for the current hit candidate of `rayQueryHandle`.
Results are undefined in other query states.

<a id="rayquery_committedtriangleobjectposition"></a>

#### RayQuery_CommittedTriangleObjectPosition (opcode 320)

The operation requires SM6.10 or later.

```llvm
declare <9 x float> @dx.op.rayQuery_CommittedTriangleObjectPosition.f32(
    i32 %opcode,
    i32 %rayQueryHandle)
```

##### Parameters

- `rayQueryHandle`: Handle of a ray query with committed status `COMMITTED_TRIANGLE_HIT`.

##### Result

Returns the [object-space triangle positions](#triangle-position-results)
for the committed hit of `rayQueryHandle`.
Results are undefined in other query states.

<a id="node-records-and-output-allocation"></a>

### Node records and output allocation

See [record access](work-graphs.md#record-access), [record lifetime](work-graphs.md#input-lifetime), [record operations](work-graphs.md#record-operations) and [compiler handle constraints](work-graphs.md#node-and-record-object-semantics-in-dxil).

<a id="allocatenodeoutputrecords"></a>

#### AllocateNodeOutputRecords (opcode 238)

```llvm
declare %dx.types.NodeRecordHandle @dx.op.allocateNodeOutputRecords(
    i32 %opcode,
    %dx.types.NodeHandle %output,
    i32 %numRecords,
    i1 %perThread)
```

##### Parameters

- `output`: handle of node output
- `numRecords`: number of records
- `perThread`: perThread flag Constant.

##### Result

handle of output record

<a id="getnoderecordptr"></a>

#### GetNodeRecordPtr (opcode 239)

```llvm
declare P @dx.op.getNodeRecordPtr.TY(
    i32 %opcode,
    %dx.types.NodeRecordHandle %recordhandle,
    i32 %arrayIndex)
```

##### Parameters

- `recordhandle`: handle of record
- `arrayIndex`: array index

##### Result

The return type is a pointer to the record's user-defined type in address space 6. Its validity follows the [record lifetime](work-graphs.md#input-lifetime).

<a id="incrementoutputcount"></a>

#### IncrementOutputCount (opcode 240)

```llvm
declare void @dx.op.incrementOutputCount(
    i32 %opcode,
    %dx.types.NodeHandle %output,
    i32 %count,
    i1 %perThread)
```

##### Parameters

- `output`: handle of node output
- `count`: value by which to increment the count
- `perThread`: perThread flag Constant.

<a id="outputcomplete"></a>

#### OutputComplete (opcode 241)

```llvm
declare void @dx.op.outputComplete(
    i32 %opcode,
    %dx.types.NodeRecordHandle %output)
```

##### Parameters

- `output`: handle of record

<a id="getinputrecordcount"></a>

#### GetInputRecordCount (opcode 242)

```llvm
declare i32 @dx.op.getInputRecordCount(
    i32 %opcode,
    %dx.types.NodeRecordHandle %input)
```

##### Parameters

- `input`: handle of input record

##### Result

number of records

<a id="finishedcrossgroupsharing"></a>

#### FinishedCrossGroupSharing (opcode 243)

```llvm
declare i1 @dx.op.finishedCrossGroupSharing(
    i32 %opcode,
    %dx.types.NodeRecordHandle %input)
```

##### Parameters

- `input`: handle of input record

##### Result

true if current thread group is last to access the input

<a id="createnodeoutputhandle"></a>

#### CreateNodeOutputHandle (opcode 247)

```llvm
declare %dx.types.NodeHandle @dx.op.createNodeOutputHandle(
    i32 %opcode,
    i32 %MetadataIdx)
```

##### Parameters

- `MetadataIdx`: Constant index into the entry point's [`kDxilNodeOutputsTag`](#node-metadata) list.

##### Result

handle of object

<a id="indexnodehandle"></a>

#### IndexNodeHandle (opcode 248)

```llvm
declare %dx.types.NodeHandle @dx.op.indexNodeHandle(
    i32 %opcode,
    %dx.types.NodeHandle %NodeOutputHandle,
    i32 %ArrayIndex)
```

##### Parameters

- `NodeOutputHandle`: Handle from CreateNodeOutputHandle
- `ArrayIndex`: array index

##### Result

handle of index

<a id="annotatenodehandle"></a>

#### AnnotateNodeHandle (opcode 249)

```llvm
declare %dx.types.NodeHandle @dx.op.annotateNodeHandle(
    i32 %opcode,
    %dx.types.NodeHandle %node,
    %dx.types.NodeInfo %props)
```

##### Parameters

- `node`: input node handle
- `props`: Constant [node properties](#node-metadata), including `NodeIOFlags` and record size.

##### Result

annotated node handle

<a id="createnodeinputrecordhandle"></a>

#### CreateNodeInputRecordHandle (opcode 250)

```llvm
declare %dx.types.NodeRecordHandle @dx.op.createNodeInputRecordHandle(
    i32 %opcode,
    i32 %MetadataIdx)
```

##### Parameters

- `MetadataIdx`: Constant index into the entry point's [`kDxilNodeInputsTag`](#node-metadata) list.

##### Result

Input record handle.

<a id="annotatenoderecordhandle"></a>

#### AnnotateNodeRecordHandle (opcode 251)

```llvm
declare %dx.types.NodeRecordHandle @dx.op.annotateNodeRecordHandle(
    i32 %opcode,
    %dx.types.NodeRecordHandle %noderecord,
    %dx.types.NodeRecordInfo %props)
```

##### Parameters

- `noderecord`: input node record handle
- `props`: Constant [node record properties](#node-metadata), including `NodeIOFlags` and `MaxArraySize`.

##### Result

annotated node record handle

<a id="nodeoutputisvalid"></a>

#### NodeOutputIsValid (opcode 252)

```llvm
declare i1 @dx.op.nodeOutputIsValid(
    i32 %opcode,
    %dx.types.NodeHandle %output)
```

##### Parameters

- `output`: handle of output node

##### Result

true if output node present

<a id="getremainingrecursionlevels"></a>

#### GetRemainingRecursionLevels (opcode 253)

```llvm
declare i32 @dx.op.getRemainingRecursionLevels(
    i32 %opcode)
```

##### Result

number of levels of recursion remaining

<a id="shader-execution-reordering"></a>

### Shader execution reordering

See [HitObject operations](raytracing-pipelines.md#hitobject) and [reorder points](raytracing-pipelines.md#reorder-points).

<a id="hitobject_traceray"></a>

#### HitObject_TraceRay (opcode 262)

```llvm
declare %dx.types.HitObject @dx.op.hitObject_TraceRay.TY(
    i32 %opcode,
    %dx.types.Handle %accelerationStructure,
    i32 %rayFlags,
    i32 %instanceInclusionMask,
    i32 %rayContributionToHitGroupIndex,
    i32 %multiplierForGeometryContributionToHitGroupIndex,
    i32 %missShaderIndex,
    float %Origin_X,
    float %Origin_Y,
    float %Origin_Z,
    float %TMin,
    float %Direction_X,
    float %Direction_Y,
    float %Direction_Z,
    float %TMax,
    U* %payload)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-traceray).

##### Parameters

- `accelerationStructure`: Top-level acceleration structure to use
- `rayFlags`: Combination of [`RayFlag`](#raytracing-flag-encodings) values.
- `instanceInclusionMask`: Bottom 8 bits of InstanceInclusionMask are used to include/reject geometry instances based on the InstanceMask in each instance: if(!((InstanceInclusionMask & InstanceMask) & 0xff)) { ignore intersection }
- `rayContributionToHitGroupIndex`: Offset to add into Addressing calculations within shader tables for hit group indexing.  Only the bottom 4 bits of this value are used
- `multiplierForGeometryContributionToHitGroupIndex`: Stride to multiply by per-geometry GeometryContributionToHitGroupIndex in Addressing calculations within shader tables for hit group indexing.  Only the bottom 4 bits of this value are used
- `missShaderIndex`: Miss shader index in Addressing calculations within shader tables.  Only the bottom 16 bits of this value are used
- `Origin_X`: Origin x of the ray
- `Origin_Y`: Origin y of the ray
- `Origin_Z`: Origin z of the ray
- `TMin`: Tmin of the ray
- `Direction_X`: Direction x of the ray
- `Direction_Y`: Direction y of the ray
- `Direction_Z`: Direction z of the ray
- `TMax`: Tmax of the ray
- `payload`: User-defined payload structure

##### Result

Resulting HitObject

<a id="hitobject_fromrayquery"></a>

#### HitObject_FromRayQuery (opcode 263)

```llvm
declare %dx.types.HitObject @dx.op.hitObject_FromRayQuery(
    i32 %opcode,
    i32 %rayQueryHandle)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-fromrayquery).

##### Parameters

- `rayQueryHandle`: RayQuery handle

##### Result

HitObject created from RayQuery object

<a id="hitobject_fromrayquerywithattrs"></a>

#### HitObject_FromRayQueryWithAttrs (opcode 264)

```llvm
declare %dx.types.HitObject @dx.op.hitObject_FromRayQueryWithAttrs.TY(
    i32 %opcode,
    i32 %rayQueryHandle,
    i32 %HitKind,
    U* %CommittedAttribs)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-fromrayquery).

##### Parameters

- `rayQueryHandle`: RayQuery handle
- `HitKind`: User-specified value in range of 0-127 to identify the type of hit
- `CommittedAttribs`: Committed attributes

##### Result

HitObject created from RayQuery object

<a id="hitobject_makemiss"></a>

#### HitObject_MakeMiss (opcode 265)

```llvm
declare %dx.types.HitObject @dx.op.hitObject_MakeMiss(
    i32 %opcode,
    i32 %RayFlags,
    i32 %MissShaderIndex,
    float %Origin_X,
    float %Origin_Y,
    float %Origin_Z,
    float %TMin,
    float %Direction_X,
    float %Direction_Y,
    float %Direction_Z,
    float %TMax)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-makemiss).

##### Parameters

- `RayFlags`: ray flags
- `MissShaderIndex`: Miss shader index
- `Origin_X`: Origin x of the ray
- `Origin_Y`: Origin y of the ray
- `Origin_Z`: Origin z of the ray
- `TMin`: Tmin of the ray
- `Direction_X`: Direction x of the ray
- `Direction_Y`: Direction y of the ray
- `Direction_Z`: Direction z of the ray
- `TMax`: Tmax of the ray

##### Result

HitObject with a committed miss

<a id="hitobject_makenop"></a>

#### HitObject_MakeNop (opcode 266)

```llvm
declare %dx.types.HitObject @dx.op.hitObject_MakeNop(
    i32 %opcode)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-makenop).

##### Result

Empty nop HitObject

<a id="hitobject_invoke"></a>

#### HitObject_Invoke (opcode 267)

```llvm
declare void @dx.op.hitObject_Invoke.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    U* %payload)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-invoke).

##### Parameters

- `hitObject`: hit
- `payload`: User-defined payload structure

<a id="maybereorderthread"></a>

#### MaybeReorderThread (opcode 268)

See [thread reordering and coherence hints](raytracing-pipelines.md#maybereorderthread).

```llvm
declare void @dx.op.maybeReorderThread(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    i32 %coherenceHint,
    i32 %numCoherenceHintBitsFromLSB)
```

##### Parameters

- `hitObject`: hit
- `coherenceHint`: Coherence hint
- `numCoherenceHintBitsFromLSB`: Num coherence hint bits from LSB

<a id="hitobject_ismiss"></a>

#### HitObject_IsMiss (opcode 269)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-ismiss).

##### Parameters

- `hitObject`: hit

<a id="hitobject_ishit"></a>

#### HitObject_IsHit (opcode 270)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-ishit).

##### Parameters

- `hitObject`: hit

<a id="hitobject_isnop"></a>

#### HitObject_IsNop (opcode 271)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-isnop).

##### Parameters

- `hitObject`: hit

<a id="hitobject_rayflags"></a>

#### HitObject_RayFlags (opcode 272)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getrayflags).

##### Parameters

- `hitObject`: hit

<a id="hitobject_raytmin"></a>

#### HitObject_RayTMin (opcode 273)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getraytmin).

##### Parameters

- `hitObject`: hit

<a id="hitobject_raytcurrent"></a>

#### HitObject_RayTCurrent (opcode 274)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getraytcurrent).

##### Parameters

- `hitObject`: hit

<a id="hitobject_worldrayorigin"></a>

#### HitObject_WorldRayOrigin (opcode 275)

```llvm
declare T @dx.op.hitObject_StateVector.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    i32 %component)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getworldrayorigin).

##### Parameters

- `hitObject`: hit
- `component`: component [0..2] Constant.

<a id="hitobject_worldraydirection"></a>

#### HitObject_WorldRayDirection (opcode 276)

```llvm
declare T @dx.op.hitObject_StateVector.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    i32 %component)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getworldraydirection).

##### Parameters

- `hitObject`: hit
- `component`: component [0..2] Constant.

<a id="hitobject_objectrayorigin"></a>

#### HitObject_ObjectRayOrigin (opcode 277)

```llvm
declare T @dx.op.hitObject_StateVector.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    i32 %component)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getobjectrayorigin).

##### Parameters

- `hitObject`: hit
- `component`: component [0..2] Constant.

<a id="hitobject_objectraydirection"></a>

#### HitObject_ObjectRayDirection (opcode 278)

```llvm
declare T @dx.op.hitObject_StateVector.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    i32 %component)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getobjectraydirection).

##### Parameters

- `hitObject`: hit
- `component`: component [0..2] Constant.

<a id="hitobject_objecttoworld3x4"></a>

#### HitObject_ObjectToWorld3x4 (opcode 279)

```llvm
declare T @dx.op.hitObject_StateMatrix.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    i32 %row,
    i32 %col)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getobjecttoworld3x4).

##### Parameters

- `hitObject`: hit
- `row`: row [0..2], relative to the element Constant.
- `col`: column [0..3], relative to the element Constant.

<a id="hitobject_worldtoobject3x4"></a>

#### HitObject_WorldToObject3x4 (opcode 280)

```llvm
declare T @dx.op.hitObject_StateMatrix.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    i32 %row,
    i32 %col)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getworldtoobject3x4).

##### Parameters

- `hitObject`: hit
- `row`: row [0..2], relative to the element Constant.
- `col`: column [0..3], relative to the element Constant.

<a id="hitobject_geometryindex"></a>

#### HitObject_GeometryIndex (opcode 281)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getgeometryindex).

##### Parameters

- `hitObject`: hit

<a id="hitobject_instanceindex"></a>

#### HitObject_InstanceIndex (opcode 282)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getinstanceindex).

##### Parameters

- `hitObject`: hit

<a id="hitobject_instanceid"></a>

#### HitObject_InstanceID (opcode 283)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getinstanceid).

##### Parameters

- `hitObject`: hit

<a id="hitobject_primitiveindex"></a>

#### HitObject_PrimitiveIndex (opcode 284)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getprimitiveindex).

##### Parameters

- `hitObject`: hit

<a id="hitobject_hitkind"></a>

#### HitObject_HitKind (opcode 285)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-gethitkind).

##### Parameters

- `hitObject`: hit

<a id="hitobject_shadertableindex"></a>

#### HitObject_ShaderTableIndex (opcode 286)

```llvm
declare T @dx.op.hitObject_StateScalar.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getshadertableindex).

##### Parameters

- `hitObject`: hit

<a id="hitobject_setshadertableindex"></a>

#### HitObject_SetShaderTableIndex (opcode 287)

```llvm
declare %dx.types.HitObject @dx.op.hitObject_SetShaderTableIndex(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    i32 %shaderTableIndex)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-setshadertableindex).

##### Parameters

- `hitObject`: hit
- `shaderTableIndex`: shader table index

##### Result

hit with shader table index set

<a id="hitobject_loadlocalroottableconstant"></a>

#### HitObject_LoadLocalRootTableConstant (opcode 288)

```llvm
declare i32 @dx.op.hitObject_LoadLocalRootTableConstant(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    i32 %offset)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-loadlocalroottableconstant).

##### Parameters

- `hitObject`: hit
- `offset`: Byte offset from the start of the local root table arguments, after the shader identifier. Must be a multiple of four.

<a id="hitobject_attributes"></a>

#### HitObject_Attributes (opcode 289)

```llvm
declare void @dx.op.hitObject_Attributes.TY(
    i32 %opcode,
    %dx.types.HitObject %hitObject,
    U* %attributes)
```

See [`HitObject` behavior](raytracing-pipelines.md#hitobject-getattributes).

##### Parameters

- `hitObject`: hit
- `attributes`: pointer to store the attributes to

<a id="hitobject_clusterid"></a>

#### HitObject_ClusterID (opcode 317)

The operation requires SM6.10 or later and is available in ray generation, closest hit and miss shaders.

```llvm
declare i32 @dx.op.hitObject_StateScalar.i32(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

##### Parameters

- `hitObject`: Hit object to query.

##### Result

Returns the user-defined cluster ID of the hit in `hitObject`. The result
is `CLUSTER_ID_INVALID` (`0xffffffff`) if the BLAS is non-clustered or the
object does not represent a hit.

<a id="hitobject_triangleobjectposition"></a>

#### HitObject_TriangleObjectPosition (opcode 321)

The operation requires SM6.10 or later and is available in ray generation, closest hit and miss shaders.

```llvm
declare <9 x float> @dx.op.hitObject_TriangleObjectPosition.f32(
    i32 %opcode,
    %dx.types.HitObject %hitObject)
```

##### Parameters

- `hitObject`: Hit object with hit kind `HIT_KIND_TRIANGLE_FRONT_FACE` (254) or `HIT_KIND_TRIANGLE_BACK_FACE` (255).

##### Result

Returns the [object-space triangle positions](#triangle-position-results)
for the hit in `hitObject`. Results are undefined for other hit kinds.

<a id="linear-algebra-operations"></a>

### Linear algebra operations

SM6.10 linear algebra operations use [matrix values](#linear-algebra-matrix-types) and native vectors. The matrix use identifies the role of a value in a product: `A` is the left factor, `B` the right factor and `Accumulator` the result or addend. The [component type](#componenttype) determines how to interpret the elements.

In the [declarations](#declaration-notation) below, `Mat`, `A`, `B`, `C`
and `R` denote matrix types. Their suffixes (`MatTY`, `ATY`, `BTY`,
`CTY` and `RTY`) consist of `m` followed by the encoded type parameters,
for example `mC8M16N16U0S1`. `T` denotes a scalar except in a groupshared
pointer, where it can also denote a vector. `TY` is the suffix of `T`,
not of the pointer.
`V`, `X`, `Y` and `Z` denote vector types with corresponding suffixes
`VTY`, `XTY`, `YTY` and `ZTY`. Each suffix occupies its own position,
even when two types are identical. No operand may be `undef`.

Unless an entry specifies `Thread` scope or allows all scopes, its
matrix operands and results must have the same `Wave` or `ThreadGroup`
scope. The [opcode index](#opcode-index) lists the stages available
across all overloads. The [scope rules](#linear-algebra-matrix-types)
restrict individual overloads.

<a id="linear-algebra-components"></a>

#### Components and conversions

The following [component types](#componenttype) are valid for matrices
and vector interpretation operands. For an interpreted vector, `P` is
the number of logical components per vector element.

| Component type | Vector element type | `P` |
| --- | --- | --- |
| `I16`, `U16` | `i16` | 1 |
| `I32`, `U32` | `i32` | 1 |
| `I64`, `U64` | `i64` | 1 |
| `F16`, `F32`, `F64` | `half`, `float`, `double`, respectively | 1 |
| `BFloat16` | `i32` | 2 |
| `I8`, `U8`, `F8_E4M3FN`, `F8_E5M2` | `i32` | 4 |

The first four rows give the native scalar representations. A packed
vector includes the final element even if only some components are used.
Signedness operands are constants. `1` selects signed integers and `0`
selects unsigned integers. For native floating-point types the operand
must be `1`.

Linear algebra conversions use the following rules:

- Integer to integer: preserve the value if representable, otherwise saturate.
- Floating point to floating point: preserve exactly representable values.
  Otherwise use an implementation-defined best approximation.
- Integer to floating point: round to nearest, ties to even.
- Floating point to integer: round to the nearest integer with
  implementation-defined tie breaking, then saturate. Convert positive
  infinity to the maximum value, negative infinity to the minimum and NaN to zero.

Both FP8 formats have a sign bit. The table gives the exponent and
fraction fields in that order.

| Format | Bias | Infinity | NaN | Zero | Maximum magnitude | Smallest positive value |
| --- | --- | --- | --- | --- | --- | --- |
| `F8_E4M3FN` | 7 | None | `1111.111` | `0000.000` | 448 | 2<sup>−9</sup> |
| `F8_E5M2` | 15 | `11111.00` | `11111` with nonzero fraction | `00000.00` | 57344 | 2<sup>−16</sup> |

An implementation may emulate either FP8 format with a floating-point
format that exactly represents all its values. If the result of a conversion
to an unsupported FP8 format is used only by linear algebra operations,
the driver may omit the conversion or convert to such a wider format.
This can retain values outside the FP8 range.

<a id="linear-algebra-arithmetic"></a>

#### Arithmetic support and precision

For a matrix product, the two input component types, accumulator type,
scope and dimensions must form a supported combination. For a matrix
times a vector, the vector interpretation and matrix component type
are independent. The combination must also support the result type.
For example, a product of two `I8` matrices can accumulate into `I32`,
and a matrix and vector of `F8_E4M3FN` components can produce an `F16` vector.

The accumulator format specifies the result type. An implementation
may use higher internal precision for `F16` multiplication and convert the
final result to `F16`. When the device reports emulated inputs, a matrix
times a vector may use higher precision than the matrix component type.
When it reports emulated outputs, internal accumulation precision may be
higher or lower than the result precision, with a final conversion to
the result type.

For [matrix addition](#linalgmatrixaccumulate), the sum has the
component type of the accumulator.

<a id="linear-algebra-access"></a>

#### Matrix storage and addressing

Matrix loads and stores transfer the matrix component representation
without conversion. They are not atomic. A matrix accumulation into
memory atomically adds each component to the corresponding stored value
using the matrix component type.

For [row-major and column-major layouts](#matrixlayout), `stride` is
the distance between successive rows or columns, respectively. These
are the only layouts for `Wave` and `ThreadGroup` matrices. For any
other layout, `stride` must be the constant zero.

Descriptor operations measure `offset` and `stride` in bytes. `align`
is the constant alignment in bytes of the first element (base address
plus `offset`). For matrices it must be a positive multiple of 128 at
`Thread` scope and of 4 at `Wave` or `ThreadGroup` scope. For matrix
loads and stores, behavior is undefined if `stride` is not a multiple
of the base alignment.

Groupshared operations measure `offset` and `stride` in matrix components,
not in elements of the array. Both quantities must be multiples of four
bytes after scaling by the component size. For example, with `I8` components
and `i32` storage, an offset of 4 skips one `i32`. The allocation must
contain the accessed matrix. For loads and stores the minimum allocation
is the row count times the column count times the component size in bytes.
An integer scalar or vector of integers can store any component format
for these transfers. Otherwise the scalar or vector element type must
match the matrix component's native type. [Accumulation](#linalgmatrixaccumulatetomemory)
has a narrower storage rule.

<a id="linear-algebra-bounds"></a>

#### Descriptor bounds

For a matrix load, an out-of-bounds read yields zero in the matrix
component type. For a matrix store or a matrix or vector accumulation,
an out-of-bounds write has no effect. An implementation may apply this
rule to the entire operation if any element is out of bounds. Alternatively,
it may check each element at four-byte granularity. In that case the
rule applies to each element that lies wholly or partly in an out-of-bounds
four-byte block. Root descriptors lack dimensions and need not be checked.

<a id="linalgmatrixmultiplyaccumulate"></a>

#### LinAlgMatrixMultiplyAccumulate (opcode 322)

```llvm
declare R @dx.op.linAlgMatrixMultiplyAccumulate.RTY.ATY.BTY.CTY(
    i32 %opcode,
    A %matrixA,
    B %matrixB,
    C %matrixC)
```

##### Parameters

- `matrixA`: M × K left factor with use `A`.
- `matrixB`: K × N right factor with use `B`.
- `matrixC`: M × N addend with use `Accumulator`.

##### Result

The M × N `Accumulator` matrix `matrixC + matrixA × matrixB`, with
the [supported product and accumulation precision](#linear-algebra-arithmetic).

<a id="linalgfillmatrix"></a>

#### LinAlgFillMatrix (opcode 323)

```llvm
declare Mat @dx.op.linAlgFillMatrix.MatTY.TY(
    i32 %opcode,
    i1 %isInputSigned,
    T %value)
```

##### Parameters

- `isInputSigned`: [Signedness](#linear-algebra-components) of `value`.
- `value`: Scalar to replicate.

##### Result

A matrix with every component set to `value`
[converted](#linear-algebra-components) to the result component type.

<a id="linalgcopyconvertmatrix"></a>

#### LinAlgCopyConvertMatrix (opcode 324)

```llvm
declare R @dx.op.linAlgCopyConvertMatrix.RTY.MatTY(
    i32 %opcode,
    Mat %srcMatrix,
    i1 %transpose)
```

##### Parameters

- `srcMatrix`: Matrix to copy.
- `transpose`: Constant `1` to transpose the copy or `0` to preserve the dimensions.

##### Result

A copy with the use and [converted component type](#linear-algebra-components)
specified by `R`. If `transpose` is `1`, the result row count must equal
the source column count and vice versa. Otherwise both dimensions must match.

<a id="linalgmatrixloadfromdescriptor"></a>

#### LinAlgMatrixLoadFromDescriptor (opcode 325)

```llvm
declare Mat @dx.op.linAlgMatrixLoadFromDescriptor.MatTY(
    i32 %opcode,
    %dx.types.Handle %handle,
    i32 %offset,
    i32 %stride,
    i32 %layout,
    i32 %align)
```

##### Parameters

- `handle`: Raw buffer SRV (`ByteAddressBuffer`) for any scope, or raw buffer UAV (`RWByteAddressBuffer`) for `Wave` or `ThreadGroup`.
- `offset`: Byte offset of the first component.
- `stride`: Byte distance between rows or columns, or constant zero for an optimal layout.
- `layout`: [Matrix layout](#matrixlayout). At `Thread` scope this must be a constant and may select any supported layout. At other scopes it need not be constant but must select `RowMajor` or `ColumnMajor`.
- `align`: [Matrix base alignment](#linear-algebra-access).

##### Result

The matrix loaded from `handle` with the specified layout and
[descriptor bounds behavior](#linear-algebra-bounds). `MulOptimalTranspose`
and `OuterProductOptimalTranspose` transpose the matrix on load.
Transpose support depends on the component type and implementation.

<a id="linalgmatrixloadfrommemory"></a>

#### LinAlgMatrixLoadFromMemory (opcode 326)

```llvm
declare Mat @dx.op.linAlgMatrixLoadFromMemory.MatTY.TY(
    i32 %opcode,
    T addrspace(3)* %memory,
    i32 %offset,
    i32 %stride,
    i32 %layout)
```

##### Parameters

- `memory`: Pointer to the [groupshared source array](#linear-algebra-access).
- `offset`: Number of matrix components to skip.
- `stride`: Distance between rows or columns in matrix components.
- `layout`: `RowMajor` or `ColumnMajor`.

##### Result

The matrix loaded from `memory` in the specified layout.

<a id="linalgmatrixlength"></a>

#### LinAlgMatrixLength (opcode 327)

```llvm
declare i32 @dx.op.linAlgMatrixLength.MatTY(
    i32 %opcode,
    Mat %matrix)
```

##### Parameters

- `matrix`: Matrix whose local components are counted.

##### Result

The number of components of `matrix` accessible to the current thread.
The distribution is implementation-specific. Counts may differ between
threads, and multiple threads may hold the same component. The sum of
the counts across the scope must be at least the number of components
in the matrix. This query may execute in nonuniform control flow.

<a id="linalgmatrixgetcoordinate"></a>

#### LinAlgMatrixGetCoordinate (opcode 328)

```llvm
declare <2 x i32> @dx.op.linAlgMatrixGetCoordinate.MatTY(
    i32 %opcode,
    Mat %matrix,
    i32 %threadLocalIndex)
```

##### Parameters

- `matrix`: Matrix whose local component is selected.
- `threadLocalIndex`: Zero-based index below the current thread's [matrix length](#linalgmatrixlength).

##### Result

The selected component's row in element 0 and column in element 1.
The mapping from local indices to coordinates is implementation-specific.
Both components are `0xffffffff` for an out-of-range index.

<a id="linalgmatrixgetelement"></a>

#### LinAlgMatrixGetElement (opcode 329)

```llvm
declare T @dx.op.linAlgMatrixGetElement.TY.MatTY(
    i32 %opcode,
    Mat %matrix,
    i32 %threadLocalIndex)
```

##### Parameters

- `matrix`: Matrix with a [native scalar component type](#linear-algebra-components) corresponding to `T`.
- `threadLocalIndex`: Zero-based index below the current thread's [matrix length](#linalgmatrixlength).

##### Result

The selected component, or zero of type `T` for an out-of-range index.

<a id="linalgmatrixsetelement"></a>

#### LinAlgMatrixSetElement (opcode 330)

```llvm
declare R @dx.op.linAlgMatrixSetElement.RTY.MatTY.TY(
    i32 %opcode,
    Mat %matrix,
    i32 %threadLocalIndex,
    T %value)
```

##### Parameters

- `matrix`: Matrix to update. `R` and `Mat` denote the same matrix type.
- `threadLocalIndex`: Zero-based index below the current thread's [matrix length](#linalgmatrixlength).
- `value`: Replacement component in the matrix's [native scalar type](#linear-algebra-components).

##### Result

A copy of `matrix` with the selected component replaced by `value`.
An out-of-range index leaves the copy unchanged.

<a id="linalgmatrixstoretodescriptor"></a>

#### LinAlgMatrixStoreToDescriptor (opcode 331)

```llvm
declare void @dx.op.linAlgMatrixStoreToDescriptor.MatTY(
    i32 %opcode,
    Mat %matrix,
    %dx.types.Handle %handle,
    i32 %offset,
    i32 %stride,
    i32 %layout,
    i32 %align)
```

##### Parameters

- `matrix`: Matrix to store.
- `handle`: Raw buffer UAV (`RWByteAddressBuffer`).
- `offset`: Byte offset of the first component.
- `stride`: Byte distance between rows or columns.
- `layout`: Constant `RowMajor` or `ColumnMajor`.
- `align`: [Matrix base alignment](#linear-algebra-access).

##### Result

Stores `matrix` in the buffer in the specified layout, subject to
[descriptor bounds](#linear-algebra-bounds).

<a id="linalgmatrixstoretomemory"></a>

#### LinAlgMatrixStoreToMemory (opcode 332)

```llvm
declare void @dx.op.linAlgMatrixStoreToMemory.MatTY.TY(
    i32 %opcode,
    Mat %matrix,
    T addrspace(3)* %memory,
    i32 %offset,
    i32 %stride,
    i32 %layout)
```

##### Parameters

- `matrix`: Matrix to store.
- `memory`: Pointer to the [groupshared destination array](#linear-algebra-access).
- `offset`: Number of matrix components to skip.
- `stride`: Distance between rows or columns in matrix components.
- `layout`: `RowMajor` or `ColumnMajor`.

##### Result

Stores `matrix` in `memory` in the specified layout.

<a id="linalgmatrixqueryaccumulatorlayout"></a>

#### LinAlgMatrixQueryAccumulatorLayout (opcode 333)

```llvm
declare i32 @dx.op.linAlgMatrixQueryAccumulatorLayout(i32 %opcode)
```

The driver compiler evaluates the operation during compilation. A result
of 0 denotes the `A` layout for accumulator matrices. A result of 1 denotes
the `B` layout.

<a id="linalgmatrixmultiply"></a>

#### LinAlgMatrixMultiply (opcode 334)

```llvm
declare R @dx.op.linAlgMatrixMultiply.RTY.ATY.BTY(
    i32 %opcode,
    A %matrixA,
    B %matrixB)
```

##### Parameters

- `matrixA`: M × K left factor with use `A`.
- `matrixB`: K × N right factor with use `B`.

##### Result

The M × N `Accumulator` matrix `matrixA × matrixB`. The factors and
result must have compatible [component types](#linear-algebra-arithmetic).

<a id="linalgmatrixaccumulate"></a>

#### LinAlgMatrixAccumulate (opcode 335)

```llvm
declare R @dx.op.linAlgMatrixAccumulate.RTY.CTY.MatTY(
    i32 %opcode,
    C %matrixLHS,
    Mat %matrixRHS)
```

##### Parameters

- `matrixLHS`: Matrix with use `Accumulator`.
- `matrixRHS`: Matrix with use `A` or `B`, the same dimensions as `matrixLHS` and a compatible [component type](#linear-algebra-arithmetic).

##### Result

The component-wise sum `matrixLHS + matrixRHS`. `R` must be the same
matrix type as `C`.

<a id="linalgmatvecmul"></a>

#### LinAlgMatVecMul (opcode 336)

```llvm
declare Y @dx.op.linAlgMatVecMul.YTY.MatTY.XTY(
    i32 %opcode,
    Mat %matrix,
    i1 %isOutputSigned,
    X %inputVector,
    i32 %interpretation)
```

##### Parameters

- `matrix`: M × K matrix with use `A` and `Thread` scope.
- `isOutputSigned`: [Signedness](#linear-algebra-components) of the result elements.
- `inputVector`: K-component column vector stored in `ceil(K / P)` elements.
- `interpretation`: Constant [component type](#linear-algebra-components) of `inputVector`, determining its element type and packing factor `P`.

##### Result

The M-element column vector `matrix × inputVector`, with the
[supported multiplication precision](#linear-algebra-arithmetic).

<a id="linalgmatvecmuladd"></a>

#### LinAlgMatVecMulAdd (opcode 337)

```llvm
declare Y @dx.op.linAlgMatVecMulAdd.YTY.MatTY.XTY.ZTY(
    i32 %opcode,
    Mat %matrix,
    i1 %isOutputSigned,
    X %inputVector,
    i32 %inputInterpretation,
    Z %biasVector)
```

##### Parameters

- `matrix`: M × K matrix with use `A` and `Thread` scope.
- `isOutputSigned`: [Signedness](#linear-algebra-components) of the result elements.
- `inputVector`: K-component column vector stored in `ceil(K / P)` elements.
- `inputInterpretation`: Constant [component type](#linear-algebra-components) of `inputVector`, determining its element type and packing factor `P`.
- `biasVector`: M-element vector with the same element type as the result.

##### Result

The M-element column vector `matrix × inputVector + biasVector`, with
the [supported multiplication and accumulation precision](#linear-algebra-arithmetic).

<a id="linalgmatrixaccumulatetodescriptor"></a>

#### LinAlgMatrixAccumulateToDescriptor (opcode 338)

```llvm
declare void @dx.op.linAlgMatrixAccumulateToDescriptor.MatTY(
    i32 %opcode,
    Mat %matrix,
    %dx.types.Handle %handle,
    i32 %offset,
    i32 %stride,
    i32 %layout,
    i32 %align)
```

##### Parameters

- `matrix`: `Accumulator` matrix of any scope.
- `handle`: Raw buffer UAV (`RWByteAddressBuffer`).
- `offset`: Byte offset of the first component.
- `stride`: Byte distance between rows or columns, or constant zero for an optimal layout.
- `layout`: Constant [matrix layout](#matrixlayout). For `Thread` scope, DXIL validation accepts `OuterProductOptimal` and `OuterProductOptimalTranspose`. For other scopes use `RowMajor` or `ColumnMajor`.
- `align`: [Matrix base alignment](#linear-algebra-access).

##### Result

[Atomically accumulates](#linear-algebra-access) `matrix` into the
buffer, subject to [descriptor bounds](#linear-algebra-bounds).

<a id="linalgmatrixaccumulatetomemory"></a>

#### LinAlgMatrixAccumulateToMemory (opcode 339)

```llvm
declare void @dx.op.linAlgMatrixAccumulateToMemory.MatTY.TY(
    i32 %opcode,
    Mat %matrix,
    T addrspace(3)* %memory,
    i32 %offset,
    i32 %stride,
    i32 %layout)
```

##### Parameters

- `matrix`: Matrix with use `Accumulator`.
- `memory`: Pointer to the groupshared destination array. Its scalar or vector element type must be `i32` or match the matrix component's native type.
- `offset`: Number of matrix components to skip.
- `stride`: Distance between rows or columns in matrix components.
- `layout`: `RowMajor` or `ColumnMajor`.

##### Result

[Atomically accumulates](#linear-algebra-access) `matrix` into `memory`,
interpreting the stored bits as matrix components. For an M × N matrix,
validation requires at least `M × ceil(N / P)` scalars in the array,
counting vector elements separately. `P` is the [packing factor](#linear-algebra-components)
of the matrix component type.

<a id="linalgmatrixouterproduct"></a>

#### LinAlgMatrixOuterProduct (opcode 340)

```llvm
declare Mat @dx.op.linAlgMatrixOuterProduct.MatTY.XTY.YTY(
    i32 %opcode,
    i1 %isInputSigned,
    X %vectorA,
    Y %vectorB)
```

##### Parameters

- `isInputSigned`: [Signedness](#linear-algebra-components) of both vectors.
- `vectorA`: M-element vector.
- `vectorB`: N-element vector with the same element type as `vectorA`.

##### Result

An M × N `Accumulator` matrix with `Thread` scope. Component `(i, j)`
is the product of `vectorA[i]` and `vectorB[j]`. The implementation
may [convert](#linear-algebra-components) inputs to the result component
type at any point in the operation, so intermediate precision can vary.

<a id="linalgconvert"></a>

#### LinAlgConvert (opcode 341)

```llvm
declare Y @dx.op.linAlgConvert.YTY.XTY(
    i32 %opcode,
    X %inputVector,
    i32 %inputInterpretation,
    i32 %outputInterpretation)
```

##### Parameters

- `inputVector`: Vector of N elements.
- `inputInterpretation`: Constant [component type](#linear-algebra-components) determining the input element type and packing factor `Pin`.
- `outputInterpretation`: Constant component type determining the output element type and packing factor `Pout`.

##### Result

A vector of `ceil(N × Pin / Pout)` elements containing the
[converted components](#linear-algebra-components) of `inputVector`.

<a id="linalgvectoraccumulatetodescriptor"></a>

#### LinAlgVectorAccumulateToDescriptor (opcode 342)

```llvm
declare void @dx.op.linAlgVectorAccumulateToDescriptor.VTY(
    i32 %opcode,
    %dx.types.Handle %handle,
    i32 %offset,
    i32 %align,
    V %vector)
```

##### Parameters

- `handle`: Raw buffer UAV (`RWByteAddressBuffer`).
- `offset`: Byte offset of the first element.
- `align`: Constant alignment of the base address plus `offset`, a positive multiple of 64 bytes.
- `vector`: Vector to add.

##### Result

Atomically adds each element of `vector` to the corresponding buffer
element in the vector element type, subject to
[descriptor bounds](#linear-algebra-bounds).

<a id="debugging-operations"></a>

### Debugging operations

<a id="debugbreak"></a>

#### DebugBreak (opcode 343)

```llvm
declare void @dx.op.debugBreak(i32 %opcode) noduplicate
```

Requires SM6.10 or later. Triggers a breakpoint when debugging is enabled.
If debugging is disabled, the operation is a no-op. Execution continues
after the breakpoint.

The runtime may configure the operation per pipeline to disable breaks
or to break unconditionally.

<a id="isdebuggingenabled"></a>

#### IsDebuggingEnabled (opcode 344)

```llvm
declare i1 @dx.op.isDebuggingEnabled(i32 %opcode)
```

Requires SM6.10 or later. Returns true if debugging is enabled for the
current thread at the point of the call, and false otherwise.
The result may differ between threads or between calls when runtime
debugging state changes.

The operation must not be marked `readonly` or `readnone`. Optimizers must
not assume separate calls return the same value or move a call to a point
where it observes different runtime state.

<a id="validation"></a>

## Validation


`dx.valver` identifies the validator version used for the module. Its two integers give the major and minor versions.

The validator checks bitcode, types, intrinsic overloads, constant operands, metadata, resource use, signature packing and agreement with the container. It checks each entry point against the shader model and stage restrictions on the operations it can reach.


<a id="dxil-vector-validation"></a>

### Native vector validation

Validation checks operation and intrinsic arguments for disallowed native vector uses and recursively examines aggregate types for native vector components.

<a id="validation-rules"></a>

### Validation rule reference


The table identifies diagnostics by rule name. In diagnostic text, `%0`, `%1` and subsequent placeholders stand for values supplied by the validator. The applicable checks depend on the operation, stage, shader model and metadata.


| Rule | Description |
| --- | --- |
| `BITCODE.VALID` | Module must be bitcode-valid |
| `CONTAINER.PARTMATCHES` | DXIL Container Parts must match Module |
| `CONTAINER.PARTREPEATED` | DXIL Container must have only one of each part type |
| `CONTAINER.PARTMISSING` | DXIL Container requires certain parts, corresponding to module |
| `CONTAINER.PARTINVALID` | DXIL Container must not contain unknown parts |
| `CONTAINER.ROOTSIGNATUREINCOMPATIBLE` | Root Signature in DXIL Container must be compatible with shader |
| `CONTAINER.CONTENTMATCHES` | DXIL Container Content must match Module |
| `CONTAINER.CONTENTINVALID` | DXIL Container Content is well-formed |
| `CONTAINER.UNUSEDITEMINTABLE` | Items in Table must be used |
| `META.REQUIRED` | Required metadata missing. |
| `META.COMPUTEWITHNODE` | Compute entry must not have node metadata |
| `META.KNOWN` | Named metadata should be known |
| `META.USED` | All metadata must be used by dxil. |
| `META.TARGET` | Target triple must be 'dxil-ms-dx' |
| `META.WELLFORMED` | Metadata must be well-formed in operand count and types. |
| `META.VERSIONSUPPORTED` | Version in metadata must be supported. |
| `META.SEMANTICLEN` | Semantic length must be at least 1 and at most 64. |
| `META.INTERPMODEVALID` | Interpolation mode must be valid |
| `META.SEMAKINDVALID` | Semantic kind must be valid |
| `META.NOSEMANTICOVERLAP` | Semantics must not overlap |
| `META.SEMAKINDMATCHESNAME` | Semantic name must match system value, when defined. |
| `META.DUPLICATESYSVALUE` | System value may only appear once in signature |
| `META.SEMANTICINDEXMAX` | System value semantics have a maximum valid semantic index |
| `META.SYSTEMVALUEROWS` | System value may only have 1 row |
| `META.SEMANTICSHOULDBEALLOCATED` | Semantic should have a valid packing location |
| `META.SEMANTICSHOULDNOTBEALLOCATED` | Semantic should have a packing location of -1 |
| `META.VALUERANGE` | Metadata value must be within range. |
| `META.FLAGSUSAGE` | Flags must match usage. |
| `META.DENSERESIDS` | Resource identifiers must be zero-based and dense. |
| `META.SIGNATUREOVERLAP` | Signature elements may not overlap in packing location. |
| `META.SIGNATUREOUTOFRANGE` | Signature elements must fit within maximum signature size |
| `META.SIGNATUREINDEXCONFLICT` | Only elements with compatible indexing rules may be packed together |
| `META.SIGNATUREILLEGALCOMPONENTORDER` | Component ordering for packed elements must be: arbitrary < system value < system generated value |
| `META.SIGNATUREDATAWIDTH` | Data width must be identical for all elements packed into the same row. |
| `META.INTEGERINTERPMODE` | Interpolation mode on integer must be Constant |
| `META.INTERPMODEINONEROW` | Interpolation mode must be identical for all elements packed into the same row. |
| `META.SEMANTICCOMPTYPE` | %0 must be %1. |
| `META.CLIPCULLMAXROWS` | Combined elements of SV_ClipDistance and SV_CullDistance must fit in two rows. |
| `META.CLIPCULLMAXCOMPONENTS` | Combined elements of SV_ClipDistance and SV_CullDistance must fit in 8 components |
| `META.SIGNATURECOMPTYPE` | signature %0 specifies unrecognized or invalid component type. |
| `META.TESSELLATORPARTITION` | Invalid Tessellator Partitioning specified. Must be integer, pow2, fractional_odd or fractional_even. |
| `META.TESSELLATOROUTPUTPRIMITIVE` | Invalid Tessellator Output Primitive specified. Must be point, line, triangleCW or triangleCCW. |
| `META.MAXTESSFACTOR` | Hull Shader MaxTessFactor must be [%0..%1].  %2 specified. |
| `META.VALIDSAMPLERMODE` | Invalid sampler mode. |
| `META.COHERENCENOTONAPPENDCONSUME` | globally/reorder coherent incompatible with append/consume/counter buffers |
| `META.STRUCTBUFALIGNMENT` | StructuredBuffer stride not aligned |
| `META.STRUCTBUFALIGNMENTOUTOFBOUND` | StructuredBuffer stride out of bounds |
| `META.ENTRYFUNCTION` | entrypoint not found. |
| `META.INVALIDCONTROLFLOWHINT` | Invalid control flow hint. |
| `META.BRANCHFLATTEN` | Can't use branch and flatten attributes together. |
| `META.FORCECASEONSWITCH` | Attribute forcecase only works for switch. |
| `META.CONTROLFLOWHINTNOTONCONTROLFLOW` | Control flow hint only works on control flow inst. |
| `META.TEXTURETYPE` | elements of typed buffers and textures must fit in four 32-bit quantities. |
| `META.BARYCENTRICSINTERPOLATION` | SV_Barycentrics cannot be used with 'nointerpolation' type. |
| `META.BARYCENTRICSFLOAT3` | only 'float3' type is allowed for SV_Barycentrics. |
| `META.BARYCENTRICSTWOPERSPECTIVES` | There can only be up to two input attributes of SV_Barycentrics with different perspective interpolation mode. |
| `META.NOENTRYPROPSFORENTRY` | Entry point %0 must have entry properties. |
| `INSTR.OLOAD` | DXIL intrinsic overload must be valid. |
| `INSTR.CALLOLOAD` | Call to DXIL intrinsic must match overload signature |
| `INSTR.PTRBITCAST` | Pointer type bitcast must have the same size. |
| `INSTR.MINPRECISONBITCAST` | Bitcast on minprecison types is not allowed. |
| `INSTR.STRUCTBITCAST` | Bitcast on struct types is not allowed. |
| `INSTR.STATUS` | Resource status should only be used by CheckAccessFullyMapped. |
| `INSTR.CHECKACCESSFULLYMAPPED` | CheckAccessFullyMapped should only be used on resource status. |
| `INSTR.OPCONST` | DXIL intrinsic requires an immediate constant operand |
| `INSTR.ALLOWED` | Instructions must be of an allowed type. |
| `INSTR.OPCODERESERVED` | Instructions must not reference reserved opcodes. |
| `INSTR.OPERANDRANGE` | DXIL intrinsic operand must be within defined range |
| `INSTR.NOREADINGUNINITIALIZED` | Instructions should not read uninitialized value. |
| `INSTR.NOGENERICPTRADDRSPACECAST` | Address space cast between pointer types must have one part to be generic address space. |
| `INSTR.INBOUNDSACCESS` | Access to out-of-bounds memory is disallowed. |
| `INSTR.OPCONSTRANGE` | Constant values must be in-range for operation. |
| `INSTR.IMMBIASFORSAMPLEB` | bias amount for sample_b must be in the range [%0,%1], but %2 was specified as an immediate. |
| `INSTR.ILLEGALDXILOPFUNCTION` | '%0' is not a DXILOpFunction for DXILOpcode '%1'. |
| `INSTR.NOINDEFINITELOG` | No indefinite logarithm. |
| `INSTR.NOINDEFINITEASIN` | No indefinite arcsine. |
| `INSTR.NOINDEFINITEACOS` | No indefinite arccosine. |
| `INSTR.NOIDIVBYZERO` | No signed integer division by zero. |
| `INSTR.NOUDIVBYZERO` | No unsigned integer division by zero. |
| `INSTR.NOINDEFINITEDSXY` | No indefinite derivative calculation. |
| `INSTR.MINPRECISIONNOTPRECISE` | Instructions marked precise may not refer to minprecision values. |
| `INSTR.ONLYONEALLOCCONSUME` | RWStructuredBuffers may increment or decrement their counters, but not both. |
| `INSTR.TEXTUREOFFSET` | Texture offset operands must satisfy the operation's immediate or programmable offset rules. |
| `INSTR.CANNOTPULLPOSITION` | pull-model evaluation of position disallowed |
| `INSTR.EVALINTERPOLATIONMODE` | Interpolation mode on %0 used with eval_* instruction must be linear, linear_centroid, linear_noperspective, linear_noperspective_centroid, linear_sample or linear_noperspective_sample. |
| `INSTR.RESOURCECOORDINATEMISS` | coord uninitialized. |
| `INSTR.RESOURCECOORDINATETOOMANY` | out of bound coord must be undef. |
| `INSTR.RESOURCEOFFSETMISS` | offset uninitialized. |
| `INSTR.RESOURCEOFFSETTOOMANY` | out of bound offset must be undef. |
| `INSTR.UNDEFRESULTFORGETDIMENSION` | GetDimensions used undef dimension %0 on %1. |
| `INSTR.SAMPLERMODEFORLOD` | lod instruction requires sampler declared in default mode. |
| `INSTR.SAMPLERMODEFORSAMPLE` | sample/_l/_d/_cl_s/gather instruction requires sampler declared in default mode. |
| `INSTR.SAMPLERMODEFORSAMPLEC` | sample_c_*/gather_c instructions require sampler declared in comparison mode. |
| `INSTR.SAMPLECOMPTYPE` | sample_* instructions require resource to be declared to return UNORM, SNORM or FLOAT. |
| `INSTR.BARRIERMODEUSELESSUGROUP` | sync can't specify both _ugroup and _uglobal. If both are needed, just specify _uglobal. |
| `INSTR.BARRIERMODENOMEMORY` | sync must include some form of memory barrier - _u (UAV) and/or _g (Thread Group Shared Memory).  Only _t (thread group sync) is optional. |
| `INSTR.BARRIERMODEFORNONCS` | sync in a non-Compute/Amplification/Mesh/Node Shader must only sync UAV (sync_uglobal). |
| `INSTR.BARRIERFLAGINVALID` | Invalid %0 flags on DXIL operation '%1' |
| `INSTR.BARRIERNONCONSTANTFLAGARGUMENT` | Memory type, access, or sync flag is not constant |
| `INSTR.BARRIERREQUIRESNODE` | sync in a non-Node Shader must not sync node record memory. |
| `INSTR.WRITEMASKFORTYPEDUAVSTORE` | store on typed uav must write to all four components of the UAV. |
| `INSTR.WRITEMASKGAPFORUAV` | UAV write mask must be contiguous, starting at x: .x, .xy, .xyz, or .xyzw. |
| `INSTR.RESOURCEKINDFORCALCLOD` | lod requires resource declared as texture1D/2D/3D/Cube/CubeArray/1DArray/2DArray. |
| `INSTR.RESOURCEKINDFORSAMPLE` | sample/_l/_d requires resource declared as texture1D/2D/3D/Cube/1DArray/2DArray/CubeArray. |
| `INSTR.RESOURCEKINDFORSAMPLEC` | samplec requires resource declared as texture1D/2D/Cube/1DArray/2DArray/CubeArray. |
| `INSTR.RESOURCEKINDFORGATHER` | gather requires resource declared as texture/2D/Cube/2DArray/CubeArray. |
| `INSTR.WRITEMASKMATCHVALUEFORUAVSTORE` | uav store write mask must match store value mask, write mask is %0 and store value mask is %1. |
| `INSTR.UNDEFINEDVALUEFORUAVSTORE` | Assignment of undefined values to UAV. |
| `INSTR.RESOURCEKINDFORBUFFERLOADSTORE` | buffer load/store only works on Raw/Typed/StructuredBuffer. |
| `INSTR.RESOURCEKINDFORTEXTURESTORE` | texture store only works on Texture1D/1DArray/2D/2DArray/3D. |
| `INSTR.RESOURCEKINDFORGETDIM` | Invalid resource kind on GetDimensions. |
| `INSTR.RESOURCEKINDFORTEXTURELOAD` | texture load only works on Texture1D/1DArray/2D/2DArray/3D/MS2D/MS2DArray. |
| `INSTR.RESOURCECLASSFORSAMPLERGATHER` | sample, lod and gather should be on srv resource. |
| `INSTR.RESOURCECLASSFORUAVSTORE` | store should be on uav resource. |
| `INSTR.RESOURCECLASSFORLOAD` | load can only run on UAV/SRV resource. |
| `INSTR.RESOURCEMAPTOSINGLEENTRY` | Fail to map resource to resource table. |
| `INSTR.RESOURCEUSER` | Resource should only be used by Load/GEP/Call. |
| `INSTR.RESOURCEKINDFORTRACERAY` | TraceRay should only use RTAccelerationStructure. |
| `INSTR.OFFSETONUAVLOAD` | UAV loads do not support offsets. |
| `INSTR.MIPONUAVLOAD` | UAV loads must not specify a mip level. Multisampled UAV loads use the sample-index operand. |
| `INSTR.SAMPLEINDEXFORLOAD2DMS` | load on Texture2DMS/2DMSArray require sampleIndex. |
| `INSTR.COORDINATECOUNTFORRAWTYPEDBUF` | raw/typed buffer offset must be undef. |
| `INSTR.CONSTALIGNFORRAWBUF` | Raw Buffer alignment value must be a constant. |
| `INSTR.COORDINATECOUNTFORSTRUCTBUF` | structured buffer requires defined index and offset coordinates. |
| `INSTR.MIPLEVELFORGETDIMENSION` | Buffer dimension queries require an undefined mip level operand. |
| `INSTR.DXILSTRUCTUSER` | Dxil struct types should only be used by ExtractValue. |
| `INSTR.DXILSTRUCTUSEROUTOFBOUND` | Index out of bound when extract value from dxil struct types. |
| `INSTR.HANDLENOTFROMCREATEHANDLE` | Resource handle should be returned by `createHandle`. |
| `INSTR.BUFFERUPDATECOUNTERONUAV` | BufferUpdateCounter valid only on UAV. |
| `INSTR.BUFFERUPDATECOUNTERONRESHASCOUNTER` | BufferUpdateCounter valid only when HasCounter is true. |
| `INSTR.CBUFFEROUTOFBOUND` | Cbuffer access out of bound. |
| `INSTR.CBUFFERCLASSFORCBUFFERHANDLE` | Expect Cbuffer for CBufferLoad handle. |
| `INSTR.FAILTORESLOVETGSMPOINTER` | TGSM pointers must originate from an unambiguous TGSM global variable. |
| `INSTR.EXTRACTVALUE` | ExtractValue should only be used on dxil struct types and cmpxchg. |
| `INSTR.TGSMRACECOND` | Race condition writing to shared memory detected, consider making this write conditional. |
| `INSTR.ATTRIBUTEATVERTEXNOINTERPOLATION` | Attribute %0 must have nointerpolation mode in order to use GetAttributeAtVertex function. |
| `INSTR.CREATEHANDLEIMMRANGEID` | Local resource must map to global resource. |
| `INSTR.SIGNATUREOPERATIONNOTINENTRY` | Dxil operation for input output signature must be in entryPoints. |
| `INSTR.MULTIPLESETMESHOUTPUTCOUNTS` | SetMeshOutputCounts cannot be called multiple times. |
| `INSTR.MISSINGSETMESHOUTPUTCOUNTS` | Missing SetMeshOutputCounts call. |
| `INSTR.NONDOMINATINGSETMESHOUTPUTCOUNTS` | Non-Dominating SetMeshOutputCounts call. |
| `INSTR.MULTIPLEGETMESHPAYLOAD` | GetMeshPayload cannot be called multiple times. |
| `INSTR.NOTONCEDISPATCHMESH` | DispatchMesh must be called exactly once in an Amplification shader. |
| `INSTR.NONDOMINATINGDISPATCHMESH` | Non-Dominating DispatchMesh call. |
| `INSTR.ATOMICOPNONGROUPSHAREDORRECORD` | Non-groupshared or node record destination to atomic operation. |
| `INSTR.ATOMICINTRINNONUAV` | Non-UAV destination to atomic intrinsic. |
| `INSTR.SVCONFLICTINGLAUNCHMODE` | Input system values are compatible with node shader launch mode. |
| `INSTR.ATOMICCONST` | Constant destination to atomic. |
| `INSTR.NODERECORDHANDLEUSEAFTERCOMPLETE` | Invalid use of completed record handle. |
| `INSTR.UNDEFHITOBJECT` | HitObject is undef. |
| `INSTR.PARAMMULTIPLE` | Parameter must be a valid multiple |
| `INSTR.PARAMMINIMUMVALUE` | Parameter must be greater than a minimum value |
| `INSTR.MAYREORDERTHREADUNDEFCOHERENCEHINTPARAM` | Use of undef coherence hint or num coherence hint bits in MaybeReorderThread. |
| `INSTR.REORDERCOHERENTREQUIRESSM69` | reordercoherent requires SM 6.9 or later. |
| `INSTR.LINALGMETADATAMISSING` | %0 matrix must have well-formed metadata. |
| `INSTR.LINALGILLEGALKDIM` | %0 matrix K dimension out of bounds. K=%1 must be >= %2 and <= %3. |
| `INSTR.LINALGILLEGALCOMPONENTTYPE` | Component type '%0' from %1 not allowed in LinAlg Matrix operations. |
| `INSTR.LINALGMATRIXSCOPEMISMATCH` | %0 matrix scope '%1' does not match expected scope %2. |
| `INSTR.LINALGMATRIXSCOPEMISMATCH2` | %0 matrix scope '%1' does not match expected scope %2 or %3. |
| `INSTR.LINALGMATRIXUSEMISMATCH` | %0 matrix use '%1' does not match expected use %2. |
| `INSTR.LINALGMATRIXUSEMISMATCH2` | %0 matrix use '%1' does not match expected use %2 or %3. |
| `INSTR.LINALGMATRIXNOTEXACTMATCH` | %0 matrix '%1' must exactly match %2 matrix '%3'. |
| `INSTR.LINALGMATRIXSCOPEREQLAYOUT2` | %0 matrix with scope '%1' requires layout %2 or %3 for %4. |
| `INSTR.LINALGMATRIXLAYOUTREQSTRIDE` | %0 with layout '%1' requires stride 0. |
| `INSTR.LINALGMATRIXDIMVECTORMISMATCH` | %0 vector size '%1' must match input matrix M dimension '%2' |
| `INSTR.LINALGMATRIXDIMKVECKMISMATCH` | %0 vector size '%1' must be %2 for input matrix with K '%3' and Type '%4' |
| `INSTR.LINALGMATRIXVECELEMENTTYPEMISMATCH` | %0 vector element type '%1' must match %2 vector element type '%3' |
| `INSTR.LINALGMATRIXUNSIGNEDFLOATTYPENOTALLOWED` | Float-like type '%0' must be signed |
| `INSTR.LINALGMATRIXLOADTHREADREQUIRESBAB` | Loading matrix with Thread scope requires ByteAddressBuffer. |
| `INSTR.LINALGMATRIXREQUIRESRWBAB` | %0 requires RWByteAddressBuffer. |
| `INSTR.LINALGMATRIXREQUIRESLAYOUT2` | %0 requires layout %1 or %2. |
| `INSTR.LINALGMATRIX2PARTSMUSTMATCH` | %0 matrix %1 '%2' must match %3 matrix %4 '%5'. |
| `INSTR.LINALGMATRIXSCOPEMUSTMATCH3` | Matrix scope must be the same for all matrices. %0 '%1', %2 '%3', %4 '%5'. |
| `INSTR.LINALGMATRIXSCOPEMUSTMATCH4` | Matrix scope must be the same for all matrices. %0 '%1', %2 '%3', %4 '%5', %6 '%7'. |
| `INSTR.LINALGMATRIXMATRIXKDIMMUSTMATCH` | K dim of A matrix '%0' must match K dim of B matrix '%1'. %2 != %3. |
| `INSTR.LINALGMATRIXMATRIXRESDIMMUSTMATCH` | %0 matrix dimension '%1' must match A.MxB.N '%2'. |
| `INSTR.LINALGMATRIXGSMEMTYPEMUSTMATCH` | Groupshared memory inner type '%0' must match %1 type '%2'. |
| `INSTR.LINALGMATRIXGSMEMMUSTBELARGEENOUGH` | Groupshared memory holds '%0' %1 but must hold at least '%2' %3. |
| `INSTR.LINALGMATRIXVECTORTYPEMUSTMATCH` | %0 vector element type '%1' must match %2 matrix element type '%3'. |
| `INSTR.LINALGMATRIXVECTORTYPEMUSTMATCHPACKED` | %0 vector element type '%1' must be i32 for %2 matrix with non-native element type '%3'. |
| `INSTR.LINALGMATRIXVECELEMCOUNTMISMATCH` | Return vector size '%0' must match size '%1' derived from input vector size and type. |
| `INSTR.LINALGMATRIXBYTEWISEMUSTBEMULTIPLE` | Parameter '%0' in bytes must be a multiple of %1, got %2 (%3 elements * %4 bytes per element). |
| `TYPES.NOVECTOR` | Native vector uses must satisfy the allowed operation, storage and shader model restrictions. |
| `TYPES.DEFINED` | Type must be defined based on DXIL primitives |
| `TYPES.INTWIDTH` | Int type must be of valid width |
| `TYPES.NOMULTIDIM` | Only one dimension allowed for array type. |
| `TYPES.NOPTRTOPTR` | Pointers to pointers, or pointers in structures are not allowed. |
| `TYPES.I8` | i8 uses must satisfy the operation and type restrictions, including the native vector rules in SM6.9. |
| `SM.NAME` | Target shader model name must be known |
| `SM.DXILVERSION` | Target shader model requires specific Dxil Version |
| `SM.PROGRAMVERSION` | Program Version in Dxil Container does not match Dxil Module shader model version |
| `SM.OPCODE` | Opcode must be defined in target shader model |
| `SM.SHADERSTAGE` | Shader stage must be supported by the target shader model |
| `SM.OPERAND` | Operand must be defined in target shader model. |
| `SM.SEMANTIC` | Semantic must be defined in target shader model |
| `SM.NOINTERPMODE` | Interpolation mode must be undefined for VS input/PS output/patch constant. |
| `SM.CONSTANTINTERPMODE` | Interpolation mode must be constant for MS primitive output. |
| `SM.NOPSOUTPUTIDX` | Pixel shader output registers are not indexable. |
| `SM.PSCONSISTENTINTERP` | Interpolation mode for PS input position must be linear_noperspective_centroid or linear_noperspective_sample when outputting oDepthGE or oDepthLE and not running at sample frequency (which is forced by inputting SV_SampleIndex or declaring an input linear_sample or linear_noperspective_sample). |
| `SM.THREADGROUPCHANNELRANGE` | Declared Thread Group %0 size %1 outside valid range [%2..%3]. |
| `SM.MAXTHEADGROUP` | Declared Thread Group Count %0 (`X*Y*Z`) is beyond the valid maximum of %1. |
| `SM.MAXTGSMSIZEONENTRY` | Total Thread Group Shared Memory used by entry must not exceed maximum for shader model. |
| `SM.EXPLICITTGSMSIZEONENTRY` | Total Thread Group Shared Memory used by entry must not exceed limit specified by entry attribute. |
| `SM.TGSMUNSUPPORTED` | Thread Group Shared Memory not supported %0. |
| `SM.WAVESIZEVALUE` | WaveSize value must be a power of 2 in range [4..128] |
| `SM.WAVESIZEALLZEROWHENUNDEFINED` | WaveSize Max and Preferred must be 0 when Min is 0 |
| `SM.WAVESIZEMAXANDPREFERREDZEROWHENNORANGE` | WaveSize Max and Preferred must be 0 to encode min==max |
| `SM.WAVESIZEMAXGREATERTHANMIN` | WaveSize Max must be greater than Min |
| `SM.WAVESIZEPREFERREDINRANGE` | WaveSize Preferred must be within Min..Max range |
| `SM.WAVESIZEONCOMPUTEORNODE` | WaveSize only allowed on compute or node shaders |
| `SM.WAVESIZENEEDSSM66OR67` | WaveSize is valid only for Shader Model 6.6 and 6.7. |
| `SM.WAVESIZERANGENEEDSSM68PLUS` | WaveSize Range is valid only for Shader Model 6.8 and higher. |
| `SM.WAVESIZERANGEEXPECTSTHREEPARAMS` | WaveSize Range tag expects exactly 3 parameters. |
| `SM.WAVESIZEEXPECTSONEPARAM` | WaveSize tag expects exactly 1 parameter. |
| `SM.WAVESIZETAGDUPLICATE` | WaveSize or WaveSizeRange tag may only appear once per entry point. |
| `SM.WAVESIZENEEDSCONSTANTOPERANDS` | WaveSize metadata operands must be constant values. |
| `SM.ROVONLYINPS` | RasterizerOrdered objects are only allowed in 5.0+ pixel shaders. |
| `SM.TESSFACTORFORDOMAIN` | Required TessFactor for domain not found declared anywhere in Patch Constant data. |
| `SM.TESSFACTORSIZEMATCHDOMAIN` | TessFactor rows, columns (%0, %1) invalid for domain %2.  Expected %3 rows and 1 column. |
| `SM.INSIDETESSFACTORSIZEMATCHDOMAIN` | InsideTessFactor rows, columns (%0, %1) invalid for domain %2.  Expected %3 rows and 1 column. |
| `SM.DOMAINLOCATIONIDXOOB` | DomainLocation component index out of bounds for the domain. |
| `SM.HULLPASSTHRUCONTROLPOINTCOUNTMATCH` | For pass thru hull shader, input control point count must match output control point count |
| `SM.OUTPUTCONTROLPOINTSTOTALSCALARS` | Total output control point scalar count must not exceed 3968. |
| `SM.ISOLINEOUTPUTPRIMITIVEMISMATCH` | Hull Shader declared with IsoLine Domain must specify output primitive point or line. Triangle_cw or triangle_ccw output are not compatible with the IsoLine Domain. |
| `SM.TRIOUTPUTPRIMITIVEMISMATCH` | Hull Shader declared with Tri Domain must specify output primitive point, triangle_cw or triangle_ccw. Line output is not compatible with the Tri domain. |
| `SM.VALIDDOMAIN` | Invalid Tessellator Domain specified. Must be isoline, tri or quad. |
| `SM.PATCHCONSTANTONLYFORHSDS` | patch constant signature only valid in HS and DS. |
| `SM.STREAMINDEXRANGE` | Stream index (%0) must be between 0 and %1. |
| `SM.PSOUTPUTSEMANTIC` | Pixel Shader allows output semantics to be SV_Target, SV_Depth, SV_DepthGreaterEqual, SV_DepthLessEqual, SV_Coverage or SV_StencilRef, %0 found. |
| `SM.PSMULTIPLEDEPTHSEMANTIC` | Pixel Shader only allows one type of depth semantic to be declared. |
| `SM.PSTARGETINDEXMATCHESROW` | SV_Target semantic index must match packed row location. |
| `SM.PSTARGETCOL0` | SV_Target packed location must start at column 0. |
| `SM.PSCOVERAGEANDINNERCOVERAGE` | InnerCoverage and Coverage are mutually exclusive. |
| `SM.GSOUTPUTVERTEXCOUNTRANGE` | GS output vertex count must be [0..%0].  %1 specified. |
| `SM.GSINSTANCECOUNTRANGE` | GS instance count must be [1..%0].  %1 specified. |
| `SM.DSINPUTCONTROLPOINTCOUNTRANGE` | DS input control point count must be [0..%0].  %1 specified. |
| `SM.HSINPUTCONTROLPOINTCOUNTRANGE` | HS input control point count must be [0..%0].  %1 specified. |
| `SM.ZEROHSINPUTCONTROLPOINTWITHINPUT` | When HS input control point count is 0, no input signature should exist. |
| `SM.OUTPUTCONTROLPOINTCOUNTRANGE` | output control point count must be [%0..%1].  %2 specified. |
| `SM.GSVALIDINPUTPRIMITIVE` | GS input primitive unrecognized. |
| `SM.GSVALIDOUTPUTPRIMITIVETOPOLOGY` | GS output primitive topology unrecognized. |
| `SM.APPENDANDCONSUMEONSAMEUAV` | BufferUpdateCounter inc and dec on a given UAV (%d) cannot both be in the same shader for shader model less than 5.1. |
| `SM.INVALIDTEXTUREKINDONUAV` | TextureCube[Array] resources are not supported with UAVs. |
| `SM.INVALIDRESOURCEKIND` | Invalid resources kind. |
| `SM.INVALIDRESOURCECOMPTYPE` | Invalid resource return type. |
| `SM.INVALIDSAMPLERFEEDBACKTYPE` | Invalid sampler feedback type. |
| `SM.SAMPLECOUNTONLYON2DMS` | Only Texture2DMS and Texture2DMSArray can have a sample count. |
| `SM.COUNTERONLYONSTRUCTBUF` | BufferUpdateCounter valid only on structured buffers. |
| `SM.GSTOTALOUTPUTVERTEXDATARANGE` | Declared output vertex count (%0) multiplied by the total number of declared scalar components of output data (%1) equals %2.  This value cannot be greater than %3. |
| `SM.MULTISTREAMMUSTBEPOINT` | When multiple GS output streams are used they must be pointlists |
| `SM.COMPLETEPOSITION` | Not all elements of SV_Position were written. |
| `SM.UNDEFINEDOUTPUT` | Not all elements of output %0 were written. |
| `SM.CSNOSIGNATURES` | Compute shaders must not have shader signatures. |
| `SM.CBUFFERTEMPLATETYPEMUSTBESTRUCT` | D3D12 constant/texture buffer template element can only be a struct. |
| `SM.RESOURCERANGEOVERLAP` | Resource ranges must not overlap |
| `SM.CBUFFERSIZE` | CBuffer size must not exceed 65536 bytes |
| `SM.CBUFFEROFFSETOVERLAP` | CBuffer offsets must not overlap |
| `SM.CBUFFERELEMENTOVERFLOW` | CBuffer elements must not overflow |
| `SM.CBUFFERARRAYOFFSETALIGNMENT` | CBuffer array offset must be aligned to 16-bytes |
| `SM.OPCODEININVALIDFUNCTION` | Invalid DXIL opcode usage like StorePatchConstant in patch constant function |
| `SM.VIEWIDNEEDSSLOT` | ViewID requires compatible space in pixel shader input signature |
| `SM.64BITRAWBUFFERLOADSTORE` | i64/f64 rawBufferLoad and rawBufferStore overloads require SM6.3 or later. |
| `SM.RAYSHADERSIGNATURES` | Ray tracing shader '%0' should not have any shader signatures. |
| `SM.RAYSHADERPAYLOADSIZE` | For shader '%0', %1 size is smaller than argument's allocation size. |
| `SM.MESHSHADERMAXVERTEXCOUNT` | MS max vertex output count must be [0..%0].  %1 specified. |
| `SM.MESHSHADERMAXPRIMITIVECOUNT` | MS max primitive output count must be [0..%0].  %1 specified. |
| `SM.MESHSHADERPAYLOADSIZE` | For mesh shader with entry '%0', payload size %1 is greater than maximum size of %2 bytes. |
| `SM.MESHSHADERPAYLOADSIZEDECLARED` | For mesh shader with entry '%0', payload size %1 is greater than declared size of %2 bytes. |
| `SM.MESHSHADEROUTPUTSIZE` | For shader '%0', vertex plus primitive output size is greater than %1. |
| `SM.MESHSHADERINOUTSIZE` | For shader '%0', payload plus output size is greater than %1. |
| `SM.MESHVSIGROWCOUNT` | For shader '%0', vertex output signatures are taking up more than %1 rows. |
| `SM.MESHPSIGROWCOUNT` | For shader '%0', primitive output signatures are taking up more than %1 rows. |
| `SM.MESHTOTALSIGROWCOUNT` | For shader '%0', vertex and primitive output signatures are taking up more than %1 rows. |
| `SM.AMPLIFICATIONSHADERPAYLOADSIZE` | For amplification shader with entry '%0', payload size %1 is greater than maximum size of %2 bytes. |
| `SM.AMPLIFICATIONSHADERPAYLOADSIZEDECLARED` | For amplification shader with entry '%0', payload size %1 is greater than declared size of %2 bytes. |
| `SM.ISSPECIALFLOAT` | 16 bit IsSpecialFloat overloads require Shader Model 6.9 or higher. |
| `FLOW.REDUCIBLE` | Execution flow must be reducible. |
| `FLOW.NORECURSION` | Recursion is not permitted. |
| `FLOW.DEADLOOP` | Loop must have break. |
| `FLOW.FUNCTIONCALL` | Function-call parameter restrictions depend on the target profile and callable function kind. |
| `DECL.DXILNSRESERVED` | The DXIL reserved prefixes must only be used by built-in functions and types |
| `DECL.DXILFNEXTERN` | External function must be a DXIL function |
| `DECL.USEDINTERNAL` | Internal declaration must be used |
| `DECL.NOTUSEDEXTERNAL` | External declaration should not be used |
| `DECL.USEDEXTERNALFUNCTION` | External function must be used |
| `DECL.FNISCALLED` | Functions can only be used by call instructions |
| `DECL.FNFLATTENPARAM` | Function parameters must not use struct types |
| `DECL.FNATTRIBUTE` | Functions should only contain known function attributes |
| `DECL.RESOURCEINFNSIG` | Resources not allowed in function signatures |
| `DECL.RAYQUERYINFNSIG` | Rayquery objects not allowed in function signatures |
| `DECL.ALLOCATERAYQUERYFLAGSARECONST` | RayFlags for AllocateRayQuery must be constant |
| `DECL.ALLOCATERAYQUERY2FLAGSARECONST` | constRayFlags and RayQueryFlags for AllocateRayQuery2 must be constant |
| `DECL.ALLOWOPACITYMICROMAPSEXPECTEDGIVENFORCEOMM2STATE` | When the ForceOMM2State ConstRayFlag is given as an argument to a RayQuery object, AllowOpacityMicromaps is expected as a RayQueryFlag argument |
| `DECL.PAYLOADSTRUCT` | Payload parameter must be struct type |
| `DECL.ATTRSTRUCT` | Attributes parameter must be struct type |
| `DECL.PARAMSTRUCT` | Callable function parameter must be struct type |
| `DECL.EXTRAARGS` | Extra arguments not allowed for shader functions |
| `DECL.SHADERRETURNVOID` | Shader functions must return void |
| `DECL.SHADERMISSINGARG` | payload/params/attributes parameter is required for certain shader types |
| `DECL.MULTIPLENODEINPUTS` | A node shader may not have more than one input record |
| `DECL.NODELAUNCHINPUTTYPE` | Invalid input record type for node launch type |
| `SM.INCOMPATIBLECALLINENTRY` | Features used in internal function calls must be compatible with entry |
| `SM.INCOMPATIBLEOPERATION` | Operations used in entry function must be compatible with shader stage and other properties |
| `SM.INCOMPATIBLESTAGE` | Functions may only use features available in the entry function's stage |
| `SM.INCOMPATIBLESHADERMODEL` | Functions may only use features available in the current shader model |
| `SM.INCOMPATIBLETHREADGROUPDIM` | When derivatives are used in compute-model shaders, the thread group dimensions must be compatible |
| `SM.INCOMPATIBLEDERIVINCOMPUTESHADERMODEL` | Derivatives in compute-model shaders require shader model 6.6 and above |
| `SM.INCOMPATIBLEREQUIRESGROUP` | Functions requiring groupshared memory must be called from shaders with a visible group |
| `SM.INCOMPATIBLEDERIVLAUNCH` | Node shaders only support derivatives in broadcasting and coalescing launch modes |

<a id="modules-and-linking"></a>

## Modules and linking

A DXIL library retains exported functions and linking information, including
resource information and function properties. A library uses the `lib`
shader model declaration. Exported shader functions carry the corresponding
shader kind properties in `dx.entryPoints`.

Shader linking resolves function and resource references and produces DXIL
that satisfies the resulting entry's shader model and validation rules.
D3D12 also consumes libraries through
[state object DXIL library subobjects](state-objects.md#d3d12_dxil_library_desc)
for raytracing and work graphs. Their exports and associations follow the
[state object contract](state-objects.md).

<a id="container-format"></a>

## Container format

DXIL uses the same [shader container format as DXBC](dxbc.md#container).
The `DXIL` part carries the shader program in place of the `SHDR` or `SHEX`
part used for DXBC.

The container consists of a header, an array of part offsets and a sequence of parts.
The container uses little-endian fields and byte-packed structures.
`ContainerSizeInBytes` measures the entire container from its header.
Each part offset is relative to that header and points to a `DxilPartHeader`.

```cpp
#pragma pack(push, 1)
static const size_t DxilContainerHashSize = 16;
struct DxilContainerHash { uint8_t Digest[DxilContainerHashSize]; };
struct DxilContainerVersion { uint16_t Major; uint16_t Minor; };
struct DxilContainerHeader {
  uint32_t HeaderFourCC;
  DxilContainerHash Hash;
  DxilContainerVersion Version;
  uint32_t ContainerSizeInBytes;
  uint32_t PartCount;
  // Followed by uint32_t PartOffset[PartCount].
};
struct DxilPartHeader {
  uint32_t PartFourCC;
  uint32_t PartSize;
  // Followed by uint8_t PartData[PartSize].
};
struct DxilBitcodeHeader {
  uint32_t DxilMagic;
  uint32_t DxilVersion;
  uint32_t BitcodeOffset;
  uint32_t BitcodeSize;
};
struct DxilProgramHeader {
  uint32_t ProgramVersion;
  uint32_t SizeInUint32;
  DxilBitcodeHeader BitcodeHeader;
};
#pragma pack(pop)
```

`HeaderFourCC` is `DXBC`. The container version is 1.0.
`PartSize` counts the part body, excluding its part header.
The `DXIL` part body starts with `DxilProgramHeader`.
`ProgramVersion` contains the shader kind in bits 16–31, major shader model
version in bits 4–7 and minor shader model version in bits 0–3.
`SizeInUint32` counts the program header and payload in four-byte units.
`DxilMagic` identifies `DXIL`. `DxilVersion` stores the DXIL major version
in bits 8–15 and minor version in bits 0–7.
`BitcodeOffset` is measured from the beginning of `DxilBitcodeHeader`.
`BitcodeSize` counts the bitcode bytes.

The program version must agree with `dx.shaderModel`. The DXIL version must
agree with `dx.version`. The container's signatures, feature information and
pipeline validation data must agree with the module.

<a id="container-signatures"></a>

<a id="container-parts"></a>

### Container parts

| FourCC | Part body |
| --- | --- |
| `DXIL` | Program header and LLVM bitcode. |
| `ISG1` | Input signature. |
| `OSG1` | Output signature. |
| `PSG1` | Patch constant or mesh primitive signature. |
| `SFI0` | Shader feature information. |
| `PSV0` | Pipeline state validation data. |
| `RTS0` | Serialized root signature. See [how pipeline state creation selects a root signature](binding.md#pipeline-compatibility). |
| `RDAT` | Library runtime data. |
| `STAT` | Shader statistics/reflection data. |
| `ILDB` | Debug DXIL. |
| `ILDN` | Debug name. |
| `HASH` | Shader hash. |
| `PRIV` | Private data. |
| `SRCI` | Shader source information. |
| `PDBI` | Shader PDB information. |
| `VERS` | Compiler version information. |

Required parts depend on the program kind. A container must not contain
duplicate part types. Every part's offset and size must fit within the
container.

<a id="container-feature-info"></a>

### Shader feature information

```cpp
struct DxilShaderFeatureInfo {
  uint64_t FeatureFlags;
};
```

The `SFI0` part contains `DxilShaderFeatureInfo`.
Its feature mask records shader requirements for the runtime and driver.
It is a different bit assignment from the entry function
[`kDxilShaderFlagsTag` metadata](#shader-properties). Note that DXBC
shaders can contain this part as well and the bits that are valid for
DXBC have the same representation for DXIL.

```cpp
const uint64_t ShaderFeatureInfo_Doubles = 0x0001;
const uint64_t
    ShaderFeatureInfo_ComputeShadersPlusRawAndStructuredBuffersViaShader4X =
        0x0002;
const uint64_t ShaderFeatureInfo_UAVsAtEveryStage = 0x0004;
const uint64_t ShaderFeatureInfo_64UAVs = 0x0008;
const uint64_t ShaderFeatureInfo_MinimumPrecision = 0x0010;
const uint64_t ShaderFeatureInfo_11_1_DoubleExtensions = 0x0020;
const uint64_t ShaderFeatureInfo_11_1_ShaderExtensions = 0x0040;
const uint64_t ShaderFeatureInfo_LEVEL9ComparisonFiltering = 0x0080;
const uint64_t ShaderFeatureInfo_TiledResources = 0x0100;
const uint64_t ShaderFeatureInfo_StencilRef = 0x0200;
const uint64_t ShaderFeatureInfo_InnerCoverage = 0x0400;
const uint64_t ShaderFeatureInfo_TypedUAVLoadAdditionalFormats = 0x0800;
const uint64_t ShaderFeatureInfo_ROVs = 0x1000;
const uint64_t
    ShaderFeatureInfo_ViewportAndRTArrayIndexFromAnyShaderFeedingRasterizer =
        0x2000;
const uint64_t ShaderFeatureInfo_WaveOps = 0x4000;
const uint64_t ShaderFeatureInfo_Int64Ops = 0x8000;
const uint64_t ShaderFeatureInfo_ViewID = 0x10000;
const uint64_t ShaderFeatureInfo_Barycentrics = 0x20000;
const uint64_t ShaderFeatureInfo_NativeLowPrecision = 0x40000;
const uint64_t ShaderFeatureInfo_ShadingRate = 0x80000;
const uint64_t ShaderFeatureInfo_Raytracing_Tier_1_1 = 0x100000;
const uint64_t ShaderFeatureInfo_SamplerFeedback = 0x200000;
const uint64_t ShaderFeatureInfo_AtomicInt64OnTypedResource = 0x400000;
const uint64_t ShaderFeatureInfo_AtomicInt64OnGroupShared = 0x800000;
const uint64_t ShaderFeatureInfo_DerivativesInMeshAndAmpShaders = 0x1000000;
const uint64_t ShaderFeatureInfo_ResourceDescriptorHeapIndexing = 0x2000000;
const uint64_t ShaderFeatureInfo_SamplerDescriptorHeapIndexing = 0x4000000;
const uint64_t ShaderFeatureInfo_AtomicInt64OnHeapResource = 0x10000000;
const uint64_t ShaderFeatureInfo_AdvancedTextureOps = 0x20000000;
const uint64_t ShaderFeatureInfo_WriteableMSAATextures = 0x40000000;
const uint64_t ShaderFeatureInfo_SampleCmpGradientOrBias = 0x80000000;
const uint64_t ShaderFeatureInfo_ExtendedCommandInfo = 0x100000000;
const uint64_t ShaderFeatureInfo_LinearAlgebra = 0x200000000;
```

<a id="container-debug-and-hash"></a>

### Debug names and shader hashes

`ILDN` starts with `DxilShaderDebugName`. `NameLength` excludes the
terminating null. The name is UTF-8. Padding aligns the part body to a
four-byte boundary.

`HASH` contains `DxilShaderHash`. Its flags describe whether source
information contributed to the shader hash. The shader hash is separate
from the container-header digest.

```cpp
struct DxilShaderDebugName {
  uint16_t Flags;      // Reserved, must be set to zero.
  uint16_t NameLength; // Length of the debug name, without null terminator.
  // Followed by NameLength bytes of the UTF-8-encoded name.
  // Followed by a null terminator.
  // Followed by [0-3] zero bytes to align to a 4-byte boundary.
};
```

```cpp
typedef struct DxilShaderHash {
  uint32_t Flags; // DxilShaderHashFlags
  uint8_t Digest[DxilContainerHashSize];
} DxilShaderHash;
```

```cpp
enum class DxilShaderHashFlags : uint32_t {
  None = 0,           // No flags defined.
  IncludesSource = 1, // This flag indicates that the shader hash was computed
                      // taking into account source information (-Zss)
};
```

<a id="representation-references"></a>

## Public representation references

- [DirectX Intermediate Language specification](https://github.com/microsoft/DirectXShaderCompiler/blob/main/docs/DXIL.rst)
- [Intrinsic definitions](https://github.com/microsoft/DirectXShaderCompiler/blob/main/utils/hct/hctdb.py)
- [DXIL representation constants](https://github.com/microsoft/DirectXShaderCompiler/blob/main/include/dxc/DXIL/DxilConstants.h)
- [Metadata representation](https://github.com/microsoft/DirectXShaderCompiler/blob/main/include/dxc/DXIL/DxilMetadataHelper.h)
- [Container representation](https://github.com/microsoft/DirectXShaderCompiler/blob/main/include/dxc/DxilContainer/DxilContainer.h)
- [Linear algebra representation and operations](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0035-linalg-matrix.md#dxil-types)
- [Debugging operations](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0039-debugbreak.md#dxil-lowering)
- [Triangle object positions](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0041-triangle-object-positions.md)
- [Cluster ID operations](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0045-clustered-geometry.md)
- [Group wave queries](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0048-group-wave-index.md)
- [Groupshared allocation limits](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0049-variable-groupshared-memory.md)
