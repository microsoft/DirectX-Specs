# Devices, feature levels and capabilities

<ins><!-- d3d12-review-inline:begin:devices-capabilities:foundation:0:authored:migration-36d4c47a36dd3eea-0 -->A device represents an adapter and exposes its supported D3D12 functionality. An adapter LUID identifies the adapter rather than a particular device, because [independent devices](#independent-devices) can represent the same adapter. A device can contain several linked physical adapters, called nodes. A node index selects one of these nodes within the device.<!-- d3d12-review-inline:end:devices-capabilities:foundation:0:authored:migration-36d4c47a36dd3eea-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:foundation:1:authored:migration-8ff00446cd4a7556-0 -->Device creation selects a minimum feature level. Feature levels group required functionality. Independently queried capabilities describe additional support and tiers.<!-- d3d12-review-inline:end:devices-capabilities:foundation:1:authored:migration-8ff00446cd4a7556-0 --></ins>

<a id="api-result-codes"></a>

## Common API result codes

<a id="shared-api-result-codes"></a>

<!-- d3d12-review-alert:begin:devices-capabilities:N-api-result-codes:0:authored:migration-ea89d0dac5832677-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> An `HRESULT` is a signed 32-bit result. A nonnegative value indicates success and a negative value indicates failure. Applications use `SUCCEEDED(hr)` or `FAILED(hr)` to distinguish these cases. `S_FALSE` is a success code, so testing only for equality with `S_OK` is not a general success test.
>
> APIs that report Win32 errors through `HRESULT_FROM_WIN32` retain the underlying Windows error meaning.
>
> | Result | Meaning |
> |---|---|
> | `S_OK` | The operation succeeded. |
> | `S_FALSE` | The operation completed successfully with the alternate outcome defined by that API. Examples include successful validation without object creation and successful size-only queries. |
> | `E_INVALIDARG` | One or more arguments are invalid. |
> | `E_POINTER` | A pointer argument is invalid. |
> | `E_NOINTERFACE` | The requested interface is not supported. |
> | `E_OUTOFMEMORY` | Sufficient memory could not be allocated to complete the operation. |
> | `E_ACCESSDENIED` | The requested access is not permitted. |
> | `E_NOTIMPL` | The requested operation is not implemented. |
> | `E_FAIL` | The operation failed without a more specific result code. |
> | `E_PENDING` | The data needed to complete the operation is not yet available. This is a failure code, distinct from `S_FALSE`. |
> | `DXGI_ERROR_INVALID_CALL` | The call is invalid for its arguments or the current object state. |
> | `DXGI_ERROR_UNSUPPORTED` | The requested functionality is not supported by the device or driver. |
> | `DXGI_ERROR_NOT_FOUND` | The requested entry or enumerated item was not found. |
> | `DXGI_ERROR_MORE_DATA` | The supplied storage is too small for the requested result. |
> | `DXGI_ERROR_ACCESS_DENIED` | The requested access is not permitted. |
> | `DXGI_ERROR_ALREADY_EXISTS` | The requested object or entry already exists, or an existing object conflicts with the requested creation. |
> | `DXGI_ERROR_NAME_ALREADY_EXISTS` | A shared-object name is already associated with another object. See [shared handle names](sharing-and-interoperability.md#nt-handles). |
> | `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` | The requested resource or operation is unavailable in the current state. |
> | `DXGI_ERROR_NOT_CURRENT` | The object or associated data is no longer current for the requested operation. |
> | `DXGI_ERROR_SDK_COMPONENT_MISSING` | A required SDK component is missing or mismatched. |
> | `DXGI_ERROR_DEVICE_REMOVED` | The device is no longer usable. Its removal status is available from [`GetDeviceRemovedReason`](diagnostics.md#id3d12device-getdeviceremovedreason). |
> | `DXGI_ERROR_DEVICE_HUNG` | The reported device-removal reason is a GPU hang. |
> | `DXGI_ERROR_DEVICE_RESET` | The reported device-removal reason is a device reset. |
> | `DXGI_ERROR_DRIVER_INTERNAL_ERROR` | The driver reported an internal error. |
> | `DXGI_ERROR_CACHE_HASH_COLLISION` | A cache entry has the same hash as the requested key but a different key. See [application-owned cache sessions](shader-delivery-and-caching.md#cache-sessions). |
> | `DXGI_ERROR_CACHE_FULL` | Adding an entry would exceed the cache's permitted capacity. |
> | `D3D12_ERROR_ADAPTER_NOT_FOUND` | Serialized pipeline data does not match the device's adapter. See [pipeline library input validation](shader-delivery-and-caching.md#pipeline-libraries). |
> | `D3D12_ERROR_DRIVER_VERSION_MISMATCH` | Serialized pipeline data was produced by an incompatible driver or runtime version. |
> | `D3D12_ERROR_INVALID_REDIST` | The SDK/runtime configuration is invalid or incompatible with the requested operation. See [runtime selection and configuration](#runtime-selection). |
>
> See [device removal reporting](diagnostics.md#device-removal) for the distinction between an API failure and the device's removal reason. See [deferred recording errors](execution.md#lifecycle-driver-errors) for how command list recording errors are reported by `Close` and subsequent `Reset` calls.

<!-- d3d12-review-alert:end:devices-capabilities:N-api-result-codes:0:authored:migration-ea89d0dac5832677-0 -->

<a id="identity"></a>

## Adapter identity and linked nodes

<ins><!-- d3d12-review-inline:begin:devices-capabilities:node-conventions:0:authored:migration-85f0eb552ea7d089-0 -->A node index is zero-based and is less than [`GetNodeCount()`](#id3d12device-getnodecount). On a single-node device the index is zero. A node mask instead selects nodes by bit position.<!-- d3d12-review-inline:end:devices-capabilities:node-conventions:0:authored:migration-85f0eb552ea7d089-0 --></ins>

<a id="id3d12device-getadapterluid"></a>

### ID3D12Device::GetAdapterLuid

#### Declaration

```cpp
LUID GetAdapterLuid();
```

#### Behavior

Gets a locally unique identifier for the <ins><!-- d3d12-review-inline:begin:devices-capabilities:summary-ID3D12Device%3A%3AGetAdapterLuid:0:modified:source-b7cd1393b1f0efc6-0-0 -->device's adapter<!-- d3d12-review-inline:end:devices-capabilities:summary-ID3D12Device%3A%3AGetAdapterLuid:0:modified:source-b7cd1393b1f0efc6-0-0 --></ins>.

#### Return values

The [locally unique identifier](https://learn.microsoft.com/en-us/windows/desktop/api/ntdef/ns-ntdef-luid) for the adapter.

#### Context

This method returns a unique identifier for the adapter that is specific to the adapter hardware. Applications can use this identifier to define robust mappings across various APIs (D3D12, DXGI).

A locally unique identifier (LUID) is a 64-bit value that is guaranteed to be unique only on the system on which it was generated. The uniqueness of a locally unique identifier (LUID) is guaranteed only until the system is restarted.

<a id="id3d12device-getnodecount"></a>

### ID3D12Device::GetNodeCount

#### Declaration

```cpp
UINT GetNodeCount();
```

#### Behavior

Reports the number of physical adapters (nodes) that are associated with this device.

#### Return values

The number of physical adapters (nodes) that this device has.

<a id="common-object-interfaces"></a>

## Common object interfaces

<a id="id3d12devicechild-getdevice"></a>

### ID3D12DeviceChild::GetDevice

#### Declaration

```cpp
HRESULT GetDevice( REFIID riid, void** ppvDevice );
```

#### Behavior

Gets a pointer to the device that created this interface.

#### Parameters

##### `riid`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OF-get-device-iid:0:modified:migration-e64c354f97f15ccf-0 -->The globally unique identifier (`GUID`) for the device interface.
The `REFIID`, or `GUID`, of the interface to the device can be obtained by using the `__uuidof()` macro.
For example, `__uuidof(ID3D12Device)` will get the `GUID` of the interface to a device.<!-- d3d12-review-inline:end:devices-capabilities:OF-get-device-iid:0:modified:migration-e64c354f97f15ccf-0 --></ins>

##### `ppvDevice`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OF-get-device-output:0:modified:migration-1c4f2bf0635de0ba-0 -->A pointer to a memory block that receives a pointer to the `ID3D12Device` interface for the device.<!-- d3d12-review-inline:end:devices-capabilities:OF-get-device-output:0:modified:migration-1c4f2bf0635de0ba-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OF-get-device-results:0:authored:migration-3796570c43db5e5a-0 -->The runtime returns the creating device's interface query result under
the [COM QueryInterface contract](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nf-unknwn-iunknown-queryinterface(refiid_void)).
A supported IID returns `S_OK` and the requested interface;
an unsupported IID returns `E_NOINTERFACE` and a null output interface.
A null output address returns `E_POINTER`.<!-- d3d12-review-inline:end:devices-capabilities:OF-get-device-results:0:authored:migration-3796570c43db5e5a-0 --></ins>

#### Reference ownership

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OF-get-device-reference:0:modified:migration-b6fb667c3f38a935-0 -->Any returned interfaces have their reference count incremented by one, so be sure to call `Release` on the returned pointers when no longer needed, to avoid a reference leak.<!-- d3d12-review-inline:end:devices-capabilities:OF-get-device-reference:0:modified:migration-b6fb667c3f38a935-0 --></ins>

<a id="object-private-data"></a>

### Object-associated private data

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-model:0:authored:migration-f86358d77afd2fe4-0 -->ID3D12Object associates CPU-side private data with GUID keys on that
object. Application-defined keys select either copied bytes or an owned COM
interface association. The same key is replaced, not appended.<!-- d3d12-review-inline:end:devices-capabilities:PD-model:0:authored:migration-f86358d77afd2fe4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-model:1:authored:migration-60ab4b26cb3685db-0 -->The key and size rules below apply to application-defined keys.
See [diagnostic object names](diagnostics.md#object-names) for the string
behavior of the diagnostic naming GUIDs.<!-- d3d12-review-inline:end:devices-capabilities:PD-model:1:authored:migration-60ab4b26cb3685db-0 --></ins>

<a id="id3d12object-getprivatedata"></a>

### ID3D12Object::GetPrivateData

#### Declaration

```cpp
HRESULT GetPrivateData( REFGUID guid, UINT* pDataSize, void* pData );
```

#### Behavior

Gets application-defined data from a device object.

#### Parameters

##### `guid`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-GetPrivateData-guid:0:modified:migration-85a32857b1b3e770-0 -->The `GUID` that is associated with the data.<!-- d3d12-review-inline:end:devices-capabilities:PD-GetPrivateData-guid:0:modified:migration-85a32857b1b3e770-0 --></ins>

##### `pDataSize`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-GetPrivateData-pDataSize:0:modified:migration-a038542d50cfdbc6-0 -->A pointer to a variable that on input contains the size, in bytes, of the buffer that `pData` points to, and on output contains the size, in bytes, of the amount of data that `GetPrivateData` retrieved.<!-- d3d12-review-inline:end:devices-capabilities:PD-GetPrivateData-pDataSize:0:modified:migration-a038542d50cfdbc6-0 --></ins>

##### `pData`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-GetPrivateData-pData:0:modified:migration-0aef2603b9ee7a53-0 -->A pointer to a memory block that receives the data from the device object if `pDataSize` points to a value that specifies a buffer large enough to hold the data.<!-- d3d12-review-inline:end:devices-capabilities:PD-GetPrivateData-pData:0:modified:migration-0aef2603b9ee7a53-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-get-results:0:authored:migration-c956437588a8c23d-0 -->For an application-defined key, a null `pData` queries the required
byte size without retrieving bytes or acquiring an interface reference.
With an output buffer, `*pDataSize` is its input capacity. A sufficient
buffer receives the complete value and `S_OK`. An insufficient buffer
receives no partial value, returns `DXGI_ERROR_MORE_DATA`, and reports
the required size. A later update can change that required size between
a query and fetch.<!-- d3d12-review-inline:end:devices-capabilities:PD-get-results:0:authored:migration-c956437588a8c23d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-get-results:1:authored:migration-d1a0a3e67cded7e9-0 -->An absent application key returns `DXGI_ERROR_NOT_FOUND` and a zero
reported size. `pDataSize` is required. A null address returns
`E_INVALIDARG`. Counts are bytes, not characters or object counts.
For an interface association the required size is `sizeof(IUnknown*)`.
The caller must Release a retrieved non-null interface. Raw pointer bytes stored by
SetPrivateData are not promoted to an owning interface association.<!-- d3d12-review-inline:end:devices-capabilities:PD-get-results:1:authored:migration-d1a0a3e67cded7e9-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-get-interface-reference:0:modified:migration-33d83c3558527005-0 -->If the data returned is a pointer to an `IUnknown`, or one of its derivative classes, which was previously set by **SetPrivateDataInterface**, that interface will have its reference count incremented before the private data is returned.<!-- d3d12-review-inline:end:devices-capabilities:PD-get-interface-reference:0:modified:migration-33d83c3558527005-0 --></ins>

<a id="id3d12object-setprivatedata"></a>

### ID3D12Object::SetPrivateData

#### Declaration

```cpp
HRESULT SetPrivateData( REFGUID guid, UINT DataSize, const void* pData );
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-SetPrivateData-behavior:0:modified:migration-d9b0c0598adaa77f-0 -->Sets application-defined data to a device object and associates that data with an application-defined `GUID`.<!-- d3d12-review-inline:end:devices-capabilities:PD-SetPrivateData-behavior:0:modified:migration-d9b0c0598adaa77f-0 --></ins>

#### Parameters

##### `guid`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-SetPrivateData-guid:0:modified:migration-92b0ae279246b690-0 -->The `GUID` to associate with the data.<!-- d3d12-review-inline:end:devices-capabilities:PD-SetPrivateData-guid:0:modified:migration-92b0ae279246b690-0 --></ins>

##### `DataSize`

The size in bytes of the data.

##### `pData`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-SetPrivateData-pData:0:modified:migration-f943594bebc58b64-0 -->A pointer to a memory block that contains the data to be stored with this device object. If `pData` is `NULL`, `DataSize` must also be 0, and any data that was previously associated with the `GUID` specified in `guid` will be destroyed.<!-- d3d12-review-inline:end:devices-capabilities:PD-SetPrivateData-pData:0:modified:migration-f943594bebc58b64-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-set-results:0:authored:migration-efd5bd6e8e137d58-0 -->Successful storage returns `S_OK`. The bytes are copied during the
call, so caller storage can be reused afterward. `pData == nullptr`
requires `DataSize == 0` and removes the application key, releasing
any previously owned interface. Removing an absent application key
returns `S_FALSE`. A non-null pointer with zero size stores a
zero-length value under the key rather than removing it.<!-- d3d12-review-inline:end:devices-capabilities:PD-set-results:0:authored:migration-efd5bd6e8e137d58-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-set-results:1:authored:migration-30dcc57af4ee2ae8-0 -->A raw byte value does not AddRef embedded interface pointers or
establish their lifetime. See [SetName](diagnostics.md#id3d12object-setname) for
diagnostic string naming.<!-- d3d12-review-inline:end:devices-capabilities:PD-set-results:1:authored:migration-30dcc57af4ee2ae8-0 --></ins>

<a id="id3d12object-setprivatedatainterface"></a>

### ID3D12Object::SetPrivateDataInterface

#### Declaration

```cpp
HRESULT SetPrivateDataInterface( REFGUID guid, const IUnknown* pData );
```

#### Behavior

Associates an [IUnknown](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nn-unknwn-iunknown)-derived interface with the device object, and associates that interface with an application-defined **GUID**.

#### Parameters

##### `guid`

The **GUID** to associate with the interface.

##### `pData`

A pointer to the [IUnknown](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nn-unknwn-iunknown)-derived interface to be associated with the device object. Its reference count is incremented when set, and decremented when either the [ID3D12Object](#object-private-data) is destroyed, or when the data is overwritten by calling [SetPrivateData](#id3d12object-setprivatedata) or **SetPrivateDataInterface** with the same **GUID**.

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-interface-results:0:authored:migration-53e151cd51d9b2c4-0 -->Successful association returns `S_OK`.
Retrieving the interface through GetPrivateData acquires a separate caller
reference. A size-only query does not.<!-- d3d12-review-inline:end:devices-capabilities:PD-interface-results:0:authored:migration-53e151cd51d9b2c4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:PD-interface-results:1:authored:migration-4f4ea9cc64d1795c-0 -->A null `pData` stores a null interface value under the key, with the
pointer-sized extent. It releases a prior non-null interface but is
distinct from removing the key with SetPrivateData(guid, 0, nullptr).
A later successful fetch therefore returns a null pointer rather
than reporting a missing key. The interface association is strong,
not a weak reference; callers must avoid unintended reference cycles.<!-- d3d12-review-inline:end:devices-capabilities:PD-interface-results:1:authored:migration-4f4ea9cc64d1795c-0 --></ins>

<a id="destruction-notifications"></a>

### Destruction notifications

**ID3DDestructionNotifier** is an interface that you can use to register for callbacks when a Direct3D nano-COM object is destroyed.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-interface:1 -->To acquire an instance of this interface, call [QueryInterface](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nf-unknwn-iunknown-queryinterface(refiid_void)) on a Direct3D object with the **IID** of **ID3DDestructionNotifier**.<!-- d3d12-review-inline:end:devices-capabilities:DN-interface:1 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-interface:2 -->Using **ID3DDestructionNotifier** instead of **[ID3D12Object::SetPrivateDataInterface](#id3d12object-setprivatedatainterface)** provides
stronger guarantees about the order of destruction. With **ID3DDestructionNotifier**, implicit relationships are guaranteed to be valid, and the referenced object is guaranteed to still be alive when the destruction callback is invoked. With **[ID3D12Object::SetPrivateDataInterface](#id3d12object-setprivatedatainterface)**, the implicit references can be released before the destruction callback is invoked.<!-- d3d12-review-inline:end:devices-capabilities:DN-interface:2 --></ins>

It isn't safe to access the object being destructed during the callback.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-ownership:0:authored:migration-14b3032da944976e-0 -->Retaining an interface on the monitored object, including this notifier,
can postpone the object's destruction.<!-- d3d12-review-inline:end:devices-capabilities:DN-ownership:0:authored:migration-14b3032da944976e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-ownership:1:authored:migration-30719f9cc2223b7f-0 -->The guarantee that implicit relationships are valid when the destruction
callback is invoked does not cover every object once used with the monitored
object or every child of a device. See [object lifetime](execution.md#lifetime) for the
requirements on releasing objects used by pending GPU work.<!-- d3d12-review-inline:end:devices-capabilities:DN-ownership:1:authored:migration-30719f9cc2223b7f-0 --></ins>

<a id="pfn-destruction-callback"></a>

#### PFN_DESTRUCTION_CALLBACK

```cpp
typedef void(__stdcall *PFN_DESTRUCTION_CALLBACK)(void* pData);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-callback-ownership:0:authored:migration-14bc38c983cefd51-0 -->Registration stores the callback function and the `pData` pointer value;
it does not copy an application context object or AddRef a COM pointer
passed as that value. A null context pointer is permitted. Keep the
function and any context it will access valid until the registration
is removed or its destruction callback has returned.<!-- d3d12-review-inline:end:devices-capabilities:DN-callback-ownership:0:authored:migration-14bc38c983cefd51-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-callback-ownership:1:authored:migration-abe60c7323a9d719-0 -->The runtime invokes remaining callbacks inline during destruction,
passing each registration's stored context. The prohibition on accessing
the object being destroyed also excludes registering/unregistering on
that object, querying it, or trying to resurrect it from its callback.<!-- d3d12-review-inline:end:devices-capabilities:DN-callback-ownership:1:authored:migration-abe60c7323a9d719-0 --></ins>

<a id="id3ddestructionnotifier-registerdestructioncallback"></a>

### ID3DDestructionNotifier::RegisterDestructionCallback

#### Declaration

```cpp
HRESULT RegisterDestructionCallback( PFN_DESTRUCTION_CALLBACK callbackFn, void* pData, UINT* pCallbackID );
```

#### Behavior

Registers a user-defined callback to be invoked on destruction of the object from which this [ID3DDestructionNotifier](#destruction-notifications) was created.

#### Parameters

##### `callbackFn`

A user-defined callback to be invoked when the object is destroyed.

##### `pData`

The data to pass to *callbackFn* when invoked

##### `pCallbackID`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-RegisterDestructionCallback-pCallbackID:1 -->Pointer to a **UINT** used to identify the callback, and to pass to [UnregisterDestructionCallback](#id3ddestructionnotifier-unregisterdestructioncallback) to unregister the callback.<!-- d3d12-review-inline:end:devices-capabilities:DN-RegisterDestructionCallback-pCallbackID:1 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-registration-context:0:authored:migration-f2b9f04f5935206c-0 -->Supply a writable `pCallbackID` when the registration must be cancellable.
The returned ID identifies the registration on this object and is valid
only after successful registration. Holding the ID does not keep the
object alive or take ownership of the callback context.<!-- d3d12-review-inline:end:devices-capabilities:DN-registration-context:0:authored:migration-f2b9f04f5935206c-0 --></ins>

#### Return values

If this function succeeds, it returns [**S_OK**](#api-result-codes).

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-registration-failures:0:authored:migration-3658acddd426dd24-0 -->A null `callbackFn` returns `DXGI_ERROR_INVALID_CALL` in the current
runtime; allocation failure returns `E_OUTOFMEMORY`. Failure does
not establish a usable registration ID, even if an output value
was written before the failure.<!-- d3d12-review-inline:end:devices-capabilities:DN-registration-failures:0:authored:migration-3658acddd426dd24-0 --></ins>

<a id="id3ddestructionnotifier-unregisterdestructioncallback"></a>

### ID3DDestructionNotifier::UnregisterDestructionCallback

#### Declaration

```cpp
HRESULT UnregisterDestructionCallback( UINT callbackID );
```

#### Behavior

Unregisters a callback that was registered with [RegisterDestructionCallback](#id3ddestructionnotifier-registerdestructioncallback).

#### Parameters

##### `callbackID`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-UnregisterDestructionCallback-callbackID:1 -->The **UINT** that was created by the *pCallbackID* argument to **[ID3DDestructionNotifier::RegisterDestructionCallback](#id3ddestructionnotifier-registerdestructioncallback)**.<!-- d3d12-review-inline:end:devices-capabilities:DN-UnregisterDestructionCallback-callbackID:1 --></ins>

#### Return values

If this function succeeds, it returns [**S_OK**](#api-result-codes).

<ins><!-- d3d12-review-inline:begin:devices-capabilities:DN-unregistration-context:0:authored:migration-ee661cb4c6e2597d-0 -->Successful removal prevents that registration's later destruction
notification. Removal does not destroy the object or free the
application's context. Zero, an unknown ID or an already removed
ID returns `DXGI_ERROR_NOT_FOUND`. An ID is valid only with the
notifier of the object on which the callback was registered.<!-- d3d12-review-inline:end:devices-capabilities:DN-unregistration-context:0:authored:migration-ee661cb4c6e2597d-0 --></ins>

<a id="binary-data-blobs"></a>

### Binary-data blob objects

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OF-blob-object:0:modified:migration-4c009c44db049536-0 -->The `ID3D10Blob` interface inherits from `IUnknown` and is used to return arbitrary-length data.<!-- d3d12-review-inline:end:devices-capabilities:OF-blob-object:0:modified:migration-4c009c44db049536-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OF-blob-alias:0:modified:migration-9515ae56f7a58d48-0 -->The `ID3DBlob` interface is type-defined in the D3DCommon.h header file as an `ID3D10Blob` interface, which is fully defined in the D3DCommon.h header file.
`ID3DBlob` is version-neutral and can be used in code for any Direct3D version.<!-- d3d12-review-inline:end:devices-capabilities:OF-blob-alias:0:modified:migration-9515ae56f7a58d48-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OF-blob-ownership:0:authored:migration-550384fc7e8a5302-0 -->Retain the blob's COM reference
while using the borrowed byte pointer. Do not free that pointer as a
separate allocation or call Release on it.<!-- d3d12-review-inline:end:devices-capabilities:OF-blob-ownership:0:authored:migration-550384fc7e8a5302-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OF-blob-ownership:1:authored:migration-9f2404a7cca2e159-0 -->The pointer/size pair describes only the returned byte span. It does not
assert a text encoding or terminating byte.<!-- d3d12-review-inline:end:devices-capabilities:OF-blob-ownership:1:authored:migration-9f2404a7cca2e159-0 --></ins>

<a id="id3d10blob-getbufferpointer"></a>

### ID3D10Blob::GetBufferPointer

#### Declaration

```cpp
LPVOID GetBufferPointer();
```

#### Behavior

Gets a pointer to the data.

#### Return values

Returns a pointer.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OF-blob-pointer-role:0:authored:migration-f4c3052b8bb84fe4-0 -->See [Binary-data blob objects](#binary-data-blobs) for pointer ownership
and extent.<!-- d3d12-review-inline:end:devices-capabilities:OF-blob-pointer-role:0:authored:migration-f4c3052b8bb84fe4-0 --></ins>

<a id="id3d10blob-getbuffersize"></a>

### ID3D10Blob::GetBufferSize

#### Declaration

```cpp
SIZE_T GetBufferSize();
```

#### Behavior

Gets the size.

#### Return values

The size of the data, in bytes.

<a id="ordinary-creation"></a>

## Ordinary device creation

<a id="d3d12createdevice"></a>

### D3D12CreateDevice

#### Declaration

```cpp
HRESULT D3D12CreateDevice(IUnknown *pAdapter, D3D_FEATURE_LEVEL MinimumFeatureLevel,
                         REFIID riid, void **ppDevice);
```

#### Behavior

Creates a device that represents the display adapter.

#### Parameters

`pAdapter`

(input, optional) <ins><!-- d3d12-review-inline:begin:devices-capabilities:Parameters-D3D12CreateDevice:3 -->A pointer to the video adapter to use when creating a device. Pass **NULL** to use the default adapter, which is the first adapter that is enumerated by [IDXGIFactory1::EnumAdapters](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi/nf-dxgi-idxgifactory-enumadapters).<!-- d3d12-review-inline:end:devices-capabilities:Parameters-D3D12CreateDevice:3 --></ins>

[`MinimumFeatureLevel`](#d3d-feature-level)

The minimum [D3D_FEATURE_LEVEL](#d3d-feature-level) required for successful device creation.

`riid`

(input) The globally unique identifier (**GUID**) for the device interface. This parameter, and *ppDevice*, can be addressed with the single macro [IID_PPV_ARGS](https://learn.microsoft.com/en-us/windows/desktop/api/combaseapi/nf-combaseapi-iid_ppv_args).

`ppDevice`

(output, optional) A pointer to a memory block that receives a pointer to the device. Pass **NULL** to test if device creation would succeed, but to not actually create the device. If **NULL** is passed and device creation would succeed, **S\_FALSE** is returned.

#### Return values

This method can return one of the [D3D12 Return Codes](#api-result-codes).

Possible return values include those documented for [CreateDXGIFactory1](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi/nf-dxgi-createdxgifactory1) and [IDXGIFactory::EnumAdapters](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi/nf-dxgi-idxgifactory-enumadapters).

If **ppDevice** is **NULL** and the function succeeds, **S\_FALSE** is returned, rather than **S\_OK**.

#### Context

<ins><!-- d3d12-review-inline:begin:devices-capabilities:remarks-D3D12CreateDevice:1:modified:migration-a98271806821a588-0 -->`D3D12CreateDevice` provides a singleton per adapter.<!-- d3d12-review-inline:end:devices-capabilities:remarks-D3D12CreateDevice:1:modified:migration-a98271806821a588-0 --></ins> <ins><!-- d3d12-review-inline:begin:devices-capabilities:remarks-D3D12CreateDevice:1:modified:migration-cc123228712b62d0-1 -->If a D3D12 singleton device already exists in the current process for a given adapter,<!-- d3d12-review-inline:end:devices-capabilities:remarks-D3D12CreateDevice:1:modified:migration-cc123228712b62d0-1 --></ins> then a subsequent call to **D3D12CreateDevice** returns the existing device. If the current D3D12 device is in a removed state (that is, [ID3D12Device::GetDeviceRemovedReason](diagnostics.md#id3d12device-getdeviceremovedreason) returns a failing HRESULT), then **D3D12CreateDevice** fails instead of returning the existing device. The sameness of two adapters (that is, they have the same identity) is determined by comparing their LUIDs, not their pointers.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:singleton-lifetime:0:authored:migration-c0ce72cd08e2cb6a-0 -->A removed singleton cannot be replaced through `D3D12CreateDevice` while references keep it alive. Releasing the singleton and its device children permits a subsequent creation. Creating a device through a [device factory](#independent-devices) provides a separate configuration and recovery boundary.<!-- d3d12-review-inline:end:devices-capabilities:singleton-lifetime:0:authored:migration-c0ce72cd08e2cb6a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:singleton-lifetime:1:authored:migration-1cd8d2126a4ca250-0 -->Historical context: driver upgrade recovery also requires allowing the old user-mode driver and its dependent modules to unload. Sharing a singleton couples components' recovery to the lifetime of that singleton.<!-- d3d12-review-inline:end:devices-capabilities:singleton-lifetime:1:authored:migration-1cd8d2126a4ca250-0 --></ins>

In order to be sure to pick up the first adapter that supports D3D12, use the following code.

```cpp
HRESULT GetHardwareAdapter(IDXGIFactory4* pFactory, IDXGIAdapter1** ppAdapter)
{
    if (!ppAdapter)
        return E_INVALIDARG;
    *ppAdapter = nullptr;
    if (!pFactory)
        return E_INVALIDARG;

    for (UINT adapterIndex = 0; ; ++adapterIndex)
    {
        ComPtr<IDXGIAdapter1> adapter;
        HRESULT hr = pFactory->EnumAdapters1(adapterIndex, adapter.GetAddressOf());
        if (hr == DXGI_ERROR_NOT_FOUND)
            return DXGI_ERROR_NOT_FOUND;
        if (FAILED(hr))
            return hr;

        DXGI_ADAPTER_DESC1 desc = {};
        hr = adapter->GetDesc1(&desc);
        if (FAILED(hr))
            return hr;
        if (desc.Flags & DXGI_ADAPTER_FLAG_SOFTWARE)
            continue;

        hr = D3D12CreateDevice(adapter.Get(), D3D_FEATURE_LEVEL_11_0,
                              __uuidof(ID3D12Device), nullptr);
        if (SUCCEEDED(hr))
        {
            *ppAdapter = adapter.Detach();
            return S_OK;
        }
    }
}
```

The function signature PFN\_D3D12\_CREATE\_DEVICE is provided as a typedef, so that you can use dynamic linking techniques ([GetProcAddress](https://learn.microsoft.com/en-us/windows/desktop/api/libloaderapi/nf-libloaderapi-getprocaddress)) instead of statically linking.

The **REFIID**, or **GUID**, of the interface to a device can be obtained by using the `__uuidof()` macro. For example, `__uuidof`([ID3D12Device](#ordinary-creation)) will get the **GUID** of the interface to a device.

#### Examples

Create a hardware based device, unless instructed to create a WARP software device.

```cpp
ComPtr<IDXGIFactory4> factory;
ThrowIfFailed(CreateDXGIFactory1(IID_PPV_ARGS(&factory)));

if (m_useWarpDevice)
{
    ComPtr<IDXGIAdapter> warpAdapter;
    ThrowIfFailed(factory->EnumWarpAdapter(IID_PPV_ARGS(&warpAdapter)));

    ThrowIfFailed(D3D12CreateDevice(
        warpAdapter.Get(),
        D3D_FEATURE_LEVEL_11_0,
        IID_PPV_ARGS(&m_device)
        ));
}
else
{
    ComPtr<IDXGIAdapter1> hardwareAdapter;
    ThrowIfFailed(GetHardwareAdapter(factory.Get(), hardwareAdapter.GetAddressOf()));

    ThrowIfFailed(D3D12CreateDevice(
        hardwareAdapter.Get(),
        D3D_FEATURE_LEVEL_11_0,
        IID_PPV_ARGS(&m_device)
        ));
}

```

Refer to the [Example Code in the D3D12 Reference](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/notes-on-example-code).

<ins><!-- d3d12-review-inline:begin:devices-capabilities:D144-runtime-discovery:0:authored:migration-12dad967be18eba1-0 -->See [runtime cache discovery](runtime-cache-discovery.md#effective-identity) for effective application identity and registered default-PSDB initialization.<!-- d3d12-review-inline:end:devices-capabilities:D144-runtime-discovery:0:authored:migration-12dad967be18eba1-0 --></ins>

<a id="runtime-selection"></a>

## Runtime selection and configuration

### SDK selection

Applications targeting a redist ship the app local copy of D3D12core.dll and register the SDK version.

If the requested redist version is the same or older than the OS inbox D3D12, the application uses the inbox version.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:redist-selection:3 -->![SDK Version Selection](../images/D3D12Redistributable/SDKVersionSelection.png)<!-- d3d12-review-inline:end:devices-capabilities:redist-selection:3 --></ins>

This version policy:

- Maintains compatibility with OS entry points like Kernel Thunks.
- Ages out old versions of redists to help close the support window on older redists.

### No requested redistributable

Applications that don't target a redist <ins><!-- d3d12-review-inline:begin:devices-capabilities:redist-none:0:modified:opus-present-state-inbox -->use the inbox OS version.<!-- d3d12-review-inline:end:devices-capabilities:redist-none:0:modified:opus-present-state-inbox --></ins>

<a id="sdk-selection-exports"></a>

### Application SDK selection exports

Applications and games set redist parameters by exporting constant data via well known symbols.

- D3D12SDKVersion - Declares the SDK version of the D3D12 redistributable that the Application is targeting.
- D3D12SDKPath - The path to D3D12 binaries relative to the application exe using D3D12.

For example, the application exe can export these constants via a .def file:

```
EXPORTS
    D3D12SDKVersion DATA PRIVATE
    D3D12SDKPath DATA PRIVATE
```

And declare the constants in code:

```c++
extern "C" {
    extern const UINT D3D12SDKVersion = 4;
    extern const char* D3D12SDKPath = ".\\D3D12\\";
}
```

Alternatively, a developer who does not want to use a .def file, can export these constants as follows:
```c++
extern "C" {
    __declspec(dllexport) extern const UINT D3D12SDKVersion = 4;
    __declspec(dllexport) extern const char* D3D12SDKPath = ".\\D3D12\\";
}
```

In either case, this declares that the version of the D3D12SDKVersion included with the application is 4.

D3D12SDKPath is a UTF-8 string that declares that D3D12Core.dll, D3D12SDKLayers.dll, and other D3D12 redist binaries are located in the subfolder D3D12 relative to the exe, so:

Path to exe:
c:\Game\game.exe

Path to D3D12 redist:
c:\Game\D3D12\D3D12Core.dll

Configure the application installer to install the D3D12Core.dll in the folder specified in D3D12SDKPath.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:redist-exports:13:modified:opus-present-state-inbox-call -->Applications call D3D12CreateDevice on the OS inbox D3D12.dll.<!-- d3d12-review-inline:end:devices-capabilities:redist-exports:13:modified:opus-present-state-inbox-call --></ins>  <ins><!-- d3d12-review-inline:begin:devices-capabilities:redist-exports:13:modified:migration-d96656d67e1eddc9-1 -->This runtime checks if the requested version is the same or older than the inbox version.<!-- d3d12-review-inline:end:devices-capabilities:redist-exports:13:modified:migration-d96656d67e1eddc9-1 --></ins>  If it is, the inbox version of D3D12.dll, D3D12SDKLayers.dll, etc. are used.

If the requested version is newer, the runtime will load D3D12Core.dll from D3D12SDKPath, ensure that it matches the declared version, and use it instead.

The interfaces and feature checks of the requested SDK version are <ins><!-- d3d12-review-inline:begin:devices-capabilities:redist-available:0:modified:opus-present-state-available -->then<!-- d3d12-review-inline:end:devices-capabilities:redist-available:0:modified:opus-present-state-available --></ins> available.

<a id="d3d12getinterface"></a>

### D3D12GetInterface

#### Declaration

```cpp
HRESULT D3D12GetInterface(REFCLSID rclsid, REFIID riid, void **ppvDebug);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:summary-D3D12GetInterface:0:modified:migration-b3ba18fa7ecd1ca2-0 -->Retrieves an interface selected by class and interface identifiers.<!-- d3d12-review-inline:end:devices-capabilities:summary-D3D12GetInterface:0:modified:migration-b3ba18fa7ecd1ca2-0 --></ins> Supports debug, tools, [DRED](diagnostics.md#dred), and SDK configuration interfaces.

#### Parameters

[`rclsid`](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-oaut/bbde795f-5398-42d8-9f59-3613da03c318)

The CLSID associated with the data and code that will be used to create the object.

The following CLSIDs are defined.

- DEFINE\_GUID(CLSID\_D3D12Debug, 0xf2352aeb, 0xdd84, 0x49fe, 0xb9, 0x7b, 0xa9, 0xdc, 0xfd, 0xcc, 0x1b, 0x4f);
- DEFINE\_GUID(CLSID\_D3D12Tools, 0xe38216b1, 0x3c8c, 0x4833, 0xaa, 0x09, 0x0a, 0x06, 0xb6, 0x5d, 0x96, 0xc8);
- DEFINE\_GUID(CLSID\_D3D12DeviceRemovedExtendedData, 0x4a75bbc4, 0x9ff4, 0x4ad8, 0x9f, 0x18, 0xab, 0xae, 0x84, 0xdc, 0x5f, 0xf2);
- DEFINE\_GUID(CLSID\_D3D12SDKConfiguration, 0x7cda6aca, 0xa03e, 0x49c8, 0x94, 0x58, 0x03, 0x34, 0xd2, 0x0e, 0x07, 0xce);

They correspond, respectively, to the following interfaces.

- [ID3D12Debug interface](diagnostics.md#debug-configuration)
- [ID3D12Tools interface](diagnostics.md#instrumentation-validation-controls)
- [ID3D12DeviceRemovedExtendedDataSettings interface](diagnostics.md#dred-settings)
- [ID3D12SDKConfiguration interface](#runtime-selection)

<ins><!-- d3d12-review-inline:begin:devices-capabilities:getinterface-factory:0:authored:migration-a01cff61ae6b305e-0 -->`CLSID_D3D12DeviceFactory` retrieves a factory from the globally selected runtime. `ID3D12SDKConfiguration1::CreateDeviceFactory` additionally selects a side-by-side runtime for that factory. Factory configuration interfaces refer to the factory's state, not automatically to the process-global state.<!-- d3d12-review-inline:end:devices-capabilities:getinterface-factory:0:authored:migration-a01cff61ae6b305e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:D121-global-factory-contributors:0:authored:migration-93d8835dfc64fe73-0 -->The [state object database factory](state-object-databases-and-identity.md#database-factory) is retrieved with `CLSID_D3D12StateObjectFactory` and its database factory interface. The application identity configuration interface uses `CLSID_D3D12ApplicationIdentity`. See [application identity configuration](state-object-databases-and-identity.md#id3d12applicationidentity-setapplicationidentity) for the configuration and snapshot rules for global retrieval through this function and factory-scoped retrieval through [GetConfigurationInterface](#id3d12devicefactory-getconfigurationinterface).<!-- d3d12-review-inline:end:devices-capabilities:D121-global-factory-contributors:0:authored:migration-93d8835dfc64fe73-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:D138-registration-factory:0:authored:migration-97e2a06d52ea8547-0 -->The [shader cache registration factory](shader-cache-registration.md#factory-bootstrap) is retrieved using `CLSID_D3DShaderCacheInstallerFactory` and `IID_ID3DShaderCacheInstallerFactory`. It creates installers and read-only explorers. See that section for its client, catalog and object lifetime contracts.<!-- d3d12-review-inline:end:devices-capabilities:D138-registration-factory:0:authored:migration-97e2a06d52ea8547-0 --></ins>

[`riid`](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-oaut/bbde795f-5398-42d8-9f59-3613da03c318)

The globally unique identifier (**GUID**) for the SDK configuration interface. The **REFIID**, or **GUID**, of the interface can be obtained by using the `__uuidof` macro. For example, `__uuidof(ID3D12SDKConfiguration)` will retrieve the **GUID** of the <ins><!-- d3d12-review-inline:begin:devices-capabilities:Parameters-D3D12GetInterface:10:modified:source-e2b9e9a32a89f6ad-0-0 -->SDK configuration<!-- d3d12-review-inline:end:devices-capabilities:Parameters-D3D12GetInterface:10:modified:source-e2b9e9a32a89f6ad-0-0 --></ins> interface.

`ppvDebug`

The `out` parameter that contains the requested interface on return (for example, the SDK configuration interface), as a pointer to pointer to void. See [ID3D12SDKConfiguration](#runtime-selection).

#### Return values

If the function succeeds, then it returns **S\_OK**. Otherwise, it returns one of the [D3D12 return codes](#api-result-codes).

<a id="id3d12sdkconfiguration-setsdkversion"></a>

### ID3D12SDKConfiguration::SetSDKVersion

#### Declaration

```cpp
HRESULT SetSDKVersion(UINT SDKVersion, LPCSTR SDKPath);
```

#### Behavior

Configures the SDK version to use.

#### Parameters

`SDKVersion`

The SDK version to set.

`SDKPath`

A NULL-terminated string that provides the relative path to `d3d12core.dll` at the specified *SDKVersion*. The path is relative to the process exe of the caller. If `d3d12core.dll` isn't found, or isn't of the specified *SDKVersion*, then D3D12 device creation fails.

#### Return values

If the function succeeds, then it returns **S\_OK**. Otherwise, it returns one of the [D3D12 return codes](#api-result-codes).

#### Context

This method can be used only in Windows Developer Mode.

To set the SDK version using this API, you must call it before you create the D3D12 device. Calling this API *after* creating the D3D12 device will cause the D3D12 runtime to remove the device.

If the `d3d12core.dll` installed with the OS is newer than the SDK version specified, then the OS version is used instead.

You can retrieve the version of a particular `D3D12Core.dll` from the exported symbol [**D3D12SDKVersion**](https://learn.microsoft.com/en-us/windows/win32/direct3d12/nf-d3d12-d3d12sdkversion), which is a variable of type **UINT**, just like the variables exported from applications to enable use of the Agility SDK.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:selection-boundary:0:authored:migration-9d25fe7a83d0d298-0 -->[CreateDeviceFactory](#id3d12sdkconfiguration1-createdevicefactory) does not require Developer Mode. It selects an SDK for its factory without replacing the global selection.<!-- d3d12-review-inline:end:devices-capabilities:selection-boundary:0:authored:migration-9d25fe7a83d0d298-0 --></ins>

<a id="independent-devices"></a>

## Independent devices and configuration snapshots

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-context:0:modified:migration-d6fdeea29d4fd300-0 -->`ID3D12DeviceFactory` can be retrieved<!-- d3d12-review-inline:end:devices-capabilities:factory-context:0:modified:migration-d6fdeea29d4fd300-0 --></ins> from `ID3D12SDKConfiguration1::CreateDeviceFactory` (where `ID3D12SDKConfiguration1` is created from `D3D12GetInterface` with `CLSID_D3D12SDKConfiguration`). The returned object can retrieve further configuration settings using `ID3D12DeviceFactory::GetConfigurationInterface` with `CLSID_D3D12Debug`, `CLSID_D3D12Tools`, and `CLSID_D3D12DeviceRemovedExtendedData`.

Any settings applied using any of these interfaces, when that interface was queried from a D3D12 device factory object, will apply only to that factory object and not globally, unless/until `ApplyToGlobalState` is <ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-context:1:modified:source-f93e6cb2cdd32a09-0-0 -->called<!-- d3d12-review-inline:end:devices-capabilities:factory-context:1:modified:source-f93e6cb2cdd32a09-0-0 --></ins>. If the `InitializeFromGlobalState` API is not called, the device factory object will begin in a well-defined state, which matches the state if no API is invoked on any of the <ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-context:1:modified:source-f93e6cb2cdd32a09-1-0 -->listed configuration<!-- d3d12-review-inline:end:devices-capabilities:factory-context:1:modified:source-f93e6cb2cdd32a09-1-0 --></ins> interfaces, nor the `D3D12EnableExperimentalFeatures` export. The `InitializeFromGlobalState` API may not always be available. It requires that the globally-configured `D3D12Core.dll` be updated to support device factories, or else some of the global state is not queryable.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-context:2:modified:source-8a837bffe6f8fe4e-0-0 -->When `CreateDevice` creates a new device<!-- d3d12-review-inline:end:devices-capabilities:factory-context:2:modified:source-8a837bffe6f8fe4e-0-0 --></ins>, the state of this object is copied into the <ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-context:2:modified:source-8a837bffe6f8fe4e-0-1 -->new<!-- d3d12-review-inline:end:devices-capabilities:factory-context:2:modified:source-8a837bffe6f8fe4e-0-1 --></ins> device. If the device is installed as the singleton, then the state is also copied into the global configuration state.

A device factory can be modified after a device is created, and then used to create additional devices. If a blank slate is desired, the factory can be discarded and a new one created.

<a id="factory-flags"></a>

### D3D12_DEVICE_FACTORY_FLAGS

```cpp
enum D3D12_DEVICE_FACTORY_FLAGS
{
    D3D12_DEVICE_FACTORY_FLAG_NONE = 0,
    D3D12_DEVICE_FACTORY_FLAG_ALLOW_RETURNING_EXISTING_DEVICE = 0x1,
    D3D12_DEVICE_FACTORY_FLAG_ALLOW_RETURNING_INCOMPATIBLE_EXISTING_DEVICE = 0x2,
    D3D12_DEVICE_FACTORY_FLAG_DISALLOW_STORING_NEW_DEVICE_AS_SINGLETON = 0x4,
};
```

<!-- d3d12-review-alert:begin:devices-capabilities:factory-flags-rules:0:modified:migration-f45f29d835edcc66-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> |Flag|Meaning|
> |----|-------|
> |`D3D12_DEVICE_FACTORY_FLAG_NONE`|The default behavior is for the new device to be completely independent of existing devices. `CreateDevice` will fail with `DXGI_ERROR_ALREADY_EXISTS` if a device exists and the driver for that device is not capable of supporting independent devices. If no device already exists, and `CreateDevice` succeeds, if the driver does not support independent devices, then the new device will be installed as the new singleton for that adapter.|
> |`D3D12_DEVICE_FACTORY_FLAG_ALLOW_RETURNING_EXISTING_DEVICE`|Modifies the behavior of `CreateDevice`: If a device exists for the given adapter, and its configuration is compatible with the requested configuration, that device may be returned instead. If the configuration is incompatible, `DXGI_ERROR_ALREADY_EXISTS` will be returned.|
> |`D3D12_DEVICE_FACTORY_FLAG_ALLOW_RETURNING_INCOMPATIBLE_EXISTING_DEVICE`|Can only be specified with `D3D12_DEVICE_FACTORY_FLAG_ALLOW_RETURNING_EXISTING_DEVICE`. Further modifies the behavior of `CreateDevice`, indicating that the requested configuration is merely a preference, and any existing device may be returned. In the case that an incompatible device is returned, and the debug layer is on, the debug layer records a message indicating as such, and what incompatibilities are present.|
> |`D3D12_DEVICE_FACTORY_FLAG_DISALLOW_STORING_NEW_DEVICE_AS_SINGLETON`|Modifies the behavior of `CreateDevice`: If a new device is created, and the driver does not support independent devices, the device will be destroyed and the call failed with `DXGI_ERROR_UNSUPPORTED` rather than storing a new global device.|

<!-- d3d12-review-alert:end:devices-capabilities:factory-flags-rules:0:modified:migration-f45f29d835edcc66-0 -->

<a id="device-compatibility"></a>

### Device compatibility

The `D3D12_DEVICE_FACTORY_FLAGS` flags mention "compatibility" between an existing singleton device and a new device configuration. A device is said to be compatible if:
* The existing device's Agility SDK version is >= the new device's requested version.
* The existing device's debug layer state exactly matches the new device's requested debug layer state, including GPU-based validation settings.
* The existing device's shader tracing enablement exactly matches the new device's requested shader tracing state.
* The existing device's DRED enablement is at least at a level requested by the new device.
* The existing device enables all experimental features requested by the new device.

To ensure maximum likelihood of compatibility with an existing device, use `InitializeFromGlobalState` before applying incremental changes.

<a id="id3d12devicefactory-initializefromglobalstate"></a>

### ID3D12DeviceFactory::InitializeFromGlobalState

#### Declaration

```cpp
HRESULT InitializeFromGlobalState();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-behavior-InitializeFromGlobalState:0 -->Retrieves the current global configuration state and stores it in this object. This allows future modifications to be incremental on top of the global state. If the global state is owned by an older version of `D3D12Core.dll`, this API will return `D3D12_ERROR_INVALID_REDIST`.<!-- d3d12-review-inline:end:devices-capabilities:factory-behavior-InitializeFromGlobalState:0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-parameters-InitializeFromGlobalState:0:authored:migration-6b449a65966a89da-0 -->The copy is a snapshot at this call; later changes to global configuration do not implicitly refresh the factory.<!-- d3d12-review-inline:end:devices-capabilities:factory-parameters-InitializeFromGlobalState:0:authored:migration-6b449a65966a89da-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-results-InitializeFromGlobalState:0:authored:migration-39cef7f52e0ed71c-0 -->`S_OK` indicates success. `D3D12_ERROR_INVALID_REDIST` indicates that the global runtime cannot expose the required state.<!-- d3d12-review-inline:end:devices-capabilities:factory-results-InitializeFromGlobalState:0:authored:migration-39cef7f52e0ed71c-0 --></ins>

<a id="id3d12devicefactory-applytoglobalstate"></a>

### ID3D12DeviceFactory::ApplyToGlobalState

#### Declaration

```cpp
HRESULT ApplyToGlobalState();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-behavior-ApplyToGlobalState:0:modified:migration-81c42f01fc228dd6-0 -->Equivalent to replaying the various configuration API calls to the equivalent global configuration objects/exports. This includes `ID3D12SDKConfiguration::SetSDKVersion`, meaning the global state cannot be modified if a singleton exists from a different `D3D12Core.dll`, however this method bypasses the developer mode and relative path requirements. The global SDK version also cannot be downgraded via this method. Failures here will return `D3D12_ERROR_INVALID_REDIST`. If any change occurs in global state, any existing singleton D3D12 device will become removed.<!-- d3d12-review-inline:end:devices-capabilities:factory-behavior-ApplyToGlobalState:0:modified:migration-81c42f01fc228dd6-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-parameters-ApplyToGlobalState:0:authored:migration-b4223164d4f90208-0 -->Its effect is process-global rather than a mutation of devices previously created independently from this factory.<!-- d3d12-review-inline:end:devices-capabilities:factory-parameters-ApplyToGlobalState:0:authored:migration-b4223164d4f90208-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-results-ApplyToGlobalState:0:authored:migration-b7c0378bb8a151d9-0 -->`S_OK` indicates success. `D3D12_ERROR_INVALID_REDIST` reports a prohibited global SDK change.<!-- d3d12-review-inline:end:devices-capabilities:factory-results-ApplyToGlobalState:0:authored:migration-b7c0378bb8a151d9-0 --></ins>

<a id="id3d12devicefactory-setflags"></a>

### ID3D12DeviceFactory::SetFlags

#### Declaration

```cpp
HRESULT SetFlags(D3D12_DEVICE_FACTORY_FLAGS flags);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-behavior-SetFlags:0:modified:migration-347d8eedd7249822-0 -->Sets the flags that will affect the behavior of a future call to `CreateDevice`.<!-- d3d12-review-inline:end:devices-capabilities:factory-behavior-SetFlags:0:modified:migration-347d8eedd7249822-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-parameters-SetFlags:0:authored:migration-c5d3809bc108841f-0 -->`flags`

Supplies the complete factory flag value used for future `CreateDevice` calls. The initial value is `D3D12_DEVICE_FACTORY_FLAG_NONE`.<!-- d3d12-review-inline:end:devices-capabilities:factory-parameters-SetFlags:0:authored:migration-c5d3809bc108841f-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-results-SetFlags:0:authored:migration-4d757e6672c55c2a-0 -->`S_OK` indicates success. A flag value unrecognized by the runtime, or `ALLOW_RETURNING_INCOMPATIBLE_EXISTING_DEVICE` without `ALLOW_RETURNING_EXISTING_DEVICE`, is invalid (`E_INVALIDARG`).<!-- d3d12-review-inline:end:devices-capabilities:factory-results-SetFlags:0:authored:migration-4d757e6672c55c2a-0 --></ins>

<a id="id3d12devicefactory-getflags"></a>

### ID3D12DeviceFactory::GetFlags

#### Declaration

```cpp
D3D12_DEVICE_FACTORY_FLAGS GetFlags();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-behavior-GetFlags:0:modified:migration-2a6914c13389edda-0 -->Gets the currently set flags.<!-- d3d12-review-inline:end:devices-capabilities:factory-behavior-GetFlags:0:modified:migration-2a6914c13389edda-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-results-GetFlags:0:authored:migration-6d56cc238a482d88-0 -->Returns the factory flags currently selected through [SetFlags](#id3d12devicefactory-setflags).<!-- d3d12-review-inline:end:devices-capabilities:factory-results-GetFlags:0:authored:migration-6d56cc238a482d88-0 --></ins>

<a id="id3d12devicefactory-getconfigurationinterface"></a>

### ID3D12DeviceFactory::GetConfigurationInterface

#### Declaration

```cpp
HRESULT GetConfigurationInterface(REFCLSID clsid, REFIID iid, void **ppv);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-behavior-GetConfigurationInterface:0 -->Retrieves an interface with further configuration properties - equivalent to the `D3D12GetInterface` export for one of `CLSID_D3D12Debug`, `CLSID_D3D12Tools`, or `CLSID_D3D12DeviceRemovedExtendedData`.<!-- d3d12-review-inline:end:devices-capabilities:factory-behavior-GetConfigurationInterface:0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-parameters-GetConfigurationInterface:0:authored:migration-230460e1250677af-0 -->`clsid`

Identifies the configuration class. The supported configuration classes are `CLSID_D3D12Debug`, `CLSID_D3D12Tools` and `CLSID_D3D12DeviceRemovedExtendedData`.

`iid`

Identifies the requested interface.

`ppv`

Receives that interface. The retrieved interface controls this factory's configuration.<!-- d3d12-review-inline:end:devices-capabilities:factory-parameters-GetConfigurationInterface:0:authored:migration-230460e1250677af-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-results-GetConfigurationInterface:0:authored:migration-5c9c1bcb5022bc68-0 -->`S_OK` indicates success. An unsupported class or interface cannot yield the requested configuration interface.<!-- d3d12-review-inline:end:devices-capabilities:factory-results-GetConfigurationInterface:0:authored:migration-5c9c1bcb5022bc68-0 --></ins>

<a id="id3d12devicefactory-enableexperimentalfeatures"></a>

### ID3D12DeviceFactory::EnableExperimentalFeatures

#### Declaration

```cpp
HRESULT EnableExperimentalFeatures(UINT NumFeatures, const IID *pIIDs,
                                   void *pConfigurationStructs,
                                   UINT *pConfigurationStructSizes);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-behavior-EnableExperimentalFeatures:0:modified:migration-1cc79d99de5267bf-0 -->Stores the requested experimental feature data to be applied to the next `CreateDevice` call - equivalent to the `D3D12EnableExperimentalFeatures` export, but applying to this object rather than global.<!-- d3d12-review-inline:end:devices-capabilities:factory-behavior-EnableExperimentalFeatures:0:modified:migration-1cc79d99de5267bf-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-parameters-EnableExperimentalFeatures:0:authored:migration-167067f09b82e571-0 -->See the [experimental feature mechanism](#experimental-features) for the pointer and count conventions.

`NumFeatures`

Number of IIDs in `pIIDs`.

`pIIDs`

Feature IIDs, in configuration order.

`pConfigurationStructs`

Feature-specific configuration, in the same order as `pIIDs`.

`pConfigurationStructSizes`

Feature-specific configuration sizes, in the same order as `pIIDs`.<!-- d3d12-review-inline:end:devices-capabilities:factory-parameters-EnableExperimentalFeatures:0:authored:migration-167067f09b82e571-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-results-EnableExperimentalFeatures:0:authored:migration-459320d3d4d39aa3-0 -->`S_OK` indicates success. See [D3D12EnableExperimentalFeatures](#d3d12enableexperimentalfeatures) for feature recognition, configuration and compatibility errors.<!-- d3d12-review-inline:end:devices-capabilities:factory-results-EnableExperimentalFeatures:0:authored:migration-459320d3d4d39aa3-0 --></ins>

<a id="id3d12devicefactory-createdevice"></a>

### ID3D12DeviceFactory::CreateDevice

#### Declaration

```cpp
HRESULT CreateDevice(IUnknown *adapter, D3D_FEATURE_LEVEL FeatureLevel,
                     REFIID riid, void **ppvDevice);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-behavior-CreateDevice:0:modified:migration-2585be798ee38e50-0 -->Creates a device under the independent-device and singleton-reuse policy selected by the `D3D12_DEVICE_FACTORY_FLAGS` flags set on this object.<!-- d3d12-review-inline:end:devices-capabilities:factory-behavior-CreateDevice:0:modified:migration-2585be798ee38e50-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:D144-factory-cache-discovery:0:authored:migration-9f449a00c7c20728-0 -->For a newly initialized device, [effective identity and runtime cache discovery](runtime-cache-discovery.md#effective-identity) use this factory's copied configuration. Returning an existing device follows the compatibility rules here, not a new identity/cache refresh operation.<!-- d3d12-review-inline:end:devices-capabilities:D144-factory-cache-discovery:0:authored:migration-9f449a00c7c20728-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-parameters-CreateDevice:0:authored:migration-e679ce263b29aff1-0 -->`adapter`

Selects the adapter; null selects the default adapter.

`FeatureLevel`

The minimum required feature level.

`riid`

Identifies the device interface.

`ppvDevice`

Receives that interface. A null output is the support-only creation test.<!-- d3d12-review-inline:end:devices-capabilities:factory-parameters-CreateDevice:0:authored:migration-e679ce263b29aff1-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:factory-results-CreateDevice:0:authored:migration-e24ceec5c028d139-0 -->`S_OK` indicates successful creation or permitted reuse; successful support-only creation testing returns `S_FALSE`. `DXGI_ERROR_ALREADY_EXISTS` and `DXGI_ERROR_UNSUPPORTED` distinguish the existing-singleton and disallow-storage branches in the flag table. See [D3D12CreateDevice](#d3d12createdevice) for feature-level and device interface requirements.<!-- d3d12-review-inline:end:devices-capabilities:factory-results-CreateDevice:0:authored:migration-e24ceec5c028d139-0 --></ins>

<a id="sdk-lifetime"></a>

## SDK factories and lifetime

<a id="id3d12sdkconfiguration1-createdevicefactory"></a>

### ID3D12SDKConfiguration1::CreateDeviceFactory

#### Declaration

```cpp
HRESULT CreateDeviceFactory(UINT SDKVersion, LPCSTR SDKPath,
                            REFIID riid, void **ppvFactory);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:sdk-behavior-CreateDeviceFactory:0:modified:migration-c4036d6445c9361f-0 -->Equivalent to calling `D3D12GetInterface` with the `CLSID_D3D12DeviceFactory` CLSID, with one major difference - it allows loading a side-by-side D3D12Core to provide this device factory. This API does not require developer mode.<!-- d3d12-review-inline:end:devices-capabilities:sdk-behavior-CreateDeviceFactory:0:modified:migration-c4036d6445c9361f-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:sdk-parameters-CreateDeviceFactory:0:authored:migration-4b7f9e07deec7b19-0 -->`SDKVersion`

Selects the requested SDK.

`SDKPath`

The null-terminated narrow string path to its runtime; unlike `SetSDKVersion`, this path is not constrained to be relative to the executable.

`riid`

Requests the factory interface, normally `ID3D12DeviceFactory`.

`ppvFactory`

Receives it. This selection applies to the new factory rather than to global configuration.<!-- d3d12-review-inline:end:devices-capabilities:sdk-parameters-CreateDeviceFactory:0:authored:migration-4b7f9e07deec7b19-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:sdk-results-CreateDeviceFactory:0:authored:migration-a2b10258c568c9a1-0 -->`S_OK` indicates success. Failure to select and load the requested runtime or obtain the requested factory is an `HRESULT` failure.<!-- d3d12-review-inline:end:devices-capabilities:sdk-results-CreateDeviceFactory:0:authored:migration-a2b10258c568c9a1-0 --></ins>

<a id="id3d12sdkconfiguration1-freeunusedsdks"></a>

### ID3D12SDKConfiguration1::FreeUnusedSDKs

#### Declaration

```cpp
void FreeUnusedSDKs();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:sdk-behavior-FreeUnusedSDKs:0:modified:migration-d7815fae1e8a1bfe-0 -->Similar to `CoFreeUnusedLibraries` for traditional COM. Since the code which marks a D3D12Core module as "unused" is running inside that module, it is not possible for that code to unload itself without a race. For example, `ID3D12SDKConfiguration1::CreateDeviceFactory` may load a D3D12Core module and retrieve an interface from it. If `CreateDevice` is never called on that factory, then when the factory object is `Release`d, the D3D12Core module becomes unused. But since the code for `Release` is on the stack when the module becomes unused, it cannot be unloaded here, and instead sticks around until `FreeUnusedSDKs` is invoked to unload the module. Similarly for independent devices created from this module, `Release` cannot unload the module.<!-- d3d12-review-inline:end:devices-capabilities:sdk-behavior-FreeUnusedSDKs:0:modified:migration-d7815fae1e8a1bfe-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:sdk-parameters-FreeUnusedSDKs:0:authored:migration-5b247338f08bc5ba-0 -->It requests unloading of unused SDK modules, not forced unloading of a module that still owns live factories, devices or device children.<!-- d3d12-review-inline:end:devices-capabilities:sdk-parameters-FreeUnusedSDKs:0:authored:migration-5b247338f08bc5ba-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:sdk-results-FreeUnusedSDKs:0:authored:migration-fc01758a4a2663cd-0 -->This method returns no value.<!-- d3d12-review-inline:end:devices-capabilities:sdk-results-FreeUnusedSDKs:0:authored:migration-fc01758a4a2663cd-0 --></ins>

<a id="configuration-reflection"></a>

## Device configuration reflection

<ins><!-- d3d12-review-inline:begin:devices-capabilities:configuration-context:0:modified:migration-0728653400bac32b-0 -->`ID3D12DeviceConfiguration` can be queried from<!-- d3d12-review-inline:end:devices-capabilities:configuration-context:0:modified:migration-0728653400bac32b-0 --></ins> a created `ID3D12Device` or from an `ID3D12DeviceFactory` object. <ins><!-- d3d12-review-inline:begin:devices-capabilities:configuration-context:0:modified:migration-b33f80bf43ffba6a-1 -->The interface enables apps to call functions<!-- d3d12-review-inline:end:devices-capabilities:configuration-context:0:modified:migration-b33f80bf43ffba6a-1 --></ins> that are exports from D3D12, and would normally redirect to a globally-configured D3D12Core.dll. Instead, these functions redirect to the created device's D3D12Core.dll, which may be different from the global one. This also allows apps to reflect the properties from a factory for an about-to-be-created device, or from an already-created device.

<a id="d3d12_device_flags"></a>

### D3D12_DEVICE_FLAGS

```cpp
enum D3D12_DEVICE_FLAGS
{
    D3D12_DEVICE_FLAG_NONE = 0,
    D3D12_DEVICE_FLAG_DEBUG_LAYER_ENABLED = 0x1,
    D3D12_DEVICE_FLAG_GPU_BASED_VALIDATION_ENABLED = 0x2,
    D3D12_DEVICE_FLAG_SYNCHRONIZED_COMMAND_QUEUE_VALIDATION_DISABLED = 0x4,
    D3D12_DEVICE_FLAG_DRED_AUTO_BREADCRUMBS_ENABLED = 0x8,
    D3D12_DEVICE_FLAG_DRED_PAGE_FAULT_REPORTING_ENABLED = 0x10,
    D3D12_DEVICE_FLAG_DRED_WATSON_REPORTING_ENABLED = 0x20,
    D3D12_DEVICE_FLAG_DRED_BREADCRUMB_CONTEXT_ENABLED = 0x40,
    D3D12_DEVICE_FLAG_DRED_USE_MARKERS_ONLY_BREADCRUMBS = 0x80,
    D3D12_DEVICE_FLAG_SHADER_INSTRUMENTATION_ENABLED = 0x100,
    D3D12_DEVICE_FLAG_AUTO_DEBUG_NAME_ENABLED = 0x200,
    D3D12_DEVICE_FLAG_FORCE_LEGACY_STATE_VALIDATION = 0x400,
};
```

<a id="d3d12_device_configuration_desc"></a>

### D3D12_DEVICE_CONFIGURATION_DESC

```cpp
struct D3D12_DEVICE_CONFIGURATION_DESC
{
    D3D12_DEVICE_FLAGS Flags;
    UINT GpuBasedValidationFlags; // D3D12_GPU_BASED_VALIDATION_FLAGS from d3d12sdklayers.h
    UINT SDKVersion;
    UINT NumEnabledExperimentalFeatures;
};
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:configuration-fields:0:authored:migration-f0a8d50a20b3ecca-0 -->`Flags` reflects enabled diagnostic/configuration properties through `D3D12_DEVICE_FLAGS`. `GpuBasedValidationFlags` uses `D3D12_GPU_BASED_VALIDATION_FLAGS` from `d3d12sdklayers.h`. `SDKVersion` identifies the selected runtime SDK. `NumEnabledExperimentalFeatures` is the number of enabled feature GUIDs available through `GetEnabledExperimentalFeatures`. A device exposes its creation snapshot. A factory exposes its current configuration for a subsequent creation.<!-- d3d12-review-inline:end:devices-capabilities:configuration-fields:0:authored:migration-f0a8d50a20b3ecca-0 --></ins>

<a id="id3d12deviceconfiguration-getdesc"></a>

### ID3D12DeviceConfiguration::GetDesc

#### Declaration

```cpp
D3D12_DEVICE_CONFIGURATION_DESC GetDesc();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:getdesc:0:authored:migration-5b4a959f3613dc2b-0 -->Returns the device or factory configuration as a `D3D12_DEVICE_CONFIGURATION_DESC`, including its SDK version, configuration flags and enabled-experiment count.<!-- d3d12-review-inline:end:devices-capabilities:getdesc:0:authored:migration-5b4a959f3613dc2b-0 --></ins>

<a id="id3d12deviceconfiguration-getenabledexperimentalfeatures"></a>

### ID3D12DeviceConfiguration::GetEnabledExperimentalFeatures

#### Declaration

```cpp
HRESULT GetEnabledExperimentalFeatures(GUID *pGuids, UINT NumGuids);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:getexperiments:0:authored:migration-2130c29ad4b446d9-0 -->Copies the enabled experimental feature GUIDs for the device's creation snapshot or the factory's current configuration.<!-- d3d12-review-inline:end:devices-capabilities:getexperiments:0:authored:migration-2130c29ad4b446d9-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:getexperiments-parameters:0:authored:migration-1e115f02f14a23bf-0 -->`pGuids`

Caller-provided output storage.

`NumGuids`

Its capacity in GUIDs, not bytes. `GetDesc().NumEnabledExperimentalFeatures` supplies the required count. This is not a null pointer size discovery overload.<!-- d3d12-review-inline:end:devices-capabilities:getexperiments-parameters:0:authored:migration-1e115f02f14a23bf-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:getexperiments-results:0:authored:migration-00ed1531daac84f5-0 -->A capacity smaller than that count returns `E_INVALIDARG`; sufficient capacity returns `S_OK`. A zero count is sufficient when no experimental features are enabled.<!-- d3d12-review-inline:end:devices-capabilities:getexperiments-results:0:authored:migration-00ed1531daac84f5-0 --></ins>

<a id="id3d12deviceconfiguration-serializeversionedrootsignature"></a>

### ID3D12DeviceConfiguration::SerializeVersionedRootSignature

#### Declaration

```cpp
HRESULT SerializeVersionedRootSignature(const D3D12_VERSIONED_ROOT_SIGNATURE_DESC *pDesc,
                                       ID3DBlob **ppResult, ID3DBlob **ppError);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:behavior-ID3D12DeviceConfiguration%3A%3ASerializeVersionedRootSignature:0:authored:migration-403f5ab5f6e1a32d-0 -->Serializes the versioned root signature description using the SDK runtime owned by this configuration object. A device configuration uses that device's runtime. A factory configuration uses the factory's selected runtime. See [D3D12SerializeVersionedRootSignature](binding.md#d3d12serializeversionedrootsignature) for root signature data, validation, serialization and use with `CreateRootSignature`.<!-- d3d12-review-inline:end:devices-capabilities:behavior-ID3D12DeviceConfiguration%3A%3ASerializeVersionedRootSignature:0:authored:migration-403f5ab5f6e1a32d-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ASerializeVersionedRootSignature:1:modified:source-16f4cfb7ad922254-0-0 -->[`pDesc`](binding.md#d3d12-versioned-root-signature-desc)<!-- d3d12-review-inline:end:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ASerializeVersionedRootSignature:1:modified:source-16f4cfb7ad922254-0-0 --></ins>

(input) Specifies a [D3D12_VERSIONED_ROOT_SIGNATURE_DESC](binding.md#d3d12-versioned-root-signature-desc) that contains a description of any version of a root signature.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ASerializeVersionedRootSignature:4:modified:source-3c65e58745bfa22e-0-0 -->`ppResult`<!-- d3d12-review-inline:end:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ASerializeVersionedRootSignature:4:modified:source-3c65e58745bfa22e-0-0 --></ins>

(output) A pointer to a memory block that receives a pointer to the [ID3DBlob](#binary-data-blobs) interface that you can use to access the serialized root signature.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ASerializeVersionedRootSignature:7:modified:source-cf1b87158b09b441-0-0 -->`ppError`<!-- d3d12-review-inline:end:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ASerializeVersionedRootSignature:7:modified:source-cf1b87158b09b441-0-0 --></ins>

(output, optional) A pointer to a memory block that receives a pointer to the [ID3DBlob](#binary-data-blobs) interface that you can use to access serializer error messages, or **NULL** if there are no errors.

#### Return values

Returns **S\_OK** if successful; otherwise, returns one of the [D3D12 Return Codes](#api-result-codes).

<a id="id3d12deviceconfiguration-createversionedrootsignaturedeserializer"></a>

### ID3D12DeviceConfiguration::CreateVersionedRootSignatureDeserializer

#### Declaration

```cpp
HRESULT CreateVersionedRootSignatureDeserializer(const void *pBlob, SIZE_T Size,
                                                 REFIID riid, void **ppvDeserializer);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:behavior-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:0:authored:migration-68951ceca0d58ae1-0 -->Creates a versioned root signature deserializer using the SDK runtime owned by this configuration object, not the process-global SDK selection. A device configuration routes through the device's runtime, and a factory configuration routes through the factory's selected runtime. The input may be a serialized root signature or a compiled shader containing one. See [D3D12CreateVersionedRootSignatureDeserializer](binding.md#d3d12createversionedrootsignaturedeserializer) for deserialization and the returned interface's representation and conversion behavior. The deserializer owns the lifetime of its deserialized description storage.<!-- d3d12-review-inline:end:devices-capabilities:behavior-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:0:authored:migration-68951ceca0d58ae1-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:1:modified:source-11da14ad7f14ec40-0-0 -->`pBlob`<!-- d3d12-review-inline:end:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:1:modified:source-11da14ad7f14ec40-0-0 --></ins>

(input) A pointer to the source data for the serialized root signature.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:4:modified:source-fdad3526ba034b73-0-0 -->`Size`<!-- d3d12-review-inline:end:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:4:modified:source-fdad3526ba034b73-0-0 --></ins>

(input) The size, in bytes, of the block of memory that *<ins><!-- d3d12-review-inline:begin:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:6:modified:source-2bbb98b841658a1a-0-0 -->pBlob<!-- d3d12-review-inline:end:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:6:modified:source-2bbb98b841658a1a-0-0 --></ins>* points to.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:7 -->`riid`<!-- d3d12-review-inline:end:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:7 --></ins>

(input) The globally unique identifier (**GUID**) for the root signature deserializer interface.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:10:modified:source-91fa6a3edfdccaa5-0-0 -->`ppvDeserializer`<!-- d3d12-review-inline:end:devices-capabilities:parameters-ID3D12DeviceConfiguration%3A%3ACreateVersionedRootSignatureDeserializer:10:modified:source-91fa6a3edfdccaa5-0-0 --></ins>

(output) A pointer to a memory block that receives a pointer to the root signature deserializer.

#### Return values

Returns **S\_OK** if successful; otherwise, returns one of the [D3D12 Return Codes](#api-result-codes).

<a id="experimental-features"></a>

## Experimental feature configuration mechanism

<a id="d3d12enableexperimentalfeatures"></a>

### D3D12EnableExperimentalFeatures

#### Declaration

```cpp
HRESULT D3D12EnableExperimentalFeatures(UINT NumFeatures, const IID *pIIDs,
                                       void *pConfigurationStructs,
                                       UINT *pConfigurationStructSizes);
```

#### Behavior

Enables a list of experimental features.

#### Parameters

`NumFeatures`

The number of experimental features to enable.

`pIIDs`

(input) A pointer to an array of IDs that specify which of the available experimental features to enable.

`pConfigurationStructs`

(input) Structures that contain additional configuration details that some experimental features might need to be enabled.

`pConfigurationStructSizes`

(input) The sizes of any configuration structs passed in pConfigurationStructs parameter.

#### Return values

This method returns an [HRESULT](#api-result-codes) success or error code that can include E\_NOINTERFACE if an unrecognized feature is specified or Developer Mode is not enabled, or E\_INVALIDARG if the configuration of a feature is <ins><!-- d3d12-review-inline:begin:devices-capabilities:Return%20value-D3D12EnableExperimentalFeatures:2:modified:source-1cd45e45fd49b4ba-0-0 -->incorrect<!-- d3d12-review-inline:end:devices-capabilities:Return%20value-D3D12EnableExperimentalFeatures:2:modified:source-1cd45e45fd49b4ba-0-0 --></ins>, the experimental features specified are not compatible, or other errors.

Call this function before device creation.

Because the set of experimental features will change over time, and because these features may not be stable, they are intended for development and experimentation only. This is enforced by requiring Developer Mode to be active before any experimental features can be enabled.

If this function is called again with a different list of features to enable, <ins><!-- d3d12-review-inline:begin:devices-capabilities:experimental-reconfiguration:0:modified:source-e6c51772d8ac668f-0-0 -->current singleton<!-- d3d12-review-inline:end:devices-capabilities:experimental-reconfiguration:0:modified:source-e6c51772d8ac668f-0-0 --></ins> D3D12 devices are set to the DEVICE\_REMOVED state.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:experimental-packing:0:authored:migration-d91a30465db56125-0 -->The feature IIDs identify the requested set. The configuration size array associates each feature with its configuration data in the same order. The representation of `pConfigurationStructs` is feature-defined: it is not a universal byte-packed or pointer array ABI. The feature identified by each IID defines its configuration schema and the interpretation of its associated size. Features requiring no configuration use no configuration data. The factory form stores the requested set for future creations rather than changing global state or existing independent-device snapshots.<!-- d3d12-review-inline:end:devices-capabilities:experimental-packing:0:authored:migration-d91a30465db56125-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:experimental-zero:0:authored:migration-8c87468caefe19be-0 -->`NumFeatures == 0` requests an empty enabled-feature set. No IID elements are read.<!-- d3d12-review-inline:end:devices-capabilities:experimental-zero:0:authored:migration-8c87468caefe19be-0 --></ins>

<a id="feature-discovery"></a>

## Feature discovery

<a id="id3d12device-checkfeaturesupport"></a>

### ID3D12Device::CheckFeatureSupport

#### Declaration

```cpp
HRESULT CheckFeatureSupport(D3D12_FEATURE Feature, void *pFeatureSupportData,
                            UINT FeatureSupportDataSize);
```

#### Behavior

Gets information about the features that are supported by the current graphics driver.

#### Parameters

[`Feature`](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12/ne-d3d12-d3d12_feature)

A constant from the [D3D12_FEATURE](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12/ne-d3d12-d3d12_feature) enumeration describing the feature(s) that you want to query for support.

`pFeatureSupportData`

(input, output) A pointer to a data structure that corresponds to the value of the *Feature* parameter. To determine the corresponding data structure for each constant, see [D3D12_FEATURE](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12/ne-d3d12-d3d12_feature).

`FeatureSupportDataSize`

The size of the structure pointed to by the *pFeatureSupportData* parameter.

#### Return values

Returns [**S\_OK**](#api-result-codes) if successful. Returns **E\_INVALIDARG** if an unsupported data type is passed to the *pFeatureSupportData* parameter or if a size mismatch is detected for the *FeatureSupportDataSize* parameter.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:dispatch-rules:0:authored:migration-4a74ba5475e3b5ae-0 -->`Feature` selects a payload type, not a variable-length prefix of an arbitrary options structure. `pFeatureSupportData` supplies writable storage for that selected type. It is not optional, and the call has no size-only form. `FeatureSupportDataSize` is `sizeof` that type. The caller also supplies valid storage for indirect arrays and buffers named by the payload. That storage is separate and is not added to this size.<!-- d3d12-review-inline:end:devices-capabilities:dispatch-rules:0:authored:migration-4a74ba5475e3b5ae-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:dispatch-rules:1:authored:migration-2be00217ef8ce90f-0 -->The caller initializes every input member before the call. Output-only fields are results; input/output fields such as `HighestShaderModel` and `HighestVersion` are request ceilings replaced by the negotiated result on success. For structures containing a node index, the caller selects an existing node before querying.<!-- d3d12-review-inline:end:devices-capabilities:dispatch-rules:1:authored:migration-2be00217ef8ce90f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:dispatch-rules:2:authored:migration-4b9771f4ba875c0b-0 -->An unrecognized selector, a mismatched payload size or invalid query input is an error, distinct from a successful query reporting `FALSE`, no support bits or a not-supported tier.<!-- d3d12-review-inline:end:devices-capabilities:dispatch-rules:2:authored:migration-4b9771f4ba875c0b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:dispatch-rules:3:authored:migration-566162fe98cc2e7d-0 -->The [selector catalog](#selector-catalog) gives the payload, size and input convention for each selected query. See [Formats and MSAA](formats.md#format-query-cases) for format-specific parameters, results and diagnostics.<!-- d3d12-review-inline:end:devices-capabilities:dispatch-rules:3:authored:migration-566162fe98cc2e7d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:D157-video-device-reference:0:authored:migration-745ab22ab60b4568-0 -->See [Video](video.md#video-device-model) for video interface discovery and the separate `ID3D12VideoDevice::CheckFeatureSupport` protocol.<!-- d3d12-review-inline:end:devices-capabilities:D157-video-device-reference:0:authored:migration-745ab22ab60b4568-0 --></ins>

<a id="feature-level-requests"></a>

### Feature level requests

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_FEATURE_LEVELS {
  UINT                    NumFeatureLevels;
  const D3D_FEATURE_LEVEL *pFeatureLevelsRequested;
  D3D_FEATURE_LEVEL       MaxSupportedFeatureLevel;
} D3D12_FEATURE_DATA_FEATURE_LEVELS;
```

#### Members

`NumFeatureLevels`

The number of [feature levels](#feature-levels) in the array at **pFeatureLevelsRequested**.

`pFeatureLevelsRequested`

A pointer to an array of [D3D_FEATURE_LEVEL](#d3d-feature-level)s that the application is requesting for the driver and hardware to evaluate.

`MaxSupportedFeatureLevel`

The maximum [feature level](#feature-levels) that the driver and hardware support.

#### Context

See [D3D12_FEATURE](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12/ne-d3d12-d3d12_feature).

<ins><!-- d3d12-review-inline:begin:devices-capabilities:feature-level-negotiation:0:authored:migration-bddf0c8e5dbc4be1-0 -->`NumFeatureLevels` and `pFeatureLevelsRequested` are inputs. `MaxSupportedFeatureLevel` is an output. The request contains at least one feature level and a non-null array. A zero count or null array is invalid (`E_INVALIDARG`). On success the result is the highest supported member of the requested set, not necessarily the highest feature level known to the runtime. If none of the requested levels is supported, the result is `DXGI_ERROR_UNSUPPORTED`. The request order does not select a lower supported result over a higher supported result.<!-- d3d12-review-inline:end:devices-capabilities:feature-level-negotiation:0:authored:migration-bddf0c8e5dbc4be1-0 --></ins>

<a id="shader-model-negotiation"></a>

### Shader model negotiation

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_SHADER_MODEL {
  D3D_SHADER_MODEL HighestShaderModel;
} D3D12_FEATURE_DATA_SHADER_MODEL;
```

#### Members

`HighestShaderModel`

Specifies one member of [D3D_SHADER_MODEL](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/ne-d3d12-d3d_shader_model) that indicates the maximum supported shader model.

#### Context

Refer to the enumeration constant *D3D12\_FEATURE\_SHADER\_MODEL* in the [D3D12_FEATURE](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/ne-d3d12-d3d12_feature).

When used with the [ID3D12Device::CheckFeatureSupport](#id3d12device-checkfeaturesupport) function, before calling the function initialize the *HighestShaderModel* field to the highest shader model that your application understands. After the function completes successfully, the *HighestShaderModel* field contains the highest shader model that is both supported by the device and no higher than the shader model passed in.

Note

<ins><!-- d3d12-review-inline:begin:devices-capabilities:shader-model-payload:9:modified:migration-15072e127a8e1c06-0 -->**ID3D12Device::CheckFeatureSupport** returns **E\_INVALIDARG** if *HighestShaderModel* isn't known by the current runtime.<!-- d3d12-review-inline:end:devices-capabilities:shader-model-payload:9:modified:migration-15072e127a8e1c06-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:shader-model-algorithm:0:authored:migration-a9dc6000025a5950-0 -->This `E_INVALIDARG` result reports an unrecognized request, not the device's shader model support. The application can query again with a lower model. Other errors are not evidence that the requested model is unsupported.<!-- d3d12-review-inline:end:devices-capabilities:shader-model-algorithm:0:authored:migration-a9dc6000025a5950-0 --></ins>

### Root signature version negotiation

<ins><!-- d3d12-review-inline:begin:devices-capabilities:root-version-forward:0:authored:migration-80fc1dad2a059b99-0 -->For `D3D12_FEATURE_ROOT_SIGNATURE`, the caller initializes `HighestVersion` to the highest root signature version being requested. On success it contains the highest available version no greater than that input. See [root signature capability](binding.md#d3d-root-signature-version) for the payload and versions, [root signature descriptions](binding.md#signature-descriptions) for their representation, and [versioned root signature serialization](binding.md#d3d12serializeversionedrootsignature) for serialization.<!-- d3d12-review-inline:end:devices-capabilities:root-version-forward:0:authored:migration-80fc1dad2a059b99-0 --></ins>

<a id="architecture-queries"></a>

### Architecture queries

<a id="d3d12_feature_data_architecture"></a>

#### D3D12_FEATURE_DATA_ARCHITECTURE

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_ARCHITECTURE {
  UINT NodeIndex;
  BOOL TileBasedRenderer;
  BOOL UMA;
  BOOL CacheCoherentUMA;
} D3D12_FEATURE_DATA_ARCHITECTURE;
```

##### Members

`NodeIndex`

In multi-adapter operation, this indicates which physical adapter of the device is relevant. See <ins><!-- d3d12-review-inline:begin:devices-capabilities:architecture-nodeindex-link:0:modified:opus-identity-label -->[adapter identity and linked nodes](#identity)<!-- d3d12-review-inline:end:devices-capabilities:architecture-nodeindex-link:0:modified:opus-identity-label --></ins>. **NodeIndex** is filled out by the application before calling [CheckFeatureSupport](#id3d12device-checkfeaturesupport), as the application can retrieve details about the architecture of each adapter.

`TileBasedRenderer`

Specifies whether the hardware and driver support a tile-based renderer. The runtime sets this member to **TRUE** if the hardware and driver support a tile-based renderer.

`UMA`

Specifies whether the hardware and driver support UMA. The runtime sets this member to **TRUE** if the hardware and driver support UMA.

`CacheCoherentUMA`

Specifies whether the hardware and driver support cache-coherent UMA. The runtime sets this member to **TRUE** if the hardware and driver support cache-coherent UMA.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:architecture-version:0:authored:migration-f96891dc5de684ae-0 -->`D3D12_FEATURE_DATA_ARCHITECTURE1` adds `IsolatedMMU` to the original architecture query and supersedes it starting with Windows 10, version 1703. The original selector and payload are a distinct supported query.<!-- d3d12-review-inline:end:devices-capabilities:architecture-version:0:authored:migration-f96891dc5de684ae-0 --></ins>

<a id="d3d12_feature_data_architecture1"></a>

#### D3D12_FEATURE_DATA_ARCHITECTURE1

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_ARCHITECTURE1 {
  UINT NodeIndex;
  BOOL TileBasedRenderer;
  BOOL UMA;
  BOOL CacheCoherentUMA;
  BOOL IsolatedMMU;
} D3D12_FEATURE_DATA_ARCHITECTURE1;
```

##### Members

`NodeIndex`

In multi-adapter operation, this indicates which physical adapter of the device is relevant. See <ins><!-- d3d12-review-inline:begin:devices-capabilities:architecture1-nodeindex-link:0:modified:opus-identity-label -->[adapter identity and linked nodes](#identity)<!-- d3d12-review-inline:end:devices-capabilities:architecture1-nodeindex-link:0:modified:opus-identity-label --></ins>. **NodeIndex** is filled out by the application before calling [CheckFeatureSupport](#id3d12device-checkfeaturesupport), as the application can retrieve details about the architecture of each adapter.

`TileBasedRenderer`

Specifies whether the hardware and driver support a tile-based renderer. The runtime sets this member to **TRUE** if the hardware and driver support a tile-based renderer.

`UMA`

Specifies whether the hardware and driver support UMA. The runtime sets this member to **TRUE** if the hardware and driver support UMA.

`CacheCoherentUMA`

Specifies whether the hardware and driver support cache-coherent UMA. The runtime sets this member to **TRUE** if the hardware and driver support cache-coherent UMA.

`IsolatedMMU`

Specifies whether the hardware and driver support isolated Memory Management Unit (MMU). The runtime sets this member to **TRUE** if the GPU honors CPU page table properties like **MEM\_WRITE\_WATCH** (for more information, see [VirtualAlloc](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc)) and **PAGE\_READONLY** (for more information, see [Memory Protection Constants](https://learn.microsoft.com/en-us/windows/win32/Memory/memory-protection-constants)).

If **TRUE**, the application must take care to <ins><!-- d3d12-review-inline:begin:devices-capabilities:architecture-D3D12_FEATURE_DATA_ARCHITECTURE1:13:modified:source-ebc15ac3f06166a7-0-0 -->not<!-- d3d12-review-inline:end:devices-capabilities:architecture-D3D12_FEATURE_DATA_ARCHITECTURE1:13:modified:source-ebc15ac3f06166a7-0-0 --></ins> use memory with these page table properties with the GPU, as the GPU might trigger these page table properties in unexpected ways. For example, GPU write operations might be coarser than the application expects, particularly writes from within shaders. Certain write-watch pages might appear dirty, even when it isn't obvious how GPU writes may have affected them. GPU operations associated with upload and readback heap usage scenarios work well with write-watch pages, but might occasionally generate false positives that can be safely ignored.

##### Context

###### UMA and cache-coherent UMA
 D3D12 apps should be concerned about managing memory residency and providing the optimal heap properties. D3D12 apps can stay simplified and run reasonably well across many GPU architectures by only managing the residency for resources in [D3D12_HEAP_TYPE](resources.md#d3d12-heap-type)\_DEFAULT heaps. Those apps only need to call [IDXGIAdapter3::QueryVideoMemoryInfo](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/nf-dxgi1_4-idxgiadapter3-queryvideomemoryinfo) for DXGI\_MEMORY\_SEGMENT\_GROUP\_LOCAL, and they must be tolerant that D3D12\_HEAP\_TYPE\_UPLOAD and D3D12\_HEAP\_TYPE\_READBACK come from that same memory segment group.
However, such a simple design is too constraining for applications that push the limits. So, D3D12\_FEATURE\_DATA\_ARCHITECTURE helps applications better optimize for the underlying adapter properties.

Some applications may want to better optimize for discrete adapters, and take on the additional complexity of managing both system memory and video memory budgets. If the size of upload heaps rivals the size of default textures, a near doubling of memory utilization is available. When supporting such optimizations, an application can either detect two residency budgets or recognize **UMA** is **false**.

Some applications may want to better optimize for integrated/ UMA adapters, especially those that are interested in extending battery life on mobile device. Simple D3D12 applications are forced into copying data between heaps with different attributions, when it isn't always necessary on UMA. However, the UMA property, by itself, encompasses a reasonably vague grey area of GPU designs. Do not assume UMA means all GPU-accessible memory can be freely made CPU-accessible, because it doesn't. There's a property that more closely aligns to that type of thinking: **CacheCoherentUMA**.

When **CacheCoherentUMA** is **false**, a single residency budget is available but the UMA design commonly benefits from the three heap attributions. Opportunities do exist to remove resource copying through wise usage of upload and readback resources and heaps, that provide CPU-access to the memory. Such opportunities are not clear-cut, though. So, applications should be cautious; and experimentation across a variety of "UMA" systems is advisable, as resorting to enabling or precluding certain device IDs may be warranted. An understanding of the GPU memory architecture and how heap types translate to cache properties is recommended. The feasibility of success is likely dependent on how often each processor either reads or writes the data, the size and locality of data accesses, etc. For advanced developers: when **UMA** is true and **CacheCoherentUMA** is **false**, the most unique characteristic for these adapters is that upload heaps are still write-combined. However, some UMA adapters benefit from both the no-CPU-access and write-combine properties of default and upload heaps. See [GetCustomHeapProperties](resources.md#get-custom-heap-properties) for more details.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:architecture-D3D12_FEATURE_DATA_ARCHITECTURE1:20 -->When **CacheCoherentUMA** is true, applications can more strongly entertain abandoning the attribution of heaps and using the custom heap equivalent of upload heaps everywhere. Zero-copy UMA optimizations such as those offered by [WriteToSubresource](resources.md#resource-write-to-subresource) are more generally encouraged as more scenarios will just benefit from shared usage. The memory model is very conducive to more scenarios and wider adoption. Some corner cases may still exist where benefits are not easily obtained, but they should be much rarer and less detrimental than other options. For advanced developers: **CacheCoherentUMA** means that a significant amount of the caches in the memory hierarchy are also unified or integrated between the CPU and GPU. The most unique observable characteristic is that upload heaps are actually write-back on **CacheCoherentUMA**. For these architectures, the usage of write-combine on upload heaps is commonly a detriment.<!-- d3d12-review-inline:end:devices-capabilities:architecture-D3D12_FEATURE_DATA_ARCHITECTURE1:20 --></ins>

The low-level details should be ignored by a vast majority of single-adapter applications. As usual, single-adapter applications can simplify the landscape and ensure that the CPU writes to upload heaps use patterns that are write-combine-friendly. The lower-level details help reinforce the concepts for multi-adapter applications. Multi-adapter applications likely need to understand adapter architecture properties well enough to choose the optimal custom heap properties to efficiently move data between adapters.

<a id="feature-levels"></a>

## Feature levels and required capabilities

The basic properties of feature levels are:

- <ins><!-- d3d12-review-inline:begin:devices-capabilities:feature-level-basics:1:modified:migration-bac69f873ee5ae37-0 -->D3D12 graphics devices support Feature Level 11\_0 or better.<!-- d3d12-review-inline:end:devices-capabilities:feature-level-basics:1:modified:migration-bac69f873ee5ae37-0 --></ins>
- A GPU that allows a device to be created meets or exceeds the functionality of that feature level.
- A feature level always includes the functionality of previous or lower feature levels.
- A feature level does not imply performance, only functionality. Performance is dependent on hardware implementation.
- A feature level is chosen when you call [**D3D12CreateDevice**](#d3d12createdevice).
- <ins><!-- d3d12-review-inline:begin:devices-capabilities:feature-level-basics:1 -->For more detailed information on supported features (especially those marked *Optional* in the feature level table, which means that the hardware might support the feature but is not required to) call [**CheckFeatureSupport**](#id3d12device-checkfeaturesupport).<!-- d3d12-review-inline:end:devices-capabilities:feature-level-basics:1 --></ins>

<a id="compute-only-feature-level"></a>

### Compute-only feature level

<ins><!-- d3d12-review-inline:begin:devices-capabilities:compute-only-level:0:modified:migration-ea65877b6d323b3a-0 -->`D3D_FEATURE_LEVEL_1_0_CORE` (`0x1000`) allows Microsoft Compute Driver Model (MCDM) devices to be used, or more feature-rich devices (such as traditional GPUs) that support a superset of the functionality. MCDM is the overall driver model for compute-only; it's a scaled-down peer of the larger scoped Windows Device Driver Model (WDDM).<!-- d3d12-review-inline:end:devices-capabilities:compute-only-level:0:modified:migration-ea65877b6d323b3a-0 --></ins>

<a id="graphics-feature-level-guarantees"></a>

### Graphics feature level numbering and guarantees

Hardware feature levels are *not* the same as API versions. For example, there is a D3D11.3 API, but there is no 11\_3 hardware feature level. Feature levels are defined in the [**D3D\_FEATURE\_LEVEL**](#d3d-feature-level) enum.

There are three distinct numbering systems:

- Direct3D versions use a period; for example, Direct3D 12.0.
- Shader models use a period; for example, shader model 5.1.
- Feature levels use an underscore; for example, feature level 12\_0.

The following features are available for each Direct3D feature level.

The headings across the top row are Direct3D feature levels. The headings in the left-hand column are features.

<!-- d3d12-review-alert:begin:devices-capabilities:earlier-feature-levels:2:modified:migration-7db5d1d1d9b44379-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Feature \ Feature Level | 12\_1 | 12\_0 | 11\_1 | 11\_0 |
> | --- | --- | --- | --- | --- |
> | [Resource Binding Tier](binding.md#binding-capabilities) | Tier2³ | Tier2³ | Tier1³ | Tier1³ |
> | [Tiled Resources](resources.md#d3d12-tiled-resources-tier) | Tier2³ | Tier2³ | Optional | Optional |
> | [Conservative Rasterization](rasterization.md#conservative) | Tier1³ | Optional | Optional | No |
> | [Rasterizer Ordered Views](pixel-shaders.md#rovs) | Yes | Optional | Optional | No |
> | [Min/Max Filters](common-shader-internals.md#minmax-filtering) | Yes | Yes | Optional | No |
> | Map Default Buffer | Optional | Optional | Optional | Optional |
> | [Shader Specified Stencil Reference Value](pixel-shaders.md#stencil-reference) | Optional | Optional | Optional | No |
> | [Typed Unordered Access View Loads](formats.md#typed-uav-loads) | 18 formats, more optional | 18 formats, more optional | 3 formats, more optional | 3 formats, more optional |
> | [Geometry Shader](geometry-shaders-and-stream-output.md#geometry-shader) | Yes | Yes | Yes | Yes |
> | [Stream Out](geometry-shaders-and-stream-output.md#stream-output) | Yes | Yes | Yes | Yes |
> | [DirectCompute / Compute Shader](compute.md) | Yes | Yes | Yes | Yes |
> | [Hull and Domain Shaders](tessellation.md) | Yes | Yes | Yes | Yes |
> | [Texture Resource Arrays](resources.md#resource-dimensions) | Yes | Yes | Yes | Yes |
> | [Cubemap Resource Arrays](resources.md#resource-dimensions) | Yes | Yes | Yes | Yes |
> | [BC1 to BC7 Compression](formats.md#block-compressed-formats) | Yes | Yes | Yes | Yes |
> | [Alpha-to-coverage](output-merger.md#alpha-to-coverage) | Yes | Yes | Yes | Yes |
> | [Logic Operations (Output Merger)](output-merger.md#logic-operations) | Yes | Yes | Yes | Optional |
> | Target-independent rasterization | Yes | Yes | Yes | No |
> | [Multiple render target(MRT) with ForcedSampleCount 1](rasterization.md#forced-sample-count) | Yes | Yes | Yes | Optional |
> | [Max forced sample count for UAV-only rendering](rasterization.md#forced-sample-count) | 16 | 16 | 16 | 8 |
> | Max Texture Dimension | 16384 | 16384 | 16384 | 16384 |
> | Max Cubemap Dimension | 16384 | 16384 | 16384 | 16384 |
> | Max Volume Extent | 2048 | 2048 | 2048 | 2048 |
> | Max Texture Repeat | 16384 | 16384 | 16384 | 16384 |
> | Max Anisotropy | 16 | 16 | 16 | 16 |
> | Max Primitive Count | 2^32 – 1 | 2^32 – 1 | 2^32 – 1 | 2^32 – 1 |
> | Max Vertex Index | 2^32 – 1 | 2^32 – 1 | 2^32 – 1 | 2^32 – 1 |
> | Max Input Slots | 32 | 32 | 32 | 32 |
> | Simultaneous Render Targets | 8 | 8 | 8 | 8 |
> | Occlusion Queries | Yes | Yes | Yes | Yes |
> | Separate Alpha Blend | Yes | Yes | Yes | Yes |
> | Mirror Once | Yes | Yes | Yes | Yes |
> | Overlapping Vertex Elements | Yes | Yes | Yes | Yes |
> | Independent Write Masks | Yes | Yes | Yes | Yes |
> | Instancing | Yes | Yes | Yes | Yes |
>
> - ³ Higher tiers are optional.

<!-- d3d12-review-alert:end:devices-capabilities:earlier-feature-levels:2:modified:migration-7db5d1d1d9b44379-0 -->


<ins><!-- d3d12-review-inline:begin:devices-capabilities:D095-shader-baseline:0:authored:migration-9a7d58f4e9a52aef-0 -->Feature levels `12_0` and `12_1` do not require Shader Model 6 support. Shader model support is reported independently by `D3D12_FEATURE_SHADER_MODEL`. See [shader model negotiation](#shader-model-negotiation).<!-- d3d12-review-inline:end:devices-capabilities:D095-shader-baseline:0:authored:migration-9a7d58f4e9a52aef-0 --></ins>

<a id="feature-level-12-2"></a>

### Feature level 12_2

The runtime queries the graphics driver for the 12_2 feature level in the same manner it queries for other feature levels.

> Remark
>
>While feature level 12_2 could be inferred based on the right set of caps being at the right values, the runtime does not do this because inferring feature levels goes against pre-existing designs. Feature level 12_2 is something explicitly reported by the driver.

The enumeration value for 12_2 is expressed as follows:
<a id="d3d-feature-level"></a>

```cpp
typedef
enum D3D_FEATURE_LEVEL
{
    // ...
	D3D_FEATURE_LEVEL_12_2 = 0xc200

} 	D3D_FEATURE_LEVEL;
```

Feature level 12_2 is requested in the same manner as other feature levels, e.g., when creating a device:
```cpp
    ComPtr<ID3D12Device> device;
    D3D_FEATURE_LEVEL featureLevel = D3D_FEATURE_LEVEL_12_2;
    HRESULT hr = D3D12CreateDevice(nullptr, featureLevel, IID_PPV_ARGS(&device));
    if (SUCCEEDED(hr))
    {
        // feature level is supported by default adapter
    }
```

Feature level 12_2 is expressed in terms of capabilities and feature tiers directly queryable through CheckFeatureSupport.

If a device is feature level 12_2, it has

<!-- d3d12-review-alert:begin:devices-capabilities:12-2-matrix:2:modified:migration-32c4cfcc49f9f9c9-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Feature                                                                 | 12_2 minimum         | Public spec
> | :--- | --- | --- |
> |Required driver model                                                    | WDDM 2.0	                  | |
> |Shader Model	                                                          | 6.5                           |[Link](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_ShaderModel6_5.html)
> |Raytracing tier	                                                      | Tier 1.1                      |[Link](#raytracing-tiers)
> |Variable shading rate                                                    | Tier 2                        |[Link](pixel-shaders.md#vrs)
> |Mesh shader tier	                                                      | Tier 1                        |[Link](amplification-and-mesh-shaders.md#availability)
> |Sampler feedback	                                                      | Tier 0.9                      |[Link](common-shader-internals.md#sampler-feedback)
> |Resource Binding Tier	                                                  | Tier 3                        |[Link](binding.md#binding-capabilities)
> |Tiled Resources	                                                      | Tier 3 | |
> |Conservative Rasterization                                               | Tier 3                        |[Link](rasterization.md#conservative-overview)
> |Root signature version	                                                      | 1.1                           |[Link](binding.md#d3d-root-signature-version)
> |DepthBoundsTestSupported	                                              | TRUE                          |[Link](output-merger.md#depth-bounds)
> |WriteBufferImmediateSupportFlags	                                      | Direct, Compute, Bundle | |
> |MaxGPUVirtualAddressBitsPerResource                                      | 40, on 64-bit processes | |
> |MaxGPUVirtualAddressBitsPerProcess                                       | 40, on 64-bit processes | |

<!-- d3d12-review-alert:end:devices-capabilities:12-2-matrix:2:modified:migration-32c4cfcc49f9f9c9-0 -->

On feature level 12_2 devices, the two capabilities MaxGPUVirtualAddressBitsPerResource and MaxGPUVirtualAddressBitsPerProcess are guaranteed to be at least 40 for programs running in 64-bit processes (for example, x64-based processes are considered 64-bit processes). This idea pertains to process architecture which is not necessarily the same as CPU or operating system architecture.

There are no guarantees in particular regarding MaxGPUVirtualAddressBitsPerResource and MaxGPUVirtualAddressBitsPerProcess for 32-bit processes.

Additionally, it has the following flags set

<!-- d3d12-review-alert:begin:devices-capabilities:12-2-matrix:6 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Feature                                                                 | 12_2 value
> | :--- | --- |
> |WaveOps	                                                              | TRUE
> |OutputMergerLogicOp	                                                  | TRUE
> |VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation | TRUE
> |CopyQueueTimestampQueriesSupported	                                      | TRUE
> |CastingFullyTypedFormatSupported	                                      | TRUE
> |UnalignedBlockTexturesSupported	                                          | TRUE
> |Int64ShaderOps	                                                          | TRUE

<!-- d3d12-review-alert:end:devices-capabilities:12-2-matrix:6 -->

<a id="selector-catalog"></a>

## Capability selector catalog

<ins><!-- d3d12-review-inline:begin:devices-capabilities:catalog-conventions:0:authored:migration-ba474f32d4570ff7-0 -->Selector names omit the `D3D12_FEATURE_` prefix. `FeatureSupportDataSize` is `sizeof` the linked payload type, including inline arrays but excluding separately pointed-to storage. The caller initializes the listed inputs. Other fields are outputs unless the owner explicitly describes an in/out field.<!-- d3d12-review-inline:end:devices-capabilities:catalog-conventions:0:authored:migration-ba474f32d4570ff7-0 --></ins>

<!-- d3d12-review-alert:begin:devices-capabilities:catalog-table:0:authored:migration-1c3c908fa88edf99-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Selector | Value | Input / output convention | Payload / capability owner |
> | --- | --- | --- | --- |
> | `D3D12_OPTIONS` | 0 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS`](#d3d12_feature_data_d3d12_options) |
> | `ARCHITECTURE` | 1 | `NodeIndex` input. Other fields output | [`D3D12_FEATURE_DATA_ARCHITECTURE`](#d3d12_feature_data_architecture) |
> | `FEATURE_LEVELS` | 2 | `NumFeatureLevels`, `pFeatureLevelsRequested` input; array read; `MaxSupportedFeatureLevel` output | [`D3D12_FEATURE_DATA_FEATURE_LEVELS`](#feature-level-requests) |
> | `FORMAT_SUPPORT` | 3 | `Format` input; `Support1`, `Support2` output | [`D3D12_FEATURE_DATA_FORMAT_SUPPORT`](formats.md#format-query-cases) |
> | `MULTISAMPLE_QUALITY_LEVELS` | 4 | `Format`, `SampleCount`, `Flags` input; `NumQualityLevels` output | [`D3D12_FEATURE_DATA_MULTISAMPLE_QUALITY_LEVELS`](formats.md#format-query-cases) |
> | `FORMAT_INFO` | 5 | `Format` input; `PlaneCount` output | [`D3D12_FEATURE_DATA_FORMAT_INFO`](formats.md#format-query-cases) |
> | `GPU_VIRTUAL_ADDRESS_SUPPORT` | 6 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT`](resources.md#tiled-virtual-address) |
> | `SHADER_MODEL` | 7 | `HighestShaderModel` in/out request ceiling/result | [`D3D12_FEATURE_DATA_SHADER_MODEL`](#shader-model-negotiation) |
> | `D3D12_OPTIONS1` | 8 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS1`](#d3d12_feature_data_d3d12_options1) |
> | `PROTECTED_RESOURCE_SESSION_SUPPORT` | 10 | `NodeIndex` input; `Support` output | [`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT`](#d3d12_feature_data_protected_resource_session_support) |
> | `ROOT_SIGNATURE` | 12 | `HighestVersion` in/out request ceiling/result | [`D3D12_FEATURE_DATA_ROOT_SIGNATURE`](binding.md#d3d-root-signature-version) |
> | `ARCHITECTURE1` | 16 | `NodeIndex` input. Other fields output | [`D3D12_FEATURE_DATA_ARCHITECTURE1`](#d3d12_feature_data_architecture1) |
> | `D3D12_OPTIONS2` | 18 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS2`](#d3d12_feature_data_d3d12_options2) |
> | `SHADER_CACHE` | 19 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_SHADER_CACHE`](#d3d12_feature_data_shader_cache) |
> | `COMMAND_QUEUE_PRIORITY` | 20 | `CommandListType`, `Priority` input; `PriorityForTypeIsSupported` output | [`D3D12_FEATURE_DATA_COMMAND_QUEUE_PRIORITY`](#d3d12_feature_data_command_queue_priority) |
> | `D3D12_OPTIONS3` | 21 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS3`](#d3d12_feature_data_d3d12_options3) |
> | `EXISTING_HEAPS` | 22 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_EXISTING_HEAPS`](#d3d12_feature_data_existing_heaps) |
> | `D3D12_OPTIONS4` | 23 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS4`](#d3d12_feature_data_d3d12_options4) |
> | `SERIALIZATION` | 24 | `NodeIndex` input; `HeapSerializationTier` output | [`D3D12_FEATURE_DATA_SERIALIZATION`](#d3d12_feature_data_serialization) |
> | `CROSS_NODE` | 25 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_CROSS_NODE`](#d3d12_feature_data_cross_node) |
> | `D3D12_OPTIONS5` | 27 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS5`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options5) |
> | `DISPLAYABLE` | 28 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_DISPLAYABLE`](#d3d12_feature_data_displayable) |
> | `D3D12_OPTIONS6` | 30 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS6`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6) |
> | `QUERY_META_COMMAND` | 31 | `CommandId`, `NodeMask`, query input pointer/size and output pointer/size input; pointed-to output buffer written | [`D3D12_FEATURE_DATA_QUERY_META_COMMAND`](#d3d12_feature_data_query_meta_command) |
> | `D3D12_OPTIONS7` | 32 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS7`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options7) |
> | `PROTECTED_RESOURCE_SESSION_TYPE_COUNT` | 33 | `NodeIndex` input; `Count` output | [`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT`](#d3d12_feature_data_protected_resource_session_type_count) |
> | `PROTECTED_RESOURCE_SESSION_TYPES` | 34 | `NodeIndex`, `Count`, `pTypes` input; pointed-to GUID array output; count matches TYPE_COUNT result | [`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPES`](#d3d12_feature_data_protected_resource_session_types) |
> | `D3D12_OPTIONS8` | 36 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS8`](formats.md#bc-dimensions) |
> | `D3D12_OPTIONS9` | 37 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS9`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options9) |
> | `D3D12_OPTIONS10` | 39 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS10`](pixel-shaders.md#d3d12_feature_data_d3d12_options10) |
> | `D3D12_OPTIONS11` | 40 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS11`](#d3d12_feature_data_d3d12_options11) |
> | `D3D12_OPTIONS12` | 41 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS12`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options12) |
> | `D3D12_OPTIONS13` | 42 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS13`](#d3d12_feature_data_d3d12_options13) |
> | `D3D12_OPTIONS14` | 43 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS14`](#d3d12_feature_data_d3d12_options14) |
> | `D3D12_OPTIONS15` | 44 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS15`](#d3d12_feature_data_d3d12_options15) |
> | `D3D12_OPTIONS16` | 45 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS16`](#d3d12_feature_data_d3d12_options16) |
> | `D3D12_OPTIONS17` | 46 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS17`](#d3d12_feature_data_d3d12_options17) |
> | `D3D12_OPTIONS18` | 47 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS18`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options18) |
> | `D3D12_OPTIONS19` | 48 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS19`](#d3d12_feature_data_d3d12_options19) |
> | `D3D12_OPTIONS20` | 49 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS20`](#d3d12_feature_data_d3d12_options20) |
> | `PREDICATION` | 50 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_PREDICATION`](#d3d12_feature_data_predication) |
> | `PLACED_RESOURCE_SUPPORT_INFO` | 51 | `Format`, `Dimension`, `DestHeapProperties` input; `Supported` output | [`D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO`](#d3d12_feature_data_placed_resource_support_info) |
> | `HARDWARE_COPY` | 52 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_HARDWARE_COPY`](#d3d12_feature_data_hardware_copy) |
> | `D3D12_OPTIONS21` | 53 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS21`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options21) |
> | `D3D12_TIGHT_ALIGNMENT` | 54 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_TIGHT_ALIGNMENT`](resources.md#tight-alignment) |
> | `APPLICATION_SPECIFIC_DRIVER_STATE` | 56 | No inputs; `Supported` output | [`D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE`](#d3d12_feature_data_application_specific_driver_state) |
> | `BYTECODE_BYPASS_HASH_SUPPORTED` | 57 | No inputs; `Supported` output | [`D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED`](#d3d12_feature_data_bytecode_bypass_hash_supported) |
> | `HARDWARE_SCHEDULING_QUEUE_GROUPINGS` | 60 | No inputs; `ComputeQueuesPer3DQueue` output | [`D3D12_FEATURE_DATA_HARDWARE_SCHEDULING_QUEUE_GROUPINGS`](execution.md#hardware-scheduling-queue-groupings) |
> | `SHADER_CACHE_ABI_SUPPORT` | 61 | No inputs; adapter family array, ABI range and compiler/profile versions output | [`D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT`](#d3d12_feature_data_shadercache_abi_support) |
> | `BARRIER_LAYOUT` | 64 | `CommandListType`, `Layout` input; `Supported` output | [`D3D12_FEATURE_DATA_BARRIER_LAYOUT`](#d3d12_feature_data_barrier_layout) |
> | `D3D12_OPTIONS22` | 65 | No inputs; payload fields output | [`D3D12_FEATURE_DATA_D3D12_OPTIONS22`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options22) |

<!-- d3d12-review-alert:end:devices-capabilities:catalog-table:0:authored:migration-1c3c908fa88edf99-0 -->

<ins><!-- d3d12-review-inline:begin:devices-capabilities:fence-catalog:0:authored:migration-51f01037fe1f5698-0 -->For `D3D12_FEATURE_FENCE_BARRIERS`, use [`D3D12_FEATURE_DATA_FENCE_BARRIERS`](fence-barriers.md#availability) and `sizeof(D3D12_FEATURE_DATA_FENCE_BARRIERS)`. That contract defines the field directions and availability.<!-- d3d12-review-inline:end:devices-capabilities:fence-catalog:0:authored:migration-51f01037fe1f5698-0 --></ins>

<a id="standalone-query-payloads"></a>

### Standalone query payloads

<a id="d3d12_feature_data_d3d12_options"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS {
  BOOL                                  DoublePrecisionFloatShaderOps;
  BOOL                                  OutputMergerLogicOp;
  D3D12_SHADER_MIN_PRECISION_SUPPORT    MinPrecisionSupport;
  D3D12_TILED_RESOURCES_TIER            TiledResourcesTier;
  D3D12_RESOURCE_BINDING_TIER           ResourceBindingTier;
  BOOL                                  PSSpecifiedStencilRefSupported;
  BOOL                                  TypedUAVLoadAdditionalFormats;
  BOOL                                  ROVsSupported;
  D3D12_CONSERVATIVE_RASTERIZATION_TIER ConservativeRasterizationTier;
  UINT                                  MaxGPUVirtualAddressBitsPerResource;
  BOOL                                  StandardSwizzle64KBSupported;
  D3D12_CROSS_NODE_SHARING_TIER         CrossNodeSharingTier;
  BOOL                                  CrossAdapterRowMajorTextureSupported;
  BOOL                                  VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation;
  D3D12_RESOURCE_HEAP_TIER              ResourceHeapTier;
} D3D12_FEATURE_DATA_D3D12_OPTIONS;
```

##### Members

`DoublePrecisionFloatShaderOps`

Specifies whether **double** types are allowed for shader operations. If **TRUE**, double types are allowed; otherwise **FALSE**. The supported operations are equivalent to D3D11's **ExtendedDoublesShaderInstructions** member of the [D3D11_FEATURE_DATA_D3D11_OPTIONS](https://learn.microsoft.com/en-us/windows/desktop/api/d3d11/ns-d3d11-d3d11_feature_data_d3d11_options) structure.

To use any HLSL shader that is compiled with a **double** type, the runtime must set **DoublePrecisionFloatShaderOps** to **TRUE**.

`OutputMergerLogicOp`

Specifies whether logic operations are available in blend state. The runtime sets this member to **TRUE** if logic operations are available in blend state and **FALSE** otherwise. <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-D3D12_FEATURE_DATA_D3D12_OPTIONS:7:modified:migration-1f0530e9205a9e66-0 -->For D3D12 graphics devices, this member is optional at feature level 11_0 and **TRUE** at feature level 11_1 or higher.<!-- d3d12-review-inline:end:devices-capabilities:standalone-D3D12_FEATURE_DATA_D3D12_OPTIONS:7:modified:migration-1f0530e9205a9e66-0 --></ins>

`MinPrecisionSupport`

A combination of [D3D12_SHADER_MIN_PRECISION_SUPPORT](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12/ne-d3d12-d3d12_shader_min_precision_support)-typed values that are combined by using a bitwise OR operation. The resulting value specifies minimum precision levels that the driver supports for shader stages. A value of zero indicates that the driver supports only full 32-bit precision for all shader stages.

`TiledResourcesTier`

Specifies whether the hardware and driver support tiled resources. The runtime sets this member to a [D3D12_TILED_RESOURCES_TIER](resources.md#d3d12-tiled-resources-tier)-typed value that indicates if the hardware and driver support tiled resources and at what tier level.

`ResourceBindingTier`

Specifies the level at which the hardware and driver support resource binding. The runtime sets this member to a [D3D12_RESOURCE_BINDING_TIER](binding.md#binding-capabilities)-typed value that indicates the tier level.

`PSSpecifiedStencilRefSupported`

Specifies whether pixel shader stencil ref is supported. If **TRUE**, it's supported; otherwise **FALSE**.

`TypedUAVLoadAdditionalFormats`

Specifies whether the loading of additional formats for typed unordered-access views (UAVs) is supported. If **TRUE**, it's supported; otherwise **FALSE**.

`ROVsSupported`

Specifies whether [Rasterizer Order Views](pixel-shaders.md#rovs) (ROVs) are supported. If **TRUE**, they're supported; otherwise **FALSE**.

`ConservativeRasterizationTier`

Specifies the level at which the hardware and driver support conservative rasterization. The runtime sets this member to a [D3D12_CONSERVATIVE_RASTERIZATION_TIER](rasterization.md#conservative)-typed value that indicates the tier level.

`MaxGPUVirtualAddressBitsPerResource`

Don't use this field; instead, use the [D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT](resources.md#d3d12-feature-data-gpu-virtual-address-support) query (a structure with a **MaxGPUVirtualAddressBitsPerResource** member), which is more accurate.

`StandardSwizzle64KBSupported`

TRUE if the hardware supports textures with the 64KB standard swizzle pattern. Support for this pattern enables zero-copy texture optimizations while providing near-equilateral locality for each dimension within the texture. For texture swizzle options and restrictions, see [D3D12_TEXTURE_LAYOUT](resources.md#d3d12-texture-layout).

`CrossNodeSharingTier`

A [D3D12_CROSS_NODE_SHARING_TIER](sharing-and-interoperability.md#cross-node-sharing-tier) enumeration constant that specifies the level of sharing across nodes of an adapter that has multiple nodes, such as Tier 1 Emulated, Tier 1, or Tier 2.

`CrossAdapterRowMajorTextureSupported`

FALSE means the device only supports copy operations to and from cross-adapter row-major textures. TRUE means the device supports shader resource views, unordered access views, and render target views of cross-adapter row-major textures. "Cross-adapter" means between multiple adapters (even from different IHVs).

`VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation`

Whether the viewport (VP) and Render Target (RT) array index from any shader feeding the rasterizer are supported without geometry shader emulation. Compare the **VPAndRTArrayIndexFromAnyShaderFeedingRasterizer** member of the [D3D11_FEATURE_DATA_D3D11_OPTIONS3](https://learn.microsoft.com/en-us/windows/desktop/api/d3d11/ns-d3d11-d3d11_feature_data_d3d11_options3) structure. In [ID3D12ShaderReflection::GetRequiresFlags](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12shader/nf-d3d12shader-id3d12shaderreflection-getrequiresflags), see the #define D3D\_SHADER\_REQUIRES\_VIEWPORT\_AND\_RT\_ARRAY\_INDEX\_FROM\_ANY\_SHADER\_FEEDING\_RASTERIZER.

`ResourceHeapTier`

Specifies the level at which the hardware and driver require heap attribution related to resource type. The runtime sets this member to a [D3D12_RESOURCE_HEAP_TIER](resources.md#resource-heap-tiers) enumeration constant.

##### Context

See [D3D12_FEATURE](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12/ne-d3d12-d3d12_feature).

<a id="d3d12_feature_data_d3d12_options1"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS1

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS1 {
  BOOL WaveOps;
  UINT WaveLaneCountMin;
  UINT WaveLaneCountMax;
  UINT TotalLaneCount;
  BOOL ExpandedComputeResourceStates;
  BOOL Int64ShaderOps;
} D3D12_FEATURE_DATA_D3D12_OPTIONS1;
```

##### Members

`WaveOps`

True if the driver supports HLSL 6.0 wave operations.

`WaveLaneCountMin`

Specifies the baseline number of lanes in the SIMD wave that this implementation can support. This term is sometimes known as "wavefront size" or "warp width". Currently apps should rely only on this minimum value for sizing workloads.

`WaveLaneCountMax`

Specifies the maximum number of lanes in the SIMD wave that this implementation can support.

`TotalLaneCount`

Specifies the total number of SIMD lanes on the hardware.

`ExpandedComputeResourceStates`

Indicates transitions are possible in and out of the CBV, and indirect argument states, on compute command lists. If [CheckFeatureSupport](#id3d12device-checkfeaturesupport) succeeds this value will always be true.

`Int64ShaderOps`

Indicates that <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-D3D12_FEATURE_DATA_D3D12_OPTIONS1:14:modified:source-9ecc5ae4d7e470bc-0-0 -->64-bit<!-- d3d12-review-inline:end:devices-capabilities:standalone-D3D12_FEATURE_DATA_D3D12_OPTIONS1:14:modified:source-9ecc5ae4d7e470bc-0-0 --></ins> integer operations are supported.

<a id="d3d12_feature_data_d3d12_options2"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS2

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS2 {
  BOOL                                     DepthBoundsTestSupported;
  D3D12_PROGRAMMABLE_SAMPLE_POSITIONS_TIER ProgrammableSamplePositionsTier;
} D3D12_FEATURE_DATA_D3D12_OPTIONS2;
```

##### Members

`DepthBoundsTestSupported`

On return, contains true if depth-bounds tests are supported; otherwise, false.

`ProgrammableSamplePositionsTier`

On return, contains a value that indicates the level of support offered for programmable sample positions.

##### Context

Use this structure with [CheckFeatureSupport](#id3d12device-checkfeaturesupport) to determine the level of support offered for the optional Depth-bounds test and programmable sample positions features.

See the enumeration constant D3D12\_FEATURE\_D3D12\_OPTIONS2 in the [D3D12_FEATURE](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12/ne-d3d12-d3d12_feature) enumeration.

<a id="d3d12_feature_data_d3d12_options3"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS3

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS3 {
  BOOL                             CopyQueueTimestampQueriesSupported;
  BOOL                             CastingFullyTypedFormatSupported;
  D3D12_COMMAND_LIST_SUPPORT_FLAGS WriteBufferImmediateSupportFlags;
  D3D12_VIEW_INSTANCING_TIER       ViewInstancingTier;
  BOOL                             BarycentricsSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS3;
```

##### Members

`CopyQueueTimestampQueriesSupported`

Indicates whether timestamp queries are supported on copy queues.

`CastingFullyTypedFormatSupported`

Indicates whether casting from one fully typed format to another, compatible, format is supported.

`WriteBufferImmediateSupportFlags`

Indicates the kinds of command lists that support the ability to write an immediate value directly from the command stream into a specified buffer.

`ViewInstancingTier`

Indicates the level of support the adapter has for view instancing.

`BarycentricsSupported`

Indicates whether barycentrics are supported.

<a id="d3d12_feature_data_d3d12_options4"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS4

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS4 {
  BOOL                                     MSAA64KBAlignedTextureSupported;
  D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER SharedResourceCompatibilityTier;
  BOOL                                     Native16BitShaderOpsSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS4;
```

##### Members

`MSAA64KBAlignedTextureSupported`

Indicates whether 64KB-aligned MSAA textures are supported.

[`SharedResourceCompatibilityTier`](sharing-and-interoperability.md#cross-api-compatibility)

Indicates the tier of cross-API sharing support.

`Native16BitShaderOpsSupported`

Indicates native 16-bit shader operations are supported. These operations require shader model 6\_2. For more information, see the [16-Bit Scalar Types](https://github.com/microsoft/DirectXShaderCompiler/wiki/16-Bit-Scalar-Types) HLSL reference.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:D111-sharing-capability-domains:0:authored:migration-c292f27b5f74a947-0 -->See [sharing capability domains](sharing-and-interoperability.md#adapter-domains) for how linked node sharing, unlinked cross-adapter sharing and cross-API resource compatibility differ.<!-- d3d12-review-inline:end:devices-capabilities:D111-sharing-capability-domains:0:authored:migration-c292f27b5f74a947-0 --></ins>

<a id="d3d12_feature_data_d3d12_options5"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS5

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS5
{
    BOOL SRVOnlyTiledResourceTier3;
    D3D12_RENDER_PASS_TIER RenderPassesTier;
    D3D12_RAYTRACING_TIER RaytracingTier;
} D3D12_FEATURE_DATA_D3D12_OPTIONS5;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options5-field-owners:0 -->`SRVOnlyTiledResourceTier3`: [read-only volume tiled resources](resources.md#tiled-tiers).<!-- d3d12-review-inline:end:devices-capabilities:options5-field-owners:0 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options5-field-owners:1 -->`RenderPassesTier`: [render pass support tiers](output-merger.md#render-pass-support).<!-- d3d12-review-inline:end:devices-capabilities:options5-field-owners:1 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options5-field-owners:2 -->`RaytracingTier`: [raytracing support tiers](#raytracing-tiers).<!-- d3d12-review-inline:end:devices-capabilities:options5-field-owners:2 --></ins>

<a id="raytracing-tiers"></a>

##### Raytracing support tiers

<ins><!-- d3d12-review-inline:begin:devices-capabilities:CAP-raytracing-tier-scope:0:authored:migration-169e235d45bdf39c-0 -->`RaytracingTier` reports the device's overall raytracing tier. See [Acceleration structures](acceleration-structures.md#availability), [Ray traversal](ray-traversal.md#inline-raytracing), [Raytracing shader pipelines](raytracing-pipelines.md#availability-and-driver-responsibilities) and [raytracing state object availability](state-objects.md#availability) for the behavior each tier enables.<!-- d3d12-review-inline:end:devices-capabilities:CAP-raytracing-tier-scope:0:authored:migration-169e235d45bdf39c-0 --></ins>

<a id="d3d12_raytracing_tier"></a>

###### D3D12_RAYTRACING_TIER

```cpp
typedef enum D3D12_RAYTRACING_TIER
{
    D3D12_RAYTRACING_TIER_NOT_SUPPORTED = 0,
    D3D12_RAYTRACING_TIER_1_0 = 10,
    D3D12_RAYTRACING_TIER_1_1 = 11,
    D3D12_RAYTRACING_TIER_1_2 = 12,
} D3D12_RAYTRACING_TIER;
```

Level of raytracing support on the device. Queried via
[CheckFeatureSupport()](#id3d12device-checkfeaturesupport).

<!-- d3d12-review-alert:begin:devices-capabilities:CAP-raytracing-tier-definitions:2:modified:migration-3445426130ba5167-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> Value                               | Definition
> -----                               | ----------
> `D3D12_RAYTRACING_TIER_NOT_SUPPORTED` | No support for raytracing on the device. Attempts to create any raytracing related object will fail and using raytracing related APIs on command lists results in undefined behavior.
> `D3D12_RAYTRACING_TIER_1_0` | The device supports the full raytracing functionality described in the unified raytracing chapters, except features added in higher tiers listed below.
> `D3D12_RAYTRACING_TIER_1_1` | Adds: <li>Support for indirect DispatchRays() calls (ray generation shader invocation) via [ExecuteIndirect()](indirect-execution.md#executeindirect).</li><li>Support for [incremental additions to existing state objects](state-objects.md#addtostateobject) via [AddToStateObject()](state-objects.md#addtostateobject).</li><li>Support for [inline raytracing](ray-traversal.md#inline-raytracing) via [RayQuery](ray-traversal.md#rayquery) objects declarable in any shader stage.</li><li>[GeometryIndex()](raytracing-pipelines.md#geometryindex) intrinsic added to relevant raytracing shaders, for applications that wish to distinguish geometries manually in shaders in addition to or instead of by burning shader table slots.</li><li>Additional [ray flags](ray-traversal.md#ray-flags), `RAY_FLAG_SKIP_TRIANGLES` and `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES`.</li><li>New version of raytracing pipeline config subobject, [D3D12_RAYTRACING_PIPELINE_CONFIG1](state-objects.md#d3d12_raytracing_pipeline_config1), adding a flags field, [D3D12_RAYTRACING_PIPELINE_FLAGS](state-objects.md#d3d12_raytracing_pipeline_flags). The equivalent subobject in HLSL is [RaytracingPipelineConfig1](state-objects.md#dxil-raytracing-pipeline-config1).  The available flags, `D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_TRIANGLES` and `D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_PROCEDURAL_PRIMITIVES` (minus `D3D12_` when defined in HLSL) behave like OR'ing the equivalent RAY_FLAGS above into any [TraceRay()](raytracing-pipelines.md#traceray) call in a raytracing pipeline, except that these do not show up in a [RayFlags()](raytracing-pipelines.md#rayflags) call from a shader. Implementations may be able to make pipeline optimizations knowing that one of the primitive types can be skipped.</li><li>Additional vertex formats supported for acceleration structure build input as part of [D3D12_RAYTRACING_GEOMETRY_TRIANGLES_DESC](acceleration-structures.md#d3d12_raytracing_geometry_triangles_desc).</li>
> `D3D12_RAYTRACING_TIER_1_2` |Adds:<li>[Opacity Micromaps](acceleration-structures.md#opacity-micromaps)</li><li>[Shader Execution Reordering](raytracing-pipelines.md#shader-execution-reordering)</li><li>The parts of these features involving shader code, which would be all of Shader Execution Reordering, as well as a small portion of Opacity Micromaps, exist in Shader Model 6.9.</li><li>All devices that support raytracing at all (`D3D12_RAYTRACING_TIER_1_0`+) and support Shader Model 6.9 must support [Shader Execution Reordering](raytracing-pipelines.md#shader-execution-reordering).  `D3D12_RAYTRACING_TIER_1_2` simply means the device supports all of the features listed here.</li>

<!-- d3d12-review-alert:end:devices-capabilities:CAP-raytracing-tier-definitions:2:modified:migration-3445426130ba5167-0 -->

<a id="d3d12_feature_data_d3d12_options6"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS6

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS6
{
    BOOL AdditionalShadingRatesSupported;
    BOOL PerPrimitiveShadingRateSupportedWithViewportIndexing;
    D3D12_VARIABLE_SHADING_RATE_TIER VariableShadingRateTier;
    UINT ShadingRateImageTileSize;
    BOOL BackgroundProcessingSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS6;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options6-field-owners:0 -->`AdditionalShadingRatesSupported`: [coarse shading sizes and MSAA support](pixel-shaders.md#vrs-support).<!-- d3d12-review-inline:end:devices-capabilities:options6-field-owners:0 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options6-field-owners:1 -->`PerPrimitiveShadingRateSupportedWithViewportIndexing`: [VRS tier capabilities](pixel-shaders.md#vrs-tiering).<!-- d3d12-review-inline:end:devices-capabilities:options6-field-owners:1 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options6-field-owners:2 -->`VariableShadingRateTier`: [VRS tiers](pixel-shaders.md#vrs-tiering).<!-- d3d12-review-inline:end:devices-capabilities:options6-field-owners:2 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options6-field-owners:3 -->`ShadingRateImageTileSize`: [screen-space shading rate image](pixel-shaders.md#vrs-image).<!-- d3d12-review-inline:end:devices-capabilities:options6-field-owners:3 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options6-field-owners:4 -->`BackgroundProcessingSupported`: [background processing control](execution.md#id3d12device6-setbackgroundprocessingmode).<!-- d3d12-review-inline:end:devices-capabilities:options6-field-owners:4 --></ins>

<a id="d3d12_feature_data_d3d12_options7"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS7

<a id="d3d12-sampler-feedback-tier"></a>

```cpp
enum D3D12_SAMPLER_FEEDBACK_TIER
{
    D3D12_SAMPLER_FEEDBACK_TIER_NOT_SUPPORTED = 0,
    D3D12_SAMPLER_FEEDBACK_TIER_0_9 = 90,
    D3D12_SAMPLER_FEEDBACK_TIER_1_0 = 100
};
```

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS7
{
    D3D12_MESH_SHADER_TIER MeshShaderTier;
    D3D12_SAMPLER_FEEDBACK_TIER SamplerFeedbackTier;

} D3D12_FEATURE_DATA_D3D12_OPTIONS7;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options7-field-owners:0 -->`MeshShaderTier`: [mesh and amplification shader support](amplification-and-mesh-shaders.md#availability).<!-- d3d12-review-inline:end:devices-capabilities:options7-field-owners:0 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options7-field-owners:1 -->`SamplerFeedbackTier`: [sampler feedback tiers](common-shader-internals.md#feedback-capability-tiers).<!-- d3d12-review-inline:end:devices-capabilities:options7-field-owners:1 --></ins>

<a id="d3d12_feature_data_d3d12_options9"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS9

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS9
{
    BOOL MeshShaderPipelineStatsSupported;
    BOOL MeshShaderSupportsFullRangeRenderTargetArrayIndex;
    BOOL AtomicInt64OnTypedResourceSupported;
    BOOL AtomicInt64OnGroupSharedSupported;
    BOOL DerivativesInMeshAndAmplificationShadersSupported;
    D3D12_WAVE_MMA_TIER WaveMMATier;
} D3D12_FEATURE_DATA_D3D12_OPTIONS9;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options9-field-owners:0 -->`MeshShaderPipelineStatsSupported`: [AS/MS pipeline statistics](counters-queries-and-predication.md#mesh-statistics).<!-- d3d12-review-inline:end:devices-capabilities:options9-field-owners:0 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options9-field-owners:1 -->`MeshShaderSupportsFullRangeRenderTargetArrayIndex`: [render target array index range](amplification-and-mesh-shaders.md#render-target-array-index).<!-- d3d12-review-inline:end:devices-capabilities:options9-field-owners:1 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:IF01-options9-typed-atomic:0 -->`AtomicInt64OnTypedResourceSupported` is a boolean that specifies whether typed resource 64-bit integer atomics are supported.<!-- d3d12-review-inline:end:devices-capabilities:IF01-options9-typed-atomic:0 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:IF01-options9-groupshared-atomic:0 -->`AtomicInt64OnGroupSharedSupported` is a boolean that specifies whether 64-bit integer atomics are supported on `groupshared` variables.<!-- d3d12-review-inline:end:devices-capabilities:IF01-options9-groupshared-atomic:0 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options9-field-owners:2 -->`DerivativesInMeshAndAmplificationShadersSupported`: [mesh and amplification shader derivatives](amplification-and-mesh-shaders.md#derivatives).<!-- d3d12-review-inline:end:devices-capabilities:options9-field-owners:2 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:IF01-options9-atomic-availability:0:authored:migration-bd78f9319cc95fe1-0 -->These two atomic capabilities are optional in Shader Model 6.6.
See [64-bit integer atomic capabilities](../HLSL_SM_6_6_Int64_and_Float_Atomics.md#capability-queries)
for their operations and resource scope.<!-- d3d12-review-inline:end:devices-capabilities:IF01-options9-atomic-availability:0:authored:migration-bd78f9319cc95fe1-0 --></ins>

<a id="d3d12_feature_data_d3d12_options11"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS11

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS11 {
  BOOL AtomicInt64OnDescriptorHeapResourceSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS11;
```

##### Members

`AtomicInt64OnDescriptorHeapResourceSupported`

Indicates whether or not 64-bit integer atomics on resources in descriptor heaps are supported. `true` if supported, otherwise `false`.

<a id="d3d12_feature_data_d3d12_options12"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS12

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS12
{
    D3D12_TRI_STATE MSPrimitivesPipelineStatisticIncludesCulledPrimitives;
    BOOL EnhancedBarriersSupported;
    BOOL RelaxedFormatCastingSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS12;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options12-field-owners:0 -->`MSPrimitivesPipelineStatisticIncludesCulledPrimitives`: [culled-primitive statistics](counters-queries-and-predication.md#culled-primitives).<!-- d3d12-review-inline:end:devices-capabilities:options12-field-owners:0 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options12-field-owners:1 -->`EnhancedBarriersSupported`: [enhanced barriers](synchronization.md#enhanced-barriers).<!-- d3d12-review-inline:end:devices-capabilities:options12-field-owners:1 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options12-field-owners:2 -->`RelaxedFormatCastingSupported`: [format casting](formats.md#casting).<!-- d3d12-review-inline:end:devices-capabilities:options12-field-owners:2 --></ins>

<a id="d3d12_feature_data_d3d12_options13"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS13

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS13 {
  BOOL UnrestrictedBufferTextureCopyPitchSupported;
  BOOL UnrestrictedVertexElementAlignmentSupported;
  BOOL InvertedViewportHeightFlipsYSupported;
  BOOL InvertedViewportDepthFlipsZSupported;
  BOOL TextureCopyBetweenDimensionsSupported;
  BOOL AlphaBlendFactorSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS13;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options13-field-owners:0:authored:migration-b2d57ef7396913c4-0 -->`UnrestrictedBufferTextureCopyPitchSupported` reports support for [unrestricted buffer texture copy row pitch and offset](resource-operations.md#copy-pitch).<!-- d3d12-review-inline:end:devices-capabilities:options13-field-owners:0:authored:migration-b2d57ef7396913c4-0 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options13-field-owners:0:authored:migration-435077f8532ef7c1-1 -->`UnrestrictedVertexElementAlignmentSupported` reports support for [unrestricted vertex element alignment](vertex-processing.md#alignment).<!-- d3d12-review-inline:end:devices-capabilities:options13-field-owners:0:authored:migration-435077f8532ef7c1-1 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options13-field-owners:0:authored:migration-f797d9a74db14977-2 -->`InvertedViewportHeightFlipsYSupported` reports support for [inverted viewports](rasterization.md#inverted-viewports).<!-- d3d12-review-inline:end:devices-capabilities:options13-field-owners:0:authored:migration-f797d9a74db14977-2 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options13-field-owners:0:authored:migration-cae1fdc389cfa4f8-3 -->`InvertedViewportDepthFlipsZSupported` reports support for [inverted viewports](rasterization.md#inverted-viewports).<!-- d3d12-review-inline:end:devices-capabilities:options13-field-owners:0:authored:migration-cae1fdc389cfa4f8-3 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options13-field-owners:0:authored:migration-47ef92d10d368644-4 -->`TextureCopyBetweenDimensionsSupported` reports support for [texture copy between inequal dimension textures](resource-operations.md#copy-pitch).<!-- d3d12-review-inline:end:devices-capabilities:options13-field-owners:0:authored:migration-47ef92d10d368644-4 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options13-field-owners:0:authored:migration-e25e5fb013134970-5 -->`AlphaBlendFactorSupported` reports support for [alpha blend factor](output-merger.md#alpha-factors).<!-- d3d12-review-inline:end:devices-capabilities:options13-field-owners:0:authored:migration-e25e5fb013134970-5 --></ins>

<a id="heap-serialization-capability"></a>
<a id="d3d12_feature_data_serialization"></a>

#### D3D12_FEATURE_DATA_SERIALIZATION

<a id="d3d12-heap-serialization-tier"></a>

```cpp
typedef enum D3D12_HEAP_SERIALIZATION_TIER
{
    D3D12_HEAP_SERIALIZATION_TIER_0 = 0,
    D3D12_HEAP_SERIALIZATION_TIER_10 = 10,
} D3D12_HEAP_SERIALIZATION_TIER;
```

##### Constants

<!-- d3d12-review-alert:begin:devices-capabilities:OI5-serialization-tiers:0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Constant | Value | Meaning |
> |---|---|---|
> | `D3D12_HEAP_SERIALIZATION_TIER_0` | `(0)` | Indicates that heap serialization is not supported. |
> | `D3D12_HEAP_SERIALIZATION_TIER_10` | `(10)` | Indicates that heap serialization is supported. Your application can serialize resource data in heaps through copying APIs such as [CopyResource](resource-operations.md#copyresource), without necessarily requiring an explicit [state transition](synchronization.md#legacy-promotion-and-decay) of resources on those heaps. |

<!-- d3d12-review-alert:end:devices-capabilities:OI5-serialization-tiers:0 -->

```cpp
typedef struct D3D12_FEATURE_DATA_SERIALIZATION
{
    UINT NodeIndex;
    D3D12_HEAP_SERIALIZATION_TIER HeapSerializationTier;
} D3D12_FEATURE_DATA_SERIALIZATION;
```

##### Members

`NodeIndex`

An input field, indicating the adapter index to query.

[`HeapSerializationTier`](#d3d12-heap-serialization-tier)

An output field, indicating the tier of heap serialization support.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:OI5-serialization-query:0:authored:migration-6e88844d77c28074-0 -->The public heap serialization capability is available starting with Windows 10 Build 20348. `ID3D12Device::CheckFeatureSupport(D3D12_FEATURE_SERIALIZATION, ...)` uses `D3D12_FEATURE_DATA_SERIALIZATION.NodeIndex` to select the adapter node and returns `HeapSerializationTier`.<!-- d3d12-review-inline:end:devices-capabilities:OI5-serialization-query:0:authored:migration-6e88844d77c28074-0 --></ins>

<a id="d3d12_feature_data_protected_resource_session_support"></a>

#### D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT {
  UINT                                           NodeIndex;
  D3D12_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAGS Support;
} D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT;
```

##### Members

`NodeIndex`

An input field, indicating the adapter index to query.

`Support`

<ins><!-- d3d12-review-inline:begin:devices-capabilities:protected-session-support:0:authored:migration-d036df74d072d99f-0 -->`Support` is an output mask of [D3D12_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAGS](resources.md#d3d12-protected-resource-session-support-flags): `NONE` reports no support, and `SUPPORTED` reports support on the selected node. See the [protected resource contract](../ProtectedResources.md) for session creation and protected operations.<!-- d3d12-review-inline:end:devices-capabilities:protected-session-support:0:authored:migration-d036df74d072d99f-0 --></ins>

<a id="d3d12_feature_data_shader_cache"></a>

#### D3D12_FEATURE_DATA_SHADER_CACHE

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_SHADER_CACHE {
  D3D12_SHADER_CACHE_SUPPORT_FLAGS SupportFlags;
} D3D12_FEATURE_DATA_SHADER_CACHE;
```

##### Members

[`SupportFlags`](shader-delivery-and-caching.md#d3d12-shader-cache-support-flags)

Indicates the level of caching supported.

##### Context

Use this structure with [CheckFeatureSupport](#id3d12device-checkfeaturesupport) to determine the level of support offered for the optional shader-caching features.

See the enumeration constant D3D12\_FEATURE\_SHADER\_CACHE in the [D3D12_FEATURE](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12/ne-d3d12-d3d12_feature) enumeration.

<a id="d3d12_feature_data_command_queue_priority"></a>

#### D3D12_FEATURE_DATA_COMMAND_QUEUE_PRIORITY

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_COMMAND_QUEUE_PRIORITY {
  D3D12_COMMAND_LIST_TYPE CommandListType;
  UINT                    Priority;
  BOOL                    PriorityForTypeIsSupported;
} D3D12_FEATURE_DATA_COMMAND_QUEUE_PRIORITY;
```

##### Members

`CommandListType`

The type of the command list you're interested in.

`Priority`

The priority level you're interested in.

`PriorityForTypeIsSupported`

On return, contains true if the <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-D3D12_FEATURE_DATA_COMMAND_QUEUE_PRIORITY:8:modified:source-22c050eeb0f878f8-0-0 -->specified<!-- d3d12-review-inline:end:devices-capabilities:standalone-D3D12_FEATURE_DATA_COMMAND_QUEUE_PRIORITY:8:modified:source-22c050eeb0f878f8-0-0 --></ins> command list type supports the specified priority level; otherwise, false.

##### Context

Use this structure with [CheckFeatureSupport](#id3d12device-checkfeaturesupport) to determine the priority levels supported by various command queue types.

See the enumeration constant **D3D12\_FEATURE\_COMMAND\_QUEUE\_PRIORITY** in the [D3D12_FEATURE](https://learn.microsoft.com/en-us/windows/desktop/api/d3d12/ne-d3d12-d3d12_feature) enumeration.

<a id="d3d12_feature_data_existing_heaps"></a>

#### D3D12_FEATURE_DATA_EXISTING_HEAPS

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_EXISTING_HEAPS {
  BOOL Supported;
} D3D12_FEATURE_DATA_EXISTING_HEAPS;
```

##### Members

`Supported`

**TRUE** if the adapter can create a heap from existing system memory. Otherwise, **FALSE**.

##### Context

For a variety of performance and compatibility reasons, applications should not make use of this feature except for diagnostic purposes. In particular, heaps created using this feature only support system-memory heaps with cross-adapter properties, which precludes many optimization opportunities that typical application scenarios could otherwise take advantage of.

<a id="d3d12_feature_data_cross_node"></a>

#### D3D12_FEATURE_DATA_CROSS_NODE

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_CROSS_NODE {
  D3D12_CROSS_NODE_SHARING_TIER SharingTier;
  BOOL                          AtomicShaderInstructions;
} D3D12_FEATURE_DATA_CROSS_NODE;
```

##### Members

[`SharingTier`](sharing-and-interoperability.md#cross-node-sharing-tier)

<ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-D3D12_FEATURE_DATA_CROSS_NODE:5 -->Indicates the tier of sharing across linked nodes of the adapter. Linked node sharing is distinct from unlinked cross-adapter sharing.<!-- d3d12-review-inline:end:devices-capabilities:standalone-D3D12_FEATURE_DATA_CROSS_NODE:5 --></ins>

`AtomicShaderInstructions`

Indicates <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-D3D12_FEATURE_DATA_CROSS_NODE:8:modified:source-30824cc75752d4e2-0-0 -->support for atomic shader instructions across linked nodes of the adapter<!-- d3d12-review-inline:end:devices-capabilities:standalone-D3D12_FEATURE_DATA_CROSS_NODE:8:modified:source-30824cc75752d4e2-0-0 --></ins>.

<a id="d3d12_feature_data_displayable"></a>

#### D3D12_FEATURE_DATA_DISPLAYABLE

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_DISPLAYABLE {
  BOOL                                     DisplayableTexture;
  D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER SharedResourceCompatibilityTier;
} D3D12_FEATURE_DATA_DISPLAYABLE;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:displayable-fields:0:authored:migration-90513d8c13c4b4e7-0 -->`DisplayableTexture` is the output flag for displayable-texture support. `SharedResourceCompatibilityTier` uses [D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER](sharing-and-interoperability.md#cross-api-compatibility). The owning table's format tier coverage remains visibly qualified pending feature owner clarification.<!-- d3d12-review-inline:end:devices-capabilities:displayable-fields:0:authored:migration-90513d8c13c4b4e7-0 --></ins>

<!-- d3d12-review-context:begin:devices-capabilities:displayable-fields:1:authored:migration-efc90209bfa9074d-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**

> **Draft qualification:** The precise resource/heap flags and shapes governed by `DisplayableTexture`, and the scope of `SharedResourceCompatibilityTier` within this query, remain unresolved pending feature owner follow-up. This query is not a presentability guarantee.

<!-- d3d12-review-context:end:devices-capabilities:displayable-fields:1:authored:migration-efc90209bfa9074d-0 -->

<a id="d3d12_feature_data_query_meta_command"></a>

#### D3D12_FEATURE_DATA_QUERY_META_COMMAND

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_QUERY_META_COMMAND {
  GUID       CommandId;
  UINT       NodeMask;
  const void *pQueryInputData;
  SIZE_T     QueryInputDataSizeInBytes;
  void       *pQueryOutputData;
  SIZE_T     QueryOutputDataSizeInBytes;
} D3D12_FEATURE_DATA_QUERY_META_COMMAND;
```

##### Members

[`CommandId`](https://learn.microsoft.com/en-us/windows/win32/api/guiddef/ns-guiddef-guid)

The fixed GUID that identifies the metacommand to query about.

`NodeMask`

For single GPU operation, this is zero. If there are multiple GPU nodes, a bit is set to identify a node (the device's physical adapter). Each bit in the mask corresponds to a single node. Only 1 bit must be set. Refer to <ins><!-- d3d12-review-inline:begin:devices-capabilities:query-meta-command-nodemask-link:0:modified:opus-identity-label -->[adapter identity and linked nodes](#identity)<!-- d3d12-review-inline:end:devices-capabilities:query-meta-command-nodemask-link:0:modified:opus-identity-label --></ins>.

`pQueryInputData`

A pointer to a buffer containing the query input data. Allocate *QueryInputDataSizeInBytes* bytes.

`QueryInputDataSizeInBytes`

The size of the buffer pointed to by *pQueryInputData*, in bytes.

`pQueryOutputData`

A pointer to a buffer containing the query output data.

`QueryOutputDataSizeInBytes`

The size of the buffer pointed to by *pQueryOutputData*, in bytes.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:D151-meta-command-query-reference:0:authored:migration-72e407083beda36e-0 -->See [Meta commands](meta-commands.md#meta-commands) for meta command discovery, stage parameter reflection and instance use.<!-- d3d12-review-inline:end:devices-capabilities:D151-meta-command-query-reference:0:authored:migration-72e407083beda36e-0 --></ins>

<a id="d3d12_feature_data_protected_resource_session_type_count"></a>

#### D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT {
  UINT NodeIndex;
  UINT Count;
} D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT;
```

##### Members

`NodeIndex`

An input parameter which, in multi-adapter operation, indicates which physical adapter of the device this operation applies to.

`Count`

An output parameter containing the number of protected resource session types supported by the driver.

<a id="d3d12_feature_data_protected_resource_session_types"></a>

#### D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPES

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPES {
  UINT NodeIndex;
  UINT Count;
  GUID *pTypes;
} D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPES;
```

##### Members

`NodeIndex`

An input parameter which, in multi-adapter operation, indicates which physical adapter of the device this operation applies to.

`Count`

An input parameter indicating the size of the *pTypes* array. This must match the count returned through the [D3D12_FEATURE_PROTECTED_RESOURCE_SESSION_TYPE_COUNT](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/ne-d3d12-d3d12_feature) query.

`pTypes`

An output parameter containing an array populated with the supported protected resource session types.

<a id="d3d12_feature_data_d3d12_options14"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS14

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS14
{
    BOOL AdvancedTextureOpsSupported;
    BOOL WriteableMSAATexturesSupported;
    BOOL IndependentFrontAndBackStencilRefMaskSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS14;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS14:1:authored:migration-1264b5676e6ea49f-0 -->`AdvancedTextureOpsSupported`: [unsigned integer sampling](common-shader-internals.md#integer-sampling), including [integer border colors](common-shader-internals.md#integer-border-colors); [raw gathers](common-shader-internals.md#raw-gather); [programmable load/sample offsets](common-shader-internals.md#programmable-offsets); and [explicit-LOD comparison sampling](common-shader-internals.md#sample-cmp-level).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS14:1:authored:migration-1264b5676e6ea49f-0 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS14:1:authored:migration-c4e9a8626897683c-1 -->`WriteableMSAATexturesSupported`: [multisampled texture UAVs](binding.md#multisampled-texture-uavs) and their [resource creation requirements](resources.md#writable-msaa).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS14:1:authored:migration-c4e9a8626897683c-1 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS14:1:authored:migration-3513a7a7177342d5-2 -->`IndependentFrontAndBackStencilRefMaskSupported`: [independent front and back stencil](output-merger.md#independent-stencil).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS14:1:authored:migration-3513a7a7177342d5-2 --></ins>

<a id="d3d12_feature_data_d3d12_options15"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS15

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS15
{
    BOOL TriangleFanSupported;
    BOOL DynamicIndexBufferStripCutSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS15;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS15:1:authored:migration-4c9013aea57cc7dd-0 -->`TriangleFanSupported`: [triangle fans](../VulkanOn12.md#triangle-fan).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS15:1:authored:migration-4c9013aea57cc7dd-0 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS15:1:authored:migration-a7e1cf70eb6a1334-1 -->`DynamicIndexBufferStripCutSupported`: [dynamic index buffer strip cuts](vertex-processing.md#strip-cuts).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS15:1:authored:migration-a7e1cf70eb6a1334-1 --></ins>

<a id="d3d12_feature_data_d3d12_options16"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS16

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS16
{
    BOOL DynamicDepthBiasSupported;
    BOOL GPUUploadHeapSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS16;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS16:1:authored:migration-b52beee10a02ef63-0 -->`DynamicDepthBiasSupported`: [dynamic depth bias](rasterization.md#depth-bias).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS16:1:authored:migration-b52beee10a02ef63-0 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS16:1:authored:migration-94a9a34b7c1ee417-1 -->`GPUUploadHeapSupported`: [GPU upload heaps](resources.md#gpu-upload).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS16:1:authored:migration-94a9a34b7c1ee417-1 --></ins>

<a id="d3d12_feature_data_d3d12_options17"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS17

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS17
{
    BOOL NonNormalizedCoordinateSamplersSupported;
    BOOL ManualWriteTrackingResourceSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS17;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS17:1:authored:migration-79db947efa999ddb-0 -->`NonNormalizedCoordinateSamplersSupported`: [non-normalized coordinate samplers](common-shader-internals.md#non-normalized-coordinates).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS17:1:authored:migration-79db947efa999ddb-0 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS17:1:authored:migration-63e48d96b7298028-1 -->`ManualWriteTrackingResourceSupported`: [manual write tracking resources](resources.md#manual-write-tracking).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS17:1:authored:migration-63e48d96b7298028-1 --></ins>

<a id="d3d12_feature_data_d3d12_options18"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS18

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS18
{
    BOOL RenderPassesValid;
} D3D12_FEATURE_DATA_D3D12_OPTIONS18;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS18:1:authored:migration-401c4d8423bfb3f9-0 -->`RenderPassesValid` reports whether the render pass API is valid for use. See [render pass support](output-merger.md#render-pass-support) for the unrecognized-query failure on older runtimes, the `TRUE` result on newer runtimes and the separate driver optimization tiers.<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS18:1:authored:migration-401c4d8423bfb3f9-0 --></ins>

<a id="d3d12_feature_data_d3d12_options19"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS19

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS19
{
    BOOL MismatchingOutputDimensionsSupported;
    UINT SupportedSampleCountsWithNoOutputs;
    BOOL PointSamplingAddressesNeverRoundUp;
    BOOL RasterizerDesc2Supported;
    BOOL NarrowQuadrilateralLinesSupported;
    BOOL AnisoFilterWithPointMipSupported;
    UINT MaxSamplerDescriptorHeapSize;
    UINT MaxSamplerDescriptorHeapSizeWithStaticSamplers;
    UINT MaxViewDescriptorHeapSize;
    BOOL ComputeOnlyCustomHeapSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS19;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-6a328fef5b7b0ebd-0 -->`MismatchingOutputDimensionsSupported`: [mismatching output dimensions](output-merger.md#mismatching-output-dimensions).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-6a328fef5b7b0ebd-0 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-219a2777243b1e70-1 -->`SupportedSampleCountsWithNoOutputs`: [sample counts with no outputs](pipeline-state.md#no-output-samples).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-219a2777243b1e70-1 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-ab4835369f227434-2 -->`PointSamplingAddressesNeverRoundUp`: [point sampling address rounding](common-shader-internals.md#point-address-rounding).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-ab4835369f227434-2 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-469d1f31a6e7c02a-3 -->`RasterizerDesc2Supported`: [line rasterization mode selection](rasterization.md#line-mode-selection).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-469d1f31a6e7c02a-3 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-2a152b4d7ada3510-4 -->`NarrowQuadrilateralLinesSupported`: [line rasterization mode selection](rasterization.md#line-mode-selection).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-2a152b4d7ada3510-4 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-69d9bd7ca58323f7-5 -->`AnisoFilterWithPointMipSupported`: [anisotropic filtering with point mip filtering](binding.md#anisotropic-point-mip).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-69d9bd7ca58323f7-5 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-6ec7679d579ab2f1-6 -->`MaxSamplerDescriptorHeapSize`: [binding capabilities and limits](binding.md#binding-capabilities).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-6ec7679d579ab2f1-6 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-80fce2d22d0e3ee5-7 -->`MaxSamplerDescriptorHeapSizeWithStaticSamplers`: [binding capabilities and limits](binding.md#binding-capabilities).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-80fce2d22d0e3ee5-7 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-2e25538f276b8d02-8 -->`MaxViewDescriptorHeapSize`: [binding capabilities and limits](binding.md#binding-capabilities).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-2e25538f276b8d02-8 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-c4ecda47b7cf7ba9-9 -->`ComputeOnlyCustomHeapSupported` reports custom-heap support only for devices whose actual maximum supported feature level is `D3D_FEATURE_LEVEL_1_0_CORE`. The option is irrelevant on devices with a higher maximum supported feature level, even when device creation requested a `1_0_CORE` minimum. [Resources](resources.md#compute-only-heap-support) defines the resulting prohibition on all `D3D12_HEAP_TYPE_CUSTOM` heap creation when this field is `FALSE` in the applicable device class.<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS19:1:authored:migration-c4ecda47b7cf7ba9-9 --></ins>

<a id="d3d12_feature_data_d3d12_options20"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS20

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS20
{
    BOOL ComputeOnlyWriteWatchSupported;
    D3D12_RECREATE_AT_TIER RecreateAtTier;
} D3D12_FEATURE_DATA_D3D12_OPTIONS20;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS20:1:authored:migration-ef97cc23ce9c3bc9-0 -->`RecreateAtTier`: [RecreateAt GPU virtual address support](../RecreateAtGpuva-public.md#check-for-support).<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS20:1:authored:migration-ef97cc23ce9c3bc9-0 --></ins>

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS20:1:authored:migration-ea2df5c9237f4bcc-1 -->`ComputeOnlyWriteWatchSupported` reports write-watch support only for devices whose actual maximum supported feature level is `D3D_FEATURE_LEVEL_1_0_CORE`. The option is irrelevant on devices with a higher maximum supported feature level, even when device creation requested a `1_0_CORE` minimum. [Resources](resources.md#compute-only-heap-support) defines the resulting prohibition on all `D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH` uses when this field is `FALSE` in the applicable device class.<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_D3D12_OPTIONS20:1:authored:migration-ea2df5c9237f4bcc-1 --></ins>

<a id="d3d12_feature_data_d3d12_options21"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS21

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS21
{
    D3D12_WORK_GRAPHS_TIER WorkGraphsTier;
    D3D12_EXECUTE_INDIRECT_TIER ExecuteIndirectTier;
    BOOL SampleCmpGradientAndBiasSupported;
    BOOL ExtendedCommandInfoSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS21;
```

* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options21-field-owners:0 -->`WorkGraphsTier`: [work graph tiers](state-objects.md#d3d12_work_graphs_tier).<!-- d3d12-review-inline:end:devices-capabilities:options21-field-owners:0 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options21-field-owners:1 -->`ExecuteIndirectTier`: [indirect execution tiers](indirect-execution.md#incrementing-constant).<!-- d3d12-review-inline:end:devices-capabilities:options21-field-owners:1 --></ins>
* <ins><!-- d3d12-review-inline:begin:devices-capabilities:options21-field-owners:2 -->`SampleCmpGradientAndBiasSupported`: [comparison sampling with bias or explicit gradients](common-shader-internals.md#expanded-comparison-sampling).<!-- d3d12-review-inline:end:devices-capabilities:options21-field-owners:2 --></ins>

<a id="d3d12_feature_data_d3d12_options22"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS22

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS22
{
    BOOL ShaderExecutionReorderingActuallyReorders;
    BOOL CreateByteOffsetViewsSupported;
    UINT Max1DDispatchSize;
    UINT Max1DDispatchMeshSize;
} D3D12_FEATURE_DATA_D3D12_OPTIONS22;
```

- <ins><!-- d3d12-review-inline:begin:compute:N-capability-selector:0:authored:migration-66fd3e9a9d328f97-0-ser -->`ShaderExecutionReorderingActuallyReorders`: [SER support](../Raytracing.md#ser-device-support).<!-- d3d12-review-inline:end:compute:N-capability-selector:0:authored:migration-66fd3e9a9d328f97-0-ser --></ins>
- <ins><!-- d3d12-review-inline:begin:compute:N-capability-selector:0:authored:migration-66fd3e9a9d328f97-0-byte-offset -->`CreateByteOffsetViewsSupported`: [byte offset view support](binding.md#byte-offset-view-support).<!-- d3d12-review-inline:end:compute:N-capability-selector:0:authored:migration-66fd3e9a9d328f97-0-byte-offset --></ins>

- **Max1DDispatchSize** - The maximum number of thread groups that can be dispatched in the X dimension for Compute Shaders when Y = 1 and Z = 1. Must be at least 65,535 (the value of `D3D12_CS_DISPATCH_MAX_THREAD_GROUPS_PER_DIMENSION`). This limit also applies to grids launched in Work Graphs, however Work Graphs are additionally constrained by the maximum total number of thread groups as defined by `D3D12_WORK_GRAPHS_DISPATCH_MAX_THREAD_GROUPS_PER_GRID` (16,777,215). This means that while `Max1DDispatchSize` may be larger than 16,777,215, Work Graph dispatches cannot exceed this total thread group limit.

- **Max1DDispatchMeshSize** - The maximum number of thread groups that can be dispatched in the X dimension for Mesh Shaders (via `DispatchMesh`) when Y = 1 and Z = 1. Must be at least 65,535 (the value of `D3D12_CS_DISPATCH_MAX_THREAD_GROUPS_PER_DIMENSION`). This value must not exceed 4,194,303 (the value of `D3D12_MS_DISPATCH_MAX_THREAD_GROUPS_PER_GRID`), which is the maximum total number of thread groups allowed for Mesh Shader dispatches.

When queried on an existing driver which <ins><!-- d3d12-review-inline:begin:compute:D-older-driver-fallback:0:modified:source-533ade68123ce14b-0-0 -->does not provide the expanded dispatch capabilities the<!-- d3d12-review-inline:end:compute:D-older-driver-fallback:0:modified:source-533ade68123ce14b-0-0 --></ins> D3D12 runtime will automatically return 65535 for both `Max1DDispatchSize` and `Max1DDispatchMeshSize` as defined by `D3D12_CS_DISPATCH_MAX_THREAD_GROUPS_PER_DIMENSION`<ins><!-- d3d12-review-inline:begin:compute:D-older-driver-fallback:0:modified:source-533ade68123ce14b-0-1 -->.<!-- d3d12-review-inline:end:compute:D-older-driver-fallback:0:modified:source-533ade68123ce14b-0-1 --></ins>

<ins><!-- d3d12-review-inline:begin:compute:N-mesh-support:0:authored:migration-7c70a4e1044ae881-0 -->`DispatchMesh` also requires the [mesh shader capability and pipeline](amplification-and-mesh-shaders.md#availability).<!-- d3d12-review-inline:end:compute:N-mesh-support:0:authored:migration-7c70a4e1044ae881-0 --></ins>

<a id="d3d12_feature_data_predication"></a>

#### D3D12_FEATURE_DATA_PREDICATION

```cpp
typedef struct D3D12_FEATURE_DATA_PREDICATION
{
    BOOL Supported;
} D3D12_FEATURE_DATA_PREDICATION;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_PREDICATION:0:authored:migration-a35faa59cc2ed876-0 -->`Supported` reports whether predication is supported.<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_PREDICATION:0:authored:migration-a35faa59cc2ed876-0 --></ins>

<a id="d3d12_feature_data_placed_resource_support_info"></a>

#### D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO

```cpp
typedef struct D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO
{
    DXGI_FORMAT Format;
    D3D12_RESOURCE_DIMENSION Dimension;
    D3D12_HEAP_PROPERTIES DestHeapProperties;
    BOOL Supported;
} D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO:0:authored:migration-6169098f6a91a56e-0 -->`Format`, `Dimension` and `DestHeapProperties` are caller-initialized inputs describing the proposed placed resource and destination heap. `Supported` is the output support result.<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO:0:authored:migration-6169098f6a91a56e-0 --></ins>

<a id="d3d12_feature_data_hardware_copy"></a>

#### D3D12_FEATURE_DATA_HARDWARE_COPY

```cpp
typedef struct D3D12_FEATURE_DATA_HARDWARE_COPY
{
    BOOL Supported;
} D3D12_FEATURE_DATA_HARDWARE_COPY;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_HARDWARE_COPY:0:authored:migration-53015e025ccd36c8-0 -->`Supported` reports hardware copy support.<!-- d3d12-review-inline:end:devices-capabilities:standalone-fields-D3D12_FEATURE_DATA_HARDWARE_COPY:0:authored:migration-53015e025ccd36c8-0 --></ins>

<a id="d3d12_feature_data_application_specific_driver_state"></a>

#### D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE
{
    BOOL Supported;
} D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:query-contract-D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE:0:authored:migration-88f4c24a3d21485e-0 -->`Supported` reports [application-specific driver state support](../Application_Specific_Driver_State_v0_07.md#d3d12_feature_application_specific_driver_state) on this device.<!-- d3d12-review-inline:end:devices-capabilities:query-contract-D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE:0:authored:migration-88f4c24a3d21485e-0 --></ins>

<a id="d3d12_feature_data_bytecode_bypass_hash_supported"></a>

#### D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED
{
    BOOL Supported;
} D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:query-contract-D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED:0:authored:migration-7b3b5547fd6f79e1-0 -->`Supported` reports support for bytecode bypass hashes.<!-- d3d12-review-inline:end:devices-capabilities:query-contract-D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED:0:authored:migration-7b3b5547fd6f79e1-0 --></ins>

<a id="d3d12_feature_data_shadercache_abi_support"></a>

#### D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT
{
    WCHAR szAdapterFamily[128];
    UINT64 MinimumABISupportVersion;
    UINT64 MaximumABISupportVersion;
    D3D12_VERSION_NUMBER CompilerVersion;
    D3D12_VERSION_NUMBER ApplicationProfileVersion;
} D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT;
```

<!-- d3d12-review-alert:begin:devices-capabilities:query-abi-members:0:modified:migration-d9d13d5233904c82-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Member | Reporting meaning |
> | --- | --- |
> | `szAdapterFamily` | The IHV defined adapter family that this adapter belongs to. |
> | `MinimumABISupportVersion` | The lowest compiler ABI version supported by the driver. |
> | `MaximumABISupportVersion` | The highest compiler ABI version supported by the driver. |
> | `CompilerVersion` | The Compiler Version of the compiler used by the driver. |
> | `ApplicationProfileVersion` | The version of the compiler profile that targets this application. |

<!-- d3d12-review-alert:end:devices-capabilities:query-abi-members:0:modified:migration-d9d13d5233904c82-0 -->

<ins><!-- d3d12-review-inline:begin:devices-capabilities:query-contract-D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT:1:authored:migration-82efddbef2e40b87-0 -->`MinimumABISupportVersion` through `MaximumABISupportVersion` is an inclusive supported ABI range. `CompilerVersion` and `ApplicationProfileVersion` use [D3D12_VERSION_NUMBER](state-object-databases-and-identity.md#d3d12_version_number), whose `Version` member and four `VersionParts` elements are alternative representations of the same 64-bit value. See the [compiler/driver ABI contract](../ShaderCompilerPlugin.md#struct-d3d12ddi_shadercache_abi_support_data) for adapter family, ABI range and compiler/profile matching, and [cache registration](../ShaderCacheRegistrationAPI.md) for precompiled database selection.<!-- d3d12-review-inline:end:devices-capabilities:query-contract-D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT:1:authored:migration-82efddbef2e40b87-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:D126-compiler-target-forward:0:authored:migration-78b72de9f5dc7fe4-0 -->See the offline compiler's [family enumeration](offline-compilation.md#id3d12compilerfactory-enumerateadapterfamilies), [ABI enumeration](offline-compilation.md#id3d12compilerfactory-enumerateadapterfamilyabiversions) and [compiler/profile version domains](offline-compilation.md#version-domains) for compiler-side target discovery. The plugin's enumerated ABI set is distinct from the installed driver's inclusive range reported by this query.<!-- d3d12-review-inline:end:devices-capabilities:D126-compiler-target-forward:0:authored:migration-78b72de9f5dc7fe4-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:D138-registration-targets:0:authored:migration-46a59b1c8605af41-0 -->See [registration target discovery](shader-cache-registration.md#target-discovery) for the installer/application catalog's adapter compatibility records, application-dependent preference/profile behavior and count/array protocols. That discovery is separate from this device payload and from the offline compiler's enumerated ABI set.<!-- d3d12-review-inline:end:devices-capabilities:D138-registration-targets:0:authored:migration-46a59b1c8605af41-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:RC-driver-abi-owner:0:authored:migration-264aaf1ba0c382e1-0 -->See the [driver ABI capability query](runtime-cache-discovery.md#runtime-cache-driver-caps) for `pfnShaderCacheGetCaps`, its fixed output payload and mandatory-query failure contract.<!-- d3d12-review-inline:end:devices-capabilities:RC-driver-abi-owner:0:authored:migration-264aaf1ba0c382e1-0 --></ins>

<a id="d3d12_feature_data_barrier_layout"></a>

#### D3D12_FEATURE_DATA_BARRIER_LAYOUT

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_BARRIER_LAYOUT
{
    D3D12_COMMAND_LIST_TYPE CommandListType;
    D3D12_BARRIER_LAYOUT Layout;
    BOOL Supported;
} D3D12_FEATURE_DATA_BARRIER_LAYOUT;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:query-contract-D3D12_FEATURE_DATA_BARRIER_LAYOUT:0:authored:migration-092fcc0c6ddb44da-0 -->`D3D12_FEATURE_BARRIER_LAYOUT` takes `CommandListType` and `Layout` as inputs and writes `Supported` for that command list type/[layout](synchronization.md#barrier-layout) combination.<!-- d3d12-review-inline:end:devices-capabilities:query-contract-D3D12_FEATURE_DATA_BARRIER_LAYOUT:0:authored:migration-092fcc0c6ddb44da-0 --></ins>

## Application-specific driver state

<ins><!-- d3d12-review-inline:begin:devices-capabilities:CS-application-state-intro:0:authored:migration-aa4b5249b15f7760-0 -->Application-specific driver state captures driver application detection workarounds in an opaque adapter/driver-specific blob for replay tools.<!-- d3d12-review-inline:end:devices-capabilities:CS-application-state-intro:0:authored:migration-aa4b5249b15f7760-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:WEF-application-state-query-ownership:0:authored:migration-8a05ed7ed5a93a9a-0 -->[`D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE`](#d3d12_feature_data_application_specific_driver_state)
reports support for the application-specific driver state operations.<!-- d3d12-review-inline:end:devices-capabilities:WEF-application-state-query-ownership:0:authored:migration-8a05ed7ed5a93a9a-0 --></ins>

```cpp
typedef
enum D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS
    {
        D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_UNKNOWN	= 1,
        D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_USED	= 2,
        D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_IGNORED	= 3,
        D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_NOT_SPECIFIED	= 4
    } 	D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS;

```

<a id="id3d12devicetools1-getapplicationspecificdriverstate"></a>

### ID3D12DeviceTools1::GetApplicationSpecificDriverState

#### Declaration

```cpp
HRESULT GetApplicationSpecificDriverState(ID3DBlob** ppBlob);
```

#### Behavior

```GetApplicationSpecificDriverState()``` is used to retrieve a blob of bytes that represents the application-specific driver state. Tools like PIX on Windows would be expected to call this API at capture time. The API will return E_FAIL if the current driver doesn't support the corresponding DDI. The API is not restricted to developer mode.

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:app-state-get-parameters:0:authored:opus-remove-gpu-work-rebuttal -->`ppBlob`

The required CPU output for a reference-counted blob. On a
supported driver the runtime obtains its byte size, allocates the blob and
asks the driver to fill it. Zero bytes returns `S_OK` with a null blob.<!-- d3d12-review-inline:end:devices-capabilities:app-state-get-parameters:0:authored:opus-remove-gpu-work-rebuttal --></ins>

#### Return values

Returns `E_FAIL` when unsupported, `E_INVALIDARG` for a null output pointer
on the supported path, or the applicable allocation/driver failure.
Success transfers the blob reference, or the defined zero-size null result;
callers release a returned blob through normal COM ownership.

<a id="id3d12devicetools1-getapplicationspecificdriverblobstatus"></a>

### ID3D12DeviceTools1::GetApplicationSpecificDriverBlobStatus

#### Declaration

```cpp
D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS GetApplicationSpecificDriverBlobStatus();
```

#### Behavior

```GetApplicationSpecificDriverBlobStatus()``` is used to inquire whether a driver is using set application specific driver state or not. `D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS` provides information about whether the device is using application specific driver blob passed in `SetApplicationSpecificDriverState()`. However, it's important to note that this enum does not indicate anything about whether `GetApplicationSpecificDriverState()` can be called or not.

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:app-state-blob-status-results:0:authored:opus-remove-hresult-rebuttal -->Reports `UNKNOWN`, `USED`, `IGNORED` or `NOT_SPECIFIED` (values 1 through 4).
Unsupported reporting yields `UNKNOWN`.<!-- d3d12-review-inline:end:devices-capabilities:app-state-blob-status-results:0:authored:opus-remove-hresult-rebuttal --></ins>

<a id="id3d12tools2-setapplicationspecificdriverstate"></a>

### ID3D12Tools2::SetApplicationSpecificDriverState

#### Declaration

```cpp
HRESULT SetApplicationSpecificDriverState(IUnknown* pAdapter, ID3DBlob* pBlob);
```

#### Behavior

```SetApplicationSpecificDriverState()``` must be called before any devices are created in the process. The blob cannot be changed once the device is created. It is, however, legal for the ```pBlob``` parameter to be nullptr: this resets the application-specific driver state to the same state it was in before any call to ```SetApplicationSpecificDriverState()``` was made on ```ID3D12Tools2```.

```pAdapter``` cannot be nullptr. The caller is responsible for selecting the right adapter/driver for the blob. Internally, the runtime maintains a map of adapter LUIDs to blobs of bytes. At device creation time, the runtime can then look up adapter-specific blob in the map and pass it to the driver. This is for multi-GPU scenarios: the caller could, for example, pass in one blob captured from a dGPU and another blob from an iGPU. Without additional information, such as ```pAdapter```, the runtime cannot match the blobs with their adapters.

```SetApplicationSpecificDriverState()``` can only succeed if Windows developer mode is enabled. The API will return a failure HRESULT if Windows developer mode is not enabled.

#### Parameters

`pAdapter`

The required adapter identity.

`pBlob`

Supplies that adapter's
captured bytes or null to clear its supplied state, as defined above.

#### Return values

Returns an HRESULT indicating success or failure, including failure when
developer mode is not enabled. Supplying state does not guarantee that the
driver used it; the blob-status query distinguishes that result.

<a id="capability-and-blob-representation"></a>

### Blob representation

The outputted blob will be a ```D3D12_SERIALIZED_DATA_DRIVER_MATCHING_IDENTIFIER``` header followed by a driver-specific opaque blob of bytes that represents its internal application specific state. Both the header and the opaque blob are generated by the driver.

Please see <ins><!-- d3d12-review-inline:begin:devices-capabilities:app-state-matching-identifier-link:0:modified:opus-link-label -->[serialized data driver matching identifiers](acceleration-structures.md#d3d12_serialized_data_driver_matching_identifier)<!-- d3d12-review-inline:end:devices-capabilities:app-state-matching-identifier-link:0:modified:opus-link-label --></ins> for more information about driver matching identifiers.

The size and layout of the opaque blob is determined by the driver.

This allows an application to call ```ID3D12Device5::CheckDriverMatchingIdentifier()``` to validate that a blob previously retrieved via ```GetApplicationSpecificDriverState()``` is compatible with the current device/driver. This can be used to determine if the driver ignored the set application specific driver state blob due to incompatibility issues.

<a id="capture-replay-address-control"></a>

## Capture/replay GPU-address configuration

<ins><!-- d3d12-review-inline:begin:devices-capabilities:capture-replay-intro:0:authored:opus-feature-introduction -->Capture/replay tools use these controls to place buffers and heaps, not arbitrary
texture allocations, at the GPU virtual addresses recorded during capture.
[`D3D12_FEATURE_DATA_D3D12_OPTIONS20::RecreateAtTier`](#d3d12_feature_data_d3d12_options20)
reports support. Reserving address ranges at device creation and requesting an
exact address for a later allocation are separate operations. When a creation
carries a requested address, the driver must honor a valid requested address or
fail recoverably. It must not silently choose another address or fault the GPU.<!-- d3d12-review-inline:end:devices-capabilities:capture-replay-intro:0:authored:opus-feature-introduction --></ins>

<a id="api-id3d12devicetools-setnextallocationaddress"></a>

### ID3D12DeviceTools::SetNextAllocationAddress

#### Declaration

```cpp
void SetNextAllocationAddress(
    D3D12_GPU_VIRTUAL_ADDRESS nextAllocationVirtualAddress);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:AB-id3d12devicetools-setnextallocationaddress-contract:0:authored:migration-708fbb7fabd7a7d8-0 -->Sets the next allocation-address request on the calling thread. The request
is thread-local state read by the creation path on that thread. It is not
device-wide state and does not reserve the address. The creation path consumes/clears the pending
value when it reaches resource allocation, including an unsuccessful
allocation attempt; earlier rejected calls need not have consumed it.<!-- d3d12-review-inline:end:devices-capabilities:AB-id3d12devicetools-setnextallocationaddress-contract:0:authored:migration-708fbb7fabd7a7d8-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:AB-id3d12devicetools-setnextallocationaddress-contract:2:authored:migration-b0b2383a100aab8c-0 -->`nextAllocationVirtualAddress`

The desired GPU address. Zero selects ordinary address choice. Required ranges must already be reserved, and the consuming creation must be eligible and supported.<!-- d3d12-review-inline:end:devices-capabilities:AB-id3d12devicetools-setnextallocationaddress-contract:2:authored:migration-b0b2383a100aab8c-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:AB-id3d12devicetools-setnextallocationaddress-contract:4:authored:migration-f1112ec01d726370-0 -->This setter does not allocate memory or report whether a later creation will succeed; failure is reported by that creation.<!-- d3d12-review-inline:end:devices-capabilities:AB-id3d12devicetools-setnextallocationaddress-contract:4:authored:migration-f1112ec01d726370-0 --></ins>

<a id="api-id3d12tools1-reservegpuvarangesatcreate"></a>

### ID3D12Tools1::ReserveGPUVARangesAtCreate

#### Declaration

```cpp
HRESULT ReserveGPUVARangesAtCreate(
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE* pRanges,
    UINT uiNumRanges);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:AB-id3d12tools1-reservegpuvarangesatcreate-contract:0:authored:migration-593459347f7a7ef7-0 -->Appends ranges to the parent device-factory startup configuration. The runtime
copies the CPU array; it supplies the accumulated ranges during later driver
device creation for early reservation. It does not normalize away overlaps
or silently align the captured start/size values. A successful configuration
call is not successful reservation on an already-existing device.<!-- d3d12-review-inline:end:devices-capabilities:AB-id3d12tools1-reservegpuvarangesatcreate-contract:0:authored:migration-593459347f7a7ef7-0 --></ins>

#### Parameters

<ins><!-- d3d12-review-inline:begin:devices-capabilities:AB-id3d12tools1-reservegpuvarangesatcreate-contract:2:authored:migration-44b59796355c43b4-0 -->`pRanges`

Supplies `uiNumRanges` `D3D12_GPU_VIRTUAL_ADDRESS_RANGE` elements. Each carries a 64-bit address and byte size. Zero count adds none. Synchronize configuration changes with device creation.

`uiNumRanges`

Number of `D3D12_GPU_VIRTUAL_ADDRESS_RANGE` elements supplied by `pRanges`.<!-- d3d12-review-inline:end:devices-capabilities:AB-id3d12tools1-reservegpuvarangesatcreate-contract:2:authored:migration-44b59796355c43b4-0 --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:devices-capabilities:AB-id3d12tools1-reservegpuvarangesatcreate-contract:4:authored:migration-7b33724e71bb69a2-0 -->Returns `S_OK` or an HRESULT failure such as allocation failure.<!-- d3d12-review-inline:end:devices-capabilities:AB-id3d12tools1-reservegpuvarangesatcreate-contract:4:authored:migration-7b33724e71bb69a2-0 --></ins>

<a id="api-id3d12tools1-clearreservedgpuvarangeslist"></a>

### ID3D12Tools1::ClearReservedGPUVARangesList

#### Declaration

```cpp
void ClearReservedGPUVARangesList();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:devices-capabilities:AB-id3d12tools1-clearreservedgpuvarangeslist-contract:0:authored:migration-2dabee576fa609b7-0 -->Clears the factory configuration's accumulated startup range list. It does
not release reservations belonging to devices already created from that
configuration or destroy resources placed in those ranges.<!-- d3d12-review-inline:end:devices-capabilities:AB-id3d12tools1-clearreservedgpuvarangeslist-contract:0:authored:migration-2dabee576fa609b7-0 --></ins>

## Driver interfaces and responsibilities

<a id="runtime-driver-initialization"></a>

### Runtime and driver initialization

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B001:0:authored:migration-96593c3f26efae1e-0 -->The runtime opens a UMD adapter, negotiates a DDI version, and creates the driver device in runtime-provided private storage.<!-- d3d12-review-inline:end:devices-capabilities:B001:0:authored:migration-96593c3f26efae1e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B002:0:authored:migration-45a36840171319b2-0 -->One DDI device is associated with each opened UMD adapter object. This does not restrict the number of application devices associated with a physical adapter.<!-- d3d12-review-inline:end:devices-capabilities:B002:0:authored:migration-45a36840171319b2-0 --></ins>

The D3D12 runtime can open multiple graphics adapter objects from a single graphics adapter.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B004:0:authored:migration-c72b37d761083a97-0 -->Driver handles identify driver objects or their supplied private storage. Runtime handles identify objects used for callbacks into the runtime.<!-- d3d12-review-inline:end:devices-capabilities:B004:0:authored:migration-c72b37d761083a97-0 --></ins>

<a id="driver-entry"></a>

#### Driver entry and adapter objects

<a id="pfnd3d12ddi_openadapter"></a>

##### PFND3D12DDI_OPENADAPTER

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B005:0:authored:migration-bf8bb2d4d3621300-0 -->The UMD exports `OpenAdapter12` with this function type:<!-- d3d12-review-inline:end:devices-capabilities:B005:0:authored:migration-bf8bb2d4d3621300-0 --></ins>

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_OPENADAPTER)(
    _Inout_ D3D12DDIARG_OPENADAPTER* pArgs);

typedef struct D3D12DDIARG_OPENADAPTER
{
    D3D12DDI_HRTADAPTER hRTAdapter;
    D3D12DDI_HADAPTER hAdapter;
    CONST D3DDDI_ADAPTERCALLBACKS* pAdapterCallbacks;
    D3D12DDI_ADAPTERFUNCS* pAdapterFuncs;
} D3D12DDIARG_OPENADAPTER;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B007:0:authored:migration-4fa019255fccea8b-0 -->The runtime supplies `hRTAdapter`, its adapter callback table and writable adapter function table storage. On success, the driver returns `hAdapter` and fills the adapter function table. `hRTAdapter` is used with the runtime's adapter callbacks; `hAdapter` identifies the opened driver object in subsequent adapter DDIs.<!-- d3d12-review-inline:end:devices-capabilities:B007:0:authored:migration-4fa019255fccea8b-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B008:0:authored:migration-0fa075657e8a7b8f-0 -->The adapter callback table includes `pfnQueryAdapterInfoCb`, which the driver can use with `hRTAdapter` to query adapter information from the display miniport driver.<!-- d3d12-review-inline:end:devices-capabilities:B008:0:authored:migration-0fa075657e8a7b8f-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B009:0:authored:migration-fc34ea45913b31b2-0 -->OpenAdapter12 precedes selection of the device DDI version.<!-- d3d12-review-inline:end:devices-capabilities:B009:0:authored:migration-fc34ea45913b31b2-0 --></ins>

```cpp

typedef struct D3D12DDI_ADAPTERFUNCS_0109
{
    PFND3D12DDI_CALCPRIVATEDEVICESIZE pfnCalcPrivateDeviceSize;
    PFND3D12DDI_CREATEDEVICE_0109 pfnCreateDevice;
    PFND3D12DDI_CLOSEADAPTER pfnCloseAdapter;
    PFND3D12DDI_GETSUPPORTEDVERSIONS pfnGetSupportedVersions;
    PFND3D12DDI_GETCAPS pfnGetCaps;
    PFND3D12DDI_GETOPTIONALDDITTABLES pfnGetOptionalDDITables;
    PFND3D12DDI_FILLDDITTABLE pfnFillDDITable;
    PFND3D12DDI_DESTROYDEVICE pfnDestroyDevice;
} D3D12DDI_ADAPTERFUNCS_0109;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B012:0:authored:migration-1839bb2874d80d0b-0 -->`OpenAdapter12` returns an `HRESULT` indicating whether adapter opening succeeded. Required allocation failure can be reported as `E_OUTOFMEMORY`. The driver owns the adapter object and its allocations. The runtime uses `CloseAdapter` to end its successful opened lifetime.<!-- d3d12-review-inline:end:devices-capabilities:B012:0:authored:migration-1839bb2874d80d0b-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_OPENADAPTER:0:authored:reference-completion -->`pArgs`

[in, out] Runtime adapter inputs and driver adapter/function-table outputs.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_OPENADAPTER:0:authored:reference-completion --></ins>



<a id="pfnd3d12ddi_closeadapter"></a>

##### PFND3D12DDI_CLOSEADAPTER

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_CLOSEADAPTER)(
    D3D12DDI_HADAPTER hAdapter);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B014:0:authored:migration-4131cd7d2015811d-0 -->CloseAdapter releases the driver adapter and its allocations after its device is no longer in use.<!-- d3d12-review-inline:end:devices-capabilities:B014:0:authored:migration-4131cd7d2015811d-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_CLOSEADAPTER:0:authored:reference-completion -->`hAdapter`

Driver adapter receiving the call.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_CLOSEADAPTER:0:authored:reference-completion --></ins>



<a id="interface-versions"></a>

#### Supported interface versions

<a id="pfnd3d12ddi_getsupportedversions"></a>

##### PFND3D12DDI_GETSUPPORTEDVERSIONS

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_GETSUPPORTEDVERSIONS)(
    D3D12DDI_HADAPTER hAdapter,
    _Inout_ UINT32* puEntries,
    _Out_writes_opt_(*puEntries) UINT64* pSupportedDDIInterfaceVersions);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B016:0:authored:migration-7c0a667dd751ef13-0 -->Each returned `UINT64` is one exact supported DDI version, not a ceiling that implicitly advertises every lower build. A selected version must appear in the driver's returned list and be supported by the runtime. Runtime and driver are independently versioned.<!-- d3d12-review-inline:end:devices-capabilities:B016:0:authored:migration-7c0a667dd751ef13-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B017:0:authored:migration-1cd20010f553367e-0 -->Runtime selection normally prefers the highest mutually supported version. Compatibility exclusions, including runtime or driver bugs, can require a common version to be skipped. The driver must not rely on unconditional selection of the numerically highest advertised value.<!-- d3d12-review-inline:end:devices-capabilities:B017:0:authored:migration-1cd20010f553367e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B018:0:authored:migration-e9a88601cd6c7d57-0 -->A null version array pointer queries the number of entries through `puEntries`. For retrieval, `*puEntries` supplies array capacity in `UINT64` elements; on successful retrieval it reports the actual returned count, which does not exceed that capacity. The runtime can accept fewer entries than the preceding size query reported. Returned order does not establish version preference.<!-- d3d12-review-inline:end:devices-capabilities:B018:0:authored:migration-e9a88601cd6c7d57-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B020:0:authored:migration-7eb0bb8983a55a9a-0 -->The selected value is communicated for device sizing and creation through the `Interface` and `Version` fields. Together they represent the selected 64-bit DDI version. If no version is supported by both sides, a device cannot be created for that runtime/driver pair.<!-- d3d12-review-inline:end:devices-capabilities:B020:0:authored:migration-7eb0bb8983a55a9a-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GETSUPPORTEDVERSIONS:0:authored:reference-completion -->`hAdapter`

Driver adapter receiving the call.

`puEntries`

[in, out] Input array capacity and returned entry count.

`pSupportedDDIInterfaceVersions`

[out, optional] Receives the supported D3D12 user-mode DDI versions.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GETSUPPORTEDVERSIONS:0:authored:reference-completion --></ins>



<a id="device-storage"></a>

#### Private device storage

<a id="pfnd3d12ddi_calcprivatedevicesize"></a>

##### PFND3D12DDI_CALCPRIVATEDEVICESIZE

```cpp
typedef SIZE_T (APIENTRY *PFND3D12DDI_CALCPRIVATEDEVICESIZE)(
    D3D12DDI_HADAPTER hAdapter,
    _In_ CONST D3D12DDIARG_CALCPRIVATEDEVICESIZE* pArgs);

typedef struct D3D12DDIARG_CALCPRIVATEDEVICESIZE
{
    UINT Interface;
    UINT Version;
    D3D12DDI_CREATE_DEVICE_FLAGS Flags;
} D3D12DDIARG_CALCPRIVATEDEVICESIZE;

typedef enum D3D12DDI_CREATE_DEVICE_FLAGS
{
    D3D12DDI_CREATE_DEVICE_FLAG_NONE = 0x0,
    D3D12DDI_CREATE_DEVICE_FLAG_DISABLE_IMPLICIT_MGPU = 0x1,
    D3D12DDI_CREATE_DEVICE_FLAG_DEBUGGABLE = 0x2,
} D3D12DDI_CREATE_DEVICE_FLAGS;
```

The CalcPrivateDeviceSize function determines the size of a memory region that the user-mode display driver requires from the Microsoft D3D12 runtime to store frequently-accessed data.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B023:0:authored:migration-f47b6f58d1ba3a67-0 -->The size query describes the selected DDI version and creation flags. Its flags request disabling implicit multi-GPU operation or creating a debuggable driver device.<!-- d3d12-review-inline:end:devices-capabilities:B023:0:authored:migration-f47b6f58d1ba3a67-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B024:0:authored:migration-4950fc8da9d021eb-0 -->The runtime allocates and frees the reported private device region. The driver initializes that storage through `hDrvDevice` and owns any auxiliary allocations it makes. The storage supplied for creation must satisfy the size requirement for the actual creation parameters.<!-- d3d12-review-inline:end:devices-capabilities:B024:0:authored:migration-4950fc8da9d021eb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B025:0:authored:migration-18fba0b0db450ddf-0 -->Private device storage is aligned to `MEMORY_ALLOCATION_ALIGNMENT`, which is 16 bytes on Win64 and 8 bytes on Win32.<!-- d3d12-review-inline:end:devices-capabilities:B025:0:authored:migration-18fba0b0db450ddf-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_CALCPRIVATEDEVICESIZE:0:authored:reference-completion -->`hAdapter`

Driver adapter receiving the call.

`pArgs`

[in] Device creation inputs used for private-storage sizing.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_CALCPRIVATEDEVICESIZE:0:authored:reference-completion --></ins>



<a id="device-creation"></a>

#### Driver device creation and destruction

<a id="pfnd3d12ddi_createdevice_0003-and-pfnd3d12ddi_createdevice_0109"></a>

##### PFND3D12DDI_CREATEDEVICE_0109

```cpp

typedef HRESULT (APIENTRY *PFND3D12DDI_CREATEDEVICE_0109)(
    D3D12DDI_HADAPTER hAdapter,
    _In_ CONST D3D12DDIARG_CREATEDEVICE_0109* pArgs);

typedef struct D3D12DDIARG_CREATEDEVICE_0109
{
    D3D12DDI_HRTDEVICE hRTDevice;
    UINT Interface;
    UINT Version;
    CONST D3DDDI_DEVICECALLBACKS* pKTCallbacks;
    D3D12DDI_HDEVICE hDrvDevice;
    union
    {
        CONST D3D12DDI_CORELAYER_DEVICECALLBACKS_0003* p12UMCallbacks;
        CONST struct D3D12DDI_CORELAYER_DEVICECALLBACKS_0022* p12UMCallbacks_0022;
        CONST struct D3D12DDI_CORELAYER_DEVICECALLBACKS_0050* p12UMCallbacks_0050;
        CONST struct D3D12DDI_CORELAYER_DEVICECALLBACKS_0062* p12UMCallbacks_0062;
        CONST struct D3D12DDI_CORELAYER_DEVICECALLBACKS_0112* p12UMCallbacks_0112;
        CONST struct D3D12DDI_CORELAYER_DEVICECALLBACKS_0116* p12UMCallbacks_0116;
    };
    D3D12DDI_CREATE_DEVICE_FLAGS Flags;
    D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE* pReserveRanges;
    UINT NumReserveRanges;
} D3D12DDIARG_CREATEDEVICE_0109;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B027:0:authored:migration-c331c34e45c18700-0 -->`hRTDevice` identifies the runtime device for callbacks. `hDrvDevice` identifies the supplied driver-private storage.<!-- d3d12-review-inline:end:devices-capabilities:B027:0:authored:migration-c331c34e45c18700-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B028:0:authored:migration-e5b78d3d5df13ce5-0 -->`pKTCallbacks` supplies runtime callbacks that access kernel services. The `p12UMCallbacks` union supplies the applicable versioned core user-mode callback table. The union members are alternative views of one callback table pointer, not independently supplied tables. The driver uses the layout applicable to the negotiated interface.<!-- d3d12-review-inline:end:devices-capabilities:B028:0:authored:migration-e5b78d3d5df13ce5-0 --></ins>

<a id="creation-tail"></a>

###### Creation tail availability and reserved GPUVAs

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B030:0:authored:migration-5d7c23b36c7c6050-0 -->The two fields after `Flags` are `pReserveRanges` and `NumReserveRanges`. Their presence is guaranteed only when the creation `Interface`/`Version` pair indicates `D3D12DDI_SUPPORTED_0111` or later. A driver must establish that field-availability guarantee before reading them, including before reading the count. Accessing absent fields is undefined behavior.<!-- d3d12-review-inline:end:devices-capabilities:B030:0:authored:migration-5d7c23b36c7c6050-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B031:0:authored:migration-a3be3b39453150e0-0 -->**History:** The `_0109` type name predates the 0111 field presence guarantee. Earlier versions do not guarantee that the tail exists. The type name is not an availability test.<!-- d3d12-review-inline:end:devices-capabilities:B031:0:authored:migration-a3be3b39453150e0-0 --></ins>

```cpp
typedef struct D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS StartAddress;
    UINT64 SizeInBytes;
} D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B033:0:authored:migration-a517a87146ad6f49-0 -->For a creation payload that includes the tail, `pReserveRanges` supplies `NumReserveRanges` GPU virtual address ranges. `StartAddress` is a GPU virtual address and `SizeInBytes` is the extent in bytes. The driver must immediately reserve the supplied ranges during creation, before its initialization allocations can consume addresses needed for replay.<!-- d3d12-review-inline:end:devices-capabilities:B033:0:authored:migration-a517a87146ad6f49-0 --></ins>

Ranges provided to `CreateDevice` are not processed in any way and may or may not be aligned in offset or size and may or may not overlap, depending on driver behavior during record.

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B035:0:authored:migration-3e81b88110304771-0 -->The driver reports creation completion through the `HRESULT`. A failing creation must clean up the driver's partial work and auxiliary allocations. It cannot depend on `DestroyDevice` being called to finish a failed creation.<!-- d3d12-review-inline:end:devices-capabilities:B035:0:authored:migration-3e81b88110304771-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_CREATEDEVICE_0109:0:authored:reference-completion -->`hAdapter`

Driver adapter receiving the call.

`pArgs`

[in] Device creation description.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_CREATEDEVICE_0109:0:authored:reference-completion --></ins>



<a id="pfnd3d12ddi_destroydevice"></a>

##### PFND3D12DDI_DESTROYDEVICE

```cpp
typedef VOID (APIENTRY *PFND3D12DDI_DESTROYDEVICE)(
    D3D12DDI_HDEVICE hDevice);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B037:0:authored:migration-42428f2626d690bb-0 -->Destroys the successfully created driver device and releases its driver-owned auxiliary allocations. The runtime retains ownership of the supplied private device region and frees that region after its use ends.<!-- d3d12-review-inline:end:devices-capabilities:B037:0:authored:migration-42428f2626d690bb-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B038:0:authored:migration-183dc92301c7d53d-0 -->Successful DDI device creation establishes a destruction obligation even if the application device is not yet complete. If a subsequent initialization DDI fails and initial creation is abandoned, the runtime calls `DestroyDevice` before closing the adapter. This does not make a later failure of a delay-loaded feature a device creation failure.<!-- d3d12-review-inline:end:devices-capabilities:B038:0:authored:migration-183dc92301c7d53d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B039:0:authored:migration-0aaf39dd4ac0e2e5-0 -->DestroyDevice is an adapter table entry, so cleanup does not require successful device table initialization.<!-- d3d12-review-inline:end:devices-capabilities:B039:0:authored:migration-0aaf39dd4ac0e2e5-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_DESTROYDEVICE:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_DESTROYDEVICE:0:authored:reference-completion --></ins>



<a id="capability-queries"></a>

#### Adapter capability queries

<a id="pfnd3d12ddi_getcaps"></a>

##### PFND3D12DDI_GETCAPS

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_GETCAPS)(
    D3D12DDI_HADAPTER hAdapter,
    _In_ CONST D3D12DDIARG_GETCAPS* pArgs);

typedef struct D3D12DDIARG_GETCAPS
{
    D3D12DDICAPS_TYPE Type;
    VOID* pInfo;
    VOID* pData;
    UINT DataSize;
} D3D12DDIARG_GETCAPS;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B041:0:authored:migration-146082d7888ade3a-0 -->`Type` selects the driver capability query. `pInfo` and `pData` carry its query-specific information and payload. Their inputs, outputs and permitted null values are defined by that query. `DataSize` describes the `pData` payload size in bytes. The function returns an `HRESULT` reporting the query result.<!-- d3d12-review-inline:end:devices-capabilities:B041:0:authored:migration-146082d7888ade3a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B042:0:authored:migration-9e0e5144443fd147-0 -->This is an adapter level interface, not a one-to-one dispatch of an application `CheckFeatureSupport` call. Runtime capability results can be cached, combined or translated. [Feature level reporting](devices-and-capabilities.md#driver-responsibilities) defines concrete query/result mappings, including the input and output fields of the 3D-pipeline support query.<!-- d3d12-review-inline:end:devices-capabilities:B042:0:authored:migration-9e0e5144443fd147-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GETCAPS:0:authored:reference-completion -->`hAdapter`

Driver adapter receiving the call.

`pArgs`

[in] Capability selector and payload description.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GETCAPS:0:authored:reference-completion --></ins>



<a id="shared-driver-options"></a>

##### Common driver options payloads

<a id="shared-driver-options-payloads"></a>

<a id="d3d12ddi_d3d12_options_data_0003"></a>

###### D3D12DDI_D3D12_OPTIONS_DATA_0003

```cpp
typedef struct D3D12DDI_D3D12_OPTIONS_DATA_0003
{
    D3D12DDI_RESOURCE_BINDING_TIER ResourceBindingTier;
    D3D12DDI_CONSERVATIVE_RASTERIZATION_TIER ConservativeRasterizationTier;
    D3D12DDI_TILED_RESOURCES_TIER TiledResourcesTier;
    D3D12DDI_CROSS_NODE_SHARING_TIER CrossNodeSharingTier;
    BOOL VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation;
    BOOL OutputMergerLogicOp;
    D3D12DDI_RESOURCE_HEAP_TIER ResourceHeapTier;
} D3D12DDI_D3D12_OPTIONS_DATA_0003;
```

<!-- d3d12-review-alert:begin:devices-capabilities:IF01-options0003-field-owners:0:authored:migration-e5aff0552327e8e6-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Driver report | Canonical feature contract |
> |---|---|
> | `ResourceBindingTier` | [Resource binding tiers and limits](binding.md#binding-capabilities) |
> | `ConservativeRasterizationTier` | [Conservative rasterization tiers](rasterization.md#conservative) |
> | `TiledResourcesTier` | [Tiled resource tiers](resources.md#d3d12-tiled-resources-tier) |
> | `CrossNodeSharingTier` | [Cross-node sharing tiers](sharing-and-interoperability.md#cross-node-sharing-tier) |
> | `VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation` | [Native viewport/render-target array indexing and geometry shader emulation](rasterization.md#viewport-selection) |
> | `OutputMergerLogicOp` | [Output merger logic operations](output-merger.md#logic-operations) |
> | `ResourceHeapTier` | [Resource-type heap attribution](resources.md#resource-heap-tiers) |

<!-- d3d12-review-alert:end:devices-capabilities:IF01-options0003-field-owners:0:authored:migration-e5aff0552327e8e6-0 -->

<a id="d3d12ddi-options-data-0073"></a>

<a id="driver-sampler-feedback-capability"></a>

###### Sampler feedback capability reporting

```cpp
typedef enum D3D12DDI_SAMPLER_FEEDBACK_TIER
{
    D3D12DDI_SAMPLER_FEEDBACK_TIER_NOT_SUPPORTED = 0,
    D3D12DDI_SAMPLER_FEEDBACK_TIER_0_9 = 90,
    D3D12DDI_SAMPLER_FEEDBACK_TIER_1_0 = 100,
} D3D12DDI_SAMPLER_FEEDBACK_TIER;

typedef struct D3D12DDI_D3D12_OPTIONS_DATA_0073
{
    D3D12DDI_RESOURCE_BINDING_TIER ResourceBindingTier;
    D3D12DDI_CONSERVATIVE_RASTERIZATION_TIER ConservativeRasterizationTier;
    D3D12DDI_TILED_RESOURCES_TIER TiledResourcesTier;
    D3D12DDI_CROSS_NODE_SHARING_TIER CrossNodeSharingTier;
    BOOL VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation;
    BOOL OutputMergerLogicOp;
    D3D12DDI_RESOURCE_HEAP_TIER ResourceHeapTier;
    BOOL DepthBoundsTestSupported;
    D3D12DDI_PROGRAMMABLE_SAMPLE_POSITIONS_TIER ProgrammableSamplePositionsTier;
    BOOL CopyQueueTimestampQueriesSupported;
    D3D12DDI_COMMAND_QUEUE_FLAGS WriteBufferImmediateQueueFlags;
    D3D12DDI_VIEW_INSTANCING_TIER ViewInstancingTier;
    BOOL BarycentricsSupported;
    BOOL ReservedBufferPlacementSupported;
    BOOL Deterministic64KBUndefinedSwizzle;
    BOOL SRVOnlyTiledResourceTier3;
    D3D12DDI_RENDER_PASS_TIER RenderPassTier;
    D3D12DDI_RAYTRACING_TIER RaytracingTier;
    D3D12DDI_VARIABLE_SHADING_RATE_TIER VariableShadingRateTier;
    BOOL PerPrimitiveShadingRateSupportedWithViewportIndexing;
    BOOL AdditionalShadingRatesSupported;
    UINT ShadingRateImageTileSize;
    BOOL BackgroundProcessingSupported;
    D3D12DDI_MESH_SHADER_TIER MeshShaderTier;
    D3D12DDI_SAMPLER_FEEDBACK_TIER SamplerFeedbackTier;
} D3D12DDI_D3D12_OPTIONS_DATA_0073;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:sf-driver-tier:0:authored:capability-owner -->The driver reports `SamplerFeedbackTier` through the common [capability query interface](#pfnd3d12ddi_getcaps). Its tier values describe the [sampler feedback support contract](common-shader-internals.md#feedback-capability-tiers); the corresponding API query is [`D3D12_FEATURE_DATA_D3D12_OPTIONS7`](#d3d12_feature_data_d3d12_options7).<!-- d3d12-review-inline:end:devices-capabilities:sf-driver-tier:0:authored:capability-owner --></ins>

<a id="d3d12ddi_options_data_0122"></a>

###### D3D12DDI_OPTIONS_DATA_0122

<ins><!-- d3d12-review-inline:begin:devices-capabilities:options-0122-selection:0:authored:migration-fb9e13b81b987ec8-0 -->Byte-offset view support requires negotiated DDI revision 122 or later and the driver's `ViewCreationByteOffsetSupported` report through `D3D12DDICAPS_TYPE_OPTIONS_0122` (1105). The runtime reports the resulting capability through `CreateByteOffsetViewsSupported`.<!-- d3d12-review-inline:end:devices-capabilities:options-0122-selection:0:authored:migration-fb9e13b81b987ec8-0 --></ins>

```cpp
typedef struct D3D12DDI_OPTIONS_DATA_0122
{
    UINT Max1DDispatchSize;
    UINT Max1DDispatchMeshSize;
    BOOL ViewCreationByteOffsetSupported;
} D3D12DDI_OPTIONS_DATA_0122;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:options-0122-fields:0:authored:migration-d1b046a63f22f0a6-0 -->See [compute and mesh dispatch limits](#d3d12_feature_data_d3d12_options22) for the dispatch-size fields. `ViewCreationByteOffsetSupported` reports support for the byte-offset resource dimension and both byte-offset view representations.<!-- d3d12-review-inline:end:devices-capabilities:options-0122-fields:0:authored:migration-d1b046a63f22f0a6-0 --></ins>

<!-- d3d12-review-alert:begin:compute:D-driver-capability-reporting:0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> **Capability Reporting:**
> - Reported values must be at least 65,535 (D3D12_CS_DISPATCH_MAX_THREAD_GROUPS_PER_DIMENSION)
> - `Max1DDispatchMeshSize` must not exceed 4,194,303 (D3D12_MS_DISPATCH_MAX_THREAD_GROUPS_PER_GRID)
> - Drivers may report different values for Compute and Mesh dispatches based on hardware capabilities

<!-- d3d12-review-alert:end:compute:D-driver-capability-reporting:0 -->

<a id="driver-tight-alignment-support"></a>

##### Tight alignment capability reporting

<ins><!-- d3d12-review-inline:begin:devices-capabilities:IF04-tight-driver-discovery:0:authored:migration-bf16827f9692fc53-0 -->`D3D12DDICAPS_TYPE_TIGHT_ALIGNMENT_TIER_0111` (1089) uses
[`D3D12DDI_TIGHT_ALIGNMENT_TIER_DATA_0111`](resources.md#tight-alignment-driver-support).
The [tight alignment driver contract](resources.md#tight-alignment-driver-support)
defines the support report required before the runtime forwards the resource flag.<!-- d3d12-review-inline:end:devices-capabilities:IF04-tight-driver-discovery:0:authored:migration-bf16827f9692fc53-0 --></ins>

<a id="table-discovery"></a>

#### Required and additional function tables

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B043:0:authored:migration-d333e133f340f833-0 -->Core DDI table families are `D3D12DDI_TABLE_TYPE_DEVICE_CORE`, `D3D12DDI_TABLE_TYPE_COMMAND_LIST_3D`, `D3D12DDI_TABLE_TYPE_COMMAND_QUEUE_3D` and, from core version 0020, the [applicable extended feature table](#extended-features). The selected core version determines which layout of each family applies. The `_0096` extended feature table replaces the older selector at that version, so only one of them is required.<!-- d3d12-review-inline:end:devices-capabilities:B043:0:authored:migration-d333e133f340f833-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B044:0:authored:migration-7b9d7928910046e2-0 -->Most required families have one copy. A graphics-capable device has two baseline 3D command list copies, for DIRECT and BUNDLE recordings. A device without graphics pipeline support has one baseline 3D command list copy. These counts do not establish a contractual numeric DIRECT/BUNDLE assignment for `tableNum`.<!-- d3d12-review-inline:end:devices-capabilities:B044:0:authored:migration-7b9d7928910046e2-0 --></ins>

<a id="pfnd3d12ddi_getoptionalddittables"></a>

##### PFND3D12DDI_GETOPTIONALDDITTABLES

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_GETOPTIONALDDITTABLES)(
    D3D12DDI_HADAPTER hAdapter,
    _Inout_ UINT32* puEntries,
    _Out_writes_opt_(*puEntries) D3D12DDI_TABLE_REQUEST* pRequests);

typedef struct D3D12DDI_TABLE_REQUEST
{
    D3D12DDI_TABLE_TYPE tableType;
    UINT numTables;
} D3D12DDI_TABLE_REQUEST;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B046:0:authored:migration-0dc67b8543fea703-0 -->This query describes additional table instances requested by the driver. Only `D3D12DDI_TABLE_TYPE_COMMAND_LIST_3D` participates in this optional-table mechanism. Command list tables belonging to separately negotiated extended features do not use it.<!-- d3d12-review-inline:end:devices-capabilities:B046:0:authored:migration-0dc67b8543fea703-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B047:0:authored:migration-35acc8c47e10ce7a-0 -->`puEntries` counts request records, not table copies. A null request array pointer queries that count. A corresponding retrieval supplies storage for the reported records, with `puEntries` identifying the returned record count. The function returns an `HRESULT`. An empty request list requests no additional tables.<!-- d3d12-review-inline:end:devices-capabilities:B047:0:authored:migration-35acc8c47e10ce7a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B048:0:authored:migration-4ac395080c54f78e-0 -->Within each record, `numTables` is the number of additional copies of `tableType`, not the total including required copies. Thus a graphics-capable device's two required 3D copies plus an optional request for three copies produces five. A zero-copy request adds no copies.<!-- d3d12-review-inline:end:devices-capabilities:B048:0:authored:migration-4ac395080c54f78e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B049:0:authored:migration-00bf91ccd041ad5e-0 -->These are alternative dispatch table instances. The driver can select an appropriate instance for a command list through the [table selection callback](#table-selection).<!-- d3d12-review-inline:end:devices-capabilities:B049:0:authored:migration-00bf91ccd041ad5e-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GETOPTIONALDDITTABLES:0:authored:reference-completion -->`hAdapter`

Driver adapter receiving the call.

`puEntries`

[in, out] Input array capacity and returned entry count.

`pRequests`

[out, optional] Receives the optional DDI table requests.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GETOPTIONALDDITTABLES:0:authored:reference-completion --></ins>



<a id="pfnd3d12ddi_fillddittable"></a>

##### PFND3D12DDI_FILLDDITTABLE

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_FILLDDITTABLE)(
    D3D12DDI_HADAPTER hAdapter,
    D3D12DDI_TABLE_TYPE tableType,
    _Inout_ VOID* pTable,
    SIZE_T tableSize,
    UINT tableNum,
    _In_opt_ D3D12DDI_HRTTABLE hRTTable);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B051:0:authored:migration-1c34135cb2ba9452-0 -->The driver fills the requested table instance. `tableType` identifies the table family, `tableSize` is the output buffer size in bytes, and `tableNum` identifies the requested instance of that family.<!-- d3d12-review-inline:end:devices-capabilities:B051:0:authored:migration-1c34135cb2ba9452-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B052:0:authored:migration-7a8e58f09f5ae0c0-0 -->For core tables, the device creation `Interface`/`Version` context determines the applicable versioned layout. For an extended feature, the enabled feature version determines that feature's layout. The driver writes within the supplied table extent.<!-- d3d12-review-inline:end:devices-capabilities:B052:0:authored:migration-7a8e58f09f5ae0c0-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B053:0:authored:migration-55f587e93900ef3a-0 -->`pTable` is caller-owned writable storage for the call, not storage owned by the driver and not the stable runtime table handle. The driver provides function pointers according to each entry's contract. Presence of an entry in the layout does not itself require a non-null value: per-entry optionality rules apply.<!-- d3d12-review-inline:end:devices-capabilities:B053:0:authored:migration-55f587e93900ef3a-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B054:0:authored:migration-bed4474d1eb7aa78-0 -->For 3D command list tables, `hRTTable` is the opaque runtime identity used for table selection. Its validity lasts until device destruction. It must not be interpreted as ownership of, or a right to retain or modify, the output buffer.<!-- d3d12-review-inline:end:devices-capabilities:B054:0:authored:migration-bed4474d1eb7aa78-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_FILLDDITTABLE:0:authored:reference-completion -->`hAdapter`

Driver adapter receiving the call.

`tableType`

Function-table kind.

`pTable`

[in, out] Function-table storage.

`tableSize`

Size of the function-table storage, in bytes.

`tableNum`

Index of the requested table instance.

`hRTTable`

[in, optional] Runtime handle associated with the function table.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_FILLDDITTABLE:0:authored:reference-completion --></ins>



<a id="table-selection"></a>

##### PFND3D12DDI_SETCOMMANDLISTDDITABLE_CB

```cpp
typedef VOID (APIENTRY CALLBACK *PFND3D12DDI_SETCOMMANDLISTDDITABLE_CB)(
    D3D12DDI_HRTCOMMANDLIST hRTCommandList,
    D3D12DDI_HRTTABLE hRTTable);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B056:0:authored:migration-68e53dc41cc0916c-0 -->The driver calls this runtime callback to select which populated 3D command list table is used for the specified runtime command list object. That selection may change during the command list's lifetime.<!-- d3d12-review-inline:end:devices-capabilities:B056:0:authored:migration-68e53dc41cc0916c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B057:0:authored:migration-1677428e99dd28c2-0 -->The stable identity is the supplied runtime handle, not the transient table population buffer.<!-- d3d12-review-inline:end:devices-capabilities:B057:0:authored:migration-1677428e99dd28c2-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_SETCOMMANDLISTDDITABLE_CB:0:authored:reference-completion -->`hRTCommandList`

Runtime command list handle.

`hRTTable`

Runtime handle associated with the function table.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_SETCOMMANDLISTDDITABLE_CB:0:authored:reference-completion --></ins>



<a id="extended-features"></a>

#### Extended feature negotiation

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B058:0:authored:migration-c5a766745553b5a2-0 -->Extended features have their own `UINT32` version values in addition to the selected core DDI version. A version returned by the driver is an exact supported version; activation selects a value supported by both runtime and driver. Highest compatible is the normal intention, subject to compatibility exclusions as for the core interface.<!-- d3d12-review-inline:end:devices-capabilities:B058:0:authored:migration-c5a766745553b5a2-0 --></ins>

<!-- d3d12-review-alert:begin:devices-capabilities:B060:0:authored:migration-afb07666d10cfc95-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Table selector | Current layout |
> |---|---|
> | `D3D12DDI_TABLE_TYPE_0096_EXTENDED_FEATURES` | `D3D12DDI_EXTENDED_FEATURES_FUNCS_0096` |

<!-- d3d12-review-alert:end:devices-capabilities:B060:0:authored:migration-afb07666d10cfc95-0 -->

```cpp

typedef struct D3D12DDI_EXTENDED_FEATURES_FUNCS_0096
{
    PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURES_0096 pfnGetSupportedExtendedFeatures;
    PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURE_VERSIONS_0020 pfnGetSupportedExtendedFeatureVersions;
    PFND3D12DDI_ENABLE_EXTENDED_FEATURE_0020 pfnEnableExtendedFeature;
    PFND3D12DDI_SET_EXTENDED_FEATURE_CALLBACKS_0021 pfnSetExtendedFeatureCallbacks;
} D3D12DDI_EXTENDED_FEATURES_FUNCS_0096;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B062:0:authored:migration-6763dc7c67c4b580-0 -->`D3D12DDI_FEATURE_0020` identifies a feature family, not a feature version.<!-- d3d12-review-inline:end:devices-capabilities:B062:0:authored:migration-6763dc7c67c4b580-0 --></ins>

```cpp
typedef enum D3D12DDI_FEATURE_0020
{
    D3D12DDI_FEATURE_0020_VIDEO = 2,
    D3D12DDI_FEATURE_0021_SHADERCACHING = 4,
    D3D12DDI_FEATURE_0030_CONTENT_PROTECTION_RESOURCES = 5,
    D3D12DDI_FEATURE_0030_CONTENT_PROTECTION_STREAMING = 6,
    D3D12DDI_FEATURE_0033_METACOMMAND = 9,
    D3D12DDI_FEATURE_0043_RENDER_PASS = 10,
    D3D12DDI_FEATURE_0054_DOWNLEVEL_SUPPORT = 11,
    D3D12DDI_FEATURE_0076_PIN_RESOURCES = 12,
} D3D12DDI_FEATURE_0020;
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B064:0:authored:migration-698cdb953e5ecc0d-0 -->An identifier's presence in this enumeration is not an advertisement of device support or an enabled feature. Support and versions are obtained through the queries below.<!-- d3d12-review-inline:end:devices-capabilities:B064:0:authored:migration-698cdb953e5ecc0d-0 --></ins>

<a id="pfnd3d12ddi_get_supported_extended_features_0020-and-_0096"></a>

##### PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURES_0096

```cpp

typedef HRESULT (APIENTRY *PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURES_0096)(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_FEATURE_0020 HighestAllowedFeatureNumber,
    _Inout_ UINT32* puFeatures,
    _Out_writes_opt_(*puFeatures) D3D12DDI_FEATURE_0020* pFeatures);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B066:0:authored:migration-4631b66c8764f086-0 -->Returns the supported extended feature identifiers for the device. A null array queries the number of feature identifiers. A corresponding fetch supplies that reported element count for the same query inputs. The count must remain consistent between that query and fetch. A zero feature count means that no extended features are advertised.<!-- d3d12-review-inline:end:devices-capabilities:B066:0:authored:migration-4631b66c8764f086-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B067:0:authored:migration-c243f526d390a2c6-0 -->Returned feature identifiers must not exceed the caller's inclusive
`HighestAllowedFeatureNumber`. This is a bound on feature identifiers, not
on their version numbers.<!-- d3d12-review-inline:end:devices-capabilities:B067:0:authored:migration-c243f526d390a2c6-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B068:0:authored:migration-cca843ade8385354-0 -->Feature retrieval requires storage for the complete reported list.<!-- d3d12-review-inline:end:devices-capabilities:B068:0:authored:migration-cca843ade8385354-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURES_0096:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`HighestAllowedFeatureNumber`

Highest extended feature number the runtime accepts in the enumeration.

`puFeatures`

[in, out] Input array capacity and returned extended-feature count.

`pFeatures`

[out, optional] Receives the supported extended feature identifiers.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURES_0096:0:authored:reference-completion --></ins>



<a id="pfnd3d12ddi_get_supported_extended_feature_versions_0020"></a>

##### PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURE_VERSIONS_0020

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURE_VERSIONS_0020)(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_FEATURE_0020 Feature,
    _Inout_ UINT32* puFeatureVersions,
    _Out_writes_opt_(*puFeatureVersions) UINT32* pFeatureVersions);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B070:0:authored:migration-3e40a17f27248027-0 -->For an advertised `Feature`, queries its supported exact version values. A null version array obtains the element count. A corresponding fetch supplies that count for the same device and feature. The reported count must remain consistent. An advertised feature has at least one supported version.<!-- d3d12-review-inline:end:devices-capabilities:B070:0:authored:migration-3e40a17f27248027-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B071:0:authored:migration-9ad4a0d8b9c38a75-0 -->The returned `UINT32` values are the feature's versions, not core DDI version values or feature IDs. A selected version must be explicitly advertised and recognized by the runtime. If no version is supported by both sides, that feature cannot be activated through this protocol.<!-- d3d12-review-inline:end:devices-capabilities:B071:0:authored:migration-9ad4a0d8b9c38a75-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURE_VERSIONS_0020:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`Feature`

Extended feature being queried or enabled.

`puFeatureVersions`

[in, out] Input array capacity and returned feature-version count.

`pFeatureVersions`

[out, optional] Receives the supported versions of the selected extended feature.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURE_VERSIONS_0020:0:authored:reference-completion --></ins>



<a id="pfnd3d12ddi_enable_extended_feature_0020"></a>

##### PFND3D12DDI_ENABLE_EXTENDED_FEATURE_0020

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_ENABLE_EXTENDED_FEATURE_0020)(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_FEATURE_0020 Feature,
    UINT32 FeatureVersion);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B074:0:authored:migration-0be6d76ea84f80b2-0 -->Enables `Feature` at the selected exact `FeatureVersion` and establishes its version context for subsequent table population.<!-- d3d12-review-inline:end:devices-capabilities:B074:0:authored:migration-0be6d76ea84f80b2-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B075:0:authored:migration-676ca9df3aca9d4d-0 -->Successful enablement precedes requesting that feature's driver tables or supplying its callback tables. Those tables and callbacks must be ready before the feature is used. This defines prerequisites, not a fixed sequence between driver table retrieval and callback installation.<!-- d3d12-review-inline:end:devices-capabilities:B075:0:authored:migration-676ca9df3aca9d4d-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B076:0:authored:migration-50cc5ae4187a4436-0 -->Some feature table initialization is delayed until the feature is used through the API. It need not occur before application device creation completes. Failure of eager feature initialization fails device creation and follows the [creation cleanup obligation](#device-creation). Failure of deferred initialization is handled by the triggering operation's API/feature error contract.<!-- d3d12-review-inline:end:devices-capabilities:B076:0:authored:migration-50cc5ae4187a4436-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_ENABLE_EXTENDED_FEATURE_0020:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`Feature`

Extended feature being queried or enabled.

`FeatureVersion`

Version of the extended feature to enable.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_ENABLE_EXTENDED_FEATURE_0020:0:authored:reference-completion --></ins>



<a id="pfnd3d12ddi_set_extended_feature_callbacks_0021"></a>

##### PFND3D12DDI_SET_EXTENDED_FEATURE_CALLBACKS_0021

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_SET_EXTENDED_FEATURE_CALLBACKS_0021)(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_TABLE_TYPE Table,
    _In_reads_(TableSize) const void* pTable,
    SIZE_T TableSize);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B078:0:authored:migration-cb92fd66cc41759e-0 -->Installs the runtime callback table identified by `Table` for an enabled feature. `pTable` supplies that feature/version's callback layout. `TableSize` is its size in bytes.<!-- d3d12-review-inline:end:devices-capabilities:B078:0:authored:migration-cb92fd66cc41759e-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B079:0:authored:migration-7b2e5e60694fad85-0 -->The driver may retain the runtime callback table pointer for its [specified lifetime](#callback-storage). FillDDITable's output buffer is instead borrowed for the call.<!-- d3d12-review-inline:end:devices-capabilities:B079:0:authored:migration-7b2e5e60694fad85-0 --></ins>

###### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_SET_EXTENDED_FEATURE_CALLBACKS_0021:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`Table`

Extended-feature callback table kind.

`pTable`

[in] Function-table storage.

`TableSize`

Size of the function-table storage, in bytes.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_SET_EXTENDED_FEATURE_CALLBACKS_0021:0:authored:reference-completion --></ins>



<a id="callback-storage"></a>

#### Runtime callback storage

<!-- d3d12-review-alert:begin:devices-capabilities:B080:0:authored:migration-8b3b818ca68b01af-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Supplied table | Storage lifetime guaranteed to the driver |
> | --- | --- |
> | Adapter `pAdapterCallbacks` | Through adapter close |
> | Device `pKTCallbacks` | Through device destruction |
> | Applicable versioned device `p12UMCallbacks` | Through device destruction |
> | Extended feature table supplied by `SetExtendedFeatureCallbacks` | Through device destruction |

<!-- d3d12-review-alert:end:devices-capabilities:B080:0:authored:migration-8b3b818ca68b01af-0 -->

<ins><!-- d3d12-review-inline:begin:devices-capabilities:B081:0:authored:migration-e3baf7363393ac9e-0 -->The runtime owns callback table storage. The driver may retain its read-only pointer for the stated lifetime and must not free or modify it.<!-- d3d12-review-inline:end:devices-capabilities:B081:0:authored:migration-e3baf7363393ac9e-0 --></ins>

<a id="driver-responsibilities"></a>

### Driver and runtime responsibilities

The D3D12 UMD DDI has an enumeration, D3D12DDI_3DPIPELINELEVEL, for describing feature levels. This enumeration has a value for <ins><!-- d3d12-review-inline:begin:devices-capabilities:12-2-ddi:1:modified:opus-feature-level-numbering -->feature level 12_2<!-- d3d12-review-inline:end:devices-capabilities:12-2-ddi:1:modified:opus-feature-level-numbering --></ins>:

```cpp
typedef enum D3D12DDI_3DPIPELINELEVEL
{
    // ...
    D3D12DDI_3DPIPELINELEVEL_12_2 = 14,
} D3D12DDI_3DPIPELINELEVEL;
```

To find out which feature levels a driver supports, the runtime calls PFND3D12DDI_GETCAPS with
* D3D12DDICAPS_TYPE_3DPIPELINESUPPORT, or
* D3D12DDICAPS_TYPE_3DPIPELINESUPPORT1

The difference between these two usages of GetCaps is as follows

<!-- d3d12-review-alert:begin:devices-capabilities:12-2-ddi:4:modified:migration-b7e4da2ced4dc05c-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**
>
> | Selector            | Data interpretation                                                              | Valid returnable feature levels
> | :--- | --- | --- |
> |3DPIPELINESUPPORT    | D3D12DDI_3DPIPELINELEVEL, simple output value                                    | 12_1 and earlier
> |3DPIPELINESUPPORT1   | D3D12DDI_3DPIPELINESUPPORT1_DATA_0081, structure with an input and output field  | any, including 12_2 and later

<!-- d3d12-review-alert:end:devices-capabilities:12-2-ddi:4:modified:migration-b7e4da2ced4dc05c-0 -->

The definition of D3D12DDI_3DPIPELINESUPPORT1_DATA_0081 is as follows

```cpp
typedef struct D3D12DDI_3DPIPELINESUPPORT1_DATA_0081
{
    D3D12DDI_3DPIPELINELEVEL HighestRuntimeSupportedFeatureLevel; // input
    D3D12DDI_3DPIPELINELEVEL MaximumDriverSupportedFeatureLevel;  // output
} D3D12DDI_3DPIPELINESUPPORT1_DATA_0081;
```

For 3DPIPELINESUPPORT1, the runtime sets the value of HighestRuntimeSupportedFeatureLevel.
The driver returns a value for MaximumDriverSupportedFeatureLevel which does not exceed HighestRuntimeSupportedFeatureLevel.

>#### Remark
> In practice:
> * Versions of Direct3D built into the operating system at or before Manganese (20H2) use 3DPIPELINESUPPORT.
> * Versions of Direct3D built into Iron operating system, or organized as a re-distributable use 3DPIPELINESUPPORT1, and fall back to 3DPIPELINESUPPORT if it fails.

#### API level and DDI level reported capabilities
The WriteBufferImmediateSupportFlags capability D3D12_COMMAND_LIST_SUPPORT_FLAG_BUNDLE is switched on at the API level for drivers which report D3D12DDI_COMMAND_QUEUE_FLAG_3D at the DDI level.

<a id="driver-node-application-state"></a>

### Driver node mapping and application-specific state

#### Driver node mapping

```cpp
#define D3D12DDI_NODE_MAP_HIDE_NODE 0xffffffff

typedef VOID ( APIENTRY* PFND3D12DDI_QUERY_NODE_MAP )(D3D12DDI_HDEVICE hDevice, UINT NumPhysicalAdapters, _Out_writes_( NumPhysicalAdapters) UINT* pMap);

typedef UINT ( APIENTRY* PFND3D12DDI_GETIMPLICITPHYSICALADAPTERMASK )( D3D12DDI_HDEVICE hDevice );
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:CS-node-mapping:0:authored:migration-3f20603f397da879-0 -->`QueryNodeMap` writes `NumPhysicalAdapters` UINT entries. Entry `pMap[i]`
is the API-exposed node index for physical driver node `i`, or
`D3D12DDI_NODE_MAP_HIDE_NODE` (`0xffffffff`) when that physical node is hidden.
Visible API indices are unique and dense from zero; at least one node must
be exposed. The current mapping contract accepts identity mapping or one
API-visible node with the other physical nodes hidden. An all-hidden map,
duplicate/out-of-range visible index or nonidentity multi-visible-node map
is invalid.<!-- d3d12-review-inline:end:devices-capabilities:CS-node-mapping:0:authored:migration-3f20603f397da879-0 --></ins>

<ins><!-- d3d12-review-inline:begin:devices-capabilities:CS-node-mapping:1:authored:migration-2629ff847ac71073-0 -->GetImplicitPhysicalAdapterMask returns a bit mask of physical adapters participating in the driver's implicit multi-adapter operation.<!-- d3d12-review-inline:end:devices-capabilities:CS-node-mapping:1:authored:migration-2629ff847ac71073-0 --></ins>

<a id="driver-state-callbacks"></a>

#### Driver state DDIs

```cpp
typedef enum D3D12DDI_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS
{
  D3D12DDI_APPLICATION_SPECIFIC_DRIVER_BLOB_UNKNOWN       = 1,
  D3D12DDI_APPLICATION_SPECIFIC_DRIVER_BLOB_USED          = 2,
  D3D12DDI_APPLICATION_SPECIFIC_DRIVER_BLOB_IGNORED       = 3,
  D3D12DDI_APPLICATION_SPECIFIC_DRIVER_BLOB_NOT_SPECIFIED = 4,
} D3D12DDI_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS;

typedef UINT ( APIENTRY* PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_BLOB_SIZE_0113 )(
    D3D12DDI_HDEVICE hDrvDevice);

typedef HRESULT ( APIENTRY* PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_0113 )(
    D3D12DDI_HDEVICE hDrvDevice,
    _Out_writes_bytes_(ApplicationSpecificDriverBlobSizeInBytes) void *pApplicationSpecificDriverBlob,
    UINT ApplicationSpecificDriverBlobSizeInBytes);

typedef D3D12DDI_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS ( APIENTRY* PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS_0113 )(
    D3D12DDI_HDEVICE hDrvDevice);
```

<ins><!-- d3d12-review-inline:begin:devices-capabilities:driver-state-ddis:0:authored:opus-remove-rebuttals -->The three core-device DDIs separate byte-size query, blob retrieval
and status reporting. The size is in bytes. Retrieval receives
caller-owned CPU output storage and its size and returns HRESULT.
The driver fills that storage during the call and does not return an ID3DBlob interface
or retain the caller's storage. The runtime constructs the API blob.
Status returns the driver enum's defined values, not a success/failure flag.
The runtime passes supplied application-specific state to the driver
during device creation.<!-- d3d12-review-inline:end:devices-capabilities:driver-state-ddis:0:authored:opus-remove-rebuttals --></ins>


#### PFND3D12DDI_QUERY_NODE_MAP

##### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_QUERY_NODE_MAP:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.

`NumPhysicalAdapters`

Number of physical adapters represented by `pMap`.

`pMap`

[out] Receives the node map for `NumPhysicalAdapters` physical adapters.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_QUERY_NODE_MAP:0:authored:reference-completion --></ins>



#### PFND3D12DDI_GETIMPLICITPHYSICALADAPTERMASK

##### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GETIMPLICITPHYSICALADAPTERMASK:0:authored:reference-completion -->`hDevice`

Driver device receiving the call.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GETIMPLICITPHYSICALADAPTERMASK:0:authored:reference-completion --></ins>



#### PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_BLOB_SIZE_0113

##### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_BLOB_SIZE_0113:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_BLOB_SIZE_0113:0:authored:reference-completion --></ins>



#### PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_0113

##### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_0113:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.

`pApplicationSpecificDriverBlob`

[out] Receives the application-specific driver state blob.

`ApplicationSpecificDriverBlobSizeInBytes`

Capacity of `pApplicationSpecificDriverBlob`, in bytes.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_0113:0:authored:reference-completion --></ins>



#### PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS_0113

##### Parameters

<ins><!-- d3d12-review-inline:begin:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS_0113:0:authored:reference-completion -->`hDrvDevice`

Driver device receiving the call.<!-- d3d12-review-inline:end:devices-and-capabilities:ddi-parameters-PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS_0113:0:authored:reference-completion --></ins>

