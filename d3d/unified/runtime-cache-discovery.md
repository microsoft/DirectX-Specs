<a id="runtime-cache-discovery"></a>

# Runtime cache discovery and compatibility selection

<ins><!-- d3d12-review-inline:begin:cache-discovery:subject:0:authored:migration-882ba59c3cdaf7a0-0 -->Runtime cache discovery uses the D3D Shader Cache Registration (D3DSCR) API to associate the current application and adapter with a registered precompiled shader database (PSDB). Registration of a path, opening a recognized database, compatibility of its metadata and finding a compiled value are distinct conditions. A compatible open is not a cache hit.<!-- d3d12-review-inline:end:cache-discovery:subject:0:authored:migration-882ba59c3cdaf7a0-0 --></ins>

<a id="runtime-workflow"></a>

## Runtime workflow

![Diagram representing the workflow of how the Shader Cache registration API should be used during runtime](../images/AdvancedShaderDelivery/D3DShaderCacheRegistrationAPI_Runtime.png "Runtime Scenario")

This diagram demonstrates the interaction between the D3D12 runtime and D3DSCR API during game execution time for <ins><!-- d3d12-review-inline:begin:cache-discovery:workflow:1:modified:source-a1915567ef3e0bbe-0-0 -->automatic discovery<!-- d3d12-review-inline:end:cache-discovery:workflow:1:modified:source-a1915567ef3e0bbe-0-0 --></ins>. The game can still benefit from pre-compiled shaders if <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:2:modified:revision -->a [state object database (SODB)](state-object-databases-and-identity.md#database-inputs)<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:2:modified:revision --></ins> can be collected via playthrough. A typical process in this scenario is as follows:

1. The game installer launches the game (after first running through the install/update workflow if applicable).
2. <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:3:modified:revision -->The game loads the D3D12 runtime and calls [D3D12CreateDevice](devices-and-capabilities.md#d3d12createdevice).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:3:modified:revision --></ins>
3. <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:4:modified:revision -->When initializing a device, the D3D12 runtime uses D3DSCR to look up the current process's application registration by its executable path and discover the default component's PSDB path for the current adapter family. See [Default component discovery](#default-discovery).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:4:modified:revision --></ins>
4. <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:5:modified:revision -->When the game creates pipeline state objects (PSOs) or state objects (SOs), the D3D12 runtime can use the [selected PSDB](#psdb-selection) to avoid runtime compilation.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:5:modified:revision --></ins>

<a id="effective-identity"></a>

## Effective application identity and configuration

<ins><!-- d3d12-review-inline:begin:cache-discovery:reuse:0:authored:migration-fc262c069222bbfb-0 -->The runtime resolves effective identity and performs default PSDB discovery when it initializes a device. A call to [D3D12CreateDevice](devices-and-capabilities.md#d3d12createdevice) or [factory CreateDevice](devices-and-capabilities.md#id3d12devicefactory-createdevice) can return an existing device under the [singleton and independent-device compatibility rules](devices-and-capabilities.md#device-compatibility). Returning that device does not reinitialize its effective identity or reopen its registered PSDB. Changes to a factory or global identity do not replace the configuration already used by an existing device.<!-- d3d12-review-inline:end:cache-discovery:reuse:0:authored:migration-fc262c069222bbfb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:cache-discovery:identity-precedence:0:authored:migration-0e5f7b07d6c79d0f-0 -->During initial effective-identity resolution, the runtime uses the explicitly configured application description, otherwise a successfully read description from the current process's application registration, otherwise the current executable's filename when available. Obtaining the registration factory, explorer and registered application, and reading its initial description, are best-effort for this resolution: acquisition failure, missing registration or a failed initial `GetDesc` can leave no usable registered description and allow the filename fallback. The full process executable path is the registration lookup key even when the configured or registered identifying filename differs from the host executable. The stable identifying filename is metadata, not a replacement catalog path. The version-4 configuration `AppId` is not the executable path registration key.<!-- d3d12-review-inline:end:cache-discovery:identity-precedence:0:authored:migration-0e5f7b07d6c79d0f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:6:modified:revision -->The [global or factory identity configuration](state-object-databases-and-identity.md#id3d12applicationidentity-setapplicationidentity) supplies the description for subsequent device initialization in that configuration's scope. See [factory snapshots](devices-and-capabilities.md#independent-devices), [InitializeFromGlobalState](devices-and-capabilities.md#id3d12devicefactory-initializefromglobalstate), and [ApplyToGlobalState](devices-and-capabilities.md#id3d12devicefactory-applytoglobalstate). Resetting the configured identity removes that explicit source for subsequent initialization.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:6:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:7:modified:revision -->During device cache initialization, the runtime independently queries the registration catalog for cache discovery and eligibility, even with an explicitly configured identity. This query and the initial identity query do not form an atomic catalog snapshot.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:7:modified:revision --></ins>

The D3D12 runtime and drivers currently match metadata about the process that has loaded their respective dlls, such as executable name, parent directory, etc. to determine which application is running.  The D3D12 runtime does this to determine default adapter preference in systems with multiple GPUs and disable features that cause compatibility issues with games.  Drivers use this information to enable targeted optimizations and fixes.  However, offline compilers are not run in the application's process to determine this information.  To maintain this capability in an offline compiled world, game store services are expected to supply this information when submitting titles and their SODBs for compilation, and also supply this same information when registering applications.

When compiling offline, the metadata passed to the store is shared with the compiler.  When a title is run, <ins><!-- d3d12-review-inline:begin:cache-discovery:identity-handoff:1:modified:source-537142a24bd65885-0-0 -->the D3D12 runtime<!-- d3d12-review-inline:end:cache-discovery:identity-handoff:1:modified:source-537142a24bd65885-0-0 --></ins> acquires this information from the [Shader Cache Registration API](shader-cache-registration.md#shader-cache-registration) and shares it with the driver.

<ins><!-- d3d12-review-inline:begin:cache-discovery:identity-profile:0:authored:migration-da3c6f8876778c32-0 -->The driver uses application metadata as input to its profile and application detection rules. Supplying an application description or `AppId` does not require the driver to abandon its other detection inputs. See [Application-specific driver state](../D3D12ApplicationIdentity.md#tooling-interactions-with-application-specific-driver-state).<!-- d3d12-review-inline:end:cache-discovery:identity-profile:0:authored:migration-da3c6f8876778c32-0 --></ins>

<a id="default-discovery"></a>

## Registered application and default component discovery

1. <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:8:modified:revision -->The runtime calls [CreateExplorer](shader-cache-registration.md#id3dshadercacheinstallerfactory-createexplorer) with no explicitly supplied device or adapter context and looks up the current process's full executable path with [GetApplicationFromExePath](shader-cache-registration.md#id3dshadercacheexplorer-getapplicationfromexepath).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:8:modified:revision --></ins>
2. <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:9:modified:revision -->For an application found in the catalog, [GetDesc](shader-cache-registration.md#id3dshadercacheapplication-getdesc) supplies its registered identity metadata. [GetComponentCount](shader-cache-registration.md#id3dshadercacheapplication-getcomponentcount), [GetComponent](shader-cache-registration.md#id3dshadercacheapplication-getcomponent) and [GetComponentName](shader-cache-registration.md#id3dshadercachecomponent-getcomponentname) locate the component whose name is [`default`](shader-cache-registration.md#id3dshadercacheapplication-registercomponent) (case-sensitive).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:9:modified:revision --></ins>
3. <ins><!-- d3d12-review-inline:begin:cache-discovery:catalog-steps:1:authored:migration-869dff426db9d196-2 -->[GetPrecompiledCachePath](shader-cache-registration.md#id3dshadercachecomponent-getprecompiledcachepath) supplies that component's path for the current adapter family. The runtime attempts to open this path only when the adapter/runtime supports PSDB consumption. The [device shader cache ABI query](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support) supplies the adapter's compatibility information.<!-- d3d12-review-inline:end:cache-discovery:catalog-steps:1:authored:migration-869dff426db9d196-2 --></ins>

<a id="compatibility"></a>

## Recognized databases and compatibility

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:10:modified:revision -->For automatic read-only consumption, the file must be readable as a recognized PSDB, contain the required identity metadata and satisfy the application and target compatibility checks.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:10:modified:revision --></ins>

`D3D_SHADER_CACHE_COMPILER_PROPERTIES` are used to determine compatibility with the compiler parameters used to produce a PSDB:

```cpp
// A PSDB for a title is usable by an adapter if the adapter family matches, the psdb abi version is between
// the supported min/max Abi version inclusive, and the top 32 bits of the application profile version matches.
// Incompatible psdbs are not usable by the target adapter driver, and are rejected by the runtime.
bool IsPsdbCompatible(
    const std::wstring& psdbAdapterFamily,
    UINT64 psdbAbiVersion,
    UINT64 psdbApplicationProfileVersion,
    const D3D_SHADER_CACHE_COMPILER_PROPERTIES& compilerProperties)
{
    return psdbAdapterFamily == compilerProperties.szAdapterFamily
        && psdbAbiVersion >= compilerProperties.MinimumABISupportVersion
        && psdbAbiVersion <= compilerProperties.MaximumABISupportVersion
        && HIDWORD(psdbApplicationProfileVersion) == HIDWORD(compilerProperties.ApplicationProfileVersion.Version);
}
```

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:11:modified:revision -->Application eligibility additionally checks the PSDB's stored application name against the resolved application name or the registered application name, using a case-insensitive comparison. Exact application version, engine version and executable filename equality are not additional direct comparisons in this eligibility check, although those fields can influence the driver's selected application profile.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:11:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:12:modified:revision -->Family matching in the target predicate is exact, case-sensitive string equality. A compiler's [enumerated ABI set](offline-compilation.md#id3d12compilerfactory-enumerateadapterfamilyabiversions) can be sparse: producing a compatible PSDB requires choosing an enumerated compiler ABI inside the driver's interval, not assuming the compiler supports every integer in that interval. The compiler target's [zero-means-latest convention](offline-compilation.md#d3d12_compiler_target) is not a runtime compatibility wildcard for a stored ABI.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:12:modified:revision --></ins>

<a id="failure-and-lifetime"></a>

## Absence, failures, controls and retained state

<ins><!-- d3d12-review-inline:begin:cache-discovery:normal-absence:0:authored:migration-659c54ccde4ea04e-0 -->No application registration, no component named `default`, or no path registered for the current family can leave the device without a default PSDB. The runtime's component search skips components whose acquisition or name query fails. It does not select an arbitrary other component as a fallback.<!-- d3d12-review-inline:end:cache-discovery:normal-absence:0:authored:migration-659c54ccde4ea04e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:cache-discovery:open-policy:0:authored:migration-6136408ec3e0c791-0 -->The automatic default PSDB open is read-only. It must not create an empty replacement for a missing registered file, clear registered content or restamp missing or incompatible identity metadata to make the database usable. A failing `HRESULT` from an attempted implicit open, including an unreadable or unrecognized file or incompatible identity metadata, leaves no opened default PSDB and is recorded diagnostically. That unsuccessful open does not by itself fail device initialization.<!-- d3d12-review-inline:end:cache-discovery:open-policy:0:authored:migration-6136408ec3e0c791-0 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:18:modified:revision -->If the runtime obtains a registered application during device cache initialization, it must read the description with [GetDesc](shader-cache-registration.md#id3dshadercacheapplication-getdesc). Failure of this call or of the required driver ABI query can propagate instead of triggering the filename fallback of [initial identity resolution](#effective-identity). Allocation failures outside the unsuccessful-open result handling can also fail initialization with `E_OUTOFMEMORY`.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:18:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:cache-discovery:lifetime:0:authored:migration-0e5d7ba021aa04e5-0 -->Configuration values and identity strings are captured for initialization. They do not borrow the caller's identity buffers. Catalog-returned strings retain their [registration object lifetime](shader-cache-registration.md#id3dshadercachecomponent-getprecompiledcachepath). The runtime copies the selected path and retains its opened default session for the device's lifetime. Updating registration does not itself replace an already-open default session. Driver updates can change compatibility information used by a later initialization. They do not rewrite the identity and compatibility data already captured by an existing device.<!-- d3d12-review-inline:end:cache-discovery:lifetime:0:authored:migration-0e5d7ba021aa04e5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:19:modified:revision -->See [Control scope and failure ordering](shader-delivery-and-caching.md#cache-control-scope) for the per-device effects of [ShaderCacheControl](shader-delivery-and-caching.md#id3d12device9-shadercachecontrol) and shared cache clearing.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:19:modified:revision --></ins>

<a id="delivery-selection-and-reporting"></a>

## Delivery selection and updates

<a id="delivery-selection-and-reporting-reference"></a>

<a id="preference-and-reporting"></a>

### Selection recommendations

<a id="selection-recommendations-and-driver-reporting"></a>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:13:modified:revision -->An installer or service uses the preference below when it chooses among compatible outputs to register.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:13:modified:revision --></ins>

Within the supported range of compatible version numbers, a larger ABI version should be preferred, followed by a larger application profile version.

<a id="cache-update-flow"></a>

### Example cache update flow

Below is an example of how a client could check for updates to precompiled caches.   Besides checking cache/driver compatibility on the client, the driver ABI version range is used to check for compiler updates:

- <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:14:modified:revision -->The client constructs a URL to request the compiler version of the latest cache for ABI version X and adapter family Y.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:14:modified:revision --></ins>
- <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:15:modified:revision -->The server returns compiler version Z in a cached file.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:15:modified:revision --></ins>
- <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:16:modified:revision -->The client checks whether its cache is older than Z.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:16:modified:revision --></ins>
- <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:17:modified:revision -->If so, the client constructs a URL to request cache version Z for adapter family Y. The server returns a cached file, which the client registers with the [Shader Cache Registration API](shader-cache-registration.md#installation-and-updates).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:17:modified:revision --></ins>

<a id="psdb-selection"></a>

## Selecting a PSDB for object creation

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:0:authored:edit-28 -->Before the first lookup, the runtime selects one precompiled session and
its flags for the operation. It uses the first applicable choice:<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:0:authored:edit-28 --></ins>

1. <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:20:modified:revision -->A non-null `pSession` in a [PSDB subobject](shader-delivery-and-caching.md#psdb-subobject)
   in the pipeline state stream or state object description.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:20:modified:revision --></ins>
2. <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:2:authored:edit-28 -->The device's [explicit default](#set-default-psdb), initially unset.<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:2:authored:edit-28 --></ins>
3. <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:3:authored:edit-28 -->The session opened by [automatic discovery](#default-discovery).<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:3:authored:edit-28 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:4:authored:edit-28 -->If none applies, the precompiled slot is empty. A null subobject session
with `NONE` follows the same rules as an omitted subobject. A miss or
disabled session does not cause a search of another PSDB. The
[writable cache](#compiled-value-lookup) remains a separate lookup slot.<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:4:authored:edit-28 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:5:authored:edit-28 -->The selection applies to size queries, object code and metadata retrieval,
including shader lookups and pipelines created internally for that operation.
An operation retains its selected session while creation is in progress.<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:5:authored:edit-28 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination:19:authored:revision-20261218 -->The runtime or driver may reuse existing shaders and other compiled objects with their original associations. Any new PSDB lookups for the operation use its selected session.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination:19:authored:revision-20261218 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:6:authored:edit-28 -->With `NONE`, the created object retains the selected explicit session for
its lifetime. With `CREATE_ONLY`, the object releases the association at
the end of creation. Later lookups for an object without a retained explicit
session use the automatically opened PSDB, if any. They do not consult
the current explicit default.<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:6:authored:edit-28 --></ins>

<a id="set-default-psdb"></a>

### ID3D12Device17::SetDefaultPrecompiledShaderCacheSession

#### Declaration

```cpp
HRESULT SetDefaultPrecompiledShaderCacheSession(
    ID3D12ShaderCacheSession1* pSession,
    D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAGS Flags
);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:22:modified:revision -->Sets or clears the default explicit PSDB for this device.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:22:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:8:authored:edit-29 -->The device retains its current non-null explicit default until the default
is replaced, cleared, or the device is destroyed, including when the default
uses `CREATE_ONLY`. The application may release its own reference after this
method returns successfully. Replacing or clearing the default releases the
device's reference to the previous session. It leaves the references held
by operations in progress and existing objects unchanged.<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:8:authored:edit-29 --></ins>

#### Parameters

`pSession`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:9:authored:edit-29 -->[in, optional] A session satisfying the [explicit session requirements](shader-delivery-and-caching.md#psdb-subobject).
Null clears the override, even without explicit PSDB support or a configured
application identity.<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:9:authored:edit-29 --></ins>

`Flags`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:10:authored:edit-29 -->Use `NONE` when clearing. Otherwise specify `NONE` or `CREATE_ONLY` for the [association lifetime](#psdb-selection).<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:10:authored:edit-29 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:23:modified:revision -->The method returns `S_OK` on success. It returns `E_INVALIDARG` for invalid flags, a null session with nonzero flags, or a non-null session without support or identity. Failure leaves the previous session and flags unchanged.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:23:modified:revision --></ins>

#### Concurrent creation and default changes

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:psdb-621:12:modified:edit-29 -->`SetDefaultPrecompiledShaderCacheSession` may be called concurrently with
creation operations and with other calls to `SetDefaultPrecompiledShaderCacheSession`.<!-- d3d12-review-inline:end:runtime-cache-discovery:psdb-621:12:modified:edit-29 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:24:modified:revision -->Each successful setter call changes the device default session and its flags
atomically with respect to [PSDB selection](#psdb-selection). Concurrent setter
calls take effect in an order consistent with calls that do not overlap.
A creation operation overlapping a setter may select the session and flags
from before or after that change, but does not mix the two selections.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:24:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:25:modified:revision -->A creation operation begun after a successful setter returns observes that
change, unless another setter has subsequently changed the default. An
operation that has already selected a PSDB continues using that session
and its selected flags for the duration of creation.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:25:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:26:modified:revision -->The setter is not a completion barrier for creation operations. It may
return while operations using the previous default remain in progress.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:26:modified:revision --></ins>

<a id="device-state-object-statistics"></a>

## Device pipeline and state object creation statistics

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:27:modified:revision -->[GetStateObjectStatistics](#api-id3d12devicestatistics-getstateobjectstatistics) reports separate creation and cache counters for pipeline state objects and state objects. It also reports whether an automatically opened PSDB is available.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:27:modified:revision --></ins>

### D3D12_CREATE_STATE_OBJECT_STATISTICS

```cpp
typedef struct D3D12_CREATE_STATE_OBJECT_STATISTICS
    {
    UINT NumCreated;
    UINT NumPSDBCacheMissed;
    UINT NumTotalCacheMissed;
    UINT NumCacheUnknown;
    } 	D3D12_CREATE_STATE_OBJECT_STATISTICS;
```

#### Members

`NumCreated`

The total number of objects successfully created.

`NumPSDBCacheMissed`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:28:modified:revision -->The subset of objects successfully created where all [required lookups](#runtime-cache-get) were satisfied by caches observed by the runtime, but not all by a PSDB. This excludes objects counted in `NumTotalCacheMissed` or `NumCacheUnknown`. Partial PSDB lookup success, such as one shader in a PSO being found in the PSDB, counts here only if the remaining lookups were satisfied by other observed caches.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:28:modified:revision --></ins>

`NumTotalCacheMissed`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:29:modified:revision -->The number of successfully created objects for which at least one required lookup missed in all caches observed by the runtime, even if other required lookups succeeded.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:29:modified:revision --></ins>

`NumCacheUnknown`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:30:modified:revision -->The number of successfully created objects for which the runtime counted no required cache lookup. The cache hit status of these objects is unknown.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:30:modified:revision --></ins>

#### Remarks

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:31:modified:revision -->Drivers that do not support the Advanced Shader Delivery DDIs can use internal caches that the runtime does not observe.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:31:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:cache-discovery:AB-primary-statistics-fields:15 -->When neither a default nor an explicit PSDB is used, each successful creation is counted in `NumPSDBCacheMissed`, `NumTotalCacheMissed` or `NumCacheUnknown`, depending on the observed cache lookup results and driver support. These categories are mutually exclusive.<!-- d3d12-review-inline:end:cache-discovery:AB-primary-statistics-fields:15 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:32:modified:revision -->The number of PSDB cache hits is:<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:32:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:cache-discovery:AB-primary-statistics-fields:11 -->`NumPSDBCacheHits = NumCreated - NumPSDBCacheMissed - NumTotalCacheMissed - NumCacheUnknown;`<!-- d3d12-review-inline:end:cache-discovery:AB-primary-statistics-fields:11 --></ins>

The number of cache hits from any cache, including PSDB and local caches:

`NumConfirmedHitsInAnyCache = NumCreated - NumTotalCacheMissed - NumCacheUnknown;`

### D3D12_STATE_OBJECT_STATISTICS

```cpp
typedef struct D3D12_STATE_OBJECT_STATISTICS
    {
    BOOL DefaultPSDBRegistered;
    D3D12_CREATE_STATE_OBJECT_STATISTICS PipelineStateObjectStatistics;
    D3D12_CREATE_STATE_OBJECT_STATISTICS StateObjectStatistics;
    } 	D3D12_STATE_OBJECT_STATISTICS;
```

#### Members

`DefaultPSDBRegistered`

<ins><!-- d3d12-review-inline:begin:cache-discovery:DEL-I01-default-availability:0:authored:migration-c303adb94c42f324-0 -->`DefaultPSDBRegistered` indicates whether the device has an automatically opened PSDB available. Setting or clearing an explicit default does not change this value.
See [discovery](#default-discovery), [compatibility](#compatibility), and [opening requirements](#failure-and-lifetime).<!-- d3d12-review-inline:end:cache-discovery:DEL-I01-default-availability:0:authored:migration-c303adb94c42f324-0 --></ins>

`PipelineStateObjectStatistics`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:33:modified:revision -->Statistics for pipeline state objects created by the device.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:33:modified:revision --></ins>

`StateObjectStatistics`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:34:modified:revision -->Statistics for state objects created by the device.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:34:modified:revision --></ins>

<a id="api-id3d12devicestatistics-getstateobjectstatistics"></a>

### ID3D12DeviceStatistics::GetStateObjectStatistics

<ins><!-- d3d12-review-inline:begin:cache-discovery:DEL-I01-interface-acquisition:0:authored:migration-cb906c589e442565-0 -->`ID3D12DeviceStatistics` derives from `IUnknown`. Retrieve it by querying a
device interface for `ID3D12DeviceStatistics`.<!-- d3d12-review-inline:end:cache-discovery:DEL-I01-interface-acquisition:0:authored:migration-cb906c589e442565-0 --></ins>

#### Declaration

```cpp
HRESULT GetStateObjectStatistics(
    D3D12_STATE_OBJECT_STATISTICS *pStatistics);
```

#### Parameters

`pStatistics`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:35:modified:revision -->[out] Receives the device's [statistics](#device-state-object-statistics).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:35:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-discovery:AB-id3d12devicestatistics-getstateobjectstatistics-contract:4:authored:migration-875d712334f74760-0 -->Returns `S_OK` on success or a failure `HRESULT`.<!-- d3d12-review-inline:end:cache-discovery:AB-id3d12devicestatistics-getstateobjectstatistics-contract:4:authored:migration-875d712334f74760-0 --></ins>

#### Concurrent observations

Individual statistic counters are atomically updated, but each group of statistics is not synchronized with the API they represent.  For example, if calling ID3D12Device2::CreatePipelineState simultaneously with this API, you may retrieve statistics in between updating the PipelineStateObjectStatistics object creation counter and the miss counter.  If simultaneous statistics retrieval is required, it must be externally synchronized.

<a id="runtime-shader-cache-ddi"></a>

## Runtime shader cache DDI reference

<ins><!-- d3d12-review-inline:begin:cache-discovery:lookup-key-context:0:authored:migration-54d3aaa8bb5cf1ec-0 -->The offline producer stores [vendor-keyed compiled values](compiler-invocation-and-cache-output.md#output-storage). Ordinary object creation consumes those values through the runtime shader cache callbacks.<!-- d3d12-review-inline:end:cache-discovery:lookup-key-context:0:authored:migration-54d3aaa8bb5cf1ec-0 --></ins>

For <ins><!-- d3d12-review-inline:begin:cache-discovery:lookup-ordinary-description:0:modified:source-a2c506ebfe8c9324-0-0 -->ordinary PSO or SO creation<!-- d3d12-review-inline:end:cache-discovery:lookup-ordinary-description:0:modified:source-a2c506ebfe8c9324-0-0 --></ins>, the driver receives the full object <ins><!-- d3d12-review-inline:begin:cache-discovery:lookup-ordinary-description:0:modified:source-a2c506ebfe8c9324-1-0 -->description<!-- d3d12-review-inline:end:cache-discovery:lookup-ordinary-description:0:modified:source-a2c506ebfe8c9324-1-0 --></ins>, and derives the same keys for looking up all values via shader cache callbacks.

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:36:modified:revision -->This path contributes to [CreateGraphicsPipelineState](pipeline-state.md#id3d12device-creategraphicspipelinestate), [CreateComputePipelineState](pipeline-state.md#id3d12device-createcomputepipelinestate), [CreatePipelineState](pipeline-state.md#id3d12device2-createpipelinestate), [CreateStateObject](state-objects.md#createstateobject) and [AddToStateObject](state-objects.md#addtostateobject). The driver-derived compiled value key is not the application's SODB object key or compiler value group key. One object can require several values, and a value can be shared by several objects.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:36:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:cache-discovery:lookup-legacy:0:authored:migration-f0f959676e19d34f-0 -->[Cached PSO blobs](shader-delivery-and-caching.md#cached-pso-blobs) and [pipeline libraries](shader-delivery-and-caching.md#pipeline-libraries) have their own compatibility and loading behavior. A direct reuse path need not perform these cache callbacks.<!-- d3d12-review-inline:end:cache-discovery:lookup-legacy:0:authored:migration-f0f959676e19d34f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:cache-discovery:lookup-ddi-intro:0:authored:migration-e0b707536f816949-0 -->Runtime shader cache callbacks run from driver to runtime. They use `D3D12DDI_FEATURE_0021_SHADERCACHING` and `D3D12DDI_TABLE_TYPE_0021_SHADERCACHE_CALLBACKS`.<!-- d3d12-review-inline:end:cache-discovery:lookup-ddi-intro:0:authored:migration-e0b707536f816949-0 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:37:modified:revision -->On Windows, the runtime reports [explicit PSDB support](shader-delivery-and-caching.md#explicit-psdbs)
for shader caching feature version `D3D12DDI_FEATURE_VERSION_SHADERCACHE_0114_0`
or later.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:37:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:cache-discovery:lookup-ddi-intro:1:authored:migration-2f8c2085eed29d47-0 -->The current interface uses `D3D12DDI_FEATURE_VERSION_SHADERCACHE_0118_0` (3), `D3D12DDI_SHADERCACHE_CALLBACKS_0118` and `D3D12DDI_SHADERCACHE_FUNCS_0118`.<!-- d3d12-review-inline:end:cache-discovery:lookup-ddi-intro:1:authored:migration-2f8c2085eed29d47-0 --></ins>

<a id="runtime-cache-current-roles"></a>

### Current layouts and role associations

```cpp
typedef struct D3D12DDI_HANDLE_AND_TYPE
{
    VOID* Handle;
    D3D12DDI_HANDLETYPE Type;
} D3D12DDI_HANDLE_AND_TYPE;
```

```cpp
typedef struct D3D12DDI_SHADER_CACHE_VALUE
{
    _Field_size_bytes_opt_(ValueSize) void* pValue;
    SIZE_T ValueSize;
} D3D12DDI_SHADER_CACHE_VALUE;
```

```cpp
typedef union D3D12DDI_VERSION_NUMBER
{
    UINT64 Version;
    UINT16 VersionParts[4];
} D3D12DDI_VERSION_NUMBER;

typedef enum D3D12DDICAPS_TYPE_SHADERCACHE
{
    D3D12DDICAPS_TYPE_SHADERCACHE_ABI_SUPPORT   = 0,
} D3D12DDICAPS_TYPE_SHADERCACHE;

typedef struct D3D12DDIARG_SHADERCACHE_GETCAPS
{
    D3D12DDICAPS_TYPE_SHADERCACHE Type;
    VOID* pInfo;
    VOID* pData;
    UINT DataSize;
} D3D12DDIARG_SHADERCACHE_GETCAPS;
```

```cpp
typedef enum D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAGS
{
    D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAG_NONE                           = 0x00000000,

} D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAGS;

typedef struct D3D12DDI_SHADERCACHE_ABI_SUPPORT_DATA_0118
{
    WCHAR szAdapterFamily[128];
    UINT64 MinimumABISupportVersion;
    UINT64 MaximumABISupportVersion;
    D3D12DDI_VERSION_NUMBER CompilerVersion;
    D3D12DDI_VERSION_NUMBER ApplicationProfileVersion;
} D3D12DDI_SHADERCACHE_ABI_SUPPORT_DATA_0118;
```

```cpp
typedef struct D3D12DDI_SHADERCACHE_CALLBACKS_0118
{
    PFND3D12DDI_SHADERCACHEGETVALUE_CB_0114   pfnShaderCacheGetValueCb;
    PFND3D12DDI_SHADERCACHESTOREVALUE_CB_0114 pfnShaderCacheStoreValueCb;
    PFND3D12DDI_SHADERCACHEUNUSEDVALUE_CB     pfnShaderCacheUnusedValueCb;
} D3D12DDI_SHADERCACHE_CALLBACKS_0118;

typedef struct D3D12DDI_SHADERCACHE_FUNCS_0118
{
    PFND3D12DDI_SHADERCACHE_GETCAPS             pfnShaderCacheGetCaps;
} D3D12DDI_SHADERCACHE_FUNCS_0118;
```

<!-- d3d12-review-alert:begin:cache-discovery:RC-role-map:1:authored:migration-3e6e83fff560476a-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Current role | Direction | Contract |
> | --- | --- | --- |
> | `D3D12DDI_DEVICE_FUNCS_CORE_0119::pfnImplicitShaderCacheControl` | runtime-to-driver | [Responsibility](shader-delivery-and-caching.md#driver-implicit-cache-control) |
> | `D3D12DDI_SHADERCACHE_CALLBACKS_0118::pfnShaderCacheGetValueCb` | driver-to-runtime | [Responsibility](runtime-cache-discovery.md#runtime-cache-get) |
> | `D3D12DDI_SHADERCACHE_CALLBACKS_0118::pfnShaderCacheStoreValueCb` | driver-to-runtime | [Responsibility](runtime-cache-discovery.md#runtime-cache-store) |
> | `D3D12DDI_SHADERCACHE_CALLBACKS_0118::pfnShaderCacheUnusedValueCb` | driver-to-runtime | [Responsibility](runtime-cache-discovery.md#runtime-cache-unused-value) |
> | `D3D12DDI_SHADERCACHE_FUNCS_0118::pfnShaderCacheGetCaps` | runtime-to-driver | [Responsibility](runtime-cache-discovery.md#runtime-cache-driver-caps) |
> | `PFND3D12DDI_SHADERCACHEGETVALUE_CB_0114::pCallbackFunc` | runtime-to-driver | [Responsibility](runtime-cache-discovery.md#runtime-cache-allocator) |

<!-- d3d12-review-alert:end:cache-discovery:RC-role-map:1:authored:migration-3e6e83fff560476a-0 -->

<a id="runtime-cache-driver-caps"></a>

### PFND3D12DDI_SHADERCACHE_GETCAPS

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_SHADERCACHE_GETCAPS)(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_SHADERCACHE_GETCAPS* pArgs
    );
```

<ins><!-- d3d12-review-inline:begin:cache-discovery:RC-driver-caps:2:authored:migration-51a83c83db97ddd3-0 -->The ABI query is mandatory once the current shader caching interface is selected. Failure is reported as `DXGI_ERROR_DRIVER_INTERNAL_ERROR`, not a recoverable cache miss or unsupported-feature fallback.<!-- d3d12-review-inline:end:cache-discovery:RC-driver-caps:2:authored:migration-51a83c83db97ddd3-0 --></ins>

<ins><!-- d3d12-review-inline:begin:cache-discovery:RC-driver-caps:1:authored:migration-e114514654bef41f-0 -->On success, the driver fills the family, ABI, compiler and profile fields. See [Compiler version and application profile reporting](#driver-version-reporting).<!-- d3d12-review-inline:end:cache-discovery:RC-driver-caps:1:authored:migration-e114514654bef41f-0 --></ins>

#### Parameters

`hDrvDevice`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:40:modified:revision -->Driver device receiving the call.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:40:modified:revision --></ins>

`pArgs`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:39:modified:revision -->[in] For `D3D12DDICAPS_TYPE_SHADERCACHE_ABI_SUPPORT`, `pInfo` is null, `pData` addresses `D3D12DDI_SHADERCACHE_ABI_SUPPORT_DATA_0118`, and `DataSize` is its `sizeof`. The header and output storage are borrowed for the call.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:39:modified:revision --></ins>

<a id="driver-version-reporting"></a>

### Compiler version and application profile reporting

`D3D_SHADER_CACHE_COMPILER_PROPERTIES` also indicates the version information that the driver's compiler uses if compiling at application runtime.  It compiles at MaximumABISupportVersion with the indicated CompilerVersion and ApplicationProfileVersion.

CompilerVersion is provided for informational purposes.  It indicates the version of the compiler itself, and may not rev when application profiles do.

<ins><!-- d3d12-review-inline:begin:cache-discovery:profile-reporting:0:modified:migration-4f2204c50ddb9a66-0 -->The driver's `ApplicationProfileVersion`<!-- d3d12-review-inline:end:cache-discovery:profile-reporting:0:modified:migration-4f2204c50ddb9a66-0 --></ins> is determined by inspecting the D3D12DDI_APPLICATION_DESC retrieved from D3DDDI_QUERYADAPTERTYPE_APPLICATIONDESC.  When the desc is not available or does not match a profile, this value should be zero.  When D3DDDI_QUERYADAPTERTYPE_APPLICATIONSPECIFICDRIVERBLOB is used, the blob should allow returning a value here that is consistent with when the blob was captured for replay scenarios.

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:41:modified:revision -->See
[D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support)
for the API payload and field widths. See the
[driver and registered compiler reporting requirements](../ShaderCompilerPlugin.md#struct-d3d12ddi_shadercache_abi_support_data)
for family support, maximum ABI support, compiler version equality and profile
agreement for the same family and application description. The [stored PSDB compatibility test](#compatibility) does not require compiler version equality. See
[GetApplicationProfileVersion](offline-compilation.md#id3d12compilerfactory-getapplicationprofileversion)
for the compiler API query and
[PFND3D12DDI_COMPILER_GET_APPLICATION_PROFILE_VERSION](compiler-plugin-foundation.md#ddi-profile-version)
for the plugin DDI.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:41:modified:revision --></ins>

<a id="compiled-value-lookup"></a>

### Compiled value lookup during ordinary creation

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:42:modified:revision -->For ordinary creation's typed runtime lookup, the precompiled slot is the session from [PSDB selection](#psdb-selection) and the dynamic slot is the device's default writable cache for the driver. `D3D12DDI_SHADER_CACHE_GET_VALUE_FLAG_STORED_VALUES_ONLY` excludes the precompiled slot. Otherwise the callback searches the precompiled slot before the dynamic slot, advancing only after `DXGI_ERROR_NOT_FOUND` or `D3DDDIERR_NOTAVAILABLE`. Disabled sessions report unavailability. This is callback routing, not precedence over a driver’s internal cache, legacy cached PSO input or pipeline library reuse.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:42:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:43:modified:revision -->With otherwise valid arguments, get returns `D3DDDIERR_NOTAVAILABLE` if it has no eligible session to search. Store returns `D3DDDIERR_NOTAVAILABLE` if the writable cache is unavailable.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:43:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:E-get-inputs:0:authored:opus-split -->Input key/store buffers and allocator context must remain valid for the callback's use through return. Store consumes its key/value bytes synchronously rather than borrowing those input buffers after return. The runtime does not promise an atomic snapshot across separate probes, fetches or value keys.<!-- d3d12-review-inline:end:runtime-cache-discovery:E-get-inputs:0:authored:opus-split --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:44:modified:revision -->A PSDB miss can still be satisfied by a local cache. Callback failures are returned to the driver. They are not a new application-visible cache mismatch result. The ordinary creation result depends on the remaining creation work and the driver's result, not solely on the cache result.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:44:modified:revision --></ins>

<a id="runtime-cache-get"></a>

### PFND3D12DDI_SHADERCACHEGETVALUE_CB_0114

```cpp
typedef HRESULT (APIENTRY CALLBACK *PFND3D12DDI_SHADERCACHEGETVALUE_CB_0114)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HANDLE_AND_TYPE hRTObject,
    _In_reads_bytes_(KeyLen) const void* pKey,
    SIZE_T KeyLen,
    D3D12DDI_SHADER_CACHE_GET_VALUE_FLAGS Flags,
    _Inout_opt_ D3D12DDI_SHADER_CACHE_VALUE* pObjectCode,
    _Inout_opt_ D3D12DDI_SHADER_CACHE_VALUE* pCompilerMetadata,
    _In_opt_ PFND3D12DDI_SHADERCACHEALLOCATIONFUNC pCallbackFunc,
    _Inout_opt_ void* pContext);
```

<ins><!-- d3d12-review-inline:begin:cache-discovery:lookup-buffers:0:authored:migration-c875658f57e89b3d-0 -->`pObjectCode` and `pCompilerMetadata` are independently optional get outputs. When the driver supplies either output, the runtime looks up both object code and compiler metadata. It reports results only through the supplied outputs.<!-- d3d12-review-inline:end:cache-discovery:lookup-buffers:0:authored:migration-c875658f57e89b3d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:E-get-probe:0:authored:opus-split -->With both absent, get performs the legacy untyped lookup without returning value bytes, not a typed any-kind existence query. In the registered read-only PSDB, this probes for object code presence: an entry containing only compiler metadata is a miss and allows the next eligible cache to be searched.<!-- d3d12-review-inline:end:runtime-cache-discovery:E-get-probe:0:authored:opus-split --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:E-get-hit:0:authored:opus-split -->For each supplied output, `ValueSize` is the input capacity in bytes and the output stored size. The input capacity must not exceed `UINT_MAX`. A missing requested type has output size zero. After a successful lookup, the runtime does not search the next cache for missing types.<!-- d3d12-review-inline:end:runtime-cache-discovery:E-get-hit:0:authored:opus-split --></ins> <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination:72:authored:revision-20261218 -->If the driver supplies just one output and the cache contains only the other kind of value, the lookup is a hit. The callback returns `S_OK` with `ValueSize` set to zero for the supplied output.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination:72:authored:revision-20261218 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:E-get-buffer:0:authored:opus-split -->A nonzero capacity requires a valid `pValue` buffer. If a found value fits, the runtime copies it into that buffer. With zero capacity and no allocation callback, get reports the required size without copying bytes. With nonzero insufficient capacity, it reports `DXGI_ERROR_MORE_DATA` and the required size. It can still process the other requested type.<!-- d3d12-review-inline:end:runtime-cache-discovery:E-get-buffer:0:authored:opus-split --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:47:modified:revision -->The runtime does not return a pointer to database-owned storage.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:47:modified:revision --></ins>

#### Parameters

`hRTDevice`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:51:modified:revision -->Runtime device callback context.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:51:modified:revision --></ins>

`hRTObject`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:48:modified:revision -->A non-null `hRTObject.Handle` for get identifies a PSO (`D3D12DDI_HT_PIPELINE_STATE`) or SO (`D3D12DDI_HT_0054_STATE_OBJECT`) through `hRTObject.Type`. Other non-null get object types return `E_INVALIDARG`. A null get object handle during a shader lookup uses the active [creation selection](#psdb-selection) on the calling thread. Outside that context the runtime uses the implicit device caches. These are runtime object handles, not per-invocation compiler cache session handles.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:48:modified:revision --></ins>

`pKey`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:52:modified:revision -->[in] `pKey` must identify a nonempty byte sequence.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:52:modified:revision --></ins>

`KeyLen`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:53:modified:revision -->Size of `pKey`, in bytes. `KeyLen` must not exceed `UINT_MAX`.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:53:modified:revision --></ins>

`Flags`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:49:modified:revision -->`D3D12DDI_SHADER_CACHE_GET_VALUE_FLAG_NONE` is zero. `D3D12DDI_SHADER_CACHE_GET_VALUE_FLAG_STORED_VALUES_ONLY` is `0x1`. `D3D12DDI_SHADER_CACHE_GET_VALUE_FLAG_0118_PSDB_MISS_EXPECTED` (`0x2`) marks the lookup as optional for [creation statistics](#device-state-object-statistics). It does not change the selected cache slots. Unrecognized get flags return `E_INVALIDARG`. See [lookup order](#compiled-value-lookup) for the effect of `STORED_VALUES_ONLY`.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:49:modified:revision --></ins>

`pObjectCode`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:54:modified:revision -->[in, out, optional] Object code value storage and byte size.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:54:modified:revision --></ins>

`pCompilerMetadata`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:55:modified:revision -->[in, out, optional] Compiler metadata value storage and byte size.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:55:modified:revision --></ins>

`pCallbackFunc`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:50:modified:revision -->[in, optional] [Allocator for retrieved cache values](#runtime-cache-allocator).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:50:modified:revision --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:56:modified:revision -->[in, out, optional] Caller context passed to the allocation function.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:56:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination:55:authored:revision-20261218 -->If the key length or an input capacity exceeds its upper bound, the callback returns `E_INVALIDARG` before searching the caches.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination:55:authored:revision-20261218 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:58:modified:revision -->The typed get path returns `S_OK` for a successful lookup/probe, `DXGI_ERROR_NOT_FOUND` for absence, `DXGI_ERROR_MORE_DATA` for insufficient nonzero capacity, `E_OUTOFMEMORY` for allocation failure and `E_INVALIDARG` for invalid arguments. Recognized cache-full, corruption and hash-collision errors can also propagate. Other underlying session failures are mapped to `D3DDDIERR_NOTAVAILABLE`.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:58:modified:revision --></ins>

<a id="runtime-cache-allocator"></a>

### PFND3D12DDI_SHADERCACHEALLOCATIONFUNC

```cpp
typedef VOID* (APIENTRY *PFND3D12DDI_SHADERCACHEALLOCATIONFUNC) (
    SIZE_T SizeInBytes,
    _Inout_opt_ VOID* pContext);
```

<ins><!-- d3d12-review-inline:begin:cache-discovery:lookup-allocation:0:authored:migration-0932ce527655de2f-0 -->With zero capacity and `pCallbackFunc` supplied, the runtime calls that allocator synchronously with the found value's byte size and `pContext`, copies the value into the returned storage, and returns its pointer in `pValue`. A null allocation result produces `E_OUTOFMEMORY`. Other outputs can already have been processed.<!-- d3d12-review-inline:end:cache-discovery:lookup-allocation:0:authored:migration-0932ce527655de2f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:E-get-ownership:0:authored:opus-split -->The driver owns the supplied or allocator-returned storage and its deallocation. A failure is not an allocation rollback: the driver must account for allocations already returned by its allocator.<!-- d3d12-review-inline:end:runtime-cache-discovery:E-get-ownership:0:authored:opus-split --></ins>

#### Parameters

`SizeInBytes`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:45:modified:revision -->Requested allocation size, in bytes.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:45:modified:revision --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:46:modified:revision -->[in, out, optional] Context supplied to the callback.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:46:modified:revision --></ins>

<a id="runtime-cache-store"></a>

### PFND3D12DDI_SHADERCACHESTOREVALUE_CB_0114

```cpp
typedef HRESULT(APIENTRY CALLBACK *PFND3D12DDI_SHADERCACHESTOREVALUE_CB_0114)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HANDLE_AND_TYPE hRTObject,
    _In_reads_bytes_(KeyLen) const void* pKey,
    SIZE_T KeyLen,
    _In_ CONST D3D12DDI_SHADER_CACHE_VALUE* pObjectCode,
    _In_opt_ CONST D3D12DDI_SHADER_CACHE_VALUE* pCompilerMetadata);
```

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:59:modified:revision -->For ordinary creation, the typed store callback writes to the device's default writable cache for the driver, not the precompiled slot, even when the selected session is writable. A store does not guarantee later residency.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:59:modified:revision --></ins>

#### Parameters

`hRTDevice`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:62:modified:revision -->Runtime device callback context.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:62:modified:revision --></ins>

`hRTObject`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:63:modified:revision -->Runtime pipeline state or state object association for the cache operation.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:63:modified:revision --></ins>

`pKey`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:60:modified:revision -->[in] The key must identify a nonempty byte sequence. Key and value byte counts must not exceed `UINT_MAX` even though the DDI uses `SIZE_T`.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:60:modified:revision --></ins>

`KeyLen`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:64:modified:revision -->Size of `pKey`, in bytes.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:64:modified:revision --></ins>

`pObjectCode`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:61:modified:revision -->[in] Object code is required. Each supplied value descriptor must identify a non-null buffer containing a nonempty value.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:61:modified:revision --></ins>

`pCompilerMetadata`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:65:modified:revision -->[in, optional] Compiler metadata value storage and byte size.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:65:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:66:modified:revision -->Store can report unavailable storage before validating its inputs. Store can return `DXGI_ERROR_ALREADY_EXISTS`, `DXGI_ERROR_CACHE_FULL` or `E_OUTOFMEMORY`, as well as invalid-argument and unavailable results. See [cache availability](#compiled-value-lookup).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:66:modified:revision --></ins>

<a id="runtime-cache-unused-value"></a>

### PFND3D12DDI_SHADERCACHEUNUSEDVALUE_CB

```cpp
typedef HRESULT(APIENTRY CALLBACK *PFND3D12DDI_SHADERCACHEUNUSEDVALUE_CB)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HANDLE_AND_TYPE hRTObject,
    _In_reads_bytes_(KeySize) const void* pKey,
    SIZE_T KeySize,
    D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAGS Flags
    );
```

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:67:modified:revision -->`pfnShaderCacheUnusedValueCb` reports an unused compiled value hit for a runtime object. The driver must supply valid runtime handles and input storage for the synchronous call.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:67:modified:revision --></ins>

#### Parameters

`hRTDevice`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:71:modified:revision -->Runtime device callback context.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:71:modified:revision --></ins>

`hRTObject`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:68:modified:revision -->Runtime pipeline state or state object association. A null object handle leaves the notification unassociated with an individual object.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:68:modified:revision --></ins>

`pKey`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:72:modified:revision -->[in] Driver-compiled value key bytes.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:72:modified:revision --></ins>

`KeySize`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:69:modified:revision -->Size of `pKey`, in bytes. The key byte count must fit `UINT_MAX`.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:69:modified:revision --></ins>

`Flags`

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:70:modified:revision -->The driver must specify `D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAG_NONE` (zero).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:70:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-discovery:RC-unused-value:1:authored:migration-c473c68ee79c71e3-0 -->An accepted unused-value notification returns `S_OK` and updates accounting only. It does not look up or evict the cache entry.<!-- d3d12-review-inline:end:cache-discovery:RC-unused-value:1:authored:migration-c473c68ee79c71e3-0 --></ins>

<ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:73:modified:revision -->The callback returns `E_INVALIDARG` for unknown flag bits or a key byte count greater than `UINT_MAX`.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:73:modified:revision --></ins>
