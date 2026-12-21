<a id="shader-cache-registration"></a>

# Shader cache registration lifecycle and target discovery

<ins><!-- d3d12-review-inline:begin:cache-registration:introduction:0:modified:source-6bfc1760b66f3c5a-0-0 -->The D3D Shader Cache Registration (D3DSCR)<!-- d3d12-review-inline:end:cache-registration:introduction:0:modified:source-6bfc1760b66f3c5a-0-0 --></ins> API is a <ins><!-- d3d12-review-inline:begin:cache-registration:introduction:0:modified:source-6bfc1760b66f3c5a-0-1 -->nano-COM-<!-- d3d12-review-inline:end:cache-registration:introduction:0:modified:source-6bfc1760b66f3c5a-0-1 --></ins>based API for managing the registration of and enumeration of <ins><!-- d3d12-review-inline:begin:cache-registration:introduction:0:modified:source-6bfc1760b66f3c5a-0-2 -->State Object Databases (SODBs) and Pre-Compiled Shader Databases (PSDBs) on the end-user system. This API is intended to be used by game installers such as the Xbox Store, Steam etc. during their game installation and update process<!-- d3d12-review-inline:end:cache-registration:introduction:0:modified:source-6bfc1760b66f3c5a-0-2 --></ins>.

<a id="availability"></a>

## Availability

<ins><!-- d3d12-review-inline:begin:cache-registration:availability:0:authored:migration-6fef5ba54f8d1ad4-0 -->The registration API is part of the released DirectX Agility SDK 1.619.5 package and its non-prerelease DirectX-Headers release. See [global interface retrieval](devices-and-capabilities.md#d3d12getinterface). The catalog, listener and service-trigger operations also depend on the corresponding Windows facilities and caller permissions.<!-- d3d12-review-inline:end:cache-registration:availability:0:authored:migration-6fef5ba54f8d1ad4-0 --></ins>

<a id="catalog-identity"></a>

## Catalog identity and persistence

<ins><!-- d3d12-review-inline:begin:cache-registration:application-concept:0:modified:migration-c09bdf02d1c061e8-0 -->`ID3DShaderCacheApplication` represents an application<!-- d3d12-review-inline:end:cache-registration:application-concept:0:modified:migration-c09bdf02d1c061e8-0 --></ins> or game installed on a system. Each application can have <ins><!-- d3d12-review-inline:begin:cache-registration:application-concept:0:modified:migration-0bab56bc024df096-1 -->zero or more Components<!-- d3d12-review-inline:end:cache-registration:application-concept:0:modified:migration-0bab56bc024df096-1 --></ins> which represent cached shader objects.

A shader component represents the pairing of one State Object Database (SODB) to <ins><!-- d3d12-review-inline:begin:cache-registration:component-concept:0:modified:source-4d180aa96a330fd8-0-0 -->zero<!-- d3d12-review-inline:end:cache-registration:component-concept:0:modified:source-4d180aa96a330fd8-0-0 --></ins> or more Pre-Compiled Shader Databases (PSDB)<ins><!-- d3d12-review-inline:begin:cache-registration:component-concept:0:modified:source-4d180aa96a330fd8-0-1 -->, identified by adapter family mappings<!-- d3d12-review-inline:end:cache-registration:component-concept:0:modified:source-4d180aa96a330fd8-0-1 --></ins>. A shader component has an identifying name as well as a file system path to the installed SODB file and associated PSDB files.

<ins><!-- d3d12-review-inline:begin:cache-registration:explorer-concept:0:modified:migration-376c509ef852e031-0 -->`ID3DShaderCacheExplorer` creates a read-only view<!-- d3d12-review-inline:end:cache-registration:explorer-concept:0:modified:migration-376c509ef852e031-0 --></ins> of the current state of the shader cache registration on the system. Any mutable operations on `ID3DShaderCacheApplication` or `ID3DShaderCacheComponent` objects obtained through this interface will fail and no state will be updated.

<ins><!-- d3d12-review-inline:begin:cache-registration:scope-meaning:0:modified:migration-690ad17901fc2386-0 -->`D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE` defines the user account scope<!-- d3d12-review-inline:end:cache-registration:scope-meaning:0:modified:migration-690ad17901fc2386-0 --></ins> of shader cache application registration. In practice this will determine the root path in the Windows registry where data will be stored. For example, if the installer is run with Windows Administrator privilege level then `D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_SYSTEM` should be used.

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:1:modified:revision -->Registrations persist independently of the interfaces returned to the caller. User registrations apply to the current user and system registrations are machine-wide. The caller must have write access to the selected scope. Selecting a scope does not elevate the caller.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:1:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:6:modified:revision -->Persistent installer, application, component and adapter family keys are case-insensitive. Installer names that differ only in case can be [active at the same time](#id3dshadercacheinstallerfactory-createinstaller) but write to the same catalog within a scope. The client must return a consistent installer name throughout its installer object's lifetime.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:6:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:2:modified:revision -->Within an installer and its scope, reusing a registered application name updates its description and executable path while retaining its components. Explorer lookup uses the full executable path, which need not be unique across names or installers. The API specifies no general precedence among scopes or installers. `pExeFilename` identifies the game even if the executable is renamed.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:2:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:3:modified:revision -->Component registration updates the named component's SODB path and replaces the paths for the supplied adapter families. It retains mappings for omitted families. Removing the component removes the entire association. Registering a path does not validate file contents or transfer file ownership. Removing a registration does not delete files.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:3:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:4:modified:revision -->Application and component objects own the metadata returned by their pointer getters. Previously acquired objects need not refresh together when the catalog changes. Catalog changes and access failures can affect counts and enumeration. A count does not lock the catalog or guarantee stable indices.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:4:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:5:modified:revision -->Registration updates do not replace a device's [already-open default cache session](runtime-cache-discovery.md#failure-and-lifetime).<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:5:modified:revision --></ins>

<a id="installation-and-updates"></a>

## Installation and updates

![Diagram representing the workflow of how the Shader Cache registration API should be used for the game store Install/Update scenario](../images/AdvancedShaderDelivery/D3DShaderCacheRegistrationAPI_Install.png "Install / Update Scenario")

This diagram demonstrates the interactions between the Game Store/Installer and the D3DSCR API during the game install and update process. A typical process is as follows:

1. The game's files are installed to the end user's machine. The SODBs are included with that step as they should be considered part of the game's content.
2. <ins><!-- d3d12-review-inline:begin:cache-registration:install-workflow:2:modified:section-pass-application -->The installer will instantiate the D3DSCR API and proceed to register the game that was just installed, providing its executable path on disk and application description to [`RegisterApplication`](#id3dshadercacheinstaller-registerapplication), then registering each SODB and its component with [`RegisterComponent`](#id3dshadercacheapplication-registercomponent).<!-- d3d12-review-inline:end:cache-registration:install-workflow:2:modified:section-pass-application --></ins>
3. <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:0:modified:revision -->The installer uses [target discovery](#target-discovery) to determine which graphics adapter families and compiler ABI versions the installed game should target. The [example](#registration-example) calls the application's [`GetPrecompileTargetCount`](#id3dshadercacheapplication-getprecompiletargetcount) and [`GetPrecompileTargets`](#id3dshadercacheapplication-getprecompiletargets).<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:0:modified:revision --></ins>
4. With the adapter and compiler information in hand the installer will fetch <ins><!-- d3d12-review-inline:begin:shader-cache-registration:architecture:0:modified:link -->a [PSDB](#preference-and-reporting)<!-- d3d12-review-inline:end:shader-cache-registration:architecture:0:modified:link --></ins> which matches the application and compiler combination from a compilation service.
5. The PSDB is installed by the installer to a disk location of its choice.
6. <ins><!-- d3d12-review-inline:begin:cache-registration:install-workflow:2:modified:section-pass-psdb -->The installer will use D3DSCR to register the newly installed PSDB for the game's component with [`RegisterComponent`](#id3dshadercacheapplication-registercomponent).<!-- d3d12-review-inline:end:cache-registration:install-workflow:2:modified:section-pass-psdb --></ins>

<a id="target-discovery"></a>

## Target discovery

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:7:modified:revision -->Installer target discovery returns compiler compatibility information for each eligible GPU adapter that supports PSDBs. Multiple adapters can belong to the same family.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:7:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:8:modified:revision -->The installer captures its adapter records at creation. Records without offline cache ABI metadata or without a present adapter at that time do not contribute. Later driver or compiler changes can affect profile queries and cause adapter omission or discovery failure without automatically refreshing the [upper bound](#id3dshadercacheinstaller-getmaxprecompiletargetcount). An application object retains its discovered target records. Driver update callbacks do not automatically refresh those records.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:8:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:9:modified:revision -->When the installer supplies a [`D3D_SHADER_CACHE_APPLICATION_DESC`](#d3d_shader_cache_application_desc), system target discovery must filter eligible adapter records to the adapters preferred for that application and sort the results by application preference. Target records of application objects created by an installer are discovered the same way. No particular Windows settings algorithm, order among equally preferred adapters, or stability across updates is specified.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:9:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:10:modified:revision -->Without an application description, installer discovery applies no application preference filter, skips the profile query and sets `ApplicationProfileVersion` to zero. This allows initial negotiation with a service without application identity. Before downloading PSDBs, the installer should check `ApplicationProfileVersion` for compatibility. To restrict discovery to preferred adapters, the installer must supply application identity.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:10:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:cache-registration:application-target-ordering:1:authored:migration-09936a0cd4311d7a-0 -->An explorer's explicit device or adapter context is caller-selected and scopes discovery to that context. A system application preference list must not silently discard that explicitly selected context. A catalog-only explorer has no adapter targets.<!-- d3d12-review-inline:end:cache-registration:application-target-ordering:1:authored:migration-09936a0cd4311d7a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:cache-registration:registration-profile-query:0:authored:migration-4d4f7426b728f11d-0 -->For an application-dependent profile query, registration resolves the adapter's family in its registered compiler, enumerates that compiler's [supported family ABI set](offline-compilation.md#id3d12compilerfactory-enumerateadapterfamilyabiversions), and chooses the greatest member within the driver's inclusive minimum/maximum ABI interval. It queries the [application profile](offline-compilation.md#id3d12compilerfactory-getapplicationprofileversion) for that compiler target and the supplied application metadata.<!-- d3d12-review-inline:end:cache-registration:registration-profile-query:0:authored:migration-4d4f7426b728f11d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:12:modified:revision -->An incompatible compiler family or an empty intersection with the driver's interval fails discovery with `DXGI_ERROR_DRIVER_INTERNAL_ERROR`. A missing registered compiler path can omit the adapter. Other compiler/adapter query failures can fail discovery. The returned record still reports the driver's ABI interval and compiler version, not a contiguous expansion of the compiler's supported ABI set and not necessarily the ABI chosen to query the profile. See [Version domains](offline-compilation.md#version-domains) and the device's [shader cache ABI support payload](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support).<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:12:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:11:modified:revision -->`CompilerVersion` is provided for informational purposes. It identifies the compiler version, which may not change when application profiles do.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:11:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:13:modified:revision -->Target discovery does not determine [runtime PSDB eligibility](runtime-cache-discovery.md#compatibility). [Compatible-output recommendations](#preference-and-reporting) are distinct from the runtime's [single-path lookup](runtime-cache-discovery.md#default-discovery) and from application preference filtering.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:13:modified:revision --></ins>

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
- <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:17:modified:revision -->If so, the client constructs a URL to request cache version Z for adapter family Y. The server returns a cached file, which the client registers with the [Shader Cache Registration API](#installation-and-updates).<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:17:modified:revision --></ins>

<a id="registration-abi"></a>
<a id="d3d_shader_cache_psdb_properties"></a>
<a id="d3d_version_number"></a>
<a id="d3d_shader_cache_compiler_properties"></a>

## Public registration ABI

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:14:modified:revision -->The registration ABI defines its own types, distinct from similarly named compiler and D3D12 types. The runtime interfaces derive from `IUnknown`. The caller implements [`ID3DShaderCacheInstallerClient`](#id3dshadercacheinstallerclient), which has exactly three methods and does not derive from `IUnknown`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:14:modified:revision --></ins>

```cpp
typedef enum D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE
{
    D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_USER,
    D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_SYSTEM
} D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE;

typedef struct D3D_SHADER_CACHE_PSDB_PROPERTIES
{
    const wchar_t* pAdapterFamily;
    const wchar_t* pPsdbPath;
} D3D_SHADER_CACHE_PSDB_PROPERTIES;

typedef enum D3D_SHADER_CACHE_TARGET_FLAGS
{
    D3D_SHADER_CACHE_TARGET_FLAG_NONE = 0,
}D3D_SHADER_CACHE_TARGET_FLAGS;

typedef union D3D_VERSION_NUMBER
{
    UINT64 Version;
    UINT16 VersionParts[4];
} D3D_VERSION_NUMBER;

typedef struct D3D_SHADER_CACHE_COMPILER_PROPERTIES
{
    wchar_t szAdapterFamily[128];
    UINT64 MinimumABISupportVersion;
    UINT64 MaximumABISupportVersion;
    D3D_VERSION_NUMBER CompilerVersion;
    D3D_VERSION_NUMBER ApplicationProfileVersion;
} D3D_SHADER_CACHE_COMPILER_PROPERTIES;

DEFINE_ENUM_FLAG_OPERATORS(D3D_SHADER_CACHE_TARGET_FLAGS)

typedef struct SC_HANDLE__ *SC_HANDLE;
```

| Public identifier | GUID |
|---|---|
| `CLSID_D3DShaderCacheInstallerFactory` | `16195a0b-607c-41f1-bf03-c7694d60a8d4` |
| `IID_ID3DShaderCacheInstallerClient` | `a16ee930-d9f6-4222-a514-244473e5d266` |
| `IID_ID3DShaderCacheComponent` | `eed1bf00-f5c7-4cf7-885c-d0f9c0cb4828` |
| `IID_ID3DShaderCacheApplication` | `fc688ee2-1b35-4913-93be-1ca3fa7df39e` |
| `IID_ID3DShaderCacheInstaller` | `bbe30de1-6318-4526-ae17-776693191bb4` |
| `IID_ID3DShaderCacheExplorer` | `90432322-32f5-487f-9264-e9390fa58b2a` |
| `IID_ID3DShaderCacheInstallerFactory` | `09b2dfe4-840f-401a-804c-0dd8aadc9e9f` |

<ins><!-- d3d12-review-inline:begin:cache-registration:field-semantics:0:authored:migration-4d6aa9bfbe07587c-0 -->`D3D_VERSION_NUMBER` uses the common version encoding. See
[Version numbers](state-object-databases-and-identity.md#d3d12_version_number) for that encoding.<!-- d3d12-review-inline:end:cache-registration:field-semantics:0:authored:migration-4d6aa9bfbe07587c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:cache-registration:target-flags-meaning:0:modified:migration-150647814bfad294-0 -->`D3D_SHADER_CACHE_TARGET_FLAGS` contains flags to modify target lookup behavior. The flags are currently reserved.<!-- d3d12-review-inline:end:cache-registration:target-flags-meaning:0:modified:migration-150647814bfad294-0 --></ins>

<ins><!-- d3d12-review-inline:begin:cache-registration:target-field-details:0:authored:migration-c343f7ab2daac207-0 -->`D3D_SHADER_CACHE_PSDB_PROPERTIES::pAdapterFamily` and `pPsdbPath` must be
NUL-terminated strings. The compiler properties' inline family storage holds
128 wide characters including the terminating NUL. See
[Version domains](offline-compilation.md#version-domains) and
[Target discovery](#target-discovery) for the target ABI, inclusive driver
interval and application profile meanings.<!-- d3d12-review-inline:end:cache-registration:target-field-details:0:authored:migration-c343f7ab2daac207-0 --></ins>

<a id="d3d_shader_cache_application_desc"></a>

### D3D_SHADER_CACHE_APPLICATION_DESC

```cpp
typedef struct D3D_SHADER_CACHE_APPLICATION_DESC
{
    const wchar_t* pExeFilename;
    const wchar_t* pName;
    D3D_VERSION_NUMBER Version;
    const wchar_t* pEngineName;
    D3D_VERSION_NUMBER EngineVersion;
} D3D_SHADER_CACHE_APPLICATION_DESC;
```

The application desc is metadata used for drivers, compilers, and the D3D12 runtime to uniquely identify an application.

#### Members

`pExeFilename`

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:15:modified:revision -->`pExeFilename` should be the filename for the main game exe, not any storefront or other game launchers.  The filename should be the game's typical filename, and does not have to match the exe filename on disk.  For example, if the game exe were simply renamed, the `pExeFilename` passed to this API does not change.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:15:modified:revision --></ins>

`pName`

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:107:modified:revision -->The application title. This is the registration name within the installer and its scope, distinct from the executable filename.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:107:modified:revision --></ins>

<a id="factory-bootstrap"></a>

## Factory bootstrap and ownership

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:16:modified:revision -->[`ID3DShaderCacheInstallerFactory`](#id3dshadercacheinstallerfactory) creates [installers](#id3dshadercacheinstallerfactory-createinstaller) and [explorers](#id3dshadercacheinstallerfactory-createexplorer). To obtain the factory, call [`D3D12GetInterface`](devices-and-capabilities.md#d3d12getinterface) with `CLSID_D3DShaderCacheInstallerFactory` and `IID_ID3DShaderCacheInstallerFactory`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:16:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:17:modified:revision -->The caller owns each returned `IUnknown` reference and must release it. When an interface output is requested from a registration API method, the method sets that output to null if interface negotiation rejects `riid`. Earlier failures do not necessarily clear the output.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:17:modified:revision --></ins>

<a id="id3dshadercacheinstallerfactory"></a>

## ID3DShaderCacheInstallerFactory

<a id="id3dshadercacheinstallerfactory-createinstaller"></a>

### ID3DShaderCacheInstallerFactory::CreateInstaller

#### Declaration

```cpp
HRESULT CreateInstaller( ID3DShaderCacheInstallerClient* pClient, REFIID riid, void** ppvInstaller);
```

#### Behavior

Creates a shader cache installer.

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstallerfactory-createinstaller-source-remarks:0:modified:migration-34c4691e6332281f-0 -->For USER scope, only a single instance of a given installer name may be active within a Windows session. For SYSTEM scope, only a single instance of a given installer name may be active across the machine. Active installer names are compared case-sensitively. Installers are identified by the name returned by the `ID3DShaderCacheInstallerClient` interface at creation time.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstallerfactory-createinstaller-source-remarks:0:modified:migration-34c4691e6332281f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:18:modified:revision -->The installer calls [`GetInstallerName`](#id3dshadercacheinstallerclient-getinstallername) and [`GetInstallerScope`](#id3dshadercacheinstallerclient-getinstallerscope) at creation. It retains the client pointer for notifications.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:18:modified:revision --></ins>

#### Parameters

[`pClient`](#id3dshadercacheinstallerclient)

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:19:modified:revision -->Required. The client must remain alive until the installer and any notification teardown have completed. The client has no `AddRef`/`Release` protocol. A caller must not unload a DLL that supplies a still-live client implementation or runtime interface.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:19:modified:revision --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:22:modified:revision -->The requested interface identifier, normally `IID_ID3DShaderCacheInstaller`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:22:modified:revision --></ins>

`ppvInstaller`

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:23:modified:revision -->Required. Receives the installer interface on success.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:23:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:STYLE-D1:0:modified:CreateInstaller -->Returns `S_OK` on success. A null client or output returns `E_INVALIDARG`. An unsupported requested interface returns `E_NOINTERFACE`. Allocation failure returns `E_OUTOFMEMORY`.<!-- d3d12-review-inline:end:cache-registration:STYLE-D1:0:modified:CreateInstaller --></ins>

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstallerfactory-createinstaller-returns:0:authored:migration-d03e457bc38c0598-0 -->A duplicate active identity can fail with `HRESULT_FROM_WIN32(ERROR_ALREADY_EXISTS)`. Access and other initialization errors propagate.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstallerfactory-createinstaller-returns:0:authored:migration-d03e457bc38c0598-0 --></ins>

<a id="id3dshadercacheinstallerfactory-createexplorer"></a>

### ID3DShaderCacheInstallerFactory::CreateExplorer

#### Declaration

```cpp
HRESULT CreateExplorer( IUnknown* pUnknown, REFIID riid, void** ppvExplorer);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:20:modified:revision -->Creates a read-only shader cache explorer. The caller need not keep the device or adapter alive to keep the returned objects' copied registration metadata valid.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:20:modified:revision --></ins>

#### Parameters

`pUnknown`

[in, optional] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:21:modified:revision -->A device or adapter that supplies the context for [target discovery](#target-discovery). A non-null object must expose `ID3D12Device`, `IDXCoreAdapter` or `IDXGIAdapter4`. A base `IDXGIAdapter` pointer is acceptable if its object supports querying `IDXGIAdapter4`. A null pointer permits catalog-only exploration with no adapter targets.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:21:modified:revision --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:24:modified:revision -->The requested interface identifier, normally `IID_ID3DShaderCacheExplorer`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:24:modified:revision --></ins>

`ppvExplorer`

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:25:modified:revision -->Required. Receives the explorer interface on success.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:25:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:STYLE-D1:0:modified:CreateExplorer -->Returns `S_OK` on success. A null output or unsupported non-null context returns `E_INVALIDARG`. An unsupported requested output interface returns `E_NOINTERFACE`. Allocation failure returns `E_OUTOFMEMORY`.<!-- d3d12-review-inline:end:cache-registration:STYLE-D1:0:modified:CreateExplorer --></ins>

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstallerfactory-createexplorer-returns:0:authored:migration-d19457f75558a299-0 -->Device feature query and adapter/context discovery failures propagate.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstallerfactory-createexplorer-returns:0:authored:migration-d19457f75558a299-0 --></ins>

<a id="id3dshadercacheinstallerclient"></a>

## ID3DShaderCacheInstallerClient

The user should instantiate their own final implementation of this interface and pass it to the D3DSCR API during `ID3DShaderCacheInstaller` creation. This object must persist for the lifetime of the `ID3DShaderCacheInstaller` object it is used with.

<a id="id3dshadercacheinstallerclient-getinstallername"></a>

### ID3DShaderCacheInstallerClient::GetInstallerName

#### Declaration

```cpp
HRESULT GetInstallerName( SIZE_T* pNameLength, wchar_t* pName);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:delivery-fixes:0:modified:name-query -->The runtime first queries the character count. If the query fails, installer creation fails without a second call. After allocating the buffer, the runtime calls the method again to retrieve the name. Unlike [`ID3DShaderCacheApplication::GetInstallerName`](#id3dshadercacheapplication-getinstallername), this method fills a buffer supplied by the runtime.<!-- d3d12-review-inline:end:shader-cache-registration:delivery-fixes:0:modified:name-query --></ins>

#### Parameters

`pNameLength`

[in, out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:37:modified:revision -->Required. With `pName == nullptr`, write the required count of `wchar_t` characters including the terminating NUL. Otherwise the input count is the buffer capacity in characters and must be at least the required count.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:37:modified:revision --></ins>

`pName`

[out, optional] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:38:modified:revision -->If non-null, write the NUL-terminated name within the supplied capacity. The client must not write beyond an undersized buffer.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:38:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:39:modified:revision -->The client returns `S_OK` when it supplies the requested length or name and a failure `HRESULT` otherwise. Installer creation propagates a failed client result. The [example](#registration-example) uses `E_INVALIDARG` for null `pNameLength` or insufficient capacity. The short-buffer code is implementation-specific.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:39:modified:revision --></ins>

<a id="id3dshadercacheinstallerclient-getinstallerscope"></a>

### ID3DShaderCacheInstallerClient::GetInstallerScope

#### Declaration

```cpp
D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE GetInstallerScope();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:40:modified:revision -->Returns the [registration scope](#catalog-identity) selected by the client.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:40:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstallerclient-getinstallerscope-returns:0:authored:migration-4252296b823898d4-0 -->`D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_USER` or `D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_SYSTEM`.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstallerclient-getinstallerscope-returns:0:authored:migration-4252296b823898d4-0 --></ins>

<a id="id3dshadercacheinstallerclient-handledriverupdate"></a>

### ID3DShaderCacheInstallerClient::HandleDriverUpdate

#### Declaration

```cpp
HRESULT HandleDriverUpdate( ID3DShaderCacheInstaller* pInstaller);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:41:modified:revision -->The system calls this method asynchronously to notify a [subscribed installer](#id3dshadercacheinstaller-registerdriverupdatelistener) of a graphics driver installation or update. Notification does not download, recompile or replace caches or update the catalog.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:41:modified:revision --></ins>

#### Parameters

`pInstaller`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:43:modified:revision -->A borrowed pointer to the notifying installer. The client must remain valid throughout callbacks and [listener teardown](#id3dshadercacheinstaller-unregisterdriverupdatelistener).<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:43:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstallerclient-handledriverupdate-returns:0:authored:migration-43baf2449e881551-0 -->The client returns an `HRESULT` describing its handling.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstallerclient-handledriverupdate-returns:0:authored:migration-43baf2449e881551-0 --></ins>

<a id="id3dshadercacheinstaller"></a>

## ID3DShaderCacheInstaller

<ins><!-- d3d12-review-inline:begin:cache-registration:installer-purpose:0:modified:migration-4aa2218eb9ab7795-0 -->`ID3DShaderCacheInstaller` manages<!-- d3d12-review-inline:end:cache-registration:installer-purpose:0:modified:migration-4aa2218eb9ab7795-0 --></ins> the registration of applications and their associated SODBs and PSDBs.

<a id="id3dshadercacheinstaller-registerapplication"></a>

### ID3DShaderCacheInstaller::RegisterApplication

#### Declaration

```cpp
HRESULT RegisterApplication( const wchar_t* pExePath, const D3D_SHADER_CACHE_APPLICATION_DESC* pApplicationDesc, REFIID riid, void** ppvApp);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:45:modified:revision -->Registers or updates application metadata within this installer and scope. See [Catalog identity and persistence](#catalog-identity).<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:45:modified:revision --></ins>

#### Parameters

`pExePath`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:46:modified:revision -->Required. The nonempty, NUL-terminated full path to the main game executable. Explorer lookup uses this path, so consider any hard links.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:46:modified:revision --></ins>

[`pApplicationDesc`](#d3d_shader_cache_application_desc)

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:47:modified:revision -->Required. `pName` and `pExeFilename` must be nonempty, NUL-terminated strings. `pEngineName` may be null and is then read back as an empty string. The method copies the input strings, including the executable path, so the caller need not retain them after the call.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:47:modified:revision --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:26:modified:revision -->The requested interface identifier, normally `IID_ID3DShaderCacheApplication`. The method skips interface negotiation if the output pointer is null.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:26:modified:revision --></ins>

`ppvApp`

[out, optional] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:27:modified:revision -->Receives the application interface. If `ppvApp` is null, the method registers the application without returning an object.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:27:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:STYLE-D1:0:modified:RegisterApplication -->Returns `S_OK` on success. The described missing or empty required values return `E_INVALIDARG`. An unsupported requested interface returns `E_NOINTERFACE` when an object is requested. Allocation, permission and persistent catalog errors can propagate.<!-- d3d12-review-inline:end:cache-registration:STYLE-D1:0:modified:RegisterApplication --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:48:modified:revision -->Persistent registration can complete before output object creation or interface negotiation fails.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:48:modified:revision --></ins>

<a id="id3dshadercacheinstaller-removeapplication"></a>

### ID3DShaderCacheInstaller::RemoveApplication

#### Declaration

```cpp
HRESULT RemoveApplication( ID3DShaderCacheApplication* pApplication);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:51:modified:revision -->Removes the application's registration and its component registrations from this installer's catalog.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:51:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:49:modified:revision -->Successful removal invalidates the object supplied in `pApplication`. The caller retains responsibility for releasing its reference and should treat cached application indices as invalid.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:49:modified:revision --></ins>

#### Parameters

`pApplication`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:52:modified:revision -->Required. A runtime-provided application object identifying a registration belonging to this installer and scope. Holding a read-only application view does not prevent a separately held mutable installer from removing its registration.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:52:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstaller-removeapplication-returns:0:authored:migration-b95629787f483bf4-0 -->`S_OK` on success; `E_INVALIDARG` for a null object or an object whose installer identity does not match; allocation, permission and catalog failures can propagate. The supplied object can be invalidated before a persistent deletion later fails, so failure does not guarantee its continued usability.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstaller-removeapplication-returns:0:authored:migration-b95629787f483bf4-0 --></ins>

<a id="id3dshadercacheinstaller-getapplicationcount"></a>

### ID3DShaderCacheInstaller::GetApplicationCount

#### Declaration

```cpp
UINT GetApplicationCount();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:55:modified:revision -->Counts this installer's registered applications in its selected scope.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:55:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:56:modified:revision -->The application count. A catalog read failure can yield zero.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:56:modified:revision --></ins>

<a id="id3dshadercacheinstaller-getapplication"></a>

### ID3DShaderCacheInstaller::GetApplication

#### Declaration

```cpp
HRESULT GetApplication( UINT index, REFIID riid, void** ppvApp);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:67:modified:revision -->Retrieves an application from this installer's catalog. Removals and other catalog changes can invalidate cached positions.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:67:modified:revision --></ins>

#### Parameters

`index`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:65:modified:revision -->The zero-based index of an existing application.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:65:modified:revision --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:28:modified:revision -->The requested interface identifier, normally `IID_ID3DShaderCacheApplication`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:28:modified:revision --></ins>

`ppvApp`

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:29:modified:revision -->Required. Receives the application interface on success.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:29:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:68:modified:revision -->Returns `S_OK` on success, `E_INVALIDARG` for an index at or beyond the current count and `E_NOINTERFACE` for an unsupported interface. Catalog and allocation failures can propagate.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:68:modified:revision --></ins>

<a id="id3dshadercacheinstaller-clearallstate"></a>

### ID3DShaderCacheInstaller::ClearAllState

#### Declaration

```cpp
HRESULT ClearAllState();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:64:modified:revision -->Clears the application and component registrations belonging to this installer in its selected scope. Files, listener subscriptions and service triggers remain intact. Outstanding application and component objects need not refresh or become invalid together.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:64:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:57:modified:revision -->Returns `S_OK` on success. Permission, catalog and allocation errors can propagate. The operation does not guarantee rollback on failure.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:57:modified:revision --></ins>

<a id="id3dshadercacheinstaller-getmaxprecompiletargetcount"></a>

### ID3DShaderCacheInstaller::GetMaxPrecompileTargetCount

#### Declaration

```cpp
UINT GetMaxPrecompileTargetCount();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:69:modified:revision -->Provides an upper bound for sizing the installer's [`GetPrecompileTargets`](#id3dshadercacheinstaller-getprecompiletargets) array from the adapter records [captured at creation](#target-discovery). Later adapter removal does not automatically reduce the bound.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:69:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:70:modified:revision -->An upper bound on the target count. Application preference filtering and later profile query omissions can produce fewer entries.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:70:modified:revision --></ins>

<a id="id3dshadercacheinstaller-getprecompiletargets"></a>

### ID3DShaderCacheInstaller::GetPrecompileTargets

#### Declaration

```cpp
HRESULT GetPrecompileTargets( const D3D_SHADER_CACHE_APPLICATION_DESC* pApplicationDesc, UINT* pArraySize, D3D_SHADER_CACHE_COMPILER_PROPERTIES* pArray, D3D_SHADER_CACHE_TARGET_FLAGS flags);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:71:modified:revision -->Retrieves compiler properties from the installer's [captured adapter records](#target-discovery).<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:71:modified:revision --></ins>

#### Parameters

[`pApplicationDesc`](#d3d_shader_cache_application_desc)

[in, optional] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:72:modified:revision -->Null requests profile-independent [target discovery](#target-discovery). Otherwise `pExeFilename` and `pName` must be readable NUL-terminated strings. `pEngineName` is optional and must be readable and NUL-terminated when non-null. The description and strings must remain valid for the call. The method does not retain them.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:72:modified:revision --></ins>

`pArraySize`

[in, out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:73:modified:revision -->Required. On input, the array capacity in structures. On `S_OK` or `DXGI_ERROR_MORE_DATA`, the available count, which can exceed that capacity. [`GetMaxPrecompileTargetCount`](#id3dshadercacheinstaller-getmaxprecompiletargetcount) provides an upper bound.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:73:modified:revision --></ins>

[`pArray`](#d3d_shader_cache_compiler_properties)

[out, optional] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:74:modified:revision -->Caller-owned storage for the input capacity. The method writes the prefix that fits and zero-initializes unused elements. With zero capacity it writes no elements. `pArray` may be null only with zero capacity. Family strings are stored inline and need no separate release.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:74:modified:revision --></ins>

`flags`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:75:modified:revision -->Must be `D3D_SHADER_CACHE_TARGET_FLAG_NONE`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:75:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstaller-getprecompiletargets-returns:0:authored:migration-9a623693f0ae6b2b-0 -->`S_OK` when the available count fits the supplied capacity, including an empty result. `DXGI_ERROR_MORE_DATA` when the count exceeds capacity. The updated count describes available entries and a prefix may already have been written. `E_INVALIDARG` for nonzero reserved flags. `DXGI_ERROR_DRIVER_INTERNAL_ERROR` for an incompatible compiler family or no supported compiler ABI in the inclusive driver interval. Allocation and other discovery failures propagate. A count query and a later fill are separate calls.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstaller-getprecompiletargets-returns:0:authored:migration-9a623693f0ae6b2b-0 --></ins>

<a id="id3dshadercacheinstaller-registerdriverupdatelistener"></a>

### ID3DShaderCacheInstaller::RegisterDriverUpdateListener

#### Declaration

```cpp
HRESULT RegisterDriverUpdateListener();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:44:modified:revision -->Subscribes the installer to graphics driver installation and update notifications through [`HandleDriverUpdate`](#id3dshadercacheinstallerclient-handledriverupdate).<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:44:modified:revision --></ins>

When a new driver is available on the system the installer will need to review applications it has registered to determine if the PSDBs associated with the device have been <ins><!-- d3d12-review-inline:begin:shader-cache-registration:architecture:3:modified:link -->[invalidated](runtime-cache-discovery.md#compatibility)<!-- d3d12-review-inline:end:shader-cache-registration:architecture:3:modified:link --></ins>.

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstaller-registerdriverupdatelistener-behavior:0:authored:migration-b89991e8d1dcd002-0 -->There is one active listener subscription per installer object.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstaller-registerdriverupdatelistener-behavior:0:authored:migration-b89991e8d1dcd002-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:STYLE-D1:0:modified:RegisterListener -->Returns `S_OK` on successful subscription. Repeated registration on an already subscribed installer returns `DXGI_ERROR_ALREADY_EXISTS`. Notification query or subscription failure returns `E_FAIL`.<!-- d3d12-review-inline:end:cache-registration:STYLE-D1:0:modified:RegisterListener --></ins>

<a id="id3dshadercacheinstaller-unregisterdriverupdatelistener"></a>

### ID3DShaderCacheInstaller::UnregisterDriverUpdateListener

#### Declaration

```cpp
HRESULT UnregisterDriverUpdateListener();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:42:modified:revision -->Removes this installer's listener subscription. Successful removal and installer destruction both wait for outstanding notifications to complete. Installer destruction tears down the subscription. Neither operation removes a separately configured service trigger.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:42:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:STYLE-D1:0:modified:UnregisterListener -->Returns `S_OK` on successful removal. With no registered listener, the method returns `E_INVALIDARG`. Notification teardown failure returns `E_FAIL`.<!-- d3d12-review-inline:end:cache-registration:STYLE-D1:0:modified:UnregisterListener --></ins>

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstaller-unregisterdriverupdatelistener-returns:0:authored:migration-93363f47a10ce64b-0 -->A failed removal must not be treated as proof that callbacks can no longer occur.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstaller-unregisterdriverupdatelistener-returns:0:authored:migration-93363f47a10ce64b-0 --></ins>

<a id="id3dshadercacheinstaller-registerservicedriverupdatetrigger"></a>

### ID3DShaderCacheInstaller::RegisterServiceDriverUpdateTrigger

#### Declaration

```cpp
HRESULT RegisterServiceDriverUpdateTrigger(SC_HANDLE hServiceHandle);
```

#### Behavior

This function registers a Windows service trigger that will automatically start a service when a driver is installed or updated. This service trigger should be used to review registered applications to determine if the PSDBs associated with the device have been invalidated.

`ChangeServiceConfig2W` and related Win32 APIs can be used to modify the <ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheinstaller-registerservicedriverupdatetrigger-source-remarks:1:modified:source-0d99ac6dbd8a25ff-0-0 -->supplied<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheinstaller-registerservicedriverupdatetrigger-source-remarks:1:modified:source-0d99ac6dbd8a25ff-0-0 --></ins> service's `SERVICE_CONFIG_TRIGGER_INFO` if required.

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:78:modified:revision -->The method preserves unrelated triggers. The service configuration persists independently of the installer object and its in-process listener. Starting the service does not itself update registrations or fetch PSDBs.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:78:modified:revision --></ins>

#### Parameters

`hServiceHandle`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:80:modified:revision -->A borrowed Windows service handle with `SERVICE_QUERY_CONFIG` and `SERVICE_CHANGE_CONFIG` access. The caller keeps the handle valid for the call and closes it using the service API.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:80:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:STYLE-D1:0:modified:RegisterServiceTrigger -->Returns `S_OK` on success. An existing matching trigger returns `DXGI_ERROR_ALREADY_EXISTS`. Denied service configuration access returns `E_ACCESSDENIED`. An invalid service handle detected during query returns `E_INVALIDARG`. Other query or change failures return `E_FAIL`.<!-- d3d12-review-inline:end:cache-registration:STYLE-D1:0:modified:RegisterServiceTrigger --></ins>

<a id="id3dshadercacheinstaller-unregisterservicedriverupdatetrigger"></a>

### ID3DShaderCacheInstaller::UnregisterServiceDriverUpdateTrigger

#### Declaration

```cpp
HRESULT UnregisterServiceDriverUpdateTrigger(SC_HANDLE hServiceHandle);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:79:modified:revision -->Removes matching driver update trigger data from the specified service, retaining unrelated trigger data and triggers. Removal does not stop the service or remove a live installer listener.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:79:modified:revision --></ins>

#### Parameters

`hServiceHandle`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:81:modified:revision -->A borrowed Windows service handle with `SERVICE_QUERY_CONFIG` and `SERVICE_CHANGE_CONFIG` access. The caller keeps the handle valid for the call and closes it using the service API.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:81:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:STYLE-D1:0:modified:UnregisterServiceTrigger -->Returns `S_OK` on success. If no matching trigger is present, the method returns `DXGI_ERROR_NOT_FOUND`. Denied access returns `E_ACCESSDENIED`. An invalid service handle detected during query returns `E_INVALIDARG`. Other query or change failures return `E_FAIL`.<!-- d3d12-review-inline:end:cache-registration:STYLE-D1:0:modified:UnregisterServiceTrigger --></ins>

<a id="id3dshadercacheexplorer"></a>

## ID3DShaderCacheExplorer

<a id="id3dshadercacheexplorer-getapplicationfromexepath"></a>

### ID3DShaderCacheExplorer::GetApplicationFromExePath

#### Declaration

```cpp
HRESULT GetApplicationFromExePath( const wchar_t* pFullExePath, REFIID riid, void** ppvApp);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:63:modified:revision -->Searches system and current-user registrations by full executable path and returns a read-only application object.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:63:modified:revision --></ins>

#### Parameters

`pFullExePath`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:103:modified:revision -->Required. The NUL-terminated full executable path, not the application's `pExeFilename` metadata.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:103:modified:revision --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:34:modified:revision -->The requested interface identifier, normally `IID_ID3DShaderCacheApplication`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:34:modified:revision --></ins>

`ppvApp`

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:35:modified:revision -->Required. Receives the application interface on success.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:35:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:104:modified:revision -->`S_OK` on success; `E_INVALIDARG` for a null path or output; `E_NOINTERFACE` for an unsupported requested interface. A catalog search that completes without a matching application returns `E_FAIL`. Catalog/allocation/context-dependent discovery errors can propagate.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:104:modified:revision --></ins>

<a id="id3dshadercacheapplication"></a>

## ID3DShaderCacheApplication

<a id="id3dshadercacheapplication-getexepath"></a>

### ID3DShaderCacheApplication::GetExePath

#### Declaration

```cpp
HRESULT GetExePath( const wchar_t** pExePath);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheapplication-getexepath-behavior:0:authored:migration-b179c58ea4afaf1d-0 -->Returns the object's stored full executable path. This is the registration lookup path, not the canonical application `pExeFilename` metadata.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheapplication-getexepath-behavior:0:authored:migration-b179c58ea4afaf1d-0 --></ins>

#### Parameters

`pExePath`

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:83:modified:revision -->`pExePath` is required. On success it receives a borrowed NUL-terminated wide string pointer owned by the application object. The caller must not use the string after releasing the application.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:83:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheapplication-getexepath-returns:0:authored:migration-c7ac6b08434b3957-0 -->`S_OK` on success; `E_INVALIDARG` for a null output; `DXGI_ERROR_NOT_CURRENT` for an explicitly invalidated application. Failure does not clear an otherwise valid output variable.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheapplication-getexepath-returns:0:authored:migration-c7ac6b08434b3957-0 --></ins>

<a id="id3dshadercacheapplication-getdesc"></a>

### ID3DShaderCacheApplication::GetDesc

#### Declaration

```cpp
HRESULT GetDesc( D3D_SHADER_CACHE_APPLICATION_DESC* pApplicationDesc);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:82:modified:revision -->Retrieves the application object's retained description.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:82:modified:revision --></ins>

#### Parameters

[`pApplicationDesc`](#d3d_shader_cache_application_desc)

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:84:modified:revision -->`pApplicationDesc` is required and points to caller-owned structure storage. The returned string pointers are borrowed from the application object and must not be freed or used after it is released. The version values are copied.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:84:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheapplication-getdesc-returns:0:authored:migration-f5f178f4b0702586-0 -->`S_OK` on success; `E_INVALIDARG` for null output; `DXGI_ERROR_NOT_CURRENT` for an explicitly invalidated application. Failure does not promise to zero the structure or initialize its pointers.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheapplication-getdesc-returns:0:authored:migration-f5f178f4b0702586-0 --></ins>

<a id="id3dshadercacheapplication-getinstallername"></a>

### ID3DShaderCacheApplication::GetInstallerName

#### Declaration

```cpp
HRESULT GetInstallerName( const wchar_t** pInstallerName);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheapplication-getinstallername-source-behavior:0:authored:migration-a75601883fa3dba2-0 -->Retrieves the installer's name.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheapplication-getinstallername-source-behavior:0:authored:migration-a75601883fa3dba2-0 --></ins>

#### Parameters

`pInstallerName`

[out] <ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheapplication-getinstallername-parameters:1:authored:migration-cabc7d8bb402fe88-0 -->`pInstallerName` is required. It receives a borrowed NUL-terminated wide string pointer with application object lifetime.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheapplication-getinstallername-parameters:1:authored:migration-cabc7d8bb402fe88-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheapplication-getinstallername-returns:0:authored:migration-6f5e25a8792645fc-0 -->`S_OK` on success; `E_INVALIDARG` for a null output; `DXGI_ERROR_NOT_CURRENT` for an explicitly invalidated application. Failure does not promise output clearing.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheapplication-getinstallername-returns:0:authored:migration-6f5e25a8792645fc-0 --></ins>

<a id="id3dshadercacheapplication-registercomponent"></a>

### ID3DShaderCacheApplication::RegisterComponent

#### Declaration

```cpp
HRESULT RegisterComponent( const wchar_t* pName, const wchar_t* pStateObjectDBPath, UINT NumPSDB, const D3D_SHADER_CACHE_PSDB_PROPERTIES* pPSDBs, REFIID riid, void** ppvComponent);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:87:modified:revision -->Registers or updates a named component's SODB path and family-to-PSDB mappings. See [Catalog identity and persistence](#catalog-identity) for partial updates and read-only views.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:87:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:88:modified:revision -->The case-sensitive name [`default`](runtime-cache-discovery.md#default-discovery) should be used when the application is not explicitly expecting to find a component by a different name.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:88:modified:revision --></ins>

#### Parameters

`pName`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:89:modified:revision -->Required. A nonempty, NUL-terminated component name.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:89:modified:revision --></ins>

`pStateObjectDBPath`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:90:modified:revision -->Required. A NUL-terminated path to the state object database.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:90:modified:revision --></ins>

`NumPSDB`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:91:modified:revision -->The number of PSDB properties in `pPSDBs`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:91:modified:revision --></ins>

[`pPSDBs`](#d3d_shader_cache_psdb_properties)

[in, optional] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:92:modified:revision -->An array of `NumPSDB` structures with required NUL-terminated family and path strings. With zero entries the method does not dereference the array. The method copies the input strings.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:92:modified:revision --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:30:modified:revision -->The requested interface identifier, normally `IID_ID3DShaderCacheComponent`. The method skips interface negotiation if the output pointer is null.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:30:modified:revision --></ins>

`ppvComponent`

[out, optional] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:31:modified:revision -->Receives the component interface. If `ppvComponent` is null, the method registers the component without returning an object.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:31:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:STYLE-D1:0:modified:RegisterComponent -->Returns `S_OK` on success. A missing or empty name returns `E_INVALIDARG`. An explicitly invalidated application returns `DXGI_ERROR_NOT_CURRENT`. An unsupported requested output interface returns `E_NOINTERFACE`. Permission, allocation and catalog failures can propagate.<!-- d3d12-review-inline:end:cache-registration:STYLE-D1:0:modified:RegisterComponent --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:93:modified:revision -->Registration can complete before output object creation or interface negotiation fails.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:93:modified:revision --></ins>

<a id="id3dshadercacheapplication-removecomponent"></a>

### ID3DShaderCacheApplication::RemoveComponent

#### Declaration

```cpp
HRESULT RemoveComponent( ID3DShaderCacheComponent* pComponent);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:53:modified:revision -->Removes the component registration and its family-to-PSDB mappings. See [Catalog identity and persistence](#catalog-identity).<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:53:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:50:modified:revision -->Successful removal invalidates the object supplied in `pComponent`. The caller retains responsibility for releasing its reference and should treat cached component indices as invalid.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:50:modified:revision --></ins>

#### Parameters

`pComponent`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:54:modified:revision -->Required. The component must belong to this application.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:54:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheapplication-removecomponent-returns:0:authored:migration-cc49511e8c0f53eb-0 -->`S_OK` on success; `E_INVALIDARG` for a null component; permission, allocation and catalog errors can propagate. The supplied object can be invalidated before later deletion failure.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheapplication-removecomponent-returns:0:authored:migration-cc49511e8c0f53eb-0 --></ins>

<a id="id3dshadercacheapplication-getcomponentcount"></a>

### ID3DShaderCacheApplication::GetComponentCount

#### Declaration

```cpp
UINT GetComponentCount();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:58:modified:revision -->Counts registered components of this application.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:58:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:59:modified:revision -->The component count. Missing component state or a catalog read failure can produce zero.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:59:modified:revision --></ins>

<a id="id3dshadercacheapplication-getcomponent"></a>

### ID3DShaderCacheApplication::GetComponent

#### Declaration

```cpp
HRESULT GetComponent( UINT index, REFIID riid, void** ppvComponent);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:60:modified:revision -->Retrieves a registered component of this application.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:60:modified:revision --></ins>

#### Parameters

`index`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:66:modified:revision -->The zero-based index of an existing component.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:66:modified:revision --></ins>

`riid`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:32:modified:revision -->The requested interface identifier, normally `IID_ID3DShaderCacheComponent`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:32:modified:revision --></ins>

`ppvComponent`

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:33:modified:revision -->Required. Receives the component interface on success.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:33:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheapplication-getcomponent-returns:0:authored:migration-96c92e51823a87f7-0 -->`S_OK` only when acquisition succeeds and returns the requested component interface; `E_INVALIDARG` for an index outside the currently enumerated components; `E_NOINTERFACE` for an unsupported requested interface. Enumeration, read and open failures, including a change between enumeration and opening, must be propagated as a failure `HRESULT`. No single error code is required for every catalog change race, and no `S_FALSE` end marker or stable snapshot is specified.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheapplication-getcomponent-returns:0:authored:migration-96c92e51823a87f7-0 --></ins>

<a id="id3dshadercacheapplication-getprecompiletargetcount"></a>

### ID3DShaderCacheApplication::GetPrecompileTargetCount

#### Declaration

```cpp
UINT GetPrecompileTargetCount(D3D_SHADER_CACHE_TARGET_FLAGS flags);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:94:modified:revision -->Counts this application's [retained target records](#target-discovery) for [`GetPrecompileTargets`](#id3dshadercacheapplication-getprecompiletargets).<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:94:modified:revision --></ins>

#### Parameters

`flags`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:76:modified:revision -->Must be `D3D_SHADER_CACHE_TARGET_FLAG_NONE`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:76:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:61:modified:revision -->The target count, or zero for nonzero reserved flags or an explicitly invalidated application.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:61:modified:revision --></ins>

<a id="id3dshadercacheapplication-getprecompiletargets"></a>

### ID3DShaderCacheApplication::GetPrecompileTargets

#### Declaration

```cpp
HRESULT GetPrecompileTargets( UINT ArraySize, D3D_SHADER_CACHE_COMPILER_PROPERTIES* pArray, D3D_SHADER_CACHE_TARGET_FLAGS flags);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercacheapplication-getprecompiletargets-behavior:0:authored:migration-b74ef36bc1234825-0 -->Copies the prefix of this application's retained target records that fits `ArraySize`. A short array is not an [installer-style count query](#id3dshadercacheinstaller-getprecompiletargets) and does not report the number omitted. Capacity larger than the count does not define values for the unused tail.<!-- d3d12-review-inline:end:cache-registration:id3dshadercacheapplication-getprecompiletargets-behavior:0:authored:migration-b74ef36bc1234825-0 --></ins>

#### Parameters

`ArraySize`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:95:modified:revision -->The capacity in structures. [`GetPrecompileTargetCount`](#id3dshadercacheapplication-getprecompiletargetcount) gives the full count. Zero capacity copies no elements.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:95:modified:revision --></ins>

[`pArray`](#d3d_shader_cache_compiler_properties)

[out, optional] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:96:modified:revision -->Caller-owned writable storage for the copied elements. `pArray` must be non-null for positive capacity. Family strings are stored inline.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:96:modified:revision --></ins>

`flags`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:77:modified:revision -->Must be `D3D_SHADER_CACHE_TARGET_FLAG_NONE`.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:77:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:99:modified:revision -->Returns `S_OK` for a valid prefix copy, even when the capacity is zero or too small for all targets. The method returns `E_INVALIDARG` for nonzero reserved flags and `DXGI_ERROR_NOT_CURRENT` for an explicitly invalidated application. Output initialization on failure is unspecified.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:99:modified:revision --></ins>

<a id="id3dshadercachecomponent"></a>

## ID3DShaderCacheComponent

<a id="id3dshadercachecomponent-getcomponentname"></a>

### ID3DShaderCacheComponent::GetComponentName

#### Declaration

```cpp
HRESULT GetComponentName( const wchar_t** pName);
```

#### Behavior

Retrieves the name of the component.

#### Parameters

`pName`

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:85:modified:revision -->`pName` is required. On success it receives a borrowed NUL-terminated wide string owned by the component. Keep the component alive. Do not modify or free the string.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:85:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercachecomponent-getcomponentname-returns:0:authored:migration-d4d2db511f803c3f-0 -->`S_OK` on success; `E_INVALIDARG` for a null output; `DXGI_ERROR_NOT_CURRENT` after explicit invalidation. On that invalidated-object path this getter sets a valid `*pName` to null.<!-- d3d12-review-inline:end:cache-registration:id3dshadercachecomponent-getcomponentname-returns:0:authored:migration-d4d2db511f803c3f-0 --></ins>

<a id="id3dshadercachecomponent-getstateobjectdatabasepath"></a>

### ID3DShaderCacheComponent::GetStateObjectDatabasePath

#### Declaration

```cpp
HRESULT GetStateObjectDatabasePath( const wchar_t** pPath);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercachecomponent-getstateobjectdatabasepath-behavior:0:authored:migration-8e55873f03f6b37a-0 -->Returns the component object's retained SODB path. It does not open or validate the SODB.<!-- d3d12-review-inline:end:cache-registration:id3dshadercachecomponent-getstateobjectdatabasepath-behavior:0:authored:migration-8e55873f03f6b37a-0 --></ins>

#### Parameters

`pPath`

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:86:modified:revision -->`pPath` is required and receives a borrowed NUL-terminated wide string owned by the component.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:86:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercachecomponent-getstateobjectdatabasepath-returns:0:authored:migration-00915f9865486e3d-0 -->`S_OK` on success; `E_INVALIDARG` for a null output; `DXGI_ERROR_NOT_CURRENT` after explicit invalidation. Unlike `GetComponentName`, this getter does not promise to null the output on invalidation.<!-- d3d12-review-inline:end:cache-registration:id3dshadercachecomponent-getstateobjectdatabasepath-returns:0:authored:migration-00915f9865486e3d-0 --></ins>

<a id="id3dshadercachecomponent-getprecompiledcachepath"></a>

### ID3DShaderCacheComponent::GetPrecompiledCachePath

#### Declaration

```cpp
HRESULT GetPrecompiledCachePath( const wchar_t* pAdapterFamily, const wchar_t** pPath);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:98:modified:revision -->Looks up the component object's retained PSDB path by exact, case-sensitive adapter family name comparison. The [persistent catalog](#catalog-identity) compares family keys case-insensitively.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:98:modified:revision --></ins>

#### Parameters

`pAdapterFamily`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:97:modified:revision -->Required. A NUL-terminated adapter family identifier.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:97:modified:revision --></ins>

`pPath`

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:100:modified:revision -->Required. On success, receives a borrowed NUL-terminated string owned by the component.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:100:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:STYLE-D1:0:modified:GetPrecompiledCachePath -->Returns `S_OK` on a matching family. If no retained mapping matches the family, the method returns `DXGI_ERROR_NOT_FOUND`. Null family or output pointers return `E_INVALIDARG`. An explicitly invalidated component returns `DXGI_ERROR_NOT_CURRENT`.<!-- d3d12-review-inline:end:cache-registration:STYLE-D1:0:modified:GetPrecompiledCachePath --></ins>

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercachecomponent-getprecompiledcachepath-returns:0:authored:migration-82233413b4337f12-0 -->No output reset is guaranteed on failure.<!-- d3d12-review-inline:end:cache-registration:id3dshadercachecomponent-getprecompiledcachepath-returns:0:authored:migration-82233413b4337f12-0 --></ins>

<a id="id3dshadercachecomponent-getprecompiledshaderdatabasecount"></a>

### ID3DShaderCacheComponent::GetPrecompiledShaderDatabaseCount

#### Declaration

```cpp
UINT GetPrecompiledShaderDatabaseCount();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:62:modified:revision -->Counts retained nonempty PSDB path mappings by family in this component object.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:62:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercachecomponent-getprecompiledshaderdatabasecount-returns:0:authored:migration-e22403f6f2654ea4-0 -->The number of retained family mappings, or zero for an explicitly invalidated component.<!-- d3d12-review-inline:end:cache-registration:id3dshadercachecomponent-getprecompiledshaderdatabasecount-returns:0:authored:migration-e22403f6f2654ea4-0 --></ins>

<a id="id3dshadercachecomponent-getprecompiledshaderdatabases"></a>

### ID3DShaderCacheComponent::GetPrecompiledShaderDatabases

#### Declaration

```cpp
HRESULT GetPrecompiledShaderDatabases( UINT ArraySize, D3D_SHADER_CACHE_PSDB_PROPERTIES * pPSDBs);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercachecomponent-getprecompiledshaderdatabases-behavior:0:authored:migration-5d1776632f4a8e35-0 -->Returns the component object's retained family/path mappings.<!-- d3d12-review-inline:end:cache-registration:id3dshadercachecomponent-getprecompiledshaderdatabases-behavior:0:authored:migration-5d1776632f4a8e35-0 --></ins>

#### Parameters

`ArraySize`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:101:modified:revision -->Must equal the result of [`GetPrecompiledShaderDatabaseCount`](#id3dshadercachecomponent-getprecompiledshaderdatabasecount) for this component.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:101:modified:revision --></ins>

[`pPSDBs`](#d3d_shader_cache_psdb_properties)

[out] <ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:102:modified:revision -->Required even when the count is zero. The caller supplies structure storage. Each returned family or path pointer is borrowed from the component and must not be modified, freed or used after the component's lifetime.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:102:modified:revision --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:cache-registration:id3dshadercachecomponent-getprecompiledshaderdatabases-returns:0:authored:migration-addf015b2ee23885-0 -->`S_OK` when the array size exactly matches and the output is non-null; `E_INVALIDARG` for mismatched size or null array, including a null array with zero size; `DXGI_ERROR_NOT_CURRENT` after explicit invalidation. Failure does not promise to initialize the array.<!-- d3d12-review-inline:end:cache-registration:id3dshadercachecomponent-getprecompiledshaderdatabases-returns:0:authored:migration-addf015b2ee23885-0 --></ins>

<a id="registration-example"></a>

## Example

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:destination-20261218:105:modified:revision -->The example uses an isolated installer catalog because [`ClearAllState`](#id3dshadercacheinstaller-clearallstate) clears all of that installer's registrations in the selected scope. The single placeholder path stands for the PSDB selected for each registered family. Adapters in the same family share a mapping. The example assumes the catalog and target families remain unchanged between registration and readback. It uses store-owned paths, skips PSDB content verification and allows zero targets. It assumes `VERIFY_SUCCEEDED`, a COM smart pointer and standard C++ library types.<!-- d3d12-review-inline:end:shader-cache-registration:destination-20261218:105:modified:revision --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache-registration:architecture:5:authored:named-component -->The example reads back the named component `PsoLib`. [Automatic discovery](runtime-cache-discovery.md#default-discovery) looks for `default`.<!-- d3d12-review-inline:end:shader-cache-registration:architecture:5:authored:named-component --></ins>

```cpp
    struct BasicClient : public ID3DShaderCacheInstallerClient
    {
        BasicClient(const wchar_t* pName) : m_name(pName) {}

        HRESULT __stdcall GetInstallerName(SIZE_T* pNameLength,wchar_t* pName) override
        {
            if (pNameLength == nullptr)
            {
                return E_INVALIDARG;
            }

            if (pName == nullptr)
            {
                *pNameLength = m_name.length() + 1;
                return S_OK;
            }

            if (*pNameLength < m_name.length() + 1)
            {
                return E_INVALIDARG;
            }

            wcscpy_s(pName, *pNameLength, m_name.c_str());

            return S_OK;
        }

        D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE __stdcall GetInstallerScope(void) override
        {
            return D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_USER;
        }
        HRESULT __stdcall HandleDriverUpdate(ID3DShaderCacheInstaller* pInstaller) override
        {
            UNREFERENCED_PARAMETER(pInstaller);
            return E_NOTIMPL;
        }

        const std::wstring m_name;
    };

    void RegisterApplications()
    {
        BasicClient Client(L"AGameStore");

        CComPtr<ID3DShaderCacheInstallerFactory> pInstallerFactory;

        VERIFY_SUCCEEDED(D3D12GetInterface(CLSID_D3DShaderCacheInstallerFactory, IID_PPV_ARGS(&pInstallerFactory)));

        CComPtr<ID3DShaderCacheInstaller> pInstaller;
        VERIFY_SUCCEEDED(pInstallerFactory->CreateInstaller(&Client, IID_PPV_ARGS(&pInstaller)));

        VERIFY_SUCCEEDED(pInstaller->ClearAllState());

        const std::wstring appInstallPath = LR"(C:\Program Files\AGame\)";
        const std::wstring appName = L"AGame";
        const std::wstring appExe = L"AGame.exe";
        const std::wstring engineName = L"TaefEngine";
        const std::wstring fullExePath = appInstallPath + appExe;
        const std::wstring sodbName = L"AGame.sodb";
        const std::wstring sodbPath = appInstallPath + sodbName;
        const std::wstring psdbName = L"AGame_target.psdb";
        const std::wstring psdPath = appInstallPath + psdbName;
        const std::wstring componentName = L"PsoLib";

        const UINT64 appVersion = 101101;
        const UINT64 engineVersion = 122122;

        // 'Install' an application
        {
            D3D_SHADER_CACHE_APPLICATION_DESC appDesc = {};
            appDesc.pName = appName.c_str();
            appDesc.pExeFilename = appExe.c_str();
            appDesc.pEngineName = engineName.c_str();
            appDesc.Version.Version = appVersion;
            appDesc.EngineVersion.Version = engineVersion;

            CComPtr<ID3DShaderCacheApplication> pApp;
            VERIFY_SUCCEEDED(pInstaller->RegisterApplication(fullExePath.c_str(), &appDesc, IID_PPV_ARGS(&pApp)));

            UINT numPrecompileTargets = pApp->GetPrecompileTargetCount(D3D_SHADER_CACHE_TARGET_FLAG_NONE);

            std::vector<D3D_SHADER_CACHE_COMPILER_PROPERTIES> compileParams(numPrecompileTargets);
            VERIFY_SUCCEEDED(pApp->GetPrecompileTargets(numPrecompileTargets, compileParams.data(), D3D_SHADER_CACHE_TARGET_FLAG_NONE));

            std::vector<D3D_SHADER_CACHE_PSDB_PROPERTIES> psdbParams;
            for (auto& target : compileParams)
            {
                // < select the appropriate PSDB for this application and reported target >
                // < download the selected PSDB >

                psdbParams.push_back({ target.szAdapterFamily, psdPath.c_str() });
            }

            CComPtr<ID3DShaderCacheComponent> component;
            VERIFY_SUCCEEDED(pApp->RegisterComponent(componentName.c_str(),
                sodbPath.c_str(),
                UINT(psdbParams.size()),
                psdbParams.data(),
                IID_PPV_ARGS(&component)));
        }

        // Read back info about the app
        {
            UINT numApps = pInstaller->GetApplicationCount();

            CComPtr<ID3DShaderCacheApplication> pApp;
            VERIFY_SUCCEEDED(pInstaller->GetApplication(0, IID_PPV_ARGS(&pApp)));

            // Verify
            {
                D3D_SHADER_CACHE_APPLICATION_DESC info = {};

                VERIFY_SUCCEEDED(pApp->GetDesc(&info));

                UINT numComponents = pApp->GetComponentCount();
                for (UINT i = 0; i < numComponents; i++)
                {
                    CComPtr<ID3DShaderCacheComponent> component;
                    VERIFY_SUCCEEDED(pApp->GetComponent(i, IID_PPV_ARGS(&component)));

                    // Component name
                    const wchar_t* componentNameReadback = nullptr;
                    VERIFY_SUCCEEDED(component->GetComponentName(&componentNameReadback));

                    // SODB path
                    const wchar_t* sodbPathReadback = nullptr;
                    VERIFY_SUCCEEDED(component->GetStateObjectDatabasePath(&sodbPathReadback));

                    UINT numPrecompileTargets = pApp->GetPrecompileTargetCount(D3D_SHADER_CACHE_TARGET_FLAG_NONE);
                    if (numPrecompileTargets == 0) { continue; }

                    D3D_SHADER_CACHE_COMPILER_PROPERTIES compileParams;

                    VERIFY_SUCCEEDED(pApp->GetPrecompileTargets(1, &compileParams, D3D_SHADER_CACHE_TARGET_FLAG_NONE));

                    const wchar_t* psdPathReadback = nullptr;
                    VERIFY_SUCCEEDED(component->GetPrecompiledCachePath(compileParams.szAdapterFamily, &psdPathReadback));

                    UINT numPSDBs = component->GetPrecompiledShaderDatabaseCount();
                    std::vector<D3D_SHADER_CACHE_PSDB_PROPERTIES> psdbs(numPSDBs ? numPSDBs : 1u);
                    VERIFY_SUCCEEDED(component->GetPrecompiledShaderDatabases(numPSDBs, psdbs.data()));
                }
            }
        }
    }

```
