<a id="state-object-database-format"></a>

# State object database published format

<ins><!-- d3d12-review-inline:begin:state-object-database-format:introduction:0:authored:model -->A [state object database](state-object-databases-and-identity.md) records the inputs needed to reconstruct pipeline state objects and state objects for offline compilation. Its tables associate each object with its creation data and the other objects it depends on.<!-- d3d12-review-inline:end:state-object-database-format:introduction:0:authored:model --></ins>

The State Object Database is a [SQLite](https://sqlite.org/) database with the following schema.  The schema is versioned to facilitate future additions and bug fixes.

<ins><!-- d3d12-review-inline:begin:sodb-input-format:format-boundary:0:authored:migration-004bb9e79bbc6edb-0 -->In the published version 2 schema, `PRAGMA application_id` identifies the
database format and `PRAGMA user_version` identifies its version. The
`app_id` and `groups` tables store application and group versions, respectively.<!-- d3d12-review-inline:end:sodb-input-format:format-boundary:0:authored:migration-004bb9e79bbc6edb-0 --></ins>

<a id="tables-and-relationships"></a>

## Tables and relationships

<ins><!-- d3d12-review-inline:begin:sodb-input-format:schema-mapping:3:authored:migration-3ecab7d77d826cfb-0 -->The [application metadata methods](state-object-databases-and-identity.md#database-metadata-methods)
use a single row in `app_id` at `id = 0` for the application description.
For `exe` and `app_name`, the [nonempty string requirements](state-object-databases-and-identity.md#d3d12_application_desc)
go beyond SQL `NOT NULL`. Version 2 has no field for the application GUID
passed to [`SetApplicationDesc1`](state-object-databases-and-identity.md#id3d12stateobjectdatabase1-setapplicationdesc1).<!-- d3d12-review-inline:end:sodb-input-format:schema-mapping:3:authored:migration-3ecab7d77d826cfb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input-format:schema-mapping:0:authored:migration-a4331bfaaf35a380-0 -->The `groups` table uses one [group key](state-object-databases-and-identity.md#d3d12_database_group_key)
namespace for pipeline states and state objects. `Key` alone is the primary
key. `Version` gives the version for that group.
`PSOKey` references a stored pipeline state description and `SOKey` references
a stored state object description.
Different groups can reference the same description with different versions.<!-- d3d12-review-inline:end:sodb-input-format:schema-mapping:0:authored:migration-a4331bfaaf35a380-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input-format:schema-mapping:1:authored:migration-de4d0b45e5107d3b-0 -->In the [stored dependency graph](state-object-databases-and-identity.md#keys-and-versions),
`state_objects.AddToStateObjectParent` identifies the parent of a state object
addition. `so_to_existing_so_associations` records references to existing
collections and their export selections (`ExportKey`).<!-- d3d12-review-inline:end:sodb-input-format:schema-mapping:1:authored:migration-de4d0b45e5107d3b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input-format:schema-mapping:2:authored:migration-922b0eaf17d927c8-0 -->`shader_bytecode.Bytecode` and `root_signatures.value` are
[opaque input blobs](state-object-databases-and-identity.md#database-inputs).<!-- d3d12-review-inline:end:sodb-input-format:schema-mapping:2:authored:migration-922b0eaf17d927c8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input-format:schema-mapping:4:authored:migration-fc7f26ab8cc1e5b8-0 -->SQLite enforces the declared foreign keys only when
[foreign key enforcement](https://sqlite.org/pragma.html#pragma_foreign_keys)
is enabled for the connection.<!-- d3d12-review-inline:end:sodb-input-format:schema-mapping:4:authored:migration-fc7f26ab8cc1e5b8-0 --></ins>

<a id="published-sql-schema"></a>

## Published SQL schema

```sql
PRAGMA user_version = 2;
PRAGMA application_id = 0xD3D50DB;

CREATE TABLE root_signatures (Key BLOB NOT NULL PRIMARY KEY , value BLOB NOT NULL );
CREATE TABLE input_element_descs (Key BLOB NOT NULL PRIMARY KEY , SemanticName TEXT NOT NULL ,SemanticIndex INTEGER NOT NULL ,Format INTEGER NOT NULL ,InputSlot INTEGER NOT NULL ,AlignedByteOffset INTEGER NOT NULL ,InputSlotClass INTEGER NOT NULL ,InstanceDataStepRate INTEGER NOT NULL );
CREATE TABLE state_objects (Key BLOB NOT NULL PRIMARY KEY , Type INTEGER  ,NodeMask INTEGER  ,Flags INTEGER  ,AddToStateObjectParent BLOB  ,FOREIGN KEY(AddToStateObjectParent) REFERENCES state_objects(Key));
CREATE TABLE shader_bytecode (Key BLOB NOT NULL PRIMARY KEY , Type TEXT  ,Bytecode BLOB  );
CREATE TABLE exports (Key BLOB NOT NULL PRIMARY KEY , Name TEXT NOT NULL ,ExportToRename TEXT  ,Flags INTEGER NOT NULL );
CREATE TABLE depth_stencil_op_descs (Key BLOB NOT NULL PRIMARY KEY , StencilFailOp INTEGER NOT NULL ,StencilDepthFailOp INTEGER NOT NULL ,StencilPassOp INTEGER NOT NULL ,StencilFunc INTEGER NOT NULL ,StencilReadMask INTEGER NOT NULL ,StencilWriteMask INTEGER NOT NULL );
CREATE TABLE depth_stencil_descs (Key BLOB NOT NULL PRIMARY KEY , DepthEnable INTEGER NOT NULL ,DepthWriteMask INTEGER NOT NULL ,DepthFunc INTEGER NOT NULL ,StencilEnable INTEGER NOT NULL ,FrontFace BLOB NOT NULL ,BackFace BLOB NOT NULL ,DepthBoundsTestEnable INTEGER NOT NULL ,FOREIGN KEY(FrontFace) REFERENCES depth_stencil_op_descs(Key),FOREIGN KEY(BackFace) REFERENCES depth_stencil_op_descs(Key));
CREATE TABLE render_target_formats (Key BLOB NOT NULL PRIMARY KEY , RTFormat0 INTEGER NOT NULL ,RTFormat1 INTEGER NOT NULL ,RTFormat2 INTEGER NOT NULL ,RTFormat3 INTEGER NOT NULL ,RTFormat4 INTEGER NOT NULL ,RTFormat5 INTEGER NOT NULL ,RTFormat6 INTEGER NOT NULL ,RTFormat7 INTEGER NOT NULL ,NumRenderTargets INTEGER NOT NULL );
CREATE TABLE render_target_blend_descs (Key BLOB NOT NULL PRIMARY KEY , BlendEnable INTEGER NOT NULL ,LogicOpEnable INTEGER NOT NULL ,SrcBlend INTEGER NOT NULL ,DestBlend INTEGER NOT NULL ,BlendOp INTEGER NOT NULL ,SrcBlendAlpha INTEGER NOT NULL ,DestBlendAlpha INTEGER NOT NULL ,BlendOpAlpha INTEGER NOT NULL ,LogicOp INTEGER NOT NULL ,RenderTargetWriteMask INTEGER NOT NULL );
CREATE TABLE blend_descs (Key BLOB NOT NULL PRIMARY KEY , AlphaToCoverageEnable INTEGER NOT NULL ,IndependentBlendEnable INTEGER NOT NULL ,RenderTarget0 BLOB  ,RenderTarget1 BLOB  ,RenderTarget2 BLOB  ,RenderTarget3 BLOB  ,RenderTarget4 BLOB  ,RenderTarget5 BLOB  ,RenderTarget6 BLOB  ,RenderTarget7 BLOB  ,FOREIGN KEY(RenderTarget0) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget1) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget2) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget3) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget4) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget5) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget6) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget7) REFERENCES render_target_blend_descs(Key));
CREATE TABLE rasterizer_descs (Key BLOB NOT NULL PRIMARY KEY , FillMode INTEGER NOT NULL ,CullMode INTEGER NOT NULL ,FrontCounterClockwise INTEGER NOT NULL ,DepthBias REAL NOT NULL ,DepthBiasClamp REAL NOT NULL ,SlopeScaledDepthBias REAL NOT NULL ,DepthClipEnable INTEGER NOT NULL ,LineRasterizationMode INTEGER NOT NULL ,ForcedSampleCount INTEGER NOT NULL ,ConservativeRaster INTEGER NOT NULL );
CREATE TABLE view_instancing_descs (Key BLOB NOT NULL PRIMARY KEY , ViewInstanceCount INTEGER NOT NULL ,RenderFlags INTEGER NOT NULL ,ViewportArrayIndex0 INTEGER  ,RenderTargetArrayIndex0 INTEGER  ,ViewportArrayIndex1 INTEGER  ,RenderTargetArrayIndex1 INTEGER  ,ViewportArrayIndex2 INTEGER  ,RenderTargetArrayIndex2 INTEGER  ,ViewportArrayIndex3 INTEGER  ,RenderTargetArrayIndex3 INTEGER  );
CREATE TABLE so_declarations (Key BLOB NOT NULL PRIMARY KEY , Stream INTEGER NOT NULL ,SemanticName TEXT NOT NULL ,SemanticIndex INTEGER NOT NULL ,StartComponent INTEGER NOT NULL ,ComponentCount INTEGER NOT NULL ,OutputSlot INTEGER NOT NULL );
CREATE TABLE stream_out_descs (Key BLOB NOT NULL PRIMARY KEY , BufferStride0 INTEGER NOT NULL ,BufferStride1 INTEGER NOT NULL ,BufferStride2 INTEGER NOT NULL ,BufferStride3 INTEGER NOT NULL ,NumStrides INTEGER NOT NULL ,RasterizedStream INTEGER NOT NULL );
CREATE TABLE rt_hit_groups (Key BLOB NOT NULL PRIMARY KEY , HitGroupExport TEXT NOT NULL ,Type INTEGER NOT NULL ,AnyHitShaderImport TEXT  ,ClosestHitShaderImport TEXT  ,IntersectionShaderImport TEXT  );
CREATE TABLE rt_shader_config (Key BLOB NOT NULL PRIMARY KEY , MaxPayloadSizeInBytes INTEGER NOT NULL ,MaxAttributeSizeInBytes INTEGER NOT NULL );
CREATE TABLE rt_pipeline_config (Key BLOB NOT NULL PRIMARY KEY , MaxTraceRecursionDepth INTEGER NOT NULL ,Flags INTEGER NOT NULL );
CREATE TABLE dxil_subobject_to_exports_associations (Key BLOB NOT NULL PRIMARY KEY , SubobjectToAssociate TEXT NOT NULL );
CREATE TABLE subobject_to_exports_associations (Key BLOB NOT NULL PRIMARY KEY , SubobjectType INTEGER NOT NULL ,SubobjectKey BLOB NOT NULL );
CREATE TABLE generic_programs (Key BLOB NOT NULL PRIMARY KEY , ProgramName TEXT  ,InputLayout BLOB  ,DepthStencilDesc BLOB  ,RenderTargetFormats BLOB  ,BlendDesc BLOB  ,RasterizerDesc BLOB  ,ViewInstancingDesc BLOB  ,StreamOutDesc BLOB  ,SampleDesc_Count INTEGER  ,SampleDesc_Quality INTEGER  ,SampleMask INTEGER  ,IBStripCutValue INTEGER  ,PrimitiveTopology INTEGER  ,DSVFormat INTEGER  ,NodeMask INTEGER  ,Flags INTEGER  ,FOREIGN KEY(DepthStencilDesc) REFERENCES depth_stencil_descs(Key),FOREIGN KEY(RenderTargetFormats) REFERENCES render_target_formats(Key),FOREIGN KEY(BlendDesc) REFERENCES blend_descs(Key),FOREIGN KEY(RasterizerDesc) REFERENCES rasterizer_descs(Key),FOREIGN KEY(ViewInstancingDesc) REFERENCES view_instancing_descs(Key),FOREIGN KEY(StreamOutDesc) REFERENCES stream_out_descs(Key));
CREATE TABLE pipeline_states (Key BLOB NOT NULL PRIMARY KEY , RootSignature BLOB  ,InputLayout BLOB  ,ByteCode_VS BLOB  ,ByteCode_PS BLOB  ,ByteCode_HS BLOB  ,ByteCode_DS BLOB  ,ByteCode_GS BLOB  ,ByteCode_AS BLOB  ,ByteCode_MS BLOB  ,ByteCode_CS BLOB  ,DepthStencilDesc BLOB  ,RenderTargetFormats BLOB  ,BlendDesc BLOB  ,RasterizerDesc BLOB  ,ViewInstancingDesc BLOB  ,StreamOutDesc BLOB  ,SampleDesc_Count INTEGER  ,SampleDesc_Quality INTEGER  ,SampleMask INTEGER  ,IBStripCutValue INTEGER  ,PrimitiveTopology INTEGER  ,DSVFormat INTEGER  ,NodeMask INTEGER  ,Flags INTEGER  ,FOREIGN KEY(RootSignature) REFERENCES root_signatures(Key),FOREIGN KEY(ByteCode_VS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_PS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_HS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_DS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_GS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_AS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_MS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_CS) REFERENCES shader_bytecode(Key),FOREIGN KEY(DepthStencilDesc) REFERENCES depth_stencil_descs(Key),FOREIGN KEY(RenderTargetFormats) REFERENCES render_target_formats(Key),FOREIGN KEY(BlendDesc) REFERENCES blend_descs(Key),FOREIGN KEY(RasterizerDesc) REFERENCES rasterizer_descs(Key),FOREIGN KEY(ViewInstancingDesc) REFERENCES view_instancing_descs(Key),FOREIGN KEY(StreamOutDesc) REFERENCES stream_out_descs(Key));
CREATE TABLE work_graphs (Key BLOB NOT NULL PRIMARY KEY , ProgramName TEXT NOT NULL ,Flags INTEGER NOT NULL );
CREATE TABLE node_ids (Key BLOB NOT NULL PRIMARY KEY , Name TEXT NOT NULL ,ArrayIndex INTEGER NOT NULL );
CREATE TABLE node_output_overrides (Key BLOB NOT NULL PRIMARY KEY , OutputIndex INTEGER NOT NULL ,NewName BLOB  ,AllowSparseNodes INTEGER  ,MaxRecords INTEGER  ,MaxRecordsSharedWithOutputIndex INTEGER  ,FOREIGN KEY(NewName) REFERENCES node_ids(Key));
CREATE TABLE shader_nodes (Key BLOB NOT NULL PRIMARY KEY , ShaderOrProgram TEXT NOT NULL ,NodeType INTEGER NOT NULL ,OverridesType INTEGER NOT NULL ,LocalRootArgumentsTableIndex INTEGER  ,ProgramEntry INTEGER  ,NewName BLOB  ,ShareInputOf BLOB  ,DispatchGridX INTEGER  ,DispatchGridY INTEGER  ,DispatchGridZ INTEGER  ,MaxDispatchGridX INTEGER  ,MaxDispatchGridY INTEGER  ,MaxDispatchGridZ INTEGER  ,MaxInputRecordsPerGraphEntryRecord_RecordCount INTEGER  ,MaxInputRecordsPerGraphEntryRecord_bCountSharedAcrossNodeArray INTEGER  ,FOREIGN KEY(NewName) REFERENCES node_ids(Key),FOREIGN KEY(ShareInputOf) REFERENCES node_ids(Key));
CREATE TABLE input_layout_to_input_element_associations (InputLayoutKey BLOB NOT NULL ,InputElementKey BLOB NOT NULL ,FOREIGN KEY(InputElementKey) REFERENCES input_element_descs(Key),UNIQUE(InputLayoutKey, InputElementKey));
CREATE TABLE stream_output_desc_to_stream_output_decl_associations (StreamOutDescKey BLOB NOT NULL ,StreamOutDeclKey BLOB NOT NULL ,FOREIGN KEY(StreamOutDescKey) REFERENCES stream_out_descs(Key),FOREIGN KEY(StreamOutDeclKey) REFERENCES so_declarations(Key),UNIQUE(StreamOutDescKey, StreamOutDeclKey));
CREATE TABLE so_to_global_rs_associations (StateObjectKey BLOB NOT NULL ,RootSignatureKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(RootSignatureKey) REFERENCES root_signatures(Key),UNIQUE(StateObjectKey, RootSignatureKey));
CREATE TABLE so_to_local_rs_associations (StateObjectKey BLOB NOT NULL ,RootSignatureKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(RootSignatureKey) REFERENCES root_signatures(Key),UNIQUE(StateObjectKey, RootSignatureKey));
CREATE TABLE so_to_dxil_lib_associations (StateObjectKey BLOB NOT NULL ,DxilLibKey BLOB NOT NULL ,ExportKey BLOB  ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(DxilLibKey) REFERENCES shader_bytecode(Key),FOREIGN KEY(ExportKey) REFERENCES exports(Key),UNIQUE(StateObjectKey, DxilLibKey, ExportKey));
CREATE UNIQUE INDEX so_to_dxil_lib_associations_partial_index ON so_to_dxil_lib_associations(StateObjectKey,DxilLibKey) WHERE ExportKey IS NULL;
CREATE TABLE so_to_existing_so_associations (StateObjectKey BLOB NOT NULL ,ExistingStateObjectKey BLOB NOT NULL ,ExportKey BLOB  ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(ExistingStateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(ExportKey) REFERENCES exports(Key),UNIQUE(StateObjectKey, ExistingStateObjectKey, ExportKey));
CREATE UNIQUE INDEX so_to_existing_so_associations_partial_index ON so_to_existing_so_associations(StateObjectKey,ExistingStateObjectKey) WHERE ExportKey IS NULL;
CREATE TABLE so_to_hit_group_associations (StateObjectKey BLOB NOT NULL ,HitGroupKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(HitGroupKey) REFERENCES rt_hit_groups(Key),UNIQUE(StateObjectKey, HitGroupKey));
CREATE TABLE so_to_rt_shader_config_associations (StateObjectKey BLOB NOT NULL ,ShaderConfigKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(ShaderConfigKey) REFERENCES rt_shader_config(Key),UNIQUE(StateObjectKey, ShaderConfigKey));
CREATE TABLE so_to_rt_pipeline_config_associations (StateObjectKey BLOB NOT NULL ,PipelineConfigKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(PipelineConfigKey) REFERENCES rt_pipeline_config(Key),UNIQUE(StateObjectKey, PipelineConfigKey));
CREATE TABLE so_to_dxil_subobject_to_exports_associations (StateObjectKey BLOB NOT NULL ,DxilSubobjectToExportsAssociationKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(DxilSubobjectToExportsAssociationKey) REFERENCES dxil_subobject_to_exports_associations(Key),UNIQUE(StateObjectKey, DxilSubobjectToExportsAssociationKey));
CREATE TABLE so_to_subobject_to_exports_associations (StateObjectKey BLOB NOT NULL ,SubobjectToExportsAssociationKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(SubobjectToExportsAssociationKey) REFERENCES subobject_to_exports_associations(Key),UNIQUE(StateObjectKey, SubobjectToExportsAssociationKey));
CREATE TABLE so_to_generic_program_associations (StateObjectKey BLOB NOT NULL ,GenericProgramKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(GenericProgramKey) REFERENCES generic_programs(Key),UNIQUE(StateObjectKey, GenericProgramKey));
CREATE TABLE so_to_work_graph_associations (StateObjectKey BLOB NOT NULL ,WorkGraphKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(WorkGraphKey) REFERENCES work_graphs(Key),UNIQUE(StateObjectKey, WorkGraphKey));
CREATE TABLE work_graph_to_entrypoint_node_id_associations (WorkGraphKey BLOB NOT NULL ,NodeIDKey BLOB NOT NULL ,FOREIGN KEY(WorkGraphKey) REFERENCES work_graphs(Key),FOREIGN KEY(NodeIDKey) REFERENCES node_ids(Key),UNIQUE(WorkGraphKey, NodeIDKey));
CREATE TABLE workgraph_node_to_node_output_overrides_associations (WorkGraphNodeKey BLOB NOT NULL ,NodeOutputOverridesKey BLOB NOT NULL ,FOREIGN KEY(WorkGraphNodeKey) REFERENCES shader_nodes(Key),FOREIGN KEY(NodeOutputOverridesKey) REFERENCES node_output_overrides(Key),UNIQUE(WorkGraphNodeKey, NodeOutputOverridesKey));
CREATE TABLE work_graph_to_work_graph_node_associations (WorkGraphKey BLOB NOT NULL ,WorkGraphNodeKey BLOB NOT NULL ,FOREIGN KEY(WorkGraphKey) REFERENCES work_graphs(Key),FOREIGN KEY(WorkGraphNodeKey) REFERENCES shader_nodes(Key),UNIQUE(WorkGraphKey, WorkGraphNodeKey));
CREATE TABLE string_associations (OwningTableKey BLOB  ,Value TEXT NOT NULL ,UNIQUE(OwningTableKey, Value));
CREATE UNIQUE INDEX string_associations_partial_index ON string_associations(Value) WHERE OwningTableKey IS NULL;
CREATE TABLE groups (Key BLOB NOT NULL PRIMARY KEY , Version INTEGER NOT NULL ,PSOKey BLOB  ,SOKey BLOB  ,FOREIGN KEY(PSOKey) REFERENCES pipeline_states(Key),FOREIGN KEY(SOKey) REFERENCES state_objects(Key));
CREATE TABLE app_id (id INTEGER NOT NULL PRIMARY KEY , exe TEXT NOT NULL ,app_name TEXT NOT NULL ,engine_name TEXT  ,app_version INTEGER NOT NULL ,engine_version INTEGER NOT NULL )
```

<a id="partial-programs"></a>

## Partial graphics programs

<ins><!-- d3d12-review-inline:begin:state-object-database-format:partial-programs:0:authored:schema -->The optional `PartialPrograms` feature extends the database for [attributed state objects](state-object-databases-and-identity.md#partial-program-attribution). Its tables are separate from the version 2 schema above.<!-- d3d12-review-inline:end:state-object-database-format:partial-programs:0:authored:schema --></ins>

The first time a producer records a partial graphics program in a database session, the producer inserts a row into the `features` table with `name = "PartialPrograms"`, `version = 1`, and `policy = 1` (where `1` encodes the `Skip` policy), and materializes the partial-program tables described below.  Each state object that uses partial programs gets a row in `state_object_features` linking the state object to the feature row.

A partial graphics program is stored as a paired row in `generic_programs` and a companion row in a new `partial_graphics_programs` table, both keyed by the same primary key.  The shared key is computed from the partial program's full identity (name, exports, common subobjects, `ProgramType`, and the partial-specific subobject keys), with the `ProgramType` field hashed in unconditionally so the resulting key cannot collide with any regular generic program's key.  Reading a partial graphics program is a JOIN of the two tables on `Key`.

```sql
CREATE TABLE partial_graphics_programs (
    Key                              BLOB    NOT NULL PRIMARY KEY,
    ProgramType                      INTEGER NOT NULL,
    PrerasterizationFields           BLOB,
    PixelShaderFields                BLOB,
    OutputLinkageSignature           BLOB,
    PrerasterizationOutputLinkageSig BLOB,
    FOREIGN KEY(PrerasterizationFields)           REFERENCES partial_program_prerasterization_fields(Key),
    FOREIGN KEY(PixelShaderFields)                REFERENCES partial_program_pixel_shader_fields(Key),
    FOREIGN KEY(OutputLinkageSignature)           REFERENCES output_linkage_signatures(Key),
    FOREIGN KEY(PrerasterizationOutputLinkageSig) REFERENCES prerasterization_output_linkage_signatures(Key));

CREATE TABLE partial_program_prerasterization_fields (
    Key                          BLOB    NOT NULL PRIMARY KEY,
    ExcludePS                    INTEGER NOT NULL,
    LateLinkInputLayoutSubobject INTEGER NOT NULL);

CREATE TABLE partial_program_pixel_shader_fields (
    Key                                 BLOB    NOT NULL PRIMARY KEY,
    LineRasterizationMode               INTEGER NOT NULL,
    ForcedSampleCount                   INTEGER NOT NULL,
    AlphaToCoverageEnable               INTEGER NOT NULL,
    DualSourceBlendEnable               INTEGER NOT NULL,
    LateLinkRasterizerSubobject         INTEGER NOT NULL,
    LateLinkBlendSubobject              INTEGER NOT NULL,
    LateLinkSampleMaskSubobject         INTEGER NOT NULL,
    LateLinkSampleDescSubobject         INTEGER NOT NULL,
    LateLinkDepthStencilFormatSubobject INTEGER NOT NULL,
    LateLinkRenderTargetFormatSubobject INTEGER NOT NULL,
    LateLinkDepthStencilSubobject       INTEGER NOT NULL);

CREATE TABLE output_linkage_signatures (Key BLOB NOT NULL PRIMARY KEY);
CREATE TABLE prerasterization_output_linkage_signatures (Key BLOB NOT NULL PRIMARY KEY);

CREATE TABLE output_linkage_elements (
    Key            BLOB    NOT NULL PRIMARY KEY,
    SemanticName   TEXT    NOT NULL,
    SemanticIndex  INTEGER NOT NULL,
    StartComponent INTEGER NOT NULL,
    ComponentCount INTEGER NOT NULL);

CREATE TABLE prerasterization_output_linkage_elements (
    Key            BLOB    NOT NULL PRIMARY KEY,
    SemanticName   TEXT    NOT NULL,
    SemanticIndex  INTEGER NOT NULL,
    StartComponent INTEGER NOT NULL,
    ComponentCount INTEGER NOT NULL);

CREATE TABLE so_to_partial_graphics_program_associations (
    StateObjectKey            BLOB NOT NULL,
    PartialGraphicsProgramKey BLOB NOT NULL,
    FOREIGN KEY(StateObjectKey)            REFERENCES state_objects(Key),
    FOREIGN KEY(PartialGraphicsProgramKey) REFERENCES partial_graphics_programs(Key),
    UNIQUE(StateObjectKey, PartialGraphicsProgramKey));

CREATE TABLE output_linkage_signature_to_element_associations (
    OutputLinkageSignatureKey BLOB NOT NULL,
    ElementKey                BLOB NOT NULL,
    FOREIGN KEY(OutputLinkageSignatureKey) REFERENCES output_linkage_signatures(Key),
    FOREIGN KEY(ElementKey)                REFERENCES output_linkage_elements(Key),
    UNIQUE(OutputLinkageSignatureKey, ElementKey));

CREATE TABLE prerasterization_output_linkage_signature_to_element_associations (
    PrerasterizationOutputLinkageSignatureKey BLOB NOT NULL,
    ElementKey                                BLOB NOT NULL,
    FOREIGN KEY(PrerasterizationOutputLinkageSignatureKey) REFERENCES prerasterization_output_linkage_signatures(Key),
    FOREIGN KEY(ElementKey)                                REFERENCES prerasterization_output_linkage_elements(Key),
    UNIQUE(PrerasterizationOutputLinkageSignatureKey, ElementKey));
```

`partial_graphics_programs.ProgramType` stores the `D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE`.  The four FK columns are populated only when the corresponding subobject is present on the partial program's `ppSubobjects`; otherwise they are NULL.

Common PSO state (input layout, blend desc, rasterizer desc, depth stencil desc, render target formats, view instancing, sample mask, sample desc, depth stencil format, primitive topology, IB strip cut value, flags, node mask) is reused as-is from the existing `generic_programs` schema and its sub-tables.  The export-string list for a partial program is recorded in `string_associations` keyed by the shared `Key`, the same mechanism used for generic-program exports.

### Lazy materialization

The partial-program tables are added to the database via `CREATE TABLE IF NOT EXISTS` the first time a partial program is recorded in a session.  A database written by a producer that does not have partial graphics programs compiled in will not contain these tables.  A consumer that does have partial graphics programs compiled in tolerates their absence by leaving the corresponding read statements uncompiled, so iteration of those tables yields zero rows.
