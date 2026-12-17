---
title: "NNNN - D3D12 buffer view limits"
draft: true
params:
  authors:
    - amarpMSFT: Amar Patel
  sponsors:
    - tbd: TBD
  status: Idea
---

# D3D12 buffer view limits

## Introduction

The existing buffer texel requirement guarantees 2^27 (134,217,728) elements
for an otherwise valid typed buffer view, subject to resource and format
requirements. That is a floor, not a universal ceiling. This proposal lets
applications discover how far beyond that guarantee a device can go without
raising the minimum. The limits apply to one SRV or UAV, not to the allocation.

## Motivation

Consider an application that successfully allocates a 384 MiB buffer and
wants one `R8_UINT` UAV covering it. Each texel occupies one byte.

- **Specification guarantee:** 2^27 texels cover 128 MiB for this format.
  The SDK defines [`D3D12_REQ_BUFFER_RESOURCE_TEXEL_COUNT_2_TO_EXP`][exponent]
  as 27.
- **Hypothetical device:** it supports twice that count, 2^28 texels
  (256 MiB), and its byte limit is at least 384 MiB.
- **Application request:** 402,653,184 texels (384 MiB). This fits in
  `NumElements` but exceeds both the guarantee and this device's limit.

The device meets the requirement. The application needs two views, but
neither allocation success nor available video memory tells it where to split.

Today, `TryCreateUnorderedAccessView` can report a runtime validation error.
It cannot obtain a recoverable rejection from the driver's `void` descriptor
creation call. If a driver silently truncates a view, an application may only
notice when it reads back incorrect results. Probing by writing near the end
of the buffer is neither a capability query nor a safe allocation strategy.

The proposed contract lets applications partition work, gives the runtime a
deterministic rejection rule, and lets conformance tests distinguish an
unsupported size from an incorrect implementation of a supported size.

## Proposed solution

Report device-wide limits once for typed, structured and raw buffer views.
Applications can plan their views without querying each format, stride or
access type. The runtime uses the same limits to reject oversized views
before calling the driver. No change to the creation callback is needed.

## Detailed design

### D3D API additions

Add `D3D12_FEATURE_BUFFER_VIEW_LIMITS` and a corresponding feature-data
structure. The names and layout below are illustrative, not assigned ABI.

```cpp
struct D3D12_FEATURE_DATA_BUFFER_VIEW_LIMITS
{
    UINT64 MaxTypedBufferElements;
    UINT64 MaxTypedBufferBytes;
    UINT64 MaxStructuredBufferStructures;
    UINT64 MaxStructuredBufferBytes;
    UINT64 MaxRawBufferBytes;
};
```

All five fields are outputs. Each is an inclusive, nonzero limit shared by
SRVs and UAVs, stable for the device lifetime and independent of residency
and starting offset. Resource bounds, format support, alignment and existing
shader addressing rules still apply.

```cpp
D3D12_FEATURE_DATA_BUFFER_VIEW_LIMITS limits = {};
HRESULT hr = device->CheckFeatureSupport(
    D3D12_FEATURE_BUFFER_VIEW_LIMITS, &limits, sizeof(limits));
```

For the hypothetical device, the application can use two `R8_UINT` views
with `(FirstElement, NumElements)`
of `(0, 268435456)` and `(268435456, 134217728)`. The second view is legal even
though its first element is at the limit. The shader indexes each view from
zero and can receive a separate base index for global coordinates.

### Deriving a usable range

For a typed view, divide `MaxTypedBufferBytes` by the format width in bytes,
round down and take the smaller of that result and `MaxTypedBufferElements`.
For a structured view, use `MaxStructuredBufferBytes`, the structure stride
and `MaxStructuredBufferStructures` instead. For raw views, divide
`MaxRawBufferBytes` by four to obtain the maximum number of 32-bit words.
Call the resulting count `N`.

An element descriptor can encode at most `min(N, UINT_MAX)` elements.
For example, 4 GiB of `R8_UINT` data requires 2^32 elements, one more than
`NumElements` can encode. Never narrow that count to `UINT`. Split the view
or, if `CreateByteOffsetViewsSupported` is true and the range is otherwise
legal, use a byte-offset descriptor. A larger size field alone does not
extend shader addressing.

Both ceilings matter even when width is the only format dependency.
Suppose typed views support 2^31 elements and 4 GiB. `R8_UINT` hits the
element ceiling at 2 GiB, while `R32_UINT` hits the byte ceiling at 2^30
elements. One pair describes both cases without per-format queries.

Shader indexing and internal address arithmetic also differ. A 32-bit structure
index of `0x10000000` with a 16-byte stride starts at byte offset 2^32.
An implementation may therefore need wider internal arithmetic even though
the shader index fits in 32 bits. Raw instructions instead take byte offsets.
This proposal does not change the interpretation of the high bit or add
64-bit shader offsets; see [HLSL issue 307][hlsl].

### DDI changes

Add a versioned `GetCaps` result with the same five fields. The runtime
caches it at device creation. Drivers report `UINT64_MAX` for a constraint
that imposes no additional limit. Neither count nor byte limits may weaken
existing guarantees. A driver must support every otherwise valid range
within both applicable limits. Do not advertise this capability if the
shared limits cannot describe the device without breaking existing guarantees.

### Runtime validation

Use the same cached calculation for the query, core runtime and debug layer.
No driver round trip is needed during descriptor creation. For a non-null
buffer, validate the **selected range** as follows:

- Element descriptors: compare `NumElements`, not `FirstElement + NumElements`,
  with `min(N, UINT_MAX)`. Validate resource bounds separately.
- Byte-offset descriptors: resolve `Size == 0` to the remaining bytes after
  checking `Offset`. Apply the existing range and alignment rules. Require
  exact divisibility by format width, structure stride or four bytes for
  raw `R32_TYPELESS`, respectively. Reject partial elements, including a
  partial final raw word. Compare the quotient with `N` using overflow-safe
  64-bit arithmetic.
- At or below the limit, do not reject on count grounds. Above it, reject
  before calling the driver. As declared on [ID3D12Device15][device15] in
  the public SDK (not the earlier design's Device16), `TryCreateShaderResourceView`
  and `TryCreateUnorderedAccessView` return `E_INVALIDARG`, leave the
  destination unchanged and do not remove the device for this error.
  The ordinary `void` methods follow their existing invalid-view path.
  Report the requested and supported counts, units and view kind in the
  debug message. Never clamp or wrap the descriptor.

This does not change null descriptors, UAV counters, shader addressing,
resource allocation limits, CBVs, RTVs, textures, HLSL or DXIL. Root SRVs
and UAVs bind GPU addresses without a declared range; this check cannot
validate them. Root-address coverage is a separate conformance question.

### WARP, PIX and tooling

WARP should report the limits its descriptor storage and shader execution
can honor, not derive them from host memory. PIX should record feature-query
results and check captured view ranges against the replay device. If a view
cannot be represented, identify the descriptor and both limits rather than
silently shortening the replayed range. Update SDK headers, debug messages
and capability viewers together; no compiler or shader model change is needed.

## Transition Strategy for Breaking Changes

An older runtime may reject the unknown feature selector with `E_INVALIDARG`.
On a new runtime with a driver that lacks the caps DDI, propose returning
`DXGI_ERROR_UNSUPPORTED` for a valid query and retaining existing creation
behavior. Neither case supplies a limit. Applications should use established
portable ranges or smaller views, not assume unlimited support. Do not use a
historical minimum as an enforced maximum on older drivers.

Gate enforcement on the application's effective D3D12 SDK version, not
the installed driver version. Applications targeting SDKs before the one
introducing this feature retain existing validation for both `void` and
`TryCreate*` methods, even after a driver starts reporting limits. A driver
update alone must not turn a working `void` call into device removal.

For applications targeting the introducing SDK or later on a reporting
driver, enforce the limits whether or not the application issued the query.
The query is informational, not an opt-in switch. Assign the SDK threshold
when the feature version is allocated.

## Testing

- Use a test driver with independently varied count and byte limits. Verify
  identical limits for SRVs and UAVs of the same kind.
  Compare query results and creation at limit minus one, at the limit and
  one above. Use a resource large enough that bounds checks cannot explain
  the rejection. Verify no creation DDI call, no destination change and a
  usable device after `TryCreate*` rejection. Test the `void` path separately.
- Exercise nonzero starts, explicit byte sizes, size-to-end, large offsets,
  overflow, partial raw words, multiple structure strides, and unsupported
  queries. Test `UINT_MAX` and 2^32 without narrowing the latter. Check
  equivalent descriptor forms where both can represent the range.
- Repeat with legacy and reporting drivers on both sides of the SDK gate,
  with and without a prior query. Verify that updating only the driver
  preserves previously working calls for older applications.
- On WARP and hardware, use one descriptor per tested range. Validate SRV
  reads from known data and UAV writes by independent, chunked readback.
  Check every element, including the last. Cross 2^27 elements only where
  supported. When the maximum is impractical to allocate, report the exact
  range exercised; keep boundary rejection coverage in test-driver tests.

## Alternatives considered

- **Query each format, stride and access type.** This adds permutations to
  both application setup and validation. Revisit only if shared limits
  cannot represent meaningful hardware differences.
- **Require all views to span every allocation.** Allocation and descriptor
  limits are different. This would impose a new hardware requirement.
- **Return an HRESULT from the creation DDI.** This still requires trial
  creation to plan a workload and changes a frequently used interface.
- **Expose only a larger-than-2^27 bit.** It does not tell the application
  where to split the next view or address stride-dependent limits.

## Review questions and stakeholders

Provisional stakeholders: D3D12 runtime and debug layer, driver developers,
WARP, HLK, PIX capture/replay, and application and translation-layer authors.

1. How should existing raw byte-addressing guarantees be documented
   separately from descriptor length?
2. Can drivers express their actual limits using the five fields? Are
   counter-backed UAVs, node-specific limits or byte-offset forms distinct?
3. Should legacy drivers expose a guaranteed lower bound with an explicit
   validity flag instead of an unsupported query? Confirm rollout behavior
   for existing applications before making validation mandatory.

## Prior work and specification placement

- [D3D12 Revised Create Views][views] defines both byte-offset descriptors
  and recoverable validation. Add the query to API Design, the range rule
  to both SRV and UAV sections, and capability reporting to DDI Design.
- In the [unified D3D12 draft][unified], place the rule beside
  [Buffer view kinds][binding] and the query under
  [Devices and capabilities][caps]. Keep one normative definition.
- [Resource Binding][roots] explains why root descriptors have no view
  length. Its shader declaration range limit is not a buffer element limit.

[exponent]: https://github.com/microsoft/DirectX-Headers/blob/656fef2c2310bf41060741887713670718917655/include/directx/d3d12.h#L1417
[device15]: https://github.com/microsoft/DirectX-Headers/blob/656fef2c2310bf41060741887713670718917655/include/directx/d3d12.h#L30280-L30300
[hlsl]: https://github.com/microsoft/hlsl-specs/issues/307
[views]: https://github.com/microsoft/DirectX-Specs/blob/master/d3d/D3D12RevisedCreateViews.md
[unified]: https://github.com/microsoft/DirectX-Specs/pull/272
[binding]: https://github.com/microsoft/DirectX-Specs/blob/0c2384cdf4b67fd09187ceff062d33bedd878079/d3d/unified/binding.md#buffer-view-kinds
[caps]: https://github.com/microsoft/DirectX-Specs/blob/0c2384cdf4b67fd09187ceff062d33bedd878079/d3d/unified/devices-and-capabilities.md
[roots]: https://github.com/microsoft/DirectX-Specs/blob/master/d3d/ResourceBinding.md
