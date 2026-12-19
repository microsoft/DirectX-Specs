<a id="tessellation-chapter"></a>

# Tessellation: hull and domain processing

<a id="tessellation-stage-flow"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:2:modified:revision -->Tessellation subdivides a patch into smaller primitives. The [hull shader](#hull-shader) produces control points and patch constants, including tessellation factors. The [fixed-function tessellator](#fixed-function-tessellator) uses the final factors regardless of shader representation to generate locations and connectivity in the patch domain. The [domain shader](#domain-shader) evaluates the patch at those locations to produce vertices.<!-- d3d12-review-inline:end:tessellation:destination-20261218:2:modified:revision --></ins>

<a id="tessellation"></a>

## Tessellation pipeline

<a id="tessellation-overview"></a>

### Tessellation Introduction

The tessellation model processes a patch at a time, either a quad, tri or "isoline" domain, and does not embody any specific surface representation. It strictly generates domain locations that are fed to a programmable shader ([Domain Shader](#domain-shader)) that is responsible for generating positions and any ancillary shading information (texture coordinates, tangent frames, normals, etc.). The domain locations are water tight across a boundary if identical level of detail is used, otherwise the hardware plays no role in ensuring crack free surfaces. This specification does not cover any specific surface representation, or how to map representations to the given pipeline.

<ins><!-- d3d12-review-inline:begin:tessellation:feature-level-tessellation-availability:0:authored:profile-restructure -->Hull shaders, the tessellator and domain shaders are supported at every graphics feature level.<!-- d3d12-review-inline:end:tessellation:feature-level-tessellation-availability:0:authored:profile-restructure --></ins>

<a id="tessellation-input"></a>

### Input Assembler and Tessellation

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:3:modified:revision -->The [Input Assembler](vertex-processing.md#input-assembly) supports [patch list topologies](vertex-processing.md#patch-topologies) with 1 through 32 vertices per patch.<!-- d3d12-review-inline:end:tessellation:destination-20261218:3:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-11.3:1 -->Indexing and instancing work orthogonally with patches.<!-- d3d12-review-inline:end:tessellation:STAGES-11.3:1 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-11.3:2 -->Incomplete patches are discarded – for example if the vertex count is 32 per patch, and a one-instance draw specifies 63 vertices, one 32 vertex patch will be produced, and the remaining 31 vertices will be discarded.<!-- d3d12-review-inline:end:tessellation:STAGES-11.3:2 --></ins>

<a id="tessellation-enablement"></a>

## Tessellation stage selection

<a id="tessellation-stage-selection"></a>

### Stage presence and topology

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-11.8.1:0 -->The presence of both a Hull Shader and Domain Shader enables tessellation. When a Hull Shader and Domain Shader are selected, the Input Assembler topology is required to be a patch type (otherwise the draw configuration is invalid). If a Hull Shader is selected and no Domain Shader is selected, or vice versa, the pipeline configuration is invalid.<!-- d3d12-review-inline:end:tessellation:STAGES-11.8.1:0 --></ins>

Patches can be used at the Input Assembler without tessellation (no Hull Shader or Domain Shader), as long as the Geometry Shader and/or Stream Output are being used.

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-selection-owner:0:authored:migration-1668c258695257d6-0 -->See [Compatibility and validation](pipeline-state.md#compatibility). [IASetPrimitiveTopology](vertex-processing.md#iasetprimitivetopology) supplies the patch's actual input control point count.<!-- d3d12-review-inline:end:tessellation:STAGES-selection-owner:0:authored:migration-1668c258695257d6-0 --></ins>

<a id="tessellator-state"></a>

### Tessellator State Specified Via Hull Shader Declarations

- <ins><!-- d3d12-review-inline:begin:tessellation:STAGES-11.7.15:0:modified:section-20261117-1 -->[Input Control Point Count](../archive/D3D11_3_FunctionalSpec.htm#inst_DCL_INPUT_CONTROL_POINT_COUNT) (DXBC): {1...32}<!-- d3d12-review-inline:end:tessellation:STAGES-11.7.15:0:modified:section-20261117-1 --></ins> <ins><!-- d3d12-review-inline:begin:tessellation:architecture:0:authored:counts -->See [DXIL control point counts](#dxil-hull-counts).<!-- d3d12-review-inline:end:tessellation:architecture:0:authored:counts --></ins>

- <ins><!-- d3d12-review-inline:begin:tessellation:STAGES-11.7.15:0:modified:section-20261117-2 -->[Output Control Point Count](../archive/D3D11_3_FunctionalSpec.htm#inst_DCL_OUTPUT_CONTROL_POINT_COUNT) (DXBC): {0...32}; DXIL output control point counts are 1 through 32<!-- d3d12-review-inline:end:tessellation:STAGES-11.7.15:0:modified:section-20261117-2 --></ins>

- [Domain](../archive/D3D11_3_FunctionalSpec.htm#inst_DCL_TESSELLATOR_DOMAIN): {tri | quad | isoline}

- [Partitioning](../archive/D3D11_3_FunctionalSpec.htm#inst_DCL_TESSELLATOR_PARTITIONING): {integer | pow2 | fractional_odd | fractional_even}

- [Output Primitive (Topology)](../archive/D3D11_3_FunctionalSpec.htm#inst_DCL_TESSELLATOR_OUTPUT_PRIMITIVE): {point | line | triangle_cw | triangle_ccw} (see [valid topologies by domain](#fixed-function-tessellator)).

- [MaxTessFactor](../archive/D3D11_3_FunctionalSpec.htm#inst_DCL_MAX_TESSFACTOR): {1..64} <ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:40:modified:revision -->See [declared maximum tessellation factor](#maximum-tessellation-factor).<!-- d3d12-review-inline:end:tessellation:destination-20261218:40:modified:revision --></ins>

### Untessellated patch routing

<a id="untessellated-patches-gs"></a>

#### Untessellated patches to the geometry shader

When tessellation is disabled (no Hull Shader and no Domain Shader bound), patches arriving at the Geometry Shader cause the GS to be invoked <ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:4:modified:revision -->once per patch by default (see [geometry shader instancing](geometry-shaders-and-stream-output.md#gs-instancing))<!-- d3d12-review-inline:end:tessellation:destination-20261218:4:modified:revision --></ins>. Each GS invocation sees all the Control Points of the patch as an array of input vertices.

Allowing the GS to be invoked with patches allows it to effectively input non-traditional topologies (beyond points, lines, triangles). E.g. to invoke the GS with a cube as its input primitive, one could send 8 Control Point patches.

The GS does not support output of patches. The output of the GS remains one of: point list, line strips or triangle strips.

<a id="untessellated-patches-so"></a>

#### Untessellated patches to stream output

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-11.8.1.2:0 -->Sending un-tessellated patches to NULL GS + Stream Output is valid. This enables, for example, Control Points that have gone through the Vertex Shader to be streamed out for multi-pass or reuse scenarios. Note, however, it is not possible for Hull Shader outputs to be streamed out (or go into the GS) - the presence of the Hull Shader requires a simultaneous Domain Shader and enables Tessellation – both of which consume Hull Shader output entirely.<!-- d3d12-review-inline:end:tessellation:STAGES-11.8.1.2:0 --></ins>

When un-tessellated patches arrive at Stream Output, each Control Point in the patch appears as a single vertex for Stream Output. This definition is similar to the way NULL GS + Stream Output behaves with traditional primitive topologies such as triangle lists. As with other primitive types, only complete patches get written out; if there is not enough room to store a complete patch, it is discarded.

<a id="untessellated-patches-rasterizer"></a>

#### Untessellated patches and rasterization

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-11.8.1.3:0:modified:proposal-omission -->Routing an untessellated patch directly to active rasterization is an invalid pipeline configuration. If such a patch nevertheless reaches the rasterizer, its behavior is undefined.<!-- d3d12-review-inline:end:tessellation:STAGES-11.8.1.3:0:modified:proposal-omission --></ins>

<a id="hull-shader"></a>

## Hull shader

<a id="hull-invocation"></a>

### Hull Shader Invocation

The Hull Shader operates once per patch, transforming Control Points, computing Patch Constant data and defining Tessellation Factors.

<a id="patch-constant-overview"></a>

### Patch constant computation

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.5.1:0 -->Patch constant computation produces constant data such as [Tessellation Factors](#tessellation-factor-output) (how much the fixed function Tessellator should tessellate), as well as any other Patch Constant data, beyond the patch Control Points, that the application may need in the [Domain Shader](#domain-shader) (the shader that runs once per Tessellator output point).<!-- d3d12-review-inline:end:tessellation:STAGES-10.5.1:0 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.5.1:1 -->Patch constant computation occurs after the Control Point phase is complete, and has read-only access to all of the input and output Control Points. So for example, Control Points could be examined to help calculate [Tessellation Factors](#tessellation-factor-output) for each patch edge.<!-- d3d12-review-inline:end:tessellation:STAGES-10.5.1:1 --></ins>

<a id="dxil-hull-processing"></a>

### DXIL hull shader processing

The hull shader is represented as two functions, related via metadata: (1) control point phase function, which is the entry point of the hull shader, and (2) patch constant phase function.

<ins><!-- d3d12-review-inline:begin:tessellation:DXIL-HS-patch-inputs:0:modified:migration-c2bfcc7f4a8eeac4-0 -->The inputs to both functions are the input control points for an entire patch, and therefore each element may be indexed by row and, in addition, is indexed by vertex.<!-- d3d12-review-inline:end:tessellation:DXIL-HS-patch-inputs:0:modified:migration-c2bfcc7f4a8eeac4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:5:modified:revision -->The control point function logically processes each output control point, identified by `SV_OutputControlPointID`. See [patch constant computation](#patch-constant-overview) and [logical interface capacities](vertex-processing.md#geometry-interface-capacities).<!-- d3d12-review-inline:end:tessellation:destination-20261218:5:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:DXIL-HS-patch-function:0:modified:migration-aeb998f0c4fe43bf-0 -->The patch constant function represents original HLSL computation, and is not separated into fork and join phases, as is the case in DXBC. The driver compiler may perform such separation if this is profitable for the target GPU.<!-- d3d12-review-inline:end:tessellation:DXIL-HS-patch-function:0:modified:migration-aeb998f0c4fe43bf-0 --></ins>

<a id="dxil-hull-data-flow"></a>

#### Signatures and data flow

<ins><!-- d3d12-review-inline:begin:tessellation:DXIL-HS-signatures:0:authored:migration-45f91e01e12df336-0 -->The input signature describes one input control point and is used across the input patch. The output signature describes one output control point. The patch constant signature describes the per-patch data passed to the domain shader, including tessellation factors. See [Compatibility and validation](pipeline-state.md#compatibility).<!-- d3d12-review-inline:end:tessellation:DXIL-HS-signatures:0:authored:migration-45f91e01e12df336-0 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:DXIL-HS-system-values:0:modified:migration-22c813389645dc9b-0 -->`SV_OutputControlPointID` and `SV_PrimitiveID` input elements are system-generated values loaded through DXIL intrinsics, and are not present in the signature at all.  These have a semantic interpretation of `SemanticInterpretationKind::NotInSig`.<!-- d3d12-review-inline:end:tessellation:DXIL-HS-system-values:0:modified:migration-22c813389645dc9b-0 --></ins>

The following table summarizes the <ins><!-- d3d12-review-inline:begin:tessellation:DXIL-HS-table-intro:0:modified:source-8e361002b10db1da-0-0 -->input/output operation roles<!-- d3d12-review-inline:end:tessellation:DXIL-HS-table-intro:0:modified:source-8e361002b10db1da-0-0 --></ins> of hull and domain shaders. CP stands for Control Point, PC - for Patch Constant.

| Operation | Control point function | Patch constant function | Domain shader |
| --- | --- | --- | --- |
| Store Input CP | - | - | - |
| Load Input CP | `LoadInput` | `LoadInput` | - |
| Store Output CP | `StoreOutput` | - | - |
| Load Output CP | - | `LoadOutputControlPoint` | `LoadInput` |
| Store PC | - | `StorePatchConstant` | - |
| Load PC | - | `LoadPatchConstant` <ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:0:authored:revision -->([converted DXBC](#dxil-hull-dxbc-conversion))<!-- d3d12-review-inline:end:tessellation:destination-20261218:0:authored:revision --></ins> | `LoadPatchConstant` |
| Store Output Vertex | - | - | `StoreOutput` |

<a id="dxil-hull-counts"></a>

#### Control point counts

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-profile-counts:0:authored:fragment-prefix -->For DXIL hull shaders, the output control point count is 1 through 32. The <!-- d3d12-review-inline:end:tessellation:STAGES-profile-counts:0:authored:fragment-prefix --></ins><ins><!-- d3d12-review-inline:begin:tessellation:SG1:0:modified:concept -->[cases with zero output control points or no control point phase program](#hull-control-program-presence)<!-- d3d12-review-inline:end:tessellation:SG1:0:modified:concept --></ins><ins><!-- d3d12-review-inline:begin:tessellation:STAGES-profile-counts:0:authored:fragment-middle --> apply only to DXBC hull shaders. DXIL validation permits zero input control point metadata only when the input signature is empty. Input assembler patch topologies always have 1 through 32 control points.<!-- d3d12-review-inline:end:tessellation:STAGES-profile-counts:0:authored:fragment-middle --></ins>

<a id="dxil-hull-properties"></a>

#### Hull shader properties

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:6:modified:revision -->The [DXIL hull shader properties](dxil.md#hull-shader-properties) associate the patch constant function with the hull shader and specify the stage state.<!-- d3d12-review-inline:end:tessellation:destination-20261218:6:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:DXIL-HS-properties:2:authored:maxfactor-route -->See [Tessellator State Specified Via Hull Shader Declarations](#tessellator-state). Declaring the maximum tessellation factor does not by itself enforce it. See [Declared maximum tessellation factor](#maximum-tessellation-factor).<!-- d3d12-review-inline:end:tessellation:DXIL-HS-properties:2:authored:maxfactor-route --></ins>

<a id="dxbc-hull-processing"></a>

### DXBC phase organization

<ins><!-- d3d12-review-inline:begin:tessellation:DXIL-HS-DXBC-organization:0 -->In the DXBC model, the Hull Shader has four phases, all defined together as one program. That is, from the API/DDI point of view, the Hull Shader is a single atomic shader, and its phases are an implementation detail within the Hull Shader program. Implementations can choose to exploit independent work within a Patch by executing work within a single patch in parallel.<!-- d3d12-review-inline:end:tessellation:DXIL-HS-DXBC-organization:0 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:7:modified:revision -->The phases appear in the DXBC intermediate language as standalone shaders, each with individual input and output declarations tailored to what each independent program is doing. The phases draw on a common pool of [control point storage](#hull-control-storage) and [patch constant output registers](#hull-fork-shared-output).<!-- d3d12-review-inline:end:tessellation:destination-20261218:7:modified:revision --></ins>

The Hull Shader phase structure is depicted in the following picture:

<ins><!-- d3d12-review-inline:begin:tessellation:DXIL-HS-DXBC-organization:3 -->![DXBC hull shader logical phases and outputs](images/hull-shader-phases.svg)<!-- d3d12-review-inline:end:tessellation:DXIL-HS-DXBC-organization:3 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.1:0 -->The DXBC Hull Shader instruction set is listed in the [instruction reference](../archive/D3D11_3_FunctionalSpec.htm#HSInstructionSet).<!-- d3d12-review-inline:end:tessellation:STAGES-10.1:0 --></ins>

<a id="hull-state"></a>

### DXBC state declarations

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.3:0 -->This section of the Hull Shader has no executable code. It simply declares some overall characteristics of Hull Shader operation, such as how many control points the HS inputs and outputs (an independent number). The operation of the fixed function Tessellator is also defined here – such as choosing the patch domain, partitioning etc. A tessellation pattern overview is given in [Tessellation pattern](#tessellation-pattern).<!-- d3d12-review-inline:end:tessellation:STAGES-10.3:0 --></ins>

Note that declarations that are typical in shaders, such as input and output register declarations and declarations of input Resources, Constant Buffers, Samplers etc. are part of each individual shader phase below, not part of this HS State declaration section.

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:8:modified:revision -->All hull shader phases share the input resources (`t#`), samplers (`s#`), constant buffers (`cb#`) and immediate constant buffer (`icb`).<!-- d3d12-review-inline:end:tessellation:destination-20261218:8:modified:revision --></ins>

See [Tessellator State](#tessellator-state).

<a id="hull-control-points"></a>

### DXBC control point phase

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.4:0 -->In the Hull Shader’s Control Point phase, a thread is invoked once per patch output control point. An input value [vOutputControlPointID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_OUTPUT_CONTROL_POINT_ID) identifies to each thread which output control point it represents. Each of the threads sees shared input of all the input control points for the patch. The output of each thread is one of the output control points for the patch.<!-- d3d12-review-inline:end:tessellation:STAGES-10.4:0 --></ins>

<a id="hull-control-program-presence"></a>

#### DXBC control point program presence

0 or 1 Control Point Phase program can be present

- If there is no Control Point Phase program:

  - If the declared input control point count matches the declared output control point count, this is like passing through all of the control points

  - If the declared output control point count is 0, the HS does not output any control points, however the fork and join phases in the HS can always read the input control points

  - It is invalid for the output control point count to be more than 0 but not equal to the input control point count.

<a id="hull-control-storage"></a>

#### DXBC control point interface and storage

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:9:modified:revision -->[hs_control_point_phase](../archive/D3D11_3_FunctionalSpec.htm#inst_HS_CONTROL_POINT_PHASE) uses the following input and output registers.<!-- d3d12-review-inline:end:tessellation:destination-20261218:9:modified:revision --></ins>

| Register Type | Count | r/w | Dimension | Indexable by `r#` | Defaults | Requires DCL |
| --- | --- | --- | --- | --- | --- | --- |
| 32-bit Input (`v[vertex][element]`) | `32(element)*32(vert)` | r | 4 | Y | None | Y |
| 32-bit UINT Input [vOutputControlPointID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_OUTPUT_CONTROL_POINT_ID) | 1 | r | 1 | N | None | Y |
| 32-bit UINT Input PrimitiveID (`vPrim`) | 1 | r | 1 | N | n/a | Y |
| **Output Registers:** |  |  |  |  |  |  |
| 32-bit output Vertex Data Element (`o#`) | 32, see [output storage](#hull-cp-output-storage) | w | 4 | Y | None | Y |

<a id="hull-cp-output-storage"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.7:3 -->**Output storage.** Each Hull Shader Control Point Phase output register is up to a 4-vector, of which up to 32 registers can be declared. There are also from 1 to 32 output control points declared, which scales the amount of storage required. Let us refer to the maximum allowable aggregate number of scalars across all Hull Shader Control Point Phase output as `cp_output_max`.<!-- d3d12-review-inline:end:tessellation:STAGES-10.7:3 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.7:4 -->`cp_output_max` = 3968 scalars<!-- d3d12-review-inline:end:tessellation:STAGES-10.7:4 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:10:modified:revision -->This limit happens to be based on a design point for certain hardware of 4096 × 32-bit storage here. The amount for Control Point output is `3968 = 4096 - 128`, which is `32 × 4 × 32 - 4 × 32` (control points × components × elements, less one control point). The subtraction reserves 128 scalars (one control point) worth of space dedicated to the HS Fork and Join phases, as [patch constant output](#hull-fork-shared-output). The choice of reserving 128 scalars for Patch Constants (as opposed to allowing the amount to be simply whatever of the 4096 scalars of storage is unused by output Control Points) accommodates the limits of another particular hardware design. Note the Control Point Phase can declare 32 output control points, but they just can’t be fully 32 elements with 4 components each, since the total storage would be too high.<!-- d3d12-review-inline:end:tessellation:destination-20261218:10:modified:revision --></ins>

<a id="hull-control-system-values"></a>

#### System Generated Values input to the HS Control Point Phase

[InstanceID](vertex-processing.md#instance-id) and [VertexID](vertex-processing.md#vertex-id) can be input as long as the previous Vertex Shader stage outputs them.

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:11:modified:revision -->[PrimitiveID](vertex-processing.md#primitive-id) is a scalar 32-bit integer input for each control point. It identifies the [patch](#tessellated-primitive-id), starting at zero for each draw instance.<!-- d3d12-review-inline:end:tessellation:destination-20261218:11:modified:revision --></ins>

[OutputControlPointID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_OUTPUT_CONTROL_POINT_ID) is a scalar 32-bit integer input for each Control Point identifying which one it is [0..n-1] given n declared output Control Points.

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-hull-system-semantic:0:authored:migration-8947ff8dd2b9b97a-0 -->In the hull shader, the control point invocation identifier is exposed through `SV_OutputControlPointID`.<!-- d3d12-review-inline:end:tessellation:STAGES-hull-system-semantic:0:authored:migration-8947ff8dd2b9b97a-0 --></ins>

<a id="dxbc-patch-constant-phases"></a>

### DXBC patch constant phases

There are two Patch Constant phases:

<a id="hull-fork"></a>

#### DXBC patch constant fork phase

The Patch Constant Fork Phase is a collection of an arbitrary number of independent programs. For the discussion in this section let us call these independent programs mini-shaders.

Each mini-shader produces independent (non-overlapping) parts of the total output Patch Constant data (such as all the different [TessFactors](#tessellation-factor-output)).

An implementation could choose to execute each mini-shader in parallel, since they are independent. Or, in the opposite extreme an implementation could choose to trivially concatenate all the mini-shaders together and run them serially. Such transformations of the mini-shaders are trivial to perform (in a driver’s compiler) given they all share the same inputs and perform non-overlapping writes to a unified output space.

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.5.2:3 -->An implementation could even choose to hoist any amount of the code from the Fork Phase up into the Control Point Phase if that happened to be most efficient. This is allowable because all the parts of a Hull Shader are specified together as if it is one program – how its contents are executed does not matter as long as the output is deterministic and defined observable shader effects are preserved.<!-- d3d12-review-inline:end:tessellation:STAGES-10.5.2:3 --></ins>

The shared inputs to each mini-shader are all of the Control Point Phase’s Input and Output Control Points.

There is no communication of data between mini-shaders, other than the fact that they share Control Point input.

To further enable parallelism within a single mini-shader, any mini-shader can be declared to run in an instanced fashion, given a fixed instance count per patch. During execution, each instance of an instance mini-shader is identified by a [ForkInstanceID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_FORK_INSTANCE_ID) and is responsible for producing a unique output, typically by indexing an array of outputs. So for example, a single mini-shader instanced 4 times could output edge TessFactors for each edge of a quad patch.

<a id="hull-fork-programs"></a>

##### DXBC fork programs

There can be 0 or more Fork Phase programs present in a Hull Shader. Each of them declares its own inputs, but they come from the same pool of input data – the Control Points. Each Fork Phase program declares its own outputs as well, but out of the same output register space as all Fork Phase and Join Phase programs, and the outputs can never overlap.

<a id="hull-fork-interfaces"></a>

##### DXBC fork interface

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:12:modified:revision -->The following input and output registers are visible in the [hs_fork_phase](../archive/D3D11_3_FunctionalSpec.htm#inst_HS_FORK_PHASE) model.<!-- d3d12-review-inline:end:tessellation:destination-20261218:12:modified:revision --></ins>

| Register Type | Count | r/w | Dimension | Indexable by `r#` | Defaults | Requires DCL |
| --- | --- | --- | --- | --- | --- | --- |
| 32-bit Input Control Points (`vicp[vertex][element]`) (pre-Control Point Phase) | 32, see [input declaration subsets](#hull-fork-input-subsets) | r | `4(component)*32(element)*32(vert)` | Y | None | Y |
| 32-bit Output Control Points (`vocp[vertex][element]`) (post-Control Point Phase) | 32, see [input declaration subsets](#hull-fork-input-subsets) | r | `4(component)*32(element)*32(vert)` | Y | None | Y |
| 32-bit UINT Input PrimitiveID (`vPrim`) | 1 | r | 1 | N | n/a | Y |
| 32-bit UINT Input [ForkInstanceID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_FORK_INSTANCE_ID) (`vForkInstanceID`) | 1 | r | 1 | N | n/a | Y |
| **Output Registers:** |  |  |  |  |  |  |
| 32-bit output Patch Constant Data Element (`o#`) | 32, see [shared patch constant output](#hull-fork-shared-output) | w | 4 | Y | None | Y |

<a id="hull-fork-input-subsets"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.8.2:5 -->**Input declaration subsets.** The HS Fork Phase’s Input Control Point register (`vicp`) declarations must be any subset, along the `[element]` axis, of the HS Control Point input (pre-Control Point phase). Similarly the declarations for inputting the Output Control Points (`vocp`) must be any subset, along the `[element]` axis, of the HS Output Control Points (post-Control Point Phase).<!-- d3d12-review-inline:end:tessellation:STAGES-10.8.2:5 --></ins>

Along the `[vertex]` axis, the number of control points to be read for each of the `vicp` and `vocp` must similarly be a subset of the HS Input Control Point count and HS Output Control Point count, respectively. For example, if the vertex axis of the `vocp` registers are declared with n vertices, that makes the Control Point Phase’s Output Control Points `[0..n-1]` available as read only input to the Fork Phase.

<a id="hull-fork-shared-output"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.8.2:8 -->**Shared patch constant output.** The HS Fork and Join phase outputs are a shared set of 32 4-vector registers. The outputs of each Fork/Join phase program cannot overlap with each other. System Interpreted values such as [TessFactors](#tessellation-factor-output) come out of this space.<!-- d3d12-review-inline:end:tessellation:STAGES-10.8.2:8 --></ins>

<a id="hull-fork-declarations"></a>

##### DXBC fork input declarations

The declarations for inputs, outputs, temp registers, resource etc. in an HS Fork Phase program are like any standalone shader. A given HS Fork Phase program need only declare what it needs to read and write. Further, if it does not need to see all Input or Output Control Points, it can declare a subset of the counts for each, by declaring a smaller number on the `[vertex]` array axis than the corresponding number of Control Points actually available.

There is not a way to declare that a sparse set of the Control Points is read. E.g. a shader that needs to read Input Control Points `[0]`, `[3]`, `[11]` and `[15]` would just declare the Input Control Point (`vicp`) register’s `[vertex]` axis size as 16. Note that if references to the Control Points from shader code use static indexing, it will be obvious to drivers exactly what subset of Control Points is actually needed by the program anyway.

<a id="hull-fork-instances"></a>

##### DXBC fork instancing

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.8.4:0 -->Any individual HS Fork Phase program can be declared to execute instanced, with a declaration identifying a fixed instance count from 1 to 0xffffffff. The 128-scalar shared Patch Constant output budget and output non-overlap requirements are not expanded by this instance count. The HS Fork Phase program executes the declared number of times per patch, with each instance identified by its 32-bit UINT input register [vForkInstanceID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_FORK_INSTANCE_ID).<!-- d3d12-review-inline:end:tessellation:STAGES-10.8.4:0 --></ins>

Note that if the role of an instanced Fork Phase program is for each instance to produce a [System Interpreted Value](../archive/D3D11_3_FunctionalSpec.htm#SystemInterpretedValues), say one of the edge [TessFactors](#tessellation-factor-output) for a quad patch per instance, the declarations for each of those outputs would identify the System Interpreted Value being produced, just like any other shader.

<a id="hull-fork-system-values"></a>

##### DXBC fork system values

The HS Fork Phase can input [PrimitiveID](vertex-processing.md#primitive-id) in its own register just like the HS Control Point Phase. The value in this register is the same as what the HS Control Point Phase sees. The other special input register in the HS Fork Phase is [vForkInstanceID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_FORK_INSTANCE_ID), described previously.

The system doesn’t go out of its way to automatically provide other [System Generated Values](../archive/D3D11_3_FunctionalSpec.htm#SystemGeneratedValues) ([VertexID](vertex-processing.md#vertex-id), [InstanceID](vertex-processing.md#instance-id)) to the HS Fork Phase. Values like these are part of the Input Control Points (if they were declared to be there) already, so the HS Fork phase can read VertexID/InstanceID by reading them out of the Input Control Points.

The treatment of [InstanceID](vertex-processing.md#instance-id) does seem strange, in that InstanceID would be the same for all Control Points in a Patch (indeed, unchanging across multiple patches), yet it shows up per-Input Control Point. However, this is consistent with the behavior elsewhere in the pipeline, where the first active stage that can input a System Generated Value (for InstanceID, that is the Vertex Shader) is responsible for passing the value down to the next stage via shader output (rather than the hardware feeding the value down to subsequent stages separately). For the Geometry Shader to see InstanceID, it also shows up in each input vertex there, just like it shows up in each Input Control Point in the Hull Shader.

<a id="hull-join"></a>

#### DXBC patch constant join phase

The final Hull Shader phase is the Patch Constant Join Phase. This phase behaves the same way as the Fork Phase, in that there can be multiple Join programs that are independent of each other. All of them execute after all the Fork Phase programs. An example use for this phase is to derive [TessFactors](#tessellation-factor-output) for the inside of a patch given the edge TessFactors computed in the previous phase.

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.5.3:1 -->The inputs to each Patch Constant Join Phase shader are all the Control Point Phase’s Input and Output Control Points as well as all the Patch Constant Fork Phase’s output.<!-- d3d12-review-inline:end:tessellation:STAGES-10.5.3:1 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.5.3:2 -->The output of each Patch Constant Join Phase shader is a subset of the output Patch Constant data that does not overlap any of the outputs of the shaders from the Patch Constant Fork Phase or other Join Phase shaders.<!-- d3d12-review-inline:end:tessellation:STAGES-10.5.3:2 --></ins>

Similar to the fork phase, to enable parallelism within a join phase mini-shader, any mini-shader can be declared to run in an instanced fashion, given a fixed instance count per patch. During execution, each instance of an instance mini-shader is identified by a [JoinInstanceID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_JOIN_INSTANCE_ID) and is responsible for producing a unique output, typically by indexing an array of outputs. So for example, a single mini-shader instanced 2 times could output inside TessFactors for each inside direction of a quad patch.

<a id="hull-join-programs"></a>

##### DXBC join programs

There can be 0 or more Join Phase programs present in a Hull Shader. Each of them declares its own inputs, but they come from the same pool of input data – the Control Points as well as the Patch Constant outputs of the Fork Phase programs. Each Join Phase program declares its own outputs as well, but out of the same output register space as all Fork Phase and Join Phase programs, and the outputs can never overlap.

<a id="hull-join-interfaces"></a>

##### DXBC join interface

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:13:modified:revision -->The [hs_join_phase](../archive/D3D11_3_FunctionalSpec.htm#inst_HS_JOIN_PHASE) input registers contain input control points (`vicp`), output control points (`vocp`) and the aggregate patch constants from the fork programs (`vpc`). The following table shows the stage inputs and outputs.<!-- d3d12-review-inline:end:tessellation:destination-20261218:13:modified:revision --></ins>

| Register Type | Count | r/w | Dimension | Indexable by `r#` | Defaults | Requires DCL |
| --- | --- | --- | --- | --- | --- | --- |
| 32-bit Input Control Points (`vicp[vertex][element]`) (pre-Control Point Phase) | 32, see [input declaration subsets](#hull-join-input-subsets) | r | `4(component)*32(element)*32(vert)` | Y | None | Y |
| 32-bit Output Control Points (`vocp[vertex][element]`) (post-Control Point Phase) | 32, see [input declaration subsets](#hull-join-input-subsets) | r | `4(component)*32(element)*32(vert)` | Y | None | Y |
| 32-bit Input (`vpc[element]`) (Patch Constant Data) | 32, see [patch constant input](#hull-join-patch-input) | r | 4 | Y | None | Y |
| 32-bit UINT Input PrimitiveID (`vPrim`) | 1 | r | 1 | N | n/a | Y |
| 32-bit UINT Input [JoinInstanceID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_JOIN_INSTANCE_ID) (`vJoinInstanceID`) | 1 | r | 1 | N | n/a | Y |
| **Output Registers:** |  |  |  |  |  |  |
| 32-bit output Patch Constant Data Element (`o#`) | 32, see [shared patch constant output](#hull-join-shared-output) | w | 4 | Y | None | Y |

<a id="hull-join-input-subsets"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:14:modified:revision -->The same [input declaration subset rules](#hull-fork-input-subsets) apply to `vicp` and `vocp` in the join phase.<!-- d3d12-review-inline:end:tessellation:destination-20261218:14:modified:revision --></ins>

<a id="hull-join-shared-output"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:15:modified:revision -->Fork and join programs write non-overlapping parts of the [shared patch constant output](#hull-fork-shared-output).<!-- d3d12-review-inline:end:tessellation:destination-20261218:15:modified:revision --></ins>

<a id="hull-join-patch-input"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:16:modified:revision -->**Patch constant input.** The join phase input `vpc#` registers share the register space of the fork phase output `o#` registers. Join phase `o#` declarations must not overlap any fork phase `o#` output declaration.<!-- d3d12-review-inline:end:tessellation:destination-20261218:16:modified:revision --></ins>

<a id="hull-join-declarations"></a>

##### DXBC join input declarations

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.9.3:0 -->The declarations for inputs, outputs, temp registers, resource etc. in an HS Join Phase program function the same way as [HS Fork Phase declarations](#hull-fork-declarations).<!-- d3d12-review-inline:end:tessellation:STAGES-10.9.3:0 --></ins>

<a id="hull-join-instances"></a>

##### DXBC join instancing

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.9.4:0 -->Any individual HS Join Phase program can be declared to execute instanced, with a declaration identifying a fixed instance count from 1 to 0xffffffff. The 128-scalar shared Patch Constant output budget and output non-overlap requirements are not expanded by this instance count. The HS Join Phase program executes the declared number of times per patch, with each instance identified by its 32-bit UINT input register [vJoinInstanceID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_JOIN_INSTANCE_ID).<!-- d3d12-review-inline:end:tessellation:STAGES-10.9.4:0 --></ins>

Note that if the role of an instanced Join Phase program is for each instance to produce a [System Interpreted Value](../archive/D3D11_3_FunctionalSpec.htm#SystemInterpretedValues), say one of the inside [TessFactors](#tessellation-factor-output) for a quad patch per instance, the declarations for each of those outputs would identify the System Interpreted Value being produced, just like any other shader.

<a id="hull-join-system-values"></a>

##### DXBC join system values

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.9.5:0 -->System Generated Values are dealt with the [same](#hull-fork-system-values) way in the HS Join Phase as the HS Fork Phase. Instead of [vForkInstanceID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_FORK_INSTANCE_ID), in the Join Phase the same thing is called [vJoinInstanceID](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_JOIN_INSTANCE_ID). [PrimitiveID](vertex-processing.md#primitive-id) is available as a standalone input register.<!-- d3d12-review-inline:end:tessellation:STAGES-10.9.5:0 --></ins>

<a id="hull-invocation-termination"></a>

### DXBC invocation termination

Since the Hull Shader has multiple phases, each of which can be instanced (e.g. multiple Control Points in the Control Point phase, or instanced Fork or Join Phases), the `ret*` ([return](../archive/D3D11_3_FunctionalSpec.htm#inst_RET) or [conditional return](../archive/D3D11_3_FunctionalSpec.htm#inst_RET_CONDITION)) shader instruction is defined to end only the current instance of the current phase. So a `ret*` in the Control Point Phase would only finish the current Control Point invocation without affecting the others or other phases. Or a `ret*` in a Fork or Join Phase program would only end that instance of that program without affecting other instances (if it is instanced) or other Fork/Join programs.

<a id="dxil-hull-dxbc-conversion"></a>

### DXBC-to-DXIL conversion

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:25:modified:revision -->DXBC-to-DXIL conversion cannot recover the original patch constant function. Instead, instructions of each fork and join phase are 'wrapped' by a loop that iterates the corresponding number of phase-instance-count iterations. Thus, fork/join instance ID becomes the loop induction variable.<!-- d3d12-review-inline:end:tessellation:destination-20261218:25:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:DXIL-HS-pc-intermediates:0 -->`LoadPatchConstant` in the patch constant function is generated only by DXBC-to-DXIL converter, to access DXBC `vpc` registers. The HLSL compiler produces IR that references LLVM IR values directly.<!-- d3d12-review-inline:end:tessellation:DXIL-HS-pc-intermediates:0 --></ins>

<a id="tessellation-factor-output"></a>

### Tessellation factor output

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:17:modified:revision -->The [hull shader](#hull-shader) outputs up to six tessellation factors (TessFactors) as system-interpreted patch constants. The fixed-function tessellator consumes the final factors, including explicit inside factors for triangle and quad patches rather than scale values.<!-- d3d12-review-inline:end:tessellation:destination-20261218:17:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:18:modified:revision -->HLSL helpers can derive inside factors from edge factors by taking the minimum, maximum or average and optionally applying a scale. They can also adjust low factors to prevent popping and round factors for the partitioning mode. In DXBC the compiler generates this code in the fork phase, the join phase or both.<!-- d3d12-review-inline:end:tessellation:destination-20261218:18:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:19:modified:revision -->For a quad, a one-axis reduction combines all four edge factors into one inside factor for both directions. A two-axis reduction combines the `V == 0` and `V == 1` edges for the **U** direction and the `U == 0` and `U == 1` edges for the **V** direction.<!-- d3d12-review-inline:end:tessellation:destination-20261218:19:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:20:modified:revision -->The generated shader code also outputs intermediate values for the [domain shader](#domain-shader), up to 12 additional values for a quad patch. For example, the ratio of unrounded to rounded factors can be used for blending with pow2 partitioning.<!-- d3d12-review-inline:end:tessellation:destination-20261218:20:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.10.1:5 -->Further information about how Tessellation Factors are interpreted is in [TessFactor Interpretation](#tessellation-factor-interpretation).<!-- d3d12-review-inline:end:tessellation:STAGES-10.10.1:5 --></ins> <ins><!-- d3d12-review-inline:begin:tessellation:architecture:1:authored:views -->For consistent topology across views, see [Tessellation factor selection](vertex-processing.md#geometry-view-tessellation).<!-- d3d12-review-inline:end:tessellation:architecture:1:authored:views --></ins>

<a id="tri-tessellation-factors"></a>

#### Tri Patch TessFactors

**float3 [SV_TessFactor](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_TessFactor)**

The first component provides the TessFactor for the U==0 edge of the patch.

The second component provides the TessFactor for the V==0 edge of the patch.

The third component provides the TessFactor for the W==0 edge of the patch.

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.10.2:4 -->In DXBC, the above hardware/system interpreted values must be declared in the same component of 3 consecutive registers (since indexing is on that axis).<!-- d3d12-review-inline:end:tessellation:STAGES-10.10.2:4 --></ins>

**float [SV_InsideTessFactor](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_InsideTessFactor)**

This determines how much to tessellate the inside of the tri patch.

<a id="quad-tessellation-factors"></a>

#### Quad Patch TessFactors

**float4 [SV_TessFactor](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_TessFactor)**

The first component provides the TessFactor for the U==0 edge of the patch.

The second component provides the TessFactor for the V==0 edge of the patch.

The third component provides the TessFactor for the U==1 edge of the patch.

The fourth component provides the TessFactor for the V==1 edge of the patch.

The ordering of the edges is clockwise, starting from the U==0 edge (visualized as the "left" edge of the patch).

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.10.3:6 -->In DXBC, the above hardware/system interpreted values must be declared in the same component of 4 consecutive registers (since indexing is on that axis).<!-- d3d12-review-inline:end:tessellation:STAGES-10.10.3:6 --></ins>

**float2 [SV_InsideTessFactor](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_InsideTessFactor)**

The first component determines how much to tessellate along the U direction of the inside of the patch.

The second component determines how much to tessellate along the V direction of the inside of the patch.

<a id="isoline-tessellation-factors"></a>

#### Isoline TessFactors

**float2 [SV_TessFactor](../archive/D3D11_3_FunctionalSpec.htm#interpretedvalue_TessFactor)**

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.10.4:1 -->The first component determines the line density (how many tessellated parallel lines to generate in the V direction over the patch area).<!-- d3d12-review-inline:end:tessellation:STAGES-10.10.4:1 --></ins>

The second component determines the line detail (how finely tessellated each of the parallel lines is, in the U direction over the patch area).

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.10.4:3 -->In DXBC, the above hardware/system interpreted values must be declared in the same component of 2 consecutive registers (since indexing is on that axis).<!-- d3d12-review-inline:end:tessellation:STAGES-10.10.4:3 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.10.4:4 -->IsoLines are discussed further in [IsoLines](#isolines).<!-- d3d12-review-inline:end:tessellation:STAGES-10.10.4:4 --></ins>

<a id="patch-constant-storage"></a>

#### DXBC patch constant layout and indexing

The Hull Shader output Patch Constant data appears as 32 vec4 elements. The placement of the Final TessFactors is constrained as described in the previous sections – each grouping of TessFactors must appear in a specific order in the same component of consecutive registers/elements in the Patch Constant Data. E.g. For Quad Patches, the four Final Edge TessFactors in a fixed order make up one grouping, and the two Final Inside TessFactors in a fixed order make up another separate grouping.

Shader indexing of the Patch Constant data across the 32 vec4 elements is restricted, due to the limitations of a particular hardware implementation, as follows:

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:21:modified:revision -->Indexing ranges declared by [`dcl_indexRange minReg, count`](dxbc.md#inst_indexRange) on patch constant registers must not cross the start or end of any group of hardware TessFactors.<!-- d3d12-review-inline:end:tessellation:destination-20261218:21:modified:revision --></ins>

<a id="maximum-tessellation-factor"></a>

#### Declared maximum tessellation factor

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:22:modified:revision -->A DXBC hull shader can optionally declare a single float32 [MaxTessFactor](../archive/D3D11_3_FunctionalSpec.htm#inst_DCL_MAX_TESSFACTOR) in the range [1, 64]. For DXIL, see [hull shader properties](dxil.md#hull-shader-properties).<!-- d3d12-review-inline:end:tessellation:destination-20261218:22:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-10.13:1 -->This MaxTessFactor [declaration](../archive/D3D11_3_FunctionalSpec.htm#inst_DCL_MAX_TESSFACTOR) is useful when the application knows the maximum amount of tessellation it could possibly ask for through the TessFactor values it will output from the Hull Shader. Communicating this knowledge to the device allows it to optionally take advantage and perform better scheduling of resources on the GPU.<!-- d3d12-review-inline:end:tessellation:STAGES-10.13:1 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:23:modified:revision -->When a maximum is declared, the HLSL compiler must generate code to clamp all `SV_TessFactor` and `SV_InsideTessFactor` outputs to that maximum as the last step in their calculation.<!-- d3d12-review-inline:end:tessellation:destination-20261218:23:modified:revision --></ins>

If HLSL fails to enforce the MaxTessFactor when it is declared (by clamping the HS output TessFactors), and a TessFactor larger than MaxTessFactor arrives at the Tessellator, the Tessellator’s behavior is undefined. Hitting this undefined situation is a Microsoft HLSL compiler (or driver compiler) bug, not the fault of the shader author or hardware.

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:24:modified:revision -->The tessellator independently applies the [hardware clamping and rounding rules](#edge-factor-clamping).<!-- d3d12-review-inline:end:tessellation:destination-20261218:24:modified:revision --></ins>

<a id="fixed-function-tessellator"></a>

## Fixed-function tessellator

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:26:modified:revision -->The fixed-function tessellator takes floating point TessFactors and generates two outputs for a triangle, quad or [isoline](#isolines) domain:<!-- d3d12-review-inline:end:tessellation:destination-20261218:26:modified:revision --></ins>

- A set of domain points - UV for isoLine or quad domains and UVW (barycentric) for a tri domain. Each of these domain points is input to its own Domain Shader invocation. Each Domain Shader invocation also sees shared input of all the [Hull Shader](#hull-shader) output data.

- Topology connectivity - fed downstream past the [Domain Shader](#domain-shader). For tri and quad domains, the valid output topologies are points or triangles. For isoLines, the valid output topologies are points or lines.

Note the domains are defined such that for isoLines and quads, the V direction is clockwise from the U direction. For tri domain, UVW are clockwise, in that order.

[Adjacency](vertex-processing.md#adjacency) information is not available when using the tessellator - only independent points, lines or triangles are generated.

<a id="tessellation-factor-interpretation"></a>

### TessFactor Interpretation

The TessFactor (TF) number space roughly corresponds to how many line segments there are on the corresponding edge. This isn’t a precise definition of the number of segments because different tessellation modes snap to different numbers of segments <ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:51:modified:revision -->([integer](#integer-partitioning), [pow2](#pow2-partitioning), [fractional even](#fractional-even) and [fractional odd](#fractional-odd))<!-- d3d12-review-inline:end:tessellation:destination-20261218:51:modified:revision --></ins>.

<a id="tessellation-reference-code"></a>

#### Reference implementation

A more concrete description can be found in the reference fixed function tessellator code, entirely encapsulated in the following C++ files:

[tessellator.hpp](../archive/images/d3d11/tessellator.hpp)

[tessellator.cpp](../archive/images/d3d11/tessellator.cpp)

<a id="declared-factor-clamp"></a>

#### HS MaxTessFactor Declaration

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-11.7.11.1:0 -->This particular clamp on TessFactors is discussed in [Declared maximum tessellation factor](#maximum-tessellation-factor), and is independent of the hardware clamps defined in the rest of this section.<!-- d3d12-review-inline:end:tessellation:STAGES-11.7.11.1:0 --></ins>

<a id="edge-factor-clamping"></a>

#### Hardware Edge TessFactor Range Clamping

The following describes the float32 patch edge TessFactor range that the hardware Tessellator must accept from the Hull Shader.

<a id="tessellation-culling"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:36:modified:revision -->If any edge TessFactor is nonpositive or NaN, the tessellator culls the patch. For isolines this test applies to both line density and line detail. A culled patch produces no domain shader invocations or subsequent pipeline work.<!-- d3d12-review-inline:end:tessellation:destination-20261218:36:modified:revision --></ins>

Otherwise, hardware must clamp each edge input TessFactor to the range specified below.

| Partitioning | Min Edge TessFactor | Max Edge TessFactor | Comments |
| --- | --- | --- | --- |
| Even_Fractional | 2 | 64 |  |
| Odd_Fractional | 1 | 63 |  |
| Integer (Pow2 maps to integer in hardware) | 1 | 64 | After clamping, round result to next integer. |

For IsoLines, the LineDensity Tessfactor (which is how many constant V iso-lines to draw) is clamped by the hardware to [1...64] and rounded to the next integer.

<a id="inside-factor-clamping"></a>

#### Hardware Inside TessFactor Range Clamping

In addition to patch edge TessFactors, hardware will be given inside TessFactors from the Hull Shader. There are two inside TessFactors for quad patches (U and V axes), and one inside TessFactor for tri patches.

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:37:modified:revision -->The tessellator applies the following bounds to the final inside TessFactors from the hull shader:<!-- d3d12-review-inline:end:tessellation:destination-20261218:37:modified:revision --></ins>

```cpp
    // Compute HWInsideTessFactorU/V for quad patch (similar tri patch case has only one axis),
    // given HSOutputInsideTessFactorU/V + 4 edge TessFactors.
    // This is just the fixed function hardware processing, independent of shader pre-conditioning
    // of the TessFactors (which the hardware does not need to know about).
    float lowerBound, upperBound;
    switch(partitioning)
    {
        case integer:
        case pow2: // don’t care about pow2 distinction for validation, just treat as integer
            lowerBound = 1;
            upperBound = 64;
            break;

        case even_fractional:
            lowerBound = 2;
            upperBound = 64;
            break;

        case odd_fractional:
    #define EPSILON 0.0000152587890625 // 2^(-16), min positive fixed point fraction
            if( any TessFactor, edge or inside is greater than (1.0 + EPSILON/2) )
            {
                // If any Tessfactor will be > 1 after rounding during
                // the float to fixed point conversion that happens later
                // then make all inside TessFactors > 1.
                lowerBound = 1.0 + EPSILON;
            }
            else
            {
                lowerBound = 1;
            }
            upperBound = 63;
            break;
    }

    HWInsideTessFactorU = min( upperBound, max( lowerBound, HSOutputInsideTessFactorU ) );
    HWInsideTessFactorV = min( upperBound, max( lowerBound, HSOutputInsideTessFactorV ) );
    // A tri patch only has one insideTessFactor instead of U/V
    // Note the above clamps map NaN to lowerBound based on D3D/IEEE754R min/max rules

    if( integer or pow2 partitioning )
    {
         round HWInsideTessFactorU to next integer (don’t care about pow2 distinction for validation)
         round HWInsideTessFactorV to next integer
         // tri patch only has one insideTessFactor instead of U/V
    }

    // After this, all TessFactors are converted to .16 fixed point using D3D float->fixed
    // conversion rules (incl round-to-nearest-even).  Topology and domain coordinate placement
    // is done based on the fixed point TessFactors.
```

<a id="isolines"></a>
<a id="isoline-pattern"></a>

### IsoLines

The isoLine domain is a specialized form of the quad domain. It is the only domain that can produce tessellated lines. For isoLines, the U direction over a quad domain is the direction tessellated lines are drawn (lines of constant V). There are two [TessFactor](#isoline-tessellation-factors) values:

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:27:modified:revision -->The first is the line density, which is always rounded up to an integer and determines how many U-parallel tessellated line segments to generate across the V direction. The spacing of these line segments across V is uniform, starting at V=0. So if the line density is 1, a single tessellated line is generated from (U=0,V=0) to (U=1,V=0). If the line density is 2, the first tessellated line is generated from (0,0) to (1,0) and the second tessellated line is generated from (0,0.5)-(1,0.5). Notice that no line is ever generated at V=1.<!-- d3d12-review-inline:end:tessellation:destination-20261218:27:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:28:modified:revision -->The second TessFactor is the line detail, determining how much to tessellate each line of constant V. It uses the same [partitioning modes](#tessellation-factor-interpretation) as an edge of a triangle or quad.<!-- d3d12-review-inline:end:tessellation:destination-20261218:28:modified:revision --></ins>

<a id="tessellation-pattern"></a>

### Tessellation pattern

<a id="pattern-overview"></a>

The inside of a triangle/quad patch is a tessellated triangle/square based on a specified InsideTessFactor(s). For a triangle, there is a [single TessFactor](#tri-tessellation-factors) for the inside region of the patch. For a quadrilateral, there are [2 inside TessFactors](#quad-tessellation-factors).

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-11.7.2:2 -->The boundaries of the patch provide transitions between the inside TessFactor(s) and each per-edge TessFactor.<!-- d3d12-review-inline:end:tessellation:STAGES-11.7.2:2 --></ins>

<a id="fractional-partitioning"></a>

#### Fractional Partitioning

- "Fractional" means geometry smoothly transitions as TessFactor increases.

- Since tessellation is symmetric about edges, geometry is always introduced by splitting 2 existing mirrored points across an axis into 4

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:29:modified:revision -->The number of segments along an axis increases by two at a time, starting at one for fractional odd partitioning or two for fractional even partitioning.<!-- d3d12-review-inline:end:tessellation:destination-20261218:29:modified:revision --></ins>

<a id="fractional-odd"></a>

#### Fractional Odd Partitioning

For fractional odd partitioning, TessFactor range is [1 ... 63]. Odd TessFactors produce uniform partitioning of the space. Other TessFactors in the range produce a segment count that is the next odd TessFactor higher, transitioning the point locations based on the distance between the nearest lower odd TessFactor and nearest greater odd TessFactor (3.1 → 5). <ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:30:modified:revision -->With all factors at one, the patch has the minimum amount of geometry short of culling.<!-- d3d12-review-inline:end:tessellation:destination-20261218:30:modified:revision --></ins>

<a id="fractional-even"></a>

#### Fractional Even Partitioning

For fractional even tessellation, TessFactor range is [2 ... 64]. Even TessFactors produce uniform partitioning of the space. Other TessFactors in the range produce a segment count that is the next even TessFactor higher, transitioning the point locations based on the distance between the nearest lower even TessFactor and nearest greater even TessFactor.

<a id="splitting-edge-vertices"></a>

#### Splitting Vertices on an Edge

- For even or odd partitioning, vertex splits always at mirrored pair of inside vertices

  - Never split at patch corners

  - Avoids degenerate transition area between neighboring patches

- Exception: fractional odd partitioning at Tessellation Factor 1 only has 2 vertices per side – the corners

  - No choice but to split the edges

<a id="ruler-function"></a>

#### Which Vertices to Split

- Since vertices are symmetric about center of an edge, only need to consider **one half**

- Let us define an "epoch" in the TessFactor number space as: Any TessFactor with a power of 2 number of vertices on **one half** of the domain (excluding corners)

- Starting at an epoch, split each vertex at that epoch one at a time from outside to inside as the TF increases, until the next epoch arrives

- This is dubbed the "Ruler Function"

##### Why split like this?

- Could have always split from the center

  - Xbox 360 tessellator does fractional even partitioning, always splitting vertices at center of an edge

- Choice of splitting algorithm affects triangulation of transition between edge TF and inside TF

- Ruler Function evenly distributes triangle edge directions connecting areas with different TessFactors

  - As opposed to having them always point towards the center of the span (yielding more extreme aspect ratios)

  - "ruler function" is a reference to the size of the tick marks on a ruler – coarser divisions have longer ticks. You enumerate the longer ticks first, then the next size smaller tick (including the larger ones) and so on indefinitely.

- Note with even partitioning, the middle point is a valid candidate in the half-TF space.

<a id="triangulation"></a>

#### Triangulation

- Tri and Quad Domains are tiled with quads, each made of 2 triangles

- Which way do the quad diagonals go?

  - Quads closer to one of the patch corners than the others have diagonal pointing towards that corner

- For fractional odd:

  - If quad is between 2 corners, diagonal is the direction a counter-clockwise spiral radiating out from center of patch would cross the quad

  - Center of a quad patch is a Z: The diagonal of the Z is oriented such that the top edge of the patch is V==0 and the left edge of the patch is U==0.

  - Center of tri patch is a lone triangle

- This is as rotationally symmetric as possible

<a id="tessellation-transitions"></a>

#### Transitions

- How can each edge and the inside of a patch all have different Tessellation Factors from each other?

- For a quad, imagine a picture with a frame

  - Each side of the frame is a trapezoid

- The "picture" is tessellated regularly

  - Using two inside TessFactors, one for each of U and V axes

  - Can also just set these inside TessFactors equally to get uniform interior tessellation

- Each of the "frame" sides is a row of triangles stitching the TessFactor on the outside edge to the inside TF

- A tri patch is just a picture+frame with only 3 sides

  - single inside TessFactor

<a id="frame-side-triangulation"></a>

#### Triangulating Picture Frame Sides

- Each trapezoid shaped picture frame side has:

  - an outside edge TessFactor

  - an inside edge TessFactor

    - where one segment on each end of the inside is not needed since the neighboring picture frame is there - thus trapezoid shape

- Each vertex on the edge with the larger TessFactor connects to its "parent" vertex on the edge with the smaller TF, given the "ruler function" split history

- This defines a row of quads

  - Plus a triangle at each end, making a trapezoid

  - The quads are triangulated using previous diagonal rules

#### Example: mapping vertices to texels

- In TF Transition areas (picture frame), one could map vertices to different densities of texture map texels (such as different mipmaps) for each side

- Over a region with a fixed TessFactor, mapping vertices to texels is easy for quad domain

- For tri domain:

  - Consider dividing the domain into 3 regions bounded by lines from the center to the corners

  - Or 6 regions, above 3 split down middle of edges

- These regions have regular tessellation so the U/V/W domain can be remapped as desired

#### Example: triangle and quad density

- Consider a square quad patch with side lengths of 1, so area is 1 unit square

- Suppose this is adjacent to an equilateral tri patch, so area is 0.433

- Given equal TF, a tri patch produces significantly higher triangle/point density than quad patch

  - Note this is true even with no tessellation, e.g. TF==1

- Scaling insideTFs by (empirically) around 0.74 vs edges on tri patches will make their triangle and point density roughly match quad patches, across the TF range (except at very low TF where nothing can be done)

- The adjustment would be different for different aspect ratios

<a id="integer-partitioning"></a>

#### Integer Partitioning

For integer partitioning, TessFactor range is [1 ... 64] (fractions rounded up). The parity (even/odd) of each edge and inside TessFactor after rounding determines how that area is tessellated: an odd integer TessFactor matches odd fractional tessellation at the same TessFactor. Similarly, an even integer TessFactor matches even fractional tessellation at the same TessFactor.

- Rest of tessellation behavior same as fractional

  - Including picture frame, allowing transitions

- Each edge and inside TF can independently be even or odd

  - Thus smaller jumps in vert/tri count vs fractional

  - But vertex positions obviously don’t move smoothly

<a id="pow2-partitioning"></a>

#### Pow2 Partitioning

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:31:modified:revision -->For pow2 partitioning, the application or HLSL compiler rounds factors in the range [1, 64] up to a power of two: 1, 2, 4, 8, 16, 32 or 64. Hardware processes the resulting factors as integers. [Isoline density](#isolines) always uses integer partitioning.<!-- d3d12-review-inline:end:tessellation:destination-20261218:31:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:32:modified:revision -->For example, the [reference helper](#tessellation-reference-code) computes the average for a quad’s inside factor from the edge factors before power-of-two rounding. Averaging the rounded edge factors can give a different result.<!-- d3d12-review-inline:end:tessellation:destination-20261218:32:modified:revision --></ins>

##### Example: displacement mapping

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:33:modified:revision -->To reduce vertex swimming and popping as edge factors increase, this example uses pow2 partitioning with maximum reduction and no downscaling to determine a single inside factor.<!-- d3d12-review-inline:end:tessellation:destination-20261218:33:modified:revision --></ins>

- For quads, choosing a single inside TessFactor instead of 2 ensures that points on patch inside always show up bisecting an edge, and once they show up they don’t move. This property always holds for tri patches, which only support a single inside TessFactor.

- Water-tight dampening of displacement can be done on edges and corners of patch by not looking anywhere else on the patch or the neighboring patches

- Transition "picture frame" can unfortunately have triangle diagonals flipping as TessFactors change, so appropriate dampening of displacements is needed to hide diagonal flips

- Using "max" reduction for inside TF means inside TF >= edge TFs, and there are always enough vertices on the patch inside to smoothly connect to whatever choice of displacement was made on the edges

- Not trivial shader code to be totally pop-free

  - The type of underlying surface formulation (before displacement) could make task harder/impossible

  - Could take shortcuts and live with some popping

- Could also do this smooth geomorphing with integer partitioning, using the U/V domain coordinate in the Domain Shader to identify the current point. Then completely redistribute the points ignoring where the U/V domain coordinate said each point would be on the domain, instead lumping points at pow2 divisions. With a non-pow2 TessFactor, just start filling in points using spacing for the next power of 2, filling in the gaps between the existing points that are partitioned by the previous powers of 2. This could potentially give smoother geometry increases versus complete pow2 jumps.

<a id="tessellation-ordering"></a>

### Primitive Ordering

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:34:modified:revision -->The order that points/lines/triangles and their vertices are produced must be invariant between similar tessellator invocations on the same device, but no explicit order is prescribed. A strict requirement is that all geometry for a given patch flows down the pipeline before any geometry for subsequent patches.<!-- d3d12-review-inline:end:tessellation:destination-20261218:34:modified:revision --></ins>

Suppose the rasterizer is the next active stage in the pipeline after tessellation, and there are vertex attributes that are declared in the Pixel Shader with constant interpolation. The leading vertex, used to provide the constant attribute for any individual line or triangle, can be any of the vertices in the line or triangle (albeit repeatable for a given patch and tessellator configuration on a device).

<a id="tessellated-primitive-id"></a>

### Tessellator PrimitiveID

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:35:modified:revision -->When a patch topology is used, [PrimitiveID](vertex-processing.md#primitive-id) identifies which patch in the `Draw*` call is being processed, starting from the Hull Shader onward. Even though tessellation may produce multiple points/lines/triangles, for a given patch, all of the primitives generated for it have the same PrimitiveID.<!-- d3d12-review-inline:end:tessellation:destination-20261218:35:modified:revision --></ins>

<a id="tessellation-watertightness"></a>

### Tessellation Parameterization and Watertightness

A shared edge has to generate identical domain locations for crack free tessellation to be possible. Domain Shader authors are responsible for achieving this, given some guarantees from the hardware. First, hardware tessellation on any given edge must always produce a distribution of domain points symmetric about the edge based on the TessFactor for that edge alone. Second, the parameterization of each domain point (U/V for quad or U/V/W for tri) must produce “clean” values in the space [0.0 ... 1.0]. “Clean” means that given a domain point on one side of the edge, with the parameter for that edge (say it is U) in [0 ... 0.5], the mirrored domain point produced on the other side, call it U' in [0.5 ... 1.0] will have a complement satisfying (1-U') == U exactly.

Even if a neighboring patch sharing an edge happens to produce a complementary parameterization (U moving in the other direction, and/or U/V swapped), both side’s parameterization for each shared edge domain point will be equivalent because they are clean.

Having clean parameterization means that DS authors can write domain point evaluation algorithms with a carefully constructed order of operations that is guaranteed to produce the same result even if the control points for the patch are traversed in reverse order and/or with the parameter space complemented.

<a id="tessellation-precision"></a>

### Tessellation Precision

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:38:modified:revision -->After [edge](#edge-factor-clamping) and [inside](#inside-factor-clamping) clamping and any required integer rounding, the tessellator converts the factors to fixed point with 16 fractional bits, rounding to nearest even.<!-- d3d12-review-inline:end:tessellation:destination-20261218:38:modified:revision --></ins> Once the final TessFactors have been converted to fixed point, all remaining tessellator arithmetic (computing domain locations), is performed using fixed point arithmetic with 16 bits of fraction. The last step in domain point coordinate calculation is to convert the coordinates back to float32 for input to the Domain Shader.

The fact that output U/V/W [domain coordinates](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_DOMAIN) have been quantized to 16 bit fixed point means there is a uniform spacing of representable values across the [0...1] range. This uniform spacing facilitates the symmetry and watertightness issues discussed above.

Due to the fixed point arithmetic involved, it is possible for the tessellator to produce degenerate lines or triangles, where each vertex has identical domain coordinates. <ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:39:modified:revision -->For rasterization, see [degenerate primitives](rasterization.md#degenerate-primitives), [line modes](rasterization.md#line-mode-selection) for lines and [conservative rasterization](rasterization.md#conservative) for triangles.<!-- d3d12-review-inline:end:tessellation:destination-20261218:39:modified:revision --></ins> If the Geometry Shader and/or Stream Output are enabled, the degenerate primitives will appear, and it is the application’s responsibility to be robust to this. For example, Geometry Shader code could check for and discard degenerates if that turns out to be the only way to avoid the algorithm being used from falling over on the degenerate input.

If the Tessellator’s output primitive is points (as opposed to triangles or lines), this scenario requires only unique points within a patch to be generated. <ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:52:modified:revision -->As tessellation factors decrease, points on the threshold of merging may appear as duplicate points with identical domain coordinates, depending on the implementation.<!-- d3d12-review-inline:end:tessellation:destination-20261218:52:modified:revision --></ins>

<a id="domain-shader"></a>

## Domain shader

<a id="domain-inputs"></a>
<a id="domain-invocation"></a>

### Domain shader invocation and inputs

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:41:modified:revision -->The domain shader evaluates the patch once for each 2D or 3D [domain location](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_DOMAIN) generated by the [tessellator](#fixed-function-tessellator) and produces a vertex. Each invocation can read all control points and patch constants output by the [hull shader](#hull-shader).<!-- d3d12-review-inline:end:tessellation:destination-20261218:41:modified:revision --></ins>

<a id="domain-system-values"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-stage-semantics:0:authored:migration-e61f3a8db17cb7ff-0 -->In the domain shader, tessellator domain coordinates are exposed through `SV_DomainLocation`, and patch identity through `SV_PrimitiveID`.<!-- d3d12-review-inline:end:tessellation:STAGES-stage-semantics:0:authored:migration-e61f3a8db17cb7ff-0 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-12.2.3:0 -->[InstanceID](vertex-processing.md#instance-id) and [VertexID](vertex-processing.md#vertex-id) can be input as long as the Hull Shader outputs these values (per-Control Point).<!-- d3d12-review-inline:end:tessellation:STAGES-12.2.3:0 --></ins>

### DXIL domain shader processing

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:42:authored:revision -->The [domain shader properties](dxil.md#domain-shader-properties) specify the domain and input control point count. See [pipeline compatibility](pipeline-state.md#compatibility) for matching these properties and the control point and patch constant interfaces to the hull shader.<!-- d3d12-review-inline:end:tessellation:destination-20261218:42:authored:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:43:authored:revision -->The domain shader reads control point data (`DSCPIn`) with `LoadInput`, using a vertex index, and patch constants (`DSIn`) with `LoadPatchConstant`. It writes vertex data (`DSOut`) with `StoreOutput`. See [DXIL signatures](dxil.md#signatures) and [hull and domain shader operations](#dxil-hull-data-flow).<!-- d3d12-review-inline:end:tessellation:destination-20261218:43:authored:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:44:authored:revision -->The `DomainLocation` and `PrimitiveID` intrinsics provide `SV_DomainLocation` and `SV_PrimitiveID`, respectively. These system-generated values are not signature elements.<!-- d3d12-review-inline:end:tessellation:destination-20261218:44:authored:revision --></ins>

<a id="domain-logical-interfaces"></a>

### DXBC domain stage interface

<ins><!-- d3d12-review-inline:begin:tessellation:STAGES-12.1:0 -->The DXBC Domain Shader instruction set is listed in the [instruction reference](../archive/D3D11_3_FunctionalSpec.htm#DSInstructionSet).<!-- d3d12-review-inline:end:tessellation:STAGES-12.1:0 --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:45:modified:revision -->The `ds_5_0` model has the following input and output registers.<!-- d3d12-review-inline:end:tessellation:destination-20261218:45:modified:revision --></ins>

| Register Type | Count | r/w | Dimension | Indexable by `r#` | Defaults | Requires DCL |
| --- | --- | --- | --- | --- | --- | --- |
| 32-bit Input Control Points (`vcp[vertex][element]`) | 32, see [control point and patch constant inputs](#domain-cp-pc-inputs) | r | `4(component)*32(element)*32(vert)` | Y | None | Y |
| 32-bit Input Patch Constants (<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:1:modified:revision -->`vpc[element]`<!-- d3d12-review-inline:end:tessellation:destination-20261218:1:modified:revision --></ins>) | 32, see [control point and patch constant inputs](#domain-cp-pc-inputs) | r | 4 | Y | None | Y |
| 32-bit input location in domain ([vDomain](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_DOMAIN).xy, [vDomain](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_DOMAIN).xyz) | 1 | r | 3 | N | n/a | Y |
| 32-bit UINT Input PrimitiveID (`vPrim`) | 1 | r | 1 | N | n/a | Y |
| **Output Registers:** |  |  |  |  |  |  |
| 32-bit output Vertex Data Element (`o#`) | 32 | w | 4 | Y | None | Y |

<a id="domain-cp-pc-inputs"></a>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:46:modified:revision -->**Control point and patch constant inputs.** The domain shader sees the hull shader’s output control points in `vcp` registers and patch constants in `vpc` registers.<!-- d3d12-review-inline:end:tessellation:destination-20261218:46:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:tessellation:destination-20261218:47:modified:revision -->To read [tessellation factors](#tessellation-factor-output), the domain shader must match the hull shader’s declarations, such as `SV_TessFactor`, on the corresponding `vpc` inputs.<!-- d3d12-review-inline:end:tessellation:destination-20261218:47:modified:revision --></ins>

#### DXBC domain location

The domain location is a System Generated Value, appearing in its own input register ([vDomain](../archive/D3D11_3_FunctionalSpec.htm#generatedvalue_DOMAIN)).

<a id="programmable-geometry-driver"></a>
<a id="driver-responsibilities"></a>

## Hull and domain shader creation DDIs

<ins><!-- d3d12-review-inline:begin:tessellation:PC-stage-creation-owner:0:authored:driver-route -->See [driver shader objects](pipeline-state.md#driver-shader-objects) and [device slots](pipeline-state.md#driver-object-slots).<!-- d3d12-review-inline:end:tessellation:PC-stage-creation-owner:0:authored:driver-route --></ins>
