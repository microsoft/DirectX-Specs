<a id="offline-compilation"></a>

# Offline compilation

Offline driver/pipeline compilation produces vendor-dependent pipeline state
and state object output from creation descriptions and shader bytecode. It is
distinct from HLSL frontend compilation. It is "offline" because it happens outside
of the target application's process, and does not use an installed driver.

<a id="motivation"></a>

<a id="compiler-runtime-design"></a>

## Compiler runtime design

Independent hardware vendors (IHVs) expose compilers in a GPU compiler plugin DLL via a [Plugin DDI](compiler-plugin-foundation.md#compiler-plugin-foundation).

The [Microsoft Compiler Runtime](#availability) wraps these plugins with an [API](#exports) in `D3D12StateObjectCompiler.dll` for independent software vendors (ISVs).

The Microsoft API is nano-COM and exposes [compiling and caching](compiler-invocation-and-cache-output.md) functionality to ISVs and the cloud compilation service.  It allows callers to [enumerate adapter families](#id3d12compilerfactory-enumerateadapterfamilies) and [create compilers](compiler-invocation-and-cache-output.md#id3d12compilerfactory-createcompiler).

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

<a id="adapter-families"></a>

### Adapter families

An adapter family is a set of adapters that all share the same compiled output for a given ABI version.

IHVs define adapter families with a [string identifier](#d3d12_adapter_family).

A family index identifies an entry within this factory's plugin enumeration,
not a DXGI adapter ordinal or a persistent cross-plugin identifier.

<a id="adapter-family-abi-version"></a>

### Adapter family ABI version

A valid family must provide at least one ABI. The initial ABI version is 1.
The compiler must [increment the counter](compiler-plugin-foundation.md#abi-enumeration)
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
plugin must [update that application's profile version](compiler-plugin-foundation.md#ddi-profile-version).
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
[`D3D12OpenCompilerDDI`](compiler-plugin-foundation.md#open) export,
opens the plugin and [negotiates a common plugin DDI version](#plugin-ddi-version).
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

<a id="factory-child"></a>

## Factory child ownership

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

<a id="foundation-example"></a>

## Example: creating a factory and querying a profile version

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

## Compiler runtime and plugin responsibilities

<a id="plugin-ddi-version"></a>

### Plugin DDI version

The compiler plugin DDI is independently versioned from the D3D12 Usermode DDI. It consists of four 16-bit parts packed into a `UINT64`:

`MAJOR.MINOR.BUILD.REVISION`

```cpp
PLUGIN_INTERFACE_VERSION = (MAJOR << 16) | MINOR
PLUGIN_DDI_VERSION = (((UINT64)PLUGIN_INTERFACE_VERSION) << 32) | ((UINT64)((BUILD << 16) | REVISION))
```

The plugin [reports the versions it supports](compiler-plugin-foundation.md#supported-versions).
The compiler runtime [selects the greatest version supported by both](compiler-plugin-foundation.md#selected-version)
and supplies it to the plugin along with the associated usermode DDI version.

<a id="associated-usermode-ddi"></a>

### Associated usermode DDI version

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

<a id="capability-queries"></a>

### Capability queries

The compiler runtime [queries plugin capabilities](compiler-plugin-foundation.md#get-caps)
to translate API state object descriptions into DDI descriptions. State object
arguments and other parameters reuse DDI structures. The associated usermode
DDI version determines which structures and behavior apply.

Compiler host capabilities describe the selected target. Device capability
requirements apply to [pipeline state](pipeline-state.md) and
[state object creation](state-objects.md#createstateobject).
