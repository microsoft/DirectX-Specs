<a id="state-object-databases-and-identity"></a>

# State object databases and application identity

<ins><!-- d3d12-review-inline:begin:sodb-input:scope:0:authored:migration-9123cd8560e9027f-0 -->A state object database (SODB) stores pipeline state and state object creation
inputs, including their shader bytecode. It is not a driver-compiled cache.<!-- d3d12-review-inline:end:sodb-input:scope:0:authored:migration-9123cd8560e9027f-0 --></ins>

<a id="database-inputs"></a>

## Database inputs and reconstruction

The state object database describes a list of the State Objects and Pipeline State Objects used in the app. These inputs are used to create the precompiled cache and for the fallback scenario when the precompiled object is not found in the cache.

Supported creation/addition APIs:

- State object:
  - CreateStateObject
  - AddToStateObject
- Pipeline state object:
  - CreateGraphicsPipelineState
  - CreateComputePipelineState
  - CreatePipelineState

The state object database <ins><!-- d3d12-review-inline:begin:sodb-input:overview:3:modified:source-de4e262cbe7ebf74-0-0 -->stores creation inputs for<!-- d3d12-review-inline:end:sodb-input:overview:3:modified:source-de4e262cbe7ebf74-0-0 --></ins> the pipeline object types<ins><!-- d3d12-review-inline:begin:sodb-input:overview:3:authored:source-de4e262cbe7ebf74-0-1 --> below<!-- d3d12-review-inline:end:sodb-input:overview:3:authored:source-de4e262cbe7ebf74-0-1 --></ins>. The following is stored for each pipeline object type:

| Pipeline object type | Notes |
|--------|-------|
|Raytracing and work graph|Serialize full state object desc including DXIL shaders|
|Graphics and compute programs|Serialize each program including DXIL shaders|
|Pipeline State Object|Serialize full pipeline state desc including DXIL shaders|

<ins><!-- d3d12-review-inline:begin:sodb-input:creation-owners:0:authored:migration-bfd7f548bd3be167-0 -->Storing a description does not validate the stored input against driver-reported capabilities.<!-- d3d12-review-inline:end:sodb-input:creation-owners:0:authored:migration-bfd7f548bd3be167-0 --></ins>

<!-- d3d12-review-alert:begin:sodb-input:creation-owners:1:authored:migration-0bed3f80f521e149-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Input being restored | Creation contract |
> | --- | --- |
> | Graphics, compute and stream PSOs | [Pipeline state creation](pipeline-state.md#id3d12device-creategraphicspipelinestate), [compute creation](pipeline-state.md#id3d12device-createcomputepipelinestate), and [pipeline state streams](pipeline-state.md#streams) |
> | State objects, collections and associations | [State object creation](state-objects.md#createstateobject) and [existing collections](state-objects.md#d3d12_existing_collection_desc) |
> | State object additions and growth parent | [AddToStateObject](state-objects.md#addtostateobject) |
> | Serialized root signature contents, creation and association | [Root signatures](binding.md#root-signatures), [serialization](binding.md#d3d12serializeversionedrootsignature), [root signature creation](binding.md#id3d12device-createrootsignature), and [state object root signature associations](state-objects.md#root-binding) |

<!-- d3d12-review-alert:end:sodb-input:creation-owners:1:authored:migration-0bed3f80f521e149-0 -->

<ins><!-- d3d12-review-inline:begin:sodb-input:creation-owners:2:authored:migration-712c7c52a70012f9-0 -->The bytecode and serialized root signature blobs are opaque to storage.
See [Generic programs](state-objects.md#generic-programs).<!-- d3d12-review-inline:end:sodb-input:creation-owners:2:authored:migration-712c7c52a70012f9-0 --></ins>

<a id="keys-and-versions"></a>

### Keys, object versions and dependency graphs

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-keys:0:authored:edit-1 -->The single-key methods use group keys. The one-version restriction applies to each group key. Several groups can name the same stored description with different versions. `FindObjectVersion` looks up the group version. The database also identifies the stored description by a content key, independently of those group names.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-keys:0:authored:edit-1 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:shared-key-contract:0:modified:migration-9a748a7db9a48673-0 -->The key must be unique in the database for all objects regardless of object type
or version. It does not necessarily need to be derived from the pipeline state
desc. It can be some application specific scheme. Objects are versioned to allow
the contents of the desc to change without necessarily changing the key across
revised databases, not by overwriting an entry in the same database. For example,
this could enable modifying a shader without modifying the calling code that
references it by key. This version number is used to match with precompiled
binaries in a separate database. Only one version of an object may be stored in
the database.<!-- d3d12-review-inline:end:sodb-input:shared-key-contract:0:modified:migration-9a748a7db9a48673-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-separation:0:authored:migration-51928ddfa827ff8a-0 -->An object key is an opaque byte sequence plus its byte count. It is not an
application GUID, an executable filename, or the 64-bit application version.
`Version` on the store methods, `Version` in the reconstruction callbacks, and
`pVersion` on `FindObjectVersion` describe the same 32-bit object version domain.
The database format version is separate again.<!-- d3d12-review-inline:end:sodb-input:identity-separation:0:authored:migration-51928ddfa827ff8a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-separation:1:authored:migration-0d47c139623d30ff-0 -->Storing the same key, object version and description is idempotent and returns
`S_OK`. Storing a different version, description or object kind under an
existing key returns `DXGI_ERROR_ALREADY_EXISTS`. There is no in-place overwrite.
Description identity is the stored canonical input identity, not equality of
transient CPU pointer values or a requirement for bit-identical input buffers.
The existing entry remains unchanged on this conflict.<!-- d3d12-review-inline:end:sodb-input:identity-separation:1:authored:migration-0d47c139623d30ff-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-separation:2:authored:migration-fe7698f635f0df8b-0 -->The application must supply a nonnull `pKey` and a nonzero `KeySize` to
`StorePipelineStateDesc`, `FindPipelineStateDesc`, `StoreStateObjectDesc`,
`FindStateObjectDesc` and `FindObjectVersion`. The same requirement applies to
the key in `D3D12_EXISTING_COLLECTION_BY_KEY_DESC`. Null or zero-size object keys
are invalid and do not request enumeration. Key bytes must be readable for the
specified count during the call.<!-- d3d12-review-inline:end:sodb-input:identity-separation:2:authored:migration-fe7698f635f0df8b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-separation:3:authored:migration-2bd593fed85bdd55-0 -->A stored state object addition is a graph node: its description contains the
additions and its parent key identifies the already stored base. Existing
collections referenced by key are other dependencies, with their export
selection retained. Reconstructing only the addition's subobject array is not
equivalent to reconstructing the resulting grown object. When there is no parent,
pass `nullptr` with size zero for `pStateObjectToGrowFromKey`. Otherwise supply
a nonnull, nonempty key identifying the already stored parent.<!-- d3d12-review-inline:end:sodb-input:identity-separation:3:authored:migration-2bd593fed85bdd55-0 --></ins>

<a id="d3d12_database_group_key"></a>

### D3D12_DATABASE_GROUP_KEY

```cpp
typedef struct D3D12_DATABASE_GROUP_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_DATABASE_GROUP_KEY;
```

#### Members

`pKey`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_database_group_key:0:authored:edit-2 -->The opaque bytes identifying a group and its versioned mapping.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_database_group_key:0:authored:edit-2 --></ins>

`KeySize`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_database_group_key:0:authored:edit-3 -->The size of `pKey` in bytes.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_database_group_key:0:authored:edit-3 --></ins>

<a id="d3d12_database_pipeline_state_key"></a>

### D3D12_DATABASE_PIPELINE_STATE_KEY

```cpp
typedef struct D3D12_DATABASE_PIPELINE_STATE_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_DATABASE_PIPELINE_STATE_KEY;
```

#### Members

`pKey`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_database_pipeline_state_key:0:authored:edit-4 -->The opaque bytes identifying a stored pipeline state description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_database_pipeline_state_key:0:authored:edit-4 --></ins>

`KeySize`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_database_pipeline_state_key:0:authored:edit-5 -->The size of `pKey` in bytes.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_database_pipeline_state_key:0:authored:edit-5 --></ins>

<a id="d3d12_database_state_object_key"></a>

### D3D12_DATABASE_STATE_OBJECT_KEY

```cpp
typedef struct D3D12_DATABASE_STATE_OBJECT_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_DATABASE_STATE_OBJECT_KEY;
```

#### Members

`pKey`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_database_state_object_key:0:authored:edit-6 -->The opaque bytes identifying a stored state object description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_database_state_object_key:0:authored:edit-6 --></ins>

`KeySize`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_database_state_object_key:0:authored:edit-7 -->The size of `pKey` in bytes.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_database_state_object_key:0:authored:edit-7 --></ins>

<a id="d3d12_database_root_signature_key"></a>

### D3D12_DATABASE_ROOT_SIGNATURE_KEY

```cpp
typedef struct D3D12_DATABASE_ROOT_SIGNATURE_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_DATABASE_ROOT_SIGNATURE_KEY;
```

#### Members

`pKey`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_database_root_signature_key:0:authored:edit-8 -->The opaque bytes identifying a stored root signature.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_database_root_signature_key:0:authored:edit-8 --></ins>

`KeySize`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_database_root_signature_key:0:authored:edit-9 -->The size of `pKey` in bytes.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_database_root_signature_key:0:authored:edit-9 --></ins>

<a id="published-database-format"></a>

### Published database format

<ins><!-- d3d12-review-inline:begin:sodb-input:format-forward:0:authored:migration-d30e51b54401b735-0 -->See [Published SQLite format](state-object-database-format.md#published-sql-schema) and [Tables and relationships](state-object-database-format.md#tables-and-relationships).<!-- d3d12-review-inline:end:sodb-input:format-forward:0:authored:migration-d30e51b54401b735-0 --></ins>

<a id="application-metadata"></a>

## Application metadata and identity

<a id="d3d12_version_number"></a>

### D3D12_VERSION_NUMBER

```cpp
typedef union D3D12_VERSION_NUMBER
{
    UINT64 Version;
    UINT16 VersionParts[4];
} D3D12_VERSION_NUMBER;
```

<ins><!-- d3d12-review-inline:begin:sodb-input:version-purpose:0:modified:migration-a4fa0a3413b1c536-0 -->`D3D12_VERSION_NUMBER` describes a version number. It is used to describe the version of the compiler, application profiles, application versions, and engine versions.<!-- d3d12-review-inline:end:sodb-input:version-purpose:0:modified:migration-a4fa0a3413b1c536-0 --></ins>

`Version`

A 64 bit encoding of four 16bit values to define a four part version as X.X.X.X.  The most significant 16bits are the first number, the next most significant bits are the second, etc.

`VersionParts`

A 16 bit array representation of the version number.

<ins><!-- d3d12-review-inline:begin:sodb-input:version-abi-order:0:authored:migration-145b9d54f8521743-0 -->`VersionParts` overlays `Version`. It is not a separate most-significant-part
array. On the Windows little-endian ABI, `VersionParts[0]` is the least
significant 16 bits (revision), `[1]` is build, `[2]` is minor and `[3]` is
major. Thus version 1.93.1.0 has `Version == 0x0001005D00010000` and array
elements `{0, 1, 93, 1}`. Version 4.3.0.0 has
`Version == 0x0004000300000000` and elements `{0, 0, 3, 4}`.
Each component is a `UINT16`; shifting and combining four parts must be done
in a 64-bit unsigned value.<!-- d3d12-review-inline:end:sodb-input:version-abi-order:0:authored:migration-145b9d54f8521743-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:version-abi-order:1:authored:migration-3745ce313a653aba-0 -->The [shader cache ABI query](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support)
uses this same type for compiler and application profile versions.<!-- d3d12-review-inline:end:sodb-input:version-abi-order:1:authored:migration-3745ce313a653aba-0 --></ins>

<a id="d3d12_application_desc"></a>

### D3D12_APPLICATION_DESC

```cpp
typedef struct D3D12_APPLICATION_DESC
{
    LPCWSTR pExeFilename;
    LPCWSTR pName;
    D3D12_VERSION_NUMBER Version;
    LPCWSTR pEngineName;
    D3D12_VERSION_NUMBER EngineVersion;
} D3D12_APPLICATION_DESC;
```

Metadata to identify an application.  Information may be used to select an application specific compiler profile when compiling.

<!-- d3d12-review-alert:begin:sodb-input:metadata-members:0:authored:migration-b4c56a0986ac1df9-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Member | Meaning and owning-API conditions |
> | --- | --- |
> | `pExeFilename` | Main application executable name including its extension, for example `Code.exe`. Database `SetApplicationDesc` requires a nonnull, nonempty, null-terminated filename. `SetApplicationIdentity` permits a null pointer and supplies the executable filename as described below. |
> | `pName` | Application title, for example `Microsoft Visual Studio Code`. Both APIs require a nonnull, nonempty, null-terminated application name when supplying a description. |
> | `Version` | Required 64-bit application version, represented by `D3D12_VERSION_NUMBER`; for example 1.93.1.0 is `0x0001005D00010000`. |
> | `pEngineName` | Optional null-terminated engine name. Use `nullptr` when not applicable. |
> | `EngineVersion` | Engine version. `SetApplicationDesc` requires an engine version when `pEngineName` is nonnull. `SetApplicationIdentity` requires zero when `pEngineName` is null. |

<!-- d3d12-review-alert:end:sodb-input:metadata-members:0:authored:migration-b4c56a0986ac1df9-0 -->

<ins><!-- d3d12-review-inline:begin:sodb-input:metadata-members:1:authored:migration-6a20a3e75f0eeb46-0 -->The identity API's executable
filename fallback does not supply missing database metadata.<!-- d3d12-review-inline:end:sodb-input:metadata-members:1:authored:migration-6a20a3e75f0eeb46-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:D138-registration-metadata:0:authored:migration-83b50add828d586a-0 -->Shader cache registration uses its own [D3D_SHADER_CACHE_APPLICATION_DESC and D3D_VERSION_NUMBER](shader-cache-registration.md#registration-abi) ABI declarations. [RegisterApplication](shader-cache-registration.md#id3dshadercacheinstaller-registerapplication) distinguishes its full executable lookup path from the stable identifying filename in its metadata. Those catalog inputs are separate from the version-4 `AppId` passed to `SetApplicationIdentity`.<!-- d3d12-review-inline:end:sodb-input:D138-registration-metadata:0:authored:migration-83b50add828d586a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:D126-compiler-profile-metadata-forward:0:authored:migration-24ac5887e4ff84d5-0 -->See [offline application profile queries](offline-compilation.md#id3d12compilerfactory-getapplicationprofileversion). The identity method's process name fallback does not apply to that query.<!-- d3d12-review-inline:end:sodb-input:D126-compiler-profile-metadata-forward:0:authored:migration-24ac5887e4ff84d5-0 --></ins>

The member `pExeFilename` is used to help uniquely identify an application, but SODBs and PSDBs generated with this value may be used from other executables within the same application. For usermode drivers and the D3D12 runtime, this value is not guaranteed to match the host executable.

An application may have multiple SODBs, but the application information must be identical between them.

<ins><!-- d3d12-review-inline:begin:sodb-input:app-guid-separation:0:authored:migration-55f7455e178c4d89-0 -->`AppId` on `SetApplicationIdentity` is a version-4 application UUID. It is not
derived here from executable names, title strings, engine names, object keys
or version fields. `SetApplicationDesc` stores the application description, not an
`AppId` argument. The published [format](state-object-database-format.md#published-sql-schema)
has no application-GUID column.<!-- d3d12-review-inline:end:sodb-input:app-guid-separation:0:authored:migration-55f7455e178c4d89-0 --></ins>

<a id="application-identity-configuration"></a>

## Application identity configuration

<a id="id3d12applicationidentity-setapplicationidentity"></a>

### ID3D12ApplicationIdentity::SetApplicationIdentity

#### Declaration

```cpp
HRESULT SetApplicationIdentity(const D3D12_APPLICATION_DESC* pDesc, REFGUID AppId);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-behavior:0:modified:migration-06636ab6aabda8d3-0 -->Sets or resets application identity in the global or factory configuration from
which this interface was retrieved. The configured identity applies to subsequent
device creation in that configuration's scope.<!-- d3d12-review-inline:end:sodb-input:identity-behavior:0:modified:migration-06636ab6aabda8d3-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-scope:0:authored:migration-4f4ed27e1ab1bce3-0 -->Use `CLSID_D3D12ApplicationIdentity`
(`08d8e1e8-75a6-42a7-bf3a-d05fe529c47c`) with
[`D3D12GetInterface`](devices-and-capabilities.md#d3d12getinterface) for the
global default identity used in subsequent device creation. Use
[`ID3D12DeviceFactory::GetConfigurationInterface`](devices-and-capabilities.md#id3d12devicefactory-getconfigurationinterface)
with the same class identifier for a factory's identity configuration.
Both expose `ID3D12ApplicationIdentity`, derived from `IUnknown`.<!-- d3d12-review-inline:end:sodb-input:identity-scope:0:authored:migration-4f4ed27e1ab1bce3-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-scope:1:authored:migration-8387ad95644bfa0c-0 -->See [factory snapshot rules](devices-and-capabilities.md#id3d12devicefactory-initializefromglobalstate) and [ApplyToGlobalState](devices-and-capabilities.md#id3d12devicefactory-applytoglobalstate). Changing the
global identity does not mutate a previously taken factory snapshot. Changing
configuration does not retroactively change identity already used for an
existing device. Set the intended configuration before the corresponding
device creation. The input strings and values are copied into configuration.
The caller need not keep their buffers alive after the call returns.<!-- d3d12-review-inline:end:sodb-input:identity-scope:1:authored:migration-8387ad95644bfa0c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:D144-effective-identity:0:authored:migration-0bc0bdcfcd1dc86c-0 -->See [Effective runtime identity](runtime-cache-discovery.md#effective-identity). See [PSDB compatibility](runtime-cache-discovery.md#compatibility).<!-- d3d12-review-inline:end:sodb-input:D144-effective-identity:0:authored:migration-0bc0bdcfcd1dc86c-0 --></ins>

#### Parameters

`pDesc`

(`const D3D12_APPLICATION_DESC*`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:identity-parameters:1 -->The application description to set. For a non-reset call this pointer and its
referenced strings must be valid and readable for the duration of the call.
The application must supply a nonempty application name. See
[`D3D12_APPLICATION_DESC`](#d3d12_application_desc) for filename fallback and
engine/version requirements. The configuration copies the input data.<!-- d3d12-review-inline:end:sodb-input:identity-parameters:1 --></ins>

`AppId`

(`REFGUID`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:identity-parameters:3 -->A version 4 universally unique identifier generated for the app that is
self-identifying. It must not be `GUID_NULL` when `pDesc` is nonnull.<!-- d3d12-review-inline:end:sodb-input:identity-parameters:3 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-parameters:4:authored:migration-536d7fbceef4293c-0 -->To reset the configured identity, pass null `pDesc` together with `GUID_NULL`.
The reset removes the configured identity from this global or factory
configuration for future device creation; it does not alter existing devices
or previously copied configuration snapshots. A null description with a nonnull
GUID, or a nonnull description with `GUID_NULL`, is an invalid pair.<!-- d3d12-review-inline:end:sodb-input:identity-parameters:4:authored:migration-536d7fbceef4293c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-fallback:0:modified:migration-68d95858fc2d5798-0 -->When `ID3D12ApplicationIdentity::SetApplicationIdentity` is called with a nonnull
description whose `D3D12_APPLICATION_DESC::pExeFilename` is null, the executable
filename is determined by calling `GetModuleFileName` with a NULL handle.<!-- d3d12-review-inline:end:sodb-input:identity-fallback:0:modified:migration-68d95858fc2d5798-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:sodb-input:identity-returns:0:authored:migration-aa8b25d3a33c800e-0 -->Successful configuration, including reset, returns `S_OK`. A mismatched
null description/`GUID_NULL` pair returns `E_INVALIDARG`; allocation failure can
return `E_OUTOFMEMORY`. The nonempty application name requirement holds whether
or not the runtime detects a violation. No general rollback of configuration
changes is guaranteed after an allocation failure.<!-- d3d12-review-inline:end:sodb-input:identity-returns:0:authored:migration-aa8b25d3a33c800e-0 --></ins>

<a id="database-capture-configuration"></a>

## Database capture configuration

<a id="id3d12stateobjectdatabasecapture-enablecapture"></a>

### ID3D12StateObjectDatabaseCapture::EnableCapture

#### Declaration

```cpp
void EnableCapture(BOOL Enable, LPCWSTR pDatabaseFile);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-configuration:12:authored:edit-621 -->Configures capture of pipeline state and state object descriptions for subsequently created devices. Request `ID3D12StateObjectDatabaseCapture` with `CLSID_D3D12StateObjectDatabaseCapture` through [D3D12GetInterface](devices-and-capabilities.md#d3d12getinterface) for the global configuration or [GetConfigurationInterface](devices-and-capabilities.md#id3d12devicefactory-getconfigurationinterface) for a device factory.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-configuration:12:authored:edit-621 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-capture:14:authored:edit-621 -->If D3DConfig enables capture, its settings take precedence over the API request. GPU-based validation prevents database capture. If the device cannot initialize the database, it disables capture.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-capture:14:authored:edit-621 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-inputs:15:authored:edit-621 -->When capture starts, a device with an application description supplies the description and application identifier to [SetApplicationDesc1](#id3d12stateobjectdatabase1-setapplicationdesc1).<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-inputs:15:authored:edit-621 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-inputs:16:authored:edit-621 -->During capture, the runtime calls [StorePipelineStateDesc1](#id3d12stateobjectdatabase1-storepipelinestatedesc1) after successful pipeline state creation or a successful [pipeline library](shader-delivery-and-caching.md#pipeline-libraries) load. It calls [StoreStateObjectDesc1](#id3d12stateobjectdatabase1-storestateobjectdesc1) for a state object returned by [CreateStateObject](state-objects.md#createstateobject) or [AddToStateObject](state-objects.md#addtostateobject). Both stores use zero explicit group keys. A failed store does not change the result of the creation, addition or load.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-inputs:16:authored:edit-621 --></ins>

#### Parameters

`Enable`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-configuration:17:authored:edit-621 -->Set to `TRUE` to request capture or `FALSE` to disable this request. The initial value is `FALSE`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-configuration:17:authored:edit-621 --></ins>

`pDatabaseFile`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-capture:18:authored:edit-621 -->Optional input. The configuration copies this path. A null pointer or an empty string selects a file alongside the executable with the executable’s extension replaced by `.sodb`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-capture:18:authored:edit-621 --></ins>

<a id="storage-only-forms"></a>

## Driver-independent description forms

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:psdb-621:0:authored:edit-50 -->A [PSDB subobject](shader-delivery-and-caching.md#psdb-subobject) selects
a session at creation time. Neither
[StorePipelineStateDesc](#id3d12stateobjectdatabase-storepipelinestatedesc)
nor [StoreStateObjectDesc](#id3d12stateobjectdatabase-storestateobjectdesc)
stores that session and its flags as part of the stored description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:psdb-621:0:authored:edit-50 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-psdb:0:authored:edit-164 -->[StorePipelineStateDesc1](#id3d12stateobjectdatabase1-storepipelinestatedesc1) and [StoreStateObjectDesc1](#id3d12stateobjectdatabase1-storestateobjectdesc1) also omit the PSDB session and its flags.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-psdb:0:authored:edit-164 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:substitution-context:0:authored:migration-db839e7a9353f7fb-0 -->Live `ID3D12RootSignature` and `ID3D12StateObject` pointers are not portable
serialized data. Storage uses the following driver-independent forms; finding
descriptions can return these forms again. A returned form is not implicitly
converted to a live object. Acceptance is specific to the consuming API.
The existing-collection-by-key form below is accepted only by the database.
The serialized root signature forms are not limited to database use.<!-- d3d12-review-inline:end:sodb-input:substitution-context:0:authored:migration-db839e7a9353f7fb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:root-signature-versioned-input:0:authored:migration-c5b58ef9bece680a-0 -->The storage substitutions below define the portable representation. In release
1.619.1, the database setters also accept root signature API objects.
In release 1.619.3, the database obtains the serialized container through
`ID3D12RootSignature1::GetSerializedData`. See
[Released storage corrections](#released-storage-corrections). Serialized input is
the explicit driver-independent form.<!-- d3d12-review-inline:end:sodb-input:root-signature-versioned-input:0:authored:migration-c5b58ef9bece680a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:serialized-root-members:0:authored:migration-3dc7b2eb09794296-0 -->See [root signatures](binding.md#root-signatures) and [state object root signature associations](state-objects.md#root-binding).<!-- d3d12-review-inline:end:sodb-input:serialized-root-members:0:authored:migration-3dc7b2eb09794296-0 --></ins>

<!-- d3d12-review-alert:begin:sodb-input:serialized-root-members:1:authored:migration-62e4c3ec87e5c69c-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Storage location | Tag | Payload |
> | --- | --- | --- |
> | Pipeline state stream | `D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_SERIALIZED_ROOT_SIGNATURE = 29` | `D3D12_SERIALIZED_ROOT_SIGNATURE_DESC` |
> | State object global root signature | `D3D12_STATE_SUBOBJECT_TYPE_GLOBAL_SERIALIZED_ROOT_SIGNATURE = 31` | `D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE` |
> | State object local root signature | `D3D12_STATE_SUBOBJECT_TYPE_LOCAL_SERIALIZED_ROOT_SIGNATURE = 32` | `D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE` |
> | State object existing collection | `D3D12_STATE_SUBOBJECT_TYPE_EXISTING_COLLECTION_BY_KEY = 36` | `D3D12_EXISTING_COLLECTION_BY_KEY_DESC` |

<!-- d3d12-review-alert:end:sodb-input:serialized-root-members:1:authored:migration-62e4c3ec87e5c69c-0 -->

<ins><!-- d3d12-review-inline:begin:sodb-input:serialized-root-members:2:authored:migration-f605d0a876572e76-0 -->See [Pipeline state streams](pipeline-state.md#streams), [`D3D12_STATE_SUBOBJECT`](state-objects.md#d3d12_state_subobject), and [Subobject associations](state-objects.md#subobject-association-behavior).<!-- d3d12-review-inline:end:sodb-input:serialized-root-members:2:authored:migration-f605d0a876572e76-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:D126-compiler-root-helper-forward:0:authored:migration-3f6a0ad03e2dd79f-0 -->See the compiler host [D3D12CompilerSerializeVersionedRootSignature](offline-compilation.md#d3d12compilerserializeversionedrootsignature) for producing root signature blobs for offline inputs.<!-- d3d12-review-inline:end:sodb-input:D126-compiler-root-helper-forward:0:authored:migration-3f6a0ad03e2dd79f-0 --></ins>

<a id="d3d12_serialized_root_signature_desc"></a>

### D3D12_SERIALIZED_ROOT_SIGNATURE_DESC

```cpp
typedef struct D3D12_SERIALIZED_ROOT_SIGNATURE_DESC
{
    const void* pSerializedBlob;
    SIZE_T SerializedBlobSizeInBytes;
} D3D12_SERIALIZED_ROOT_SIGNATURE_DESC;
```

<a id="d3d12_global_serialized_root_signature"></a>

### D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE

```cpp
typedef struct D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE
{
    D3D12_SERIALIZED_ROOT_SIGNATURE_DESC Desc;
} D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE;
```

<a id="d3d12_local_serialized_root_signature"></a>

### D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE

```cpp
typedef struct D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE
{
    D3D12_SERIALIZED_ROOT_SIGNATURE_DESC Desc;
} D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE;
```

<a id="d3d12_existing_collection_by_key_desc"></a>

### D3D12_EXISTING_COLLECTION_BY_KEY_DESC

```cpp
typedef struct D3D12_EXISTING_COLLECTION_BY_KEY_DESC
{
    const void* pKey;
    UINT KeySize;
    UINT NumExports; // Optional, if 0 all exports in the library/collection will be surfaced
    const D3D12_EXPORT_DESC* pExports;
} D3D12_EXISTING_COLLECTION_BY_KEY_DESC;
```

<ins><!-- d3d12-review-inline:begin:sodb-input:existing-members:0 -->`pKey` (`const void*`, input field)<!-- d3d12-review-inline:end:sodb-input:existing-members:0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:existing-members:1 -->A nonnull pointer to a unique sequence of bytes that identifies an already
stored collection in the database.<!-- d3d12-review-inline:end:sodb-input:existing-members:1 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:existing-members:2 -->`KeySize` (`UINT`, input field)<!-- d3d12-review-inline:end:sodb-input:existing-members:2 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:existing-members:3 -->The nonzero size in bytes of `pKey`. Null or zero-size keys are invalid and
do not enumerate objects.<!-- d3d12-review-inline:end:sodb-input:existing-members:3 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:existing-members:4 -->`NumExports` (`UINT`, input field)<!-- d3d12-review-inline:end:sodb-input:existing-members:4 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:existing-members:5 -->Size of the `pExports` array. If 0, all of the collection's exports get exported.<!-- d3d12-review-inline:end:sodb-input:existing-members:5 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:existing-members:6 -->`pExports` (`const D3D12_EXPORT_DESC*`, optional input field)<!-- d3d12-review-inline:end:sodb-input:existing-members:6 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:existing-members:7 -->Optional exports array. When `NumExports` is nonzero, it must identify that many
readable export descriptions for the duration of the store call.<!-- d3d12-review-inline:end:sodb-input:existing-members:7 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:existing-applicability:0:modified:migration-174fbed15a36728a-0 -->`D3D12_STATE_SUBOBJECT_TYPE_EXISTING_COLLECTION_BY_KEY` is defined so that `D3D12_STATE_OBJECT_DESC` can refer to existing collections by key rather than by driver-dependent `ID3D12StateObject` pointers.  This is used for storing `D3D12_STATE_OBJECT_DESC` in an SODB, but cannot be used with API that create API state objects such as `ID3D12Device5::CreateStateObject` or `ID3D12Compiler::CompileStateObject`.<!-- d3d12-review-inline:end:sodb-input:existing-applicability:0:modified:migration-174fbed15a36728a-0 --></ins>

<a id="restoring-stored-input-graphs"></a>

## Restoring stored input graphs

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:psdb-621:1:authored:edit-51 -->When creating an object from a restored description, supply any desired
per-object [PSDB selection](runtime-cache-discovery.md#psdb-selection)
again. Otherwise the device's selection applies.<!-- d3d12-review-inline:end:state-object-databases-and-identity:psdb-621:1:authored:edit-51 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-restore:0:authored:edit-178 -->[FindPipelineStateDesc1](#id3d12stateobjectdatabase1-findpipelinestatedesc1) and [FindStateObjectDesc1](#id3d12stateobjectdatabase1-findstateobjectdesc1) accept a content key instead of a group key. The callback receives versions paired with group keys unless `NO_GROUPS` suppresses them. The application can supply callbacks to substitute live root signatures and, for state objects, live existing collections. With `NO_DESERIALIZE`, there is no description to restore.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-restore:0:authored:edit-178 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-singlekey:0:authored:edit-179 -->For the single-key methods [FindPipelineStateDesc](#id3d12stateobjectdatabase-findpipelinestatedesc) and [FindStateObjectDesc](#id3d12stateobjectdatabase-findstateobjectdesc), restore the input graph as follows:<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-singlekey:0:authored:edit-179 --></ins>

1. <ins><!-- d3d12-review-inline:begin:sodb-input:restore-graph:1:authored:migration-ca8a87db5ee8f83c-0 -->Find the requested description by its application-selected key. Preserve the<!-- d3d12-review-inline:end:sodb-input:restore-graph:1:authored:migration-ca8a87db5ee8f83c-0 --></ins>
   returned object version in the caller's bookkeeping.
2. <ins><!-- d3d12-review-inline:begin:sodb-input:restore-graph:1:authored:migration-fa7e0d53c3b4deb0-1 -->For a PSO stream, when the consuming creation API requires root signature<!-- d3d12-review-inline:end:sodb-input:restore-graph:1:authored:migration-fa7e0d53c3b4deb0-1 --></ins>
   API objects, construct them from serialized blobs and substitute ordinary
   root signature stream records.
3. <ins><!-- d3d12-review-inline:begin:sodb-input:restore-graph:1:authored:migration-c8e0a435896df10e-2 -->For a state object, restore each referenced existing collection before<!-- d3d12-review-inline:end:sodb-input:restore-graph:1:authored:migration-c8e0a435896df10e-2 --></ins>
   replacing its key descriptor with an ordinary existing-collection descriptor.
   Retain `NumExports` and `pExports` semantics. Convert serialized global and
   local root signatures to ordinary root signature subobjects when the
   consuming creation API requires that form.
4. <ins><!-- d3d12-review-inline:begin:sodb-input:restore-graph:1:authored:migration-0dfad39540dc15f2-3 -->Repair pointers in association records to the reconstructed subobjects.<!-- d3d12-review-inline:end:sodb-input:restore-graph:1:authored:migration-0dfad39540dc15f2-3 --></ins>
   For an addition, restore its parent graph first and use the resulting parent
   API object with `AddToStateObject`. Otherwise use `CreateStateObject`.
5. <ins><!-- d3d12-review-inline:begin:sodb-input:restore-graph:1:authored:migration-7ec374e04a3e9092-4 -->Keep all caller-created buffers and referenced API objects alive for their<!-- d3d12-review-inline:end:sodb-input:restore-graph:1:authored:migration-7ec374e04a3e9092-4 --></ins>
   creation calls under the owning creation contracts. Borrowed reconstruction buffers
   cannot be retained after the callback returns; deep-copy a description and
   its reachable data if creation is deferred.

<ins><!-- d3d12-review-inline:begin:sodb-input:restore-graph:2:authored:migration-fc401d8440e1a06c-0 -->Creation can occur during a reconstruction callback after these substitutions.
A successful database lookup is not successful device creation; creation has
its own `HRESULT`, validation and capability requirements. Failure in a
`void` callback has no callback return value through which to report that
creation failure: record it in caller-owned context and check it separately
from the lookup result.<!-- d3d12-review-inline:end:sodb-input:restore-graph:2:authored:migration-fc401d8440e1a06c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:D131-compiler-reconstruction-forward:0:authored:migration-83a582e32bf6f31a-0 -->For offline compilation, see the [compiler input and ownership contract](compiler-invocation-and-cache-output.md#input-ownership) for serialized root signatures, live compiler collections and live addition parents after restoring database key dependencies. See [Compiler output groups](compiler-invocation-and-cache-output.md#id3d12compilercachesession-storegroupvaluekeys). An SODB object mapping is not a PSDB group or compiled value.<!-- d3d12-review-inline:end:sodb-input:D131-compiler-reconstruction-forward:0:authored:migration-83a582e32bf6f31a-0 --></ins>

<a id="reconstruction-callbacks"></a>

## Reconstruction callbacks

<ins><!-- d3d12-review-inline:begin:sodb-input:callback-context:0:authored:migration-c187e59b1df4ac99-0 -->The caller supplies the callback and optional `pContext`. The database passes
that context through and does not take ownership of it or of the caller's key.
The callback and caller-owned key/context storage must remain valid until the
calling method returns. A callback key can refer to the caller's original input key.<!-- d3d12-review-inline:end:sodb-input:callback-context:0:authored:migration-c187e59b1df4ac99-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:callback-context:1:authored:migration-ef823282cef514df-0 -->Reconstruction and callback invocation are synchronous within the calling
method. Reconstructed descriptions and all reachable borrowed data, including
any returned parent key data, remain valid until the callback returns. Consume
or copy them during that interval. The application must not free
runtime-provided reconstruction buffers.<!-- d3d12-review-inline:end:sodb-input:callback-context:1:authored:migration-ef823282cef514df-0 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-borrowed:0:authored:edit-14 -->For `ID3D12StateObjectDatabase1`, copy any key bytes, group arrays or descriptions needed after the callback returns. The database passes the same `pContext` to all callbacks for one operation.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-borrowed:0:authored:edit-14 --></ins>

<a id="d3d12applicationdescfunc"></a>

### D3D12ApplicationDescFunc

A callback to read an application desc from a State Object Database.

```cpp
typedef void(__stdcall* D3D12ApplicationDescFunc) (
    const D3D12_APPLICATION_DESC* pApplicationDesc,
    void* pContext
    );
```

#### Parameters

`pApplicationDesc`

(`const D3D12_APPLICATION_DESC*`, input) Describes the target application and version.  See [`D3D12_APPLICATION_DESC`](#d3d12_application_desc).

`pContext`

(`void*`, optional input/output, caller-owned) An application specified context pointer that is passed to the callback.  Use this to pass parameters to the callback function.

#### Remarks

<ins><!-- d3d12-review-inline:begin:sodb-input:callback-D3D12ApplicationDescFunc:8 -->Borrowed reconstruction data passed to this callback remains valid until the callback returns. See [`ID3D12StateObjectDatabase::GetApplicationDesc`](#id3d12stateobjectdatabase-getapplicationdesc).<!-- d3d12-review-inline:end:sodb-input:callback-D3D12ApplicationDescFunc:8 --></ins>

<a id="d3d12pipelinestatefunc"></a>

### D3D12PipelineStateFunc

A callback to read a `D3D12_PIPELINE_STATE_STREAM_DESC` from a State Object Database.

```cpp
typedef void(__stdcall* D3D12PipelineStateFunc) (
    const void* pKey,
    UINT KeySize,
    UINT Version,
    const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc,
    void* pContext
    );
```

#### Parameters

`pKey`

(`const void*`, input) A unique sequence of bytes that uniquely identifies an object in the database.

`KeySize`

(`UINT`, input) The size in bytes of `pKey`.

`Version`

(`UINT`, input) The version of the Pipeline State Object.  See Remarks.

`pDesc`

(`const D3D12_PIPELINE_STATE_STREAM_DESC*`, input) The `D3D12_PIPELINE_STATE_STREAM_DESC` desc that describes the PSO.  See Remarks.

`pContext`

(`void*`, optional input/output, caller-owned) An application specified context pointer that is passed to the callback.  Use this to pass parameters to the callback function.

#### Remarks

<ins><!-- d3d12-review-inline:begin:sodb-input:callback-D3D12PipelineStateFunc:14 -->Borrowed reconstruction data passed to this callback remains valid until the callback returns. See [`ID3D12StateObjectDatabase::FindPipelineStateDesc`](#id3d12stateobjectdatabase-findpipelinestatedesc).<!-- d3d12-review-inline:end:sodb-input:callback-D3D12PipelineStateFunc:14 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:callback-D3D12PipelineStateFunc:15 -->Only one `Version` of a PSO may be stored in an SODB/PSDB at a time.  This value is present to allow an object to be versioned across revised databases without code changes for the lookup.<!-- d3d12-review-inline:end:sodb-input:callback-D3D12PipelineStateFunc:15 --></ins>

The `pDesc` parameter is not validated against any driver reported capabilities when stored.

<a id="d3d12stateobjectfunc"></a>

### D3D12StateObjectFunc

A callback to read a `D3D12_STATE_OBJECT_DESC` and a state object parent key from a State Object Database.

```cpp
typedef void(__stdcall* D3D12StateObjectFunc) (
    const void* pKey,
    UINT KeySize,
    UINT Version,
    const D3D12_STATE_OBJECT_DESC* pDesc,
    const void* pParentKey,
    UINT ParentKeySize,
    void* pContext
    );
```

#### Parameters

`pKey`

(`const void*`, input) A unique sequence of bytes that uniquely identifies an object in the database.

`KeySize`

(`UINT`, input) The size in bytes of `pKey`.

`Version`

(`UINT`, input) The version of the State Object.  See Remarks.

`pDesc`

(`const D3D12_STATE_OBJECT_DESC*`, input) The `D3D12_STATE_OBJECT_DESC` that defines the state object.  See Remarks.

`pParentKey`

(`const void*`, optional input) <ins><!-- d3d12-review-inline:begin:sodb-input:callback-D3D12StateObjectFunc:12 -->A unique sequence of bytes that uniquely identifies the parent object in the database. For an ordinary creation description with no parent, `pParentKey` is null and `ParentKeySize` is zero.<!-- d3d12-review-inline:end:sodb-input:callback-D3D12StateObjectFunc:12 --></ins>

`ParentKeySize`

(`UINT`, input) The size in bytes of `pParentKey`.

`pContext`

(`void*`, optional input/output, caller-owned) An application specified context pointer that is passed to the callback.  Use this to pass parameters to the callback function.

#### Remarks

<ins><!-- d3d12-review-inline:begin:sodb-input:callback-D3D12StateObjectFunc:18 -->Borrowed reconstruction data passed to this callback remains valid until the callback returns. See [`ID3D12StateObjectDatabase::FindStateObjectDesc`](#id3d12stateobjectdatabase-findstateobjectdesc).<!-- d3d12-review-inline:end:sodb-input:callback-D3D12StateObjectFunc:18 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:callback-D3D12StateObjectFunc:19 -->Only one `Version` of a State Object may be stored in an SODB/PSDB at a time.  This value is present to allow an object to be versioned across revised databases without code changes for the lookup.<!-- d3d12-review-inline:end:sodb-input:callback-D3D12StateObjectFunc:19 --></ins>

The `pDesc` parameter is not validated against any driver reported capabilities when stored.

<a id="d3d12applicationdescfunc1"></a>

### D3D12ApplicationDescFunc1

#### Declaration

```cpp
typedef void(__stdcall* D3D12ApplicationDescFunc1) (
    const D3D12_APPLICATION_DESC* pApplicationDesc,
    REFGUID AppId,
    void* pContext
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12applicationdescfunc1:0:authored:edit-15 -->`GetApplicationDesc1` calls this function with the stored application metadata.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12applicationdescfunc1:0:authored:edit-15 --></ins>

#### Parameters

[`pApplicationDesc`](#d3d12_application_desc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12applicationdescfunc1:0:authored:edit-16 -->Input. The stored application description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12applicationdescfunc1:0:authored:edit-16 --></ins>

`AppId`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12applicationdescfunc1:0:authored:edit-17 -->Input. The stored application identifier, or `GUID_NULL` when no identifier is recorded.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12applicationdescfunc1:0:authored:edit-17 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12applicationdescfunc1:0:authored:edit-18 -->Optional input/output. The calling method passes this pointer through unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12applicationdescfunc1:0:authored:edit-18 --></ins>

<a id="d3d12lookuprootsignaturefunc"></a>

### D3D12LookupRootSignatureFunc

#### Declaration

```cpp
typedef HRESULT(__stdcall* D3D12LookupRootSignatureFunc) (
    const D3D12_DATABASE_ROOT_SIGNATURE_KEY* pRootSignatureKey,
    ID3D12RootSignature** ppRootSignature,
    void* pContext
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-27 -->The database calls this function before retrieving serialized root signature data.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-27 --></ins>

#### Parameters

[`pRootSignatureKey`](#d3d12_database_root_signature_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-28 -->Input. The database key of the root signature.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-28 --></ins>

`ppRootSignature`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-29 -->Output. Supply a referenced root signature interface on success.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-29 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-30 -->Optional input/output. The calling method passes this pointer through unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-30 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-31 -->Return `S_OK` for a hit. For a miss, leave the output null and return `DXGI_ERROR_NOT_FOUND`. The database then calls the creation callback. Other failures stop reconstruction.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookuprootsignaturefunc:0:authored:edit-31 --></ins>

<a id="d3d12createrootsignaturefunc"></a>

### D3D12CreateRootSignatureFunc

#### Declaration

```cpp
typedef HRESULT(__stdcall* D3D12CreateRootSignatureFunc) (
    const D3D12_DATABASE_ROOT_SIGNATURE_KEY* pRootSignatureKey,
    const void* pSerializedRootSignature,
    SIZE_T SerializedRootSignatureSize,
    ID3D12RootSignature** ppRootSignature,
    void* pContext
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-32 -->The database calls this function when it needs a live root signature and lookup did not supply one.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-32 --></ins>

#### Parameters

[`pRootSignatureKey`](#d3d12_database_root_signature_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-33 -->Input. The database key of the root signature.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-33 --></ins>

`pSerializedRootSignature`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-34 -->Input. The serialized root signature bytes.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-34 --></ins>

`SerializedRootSignatureSize`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-35 -->Size of the serialized root signature in bytes.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-35 --></ins>

`ppRootSignature`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-36 -->Output. Supply a referenced root signature interface on success.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-36 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-37 -->Optional input/output. The calling method passes this pointer through unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-37 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-38 -->Return `S_OK` on success or a failing `HRESULT` to stop reconstruction.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12createrootsignaturefunc:0:authored:edit-38 --></ins>

<a id="d3d12lookupstateobjectfunc"></a>

### D3D12LookupStateObjectFunc

#### Declaration

```cpp
typedef HRESULT(__stdcall* D3D12LookupStateObjectFunc) (
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    const D3D12_DATABASE_GROUP_KEY* pGroupKey,
    IUnknown** ppStateObject,
    void* pContext
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-39 -->Resolves an existing collection for `FindStateObjectDesc1`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-39 --></ins>

#### Parameters

[`pStateObjectKey`](#d3d12_database_state_object_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-40 -->Input. The stored collection’s state object key.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-40 --></ins>

[`pGroupKey`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-41 -->Input. A group naming the collection.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-41 --></ins>

`ppStateObject`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-42 -->Output. Supply a referenced interface for the matching live collection.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-42 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-43 -->Optional input/output. The calling method passes this pointer through unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-43 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-44 -->Return `S_OK` with the collection or a failing `HRESULT`. The find method propagates a failure and returns `DXGI_ERROR_NOT_FOUND` if the callback succeeds with a null output.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12lookupstateobjectfunc:0:authored:edit-44 --></ins>

<a id="d3d12enumeratepipelinestatefunc"></a>

### D3D12EnumeratePipelineStateFunc

#### Declaration

```cpp
typedef BOOL(__stdcall* D3D12EnumeratePipelineStateFunc) (
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_DATABASE_PIPELINE_STATE_KEY* pPipelineStateKey,
    void* pContext
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-46 -->`EnumeratePipelineStates` calls this function once per enumerated description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-46 --></ins>

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-47 -->Input. The group keys associated with this description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-47 --></ins>

`pVersions`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-48 -->Input. The version of each group in `pGroupKeys`, in the same order.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-48 --></ins>

`NumGroupKeys`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-49 -->The number of elements in each array.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-49 --></ins>

[`pPipelineStateKey`](#d3d12_database_pipeline_state_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-50 -->Input. The content key of this pipeline state description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-50 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-51 -->Optional input/output. The calling method passes this pointer through unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-51 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-52 -->Return `TRUE` to continue or `FALSE` to stop enumeration.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratepipelinestatefunc:0:authored:edit-52 --></ins>

<a id="d3d12pipelinestatefunc1"></a>

### D3D12PipelineStateFunc1

#### Declaration

```cpp
typedef void(__stdcall* D3D12PipelineStateFunc1) (
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_DATABASE_PIPELINE_STATE_KEY* pPipelineStateKey,
    const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc,
    void* pContext
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-60 -->`FindPipelineStateDesc1` calls this function with the selected key and lookup results. `NumGroupKeys` is zero when group retrieval is suppressed.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-60 --></ins>

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-61 -->Input. The group keys associated with this description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-61 --></ins>

`pVersions`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-62 -->Input. The version of each group in `pGroupKeys`, in the same order.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-62 --></ins>

`NumGroupKeys`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-63 -->The number of elements in each array.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-63 --></ins>

[`pPipelineStateKey`](#d3d12_database_pipeline_state_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-64 -->Input. The content key of this pipeline state description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-64 --></ins>

[`pDesc`](pipeline-state.md#d3d12-pipeline-state-stream-desc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-65 -->Optional input. The reconstructed pipeline state stream description, or null when deserialization is suppressed.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-65 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-66 -->Optional input/output. The calling method passes this pointer through unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12pipelinestatefunc1:0:authored:edit-66 --></ins>

<a id="d3d12enumeratestateobjectfunc"></a>

### D3D12EnumerateStateObjectFunc

#### Declaration

```cpp
typedef BOOL(__stdcall* D3D12EnumerateStateObjectFunc) (
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    void* pContext
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-85 -->`EnumerateStateObjects` calls this function once per enumerated description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-85 --></ins>

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-86 -->Input. The group keys associated with this description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-86 --></ins>

`pVersions`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-87 -->Input. The version of each group in `pGroupKeys`, in the same order.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-87 --></ins>

`NumGroupKeys`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-88 -->The number of elements in each array.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-88 --></ins>

[`pStateObjectKey`](#d3d12_database_state_object_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-89 -->Input. The content key of this state object description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-89 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-90 -->Optional input/output. The calling method passes this pointer through unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-90 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-91 -->Return `TRUE` to continue or `FALSE` to stop enumeration.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12enumeratestateobjectfunc:0:authored:edit-91 --></ins>

<a id="d3d12stateobjectfunc1"></a>

### D3D12StateObjectFunc1

#### Declaration

```cpp
typedef void(__stdcall* D3D12StateObjectFunc1) (
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    const D3D12_STATE_OBJECT_DESC* pDesc,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pParentKey,
    const D3D12_DATABASE_GROUP_KEY* pParentGroupKey,
    void* pContext
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-99 -->`FindStateObjectDesc1` calls this function with the selected key and lookup results. `NumGroupKeys` is zero when group retrieval is suppressed.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-99 --></ins>

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-100 -->Input. The group keys associated with this description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-100 --></ins>

`pVersions`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-101 -->Input. The version of each group in `pGroupKeys`, in the same order.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-101 --></ins>

`NumGroupKeys`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-102 -->The number of elements in each array.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-102 --></ins>

[`pStateObjectKey`](#d3d12_database_state_object_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-103 -->Input. The content key of this state object description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-103 --></ins>

[`pDesc`](state-objects.md#d3d12_state_object_desc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-104 -->Optional input. The reconstructed state object description, or null when deserialization is suppressed.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-104 --></ins>

[`pParentKey`](#d3d12_database_state_object_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-105 -->Optional input. The parent state object key for an addition. Null without a parent or when deserialization is suppressed.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-105 --></ins>

[`pParentGroupKey`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-106 -->Optional input. A group naming that parent, when available. Null when deserialization is suppressed.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-106 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-107 -->Optional input/output. The calling method passes this pointer through unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectfunc1:0:authored:edit-107 --></ins>

<a id="d3d12stateobjectdependenciesfunc"></a>

### D3D12StateObjectDependenciesFunc

#### Declaration

```cpp
typedef void(__stdcall* D3D12StateObjectDependenciesFunc) (
    const D3D12_DATABASE_STATE_OBJECT_KEY* pParentStateObjectKey,
    UINT NumExistingCollections,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pExistingCollections,
    void* pContext
    );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-130 -->Receives the direct dependencies of the selected state object.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-130 --></ins>

#### Parameters

[`pParentStateObjectKey`](#d3d12_database_state_object_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-131 -->Optional input. The parent key for an addition, otherwise null.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-131 --></ins>

`NumExistingCollections`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-132 -->Number of distinct existing collections referenced by the description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-132 --></ins>

[`pExistingCollections`](#d3d12_database_state_object_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-133 -->Input. An array of `NumExistingCollections` state object keys.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-133 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-134 -->Optional input/output. The calling method passes this pointer through unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12stateobjectdependenciesfunc:0:authored:edit-134 --></ins>

<a id="database-factory"></a>

## Database factory and files

<ins><!-- d3d12-review-inline:begin:sodb-input:factory-retrieval:0:authored:migration-b388ced7853cd8ea-0 -->`ID3D12StateObjectDatabaseFactory` and `ID3D12StateObjectDatabase` derive from
`IUnknown`. Retrieve the factory with
[`D3D12GetInterface`](devices-and-capabilities.md#d3d12getinterface), passing
`CLSID_D3D12StateObjectFactory`
(`54e1c9f3-1303-4112-bf8e-7bf2bb606a73`) and the
`ID3D12StateObjectDatabaseFactory` interface identifier. The class identifier
and the interface name differ. Include `initguid.h` before `d3d12.h` when
instantiating this GUID in a translation unit.<!-- d3d12-review-inline:end:sodb-input:factory-retrieval:0:authored:migration-b388ced7853cd8ea-0 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-factory:13:authored:edit-621 -->`ID3D12StateObjectDatabaseFactory1` derives from `ID3D12StateObjectDatabaseFactory`. The same `CLSID_D3D12StateObjectFactory` object supports both interfaces. [D3D12CompilerGetInterface](offline-compilation.md#d3d12compilergetinterface) also accepts this class identifier and either interface identifier.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-factory:13:authored:edit-621 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-interface:0:authored:edit-10 -->`ID3D12StateObjectDatabase1` derives from `ID3D12StateObjectDatabase`. An application can obtain it by calling `QueryInterface` on the database returned by [CreateStateObjectDatabaseFromFile](#id3d12stateobjectdatabasefactory-createstateobjectdatabasefromfile).<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-interface:0:authored:edit-10 --></ins>

<a id="d3d12_state_object_database_flags"></a>

### D3D12_STATE_OBJECT_DATABASE_FLAGS

```cpp
typedef enum D3D12_STATE_OBJECT_DATABASE_FLAGS
{
    D3D12_STATE_OBJECT_DATABASE_FLAG_NONE = 0x0,
    D3D12_STATE_OBJECT_DATABASE_FLAG_READ_ONLY = 0x1,
} D3D12_STATE_OBJECT_DATABASE_FLAGS;
```

<ins><!-- d3d12-review-inline:begin:sodb-input:file-mode-contract:0:authored:migration-fb920cab6da52071-0 -->`D3D12_STATE_OBJECT_DATABASE_FLAG_NONE` requests a writable database: create a
new database file or open an existing valid database.
`D3D12_STATE_OBJECT_DATABASE_FLAG_READ_ONLY` opens an existing valid database
for reading. It must not create or update the database. Unsupported flag bits
are invalid.<!-- d3d12-review-inline:end:sodb-input:file-mode-contract:0:authored:migration-fb920cab6da52071-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:file-mode-contract:1:authored:migration-a87ad15717a4f45f-0 -->The returned database object's COM lifetime controls the open database state.
Releasing the caller's factory reference does not invalidate a returned database. Callers retain
ownership of the filename buffer and can release it after creation returns.
`SetApplicationDesc`, `StorePipelineStateDesc` and `StoreStateObjectDesc` on a
read-only database return `DXGI_ERROR_ACCESS_DENIED`.<!-- d3d12-review-inline:end:sodb-input:file-mode-contract:1:authored:migration-a87ad15717a4f45f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:file-mode-contract:2:authored:migration-c3dada15c3f93047-0 -->Opening can fail because a required existing file is missing, file access is
denied, the database is corrupt or its format is unsupported, the flags are
invalid, the requested interface is unsupported, or allocation fails. These
conditions produce a failing `HRESULT`. No single mapping from these conditions
to filesystem error codes is guaranteed.<!-- d3d12-review-inline:end:sodb-input:file-mode-contract:2:authored:migration-c3dada15c3f93047-0 --></ins>

<a id="d3d12_state_object_database_desc"></a>

### D3D12_STATE_OBJECT_DATABASE_DESC

```cpp
typedef struct D3D12_STATE_OBJECT_DATABASE_DESC
{
    D3D12_STATE_OBJECT_DATABASE_FLAGS Flags;
    D3D12_JOURNAL_MODE JournalMode;
    UINT BusyTimeoutMs;
} D3D12_STATE_OBJECT_DATABASE_DESC;
```

#### Members

[`Flags`](#d3d12_state_object_database_flags)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-options:0:authored:edit-621 -->Selects writable or read-only access.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-options:0:authored:edit-621 --></ins>

[`JournalMode`](#d3d12_journal_mode)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-options:1:authored:edit-621 -->Requested journal mode. For read-only access the application must specify `D3D12_JOURNAL_MODE_DEFAULT`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-options:1:authored:edit-621 --></ins>

`BusyTimeoutMs`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-options:2:authored:edit-621 -->The timeout in milliseconds for waiting on database locks. Zero disables the busy handler.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-options:2:authored:edit-621 --></ins>

<a id="id3d12stateobjectdatabasefactory-createstateobjectdatabasefromfile"></a>

### ID3D12StateObjectDatabaseFactory::CreateStateObjectDatabaseFromFile

#### Declaration

```cpp
HRESULT CreateStateObjectDatabaseFromFile( LPCWSTR pDatabaseFile, D3D12_STATE_OBJECT_DATABASE_FLAGS flags, REFIID riid, void** ppvStateObjectDatabase );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:sodb-input:behavior-CreateStateObjectDatabaseFromFile:0:authored:migration-95d1a2b26ae96a9b-0 -->Creates or opens a state object database file in the selected access mode.<!-- d3d12-review-inline:end:sodb-input:behavior-CreateStateObjectDatabaseFromFile:0:authored:migration-95d1a2b26ae96a9b-0 --></ins>

#### Parameters

`pDatabaseFile`

(`LPCWSTR`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:parameters-CreateStateObjectDatabaseFromFile:1:authored:migration-f0c786496ffaf148-0 -->Required pointer to a valid null-terminated wide character database filename.
The filename buffer must remain readable for the duration of the call.<!-- d3d12-review-inline:end:sodb-input:parameters-CreateStateObjectDatabaseFromFile:1:authored:migration-f0c786496ffaf148-0 --></ins>

`flags`

(`D3D12_STATE_OBJECT_DATABASE_FLAGS`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:parameters-CreateStateObjectDatabaseFromFile:3:authored:migration-41c6d9efa4af5a50-0 -->Selects the [file access mode](#d3d12_state_object_database_flags). A read-only
open requires an existing valid database. It does not create one.<!-- d3d12-review-inline:end:sodb-input:parameters-CreateStateObjectDatabaseFromFile:3:authored:migration-41c6d9efa4af5a50-0 --></ins>

`riid`

(`REFIID`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:parameters-CreateStateObjectDatabaseFromFile:5:authored:migration-89328d2dd19c9015-0 -->Identifies the requested supported interface on the returned database.<!-- d3d12-review-inline:end:sodb-input:parameters-CreateStateObjectDatabaseFromFile:5:authored:migration-89328d2dd19c9015-0 --></ins>

`ppvStateObjectDatabase`

(`void**`, output) <ins><!-- d3d12-review-inline:begin:sodb-input:parameters-CreateStateObjectDatabaseFromFile:7:authored:migration-908826314b5a3a83-0 -->Required writable pointer to receive the requested COM interface. On success,
the caller owns that interface reference and releases it under the usual COM
rules.<!-- d3d12-review-inline:end:sodb-input:parameters-CreateStateObjectDatabaseFromFile:7:authored:migration-908826314b5a3a83-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:sodb-input:returns-CreateStateObjectDatabaseFromFile:0:authored:migration-9b0142d7bba7dcc7-0 -->Successful creation or opening returns `S_OK`. An unsupported requested
interface returns `E_NOINTERFACE`. File, format, access, flag and allocation
failures return a failing `HRESULT` as described in the
[file contract](#d3d12_state_object_database_flags). Only a successful call
conveys a usable returned database reference. No `S_FALSE` null output probe or
universal failure-time output initialization is specified.<!-- d3d12-review-inline:end:sodb-input:returns-CreateStateObjectDatabaseFromFile:0:authored:migration-9b0142d7bba7dcc7-0 --></ins>

<a id="id3d12stateobjectdatabasefactory1-createstateobjectdatabasefromfile1"></a>

### ID3D12StateObjectDatabaseFactory1::CreateStateObjectDatabaseFromFile1

#### Declaration

```cpp
HRESULT CreateStateObjectDatabaseFromFile1(
    LPCWSTR pDatabaseFile,
    const D3D12_STATE_OBJECT_DATABASE_DESC* pDesc,
    ID3D12InfoQueue* pInfoQueue,
    REFIID riid,
    void** ppvStateObjectDatabase);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-factory:3:authored:edit-621 -->Creates or opens a state object database with explicit journal and timeout settings.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-factory:3:authored:edit-621 --></ins>

#### Parameters

`pDatabaseFile`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-factory:4:authored:edit-621 -->The null-terminated path of the database file. A writable open can create the file. A read-only open requires an existing database.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-factory:4:authored:edit-621 --></ins>

[`pDesc`](#d3d12_state_object_database_desc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-factory:5:authored:edit-621 -->Input. The required access, journal and timeout settings.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-factory:5:authored:edit-621 --></ins>

[`pInfoQueue`](diagnostics.md#debug-messages)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-diagnostics:6:authored:edit-621 -->Optional input. The database retains a reference to this queue and uses it for `D3D12_MESSAGE_CATEGORY_STATE_OBJECT_DATABASE` messages, including diagnostics during opening.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-diagnostics:6:authored:edit-621 --></ins>

`riid`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-factory:7:authored:edit-621 -->The interface identifier requested for the database, such as `IID_ID3D12StateObjectDatabase1`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-factory:7:authored:edit-621 --></ins>

`ppvStateObjectDatabase`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-factory:8:authored:edit-621 -->Output. Receives the requested interface on success. The caller owns the returned reference.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-factory:8:authored:edit-621 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-factory:9:authored:edit-621 -->The method returns `S_OK` on success. It returns `E_INVALIDARG` for a null description, invalid flags or a nondefault journal mode with read-only access. It returns `E_NOINTERFACE` for an unsupported database interface.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-factory:9:authored:edit-621 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-diagnostics:10:authored:edit-621 -->If a writable open obtains only read access, the method returns `DXGI_ERROR_ACCESS_DENIED`. The runtime sends `D3D12_MESSAGE_ID_SODB_DATABASE_OPENED_READ_ONLY` with error severity to the supplied queue.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-diagnostics:10:authored:edit-621 --></ins>

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:backlog-sodb-diagnostics:11:authored:edit-621 -->The method returns `DXGI_ERROR_CACHE_CORRUPT` for an incorrect [`PRAGMA application_id`](state-object-database-format.md#published-sql-schema) or an unsupported schema version. It returns `DXGI_ERROR_UNSUPPORTED` for an unrecognized feature with a [reject policy](#enumeration-and-dependencies). Other file and allocation failures produce a failing `HRESULT`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:backlog-sodb-diagnostics:11:authored:edit-621 --></ins>

<a id="database-metadata-methods"></a>

## Database metadata methods

<a id="id3d12stateobjectdatabase-setapplicationdesc"></a>

### ID3D12StateObjectDatabase::SetApplicationDesc

#### Declaration

```cpp
HRESULT SetApplicationDesc( const D3D12_APPLICATION_DESC* pApplicationDesc);
```

#### Behavior

Set or update the Application Desc stored in the database.  This should be updated whenever the application version or engine version changes.

#### Parameters

`pApplicationDesc`

(`const D3D12_APPLICATION_DESC*`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:SetApplicationDesc-parameters:1 -->Required readable pointer to the application description to store in the
database. Its referenced strings must remain readable for the duration of the
call. See [`D3D12_APPLICATION_DESC`](#d3d12_application_desc).<!-- d3d12-review-inline:end:sodb-input:SetApplicationDesc-parameters:1 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:sodb-input:returns-SetApplicationDesc:0:authored:migration-93e13e503f1808d4-0 -->Successful storage returns `S_OK`. The database copies the description's string
and value data into storage; caller buffers need only remain valid during the
call. Null `pApplicationDesc`, null/empty `pExeFilename`, or null/empty `pName`
returns `E_INVALIDARG`. Read-only storage returns `DXGI_ERROR_ACCESS_DENIED`.<!-- d3d12-review-inline:end:sodb-input:returns-SetApplicationDesc:0:authored:migration-93e13e503f1808d4-0 --></ins>

<a id="id3d12stateobjectdatabase-getapplicationdesc"></a>

### ID3D12StateObjectDatabase::GetApplicationDesc

#### Declaration

```cpp
HRESULT GetApplicationDesc( D3D12ApplicationDescFunc CallbackFunc, void* pContext);
```

#### Behavior

Retrieves the `D3D12_APPLICATION_DESC` from the database.

#### Parameters

`CallbackFunc`

(`D3D12ApplicationDescFunc`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:GetApplicationDesc-parameters:1 -->Required nonnull callback function pointer that receives the stored application
description. The callback must remain callable until this method returns.<!-- d3d12-review-inline:end:sodb-input:GetApplicationDesc-parameters:1 --></ins>

`pContext`

(`void*`, optional input/output) <ins><!-- d3d12-review-inline:begin:sodb-input:GetApplicationDesc-parameters:3 -->An application specified context pointer passed unchanged to the callback.
The caller retains ownership and must keep any context used by the callback
valid until this method returns.<!-- d3d12-review-inline:end:sodb-input:GetApplicationDesc-parameters:3 --></ins>

#### Remarks

If no application desc was previously stored, this function returns `DXGI_ERROR_NOT_FOUND`.

#### Return values

<ins><!-- d3d12-review-inline:begin:sodb-input:returns-GetApplicationDesc:0:authored:migration-af40bb656e26cfac-0 -->Successful retrieval returns `S_OK` after invoking `CallbackFunc` with the
stored metadata and caller-supplied `pContext`. No stored metadata returns
`DXGI_ERROR_NOT_FOUND`. A null callback returns `E_INVALIDARG`.<!-- d3d12-review-inline:end:sodb-input:returns-GetApplicationDesc:0:authored:migration-af40bb656e26cfac-0 --></ins>

<a id="id3d12stateobjectdatabase1-setapplicationdesc1"></a>

### ID3D12StateObjectDatabase1::SetApplicationDesc1

#### Declaration

```cpp
HRESULT SetApplicationDesc1(
    const D3D12_APPLICATION_DESC* pApplicationDesc,
    REFGUID AppId);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-setapplicationdesc1:0:authored:edit-19 -->Sets the application metadata in a writable database. Version 2 stores only the description. If the database has no recorded application identifier, `GetApplicationDesc1` passes `GUID_NULL` to the callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-setapplicationdesc1:0:authored:edit-19 --></ins>

#### Parameters

[`pApplicationDesc`](#d3d12_application_desc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-setapplicationdesc1:0:authored:edit-20 -->Input. The description to store. `pExeFilename` and `pName` must point to nonempty strings.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-setapplicationdesc1:0:authored:edit-20 --></ins>

`AppId`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-setapplicationdesc1:0:authored:edit-21 -->Input. The application identifier. Use `GUID_NULL` for no identifier.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-setapplicationdesc1:0:authored:edit-21 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-setapplicationdesc1:0:authored:edit-22 -->The method returns `S_OK` on success, `E_INVALIDARG` for a null description or a missing or empty required string, or `DXGI_ERROR_ACCESS_DENIED` for a read-only database. It returns `DXGI_ERROR_INVALID_CALL` if the schema lacks application metadata.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-setapplicationdesc1:0:authored:edit-22 --></ins>

<a id="id3d12stateobjectdatabase1-getapplicationdesc1"></a>

### ID3D12StateObjectDatabase1::GetApplicationDesc1

#### Declaration

```cpp
HRESULT GetApplicationDesc1(
    D3D12ApplicationDescFunc1 CallbackFunc,
    void* pContext);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getapplicationdesc1:0:authored:edit-23 -->Retrieves the application description and identifier together.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getapplicationdesc1:0:authored:edit-23 --></ins>

#### Parameters

[`CallbackFunc`](#d3d12applicationdescfunc1)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getapplicationdesc1:0:authored:edit-24 -->Input. The application callback. It must not be null.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getapplicationdesc1:0:authored:edit-24 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getapplicationdesc1:0:authored:edit-25 -->Optional input/output. The application context passed to the callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getapplicationdesc1:0:authored:edit-25 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getapplicationdesc1:0:authored:edit-26 -->The method returns `S_OK` on success or `E_INVALIDARG` for a null callback. If no description is stored, the method returns `DXGI_ERROR_NOT_FOUND` without calling the callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getapplicationdesc1:0:authored:edit-26 --></ins>

<a id="pipeline-input-methods"></a>

## Pipeline state input methods

<a id="id3d12stateobjectdatabase-storepipelinestatedesc"></a>

### ID3D12StateObjectDatabase::StorePipelineStateDesc

#### Declaration

```cpp
HRESULT StorePipelineStateDesc( const void* pKey, UINT KeySize, UINT Version, const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc);
```

#### Behavior

Stores a Pipeline State Desc in the database by key.

#### Parameters

`pKey`

(`const void*`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:StorePipelineStateDesc-parameters:1 -->A required nonnull pointer to the object key bytes, readable for `KeySize` bytes during the call.<!-- d3d12-review-inline:end:sodb-input:StorePipelineStateDesc-parameters:1 --></ins>

`KeySize`

(`UINT`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:StorePipelineStateDesc-parameters:3 -->The nonzero size in bytes of `pKey`. Null or zero-size keys are invalid and do not enumerate objects.<!-- d3d12-review-inline:end:sodb-input:StorePipelineStateDesc-parameters:3 --></ins>

`Version`

(`UINT`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:StorePipelineStateDesc-parameters:5 -->The 32-bit version of the object being stored. The database author is expected to rev this version whenever the object description changes across revised databases. A different version cannot overwrite an entry in the same database; see the [key and version contract](#keys-and-versions).<!-- d3d12-review-inline:end:sodb-input:StorePipelineStateDesc-parameters:5 --></ins>

`pDesc`

(`const D3D12_PIPELINE_STATE_STREAM_DESC*`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:StorePipelineStateDesc-parameters:7 -->Required readable pointer to the pipeline state stream description. The description and all referenced bytecode, strings, arrays, subobjects and serialized data must remain valid for the duration of the call.<!-- d3d12-review-inline:end:sodb-input:StorePipelineStateDesc-parameters:7 --></ins>

#### Remarks

<ins><!-- d3d12-review-inline:begin:sodb-input:StorePipelineStateDesc-remarks:1:modified:source-d6dc15f940f4f593-0-0 -->For the explicit driver-independent storage form, substitute the following pipeline stream input<!-- d3d12-review-inline:end:sodb-input:StorePipelineStateDesc-remarks:1:modified:source-d6dc15f940f4f593-0-0 --></ins>:

- Root signatures: `ID3D12RootSignature` pointers must be replaced by `D3D12_SERIALIZED_ROOT_SIGNATURE_DESC`

These types do not have driver dependencies.

<ins><!-- d3d12-review-inline:begin:sodb-input:StorePipelineStateDesc-remarks:4 -->See [Driver-independent description forms](#storage-only-forms).<!-- d3d12-review-inline:end:sodb-input:StorePipelineStateDesc-remarks:4 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:sodb-input:store-pso-completion:0:authored:migration-1ab20eb013569f13-0 -->Successful storage, including an identical insertion under the same key/version,
returns `S_OK`. A different object version, canonical input description or object
kind under an existing key returns `DXGI_ERROR_ALREADY_EXISTS`, leaving the
existing entry unchanged. Read-only storage returns `DXGI_ERROR_ACCESS_DENIED`.
The stream and its referenced data are consumed during the call, not retained
as caller pointers. Parsing/storage failures are reported by `HRESULT`;
successful storage is not GPU or driver capability validation.<!-- d3d12-review-inline:end:sodb-input:store-pso-completion:0:authored:migration-1ab20eb013569f13-0 --></ins>

<a id="id3d12stateobjectdatabase-findpipelinestatedesc"></a>

### ID3D12StateObjectDatabase::FindPipelineStateDesc

#### Declaration

```cpp
HRESULT FindPipelineStateDesc( const void* pKey, UINT KeySize, D3D12PipelineStateFunc CallbackFunc, void* pContext);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:sodb-input:behavior-FindPipelineStateDesc:0:authored:migration-a7f3729d17e2c655-0 -->Calls `CallbackFunc` with the reconstructed PSO input for the specified key.<!-- d3d12-review-inline:end:sodb-input:behavior-FindPipelineStateDesc:0:authored:migration-a7f3729d17e2c655-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:sodb-input:FindPipelineStateDesc-parameters:0 -->`pKey`<!-- d3d12-review-inline:end:sodb-input:FindPipelineStateDesc-parameters:0 --></ins>

(`const void*`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:FindPipelineStateDesc-parameters:1 -->A required nonnull pointer to the object key bytes, readable for `KeySize` bytes during the call.<!-- d3d12-review-inline:end:sodb-input:FindPipelineStateDesc-parameters:1 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:FindPipelineStateDesc-parameters:2 -->`KeySize`<!-- d3d12-review-inline:end:sodb-input:FindPipelineStateDesc-parameters:2 --></ins>

(`UINT`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:FindPipelineStateDesc-parameters:3 -->The nonzero size in bytes of `pKey`. Null or zero-size keys are invalid and do not enumerate objects.<!-- d3d12-review-inline:end:sodb-input:FindPipelineStateDesc-parameters:3 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:FindPipelineStateDesc-parameters:4 -->`CallbackFunc`<!-- d3d12-review-inline:end:sodb-input:FindPipelineStateDesc-parameters:4 --></ins>

(`D3D12PipelineStateFunc`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:FindPipelineStateDesc-parameters:5 -->Required nonnull callback function pointer that receives the reconstructed description, key and stored object version. It must remain callable until this method returns.<!-- d3d12-review-inline:end:sodb-input:FindPipelineStateDesc-parameters:5 --></ins>

`pContext`

(`void*`, optional input/output) <ins><!-- d3d12-review-inline:begin:sodb-input:FindPipelineStateDesc-parameters:7 -->An application specified context pointer passed unchanged to the callback. The caller retains ownership and must keep any context used by the callback valid until this method returns.<!-- d3d12-review-inline:end:sodb-input:FindPipelineStateDesc-parameters:7 --></ins>

#### Remarks

`DXGI_ERROR_NOT_FOUND` is returned if an object with `pKey` is not found.

This method returns a compatible desc to what was stored, but may not be a bit exact match.  For example, <ins><!-- d3d12-review-inline:begin:sodb-input:FindPipelineStateDesc-remarks:1:modified:source-5d8e716e7f02de11-0-0 -->most<!-- d3d12-review-inline:end:sodb-input:FindPipelineStateDesc-remarks:1:modified:source-5d8e716e7f02de11-0-0 --></ins> structs in a pipeline stream have defaults implied by <ins><!-- d3d12-review-inline:begin:sodb-input:FindPipelineStateDesc-remarks:1:modified:source-5d8e716e7f02de11-0-1 -->their<!-- d3d12-review-inline:end:sodb-input:FindPipelineStateDesc-remarks:1:modified:source-5d8e716e7f02de11-0-1 --></ins> absence.  These structs may be present in the find with their default values.

#### Return values

<ins><!-- d3d12-review-inline:begin:sodb-input:find-pso-completion:0:authored:migration-a76a7507fbc75c55-0 -->The key must identify a PSO:
the PSO finder does not reinterpret a state object entry as a pipeline stream.
Successful retrieval returns `S_OK`. A missing PSO returns
`DXGI_ERROR_NOT_FOUND`. See [Reconstruction callbacks](#reconstruction-callbacks) and [Driver-independent description forms](#storage-only-forms).<!-- d3d12-review-inline:end:sodb-input:find-pso-completion:0:authored:migration-a76a7507fbc75c55-0 --></ins>

<a id="id3d12stateobjectdatabase1-storepipelinestatedesc1"></a>

### ID3D12StateObjectDatabase1::StorePipelineStateDesc1

#### Declaration

```cpp
HRESULT StorePipelineStateDesc1(
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-70 -->Stores one pipeline state description and its group mappings together. With no explicit groups, the database uses the content key as a group key with version zero. If any mapping conflicts, the database rolls back the changes made by this store, including any earlier mappings in the same call. An enclosing transaction remains active.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-70 --></ins>

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-71 -->Optional input. An array of group keys. Each key follows the [group uniqueness rules](#keys-and-versions).<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-71 --></ins>

`pVersions`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-72 -->Optional input. One version for each group in the same order.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-72 --></ins>

`NumGroupKeys`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-73 -->The number of elements in each array. Both arrays are required when this count is nonzero.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-73 --></ins>

[`pDesc`](pipeline-state.md#d3d12-pipeline-state-stream-desc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-74 -->Input. The [pipeline state stream description](#storage-only-forms) to store.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-74 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-75 -->The method returns `S_OK` for a successful store, including an identical mapping. It returns `DXGI_ERROR_ALREADY_EXISTS` for a conflicting mapping, `DXGI_ERROR_ACCESS_DENIED` for a read-only database or `E_INVALIDARG` for a missing required array.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storepipelinestatedesc1:0:authored:edit-75 --></ins>

<a id="d3d12_find_pipeline_state_desc_flags"></a>

### D3D12_FIND_PIPELINE_STATE_DESC_FLAGS

```cpp
typedef enum D3D12_FIND_PIPELINE_STATE_DESC_FLAGS
{
    D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NONE = 0x0,
    D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NO_GROUPS = 0x1,
    D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NO_DESERIALIZE = 0x2,
} D3D12_FIND_PIPELINE_STATE_DESC_FLAGS;
```

#### Constants

`D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NONE`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_find_pipeline_state_desc_flags:0:authored:edit-67 -->Return the group mappings and reconstruct the description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_find_pipeline_state_desc_flags:0:authored:edit-67 --></ins>

`D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NO_GROUPS`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_find_pipeline_state_desc_flags:0:authored:edit-68 -->Omit the group and version arrays for the selected description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_find_pipeline_state_desc_flags:0:authored:edit-68 --></ins>

`D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NO_DESERIALIZE`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_find_pipeline_state_desc_flags:0:authored:edit-69 -->Check that the description exists and pass a null description to the callback. The application must omit all reconstruction callbacks other than the result callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_find_pipeline_state_desc_flags:0:authored:edit-69 --></ins>

<a id="id3d12stateobjectdatabase1-findpipelinestatedesc1"></a>

### ID3D12StateObjectDatabase1::FindPipelineStateDesc1

#### Declaration

```cpp
HRESULT FindPipelineStateDesc1(
    const D3D12_DATABASE_GROUP_KEY* pGroupKey,
    const D3D12_DATABASE_PIPELINE_STATE_KEY* pPipelineStateKey,
    D3D12_FIND_PIPELINE_STATE_DESC_FLAGS Flags,
    D3D12PipelineStateFunc1 CallbackFunc,
    D3D12CreateRootSignatureFunc pfnCreateRootSignature,
    D3D12LookupRootSignatureFunc pfnLookupRootSignature,
    void* pContext);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-76 -->Looks up a pipeline state description by group or content key. By default the callback receives all groups, including when the application looked up just one group.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-76 --></ins>

#### Parameters

[`pGroupKey`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-77 -->Optional input. The group naming the pipeline state description. Supply exactly one of `pGroupKey` and `pPipelineStateKey`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-77 --></ins>

[`pPipelineStateKey`](#d3d12_database_pipeline_state_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-78 -->Optional input. The content key of the pipeline state description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-78 --></ins>

[`Flags`](#d3d12_find_pipeline_state_desc_flags)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-79 -->Selects which results to retrieve. The two flag bits can be combined.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-79 --></ins>

[`CallbackFunc`](#d3d12pipelinestatefunc1)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-80 -->Input. The application callback. It must not be null.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-80 --></ins>

[`pfnCreateRootSignature`](#d3d12createrootsignaturefunc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-81 -->Optional input. Creates live root signatures from serialized data. Without it, the description uses serialized root signatures.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-81 --></ins>

[`pfnLookupRootSignature`](#d3d12lookuprootsignaturefunc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-82 -->Optional input. Looks up live root signatures before creation. The application must also supply `pfnCreateRootSignature` when it supplies this callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-82 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-83 -->Optional input/output. The database passes this pointer to every callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-83 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-84 -->The method returns `S_OK` on success or `DXGI_ERROR_NOT_FOUND` for a missing entry or an entry [skipped by feature filtering](#enumeration-and-dependencies). It returns `E_INVALIDARG` for both keys or neither key, a null result callback, unknown flag bits or an invalid combination of flags and callbacks. Reconstruction can also fail with an error from a supplied callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findpipelinestatedesc1:0:authored:edit-84 --></ins>

<a id="state-object-input-methods"></a>

## State object input methods

<a id="id3d12stateobjectdatabase-storestateobjectdesc"></a>

### ID3D12StateObjectDatabase::StoreStateObjectDesc

#### Declaration

```cpp
HRESULT StoreStateObjectDesc( const void* pKey, UINT KeySize, UINT Version, const D3D12_STATE_OBJECT_DESC* pDesc, const void* pStateObjectToGrowFromKey, UINT StateObjectToGrowFromKeySize);
```

#### Behavior

Stores a State Object Desc in the database by key.

#### Parameters

`pKey`

(`const void*`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-parameters:1 -->A required nonnull pointer to the object key bytes, readable for `KeySize` bytes during the call.<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-parameters:1 --></ins>

`KeySize`

(`UINT`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-parameters:3 -->The nonzero size in bytes of `pKey`. Null or zero-size keys are invalid and do not enumerate objects.<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-parameters:3 --></ins>

`Version`

(`UINT`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-parameters:5 -->The 32-bit version of the object being stored. The database author is expected to rev this version whenever the object description changes across revised databases. A different version cannot overwrite an entry in the same database; see the [key and version contract](#keys-and-versions).<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-parameters:5 --></ins>

`pDesc`

(`const D3D12_STATE_OBJECT_DESC*`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-parameters:7 -->Required readable pointer to the state object description or state object additions. The description and all referenced bytecode, strings, arrays, subobjects and serialized data must remain valid for the duration of the call.<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-parameters:7 --></ins>

`pStateObjectToGrowFromKey`

(`const void*`, optional input) <ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-parameters:9 -->A key identifying the already stored base state object to which this description adds. Pass `nullptr` with size zero when there is no base object. Otherwise the key must be nonnull, nonempty and readable for the specified size during the call.<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-parameters:9 --></ins>

`StateObjectToGrowFromKeySize`

(`UINT`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-parameters:11 -->The size in bytes of `pStateObjectToGrowFromKey`; zero for the no-parent case.<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-parameters:11 --></ins>

#### Remarks

<ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-remarks:1 -->For the explicit driver-independent storage form, substitute the following state object inputs:<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-remarks:1 --></ins>

- <ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-remarks:2:modified:section-pass-roots -->Root signatures: `ID3D12RootSignature` pointers must be replaced by
  [`D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE`](#d3d12_global_serialized_root_signature)
  with `D3D12_STATE_SUBOBJECT_TYPE_GLOBAL_SERIALIZED_ROOT_SIGNATURE`, or
  [`D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE`](#d3d12_local_serialized_root_signature)
  with `D3D12_STATE_SUBOBJECT_TYPE_LOCAL_SERIALIZED_ROOT_SIGNATURE`.<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-remarks:2:modified:section-pass-roots --></ins>
- <ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-remarks:2:modified:section-pass-collections -->Existing Collections: `ID3D12StateObject` pointers embedded in the desc must be replaced by `D3D12_EXISTING_COLLECTION_BY_KEY_DESC`.<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-remarks:2:modified:section-pass-collections --></ins>
- <ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-remarks:2:modified:section-pass-parent -->Parents are referred to by key instead of by `ID3D12StateObject` pointer.<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-remarks:2:modified:section-pass-parent --></ins>

These types do not have driver dependencies.

<ins><!-- d3d12-review-inline:begin:sodb-input:StoreStateObjectDesc-remarks:4 -->See [Driver-independent description forms](#storage-only-forms).<!-- d3d12-review-inline:end:sodb-input:StoreStateObjectDesc-remarks:4 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:sodb-input:completion-StoreStateObjectDesc:0:authored:migration-b072588b70238641-0 -->Successful storage, including an identical insertion under the same key/version,
returns `S_OK`. A different object version, canonical input description or object
kind under an existing key returns `DXGI_ERROR_ALREADY_EXISTS`, leaving the
existing entry unchanged. Read-only storage returns `DXGI_ERROR_ACCESS_DENIED`.
The description and all reachable input data are consumed during the call.
Parent and existing-collection keys identify already stored state object inputs,
not live COM pointers. An unrelated PSO cannot satisfy those dependencies.
See [Restoring stored input graphs](#restoring-stored-input-graphs).<!-- d3d12-review-inline:end:sodb-input:completion-StoreStateObjectDesc:0:authored:migration-b072588b70238641-0 --></ins>

<a id="id3d12stateobjectdatabase-findstateobjectdesc"></a>

### ID3D12StateObjectDatabase::FindStateObjectDesc

#### Declaration

```cpp
HRESULT FindStateObjectDesc( const void* pKey, UINT KeySize, D3D12StateObjectFunc CallbackFunc, void* pContext);
```

#### Behavior

Calls a supplied callback function with the state object description for a specified key.

#### Parameters

`pKey`

(`const void*`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:FindStateObjectDesc-parameters:1 -->A required nonnull pointer to the object key bytes, readable for `KeySize` bytes during the call.<!-- d3d12-review-inline:end:sodb-input:FindStateObjectDesc-parameters:1 --></ins>

`KeySize`

(`UINT`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:FindStateObjectDesc-parameters:3 -->The nonzero size in bytes of `pKey`. Null or zero-size keys are invalid and do not enumerate objects.<!-- d3d12-review-inline:end:sodb-input:FindStateObjectDesc-parameters:3 --></ins>

`CallbackFunc`

(`D3D12StateObjectFunc`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:FindStateObjectDesc-parameters:5 -->Required nonnull callback function pointer that receives the reconstructed description, key and stored object version. It must remain callable until this method returns.<!-- d3d12-review-inline:end:sodb-input:FindStateObjectDesc-parameters:5 --></ins>

`pContext`

(`void*`, optional input/output) <ins><!-- d3d12-review-inline:begin:sodb-input:FindStateObjectDesc-parameters:7 -->An application specified context pointer passed unchanged to the callback. The caller retains ownership and must keep any context used by the callback valid until this method returns.<!-- d3d12-review-inline:end:sodb-input:FindStateObjectDesc-parameters:7 --></ins>

#### Remarks

`DXGI_ERROR_NOT_FOUND` is returned if an object with `pKey` is not found.

This method returns a compatible desc to what was stored, but may not be a bit exact match.  For example, <ins><!-- d3d12-review-inline:begin:sodb-input:FindStateObjectDesc-remarks:1:modified:source-8fd2fbbb98a7dc14-0-0 -->most<!-- d3d12-review-inline:end:sodb-input:FindStateObjectDesc-remarks:1:modified:source-8fd2fbbb98a7dc14-0-0 --></ins> structs in a State Object Desc have defaults implied by <ins><!-- d3d12-review-inline:begin:sodb-input:FindStateObjectDesc-remarks:1:modified:source-8fd2fbbb98a7dc14-0-1 -->their<!-- d3d12-review-inline:end:sodb-input:FindStateObjectDesc-remarks:1:modified:source-8fd2fbbb98a7dc14-0-1 --></ins> absence.  These structs may be present in the find results with their default values. Also, objects such as arrays or subobjects may not appear in the same order as they were stored where the order has no meaning.

#### Return values

<ins><!-- d3d12-review-inline:begin:sodb-input:completion-FindStateObjectDesc:0:authored:migration-60e6a84a8a4ff539-0 -->Successful retrieval returns `S_OK` after invoking `CallbackFunc`. A missing
state object returns `DXGI_ERROR_NOT_FOUND`. A PSO key is not reinterpreted as a
state object description. The callback receives the stored object version and
the growth parent key/size, or no parent for an ordinary creation description.
The callback's description can contain driver-independent root signature and
existing-collection-by-key forms; [restore dependencies and substitute API objects](#restoring-stored-input-graphs)
before actual creation. Borrowed reconstruction buffers are transient.<!-- d3d12-review-inline:end:sodb-input:completion-FindStateObjectDesc:0:authored:migration-60e6a84a8a4ff539-0 --></ins>

<a id="id3d12stateobjectdatabase1-storestateobjectdesc1"></a>

### ID3D12StateObjectDatabase1::StoreStateObjectDesc1

#### Declaration

```cpp
HRESULT StoreStateObjectDesc1(
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_STATE_OBJECT_DESC* pDesc,
    const D3D12_DATABASE_GROUP_KEY* pStateObjectToGrowFromGroupKey,
    IUnknown* pCreatedObject,
    IUnknown* pStateObjectToGrowFrom);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-111 -->Stores one state object description and its group mappings together. With no explicit groups, the database uses the content key as a group key with version zero. If any mapping conflicts, the database rolls back the changes made by this store, including any earlier mappings in the same call. An enclosing transaction remains active.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-111 --></ins>

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-112 -->Optional input. An array of group keys. Each key follows the [group uniqueness rules](#keys-and-versions).<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-112 --></ins>

`pVersions`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-113 -->Optional input. One version for each group in the same order.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-113 --></ins>

`NumGroupKeys`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-114 -->The number of elements in each array. Both arrays are required when this count is nonzero.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-114 --></ins>

[`pDesc`](state-objects.md#d3d12_state_object_desc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-115 -->Input. The [state object description](#storage-only-forms) to store. For an addition, supply the additions to the parent. [`D3D12_EXISTING_COLLECTION_BY_KEY_DESC`](#d3d12_existing_collection_by_key_desc) identifies a collection by group key. The application can instead supply a live existing collection if a previous store associated its database key with the object. The store fails if that association is missing.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-115 --></ins>

[`pStateObjectToGrowFromGroupKey`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-116 -->Optional input. For an addition, the group of the stored parent. Supply either this key or `pStateObjectToGrowFrom`, not both.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-116 --></ins>

`pCreatedObject`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-117 -->Optional input. The object created from this description. To cache its database key for later stores, the object must expose `ID3D12Object`. The method does not report a failure to save the key as private data on the object.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-117 --></ins>

`pStateObjectToGrowFrom`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-118 -->Optional input. The parent object associated with a previous store. For a creation without a parent, omit both parent inputs.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-118 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-119 -->The method returns `S_OK` for a successful store, including an identical mapping. It returns `DXGI_ERROR_ALREADY_EXISTS` for a conflicting mapping, `DXGI_ERROR_ACCESS_DENIED` for a read-only database or `E_INVALIDARG` for a missing required array. Supplying both parent inputs or a parent object without an associated database key also returns `E_INVALIDARG`. When writing a version 2 database, the method returns `DXGI_ERROR_NOT_FOUND` if the parent group is missing.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-storestateobjectdesc1:0:authored:edit-119 --></ins>

<a id="d3d12_find_state_object_desc_flags"></a>

### D3D12_FIND_STATE_OBJECT_DESC_FLAGS

```cpp
typedef enum D3D12_FIND_STATE_OBJECT_DESC_FLAGS
{
    D3D12_FIND_STATE_OBJECT_DESC_FLAG_NONE = 0x0,
    D3D12_FIND_STATE_OBJECT_DESC_FLAG_NO_GROUPS = 0x1,
    D3D12_FIND_STATE_OBJECT_DESC_FLAG_NO_DESERIALIZE = 0x2,
} D3D12_FIND_STATE_OBJECT_DESC_FLAGS;
```

#### Constants

`D3D12_FIND_STATE_OBJECT_DESC_FLAG_NONE`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_find_state_object_desc_flags:0:authored:edit-108 -->Return the group mappings and reconstruct the description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_find_state_object_desc_flags:0:authored:edit-108 --></ins>

`D3D12_FIND_STATE_OBJECT_DESC_FLAG_NO_GROUPS`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_find_state_object_desc_flags:0:authored:edit-109 -->Omit the group and version arrays for the selected description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_find_state_object_desc_flags:0:authored:edit-109 --></ins>

`D3D12_FIND_STATE_OBJECT_DESC_FLAG_NO_DESERIALIZE`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_find_state_object_desc_flags:0:authored:edit-110 -->Check that the description exists and pass a null description to the callback. The application must omit all reconstruction callbacks other than the result callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_find_state_object_desc_flags:0:authored:edit-110 --></ins>

<a id="id3d12stateobjectdatabase1-findstateobjectdesc1"></a>

### ID3D12StateObjectDatabase1::FindStateObjectDesc1

#### Declaration

```cpp
HRESULT FindStateObjectDesc1(
    const D3D12_DATABASE_GROUP_KEY* pGroupKey,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    D3D12_FIND_STATE_OBJECT_DESC_FLAGS Flags,
    D3D12StateObjectFunc1 CallbackFunc,
    D3D12LookupStateObjectFunc pfnLookupStateObject,
    D3D12CreateRootSignatureFunc pfnCreateRootSignature,
    D3D12LookupRootSignatureFunc pfnLookupRootSignature,
    void* pContext);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-120 -->Looks up a state object description by group or content key. By default the callback receives all groups, including when the application looked up just one group.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-120 --></ins>

#### Parameters

[`pGroupKey`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-121 -->Optional input. The group naming the state object description. Supply exactly one of `pGroupKey` and `pStateObjectKey`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-121 --></ins>

[`pStateObjectKey`](#d3d12_database_state_object_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-122 -->Optional input. The content key of the state object description.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-122 --></ins>

[`Flags`](#d3d12_find_state_object_desc_flags)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-123 -->Selects which results to retrieve. The two flag bits can be combined.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-123 --></ins>

[`CallbackFunc`](#d3d12stateobjectfunc1)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-124 -->Input. The application callback. It must not be null.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-124 --></ins>

[`pfnLookupStateObject`](#d3d12lookupstateobjectfunc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-125 -->Optional input. Resolves existing collections to live objects. Without it, reconstruction uses references by key.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-125 --></ins>

[`pfnCreateRootSignature`](#d3d12createrootsignaturefunc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-126 -->Optional input. Creates live root signatures from serialized data. Without it, the description uses serialized root signatures.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-126 --></ins>

[`pfnLookupRootSignature`](#d3d12lookuprootsignaturefunc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-127 -->Optional input. Looks up live root signatures before creation. The application must also supply `pfnCreateRootSignature` when it supplies this callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-127 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-128 -->Optional input/output. The database passes this pointer to every callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-128 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-129 -->The method returns `S_OK` on success or `DXGI_ERROR_NOT_FOUND` for a missing entry or an entry [skipped by feature filtering](#enumeration-and-dependencies). It returns `E_INVALIDARG` for both keys or neither key, a null result callback, unknown flag bits or an invalid combination of flags and callbacks. Reconstruction can also fail with an error from a supplied callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-findstateobjectdesc1:0:authored:edit-129 --></ins>

<a id="id3d12stateobjectdatabase-findobjectversion"></a>

### ID3D12StateObjectDatabase::FindObjectVersion

#### Declaration

```cpp
HRESULT FindObjectVersion( const void* pKey, UINT KeySize, UINT* pVersion);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:sodb-input:behavior-FindObjectVersion:0:modified:migration-69b55691de1fa2f7-0 -->Retrieves the version number of a stored object. This can be queried for any
object type stored.<!-- d3d12-review-inline:end:sodb-input:behavior-FindObjectVersion:0:modified:migration-69b55691de1fa2f7-0 --></ins>

#### Parameters

`pKey`

(`const void*`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:FindObjectVersion-arguments:1 -->A required nonnull pointer to the object key bytes, readable for `KeySize` bytes during the call.<!-- d3d12-review-inline:end:sodb-input:FindObjectVersion-arguments:1 --></ins>

`KeySize`

(`UINT`, input) <ins><!-- d3d12-review-inline:begin:sodb-input:FindObjectVersion-arguments:3 -->The nonzero size in bytes of `pKey`. Null or zero-size keys are invalid and do not enumerate objects.<!-- d3d12-review-inline:end:sodb-input:FindObjectVersion-arguments:3 --></ins>

`pVersion`

(`UINT*`, output) <ins><!-- d3d12-review-inline:begin:sodb-input:FindObjectVersion-arguments:5:modified:source-d979136e93b0b15b-0-0 -->Required writable pointer to caller-owned storage, valid for the duration of the call. On success it receives the stored object's 32-bit version. No value is specified on failure<!-- d3d12-review-inline:end:sodb-input:FindObjectVersion-arguments:5:modified:source-d979136e93b0b15b-0-0 --></ins>.

#### Remarks

`DXGI_ERROR_NOT_FOUND` is returned if an object with `pKey` is not found.

<ins><!-- d3d12-review-inline:begin:sodb-input:FindObjectVersion-remarks:1 -->Keys must be unique in the database, but are not required to be derived from the
object contents. Whenever object contents change for a given key across revised
databases, rev the version number; this does not overwrite the existing
database entry. This method can be used to determine if an entry is in the
database.<!-- d3d12-review-inline:end:sodb-input:FindObjectVersion-remarks:1 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:sodb-input:completion-FindObjectVersion:0:authored:migration-5fd49c4bb107d8d1-0 -->Successful lookup returns `S_OK` and writes the 32-bit stored object version
to caller-owned `pVersion`, for either a PSO or a state object. Missing entries
return `DXGI_ERROR_NOT_FOUND`. No version value is specified on failure.<!-- d3d12-review-inline:end:sodb-input:completion-FindObjectVersion:0:authored:migration-5fd49c4bb107d8d1-0 --></ins>

<a id="enumeration-and-dependencies"></a>

## Enumeration and dependencies

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-filtering:0:authored:edit-45 -->When the database reader does not recognize a feature or its version, the feature’s policy determines whether to reject the database, skip affected entries or ignore the feature. Enumeration omits entries marked for skipping. Counts include them. Both find methods on `ID3D12StateObjectDatabase1` return `DXGI_ERROR_NOT_FOUND` for a skipped entry, even with `NO_DESERIALIZE`. `GetStateObjectDependencies` can report keys for skipped entries.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-filtering:0:authored:edit-45 --></ins>

<a id="id3d12stateobjectdatabase1-getpipelinestatedesccount"></a>

### ID3D12StateObjectDatabase1::GetPipelineStateDescCount

#### Declaration

```cpp
HRESULT GetPipelineStateDescCount( UINT* pCount);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getpipelinestatedesccount:0:authored:edit-53 -->Counts distinct pipeline state keys referenced by groups, before enumeration filters entries for unsupported features.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getpipelinestatedesccount:0:authored:edit-53 --></ins>

#### Parameters

`pCount`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getpipelinestatedesccount:0:authored:edit-54 -->Output. The number of distinct descriptions. Multiple groups that name one description contribute one to the count.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getpipelinestatedesccount:0:authored:edit-54 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getpipelinestatedesccount:0:authored:edit-55 -->The method returns `S_OK` on success or `E_INVALIDARG` if `pCount` is null.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getpipelinestatedesccount:0:authored:edit-55 --></ins>

<a id="id3d12stateobjectdatabase1-enumeratepipelinestates"></a>

### ID3D12StateObjectDatabase1::EnumeratePipelineStates

#### Declaration

```cpp
HRESULT EnumeratePipelineStates(
    D3D12EnumeratePipelineStateFunc CallbackFunc,
    void* pContext);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-enumeratepipelinestates:0:authored:edit-56 -->Visits the stored pipeline state descriptions by key without reconstructing them. Each callback receives all the groups for one key.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-enumeratepipelinestates:0:authored:edit-56 --></ins>

#### Parameters

[`CallbackFunc`](#d3d12enumeratepipelinestatefunc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-enumeratepipelinestates:0:authored:edit-57 -->Input. The application callback. It must not be null.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-enumeratepipelinestates:0:authored:edit-57 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-enumeratepipelinestates:0:authored:edit-58 -->Optional input/output. The application context passed to the callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-enumeratepipelinestates:0:authored:edit-58 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-enumeratepipelinestates:0:authored:edit-59 -->The method returns `S_OK` on success or `E_INVALIDARG` for a null callback. Stopping at the callback’s request is successful.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-enumeratepipelinestates:0:authored:edit-59 --></ins>

<a id="id3d12stateobjectdatabase1-getstateobjectdesccount"></a>

### ID3D12StateObjectDatabase1::GetStateObjectDescCount

#### Declaration

```cpp
HRESULT GetStateObjectDescCount( UINT* pCount);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getstateobjectdesccount:0:authored:edit-92 -->Counts distinct state object keys referenced by groups, before enumeration filters entries for unsupported features.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getstateobjectdesccount:0:authored:edit-92 --></ins>

#### Parameters

`pCount`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getstateobjectdesccount:0:authored:edit-93 -->Output. The number of distinct descriptions. Multiple groups that name one description contribute one to the count.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getstateobjectdesccount:0:authored:edit-93 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getstateobjectdesccount:0:authored:edit-94 -->The method returns `S_OK` on success or `E_INVALIDARG` if `pCount` is null.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getstateobjectdesccount:0:authored:edit-94 --></ins>

<a id="id3d12stateobjectdatabase1-enumeratestateobjects"></a>

### ID3D12StateObjectDatabase1::EnumerateStateObjects

#### Declaration

```cpp
HRESULT EnumerateStateObjects(
    D3D12EnumerateStateObjectFunc CallbackFunc,
    void* pContext);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-enumeratestateobjects:0:authored:edit-95 -->Visits the stored state object descriptions by key without reconstructing them. Each callback receives all the groups for one key.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-enumeratestateobjects:0:authored:edit-95 --></ins>

#### Parameters

[`CallbackFunc`](#d3d12enumeratestateobjectfunc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-enumeratestateobjects:0:authored:edit-96 -->Input. The application callback. It must not be null.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-enumeratestateobjects:0:authored:edit-96 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-enumeratestateobjects:0:authored:edit-97 -->Optional input/output. The application context passed to the callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-enumeratestateobjects:0:authored:edit-97 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-enumeratestateobjects:0:authored:edit-98 -->The method returns `S_OK` on success or `E_INVALIDARG` for a null callback. Stopping at the callback’s request is successful.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-enumeratestateobjects:0:authored:edit-98 --></ins>

<a id="id3d12stateobjectdatabase1-getstateobjectdependencies"></a>

### ID3D12StateObjectDatabase1::GetStateObjectDependencies

#### Declaration

```cpp
HRESULT GetStateObjectDependencies(
    const D3D12_DATABASE_GROUP_KEY* pGroupKey,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    D3D12StateObjectDependenciesFunc CallbackFunc,
    void* pContext);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-135 -->Retrieves the growth parent and existing collection keys without reconstructing the state object or applying feature filtering. Repeated references to one collection contribute one key.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-135 --></ins>

#### Parameters

[`pGroupKey`](#d3d12_database_group_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-136 -->Optional input. The group naming the state object. Supply exactly one of `pGroupKey` and `pStateObjectKey`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-136 --></ins>

[`pStateObjectKey`](#d3d12_database_state_object_key)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-137 -->Optional input. The content key of the state object.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-137 --></ins>

[`CallbackFunc`](#d3d12stateobjectdependenciesfunc)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-138 -->Input. The application callback. It must not be null.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-138 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-139 -->Optional input/output. The application context passed to the callback.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-139 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-140 -->The method returns `S_OK` on success, `DXGI_ERROR_NOT_FOUND` for a missing state object or `E_INVALIDARG` for a null callback or an invalid key selection.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-getstateobjectdependencies:0:authored:edit-140 --></ins>

<a id="transactions-and-checkpoints"></a>

## Transactions and checkpoints

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-transactions:0:authored:edit-141 -->A transaction groups changes on one database connection. The outermost commit makes them visible to other connections. Closing the connection rolls back uncommitted changes. A read-only connection can use a deferred transaction to read a consistent snapshot. A busy database can cause a transaction or checkpoint operation to return `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-transactions:0:authored:edit-141 --></ins>

<a id="d3d12_transaction_type"></a>

### D3D12_TRANSACTION_TYPE

```cpp
typedef enum D3D12_TRANSACTION_TYPE
{
    D3D12_TRANSACTION_TYPE_DEFERRED = 0,
    D3D12_TRANSACTION_TYPE_IMMEDIATE = 1,
    D3D12_TRANSACTION_TYPE_EXCLUSIVE = 2,
    D3D12_TRANSACTION_TYPE_SAVEPOINT = 3,
} D3D12_TRANSACTION_TYPE;
```

#### Constants

`D3D12_TRANSACTION_TYPE_DEFERRED`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_transaction_type:0:authored:edit-142 -->Defer access until the first database operation. A first read establishes a snapshot. A later write requires upgrading to a write transaction.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_transaction_type:0:authored:edit-142 --></ins>

`D3D12_TRANSACTION_TYPE_IMMEDIATE`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_transaction_type:0:authored:edit-143 -->Start a write transaction immediately. Another writer can prevent the transaction from starting.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_transaction_type:0:authored:edit-143 --></ins>

`D3D12_TRANSACTION_TYPE_EXCLUSIVE`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_transaction_type:0:authored:edit-144 -->Start a write transaction and exclude other readers outside WAL mode. In WAL mode this behaves like `D3D12_TRANSACTION_TYPE_IMMEDIATE`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_transaction_type:0:authored:edit-144 --></ins>

`D3D12_TRANSACTION_TYPE_SAVEPOINT`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_transaction_type:0:authored:edit-145 -->Start a nested level within an active transaction.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_transaction_type:0:authored:edit-145 --></ins>

<a id="id3d12stateobjectdatabase1-begintransaction"></a>

### ID3D12StateObjectDatabase1::BeginTransaction

#### Declaration

```cpp
HRESULT BeginTransaction(D3D12_TRANSACTION_TYPE Type);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-begintransaction:0:authored:edit-146 -->Starts an outer transaction or establishes a savepoint in the current transaction.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-begintransaction:0:authored:edit-146 --></ins>

#### Parameters

[`Type`](#d3d12_transaction_type)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-begintransaction:0:authored:edit-147 -->Selects the transaction mode. Use `D3D12_TRANSACTION_TYPE_SAVEPOINT` only when a transaction is active. No other mode can be nested.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-begintransaction:0:authored:edit-147 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-begintransaction:0:authored:edit-148 -->The method returns `S_OK` on success, `E_INVALIDARG` for an unknown type or invalid nesting, or `E_ILLEGAL_STATE_CHANGE` if the nesting depth cannot increase.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-begintransaction:0:authored:edit-148 --></ins>

<a id="id3d12stateobjectdatabase1-committransaction"></a>

### ID3D12StateObjectDatabase1::CommitTransaction

#### Declaration

```cpp
HRESULT CommitTransaction();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-committransaction:0:authored:edit-149 -->Commits the outer transaction. At a savepoint, the method instead releases the innermost savepoint. Its changes remain subject to rollback by the enclosing transaction.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-committransaction:0:authored:edit-149 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-committransaction:0:authored:edit-150 -->The method returns `S_OK` on success or `E_ILLEGAL_STATE_CHANGE` when no transaction is active.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-committransaction:0:authored:edit-150 --></ins>

<a id="id3d12stateobjectdatabase1-rollbacktransaction"></a>

### ID3D12StateObjectDatabase1::RollbackTransaction

#### Declaration

```cpp
HRESULT RollbackTransaction();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-rollbacktransaction:0:authored:edit-151 -->Discards the changes in the current transaction. At a savepoint, the method discards changes since the innermost savepoint and releases it, leaving the enclosing transaction active.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-rollbacktransaction:0:authored:edit-151 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-rollbacktransaction:0:authored:edit-152 -->The method returns `S_OK` on success or `E_ILLEGAL_STATE_CHANGE` when no transaction is active.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-rollbacktransaction:0:authored:edit-152 --></ins>

<a id="id3d12stateobjectdatabase1-istransactionactive"></a>

### ID3D12StateObjectDatabase1::IsTransactionActive

#### Declaration

```cpp
BOOL IsTransactionActive();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-istransactionactive:0:authored:edit-153 -->Tests the transaction state of this connection.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-istransactionactive:0:authored:edit-153 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-istransactionactive:0:authored:edit-154 -->The method returns `TRUE` while an outer transaction is active, including within a savepoint. Otherwise it returns `FALSE`.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-istransactionactive:0:authored:edit-154 --></ins>

<a id="d3d12_journal_mode"></a>

### D3D12_JOURNAL_MODE

```cpp
typedef enum D3D12_JOURNAL_MODE
{
    D3D12_JOURNAL_MODE_DEFAULT = 0,
    D3D12_JOURNAL_MODE_DELETE = 1,
    D3D12_JOURNAL_MODE_WAL = 2,
} D3D12_JOURNAL_MODE;
```

#### Constants

`D3D12_JOURNAL_MODE_DEFAULT`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_journal_mode:0:authored:edit-11 -->Leave the journal mode unchanged.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_journal_mode:0:authored:edit-11 --></ins>

`D3D12_JOURNAL_MODE_DELETE`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_journal_mode:0:authored:edit-12 -->Use a rollback journal that the database deletes on commit.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_journal_mode:0:authored:edit-12 --></ins>

`D3D12_JOURNAL_MODE_WAL`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_journal_mode:0:authored:edit-13 -->Use write-ahead logging (WAL). Commits append changes to the log. A checkpoint transfers committed changes to the database file.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_journal_mode:0:authored:edit-13 --></ins>

<a id="d3d12_checkpoint_mode"></a>

### D3D12_CHECKPOINT_MODE

```cpp
typedef enum D3D12_CHECKPOINT_MODE
{
    D3D12_CHECKPOINT_MODE_PASSIVE = 0,
    D3D12_CHECKPOINT_MODE_FULL = 1,
    D3D12_CHECKPOINT_MODE_RESTART = 2,
    D3D12_CHECKPOINT_MODE_TRUNCATE = 3,
} D3D12_CHECKPOINT_MODE;
```

#### Constants

`D3D12_CHECKPOINT_MODE_PASSIVE`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_checkpoint_mode:0:authored:edit-155 -->Copy as many committed pages as possible without waiting for readers or writers. A successful passive checkpoint can leave work outstanding.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_checkpoint_mode:0:authored:edit-155 --></ins>

`D3D12_CHECKPOINT_MODE_FULL`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_checkpoint_mode:0:authored:edit-156 -->Wait for the writer and for readers to reach the latest snapshot, then checkpoint the log.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_checkpoint_mode:0:authored:edit-156 --></ins>

`D3D12_CHECKPOINT_MODE_RESTART`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_checkpoint_mode:0:authored:edit-157 -->Perform a full checkpoint and wait for readers to finish using the log so the next writer can restart it.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_checkpoint_mode:0:authored:edit-157 --></ins>

`D3D12_CHECKPOINT_MODE_TRUNCATE`

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-d3d12_checkpoint_mode:0:authored:edit-158 -->Perform a restart checkpoint and truncate the log to zero bytes on success.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-d3d12_checkpoint_mode:0:authored:edit-158 --></ins>

<a id="id3d12stateobjectdatabase1-checkpoint"></a>

### ID3D12StateObjectDatabase1::Checkpoint

#### Declaration

```cpp
HRESULT Checkpoint(
    D3D12_CHECKPOINT_MODE CheckpointMode,
    D3D12_JOURNAL_MODE JournalMode,
    D3D12_JOURNAL_MODE* pPreviousJournalMode);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-159 -->Checkpoints the write-ahead log, then requests the specified journal mode. With no write-ahead log, there are no log pages to transfer.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-159 --></ins>

#### Parameters

[`CheckpointMode`](#d3d12_checkpoint_mode)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-160 -->Selects how the checkpoint handles concurrent access and the log file.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-160 --></ins>

[`JournalMode`](#d3d12_journal_mode)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-161 -->The mode to request after checkpointing. Use `D3D12_JOURNAL_MODE_DEFAULT` to keep the current mode.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-161 --></ins>

[`pPreviousJournalMode`](#d3d12_journal_mode)

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-162 -->Optional output. Receives the mode in use before the checkpoint, or `D3D12_JOURNAL_MODE_DEFAULT` if it was neither DELETE nor WAL.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-162 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-163 -->The method returns `S_OK` on success or `E_INVALIDARG` for an unknown checkpoint mode. A failure to change the journal mode can occur after the checkpoint has completed.<!-- d3d12-review-inline:end:state-object-databases-and-identity:sodb-620-checkpoint:0:authored:edit-163 --></ins>

<a id="database-examples"></a>

## Examples

<ins><!-- d3d12-review-inline:begin:sodb-input:example-context:0:authored:migration-8101398f5974a694-0 -->The following source example is illustrative application code, not a standalone
program. It assumes the application's `VERIFY_SUCCEEDED`, `GetSODBPath`,
`DefaultIL`, DXC helper `m_DXILHelper`, shader/profile inputs
(`RootSignatureVS`, `RootSignaturePS1`, `PositionColorVS`, `PositionColorPS`,
`m_vsTargetProfile`, `m_psTargetProfile`), D3DX12 helpers and preexisting `vs`/`ps`
shader blobs used by the first generic program fragment. Its HLSL
frontend calls produce bytecode; none of these storage calls invokes an offline
driver compiler. Callback bodies may consume/copy their inputs but must not
retain the displayed description pointers after returning.<!-- d3d12-review-inline:end:sodb-input:example-context:0:authored:migration-8101398f5974a694-0 --></ins>

```c++
#include <initguid.h>
#include <d3d12.h>

int main()
{
    // Retrieve the factory.
    CComPtr<ID3D12StateObjectDatabaseFactory> spStateObjectDatabaseFactory;
    VERIFY_SUCCEEDED(D3D12GetInterface(CLSID_D3D12StateObjectFactory, IID_PPV_ARGS(&spStateObjectDatabaseFactory)));

    // Create a state object database.
    std::wstring tempFilePath = GetSODBPath();
    Microsoft::WRL::ComPtr<ID3D12StateObjectDatabase> spStateObjectDatabase;
    VERIFY_SUCCEEDED(spStateObjectDatabaseFactory->CreateStateObjectDatabaseFromFile(
        tempFilePath.c_str(),
        D3D12_STATE_OBJECT_DATABASE_FLAG_NONE,
        IID_PPV_ARGS(&spStateObjectDatabase)));

    // Store the Application Description
    {
        D3D12_APPLICATION_DESC appDesc = {};
        appDesc.pExeFilename = L"ExampleApp.exe";
        appDesc.pName = L"Example App";
        appDesc.Version.Version = 0x0001000000000000; // 1.0.0.0
        appDesc.pEngineName = L"Example Engine";
        appDesc.EngineVersion.Version = 0x0002004800090000; // 2.72.9.0
        VERIFY_SUCCEEDED(spStateObjectDatabase->SetApplicationDesc(&appDesc));
    }

    // Store an example Pipeline State Object (PSO)
    const char psoKey[] = "StateObjectDatabase_Dxil_VSPS";
    const UINT psoKeySize = sizeof(psoKey);
    UINT psoVersion = 1u;

    {
        Microsoft::WRL::ComPtr<IDxcBlob> spRootSignatureVS = m_DXILHelper.CompileHLSL(RootSignatureVS, L"VS", m_vsTargetProfile);
        Microsoft::WRL::ComPtr<IDxcBlob> spRootSignaturePS1 = m_DXILHelper.CompileHLSL(RootSignaturePS1, L"PS", m_psTargetProfile);

        struct PSO_STREAM
        {
            CD3DX12_PIPELINE_STATE_STREAM_PRIMITIVE_TOPOLOGY PrimitiveTopologyType;
            CD3DX12_PIPELINE_STATE_STREAM_INPUT_LAYOUT InputLayout;
            CD3DX12_PIPELINE_STATE_STREAM_VS VS;
            CD3DX12_PIPELINE_STATE_STREAM_PS PS;
        }
        PSOStream =
        {
            D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE,
            DefaultIL,
            AssignShaderBytecode(spRootSignatureVS.Get()),
            AssignShaderBytecode(spRootSignaturePS1.Get())
        };

        D3D12_PIPELINE_STATE_STREAM_DESC StreamDesc{ sizeof(PSOStream), &PSOStream };
        VERIFY_SUCCEEDED(spStateObjectDatabase->StorePipelineStateDesc(psoKey, psoKeySize, psoVersion, &StreamDesc));
    }

    // Store an example State Object (SO) Generic Programs
    const char soKey[] = "SODB_SimpleSO";
    UINT soKeySize = sizeof(soKey);
    UINT soVersion = 1u;

    {
        D3D12_INPUT_ELEMENT_DESC inputElementDescs[] =
        {
            { "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 },
            { "COLOR", 0, DXGI_FORMAT_R32G32B32A32_FLOAT, 0, 12, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 }
        };

        CD3DX12_STATE_OBJECT_DESC executableStateObjectDesc(D3D12_STATE_OBJECT_TYPE_EXECUTABLE);

        auto pRTFormats = executableStateObjectDesc.CreateSubobject<CD3DX12_RENDER_TARGET_FORMATS_SUBOBJECT>();
        pRTFormats->SetNumRenderTargets(1);
        pRTFormats->SetRenderTargetFormat(0, DXGI_FORMAT_R8G8B8A8_UNORM);

        auto pBlendState = executableStateObjectDesc.CreateSubobject<CD3DX12_BLEND_SUBOBJECT>();
        pBlendState->SetAlphaToCoverageEnable(true);

        auto pPrimitiveTopology = executableStateObjectDesc.CreateSubobject<CD3DX12_PRIMITIVE_TOPOLOGY_SUBOBJECT>();
        pPrimitiveTopology->SetPrimitiveTopologyType(D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE);

        auto pIL = executableStateObjectDesc.CreateSubobject<CD3DX12_INPUT_LAYOUT_SUBOBJECT>();

        for (UINT i = 0; i < _countof(inputElementDescs); i++)
        {
            pIL->AddInputLayoutElementDesc(inputElementDescs[i]);
        }

        auto vsBytecode = AssignShaderBytecode(vs.Get());
        auto pVS = executableStateObjectDesc.CreateSubobject<CD3DX12_DXIL_LIBRARY_SUBOBJECT>();
        pVS->SetDXILLibrary(&vsBytecode);
        pVS->DefineExport(L"VSMain", L"*");

        auto psBytecode = AssignShaderBytecode(ps.Get());
        auto pPS = executableStateObjectDesc.CreateSubobject<CD3DX12_DXIL_LIBRARY_SUBOBJECT>();
        pPS->SetDXILLibrary(&psBytecode);
        pPS->DefineExport(L"PSMain", L"*");

        auto pGenericProgram = executableStateObjectDesc.CreateSubobject<CD3DX12_GENERIC_PROGRAM_SUBOBJECT>();
        pGenericProgram->SetProgramName(L"testProgram");
        pGenericProgram->AddExport(L"VSMain");
        pGenericProgram->AddExport(L"PSMain");
        pGenericProgram->AddSubobject(*pIL);
        pGenericProgram->AddSubobject(*pRTFormats);
        pGenericProgram->AddSubobject(*pBlendState);
        pGenericProgram->AddSubobject(*pPrimitiveTopology);

        VERIFY_SUCCEEDED(spStateObjectDatabase->StoreStateObjectDesc(
            soKey,
            soKeySize,
            soVersion,
            executableStateObjectDesc,
            nullptr,  // No Parent
            0u));
    }

    // State object with generic program using a collection to keep all the shaders
    // Shaders use root signatures specified in the shader code.
    {
        // Compile shaders
        Microsoft::WRL::ComPtr < IDxcBlob > vs = m_DXILHelper.CompileHLSL(PositionColorVS, L"VSMain", L"vs_6_7");
        Microsoft::WRL::ComPtr < IDxcBlob > ps = m_DXILHelper.CompileHLSL(PositionColorPS, L"PSMain", L"ps_6_7");

        // Define vertex input layout
        D3D12_INPUT_ELEMENT_DESC inputElementDescs[] =
        {
            { "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 },
            { "COLOR", 0, DXGI_FORMAT_R32G32B32A32_FLOAT, 0, 12, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 }
        };

        // Create collection
        CD3DX12_STATE_OBJECT_DESC collectionStateObjectDesc(D3D12_STATE_OBJECT_TYPE_COLLECTION);

        auto vsBytecode = AssignShaderBytecode(vs.Get());
        auto pVS = collectionStateObjectDesc.CreateSubobject<CD3DX12_DXIL_LIBRARY_SUBOBJECT>();
        pVS->SetDXILLibrary(&vsBytecode);
        pVS->DefineExport(L"VSMain", L"*");

        auto psBytecode = AssignShaderBytecode(ps.Get());
        auto pPS = collectionStateObjectDesc.CreateSubobject<CD3DX12_DXIL_LIBRARY_SUBOBJECT>();
        pPS->SetDXILLibrary(&psBytecode);
        pPS->DefineExport(L"PSMain", L"*");

        const char collectionKeyStr[] = "SODB_TestKeyVerifyCreateStateObjectCollection";
        UINT collectionKeyStrSize = sizeof(collectionKeyStr);
        UINT collectionGroupVersion = 1u;

        VERIFY_SUCCEEDED(spStateObjectDatabase->StoreStateObjectDesc(
            collectionKeyStr,
            collectionKeyStrSize,
            collectionGroupVersion,
            collectionStateObjectDesc,
            nullptr,  // No Parent
            0u));

        CD3DX12_STATE_OBJECT_DESC executableStateObjectDesc(D3D12_STATE_OBJECT_TYPE_EXECUTABLE);

        auto pPrimitiveTopology = executableStateObjectDesc.CreateSubobject<CD3DX12_PRIMITIVE_TOPOLOGY_SUBOBJECT>();
        pPrimitiveTopology->SetPrimitiveTopologyType(D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE);

        auto pIL = executableStateObjectDesc.CreateSubobject<CD3DX12_INPUT_LAYOUT_SUBOBJECT>();

        for (UINT i = 0; i < _countof(inputElementDescs); i++)
        {
            pIL->AddInputLayoutElementDesc(inputElementDescs[i]);
        }

        auto pBlendState = executableStateObjectDesc.CreateSubobject<CD3DX12_BLEND_SUBOBJECT>();
        pBlendState->SetAlphaToCoverageEnable(true);

        auto pRTFormats = executableStateObjectDesc.CreateSubobject<CD3DX12_RENDER_TARGET_FORMATS_SUBOBJECT>();
        pRTFormats->SetNumRenderTargets(1);
        pRTFormats->SetRenderTargetFormat(0, DXGI_FORMAT_R8G8B8A8_UNORM);

        auto pCollection = executableStateObjectDesc.CreateSubobject<CD3DX12_EXISTING_COLLECTION_BY_KEY_SUBOBJECT>();
        pCollection->SetExistingCollection(collectionKeyStr, collectionKeyStrSize);

        auto pGenericProgram = executableStateObjectDesc.CreateSubobject<CD3DX12_GENERIC_PROGRAM_SUBOBJECT>();
        pGenericProgram->SetProgramName(L"testProgram1");
        pGenericProgram->AddExport(L"VSMain");
        pGenericProgram->AddExport(L"PSMain");
        pGenericProgram->AddSubobject(*pPrimitiveTopology);
        pGenericProgram->AddSubobject(*pBlendState);
        pGenericProgram->AddSubobject(*pIL);
        pGenericProgram->AddSubobject(*pRTFormats);

        const char objectName[] = "SODB_TestKeyVerifyCreateStateObjectGP";
        UINT keySize = sizeof(objectName);
        UINT Version = 2u;

        VERIFY_SUCCEEDED(spStateObjectDatabase->StoreStateObjectDesc(
            objectName,
            keySize,
            Version,
            executableStateObjectDesc,
            nullptr,  // No Parent
            0u));
    }

    struct Context
    {
        uint32_t psoCount = 0;
        uint32_t soCount = 0;
        bool hasAppDesc = false;
    } context;

    // Retrieve the application desc.
    {
        auto pfnApplicationDesc = [](const D3D12_APPLICATION_DESC* pDesc, void* pContext)
            {
                auto& context = *static_cast<Context*>(pContext);
                context.hasAppDesc = true;

                // Use pDesc
            };

        VERIFY_SUCCEEDED(spStateObjectDatabase->GetApplicationDesc(pfnApplicationDesc, &context));
    }

    // Find a Pipeline State Object
    {
        auto pfnPipelineState = [](const void* pKey, UINT KeySize, UINT Version, const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc, void* pContext)
            {
                auto& context = *static_cast<Context*>(pContext);
                context.psoCount++;

                // Use pDesc
                // The stream may contain a serialized root-signature record.
                // Convert it if the consuming creation API requires a root-signature API object.
            };

        VERIFY_SUCCEEDED(spStateObjectDatabase->FindPipelineStateDesc(psoKey, psoKeySize, pfnPipelineState, &context));
    }

    // Find a State Object
    {
        auto pfnStateObject = [](const void* pKey, UINT KeySize, UINT Version, const D3D12_STATE_OBJECT_DESC* pDesc, const void* pParentKey, UINT ParentKeySize, void* pContext)
        {
            auto& context = *static_cast<Context*>(pContext);
            context.soCount++;

            // Use pDesc
            // Restore parent/collection dependencies and, where required, root-signature
            // API objects before CreateStateObject or AddToStateObject.
        };

        VERIFY_SUCCEEDED(spStateObjectDatabase->FindStateObjectDesc(soKey, soKeySize, pfnStateObject, &context));
    }
}

```

<a id="released-storage-corrections"></a>

## Released storage corrections

<ins><!-- d3d12-review-inline:begin:sodb-input:released-identical-insertion:0:modified:migration-b52d3c5586fe1207-0 -->**1.619.6:** `D3D12StateObjectCompiler.exe` `merge-sodb` and SODB writer do not treat identical insertion as an error, unless an existing group key is being replaced to point to a different PSO/SO.<!-- d3d12-review-inline:end:sodb-input:released-identical-insertion:0:modified:migration-b52d3c5586fe1207-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:released-root-objects:0:modified:migration-81bea26d6813cb40-0 -->**1.619.1:** Handle root signature objects in `ID3D12StateObjectDatabase` setters.<!-- d3d12-review-inline:end:sodb-input:released-root-objects:0:modified:migration-81bea26d6813cb40-0 --></ins>

<ins><!-- d3d12-review-inline:begin:sodb-input:released-root-container:0:modified:migration-45f681cef0be6fb5-0 -->**1.619.3:** Fix `ID3D12StateObjectDatabase` store with `ID3D12RootSignature1::GetSerializedData`. It previously returned the root signature chunk instead of the container.<!-- d3d12-review-inline:end:sodb-input:released-root-container:0:modified:migration-45f681cef0be6fb5-0 --></ins>
