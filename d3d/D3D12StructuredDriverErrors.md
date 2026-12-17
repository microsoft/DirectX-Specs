# D3D12: Structured Driver Errors

> **Proposal status:** This document is open for public feedback and is not an approved or shipping contract.

## Contents

- [Summary](#summary)
- [Proposed DDI](#proposed-ddi)
- [Adding error domains and data versions](#adding-error-domains-and-data-versions)
- [ExecuteTileMappings example](#executetilemappings-example)
- [Native fence signal errors](#native-fence-signal-errors)
- [Spec History](#spec-history)

## Summary

Structured driver errors, introduced in **DDI 0132**, report runtime-defined failures from the UMD to the D3D12 runtime. They are not driver-authored debug messages and are not gated by debug-layer enablement. The runtime may use them for error handling, DRED, telemetry, or a D3D12 debug message.

## Proposed DDI

The following reporting DDIs are introduced in DDI 0132. The new callbacks are appended after the unchanged DDI 0130 callback-table prefix; the DDI 0129 and 0130 layouts are unchanged.

The UMD uses these reporting callbacks only when it negotiates DDI 0132 or later. Earlier DDI versions use their existing error callbacks without this structured metadata. Both reporting fields are part of the fixed DDI 0132 callback-table layout, and newer tables preserve that prefix; feature availability does not omit fields or change their offsets.

```c++
typedef enum D3D12DDI_DRIVER_ERROR_DOMAIN_0132
{
    D3D12DDI_DRIVER_ERROR_DOMAIN_EXECUTE_TILE_MAPPINGS_0132 = 1,
    D3D12DDI_DRIVER_ERROR_DOMAIN_NATIVE_FENCE_SIGNAL_0132 = 2,
} D3D12DDI_DRIVER_ERROR_DOMAIN_0132;

typedef struct D3D12DDI_DRIVER_ERROR_0132
{
    D3D12DDI_DRIVER_ERROR_DOMAIN_0132 ErrorDomain;
    UINT                              ErrorDataVersion;
    UINT                              ErrorDataSize;
    CONST VOID*                       pErrorData;
} D3D12DDI_DRIVER_ERROR_0132;

typedef HRESULT (APIENTRY CALLBACK*
    PFND3D12DDI_REPORT_STRUCTURED_ERROR_CB_0132)(
        D3D12DDI_HRTDEVICE hRTDevice,
        _In_ CONST D3D12DDI_DRIVER_ERROR_0132* pError);

typedef HRESULT (APIENTRY CALLBACK*
    PFND3D12DDI_REPORT_COMMAND_LIST_STRUCTURED_ERROR_CB_0132)(
        D3D12DDI_HRTCOMMANDLIST hRTCommandList,
        _In_ CONST D3D12DDI_DRIVER_ERROR_0132* pError);

typedef struct D3D12DDI_CORELAYER_DEVICECALLBACKS_0132
{
    // ... all D3D12DDI_CORELAYER_DEVICECALLBACKS_0130 fields, unchanged ...
    PFND3D12DDI_REPORT_STRUCTURED_ERROR_CB_0132              pfnReportStructuredErrorCb;
    PFND3D12DDI_REPORT_COMMAND_LIST_STRUCTURED_ERROR_CB_0132 pfnReportCommandListStructuredErrorCb;
} D3D12DDI_CORELAYER_DEVICECALLBACKS_0132;
```

The runtime validates the error domain, data version, exact data size, and domain-specific values before accepting and copying the data. The reporting callbacks only validate and copy metadata; accepting a report does not itself remove the device or invalidate the command list. Failure processing occurs in the corresponding existing error callback.

Device-level errors use `pfnReportStructuredErrorCb` followed by `pfnSetErrorCb` on the same CPU thread and for the same device. The UMD must invoke that error callback before issuing another device-level structured report on that thread. Command-list recording errors use `pfnReportCommandListStructuredErrorCb` followed by `pfnSetCommandListErrorCb`, serialized with recording on that command list.

For the ETM and native-fence domains defined here, device-level reports are followed by `pfnSetErrorCb` reporting device removal (`D3DDDIERR_DEVICEREMOVED`). Structured metadata is diagnostic: rejecting it does not change the requirement to invoke the existing error callback or the operation's failure behavior.

Non-null envelope and payload pointers must refer to readable memory of the declared sizes for the duration of the reporting callback. The reporting callbacks return `S_OK` after accepting and copying the error data. A null pointer, unknown domain, unsupported version, incorrect data size, or invalid domain-specific value is rejected with `E_INVALIDARG`; any failure means that report was not retained. The return value is diagnostic only, and the UMD must call the corresponding error callback regardless of the result.

Acceptance does not guarantee a separate debug message for every report.

## Adding error domains and data versions

An error domain groups related errors with a shared error-data contract, not necessarily every error for a feature. A feature can define separate domains for operations with different payloads.

To add a domain, add an `ErrorDomain` value in the next DDI revision and define the domain's error-code enum, initial error-data version value and structure, and runtime behavior.

Error-code values are scoped by `ErrorDomain` and do not need to be globally unique. A new domain may define its own numbering, typically beginning at 1 with 0 reserved for no or unknown error.

To change an existing domain's error data, keep the old structure valid and define a new DDI-suffixed structure and version value. The UMD uses only domains, error codes, operations and data versions available in the negotiated runtime DDI version. Runtimes supporting these callbacks reject unknown or unsupported values with `E_INVALIDARG`. Adding an error code that uses an existing data layout does not require a new `ErrorDataVersion`.

## ExecuteTileMappings example

ExecuteTileMappings defines a domain-specific error-code enum and includes that typed code in its error data:

```c++
#define D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_DATA_VERSION_NONE 0u
#define D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_DATA_VERSION_0132 1u

typedef enum D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_CODE_0132
{
    D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_OUT_OF_RESOURCE_BOUNDS_0132   = 1,
    D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_OUT_OF_TILEPOOL_BOUNDS_0132   = 2,
    D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_UNEXPECTED_END_OF_BUFFER_0132 = 3,
    D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_INVALID_TOKEN_0132            = 4,
    D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_INVALID_TILEPOOL_0132         = 5,
    D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_INVALID_RESOURCE_0132         = 6,
    D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_INCOMPATIBLE_BOX_MAPPING_0132 = 7,
} D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_CODE_0132;

typedef struct D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_DATA_0132
{
    D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_CODE_0132 ErrorCode;
    UINT64                                         TokenByteOffset;
} D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_DATA_0132;
```

The driver reports `D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_DATA_VERSION_0132` and `sizeof(D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_DATA_0132)`. `ErrorCode` is not a `D3D12_MESSAGE_ID`. The runtime maps ETM's domain-local codes 1–7 to the existing `DXGK_GENERAL_ERROR_CODE` values 128–134 so kernel-backed and UMD-only implementations produce the same D3D12 error. `TokenByteOffset` is relative to `ArgumentBufferOffset` and is not a GPU virtual address.

If ETM later adds error data, it preserves the original structure and defines a new version:

```c++
#define D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_DATA_VERSION_01XX 2u

typedef struct D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_DATA_01XX
{
    D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_CODE_0132 ErrorCode;
    UINT64                                         TokenByteOffset;
    UINT64                                         AdditionalInformation;
} D3D12DDI_EXECUTE_TILE_MAPPINGS_ERROR_DATA_01XX;
```

## Native fence signal errors

The initial version of this domain covers errors detected while recording or submitting GPU signals to two-participant peer-to-peer native fences whose peer-doorbell connection has succeeded at least once. A UMD that reports
`PeerToPeerNativeFencesSupported` and negotiates DDI 0132 or later must use this domain when it detects that a GPU signal targets
a fence whose underlying synchronization object has entered the terminal `AlwaysSignaled` state.
The requirement is part of the peer-to-peer native fence contract, not a separately optional
capability. Earlier DDI versions retain their existing error-callback behavior. No reporting requirement is defined for other native fence types.

Reports for other fence types, external-signaler P2P fences, fences whose P2P connection has never succeeded, or fences owned by another device are rejected with `E_INVALIDARG`. Termination may disconnect an established doorbell; that does not make the fence ineligible for reporting.

The DDI that introduces this domain defines:

```c++
#define D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_DATA_VERSION_NONE          0u
#define D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_DATA_VERSION_0132          1u

typedef enum D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_CODE_0132
{
    D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_NONE_0132 = 0,
    D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_FENCE_TERMINATED_0132 = 1,
} D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_CODE_0132;

typedef enum D3D12DDI_NATIVE_FENCE_SIGNAL_OPERATION_0132
{
    D3D12DDI_NATIVE_FENCE_SIGNAL_OPERATION_SIGNAL_BARRIER_RECORD_0132 = 1,
    D3D12DDI_NATIVE_FENCE_SIGNAL_OPERATION_SIGNAL_BARRIER_SUBMISSION_0132 = 2,
    D3D12DDI_NATIVE_FENCE_SIGNAL_OPERATION_COMMAND_QUEUE_SIGNAL_0132 = 3,
} D3D12DDI_NATIVE_FENCE_SIGNAL_OPERATION_0132;

typedef struct D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_DATA_0132
{
    D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_CODE_0132 ErrorCode;
    D3D12DDI_NATIVE_FENCE_SIGNAL_OPERATION_0132 SignalOperation;
    D3D12DDI_HRTFENCE hRTFence;
} D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_DATA_0132;
```

`D3D12DDI_NATIVE_FENCE_SIGNAL_ERROR_FENCE_TERMINATED_0132`
means that the UMD attempted to record or submit a GPU signal after the fence became permanently
unusable. For P2P fences subject to this requirement, DXGK represents this state as
`AlwaysSignaled`: the fence reads `UINT64_MAX`, its current value is mapped read-only, and its
doorbells are disconnected with `D3DDDI_DOORBELLSTATUS_DISCONNECTED_ABORT`.

For this initial data version, only `FENCE_TERMINATED` and the listed signal operations are valid. `NONE`, unknown error codes, and unknown operations are rejected with `E_INVALIDARG`.

`SignalOperation` identifies where the UMD detected the invalid signal:

| Value | Detection point | Structured callback |
|-|-|-|
| `SIGNAL_BARRIER_RECORD` | `pfnSignalBarrier` while recording the signal | `pfnReportCommandListStructuredErrorCb` |
| `SIGNAL_BARRIER_SUBMISSION` | `pfnExecuteCommandLists` while checking a recorded signal before submission | `pfnReportStructuredErrorCb` |
| `COMMAND_QUEUE_SIGNAL` | `pfnSignalFence` for `ID3D12CommandQueue::Signal` | `pfnReportStructuredErrorCb` |

`SIGNAL_BARRIER_RECORD` is valid only with the command-list reporting callback. The other two operations are valid only with the device reporting callback. A mismatched operation/callback pair is rejected with `E_INVALIDARG`.

`hRTFence` must identify a live runtime fence for the duration of the reporting callback.
The runtime checks its owning device and required native/P2P properties and copies the resulting
object identity with the rest of the report. Later processing uses that copy and does not require
the fence to remain alive after the reporting callback. The copied identity lets later diagnostics
correlate the failure with the fence's creation, sharing and teardown history.

The command-list callback identifies its command list through `hRTCommandList`; the device callback
identifies its reporting device through `hRTDevice`. The native-fence payload does not carry a
command-queue handle.

After the structured callback, the UMD always invokes the existing corresponding error callback:
`pfnSetCommandListErrorCb` for `SIGNAL_BARRIER_RECORD`, and `pfnSetErrorCb` for
`SIGNAL_BARRIER_SUBMISSION` or `COMMAND_QUEUE_SIGNAL`. The operation still ends in command-list
failure or device removal even if the structured callback rejects the report.

The UMD reports this error only when it detects an attempted GPU signal on a terminated fence
during recording or submission. `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` is a transient doorbell
reconnection result and is not reported.

## Spec History

| Version | Date | Details | Author |
|-|-|-|-|
| v0.6 | 17 December 2026 | Clarify negotiated-DDI availability, fixed callback layout, rejection/failure semantics and available report context | Zichuan Gong |
| v0.5 | 16 December 2026 | Move reporting to DDI 0132; clarify callback pairing, valid-memory requirements and copied fence identity | Zichuan Gong |
| v0.4 | 7 December 2026 | Scoped the native-fence error domain and payload to signal errors | Zichuan Gong |
| v0.3 | 4 December 2026 | Initially assigned reporting to DDI 0129; superseded by DDI 0132 in v0.5 | Zichuan Gong |
| v0.2 | 23 November 2026 | Added the native-fence error domain with mandatory peer-to-peer signal-on-terminated-fence reporting | Zichuan Gong |
| v0.1 | 15 October 2026 | Initial structured driver-error reporting proposal with ExecuteTileMappings as the first domain | Zichuan Gong |
