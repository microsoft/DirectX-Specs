<a id="dxbc"></a>

# DXBC reference

This appendix describes the tokenized shader representation and instruction set for Shader Models 4.0, 4.1, 5.0 and 5.1. Instruction availability, shader profiles and device feature support are separate conditions.

Common contracts:

- [Program organization, values and constants](common-shader-internals.md#program-model).
- [Numeric representation and arithmetic](numeric-and-data-rules.md#numeric-3-1).
- [Resource binding and root signatures](binding.md#root-signatures).
- [Texture loads](common-shader-internals.md#texture-loads), [sampling](common-shader-internals.md#sampler-model), [comparison sampling](common-shader-internals.md#comparison-sampling) and [gathers](common-shader-internals.md#gather).
- [Vertex processing](vertex-processing.md), [tessellation](tessellation.md), [geometry shaders](geometry-shaders-and-stream-output.md#geometry-shader), [pixel shaders](pixel-shaders.md) and [compute](compute.md).

<a id="profile-stage-availability"></a>

## Profiles and availability

| Shader model | Profiles |
|---|---|
| 4.0 | `vs_4_0`, `gs_4_0`, `ps_4_0`, `cs_4_0` |
| 4.1 | `vs_4_1`, `gs_4_1`, `ps_4_1`, `cs_4_1` |
| 5.0 | `vs_5_0`, `hs_5_0`, `ds_5_0`, `gs_5_0`, `ps_5_0`, `cs_5_0` |
| 5.1 | `vs_5_1`, `hs_5_1`, `ds_5_1`, `gs_5_1`, `ps_5_1`, `cs_5_1` |

The `cs_4_0` and `cs_4_1` entries identify historical D3D11 downlevel compute profiles. D3D12 [compute execution](compute.md#stage-model) uses `cs_5_0` or later. The instruction index identifies the version family in which each opcode was introduced. SM5.0 feature additions also include capability-dependent double-precision extensions, minimum precision, mapping status and per-sample LOD clamps. Those extensions do not have a new major/minor shader version.

SM5.1 uses the SM5.0 resource and element types with range declarations and register spaces. D3D12 devices support at least SM5.1. [Shader model discovery](devices-and-capabilities.md#shader-model-negotiation) and the individual feature queries specify device support. Historical profiles and encoded linkage constructs in this reference do not define additional D3D12 pipeline stages.

<a id="version-differences"></a>

### Version differences

| Version | Instruction or representation difference |
|---|---|
| SM4.0 | Base vertex, geometry and pixel instruction encodings. Shift instructions use one scalar shift count for all components. |
| SM4.1 | Adds `lod`, `gather4`, `samplepos` and `sampleinfo` opcodes. Adds sample-frequency interpolation and output coverage. Resource declarations can leave the multisample count unspecified. `gather4` selects the red component. |
| SM5.0 | Adds hull and domain profiles, the full compute instruction model, hull phases, multiple geometry streams, UAV/TGSM access and atomics, double precision, bitfield operations and explicit fine/coarse derivatives. Shift counts are per-component. `gather4` can select any single texture component. |
| SM5.0 extensions | Global flags and feature flags identify minimum precision, extended double operations, `msad` and mapping-status/clamp operations without changing the program version. |
| SM5.1 | Resource ranges use literal range IDs, lower/upper bounds and register spaces. Instruction resource operands use an absolute register index. The extended operand modifier can mark a non-uniform index. |

<a id="historical-interface-linkage"></a>

### Historical interface linkage

D3D12 shaders do not support `dcl_function_body`, `dcl_function_table`, `dcl_interface`, `fcall`, or the `this` operand. Their encodings and instruction definitions are retained here as historical SM5 format information.

<a id="container"></a>

## Container

A shader container begins with the four bytes `DXBC`. Its header contains a 16-byte digest, a pair of 16-bit container version fields, the total container size in bytes and the part count. The header is followed by one 32-bit byte offset per part, relative to the beginning of the container. Each part begins with a four-character kind and a 32-bit payload size in bytes.

The tokenized shader program is carried by a `SHDR` or `SHEX` part. Its first two DWORDs are the program version and program length. The container version, program shader model and optional shader feature flags describe different properties.

| Part | Payload |
|---|---|
| `SHDR`, `SHEX` | Tokenized shader program |
| `ISGN`, `ISG1` | Input signature |
| `OSGN`, `OSG5`, `OSG1` | Output signature, including stream and minimum-precision variants |
| `PCSG`, `PSG1` | Patch constant signature |
| `SFI0` | 64-bit shader feature flags |
| `RDEF` | Resource and constant buffer reflection |
| `STAT` | Shader statistics |
| `RTS0` | [Serialized root signature](binding.md#root-signature-serialized-retrieval) |

[Shader input/output linkage](common-shader-internals.md#archive-7-7) defines how producer and consumer signatures match.

<a id="shader-feature-flags"></a>

### Shader feature flags

```cpp
#define D3D_SHADER_REQUIRES_DOUBLES 0x00000001
#define D3D_SHADER_REQUIRES_EARLY_DEPTH_STENCIL 0x00000002
#define D3D_SHADER_REQUIRES_UAVS_AT_EVERY_STAGE 0x00000004
#define D3D_SHADER_REQUIRES_64_UAVS 0x00000008
#define D3D_SHADER_REQUIRES_MINIMUM_PRECISION 0x00000010
#define D3D_SHADER_REQUIRES_11_1_DOUBLE_EXTENSIONS 0x00000020
#define D3D_SHADER_REQUIRES_11_1_SHADER_EXTENSIONS 0x00000040
#define D3D_SHADER_REQUIRES_TILED_RESOURCES 0x00000100
#define D3D_SHADER_REQUIRES_STENCIL_REF 0x00000200
#define D3D_SHADER_REQUIRES_INNER_COVERAGE 0x00000400
#define D3D_SHADER_REQUIRES_TYPED_UAV_LOAD_ADDITIONAL_FORMATS 0x00000800
#define D3D_SHADER_REQUIRES_ROVS 0x00001000
#define D3D_SHADER_REQUIRES_VIEWPORT_AND_RT_ARRAY_INDEX_FROM_ANY_SHADER_FEEDING_RASTERIZER 0x00002000
```

`SFI0` records shader feature use separately from the tokenized program version. The flags above apply to DXBC shaders. Their D3D12 requirements are:

| Flag | D3D12 requirement |
|---|---|
| `D3D_SHADER_REQUIRES_DOUBLES`, `D3D_SHADER_REQUIRES_11_1_DOUBLE_EXTENSIONS` | [Double-precision operations](numeric-and-data-rules.md#numeric-3-1-4) require `OPTIONS.DoublePrecisionFloatShaderOps`. The supported operation set includes the double-precision extensions. |
| `D3D_SHADER_REQUIRES_EARLY_DEPTH_STENCIL` | Uses [forced early depth/stencil tests and updates](pixel-shaders.md#early-depth-stencil). |
| `D3D_SHADER_REQUIRES_UAVS_AT_EVERY_STAGE`, `D3D_SHADER_REQUIRES_64_UAVS` | UAV bindings follow [shader visibility](binding.md#shader-visibility) and [resource binding tier limits](binding.md#binding-capabilities). |
| `D3D_SHADER_REQUIRES_MINIMUM_PRECISION` | [Minimum-precision execution](common-shader-internals.md#minimum-precision) permits higher precision. `OPTIONS.MinPrecisionSupport` reports the supported minimum-precision levels. |
| `D3D_SHADER_REQUIRES_11_1_SHADER_EXTENSIONS` | Uses the [`msad` instruction](#inst_MSAD), supported in D3D12. |
| `D3D_SHADER_REQUIRES_TILED_RESOURCES` | [Mapping-status returns and per-sample LOD clamps](common-shader-internals.md#mapping-feedback) require Tiled Resources Tier 2 or higher. |
| `D3D_SHADER_REQUIRES_STENCIL_REF` | [Pixel shader stencil-reference output](pixel-shaders.md#stencil-reference) requires `OPTIONS.PSSpecifiedStencilRefSupported`. |
| `D3D_SHADER_REQUIRES_INNER_COVERAGE` | [Inner coverage](rasterization.md#conservative-innercoverage) requires Conservative Rasterization Tier 3. |
| `D3D_SHADER_REQUIRES_TYPED_UAV_LOAD_ADDITIONAL_FORMATS` | [Additional typed UAV load formats](formats.md#typed-uav-loads) follow `OPTIONS.TypedUAVLoadAdditionalFormats` and per-format support requirements. |
| `D3D_SHADER_REQUIRES_ROVS` | [Rasterizer ordered views](pixel-shaders.md#rovs) require `OPTIONS.ROVsSupported`. |
| `D3D_SHADER_REQUIRES_VIEWPORT_AND_RT_ARRAY_INDEX_FROM_ANY_SHADER_FEEDING_RASTERIZER` | [Viewport and render target array indices](rasterization.md#viewport-selection) are supported natively or through geometry shader emulation. |

<a id="program-encoding"></a>

## Program and operand encoding

A program is a sequence of 32-bit DWORD tokens. The version token is first and the length token follows it. The length includes both header tokens.

| Version-token bits | Meaning |
|---|---|
| 3:0 | Minor shader-model version |
| 7:4 | Major shader-model version |
| 15:8 | Reserved |
| 31:16 | Program type: pixel `0`, vertex `1`, geometry `2`, hull `3`, domain `4`, compute `5` |

For example, `vs_5_0` is `0x00010050`, `gs_5_0` is `0x00020050` and `ps_5_0` is `0x00000050`. The stage values and nibble-sized version fields follow the published token encoder and decoder masks.

- [Opcode index](#opcode-index).
- [Operand type and token constants](#token-constants).
- [SM5.1 resource ranges](#sm51-resource-ranges).

Declarations precede executable instructions. Hull shader declarations are organized by the declaration, control point, fork and join phases. The [hull phase structure](tessellation.md#dxbc-hull-processing) defines that organization.

An instruction's operands follow its opcode and any extended opcode tokens. An operand's extended tokens precede its immediate values or nested relative-address operands. The instruction length counts all of these DWORDs.

<a id="encoding-length-token-lentok"></a>

### Length Token (LenTok)

```text
Always follows VerTok

[31:00] Unsigned integer count of number of
             DWORDs in program code, including version
             and length tokens.  So the minimum value
             is 0x00000002 (if an empty program is ever
             valid).
```

<a id="encoding-opcode-format-opcodetoken0"></a>

### Opcode Format (OpcodeToken0)

```text
[10:00] D3D10_SB_OPCODE_TYPE
if( [10:00] == D3D10_SB_OPCODE_CUSTOMDATA )
{
   Token starts a custom-data block.  See "Custom-Data Block Format".
}
else // standard opcode token
{
   [23:11] Opcode-Specific Controls
   [30:24] Instruction length in DWORDs including the opcode token.
   [31]    0 normally. 1 if extended operand definition, meaning next DWORD
           contains extended opcode token.
}
```

<a id="opcode-controls"></a>

### Instruction control bits

| Opcode-token control | Bits |
|---|---|
| Result saturation | 13 |
| Conditional zero/nonzero test | 18. Zero selects `_z`, one selects `_nz`. |
| Precise output component mask | 22:19. One bit per x/y/z/w component. For multiple destinations it applies to that component in each destination. |
| `resinfo` result representation | 12:11. Float `0`, reciprocal-float `1`, unsigned integer `2`. |
| `sampleinfo` result representation | 12:11. Float `0`, unsigned integer `1`. |
| `sync` thread rendezvous | 11 |
| `sync` thread group shared memory fence | 12 |
| `sync` UAV group fence | 13 |
| `sync` UAV global fence | 14 |

These fields are opcode-specific. The individual instruction reference identifies the controls that apply.

<a id="encoding-extended-opcode-format-opcodetoken1"></a>

### Extended Opcode Format (OpcodeToken1)

```text
If bit31 of an opcode token is set, the
opcode has an additional extended opcode token DWORD
directly following OpcodeToken0.  Other tokens
expected for the opcode, such as the operand
token(s) always follow
OpcodeToken0 AND OpcodeToken1..n (extended
opcode tokens, if present).

[05:00] D3D10_SB_EXTENDED_OPCODE_TYPE
[30:06] if([05:00] == D3D10_SB_EXTENDED_OPCODE_SAMPLE_CONTROLS)
        {
             This custom opcode contains controls for SAMPLE.
             [08:06] Ignored, 0.
             [12:09] U texel immediate offset (4 bit 2's comp) (0 default)
             [16:13] V texel immediate offset (4 bit 2's comp) (0 default)
             [20:17] W texel immediate offset (4 bit 2's comp) (0 default)
             [30:21] Ignored, 0.
        }
        else if( [05:00] == D3D11_SB_EXTENDED_OPCODE_RESOURCE_DIM )
        {
             [10:06] D3D10_SB_RESOURCE_DIMENSION
             [22:11] When dimension is D3D11_SB_RESOURCE_DIMENSION_STRUCTURED_BUFFER this holds the buffer stride, otherwise 0
             [30:23] Ignored, 0.
        }
        else if( [05:00] == D3D11_SB_EXTENDED_OPCODE_RESOURCE_RETURN_TYPE )
        {
             [09:06] D3D10_SB_RESOURCE_RETURN_TYPE for component X
             [13:10] D3D10_SB_RESOURCE_RETURN_TYPE for component Y
             [17:14] D3D10_SB_RESOURCE_RETURN_TYPE for component Z
             [21:18] D3D10_SB_RESOURCE_RETURN_TYPE for component W
             [30:22] Ignored, 0.
        }
        else
        {
             [30:06] Ignored, 0.
        }
[31]    0 normally. 1 there is another extended opcode.  Any number
        of extended opcode tokens can be chained.  It is possible that some extended
        opcode tokens could include multiple DWORDS - that is defined
        on a case by case basis.
```

<a id="encoding-custom-data-block-format"></a>

### Custom-Data Block Format

```text
DWORD 0 (CustomDataDescTok):
[10:00] == D3D10_SB_OPCODE_CUSTOMDATA
[31:11] == D3D10_SB_CUSTOMDATA_CLASS

DWORD 1:
         32-bit unsigned integer count of number
         of DWORDs in custom-data block,
         including DWORD 0 and DWORD 1.
         So the minimum value is 0x00000002,
         meaning empty custom-data.

```

<a id="encoding-instruction-operand-format-operandtoken0"></a>

### Instruction Operand Format (OperandToken0)

```text
[01:00] D3D10_SB_OPERAND_NUM_COMPONENTS
[11:02] Component Selection
        if([01:00] == D3D10_SB_OPERAND_0_COMPONENT)
             [11:02] = Ignored, 0
        else if([01:00] == D3D10_SB_OPERAND_1_COMPONENT)
             [11:02] = Ignored, 0
        else if([01:00] == D3D10_SB_OPERAND_4_COMPONENT)
        {
             [03:02] = D3D10_SB_OPERAND_4_COMPONENT_SELECTION_MODE
             if([03:02] == D3D10_SB_OPERAND_4_COMPONENT_MASK_MODE)
             {
                 [07:04] = D3D10_SB_OPERAND_4_COMPONENT_MASK
                 [11:08] = Ignored, 0
             }
             else if([03:02] == D3D10_SB_OPERAND_4_COMPONENT_SWIZZLE_MODE)
             {
                 [11:04] = D3D10_SB_4_COMPONENT_SWIZZLE
             }
             else if([03:02] == D3D10_SB_OPERAND_4_COMPONENT_SELECT_1_MODE)
             {
                 [05:04] = D3D10_SB_4_COMPONENT_NAME
                 [11:06] = Ignored, 0
             }
        }
        else if([01:00] == D3D10_SB_OPERAND_N_COMPONENT)
        {
             Currently not defined.
        }
[19:12] D3D10_SB_OPERAND_TYPE
[21:20] D3D10_SB_OPERAND_INDEX_DIMENSION:
           Number of dimensions in the register
           file (NOT the # of dimensions in the
           individual register or memory
           resource being referenced).
[24:22] if( [21:20] >= D3D10_SB_OPERAND_INDEX_1D )
            D3D10_SB_OPERAND_INDEX_REPRESENTATION for first operand index
        else
            Ignored, 0
[27:25] if( [21:20] >= D3D10_SB_OPERAND_INDEX_2D )
            D3D10_SB_OPERAND_INDEX_REPRESENTATION for second operand index
        else
            Ignored, 0
[30:28] if( [21:20] == D3D10_SB_OPERAND_INDEX_3D )
            D3D10_SB_OPERAND_INDEX_REPRESENTATION for third operand index
        else
            Ignored, 0
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.
```

<a id="encoding-extended-instruction-operand-format-operandtoken1"></a>

### Extended Instruction Operand Format (OperandToken1)

```text
If bit31 of an operand token is set, the
operand has additional data in a second DWORD
directly following OperandToken0.  Other tokens
expected for the operand, such as immediate
values or relative address operands (full
operands in themselves) always follow
OperandToken0 AND OperandToken1..n (extended
operand tokens, if present).

[05:00] D3D10_SB_EXTENDED_OPERAND_TYPE
[17:06] if([05:00] == D3D10_SB_EXTENDED_OPERAND_MODIFIER)
        {
             [13:06] D3D10_SB_OPERAND_MODIFIER
             [16:14] Min Precision: D3D11_SB_OPERAND_MIN_PRECISION
             [17:17] Non-uniform: D3D12_SB_OPERAND_NON_UNIFORM
        }
        else
        {
             [17:06] Ignored, 0.
        }
[30:18] Ignored, 0.
[31]    0 normally. 1 if second order extended operand definition,
        meaning next DWORD contains yet ANOTHER extended operand
        description. Currently no second order extensions defined.
        This would be useful if a particular extended operand does
        not have enough space to store the required information in
        a single token and so is extended further.
```

<a id="encoding-name-token-nametoken-used-in-declaration-statements"></a>

### Name Token (NameToken) (used in declaration statements)

```text
[15:00] D3D10_SB_NAME enumeration
[31:16] Reserved, 0
```

<a id="encoding-global-flags-declaration"></a>

### Global Flags Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_GLOBAL_FLAGS
[11:11] Refactoring allowed if bit set.
[12:12] Enable double precision float ops.
[13:13] Force early depth-stencil test.
[14:14] Enable RAW and structured buffers in non-CS 4.x shaders.
[15:15] Skip optimizations of shader IL when translating to native code
[16:16] Enable minimum-precision data types
[17:17] Enable 11.1 double-precision floating-point instruction extensions
[18:18] Enable 11.1 non-double instruction extensions
[19:19] All resources bound (D3D12_SB_GLOBAL_FLAG_ALL_RESOURCES_BOUND).
[23:20] Reserved, 0.
[30:24] Instruction length in DWORDs including the opcode token. == 1
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by no operands.
```

See the [all-resources-bound promise](binding.md#all-resources-bound).

<a id="encoding-resource-declaration-non-multisampled"></a>

### Resource Declaration (non multisampled)

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_RESOURCE
[15:11] D3D10_SB_RESOURCE_DIMENSION
[23:16] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands on Shader Models 4.0 through 5.0:
(1) an operand, starting with OperandToken0, defining which
    t# register (D3D10_SB_OPERAND_TYPE_RESOURCE) is being declared.
(2) a Resource Return Type token (ResourceReturnTypeToken)

OpcodeToken0 is followed by 3 operands on Shader Model 5.1 and later:
(1) an operand, starting with OperandToken0, defining which
    t# register (D3D10_SB_OPERAND_TYPE_RESOURCE) is being declared.
    The indexing dimension for the register must be D3D10_SB_OPERAND_INDEX_3D,
    and the meaning of the index dimensions are as follows: (t<id>[<lbound>:<ubound>])
      1 <id>:     variable ID being declared
      2 <lbound>: the lower bound of the range of resources in the space
      3 <ubound>: the upper bound (inclusive) of this range
    As opposed to when the t# is used in shader instructions, where the register
    must be D3D10_SB_OPERAND_INDEX_2D, and the meaning of the index
    dimensions are as follows: (t<id>[<idx>]):
      1 <id>:  variable ID being used (matches dcl)
      2 <idx>: absolute index of resource within space (may be dynamically indexed)
(2) a Resource Return Type token (ResourceReturnTypeToken)
(3) a DWORD indicating the space index.
```

<a id="encoding-resource-declaration-multisampled"></a>

### Resource Declaration (multisampled)

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_RESOURCE (same opcode as non-multisampled case)
[15:11] D3D10_SB_RESOURCE_DIMENSION (must be TEXTURE2DMS or TEXTURE2DMSARRAY)
[22:16] Sample count 1...127. Shader Models 4.1 and later also
        permit 0 for an unspecified sample count.
[23:23] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands on Shader Models 4.0 through 5.0:
(1) an operand, starting with OperandToken0, defining which
    t# register (D3D10_SB_OPERAND_TYPE_RESOURCE) is being declared.
(2) a Resource Return Type token (ResourceReturnTypeToken)

OpcodeToken0 is followed by 3 operands on Shader Model 5.1 and later:
(1) an operand, starting with OperandToken0, defining which
    t# register (D3D10_SB_OPERAND_TYPE_RESOURCE) is being declared.
    The indexing dimension for the register must be D3D10_SB_OPERAND_INDEX_3D,
    and the meaning of the index dimensions are as follows: (t<id>[<lbound>:<ubound>])
      1 <id>:     variable ID being declared
      2 <lbound>: the lower bound of the range of resources in the space
      3 <ubound>: the upper bound (inclusive) of this range
    As opposed to when the t# is used in shader instructions, where the register
    must be D3D10_SB_OPERAND_INDEX_2D, and the meaning of the index
    dimensions are as follows: (t<id>[<idx>]):
      1 <id>:  variable ID being used (matches dcl)
      2 <idx>: absolute index of resource within space (may be dynamically indexed)
(2) a Resource Return Type token (ResourceReturnTypeToken)
(3) a DWORD indicating the space index.
```

<a id="encoding-resource-return-type-token-resourcereturntypetoken-used-in-resource"></a>

### Resource Return Type Token (ResourceReturnTypeToken)

```text
[03:00] D3D10_SB_RESOURCE_RETURN_TYPE for component X
[07:04] D3D10_SB_RESOURCE_RETURN_TYPE for component Y
[11:08] D3D10_SB_RESOURCE_RETURN_TYPE for component Z
[15:12] D3D10_SB_RESOURCE_RETURN_TYPE for component W
[31:16] Reserved, 0
```

<a id="encoding-sampler-declaration"></a>

### Sampler Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_SAMPLER
[14:11] D3D10_SB_SAMPLER_MODE
[23:15] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 1 operand on Shader Models 4.0 through 5.0:
(1) Operand starting with OperandToken0, defining which sampler
    (D3D10_SB_OPERAND_TYPE_SAMPLER) register # is being declared.

OpcodeToken0 is followed by 2 operands on Shader Model 5.1 and later:
(1) an operand, starting with OperandToken0, defining which
    s# register (D3D10_SB_OPERAND_TYPE_SAMPLER) is being declared.
    The indexing dimension for the register must be D3D10_SB_OPERAND_INDEX_3D,
    and the meaning of the index dimensions are as follows: (s<id>[<lbound>:<ubound>])
      1 <id>:     variable ID being declared
      2 <lbound>: the lower bound of the range of samplers in the space
      3 <ubound>: the upper bound (inclusive) of this range
    As opposed to when the s# is used in shader instructions, where the register
    must be D3D10_SB_OPERAND_INDEX_2D, and the meaning of the index
    dimensions are as follows: (s<id>[<idx>]):
      1 <id>:  variable ID being used (matches dcl)
      2 <idx>: absolute index of sampler within space (may be dynamically indexed)
(2) a DWORD indicating the space index.
```

<a id="encoding-input-register-declaration-see-separate-declarations-for-pixel-shaders"></a>

### Input Register Declaration

The following form declares an ordinary input register. The same opcode also declares dedicated operands, including [pixel shader coverage inputs](#coverage-inputs). For interpolated pixel shader attributes, see [Pixel Shader Input Register Declaration](#encoding-pixel-shader-input-register-declaration).

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_INPUT
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 1 operand:
(1) Operand, starting with OperandToken0, defining which input
    v# register (D3D10_SB_OPERAND_TYPE_INPUT) is being declared,
    including writemask.
```

<a id="encoding-input-register-declaration-w-system-interpreted-value"></a>

### Input Register Declaration w/System Interpreted Value

```text
(see separate declarations for Pixel Shaders)

OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_INPUT_SIV
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands:
(1) Operand, starting with OperandToken0, defining which input
    v# register (D3D10_SB_OPERAND_TYPE_INPUT) is being declared,
    including writemask.  For Geometry Shaders, the input is
    v[vertex][attribute], and this declaration is only for which register
    on the attribute axis is being declared.  The vertex axis value must
    be equal to the # of vertices in the current input primitive for the GS
    (i.e. 6 for triangle + adjacency).
(2) a System Interpreted Value Name (NameToken)
```

<a id="encoding-input-register-declaration-w-system-generated-value"></a>

### Input Register Declaration w/System Generated Value

```text
(available for all shaders incl. Pixel Shader, no interpolation mode needed)

OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_INPUT_SGV
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands:
(1) Operand, starting with OperandToken0, defining which input
    v# register (D3D10_SB_OPERAND_TYPE_INPUT) is being declared,
    including writemask.
(2) a System Generated Value Name (NameToken)
```

<a id="encoding-pixel-shader-input-register-declaration"></a>

### Pixel Shader Input Register Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_INPUT_PS
[14:11] D3D10_SB_INTERPOLATION_MODE
[23:15] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 1 operand:
(1) Operand, starting with OperandToken0, defining which input
    v# register (D3D10_SB_OPERAND_TYPE_INPUT) is being declared,
    including writemask.
```

<a id="encoding-pixel-shader-input-register-declaration-w-system-interpreted-value"></a>

### Pixel Shader Input Register Declaration w/System Interpreted Value

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_INPUT_PS_SIV
[14:11] D3D10_SB_INTERPOLATION_MODE
[23:15] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands:
(1) Operand, starting with OperandToken0, defining which input
    v# register (D3D10_SB_OPERAND_TYPE_INPUT) is being declared.
(2) a System Interpreted Value Name (NameToken)
```

<a id="encoding-pixel-shader-input-register-declaration-w-system-generated-value"></a>

### Pixel Shader Input Register Declaration w/System Generated Value

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_INPUT_PS_SGV
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands:
(1) Operand, starting with OperandToken0, defining which input
    v# register (D3D10_SB_OPERAND_TYPE_INPUT) is being declared.
(2) a System Generated Value Name (NameToken)
```

<a id="encoding-output-register-declaration"></a>

### Output Register Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_OUTPUT
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 1 operand:
(1) Operand, starting with OperandToken0, defining which
    o# register (D3D10_SB_OPERAND_TYPE_OUTPUT) is being declared,
    including writemask.
    (in Pixel Shader, output can also be one of
    D3D10_SB_OPERAND_TYPE_OUTPUT_DEPTH,
    D3D11_SB_OPERAND_TYPE_OUTPUT_DEPTH_GREATER_EQUAL, or
    D3D11_SB_OPERAND_TYPE_OUTPUT_DEPTH_LESS_EQUAL )
```

<a id="encoding-output-register-declaration-w-system-interpreted-value"></a>

### Output Register Declaration w/System Interpreted Value

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_OUTPUT_SIV
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands:
(1) an operand, starting with OperandToken0, defining which
    o# register (D3D10_SB_OPERAND_TYPE_OUTPUT) is being declared,
    including writemask.
(2) a System Interpreted Name token (NameToken)
```

<a id="encoding-output-register-declaration-w-system-generated-value"></a>

### Output Register Declaration w/System Generated Value

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_OUTPUT_SGV
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands:
(1) an operand, starting with OperandToken0, defining which
    o# register (D3D10_SB_OPERAND_TYPE_OUTPUT) is being declared,
    including writemask.
(2) a System Generated Name token (NameToken)
```

<a id="encoding-input-or-output-register-indexing-range-declaration"></a>

### Input or Output Register Indexing Range Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_INDEX_RANGE
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands:
(1) an operand, starting with OperandToken0, defining which
    input (v#) or output (o#) register is having its array indexing range
    declared, including writemask.  For Geometry Shader inputs,
    it is assumed that the vertex axis is always fully indexable,
    and 0 must be specified as the vertex# in this declaration, so that
    only the range of attributes is having its index range defined.

(2) a DWORD representing the count of registers starting from the one
    indicated in (1).
```

<a id="encoding-temp-register-declaration-r0-r-n-1"></a>

### Temp Register Declaration r0...r(n-1)

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_TEMPS
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 1 operand:
(1) DWORD (unsigned int) indicating how many temps are being declared.
    i.e. 5 means r0...r4 are declared.
```

<a id="encoding-indexable-temp-register-x-size-declaration"></a>

### Indexable Temp Register (x#[size]) Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_INDEXABLE_TEMP
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 3 DWORDs:
(1) Register index (defines which x# register is declared)
(2) Number of registers in this register bank
(3) Number of components in the array (1-4). 1 means .x, 2 means .xy etc.
```

<a id="encoding-constant-buffer-declaration"></a>

### Constant Buffer Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_CONSTANT_BUFFER
[11]    D3D10_SB_CONSTANT_BUFFER_ACCESS_PATTERN
[23:12] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

The order of constant buffer declarations in a shader indicates their
relative priority from highest to lowest (hint to driver).

OpcodeToken0 is followed by 1 operand on Shader Model 4.0 through 5.0:
(1) Operand, starting with OperandToken0, defining which CB slot (cb#[size])
    is being declared. (operand type: D3D10_SB_OPERAND_TYPE_CONSTANT_BUFFER)
    The indexing dimension for the register must be
    D3D10_SB_OPERAND_INDEX_2D, where the first index specifies
    which cb#[] is being declared, and the second (array) index specifies the size
    of the buffer, as a count of 32-bit*4 elements.  (As opposed to when the
    cb#[] is used in shader instructions, and the array index represents which
    location in the constant buffer is being referenced.)
    If the size is specified as 0, the CB size is not known (any size CB
    can be bound to the slot).

OpcodeToken0 is followed by 3 operands on Shader Model 5.1 and later:
(1) Operand, starting with OperandToken0, defining which CB range (ID and bounds)
    is being declared. (operand type: D3D10_SB_OPERAND_TYPE_CONSTANT_BUFFER)
    The indexing dimension for the register must be D3D10_SB_OPERAND_INDEX_3D,
    and the meaning of the index dimensions are as follows: (cb<id>[<lbound>:<ubound>])
      1 <id>:     variable ID being declared
      2 <lbound>: the lower bound of the range of constant buffers in the space
      3 <ubound>: the upper bound (inclusive) of this range
    As opposed to when the cb#[] is used in shader instructions: (cb<id>[<idx>][<loc>])
      1 <id>:  variable ID being used (matches dcl)
      2 <idx>: absolute index of constant buffer within space (may be dynamically indexed)
      3 <loc>: location of vector within constant buffer being referenced,
         which may also be dynamically indexed, with no access pattern flag required.
(2) a DWORD indicating the size of the constant buffer as a count of 16-byte vectors.
    Each vector is 32-bit*4 elements == 128-bits == 16 bytes.
    If the size is specified as 0, the CB size is not known (any size CB
    can be bound to the slot).
(3) a DWORD indicating the space index.
```

<a id="encoding-immediate-constant-buffer-declaration"></a>

### Immediate Constant Buffer Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_CUSTOMDATA
[31:11] == D3D10_SB_CUSTOMDATA_DCL_IMMEDIATE_CONSTANT_BUFFER

OpcodeToken0 is followed by:
(1) DWORD indicating length of declaration, including OpcodeToken0.
    This length must = 2(for OpcodeToken0 and 1) + a multiple of 4
                                                   (# of immediate constants)
(2) Sequence of 4-tuples of DWORDs defining the Immediate Constant Buffer.
    The number of 4-tuples is (length above - 2) / 4
```

<a id="encoding-shader-message-declaration"></a>

### Shader Message Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_CUSTOMDATA
[31:11] == D3D11_SB_CUSTOMDATA_SHADER_MESSAGE

OpcodeToken0 is followed by:
(1) DWORD indicating length of declaration, including OpcodeToken0.
(2) DWORD (D3D11_SB_SHADER_MESSAGE_ID) indicating shader message or error.
(3) D3D11_SB_SHADER_MESSAGE_FORMAT indicating the convention for formatting the message.
(4) DWORD indicating the number of characters in the string without the terminator.
(5) DWORD indicating the number of operands.
(6) DWORD indicating length of operands.
(7) Encoded operands.
(8) String with trailing zero, padded to a multiple of DWORDs.
    The string is in the given format and the operands given should
    be used for argument substitutions when formatting.
```

<a id="encoding-geometry-shader-input-primitive-declaration"></a>

### Geometry Shader Input Primitive Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_GS_INPUT_PRIMITIVE
[16:11] D3D10_SB_PRIMITIVE [not D3D10_SB_PRIMITIVE_TOPOLOGY]
[23:17] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token. == 1
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.
```

<a id="encoding-geometry-shader-output-topology-declaration"></a>

### Geometry Shader Output Topology Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_GS_OUTPUT_PRIMITIVE_TOPOLOGY
[16:11] D3D10_SB_PRIMITIVE_TOPOLOGY
[23:17] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token. == 1
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.
```

<a id="encoding-geometry-shader-maximum-output-vertex-count-declaration"></a>

### Geometry Shader Maximum Output Vertex Count Declaration

```text
OpcodeToken0:

[10:00] D3D10_SB_OPCODE_DCL_MAX_OUTPUT_VERTEX_COUNT
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by a DWORD representing the
maximum number of vertices that could be output
by the Geometry Shader.
```

<a id="encoding-geometry-shader-instance-count-declaration"></a>

### Geometry Shader Instance Count Declaration

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_GS_INSTANCE_COUNT
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by a UINT32 representing the
number of instances of the geometry shader program to execute.
```

<a id="encoding-hull-shader-declaration-phase-hs-ds-input-control-point-count"></a>

### Hull Shader Declaration Phase: HS/DS Input Control Point Count

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_INPUT_CONTROL_POINT_COUNT
[16:11] Control point count
[23:17] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token. == 1
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.
```

<a id="encoding-hull-shader-declaration-phase-hs-output-control-point-count"></a>

### Hull Shader Declaration Phase: HS Output Control Point Count

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_OUTPUT_CONTROL_POINT_COUNT
[16:11] Control point count
[23:17] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token. == 1
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.
```

<a id="encoding-hull-shader-declaration-phase-tessellator-domain"></a>

### Hull Shader Declaration Phase: Tessellator Domain

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_TESS_DOMAIN
[12:11] Domain
[23:13] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token. == 1
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.
```

<a id="encoding-hull-shader-declaration-phase-tessellator-partitioning"></a>

### Hull Shader Declaration Phase: Tessellator Partitioning

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_TESS_PARTITIONING
[13:11] Partitioning
[23:14] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token. == 1
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.
```

<a id="encoding-hull-shader-declaration-phase-tessellator-output-primitive"></a>

### Hull Shader Declaration Phase: Tessellator Output Primitive

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_TESS_OUTPUT_PRIMITIVE
[13:11] Output Primitive
[23:14] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token. == 1
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.
```

<a id="encoding-hull-shader-declaration-phase-hull-shader-max-tessfactor"></a>

### Hull Shader Declaration Phase: Hull Shader Max Tessfactor

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_HS_MAX_TESSFACTOR
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by a float32 representing the
maximum TessFactor.
```

<a id="encoding-hull-shader-declaration-phase-hull-shader-fork-phase-instance-count"></a>

### Hull Shader Declaration Phase: Hull Shader Fork Phase Instance Count

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_HS_FORK_PHASE_INSTANCE_COUNT
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by a UINT32 representing the
number of instances of the current fork phase program to execute.
```

<a id="encoding-interface-function-body-declaration"></a>

### Interface function body Declaration (historical)

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_FUNCTION_BODY
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  If it is extended, then
        it contains the actual instruction length in DWORDs, since
        it may not fit into 7 bits if enough operands are defined.

OpcodeToken0 is followed by a DWORD that represents the function body
identifier.
```

<a id="encoding-interface-function-table-declaration"></a>

### Interface function table Declaration (historical)

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_FUNCTION_TABLE
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  If it is extended, then
        it contains the actual instruction length in DWORDs, since
        it may not fit into 7 bits if enough functions are defined.

OpcodeToken0 is followed by a DWORD that represents the function table
identifier and another DWORD (TableLength) that gives the number of
functions in the table.

This is followed by TableLength DWORDs which are function body indices.
```

<a id="encoding-interface-declaration"></a>

### Interface Declaration (historical)

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_INTERFACE
[11]    1 if the interface is indexed dynamically, 0 otherwise.
[23:12] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  If it is extended, then
        it contains the actual instruction length in DWORDs, since
        it may not fit into 7 bits if enough types are used.

OpcodeToken0 is followed by a DWORD that represents the interface
identifier. Next is a DWORD that gives the expected function table
length. Then another DWORD (OpcodeToken3) with the following layout:

[15:00] TableLength, the number of types that implement this interface
[31:16] ArrayLength, the number of interfaces that are defined in this array.

This is followed by TableLength DWORDs which are function table
identifiers, representing possible tables for a given interface.
```

<a id="encoding-interface-call"></a>

### Interface call (historical)

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_INTERFACE_CALL
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  If it is extended, then
        it contains the actual instruction length in DWORDs, since
        it may not fit into 7 bits if enough types are used.

OpcodeToken0 is followed by a DWORD that gives the function index to
call in the function table specified for the given interface.
Next is the interface operand.
```

<a id="encoding-thread-group-declaration-compute-shader"></a>

### Thread Group Declaration (Compute Shader)

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_THREAD_GROUP
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  If it is extended, then
        it contains the actual instruction length in DWORDs, since
        it may not fit into 7 bits if enough types are used.

OpcodeToken0 is followed by 3 DWORDs, the Thread Group dimensions as UINT32:
x, y, z
```

<a id="encoding-typed-unordered-access-view-declaration"></a>

### Typed Unordered Access View Declaration

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_UNORDERED_ACCESS_VIEW_TYPED
[15:11] D3D10_SB_RESOURCE_DIMENSION
[16:16] D3D11_SB_GLOBALLY_COHERENT_ACCESS or 0 (LOCALLY_COHERENT)
[17:17] D3D11_SB_RASTERIZER_ORDERED_ACCESS or 0
[23:18] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands on Shader Models 4.0 through 5.0:
(1) an operand, starting with OperandToken0, defining which
    u# register (D3D11_SB_OPERAND_TYPE_UNORDERED_ACCESS_VIEW) is being declared.
(2) a Resource Return Type token (ResourceReturnTypeToken)

OpcodeToken0 is followed by 3 operands on Shader Model 5.1 and later:
(1) an operand, starting with OperandToken0, defining which
    u# register (D3D11_SB_OPERAND_TYPE_UNORDERED_ACCESS_VIEW) is being declared.
    The indexing dimension for the register must be D3D10_SB_OPERAND_INDEX_3D,
    and the meaning of the index dimensions are as follows: (u<id>[<lbound>:<ubound>])
      1 <id>:     variable ID being declared
      2 <lbound>: the lower bound of the range of UAV's in the space
      3 <ubound>: the upper bound (inclusive) of this range
    As opposed to when the u# is used in shader instructions, where the register
    must be D3D10_SB_OPERAND_INDEX_2D, and the meaning of the index
    dimensions are as follows: (u<id>[<idx>]):
      1 <id>:  variable ID being used (matches dcl)
      2 <idx>: absolute index of uav within space (may be dynamically indexed)
(2) a Resource Return Type token (ResourceReturnTypeToken)
(3) a DWORD indicating the space index.
```

<a id="encoding-raw-unordered-access-view-declaration"></a>

### Raw Unordered Access View Declaration

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_UNORDERED_ACCESS_VIEW_RAW
[15:11] Ignored, 0
[16:16] D3D11_SB_GLOBALLY_COHERENT_ACCESS or 0 (LOCALLY_COHERENT)
[17:17] D3D11_SB_RASTERIZER_ORDERED_ACCESS or 0
[23:18] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 1 operand on Shader Models 4.0 through 5.0:
(1) an operand, starting with OperandToken0, defining which
    u# register (D3D11_SB_OPERAND_TYPE_UNORDERED_ACCESS_VIEW) is being declared.

OpcodeToken0 is followed by 2 operands on Shader Model 5.1 and later:
(1) an operand, starting with OperandToken0, defining which
    u# register (D3D11_SB_OPERAND_TYPE_UNORDERED_ACCESS_VIEW) is being declared.
    The indexing dimension for the register must be D3D10_SB_OPERAND_INDEX_3D,
    and the meaning of the index dimensions are as follows: (u<id>[<lbound>:<ubound>])
      1 <id>:     variable ID being declared
      2 <lbound>: the lower bound of the range of UAV's in the space
      3 <ubound>: the upper bound (inclusive) of this range
    As opposed to when the u# is used in shader instructions, where the register
    must be D3D10_SB_OPERAND_INDEX_2D, and the meaning of the index
    dimensions are as follows: (u<id>[<idx>]):
      1 <id>:  variable ID being used (matches dcl)
      2 <idx>: absolute index of uav within space (may be dynamically indexed)
(2) a DWORD indicating the space index.
```

<a id="encoding-structured-unordered-access-view-declaration"></a>

### Structured Unordered Access View Declaration

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_UNORDERED_ACCESS_VIEW_STRUCTURED
[15:11] Ignored, 0
[16:16] D3D11_SB_GLOBALLY_COHERENT_ACCESS or 0 (LOCALLY_COHERENT)
[17:17] D3D11_SB_RASTERIZER_ORDERED_ACCESS or 0
[22:18] Ignored, 0
[23:23] D3D11_SB_UAV_HAS_ORDER_PRESERVING_COUNTER or 0

[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands before Shader Model 5.1:
(1) an operand, starting with OperandToken0, defining which
    u# register (D3D11_SB_OPERAND_TYPE_UNORDERED_ACCESS_VIEW) is
    being declared.
(2) a DWORD indicating UINT32 byte stride

OpcodeToken0 is followed by 3 operands on Shader Model 5.1 and later:
(1) an operand, starting with OperandToken0, defining which
    u# register (D3D11_SB_OPERAND_TYPE_UNORDERED_ACCESS_VIEW) is being declared.
    The indexing dimension for the register must be D3D10_SB_OPERAND_INDEX_3D,
    and the meaning of the index dimensions are as follows: (u<id>[<lbound>:<ubound>])
      1 <id>:     variable ID being declared
      2 <lbound>: the lower bound of the range of UAV's in the space
      3 <ubound>: the upper bound (inclusive) of this range
    As opposed to when the u# is used in shader instructions, where the register
    must be D3D10_SB_OPERAND_INDEX_2D, and the meaning of the index
    dimensions are as follows: (u<id>[<idx>]):
      1 <id>:  variable ID being used (matches dcl)
      2 <idx>: absolute index of uav within space (may be dynamically indexed)
(2) a DWORD indicating UINT32 byte stride
(3) a DWORD indicating the space index.
```

The counter bit describes the shader's counter use. [D3D12 UAV counter association](binding.md#uav-counter-offset) uses a counter resource and offset, not D3D11 APPEND/COUNTER view flags.

<a id="encoding-raw-thread-group-shared-memory-declaration"></a>

### Raw Thread Group Shared Memory Declaration

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_THREAD_GROUP_SHARED_MEMORY_RAW
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands:
(1) an operand, starting with OperandToken0, defining which
    g# register (D3D11_SB_OPERAND_TYPE_THREAD_GROUP_SHARED_MEMORY) is being declared.
(2) a DWORD indicating the byte count, which must be a multiple of 4.
```

<a id="encoding-structured-thread-group-shared-memory-declaration"></a>

### Structured Thread Group Shared Memory Declaration

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_THREAD_GROUP_SHARED_MEMORY_STRUCTURED
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 3 operands:
(1) an operand, starting with OperandToken0, defining which
    g# register (D3D11_SB_OPERAND_TYPE_THREAD_GROUP_SHARED_MEMORY) is
    being declared.
(2) a DWORD indicating UINT32 struct byte stride
(3) a DWORD indicating UINT32 struct count
```

<a id="encoding-raw-shader-resource-view-declaration"></a>

### Raw Shader Resource View Declaration

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_RESOURCE_RAW
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 1 operand before Shader Model 5.1:
(1) an operand, starting with OperandToken0, defining which
    t# register (D3D10_SB_OPERAND_TYPE_RESOURCE) is being declared.

OpcodeToken0 is followed by 2 operands on Shader Model 5.1 and later:
(1) an operand, starting with OperandToken0, defining which
    t# register (D3D10_SB_OPERAND_TYPE_RESOURCE) is being declared.
    The indexing dimension for the register must be D3D10_SB_OPERAND_INDEX_3D,
    and the meaning of the index dimensions are as follows: (t<id>[<lbound>:<ubound>])
      1 <id>:     variable ID being declared
      2 <lbound>: the lower bound of the range of resources in the space
      3 <ubound>: the upper bound (inclusive) of this range
    As opposed to when the t# is used in shader instructions, where the register
    must be D3D10_SB_OPERAND_INDEX_2D, and the meaning of the index
    dimensions are as follows: (t<id>[<idx>]):
      1 <id>:  variable ID being used (matches dcl)
      2 <idx>: absolute index of resource within space (may be dynamically indexed)
(2) a DWORD indicating the space index.
```

<a id="encoding-structured-shader-resource-view-declaration"></a>

### Structured Shader Resource View Declaration

```text
OpcodeToken0:

[10:00] D3D11_SB_OPCODE_DCL_RESOURCE_STRUCTURED
[23:11] Ignored, 0
[30:24] Instruction length in DWORDs including the opcode token.
[31]    0 normally. 1 if extended operand definition, meaning next DWORD
        contains extended operand description.  This dcl is currently not
        extended.

OpcodeToken0 is followed by 2 operands before Shader Model 5.1:
(1) an operand, starting with OperandToken0, defining which
    t# register (D3D10_SB_OPERAND_TYPE_RESOURCE) is
    being declared.
(2) a DWORD indicating UINT32 struct byte stride

OpcodeToken0 is followed by 3 operands on Shader Model 5.1 and later:
(1) an operand, starting with OperandToken0, defining which
    t# register (D3D10_SB_OPERAND_TYPE_RESOURCE) is being declared.
    The indexing dimension for the register must be D3D10_SB_OPERAND_INDEX_3D,
    and the meaning of the index dimensions are as follows: (t<id>[<lbound>:<ubound>])
      1 <id>:     variable ID being declared
      2 <lbound>: the lower bound of the range of resources in the space
      3 <ubound>: the upper bound (inclusive) of this range
    As opposed to when the t# is used in shader instructions, where the register
    must be D3D10_SB_OPERAND_INDEX_2D, and the meaning of the index
    dimensions are as follows: (t<id>[<idx>]):
      1 <id>:  variable ID being used (matches dcl)
      2 <idx>: absolute index of resource within space (may be dynamically indexed)
(2) a DWORD indicating UINT32 struct byte stride
(3) a DWORD indicating the space index.
```

<a id="token-constants"></a>

## Token constants

<a id="token-d3d10_sb_tokenized_program_type"></a>

### D3D10_SB_TOKENIZED_PROGRAM_TYPE

```cpp
typedef enum D3D10_SB_TOKENIZED_PROGRAM_TYPE
{
    D3D10_SB_PIXEL_SHADER       = 0,
    D3D10_SB_VERTEX_SHADER      = 1,
    D3D10_SB_GEOMETRY_SHADER    = 2,

    // D3D11 Shaders
    D3D11_SB_HULL_SHADER        = 3,
    D3D11_SB_DOMAIN_SHADER      = 4,
    D3D11_SB_COMPUTE_SHADER     = 5,

    D3D11_SB_RESERVED0          = 0xFFF0
} D3D10_SB_TOKENIZED_PROGRAM_TYPE;
```

<a id="token-d3d10_sb_instruction_test_boolean"></a>

### D3D10_SB_INSTRUCTION_TEST_BOOLEAN

```cpp
typedef enum D3D10_SB_INSTRUCTION_TEST_BOOLEAN
{
    D3D10_SB_INSTRUCTION_TEST_ZERO       = 0,
    D3D10_SB_INSTRUCTION_TEST_NONZERO    = 1
} D3D10_SB_INSTRUCTION_TEST_BOOLEAN;
```

<a id="token-d3d10_sb_resinfo_instruction_return_type"></a>

### D3D10_SB_RESINFO_INSTRUCTION_RETURN_TYPE

```cpp
typedef enum D3D10_SB_RESINFO_INSTRUCTION_RETURN_TYPE
{
    D3D10_SB_RESINFO_INSTRUCTION_RETURN_FLOAT      = 0,
    D3D10_SB_RESINFO_INSTRUCTION_RETURN_RCPFLOAT   = 1,
    D3D10_SB_RESINFO_INSTRUCTION_RETURN_UINT       = 2
} D3D10_SB_RESINFO_INSTRUCTION_RETURN_TYPE;
```

<a id="token-d3d10_sb_extended_opcode_type"></a>

### D3D10_SB_EXTENDED_OPCODE_TYPE

```cpp
typedef enum D3D10_SB_EXTENDED_OPCODE_TYPE
{
    D3D10_SB_EXTENDED_OPCODE_EMPTY           = 0,
    D3D10_SB_EXTENDED_OPCODE_SAMPLE_CONTROLS = 1,
    D3D11_SB_EXTENDED_OPCODE_RESOURCE_DIM = 2,
    D3D11_SB_EXTENDED_OPCODE_RESOURCE_RETURN_TYPE = 3,
} D3D10_SB_EXTENDED_OPCODE_TYPE;
```

<a id="token-d3d10_sb_immediate_address_offset_coord"></a>

### D3D10_SB_IMMEDIATE_ADDRESS_OFFSET_COORD

```cpp
typedef enum D3D10_SB_IMMEDIATE_ADDRESS_OFFSET_COORD
{
    D3D10_SB_IMMEDIATE_ADDRESS_OFFSET_U        = 0,
    D3D10_SB_IMMEDIATE_ADDRESS_OFFSET_V        = 1,
    D3D10_SB_IMMEDIATE_ADDRESS_OFFSET_W        = 2,
} D3D10_SB_IMMEDIATE_ADDRESS_OFFSET_COORD;
```

<a id="token-d3d10_sb_customdata_class"></a>

### D3D10_SB_CUSTOMDATA_CLASS

```cpp
typedef enum D3D10_SB_CUSTOMDATA_CLASS
{
    D3D10_SB_CUSTOMDATA_COMMENT = 0,
    D3D10_SB_CUSTOMDATA_DEBUGINFO,
    D3D10_SB_CUSTOMDATA_OPAQUE,
    D3D10_SB_CUSTOMDATA_DCL_IMMEDIATE_CONSTANT_BUFFER,
    D3D11_SB_CUSTOMDATA_SHADER_MESSAGE,
    D3D11_SB_CUSTOMDATA_SHADER_CLIP_PLANE_CONSTANT_MAPPINGS_FOR_DX9,
} D3D10_SB_CUSTOMDATA_CLASS;
```

<a id="token-d3d10_sb_operand_num_components"></a>

### D3D10_SB_OPERAND_NUM_COMPONENTS

```cpp
typedef enum D3D10_SB_OPERAND_NUM_COMPONENTS
{
    D3D10_SB_OPERAND_0_COMPONENT = 0,
    D3D10_SB_OPERAND_1_COMPONENT = 1,
    D3D10_SB_OPERAND_4_COMPONENT = 2,
    D3D10_SB_OPERAND_N_COMPONENT = 3 // unused for now
} D3D10_SB_OPERAND_NUM_COMPONENTS;
```

<a id="token-d3d10_sb_operand_4_component_selection_mode"></a>

### D3D10_SB_OPERAND_4_COMPONENT_SELECTION_MODE

```cpp
typedef enum D3D10_SB_OPERAND_4_COMPONENT_SELECTION_MODE
{
    D3D10_SB_OPERAND_4_COMPONENT_MASK_MODE    = 0,  // mask 4 components
    D3D10_SB_OPERAND_4_COMPONENT_SWIZZLE_MODE = 1,  // swizzle 4 components
    D3D10_SB_OPERAND_4_COMPONENT_SELECT_1_MODE = 2, // select 1 of 4 components
} D3D10_SB_OPERAND_4_COMPONENT_SELECTION_MODE;
```

<a id="token-d3d10_sb_4_component_name"></a>

### D3D10_SB_4_COMPONENT_NAME

```cpp
typedef enum D3D10_SB_4_COMPONENT_NAME
{
    D3D10_SB_4_COMPONENT_X = 0,
    D3D10_SB_4_COMPONENT_Y = 1,
    D3D10_SB_4_COMPONENT_Z = 2,
    D3D10_SB_4_COMPONENT_W = 3,
    D3D10_SB_4_COMPONENT_R = 0,
    D3D10_SB_4_COMPONENT_G = 1,
    D3D10_SB_4_COMPONENT_B = 2,
    D3D10_SB_4_COMPONENT_A = 3
} D3D10_SB_4_COMPONENT_NAME;
```

<a id="token-d3d10_sb_operand_type"></a>

### D3D10_SB_OPERAND_TYPE

```cpp
typedef enum D3D10_SB_OPERAND_TYPE
{
    D3D10_SB_OPERAND_TYPE_TEMP           = 0,  // Temporary Register File
    D3D10_SB_OPERAND_TYPE_INPUT          = 1,  // General Input Register File
    D3D10_SB_OPERAND_TYPE_OUTPUT         = 2,  // General Output Register File
    D3D10_SB_OPERAND_TYPE_INDEXABLE_TEMP = 3,  // Temporary Register File (indexable)
    D3D10_SB_OPERAND_TYPE_IMMEDIATE32    = 4,  // 32bit/component immediate value(s)
                                          // If for example, operand token bits
                                          // [01:00]==D3D10_SB_OPERAND_4_COMPONENT,
                                          // this means that the operand type:
                                          // D3D10_SB_OPERAND_TYPE_IMMEDIATE32
                                          // results in 4 additional 32bit
                                          // DWORDS present for the operand.
    D3D10_SB_OPERAND_TYPE_IMMEDIATE64    = 5,  // 64bit/comp.imm.val(s)HI:LO
    D3D10_SB_OPERAND_TYPE_SAMPLER        = 6,  // Reference to sampler state
    D3D10_SB_OPERAND_TYPE_RESOURCE       = 7,  // Reference to memory resource (e.g. texture)
    D3D10_SB_OPERAND_TYPE_CONSTANT_BUFFER= 8,  // Reference to constant buffer
    D3D10_SB_OPERAND_TYPE_IMMEDIATE_CONSTANT_BUFFER= 9,  // Reference to immediate constant buffer
    D3D10_SB_OPERAND_TYPE_LABEL          = 10, // Label
    D3D10_SB_OPERAND_TYPE_INPUT_PRIMITIVEID = 11, // Input primitive ID
    D3D10_SB_OPERAND_TYPE_OUTPUT_DEPTH   = 12, // Output Depth
    D3D10_SB_OPERAND_TYPE_NULL           = 13, // Null register, used to discard results of operations
                                               // Below Are operands new in DX 10.1
    D3D10_SB_OPERAND_TYPE_RASTERIZER     = 14, // DX10.1 Rasterizer register, used to denote the depth/stencil and render target resources
    D3D10_SB_OPERAND_TYPE_OUTPUT_COVERAGE_MASK = 15, // DX10.1 PS output MSAA coverage mask (scalar)
                                               // Below Are operands new in DX 11
    D3D11_SB_OPERAND_TYPE_STREAM         = 16, // Reference to GS stream output resource
    D3D11_SB_OPERAND_TYPE_FUNCTION_BODY  = 17, // Reference to a function definition
    D3D11_SB_OPERAND_TYPE_FUNCTION_TABLE = 18, // Reference to a set of functions used by a class
    D3D11_SB_OPERAND_TYPE_INTERFACE      = 19, // Reference to an interface
    D3D11_SB_OPERAND_TYPE_FUNCTION_INPUT = 20, // Reference to an input parameter to a function
    D3D11_SB_OPERAND_TYPE_FUNCTION_OUTPUT = 21, // Reference to an output parameter to a function
    D3D11_SB_OPERAND_TYPE_OUTPUT_CONTROL_POINT_ID = 22, // HS Control Point phase input saying which output control point ID this is
    D3D11_SB_OPERAND_TYPE_INPUT_FORK_INSTANCE_ID = 23, // HS Fork Phase input instance ID
    D3D11_SB_OPERAND_TYPE_INPUT_JOIN_INSTANCE_ID = 24, // HS Join Phase input instance ID
    D3D11_SB_OPERAND_TYPE_INPUT_CONTROL_POINT = 25, // HS Fork+Join, DS phase input control points (array of them)
    D3D11_SB_OPERAND_TYPE_OUTPUT_CONTROL_POINT = 26, // HS Fork+Join phase output control points (array of them)
    D3D11_SB_OPERAND_TYPE_INPUT_PATCH_CONSTANT = 27, // DS+HSJoin Input Patch Constants (array of them)
    D3D11_SB_OPERAND_TYPE_INPUT_DOMAIN_POINT = 28, // DS Input Domain point
    D3D11_SB_OPERAND_TYPE_THIS_POINTER       = 29, // Reference to an interface this pointer
    D3D11_SB_OPERAND_TYPE_UNORDERED_ACCESS_VIEW = 30, // Reference to UAV u#
    D3D11_SB_OPERAND_TYPE_THREAD_GROUP_SHARED_MEMORY = 31, // Reference to Thread Group Shared Memory g#
    D3D11_SB_OPERAND_TYPE_INPUT_THREAD_ID = 32, // Compute Shader Thread ID
    D3D11_SB_OPERAND_TYPE_INPUT_THREAD_GROUP_ID = 33, // Compute Shader Thread Group ID
    D3D11_SB_OPERAND_TYPE_INPUT_THREAD_ID_IN_GROUP = 34, // Compute Shader Thread ID In Thread Group
    D3D11_SB_OPERAND_TYPE_INPUT_COVERAGE_MASK = 35, // Pixel shader coverage mask input
    D3D11_SB_OPERAND_TYPE_INPUT_THREAD_ID_IN_GROUP_FLATTENED = 36, // Compute Shader Thread ID In Group Flattened to a 1D value.
    D3D11_SB_OPERAND_TYPE_INPUT_GS_INSTANCE_ID = 37, // Input GS instance ID
    D3D11_SB_OPERAND_TYPE_OUTPUT_DEPTH_GREATER_EQUAL = 38, // Output Depth, forced to be greater than or equal than current depth
    D3D11_SB_OPERAND_TYPE_OUTPUT_DEPTH_LESS_EQUAL    = 39, // Output Depth, forced to be less than or equal to current depth
    D3D11_SB_OPERAND_TYPE_CYCLE_COUNTER = 40, // Cycle counter
    D3D11_SB_OPERAND_TYPE_OUTPUT_STENCIL_REF = 41, // DX11 PS output stencil reference (scalar)
    D3D11_SB_OPERAND_TYPE_INNER_COVERAGE = 42, // DX11 PS input inner coverage (scalar)
} D3D10_SB_OPERAND_TYPE;
```

<a id="token-d3d10_sb_operand_index_dimension"></a>

### D3D10_SB_OPERAND_INDEX_DIMENSION

```cpp
typedef enum D3D10_SB_OPERAND_INDEX_DIMENSION
{
    D3D10_SB_OPERAND_INDEX_0D = 0, // e.g. Position
    D3D10_SB_OPERAND_INDEX_1D = 1, // Most common.  e.g. Temp registers.
    D3D10_SB_OPERAND_INDEX_2D = 2, // e.g. Geometry Program Input registers.
    D3D10_SB_OPERAND_INDEX_3D = 3, // 3D rarely if ever used.
} D3D10_SB_OPERAND_INDEX_DIMENSION;
```

<a id="token-d3d10_sb_operand_index_representation"></a>

### D3D10_SB_OPERAND_INDEX_REPRESENTATION

```cpp
typedef enum D3D10_SB_OPERAND_INDEX_REPRESENTATION
{
    D3D10_SB_OPERAND_INDEX_IMMEDIATE32               = 0, // Extra DWORD
    D3D10_SB_OPERAND_INDEX_IMMEDIATE64               = 1, // 2 Extra DWORDs
                                                     //   (HI32:LO32)
    D3D10_SB_OPERAND_INDEX_RELATIVE                  = 2, // Extra operand
    D3D10_SB_OPERAND_INDEX_IMMEDIATE32_PLUS_RELATIVE = 3, // Extra DWORD followed by
                                                     //   extra operand
    D3D10_SB_OPERAND_INDEX_IMMEDIATE64_PLUS_RELATIVE = 4, // 2 Extra DWORDS
                                                     //   (HI32:LO32) followed
                                                     //   by extra operand
} D3D10_SB_OPERAND_INDEX_REPRESENTATION;
```

`D3D10_SB_OPERAND_INDEX_IMMEDIATE64` and `D3D10_SB_OPERAND_INDEX_IMMEDIATE64_PLUS_RELATIVE` are unused format definitions. They are not valid operand forms in Shader Models 4.0 through 5.1.

<a id="token-d3d10_sb_extended_operand_type"></a>

### D3D10_SB_EXTENDED_OPERAND_TYPE

```cpp
typedef enum D3D10_SB_EXTENDED_OPERAND_TYPE
{
    D3D10_SB_EXTENDED_OPERAND_EMPTY            = 0, // Might be used if this
                                               // enum is full and
                                               // further extended opcode
                                               // is needed.
    D3D10_SB_EXTENDED_OPERAND_MODIFIER         = 1,
} D3D10_SB_EXTENDED_OPERAND_TYPE;
```

<a id="token-d3d10_sb_operand_modifier"></a>

### D3D10_SB_OPERAND_MODIFIER

```cpp
typedef enum D3D10_SB_OPERAND_MODIFIER
{
    D3D10_SB_OPERAND_MODIFIER_NONE     = 0, // Nop.  This is the implied
                                             // default if the extended
                                             // operand is not present for
                                             // an operand for which source
                                             // modifiers are meaningful
    D3D10_SB_OPERAND_MODIFIER_NEG      = 1, // Negate
    D3D10_SB_OPERAND_MODIFIER_ABS      = 2, // Absolute value, abs()
    D3D10_SB_OPERAND_MODIFIER_ABSNEG   = 3, // -abs()
} D3D10_SB_OPERAND_MODIFIER;
```

<a id="token-d3d11_sb_operand_min_precision"></a>

### D3D11_SB_OPERAND_MIN_PRECISION

```cpp
typedef enum D3D11_SB_OPERAND_MIN_PRECISION
{
    D3D11_SB_OPERAND_MIN_PRECISION_DEFAULT    = 0, // Default precision
                                                       // for the shader model
    D3D11_SB_OPERAND_MIN_PRECISION_FLOAT_16   = 1, // Min 16 bit/component float
    D3D11_SB_OPERAND_MIN_PRECISION_FLOAT_2_8  = 2, // Min 10(2.8)bit/comp. float
    D3D11_SB_OPERAND_MIN_PRECISION_SINT_16    = 4, // Min 16 bit/comp. signed integer
    D3D11_SB_OPERAND_MIN_PRECISION_UINT_16    = 5, // Min 16 bit/comp. unsigned integer
} D3D11_SB_OPERAND_MIN_PRECISION;
```

<a id="token-d3d10_sb_sampler_mode"></a>

### D3D10_SB_SAMPLER_MODE

```cpp
typedef enum D3D10_SB_SAMPLER_MODE
{
    D3D10_SB_SAMPLER_MODE_DEFAULT      = 0,
    D3D10_SB_SAMPLER_MODE_COMPARISON   = 1,
    D3D10_SB_SAMPLER_MODE_MONO         = 2,
} D3D10_SB_SAMPLER_MODE;
```

<a id="token-d3d10_sb_constant_buffer_access_pattern"></a>

### D3D10_SB_CONSTANT_BUFFER_ACCESS_PATTERN

```cpp
typedef enum D3D10_SB_CONSTANT_BUFFER_ACCESS_PATTERN
{
    D3D10_SB_CONSTANT_BUFFER_IMMEDIATE_INDEXED  = 0,
    D3D10_SB_CONSTANT_BUFFER_DYNAMIC_INDEXED    = 1
} D3D10_SB_CONSTANT_BUFFER_ACCESS_PATTERN;
```

<a id="token-d3d11_sb_shader_message_id"></a>

### D3D11_SB_SHADER_MESSAGE_ID

```cpp
typedef enum D3D11_SB_SHADER_MESSAGE_ID
{
    D3D11_SB_SHADER_MESSAGE_ID_MESSAGE = 0x00200102,
    D3D11_SB_SHADER_MESSAGE_ID_ERROR = 0x00200103
} D3D11_SB_SHADER_MESSAGE_ID;
```

<a id="token-d3d11_sb_shader_message_format"></a>

### D3D11_SB_SHADER_MESSAGE_FORMAT

```cpp
typedef enum D3D11_SB_SHADER_MESSAGE_FORMAT
{
    // No formatting, just a text string.  Operands are ignored.
    D3D11_SB_SHADER_MESSAGE_FORMAT_ANSI_TEXT,
    // Format string follows C/C++ printf conventions.
    D3D11_SB_SHADER_MESSAGE_FORMAT_ANSI_PRINTF,
} D3D11_SB_SHADER_MESSAGE_FORMAT;
```

<a id="token-d3d11_sb_tessellator_domain"></a>

### D3D11_SB_TESSELLATOR_DOMAIN

```cpp
typedef enum D3D11_SB_TESSELLATOR_DOMAIN
{
    D3D11_SB_TESSELLATOR_DOMAIN_UNDEFINED = 0,
    D3D11_SB_TESSELLATOR_DOMAIN_ISOLINE   = 1,
    D3D11_SB_TESSELLATOR_DOMAIN_TRI       = 2,
    D3D11_SB_TESSELLATOR_DOMAIN_QUAD      = 3
} D3D11_SB_TESSELLATOR_DOMAIN;
```

<a id="token-d3d11_sb_tessellator_partitioning"></a>

### D3D11_SB_TESSELLATOR_PARTITIONING

```cpp
typedef enum D3D11_SB_TESSELLATOR_PARTITIONING
{
    D3D11_SB_TESSELLATOR_PARTITIONING_UNDEFINED       = 0,
    D3D11_SB_TESSELLATOR_PARTITIONING_INTEGER         = 1,
    D3D11_SB_TESSELLATOR_PARTITIONING_POW2            = 2,
    D3D11_SB_TESSELLATOR_PARTITIONING_FRACTIONAL_ODD  = 3,
    D3D11_SB_TESSELLATOR_PARTITIONING_FRACTIONAL_EVEN = 4
} D3D11_SB_TESSELLATOR_PARTITIONING;
```

<a id="token-d3d11_sb_tessellator_output_primitive"></a>

### D3D11_SB_TESSELLATOR_OUTPUT_PRIMITIVE

```cpp
typedef enum D3D11_SB_TESSELLATOR_OUTPUT_PRIMITIVE
{
    D3D11_SB_TESSELLATOR_OUTPUT_UNDEFINED     = 0,
    D3D11_SB_TESSELLATOR_OUTPUT_POINT         = 1,
    D3D11_SB_TESSELLATOR_OUTPUT_LINE          = 2,
    D3D11_SB_TESSELLATOR_OUTPUT_TRIANGLE_CW   = 3,
    D3D11_SB_TESSELLATOR_OUTPUT_TRIANGLE_CCW  = 4
} D3D11_SB_TESSELLATOR_OUTPUT_PRIMITIVE;
```

<a id="token-d3d10_sb_interpolation_mode"></a>

### D3D10_SB_INTERPOLATION_MODE

```cpp
typedef enum D3D10_SB_INTERPOLATION_MODE
{
    D3D10_SB_INTERPOLATION_UNDEFINED = 0,
    D3D10_SB_INTERPOLATION_CONSTANT = 1,
    D3D10_SB_INTERPOLATION_LINEAR = 2,
    D3D10_SB_INTERPOLATION_LINEAR_CENTROID = 3,
    D3D10_SB_INTERPOLATION_LINEAR_NOPERSPECTIVE = 4,
    D3D10_SB_INTERPOLATION_LINEAR_NOPERSPECTIVE_CENTROID = 5,
    D3D10_SB_INTERPOLATION_LINEAR_SAMPLE = 6, // DX10.1
    D3D10_SB_INTERPOLATION_LINEAR_NOPERSPECTIVE_SAMPLE = 7, // DX10.1
} D3D10_SB_INTERPOLATION_MODE;
```

<a id="token-d3d10_sb_primitive_topology"></a>

### D3D10_SB_PRIMITIVE_TOPOLOGY

```cpp
typedef enum D3D10_SB_PRIMITIVE_TOPOLOGY
{
    D3D10_SB_PRIMITIVE_TOPOLOGY_UNDEFINED = 0,
    D3D10_SB_PRIMITIVE_TOPOLOGY_POINTLIST = 1,
    D3D10_SB_PRIMITIVE_TOPOLOGY_LINELIST = 2,
    D3D10_SB_PRIMITIVE_TOPOLOGY_LINESTRIP = 3,
    D3D10_SB_PRIMITIVE_TOPOLOGY_TRIANGLELIST = 4,
    D3D10_SB_PRIMITIVE_TOPOLOGY_TRIANGLESTRIP = 5,
    // 6 is reserved for legacy triangle fans
    // Adjacency values should be equal to (0x8 | non-adjacency):
    D3D10_SB_PRIMITIVE_TOPOLOGY_LINELIST_ADJ = 10,
    D3D10_SB_PRIMITIVE_TOPOLOGY_LINESTRIP_ADJ = 11,
    D3D10_SB_PRIMITIVE_TOPOLOGY_TRIANGLELIST_ADJ = 12,
    D3D10_SB_PRIMITIVE_TOPOLOGY_TRIANGLESTRIP_ADJ = 13,
} D3D10_SB_PRIMITIVE_TOPOLOGY;
```

<a id="token-d3d10_sb_primitive"></a>

### D3D10_SB_PRIMITIVE

```cpp
typedef enum D3D10_SB_PRIMITIVE
{
    D3D10_SB_PRIMITIVE_UNDEFINED = 0,
    D3D10_SB_PRIMITIVE_POINT = 1,
    D3D10_SB_PRIMITIVE_LINE = 2,
    D3D10_SB_PRIMITIVE_TRIANGLE = 3,
    // Adjacency values should be equal to (0x4 | non-adjacency):
    D3D10_SB_PRIMITIVE_LINE_ADJ = 6,
    D3D10_SB_PRIMITIVE_TRIANGLE_ADJ = 7,
    D3D11_SB_PRIMITIVE_1_CONTROL_POINT_PATCH = 8,
    D3D11_SB_PRIMITIVE_2_CONTROL_POINT_PATCH = 9,
    D3D11_SB_PRIMITIVE_3_CONTROL_POINT_PATCH = 10,
    D3D11_SB_PRIMITIVE_4_CONTROL_POINT_PATCH = 11,
    D3D11_SB_PRIMITIVE_5_CONTROL_POINT_PATCH = 12,
    D3D11_SB_PRIMITIVE_6_CONTROL_POINT_PATCH = 13,
    D3D11_SB_PRIMITIVE_7_CONTROL_POINT_PATCH = 14,
    D3D11_SB_PRIMITIVE_8_CONTROL_POINT_PATCH = 15,
    D3D11_SB_PRIMITIVE_9_CONTROL_POINT_PATCH = 16,
    D3D11_SB_PRIMITIVE_10_CONTROL_POINT_PATCH = 17,
    D3D11_SB_PRIMITIVE_11_CONTROL_POINT_PATCH = 18,
    D3D11_SB_PRIMITIVE_12_CONTROL_POINT_PATCH = 19,
    D3D11_SB_PRIMITIVE_13_CONTROL_POINT_PATCH = 20,
    D3D11_SB_PRIMITIVE_14_CONTROL_POINT_PATCH = 21,
    D3D11_SB_PRIMITIVE_15_CONTROL_POINT_PATCH = 22,
    D3D11_SB_PRIMITIVE_16_CONTROL_POINT_PATCH = 23,
    D3D11_SB_PRIMITIVE_17_CONTROL_POINT_PATCH = 24,
    D3D11_SB_PRIMITIVE_18_CONTROL_POINT_PATCH = 25,
    D3D11_SB_PRIMITIVE_19_CONTROL_POINT_PATCH = 26,
    D3D11_SB_PRIMITIVE_20_CONTROL_POINT_PATCH = 27,
    D3D11_SB_PRIMITIVE_21_CONTROL_POINT_PATCH = 28,
    D3D11_SB_PRIMITIVE_22_CONTROL_POINT_PATCH = 29,
    D3D11_SB_PRIMITIVE_23_CONTROL_POINT_PATCH = 30,
    D3D11_SB_PRIMITIVE_24_CONTROL_POINT_PATCH = 31,
    D3D11_SB_PRIMITIVE_25_CONTROL_POINT_PATCH = 32,
    D3D11_SB_PRIMITIVE_26_CONTROL_POINT_PATCH = 33,
    D3D11_SB_PRIMITIVE_27_CONTROL_POINT_PATCH = 34,
    D3D11_SB_PRIMITIVE_28_CONTROL_POINT_PATCH = 35,
    D3D11_SB_PRIMITIVE_29_CONTROL_POINT_PATCH = 36,
    D3D11_SB_PRIMITIVE_30_CONTROL_POINT_PATCH = 37,
    D3D11_SB_PRIMITIVE_31_CONTROL_POINT_PATCH = 38,
    D3D11_SB_PRIMITIVE_32_CONTROL_POINT_PATCH = 39,
} D3D10_SB_PRIMITIVE;
```

<a id="token-d3d10_sb_component_mask"></a>

### D3D10_SB_COMPONENT_MASK

```cpp
typedef enum D3D10_SB_COMPONENT_MASK
{
    D3D10_SB_COMPONENT_MASK_X = 1,
    D3D10_SB_COMPONENT_MASK_Y = 2,
    D3D10_SB_COMPONENT_MASK_Z = 4,
    D3D10_SB_COMPONENT_MASK_W = 8,
    D3D10_SB_COMPONENT_MASK_R = 1,
    D3D10_SB_COMPONENT_MASK_G = 2,
    D3D10_SB_COMPONENT_MASK_B = 4,
    D3D10_SB_COMPONENT_MASK_A = 8,
    D3D10_SB_COMPONENT_MASK_ALL = 15,
} D3D10_SB_COMPONENT_MASK;
```

<a id="token-d3d10_sb_name"></a>

### D3D10_SB_NAME

```cpp
typedef enum D3D10_SB_NAME
{
    D3D10_SB_NAME_UNDEFINED = 0,
    D3D10_SB_NAME_POSITION = 1,
    D3D10_SB_NAME_CLIP_DISTANCE = 2,
    D3D10_SB_NAME_CULL_DISTANCE = 3,
    D3D10_SB_NAME_RENDER_TARGET_ARRAY_INDEX = 4,
    D3D10_SB_NAME_VIEWPORT_ARRAY_INDEX = 5,
    D3D10_SB_NAME_VERTEX_ID = 6,
    D3D10_SB_NAME_PRIMITIVE_ID = 7,
    D3D10_SB_NAME_INSTANCE_ID = 8,
    D3D10_SB_NAME_IS_FRONT_FACE = 9,
    D3D10_SB_NAME_SAMPLE_INDEX = 10,
    // The following are added for D3D11
    D3D11_SB_NAME_FINAL_QUAD_U_EQ_0_EDGE_TESSFACTOR = 11,
    D3D11_SB_NAME_FINAL_QUAD_V_EQ_0_EDGE_TESSFACTOR = 12,
    D3D11_SB_NAME_FINAL_QUAD_U_EQ_1_EDGE_TESSFACTOR = 13,
    D3D11_SB_NAME_FINAL_QUAD_V_EQ_1_EDGE_TESSFACTOR = 14,
    D3D11_SB_NAME_FINAL_QUAD_U_INSIDE_TESSFACTOR = 15,
    D3D11_SB_NAME_FINAL_QUAD_V_INSIDE_TESSFACTOR = 16,
    D3D11_SB_NAME_FINAL_TRI_U_EQ_0_EDGE_TESSFACTOR = 17,
    D3D11_SB_NAME_FINAL_TRI_V_EQ_0_EDGE_TESSFACTOR = 18,
    D3D11_SB_NAME_FINAL_TRI_W_EQ_0_EDGE_TESSFACTOR = 19,
    D3D11_SB_NAME_FINAL_TRI_INSIDE_TESSFACTOR = 20,
    D3D11_SB_NAME_FINAL_LINE_DETAIL_TESSFACTOR = 21,
    D3D11_SB_NAME_FINAL_LINE_DENSITY_TESSFACTOR = 22,
} D3D10_SB_NAME;
```

<a id="token-d3d10_sb_resource_dimension"></a>

### D3D10_SB_RESOURCE_DIMENSION

```cpp
typedef enum D3D10_SB_RESOURCE_DIMENSION
{
    D3D10_SB_RESOURCE_DIMENSION_UNKNOWN = 0,
    D3D10_SB_RESOURCE_DIMENSION_BUFFER = 1,
    D3D10_SB_RESOURCE_DIMENSION_TEXTURE1D = 2,
    D3D10_SB_RESOURCE_DIMENSION_TEXTURE2D = 3,
    D3D10_SB_RESOURCE_DIMENSION_TEXTURE2DMS = 4,
    D3D10_SB_RESOURCE_DIMENSION_TEXTURE3D = 5,
    D3D10_SB_RESOURCE_DIMENSION_TEXTURECUBE = 6,
    D3D10_SB_RESOURCE_DIMENSION_TEXTURE1DARRAY = 7,
    D3D10_SB_RESOURCE_DIMENSION_TEXTURE2DARRAY = 8,
    D3D10_SB_RESOURCE_DIMENSION_TEXTURE2DMSARRAY = 9,
    D3D10_SB_RESOURCE_DIMENSION_TEXTURECUBEARRAY = 10,
    D3D11_SB_RESOURCE_DIMENSION_RAW_BUFFER = 11,
    D3D11_SB_RESOURCE_DIMENSION_STRUCTURED_BUFFER = 12,
} D3D10_SB_RESOURCE_DIMENSION;
```

<a id="token-d3d10_sb_resource_return_type"></a>

### D3D10_SB_RESOURCE_RETURN_TYPE

```cpp
typedef enum D3D10_SB_RESOURCE_RETURN_TYPE
{
    D3D10_SB_RETURN_TYPE_UNORM = 1,
    D3D10_SB_RETURN_TYPE_SNORM = 2,
    D3D10_SB_RETURN_TYPE_SINT = 3,
    D3D10_SB_RETURN_TYPE_UINT = 4,
    D3D10_SB_RETURN_TYPE_FLOAT = 5,
    D3D10_SB_RETURN_TYPE_MIXED = 6,
    D3D11_SB_RETURN_TYPE_DOUBLE = 7,
    D3D11_SB_RETURN_TYPE_CONTINUED = 8,
    D3D11_SB_RETURN_TYPE_UNUSED = 9,
} D3D10_SB_RESOURCE_RETURN_TYPE;
```

<a id="token-d3d10_sb_register_component_type"></a>

### D3D10_SB_REGISTER_COMPONENT_TYPE

```cpp
typedef enum D3D10_SB_REGISTER_COMPONENT_TYPE
{
    D3D10_SB_REGISTER_COMPONENT_UNKNOWN = 0,
    D3D10_SB_REGISTER_COMPONENT_UINT32 = 1,
    D3D10_SB_REGISTER_COMPONENT_SINT32 = 2,
    D3D10_SB_REGISTER_COMPONENT_FLOAT32 = 3
} D3D10_SB_REGISTER_COMPONENT_TYPE;
```

<a id="token-d3d10_sb_instruction_return_type"></a>

### D3D10_SB_INSTRUCTION_RETURN_TYPE

```cpp
typedef enum D3D10_SB_INSTRUCTION_RETURN_TYPE
{
    D3D10_SB_INSTRUCTION_RETURN_FLOAT      = 0,
    D3D10_SB_INSTRUCTION_RETURN_UINT       = 1
} D3D10_SB_INSTRUCTION_RETURN_TYPE;
```

<a id="register-model"></a>

## Registers, linkage and precision


The `t#`, `u#`, `s#` and `cb#` resource operands identify shader register bindings. The [root signature](binding.md#root-signatures) maps those bindings to descriptors or root arguments. SM5.1 declarations also identify the register space.


- [Temporary registers and indexable arrays](common-shader-internals.md#archive-7-3).
- [Double-precision register packing](common-shader-internals.md#dxbc-double-packing).
- [Immediate constants](common-shader-internals.md#archive-7-4), [constant buffers](common-shader-internals.md#archive-7-5) and [immediate constant buffers](common-shader-internals.md#archive-7-5-1).
- [Output type interpretation](common-shader-internals.md#archive-7-6) and [input/output linkage](common-shader-internals.md#archive-7-7).
- [Integer addressing](common-shader-internals.md#archive-7-8-6), [vector/scalar execution](common-shader-internals.md#archive-7-10) and [flow nesting limits](common-shader-internals.md#limitations-on-flow-control-and-subroutine-nesting).
- [Minimum precision](common-shader-internals.md#minimum-precision), [constant precision tags](common-shader-internals.md#archive-7-20-3-6) and [component swizzling](common-shader-internals.md#archive-7-20-3-7).

<a id="sm51-resource-ranges"></a>

## SM5.1 resource ranges

Each shader resource range has an ID (a name) in the shader
bytecode. For example, tex1 texture array becomes 'T1' in the shader
byte code. Giving unique IDs to each resource range allows two things:

- Unambiguously identify which resource range (see
    dcl_resource_texture2d) is being indexed in an instruction (see
    sample instruction).

- Attach set of attributes to the declaration, e.g., element type,
    stride size, raster operation mode, etc.

Note that the ID of the range is *not* related to the HLSL lower bound
declaration.

The order of reflection resource bindings and shader declaration
instructions is the same to aid in identifying the correspondence
between HLSL variables and bytecode IDs.

Each declaration instruction in SM5.1 uses a 3D operand to define: range
ID, lower and upper bounds. An additional token is emitted to specify
the register space. Other tokens may be emitted as well to convey
additional properties of the range, e.g., cbuffer or structured buffer
declaration instruction emits the size of the cbuffer or structure. The
[resource](#encoding-resource-declaration-non-multisampled),
[sampler](#encoding-sampler-declaration),
[constant buffer](#encoding-constant-buffer-declaration) and
[UAV declaration layouts](#encoding-typed-unordered-access-view-declaration)
define these fields.

SM5.1 instructions obtain resource attributes from their range declaration. Each range ID is unambiguously associated with one declaration that supplies the resource information. The resource-dimension and resource-return-type extended opcode tokens used by older encodings are not emitted for these SM5.1 references.

In non-declaration instructions, a resource operand for samplers, SRVs,
and UAVs is a 2D operand. The first index is a literal constant that
specifies the range ID. The second index represents the linearized value
of the index. The value is computed relative to the beginning of the
corresponding register space (*not* relative to the beginning of the
logical range) to better correlate with the root signature and to reduce
the driver compiler burden of adjusting the index.

A resource operand for CBVs is a 3D operand: literal ID of the range,
index of the cbuffer, offset into the particular instance of cbuffer.

[Descriptor table indexing](binding.md#table-indexing) defines the binding and non-uniform indexing rules.

An unbounded SM5.1 resource range uses `0xffffffff` as its inclusive upper-bound sentinel. For a bounded range, its size is `upperBound - lowerBound + 1`. The range ID identifies one declaration within its resource class.

<a id="system-values"></a>

## System values and stage signatures

The input/output declaration identifies the system value and its assigned register components. Dedicated operand kinds represent generated registers that are not ordinary signature elements. The stage references below define generation, interpolation, interpretation and limits.

| System value or output | Representation | Stage contract |
|---|---|---|
| `vertexID` | Signature system value | [vertexID](vertex-processing.md#vertex-id) |
| `primitiveID` | `vPrim` in HS/DS/GS, signature input in PS | [primitiveID](vertex-processing.md#primitive-id) |
| `instanceID` | Signature system value | [instanceID](vertex-processing.md#instance-id) |
| `SV_Coverage` input | [`vCoverage`](#coverage-inputs), dedicated scalar operand | [Input coverage](pixel-shaders.md#input-coverage) |
| `SV_Coverage` output | `oMask` | [Coverage output](pixel-shaders.md#output-coverage) |
| `SV_InnerCoverage` | [`vInnerCoverage`](#coverage-inputs), dedicated scalar operand | [Inner coverage](rasterization.md#conservative-innercoverage) requires `ps_5_0` or later and conservative rasterization Tier 3. Mutually exclusive with `SV_Coverage` input. |
| `SV_StencilRef` | `D3D11_SB_OPERAND_TYPE_OUTPUT_STENCIL_REF` | [Stencil-reference output](pixel-shaders.md#stencil-reference) |
| `isFrontFace` | Signature system value, constant interpolation | [isFrontFace](rasterization.md#front-face) |
| `sampleIndex` | Signature system value, sample-frequency input | [sampleIndex](pixel-shaders.md#sample-frequency) |
| `OutputControlPointID` | `vOutputControlPointID` | [OutputControlPointID](tessellation.md#hull-control-system-values) |
| `ForkInstanceID` | `vForkInstanceID` | [ForkInstanceID](tessellation.md#hull-fork-instances) |
| `JoinInstanceID` | `vJoinInstanceID` | [JoinInstanceID](tessellation.md#hull-join-instances) |
| `Domain` | `vDomain` | [Domain](tessellation.md#domain-system-values) |
| `ThreadID` | `vThreadID.xyz` | [ThreadID](compute.md#generated-identifiers) |
| `ThreadGroupID` | `vThreadGroupID.xyz` | [ThreadGroupID](compute.md#generated-identifiers) |
| `ThreadIDInGroup` | `vThreadIDInGroup.xyz` | [ThreadIDInGroup](compute.md#generated-identifiers) |
| `ThreadIDInGroupFlattened` | `vThreadIDInGroupFlattened` | [ThreadIDInGroupFlattened](compute.md#generated-identifiers) |
| `clipDistance` | Output/input system-value component declarations | [clipDistance](rasterization.md#clip-distances) |
| `cullDistance` | Output/input system-value component declarations | [cullDistance](rasterization.md#cull-distances) |
| `position` | System-value signature entry | [Rasterizer input](rasterization.md#clip-volume) and [pixel shader input](pixel-shaders.md#input-position) |
| `renderTargetArrayIndex` | System-value signature entry | [renderTargetArrayIndex](rasterization.md#render-target-selection) |
| `viewportArrayIndex` | System-value signature entry | [viewportArrayIndex](rasterization.md#viewport-selection) |
| `SV_Depth` | `oDepth` | [Pixel depth](pixel-shaders.md#depth-output) |
| `depthGreaterEqual` | `oDepthGE` | [depthGreaterEqual](pixel-shaders.md#conservative-depth) |
| `depthLessEqual` | `oDepthLE` | [depthLessEqual](pixel-shaders.md#conservative-depth) |
| `TessFactor` | Hull patch constant output / domain patch constant input | [TessFactor](tessellation.md#tessellation-factor-output) |
| `InsideTessFactor` | Hull patch constant output / domain patch constant input | [InsideTessFactor](tessellation.md#tessellation-factor-output) |
| Geometry shader output streams | Output registers (`o#`) associated with a declared stream | [Geometry stream output](geometry-shaders-and-stream-output.md#output-streams) |

<a id="family-22-18"></a>

## Source operand modifiers

[Common semantics](common-shader-internals.md#core-operations).

<a id="inst_MOD_ABS"></a>

### _abs

```text
Absolute value (_abs)
```

Take the absolute value of a source operand used in an
arithmetic operation.

#### Semantics

For single and double precision floating point instructions only,
the abs modifier forces the sign of the number(s)
on the source operand positive, including on INF values.  Applying abs
on NaN preserves NaN, although the particular NaN bit pattern
that results is not defined.

When _abs is combined with the [negate](#inst_MOD_NEGATE) modifier,
the combination forces the sign to be negative, as if the _abs
modifier is applied first, then the negate.

The instructions which support _abs list it as part of
their listing in this spec.

<a id="inst_MOD_NEGATE"></a>

### - (negate)

```text
Negate (-)
```

Flip the sign of the value of a source operand used in
an arithmetic operation.

#### Semantics

For single and double precision floating point instructions,
the negate modifier simply flips the sign of the number(s) in the
source operand, including on INF values.  Applying negate on NaN
preserves NaN, although the particular NaN bit pattern that results
is not defined.

For integer instructions, the negate modifier takes the 2's
complement of the number(s) in the source operand.

The instructions which support negate list it as part of
their listing in this spec.

<a id="family-22-19"></a>

## Instruction result modifiers

[Common semantics](numeric-and-data-rules.md#numeric-3-1).

<a id="inst_MOD_SAT"></a>

### _sat

```text
Saturate (_sat)
```

Clamp the result of a single or double precision floating point
arithmetic operation to [0.0f...1.0f] range.

#### Semantics

The saturate instruction result modifier performs the following
operation on the result value(s) from a floating point
arithmetic operation that has _sat applied to it:

```text
min(1.0f, max(0.0f, value))
```

where min() and max() in the above expression behave in the
way these instructions operate: [min](#inst_MIN),[max](#inst_MAX)
(or for double precision, [dmin](#inst_DMIN),[dmax](#inst_DMAX)).

sat(NaN) returns 0, by the rules for min and max.

The instructions which support _sat indicate this as part of
their listing in this spec.

<a id="inst_MOD_PRECISE"></a>

### precise (component mask)

```text
precise
```

Per-instruction disabling of Arithmetic Refactoring.

#### Semantics

When the [global shader flag](#inst_globalFlagsDCL) "REFACTORING_ALLOWED"
is present, individual component results of
individual instructions can be forced to remain precise/not-refactorable by
compilers/drivers.  So if component(s) of a mad instruction are tagged as
PRECISE, the hardware must execute a mad (or exact equivalent), and cannot
split it into a multiply followed by an add.  Conversely, a multiply followed
by an add, where either or both are flagged as PRECISE, cannot be merged
into a fused mad.

If "REFACTORING_ALLOWED" has not been specified, the precise modifier
is not allowed (not needed since everything is precise).

The precise modifier affects any operation, not just arithmetic.
As a subtle example consider an example sequence of instructions:

```text
(a) Write the value of the variable “foo” to memory address x
    in an Unordered Access View
(b)    ...
(c)    Read from memory address x in the UAV
```

Since there is a write and a read from the same address, if REFACTORING_ALLOWED
was present, the compiler or drivers can optimize away the read from memory
for (c) to just use the value of “foo” rather than reading from memory,
assuming there were no memory sync operations requested between
them (which would have prevented the optimization).  However,
if REFACTORING_ALLOWED is not declared for the shader, or if it is present
but the read (c) is marked as PRECISE, the compiler/drivers must
leave the read as is.  This can reveal a behavior difference between the
optimized version and the PRECISE version, because, for instance, if memory
address x happens to be out of bounds of the UAV, the write does not happen,
the read out of bounds has some other well defined behavior, and thus the
read will not produce “foo”.

<a id="opcode-index"></a>

## Instruction index

The index gives the opcode token value and its reference. The version family records introduction, not a device capability guarantee.

The Stages column identifies the D3D12 stages that use each opcode. **All** includes VS, HS, DS, GS, PS and CS. **Graphics** excludes CS. A dash marks historical opcodes unsupported in D3D12. The [shader profile](#profile-stage-availability), operands and instruction modifiers can further restrict use. For example, graphics shaders support only the `sync_uglobal` form of [`sync`](#inst_SYNC).

In a [hull shader](tessellation.md#dxbc-hull-processing), executable instructions run in the control point, fork or join phases. The [declarations section](tessellation.md#hull-state) contains no executable instructions. Some restrictions depend on the operand rather than the opcode. For example, `dcl_input` can declare [`vOutputControlPointID`](#inst_DCL_INPUT_OUTPUTCONTROLPOINTID) only in the control point phase, [`vForkInstanceID`](#inst_DCL_INPUT_FORKINSTANCEID) only in a fork phase and [`vJoinInstanceID`](#inst_DCL_INPUT_JOININSTANCEID) only in a join phase.

| Token | Opcode enum | Introduced in | Stages | Instruction reference |
|---|---|---|---|---|
| 0 | `D3D10_SB_OPCODE_ADD` | 4.0 | All | [add](#inst_ADD) |
| 1 | `D3D10_SB_OPCODE_AND` | 4.0 | All | [and](#inst_AND) |
| 2 | `D3D10_SB_OPCODE_BREAK` | 4.0 | All | [break](#inst_BREAK) |
| 3 | `D3D10_SB_OPCODE_BREAKC` | 4.0 | All | [breakc](#inst_BREAK_CONDITION) |
| 4 | `D3D10_SB_OPCODE_CALL` | 4.0 | All | [call](#inst_CALL) |
| 5 | `D3D10_SB_OPCODE_CALLC` | 4.0 | All | [callc](#inst_CALL_CONDITION) |
| 6 | `D3D10_SB_OPCODE_CASE` | 4.0 | All | [case](#inst_CASE) |
| 7 | `D3D10_SB_OPCODE_CONTINUE` | 4.0 | All | [continue](#inst_CONTINUE) |
| 8 | `D3D10_SB_OPCODE_CONTINUEC` | 4.0 | All | [continuec](#inst_CONTINUE_CONDITION) |
| 9 | `D3D10_SB_OPCODE_CUT` | 4.0 | GS | [cut](#inst_CUT) |
| 10 | `D3D10_SB_OPCODE_DEFAULT` | 4.0 | All | [default](#inst_DEFAULT) |
| 11 | `D3D10_SB_OPCODE_DERIV_RTX` | 4.0 | PS | [deriv_rtx](#legacy-derivatives) |
| 12 | `D3D10_SB_OPCODE_DERIV_RTY` | 4.0 | PS | [deriv_rty](#legacy-derivatives) |
| 13 | `D3D10_SB_OPCODE_DISCARD` | 4.0 | PS | [discard](#inst_DISCARD) |
| 14 | `D3D10_SB_OPCODE_DIV` | 4.0 | All | [div](#inst_DIV) |
| 15 | `D3D10_SB_OPCODE_DP2` | 4.0 | All | [dp2](#inst_DP2) |
| 16 | `D3D10_SB_OPCODE_DP3` | 4.0 | All | [dp3](#inst_DP3) |
| 17 | `D3D10_SB_OPCODE_DP4` | 4.0 | All | [dp4](#inst_DP4) |
| 18 | `D3D10_SB_OPCODE_ELSE` | 4.0 | All | [else](#inst_ELSE) |
| 19 | `D3D10_SB_OPCODE_EMIT` | 4.0 | GS | [emit](#inst_EMIT) |
| 20 | `D3D10_SB_OPCODE_EMITTHENCUT` | 4.0 | GS | [emitthencut](#inst_EMITTHENCUT) |
| 21 | `D3D10_SB_OPCODE_ENDIF` | 4.0 | All | [endif](#inst_ENDIF) |
| 22 | `D3D10_SB_OPCODE_ENDLOOP` | 4.0 | All | [endloop](#inst_ENDLOOP) |
| 23 | `D3D10_SB_OPCODE_ENDSWITCH` | 4.0 | All | [endswitch](#inst_ENDSWITCH) |
| 24 | `D3D10_SB_OPCODE_EQ` | 4.0 | All | [eq](#inst_EQ) |
| 25 | `D3D10_SB_OPCODE_EXP` | 4.0 | All | [exp](#inst_EXP) |
| 26 | `D3D10_SB_OPCODE_FRC` | 4.0 | All | [frc](#inst_FRC) |
| 27 | `D3D10_SB_OPCODE_FTOI` | 4.0 | All | [ftoi](#inst_FTOI) |
| 28 | `D3D10_SB_OPCODE_FTOU` | 4.0 | All | [ftou](#inst_FTOU) |
| 29 | `D3D10_SB_OPCODE_GE` | 4.0 | All | [ge](#inst_GE) |
| 30 | `D3D10_SB_OPCODE_IADD` | 4.0 | All | [iadd](#inst_IADD) |
| 31 | `D3D10_SB_OPCODE_IF` | 4.0 | All | [if](#inst_IF_CONDITION) |
| 32 | `D3D10_SB_OPCODE_IEQ` | 4.0 | All | [ieq](#inst_IEQ) |
| 33 | `D3D10_SB_OPCODE_IGE` | 4.0 | All | [ige](#inst_IGE) |
| 34 | `D3D10_SB_OPCODE_ILT` | 4.0 | All | [ilt](#inst_ILT) |
| 35 | `D3D10_SB_OPCODE_IMAD` | 4.0 | All | [imad](#inst_IMAD) |
| 36 | `D3D10_SB_OPCODE_IMAX` | 4.0 | All | [imax](#inst_IMAX) |
| 37 | `D3D10_SB_OPCODE_IMIN` | 4.0 | All | [imin](#inst_IMIN) |
| 38 | `D3D10_SB_OPCODE_IMUL` | 4.0 | All | [imul](#inst_IMUL) |
| 39 | `D3D10_SB_OPCODE_INE` | 4.0 | All | [ine](#inst_INE) |
| 40 | `D3D10_SB_OPCODE_INEG` | 4.0 | All | [ineg](#inst_INEG) |
| 41 | `D3D10_SB_OPCODE_ISHL` | 4.0 | All | [ishl](#inst_ISHL) |
| 42 | `D3D10_SB_OPCODE_ISHR` | 4.0 | All | [ishr](#inst_ISHR) |
| 43 | `D3D10_SB_OPCODE_ITOF` | 4.0 | All | [itof](#inst_ITOF) |
| 44 | `D3D10_SB_OPCODE_LABEL` | 4.0 | All | [label](#inst_LABEL) |
| 45 | `D3D10_SB_OPCODE_LD` | 4.0 | All | [ld](#inst_LD) |
| 46 | `D3D10_SB_OPCODE_LD_MS` | 4.0 | All | [ld_ms](#inst_LD2DMS) |
| 47 | `D3D10_SB_OPCODE_LOG` | 4.0 | All | [log](#inst_LOG) |
| 48 | `D3D10_SB_OPCODE_LOOP` | 4.0 | All | [loop](#inst_LOOP) |
| 49 | `D3D10_SB_OPCODE_LT` | 4.0 | All | [lt](#inst_LT) |
| 50 | `D3D10_SB_OPCODE_MAD` | 4.0 | All | [mad](#inst_MAD) |
| 51 | `D3D10_SB_OPCODE_MIN` | 4.0 | All | [min](#inst_MIN) |
| 52 | `D3D10_SB_OPCODE_MAX` | 4.0 | All | [max](#inst_MAX) |
| 53 | `D3D10_SB_OPCODE_CUSTOMDATA` | 4.0 | All | [customdata](#encoding-custom-data-block-format) |
| 54 | `D3D10_SB_OPCODE_MOV` | 4.0 | All | [mov](#inst_MOV) |
| 55 | `D3D10_SB_OPCODE_MOVC` | 4.0 | All | [movc](#inst_MOVC) |
| 56 | `D3D10_SB_OPCODE_MUL` | 4.0 | All | [mul](#inst_MUL) |
| 57 | `D3D10_SB_OPCODE_NE` | 4.0 | All | [ne](#inst_NE) |
| 58 | `D3D10_SB_OPCODE_NOP` | 4.0 | All | [nop](#inst_NOP) |
| 59 | `D3D10_SB_OPCODE_NOT` | 4.0 | All | [not](#inst_NOT) |
| 60 | `D3D10_SB_OPCODE_OR` | 4.0 | All | [or](#inst_OR) |
| 61 | `D3D10_SB_OPCODE_RESINFO` | 4.0 | All | [resinfo](#inst_RESINFO) |
| 62 | `D3D10_SB_OPCODE_RET` | 4.0 | All | [ret](#inst_RET) |
| 63 | `D3D10_SB_OPCODE_RETC` | 4.0 | All | [retc](#inst_RET_CONDITION) |
| 64 | `D3D10_SB_OPCODE_ROUND_NE` | 4.0 | All | [round_ne](#inst_ROUND_NE) |
| 65 | `D3D10_SB_OPCODE_ROUND_NI` | 4.0 | All | [round_ni](#inst_ROUND_NI) |
| 66 | `D3D10_SB_OPCODE_ROUND_PI` | 4.0 | All | [round_pi](#inst_ROUND_PI) |
| 67 | `D3D10_SB_OPCODE_ROUND_Z` | 4.0 | All | [round_z](#inst_ROUND_Z) |
| 68 | `D3D10_SB_OPCODE_RSQ` | 4.0 | All | [rsq](#inst_RSQ) |
| 69 | `D3D10_SB_OPCODE_SAMPLE` | 4.0 | PS | [sample](#inst_SAMPLE) |
| 70 | `D3D10_SB_OPCODE_SAMPLE_C` | 4.0 | PS | [sample_c](#inst_SAMPLE_C) |
| 71 | `D3D10_SB_OPCODE_SAMPLE_C_LZ` | 4.0 | All | [sample_c_lz](#inst_SAMPLE_C_LZ) |
| 72 | `D3D10_SB_OPCODE_SAMPLE_L` | 4.0 | All | [sample_l](#inst_SAMPLE_L) |
| 73 | `D3D10_SB_OPCODE_SAMPLE_D` | 4.0 | All | [sample_d](#inst_SAMPLE_D) |
| 74 | `D3D10_SB_OPCODE_SAMPLE_B` | 4.0 | PS | [sample_b](#inst_SAMPLE_B) |
| 75 | `D3D10_SB_OPCODE_SQRT` | 4.0 | All | [sqrt](#inst_SQRT) |
| 76 | `D3D10_SB_OPCODE_SWITCH` | 4.0 | All | [switch](#inst_SWITCH) |
| 77 | `D3D10_SB_OPCODE_SINCOS` | 4.0 | All | [sincos](#inst_SINCOS) |
| 78 | `D3D10_SB_OPCODE_UDIV` | 4.0 | All | [udiv](#inst_UDIV) |
| 79 | `D3D10_SB_OPCODE_ULT` | 4.0 | All | [ult](#inst_ULT) |
| 80 | `D3D10_SB_OPCODE_UGE` | 4.0 | All | [uge](#inst_UGE) |
| 81 | `D3D10_SB_OPCODE_UMUL` | 4.0 | All | [umul](#inst_UMUL) |
| 82 | `D3D10_SB_OPCODE_UMAD` | 4.0 | All | [umad](#inst_UMAD) |
| 83 | `D3D10_SB_OPCODE_UMAX` | 4.0 | All | [umax](#inst_UMAX) |
| 84 | `D3D10_SB_OPCODE_UMIN` | 4.0 | All | [umin](#inst_UMIN) |
| 85 | `D3D10_SB_OPCODE_USHR` | 4.0 | All | [ushr](#inst_USHR) |
| 86 | `D3D10_SB_OPCODE_UTOF` | 4.0 | All | [utof](#inst_UTOF) |
| 87 | `D3D10_SB_OPCODE_XOR` | 4.0 | All | [xor](#inst_XOR) |
| 88 | `D3D10_SB_OPCODE_DCL_RESOURCE` | 4.0 | All | [dcl_resource](#inst_tDCL) |
| 89 | `D3D10_SB_OPCODE_DCL_CONSTANT_BUFFER` | 4.0 | All | [dcl_constant_buffer](#inst_cbDCL) |
| 90 | `D3D10_SB_OPCODE_DCL_SAMPLER` | 4.0 | All | [dcl_sampler](#inst_sDCL) |
| 91 | `D3D10_SB_OPCODE_DCL_INDEX_RANGE` | 4.0 | Graphics | [dcl_index_range](#inst_indexRange) |
| 92 | `D3D10_SB_OPCODE_DCL_GS_OUTPUT_PRIMITIVE_TOPOLOGY` | 4.0 | GS | [dcl_gs_output_primitive_topology](#inst_outputTopologyDCL) |
| 93 | `D3D10_SB_OPCODE_DCL_GS_INPUT_PRIMITIVE` | 4.0 | GS | [dcl_gs_input_primitive](#inst_inputPrimitiveDCL) |
| 94 | `D3D10_SB_OPCODE_DCL_MAX_OUTPUT_VERTEX_COUNT` | 4.0 | GS | [dcl_max_output_vertex_count](#inst_maxOutputVertexCount) |
| 95 | `D3D10_SB_OPCODE_DCL_INPUT` | 4.0 | All | [dcl_input](#inst_vDCL) |
| 96 | `D3D10_SB_OPCODE_DCL_INPUT_SGV` | 4.0 | All | [dcl_input_sgv](#inst_vDCL_SV) |
| 97 | `D3D10_SB_OPCODE_DCL_INPUT_SIV` | 4.0 | VS, HS, DS, GS | [dcl_input_siv](#inst_vDCL_SV) |
| 98 | `D3D10_SB_OPCODE_DCL_INPUT_PS` | 4.0 | PS | [dcl_input_ps](#inst_vDCL) |
| 99 | `D3D10_SB_OPCODE_DCL_INPUT_PS_SGV` | 4.0 | PS | [dcl_input_ps_sgv](#inst_vDCL_SV) |
| 100 | `D3D10_SB_OPCODE_DCL_INPUT_PS_SIV` | 4.0 | PS | [dcl_input_ps_siv](#inst_vDCL_SV) |
| 101 | `D3D10_SB_OPCODE_DCL_OUTPUT` | 4.0 | Graphics | [dcl_output](#inst_oDCL) |
| 102 | `D3D10_SB_OPCODE_DCL_OUTPUT_SGV` | 4.0 | GS | [dcl_output_sgv](#inst_oDCL_SGV) |
| 103 | `D3D10_SB_OPCODE_DCL_OUTPUT_SIV` | 4.0 | VS, HS, DS, GS | [dcl_output_siv](#inst_oDCL_SIV) |
| 104 | `D3D10_SB_OPCODE_DCL_TEMPS` | 4.0 | All | [dcl_temps](#inst_tempDCL) |
| 105 | `D3D10_SB_OPCODE_DCL_INDEXABLE_TEMP` | 4.0 | All | [dcl_indexable_temp](#inst_indexableTempDCL) |
| 106 | `D3D10_SB_OPCODE_DCL_GLOBAL_FLAGS` | 4.0 | All | [dcl_global_flags](#inst_globalFlagsDCL) |
| 108 | `D3D10_1_SB_OPCODE_LOD` | 4.1 | PS | [lod](#inst_LOD) |
| 109 | `D3D10_1_SB_OPCODE_GATHER4` | 4.1 | All | [gather4](#inst_GATHER4) |
| 110 | `D3D10_1_SB_OPCODE_SAMPLE_POS` | 4.1 | All | [sample_pos](#inst_SAMPLEPOS) |
| 111 | `D3D10_1_SB_OPCODE_SAMPLE_INFO` | 4.1 | All | [sample_info](#inst_SAMPLEINFO) |
| 113 | `D3D11_SB_OPCODE_HS_DECLS` | 5.0 | HS declarations | [hs_decls](#inst_HS_DECLS) |
| 114 | `D3D11_SB_OPCODE_HS_CONTROL_POINT_PHASE` | 5.0 | HS control point | [hs_control_point_phase](#inst_HS_CONTROL_POINT_PHASE) |
| 115 | `D3D11_SB_OPCODE_HS_FORK_PHASE` | 5.0 | HS fork | [hs_fork_phase](#inst_HS_FORK_PHASE) |
| 116 | `D3D11_SB_OPCODE_HS_JOIN_PHASE` | 5.0 | HS join | [hs_join_phase](#inst_HS_JOIN_PHASE) |
| 117 | `D3D11_SB_OPCODE_EMIT_STREAM` | 5.0 | GS | [emit_stream](#inst_EMIT_STREAM) |
| 118 | `D3D11_SB_OPCODE_CUT_STREAM` | 5.0 | GS | [cut_stream](#inst_CUT_STREAM) |
| 119 | `D3D11_SB_OPCODE_EMITTHENCUT_STREAM` | 5.0 | GS | [emitthencut_stream](#inst_EMITTHENCUT_STREAM) |
| 120 | `D3D11_SB_OPCODE_INTERFACE_CALL` | 5.0 | - | [interface_call](#inst_FCALL) |
| 121 | `D3D11_SB_OPCODE_BUFINFO` | 5.0 | All | [bufinfo](#inst_BUFINFO) |
| 122 | `D3D11_SB_OPCODE_DERIV_RTX_COARSE` | 5.0 | PS | [deriv_rtx_coarse](#inst_DERIV_RTX_COARSE) |
| 123 | `D3D11_SB_OPCODE_DERIV_RTX_FINE` | 5.0 | PS | [deriv_rtx_fine](#inst_DERIV_RTX_FINE) |
| 124 | `D3D11_SB_OPCODE_DERIV_RTY_COARSE` | 5.0 | PS | [deriv_rty_coarse](#inst_DERIV_RTY_COARSE) |
| 125 | `D3D11_SB_OPCODE_DERIV_RTY_FINE` | 5.0 | PS | [deriv_rty_fine](#inst_DERIV_RTY_FINE) |
| 126 | `D3D11_SB_OPCODE_GATHER4_C` | 5.0 | All | [gather4_c](#inst_GATHER4_C) |
| 127 | `D3D11_SB_OPCODE_GATHER4_PO` | 5.0 | All | [gather4_po](#inst_GATHER4_PO) |
| 128 | `D3D11_SB_OPCODE_GATHER4_PO_C` | 5.0 | All | [gather4_po_c](#inst_GATHER4_PO_C) |
| 129 | `D3D11_SB_OPCODE_RCP` | 5.0 | All | [rcp](#inst_RCP) |
| 130 | `D3D11_SB_OPCODE_F32TOF16` | 5.0 | All | [f32tof16](#inst_F32TOF16) |
| 131 | `D3D11_SB_OPCODE_F16TOF32` | 5.0 | All | [f16tof32](#inst_F16TOF32) |
| 132 | `D3D11_SB_OPCODE_UADDC` | 5.0 | All | [uaddc](#inst_UADDC) |
| 133 | `D3D11_SB_OPCODE_USUBB` | 5.0 | All | [usubb](#inst_USUBB) |
| 134 | `D3D11_SB_OPCODE_COUNTBITS` | 5.0 | All | [countbits](#inst_COUNTBITS) |
| 135 | `D3D11_SB_OPCODE_FIRSTBIT_HI` | 5.0 | All | [firstbit_hi](#inst_FIRSTBIT) |
| 136 | `D3D11_SB_OPCODE_FIRSTBIT_LO` | 5.0 | All | [firstbit_lo](#inst_FIRSTBIT) |
| 137 | `D3D11_SB_OPCODE_FIRSTBIT_SHI` | 5.0 | All | [firstbit_shi](#inst_FIRSTBIT) |
| 138 | `D3D11_SB_OPCODE_UBFE` | 5.0 | All | [ubfe](#inst_UBFE) |
| 139 | `D3D11_SB_OPCODE_IBFE` | 5.0 | All | [ibfe](#inst_IBFE) |
| 140 | `D3D11_SB_OPCODE_BFI` | 5.0 | All | [bfi](#inst_BFI) |
| 141 | `D3D11_SB_OPCODE_BFREV` | 5.0 | All | [bfrev](#inst_BFREV) |
| 142 | `D3D11_SB_OPCODE_SWAPC` | 5.0 | All | [swapc](#inst_SWAPC) |
| 143 | `D3D11_SB_OPCODE_DCL_STREAM` | 5.0 | GS | [dcl_stream](#inst_DCL_STREAM) |
| 144 | `D3D11_SB_OPCODE_DCL_FUNCTION_BODY` | 5.0 | - | [dcl_function_body](#inst_DCL_FUNCTION_BODY) |
| 145 | `D3D11_SB_OPCODE_DCL_FUNCTION_TABLE` | 5.0 | - | [dcl_function_table](#inst_DCL_FUNCTION_TABLE) |
| 146 | `D3D11_SB_OPCODE_DCL_INTERFACE` | 5.0 | - | [dcl_interface](#inst_DCL_INTERFACE) |
| 147 | `D3D11_SB_OPCODE_DCL_INPUT_CONTROL_POINT_COUNT` | 5.0 | HS declarations, DS | [dcl_input_control_point_count](#inst_DCL_INPUT_CONTROL_POINT_COUNT) |
| 148 | `D3D11_SB_OPCODE_DCL_OUTPUT_CONTROL_POINT_COUNT` | 5.0 | HS declarations | [dcl_output_control_point_count](#inst_DCL_OUTPUT_CONTROL_POINT_COUNT) |
| 149 | `D3D11_SB_OPCODE_DCL_TESS_DOMAIN` | 5.0 | HS declarations, DS | [dcl_tess_domain](#inst_DCL_TESSELLATOR_DOMAIN) |
| 150 | `D3D11_SB_OPCODE_DCL_TESS_PARTITIONING` | 5.0 | HS declarations | [dcl_tess_partitioning](#inst_DCL_TESSELLATOR_PARTITIONING) |
| 151 | `D3D11_SB_OPCODE_DCL_TESS_OUTPUT_PRIMITIVE` | 5.0 | HS declarations | [dcl_tess_output_primitive](#inst_DCL_TESSELLATOR_OUTPUT_PRIMITIVE) |
| 152 | `D3D11_SB_OPCODE_DCL_HS_MAX_TESSFACTOR` | 5.0 | HS declarations | [dcl_hs_max_tessfactor](#inst_DCL_MAX_TESSFACTOR) |
| 153 | `D3D11_SB_OPCODE_DCL_HS_FORK_PHASE_INSTANCE_COUNT` | 5.0 | HS fork | [dcl_hs_fork_phase_instance_count](#inst_DCL_HS_FORK_PHASE_INSTANCE_COUNT) |
| 154 | `D3D11_SB_OPCODE_DCL_HS_JOIN_PHASE_INSTANCE_COUNT` | 5.0 | HS join | [dcl_hs_join_phase_instance_count](#inst_DCL_HS_JOIN_PHASE_INSTANCE_COUNT) |
| 155 | `D3D11_SB_OPCODE_DCL_THREAD_GROUP` | 5.0 | CS | [dcl_thread_group](#inst_threadGroupDCL) |
| 156 | `D3D11_SB_OPCODE_DCL_UNORDERED_ACCESS_VIEW_TYPED` | 5.0 | All | [dcl_unordered_access_view_typed](#inst_uDCLTyped) |
| 157 | `D3D11_SB_OPCODE_DCL_UNORDERED_ACCESS_VIEW_RAW` | 5.0 | All | [dcl_unordered_access_view_raw](#inst_uDCLRaw) |
| 158 | `D3D11_SB_OPCODE_DCL_UNORDERED_ACCESS_VIEW_STRUCTURED` | 5.0 | All | [dcl_unordered_access_view_structured](#inst_uDCLStructured) |
| 159 | `D3D11_SB_OPCODE_DCL_THREAD_GROUP_SHARED_MEMORY_RAW` | 5.0 | CS | [dcl_thread_group_shared_memory_raw](#inst_gDCLRaw) |
| 160 | `D3D11_SB_OPCODE_DCL_THREAD_GROUP_SHARED_MEMORY_STRUCTURED` | 5.0 | CS | [dcl_thread_group_shared_memory_structured](#inst_gDCLStructured) |
| 161 | `D3D11_SB_OPCODE_DCL_RESOURCE_RAW` | 5.0 | All | [dcl_resource_raw](#inst_tDCLRaw) |
| 162 | `D3D11_SB_OPCODE_DCL_RESOURCE_STRUCTURED` | 5.0 | All | [dcl_resource_structured](#inst_tDCLStructured) |
| 163 | `D3D11_SB_OPCODE_LD_UAV_TYPED` | 5.0 | All | [ld_uav_typed](#inst_LD_UAV_TYPED) |
| 164 | `D3D11_SB_OPCODE_STORE_UAV_TYPED` | 5.0 | All | [store_uav_typed](#inst_STORE_UAV_TYPED) |
| 165 | `D3D11_SB_OPCODE_LD_RAW` | 5.0 | All | [ld_raw](#inst_LD_RAW) |
| 166 | `D3D11_SB_OPCODE_STORE_RAW` | 5.0 | All | [store_raw](#inst_STORE_RAW) |
| 167 | `D3D11_SB_OPCODE_LD_STRUCTURED` | 5.0 | All | [ld_structured](#inst_LD_STRUCTURED) |
| 168 | `D3D11_SB_OPCODE_STORE_STRUCTURED` | 5.0 | All | [store_structured](#inst_STORE_STRUCTURED) |
| 169 | `D3D11_SB_OPCODE_ATOMIC_AND` | 5.0 | All | [atomic_and](#inst_ATOMIC_AND) |
| 170 | `D3D11_SB_OPCODE_ATOMIC_OR` | 5.0 | All | [atomic_or](#inst_ATOMIC_OR) |
| 171 | `D3D11_SB_OPCODE_ATOMIC_XOR` | 5.0 | All | [atomic_xor](#inst_ATOMIC_XOR) |
| 172 | `D3D11_SB_OPCODE_ATOMIC_CMP_STORE` | 5.0 | All | [atomic_cmp_store](#inst_ATOMIC_CMP_STORE) |
| 173 | `D3D11_SB_OPCODE_ATOMIC_IADD` | 5.0 | All | [atomic_iadd](#inst_ATOMIC_IADD) |
| 174 | `D3D11_SB_OPCODE_ATOMIC_IMAX` | 5.0 | All | [atomic_imax](#inst_ATOMIC_IMAX) |
| 175 | `D3D11_SB_OPCODE_ATOMIC_IMIN` | 5.0 | All | [atomic_imin](#inst_ATOMIC_IMIN) |
| 176 | `D3D11_SB_OPCODE_ATOMIC_UMAX` | 5.0 | All | [atomic_umax](#inst_ATOMIC_UMAX) |
| 177 | `D3D11_SB_OPCODE_ATOMIC_UMIN` | 5.0 | All | [atomic_umin](#inst_ATOMIC_UMIN) |
| 178 | `D3D11_SB_OPCODE_IMM_ATOMIC_ALLOC` | 5.0 | All | [imm_atomic_alloc](#inst_IMM_ATOMIC_ALLOC) |
| 179 | `D3D11_SB_OPCODE_IMM_ATOMIC_CONSUME` | 5.0 | All | [imm_atomic_consume](#inst_IMM_ATOMIC_CONSUME) |
| 180 | `D3D11_SB_OPCODE_IMM_ATOMIC_IADD` | 5.0 | All | [imm_atomic_iadd](#inst_IMM_ATOMIC_IADD) |
| 181 | `D3D11_SB_OPCODE_IMM_ATOMIC_AND` | 5.0 | All | [imm_atomic_and](#inst_IMM_ATOMIC_AND) |
| 182 | `D3D11_SB_OPCODE_IMM_ATOMIC_OR` | 5.0 | All | [imm_atomic_or](#inst_IMM_ATOMIC_OR) |
| 183 | `D3D11_SB_OPCODE_IMM_ATOMIC_XOR` | 5.0 | All | [imm_atomic_xor](#inst_IMM_ATOMIC_XOR) |
| 184 | `D3D11_SB_OPCODE_IMM_ATOMIC_EXCH` | 5.0 | All | [imm_atomic_exch](#inst_IMM_ATOMIC_EXCH) |
| 185 | `D3D11_SB_OPCODE_IMM_ATOMIC_CMP_EXCH` | 5.0 | All | [imm_atomic_cmp_exch](#inst_IMM_ATOMIC_CMP_EXCH) |
| 186 | `D3D11_SB_OPCODE_IMM_ATOMIC_IMAX` | 5.0 | All | [imm_atomic_imax](#inst_IMM_ATOMIC_IMAX) |
| 187 | `D3D11_SB_OPCODE_IMM_ATOMIC_IMIN` | 5.0 | All | [imm_atomic_imin](#inst_IMM_ATOMIC_IMIN) |
| 188 | `D3D11_SB_OPCODE_IMM_ATOMIC_UMAX` | 5.0 | All | [imm_atomic_umax](#inst_IMM_ATOMIC_UMAX) |
| 189 | `D3D11_SB_OPCODE_IMM_ATOMIC_UMIN` | 5.0 | All | [imm_atomic_umin](#inst_IMM_ATOMIC_UMIN) |
| 190 | `D3D11_SB_OPCODE_SYNC` | 5.0 | All | [sync](#inst_SYNC) |
| 191 | `D3D11_SB_OPCODE_DADD` | 5.0 | All | [dadd](#inst_DADD) |
| 192 | `D3D11_SB_OPCODE_DMAX` | 5.0 | All | [dmax](#inst_DMAX) |
| 193 | `D3D11_SB_OPCODE_DMIN` | 5.0 | All | [dmin](#inst_DMIN) |
| 194 | `D3D11_SB_OPCODE_DMUL` | 5.0 | All | [dmul](#inst_DMUL) |
| 195 | `D3D11_SB_OPCODE_DEQ` | 5.0 | All | [deq](#inst_DEQ) |
| 196 | `D3D11_SB_OPCODE_DGE` | 5.0 | All | [dge](#inst_DGE) |
| 197 | `D3D11_SB_OPCODE_DLT` | 5.0 | All | [dlt](#inst_DLT) |
| 198 | `D3D11_SB_OPCODE_DNE` | 5.0 | All | [dne](#inst_DNE) |
| 199 | `D3D11_SB_OPCODE_DMOV` | 5.0 | All | [dmov](#inst_DMOV) |
| 200 | `D3D11_SB_OPCODE_DMOVC` | 5.0 | All | [dmovc](#inst_DMOVC) |
| 201 | `D3D11_SB_OPCODE_DTOF` | 5.0 | All | [dtof](#inst_DTOF) |
| 202 | `D3D11_SB_OPCODE_FTOD` | 5.0 | All | [ftod](#inst_FTOD) |
| 203 | `D3D11_SB_OPCODE_EVAL_SNAPPED` | 5.0 | PS | [eval_snapped](#inst_EVAL_SNAPPED) |
| 204 | `D3D11_SB_OPCODE_EVAL_SAMPLE_INDEX` | 5.0 | PS | [eval_sample_index](#inst_EVAL_SAMPLE_INDEX) |
| 205 | `D3D11_SB_OPCODE_EVAL_CENTROID` | 5.0 | PS | [eval_centroid](#inst_EVAL_CENTROID) |
| 206 | `D3D11_SB_OPCODE_DCL_GS_INSTANCE_COUNT` | 5.0 | GS | [dcl_gs_instance_count](#inst_vGSInstanceIDDCL) |
| 207 | `D3D11_SB_OPCODE_ABORT` | 5.0 | - | [abort](#debug-instructions) |
| 208 | `D3D11_SB_OPCODE_DEBUG_BREAK` | 5.0 | - | [debug_break](#debug-instructions) |
| 210 | `D3D11_1_SB_OPCODE_DDIV` | 5.0 (double/extended numeric) | All | [ddiv](#inst_DDIV) |
| 211 | `D3D11_1_SB_OPCODE_DFMA` | 5.0 (double/extended numeric) | All | [dfma](#inst_DFMA) |
| 212 | `D3D11_1_SB_OPCODE_DRCP` | 5.0 (double/extended numeric) | All | [drcp](#inst_DRCP) |
| 213 | `D3D11_1_SB_OPCODE_MSAD` | 5.0 (double/extended numeric) | All | [msad](#inst_MSAD) |
| 214 | `D3D11_1_SB_OPCODE_DTOI` | 5.0 (double/extended numeric) | All | [dtoi](#inst_DTOI) |
| 215 | `D3D11_1_SB_OPCODE_DTOU` | 5.0 (double/extended numeric) | All | [dtou](#inst_DTOU) |
| 216 | `D3D11_1_SB_OPCODE_ITOD` | 5.0 (double/extended numeric) | All | [itod](#inst_ITOD) |
| 217 | `D3D11_1_SB_OPCODE_UTOD` | 5.0 (double/extended numeric) | All | [utod](#inst_UTOD) |
| 219 | `D3DWDDM1_3_SB_OPCODE_GATHER4_FEEDBACK` | 5.0 (mapping status/clamp) | All | [gather4_feedback](#inst_GATHER4) |
| 220 | `D3DWDDM1_3_SB_OPCODE_GATHER4_C_FEEDBACK` | 5.0 (mapping status/clamp) | All | [gather4_c_feedback](#inst_GATHER4_C) |
| 221 | `D3DWDDM1_3_SB_OPCODE_GATHER4_PO_FEEDBACK` | 5.0 (mapping status/clamp) | All | [gather4_po_feedback](#inst_GATHER4_PO) |
| 222 | `D3DWDDM1_3_SB_OPCODE_GATHER4_PO_C_FEEDBACK` | 5.0 (mapping status/clamp) | All | [gather4_po_c_feedback](#inst_GATHER4_PO_C) |
| 223 | `D3DWDDM1_3_SB_OPCODE_LD_FEEDBACK` | 5.0 (mapping status/clamp) | All | [ld_feedback](#inst_LD) |
| 224 | `D3DWDDM1_3_SB_OPCODE_LD_MS_FEEDBACK` | 5.0 (mapping status/clamp) | All | [ld_ms_feedback](#inst_LD2DMS) |
| 225 | `D3DWDDM1_3_SB_OPCODE_LD_UAV_TYPED_FEEDBACK` | 5.0 (mapping status/clamp) | All | [ld_uav_typed_feedback](#inst_LD_UAV_TYPED) |
| 226 | `D3DWDDM1_3_SB_OPCODE_LD_RAW_FEEDBACK` | 5.0 (mapping status/clamp) | All | [ld_raw_feedback](#inst_LD_RAW) |
| 227 | `D3DWDDM1_3_SB_OPCODE_LD_STRUCTURED_FEEDBACK` | 5.0 (mapping status/clamp) | All | [ld_structured_feedback](#inst_LD_STRUCTURED) |
| 228 | `D3DWDDM1_3_SB_OPCODE_SAMPLE_L_FEEDBACK` | 5.0 (mapping status/clamp) | All | [sample_l_feedback](#inst_SAMPLE_L) |
| 229 | `D3DWDDM1_3_SB_OPCODE_SAMPLE_C_LZ_FEEDBACK` | 5.0 (mapping status/clamp) | All | [sample_c_lz_feedback](#inst_SAMPLE_C_LZ) |
| 230 | `D3DWDDM1_3_SB_OPCODE_SAMPLE_CLAMP_FEEDBACK` | 5.0 (mapping status/clamp) | PS | [sample_clamp_feedback](#inst_SAMPLE) |
| 231 | `D3DWDDM1_3_SB_OPCODE_SAMPLE_B_CLAMP_FEEDBACK` | 5.0 (mapping status/clamp) | PS | [sample_b_clamp_feedback](#inst_SAMPLE_B) |
| 232 | `D3DWDDM1_3_SB_OPCODE_SAMPLE_D_CLAMP_FEEDBACK` | 5.0 (mapping status/clamp) | All | [sample_d_clamp_feedback](#inst_SAMPLE_D) |
| 233 | `D3DWDDM1_3_SB_OPCODE_SAMPLE_C_CLAMP_FEEDBACK` | 5.0 (mapping status/clamp) | PS | [sample_c_clamp_feedback](#inst_SAMPLE_C) |
| 234 | `D3DWDDM1_3_SB_OPCODE_CHECK_ACCESS_FULLY_MAPPED` | 5.0 (mapping status/clamp) | All | [check_access_fully_mapped](#inst_CHECKACCESSMAPPED) |

<a id="instruction-reference"></a>

## Instruction reference

<a id="family-22-3"></a>

### Declaration statements

[Common semantics](common-shader-internals.md#program-model).

<a id="inst_globalFlagsDCL"></a>

#### Global Flags Declaration Statement


```text
dcl_globalFlags {flags}
```

Stages: [All](#profile-stage-availability).

This optional declaration sets flags that affect the current shader globally.

##### Flags

###### `REFACTORING_ALLOWED`

Presence of the flag permits driver to refactor arithmetic operations in the process
of optimizing the given shader.

Refactored operations must individually continue to follow the arithmetic precision
rules, but the overall results are permitted to differ from the default rule,
which is to strictly follow ordering of operations specified by the shader.

After refactoring, symbolic arithmetic must remain equivalent to the original,
albeit without having to respect limits such as where NaN or INF may be produced
as a byproduct of the order of operations.

As an example of refactoring, suppose the program specifies the expression
a = b*c + b*d + b*e + b*f, where the multiplies are listed separately followed by
a sequence of adds.

Without this flag being declared, the instructions must be executed in the order listed,
following the arithmetic rules in this spec.

With this flag, the instructions may be refactored into something
symbolically equivalent, such as a = b*(c+d+e+f) or a = dot4((b,b,b,b), (c,d,e,f)).

Even though the resulting operations must follow the arithmetic precision rules in
this spec, the refactoring can produce significantly different output from the
original program.

When REFACTORING_ALLOWED is used on a shader, individual instructions can opt out
by using the [precise](#inst_MOD_PRECISE) modifier.

If "REFACTORING_ALLOWED" has not been specified, the precise modifier
is not allowed (not needed since everything is precise).

The precise modifier affects any operation, not just arithmetic.
An example is provided in the description of the
[precise](#inst_MOD_PRECISE) modifier.

###### `ENABLE_RAW_AND_STRUCTURED_BUFFERS`

The `ENABLE_RAW_AND_STRUCTURED_BUFFERS` flag applies to the [downlevel shader profiles](compute.md#shader-representations). The [global flag encoding](#encoding-global-flags-declaration) also identifies double precision, early depth/stencil, minimum precision, numeric extensions and all-resources-bound flags. [Early depth/stencil execution](pixel-shaders.md#early-depth-stencil) defines the pixel shader effect.


<a id="inst_cbDCL"></a>

#### Constant Buffer Declaration Statement


```text
dcl_constantBuffer cb#[size], {dynamicIndexed|immediateIndexed}
```

Stages: [All](#profile-stage-availability).

Declare a ConstantBuffer.

##### Semantics

Each constant buffer to be used in the Shader must be declared.

For the SM4.x–5.0 declaration form, the '#' field
is a zero-based integer identifying a constant buffer binding.

SM5.1 uses a range ID and bounds, followed by the buffer size and register space. The [constant buffer declaration encoding](#encoding-constant-buffer-declaration) gives both layouts.

The 'size' field is an integer that defines how many elements are in the
constant buffer.  A size of zero indicates that the indicated constant buffer
is of unknown length.

For SM4.x–5.0, dynamicIndexed indicates the contents of the constant buffer
could be dynamically indexed from the shader (e.g. cb3[r1.x]). Otherwise
all accesses to the constant buffer will be via literal index only
(e.g. cb3[4])

SM4.x–5.0 example:
```text
dcl_constantBuffer cb3[128], dynamicIndexed
```

```text
...
mul r1.xz, cb3[r1.x].xww, [0.5f,0,0.1f,0]
               ; Fetch ConstantBuffer cb3's Element
                 at offset r1.x (integer), and multiply
                 the .xw components of the retrieved
                 value by immediate values 0.5f and 0.1f
                 respectively, placing the result in r1.xz.
```

<a id="inst_icbDCL"></a>

#### Immediate Constant Buffer Declaration Statement

```text
dcl_immediateConstantBuffer list of 4-tuples
```

Stages: [All](#profile-stage-availability).

Declare an Immediate Constant Buffer.

##### Semantics

A shader can have one Immediate Constant Buffer defined, with
up to 4096 4-tuples of data.

The Immediate Constant Buffer (icb) can be accessed in
shaders the same way as [Constant Buffers](common-shader-internals.md#archive-7-5)
with dynamic indexing.

<a id="inst_maxOutputVertexCount"></a>

#### GS Maximum Output Vertex Count Declaration

```text
dcl_maxOutputVertexCount count
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Declare the maximum number of vertices that a single
invocation of the Geometry Shader will emit.

##### Semantics

Some implementations may be able to make optimizations
that take advantage of knowing the maximum number of
vertices a single GS invocation will emit (i.e. for a single
input primitive).  This required declaration sets
the maximum output vertex count for a Geometry Shader.

The upper bound on the number of vertices that a Geometry
Shader can produce depends on how large each vertex is.
The sum of the number of components in each [declared](#inst_oDCL) Geometry
Shader output register defines how many 32-bit values
are present in a single vertex.  The total amount of data that a
Geometry Shader program can produce is 1024 32-bit values.

For example, if a Geometry Shader declares that it outputs
a single 4-component position, plus a 3-component
color per vertex, then the maximum number of vertices that
can be declared for output by a single invocation
is floor(1024 / 7).

Or, if a Geometry Shader declares that it outputs 32 4-component
vectors, then the maximum number of vertices that can be declared
for output by a single invocation is floor(1024 / 128).

When the declared number of vertices has been reached by
a GS invocation, execution of that invocation terminates,
as if the program had ended.

A GS invocation may reach the end of its program before
reaching the declared output vertex limit (including
outputting 0 vertices if desired); the limit merely sets an
upper bound on its output.

The amount of vertices generated by a GS invocation is
simply the total number of "emit*" instructions executed
in an invocation.

If [GS Instancing](geometry-shaders-and-stream-output.md#gs-instancing) is being used, this
output vertex count declaration applies to each individual
instance.

If a vertex is output to a Stream where there happens to
be no output Buffers bound, while the vertex gets dropped,
it still counts against the vertex output limit.

##### Restrictions

1. Only valid in a Geometry Shader.
2. The count parameter is a 32-bit unsigned integer
   with legal range [1...n], where n is dependent on
   the total number of [declared](#inst_oDCL) outputs.
   n * #declared-outputs <= 1024
3. This instruction is required in a Geometry Shader.

<a id="inst_inputPrimitiveDCL"></a>

#### GS Input Primitive Declaration Statement

```text
dcl_inputPrimitive {point|line|triangle|line_adj|triangle_adj|patch1-32}
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Declare what input primitive the Geometry Shader will be
invoked with.  Geometry Shaders must contain this
declaration.

##### Semantics

See the [Geometry Shader Input Register Layout](geometry-shaders-and-stream-output.md#input-layout) section.

Example:
```text
dcl_inputPrimitive triangle
```

##### Restrictions

1. Only valid in a Geometry Shader.
2. The only topologies available for GS input are:
   point, line, triangle, line_adj and triangle_adj,
   patch1-32 (the number is how many control points).
3. This instruction is mandatory in
   a Geometry Shader.
4. The primitive type being provided from above in the Pipeline
   must be compatible with the primitive type declared as input
   into the GS, otherwise an error will result.

<a id="inst_vGSInstanceIDDCL"></a>

#### GS Instance ID (GS Instancing) Declaration Statement


```text
dcl_gs_instance_count instanceCount
dcl_input vGSInstanceID
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Enable [GS instancing](geometry-shaders-and-stream-output.md#gs-instancing).

##### Semantics

The instanceCount parameter of the declaration specifies
how many instances the GS should execute for each input
primitive. The maximum value for instanceCount is 32.

The maximum number of vertices declared for output, via
dcl_maxOutputVertexCount, applies individually to each instance.
The instance count in this declaration multiplied by the
max vertex count per instance via dcl_maxOutputVertexCount
must be <= 1024.

The amount of data that a given GS instance can emit
is (still) 1024 scalars maximum – validated by counting up all scalars declared for output and multiplying by the
declared output vertex count.

So use of Geometry Shader instancing effectively increases
the total amount of data that can be emitted per
input primitive – 1024 scalars for a single instance
yields up to 1024*32 scalars of output data across all GS
instances for a single input primitive. However,
the more instances, the fewer vertices each instance can emit –
a single instance (no instancing) can emit 1024 vertices, but
at the other extreme, declaring 32 instances means each instance
can only output 1024/32 = 32 vertices.

The GS instancing declaration makes available to the
program a standalone 32-bit integer input register,
vGSInstanceID. Each GS instance is identified by the
value contained in vGSInstanceID [0,1,2...].

To be clear, vGSInstanceID is NOT part of the GS input
vertex array (e.g. 3 vertices when inputting a triangle).
The vGSInstanceID register stands on its own, like vPrimitiveID.

When each GS instance ends, there is an implicit cut
in the output topology, so consecutive instances do
not depend on each other.

While hardware may execute each GS instance in parallel,
the output of all instances at the end is serialized as
if all the instanced GS invocations ran sequentially in a
loop iterating vGSInstanceID from 0 to instanceCount-1, with
implicit output topology cuts at the end of each instance.


<a id="inst_outputTopologyDCL"></a>

#### GS Output Topology Declaration Statement

```text
dcl_outputTopology {pointlist|linestrip|trianglestrip}
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Declare what primitive topology the Geometry Shader will
generate as output.  Geometry Shaders must contain this
declaration.

##### Semantics

The Geometry Shader can only emit a single primitive
topology from a given Shader, and the choices available
are only: pointlist, linestrip or trianglestrip.  This
declaration instruction chooses one of those topologies
as the output for the Geometry Shader.

Example:
```text
dcl_outputTopology trianglestrip
```

Note that for strip topologies, a single invocation of the
Geometry Shader can emit multiple strips, by using the
[cut](#inst_CUT) instruction.

##### Restrictions

1. Only valid in a Geometry Shader.
2. Only 3 topologies are available for GS output:
   pointlist, linestrip and trianglestrip.
3. This instruction is mandatory in
   a Geometry Shader.

<a id="inst_DCL_STREAM"></a>

#### GS Stream Declaration Statement

```text
dcl_stream m#
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Declare a GS output stream.

##### Semantics

Declare stream 0..3 (m0..m3).

A given stream can only be declared at most once.

If no streams are declared, output and
output topology declarations are assumed to be
for stream 0.

The first dcl_stream cannot appear after
any dcl_output or dcl_outputTopology statements.

Any dcl_output or dcl_outputTopology statements
after a given dcl_stream m# statement define
the outputs for stream m#.

See the [Geometry Shader Output Streams](geometry-shaders-and-stream-output.md#gs-output) section for more
detail.

<a id="inst_vDCL"></a>

#### Input Attribute Declaration Statement

```text
dcl_input v#[.mask]
dcl_input_ps interpolationMode, v#[.mask]
```

Stages: [All](#profile-stage-availability).

The `dcl_input_ps` form declares a pixel shader `v#` input with an [interpolation mode](pixel-shaders.md#interpolation). Pixel shaders use `dcl_input` for [coverage inputs](#coverage-inputs).

##### Semantics

Example:
```text
dcl_input v[3].xyz
```

For example, a pixel shader can request centroid interpolation for the first component of `v[0]`:

```text
dcl_input_ps linearCentroid, v[0].x
```

In the [Hull Shader](tessellation.md#dxbc-hull-processing)
Control Point Phase, the inputs are the patch control points,
a 2D array: v[A][#].mask, where in this declaration A must match the
[declared](#inst_DCL_INPUT_CONTROL_POINT_COUNT) input control point count,
and # is the particular attribute being declared for all the
control points (an individual control point is like a 'vertex').

In a [Hull Shader](tessellation.md#dxbc-hull-processing)
Fork Phase, the inputs that can be declared with this
declaration are the input control points vcp[][] like the
v[][] above, and vocp[A][#], which are the Control Point
Phase's Output Control Points.  [A] must match the
[declared](#inst_DCL_OUTPUT_CONTROL_POINT_COUNT) output control point count.

In a [Hull Shader](tessellation.md#dxbc-hull-processing)
Join Phase, the same inputs as the Fork Phase can declare above
are available.  Additionally, the Patch Constant data defined so far
by the Fork Phase(s) can be declared for input: vpc[#].

In the [Domain Shader](tessellation.md#domain-logical-interfaces),
the Hull Shader's output control points can be declared for
input, vcp[A][#], where in the declaration A must match
the Domain Shader's [declared](#inst_DCL_INPUT_CONTROL_POINT_COUNT) input
control point count, and # is the particular attribute in all the control points
being declared.  The Domain Shader also uses this declaration to declare input
Patch Constants output by the Hull Shader, vpc[#].

##### Restrictions

1. The component mask can be any subset of
   [xyzw], however leaving gaps between
   components simply wastes space.
2. It is legal to declare a subset of the component mask
   in a declaration from what is output by the previous Shader
   in the Pipeline for that register.  However mutually
   exclusive masks are not allowed (i.e. Vertex Shader
   outputting o3.xy, means the Pixel Shader inputting
   v3.z is invalid, but v3.x or v3.y or v3.xy
   would be valid).

<a id="coverage-inputs"></a>

##### Pixel shader coverage inputs

In `ps_5_0` and `ps_5_1`, `dcl_input vCoverage` declares [`SV_Coverage`](pixel-shaders.md#input-coverage) with operand type `D3D11_SB_OPERAND_TYPE_INPUT_COVERAGE_MASK`. Alternatively, `dcl_input vInnerCoverage` declares [`SV_InnerCoverage`](rasterization.md#conservative-innercoverage) with operand type `D3D11_SB_OPERAND_TYPE_INNER_COVERAGE`.

Both declarations use `D3D10_SB_OPCODE_DCL_INPUT` followed by one scalar operand with no register index. The operand type identifies the input. Neither declaration encodes an interpolation mode or a system value name token.

<a id="inst_vDCL_SV"></a>

#### Input Attribute Declaration Statement w/System Interpreted or System Generated Value


```text
dcl_input_siv v#[.mask], systemValueName
dcl_input_sgv v#[.mask], systemValueName
dcl_input_ps_siv interpolationMode, v#[.mask], systemValueName
dcl_input_ps_sgv v#[.mask], systemValueName
```

Stages: See the [instruction index](#opcode-index) for the individual forms. The `_ps` forms declare pixel shader inputs. The stage must support the [specified system value](#system-values) in a `v#` register. For example, the vertex shader can declare `SV_VertexID` with `dcl_input_sgv`, but the geometry shader declares its primitive ID with [`dcl_input vPrim`](#inst_vPrimDCL).

Declare an input register component for a [system interpreted value](common-shader-internals.md#system-interpreted-values) or a [system generated value](common-shader-internals.md#system-generated-values).

##### Semantics

Example:
```text
dcl_input_siv v[3].xyz, clipDistance
```

The interpolationMode parameter is only used in the Pixel Shader,
and it is only used for [System Interpreted Values](#system-values),
and available options depend on the particular
System Interpreted/Generated Value being declared.

##### Restrictions

1. For System Interpreted Values, the component mask can be any subset of [xyzw] appropriate
   to the particular [System Interpreted Value](#system-values).
   Sometimes, if the particular System Interpreted Value being
   identified is a scalar (such as [clipDistance](rasterization.md#clip-distances)), having more than one component in the mask
   simply implies more than one separate System Interpreted Value
   (with the same interpretation) is being declared (such as
   multiple distinct clipDistances).  These can also be
   declared with multiple dcl_input_siv statements,
   equivalently.
   The mask for [System Generated Values](#system-values) must have one component only, as are all scalars.

2. The choice of register may be the same as other input
   [declarations](#inst_vDCL) or System Value input [declarations](#inst_vDCL_SV)
   in the shader.  However, the component mask cannot overlap
   any other declarations, and the set of components must be
   "to the right" (in xyzw order) of all components in any
   standard input [declaration](#inst_vDCL)
   on that Element.

i.e. This is valid:
```text
dcl_input_ps linear, v[0].y
dcl_input_ps_siv linear, v[0].w, clipDistance
dcl_input_ps_siv linear, v[0].z, cullDistance
```

But this is invalid:
```text
dcl_input_ps linear, v[0].y
dcl_input_ps_siv linear, v[0].x, clipDistance  // must be to right!
```

This is invalid because of mismatched interpolation mode
(in Pixel Shader):
```text
dcl_input_ps linearNoPerspective, v[0].y
dcl_input_ps_siv constant, v[0].z, renderTargetArrayIndex
```

3. For the [Domain Shader](tessellation.md#domain-logical-interfaces),
   TessFactors have constraints about how they can be laid
   out with respect to each other, described [here](tessellation.md#tessellation-factor-output)
   (in the Hull Shader section, but the constraints are the same since
   the data the DS is inputting is what the HS output).


<a id="inst_tDCL"></a>

#### Input Resource Declaration Statement


```text
dcl_resource t#, resourceType, returnType(s)
```

Stages: [All](#profile-stage-availability).

Declare a shader input resource and assign it to a t#
(placeholder register for the resource).

##### Semantics

resourceType identifies the type of the Resource for
the purposes of this declaration.  The set of resource
types for declarations is: Buffer, Texture1D, Texture1DArray,
Texture2D, Texture2DArray, Texture3D, TextureCube and TextureCubeArray.

Texture2D and Texture2DArray can be optionally declared as
multisample resources. Texel loads from these resources use the
[ld2dms](#inst_LD2DMS) instruction. In this case the declaration syntax is
Texture2D[Array]MS#. If a sample count is specified, it must match the
number of samples in the bound resource. Shader Models 4.1 and later can
leave the sample count unspecified, as defined by the
[multisampled resource declaration](#encoding-resource-declaration-multisampled).

The only way to access a Buffer is the [ld](#inst_LD)
instruction.  On the other hand, Texture* resources
can be accessed by both ld and the sample* instructions.

returnType(s) identifies what data type should be returned
into the Shader when fetched from the input buffer.
Return-types are specified on a per-component basis, though
only one need be specified if all 4 components are the same.
The bound resource view's format must support interpretation using the
return types identified in this declaration.
See the [Formats](formats.md#interpretation) section for a description of format interpretations.

Example:
```text
dcl_resource t3, Buffer,UNORM
```

```text
...
ld r0, r1, t3  ;r1 contains the texcoords
               ;t3 represents the texture to sample
               ;r0 receives sample result.
```

##### Restrictions

1. resourceType must be one of: Buffer, Texture1D, Texture1DArray,
   Texture2D[MS#], Texture2DArray[MS#], Texture3D, TextureCube or TextureCubeArray.
2. Return-type must be one or 4 entries (if specifying on a
   per-component level) out of: UNORM, SNORM, SINT, UINT, or
   FLOAT.  See the [Formats](formats.md#interpretation) section
   for descriptions of these types.  Note that SRGB is not
   included in this list because that is just information about
   how data is stored in the source memory, and does not affect
   how the Shader sees the data.  If data with a format such
   as B8G8R8A8_UNORM_SRGB is bound to a Shader stage, this
   is compatible with a Shader program bound to that stage that
   requests the data to be returned to the Shader as UNORM.
[View-dimension compatibility](binding.md#texture-view-dimension-compatibility) defines which resource views can satisfy the declaration. TextureCube and TextureCubeArray are shader resource view dimensions of a 2D texture resource.


<a id="inst_vPrimDCL"></a>

#### Input Primitive Data Declaration Statement

```text
dcl_input vPrim
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing) [Domain Shader](tessellation.md#domain-logical-interfaces) [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Declare that the HS/DS/GS intends to use its
scalar input register vPrim.

For the Hull Shader(any phases), Domain Shader or Geometry
Shader, input Primitive Data only comes in the
form of a scalar (vPrim, no mask).

Also, there is no Primitive Data for adjacent primitives
available in a Geometry Shader invocation.

##### Semantics

For GS specific details see the
[Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader) section.

<a id="inst_HS_DECLS"></a>

#### HS Declarations Phase Start

```text
hs_decls
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing).

In a [Hull Shader](tessellation.md#dxbc-hull-processing), start the declarations
phase.

##### Semantics

See the [Hull Shader Structure Summary](tessellation.md#dxbc-hull-processing).
Also see the [Tessellator State](tessellation.md#tessellator-state) section.

<a id="inst_DCL_TESSELLATOR_OUTPUT_PRIMITIVE"></a>

#### Tessellator Output Primitive Declaration

```text
dcl_tessellator_output_primitive
                {output_point | output_line |
                 output_triangle_cw | output_triangle_ccw}
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Declarations Section.

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Declaration Section,
declare the tessellator output primitive type.

##### Semantics

See the [Tessellator State](tessellation.md#tessellator-state).

<a id="inst_DCL_TESSELLATOR_DOMAIN"></a>

#### Tessellator Domain Declaration

```text
dcl_tessellator_domain {domain_isoline | domain_tri | domain_quad}
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Declarations Section [Domain Shader](tessellation.md#domain-logical-interfaces).

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Declaration Section,
and the [Domain Shader](tessellation.md#domain-logical-interfaces), declare the
tessellator domain.

Behavior is undefined if the HS and DS provide mismatching
domains (or any other conflicting declarations).

##### Semantics

See the [Tessellator State](tessellation.md#tessellator-state).

<a id="inst_DCL_TESSELLATOR_PARTITIONING"></a>

#### Tessellator Partitioning Declaration

```text
dcl_tessellator_partitioning {partitioning_integer|
                partitioning_pow2|partitioning_fractional_odd|
                partitioning_fractional_even}
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Declarations Section.

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Declaration Section,
declare the tessellator partitioning.

Note that from the hardware point of view, _pow2 behaves
just like _integer.  It is up to the HLSL shader author and/or
compiler code to round TessFactors to powers of 2.

##### Semantics

See the [Tessellator State](tessellation.md#tessellator-state).
Also see the [Tessellation Pattern](tessellation.md#tessellation-pattern) section.

<a id="inst_DCL_INPUT_CONTROL_POINT_COUNT"></a>

#### Hull Shader Input Control Point Count Declaration


```text
dcl_input_control_point_count {1..32}
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Declarations Section, and [Domain Shader](tessellation.md#domain-logical-interfaces).

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Declaration Section,
declare the input control point count.

At least 1 input control point is required, though it can be empty
if it is not needed.

##### Semantics

See the [Tessellator State](tessellation.md#tessellator-state).


<a id="inst_DCL_OUTPUT_CONTROL_POINT_COUNT"></a>

#### Hull Shader Output Control Point Count Declaration

```text
dcl_output_control_point_count {0..32}
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Declarations Section.

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Declaration Section,
declare the Hull Shader output control point count.

Note that the Hull Shader can output 0 control points if they are not
needed.

##### Semantics

See the [Tessellator State](tessellation.md#tessellator-state).

<a id="inst_DCL_MAX_TESSFACTOR"></a>

#### MaxTessFactor Declaration

```text
dcl_hs_max_tessfactor n
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing).

Declare the maxTessFactor for the patch.

##### Semantics

The maxTessFactor is a float32 value
in the range {1.0 ... 64.0}.

For details about the meaning of this
optional Hull Shader declaration,
see the discussion [MaxTessFactor Declaration](tessellation.md#maximum-tessellation-factor) here.
Also see the [Tessellator State](tessellation.md#tessellator-state).

<a id="inst_HS_CONTROL_POINT_PHASE"></a>

#### HS Control Point Phase Start

```text
hs_control_point_phase
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing).

In a [Hull Shader](tessellation.md#dxbc-hull-processing), start the control point
phase.

##### Semantics

See the [Hull Shader Structure Summary](tessellation.md#dxbc-hull-processing).
Also see the [HS Control Point Phase](tessellation.md#hull-control-points) section.

<a id="inst_DCL_INPUT_OUTPUTCONTROLPOINTID"></a>

#### HS Input OutputControlPointID Declaration

```text
dcl_input vOutputControlPointID
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Control Point Phase.

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Control Point Phase, declare
the [vOutputControlPointID](tessellation.md#hull-control-system-values) input.

##### Semantics

See the [Control Point Phase](tessellation.md#hull-control-points) section.

<a id="inst_HS_FORK_PHASE"></a>

#### HS Fork Phase Start

```text
hs_fork_phase
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing).

In a [Hull Shader](tessellation.md#dxbc-hull-processing), start the Fork
phase.

##### Semantics

See the [Hull Shader Structure Summary](tessellation.md#dxbc-hull-processing).
Also see the [HS Fork Phase](tessellation.md#hull-fork) section.

<a id="inst_DCL_HS_FORK_PHASE_INSTANCE_COUNT"></a>

#### HS Input Fork Phase Instance Count

```text
dcl_hs_fork_phase_instance_count {1...max 32-bit UINT}
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Fork Phase.

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Fork Phase, declare
the Fork Phase instance count.

##### Semantics

See the [Fork Phase](tessellation.md#hull-fork) section.

<a id="inst_DCL_INPUT_FORKINSTANCEID"></a>

#### HS Input Fork Instance ID Declaration

```text
dcl_input vForkInstanceID
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Fork Phase.

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Fork Phase, declare
the [vForkInstanceID](tessellation.md#hull-fork-instances) input.

##### Semantics

See the [Fork Phase](tessellation.md#hull-fork) section.

<a id="inst_HS_JOIN_PHASE"></a>

#### HS Join Phase Start

```text
hs_join_phase
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing).

In a [Hull Shader](tessellation.md#dxbc-hull-processing), start the Join
phase.

##### Semantics

See the [Hull Shader Structure Summary](tessellation.md#dxbc-hull-processing).
Also see the [HS Join Phase](tessellation.md#hull-join) section.

<a id="inst_DCL_HS_JOIN_PHASE_INSTANCE_COUNT"></a>

#### HS Input Join Phase Instance Count

```text
dcl_hs_join_phase_instance_count {1... max 32-bit UINT}
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Join Phase.

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Join Phase, declare
the Join Phase instance count.

##### Semantics

See the [Join Phase](tessellation.md#hull-join) section.

<a id="inst_DCL_INPUT_JOININSTANCEID"></a>

#### HS Input Join Instance ID Declaration

```text
dcl_input vJoinInstanceID
```

Stages: [Hull Shader](tessellation.md#dxbc-hull-processing), Join Phase.

In a [Hull Shader](tessellation.md#dxbc-hull-processing) Join Phase, declare
the [vJoinInstanceID](tessellation.md#hull-join-instances) input.

##### Semantics

See the [Join Phase](tessellation.md#hull-join) section.

<a id="inst_vCycleCounterDCL"></a>

#### Input Cycle Counter Declaration (historical, debug only)


This historical counter input is unsupported in D3D12.


```text
dcl_input vCycleCounter.{x|xy}
```

Stages: [All](#profile-stage-availability).

Declare the debug only cycle counter input register.

##### Counter value

To assist comparisons of algorithms running on GPUs during application development, a cycle counter can be read into shaders. The cycle counter is a 64-bit unsigned integer.


The cycle counter appears as an additional 2\*32-bit (64 bit total) input register type that can be declared in any version 5.0+ shader.
There are currently no native 64-bit integer arithmetic operations in shaders, although it is simple enough to emulate this.
It may be fine for shaders to just look at the low 32-bits of the counter – this can be requested in the shader.
Applications may also export the measurements using standard shader outputs for later analysis such as on the CPU.


The counter is an implementation-dependent measure of cycles in the GPU engine, requiring care to interpret it usefully.

##### Interpreting measurements

For this discussion, consider a shader "invocation" to be a single execution of one shader program from beginning to end. For the Compute Shader however, an
"invocation" is a single thread-group’s execution – e.g. the lifespan of the contents of thread-group shared memory.

The initial value of the counter is undefined.

A single reading of the cycle counter is meaningless. But any shader invocation can poll the counter value any number of times.

Computing a delta from cycle counter readings within a shader invocation is meaningful.

Computing a delta from cycle counter readings across separate shader invocations is not meaningful on all hardware.
Developers must obtain information directly from IHVs about whether this is meaningful.

The only IHV agnostic approach to interpreting the counters is to limit calculation of deltas to within a given shader invocation,
and only make comparisons of deltas within or between shader invocations.

There are plenty of reasons why test runs will execute differently. The obvious one is that execution of a shader can be
interrupted by thread switching, so delta measurements will be arbitrarily larger than the number of cycles spent executing instructions in a given thread.

There is no supported way to find out the frequency of the counter. There is no way to correlate this shader internal counter
with external timers such as asynchronous time queries. The counter measurements cannot be correlated with measurements on different hardware by other hardware vendors or even necessarily the same vendor.

If a GPU’s speed changes, such as for power saving, there is no way to know this happened, or its effect on cycle measurements.

Beyond these hints about the care needed to interpret the counter, the onus is on developers to research the
properties of new hardware designs that may affect measurements.

##### Compiler constraints

The HLSL shader compiler and driver compilers must treat reads of the cycle counter as barriers.
Instructions can’t be moved across a counter read, and counter reads can’t be merged.

##### Availability

The D3D11 runtime enforces that shaders using this feature can only be created on a system with debug layer enabled.

##### Bytecode use

Reading x yields the 32 LSBs of the 64-bit count, and reading y yields the 32 MSBs.

This register can only be used as the source to a mov instruction, e.g. mov r0.w, vCycleCounter.x.

<a id="inst_indexRange"></a>

#### Input/Output Indexing Range Declaration


```text
dcl_indexRange minReg, count
```

Stages: Graphics shaders.

Declare a range of input or output registers that
are to be indexed in the Shader code. The declaration specifies the first register, `minReg`, and the number of registers, `count`. The last register is `minReg + count - 1`.

##### Semantics

Shader input and output registers can only
be indexed (via integer value computed in the Shader)
if the maximum range of index values is declared.
Indexing out of a declared span produces undefined
results.  A given register type can have multiple
index ranges declared, provided they do not
overlap.  If they need to overlap, a single declaration
should specify the union of the ranges.

In the Geometry Shader, where the input registers
have 2 dimensions (vertex axis, followed by attribute
axis), the index range declaration only applies to the
attribute axis and not the vertex axis.  It is
always assumed that the vertex axis in Geometry
Shader inputs is fully indexable, so no declaration
is needed for that axis.  For declarations of
index range for GS input attributes, the minReg parameter's vertex # must be zero,
as only the element # is useful in describing
the index range endpoints.

Example range declarations that might appear in a
Vertex Shader, Geometry Shader or Pixel Shader
(except PS outputs aren't indexable):

```text
dcl_indexRange v1, 3
dcl_indexRange v4, 6
dcl_indexRange o0, 5 // this line can't be used in PS
```

When registers declared for indexing are referenced
within the body of the shader, the immediate base
index must be within the range of the particular
index range being referenced.  This allows drivers
to identify which index range is being used. For example
suppose an index range is declared from v0 to v4, and another
index range is declared from v5 to v7.  The following
are some examples of legal and illegal references to the
registers within shader code:

```text
v[0+r0.x] // legal because 0 is in the index range [0..4]
v[r0.x] // same as above (0 assumed)
v[3+r0.x] // legal because 3 is in the index range [0..4]
v[6+r0.x] // legal because 6 is in the index range [5..7]
v[8+r0.x] // illegal because 8 is not in any declared
          // index range.
```

##### Restrictions

1. minReg must be an input register (v*#) or
   an output register (o*#).  In the Pixel Shader,
   o# registers can't be indexed.
2. The declared range contains registers of the same register type as minReg.
3. Multiple range declarations in a given Shader
   cannot specify overlapping ranges.
4. The component masks declared for all the registers
   need not be the same, but reading or writing
   undeclared components through indexing is undefined.
5. None of the registers in the range can contain
   [System Generated Values](#system-values) or [System Interpreted Values](#system-values),
   except System Interpreted Values for the Tessellator.
6. In the Pixel Shader, the [Interpolation Mode](pixel-shaders.md#interpolation)
   for all registers in the range must be identical.
7. In the Geometry Shader, index range declarations
   apply to the union of all declared output Streams.
   No System Interpreted Values or System Generated
   Values can be declared in an index range in any
   Stream.


<a id="inst_oDCL"></a>

#### Output Attribute Declaration Statement

```text
dcl_output o#[.mask]
```

Stages: [Vertex Shader](vertex-processing.md) [Hull Shader](tessellation.md#dxbc-hull-processing) (all phases) [Domain Shader](tessellation.md#domain-logical-interfaces) [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader) [Pixel Shader](pixel-shaders.md).

Declare an output register to be written by the shader.

##### Semantics

Example:
```text
dcl_output o[3].xyz
```

##### Restrictions

1. The component mask can be any subset of [xyzw], however
   leaving gaps between components simply wastes space.
2. It is legal to declare a superset of the component mask
   declared for input by the next stage.  However mutually
   exclusive masks are not allowed (i.e. Vertex Shader
   outputting o3.xy, means the Pixel Shader inputting
   v3.z is invalid, but v3.x or v3.y or v3.xy
   would be valid).

<a id="inst_oDCL_SIV"></a>

#### Output Attribute Declaration Statement w/System Interpreted Value

```text
dcl_output_siv o#[.mask], systemInterpretedValueName
```

Stages: [Vertex Shader](vertex-processing.md) [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader) [Hull Shader](tessellation.md#dxbc-hull-processing) (all phases) [Domain Shader](tessellation.md#domain-logical-interfaces).

Declare an output to be written that represents a
[System Interpreted Value](#system-values).

##### Semantics

Example:
```text
dcl_output_siv o[3].xyzw, position
dcl_output_siv o[4].xy, clipDistance
dcl_output_siv o[4].zw, cullDistance
```

##### Restrictions

1. The component mask must be sufficient to hold the particular
   [System Interpreted Value](#system-values).
   Sometimes, if the particular System Interpreted Value being
   identified is a scalar (such as [clipDistance](rasterization.md#clip-distances)), having more than one component in the mask
   simply implies more than one separate System Interpreted Value
   (with the same interpretation) is being declared (such as
   multiple distinct clipDistances).  These can also be
   declared with multiple dcl_output_siv statements,
   equivalently.
2. The choice of register may be the same as other output
   [declarations](#inst_oDCL), or [System Interpreted Value](#system-values) output [declarations](#inst_oDCL_SIV)
   or [System Generated Value](#system-values) output [declarations](#inst_oDCL_SGV) in the shader.
   However, the component mask cannot overlap any other
   declarations, and the set of components must be
   "to the right" (in xyzw order) of all components in any
   standard output [declaration](#inst_oDCL)
   on that Element.

i.e. This is valid:
```text
dcl_output o[0].y
dcl_output_siv o[0].w, clipDistance
dcl_output_siv o[0].z, cullDistance
```

But this is invalid:
```text
   dcl_output o[0].y
   dcl_output_siv o[0].x, clipDistance  // must be to right!
```
3. For the [Hull Shader](tessellation.md#dxbc-hull-processing),
   TessFactors have constraints about how they can be laid
   out with respect to each other, described [here](tessellation.md#tessellation-factor-output).

<a id="inst_oDCL_SGV"></a>

#### Output Attribute Declaration Statement w/System Generated Value

```text
dcl_output_sgv o#[.mask], systemGeneratedValueName
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Declare an output to be written that represents a
[System Generated Value](#system-values).
This may seem odd, because the System is supposed to "generate"
a System Generated Value.  But the purpose for this declaration
is to allow a shader that inputs a System Generated Value
to still be used in a scenario where a Shader Stage before
it is activated, where the earlier Stage inputs the
System Generated Value expected by the later stage.  The
earlier Stage can output the value to the later Stage
(or it could make up its own value regardless of what the
actual System Generated Value is), and pass that down
to the later stage.  It turns out the only
System Generated Value this applies to is PrimitiveID,
when passed from GS to PS.  So if
both stages are active and the PS expects PrimitiveID on input,
the GS must output the value.

##### Semantics

Example:
```text
dcl_output_sgv o[4].x, primitiveID
```

##### Restrictions

1. The component mask must be appropriate
   to the particular [System Generated Value](#system-values).
   (The only one that applies currently is PrimitiveID,
   which is scalar so the mask must have one component only).
2. A System Generated Value cannot be output from a Stage
   that is before the place in the pipeline where the
   hardware would normally generate the value.  e.g.,
   a Geometry Shader cannot output "IsFrontFace", and
   a VS cannot output "PrimitiveID".  The only stage
   that can sensibly output a System Generated Value
   is the Geometry Shader output of PrimitiveID to
   the Pixel Shader.
3. The choice of register may be the same as other output
   [declarations](#inst_oDCL), [System Interpreted Value](#system-values) output [declarations](#inst_oDCL_SIV)
   or [System Generated Value](#system-values) output [declarations](#inst_oDCL_SGV) in the shader.
   However, the component mask cannot overlap any other
   declarations, and the set of components must be
   "to the right" (in xyzw order) of all components in any
   standard input [declaration](#inst_oDCL)
   on that Element.

i.e. This is valid:
```text
dcl_output o[0].y
dcl_output_siv o[0].w, clipDistance
dcl_output_sgv o[0].z, primitiveID
```

But this is invalid:
```text
dcl_output o[0].y
dcl_output_siv o[0].x, clipDistance  // must be to right!
```

<a id="inst_sDCL"></a>

#### Sampler Declaration Statement


```text
dcl_sampler s#, mode{default, comparison}
```

Stages: [All](#profile-stage-availability).

Declare a [Sampler](binding.md#samplers) that will be
referenced in the shader.

##### Semantics

Sampler 'mode' must be default or comparison, each described further below.

The mode constrains which sampler states are honored
when a [Sampler](binding.md#samplers) outside the shader is bound to the
slot being declared.  If a sampler bound to slot # is used
with the shader, but violates restrictions on how the sampler's
state can be defined based on the mode declared by the shader,
undefined sampling behavior results.

The mode also restricts which kinds of sample* instructions may
use the sampler in the shader, and this is enforced during shader
compilation/creation.

##### Sampler modes

```text
default:    Honored sampler states:
            - Filter can be anything except COMPARISON filters
            - AddressU/V/W
            - MinLOD, MaxLOD
            - MipLODBias
            - MaxAnisotropy (when Filter is Anisotropic)
            - BorderColor[4]
```

Valid sample* instructions:
- [sample](#inst_SAMPLE),
- [sample_b](#inst_SAMPLE_B),
- [sample_l](#inst_SAMPLE_L),
- [sample_d](#inst_SAMPLE_D)

```text
comparison: Honored sampler states:
            - Filter can be any COMPARISON filter
            - ComparisonFunction
            - AddressU/V/W
            - MinLOD, MaxLOD
            - MipLODBias
            - MaxAnisotropy (when Filter is Anisotropic)
            - BorderColorR/G/B/A
```

Valid sample* instructions:
- [sample_c](#inst_SAMPLE_C),
- [sample_c_lz](#inst_SAMPLE_C_LZ)

```text
Usage example:
dcl_sampler s3, default
...
sample r0, r1, t3, s3  ;r1 contains the texcoords
                       ;t3 represents the texture to sample
                       ;s3 is the sampler
                       ;r0 receives sample result.
```


<a id="inst_tempDCL"></a>

#### Temporary Register Declaration Statement

```text
dcl_temps #
```

Stages: [All](#profile-stage-availability).

Declare how many temporary registers are used by the program.

##### Semantics

Each r# to be used in the Shader must be declared.  No mask is
used (register is assumed to have 4 components).

Example:
```text
dcl_temps 10; Declare r0-r9
```

##### Restrictions

1. Total storage for r# and x#[n] declared must be <= to 4096
   registers (each a 4-component vector).

<a id="inst_indexableTempDCL"></a>

#### Indexable Temporary Register Array Declaration Statement

```text
dcl_indexableTemp x#[size][.mask]
```

Stages: [All](#profile-stage-availability).

Declare a temporary register.

##### Semantics

Each x#[] array to be used in the Shader must be declared.  The
mask indicates which components will be used in the shader,
and must be .x, .xy, .xyz or .xyzw.

'size' is an integer that defines how many elements are in
this array of 32-bit*4-component indexable temp storage that is being declared.

```text
Example:
dcl_indexableTemp x0[23].xy ; x0 is an indexable array of 23 2-component*32-bit elements
dcl_temps          1     ; r0 is a non-indexable temp
```

```text
...
mul r0.xz, x0[r0.w].xww, float4 0.5f,0,0.1f,0
               ; Fetch array Element
                 at offset r0.w (integer), and multiply
                 the .xw components of the retrieved
                 value by immediate values 0.5f and 0.1f
                 respectively, placing the result in r0.xz.
```

##### Restrictions

1. Total storage for r# and x#[n] declared must be <= to 4096
   registers (regardless of how many components individual x# registers are declared with).
2. A given x# cannot be declared multiple times (such as to
   try to use different component masks or different sizes).

<a id="inst_oDepthDCL"></a>

#### Output Depth Register Declaration Statement

```text
dcl_output oDepth
```

Stages: [Pixel Shader](pixel-shaders.md).

Declare that the Pixel Shader intends to write to its scalar
output oDepth register.

##### Semantics

For details see [oDepth](pixel-shaders.md#depth-output).

<a id="inst_ConservativeoDepthDCL"></a>

#### Conservative Output Depth Register Declaration Statement


```text
dcl_output oDepthGE
dcl_output oDepthLE
```

Stages: [Pixel Shader](pixel-shaders.md).

Declare an output to be written that represents a
[System Interpreted Value](#system-values).

##### Semantics

For details see [Conservative Output Depth](pixel-shaders.md#conservative-depth).

##### Restrictions

The output kind must select either [depthGreaterEqual](pixel-shaders.md#conservative-depth) or
[depthLessEqual](pixel-shaders.md#conservative-depth).


<a id="inst_oMaskDCL"></a>

#### Output Mask Register Declaration Statement

```text
dcl_output oMask
```

Stages: [Pixel Shader](pixel-shaders.md).

Declare that the Pixel Shader intends to write to its scalar
output oMask register.

##### Semantics

For details see [oMask](pixel-shaders.md#output-coverage).

<a id="inst_threadGroupDCL"></a>

#### dcl_thread_group (Thread Group Declaration)

```text
dcl_thread_group x, y, z
```

Stages: Compute Shader.

Declare thread group size.

##### Semantics

This thread group declaration must
appear once in a Compute Shader.

x, y and z are unsigned 32-bit integers.

```text
1 <= x <= 1024
1 <= y <= 1024
1 <= z <= 64
x*y*z <= 1024
```

<a id="inst_threadIDDCL"></a>

#### dcl_input vThread* (Compute Shader Input Thread/Group ID Declarations)

```text
dcl_input {vThreadID.xyz|vThreadGroupID.xyz|
           vThreadIDInGroup.xyz|vThreadIDInGroupFlattened}
```

Stages: Compute Shader.

Declare compute shader input IDs.

##### Semantics


The Compute Shader uses `dcl_input` to declare the following unsigned
32-bit integer identifiers:


- [`vThreadID`](compute.md#generated-identifiers).xyz
- [`vThreadGroupID`](compute.md#generated-identifiers).xyz
- [`vThreadIDInGroup`](compute.md#generated-identifiers).xyz
- [`vThreadIDInGroupFlattened`](compute.md#generated-identifiers) (single component)

<a id="inst_uDCLTyped"></a>

#### dcl_uav_typed[_glc][_rov] (Typed UnorderedAccessView (u#) Declaration)


```text
dcl_uav_typed[_glc][_rov]  dstUAV, dimension, type
```


Stages: [All](#profile-stage-availability).

Declare a UAV for use by a shader.

##### Semantics


`dstUAV` identifies a UAV binding. The [root signature](binding.md#root-signatures) maps the binding to its descriptor.


Dimension must be: Buffer, Texture1D,
Texture1DArray, Texture2D, Texture2DArray,
or Texture3D.
This indicates how many dimensions
any instructions accessing the UAV
are providing: 1 (Texture1D, Buffer),
2 (Texture1DArray, Texture2D) or
3 (Texture2DArray, Texture3D).

Type is {UNORM,SNORM,UINT,SINT,FLOAT}.
Operations done with the declared u#
must be compatible with the type
declared here, and the UAV bound
to slot # must also have the same type.

The _glc flag stands for "globally coherent".
The absence of _glc means the UAV is
being declared only as "group coherent"
in the Compute Shader, or "locally coherent"
(single graphics shader invocation) in the
graphics pipeline. See the discussion of these
terms under the Shader Memory Consistency
Model.


All operations through typed, raw or structured UAVs declared with `_rov` obey [ROV ordering](pixel-shaders.md#rov-ordering). ROV declarations are pixel shader declarations and require `ROVsSupported`.


<a id="inst_uDCLRaw"></a>

#### dcl_uav_raw[_glc][_rov] (Raw UnorderedAccessView (u#) Declaration)


```text
dcl_uav_raw[_glc][_rov]  dstUAV
```


Stages: [All](#profile-stage-availability).

Declare a UAV for use by a shader.

##### Semantics

dstUAV is a u# register being declared
as a reference to an UnorderedAccessView
of a Buffer, where the Buffer appears
as a simple 1D array of 32-bit untyped
entries.

Operations performed on the memory may
implicitly interpret the data as having
a type.

The _glc flag stands for "globally coherent".
The absence of _glc means the UAV is
being declared only as "group coherent"
in the Compute Shader, or "locally coherent"
(single graphics shader invocation) in the
graphics pipeline. See the discussion of these
terms under the Shader Memory Consistency
Model.

<a id="inst_uDCLStructured"></a>

#### dcl_uav_structured[_glc][_rov][_opc] (Structured UnorderedAccessView (u#) Declaration)


```text
dcl_uav_structured[_glc][_rov][_opc] dstUAV, structByteStride
```

Stages: [All](#profile-stage-availability).

Declare a UAV for use by a shader.

##### Semantics

dstUAV is a u# register being declared
as a reference to an UnorderedAccessView
of a structured buffer with the specified stride.
The root signature maps this binding to its UAV descriptor.

In SM5.0, `dstUAV` selects a single binding. In SM5.1, it declares a range ID and bounds, followed by the structure stride and register space. The [declaration encoding](#encoding-structured-unordered-access-view-declaration) gives both layouts.

The contents of the structure have no declared type.
Operations performed on the memory may implicitly
interpret the data as having a type.

structByteStride is the size
of the structure in bytes in the buffer
being declared.  This value must be greater
than zero.  structByteStride is of type uint,
and must be a multiple of 4.

Instructions that reference a structured
u# take a 2D address, where the first
component picks [struct], and the second component
picks [offset within struct, in aligned bytes].

The _glc flag stands for "globally coherent".
The absence of _glc means the UAV is
being declared only as "group coherent"
in the Compute Shader, or "locally coherent"
(single graphics shader invocation) in the
graphics pipeline. See the discussion of these
terms under the Shader Memory Consistency
Model.

The `_opc` flag is the order-preserving-counter bit in the structured UAV declaration. The shader uses `imm_atomic_alloc` and `imm_atomic_consume` with a UAV counter. [Counter association and offset](binding.md#uav-counter-offset) define the D3D12 view requirements.


<a id="inst_gDCLRaw"></a>

#### dcl_tgsm_raw (Raw Thread Group Shared Memory (g#) Declaration)

```text
dcl_tgsm_raw  g#, byteCount
```

Stages: Compute Shader.

Declare a reference to a region of shared
memory space available to the Compute
Shader’s thread group.

##### Semantics

The g# being declared is a reference to a
byteCount size block of untyped
shared memory. byteCount must be a multiple
of 4.

The total storage for all g# must be <=
the amount of shared memory available
per thread group, which is 32kB.

In an extreme case, 8192 total g#’s could
be declared each with a byteCount of 4.

An example of the opposite extreme is to
declare a single g# with a byteCount
of 32768.

<a id="inst_gDCLStructured"></a>

#### dcl_tgsm_structured (Structured Thread Group Shared Memory (g#) Declaration)

```text
dcl_tgsm_structured  g#, structByteStride,
                   structCount
```

Stages: Compute Shader.

Declare a reference to a region of shared
Memory space available to the Compute
Shader’s thread group.  The memory is
viewed as an array of structures.

##### Semantics

The g# being declared is a reference to a
structByteStride * structCount Byte
block of shared memory.

structByteStride is a uint in bytes and must
be a multiple of 4.  structCount is a uint.

The total storage for all g# must be <=
the amount of shared memory available
per thread group, which is 32kB, or
8192 32-bit scalars.

In an extreme case, 8192 total g#’s could
be declared, if each has a structByteStride
of 4 and a struct count of 1.

An example of the opposite extreme is to
declare a single g# with, say, a structure
stride of 32kB and a struct count of 1.

<a id="inst_tDCLRaw"></a>

#### dcl_resource_raw (Raw Input Resource (Shader Resource View, t#) Declaration)

```text
dcl_resource_raw  dstSRV
```

Stages: [All](#profile-stage-availability).

Declare a shader resource input and assign it
to a t# - a placeholder register for the resource

##### Semantics

dstSRV is a t# register being declared
as a reference to an ShaderResourceView
of a raw buffer.

The contents of the structure have no type;
operations performed on the memory may implicitly
interpret the data as having a type.

Instructions that reference a raw t#
take a 1D address, an unsigned 32-bit
value specifying the byte offset to
a 32-bit aligned location in the Buffer.
The address must be a multiple of 4 (bytes).

Views bound to t# declared as raw must
have RAW specified on their creation,
otherwise behavior when accessed from a
shader is undefined.

<a id="inst_tDCLStructured"></a>

#### dcl_resource_structured (Structured Input Resource (Shader Resource View, t#) Declaration)

```text
dcl_resource_structured  dstSRV, structByteStride
```

Stages: [All](#profile-stage-availability).

Declare a shader resource input and assign it
to a t# - a placeholder register for the resource

##### Semantics


`dstSRV` identifies an SRV binding for a structured buffer with the specified stride. The root signature maps this binding to its descriptor.


The contents of the structure have no type;
operations performed on the memory may implicitly
interpret the data as having a type.

structByteStride is the size
of the structure in bytes in the buffer
being declared.  This value must be greater
than zero. structByteStride is of type uint

Instructions that reference a structured
t# take a 2D address, where the first
component picks [struct], and the second component
picks [offset within struct, multiple of 32-bits].

<a id="inst_DCL_FUNCTION_BODY"></a>

#### dcl_function_body (Function Body Declaration, historical)


```text
dcl_function_body fb#
```

Stages: All stages supporting [historical interface linkage](#historical-interface-linkage). Unsupported in D3D12.

Declare a function body.

##### Semantics

Declare a unique function body #
whose code will appear later in the
program at: label fb#.

Function bodies are used in
function table declarations.
See [dcl_function_table](#inst_DCL_FUNCTION_TABLE).

In the Hull Shader, where there are multiple
Phases (e.g. Control Point Phase,
Fork Phase, Join Phase), all
function bodies (label fb#) appear
after all the phases (as opposed to
being grouped by phase).

There are no bounds to how many
function bodies can be present.



<a id="inst_DCL_FUNCTION_TABLE"></a>

#### dcl_function_table (Function Table Declaration, historical)

```text
dcl_function_table ft# = {fb#, fb#, ...}
```

Stages: All stages supporting [historical interface linkage](#historical-interface-linkage). Unsupported in D3D12.

Declare a function table.

##### Semantics

Declare a function table as a set of
function bodies that have been declared
earlier.

This is like a C++ vtable except there
is an entry per call site for an interface
instead of per method.

There are no bounds to how many function
bodies can be listed in a function table.

It is valid for a given function body fb#
to be referenced multiple times in
one or more function tables.  This is
a way of sharing common code.

<a id="inst_DCL_INTERFACE"></a>

#### dcl_interface/dcl_interface_dynamicindexed (Interface Declaration, historical)


```text
dcl_function_table ft# = {fb#, fb#, ...}
```

```text
dcl_interface
     fp#[arraySize][numCallSites] = {ft#, ft#, ...}

dcl_interface_dynamicindexed
     fp#[arraySize][numCallSites] = {ft#, ft#, ...}
```

Stages: All stages supporting [historical interface linkage](#historical-interface-linkage). Unsupported in D3D12.

Declare function table pointers (interfaces).

##### Semantics

Each interface declaration identifies the function tables that can supply its method slots.

A function table pointer has a full set of method slots to
avoid the extra level of indirection that a C++ pointer-to-
pointer-to-vtable representation would require (that would also
require that this pointers be 5-tuples).  In the HLSL virtual
inlining model it's always known what global variable/input is
used for a call so we can set up tables per root object.

Function pointer decls indicate which function tables are
legal to use with them.  This also allows derivation of
method correlation information.

The first [] of an interface decl is the array size.
If dynamic indexing is used the decl will indicate
that as shown.  An array of interface pointers can
be indexed statically also, it isn’t required that
arrays of interface pointers mean dynamic indexing.

Numbering of interface pointers starts at 0 for the first
declaration and subsequently takes array size into
account, so the first pointer after a four entry
array fp0[4][1] would be fp4[][].

The second [] of an interface decl is the number
of call sites, which must match the number of bodies in
each table referenced in the decl.

There are no bounds to how many function table (ft#)
choices can be listed in an interface declaration.

A given function table (ft#) can appear more than once
in one or more interface declarations.

##### Restrictions

1. The number of object sites in a shader, which is
    the sum across all fp# declarations of their [arraySize]
    declarations, must be no more than 253.  This
    number corresponds to how many 'this' pointers
    can be present.

2. The number of call sites in a shader, which is the sum
    across all fcall statements of the number of potential
    branch targets, must be no more than 4096.

For example, an fcall that uses a static index
for the first fp[][] dimension counts as one:

```text
fcall fp0[0][0]         // +1
```

An fcall that uses a dynamic index counts as the number
of elements in the array (first [] of dcl_interface):

```text
dcl_interface_dynamicindexed fp1[2][1] = {ft2, ft3, ft4}
...
fcall fp1[r0.z + 0][0]  // +2
```

This limit helps some implementations easily fit
tables of function body selections in Constant Buffer-like
storage.


<a id="family-22-4"></a>

### Resource access instructions

[Common semantics](common-shader-internals.md#resource-access).

<a id="mapping-feedback-instructions"></a>

#### Mapping status and clamp instruction forms

The following shader instructions include combinations of feedback and/or clamp in addition to their basic operation, followed by instructions that examine the feedback return.
If the clamp is used, it is an additional scalar float32 register or immediate operand. If feedback is requested, it comes out in an additional 32 bit scalar register operand that
needs to be fed into instruction(s) that interpret feedback.

These instructions can be used on Tiled or non-Tiled Resources for all applicable resource dimensions (Buffer, Texture1D/2D/3D). Non-Tiled Resources always appear to be fully mapped.

The suffix `_s` indicates mapping status, and `_cl` indicates LOD clamp.

The following instructions have a mapping status return option [_s] (but no clamp option):

* [`gather4[_s]`](#inst_GATHER4)
* [`gather4_c[_s]`](#inst_GATHER4_C)
* [`gather4_po[_s]`](#inst_GATHER4_PO)
* [`gather4_po_c[_s]`](#inst_GATHER4_PO_C)
* [`ld[_s]`](#inst_LD)
* [`ld2dms[_s]`](#inst_LD2DMS)
* [`ld_uav_typed[_s]`](#inst_LD_UAV_TYPED)
* [`ld_raw[_s]`](#inst_LD_RAW)
* [`ld_structured[_s]`](#inst_LD_STRUCTURED)
* [`sample_l[_s]`](#inst_SAMPLE_L)
* [`sample_c_lz[_s]`](#inst_SAMPLE_C_LZ)

The following instructions have both mapping status [_s] and clamp [_cl] options:

* [`sample[_cl][_s]`](#inst_SAMPLE)
* [`sample_b[_cl][_s]`](#inst_SAMPLE_B)
* [`sample_d[_cl][_s]`](#inst_SAMPLE_D)
* [`sample_c[_cl][_s]`](#inst_SAMPLE_C)

The following instruction examines the status return from any of the above instructions:

* `check_access_mapped`

There is no mapping status feedback for memory write instructions such as `store_uav_*`.

The [check_access_mapped](#inst_CHECKACCESSMAPPED) instruction interprets the status return from a memory access and
indicates whether all data being accessed was mapped in the resource - true (0xFFFFFFFF) or false (0x00000000).

<a id="status-operand-order"></a>

##### Mapping-status operand order

A mapping-status instruction has two destinations: the data result followed by the scalar status destination. The ordinary source operands follow them. For the clamp/status opcodes of `sample`, `sample_b`, `sample_d` and `sample_c`, the LOD clamp is the final source operand. An unused status destination is `null`. A zero clamp preserves the unclamped form.

The [mapping-status instruction forms](#mapping-feedback-instructions) give the permitted suffix combinations. [Mapping feedback](common-shader-internals.md#mapping-feedback) defines status interpretation and feature availability.

##### Status aggregation

If a tiled resource access consists of several constituent
bytecode instructions, e.g., for structured resources, the compiler aggregates
individual feedback values via the OR operation to produce the final feedback
value. Therefore, programmers see a single feedback value for such a complex
access.

<a id="inst_BUFINFO"></a>

#### bufinfo

```text
bufinfo      dest[.mask],
             srcResource
```

Stages: [All](#profile-stage-availability).

Query the element count on a Buffer (but not Constant Buffer).

##### Semantics

srcResource can be a Buffer (not a Constant Buffer) in an
SRV (t#) or UAV (u#).
All components in dest[.mask] receive the
integer number of elements in the Buffer’s Shader
Resource View.  The number of elements depends on the
view parameters such as memory format.

For a Typed Buffer SRV or UAV, the return value is
the number of elements in the View (where an element
is one unit of the typed format).

For a Raw Buffer SRV or UAV, the return value is
the number of bytes in the view.

For a Structured Buffer SRV or UAV, the return value is
the number of structures in the view.

<a id="gather-encoding"></a>

<a id="gather-result-swizzle"></a>

<a id="inst_GATHER4"></a>

#### gather4

[Common operation](common-shader-internals.md#gather).

```text
gather4[_aoffimmi(u,v)][_s]  dest[.mask],
                             srcAddress[.swizzle],
                             srcResource[.swizzle],
                             srcSampler[.select_component]
```

Stages: [All](#profile-stage-availability).

Gathers the four texels that would be used in a bi-linear
filtering operation and packs them into a single register.
Only works with 2D or CubeMap textures (incl arrays).
Only the addressing modes of the sampler are used and the
top level of any mip pyramid is used.

##### Semantics

This behaves like the [sample](#inst_SAMPLE) instruction, but a filtered
sample is not generated.  The four samples that would contribute
to filtering are placed into xyzw in counter clockwise order
starting with the sample to the lower left of the queried location.  This
is the same as point sampling with (u,v) texture coordinate deltas
at the following locations: (-,+),(+,+),(+,-),(-,-), where the magnitude of the
deltas are always half a texel.

For CubeMap textures when a bi-linear footprint spans an edge texels from the
neighboring face are used.  Corners use the same rules as the Sample instruction,
that is the unknown corner is considered the average of the three impinging face corners.

There are texture format restrictions that apply to gather4 which are
expressed in the [Format List](formats.md).

The swizzle on srcResource allows the returned values to be swizzled arbitrarily
before they are written to the destination.


In SM4.1, `gather4` only supports fetching from the red component.
In SM5.0 and SM5.1, the .select_component on srcSampler chooses which component of the source texture
(r/g/b/a) to read 4 texels from.


For formats with float32 components, if the value being
fetched is normalized, denormalized, +-0 or +-INF, it is returned
to the shader unaltered.  NaN is returned as NaN, but the
exact bit representation of the NaN may be changed.  For
TextureCubes, since at corners some synthesis of the missing 4th
texel must occur, the notion of returning bits "unchanged"
for the synthesized texel does not apply, and denorms could
be flushed.

Note for hardware implementations: Optimizations in traditional bilinear
filtering that detect samples directly on texels and skip reading of
texels that would have weight 0 cannot be leveraged with gather4.  gather4
always returns all requested texels.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.

<a id="inst_GATHER4_C"></a>

#### gather4_c

[Common operation](common-shader-internals.md#comparison-gather-details).

```text
gather4_c[_aoffimmi(u,v)][_s]   dest[.mask],
                                srcAddress[.swizzle],
                                srcResource[.swizzle],
                                srcSampler[.R],
                                srcReferenceValue // single component selected
```

Stages: [All](#profile-stage-availability).

Same as gather4, except performs comparison on texels,
similar to sample_c.

##### Semantics

See existing sample_c for how srcReferenceValue gets compared
against each fetched texel.  Unlike sample_c, gather4_c simply
returns each comparison result, rather than filtering them.

For TextureCube corners, where there are 3 real texels
and a 4th must be synthesized, the synthesis must
occur after the comparison step.  Note this means
the returned comparison result for the synthesized texel
can be 0, 0.33…, 0.66…, or 1.  Some implementations may
only return either 0 or 1 for the synthesized texel.  Aside
from this listing of possible results, the method for
synthesizing the texel is unspecified.

For formats with float32 components, if the value being
fetched is normalized, or +-INF, it is used in the
comparison operation untouched.  NaN is used in the
comparison operation as NaN, but the exact bit representation
of the NaN may be changed.  Denorms are flushed to zero going
into the comparison.  For TextureCubes, since at corners
some synthesis of the missing 4th texel must occur, the notion of
returning bits "unchanged" for the synthesized texel does not apply.

Formats supported for gather4_c are same as those supported
for sample_c.  These are single-component formats,
thus the .R on srcSampler (as opposed to an arbitrary swizzle).

gather4_c on an unbound resource returns 0.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.

<a id="programmable-gather-offsets"></a>

<a id="inst_GATHER4_PO"></a>

#### gather4_po


[Common operation](common-shader-internals.md#gather-programmable-offsets).

```text
gather4_po[_s]  dest[.mask],
                srcAddress[.swizzle],
                srcOffset[.swizzle],
                srcResource[.swizzle],
                srcSampler[.select_component]
```

Stages: [All](#profile-stage-availability).

Variant of gather4, where instead of supporting an
immediate offset [-8..7], the offset comes as a parameter
to the instruction, and also has larger range of [-32..31].

##### Semantics

The first 2 components of the 4-vector offset parameter supply
32-bit integer offsets.  The other components of this
parameter are ignored.

The 6 least significant bits of each offset value is
honored as a signed value, yielding [-32..31] range.

gather4po only works with 2D textures (unlike gather4,
which also works with TextureCubes).

The only modes honored in the sampler are the addressing modes.
Only the most detailed mip in the resource view is used.

Note that if the address falls on a texel center, this does not
mean the other texels can be zeroed out.

The srcSampler parameter includes [.select_component],
allowing any single component of a texture to be retrieved
(including returning defaults for missing components).

For formats with float32 components, if the value being
fetched is normalized, denormalized, +-0 or +-INF, it is returned
to the shader unaltered.  NaN is returned as NaN, but the
exact bit representation of the NaN may be changed.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.


<a id="inst_GATHER4_PO_C"></a>

#### gather4_po_c


[Common operation](common-shader-internals.md#comparison-gather-details).

```text
gather4_po_c[_s]    dest[.mask],
                    srcAddress[.swizzle],
                    srcOffset[.swizzle],
                    srcResource[.swizzle],
                    srcSampler[.R],
                    srcReferenceValue // single component selected
```

Stages: [All](#profile-stage-availability).

Same as gather4_po, except performs comparison on texels,
similar to sample_c.

##### Semantics

See existing sample_c for how srcReferenceValue gets compared
against each fetched texel.  Unlike sample_c, gather4_po_c simply
returns each comparison result, rather than filtering them.

gather4_po_c, like gather4_po, only works with 2D textures.
This is unlike gather4_c, which also works with TextureCubes.

For formats with float32 components, if the value being
fetched is normalized, or +-INF, it is used in the
comparison operation untouched.  NaN is used in the
comparison operation as NaN, but the exact bit representation
of the NaN may be changed.  Denorms are flushed to zero going
into the comparison.

Formats supported for gather4_po_c are same as those supported
for sample_c. These are single-component formats,
thus the .R on srcSampler (as opposed to an arbitrary swizzle).

gather4_po_c on an unbound resource returns 0.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.


<a id="inst_LD"></a>

#### ld


[Common operation](common-shader-internals.md#texture-loads).

```text
ld[_aoffimmi(u,v,w)][_s]
    dest[.mask],
    srcAddress[.swizzle],
    srcResource[.swizzle]
```

Stages: [All](#profile-stage-availability).

Simplified alternative to the "sample" instruction.
Using the provided integer address, ld fetches data from
the specified Buffer/Texture without any filtering
(e.g. point sampling). The source data may come from
any [Resource Type](resources.md), other than TextureCube.

Unlike "sample", "ld" is also capable of fetching data from
Buffers.

This instruction is available in all shader stages.

##### Semantics

srcAddress provides the set of texture coordinates needed to
perform the sample in the form of unsigned integers. If
srcAddress is out of the range[0...(#texels in dimension -1)],
then out-of-bounds behavior is invoked, where ld returns 0 in all
non-missing components of the format of the SrcResource, and the
default for missing components (see [Defaults for Missing Components](formats.md#missing-components)).
An application wishing any more flexible control over out-of-range address behavior
should use the sample instruction instead, as it honors address wrap/mirror/clamp/border
behavior defined as sampler state.

srcAddress.a (post-swizzle) always provides an unsigned
integer mipmap level.  If the value is out of the range
[0...(num miplevels in resource-1)]), then out-of-bounds
behavior is invoked.  If the resource is a Buffer, which
can not have any mipmaps, then srcAddress.a is ignored.

srcAddress.gb (post-swizzle) are ignored for Buffers and
Texture1D (non-Array).
srcAddress.b (post-swizzle) is ignored for Texture1D Arrays
and Texture2Ds.

For Texture1D Arrays, srcAddress.g (post-swizzle) provides the
array index as an unsigned integer.  If the value is out of the
range of available array indices [0...(array size-1)], then
out-of-bounds behavior is invoked.

For Texture2D Arrays, srcAddress.b (post-swizzle) provides
the array index, otherwise with same semantics as for
Texture1D described above.

srcResource is a texture register (t#) which must have
been [declared](#inst_tDCL), identifying which Texture or Buffer to fetch from.

Fetching from t# that has nothing bound to it returns
0 for all components.

##### Address Offset

The optional [_aoffimmi(u,v,w)] suffix (address offset by
immediate integer) indicates that the texture coordinates for
the ld are to be offset by a set of provided immediate
texel space integer constant values. The literal values are a
set of 4 bit 2's complement numbers, having integer range
[-8,7]. This modifier is defined only
for Texture1D/2D/3D (incl Arrays), and not for Buffers.

The offsets are added to the texture coordinates, in texel
space, relative to the miplevel being accessed by the ld.

Address offsets are not applied along the array axis of
Texture1D/2D Arrays.

_aoffimmi v,w components are ignored for Texture1Ds.

_aoffimmi w component is ignored for Texture2Ds.

Since the texture coordinates for ld are unsigned
integers, if the offset causes the address to go
below zero, it will wrap to a large address, and
result in an out of bounds access.

##### Return Type Control

The data format returned by ld to the destination
register is determined in the same way as described
for the sample instruction; it is based on the format
bound to the srcResource parameter (t#).

As with the sample instruction, returned values for ld
are 4-vectors (with format-specific defaults for components
not present in the format). The swizzle on srcResource
determines how to swizzle the 4-component result coming back
from the texture load, after which .mask on dest determines
which components in dest get updated.

See the [Formats](formats.md#interpretation) section for details on how Formats affect returned data.

When a 32-bit float value is read by ld into a 32-bit register,
the bits are untouched (e.g. denormal values remain denormal).
This is unlike the [sample](#inst_SAMPLE) instructions.

##### Misc. Details

See the [Texture Coordinate Interpretation](common-shader-internals.md#sampler-model) section
for detail on how texture coordinates are mapped to texels.

As there is no filtering associated with the ld instruction,
concepts like LOD bias do not apply to ld. Accordingly there
is no sampler s# parameter.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.

##### Restrictions

1. srcResource must be a t# register, and not a
   TextureCube.  srcResource can't be a ConstantBuffer
   either, but those can't be bound to t# registers anyway.
2. srcAddress must be a temp (r#/x#), constant (cb#) or input (v#)
   register.
3. dest must be a temp (r#/x#) or output (o*#) register.


<a id="inst_LD2DMS"></a>

#### ld2dms

The DXBC instruction is `ld2dms`. DXIL uses `dx.op.textureLoad` with a sample index for multisampled textures.

[Common operation](common-shader-internals.md#msaa-index-bounds).


```text
// Variant of ld for reading individual samples out of
// 2d multisample textures:
ld2dms[_aoffimmi(u,v)][_s]
    dest[.mask],
    srcAddress[.swizzle],
    srcResource[.swizzle],
    sampleIndex (scalar operand)
```

Stages: [All](#profile-stage-availability).

Simplified alternative to the "sample" instruction for MS
resources.  Using the provided integer address and sampleIndex,
ld2dms fetches data from the specified Texture without any
filtering (e.g. point sampling).  sampleIndex does not have
to be a literal in Shader Models 4.1 and later. Those shader models
also permit an unspecified sample count in the resource declaration
and reads through depth/stencil SRVs.

##### Semantics

srcAddress provides the set of texture coordinates needed to
perform the sample in the form of unsigned integers. If
srcAddress is out of the range[0...(#texels in dimension -1)],
ld2dms always returns 0 in all
components present in the format of the resource, and defaults
(0,0,0,1.0f/0x00000001) for missing components.

An application wishing any more flexible
control over out-of-range address behavior should use the
sample instruction instead, as it honors address
wrap/mirror/clamp/border behavior defined as sampler state.

srcAddress.b (post-swizzle) is ignored for Texture2Ds.

For Texture2D Arrays, srcAddress.b (post-swizzle) provides the array index. If the array index is outside [0...(array size-1)], ld2dms returns 0 in all components present in the resource format and defaults (0,0,0,1.0f/0x00000001) for missing components.

srcAddress.a (post-swizzle) is always ignored.  The HLSL
compiler will never output anything there.

srcResource is a texture register (t#) which must have
been [declared](#inst_tDCL), identifying which Texture to fetch from.

Fetching from t# that has nothing bound to it returns
0 for all components.

##### Address Offset

The optional [_aoffimmi(u,v,w)] suffix (address offset by
immediate integer) indicates that the texture coordinates for
the ld2dms are to be offset by a set of provided immediate
texel space integer constant values. The literal values are a
set of 4 bit 2's complement numbers, having integer range
[-8,7].

The offsets are added to the texture coordinates, in texel
space.

Address offsets are not applied along the array axis of Texture2D Arrays.

_aoffimmi w component is ignored for Texture2Ds.

Since the texture coordinates for ld2dms are unsigned integers,
if the offset causes the address to go below zero, it will
wrap to a large address, and result in an out of bounds access,
which like ld returns 0
in all components present in the format of the resource,
and the defaults (0,0,0,1.0f/0x00000001) for missing components.

##### Sample Number

ld2dms operates identically to ld except on 2D multisample resources
with one or more samples, by using the additional (0-based) sampleIndex
operand to identify which sample to read from the resource.

The result of specifying a sampleIndex that exceeds the number of samples in the resource
is undefined, but cannot return data outside of the address space of the device context.

##### Return Type Control

The data format returned by ld2dms to the destination
register is determined in the same way as described
for the sample instruction; it is based on the format
bound to the srcResource parameter (t#).

As with the sample instruction, returned values for ld2dms
are 4-vectors (with format-specific defaults for components
not present in the format). The swizzle on srcResource
determines how to swizzle the 4-component result coming back
from the texture load, after which .mask on dest determines
which components in dest get updated.

See the [Formats](formats.md#interpretation) section for details on how formats affect returned data.

When a 32-bit float value is read by ld2dms into
a 32-bit register, the bits are untouched (e.g. denormal values
remain denormal).  This is unlike the [sample](#inst_SAMPLE) instructions.

##### Misc. Details

See the [Texture Coordinate Interpretation](common-shader-internals.md#sampler-model) section for detail
on how texture coordinates are mapped to texels.

As there is no filtering associated with the ld2dms instruction,
concepts like LOD bias do not apply to ld2dms. Accordingly there
is no sampler s# parameter.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.

##### Restrictions

1. srcResource must be a t# register, and not a
   TextureCube, Texture1D or Texture1DArray.  srcResource can't
   be a ConstantBuffer either, but those can't be bound
   to t# registers anyway.
2. srcAddress and sampleIndex must be a temp (r#/x#),
   constant (cb#) or input (v#) register.
3. dest must be a temp (r#/x#) or output (o*#) register.


<a id="inst_LD_UAV_TYPED"></a>

#### ld_uav_typed (Load UAV Typed)


```text
ld_uav_typed[_s]
         dst0[.mask],
         srcAddress[.swizzle],
         srcUAV[.swizzle]
```

Stages: [All](#profile-stage-availability).

Random-access read of an element
from a typed UAV.

##### Semantics

4 component element read
from srcUAV at the unsigned integer
address in srcAddress, converted to 32bit
per component based on the format, then
written to dst0 in Shader.

srcUAV is a UAV (u#) declared as typed. The bound view format must support typed UAV loads. [Typed UAV load formats](formats.md#typed-uav-loads) defines the required R32 formats, the additional-format set and individually optional formats.

The number of 32-bit unsigned
integer components taken from
address are determined
by the dimensionality of the resource
declared at srcUAV.
Addressing is the same as the ld
instruction.

Out of bounds addressing is the same
as the ld instruction.

As a catchall, the behavior is identical
to the ld instruction if called as:
ld dst0[.mask], srcAddress[.swizzle], srcUAV[.swizzle]
The only difference is that srcUAV is a u# and
ld requires t#.
ld_uav_typed also does not have an aoffimmi modifier.

It is invalid and undefined to use
this instruction on a UAV that is not
declared as typed (e.g. doing this on a
structured or typeless UAV is invalid).

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.


<a id="inst_STORE_UAV_TYPED"></a>

#### store_uav_typed (Store UAV Typed)

```text
store_uav_typed dstUAV.xyzw,
          dstAddress[.swizzle],
          src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Random-access write of an element
into a typed UAV.

##### Semantics

4 component *32bit element written
from src0 to dstUAV at the address
in dstAddress.  dstUAV is
a typed UAV (u#).

The format of the UAV determines format
conversion.

The number of 32-bit unsigned
integer components taken from
address are determined
by the dimensionality of the resource
declared at dstUAV.  This address is
in elements.

Out of bounds addressing
means nothing gets written to memory.

dstUAV always has a .xyzw write mask.
All components must be written.

It is invalid and undefined to use
this instruction on a UAV that is not
declared as typed (e.g. doing this on a
structured or typeless UAV is invalid).

<a id="inst_LD_RAW"></a>

#### ld_raw (Load Raw)


```text
ld_raw[_s]
         dst0[.mask],
         srcByteOffset[.select_component],
         src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Random-access read of a 1-4 32bit
components from a raw buffer

##### Semantics

(1-4) component 32bit read
from src0 at srcByteOffset

src0 must be an SRV (t#), UAV (u#), or, in the Compute Shader, Thread Group Shared Memory (g#).

srcByteOffset specifies the offset to read from.

srcByteOffset specifies the base 32-bit
value in memory for a window of 4 sequential
32-bit values in which data may be read
(depending on the swizzle and mask on other
parameters).

The data read from the raw buffer is equivalent to the
following pseudocode:  where we have the offset, address,
pointer to the buffer contents, stride of the source,
and the data stored linearly:

```text
BYTE *BufferContents;         // from src0
UINT srcByteOffset;              // from srcRegister
BYTE *ReadLocation;           // value to calculate
ReadLocation = BufferContents
            + srcByteOffset;

UINT32 Temp[4];  // used to make code shorter

// apply the source resource swizzle on source data
Temp = read_and_swizzle(ReadLocation, srcSwizzle);

// write the components to the output based on mask
ApplyWriteMask(dstRegister, dstWriteMask, Temp);
```

Out of bounds addressing on u#/t# of any given 32-bit
component returns 0 for that component.

Out of bounds addressing on g# (the bounds of that
particular g#, as opposed to all shared memory) for
any given 32-bit component returns an undefined result.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.


<a id="inst_STORE_RAW"></a>

#### store_raw (Store Raw)

```text
store_raw dst0[.write_mask],
          dstByteOffset[.select_component],
          src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Random-access write of 1-4 32bit components
into typeless memory.

##### Semantics

(1-4) component *32bit components written
from src0 to dst0 at the offset
in dstByteOffset.
No format conversion.

dst0 must be a UAV (u#), or in the
Compute Shader it can also be Thread
Group Shared Memory (g#).

dstByteOffset specifies the base 32-bit
value in memory for a window of 4 sequential
32-bit values in which data may be written
(depending on the swizzle and mask on other
parameters).

The location of the data written is equivalent to the
following pseudocode:  where we have the address,
pointer to the buffer contents,
and the data stored linearly:

```text
BYTE *BufferContents;         // from src0
UINT dstByteOffset;              // source register
BYTE *WriteLocation;           // value to calculate
```

```text
// calculate writing location
WriteLocation = BufferContents
            + dstByteOffset;
```

```text
// calculate the number of components to write
switch (dstWriteMask)
{
    x:    WriteComponents = 1; break;
    xy:   WriteComponents = 2; break;
    xyz:  WriteComponents = 3; break;
    xyzw: WriteComponents = 4; break;
    default:  // only these masks are valid
}
```

```text
// copy the data from the the source register with
//    the swizzle applied
memcpy(WriteLocation, swizzle(src0, src0.swizzle),
         WriteComponents * sizeof(UINT32));
```

The pseudocode above is how the operation functions, but
the actual data does not have to be stored linearly.
dst0 can only have a write mask that is one of the
following: .x, .xy, .xyz, .xyzw.   The writemask determines
the number of 32bit components to write – without gaps.

Out of bounds addressing on u# means nothing is written
to the out of bounds memory (any part that is in bounds
is written correctly).

Out of bounds addressing on g# (the bounds of that
particular g#, as opposed to all shared memory) for
any given 32-bit component causes the entire contents
of all shared memory to become undefined.

<a id="inst_LD_STRUCTURED"></a>

#### ld_structured (Load Structured)

```text
ld_structured[_s]
         dst0[.mask],
         srcAddress[.select_component],
         srcByteOffset[.select_component],
         src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Random-access read of a 1-4 32bit
components from a structured buffer

##### Semantics

(1-4) component 32bit read
from src0 at srcAddress and srcByteOffset

src0 must be an SRV (t#), UAV (u#),
or in the Compute Shader it can
also be Thread Group Shared Memory (g#).

srcAddress specifies the index of the structure
to read.

srcByteOffset specifies the byte offset in the
structure to start reading from.

The data read from the structure is equivalent to the
following pseudocode:  where we have the offset, address,
pointer to the buffer contents, stride of the source,
and the data stored linearly:

```text
BYTE *BufferContents;         // from SRV or UAV
 UINT BufferStride;            // from base resource
UINT srcAddress, srcByteOffset;   // from source registers
BYTE *ReadLocation;           // value to calculate
 ReadLocation = BufferContents
            + BufferStride * srcAddress
            + srcByteOffset;

UINT32 Temp[4];  // used to make code shorter

// apply the source resource swizzle on source data
Temp = read_and_swizzle(ReadLocation, srcSwizzle);

// write the components to the output based on mask
ApplyWriteMask(dstRegister, dstWriteMask, Temp);
```

The pseudocode above is how the operation functions, but
the actual data does not have to be stored linearly.
If the data is not stored linearly, the actual operation
of the instruction needs to match the behavior of
the above operation.

Out of bounds addressing on u#/t# of any given 32-bit
component returns 0 for that component, except:
If srcByteOffset (plus swizzle) is what causes out of
bounds access to u#/t#, the returned value for all
component(s) is undefined.

Out of bounds addressing on g# (the bounds of that
particular g#, as opposed to all shared memory) for
any given 32-bit component returns an undefined result.

NOTE:  srcByteOffset is a separate argument from
       srcAddress because it is commonly a literal.
       This parameter separation has not been done for
       atomics on structured memory.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.

<a id="inst_STORE_STRUCTURED"></a>

#### store_structured (Store Structured)

```text
store_structured dst0[.write_mask],
          dstAddress[.select_component],
          dstByteOffset[.select_component],
          src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Random-access write of 1-4 32bit components
into a structured buffer UAV.

##### Semantics

(1-4) component *32bit components written
from src0 to dst0 at the address
in dstAddress and dstByteOffset.
No format conversion.

dst0 must be a UAV (u#), or in the
Compute Shader it can also be Thread
Group Shared Memory (g#).

dstAddress specifies the index of the structure
to write.

dstByteOffset specifies the offset in the structure
to start writing to.

The location of the data written is equivalent to the
following pseudocode:  where we have the offset, address,
pointer to the buffer contents, stride of the source,
and the data stored linearly:

```text
BYTE *BufferContents;         // from dst0
 UINT BufferStride;            // from dst0
UINT dstAddress, dstByteOffset;   // source registers
BYTE *WriteLocation;           // value to calculate
```

```text
// calculate writing location
 WriteLocation = BufferContents
            + BufferStride * dstAddress
            + dstByteOffset;
```

```text
// calculate the number of components to write
switch (dstWriteMask)
{
    x:    WriteComponents = 1; break;
    xy:   WriteComponents = 2; break;
    xyz:  WriteComponents = 3; break;
    xyzw: WriteComponents = 4; break;
    default:  // only these masks are valid
}
```

```text
// copy the data from the the source register with
//    the swizzle applied
memcpy(WriteLocation, swizzle(src0, src0.swizzle),
         WriteComponents * sizeof(INT32));
```

The pseudocode above is how the operation functions, but
the actual data does not have to be stored linearly.
If the data is not stored linearly, the actual operation
of the instruction needs to match the behavior of
the above operation.

dst0 can only have a write mask that is one of the
following: .x, .xy, .xyz, .xyzw.   The writemask determines
the number of 32bit components to write – without gaps.

Out of bounds addressing on u# caused by dstAddress
means nothing is written to the out of bounds memory.

If the dstByteOffset (incl. dstWriteMask) is what causes
out of bounds access to u#, the entire contents of the UAV
become undefined.

Out of bounds addressing on g# (the bounds of that
particular g#, as opposed to all shared memory) for
any given 32-bit component causes the entire contents
of all shared memory to become undefined.

NOTE:  dstByteOffset is a separate argument from
       dstAddress because it is commonly a literal.
       This parameter separation has not been done for
       atomics on structured memory.

<a id="inst_RESINFO"></a>

#### resinfo


```text
resinfo[_uint|_rcpFloat]
        dest[.mask],
        srcMipLevel.select_component,
        srcResource[.swizzle]
```

Stages: [All](#profile-stage-availability).

Query the dimensions of a given input resource.

##### Semantics

srcMipLevel is read as an unsigned integer scalar
(so a single component selector is required for the
source register, if it is not a scalar immediate value).

srcResource is a t# or u# input texture for which the dimensions
are being queried.

dest receives [width, height, depth or array size,
total-mip-count], selected by the write mask.

The returned width, height and depth values are for the
mip-level selected by the srcMipLevel parameter, and are in
number of texels, independent of texel data size.
For multisample resources (texture2D[Array]MS#), width and height
are also returned in texels (not samples).

The total-mip-count return in dest.w is unaffected by the
srcMipLevel parameter.

Note for UAVs (u#), the number of mip levels is always 1.

Note that as specified in [Resource Views](binding.md#view-descriptions), all
aspects of this instruction are based on the characteristics of
the resource view bound at the t#/u#, not the underlying base resource.

Returned values are all floating point, unless the
_uint modifier is used, in which case the returned
values are all integers.  If the _rcpFloat modifier
is used, all returned values are floating point,
and the width, height and depth are returned as
reciprocals (1.0f/width, 1.0f/height, 1.0f/depth),
including INF if width/height/depth are 0 (from
out-of-range srcMipLevel behavior above).  Note that
the _rcpFloat modifier only applies to width, height,
and depth returned values (and does not apply to values
that are set to 0 and thus not returned,
and also does not apply to array size returns).

The swizzle on srcResource allows the returned values
to be swizzled arbitrarily before they are written to the
destination.

If srcResource is a Texture1D, then width is returned in
dest.x, and dest.yz are set to 0.

If srcResource is a Texture1DArray, then width is returned
in dest.x, the array size is returned in dest.y, and dest.z
is set to 0.

If srcResource is a Texture2D, then width and height are
returned in dest.xy, and dest.z is set to 0.

If srcResource is a Texture2DArray, then width and height are
returned in dest.xy, and the array size is returned in dest.z.

If srcResource is a Texture3D, then width, height and depth are
returned in dest.xyz.

If srcResource is a TextureCube, then the width and height of
the individual cube face dimensions are returned in dest.xy,
and dest.z is set to 0.

If srcResource is a TextureCubeArray, then the width
and height the individual cube face dimensions are returned
in dest.xy. dest.z is set to an undefined value.

If a per-resource mip clamp has been specified
on srcResource, resinfo always returns the total
number of mipmaps in the view for the mip count,
regardless of the clamp.  However, if the dimensions
of a given miplevel are requested by resinfo and the
miplevel has been clamped off (e.g. a clamp of 2.2
means that mips 0 and 1 have been clamped off),
the dimensions returned are undefined.  Some
implementations will return: (a) the out of bounds
behavior specified for resinfo when the miplevel
is out of range, other implementations will return
(b) the dimensions of the mip as if it had not been
clamped.

##### Restrictions

1. srcResource must be a t# or u# register that is not
   a Buffer (but it is a Texture*).
2. srcMipLevel must use a single component selector if
   it is not a scalar immediate.
3. Fetching from t# or u# that has nothing bound to it returns 0
   for width, height, depth/arraysize, and total-mip-count.
   Note that the _rcpFloat modifier is still honored in this
   case (thus returning INF for the applicable returned values).
4. If srcMipLevel is out of the range of the available number of
   miplevels in the resource, the behavior for the size return
   (dest.xyz) is identical to that of an unbound t#/u# resource.  The
   total mip count is still returned in dest.w for this case.


<a id="sampling-operands"></a>

<a id="inst_SAMPLE"></a>

#### sample


[Common operation](common-shader-internals.md#sampler-model).

```text
sample[_aoffimmi(u,v,w)][_cl][_s]
        dest[.mask],
        srcAddress[.swizzle],
        srcResource[.swizzle],
        srcSampler
```

Stages: [Pixel Shader](pixel-shaders.md).

Using provided address, sample data from
the specified Element/texture using the filtering
mode identified by the given sampler.  The source data may
come from any [Resource Type](resources.md),
other than Buffers.

##### Semantics

srcAddress provides the set of texture coordinates needed to
perform the sample, as floating point values referencing
normalized space in the texture.  Address wrapping modes
(wrap/mirror/clamp/border etc.) are applied for
texture coordinates outside [0...1] range, taken
from the sampler state (s#), and applied AFTER any
address offset (see further below) is applied to texture
coordinates.

srcResource is a texture register (t#). This is simply
a placeholder for a texture, including the return
data type of the resource being sampled.
All of this information is declared in Shader preamble.  The
actual resource to be sampled is bound to the Shader externally
at slot # (for t#).

srcSampler is a sampler register (s).  This is simply a
placeholder for a collection of filtering controls
(such as point vs. linear, mipmapping and address wrapping
controls).

Note that the set of information required for the hardware
to perform sampling is split into two orthogonal pieces.
First, the texture register provides source data type
information (including for example information about
whether the texture contains SRGB data) and references the
actual memory being sampled.  Second, the sampler register
defines the filtering mode to apply.

##### Array Resources

For Texture1D Arrays, the srcAddress g component (post-swizzle)
selects which Array Slice to fetch from. This is
always treated as a scaled float value, as opposed
to the normalized space for standard texture
coordinates, and a round-to-nearest even is applied on
the value, followed by a clamp to the available BufferArray
range.

For Texture2D Arrays, the srcAddress b component (post-swizzle)
selects which Array Slice to fetch from, otherwise using the
same semantics described for Texture1D Arrays.

##### Address Offset

The optional [_aoffimmi(u,v,w)] suffix (address offset by
immediate integer) indicates that the texture coordinates for
the sample are to be offset by a set of provided immediate
texel space integer constant values. The literal values are a
set of 4 bit 2's complement numbers, having integer range
[-8,7]. This modifier is defined for all Resources,
including Texture1D/2D Arrays and Texture3D,
but it is undefined for TextureCube.

Hardware can take advantage of immediate knowledge that a
traversal over some footprint of texels about a common
location is being performed by a set of sample instructions.
This can be conveyed using _aoffimmi(u,v,w).

The offsets are added to the texture coordinates, in texel
space, relative to each miplevel being accessed.
So even though texture coordinates are provided as
normalized float values, the offset applies a texel-space
integer offset.

Address offsets are not applied along the array axis of
Texture1D/2D Arrays.

_aoffimmi v,w components are ignored for Texture1Ds.

_aoffimmi w component is ignored for Texture2Ds.

Address wrapping modes (wrap/mirror/clamp/border etc.)
from the sampler state (s#) are applied AFTER any
address offset is applied to texture coordinates.

##### Return Type Control

The data format returned by sample to the destination register is
determined by the resource format (DXGI_FORMAT*) bound to the
srcResource parameter (t#). The [format interpretation](formats.md#interpretation) and [floating-point conversion rules](numeric-and-data-rules.md#numeric-3-2-2) define conversion and the returned type.

Returned values are 4-vectors (with format-specific defaults for
components not present in the format). The swizzle on srcResource
determines how to swizzle the 4-component result coming back
from the texture sample/filter, after which .mask on dest
determines which components in dest get updated.

See the [Formats](formats.md#interpretation) section for details on
how Formats affect returned data.

When a 32-bit float value
is read by sample into a 32-bit register,
with point sampling (no filtering), denormal values may or may
not be flushed (but otherwise numbers are unmodified).  In the
unlikely event this uncertainty with point sampling denormal
values is an issue for an application, a workaround is to use
the [ld](#inst_LD) instruction instead, which
guarantees 32-bit float
values are read unmodified.

##### LOD Calculation

See the [deriv_rtx_coarse](#inst_DERIV_RTX_COARSE) and [deriv_rty_coarse](#inst_DERIV_RTY_COARSE)
instructions for details on how derivatives are calculated, in
the process of determining LOD for filtering. The sample
instruction implicitly computes derivatives on the texture
coordinates using the same definition that the deriv* Shader
instructions use.  This does not apply to [sample_l](#inst_SAMPLE_L),
or [sample_d](#inst_SAMPLE_D) instructions.
For those instructions, LOD or derivatives are provided directly
by the application.

For the sample instruction, implementations can choose to
share the same LOD calculation across all 4 pixels
in a 2x2 stamp (but no larger area), or perform
per-pixel LOD calculations.

Given derivatives, the rest of the LOD determination
is described in the [LOD Calculations](common-shader-internals.md#lod-and-anisotropy)
section.

##### Misc. Details

See the [Texture Coordinate Interpretation](common-shader-internals.md#sampler-model) section
for detail on how texture coordinates are mapped to texels.

For Texture1D, srcAddress .gba components
(post-swizzle) are ignored. For Texture1D Arrays,
srcAddress .ba components (post-swizzle) are ignored.
For Texture2Ds, srcAddress .a component (post-swizzle)
is ignored.

Fetching from an input slot that has nothing bound to it
returns 0 for all components.

The `_cl` form supplies an additional scalar float32 LOD clamp as the final source operand. Zero disables that clamp. [Operand order](#status-operand-order) identifies the status and clamp positions.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.

##### Restrictions

1. srcResource must be a t# register. srcResource can't be a
   ConstantBuffer either, but those
   can't be bound to t# registers anyway.
2. srcSampler must be a s# register.
3. srcAddress must be a temp (r#/x#), constantBuffer (cb#),
   input (v#) registers or immediate value(s).
4. dest must be a temp (r#/x#) or output (o*#) register.
5. _aoffimmi(u,v,w) is not permitted for TextureCubes.


<a id="inst_SAMPLE_B"></a>

#### sample_b


[Common operation](common-shader-internals.md#bias-input-bounds).

```text
sample_b[_aoffimmi(u,v,w)][_cl][_s]
        dest[.mask],
        srcAddress[.swizzle],
        srcResource[.swizzle],
        srcSampler,
        srcLODBias.select_component
```

Stages: [Pixel Shader](pixel-shaders.md).

Using provided address, sample data from
the specified Element/texture using the filtering
mode identified by the given sampler.  The source data may
come from any [Resource Type](resources.md),
other than Buffers.  An additional bias is applied to the level
of detail computed as part of the instruction execution.

##### Semantics

"sample_b" behaves as the "sample" instruction with the addition
of applying the specified srcLODBias value to the level of
detail value computed as part of the instruction execution
prior to selecting the mip map(s).  The srcLODBias value is added
to the computed LOD on a per-pixel basis, along with the sampler
MipLODBias value, prior to the clamp to MinLOD and MaxLOD.

##### Restrictions

1. "sample_b" inherits the same restrictions as the "sample" instruction,
   plus additional restriction(s) below for its additional parameter.
2. the range of srcLODBias is [-16.0f, 15.99f], including both endpoints;
   values outside of this range will produce undefined results
3. srcLODBias must use a single component selector if
   it is not a scalar immediate.


<a id="inst_SAMPLE_D"></a>

#### sample_d


[Common operation](common-shader-internals.md#sample-gradients).

```text
sample_d[_aoffimmi(u,v,w)][_cl][_s]
        dest[.mask],
        srcAddress[.swizzle],
        srcResource[.swizzle],
        srcSampler,
        srcXDerivatives[.swizzle],
        srcYDerivatives[.swizzle]
```

Stages: [All](#profile-stage-availability).

Using provided address, sample data from
the specified Element/texture using the filtering
mode identified by the given sampler.  The source data may
come from any [Resource Type](resources.md),
other than Buffers.  Derivatives are supplied by
the application via extra parameters.

##### Semantics

"sample_d" behaves exactly as the "sample" instruction, except that
derivatives for the source address in the x direction and the
y direction are provided by extra parameters, srcXDerivatives and
srcYDerivatives, respectively.  These derivatives are in normalized
texture coordinate space.

The r, g and b components of srcXDerivatives (post-swizzle)
provide du/dx, dv/dx and dw/dx.  The 'a' component
(post-swizzle) is ignored.

The r, g and b components of srcYDerivatives (post-swizzle)
provide du/dy, dv/dy and dw/dy.  The 'a' component
(post-swizzle) is ignored.

Note that unlike the 'sample' instruction, which is
permitted to share a single LOD calculation across
a 2x2 stamp, sample_d must calculate LOD
completely independently, per-pixel (when used
in the Pixel Shader).

If the derivative inputs to sample_d came from derivative
calculation instructions in the Pixel Shader and
the values include INF/NaN, the behavior of sample_d
may not match the sample instruction (which implicitly
computes the derivative).  i.e. The INF/NaN values
may affect the LOD calculation differently.

Fetching from an input slot that has nothing bound to it
returns 0 for all components.

The `_cl` form supplies an additional scalar float32 LOD clamp as the final source operand. Zero disables that clamp. [Operand order](#status-operand-order) identifies the status and clamp positions.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.

##### Restrictions

1. "sample_d" inherits the same restrictions as
   the "sample" instruction, plus additional
   restriction(s) below for its additional parameters.
2. srcXDerivatives and srcYDerivatives must be temp (r#/x#),
   constantBuffer (cb#), input (v#) registers or immediate
   value(s).


<a id="lod-control-forms"></a>

<a id="inst_SAMPLE_L"></a>

#### sample_l


[Common operation](common-shader-internals.md#lod-operation-controls).

```text
sample_l[_aoffimmi(u,v,w)][_s]
        dest[.mask],
        srcAddress[.swizzle],
        srcResource[.swizzle],
        srcSampler,
        srcLOD.select_component
```

Stages: [All](#profile-stage-availability).

This is identical to [sample](#inst_SAMPLE),
except that LOD is provided directly by the application as a
scalar value, representing no anisotropy.  This instruction
is also available in all programmable Shader stages, not only
the Pixel Shader (as with 'sample').

sample_l supplies srcLOD as the LOD. [Mip selection](common-shader-internals.md#archive-7-18-10) and [bias and clamps](common-shader-internals.md#sampler-lod-bias-and-clamping) determine the selected levels and filtering.

sample_l ignores address derivatives (so filtering behavior
is purely isotropic).  Because derivatives are ignored,
anisotropic filtering behaves as isotropic filtering.

Sampler states `MipLODBias`, `MinLOD` and `MaxLOD` are honored.

Refer to the description of the [sample](#inst_SAMPLE)
instruction for all details of the operation of this
instruction other than the LOD calculation.

Note that when used in the Pixel Shader, sample_l implies
the choice of LOD is per-pixel, with no effect from
neighboring pixels (for example in the same 2x2 stamp).

Fetching from an input slot that has nothing bound to it
returns 0 for all components.

Optional _s modifier appends an additional 32 bit scalar Tiled Resources
shader feedback status output value. Can be NULL (or not present) if not used.
See [Tiled Resources Texture Sampling Features](common-shader-internals.md#mapping-feedback) for details.


<a id="inst_SAMPLE_C"></a>

#### sample_c

[Common operation](common-shader-internals.md#comparison-sampling).


```text
sample_c[_aoffimmi(u,v,w)][_cl][_s]
        dest[.mask],
        srcAddress[.swizzle],
        srcResource.r,    // must be .r swizzle
        srcSampler,
        srcReferenceValue // single component selected
```

Stages: [Pixel Shader](pixel-shaders.md).

Performs a comparison filter.  The primary purpose for sample_c
is to provide a building-block for Percentage-Closer Depth
filtering. The 'c' in sample_c stands for Comparison.

##### Semantics

###### Basic Usage

The operands to sample_c are identical to [sample](#inst_SAMPLE), except
that there is an additional float32 source operand,
srcReferenceValue, which must be a register with
single-component selected, or a scalar literal.

The srcResource parameter must have a .r (red) swizzle.
sample_c operates exclusively on the red component, and returns
a single value.  The .r swizzle on srcResource indicates that
the scalar result is replicated to all components.

The [Format List](formats.md) identifies which Resource Formats
support sample_c.  If sample_c is used with a Resource that is
not a Texture1D/1DArray/2D/2DArray/Cube/CubeArray, or the format is
not supported in the Format List, then sample_c produces
undefined results.

###### Detailed Function

The instruction compares `srcReferenceValue` against each sampled texel and filters the comparison results. [Comparison sampling](common-shader-internals.md#comparison-sampling) provides more details. See [Comparison component mapping](common-shader-internals.md#comparison-component-mapping) for swizzling.

Fetching from an input slot that has nothing bound to it
returns 0 for all components.

Refer to the description of the [sample](#inst_SAMPLE) instruction for all
details of the operation of this instruction other than
specified here.


<a id="inst_SAMPLE_C_LZ"></a>

#### sample_c_lz

[Common operation](common-shader-internals.md#lod-operation-controls).

```text
sample_c_lz[_aoffimmi(u,v,w)][_s]
        dest[.mask],
        srcAddress[.swizzle],
        srcResource.r,    // must be .r swizzle
        srcSampler,
        srcReferenceValue // single component selected
```

Stages: [All](#profile-stage-availability).

Same as [sample_c](#inst_SAMPLE_C), except LOD is 0, and
derivatives are ignored (as if they are 0).  The 'lz' stands
for level-zero.  Because derivatives are ignored, this
instruction is available in shaders other than the
Pixel Shader.

If this is used with a mipmapped texture, LOD 0 gets sampled,
unless the sampler has an LOD clamp which places the
LOD somewhere else, or if there is an LOD Bias, which
would simply bias starting from 0.  Because derivatives are
ignored, anisotropic filtering behaves as isotropic filtering.

The point of this instruction is that in Pixel Shaders
it can be used inside varying flow control when the
texture coordinates are derived in the shader, unlike
[sample_c](#inst_SAMPLE_C).  For further
details on this issue, see
[Interaction of Varying Flow Control With Screen Derivatives](pixel-shaders.md#derivative-flow).

Fetching from an input slot that has nothing bound to it
returns 0 for all components.

This instruction is available in other shaders as well
(not just the Pixel Shader), for consistency.

<a id="inst_SAMPLEINFO"></a>

#### sampleinfo

```text
sampleinfo[_uint]    dest[.mask], srcResource[.swizzle]
```

Stages: [All](#profile-stage-availability).

Query the number of samples in a given shader resource view or in the rasterizer.

##### Semantics

Returns the number of samples for the given resource or the rasterizer. Only
valid for resources that can be loaded using ld2dms unless the "rasterizer" is specified
as srcResource.  srcResource could be t# register (a shader resource view) or "rasterizer" register.

The instruction computes the following vector (SampleCount,0,0,0).
The swizzle on srcResource allows the returned values to be swizzled arbitrarily
before they are written to the destination.
Returned value is floating point, unless the _uint modifier is used, in which case the returned
value is integer.
If there is no resource bound to the specified slot, 0 is returned.

<a id="inst_SAMPLEPOS"></a>

#### samplepos

```text
samplepos  dest[.mask],
           srcResource[.swizzle],
           sampleIndex (scalar operand)
```

Stages: [All](#profile-stage-availability).

Query the position of a sample in a given shader resource view or in the rasterizer.

##### Semantics

Returns the 2D sample position of sample # sampleIndex for the given resource.  Only
valid for resources that can be loaded using ld2dms unless the "rasterizer" is specified
as srcResource.

srcResource could be t# register (a shader resource view) or "rasterizer" register.

The instruction computes the following floating point vector (Xposition, Yposition, 0, 0).

The swizzle on srcResource allows the returned values to be swizzled arbitrarily
before they are written to the destination.
The sample position is relative to the pixel's center, based on the [Pixel Coordinate System](rasterization.md#pixel-coordinates).
See the [restriction on querying programmable sample positions](rasterization.md#sample-shader-samplepos).

If sampleIndex is out of bounds a zero vector is returned.
If there is no resource bound to the specified slot, 0 is returned.

SamplePos can be used for things like custom resolves in shader code. While it could be directly
exposed to the users (ie: they just set things up in constant buffers) this would prevent multi-GPU
scenarios from being able to change things behind the scenes.

<a id="inst_EVAL_SAMPLE_INDEX"></a>

#### eval_sample_index

[Sample locations and index bounds](pixel-shaders.md#pull-bounds).

```text
eval_sample_index     dest[.mask],
                srcResource[.swizzle],
                sampleIndex (scalar operand)
```

Stages: [Pixel Shader](pixel-shaders.md).

Evaluate at sample location by index within pixel.

##### Semantics

Evaluate resource at specified sample index.

srcResource cannot be position.

Interpolation mode from attribute declaration: linear or linear_no_perspective.  Presence of centroid or sample on attrib declaration ignored.

Attributes with constant interpolation also allowed, in which case sampleIndex has no effect on the result.

The index range declaration (dcl_indexRange) that allows input registers to be indexed when referenced within shader code also applies
to references to input registers by pull-model eval* operations. All existing restrictions on the dcl_indexRange declaration remain unchanged.
One restriction in particular is that the interpolation mode on all elements in the range being declared is identical.

If sampleIndex is out of bounds, results are undefined.

<a id="inst_EVAL_CENTROID"></a>

#### eval_centroid

[Common operation](pixel-shaders.md#pull-model).

```text
eval_centroid     dest[.mask],
                srcResource[.swizzle],
```

Stages: [Pixel Shader](pixel-shaders.md).

Evaluate at centroid location within pixel.

##### Semantics

Evaluate resource at centroid.

srcResource cannot be position.

Interpolation mode from attribute declaration: linear or linear_no_perspective.  Presence of centroid or sample on attrib declaration ignored.

Attributes with constant interpolation also allowed, in which case the fact that centroid is being requested has no effect on the result.

The index range declaration (dcl_indexRange) that allows input registers to be indexed when referenced within shader code also applies
to references to input registers by pull-model eval* operations. All existing restrictions on the dcl_indexRange declaration remain unchanged.
One restriction in particular is that the interpolation mode on all elements in the range being declared is identical.

<a id="inst_EVAL_SNAPPED"></a>

#### eval_snapped

[Common operation](pixel-shaders.md#pull-offsets).

```text
eval_snapped    dest[.mask],
                srcResource[.swizzle],
                pixelOffset (int4 operand)
```

Stages: [Pixel Shader](pixel-shaders.md).

Evaluate an attribute at an offset from the center of the fine or coarse pixel in units of 1/16 of a fine pixel.

##### Semantics

For each axis independently, an extent of 1, 2 or 4 fine pixels selects the low 4, 5 or 6 bits of the corresponding offset component. Interpret these bits as a signed integer. See [snapped evaluation offsets](pixel-shaders.md#pull-offsets) for the ranges and conversion tables.

srcResource cannot be position.

Interpolation mode from attribute declaration: linear or linear_no_perspective.  Presence of centroid or sample on attrib declaration is
ignored and the default interpolation mode is used.

Attributes with constant interpolation also allowed, in which case pixelOffset has no effect on the result.

The index range declaration (dcl_indexRange) that allows input registers to be indexed when referenced within shader code also applies
to references to input registers by pull-model eval* operations. All existing restrictions on the dcl_indexRange declaration remain unchanged.
One restriction in particular is that the interpolation mode on all elements in the range being declared is identical.

```text
For 1x1 shading, only the least significant 4 bits of each component (U, V) of pixelOffset are used. The conversion from the 4-bit fixed point to
float is as follows (MSB...LSB), where the MSB is both a part of the fraction and determines the sign:
•    1000 = -0.5f    (-8 / 16)
•    1001 = -0.4375f (-7 / 16)
•    1010 = -0.375f  (-6 / 16)
•    1011 = -0.3125f (-5 / 16)
•    1100 = -0.25f   (-4 / 16)
•    1101 = -0.1875f (-3 / 16)
•    1110 = -0.125f  (-2 / 16)
•    1111 = -0.0625f (-1 / 16)
•    0000 =  0.0f    ( 0 / 16)
•    0001 =  0.0625f ( 1 / 16)
•    0010 =  0.125f  ( 2 / 16)
•    0011 =  0.1875f ( 3 / 16)
•    0100 =  0.25f   ( 4 / 16)
•    0101 =  0.3125f ( 5 / 16)
•    0110 =  0.375f  ( 6 / 16)
•    0111 =  0.4375f ( 7 / 16)
```

Note that the left and top edges of a pixel are included, but the bottom and right edges are not.

Bits above the selected width are ignored. The following example uses a four-bit offset.

As an example, an implementation can take this shader provided offset and obtain a full 32-bit fixed point value (28.4) spanning the valid range by performing:

```text
iU = (iU<<28)>>28  // keep lowest 4 bits and sign extend, yielding [-8..7]
```

If an implementation needed to map this to a floating point offset, that would simply be:
```text
fU = ((float)iU)/16
```

In practice, implementers will find shortcuts to the desired effect for their situation.

<a id="inst_CHECKACCESSMAPPED"></a>

#### check_access_mapped


[Common operation](common-shader-internals.md#mapping-feedback).

```text
check_access_mapped dest, srcStatus.select_component
```

Stages: [All](#profile-stage-availability).

See the [CheckAccessFullyMapped](common-shader-internals.md#archive-5-9-4-5-3)
section for details on how this instruction operates.

The instruction writes the fully mapped predicate to `dest`. [Mapping-status interpretation](#mapping-feedback-instructions) specifies the true and false bit patterns.


<a id="family-22-5"></a>

### Raster instructions

[Common semantics](pixel-shaders.md#derivatives).

<a id="inst_DISCARD"></a>

#### discard

[Common operation](pixel-shaders.md#helper-lanes).

```text
discard{_z|_nz} src0.select_component
```

Stages: [Pixel Shader](pixel-shaders.md).

Conditionally flag results of Pixel Shader to be
discarded when the end of the program is reached.

##### Semantics

The discard* instruction flags the current pixel as
terminated, while continuing execution, so that
other pixels executing in parallel may obtain
derivatives if necessary.  Even though execution continues,
all Pixel Shader output writes before or after the "discard*"
instruction are discarded.

For discard_z, if all bits in src0.select_component are zero,
then the pixel is discarded.

For discard_nz, if any bits in src0.select_component are nonzero,
then the pixel is discarded.

In addition, the discard* instruction can be present inside
any flow control construct.

Multiple discard instructions may be present in a Shader,
and if any is executed, the pixel is terminated.

<a id="legacy-derivatives"></a>

#### deriv_rtx and deriv_rty (SM4)


The SM4.0 opcodes `deriv_rtx` and `deriv_rty` compute the rate of change of each post-swizzle float32 source component in render-target x and y, respectively. SM5.0 adds explicit coarse and fine derivative opcodes.

The SM4.0 instructions take a destination and one source operand. They support `_sat`, source negate and source absolute value. They are pixel shader instructions. Only a single x,y derivative pair is computed for each 2x2 stamp of pixels.

[Pixel shader derivatives](pixel-shaders.md#derivatives) defines the derivative calculation and control-flow restrictions.


<a id="inst_DERIV_RTX_COARSE"></a>

#### deriv_rtx_coarse

```text
deriv_rtx_coarse[_sat]     dest[.mask],
                [-]src0[_abs][.swizzle],
```

Stages: [Pixel Shader](pixel-shaders.md).

Rate of change of contents of each (float32) component of Src0 (post-swizzle), wrt. RenderTarget x direction ("rtx") or RenderTarget y direction (see deriv_rty_coarse). Only a single x,y derivative pair is computed for each 2x2 stamp of pixels.

##### Semantics

The data in the current Pixel Shader invocation
may or may not participate in the calculation of the
requested derivative, given the derivative will
be calculated only once per 2x2 quad: As an example, the
x derivative could be a delta from the top row of
pixels, and the y direction (deriv_rty_coarse)
could be a delta from the left column of pixels.
The exact calculation is up to the hardware vendor.
There is also no specification dictating how the
2x2 quads will be aligned/tiled over a primitive.

For information about how multisampling affects derivatives,
see the [Pixel Shader Derivatives](pixel-shaders.md#derivatives)
section.

<a id="inst_DERIV_RTY_COARSE"></a>

#### deriv_rty_coarse

```text
deriv_rty_coarse[_sat]     dest[.mask],
                [-]src0[_abs][.swizzle],
```

Stages: [Pixel Shader](pixel-shaders.md).

See [deriv_rtx_coarse](#inst_DERIV_RTX_COARSE).

<a id="inst_DERIV_RTX_FINE"></a>

#### deriv_rtx_fine

```text
deriv_rtx_fine[_sat]     dest[.mask],
                [-]src0[_abs][.swizzle],
```

Stages: [Pixel Shader](pixel-shaders.md).

Rate of change of contents of each (float32) component of Src0 (post-swizzle), wrt. RenderTarget x direction ("rtx") or RenderTarget y direction (see deriv_rty_fine). Each pixel in the 2x2 stamp gets a unique pair of x/y derivative calculations (looking at both deriv_rtx_fine and deriv_rty_fine).

##### Semantics

The data in the current Pixel Shader invocation
always participates in the calculation of the
requested derivative.  In the 2x2 pixel quad
the current pixel falls within, the x derivative
is the delta of the row of 2 pixels including the
current pixel.  The y derivative is the delta of
the column of 2 pixels including the current pixel.
There is no specification dictating how the
2x2 quads will be aligned/tiled over a primitive.

For information about how multisampling affects derivatives,
see the [Pixel Shader Derivatives](pixel-shaders.md#derivatives)
section.

<a id="inst_DERIV_RTY_FINE"></a>

#### deriv_rty_fine

```text
deriv_rty_fine[_sat]     dest[.mask],
                [-]src0[_abs][.swizzle],
```

Stages: [Pixel Shader](pixel-shaders.md).

See [deriv_rtx_fine](#inst_DERIV_RTX_FINE).

<a id="inst_LOD"></a>

#### lod


[Common operation](common-shader-internals.md#lod-query-boundaries).

```text
lod  dest[.mask],
     srcAddress[.swizzle],
     srcResource[.swizzle],
     srcSampler
```

Stages: [Pixel Shader](pixel-shaders.md).

Returns the LOD (level of detail) that would be used for texture
filtering.

##### Semantics

This behaves like the [sample](#inst_SAMPLE) instruction, but a filtered sample
is not generated.  The instruction computes the following vector (ClampedLOD, NonClampedLOD, 0, 0).
NonClampedLOD is a computed LOD value that ignores any clamping
from either the sampler or the texture (ie: it can return
negative values.)
ClampedLOD is a computed LOD value that would be used by the actual sample instruction.
The swizzle on srcResource allows the returned values to be swizzled arbitrarily
before they are written to the destination.

If there is no resource bound to the specified slot, 0 is returned.

If the sampler is using anisotropic filtering the LOD should
correspond to the fractional mip level based on the smaller
axis of the elliptical footprint.

This is valid for the following texture types:  Texture1D,
Texture2D, Texture3D and TextureCube.

The lod instruction is not defined when used with a sampler that
specifies point mip filtering, specifically, any D3D12_FILTER enum
that ends in MIP_POINT.
(An example of this would be D3D12_FILTER_MIN_MAG_MIP_POINT.)


<a id="family-22-6"></a>

### Condition computing instructions

[Common semantics](numeric-and-data-rules.md#numeric-3-1).

<a id="inst_EQ"></a>

#### eq (equality comparison)

```text
eq     dest[.mask],
    [-]src0[_abs][.swizzle],
    [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector floating point equality comparison.

##### Semantics

Performs the float comparison (src0 == src1) for each
component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise 0x0000000 is returned.

Denorms are flushed before comparison (original source registers untouched).
See [floating-point comparisons](numeric-and-data-rules.md#floating-point-comparisons).

<a id="inst_GE"></a>

#### ge (greater-equal comparison)

```text
ge     dest[.mask],
    [-]src0[_abs][.swizzle],
    [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector floating point greater-equal comparison.

##### Semantics

Performs the float comparison (src0 >= src1) for each
component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise 0x0000000 is returned.

Denorms are flushed before comparison (original source registers untouched).
See [floating-point comparisons](numeric-and-data-rules.md#floating-point-comparisons).

<a id="inst_IGE"></a>

#### ige (integer greater-equal comparison)

```text
ige    dest[.mask],
       src0[.swizzle],
       src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector integer greater-equal comparison.

##### Semantics

Performs the integer comparison (src0 >= src1) for each
component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise 0x0000000 is returned.

<a id="inst_IEQ"></a>

#### ieq (integer equality comparison)

```text
ieq    dest[.mask],
       src0[.swizzle],
       src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector integer equality comparison.

##### Semantics

Performs the integer comparison (src0 == src1) for each
component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise 0x0000000 is returned.

<a id="inst_ILT"></a>

#### ilt (integer less-than comparison)

```text
ilt    dest[.mask],
       src0[.swizzle],
       src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector integer less-than comparison.

##### Semantics

Performs the integer comparison (src0 < src1) for each
component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise 0x0000000 is returned.

<a id="inst_INE"></a>

#### ine (integer not-equal comparison)

```text
ine    dest[.mask],
       src0[.swizzle],
       src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector integer not-equal comparison.

##### Semantics

Performs the integer comparison (src0 != src1) for each
component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise 0x0000000 is returned.

<a id="inst_LT"></a>

#### lt (less-than comparison)

```text
lt     dest[.mask],
    [-]src0[_abs][.swizzle],
    [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector floating point less-than comparison.

##### Semantics

Performs the float comparison (src0 < src1) for each
component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise 0x0000000 is returned.

Denorms are flushed before comparison (original source registers untouched).
See [floating-point comparisons](numeric-and-data-rules.md#floating-point-comparisons).

<a id="inst_NE"></a>

#### ne (not-equal comparison)


```text
ne     dest[.mask],
    [-]src0[_abs][.swizzle],
    [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector floating point not-equal comparison.

##### Semantics

Performs the float comparison (src0 != src1) for each
component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise (false) 0x0000000 is returned.

Denorms are flushed before comparison (original source registers untouched).
See [floating-point comparisons](numeric-and-data-rules.md#floating-point-comparisons).


<a id="inst_UGE"></a>

#### uge (unsigned integer greater-equal comparison)

```text
uge    dest[.mask],
      src0[.swizzle],
      src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector unsigned integer greater-equal comparison.

##### Semantics

Performs the unsigned integer comparison (src0 >= src1) for
each component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise 0x0000000 is returned.

<a id="inst_ULT"></a>

#### ult (unsigned integer less-than comparison)

```text
ult    dest[.mask],
       src0[.swizzle],
       src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise vector unsigned integer less-than comparison.

##### Semantics

Performs the unsigned integer comparison (src0 < src1) for
each component, and writes the result to dest.

If the comparison is true, then 0xFFFFFFFF is returned
for that component.  Otherwise 0x0000000 is returned.

<a id="family-22-7"></a>

### Control flow instructions

[Common semantics](common-shader-internals.md#control-flow-uniformity).

<a id="inst_IF_CONDITION"></a>

#### Branch based on boolean condition: if_condition


```text
if{_z|_nz} src0.select_component
```

Stages: [All](#profile-stage-availability).

Branch based on logical OR result.

##### Semantics

```text
if_z r0.x // if all bits in r0.x are zero
   ...
else // (optional)
   ...
endif
if_nz r1.x // if any bit in r1.x is nonzero
   ...
else // (optional)
   ...
endif
```

##### Restrictions

1. The source operands (if 4 component vectors)
   must use a single component selector.
2. The 32-bit register
   supplied by src0 is tested at a bit level,
   and if any bit is nonzero, if_nz will be true,
   or if all bits are zero, if_z will be true.
3. Flow control blocks can nest up to 64
   deep per subroutine (and main).
   The HLSL compiler will not generate subroutines that
   exceed this limit.
   Behavior of control flow instructions beyond 64
   levels deep (per subroutine) is undefined.


<a id="inst_ELSE"></a>

#### else


```text
else
```

Stages: [All](#profile-stage-availability).

##### Semantics

```text
if // any of the various forms of if* statements
   ...
else // (optional)
   ...
endif
```


<a id="inst_ENDIF"></a>

#### endif


```text
endif
```

Stages: [All](#profile-stage-availability).

##### Semantics

```text
if // any of the various forms of if* statements
   ...
else // (optional)
   ...
endif
```


<a id="inst_LOOP"></a>

#### loop


```text
loop
```

Stages: [All](#profile-stage-availability).

Loop which iterates until a break instruction is
encountered.

##### Semantics

```text
loop
    // example of termination condition
    if_nz r0.x
        break
    endif
    ...
endloop
```

##### Restrictions

1. loop can iterate indefinitely, although
   overall execution of the Shader may be forced
   to terminate after some number of instructions are
   executed.
2. Flow control blocks can nest up to 64
   deep per subroutine (and main).
   The HLSL compiler will not generate subroutines that exceed this limit.
   Behavior of control flow instructions beyond 64
   levels deep (per subroutine) is undefined.


<a id="inst_ENDLOOP"></a>

#### endloop


```text
endloop
```

Stages: [All](#profile-stage-availability).

##### Semantics

```text
loop
    // example of termination condition
    if_nz r0.x
        break
    endif
    ...
endloop
```


<a id="inst_CONTINUE"></a>

#### continue


```text
continue
```

Stages: [All](#profile-stage-availability).

Continue execution at the beginning of the current loop.

##### Semantics

```text
loop
    if_nz r0.x
        break
    endif
    if_z r1.x
        ...
        continue
    endif
    ...
endloop
```

##### Restrictions

1. continue can only be used inside a loop/endloop.


<a id="inst_CONTINUE_CONDITION"></a>

#### continuec (conditional)


```text
continuec{_z|_nz} src0.select_component
```

Stages: [All](#profile-stage-availability).

Conditionally continue execution at the beginning of the current loop.

##### Semantics

```text
loop
    if_nz r0.x
        break
    endif
    continuec_z r1.x  // if all bits of r1.x are zero then
                      // continue at beginning of loop.
    ...
    continuec_nz r3.y // if any bit in r3.y is set then
                      // continue at beginning of loop.
    ...
endloop
```

##### Restrictions

1. continuec can only be used inside a loop/endloop.


<a id="inst_BREAK"></a>

#### break


```text
break
```

Stages: [All](#profile-stage-availability).

Break moves the point of execution to
the instruction after the next endloop or endswitch.

##### Semantics

```text
loop
    // example of termination condition
    if_nz r0.x
        break
    endif
    ...
endloop
```

##### Restrictions

1. break must appear within a loop/endloop or
   in a case in a switch/endswitch.
2. For Pixel Shaders, see the rules for
   [Interaction of Varying Flow Control With Screen Derivatives](pixel-shaders.md#derivative-flow),
   where part of the discussion covers implications for
   break instructions.


<a id="inst_BREAK_CONDITION"></a>

#### breakc (conditional)


```text
breakc{_z|_nz} src0.select_component
```

Stages: [All](#profile-stage-availability).

Conditionally move the point of execution to
the instruction after the next endloop or endswitch.

##### Semantics

```text
loop
    // example of termination condition
    breakc_z  r0.x // break if all bits in r0.x are 0
    breakc_nz r1.x // break if any bit in r1.x is nonzero
    ...
endloop
```

##### Restrictions

1. breakc_* must appear within a loop/endloop or
   switch/endswitch.
2. The 32-bit register
   supplied by src0 is tested at a bit level,
   and if any bit is nonzero, breakc_nz will perform the break,
   or if all bits are zero, breakc_z will perform the break.
3. For Pixel Shaders, see the rules for
   [Interaction of Varying Flow Control With Screen Derivatives](pixel-shaders.md#derivative-flow),
   where part of the discussion covers implications for
   breakc instructions.


<a id="inst_CALL"></a>

#### call


```text
call l#
```

Stages: [All](#profile-stage-availability).

Call a subroutine marked by where
the label l# appears in the program.
When a "ret" is encountered, return execution
to the instruction after this call.

##### Semantics

1. Subroutines can nest 32 deep.
2. The return address stack is
   managed transparently by the implementation.
3. If there are already 32 entries on the
   return address stack and a "call" is issued,
   the call is skipped over.
4. There is no automatic parameter stack.
   However the application can use an indexable temporary register
   array (x#[]) to manually implement a stack.
   The subroutine call return addresses are not
   visible though, and orthogonal to any manual
   stack management done by the application.
5. Indexing of the l# parameter is not permitted.
6. The SM4.x bytecode model permits recursion within the call-stack limit.
   Recursion is not permitted in SM5.0 and SM5.1.

##### Example

```text
...
call l3
...
ret
label l3
    ...
    retc_nz r0.x
    ...
ret
```


<a id="inst_CALL_CONDITION"></a>

#### callc (conditional)


```text
callc{_z|_nz} src0.select_component, l#
```

Stages: [All](#profile-stage-availability).

Conditionally call a subroutine marked by where
the label l# appears in the program.
When a "ret" is encountered, return execution
to the instruction after this call.

##### Semantics

1. Subroutines can nest 32 deep.
2. The return address stack is
   managed transparently by the implementation.
3. If there are already 32 entries on the
   return address stack and a "call" is issued,
   the call is skipped over.
4. There is no automatic parameter stack.
   However the application can use an indexable temporary register
   array (x#[]) to manually implement a stack.
   The subroutine call return addresses are not
   visible though, and orthogonal to any manual
   stack management done by the application.
5. Indexing of the l# parameter is not permitted.
6. The 32-bit register
   supplied by src0 is tested at a bit level,
   and if any bit is nonzero, callc_nz will perform the call,
   or if all bits are zero, callc_z will perform the call.
7. The SM4.x bytecode model permits recursion within the call-stack limit.
   Recursion is not permitted in SM5.0 and SM5.1.

##### Example

```text
...
callc_z  r1.y, l3 // if all bits in r1.y are 0, call l3
callc_nz r2.z, l3 // if any bit in r2.z is nonzero, call l3
...
ret
label l3
    ...
    retc_nz r0.x
    ...
ret
```


<a id="inst_CASE"></a>

#### case (in switch)

```text
case [32-bit immediate]
```

Stages: [All](#profile-stage-availability).


See the [switch](#inst_SWITCH) instruction.
SM4.x permits code in fall-through cases.
In SM5.0 and SM5.1, falling through cases is valid only if there is no code added,
so at least multiple cases (including default) can share the same
code block.


<a id="inst_DEFAULT"></a>

#### default (in switch)

```text
default
```

Stages: [All](#profile-stage-availability).


See the [switch](#inst_SWITCH) instruction.
This operates just like default in C.
SM4.x permits code in fall-through cases.
In SM5.0 and SM5.1, falling through is valid only if there is no code added,
so at least multiple cases (including default) can share the same
code block.


##### Restrictions

1. Only one default statement is permitted in a
   switch construct.

<a id="inst_ENDSWITCH"></a>

#### endswitch


```text
endswitch
```

Stages: [All](#profile-stage-availability).

See the [switch](#inst_SWITCH) instruction.



<a id="inst_LABEL"></a>

#### label

```text
label l#
```

Stages: [All](#profile-stage-availability).

##### Semantics

A label can only appear directly after a "ret" instruction
which is not nested in any flow control statements.
In other words, label can only be used to indicate the
beginning of a subroutine.

```text
...
call l3
...
ret
label l3
    ...
    if_nz r0.x
        ret
    endif
    ...
ret
```

##### Restrictions

1. The code before the first label in a program is the main
   program.  All subroutines appear at the end of the program,
   indicated by label statements.

<a id="inst_RET"></a>

#### ret

```text
ret
```

Stages: [All](#profile-stage-availability).

##### Semantics

If within a subroutine, return to the instruction
after the call.  If not inside a subroutine,
terminate program execution.

```text
...
call l3
...
ret
label l3
    ...
ret
```

##### Restrictions

1. "ret" can appear anywhere in a program, any number of times.
2. If a "label" instruction appears in a Shader, it must be
   preceded by a "ret" command that is not nested in any
   flow control statements.
3. If there are subroutines in a Shader, the last instruction
   in the Shader must be a ret.
4. For Pixel Shaders, see the rules for
   [Interaction of Varying Flow Control With Screen Derivatives](pixel-shaders.md#derivative-flow),
   where part of the discussion covers implications for
   ret instructions.

<a id="inst_RET_CONDITION"></a>

#### retc (conditional)

```text
retc{_z|_nz} src0.select_component
```

Stages: [All](#profile-stage-availability).

##### Semantics

If within a subroutine, conditionally return to the instruction
after the call.  If not inside a subroutine,
terminate program execution.

```text
...
call l3
...
ret
label l3
    ...
    retc_nz r0.x // If any bit in r0.x is nonzero, then return
    retc_z  r1.x // If all bits in r0.x are zero, then return.
    ...
ret
```

##### Restrictions

1. "retc_*" can appear anywhere in a program, any number of
   times.
2. The last instruction in a main program or subroutine cannot
   be a retc_z or retc_nz, instead, the unconditional "ret"
   can be used.
3. The 32-bit register
   supplied by src0 is tested at a bit level,
   and if any bit is nonzero, retc_nz will return,
   or if all bits are zero, retc_z return.
4. For Pixel Shaders, see the rules for
   [Interaction of Varying Flow Control With Screen Derivatives](pixel-shaders.md#derivative-flow),
   where part of the discussion covers implications for
   retc instructions.

<a id="inst_SWITCH"></a>

#### switch


```text
switch src0.selected_component
```

Stages: [All](#profile-stage-availability).

A switch/endswitch construct behaves exactly
as a switch construct in the C language, with
one exception.

In SM5.0 and SM5.1, case/default statements that
fall through to the next case/default without a break cannot
have any code in them. SM4.x permits code in fall-through cases.
It is still permitted for multiple
case statements (incl default) to appear sequentially
(sharing the same code block).

The condition must be a 32-bit register component
or immediate quantity.  The equality comparison
is bitwise (integer).

Switch statements can be nested. Each switch
block counts as 1 level against the flow
control nesting depth limit of 64
per subroutine (and main), independent of the number of
case statements.
The HLSL compiler will not generate subroutines
that exceed this limit.
Behavior of control flow instructions beyond 64
levels deep (per subroutine) is undefined.

##### Semantics

```text
...
switch r0.x
default: // falling through
case 3
    switch r1.x
    case 4
        ...
        break
    case 5
        ...
        break
    endswitch
    break
case 0
    break
endswitch
```


<a id="inst_FCALL"></a>

#### fcall fp#[arrayIndex][callSite] (historical)


```text
fcall fp#[arrayIndex][callSite]
```

Stages: All stages supporting [historical interface linkage](#historical-interface-linkage). Unsupported in D3D12.

Interface function call.

##### Semantics

Call the function body at the following
location:

fp# selects a function pointer.

[arrayIndex] specifies an offset into the
function pointer array.  arrayIndex
must be a literal unsigned integer if
fp# was not declared as indexable.
Otherwise, arrayIndex may be of the
form literal base + offset from a
shader register; e.g. fcall fp1[r1.w + 0][0]

fp#[arrayIndex][] resolves to a particular
function table, selected from the function table choices
listed in the declaration of fp#.

The sum of # in fp# and arrayIndex select
the function table.  For example,
if an interface is declared as fp4[4][3]
(array size of 4), the following fcalls are
equivalent: fcall fp4[2][2] and fp5[1][2],
since 4+2 = 5+1.

[callSite] is a literal unsigned integer
offset into the selected function table,
selecting a function body fb# to execute.

##### Restrictions

1. If arrayIndex uses dynamic indexing,
    behavior is undefined if arrayIndex
    diverges on adjacent shader invocations
    (which could be executing in lockstep).
    The HLSL compiler will attempt to
    disallow this case.
    It is ok for adjacent invocations to
    simply be inactive due to flow control,
    since that doesn’t break lockstep
    execution.
2. If fp# + arrayIndex specifies an out of
    bounds index, behavior is undefined.
3. For the undefined cases described here,
    it means the behavior of the current D3D
    device becomes undefined (including the
    possibility of Device Lost), however no
    memory outside the current D3D device
    will be accessed or executed as code.


<a id="inst_THIS"></a>

#### "this" Register (historical)


Stages: [All](#profile-stage-availability).

Register that refers to 'this' data.

##### Semantics

'this' data is associated with interface object instances.  There are at most 253 slots
for 'this' data.  The number was
chosen to put a bound on the size of the
DDI for passing the data to the driver.

This data can be considered from the
point of view of a shader as a 253
entry array of 32-bit per component 4 component
read only registers.

The 4 components of a this[] register contain:

- `x`: UINT32 index for which constant buffer
   holds the instance data
- `y`: UINT32 base element offset of the instance data
   in the instance constant buffer.
- `z`: UINT32 base texture index
- `w`: UINT32 base sampler index

References to this appear as this[literal index]
or with a relative index such as: this[r1.x + 5].

For example, basic instance members will
be referenced something like this:
```text
mov r0.xy, this[0].xy
... cb[r0.x][r0.y + member_offset]
```

The number of entries used/defined in the array is
the sum of the array sizes for all interfaces
(fp#) that have been declared.

References out of bounds of the defined entries
in the this[] array produce undefined results,
though data from outside the D3D device will not
be referenced.

this[] can be read anywhere in a shader program,
not necessarily just within function bodies.



<a id="family-22-8"></a>

### Topology instructions

[Common semantics](geometry-shaders-and-stream-output.md#gs-output).

<a id="inst_CUT"></a>

#### cut

```text
cut
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Geometry Shader instruction which completes the current
primitive topology (if any vertices have been emitted),
and starts a new topology of the type declared
by the GS.

##### Semantics

When "cut" is executed, the first thing that
happens is that any previously emitted
topology by the Geometry Shader invocation is completed.
If there were not enough vertices emitted for the previous
primitive topology, then they are discarded.  Since the
only available output topologies for the Geometry Shader
are pointlist, linestrip and trianglestrip, there are
never any leftover vertices upon 'cut'.

After the previous topology (if any) is completed,
"cut" causes a new topology to begin, using
the topology [declared](#inst_outputTopologyDCL)
as the GS' output.

##### Restrictions

1. The "cut" instruction applies to the Geometry Shader
   only.
2. "cut" can appear any number of times
   in the Geometry Shader, including within flow control.
3. If the Geometry Shader ends and vertices have been
   emitted, the topology they are building is completed,
   as if a "cut" was executed as the last instruction.
4. If streams have been declared, then
   [cut_stream](#inst_CUT_STREAM) must be used instead of cut.

<a id="inst_CUT_STREAM"></a>

#### cut_stream

```text
cut_stream streamIndex
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Geometry Shader instruction which completes the current
primitive topology at the specified stream
(if any vertices have been emitted to it),
and starts a new topology of the type declared
by the GS at that stream.

##### Semantics

When "cut_stream" is executed, the first thing that
happens is that any previously emitted
topology by the Geometry Shader invocation is completed.
If there were not enough vertices emitted for the previous
primitive topology, then they are discarded.  Since the
only available output topologies for the Geometry Shader
are pointlist, linestrip and trianglestrip, there are
never any leftover vertices upon 'cut_stream'.

streamIndex must be an immediate value [0..3] for a declared stream.

After the previous topology (if any) is completed,
"cut_stream" causes a new topology to begin, using
the topology [declared](#inst_outputTopologyDCL)
as the GS' output.

See the [Geometry Shader Output Streams](geometry-shaders-and-stream-output.md#gs-output) section for more
detail.

##### Restrictions

1. The "cut_stream" instruction applies to the Geometry Shader
   only.
2. "cut_stream" can appear any number of times
   in the Geometry Shader, including within flow control.
3. If the Geometry Shader ends and vertices have been
   emitted, the topology they are building is completed,
   as if a "cut_stream" was executed as the last instruction.
4. If streams have not been declared, then
   [cut](#inst_CUT) must be used instead of cut_stream.

<a id="inst_EMIT"></a>

#### emit

```text
emit
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Emit a vertex.

##### Semantics

emit causes all declared o# registers to be read out of
the Geometry Shader to generate a vertex.

As multiple emit calls are issued, primitives are generated.
See [Primitive Topologies](vertex-processing.md#primitive-topologies) for an illustration of how a
sequence of emit calls builds geometry based on primitive
topology.

##### Restrictions

1. "emit" can appear any number of times in a Geometry
   Shader, including within flow control.
2. If streams have been declared, then
   [emit_stream](#inst_EMIT_STREAM) must be used instead of emit.

<a id="inst_EMIT_STREAM"></a>

#### emit_stream

```text
emit_stream streamIndex
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Emit a vertex to a given stream.

##### Semantics

emit_stream causes all declared o# registers for the given stream
to be read out of the Geometry Shader to generate a vertex.

After the emit, all data in all output registers for all streams
become uninitialized (not just the stream emitted to).

streamIndex must be an immediate value [0..3] for a declared stream.

As multiple emit_stream calls are issued, primitives are generated.
See [Primitive Topologies](vertex-processing.md#primitive-topologies) for an illustration of how a
sequence of emit calls builds geometry based on primitive
topology.

See the [Geometry Shader Output Streams](geometry-shaders-and-stream-output.md#gs-output) section for more
detail.

##### Restrictions

1. "emit_stream" can appear any number of times in a Geometry
   Shader, including within flow control.
2. If streams have not been declared, then
   [emit](#inst_EMIT) must be used instead of emit_stream.

<a id="inst_EMITTHENCUT"></a>

#### emitThenCut

```text
emitThenCut
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Equivalent to an emit command followed by
a 'cut' command.  This is useful when knowingly
outputting the last vertex in a topology.

##### Semantics

Operation is no different than an emit command
directly followed by a 'cut' command.

##### Restrictions

1. Union of restrictions for the "emit" command and
   the "cut" command.
2. If streams have been declared, then
   [emitthencut_stream](#inst_EMITTHENCUT_STREAM) must be used instead of emitthencut.

<a id="inst_EMITTHENCUT_STREAM"></a>

#### emitThenCut_stream

```text
emitThenCut_stream streamIndex
```

Stages: [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader).

Equivalent to an emit_stream command followed by
a cut_stream command.  This is useful when knowingly
outputting the last vertex in a topology.

##### Semantics

Operation is no different than an emit_stream command
directly followed by a cut_stream command.

streamIndex must be an immediate value [0..3] for a declared stream.

After the emitthencut, all data in all output registers for all streams
become uninitialized (not just the stream emitted to).

See the [Geometry Shader Output Streams](geometry-shaders-and-stream-output.md#gs-output) section for more
detail.

##### Restrictions

1. Union of restrictions for the "emit_stream" command and
   the "cut_stream" command.
2. If streams have not been declared, then
   [emitthencut](#inst_EMITTHENCUT) must be used instead of emitthencut_stream.

<a id="family-22-9"></a>

### Move instructions

[Common semantics](common-shader-internals.md#dxbc-model).

<a id="inst_MOV"></a>

#### mov

```text
mov[_sat]          dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise move.

##### Semantics

dest = src0
The modifiers, other than swizzle, assume the data is floating
point.  The absence of modifiers just moves data without altering
bits.

<a id="inst_MOVC"></a>

#### movc (conditional select)

```text
movc[_sat]               dest[.mask],
                                                     src0[.swizzle],
                   [-]src1[_abs][.swizzle],
                   [-]src2[_abs][.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise conditional move. "if src0, then src1 else src2"

##### Semantics

```text
for each component in dest[.mask]
    if the corresponding component in src0 (post-swizzle)
       has any bit set
    {
        copy this component (post-swizzle) from src1 into dest
    }
    else
    {
        copy this component (post-swizzle) from src2 into dest
    }
endfor
```

The modifiers on src1 and src2, other than swizzle, assume the
data is floating point.  The absence of modifiers just moves
data without altering bits.

<a id="inst_SWAPC"></a>

#### swapc (conditional swap)

```text
swapc dest0[.mask],
      dest1[.mask],
      src0[.swizzle],
      src1[.swizzle],
      src2[.swizzle],
```

Stages: [All](#profile-stage-availability).

Do a component-wise conditional swap of the values
between two input registers.

##### Semantics

The encoding of this instruction attempts to
compactly express multiple parallel conditional
swaps of scalars across two 4-component
registers, with minor flexibility in the arrangement
of the pairs of numbers involved in swapping.

dest0 and dest1 must be different registers, each
with arbitrary nonempty writemasks.

src0 provides 4 conditions (nonzero integer value
means "true").

src1 and src2 contain the values to be swapped.

The choice of register/value for src0,src1,src2
are unconstrained in any way (like movc).

The semantics of this instruction can be described
by the equivalent operations with the movc
instruction. The worst case is shown below,
making sure destination registers are not updated
until the end:

```text
swapc dest0[.mask],
      dest1[.mask],
      src0[.swizzle],
      src1[.swizzle],
      src2[.swizzle]
```

expands to:

```text
movc temp[dest0’s mask],
     src0[.swizzle],
     src2[.swizzle], src1[.swizzle]
```

```text
movc dest1[.mask],
     src0[.swizzle],
     src1[.swizzle], src2[.swizzle]
```

```text
mov  dest0.mask, temp
```

Implementations can thus choose how to tackle
the task, if not directly.

For example, the same effect can be achieved by
a sequence of up to 4 simple scalar conditional
swaps, or as above, two vector movc instructions.
Plus any overhead to make sure the source values
are not clobbered by earlier operations in the
midst of the expansion.

Motivation: Sorting.

<a id="family-22-10"></a>

### Floating-point arithmetic instructions

[Common semantics](numeric-and-data-rules.md#numeric-3-1-3).

<a id="inst_ADD"></a>

#### add

```text
add[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise add.

##### Semantics

dest = src0 + src1

See [32-bit addition](numeric-and-data-rules.md#fp32-addition).

<a id="inst_DIV"></a>

#### div

```text
div[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise divide.

##### Semantics

dest = src0 / src1

See [32-bit division](numeric-and-data-rules.md#fp32-division).

<a id="inst_DP2"></a>

#### dp2

```text
dp2[_sat]
             dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

2D vector dot-product (components rg, post-swizzle).

##### Semantics

```text
dest = src0.r * src1.r +
      src0.g * src1.g
(scalar result replicated to components in write mask)
```

<a id="inst_DP3"></a>

#### dp3

```text
dp3[_sat]
             dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle],
```

Stages: [All](#profile-stage-availability).

3D vector dot-product (components rgb, post-swizzle).

##### Semantics

```text
dest = src0.r * src1.r +
       src0.g * src1.g +
       src0.b * src1.b
(scalar result replicated to components in write mask)
```

<a id="inst_DP4"></a>

#### dp4

```text
dp4[_sat]
             dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle],
```

Stages: [All](#profile-stage-availability).

4D vector dot-product (components rgba, post-swizzle).

##### Semantics

```text
dest = src0.r * src1.r +
      src0.g * src1.g +
      src0.b * src1.b +
      src0.a * src1.a
(scalar result replicated to components in write mask)
```

<a id="inst_EXP"></a>

#### exp

```text
exp[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise 2<sup>exponent</sup>.

##### Semantics

dest = 2<sup>src0</sup>

See [base-2 exponential](numeric-and-data-rules.md#fp32-exponential-logarithm).

<a id="inst_FRC"></a>

#### frc

```text
frc[_sat]    dest[.mask],
   [-]    src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise, extract fractional component.

##### Semantics

dest = src0 - round_ni(src0)

See [fractional part](numeric-and-data-rules.md#fp32-rounding).

<a id="inst_LOG"></a>

#### log

```text
log[_sat]    dest[.mask],
             [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise log base 2.

##### Semantics

dest = log2(src0)

See [base-2 logarithm](numeric-and-data-rules.md#fp32-exponential-logarithm).

<a id="inst_MAD"></a>

#### mad

```text
mad[_sat]
             dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle],
          [-]src2[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise multiply & add.

##### Semantics

dest = src0 * src1 + src2

<a id="inst_MAX"></a>

#### max

```text
max[_sat]
             dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise float maximum.

##### Semantics

See [maximum](numeric-and-data-rules.md#fp32-minimum-maximum).

<a id="inst_MIN"></a>

#### min

```text
min[_sat]
             dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise float minimum.

##### Semantics

See [minimum](numeric-and-data-rules.md#fp32-minimum-maximum).

<a id="inst_MUL"></a>

#### mul

```text
mul[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise multiply.

##### Semantics

dest = src0 * src1

See [32-bit multiplication](numeric-and-data-rules.md#fp32-multiplication).

<a id="inst_NOP"></a>

#### nop

```text
nop
```

Stages: [All](#profile-stage-availability).

Do nothing.

<a id="rounding-instructions"></a>

<a id="inst_ROUND_NE"></a>

#### round_ne

```text
round_ne[_sat]     dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise floating-point round of the values in src0,
writing integral floating-point values to dest.

##### Semantics

See [round to nearest, ties to even](numeric-and-data-rules.md#fp32-rounding).

<a id="inst_ROUND_NI"></a>

#### round_ni

```text
round_ni[_sat]     dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise floating-point round of the values in src0,
writing integral floating-point values to dest.

##### Semantics

See [round toward negative infinity](numeric-and-data-rules.md#fp32-rounding).

<a id="inst_ROUND_PI"></a>

#### round_pi

```text
round_pi[_sat]     dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise floating-point round of the values in src0,
writing integral floating-point values to dest.

##### Semantics

See [round toward positive infinity](numeric-and-data-rules.md#fp32-rounding).

<a id="inst_ROUND_Z"></a>

#### round_z

```text
round_z[_sat]      dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise floating-point round of the values in src0,
writing integral floating-point values to dest.

##### Semantics

See [round toward zero](numeric-and-data-rules.md#fp32-rounding).

<a id="inst_RCP"></a>

#### rcp

```text
rcp[_sat]    dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise reciprocal.

##### Semantics

dest = 1.0f / src0

See [reciprocal](numeric-and-data-rules.md#fp32-roots-reciprocals).

<a id="inst_RSQ"></a>

#### rsq

```text
rsq[_sat]    dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise reciprocal square root.

##### Semantics

dest = 1.0f / sqrt(src0)

See [reciprocal square root](numeric-and-data-rules.md#fp32-roots-reciprocals).

<a id="inst_SINCOS"></a>

#### sincos

```text
sincos[_sat] destSIN[.mask],
             destCOS[.mask],
          [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise sin(theta) and cos(theta) for theta in radians.

##### Semantics

```text
destSIN = sin(src0) // per-component
destCOS = cos(src0) // per-component
```

Either of destSIN or destCOS may be specified as NULL instead of
specifying a register, in the case either result is not needed.

See [sine and cosine](numeric-and-data-rules.md#fp32-trigonometric).

<a id="inst_SQRT"></a>

#### sqrt

```text
sqrt[_sat]   dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise square root.

##### Semantics

dest = sqrt(src0)

See [square root](numeric-and-data-rules.md#fp32-roots-reciprocals).

<a id="family-22-11"></a>

### Bitwise instructions

[Common semantics](common-shader-internals.md#archive-7-8-3).

<a id="inst_AND"></a>

#### and

```text
and               dest[.mask],
                  src0[.swizzle],
                  src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Bitwise and.

##### Semantics

Component-wise logical AND of each pair of 32-bit values from
src0 and src1.
32-bit results placed in dest.

<a id="inst_BFI"></a>

#### bfi

```text
bfi                dest[.mask],
                   src0[.swizzle],
                   src1[.swizzle],
                   src2[.swizzle],
                   src3[.swizzle],
```

Stages: [All](#profile-stage-availability).

Given a bit range from the LSB of a number,
place that number of bits in another
number at any offset.

##### Semantics

Component-wise:

The LSB 5 bits of src0 provide the bitfield
width (0-31) to take from src2.

The LSB 5 bits of src1 provide the bitfield
offset (0-31) to start replacing bits in the
number read from src3.

Given width, offset:
```text
bitmask = (((1 << width)-1) << offset) & 0xffffffff
dest = ((src2 << offset) & bitmask) | (src3 & ~bitmask)
```

Motivation: Packing integers or flags.

<a id="inst_BFREV"></a>

#### bfrev

```text
bfrev              dest[.mask],
                   src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Reverse a 32-bit number.

##### Semantics

Component-wise:

dest = src0 with bits reversed.

For example given 0x12345678 the result would be 0x1e6a2c48.

Motivation: FFT

<a id="inst_COUNTBITS"></a>

#### countbits

```text
countbits         dest[.mask],
                  src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Count bits set in a number.

##### Semantics

Component-wise return the integer count of the
number of bits set to 1 in the input 32-bit number.

<a id="inst_FIRSTBIT"></a>

#### firstbit

```text
firstbit{_hi|_lo|_shi}  dest[.mask],
                        src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Find the first bit set in a number, either from
LSB or MSB.  A third variant that interprets
the number as signed and behaves differently
based on the sign.

##### Semantics

Component-wise, return the integer position
of the first bit set in the 32-bit input starting
from the LSB for firstbit_lo or MSB for
firstbit_hi.  For example firstbit_lo on
0x00000001 would give the result 0.
firstbit_hi on 0x10000000 returns 3.

firstbit_shi (s for signed) returns the
first 0 from the MSB if the number is negative,
else the first 1 from the MSB.

All variants of the instruction return ~0
(0xffffffff in 32-bit register) if no match
was found.

<a id="inst_IBFE"></a>

#### ibfe

```text
ibfe               dest[.mask],
                   src0[.swizzle],
                   src1[.swizzle],
                   src2[.swizzle]
```

Stages: [All](#profile-stage-availability).

Given a range of bits in a number, shift those
bits to the LSB and sign extend the MSB of
the range.

##### Semantics

Component-wise:

The LSB 5 bits of src0 provide the bitfield
width (0-31).

The LSB 5 bits of src1 provide the bitfield
offset (0-31).

```text
Given width, offset:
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

Motivation: Unpacking signed integers or flags.

<a id="inst_ISHL"></a>

#### ishl


```text
ishl               dest[.mask],
                   src0[.swizzle],
                   src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Shift left.

##### Semantics

In SM4.x, the shift count is a scalar applied to all components. In SM5.0 and SM5.1, the shift counts are a vector (four independent shifts).

Component-wise shift of each 32-bit value in src0 left by an
unsigned integer bit count provided by the LSB 5 bits
(0-31 range) in src1, inserting 0.  The
32-bit per component results are placed in dest.



<a id="inst_ISHR"></a>

#### ishr


```text
ishr               dest[.mask],
                   src0[.swizzle],
                   src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Arithmetic shift right (sign extending).

##### Semantics

In SM4.x, the shift count is a scalar applied to all components. In SM5.0 and SM5.1, the shift counts are a vector (four independent shifts).

Component-wise arithmetic shift of each 32-bit value in src0
right by an unsigned integer bit count provided by the LSB 5
bits (0-31 range) in src1, replicating the
value of bit 31. The 32-bit per component result is placed in
dest.



<a id="inst_NOT"></a>

#### not

```text
not               dest[.mask],
                  src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Bitwise not.

##### Semantics

Component-wise one's complement of each 32-bit value in src0.
32-bit results stored in dest.

<a id="inst_OR"></a>

#### or

```text
or                dest[.mask],
                  src0[.swizzle],
                  src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Bitwise or.

##### Semantics

Component-wise logical OR of each pair of 32-bit values from
src0 and src1.
32-bit results placed in dest.

<a id="inst_UBFE"></a>

#### ubfe

```text
ubfe               dest[.mask],
                   src0[.swizzle],
                   src1[.swizzle],
                   src2[.swizzle]
```

Stages: [All](#profile-stage-availability).

Given a range of bits in a number, shift those
bits to the LSB and set remaining bits to 0.

##### Semantics

Component-wise:

The LSB 5 bits of src0 provide the bitfield
width (0-31).

The LSB 5 bits of src1 provide the bitfield
offset (0-31).

```text
Given width, offset:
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

Motivation: Unpacking unsigned integers or flags.

<a id="inst_USHR"></a>

#### ushr


```text
ushr               dest[.mask],
                   src0[.swizzle],
                   src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Shift right.

##### Semantics

In SM4.x, the shift count is a scalar applied to all components. In SM5.0 and SM5.1, the shift counts are a vector (four independent shifts).

Component-wise shift of each 32-bit value in src0 right by an
unsigned integer bit count provided by the LSB 5 bits
(0-31 range) in src1, inserting 0.
The 32-bit per component results is placed in dest.



<a id="inst_XOR"></a>

#### xor

```text
xor               dest[.mask],
                  src0[.swizzle],
                  src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Bitwise xor.

##### Semantics

Component-wise logical XOR of each pair of 32-bit values from
src0 and src1.
32-bit results placed in dest.

<a id="family-22-12"></a>

### Integer arithmetic instructions

[Common semantics](common-shader-internals.md#archive-7-8-4).

<a id="integer-result-flags"></a>


DXBC represents carry and status results in registers rather than implicit status bits.


<a id="inst_IADD"></a>

#### iadd

```text
iadd               dest[.mask],
                   [-]src0[.swizzle],
                   [-]src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Integer add.

##### Semantics

Component-wise add of 32-bit operands
src0 and src1, placing the correct 32-bit
result in dest.  No carry or borrow beyond the 32-bit values of
each component is performed, so this instruction is not sensitive
to the signedness of its operands.

Optional negate modifier on source operands takes 2's
complement before performing operation.

<a id="inst_IMAD"></a>

#### imad

```text
imad              dest[.mask],
               [-]src0[.swizzle],
               [-]src1[.swizzle],
               [-]src2[.swizzle]
```

Stages: [All](#profile-stage-availability).

Signed integer multiply & add.

##### Semantics

Component-wise imul of 32-bit operands src0 and src1 (signed),
keeping low 32-bits (per component) of the result, followed by
an iadd of src2, producing the correct low 32-bit (per
component) result.  The 32-bit results are placed in dest.

Optional negate modifier on source operands takes 2's
complement before performing arithmetic operation.

<a id="inst_IMAX"></a>

#### imax

```text
imax    dest[.mask],
        [-]src0[.swizzle],
        [-]src1[.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise integer maximum.

##### Semantics

dest = src0 > src1 ? src0 : src1

Optional negate modifier on source operands
takes 2's complement before performing
operation.

<a id="inst_IMIN"></a>

#### imin

```text
imin    dest[.mask],
        [-]src0[.swizzle],
        [-]src1[.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise integer minimum.

##### Semantics

dest = src0 < src1 ? src0 : src1

Optional negate modifier on source operands
takes 2's complement before performing
operation.

<a id="inst_IMUL"></a>

#### imul

```text
imul               destHI[.mask],
                   destLO[.mask],
                [-]src0[.swizzle],
                [-]src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Signed integer multiply.

##### Semantics

Component-wise multiply of 32-bit operands
src0 and src1 (note they are signed), producing the correct
full 64-bit (per component) result.  The low 32 bits (per
component) are placed in destLO.  The high 32 bits (per
component) are placed in destHI.

Either of destHI or destLO may be specified as NULL instead of
specifying a register, in the case high or low 32 bits of the
64-bit result are not needed.

Optional negate modifier on source operands
takes 2's complement before performing arithmetic
operation.

<a id="inst_INEG"></a>

#### ineg

```text
ineg              dest[.mask],
                  src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

2's complement.

##### Semantics

Component-wise 2's complement of each 32-bit value in src0.
32-bit results stored in dest.

<a id="inst_UADDC"></a>

#### uaddc

```text
uaddc              dest0[.mask],
                   dest1[.mask],
                   src0[.swizzle],
                   src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Unsigned integer add with carry.

##### Semantics

Component-wise unsigned add of 32-bit
operands src0 and src1, placing the LSB part of
the 32-bit result in dest0.

The corresponding component in dest1 is
written with:
1 if a carry is produced,
0 otherwise.

Dest1 can be NULL if the carry is not needed.

Motivation: High precision arithmetic.

<a id="inst_UDIV"></a>

#### udiv

```text
udiv               destQUOT[.mask],
                   destREM[.mask],
                   src0[.swizzle],
                   src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Unsigned integer divide.

##### Semantics

Component-wise unsigned divide of the 32-bit operand src0 by
the 32-bit operand src1.  The results of the divides are the
32-bit quotients (placed in destQUOT) and 32-bit remainders
(placed in destREM).

Divide by zero returns 0xffffffff for both quotient and remainder.

Either destQUOT or destREM may be specified as NULL instead of
specifying a register, in the case the quotient or remainder are
not needed.

<a id="inst_UMAD"></a>

#### umad

```text
umad              dest[.mask],
                  src0[.swizzle],
                  src1[.swizzle],
                  src2[.swizzle]
```

Stages: [All](#profile-stage-availability).

Unsigned integer multiply & add.

##### Semantics

Component-wise umul of 32-bit operands src0 and src1
(unsigned), keeping low 32-bits (per component) of the result,
followed by an iadd of src2, producing the correct low 32-bit
(per component) result.  The 32-bit results are placed in dest.

<a id="inst_UMAX"></a>

#### umax

```text
umax    dest[.mask],
        src0[.swizzle],
        src1[.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise unsigned integer maximum.

##### Semantics

dest = src0 > src1 ? src0 : src1

<a id="inst_UMIN"></a>

#### umin

```text
umin    dest[.mask],
        src0[.swizzle],
        src1[.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise unsigned integer minimum.

##### Semantics

dest = src0 < src1 ? src0 : src1

<a id="inst_UMUL"></a>

#### umul

```text
umul              destHI[.mask],
                  destLO[.mask],
                  src0[.swizzle],
                  src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Unsigned integer multiply.

##### Semantics

Component-wise multiply of 32-bit operands
src0 and src1 (note they are unsigned), producing the correct
full 64-bit (per component) result.  The low 32 bits (per
component) are placed in destLO.  The high 32 bits (per
component) are placed in destHI.

Either of destHI or destLO may be specified as NULL instead of
specifying a register, in the case high or low 32 bits of the
64-bit result are not needed.

<a id="inst_USUBB"></a>

#### usubb

```text
usubb              dest0[.mask],
                   dest1[.mask],
                   src0[.swizzle],
                   src1[.swizzle]
```

Stages: [All](#profile-stage-availability).

Unsigned integer subtract with borrow.

##### Semantics

Component-wise unsigned subtract of 32-bit
operands src1 from src0, placing the LSB part of
the 32-bit result in dest0.

The corresponding component in dest1 is
written with:
1 if a borrow is produced,
0 otherwise.

Dest1 can be NULL if the borrow is not needed.

<a id="inst_MSAD"></a>

#### msad

```text
msad               dest[.mask],
                   src0[.swizzle],
                   src1[.swizzle],
                   src2[.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise masked Sum of Absolute Differences.

##### Semantics

The following operation happens independently for
each of the 4 32-bit components across the source
and dest parameters.  First the parameters are
defined, and then the operation:

src0 is the "ref" that contains 4 packed 8-bit
unsigned integers in 32 bits.

src1 is the "src" that contains 4 packed 8-bit
unsigned integers in 32 bits.

src2 is an "accum", a 32-bit unsigned integer,
providing an existing accumulation.

dst receives the result of the masked SAD operation
added to the accumulation value.

```text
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

<a id="family-22-13"></a>

### Type conversion instructions

[Common semantics](numeric-and-data-rules.md#numeric-3-2).

<a id="inst_F16TOF32"></a>

#### f16tof32

```text
f16tof32    dest[.mask],
          [-]src[.swizzle],
```

Stages: [All](#profile-stage-availability).

float16 to float32 conversion.

##### Semantics

Component-wise convert float16 value from
LSB bits to float32 result.

Follows the [floating-point conversion rules](numeric-and-data-rules.md#numeric-3-2-2).

<a id="inst_F32TOF16"></a>

#### f32tof16

```text
f32tof16    dest[.mask],
          [-]src[.swizzle],
```

Stages: [All](#profile-stage-availability).

float32 to float16 conversion.

##### Semantics

Component-wise convert float32 value to
float16 value result placed in LSB 16 bits.

The upper 16 bits of the result are set to 0.

Follows the [floating-point conversion rules](numeric-and-data-rules.md#numeric-3-2-2).

<a id="inst_FTOI"></a>

#### ftoi

```text
ftoi              dest[.mask],
               [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Floating point to signed integer conversion.

##### Semantics

The conversion is performed per-component.  Rounding is always performed
towards zero, following the C convention for casts from float to int.
Applications that require different rounding semantics can invoke the
round* instructions before casting to integer.

Inputs are clamped to the range [-2147483648.999f ... 2147483647.999f]
prior to conversion, and input NaN values produce a zero result.

Optional negate and absolute value modifiers are applied to the source
values before conversion.

<a id="inst_FTOU"></a>

#### ftou

```text
ftou              dest[.mask],
                  [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Floating point to unsigned integer conversion.

##### Semantics

The conversion is performed per-component.  Rounding is always performed
towards zero, following the C convention for casts from float to int.
Applications that require different rounding semantics can invoke the
round* instructions before casting to integer.

Inputs are clamped to the range [0.0f ... 4294967295.999f]
prior to conversion, and input NaN values produce a zero result.

Optional negate and absolute value modifiers are applied to the source
values before conversion.

<a id="inst_ITOF"></a>

#### itof

```text
itof              dest[.mask],
               [-]src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Signed integer to floating point conversion.

##### Semantics

This signed integer-to-float conversion instruction assumes
that src0 contains a signed 32-bit integer 4-tuple.  After the
instruction executes, dest will contain a floating-point 4-tuple.
The conversion is performed per-component.

When an integer input value is too large in magnitude to be
represented exactly in the floating point format, round to nearest
even mode is strongly recommended but not required.

Optional negate modifier on source operand takes 2's complement
before performing arithmetic operation.

<a id="inst_UTOF"></a>

#### utof

```text
utof               dest[.mask],
                   src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

Unsigned integer to floating point conversion.

##### Semantics

This unsigned integer-to-float conversion instruction assumes
that src0 contains an unsigned 32-bit integer 4-tuple.  After
the instruction executes, dest will contain a
floating-point 4-tuple.  The conversion is performed
per-component.

When an integer input value is too large to be represented exactly in the floating point format,
round to nearest even mode is strongly recommended but not required.

<a id="family-22-14"></a>

### Double-precision arithmetic instructions

[Common semantics](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DADD"></a>

#### dadd

```text
dadd[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double-precision add.

##### Semantics

dest = src0 + src1

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The valid dest masks
are .xy, .zw, and .xyzw.  The src mappings below
are post-swizzle:

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [64-bit addition](numeric-and-data-rules.md#fp64-addition).

<a id="inst_DMAX"></a>

#### dmax

```text
dmax[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double-precision maximum.

##### Semantics

dest = src0 >= src1 ? src0 : src1

>= is used instead of > so that if
min(x,y) = x then max(x,y) = y.

NaN has special handling: If one source operand is NaN, then
the other source operand is returned (choice made
per-component).  If both are NaN, any NaN representation is
returned.

See the Floating Point Rules for a description of how (signed)
zeros are compared against each other in a max operation.

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The valid dest masks
are .xy, .zw, and .xyzw.  The src mappings below
are post-swizzle:

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DMIN"></a>

#### dmin

```text
dmin[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double-precision minimum.

##### Semantics

dest = src0 < src1 ? src0 : src1

< is used instead of <= so that if
min(x,y) = x then max(x,y) = y.

NaN has special handling: If one source operand is NaN, then
the other source operand is returned (choice made
per-component).  If both are NaN, any NaN representation is
returned.

See the Floating Point Rules for a description of how (signed)
zeros are compared against each other in a max operation.

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The valid dest masks
are .xy, .zw, and .xyzw.  The src mappings below
are post-swizzle:

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DMUL"></a>

#### dmul

```text
dmul[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double-precision multiply.

##### Semantics

dest = src0 * src1

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The valid dest masks
are .xy, .zw, and .xyzw.  The src mappings below
are post-swizzle:

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [64-bit multiplication](numeric-and-data-rules.md#fp64-multiplication).

<a id="inst_DRCP"></a>

#### drcp


```text
drcp[_sat]    dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double precision reciprocal.

##### Semantics

dest = 1.0f / src0

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The valid dest masks
are .xy, .zw, and .xyzw.  The src mappings below
are post-swizzle:

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

The result value must be accurate to 1.0 ULP,
allowing for truncation to either of the two
representable values adjacent to the infinitely
precise answer, and requiring the exact answer
if it is representable.  It is required to
support NaNs, INFs, and Denorms appropriately
as well.

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

[Double-precision special values](numeric-and-data-rules.md#numeric-3-1-4) defines NaN, infinity, signed-zero and denormal behavior.


<a id="inst_DDIV"></a>

#### ddiv


```text
ddiv[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double precision divide.

##### Semantics

dest = src0 / src1

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The valid dest masks
are .xy, .zw, and .xyzw.  The src mappings below
are post-swizzle:

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [64-bit division accuracy](numeric-and-data-rules.md#fp64-results) and [double-precision numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DFMA"></a>

#### dfma

```text
dfma[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle],
          [-]src2[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double precision fused multiply-add.

##### Semantics

dest = src0 * src1 + src2

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The valid dest masks
are .xy, .zw, and .xyzw.  The src mappings below
are post-swizzle:

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src2 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

The result value must be accurate to 0.5 ULP
for the full fused operation.

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

<a id="family-22-15"></a>

### Double-precision comparisons

[Common semantics](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DEQ"></a>

#### deq

```text
deq[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double-precision equality comparison.

##### Semantics

Performs the double-precision floating-point comparison
(src0 == src1) for each component, and writes the result
to dest.

If the comparison is true, then 32-bit 0xFFFFFFFF is returned
for that component.  Otherwise 32-bit 0x00000000 is returned.

See [floating-point comparisons](numeric-and-data-rules.md#floating-point-comparisons).

The valid dest masks are any one or 2 components.
That is: .x, .y, .z, .w, .xy, .xz, .xw, .yz, .yw, .zw
The first dest component in the mask receives the 32-bit
result for the first double comparison.
The second component in the mask (if present) receives
the 32-bit result for the second double comparison.

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The src mappings below
are post-swizzle:

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DGE"></a>

#### dge

```text
dge[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double-precision greater-equal comparison.

##### Semantics

Performs the double-precision floating-point comparison
(src0 >= src1) for each component, and writes the result
to dest.

If the comparison is true, then 32-bit 0xFFFFFFFF is returned
for that component.  Otherwise 32-bit 0x00000000 is returned.

See [floating-point comparisons](numeric-and-data-rules.md#floating-point-comparisons).

The valid dest masks are any one or 2 components.
That is: .x, .y, .z, .w, .xy, .xz, .xw, .yz, .yw, .zw
The first dest component in the mask receives the 32-bit
result for the first double comparison.
The second component in the mask (if present) receives
the 32-bit result for the second double comparison.

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The src mappings below
are post-swizzle:

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DLT"></a>

#### dlt

```text
dlt[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double-precision less-than comparison.

##### Semantics

Performs the double-precision floating-point comparison
(src0 < src1) for each component, and writes the result
to dest.

If the comparison is true, then 32-bit 0xFFFFFFFF is returned
for that component.  Otherwise 32-bit 0x00000000 is returned.

See [floating-point comparisons](numeric-and-data-rules.md#floating-point-comparisons).

The valid dest masks are any one or 2 components.
That is: .x, .y, .z, .w, .xy, .xz, .xw, .yz, .yw, .zw
The first dest component in the mask receives the 32-bit
result for the first double comparison.
The second component in the mask (if present) receives
the 32-bit result for the second double comparison.

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The src mappings below
are post-swizzle:

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DNE"></a>

#### dne


```text
dne[_sat]    dest[.mask],
          [-]src0[_abs][.swizzle],
          [-]src1[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise double-precision not-equal comparison.

##### Semantics

Performs the double-precision floating-point comparison
(src0 != src1) for each component, and writes the result
to dest.

If the comparison is true, then 32-bit 0xFFFFFFFF is returned
for that component.  Otherwise 32-bit 0x00000000 is returned.

See [floating-point comparisons](numeric-and-data-rules.md#floating-point-comparisons).

The valid dest masks are any one or 2 components.
That is: .x, .y, .z, .w, .xy, .xz, .xw, .yz, .yw, .zw
The first dest component in the mask receives the 32-bit
result for the first double comparison.
The second component in the mask (if present) receives
the 32-bit result for the second double comparison.

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The src mappings below
are post-swizzle:

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).


<a id="family-22-16"></a>

### Double-precision move instructions

[Common semantics](common-shader-internals.md#dxbc-double-packing).

<a id="inst_DMOV"></a>

#### dmov

```text
dmov[_sat]          dest[.mask],
                [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Component-wise move.

##### Semantics

dest = src0
The modifiers, other than swizzle, assume the data is floating
point.  The absence of modifiers just moves data without altering
bits.

The valid swizzles for the source parameters are
.xyzw, .xyxy, .zwxy, .zwzw. The valid dest masks
are .xy, .zw, and .xyzw.  The src0 mapping below
is post-swizzle:

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src0 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DMOVC"></a>

#### dmovc (conditional select)

```text
dmovc[_sat]               dest[.mask],
                                                     src0[.swizzle],
                   [-]src1[_abs][.swizzle],
                   [-]src2[_abs][.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise conditional move. "if src0, then src1 else src2"

##### Semantics

```text
if(the dest mask contains .xy)
{
    if(the first 32-bit component of src0, post-swizzle,
       has any bit set)
    {
        copy the first double from src1 (post swizzle)
        into dest.xy
    }
    else
    {
        copy the first double from src2 (post swizzle)
        into dest.xy
    }
}
if(the dest mask contains .zw)
{
    if(the second 32-bit component of src0, post-swizzle,
       has any bit set)
    {
        copy the second double from src1 (post swizzle)
        into dest.zw
    }
    else
    {
        copy the second double from src2 (post swizzle)
        into dest.zw
    }
}
```

The valid masks for dest are .xy, .zw, .xyzw.

The valid swizzles for src0 are anything - the first 2
components post-swizzle are used to identify two
32-bit condition values.

The valid swizzles for src1 and src2 (containing doubles)
are .xyzw, .xyxy, .zwxy, .zwzw.

The src mappings below are post-swizzle:

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src0 is a 32bit/component vec2 across x and y (zw ignored).

src1 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src2 is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

The modifiers on src1 and src2, other than swizzle, assume the
data is double.  The absence of modifiers just moves
data without altering bits.

See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).

<a id="family-22-17"></a>

### Double-precision type conversion instructions

[Common semantics](numeric-and-data-rules.md#numeric-3-1-4).

<a id="inst_DTOF"></a>

#### dtof


```text
dtof   dest[.mask],
          [-]src[.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise conversion from double-precision
floating-point data to single-precision floating-point
data.

##### Semantics

Each component of the source is converted from
the double-precision representation to the
single-precision representation using
round-to-nearest-even rounding.

The valid swizzles for the source parameter are
.xyzw, .xyxy, .zwxy, .zwzw.

The valid dest masks are any one or 2 components.
That is: .x, .y, .z, .w, .xy, .xz, .xw, .yz, .yw, .zw
The result of the first conversion goes to the first
component in the mask, and the result of the second
component goes in the second component in the mask
(if present).

dest components are float32.

src is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB) post swizzle.

For float32<->double conversions, implementations may
either honor float32 denorms or may flush them.
See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).


<a id="inst_FTOD"></a>

#### ftod


```text
ftod   dest[.mask],
          [-]src[.swizzle],
```

Stages: [All](#profile-stage-availability).

Component-wise conversion from single-precision
floating-point data to double-precision floating-point
data.

##### Semantics

Each component of the source is converted from
the single-precision representation to the
double-precision representation.

The valid dest masks are .xy, .zw, and .xyzw.
.xy receives the result of the first conversion,
and .zw receives the result of the second conversion.

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src is a float vec2 across x and y (zw ignored)
(post swizzle).

For float32<->double conversions, implementations may
either honor float32 denorms or may flush them.
See [double-precision support and numeric rules](numeric-and-data-rules.md#numeric-3-1-4).


<a id="inst_DTOI"></a>

#### dtoi

```text
dtoi              dest[.mask],
               [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Double float to 32-bit signed integer conversion.

##### Semantics

The conversion is performed per-component.  Rounding is always performed
towards zero.

Inputs are clamped to the range [-2147483648.999f ... 2147483647.999f]
prior to conversion, and input NaN values produce a zero result.

The valid swizzles for the source parameter are
.xyzw, .xyxy, .zwxy, .zwzw.

The valid dest masks are any one or 2 components.
That is: .x, .y, .z, .w, .xy, .xz, .xw, .yz, .yw, .zw
The result of the first conversion goes to the first
component in the mask, and the result of the second
component goes in the second component in the mask
(if present).

dest components are int32.

src is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB) post swizzle.

Optional negate and absolute value modifiers are applied to the source
values before conversion.

<a id="inst_DTOU"></a>

#### dtou


```text
dtou              dest[.mask],
               [-]src0[_abs][.swizzle]
```

Stages: [All](#profile-stage-availability).

Double float to 32-bit unsigned integer conversion.

##### Semantics

The conversion is performed per-component.  Rounding is always performed
towards zero.

Inputs are clamped to the range [0.0f ... 4294967295.999f]
prior to conversion, and input NaN values produce a zero result.

The valid swizzles for the source parameter are
.xyzw, .xyxy, .zwxy, .zwzw.

The valid dest masks are any one or 2 components.
That is: .x, .y, .z, .w, .xy, .xz, .xw, .yz, .yw, .zw
The result of the first conversion goes to the first
component in the mask, and the result of the second
component goes in the second component in the mask
(if present).

dest components are uint32.

src is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB) post swizzle.

Optional negate and absolute value modifiers are applied to the source
values before conversion.


<a id="inst_ITOD"></a>

#### itod

```text
itod              dest[.mask],
               [-]src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

32-bit signed integer to double float conversion.

##### Semantics

Each component of the source is converted from
signed 32-bit integer to
double-precision representation.

The valid dest masks are .xy, .zw, and .xyzw.
.xy receives the result of the first conversion,
and .zw receives the result of the second conversion.

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src is an int32 vec2 across x and y (zw ignored)
(post swizzle).

<a id="inst_UTOD"></a>

#### utod


```text
utod               dest[.mask],
                   src0[.swizzle]
```

Stages: [All](#profile-stage-availability).

32-bit unsigned integer to double float conversion.

##### Semantics

Each component of the source is converted from
unsigned 32-bit integer to
double-precision representation.

The valid dest masks are .xy, .zw, and .xyzw.
.xy receives the result of the first conversion,
and .zw receives the result of the second conversion.

dest is a double vec2 across (x 32LSB, y 32MSB)
and (z 32LSB, w 32MSB).

src is a uint32 vec2 across x and y (zw ignored)
(post swizzle).


<a id="atomic-instructions"></a>

### Synchronization and atomic instructions

<a id="inst_SYNC"></a>

#### sync[_uglobal|_ugroup][_g][_t] (Synchronization)


```text
sync[_uglobal|_ugroup][_g][_t]
```

Stages: [All](#profile-stage-availability).

Thread group sync and/or memory barrier.

##### Semantics

Sync has options _uglobal, _ugroup, _g and _t,
described further below.

In graphics shader stages, only sync_uglobal is allowed.

In the Compute Shader, (_uglobal or _ugroup)
and/or _g must be specified. _t is
optional in addition.

##### _uglobal

Global u# (UAV) memory fence.

All prior u# memory reads/writes by this thread in
program order are made visible to all threads
on the "entire GPU" before any subsequent u# memory
accesses by this thread.  The "entire GPU" part
of the definition is replaced by a less-than-global
scope in one case though, described below.

This applies to all UAV memory bound at the
currently executing pipeline (graphics or compute).

_uglobal is available in any shader
stage.

For any bound UAV that has not been
declared by the shader as "Globally
Coherent" (see the discussion of the
Shader Memory Consistency Model"), the
_uglobal u# memory fence only has visibility
within the current Compute Shader thread-group
for that UAV (as if _ugroup instead of _uglobal).
The `_glc` declaration flag identifies globally coherent UAV access.

##### _ugroup

Thread group scope u# (UAV) memory fence.

All prior u# memory reads/writes by this thread in
program order are made visible to all threads
in the thread group before any subsequent u# memory
accesses by this thread.

This applies to all UAV memory bound at the
current Shader stage.

_ugroup is available in the Compute Shader only.

##### _g

g# (Thread Group Shared Memory) fence.

All prior g# memory reads/writes by this thread in
program order are made visible to all threads
in the thread group before any subsequent g# memory
accesses by this thread.

This applies to all of the current Thread
Group's g# Shared Memory.

_g is available in the Compute Shader only.

##### _t

Thread group sync. All threads within a
single thread group (those that can share
access to a common set of shared register
space) will be executed up to the point
where they reach this instruction before
any thread can continue.

_t cannot be placed in
dynamic flow control (branches which could
vary within a thread group), but can be
present in uniform flow control, where all
threads in the group pick the same path.

_t is available in the Compute Shader only.

Listing of Compute Shader “sync” variants:

```text
sync_g
sync_ugroup
sync_uglobal
sync_g_t
sync_ugroup_t
sync_uglobal_t
sync_ugroup_g
sync_uglobal_g
sync_ugroup_g_t
sync_uglobal_g_t
```

Listing of Graphics Shader “sync” variants:

sync_uglobal only.

##### Observations

Memory fences prevent affected instructions
from being reordered by compilers or hardware
across the fence.

Multiple reads from the same address
by a shader invocation that are not separated
by memory barriers or writes to the address
can be collapsed together.  Likewise for writes.
But accesses separated by a barrier cannot be
merged or moved across the barrier.

Memory fences are not necessary for atomic operations
to a given address by different threads to function
correctly.  Fences are needed when atomics and/or
load/store operations need to be synchronized with
respect to each other as they appear in individual
threads from the point of view of other threads.

In the Pixel Shader, discard instructions imply
a sync_uglobal fence, in that instructions cannot be
reordered across the discard.  sync_uglobal in
helper pixels (which run only to support
derivatives) or discarded pixels may or may not
have any affect.  Note it is disallowed
for helper or discarded pixels to write to UAVs
(in the case of discard, if the writes issued after
the discard), and returned values from UAVs are
not allowed to contribute to derivative calculations.
Therefore whether or not sync_u is honored or not
for helper pixels or when issued after a discard is
moot.


<a id="inst_ATOMIC_AND"></a>

#### atomic_and (Atomic Bitwise AND To Memory)

```text
atomic_and  dst,
            dstAddress[.swizzle],
            src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Atomic bitwise AND to memory.

##### Semantics

Single component 32-bit bitwise AND of
operand src0 into dst at 32-bit
per component address dstAddress,
performed atomically.

dst must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

The number of components
taken from the address is determined
by the dimensionality of dst u# or g#.

If dst is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst is g#, it must be declared as raw
or structured.

Nothing is returned to the shader.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst
memory at all (silently).

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

<a id="inst_ATOMIC_OR"></a>

#### atomic_or (Atomic Bitwise OR To Memory)

```text
atomic_or   dst,
            dstAddress[.swizzle],
            src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Atomic bitwise OR to memory.

##### Semantics

Single component 32-bit bitwise OR of
operand src0 into dst at 32-bit
per component address dstAddress,
performed atomically.

dst must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

The number of components
taken from the address is determined
by the dimensionality of dst u# or g#.

If dst is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst is g#, it must be declared as raw
or structured.

Nothing is returned to the shader.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst
memory at all (silently).

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

<a id="inst_ATOMIC_XOR"></a>

#### atomic_xor (Atomic Bitwise XOR To Memory)

```text
atomic_xor  dst,
            dstAddress[.swizzle],
            src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Atomic bitwise XOR to memory.

##### Semantics

Single component 32-bit bitwise XOR of
operand src0 into dst at 32-bit
per component address dstAddress,
performed atomically.

dst must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

The number of components
taken from the address is determined
by the dimensionality of dst u# or g#.

If dst is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst is g#, it must be declared as raw
or structured.

Nothing is returned to the shader.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst
memory at all (silently).

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

<a id="inst_ATOMIC_CMP_STORE"></a>

#### atomic_cmp_store (Atomic Compare/Write To Memory)

```text
atomic_cmp_store  dst,
                  dstAddress[.swizzle],
                  src0[.select_component],
                  src1[.select_component]
```

Stages: [All](#profile-stage-availability).

Atomic compare and write to memory.

##### Semantics

Single component 32-bit value compare of
operand src0 with dst at 32-bit
per component address dstAddress.

dst must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If the compared values are identical,
the single-component 32-bit value in src1
is written to destination memory, else
the destination is not changed.

The entire compare+write operation is
performed atomically.

If dst is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT
with the bound resource format being
R32_UINT/_SINT.

If dst is g#, it must be declared as raw
or structured.

The number of components
taken from the address is determined
by the dimensionality of dst u# or g#.

Nothing is returned to the shader.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst
memory at all (silently).

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

<a id="inst_ATOMIC_IADD"></a>

#### atomic_iadd (Atomic Integer Add To Memory)

```text
atomic_iadd  dst,
             dstAddress[.swizzle],
             src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Atomic integer add to memory.

##### Semantics

Single component 32-bit integer add of
operand src0 into dst at 32-bit
per component address dstAddress,
performed atomically.
Insensitive to sign.

dst must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

The number of components
taken from the address is determined
by the dimensionality of dst u# or g#.

If dst is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst is g#, it must be declared as raw
or structured.

Nothing is returned to the shader.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst
memory at all (silently).

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

<a id="inst_ATOMIC_IMAX"></a>

#### atomic_imax (Atomic Signed Max To Memory)

```text
atomic_imax  dst,
             dstAddress[.swizzle],
             src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Atomic signed integer max to memory.

##### Semantics

Single component 32-bit signed max of
operand src0 into dst at 32-bit
per component address dstAddress,
performed atomically.

dst must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

The number of components
taken from the address is determined
by the dimensionality of dst u# or g#.

If dst is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as SINT with
the bound resource format being
R32_SINT.

If dst is g#, it must be declared as raw
or structured.

Nothing is returned to the shader.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst
memory at all (silently).

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

<a id="inst_ATOMIC_IMIN"></a>

#### atomic_imin (Atomic Signed Min To Memory)

```text
atomic_imin  dst,
             dstAddress[.swizzle],
             src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Atomic signed integer min to memory.

##### Semantics

Single component 32-bit signed min of
operand src0 into dst at 32-bit per
component address dstAddress, performed
atomically.

dst must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

The number of components
taken from the address is determined
by the dimensionality of dst u# or g#.

If dst is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as SINT with
the bound resource format being
R32_SINT.

If dst is g#, it must be declared as raw
or structured.

Nothing is returned to the shader.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst
memory at all (silently).

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

<a id="inst_ATOMIC_UMAX"></a>

#### atomic_umax (Atomic Unsigned Max To Memory)


```text
atomic_umax  dst,
             dstAddress[.swizzle],
             src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Atomic unsigned integer max to memory.

##### Semantics

Single component 32-bit unsigned max of
operand src0 into dst at 32-bit
per component address dstAddress,
performed atomically.

dst must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

The number of components
taken from the address is determined
by the dimensionality of dst u# or g#.

If dst is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT with
the bound resource format being
R32_UINT.

If dst is g#, it must be declared as raw
or structured.

Nothing is returned to the shader.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst
memory at all (silently).

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory to become undefined.


<a id="inst_ATOMIC_UMIN"></a>

#### atomic_umin (Atomic Unsigned Min To Memory)

```text
atomic_umin  dst,
             dstAddress[.swizzle],
             src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Atomic unsigned integer min to memory.

##### Semantics

Single component 32-bit unsigned min of
operand src0 into dst at 32-bit per
component address dstAddress, performed
atomically.

dst must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

The number of components
taken from the address is determined
by the dimensionality of dst u# or g#.

If dst is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT with
the bound resource format being
R32_UINT.

If dst is g#, it must be declared as raw
or structured.

Nothing is returned to the shader.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst
memory at all (silently).

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

<a id="inst_IMM_ATOMIC_ALLOC"></a>

#### imm_atomic_alloc (Immediate Atomic Alloc)


```text
imm_atomic_alloc dst0[.single_component_mask],
                 dstUAV
```

Stages: [All](#profile-stage-availability).

Atomically increment the 32-bit counter associated with `dstUAV`, returning the original value to `dst0`.

`dstUAV` is a structured buffer UAV with an associated counter. [Counter-resource association](binding.md#uav-counter-offset) defines the D3D12 descriptor and storage requirements. The application initializes counter storage through ordinary resource operations.

There is no clamping of the count, so it wraps on overflow.

The same shader cannot attempt both
imm_atomic_alloc and imm_atomic_consume
on the same UAV. Further, the GPU
cannot allow multiple shader invocations
to mix imm_atomic_alloc and
imm_atomic_consume on the same UAV.


<a id="inst_IMM_ATOMIC_CONSUME"></a>

#### imm_atomic_consume (Immediate Atomic Consume)


```text
imm_atomic_consume dst0[.single_component_mask],
                 dstUAV
```

Stages: [All](#profile-stage-availability).

Atomically decrement the 32-bit counter associated with `dstUAV`, returning the new value to `dst0`.

`dstUAV` is a structured buffer UAV with an associated counter. [Counter-resource association](binding.md#uav-counter-offset) defines the D3D12 descriptor and storage requirements. The application initializes counter storage through ordinary resource operations.

There is no clamping of the count, so it wraps on underflow.

The same shader cannot attempt both
imm_atomic_alloc and imm_atomic_consume
on the same UAV. Further, the GPU
cannot allow multiple shader invocations
to mix imm_atomic_alloc and
imm_atomic_consume on the same UAV.


<a id="inst_IMM_ATOMIC_AND"></a>

#### imm_atomic_and (Immediate Atomic Bitwise AND To/From Memory)

```text
imm_atomic_and  dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component]
```


Stages: [All](#profile-stage-availability).


Immediate atomic bitwise AND to memory,
Returns value in memory before the AND.

##### Semantics

Single component 32-bit bitwise AND of
operand src0 with dst1 at 32-bit
per component address dstAddress.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst1 is g#, it must be declared as raw
or structured.

The value in dst1 memory before the
AND is returned to dst0.

The entire operation is performed
atomically.

The number of components
taken from the address is determined
by the dimensionality of the resource
declared at dst1.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.

<a id="inst_IMM_ATOMIC_OR"></a>

#### imm_atomic_or (Immediate Atomic Bitwise OR To/From Memory)

```text
imm_atomic_or   dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Immediate atomic bitwise OR to memory,
Returns value in memory before the OR.

##### Semantics

Single component 32-bit bitwise OR of
operand src0 with dst1 at 32-bit
per component address dstAddress.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst1 is g#, it must be declared as raw
or structured.

The value in dst1 memory before the
OR is returned to dst0.

The entire operation is performed
atomically.

The number of components
taken from the address is determined
by the dimensionality of the resource
declared at dst1.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.

<a id="inst_IMM_ATOMIC_XOR"></a>

#### imm_atomic_xor (Immediate Atomic Bitwise XOR To/From Memory)

```text
imm_atomic_xor  dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Immediate atomic bitwise XOR to memory,
Returns value in memory before the XOR.

##### Semantics

Single component 32-bit bitwise XOR of
operand src0 with dst1 at 32-bit
per component address dstAddress.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst1 is g#, it must be declared as raw
or structured.

The value in dst1 memory before the
XOR is returned to dst0.

The entire operation is performed
atomically.

The number of components
taken from the address is determined
by the dimensionality of the resource
declared at dst1.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.

<a id="inst_IMM_ATOMIC_EXCH"></a>

#### imm_atomic_exch (Immediate Atomic Exchange To/From Memory)

```text
imm_atomic_exch dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Immediate atomic exchange to memory.

##### Semantics

Single component 32-bit value write of
operand src0 to dst1 at 32-bit
per component address dstAddress.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst1 is g#, it must be declared as raw
or structured.

The number of components
taken from the address is determined
by the dimensionality of the resource
declared at dst1.

The original 32-bit value in the
destination memory is written to
dst0.

The entire exchange operation is
performed atomically.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.

<a id="inst_IMM_ATOMIC_CMP_EXCH"></a>

#### imm_atomic_cmp_exch (Immediate Atomic Compare/Exchange To/From Memory)

```text
imm_atomic_cmp_exch dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component],
                src1[.select_component]
```

Stages: [All](#profile-stage-availability).

Immediate atomic compare/exchange to memory.

##### Semantics

Single component 32-bit value compare of
operand src0 with dst1 at 32-bit
per component address dstAddress.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst1 is g#, it must be declared as raw
or structured.

If the compared values are identical,
the single-component 32-bit value in src1
is written to the destination memory,
else the destination memory is not changed.

The original 32-bit value in the destination
memory is always written to dst0.

The entire compare/exchange operation is
performed atomically.

The number of components
taken from the address is determined
by the dimensionality of the resource
declared at dst1.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.

<a id="inst_IMM_ATOMIC_IADD"></a>

#### imm_atomic_iadd (Immediate Atomic Integer Add To/From Memory)

```text
imm_atomic_iadd dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Immediate atomic integer add to memory,
Returns value in memory before the add.

##### Semantics

Single component 32-bit integer add of
operand src0 with dst1 at 32-bit
per component address dstAddress.
Insensitive to sign.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT/SINT with
the bound resource format being
R32_UINT/_SINT.

If dst1 is g#, it must be declared as raw
or structured.

The value in dst1 memory before addition
is returned to dst0.

The entire operation is performed
atomically.

The number of components
taken from the address is determined
by the dimensionality of dst1.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.

<a id="inst_IMM_ATOMIC_IMAX"></a>

#### imm_atomic_imax (Immediate Atomic Signed Max To/From Memory)

```text
imm_atomic_imax dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Immediate atomic signed max to memory,
Returns value in memory before the max operation.

##### Semantics

Single component 32-bit signed max of
operand src0 with dst1 at 32-bit
per component address dstAddress.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as SINT with
the bound resource format being
R32_SINT.

If dst1 is g#, it must be declared as raw
or structured.

The value in dst1 memory before max is
returned to dst0.

The entire operation is performed
atomically.

The number of components
taken from the address is determined
by the dimensionality of the resource
declared at dst1.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.

<a id="inst_IMM_ATOMIC_IMIN"></a>

#### imm_atomic_imin (Immediate Atomic Signed Min To/From Memory)

```text
imm_atomic_imin dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Immediate atomic signed min to memory,
Returns value in memory before the min operation.

##### Semantics

Single component 32-bit signed min of
operand src0 with dst1 at 32-bit
per component address dstAddress.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as SINT with
the bound resource format being
R32_SINT.

If dst1 is g#, it must be declared as raw
or structured.

The value in dst1 memory before min is
returned to dst0.

The entire operation is performed
atomically.

The number of components
taken from the address is determined
by the dimensionality of the resource
declared at dst1.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.

<a id="inst_IMM_ATOMIC_UMAX"></a>

#### imm_atomic_umax (Immediate Atomic Unsigned Max To/From Memory)


```text
imm_atomic_umax dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Immediate atomic unsigned max to memory,
Returns value in memory before the max operation.

##### Semantics

Single component 32-bit unsigned max of
operand src0 with dst1 at 32-bit
per component address dstAddress.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT with
the bound resource format being
R32_UINT.

If dst1 is g#, it must be declared as raw
or structured.

The value in dst1 memory before max is
returned to dst0.

The entire operation is performed
atomically.

The number of components
taken from the address is determined
by the dimensionality of the resource
declared at dst1.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.


<a id="inst_IMM_ATOMIC_UMIN"></a>

#### imm_atomic_umin (Immediate Atomic Unsigned Min To/From Memory)

```text
imm_atomic_umin dst0[.single_component_mask],
                dst1,
                dstAddress[.swizzle],
                src0[.select_component]
```

Stages: [All](#profile-stage-availability).

Immediate atomic unsigned min to memory,
Returns value in memory before the min operation.

##### Semantics

Single component 32-bit unsigned min of
operand src0 with dst1 at 32-bit
per component address dstAddress.

dst1 must be a UAV (u#), or in the
Compute Shader it can also be
Thread Group Shared Memory (g#).

If dst1 is a u#, it may have been decl’d
as raw, typed or structured.  If typed,
it must be declared as UINT with
the bound resource format being
R32_UINT.

If dst1 is g#, it must be declared as raw
or structured.

The value in dst1 memory before min is
returned to dst0.

The entire operation is performed
atomically.

The number of components
taken from the address is determined
by the dimensionality of the resource
declared at dst1.

If the shader invocation is inactive,
such as the Pixel having been discarded
earlier in its execution, or a
Pixel/Sample invocation only existing
to serve as a helper to a real
Pixel/Sample for derivatives, this
instruction does not alter the dst1
memory at all, and the returned value
is undefined.

Out of bounds addressing on u#
causes nothing to be written to memory, except:
If the u# is structured, and byte offset into
the struct (second component of the address)
is causing the out of bounds access, then the
entire contents of the UAV become undefined.

Out of bounds addressing on g#
(the bounds of that particular g#, as
opposed to all shared memory) causes
the entire contents of all shared memory
to become undefined.

Out of bounds addressing on u# or g#
causes an undefined result to be returned
to the shader in dst0.

<a id="debug-instructions"></a>

### Historical debug instructions


The historical `abort` and `debug_break` opcode tokens have no operands. These instructions were supported only by the D3D11 reference rasterizer, never by hardware. They are unsupported in D3D12. See the [historical cycle-counter declaration](#inst_vCycleCounterDCL) for the separate counter input.


## References

- [Shader instruction reference](../archive/D3D11_3_FunctionalSpec.htm#Shader%20Instruction%20Reference).
- [SM5.1 bytecode](../ResourceBinding.md#bytecode-changes-in-sm51).
- [Tokenized program format](https://github.com/microsoft/DirectXShaderCompiler/blob/main/include/dxc/Support/d3d12TokenizedProgramFormat.hpp).
