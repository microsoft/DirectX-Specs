# MPO Capability Queries for D3D12

## Summary

Two changes:

1. Support `ID3D12Device` in the existing DXGI overlay color-space query.
2. Expose kernel-backed output transform caps through DXGI.

## API

### Color-space support

Extend [`IDXGIOutput4::CheckOverlayColorSpaceSupport`](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/nf-dxgi1_4-idxgioutput4-checkoverlaycolorspacesupport) to accept D3D12 devices:

| Field | Direction | Meaning |
| --- | --- | --- |
| `Format` | Input | Overlay pixel format |
| `ColorSpace` | Input | DXGI color space |
| `pConcernedDevice` | Input | Accepts `ID3D12Device` |
| `pFlags` | Output | On `S_OK`, existing `DXGI_OVERLAY_COLOR_SPACE_SUPPORT_FLAG_PRESENT` semantics. The query returns `DXGI_ERROR_UNSUPPORTED` when the required runtime/driver path is unavailable. |

### Transform support

Expose kernel-backed caps through `IDXGIOutputN::GetMultiplaneOverlayCaps`:

```cpp
typedef enum DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS
{
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_ROTATION = 0x1,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_VERTICAL_FLIP = 0x2,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_HORIZONTAL_FLIP = 0x4,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_DEINTERLACE = 0x8,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_STEREO = 0x10,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_RGB = 0x20,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_YUV = 0x40,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_BILINEAR_FILTER = 0x80,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_HIGH_FILTER = 0x100,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_STRETCH_YUV = 0x200,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_STRETCH_RGB = 0x400,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_FULLSCREEN_POST_COMPOSITION = 0x800,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_HW_CURSOR = 0x1000,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_SHARED = 0x2000,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_LEGACY_OVERLAY = 0x4000,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_ROTATION_WITHOUT_INDEPENDENT_FLIP = 0x8000,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_IMMEDIATE = 0x10000,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_PLANE0_FOR_VIRTUAL_MODE_ONLY = 0x20000,
    DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS_HDR = 0x40000,
} DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS;

struct DXGI_MPO_CAPS
{
    UINT MaxPlanes;
    UINT MaxRGBPlanes;
    UINT MaxYUVPlanes;
    UINT OverlayCaps;
    float MaxStretchFactor;
    float MaxShrinkFactor;
    float PostCompositionMaxStretchFactor;
    float PostCompositionMaxShrinkFactor;
};

HRESULT IDXGIOutputN::GetMultiplaneOverlayCaps(DXGI_MPO_CAPS* pCaps);
```

Each scale factor is a destination/source dimension ratio, evaluated separately for width and height. For a rotated plane, use its source dimensions after rotation. `1.0f` means no size change.

| Returned field | Meaning |
| --- | --- |
| `MaxPlanes` | Maximum total planes, including the desktop plane. |
| `MaxRGBPlanes` | Maximum extra RGB planes, excluding the assumed base desktop plane for each active output. |
| `MaxYUVPlanes` | Maximum extra YUV planes, excluding the assumed base desktop plane for each active output. |
| `OverlayCaps` | Bitmask of the `DXGI_MULTIPLANE_OVERLAY_FEATURE_CAPS` flags defined above. |
| `MaxStretchFactor` | Largest supported ratio for one plane. `2.0f` allows 100 source pixels to become 200 destination pixels on an axis. |
| `MaxShrinkFactor` | Smallest supported ratio for one plane. `0.5f` allows 100 source pixels to become 50 destination pixels on an axis. |
| `PostCompositionMaxStretchFactor` | Largest supported ratio for the entire composed image. `2.0f` allows doubling its width and height. |
| `PostCompositionMaxShrinkFactor` | Smallest supported ratio for the entire composed image. `0.5f` allows halving its width and height. |

| Result | Meaning |
| --- | --- |
| `S_OK` | The query succeeded. The returned caps may still indicate that no overlays are supported. |
| `DXGI_ERROR_UNSUPPORTED` | The driver does not support reporting these caps through the kernel. This API has no user-mode fallback. |

## DDI

### Color-space support

Add the following caps type to adapter `pfnGetCaps`:

```cpp
typedef enum D3D12DDICAPS_TYPE
{
    // Existing entries...
    D3D12DDICAPS_TYPE_MPO_COLOR_SPACE_SUPPORT_0131 = /* TBD */,
} D3D12DDICAPS_TYPE;

struct D3D12DDI_MPO_COLOR_SPACE_SUPPORT_DATA_0131
{
    D3DDDI_VIDEO_PRESENT_SOURCE_ID VidPnSourceId;
    DXGI_FORMAT Format;
    D3DDDI_COLOR_SPACE_TYPE ColorSpace;
    BOOL Supported;
};
```

| GetCaps argument | Value |
| --- | --- |
| `Type` | `D3D12DDICAPS_TYPE_MPO_COLOR_SPACE_SUPPORT_0131` |
| `pInfo` | `NULL` |
| `pData` | `D3D12DDI_MPO_COLOR_SPACE_SUPPORT_DATA_0131*` |
| `DataSize` | `sizeof(D3D12DDI_MPO_COLOR_SPACE_SUPPORT_DATA_0131)` |

For this caps type, the D3D12 runtime calls `pfnGetCaps` only after the corresponding UMD device is created.

| Field | Direction | Meaning |
| --- | --- | --- |
| `VidPnSourceId` | Input | Output's video present source on the queried adapter |
| `Format` | Input | Overlay pixel format |
| `ColorSpace` | Input | DDI color space |
| `Supported` | Output | Valid on `S_OK`; `TRUE`/`FALSE` as in the D3D11 color-space DDI. Unsupported pairs and no-MPO hardware return `FALSE`. |

### Transform reporting

**IHVs should implement the existing kernel reporting path:**

| Query | Existing reporting |
| --- | --- |
| Availability | `KMTQAITYPE_MPOKERNELCAPS_SUPPORT` |
| Plane caps | `D3DKMTGetMultiPlaneOverlayCaps` / `DXGKDDI_GETMULTIPLANEOVERLAYCAPS` |
| Post-composition caps | `D3DKMTGetPostCompositionCaps` / `DXGKDDI_GETPOSTCOMPOSITIONCAPS` |
