<a id="offline-compilation"></a>

# Offline compilation

Offline driver/pipeline compilation produces vendor-dependent pipeline state
and state object output from creation descriptions and shader bytecode. It is
distinct from HLSL frontend compilation. It is "offline" because it happens outside
of the target application's process, and does not use an installed driver.

<a id="motivation"></a>

<a id="compiler-runtime-design"></a>

## Compiler runtime design

Independent hardware vendors (IHVs) expose compilers in a GPU compiler plugin DLL via a [Plugin DDI](#compiler-plugin-foundation).

The [Microsoft Compiler Runtime](#availability) wraps these plugins with an [API](#exports) in `D3D12StateObjectCompiler.dll` for independent software vendors (ISVs).

The Microsoft API is nano-COM and exposes [compiling and caching](#compiler-invocation-and-cache-output) functionality to ISVs and the cloud compilation service.  It allows callers to [enumerate adapter families](#id3d12compilerfactory-enumerateadapterfamilies) and [create a cache session](#id3d12compilerfactory-createcompilercachesession) before they [create a compiler](#id3d12compilerfactory-createcompiler).

<a id="availability"></a>

### Compiler availability and independence

IHVs should ship their compilers via their websites for public download by ISVs, much as they ship drivers.  Plugins are also submitted directly to the compiler service.
Microsoft makes the compiler API and command line tool available for public download, much like the DirectX Agility SDK.

The Plugin DDI is separate from the D3D12 Usermode DDI.

The plugin DDI may be implemented with the usermode DDI, but it must not require the usermode driver to be installed or an adapter to be present.

### Factory and module lifetime

[`D3D12CompilerCreateFactory`](#d3d12compilercreatefactory) is an export of `D3D12StateObjectCompiler.dll`.

`ID3D12CompilerFactory` and `ID3D12CompilerFactoryChild` derive from `IUnknown`.
Returned interface references are owned references that the caller releases. Each factory child retains its factory.
Releasing the caller's original factory reference does not invalidate a living
child. The plugin module remains loaded while the factory that owns its DDI
object is alive. The compiler runtime module must remain available while its
objects or returned blob implementations are in use.

<a id="threading"></a>

### Threading

Concurrent compiler API calls, including calls to
`D3D12CompilerSerializeVersionedRootSignature`, do not require external
application synchronization. The compiler plugin must synchronize its internal
state as necessary.

<a id="version-domains"></a>

## Version domains

<a id="adapter-families"></a>

### Adapter families

An adapter family is a set of adapters that all share the same compiled output for a given ABI version.

IHVs define adapter families with a [string identifier](#d3d12_adapter_family).

A family index identifies an entry within this factory's plugin enumeration,
not a DXGI adapter ordinal or a persistent cross-plugin identifier.

### Version comparisons and ABI sets

Package version, [plugin DDI version](#plugin-ddi-version), [associated usermode DDI version](#associated-usermode-ddi), adapter
family compiler version, compiler target ABI version, application version and
application profile version are distinct domains. Equality or numerical ordering
between different domains has no compatibility meaning.

[D3D12_VERSION_NUMBER](state-object-databases-and-identity.md#d3d12_version_number)
encodes the compiler, profile and application versions as four-part numbers
with a little-endian `VersionParts` overlay. An adapter family ABI is instead
a `UINT64` counter.

The plugin's enumerated set of target ABIs can be sparse.
The device's [SHADERCACHE_ABI_SUPPORT query](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support)
reports an inclusive minimum/maximum range for the installed driver.

<a id="adapter-family-abi-version"></a>

### Adapter family ABI version

A valid family must provide at least one ABI. The initial ABI version is 1.
The compiler must [increment the counter](#abi-enumeration)
each time the family's ABI changes. Zero and `UINT64_MAX` are reserved and
must not be enumerated.

IHVs assign each adapter to a family and report which family an adapter belongs to with a supported ABI range from the Usermode DDI.  IHVs also [enumerate the ABI versions supported by an adapter family](#id3d12compilerfactory-enumerateadapterfamilyabiversions).

A newer compiler version can target an older ABI.

Compiled objects produced by this compiler at a target ABI version may not be used with drivers that do not report this ABI version in their supported ABI version range.

The ABI version is used to check for precompiled cache updates and understand cache compatibility with drivers on the client.

This scheme also allows for deprecating support for some of the adapters in an adapter family by rev'ing the ABI version and changing the adapter family association.

<a id="adapter-family-compiler-version"></a>

### Adapter family compiler version

A plugin reports a single compiler version per adapter family. It revises the version for changes that affect the family, such as bug fixes, performance optimizations and code generation changes.  The version is a 64-bit encoding of four 16-bit values to define a four-part version as `Major.Minor.Build.Revision`.

<a id="versioning-guidance"></a>

#### Versioning guidance

A compiler version change indicates that compiled output may change for all
applications in the adapter family. If the output changes in an incompatible
way, the [ABI version](#adapter-family-abi-version) should also be revised.

For changes targeted at a particular application, the compiler should revise
the [application profile version](#application-profile-version) instead of
the family compiler version.

The version scheme should indicate the severity of the change.

| Version change | Recompilation guidance and examples |
| --- | --- |
| Major/Minor | "must" recompile (security or major fixes) |
| Build | "should" recompile (performance) |
| Revision | Less consequential changes that shouldn't invalidate caches |

<a id="application-profile-version"></a>

### Application profile version

Drivers often have application specific profiles for optimization or targeted bug fixes.

<a id="profile-changes"></a>

An application profile contains settings that do not affect compilation for
other applications. Whenever those settings change for an application, the
plugin must [update that application's profile version](#ddi-profile-version).
This avoids invalidating caches for all applications.

<a id="package-version"></a>

### Package version

The package version changes whenever the compiler package changes, including changes to compiler versions, adapter families, ABI versions or application profile versions. This version is also used by services performing compilation and is not represented in the API.

<a id="targets"></a>

## Target and application descriptors

[`GetApplicationProfileVersion`](#id3d12compilerfactory-getapplicationprofileversion) takes a `D3D12_COMPILER_TARGET` and a
[`D3D12_APPLICATION_DESC`](state-object-databases-and-identity.md#d3d12_application_desc).

<a id="d3d12_adapter_family"></a>

### D3D12_ADAPTER_FAMILY

```cpp
typedef struct D3D12_ADAPTER_FAMILY
{
    WCHAR szAdapterFamily[128];
} D3D12_ADAPTER_FAMILY;
```

#### Members

`szAdapterFamily`

Uniquely identifies an adapter family for a hardware vendor.

Capacity: 128 `WCHAR` elements, including string termination.

<a id="d3d12_compiler_target"></a>

### D3D12_COMPILER_TARGET

```cpp
typedef struct D3D12_COMPILER_TARGET
{
    UINT AdapterFamilyIndex;
    UINT64 ABIVersion;
} D3D12_COMPILER_TARGET;
```

#### Members

[`AdapterFamilyIndex`](#id3d12compilerfactory-enumerateadapterfamilies)

The index of the [adapter family](#d3d12_adapter_family) to target.

`ABIVersion`

The target ABI version for the adapter family.

#### Remarks

An `ABIVersion` of zero targets the latest `ABIVersion` available.

For [`GetApplicationProfileVersion`](#id3d12compilerfactory-getapplicationprofileversion), zero requests the greatest supported ABI
value for that adapter family, resolved from the [enumerated set](#id3d12compilerfactory-enumerateadapterfamilyabiversions). The runtime
does not pass zero to the plugin as an actual target ABI. A nonzero ABI must be
a member of that set. It is not rounded or replaced with a nearby version.

<a id="exports"></a>

<a id="factory-export-and-root-signature-helper"></a>

## Compiler runtime exports

<a id="d3d12compilercreatefactory"></a>

### D3D12CompilerCreateFactory

#### Declaration

```cpp
HRESULT WINAPI D3D12CompilerCreateFactory(
    LPCWSTR pPluginCompilerDllPath,
    REFIID riid,
    void** ppFactory);
```

#### Behavior

Creates the compiler factory with interfaces for creating compilers and checking capabilities.

The runtime loads the plugin DLL, locates its
[`D3D12OpenCompilerDDI`](#open) export,
opens the plugin and [negotiates a common plugin DDI version](#negotiation).
No matching adapter installation is required.

#### Parameters

`pPluginCompilerDllPath`

[in] The path to the plugin DLL for this factory must be a readable, null-terminated wide string.

`riid`

[in] The globally unique identifier (GUID) for the compiler factory interface.

`ppFactory`

[out] On success, an owned pointer to the compiler factory interface specified by `riid`.

The caller must supply writable interface pointer storage in
`ppFactory`. A null `ppFactory` is not a successful availability probe.
A failure before the interface query does not guarantee that `*ppFactory` has
been cleared. The caller must not consume an interface from `*ppFactory` after
a failure.

#### Return values

Expected return codes (not exhaustive):

| Return value | Description |
| --- | --- |
| `S_OK` | Success. |
| `E_NOINTERFACE` | The specified `riid` is not recognized. |
| `E_INVALIDARG` | Invalid arguments specified. |
| `E_OUTOFMEMORY` | Unable to create compiler factory due to memory allocation failure. |
| `HRESULT_FROM_WIN32(ERROR_FILE_NOT_FOUND)` | `pPluginCompilerDllPath` does not point to a file. |

If there is no common plugin DDI version, factory creation returns
`DXGI_ERROR_UNSUPPORTED`.
Windows module-loading and missing-export failures return the corresponding
failure `HRESULT`. Plugin opening, version negotiation and table registration failures
are propagated. If the final interface query is reached and
`ppFactory` is null, the function returns `E_POINTER`. Loading or negotiation
can fail first.

<a id="d3d12compilergetinterface"></a>

### D3D12CompilerGetInterface

#### Declaration

```cpp
HRESULT WINAPI D3D12CompilerGetInterface(
    REFCLSID rclsid,
    REFIID riid,
    void** ppvIface);
```

#### Behavior

`D3D12StateObjectCompiler.dll` exports `D3D12CompilerGetInterface` to create a
state object database factory or a standalone information queue without
loading a compiler plugin. To create a compiler factory for a plugin, use
[`D3D12CompilerCreateFactory`](#d3d12compilercreatefactory).

#### Parameters

`rclsid`

[in] `CLSID_D3D12StateObjectFactory` selects the
[state object database factory](state-object-databases-and-identity.md#database-factory).
`CLSID_D3D12InfoQueue` selects a
[standalone information queue](diagnostics.md#d3d12sdklayersgetinterface).
The [class identifier table](devices-and-capabilities.md#d3d12getinterface)
gives their GUIDs.

`riid`

[in] The requested interface identifier. The factory supports
`ID3D12StateObjectDatabaseFactory` and `ID3D12StateObjectDatabaseFactory1`.
The queue supports `ID3D12InfoQueue` and `ID3D12InfoQueue1`.
Both support `IUnknown`.

`ppvIface`

[out] Required writable storage for the interface pointer. On success, the
caller owns the reference written to `*ppvIface`.

#### Return values

The function returns `S_OK` on success, `E_POINTER` if `ppvIface` is null,
or `E_NOINTERFACE` for an unrecognized class or unsupported interface.
It propagates object creation failures. On failure, if `ppvIface` is not
null, the function sets `*ppvIface` to null.

<a id="d3d12compilerserializeversionedrootsignature"></a>

### D3D12CompilerSerializeVersionedRootSignature

#### Declaration

```cpp
HRESULT WINAPI D3D12CompilerSerializeVersionedRootSignature(
    const D3D12_VERSIONED_ROOT_SIGNATURE_DESC* pRootSignature,
    ID3DBlob** ppBlob,
    ID3DBlob** ppErrorBlob);
```

#### Behavior

Serializes a versioned [root signature](binding.md#root-signatures) description into an `ID3DBlob` for compiler host inputs.

Serialization does not create an `ID3D12RootSignature`, require an IHV compiler
plugin or establish that a particular device supports the serialized contents.
The compiler host serializer accepts the reserved register space forms used
by tools. That acceptance does not grant ordinary device creation permission.
Local root signatures, mesh-related flags, descriptor heap 64-bit atomics,
static sampler flags and non-normalized sampling are validated in the
compiler host context rather than against an instantiated physical device.

#### Parameters

[`pRootSignature`](binding.md#d3d12-versioned-root-signature-desc)

[in] The version selects the corresponding description. Versions 1.0, 1.1 and 1.2 are supported. The required pointer and all
referenced arrays and strings must be readable for the call.

`ppBlob`

[out] Required writable storage for the returned serialized blob interface.
On success the caller owns the reference and releases it when no longer
needed. Blob data is accessed with `GetBufferPointer` and `GetBufferSize`.
The size is in bytes and the storage is valid while the blob remains alive.

`ppErrorBlob`

[out, optional] Writable storage for an error message blob. When supplied for a valid
serialization call, it receives an owned blob containing diagnostics or
`nullptr` if there are none. Release any returned error blob even when
serialization fails. `nullptr` suppresses this returned diagnostic object. It does not suppress validation.

#### Return values

On success, the function returns `S_OK` and stores the serialized blob interface
pointer in `*ppBlob`. The function returns `E_INVALIDARG` if `pRootSignature` or
`ppBlob` is null. It rejects invalid descriptions, including unsupported root
signature versions. The compiler host wrapper maps the serializer's `E_FAIL`
validation result to `E_INVALIDARG`. If allocation fails, the function can return
`E_OUTOFMEMORY`.

After valid required pointers have been checked, `*ppBlob` and, when supplied,
`*ppErrorBlob` are initialized to `nullptr` before validation. If a required pointer
is invalid, the caller cannot rely on initialized outputs. A diagnostic blob is not
guaranteed for every failure.

<a id="queries"></a>

## Family, ABI and profile queries

<a id="id3d12compilerfactory-enumerateadapterfamilies"></a>

### ID3D12CompilerFactory::EnumerateAdapterFamilies

#### Declaration

```cpp
HRESULT EnumerateAdapterFamilies(
    UINT AdapterFamilyIndex,
    D3D12_ADAPTER_FAMILY* pAdapterFamily);
```

#### Behavior

Retrieves an adapter family supported by the plugin.

Indices are contiguous starting at zero.

#### Parameters

`AdapterFamilyIndex`

[in] The index of the adapter family to enumerate.

[`pAdapterFamily`](#d3d12_adapter_family)

[out] On success, the method writes the family at `AdapterFamilyIndex` to this required
writable buffer. It must hold the complete structure. The method clears the name storage before
the plugin query. If `pAdapterFamily` is null, the method returns `E_INVALIDARG`
rather than performing a count query.

#### Return values

If the index exceeds the available families, the method returns
`DXGI_ERROR_NOT_FOUND`. Other plugin failures propagate as failures,
not as end-of-list.

#### Example

In this example, [`D3D12CompilerCreateFactory`](#d3d12compilercreatefactory) supplies the `ID3D12CompilerFactory*` in `pFactory`.

```cpp
D3D12_ADAPTER_FAMILY adapterFamily = {};
for (UINT i = 0; ; ++i)
{
    const HRESULT hr = pFactory->EnumerateAdapterFamilies(i, &adapterFamily);
    if (hr == DXGI_ERROR_NOT_FOUND) break;
    if (FAILED(hr)) { /* Handle the failure; do not consume adapterFamily. */ break; }
    // Consume adapterFamily.
}
```

<a id="id3d12compilerfactory-enumerateadapterfamilyabiversions"></a>

### ID3D12CompilerFactory::EnumerateAdapterFamilyABIVersions

#### Declaration

```cpp
HRESULT EnumerateAdapterFamilyABIVersions(
    UINT AdapterFamilyIndex,
    UINT32* pNumABIVersions,
    UINT64* pABIVersions);
```

#### Behavior

Retrieves the list of [ABI versions](#adapter-family-abi-version) supported for an adapter family.

#### Parameters

[`AdapterFamilyIndex`](#id3d12compilerfactory-enumerateadapterfamilies)

[in] The index of the [adapter family](#d3d12_adapter_family) to query for supported ABI versions.

`pNumABIVersions`

[in, out] On input, describes the capacity of `pABIVersions` in `UINT64` elements.  `*pNumABIVersions` is zero when `pABIVersions` is `nullptr`.  On output, receives the number of ABI versions for the adapter family.

`pABIVersions`

[out, optional] Receives the list of ABI versions for the adapter family.  May be `nullptr` when performing a size check.

<a id="return-values-and-buffer-rules"></a>

#### Return values

`pNumABIVersions` is required. If it is null, the method returns `E_INVALIDARG`.
For a valid family and a valid count pointer, the method writes the full
number of supported ABI versions to `*pNumABIVersions` even on failure.

If the adapter family is invalid and `pNumABIVersions` is valid, the method
must return `DXGI_ERROR_NOT_FOUND` and set `*pNumABIVersions` to zero.

For a size query, pass `*pNumABIVersions == 0` and `pABIVersions == nullptr`.
For a valid family the method returns `S_OK` and writes the required element
count to `*pNumABIVersions`. A null array with nonzero input capacity is invalid.
A nonnull zero-capacity buffer does not request a successful size-only query.

For an array query, the method must write ABI versions to `pABIVersions` in
descending order, newest first. With sufficient capacity, the method writes
the complete list and returns `S_OK`. With insufficient capacity, it writes
as many elements as fit and returns `DXGI_ERROR_MORE_DATA`. Only the written
prefix of `pABIVersions` is usable in that case. `*pNumABIVersions` still
reports the required count, not the number written. On any other failure,
the caller must not use the contents of `pABIVersions`.

The latest supported ABI is at `pABIVersions[0]`. A one-element array query retrieves that
latest ABI. When more than one ABI is supported, the method returns
`DXGI_ERROR_MORE_DATA` and supplies the full count and that first element.

<a id="id3d12compilerfactory-enumerateadapterfamilycompilerversion"></a>

### ID3D12CompilerFactory::EnumerateAdapterFamilyCompilerVersion

#### Declaration

```cpp
HRESULT EnumerateAdapterFamilyCompilerVersion(
    UINT AdapterFamilyIndex,
    D3D12_VERSION_NUMBER* pCompilerVersion);
```

#### Behavior

Retrieves the [compiler version](#adapter-family-compiler-version) for an adapter family.

#### Parameters

[`AdapterFamilyIndex`](#id3d12compilerfactory-enumerateadapterfamilies)

[in] The index of the [adapter family](#d3d12_adapter_family) to query for its compiler version.

[`pCompilerVersion`](state-object-databases-and-identity.md#d3d12_version_number)

[out] Required writable storage for the compiler version used in the
[recompilation guidance](#versioning-guidance).

#### Return values

If `pCompilerVersion` is null, the method
returns `E_INVALIDARG`. On success, the method writes the plugin's single
compiler version for the family to `*pCompilerVersion`. If the family is
unavailable, the method returns `DXGI_ERROR_NOT_FOUND`. Other plugin failures
propagate.

After a failure, the caller must not consume `*pCompilerVersion`. Its value
is not necessarily zero.

<a id="id3d12compilerfactory-getapplicationprofileversion"></a>

### ID3D12CompilerFactory::GetApplicationProfileVersion

#### Declaration

```cpp
HRESULT GetApplicationProfileVersion(
    const D3D12_COMPILER_TARGET* pTarget,
    const D3D12_APPLICATION_DESC* pApplicationDesc,
    D3D12_VERSION_NUMBER* pApplicationProfileVersion);
```

#### Behavior

Retrieves the [compiler profile version](#application-profile-version) applicable to the specified target and application description.

#### Parameters

[`pTarget`](#d3d12_compiler_target)

[in] Describes the adapter family and ABI version to target.

[`pApplicationDesc`](state-object-databases-and-identity.md#d3d12_application_desc)

[in] Describes the target application and version.

Supply the target application's required null-terminated
executable filename and title, application version, optional null-terminated
engine name (`nullptr` when not applicable), and engine version when an engine
name is supplied. The process hosting the offline compiler does not supply an
implicit executable name fallback. These inputs and all referenced strings must
remain readable during the call. This query does not transfer their ownership.

[`pApplicationProfileVersion`](state-object-databases-and-identity.md#d3d12_version_number)

[out] Receives the profile version for the specified application.

<a id="return-values-and-validation"></a>

#### Return values

All three pointers are required. If any is null, the method returns
`E_INVALIDARG` without guaranteeing initialized output. Once the pointers
are valid, the runtime initializes `*pApplicationProfileVersion` to zero.
It validates the family and [target ABI](#d3d12_compiler_target) before
asking the plugin for the profile version. Family discovery failures
propagate. For an unsupported nonzero ABI, the method returns `E_INVALIDARG`
rather than falling back.

On success, the method returns `S_OK` and writes the applicable profile version
to `*pApplicationProfileVersion`. When no application or engine profile applies,
the version is zero. The runtime does not prescribe a vendor's profile matching
algorithm or an application-versus-engine fallback precedence.

Failures after pointer validation leave the initialized zero output.
The caller must check the `HRESULT` because the version can also be zero on success.

<a id="foundation-example"></a>

### Example: creating a factory and querying a profile version

```cpp
// Create the factory

Microsoft::WRL::ComPtr<ID3D12CompilerFactory> spFactory;
VERIFY_SUCCEEDED(D3D12CompilerCreateFactory(CompilerPluginDll, IID_PPV_ARGS(&spFactory)));

// Target adapter family and ABI

// Use the first available adapter family.
UINT AdapterFamilyIndex = 0;

// Zero targets the latest available ABI version for this adapter family.
UINT64 ABIVersion = 0;

const D3D12_COMPILER_TARGET target =
{
    AdapterFamilyIndex,
    ABIVersion
};

// Application metadata

constexpr D3D12_APPLICATION_DESC applicationDesc =
{
    L"Sample.exe",                                  // pExeFilename
    L"Sample Application Title",                    // pName
    {1},                                            // Version
    L"Sample Engine Name",                          // pEngineName
    {7}                                             // EngineVersion
};

D3D12_VERSION_NUMBER applicationProfileVersion = {};
VERIFY_SUCCEEDED(spFactory->GetApplicationProfileVersion(
    &target, &applicationDesc, &applicationProfileVersion));
```

<a id="factory-child"></a>

## Factory child ownership

`ID3D12Compiler` and `ID3D12CompilerCacheSession` derive from
`ID3D12CompilerFactoryChild`. `ID3D12CompilerStateObject`
derives from `IUnknown` and exposes
[`GetCompiler`](#id3d12compilerstateobject-getcompiler).

<a id="id3d12compilerfactorychild-getfactory"></a>

### ID3D12CompilerFactoryChild::GetFactory

#### Declaration

```cpp
HRESULT GetFactory(
    REFIID riid,
    void** ppCompilerFactory);
```

#### Behavior

Retrieves the compiler factory that owns this child, queried for `riid`.
The returned reference is independent of the child's retained factory
reference. Releasing it does not detach the child from its owner.

#### Parameters

`riid`

[in] The requested compiler factory interface identifier, normally
`IID_ID3D12CompilerFactory`.

`ppCompilerFactory`

[out] Required writable storage for an owned interface reference. On success the
caller releases the returned reference.

#### Return values

The method returns `S_OK` on success or `E_NOINTERFACE` when the factory
does not expose `riid`. For valid output storage, a failed interface query
returns no interface. If `ppCompilerFactory` is null, the method returns
`E_POINTER`, following the owning factory's `IUnknown::QueryInterface` result.

<a id="compiler-invocation-and-cache-output"></a>

## Compiler invocation and cache output

A compiler cache session maps application group keys to vendor-generated value
keys and stores the typed results of offline pipeline state and state object
compilation. Objects created by the compiler cache session are not interchangeable with equivalent objects created by the D3D12 runtime.

The compiler writes the results to a cache so the runtime can look them up when the application creates the corresponding objects.

<a id="output-storage"></a>

### Output storage and object subdivision

The Precompiled Shader Database(PSDB) is implemented as Sqlite3 databases for storage.  The compiler runtime API wraps the database as an ID3D12CompilerCacheSession.

The PSDB Stores:

- Metadata about the target application and adapter family.
- Compiled objects produced by the IHV compiler plugin, stored as values.  A single PSO or SO compilation may produce multiple values.
- Value groups. Each group registered for a compilation maps to the same list of value keys.  Values may appear in more than one group (For example, if the same shader was part of another PSO or SO).

Group keys and value keys are opaque byte sequences, not necessarily text
or null-terminated strings. `KeySize` counts bytes. Each `pKey` must address
the bytes described by that count while the receiving call uses it. Application
group keys and vendor-generated value keys occupy different roles even when
their byte sequences happen to match.

Application group keys and group versions identify source object revisions. The
database author must revise the group version whenever the source object
definition changes.

The target's adapter family index is local to its factory. The stored identity
uses the family identifier, ABI and compiler version. The
[compiler, ABI and application profile version domains](#version-domains),
the application and engine versions in the
[application descriptor](state-object-databases-and-identity.md#d3d12_application_desc),
group versions and database format versions are all separate version domains.

See [Compatibility](runtime-cache-discovery.md#compatibility) and [Failure and lifetime](runtime-cache-discovery.md#failure-and-lifetime). An eligible PSDB need not contain a matching group or value. Runtime eligibility does not permit writable cache maintenance or metadata replacement. A producer that reopens a database for writing uses [CreateCompilerCacheSession](#id3d12compilerfactory-createcompilercachesession), which applies its own full identity checks.

Each compiler exposes APIs to compile a PSO or SO that take arguments that are similar to the object creation counterparts in the D3D12 runtime.  The compiler runtime validates descriptions and translates them into DDI representations for calling the IHV plugin.  The implementation for performing this validation and translation is also used by the D3D12 runtime.  The compiler runtime calls the plugin with DDI arguments to compile.  The plugin is expected to decompose this object, compile, and store each compiled object as a value via callbacks to the runtime.  The plugin finally sets the list of values associated with the input object via a callback to the runtime.  The runtime stores this list of values as a value group in the cache session using each [group key](#compiler-group-keys) supplied by the caller.

Only a collection compiled with
[`CompileStateObject`](#id3d12compiler-compilestateobject) or
[`CompileStateObject1`](#id3d12compiler1-compilestateobject1) that produces no
compiled output may omit the output key callback and have no output group.

The compiler plugin may sub-divide DDI objects (PSOs, SOs, and Partial SOs) in an IHV dependent way to support deduplication and multiple values may be stored per compile operation.  The IHV plugin is responsible for generating value keys from the inputs that contribute to the compiled output and other internal data. The compiler may also check for previously compiled duplicates.

Stored values in cache sessions may be directly compared with previous compiler version output, adapter families considered to be similar in some fashion, etc. for further deduplication.  Compilers should refrain from storing additional data in the same value buffer that causes comparison failure when compiled binaries are otherwise identical.  Compilers can instead store compiler metadata for each compiler output for this type of data instead.  For example, storing compiler version or application version information that produced a binary with the value will cause comparison to fail even if they are otherwise identical.

<a id="output-types"></a>

### Public output types

<a id="d3d12_compiler_value_type"></a>

#### D3D12_COMPILER_VALUE_TYPE

```cpp
typedef enum D3D12_COMPILER_VALUE_TYPE
{
    D3D12_COMPILER_VALUE_TYPE_OBJECT_CODE       = 0,
    D3D12_COMPILER_VALUE_TYPE_METADATA          = 1,
    D3D12_COMPILER_VALUE_TYPE_DEBUG_PDB         = 2,
    D3D12_COMPILER_VALUE_TYPE_PERFORMANCE_DATA  = 3,

} D3D12_COMPILER_VALUE_TYPE;
```

A type enumeration used when only a single value type may be selected.

##### Constants

`D3D12_COMPILER_VALUE_TYPE_OBJECT_CODE`

Specifies object code.  The compiled executable code that is run on GPU.

`D3D12_COMPILER_VALUE_TYPE_METADATA`

Metadata that the compiler may provide about the compile.  For example it may store a compiler version number used for validation.  Such a thing should not be put inside of the object code as users of this system expect to be able to do memcmp diffing between compiler versions.

`D3D12_COMPILER_VALUE_TYPE_DEBUG_PDB`

The Debug PDB for the object code.  Used in pix and other debug scenarios.  An opaque blob that still requires IHV interpretation to be used with PIX.

`D3D12_COMPILER_VALUE_TYPE_PERFORMANCE_DATA`

Performance data about the compile or produced object code.  An opaque blob that still requires IHV interpretation to be used with PIX.

##### Remarks

Used when defining a typed value, see [D3D12_COMPILER_CACHE_TYPED_VALUE](#d3d12_compiler_cache_typed_value).

<a id="d3d12_compiler_value_type_flags"></a>

#### D3D12_COMPILER_VALUE_TYPE_FLAGS

```cpp
typedef enum D3D12_COMPILER_VALUE_TYPE_FLAGS
{
    D3D12_COMPILER_VALUE_TYPE_FLAGS_NONE                = 0x00000000,
    D3D12_COMPILER_VALUE_TYPE_FLAGS_OBJECT_CODE         = (1 << D3D12_COMPILER_VALUE_TYPE_OBJECT_CODE),
    D3D12_COMPILER_VALUE_TYPE_FLAGS_METADATA            = (1 << D3D12_COMPILER_VALUE_TYPE_METADATA),
    D3D12_COMPILER_VALUE_TYPE_FLAGS_DEBUG_PDB           = (1 << D3D12_COMPILER_VALUE_TYPE_DEBUG_PDB),
    D3D12_COMPILER_VALUE_TYPE_FLAGS_PERFORMANCE_DATA    = (1 << D3D12_COMPILER_VALUE_TYPE_PERFORMANCE_DATA),

} D3D12_COMPILER_VALUE_TYPE_FLAGS;
```

```cpp
DEFINE_ENUM_FLAG_OPERATORS( D3D12_COMPILER_VALUE_TYPE_FLAGS )
```

A flags enumeration used where multiple values may be selected.

##### Constants

`D3D12_COMPILER_VALUE_TYPE_FLAGS_NONE`

No selected value types.

`D3D12_COMPILER_VALUE_TYPE_FLAGS_OBJECT_CODE`

Specifies that the operation applies to object code.

`D3D12_COMPILER_VALUE_TYPE_FLAGS_METADATA`

Specifies that the operation applies to compiler metadata.

`D3D12_COMPILER_VALUE_TYPE_FLAGS_DEBUG_PDB`

Specifies that the operation applies to the debug PDB.

`D3D12_COMPILER_VALUE_TYPE_FLAGS_PERFORMANCE_DATA`

Specifies that the operation applies to performance data.

##### Remarks

Used during compilation to indicate if object code or metadata should be stored or if debug pdb and performance data need to be produced and stored.

<a id="d3d12_compiler_database_path"></a>

#### D3D12_COMPILER_DATABASE_PATH

```cpp
typedef struct D3D12_COMPILER_DATABASE_PATH
{
    D3D12_COMPILER_VALUE_TYPE_FLAGS Types;
    LPCWSTR pPath;
} D3D12_COMPILER_DATABASE_PATH;
```

Specifies a database path and the value types it stores.

##### Members

`Types`

The types stored in pPath.  See [D3D12_COMPILER_VALUE_TYPE_FLAGS](#d3d12_compiler_value_type_flags).

`pPath`

A file path specifying the location of a database file.

##### Remarks

Databases store one or more value types.  The types member specifies which value types are stored in pPath.

<a id="d3d12_compiler_cache_group_key"></a>

#### D3D12_COMPILER_CACHE_GROUP_KEY

```cpp
typedef struct D3D12_COMPILER_CACHE_GROUP_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_COMPILER_CACHE_GROUP_KEY;
```

A structure representing a shader cache group key.

##### Members

`pKey`

A unique sequence of bytes that uniquely identifies the group in the database.

`KeySize`

The size in bytes of pKey.

##### Remarks

This key is used to match state object definitions in the state object database with the group of cached binaries in the shader cache session.  The database author is expected to rev the version number of a source object anytime its definition changes in a state object database.

<a id="d3d12_compiler_cache_value_key"></a>

#### D3D12_COMPILER_CACHE_VALUE_KEY

```cpp
typedef struct D3D12_COMPILER_CACHE_VALUE_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_COMPILER_CACHE_VALUE_KEY;
```

##### Members

`pKey`

A unique sequence of bytes that uniquely identifies an object in the database.

`KeySize`

The size in bytes of pKey.

##### Remarks

Used during cache operations like find and store value to identify a value.

<a id="d3d12_compiler_cache_value"></a>

#### D3D12_COMPILER_CACHE_VALUE

```cpp
typedef struct D3D12_COMPILER_CACHE_VALUE
{
    void* pValue;
    UINT ValueSize;
} D3D12_COMPILER_CACHE_VALUE;
```

A non-const value buffer and buffer size structure for cached values.

##### Members

`pValue`

A pointer to a memory buffer containing the value.

`ValueSize`

The size of the pValue buffer in bytes.

##### Remarks

Used for object code, compiler metadata, debug PDB, and performance data.

<a id="d3d12_compiler_cache_typed_value"></a>

#### D3D12_COMPILER_CACHE_TYPED_VALUE

```cpp
typedef struct D3D12_COMPILER_CACHE_TYPED_VALUE
{
    D3D12_COMPILER_VALUE_TYPE Type;
    D3D12_COMPILER_CACHE_VALUE Value;
} D3D12_COMPILER_CACHE_TYPED_VALUE;
```

Specifies a value and its type, such as object code, metadata etc.

##### Members

`Type`

The type of the value, such as object code, metadata, etc.  See [D3D12_COMPILER_VALUE_TYPE](#d3d12_compiler_value_type).

`Value`

The buffer and size for the value.  See [D3D12_COMPILER_CACHE_VALUE](#d3d12_compiler_cache_value).

##### Remarks

Used in API where the compiler may modify the value buffer, such as [ID3D12CompilerCacheSession::FindValue](#id3d12compilercachesession-findvalue).

<a id="d3d12_compiler_cache_const_value"></a>

#### D3D12_COMPILER_CACHE_CONST_VALUE

```cpp
typedef struct D3D12_COMPILER_CACHE_CONST_VALUE
{
    const void* pValue;
    UINT ValueSize;
} D3D12_COMPILER_CACHE_CONST_VALUE;
```

Specifies a const value buffer and buffer size.

##### Members

`pValue`

A const pointer to a memory buffer containing the value.

`ValueSize`

The size of the pValue buffer in bytes.

##### Remarks

See also [D3D12_COMPILER_CACHE_TYPED_CONST_VALUE](#d3d12_compiler_cache_typed_const_value).

<a id="d3d12_compiler_cache_typed_const_value"></a>

#### D3D12_COMPILER_CACHE_TYPED_CONST_VALUE

```cpp
typedef struct D3D12_COMPILER_CACHE_TYPED_CONST_VALUE
{
    D3D12_COMPILER_VALUE_TYPE Type;
    D3D12_COMPILER_CACHE_CONST_VALUE Value;
} D3D12_COMPILER_CACHE_TYPED_CONST_VALUE;
```

##### Members

`Type`

The type of the value, such as object code, metadata, etc.  See [D3D12_COMPILER_VALUE_TYPE](#d3d12_compiler_value_type).

`Value`

The const buffer and size for the value.  See [D3D12_COMPILER_CACHE_CONST_VALUE](#d3d12_compiler_cache_const_value).

##### Remarks

Used in API where the compiler may not modify the value buffer, such as [ID3D12CompilerCacheSession::StoreValue](#id3d12compilercachesession-storevalue).

### Cache session creation and properties

<a id="id3d12compilerfactory-createcompilercachesession"></a>

#### ID3D12CompilerFactory::CreateCompilerCacheSession

##### Declaration

```cpp
HRESULT CreateCompilerCacheSession(
    const D3D12_COMPILER_DATABASE_PATH* pPaths,
    UINT NumPaths,
    const D3D12_COMPILER_TARGET* pTarget,
    const D3D12_APPLICATION_DESC* pApplicationDesc,
    REFIID riid,
    void** ppCompilerCacheSession
);
```

##### Behavior

Database Files:

- If a specified file does not exist, it is created.  If it exists, it is opened for modification.
- Value types may be stored in separate databases.  For example, PDBs may be stored in a separate database file than object code.

`pPaths` is required and `NumPaths` must be nonzero. Each `Types` mask must
select at least one of the four declared value types and no undeclared bits.
The masks must be pairwise disjoint: each type is assigned to exactly one
database entry. `GetValueTypes` returns their union. Object code and metadata
must either both be in this union or both be absent. They may be assigned to
different entries. Debug PDB and performance data storage can be selected
independently.

Each `pPath` names a Windows file, using a filename, local path or UNC path;
the containing directory must exist. A null path selects a session-local
in-memory database. It is not the filename `:memory:`. This API does not accept
that special filename or SQLite URI filenames. The API does not infer anything
from a filename extension and has no read-only mode. Read-only files or
inaccessible paths can fail to open.

Different path strings in `pPaths` can name the same database file. The cache
session does not guarantee that it recognizes or merges entries that share a
file, so applications must not treat those entries as independent storage.
Group-key-to-value-key mappings are written to every database entry, regardless
of its `Types` mask. Writes to different database files need not succeed or fail
together.

`pTarget` and `pApplicationDesc` are optional only when the database metadata
supplies the corresponding identity. If no opened database supplies an
identity, that descriptor must be provided. Otherwise creation returns
`E_INVALIDARG`. New databases receive the resolved identities. Missing metadata
in one file may be filled from consistent metadata in another file or from the
supplied descriptors.

All existing compiler identities must agree on family identifier, ABI and
compiler version. All application identities must agree on executable
filename, application name/version, engine name/version and application profile
version. Supplied descriptors must agree with stored identities. Null
strings and empty strings are considered equivalent. Application string
comparisons are case-sensitive. Inconsistent identities
return `E_INVALIDARG`, rather than silently changing the identity of a populated
database.

The factory resolves a stored family identifier to its own local family index.
An explicit target's ABI zero resolves to the newest supported ABI under
[target resolution](#d3d12_compiler_target). An explicit
nonzero ABI must be supported. The resolved family, ABI and compiler version
must match stored metadata. The application profile version must match the
version reported by this compiler for the resolved target and application.
An unsupported stored family can fail lookup with `DXGI_ERROR_NOT_FOUND`;
identity/version mismatches return `E_INVALIDARG`.

Use [D3D12_APPLICATION_DESC](state-object-databases-and-identity.md#d3d12_application_desc) to query the profile version from the compiler plugin with [ID3D12CompilerFactory::GetApplicationProfileVersion](#id3d12compilerfactory-getapplicationprofileversion).  Compilers may revise this number to indicate application specific changes to compiler output.

Path strings and application strings are consumed or copied during creation, ownership is not transferred and they can be immediately freed by the caller. `ppCompilerCacheSession` is required
writable interface pointer storage.
On success it receives an owned reference selected by `riid`. Opening
and initializing earlier files may already have happened when a later file or
metadata check fails, no all-files rollback is guaranteed.

When `pApplicationDesc` is explicitly supplied, `pExeFilename` and `pName`
are required non-null, null-terminated strings identifying the target
application's executable filename and title. `Version` supplies its application
version. `pEngineName` is optional. If supplied it must be null-terminated and
`EngineVersion` must be provided. These are the
[application metadata requirements](state-object-databases-and-identity.md#d3d12_application_desc).

##### Parameters

`pPaths`

[in] A list of paths that specify which types of values are stored by this cache session, and which database they should be stored in.  See [D3D12_COMPILER_DATABASE_PATH](#d3d12_compiler_database_path).

`NumPaths`

[in] The number of paths specified in pPaths.

`pTarget`

[in, optional] Describes the adapter family and ABI version to target.  Specify zero for ABIVersion to default to the latest supported ABI Version.  See [D3D12_COMPILER_TARGET](#d3d12_compiler_target).

`pApplicationDesc`

[in, optional] Describes the target application and version.  See [D3D12_APPLICATION_DESC](state-object-databases-and-identity.md#d3d12_application_desc).

`riid`

[in] The globally unique identifier (GUID) for the compiler cache session interface.

`ppCompilerCacheSession`

[out] On return, a pointer to the compiler cache session interface specified by riid.

##### Return values

On success, the method returns `S_OK` and writes the requested interface pointer
to `ppCompilerCacheSession`. The method returns `E_INVALIDARG` for invalid routing
masks, a null `pPaths`, a zero `NumPaths`, or missing or mismatched target or
application identities. It returns `E_NOINTERFACE` if the cache session does not
support the interface specified by `riid`. If allocation, file or database access,
or a plugin query fails, the method returns the corresponding failure `HRESULT`.

<a id="id3d12compilercachesession-getapplicationdesc"></a>

#### ID3D12CompilerCacheSession::GetApplicationDesc

##### Declaration

```cpp
const D3D12_APPLICATION_DESC* GetApplicationDesc();
```

##### Behavior

Gets the application desc for this cache session.

This information is stored in the database.

The returned value (and contained strings) have the same lifetime as the ID3D12CompilerCacheSession cache session object.

##### Parameters

None.

##### Return values

Returns a borrowed, read-only pointer to the resolved application descriptor.

<a id="id3d12compilercachesession-getcompilertarget"></a>

#### ID3D12CompilerCacheSession::GetCompilerTarget

##### Declaration

```cpp
D3D12_COMPILER_TARGET GetCompilerTarget();
```

##### Behavior

Gets the Compiler Target used with this cache session.

This information is stored in the database.

##### Parameters

None.

##### Return values

Returns the resolved target, including the nonzero resolved ABI and
this factory's local family index.

<a id="id3d12compilercachesession-getvaluetypes"></a>

#### ID3D12CompilerCacheSession::GetValueTypes

##### Declaration

```cpp
D3D12_COMPILER_VALUE_TYPE_FLAGS GetValueTypes();
```

##### Behavior

Reflects the value types used to create the cache session.

##### Parameters

None.

##### Return values

Returns the union of value type masks assigned to the session's database
paths.

### Compiler creation and cache session retrieval

`ID3D12Compiler1` derives from `ID3D12Compiler`. To obtain it, request
`IID_ID3D12Compiler1` from [`CreateCompiler`](#id3d12compilerfactory-createcompiler)
or call `QueryInterface` on the compiler.

<a id="id3d12compilerfactory-createcompiler"></a>

#### ID3D12CompilerFactory::CreateCompiler

##### Declaration

```cpp
HRESULT CreateCompiler(
    ID3D12CompilerCacheSession* pCompilerCacheSession,
    REFIID riid,
    void** ppCompiler
);
```

##### Behavior

Create an instance of a compiler.

`pCompilerCacheSession` and `ppCompiler` are required. Null inputs cause the function to return
`E_INVALIDARG`. The compiler retains a reference to its cache session and
inherits its target, application descriptor and selected value types.
The caller owns the returned compiler reference and releases it when no
longer needed.

See [Compilation inputs and ownership](#input-ownership). Failure before the final interface query
need not initialize `ppCompiler`. Plugin creation and allocation failures fail
this call.

##### Parameters

`pCompilerCacheSession`

[in] The cache session where compiled results are stored.  The compiler plugin may also check if objects were previously compiled.  See [ID3D12CompilerCacheSession](#id3d12compilerfactory-createcompilercachesession).

`riid`

[in] The globally unique identifier (GUID) for the compiler interface.

`ppCompiler`

[out] On return, a pointer to the compiler interface specified by riid.

##### Return values

On success, the method returns `S_OK` and stores the requested compiler interface
pointer in `*ppCompiler`. The method returns `E_INVALIDARG` if
`pCompilerCacheSession` or `ppCompiler` is null. It returns `E_NOINTERFACE` if the
compiler does not support the interface specified by `riid`. If allocation or
plugin compiler creation fails, the method returns the corresponding failure
`HRESULT`.

<a id="id3d12compiler-getcachesession"></a>

#### ID3D12Compiler::GetCacheSession

##### Declaration

```cpp
HRESULT GetCacheSession(
    REFIID riid,
    void** ppCompilerCacheSession
);
```

##### Behavior

Returns the cache session used to create this compiler.

##### Parameters

`riid`

[in] Selects the requested interface.

`ppCompilerCacheSession`

[out] Required writable storage for the owned interface reference returned on success.

##### Return values

On success, the method returns `S_OK` and stores the requested session interface
pointer in `*ppCompilerCacheSession`. The caller owns that interface reference.

<a id="input-ownership"></a>

### Compilation inputs and ownership

Pipeline descriptions use
[`D3D12_PIPELINE_STATE_STREAM_DESC`](pipeline-state.md#streams).
For explicit root signatures, use
`D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_SERIALIZED_ROOT_SIGNATURE` carrying
[`D3D12_SERIALIZED_ROOT_SIGNATURE_DESC`](state-object-databases-and-identity.md#d3d12_serialized_root_signature_desc),
not a device root signature pointer. Root signatures embedded in shaders can be resolved
and validated by the compiler. Legacy cached PSO blobs are not valid.

State object descriptions use
[`D3D12_STATE_OBJECT_DESC`](state-objects.md#d3d12_state_object_desc).
Explicit root signatures use
[`D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE`](state-object-databases-and-identity.md#d3d12_global_serialized_root_signature)
or
[`D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE`](state-object-databases-and-identity.md#d3d12_local_serialized_root_signature)
with their corresponding serialized root signature subobject tags. An existing
compiler collection uses
[`D3D12_COMPILER_EXISTING_COLLECTION_DESC`](#d3d12_compiler_existing_collection_desc)
and `D3D12_STATE_SUBOBJECT_TYPE_COMPILER_EXISTING_COLLECTION`.
The SODB
[`D3D12_EXISTING_COLLECTION_BY_KEY_DESC`](state-object-databases-and-identity.md#d3d12_existing_collection_by_key_desc)
is a storage reference, not a directly accepted compile input. Reconstruct the
dependency as a live compiler collection. A parent key from an SODB similarly
identifies a dependency to supply as a live parent to the addition call.

The compiler runtime validates descriptions and translates them to DDI
representations using common runtime validation. See
[Pipeline state](pipeline-state.md#streams), [Root signatures](binding.md#root-signatures),
[State objects](state-objects.md#createstateobject),
[association requirements](state-objects.md#subobject-association-requirements),
[default resolution](state-objects.md#default-resolution), and [AddToStateObject](state-objects.md#addtostateobject).

Capability checks are made against the compiler's target using the
[negotiated plugin capabilities](#get-caps).
Invalid descriptions and unsupported target capabilities are distinct from
IHV compiler failures. See [compiler error protocol](#compile-error-protocol).

After a successful compile call, the caller can free the top-level description.

Every referenced compiler collection and addition parent must have been created
by the same `ID3D12Compiler` that receives the dependent compile call.

Applications must retain compiler collections while their dependents need them.
Compilation does not automatically retain a collection API reference.

An addition retains the parent's description data, not the parent's API
reference or plugin handle. After the addition succeeds, the application need
not retain the addition-parent API reference for the child's lifetime.
Releasing the last parent reference destroys the parent's plugin handle;
the plugin must retain whatever dependency state it needs for the child.
See [state object driver lifetime](state-objects.md#driver-lifetime).

<a id="d3d12_compiler_existing_collection_desc"></a>

#### D3D12_COMPILER_EXISTING_COLLECTION_DESC

```cpp
typedef struct D3D12_COMPILER_EXISTING_COLLECTION_DESC
{
    ID3D12CompilerStateObject* pExistingCollection;
    UINT NumExports;
    const D3D12_EXPORT_DESC* pExports;
} D3D12_COMPILER_EXISTING_COLLECTION_DESC;
```

```cpp
D3D12_STATE_SUBOBJECT_TYPE_COMPILER_EXISTING_COLLECTION = 33, // D3D12_COMPILER_EXISTING_COLLECTION_DESC
```

`pExistingCollection` must identify a collection created by the `ID3D12Compiler`
receiving the enclosing state object description. `NumExports` and `pExports`
select and rename exports as described in
[`D3D12_EXISTING_COLLECTION_DESC`](state-objects.md#d3d12_existing_collection_desc);
when `NumExports` is zero, all exports are included. The application must keep
the collection alive while dependent compiler state objects need it, compilation
does not retain a reference to the collection.

<a id="compiler-group-keys"></a>

#### Group keys and versions

`CompilePipelineState`, `CompileStateObject` and `CompileAddToStateObject`
each take one group key and version. The corresponding `ID3D12Compiler1`
methods compile one description for one or more groups. For each index `i`,
`pVersions[i]` specifies the [group version](#output-storage) for
`pGroupKeys[i]`. The [cache session](#id3d12compilercachesession-storegroupvaluekeys)
can store only one version of a group key.

All three `ID3D12Compiler1` methods return `E_INVALIDARG` if `pGroupKeys`
or `pVersions` is null or `NumGroupKeys` is zero.

<a id="compile-completion"></a>

#### Output selection and completion

The cache session's [`GetValueTypes()`](#id3d12compilercachesession-getvaluetypes) mask selects the output types.
On success, each compile method returns synchronously only after all compiled output
is stored and the plugin's cache callbacks have completed.

<a id="compile-error-protocol"></a>

#### Compiler error protocol

Plugin compile failures preserve `E_OUTOFMEMORY`. Other failing plugin compile
results are translated to `DXGI_ERROR_DRIVER_INTERNAL_ERROR`. This is distinct
from the cache callbacks' own results, which are returned to the plugin.
The plugin must handle or propagate callback failures. A callback result is
not necessarily the public compile call's final `HRESULT`. Missing required
group key registration also fails compilation with
`DXGI_ERROR_DRIVER_INTERNAL_ERROR`.
Stored values can survive a failing compile.

### Pipeline state compilation

<a id="id3d12compiler-compilepipelinestate"></a>

#### ID3D12Compiler::CompilePipelineState

##### Declaration

```cpp
HRESULT CompilePipelineState(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKey,
    UINT GroupVersion,
    const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc
);
```

##### Behavior

Compile a graphics or compute pipeline state.

The group key is required.

See [Output storage](#output-storage).

A null `pGroupKey` returns `E_INVALIDARG`. See
[Compilation inputs and ownership](#input-ownership) for additional rules.

##### Parameters

`pGroupKey`

[in] A unique key that identifies the group. This key is used to store a group with the values produced by this compiled operation.  See [Group keys and versions](#compiler-group-keys).

`GroupVersion`

[in] The version number of the cached group.

`pDesc`

[in] The pipeline state desc describing the PSO.  See [D3D12_PIPELINE_STATE_STREAM_DESC](pipeline-state.md#d3d12-pipeline-state-stream-desc).

##### Return values

`S_OK` indicates successful validation and [plugin completion](#compile-completion). Description
validation failures return `E_INVALIDARG`. Unsupported target capabilities can return
`DXGI_ERROR_UNSUPPORTED`. Allocation failures return `E_OUTOFMEMORY`.

See the [compiler error protocol](#compile-error-protocol).

<a id="id3d12compiler1-compilepipelinestate1"></a>

#### ID3D12Compiler1::CompilePipelineState1

##### Declaration

```cpp
HRESULT CompilePipelineState1(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc
);
```

##### Behavior

The method compiles one pipeline state as in
[`CompilePipelineState`](#id3d12compiler-compilepipelinestate), using
[parallel arrays of group keys and versions](#compiler-group-keys)
instead of `pGroupKey` and `GroupVersion`.

##### Parameters

[`pGroupKeys`](#d3d12_compiler_cache_group_key)

[in] An array of `NumGroupKeys` keys for the compiled output.

`pVersions`

[in] An array of `NumGroupKeys` group versions in key order.

`NumGroupKeys`

The number of entries in each array. It must be at least one.

[`pDesc`](pipeline-state.md#streams)

[in] The required pipeline state stream description.

##### Return values

The method returns `S_OK` on success. Failures are the same as for
[`CompilePipelineState`](#id3d12compiler-compilepipelinestate), with the
[array checks](#compiler-group-keys) in place of the `pGroupKey` check.

### State object compilation and additions

<a id="id3d12compiler-compilestateobject"></a>

#### ID3D12Compiler::CompileStateObject

##### Declaration

```cpp
HRESULT CompileStateObject(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKey,
    UINT GroupVersion,
    const D3D12_STATE_OBJECT_DESC* pDesc,
    REFIID riid,
    void** ppCompilerStateObject
);
```

##### Behavior

This method creates an object that implements [ID3D12CompilerStateObject](#compiler-state-object-results) to support using it as a base object when deriving new state objects with [ID3D12Compiler::CompileAddToStateObject](#id3d12compiler-compileaddtostateobject).

See [Output storage](#output-storage).

<a id="compiler-state-object-results"></a>

`riid` selects `ID3D12CompilerStateObject` or a supported base interface.
The output pointer is required writable storage.
The returned interface is an owned reference. Release it when finished.
The handle retains the compiler and internal construction data needed by
dependent compilations.

A collection that produces no compiled output can return its compiler state
object without registering output keys or creating a group. This doesn't change the application's requirements, but acknowledges that shaders with external dependencies may not actually be compiled as part of the collection.

A null `pGroupKey`, `pDesc` or `ppCompilerStateObject` returns `E_INVALIDARG`. See
[Compilation inputs and ownership](#input-ownership) for additional rules.

##### Parameters

`pGroupKey`

[in] A unique key that identifies the group. This key is used to store a group with the values produced by this compiled operation.  See [Group keys and versions](#compiler-group-keys).

`GroupVersion`

[in] The version number of the cached group.

`pDesc`

[in] Creation arguments for the state object.  See [D3D12_STATE_OBJECT_DESC](state-objects.md#d3d12_state_object_desc).

`riid`

[in] The globally unique identifier (GUID) for the new state object interface. See [ID3D12CompilerStateObject](#compiler-state-object-results).

`ppCompilerStateObject`

[out] On return, a pointer to the compiler state object interface specified by riid.

##### Return values

`S_OK` indicates successful validation and [plugin completion](#compile-completion). Description
validation failures return `E_INVALIDARG`. Unsupported target capabilities can return
`DXGI_ERROR_UNSUPPORTED`. Allocation failures return `E_OUTOFMEMORY`.

An unsupported requested interface returns `E_NOINTERFACE`. The output pointer
is required. That interface failure can occur after compilation and storage.

See the [compiler error protocol](#compile-error-protocol).

<a id="id3d12compiler1-compilestateobject1"></a>

#### ID3D12Compiler1::CompileStateObject1

##### Declaration

```cpp
HRESULT CompileStateObject1(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_STATE_OBJECT_DESC* pDesc,
    REFIID riid,
    void** ppCompilerStateObject
);
```

##### Behavior

The method compiles one state object as in
[`CompileStateObject`](#id3d12compiler-compilestateobject), using
[parallel arrays of group keys and versions](#compiler-group-keys)
instead of `pGroupKey` and `GroupVersion`.

##### Parameters

[`pGroupKeys`](#d3d12_compiler_cache_group_key)

[in] An array of `NumGroupKeys` keys for the compiled output.

`pVersions`

[in] An array of `NumGroupKeys` group versions in key order.

`NumGroupKeys`

The number of entries in each array. It must be at least one.

[`pDesc`](state-objects.md#d3d12_state_object_desc)

[in] The description of the state object to compile.

`riid`

[in] The identifier of the requested compiler state object interface.

[`ppCompilerStateObject`](#compiler-state-object-results)

[out] On success, receives an owned reference to the requested interface on the new compiler state object.

##### Return values

The method returns `S_OK` on success. Failures are the same as for
[`CompileStateObject`](#id3d12compiler-compilestateobject), with the
[array checks](#compiler-group-keys) in place of the `pGroupKey` check.

<a id="id3d12compiler-compileaddtostateobject"></a>

#### ID3D12Compiler::CompileAddToStateObject

##### Declaration

```cpp
HRESULT CompileAddToStateObject(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKey,
    UINT GroupVersion,
    const D3D12_STATE_OBJECT_DESC* pAddition,
    ID3D12CompilerStateObject* pCompilerStateObjectToGrowFrom,
    REFIID riid,
    void** ppNewCompilerStateObject
);
```

##### Behavior

Compiles an addition to an existing compiler state object. `ID3D12Device7::AddToStateObject` allows an application developer to incrementally add to an existing state object during game runtime.

During offline compilation, CPU overhead during compile is much less of an issue, so these incremental additions to a base state object instead could be factored as independent state objects.  However, this may result in higher runtime memory usage than the original extended state objects that may share state, so the compiler API and state object database support both.

See [Output storage](#output-storage).
See also [Compiler state object results](#compiler-state-object-results).

A null `pGroupKey`, `pAddition`, `pCompilerStateObjectToGrowFrom` or `ppNewCompilerStateObject` returns `E_INVALIDARG`. See
[Compilation inputs and ownership](#input-ownership) for additional rules.

`pCompilerStateObjectToGrowFrom` is required and must have been created by this
compiler. The result is a new compiler state object, not a replacement of the
parent.

The base must permit additions under
[`ALLOW_STATE_OBJECT_ADDITIONS`](state-objects.md#d3d12_state_object_flags),
and the new description must satisfy the
[growth and addition rules](state-objects.md#addtostateobject).

##### Parameters

`pGroupKey`

[in] A unique key that identifies the group. This key is used to store a group with the values produced by this compiled operation.  See [Group keys and versions](#compiler-group-keys).

`GroupVersion`

[in] The version number of the cached group.

`pAddition`

[in] Addition arguments to add to pCompilerStateObjectToGrowFrom and create a new state object. See [D3D12_STATE_OBJECT_DESC](state-objects.md#d3d12_state_object_desc).

`pCompilerStateObjectToGrowFrom`

[in] The base state object to build from.

`riid`

[in] The globally unique identifier (GUID) for the new state object interface. See [ID3D12CompilerStateObject](#compiler-state-object-results).

`ppNewCompilerStateObject`

[out] On return, a pointer to the compiler state object interface specified by riid.

##### Return values

`S_OK` indicates successful validation and [plugin completion](#compile-completion). Description
validation failures return `E_INVALIDARG`. Unsupported target capabilities can return
`DXGI_ERROR_UNSUPPORTED`. Allocation failures return `E_OUTOFMEMORY`.

An unsupported requested interface returns `E_NOINTERFACE`. The output pointer
is required. That interface failure can occur after compilation and storage.

See the [compiler error protocol](#compile-error-protocol).

<a id="id3d12compiler1-compileaddtostateobject1"></a>

#### ID3D12Compiler1::CompileAddToStateObject1

##### Declaration

```cpp
HRESULT CompileAddToStateObject1(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_STATE_OBJECT_DESC* pAddition,
    ID3D12CompilerStateObject* pCompilerStateObjectToGrowFrom,
    REFIID riid,
    void** ppNewCompilerStateObject
);
```

##### Behavior

The method compiles one addition to the parent state object as in
[`CompileAddToStateObject`](#id3d12compiler-compileaddtostateobject), using
[parallel arrays of group keys and versions](#compiler-group-keys)
instead of `pGroupKey` and `GroupVersion`.

##### Parameters

[`pGroupKeys`](#d3d12_compiler_cache_group_key)

[in] An array of `NumGroupKeys` keys for the compiled output.

`pVersions`

[in] An array of `NumGroupKeys` group versions in key order.

`NumGroupKeys`

The number of entries in each array. It must be at least one.

[`pAddition`](state-objects.md#d3d12_state_object_desc)

[in] The description of the addition.

[`pCompilerStateObjectToGrowFrom`](#compiler-state-object-results)

[in] The parent state object created by this compiler.

`riid`

[in] The identifier of the requested compiler state object interface.

[`ppNewCompilerStateObject`](#compiler-state-object-results)

[out] On success, receives an owned reference to the requested interface on the new compiler state object.

##### Return values

The method returns `S_OK` on success. Failures are the same as for
[`CompileAddToStateObject`](#id3d12compiler-compileaddtostateobject), with the
[array checks](#compiler-group-keys) in place of the `pGroupKey` check.

<a id="id3d12compilerstateobject-getcompiler"></a>

#### ID3D12CompilerStateObject::GetCompiler

##### Declaration

```cpp
HRESULT GetCompiler(
    REFIID riid,
    void** ppCompiler
);
```

##### Behavior

Returns the compiler that created this compiler state object.

##### Parameters

`riid`

[in] Selects the requested interface.

`ppCompiler`

[out] Required writable storage for the owned interface reference returned on success.

##### Return values

On success, the method returns `S_OK` and stores the requested compiler interface
pointer in `*ppCompiler`. The caller owns that interface reference.

<a id="compilation-example"></a>

### Compilation example

This example demonstrates how to compile a Pipeline State Object (PSO) and store it in a Precompiled Shader Database (PSDB) using the State Object Compiler API.

```cpp
    //
    // Create the factory
    //

    Microsoft::WRL::ComPtr<ID3D12CompilerFactory> spFactory;
    VERIFY_SUCCEEDED(D3D12CompilerCreateFactory(CompilerPluginDll, IID_PPV_ARGS(&spFactory)));

    //
    // Cache output path and type
    //

    D3D12_COMPILER_VALUE_TYPE_FLAGS compileValues =
        D3D12_COMPILER_VALUE_TYPE_FLAGS_OBJECT_CODE | D3D12_COMPILER_VALUE_TYPE_FLAGS_METADATA;

    D3D12_COMPILER_DATABASE_PATH databasePath = { compileValues, L"out.psdb" };

    //
    // Target adapter family and ABI
    //

    // Use the first available adapter family.
    UINT AdapterFamilyIndex = 0;

    // Zero targets the latest available ABI version for this adapter family.
    UINT64 ABIVersion = 0;

    const D3D12_COMPILER_TARGET target =
    {
        AdapterFamilyIndex,
        ABIVersion
    };

    //
    //  Application metadata
    //

    constexpr D3D12_APPLICATION_DESC applicationDesc =
    {
        L"Sample.exe",                                  // pExeFilename
        L"Sample Application Title",                    // pName
        {1},                                            // Version
        L"Sample Engine Name",                          // pEngineName
        {7}                                             // EngineVersion
    };

    //
    // Create the Cache Session and Compiler
    //

    Microsoft::WRL::ComPtr<ID3D12CompilerCacheSession> spCompilerCacheSession;
    VERIFY_SUCCEEDED(spFactory->CreateCompilerCacheSession(
        &databasePath,
        1u, // NumPaths
        &target,
        &applicationDesc,
        IID_PPV_ARGS(&spCompilerCacheSession)
    ));

    Microsoft::WRL::ComPtr<ID3D12Compiler> spCompiler;
    VERIFY_SUCCEEDED(spFactory->CreateCompiler(
        spCompilerCacheSession.Get(),
        IID_PPV_ARGS(&spCompiler)));

    //
    // Prepare the PSO arguments.
    //

    const D3D12_INPUT_ELEMENT_DESC DefaultILDescs[1] =
    {
        { "POS", 0, DXGI_FORMAT_R32G32B32A32_FLOAT, 0, 0, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 }
    };

    const D3D12_INPUT_LAYOUT_DESC DefaultIL = { DefaultILDescs, _countof(DefaultILDescs) };

    CD3DX12_DESCRIPTOR_RANGE1 DescRange[] =
    {
        {D3D12_DESCRIPTOR_RANGE_TYPE_SRV, 1, 0},    // t0
        {D3D12_DESCRIPTOR_RANGE_TYPE_UAV, 2, 0},    // u0-u1
        {D3D12_DESCRIPTOR_RANGE_TYPE_SAMPLER, 2, 0} // s0-s1
    };

    CD3DX12_ROOT_PARAMETER1 rootParameters[_countof(DescRange)];

    for (UINT i = 0; i < _countof(rootParameters); ++i)
    {
        rootParameters[i].InitAsDescriptorTable(1u, &DescRange[i], D3D12_SHADER_VISIBILITY_ALL);
    }

    CD3DX12_VERSIONED_ROOT_SIGNATURE_DESC rootSignatureDesc(_countof(rootParameters), rootParameters, 0, nullptr,
        D3D12_ROOT_SIGNATURE_FLAG_ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT | D3D12_ROOT_SIGNATURE_FLAG_ALLOW_STREAM_OUTPUT);

    Microsoft::WRL::ComPtr <ID3DBlob> signature;
    Microsoft::WRL::ComPtr <ID3DBlob> error;
    VERIFY_SUCCEEDED(D3D12CompilerSerializeVersionedRootSignature(&rootSignatureDesc, &signature, &error));

    D3D12_SERIALIZED_ROOT_SIGNATURE_DESC serializedRootSignatureDesc = {};
    serializedRootSignatureDesc.pSerializedBlob = signature->GetBufferPointer();
    serializedRootSignatureDesc.SerializedBlobSizeInBytes = signature->GetBufferSize();

    struct PSO_STREAM
    {
        CD3DX12_PIPELINE_STATE_STREAM_PRIMITIVE_TOPOLOGY PrimitiveTopologyType;
        CD3DX12_PIPELINE_STATE_STREAM_INPUT_LAYOUT InputLayout;
        CD3DX12_PIPELINE_STATE_STREAM_VS VS;
        CD3DX12_PIPELINE_STATE_STREAM_PS PS;
        CD3DX12_PIPELINE_STATE_STREAM_SERIALIZED_ROOT_SIGNATURE RootSigDesc;
    } PSOStream =
    {
        D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE,
        DefaultIL,
        AssignShaderBytecode(pVS),
        AssignShaderBytecode(pPS),
        CD3DX12_SERIALIZED_ROOT_SIGNATURE_DESC{signature->GetBufferPointer(), signature->GetBufferSize()}
    };

    D3D12_PIPELINE_STATE_STREAM_DESC StreamDesc{ sizeof(PSOStream), &PSOStream };

    //
    //  Compile the PSO and store the results with the cache session.
    //

    const UINT groupVersion = 1u;
    const UINT keySize = static_cast<UINT>(strlen(pGroupName) + 1u);
    D3D12_COMPILER_CACHE_GROUP_KEY groupKey = { pGroupName, keySize };
    VERIFY_SUCCEEDED(spCompiler->CompilePipelineState(&groupKey, groupVersion, &StreamDesc));
```

<a id="public-callbacks"></a>

### Public callbacks

<a id="d3d12compilercachesessionallocationfunc"></a>

#### D3D12CompilerCacheSessionAllocationFunc

```cpp
typedef void* (__stdcall* D3D12CompilerCacheSessionAllocationFunc) (
    SIZE_T SizeInBytes,
    _Inout_opt_ void* pContext
    );
```

An allocation callback to enable a single call to get size and buffer contents.

##### Parameters

`SizeInBytes`

 The size in bytes of the requested allocation.

`pContext`

An application defined context pointer.

##### Remarks

Returns a non-nullptr value on success which points to buffer allocation meeting the size requirements.  Allocations must meet the fundamental alignment requirements and be suitably aligned for any object, see std::max_align_t.

Returns nullptr on allocation failure.

This function must not throw uncaught exceptions.

Allocations returned by this callback belong to the application. The
application must release each successful allocation with the matching
deallocator, including allocations returned before a later failure.

<a id="d3d12compilercachesessiongroupvaluekeysfunc"></a>

#### D3D12CompilerCacheSessionGroupValueKeysFunc

```cpp
typedef void(__stdcall* D3D12CompilerCacheSessionGroupValueKeysFunc) (
    _In_ const D3D12_COMPILER_CACHE_VALUE_KEY* pValueKey,
    _Inout_opt_ void* pContext
    );
```

A callback function for retrieving one or more shader cache value keys for use with the [ID3D12CompilerCacheSession::FindGroupValueKeys](#id3d12compilercachesession-findgroupvaluekeys) method.

<a id="arguments"></a>

##### Parameters

`pValueKey`

A value key for a value that is part of the specified group.  The allocations backing these keys are de-allocated and should no longer be accessed once D3D12CompilerCacheSessionGroupValueKeysFunc returns.

`pContext`

An application defined context pointer.

##### Remarks

This function is called once for each value that is part of the group.

This function must not throw uncaught exceptions.  The allocations backing pValueKey and pValueKey->pKey are valid until this function returns.

<a id="d3d12compilercachesessiongroupvaluesfunc"></a>

#### D3D12CompilerCacheSessionGroupValuesFunc

```cpp
typedef void(__stdcall* D3D12CompilerCacheSessionGroupValuesFunc) (
    UINT ValueKeyIndex,
    _In_ const D3D12_COMPILER_CACHE_TYPED_CONST_VALUE* pTypedValue,
    _Inout_opt_ void* pContext
    );
```

A callback function for retrieving the binary values of each value in a group.

See [FindGroupValues](#id3d12compilercachesession-findgroupvalues).

<a id="arguments-1"></a>

##### Parameters

`ValueKeyIndex`

An index grouping the typed values for one value key within the filtered backing database query.  For example, if both OBJECT_CODE and METADATA are requested and stored for a value key in the same backing database, this function is called twice with ValueKeyIndex 0 before incrementing for the next set of values.

`pTypedValue`

Indicates a single value type and value for the callback.  See [D3D12_COMPILER_CACHE_TYPED_CONST_VALUE](#d3d12_compiler_cache_typed_const_value).

`pContext`

An application defined context pointer.

##### Remarks

This function is called once for each selected stored value type that is part of the group.  Use ValueKeyIndex to associate value types to the same value key.

This function must not throw uncaught exceptions.

`pTypedValue` and its value buffer are borrowed for the callback invocation
that receives them. The application must copy any data it needs beyond that invocation and
must not free the borrowed storage. The application owns `pContext`, and the
lookup passes it through unchanged. The callbacks run during the lookup,
before it returns.

### Cache lookups

<a id="id3d12compilercachesession-findgroup"></a>

#### ID3D12CompilerCacheSession::FindGroup

##### Declaration

```cpp
HRESULT FindGroup(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKey,
    UINT* pGroupVersion
);
```

##### Behavior

Check if a group with pGroupKey is in the database.  Optionally retrieve the version number of the group.

GroupVersion is used to match State Object definitions in an SODB with a group of compiled binaries in a PSDB.  Only one version of a group with a given key may be stored in a PSDB at a time.

The lookup uses the group mapping in the session's first database. Callers
combining existing files must supply consistent mappings.

##### Parameters

`pGroupKey`

[in] A unique key that identifies the group.

`pGroupVersion`

[out, optional] Specify a non-null pointer to receive the version number of the group.  See Behavior.

##### Return values

`S_OK` means the group entry exists. `DXGI_ERROR_NOT_FOUND` means it was not
found. Database failures can also be returned.

<a id="id3d12compilercachesession-findgroupvaluekeys"></a>

#### ID3D12CompilerCacheSession::FindGroupValueKeys

##### Declaration

```cpp
HRESULT FindGroupValueKeys(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKey,
    const UINT* pExpectedGroupVersion,
    D3D12CompilerCacheSessionGroupValueKeysFunc CallbackFunc,
    void* pContext
);
```

##### Behavior

Looks up a group entry in the cache whose key exactly matches the provided key and version and provides the list of value keys in the group to a callback.

DXGI_ERROR_NOT_FOUND is returned if a group with pGroupKey and the appropriate version is not found.

Use a nullptr callback to determine if the group is present in the cache without actually retrieving the group keys.  This does not guarantee that the value keys are present in the cache, see [ID3D12CompilerCacheSession::FindGroupValues](#id3d12compilercachesession-findgroupvalues).

Each key passed to the callback is valid until that callback returns.

##### Parameters

`pGroupKey`

[in] A unique key that identifies the group.

`pExpectedGroupVersion`

[in, optional] Optionally specify the version of the Group specified by pGroupKey expected in the database.  Used to fail early without reading the value keys when the version is not the expected version.  In this case of a version mismatch, DXGI_ERROR_NOT_FOUND is returned.

`CallbackFunc`

[in, optional] A D3D12CompilerCacheSessionGroupValueKeysFunc that is called once for each value key in the group.

`pContext`

[in, out, optional] An application specified context pointer that is passed to the callback.  Use this to pass parameters to the callback function that receives the value keys.

##### Return values

`S_OK` reports a matching group/key enumeration or null callback probe.
`DXGI_ERROR_NOT_FOUND` reports a missing group or version mismatch.
Database failures can propagate.

<a id="id3d12compilercachesession-findgroupvalues"></a>

#### ID3D12CompilerCacheSession::FindGroupValues

##### Declaration

```cpp
HRESULT FindGroupValues(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKey,
    const UINT* pExpectedGroupVersion,
    D3D12_COMPILER_VALUE_TYPE_FLAGS ValueTypeFlags,
    D3D12CompilerCacheSessionGroupValuesFunc CallbackFunc,
    void* pContext
);
```

##### Behavior

Looks up a group entry in the cache whose key exactly matches the provided key and version and provides the list of values in the group to a callback.

DXGI_ERROR_NOT_FOUND is returned if a group with pGroupKey and the appropriate version is not found.

This method directly retrieves stored matching typed values from the backing databases. It is not equivalent to requiring a successful FindValue for every key returned by FindGroupValueKeys; keys without selected stored values are omitted.

Use a nullptr callback to determine whether matching selected stored values of the group are present without retrieving their buffers.

`ValueTypeFlags` must be nonzero, contain only declared value type bits, and
select only types assigned to this session. Invalid masks return
`E_INVALIDARG`.

This is a sparse enumeration of stored selected typed values. A group can
reference keys A and B while only A has selected stored values. A query of
that backing database can return `S_OK` and enumerate A without reporting B.

`ValueKeyIndex` numbers the keys with selected stored values in each backing
database query, starting at zero without gaps. All selected typed values for
one key have the same index. Changing the type filter or stored values can
renumber the keys.

For example, one backing database contains the following values. Assume the
keys are ordered A, B, C in the query.

| Value key | Stored types | Index for object code and metadata | Index for object code only |
| --- | --- | --- | --- |
| A | Metadata | 0 | Omitted |
| B | Object code, metadata | 1 | 0 |
| C | Object code | 2 | 1 |

When both types are requested, B produces two callbacks, both with
`ValueKeyIndex == 1`. Requesting only object code omits A, so B and C receive
indices 0 and 1.

##### Parameters

`pGroupKey`

[in] A unique key that identifies the group.

`pExpectedGroupVersion`

[in, optional] Optionally specify the version of the Group specified by pGroupKey expected in the database.  Used to fail early without reading the values when the version is not the expected version.  In this case of a version mismatch, DXGI_ERROR_NOT_FOUND is returned.

`ValueTypeFlags`

[in] Specify which values are retrieved from the cache session and passed to the D3D12CompilerCacheSessionGroupValuesFunc callback.  Types not included in this flags parameter are not retrieved.  Used as a performance optimization to prevent retrieval of unused values.  See [D3D12_COMPILER_VALUE_TYPE_FLAGS](#d3d12_compiler_value_type_flags).

`CallbackFunc`

[in, optional] A D3D12CompilerCacheSessionGroupValuesFunc that is called once for each selected stored typed value in the group.

`pContext`

[in, out, optional] An application specified context pointer that is passed to the callback.  Use this to pass parameters to the callback function that receives the values.

##### Return values

The lookup queries each backing database assigned at least one selected type.
Each backing query returns `S_OK` when it finds at least one matching selected
row, or `DXGI_ERROR_NOT_FOUND` when it finds none, including when the group or
expected version does not match. The overall call fails if any queried backing
database fails. Other backing queries can already have delivered callbacks. Invalid masks return
`E_INVALIDARG`. Other database failures can propagate.

<a id="id3d12compilercachesession-findvalue"></a>

#### ID3D12CompilerCacheSession::FindValue

##### Declaration

```cpp
HRESULT FindValue(
    const D3D12_COMPILER_CACHE_VALUE_KEY* pValueKey,
    D3D12_COMPILER_CACHE_TYPED_VALUE* pTypedValues,
    UINT NumTypedValues,
    D3D12CompilerCacheSessionAllocationFunc pCallbackFunc,
    void* pContext
);
```

##### Behavior

Find a previously stored value in the cache.

Each D3D12_COMPILER_CACHE_TYPED_VALUE has a D3D12_COMPILER_CACHE_VALUE.  On input, each D3D12_COMPILER_CACHE_VALUE ValueSize member specifies the size in bytes of the buffer pointed to by pValue. Use zero when querying size or using the allocation callback. On output, the ValueSize member is assigned the size of the value.

When a value is found, for each requested D3D12_COMPILER_CACHE_VALUE:

- If the ValueSize member is a non-zero value, the pValue member must point to a buffer of that size.  If ValueSize is greater than or equal to the value's actual size, the value is copied to pValue and the ValueSize member is assigned the actual size of the value.  If the caller specified ValueSize is insufficient, DXGI_ERROR_MORE_DATA is returned and the required size is assigned to the ValueSize member.
- If the ValueSize member is zero and pCallbackFunc is non-nullptr, pCallbackFunc is called to allocate a buffer and the value is copied into it.  The allocated buffer pointer returned by pCallbackFunc is assigned to the pValue member on return. If pCallbackFunc returns nullptr, the call fails and returns E_OUTOFMEMORY.
- The ValueSize member is assigned the value's actual size before returning.

To determine if a particular value type is stored without retrieving the value, use a size check for the value. To perform a size check, use a nullptr pValue with a zero ValueSize for the types to query and a nullptr pCallbackFunc.  Within one backing database query, S_OK indicates that at least one requested value type is cached. DXGI_ERROR_NOT_FOUND indicates that none of that query's requested types is cached. The overall call fails if any queried backing database fails; successful output from another database can still be returned.  ValueSize is non-zero for a cached value type.

Each requested type must be a declared type assigned to a database in this
session and may occur only once. Invalid, duplicate or unmapped types return
`E_INVALIDARG`.

A nonzero input capacity requires a non-null writable `pValue`. Zero capacity
with no allocator requests only the size. Zero capacity with an allocator
requests allocation even when the input `pValue` is null. The allocator receives
the actual byte count and the caller's `pContext`. The returned pointer and
actual size are assigned to that typed value.

Results are per requested type. A missing type receives size zero. Within one
backing database query, finding at least one requested type gives `S_OK` if no
capacity, allocation or storage error occurs, even if another requested type
is absent. Finding none of that query's requested types gives
`DXGI_ERROR_NOT_FOUND`.

The session queries only databases assigned requested types. The overall call
fails if any queried database fails, including a database with none of its
requested types. Other databases can still supply sizes, copied bytes or
allocations.

An undersized nonzero buffer returns `DXGI_ERROR_MORE_DATA` for that lookup and
receives the required size without copying that value. Other typed values can
still be copied or allocated. A null allocation result returns `E_OUTOFMEMORY`
but does not reclaim earlier allocations. The caller must free every
allocation it owns, including on failure.

##### Parameters

`pValueKey`

[in] A unique sequence of bytes that uniquely identifies an object in the database.

`pTypedValues`

[in, out] An array of typed values to retrieve the size or values of during the operation.  The array size is specified by NumTypedValues.  See [D3D12_COMPILER_CACHE_TYPED_VALUE](#d3d12_compiler_cache_typed_value).

`NumTypedValues`

[in] The number of typed values in the pTypedValues array.

`pCallbackFunc`

[in, optional] An optional callback function for allocating value buffers.  See Behavior.

`pContext`

[in, out, optional] An application specified context pointer that is passed to the callback.  Use this to pass parameters to the allocation callback function.

##### Return values

`S_OK`, `DXGI_ERROR_NOT_FOUND`, `DXGI_ERROR_MORE_DATA`, `E_OUTOFMEMORY` and
`E_INVALIDARG` have the per-type meanings above. Other database failures can
propagate.

##### Example

Example using D3D12CompilerCacheSessionAllocationFunc to retrieve values:

```cpp

const char testKey[] = "TestKey";

const D3D12_COMPILER_CACHE_VALUE_KEY valueKey = { testKey, sizeof(testKey) };
D3D12_COMPILER_CACHE_TYPED_VALUE values[] = { {D3D12_COMPILER_VALUE_TYPE_OBJECT_CODE, {} }, {D3D12_COMPILER_VALUE_TYPE_METADATA, {} } };

HRESULT hr = pCompilerCacheSession->FindValue(
    &valueKey,
    values,
    ARRAYSIZE(values),
    [](size_t SizeInBytes, _Inout_opt_ void* /*pContext*/){return malloc(SizeInBytes);},
    nullptr // No calling context needed
    );

if (SUCCEEDED(hr))
{
    // Each nonzero returned size identifies a corresponding cached typed value.
}

// Use the deallocator that corresponds with allocation even when FindValue does not succeed.  For example, the first
// allocation may have succeeded, but a subsequent call to the allocation function may have failed resulting
// in FindValue returning E_OUTOFMEMORY.
free(values[0].Value.pValue);
free(values[1].Value.pValue);
```

### Cache stores

<a id="id3d12compilercachesession-storevalue"></a>

#### ID3D12CompilerCacheSession::StoreValue

##### Declaration

```cpp
HRESULT StoreValue(
    const D3D12_COMPILER_CACHE_VALUE_KEY* pValueKey,
    const D3D12_COMPILER_CACHE_TYPED_CONST_VALUE* pTypedValues,
    UINT NumTypedValues
);
```

##### Behavior

Add a key/value pair to the compiler cache.

At least one value must be stored in the store operation, so the function returns E_INVALIDARG if pTypedValues is nullptr or NumTypedValues is zero. Each value must have a non-zero size.  Only one value per type may be stored at a time.

This API returns DXGI_ERROR_ALREADY_EXISTS if one of the non-nullptr values with pValueKey already exists.

The same key can have different typed values.
Each entry must select a declared, mapped
type without duplicates and supply a non-null readable buffer of nonzero byte
size. Stores with invalid entries return `E_INVALIDARG`.
The buffers remain caller-owned and are borrowed during the call.

An existing key with a previously absent type can receive that type. An
already stored `(key, type)` conflicts with a repeated store even when its
bytes match.
Typed entries are routed to their assigned databases. Failure or duplication
in one database does not roll back stores completed in another.

##### Parameters

`pValueKey`

[in] A unique sequence of bytes that uniquely identifies an object in the database.

`pTypedValues`

[in] An array of typed values to store.  The array size is specified by NumTypedValues.  See [D3D12_COMPILER_CACHE_TYPED_CONST_VALUE](#d3d12_compiler_cache_typed_const_value).

`NumTypedValues`

[in] The number of values in the pTypedValues array.

##### Return values

`S_OK` reports a successful store. `DXGI_ERROR_ALREADY_EXISTS` reports an
existing typed value. Invalid arguments return `E_INVALIDARG`.
Storage/allocation failures can propagate.

<a id="id3d12compilercachesession-storegroupvaluekeys"></a>

#### ID3D12CompilerCacheSession::StoreGroupValueKeys

##### Declaration

```cpp
HRESULT StoreGroupValueKeys(
    const D3D12_COMPILER_CACHE_GROUP_KEY* pGroupKey,
    UINT GroupVersion,
    const D3D12_COMPILER_CACHE_VALUE_KEY* pValueKeys,
    UINT NumValueKeys
);
```

##### Behavior

Stores a group of value keys in the cache.

This method does not check if the value keys in the group are present in the database.

Group keys are application local.  It is only required that each state object's group key is unique to the application.  Each group has a Group Version that is revised to indicate the corresponding state object with this key has changed.  When PSDBs are generated, this version number is stored with the group of cached binaries for this group.

Only one group with this key may be stored.  You cannot store multiple versions of a group in a single PSDB.

The value key list must be nonempty.

##### Parameters

`pGroupKey`

[in] A unique key that identifies the group.

`GroupVersion`

[in] The version number of the cached group.

`pValueKeys`

[in] An array of variable size keys in the group.  Each D3D12_COMPILER_CACHE_VALUE_KEY contains its own KeySize.

`NumValueKeys`

[in] The number of value keys in the group.

##### Return values

The method returns `S_OK` on success. If the group key already exists, it
returns `DXGI_ERROR_ALREADY_EXISTS`, irrespective of the proposed version.
Invalid lists or database failures can also fail the call.

<a id="compiler-plugin-foundation"></a>

## Compiler runtime and plugin responsibilities

The compiler plugin DDI connects the State Object Compiler runtime to an IHV compiler plugin. The published ABI is `d3d12compilerddi.h` in the Windows Driver Kit. It uses common `d3d12umddi.h` definitions and the calling conventions in its declarations.

<a id="plugin-ddi-version"></a>

### Plugin DDI version

The compiler plugin DDI is independently versioned from the D3D12 Usermode DDI. It consists of four 16-bit parts packed into a `UINT64`:

`MAJOR.MINOR.BUILD.REVISION`

```cpp
PLUGIN_INTERFACE_VERSION = (MAJOR << 16) | MINOR
PLUGIN_DDI_VERSION = (((UINT64)PLUGIN_INTERFACE_VERSION) << 32) | ((UINT64)((BUILD << 16) | REVISION))
```

<a id="handles-and-versions"></a>

### Published handles and version constants

```cpp
typedef D3D12DDI_HSTATEOBJECT_0054 D3D12DDI_HCOMPILERSTATEOBJECT;

D3D10DDI_H( D3D12DDI_HCOMPILERDDI )
D3D10DDI_H( D3D12DDI_HCOMPILER )

D3D10DDI_HRT(D3D12DDI_HRTCOMPILERDDI)
D3D10DDI_HRT(D3D12DDI_HRTCOMPILER)
D3D10DDI_HRT(D3D12DDI_HRTCOMPILERCACHESESSION)

//----------------------------------------------------------------------------------------------------------------------------------
// D3D12 Compiler Plugin DDI Release 0, Build rev 1.

#define D3D12DDI_COMPILER_MINOR_VERSION 0
#define D3D12DDI_COMPILER_INTERFACE_VERSION ((D3D12DDI_MAJOR_VERSION << 16) | D3D12DDI_COMPILER_MINOR_VERSION)

#define D3D12DDI_COMPILER_BUILD_VERSION_0001 1
#define D3D12DDI_COMPILER_SUPPORTED_0001 ((((UINT64)D3D12DDI_COMPILER_INTERFACE_VERSION) << 32) | (((UINT64)D3D12DDI_COMPILER_BUILD_VERSION_0001) << 16))

//----------------------------------------------------------------------------------------------------------------------------------
// D3D12 Compiler Plugin DDI Release 0, Build rev 2.
// Change the input of PFND3D12DDI_COMPILER_COMPILE_ADD_TO_STATE_OBJECT and PFND3D12DDI_COMPILER_CALC_PRIVATE_ADD_TO_STATE_OBJECT_SIZE
// remove dup structs and add defines for the new names

#define D3D12DDI_COMPILER_BUILD_VERSION_0002 2
#define D3D12DDI_COMPILER_SUPPORTED_0002 ((((UINT64)D3D12DDI_COMPILER_INTERFACE_VERSION) << 32) | (((UINT64)D3D12DDI_COMPILER_BUILD_VERSION_0002) << 16))
```

`D3D10DDI_H` and `D3D10DDI_HRT` are the driver-private and runtime-private
handle declaration macros supplied by `d3d12umddi.h` and its dependencies.

<a id="compiler-ddi-handle"></a>

#### D3D12DDI_HCOMPILERDDI

`D3D12DDI_HCOMPILERDDI` is a handle to the compiler plugin object created when opening the plugin DDI.  This object negotiates the DDI version.  When this object is destroyed, any objects or function tables retrieved from the plugin are no longer used.

<a id="runtime-ddi-handle"></a>

#### D3D12DDI_HRTCOMPILERDDI

`D3D12DDI_HRTCOMPILERDDI` identifies the compiler runtime's object for the DDI.

<a id="d3d12ddi_hcompiler"></a>

#### D3D12DDI_HCOMPILER

A compiler object is instanced from an adapter family and application identity.  It is used to compile state objects and store them in a cache session.

A handle type representing the plugin's compiler object.

<a id="d3d12ddi_hrtcompiler"></a>

#### D3D12DDI_HRTCOMPILER

A handle type representing the runtime compiler object.  Allows compiler plugins to call back into runtime.

<a id="d3d12ddi_hcompilerstateobject"></a>

#### D3D12DDI_HCOMPILERSTATEOBJECT

A handle type representing the compiler plugin's state object.  This object type allows compiler plugins to store state between Create and AddTo state object calls.

<a id="d3d12ddi_hrtcompilercachesession"></a>

#### D3D12DDI_HRTCOMPILERCACHESESSION

The runtime's compiler cache session object.

##### Remarks

This object is supplied during a compilation operation and must be used to call D3D12DDI_COMPILER_CACHE_CALLBACKS.  A given cache session handle is only valid and has the lifetime of a single compile DDI call.

<a id="open"></a>

### Opening and the negotiation table

```cpp
typedef VOID (APIENTRY *PFND3D12DDI_COMPILER_DESTROY_DDI)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_GET_SUPPORTED_VERSIONS)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    _Inout_ UINT32* puEntries,
    _Out_writes_opt_( *puEntries ) UINT64* pSupportedPluginDDIVersions
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_SET_SELECTED_VERSION)(
    D3D12DDI_HCOMPILERDDI   hCompilerDDI,
    UINT64                  PluginDDIVersion,
    UINT64                  UsermodeDDIVersion
    );

typedef enum D3D12DDI_COMPILER_TABLE_TYPE
{
    D3D12DDI_COMPILER_TABLE_TYPE_CAPABILITIES = 0, // D3D12DDI_COMPILER_CAPABILITIES_FUNCS
    D3D12DDI_COMPILER_TABLE_TYPE_COMPILER = 1,
} D3D12DDI_COMPILER_TABLE_TYPE;

typedef HRESULT ( APIENTRY * PFND3D12DDI_COMPILER_FILL_DDI_TABLE )(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    D3D12DDI_COMPILER_TABLE_TYPE TableType,
    _Out_writes_bytes_(tableSize) VOID* pTable,
    SIZE_T TableSize
    );

typedef enum D3D12DDI_COMPILER_CALLBACK_TABLE_TYPE
{
    D3D12DDI_COMPILER_CALLBACK_TABLE_TYPE_CACHE = 0,
} D3D12DDI_COMPILER_CALLBACK_TABLE_TYPE;

typedef HRESULT ( APIENTRY * PFND3D12DDI_COMPILER_SET_CALLBACK_DDI_TABLE)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    D3D12DDI_COMPILER_CALLBACK_TABLE_TYPE TableType,
    _In_reads_bytes_(TableSize) const void* pTable,
    SIZE_T TableSize
    );

typedef struct D3D12DDI_COMPILER_DDI_FUNCS
{
    PFND3D12DDI_COMPILER_DESTROY_DDI                        pfnDestroyCompilerDDI;
    PFND3D12DDI_COMPILER_GET_SUPPORTED_VERSIONS             pfnGetSupportedVersions;
    PFND3D12DDI_COMPILER_SET_SELECTED_VERSION               pfnSetSelectedVersion;
    PFND3D12DDI_COMPILER_FILL_DDI_TABLE                     pfnFillDDITable;
    PFND3D12DDI_COMPILER_SET_CALLBACK_DDI_TABLE             pfnSetCallbackDDITable;
} D3D12DDI_COMPILER_DDI_FUNCS;

typedef struct D3D12DDIARG_COMPILER_OPEN_DDI
{
    D3D12DDI_HRTCOMPILERDDI         hRTCompilerDDI;     // in:  Runtime handle
    D3D12DDI_HCOMPILERDDI           hCompilerDDI;       // out: Plugin handle
    D3D12DDI_COMPILER_DDI_FUNCS*    pDDIFuncs;          // out: Plugin function table
} D3D12DDIARG_COMPILER_OPEN_DDI;

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_OPEN_DDI)(
    _Inout_ D3D12DDIARG_COMPILER_OPEN_DDI* pOpenDDIArg
    );
```

#### PFND3D12DDI_COMPILER_OPEN_DDI

IHVs export the compiler plugin's initial entry point as `D3D12OpenCompilerDDI`.

Opens the compiler DDI and retrieves the initial DDI table for version negotiation and further DDI table retrieval.

`pOpenDDIArg` is required in/out storage. The runtime supplies
`hRTCompilerDDI` and writable `pDDIFuncs` storage. On success the plugin supplies
its allocated `hCompilerDDI` object and fills the initial negotiation table.
The plugin handle is owned by the plugin. The runtime returns it to
`pfnDestroyCompilerDDI` when finished.

##### Parameters

`pOpenDDIArg`

[in, out] Compiler runtime inputs and plugin outputs for opening the compiler DDI.

<a id="negotiation"></a>

### Version enumeration and selection

The plugin [reports the versions it supports](#supported-versions).
The compiler runtime [selects the greatest version supported by both](#selected-version)
and supplies it to the plugin along with the associated usermode DDI version.

<a id="associated-usermode-ddi"></a>

#### Associated usermode DDI version

The State Object Compiler and the D3D12 runtime use the following common concepts:

- Pipeline state object descriptions
- State object descriptions
- Some capability checks affecting these descriptions

Changes to these concepts must first be introduced in the D3D12 runtime.
Each plugin DDI version has exactly one associated usermode DDI version,
fixed at design time. Plugins must only report plugin DDI versions when they
can support the associated usermode DDI version. To expose a different
usermode DDI version, the compiler plugin must introduce a new plugin DDI
version associated with it.

<a id="supported-versions"></a>

#### PFND3D12DDI_COMPILER_GET_SUPPORTED_VERSIONS

Retrieves the list of State Object Compiler DDI versions supported by the compiler plugin.  It is only necessary to expose a new DDI version from the compiler plugin when caps or definitions related to state objects change (i.e. it does not need to rev every time driver version does, but it can)

On return, the plugin sets `*puEntries` to the number of supported versions.

When checking size of the array, the runtime will call the plugin with `*puEntries` initially set to zero and pSupportedPluginDDIVersions set to nullptr.

When requesting the array, `*puEntries` is the capacity of `pSupportedPluginDDIVersions` in elements. The plugin copies the version list into this array.

##### Parameters

`hCompilerDDI`

Compiler-plugin DDI object.

`puEntries`

[in, out] Input array capacity and returned entry count.

`pSupportedPluginDDIVersions`

[out, optional] Receives the supported compiler-plugin DDI versions.

<a id="selected-version"></a>

#### PFND3D12DDI_COMPILER_SET_SELECTED_VERSION

Sets the DDI version that the State Object Compiler runtime selects from the list the compiler plugin provides to PFND3D12DDI_COMPILER_GET_SUPPORTED_VERSIONS.

An empty intersection causes compiler factory creation to fail with
`DXGI_ERROR_UNSUPPORTED`. The runtime selects the greatest exact
intersection member. It does not negotiate an unreported compatible version.
Failures from plugin opening and version retrieval/selection fail factory
creation.

<a id="selected-version-parameters"></a>

##### Parameters

`hCompilerDDI`

The handle to the live plugin compiler DDI object.

`PluginDDIVersion`

The plugin DDI version selected from the list reported by the plugin during [PFND3D12DDI_COMPILER_GET_SUPPORTED_VERSIONS](#supported-versions).  This version number dictates which version of function tables and behaviors are used.

`UsermodeDDIVersion`

The D3D12 runtime usermode DDI version associated with PluginDDIVersion.

UsermodeDDIVersion is provided for clarity to indicate which version of concepts used by the D3D12 runtime are in use, such as PSO Descs, SO Descs, and some common caps.  This version may be relied upon when sharing implementation with the D3D12 Usermode Driver.  See [Compiler independence](#availability).

| Compiler plugin DDI | Associated usermode DDI |
| --- | --- |
| `D3D12DDI_COMPILER_SUPPORTED_0001` | `D3D12DDI_SUPPORTED_0115` |
| `D3D12DDI_COMPILER_SUPPORTED_0002` | `D3D12DDI_SUPPORTED_0115` |

<a id="tables"></a>

### Table retrieval and callback registration

<a id="fill-table"></a>

#### PFND3D12DDI_COMPILER_FILL_DDI_TABLE

Request additional function tables from the compiler plugin.

<a id="retrieval-parameters"></a>

##### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

`TableType`

Determines the type of pTable.  See [D3D12DDI_COMPILER_TABLE_TYPE](#open).

`pTable`

Buffer pointer that the plugin must copy the function table to.

`TableSize`

The size in bytes of the pTable buffer.

<a id="selection-ordering"></a>

##### Retrieval ordering

[PFND3D12DDI_COMPILER_SET_SELECTED_VERSION](#selected-version) must be called by the plugin runtime before calling this function.  This enables function table versioning based on the selected version.

<a id="callback-table-type"></a>

#### D3D12DDI_COMPILER_CALLBACK_TABLE_TYPE

Specifies which table is being set during PFND3D12DDI_COMPILER_SET_CALLBACK_DDI_TABLE.

##### Constants

`D3D12DDI_COMPILER_CALLBACK_TABLE_TYPE_CACHE`

Sets the D3D12DDI_COMPILER_CACHE_CALLBACKS table that allows for finding and storing cached values.  This table is always set before any compiler objects are created.

<a id="set-callback-table"></a>

#### PFND3D12DDI_COMPILER_SET_CALLBACK_DDI_TABLE

Sets function tables that the driver uses to callback into the State Object Compiler runtime.

<a id="registration-parameters"></a>

##### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

`TableType`

Determines the type of pTable.  See [D3D12DDI_COMPILER_CALLBACK_TABLE_TYPE](#callback-table-type).

`pTable`

Buffer pointer that contains the State Object Compiler runtime callback table.

`TableSize`

The size in bytes of the pTable buffer.

##### Remarks

The factory retrieves both [capability](#capabilities) and [compiler](#compiler-table-dependencies) tables during creation and
installs the [cache callbacks](#callback-dependencies). Failure in any of those steps prevents successful
factory creation.

<a id="destroy"></a>

#### PFND3D12DDI_COMPILER_DESTROY_DDI

Destroys the compiler DDI object.  Any function tables retrieved from the DDI are now invalid to use.

##### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

<a id="descriptions"></a>

### Common and target descriptions

<a id="shared-and-target-descriptions"></a>

See [application metadata](state-object-databases-and-identity.md#application-metadata). The compiler receives the supplied offline application identity. It does not detect its host process as the application.

<a id="d3d12ddi_version_number"></a>

#### D3D12DDI_VERSION_NUMBER

```cpp
typedef union D3D12DDI_VERSION_NUMBER
{
    UINT64 Version;
    UINT16 VersionParts[4];
} D3D12DDI_VERSION_NUMBER;
```

<a id="d3d12ddi_application_desc"></a>

#### D3D12DDI_APPLICATION_DESC

```cpp
typedef struct D3D12DDI_APPLICATION_DESC
{
    PCWSTR pExeFilename;
    PCWSTR pName;
    D3D12DDI_VERSION_NUMBER Version;
    PCWSTR pEngineName;
    D3D12DDI_VERSION_NUMBER EngineVersion;
} D3D12DDI_APPLICATION_DESC;
```

<a id="ddi-target-descriptions"></a>

#### Compiler adapter family and target descriptions

```cpp
typedef struct D3D12DDI_COMPILER_ADAPTER_FAMILY
{
    WCHAR szAdapterFamily[128];
} D3D12DDI_COMPILER_ADAPTER_FAMILY;

typedef struct D3D12DDI_COMPILER_TARGET
{
    UINT AdapterFamilyIndex;
    UINT64 ABIVersion;
} D3D12DDI_COMPILER_TARGET;
```

`szAdapterFamily` uniquely identifies an [adapter family](#adapter-families) for a hardware vendor.

The runtime validates the ABIVersion is one returned from [PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILY_ABI_VERSIONS](#abi-enumeration).

The runtime resolves an API `ABIVersion` of zero before passing a target to the plugin.

<a id="d3d12ddiarg_getcaps"></a>

#### D3D12DDIARG_GETCAPS

```cpp
typedef struct D3D12DDIARG_GETCAPS
{
    D3D12DDICAPS_TYPE Type;
    VOID* pInfo;
    VOID* pData;
    UINT DataSize;
} D3D12DDIARG_GETCAPS;
```

<a id="capabilities"></a>

### Capabilities table

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_GET_CAPS)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    _In_ CONST D3D12DDI_COMPILER_TARGET* pTarget,
    _In_ CONST D3D12DDI_APPLICATION_DESC* pApplicationDesc,
    _In_ CONST D3D12DDIARG_GETCAPS* pCaps
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILIES)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    UINT AdapterFamilyIndex,
    _Out_ D3D12DDI_COMPILER_ADAPTER_FAMILY* pAdapterFamily
    );

typedef HRESULT(APIENTRY* PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILY_ABI_VERSIONS)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    UINT AdapterFamilyIndex,
    _Inout_ UINT* pNumABIVersions,
    _Out_writes_opt_(*pNumABIVersions) UINT64* pABIVersions
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILY_COMPILER_VERSION)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    UINT AdapterFamilyIndex,
    _Out_ D3D12DDI_VERSION_NUMBER* pCompilerVersion
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_GET_APPLICATION_PROFILE_VERSION)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    _In_ CONST D3D12DDI_COMPILER_TARGET* pTarget,
    _In_ CONST D3D12DDI_APPLICATION_DESC* pApplicationDesc,
    _Out_ D3D12DDI_VERSION_NUMBER* pApplicationProfileVersion
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_CHECK_FORMAT_SUPPORT)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    _In_ CONST D3D12DDI_COMPILER_TARGET* pTarget,
    DXGI_FORMAT Format,
    _Out_ UINT* pFormatSupport
    );

typedef BOOL (APIENTRY *PFND3D12DDI_COMPILER_CHECK_MULTISAMPLE_QUALITY_LEVELS)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    _In_ CONST D3D12DDI_COMPILER_TARGET* pTarget,
    DXGI_FORMAT Format,
    UINT SampleCount,
    UINT QualityLevel
    );

// D3D12DDI_COMPILER_TABLE_TYPE_CAPABILITIES
typedef struct D3D12DDI_COMPILER_CAPABILITIES_FUNCS
{
    PFND3D12DDI_COMPILER_GET_CAPS                                   pfnGetCaps;
    PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILIES                 pfnEnumerateAdapterFamilies;
    PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILY_ABI_VERSIONS      pfnEnumerateAdapterFamilyABIVersions;
    PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILY_COMPILER_VERSION  pfnGetEnumerateAdapterFamilyCompilerVersion;
    PFND3D12DDI_COMPILER_GET_APPLICATION_PROFILE_VERSION            pfnGetApplicationProfileVersion;
    PFND3D12DDI_COMPILER_CHECK_FORMAT_SUPPORT                       pfnCheckFormatSupport;
    PFND3D12DDI_COMPILER_CHECK_MULTISAMPLE_QUALITY_LEVELS           pfnCheckMultisampleQualityLevels;

} D3D12DDI_COMPILER_CAPABILITIES_FUNCS;
```

<a id="family-enumeration"></a>

#### Adapter family enumeration

Retrieve a list of all adapter families supported by the plugin.

##### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

`AdapterFamilyIndex`

The index of the adapter family to enumerate.

`pAdapterFamily`

Describes the adapter family for the given AdapterFamilyIndex.  See [D3D12DDI_COMPILER_ADAPTER_FAMILY](#ddi-target-descriptions).

##### Remarks

Plugins must expose adapter families with contiguous indices starting at index zero.  When the index exceeds the available families, return DXGI_ERROR_NOT_FOUND.

Enumerating all adapter families can be accomplished like so:

```cpp
D3D12DDI_COMPILER_ADAPTER_FAMILY adapterFamily = {};
for (UINT AdapterFamilyIndex = 0; ; ++AdapterFamilyIndex)
{
    const HRESULT hr = pfnEnumerateAdapterFamilies(hCompilerDDI, AdapterFamilyIndex, &adapterFamily);
    if (hr == DXGI_ERROR_NOT_FOUND) break;
    if (FAILED(hr)) { /* Handle the failure. */ break; }
    // Consume adapterFamily.
}
```

<a id="abi-enumeration"></a>

#### Adapter family ABI enumeration

Retrieve the list of [ABI versions](#adapter-family-abi-version) supported for an adapter family.

##### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

`AdapterFamilyIndex`

The index of the target adapter family.  See [D3D12DDI_COMPILER_ADAPTER_FAMILY](#ddi-target-descriptions) and [PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILIES](#family-enumeration).

`pNumABIVersions`

On input, describes the capacity of pABIVersions in UINT64 elements.  `*pNumABIVersions` is zero when pABIVersions is nullptr.  This may be used to retrieve a partial list, see remarks.  On output, returns the number of ABI Versions for the adapter family.

`pABIVersions`

Receives the list of ABI Versions for the adapter family.  May be nullptr when performing a size check.

##### Remarks

Returns the compiler ABI version supported by the compiled binaries produced by this compiler.  This is compared with the supported ABI range of a driver to understand if precompiled binaries are supported.  See the [driver ABI compatibility payload](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support) capability check. A range of ABI versions is supported for an adapter family to allow targeting adapters that may not be receiving driver updates.

If the adapter family is not one of the families returned by [PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILIES](#family-enumeration) and pNumABIVersions is valid, the plugin must set `*pNumABIVersions` to zero and return `DXGI_ERROR_NOT_FOUND`.

If pNumABIVersions is nullptr, return E_INVALIDARG.

If the adapter family is valid and pNumABIVersions is non-nullptr, always set \*pNumABIVersions to the correct number of ABI versions for the family on return, regardless of other success/failure. Otherwise, set it to zero.

pABIVersions may be nullptr when performing a size check.  In that case, set \*pNumABIVersions to the number of ABI versions for the adapter family and return S_OK.

ABIVersion 0x0 and UINT64_MAX(0xffffffffffffffffui64) are reserved and must not be returned.  Compilers report version 1 for the initial version of an adapter family's ABI, and then increment this counter every time the ABI version changes.

ABI Versions must be reported in descending order, so the latest ABI version appears at `pABIVersions[0]` and the oldest ABI version is at the highest index.  If the buffer size is insufficient, driver must fill out as many ABI versions as there is room for and report DXGI_ERROR_MORE_DATA.  For example, this may be used to only retrieve the latest ABI version supported.

If \*pNumABIVersions is equal to the number of ABI version or larger, copy the complete list and set \*pNumABIVersions to the correct number of entries.  Return S_OK.

<a id="versions-and-profiles"></a>

#### Compiler version and profile version

<a id="ddi-compiler-version"></a>

##### PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILY_COMPILER_VERSION

Describes the version of a compiler for an adapter family.

###### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

`AdapterFamilyIndex`

The index specifies adapter family.  See [D3D12DDI_COMPILER_ADAPTER_FAMILY](#ddi-target-descriptions) and [PFND3D12DDI_COMPILER_ENUMERATE_ADAPTER_FAMILIES](#family-enumeration).

`pCompilerVersion`

[Compiler version changes](#versioning-guidance) signify changes in code generation that potentially impact all applications for an adapter family.  See [D3D12DDI_VERSION_NUMBER](#d3d12ddi_version_number).

###### Remarks

When the family version is absent, the plugin returns `DXGI_ERROR_NOT_FOUND`. The runtime must not consume failed compiler version output as a result. A failure does not guarantee a zero version.

<a id="ddi-profile-version"></a>

##### PFND3D12DDI_COMPILER_GET_APPLICATION_PROFILE_VERSION

Return the application profile version number.  An application profile is any application dependent profile or settings that do not impact compilation for other applications.  Any time those settings change for a given application, update the version number.

###### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

`pTarget`

Contains the adapter family and ABI version.  See [D3D12DDI_COMPILER_TARGET](#ddi-target-descriptions).

`pApplicationDesc`

Describes the target application and version.  See [D3D12DDI_APPLICATION_DESC](#d3d12ddi_application_desc).

`pApplicationProfileVersion`

Describes the version of the compiler profile that targets a specific application.  Applications are specified by application identifier and application version.  Compilers may revise this number to indicate application specific changes to compiler output.  See [D3D12DDI_VERSION_NUMBER](#d3d12ddi_version_number).

###### Remarks

A profile query with no applicable application or engine
profile succeeds with version zero. See
[GetApplicationProfileVersion](#id3d12compilerfactory-getapplicationprofileversion)
for API target validation.

<a id="capability-queries"></a>

#### Capability queries

The compiler runtime [queries plugin capabilities](#get-caps)
to translate API state object descriptions into DDI descriptions. State object
arguments and other parameters reuse DDI structures. The associated usermode
DDI version determines which structures and behavior apply.

Compiler host capabilities describe the selected target. Device capability
requirements apply to [pipeline state](pipeline-state.md) and
[state object creation](state-objects.md#createstateobject).

<a id="get-caps"></a>

##### PFND3D12DDI_COMPILER_GET_CAPS

Returns capabilities for D3D12 DDI Caps.

###### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

`pTarget`

Contains the adapter family and ABI version.  See [D3D12DDI_COMPILER_TARGET](#ddi-target-descriptions).

`pApplicationDesc`

Describes the target application and version.  Not typically used, see Remarks.  See [D3D12DDI_APPLICATION_DESC](#d3d12ddi_application_desc).

`pCaps`

Cap type, inputs and outputs.  See [D3D12DDICAPS_TYPE](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ne-d3d12umddi-d3d12ddicaps_type)

###### Remarks

This is expected to match UMD implementation for adapter drivers in the same adapter family.

The following caps may be queried:

- `D3D12DDICAPS_TYPE_SHADER`
- `D3D12DDICAPS_TYPE_D3D12_OPTIONS`
- `D3D12DDICAPS_TYPE_OPTIONS_*`
- `D3D12DDICAPS_TYPE_SHADER_MODEL_6_8_OPTIONS_0110`
- `D3D12DDICAPS_TYPE_0011_SHADER_MODELS`
- `D3D12DDICAPS_TYPE_0081_3DPIPELINESUPPORT1`

The Application Desc parameter pApplicationDesc should not typically be used.  On occasion, drivers have changed capability reporting for a specific application with known issues to work around those problems.

The selected usermode DDI version determines the capability payload layout.

<a id="formats"></a>

#### Format and multisample queries

See [Format queries](formats.md#format-query-cases) and [Multisampling](rasterization.md#multisampling).

<a id="ddi-format-support"></a>

##### PFND3D12DDI_COMPILER_CHECK_FORMAT_SUPPORT

Check support for features that are optional on some formats.

###### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

`pTarget`

Contains the adapter family and ABI version.  See [D3D12DDI_COMPILER_TARGET](#ddi-target-descriptions).

`Format`

A [DXGI_FORMAT](formats.md#dxgi-format) value for the format to return info about.

`pFormatSupport`

A D3D12DDI_FORMAT_SUPPORT bitfield for features that are optional on some formats.

###### Remarks

This is expected to match UMD implementation for adapter drivers in the same adapter family.

<a id="ddi-multisample"></a>

##### PFND3D12DDI_COMPILER_CHECK_MULTISAMPLE_QUALITY_LEVELS

Queries if the image quality level is supported for a given format and sample count.

###### Parameters

`hCompilerDDI`

The handle to the plugin compiler DDI object.

`pTarget`

Contains the adapter family and ABI version.  See [D3D12DDI_COMPILER_TARGET](#ddi-target-descriptions).

`Format`

A [DXGI_FORMAT](formats.md#dxgi-format) value for the format to check.

`SampleCount`

The number of multi-samples per pixel to check.

`QualityLevel`

The quality level to check.

###### Remarks

Returns TRUE if supported, FALSE otherwise.  This is expected to be consistent with the UMD implementation for adapter drivers in the same adapter family.

The multisample query checks a particular quality level rather than enumerating
a quality level count.

<a id="invoked-ddi"></a>

### Compiler and cache DDI behavior

The runtime calls the plugin functions in this section to create compilers and compile objects. The plugin calls the cache callbacks to find and store values and to register value keys.

<a id="compiler-table-dependencies"></a>

<a id="compiler-table-abi-dependencies"></a>

#### Compiler function table

The declarations below use compiler DDI build 2. Negotiation selects the actual layout. Common root signature, state object and pipeline types come from the selected usermode DDI version.

```cpp
typedef struct D3D12DDI_COMPILER_SHADER_DESC
{
    CONST UINT *pShaderCode;
    union
    {
        CONST D3D12DDIARG_STAGE_IO_SIGNATURES *Standard;
        CONST D3D12DDIARG_TESSELLATION_IO_SIGNATURES *Tessellation;
        CONST D3D12DDIARG_MESH_IO_SIGNATURES *Mesh;
    } IOSignatures;
    D3D12DDI_CREATE_SHADER_FLAGS Flags;
    D3D12DDI_SHADERCACHE_HASH ShaderCodeHash;
} D3D12DDI_COMPILER_SHADER_DESC;

typedef struct D3D12DDI_COMPILER_GEOMETRY_SHADER
{
    D3D12DDI_COMPILER_SHADER_DESC Shader;
    CONST D3D12DDIARG_STREAM_OUTPUT_DECLARATION_ENTRY *pOutputStreamDecl;
    UINT NumEntries;
    CONST UINT *BufferStridesInBytes;
    UINT NumStrides;
    UINT RasterizedStream;
} D3D12DDI_COMPILER_GEOMETRY_SHADER;

typedef D3D12DDI_BLEND_DESC D3D12DDI_COMPILER_BLEND_DESC;

typedef D3D12DDIARG_CREATEELEMENTLAYOUT D3D12DDI_COMPILER_ELEMENTLAYOUT_DESC;

typedef D3D12DDIARG_CREATE_ROOT_SIGNATURE_0100 D3D12DDI_COMPILER_ROOT_SIGNATURE_DESC;

typedef struct D3D12DDI_COMPILER_RASTERIZER_DESC
{
    D3D12DDI_FILL_MODE FillMode;
    D3D12DDI_CULL_MODE CullMode;
    BOOL FrontCounterClockwise;
    FLOAT DepthBias;
    FLOAT DepthBiasClamp;
    FLOAT SlopeScaledDepthBias;
    BOOL DepthClipEnable;
    BOOL ScissorEnable;
    D3D12DDI_LINE_RASTERIZATION_MODE LineRasterizationMode;
    UINT ForcedSampleCount;
    D3D12DDI_CONSERVATIVE_RASTERIZATION_MODE ConservativeRasterizationMode;
} D3D12DDI_COMPILER_RASTERIZER_DESC;

typedef struct D3D12DDI_COMPILER_DEPTH_STENCIL_DESC
{
    BOOL DepthEnable;
    D3D12DDI_DEPTH_WRITE_MASK DepthWriteMask;
    D3D12DDI_COMPARISON_FUNC DepthFunc;
    BOOL StencilEnable;
    BOOL FrontEnable;
    BOOL BackEnable;
    UINT8 FrontFaceStencilReadMask;
    UINT8 FrontFaceStencilWriteMask;
    D3D12DDI_DEPTH_STENCILOP_DESC FrontFace;
    D3D12DDI_DEPTH_STENCILOP_DESC BackFace;
    BOOL DepthBoundsTestEnable;
    UINT8 BackFaceStencilReadMask;
    UINT8 BackFaceStencilWriteMask;
} D3D12DDI_COMPILER_DEPTH_STENCIL_DESC;

typedef D3D12DDI_VIEW_INSTANCING_DESC D3D12DDI_COMPILER_VIEW_INSTANCING_DESC;

typedef struct D3D12DDIARG_COMPILER_COMPILE_PIPELINE_STATE
{
    D3D12DDI_COMPILER_SHADER_DESC *pComputeShader;
    D3D12DDI_COMPILER_SHADER_DESC *pVertexShader;
    D3D12DDI_COMPILER_SHADER_DESC *pPixelShader;
    D3D12DDI_COMPILER_SHADER_DESC *pDomainShader;
    D3D12DDI_COMPILER_SHADER_DESC *pHullShader;
    D3D12DDI_COMPILER_GEOMETRY_SHADER *pGeometryShader;
    D3D12DDI_COMPILER_ROOT_SIGNATURE_DESC *pRootSignature;
    D3D12DDI_COMPILER_BLEND_DESC *pBlendState;
    UINT SampleMask;
    D3D12DDI_COMPILER_RASTERIZER_DESC *pRasterizerState;
    D3D12DDI_COMPILER_DEPTH_STENCIL_DESC *pDepthStencilState;
    D3D12DDI_COMPILER_ELEMENTLAYOUT_DESC *pElementLayout;
    D3D12DDI_INDEX_BUFFER_STRIP_CUT_VALUE IBStripCutValue;
    D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE PrimitiveTopologyType;
    UINT NumRenderTargets;
    DXGI_FORMAT RTVFormats[8];
    DXGI_FORMAT DSVFormat;
    DXGI_SAMPLE_DESC SampleDesc;
    D3D12DDI_COMPILER_VIEW_INSTANCING_DESC ViewInstancingDesc;
    D3D12DDI_COMPILER_SHADER_DESC *pMeshShader;
    D3D12DDI_COMPILER_SHADER_DESC *pAmplificationShader;
} D3D12DDIARG_COMPILER_COMPILE_PIPELINE_STATE;

typedef SIZE_T (APIENTRY *PFND3D12DDI_COMPILER_CALC_PRIVATE_COMPILER_SIZE)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    _In_ CONST D3D12DDI_COMPILER_TARGET* pTarget,
    _In_ CONST D3D12DDI_APPLICATION_DESC* pApplicationDesc
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_CREATE_COMPILER)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    _In_ CONST D3D12DDI_COMPILER_TARGET* pTarget,
    _In_ CONST D3D12DDI_APPLICATION_DESC* pApplicationDesc,
    D3D12DDI_HCOMPILER hCompiler,
    D3D12DDI_HRTCOMPILER hRTCompiler
    );

typedef VOID (APIENTRY *PFND3D12DDI_COMPILER_DESTROY_COMPILER)(
    D3D12DDI_HCOMPILERDDI hCompilerDDI,
    D3D12DDI_HCOMPILER hCompiler
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_COMPILE_PIPELINE_STATE)(
    D3D12DDI_HCOMPILER hCompiler,
    D3D12DDI_HRTCOMPILERCACHESESSION hrtCompilerCacheSession,
    D3D12DDI_COMPILER_VALUE_TYPE_FLAGS ValueTypeFlags,
    CONST D3D12DDIARG_COMPILER_COMPILE_PIPELINE_STATE* pPipelineStateArg
    );

typedef SIZE_T (APIENTRY *PFND3D12DDI_COMPILER_CALC_PRIVATE_STATE_OBJECT_SIZE)(
    D3D12DDI_HCOMPILER hCompiler,
    _In_ CONST D3D12DDIARG_CREATE_STATE_OBJECT_0054* pCreateStateObject
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_COMPILE_CREATE_STATE_OBJECT)(
    D3D12DDI_HCOMPILER hCompiler,
    D3D12DDI_HRTCOMPILERCACHESESSION hrtCompilerCacheSession,
    D3D12DDI_COMPILER_VALUE_TYPE_FLAGS ValueTypeFlags,
    _In_ CONST D3D12DDIARG_CREATE_STATE_OBJECT_0054* pCreateStateObject,
    D3D12DDI_HCOMPILERSTATEOBJECT hStateObject
    );

typedef SIZE_T (APIENTRY *PFND3D12DDI_COMPILER_CALC_PRIVATE_ADD_TO_STATE_OBJECT_SIZE)(
    D3D12DDI_HCOMPILER hCompiler,
    _In_ CONST D3D12DDIARG_ADD_TO_STATE_OBJECT_0072* pAddToStateObject
    );

typedef HRESULT (APIENTRY *PFND3D12DDI_COMPILER_COMPILE_ADD_TO_STATE_OBJECT)(
    D3D12DDI_HCOMPILER hCompiler,
    D3D12DDI_HRTCOMPILERCACHESESSION hrtCompilerCacheSession,
    D3D12DDI_COMPILER_VALUE_TYPE_FLAGS ValueTypeFlags,
    _In_ CONST D3D12DDIARG_ADD_TO_STATE_OBJECT_0072* pAddToStateObject,
    D3D12DDI_HCOMPILERSTATEOBJECT hStateObject
    );

typedef VOID ( APIENTRY* PFND3D12DDI_COMPILER_DESTROY_STATE_OBJECT )(
    D3D12DDI_HCOMPILER hCompiler,
    D3D12DDI_HCOMPILERSTATEOBJECT hStateObject
    );

// D3D12DDI_COMPILER_TABLE_TYPE_COMPILER
typedef struct D3D12DDI_COMPILER_FUNCS
{
    PFND3D12DDI_COMPILER_CALC_PRIVATE_COMPILER_SIZE             pfnCalcPrivateCompilerSize;
    PFND3D12DDI_COMPILER_CREATE_COMPILER                        pfnCreateCompiler;
    PFND3D12DDI_COMPILER_DESTROY_COMPILER                       pfnDestroyCompiler;
    PFND3D12DDI_COMPILER_COMPILE_PIPELINE_STATE                 pfnCompilePipelineState;
    PFND3D12DDI_COMPILER_CALC_PRIVATE_STATE_OBJECT_SIZE         pfnCalcPrivateStateObjectSize;
    PFND3D12DDI_COMPILER_COMPILE_CREATE_STATE_OBJECT            pfnCompileCreateStateObject;
    PFND3D12DDI_COMPILER_CALC_PRIVATE_ADD_TO_STATE_OBJECT_SIZE  pfnCalcPrivateAddToStateObjectSize;
    PFND3D12DDI_COMPILER_COMPILE_ADD_TO_STATE_OBJECT            pfnCompileAddToStateObject;
    PFND3D12DDI_COMPILER_DESTROY_STATE_OBJECT                   pfnDestroyStateObject;
} D3D12DDI_COMPILER_FUNCS;
```

<a id="pfnd3d12ddi_compiler_calc_private_compiler_size"></a>

#### PFND3D12DDI_COMPILER_CALC_PRIVATE_COMPILER_SIZE

Determine the size of the driver compiler object.

##### Parameters

`hCompilerDDI`

Compiler-plugin DDI object.

`pTarget`

Contains the adapter family and ABI version.  See [D3D12DDI_COMPILER_TARGET](#ddi-target-descriptions).

`pApplicationDesc`

Describes the target application and version.  See [D3D12DDI_APPLICATION_DESC](#d3d12ddi_application_desc).

##### Remarks

The memory for storing the plugin's CPU object representing the compiler is allocated by the caller. This method is used to calculate the plugin's object size.

<a id="pfnd3d12ddi_compiler_create_compiler"></a>

#### PFND3D12DDI_COMPILER_CREATE_COMPILER

Create the driver compiler object.

##### Parameters

`hCompilerDDI`

Compiler-plugin DDI object.

`pTarget`

Contains the adapter family and ABI version.  See [D3D12DDI_COMPILER_TARGET](#ddi-target-descriptions).

`pApplicationDesc`

Describes the target application and version.  See [D3D12DDI_APPLICATION_DESC](#d3d12ddi_application_desc).

`hCompiler`

Handle for plugin compiler object.  Memory is allocated by the caller, and plugin places compiler object.

`hRTCompiler`

Compiler runtime handle.

##### Remarks

`hRTCompiler` is the runtime compiler handle supplied to the plugin.
The size query and create/destroy entries also receive the owning
`hCompilerDDI` in the published ABI. The runtime allocates private object
storage using the reported byte size; destruction ends the placed plugin
object before that storage is reclaimed. A failing `HRESULT` from plugin
creation fails compiler creation.

<a id="pfnd3d12ddi_compiler_destroy_compiler"></a>

#### PFND3D12DDI_COMPILER_DESTROY_COMPILER

Destroy the plugin object placed in the caller-provided private allocation. The caller reclaims that allocation after placement destruction.

##### Parameters

`hCompilerDDI`

Compiler-plugin DDI object.

`hCompiler`

Handle for plugin compiler object.

<a id="compiler-ddi-operation-contract"></a>

#### Common compile DDI contract

<a id="shared-compile-ddi-contract"></a>

| Compiler DDI | API operation |
| --- | --- |
| `PFND3D12DDI_COMPILER_COMPILE_PIPELINE_STATE` | [CompilePipelineState](#id3d12compiler-compilepipelinestate), [CompilePipelineState1](#id3d12compiler1-compilepipelinestate1) |
| `PFND3D12DDI_COMPILER_COMPILE_CREATE_STATE_OBJECT` | [CompileStateObject](#id3d12compiler-compilestateobject), [CompileStateObject1](#id3d12compiler1-compilestateobject1) |
| `PFND3D12DDI_COMPILER_COMPILE_ADD_TO_STATE_OBJECT` | [CompileAddToStateObject](#id3d12compiler-compileaddtostateobject), [CompileAddToStateObject1](#id3d12compiler1-compileaddtostateobject1) |

See [Output storage](#output-storage), [completion](#compile-completion), and [the compiler error protocol](#compile-error-protocol). The plugin uses [store](#pfnd3d12ddi_compiler_cache_store_value_cb)
and [find](#pfnd3d12ddi_compiler_cache_find_value_cb) callbacks for compiled values.
The [cache callback table](#callback-dependencies)
is installed before compiler creation. On success, a compile DDI must not
return until all compiled output is stored.

<a id="pfnd3d12ddi_compiler_compile_pipeline_state"></a>

#### PFND3D12DDI_COMPILER_COMPILE_PIPELINE_STATE

Compile a graphics or compute pipeline state.

##### Parameters

`hCompiler`

Handle for plugin compiler object.

`hrtCompilerCacheSession`

The compiler cache session callback handle.  Used with cache operations to find/store values and set the values associated with the object being compiled.  See [Cache Session Callbacks](#d3d12ddi_compiler_cache_callbacks).

`ValueTypeFlags`

Specify which value types must be stored before successful return.  See [D3D12DDI_COMPILER_VALUE_TYPE_FLAGS](#d3d12ddi_compiler_value_type_flags).

`pPipelineStateArg`

Creation arguments for the pipeline state object to compile.

##### Remarks

The driver must call [PFND3D12DDI_COMPILER_CACHE_SET_OBJECT_VALUE_KEYS_CB](#pfnd3d12ddi_compiler_cache_set_object_value_keys_cb) once before returning success to set the values associated with this pipeline state object definition.

<a id="pfnd3d12ddi_compiler_calc_private_state_object_size"></a>

#### PFND3D12DDI_COMPILER_CALC_PRIVATE_STATE_OBJECT_SIZE

Calculate the size needed for compiler's state object implementation.

##### Parameters

`hCompiler`

Handle for plugin compiler object.

`pCreateStateObject`

Creation arguments for the state object.

<a id="pfnd3d12ddi_compiler_compile_create_state_object"></a>

#### PFND3D12DDI_COMPILER_COMPILE_CREATE_STATE_OBJECT

##### Parameters

`hCompiler`

Handle for plugin compiler object.

`hrtCompilerCacheSession`

The compiler cache session callback handle.  Used with cache operations to find/store values and set the values associated with the object being compiled.  See [Cache Session Callbacks](#d3d12ddi_compiler_cache_callbacks).

`ValueTypeFlags`

Specify which value types must be stored before successful return.  See [D3D12DDI_COMPILER_VALUE_TYPE_FLAGS](#d3d12ddi_compiler_value_type_flags).

`pCreateStateObject`

Creation arguments for the state object.

`hStateObject`

A handle pointing to the pre-allocated space for the compiler object.  Compiler places the object in this allocation and uses it to store state to support future calls to [PFND3D12DDI_COMPILER_COMPILE_ADD_TO_STATE_OBJECT](#pfnd3d12ddi_compiler_compile_add_to_state_object) calls.

##### Remarks

The lifetime of pCreateStateObject is guaranteed until hStateObject is destroyed; therefore, compiler only needs to store a pointer to this structure to support future AddToStateObject calls.  Compiler must store other state needed for future compilation with hStateObject, such as keys to lookup stored values.

The driver must call [PFND3D12DDI_COMPILER_CACHE_SET_OBJECT_VALUE_KEYS_CB](#pfnd3d12ddi_compiler_cache_set_object_value_keys_cb) once before returning success to set the values associated with this state object definition. The [exception for collections with no compiled output](#output-storage) applies.

<a id="pfnd3d12ddi_compiler_calc_private_add_to_state_object_size"></a>

#### PFND3D12DDI_COMPILER_CALC_PRIVATE_ADD_TO_STATE_OBJECT_SIZE

Calculate the size needed for compiler's state object implementation when adding to an existing state object.

##### Parameters

`hCompiler`

Handle for plugin compiler object.

`pAddToStateObject`

Creation arguments for the add operation.

The parent handle is carried in pAddToStateObject->StateObjectToGrowFrom.

<a id="pfnd3d12ddi_compiler_compile_add_to_state_object"></a>

#### PFND3D12DDI_COMPILER_COMPILE_ADD_TO_STATE_OBJECT

##### Parameters

`hCompiler`

Handle for plugin compiler object.

`hrtCompilerCacheSession`

The compiler cache session callback handle.  Used with cache operations to find/store values and set the values associated with the object being compiled.  See [Cache Session Callbacks](#d3d12ddi_compiler_cache_callbacks).

`ValueTypeFlags`

Specify which value types must be stored before successful return.  See [D3D12DDI_COMPILER_VALUE_TYPE_FLAGS](#d3d12ddi_compiler_value_type_flags).

`pAddToStateObject`

Creation arguments for the add operation.

The parent handle is carried in pAddToStateObject->StateObjectToGrowFrom.

`hStateObject`

A handle pointing to the pre-allocated space for the compiler object.  Compiler places the object in this allocation and uses it to store state to support future AddToStateObject calls.

##### Remarks

The pAddToStateObject description remains valid until hStateObject is destroyed, so the compiler can retain a pointer to that description for later additions. The StateObjectToGrowFrom plugin handle need not remain alive with the child; the plugin must retain the dependency state it needs.  Compiler must store other state needed for future compilation with hStateObject, such as keys to lookup stored values.

The driver must call [PFND3D12DDI_COMPILER_CACHE_SET_OBJECT_VALUE_KEYS_CB](#pfnd3d12ddi_compiler_cache_set_object_value_keys_cb) once before returning success to set the values associated with this state object definition.

<a id="pfnd3d12ddi_compiler_destroy_state_object"></a>

#### PFND3D12DDI_COMPILER_DESTROY_STATE_OBJECT

Destroys the compiler state object placed in the caller-provided private allocation. The caller reclaims the allocation after the plugin destroys its placed object.

##### Parameters

`hCompiler`

Handle for plugin compiler object.

`hStateObject`

The state object to destroy.

<a id="callback-dependencies"></a>

<a id="callback-table-abi-dependencies"></a>

#### Cache callback table

```cpp
typedef enum D3D12DDI_COMPILER_CACHE_VALUE_TYPE
{
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE_OBJECT_CODE        = 0,
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE_METADATA           = 1,
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE_DEBUG_PDB          = 2,
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE_PERFORMANCE_DATA   = 3,

} D3D12DDI_COMPILER_CACHE_VALUE_TYPE;

typedef enum D3D12DDI_COMPILER_VALUE_TYPE_FLAGS
{
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE_FLAG_NONE = 0x00000000,
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE_FLAG_OBJECT_CODE = (1 << D3D12DDI_COMPILER_CACHE_VALUE_TYPE_OBJECT_CODE),
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE_FLAG_METADATA = (1 << D3D12DDI_COMPILER_CACHE_VALUE_TYPE_METADATA),
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE_FLAG_DEBUG_PDB = (1 << D3D12DDI_COMPILER_CACHE_VALUE_TYPE_DEBUG_PDB),
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE_FLAG_PERFORMANCE_DATA = (1 << D3D12DDI_COMPILER_CACHE_VALUE_TYPE_PERFORMANCE_DATA),

} D3D12DDI_COMPILER_CACHE_VALUE_TYPE_FLAGS;
DEFINE_ENUM_FLAG_OPERATORS( D3D12DDI_COMPILER_CACHE_VALUE_TYPE_FLAGS )
```

```cpp
typedef struct D3D12DDI_COMPILER_CACHE_VALUE_KEY
{
    _Field_size_bytes_full_(KeySize) const void* pKey;
    UINT KeySize;
} D3D12DDI_COMPILER_CACHE_VALUE_KEY;

typedef struct D3D12DDI_COMPILER_CACHE_VALUE
{
    _Field_size_bytes_opt_(ValueSize) void* pValue;
    SIZE_T ValueSize;
} D3D12DDI_COMPILER_CACHE_VALUE;

typedef struct D3D12DDI_COMPILER_CACHE_TYPED_VALUE
{
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE  Type;
    D3D12DDI_COMPILER_CACHE_VALUE       Value;
} D3D12DDI_COMPILER_CACHE_TYPED_VALUE;

typedef struct D3D12DDI_COMPILER_CACHE_CONST_VALUE
{
    _Field_size_bytes_opt_(ValueSize) const void* pValue;
    SIZE_T ValueSize;
} D3D12DDI_COMPILER_CACHE_CONST_VALUE;

typedef struct D3D12DDI_COMPILER_CACHE_TYPED_CONST_VALUE
{
    D3D12DDI_COMPILER_CACHE_VALUE_TYPE  Type;
    D3D12DDI_COMPILER_CACHE_CONST_VALUE Value;
} D3D12DDI_COMPILER_CACHE_TYPED_CONST_VALUE;

typedef void* (__stdcall* PFND3D12DDI_COMPILER_ALLOCATION) (
    SIZE_T SizeInBytes,
    _Inout_opt_ void* pContext
    );

typedef HRESULT (APIENTRY CALLBACK *PFND3D12DDI_COMPILER_CACHE_FIND_VALUE_CB)(
    D3D12DDI_HRTCOMPILERCACHESESSION hrtCompilerCache,
    _In_ const D3D12DDI_COMPILER_CACHE_VALUE_KEY* pValueKey,
    _Inout_count_(NumValues) D3D12DDI_COMPILER_CACHE_TYPED_VALUE* pValues,
    UINT NumValues,
    _In_opt_ PFND3D12DDI_COMPILER_ALLOCATION pCallbackFunc,
    _Inout_opt_ void* pContext
    );

typedef HRESULT (APIENTRY CALLBACK *PFND3D12DDI_COMPILER_CACHE_STORE_VALUE_CB)(
    D3D12DDI_HRTCOMPILERCACHESESSION hrtCompilerCacheSession,
    _In_ const D3D12DDI_COMPILER_CACHE_VALUE_KEY* pValueKey,
    _In_reads_(NumValues) const D3D12DDI_COMPILER_CACHE_TYPED_CONST_VALUE* pValues,
    UINT NumValues
    );

typedef HRESULT (APIENTRY CALLBACK *PFND3D12DDI_COMPILER_CACHE_SET_OBJECT_VALUE_KEYS_CB)(
    D3D12DDI_HRTCOMPILERCACHESESSION hrtCompilerCacheSession,
    _In_reads_(NumValueKeys) const D3D12DDI_COMPILER_CACHE_VALUE_KEY* pValueKeys,
    UINT NumValueKeys
    );

typedef struct D3D12DDI_COMPILER_CACHE_CALLBACKS
{
    PFND3D12DDI_COMPILER_CACHE_FIND_VALUE_CB pfnCompilerCacheFindValue;
    PFND3D12DDI_COMPILER_CACHE_STORE_VALUE_CB pfnCompilerCacheStoreValue;
    PFND3D12DDI_COMPILER_CACHE_SET_OBJECT_VALUE_KEYS_CB pfnCompilerCacheSetObjectValueKeys;
} D3D12DDI_COMPILER_CACHE_CALLBACKS;
```

<a id="d3d12ddi_compiler_cache_value_type"></a>

##### D3D12DDI_COMPILER_CACHE_VALUE_TYPE

Value meanings are defined by [D3D12_COMPILER_VALUE_TYPE](#d3d12_compiler_value_type).

<a id="d3d12ddi_compiler_value_type_flags"></a>

##### D3D12DDI_COMPILER_VALUE_TYPE_FLAGS

Output selection is defined by [D3D12_COMPILER_VALUE_TYPE_FLAGS](#d3d12_compiler_value_type_flags).

<a id="d3d12ddi_compiler_cache_value_key"></a>

##### D3D12DDI_COMPILER_CACHE_VALUE_KEY

Key semantics are defined by [D3D12_COMPILER_CACHE_VALUE_KEY](#d3d12_compiler_cache_value_key).

<a id="d3d12ddi_compiler_cache_value"></a>

##### D3D12DDI_COMPILER_CACHE_VALUE

Buffer semantics are defined by [D3D12_COMPILER_CACHE_VALUE](#d3d12_compiler_cache_value).
The DDI uses `SIZE_T` for `ValueSize`, rather than the API's `UINT`.

<a id="d3d12ddi_compiler_cache_typed_value"></a>

##### D3D12DDI_COMPILER_CACHE_TYPED_VALUE

The type and buffer pair follows [D3D12_COMPILER_CACHE_TYPED_VALUE](#d3d12_compiler_cache_typed_value),
using the [DDI buffer layout](#d3d12ddi_compiler_cache_value).

<a id="d3d12ddi_compiler_cache_const_value"></a>

##### D3D12DDI_COMPILER_CACHE_CONST_VALUE

Buffer semantics are defined by [D3D12_COMPILER_CACHE_CONST_VALUE](#d3d12_compiler_cache_const_value).
The DDI uses `SIZE_T` for `ValueSize`, rather than the API's `UINT`.

<a id="d3d12ddi_compiler_cache_typed_const_value"></a>

##### D3D12DDI_COMPILER_CACHE_TYPED_CONST_VALUE

The type and buffer pair follows [D3D12_COMPILER_CACHE_TYPED_CONST_VALUE](#d3d12_compiler_cache_typed_const_value),
using the [DDI const buffer layout](#d3d12ddi_compiler_cache_const_value).

<a id="d3d12ddi_compiler_cache_callbacks"></a>

##### D3D12DDI_COMPILER_CACHE_CALLBACKS

###### Members

[`pfnCompilerCacheFindValue`](#pfnd3d12ddi_compiler_cache_find_value_cb)

[`pfnCompilerCacheStoreValue`](#pfnd3d12ddi_compiler_cache_store_value_cb)

[`pfnCompilerCacheSetObjectValueKeys`](#pfnd3d12ddi_compiler_cache_set_object_value_keys_cb)

<a id="pfnd3d12ddi_compiler_cache_find_value_cb"></a>

#### PFND3D12DDI_COMPILER_CACHE_FIND_VALUE_CB

Find a previously stored value in the cache.

##### Parameters

`hrtCompilerCache`

The compiler cache session  callback handle received during a compilation operation.

`pValueKey`

The unique identifier for the value.  See [D3D12DDI_COMPILER_CACHE_VALUE_KEY](#d3d12ddi_compiler_cache_value_key).

`pValues`

An array of typed values to retrieve the size or values of during the operation.  The array size is specified by NumValues.  See [D3D12DDI_COMPILER_CACHE_TYPED_VALUE](#d3d12ddi_compiler_cache_typed_value).

`NumValues`

The number of values in the pValues array.

`pCallbackFunc`

An optional callback function for allocating value buffers.  See Remarks.

`pContext`

A compiler plugin specified context pointer that is passed to the callback.  Use this to pass parameters to the allocation callback function.

##### Remarks

See [FindValue](#id3d12compilercachesession-findvalue). Its allocator must return suitably aligned storage or null and must not let exceptions escape. The plugin frees successful allocations, including those made before a later lookup failure.

<a id="pfnd3d12ddi_compiler_cache_store_value_cb"></a>

#### PFND3D12DDI_COMPILER_CACHE_STORE_VALUE_CB

Add a key/value pair to the compiler cache.

##### Parameters

`hrtCompilerCacheSession`

The compiler cache session  callback handle received during a compilation operation.

`pValueKey`

The unique identifier for the value.  See [D3D12DDI_COMPILER_CACHE_VALUE_KEY](#d3d12ddi_compiler_cache_value_key).

`pValues`

An array of typed values to store.  The array size is specified by NumValues.  See [D3D12DDI_COMPILER_CACHE_TYPED_CONST_VALUE](#d3d12ddi_compiler_cache_typed_const_value).

`NumValues`

The number of values in the pValues array.

##### Remarks

Flags during the compile operation indicate which values must be stored.  See [D3D12DDI_COMPILER_VALUE_TYPE_FLAGS](#d3d12ddi_compiler_value_type_flags).  Values are optionally stored to accommodate various scenarios such as generating PDB for existing object code with a matching compiler and source or Shader Explorer only needing the performance data output.

See [StoreValue](#id3d12compilercachesession-storevalue). The DDI uses its
[const value buffer layout](#d3d12ddi_compiler_cache_const_value). Input buffers
remain plugin-owned and are only consumed during the callback.
Before a compile function returns success, the plugin must make every requested value type available through the cache callbacks, by storing it or by reusing a stored value. The plugin may store types separately. It handles store failures and need not undo earlier successful stores.

<a id="pfnd3d12ddi_compiler_cache_set_object_value_keys_cb"></a>

#### PFND3D12DDI_COMPILER_CACHE_SET_OBJECT_VALUE_KEYS_CB

A callback to set the list of value keys associated with an object.

##### Parameters

`hrtCompilerCacheSession`

The compiler cache session  callback handle received during a compilation operation.

`pValueKeys`

The unique identifiers for the values.  See [D3D12DDI_COMPILER_CACHE_VALUE_KEY](#d3d12ddi_compiler_cache_value_key).

`NumValueKeys`

The number of keys specified by pValueKeys.

##### Remarks

This stored list specifies the values that the driver receives during title cooperative scenarios.  It may also be used for other database management operations to map values back to state object definitions.  The compiler plugin must call this function once before returning success from a compile operation. The [exception for collections with no compiled output](#output-storage) applies.

The runtime calls [`StoreGroupValueKeys`](#id3d12compilercachesession-storegroupvaluekeys) with the same `pValueKeys` for each [group key and version](#compiler-group-keys), in array order. Registration does not verify that all requested value kinds exist.

The runtime continues to the next group if a store returns `DXGI_ERROR_ALREADY_EXISTS`. On any other store failure, it stops and returns the failure to the plugin. Otherwise the callback returns `S_OK`.
