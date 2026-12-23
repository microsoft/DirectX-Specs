<a id="shader-delivery-and-caching"></a>

# Shader delivery and caching

<ins><!-- d3d12-review-inline:begin:shader-cache:framing:2:authored:opus-opening-model -->Application cache sessions store application-selected opaque key/value data
in caches that the application creates and identifies. They are distinct from
the implicit caches used for driver compilations or runtime shader conversions.
[`ShaderCacheControl`](#id3d12device9-shadercachecontrol) can enable, disable
or clear both kinds of cache.<!-- d3d12-review-inline:end:shader-cache:framing:2:authored:opus-opening-model --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:framing:0:authored:opus-offline-route -->[Offline driver/pipeline compilation](offline-compilation.md#compiler-runtime-design)
produces vendor-dependent pipeline state and state object output from DXBC or
DXIL bytecode. Its [compiler cache sessions](offline-compilation.md#output-storage)
store typed compilation results and group mappings rather than
application-selected opaque values.<!-- d3d12-review-inline:end:shader-cache:framing:0:authored:opus-offline-route --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:architecture:0:authored:precompiled-lookup -->For [Advanced Shader Delivery](advanced-shader-delivery.md#advanced-shader-delivery),
an application can [select a cache session](#psdb-subobject) for precompiled
shader lookup during pipeline state or state object creation.<!-- d3d12-review-inline:end:shader-delivery-and-caching:architecture:0:authored:precompiled-lookup --></ins>

<a id="cache-support"></a>

## Cache support and availability

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:0:modified:edit -->`D3D12_SHADER_CACHE_SUPPORT_FLAGS` describes the `SupportFlags` output of
[`D3D12_FEATURE_DATA_SHADER_CACHE`](devices-and-capabilities.md#d3d12_feature_data_shader_cache).
[`D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT`](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support)
reports the ABI range used for [database compatibility](runtime-cache-discovery.md#compatibility).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:0:modified:edit --></ins>

<a id="d3d12-shader-cache-support-flags"></a>

### D3D12_SHADER_CACHE_SUPPORT_FLAGS

```cpp
typedef enum D3D12_SHADER_CACHE_SUPPORT_FLAGS
{
    D3D12_SHADER_CACHE_SUPPORT_NONE                     = 0x0,
    D3D12_SHADER_CACHE_SUPPORT_SINGLE_PSO               = 0x1, // Always supported
    D3D12_SHADER_CACHE_SUPPORT_LIBRARY                  = 0x2,
    D3D12_SHADER_CACHE_SUPPORT_AUTOMATIC_INPROC_CACHE   = 0x4,
    D3D12_SHADER_CACHE_SUPPORT_AUTOMATIC_DISK_CACHE     = 0x8,
    D3D12_SHADER_CACHE_SUPPORT_DRIVER_MANAGED_CACHE     = 0x10,
    D3D12_SHADER_CACHE_SUPPORT_SHADER_CONTROL_CLEAR     = 0x20,
    D3D12_SHADER_CACHE_SUPPORT_SHADER_SESSION_DELETE    = 0x40,
    D3D12_SHADER_CACHE_SUPPORT_TRIM_WHEN_FULL           = 0x100,
    D3D12_SHADER_CACHE_SUPPORT_RESERVE_MAXIMUM_SIZE     = 0x200,
    D3D12_SHADER_CACHE_SUPPORT_STORE_OVERWRITE          = 0x400,
    D3D12_SHADER_CACHE_SUPPORT_DELETE_BY_DESC           = 0x800,
    D3D12_SHADER_CACHE_SUPPORT_STORE_DO_NOT_EVICT       = 0x1000,
    D3D12_SHADER_CACHE_SUPPORT_SESSION_INFO             = 0x2000,
    D3D12_SHADER_CACHE_SUPPORT_TRIM_TO                  = 0x4000,
    D3D12_SHADER_CACHE_SUPPORT_SESSION_DESC1            = 0x8000,
} D3D12_SHADER_CACHE_SUPPORT_FLAGS;
```

Flag names in the following table omit the `D3D12_SHADER_CACHE_SUPPORT_` prefix.

| Flag | Meaning |
| --- | --- |
| `NONE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:1:authored:edit -->No shader cache support bits.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:1:authored:edit --></ins> |
| `SINGLE_PSO` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:2:authored:edit -->Supports the `CachedPSO` member of graphics and compute PSO descriptions. This is always supported.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:2:authored:edit --></ins> |
| `LIBRARY` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:3:authored:edit -->Supports application-controlled PSO grouping/caching through `ID3D12PipelineLibrary`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:3:authored:edit --></ins> |
| `AUTOMATIC_INPROC_CACHE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:4:authored:edit -->OS-managed compiled-shader cache in memory during the application's current run.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:4:authored:edit --></ins> |
| `AUTOMATIC_DISK_CACHE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:5:authored:edit -->OS-managed compiled-shader cache on disk for future application runs.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:5:authored:edit --></ins> |
| `DRIVER_MANAGED_CACHE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:6:authored:edit -->Reports the presence of a cache managed by the driver.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:6:authored:edit --></ins> |
| `SHADER_CONTROL_CLEAR` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:7:modified:edit -->Reports support for [`CLEAR`](#id3d12device9-shadercachecontrol) alone without developer mode.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:7:modified:edit --></ins> |
| `SHADER_SESSION_DELETE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:8:authored:edit -->Reports support for deleting shader cache sessions.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:8:authored:edit --></ins> |
| `TRIM_WHEN_FULL` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:9:authored:edit -->Supports eviction when a disk-backed cache fills.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:9:authored:edit --></ins> |
| `RESERVE_MAXIMUM_SIZE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:10:authored:edit -->Supports reserving the maximum file size.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:10:authored:edit --></ins> |
| `STORE_OVERWRITE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:11:modified:edit -->Supports `OVERWRITE` in [`StoreValue1`](#id3d12shadercachesession1storevalue1).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:11:modified:edit --></ins> |
| `DELETE_BY_DESC` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:12:authored:edit -->Supports [`DeleteShaderCache`](#id3d12device16-deleteshadercache) by description.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:12:authored:edit --></ins> |
| `STORE_DO_NOT_EVICT` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:13:modified:edit -->Supports `DO_NOT_EVICT` in [`StoreValue1`](#id3d12shadercachesession1storevalue1).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:13:modified:edit --></ins> |
| `SESSION_INFO` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:14:modified:edit -->Supports [`GetSessionInfo`](#id3d12shadercachesession1getsessioninfo).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:14:modified:edit --></ins> |
| `TRIM_TO` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:15:modified:edit -->Supports [`TrimTo`](#id3d12shadercachesession1trimto).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:15:modified:edit --></ins> |
| `SESSION_DESC1` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:16:authored:edit -->Supports an application-specified disk cache directory.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:16:authored:edit --></ins> |

<a id="explicit-psdbs"></a>

### D3D12_FEATURE_DATA_EXPLICIT_PSDBS

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:5:authored:edit-18 -->Query: `D3D12_FEATURE_EXPLICIT_PSDBS` with
[`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).
Pass `sizeof(D3D12_FEATURE_DATA_EXPLICIT_PSDBS)` as `FeatureSupportDataSize`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:5:authored:edit-18 --></ins>

```cpp
typedef struct D3D12_FEATURE_DATA_EXPLICIT_PSDBS {
    BOOL ExplicitPsdbsSupported;
} D3D12_FEATURE_DATA_EXPLICIT_PSDBS;
```

#### Members

`ExplicitPsdbsSupported`

[out] `TRUE` if the driver supports Advanced Shader Delivery and the runtime supports explicit PSDBs. Returns `FALSE` on non-Win32 platforms.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:explicit-psdb:0:authored:identity -->To open a `FILE` or `REGISTERED` session or select any
non-null session for precompiled lookup, the application must also configure an
[application identity](state-object-databases-and-identity.md#id3d12applicationidentity-setapplicationidentity)
before creating the device. Automatic registration discovery and executable
name fallback do not supply this input.<!-- d3d12-review-inline:end:shader-delivery-and-caching:explicit-psdb:0:authored:identity --></ins>

<a id="cache-sessions"></a>

## Application-owned cache sessions

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:17:modified:edit -->Windows includes a component called D3DSCache, which is a DirectX Shader Cache.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:17:modified:edit --></ins> This component manages caches of key/value pairs which are:
* UWP friendly
* Integrated with disk cleanup and other OS policy
* Versioned
* <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:18:modified:edit -->Accessible to applications through cache sessions<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:18:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:19:modified:edit -->D3DSCache also serves these runtime and driver purposes:<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:19:modified:edit --></ins>
1. As an alternative to IHV-provided custom-built shader caches for driver shader compilations or other transient data
2. For D3D12 applications which provide DXBC shaders, but drivers want DXIL, D3D12 will perform this conversion and cache the result

<ins><!-- d3d12-review-inline:begin:shader-cache:session-background:1:modified:source-187e99be2a54f6cb-0-0 -->Application cache sessions<!-- d3d12-review-inline:end:shader-cache:session-background:1:modified:source-187e99be2a54f6cb-0-0 --></ins> enable applications to cache DXBC, DXIL, or other intermediate shader code representations, tied to some opaque key. For example, an app might have an input pre-compiled shader, combined with some set of constants, which map to a specialized variation of that shader. The first time the app sees a specific combination of (shader + constants), i.e. the key, they would perform the specialization and cache the result. The next time they see it, they can look it up from the cache.

<a id="d3d12-shader-cache-mode"></a>

### D3D12_SHADER_CACHE_MODE

```cpp
typedef enum D3D12_SHADER_CACHE_MODE
{
    D3D12_SHADER_CACHE_MODE_MEMORY,
    D3D12_SHADER_CACHE_MODE_DISK,
    D3D12_SHADER_CACHE_MODE_FILE,
    D3D12_SHADER_CACHE_MODE_REGISTERED,
} D3D12_SHADER_CACHE_MODE;
```

| Value | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_MODE_MEMORY` | There is no backing file for this cache. All stores are discarded when the <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:20:modified:edit -->last session for that underlying cache<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:20:modified:edit --></ins> is destroyed. |
| `D3D12_SHADER_CACHE_MODE_DISK` | The session is backed by files on disk, that will persist from run to run, unless cleared. |
| `D3D12_SHADER_CACHE_MODE_FILE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:21:authored:edit -->The application names a database file.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:21:authored:edit --></ins> |
| `D3D12_SHADER_CACHE_MODE_REGISTERED` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:22:authored:edit -->The runtime opens a registered component's database read-only for the current adapter family.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:22:authored:edit --></ins> |

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:23:modified:edit -->`DISK` caches can be cleared in one of these ways:<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:23:modified:edit --></ins>
1. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:1:modified:existing-removal -->Explicitly, by calling `SetDeleteOnDestroy()` on a writable session, and then releasing all corresponding sessions.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:1:modified:existing-removal --></ins>
2. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:24:modified:edit -->Explicitly, by calling [`ShaderCacheControl`](#id3d12device9-shadercachecontrol) with `D3D12_SHADER_CACHE_KIND_FLAG_APPLICATION_MANAGED` and `CLEAR`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:24:modified:edit --></ins>
3. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:25:modified:edit -->Implicitly, on a [version mismatch](#session-identity) when reopening a writable cache.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:25:modified:edit --></ins>
4. Externally, by the disk cleanup utility enumerating it and clearing it. This will not happen for caches created with the `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR` flag.
5. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:26:modified:edit -->Manually, by deleting the backing files for `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR` caches. The application must first release all corresponding sessions that can access those files.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:26:modified:edit --></ins> The application should not attempt to do this for caches stored outside of the working directory.
6. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:12:authored:removal -->Explicitly, by calling [`DeleteShaderCache`](#id3d12device16-deleteshadercache) with the cache description.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:12:authored:removal --></ins>

<a id="d3d12-shader-cache-flags"></a>

### D3D12_SHADER_CACHE_FLAGS

```cpp
typedef enum D3D12_SHADER_CACHE_FLAGS
{
    D3D12_SHADER_CACHE_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_FLAG_DRIVER_VERSIONED = 0x1,
    D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR = 0x2,
    D3D12_SHADER_CACHE_FLAG_RESERVE_MAXIMUM_SIZE = 0x4,
    D3D12_SHADER_CACHE_FLAG_TRIM_WHEN_FULL = 0x8,
    D3D12_SHADER_CACHE_FLAG_READ_ONLY = 0x10,
    D3D12_SHADER_CACHE_FLAG_OPEN_EXISTING_ONLY = 0x20,
} D3D12_SHADER_CACHE_FLAGS;
```

| Value | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_FLAG_NONE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:27:authored:edit -->No flags.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:27:authored:edit --></ins> |
| `D3D12_SHADER_CACHE_FLAG_DRIVER_VERSIONED` | The cache is implicitly versioned by the driver being used. Caches created this way are stored side-by-side for each adapter on which the application runs for multi-GPU systems. The `Version` field in the cache description is used as an additional constraint. |
| `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR` | By default, caches are stored in temporary storage, and can be cleared by disk cleanup. When this flag is used (not valid for UWP apps), the cache is instead stored in the current working directory. |
| `D3D12_SHADER_CACHE_FLAG_RESERVE_MAXIMUM_SIZE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:28:authored:edit -->Reserve space for the specified maximum file size.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:28:authored:edit --></ins> |
| `D3D12_SHADER_CACHE_FLAG_TRIM_WHEN_FULL` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:29:authored:edit -->Evict entries to make room when the cache fills.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:29:authored:edit --></ins> |
| `D3D12_SHADER_CACHE_FLAG_READ_ONLY` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:30:authored:edit -->Open an existing cache for reading only.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:30:authored:edit --></ins> |
| `D3D12_SHADER_CACHE_FLAG_OPEN_EXISTING_ONLY` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:31:authored:edit -->Do not create a missing cache.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:31:authored:edit --></ins> |

<a id="d3d12-shader-cache-session-desc"></a>

### D3D12_SHADER_CACHE_SESSION_DESC

```cpp
typedef struct D3D12_SHADER_CACHE_SESSION_DESC
{
    GUID Identifier;
    D3D12_SHADER_CACHE_MODE Mode;
    D3D12_SHADER_CACHE_FLAGS Flags;

    UINT MaximumInMemoryCacheSizeBytes;
    UINT MaximumInMemoryCacheEntries;

    UINT MaximumValueFileSizeBytes;

    UINT64 Version;
} D3D12_SHADER_CACHE_SESSION_DESC;
```

| Field | Description |
| --- | --- |
| `Identifier` | A unique identifier for this specific cache. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:32:modified:edit -->See [session identity](#session-identity) for sharing and reopening rules.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:32:modified:edit --></ins> |
| `Mode` | Determines what kind of cache to create/open. |
| `Flags` | Modifies behavior of the cache. |
| `MaximumInMemoryCacheSizeBytes` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:33:modified:edit -->In `MEMORY` mode, controls the byte size policy for the in-memory cache. It does not impose a separate temporary entry cache limit in `DISK` mode.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:33:modified:edit --></ins> |
| `MaximumInMemoryCacheEntries` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:34:modified:edit -->Legacy ABI field. The cache ignores it for capacity and eviction. `GetDesc` echoes this input field.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:34:modified:edit --></ins> |
| `MaximumValueFileSizeBytes` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:35:modified:edit -->In `DISK` mode, controls the byte size policy for the backing cache. It is not the `MEMORY` mode byte quota.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:35:modified:edit --></ins> |
| `Version` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:36:modified:edit -->Additional application [version constraint](#session-identity).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:36:modified:edit --></ins> |

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:requirements-20261218:0:modified:cache-fields -->`Identifier` must be a non-null, non-reserved GUID. `Mode` must be [memory or disk](#d3d12-shader-cache-mode). `Flags` must be `NONE` or a combination of the [shader cache flags](#d3d12-shader-cache-flags) `DRIVER_VERSIONED` and `USE_WORKING_DIR`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:requirements-20261218:0:modified:cache-fields --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:delivery-fixes:0:authored:identifier-test -->To test a non-null `Identifier` for reservation, call [`CreateShaderCacheSession`](#id3d12device9-createshadercachesession) with `Mode` set to `MEMORY`, `Flags` set to `NONE` and `ppvSession` set to null. With application-managed caching enabled, the method returns `E_INVALIDARG` for a reserved identifier and `S_FALSE` for a valid identifier. This test does not open the cache or check its version.<!-- d3d12-review-inline:end:shader-delivery-and-caching:delivery-fixes:0:authored:identifier-test --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:semantics-D3D12_SHADER_CACHE_SESSION_DESC:1 -->No fixed default limits are specified. The applicable cache policy can
reinterpret descriptor inputs, including zero-valued size fields, when it
resolves the session's configuration. A zero field does not promise a particular
fixed byte quota or unlimited storage. [GetDesc](#id3d12shadercachesession-getdesc)
reports the resolved descriptor.<!-- d3d12-review-inline:end:shader-cache:semantics-D3D12_SHADER_CACHE_SESSION_DESC:1 --></ins>

<a id="session-identity"></a>

### Session identity, limits and concurrency

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:0:authored:edit-11 -->The identifier and version rules below apply to `MEMORY` and `DISK`. For
`FILE` and `REGISTERED`, see [Database files and registered components](#psdb-files).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:0:authored:edit-11 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:41:modified:edit -->The executable that created the cache owns its namespace. Caches with
different identifiers are stored side-by-side. `DRIVER_VERSIONED` adds
adapter and driver identity. Sessions in one process with the same effective
cache identity share storage.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:41:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:42:modified:edit -->An additional session for a live cache does not update its descriptor.
Reopening the cache neither resizes it nor turns an existing memory cache into
a disk cache.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:42:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:43:modified:edit -->For both `MEMORY` and `DISK`, a `Version` mismatch while a corresponding
session is open causes creation to return `DXGI_ERROR_ALREADY_EXISTS`.
A disk session reopens an existing cache with the same effective identity
and `Version`. If no corresponding session is open and neither `READ_ONLY`
nor `OPEN_EXISTING_ONLY` is set, the runtime clears and re-creates the disk
cache on a version mismatch. Read-only opens cannot reset it.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:43:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:44:modified:edit -->In `MEMORY` mode, eviction follows the in-memory cache's byte size policy.
A store that cannot fit within the applicable byte size policy can return
`DXGI_ERROR_CACHE_FULL`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:44:modified:edit --></ins>

<a id="session-desc1"></a>

### D3D12_SHADER_CACHE_SESSION_DESC1

```cpp
typedef struct D3D12_SHADER_CACHE_SESSION_MEMORY_DESC
{
    GUID Identifier;
    D3D12_SHADER_CACHE_FLAGS Flags;
    UINT MaximumInMemoryCacheSizeBytes;
    UINT MaximumInMemoryCacheEntries;
    UINT64 Version;
} D3D12_SHADER_CACHE_SESSION_MEMORY_DESC;

typedef struct D3D12_SHADER_CACHE_SESSION_DISK_DESC
{
    GUID Identifier;
    D3D12_SHADER_CACHE_FLAGS Flags;
    LPCWSTR pDirectory;
    UINT MaximumInMemoryCacheSizeBytes;
    UINT MaximumInMemoryCacheEntries;
    UINT64 MaximumValueFileSizeBytes;
    UINT64 Version;
} D3D12_SHADER_CACHE_SESSION_DISK_DESC;
```

```cpp
typedef struct D3D12_SHADER_CACHE_SESSION_DESC1
{
    D3D12_SHADER_CACHE_MODE Mode;

    union
    {
        D3D12_SHADER_CACHE_SESSION_MEMORY_DESC Memory;
        D3D12_SHADER_CACHE_SESSION_DISK_DESC Disk;
        D3D12_SHADER_CACHE_SESSION_REGISTERED_DESC Registered;
        D3D12_SHADER_CACHE_SESSION_FILE_DESC File;
    };
} D3D12_SHADER_CACHE_SESSION_DESC1;
```

#### Members

`Mode`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:7:authored:edit-19 -->Selects the active [cache mode](#d3d12-shader-cache-mode) and union member.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:7:authored:edit-19 --></ins>

`Memory`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:45:modified:edit -->For `MEMORY`, use the identifier, in-memory limits, version and flags of
[D3D12_SHADER_CACHE_SESSION_DESC](#d3d12-shader-cache-session-desc).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:45:modified:edit --></ins>

`Disk`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:46:modified:edit -->For `DISK`, the same common fields apply. `MaximumValueFileSizeBytes` is
a 64-bit limit subject to the [file size bound](#cache-file-limits). A non-null `pDirectory` specifies the cache directory,
requires `SESSION_DESC1` support and excludes `USE_WORKING_DIR`.
The [disk flags](#d3d12-shader-cache-flags) also allow read-only access,
opening existing caches only, [trimming and reservation](#cache-file-options).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:46:modified:edit --></ins>

`Registered`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:10:authored:edit-19 -->For `REGISTERED`, supply a [component name](#psdb-files).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:10:authored:edit-19 --></ins>

`File`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:11:authored:edit-19 -->For `FILE`, supply a [file description](#psdb-files).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:11:authored:edit-19 --></ins>

<a id="psdb-files"></a>

### Database files and registered components

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:47:modified:edit -->A `FILE` session opens an application-specified path. For `REGISTERED`, the runtime resolves the path from a registered component name.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:47:modified:edit --></ins>

```cpp
typedef enum D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAGS
{
    D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAG_NONE = 0x0,
} D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAGS;

typedef struct D3D12_SHADER_CACHE_SESSION_REGISTERED_DESC
{
    LPCWSTR pComponentName;
    D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAGS Flags;
} D3D12_SHADER_CACHE_SESSION_REGISTERED_DESC;

typedef struct D3D12_CACHE_FILE_DESC
{
    D3D12_CACHE_VALUE_TYPE_FLAGS Types;
    UINT64 MaximumSizeBytes;
    LPCWSTR pPath;
} D3D12_CACHE_FILE_DESC;

typedef enum D3D12_SHADER_CACHE_SESSION_FILE_FLAGS
{
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_READ_ONLY = 0x1,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_TRIM_WHEN_FULL = 0x2,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_RESERVE_MAXIMUM_SIZE = 0x4,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_OPEN_EXISTING_ONLY = 0x8,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_ALLOW_CACHE_RESET = 0x10,
} D3D12_SHADER_CACHE_SESSION_FILE_FLAGS;

typedef struct D3D12_SHADER_CACHE_SESSION_FILE_DESC
{
    const D3D12_CACHE_FILE_DESC * pDescs;
    UINT NumDescs;
    D3D12_SHADER_CACHE_SESSION_FILE_FLAGS Flags;
} D3D12_SHADER_CACHE_SESSION_FILE_DESC;
```

#### Members

##### D3D12_SHADER_CACHE_SESSION_REGISTERED_DESC

`pComponentName`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:12:authored:edit-20 -->Supply a non-null name for a component registered for this application.
The runtime resolves the component's [precompiled cache path](shader-cache-registration.md#id3dshadercachecomponent-getprecompiledcachepath)
for the current adapter family. The name `default` is reserved for
[automatic discovery](runtime-cache-discovery.md#default-discovery).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:12:authored:edit-20 --></ins>

<a id="registered-component-flags"></a>

`Flags`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:13:authored:edit-20 -->Must be `D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAG_NONE`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:13:authored:edit-20 --></ins>

<a id="file-description-array"></a>

##### D3D12_SHADER_CACHE_SESSION_FILE_DESC

`pDescs`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:48:modified:edit -->The application must supply a non-null pointer to `NumDescs` [file descriptions](#d3d12_cache_file_desc).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:48:modified:edit --></ins>

`NumDescs`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:15:authored:edit-20 -->Must be 1.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:15:authored:edit-20 --></ins>

<a id="cache-file-options"></a>
<a id="file-flags"></a>

`Flags`

Controls database access, creation, and storage behavior.

Flag names in the following table omit the `D3D12_SHADER_CACHE_SESSION_FILE_FLAG_` prefix.

| Flag | Meaning |
| --- | --- |
| `NONE` | Open or create the database for read-write access. |
| `READ_ONLY` | Open an existing database for read-only access. Store operations do not modify the database. If the database is missing, `CreateShaderCacheSession1` returns `DXGI_ERROR_NOT_FOUND`. |
| `TRIM_WHEN_FULL` | Automatically evict entries to make room when the database reaches its effective maximum size. This flag does not require a non-zero `D3D12_CACHE_FILE_DESC::MaximumSizeBytes`. |
| `RESERVE_MAXIMUM_SIZE` | Reserve storage for the maximum size specified by `D3D12_CACHE_FILE_DESC::MaximumSizeBytes`. Requires a non-zero maximum size and `D3D12_SHADER_CACHE_SUPPORT_RESERVE_MAXIMUM_SIZE` in `D3D12_FEATURE_DATA_SHADER_CACHE::SupportFlags`. |
| `OPEN_EXISTING_ONLY` | Open an existing database without creating a missing file. If the database is missing, `CreateShaderCacheSession1` returns `DXGI_ERROR_NOT_FOUND`. This flag does not make the session read-only. |
| `ALLOW_CACHE_RESET` | Allow an incompatible existing database to be cleared and recreated. Without this flag, an incompatible database causes session creation to fail with `DXGI_ERROR_CACHE_CORRUPT`. See [Compatibility](#compatibility). |

Unknown flag values are invalid. `READ_ONLY` cannot be combined with `TRIM_WHEN_FULL`, `RESERVE_MAXIMUM_SIZE`, or `ALLOW_CACHE_RESET`.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:explicit-psdb:1:authored:disk -->For both `DISK` and `FILE`, trimming and reservation require their corresponding [support bits](#cache-support) and writable access. Reservation also requires a nonzero size limit.<!-- d3d12-review-inline:end:shader-delivery-and-caching:explicit-psdb:1:authored:disk --></ins>

##### D3D12_CACHE_FILE_DESC

[`Types`](#typed-cache-entries)

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:16:authored:edit-20 -->Must be `D3D12_CACHE_VALUE_TYPE_FLAGS_OBJECT_CODE | D3D12_CACHE_VALUE_TYPE_FLAGS_METADATA`.
Both kinds reside in the same file.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:16:authored:edit-20 --></ins>

<a id="cache-file-limits"></a>

`MaximumSizeBytes`

The maximum database size requested, in bytes. Zero does not impose a new size limit. If the database has a persisted size limit, opening it preserves that limit unless a larger value is requested. Zero or a smaller value does not reduce it.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:explicit-psdb:2:authored:limit -->Both this field and `Disk.MaximumValueFileSizeBytes` have an upper bound of `1073741823 * 4096` bytes. To lower the maximum on a writable cache, use [`TrimTo`](#id3d12shadercachesession1trimto) with a nonzero size and `D3D12_SHADER_CACHE_TRIM_FLAG_NONE`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:explicit-psdb:2:authored:limit --></ins>

`pPath`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:49:modified:edit -->The application must supply a non-null path. It must not name the file registered for `default` for this adapter family.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:49:modified:edit --></ins>

<a id="compatibility"></a>

#### Compatibility

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:19:authored:edit-20 -->Read-only opens use the [read-only compatibility checks](runtime-cache-discovery.md#compatibility).
For a read-only `FILE` or `REGISTERED` session, missing or incompatible
identity metadata causes the open to fail with `DXGI_ERROR_CACHE_CORRUPT`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:19:authored:edit-20 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:50:modified:edit -->A writable `FILE` session requires an exact adapter family match and the
driver's maximum ABI version. The application name (compared without regard
to case) and full application profile version must both match the same
resolved or registered identity.
For existing incompatible identity metadata, the open fails with
`DXGI_ERROR_CACHE_CORRUPT` unless `ALLOW_CACHE_RESET` permits the runtime to
clear and initialize the file. Missing identity metadata can cause a writable
file to be cleared and initialized even without that flag.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:50:modified:edit --></ins>

<a id="id3d12device9-createshadercachesession"></a>

### ID3D12Device9::CreateShaderCacheSession

#### Declaration

```cpp
HRESULT CreateShaderCacheSession(const D3D12_SHADER_CACHE_SESSION_DESC* pDesc, REFIID riid, void** ppvSession);
```

#### Behavior

Creates an object that grants access to a shader cache, potentially opening an existing cache or creating a new one.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:1:authored:edit-13 -->For modes and flags outside the [legacy description](#d3d12-shader-cache-session-desc),
use [CreateShaderCacheSession1](#create-session1).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:1:authored:edit-13 --></ins>

#### Parameters

`pDesc`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:requirements-20261218:0:modified:description -->[in] A required pointer to the [shader cache session description](#d3d12-shader-cache-session-desc). The application need not retain the description after the call.<!-- d3d12-review-inline:end:shader-delivery-and-caching:requirements-20261218:0:modified:description --></ins>

`riid`

[in] The globally unique identifier (`GUID`) for the shader cache session interface.

`ppvSession`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:requirements-20261218:0:modified:session-output -->[out, optional] On successful creation, receives a pointer to the [`ID3D12ShaderCacheSession`](#cache-sessions) interface that owns the session. If descriptor validation fails, the method may leave the output unchanged.<!-- d3d12-review-inline:end:shader-delivery-and-caching:requirements-20261218:0:modified:session-output --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:requirements-20261218:0:modified:cache-results -->The method returns `S_OK` when it opens a session. If `ppvSession` is null, the method validates the description and returns `S_FALSE` on success without opening a session. This check stops before querying `riid` and does not test disk access, version compatibility or allocation.<!-- d3d12-review-inline:end:shader-delivery-and-caching:requirements-20261218:0:modified:cache-results --></ins>

<!-- d3d12-review-context:begin:shader-delivery-and-caching:requirements-20261218:0:modified:cache-errors -->
- `E_INVALIDARG`: The identifier is null or reserved, the mode is invalid or the flags contain undefined bits.
- `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`: Application-managed caching is disabled.
- `DXGI_ERROR_ALREADY_EXISTS`: An existing cache with this [identifier](#d3d12-shader-cache-session-desc) has an incompatible version while sessions remain open.

Other failures follow the [D3D12 return code contract](devices-and-capabilities.md#api-result-codes).
<!-- d3d12-review-context:end:shader-delivery-and-caching:requirements-20261218:0:modified:cache-errors -->

<a id="create-session1"></a>

### ID3D12Device16::CreateShaderCacheSession1

#### Declaration

```cpp
HRESULT CreateShaderCacheSession1(
    const D3D12_SHADER_CACHE_SESSION_DESC1* pDesc,
    REFIID riid,
    void** ppvSession
);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:51:modified:edit -->Opens or creates a cache session. `FILE` and `REGISTERED` require
[explicit PSDB support and application identity](#explicit-psdbs).
Opening a session does not [select it for object creation](runtime-cache-discovery.md#psdb-selection).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:51:modified:edit --></ins>

#### Parameters

`pDesc`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:22:authored:edit-21 -->[in] The required [session description](#session-desc1).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:22:authored:edit-21 --></ins>

`riid`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:23:authored:edit-21 -->The requested interface identifier, such as `IID_ID3D12ShaderCacheSession1`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:23:authored:edit-21 --></ins>

`ppvSession`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:24:authored:edit-21 -->[out, optional] Receives the requested interface reference on success. Pass null to validate without opening a session.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:24:authored:edit-21 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:25:authored:edit-21 -->The method returns `S_OK` on creation or `S_FALSE` after successful
validation with a null output pointer. Validation includes resolving a
registered path and checking for a file when `FILE` requires an existing
file. Only an actual open checks the database contents.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:25:authored:edit-21 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:26:authored:edit-21 -->Invalid descriptions, missing required identity and unsupported explicit
PSDB use return `E_INVALIDARG`. A disabled cache kind returns
`DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`. An unresolved registration or missing
required file can return `DXGI_ERROR_NOT_FOUND`. Cache open and interface
errors propagate.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:26:authored:edit-21 --></ins>

<a id="id3d12shadercachesession-getdesc"></a>

### ID3D12ShaderCacheSession::GetDesc

#### Declaration

```cpp
D3D12_SHADER_CACHE_SESSION_DESC GetDesc();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:72:modified:edit -->Retrieves the resolved [session description](#d3d12-shader-cache-session-desc).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:72:modified:edit --></ins>

#### Return values

<a id="descriptor-reflection"></a>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:73:modified:edit -->The byte size fields report the limits resolved at creation, which can differ
from the requested values. When a resolved byte size exceeds the range of the
legacy `UINT` field, `GetDesc` returns `UINT_MAX` for that field. This
saturation does not limit the effective policy to that value.
`MaximumInMemoryCacheEntries` echoes the supplied value for ABI compatibility.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:73:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:2:authored:edit-14 -->For `FILE` and `REGISTERED`, `GetDesc` reports the original mode, `GUID_NULL`
as the identifier, `DRIVER_VERSIONED` as the flags and zero for the version
and entry count limit. The legacy description contains neither the file path
nor the component name.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:2:authored:edit-14 --></ins>

<a id="id3d12shadercachesession-findvalue"></a>

### ID3D12ShaderCacheSession::FindValue

#### Declaration

```cpp
HRESULT FindValue(const void* pKey, UINT KeySize, void* pValue, UINT* pValueSize);
```

#### Behavior

Looks up an entry in the cache whose key exactly matches the provided key.

<a id="buffer-and-lookup-contract"></a>

#### Parameters

`pKey`

[in] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:53:modified:edit -->A non-null pointer to the caller-owned key.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:53:modified:edit --></ins>

`KeySize`

[in] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:54:modified:edit -->The size of the key in bytes. It must be nonzero.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:54:modified:edit --></ins>

`pValue`

[out, optional] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:55:modified:edit -->A caller-owned buffer that receives the complete value. Pass null to query the required size. A successful size query returns `S_OK`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:55:modified:edit --></ins>

`pValueSize`

[in, out] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:56:modified:edit -->A non-null pointer to the value size in bytes. The application must initialize
`*pValueSize` before the call. With non-null `pValue`, the input size is the
writable capacity. On a hit, the method writes the required size to `*pValueSize`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:56:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:57:modified:edit -->A successful size query does not pin the entry. Deletion or clearing can invalidate it before the subsequent lookup.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:57:modified:edit --></ins>

#### Return values

If the function succeeds, it returns `S_OK`. Otherwise, it returns an [`HRESULT` error code](devices-and-capabilities.md#api-result-codes).

|Return value|Description|
| --- | --- |
| `DXGI_ERROR_CACHE_HASH_COLLISION` | There's an entry with the same hash as the provided key, but the key doesn't exactly match. |
| `DXGI_ERROR_NOT_FOUND` | The entry isn't present. |
| `E_INVALIDARG` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:58:modified:edit -->`pKey` or `pValueSize` is null, or `KeySize` is zero.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:58:modified:edit --></ins> |
| `DXGI_ERROR_MORE_DATA` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:59:modified:edit -->The buffer is too small. The method reports the required size without copying the value.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:59:modified:edit --></ins> |
| `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:60:modified:edit -->Caching is disabled.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:60:modified:edit --></ins> |

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:61:modified:edit -->If the lookup fails before a value is obtained, the application must not
interpret `*pValueSize` or the output buffer contents as returned cache data.
The method does not necessarily zero them. Allocation or corrupt-cache failures can also occur.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:61:modified:edit --></ins>

<a id="id3d12shadercachesession-storevalue"></a>

### ID3D12ShaderCacheSession::StoreValue

#### Declaration

```cpp
HRESULT StoreValue(const void* pKey, UINT KeySize, const void* pValue, UINT ValueSize);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:62:modified:edit -->Adds an entry to a writable cache session.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:62:modified:edit --></ins>

<a id="buffer-ownership-and-bounds"></a>

#### Parameters

`pKey`

[in] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:63:modified:edit -->A non-null pointer to the key of the entry to add.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:63:modified:edit --></ins>

`KeySize`

[in] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:64:modified:edit -->The size of the key in bytes. It must be nonzero.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:64:modified:edit --></ins>

`pValue`

[in] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:65:modified:edit -->A non-null pointer to the entry to add.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:65:modified:edit --></ins>

`ValueSize`

[in] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:66:modified:edit -->The size of the entry in bytes. It must be nonzero.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:66:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:67:modified:edit -->Cache storage and metadata limits may reject an entry before either size reaches
`UINT_MAX`.
The cache consumes the key and value bytes during the call. The application may
reuse its input buffers after the call returns. Stores do not replace an existing key's value.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:67:modified:edit --></ins>

#### Return values

If the function succeeds, it returns `S_OK`. Otherwise, it returns an [`HRESULT` error code](devices-and-capabilities.md#api-result-codes).

|Return value|Description|
| --- | --- |
| `DXGI_ERROR_ALREADY_EXISTS` | There's an entry with the same key. |
| `DXGI_ERROR_CACHE_HASH_COLLISION` | There's an entry with the same hash as the provided key, but the key doesn't match. |
| `DXGI_ERROR_CACHE_FULL` | Adding this entry would cause the cache to become larger than its maximum size. |
| `E_INVALIDARG` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:68:modified:edit -->`pKey` or `pValue` is null, or `KeySize` or `ValueSize` is zero.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:68:modified:edit --></ins> |
| `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:69:modified:edit -->Caching is disabled.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:69:modified:edit --></ins> |
| `E_OUTOFMEMORY` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:70:modified:edit -->Allocation can fail with this code.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:70:modified:edit --></ins> |

### ID3D12ShaderCacheSession1

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:30:authored:edit-23 -->`ID3D12ShaderCacheSession1` extends `ID3D12ShaderCacheSession` with typed
access, statistics and trimming. The application can use the interface
returned by [CreateShaderCacheSession1](#create-session1) as a
[PSDB subobject](#psdb-subobject) or the
[device default](runtime-cache-discovery.md#set-default-psdb).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:30:authored:edit-23 --></ins>

<a id="typed-cache-entries"></a>

#### Typed cache entries, trimming and session statistics

```cpp
typedef enum D3D12_CACHE_VALUE_TYPE
{
    D3D12_CACHE_VALUE_TYPE_OBJECT_CODE       = 0,
    D3D12_CACHE_VALUE_TYPE_METADATA          = 1,
    D3D12_CACHE_VALUE_TYPE_DEBUG_PDB         = 2,
    D3D12_CACHE_VALUE_TYPE_PERFORMANCE_DATA  = 3,

} D3D12_CACHE_VALUE_TYPE;

typedef enum D3D12_CACHE_VALUE_TYPE_FLAGS
{
    D3D12_CACHE_VALUE_TYPE_FLAGS_NONE                = 0x00000000,
    D3D12_CACHE_VALUE_TYPE_FLAGS_OBJECT_CODE         = (1 << D3D12_CACHE_VALUE_TYPE_OBJECT_CODE),
    D3D12_CACHE_VALUE_TYPE_FLAGS_METADATA            = (1 << D3D12_CACHE_VALUE_TYPE_METADATA),
    D3D12_CACHE_VALUE_TYPE_FLAGS_DEBUG_PDB           = (1 << D3D12_CACHE_VALUE_TYPE_DEBUG_PDB),
    D3D12_CACHE_VALUE_TYPE_FLAGS_PERFORMANCE_DATA    = (1 << D3D12_CACHE_VALUE_TYPE_PERFORMANCE_DATA),
} D3D12_CACHE_VALUE_TYPE_FLAGS;

typedef struct D3D12_CACHE_VALUE_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_CACHE_VALUE_KEY;

typedef struct D3D12_CACHE_VALUE
{
    void* pValue;
    UINT ValueSize;
} D3D12_CACHE_VALUE;

typedef struct D3D12_CACHE_TYPED_VALUE
{
    D3D12_CACHE_VALUE_TYPE  Type;
    D3D12_CACHE_VALUE       Value;
} D3D12_CACHE_TYPED_VALUE;

typedef struct D3D12_CACHE_CONST_VALUE
{
    const void* pValue;
    SIZE_T ValueSize;
} D3D12_CACHE_CONST_VALUE;

typedef struct D3D12_CACHE_TYPED_CONST_VALUE
{
    D3D12_CACHE_VALUE_TYPE  Type;
    D3D12_CACHE_CONST_VALUE Value;
} D3D12_CACHE_TYPED_CONST_VALUE;
```

```cpp
typedef void* (__stdcall* D3D12CacheSessionAllocationFunc) (
    SIZE_T SizeInBytes,
    void* pContext
    );
```

```cpp
typedef enum D3D12_SHADER_CACHE_STORE_FLAGS
{
    D3D12_SHADER_CACHE_STORE_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_STORE_FLAG_OVERWRITE = 0x1,
    D3D12_SHADER_CACHE_STORE_FLAG_DO_NOT_EVICT = 0x2,
} D3D12_SHADER_CACHE_STORE_FLAGS;

typedef enum D3D12_SHADER_CACHE_TRIM_FLAGS
{
    D3D12_SHADER_CACHE_TRIM_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_TRIM_FLAG_KEEP_MAXIMUM_SIZE = 0x1,
} D3D12_SHADER_CACHE_TRIM_FLAGS;

typedef struct D3D12_SHADER_CACHE_SESSION_INFO
{
    UINT64 CurrentSizeBytes;
    UINT64 MaximumSizeBytes;
    UINT64 ReservedSizeBytes;
    UINT EntryCount;
    UINT64 LifetimeEvictedEntryCount;
} D3D12_SHADER_CACHE_SESSION_INFO;
```

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:31:authored:edit-23 -->Each key comprises `KeySize` bytes starting at `pKey`. The pointer must be
non-null and the size nonzero. Each typed value associates one `Type` with
`Value`. Application sessions accept `OBJECT_CODE` and `METADATA`. The
application must not repeat a type in one call. `ValueSize` counts bytes
at `pValue`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:31:authored:edit-23 --></ins>

<a id="typed-cache-lookup"></a>

### ID3D12ShaderCacheSession1::FindValue1

#### Declaration

```cpp
HRESULT FindValue1(
    const D3D12_CACHE_VALUE_KEY* pValueKey,
    D3D12_CACHE_TYPED_VALUE* pTypedValues,
    UINT NumTypedValues,
    D3D12CacheSessionAllocationFunc pCallbackFunc,
    void* pContext
);
```

#### Behavior

`FindValue1` looks up the requested types for a key. Requesting `D3D12_CACHE_VALUE_TYPE_OBJECT_CODE` retrieves the same value as [`ID3D12ShaderCacheSession::FindValue`](#id3d12shadercachesession-findvalue).

Unlike `ID3D12ShaderCacheSession::FindValue`, `FindValue1` does not produce a debug layer message when the key is not found.

#### Parameters

`pValueKey`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:33:authored:edit-24 -->[in] The key to look up.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:33:authored:edit-24 --></ins>

`pTypedValues`

[in, out] An array of `NumTypedValues` [D3D12_CACHE_TYPED_VALUE](#typed-cache-entries) entries. Each entry specifies a type to look up and receives the size or contents of the corresponding value.

On input, `ValueSize` specifies the size in bytes of the buffer pointed to by `pValue`. Use zero when querying size or using the allocation callback. For each value found:

- If `ValueSize` is nonzero, `pValue` must point to a buffer of that size. The method writes the required size to `ValueSize`. If the buffer is large enough, the method copies the value into it. Otherwise, the method returns `DXGI_ERROR_MORE_DATA` without copying that value.
- To perform a size check, use a null `pValue` with a zero `ValueSize` for the types to query and a null `pCallbackFunc`. `ValueSize` is nonzero for a cached value type.
- If `ValueSize` is zero, `pCallbackFunc` is non-null and `pValue` is null, the method calls `pCallbackFunc` to allocate a buffer and copies the value into it. The method writes the allocated buffer pointer to `pValue` and the actual size to `ValueSize`.

`NumTypedValues`

To check if a key exists without retrieving any values, pass `NumTypedValues` as 0 with `pTypedValues` set to null.

`pCallbackFunc`

[in, optional] Allocation callback for retrieved values. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:explicit-psdb:3:authored:allocator -->The method passes the size in bytes of each value requiring allocation and `pContext` to the callback. If the callback returns null, the method returns `E_OUTOFMEMORY`. The application must release any buffers returned by its allocator, even when the call fails. For example, the first allocation may succeed and a subsequent allocation may fail.<!-- d3d12-review-inline:end:shader-delivery-and-caching:explicit-psdb:3:authored:allocator --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:37:authored:edit-24 -->[in, out, optional] Context passed to the allocator.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:37:authored:edit-24 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:explicit-psdb:4:authored:results -->For a key-only probe, the method returns `S_OK` for a hit or `DXGI_ERROR_NOT_FOUND` for a miss. For a nonempty request, the method looks up only the requested types. It returns `DXGI_ERROR_NOT_FOUND` if none are found. If at least one is found and retrieval succeeds, the method returns `S_OK` and sets `ValueSize` to zero for each missing type. A failure to retrieve one value can leave other values in the array populated.<!-- d3d12-review-inline:end:shader-delivery-and-caching:explicit-psdb:4:authored:results --></ins>

`MEMORY`, `DISK`, `FILE`, and `REGISTERED` sessions accept `D3D12_CACHE_VALUE_TYPE_OBJECT_CODE` and `D3D12_CACHE_VALUE_TYPE_METADATA`. Requesting `D3D12_CACHE_VALUE_TYPE_DEBUG_PDB`, `D3D12_CACHE_VALUE_TYPE_PERFORMANCE_DATA`, an unknown type, or a duplicate type in the same call returns `E_INVALIDARG`.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:explicit-psdb:5:authored:lookup-errors -->Invalid keys or arrays return `E_INVALIDARG`. An unavailable session returns `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`. Cache errors can propagate.<!-- d3d12-review-inline:end:shader-delivery-and-caching:explicit-psdb:5:authored:lookup-errors --></ins>

### ID3D12ShaderCacheSession1::StoreValue1

#### Declaration

```cpp
HRESULT StoreValue1(
    const D3D12_CACHE_VALUE_KEY* pValueKey,
    const D3D12_CACHE_TYPED_CONST_VALUE* pTypedValues,
    UINT NumTypedValues,
    D3D12_SHADER_CACHE_STORE_FLAGS Flags
);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:39:authored:edit-25 -->Stores typed values under a key in a writable session.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:39:authored:edit-25 --></ins>

#### Parameters

`pValueKey`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:40:authored:edit-25 -->[in] The key to store.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:40:authored:edit-25 --></ins>

`pTypedValues`

[in] A required array of typed input values. Each value must have a non-zero size. Only one value per type may be stored at a time. The supported value types are the same as for [FindValue1](#id3d12shadercachesession1findvalue1).

`NumTypedValues`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:42:authored:edit-25 -->The nonzero number of values.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:42:authored:edit-25 --></ins>

`Flags`

| Flag | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_STORE_FLAG_NONE` | Store new values without replacing existing values for the same key and type. |
| `D3D12_SHADER_CACHE_STORE_FLAG_OVERWRITE` | Replace existing values for the supplied key and value types. Values of types not supplied by the call are unchanged. |
| `D3D12_SHADER_CACHE_STORE_FLAG_DO_NOT_EVICT` | Exclude the entry from automatic eviction. |

Check [`D3D12_FEATURE_DATA_SHADER_CACHE::SupportFlags`](#cache-support) for `D3D12_SHADER_CACHE_SUPPORT_STORE_OVERWRITE` and `D3D12_SHADER_CACHE_SUPPORT_STORE_DO_NOT_EVICT` before relying on the corresponding flag's behavior. If `D3D12_SHADER_CACHE_SUPPORT_STORE_OVERWRITE` is not reported, `OVERWRITE` is ignored and the call performs an ordinary store. `DO_NOT_EVICT` is ignored when the shader cache implementation does not support it.

#### Return values

Unless `D3D12_SHADER_CACHE_STORE_FLAG_OVERWRITE` is specified and supported, this API returns `DXGI_ERROR_ALREADY_EXISTS` if a value with the supplied key and one of the supplied types already exists.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:explicit-psdb:6:authored:store-errors -->The method returns `S_OK` on success. Invalid keys, a null array, a zero count, invalid or duplicate types and unknown flags return `E_INVALIDARG`. Space and allocation failures can return
`DXGI_ERROR_CACHE_FULL` and `E_OUTOFMEMORY`, respectively. An unavailable
session returns `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:explicit-psdb:6:authored:store-errors --></ins>

### ID3D12ShaderCacheSession1::GetSessionInfo

#### Declaration

```cpp
HRESULT GetSessionInfo(D3D12_SHADER_CACHE_SESSION_INFO* pInfo);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:45:authored:edit-26 -->Reports cache storage usage and eviction statistics.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:45:authored:edit-26 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:architecture:1:authored:creation-counters -->For cache hits, see
[pipeline state and state object creation statistics](runtime-cache-discovery.md#device-state-object-statistics).<!-- d3d12-review-inline:end:shader-delivery-and-caching:architecture:1:authored:creation-counters --></ins>

#### Parameters

`pInfo`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:74:modified:edit -->[out] Receives the session statistics. `MaximumSizeBytes` is the in-memory limit for `MEMORY` and the file size limit for a disk-backed cache.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:74:modified:edit --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:47:authored:edit-26 -->The method returns `S_OK` on success or `DXGI_ERROR_UNSUPPORTED` without `SESSION_INFO` support. Cache errors can propagate.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:47:authored:edit-26 --></ins>

### ID3D12ShaderCacheSession1::TrimTo

#### Declaration

```cpp
HRESULT TrimTo(UINT64 SizeBytes, D3D12_SHADER_CACHE_TRIM_FLAGS Flags);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:48:authored:edit-27 -->Trims a writable cache to a byte limit.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:48:authored:edit-27 --></ins>

#### Parameters

`SizeBytes`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:49:authored:edit-27 -->The requested size. Zero requests compaction without changing the maximum.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:49:authored:edit-27 --></ins>

`Flags`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:50:authored:edit-27 -->With `NONE`, a nonzero size sets the maximum. `KEEP_MAXIMUM_SIZE` preserves the existing maximum.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:50:authored:edit-27 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:51:authored:edit-27 -->The method returns `S_OK` on success, `DXGI_ERROR_UNSUPPORTED` without
`TRIM_TO` support, `E_INVALIDARG` for unknown flags or a read-only session,
or `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` for a disabled cache kind.
Cache errors can propagate.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:51:authored:edit-27 --></ins>

<a id="id3d12shadercachesession-setdeleteondestroy"></a>

### ID3D12ShaderCacheSession::SetDeleteOnDestroy

#### Declaration

```cpp
void SetDeleteOnDestroy();
```

<a id="shared-lifetime"></a>

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:71:modified:edit -->The method has no effect on a read-only session. For a writable session, the runtime clears the underlying cache when all corresponding session objects have been destroyed.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:71:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-SetDeleteOnDestroy-description:2 -->See [`D3D12_SHADER_CACHE_MODE`](#d3d12-shader-cache-mode) for other ways to clear `DISK` caches.<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-SetDeleteOnDestroy-description:2 --></ins>

<a id="id3d12device16-deleteshadercache"></a>

### ID3D12Device16::DeleteShaderCache

#### Declaration

```cpp
HRESULT DeleteShaderCache(const D3D12_SHADER_CACHE_SESSION_DESC1* pDesc);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:0:authored:delete -->The method deletes a cache file without opening a session. The runtime locates the file
as it would for [`CreateShaderCacheSession1`](#create-session1).
To request deletion when the last session is destroyed, use
[`SetDeleteOnDestroy`](#id3d12shadercachesession-setdeleteondestroy).<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:0:authored:delete --></ins>

#### Parameters

[`pDesc`](#session-desc1)

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:52:modified:edit -->[in] A non-null description of a `DISK` or `FILE` cache. The application
must not set `D3D12_SHADER_CACHE_FLAG_READ_ONLY` in `Disk.Flags` or
`D3D12_SHADER_CACHE_SESSION_FILE_FLAG_READ_ONLY` in `File.Flags`.
For `FILE`, the application must set `NumDescs` to 1 and supply a non-null
`pDescs` pointing to a description with a non-null `pPath`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:52:modified:edit --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:2:authored:validation -->The method returns `E_INVALIDARG` if `pDesc` is null or `Mode` is neither
`D3D12_SHADER_CACHE_MODE_DISK` nor `D3D12_SHADER_CACHE_MODE_FILE`.
It then checks for [`DELETE_BY_DESC` support](#cache-support) and returns
`DXGI_ERROR_UNSUPPORTED` if it is absent. On a supporting device, the
method returns `E_INVALIDARG` for a read-only description or, in `FILE`
mode, if `NumDescs` is not 1 or `pDescs` or `pPath` is null.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:2:authored:validation --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:3:authored:results -->The method returns `S_OK` on deletion or `DXGI_ERROR_NOT_FOUND` if the
file or its path is missing. It returns `DXGI_ERROR_ACCESS_DENIED` if
a matching session is open in this process or if file access or sharing
restrictions prevent deletion. Other errors locating or deleting the file
propagate as `HRESULT` values.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:3:authored:results --></ins>

<a id="psdb-subobject"></a>

### D3D12_SHADER_CACHE_SESSION_SUBOBJECT_DESC

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:27:authored:edit-22 -->The [pipeline state stream](pipeline-state.md#stream-tags) and
[state object](state-objects.md#createstateobject) `PSDB` subobjects
select one session for the entire creation operation.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:27:authored:edit-22 --></ins>

```cpp
typedef enum D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAGS
{
    D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_CREATE_ONLY = 0x1,
} D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAGS;

typedef struct D3D12_SHADER_CACHE_SESSION_SUBOBJECT_DESC
{
    ID3D12ShaderCacheSession1* pSession;
    D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAGS Flags;
} D3D12_SHADER_CACHE_SESSION_SUBOBJECT_DESC;
```

#### Members

`pSession`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:28:authored:edit-22 -->An `ID3D12ShaderCacheSession1` for precompiled lookup. Any of the four
session modes can supply it. A non-null pointer requires
[explicit PSDB support and application identity](#explicit-psdbs).
Omitting the subobject or specifying null with `NONE` follows
[device selection](runtime-cache-discovery.md#psdb-selection).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:28:authored:edit-22 --></ins>

`Flags`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:29:authored:edit-22 -->Use `NONE` for a null session. For a non-null session, `NONE` retains
the session for later object lookups. `CREATE_ONLY` limits its use to
creation. Other bits are invalid. Invalid session and flag combinations
cause creation to fail with `E_INVALIDARG`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:29:authored:edit-22 --></ins>

## Cache control

<a id="d3d12-shader-cache-kind-flags"></a>

### D3D12_SHADER_CACHE_KIND_FLAGS

```cpp
typedef enum D3D12_SHADER_CACHE_KIND_FLAGS
{
    D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CACHE_FOR_DRIVER = 0x1,
    D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CONVERSIONS = 0x2,
    D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_DRIVER_MANAGED = 0x4,
    D3D12_SHADER_CACHE_KIND_FLAG_APPLICATION_MANAGED = 0x8,
    D3D12_SHADER_CACHE_KIND_FLAG_PSDB = 0x10,
} D3D12_SHADER_CACHE_KIND_FLAGS;
```

| Value | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CACHE_FOR_DRIVER` | Refers to the cache which is managed by D3D12 to store driver compilations of application shaders. |
| `D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CONVERSIONS` | Refers to the cache which is used to store D3D12's conversions of one shader type to another (e.g. DXBC shaders to DXIL shaders). |
| `D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_DRIVER_MANAGED` | Refers to the cache which is managed by the driver. Operations for this cache are hints. |
| `D3D12_SHADER_CACHE_KIND_FLAG_APPLICATION_MANAGED` | Refers to all shader cache sessions created by the `CreateShaderCacheSession` API. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:37:modified:edit -->It also covers `FILE`, `DISK` and `MEMORY` sessions created by `CreateShaderCacheSession1`, including when selected for precompiled lookup. See [clearing scope](#cache-control-scope).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:37:modified:edit --></ins> |
| `D3D12_SHADER_CACHE_KIND_FLAG_PSDB` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:38:modified:edit -->Controls the automatically opened precompiled shader database (PSDB) and `REGISTERED` sessions.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:38:modified:edit --></ins> |

Any one of these caches may or may not exist.

<a id="d3d12-shader-cache-control-flags"></a>

### D3D12_SHADER_CACHE_CONTROL_FLAGS

```cpp
typedef enum D3D12_SHADER_CACHE_CONTROL_FLAGS
{
    D3D12_SHADER_CACHE_CONTROL_FLAG_DISABLE = 0x1,
    D3D12_SHADER_CACHE_CONTROL_FLAG_ENABLE = 0x2,
    D3D12_SHADER_CACHE_CONTROL_FLAG_CLEAR = 0x4,
} D3D12_SHADER_CACHE_CONTROL_FLAGS;
```

| Value | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_CONTROL_FLAG_DISABLE` | The cache should not be used to look up data, and should not have new data stored in it. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:39:modified:edit -->Creating a session, looking up an entry or storing an entry while the cache kind is disabled returns `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:39:modified:edit --></ins> |
| `D3D12_SHADER_CACHE_CONTROL_FLAG_ENABLE` | Resumes use of the cache. |
| `D3D12_SHADER_CACHE_CONTROL_FLAG_CLEAR` | Any existing contents of the cache should be deleted. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:40:authored:edit -->See the [read-only exception](#cache-control-scope).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:40:authored:edit --></ins> |

<a id="id3d12device9-shadercachecontrol"></a>

### ID3D12Device9::ShaderCacheControl

#### Declaration

```cpp
HRESULT ShaderCacheControl(D3D12_SHADER_CACHE_KIND_FLAGS Kinds, D3D12_SHADER_CACHE_CONTROL_FLAGS Control);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:75:modified:edit -->Modifies application and implicit caches selected by `Kinds`.
`CLEAR` alone is permitted without developer mode when
`D3D12_SHADER_CACHE_SUPPORT_SHADER_CONTROL_CLEAR` is reported.
`ENABLE` and `DISABLE` require developer mode, including when combined with
`CLEAR`. See [Control scope and failure ordering](#cache-control-scope).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:75:modified:edit --></ins>

#### Parameters

[`Kinds`](#d3d12-shader-cache-kind-flags)

[in] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:76:modified:edit -->The caches to modify. Specify at least one defined kind bit.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:76:modified:edit --></ins>

[`Control`](#d3d12-shader-cache-control-flags)

[in] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:77:modified:edit -->Specify at least one defined control bit. The application must not combine `ENABLE` with `DISABLE`. `CLEAR` may accompany either or be used by itself.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:77:modified:edit --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:78:modified:edit -->The method returns `S_OK` on success. It returns `E_INVALIDARG` for
unrecognized bits, empty masks, a combination of `ENABLE` and `DISABLE`,
enabling an already-enabled kind or disabling an already-disabled kind.
Enabling or disabling caches without developer mode returns
`DXGI_ERROR_SDK_COMPONENT_MISSING`. Operating system failures can propagate.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:78:modified:edit --></ins>

<a id="cache-control-scope"></a>

#### Scope and failure ordering

`D3D12_SHADER_CACHE_CONTROL_FLAG_CLEAR` has no effect with `D3D12_SHADER_CACHE_KIND_FLAG_PSDB`.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:4:authored:edit-17 -->`CLEAR` skips read-only sessions. Disabling a cache kind makes its sessions unavailable
for lookup. It does not replace the [selected session](runtime-cache-discovery.md#psdb-selection).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:4:authored:edit-17 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:79:modified:edit -->Enable/disable state belongs to the device on which `ShaderCacheControl` is
called. For `APPLICATION_MANAGED`, `CLEAR` covers active sessions on this
device and ordinary on-disk caches in the application's namespace created
without `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR`. A clear can therefore affect
backing data shared with other sessions or devices without changing those
devices' enable/disable state. The runtime sends driver-managed control hints
through the current device.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:79:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:80:modified:edit -->After successful validation, `ENABLE` or `DISABLE` changes the current
device's selected state before any requested clear. A clear can fail
after that change or after some caches have been cleared. Rollback is not guaranteed.
Later selected caches or the driver hint need not have been processed.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:80:modified:edit --></ins>

## Legacy pipeline caching

<ins><!-- d3d12-review-inline:begin:shader-cache:opening-pipeline-data:0:authored:opus-pipeline-data -->An application can save opaque data for one PSO in a [cached blob](#cached-pso-blobs) or store named PSOs in a [pipeline library](#pipeline-libraries).<!-- d3d12-review-inline:end:shader-cache:opening-pipeline-data:0:authored:opus-pipeline-data --></ins>

<a id="pipeline-libraries"></a>

<a id="supported-legacy-pipeline-libraries"></a>

### Pipeline libraries

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:81:modified:edit -->A pipeline library groups compatible PSOs by name. [`StorePipeline`](#id3d12pipelinelibrary-storepipeline) adds a PSO and [`Serialize`](#id3d12pipelinelibrary-serialize) writes the library to a contiguous block of memory.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:81:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:52:authored:edit-40 -->[LoadGraphicsPipeline](#id3d12pipelinelibrary-loadgraphicspipeline),
[LoadComputePipeline](#id3d12pipelinelibrary-loadcomputepipeline) and
[LoadPipeline](#id3d12pipelinelibrary1-loadpipeline) use
[PSDB selection](runtime-cache-discovery.md#psdb-selection) when creating
a new PSO. Only `LoadPipeline` accepts a stream with a `PSDB` subobject.
The runtime validates that selection even on reuse. It does not include
it in the description match or change the association of a reused PSO.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:52:authored:edit-40 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:82:modified:edit -->Each load requires `pName`, `pDesc` and `ppPipelineState`. The name is
case-sensitive. The complete PSO description must match the named entry,
including its pipeline kind. On success, `ppPipelineState` receives the
requested `riid` interface, which can refer to a PSO the library already
retains. The caller must release the returned reference.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:82:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:83:modified:edit -->When a load creates a PSO, the runtime performs [creation validation](pipeline-state.md#creation-validation).
Reusing a retained PSO does not repeat creation validation.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:83:modified:edit --></ins>

<a id="library-thread-safety"></a>

#### Library thread safety

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:84:modified:edit -->The pipeline library is thread-safe to use, and will internally synchronize as necessary, with one exception: multiple threads loading the same PSO should synchronize themselves, as this act may modify the state of that pipeline within the library in a non-thread-safe manner.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:84:modified:edit --></ins>

<a id="id3d12device1-createpipelinelibrary"></a>

#### ID3D12Device1::CreatePipelineLibrary

##### Declaration

```cpp
HRESULT CreatePipelineLibrary(const void *pLibraryBlob, SIZE_T BlobLength, REFIID riid, void** ppPipelineLibrary);
```

##### Behavior

Creates a cached pipeline library. For pipeline state objects (PSOs) that are expected to share data together, grouping them into a library before serializing them means that there's less overhead due to metadata, as well as the opportunity to avoid redundant or duplicated data being written to disk.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:85:modified:edit -->If [`D3D12_FEATURE_DATA_SHADER_CACHE`](devices-and-capabilities.md#d3d12_feature_data_shader_cache) does not report [`D3D12_SHADER_CACHE_SUPPORT_LIBRARY`](#d3d12-shader-cache-support-flags), the method returns `DXGI_ERROR_UNSUPPORTED`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:85:modified:edit --></ins>

##### Parameters

`pLibraryBlob`

[in] If the input library blob is empty, then the initial content of the library is empty. If the input library blob is not empty, then it is validated for integrity, parsed, and the pointer is stored. The pointer provided as input to this method must remain valid for the lifetime of the object returned. For efficiency reasons, the data is not copied.

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-CreatePipelineLibrary:0:authored:migration-270fa54fdc9d8411-0 -->With `BlobLength == 0`, no input bytes are consumed. For nonzero length,
`pLibraryBlob` must point to that many readable, unchanging bytes.<!-- d3d12-review-inline:end:shader-cache:contract-CreatePipelineLibrary:0:authored:migration-270fa54fdc9d8411-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-CreatePipelineLibrary:2:authored:migration-5daca4e7085387be-0 -->The serialized format is opaque, runtime/driver/hardware-specific and not a
portable shader or standalone PSO description.<!-- d3d12-review-inline:end:shader-cache:contract-CreatePipelineLibrary:2:authored:migration-5daca4e7085387be-0 --></ins>

`BlobLength`

[in] Specifies the length of `pLibraryBlob` in bytes.

`riid`

[in] Specifies a unique `REFIID` for the [`ID3D12PipelineLibrary`](#pipeline-libraries) object. Typically set this and the following parameter with the macro `IID_PPV_ARGS(&Library)`, where **Library** is the name of the object.

`ppPipelineLibrary`

[out, optional] Returns a pointer to the created library.

##### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:86:modified:edit -->The method returns `S_OK` when it creates a library. On failure, it returns<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:86:modified:edit --></ins> an [`HRESULT` error code](devices-and-capabilities.md#api-result-codes), including `E_INVALIDARG` if the blob is corrupted or unrecognized, `D3D12_ERROR_DRIVER_VERSION_MISMATCH` if the provided data came from an old driver or runtime, and `D3D12_ERROR_ADAPTER_NOT_FOUND` if the data came from different hardware.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:87:modified:edit -->If `ppPipelineLibrary` is null, the runtime checks the header,
compatibility and integrity of any supplied blob. On success, the method
returns `S_FALSE` without
creating the library, validating the driver's private format or querying
the requested interface.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:87:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:88:modified:edit -->Malformed or truncated blobs also return `E_INVALIDARG`. Machine incompatibility can return
`D3D12_ERROR_DRIVER_VERSION_MISMATCH`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:88:modified:edit --></ins>

##### Remarks

At no point in the lifecycle of a pipeline library is there duplication between PSOs with identical sub-components.

A recommended solution for managing the lifetime of the provided pointer while only having to ref-count the returned interface is to leverage [`ID3D12Object::SetPrivateDataInterface`](devices-and-capabilities.md#id3d12object-setprivatedatainterface), and use an object which implements `IUnknown`, and frees the memory when the ref-count reaches 0.

##### Examples

See the [Direct3D 12 pipeline state cache sample](https://github.com/microsoft/DirectX-Graphics-Samples/tree/master/Samples/Desktop/D3D12PipelineStateCache).

<a id="id3d12pipelinelibrary-storepipeline"></a>

#### ID3D12PipelineLibrary::StorePipeline

##### Declaration

```cpp
HRESULT StorePipeline(LPCWSTR pName, ID3D12PipelineState *pPipeline);
```

##### Behavior

Adds the input PSO to an internal database with the corresponding name.

<a id="names-and-object-lifetime"></a>

##### Parameters

`pName`

[in, optional] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:89:modified:edit -->PSO entry names are null-terminated wide strings, case-sensitive
and unique within the library. Overwriting is not supported. An empty string
is a name. Null `pName` uses the PSO's previously assigned
[object name](diagnostics.md#id3d12object-setname). If no name exists, the
call returns `E_INVALIDARG`. The application need not retain the name string
after the call.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:89:modified:edit --></ins>

`pPipeline`

[in] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:90:modified:edit -->The [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state)
to add must belong to the library's device. The library retains the stored
PSO information, so releasing the application's PSO reference does not
invalidate the library entry. Renaming the PSO afterward does not rename
an existing library entry.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:90:modified:edit --></ins>

##### Return values

This method returns an `HRESULT` success or error code, including `E_INVALIDARG` if the name already exists, `E_OUTOFMEMORY` if unable to allocate storage in the library.

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:91:authored:edit -->`StorePipeline` returns `E_INVALIDARG` if the PSO was created with
[`D3D12_PIPELINE_STATE_FLAG_DISABLE_CACHED_BLOB`](pipeline-state.md#d3d12-pipeline-state-flags).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:91:authored:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:92:modified:edit -->A failed `StorePipeline` must leave the library's application-visible
name/entry mapping unchanged.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:92:modified:edit --></ins>

<a id="id3d12pipelinelibrary-loadgraphicspipeline"></a>

#### ID3D12PipelineLibrary::LoadGraphicsPipeline

##### Declaration

```cpp
HRESULT LoadGraphicsPipeline(LPCWSTR pName, const D3D12_GRAPHICS_PIPELINE_STATE_DESC* pDesc, REFIID riid, void** ppPipelineState);
```

##### Behavior

Retrieves the requested PSO from the library.

<a id="description-references-and-concurrency"></a>

##### Parameters

`pName`

[in] The unique name of the PSO.

`pDesc`

[in] Specifies a description of the required PSO in a [`D3D12_GRAPHICS_PIPELINE_STATE_DESC`](pipeline-state.md#graphics-description) structure. This input description is matched against the data in the current library database, and stored in order to prevent duplication of PSO contents.

`riid`

[in] Specifies a `REFIID` for the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object. Typically set this, and the following parameter, with the macro `IID_PPV_ARGS(&PSO1)`, where `PSO1` is the name of the object.

`ppPipelineState`

[out] Specifies a pointer that will reference the returned PSO.

##### Return values

This method returns an `HRESULT` success or error code, which can include `E_INVALIDARG` if the name doesn’t exist, or if the input description doesn’t match the data in the library, and `E_OUTOFMEMORY` if unable to allocate the return PSO.

<a id="id3d12pipelinelibrary-loadcomputepipeline"></a>

#### ID3D12PipelineLibrary::LoadComputePipeline

##### Declaration

```cpp
HRESULT LoadComputePipeline(LPCWSTR pName, const D3D12_COMPUTE_PIPELINE_STATE_DESC* pDesc, REFIID riid, void** ppPipelineState);
```

##### Behavior

Retrieves the requested PSO from the library.

<a id="description-references-and-concurrency-1"></a>

##### Parameters

`pName`

[in] The unique name of the PSO.

`pDesc`

[in] Specifies a description of the required PSO in a [`D3D12_COMPUTE_PIPELINE_STATE_DESC`](pipeline-state.md#compute-description) structure. This input description is matched against the data in the current library database, and stored in order to prevent duplication of PSO contents.

`riid`

[in] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:6 -->Specifies a `REFIID` for the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object. Typically set this, and the following parameter, with the macro `IID_PPV_ARGS(&PSO1)`, where `PSO1` is the name of the object.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:6 --></ins>

`ppPipelineState`

[out] Specifies a pointer that will reference the returned PSO.

##### Return values

This method returns an `HRESULT` success or error code, which can include `E_INVALIDARG` if the name doesn’t exist, or if the input description doesn’t match the data in the library, and `E_OUTOFMEMORY` if unable to allocate the return PSO.

<a id="id3d12pipelinelibrary1-loadpipeline"></a>

#### ID3D12PipelineLibrary1::LoadPipeline

##### Declaration

```cpp
HRESULT LoadPipeline(LPCWSTR pName, const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc, REFIID riid, void** ppPipelineState);
```

##### Behavior

Retrieves the requested PSO from the library.

##### Parameters

`pName`

[in] The unique name of the PSO.

`pDesc`

[in] Describes the required PSO using a [`D3D12_PIPELINE_STATE_STREAM_DESC`](pipeline-state.md#streams) structure. This description is matched against the library database, and stored in order to prevent duplication of PSO contents.

`riid`

[in] Specifies a `REFIID` for the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object.

Your app should typically set this argument and the following argument, `ppPipelineState`, by using the macro `IID_PPV_ARGS(&PSO1)`, where PSO1 is the name of the object.

`ppPipelineState`

[out] Specifies the pointer that will reference the PSO after the function successfully returns.

##### Return values

This method returns an `HRESULT` success or error code, which can include `E_INVALIDARG` if the name doesn't exist or the stream description doesn't match the data in the library, and `E_OUTOFMEMORY` if the function is unable to allocate the resulting PSO.

<a id="stream-dependencies-and-references"></a>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:93:modified:edit -->A malformed stream can also return `E_INVALIDARG`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:93:modified:edit --></ins>

<a id="id3d12pipelinelibrary-getserializedsize"></a>

#### ID3D12PipelineLibrary::GetSerializedSize

##### Declaration

```cpp
SIZE_T GetSerializedSize();
```

##### Behavior

Returns the amount of memory required to serialize the current contents of the database.

##### Return values

This method returns a `SIZE_T` object, containing the size required in bytes.

##### Snapshot scope

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:94:modified:edit -->The application must
synchronize modifications across a size query/serialization pair if it relies
on that pair describing the same contents. An empty library can still require
nonzero serialization metadata.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:94:modified:edit --></ins>

<a id="id3d12pipelinelibrary-serialize"></a>

#### ID3D12PipelineLibrary::Serialize

##### Declaration

```cpp
HRESULT Serialize(void* pData, SIZE_T DataSizeInBytes);
```

##### Behavior

Writes the contents of the library to the provided memory, to be provided back to the runtime at a later time.

<a id="output-storage-and-races"></a>
<a id="output-storage"></a>

##### Parameters

`pData`

[out] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:95:modified:edit -->A non-null pointer to application-owned storage that must be readable and writable for `DataSizeInBytes` bytes.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:95:modified:edit --></ins> <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:96:authored:edit -->This data can be saved and provided to [CreatePipelineLibrary](#id3d12device1-createpipelinelibrary) at a later time, including future instances of this or other processes. The data becomes invalidated if the runtime or driver is updated, and is not portable to other hardware or devices.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:96:authored:edit --></ins>

`DataSizeInBytes`

[in] The size provided must be at least the size returned from [GetSerializedSize](#id3d12pipelinelibrary-getserializedsize).

##### Return values

This method returns an `HRESULT` success or error code, including `E_INVALIDARG` if the buffer provided isn’t big enough.

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-Serialize:1:authored:migration-06621a3070261297-0 -->If serialization fails, the application must not treat the destination as a
valid persisted library or assume that all destination bytes were zeroed.<!-- d3d12-review-inline:end:shader-cache:contract-Serialize:1:authored:migration-06621a3070261297-0 --></ins>

<a id="cached-pso-blobs"></a>

<a id="supported-legacy-cached-pso-blobs"></a>

### Cached PSO blobs

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:97:modified:edit -->A cached PSO blob is an opaque optimization input for later pipeline creation.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:97:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:blob-model:1:authored:migration-563f778f6a9dd396-0 -->The ordinary `CachedPSO` creation input must remain readable for the duration of
that creation call. Unlike the serialized library passed to
`CreatePipelineLibrary`, it need not be retained after the call.<!-- d3d12-review-inline:end:shader-cache:blob-model:1:authored:migration-563f778f6a9dd396-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:53:authored:edit-41 -->Loading a cached blob as part of PSO creation uses the enclosing call's
[PSDB selection](runtime-cache-discovery.md#psdb-selection).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:53:authored:edit-41 --></ins>

<a id="d3d12-cached-pipeline-state"></a>

#### D3D12_CACHED_PIPELINE_STATE

```cpp
typedef struct D3D12_CACHED_PIPELINE_STATE
{
    const void* pCachedBlob;
    SIZE_T CachedBlobSizeInBytes;
} D3D12_CACHED_PIPELINE_STATE;
```

<ins><!-- d3d12-review-inline:begin:pipeline:P-cache-compat:0 -->The application fills `D3D12_CACHED_PIPELINE_STATE` with data retrieved from [ID3D12PipelineState::GetCachedBlob](#id3d12pipelinestate-getcachedblob). The data is specific to the hardware, driver and machine that produced it. The application must supply a complete, valid creation description that matches the cached data. A mismatch may cause the creation method to return `E_INVALIDARG`.<!-- d3d12-review-inline:end:pipeline:P-cache-compat:0 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:P-cache-compat:1 -->A driver or runtime version mismatch can result in `D3D12_ERROR_DRIVER_VERSION_MISMATCH`. A different adapter can result in `D3D12_ERROR_ADAPTER_NOT_FOUND`.<!-- d3d12-review-inline:end:pipeline:P-cache-compat:1 --></ins>

<ins><!-- d3d12-review-inline:begin:pipeline:N-cache-owner:0:authored:migration-71c2d4e164947d97-0 -->`CachedPSO.pCachedBlob == nullptr` with `CachedBlobSizeInBytes == 0` supplies no cache input.<!-- d3d12-review-inline:end:pipeline:N-cache-owner:0:authored:migration-71c2d4e164947d97-0 --></ins>

##### Members

`pCachedBlob`

Specifies a pointer that references the memory location of the cache.

`CachedBlobSizeInBytes`

Specifies the size of the cache in bytes.

<a id="id3d12pipelinestate-getcachedblob"></a>

#### ID3D12PipelineState::GetCachedBlob

##### Declaration

```cpp
HRESULT GetCachedBlob(ID3DBlob** ppBlob);
```

##### Behavior

Gets the cached blob representing the pipeline state.

<a id="ownership-and-legacy-behavior"></a>
<a id="ownership-and-errors"></a>

##### Parameters

`ppBlob`

[out] <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:98:modified:edit -->A required pointer that receives an `ID3DBlob` interface on success.
The caller owns the returned reference and must release it.
`ID3DBlob::GetBufferPointer` and `GetBufferSize` expose the blob's bytes and
byte length. The pointer is valid only while the blob's storage remains alive.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:98:modified:edit --></ins>

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:99:authored:edit -->`GetCachedBlob` returns `E_INVALIDARG` if the PSO was created with
[`D3D12_PIPELINE_STATE_FLAG_DISABLE_CACHED_BLOB`](pipeline-state.md#d3d12-pipeline-state-flags).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:99:authored:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:blob-ownership:1:authored:migration-b1c46bf4f466c16a-0 -->Allocation failure can return `E_OUTOFMEMORY`.<!-- d3d12-review-inline:end:shader-cache:blob-ownership:1:authored:migration-b1c46bf4f466c16a-0 --></ins>

<a id="driver-cache-contract"></a>

## Runtime and driver cache responsibilities

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:100:modified:edit -->Application cache sessions are runtime-managed.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:100:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:101:modified:edit -->[`D3D12DDI_D3D12_OPTIONS_DATA_0089::DriverManagedShaderCachePresent`](devices-and-capabilities.md#d3d12ddi_d3d12_options_data_0089) reports the driver-managed cache.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:101:modified:edit --></ins>

<a id="cache-ddi-declarations"></a>

<a id="published-cache-control-and-pipeline-library-callback-declarations"></a>

<a id="published-cache-control-and-pipeline-library-ddi-declarations"></a>

<a id="parameters-23"></a>
<a id="driver-implicit-cache-control"></a>

### PFND3D12DDI_IMPLICITSHADERCACHECONTROL_0080

```cpp
typedef enum D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAGS_0080
{
    D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAG_0080_DISABLE = 1,
    D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAG_0080_ENABLE  = 2,
    D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAG_0080_CLEAR   = 4,
} D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAGS_0080;

typedef void ( APIENTRY* PFND3D12DDI_IMPLICITSHADERCACHECONTROL_0080 )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAGS_0080 Flags );
```

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:102:modified:edit -->When processing `IMPLICIT_DRIVER_MANAGED` requests from [`ShaderCacheControl`](#id3d12device9-shadercachecontrol), the runtime calls `pfnImplicitShaderCacheControl` if the driver reports `DriverManagedShaderCachePresent`. These requests are hints that the driver may act on.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:102:modified:edit --></ins>

If the driver reports true for `DriverManagedShaderCachePresent`, then the driver should also provide a non-null <ins><!-- d3d12-review-inline:begin:shader-cache:RC-control-presence:0:modified:migration-0247d3169bd8473c-0 -->function for `D3D12DDI_DEVICE_FUNCS_CORE_0119::pfnImplicitShaderCacheControl`.<!-- d3d12-review-inline:end:shader-cache:RC-control-presence:0:modified:migration-0247d3169bd8473c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:RC-implicit-control:1:authored:migration-614abb6111ec0254-0 -->Device initialization can convey an already configured disabled cache state.<!-- d3d12-review-inline:end:shader-cache:RC-implicit-control:1:authored:migration-614abb6111ec0254-0 --></ins>

<a id="pipeline-library-driver-slots"></a>
<a id="exact-current-slot-associations"></a>

### Pipeline library device function slots

| `D3D12DDI_DEVICE_FUNCS_CORE_0119` slot | Published signature |
|---|---|
| `pfnCalcPrivatePipelineLibrarySize` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:108:authored:edit -->[`PFND3D12DDI_CALC_PRIVATE_PIPELINE_LIBRARY_SIZE_0010`](#ddi-pfnd3d12ddi-calc-private-pipeline-library-size-0010)<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:108:authored:edit --></ins> |
| `pfnCreatePipelineLibrary` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:109:authored:edit -->[`PFND3D12DDI_CREATE_PIPELINE_LIBRARY_0010`](#ddi-pfnd3d12ddi-create-pipeline-library-0010)<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:109:authored:edit --></ins> |
| `pfnDestroyPipelineLibrary` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:110:authored:edit -->[`PFND3D12DDI_DESTROY_PIPELINE_LIBRARY_0010`](#ddi-pfnd3d12ddi-destroy-pipeline-library-0010)<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:110:authored:edit --></ins> |
| `pfnAddPipelineStateToLibrary` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:111:authored:edit -->[`PFND3D12DDI_ADD_PIPELINE_STATE_TO_LIBRARY_0010`](#ddi-pfnd3d12ddi-add-pipeline-state-to-library-0010)<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:111:authored:edit --></ins> |
| `pfnCalcSerializedLibrarySize` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:112:authored:edit -->[`PFND3D12DDI_CALC_SERIALIZED_LIBRARY_SIZE_0010`](#ddi-pfnd3d12ddi-calc-serialized-library-size-0010)<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:112:authored:edit --></ins> |
| `pfnSerializeLibrary` | <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:113:authored:edit -->[`PFND3D12DDI_SERIALIZE_LIBRARY_0010`](#ddi-pfnd3d12ddi-serialize-library-0010)<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:113:authored:edit --></ins> |

```cpp
typedef struct D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010
{
    SIZE_T InitialDataSize;
    CONST VOID* pInitialData;
} D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010;

typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_PIPELINE_LIBRARY_SIZE_0010 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010* pArgs );
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATE_PIPELINE_LIBRARY_0010 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010* pArgs, D3D12DDI_HPIPELINELIBRARY hPipelineLibrary );
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_PIPELINE_LIBRARY_0010 )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HPIPELINELIBRARY hPipelineLibrary );

typedef HRESULT ( APIENTRY* PFND3D12DDI_ADD_PIPELINE_STATE_TO_LIBRARY_0010 )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HPIPELINELIBRARY hLibrary,
    D3D12DDI_HPIPELINESTATE hPipelineState,
    UINT PipelineIndex);
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_SERIALIZED_LIBRARY_SIZE_0010 )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HPIPELINELIBRARY hLibrary );
typedef HRESULT ( APIENTRY* PFND3D12DDI_SERIALIZE_LIBRARY_0010 )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HPIPELINELIBRARY hLibrary,
    _Out_ VOID *pBlob );
```

<a id="parameters-17"></a>
<a id="pfnd3d12ddi_calc_private_pipeline_library_size_0010"></a>
<a id="ddi-pfnd3d12ddi-calc-private-pipeline-library-size-0010"></a>
<a id="parameters-18"></a>
<a id="pfnd3d12ddi_create_pipeline_library_0010"></a>
<a id="ddi-pfnd3d12ddi-create-pipeline-library-0010"></a>
<a id="parameters-19"></a>
<a id="pfnd3d12ddi_destroy_pipeline_library_0010"></a>
<a id="ddi-pfnd3d12ddi-destroy-pipeline-library-0010"></a>
<a id="pipeline-library-driver"></a>

### Pipeline library driver objects and initial bytes

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-storage:1:authored:migration-7394b5f4fea389a5-0 -->The runtime supplies the private storage reported by the size query. The driver initializes that region and must not free it. Failed creation must unwind partial initialization without relying on a Destroy call.<!-- d3d12-review-inline:end:shader-cache:PL-storage:1:authored:migration-7394b5f4fea389a5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:103:modified:edit -->The private size query and creation receive the same driver-private initial bytes through `pArgs` [in], not the runtime-wrapped API blob. Fresh driver-library creation uses a zero byte count and null pointer.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:103:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-initial-data:1:authored:migration-4504a6d05f2ada8a-0 -->After successful creation, the driver may retain the immutable initial bytes for the library's lifetime. The `D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010` structure itself is borrowed for the call. The initial bytes' backing storage is caller-owned. See [pipeline library input lifetime](#id3d12device1-createpipelinelibrary).<!-- d3d12-review-inline:end:shader-cache:PL-initial-data:1:authored:migration-4504a6d05f2ada8a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-initial-data:2:authored:migration-04f4a8986fe131e8-0 -->Creation, not the private size query, validates the driver's serialized format.<!-- d3d12-review-inline:end:shader-cache:PL-initial-data:2:authored:migration-04f4a8986fe131e8-0 --></ins>

<a id="parameters-20"></a>
<a id="pfnd3d12ddi_add_pipeline_state_to_library_0010"></a>
<a id="ddi-pfnd3d12ddi-add-pipeline-state-to-library-0010"></a>
<a id="pipeline-library-driver-indices"></a>

### Names, indices, PSOs and load references

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-indices:0:authored:migration-534f07be3358ed29-0 -->The runtime maps [StorePipeline](#id3d12pipelinelibrary-storepipeline)'s name to a library-local `UINT PipelineIndex`. The add DDI receives that index and no name string.<!-- d3d12-review-inline:end:shader-cache:PL-indices:0:authored:migration-534f07be3358ed29-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-indices:1:authored:migration-f7867774d99028e0-0 -->Multiple indices may refer to the same PSO information. Successful add makes the PSO's cache information available through that index.<!-- d3d12-review-inline:end:shader-cache:PL-indices:1:authored:migration-f7867774d99028e0-0 --></ins>

```cpp
typedef struct D3D12DDI_LIBRARY_REFERENCE_0010
{
    D3D12DDI_HPIPELINELIBRARY hLibrary;
    UINT PipelineIndex;
} D3D12DDI_LIBRARY_REFERENCE_0010;
```

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-indices:2:authored:migration-5f18135090fa3ea8-0 -->Later component/PSO creation carries the association in `D3D12DDI_LIBRARY_REFERENCE_0010`. The association must survive driver serialization and recreation of the library. There is no separate library load DDI. Loads may reuse a retained PSO or create one with the library reference and complete creation description.<!-- d3d12-review-inline:end:shader-cache:PL-indices:2:authored:migration-5f18135090fa3ea8-0 --></ins>

<a id="parameters-21"></a>
<a id="pfnd3d12ddi_calc_serialized_library_size_0010"></a>
<a id="ddi-pfnd3d12ddi-calc-serialized-library-size-0010"></a>
<a id="parameters-22"></a>
<a id="pfnd3d12ddi_serialize_library_0010"></a>
<a id="ddi-pfnd3d12ddi-serialize-library-0010"></a>
<a id="pipeline-library-driver-serialization"></a>

<a id="private-object-size-serialized-size-and-output-storage"></a>

### Serialized size and output storage

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:104:modified:edit -->`CalcSerializedLibrarySize` reports driver bytes. [`GetSerializedSize`](#id3d12pipelinelibrary-getserializedsize) also includes runtime metadata.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:104:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:105:modified:edit -->`SerializeLibrary` receives no capacity argument. The runtime supplies `pBlob` [out] with the size reported for the same library contents. The driver writes only its private byte stream for [`Serialize`](#id3d12pipelinelibrary-serialize).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:105:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-serialization:2:authored:migration-b101deb88ce0e307-0 -->The output buffer is borrowed for the call.<!-- d3d12-review-inline:end:shader-cache:PL-serialization:2:authored:migration-b101deb88ce0e307-0 --></ins>

<a id="pipeline-library-driver-errors"></a>

### Per-call library results and failures

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-errors:0:authored:migration-91cca719fd9594ea-0 -->Size queries and destruction have no recoverable result channel.<!-- d3d12-review-inline:end:shader-cache:PL-errors:0:authored:migration-91cca719fd9594ea-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:106:modified:edit -->The `CreatePipelineLibrary` DDI may return `E_OUTOFMEMORY`. For loading initial data, driver `E_INVALIDARG` maps to API `D3D12_ERROR_DRIVER_VERSION_MISMATCH`. `E_INVALIDARG` is not a valid recoverable result for fresh driver-library creation.<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:106:modified:edit --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:destination-20261218:107:modified:edit -->`AddPipelineStateToLibrary` and `SerializeLibrary` permit recoverable `E_OUTOFMEMORY`, not `E_INVALIDARG`. Undersized API serialization buffers are rejected before the driver call. Other failures follow [device error normalization](pipeline-state.md#driver-creation-errors).<!-- d3d12-review-inline:end:shader-delivery-and-caching:destination-20261218:107:modified:edit --></ins>
