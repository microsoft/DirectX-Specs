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

An application should be able to ask whether a single buffer SRV or UAV can
span a given number of elements **before** it creates the descriptor. Add a
driver capability that `CheckFeatureSupport` exposes and the runtime uses
to validate view creation. A limit applies to one view, not to the allocation.
Larger buffers remain usable through multiple smaller views.

## Motivation

Consider a 384 MiB buffer. An `R8_UINT` UAV covering the buffer has
402,653,184 elements. A raw UAV covering the same bytes has 100,663,296
32-bit elements. Both fit in `NumElements`, but a hypothetical device with a
268,435,456 typed-element limit cannot represent the first view. Neither allocation
success nor available video memory answers this question.

Today, `TryCreateUnorderedAccessView` can report a runtime validation error.
It cannot obtain a recoverable rejection from the driver's `void` descriptor
creation call. If a driver silently truncates a view, an application may only
notice when it reads back incorrect results. Probing by writing near the end
of the buffer is neither a capability query nor a safe allocation strategy.

The proposed contract lets applications partition work, gives the runtime a
deterministic rejection rule, and lets conformance tests distinguish an
unsupported size from an incorrect implementation of a supported size.

## Proposed solution

Let an application query the maximum count for the view it intends to
create. The runtime would derive the answer from cached driver capabilities
and use the same calculation to reject oversized views before calling the
driver. No change to the descriptor creation callback is needed.

## Detailed design

### D3D API additions

Add `D3D12_FEATURE_BUFFER_VIEW_LIMITS` and a corresponding feature-data
structure. The names and layout below are illustrative, not assigned ABI.

```cpp
struct D3D12_FEATURE_DATA_BUFFER_VIEW_LIMITS
{
    // Inputs: the same interpretation as the corresponding buffer descriptor.
    D3D12_DESCRIPTOR_RANGE_TYPE ViewType; // SRV or UAV only
    DXGI_FORMAT Format;
    UINT StructureByteStride;
    BOOL Raw;

    // Output: inclusive maximum for a single otherwise valid view.
    UINT64 MaxElementCount;
};
```

Use the descriptor's typed format with zero stride, `UNKNOWN` with a nonzero
structure stride, or `R32_TYPELESS` with zero stride and `Raw = TRUE`.
Counts are respectively format elements, structures, or 32-bit words.
The query does not enable unsupported formats, UAV operations, or byte-offset
views. Invalid combinations return `E_INVALIDARG`. A successful query for a
supported combination returns a nonzero limit, stable for the device lifetime.
The limit is independent of current residency and of the view's starting
offset. Resource bounds, alignment and other validity rules still apply.

```cpp
D3D12_FEATURE_DATA_BUFFER_VIEW_LIMITS limits = {};
limits.ViewType = D3D12_DESCRIPTOR_RANGE_TYPE_UAV;
limits.Format = DXGI_FORMAT_R8_UINT;
HRESULT hr = device->CheckFeatureSupport(
    D3D12_FEATURE_BUFFER_VIEW_LIMITS, &limits, sizeof(limits));
```

If the query succeeds with `MaxElementCount = 268435456`, the application
can cover the example with two `R8_UINT` views: `(FirstElement, NumElements)`
of `(0, 268435456)` and `(268435456, 134217728)`. The second view is legal even
though its first element is at the limit. The shader indexes each view from
zero and can receive a separate base index for global coordinates.

### DDI changes

Introduce a versioned driver caps query through `GetCaps`, not a new
descriptor-creation callback. A candidate encoding is one pair of inclusive
limits per access type (SRV, UAV) and interpretation (typed, structured,
raw): maximum element count and maximum byte span. Cache these six pairs at
device initialization. For element width `w`, the effective count is the
lesser of the element ceiling and the byte ceiling divided by `w`, rounded
down. A driver with only a count restriction can report `UINT64_MAX` for
the byte ceiling. Neither ceiling may weaken existing API guarantees.

For example, a 2 GiB span ceiling permits at most 134,217,728 structures of
16 bytes but only 67,108,864 structures of 32 bytes. A single device-wide
element count cannot describe both. The API exposes the effective answer,
not the encoding. Confirm that these pairs are expressive enough
before fixing the DDI; prefer a format-specific table if equal-width formats
have different limits. Underreporting previously working cases could break
applications once validation enforces the result.

### Runtime validation

Use the same cached calculation for the query, core runtime and debug layer.
No driver round trip is needed during descriptor creation. For a non-null
buffer, validate the **selected range** as follows:

- Element descriptors: compare `NumElements`, not `FirstElement + NumElements`,
  with the effective limit. Validate resource bounds separately.
- Byte-offset descriptors: resolve `Size == 0` to the remaining bytes after
  checking `Offset`. Apply the existing range and alignment rules. Compare
  typed and structured counts using exact division by element width. For raw
  views, compare the byte span against the raw byte ceiling and count any
  partial final word toward the word ceiling. Do not round a request down
  to make it fit. Use overflow-safe 64-bit arithmetic.
- At or below the limit, do not reject on count grounds. Above it, reject
  before calling the driver. `ID3D12Device15::TryCreateShaderResourceView`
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

On reporting drivers, enforce the same rule irrespective of whether the app
queried the feature. Before rollout, check previously accepted descriptors
against proposed caps, particularly for the `void` APIs where new validation
failures can remove the device. Decide whether SDK-version gating is needed.

## Testing

- Use a test driver with independently varied SRV/UAV, count and byte limits.
  Compare query results and creation at limit minus one, at the limit and
  one above. Use a resource large enough that bounds checks cannot explain
  the rejection. Verify no creation DDI call, no destination change and a
  usable device after `TryCreate*` rejection. Test the `void` path separately.
- Exercise nonzero starts, explicit byte sizes, size-to-end, large offsets,
  overflow, raw alignment, multiple structure strides, and unsupported
  queries. Check legacy-driver behavior and equivalence of descriptor forms.
  Do not form an unrepresentable limit-plus-one descriptor.
- On WARP and hardware, use one descriptor per tested range. Validate SRV
  reads from known data and UAV writes by independent, chunked readback.
  Check every element, including the last. Cross 2^27 elements only where
  supported. When the maximum is impractical to allocate, report the exact
  range exercised; keep boundary rejection coverage in test-driver tests.

## Alternatives considered

- **Require all views to span every allocation.** Allocation and descriptor
  limits are different. This would impose a new hardware requirement.
- **Return an HRESULT from the creation DDI.** This still requires trial
  creation to plan a workload and changes a frequently used interface.
- **Expose only a larger-than-2^27 bit.** It does not tell the application
  where to split the next view or address stride-dependent limits.

## Review questions and stakeholders

Provisional stakeholders: D3D12 runtime and debug layer, driver developers,
WARP, HLK, PIX capture/replay, and application and translation-layer authors.

1. What minima are already guaranteed for each interpretation? Confirm raw
   addressability separately from descriptor length. The SDK exponent `27`
   alone does not establish a universal maximum.
2. Can drivers express their actual limits using the proposed pairs? Are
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

[views]: https://github.com/microsoft/DirectX-Specs/blob/master/d3d/D3D12RevisedCreateViews.md
[unified]: https://github.com/microsoft/DirectX-Specs/pull/272
[binding]: https://github.com/microsoft/DirectX-Specs/blob/0c2384cdf4b67fd09187ceff062d33bedd878079/d3d/unified/binding.md#buffer-view-kinds
[caps]: https://github.com/microsoft/DirectX-Specs/blob/0c2384cdf4b67fd09187ceff062d33bedd878079/d3d/unified/devices-and-capabilities.md
[roots]: https://github.com/microsoft/DirectX-Specs/blob/master/d3d/ResourceBinding.md
