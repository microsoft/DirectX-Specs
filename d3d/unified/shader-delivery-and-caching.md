<a id="shader-delivery-and-caching"></a>

# Shader delivery and caching

<ins><!-- d3d12-review-inline:begin:shader-cache:framing:2:authored:opus-opening-model -->Application cache sessions store application-selected opaque key/value data
in caches that the application creates and identifies. They are distinct from
the implicit caches used for driver compilations or runtime shader conversions.
[`ShaderCacheControl`](#id3d12device9-shadercachecontrol) can enable, disable
or clear both kinds of cache.<!-- d3d12-review-inline:end:shader-cache:framing:2:authored:opus-opening-model --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:opening-pipeline-data:0:authored:opus-pipeline-data -->Supported legacy [pipeline libraries](#pipeline-libraries) and
[cached PSO blobs](#cached-pso-blobs) hold opaque pipeline cache data that an
application can save and supply to later pipeline creation.<!-- d3d12-review-inline:end:shader-cache:opening-pipeline-data:0:authored:opus-pipeline-data --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:framing:0:authored:opus-offline-route -->[Offline driver/pipeline compilation](offline-compilation.md#compiler-runtime-design)
produces vendor-dependent pipeline state and state object output from DXBC or
DXIL bytecode. Its [compiler cache sessions](compiler-invocation-and-cache-output.md#output-storage)
store typed compilation results and group mappings rather than
application-selected opaque values.<!-- d3d12-review-inline:end:shader-cache:framing:0:authored:opus-offline-route --></ins>

<a id="cache-support"></a>

## Cache support and availability

<ins><!-- d3d12-review-inline:begin:shader-cache:capability-owner:0:authored:migration-13431584d701115a-0 -->`D3D12_SHADER_CACHE_SUPPORT_FLAGS` describes the `SupportFlags` output of
[`D3D12_FEATURE_DATA_SHADER_CACHE`](devices-and-capabilities.md#d3d12_feature_data_shader_cache).
[`D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT`](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support)
is a distinct query. Its ABI range is not a portability guarantee for a legacy
serialized library or cached PSO.<!-- d3d12-review-inline:end:shader-cache:capability-owner:0:authored:migration-13431584d701115a-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:shader-cache:support-meaning:1:authored:opus-prefix-note -->Flag names in the following table omit the `D3D12_SHADER_CACHE_SUPPORT_` prefix.<!-- d3d12-review-inline:end:shader-cache:support-meaning:1:authored:opus-prefix-note --></ins>

<!-- d3d12-review-alert:begin:shader-cache:support-meaning:0:authored:migration-8e1e610157f9a7c2-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Flag | Meaning |
> | --- | --- |
> | `NONE` | No shader cache support bits. |
> | `SINGLE_PSO` | Supports the `CachedPSO` member of graphics and compute PSO descriptions. This is always supported. |
> | `LIBRARY` | Supports application-controlled PSO grouping/caching through `ID3D12PipelineLibrary`. |
> | `AUTOMATIC_INPROC_CACHE` | OS-managed compiled-shader cache in memory during the application's current run. |
> | `AUTOMATIC_DISK_CACHE` | OS-managed compiled-shader cache on disk for future application runs. |
> | `DRIVER_MANAGED_CACHE` | Reports the presence of a cache managed by the driver. |
> | `SHADER_CONTROL_CLEAR` | Reports support for `CLEAR` without developer mode. `ENABLE` and `DISABLE` still require developer mode, including when combined with `CLEAR`. |
> | `SHADER_SESSION_DELETE` | Reports support for deleting shader cache sessions. |
> | `TRIM_WHEN_FULL` | Supports eviction when a disk-backed cache fills. |
> | `RESERVE_MAXIMUM_SIZE` | Supports reserving the maximum file size. |
> | `STORE_OVERWRITE` | Supports `OVERWRITE` in `StoreValue1`. |
> | `DELETE_BY_DESC` | Supports [`DeleteShaderCache`](#id3d12device16-deleteshadercache) by description. |
> | `STORE_DO_NOT_EVICT` | Supports `DO_NOT_EVICT` in `StoreValue1`. |
> | `SESSION_INFO` | Supports `GetSessionInfo`. |
> | `TRIM_TO` | Supports `TrimTo`. |
> | `SESSION_DESC1` | Supports an application-specified disk cache directory. |

<!-- d3d12-review-alert:end:shader-cache:support-meaning:0:authored:migration-8e1e610157f9a7c2-0 -->

<a id="cache-sessions"></a>

## Application-owned cache sessions

<!-- d3d12-review-alert:begin:shader-cache:session-background:0:modified:migration-7fd3131cc06cdc1e-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> Windows includes a component called D3DSCache, which is a DirectX Shader Cache. This component manages caches of key/value pairs which are:
> * Process-local: the cache is tied to the executable that created it.
> * UWP friendly
> * Integrated with disk cleanup and other OS policy
> * Versioned
> * Accessible to applications through cache sessions
>
> D3DSCache also serves these runtime and driver purposes:
> 1. As an alternative to IHV-provided custom-built shader caches for driver shader compilations or other transient data
> 2. For D3D12 applications which provide DXBC shaders, but drivers want DXIL, D3D12 will perform this conversion and cache the result

<!-- d3d12-review-alert:end:shader-cache:session-background:0:modified:migration-7fd3131cc06cdc1e-0 -->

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

<!-- d3d12-review-alert:begin:shader-cache:semantics-D3D12_SHADER_CACHE_MODE:0:modified:migration-2eb22a19ae76fb73-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Value | Meaning |
> | --- | --- |
> | `D3D12_SHADER_CACHE_MODE_MEMORY` | There is no backing file for this cache. All stores are discarded when the last session for that underlying cache is destroyed. |
> | `D3D12_SHADER_CACHE_MODE_DISK` | The session is backed by files on disk, that will persist from run to run, unless cleared. |
> | `D3D12_SHADER_CACHE_MODE_FILE` | The application names a database file. |
> | `D3D12_SHADER_CACHE_MODE_REGISTERED` | The runtime opens a registered component's database read-only for the current adapter family. |

<!-- d3d12-review-alert:end:shader-cache:semantics-D3D12_SHADER_CACHE_MODE:0:modified:migration-2eb22a19ae76fb73-0 -->

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:0:modified:existing-removal -->Disk caches can be cleared in one of these ways:<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:0:modified:existing-removal --></ins>
1. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:1:modified:existing-removal -->Explicitly, by calling `SetDeleteOnDestroy()` on a writable session, and then releasing all corresponding sessions.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:1:modified:existing-removal --></ins>
2. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:2:modified:existing-removal -->Explicitly, by calling `ShaderCacheControl()` with `D3D12_SHADER_CACHE_KIND_FLAG_APPLICATION_MANAGED` and `CLEAR`. Outside developer mode, clear-only control requires `D3D12_SHADER_CACHE_SUPPORT_SHADER_CONTROL_CLEAR`; any combined `ENABLE` or `DISABLE` operation still requires developer mode.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:2:modified:existing-removal --></ins>
3. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:3:modified:existing-removal -->Implicitly, by opening a cache with a different `Version` when no corresponding sessions remain open. With active corresponding sessions, creation instead returns `DXGI_ERROR_ALREADY_EXISTS`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:3:modified:existing-removal --></ins>
4. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:4:modified:existing-removal -->Externally, by the disk cleanup utility enumerating it and clearing it. This will not happen for caches created with the `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR` flag.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:4:modified:existing-removal --></ins>
5. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:5:modified:existing-removal -->Manually, by deleting the working-directory cache files stored on disk for `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR` caches. The application should not attempt to do this for caches stored outside of the working directory.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:5:modified:existing-removal --></ins>
6. <ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:12:authored:removal -->Explicitly, by calling [`DeleteShaderCache`](#id3d12device16-deleteshadercache) with the cache description.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:12:authored:removal --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:semantics-D3D12_SHADER_CACHE_MODE:1 -->Before manually deleting a working-directory cache's backing files, the
application must release all corresponding sessions that can access those
files. This manual deletion permission does not extend to cache files managed
outside the working directory. Physical filename suffixes are not a portable serialization contract.<!-- d3d12-review-inline:end:shader-cache:semantics-D3D12_SHADER_CACHE_MODE:1 --></ins>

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

<!-- d3d12-review-alert:begin:shader-cache:semantics-D3D12_SHADER_CACHE_FLAGS:0:modified:migration-73f0b97a609fdb9f-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Value | Meaning |
> | --- | --- |
> | `D3D12_SHADER_CACHE_FLAG_NONE` | No flags. |
> | `D3D12_SHADER_CACHE_FLAG_DRIVER_VERSIONED` | The cache is implicitly versioned by the driver being used. Caches created this way are stored side-by-side for each adapter on which the application runs for multi-GPU systems. The `Version` field in the cache description is used as an additional constraint. |
> | `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR` | By default, caches are stored in temporary storage, and can be cleared by disk cleanup. When this flag is used (not valid for UWP apps), the cache is instead stored in the current working directory. |
> | `D3D12_SHADER_CACHE_FLAG_RESERVE_MAXIMUM_SIZE` | Reserve space for the specified maximum file size. |
> | `D3D12_SHADER_CACHE_FLAG_TRIM_WHEN_FULL` | Evict entries to make room when the cache fills. |
> | `D3D12_SHADER_CACHE_FLAG_READ_ONLY` | Open an existing cache for reading only. |
> | `D3D12_SHADER_CACHE_FLAG_OPEN_EXISTING_ONLY` | Do not create a missing cache. |

<!-- d3d12-review-alert:end:shader-cache:semantics-D3D12_SHADER_CACHE_FLAGS:0:modified:migration-73f0b97a609fdb9f-0 -->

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

<!-- d3d12-review-alert:begin:shader-cache:semantics-D3D12_SHADER_CACHE_SESSION_DESC:0:modified:migration-f2baa65949e0c57e-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Field | Description |
> | --- | --- |
> | `Identifier` | A unique identifier for this specific cache. Caches with different identifiers are stored side-by-side. Caches with the same identifier are shared across all sessions in the same process. Creating a disk cache with the same identifier as an already-existing cache will open that cache, unless the `Version` mismatches. In that case, if there are no other sessions open to that cache, it is cleared and re-created. If there are existing sessions, CreateShaderCacheSession returns `DXGI_ERROR_ALREADY_EXISTS`. |
> | `Mode` | Determines what kind of cache to create/open. |
> | `Flags` | Modifies behavior of the cache. |
> | `MaximumInMemoryCacheSizeBytes` | In `MEMORY` mode, controls the byte size policy for the in-memory cache. It does not impose a separate temporary entry cache limit in `DISK` mode. |
> | `MaximumInMemoryCacheEntries` | Legacy ABI field. It is ignored for capacity and eviction; it does not enforce an entry count limit. `GetDesc` echoes this input field. |
> | `MaximumValueFileSizeBytes` | In `DISK` mode, controls the byte size policy for the backing cache. It is not the `MEMORY` mode byte quota. |
> | `Version` | Additional application version constraint. A mismatch clears and re-creates the cache only when no corresponding sessions remain open; otherwise creation returns `DXGI_ERROR_ALREADY_EXISTS`, as specified for `Identifier`. |

<!-- d3d12-review-alert:end:shader-cache:semantics-D3D12_SHADER_CACHE_SESSION_DESC:0:modified:migration-f2baa65949e0c57e-0 -->

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:requirements-20261218:0:modified:cache-fields -->`Identifier` must be a non-null, non-reserved GUID. `Mode` must be [memory or disk](#d3d12-shader-cache-mode). `Flags` must be `NONE` or a combination of the [shader cache flags](#d3d12-shader-cache-flags) `DRIVER_VERSIONED` and `USE_WORKING_DIR`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:requirements-20261218:0:modified:cache-fields --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:semantics-D3D12_SHADER_CACHE_SESSION_DESC:1 -->No fixed default limits are specified. The applicable cache policy can
reinterpret descriptor inputs, including zero-valued size fields, when it
resolves the session's configuration. A zero field does not promise a particular
fixed byte quota or unlimited storage. [GetDesc](#id3d12shadercachesession-getdesc)
reports the resolved descriptor.<!-- d3d12-review-inline:end:shader-cache:semantics-D3D12_SHADER_CACHE_SESSION_DESC:1 --></ins>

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

<!-- d3d12-review-alert:begin:shader-cache:semantics-D3D12_SHADER_CACHE_KIND_FLAGS:0:modified:migration-7940808c962de036-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Value | Meaning |
> | --- | --- |
> | `D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CACHE_FOR_DRIVER` | Refers to the cache which is managed by D3D12 to store driver compilations of application shaders. |
> | `D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CONVERSIONS` | Refers to the cache which is used to store D3D12's conversions of one shader type to another (e.g. DXBC shaders to DXIL shaders). |
> | `D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_DRIVER_MANAGED` | Refers to the cache which is managed by the driver. Operations for this cache are hints. |
> | `D3D12_SHADER_CACHE_KIND_FLAG_APPLICATION_MANAGED` | Refers to all shader cache sessions created by the `CreateShaderCacheSession` API. Requests to `CLEAR` apply to active application cache sessions belonging to the current device, as well as ordinary on-disk application caches created without `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR`. [Control scope and failure ordering](#cache-control-scope) distinguish shared backing data from per-device enable/disable state. |
> | `D3D12_SHADER_CACHE_KIND_FLAG_PSDB` | Controls the automatically opened PSDB and `REGISTERED` sessions. `FILE`, `DISK` and `MEMORY` sessions created by `CreateShaderCacheSession1` use `APPLICATION_MANAGED`, including when selected for precompiled lookup. |

<!-- d3d12-review-alert:end:shader-cache:semantics-D3D12_SHADER_CACHE_KIND_FLAGS:0:modified:migration-7940808c962de036-0 -->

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

<!-- d3d12-review-alert:begin:shader-cache:semantics-D3D12_SHADER_CACHE_CONTROL_FLAGS:0:modified:migration-72dfe6400df809bb-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Value | Meaning |
> | --- | --- |
> | `D3D12_SHADER_CACHE_CONTROL_FLAG_DISABLE` | The cache should not be used to look up data, and should not have new data stored in it. Attempts to use/create a cache while disabled will return `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`. |
> | `D3D12_SHADER_CACHE_CONTROL_FLAG_ENABLE` | Resumes use of the cache. |
> | `D3D12_SHADER_CACHE_CONTROL_FLAG_CLEAR` | Any existing contents of the cache should be deleted. |

<!-- d3d12-review-alert:end:shader-cache:semantics-D3D12_SHADER_CACHE_CONTROL_FLAGS:0:modified:migration-72dfe6400df809bb-0 -->

<a id="session-identity"></a>

### Session identity, limits and concurrency

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:0:authored:edit-11 -->The identifier and version rules below apply to `MEMORY` and `DISK`. For
`FILE` and `REGISTERED`, see [Database files and registered components](#psdb-files).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:0:authored:edit-11 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:session-identity:0:authored:migration-9c438063af99f586-0 -->The executable owns the application cache namespace; equal `Identifier` values
do not make caches a cross-application interchange format. Sessions in one process
with the same effective cache identity share storage. `DRIVER_VERSIONED` adds
adapter/driver identity, while `Version` remains an additional application constraint.
The active-session version mismatch rule prevents silently clearing a cache still
opened by another session.<!-- d3d12-review-inline:end:shader-cache:session-identity:0:authored:migration-9c438063af99f586-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:session-identity:1:authored:migration-a4ba106d5584bc20-0 -->An additional session for a live cache does not update its descriptor.
Reopening the cache neither resizes it nor turns an existing memory cache into
a disk cache. Changing capacity fields while reusing the cache's identity does
not create independent storage. A different `Identifier` selects independent
storage. The `DXGI_ERROR_ALREADY_EXISTS` rule covers a `Version` mismatch,
not every descriptor difference.<!-- d3d12-review-inline:end:shader-cache:session-identity:1:authored:migration-a4ba106d5584bc20-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:session-identity:2:authored:migration-96642cf79f6d7c9d-0 -->Individual operations on shared cache storage can synchronize internally, but
a size query followed by a data retrieval is not one atomic operation.<!-- d3d12-review-inline:end:shader-cache:session-identity:2:authored:migration-96642cf79f6d7c9d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:session-identity:3:authored:migration-e36f64d7860d742b-0 -->In `MEMORY` mode, eviction follows the in-memory cache's byte size policy.
A store that cannot fit within the applicable byte size policy can return
`DXGI_ERROR_CACHE_FULL`. In `DISK` mode, `MaximumInMemoryCacheSizeBytes` and
the ignored entry count field do not promise a separate application-controlled
temporary key/value cache or LRU coverage of all values. Deletion or clearing
can invalidate an entry between a size query and the subsequent data lookup.<!-- d3d12-review-inline:end:shader-cache:session-identity:3:authored:migration-e36f64d7860d742b-0 --></ins>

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

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:6:authored:edit-18 -->[out] `TRUE` if the device supports explicitly selecting a precompiled shader
database (PSDB). To open a `FILE` or `REGISTERED` session or select any
non-null session for precompiled lookup, the application must also configure an
[application identity](state-object-databases-and-identity.md#id3d12applicationidentity-setapplicationidentity)
before creating the device. Automatic registration discovery and executable
name fallback do not supply this input.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:6:authored:edit-18 --></ins>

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

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:8:authored:edit-19 -->For `MEMORY`, use the identifier, in-memory limits, version and flags of
[D3D12_SHADER_CACHE_SESSION_DESC](#d3d12-shader-cache-session-desc).
Only `DRIVER_VERSIONED` and `USE_WORKING_DIR` bits are permitted.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:8:authored:edit-19 --></ins>

`Disk`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:9:authored:edit-19 -->For `DISK`, the same common fields apply. `MaximumValueFileSizeBytes` is
a 64-bit limit. A non-null `pDirectory` specifies the cache directory,
requires `SESSION_DESC1` support and excludes `USE_WORKING_DIR`.
The [disk flags](#d3d12-shader-cache-flags) also allow read-only access,
opening existing caches only, trimming and reservation.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:9:authored:edit-19 --></ins>

`Registered`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:10:authored:edit-19 -->For `REGISTERED`, supply a [component name](#psdb-files).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:10:authored:edit-19 --></ins>

`File`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:11:authored:edit-19 -->For `FILE`, supply a [file description](#psdb-files).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:11:authored:edit-19 --></ins>

<a id="psdb-files"></a>

### Database files and registered components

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

`pComponentName`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:12:authored:edit-20 -->Supply a non-null name for a component registered for this application.
The runtime resolves the component's [precompiled cache path](shader-cache-registration.md#id3dshadercachecomponent-getprecompiledcachepath)
for the current adapter family. The name `default` is reserved for
[automatic discovery](runtime-cache-discovery.md#default-discovery).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:12:authored:edit-20 --></ins>

#### Registered component flags

`Flags`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:13:authored:edit-20 -->Must be `D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAG_NONE`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:13:authored:edit-20 --></ins>

#### File description array

`pDescs`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:14:authored:edit-20 -->Points to `NumDescs` file descriptions. The application must supply one
description with a non-null `pPath`. The application must not name the
file registered for `default` for this adapter family.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:14:authored:edit-20 --></ins>

`NumDescs`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:15:authored:edit-20 -->Must be 1.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:15:authored:edit-20 --></ins>

`Types`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:16:authored:edit-20 -->Must be `D3D12_CACHE_VALUE_TYPE_FLAGS_OBJECT_CODE | D3D12_CACHE_VALUE_TYPE_FLAGS_METADATA`.
Both kinds reside in the same file.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:16:authored:edit-20 --></ins>

`MaximumSizeBytes`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:17:authored:edit-20 -->Maximum file size in bytes. Both this field and `Disk.MaximumValueFileSizeBytes`
accept zero for the default and have an upper bound of `1073741823 * 4096`
bytes.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:17:authored:edit-20 --></ins>

#### File flags

`Flags`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:18:authored:edit-20 -->`NONE` allows creation. `OPEN_EXISTING_ONLY` requires an existing file.
`READ_ONLY` also requires an existing file and excludes `ALLOW_CACHE_RESET`,
`TRIM_WHEN_FULL` and `RESERVE_MAXIMUM_SIZE`. For both disk and file modes,
trimming and reservation require their corresponding [support bits](#cache-support)
and writable access. Reservation also requires a nonzero size limit.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:18:authored:edit-20 --></ins>

#### Compatibility

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:19:authored:edit-20 -->Read-only opens use the [read-only compatibility checks](runtime-cache-discovery.md#compatibility).
For a read-only `FILE` or `REGISTERED` session, missing or incompatible
identity metadata causes the open to fail with `DXGI_ERROR_CACHE_CORRUPT`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:19:authored:edit-20 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:20:authored:edit-20 -->A writable `FILE` session requires an exact adapter family match, the
driver's maximum ABI version and a matching application name and full
application profile version for either the resolved or registered identity.
For existing incompatible identity metadata, the open fails with
`DXGI_ERROR_CACHE_CORRUPT` unless `ALLOW_CACHE_RESET` permits the runtime to
clear and initialize the file. Missing identity metadata can cause a writable
file to be cleared and initialized even without that flag.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:20:authored:edit-20 --></ins>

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

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:21:authored:edit-21 -->Opens or creates a cache session. `FILE` and `REGISTERED` require
[explicit PSDB support and application identity](#explicit-psdbs).
Opening a session does not select it for object creation.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:21:authored:edit-21 --></ins>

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

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:standalone-621:1:authored:description -->[in] A non-null description of a `DISK` or `FILE` cache. The application
must not set `D3D12_SHADER_CACHE_FLAG_READ_ONLY` in `Disk.Flags` or
`D3D12_SHADER_CACHE_SESSION_FILE_FLAG_READ_ONLY` in `File.Flags`.
For `FILE`, the [file description](#psdb-files) requirements apply.<!-- d3d12-review-inline:end:shader-delivery-and-caching:standalone-621:1:authored:description --></ins>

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

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device9-CreateShaderCacheSession-parameters:1 -->`pDesc`<!-- d3d12-review-inline:end:shader-cache:ID3D12Device9-CreateShaderCacheSession-parameters:1 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:requirements-20261218:0:modified:description -->[in] A required pointer to the [shader cache session description](#d3d12-shader-cache-session-desc). The application need not retain the description after the call.<!-- d3d12-review-inline:end:shader-delivery-and-caching:requirements-20261218:0:modified:description --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device9-CreateShaderCacheSession-parameters:3 -->`riid`<!-- d3d12-review-inline:end:shader-cache:ID3D12Device9-CreateShaderCacheSession-parameters:3 --></ins>

[in] The globally unique identifier (`GUID`) for the shader cache session interface.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device9-CreateShaderCacheSession-parameters:5 -->`ppvSession`<!-- d3d12-review-inline:end:shader-cache:ID3D12Device9-CreateShaderCacheSession-parameters:5 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:requirements-20261218:0:modified:session-output -->[out, optional] On successful creation, receives a pointer to the [`ID3D12ShaderCacheSession`](#cache-sessions) interface that owns the session. If descriptor validation fails, the method may leave the output unchanged.<!-- d3d12-review-inline:end:shader-delivery-and-caching:requirements-20261218:0:modified:session-output --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:requirements-20261218:0:modified:cache-results -->The method returns `S_OK` when it opens a session. If `ppvSession` is null, the method validates the description and returns `S_FALSE` on success without opening a session. This check stops before querying `riid` and does not test disk access, version compatibility or allocation.<!-- d3d12-review-inline:end:shader-delivery-and-caching:requirements-20261218:0:modified:cache-results --></ins>

<!-- d3d12-review-context:begin:shader-delivery-and-caching:requirements-20261218:0:modified:cache-errors -->
- `E_INVALIDARG`: The identifier is null or reserved, the mode is invalid or the flags contain undefined bits.
- `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`: Application-managed caching is disabled.
- `DXGI_ERROR_ALREADY_EXISTS`: An existing cache with this [identifier](#d3d12-shader-cache-session-desc) has an incompatible version while sessions remain open.

Other failures follow the [D3D12 return code contract](devices-and-capabilities.md#api-result-codes).
<!-- d3d12-review-context:end:shader-delivery-and-caching:requirements-20261218:0:modified:cache-errors -->

<a id="id3d12shadercachesession-findvalue"></a>

### ID3D12ShaderCacheSession::FindValue

#### Declaration

```cpp
HRESULT FindValue(const void* pKey, UINT KeySize, void* pValue, UINT* pValueSize);
```

#### Behavior

Looks up an entry in the cache whose key exactly matches the provided key.

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-FindValue-parameters:1 -->`pKey`<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-FindValue-parameters:1 --></ins>

[in] The key of the entry to look up.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-FindValue-parameters:3 -->`KeySize`<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-FindValue-parameters:3 --></ins>

[in] The size of the key, in bytes.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-FindValue-parameters:5 -->`pValue`<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-FindValue-parameters:5 --></ins>

[out, optional] A pointer to a memory block that receives the cached entry.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-FindValue-parameters:7 -->`pValueSize`<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-FindValue-parameters:7 --></ins>

[in, out] A pointer to a `UINT` that receives the size of the cached entry, in bytes.

#### Return values

If the function succeeds, it returns `S_OK`. Otherwise, it returns an [`HRESULT` error code](devices-and-capabilities.md#api-result-codes).

|Return value|Description|
| --- | --- |
| `DXGI_ERROR_CACHE_HASH_COLLISION` | There's an entry with the same hash as the provided key, but the key doesn't exactly match. |
| `DXGI_ERROR_NOT_FOUND` | The entry isn't present. |

#### Buffer and lookup contract

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-FindValue:0:authored:migration-d8476c3ca9f20db5-0 -->`pKey` and `pValueSize` must be non-null, and `KeySize` must be nonzero;
invalid arguments return `E_INVALIDARG`.
The caller owns the key and output buffers.<!-- d3d12-review-inline:end:shader-cache:contract-FindValue:0:authored:migration-d8476c3ca9f20db5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-FindValue:1:authored:migration-a055b451bd8831ee-0 -->On a successful lookup, null `pValue` queries the required size and returns
`S_OK`. The application must initialize `*pValueSize`
before the call. With non-null `pValue`,
the input `*pValueSize` is the writable capacity in bytes. The method writes
the required size to `*pValueSize`. If capacity is too small it returns
`DXGI_ERROR_MORE_DATA` without copying the value. With adequate capacity it
copies the complete value and returns `S_OK`.<!-- d3d12-review-inline:end:shader-cache:contract-FindValue:1:authored:migration-a055b451bd8831ee-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-FindValue:2:authored:migration-65064df651f520c0-0 -->If the lookup fails before a value is obtained, the application must not
interpret `*pValueSize` or the output buffer contents as returned cache data.
The method does not necessarily zero them. Disabled caching returns
`DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`; allocation or corrupt-cache failures
can also occur. A successful size query does not pin the entry or make a
subsequent lookup atomic with it.<!-- d3d12-review-inline:end:shader-cache:contract-FindValue:2:authored:migration-65064df651f520c0-0 --></ins>

<a id="id3d12shadercachesession-storevalue"></a>

### ID3D12ShaderCacheSession::StoreValue

#### Declaration

```cpp
HRESULT StoreValue(const void* pKey, UINT KeySize, const void* pValue, UINT ValueSize);
```

#### Behavior

Adds an entry to the cache.

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-StoreValue-parameters:1 -->`pKey`<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-StoreValue-parameters:1 --></ins>

[in] The key of the entry to add.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-StoreValue-parameters:3 -->`KeySize`<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-StoreValue-parameters:3 --></ins>

[in] The size of the key, in bytes.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-StoreValue-parameters:5 -->`pValue`<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-StoreValue-parameters:5 --></ins>

[in] A pointer to a memory block containing the entry to add.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-StoreValue-parameters:7 -->`ValueSize`<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-StoreValue-parameters:7 --></ins>

[in] The size of the entry to add, in bytes.

#### Return values

If the function succeeds, it returns `S_OK`. Otherwise, it returns an [`HRESULT` error code](devices-and-capabilities.md#api-result-codes).

|Return value|Description|
| --- | --- |
| `DXGI_ERROR_ALREADY_EXISTS` | There's an entry with the same key. |
| `DXGI_ERROR_CACHE_HASH_COLLISION` | There's an entry with the same hash as the provided key, but the key doesn't match. |
| `DXGI_ERROR_CACHE_FULL` | Adding this entry would cause the cache to become larger than its maximum size. |

#### Buffer ownership and bounds

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-StoreValue:0:authored:migration-86199426e5daa787-0 -->`pKey` and `pValue` must be non-null; `KeySize` and `ValueSize` must be
nonzero. These invalid arguments return `E_INVALIDARG`.
Cache storage and metadata limits may reject an entry before either size reaches
`UINT_MAX`.<!-- d3d12-review-inline:end:shader-cache:contract-StoreValue:0:authored:migration-86199426e5daa787-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-StoreValue:1:authored:migration-628f4fe4e127c9d6-0 -->The cache consumes the key and value bytes during the call. The application may
reuse its input buffers after the call returns. Stores do not replace an existing key's value.
Disabled caching returns `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`; allocation failure
can return `E_OUTOFMEMORY`.<!-- d3d12-review-inline:end:shader-cache:contract-StoreValue:1:authored:migration-628f4fe4e127c9d6-0 --></ins>

<a id="id3d12shadercachesession-setdeleteondestroy"></a>

### ID3D12ShaderCacheSession::SetDeleteOnDestroy

#### Declaration

```cpp
void SetDeleteOnDestroy();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:3:modified:edit-15 -->The method has no effect on a read-only session. For a writable session, the runtime clears the cache when all corresponding session objects have been destroyed.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:3:modified:edit-15 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-SetDeleteOnDestroy-description:2 -->See [`D3D12_SHADER_CACHE_MODE`](#d3d12-shader-cache-mode).<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-SetDeleteOnDestroy-description:2 --></ins>

#### Shared lifetime

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-SetDeleteOnDestroy:0:authored:migration-656b360c730f5f15-0 -->For a writable session, the request applies to the underlying cache, not only to this session.<!-- d3d12-review-inline:end:shader-cache:contract-SetDeleteOnDestroy:0:authored:migration-656b360c730f5f15-0 --></ins>

<a id="id3d12shadercachesession-getdesc"></a>

### ID3D12ShaderCacheSession::GetDesc

#### Declaration

```cpp
D3D12_SHADER_CACHE_SESSION_DESC GetDesc();
```

#### Behavior

Retrieves the <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-GetDesc-description:1:modified:source-59ab152e9329bbfd-0-0 -->resolved description of<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-GetDesc-description:1:modified:source-59ab152e9329bbfd-0-0 --></ins> the cache session.

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12ShaderCacheSession-GetDesc-returns:1 -->A [`D3D12_SHADER_CACHE_SESSION_DESC`](#d3d12-shader-cache-session-desc) structure representing the resolved description of the cache session.<!-- d3d12-review-inline:end:shader-cache:ID3D12ShaderCacheSession-GetDesc-returns:1 --></ins>

#### Descriptor reflection

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-GetDesc:1:authored:migration-826f5461c195abae-0 -->The returned description reports resolved inputs, including the cache size
policy, so it can differ from the creation description. The byte size fields
report resolved values. When a resolved byte size exceeds the range of the
legacy `UINT` field, `GetDesc` returns `UINT_MAX` for that field. This
saturation does not limit the effective policy to that value.
`MaximumInMemoryCacheEntries` echoes the supplied value for ABI compatibility.<!-- d3d12-review-inline:end:shader-cache:contract-GetDesc:1:authored:migration-826f5461c195abae-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:2:authored:edit-14 -->For `FILE` and `REGISTERED`, `GetDesc` reports the original mode, `GUID_NULL`
as the identifier, `DRIVER_VERSIONED` as the flags and zero for the version
and entry count limit. The legacy description contains neither the file path
nor the component name.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:2:authored:edit-14 --></ins>

### ID3D12ShaderCacheSession1

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:30:authored:edit-23 -->`ID3D12ShaderCacheSession1` extends `ID3D12ShaderCacheSession` with typed
access, statistics and trimming. The application can use the interface
returned by [CreateShaderCacheSession1](#create-session1) as a
[PSDB subobject](#psdb-subobject) or the
[device default](runtime-cache-discovery.md#set-default-psdb).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:30:authored:edit-23 --></ins>

#### Typed cache entries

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

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:32:authored:edit-24 -->Looks up the requested value types for a key.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:32:authored:edit-24 --></ins>

#### Parameters

`pValueKey`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:33:authored:edit-24 -->[in] The key to look up.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:33:authored:edit-24 --></ins>

`pTypedValues`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:34:authored:edit-24 -->[in, out] Array of requests. Supply each type and buffer capacity. The method reports the value size in `ValueSize`. To query a size, pass zero for `ValueSize` and null for `pValue` with no allocation callback.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:34:authored:edit-24 --></ins>

`NumTypedValues`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:35:authored:edit-24 -->Number of requests. Zero tests only for the key and permits a null array.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:35:authored:edit-24 --></ins>

`pCallbackFunc`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:36:authored:edit-24 -->[in, optional] Allocation callback for retrieved values.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:36:authored:edit-24 --></ins>

`pContext`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:37:authored:edit-24 -->[in, out, optional] Context passed to the allocator.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:37:authored:edit-24 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:38:authored:edit-24 -->The method returns `S_OK` for a successful probe or lookup,
`DXGI_ERROR_NOT_FOUND` for a miss, `DXGI_ERROR_MORE_DATA` for insufficient
buffer capacity. Invalid keys,
arrays or types return `E_INVALIDARG`. An unavailable session returns
`DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`. Cache errors can propagate.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:38:authored:edit-24 --></ins>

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

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:41:authored:edit-25 -->[in] A required array of typed input values.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:41:authored:edit-25 --></ins>

`NumTypedValues`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:42:authored:edit-25 -->The nonzero number of values.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:42:authored:edit-25 --></ins>

`Flags`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:43:authored:edit-25 -->`NONE` requests an ordinary insertion. `OVERWRITE` permits replacement. `DO_NOT_EVICT` requests protection of the stored entry from eviction. Without the corresponding [support bits](#cache-support), the cache can perform an ordinary insertion instead.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:43:authored:edit-25 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:44:authored:edit-25 -->The method returns `S_OK` on success. Invalid key, array, type or flag
arguments return `E_INVALIDARG`. A duplicate key can return
`DXGI_ERROR_ALREADY_EXISTS`. Space and allocation failures can return
`DXGI_ERROR_CACHE_FULL` and `E_OUTOFMEMORY`, respectively. An unavailable
session returns `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:44:authored:edit-25 --></ins>

### ID3D12ShaderCacheSession1::GetSessionInfo

#### Declaration

```cpp
HRESULT GetSessionInfo(D3D12_SHADER_CACHE_SESSION_INFO* pInfo);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:45:authored:edit-26 -->Reports cache storage usage and eviction statistics.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:45:authored:edit-26 --></ins>

#### Parameters

`pInfo`

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:46:authored:edit-26 -->[out] Receives the current, maximum and reserved sizes in bytes, entry
count and lifetime eviction count. `MaximumSizeBytes` is the in-memory
limit for `MEMORY` and the file size limit for a disk-backed cache.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:46:authored:edit-26 --></ins>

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

<a id="id3d12device9-shadercachecontrol"></a>

### ID3D12Device9::ShaderCacheControl

#### Declaration

```cpp
HRESULT ShaderCacheControl(D3D12_SHADER_CACHE_KIND_FLAGS Kinds, D3D12_SHADER_CACHE_CONTROL_FLAGS Control);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device9-ShaderCacheControl-description:1 -->Modifies the behavior of caches used internally by D3D12 or by the driver.
`CLEAR` alone is permitted without developer mode when
`D3D12_SHADER_CACHE_SUPPORT_SHADER_CONTROL_CLEAR` is reported.
`ENABLE` and `DISABLE` require developer mode, including when combined with
`CLEAR`. See [Control scope and failure ordering](#cache-control-scope).<!-- d3d12-review-inline:end:shader-cache:ID3D12Device9-ShaderCacheControl-description:1 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device9-ShaderCacheControl-parameters:1 -->`Kinds`<!-- d3d12-review-inline:end:shader-cache:ID3D12Device9-ShaderCacheControl-parameters:1 --></ins>

[in] The caches to modify. Any one of these caches may or may not exist.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device9-ShaderCacheControl-parameters:3 -->`Control`<!-- d3d12-review-inline:end:shader-cache:ID3D12Device9-ShaderCacheControl-parameters:3 --></ins>

[in] The way in which to modify the caches. You can't pass both `DISABLE` and `ENABLE` at the same time; and you must pass at least one flag.

#### Return values

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-ShaderCacheControl:0:authored:migration-3f71e9e08706f3eb-0 -->`Kinds` must contain at least one defined kind bit. `Control` must contain at
least one defined control bit and must not combine `ENABLE` with `DISABLE`.
`CLEAR` may accompany either `ENABLE` or `DISABLE`, or be used by itself.
Unrecognized bits, empty masks, enabling an already-enabled selected kind or
disabling an already-disabled selected kind return `E_INVALIDARG`.
Successful processing returns `S_OK`; operating-system failures can propagate.
Enabling/disabling caches without developer mode returns
`DXGI_ERROR_SDK_COMPONENT_MISSING`.<!-- d3d12-review-inline:end:shader-cache:contract-ShaderCacheControl:0:authored:migration-3f71e9e08706f3eb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-ShaderCacheControl:1:authored:migration-42fcd63ecba5acce-0 -->`D3D12_SHADER_CACHE_SUPPORT_SHADER_CONTROL_CLEAR` does not guarantee that a
selected cache exists or that a driver-managed cache obeys a control hint.<!-- d3d12-review-inline:end:shader-cache:contract-ShaderCacheControl:1:authored:migration-42fcd63ecba5acce-0 --></ins>

<a id="cache-control-scope"></a>

#### Scope and failure ordering

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:4:authored:edit-17 -->`CLEAR` skips read-only sessions. Disabling a cache kind makes its sessions unavailable
for lookup. It does not replace the [selected session](runtime-cache-discovery.md#psdb-selection).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:4:authored:edit-17 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:control-scope-and-failures:0:authored:migration-f039600a538dc362-0 -->Enable/disable state belongs to the device on which `ShaderCacheControl` is
called. It is not a process-global disable switch. The call does not change
another device's enable/disable mask. Active application session clearing covers
sessions belonging to the current device. On-disk cleanup can additionally reach
ordinary caches in the application's cache namespace. A clear can therefore
affect backing data shared with other sessions or devices without changing
those devices' enable/disable state. Driver-managed control is a hint supplied
through the current device, not an all-device or all-adapter control guarantee.<!-- d3d12-review-inline:end:shader-cache:control-scope-and-failures:0:authored:migration-f039600a538dc362-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:control-scope-and-failures:1:authored:migration-be93c1d45203d1bf-0 -->A combined control request is not transactional. After successful validation,
`ENABLE` or `DISABLE` changes the current device's selected state before any
requested clear. A later clear failure can return an error after that state
change or after some caches have been cleared. There is no rollback or
all-kinds-atomic clearing guarantee; later selected caches or the driver hint
need not have been processed when an earlier clear fails. An error from a
combined operation does not imply that enable/disable state is unchanged.<!-- d3d12-review-inline:end:shader-cache:control-scope-and-failures:1:authored:migration-be93c1d45203d1bf-0 --></ins>

<a id="pipeline-libraries"></a>

## Supported legacy pipeline libraries

<ins><!-- d3d12-review-inline:begin:shader-cache:library-model:0:authored:migration-83af036ca1550e7b-0 -->A pipeline library groups compatible PSOs and serializes their cache data.
Loading a PSO from a library requires its complete PSO description.<!-- d3d12-review-inline:end:shader-cache:library-model:0:authored:migration-83af036ca1550e7b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:52:authored:edit-40 -->[LoadGraphicsPipeline](#id3d12pipelinelibrary-loadgraphicspipeline),
[LoadComputePipeline](#id3d12pipelinelibrary-loadcomputepipeline) and
[LoadPipeline](#id3d12pipelinelibrary1-loadpipeline) use
[PSDB selection](runtime-cache-discovery.md#psdb-selection) when creating
a new PSO. Only `LoadPipeline` accepts a stream with a `PSDB` subobject.
The runtime validates that selection even on reuse. It does not include
it in the description match or change the association of a reused PSO.<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:52:authored:edit-40 --></ins>

<a id="library-thread-safety"></a>

### Library thread safety

The pipeline library is thread-safe to use, and will internally synchronize as necessary, with one exception: multiple threads loading the same PSO (via [**LoadComputePipeline**](#id3d12pipelinelibrary-loadcomputepipeline),
[**LoadGraphicsPipeline**](#id3d12pipelinelibrary-loadgraphicspipeline), or [**LoadPipeline**](#id3d12pipelinelibrary1-loadpipeline)) should synchronize themselves, as this act may modify the state of that pipeline within the library in a non-thread-safe manner.

<a id="id3d12device1-createpipelinelibrary"></a>

### ID3D12Device1::CreatePipelineLibrary

#### Declaration

```cpp
HRESULT CreatePipelineLibrary(const void *pLibraryBlob, SIZE_T BlobLength, REFIID riid, void** ppPipelineLibrary);
```

#### Behavior

Creates a cached pipeline library. For pipeline state objects (PSOs) that are expected to share data together, grouping them into a library before serializing them means that there's less overhead due to metadata, as well as the opportunity to avoid redundant or duplicated data being written to disk.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-description:2 -->You can query for `ID3D12PipelineLibrary` support with **[`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport)**, with **[`D3D12_FEATURE_SHADER_CACHE`](devices-and-capabilities.md#d3d12_feature_data_shader_cache)** and **[`D3D12_FEATURE_DATA_SHADER_CACHE`](devices-and-capabilities.md#d3d12_feature_data_shader_cache)**. If the `SupportFlags` member of **[`D3D12_FEATURE_DATA_SHADER_CACHE`](devices-and-capabilities.md#d3d12_feature_data_shader_cache)** contains the flag **[`D3D12_SHADER_CACHE_SUPPORT_LIBRARY`](#d3d12-shader-cache-support-flags)**, the `ID3D12PipelineLibrary` interface is supported. If not, then `DXGI_ERROR_UNSUPPORTED` will always be returned when this function is called.<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-description:2 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-parameters:1 -->`pLibraryBlob`<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-parameters:1 --></ins>

[in] If the input library blob is empty, then the initial content of the library is empty. If the input library blob is not empty, then it is validated for integrity, parsed, and the pointer is stored. The pointer provided as input to this method must remain valid for the lifetime of the object returned. For efficiency reasons, the data is not copied.

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-CreatePipelineLibrary:0:authored:migration-270fa54fdc9d8411-0 -->With `BlobLength == 0`, no input bytes are consumed. For nonzero length,
`pLibraryBlob` must point to that many readable, unchanging bytes.<!-- d3d12-review-inline:end:shader-cache:contract-CreatePipelineLibrary:0:authored:migration-270fa54fdc9d8411-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-CreatePipelineLibrary:2:authored:migration-5daca4e7085387be-0 -->The serialized format is opaque, runtime/driver/hardware-specific and not a
portable shader or standalone PSO description.<!-- d3d12-review-inline:end:shader-cache:contract-CreatePipelineLibrary:2:authored:migration-5daca4e7085387be-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-parameters:3 -->`BlobLength`<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-parameters:3 --></ins>

[in] Specifies the length of `pLibraryBlob` in bytes.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-parameters:5 -->`riid`<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-parameters:5 --></ins>

[in] Specifies a unique `REFIID` for the [`ID3D12PipelineLibrary`](#pipeline-libraries) object. Typically set this and the following parameter with the macro `IID_PPV_ARGS(&Library)`, where **Library** is the name of the object.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-parameters:7 -->`ppPipelineLibrary`<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-parameters:7 --></ins>

[out, optional] Returns a pointer to the created library.

#### Return values

If the function succeeds, it returns `S_OK`. Otherwise, it returns an [`HRESULT` error code](devices-and-capabilities.md#api-result-codes), including `E_INVALIDARG` if the blob is corrupted or unrecognized, `D3D12_ERROR_DRIVER_VERSION_MISMATCH` if the provided data came from an old driver or runtime, and `D3D12_ERROR_ADAPTER_NOT_FOUND` if the data came from different hardware.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-returns:2 -->If you pass `nullptr` for `ppPipelineLibrary` then the runtime still performs the validation of the blob but avoids creating the actual library and returns `S_FALSE` if the library would have been created.<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-returns:2 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-CreatePipelineLibrary:1:authored:migration-b1b2918e5e1e732c-0 -->Malformed or truncated blobs also return `E_INVALIDARG`. No public fixed
minimum valid blob length is exposed. Machine incompatibility can return
`D3D12_ERROR_DRIVER_VERSION_MISMATCH`.<!-- d3d12-review-inline:end:shader-cache:contract-CreatePipelineLibrary:1:authored:migration-b1b2918e5e1e732c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-CreatePipelineLibrary:3:authored:migration-7fa57f4d29e999f6-0 -->The null output probe stops before querying the returned object for `riid`.
Its success does not establish that the requested interface is supported.<!-- d3d12-review-inline:end:shader-cache:contract-CreatePipelineLibrary:3:authored:migration-7fa57f4d29e999f6-0 --></ins>

#### Remarks

A pipeline library enables the following operations.

- <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:2:modified:section-pass-store -->Adding pipeline state objects (PSOs) to an existing library object (refer to [StorePipeline](#id3d12pipelinelibrary-storepipeline)).<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:2:modified:section-pass-store --></ins>
- <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:2:modified:section-pass-serialize -->Serializing a PSO library into a contiguous block of memory for disk storage (refer to [Serialize](#id3d12pipelinelibrary-serialize)).<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:2:modified:section-pass-serialize --></ins>
- <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:2:modified:section-pass-open -->De-serializing a PSO library from persistent storage (this is handled by **CreatePipelineLibrary**).<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:2:modified:section-pass-open --></ins>
- <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:2:modified:section-pass-load -->Retrieving individual PSOs from the library (refer to [LoadComputePipeline](#id3d12pipelinelibrary-loadcomputepipeline) and [LoadGraphicsPipeline](#id3d12pipelinelibrary-loadgraphicspipeline)).<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:2:modified:section-pass-load --></ins>

At no point in the lifecycle of a pipeline library is there duplication between PSOs with identical sub-components.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:4 -->A recommended solution for managing the lifetime of the provided pointer while only having to ref-count the returned interface is to leverage [`ID3D12Object::SetPrivateDataInterface`](devices-and-capabilities.md#id3d12object-setprivatedatainterface), and use an object which implements `IUnknown`, and frees the memory when the ref-count reaches 0.<!-- d3d12-review-inline:end:shader-cache:ID3D12Device1-CreatePipelineLibrary-remarks:4 --></ins>

#### Examples

See the [Direct3D 12 pipeline state cache sample](https://github.com/microsoft/DirectX-Graphics-Samples/tree/master/Samples/Desktop/D3D12PipelineStateCache).

<a id="id3d12pipelinelibrary-storepipeline"></a>

### ID3D12PipelineLibrary::StorePipeline

#### Declaration

```cpp
HRESULT StorePipeline(LPCWSTR pName, ID3D12PipelineState *pPipeline);
```

#### Behavior

Adds the input PSO to an internal database with the corresponding name.

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-StorePipeline-parameters:1 -->`pName`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-StorePipeline-parameters:1 --></ins>

[in, optional] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-StorePipeline-parameters:2 -->Specifies a unique name for the PSO in the library. Overwriting is not supported.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-StorePipeline-parameters:2 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-StorePipeline-parameters:3 -->`pPipeline`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-StorePipeline-parameters:3 --></ins>

[in] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-StorePipeline-parameters:4 -->Specifies the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) to add.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-StorePipeline-parameters:4 --></ins>

#### Return values

This method returns an `HRESULT` success or error code, including `E_INVALIDARG` if the name already exists, `E_OUTOFMEMORY` if unable to allocate storage in the library.

#### Names and object lifetime

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-StorePipeline:0:authored:migration-2e3ae540dcf3da06-0 -->PSO entry names are null-terminated
wide strings, case-sensitive and unique within the library. An empty string is
a name. Null `pName` uses the PSO's previously assigned object name. If no name
exists, the call returns `E_INVALIDARG`. See [`ID3D12Object::SetName`](diagnostics.md#id3d12object-setname).<!-- d3d12-review-inline:end:shader-cache:contract-StorePipeline:0:authored:migration-2e3ae540dcf3da06-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-StorePipeline:1:authored:migration-7f32b2fe7f694a64-0 -->`pPipeline` must be a valid PSO belonging to the library's device. The
application need not retain the name string after the call.
The library retains the stored PSO information/reference, so releasing the
application's PSO reference does not invalidate the library entry. Renaming the
PSO afterward does not rename an existing library entry.<!-- d3d12-review-inline:end:shader-cache:contract-StorePipeline:1:authored:migration-7f32b2fe7f694a64-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-failed-store-mapping:0:authored:migration-862ec2921c2c865c-0 -->A failed `StorePipeline` must leave the library's application-visible
name/entry mapping unchanged. This requirement concerns that mapping, not
rollback of every private driver allocation or cache side effect.<!-- d3d12-review-inline:end:shader-cache:PL-failed-store-mapping:0:authored:migration-862ec2921c2c865c-0 --></ins>

<a id="id3d12pipelinelibrary-loadgraphicspipeline"></a>

### ID3D12PipelineLibrary::LoadGraphicsPipeline

#### Declaration

```cpp
HRESULT LoadGraphicsPipeline(LPCWSTR pName, const D3D12_GRAPHICS_PIPELINE_STATE_DESC* pDesc, REFIID riid, void** ppPipelineState);
```

#### Behavior

Retrieves the requested PSO from the library.

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:1 -->`pName`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:1 --></ins>

[in] The unique name of the PSO.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:3 -->`pDesc`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:3 --></ins>

[in] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:4 -->Specifies a description of the required PSO in a [`D3D12_GRAPHICS_PIPELINE_STATE_DESC`](pipeline-state.md#graphics-description) structure. This input description is matched against the data in the current library database, and stored in order to prevent duplication of PSO contents.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:4 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:5 -->`riid`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:5 --></ins>

[in] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:6 -->Specifies a `REFIID` for the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object. Typically set this, and the following parameter, with the macro `IID_PPV_ARGS(&PSO1)`, where `PSO1` is the name of the object.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:6 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:7 -->`ppPipelineState`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadGraphicsPipeline-parameters:7 --></ins>

[out] Specifies a pointer that will reference the returned PSO.

#### Return values

This method returns an `HRESULT` success or error code, which can include `E_INVALIDARG` if the name doesn’t exist, or if the input description doesn’t match the data in the library, and `E_OUTOFMEMORY` if unable to allocate the return PSO.

#### Description, references and concurrency

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-LoadGraphicsPipeline:0:authored:migration-435b108482f8421c-0 -->`pName` and `pDesc` are required. Names are case-sensitive.
A same-name entry of another pipeline kind does not satisfy a graphics load.
See [Graphics descriptions](pipeline-state.md#graphics-description) and [Creation validation](pipeline-state.md#creation-validation).<!-- d3d12-review-inline:end:shader-cache:contract-LoadGraphicsPipeline:0:authored:migration-435b108482f8421c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-LoadGraphicsPipeline:1:authored:migration-b575809912170db1-0 -->`ppPipelineState` is a required output for the requested `riid` interface.
Successful load returns a COM reference owned by the caller. It may refer to a
PSO already retained by the library. The caller must release its reference.
See [Library thread safety](#library-thread-safety).<!-- d3d12-review-inline:end:shader-cache:contract-LoadGraphicsPipeline:1:authored:migration-b575809912170db1-0 --></ins>

<a id="id3d12pipelinelibrary-loadcomputepipeline"></a>

### ID3D12PipelineLibrary::LoadComputePipeline

#### Declaration

```cpp
HRESULT LoadComputePipeline(LPCWSTR pName, const D3D12_COMPUTE_PIPELINE_STATE_DESC* pDesc, REFIID riid, void** ppPipelineState);
```

#### Behavior

Retrieves the requested PSO from the library.

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:1 -->`pName`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:1 --></ins>

[in] The unique name of the PSO.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:3 -->`pDesc`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:3 --></ins>

[in] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:4 -->Specifies a description of the required PSO in a [`D3D12_COMPUTE_PIPELINE_STATE_DESC`](pipeline-state.md#compute-description) structure. This input description is matched against the data in the current library database, and stored in order to prevent duplication of PSO contents.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:4 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:5 -->`riid`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:5 --></ins>

[in] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:6 -->Specifies a `REFIID` for the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object. Typically set this, and the following parameter, with the macro `IID_PPV_ARGS(&PSO1)`, where `PSO1` is the name of the object.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:6 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:7 -->`ppPipelineState`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-LoadComputePipeline-parameters:7 --></ins>

[out] Specifies a pointer that will reference the returned PSO.

#### Return values

This method returns an `HRESULT` success or error code, which can include `E_INVALIDARG` if the name doesn’t exist, or if the input description doesn’t match the data in the library, and `E_OUTOFMEMORY` if unable to allocate the return PSO.

#### Description, references and concurrency

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-LoadComputePipeline:0:authored:migration-877c7dc95a8e1fb2-0 -->`pName` and `pDesc` are required. Names are case-sensitive. A same-name
entry of another pipeline kind does not satisfy a compute load.
See [Compute descriptions](pipeline-state.md#compute-description) and [Creation validation](pipeline-state.md#creation-validation).<!-- d3d12-review-inline:end:shader-cache:contract-LoadComputePipeline:0:authored:migration-877c7dc95a8e1fb2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-LoadComputePipeline:1:authored:migration-b85b61b6be268a7a-0 -->`ppPipelineState` is a required output for the requested `riid` interface.
Successful load returns a COM reference owned by the caller. It may refer to a
PSO already retained by the library. The caller must release its reference.
See [Library thread safety](#library-thread-safety).<!-- d3d12-review-inline:end:shader-cache:contract-LoadComputePipeline:1:authored:migration-b85b61b6be268a7a-0 --></ins>

<a id="id3d12pipelinelibrary1-loadpipeline"></a>

### ID3D12PipelineLibrary1::LoadPipeline

#### Declaration

```cpp
HRESULT LoadPipeline(LPCWSTR pName, const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc, REFIID riid, void** ppPipelineState);
```

#### Behavior

Retrieves the requested PSO from the library.

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:1 -->`pName`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:1 --></ins>

[in] The unique name of the PSO.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:3 -->`pDesc`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:3 --></ins>

[in] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:4 -->Describes the required PSO using a [`D3D12_PIPELINE_STATE_STREAM_DESC`](pipeline-state.md#streams) structure. This description is matched against the library database, and stored in order to prevent duplication of PSO contents.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:4 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:5 -->`riid`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:5 --></ins>

[in] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:6 -->Specifies a `REFIID` for the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:6 --></ins>

Your app should typically set this argument and the following argument, `ppPipelineState`, by using the macro `IID_PPV_ARGS(&PSO1)`, where PSO1 is the name of the object.

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:8 -->`ppPipelineState`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary1-LoadPipeline-parameters:8 --></ins>

[out] Specifies the pointer that will reference the PSO after the function successfully returns.

#### Return values

This method returns an `HRESULT` success or error code, which can include `E_INVALIDARG` if the name doesn't exist or the stream description doesn't match the data in the library, and `E_OUTOFMEMORY` if the function is unable to allocate the resulting PSO.

#### Stream dependencies and references

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-LoadPipeline:0:authored:migration-778e056c3264fb6c-0 -->`pName`, `pDesc` and `ppPipelineState` are required. Matching includes the
pipeline kind. See [Pipeline state streams](pipeline-state.md#streams) and [Creation validation](pipeline-state.md#creation-validation).
A malformed stream or incompatible description can return `E_INVALIDARG`.<!-- d3d12-review-inline:end:shader-cache:contract-LoadPipeline:0:authored:migration-778e056c3264fb6c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-LoadPipeline:1:authored:migration-86cd254fb50a8aef-0 -->Successful load returns the requested `riid` COM reference to the caller,
which must release it. See [Library thread safety](#library-thread-safety).<!-- d3d12-review-inline:end:shader-cache:contract-LoadPipeline:1:authored:migration-86cd254fb50a8aef-0 --></ins>

<a id="id3d12pipelinelibrary-getserializedsize"></a>

### ID3D12PipelineLibrary::GetSerializedSize

#### Declaration

```cpp
SIZE_T GetSerializedSize();
```

#### Behavior

Returns the amount of memory required to serialize the current contents of the database.

#### Return values

This method returns a `SIZE_T` object, containing the size required in bytes.

#### Snapshot scope

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-GetSerializedSize:0:authored:migration-18d4a8f250a00dd8-0 -->The application must
synchronize modifications across a size query/serialization pair if it relies
on that pair describing the same contents. An empty library can still require
nonzero serialization metadata; no fixed minimum byte size is exposed.<!-- d3d12-review-inline:end:shader-cache:contract-GetSerializedSize:0:authored:migration-18d4a8f250a00dd8-0 --></ins>

<a id="id3d12pipelinelibrary-serialize"></a>

### ID3D12PipelineLibrary::Serialize

#### Declaration

```cpp
HRESULT Serialize(void* pData, SIZE_T DataSizeInBytes);
```

#### Behavior

Writes the contents of the library to the provided memory, to be provided back to the runtime at a later time.

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-Serialize-parameters:1 -->`pData`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-Serialize-parameters:1 --></ins>

[out] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-Serialize-parameters:2 -->Specifies a pointer to the data. This memory must be readable and writable up to the input size. This data can be saved and provided to [CreatePipelineLibrary](#id3d12device1-createpipelinelibrary) at a later time, including future instances of this or other processes. The data becomes invalidated if the runtime or driver is updated, and is not portable to other hardware or devices.<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-Serialize-parameters:2 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-Serialize-parameters:3 -->`DataSizeInBytes`<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-Serialize-parameters:3 --></ins>

[in] <ins><!-- d3d12-review-inline:begin:shader-cache:ID3D12PipelineLibrary-Serialize-parameters:4 -->The size provided must be at least the size returned from [GetSerializedSize](#id3d12pipelinelibrary-getserializedsize).<!-- d3d12-review-inline:end:shader-cache:ID3D12PipelineLibrary-Serialize-parameters:4 --></ins>

#### Return values

This method returns an `HRESULT` success or error code, including `E_INVALIDARG` if the buffer provided isn’t big enough.

<a id="output-storage-and-races"></a>

#### Output storage

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-Serialize:0:authored:migration-3eb85226d8a51d37-0 -->`pData` must point to application-owned readable and writable storage of
`DataSizeInBytes` bytes. Null `pData` is not a size query idiom. Use
`GetSerializedSize`. A size equal to the current requirement is sufficient,
and a larger buffer is permitted.<!-- d3d12-review-inline:end:shader-cache:contract-Serialize:0:authored:migration-3eb85226d8a51d37-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:contract-Serialize:1:authored:migration-06621a3070261297-0 -->If serialization fails, the application must not treat the destination as a
valid persisted library or assume that all destination bytes were zeroed.<!-- d3d12-review-inline:end:shader-cache:contract-Serialize:1:authored:migration-06621a3070261297-0 --></ins>

<a id="cached-pso-blobs"></a>

## Supported legacy cached PSO blobs

<ins><!-- d3d12-review-inline:begin:shader-cache:blob-model:0:authored:migration-85b2c97d3aa67d87-0 -->A cached PSO blob is an opaque optimization input for later pipeline creation,
not a portable shader binary and not a replacement for a complete PSO description.
The description and cached data must match, and the bytes can be specific to
hardware, driver and machine. See [Cached pipeline data](pipeline-state.md#cached-data).<!-- d3d12-review-inline:end:shader-cache:blob-model:0:authored:migration-85b2c97d3aa67d87-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:blob-model:1:authored:migration-563f778f6a9dd396-0 -->The ordinary `CachedPSO` creation input must remain readable for the duration of
that creation call. Unlike the serialized library passed to
`CreatePipelineLibrary`, it need not be retained after the call.<!-- d3d12-review-inline:end:shader-cache:blob-model:1:authored:migration-563f778f6a9dd396-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:psdb-621:53:authored:edit-41 -->Loading a cached blob as part of PSO creation uses the enclosing call's
[PSDB selection](runtime-cache-discovery.md#psdb-selection).<!-- d3d12-review-inline:end:shader-delivery-and-caching:psdb-621:53:authored:edit-41 --></ins>

<a id="id3d12pipelinestate-getcachedblob"></a>

### ID3D12PipelineState::GetCachedBlob

#### Declaration

```cpp
HRESULT GetCachedBlob(ID3DBlob** ppBlob);
```

#### Behavior

Gets the cached blob representing the pipeline state.

#### Parameters

`ppBlob`

[out] After this method returns, points to the cached blob representing the pipeline state.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="ownership-and-legacy-behavior"></a>

#### Ownership and errors

<ins><!-- d3d12-review-inline:begin:shader-cache:blob-ownership:0:authored:migration-ec159af06e306ff0-0 -->`ppBlob` is a required output pointer to an `ID3DBlob` COM interface.
On success, the caller owns the returned reference and must release it.
`ID3DBlob::GetBufferPointer` and `GetBufferSize` expose the blob's bytes and
byte length. The pointer is valid only while the blob's storage remains alive.<!-- d3d12-review-inline:end:shader-cache:blob-ownership:0:authored:migration-ec159af06e306ff0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:blob-ownership:1:authored:migration-b1c46bf4f466c16a-0 -->Allocation failure can return `E_OUTOFMEMORY`.<!-- d3d12-review-inline:end:shader-cache:blob-ownership:1:authored:migration-b1c46bf4f466c16a-0 --></ins>

<a id="driver-cache-contract"></a>

## Runtime and driver cache responsibilities

<ins><!-- d3d12-review-inline:begin:shader-cache:ddi-contract:0:authored:migration-8b5265f29836416b-0 -->Application cache sessions are runtime-managed. Driver-managed cache control is a separate hint interface.<!-- d3d12-review-inline:end:shader-cache:ddi-contract:0:authored:migration-8b5265f29836416b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ddi-contract:1:authored:migration-367d69e11ae4d235-0 -->[`D3D12DDI_D3D12_OPTIONS_DATA_0089::DriverManagedShaderCachePresent`](devices-and-capabilities.md#d3d12ddi_d3d12_options_data_0089) reports the driver-managed cache. Its control entry is `D3D12DDI_DEVICE_FUNCS_CORE_0119::pfnImplicitShaderCacheControl`.<!-- d3d12-review-inline:end:shader-cache:ddi-contract:1:authored:migration-367d69e11ae4d235-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:ddi-contract:2:authored:migration-153d25e4a4a371f8-0 -->The driver pipeline library byte stream is distinct from the runtime-wrapped API serialization format.<!-- d3d12-review-inline:end:shader-cache:ddi-contract:2:authored:migration-153d25e4a4a371f8-0 --></ins>

<a id="cache-ddi-declarations"></a>

<a id="published-cache-control-and-pipeline-library-callback-declarations"></a>

### Published cache control and pipeline library DDI declarations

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

#### PFND3D12DDI_CALC_PRIVATE_PIPELINE_LIBRARY_SIZE_0010

##### Parameters

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_PIPELINE_LIBRARY_SIZE_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Pipeline library creation description.<!-- d3d12-review-inline:end:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_CALC_PRIVATE_PIPELINE_LIBRARY_SIZE_0010:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CREATE_PIPELINE_LIBRARY_0010

##### Parameters

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_CREATE_PIPELINE_LIBRARY_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`pArgs`

[in] Pipeline library creation description.

`hPipelineLibrary`

Driver pipeline library handle.<!-- d3d12-review-inline:end:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_CREATE_PIPELINE_LIBRARY_0010:0:authored:reference-completion --></ins>



#### PFND3D12DDI_DESTROY_PIPELINE_LIBRARY_0010

##### Parameters

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_DESTROY_PIPELINE_LIBRARY_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hPipelineLibrary`

Driver pipeline library handle.<!-- d3d12-review-inline:end:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_DESTROY_PIPELINE_LIBRARY_0010:0:authored:reference-completion --></ins>



#### PFND3D12DDI_ADD_PIPELINE_STATE_TO_LIBRARY_0010

##### Parameters

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_ADD_PIPELINE_STATE_TO_LIBRARY_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hLibrary`

Driver pipeline library handle.

`hPipelineState`

Driver pipeline state handle.

`PipelineIndex`

Index assigned to the pipeline state within the library.<!-- d3d12-review-inline:end:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_ADD_PIPELINE_STATE_TO_LIBRARY_0010:0:authored:reference-completion --></ins>



#### PFND3D12DDI_CALC_SERIALIZED_LIBRARY_SIZE_0010

##### Parameters

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_CALC_SERIALIZED_LIBRARY_SIZE_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hLibrary`

Driver pipeline library handle.<!-- d3d12-review-inline:end:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_CALC_SERIALIZED_LIBRARY_SIZE_0010:0:authored:reference-completion --></ins>



#### PFND3D12DDI_SERIALIZE_LIBRARY_0010

##### Parameters

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_SERIALIZE_LIBRARY_0010:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`hLibrary`

Driver pipeline library handle.

`pBlob`

[out] Destination storage for the serialized pipeline library.<!-- d3d12-review-inline:end:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_SERIALIZE_LIBRARY_0010:0:authored:reference-completion --></ins>



<a id="driver-implicit-cache-control"></a>

### PFND3D12DDI_IMPLICITSHADERCACHECONTROL_0080

The **pfnImplicitShaderCacheControl** function can optionally perform an application-requested action on the driver-managed shader cache.

If the driver reports true for `DriverManagedShaderCachePresent`, then the driver should also provide a non-null <ins><!-- d3d12-review-inline:begin:shader-cache:RC-control-presence:0:modified:migration-0247d3169bd8473c-0 -->function for `D3D12DDI_DEVICE_FUNCS_CORE_0119::pfnImplicitShaderCacheControl`.<!-- d3d12-review-inline:end:shader-cache:RC-control-presence:0:modified:migration-0247d3169bd8473c-0 --></ins>

The runtime calls **pfnImplicitShaderCacheControl** in response to an application request for cache control. These application requests are considered as hints to the driver.

<ins><!-- d3d12-review-inline:begin:shader-cache:RC-implicit-control:1:authored:migration-614abb6111ec0254-0 -->Device initialization can convey an already configured disabled cache state.<!-- d3d12-review-inline:end:shader-cache:RC-implicit-control:1:authored:migration-614abb6111ec0254-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_IMPLICITSHADERCACHECONTROL_0080:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`Flags`

Implicit shader-cache control flags.<!-- d3d12-review-inline:end:shader-delivery-and-caching:ddi-parameters-PFND3D12DDI_IMPLICITSHADERCACHECONTROL_0080:0:authored:reference-completion --></ins>



<a id="ddi-pfnd3d12ddi-calc-private-pipeline-library-size-0010"></a>
<a id="ddi-pfnd3d12ddi-create-pipeline-library-0010"></a>
<a id="ddi-pfnd3d12ddi-destroy-pipeline-library-0010"></a>
<a id="pipeline-library-driver"></a>

### Pipeline library driver objects and initial bytes

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-storage:1:authored:migration-7394b5f4fea389a5-0 -->The runtime supplies the private storage reported by the size query. The driver initializes that region and must not free it. Failed creation must unwind partial initialization without relying on a Destroy call.<!-- d3d12-review-inline:end:shader-cache:PL-storage:1:authored:migration-7394b5f4fea389a5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-initial-data:0:authored:migration-fe48fa85476660e5-0 -->The size query and Create receive the same driver-private initial bytes, not the runtime-wrapped API blob. Fresh driver-library creation uses a zero byte count and null pointer.<!-- d3d12-review-inline:end:shader-cache:PL-initial-data:0:authored:migration-fe48fa85476660e5-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-initial-data:1:authored:migration-4504a6d05f2ada8a-0 -->After successful creation, the driver may retain the immutable initial bytes for the library's lifetime. The `D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010` structure itself is borrowed for the call. The initial bytes' backing storage is caller-owned. See [pipeline library input lifetime](#id3d12device1-createpipelinelibrary).<!-- d3d12-review-inline:end:shader-cache:PL-initial-data:1:authored:migration-4504a6d05f2ada8a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-initial-data:2:authored:migration-04f4a8986fe131e8-0 -->Creation, not the private size query, validates the driver's serialized format.<!-- d3d12-review-inline:end:shader-cache:PL-initial-data:2:authored:migration-04f4a8986fe131e8-0 --></ins>

<a id="ddi-pfnd3d12ddi-add-pipeline-state-to-library-0010"></a>
<a id="pipeline-library-driver-indices"></a>

### Names, indices, PSOs and load references

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-indices:0:authored:migration-534f07be3358ed29-0 -->The runtime maps [StorePipeline](#id3d12pipelinelibrary-storepipeline)'s name to a library-local `UINT PipelineIndex`. The add DDI receives that index and no name string.<!-- d3d12-review-inline:end:shader-cache:PL-indices:0:authored:migration-534f07be3358ed29-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-indices:1:authored:migration-f7867774d99028e0-0 -->Multiple indices may refer to the same PSO information. Successful add makes the PSO's cache information available through that index.<!-- d3d12-review-inline:end:shader-cache:PL-indices:1:authored:migration-f7867774d99028e0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-indices:2:authored:migration-5f18135090fa3ea8-0 -->Later component/PSO creation carries the association in `D3D12DDI_LIBRARY_REFERENCE_0010`. The association must survive driver serialization and recreation of the library. There is no separate library load DDI. Loads may reuse a retained PSO or create one with the library reference and complete creation description.<!-- d3d12-review-inline:end:shader-cache:PL-indices:2:authored:migration-5f18135090fa3ea8-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:matrix621:0:authored:library -->When `LoadGraphicsPipeline`, `LoadComputePipeline` or `LoadPipeline` creates a PSO, the [linear algebra shader requirements](pipeline-state.md#matrix-validation) apply to the supplied shaders. Reusing a retained PSO does not repeat creation validation.<!-- d3d12-review-inline:end:shader-cache:matrix621:0:authored:library --></ins>

<a id="ddi-pfnd3d12ddi-calc-serialized-library-size-0010"></a>
<a id="ddi-pfnd3d12ddi-serialize-library-0010"></a>
<a id="pipeline-library-driver-serialization"></a>

### Private object size, serialized size and output storage

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-serialization:0:authored:migration-838c07ae516bf772-0 -->CalcSerializedLibrarySize reports driver bytes. API GetSerializedSize also includes runtime metadata.<!-- d3d12-review-inline:end:shader-cache:PL-serialization:0:authored:migration-838c07ae516bf772-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-serialization:1:authored:migration-5fd0f66830cce737-0 -->SerializeLibrary receives no capacity argument. The runtime supplies storage of the size reported for the same library contents. The driver writes only its private byte stream.<!-- d3d12-review-inline:end:shader-cache:PL-serialization:1:authored:migration-5fd0f66830cce737-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-serialization:2:authored:migration-b101deb88ce0e307-0 -->The output buffer is borrowed for the call.<!-- d3d12-review-inline:end:shader-cache:PL-serialization:2:authored:migration-b101deb88ce0e307-0 --></ins>

<a id="pipeline-library-driver-errors"></a>

### Per-call library results and failures

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-errors:0:authored:migration-91cca719fd9594ea-0 -->Size queries and destruction have no recoverable result channel.<!-- d3d12-review-inline:end:shader-cache:PL-errors:0:authored:migration-91cca719fd9594ea-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-errors:1:authored:migration-267a549e01867964-0 -->CreatePipelineLibrary may return `E_OUTOFMEMORY`. For loading initial data, driver `E_INVALIDARG` maps to API `D3D12_ERROR_DRIVER_VERSION_MISMATCH`. `E_INVALIDARG` is not a valid recoverable result for fresh driver-library creation.<!-- d3d12-review-inline:end:shader-cache:PL-errors:1:authored:migration-267a549e01867964-0 --></ins>

<ins><!-- d3d12-review-inline:begin:shader-cache:PL-errors:2:authored:migration-aab3638e39f2e0ce-0 -->AddPipelineStateToLibrary and SerializeLibrary permit recoverable `E_OUTOFMEMORY`, not `E_INVALIDARG`. Undersized API serialization buffers are rejected before the driver call. Other failures follow [device error normalization](pipeline-state.md#driver-creation-errors).<!-- d3d12-review-inline:end:shader-cache:PL-errors:2:authored:migration-aab3638e39f2e0ce-0 --></ins>

<a id="pipeline-library-driver-slots"></a>
<a id="exact-current-slot-associations"></a>

### Pipeline library device function slots

<!-- d3d12-review-alert:begin:shader-cache:PL-slots:0:authored:migration-51ee512e81506a9f-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Current core device slot | Published signature/contract |
> |---|---|
> | `pfnCalcPrivatePipelineLibrarySize` | [`PFND3D12DDI_CALC_PRIVATE_PIPELINE_LIBRARY_SIZE_0010`](#ddi-pfnd3d12ddi-calc-private-pipeline-library-size-0010) |
> | `pfnCreatePipelineLibrary` | [`PFND3D12DDI_CREATE_PIPELINE_LIBRARY_0010`](#ddi-pfnd3d12ddi-create-pipeline-library-0010) |
> | `pfnDestroyPipelineLibrary` | [`PFND3D12DDI_DESTROY_PIPELINE_LIBRARY_0010`](#ddi-pfnd3d12ddi-destroy-pipeline-library-0010) |
> | `pfnAddPipelineStateToLibrary` | [`PFND3D12DDI_ADD_PIPELINE_STATE_TO_LIBRARY_0010`](#ddi-pfnd3d12ddi-add-pipeline-state-to-library-0010) |
> | `pfnCalcSerializedLibrarySize` | [`PFND3D12DDI_CALC_SERIALIZED_LIBRARY_SIZE_0010`](#ddi-pfnd3d12ddi-calc-serialized-library-size-0010) |
> | `pfnSerializeLibrary` | [`PFND3D12DDI_SERIALIZE_LIBRARY_0010`](#ddi-pfnd3d12ddi-serialize-library-0010) |

<!-- d3d12-review-alert:end:shader-cache:PL-slots:0:authored:migration-51ee512e81506a9f-0 -->
