# Devices, feature levels and capabilities

A D3D12 device represents an adapter and provides the interfaces an application uses to create resources, pipelines and command queues. The [feature level](#feature-levels) establishes a minimum set of capabilities. [`CheckFeatureSupport`](#id3d12device-checkfeaturesupport) reports support for individual features and configurations.

<a id="identity"></a>

## Adapter identity and linked nodes

A device represents an adapter and exposes its supported D3D12 functionality. A device can contain several linked physical adapters, called nodes. A node index selects one of these nodes within the device.

A node index is zero-based and is less than [`GetNodeCount()`](#id3d12device-getnodecount). On a single-node device the index is zero. A node mask instead selects nodes by bit position.

<a id="id3d12device-getadapterluid"></a>

### ID3D12Device::GetAdapterLuid

#### Declaration

```cpp
LUID GetAdapterLuid();
```

#### Behavior

Gets a locally unique identifier for the device's adapter.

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

[in, optional] A pointer to the video adapter to use when creating a device. Pass **NULL** to use the default adapter, which is the first adapter that is enumerated by [IDXGIFactory1::EnumAdapters](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi/nf-dxgi-idxgifactory-enumadapters).

[`MinimumFeatureLevel`](#d3d-feature-level)

The minimum [D3D_FEATURE_LEVEL](#d3d-feature-level) required for successful device creation.

`riid`

[in] The IID of the requested device interface.

`ppDevice`

[out, optional] A pointer to a memory block that receives a pointer to the device. Pass **NULL** to test if device creation would succeed, but to not actually create the device. If **NULL** is passed and device creation would succeed, **S\_FALSE** is returned.

#### Return values

This method can return one of the [D3D12 Return Codes](#api-result-codes).

Possible return values include those documented for [CreateDXGIFactory1](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi/nf-dxgi-createdxgifactory1) and [IDXGIFactory::EnumAdapters](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi/nf-dxgi-idxgifactory-enumadapters).

If **ppDevice** is **NULL** and the function succeeds, **S\_FALSE** is returned, rather than **S\_OK**.

#### Context

`D3D12CreateDevice` provides a singleton per adapter. If a D3D12 singleton device already exists in the current process for a given adapter, then a subsequent call to **D3D12CreateDevice** returns the existing device. If the current D3D12 device is in a removed state (that is, [ID3D12Device::GetDeviceRemovedReason](diagnostics.md#id3d12device-getdeviceremovedreason) returns a failing HRESULT), then **D3D12CreateDevice** fails instead of returning the existing device. The sameness of two adapters (that is, they have the same identity) is determined by comparing their LUIDs, not their pointers.

A removed singleton cannot be replaced through `D3D12CreateDevice` while references keep it alive. Release the singleton and its device children to unblock a subsequent creation. Creating a device through a [device factory](#independent-devices) provides a separate configuration and recovery boundary.

Historical context: driver upgrade recovery also requires allowing the old user-mode driver and its dependent modules to unload. Sharing a singleton couples components' recovery to the lifetime of that singleton.

The function signature `PFN_D3D12_CREATE_DEVICE` is provided as a typedef, so that you can use dynamic linking techniques ([GetProcAddress](https://learn.microsoft.com/en-us/windows/desktop/api/libloaderapi/nf-libloaderapi-getprocaddress)) instead of statically linking.

<a id="runtime-selection"></a>

## Runtime selection and configuration

The DirectX 12 Agility SDK supplies redistributable D3D12 runtime components
(the redist) that applications can ship alongside their executables. The inbox
runtime is the D3D12 runtime supplied with Windows.

There are two ways for an application to leverage the redist: via global configuration, normally achieved with static exe exports, or via [independent devices](#independent-devices).

### SDK selection

Applications targeting a redist ship the app local copy of D3D12core.dll and register the SDK version.

If the requested redist version is the same or older than the OS inbox D3D12, the application uses the inbox version.

![SDK Version Selection](../images/D3D12Redistributable/SDKVersionSelection.png)

This version policy:

- Maintains compatibility with OS entry points like Kernel Thunks.
- Ages out old versions of redists to help close the support window on older redists.

### No requested redistributable

Applications that don't target a redist use the inbox OS version.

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

Applications call D3D12CreateDevice on the OS inbox D3D12.dll.  This loader component checks if the requested version is the same or older than the inbox version.  If it is, the inbox version of D3D12Core.dll, D3D12SDKLayers.dll, etc. are used.

If the requested version is newer, the runtime will load D3D12Core.dll from D3D12SDKPath, ensure that it matches the declared version, and use it instead.

The interfaces and feature checks of the requested SDK version are then available.

<a id="d3d12getinterface"></a>

### D3D12GetInterface

#### Declaration

```cpp
HRESULT WINAPI D3D12GetInterface(REFCLSID rclsid, REFIID riid, void **ppvDebug);
```

#### Behavior

Retrieves the interface specified by `riid` from the class specified by `rclsid`.

#### Parameters

[`rclsid`](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-oaut/bbde795f-5398-42d8-9f59-3613da03c318)

The CLSID of the object class from which to retrieve the interface. The following class identifiers are defined:



| Class identifier | GUID | Base Interface |
|---|---|---|
| `CLSID_D3D12Debug` | `f2352aeb-dd84-49fe-b97b-a9dcfdcc1b4f` | [`ID3D12Debug`](diagnostics.md#debug-configuration) |
| `CLSID_D3D12Tools` | `e38216b1-3c8c-4833-aa09-0a06b65d96c8` | [`ID3D12Tools`](diagnostics.md#instrumentation-validation-controls) |
| `CLSID_D3D12DeviceRemovedExtendedData` | `4a75bbc4-9ff4-4ad8-9f18-abae84dc5ff2` | [`ID3D12DeviceRemovedExtendedDataSettings`](diagnostics.md#dred-settings) |
| `CLSID_D3D12SDKConfiguration` | `7cda6aca-a03e-49c8-9458-0334d20e07ce` | [`ID3D12SDKConfiguration`](#id3d12sdkconfiguration-setsdkversion) |
| `CLSID_D3D12DeviceFactory` | `114863bf-c386-4aee-b39d-8f0bbb062955` | [`ID3D12DeviceFactory`](#independent-devices) |
| `CLSID_D3D12DSRDeviceFactory` | `bb6dd27e-94a9-41a6-9f1b-133772172428` | `ID3D12DSRDeviceFactory` |
| `CLSID_D3D12StateObjectFactory` | `54e1c9f3-1303-4112-bf8e-7bf2bb606a73` | [`ID3D12StateObjectDatabaseFactory`](state-object-databases-and-identity.md#database-factory) |
| `CLSID_D3D12RuntimeValidationControl` | `e5b53e74-3fca-47b4-88b9-a8b41ef8fb73` | [`ID3D12RuntimeValidationControl`](diagnostics.md#api-id3d12runtimevalidationcontrol-disablefailuresfromstrictervalidationinapplocalruntime) |
| `CLSID_D3D12ApplicationIdentity` | `08d8e1e8-75a6-42a7-bf3a-d05fe529c47c` | [`ID3D12ApplicationIdentity`](state-object-databases-and-identity.md#id3d12applicationidentity-setapplicationidentity) |
| `CLSID_D3D12AsyncCommandsFallback` | `ef4992f0-0fae-424e-b484-7bcd8e569e3e` | [`ID3D12AsyncCommandsFallback`](#async-fallback) |
| `CLSID_D3D12InfoQueue` | `4a87fbe2-9e5b-4c5d-a821-8e06f833719a` | [`ID3D12InfoQueue`](diagnostics.md#debug-messages) |
| `CLSID_D3D12StateObjectDatabaseCapture` | `2b6c3e2f-eb8e-4db9-8cf4-1e047e671b7f` | [`ID3D12StateObjectDatabaseCapture`](state-object-databases-and-identity.md#id3d12stateobjectdatabasecapture-enablecapture) |
| `CLSID_D3DShaderCacheInstallerFactory` | `16195a0b-607c-41f1-bf03-c7694d60a8d4` | [`ID3DShaderCacheInstallerFactory`](shader-cache-registration.md#factory-bootstrap) |


`riid`

The IID of the requested interface.

`ppvDebug`

Receives a pointer to the requested interface.

#### Return values

If the function succeeds, then it returns **S\_OK**. Otherwise, it returns one of the [D3D12 return codes](#api-result-codes).

#### Context

`CLSID_D3D12DeviceFactory` retrieves a factory from the globally selected runtime. `ID3D12SDKConfiguration1::CreateDeviceFactory` additionally selects a side-by-side runtime for that factory. Factory configuration interfaces refer to the factory's state, not automatically to the process-global state.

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

[CreateDeviceFactory](#id3d12sdkconfiguration1-createdevicefactory) does not require Developer Mode. It selects an SDK for its factory without replacing the global selection.

<a id="experimental-features"></a>

### Experimental feature configuration mechanism

<a id="d3d12enableexperimentalfeatures"></a>

#### D3D12EnableExperimentalFeatures

##### Declaration

```cpp
HRESULT D3D12EnableExperimentalFeatures(UINT NumFeatures, const IID *pIIDs,
                                       void *pConfigurationStructs,
                                       UINT *pConfigurationStructSizes);
```

##### Behavior

Enables a list of experimental features.

##### Parameters

`NumFeatures`

The number of experimental features to enable.

`pIIDs`

[in] A pointer to an array of IDs that specify which of the available experimental features to enable.

`pConfigurationStructs`

[in] Structures that contain additional configuration details that some experimental features might need to be enabled.

`pConfigurationStructSizes`

[in] The sizes of any configuration structs passed in pConfigurationStructs parameter.

##### Return values

This method returns an [HRESULT](#api-result-codes) success or error code that can include E\_NOINTERFACE if an unrecognized feature is specified or Developer Mode is not enabled, or E\_INVALIDARG if the configuration of a feature is incorrect, the experimental features specified are not compatible, or other errors.

Call this function before device creation.

Because the set of experimental features will change over time, and because these features may not be stable, they are intended for development and experimentation only. This is enforced by requiring Developer Mode to be active before any experimental features can be enabled.

If this function is called again with a different list of features to enable, current singleton D3D12 devices are set to the DEVICE\_REMOVED state.

The feature IIDs identify the requested set. The configuration size array associates each feature with its configuration data in the same order. The representation of `pConfigurationStructs` is feature-defined. The feature identified by each IID defines its configuration schema and the interpretation of its associated size. Features requiring no configuration use no configuration data. The factory form stores the requested set for future creations rather than changing global state or existing independent-device snapshots.

`NumFeatures == 0` requests an empty enabled-feature set, i.e. all experimental features disabled.

<a id="async-fallback"></a>

### Asynchronous command fallback

The [runtime fallback](resource-operations.md#async-runtime-fallback) adds overhead, so it is disabled by default. To allow fallback, call [`SetFallbackLayerEnabled`](#setfallbacklayerenabled) before creating the device. The [forced fallback setting](resource-operations.md#async-runtime-fallback) is independent of this permission.

The application can obtain `ID3D12AsyncCommandsFallback` using `CLSID_D3D12AsyncCommandsFallback` with [D3D12GetInterface](#d3d12getinterface) for the global configuration or [GetConfigurationInterface](#id3d12devicefactory-getconfigurationinterface) for a device factory. The [device configuration](#d3d12_device_flags) records permission in `D3D12_DEVICE_FLAG_ASYNC_COMMANDS_FALLBACK_ENABLED`.

<a id="setfallbacklayerenabled"></a>

#### ID3D12AsyncCommandsFallback::SetFallbackLayerEnabled

##### Declaration

```cpp
HRESULT SetFallbackLayerEnabled(BOOL Enable);
```

##### Behavior

Controls whether devices subsequently created with this configuration may use the [runtime fallback for asynchronous commands](resource-operations.md#async-runtime-fallback).

##### Parameters

`Enable`

A nonzero value permits fallback. `FALSE` disables permission.

##### Return values

The method returns `S_OK`.

<a id="getfallbacklayerenabled"></a>

#### ID3D12AsyncCommandsFallback::GetFallbackLayerEnabled

##### Declaration

```cpp
BOOL GetFallbackLayerEnabled();
```

##### Behavior

Reports the current fallback permission for this configuration. To identify the implementation a device uses, query [D3D12_FEATURE_DATA_ASYNC_COMMANDS](resource-operations.md#d3d12_feature_data_async_commands).

##### Return values

The method returns `TRUE` if fallback is enabled and `FALSE` otherwise.

<a id="independent-devices"></a>

## Independent devices and configuration snapshots

`ID3D12DeviceFactory` can be retrieved from `ID3D12SDKConfiguration1::CreateDeviceFactory` (where `ID3D12SDKConfiguration1` is created from `D3D12GetInterface` with `CLSID_D3D12SDKConfiguration`). The returned factory can retrieve configuration interfaces using [`ID3D12DeviceFactory::GetConfigurationInterface`](#id3d12devicefactory-getconfigurationinterface).

Any settings applied using any of these interfaces, when that interface was queried from a D3D12 device factory object, will apply only to that factory object and not globally, unless/until `ApplyToGlobalState` is called. If the `InitializeFromGlobalState` API is not called, the device factory object will begin in a well-defined state, which matches the state if no API is invoked on any of the [listed configuration interfaces](#id3d12devicefactory-getconfigurationinterface), nor the `D3D12EnableExperimentalFeatures` export. The `InitializeFromGlobalState` API may not always be available. It requires that the globally-configured `D3D12Core.dll` be updated to support device factories, or else some of the global state is not queryable.

When `CreateDevice` creates a new device, the state of this object is copied into the new device. If the device is installed as the singleton, then the state is also copied into the global configuration state.

A device factory can be modified after a device is created, and then used to create additional devices. If a blank slate is desired, the factory can be discarded and a new one created.

<a id="id3d12sdkconfiguration1-createdevicefactory"></a>

### ID3D12SDKConfiguration1::CreateDeviceFactory

#### Declaration

```cpp
HRESULT CreateDeviceFactory(UINT SDKVersion, LPCSTR SDKPath,
                            REFIID riid, void **ppvFactory);
```

#### Behavior

Equivalent to calling `D3D12GetInterface` with the `CLSID_D3D12DeviceFactory` CLSID, with one major difference - it allows loading a side-by-side D3D12Core to provide this device factory. This API does not require developer mode.

#### Parameters

`SDKVersion`

Selects the requested SDK.

`SDKPath`

The null-terminated narrow string path to its runtime; unlike `SetSDKVersion`, this path is not constrained to be relative to the executable.

`riid`

Requests the factory interface, normally `ID3D12DeviceFactory`.

`ppvFactory`

Receives it. This selection applies to the new factory rather than to global configuration.

#### Return values

`S_OK` indicates success. Failure to select and load the requested runtime or obtain the requested factory is an `HRESULT` failure.

<a id="id3d12devicefactory-initializefromglobalstate"></a>

### ID3D12DeviceFactory::InitializeFromGlobalState

#### Declaration

```cpp
HRESULT InitializeFromGlobalState();
```

#### Behavior

Retrieves the current global configuration state and stores it in this object. This allows future modifications to be incremental on top of the global state. If the global state is owned by an older version of `D3D12Core.dll`, this API will return `D3D12_ERROR_INVALID_REDIST`.

The copy is a snapshot at this call; later changes to global configuration do not implicitly refresh the factory.

#### Return values

`S_OK` indicates success. `D3D12_ERROR_INVALID_REDIST` indicates that the global runtime cannot expose the required state.

<a id="id3d12devicefactory-getconfigurationinterface"></a>

### ID3D12DeviceFactory::GetConfigurationInterface

#### Declaration

```cpp
HRESULT GetConfigurationInterface(REFCLSID clsid, REFIID iid, void **ppv);
```

#### Behavior

The method accepts the [class identifiers listed for `D3D12GetInterface`](#d3d12getinterface) except `CLSID_D3D12SDKConfiguration` and `CLSID_D3D12DeviceFactory`. Configuration interfaces it returns apply settings only to this factory. Other classes, including `CLSID_D3D12InfoQueue`, behave as with `D3D12GetInterface`.

#### Parameters

`clsid`

Identifies the [object class](#d3d12getinterface).

`iid`

Identifies the requested interface.

`ppv`

Receives the requested interface.

#### Return values

`S_OK` indicates success. An unsupported class or interface cannot yield the requested configuration interface.

<a id="id3d12devicefactory-enableexperimentalfeatures"></a>

### ID3D12DeviceFactory::EnableExperimentalFeatures

#### Declaration

```cpp
HRESULT EnableExperimentalFeatures(UINT NumFeatures, const IID *pIIDs,
                                   void *pConfigurationStructs,
                                   UINT *pConfigurationStructSizes);
```

#### Behavior

Stores the requested experimental feature data to be applied to the next `CreateDevice` call - equivalent to the `D3D12EnableExperimentalFeatures` export, but applying to this object rather than global.

#### Parameters

See [experimental feature mechanism](#experimental-features).

`NumFeatures`

Number of IIDs in `pIIDs`.

`pIIDs`

Feature IIDs, in configuration order.

`pConfigurationStructs`

Feature-specific configuration, in the same order as `pIIDs`.

`pConfigurationStructSizes`

Feature-specific configuration sizes, in the same order as `pIIDs`.

#### Return values

`S_OK` indicates success. See [D3D12EnableExperimentalFeatures](#d3d12enableexperimentalfeatures).

<a id="id3d12devicefactory-applytoglobalstate"></a>

### ID3D12DeviceFactory::ApplyToGlobalState

#### Declaration

```cpp
HRESULT ApplyToGlobalState();
```

#### Behavior

Equivalent to replaying the various configuration API calls to the equivalent global configuration objects/exports. This includes `ID3D12SDKConfiguration::SetSDKVersion`, meaning the global state cannot be modified if a singleton exists from a different `D3D12Core.dll`, however this method bypasses the developer mode and relative path requirements. The global SDK version also cannot be downgraded via this method. Failures here will return `D3D12_ERROR_INVALID_REDIST`. If any change occurs in global state, any existing singleton D3D12 device will become removed.

Its effect is process-global rather than a mutation of devices previously created independently from this factory.

#### Return values

`S_OK` indicates success. `D3D12_ERROR_INVALID_REDIST` reports a prohibited global SDK change.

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

|Flag|Meaning|
|----|-------|
|`D3D12_DEVICE_FACTORY_FLAG_NONE`|The default behavior is for the new device to be completely independent of existing devices. `CreateDevice` will fail with `DXGI_ERROR_ALREADY_EXISTS` if a device exists and the driver for that device is not capable of supporting independent devices. If no device already exists, and `CreateDevice` succeeds, if the driver does not support independent devices, then the new device will be installed as the new singleton for that adapter.|
|`D3D12_DEVICE_FACTORY_FLAG_ALLOW_RETURNING_EXISTING_DEVICE`|Modifies the behavior of `CreateDevice`: If a device exists for the given adapter, and its configuration is compatible with the requested configuration, that device may be returned instead. If the configuration is incompatible, `DXGI_ERROR_ALREADY_EXISTS` will be returned.|
|`D3D12_DEVICE_FACTORY_FLAG_ALLOW_RETURNING_INCOMPATIBLE_EXISTING_DEVICE`|Can only be specified with `D3D12_DEVICE_FACTORY_FLAG_ALLOW_RETURNING_EXISTING_DEVICE`. Further modifies the behavior of `CreateDevice`, indicating that the requested configuration is merely a preference, and any existing device may be returned. In the case that an incompatible device is returned, and the debug layer is on, the debug layer records a message indicating as such, and what incompatibilities are present.|
|`D3D12_DEVICE_FACTORY_FLAG_DISALLOW_STORING_NEW_DEVICE_AS_SINGLETON`|Modifies the behavior of `CreateDevice`: If a new device is created, and the driver does not support independent devices, the device will be destroyed and the call failed with `DXGI_ERROR_UNSUPPORTED` rather than storing a new global device.|

<a id="device-compatibility"></a>

### Device compatibility

The `D3D12_DEVICE_FACTORY_FLAGS` flags mention "compatibility" between an existing singleton device and a new device configuration. A device is said to be compatible if:
* The existing device's Agility SDK version is >= the new device's requested version.
* The existing device's debug layer state exactly matches the new device's requested debug layer state, including GPU-based validation settings.
* The existing device's shader tracing enablement exactly matches the new device's requested shader tracing state.
* The existing device's DRED enablement is at least at a level requested by the new device.
* The existing device enables all experimental features requested by the new device.

To ensure maximum likelihood of compatibility with an existing device, use `InitializeFromGlobalState` before applying incremental changes.

<a id="id3d12devicefactory-setflags"></a>

### ID3D12DeviceFactory::SetFlags

#### Declaration

```cpp
HRESULT SetFlags(D3D12_DEVICE_FACTORY_FLAGS flags);
```

#### Behavior

Sets the flags that will affect the behavior of a future call to `CreateDevice`.

#### Parameters

`flags`

Supplies the complete factory flag value used for future `CreateDevice` calls. The initial value is `D3D12_DEVICE_FACTORY_FLAG_NONE`.

#### Return values

`S_OK` indicates success. A flag value unrecognized by the runtime, or `ALLOW_RETURNING_INCOMPATIBLE_EXISTING_DEVICE` without `ALLOW_RETURNING_EXISTING_DEVICE`, is invalid (`E_INVALIDARG`).

<a id="id3d12devicefactory-getflags"></a>

### ID3D12DeviceFactory::GetFlags

#### Declaration

```cpp
D3D12_DEVICE_FACTORY_FLAGS GetFlags();
```

#### Behavior

Gets the currently set flags.

#### Return values

Returns the factory flags currently selected through [SetFlags](#id3d12devicefactory-setflags).

<a id="id3d12devicefactory-createdevice"></a>

### ID3D12DeviceFactory::CreateDevice

#### Declaration

```cpp
HRESULT CreateDevice(IUnknown *adapter, D3D_FEATURE_LEVEL FeatureLevel,
                     REFIID riid, void **ppvDevice);
```

#### Behavior

Creates a device under the independent-device and singleton-reuse policy selected by the `D3D12_DEVICE_FACTORY_FLAGS` flags set on this object.

#### Parameters

`adapter`

Selects the adapter; null selects the default adapter.

`FeatureLevel`

The minimum required feature level.

`riid`

Identifies the device interface.

`ppvDevice`

Receives that interface. A null output is the support-only creation test.

#### Return values

`S_OK` indicates successful creation or permitted reuse; successful support-only creation testing returns `S_FALSE`. `DXGI_ERROR_ALREADY_EXISTS` and `DXGI_ERROR_UNSUPPORTED` distinguish the existing-singleton and disallow-storage branches in the flag table. See [D3D12CreateDevice](#d3d12createdevice).

<a id="configuration-reflection"></a>

## Device configuration reflection

`ID3D12DeviceConfiguration` can be queried from a created `ID3D12Device` or from an `ID3D12DeviceFactory` object. The interface enables apps to call functions that are exports from D3D12, and would normally redirect to a globally-configured D3D12Core.dll. Instead, these functions redirect to the created device's D3D12Core.dll, which may be different from the global one. This also allows apps to reflect the properties from a factory for an about-to-be-created device, or from an already-created device.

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
    D3D12_DEVICE_FLAG_DRIVER_REPORTED_MESSAGES_ENABLED = 0x2000,
    D3D12_DEVICE_FLAG_ASYNC_COMMANDS_FALLBACK_ENABLED = 0x4000,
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



#### Members

`Flags`

Reflects enabled diagnostic/configuration properties through `D3D12_DEVICE_FLAGS`.

`GpuBasedValidationFlags`

Uses `D3D12_GPU_BASED_VALIDATION_FLAGS` from `d3d12sdklayers.h`.

`SDKVersion`

Identifies the selected runtime SDK.

`NumEnabledExperimentalFeatures`

The number of enabled feature GUIDs available through `GetEnabledExperimentalFeatures`.

#### Remarks

A device exposes its creation snapshot. A factory exposes its current configuration for a subsequent creation.



<a id="id3d12deviceconfiguration-getdesc"></a>

### ID3D12DeviceConfiguration::GetDesc

#### Declaration

```cpp
D3D12_DEVICE_CONFIGURATION_DESC GetDesc();
```

#### Behavior

Returns the device or factory configuration as a `D3D12_DEVICE_CONFIGURATION_DESC`, including its SDK version, configuration flags and enabled-experiment count.

<a id="id3d12deviceconfiguration-getenabledexperimentalfeatures"></a>

### ID3D12DeviceConfiguration::GetEnabledExperimentalFeatures

#### Declaration

```cpp
HRESULT GetEnabledExperimentalFeatures(GUID *pGuids, UINT NumGuids);
```

#### Behavior

Copies the enabled experimental feature GUIDs for the device's creation snapshot or the factory's current configuration.

#### Parameters

`pGuids`

Caller-provided output storage.

`NumGuids`

Its capacity in GUIDs, not bytes. `GetDesc().NumEnabledExperimentalFeatures` supplies the required count. This is not a null pointer size discovery overload.

#### Return values

A capacity smaller than that count returns `E_INVALIDARG`; sufficient capacity returns `S_OK`. A zero count is sufficient when no experimental features are enabled.

<a id="id3d12deviceconfiguration-serializeversionedrootsignature"></a>

### ID3D12DeviceConfiguration::SerializeVersionedRootSignature

#### Declaration

```cpp
HRESULT SerializeVersionedRootSignature(const D3D12_VERSIONED_ROOT_SIGNATURE_DESC *pDesc,
                                       ID3DBlob **ppResult, ID3DBlob **ppError);
```

#### Behavior

Serializes the versioned root signature description using the SDK runtime owned by this configuration object. A device configuration uses that device's runtime. A factory configuration uses the factory's selected runtime. See [D3D12SerializeVersionedRootSignature](binding.md#d3d12serializeversionedrootsignature).

#### Parameters

[`pDesc`](binding.md#d3d12-versioned-root-signature-desc)

[in] Specifies a [D3D12_VERSIONED_ROOT_SIGNATURE_DESC](binding.md#d3d12-versioned-root-signature-desc) that contains a description of any version of a root signature.

`ppResult`

[out] A pointer to a memory block that receives a pointer to the [ID3DBlob](#binary-data-blobs) interface that you can use to access the serialized root signature.

`ppError`

[out, optional] A pointer to a memory block that receives a pointer to the [ID3DBlob](#binary-data-blobs) interface that you can use to access serializer error messages, or **NULL** if there are no errors.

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

Creates a versioned root signature deserializer using the SDK runtime owned by this configuration object, not the process-global SDK selection. A device configuration routes through the device's runtime, and a factory configuration routes through the factory's selected runtime. The input may be a serialized root signature or a compiled shader containing one. See [D3D12CreateVersionedRootSignatureDeserializer](binding.md#d3d12createversionedrootsignaturedeserializer). The deserializer owns the lifetime of its deserialized description storage.

#### Parameters

`pBlob`

[in] A pointer to the source data for the serialized root signature.

`Size`

[in] The size, in bytes, of the block of memory that *pBlob* points to.

`riid`

[in] The globally unique identifier (**GUID**) for the root signature deserializer interface.

`ppvDeserializer`

[out] A pointer to a memory block that receives a pointer to the root signature deserializer.

#### Return values

Returns **S\_OK** if successful; otherwise, returns one of the [D3D12 Return Codes](#api-result-codes).

<a id="sdk-lifetime"></a>

## SDK factories and lifetime

<a id="id3d12sdkconfiguration1-freeunusedsdks"></a>

### ID3D12SDKConfiguration1::FreeUnusedSDKs

#### Declaration

```cpp
void FreeUnusedSDKs();
```

#### Behavior

Similar to `CoFreeUnusedLibraries` for traditional COM. Since the code which marks a D3D12Core module as "unused" is running inside that module, it is not possible for that code to unload itself without a race. For example, `ID3D12SDKConfiguration1::CreateDeviceFactory` may load a D3D12Core module and retrieve an interface from it. If `CreateDevice` is never called on that factory, then when the factory object is `Release`d, the D3D12Core module becomes unused. But since the code for `Release` is on the stack when the module becomes unused, it cannot be unloaded here, and instead sticks around until `FreeUnusedSDKs` is invoked to unload the module. Similarly for independent devices created from this module, `Release` cannot unload the module.

#### Return values

This method returns no value.

<a id="api-result-codes"></a>

## Common API result codes

<a id="shared-api-result-codes"></a>

An `HRESULT` is a signed 32-bit result. A nonnegative value indicates success and a negative value indicates failure. Applications use `SUCCEEDED(hr)` or `FAILED(hr)` to distinguish these cases. `S_FALSE` and other positive values are success codes, so testing only for equality with `S_OK` is considered to be a poor practice and can be a likely source of bugs.

APIs that report Win32 errors through `HRESULT_FROM_WIN32` do so to convey the underlying Windows error meaning.

| Result | Meaning |
|---|---|
| `S_OK` | The operation succeeded. |
| `S_FALSE` | The operation completed successfully with the alternate outcome defined by that API. Examples include successful validation without object creation and successful size-only queries. |
| `E_INVALIDARG` | One or more arguments are invalid. |
| `E_POINTER` | A pointer argument is invalid. |
| `E_NOINTERFACE` | The requested interface is not supported. |
| `E_OUTOFMEMORY` | Sufficient memory could not be allocated to complete the operation. |
| `E_ACCESSDENIED` | The requested access is not permitted. |
| `E_NOTIMPL` | The requested operation is not implemented. |
| `E_FAIL` | The operation failed without a more specific result code. |
| `E_PENDING` | The data needed to complete the operation is not yet available. This is a failure code, distinct from `S_FALSE`. |
| `DXGI_ERROR_INVALID_CALL` | The call is invalid for its arguments or the current object state. |
| `DXGI_ERROR_UNSUPPORTED` | The requested functionality is not supported by the device or driver. |
| `DXGI_ERROR_NOT_FOUND` | The requested entry or enumerated item was not found. |
| `DXGI_ERROR_MORE_DATA` | The supplied storage is too small for the requested result. |
| `DXGI_ERROR_ACCESS_DENIED` | The requested access is not permitted. |
| `DXGI_ERROR_ALREADY_EXISTS` | The requested object or entry already exists, or an existing object conflicts with the requested creation. |
| `DXGI_ERROR_NAME_ALREADY_EXISTS` | A shared-object name is already associated with another object. See [shared handle names](sharing-and-interoperability.md#nt-handles). |
| `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` | The requested resource or operation is unavailable in the current state. |
| `DXGI_ERROR_NOT_CURRENT` | The object or associated data is no longer current for the requested operation. |
| `DXGI_ERROR_SDK_COMPONENT_MISSING` | A required SDK component is missing or mismatched. |
| `DXGI_ERROR_DEVICE_REMOVED` | The device is no longer usable. Its removal status is available from [`GetDeviceRemovedReason`](diagnostics.md#id3d12device-getdeviceremovedreason). |
| `DXGI_ERROR_DEVICE_HUNG` | The reported device-removal reason is a GPU hang. |
| `DXGI_ERROR_DEVICE_RESET` | The reported device-removal reason is a device reset. |
| `DXGI_ERROR_DRIVER_INTERNAL_ERROR` | The driver reported an internal error. |
| `DXGI_ERROR_CACHE_HASH_COLLISION` | A cache entry has the same hash as the requested key but a different key. See [application-owned cache sessions](shader-delivery-and-caching.md#cache-sessions). |
| `DXGI_ERROR_CACHE_FULL` | Adding an entry would exceed the cache's permitted capacity. |
| `D3D12_ERROR_ADAPTER_NOT_FOUND` | Serialized pipeline data does not match the device's adapter. See [pipeline library input validation](shader-delivery-and-caching.md#pipeline-libraries). |
| `D3D12_ERROR_DRIVER_VERSION_MISMATCH` | Serialized pipeline data was produced by an incompatible driver or runtime version. |
| `D3D12_ERROR_INVALID_REDIST` | The SDK/runtime configuration is invalid or incompatible with the requested operation. See [runtime selection and configuration](#runtime-selection). |

See [device removal reporting](diagnostics.md#device-removal). See [deferred recording errors](execution.md#lifecycle-driver-errors).

<a id="common-object-interfaces"></a>

## Common object interfaces

Most D3D12 APIs follow COM reference counting conventions. For the lifetime of objects passed to command list methods, see [recorded commands and allocator storage](execution.md#command-storage).

<a id="threading-model"></a>

### Threading model

The D3D12 threading behavior is not configurable. All methods on the device interface are free-threaded. See [CPU threading for command lists, allocators and queues](execution.md#threading).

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

The IID of the device interface to retrieve.

##### `ppvDevice`

A pointer to a memory block that receives a pointer to the `ID3D12Device` interface for the device.

#### Return values

On success, the method returns `S_OK` and sets `*ppvDevice` to the requested interface.
If the interface is unsupported, it returns `E_NOINTERFACE` and sets `*ppvDevice` to null.
If `ppvDevice` is null, it returns `E_POINTER`.

#### Reference ownership

Any returned interfaces have their reference count incremented by one, so be sure to call `Release` on the returned pointers when no longer needed, to avoid a reference leak.

<a id="object-private-data"></a>

### Object-associated private data

ID3D12Object associates CPU-side private data with GUID keys on that
object. Keys select either copied bytes or an owned COM
interface association. The same key is replaced, not appended.

See [diagnostic object names](diagnostics.md#object-names).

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

The `GUID` that is associated with the data.

##### `pDataSize`

A pointer to a variable that on input contains the size, in bytes, of the buffer that `pData` points to, and on output contains the size, in bytes, of the amount of data that `GetPrivateData` retrieved.

##### `pData`

A pointer to a memory block that receives the data from the device object if `pDataSize` points to a value that specifies a buffer large enough to hold the data.

#### Return values

A null `pData` queries the required
byte size without retrieving bytes or acquiring an interface reference.
With an output buffer, `*pDataSize` is its input capacity. A sufficient
buffer receives the complete value and `S_OK`. An insufficient buffer
receives no partial value, returns `DXGI_ERROR_MORE_DATA`, and reports
the required size. A later update can change that required size between
a query and fetch.

If the key is absent, the method returns `DXGI_ERROR_NOT_FOUND` and reports
a size of zero. `pDataSize` is required. A null address returns
`E_INVALIDARG`. Counts are bytes, not characters or object counts.

If the data returned is a pointer to an `IUnknown`, or one of its derivative classes, which was previously set by **SetPrivateDataInterface**, that interface will have its reference count incremented before the private data is returned, so the caller must Release it. For an interface association the required size is `sizeof(IUnknown*)`.

<a id="id3d12object-setprivatedata"></a>

### ID3D12Object::SetPrivateData

#### Declaration

```cpp
HRESULT SetPrivateData( REFGUID guid, UINT DataSize, const void* pData );
```

#### Behavior

Sets application-defined data to an object and associates that data with a `GUID`.

#### Parameters

##### `guid`

The `GUID` to associate with the data.

##### `DataSize`

The size in bytes of the data.

##### `pData`

A pointer to a memory block that contains the data to be stored with this device object. If `pData` is `NULL`, `DataSize` must also be 0, and any data that was previously associated with the `GUID` specified in `guid` will be destroyed.

#### Return values

Successful storage returns `S_OK`. The bytes are copied during the
call, so caller storage can be reused afterward. `pData == nullptr`
requires `DataSize == 0` and removes the key, releasing
any previously owned interface. Removing an absent key
returns `S_FALSE`. A non-null pointer with zero size stores a
zero-length value under the key rather than removing it.

<a id="id3d12object-setprivatedatainterface"></a>

### ID3D12Object::SetPrivateDataInterface

#### Declaration

```cpp
HRESULT SetPrivateDataInterface( REFGUID guid, const IUnknown* pData );
```

#### Behavior

Associates an [IUnknown](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nn-unknwn-iunknown)-derived interface with the device object, and associates that interface with a **GUID**.

#### Parameters

##### `guid`

The **GUID** to associate with the interface.

##### `pData`

A pointer to the [IUnknown](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nn-unknwn-iunknown)-derived interface to be associated with the device object. Its reference count is incremented when set, and decremented when either the [ID3D12Object](#object-private-data) is destroyed, or when the data is overwritten by calling [SetPrivateData](#id3d12object-setprivatedata) or **SetPrivateDataInterface** with the same **GUID**.

#### Return values

Successful association returns `S_OK`.
Retrieving the interface through GetPrivateData acquires a separate caller
reference. A size-only query does not.

A null `pData` stores a null interface value under the key, with the
pointer-sized extent. It releases a prior non-null interface but is
distinct from removing the key with SetPrivateData(guid, 0, nullptr).
A later successful fetch therefore returns a null pointer rather
than reporting a missing key. The interface association is strong,
not a weak reference; callers must avoid unintended reference cycles.

<a id="destruction-notifications"></a>

### Destruction notifications

**ID3DDestructionNotifier** is an interface that you can use to register for callbacks when a Direct3D nano-COM object is destroyed.

To acquire an instance of this interface, call [QueryInterface](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nf-unknwn-iunknown-queryinterface(refiid_void)) on a Direct3D object with the **IID** of **ID3DDestructionNotifier**.

Using **ID3DDestructionNotifier** instead of **[ID3D12Object::SetPrivateDataInterface](#id3d12object-setprivatedatainterface)** provides
stronger guarantees about the order of destruction. With **ID3DDestructionNotifier**, implicit relationships are guaranteed to be valid, and the referenced object is guaranteed to still be alive when the destruction callback is invoked. With **[ID3D12Object::SetPrivateDataInterface](#id3d12object-setprivatedatainterface)**, the implicit references can be released before the destruction callback is invoked.

It isn't safe to access the object being destructed during the callback.

<a id="pfn-destruction-callback"></a>

#### PFN_DESTRUCTION_CALLBACK

```cpp
typedef void(__stdcall *PFN_DESTRUCTION_CALLBACK)(void* pData);
```

Registration stores the callback function and the raw `pData` pointer value. A null context pointer is permitted. Keep the
function and any context it will access valid until the registration
is removed or its destruction callback has returned.

The runtime invokes remaining callbacks inline during destruction,
passing each registration's stored context. The prohibition on accessing
the object being destroyed also excludes registering/unregistering on
that object, querying it, or trying to resurrect it from its callback.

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

Pointer to receive a **UINT** that can be passed to [UnregisterDestructionCallback](#id3ddestructionnotifier-unregisterdestructioncallback) to unregister the callback.

Supply a writable `pCallbackID` when the registration must be cancellable.
The returned ID identifies the registration on this object and is valid
only after successful registration.

#### Return values

If this function succeeds, it returns [**S_OK**](#api-result-codes).

A null `callbackFn` returns `DXGI_ERROR_INVALID_CALL`. Allocation failure returns `E_OUTOFMEMORY`.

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

The **UINT** that was created by the *pCallbackID* argument to **[ID3DDestructionNotifier::RegisterDestructionCallback](#id3ddestructionnotifier-registerdestructioncallback)**.

#### Return values

If this function succeeds, it returns [**S_OK**](#api-result-codes).

Successful removal prevents that registration's later destruction
notification. Zero, an unknown ID or an already removed
ID returns `DXGI_ERROR_NOT_FOUND`. An ID is valid only with the
notifier of the object on which the callback was registered.

<a id="recording-state-lifetime-apis"></a>

### Tracked object lifetime APIs

```cpp
typedef
enum D3D12_LIFETIME_STATE
    {
        D3D12_LIFETIME_STATE_IN_USE	= 0,
        D3D12_LIFETIME_STATE_NOT_IN_USE	= ( D3D12_LIFETIME_STATE_IN_USE + 1 )
    } 	D3D12_LIFETIME_STATE;
```

<a id="api-id3d12device5-createlifetimetracker"></a>

#### ID3D12Device5::CreateLifetimeTracker

##### Declaration

```cpp
HRESULT CreateLifetimeTracker(
    ID3D12LifetimeOwner* pOwner,
    REFIID riid,
    void** ppvTracker);
```

##### Behavior

A tracker monitors objects associated with it when they are created, including [compatibility resources](sharing-and-interoperability.md#compatibility-creation). The runtime notifies the owner through [`LifetimeStateUpdated`](#api-id3d12lifetimeowner-lifetimestateupdated).

##### Parameters

`pOwner`

Supplies the lifetime callback object retained by the tracker.

`riid`

Selects the tracker interface.

`ppvTracker`

Receives its COM reference.

##### Return values

The method returns `S_OK` on success. It can fail if allocation fails or the tracker does not support the requested interface.

<a id="api-id3d12lifetimeowner-lifetimestateupdated"></a>

#### ID3D12LifetimeOwner::LifetimeStateUpdated

##### Declaration

```cpp
void LifetimeStateUpdated(
    D3D12_LIFETIME_STATE NewState);
```

##### Behavior


The runtime calls the owner when the total number of observed references and uses across the tracker's objects changes from zero to nonzero or back to zero. Notifications are per tracker, not per object or command.

The runtime does not guarantee an initial notification or a dedicated callback thread. The owner and its context must remain valid while the tracker can issue notifications.


##### Parameters


`NewState`

* `D3D12_LIFETIME_STATE_IN_USE`: At least one observed reference or use exists.
* `D3D12_LIFETIME_STATE_NOT_IN_USE`: No observed references or uses remain at this transition.


<a id="api-id3d12lifetimetracker-destroyownedobject"></a>

#### ID3D12LifetimeTracker::DestroyOwnedObject

##### Declaration

```cpp
HRESULT DestroyOwnedObject(
    ID3D12DeviceChild* pObject);
```

##### Behavior


Requests destruction of an object owned by this tracker and removes that
ownership association. Outstanding runtime and GPU uses still govern physical cleanup. The method does not wait for GPU work. The application must not reuse the destroyed object even if it still has a COM pointer. Destroying the tracker releases its remaining owned objects.


##### Parameters


`pObject`

The device child owned by this tracker.


##### Return values

The method returns `S_OK` for a successful destruction request or `E_INVALIDARG` if the tracker does not own `pObject`. See [D3D12 return codes](#api-result-codes).

<a id="binary-data-blobs"></a>

### Binary-data blob objects

The `ID3D10Blob` interface inherits from `IUnknown` and is used to return arbitrary-length data in arbitrary formats.

The `ID3DBlob` interface is type-defined in the D3DCommon.h header file as an `ID3D10Blob` interface, which is fully defined in the D3DCommon.h header file.
`ID3DBlob` is version-neutral and can be used in code for any Direct3D version.

The blob owns the memory returned by `GetBufferPointer`. The caller must retain
a reference to the blob while accessing that memory.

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

See [Binary-data blob objects](#binary-data-blobs).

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

<a id="feature-levels"></a>

## Feature levels and required capabilities

`D3D12CreateDevice` takes a minimum feature level. Successful creation establishes support for at least that level; the [feature-level query](#feature-level-requests) reports the highest supported member of a requested set. Feature levels specify functionality, not performance.

<a id="d3d-feature-level"></a>

### D3D_FEATURE_LEVEL

```cpp
typedef enum D3D_FEATURE_LEVEL
{
    D3D_FEATURE_LEVEL_1_0_GENERIC = 0x100,
    D3D_FEATURE_LEVEL_1_0_CORE = 0x1000,
    D3D_FEATURE_LEVEL_9_1 = 0x9100,
    D3D_FEATURE_LEVEL_9_2 = 0x9200,
    D3D_FEATURE_LEVEL_9_3 = 0x9300,
    D3D_FEATURE_LEVEL_10_0 = 0xa000,
    D3D_FEATURE_LEVEL_10_1 = 0xa100,
    D3D_FEATURE_LEVEL_11_0 = 0xb000,
    D3D_FEATURE_LEVEL_11_1 = 0xb100,
    D3D_FEATURE_LEVEL_12_0 = 0xc000,
    D3D_FEATURE_LEVEL_12_1 = 0xc100,
    D3D_FEATURE_LEVEL_12_2 = 0xc200
} D3D_FEATURE_LEVEL;
```

<a id="generic-feature-level"></a>

### D3D_FEATURE_LEVEL_1_0_GENERIC

`D3D_FEATURE_LEVEL_1_0_GENERIC` (`0x100`) defines the minimum D3D12 accelerator profile. It is a subset of `D3D_FEATURE_LEVEL_1_0_CORE`. Its baseline includes command queues, allocators and lists, fences and queue synchronization, resource barriers, resource creation, residency management, shared-handle APIs, markers, and queue timestamp/clock-calibration APIs. Workload-specific capabilities are discovered separately.

The GENERIC profile guarantees creation of COMPUTE command queues, allocators and command lists. This provides a command-recording interface for operations such as meta commands; it does not imply compute shader support. COPY command support depends on [`D3D12_FEATURE_DATA_HARDWARE_COPY.Supported`](#d3d12_feature_data_hardware_copy). Video command families depend on [video feature-area support](video.md#video-feature-area-support-api) and the operation-specific video queries.

[Resource support](resources.md#generic-resource-model), [descriptor requirements](binding.md#generic-binding-model), [meta-command discovery](meta-commands.md#meta-commands) and the [`PREDICATION`](#d3d12_feature_data_predication), [`PLACED_RESOURCE_SUPPORT_INFO`](#d3d12_feature_data_placed_resource_support_info) and [`HARDWARE_COPY`](#d3d12_feature_data_hardware_copy) queries define the corresponding optional functionality.

`DXCORE_ADAPTER_ATTRIBUTE_D3D12_GENERIC_MEDIA` and `DXCORE_ADAPTER_ATTRIBUTE_D3D12_GENERIC_ML` identify adapters for GENERIC media and ML use. An adapter attribute alone does not establish that device creation succeeds on the current OS or that a particular workload is supported. After device creation, query the capabilities required by that workload.

<a id="compute-only-feature-level"></a>

### D3D_FEATURE_LEVEL_1_0_CORE

`D3D_FEATURE_LEVEL_1_0_CORE` (`0x1000`) adds compute-shader execution to the GENERIC baseline. A CORE device supports compute pipeline states and root signatures, COMPUTE and COPY command families, predication, and placed resources for valid supported resource/heap combinations. Video functionality is optional and is reported through the video capability queries. Graphics shaders, rasterization, render targets, swap chains and input assembly are not part of the CORE profile.

The CORE shader baseline is Shader Model 5.0. The runtime translates supported DXBC 5.x compute programs to DXIL 6.0 for the driver. Query [shader-model support](#shader-model-negotiation) for additional versions. [CORE binding requirements](binding.md#core-binding-model) define its Tier 1 differences; [CORE resource requirements](resources.md#core-resource-model) define its resource and alignment restrictions.

The [compute-only custom-heap and write-watch rules](resources.md#compute-only-heap-support) classify the device by its maximum supported feature level, not merely by the minimum passed to device creation.

<a id="graphics-feature-level-guarantees"></a>
<a id="graphics-feature-level-numbering-and-guarantees"></a>

### Graphics feature levels 11_0 through 12_2

Graphics feature levels form the increasing sequence `11_0`, `11_1`, `12_0`, `12_1`, `12_2`. Each level includes the required functionality of the preceding graphics levels. Direct3D versions, shader models and feature levels are separate version spaces.

This table highlights baseline supported features. Higher supported tiers, versions and limits remain available through capability queries. ✅ = required; ➖ = not guaranteed by the feature level; 🔎 = use the reported limit.

| Capability / required minimum | 11_0 | 11_1 | 12_0 | 12_1 | 12_2 |
|---|---|---|---|---|---|
| [Shader model](#shader-model-negotiation) | 5.1 | 5.1 | 5.1 | 5.1 | 6.5 |
| [Raytracing tier](#raytracing-tiers) | ➖ | ➖ | ➖ | ➖ | 1.1 |
| [Variable shading rate tier](pixel-shaders.md#vrs-tiering) | ➖ | ➖ | ➖ | ➖ | 2 |
| [Mesh shader tier](amplification-and-mesh-shaders.md#availability) | ➖ | ➖ | ➖ | ➖ | 1 |
| [Sampler feedback tier](common-shader-internals.md#feedback-capability-tiers) | ➖ | ➖ | ➖ | ➖ | 0.9 |
| [Resource binding tier](binding.md#binding-capabilities) | 1 | 1 | 2 | 2 | 3 |
| [Tiled resources tier](resources.md#d3d12-tiled-resources-tier) | ➖ | ➖ | 2 | 2 | 3 |
| [Conservative rasterization tier](rasterization.md#conservative) | ➖ | ➖ | ➖ | 1 | 3 |
| [Rasterizer ordered views](pixel-shaders.md#rovs) | ➖ | ➖ | ➖ | ✅ | ✅ |
| [Minimum/maximum filtering](common-shader-internals.md#minmax-filtering) | ➖ | ➖ | ✅ | ✅ | ✅ |
| [Number of guaranteed Typed UAV load formats](formats.md#typed-uav-loads) | 3 | 3 | 18 | 18 | 18 |
| [Output-merger logic operations](output-merger.md#logic-operations) | ➖ | ✅ | ✅ | ✅ | ✅ |
| [Target-independent rasterization](rasterization.md#target-independent) | ➖ | ✅ | ✅ | ✅ | ✅ |
| [Multiple render targets with ForcedSampleCount = 1](rasterization.md#forced-sample-count) | ➖ | ✅ | ✅ | ✅ | ✅ |
| [Maximum forced sample count for UAV-only rendering](rasterization.md#forced-sample-count) | 8 | 16 | 16 | 16 | 16 |
| [Root signature version](binding.md#d3d-root-signature-version) | 1.0 | 1.0 | 1.0 | 1.0 | 1.1 |
| [Depth bounds testing](output-merger.md#depth-bounds) | ➖ | ➖ | ➖ | ➖ | ✅ |
| [WriteBufferImmediate command-list support](resource-operations.md#writebufferimmediate-contract) | ➖ | ➖ | ➖ | ➖ | DIRECT, COMPUTE, BUNDLE |
| [GPU virtual address bits per resource and process, 64-bit processes](resources.md#d3d12-feature-data-gpu-virtual-address-support) | 🔎 | 🔎 | 40 | 40 | 40 |
| [Wave operations](common-shader-internals.md#waves) | ➖ | ➖ | ➖ | ➖ | ✅ |
| [VP/RT array index from any shader feeding rasterization](#d3d12_feature_data_d3d12_options) | ➖ | ➖ | ➖ | ➖ | ✅ |
| [Copy-queue timestamp queries](counters-queries-and-predication.md#timestamps) | ➖ | ➖ | ➖ | ➖ | ✅ |
| [Casting fully typed formats](formats.md#casting) | ➖ | ➖ | ➖ | ➖ | ✅ |
| [Unaligned block-compressed texture dimensions](formats.md#bc-dimensions) | ➖ | ➖ | ➖ | ➖ | ✅ |
| [64-bit shader integer operations](#d3d12_feature_data_d3d12_options1) | ➖ | ➖ | ➖ | ➖ | ✅ |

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

[`Feature`](#d3d12_feature)

A constant from the [D3D12_FEATURE](#d3d12_feature) enumeration describing the feature(s) that you want to query for support.

`pFeatureSupportData`

[in, out] A pointer to a data structure that corresponds to the value of the *Feature* parameter. To determine the corresponding data structure for each constant, see [D3D12_FEATURE](#d3d12_feature).

`FeatureSupportDataSize`

The size of the structure pointed to by the *pFeatureSupportData* parameter.

#### Return values

Returns [**S\_OK**](#api-result-codes) if successful. Returns **E\_INVALIDARG** if an unsupported data type is passed to the *pFeatureSupportData* parameter or if a size mismatch is detected for the *FeatureSupportDataSize* parameter.

The caller must initialize every input member before the call. Output-only fields are results. Input/output fields such as `HighestShaderModel` and `HighestVersion` are request ceilings replaced by the negotiated result on success.

An unrecognized selector, a mismatched payload size or invalid query input is an error, distinct from a successful query reporting `FALSE`, no support bits or a not-supported tier.

See [`D3D12_FEATURE`](#d3d12_feature). See [Formats and MSAA](formats.md#format-query-cases).

See [video device discovery](video.md#video-device-model).

<a id="id3d12device16-checkfeaturesupport1"></a>

### ID3D12Device16::CheckFeatureSupport1

#### Declaration

```cpp
HRESULT CheckFeatureSupport1(D3D12_FEATURE Feature, void *pFeatureSupportData,
                             UINT FeatureSupportDataSize, UINT SDKVersion);
```

#### Behavior

The method queries feature support using `SDKVersion` to limit the reported values of
versioned feature tiers. [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport)
uses `D3D12_LAST_SDK_VERSION_BEFORE_CLAMPING` (619) for this purpose.
Both methods report the same values for every tier in this specification.

#### Parameters

[`Feature`](#d3d12_feature)

Selects the feature and its [query structure](#selector-catalog).

`pFeatureSupportData`

[in, out] A pointer to the structure for `Feature`. The [input and output rules for `CheckFeatureSupport`](#id3d12device-checkfeaturesupport) apply.

`FeatureSupportDataSize`

The size in bytes of the selected structure.

`SDKVersion`

The Agility SDK version the application was built against, given by `D3D12_SDK_VERSION`, limited to a version supported by the device runtime.

For retail SDK versions, use `min(componentSDKVersion, deviceRuntimeSDKVersion)`. Query the device for `ID3D12DeviceConfiguration` and check the returned `HRESULT` before reading [`GetDesc().SDKVersion`](#id3d12deviceconfiguration-getdesc), rather than using the application's exported `D3D12SDKVersion`. This allows a newer component to query an older runtime while retaining clamping for an older component querying a newer runtime.

#### Return values

If `SDKVersion` specifies a retail SDK newer than the runtime supports,
the method returns `E_INVALIDARG` without querying capabilities or modifying `pFeatureSupportData`.
Otherwise, the [return values of `CheckFeatureSupport`](#id3d12device-checkfeaturesupport) apply.

<a id="d3d12_feature"></a>
<a id="selector-catalog"></a>

## Capability selector catalog

Selector names omit the `D3D12_FEATURE_` prefix. `FeatureSupportDataSize` is `sizeof` the linked payload type, including inline arrays but excluding separately pointed-to storage. The caller initializes the listed inputs. Other fields are outputs unless the owner explicitly describes an in/out field. In the table, — means no inputs; all payload fields are outputs.

| Selector | Value | Input / output convention | Payload / capability owner |
| --- | --- | --- | --- |
| `D3D12_OPTIONS` | 0 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS`](#d3d12_feature_data_d3d12_options) |
| `ARCHITECTURE` | 1 | `NodeIndex` input. Other fields output | [`D3D12_FEATURE_DATA_ARCHITECTURE`](#d3d12_feature_data_architecture) |
| `FEATURE_LEVELS` | 2 | `NumFeatureLevels`, `pFeatureLevelsRequested` input; array read; `MaxSupportedFeatureLevel` output | [`D3D12_FEATURE_DATA_FEATURE_LEVELS`](#feature-level-requests) |
| `FORMAT_SUPPORT` | 3 | `Format` input; `Support1`, `Support2` output | [`D3D12_FEATURE_DATA_FORMAT_SUPPORT`](formats.md#format-query-cases) |
| `MULTISAMPLE_QUALITY_LEVELS` | 4 | `Format`, `SampleCount`, `Flags` input; `NumQualityLevels` output | [`D3D12_FEATURE_DATA_MULTISAMPLE_QUALITY_LEVELS`](formats.md#format-query-cases) |
| `FORMAT_INFO` | 5 | `Format` input; `PlaneCount` output | [`D3D12_FEATURE_DATA_FORMAT_INFO`](formats.md#format-query-cases) |
| `GPU_VIRTUAL_ADDRESS_SUPPORT` | 6 | — | [`D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT`](resources.md#tiled-virtual-address) |
| `SHADER_MODEL` | 7 | `HighestShaderModel` in/out request ceiling/result | [`D3D12_FEATURE_DATA_SHADER_MODEL`](#shader-model-negotiation) |
| `D3D12_OPTIONS1` | 8 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS1`](#d3d12_feature_data_d3d12_options1) |
| `PROTECTED_RESOURCE_SESSION_SUPPORT` | 10 | `NodeIndex` input; `Support` output | [`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT`](#d3d12_feature_data_protected_resource_session_support) |
| `ROOT_SIGNATURE` | 12 | `HighestVersion` in/out request ceiling/result | [`D3D12_FEATURE_DATA_ROOT_SIGNATURE`](binding.md#d3d-root-signature-version) |
| `ARCHITECTURE1` | 16 | `NodeIndex` input. Other fields output | [`D3D12_FEATURE_DATA_ARCHITECTURE1`](#d3d12_feature_data_architecture1) |
| `D3D12_OPTIONS2` | 18 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS2`](#d3d12_feature_data_d3d12_options2) |
| `SHADER_CACHE` | 19 | — | [`D3D12_FEATURE_DATA_SHADER_CACHE`](#d3d12_feature_data_shader_cache) |
| `COMMAND_QUEUE_PRIORITY` | 20 | `CommandListType`, `Priority` input; `PriorityForTypeIsSupported` output | [`D3D12_FEATURE_DATA_COMMAND_QUEUE_PRIORITY`](#d3d12_feature_data_command_queue_priority) |
| `D3D12_OPTIONS3` | 21 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS3`](#d3d12_feature_data_d3d12_options3) |
| `EXISTING_HEAPS` | 22 | — | [`D3D12_FEATURE_DATA_EXISTING_HEAPS`](#d3d12_feature_data_existing_heaps) |
| `D3D12_OPTIONS4` | 23 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS4`](#d3d12_feature_data_d3d12_options4) |
| `SERIALIZATION` | 24 | `NodeIndex` input; `HeapSerializationTier` output | [`D3D12_FEATURE_DATA_SERIALIZATION`](#d3d12_feature_data_serialization) |
| `CROSS_NODE` | 25 | — | [`D3D12_FEATURE_DATA_CROSS_NODE`](#d3d12_feature_data_cross_node) |
| `D3D12_OPTIONS5` | 27 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS5`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options5) |
| `DISPLAYABLE` | 28 | — | [`D3D12_FEATURE_DATA_DISPLAYABLE`](#d3d12_feature_data_displayable) |
| `D3D12_OPTIONS6` | 30 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS6`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options6) |
| `QUERY_META_COMMAND` | 31 | `CommandId`, `NodeMask`, query input pointer/size and output pointer/size input; pointed-to output buffer written | [`D3D12_FEATURE_DATA_QUERY_META_COMMAND`](#d3d12_feature_data_query_meta_command) |
| `D3D12_OPTIONS7` | 32 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS7`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options7) |
| `PROTECTED_RESOURCE_SESSION_TYPE_COUNT` | 33 | `NodeIndex` input; `Count` output | [`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT`](#d3d12_feature_data_protected_resource_session_type_count) |
| `PROTECTED_RESOURCE_SESSION_TYPES` | 34 | `NodeIndex`, `Count`, `pTypes` input; pointed-to GUID array output; count matches TYPE_COUNT result | [`D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPES`](#d3d12_feature_data_protected_resource_session_types) |
| `D3D12_OPTIONS8` | 36 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS8`](formats.md#bc-dimensions) |
| `D3D12_OPTIONS9` | 37 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS9`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options9) |
| `D3D12_OPTIONS10` | 39 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS10`](pixel-shaders.md#d3d12_feature_data_d3d12_options10) |
| `D3D12_OPTIONS11` | 40 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS11`](#d3d12_feature_data_d3d12_options11) |
| `D3D12_OPTIONS12` | 41 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS12`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options12) |
| `D3D12_OPTIONS13` | 42 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS13`](#d3d12_feature_data_d3d12_options13) |
| `D3D12_OPTIONS14` | 43 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS14`](#d3d12_feature_data_d3d12_options14) |
| `D3D12_OPTIONS15` | 44 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS15`](#d3d12_feature_data_d3d12_options15) |
| `D3D12_OPTIONS16` | 45 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS16`](#d3d12_feature_data_d3d12_options16) |
| `D3D12_OPTIONS17` | 46 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS17`](#d3d12_feature_data_d3d12_options17) |
| `D3D12_OPTIONS18` | 47 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS18`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options18) |
| `D3D12_OPTIONS19` | 48 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS19`](#d3d12_feature_data_d3d12_options19) |
| `D3D12_OPTIONS20` | 49 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS20`](#d3d12_feature_data_d3d12_options20) |
| `PREDICATION` | 50 | — | [`D3D12_FEATURE_DATA_PREDICATION`](#d3d12_feature_data_predication) |
| `PLACED_RESOURCE_SUPPORT_INFO` | 51 | `Format`, `Dimension`, `DestHeapProperties` input; `Supported` output | [`D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO`](#d3d12_feature_data_placed_resource_support_info) |
| `HARDWARE_COPY` | 52 | — | [`D3D12_FEATURE_DATA_HARDWARE_COPY`](#d3d12_feature_data_hardware_copy) |
| `D3D12_OPTIONS21` | 53 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS21`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options21) |
| `D3D12_TIGHT_ALIGNMENT` | 54 | — | [`D3D12_FEATURE_DATA_TIGHT_ALIGNMENT`](resources.md#tight-alignment) |
| `GUID_TEXTURE_LAYOUT` | 55 | `pDesc` optional input; `Support1`, `Support2`, `GuidTextureLayoutTier`, `GuidSupported` output | [`D3D12_FEATURE_DATA_GUID_TEXTURE_LAYOUT`](resources.md#guid-texture-support) |
| `APPLICATION_SPECIFIC_DRIVER_STATE` | 56 | — | [`D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE`](#d3d12_feature_data_application_specific_driver_state) |
| `BYTECODE_BYPASS_HASH_SUPPORTED` | 57 | — | [`D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED`](#d3d12_feature_data_bytecode_bypass_hash_supported) |
| `FENCE_BARRIERS` | 59 | `NodeIndex` input; `CommandListType` in/out; `FenceBarriersTier`, `SupportFlags` output | [`D3D12_FEATURE_DATA_FENCE_BARRIERS`](#d3d12-feature-data-fence-barriers) |
| `HARDWARE_SCHEDULING_QUEUE_GROUPINGS` | 60 | — | [`D3D12_FEATURE_DATA_HARDWARE_SCHEDULING_QUEUE_GROUPINGS`](command-queues.md#hardware-scheduling-queue-groupings) |
| `SHADER_CACHE_ABI_SUPPORT` | 61 | — | [`D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT`](#d3d12_feature_data_shadercache_abi_support) |
| `ASYNC_COMMANDS` | 63 | — | [`D3D12_FEATURE_DATA_ASYNC_COMMANDS`](resource-operations.md#d3d12_feature_data_async_commands) |
| `BARRIER_LAYOUT` | 64 | `CommandListType`, `Layout` input; `Supported` output | [`D3D12_FEATURE_DATA_BARRIER_LAYOUT`](#d3d12_feature_data_barrier_layout) |
| `D3D12_OPTIONS22` | 65 | — | [`D3D12_FEATURE_DATA_D3D12_OPTIONS22`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options22) |
| `PARTIAL_GRAPHICS_PROGRAMS` | 67 | — | [`D3D12_FEATURE_DATA_PARTIAL_GRAPHICS_PROGRAMS`](state-objects.md#d3d12_feature_data_partial_graphics_programs) |
| `DUMP_FILE` | 71 | — | [`D3D12_FEATURE_DATA_DUMP_FILE`](diagnostics.md#d3d12_feature_data_dump_file) |
| `VARIABLE_GROUPSHARED_LIMITS` | 72 | — | [`D3D12_FEATURE_DATA_VARIABLE_GROUPSHARED_LIMITS`](#d3d12_feature_data_variable_groupshared_limits) |
| `USER_DEFINED_ANNOTATION` | 73 | — | [`D3D12_FEATURE_DATA_USER_DEFINED_ANNOTATION`](diagnostics.md#d3d12_feature_data_user_defined_annotation) |
| `DEBUG_BREAK` | 74 | — | [`D3D12_FEATURE_DATA_DEBUG_BREAK`](diagnostics.md#d3d12_feature_data_debug_break) |
| `LINEAR_ALGEBRA_SUPPORT` | 77 | — | [`D3D12_FEATURE_DATA_LINEAR_ALGEBRA_SUPPORT`](#d3d12_feature_data_linear_algebra_support) |
| `LINEAR_ALGEBRA_MATRIX_OPERATION_SUPPORT` | 78 | `OperationType` and the selected configuration in. Support results out. | [`D3D12_FEATURE_DATA_LINEAR_ALGEBRA_MATRIX_OPERATION_SUPPORT`](#d3d12_feature_data_linear_algebra_matrix_operation_support) |
| `EXPLICIT_PSDBS` | 79 | — | [`D3D12_FEATURE_DATA_EXPLICIT_PSDBS`](shader-delivery-and-caching.md#explicit-psdbs) |
| `LINEAR_ALGEBRA_OPERATION_ENUMERATION` | 80 | `OperationType` and array pointer in. `NumEntries` in/out. Entries out. | [`D3D12_FEATURE_DATA_LINEAR_ALGEBRA_OPERATION_ENUMERATION`](#d3d12_feature_data_linear_algebra_operation_enumeration) |
| `UAV_OF_DEPTH_STENCIL` | 81 | — | [`D3D12_FEATURE_DATA_UAV_OF_DEPTH_STENCIL`](formats.md#depth-uav-support) |

<a id="feature-level-requests"></a>

### D3D12_FEATURE_DATA_FEATURE_LEVELS

Query: `D3D12_FEATURE_FEATURE_LEVELS` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

[in] The number of [feature levels](#feature-levels) in the array at `pFeatureLevelsRequested`. Must be nonzero; a zero count causes the query to fail with `E_INVALIDARG`.

`pFeatureLevelsRequested`

[in] A pointer to an array of [D3D_FEATURE_LEVEL](#d3d-feature-level) values to evaluate. Must be non-null; a null pointer causes the query to fail with `E_INVALIDARG`.

`MaxSupportedFeatureLevel`

[out] On success, the highest supported member of the requested set, not necessarily the highest feature level known to the runtime. Request order does not select a lower supported result over a higher supported result. If none of the requested levels is supported, the query fails with `DXGI_ERROR_UNSUPPORTED`.

<a id="d3d-shader-model"></a>

### D3D_SHADER_MODEL

```cpp
typedef enum D3D_SHADER_MODEL
{
    D3D_SHADER_MODEL_NONE = 0x0, // e.g MCDM Generic devices
    D3D_SHADER_MODEL_5_1 = 0x51,
    D3D_SHADER_MODEL_6_0 = 0x60,
    D3D_SHADER_MODEL_6_1 = 0x61,
    D3D_SHADER_MODEL_6_2 = 0x62,
    D3D_SHADER_MODEL_6_3 = 0x63,
    D3D_SHADER_MODEL_6_4 = 0x64,
    D3D_SHADER_MODEL_6_5 = 0x65,
    D3D_SHADER_MODEL_6_6 = 0x66,
    D3D_SHADER_MODEL_6_7 = 0x67,
    D3D_SHADER_MODEL_6_8 = 0x68,
    D3D_SHADER_MODEL_6_9 = 0x69,
    D3D_SHADER_MODEL_6_10 = 0x6A,
    D3D_HIGHEST_SHADER_MODEL = D3D_SHADER_MODEL_6_10
} D3D_SHADER_MODEL;
```

<a id="shader-model-negotiation"></a>

### D3D12_FEATURE_DATA_SHADER_MODEL

Query: `D3D12_FEATURE_SHADER_MODEL` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_SHADER_MODEL {
  D3D_SHADER_MODEL HighestShaderModel;
} D3D12_FEATURE_DATA_SHADER_MODEL;
```

#### Members

`HighestShaderModel`

[in, out] Before calling the function, initialize this field to the highest [D3D_SHADER_MODEL](#d3d-shader-model) that the application understands. After the function completes successfully, the field contains the highest shader model that is both supported by the device and no higher than the shader model passed in.

**ID3D12Device::CheckFeatureSupport** returns **E\_INVALIDARG** if *HighestShaderModel* isn't known by the current runtime.

This `E_INVALIDARG` result reports an unrecognized request, not the device's shader model support. The application can query again with a lower model. Other errors are not evidence that the requested model is unsupported.

<a id="architecture-queries"></a>

### Architecture queries

<a id="d3d12_feature_data_architecture"></a>

#### D3D12_FEATURE_DATA_ARCHITECTURE

Query: `D3D12_FEATURE_ARCHITECTURE` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

[in] In multi-adapter operation, this indicates which physical adapter of the device is relevant. See [adapter identity and linked nodes](#identity). **NodeIndex** is filled out by the application before calling [CheckFeatureSupport](#id3d12device-checkfeaturesupport), as the application can retrieve details about the architecture of each adapter.

`TileBasedRenderer`

[out] Specifies whether the hardware and driver support a tile-based renderer. The runtime sets this member to **TRUE** if the hardware and driver support a tile-based renderer.

`UMA`

[out] Specifies whether the hardware and driver support UMA. The runtime sets this member to **TRUE** if the hardware and driver support UMA.

`CacheCoherentUMA`

[out] Specifies whether the hardware and driver support cache-coherent UMA. The runtime sets this member to **TRUE** if the hardware and driver support cache-coherent UMA.

##### Remarks

`D3D12_FEATURE_DATA_ARCHITECTURE1` adds `IsolatedMMU` to the original architecture query and supersedes it starting with Windows 10, version 1703.

<a id="d3d12_feature_data_architecture1"></a>

#### D3D12_FEATURE_DATA_ARCHITECTURE1

Query: `D3D12_FEATURE_ARCHITECTURE1` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

[in] In multi-adapter operation, this indicates which physical adapter of the device is relevant. See [adapter identity and linked nodes](#identity). **NodeIndex** is filled out by the application before calling [CheckFeatureSupport](#id3d12device-checkfeaturesupport), as the application can retrieve details about the architecture of each adapter.

`TileBasedRenderer`

[out] Specifies whether the hardware and driver support a tile-based renderer. The runtime sets this member to **TRUE** if the hardware and driver support a tile-based renderer.

`UMA`

[out] Specifies whether the hardware and driver support UMA. The runtime sets this member to **TRUE** if the hardware and driver support UMA.

`CacheCoherentUMA`

[out] Specifies whether the hardware and driver support cache-coherent UMA. The runtime sets this member to **TRUE** if the hardware and driver support cache-coherent UMA.

`IsolatedMMU`

[out] Specifies whether the hardware and driver support isolated Memory Management Unit (MMU). The runtime sets this member to **TRUE** if the GPU honors CPU page table properties like **MEM\_WRITE\_WATCH** (for more information, see [VirtualAlloc](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc)) and **PAGE\_READONLY** (for more information, see [Memory Protection Constants](https://learn.microsoft.com/en-us/windows/win32/Memory/memory-protection-constants)).

If **TRUE**, the application must take care to not use memory with these page table properties with the GPU, as the GPU might trigger these page table properties in unexpected ways. For example, GPU write operations might be coarser than the application expects, particularly writes from within shaders. Certain write-watch pages might appear dirty, even when it isn't obvious how GPU writes may have affected them. GPU operations associated with upload and readback heap usage scenarios work well with write-watch pages, but might occasionally generate false positives that can be safely ignored.

##### Context

###### UMA and cache-coherent UMA
 D3D12 apps should be concerned about managing memory residency and providing the optimal heap properties. D3D12 apps can stay simplified and run reasonably well across many GPU architectures by only managing the residency for resources in [D3D12_HEAP_TYPE](resources.md#d3d12-heap-type)\_DEFAULT heaps. Those apps only need to call [IDXGIAdapter3::QueryVideoMemoryInfo](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/nf-dxgi1_4-idxgiadapter3-queryvideomemoryinfo) for DXGI\_MEMORY\_SEGMENT\_GROUP\_LOCAL, and they must be tolerant that D3D12\_HEAP\_TYPE\_UPLOAD and D3D12\_HEAP\_TYPE\_READBACK come from that same memory segment group.
However, such a simple design is too constraining for applications that push the limits. So, D3D12\_FEATURE\_DATA\_ARCHITECTURE helps applications better optimize for the underlying adapter properties.

Some applications may want to better optimize for discrete adapters, and take on the additional complexity of managing both system memory and video memory budgets. If the size of upload heaps rivals the size of default textures, a near doubling of memory utilization is available. When supporting such optimizations, an application can either detect two residency budgets or recognize **UMA** is **false**.

Some applications may want to better optimize for integrated/ UMA adapters, especially those that are interested in extending battery life on mobile device. Simple D3D12 applications are forced into copying data between heaps with different attributions, when it isn't always necessary on UMA. However, the UMA property, by itself, encompasses a reasonably vague grey area of GPU designs. Do not assume UMA means all GPU-accessible memory can be freely made CPU-accessible, because it doesn't. There's a property that more closely aligns to that type of thinking: **CacheCoherentUMA**.

When **CacheCoherentUMA** is **false**, a single residency budget is available but the UMA design commonly benefits from the three heap attributions. Opportunities do exist to remove resource copying through wise usage of upload and readback resources and heaps, that provide CPU-access to the memory. Such opportunities are not clear-cut, though. So, applications should be cautious; and experimentation across a variety of "UMA" systems is advisable, as resorting to enabling or precluding certain device IDs may be warranted. An understanding of the GPU memory architecture and how heap types translate to cache properties is recommended. The feasibility of success is likely dependent on how often each processor either reads or writes the data, the size and locality of data accesses, etc. For advanced developers: when **UMA** is true and **CacheCoherentUMA** is **false**, the most unique characteristic for these adapters is that upload heaps are still write-combined. However, some UMA adapters benefit from both the no-CPU-access and write-combine properties of default and upload heaps. See [GetCustomHeapProperties](resources.md#get-custom-heap-properties).

When **CacheCoherentUMA** is true, applications can more strongly entertain abandoning the attribution of heaps and using the custom heap equivalent of upload heaps everywhere. Zero-copy UMA optimizations such as those offered by [WriteToSubresource](resources.md#resource-write-to-subresource) are more generally encouraged as more scenarios will just benefit from shared usage. The memory model is very conducive to more scenarios and wider adoption. Some corner cases may still exist where benefits are not easily obtained, but they should be much rarer and less detrimental than other options. For advanced developers: **CacheCoherentUMA** means that a significant amount of the caches in the memory hierarchy are also unified or integrated between the CPU and GPU. The most unique observable characteristic is that upload heaps are actually write-back on **CacheCoherentUMA**. For these architectures, the usage of write-combine on upload heaps is commonly a detriment.

The low-level details should be ignored by a vast majority of single-adapter applications. As usual, single-adapter applications can simplify the landscape and ensure that the CPU writes to upload heaps use patterns that are write-combine-friendly. The lower-level details help reinforce the concepts for multi-adapter applications. Multi-adapter applications likely need to understand adapter architecture properties well enough to choose the optimal custom heap properties to efficiently move data between adapters.

### D3D12 options

<a id="d3d12_feature_data_d3d12_options"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS

Query: `D3D12_FEATURE_D3D12_OPTIONS` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

[out] Specifies whether **double** types are allowed for shader operations. If **TRUE**, double types are allowed; otherwise **FALSE**. The supported operations and numeric requirements are defined under [64-bit (double-precision) floating point](numeric-and-data-rules.md#numeric-3-1-4).

To use any HLSL shader that is compiled with a **double** type, the runtime must set **DoublePrecisionFloatShaderOps** to **TRUE**.

`OutputMergerLogicOp`

[out] Specifies whether logic operations are available in blend state. The runtime sets this member to **TRUE** if logic operations are available in blend state and **FALSE** otherwise. For D3D12 graphics devices, this member is optional at feature level 11_0 and **TRUE** at feature level 11_1 or higher.

`MinPrecisionSupport`

[out] A combination of [D3D12_SHADER_MIN_PRECISION_SUPPORT](common-shader-internals.md#minimum-precision)-typed values that are combined by using a bitwise OR operation. The resulting value specifies minimum precision levels that the driver supports for shader stages. A value of zero indicates that the driver supports only full 32-bit precision for all shader stages.

`TiledResourcesTier`

[out] Specifies whether the hardware and driver support tiled resources. The runtime sets this member to a [D3D12_TILED_RESOURCES_TIER](resources.md#d3d12-tiled-resources-tier)-typed value that indicates if the hardware and driver support tiled resources and at what tier level.

`ResourceBindingTier`

[out] Specifies the level at which the hardware and driver support resource binding. The runtime sets this member to a [D3D12_RESOURCE_BINDING_TIER](binding.md#binding-capabilities)-typed value that indicates the tier level.

`PSSpecifiedStencilRefSupported`

[out] Specifies whether pixel shader stencil ref is supported. If **TRUE**, it's supported; otherwise **FALSE**.

`TypedUAVLoadAdditionalFormats`

[out] Specifies whether the loading of additional formats for typed unordered-access views (UAVs) is supported. If **TRUE**, it's supported; otherwise **FALSE**.

`ROVsSupported`

[out] Specifies whether [Rasterizer Order Views](pixel-shaders.md#rovs) (ROVs) are supported. If **TRUE**, they're supported; otherwise **FALSE**.

`ConservativeRasterizationTier`

[out] Specifies the level at which the hardware and driver support conservative rasterization. The runtime sets this member to a [D3D12_CONSERVATIVE_RASTERIZATION_TIER](rasterization.md#conservative)-typed value that indicates the tier level.

`MaxGPUVirtualAddressBitsPerResource`

[out] Don't use this field; instead, use the [D3D12_FEATURE_DATA_GPU_VIRTUAL_ADDRESS_SUPPORT](resources.md#d3d12-feature-data-gpu-virtual-address-support) query (a structure with a **MaxGPUVirtualAddressBitsPerResource** member), which is more accurate.

`StandardSwizzle64KBSupported`

[out] TRUE if the hardware supports textures with the 64KB standard swizzle pattern. Support for this pattern enables zero-copy texture optimizations while providing near-equilateral locality for each dimension within the texture. For texture swizzle options and restrictions, see [D3D12_TEXTURE_LAYOUT](resources.md#d3d12-texture-layout).

`CrossNodeSharingTier`

[out] A [D3D12_CROSS_NODE_SHARING_TIER](sharing-and-interoperability.md#cross-node-sharing-tier) enumeration constant that specifies the level of sharing across nodes of an adapter that has multiple nodes, such as Tier 1 Emulated, Tier 1, or Tier 2.

`CrossAdapterRowMajorTextureSupported`

[out] FALSE means the device only supports copy operations to and from cross-adapter row-major textures. TRUE means the device supports shader resource views, unordered access views, and render target views of cross-adapter row-major textures. "Cross-adapter" means between multiple adapters (even from different IHVs).

`VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation`

[out] Whether the viewport (VP) and Render Target (RT) array index from any shader feeding the rasterizer are supported without geometry shader emulation. Drivers must support this feature, either natively or by emulation, so this is a performance hint rather than a capability.

`ResourceHeapTier`

[out] Specifies the level at which the hardware and driver require heap attribution related to resource type. The runtime sets this member to a [D3D12_RESOURCE_HEAP_TIER](resources.md#resource-heap-tiers) enumeration constant.


<a id="d3d12_feature_data_d3d12_options1"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS1

Query: `D3D12_FEATURE_D3D12_OPTIONS1` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

[out] True if the driver supports HLSL 6.0 wave operations.

`WaveLaneCountMin`

[out] Specifies the baseline number of lanes in the SIMD wave that this implementation can support. This term is sometimes known as "wavefront size" or "warp width". Currently apps should rely only on this minimum value for sizing workloads.

`WaveLaneCountMax`

[out] Specifies the maximum number of lanes in the SIMD wave that this implementation can support.

`TotalLaneCount`

[out] Specifies the total number of SIMD lanes on the hardware.

`ExpandedComputeResourceStates`

[out] Indicates transitions are possible in and out of the CBV, and indirect argument states, on compute command lists. If [CheckFeatureSupport](#id3d12device-checkfeaturesupport) succeeds this value will always be true.

`Int64ShaderOps`

[out] Indicates that 64-bit integer operations are supported.

<a id="d3d12_feature_data_d3d12_options2"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS2

Query: `D3D12_FEATURE_D3D12_OPTIONS2` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS2 {
  BOOL                                     DepthBoundsTestSupported;
  D3D12_PROGRAMMABLE_SAMPLE_POSITIONS_TIER ProgrammableSamplePositionsTier;
} D3D12_FEATURE_DATA_D3D12_OPTIONS2;
```

##### Members

`DepthBoundsTestSupported`

[out] On return, contains true if depth-bounds tests are supported; otherwise, false.

`ProgrammableSamplePositionsTier`

[out] On return, contains a value that indicates the level of support offered for programmable sample positions.


<a id="d3d12_feature_data_d3d12_options3"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS3

Query: `D3D12_FEATURE_D3D12_OPTIONS3` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

[out] Indicates whether timestamp queries are supported on copy queues.

`CastingFullyTypedFormatSupported`

[out] Indicates whether casting from one fully typed format to another, compatible, format is supported.

`WriteBufferImmediateSupportFlags`

[out] Indicates the kinds of command lists that support the ability to write an immediate value directly from the command stream into a specified buffer.

`ViewInstancingTier`

[out] Indicates the level of support the adapter has for view instancing.

`BarycentricsSupported`

[out] Indicates whether barycentrics are supported.

<a id="d3d12_feature_data_d3d12_options4"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS4

Query: `D3D12_FEATURE_D3D12_OPTIONS4` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

[out] Indicates whether 64KB-aligned MSAA textures are supported.

`SharedResourceCompatibilityTier`

[out] See [D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER](sharing-and-interoperability.md#cross-api-compatibility).

Indicates the tier of cross-API sharing support.

See [sharing capability domains](sharing-and-interoperability.md#adapter-domains).

`Native16BitShaderOpsSupported`

[out] Indicates [native 16-bit shader operations](numeric-and-data-rules.md#native16) are supported. These operations require shader model 6\_2.

<a id="d3d12_feature_data_d3d12_options5"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS5

Query: `D3D12_FEATURE_D3D12_OPTIONS5` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS5
{
    BOOL SRVOnlyTiledResourceTier3;
    D3D12_RENDER_PASS_TIER RenderPassesTier;
    D3D12_RAYTRACING_TIER RaytracingTier;
} D3D12_FEATURE_DATA_D3D12_OPTIONS5;
```

##### Members

`SRVOnlyTiledResourceTier3`

[out] See [read-only volume tiled resources](resources.md#tiled-tiers).

`RenderPassesTier`

[out] See [render pass support tiers](output-merger.md#render-pass-support).

`RaytracingTier`

[out] See [raytracing support tiers](#raytracing-tiers).

<a id="raytracing-tiers"></a>

##### Raytracing support tiers

`RaytracingTier` reports the device's overall raytracing tier. See [Acceleration structures](acceleration-structures.md#availability), [Ray traversal](ray-traversal.md#inline-raytracing), [Raytracing shader pipelines](raytracing-pipelines.md#availability-and-driver-responsibilities), and [raytracing state object availability](state-objects.md#availability).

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

Value                               | Definition
-----                               | ----------
`D3D12_RAYTRACING_TIER_NOT_SUPPORTED` | No support for raytracing on the device. Attempts to create any raytracing related object will fail and using raytracing related APIs on command lists results in undefined behavior.
`D3D12_RAYTRACING_TIER_1_0` | The device supports the full raytracing functionality described in the unified raytracing chapters, except features added in higher tiers listed below.
`D3D12_RAYTRACING_TIER_1_1` | Adds: <li>Support for indirect DispatchRays() calls (ray generation shader invocation) via [ExecuteIndirect()](indirect-execution.md#executeindirect).</li><li>Support for [incremental additions to existing state objects](state-objects.md#addtostateobject) via [AddToStateObject()](state-objects.md#addtostateobject).</li><li>Support for [inline raytracing](ray-traversal.md#inline-raytracing) via [RayQuery](ray-traversal.md#rayquery) objects declarable in any shader stage.</li><li>[GeometryIndex()](raytracing-pipelines.md#geometryindex) intrinsic added to relevant raytracing shaders, for applications that wish to distinguish geometries manually in shaders in addition to or instead of by burning shader table slots.</li><li>Additional [ray flags](ray-traversal.md#ray-flags), `RAY_FLAG_SKIP_TRIANGLES` and `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES`.</li><li>New version of raytracing pipeline config subobject, [D3D12_RAYTRACING_PIPELINE_CONFIG1](state-objects.md#d3d12_raytracing_pipeline_config1), adding a flags field, [D3D12_RAYTRACING_PIPELINE_FLAGS](state-objects.md#d3d12_raytracing_pipeline_flags). The equivalent subobject in HLSL is [RaytracingPipelineConfig1](state-objects.md#dxil-raytracing-pipeline-config1).  The available flags, `D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_TRIANGLES` and `D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_PROCEDURAL_PRIMITIVES` (minus `D3D12_` when defined in HLSL) behave like OR'ing the equivalent RAY_FLAGS above into any [TraceRay()](raytracing-pipelines.md#traceray) call in a raytracing pipeline, except that these do not show up in a [RayFlags()](raytracing-pipelines.md#rayflags) call from a shader. Implementations may be able to make pipeline optimizations knowing that one of the primitive types can be skipped.</li><li>Additional vertex formats supported for acceleration structure build input as part of [D3D12_RAYTRACING_GEOMETRY_TRIANGLES_DESC](acceleration-structures.md#d3d12_raytracing_geometry_triangles_desc).</li>
`D3D12_RAYTRACING_TIER_1_2` |Adds:<li>[Opacity Micromaps](acceleration-structures.md#opacity-micromaps)</li><li>[Shader Execution Reordering](raytracing-pipelines.md#shader-execution-reordering)</li><li>The parts of these features involving shader code, which would be all of Shader Execution Reordering, as well as a small portion of Opacity Micromaps, exist in Shader Model 6.9.</li><li>All devices that support raytracing at all (`D3D12_RAYTRACING_TIER_1_0`+) and support Shader Model 6.9 must support [Shader Execution Reordering](raytracing-pipelines.md#shader-execution-reordering).  `D3D12_RAYTRACING_TIER_1_2` simply means the device supports all of the features listed here.</li>

<a id="d3d12_feature_data_d3d12_options6"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS6

Query: `D3D12_FEATURE_D3D12_OPTIONS6` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

##### Members

`AdditionalShadingRatesSupported`

[out] See [coarse shading sizes and MSAA support](pixel-shaders.md#vrs-support).

`PerPrimitiveShadingRateSupportedWithViewportIndexing`

[out] See [VRS tier capabilities](pixel-shaders.md#vrs-tiering).

`VariableShadingRateTier`

[out] See [VRS tiers](pixel-shaders.md#vrs-tiering).

`ShadingRateImageTileSize`

[out] See [screen-space shading rate image](pixel-shaders.md#vrs-image).

`BackgroundProcessingSupported`

[out] See [background processing control](execution.md#id3d12device6-setbackgroundprocessingmode).

<a id="d3d12_feature_data_d3d12_options7"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS7

Query: `D3D12_FEATURE_D3D12_OPTIONS7` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

##### Members

`MeshShaderTier`

[out] See [mesh and amplification shader support](amplification-and-mesh-shaders.md#availability).

`SamplerFeedbackTier`

[out] See [sampler feedback tiers](common-shader-internals.md#feedback-capability-tiers).

<a id="d3d12_feature_data_d3d12_options9"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS9

Query: `D3D12_FEATURE_D3D12_OPTIONS9` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

##### Members

`MeshShaderPipelineStatsSupported`

[out] See [AS/MS pipeline statistics](counters-queries-and-predication.md#mesh-statistics).

`MeshShaderSupportsFullRangeRenderTargetArrayIndex`

[out] See [render target array index range](amplification-and-mesh-shaders.md#render-target-array-index).

`AtomicInt64OnTypedResourceSupported`

[out] A boolean that specifies whether typed resource 64-bit integer atomics are supported.

`AtomicInt64OnGroupSharedSupported`

[out] A boolean that specifies whether 64-bit integer atomics are supported on `groupshared` variables.

These two [atomic capabilities](dxil.md#atomic-and-barrier-operations) are optional in Shader Model 6.6.

`DerivativesInMeshAndAmplificationShadersSupported`

[out] See [mesh and amplification shader derivatives](amplification-and-mesh-shaders.md#derivatives).


`WaveMMATier`

[out] Always `D3D12_WAVE_MMA_TIER_NOT_SUPPORTED` (0). Wave matrix multiply-accumulate operations are not supported.

<a id="d3d12_feature_data_d3d12_options11"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS11

Query: `D3D12_FEATURE_D3D12_OPTIONS11` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS11 {
  BOOL AtomicInt64OnDescriptorHeapResourceSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS11;
```

##### Members

`AtomicInt64OnDescriptorHeapResourceSupported`

[out] Indicates whether or not 64-bit integer atomics on resources in descriptor heaps are supported. `true` if supported, otherwise `false`.

<a id="d3d12_feature_data_d3d12_options12"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS12

Query: `D3D12_FEATURE_D3D12_OPTIONS12` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS12
{
    D3D12_TRI_STATE MSPrimitivesPipelineStatisticIncludesCulledPrimitives;
    BOOL EnhancedBarriersSupported;
    BOOL RelaxedFormatCastingSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS12;
```

##### Members

`MSPrimitivesPipelineStatisticIncludesCulledPrimitives`

[out] See [culled-primitive statistics](counters-queries-and-predication.md#culled-primitives).

`EnhancedBarriersSupported`

[out] See [enhanced barriers](synchronization.md#enhanced-barriers).

`RelaxedFormatCastingSupported`

[out] See [format casting](formats.md#casting).

<a id="d3d12_feature_data_d3d12_options13"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS13

Query: `D3D12_FEATURE_D3D12_OPTIONS13` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

##### Members

`UnrestrictedBufferTextureCopyPitchSupported`

[out] Reports support for [unrestricted buffer texture copy row pitch and offset](resource-operations.md#copy-pitch).

`UnrestrictedVertexElementAlignmentSupported`

[out] Reports support for [unrestricted vertex element alignment](vertex-processing.md#alignment).

`InvertedViewportHeightFlipsYSupported`

[out] Reports support for [inverted viewports](rasterization.md#inverted-viewports).

`InvertedViewportDepthFlipsZSupported`

[out] Reports support for [inverted viewports](rasterization.md#inverted-viewports).

`TextureCopyBetweenDimensionsSupported`

[out] Reports support for [texture copy between inequal dimension textures](resource-operations.md#copy-pitch).

`AlphaBlendFactorSupported`

[out] Reports support for [alpha blend factor](output-merger.md#alpha-factors).

<a id="d3d12_feature_data_d3d12_options14"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS14

Query: `D3D12_FEATURE_D3D12_OPTIONS14` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS14
{
    BOOL AdvancedTextureOpsSupported;
    BOOL WriteableMSAATexturesSupported;
    BOOL IndependentFrontAndBackStencilRefMaskSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS14;
```

##### Members

`AdvancedTextureOpsSupported`

[out] See [unsigned integer sampling](common-shader-internals.md#integer-sampling), including [integer border colors](common-shader-internals.md#integer-border-colors); [raw gathers](common-shader-internals.md#raw-gather); [programmable load/sample offsets](common-shader-internals.md#programmable-offsets); and [explicit-LOD comparison sampling](common-shader-internals.md#sample-cmp-level).

`WriteableMSAATexturesSupported`

[out] See [multisampled texture UAVs](binding.md#multisampled-texture-uavs) and their [resource creation requirements](resources.md#writable-msaa).

`IndependentFrontAndBackStencilRefMaskSupported`

[out] See [independent front and back stencil](output-merger.md#independent-stencil).

<a id="d3d12_feature_data_d3d12_options15"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS15

Query: `D3D12_FEATURE_D3D12_OPTIONS15` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS15
{
    BOOL TriangleFanSupported;
    BOOL DynamicIndexBufferStripCutSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS15;
```

##### Members

`TriangleFanSupported`

[out] Reports support for the [triangle-fan primitive topology](vertex-processing.md#triangle-fans).

`DynamicIndexBufferStripCutSupported`

[out] See [dynamic index buffer strip cuts](vertex-processing.md#strip-cuts).

<a id="d3d12_feature_data_d3d12_options16"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS16

Query: `D3D12_FEATURE_D3D12_OPTIONS16` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS16
{
    BOOL DynamicDepthBiasSupported;
    BOOL GPUUploadHeapSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS16;
```

##### Members

`DynamicDepthBiasSupported`

[out] See [dynamic depth bias](rasterization.md#depth-bias).

`GPUUploadHeapSupported`

[out] See [GPU upload heaps](resources.md#gpu-upload).

<a id="d3d12_feature_data_d3d12_options17"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS17

Query: `D3D12_FEATURE_D3D12_OPTIONS17` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS17
{
    BOOL NonNormalizedCoordinateSamplersSupported;
    BOOL ManualWriteTrackingResourceSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS17;
```

##### Members

`NonNormalizedCoordinateSamplersSupported`

[out] See [non-normalized coordinate samplers](common-shader-internals.md#non-normalized-coordinates).

`ManualWriteTrackingResourceSupported`

[out] See [manual write tracking resources](resources.md#manual-write-tracking).

<a id="d3d12_feature_data_d3d12_options18"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS18

Query: `D3D12_FEATURE_D3D12_OPTIONS18` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS18
{
    BOOL RenderPassesValid;
} D3D12_FEATURE_DATA_D3D12_OPTIONS18;
```

##### Members

`RenderPassesValid`

[out] Reports whether the render pass API is valid for use. See [render pass support](output-merger.md#render-pass-support).

<a id="d3d12_feature_data_d3d12_options19"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS19

Query: `D3D12_FEATURE_D3D12_OPTIONS19` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

##### Members

`MismatchingOutputDimensionsSupported`

[out] See [mismatching output dimensions](output-merger.md#mismatching-output-dimensions).

`SupportedSampleCountsWithNoOutputs`

[out] See [sample counts with no outputs](pipeline-state.md#no-output-samples).

`PointSamplingAddressesNeverRoundUp`

[out] See [point sampling address rounding](common-shader-internals.md#point-address-rounding).

`RasterizerDesc2Supported`

[out] See [line rasterization mode selection](rasterization.md#line-mode-selection).

`NarrowQuadrilateralLinesSupported`

[out] See [line rasterization mode selection](rasterization.md#line-mode-selection).

`AnisoFilterWithPointMipSupported`

[out] See [anisotropic filtering with point mip filtering](binding.md#anisotropic-point-mip).

`MaxSamplerDescriptorHeapSize`

[out] See [binding capabilities and limits](binding.md#binding-capabilities).

`MaxSamplerDescriptorHeapSizeWithStaticSamplers`

[out] See [binding capabilities and limits](binding.md#binding-capabilities).

`MaxViewDescriptorHeapSize`

[out] See [binding capabilities and limits](binding.md#binding-capabilities).

`ComputeOnlyCustomHeapSupported`

[out] Reports custom-heap support only for devices whose actual maximum supported feature level is [`D3D_FEATURE_LEVEL_1_0_CORE`](#compute-only-feature-level). The option is irrelevant on devices with a higher maximum supported feature level, even when device creation requested a `1_0_CORE` minimum. [Resources](resources.md#compute-only-heap-support) defines the resulting prohibition on all `D3D12_HEAP_TYPE_CUSTOM` heap creation when this field is `FALSE` in the applicable device class.

<a id="d3d12_feature_data_d3d12_options20"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS20

Query: `D3D12_FEATURE_D3D12_OPTIONS20` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS20
{
    BOOL ComputeOnlyWriteWatchSupported;
    D3D12_RECREATE_AT_TIER RecreateAtTier;
} D3D12_FEATURE_DATA_D3D12_OPTIONS20;
```

##### Members

`ComputeOnlyWriteWatchSupported`

[out] Reports write-watch support only for devices whose actual maximum supported feature level is [`D3D_FEATURE_LEVEL_1_0_CORE`](#compute-only-feature-level). The option is irrelevant on devices with a higher maximum supported feature level, even when device creation requested a `1_0_CORE` minimum. [Resources](resources.md#compute-only-heap-support) defines the resulting prohibition on all `D3D12_HEAP_FLAG_ALLOW_WRITE_WATCH` uses when this field is `FALSE` in the applicable device class.


`RecreateAtTier`

[out] Reports the supported [capture/replay GPU-address recreation tier](#d3d12-recreate-at-tier).

<a id="d3d12_feature_data_d3d12_options21"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS21

Query: `D3D12_FEATURE_D3D12_OPTIONS21` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS21
{
    D3D12_WORK_GRAPHS_TIER WorkGraphsTier;
    D3D12_EXECUTE_INDIRECT_TIER ExecuteIndirectTier;
    BOOL SampleCmpGradientAndBiasSupported;
    BOOL ExtendedCommandInfoSupported;
} D3D12_FEATURE_DATA_D3D12_OPTIONS21;
```

##### Members

`WorkGraphsTier`

[out] See [work graph tiers](state-objects.md#d3d12_work_graphs_tier).

`ExecuteIndirectTier`

[out] See [indirect execution tiers](indirect-execution.md#incrementing-constant).

`SampleCmpGradientAndBiasSupported`

[out] See [comparison sampling with bias or explicit gradients](common-shader-internals.md#expanded-comparison-sampling).


`ExtendedCommandInfoSupported`

[out] Indicates support for [extended command information](vertex-processing.md#shader-fetching).

<a id="d3d12_feature_data_d3d12_options22"></a>

#### D3D12_FEATURE_DATA_D3D12_OPTIONS22

Query: `D3D12_FEATURE_D3D12_OPTIONS22` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS22
{
    BOOL ShaderExecutionReorderingActuallyReorders;
    BOOL CreateByteOffsetViewsSupported;
    UINT Max1DDispatchSize;
    UINT Max1DDispatchMeshSize;
} D3D12_FEATURE_DATA_D3D12_OPTIONS22;
```

##### Members

`ShaderExecutionReorderingActuallyReorders`

[out] Reports whether the device actually reorders threads; see [SER device support](raytracing-pipelines.md#ser-device-support).

`CreateByteOffsetViewsSupported`

[out] See [byte offset view support](binding.md#byte-offset-view-support).

`Max1DDispatchSize`

[out] The maximum number of thread groups that can be dispatched in the X dimension for Compute Shaders when Y = 1 and Z = 1. Must be at least 65,535 (the value of `D3D12_CS_DISPATCH_MAX_THREAD_GROUPS_PER_DIMENSION`). This limit also applies to grids launched in Work Graphs, however Work Graphs are additionally constrained by the maximum total number of thread groups as defined by `D3D12_WORK_GRAPHS_DISPATCH_MAX_THREAD_GROUPS_PER_GRID` (16,777,215). This means that while `Max1DDispatchSize` may be larger than 16,777,215, Work Graph dispatches cannot exceed this total thread group limit.

`Max1DDispatchMeshSize`

[out] The maximum number of thread groups that can be dispatched in the X dimension for Mesh Shaders (via `DispatchMesh`) when Y = 1 and Z = 1. Must be at least 65,535 (the value of `D3D12_CS_DISPATCH_MAX_THREAD_GROUPS_PER_DIMENSION`). This value must not exceed 4,194,303 (the value of `D3D12_MS_DISPATCH_MAX_THREAD_GROUPS_PER_GRID`), which is the maximum total number of thread groups allowed for Mesh Shader dispatches.

##### Remarks

When queried on an existing driver which does not provide the expanded dispatch capabilities the D3D12 runtime will automatically return 65535 for both `Max1DDispatchSize` and `Max1DDispatchMeshSize` as defined by `D3D12_CS_DISPATCH_MAX_THREAD_GROUPS_PER_DIMENSION`.

`DispatchMesh` also requires the [mesh shader capability and pipeline](amplification-and-mesh-shaders.md#availability).

<a id="standalone-query-payloads"></a>

### Standalone query payloads

<a id="d3d12_feature_data_predication"></a>

#### D3D12_FEATURE_DATA_PREDICATION

Query: `D3D12_FEATURE_PREDICATION` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_PREDICATION
{
    BOOL Supported;
} D3D12_FEATURE_DATA_PREDICATION;
```

##### Members

`Supported`

[out] Reports whether predication is supported.

`Supported` must be `TRUE` on devices whose maximum supported feature level is [CORE](#compute-only-feature-level) or a graphics feature level. Predication is optional on devices whose maximum supported feature level is [GENERIC](#generic-feature-level).



<a id="d3d12_feature_data_placed_resource_support_info"></a>

#### D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO

Query: `D3D12_FEATURE_PLACED_RESOURCE_SUPPORT_INFO` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO
{
    DXGI_FORMAT Format;
    D3D12_RESOURCE_DIMENSION Dimension;
    D3D12_HEAP_PROPERTIES DestHeapProperties;
    BOOL Supported;
} D3D12_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO;
```

##### Members

`Format`

[in] The format of the proposed placed resource.

`Dimension`

[in] The dimension of the proposed placed resource.

`DestHeapProperties`

[in] The properties of the proposed destination heap.

`Supported`

[out] Whether the proposed placed resource and destination heap combination is supported.

Devices whose maximum supported feature level is [CORE](#compute-only-feature-level) or a graphics feature level must report `TRUE` for valid input combinations whose format and resource dimension are supported. On devices whose maximum supported feature level is [GENERIC](#generic-feature-level), placed-resource support is optional and is reported for the supplied resource and destination-heap properties.



<a id="d3d12_feature_data_hardware_copy"></a>

#### D3D12_FEATURE_DATA_HARDWARE_COPY

Query: `D3D12_FEATURE_HARDWARE_COPY` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_HARDWARE_COPY
{
    BOOL Supported;
} D3D12_FEATURE_DATA_HARDWARE_COPY;
```

##### Members

`Supported`

[out] Reports hardware copy support.

`Supported` must be `TRUE` on devices whose maximum supported feature level is [CORE](#compute-only-feature-level) or a graphics feature level. On devices whose maximum supported feature level is [GENERIC](#generic-feature-level), it reports optional accelerator-based copying and COPY command support; an accelerator with dedicated L1 memory must report `TRUE` so data can be transferred to and from system memory.

<a id="d3d12_feature_data_existing_heaps"></a>

#### D3D12_FEATURE_DATA_EXISTING_HEAPS

Query: `D3D12_FEATURE_EXISTING_HEAPS` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_EXISTING_HEAPS {
  BOOL Supported;
} D3D12_FEATURE_DATA_EXISTING_HEAPS;
```

##### Members

`Supported`

[out] **TRUE** if the adapter can create a heap from existing system memory. Otherwise, **FALSE**.

##### Context

For a variety of performance and compatibility reasons, applications should not make use of this feature except for diagnostic purposes. In particular, heaps created using this feature only support system-memory heaps with cross-adapter properties, which precludes many optimization opportunities that typical application scenarios could otherwise take advantage of.

<a id="heap-serialization-capability"></a>
<a id="d3d12_feature_data_serialization"></a>

#### D3D12_FEATURE_DATA_SERIALIZATION

Query: `D3D12_FEATURE_SERIALIZATION` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

<a id="d3d12-heap-serialization-tier"></a>

```cpp
typedef enum D3D12_HEAP_SERIALIZATION_TIER
{
    D3D12_HEAP_SERIALIZATION_TIER_0 = 0,
    D3D12_HEAP_SERIALIZATION_TIER_10 = 10,
} D3D12_HEAP_SERIALIZATION_TIER;
```

##### Constants

| Constant | Meaning |
|---|---|
| `D3D12_HEAP_SERIALIZATION_TIER_0` | Indicates that heap serialization is not supported. |
| `D3D12_HEAP_SERIALIZATION_TIER_10` | Indicates that heap serialization is supported. Your application can serialize resource data in heaps through copying APIs such as [CopyResource](resource-operations.md#copyresource), without necessarily requiring an explicit [state transition](synchronization.md#legacy-promotion-and-decay) of resources on those heaps. |

```cpp
typedef struct D3D12_FEATURE_DATA_SERIALIZATION
{
    UINT NodeIndex;
    D3D12_HEAP_SERIALIZATION_TIER HeapSerializationTier;
} D3D12_FEATURE_DATA_SERIALIZATION;
```

##### Members

`NodeIndex`

[in] The index of the device node to query.

`HeapSerializationTier`

[out] See [D3D12_HEAP_SERIALIZATION_TIER](#d3d12-heap-serialization-tier).

<a id="d3d12_feature_data_cross_node"></a>

#### D3D12_FEATURE_DATA_CROSS_NODE

Query: `D3D12_FEATURE_CROSS_NODE` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_CROSS_NODE {
  D3D12_CROSS_NODE_SHARING_TIER SharingTier;
  BOOL                          AtomicShaderInstructions;
} D3D12_FEATURE_DATA_CROSS_NODE;
```

##### Members

`SharingTier`

[out] See [D3D12_CROSS_NODE_SHARING_TIER](sharing-and-interoperability.md#cross-node-sharing-tier).

Indicates the tier of sharing across linked nodes of the adapter. Linked node sharing is distinct from unlinked cross-adapter sharing.

`AtomicShaderInstructions`

[out] Indicates support for atomic shader instructions across linked nodes of the adapter.

<a id="d3d12_feature_data_displayable"></a>

#### D3D12_FEATURE_DATA_DISPLAYABLE

Query: `D3D12_FEATURE_DISPLAYABLE` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_DISPLAYABLE {
  BOOL                                     DisplayableTexture;
  D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER SharedResourceCompatibilityTier;
} D3D12_FEATURE_DATA_DISPLAYABLE;
```

##### Members

`DisplayableTexture`

[out] The flag for displayable-texture support.

`SharedResourceCompatibilityTier`

[out] Uses [D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER](sharing-and-interoperability.md#cross-api-compatibility).

<!-- d3d12-review-context:begin:devices-capabilities:displayable-fields:1:authored:migration-efc90209bfa9074d-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**

> **Draft qualification:** The precise resource/heap flags and shapes governed by `DisplayableTexture`, and the scope of `SharedResourceCompatibilityTier` within this query, remain unresolved pending feature owner follow-up. This query is not a presentability guarantee.

<!-- d3d12-review-context:end:devices-capabilities:displayable-fields:1:authored:migration-efc90209bfa9074d-0 -->

<a id="d3d12_feature_data_protected_resource_session_support"></a>

#### D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT

Query: `D3D12_FEATURE_PROTECTED_RESOURCE_SESSION_SUPPORT` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT {
  UINT                                           NodeIndex;
  D3D12_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAGS Support;
} D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_SUPPORT;
```

##### Members

`NodeIndex`

[in] The index of the device node to query.

`Support`

[out] `Support` is an output mask of [D3D12_PROTECTED_RESOURCE_SESSION_SUPPORT_FLAGS](resources.md#d3d12-protected-resource-session-support-flags). `NONE` means that no operation on the selected node supports protected resources. `SUPPORTED` indicates support for graphics, compute and copy operations, subject to the [protected resource restrictions](resources.md#protected-resource-sessions). [Work graphs](work-graphs.md#work-graph-execution) cannot access protected content. [Video support](video.md#protected-video-support) is optional and queried separately for each operation.

Starting with WDDM 2.4, a driver must report protected resource support in both D3D11 and D3D12 and support [cross-API sharing of protected resources](sharing-and-interoperability.md#cross-api-compatibility), or support protected resources in neither API.

<a id="d3d12_feature_data_protected_resource_session_type_count"></a>

#### D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT

Query: `D3D12_FEATURE_PROTECTED_RESOURCE_SESSION_TYPE_COUNT` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT {
  UINT NodeIndex;
  UINT Count;
} D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPE_COUNT;
```

##### Members

`NodeIndex`

[in] The index of the device node to query.

`Count`

[out] The number of protected resource session types supported by the driver.

<a id="d3d12_feature_data_protected_resource_session_types"></a>

#### D3D12_FEATURE_DATA_PROTECTED_RESOURCE_SESSION_TYPES

Query: `D3D12_FEATURE_PROTECTED_RESOURCE_SESSION_TYPES` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

[in] The index of the device node to query.

`Count`

[in] The size of the *pTypes* array. This must match the count returned through the [D3D12_FEATURE_PROTECTED_RESOURCE_SESSION_TYPE_COUNT](#d3d12_feature_data_protected_resource_session_type_count) query.

`pTypes`

[out] An array that receives the supported protected-resource session types. The caller supplies storage for `Count` GUIDs.

<a id="d3d12_feature_data_command_queue_priority"></a>

#### D3D12_FEATURE_DATA_COMMAND_QUEUE_PRIORITY

Query: `D3D12_FEATURE_COMMAND_QUEUE_PRIORITY` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

[in] The type of the command list you're interested in.

`Priority`

[in] The priority level you're interested in.

`PriorityForTypeIsSupported`

[out] On return, contains true if the specified command list type supports the specified priority level; otherwise, false.

<a id="d3d12_feature_data_query_meta_command"></a>

#### D3D12_FEATURE_DATA_QUERY_META_COMMAND

Query: `D3D12_FEATURE_QUERY_META_COMMAND` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

`CommandId`

[in] The fixed GUID that identifies the [metacommand](meta-commands.md#meta-commands) to query about.

`NodeMask`

[in] For single GPU operation, this is zero. If there are multiple GPU nodes, a bit is set to identify a node (the device's physical adapter). Each bit in the mask corresponds to a single node. Only 1 bit must be set. Refer to [adapter identity and linked nodes](#identity).

`pQueryInputData`

[in] A pointer to a buffer containing the query input data. Allocate *QueryInputDataSizeInBytes* bytes.

`QueryInputDataSizeInBytes`

[in] The size of the buffer pointed to by *pQueryInputData*, in bytes.

`pQueryOutputData`

[in] A caller-provided pointer to the buffer that receives the query output data.

`QueryOutputDataSizeInBytes`

[in] The size of the buffer pointed to by *pQueryOutputData*, in bytes.

<a id="d3d12_feature_data_barrier_layout"></a>

#### D3D12_FEATURE_DATA_BARRIER_LAYOUT

Query: `D3D12_FEATURE_BARRIER_LAYOUT` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_BARRIER_LAYOUT
{
    D3D12_COMMAND_LIST_TYPE CommandListType;
    D3D12_BARRIER_LAYOUT Layout;
    BOOL Supported;
} D3D12_FEATURE_DATA_BARRIER_LAYOUT;
```

##### Members

`CommandListType`

[in] The command list type to query.

`Layout`

[in] The [barrier layout](synchronization.md#barrier-layout) to query.

`Supported`

[out] Whether the command list type and layout combination is supported.

<a id="fence-barrier-availability"></a>

#### D3D12_FENCE_BARRIERS_TIER

```cpp
typedef enum D3D12_FENCE_BARRIERS_TIER
{
    D3D12_FENCE_BARRIERS_TIER_NOT_SUPPORTED = 0,
    D3D12_FENCE_BARRIERS_TIER_1 = 1,
    D3D12_FENCE_BARRIERS_TIER_2 = 2,
} D3D12_FENCE_BARRIERS_TIER;
```

Both tiers require driver support for fence barriers and device support for [enhanced barriers](#d3d12_feature_data_d3d12_options12) and 64-bit atomic operations. The device must be able to write 64-bit fence values atomically to avoid torn values.

##### Constants

| Constant | Description |
| --- | --- |
| `D3D12_FENCE_BARRIERS_TIER_NOT_SUPPORTED` | No support for fence barriers. |
| `D3D12_FENCE_BARRIERS_TIER_1` | The selected node and command list type support [`SignalBarrier`](synchronization.md#signal-barrier) and [`WaitBarrier`](synchronization.md#wait-barrier). |
| `D3D12_FENCE_BARRIERS_TIER_2` | Tier 2 includes Tier 1 support. It requires [native GPU fences](execution.md#native-fence-callbacks) and [hardware scheduling extended log support](execution.md#ddi-extended-log-support) for the selected node and command list type. If the driver reports Tier 2 without that log support, the runtime reports Tier 1 instead. |

<a id="d3d12-fence-barriers-support-flags"></a>

#### D3D12_FENCE_BARRIERS_SUPPORT_FLAGS

```cpp
typedef enum D3D12_FENCE_BARRIERS_SUPPORT_FLAGS
{
    D3D12_FENCE_BARRIERS_SUPPORT_FLAG_NONE = 0x0,
    D3D12_FENCE_BARRIERS_SUPPORT_FLAG_SHARED_FENCES = 0x1,
} D3D12_FENCE_BARRIERS_SUPPORT_FLAGS;
```

##### Constants

| Constant | Description |
| --- | --- |
| `D3D12_FENCE_BARRIERS_SUPPORT_FLAG_NONE` | The device does not support creating shared fences for fence barriers. |
| `D3D12_FENCE_BARRIERS_SUPPORT_FLAG_SHARED_FENCES` | The device supports creating [shared fences for fence barriers](execution.md#fence-observation-requirements). This requires [native GPU fences](execution.md#native-fence-callbacks) and fence barrier support on at least one node and command list type. |

<a id="d3d12-feature-data-fence-barriers"></a>

#### D3D12_FEATURE_DATA_FENCE_BARRIERS

Query: `D3D12_FEATURE_FENCE_BARRIERS` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_FENCE_BARRIERS
{
    UINT NodeIndex;
    D3D12_COMMAND_LIST_TYPE CommandListType;
    D3D12_FENCE_BARRIERS_TIER FenceBarriersTier;
    D3D12_FENCE_BARRIERS_SUPPORT_FLAGS SupportFlags;
} D3D12_FEATURE_DATA_FENCE_BARRIERS;
```

##### Members

| Member | Description |
| --- | --- |
| `NodeIndex` | [in] The index of the device node to query. `NodeIndex` must be less than [`GetNodeCount()`](#id3d12device-getnodecount). Otherwise, `CheckFeatureSupport` returns `E_INVALIDARG`. |
| [`CommandListType`](execution.md#command-list-types) | [in, out] Initialize to the command list type to query. `CheckFeatureSupport` returns `E_INVALIDARG` for `D3D12_COMMAND_LIST_TYPE_NONE` or a value outside the range from `D3D12_COMMAND_LIST_TYPE_DIRECT` through `D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE`. |
| [`FenceBarriersTier`](#fence-barrier-availability) | [out] The fence barrier support tier for the selected node and command list type. |
| [`SupportFlags`](#d3d12-fence-barriers-support-flags) | [out] The device’s fence barrier support flags. The runtime reports the same flags for every valid node and command list type, even when `FenceBarriersTier` is `D3D12_FENCE_BARRIERS_TIER_NOT_SUPPORTED` for the selected pair. |

<a id="d3d12_feature_data_application_specific_driver_state"></a>

#### D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE

Query: `D3D12_FEATURE_APPLICATION_SPECIFIC_DRIVER_STATE` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE
{
    BOOL Supported;
} D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE;
```

##### Members

`Supported`

[out] Reports [application-specific driver state support](#application-specific-driver-state) on this device.

<a id="d3d12_feature_data_bytecode_bypass_hash_supported"></a>

#### D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED

Query: `D3D12_FEATURE_BYTECODE_BYPASS_HASH_SUPPORTED` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED
{
    BOOL Supported;
} D3D12_FEATURE_DATA_BYTECODE_BYPASS_HASH_SUPPORTED;
```

##### Members

`Supported`

[out] Reports support for [bytecode bypass hashes](https://github.com/microsoft/hlsl-specs/blob/main/proposals/infra/INF-0004-validator-hashing.md#d3d-runtime-behavior).

<a id="d3d12_feature_data_shader_cache"></a>

#### D3D12_FEATURE_DATA_SHADER_CACHE

Query: `D3D12_FEATURE_SHADER_CACHE` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

##### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_SHADER_CACHE {
  D3D12_SHADER_CACHE_SUPPORT_FLAGS SupportFlags;
} D3D12_FEATURE_DATA_SHADER_CACHE;
```

##### Members

`SupportFlags`

[out] See [D3D12_SHADER_CACHE_SUPPORT_FLAGS](shader-delivery-and-caching.md#d3d12-shader-cache-support-flags).

Indicates the level of caching supported.

<a id="d3d12_feature_data_shadercache_abi_support"></a>

#### D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT

Query: `D3D12_FEATURE_SHADER_CACHE_ABI_SUPPORT` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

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

##### Members

`szAdapterFamily`

[out] The IHV defined adapter family that this adapter belongs to.

`MinimumABISupportVersion`

[out] The lowest compiler ABI version supported by the driver.

`MinimumABISupportVersion` through `MaximumABISupportVersion` is an inclusive supported ABI range.

`MaximumABISupportVersion`

[out] The highest compiler ABI version supported by the driver.

`CompilerVersion`

[out] The Compiler Version of the compiler used by the driver.

`CompilerVersion` and `ApplicationProfileVersion` use [D3D12_VERSION_NUMBER](state-object-databases-and-identity.md#d3d12_version_number), whose `Version` member and four `VersionParts` elements are alternative representations of the same 64-bit value.

`ApplicationProfileVersion`

[out] The version of the compiler profile that targets this application.

##### Remarks

If the driver does not support shader caching feature version `D3D12DDI_FEATURE_VERSION_SHADERCACHE_0114_0` or later, `ID3D12Device::CheckFeatureSupport` returns `E_FAIL` for an otherwise valid `D3D12_FEATURE_SHADER_CACHE_ABI_SUPPORT` query.

See [compiler and driver version domains](offline-compilation.md#version-domains).

<a id="d3d12_feature_data_variable_groupshared_limits"></a>

#### D3D12_FEATURE_DATA_VARIABLE_GROUPSHARED_LIMITS

Query: `D3D12_FEATURE_VARIABLE_GROUPSHARED_LIMITS` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_FEATURE_DATA_VARIABLE_GROUPSHARED_LIMITS
{
    UINT MaxGroupSharedMemoryPerGroupCS;
    UINT MaxGroupSharedMemoryPerGroupAS;
    UINT MaxGroupSharedMemoryPerGroupMS;
} D3D12_FEATURE_DATA_VARIABLE_GROUPSHARED_LIMITS;
```

##### Members

`MaxGroupSharedMemoryPerGroupCS`

[out] Maximum `groupshared` memory in bytes per [compute shader thread group](compute.md#thread-group-shared-memory). The value is a multiple of four and is at least 32,768 bytes (`D3D12_CS_TGSM_BYTES_MINIMUM_SUPPORT`).

`MaxGroupSharedMemoryPerGroupAS`

[out] Maximum `groupshared` memory in bytes per [amplification shader thread group](amplification-and-mesh-shaders.md#amplification-interface). The value is a multiple of four and is at least 32,768 bytes (`D3D12_AS_TGSM_BYTES_MINIMUM_SUPPORT`).

`MaxGroupSharedMemoryPerGroupMS`

[out] Maximum `groupshared` memory in bytes per [mesh shader thread group](amplification-and-mesh-shaders.md#mesh-interface). The value is a multiple of four and is at least 28,672 bytes (`D3D12_MS_TGSM_BYTES_MINIMUM_SUPPORT`).

##### Remarks

The runtime reports all three limits even on devices without [mesh shader support](amplification-and-mesh-shaders.md#availability). Pipeline creation fails if a shader’s static allocation exceeds the limit for its stage. For SM6.10 shaders, the runtime checks the actual byte count in `PSVRuntimeInfo4::NumBytesGroupSharedMemory`, not the [declared limit](dxil.md#groupshared-limit).

If the driver interface lacks this query or the driver query fails, the runtime uses the minimum for each stage. For each value the driver reports, the runtime first raises it to the stage minimum if necessary, then rounds it down to a multiple of four bytes.

<a id="d3d12_feature_data_linear_algebra_support"></a>

#### D3D12_FEATURE_DATA_LINEAR_ALGEBRA_SUPPORT

Query: `D3D12_FEATURE_LINEAR_ALGEBRA_SUPPORT` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef enum D3D12_LINEAR_ALGEBRA_TIER
{
    D3D12_LINEAR_ALGEBRA_TIER_NOT_SUPPORTED = 0,
    D3D12_LINEAR_ALGEBRA_TIER_1_0 = 0x10
} D3D12_LINEAR_ALGEBRA_TIER;

typedef struct D3D12_FEATURE_DATA_LINEAR_ALGEBRA_SUPPORT
{
    D3D12_LINEAR_ALGEBRA_TIER LinearAlgebraTier;
} D3D12_FEATURE_DATA_LINEAR_ALGEBRA_SUPPORT;
```

##### Members

| Member | Description |
| --- | --- |
| `LinearAlgebraTier` | [out] `D3D12_LINEAR_ALGEBRA_TIER_NOT_SUPPORTED` indicates no linear algebra support. `D3D12_LINEAR_ALGEBRA_TIER_1_0` indicates tier 1.0. Use the [operation query](#d3d12_feature_data_linear_algebra_matrix_operation_support) to check a configuration or [enumerate configurations](#d3d12_feature_data_linear_algebra_operation_enumeration) to discover supported types and shapes. See [matrix layout conversion](resource-operations.md#matrix-layout-conversion) for how the tier affects destination sizing and conversion. |

##### Tier 1 matrix-matrix multiplication

The requirements below apply to wave-scope multiplication. Thread group multiplication is optional at tier 1. If it is supported, the same type and native dimension requirements apply.

A          |  B         | Acc.  | Native   |
------------|------------|---------|----------|
  UInt8     |  UInt8     |  SInt32 | Required |
  SInt8     |  SInt8     |  SInt32 | Required |
  Fp16      |  Fp16      |  Fp16   | Optional |

Tier 1 requires support for all three rows. Native execution is optional for Fp16. It is valid for drivers to use higher internal precision for Fp16 multiplication and then convert final results to Fp16. Drivers may expose mixed-signedness A/B combinations through the [operation query](#d3d12_feature_data_linear_algebra_matrix_operation_support) and [enumeration](#matrix-entries).

Every dimension of a reported native tile shape must be a power of two. For a supported wave-scope or thread group scope data type, there must be at least one reported shape whose *largest* component is less than or equal to 16 for types that are 16-bit or larger, or whose largest component is at most 256 bits (32 elements for 8-bit types) for types that are smaller than 16-bit. This ensures that 16x16x16 will always be a valid tile shape for 16-bit types, and 32x32x32 for 8-bit types.

Applications that want to use smaller shapes will need to query them on a case-by-case basis. Hardware that wants to expose larger tile sizes must do so alongside a size that meets this requirement.

##### Tier 1 vector-matrix multiplication

Vector    | Matrix   | Result | Native inputs | Native outputs |
----------|----------|--------|---------------|----------------|
SInt8     | SInt8    | SInt32 | Required      | Required       |
UInt8     | UInt8    | SInt32 | Required      | Required       |
Fp16      | Fp16     | Fp16   | Required      | Optional       |
Fp8_E4M3  | Fp8_E4M3 | Fp16   | Optional      | Optional       |
Fp8_E5M2  | Fp8_E5M2 | Fp16   | Optional      | Optional       |

The implementation must accept every row. `Required` means the corresponding inputs or outputs must be native. `Optional` allows emulation, including the multiply itself. The [operation query](#d3d12_linear_algebra_multiplication_support_flags) reports the emulation strategy via `EMULATED_INPUTS` and `EMULATED_OUTPUTS`.

Integer signedness is not required to match between the vector type and the matrix type. Every row in the table happens to list matched-signedness combinations because mixed-signedness support is not part of the Tier 1 contract, but a driver may expose any mixed-signedness combination as an additional capability through the granular and enumeration queries.

Bias types matching the result type must be supported, as well as `NONE` (no bias). Both emulation of the conversion to FP8 and emulation of FP8-to-FP16 multiplication are allowed. Transposing loads and stores are not required for any format. There is no Tier 1 requirement on thread-scope vector-matrix multiplication dimensions.

##### Tier 1 outer product and accumulation store

Tier 1 requires no specific formats for outer products or accumulation stores. Accumulation store requires atomic addition to memory, either for vectors or matrices. Optional formats for accumulation stores are FP16 and FP32.

<a id="d3d12_feature_data_linear_algebra_matrix_operation_support"></a>

#### D3D12_FEATURE_DATA_LINEAR_ALGEBRA_MATRIX_OPERATION_SUPPORT

Query: `D3D12_FEATURE_LINEAR_ALGEBRA_MATRIX_OPERATION_SUPPORT` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef enum D3D12_LINEAR_ALGEBRA_DATATYPE
{
    D3D12_LINEAR_ALGEBRA_DATATYPE_NONE = 0,
    D3D12_LINEAR_ALGEBRA_DATATYPE_SINT16 = 2,
    D3D12_LINEAR_ALGEBRA_DATATYPE_UINT16 = 3,
    D3D12_LINEAR_ALGEBRA_DATATYPE_SINT32 = 4,
    D3D12_LINEAR_ALGEBRA_DATATYPE_UINT32 = 5,
    D3D12_LINEAR_ALGEBRA_DATATYPE_FLOAT16 = 7,
    D3D12_LINEAR_ALGEBRA_DATATYPE_FLOAT32 = 8,
    D3D12_LINEAR_ALGEBRA_DATATYPE_SINT8 = 18,
    D3D12_LINEAR_ALGEBRA_DATATYPE_UINT8 = 19,
    D3D12_LINEAR_ALGEBRA_DATATYPE_FLOAT8_E4M3FN = 20,
    D3D12_LINEAR_ALGEBRA_DATATYPE_FLOAT8_E5M2 = 21,
    D3D12_LINEAR_ALGEBRA_DATATYPE_BFLOAT16 = 22
} D3D12_LINEAR_ALGEBRA_DATATYPE;

typedef enum D3D12_LINEAR_ALGEBRA_OPERATION_TYPE
{
    D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_MATRIX_CONSTRUCTION = 0,
    D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_WAVE_MATRIX_MULTIPLY = ( D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_MATRIX_CONSTRUCTION + 1 ),
    D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_THREADGROUP_MATRIX_MULTIPLY = ( D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_WAVE_MATRIX_MULTIPLY + 1 ),
    D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_THREAD_VECTOR_MATRIX_MULTIPLY = ( D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_THREADGROUP_MATRIX_MULTIPLY + 1 ),
    D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_THREAD_OUTER_PRODUCT = ( D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_THREAD_VECTOR_MATRIX_MULTIPLY + 1 ),
    D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_ATOMIC_ACCUMULATE_STORE = ( D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_THREAD_OUTER_PRODUCT + 1 )
} D3D12_LINEAR_ALGEBRA_OPERATION_TYPE;

typedef enum D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAGS
{
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_NONE = 0,
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_SUPPORTED = 1,
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_EMULATED_INPUTS = 2,
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_EMULATED_OUTPUTS = 4,
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_TRANSPOSE = 8
} D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAGS;
```

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_SHAPE
{
    UINT M;
    UINT K;
    UINT N;
} D3D12_LINEAR_ALGEBRA_MATRIX_SHAPE;

typedef D3D12_LINEAR_ALGEBRA_MATRIX_SHAPE D3D12_LINEAR_ALGEBRA_MATRIX_MULTIPLY_SHAPE;
typedef enum D3D12_LINEAR_ALGEBRA_MATRIX_USE
{
    D3D12_LINEAR_ALGEBRA_MATRIX_USE_A = 0,
    D3D12_LINEAR_ALGEBRA_MATRIX_USE_B = 1,
    D3D12_LINEAR_ALGEBRA_MATRIX_USE_ACCUMULATOR = 2
} D3D12_LINEAR_ALGEBRA_MATRIX_USE;

typedef enum D3D12_LINEAR_ALGEBRA_MATRIX_SCOPE
{
    D3D12_LINEAR_ALGEBRA_MATRIX_SCOPE_THREAD = 0,
    D3D12_LINEAR_ALGEBRA_MATRIX_SCOPE_WAVE = 1,
    D3D12_LINEAR_ALGEBRA_MATRIX_SCOPE_THREADGROUP = 2
} D3D12_LINEAR_ALGEBRA_MATRIX_SCOPE;

typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_SHAPE
{
    UINT M;
    UINT N;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_SHAPE;
```

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_SUPPORT
{
    D3D12_LINEAR_ALGEBRA_DATATYPE ComponentType;
    D3D12_LINEAR_ALGEBRA_MATRIX_USE Use;
    D3D12_LINEAR_ALGEBRA_MATRIX_SCOPE Scope;
    UINT WaveSize;
    UINT ThreadGroupSize;
    D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_SHAPE Shape;
    BOOL Supported;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_SUPPORT;

typedef struct D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_INPUTS
{
    UINT WaveSize;
    D3D12_LINEAR_ALGEBRA_DATATYPE MatrixAComponentType;
    D3D12_LINEAR_ALGEBRA_DATATYPE MatrixBComponentType;
    D3D12_LINEAR_ALGEBRA_DATATYPE AccumulatorComponentType;
} D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_INPUTS;

typedef struct D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_SUPPORT
{
    D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_INPUTS Inputs;
    D3D12_LINEAR_ALGEBRA_MATRIX_SHAPE Shape;
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAGS SupportFlags;
} D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_SUPPORT;

typedef struct D3D12_LINEAR_ALGEBRA_THREADGROUP_MATRIX_MULTIPLY_SUPPORT
{
    D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_INPUTS WaveInputs;
    D3D12_LINEAR_ALGEBRA_MATRIX_SHAPE Shape;
    UINT ThreadGroupSize;
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAGS SupportFlags;
} D3D12_LINEAR_ALGEBRA_THREADGROUP_MATRIX_MULTIPLY_SUPPORT;

typedef struct D3D12_LINEAR_ALGEBRA_THREAD_VECTOR_MATRIX_MULTIPLY_SUPPORT
{
    D3D12_LINEAR_ALGEBRA_DATATYPE VectorInputType;
    D3D12_LINEAR_ALGEBRA_DATATYPE MatrixInputType;
    D3D12_LINEAR_ALGEBRA_DATATYPE BiasInputType;
    D3D12_LINEAR_ALGEBRA_DATATYPE VectorResultType;
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAGS SupportFlags;
} D3D12_LINEAR_ALGEBRA_THREAD_VECTOR_MATRIX_MULTIPLY_SUPPORT;

typedef struct D3D12_LINEAR_ALGEBRA_THREAD_OUTER_PRODUCT_SUPPORT
{
    D3D12_LINEAR_ALGEBRA_DATATYPE InputComponentType;
    D3D12_LINEAR_ALGEBRA_DATATYPE ResultComponentType;
    BOOL Supported;
} D3D12_LINEAR_ALGEBRA_THREAD_OUTER_PRODUCT_SUPPORT;

typedef struct D3D12_LINEAR_ALGEBRA_ATOMIC_ACCUMULATE_STORE_SUPPORT
{
    D3D12_LINEAR_ALGEBRA_DATATYPE ComponentType;
    BOOL RWByteAddressBufferSupported;
    BOOL GroupSharedSupported;
} D3D12_LINEAR_ALGEBRA_ATOMIC_ACCUMULATE_STORE_SUPPORT;
```

```cpp
typedef struct D3D12_FEATURE_DATA_LINEAR_ALGEBRA_MATRIX_OPERATION_SUPPORT
{
    D3D12_LINEAR_ALGEBRA_OPERATION_TYPE OperationType;
    union
    {
        D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_SUPPORT MatrixConstruction;
        D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_SUPPORT WaveMatrixMultiply;
        D3D12_LINEAR_ALGEBRA_THREADGROUP_MATRIX_MULTIPLY_SUPPORT ThreadGroupMatrixMultiply;
        D3D12_LINEAR_ALGEBRA_THREAD_VECTOR_MATRIX_MULTIPLY_SUPPORT ThreadVectorMatrixMultiply;
        D3D12_LINEAR_ALGEBRA_THREAD_OUTER_PRODUCT_SUPPORT ThreadOuterProductSupport;
        D3D12_LINEAR_ALGEBRA_ATOMIC_ACCUMULATE_STORE_SUPPORT AccumulateStore;
    };
} D3D12_FEATURE_DATA_LINEAR_ALGEBRA_MATRIX_OPERATION_SUPPORT;
```

##### Members

| Member | Description |
| --- | --- |
| `OperationType` | [in] Selects the [active union member](#matrix-operation-types). The method returns `E_INVALIDARG` for an unknown operation type. |
| `MatrixConstruction` | [in] `ComponentType`, `Use`, `Scope`, `WaveSize`, `ThreadGroupSize` and `Shape` describe one matrix. [out] `Supported` indicates whether the device can construct it. |
| `WaveMatrixMultiply` | [in] `Inputs` specifies `WaveSize`, `MatrixAComponentType`, `MatrixBComponentType` and `AccumulatorComponentType`. `Shape` specifies the product dimensions. [out] `SupportFlags` describes the product. |
| `ThreadGroupMatrixMultiply` | [in] `WaveInputs` and `Shape` have the same meanings as for `WaveMatrixMultiply`. `ThreadGroupSize` is the number of threads performing the product. [out] `SupportFlags` applies to that group size. |
| `ThreadVectorMatrixMultiply` | [in] `VectorInputType` specifies the input interpretation, independently of `MatrixInputType`. `BiasInputType` specifies the bias type or `D3D12_LINEAR_ALGEBRA_DATATYPE_NONE` for no bias. `VectorResultType` specifies the result type. [out] `SupportFlags` describes that combination. |
| `ThreadOuterProductSupport` | [in] `InputComponentType` applies to both vectors. `ResultComponentType` specifies the result component type. [out] `Supported` indicates support for this pair. The device must support atomic accumulation stores for each supported outer product result format. `AccumulateStore` reports support for each destination separately. |
| `AccumulateStore` | [in] `ComponentType` specifies the matrix or vector component type. [out] `RWByteAddressBufferSupported` and `GroupSharedSupported` report atomic addition to a raw UAV and to groupshared storage independently. |

For a recognized but unsupported configuration, the method returns `S_OK` with `FALSE` for the applicable Boolean results or `D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_NONE` for `SupportFlags`. This also applies when the device has no linear algebra support. If the runtime forwards the query to the driver and the driver query fails, the method returns the driver’s failure code.

<a id="matrix-operation-types"></a>

##### Operation types and entry arrays

| `D3D12_LINEAR_ALGEBRA_OPERATION_TYPE` | Operation query member | Enumeration member |
| --- | --- | --- |
| `D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_MATRIX_CONSTRUCTION` | `MatrixConstruction` | `MatrixConstruction` |
| `D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_WAVE_MATRIX_MULTIPLY` | `WaveMatrixMultiply` | `WaveMatrixMultiply` |
| `D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_THREADGROUP_MATRIX_MULTIPLY` | `ThreadGroupMatrixMultiply` | `ThreadGroupMatrixMultiply` |
| `D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_THREAD_VECTOR_MATRIX_MULTIPLY` | `ThreadVectorMatrixMultiply` | `ThreadVectorMatrixMultiply` |
| `D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_THREAD_OUTER_PRODUCT` | `ThreadOuterProductSupport` | `ThreadOuterProduct` |
| `D3D12_LINEAR_ALGEBRA_OPERATION_TYPE_ATOMIC_ACCUMULATE_STORE` | `AccumulateStore` | `AccumulateStore` |

For multiplication, `M` is the row count of A, `K` is the column count of A and row count of B, and `N` is the column count of B. For construction, `M` and `N` are the row and column counts of the individual matrix. A supported product requires construction of A (`M` × `K`), B (`K` × `N`) and the accumulator (`M` × `N`) with the corresponding use, type and scope.

Construction support includes loading and storing the matrix in buffers and groupshared memory, querying its length and coordinates, reading and setting elements, and splatting a value. A cast is supported when both the source construction and the destination construction are supported, including the destination component type and use. See [linear algebra operations](dxil.md#linear-algebra-operations).

`WaveSize` must be zero for any wave size or a power of two in the device’s wave size range. Wave construction requires `ThreadGroupSize` zero. Thread group construction uses the group’s thread count. Thread scope, a nonzero group size at wave scope or a zero construction dimension yields `Supported` equal to `FALSE`. A thread group multiply size outside 1 through 1024 yields no support flags.

<a id="d3d12_linear_algebra_multiplication_support_flags"></a>

##### D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAGS

`D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_SUPPORTED` indicates that the driver accepts the product. Without either emulation bit, the driver accelerates both inputs and outputs natively. `D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_EMULATED_OUTPUTS` permits a different internal accumulation precision followed by conversion to the result type. See [arithmetic support and precision](dxil.md#linear-algebra-arithmetic).

For a thread vector-matrix product, `D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_TRANSPOSE` permits transposed matrix loads. `D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAG_EMULATED_INPUTS` indicates input emulation. In that case the driver may multiply at higher precision than the matrix component type.

<a id="d3d12_feature_data_linear_algebra_operation_enumeration"></a>

#### D3D12_FEATURE_DATA_LINEAR_ALGEBRA_OPERATION_ENUMERATION

Query: `D3D12_FEATURE_LINEAR_ALGEBRA_OPERATION_ENUMERATION` with [`ID3D12Device::CheckFeatureSupport`](#id3d12device-checkfeaturesupport).

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_ENUMERATION_ENTRY
{
    D3D12_LINEAR_ALGEBRA_DATATYPE ComponentType;
    D3D12_LINEAR_ALGEBRA_MATRIX_USE Use;
    D3D12_LINEAR_ALGEBRA_MATRIX_SCOPE Scope;
    UINT MinWaveSize;
    UINT MaxWaveSize;
    UINT MinThreadGroupSize;
    UINT MaxThreadGroupSize;
    D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_SHAPE Shape;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_ENUMERATION_ENTRY;

typedef struct D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_ENUMERATION_ENTRY
{
    UINT MinWaveSize;
    UINT MaxWaveSize;
    D3D12_LINEAR_ALGEBRA_DATATYPE MatrixAComponentType;
    D3D12_LINEAR_ALGEBRA_DATATYPE MatrixBComponentType;
    D3D12_LINEAR_ALGEBRA_DATATYPE AccumulatorComponentType;
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAGS SupportFlags;
    D3D12_LINEAR_ALGEBRA_MATRIX_SHAPE Shape;
} D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_ENUMERATION_ENTRY;

typedef struct D3D12_LINEAR_ALGEBRA_THREADGROUP_MATRIX_MULTIPLY_ENUMERATION_ENTRY
{
    UINT MinWaveSize;
    UINT MaxWaveSize;
    D3D12_LINEAR_ALGEBRA_DATATYPE MatrixAComponentType;
    D3D12_LINEAR_ALGEBRA_DATATYPE MatrixBComponentType;
    D3D12_LINEAR_ALGEBRA_DATATYPE AccumulatorComponentType;
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAGS SupportFlags;
    D3D12_LINEAR_ALGEBRA_MATRIX_SHAPE Shape;
    UINT MinThreadGroupSize;
    UINT MaxThreadGroupSize;
    UINT PreferredThreadGroupSize;
} D3D12_LINEAR_ALGEBRA_THREADGROUP_MATRIX_MULTIPLY_ENUMERATION_ENTRY;

typedef struct D3D12_LINEAR_ALGEBRA_THREAD_VECTOR_MATRIX_MULTIPLY_ENUMERATION_ENTRY
{
    D3D12_LINEAR_ALGEBRA_DATATYPE VectorInputType;
    D3D12_LINEAR_ALGEBRA_DATATYPE MatrixInputType;
    D3D12_LINEAR_ALGEBRA_DATATYPE BiasInputType;
    D3D12_LINEAR_ALGEBRA_DATATYPE VectorResultType;
    D3D12_LINEAR_ALGEBRA_MULTIPLICATION_SUPPORT_FLAGS SupportFlags;
} D3D12_LINEAR_ALGEBRA_THREAD_VECTOR_MATRIX_MULTIPLY_ENUMERATION_ENTRY;

typedef struct D3D12_LINEAR_ALGEBRA_THREAD_OUTER_PRODUCT_ENUMERATION_ENTRY
{
    D3D12_LINEAR_ALGEBRA_DATATYPE InputComponentType;
    D3D12_LINEAR_ALGEBRA_DATATYPE ResultComponentType;
} D3D12_LINEAR_ALGEBRA_THREAD_OUTER_PRODUCT_ENUMERATION_ENTRY;

typedef struct D3D12_LINEAR_ALGEBRA_ATOMIC_ACCUMULATE_STORE_ENUMERATION_ENTRY
{
    D3D12_LINEAR_ALGEBRA_DATATYPE ComponentType;
    BOOL RWByteAddressBufferSupported;
    BOOL GroupSharedSupported;
} D3D12_LINEAR_ALGEBRA_ATOMIC_ACCUMULATE_STORE_ENUMERATION_ENTRY;
```

```cpp
typedef struct D3D12_FEATURE_DATA_LINEAR_ALGEBRA_OPERATION_ENUMERATION
{
    D3D12_LINEAR_ALGEBRA_OPERATION_TYPE OperationType;
    UINT NumEntries;
    union
    {
        D3D12_LINEAR_ALGEBRA_MATRIX_CONSTRUCTION_ENUMERATION_ENTRY *MatrixConstruction;
        D3D12_LINEAR_ALGEBRA_WAVE_MATRIX_MULTIPLY_ENUMERATION_ENTRY *WaveMatrixMultiply;
        D3D12_LINEAR_ALGEBRA_THREADGROUP_MATRIX_MULTIPLY_ENUMERATION_ENTRY *ThreadGroupMatrixMultiply;
        D3D12_LINEAR_ALGEBRA_THREAD_VECTOR_MATRIX_MULTIPLY_ENUMERATION_ENTRY *ThreadVectorMatrixMultiply;
        D3D12_LINEAR_ALGEBRA_THREAD_OUTER_PRODUCT_ENUMERATION_ENTRY *ThreadOuterProduct;
        D3D12_LINEAR_ALGEBRA_ATOMIC_ACCUMULATE_STORE_ENUMERATION_ENTRY *AccumulateStore;
    };
} D3D12_FEATURE_DATA_LINEAR_ALGEBRA_OPERATION_ENUMERATION;
```

##### Members

| Member | Description |
| --- | --- |
| `OperationType` | [in] Selects the [entry array](#matrix-operation-types) to fill. |
| `NumEntries` | [in, out] On input, capacity in entries. On success, the full number available, even if the array is too small. Each entry describes one configuration, including any emulation flags. |

The selected pointer is an input. It points to caller-provided output storage. To obtain the count, pass a null pointer and zero capacity. Either a null pointer or zero capacity suppresses writes. Otherwise the runtime copies the smaller of the capacity and the available count, starting at the first entry. The method returns `S_OK` even for a truncated array or an empty list.

If enumeration is unavailable on the device, the method returns `DXGI_ERROR_UNSUPPORTED`. Otherwise the method returns `E_INVALIDARG` for an unknown operation type.

<a id="matrix-entries"></a>

##### Interpreting enumeration entries

The type, use and scope fields have the meanings defined by the [operation query](#d3d12_feature_data_linear_algebra_matrix_operation_support). A construction or outer product entry indicates support by its presence. The multiplication entries give `SupportFlags`. An accumulation entry reports both destinations separately.

Each `Shape` describes one native tile. A requested shape matches when each dimension is a positive integer multiple of the corresponding dimension of the same tile. Different dimensions may use different multiples. A driver that supports several tilings reports separate entries. All applicable fields must match one entry.

`MinWaveSize` through `MaxWaveSize` includes every power of two in that interval within the device’s wave size range. A query with `WaveSize` zero matches any such range. Separate entries describe disjoint ranges.

For a positive `MinThreadGroupSize`, the entry covers each multiple of that minimum through `MaxThreadGroupSize`, inclusive. For example, ranges [32, 64] and [128, 256] admit 32, 64, 128 and 256 threads but not 96. Wave construction sets both bounds to zero. `PreferredThreadGroupSize` estimates the most efficient size in the entry or is zero when the driver has no preference.

<a id="application-specific-driver-state"></a>

## Application-specific driver state

Application-specific driver state captures driver application detection workarounds in an opaque adapter/driver-specific blob for replay tools.

The driver should consider identity supplied through [`ID3D12ApplicationIdentity::SetApplicationIdentity`](state-object-databases-and-identity.md#id3d12applicationidentity-setapplicationidentity) when identifying the application. Capture and replay tools should use the application-specific driver state API to capture and reapply that identity or the settings derived from it, overriding application detection at replay time.

[`D3D12_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE`](#d3d12_feature_data_application_specific_driver_state)
reports support for the application-specific driver state operations.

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

`ppBlob`

The required CPU output for a reference-counted blob. On a
supported driver the runtime obtains its byte size, allocates the blob and
asks the driver to fill it. Zero bytes returns `S_OK` with a null blob.

#### Return values

Returns `E_FAIL` when unsupported, `E_INVALIDARG` for a null output pointer
on the supported path, or the applicable allocation/driver failure.
Success transfers the blob reference, or the defined zero-size null result;
callers release a returned blob through normal COM ownership.

<a id="capability-and-blob-representation"></a>

### Blob representation

The outputted blob will be a ```D3D12_SERIALIZED_DATA_DRIVER_MATCHING_IDENTIFIER``` header followed by a driver-specific opaque blob of bytes that represents its internal application specific state. Both the header and the opaque blob are generated by the driver.

Please see [serialized data driver matching identifiers](acceleration-structures.md#d3d12_serialized_data_driver_matching_identifier).

The size and layout of the opaque blob is determined by the driver.

This allows an application to call ```ID3D12Device5::CheckDriverMatchingIdentifier()``` to validate that a blob previously retrieved via ```GetApplicationSpecificDriverState()``` is compatible with the current device/driver. This can be used to determine if the driver ignored the set application specific driver state blob due to incompatibility issues.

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

<a id="id3d12devicetools1-getapplicationspecificdriverblobstatus"></a>

### ID3D12DeviceTools1::GetApplicationSpecificDriverBlobStatus

#### Declaration

```cpp
D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS GetApplicationSpecificDriverBlobStatus();
```

#### Behavior

```GetApplicationSpecificDriverBlobStatus()``` is used to inquire whether a driver is using set application specific driver state or not. `D3D12_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS` provides information about whether the device is using application specific driver blob passed in `SetApplicationSpecificDriverState()`. However, it's important to note that this enum does not indicate anything about whether `GetApplicationSpecificDriverState()` can be called or not.

#### Return values

Reports `UNKNOWN`, `USED`, `IGNORED` or `NOT_SPECIFIED` (values 1 through 4).
Unsupported reporting yields `UNKNOWN`.

<a id="capture-replay-address-control"></a>

## Capture/replay GPU-address configuration

Capture/replay tools use these controls to place buffers and heaps, not arbitrary
texture allocations, at the GPU virtual addresses recorded during capture.
[`D3D12_FEATURE_DATA_D3D12_OPTIONS20::RecreateAtTier`](#d3d12_feature_data_d3d12_options20)
reports support. The application must reserve ranges at device creation time, and then assign a range to an allocation as a separate operation. When a creation
carries a requested address, the driver must honor a valid requested address or
fail recoverably. It must not silently choose another address or fault the GPU.

Capture and replay may take place in different processes. [`ID3D12PageableTools::GetAllocation`](resources.md#api-id3d12pageabletools-getallocation) retrieves the recorded allocation range. Placed buffers must preserve their [heap address and heap offset](resources.md#recreate-at-placement) during replay.

Query `ID3D12DeviceTools` from the replay device. Obtain `ID3D12Tools1` from the parent device factory through [`GetConfigurationInterface`](#id3d12devicefactory-getconfigurationinterface) with `CLSID_D3D12Tools`.

<a id="d3d12-recreate-at-tier"></a>

### D3D12_RECREATE_AT_TIER

```cpp
typedef enum D3D12_RECREATE_AT_TIER
{
    D3D12_RECREATE_AT_TIER_NOT_SUPPORTED = 0,
    D3D12_RECREATE_AT_TIER_1 = 1,
} D3D12_RECREATE_AT_TIER;
```

`D3D12_RECREATE_AT_TIER_NOT_SUPPORTED` reports that fixed-address recreation is unsupported. `D3D12_RECREATE_AT_TIER_1` supports buffer and heap allocation-range capture and recreation at recorded GPU virtual addresses.

<a id="api-id3d12tools1-reservegpuvarangesatcreate"></a>

### ID3D12Tools1::ReserveGPUVARangesAtCreate

#### Declaration

```cpp
HRESULT ReserveGPUVARangesAtCreate(
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE* pRanges,
    UINT uiNumRanges);
```

#### Behavior

Appends ranges to the parent device-factory startup configuration. The runtime
copies the CPU array; it supplies the accumulated ranges during later driver
device creation for early reservation. It does not normalize away overlaps
or silently align the captured start/size values. A successful configuration
call is not successful reservation on an already-existing device.

The supplied GPUVA ranges must be reserved immediately after kernel-mode device creation and before D3D device initialization. The [driver creation contract](#creation-tail) defines their delivery and the negotiated-version check required before reading the reserved-range fields.

#### Parameters

`pRanges`

Supplies `uiNumRanges` [`D3D12_GPU_VIRTUAL_ADDRESS_RANGE`](raytracing-pipelines.md#d3d12_gpu_virtual_address_range) elements. Each carries a 64-bit address and byte size. Zero count adds none. Synchronize configuration changes with device creation.

`uiNumRanges`

Number of `D3D12_GPU_VIRTUAL_ADDRESS_RANGE` elements supplied by `pRanges`.

#### Return values

Returns `S_OK` or an HRESULT failure such as allocation failure.

<a id="api-id3d12tools1-clearreservedgpuvarangeslist"></a>

### ID3D12Tools1::ClearReservedGPUVARangesList

#### Declaration

```cpp
void ClearReservedGPUVARangesList();
```

#### Behavior

Clears the factory configuration's accumulated startup range list. It does
not release reservations belonging to devices already created from that
configuration or destroy resources placed in those ranges.

<a id="api-id3d12devicetools-setnextallocationaddress"></a>

### ID3D12DeviceTools::SetNextAllocationAddress

#### Declaration

```cpp
void SetNextAllocationAddress(
    D3D12_GPU_VIRTUAL_ADDRESS nextAllocationVirtualAddress);
```

#### Behavior

Sets the next allocation's address request on the calling thread. The request
is thread-local state read by the creation path on that thread. It is not
device-wide state and does not reserve the address. The creation path consumes/clears the pending
value when it reaches resource allocation, including an unsuccessful
allocation attempt; earlier rejected calls need not have consumed it.

#### Parameters

`nextAllocationVirtualAddress`

The desired GPU address. Zero selects ordinary address choice. Required ranges must already be reserved, and the consuming creation must be eligible and supported.

#### Return values

This setter does not allocate memory or report whether a later creation will succeed; failure is reported by that creation.

## Driver interfaces and responsibilities

<a id="runtime-driver-initialization"></a>

### Runtime and driver initialization

Device creation involves both the D3D12 runtime and the user-mode display driver (UMD). The runtime opens a UMD adapter, negotiates a DDI version, and creates the driver device in runtime-provided private storage.

The D3D12 runtime can open multiple UMD adapter objects from a single graphics adapter. One DDI device is associated with each opened UMD adapter object. This does not restrict the number of application devices associated with a physical adapter.

Driver handles identify driver objects or their supplied private storage. Runtime handles identify objects used for callbacks into the runtime.

<a id="driver-entry"></a>

#### Driver entry and adapter objects

<a id="pfnd3d12ddi_openadapter"></a>

##### PFND3D12DDI_OPENADAPTER

The UMD exports `OpenAdapter12` with this function type:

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

The runtime supplies `hRTAdapter`, its adapter callback table and writable adapter function table storage. On success, the driver returns `hAdapter` and fills the adapter function table. `hRTAdapter` is used with the runtime's adapter callbacks; `hAdapter` identifies the opened driver object in subsequent adapter DDIs.

The adapter callback table includes `pfnQueryAdapterInfoCb`, which the driver can use with `hRTAdapter` to query adapter information from the display miniport driver.

OpenAdapter12 precedes selection of the device DDI version.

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

`OpenAdapter12` returns an `HRESULT` indicating whether adapter opening succeeded. Required allocation failure can be reported as `E_OUTOFMEMORY`. The driver owns the adapter object and its allocations. The runtime uses `CloseAdapter` to end its successful opened lifetime.

###### Parameters

`pArgs`

[in, out] Runtime adapter inputs and driver adapter/function-table outputs.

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

Each returned `UINT64` is one exact supported DDI version, not a ceiling that implicitly advertises every lower build. A selected version must appear in the driver's returned list and be supported by the runtime. Runtime and driver are independently versioned.

Runtime selection normally prefers the highest mutually supported version. Compatibility exclusions, including runtime or driver bugs, can require a common version to be skipped. The driver must not rely on unconditional selection of the numerically highest advertised value.

A null version array pointer queries the number of entries through `puEntries`. For retrieval, `*puEntries` supplies array capacity in `UINT64` elements; on successful retrieval it reports the actual returned count, which does not exceed that capacity. The runtime can accept fewer entries than the preceding size query reported. Returned order does not establish version preference.

The selected value is communicated for device sizing and creation through the `Interface` and `Version` fields. Together they represent the selected 64-bit DDI version. If no version is supported by both sides, a device cannot be created for that runtime/driver pair.

###### Parameters

`hAdapter`

Driver adapter receiving the call.

`puEntries`

[in, out] Input array capacity and returned entry count.

`pSupportedDDIInterfaceVersions`

[out, optional] Receives the supported D3D12 user-mode DDI versions.

<a id="capability-queries"></a>

#### Adapter capability queries

<a id="pfnd3d12ddi_getcaps"></a>

##### PFND3D12DDI_GETCAPS

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_GETCAPS)(
    D3D12DDI_HADAPTER hAdapter,
    _In_ CONST D3D12DDIARG_GETCAPS* pArgs);
```

This is an adapter level interface, not a one-to-one dispatch of an application `CheckFeatureSupport` call. Runtime capability results can be cached, combined or translated. [Feature level reporting](devices-and-capabilities.md#driver-responsibilities) defines concrete query/result mappings, including the input and output fields of the 3D-pipeline support query.

The function returns an `HRESULT` reporting the query result.

###### Parameters

`hAdapter`

Driver adapter receiving the call.

`pArgs`

[in] [Capability selector and payload description](#d3d12ddiarg-getcaps).

<a id="d3d12ddiarg-getcaps"></a>

##### D3D12DDIARG_GETCAPS

```cpp
typedef struct D3D12DDIARG_GETCAPS
{
    D3D12DDICAPS_TYPE Type;
    VOID* pInfo;
    VOID* pData;
    UINT DataSize;
} D3D12DDIARG_GETCAPS;
```

###### Members

`Type`

Selects the [driver capability query](#d3d12ddicaps-type).

`pInfo`

Query-specific information.

`pData`

Query-specific payload.

`DataSize`

Describes the `pData` payload size in bytes.

###### Remarks

The inputs, outputs and permitted null values of `pInfo` and `pData` are defined by the selected query.

<a id="d3d12ddicaps-type"></a>

##### D3D12DDICAPS_TYPE

The table lists the latest query payload layouts. `DataSize` is `sizeof` the listed `pData` type, including the complete array where an array is listed. `pData` can contain input fields as well as output fields. In the `pInfo` column, **—** means null. Selector names omit the `D3D12DDICAPS_TYPE_` prefix except where the complete identifier is shown.

| Selector | Value | `pInfo` points to | `pData` points to |
| --- | ---: | --- | --- |
| `MEMORY_ARCHITECTURE` | 1002 | Node index (`UINT`) | [`D3D12DDI_MEMORY_ARCHITECTURE_CAPS_0041`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddi_memory_architecture_caps_0041) |
| `TEXTURE_LAYOUT_SETS` | 1003 | `UINT[2]`: `D3D12DDI_TL_ROW_MAJOR`, a `D3D12DDI_FUNCTIONAL_UNIT` value | `D3D12DDI_ROW_MAJOR_LAYOUT_CAPS` |
| `SHADER` | 1004 | — | [`D3D12DDI_SHADER_CAPS_0084`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddi_shader_caps_0084) |
| `ARCHITECTURE_INFO` | 1005 | — | `D3D12DDI_ARCHITECTURE_INFO_DATA` |
| `D3D12_OPTIONS` | 1006 | — | [`D3D12DDI_D3D12_OPTIONS_DATA_0089`](#d3d12ddi_d3d12_options_data_0089) |
| `3DPIPELINESUPPORT` | 1007 | — | [`D3D12DDI_3DPIPELINELEVEL`](#driver-responsibilities) |
| `GPUVA_CAPS` | 1009 | Node index (`UINT`) | `D3D12DDI_GPUVA_CAPS_0004` |
| `0011_SHADER_MODELS` | 1012 | — | `D3D12DDI_D3D12_SHADER_MODELS_DATA_0011` |
| `OPTIONS1_0103` | 1013 | — | `D3D12DDI_OPTIONS1_DATA_0103` |
| `0030_PROTECTED_RESOURCE_SESSION_SUPPORT` | 1057 | — | [`D3D12DDI_PROTECTED_RESOURCE_SESSION_SUPPORT_DATA_0030`](resources.md#protected-session-driver-lifecycle) |
| `0022_CPU_PAGE_TABLE_FALSE_POSITIVES` | 1059 | Node index (`UINT`) | `D3D12DDI_COMMAND_QUEUE_FLAGS` |
| `0022_TEXTURE_LAYOUT` | 1060 | — | [`D3D12DDI_TEXTURE_LAYOUT_CAPS_0026`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddi_texture_layout_caps_0026) |
| `0022_TEXTURE_LAYOUT` | 1060 | Device-dependent layout index (`UINT`) | `D3D12DDI_SWIZZLE_PATTERN[18]` |
| `0022_SWIZZLE_PATTERN` | 1061 | Device-dependent swizzle index (`UINT`) | [`D3D12DDI_SWIZZLE_PATTERN_DESC_0022`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddi_swizzle_pattern_desc_0022) |
| `0023_UMD_BASED_COMMAND_QUEUE_PRIORITY` | 1062 | — | [`D3D12DDICAPS_UMD_BASED_COMMAND_QUEUE_PRIORITY_DATA_0023`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddicaps_umd_based_command_queue_priority_data_0023) |
| `0050_HARDWARE_SCHEDULING_CAPS` | 1067 | — | [`D3D12DDICAPS_HARDWARE_SCHEDULING_CAPS_0050`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddicaps_hardware_scheduling_caps_0050) |
| `QUERY_META_COMMAND_CAPS_0061` | 1068 | Node index (`UINT`) | [`D3D12DDICAPS_QUERY_META_COMMAND_CAPS_0061`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddicaps_query_meta_command_caps_0061) |
| `EXECUTECOMMANDLISTS_PARALLELISM` | 1069 | — | `BOOL` |
| `0073_SUPPORT_BATCHED_MARKERS` | 1071 | — | `BOOL` |
| `0074_PROTECTED_RESOURCE_SESSION_TYPE_COUNT` | 1072 | — | [`D3D12DDI_PROTECTED_RESOURCE_SESSION_TYPE_COUNT_DATA_0074`](resources.md#protected-session-driver-lifecycle) |
| `0074_PROTECTED_RESOURCE_SESSION_TYPES` | 1073 | — | [`D3D12DDI_PROTECTED_RESOURCE_SESSION_TYPES_DATA_0074`](resources.md#protected-session-driver-lifecycle) |
| `0081_3DPIPELINESUPPORT1` | 1074 | — | [`D3D12DDI_3DPIPELINESUPPORT1_DATA_0081`](#driver-responsibilities) |
| `0103_WAVE_MMA` | 1075 | — | [`D3D12DDI_WAVE_MMA_DATA_0103`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddi_wave_mma_data_0103); `Supported` is `FALSE` |
| `OPTIONS_0090` | 1077 | — | [`D3D12DDI_OPTIONS_DATA_0090`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddi_options_data_0090) |
| `OPTIONS_0091` | 1078 | — | [`D3D12DDI_OPTIONS_DATA_0091`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddi_options_data_0091) |
| `OPTIONS_0093` | 1079 | — | `D3D12DDI_OPTIONS_DATA_0093` |
| `OPTIONS_0098` | 1080 | — | `D3D12DDI_OPTIONS_DATA_0098` |
| `OPTIONS_0101` | 1081 | — | `D3D12DDI_OPTIONS_DATA_0101` |
| `OPTIONS_0102` | 1082 | — | `D3D12DDI_OPTIONS_DATA_0102` |
| `D3D12DDI_FEATURE_D3D12_PREDICATION_106` | 1084 | — | `D3D12DDI_FEATURE_DATA_PREDICATION_106` |
| `D3D12DDI_FEATURE_PLACED_RESOURCE_SUPPORT_INFO_106` | 1085 | — | `D3D12DDI_FEATURE_DATA_PLACED_RESOURCE_SUPPORT_INFO_106` |
| `D3D12DDI_FEATURE_HARDWARE_COPY_106` | 1086 | — | `D3D12DDI_FEATURE_DATA_HARDWARE_COPY_106` |
| `OPTIONS_0109` | 1087 | — | [`D3D12DDI_OPTIONS_DATA_0109`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddi_options_data_0109) |
| `OPTIONS_0110` | 1088 | — | [`D3D12DDI_OPTIONS_DATA_0110`](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/d3d12umddi/ns-d3d12umddi-d3d12ddi_options_data_0110) |
| `TIGHT_ALIGNMENT_TIER_0111` | 1089 | — | [`D3D12DDI_TIGHT_ALIGNMENT_TIER_DATA_0111`](resources.md#tight-alignment-driver-support) |
| `SHADER_MODEL_6_8_OPTIONS_0110` | 1091 | — | `D3D12DDI_SHADER_MODEL_6_8_OPTIONS_0110` |
| `0112_NATIVE_FENCE_SUPPORT` | 1093 | — | `D3D12DDICAPS_NATIVE_FENCE_SUPPORT_DATA_0112` |
| `D3D12DDI_APPLICATION_SPECIFIC_DRIVER_STATE_113` | 1094 | — | `D3D12DDI_FEATURE_DATA_APPLICATION_SPECIFIC_DRIVER_STATE_113` |
| `OPTIONS_0118` | 1095 | — | `D3D12DDI_OPTIONS_DATA_0118` |
| `OPTIONS_0122` | 1105 | — | [`D3D12DDI_OPTIONS_DATA_0122`](#d3d12ddi_options_data_0122) |
| `0126_FENCE_BARRIERS_SUPPORT` | 1113 | — | [`D3D12DDICAPS_FENCE_BARRIERS_SUPPORT_DATA_0126`](execution.md#ddi-fence-barrier-support) |
| `0128_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT` | 1116 | — | [`D3D12DDICAPS_HARDWARE_SCHEDULING_EXTENDED_LOG_SUPPORT_DATA_0128`](execution.md#ddi-extended-log-support) |

<a id="driver-responsibilities"></a>

<a id="driver-and-runtime-responsibilities"></a>

##### Feature level reporting

To find out which feature levels a driver supports, the runtime calls PFND3D12DDI_GETCAPS with
* D3D12DDICAPS_TYPE_3DPIPELINESUPPORT, or
* D3D12DDICAPS_TYPE_3DPIPELINESUPPORT1



> [!WARNING]
> **Modified source - human review pending.**
>
> ```cpp
> typedef enum D3D12DDI_3DPIPELINELEVEL
> {
>     D3D12DDI_3DPIPELINELEVEL_1_0_GENERIC = 1,
>     D3D12DDI_3DPIPELINELEVEL_1_0_CORE = 2,
>     D3D12DDI_3DPIPELINELEVEL_11_0 = 10,
>     D3D12DDI_3DPIPELINELEVEL_11_1 = 11,
>     D3D12DDI_3DPIPELINELEVEL_12_0 = 12,
>     D3D12DDI_3DPIPELINELEVEL_12_1 = 13,
>     D3D12DDI_3DPIPELINELEVEL_12_2 = 14,
> } D3D12DDI_3DPIPELINELEVEL;
> ```



The difference between these two usages of GetCaps is as follows

| Selector            | Data interpretation                                                              | Valid returnable feature levels
| :--- | --- | --- |
|3DPIPELINESUPPORT    | D3D12DDI_3DPIPELINELEVEL, simple output value                                    | 12_1 and earlier
|3DPIPELINESUPPORT1   | D3D12DDI_3DPIPELINESUPPORT1_DATA_0081, structure with an input and output field  | any, including 12_2 and later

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

>###### Remark
> In practice:
> * Versions of Direct3D built into the operating system at or before Manganese (20H2) use 3DPIPELINESUPPORT.
> * Versions of Direct3D built into Iron operating system, or organized as a re-distributable use 3DPIPELINESUPPORT1, and fall back to 3DPIPELINESUPPORT if it fails.

<a id="shared-driver-options"></a>

##### Common driver options payloads

<a id="shared-driver-options-payloads"></a>

<a id="d3d12ddi_d3d12_options_data_0089"></a>

###### D3D12DDI_D3D12_OPTIONS_DATA_0089

```cpp
typedef struct D3D12DDI_D3D12_OPTIONS_DATA_0089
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
    BOOL ReservedBufferPlacementSupported; // Actually just 64KB aligned MSAA support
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
    BOOL DriverManagedShaderCachePresent;
    BOOL MeshShaderSupportsFullRangeRenderTargetArrayIndex;
    BOOL VariableRateShadingSumCombinerSupported;
    BOOL MeshShaderPerPrimitiveShadingRateSupported;
    BOOL MSPrimitivesPipelineStatisticIncludesCulledPrimitives;
    BOOL EnhancedBarriersSupported;
} D3D12DDI_D3D12_OPTIONS_DATA_0089;
```

| Driver report | Meaning or feature contract |
|---|---|
| `ResourceBindingTier` | [Resource binding tiers and limits](binding.md#binding-capabilities) |
| `ConservativeRasterizationTier` | [Conservative rasterization tiers](rasterization.md#conservative) |
| `TiledResourcesTier` | [Tiled resource tiers](resources.md#d3d12-tiled-resources-tier) |
| `CrossNodeSharingTier` | [Cross-node sharing tiers](sharing-and-interoperability.md#cross-node-sharing-tier) |
| `VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation` | [Native viewport/render-target array indexing and geometry shader emulation](rasterization.md#viewport-selection) |
| `OutputMergerLogicOp` | [Output merger logic operations](output-merger.md#logic-operations) |
| `ResourceHeapTier` | [Resource-type heap attribution](resources.md#resource-heap-tiers) |
| `DepthBoundsTestSupported` | [Depth bounds testing](output-merger.md#depth-bounds) |
| `ProgrammableSamplePositionsTier` | [Programmable sample positions](rasterization.md#programmable-samples) |
| `CopyQueueTimestampQueriesSupported` | [COPY queue timestamp queries](counters-queries-and-predication.md#timestamps) |
| `WriteBufferImmediateQueueFlags` | [WriteBufferImmediate support](resource-operations.md#writebufferimmediate-contract) and [queue-to-command-list flag translation](#write-buffer-immediate-capability-mapping) |
| `ViewInstancingTier` | [View instancing tiers](vertex-processing.md#geometry-view-instancing) |
| `BarycentricsSupported` | [Barycentric and per-vertex inputs](pixel-shaders.md#barycentrics) |
| `ReservedBufferPlacementSupported` | [64-KB-aligned MSAA textures](#d3d12_feature_data_d3d12_options4), reported to applications as `MSAA64KBAlignedTextureSupported` |
| `Deterministic64KBUndefinedSwizzle` | `TRUE` reports deterministic `64KB_UNDEFINED_SWIZZLE` layouts. |
| `SRVOnlyTiledResourceTier3` | [Read-only volume tiled resources](resources.md#tiled-tiers) |
| `RenderPassTier` | [Render pass support tiers](output-merger.md#render-pass-support) |
| `RaytracingTier` | [Raytracing support tiers](#raytracing-tiers) |
| `VariableShadingRateTier` | [Variable rate shading tiers](pixel-shaders.md#vrs-tiering) |
| `PerPrimitiveShadingRateSupportedWithViewportIndexing` | [Per-primitive shading rates with viewport indexing](pixel-shaders.md#vrs-tiering) |
| `AdditionalShadingRatesSupported` | [Additional coarse pixel sizes](pixel-shaders.md#vrs-command) |
| `ShadingRateImageTileSize` | [Shading-rate image tile size](pixel-shaders.md#vrs-image) |
| `BackgroundProcessingSupported` | [Background processing](execution.md#background-processing) |
| `MeshShaderTier` | [Amplification and mesh shader availability](amplification-and-mesh-shaders.md#availability) |
| `SamplerFeedbackTier` | [Sampler feedback support tiers](common-shader-internals.md#feedback-capability-tiers) |
| `DriverManagedShaderCachePresent` | [Driver-managed shader cache and its control function](shader-delivery-and-caching.md#driver-implicit-cache-control) |
| `MeshShaderSupportsFullRangeRenderTargetArrayIndex` | [Mesh shader render target array index range](amplification-and-mesh-shaders.md#render-target-array-index) |
| `VariableRateShadingSumCombinerSupported` | [SUM shading-rate combiner](pixel-shaders.md#vrs-combiners) |
| `MeshShaderPerPrimitiveShadingRateSupported` | [Mesh shader per-primitive shading-rate output](pixel-shaders.md#vrs-primitive) |
| `MSPrimitivesPipelineStatisticIncludesCulledPrimitives` | Boolean driver report for [culled mesh primitive counting](counters-queries-and-predication.md#culled-primitives) |
| `EnhancedBarriersSupported` | [Enhanced barrier support](synchronization.md#enhanced-barriers) |

<a id="write-buffer-immediate-capability-mapping"></a>

<a id="api-level-and-ddi-level-reported-capabilities"></a>

###### WriteBufferImmediate support flags

The WriteBufferImmediateSupportFlags capability D3D12_COMMAND_LIST_SUPPORT_FLAG_BUNDLE is switched on at the API level for drivers which report D3D12DDI_COMMAND_QUEUE_FLAG_3D at the DDI level.

<a id="d3d12ddi_options_data_0122"></a>

###### D3D12DDI_OPTIONS_DATA_0122

```cpp
typedef struct D3D12DDI_OPTIONS_DATA_0122
{
    UINT Max1DDispatchSize;
    UINT Max1DDispatchMeshSize;
    BOOL ViewCreationByteOffsetSupported;
} D3D12DDI_OPTIONS_DATA_0122;
```

| Driver report | Meaning or feature contract |
| --- | --- |
| `Max1DDispatchSize` | [Compute dispatch X limit](#d3d12_feature_data_d3d12_options22) |
| `Max1DDispatchMeshSize` | [Mesh dispatch X limit](#d3d12_feature_data_d3d12_options22) |
| `ViewCreationByteOffsetSupported` | [Byte-offset view support](binding.md#byte-offset-view-support), including the [DDI dimension and SRV/UAV representations](binding.md#driver-byte-offset-views). The runtime maps this report to `CreateByteOffsetViewsSupported`. Support requires negotiated DDI revision 122 or later. |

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
} D3D12DDI_CREATE_DEVICE_FLAGS;
```

The CalcPrivateDeviceSize function determines the size of a memory region that the user-mode display driver requires from the Microsoft D3D12 runtime to store frequently-accessed data.

The size query describes the selected DDI version and creation flags.

<a id="disable-implicit-mgpu"></a>

When `D3D12DDI_CREATE_DEVICE_FLAG_DISABLE_IMPLICIT_MGPU` is set, the driver must not hide any nodes and must allow the application to drive all linked GPUs. The runtime sets this bit according to externally supplied, per-application compatibility policy.

The runtime allocates and frees the reported private device region. The driver initializes that storage through `hDrvDevice` and owns any auxiliary allocations it makes. The storage supplied for creation must satisfy the size requirement for the actual creation parameters.

Private device storage is aligned to `MEMORY_ALLOCATION_ALIGNMENT`, which is 16 bytes on Win64 and 8 bytes on Win32.

###### Parameters

`hAdapter`

Driver adapter receiving the call.

`pArgs`

[in] Device creation inputs used for private-storage sizing.



<a id="device-creation"></a>

<a id="driver-device-creation-and-destruction"></a>

#### Driver device creation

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

`hRTDevice` identifies the runtime device for callbacks. `hDrvDevice` identifies the supplied driver-private storage.

`pKTCallbacks` supplies runtime callbacks that access kernel services. The `p12UMCallbacks` union supplies the applicable versioned core user-mode callback table. The union members are alternative views of one callback table pointer, not independently supplied tables. The driver uses the layout applicable to the negotiated interface.

The driver reports creation completion through the `HRESULT`. A failing creation must clean up the driver's partial work and auxiliary allocations. It cannot depend on `DestroyDevice` being called to finish a failed creation.

Successful DDI device creation establishes a destruction obligation even if the application device is not yet complete. If a subsequent initialization DDI fails and initial creation is abandoned, the runtime calls `DestroyDevice` before closing the adapter. This does not make a later failure of a delay-loaded feature a device creation failure.

<a id="creation-tail"></a>

###### Creation tail availability and reserved GPUVAs

The two fields after `Flags` are `pReserveRanges` and `NumReserveRanges`. Their presence is guaranteed only when the creation `Interface`/`Version` pair indicates `D3D12DDI_SUPPORTED_0111` or later. A driver must establish that field-availability guarantee before reading them, including before reading the count. Accessing absent fields is undefined behavior.

**History:** The `_0109` type name predates the 0111 field presence guarantee. Earlier versions do not guarantee that the tail exists.

```cpp
typedef struct D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS StartAddress;
    UINT64 SizeInBytes;
} D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE;
```

For a creation payload that includes the tail, `pReserveRanges` supplies `NumReserveRanges` GPU virtual address ranges. `StartAddress` is a GPU virtual address and `SizeInBytes` is the extent in bytes. The driver must immediately reserve the supplied ranges during creation, before its initialization allocations can consume addresses needed for replay.

Ranges provided to `CreateDevice` are not processed in any way and may or may not be aligned in offset or size and may or may not overlap, depending on driver behavior during record.

###### Parameters

`hAdapter`

Driver adapter receiving the call.

`pArgs`

[in] Device creation description.

<a id="table-discovery"></a>

#### Required and additional function tables

Core DDI table families are `D3D12DDI_TABLE_TYPE_DEVICE_CORE`, `D3D12DDI_TABLE_TYPE_COMMAND_LIST_3D`, `D3D12DDI_TABLE_TYPE_COMMAND_QUEUE_3D` and, from core version 0020, the [applicable extended feature table](#extended-features). The selected core version determines which layout of each family applies. The `_0096` extended feature table replaces the older selector at that version, so only one of them is required.

Most required families have one copy. A graphics-capable device has two baseline 3D command list copies, intended for DIRECT and BUNDLE recordings. A device without graphics pipeline support has one baseline 3D command list copy.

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

This query describes additional table instances requested by the driver. Only `D3D12DDI_TABLE_TYPE_COMMAND_LIST_3D` participates in this optional-table mechanism. Command list tables belonging to separately negotiated extended features do not use it.

These are alternative dispatch table instances. The driver can select an appropriate instance for a command list through the [table selection callback](#table-selection).

###### Parameters

`hAdapter`

Driver adapter receiving the call.

`puEntries`

[in, out] On input, the capacity of `pRequests` in records. On output, the number of request records, not table copies. A null `pRequests` queries this count. A retrieval requires storage for the reported records.

`pRequests`

[out, optional] Receives the optional DDI table requests.

Within each record, `numTables` is the number of additional copies of `tableType`, not the total including required copies. Thus a graphics-capable device's two required 3D copies plus an optional request for three copies produces five. A zero-copy request adds no copies.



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

The driver fills the requested table instance.

For core tables, the device creation `Interface`/`Version` context determines the applicable versioned layout. For an extended feature, the enabled feature version determines that feature's layout.

###### Parameters

`hAdapter`

Driver adapter receiving the call.

`tableType`

Function-table family to populate.

`pTable`

[in, out] Caller-owned writable storage for the requested function-table layout, borrowed for the call. The driver writes within the `tableSize`-byte extent.

The driver provides function pointers according to each entry's contract. Presence of an entry in the layout does not itself require a non-null value: per-entry optionality rules apply.

`tableSize`

Size of the `pTable` storage, in bytes.

`tableNum`

Index of the requested instance of `tableType`.

`hRTTable`

[in, optional] For 3D command list tables, the opaque runtime identity used for [table selection](#table-selection). Its validity lasts until device destruction. This handle is distinct from the transient `pTable` buffer.



<a id="table-selection"></a>

##### PFND3D12DDI_SETCOMMANDLISTDDITABLE_CB

```cpp
typedef VOID (APIENTRY CALLBACK *PFND3D12DDI_SETCOMMANDLISTDDITABLE_CB)(
    D3D12DDI_HRTCOMMANDLIST hRTCommandList,
    D3D12DDI_HRTTABLE hRTTable);
```

The driver calls this runtime callback to select which populated 3D command list table is used for the specified runtime command list object. That selection may change during the command list's lifetime.

###### Parameters

`hRTCommandList`

Runtime command list handle.

`hRTTable`

Stable runtime identity of the populated 3D command list table to select, not the transient table population buffer.



<a id="extended-features"></a>

#### Extended feature negotiation

Extended features have their own `UINT32` version values in addition to the selected core DDI version. A version returned by the driver is an exact supported version; activation selects a value supported by both runtime and driver. Highest compatible is the normal intention, subject to compatibility exclusions as for the core interface.

| Table selector | Current layout |
|---|---|
| `D3D12DDI_TABLE_TYPE_0096_EXTENDED_FEATURES` | `D3D12DDI_EXTENDED_FEATURES_FUNCS_0096` |

```cpp

typedef struct D3D12DDI_EXTENDED_FEATURES_FUNCS_0096
{
    PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURES_0096 pfnGetSupportedExtendedFeatures;
    PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURE_VERSIONS_0020 pfnGetSupportedExtendedFeatureVersions;
    PFND3D12DDI_ENABLE_EXTENDED_FEATURE_0020 pfnEnableExtendedFeature;
    PFND3D12DDI_SET_EXTENDED_FEATURE_CALLBACKS_0021 pfnSetExtendedFeatureCallbacks;
} D3D12DDI_EXTENDED_FEATURES_FUNCS_0096;
```

`D3D12DDI_FEATURE_0020` identifies a feature family, not a feature version.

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

An identifier's presence in this enumeration is not an advertisement of device support or an enabled feature. Support and versions are obtained through the queries below.

<a id="pfnd3d12ddi_get_supported_extended_features_0020-and-_0096"></a>

##### PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURES_0096

```cpp

typedef HRESULT (APIENTRY *PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURES_0096)(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_FEATURE_0020 HighestAllowedFeatureNumber,
    _Inout_ UINT32* puFeatures,
    _Out_writes_opt_(*puFeatures) D3D12DDI_FEATURE_0020* pFeatures);
```

Returns the supported extended feature identifiers for the device.

###### Parameters

`hDevice`

Driver device receiving the call.

`HighestAllowedFeatureNumber`

Inclusive upper bound on returned feature identifiers, not on their version numbers.

`puFeatures`

[in, out] On input, the capacity of `pFeatures` in elements. On output, the number of supported extended features. A null `pFeatures` queries the count. A corresponding retrieval supplies that count for the same query inputs, and the reported count must remain consistent. A zero count means that no extended features are advertised.

`pFeatures`

[out, optional] Receives the complete list of supported features. Storage must accommodate the count reported through `puFeatures`.



<a id="pfnd3d12ddi_get_supported_extended_feature_versions_0020"></a>

##### PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURE_VERSIONS_0020

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_GET_SUPPORTED_EXTENDED_FEATURE_VERSIONS_0020)(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_FEATURE_0020 Feature,
    _Inout_ UINT32* puFeatureVersions,
    _Out_writes_opt_(*puFeatureVersions) UINT32* pFeatureVersions);
```

For an advertised `Feature`, queries its supported exact version values.

###### Parameters

`hDevice`

Driver device receiving the call.

`Feature`

Advertised extended feature whose versions are queried.

`puFeatureVersions`

[in, out] Input capacity of `pFeatureVersions` in elements and returned version count. A null `pFeatureVersions` queries the count. A corresponding fetch supplies that count for the same device and feature, and the reported count must remain consistent. An advertised feature has at least one supported version.

`pFeatureVersions`

[out, optional] Receives the supported exact versions of `Feature`. These are extended feature versions, not core DDI version values or feature identifiers.



<a id="pfnd3d12ddi_enable_extended_feature_0020"></a>

##### PFND3D12DDI_ENABLE_EXTENDED_FEATURE_0020

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_ENABLE_EXTENDED_FEATURE_0020)(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_FEATURE_0020 Feature,
    UINT32 FeatureVersion);
```

Enables `Feature` at the selected exact `FeatureVersion` and establishes its version context for subsequent table population.

Successful enablement precedes requesting that feature's driver tables or supplying its callback tables. Those tables and callbacks must be ready before the feature is used.

Some feature table initialization is delayed until the feature is used through the API. It need not occur before application device creation completes. Failure of eager feature initialization fails device creation and follows the [creation cleanup obligation](#device-creation). Failure of deferred initialization is handled by the triggering operation's API/feature error contract.

###### Parameters

`hDevice`

Driver device receiving the call.

`Feature`

Extended feature to enable.

`FeatureVersion`

Selected exact version of `Feature`. The version must be explicitly advertised by the driver and recognized by the runtime. If no version is supported by both sides, the feature cannot be activated through this protocol.



<a id="pfnd3d12ddi_set_extended_feature_callbacks_0021"></a>

##### PFND3D12DDI_SET_EXTENDED_FEATURE_CALLBACKS_0021

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_SET_EXTENDED_FEATURE_CALLBACKS_0021)(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_TABLE_TYPE Table,
    _In_reads_(TableSize) const void* pTable,
    SIZE_T TableSize);
```

Installs the runtime callback table identified by `Table` for an enabled feature.

###### Parameters

`hDevice`

Driver device receiving the call.

`Table`

Extended feature callback table kind.

`pTable`

[in] Runtime-owned callback table storage in the enabled feature/version's layout. The driver may retain this read-only pointer for its [specified lifetime](#callback-storage).

`TableSize`

Size of the runtime callback table, in bytes.



<a id="callback-storage"></a>

#### Runtime callback storage

| Supplied table | Storage lifetime guaranteed to the driver |
| --- | --- |
| Adapter `pAdapterCallbacks` | Through adapter close |
| Device `pKTCallbacks` | Through device destruction |
| Applicable versioned device `p12UMCallbacks` | Through device destruction |
| Extended feature table supplied by `SetExtendedFeatureCallbacks` | Through device destruction |

The runtime owns callback table storage. The driver may retain its read-only pointer for the stated lifetime and must not free or modify it.

<a id="pfnd3d12ddi_seterror_cb"></a>

#### PFND3D12DDI_SETERROR_CB

```cpp
typedef VOID (APIENTRY CALLBACK *PFND3D12DDI_SETERROR_CB)( D3D10DDI_HRTDEVICE hRTDevice, HRESULT Error );
```

##### Behavior


The driver calls `pfnSetErrorCb` to report an error on the device identified by `hRTDevice`. The runtime supplies this callback in the core layer callback table at [device creation](#pfnd3d12ddi_createdevice_0003-and-pfnd3d12ddi_createdevice_0109). For command list recording errors, the driver calls [`SetCommandListErrorCb`](execution.md#lifecycle-driver-errors) instead.



The DDI determines which errors the driver may report and whether the runtime can return a recoverable failure to the application. For example, the driver can report a recoverable `E_OUTOFMEMORY` on the calling thread during [pipeline component creation](pipeline-state.md#driver-creation-errors). If the driver cannot complete [command list submission](execution.md#execute-command-lists-ddi) or arrange a [native fence signal or wait](execution.md#queue-fence-failures), it must report device failure.


##### Parameters

`hRTDevice`

Runtime device callback context.

`Error`

Failure code reported to the runtime.

<a id="driver-node-application-state"></a>

<a id="driver-node-mapping-and-application-specific-state"></a>

### Driver node mapping

```cpp
#define D3D12DDI_NODE_MAP_HIDE_NODE 0xffffffff

typedef VOID ( APIENTRY* PFND3D12DDI_QUERY_NODE_MAP )(D3D12DDI_HDEVICE hDevice, UINT NumPhysicalAdapters, _Out_writes_( NumPhysicalAdapters) UINT* pMap);

typedef UINT ( APIENTRY* PFND3D12DDI_GETIMPLICITPHYSICALADAPTERMASK )( D3D12DDI_HDEVICE hDevice );
```

`QueryNodeMap` writes `NumPhysicalAdapters` UINT entries. Entry `pMap[i]`
is the API-exposed node index for physical driver node `i`, or
`D3D12DDI_NODE_MAP_HIDE_NODE` (`0xffffffff`) when that physical node is hidden.
Visible API indices are unique and dense from zero; at least one node must
be exposed. The current mapping contract accepts identity mapping or one
API-visible node with the other physical nodes hidden. An all-hidden map,
duplicate/out-of-range visible index or nonidentity multi-visible-node map
is invalid.

See [`D3D12DDI_CREATE_DEVICE_FLAG_DISABLE_IMPLICIT_MGPU` creation flag](#disable-implicit-mgpu).

GetImplicitPhysicalAdapterMask returns a bit mask of physical adapters participating in the driver's implicit multi-adapter operation.

#### PFND3D12DDI_QUERY_NODE_MAP

##### Parameters

`hDevice`

Driver device receiving the call.

`NumPhysicalAdapters`

Number of physical adapters represented by `pMap`.

`pMap`

[out] Receives the node map for `NumPhysicalAdapters` physical adapters.



#### PFND3D12DDI_GETIMPLICITPHYSICALADAPTERMASK

##### Parameters

`hDevice`

Driver device receiving the call.

<a id="driver-state-callbacks"></a>

### Driver state DDIs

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

The three core-device DDIs separate byte-size query, blob retrieval
and status reporting. The size is in bytes. Retrieval receives
caller-owned CPU output storage and its size and returns HRESULT.
The driver fills that storage during the call and does not return an ID3DBlob interface
or retain the caller's storage. The runtime constructs the API blob.
Status returns the driver enum's defined values, not a success/failure flag.
The runtime passes supplied application-specific state to the driver
during device creation.


#### PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_BLOB_SIZE_0113

##### Parameters

`hDrvDevice`

Driver device receiving the call.



#### PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_STATE_0113

##### Parameters

`hDrvDevice`

Driver device receiving the call.

`pApplicationSpecificDriverBlob`

[out] Receives the application-specific driver state blob.

`ApplicationSpecificDriverBlobSizeInBytes`

Capacity of `pApplicationSpecificDriverBlob`, in bytes.



#### PFND3D12DDI_GET_APPLICATION_SPECIFIC_DRIVER_BLOB_STATUS_0113

##### Parameters

`hDrvDevice`

Driver device receiving the call.

### Driver device and adapter teardown

<a id="pfnd3d12ddi_destroydevice"></a>

#### PFND3D12DDI_DESTROYDEVICE

```cpp
typedef VOID (APIENTRY *PFND3D12DDI_DESTROYDEVICE)(
    D3D12DDI_HDEVICE hDevice);
```

Destroys the successfully created driver device and releases its driver-owned auxiliary allocations. The runtime retains ownership of the supplied private device region and frees that region after its use ends.

DestroyDevice is an adapter table entry, so cleanup does not require successful device table initialization.

##### Parameters

`hDevice`

Driver device receiving the call.

<a id="pfnd3d12ddi_closeadapter"></a>

#### PFND3D12DDI_CLOSEADAPTER

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_CLOSEADAPTER)(
    D3D12DDI_HADAPTER hAdapter);
```

CloseAdapter releases the driver adapter and its allocations after its device is no longer in use.

##### Parameters

`hAdapter`

Driver adapter receiving the call.
