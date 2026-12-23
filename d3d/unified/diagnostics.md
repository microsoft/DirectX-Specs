# Diagnostics

The [debug layer](#debug-configuration) reports problems with API usage. Applications can name objects and annotate recorded work to help identify the operations involved. After device removal, the application can query the [removal reason](#device-removal) and use [Device Removed Extended Data](#dred) to investigate GPU progress and page faults.

<a id="debug-configuration"></a>

## Debug configuration

Developers configure the debug layer through the `ID3D12Debug` controller interfaces. Obtain a global controller with [D3D12GetDebugInterface](#d3d12getdebuginterface). To configure a device factory instead, obtain its controller with [ID3D12DeviceFactory::GetConfigurationInterface](devices-and-capabilities.md#id3d12devicefactory-getconfigurationinterface).

Configure the controller before creating a device. Call [EnableDebugLayer](#id3d12debug-enabledebuglayer) to enable the debug layer, and select the other options through the methods below. Each newly created device uses the settings selected at creation.

When developers change a global controller's startup settings, the runtime removes the affected global singleton devices. See [D3D12CreateDevice](devices-and-capabilities.md#d3d12createdevice). A factory's controller changes the settings used for subsequent creation by that factory. Existing independent devices keep their settings. Developers can apply the factory's settings globally through [ApplyToGlobalState](devices-and-capabilities.md#id3d12devicefactory-applytoglobalstate), subject to that method's rules.

The runtime uses the following defaults when developers have not selected other settings. The system or a tool may override them:

| Setting | Default |
| --- | --- |
| Debug layer | Disabled |
| GPU-based validation | Disabled |
| Synchronized command queue validation | Enabled when using the debug layer |
| GPU-based validation flags | `D3D12_GPU_BASED_VALIDATION_FLAGS_NONE` |
| Automatic object naming | Disabled |
| Force legacy barrier validation | Disabled |
| [Driver-reported messages](#id3d12debug7-setenabledriverreportedmessages) | Disabled |

Developers obtain [DRED settings](#dred-settings) through the same global or factory entry points. They can configure DRED and read DRED data without enabling the debug layer.

<a id="d3d12getdebuginterface"></a>

### D3D12GetDebugInterface

#### Declaration

```cpp
HRESULT D3D12GetDebugInterface(REFIID riid, void** ppvDebug);
```

#### Behavior

Gets a debug interface.

`D3D12GetDebugInterface` predates [D3D12GetInterface](devices-and-capabilities.md#d3d12getinterface). The runtime performs the same interface retrieval, but chooses the object class using a fixed mapping from supported IIDs to CLSIDs instead of accepting a CLSID from the caller.

#### Parameters

`riid`

[in] Identifies the requested debug interface.

`ppvDebug`

[out, optional] Receives the requested debug interface.

#### Return values

The runtime must load the matching SDK debug component to return a debug controller. `D3D12GetDebugInterface` can fail with `DXGI_ERROR_SDK_COMPONENT_MISSING` if that component is unavailable. See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Examples

Enable the D3D12 debug layer.

```cpp
// Enable the D3D12 debug layer.
{

    ComPtr<ID3D12Debug> debugController;
    if (SUCCEEDED(D3D12GetDebugInterface(IID_PPV_ARGS(&debugController))))
    {
        debugController->EnableDebugLayer();
    }
}

```

<a id="id3d12debug-enabledebuglayer"></a>

### ID3D12Debug::EnableDebugLayer

#### Declaration

```cpp
void EnableDebugLayer();
```

#### Behavior

Enables the debug layer.

#### Return values

None

#### Context

Call this method before creating the device that will use the debug layer. See [Debug configuration](#debug-configuration).

#### Examples

Enable the D3D12 debug layer.

```cpp
// Enable the D3D12 debug layer.
{
    ComPtr<ID3D12Debug> debugController;
    if (SUCCEEDED(D3D12GetDebugInterface(IID_PPV_ARGS(&debugController))))
    {
        debugController->EnableDebugLayer();
    }
}
```

<a id="id3d12debug1-enabledebuglayer"></a>

### ID3D12Debug1::EnableDebugLayer

#### Declaration

```cpp
void EnableDebugLayer();
```

#### Behavior

Enables the debug layer.

#### Return values

None

#### Context

This method is identical to [ID3D12Debug::EnableDebugLayer](#id3d12debug-enabledebuglayer).

<a id="id3d12debug1-setenablegpubasedvalidation"></a>

### ID3D12Debug1::SetEnableGPUBasedValidation

#### Declaration

```cpp
void SetEnableGPUBasedValidation(BOOL Enable);
```

#### Behavior

This method enables or disables GPU-Based Validation (GBV) before creating a device with the debug layer enabled.

#### Parameters

`Enable`

TRUE to enable GPU-Based Validation, otherwise FALSE.

#### Return values

None

#### Context

Devices use the GPU-based validation settings selected at creation. See [Debug configuration](#debug-configuration).

For more information, see [Using D3D12 Debug Layer GPU-Based Validation](#gpu-based-validation).

<a id="id3d12debug1-setenablesynchronizedcommandqueuevalidation"></a>

### ID3D12Debug1::SetEnableSynchronizedCommandQueueValidation

#### Declaration

```cpp
void SetEnableSynchronizedCommandQueueValidation(BOOL Enable);
```

#### Behavior

Enables or disables dependent command queue synchronization when using a D3D12 device with the debug layer enabled.

#### Parameters

`Enable`

TRUE to enable Dependent Command Queue Synchronization, otherwise FALSE.

#### Return values

None

#### Context

The debug layer enables dependent command queue synchronization by default to track resource states more accurately across command queues.

With this option enabled, the debug layer defers GPU work submission until all outstanding fence [Wait](execution.md#queue-waits) conditions are met. It can then make assumptions about GPU resource states on the CPU timeline while multiple command queues execute work concurrently.

With this option disabled, the debug layer clears all tracked resource states whenever the application calls [ID3D12CommandQueue::Signal](execution.md#queue-signal). The debug layer then has less information for resource state validation.

Developers can reduce some debug layer overhead by disabling this option when using multiple command queues. Leave it enabled unless that overhead is problematic. Applications using a single command queue see no performance change when developers disable this option.

<a id="id3d12debug2-setgpubasedvalidationflags"></a>

### ID3D12Debug2::SetGPUBasedValidationFlags

#### Declaration

```cpp
void SetGPUBasedValidationFlags(D3D12_GPU_BASED_VALIDATION_FLAGS Flags);
```

#### Behavior

The debug controller selects the GPU-based validation checks for devices subsequently created from its configuration.

#### Parameters

[`Flags`](#d3d12-gpu-based-validation-flags)

Specifies the level of GPU-based validation to perform at runtime.

#### Return values

None

#### Context

Devices subsequently created from this controller's configuration use the selected flags. See [Debug configuration](#debug-configuration).

<a id="id3d12debug3-setenablegpubasedvalidation"></a>

### ID3D12Debug3::SetEnableGPUBasedValidation

#### Declaration

```cpp
void SetEnableGPUBasedValidation(BOOL Enable);
```

#### Behavior

This method enables or disables GPU-based validation (GBV) before creating a device with the debug layer enabled.

#### Parameters

`Enable`

TRUE to enable GPU-based validation, otherwise FALSE.

#### Return values

None

#### Context

Devices use the GPU-based validation settings selected at creation. See [Debug configuration](#debug-configuration).

For more information, see [Using D3D12 Debug Layer GPU-based validation](#gpu-based-validation).

<a id="id3d12debug3-setenablesynchronizedcommandqueuevalidation"></a>

### ID3D12Debug3::SetEnableSynchronizedCommandQueueValidation

#### Declaration

```cpp
void SetEnableSynchronizedCommandQueueValidation(BOOL Enable);
```

#### Behavior

Enables or disables dependent command queue synchronization when using a D3D12 device with the debug layer enabled.

#### Parameters

`Enable`

TRUE to enable Dependent Command Queue Synchronization, otherwise FALSE.

#### Return values

None

#### Context

The debug layer uses the same synchronization and resource state tracking behavior described for [ID3D12Debug1::SetEnableSynchronizedCommandQueueValidation](#id3d12debug1-setenablesynchronizedcommandqueuevalidation).

<a id="id3d12debug3-setgpubasedvalidationflags"></a>

### ID3D12Debug3::SetGPUBasedValidationFlags

#### Declaration

```cpp
void SetGPUBasedValidationFlags(D3D12_GPU_BASED_VALIDATION_FLAGS Flags);
```

#### Behavior

The debug controller selects the GPU-based validation checks for devices subsequently created from its configuration.

#### Parameters

[`Flags`](#d3d12-gpu-based-validation-flags)

Specifies the level of GPU-based validation to perform at runtime.

#### Return values

None

#### Context

Devices subsequently created from this controller's configuration use the selected flags. See [Debug configuration](#debug-configuration).

<a id="id3d12debug4-disabledebuglayer"></a>

### ID3D12Debug4::DisableDebugLayer

#### Declaration

```cpp
void DisableDebugLayer();
```

#### Behavior

The debug controller disables the debug layer for subsequent device creation. See [Debug configuration](#debug-configuration).

#### Return values

None

<a id="id3d12debug5-setenableautoname"></a>

### ID3D12Debug5::SetEnableAutoName

#### Declaration

```cpp
void SetEnableAutoName(BOOL Enable);
```

#### Behavior

The debug controller enables or disables automatic object naming.

#### Parameters

`Enable`

Set to TRUE to enable auto-naming, FALSE to disable

#### Return values

None

#### Context

When developers enable automatic naming, the runtime generates a descriptive name for every nameable D3D12 object for use in debug and DRED output. The debug layer reports the generated name only if the object is still unnamed when it produces the output.

Generated names need not be unique. The runtime can include the locally unique identifier (LUID) assigned to each `ID3D12DeviceChild` at creation in the generated name. Developers can retrieve this identifier with `ID3D12Object::GetPrivateData` using `WKPDID_D3D12UniqueObjectId`.

Developers should still assign meaningful names with [ID3D12Object::SetName](#id3d12object-setname).

Developers should consider the cost of generating names for every nameable object before enabling this option in retail applications. The runtime keeps generated names internal and exposes no API for retrieving them.

Developers can also control automatic naming with [d3dconfig.exe](https://devblogs.microsoft.com/directx/d3dconfig-a-new-tool-to-manage-directx-control-panel-settings/).

<a id="id3d12debug6-setforcelegacybarriervalidation"></a>

### ID3D12Debug6::SetForceLegacyBarrierValidation

#### Declaration

```cpp
void SetForceLegacyBarrierValidation(BOOL Enable);
```

#### Behavior

The debug controller selects whether the debug layer uses legacy resource state validation for legacy barriers.

#### Parameters

`Enable`

Set to `TRUE` to force the legacy validation path or `FALSE` to use the default path. The controller defaults to `FALSE`. Configure this option before creating the device. See [legacy and enhanced barriers](synchronization.md).

#### Return values

None.

<a id="id3d12debug7-setenabledriverreportedmessages"></a>

### ID3D12Debug7::SetEnableDriverReportedMessages

#### Declaration

```cpp
void SetEnableDriverReportedMessages(BOOL Enable);
```

#### Behavior

When the debug layer is enabled and the driver supports reporting messages, the runtime can forward driver messages to the device [info queue](#debug-messages). This option corresponds to `D3D12_DEVICE_FLAG_DRIVER_REPORTED_MESSAGES_ENABLED`.

If the app calls `SetEnableDriverReportedMessages` multiple times prior to `D3D12CreateDevice` returning, the most recent value wins. The setting is then fixed for the lifetime of that device. Toggle changes made after `D3D12CreateDevice` returns have no effect on already-created devices.

#### Parameters

`Enable`

Set to `TRUE` to request driver messages or `FALSE` to disable them. Configure this option before creating the device.

#### Return values

None.

<a id="d3d12-gpu-based-validation-flags"></a>

### D3D12_GPU_BASED_VALIDATION_FLAGS

The debug controller uses these flags to select which checks GPU-based validation performs.

#### Declaration

```cpp
typedef enum D3D12_GPU_BASED_VALIDATION_FLAGS {
  D3D12_GPU_BASED_VALIDATION_FLAGS_NONE = 0,
  D3D12_GPU_BASED_VALIDATION_FLAGS_DISABLE_STATE_TRACKING = 0x1
} D3D12_GPU_BASED_VALIDATION_FLAGS;
```

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_GPU_BASED_VALIDATION_FLAGS_NONE` | The debug layer validates resource states, descriptors, and descriptor tables. |
| `D3D12_GPU_BASED_VALIDATION_FLAGS_DISABLE_STATE_TRACKING` | The debug layer skips resource state validation to reduce validation overhead. It still validates descriptors and descriptor heaps. |

<a id="instrumentation-validation-controls"></a>

## Tool instrumentation and runtime validation controls

<a id="api-id3d12tools-enableshaderinstrumentation"></a>

### ID3D12Tools::EnableShaderInstrumentation

#### Declaration

```cpp
void EnableShaderInstrumentation(
    BOOL bEnable);
```

#### Behavior

This method enables tools such as PIX to instrument shaders. Shader instrumentation enables API callers to access otherwise-reserved bind points in the root signature.

The setting is part of the associated device creation configuration and applies to devices created after it changes.

#### Parameters

`bEnable`

Selects enabled/disabled. This tools-only method requires developer mode.

#### Return values

Returns no value.

<a id="api-id3d12tools-shaderinstrumentationenabled"></a>

### ID3D12Tools::ShaderInstrumentationEnabled

#### Declaration

```cpp
BOOL ShaderInstrumentationEnabled();
```

#### Behavior

Determines whether shader instrumentation is enabled.

Returns the associated configuration's shader instrumentation setting.

#### Return values

Returns `TRUE` if shader instrumentation is enabled in the associated configuration, otherwise `FALSE`.

<a id="api-id3d12runtimevalidationcontrol-disablefailuresfromstrictervalidationinapplocalruntime"></a>

### ID3D12RuntimeValidationControl::DisableFailuresFromStricterValidationInAppLocalRuntime

#### Declaration

```cpp
void DisableFailuresFromStricterValidationInAppLocalRuntime(
    BOOL bDisable);
```

#### Behavior

Sets the configuration's compatibility control for failures caused by stricter validation in an app-local runtime. It does not disable all validation. Changing the setting does not change existing devices.

Updated D3D12 versions in the Windows OS must maintain permanent backwards compatibility because it is impossible to enumerate which applications depend on missed validation. As we discover validation holes, we patch them in redistributable versions of D3D12. If a customer updates to a new D3D12 redist and encounters new errors, and cannot make the changes to satisfy validation, this escape hatch can be used to restore legacy validation.

#### Parameters

`bDisable`

`TRUE` to disable these failures, or `FALSE` to leave them enabled. Set it before creating the devices that are intended to use it.

#### Return values

Returns no value.

<a id="api-id3d12runtimevalidationcontrol-failuresfromstrictervalidationinapplocalruntimedisabled"></a>

### ID3D12RuntimeValidationControl::FailuresFromStricterValidationInAppLocalRuntimeDisabled

#### Declaration

```cpp
BOOL FailuresFromStricterValidationInAppLocalRuntimeDisabled();
```

#### Behavior

Queries that configuration's stricter-validation compatibility setting.

#### Return values

Returns BOOL for the configured setting.

<a id="gpu-based-validation"></a>

## GPU-based validation execution and output

### Purpose of GPU-based validation

The debug layer uses GPU-based validation to detect:

- Use of uninitialized or incompatible descriptors in a shader.
- Use of descriptors referencing deleted resources in a shader.
- Errors in resource state promotion and decay.
- Indexing beyond the end of the descriptor heap in a shader.
- Shader accesses of resources in incompatible state.
- Use of uninitialized or incompatible samplers in a shader.

The debug layer patches shaders to add validation. The patched shaders inspect root arguments and resources accessed during execution and report errors to a log buffer. The debug layer also injects extra operations and dispatches into application command lists to validate and track resource state changes on the GPU timeline.

The debug layer emulates COPY command lists with COMPUTE command lists so that it can execute validation shaders. The GPU may perform copies differently under this emulation. Applications receive the same copy results and still see COPY command lists, which the debug layer validates as such.

For indirect `DispatchRays` commands, the device [shader table settings](#d3d12-debug-device-gpu-based-validation-shader-table-settings) control the space available to expand shader tables.

### Debug output

The debug layer reports GPU-based validation errors after the GPU finishes work submitted through [ExecuteCommandLists](execution.md#execute-command-lists). Developers may receive these messages asynchronously with CPU validation messages. They can wait after submission to synchronize the debug output.

The debug layer includes the shader location, current draw or dispatch count, and identities of related objects, such as the command list, queue, and pipeline state object, in its messages.

<a id="object-scoped-validation"></a>

## Object-scoped validation and live object reporting

Debug device, debug command list and debug command queue interfaces configure or inspect the debug layer associated with the corresponding D3D12 object. These controls are distinct from the [debug controller startup options](#debug-configuration). They can not enable GPU-based validation on a device that was created without it.

Be aware, the first revision of some of these interfaces was done incorrectly: `ID3D12DebugDevice1` and `ID3D12DebugCommandList1` derive directly from `IUnknown`, rather than from the unnumbered debug interfaces. Subsequent revisions attempted to resolve this: `ID3D12DebugDevice2` derives from `ID3D12DebugDevice`, `ID3D12DebugCommandList2` derives from `ID3D12DebugCommandList`, and `ID3D12DebugCommandList3` derives from `ID3D12DebugCommandList2`. `ID3D12DebugCommandQueue1` derives from `ID3D12DebugCommandQueue`.

<a id="object-debug-features"></a>

### Optional debug features

<a id="d3d12-debug-feature"></a>

```cpp
typedef enum D3D12_DEBUG_FEATURE
{
    D3D12_DEBUG_FEATURE_NONE = 0x00,
    D3D12_DEBUG_FEATURE_ALLOW_BEHAVIOR_CHANGING_DEBUG_AIDS = 0x01,
    D3D12_DEBUG_FEATURE_CONSERVATIVE_RESOURCE_STATE_TRACKING = 0x02,
    D3D12_DEBUG_FEATURE_DISABLE_VIRTUALIZED_BUNDLES_VALIDATION = 0x04,
    D3D12_DEBUG_FEATURE_EMULATE_WINDOWS7 = 0x08,
} D3D12_DEBUG_FEATURE;
```

| Flag | Meaning |
|---|---|
| `D3D12_DEBUG_FEATURE_NONE` | The default. No optional Debug Layer features. |
| `D3D12_DEBUG_FEATURE_ALLOW_BEHAVIOR_CHANGING_DEBUG_AIDS` | The Debug Layer is allowed to deliberately change functional behavior of an application in order to help identify potential errors. By default, the Debug Layer allows most invalid API usage to run the natural course. |
| `D3D12_DEBUG_FEATURE_CONSERVATIVE_RESOURCE_STATE_TRACKING` | When GPU-based validation is disabled, the debug layer checks resource states for bound CBV, SRV, and UAV root descriptors while recording draw and dispatch commands. It assumes the shader accesses those resources, so it may report state errors for resources the shader never accesses. |
| `D3D12_DEBUG_FEATURE_DISABLE_VIRTUALIZED_BUNDLES_VALIDATION` | Disables validation of bundle commands by virtually injecting checks into the calling command list validation paths. |
| `D3D12_DEBUG_FEATURE_EMULATE_WINDOWS7` | Historical Windows 7 emulation feature bit. |

The ordinary device feature mask default is `D3D12_DEBUG_FEATURE_NONE`. The historical `EMULATE_WINDOWS7` bit is declared, but setting it through the device feature flags parameter is rejected with `E_INVALIDARG`.

GPU-based validation requires virtualized-bundle validation: attempting to set `DISABLE_VIRTUALIZED_BUNDLES_VALIDATION` while GPU-based validation is enabled produces a diagnostic and leaves that bit clear. Read back the effective mask with the feature flags parameter getter.

The deprecated device/list feature mask methods below do not set or query these typed settings. Their current behavior is a no-op setter and a `NONE` getter; earlier mutating descriptions are retained only as history.

<a id="object-debug-parameters"></a>

### Debug parameters

<a id="d3d12-debug-device-parameter-type"></a>

```cpp
typedef enum D3D12_DEBUG_DEVICE_PARAMETER_TYPE
{
    D3D12_DEBUG_DEVICE_PARAMETER_FEATURE_FLAGS,
    D3D12_DEBUG_DEVICE_PARAMETER_GPU_BASED_VALIDATION_SETTINGS,
    D3D12_DEBUG_DEVICE_PARAMETER_GPU_SLOWDOWN_PERFORMANCE_FACTOR,
    D3D12_DEBUG_DEVICE_PARAMETER_BYTECODE_VALIDATION_MODE,
    D3D12_DEBUG_DEVICE_PARAMETER_GPU_BASED_VALIDATION_SHADER_TABLE_SETTINGS
} D3D12_DEBUG_DEVICE_PARAMETER_TYPE;
```

| Selector | Meaning |
|---|---|
| `D3D12_DEBUG_DEVICE_PARAMETER_FEATURE_FLAGS` | Indicates *pData* points to a [D3D12_DEBUG_FEATURE](#d3d12-debug-feature) value. |
| `D3D12_DEBUG_DEVICE_PARAMETER_GPU_BASED_VALIDATION_SETTINGS` | Indicates *pData* points to a [D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SETTINGS](#d3d12-debug-device-gpu-based-validation-settings) structure. |
| `D3D12_DEBUG_DEVICE_PARAMETER_GPU_SLOWDOWN_PERFORMANCE_FACTOR` | Indicates *pData* points to a [D3D12_DEBUG_DEVICE_GPU_SLOWDOWN_PERFORMANCE_FACTOR](#d3d12-debug-device-gpu-slowdown-performance-factor) structure. |
| `D3D12_DEBUG_DEVICE_PARAMETER_BYTECODE_VALIDATION_MODE` | Indicates *pData* points to a [D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_MODE](#d3d12-debug-device-bytecode-validation-mode) value. |
| `D3D12_DEBUG_DEVICE_PARAMETER_GPU_BASED_VALIDATION_SHADER_TABLE_SETTINGS` | `pData` points to a [`D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SHADER_TABLE_SETTINGS`](#d3d12-debug-device-gpu-based-validation-shader-table-settings) value. |

<a id="d3d12-debug-command-list-parameter-type"></a>

```cpp
typedef enum D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE
{
    D3D12_DEBUG_COMMAND_LIST_PARAMETER_GPU_BASED_VALIDATION_SETTINGS,
} D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE;
```

| Selector | Meaning |
|---|---|
| `D3D12_DEBUG_COMMAND_LIST_PARAMETER_GPU_BASED_VALIDATION_SETTINGS` | Indicates the parameter is type [D3D12_DEBUG_COMMAND_LIST_GPU_BASED_VALIDATION_SETTINGS](#d3d12-debug-command-list-gpu-based-validation-settings). |

| Scope and selector | Payload and exact `DataSize` |
| --- | --- |
| Device: `D3D12_DEBUG_DEVICE_PARAMETER_FEATURE_FLAGS` | `D3D12_DEBUG_FEATURE`, `sizeof(D3D12_DEBUG_FEATURE)` (4 bytes) |
| Device: `D3D12_DEBUG_DEVICE_PARAMETER_GPU_BASED_VALIDATION_SETTINGS` | `D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SETTINGS`, `sizeof(D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SETTINGS)` (12 bytes) |
| Device: `D3D12_DEBUG_DEVICE_PARAMETER_GPU_SLOWDOWN_PERFORMANCE_FACTOR` | `D3D12_DEBUG_DEVICE_GPU_SLOWDOWN_PERFORMANCE_FACTOR`, `sizeof(D3D12_DEBUG_DEVICE_GPU_SLOWDOWN_PERFORMANCE_FACTOR)` (4 bytes) |
| Device: `D3D12_DEBUG_DEVICE_PARAMETER_BYTECODE_VALIDATION_MODE` | `D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_MODE`, `sizeof(D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_MODE)` (4 bytes) |
| Device: `D3D12_DEBUG_DEVICE_PARAMETER_GPU_BASED_VALIDATION_SHADER_TABLE_SETTINGS` | `D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SHADER_TABLE_SETTINGS`, `sizeof(D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SHADER_TABLE_SETTINGS)` (8 bytes) |
| Command list: `D3D12_DEBUG_COMMAND_LIST_PARAMETER_GPU_BASED_VALIDATION_SETTINGS` | `D3D12_DEBUG_COMMAND_LIST_GPU_BASED_VALIDATION_SETTINGS`, `sizeof(D3D12_DEBUG_COMMAND_LIST_GPU_BASED_VALIDATION_SETTINGS)` (4 bytes) |

All five device selectors and the command list selector support both setting and getting: the setter copies the complete input payload and the getter must copy the complete current payload to application memory. `pData` must point to readable input storage for a setter or writable output storage for a getter, for the duration of the call. The layer does not retain the application's payload pointer. `DataSize` must equal the selected payload size, not merely be large enough.

A null output/zero-size call is not a supported size query. An unrecognized selector or an incorrect `DataSize`, whether too small or too large, returns `E_INVALIDARG`. A successful operation returns `S_OK`. No failure-output initialization is promised. Device settings affect the associated device, not other devices or process-global startup configuration. Command list settings affect the associated recording and are restored to defaults by `Reset`.

<a id="object-gbv-settings"></a>

### Validation payloads and patch settings

#### D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_MODE

<a id="d3d12-debug-device-bytecode-validation-mode"></a>

```cpp
typedef enum D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_MODE
{
    D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_DISABLED,
    D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_WHEN_HASH_BYPASSED,
    D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_ALL_BYTECODE,
    D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_MODE_DEFAULT =
        D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_WHEN_HASH_BYPASSED
} D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_MODE;
```

`D3D12_DEBUG_DEVICE_BYTECODE_VALIDATION_MODE` is a 4-byte enum payload. `DISABLED` (0) disables the layer's bytecode validation policy; `WHEN_HASH_BYPASSED` (1) selects validation when the normal bytecode hash check is bypassed; `ALL_BYTECODE` (2) requests validation for all bytecode reaching that policy. `MODE_DEFAULT` aliases `WHEN_HASH_BYPASSED`. The device default is `MODE_DEFAULT`.

The setter accepts those three mode values. Other mode values return `E_INVALIDARG`. This changes the associated device's validation policy for subsequent validation calls, not previously created shader objects.

#### D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SETTINGS

<a id="d3d12-debug-device-gpu-based-validation-settings"></a>

```cpp
typedef struct D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SETTINGS
{
    UINT MaxMessagesPerCommandList;
    D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE DefaultShaderPatchMode;
    D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAGS PipelineStateCreateFlags;
} D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SETTINGS;
```

`MaxMessagesPerCommandList`

Specifies a UINT that limits the number of messages that can be stored in the GPU-Based Validation message log. The default value is 1024. Since many identical errors can be produced in a single Draw/Dispatch call it may be useful to increase this number. Note this can become a memory burden if a large number of command lists are used as there is a committed message log per command list.

`DefaultShaderPatchMode`

Specifies the [D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE](#d3d12-gpu-based-validation-shader-patch-mode) that GPU-Based Validation uses when injecting validation code into shaders, except when overridden by per command list GPU-Based Validation settings (see [D3D12_DEBUG_COMMAND_LIST_GPU_BASED_VALIDATION_SETTINGS](#d3d12-debug-command-list-gpu-based-validation-settings)). The default value is D3D12\_GPU\_BASED\_VALIDATION\_SHADER\_PATCH\_MODE\_UNGUARDED\_VALIDATION.

`PipelineStateCreateFlags`

Specifies one of the [D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAGS](#d3d12-gpu-based-validation-pipeline-state-create-flags) that indicates how GPU-Based Validation handles patching pipeline states. The default value is D3D12\_GPU\_BASED\_VALIDATION\_PIPELINE\_STATE\_CREATE\_FLAG\_NONE.

Point to an object using this structure with the *pData* member of [ID3D12DebugDevice1::SetDebugParameter](#id3d12debugdevice1-setdebugparameter) to configure device-wide GPU-Based Validation settings.

Individual command lists can override the default shader patch mode using [ID3D12DebugCommandList1::SetDebugParameter](#id3d12debugcommandlist1-setdebugparameter).

`MaxMessagesPerCommandList` limits the GPU-based validation log for each command list. It is independent of the [info queue message count limit](#id3d12infoqueue-setmessagecountlimit).

#### D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SHADER_TABLE_SETTINGS

<a id="d3d12-debug-device-gpu-based-validation-shader-table-settings"></a>

```cpp
typedef struct D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SHADER_TABLE_SETTINGS
{
    UINT64 ShaderTableExpansionBytesPerIndirectDispatchRays;
} D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SHADER_TABLE_SETTINGS;
```

##### Members

`ShaderTableExpansionBytesPerIndirectDispatchRays`

The number of bytes that [GPU-based validation](#gpu-based-validation) budgets for shader table expansion per indirect `DispatchRays` command. The initial value is zero, which selects 20 MiB per command. For `ExecuteIndirect`, the layer multiplies the per-command budget by `MaxCommandCount` to determine the total capacity.

#### D3D12_DEBUG_COMMAND_LIST_GPU_BASED_VALIDATION_SETTINGS

<a id="d3d12-debug-command-list-gpu-based-validation-settings"></a>

```cpp
typedef struct D3D12_DEBUG_COMMAND_LIST_GPU_BASED_VALIDATION_SETTINGS
{
    D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE ShaderPatchMode;
} D3D12_DEBUG_COMMAND_LIST_GPU_BASED_VALIDATION_SETTINGS;
```

`ShaderPatchMode`

Specifies a [D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE](#d3d12-gpu-based-validation-shader-patch-mode) that overrides the default device-level shader patch mode (see [ID3D12DebugDevice1::SetDebugParameter](#id3d12debugdevice1-setdebugparameter)). By default this value is initialized to the *DefaultShaderPatchMode* assigned to the device (see [D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SETTINGS](#d3d12-debug-device-gpu-based-validation-settings)).

Point to an object using this structure with the *pData* member of [ID3D12DebugCommandList1::SetDebugParameter](#id3d12debugcommandlist1-setdebugparameter) to configure per command list GPU-Based Validation settings.

#### D3D12_DEBUG_DEVICE_GPU_SLOWDOWN_PERFORMANCE_FACTOR

<a id="d3d12-debug-device-gpu-slowdown-performance-factor"></a>

```cpp
typedef struct D3D12_DEBUG_DEVICE_GPU_SLOWDOWN_PERFORMANCE_FACTOR
{
    FLOAT SlowdownFactor;
} D3D12_DEBUG_DEVICE_GPU_SLOWDOWN_PERFORMANCE_FACTOR;
```

`SlowdownFactor`

Specifies the amount of slowdown artificially applied, as a factor of the nominal time for the fence to signal. The default value is 0.

The SlowdownFactor is applied by artificially delaying the time it takes for a fence to signal. When SlowdownFactor is non-zero, the time taken for a fence to signal is approximately 1.0 + SlowdownFactor times the length of the nominal timing.

Negative values, including negative infinity, are invalid and return `E_INVALIDARG`. Zero, including negative zero, disables artificial slowdown; one requests approximately twice the nominal fence signal time.

#### Shader patch selection and pipeline state creation

Device GPU-based validation settings supply the default shader patch mode for command list creation and reset. A list override changes that list's patch mode. A [command list reset](execution.md#list-reset) resamples the device default. Use [ID3D12DebugCommandList1::SetDebugParameter](#id3d12debugcommandlist1-setdebugparameter) or [ID3D12DebugCommandList2::SetDebugParameter](#id3d12debugcommandlist2-setdebugparameter) to set a per-list override before recording the draw or dispatch operations to which it is intended to apply. A setting change does not retroactively patch previously recorded operations.

`PipelineStateCreateFlags` control work performed when pipeline state objects are created, rather than retroactively recreating existing objects. The per-list mode selects the corresponding patched variant used for subsequent recording. When GPU-based validation state tracking is disabled, a device request for `STATE_TRACKING_ONLY` is diagnosed and normalized to `NONE`.

#### D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE

<a id="d3d12-gpu-based-validation-shader-patch-mode"></a>

```cpp
typedef enum D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE
{
    D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE_NONE,
    D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE_STATE_TRACKING_ONLY,
    D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE_UNGUARDED_VALIDATION,
    D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE_GUARDED_VALIDATION,
    NUM_D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODES
} D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE;
```

| Value | Meaning |
|---|---|
| `D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE_NONE` | No shader patching is to be done. This will retain the original shader bytecode. Can lead to errors in some of the GPU-Based Validation state tracking as the unpatched shader may still change resource state (see [Common state promotion](synchronization.md#legacy-common-state-promotion)) but the promotion will be untracked without patching the shader. This can improve performance but no validation will be performed and may also lead to misleading GPU-Based Validation errors. Use this mode very carefully. |
| `D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE_STATE_TRACKING_ONLY` | Shaders can be patched with resource state tracking code but no validation. This may improve performance but no validation will be performed. |
| `D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE_UNGUARDED_VALIDATION` | The default. Shaders are patched with validation code but erroneous instructions will still be executed. |
| `D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODE_GUARDED_VALIDATION` | Shaders are patched with validation code and erroneous instructions are skipped in execution. This can help avoid crashes or device removal. |
| `NUM_D3D12_GPU_BASED_VALIDATION_SHADER_PATCH_MODES` | Unused, simply the count of the number of modes. |

This enum is used by the [D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SETTINGS](#d3d12-debug-device-gpu-based-validation-settings) structure.

#### D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAGS

<a id="d3d12-gpu-based-validation-pipeline-state-create-flags"></a>

```cpp
typedef enum D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAGS
{
    D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAG_NONE = 0x00,
    D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAG_FRONT_LOAD_CREATE_TRACKING_ONLY_SHADERS = 0x01,
    D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAG_FRONT_LOAD_CREATE_UNGUARDED_VALIDATION_SHADERS = 0x02,
    D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAG_FRONT_LOAD_CREATE_GUARDED_VALIDATION_SHADERS = 0x04,
    D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAGS_VALID_MASK = 0x07
} D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAGS;
```

| Value | Meaning |
|---|---|
| `D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAG_NONE` | This is the default value. Indicates no patching of pipeline states should be done during PSO creation. Instead PSOs are patched on first use in a command list. This can help to reduce the up-front cost of PSO creation but may instead slow down command list recording until a steady-state is reached. |
| `D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAG_FRONT_LOAD_CREATE_TRACKING_ONLY_SHADERS` | Indicates that state-tracking GPU-Based Validation PSOs should be created along with the original PSO at create time. |
| `D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAG_FRONT_LOAD_CREATE_UNGUARDED_VALIDATION_SHADERS` | Indicates that unguarded GPU-Based Validation PSOs should be created along with the original PSO at create time. |
| `D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAG_FRONT_LOAD_CREATE_GUARDED_VALIDATION_SHADERS` | Indicates that guarded GPU-Based Validation PSOs should be created along with the original PSO at create time. |
| `D3D12_GPU_BASED_VALIDATION_PIPELINE_STATE_CREATE_FLAGS_VALID_MASK` | Internal use only. |

This enum is used by the [D3D12_DEBUG_DEVICE_GPU_BASED_VALIDATION_SETTINGS](#d3d12-debug-device-gpu-based-validation-settings) structure.

Generally speaking most application developers are likely to leave this parameter unchanged. However, if the overhead of deferring patched PSO creation is suspected to be too much of a performance problem, then developers should consider changing this setting.

The front-load flags can be combined. Applications must not use undeclared patch modes or reserved pipeline create bits. The parameter methods check the selector and payload size, but need not reject every invalid payload field.

Guarded validation changes execution of erroneous instructions. It is not a guarantee that invalid work cannot remove the device. `NONE` and `STATE_TRACKING_ONLY` reduce or omit shader validation, and do not establish correctness of unreported work.

<a id="object-device-controls"></a>
<a id="object-debug-control-methods"></a>

### Device debug parameters

<a id="id3d12debugdevice1-setdebugparameter"></a>

#### ID3D12DebugDevice1::SetDebugParameter

##### Declaration

```cpp
HRESULT SetDebugParameter(D3D12_DEBUG_DEVICE_PARAMETER_TYPE Type, const void *pData, UINT DataSize);
```

##### Behavior

Modifies the D3D12 optional device-wide Debug Layer settings.

##### Parameters

[`Type`](#d3d12-debug-device-parameter-type)

Specifies a [D3D12_DEBUG_DEVICE_PARAMETER_TYPE](#d3d12-debug-device-parameter-type) value that indicates which debug parameter data to set.

`pData`

[in] Debug parameter data to set.

`DataSize`

Size in bytes of the data pointed to by *pData*.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

See [debug parameters](#object-debug-parameters) and [validation payloads and patch settings](#object-gbv-settings).

<a id="id3d12debugdevice1-getdebugparameter"></a>

#### ID3D12DebugDevice1::GetDebugParameter

##### Declaration

```cpp
HRESULT GetDebugParameter(D3D12_DEBUG_DEVICE_PARAMETER_TYPE Type, void *pData, UINT DataSize);
```

##### Behavior

Gets optional device-wide Debug Layer settings.

##### Parameters

[`Type`](#d3d12-debug-device-parameter-type)

Specifies a [D3D12_DEBUG_DEVICE_PARAMETER_TYPE](#d3d12-debug-device-parameter-type) value that indicates which debug parameter data to get.

`pData`

[out] Points to the memory that will be filled with a copy of the debug parameter data. The interpretation of this data depends on the [D3D12_DEBUG_DEVICE_PARAMETER_TYPE](#d3d12-debug-device-parameter-type) given in the *Type* parameter.

`DataSize`

Size in bytes of the memory buffer pointed to by *pData*.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

See [debug parameters](#object-debug-parameters).

<a id="id3d12debugdevice2-setdebugparameter"></a>

#### ID3D12DebugDevice2::SetDebugParameter

##### Declaration

```cpp
HRESULT SetDebugParameter(D3D12_DEBUG_DEVICE_PARAMETER_TYPE Type, const void *pData, UINT DataSize);
```

##### Behavior

Modifies the D3D12 optional device-wide Debug Layer settings.

##### Parameters

[`Type`](#d3d12-debug-device-parameter-type)

Specifies a [D3D12_DEBUG_DEVICE_PARAMETER_TYPE](#d3d12-debug-device-parameter-type) value that indicates which debug parameter data to set.

`pData`

[in] Debug parameter data to set.

`DataSize`

Size in bytes of the data pointed to by *pData*.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

See [debug parameters](#object-debug-parameters) and [validation payloads and patch settings](#object-gbv-settings).

<a id="id3d12debugdevice2-getdebugparameter"></a>

#### ID3D12DebugDevice2::GetDebugParameter

##### Declaration

```cpp
HRESULT GetDebugParameter(D3D12_DEBUG_DEVICE_PARAMETER_TYPE Type, void *pData, UINT DataSize);
```

##### Behavior

Gets optional device-wide Debug Layer settings.

##### Parameters

[`Type`](#d3d12-debug-device-parameter-type)

Specifies a [D3D12_DEBUG_DEVICE_PARAMETER_TYPE](#d3d12-debug-device-parameter-type) value that indicates which debug parameter data to get.

`pData`

[out] Points to the memory that will be filled with a copy of the debug parameter data. The interpretation of this data depends on the [D3D12_DEBUG_DEVICE_PARAMETER_TYPE](#d3d12-debug-device-parameter-type) given in the *Type* parameter.

`DataSize`

Size in bytes of the memory buffer pointed to by *pData*.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

See [debug parameters](#object-debug-parameters).

### Command list debug parameters

<a id="id3d12debugcommandlist1-setdebugparameter"></a>

#### ID3D12DebugCommandList1::SetDebugParameter

##### Declaration

```cpp
HRESULT SetDebugParameter(D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE Type, const void *pData, UINT DataSize);
```

##### Behavior

Modifies optional Debug Layer settings of a command list.

##### Parameters

[`Type`](#d3d12-debug-command-list-parameter-type)

Specifies a [D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE](#d3d12-debug-command-list-parameter-type) value that indicates which debug parameter data to set.

`pData`

[in] Pointer to debug parameter data to set. The interpretation of this data depends on the [D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE](#d3d12-debug-command-list-parameter-type) given in the *Type* parameter.

`DataSize`

Specifies the size in bytes of the debug parameter *pData*.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

##### Context

Certain debug behaviors of D3D12 Debug Layer can be modified by setting debug parameters.

**ID3D12DebugCommandList1::SetDebugParameter** only impacts debug settings for the associated command list. For device-wide debug parameters see the [ID3D12DebugDevice1::SetDebugParameter](#id3d12debugdevice1-setdebugparameter) method.

Resetting a command list restores the debug parameters to the default values. This is because a command list reset is treated as equivalent to creating a new command list.

See [debug parameters](#object-debug-parameters) and [validation payloads and patch settings](#object-gbv-settings).

<a id="id3d12debugcommandlist1-getdebugparameter"></a>

#### ID3D12DebugCommandList1::GetDebugParameter

##### Declaration

```cpp
HRESULT GetDebugParameter(D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE Type, void *pData, UINT DataSize);
```

##### Behavior

Gets optional Command List Debug Layer settings.

##### Parameters

[`Type`](#d3d12-debug-command-list-parameter-type)

Specifies a [D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE](#d3d12-debug-command-list-parameter-type) value that determines which debug parameter data to copy to the memory pointed to by *pData*.

`pData`

[out] Points to the memory that will be filled with a copy of the debug parameter data. The interpretation of this data depends on the [D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE](#d3d12-debug-command-list-parameter-type) given in the *Type* parameter.

`DataSize`

Size in bytes of the memory buffer pointed to by *pData*.

##### Return values

Returns [`S_OK`](devices-and-capabilities.md#api-result-codes) if successful, otherwise `E_INVALIDARG`.

See [debug parameters](#object-debug-parameters).

<a id="id3d12debugcommandlist2-setdebugparameter"></a>

#### ID3D12DebugCommandList2::SetDebugParameter

##### Declaration

```cpp
HRESULT SetDebugParameter(D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE Type, const void *pData, UINT DataSize);
```

##### Behavior

Modifies optional Debug Layer settings of a command list.

##### Parameters

[`Type`](#d3d12-debug-command-list-parameter-type)

Specifies a [D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE](#d3d12-debug-command-list-parameter-type) value that indicates which debug parameter data to set.

`pData`

[in] Pointer to debug parameter data to set. The interpretation of this data depends on the [D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE](#d3d12-debug-command-list-parameter-type) given in the *Type* parameter.

`DataSize`

Specifies the size in bytes of the debug parameter *pData*.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

##### Context

Certain debug behaviors of D3D12 Debug Layer can be modified by setting debug parameters.

**ID3D12DebugCommandList2::SetDebugParameter** only impacts debug settings for the associated command list. For device-wide debug parameters see the [ID3D12DebugDevice1::SetDebugParameter](#id3d12debugdevice1-setdebugparameter) method.

Resetting a command list restores the debug parameters to the default values. This is because a command list reset is treated as equivalent to creating a new command list.

See [debug parameters](#object-debug-parameters) and [validation payloads and patch settings](#object-gbv-settings).

<a id="id3d12debugcommandlist2-getdebugparameter"></a>

#### ID3D12DebugCommandList2::GetDebugParameter

##### Declaration

```cpp
HRESULT GetDebugParameter(D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE Type, void *pData, UINT DataSize);
```

##### Behavior

Gets optional Command List Debug Layer settings.

##### Parameters

[`Type`](#d3d12-debug-command-list-parameter-type)

Specifies a [D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE](#d3d12-debug-command-list-parameter-type) value that determines which debug parameter data to copy to the memory pointed to by *pData*.

`pData`

[out] Points to the memory that will be filled with a copy of the debug parameter data. The interpretation of this data depends on the [D3D12_DEBUG_COMMAND_LIST_PARAMETER_TYPE](#d3d12-debug-command-list-parameter-type) given in the *Type* parameter.

`DataSize`

Size in bytes of the memory buffer pointed to by *pData*.

##### Return values

Returns [`S_OK`](devices-and-capabilities.md#api-result-codes) if successful, otherwise `E_INVALIDARG`.

See [debug parameters](#object-debug-parameters).

### Deprecated feature masks

<a id="id3d12debugdevice-setfeaturemask"></a>

#### ID3D12DebugDevice::SetFeatureMask

##### Declaration

```cpp
HRESULT SetFeatureMask(D3D12_DEBUG_FEATURE Mask);
```

##### Behavior

Deprecated. This method ignores `Mask`, changes no settings and returns `S_OK`. The debug layer emits a deprecated-API diagnostic. The [typed debug parameter control](#id3d12debugdevice2-setdebugparameter) is a distinct operation.

##### Parameters

`Mask`

Ignored.

##### Return values

`S_OK`.

<a id="id3d12debugdevice-getfeaturemask"></a>

#### ID3D12DebugDevice::GetFeatureMask

##### Declaration

```cpp
D3D12_DEBUG_FEATURE GetFeatureMask();
```

##### Behavior

Deprecated. This method returns `D3D12_DEBUG_FEATURE_NONE`. The debug layer emits a deprecated-API diagnostic. The [typed debug parameter control](#id3d12debugdevice2-getdebugparameter) is a distinct operation.

##### Return values

`D3D12_DEBUG_FEATURE_NONE`.

<a id="id3d12debugcommandlist-setfeaturemask"></a>

#### ID3D12DebugCommandList::SetFeatureMask

##### Declaration

```cpp
HRESULT SetFeatureMask(D3D12_DEBUG_FEATURE Mask);
```

##### Behavior

Deprecated. This method ignores `Mask`, changes no settings and returns `S_OK`. The debug layer emits a deprecated-API diagnostic. The [typed debug parameter control](#id3d12debugcommandlist2-setdebugparameter) is a distinct operation.

##### Parameters

`Mask`

Ignored.

##### Return values

`S_OK`.

<a id="id3d12debugcommandlist-getfeaturemask"></a>

#### ID3D12DebugCommandList::GetFeatureMask

##### Declaration

```cpp
D3D12_DEBUG_FEATURE GetFeatureMask();
```

##### Behavior

Deprecated. This method returns `D3D12_DEBUG_FEATURE_NONE`, not a readback of the typed parameter settings. The debug layer emits a deprecated-API diagnostic. The [typed debug parameter control](#id3d12debugcommandlist2-getdebugparameter) is a distinct operation.

##### Return values

`D3D12_DEBUG_FEATURE_NONE`.

<a id="object-resource-assertions"></a>

### Resource assertions

Resource assertions check the debug layer's tracked or assumed state, not the actual state in GPU memory. An assertion may establish a previously unknown validation assumption for later checks. It does not insert a transition or flush a cache.

`pResource` must identify a live resource belonging to the associated device. `Subresource` is a valid subresource index or `D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES` (`0xffffffff`) to assert all subresources. A null resource or out-of-range subresource is invalid. An assertion does not replace a required barrier, and a successful assertion does not make it safe to destroy an object that is still in use.

Command list assertions apply at their recording position. Queue assertions are ordered in the queue's diagnostic timeline. The CPU call does not wait for GPU completion. Each method links to the Synchronization section that defines the state, access or layout it checks and that section's limitations.

<a id="id3d12debugcommandlist-assertresourcestate"></a>

#### ID3D12DebugCommandList::AssertResourceState

##### Declaration

```cpp
BOOL AssertResourceState(ID3D12Resource* pResource, UINT Subresource, UINT State);
```

##### Behavior

Checks whether a resource, or subresource, is in a specified state, or not.

##### Parameters

`pResource`

[in] Specifies the [ID3D12Resource](resources.md#resource-storage) to check.

`Subresource`

The index of the subresource to check. This can be set to an index, or D3D12\_RESOURCE\_BARRIER\_ALL\_SUBRESOURCES.

`State`

Specifies the state to check for. This can be one or more D3D12\_RESOURCE\_STATES flags Or'ed together.

##### Return values

This method returns true if the resource or subresource is in the specified state, false otherwise.

`FALSE` also covers a null resource, invalid subresource index or unrecognized state bits.

This method has the same recording-point and assumed-state behavior as [`ID3D12DebugCommandList1::AssertResourceState`](#id3d12debugcommandlist1-assertresourcestate). See [legacy resource states](synchronization.md#legacy-resource-states).

<a id="id3d12debugcommandlist1-assertresourcestate"></a>

#### ID3D12DebugCommandList1::AssertResourceState

##### Declaration

```cpp
BOOL AssertResourceState(ID3D12Resource* pResource, UINT Subresource, UINT State);
```

##### Behavior

Validates that the given state matches the state of the subresource, assuming the state of the given subresource is known during recording of a command list (e.g. the resource was transitioned earlier in the same command list recording). If the state is not yet known this method sets the known state for further validation later in the same command list recording.

##### Parameters

`pResource`

[in] Specifies the [ID3D12Resource](resources.md#resource-storage) to check.

`Subresource`

The index of the subresource to check. This can be set to an index, or D3D12\_RESOURCE\_BARRIER\_ALL\_SUBRESOURCES.

`State`

Specifies the state to check for. This can be one or more [D3D12_RESOURCE_STATES](synchronization.md#legacy-resource-states) flags Or'ed together.

##### Return values

This method returns **true** if the tracked state of the resource or subresource matches the specified state, **false** otherwise.

##### Context

Since execution of command lists occurs sometime after recording, the state of a resource often cannot be known during command list recording. **AssertResourceState** gives an application developer the ability to impose an assumed state on a resource or subresource at a fixed recording point in a command list.

Often the state of a resource or subresource can either be known due to a previous barrier or inferred-by-use (for example, was used in an earlier call to [CopyBufferRegion](resource-operations.md#copybufferregion)) during command list recording. In such cases **AssertResourceState** can produce a debug message if the given state does not match the known or assumed state.

This API is for debug validation only and does not affect the actual runtime or GPU state of the resource.

`FALSE` also covers a null resource, invalid subresource index or unrecognized state bits.

See [legacy resource states](synchronization.md#legacy-resource-states).

<a id="id3d12debugcommandlist3-assertresourceaccess"></a>

#### ID3D12DebugCommandList3::AssertResourceAccess

##### Declaration

```cpp
void AssertResourceAccess(ID3D12Resource* pResource, UINT Subresource, D3D12_BARRIER_ACCESS Access);
```

##### Behavior

Asserts the specified [resource access](synchronization.md#debug-list-assert-access) in the command list validation model.

##### Parameters

`pResource`

Identifies the live resource to assert.

`Subresource`

Selects one subresource or `D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES` as defined in [Resource assertions](#object-resource-assertions).

`Access`

Specifies the asserted `D3D12_BARRIER_ACCESS` value or valid combination. [Barrier access](synchronization.md#barrier-access) defines the access bits and their compatibility.

##### Return values

None.

<a id="id3d12debugcommandlist3-asserttexturelayout"></a>

#### ID3D12DebugCommandList3::AssertTextureLayout

##### Declaration

```cpp
void AssertTextureLayout(ID3D12Resource* pResource, UINT Subresource, D3D12_BARRIER_LAYOUT Layout);
```

##### Behavior

Asserts the specified [texture layout](synchronization.md#debug-list-assert-layout) in the command list validation model.

##### Parameters

`pResource`

Identifies the live resource to assert.

`Subresource`

Selects one subresource or `D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES` as defined in [Resource assertions](#object-resource-assertions).

`Layout`

Specifies the asserted `D3D12_BARRIER_LAYOUT`. Buffers have no texture layout. A layout assertion on a buffer performs no layout check. [Barrier layouts](synchronization.md#barrier-layout) defines layout applicability.

##### Return values

None.

<a id="id3d12debugcommandqueue-assertresourcestate"></a>

#### ID3D12DebugCommandQueue::AssertResourceState

##### Declaration

```cpp
BOOL AssertResourceState(ID3D12Resource* pResource, UINT Subresource, UINT State);
```

##### Behavior

Checks whether a resource, or subresource, is in a specified state, or not.

##### Parameters

`pResource`

[in] Specifies the [ID3D12Resource](resources.md#resource-storage) to check.

`Subresource`

The index of the subresource to check. This can be set to an index, or D3D12\_RESOURCE\_BARRIER\_ALL\_SUBRESOURCES.

`State`

Specifies the state to check for. This can be one or more D3D12\_RESOURCE\_STATES flags Or'ed together.

##### Return values

This method returns true if the resource or subresource is in the specified state, false otherwise.

##### Context

This method is very similar to [ID3D12DebugCommandList::AssertResourceState](#id3d12debugcommandlist-assertresourcestate), however there are methods on the command queue that work directly with resources that might need to be monitored (for example [ID3D12CommandQueue::CopyTileMappings](resources.md#copy-tile-mappings)).

`FALSE` also covers a null resource, invalid subresource index or unrecognized state bits.

The assertion is ordered with queue operations in the queue's validation model, including resource uses performed directly by queue methods. See [legacy resource states](synchronization.md#legacy-resource-states).

<a id="id3d12debugcommandqueue1-assertresourceaccess"></a>

#### ID3D12DebugCommandQueue1::AssertResourceAccess

##### Declaration

```cpp
void AssertResourceAccess(ID3D12Resource* pResource, UINT Subresource, D3D12_BARRIER_ACCESS Access);
```

##### Behavior

Asserts the specified [resource access](synchronization.md#debug-queue-assert-access) in the command queue validation model.

##### Parameters

`pResource`

Identifies the live resource to assert.

`Subresource`

Selects one subresource or `D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES` as defined in [Resource assertions](#object-resource-assertions).

`Access`

Specifies the asserted `D3D12_BARRIER_ACCESS` value or valid combination. [Barrier access](synchronization.md#barrier-access) defines the access bits and their compatibility.

##### Return values

None.

<a id="id3d12debugcommandqueue1-asserttexturelayout"></a>

#### ID3D12DebugCommandQueue1::AssertTextureLayout

##### Declaration

```cpp
void AssertTextureLayout(ID3D12Resource* pResource, UINT Subresource, D3D12_BARRIER_LAYOUT Layout);
```

##### Behavior

Asserts the specified [texture layout](synchronization.md#debug-queue-assert-layout) in the command queue validation model.

##### Parameters

`pResource`

Identifies the live resource to assert.

`Subresource`

Selects one subresource or `D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES` as defined in [Resource assertions](#object-resource-assertions).

`Layout`

Specifies the asserted `D3D12_BARRIER_LAYOUT`. Buffers have no texture layout. A layout assertion on a buffer performs no layout check. [Barrier layouts](synchronization.md#barrier-layout) defines layout applicability.

##### Return values

None.

<a id="live-object-report-options"></a>

### Live object report options

<a id="d3d12-rldo-flags"></a>

```cpp
typedef enum D3D12_RLDO_FLAGS
{
    D3D12_RLDO_NONE = 0x0,
    D3D12_RLDO_SUMMARY = 0x1,
    D3D12_RLDO_DETAIL = 0x2,
    D3D12_RLDO_IGNORE_INTERNAL = 0x4,

} D3D12_RLDO_FLAGS;
```

| Flag | Meaning |
|---|---|
| `D3D12_RLDO_NONE` | No report. |
| `D3D12_RLDO_SUMMARY` | Obtain a summary about a live device object's lifetime. |
| `D3D12_RLDO_DETAIL` | Obtain detailed information about a live device object's lifetime. |
| `D3D12_RLDO_IGNORE_INTERNAL` | This flag indicates to ignore objects which have no external refcounts keeping them alive. D3D12 objects are printed using an external refcount and an internal refcount. Typically, all objects are printed. This flag means ignore the objects whose external refcount is 0, because the application is not responsible for keeping them alive. |

Developers can combine `D3D12_RLDO_SUMMARY` and `D3D12_RLDO_DETAIL` to request both reports.

`ReportLiveDeviceObjects` returns `S_OK` for valid flag combinations, including `D3D12_RLDO_NONE`. The method returns `E_INVALIDARG` if `Flags` contains bits outside `0x07`.

<a id="id3d12debugdevice-reportlivedeviceobjects"></a>

### ID3D12DebugDevice::ReportLiveDeviceObjects

#### Declaration

```cpp
HRESULT ReportLiveDeviceObjects(D3D12_RLDO_FLAGS Flags);
```

#### Behavior

Reports information about a device object's lifetime.

#### Parameters

[`Flags`](#d3d12-rldo-flags)

A value from the [D3D12_RLDO_FLAGS](#d3d12-rldo-flags) enumeration. This method uses the value in *Flags* to determine the amount of information to report about a device object's lifetime.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

See [live object report options](#live-object-report-options).

<a id="id3d12debugdevice1-reportlivedeviceobjects"></a>

### ID3D12DebugDevice1::ReportLiveDeviceObjects

#### Declaration

```cpp
HRESULT ReportLiveDeviceObjects(D3D12_RLDO_FLAGS Flags);
```

#### Behavior

Reports information about live objects belonging to the associated device.

#### Parameters

[`Flags`](#d3d12-rldo-flags)

A value from the [D3D12_RLDO_FLAGS](#d3d12-rldo-flags) enumeration. This method uses the value in *Flags* to determine the amount of information to report about a device object's lifetime.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

See [live object report options](#live-object-report-options).

<a id="gbv-diagnostic-snapshots"></a>

## GPU-based validation diagnostic snapshots

The `ID3D12GBVDiagnostics` methods are intended for tests that inspect the state GPU-based validation tracks for a resource. They require an available GBV diagnostic interface and
enabled, non-bypassed GPU-based validation. The three state queries also
require state tracking. They can perform GPU readback and wait for that
readback, but do not quiesce unrelated application producers automatically.
Tests must establish the completion/synchronization needed for the
data they intend to inspect.

The returned state data, resource hashes, and state database offsets are opaque GBV implementation details.

<a id="api-id3d12gbvdiagnostics-getgbventiresubresourcestatesdata"></a>

### ID3D12GBVDiagnostics::GetGBVEntireSubresourceStatesData

#### Declaration

```cpp
HRESULT GetGBVEntireSubresourceStatesData(
    ID3D12Resource* pResource,
    int *pData,
    UINT DataSize);
```

<a id="api-id3d12gbvdiagnostics-getgbvsubresourcestate"></a>

### ID3D12GBVDiagnostics::GetGBVSubresourceState

#### Declaration

```cpp
HRESULT GetGBVSubresourceState(
    ID3D12Resource* pResource,
    UINT Subresource,
    int *pData);
```

<a id="api-id3d12gbvdiagnostics-getgbvresourceuniformstate"></a>

### ID3D12GBVDiagnostics::GetGBVResourceUniformState

#### Declaration

```cpp
HRESULT GetGBVResourceUniformState(
    ID3D12Resource* pResource,
    int *pData);
```

<a id="api-id3d12gbvdiagnostics-getgbvresourceinfo"></a>

### ID3D12GBVDiagnostics::GetGBVResourceInfo

#### Declaration

```cpp
HRESULT GetGBVResourceInfo(
    ID3D12Resource* pResource,
    D3D12_RESOURCE_DESC* pResourceDesc,
    UINT32* pResourceHash,
    UINT32* pSubresourceStatesByteOffset);
```

<a id="debug-messages"></a>

## Debug message handling

`ID3D12InfoQueue` stores, retrieves, and filters debug messages. The queue consists of a message queue, an optional storage filter stack, and an optional retrieval filter stack.

### Context

To obtain a device’s info queue, call `IUnknown::QueryInterface` on the [device](devices-and-capabilities.md#ordinary-creation). The debug layer must be enabled through [`ID3D12Debug::EnableDebugLayer`](#id3d12debug-enabledebuglayer) for that operation to succeed.

To create a standalone info queue, pass `CLSID_D3D12InfoQueue` to [`D3D12GetInterface`](devices-and-capabilities.md#d3d12getinterface) or [`ID3D12DeviceFactory::GetConfigurationInterface`](devices-and-capabilities.md#id3d12devicefactory-getconfigurationinterface). The runtime forwards these requests to [`D3D12SDKLayersGetInterface`](#d3d12sdklayersgetinterface). If the runtime cannot load `D3D12SDKLayers.dll` or find the export, the lookup returns `DXGI_ERROR_SDK_COMPONENT_MISSING`.

[`D3D12CompilerGetInterface`](offline-compilation.md#d3d12compilergetinterface) creates a standalone queue directly when passed `CLSID_D3D12InfoQueue`.

<a id="d3d12sdklayersgetinterface"></a>

### D3D12SDKLayersGetInterface

#### Declaration

```cpp
HRESULT WINAPI D3D12SDKLayersGetInterface(
    REFCLSID rclsid,
    REFIID riid,
    void** ppvInterface);
```

#### Behavior

`D3D12SDKLayers.dll` exports this function. Each successful call creates a new info queue that is independent of any device.

#### Parameters

`rclsid`

Input. Specify `CLSID_D3D12InfoQueue`.

`riid`

Input. The IID of `IUnknown`, [`ID3D12InfoQueue`](#debug-messages) or [`ID3D12InfoQueue1`](#message-callbacks).

`ppvInterface`

Output. On success, the function writes a reference to the requested interface. The caller releases it with `IUnknown::Release`. On failure, the function writes a null pointer if storage was supplied.

#### Return values

The function returns `E_POINTER` if `ppvInterface` is null. With a non-null output pointer, it returns `E_NOINTERFACE` for an unsupported class. Once the queue is created, the function returns `S_OK` for a supported interface or `E_NOINTERFACE` for an unsupported interface.

The function returns `E_OUTOFMEMORY` for allocation failure. Other creation failures return a failing `HRESULT`.

<a id="infoqueue-scope"></a>

### Scope of the info queue

The device's `ID3D12InfoQueue` controls messages associated with that device/producer. A standalone queue holds only messages sent to it. Applications must not assume that storage, counters, filter stacks or callback delivery are process-wide settings. The callback mechanism supports multiple registrations without replacing another component's callback.

### Driver-reported messages

The device info queue receives driver messages when [driver reporting](#id3d12debug7-setenabledriverreportedmessages) is enabled and supported.

Apps filter or suppress driver-sourced messages as a class by the sentinel ID (`D3D12_MESSAGE_ID_DRIVER_REPORTED_MESSAGE`) through the normal `ID3D12InfoQueue::PushStorageFilter` path.

The runtime flushes driver-reported messages on an application thread from within `ExecuteCommandLists`, `Wait`, or queue destruction. The first two flush only for work the runtime has already observed to be complete. An application that submits work and then stops calling into that queue therefore may not observe its messages until another queue on the same device flushes, or until the queue is destroyed.

The runtime never waits for work to complete in order to flush. Completion is observed by polling a fence the runtime maintains on the queue. That fence advances only as the application signals the queue, so an application that submits work but never calls `ID3D12CommandQueue::Signal` may see no flush from that queue until it is destroyed.

The flush itself is device-wide rather than scoped to the queue that triggered it, so a flush issued from one queue is an opportunity for the driver to report messages for work on any queue, and an idle queue's messages can still reach the application through a different, active queue. Queue destruction flushes unconditionally, including for submissions the GPU has not finished; the driver may have nothing to report for those yet, and no further flush follows for that queue.

When the device is removed, the runtime flushes messages synchronously the first time it surfaces `DXGI_ERROR_DEVICE_REMOVED` (or related error) to the app. This device-removal flush is in addition to the regular flush points. It is invoked at most once per device.

<a id="infoqueue-types"></a>

### Message and filter types

#### D3D12_MESSAGE

A debug message in the info queue.

##### Declaration

<a id="d3d12-message"></a>

```cpp
typedef struct D3D12_MESSAGE {
  D3D12_MESSAGE_CATEGORY Category;
  D3D12_MESSAGE_SEVERITY Severity;
  D3D12_MESSAGE_ID       ID;
  const char             *pDescription;
  SIZE_T                 DescriptionByteLength;
} D3D12_MESSAGE;
```

##### Members

`Category`

The category of the message. See [D3D12_MESSAGE_CATEGORY](#d3d12-message-category).

`Severity`

The severity of the message. See [D3D12_MESSAGE_SEVERITY](#d3d12-message-severity).

`ID`

The ID of the message. See [D3D12_MESSAGE_ID](#d3d12-message-id).

`pDescription`

The message string.

`DescriptionByteLength`

The length of *pDescription*, in bytes.

#### D3D12_MESSAGE_CATEGORY

Specifies categories of debug messages. This will identify the category of a message when retrieving a message with [ID3D12InfoQueue::GetMessage](#id3d12infoqueue-getmessage) and when adding a message with [ID3D12InfoQueue::AddMessage](#id3d12infoqueue-addmessage). When creating an info queue filter, these values can be used to allow or deny any categories of messages to pass through the storage and retrieval filters.

##### Declaration

<a id="d3d12-message-category"></a>

```cpp
typedef enum D3D12_MESSAGE_CATEGORY {
  D3D12_MESSAGE_CATEGORY_APPLICATION_DEFINED = 0,
  D3D12_MESSAGE_CATEGORY_MISCELLANEOUS,
  D3D12_MESSAGE_CATEGORY_INITIALIZATION,
  D3D12_MESSAGE_CATEGORY_CLEANUP,
  D3D12_MESSAGE_CATEGORY_COMPILATION,
  D3D12_MESSAGE_CATEGORY_STATE_CREATION,
  D3D12_MESSAGE_CATEGORY_STATE_SETTING,
  D3D12_MESSAGE_CATEGORY_STATE_GETTING,
  D3D12_MESSAGE_CATEGORY_RESOURCE_MANIPULATION,
  D3D12_MESSAGE_CATEGORY_EXECUTION,
  D3D12_MESSAGE_CATEGORY_SHADER
} D3D12_MESSAGE_CATEGORY;
```

#### D3D12_MESSAGE_SEVERITY

Debug message severity levels for an info queue.

##### Declaration

<a id="d3d12-message-severity"></a>

```cpp
typedef enum D3D12_MESSAGE_SEVERITY {
  D3D12_MESSAGE_SEVERITY_CORRUPTION = 0,
  D3D12_MESSAGE_SEVERITY_ERROR,
  D3D12_MESSAGE_SEVERITY_WARNING,
  D3D12_MESSAGE_SEVERITY_INFO,
  D3D12_MESSAGE_SEVERITY_MESSAGE
} D3D12_MESSAGE_SEVERITY;
```

<a id="d3d12-message-id"></a>

#### D3D12_MESSAGE_ID

`D3D12_MESSAGE_ID` identifies an individual debug diagnostic. Its values are declared in [d3d12sdklayers.idl](https://github.com/microsoft/DirectX-Headers/blob/main/include/directx/d3d12sdklayers.idl). `D3D12_MESSAGE_ID_UNKNOWN` is 0 and `D3D12_MESSAGE_ID_STRING_FROM_APPLICATION` is 1. `AddApplicationMessage` uses category `APPLICATION_DEFINED` and `STRING_FROM_APPLICATION`; `AddMessage` accepts the supplied category, severity and ID.

#### D3D12_INFO_QUEUE_FILTER

Debug message filter. Contains lists of message types to allow or deny.

##### Declaration

<a id="d3d12-info-queue-filter"></a>

```cpp
typedef struct D3D12_INFO_QUEUE_FILTER {
  D3D12_INFO_QUEUE_FILTER_DESC AllowList;
  D3D12_INFO_QUEUE_FILTER_DESC DenyList;
} D3D12_INFO_QUEUE_FILTER;
```

##### Members

`AllowList`

Specifies types of messages that you want to allow. See [D3D12_INFO_QUEUE_FILTER_DESC](#d3d12-info-queue-filter-desc).

`DenyList`

Specifies types of messages that you want to deny.

#### D3D12_INFO_QUEUE_FILTER_DESC

Allow or deny certain types of messages to pass through a filter.

##### Declaration

<a id="d3d12-info-queue-filter-desc"></a>

```cpp
typedef struct D3D12_INFO_QUEUE_FILTER_DESC {
  UINT                   NumCategories;
  D3D12_MESSAGE_CATEGORY *pCategoryList;
  UINT                   NumSeverities;
  D3D12_MESSAGE_SEVERITY *pSeverityList;
  UINT                   NumIDs;
  D3D12_MESSAGE_ID       *pIDList;
} D3D12_INFO_QUEUE_FILTER_DESC;
```

##### Members

`NumCategories`

Number of message categories to allow or deny.

`pCategoryList`

Array of message categories to allow or deny. Array must have at least *NumCategories* members (see [D3D12_MESSAGE_CATEGORY](#d3d12-message-category)).

`NumSeverities`

Number of message severity levels to allow or deny.

`pSeverityList`

Array of message severity levels to allow or deny. Array must have at least *NumSeverities* members (see [D3D12_MESSAGE_SEVERITY](#d3d12-message-severity)).

`NumIDs`

Number of message IDs to allow or deny.

`pIDList`

Array of message IDs to allow or deny. Array must have at least *NumIDs* members (see [D3D12_MESSAGE_ID](#d3d12-message-id)).

<a id="infoqueue-filtering"></a>

### Storage, retrieval and debug output

A storage filter is applied when a message is produced. A message denied by it is not stored. A retrieval filter selects among already stored messages. Changing it does not delete them and does not retroactively change storage filter counters. Debug text (`OutputDebugString`) and break processing follow the storage filters, not the retrieval filters.

For a filter descriptor, an empty allow list accepts all messages. A nonempty allow list accepts a message matching any listed category, severity or ID (OR, not AND). A match in any deny list rejects the message even if an allow entry matches. Thus an entirely empty filter permits all messages. Each nonzero `NumCategories`, `NumSeverities` or `NumIDs` requires an array of at least that many elements. Zero-count arrays are not read.

The top of a filter stack is the most recently pushed filter. `AddStorageFilterEntries` and `AddRetrievalFilterEntries` add the supplied entries to the top filter's allow and deny lists. If the stack is empty, they create its first filter.

Push-empty creates a new permissive top. Push copy duplicates the current top. Push filter copies the supplied descriptor and arrays. The caller retains its input storage. Clear empties the top filter without popping it. Pop restores the preceding top. Popping an empty stack has no effect. An empty stack has no filtering restriction of its own. Stack size getters count filters, not bytes.

By default, the debug layer's storage filter suppresses `INFO` messages. Without preexisting system or tool filters, the storage stack starts with that one default filter and the retrieval stack starts empty. Break conditions start disabled and debug output starts unmuted. System or tool settings can change these initial filters and the effective diagnostic behavior.

For the methods that add filter entries or push a supplied filter, a null descriptor, or a null list pointer with a nonzero list count, is invalid and returns `E_INVALIDARG`. A failed push does not establish a new top filter.

Muting debug output suppresses debug text and callbacks registered with `NONE`, which are filtered like debug text. It does not affect configured breaks, storage, retrieval or callbacks registered with `IGNORE_FILTERS`.

<a id="infoqueue-counts-and-buffers"></a>

### Counts, limits and caller buffers

`GetNumStoredMessages` is the current stored count. `GetNumStoredMessagesAllowedByRetrievalFilter` is the current filtered count. `GetNumMessagesAllowedByStorageFilter` and `GetNumMessagesDeniedByStorageFilter` are cumulative processing counters, not current queue sizes. `GetNumMessagesDiscardedByMessageCountLimit` counts messages lost to the configured limit, including old messages evicted when a new allowed message arrives at capacity and messages removed when the limit is reduced. A storage-denied message increments the denied counter but neither the allowed nor the limit-discard counter. At capacity, an allowed message increments the allowed counter, evicts the oldest stored message for that producer and increments the limit-discard counter. The stored count stays at the limit. Clearing stored messages resets the current stored and retrieval-visible counts to zero, but does not reset those cumulative counters. The counters belong to the owning queue/producer lifetime, not to a retrieval filter snapshot.

The default count limit is `D3D12_INFO_QUEUE_DEFAULT_MESSAGE_COUNT_LIMIT` (1024). `UINT64(-1)` means unlimited. Zero is invalid and returns `E_INVALIDARG`, leaving the limit unchanged. Lowering a finite limit below the current count discards the oldest excess messages.

`GetMessage` indexes the retrieval-filtered sequence: valid indices satisfy `0 <= MessageIndex < GetNumStoredMessagesAllowedByRetrievalFilter()`. A count of zero has no valid index. It does not remove a message. `pMessageByteLength` is required. Its input is the caller buffer capacity in bytes, including the `D3D12_MESSAGE` structure and description. With `pMessage == nullptr`, the method reports the required size without writing a message. On success, `pDescription` points into the caller's returned buffer, not separately allocated runtime storage; `DescriptionByteLength` includes the terminating null byte. The description is narrow text. Keep the buffer alive while using that pointer.

`GetStorageFilter` and `GetRetrievalFilter` similarly accept a null `pFilter` to report the required byte size through `pFilterByteLength`. A nonnull destination must hold both `D3D12_INFO_QUEUE_FILTER` and all returned arrays. Its list pointers refer inside that caller-owned buffer. The byte length pointer is required. A size query is not a transaction with the later read: messages or filters can change between calls. Invalid message indices or insufficient buffers fail rather than supplying a complete result. A short GetMessage read leaves the caller's length unchanged, whereas a short filter read reports its required byte size.

### Adding messages

<a id="id3d12infoqueue-addapplicationmessage"></a>

#### ID3D12InfoQueue::AddApplicationMessage

##### Declaration

```cpp
HRESULT AddApplicationMessage(D3D12_MESSAGE_SEVERITY Severity, LPCSTR pDescription);
```

##### Behavior

Adds a user-defined message to the message queue and sends that message to debug output.

The queue applies the same filtering, message count limit, break settings, and output muting as it does to messages produced by the debug layer.

##### Parameters

[`Severity`](#d3d12-message-severity)

[in] Severity of a message.

`pDescription`

[in] A readable, null-terminated narrow string containing the message text. The queue copies the text. The application retains ownership of its input string.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-addmessage"></a>

#### ID3D12InfoQueue::AddMessage

##### Declaration

```cpp
HRESULT AddMessage(D3D12_MESSAGE_CATEGORY Category, D3D12_MESSAGE_SEVERITY Severity, D3D12_MESSAGE_ID ID, LPCSTR pDescription);
```

##### Behavior

Adds a debug message to the message queue and sends that message to debug output.

The queue applies the same filtering, message count limit, break settings, and output muting as it does to messages produced by the debug layer.

##### Parameters

[`Category`](#d3d12-message-category)

[in] Category of a message.

[`Severity`](#d3d12-message-severity)

[in] Severity of a message.

[`ID`](#d3d12-message-id)

[in] Unique identifier of a message.

`pDescription`

[in] A readable, null-terminated narrow string containing the message text. The queue copies the text. The application retains ownership of its input string.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

##### Context

This method is used by the runtime's internal mechanisms to add debug messages to the message queue and send them to debug output. For applications to add their own custom messages to the message queue and send them to debug output, call [ID3D12InfoQueue::AddApplicationMessage](#id3d12infoqueue-addapplicationmessage).

### Storage filter stack

<a id="id3d12infoqueue-pushstoragefilter"></a>

#### ID3D12InfoQueue::PushStorageFilter

##### Declaration

```cpp
HRESULT PushStorageFilter(D3D12_INFO_QUEUE_FILTER* pFilter);
```

##### Behavior

Push a storage filter onto the storage filter stack.

##### Parameters

[`pFilter`](#d3d12-info-queue-filter)

[in] Pointer to a storage filter.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-pushemptystoragefilter"></a>

#### ID3D12InfoQueue::PushEmptyStorageFilter

##### Declaration

```cpp
HRESULT PushEmptyStorageFilter();
```

##### Behavior

Push an empty storage filter onto the storage filter stack.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

##### Context

An empty storage filter allows all messages to pass through.

<a id="id3d12infoqueue-pushcopyofstoragefilter"></a>

#### ID3D12InfoQueue::PushCopyOfStorageFilter

##### Declaration

```cpp
HRESULT PushCopyOfStorageFilter();
```

##### Behavior

Push a copy of storage filter currently on the top of the storage filter stack onto the storage filter stack.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-addstoragefilterentries"></a>

#### ID3D12InfoQueue::AddStorageFilterEntries

##### Declaration

```cpp
HRESULT AddStorageFilterEntries(D3D12_INFO_QUEUE_FILTER* pFilter);
```

##### Behavior

Add storage filter entries to the top of the storage filter stack.

##### Parameters

[`pFilter`](#d3d12-info-queue-filter)

[in] Pointer to one filter descriptor; its counted member arrays specify the entries to add.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-getstoragefilter"></a>

#### ID3D12InfoQueue::GetStorageFilter

##### Declaration

```cpp
HRESULT GetStorageFilter(D3D12_INFO_QUEUE_FILTER* pFilter, SIZE_T* pFilterByteLength);
```

##### Behavior

Get the storage filter at the top of the storage filter stack.

##### Parameters

[`pFilter`](#d3d12-info-queue-filter)

[out, optional] Storage filter at the top of the storage filter stack.

`pFilterByteLength`

[in, out] Size of the storage filter in bytes. If *pFilter* is NULL, the size of the storage filter will be output to this parameter.

##### Return values

`pFilterByteLength` is a required readable/writable length pointer.

| Result | Condition | Length/output effect |
| --- | --- | --- |
| `S_FALSE` | `pFilter == nullptr` with a valid length pointer | Writes the total required bytes for the filter structure and all counted arrays to `*pFilterByteLength`; no filter is copied. |
| `S_OK` | Nonnull filter buffer with sufficient capacity | Copies the structure and arrays, points the returned lists into that caller-owned buffer, and writes the required/used byte count to `*pFilterByteLength`. |
| `E_INVALIDARG` | Nonnull filter buffer is too small | Updates `*pFilterByteLength` with the required size; does not supply a complete filter. |
| `E_INVALIDARG` | `pFilterByteLength == nullptr` | No size can be written. |
| `E_OUTOFMEMORY` | Memory required to provide the result cannot be allocated | No complete filter is returned; no general output initialization guarantee is established. |

An empty top filter, including an empty stack viewed as an empty filter, still requires the filter structure's bytes, but has zero counted list elements.

<a id="id3d12infoqueue-getstoragefilterstacksize"></a>

#### ID3D12InfoQueue::GetStorageFilterStackSize

##### Declaration

```cpp
UINT GetStorageFilterStackSize();
```

##### Behavior

Get the number of filters in the storage filter stack.

##### Return values

Number of filters in the storage filter stack.

<a id="id3d12infoqueue-clearstoragefilter"></a>

#### ID3D12InfoQueue::ClearStorageFilter

##### Declaration

```cpp
void ClearStorageFilter();
```

##### Behavior

Clear the storage filter at the top of the storage filter stack.

##### Return values

None

<a id="id3d12infoqueue-popstoragefilter"></a>

#### ID3D12InfoQueue::PopStorageFilter

##### Declaration

```cpp
void PopStorageFilter();
```

##### Behavior

Pop a storage filter from the top of the storage filter stack.

##### Return values

None

### Retrieval filter stack

<a id="id3d12infoqueue-pushretrievalfilter"></a>

#### ID3D12InfoQueue::PushRetrievalFilter

##### Declaration

```cpp
HRESULT PushRetrievalFilter(D3D12_INFO_QUEUE_FILTER* pFilter);
```

##### Behavior

Push a retrieval filter onto the retrieval filter stack.

##### Parameters

[`pFilter`](#d3d12-info-queue-filter)

[in] Pointer to a retrieval filter.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-pushemptyretrievalfilter"></a>

#### ID3D12InfoQueue::PushEmptyRetrievalFilter

##### Declaration

```cpp
HRESULT PushEmptyRetrievalFilter();
```

##### Behavior

Push an empty retrieval filter onto the retrieval filter stack.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

##### Context

An empty retrieval filter allows all messages to pass through.

<a id="id3d12infoqueue-pushcopyofretrievalfilter"></a>

#### ID3D12InfoQueue::PushCopyOfRetrievalFilter

##### Declaration

```cpp
HRESULT PushCopyOfRetrievalFilter();
```

##### Behavior

Push a copy of retrieval filter currently on the top of the retrieval filter stack onto the retrieval filter stack.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-addretrievalfilterentries"></a>

#### ID3D12InfoQueue::AddRetrievalFilterEntries

##### Declaration

```cpp
HRESULT AddRetrievalFilterEntries(D3D12_INFO_QUEUE_FILTER* pFilter);
```

##### Behavior

Add retrieval filter entries to the top of the retrieval filter stack.

##### Parameters

[`pFilter`](#d3d12-info-queue-filter)

[in] Pointer to one filter descriptor; its counted member arrays specify the entries to add.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

##### Context

The following fragment shows how to use this method. The ellipses stand for application-selected enum values:

```cpp

D3D12_MESSAGE_CATEGORY cats[] = { ..., ..., ... };
D3D12_MESSAGE_SEVERITY sevs[] = { ..., ..., ... };
D3D12_MESSAGE_ID ids[] = { ..., ..., ... };

D3D12_INFO_QUEUE_FILTER filter;
memset( &filter, 0, sizeof(filter) );

// To set the type of messages to allow,
// set filter.AllowList as follows:
filter.AllowList.NumCategories = _countof(cats);
filter.AllowList.pCategoryList = cats;
filter.AllowList.NumSeverities = _countof(sevs);
filter.AllowList.pSeverityList = sevs;
filter.AllowList.NumIDs = _countof(ids);
filter.AllowList.pIDList = ids;

// To set the type of messages to deny, set filter.DenyList
// similarly to the preceding filter.AllowList.

// The following single call sets all of the preceding information.
HRESULT hr = infoQueue->AddRetrievalFilterEntries( &filter );
if (FAILED(hr))
    return hr;

```

<a id="id3d12infoqueue-getretrievalfilter"></a>

#### ID3D12InfoQueue::GetRetrievalFilter

##### Declaration

```cpp
HRESULT GetRetrievalFilter(D3D12_INFO_QUEUE_FILTER* pFilter, SIZE_T* pFilterByteLength);
```

##### Behavior

Get the retrieval filter at the top of the retrieval filter stack.

##### Parameters

[`pFilter`](#d3d12-info-queue-filter)

[out, optional] Retrieval filter at the top of the retrieval filter stack.

`pFilterByteLength`

[in, out] Size of the retrieval filter in bytes. If *pFilter* is NULL, the size of the retrieval filter will be output to this parameter.

##### Return values

`pFilterByteLength` is a required readable/writable length pointer.

| Result | Condition | Length/output effect |
| --- | --- | --- |
| `S_FALSE` | `pFilter == nullptr` with a valid length pointer | Writes the total required bytes for the filter structure and all counted arrays to `*pFilterByteLength`; no filter is copied. |
| `S_OK` | Nonnull filter buffer with sufficient capacity | Copies the structure and arrays, points the returned lists into that caller-owned buffer, and writes the required/used byte count to `*pFilterByteLength`. |
| `E_INVALIDARG` | Nonnull filter buffer is too small | Updates `*pFilterByteLength` with the required size; does not supply a complete filter. |
| `E_INVALIDARG` | `pFilterByteLength == nullptr` | No size can be written. |
| `E_OUTOFMEMORY` | Memory required to provide the result cannot be allocated | No complete filter is returned; no general output initialization guarantee is established. |

An empty top filter, including an empty stack viewed as an empty filter, still requires the filter structure's bytes, but has zero counted list elements.

<a id="id3d12infoqueue-getretrievalfilterstacksize"></a>

#### ID3D12InfoQueue::GetRetrievalFilterStackSize

##### Declaration

```cpp
UINT GetRetrievalFilterStackSize();
```

##### Behavior

Get the number of filters in the retrieval filter stack.

##### Return values

Number of filters in the retrieval filter stack.

<a id="id3d12infoqueue-clearretrievalfilter"></a>

#### ID3D12InfoQueue::ClearRetrievalFilter

##### Declaration

```cpp
void ClearRetrievalFilter();
```

##### Behavior

Clear the retrieval filter at the top of the retrieval filter stack.

##### Return values

None

<a id="id3d12infoqueue-popretrievalfilter"></a>

#### ID3D12InfoQueue::PopRetrievalFilter

##### Declaration

```cpp
void PopRetrievalFilter();
```

##### Behavior

Pop a retrieval filter from the top of the retrieval filter stack.

##### Return values

None

### Message limits and counts

<a id="id3d12infoqueue-setmessagecountlimit"></a>

#### ID3D12InfoQueue::SetMessageCountLimit

##### Declaration

```cpp
HRESULT SetMessageCountLimit(UINT64 MessageCountLimit);
```

##### Behavior

Set the maximum number of messages that can be added to the message queue.

##### Parameters

`MessageCountLimit`

[in] Maximum number of messages that can be added to the message queue. -1 means no limit.

When the number of messages in the message queue has reached the maximum limit, new messages coming in will push old messages out.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-getmessagecountlimit"></a>

#### ID3D12InfoQueue::GetMessageCountLimit

##### Declaration

```cpp
UINT64 GetMessageCountLimit();
```

##### Behavior

Get the maximum number of messages that can be added to the message queue.

##### Return values

Maximum number of messages that can be added to the queue. -1 means no limit.

When the number of messages in the message queue has reached the maximum limit, new messages coming in will push old messages out.

<a id="id3d12infoqueue-getnummessagesallowedbystoragefilter"></a>

#### ID3D12InfoQueue::GetNumMessagesAllowedByStorageFilter

##### Declaration

```cpp
UINT64 GetNumMessagesAllowedByStorageFilter();
```

##### Behavior

Get the number of messages that were allowed to pass through a storage filter.

##### Return values

Number of messages allowed by a storage filter.

<a id="id3d12infoqueue-getnummessagesdeniedbystoragefilter"></a>

#### ID3D12InfoQueue::GetNumMessagesDeniedByStorageFilter

##### Declaration

```cpp
UINT64 GetNumMessagesDeniedByStorageFilter();
```

##### Behavior

Get the number of messages that were denied passage through a storage filter.

##### Return values

Number of messages denied by a storage filter.

<a id="id3d12infoqueue-getnummessagesdiscardedbymessagecountlimit"></a>

#### ID3D12InfoQueue::GetNumMessagesDiscardedByMessageCountLimit

##### Declaration

```cpp
UINT64 GetNumMessagesDiscardedByMessageCountLimit();
```

##### Behavior

Get the number of messages that were discarded due to the message count limit.

##### Return values

Number of messages discarded.

##### Context

Get and set the message count limit with [GetMessageCountLimit](#id3d12infoqueue-getmessagecountlimit) and [SetMessageCountLimit](#id3d12infoqueue-setmessagecountlimit), respectively.

<a id="id3d12infoqueue-getnumstoredmessages"></a>

#### ID3D12InfoQueue::GetNumStoredMessages

##### Declaration

```cpp
UINT64 GetNumStoredMessages();
```

##### Behavior

Get the number of messages currently stored in the message queue.

##### Return values

Number of messages currently stored in the message queue.

<a id="id3d12infoqueue-getnumstoredmessagesallowedbyretrievalfilter"></a>

#### ID3D12InfoQueue::GetNumStoredMessagesAllowedByRetrievalFilter

##### Declaration

```cpp
UINT64 GetNumStoredMessagesAllowedByRetrievalFilter();
```

##### Behavior

Get the number of messages that are able to pass through a retrieval filter.

##### Return values

Number of messages allowed by a retrieval filter.

### Reading and clearing messages

<a id="id3d12infoqueue-getmessage"></a>

#### ID3D12InfoQueue::GetMessage

##### Declaration

```cpp
HRESULT GetMessage(UINT64 MessageIndex, D3D12_MESSAGE* pMessage, SIZE_T* pMessageByteLength);
```

##### Behavior

Get a message from the message queue.

##### Parameters

`MessageIndex`

[in] Index into message queue after an optional retrieval filter has been applied. This can be between 0 (inclusive) and the number of messages in the message queue that pass through the retrieval filter (exclusive) (which can be obtained with [GetNumStoredMessagesAllowedByRetrievalFilter](#id3d12infoqueue-getnumstoredmessagesallowedbyretrievalfilter)). 0 is the first message in the retrieval-filtered sequence.

[`pMessage`](#d3d12-message)

[out, optional] Returned message.

`pMessageByteLength`

[in, out] Size of *pMessage* in bytes.

##### Return values

`pMessageByteLength` is a required readable/writable length pointer. The message buffer paths require it even when the supplied capacity is zero.

| Result | Condition | Length/output effect |
| --- | --- | --- |
| `S_FALSE` | Valid `MessageIndex`, `pMessage == nullptr`, valid length pointer | Reports the required total D3D12 message buffer size through `*pMessageByteLength`; no message is copied. |
| `S_OK` | Valid index and nonnull message buffer with sufficient capacity | Copies the message and its description into the caller buffer. `*pMessageByteLength` remains the input capacity; `DescriptionByteLength` describes the returned string. |
| `E_INVALIDARG` | Index is outside the retrieval-filtered sequence, including index zero when no messages pass | Does not return a message or update the caller's length. |
| `E_INVALIDARG` | Nonnull message buffer is too small | Does not return a complete message. The caller's length remains unchanged; this is not a required size update on failure. |
| `E_INVALIDARG` | Both `pMessage` and the required length pointer are null | No size or message can be returned. |
| `E_OUTOFMEMORY` | Memory required to provide the result cannot be allocated | No complete message is returned; no general output initialization guarantee is established. |

##### Context

This method does not remove any messages from the message queue.

This method gets messages from the message queue after an optional retrieval filter has been applied.

Applications should call this method twice to retrieve a message - first to obtain the size of the message and second to get the message. Here is a typical example:

```cpp
#include <cstdlib>
#include <memory>

HRESULT ReadFirstMessage(ID3D12InfoQueue* pInfoQueue)
{
    SIZE_T messageLength = 0;
    HRESULT hr = pInfoQueue->GetMessage(0, nullptr, &messageLength);
    if (FAILED(hr))
        return hr;

    std::unique_ptr<void, decltype(&std::free)> storage(
        std::malloc(messageLength), &std::free);
    if (!storage)
        return E_OUTOFMEMORY;

    auto* pMessage = static_cast<D3D12_MESSAGE*>(storage.get());
    hr = pInfoQueue->GetMessage(0, pMessage, &messageLength);
    if (FAILED(hr))
        return hr;

    // Inspect pMessage and its description while storage is alive.
    return hr;
}
```

<a id="id3d12infoqueue-clearstoredmessages"></a>

#### ID3D12InfoQueue::ClearStoredMessages

##### Declaration

```cpp
void ClearStoredMessages();
```

##### Behavior

Clear all messages from the message queue.

##### Return values

None

### Break conditions and debug output

<a id="id3d12infoqueue-setbreakoncategory"></a>

#### ID3D12InfoQueue::SetBreakOnCategory

##### Declaration

```cpp
HRESULT SetBreakOnCategory(D3D12_MESSAGE_CATEGORY Category, BOOL bEnable);
```

##### Behavior

Set a message category to break on when a message with that category passes through the storage filter.

##### Parameters

[`Category`](#d3d12-message-category)

[in] Message category to break on.

`bEnable`

[in] Turns this breaking condition on or off (true for on, false for off).

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-getbreakoncategory"></a>

#### ID3D12InfoQueue::GetBreakOnCategory

##### Declaration

```cpp
BOOL GetBreakOnCategory(D3D12_MESSAGE_CATEGORY Category);
```

##### Behavior

Gets whether breaking is enabled for a message category when a message with that category passes through the storage filter.

##### Parameters

[`Category`](#d3d12-message-category)

[in] Message category to break on.

##### Return values

Whether this breaking condition is turned on or off (true for on, false for off).

<a id="id3d12infoqueue-setbreakonseverity"></a>

#### ID3D12InfoQueue::SetBreakOnSeverity

##### Declaration

```cpp
HRESULT SetBreakOnSeverity(D3D12_MESSAGE_SEVERITY Severity, BOOL bEnable);
```

##### Behavior

Set a message severity level to break on when a message with that severity level passes through the storage filter.

##### Parameters

[`Severity`](#d3d12-message-severity)

[in] A message severity level to break on.

`bEnable`

[in] Turns this breaking condition on or off (true for on, false for off).

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-getbreakonseverity"></a>

#### ID3D12InfoQueue::GetBreakOnSeverity

##### Declaration

```cpp
BOOL GetBreakOnSeverity(D3D12_MESSAGE_SEVERITY Severity);
```

##### Behavior

Gets whether breaking is enabled for a message severity when a message with that severity passes through the storage filter.

##### Parameters

[`Severity`](#d3d12-message-severity)

[in] Message severity level to break on.

##### Return values

Whether this breaking condition is turned on or off (true for on, false for off).

<a id="id3d12infoqueue-setbreakonid"></a>

#### ID3D12InfoQueue::SetBreakOnID

##### Declaration

```cpp
HRESULT SetBreakOnID(D3D12_MESSAGE_ID ID, BOOL bEnable);
```

##### Behavior

Set a message identifier to break on when a message with that identifier passes through the storage filter.

##### Parameters

[`ID`](#d3d12-message-id)

[in] Message identifier to break on.

`bEnable`

[in] Turns this breaking condition on or off (true for on, false for off).

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

<a id="id3d12infoqueue-getbreakonid"></a>

#### ID3D12InfoQueue::GetBreakOnID

##### Declaration

```cpp
BOOL GetBreakOnID(D3D12_MESSAGE_ID ID);
```

##### Behavior

Gets whether breaking is enabled for a message identifier when a message with that identifier passes through the storage filter.

##### Parameters

[`ID`](#d3d12-message-id)

[in] Message identifier to break on.

##### Return values

Whether this breaking condition is turned on or off (true for on, false for off).

<a id="id3d12infoqueue-setmutedebugoutput"></a>

#### ID3D12InfoQueue::SetMuteDebugOutput

##### Declaration

```cpp
void SetMuteDebugOutput(BOOL bMute);
```

##### Behavior

Set a boolean that turns the debug output on or off.

##### Parameters

`bMute`

[in] Disable/Enable the debug output (true to disable or mute the output, false to enable the output).

##### Return values

None

##### Context

This will stop messages that pass the storage filter from being printed out in the debug output, however those messages will still be added to the message queue.

<a id="id3d12infoqueue-getmutedebugoutput"></a>

#### ID3D12InfoQueue::GetMuteDebugOutput

##### Declaration

```cpp
BOOL GetMuteDebugOutput();
```

##### Behavior

Get a boolean that determines if debug output is on or off.

##### Return values

Whether debug output is muted (`TRUE` for muted, `FALSE` for unmuted).

<a id="message-callbacks"></a>

### Message callbacks

`ID3D12InfoQueue1` inherits `ID3D12InfoQueue` and adds callback registration and unregistration. A callback is invoked at the time a debug message is produced.

<a id="callback-types"></a>

#### Callback function and flags

```cpp
typedef void (__stdcall *D3D12MessageFunc)(
    D3D12_MESSAGE_CATEGORY Category,
    D3D12_MESSAGE_SEVERITY Severity,
    D3D12_MESSAGE_ID ID,
    LPCSTR pDescription,
    void* pContext);


typedef enum D3D12_MESSAGE_CALLBACK_FLAGS
{
    D3D12_MESSAGE_CALLBACK_FLAG_NONE = 0x00,
    D3D12_MESSAGE_CALLBACK_IGNORE_FILTERS = 0x01,
} D3D12_MESSAGE_CALLBACK_FLAGS;
```

##### Parameters

`Category`

Category of the debug message produced.

`Severity`

Severity of the debug message produced.

`ID`

ID of the debug message produced.

`pDescription`

Debug message description.

`pContext`

Pointer to user-supplied data that will be passed into each callback invocation. The memory pointed to by pContext must remain valid until the callback has been unregistered.

The application must copy the description if it needs it after the callback returns. Before freeing `pContext` or unloading the callback code, the application must successfully unregister the callback by calling `UnregisterMessageCallback` from outside a callback.

Callbacks for one message are invoked sequentially in registration order.

#### Reentrancy restrictions

Callbacks may be invoked with the internal runtimes in states which are unsafe to make other Direct3D calls. Any Direct3D API calls from a callback implementation could result in deadlocks and crashes.

<a id="id3d12infoqueue1-registermessagecallback"></a>

#### ID3D12InfoQueue1::RegisterMessageCallback

##### Declaration

```cpp
HRESULT RegisterMessageCallback(D3D12MessageFunc CallbackFunc, D3D12_MESSAGE_CALLBACK_FLAGS CallbackFilterFlags, void* pContext, DWORD *pCallbackCookie);
```

##### Behavior

RegisterMessageCallback registers a callback that is called at the time a debug message is produced.

##### Parameters

`CallbackFunc`

`CallbackFunc` must point to the function to call when a debug message is produced.

`CallbackFilterFlags`

`CallbackFilterFlags` must contain only defined bits.

If this value is set to D3D12_MESSAGE_CALLBACK_IGNORE_FILTERS, current callback is unfiltered. If this value is set to D3D12_MESSAGE_CALLBACK_FLAG_NONE, current callback is filtered in the exact same way as what gets logged as debug text.

`pContext`

Optional application data. The runtime passes `pContext` unchanged to `D3D12MessageFunc`. It may be null.

`pCallbackCookie`

The application must supply a non-null pointer. On success the method writes a cookie that uniquely identifies the registration. On failure it writes zero through a valid pointer. The application may use the cookie only after successful registration.

##### Return values

Returns `S_OK` on success. Returns `E_INVALIDARG` if a required pointer is null, or an unknown flag bit is passed. Returns `E_OUTOFMEMORY` if there is insufficient memory to register the callback. [See D3D12 Return Codes for other possible return values.](devices-and-capabilities.md#api-result-codes)

##### Context

Apps should not rely on callbacks being invoked on the same thread that the API call was made. In particular callbacks could be invoked from internal debug layer threads related to queue virtualization and GPU-Based Validation. Callback implementations must not make any Direct3D API calls. If multiple callbacks are active, they will be called sequentially in the same order that the callbacks were registered.

<a id="id3d12infoqueue1-unregistermessagecallback"></a>

#### ID3D12InfoQueue1::UnregisterMessageCallback

##### Declaration

```cpp
HRESULT UnregisterMessageCallback(DWORD CallbackCookie);
```

##### Behavior

UnregisterMessageCallback unregisters a previously registered callback.

##### Parameters

`CallbackCookie`

The cookie that identifies the callback to unregister.

##### Return values

| Return Type | Description |
|--------|-------------|
| `HRESULT` | Returns E_INVALIDARG if the provided cookie is not associated with any registered callbacks. [See D3D12 Return Codes for other possible return values.](devices-and-capabilities.md#api-result-codes) |

##### Context

It is guaranteed that UnregisterMessageCallback won’t return until any outstanding callbacks have completed.

<a id="shader-debug-breaks"></a>

## Shader debug breaks

By default, [`DebugBreak`](dxil.md#debugbreak) in a Shader Model 6.10 shader requests a break if debugging is enabled when the thread reaches the instruction. If debugging is disabled or the implementation does not support shader breaks, the instruction is a no-op. [`IsDebuggingEnabled`](dxil.md#isdebuggingenabled) reports the debugging state of the calling thread at the point of the call.

The [pipeline state flags](pipeline-state.md#d3d12-pipeline-state-flags) and [state object flags](state-objects.md#d3d12_state_object_flags) select how shaders handle `DebugBreak`. `DEBUG_BREAK_ALWAYS_BREAK` requests a break even without an attached debugger. `DEBUG_BREAK_FORCE_NOP` makes the instruction a no-op even when debugging is enabled.

When `LiveDebuggingSupported` is `TRUE`, the default policy notifies a registered live GPU debugger if one is attached when the thread reaches `DebugBreak`. Postmortem dump collection alone does not enable live debugging. WARP checks for a CPU debugger at the point of the break.

The [info queue break settings](#id3d12infoqueue-setbreakonid) control breaks on debug messages, not shader instructions.

<a id="d3d12_feature_data_debug_break"></a>

### D3D12_FEATURE_DATA_DEBUG_BREAK

Call [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport) with `D3D12_FEATURE_DEBUG_BREAK` and `sizeof(D3D12_FEATURE_DATA_DEBUG_BREAK)`. The method returns `E_INVALIDARG` for an incorrect payload size. On success it writes the device capabilities and returns `S_OK`, even if all three fields are `FALSE`.

```cpp
typedef struct D3D12_FEATURE_DATA_DEBUG_BREAK
{
    BOOL HaltSupported;
    BOOL LiveDebuggingSupported;
    BOOL CpuSupported;
} D3D12_FEATURE_DATA_DEBUG_BREAK;
```

#### Members

`HaltSupported`

[out] `TRUE` if the device supports halting shader execution on the GPU for an unconditional break.

`LiveDebuggingSupported`

[out] `TRUE` if the device supports notifying a registered live GPU debugger.

`CpuSupported`

[out] `TRUE` if the device supports triggering a CPU breakpoint.

<a id="user-defined-annotations"></a>

## User-defined annotations

Query the device for `ID3D12DeviceTools2` to control whether the runtime forwards [device child names](#id3d12object-setname), [command list annotations](#command-list-annotations) and [queue annotations](#queue-annotations) to the driver.

<a id="d3d12_feature_data_user_defined_annotation"></a>

### D3D12_FEATURE_DATA_USER_DEFINED_ANNOTATION

Call [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport) with `D3D12_FEATURE_USER_DEFINED_ANNOTATION` and `sizeof(D3D12_FEATURE_DATA_USER_DEFINED_ANNOTATION)`. The method returns `E_INVALIDARG` for an incorrect size. On success it writes the following results and returns `S_OK`.

```cpp
typedef struct D3D12_FEATURE_DATA_USER_DEFINED_ANNOTATION
{
    BOOL Supported;
} D3D12_FEATURE_DATA_USER_DEFINED_ANNOTATION;
```

#### Members

`Supported`

Output. `TRUE` if the driver supports user-defined annotations. The [current mode](#id3d12devicetools2-getuserdefinedannotationmode) is a separate device setting.

<a id="d3d12_user_defined_annotation_mode"></a>

### D3D12_USER_DEFINED_ANNOTATION_MODE

```cpp
typedef enum D3D12_USER_DEFINED_ANNOTATION_MODE
{
    D3D12_USER_DEFINED_ANNOTATION_MODE_RUNTIME_ONLY = 0,
    D3D12_USER_DEFINED_ANNOTATION_MODE_DRIVER_RETAIL = 1,
} D3D12_USER_DEFINED_ANNOTATION_MODE;
```

#### Constants

`D3D12_USER_DEFINED_ANNOTATION_MODE_RUNTIME_ONLY`

The runtime handles annotations without forwarding them to the driver. This is the default.

In this mode the runtime does not retain a copy of marker data.

`D3D12_USER_DEFINED_ANNOTATION_MODE_DRIVER_RETAIL`

On supporting drivers, the runtime forwards markers, event boundaries and names for supported device children. The device itself does not forward its name.

Setting `DRIVER_RETAIL` succeeds even without driver support. In this case, the runtime still copies and tracks marker data, but marker and naming APIs make no annotation DDI calls.

<a id="id3d12devicetools2-setuserdefinedannotationmode"></a>

### ID3D12DeviceTools2::SetUserDefinedAnnotationMode

#### Declaration

```cpp
HRESULT SetUserDefinedAnnotationMode(D3D12_USER_DEFINED_ANNOTATION_MODE mode);
```

#### Behavior

The setting applies to subsequently created device children. Existing children retain the mode selected at their creation. Applications must synchronize calls to this method with device child creation.

#### Parameters

[`mode`](#d3d12_user_defined_annotation_mode)

Input. The annotation mode to use. If `ForceDriverRetailAnnotations` was enabled in D3DConfig at device creation, the device keeps `D3D12_USER_DEFINED_ANNOTATION_MODE_DRIVER_RETAIL` regardless of the requested mode.

#### Return values

The method returns `S_OK` for a valid mode, even when the override prevents a change. It returns `E_INVALIDARG` for a mode above `D3D12_USER_DEFINED_ANNOTATION_MODE_DRIVER_RETAIL`.

<a id="id3d12devicetools2-getuserdefinedannotationmode"></a>

### ID3D12DeviceTools2::GetUserDefinedAnnotationMode

#### Declaration

```cpp
D3D12_USER_DEFINED_ANNOTATION_MODE GetUserDefinedAnnotationMode();
```

#### Behavior

The method queries the device setting for new device children.

#### Return values

The method returns the effective [annotation mode](#d3d12_user_defined_annotation_mode), including any D3DConfig override.

<a id="object-names"></a>

## Object names

<a id="id3d12object-setname"></a>

### ID3D12Object::SetName

#### Declaration

```cpp
HRESULT SetName(LPCWSTR Name);
```

#### Behavior

Associates a name with the device object. This name is for use in debug diagnostics and tools.

#### Parameters

`Name`

[in] A **NULL**-terminated **UNICODE** string that contains the name to associate with the device object.

#### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

#### Context

This method takes UNICODE names.

`SetName` stores the name through [ID3D12Object::SetPrivateData](devices-and-capabilities.md#id3d12object-setprivatedata) with `WKPDID_D3DDebugObjectNameW`. For supported device children, it also forwards the name to the driver in [driver retail mode](#d3d12_user_defined_annotation_mode). Therefore names which are set with `SetName` can be retrieved with [ID3D12Object::GetPrivateData](devices-and-capabilities.md#id3d12object-getprivatedata) with the same GUID. Additionally, D3D12 supports narrow strings for names, using the **WKPDID\_D3DDebugObjectName** GUID directly instead.

#### Ownership

The name is copied as object private data. The application retains ownership of the input string and does not need to keep it alive after the call. A later name replaces the prior wide name. The [automatic diagnostic name](#id3d12debug5-setenableautoname) is distinct from this application-supplied name.

`Name` must point to a readable, null-terminated UTF-16 string. A null pointer is not an empty name. An empty string consists of its terminating wide null character. The string is copied, including its terminator. Allocation of the copied name can fail with `E_OUTOFMEMORY`.

<a id="command-list-annotations"></a>

## Command list instrumentation annotations

Instrumentation annotations record markers and begin/end event regions into a command list for tools such as PIX. Annotation methods require an open command list. See [recording lifecycle](execution.md#recording-lifecycle).

Applications use the [PIX event runtime](https://devblogs.microsoft.com/pix/winpixeventruntime/) helpers `PIXSetMarker`, `PIXBeginEvent`, and `PIXEndEvent` to annotate command lists.

Runtime-owned marker data follows the [annotation lifetime](command-list-state.md#annotations) of its command allocator. A new recording does not inherit an earlier open event region and does not reset the device annotation mode. Resetting the command list does not reclaim allocator-backed annotation storage.

DRED breadcrumbs and GPU-based validation can record these annotations. [DRED settings](#dred-settings) configure that collection separately.

<a id="list-annotation-payload"></a>

### Internal list annotation parameters

`Metadata`, optional input `pData` and `Size` are internal arguments. The instrumentation runtime that produces them, such as the PIX event runtime, defines their encoding. When supplied, `pData` identifies the payload bytes, and `Size` is the payload size in bytes. The runtime consumes or copies the payload during the call. The caller keeps ownership of its storage, which need not remain valid until GPU completion.

<a id="id3d12graphicscommandlist-setmarker"></a>

### ID3D12GraphicsCommandList::SetMarker

#### Declaration

```cpp
void SetMarker(UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

To insert instrumentation markers at the current location within a D3D12 command list, use the `PIXSetMarker` function.  This is provided by the [WinPixEventRuntime](https://devblogs.microsoft.com/pix/winpixeventruntime/) NuGet package.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal list annotation parameter contract](#list-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12graphicscommandlist-beginevent"></a>

### ID3D12GraphicsCommandList::BeginEvent

#### Declaration

```cpp
void BeginEvent(UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

To mark the start of an instrumentation region at the current location within a D3D12 command list, use the `PIXBeginEvent` function or `PIXScopedEvent` macro.  These are provided by the [WinPixEventRuntime](https://devblogs.microsoft.com/pix/winpixeventruntime/) NuGet package.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal list annotation parameter contract](#list-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12graphicscommandlist-endevent"></a>

### ID3D12GraphicsCommandList::EndEvent

#### Declaration

```cpp
void EndEvent();
```

#### Behavior

To mark the end of an instrumentation region at the current location within a D3D12 command list, use the `PIXEndEvent` function or `PIXScopedEvent` macro.  These are provided by the [WinPixEventRuntime](https://devblogs.microsoft.com/pix/winpixeventruntime/) NuGet package.

#### Return values

This method does not return a value.

<a id="id3d12videodecodecommandlist-setmarker"></a>

### ID3D12VideoDecodeCommandList::SetMarker

#### Declaration

```cpp
void SetMarker( UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

For internal use only. Not intended to be called directly.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal list annotation parameter contract](#list-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12videodecodecommandlist-beginevent"></a>

### ID3D12VideoDecodeCommandList::BeginEvent

#### Declaration

```cpp
void BeginEvent( UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

For internal use only. Not intended to be called directly.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal list annotation parameter contract](#list-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12videodecodecommandlist-endevent"></a>

### ID3D12VideoDecodeCommandList::EndEvent

#### Declaration

```cpp
void EndEvent();
```

#### Behavior

For internal use only. Not intended to be called directly.

#### Return values

This method does not return a value.

<a id="id3d12videoprocesscommandlist-setmarker"></a>

### ID3D12VideoProcessCommandList::SetMarker

#### Declaration

```cpp
void SetMarker( UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

For internal use only. Not intended to be called directly.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal list annotation parameter contract](#list-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12videoprocesscommandlist-beginevent"></a>

### ID3D12VideoProcessCommandList::BeginEvent

#### Declaration

```cpp
void BeginEvent( UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

For internal use only. Not intended to be called directly.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal list annotation parameter contract](#list-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12videoprocesscommandlist-endevent"></a>

### ID3D12VideoProcessCommandList::EndEvent

#### Declaration

```cpp
void EndEvent();
```

#### Behavior

For internal use only. Not intended to be called directly.

#### Return values

This method does not return a value.

<a id="id3d12videoencodecommandlist-setmarker"></a>

### ID3D12VideoEncodeCommandList::SetMarker

#### Declaration

```cpp
void SetMarker( UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

For internal use only. Not intended to be called directly.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal list annotation parameter contract](#list-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12videoencodecommandlist-beginevent"></a>

### ID3D12VideoEncodeCommandList::BeginEvent

#### Declaration

```cpp
void BeginEvent( UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

For internal use only. Not intended to be called directly.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal list annotation parameter contract](#list-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12videoencodecommandlist-endevent"></a>

### ID3D12VideoEncodeCommandList::EndEvent

#### Declaration

```cpp
void EndEvent();
```

#### Behavior

For internal use only. Not intended to be called directly.

#### Return values

This method does not return a value.

<a id="queue-annotations"></a>

## Queue instrumentation annotations

Not intended to be called directly.  Use the
[PIX event runtime](https://devblogs.microsoft.com/pix/winpixeventruntime/) to insert events into a command queue.

[Synchronization-only queues](execution.md#synchronization-only-queues) do not support these annotation methods. Calling one on such a queue is invalid usage and can invalidate the device.

<a id="queue-annotation-payload"></a>

### Internal annotation arguments

Queue annotation methods use the same [internal annotation arguments](#list-annotation-payload) as command list annotation methods, including their encoding, byte size and payload ownership rules.

<a id="id3d12commandqueue-setmarker"></a>

### ID3D12CommandQueue::SetMarker

#### Declaration

```cpp
void SetMarker(UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

To insert instrumentation markers at the current location within a D3D12 command queue, use the `PIXSetMarker` function.  This is provided by the [WinPixEventRuntime](https://devblogs.microsoft.com/pix/winpixeventruntime/) NuGet package.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal annotation argument contract](#queue-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12commandqueue-beginevent"></a>

### ID3D12CommandQueue::BeginEvent

#### Declaration

```cpp
void BeginEvent(UINT Metadata, const void* pData, UINT Size);
```

#### Behavior

To mark the start of an instrumentation region at the current location within a D3D12 command queue, use the `PIXBeginEvent` function or `PIXScopedEvent` macro.  These are provided by the [WinPixEventRuntime](https://devblogs.microsoft.com/pix/winpixeventruntime/) NuGet package.

#### Parameters

`Metadata`

Internal metadata. The instrumentation runtime defines its encoding. See the [internal annotation argument contract](#queue-annotation-payload).

`pData`

Optional input payload bytes.

`Size`

Payload size in bytes.

#### Return values

This method does not return a value.

<a id="id3d12commandqueue-endevent"></a>

### ID3D12CommandQueue::EndEvent

#### Declaration

```cpp
void EndEvent();
```

#### Behavior

To mark the end of an instrumentation region at the current location within a D3D12 command queue, use the `PIXEndEvent` function or `PIXScopedEvent` macro.  These are provided by the [WinPixEventRuntime](https://devblogs.microsoft.com/pix/winpixeventruntime/) NuGet package.

#### Return values

This method does not return a value.

<a id="manual-write-notifications"></a>

## Manual write notifications

An application can report CPU writes to a capture tool instead of relying on automatic write tracking. When the tool reports [manual write tracking support](resources.md#manual-write-tracking), the application can set `D3D12_HEAP_FLAG_TOOLS_USE_MANUAL_WRITE_TRACKING` on a committed resource or on the heap for placed resources.

The application calls `QueryInterface` on the mappable resource to obtain `ID3D12ManualWriteTrackingResource`. PIX exposes the interface for resources created with the flag or placed on a heap created with the flag. The query fails if no tool provides the interface.

<a id="id3d12manualwritetrackingresource-trackwrite"></a>

### ID3D12ManualWriteTrackingResource::TrackWrite

#### Declaration

```cpp
void TrackWrite(
    UINT Subresource,
    const D3D12_RANGE* pWrittenRange);
```

#### Behavior

`ID3D12ManualWriteTrackingResource::TrackWrite` notifies the tool of the region the CPU has modified.

The application must call `TrackWrite` after modifying the resource on the CPU but before any call to [ExecuteCommandLists](execution.md#execute-command-lists) with command lists that depend on the resource modifications. The application may report regions it has not modified. This does not affect capture correctness, but it may increase capture time.

For PIX, applications do not need to call `TrackWrite` for modifications made via [WriteToSubresource](resources.md#resource-write-to-subresource), because PIX can determine the modifications from the parameters to `WriteToSubresource`. Other tools may require notification.

The D3D12 debug layer does not validate `ID3D12ManualWriteTrackingResource::TrackWrite`. Tools provide their own validation.

#### Parameters

`Subresource`

Specifies the index of the subresource.

[`pWrittenRange`](resources.md#cpu-range)

[in, optional] A pointer to a `D3D12_RANGE` structure that describes the range of memory to track. `Begin` is inclusive and `End` is exclusive.

The offsets are in bytes relative to `Subresource`. A null `pWrittenRange` notifies the tool that the CPU might have modified the entire specified subresource. For capture, PIX treats the whole resource as written in this case. It is valid to pass a range where `End` is less than or equal to `Begin`. This means the CPU wrote no data.

<a id="sharing-contract-notifications"></a>

## Sharing contract diagnostic notifications

<a id="api-id3d12sharingcontract-present"></a>

### ID3D12SharingContract::Present

#### Declaration

```cpp
void Present(
    ID3D12Resource* pResource,
    UINT Subresource,
    HWND window);
```

#### Behavior

Notifies diagnostic tools about an end-of-frame operation without the use of a swap chain. Calling this API enables usage of tools like PIX with applications that either don't render to a window, or that do so in non-traditional ways.

The selected subresource must satisfy its COMMON/PRESENT access requirements.

#### Parameters

`pResource`

Identifies the final-frame resource.

`Subresource`

Selects its subresource.

`window`

Optionally identifies a tool UI target.

<a id="api-id3d12sharingcontract-sharedfencesignal"></a>

### ID3D12SharingContract::SharedFenceSignal

#### Declaration

```cpp
void SharedFenceSignal(
    ID3D12Fence* pFence,
    UINT64 FenceValue);
```

#### Behavior

Indicates to diagnostic tools like PIX that a fence has been signaled by an external component that may not have been observed by capturing work within the process. Without this, playback of the resulting work would hang waiting indefinitely for the external signal that never arrives.

#### Parameters

`pFence`

Must be a shared fence.

`FenceValue`

Its signal value.

#### Return values

The selected wrapper diagnoses a non-shared fence.

<a id="api-id3d12sharingcontract-begincapturablework"></a>

### ID3D12SharingContract::BeginCapturableWork

#### Declaration

```cpp
void BeginCapturableWork(
    REFGUID guid);
```

#### Behavior

Marks the start of a region of logical work for capture tools. The GUID identifies the category of work. When no interested tool is present, the selected runtime or layer can ignore the notification.

#### Parameters

`guid`

Identifies the capture work category; begin/end delimit that logical region.

#### Return values

Returns no value.

<a id="api-id3d12sharingcontract-endcapturablework"></a>

### ID3D12SharingContract::EndCapturableWork

#### Declaration

```cpp
void EndCapturableWork(
    REFGUID guid);
```

#### Behavior

Marks the end of a region of logical work begun by [`BeginCapturableWork`](#api-id3d12sharingcontract-begincapturablework) with the same GUID. When no interested tool is present, the selected runtime or layer can ignore the notification.

#### Parameters

`guid`

Identifies the capture work category; begin/end delimit that logical region.

<a id="device-removal"></a>

## Device removal status

A D3D12 device is *removed* when it can no longer be used for GPU execution. Removal can result from GPU faults or timeouts, invalid application commands or resource accesses, internal driver errors, driver updates, or physical disconnection of the adapter. An application can also force removal through [`ID3D12Device5::RemoveDevice`](#id3d12device5-removedevice).

<a id="id3d12device-getdeviceremovedreason"></a>

### ID3D12Device::GetDeviceRemovedReason

#### Declaration

```cpp
HRESULT GetDeviceRemovedReason();
```

#### Behavior

Gets the reason that the device was removed, or `S_OK` if the device isn't removed. If the device was already known to be removed by D3D12, this simply returns a previously known reason. If the device was not already known to be removed, this will check with the graphics kernel for up-to-date status. Be aware that this kernel operation may be expensive - applications shouldn't call this more frequently than needed.

#### Return values

This method returns the reason that the device was removed.

See [D3D12 return codes](devices-and-capabilities.md#api-result-codes).

#### Context

The removal reason does not identify the GPU operation that caused the removal. [DRED](#dred) breadcrumbs and page-fault allocation matches provide diagnostic correlations, not proof of cause.

See [completion and device removal](execution.md#completion-lifetime). See [device creation and recovery](devices-and-capabilities.md#d3d12createdevice).

<a id="id3d12device5-removedevice"></a>

### ID3D12Device5::RemoveDevice

#### Declaration

```cpp
void RemoveDevice();
```

#### Behavior

Indicates to the D3D12 runtime that this device encountered a problem and can no longer be used. The method forces removal of this device. It does not intentionally remove unrelated devices on the adapter.

#### Return values

None

<a id="dred"></a>

## Device Removed Extended Data

DRED extends the debugging toolset by providing additional data about the state of GPU workload execution at (or near) the time of the GPU error.  DRED data includes automatic breadcrumbs (with optional PIX event/marker context) and GPU Page Fault analysis. DRED data can be examined in a user-mode debugger or with the use of the DRED interface APIs.

### Automatic breadcrumbs

DRED Auto-Breadcrumbs uses [WriteBufferImmediate](resource-operations.md#writebufferimmediate-contract) to place progress counters in the GPU command stream.  DRED inserts a breadcrumb after each "render op" - meaning, after every operation that results in GPU work (e.g. Draw, Dispatch, Copy, Resolve, etc...).  If the device is removed in the middle of a GPU workload, the reported breadcrumb completion count is rebased to the retained history window described below.

Returned breadcrumb history is normalized into chronological retained-window order. `BreadcrumbCount` is the number of retained operations. When `BreadcrumbCount` is nonzero, `pCommandHistory[0]` is the oldest retained operation. `pLastBreadcrumbValue` points to the completed-operation count rebased to that window. If GPU completion has not reached the retained window, that count is pinned to zero. Thus zero means no completed operation is represented **in the retained window**, not that no GPU work has completed overall.

#### Performance
Although Auto-Breadcrumbs are designed to be low-overhead, they are far from free. Measurements during development reported between 2-5% performance loss on its typical "AAA" D3D12 graphics game engines.

#### Hardware Requirements
Because the breadcrumb counter values must be preserved after device removal, the resource containing breadcrumbs must exist in system memory and must persist in the event of device removal.  This means the driver must support D3D12_FEATURE_EXISTING_HEAPS.

#### Caveats
* Because GPUs are heavily pipelined, there is no guarantee that the breadcrumb counter will indicate the exact operation that failed.  In fact on some tile-based deferred render devices, it is possible for the breadcrumb counter to be a full resource or uav barrier behind the actual GPU progress.
* Drivers can reorder commands, pre-fetch from resource memory well before executing a command, or flush cached memory well-after completion of a command.  Any of these can produce GPU errors.  In such cases the autobreadcrumb counters may be less helpful or misleading.

### GPU page-fault data
DRED v1.1 provides GPU Page Fault Reporting.  GPU page faults commonly occur when:
* An application mistakenly executes work on the GPU that references a deleted object.
* An application mistakenly executes work on the GPU that accesses an evicted resource or non-resident tile.
* A shader references an uninitialized or stale descriptor.
* A shader indexes beyond the end of a root binding.

DRED attempts to address some of these scenarios by reporting the names and types of existing or recently freed API objects that match the GPU virtual address (VA) of the GPU-reported page fault.

Premature release of objects in-flight is one of the top causes for unexpected device removals.  DRED retains a bounded history of recently freed objects. DRED reports when any of these objects correlate to the faulting VA.

#### Performance
The D3D12 runtime must actively curate a collection of existing and recently-deleted API objects indexable by VA.  This increases the system memory overhead and introduces a small performance hit to object creation and destruction.

#### Hardware Requirements
Many, but not all, GPUs currently support GPU page faults.  Hardware that doesn't support page faulting can still benefit from Auto-Breadcrumbs.

#### Caveat
Not all GPUs support page faults.  Some GPUs respond to memory faults by bit-bucket writes, reading simulated data (e.g. zeros), or simply hanging. Unfortunately, in cases where the GPU doesn't immediately hang, TDRs can happen later in the pipe, making it even harder to locate the root cause.

### Breadcrumb context strings
During command list recording, operations that support breadcrumb context data append both the command index and context string to the end of an array.  The array is naturally sorted, making it trivial to use a binary search utility such as std::equal_range.  Keeping the breadcrumb context strings separate from the auto-breadcrumb table reduces memory overhead over storing a string pointer for every breadcrumb.

The following is an example of DRED auto-breadcrumb data with context strings:

#### Breadcrumbs
| Index | Op                                          |
|-------|---------------------------------------------|
| 00    | `D3D12_AUTO_BREADCRUMB_OP_SETMARKER`          |
| 01    | `D3D12_AUTO_BREADCRUMB_OP_COPYRESOURCE`       |
| 02    | `D3D12_AUTO_BREADCRUMB_OP_COPYRESOURCE`       |
| 03    | `D3D12_AUTO_BREADCRUMB_OP_RESOURCEBARRIER`    |
| 04    | `D3D12_AUTO_BREADCRUMB_OP_SETMARKER`          |
| 05    | `D3D12_AUTO_BREADCRUMB_OP_DRAWINSTANCED`      |
| 06    | `D3D12_AUTO_BREADCRUMB_OP_RESOURCEBARRIER`    |
| 07    | `D3D12_AUTO_BREADCRUMB_OP_SETMARKER`          |
| 08    | `D3D12_AUTO_BREADCRUMB_OP_RESOLVESUBRESOURCE` |
| 09    | `D3D12_AUTO_BREADCRUMB_OP_RESOURCEBARRIER`    |
| 10    | `D3D12_AUTO_BREADCRUMB_OP_SETMARKER`          |
| 11    | `D3D12_AUTO_BREADCRUMB_OP_COPYRESOURCE`       |

#### Breadcrumb Contexts
| Op Index | Context String                           |
|----------|------------------------------------------|
| 00       | "Copying TexA and TexB to TexC and TexD" |
| 04       | "Drawing object X"                       |
| 07       | "Resolving diffuse texture"              |
| 10       | "Copying diffuse texture"                |

<a id="dred-settings"></a>

### Settings and collection lifetime

Configure DRED settings before creating a device. Use [D3D12GetDebugInterface](#d3d12getdebuginterface) for global settings, or [ID3D12DeviceFactory::GetConfigurationInterface](devices-and-capabilities.md#id3d12devicefactory-getconfigurationinterface) to configure a particular factory. Devices already created keep their settings.

Each `D3D12_DRED_ENABLEMENT` setting defaults to `D3D12_DRED_ENABLEMENT_SYSTEM_CONTROLLED`: the system policy determines whether collection is enabled. `FORCED_OFF` disables the selected feature regardless of system state; `FORCED_ON` enables it regardless of system state. These controls do not supply absent hardware capabilities. Context collection and markers-only selection do not themselves enable automatic breadcrumbs.

#### D3D12_DRED_ENABLEMENT
Used by ID3D12DeviceRemovedExtendedDataSettings to specify how individual DRED features are enabled.  As of DRED v1.1, the default value for all settings is D3D12_DRED_ENABLEMENT_SYSTEM_CONTROLLED.

<a id="d3d12-dred-enablement"></a>

```cpp
typedef enum D3D12_DRED_ENABLEMENT
{
    D3D12_DRED_ENABLEMENT_SYSTEM_CONTROLLED = 0,
    D3D12_DRED_ENABLEMENT_FORCED_OFF = 1,
    D3D12_DRED_ENABLEMENT_FORCED_ON = 2,
} D3D12_DRED_ENABLEMENT;
```

| Constants                               | Description                                                                                                                                     |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `D3D12_DRED_ENABLEMENT_SYSTEM_CONTROLLED` | The DRED feature is enabled only when DRED is turned on by the system automatically (e.g. when a user is reproducing a problem via FeedbackHub) |
| `D3D12_DRED_ENABLEMENT_FORCED_ON`                | Forces a DRED feature on, regardless of system state.                                                                                           |
| `D3D12_DRED_ENABLEMENT_FORCED_OFF` | Disables a DRED feature, regardless of system state.                                                                                            |

<a id="id3d12deviceremovedextendeddatasettings-setautobreadcrumbsenablement"></a>

### ID3D12DeviceRemovedExtendedDataSettings::SetAutoBreadcrumbsEnablement

#### Declaration

```cpp
void SetAutoBreadcrumbsEnablement(D3D12_DRED_ENABLEMENT Enablement);
```

#### Behavior

Configures the enablement settings for Device Removed Extended Data (DRED) auto-breadcrumbs.

#### Parameters

`Enablement`

A [D3D12_DRED_ENABLEMENT](#d3d12-dred-enablement) value. The default is **D3D12\_DRED\_ENABLEMENT\_SYSTEM\_CONTROLLED**.

#### Return values

None

<a id="id3d12deviceremovedextendeddatasettings-setpagefaultenablement"></a>

### ID3D12DeviceRemovedExtendedDataSettings::SetPageFaultEnablement

#### Declaration

```cpp
void SetPageFaultEnablement(D3D12_DRED_ENABLEMENT Enablement);
```

#### Behavior

Configures the enablement settings for Device Removed Extended Data (DRED) page fault reporting.

#### Parameters

`Enablement`

A [D3D12_DRED_ENABLEMENT](#d3d12-dred-enablement) value. The default is **D3D12\_DRED\_ENABLEMENT\_SYSTEM\_CONTROLLED**.

#### Return values

None

<a id="id3d12deviceremovedextendeddatasettings-setwatsondumpenablement"></a>

### ID3D12DeviceRemovedExtendedDataSettings::SetWatsonDumpEnablement

#### Declaration

```cpp
void SetWatsonDumpEnablement(D3D12_DRED_ENABLEMENT Enablement);
```

#### Behavior

Configures the enablement settings for Device Removed Extended Data (DRED) dump creation for [Windows Error Reporting (WER)](https://learn.microsoft.com/en-us/windows/desktop/wer/windows-error-reporting), also known as Watson.

#### Parameters

`Enablement`

A [D3D12_DRED_ENABLEMENT](#d3d12-dred-enablement) value. The default is **D3D12\_DRED\_ENABLEMENT\_SYSTEM\_CONTROLLED**.

#### Return values

None

<a id="id3d12deviceremovedextendeddatasettings1-setbreadcrumbcontextenablement"></a>

### ID3D12DeviceRemovedExtendedDataSettings1::SetBreadcrumbContextEnablement

#### Declaration

```cpp
void SetBreadcrumbContextEnablement(D3D12_DRED_ENABLEMENT Enablement);
```

#### Behavior

Configures the enablement settings for DRED auto-breadcrumbs context data.

#### Parameters

`Enablement`

A `D3D12_DRED_ENABLEMENT` value. Defaults to `D3D12_DRED_ENABLEMENT_SYSTEM_CONTROLLED`.

#### Return values

None.

<a id="id3d12deviceremovedextendeddatasettings2-usemarkersonlyautobreadcrumbs"></a>

### ID3D12DeviceRemovedExtendedDataSettings2::UseMarkersOnlyAutoBreadcrumbs

#### Declaration

```cpp
void UseMarkersOnlyAutoBreadcrumbs(BOOL MarkersOnly);
```

#### Behavior

Suppresses DRED auto-breadcrumbs for all operations except `ID3D12GraphicsCommandList::SetMarker`, `BeginEvent` and `EndEvent`.

#### Parameters

`MarkersOnly`

An input `BOOL`: `TRUE` selects markers-only recording; `FALSE` records the normal operation history. The default is `FALSE`.

#### Return values

None.

<a id="dred-output-lifetime"></a>

### Access and ownership of output

The DRED output interface is obtained from the device using `QueryInterface`. The output structures are caller-provided value containers. The runtime owns the nodes, arrays and strings to which they point. The application must not free or modify those referenced records. Their validity is tied to the device; retain the device while reading the output, and copy diagnostic data needed after device destruction.

DRED stores object addresses in `pCommandList`, `pCommandQueue`, and allocation `pObject` fields without retaining COM references to the objects. The application may receive an address after the object has been destroyed.

DRED may provide an ANSI name, a wide name, both, or neither for an object. Each non-null name pointer refers to a null-terminated string: ANSI for name fields ending in `A`, and UTF-16 for those ending in `W`.

DRED output methods can succeed with no breadcrumbs or matching allocations. A null head pointer indicates an empty list. A null `pNext` marks the end of a list.

### Retained breadcrumb history

DRED returns `BreadcrumbCount` retained operations in `pCommandHistory`, ordered oldest first. `pLastBreadcrumbValue` points to the number of completed operations in that returned array. Use `BreadcrumbCount` to bound array accesses.

A completed count of zero means none of the retained operations has completed. The GPU may still have completed older operations that are no longer retained. A count equal to `BreadcrumbCount` means all retained operations have completed. For a count `completedCount` in the range `0 < completedCount <= BreadcrumbCount`, the last completed operation is `pCommandHistory[completedCount - 1]`.

`BreadcrumbContextsCount` is the number of elements in `pBreadcrumbContexts`. Contexts for dropped operations are removed. Each remaining `BreadcrumbIndex` is a zero-based index into the retained `pCommandHistory`. It is bounded by `BreadcrumbCount`. Contexts are sorted by that index, and several contexts may identify the same retained operation. `pContextString` is a null-terminated UTF-16 string.

<a id="id3d12deviceremovedextendeddata-getautobreadcrumbsoutput"></a>

#### ID3D12DeviceRemovedExtendedData::GetAutoBreadcrumbsOutput

##### Declaration

```cpp
HRESULT GetAutoBreadcrumbsOutput(D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT *pOutput);
```

##### Behavior

Retrieves the Device Removed Extended Data (DRED) auto-breadcrumbs output after device removal.

##### Parameters

`pOutput`

Points to a caller-provided `D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT` output structure. On success the structure receives runtime-owned data pointers governed by [output lifetime](#dred-output-lifetime).

##### Return values

If the function succeeds, it returns **S\_OK**. Otherwise, it returns an [HRESULT error code](devices-and-capabilities.md#api-result-codes). Returns **DXGI\_ERROR\_NOT\_CURRENTLY\_AVAILABLE** if the device is *not* in a removed state. Returns **DXGI\_ERROR\_UNSUPPORTED** if auto-breadcrumbs have not been enabled with [ID3D12DeviceRemovedExtendedDataSettings::SetAutoBreadcrumbsEnablement](#id3d12deviceremovedextendeddatasettings-setautobreadcrumbsenablement).

<a id="id3d12deviceremovedextendeddata1-getautobreadcrumbsoutput1"></a>

#### ID3D12DeviceRemovedExtendedData1::GetAutoBreadcrumbsOutput1

##### Declaration

```cpp
HRESULT GetAutoBreadcrumbsOutput1(D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT1 *pOutput);
```

##### Behavior

Gets the DRED v1.2 auto-breadcrumbs output.

##### Parameters

`pOutput`

Points to a caller-provided `D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT1` output structure. On success the structure receives runtime-owned data pointers governed by [output lifetime](#dred-output-lifetime).

##### Return values

`S_OK` on success. `DXGI_ERROR_UNSUPPORTED` if the corresponding DRED collection feature was not enabled for the device; `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` if that feature is enabled but the device is not removed. Do not read an output structure as successful data after a failing call.

### Page-fault allocation matches

DRED returns separate lists of existing and recently freed objects whose tracked GPU virtual address ranges contain the fault address. Several objects can match the same address. Treat these objects as candidates for investigation, not as the identified cause of the fault.

DRED retains only a bounded history of freed objects, so older objects may no longer appear in the results.

<a id="id3d12deviceremovedextendeddata-getpagefaultallocationoutput"></a>

#### ID3D12DeviceRemovedExtendedData::GetPageFaultAllocationOutput

##### Declaration

```cpp
HRESULT GetPageFaultAllocationOutput(D3D12_DRED_PAGE_FAULT_OUTPUT *pOutput);
```

##### Behavior

Retrieves the Device Removed Extended Data (DRED) page fault data, including matching allocation for both living and recently-deleted runtime objects. The object whose address is passed receives the data.

##### Parameters

`pOutput`

Points to a caller-provided `D3D12_DRED_PAGE_FAULT_OUTPUT` output structure. On success the structure receives runtime-owned data pointers governed by [output lifetime](#dred-output-lifetime).

##### Return values

If the function succeeds, it returns **S\_OK**. Otherwise, it returns an [HRESULT error code](devices-and-capabilities.md#api-result-codes). Returns **DXGI\_ERROR\_NOT\_CURRENTLY\_AVAILABLE** if the device is *not* in a removed state. Returns **DXGI\_ERROR\_UNSUPPORTED** if page fault reporting has not been enabled with [ID3D12DeviceRemovedExtendedDataSettings::SetPageFaultEnablement](#id3d12deviceremovedextendeddatasettings-setpagefaultenablement).

<a id="id3d12deviceremovedextendeddata1-getpagefaultallocationoutput1"></a>

#### ID3D12DeviceRemovedExtendedData1::GetPageFaultAllocationOutput1

##### Declaration

```cpp
HRESULT GetPageFaultAllocationOutput1(D3D12_DRED_PAGE_FAULT_OUTPUT1 *pOutput);
```

##### Behavior

Gets the DRED page fault data, including matching allocation for both living and recently-deleted runtime objects.

##### Parameters

`pOutput`

Points to a caller-provided `D3D12_DRED_PAGE_FAULT_OUTPUT1` output structure. On success the structure receives runtime-owned data pointers governed by [output lifetime](#dred-output-lifetime).

##### Return values

`S_OK` on success. `DXGI_ERROR_UNSUPPORTED` if the corresponding DRED collection feature was not enabled for the device; `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` if that feature is enabled but the device is not removed. Do not read an output structure as successful data after a failing call.

<a id="id3d12deviceremovedextendeddata2-getpagefaultallocationoutput2"></a>

#### ID3D12DeviceRemovedExtendedData2::GetPageFaultAllocationOutput2

##### Declaration

```cpp
HRESULT GetPageFaultAllocationOutput2(D3D12_DRED_PAGE_FAULT_OUTPUT2 *pOutput);
```

##### Behavior

Retrieves page-fault allocation output in a [`D3D12_DRED_PAGE_FAULT_OUTPUT2`](#d3d12-dred-page-fault-output2) structure.

##### Parameters

`pOutput`

Points to a caller-provided `D3D12_DRED_PAGE_FAULT_OUTPUT2` output structure. On success the structure receives runtime-owned data pointers governed by [output lifetime](#dred-output-lifetime).

##### Return values

`S_OK` on success. `DXGI_ERROR_UNSUPPORTED` if the corresponding DRED collection feature was not enabled for the device; `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` if that feature is enabled but the device is not removed. Do not read an output structure as successful data after a failing call.

<a id="id3d12deviceremovedextendeddata2-getdevicestate"></a>

### ID3D12DeviceRemovedExtendedData2::GetDeviceState

#### Declaration

```cpp
D3D12_DRED_DEVICE_STATE GetDeviceState();
```

#### Behavior

Returns the DRED device state classification.

#### Return values

`UNKNOWN` means that DRED has no known device state classification. It is not proof that the device is healthy. `HUNG`, `FAULT` and `PAGEFAULT` distinguish the recorded device states. `GetDeviceRemovedReason` supplies the separate removal `HRESULT`.

#### Context

`GetDeviceState` can be called before device removal. The state can be `D3D12_DRED_DEVICE_STATE_UNKNOWN` after removal as well as before.

<a id="dred-examples"></a>

### DRED examples

#### Configure before device creation
DRED settings must be configured prior to creating a D3D12 Device.  Use D3D12GetDebugInterface to get an interface to the ID3D12DeviceRemovedExtendedDataSettings object.

Example:
```cpp
CComPtr<ID3D12DeviceRemovedExtendedDataSettings1> pDredSettings;
VERIFY_SUCCEEDED(D3D12GetDebugInterface(IID_PPV_ARGS(&pDredSettings)));

// Turn on AutoBreadcrumbs and Page Fault reporting
pDredSettings->SetAutoBreadcrumbsEnablement(D3D12_DRED_ENABLEMENT_FORCED_ON);
pDredSettings->SetPageFaultEnablement(D3D12_DRED_ENABLEMENT_FORCED_ON);
```

#### Retrieve after removal
After device removal has been detected (e.g. Present returns DXGI_ERROR_DEVICE_REMOVED), use ID3D12DeviceRemovedExtendedData methods to access the DRED data for the removed device.

The ID3D12DeviceRemovedExtendedData interface can be QI'd from an ID3D12Device object.

Example:
```cpp
void MyDeviceRemovedHandler(ID3D12Device *pDevice)
{
    CComPtr<ID3D12DeviceRemovedExtendedData1> pDred;
    VERIFY_SUCCEEDED(pDevice->QueryInterface(IID_PPV_ARGS(&pDred)));

    D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT1 DredAutoBreadcrumbsOutput;
    D3D12_DRED_PAGE_FAULT_OUTPUT1 DredPageFaultOutput;
    VERIFY_SUCCEEDED(pDred->GetAutoBreadcrumbsOutput1(&DredAutoBreadcrumbsOutput));
    VERIFY_SUCCEEDED(pDred->GetPageFaultAllocationOutput1(&DredPageFaultOutput));

    // Custom processing of DRED data can be done here.
    // Produce telemetry...
    // Log information to console...
    // break into a debugger...
}
```

<a id="dred-types"></a>

### DRED data types

#### D3D12_AUTO_BREADCRUMB_OP
Enum values corresponding to GPU operations

```cpp
enum D3D12_AUTO_BREADCRUMB_OP
{
    D3D12_AUTO_BREADCRUMB_OP_SETMARKER	= 0,
    D3D12_AUTO_BREADCRUMB_OP_BEGINEVENT	= 1,
    D3D12_AUTO_BREADCRUMB_OP_ENDEVENT	= 2,
    D3D12_AUTO_BREADCRUMB_OP_DRAWINSTANCED	= 3,
    D3D12_AUTO_BREADCRUMB_OP_DRAWINDEXEDINSTANCED	= 4,
    D3D12_AUTO_BREADCRUMB_OP_EXECUTEINDIRECT	= 5,
    D3D12_AUTO_BREADCRUMB_OP_DISPATCH	= 6,
    D3D12_AUTO_BREADCRUMB_OP_COPYBUFFERREGION	= 7,
    D3D12_AUTO_BREADCRUMB_OP_COPYTEXTUREREGION	= 8,
    D3D12_AUTO_BREADCRUMB_OP_COPYRESOURCE	= 9,
    D3D12_AUTO_BREADCRUMB_OP_COPYTILES	= 10,
    D3D12_AUTO_BREADCRUMB_OP_RESOLVESUBRESOURCE	= 11,
    D3D12_AUTO_BREADCRUMB_OP_CLEARRENDERTARGETVIEW	= 12,
    D3D12_AUTO_BREADCRUMB_OP_CLEARUNORDEREDACCESSVIEW	= 13,
    D3D12_AUTO_BREADCRUMB_OP_CLEARDEPTHSTENCILVIEW	= 14,
    D3D12_AUTO_BREADCRUMB_OP_RESOURCEBARRIER	= 15,
    D3D12_AUTO_BREADCRUMB_OP_EXECUTEBUNDLE	= 16,
    D3D12_AUTO_BREADCRUMB_OP_PRESENT	= 17,
    D3D12_AUTO_BREADCRUMB_OP_RESOLVEQUERYDATA	= 18,
    D3D12_AUTO_BREADCRUMB_OP_BEGINSUBMISSION	= 19,
    D3D12_AUTO_BREADCRUMB_OP_ENDSUBMISSION	= 20,
    D3D12_AUTO_BREADCRUMB_OP_DECODEFRAME	= 21,
    D3D12_AUTO_BREADCRUMB_OP_PROCESSFRAMES	= 22,
    D3D12_AUTO_BREADCRUMB_OP_ATOMICCOPYBUFFERUINT	= 23,
    D3D12_AUTO_BREADCRUMB_OP_ATOMICCOPYBUFFERUINT64	= 24,
    D3D12_AUTO_BREADCRUMB_OP_RESOLVESUBRESOURCEREGION	= 25,
    D3D12_AUTO_BREADCRUMB_OP_WRITEBUFFERIMMEDIATE	= 26,
    D3D12_AUTO_BREADCRUMB_OP_DECODEFRAME1	= 27,
    D3D12_AUTO_BREADCRUMB_OP_SETPROTECTEDRESOURCESESSION	= 28,
    D3D12_AUTO_BREADCRUMB_OP_DECODEFRAME2	= 29,
    D3D12_AUTO_BREADCRUMB_OP_PROCESSFRAMES1	= 30,
    D3D12_AUTO_BREADCRUMB_OP_BUILDRAYTRACINGACCELERATIONSTRUCTURE	= 31,
    D3D12_AUTO_BREADCRUMB_OP_EMITRAYTRACINGACCELERATIONSTRUCTUREPOSTBUILDINFO	= 32,
    D3D12_AUTO_BREADCRUMB_OP_COPYRAYTRACINGACCELERATIONSTRUCTURE	= 33,
    D3D12_AUTO_BREADCRUMB_OP_DISPATCHRAYS	= 34,
    D3D12_AUTO_BREADCRUMB_OP_INITIALIZEMETACOMMAND	= 35,
    D3D12_AUTO_BREADCRUMB_OP_EXECUTEMETACOMMAND	= 36,
    D3D12_AUTO_BREADCRUMB_OP_ESTIMATEMOTION	= 37,
    D3D12_AUTO_BREADCRUMB_OP_RESOLVEMOTIONVECTORHEAP	= 38,
    D3D12_AUTO_BREADCRUMB_OP_SETPIPELINESTATE1	= 39,
    D3D12_AUTO_BREADCRUMB_OP_INITIALIZEEXTENSIONCOMMAND	= 40,
    D3D12_AUTO_BREADCRUMB_OP_EXECUTEEXTENSIONCOMMAND	= 41,
    D3D12_AUTO_BREADCRUMB_OP_DISPATCHMESH	= 42,
    D3D12_AUTO_BREADCRUMB_OP_ENCODEFRAME	= 43,
    D3D12_AUTO_BREADCRUMB_OP_RESOLVEENCODEROUTPUTMETADATA	= 44,
    D3D12_AUTO_BREADCRUMB_OP_BARRIER	= 45,
    D3D12_AUTO_BREADCRUMB_OP_BEGIN_COMMAND_LIST	= 46,
    D3D12_AUTO_BREADCRUMB_OP_DISPATCHGRAPH = 47,
    D3D12_AUTO_BREADCRUMB_OP_SETPROGRAM = 48,
    D3D12_AUTO_BREADCRUMB_OP_ENCODEFRAME1 = 49,
    D3D12_AUTO_BREADCRUMB_OP_RESOLVEENCODEROUTPUTMETADATA1 = 50,
    D3D12_AUTO_BREADCRUMB_OP_RESOLVEINPUTPARAMLAYOUT = 51,
    D3D12_AUTO_BREADCRUMB_OP_PROCESSFRAMES2 = 52,
    D3D12_AUTO_BREADCRUMB_OP_SET_WORK_GRAPH_MAXIMUM_GPU_INPUT_RECORDS = 53,
    D3D12_AUTO_BREADCRUMB_OP_WAITBARRIER = 54,
    D3D12_AUTO_BREADCRUMB_OP_SIGNALBARRIER = 55,
    D3D12_AUTO_BREADCRUMB_OP_CONVERT_LINEAR_ALGEBRA_MATRIX = 56,
    D3D12_AUTO_BREADCRUMB_OP_COPYBUFFERREGIONS = 57,
    D3D12_AUTO_BREADCRUMB_OP_COPYTEXTUREREGIONS = 58,
    D3D12_AUTO_BREADCRUMB_OP_COPYRESOURCES = 59,
    D3D12_AUTO_BREADCRUMB_OP_ASYNCCOPYTILES = 60,
    D3D12_AUTO_BREADCRUMB_OP_ASYNCRESOLVESUBRESOURCEREGION = 61,
    D3D12_AUTO_BREADCRUMB_OP_ASYNCRESOLVEQUERYDATA = 62,
    D3D12_AUTO_BREADCRUMB_OP_CLEARBOUNDDEPTHSTENCILVIEW = 63,
    D3D12_AUTO_BREADCRUMB_OP_CLEARBOUNDRENDERTARGETVIEWS = 64,
    D3D12_AUTO_BREADCRUMB_OP_CLEARTEXTURESUBRESOURCES = 65,
    D3D12_AUTO_BREADCRUMB_OP_FILLBUFFERS = 66,
    D3D12_AUTO_BREADCRUMB_OP_NONE = 255,
};
```

#### D3D12_AUTO_BREADCRUMB_NODE (DRED version 1.1)
D3D12_AUTO_BREADCRUMB_NODE objects are singly linked to each other via the pNext member.  The last node in the list will have a null pNext.

```cpp
typedef struct D3D12_AUTO_BREADCRUMB_NODE
{
    const char *pCommandListDebugNameA;
    const wchar_t *pCommandListDebugNameW;
    const char *pCommandQueueDebugNameA;
    const wchar_t *pCommandQueueDebugNameW;
    ID3D12GraphicsCommandList *pCommandList;
    ID3D12CommandQueue *pCommandQueue;
    UINT32 BreadcrumbCount;
    const UINT32 *pLastBreadcrumbValue;
    const D3D12_AUTO_BREADCRUMB_OP *pCommandHistory;
    const struct D3D12_AUTO_BREADCRUMB_NODE *pNext;
} D3D12_AUTO_BREADCRUMB_NODE;
```

| Members                 | Description                                                              |
|-------------------------|--------------------------------------------------------------------------|
| `pCommandListDebugNameA`  | Pointer to the ANSI debug name of the command list (if any)              |
| `pCommandListDebugNameW`  | Pointer to the wide debug name of the command list (if any)              |
| `pCommandQueueDebugNameA` | Pointer to the ANSI debug name of the command queue (if any)             |
| `pCommandQueueDebugNameW` | Pointer to the wide debug name of the command queue (if any)             |
| `pCommandList`            | Address of the command list at the time of execution                     |
| `pCommandQueue`           | Address of the command queue                                             |
| `BreadcrumbCount`         | Number of retained operation entries in pCommandHistory, in chronological order           |
| `pLastBreadcrumbValue`    | Pointer to the completed-operation count rebased to the retained window; zero means none represented in that window                 |
| `pCommandHistory`         | Pointer to BreadcrumbCount retained operations, ordered oldest to newest             |
| `pNext`                   | Pointer to the next node in the list or nullptr if this is the last node |

#### D3D12_DRED_BREADCRUMB_CONTEXT (DRED version 1.2)
Context string data associated with a DRED auto-breadcrumb.

```cpp
typedef struct D3D12_DRED_BREADCRUMB_CONTEXT
{
    UINT BreadcrumbIndex;
    const wchar_t *pContextString;
} D3D12_DRED_BREADCRUMB_CONTEXT;
```

| Members         | Description                                                           |
|-----------------|-----------------------------------------------------------------------|
| `BreadcrumbIndex` | Zero-based index of the associated operation in retained pCommandHistory |
| `pContextString`  | Points to the breadcrumb context string                               |

#### D3D12_AUTO_BREADCRUMB_NODE1 (DRED version 1.2)
An extended version of struct D3D12_AUTO_BREADCRUMB_NODE that includes breadcrumb context data.

```cpp
typedef struct D3D12_AUTO_BREADCRUMB_NODE1
{
    const char *pCommandListDebugNameA;
    const wchar_t *pCommandListDebugNameW;
    const char *pCommandQueueDebugNameA;
    const wchar_t *pCommandQueueDebugNameW;
    ID3D12GraphicsCommandList *pCommandList;
    ID3D12CommandQueue *pCommandQueue;
    UINT BreadcrumbCount;
    const UINT *pLastBreadcrumbValue;
    const D3D12_AUTO_BREADCRUMB_OP *pCommandHistory;
    const struct D3D12_AUTO_BREADCRUMB_NODE1 *pNext;
    UINT BreadcrumbContextsCount;
    D3D12_DRED_BREADCRUMB_CONTEXT *pBreadcrumbContexts;
} D3D12_AUTO_BREADCRUMB_NODE1;
```

| Members                 | Description                                                                 |
|-------------------------|-----------------------------------------------------------------------------|
| `pCommandListDebugNameA`  | Pointer to the ANSI debug name of the command list (if any)                 |
| `pCommandListDebugNameW`  | Pointer to the wide debug name of the command list (if any)                 |
| `pCommandQueueDebugNameA` | Pointer to the ANSI debug name of the command queue (if any)                |
| `pCommandQueueDebugNameW` | Pointer to the wide debug name of the command queue (if any)                |
| `pCommandList`            | Address of the command list at the time of execution                        |
| `pCommandQueue`           | Address of the command queue                                                |
| `BreadcrumbCount`         | Number of retained operation entries in pCommandHistory, in chronological order              |
| `pLastBreadcrumbValue`    | Pointer to the completed-operation count rebased to the retained window; zero means none represented in that window                    |
| `pCommandHistory`         | Pointer to BreadcrumbCount retained operations, ordered oldest to newest                |
| `pNext`                   | Pointer to the next node in the list or nullptr if this is the last node    |
| `BreadcrumbContextsCount` | Number of surviving context elements after dropped-operation contexts are removed |
| `pBreadcrumbContexts`     | Pointer to BreadcrumbContextsCount surviving contexts with retained-window indices                         |

#### D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT (DRED version 1.1)
Contains pointer to the head of a linked list of D3D12_AUTO_BREADCRUMB_NODE structures.

```cpp
struct D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT
{
    const D3D12_AUTO_BREADCRUMB_NODE *pHeadAutoBreadcrumbNode;
};
```

| Members                 | Description                                                                |
|-------------------------|----------------------------------------------------------------------------|
| `pHeadAutoBreadcrumbNode` | Pointer to the head of a linked list of D3D12_AUTO_BREADCRUMB_NODE objects |

#### D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT1 (DRED version 1.2)
Contains pointer to the head of a linked list of D3D12_AUTO_BREADCRUMB_NODE1 structures.  The last member node in the list has a null pNext member.  The value of pHeadAutoBreadcrumbNode will be null if there are no auto-breadcrumbs.

```cpp
typedef struct D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT1
{
    const D3D12_AUTO_BREADCRUMB_NODE1 *pHeadAutoBreadcrumbNode;
} D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT1;
```

| Members                 | Description                                                                         |
|-------------------------|-------------------------------------------------------------------------------------|
| `pHeadAutoBreadcrumbNode` | Pointer to the head of a linked list of D3D12_AUTO_BREADCRUMB_NODE1 objects or NULL |

#### D3D12_DRED_ALLOCATION_TYPE
Congruent with and numerically equivalent to D3D12DDI_HANDLETYPE enum values.

```cpp
enum D3D12_DRED_ALLOCATION_TYPE
{
    D3D12_DRED_ALLOCATION_TYPE_COMMAND_QUEUE	= 19,
    D3D12_DRED_ALLOCATION_TYPE_COMMAND_ALLOCATOR	= 20,
    D3D12_DRED_ALLOCATION_TYPE_PIPELINE_STATE	= 21,
    D3D12_DRED_ALLOCATION_TYPE_COMMAND_LIST	= 22,
    D3D12_DRED_ALLOCATION_TYPE_FENCE	= 23,
    D3D12_DRED_ALLOCATION_TYPE_DESCRIPTOR_HEAP	= 24,
    D3D12_DRED_ALLOCATION_TYPE_HEAP	= 25,
    D3D12_DRED_ALLOCATION_TYPE_QUERY_HEAP	= 27,
    D3D12_DRED_ALLOCATION_TYPE_COMMAND_SIGNATURE	= 28,
    D3D12_DRED_ALLOCATION_TYPE_PIPELINE_LIBRARY	= 29,
    D3D12_DRED_ALLOCATION_TYPE_VIDEO_DECODER	= 30,
    D3D12_DRED_ALLOCATION_TYPE_VIDEO_PROCESSOR	= 32,
    D3D12_DRED_ALLOCATION_TYPE_RESOURCE	= 34,
    D3D12_DRED_ALLOCATION_TYPE_PASS	= 35,
    D3D12_DRED_ALLOCATION_TYPE_CRYPTOSESSION	= 36,
    D3D12_DRED_ALLOCATION_TYPE_CRYPTOSESSIONPOLICY	= 37,
    D3D12_DRED_ALLOCATION_TYPE_PROTECTEDRESOURCESESSION	= 38,
    D3D12_DRED_ALLOCATION_TYPE_VIDEO_DECODER_HEAP	= 39,
    D3D12_DRED_ALLOCATION_TYPE_COMMAND_POOL	= 40,
    D3D12_DRED_ALLOCATION_TYPE_COMMAND_RECORDER	= 41,
    D3D12_DRED_ALLOCATION_TYPE_STATE_OBJECT	= 42,
    D3D12_DRED_ALLOCATION_TYPE_METACOMMAND	= 43,
    D3D12_DRED_ALLOCATION_TYPE_SCHEDULINGGROUP	= 44,
    D3D12_DRED_ALLOCATION_TYPE_VIDEO_MOTION_ESTIMATOR	= 45,
    D3D12_DRED_ALLOCATION_TYPE_VIDEO_MOTION_VECTOR_HEAP	= 46,
    D3D12_DRED_ALLOCATION_TYPE_VIDEO_EXTENSION_COMMAND	= 47,
    D3D12_DRED_ALLOCATION_TYPE_VIDEO_ENCODER	= 48,
    D3D12_DRED_ALLOCATION_TYPE_VIDEO_ENCODER_HEAP	= 49,
    D3D12_DRED_ALLOCATION_TYPE_INVALID	= 0xffffffff
};
```

#### D3D12_DRED_ALLOCATION_NODE (DRED version 1.1)
Describes allocation data for a DRED-tracked allocation.  If device removal is caused by a GPU page fault, DRED reports all matching allocation nodes for active and recently-freed runtime objects.

D3D12_DRED_ALLOCATION_NODE objects are singly linked to each other via the pNext member.  The last node in the list will have a null pNext.

```cpp
struct D3D12_DRED_ALLOCATION_NODE
{
    const char *ObjectNameA;
    const wchar_t *ObjectNameW;
    D3D12_DRED_ALLOCATION_TYPE AllocationType;
    const struct D3D12_DRED_ALLOCATION_NODE *pNext;
};
```

| Members        | Description                                                                          |
|----------------|--------------------------------------------------------------------------------------|
| `ObjectNameA`    | ANSI name of the API object or nullptr if no ANSI name exists.                       |
| `ObjectNameW`    | UTF-16 name of the API object or nullptr if no UTF-16 name exists.                   |
| `AllocationType` | Type of allocation                                                                   |
| `pNext`          | Pointer to next allocation node in linked list, or nullptr if this is the last node. |

#### D3D12_DRED_ALLOCATION_NODE1 (DRED version 1.2)
Describes allocation data for a DRED-tracked allocation.  If device removal is caused by a GPU page fault, DRED reports all matching allocation nodes for active and recently-freed runtime objects.

D3D12_DRED_ALLOCATION_NODE1 objects are singly linked to each other via the pNext member.  The last node in the list will have a null pNext.

```cpp
struct D3D12_DRED_ALLOCATION_NODE1
{
    const char *ObjectNameA;
    const wchar_t *ObjectNameW;
    D3D12_DRED_ALLOCATION_TYPE AllocationType;
    const struct D3D12_DRED_ALLOCATION_NODE1 *pNext;
    const IUnknown *pObject;
};
```

| Members        | Description                                                                          |
|----------------|--------------------------------------------------------------------------------------|
| `ObjectNameA`    | ANSI name of the API object or nullptr if no ANSI name exists.                       |
| `ObjectNameW`    | UTF-16 name of the API object or nullptr if no UTF-16 name exists.                   |
| `AllocationType` | Type of allocation                                                                   |
| `pNext`          | Pointer to next allocation node in linked list, or nullptr if this is the last node. |
| `pObject`        | Address of the IUnknown object associated with the allocation.                       |


#### D3D12_DRED_PAGE_FAULT_OUTPUT (DRED version 1.1)
Provides the VA of a GPU page fault and contains a list of matching allocation nodes for active objects and a list of allocation nodes for recently deleted objects.

```cpp
struct D3D12_DRED_PAGE_FAULT_OUTPUT
{
    D3D12_GPU_VIRTUAL_ADDRESS PageFaultVA;
    const D3D12_DRED_ALLOCATION_NODE *pHeadExistingAllocationNode;
    const D3D12_DRED_ALLOCATION_NODE *pHeadRecentFreedAllocationNode;
};
```

| Members                        | Description                                                                                                   |
|--------------------------------|--------------------------------------------------------------------------------------------------------------|
| `PageFaultVA`                    | GPU Virtual Address of GPU page fault                                                                        |
| `pHeadExistingAllocationNode`    | Pointer to head allocation node for existing runtime objects with VA ranges that match the faulting VA       |
| `pHeadRecentFreedAllocationNode` | Pointer to head allocation node for recently freed runtime objects with VA ranges that match the faulting VA |

#### D3D12_DRED_PAGE_FAULT_OUTPUT1 (DRED version 1.2)
Provides the VA of a GPU page fault and contains a list of matching allocation nodes for active objects and a list of allocation nodes for recently deleted objects.

```cpp
struct D3D12_DRED_PAGE_FAULT_OUTPUT1
{
    D3D12_GPU_VIRTUAL_ADDRESS PageFaultVA;
    const D3D12_DRED_ALLOCATION_NODE1 *pHeadExistingAllocationNode;
    const D3D12_DRED_ALLOCATION_NODE1 *pHeadRecentFreedAllocationNode;
};
```

| Members                        | Description                                                                                                   |
|--------------------------------|--------------------------------------------------------------------------------------------------------------|
| `PageFaultVA`                    | GPU Virtual Address of GPU page fault                                                                        |
| `pHeadExistingAllocationNode`    | Pointer to head allocation node for existing runtime objects with VA ranges that match the faulting VA       |
| `pHeadRecentFreedAllocationNode` | Pointer to head allocation node for recently freed runtime objects with VA ranges that match the faulting VA |

#### D3D12_DRED_PAGE_FAULT_FLAGS

```cpp
typedef enum D3D12_DRED_PAGE_FAULT_FLAGS
{
    D3D12_DRED_PAGE_FAULT_FLAGS_NONE = 0,
} D3D12_DRED_PAGE_FAULT_FLAGS;
```

<a id="d3d12-dred-page-fault-output2"></a>

#### D3D12_DRED_PAGE_FAULT_OUTPUT2

```cpp
typedef struct D3D12_DRED_PAGE_FAULT_OUTPUT2
{
    D3D12_GPU_VIRTUAL_ADDRESS PageFaultVA; //If the device removal was due to GPU Fault, this contains the VA of the faulting op
    const D3D12_DRED_ALLOCATION_NODE1 *pHeadExistingAllocationNode;
    const D3D12_DRED_ALLOCATION_NODE1 *pHeadRecentFreedAllocationNode;
    D3D12_DRED_PAGE_FAULT_FLAGS PageFaultFlags;

} D3D12_DRED_PAGE_FAULT_OUTPUT2;
```

`D3D12_DRED_PAGE_FAULT_OUTPUT2` retains the fault VA and both allocation lists from output version 1, and adds `PageFaultFlags`. The declared flags value is `D3D12_DRED_PAGE_FAULT_FLAGS_NONE` (0); no additional flag behavior is defined here. `PageFaultVA` describes a reported GPU page fault, not a valid fault address for every kind of removal.

#### D3D12_DRED_DEVICE_STATE

```cpp
typedef enum D3D12_DRED_DEVICE_STATE
{
    D3D12_DRED_DEVICE_STATE_UNKNOWN             = 0, // Only known if DRED event occurred
    D3D12_DRED_DEVICE_STATE_HUNG                = 3,
    D3D12_DRED_DEVICE_STATE_FAULT               = 6,
    D3D12_DRED_DEVICE_STATE_PAGEFAULT           = 7,
} D3D12_DRED_DEVICE_STATE;
```

#### D3D12_DRED_VERSION
Version used by D3D12_VERSIONED_DEVICE_REMOVED_EXTENDED_DATA.

```cpp
enum D3D12_DRED_VERSION
{
    D3D12_DRED_VERSION_1_0	= 0x1,
    D3D12_DRED_VERSION_1_1	= 0x2,
    D3D12_DRED_VERSION_1_2	= 0x3,
    D3D12_DRED_VERSION_1_3 = 0x4
};

```
| Constants              | Meaning          |
|------------------------|:-----------------|
| `D3D12_DRED_VERSION_1_0` | Dred version 1.0 |
| `D3D12_DRED_VERSION_1_1` | Dred version 1.1 |
| `D3D12_DRED_VERSION_1_2` | Dred version 1.2 |
| `D3D12_DRED_VERSION_1_3` | Dred version 1.3 |

#### D3D12_DRED_FLAGS

```cpp
typedef enum D3D12_DRED_FLAGS
{
    D3D12_DRED_FLAG_NONE                    = 0,
    D3D12_DRED_FLAG_FORCE_ENABLE            = 1,
    D3D12_DRED_FLAG_DISABLE_AUTOBREADCRUMBS = 2,
} D3D12_DRED_FLAGS;
```

##### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_DRED_FLAG_NONE` | Typically specifies that Device Removed Extended Data (DRED) is disabled, except for when user-initiated feedback is used to produce a repro, or when otherwise enabled by Windows via automatic detection of process-instability issues. This is the default value. |
| `D3D12_DRED_FLAG_FORCE_ENABLE` | Forces DRED to be enabled, regardless of the system state. |
| `D3D12_DRED_FLAG_DISABLE_AUTOBREADCRUMBS` | Disables DRED auto breadcrumbs. |

These flags belong to the legacy, deprecated DRED 1.0 data layout. The versioned settings methods use the distinct `D3D12_DRED_ENABLEMENT` enumeration.

#### D3D12_DEVICE_REMOVED_EXTENDED_DATA

```cpp
typedef struct D3D12_DEVICE_REMOVED_EXTENDED_DATA
{
    D3D12_DRED_FLAGS Flags; // Dred flags
    D3D12_AUTO_BREADCRUMB_NODE *pHeadAutoBreadcrumbNode; // Pointer to head of a linked list of auto-breadcrumb data
} D3D12_DEVICE_REMOVED_EXTENDED_DATA;
```

#### D3D12_DEVICE_REMOVED_EXTENDED_DATA1 (DRED version 1.1)
DRED V1.1 data structure.

```cpp
struct D3D12_DEVICE_REMOVED_EXTENDED_DATA1
{
    HRESULT DeviceRemovedReason;
    D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT AutoBreadcrumbsOutput;
    D3D12_DRED_PAGE_FAULT_OUTPUT PageFaultOutput;
};
```

| Members               | Description                                                                   |
|-----------------------|-------------------------------------------------------------------------------|
| `DeviceRemovedReason`   | The device removed reason matching the return value of GetDeviceRemovedReason |
| `AutoBreadcrumbsOutput` | Contained D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT member                           |
| `PageFaultOutput`       | Contained D3D12_DRED_PAGE_FAULT_OUTPUT member                                 |

#### D3D12_DEVICE_REMOVED_EXTENDED_DATA2 (DRED version 1.2)
DRED V1.2 data structure.

```cpp
typedef struct D3D12_DEVICE_REMOVED_EXTENDED_DATA2
{
    HRESULT DeviceRemovedReason;
    D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT1 AutoBreadcrumbsOutput;
    D3D12_DRED_PAGE_FAULT_OUTPUT1 PageFaultOutput;
} D3D12_DEVICE_REMOVED_EXTENDED_DATA2;
```

| Members               | Description                                                                   |
|-----------------------|-------------------------------------------------------------------------------|
| `DeviceRemovedReason`   | The device removed reason matching the return value of GetDeviceRemovedReason |
| `AutoBreadcrumbsOutput` | D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT1 data                                       |
| `PageFaultOutput`       | D3D12_DRED_PAGE_FAULT_OUTPUT1 data                                             |

#### D3D12_DEVICE_REMOVED_EXTENDED_DATA3

```cpp
typedef struct D3D12_DEVICE_REMOVED_EXTENDED_DATA3
{
    HRESULT DeviceRemovedReason;
    D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT1 AutoBreadcrumbsOutput;
    D3D12_DRED_PAGE_FAULT_OUTPUT2 PageFaultOutput;
    D3D12_DRED_DEVICE_STATE DeviceState;
} D3D12_DEVICE_REMOVED_EXTENDED_DATA3;
```

#### D3D12_VERSIONED_DEVICE_REMOVED_EXTENDED_DATA
Encapsulates the versioned DRED data.  The appropriate unioned Dred_* member must match the value of Version.

```cpp
struct D3D12_VERSIONED_DEVICE_REMOVED_EXTENDED_DATA
{
    D3D12_DRED_VERSION Version;
    union
    {
        D3D12_DEVICE_REMOVED_EXTENDED_DATA Dred_1_0;
        D3D12_DEVICE_REMOVED_EXTENDED_DATA1 Dred_1_1;
        D3D12_DEVICE_REMOVED_EXTENDED_DATA2 Dred_1_2;
        D3D12_DEVICE_REMOVED_EXTENDED_DATA3 Dred_1_3;
    };
};
```

`D3D12_DEVICE_REMOVED_EXTENDED_DATA3` combines the removal reason, breadcrumb output version 1, page-fault output version 2 and device state. `D3D12_VERSIONED_DEVICE_REMOVED_EXTENDED_DATA::Version` selects the matching union member. The members are not interchangeable. The legacy `D3D12_DEVICE_REMOVED_EXTENDED_DATA` stores the legacy flags and breadcrumb head. None of these layouts transfers ownership of its pointed-to data to the caller.

<a id="directx-dump-files"></a>

## DirectX dump files

When Windows notifies the runtime of a device error, the runtime can create a DirectX dump file for postmortem debugging. Query the device for `ID3D12DeviceDumpFile` to configure driver data, add application data and control local retention. Windows does not create DirectX dump files for 32-bit processes. On those processes, callback registration and local retention settings have no effect.

<a id="d3d12_feature_data_dump_file"></a>

### D3D12_FEATURE_DATA_DUMP_FILE

Call [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport) with `D3D12_FEATURE_DUMP_FILE` and `sizeof(D3D12_FEATURE_DATA_DUMP_FILE)`. The method returns `E_INVALIDARG` for an incorrect size. On success it writes the following results and returns `S_OK`.

```cpp
typedef struct D3D12_FEATURE_DATA_DUMP_FILE
{
    BOOL SupportedByOS;
    D3D12_DUMP_FILE_DRIVER_TIER DumpFileDriverTier;
    UINT DumpFileDriverOptionsMask;
} D3D12_FEATURE_DATA_DUMP_FILE;
```

#### Members

`SupportedByOS`

Output. `TRUE` if the operating system supports collecting process debug data for dump files.

[`DumpFileDriverTier`](#d3d12_dump_file_driver_tier)

Output. The level of driver support for collecting dump data.

`DumpFileDriverOptionsMask`

Output. Each set bit identifies a supported [driver option](#d3d12_dump_file_driver_options).

<a id="d3d12_dump_file_driver_tier"></a>

### D3D12_DUMP_FILE_DRIVER_TIER

```cpp
typedef enum D3D12_DUMP_FILE_DRIVER_TIER
{
    D3D12_DUMP_FILE_DRIVER_TIER_NOT_SUPPORTED = 0,
    D3D12_DUMP_FILE_DRIVER_TIER_1 = 1,
    D3D12_DUMP_FILE_DRIVER_TIER_2 = 2,
} D3D12_DUMP_FILE_DRIVER_TIER;
```

#### Constants

`D3D12_DUMP_FILE_DRIVER_TIER_NOT_SUPPORTED`

Driver data collection is unavailable.

`D3D12_DUMP_FILE_DRIVER_TIER_1`

The only tracking overhead levels available at this tier are medium and high. Check `DumpFileDriverOptionsMask` for the supported levels.

`D3D12_DUMP_FILE_DRIVER_TIER_2`

The driver supports collection without tracking overhead and at least one additional option. Check `DumpFileDriverOptionsMask` for the individual options.

<a id="d3d12_dump_file_driver_options"></a>

### D3D12_DUMP_FILE_DRIVER_OPTIONS

```cpp
typedef enum D3D12_DUMP_FILE_DRIVER_OPTIONS
{
    D3D12_DUMP_FILE_DRIVER_OPTION_NO_OVERHEAD = 0x1,
    D3D12_DUMP_FILE_DRIVER_OPTION_MEDIUM_OVERHEAD = 0x2,
    D3D12_DUMP_FILE_DRIVER_OPTION_HIGH_OVERHEAD = 0x4,
    D3D12_DUMP_FILE_DRIVER_OPTION_NO_DATA = 0x8,
    D3D12_DUMP_FILE_DRIVER_OPTION_SHADER_REGISTERS = 0x10,
    D3D12_DUMP_FILE_DRIVER_OPTION_RESOURCES = 0x20,
    D3D12_DUMP_FILE_DRIVER_OPTION_EVENT_MARKERS = 0x40,
} D3D12_DUMP_FILE_DRIVER_OPTIONS;
```

#### Constants

`D3D12_DUMP_FILE_DRIVER_OPTION_NO_OVERHEAD`

Collect driver data without tracking overhead. This is the default request.

`D3D12_DUMP_FILE_DRIVER_OPTION_MEDIUM_OVERHEAD`

Track driver-selected data with medium overhead.

`D3D12_DUMP_FILE_DRIVER_OPTION_HIGH_OVERHEAD`

Track driver-selected data with high overhead.

`D3D12_DUMP_FILE_DRIVER_OPTION_NO_DATA`

Disable driver data collection. The dump can still include runtime and application data.

`D3D12_DUMP_FILE_DRIVER_OPTION_SHADER_REGISTERS`

Collect shader vector general purpose registers.

`D3D12_DUMP_FILE_DRIVER_OPTION_RESOURCES`

Track resources and collect existing and recently deleted resources.

`D3D12_DUMP_FILE_DRIVER_OPTION_EVENT_MARKERS`

Track application and driver event markers.

<a id="id3d12devicedumpfile-configuredumpfile"></a>

### ID3D12DeviceDumpFile::ConfigureDumpFile

#### Declaration

```cpp
HRESULT ConfigureDumpFile(D3D12_DUMP_FILE_DRIVER_OPTIONS driverOptions);
```

#### Behavior

The method selects the data the driver tracks during execution and collects for the dump. The runtime records the new settings if the driver accepts them.

#### Parameters

[`driverOptions`](#d3d12_dump_file_driver_options)

Input. Select supported options from the [driver options mask](#d3d12_feature_data_dump_file). When multiple overhead levels are selected, the highest takes effect. `D3D12_DUMP_FILE_DRIVER_OPTION_NO_DATA` requests no driver data.

#### Return values

The method returns `DXGI_ERROR_UNSUPPORTED` in a 32-bit Windows process. The debug layer returns `E_INVALIDARG` for an unsupported collection option or a combination of `D3D12_DUMP_FILE_DRIVER_OPTION_NO_DATA` with another flag. The runtime returns `E_FAIL` if the driver tier is `D3D12_DUMP_FILE_DRIVER_TIER_NOT_SUPPORTED`. Otherwise it returns the driver’s result. The debug layer reports a diagnostic for `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`.

<a id="id3d12devicedumpfile-setdumpfilecallbacks"></a>

### ID3D12DeviceDumpFile::SetDumpFileCallbacks

#### Declaration

```cpp
void SetDumpFileCallbacks(
    D3D12_DUMPFILEBEGINCALLBACK pBeginCallback,
    D3D12_DUMPFILEENDCALLBACK pEndCallback);
```

#### Behavior

The method sets the application callbacks for dump creation. The callbacks may overlap final device destruction. Neither callback may acquire or release owning references to the device or call APIs that require the global runtime lock, such as device creation.

Device destruction waits for an in-progress callback to return, and no callback starts after destruction has begun. As a result, the device and its `ID3D12DeviceDumpFile` interface remain valid for the duration of each callback, without any additional reference or synchronization by the application.

To call `ID3D12DeviceDumpFile` methods from a callback, obtain the interface before setting the callbacks, and store a non-owning pointer to it in application-owned state that the callback can access (the callbacks do not receive a device or context parameter). Use that pointer only inside the callback.

The callbacks may take application-owned locks, but must not wait on a lock that an application thread can hold while releasing its last reference to the device. Final release waits for the callback to return, so this would deadlock.

The only `ID3D12DeviceDumpFile` methods that may be called from the callbacks are `AddBlobToDumpFile` (begin callback only) and `GetDeviceErrorCode`. Other device or interface methods must not be called from the callbacks.

#### Parameters

[`pBeginCallback`](#d3d12_dumpfilebegincallback)

Input. The function the runtime calls before creating the dump.

[`pEndCallback`](#d3d12_dumpfileendcallback)

Input. The function the runtime calls after the attempt, including when the begin callback declines creation.

#### Return values

None.

<a id="d3d12_dumpfilebegincallback"></a>

### D3D12_DUMPFILEBEGINCALLBACK

#### Declaration

```cpp
typedef UINT (*D3D12_DUMPFILEBEGINCALLBACK)(UINT64 flags);
```

#### Behavior

The callback may call [AddBlobToDumpFile](#id3d12devicedumpfile-addblobtodumpfile) without acquiring a device reference.

#### Parameters

`flags`

Reserved. The runtime passes zero.

#### Return values

Return `1` to create the dump or `0` to skip it.

<a id="d3d12_dumpfileendcallback"></a>

### D3D12_DUMPFILEENDCALLBACK

#### Declaration

```cpp
typedef void (*D3D12_DUMPFILEENDCALLBACK)(const wchar_t* pDumpPath);
```

#### Behavior

The application can copy a successfully created file during this callback. Unless [local retention](#id3d12devicedumpfile-retaindumpfile) is enabled, the runtime attempts to delete the local file after the callback returns.

#### Parameters

`pDumpPath`

The path to the completed file. The runtime passes a null pointer on failure and an empty string when the begin callback skips creation.

#### Return values

None.

<a id="id3d12devicedumpfile-addblobtodumpfile"></a>

### ID3D12DeviceDumpFile::AddBlobToDumpFile

#### Declaration

```cpp
HRESULT AddBlobToDumpFile(void* pBlob, UINT sizeBytes, UINT64 metadata);
```

#### Behavior

Applications must call this method only from the [begin callback](#d3d12_dumpfilebegincallback). Each successful call copies one blob and its metadata. The application can reuse the storage when the method returns.

#### Parameters

`pBlob`

Input. A non-null pointer to the bytes to copy.

`sizeBytes`

Input. The number of bytes to copy. It must be greater than zero.

`metadata`

Input. An application-defined value associated with the blob.

#### Return values

The method returns `S_OK` after copying the data. It returns `DXGI_ERROR_UNSUPPORTED` in a 32-bit Windows process. On 64-bit Windows the runtime returns `E_FAIL` outside the begin callback. The debug layer validates the blob before this callback check. Without the debug layer the runtime validates it after the check. Validation returns `E_INVALIDARG` for a null pointer or zero size and `E_OUTOFMEMORY` if adding the blob would exceed the 2 MB total blob-data limit, excluding metadata.

<a id="id3d12devicedumpfile-retaindumpfile"></a>

### ID3D12DeviceDumpFile::RetainDumpFile

#### Declaration

```cpp
void RetainDumpFile(BOOL retain);
```

#### Behavior

The runtime reads the device’s local retention setting before calling the begin callback. Changes during a callback do not affect the current dump.

#### Parameters

`retain`

Input. Set to `TRUE` to keep the local file after processing or `FALSE` to request deletion. Retention is off by default. D3DConfig can select the initial setting. The setting persists until changed or the device is destroyed.

#### Return values

None.

<a id="d3d12_device_error_code"></a>

### D3D12_DEVICE_ERROR_CODE

```cpp
typedef enum D3D12_DEVICE_ERROR_CODE
{
    D3D12_DEVICE_ERROR_NONE = 0,
    D3D12_DEVICE_ERROR_DEVICE_HUNG = 7,
    D3D12_DEVICE_ERROR_PAGE_FAULT = 9,
    D3D12_DEVICE_ERROR_UNKNOWN = 0x88000000,
} D3D12_DEVICE_ERROR_CODE;
```

#### Constants

`D3D12_DEVICE_ERROR_NONE`

No device error has been recorded.

`D3D12_DEVICE_ERROR_DEVICE_HUNG`

The device hung.

`D3D12_DEVICE_ERROR_PAGE_FAULT`

A GPU page fault occurred.

`D3D12_DEVICE_ERROR_UNKNOWN`

The error has no more specific classification.

<a id="id3d12devicedumpfile-getdeviceerrorcode"></a>

### ID3D12DeviceDumpFile::GetDeviceErrorCode

#### Declaration

```cpp
D3D12_DEVICE_ERROR_CODE GetDeviceErrorCode();
```

#### Behavior

The runtime records the device error category when processing an operating system notification, before attempting to create a dump. For the device removal `HRESULT`, see [device removal status](#device-removal).

#### Return values

The method returns the recorded [device error code](#d3d12_device_error_code). The initial value is `D3D12_DEVICE_ERROR_NONE`.

<a id="driver-marker-allocation-comment"></a>

## Driver marker, allocation and shader comment queries

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_SET_MARKER )( D3D12DDI_HCOMMANDLIST hCommandList, UINT64 Marker );

typedef VOID ( APIENTRY* PFND3D12DDI_GET_DEBUG_ALLOCATION_INFO_0014 )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HANDLE_AND_TYPE Object,
    _Inout_ UINT* pNumVirtualAddressInfos,
    _Out_writes_to_opt_(*pNumVirtualAddressInfos, *pNumVirtualAddressInfos) D3D12DDI_DEBUG_VIRTUAL_ADDRESS_ALLOCATION_INFO_0012* pVirtualAddressInfos,
    _Inout_ UINT* pNumKMTInfos,
    _Out_writes_to_opt_(*pNumKMTInfos, *pNumKMTInfos) D3D12DDI_DEBUG_KMT_ALLOCATION_INFO_0014* pKMTInfos
    );

typedef struct D3D12DDI_DEBUG_VIRTUAL_ADDRESS_ALLOCATION_INFO_0012
{
    UINT32 PhysicalAdapterIndex;
    D3D12DDI_GPU_VIRTUAL_ADDRESS StartAddress;
    D3D12DDI_GPU_VIRTUAL_ADDRESS EndAddress;
} D3D12DDI_DEBUG_VIRTUAL_ADDRESS_ALLOCATION_INFO_0012;

typedef struct D3D12DDI_DEBUG_KMT_ALLOCATION_INFO_0014
{
    UINT32 PhysicalAdapterIndex;
    D3DKMT_HANDLE hAllocation;
    UINT64 Offset;
    UINT64 Size;
} D3D12DDI_DEBUG_KMT_ALLOCATION_INFO_0014;

typedef HRESULT ( APIENTRY* PFND3D12DDI_RETRIEVE_SHADER_COMMENT_0003 )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_HPIPELINESTATE hPipelineState, _Out_writes_z_(*CharacterCountIncludingNullTerminator) WCHAR * pBuffer, _Inout_ SIZE_T * CharacterCountIncludingNullTerminator );
```

### PFND3D12DDI_SET_MARKER

SetMarker receives a `UINT64` runtime marker sequence number, not the application's metadata/pointer/byte count tuple. The 3D and video command list tables use the same driver command list handle for this DDI.

#### Parameters

`hCommandList`

Driver command list for the operation.

`Marker`

Runtime marker sequence number.



### PFND3D12DDI_GET_DEBUG_ALLOCATION_INFO_0014

GetDebugAllocationInfo reports per-physical-adapter GPU ranges and kernel allocation records through independent count/array pairs. Null arrays query sizes. The driver reports current counts even if they changed since an earlier query and must not exceed supplied capacities.

#### Parameters

`hDevice`

Driver device receiving the call.

`Object`

Driver object handle and object kind identifying the allocation query target.

`pNumVirtualAddressInfos`

[in, out] Input array capacity and returned GPU address-range count.

`pVirtualAddressInfos`

[out, optional] Receives GPU virtual address-range records.

`pNumKMTInfos`

[in, out] Input array capacity and returned kernel allocation-record count.

`pKMTInfos`

[out, optional] Receives kernel allocation records.



### PFND3D12DDI_RETRIEVE_SHADER_COMMENT_0003

RetrieveShaderComment counts `WCHAR` elements including the terminator. The runtime converts the byte count used by `WKPDID_CommentStringW`.

#### Parameters

`hDevice`

Driver device receiving the call.

`hPipelineState`

Driver pipeline state handle.

`pBuffer`

[out] Destination storage for the shader comment string.

`CharacterCountIncludingNullTerminator`

[in, out] Input character capacity and returned character count, including the terminating `WCHAR`.

