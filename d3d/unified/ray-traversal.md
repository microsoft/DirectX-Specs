<a id="ray-traversal-and-inline-raytracing"></a>

# Ray traversal and inline raytracing

Ray traversal searches an [acceleration structure](acceleration-structures.md) for intersections between a ray and the geometry it contains. In a [raytracing pipeline](raytracing-pipelines.md), `TraceRay` can invoke other shaders to process intersections. With [inline raytracing](#inline-raytracing), the calling shader advances a `RayQuery` and handles candidate intersections itself.

<a id="rays"></a>
<a id="coordinate-spaces-and-transforms"></a>

## Rays

A ray has an origin, a direction and a parametric interval. The position at `T` is `Origin + T * Direction`. Using a world-space origin and direction gives a world-space position. Using both in object space gives an object-space position. The direction is not normalized. Whether an intersection at `TMin` or `TMax` counts depends on the geometry type. See [Ray extents](#ray-extents).

[TraceRay()](raytracing-pipelines.md#traceray) takes a user-defined payload that shaders can modify as the ray interacts with geometry. The caller sees the modified payload when `TraceRay()` returns. With [inline raytracing](#inline-raytracing), the caller of [RayQuery::TraceRayInline()](#rayquery-tracerayinline) uses its own variables instead of an explicit payload.

![ray](../images/raytracing/ray.png)

`TMin` never changes over the lifetime of a ray. Traversal can encounter intersections in any spatial order, subject to [fixed-input determinism](acceleration-structures.md#determinism-based-on-fixed-acceleration-structure-build-input). When a hit is committed, `TMax` becomes the `T` value of the closest hit committed so far. If no hit is committed, `TMax` retains its initial value.

<a id="ray-description-structure"></a>

### Ray description structure

The `RayDesc` structure is passed to [TraceRay()](raytracing-pipelines.md#traceray) or [RayQuery::TraceRayInline()](#rayquery-tracerayinline) to define the
origin, direction, and extents of the ray.

```hlsl
struct RayDesc
{
    float3 Origin;
    float TMin;
    float3 Direction;
    float TMax;
};
```

<a id="ray-extents"></a>

### Ray extents

Ray-triangle intersection can only occur if the intersection t-value
satisfies TMin \< t \< TMax.

Ray-procedural-primitive intersection can only occur if the intersection t-value
satisfies TMin \<= t \<= TMax.

> The reason procedural primitives use an inclusive bounds test is to
> give apps a choice about how to handle exactly overlapping intersections.
> For instance, an app could choose to compare primitiveID or somesuch for
> currently committed hit versus a candidate for intersection to decide whether
> to accept a new overlapping hit or not.

Ray TMin must be nonnegative and \<= TMax. +INF is a valid TMin/TMax
value (really only makes sense for TMax).

No part of the ray origin, direction or T range can be NaN.

The runtime does not enforce these limits.

Violating these rules produces undefined behavior.

<a id="triangle-and-procedural-intersections"></a>

## Triangle and procedural intersections

Geometry in a bottom-level acceleration structure (BLAS)
can be represented as triangle meshes which use built-in ray-triangle
intersection support that passes triangle barycentrics describing the
intersection to subsequent shaders.

<a id="traversal-order-hit-selection-and-repeated-intersections"></a>
<a id="repeated-shader-invocations"></a>

An alternative representation for geometry in a bottom-level
acceleration structure is an axis-aligned bounding box which contains a
procedural primitive. The surface is defined by running an application-defined [intersection shader](raytracing-pipelines.md#intersection-shader) to evaluate intersections when a ray hits
the bounding box. The shader defines the attributes describing
intersections to pass on to subsequent shaders, including the current T
value.

Using intersection shaders instead of the built-in ray-triangle
intersection is less efficient but offers far more flexibility.

<a id="triangle-intersection-attributes"></a>

### Triangle intersection attributes

For triangle geometry via fixed-function triangle intersection, the
structure used is the following:

```hlsl
struct BuiltInTriangleIntersectionAttributes
{
    float2 barycentrics;
};
```

[Any hit](raytracing-pipelines.md#any-hit-shaders) and [closest hit](raytracing-pipelines.md#closest-hit-shaders) shaders invoked using fixed-function triangle
intersection must use this structure for hit attributes.

Given attributes `a0`, `a1` and `a2` for the 3 vertices of a triangle,
`barycentrics.x` is the weight for `a1` and `barycentrics.y` is the weight
for `a2`. For example, the app can interpolate by doing: `a = a0 +
barycentrics.x * (a1-a0) + barycentrics.y * (a2-a0)`.

<a id="triangle-object-space-positions"></a>

### Object-space triangle positions


In SM6.10 and later, a shader can retrieve the three object-space vertex positions of a triangle hit. The vertices follow the build input order, which is also the [barycentric order](#triangle-intersection-attributes). See [DXIL triangle position results](dxil.md#triangle-position-results) for the operations available for each hit state.

The returned coordinates exactly match the build input converted to 32-bit floating point. If the build specifies a nonidentity [per-geometry transform](acceleration-structures.md#d3d12_raytracing_geometry_triangles_desc), the driver applies it before storing the positions. The resulting coordinates may differ from those computed by applying the same transform in application code.



```hlsl
struct BuiltInTrianglePositions {
  float3 p0, p1, p2;
};
```



Retrieving positions without a triangle hit or without geometry data access enabled for the hit triangle results in undefined behavior. A conventional BLAS enables geometry data access with [`D3D12_RAYTRACING_ACCELERATION_STRUCTURE_BUILD_FLAG_ALLOW_DATA_ACCESS`](acceleration-structures.md#blas-triangle-data-access).


<a id="instance-masking"></a>

## Instance masking

[Geometry instances](acceleration-structures.md#d3d12_raytracing_instance_desc) in top-level
acceleration structures each contain an 8-bit user-defined `InstanceMask`.
[TraceRay()](raytracing-pipelines.md#traceray) and [RayQuery::TraceRayInline()](#rayquery-tracerayinline) use the bottom 8 bits of the input parameter
`InstanceInclusionMask`, which gets ANDed with the `InstanceMask` from any
geometry instance that is a candidate for intersection. If the result of
the AND is zero, the intersection is ignored.

> This feature allows apps to represent different subsets of geometry within a single acceleration structure as opposed to having to build separate acceleration structures for each subset. The app can choose how to trade traversal performance versus overhead for maintaining multiple acceleration structures.
>
> An example would be culling objects that an app doesn't want to contribute to a shadow determination but otherwise remain visible.

<a id="geometry-flag-traversal-behavior"></a>

## Geometry flag traversal behavior

| Value | Definition |
| --------- | ---------- |
| `D3D12_RAYTRACING_GEOMETRY_FLAG_NONE` | No options specified. |
| `D3D12_RAYTRACING_GEOMETRY_FLAG_OPAQUE` | When rays encounter this geometry, the geometry acts as if no any hit shader is present. It is recommended to use this flag liberally, as it can enable important ray processing optimizations. Note that this behavior can be overridden on a per-instance basis with [D3D12_RAYTRACING_INSTANCE_FLAGS](acceleration-structures.md#d3d12_raytracing_instance_flags) and on a per-ray basis using [Ray flags](#ray-flags) in [TraceRay()](raytracing-pipelines.md#traceray) and [RayQuery::TraceRayInline()](#rayquery-tracerayinline). |
| `D3D12_RAYTRACING_GEOMETRY_FLAG_NO_DUPLICATE_ANYHIT_INVOCATION` | By default, the system is free to trigger an [any hit shader](raytracing-pipelines.md#any-hit-shaders) more than once for a given ray-primitive intersection. This flexibility helps improve the traversal efficiency of acceleration structures in certain cases. For instance, if the acceleration structure is implemented internally with bounding volumes, the implementation may find it beneficial to store relatively long triangles in multiple bounding boxes rather than a larger single box.<br><br>However, some application use cases require that intersections be reported to the any hit shader at most once. This flag enables that guarantee for the given geometry, potentially with some performance impact.<br><br>This flag applies to all [geometry types](acceleration-structures.md#d3d12_raytracing_geometry_type).<br><br>For procedural primitives, this guarantee prevents implementation-generated redundant intersection-shader invocations; it does not combine separate application-authored `ReportHit()` calls. See [Repeated intersection shader invocations](raytracing-pipelines.md#minor-intersection-shader-details). |

<a id="opacity-micromaps"></a>

[Opacity micromaps](acceleration-structures.md#opacity-micromaps) (OMMs) classify micro-triangles as opaque, transparent or unknown. When a ray intersects a triangle with an enabled OMM, the intersection point within the barycentric space of the triangle is used to look up the opacity at that location.

The geometry opaque/non-opaque flag state is ignored for triangles which have linked OMMs (that aren't disabled via flags), as OMMs give much more fine-grained control and are intended to replace the geometry-wide state where possible.

4-state OMMs can operate in a 2-state interpretation mode through ray and instance flags, [RAY_FLAG_FORCE_OMM_2_STATE](#ray-flags) or [D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_OMM_2_STATE](#instance-flag-traversal-behavior).

[Ray flags](#ray-flags) and [instance flags](#instance-flag-traversal-behavior) may still alter the state of opaque or unknown hits, but note that any such flags are only applied *after* the OMM hit classification has occurred. This means that once the OMM has been evaluated, there is no way to turn a transparent micro-triangle miss into a hit even by using force-opaque ray or instance flags.

Traversal ignores a transparent intersection and continues the search. For hits that survive culling without a ray or instance flag overriding the classification, traversal commits opaque hits and handles unknown hits as described for [TraceRay](#opacity-micromaps-and-traceray) and [TraceRayInline](#opacity-micromaps-and-tracerayinline).

<a id="instance-flag-traversal-behavior"></a>

## Instance flag traversal behavior

| Value | Definition |
| --------- | ---------- |
| `D3D12_RAYTRACING_INSTANCE_FLAG_NONE` | No options specified. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE` | Disables front/back face culling for this instance. The [Ray flags](#ray-flags) `RAY_FLAG_CULL_BACK_FACING_TRIANGLES` and `RAY_FLAG_CULL_FRONT_FACING_TRIANGLES` will have no effect on this instance. `RAY_FLAG_SKIP_TRIANGLES` takes precedence however - if that flag is set, then `D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE` has no effect, and all triangles will be skipped. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_FRONT_COUNTERCLOCKWISE` |  This flag reverses front and back facings, which is useful if for example, the application's natural winding order differs from the default (described below).<br><br>By default, a triangle is front facing if its vertices appear clockwise from the ray origin and back facing if its vertices appear counter-clockwise from the ray origin, in object space in a left-handed coordinate system.<br><br>Since these winding direction rules are defined in object space, they are unaffected by instance transforms. For example, an instance transform matrix with negative determinant (e.g. mirroring some geometry) does not change the facing of the triangles within the instance. Per-geometry transforms, by contrast, (defined in [D3D12_RAYTRACING_GEOMETRY_TRIANGLES_DESC](acceleration-structures.md#d3d12_raytracing_geometry_triangles_desc)), get combined with the associated vertex data in object space, so a negative determinant matrix there *does* flip triangle winding. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_OPAQUE` | The instance will act as if [D3D12_RAYTRACING_GEOMETRY_FLAG_OPAQUE](acceleration-structures.md#d3d12_raytracing_geometry_flags) had been specified for all the geometries in the bottom-level acceleration structure referenced by the instance. Note that this behavior can be overridden by the [ray flag](#ray-flags) `RAY_FLAG_FORCE_NON_OPAQUE`.<br><br>Mutually exclusive to the `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_NON_OPAQUE` flag. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_NON_OPAQUE` | The instance will act as if [D3D12_RAYTRACING_GEOMETRY_FLAG_OPAQUE](acceleration-structures.md#d3d12_raytracing_geometry_flags) had not been specified for any of the geometries in the bottom-level acceleration structure referenced by the instance. Note that this behavior can be overridden by the [ray flag](#ray-flags) `RAY_FLAG_FORCE_OPAQUE`.<br><br>Mutually exclusive to the `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_OPAQUE` flag. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_OMM_2_STATE` | Ignore the Unknown state and only consider the Transparent/Opaque bit for all 4-state Opacity Micromaps encountered during traversal. This flag has no effect if `D3D12_RAYTRACING_INSTANCE_FLAG_DISABLE_OMMS` is set. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_DISABLE_OMMS` | Disable Opacity Micromaps for all triangles, and revert to using geometry opaque/non-opaque state instead. This flag is only valid if the referenced BLAS was built with the [D3D12_RAYTRACING_ACCELERATION_STRUCTURE_BUILD_FLAG_ALLOW_DISABLE_OMMS](acceleration-structures.md#d3d12_raytracing_acceleration_structure_build_flags) flag. Omitting the flag during BLAS build will result in undefined behavior. |

> Disabling OMMs on a per-instance basis is useful to implement certain level-of-detail schemes.

<a id="ray-flags"></a>

## Ray flags

Ray flags are passed to [TraceRay()](raytracing-pipelines.md#traceray) or [RayQuery::TraceRayInline()](#rayquery-tracerayinline) to override
transparency, culling, and early-out behavior. See [Shadow rays with TraceRay](#flags-per-ray).

Ray flags are also a template parameter to [RayQuery](#rayquery) objects to enable static specialization - runtime behavior of [RayQuery::TraceRayInline()](#rayquery-tracerayinline) takes on the OR of dynamic and static/template ray flags.

Shaders that interact with rays can query the
current flags via [RayFlags()](raytracing-pipelines.md#rayflags) or [RayQuery::RayFlags()](#rayquery-rayflags) intrinsics.

OMM scene support requires raytracing [Tier 1.2](devices-and-capabilities.md#raytracing-tiers). The OMM shader flags are available starting at Shader Model 6.9. Neither ray nor instance flags can turn a [transparent micro-triangle miss](#opacity-micromaps) into a hit.

```hlsl
enum RAY_FLAG : uint
{
    RAY_FLAG_NONE = 0x00,
    RAY_FLAG_FORCE_OPAQUE = 0x01,
    RAY_FLAG_FORCE_NON_OPAQUE = 0x02,
    RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH = 0x04,
    RAY_FLAG_SKIP_CLOSEST_HIT_SHADER = 0x08,
    RAY_FLAG_CULL_BACK_FACING_TRIANGLES = 0x10,
    RAY_FLAG_CULL_FRONT_FACING_TRIANGLES = 0x20,
    RAY_FLAG_CULL_OPAQUE = 0x40,
    RAY_FLAG_CULL_NON_OPAQUE = 0x80,
    RAY_FLAG_SKIP_TRIANGLES = 0x100,
    RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES = 0x200,
    RAY_FLAG_FORCE_OMM_2_STATE = 0x400,
};
```

(d3d12.h has equivalent `D3D12_RAY_FLAG_*` defined for convenience)

| Value | Definition |
| --------- | ---------- |
| `RAY_FLAG_NONE` | No options selected. |
| `RAY_FLAG_FORCE_OPAQUE` | All ray-primitive intersections encountered in a raytrace are treated as opaque. So no [any hit](raytracing-pipelines.md#any-hit-shaders) shaders will be executed regardless of whether or not the hit geometry specifies [D3D12_RAYTRACING_GEOMETRY_FLAG_OPAQUE](acceleration-structures.md#d3d12_raytracing_geometry_flags), and regardless of the [instance flags](acceleration-structures.md#d3d12_raytracing_instance_flags) on the instance that was hit.<br><br>In the case of [RayQuery::TraceRayInline()](#rayquery-tracerayinline), the impact of opacity isn't on shader invocations but instead on [TraceRayInline control flow](#tracerayinline-control-flow). <br><br>Mutually exclusive to `RAY_FLAG_FORCE_NON_OPAQUE`, `RAY_FLAG_CULL_OPAQUE` and `RAY_FLAG_CULL_NON_OPAQUE`. |
| `RAY_FLAG_FORCE_NON_OPAQUE` | All ray-primitive intersections encountered in a raytrace are treated as non-opaque. So [any hit](raytracing-pipelines.md#any-hit-shaders) shaders, if present, will be executed regardless of whether or not the hit geometry specifies [D3D12_RAYTRACING_GEOMETRY_FLAG_OPAQUE](acceleration-structures.md#d3d12_raytracing_geometry_flags), and regardless of the [instance flags](acceleration-structures.md#d3d12_raytracing_instance_flags) on the instance that was hit.<br><br>In the case of [RayQuery::TraceRayInline()](#rayquery-tracerayinline), the impact of opacity isn't on shader invocations but instead on [TraceRayInline control flow](#tracerayinline-control-flow). <br><br>Mutually exclusive to `RAY_FLAG_FORCE_OPAQUE`, `RAY_FLAG_CULL_OPAQUE` and `RAY_FLAG_CULL_NON_OPAQUE`. |
| `RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH` | The first ray-primitive intersection encountered in a raytrace automatically causes [AcceptHitAndEndSearch()](raytracing-pipelines.md#accepthitandendsearch) to be called immediately after the any hit shader (including if there is no any hit shader).<br><br>The only exception is when the preceding [any hit](raytracing-pipelines.md#any-hit-shaders) shader calls [IgnoreHit()](raytracing-pipelines.md#ignorehit), in which case the ray continues unaffected (such that the next hit becomes another candidate to be the first hit).<br><br>If a [closest hit](raytracing-pipelines.md#closest-hit-shaders) shader is present at the first hit, it gets invoked (unless `RAY_FLAG_SKIP_CLOSEST_HIT_SHADER` is also present). The one hit that was found is considered "closest", even though other potential hits that might be closer on the ray may not have been visited.<br><br>A typical use for this flag is for shadows, where only a single hit needs to be found.<br><br>In the case of [RayQuery::TraceRayInline()](#rayquery-tracerayinline), the impact of this flag is similar to the above, except applied to [TraceRayInline control flow](#tracerayinline-control-flow), where after the first committed hit, either from fixed function intersection or from the shader, traversal completes. |
| `RAY_FLAG_SKIP_CLOSEST_HIT_SHADER` | Even if at least one hit has been committed, and the hit group for the closest hit contains a closest hit shader, skip execution of that shader.<br><br>See [Flags per ray](#flags-per-ray).<br><br>This flag is not allowed for [RayQuery::TraceRayInline()](#rayquery-tracerayinline) or in [RayQuery](#rayquery)'s template parameter. |
| `RAY_FLAG_CULL_BACK_FACING_TRIANGLES` | Enables culling of back facing triangles. See [instance triangle-facing flags](#instance-flag-traversal-behavior).<br><br>On instances that specify [D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE](acceleration-structures.md#d3d12_raytracing_instance_flags), this flag has no effect.<br><br>On [procedural primitive geometry](acceleration-structures.md#d3d12_raytracing_geometry_type), this flag has no effect.<br><br>This flag is mutually exclusive to `RAY_FLAG_CULL_FRONT_FACING_TRIANGLES`. |
| `RAY_FLAG_CULL_FRONT_FACING_TRIANGLES` | Enables culling of front facing triangles. See [instance triangle-facing flags](#instance-flag-traversal-behavior).<br><br>On instances that specify [D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE](acceleration-structures.md#d3d12_raytracing_instance_flags), this flag has no effect.<br><br> On [procedural primitive geometry](acceleration-structures.md#d3d12_raytracing_geometry_type), this flag has no effect.<br><br>This flag is mutually exclusive to `RAY_FLAG_CULL_BACK_FACING_TRIANGLES`. |
| `RAY_FLAG_CULL_OPAQUE` | Culls all primitives that are considered opaque based on their [geometry](acceleration-structures.md#d3d12_raytracing_geometry_flags) and [instance](acceleration-structures.md#d3d12_raytracing_instance_flags) flags.<br><br>This flag is mutually exclusive to `RAY_FLAG_FORCE_OPAQUE`, `RAY_FLAG_FORCE_NON_OPAQUE`, and `RAY_FLAG_CULL_NON_OPAQUE`. |
| `RAY_FLAG_CULL_NON_OPAQUE` | Culls all primitives that are considered non-opaque based on their [geometry](acceleration-structures.md#d3d12_raytracing_geometry_flags) and [instance](acceleration-structures.md#d3d12_raytracing_instance_flags) flags.<br><br>This flag is mutually exclusive to `RAY_FLAG_FORCE_OPAQUE`, `RAY_FLAG_FORCE_NON_OPAQUE`, and `RAY_FLAG_CULL_OPAQUE`. |
| `RAY_FLAG_SKIP_TRIANGLES` | Culls all triangles.<br><br>This flag is mutually exclusive to `RAY_FLAG_CULL_FRONT_FACING_TRIANGLES`, `RAY_FLAG_CULL_BACK_FACING_TRIANGLES` and `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES`.<br><br>If instances specify [D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE](#instance-flag-traversal-behavior) it has no effect, as that flag is meant for disabling front or back culling only.  In other words `RAY_FLAG_SKIP_TRIANGLES` cannot be overruled.<br><br>This flag is only supported as of [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) implementations. |
| `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` | Culls all procedural primitives.<br><br>This flag is mutually exclusive to `RAY_FLAG_SKIP_TRIANGLES`.<br><br>This flag is only supported as of [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) implementations. |
| `RAY_FLAG_FORCE_OMM_2_STATE` | Treat unknown opaque and unknown transparent as opaque and transparent, respectively during traversal. If an instance is flagged with [D3D12_RAYTRACING_INSTANCE_FLAG_DISABLE_OMMS](#instance-flag-traversal-behavior) that takes precedence over this flag.<br><br>This flag requires Shader Model 6.9 or above, but does not require [Opacity Micromaps](#opacity-micromaps) support. Drivers that do not support Opacity Micromaps must ignore this flag. This flag has no effect if no Opacity Micromaps are present. |

<a id="shader-target-metadata"></a>

### Shader target metadata

Any statically-determined use of `RayFlag::ForceOMM2State` (`RAY_FLAG_FORCE_OMM_2_STATE` in HLSL) in a ray flags
parameter of a DXIL operation will set the
`RuntimeDataFunctionInfo::MinShaderTarget` shader model to a minimum of 6.9 for
the calling function. However, since RayFlags parameters are not required to be
an immediate constant for some of the intrinsics, dynamic usage of this flag
will not impact the shader model minimum.

<a id="flags-per-ray"></a>

### Flags per ray: shadow rays with TraceRay

> To illustrate the utility of ray flags, consider how they would help implement one of multiple approaches to rendering shadows. Suppose an app wants to trace rays to distant light sources to accumulate light contributions for rays that don't hit any geometry, using tail recursion.
>
> [TraceRay()](raytracing-pipelines.md#traceray) could be called with `RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH | RAY_FLAG_SKIP_CLOSEST_HIT_SHADER` flags from the [ray generation shader](raytracing-pipelines.md#ray-generation-shaders), followed by exiting the shader with nothing else to do. Any hit shaders, if present on geometry, would execute to determine transparency, though these shader invocations could be skipped if desired by also including `RAY_FLAG_FORCE_OPAQUE`.
>
> The first accepted hit ends the search, even if another intersection would be closer. No [closest hit shader](raytracing-pipelines.md#closest-hit-shaders) runs. If no hit is accepted, the [miss shader](raytracing-pipelines.md#miss-shaders) evaluates the light contribution and writes it to a UAV.
>
> Skipping shaders can alternatively be accomplished by setting shader bindings to NULL (shader bindings details are discussed in [Shader identifier](raytracing-pipelines.md#shader-identifier)). But the use of ray flags in this example means the implementation doesn't even have to look up shader bindings (only to find that they are NULL). Which also means the app doesn't have to bother configuring NULL bindings anywhere.

<a id="pipeline-flag-traversal-behavior"></a>

## Pipeline flag traversal behavior

| Value | Definition |
| --------- | ---------- |
| `D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_TRIANGLES` | For any [TraceRay()](raytracing-pipelines.md#traceray) call within this raytracing pipeline, add in the `RAY_FLAG_SKIP_TRIANGLES` [Ray flag](#ray-flags). The resulting combination of ray flags must be valid.  The presence of this flag in a raytracing pipeline config does not show up in a [RayFlags()](raytracing-pipelines.md#rayflags) call from a shader.  Implementations may be able to optimize pipelines knowing that a particular primitive type need not be considered. |
| `D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_PROCEDURAL_PRIMITIVES` | For any [TraceRay()](raytracing-pipelines.md#traceray) call within this raytracing pipeline, add in the `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` [Ray flag](#ray-flags). The resulting combination of ray flags must be valid.  The presence of this flag in a raytracing pipeline config does not show up in a [RayFlags()](raytracing-pipelines.md#rayflags) call from a shader. Implementations may be able to optimize pipelines knowing that a particular primitive type need not be considered. |
| `D3D12_RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS` | If this flag is specified, the pipeline supports Opacity Micromaps. If a triangle with an OMM is encountered during traversal with this flag cleared, behavior is undefined. This flag should not be set if there are no OMMs present, since it may incur a small penalty on traversal performance overall. This flag applies to accessing OMMs via [TraceRay()](raytracing-pipelines.md#traceray), whereas for [RayQuery::TraceRayInline()](#rayquery-tracerayinline), the same is accomplished using the [RayQuery opt-in for the shader model](#rayquery-flags). |

<a id="traceray-control-flow"></a>

## TraceRay control flow

This is what happens when a shader calls [TraceRay()](raytracing-pipelines.md#traceray):

![TraceRay control flow. A transparent micro-triangle resumes traversal. Otherwise, geometry or micro-triangle opacity feeds the instance and ray opacity tests.](../images/raytracing/UpdatedTraceRayControlFlow.jpg)

\[1\] This stage searches acceleration structures to enumerate
primitives that may intersect the ray, conservatively: If a primitive is
intersected by the ray and is within the current [ray extents](#ray-extents), it is guaranteed to be enumerated eventually. If a primitive
is not intersected by the ray or is outside the current [ray extents](#ray-extents), it may or may not be enumerated. Note that TMax is updated
when a hit is committed (internal to the traversal, not visible to the application).

\[2\] If the intersection shader is running and calls
[ReportHit()](raytracing-pipelines.md#reporthit), the subsequent logic handles the intersection
and then returns to the intersection shader via \[5\] unless the search ends at \[4\].

<a id="opacity-micromaps-and-traceray"></a>

\[3\] Opaqueness is determined by examining the geometry and instance
flags of the intersection as well as the [ray flags](#ray-flags). Also
if there is no any hit shader, the geometry is considered opaque.

For a triangle with an enabled [opacity micromap](#opacity-micromaps), the micro-triangle classification replaces the geometry opacity flag. A transparent intersection is ignored before instance and ray opacity overrides are applied.

For an unknown hit that survives culling without an opacity override, `TraceRay()` invokes the [any hit shader](raytracing-pipelines.md#any-hit-shaders) if present. Without one, traversal treats the hit as opaque.

\[4\] The search for hits is ended at this point if either the
`RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH` [ray flag](#ray-flags)
is set, or if the any hit shader called
[AcceptHitAndEndSearch()](raytracing-pipelines.md#accepthitandendsearch), which aborts the
execution of the any hit shader at the
[AcceptHitAndEndSearch()](raytracing-pipelines.md#accepthitandendsearch)
call site. Since at least this hit was committed, whichever hit is
closest so far has the closest hit shader run on it, if present (and not
disabled via `RAY_FLAG_SKIP_CLOSEST_HIT_SHADER`).

\[5\] If the primitive that was intersected was not a triangle, an
intersection shader is still active and resumes execution, given it may
contain more calls to [ReportHit()](raytracing-pipelines.md#reporthit).

<a id="fixed-function-ray-triangle-intersection-specification"></a>

## Fixed-function ray-triangle intersection specification

For manifold geometry:

- A single ray striking an edge in a scene must report an intersection
with only one of the incident triangles. A ray striking a vertex must
report an intersection with only one of the incident triangles. Which
triangle is chosen may vary for different rays intersecting the same
edge.

![sharedEdge](../images/raytracing/sharedEdge.png)![sharedVertex](../images/raytracing/sharedVertex.png)

For non-manifold geometry:

- When a ray strikes an edge shared by more than two triangles all
triangles on one side of the edge (from the point of view of the ray)
are intersected. When a ray strikes a vertex shared by separate
surfaces, one triangle per surface is intersected. When a ray strikes
a vertex shared by separate surfaces and strikes edges in the same
place, the intersections for the points and the intersections for the
edges each appear based on the individual rules for points and edges.

### Watertightness

The implementation must use a ray-triangle intersection that is
watertight. Regardless of where in the 32-bit float precision range
ray-triangle intersections occur, gaps between triangles sharing edges
must never appear. The scope of "sharing" for this definition of
watertightness spans only a given bottom level acceleration structure
for geometries that have matching transforms.

One example of an implementation of watertight ray-triangle intersection
is here:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<http://jcgt.org/published/0002/01/05/paper.pdf>

The following is another example focused on being efficient with an
acceleration structure implementation while maintaining watertightness:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<https://www.intel.com/content/dam/develop/external/us/en/documents/rptraversal.pdf>

#### Top-left rule

In triangle rasterization, the top-left rule guarantees consistent
in/out determination on triangle edges across implementations with no
holes or double hits on shared edges. This is possible because there is
a consistent space involved ("screen space") and snapping vertex
positions to fixed point precision is done during rasterization,
eliminating variance.

These conditions are not present with raytracing. So while some form of
top-left rule (or equivalent) must be used by each implementation doing
ray triangle intersection to decide whether intersections on edges are
in or out, this only guarantees watertightness for that implementation
and not exactly the same results across implementations.

What follows is an example top-left rule that can be applied by an
implementation. The requirement is merely that implementations do
something like this to guarantee the intersection properties described
earlier.

### Example top-left rule implementation

#### Determining a coordinate system

- For each ray, choose a plane where ray-triangle intersections are
  performed. Obviously, the plane must be intersected by the ray and
  may not contain the ray. This plane is only a function of the ray
  itself (origin and direction) and might not be the same plane chosen
  by any other ray.

- Compute the ray/plane intersection.

- Originating at the intersection point, choose a direction within the
  plane, also a function of only the ray. Consider this direction to
  be left.

- Take the cross product of left direction and the plane normal to
  establish the up direction. This yields the coordinate system needed
  to implement the top-left rule.

![determiningCoordinates](../images/raytracing/determiningCoordinates.png)

#### Choosing an intersection plane

Using the dominant ray direction is one way to establish a plane within
which to perform intersection. This involves choosing from one of three
plane orientations, matching the three major axes. The offset of the
intersection plane is not important.

Ray directions on the unit sphere map to three possible intersection planes.

![directionMapping1](../images/raytracing/directionMapping1.png)![directionMapping2](../images/raytracing/directionMapping2.png)

Choose the left direction within the plane based on the next largest
magnitude component of the normal.

In the following image, this corresponds to the colored triangular regions
and corresponding left directions within the plane. There are two
possible left directions within each of the three possible planes.

![leftDirection](../images/raytracing/leftDirection.png)

#### Triangle intersection

- Project the triangle onto the ray's plane.

- Test the triangle against the ray/plane intersection. If the
  ray/plane intersection is strictly interior to the triangle, report
  an intersection.

- If the ray/plane intersection lies directly on one of the projected
  triangle's edges, apply the top-left rule to establish whether the
  triangle is considered intersected:

  **Top edge**: If a projected edge is exactly parallel to the left
  direction, and the *up* direction points away from the projected
  triangle's interior in the space of the ray's plane, then it is a
  "top" edge.

  **Left edge**: If a projected edge is not exactly parallel to the
  left direction, and the *left* direction points away from the
  projected triangle's interior in the space of the ray's plane, then it
  is a "left" edge. A triangle can have one or two left edges.

  **Top-left rule**: If the ray-plane intersection falls exactly on the
  edge of a projected triangle, the triangle is considered intersected
  if the edge is a "top" edge or a "left" edge. If two edges from the
  same projected triangle (a vertex) coincide with the ray-plane
  intersection, then if both edges are "top" or "left" then the triangle
  is considered intersected.

#### Examples of classifying triangle edges

In the following image, a single left direction (red) is shown in the
intersection plane. Inclusive edges are shown in black and exclusive
edges are shown in white. Note that the blue and magenta triangles have
edges parallel to the left direction. In one case, the edge in question is an upper edge, which is inclusive. In the other case, the edge is a lower edge, which is exclusive.

![classifyingEdges](../images/raytracing/classifyingEdges.png)

As a series of rays strike an edge, the left direction can change 90°.
Because of the change in left direction, the inclusive/exclusive
classification of an edge can change along the length of the edge.
Classification may also change if the intersection plane changes (also a
function of ray direction) along the length of an edge.

<a id="inline-raytracing"></a>

## Inline raytracing

[TraceRayInline()](#rayquery-tracerayinline) is an alternative to [TraceRay()](raytracing-pipelines.md#traceray) that doesn't use any separate shaders - all shading is handled by the caller.  Both styles of raytracing use the same acceleration structures.

`RayQuery` objects can be used in any shader stage, including compute shaders, pixel shaders etc.  These can even be used in any raytracing shaders: any hit, closest hit etc., combining both raytracing styles.

`TraceRayInline()`, as a member of the [RayQuery](#rayquery) object, actually does very little itself - it initializes raytracing parameters. This sets up the shader to call [other methods](#rayquery-intrinsics) of the [RayQuery](#rayquery) object to work through the actual raytracing process.

Shaders can instantiate `RayQuery` objects as local variables, each of which acts as a state machine for ray query.  The shader interacts with the `RayQuery` object's methods to [advance the query](#rayquery-proceed) through an acceleration structure and query traversal information.  Accesses to the acceleration structure (e.g. box and triangle intersection) are abstracted and thus left to the hardware.  Surrounding these fixed-function acceleration structure accesses, all necessary app shader code, for handling both enumerated candidate hits and the [final result of a query](#rayquery-committedstatus) (e.g. hit vs miss) can be contained in the individual shader driving the RayQuery.

> The tradeoff is that by inlining shading work with the caller, the system has far less opportunity to make performance optimizations on behalf of the app.
>
> It is likely that shoehorning fully dynamic shading via heavy uber-shading through inline raytracing will have performance that depends extra heavily on the degree of coherence across threads.  Being careful not to lose too much performance here may be a burden largely if not entirely for the application and its data organization as opposed to the system.

<a id="rayquery"></a>

## RayQuery

`RayQuery` represents the state of an [inline raytracing](#inline-raytracing) call into an acceleration structure via member function [RayQuery::TraceRayInline()](#rayquery-tracerayinline).  The shader observes `RayQuery` to be in one of a set of states, each of which exposes relevant [methods](#rayquery-intrinsics) to retrieve information about the current state or continue the query into the acceleration structure.

`RayQuery` takes template parameter(s) on instantiation: a set of [RAY_FLAGS](#ray-flags) that are inline/literal at compile time, and with Shader Model 6.9+ support an additional optional [RAYQUERY_FLAGS](#rayquery-flags) parameter with rayquery-specific flags.  These flags enable implementations to produce more efficient inline code generation by drivers customized to the selected flags.  For example, declaring `RayQuery<RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES> myRayQuery` means ray traversals done via `myRayQuery` will not enumerate procedural primitives.  Applications can also customize their code to rely on the impact of the selected flags - in this example not having to write code to handle the procedural primitives showing up. [RayQuery::TraceRayInline()](#rayquery-tracerayinline) also has a [RAY_FLAGS](#ray-flags) field which allows dynamic ray flags configuration - the template flags are OR'd with the dynamic flags during a raytrace.

The size of `RayQuery` is implementation specific and opaque.  Shaders can have any number of live `RayQuery` objects during shader execution, but at the cost of an unknown (and relatively high) amount of hardware register storage, which can limit how many shaders can run in parallel.

If a variable of type `RayQuery` is assigned to another (which must have been declared with a matching template specification), a reference to the original is passed (rather than a clone), so they are both now operating on the same shared state machine.  If a variable of type `RayQuery` is passed into a function as a parameter, it is passed by reference. See [Example 3](#tracerayinline-example-3).

<a id="rayquery-availability"></a>
<a id="availability-and-implementation-responsibilities"></a>

### Availability

`RayQuery` and its baseline operations require Shader Model 6.5 and raytracing [Tier 1.1](devices-and-capabilities.md#raytracing-tiers).

<a id="rayquery-template-declaration"></a>

### RayQuery template declaration

```hlsl
template<uint StaticRayFlags, uint RayQueryFlags = RAYQUERY_FLAG_NONE>
class RayQuery;
```

<a id="rayquery-flags"></a>

### RayQuery flags

The optional second template argument, `RayQueryFlags`, enables static specialization of a [RayQuery](#rayquery). It is separate from the ray flag mask that [TraceRayInline()](#rayquery-tracerayinline) computes as `StaticRayFlags | RayFlags`.

```hlsl
enum RAYQUERY_FLAG : uint
{
    RAYQUERY_FLAG_NONE = 0x00, // default
    RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS = 0x01,
};
```

| Value | Definition |
| --------- | ---------- |
| `RAYQUERY_FLAG_NONE` | No options selected. |
| `RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS` | If this flag is specified, the rayquery object supports Opacity Micromaps. If a triangle with an OMM is encountered during traversal with this flag cleared, behavior is undefined. This flag should not be set if there are no OMMs present, since it may incur a small penalty on traversal performance overall.  This is the rayquery equivalent for [TraceRayInline()](#rayquery-tracerayinline) of what the [D3D12_RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS](#pipeline-flag-traversal-behavior) flag accomplishes for non-inline [TraceRay()](raytracing-pipelines.md#traceray). |

For Shader Model 6.9 and later, traversing OMM data requires `RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS` in the second template argument of [RayQuery](#rayquery), whether the query's ray flags are static or dynamic. The HLSL contract requires `RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS` when `RAY_FLAG_FORCE_OMM_2_STATE` is specified in the query's static flags, and specifies a call-site check when the `TraceRayInline` ray flags argument is constant and contains this bit.

<a id="pre-sm69-rayquery-flags"></a>

#### RayQuery flags on pre Shader Model 6.9 shaders

The [RAYQUERY_FLAGS](#rayquery-flags) template parameter was added in Shader Model 6.9. For `RayQuery` objects declared in shaders compiled to Shader Model 6.5 through 6.8, the equivalent opt-in is available at pipeline creation instead. Where it is specified depends on how the pipeline is created.

- Pipelines created outside a state object use [`D3D12_PIPELINE_STATE_FLAG_RAYQUERY_ALLOW_OPACITY_MICROMAPS_ON_PRE_SM69_SHADERS`](pipeline-state.md#d3d12-pipeline-state-flags).
- State objects, including raytracing pipelines, use [`D3D12_STATE_OBJECT_FLAG_RAYQUERY_ALLOW_OPACITY_MICROMAPS_ON_PRE_SM69_SHADERS`](state-objects.md#d3d12_state_object_flags).

Shaders compiled to Shader Model 6.9 or higher are unaffected. Their `RayQuery` objects use whatever `RAYQUERY_FLAGS` they declare, and these pipeline flags neither add to nor override them. A pipeline containing a mixture of shader models is valid, and a flag applies only to the pre-6.9 portions of it. Setting a flag when no pre-6.9 `RayQuery` object is present is valid and has no effect.

If the flag is not set, `RayQuery` objects in pre-6.9 shaders in that pipeline do not support Opacity Micromaps. If an acceleration structure using them is encountered during traversal, behavior is undefined. Implementations may specialize inline traversal on that basis.

Applications don't need to condition these flags on device capabilities or driver version. The flags have no effect where the feature is not present. A driver that supports Opacity Micromaps but does not recognize the flag treats pre-6.9 `RayQuery` objects as having opted in.

Allowing for Opacity Micromaps while not actually using them can incur some traversal inefficiency on some devices that support OMM.

<a id="omm-flags-on-implementations-without-omm-support"></a>

#### Drivers without opacity micromap support

The `AllocateRayQuery2` DXIL op is a required part of shader model 6.9.
Drivers that do not support OMM must ignore the flags:
`D3D12_RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS` and
`RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS`.
This is equivalent to a driver that does support OMM traversing an acceleration structure built
without OMM data.

<a id="tracerayinline-control-flow"></a>

### TraceRayInline control flow

The image below depicts what happens when a shader uses a [RayQuery](#rayquery) object to call [RayQuery::TraceRayInline()](#rayquery-tracerayinline) and related methods for performing inline raytracing.  It offers similar functionality to the full dynamic-shader-based [TraceRay() control flow](#traceray-control-flow), except refactored to make more sense when driven from a single shader.  The orange boxes represent fixed function operations while the blue boxes represent cases where control has returned to the originating shader to drive what happens next, if anything.  In each of these states of shader control, the shader can choose to further interact with the `RayQuery` object via a subset of [RayQuery intrinsics](#rayquery-intrinsics) currently valid based on the current state.

![TraceRayInline control flow. Transparent micro-triangles continue traversal within Proceed. Opaque hits commit automatically and non-opaque triangles return to the shader.](images/trace-ray-inline-control-flow.png)

\[1\] [RayQuery::Proceed()](#rayquery-proceed) searches the acceleration structure to enumerate
primitives that may intersect the ray, conservatively: If a primitive is
intersected by the ray and is within the current [ray extents](#ray-extents)
interval, it is guaranteed to be enumerated eventually. If a primitive
is not intersected by the ray or is outside the current [ray extents](#ray-extents), it may or may not be enumerated. Note that TMax is updated
when a hit is committed (available to the shader through [RayQuery::CommittedRayT()](#rayquery-committedrayt)).  [RayQuery::Proceed()](#rayquery-proceed) represents where the bulk of system acceleration structure traversal is implemented (including code inlining where applicable).

\[2\] Consider the case where the geometry is not triangle based.  Instead of fixed function triangle intersection [RayQuery::Proceed()](#rayquery-proceed) returns control to the shader.  It is the responsibility of the shader to evaluate all procedural intersections for this acceleration structure node, including resolving transparency for them if necessary without the system seeing what's happening.  The net result in terms of traversal is to call [RayQuery::CommitProceduralPrimitiveHit()](#rayquery-commitproceduralprimitivehit) zero or more times for hits the shader determines are closest so far.

<a id="opacity-micromaps-and-tracerayinline"></a>

\[3\] Opaqueness is determined by examining the geometry and instance
flags of the intersection as well as the selection of [ray flags](#ray-flags) (template parameter and dynamic flags OR'd together). For a triangle with an enabled opacity micromap, [micromap classification](#opacity-micromaps) replaces the geometry opacity flag before ray and instance overrides.

For a transparent micro-triangle, traversal continues within `Proceed()` without returning a candidate. For an unknown hit that survives culling without an opacity override, [Proceed()](#rayquery-proceed) returns a [non-opaque triangle candidate](#candidate_type) to the calling shader.

\[4\] While in `CANDIDATE_PROCEDURAL_PRIMITIVE` state it is ok to call [RayQuery::CommitProceduralPrimitiveHit()](#rayquery-commitproceduralprimitivehit) zero or more times for a given candidate, as long as each time called, the shader has manually ensured that the latest hit being committed is within the current [ray extents](#ray-extents).  The system does not do this work for procedural primitives.  So new committed hits will update TMax multiple times as they are encountered.  For simplicity, the flow diagram doesn't visually depict the situation of multiple commits per candidate.  Alternatively the shader could enumerate all procedural hits for the current candidate and just call `CommitProceduralPrimitiveHit()` once for the closest hit found that the shader has calculated will be the new TMax.

\[5\] While in `CANDIDATE_NON_OPAQUE_TRIANGLE` state, the system has already determined that the candidate would be the closest hit so far in the [ray extents](#ray-extents) (e.g. would be new TMax if committed).  It is ok for the shader to call [RayQuery::CommitNonOpaqueTriangleHit()](#rayquery-commitnonopaquetrianglehit) zero or more times for a given candidate.  If called more than once, subsequent calls simply have no effect as the hit has already been committed.  For simplicity, the flow diagram doesn't visually depict the situation of multiple commits per candidate.

\[6\] The search for hits is ended at this point if the
`RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH` [ray flag](#ray-flags) is set.

\[7\] The shader can call [RayQuery::CommittedStatus()](#rayquery-committedstatus) at any time after initialization.  It doesn't have to be after traversal has completed.  The status (including values returned from methods that report committed values) simply reflects the current state of the query.  What is not depicted in the diagram is that if [RayQuery::CommittedStatus()](#rayquery-committedstatus) is called before traversal has completed, the shader can still continue with the ray query.  One scenario where it can be interesting to call [RayQuery::CommittedStatus()](#rayquery-committedstatus) before [RayQuery::Proceed()](#rayquery-proceed) has returned false is if the shader has chosen to manually break out of its traversal loop without calling [RayQuery::Abort()](#rayquery-abort).

\[8\] The endpoint of the graph is trivially reachable anytime the shader has control simply by not calling methods that advance `RayQuery` state.  The shader can arbitrarily choose to stop using the `RayQuery` object, or do final shading based on whatever the current state of the `RayQuery` object is.  The shader can even reset the query regardless of its current state at any time by calling [RayQuery::TraceRayInline()](#rayquery-tracerayinline) again to initialize a new trace.

<a id="candidate_type"></a>

### CANDIDATE_TYPE

```hlsl
enum CANDIDATE_TYPE : uint
{
    CANDIDATE_NON_OPAQUE_TRIANGLE,
    CANDIDATE_PROCEDURAL_PRIMITIVE
};
```

Return value for [RayQuery::CandidateType()](#rayquery-candidatetype).

| Value | Definition |
| --------- | ---------- |
| `CANDIDATE_NON_OPAQUE_TRIANGLE` | Acceleration structure traversal has encountered a non opaque triangle (that would be the closest hit so far if committed) for the shader to evaluate.  If the shader decides this is opaque, it needs to call [RayQuery::CommitNonOpaqueTriangleHit()](#rayquery-commitnonopaquetrianglehit). |
| `CANDIDATE_PROCEDURAL_PRIMITIVE` | Acceleration structure traversal has encountered a procedural primitive for the shader to evaluate.  It is up to the shader to calculate all possible intersections for this procedural primitive and commit hits that it sees would be the closest so far, via [RayQuery::CommitProceduralPrimitiveHit()](#rayquery-commitproceduralprimitivehit). |

<a id="committed_status"></a>
<a id="stored-results"></a>

### COMMITTED_STATUS

```hlsl
enum COMMITTED_STATUS : uint
{
    COMMITTED_NOTHING,
    COMMITTED_TRIANGLE_HIT,
    COMMITTED_PROCEDURAL_PRIMITIVE_HIT
};
```

Return value for [RayQuery::CommittedStatus()](#rayquery-committedstatus).

| Value | Definition |
| --------- | ---------- |
| `COMMITTED_NOTHING` | No hits have been committed yet. |
| `COMMITTED_TRIANGLE_HIT` | Closest hit so far is a triangle, a result of either the shader previously calling [RayQuery::CommitNonOpaqueTriangleHit()](#rayquery-commitnonopaquetrianglehit) or a fixed function opaque triangle intersection. |
| `COMMITTED_PROCEDURAL_PRIMITIVE_HIT` | Closest hit so far is a procedural primitive, a result of the shader previously calling [RayQuery::CommitProceduralPrimitiveHit()](#rayquery-commitproceduralprimitivehit). |

<a id="state-table-interpretation"></a>

<a id="rayquery-intrinsics"></a>

### RayQuery intrinsics

`RayQuery` supports the methods (\*) in the following tables depending on its current state. Calling unsupported methods is invalid and produces undefined results.

The first table lists intrinsics available after the two steps in `RayQuery` initialization:  First, declaring a [RayQuery](#rayquery) object (with [ray flags](#ray-flags) template parameter), followed by calling [RayQuery::TraceRayInline()](#rayquery-tracerayinline) to initialize trace parameters but not yet begin the traversal.  [RayQuery::TraceRayInline()](#rayquery-tracerayinline) can be called over again any time to initialize a new trace, discarding the current one regardless of what state it is in.

| Method | Before `TraceRayInline()` | After `TraceRayInline()` |
| :-------------- | :-----------: | :-----------: |
| [TraceRayInline()](#rayquery-tracerayinline) | \* | \* |
| [Proceed()](#rayquery-proceed) |  | \* |
| [Abort()](#rayquery-abort) |  | \* |
| [CommittedStatus()](#rayquery-committedstatus) |  | \* |

When [Proceed()](#rayquery-proceed) returns `TRUE`, the following additional methods are available for the current candidate. [CommittedStatus()](#rayquery-committedstatus) independently determines which committed hit methods are available.

| Method by [CandidateType()](#rayquery-candidatetype) | `CANDIDATE_NON_OPAQUE_TRIANGLE` | `CANDIDATE_PROCEDURAL_PRIMITIVE` |
| :-------------- | :-----------: | :-----------: |
| [CandidateType()](#rayquery-candidatetype) | \* | \* |
| [CandidateProceduralPrimitiveNonOpaque()](#rayquery-candidateproceduralprimitivenonopaque) |  | \* |
| [CommitNonOpaqueTriangleHit()](#rayquery-commitnonopaquetrianglehit) | \* |  |
| [CommitProceduralPrimitiveHit()](#rayquery-commitproceduralprimitivehit) |  | \* |
| [CandidateTriangleRayT()](#rayquery-candidatetrianglerayt) | \* |  |
| [CandidateInstanceIndex()](#rayquery-candidateinstanceindex) | \* | \* |
| [CandidateInstanceID()](#rayquery-candidateinstanceid) | \* | \* |
| [CandidateInstanceContributionToHitGroupIndex()](#rayquery-candidateinstancecontributiontohitgroupindex) | \* | \* |
| [CandidateGeometryIndex()](#rayquery-candidategeometryindex) | \* | \* |
| [CandidatePrimitiveIndex()](#rayquery-candidateprimitiveindex) | \* | \* |
| [CandidateObjectRayOrigin()](#rayquery-candidateobjectrayorigin) | \* | \* |
| [CandidateObjectRayDirection()](#rayquery-candidateobjectraydirection) | \* | \* |
| [CandidateObjectToWorld3x4()](#rayquery-candidateobjecttoworld3x4) | \* | \* |
| [CandidateObjectToWorld4x3()](#rayquery-candidateobjecttoworld4x3) | \* | \* |
| [CandidateWorldToObject3x4()](#rayquery-candidateworldtoobject3x4) | \* | \* |
| [CandidateWorldToObject4x3()](#rayquery-candidateworldtoobject4x3) | \* | \* |
| [CandidateTriangleBarycentrics()](#rayquery-candidatetrianglebarycentrics) | \* |  |
| [CandidateTriangleFrontFace()](#rayquery-candidatetrianglefrontface) | \* |  |
| [CandidateTriangleObjectPositions()](#rayquery-candidatetriangleobjectpositions) (SM6.10) | \* |  |

Use the column for the current [committed status](#committed_status) from initialization onward, including before the first `Proceed()`, while a candidate is available and after traversal finishes.

| Method by [CommittedStatus()](#rayquery-committedstatus) | `COMMITTED_TRIANGLE_HIT` | `COMMITTED_PROCEDURAL_PRIMITIVE_HIT` | `COMMITTED_NOTHING` |
| :-------------- | :-----------: | :-----------: | :-----------: |
| [RayFlags()](#rayquery-rayflags) | \* | \* | \* |
| [WorldRayOrigin()](#rayquery-worldrayorigin) | \* | \* | \* |
| [WorldRayDirection()](#rayquery-worldraydirection) | \* | \* | \* |
| [RayTMin()](#rayquery-raytmin) | \* | \* | \* |
| [CommittedRayT()](#rayquery-committedrayt) | \* | \* | \* |
| [CommittedInstanceIndex()](#rayquery-committedinstanceindex) | \* | \* |  |
| [CommittedInstanceID()](#rayquery-committedinstanceid) | \* | \* |  |
| [CommittedInstanceContributionToHitGroupIndex()](#rayquery-committedinstancecontributiontohitgroupindex) | \* | \* |  |
| [CommittedGeometryIndex()](#rayquery-committedgeometryindex) | \* | \* |  |
| [CommittedPrimitiveIndex()](#rayquery-committedprimitiveindex) | \* | \* |  |
| [CommittedObjectRayOrigin()](#rayquery-committedobjectrayorigin) | \* | \* |  |
| [CommittedObjectRayDirection()](#rayquery-committedobjectraydirection) | \* | \* |  |
| [CommittedObjectToWorld3x4()](#rayquery-committedobjecttoworld3x4) | \* | \* |  |
| [CommittedObjectToWorld4x3()](#rayquery-committedobjecttoworld4x3) | \* | \* |  |
| [CommittedWorldToObject3x4()](#rayquery-committedworldtoobject3x4) | \* | \* |  |
| [CommittedWorldToObject4x3()](#rayquery-committedworldtoobject4x3) | \* | \* |  |
| [CommittedTriangleBarycentrics()](#rayquery-committedtrianglebarycentrics) | \* |  |  |
| [CommittedTriangleFrontFace()](#rayquery-committedtrianglefrontface) | \* |  |  |
| [CommittedTriangleObjectPositions()](#rayquery-committedtriangleobjectpositions) (SM6.10) | \* |  |  |

<a id="rayquery-operations"></a>

## RayQuery operations

See [RayQuery intrinsics](#rayquery-intrinsics) for the methods available in each state.

<a id="rayquery-tracerayinline"></a>

### RayQuery::TraceRayInline

#### Declaration

```hlsl
void RayQuery::TraceRayInline(
    RaytracingAccelerationStructure AccelerationStructure,
    uint RayFlags,
    uint InstanceInclusionMask,
    RayDesc Ray);
```

#### Behavior

Initialize parameters for an inline raytrace, invoking no other shader invocations, into an acceleration structure.  Actual traversal does not begin yet.  The calling shader manages the progress of the query via the [RayQuery](#rayquery) object.

See [Inline raytracing](#inline-raytracing) and [TraceRayInline() control flow](#tracerayinline-control-flow).

#### Parameters

`AccelerationStructure`

Top-level acceleration structure to use. Specifying a NULL acceleration structure forces a miss. See [null acceleration structure bindings](binding.md#acceleration-structure-srvs).

`RayFlags`

Valid combination of [Ray flags](#ray-flags). Only defined ray flags are propagated by the system, e.g. visible to the [RayQuery::RayFlags()](#rayquery-rayflags) shader intrinsic.  These flags are OR'd with the [RayQuery](#rayquery)'s ray flags, and the combination must be valid (see the definition of each flag).  Presence of unknown flags results in undefined behavior.

`InstanceInclusionMask`

Bottom 8 bits of InstanceInclusionMask are used to include/reject geometry instances based on the InstanceMask in each [instance](acceleration-structures.md#d3d12_raytracing_instance_desc):

`if(!((InstanceInclusionMask & InstanceMask) & 0xff)) { ignore intersection }`

[`Ray`](#ray-description-structure)

Ray to be traced. See [Ray extents](#ray-extents).

<a id="rayquery-proceed"></a>

### RayQuery::Proceed

#### Declaration

```hlsl
bool RayQuery::Proceed();
```

#### Behavior

This is the main worker function for an inline raytrace. While [RayQuery::TraceRayInline()](#rayquery-tracerayinline) initializes the parameters for a raytrace, `RayQuery::Proceed()` is the function that causes the system to search the acceleration structure for hit candidates.

If candidates are found, they are either automatically processed in the case of opaque triangles, or the function returns to the shader (see `TRUE` below) for assistance in deciding what to do next - in particular when non-opaque triangles or procedural primitives are encountered.

#### Return values

`TRUE` means there is a candidate for a hit that requires shader consideration.  Calling [RayQuery::CandidateType()](#rayquery-candidatetype) after this reveals what the situation is.

`FALSE` means that the search for hit candidates is finished. Once `RayQuery::Proceed()` has returned `FALSE` for a given [RayQuery::TraceRayInline()](#rayquery-tracerayinline), further calls to `RayQuery::Proceed()` will continue to return `FALSE` and do nothing, unless the shader chooses to issue a new [RayQuery::TraceRayInline()](#rayquery-tracerayinline) call on the `RayQuery` object.

> For an inline raytrace to be at all useful, `RayQuery::Proceed()` must be called at least once, and typically called repeatedly until it returns `FALSE`, unless the shader chooses to just bail out of a search early for any reason.

<a id="rayquery-abort"></a>

### RayQuery::Abort

#### Declaration

```hlsl
void RayQuery::Abort();
```

#### Behavior

`Abort()` puts the query in the finished state and preserves the committed result so far. Subsequent calls to [Proceed()](#rayquery-proceed) return `FALSE` until the query is reinitialized.

`RayQuery::Abort()` can be called any time after [RayQuery::TraceRayInline()](#rayquery-tracerayinline) has been called.

> This method is provided for convenience for telling an outer loop that calls `RayQuery::Proceed()` such as below to break out, from within some nested code within the loop.  The shader can accomplish the same thing manually as well, effectively abandoning a search.  Either way, [RayQuery::CommittedStatus()](#rayquery-committedstatus) can be called to inform how to do any final shading.

```hlsl
    while(rayQ.Proceed()) // `FALSE` after Abort() below
                          // (or search actually ended)
    {
        ...
        {
            ...
            {
                rayQ.Abort();
            }
            ...
        }
        ...
    }
```

<a id="rayquery-candidatetype"></a>

### RayQuery::CandidateType

#### Declaration

```hlsl
CANDIDATE_TYPE RayQuery::CandidateType();
```

#### Behavior

When [RayQuery::Proceed()](#rayquery-proceed) has returned `TRUE` and there is a candidate hit for the shader to evaluate, `RayQuery::CandidateType()` reveals what type of candidate it is.

#### Return values

See [CANDIDATE_TYPE](#candidate_type).

<a id="rayquery-candidateproceduralprimitivenonopaque"></a>

### RayQuery::CandidateProceduralPrimitiveNonOpaque

#### Declaration

```hlsl
bool RayQuery::CandidateProceduralPrimitiveNonOpaque();
```

#### Return values

When [RayQuery::CandidateType()](#rayquery-candidatetype) has returned `CANDIDATE_PROCEDURAL_PRIMITIVE`, this indicates whether the acceleration structure combined with ray flags consider this procedural primitive candidate to be non-opaque.  The only action the system might have taken with this information is to cull opaque or non-opaque primitives if the shader requested it via [RAY_FLAGS](#ray-flags).  If a candidate has been produced however, culling obviously did not apply. At this point it is completely up to the shader if it wants to act any further on this opaque/non-opaque information.

The shader could choose to not even bother calling this method and make its own opacity determination for the procedural hits it finds, ignoring whatever the acceleration structure / ray flags may have decided.

<a id="rayquery-commitnonopaquetrianglehit"></a>

### RayQuery::CommitNonOpaqueTriangleHit

#### Declaration

```hlsl
void RayQuery::CommitNonOpaqueTriangleHit();
```

#### Behavior

When [RayQuery::CandidateType()](#rayquery-candidatetype) has returned `CANDIDATE_NON_OPAQUE_TRIANGLE` and the shader determines this hit location is actually opaque, it needs to call `RayQuery::CommitNonOpaqueTriangleHit()`.  `RayQuery::CommitNonOpaqueTriangleHit()` can be called multiple times per non opaque triangle candidate - after the first call, subsequent calls simply have no effect for the current candidate.

The system will have already determined this candidate hit T would be \> the ray's TMin and \< TMax ([RayQuery::CommittedRayT()](#rayquery-committedrayt)), so the shader need not manually verify these conditions.

Once committed, the system remembers [hit properties](#rayquery-intrinsics) like barycentrics, front/back facing of the hit, acceleration structure node information like PrimitiveIndex.  As long as this remains the closest hit, [RayQuery::CommittedTriangleBarycentrics()](#rayquery-committedtrianglebarycentrics) etc. will return the properties for this hit.

<a id="rayquery-commitproceduralprimitivehit"></a>

### RayQuery::CommitProceduralPrimitiveHit

#### Declaration

```hlsl
void RayQuery::CommitProceduralPrimitiveHit(float tHit);
```

#### Behavior

When [RayQuery::CandidateType()](#rayquery-candidatetype) has returned [`CANDIDATE_PROCEDURAL_PRIMITIVE`](#candidate_type), the shader is responsible for procedurally finding all intersections for this candidate.  If the shader is manually accumulating transparency, it can do so manually without the system knowing this.

The shader must manually store (e.g. in local variables) any hit information that it might want later.  The exception is data that the system tracks, such as the t value, or acceleration structure node information such as InstanceIndex, which can be retrieved via methods like [RayQuery::CommittedInstanceIndex()](#rayquery-committedinstanceindex) for whatever the current closest committed hit is.

It is ok to call `RayQuery::CommitProceduralPrimitiveHit()` multiple times while processing a given candidate procedural primitive.  Another way to get the job done is to manually determine which one hit is closest in range (if any) and just commit once.

#### Parameters

`tHit`

The ray parameter of the closest intersection found so far. On each call, the shader must ensure `TMin <= tHit <= TMax`, where [CommittedRayT()](#rayquery-committedrayt) gives the current `TMax` after any previous commits.

<a id="rayquery-committedstatus"></a>

### RayQuery::CommittedStatus

#### Declaration

```hlsl
COMMITTED_STATUS RayQuery::CommittedStatus();
```

#### Behavior

Status of the closest hit that has been committed so far (if any).  This can be called any time after [RayQuery::TraceRayInline()](#rayquery-tracerayinline) has been called.

#### Return values

See [COMMITTED_STATUS](#committed_status).

<a id="rayquery-rayflags"></a>

### RayQuery::RayFlags

#### Declaration

```hlsl
uint RayQuery::RayFlags();
```

#### Return values

The current [ray flags](#ray-flags) (template flags OR'd with dynamic flags).

This can be useful if, for instance, during handling of a procedural primitive candidate an app
wants to look at the current ray's culling flags and apply corresponding
culling in its custom intersection code.

<a id="rayquery-worldrayorigin"></a>

### RayQuery::WorldRayOrigin

#### Declaration

```hlsl
float3 RayQuery::WorldRayOrigin();
```

#### Return values

The world-space origin for the current ray.

<a id="rayquery-worldraydirection"></a>

### RayQuery::WorldRayDirection

#### Declaration

```hlsl
float3 RayQuery::WorldRayDirection();
```

#### Return values

The world-space direction for the current ray.

<a id="rayquery-raytmin"></a>

### RayQuery::RayTMin

#### Declaration

```hlsl
float RayQuery::RayTMin();
```

#### Return values

The parametric starting point for the ray.

RayTMin is defined when calling [RayQuery::TraceRayInline()](#rayquery-tracerayinline), and is constant
for the lifetime of the ray.

<a id="rayquery-committedrayt"></a>

### RayQuery::CommittedRayT

#### Declaration

```hlsl
float RayQuery::CommittedRayT();
```

#### Return values

`CommittedRayT()` defines the current TMax point along the ray according to the
following formula: `Origin + (Direction * CommittedRayT)`. `Origin` and
`Direction` may be in either world or object space, which results in
either a world or an object space ending point.

`CommittedRayT()` is initialized by the [RayQuery::TraceRayInline()](#rayquery-tracerayinline) call to
`RayDesc::TMax`, and updated during the trace query as new intersections are committed.

<a id="rayquery-candidatetrianglerayt"></a>

### RayQuery::CandidateTriangleRayT

#### Declaration

```hlsl
float RayQuery::CandidateTriangleRayT();
```

#### Return values

The parametric distance at which a candidate triangle for hit consideration lies.

<a id="rayquery-candidateinstanceindex"></a>

### RayQuery::CandidateInstanceIndex

#### Declaration

```hlsl
uint RayQuery::CandidateInstanceIndex();
```

#### Return values

The autogenerated index of the current instance in the top-level
structure for the current hit candidate.

<a id="rayquery-candidateinstanceid"></a>

### RayQuery::CandidateInstanceID

#### Declaration

```hlsl
uint RayQuery::CandidateInstanceID();
```

#### Return values

The user-provided `InstanceID` on the bottom-level acceleration structure
instance within the top-level structure for the current hit candidate.

<a id="rayquery-candidateinstancecontributiontohitgroupindex"></a>

### RayQuery::CandidateInstanceContributionToHitGroupIndex

#### Declaration

```hlsl
uint RayQuery::CandidateInstanceContributionToHitGroupIndex();
```

#### Return values

The user-provided `InstanceContributionToHitGroupIndex` on the bottom-level acceleration structure
instance within the top-level structure for the current hit candidate.

With inline raytracing, this value has no functional effect, even though the name describes
contributing to hit group indexing.  The name refers to the behavior with dynamic-shader-based raytracing.
It is simply made available via [RayQuery](#rayquery) for completeness, enabling inline raytracing to see everything
in an acceleration structure.

> An app might use this as a way to store another arbitrary user value per instance into instance data.
> Or it might be sharing an acceleration structure between dynamic-shader-based and inline raytracing:
> In the dynamic-shader-based case, the value participates in [shader table indexing](raytracing-pipelines.md#addressing-calculations-within-shader-tables)
> and in the inline case the app may achieve some similar equivalent effect manually indexing into its own data structures.

<a id="rayquery-candidategeometryindex"></a>

### RayQuery::CandidateGeometryIndex

#### Declaration

```hlsl
uint RayQuery::CandidateGeometryIndex();
```

#### Return values

The autogenerated index of the current geometry in the bottom-level acceleration structure for the current hit candidate.

<a id="rayquery-candidateprimitiveindex"></a>

### RayQuery::CandidatePrimitiveIndex

#### Declaration

```hlsl
uint RayQuery::CandidatePrimitiveIndex();
```

#### Return values

The autogenerated index of the primitive within the geometry inside the
bottom-level acceleration structure instance for the current hit candidate.

For triangle geometry, this is the triangle
index within the geometry object.

For `D3D12_RAYTRACING_GEOMETRY_TYPE_PROCEDURAL_PRIMITIVE_AABBS`,
this is the index into the AABB array defining the geometry object.

<a id="rayquery-candidateobjectrayorigin"></a>

### RayQuery::CandidateObjectRayOrigin

#### Declaration

```hlsl
float3 RayQuery::CandidateObjectRayOrigin();
```

#### Return values

Object-space origin for the current ray. Object-space refers to the
space of the current bottom-level acceleration structure for the current hit candidate.

<a id="rayquery-candidateobjectraydirection"></a>

### RayQuery::CandidateObjectRayDirection

#### Declaration

```hlsl
float3 RayQuery::CandidateObjectRayDirection();
```

#### Return values

Object-space direction for the current ray. Object-space refers to the
space of the current bottom-level acceleration structure for the current hit candidate.

<a id="rayquery-candidateobjecttoworld3x4"></a>

### RayQuery::CandidateObjectToWorld3x4

#### Declaration

```hlsl
float3x4 RayQuery::CandidateObjectToWorld3x4();
```

#### Return values

Matrix for transforming from object-space to world-space. Object-space
refers to the space of the current bottom-level acceleration structure for the current hit candidate.

The only difference between this and `CandidateObjectToWorld4x3()` is that the matrix is
transposed.

<a id="rayquery-candidateobjecttoworld4x3"></a>

### RayQuery::CandidateObjectToWorld4x3

#### Declaration

```hlsl
float4x3 RayQuery::CandidateObjectToWorld4x3();
```

#### Return values

Matrix for transforming from object-space to world-space. Object-space
refers to the space of the current bottom-level acceleration structure for the current hit candidate.

The only difference between this and `CandidateObjectToWorld3x4()` is that the matrix is
transposed.

<a id="rayquery-candidateworldtoobject3x4"></a>

### RayQuery::CandidateWorldToObject3x4

#### Declaration

```hlsl
float3x4 RayQuery::CandidateWorldToObject3x4();
```

#### Return values

Matrix for transforming from world-space to object-space. Object-space
refers to the space of the current bottom-level acceleration structure for the current hit candidate.

The only difference between this and `CandidateWorldToObject4x3()` is that the matrix is
transposed.

<a id="rayquery-candidateworldtoobject4x3"></a>

### RayQuery::CandidateWorldToObject4x3

#### Declaration

```hlsl
float4x3 RayQuery::CandidateWorldToObject4x3();
```

#### Return values

Matrix for transforming from world-space to object-space. Object-space
refers to the space of the current bottom-level acceleration structure for the current hit candidate.

The only difference between this and `CandidateWorldToObject3x4()` is that the matrix is
transposed.

<a id="rayquery-candidatetrianglebarycentrics"></a>

### RayQuery::CandidateTriangleBarycentrics

#### Declaration

```hlsl
float2 RayQuery::CandidateTriangleBarycentrics();
```

#### Return values

Given attributes `a0`, `a1` and `a2` for the 3 vertices of a triangle, `float2.x` is the weight for `a1` and `float2.y` is the weight for `a2`.

<a id="rayquery-candidatetrianglefrontface"></a>

### RayQuery::CandidateTriangleFrontFace

#### Declaration

```hlsl
bool RayQuery::CandidateTriangleFrontFace();
```

#### Return values

`TRUE` means front face, `FALSE` means back face. See [instance facing flags](#instance-flag-traversal-behavior).

<a id="rayquery-candidatetriangleobjectpositions"></a>

### RayQuery::CandidateTriangleObjectPositions

#### Declaration


```hlsl
BuiltInTrianglePositions RayQuery::CandidateTriangleObjectPositions() const;
```


#### Return values

The [object-space vertex positions](#triangle-object-space-positions) of the current candidate triangle.

<a id="rayquery-committedinstanceindex"></a>

### RayQuery::CommittedInstanceIndex

#### Declaration

```hlsl
uint RayQuery::CommittedInstanceIndex();
```

#### Return values

The autogenerated index of the instance in the top-level
structure for the closest hit committed so far.

<a id="rayquery-committedinstanceid"></a>

### RayQuery::CommittedInstanceID

#### Declaration

```hlsl
uint RayQuery::CommittedInstanceID();
```

#### Return values

The user-provided `InstanceID` on the bottom-level acceleration structure
instance within the top-level structure for the closest hit committed so far.

<a id="rayquery-committedinstancecontributiontohitgroupindex"></a>

### RayQuery::CommittedInstanceContributionToHitGroupIndex

#### Declaration

```hlsl
uint RayQuery::CommittedInstanceContributionToHitGroupIndex();
```

#### Return values

The user-provided `InstanceContributionToHitGroupIndex` on the bottom-level acceleration structure
instance within the top-level structure for the closest hit committed so far.

With inline raytracing, this value has no functional effect, even though the name describes
contributing to hit group indexing.  The name refers to the behavior with dynamic-shader-based raytracing.
It is simply made available via [RayQuery](#rayquery) for completeness, enabling inline raytracing to see everything
in an acceleration structure.

<a id="rayquery-committedgeometryindex"></a>

### RayQuery::CommittedGeometryIndex

#### Declaration

```hlsl
uint RayQuery::CommittedGeometryIndex();
```

#### Return values

The autogenerated index of the geometry in the bottom-level acceleration structure for the closest hit committed so far.

<a id="rayquery-committedprimitiveindex"></a>

### RayQuery::CommittedPrimitiveIndex

#### Declaration

```hlsl
uint RayQuery::CommittedPrimitiveIndex();
```

#### Return values

The autogenerated index of the primitive within the geometry inside the
bottom-level acceleration structure instance for the closest hit committed so far.

For triangle geometry, this is the triangle
index within the geometry object.

For `D3D12_RAYTRACING_GEOMETRY_TYPE_PROCEDURAL_PRIMITIVE_AABBS`,
this is the index into the AABB array defining the geometry object.

<a id="rayquery-committedobjectrayorigin"></a>

### RayQuery::CommittedObjectRayOrigin

#### Declaration

```hlsl
float3 RayQuery::CommittedObjectRayOrigin();
```

#### Return values

Object-space origin for the ray. Object-space refers to the
space of the bottom-level acceleration structure for the closest hit committed so far.

<a id="rayquery-committedobjectraydirection"></a>

### RayQuery::CommittedObjectRayDirection

#### Declaration

```hlsl
float3 RayQuery::CommittedObjectRayDirection();
```

#### Return values

Object-space direction for the ray. Object-space refers to the
space of the bottom-level acceleration structure for the closest hit committed so far.

<a id="rayquery-committedobjecttoworld3x4"></a>

### RayQuery::CommittedObjectToWorld3x4

#### Declaration

```hlsl
float3x4 RayQuery::CommittedObjectToWorld3x4();
```

#### Return values

Matrix for transforming from object-space to world-space. Object-space
refers to the space of the bottom-level acceleration structure for the closest hit committed so far.

The only difference between this and `CommittedObjectToWorld4x3()` is that the matrix is
transposed.

<a id="rayquery-committedobjecttoworld4x3"></a>

### RayQuery::CommittedObjectToWorld4x3

#### Declaration

```hlsl
float4x3 RayQuery::CommittedObjectToWorld4x3();
```

#### Return values

Matrix for transforming from object-space to world-space. Object-space
refers to the space of the bottom-level acceleration structure for the closest hit committed so far.

The only difference between this and `CommittedObjectToWorld3x4()` is that the matrix is
transposed.

<a id="rayquery-committedworldtoobject3x4"></a>

### RayQuery::CommittedWorldToObject3x4

#### Declaration

```hlsl
float3x4 RayQuery::CommittedWorldToObject3x4();
```

#### Return values

Matrix for transforming from world-space to object-space. Object-space
refers to the space of the bottom-level acceleration structure for the closest hit committed so far.

The only difference between this and `CommittedWorldToObject4x3()` is that the matrix is
transposed.

<a id="rayquery-committedworldtoobject4x3"></a>

### RayQuery::CommittedWorldToObject4x3

#### Declaration

```hlsl
float4x3 RayQuery::CommittedWorldToObject4x3();
```

#### Return values

Matrix for transforming from world-space to object-space. Object-space
refers to the space of the bottom-level acceleration structure for the closest hit committed so far.

The only difference between this and `CommittedWorldToObject3x4()` is that the matrix is
transposed.

<a id="rayquery-committedtrianglebarycentrics"></a>

### RayQuery::CommittedTriangleBarycentrics

#### Declaration

```hlsl
float2 RayQuery::CommittedTriangleBarycentrics();
```

#### Return values

Given attributes `a0`, `a1` and `a2` for the 3 vertices of a triangle, `float2.x` is the weight for `a1` and `float2.y` is the weight for `a2`.

<a id="rayquery-committedtrianglefrontface"></a>

### RayQuery::CommittedTriangleFrontFace

#### Declaration

```hlsl
bool RayQuery::CommittedTriangleFrontFace();
```

#### Return values

`TRUE` means front face, `FALSE` means back face. See [instance facing flags](#instance-flag-traversal-behavior).

<a id="rayquery-committedtriangleobjectpositions"></a>

### RayQuery::CommittedTriangleObjectPositions

#### Declaration


```hlsl
BuiltInTrianglePositions RayQuery::CommittedTriangleObjectPositions() const;
```


#### Return values

The [object-space vertex positions](#triangle-object-space-positions) of the closest committed triangle.

<a id="tracerayinline-examples"></a>

## TraceRayInline examples

- [Example 1](#tracerayinline-example-1): Trivially get a simple hit/miss from tracing a ray.
- [Example 2](#tracerayinline-example-2): More general case, handling all the possible states.
- [Example 3](#tracerayinline-example-3): Expensive scenario with simultaneous traces.

### TraceRayInline example 1

Trivial example, just get a simple triangle hit/miss from tracing a ray.

Here is a diagram that matches this example, illustrating what happens behind the scenes: [Specialized TraceRayInline control flow](#specialized-tracerayinline-control-flow).

```hlsl
RaytracingAccelerationStructure myAccelerationStructure : register(t3);

float4 MyPixelShader(float2 uv : TEXCOORD) : SV_Target0
{
    ...
    // Instantiate ray query object.
    // Template parameter allows driver to generate a specialized
    // implementation.
    RayQuery<RAY_FLAG_CULL_NON_OPAQUE |
             RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES |
             RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH> q;

    // Set up a trace.  No work is done yet.
    q.TraceRayInline(
        myAccelerationStructure,
        myRayFlags, // OR'd with flags above
        myInstanceMask,
        myRay);

    // Proceed() below is where behind-the-scenes traversal happens,
    // including the heaviest of any driver inlined code.
    // In this simplest of scenarios, Proceed() only needs
    // to be called once rather than a loop:
    // Based on the template specialization above,
    // traversal completion is guaranteed.
    q.Proceed();

    // Examine and act on the result of the traversal.
    // Was a hit committed?
    if(q.CommittedStatus() == COMMITTED_TRIANGLE_HIT)
    {
        ShadeMyTriangleHit(
            q.CommittedInstanceIndex(),
            q.CommittedPrimitiveIndex(),
            q.CommittedGeometryIndex(),
            q.CommittedRayT(),
            q.CommittedTriangleBarycentrics(),
            q.CommittedTriangleFrontFace() );
    }
    else // COMMITTED_NOTHING
         // From template specialization,
         // COMMITTED_PROCEDURAL_PRIMITIVE_HIT can't happen.
    {
        // Do miss shading
        MyMissColorCalculation(
            q.WorldRayOrigin(),
            q.WorldRayDirection());
    }
    ...
}
```

<a id="specialized-tracerayinline-control-flow"></a>

#### Specialized TraceRayInline control flow

The image below depicts how the [choice of template flags in example 1](#tracerayinline-example-1) used with the initial declaration of `RayQuery` can prune down the [full flow graph](#tracerayinline-control-flow).  There is no shader participation needed in the search for intersections here.  Further, the search is configured to end upon the first hit.  Simplifications like this can free the system to generate more performant inline raytracing code.

![traceRayInlineControlFlow2](../images/raytracing/traceRayInlineControlFlow2.png)

### TraceRayInline example 2

More general case, handling all the possible states.

This diagram illustrates the full control flow to support this type of scenario: [TraceRayInline control flow](#tracerayinline-control-flow).

```hlsl
RaytracingAccelerationStructure myAccelerationStructure : register(t3);

struct MyCustomIntersectionAttributes { float4 a; float3 b; };

[numthreads(64,1,1)]
void MyComputeShader(uint3 DTid : SV_DispatchThreadID)
{
    ...
    // Instantiate ray query object.
    // Template parameter allows driver to generate a specialized
    // implementation.  No specialization in this example.
    RayQuery<RAY_FLAG_NONE> q;

    // Set up a trace
    q.TraceRayInline(
        myAccelerationStructure,
        myRayFlags,
        myInstanceMask,
        myRay);

    // Storage for procedural primitive hit attributes
    MyCustomIntersectionAttributes committedCustomAttribs;

    // Proceed() is where behind-the-scenes traversal happens,
    // including the heaviest of any driver inlined code.
    // Returns TRUE if there's a task for the shader to perform
    // as part of traversal
    while(q.Proceed())
    {
        switch(q.CandidateType())
        {
        case CANDIDATE_PROCEDURAL_PRIMITIVE:
        {
            float tHit;
            MyCustomIntersectionAttributes candidateAttribs;

            // For procedural primitives, opacity is handled manually -
            // if an intersection is determined to not be opaque, just don't consider it
            // as a candidate.
            while(MyProceduralIntersectionEnumerator(
                tHit,
                candidateAttribs,
                q.CandidateInstanceIndex(),
                q.CandidatePrimitiveIndex(),
                q.CandidateGeometryIndex()))
            {
                if( (q.RayTMin() <= tHit) && (tHit <= q.CommittedRayT()) )
                {
                    if(q.CandidateProceduralPrimitiveNonOpaque() &&
                        !MyProceduralAlphaTestLogic(
                            tHit,
                            candidateAttribs,
                            q.CandidateInstanceIndex(),
                            q.CandidatePrimitiveIndex(),
                            q.CandidateGeometryIndex()))
                    {
                        continue; // non opaque
                    }

                    q.CommitProceduralPrimitiveHit(tHit);
                    committedCustomAttribs = candidateAttribs;
                }
            }
            break;
        }
        case CANDIDATE_NON_OPAQUE_TRIANGLE:
        {
            if( MyAlphaTestLogic(
                q.CandidateInstanceIndex(),
                q.CandidatePrimitiveIndex(),
                q.CandidateGeometryIndex(),
                q.CandidateTriangleRayT(),
                q.CandidateTriangleBarycentrics(),
                q.CandidateTriangleFrontFace() ))
            {
                q.CommitNonOpaqueTriangleHit();
            }
            if(MyLogicSaysStopSearchingForSomeReason()) // not typically applicable
            {
                q.Abort(); // Stop traversing and next call to Proceed()
                           // will return FALSE.
                           // Post-traversal results will just be based
                           // on what has been encountered so far.
            }
            break;
        }
        }
    }
    switch(q.CommittedStatus())
    {
    case COMMITTED_TRIANGLE_HIT:
    {
        // Do hit shading
        ShadeMyTriangleHit(
            q.CommittedInstanceIndex(),
            q.CommittedPrimitiveIndex(),
            q.CommittedGeometryIndex(),
            q.CommittedRayT(),
            q.CommittedTriangleBarycentrics(),
            q.CommittedTriangleFrontFace() );
        break;
    }
    case COMMITTED_PROCEDURAL_PRIMITIVE_HIT:
    {
        // Do hit shading for procedural hit,
        // using manually saved hit attributes (committedCustomAttribs)
        ShadeMyProceduralPrimitiveHit(
            committedCustomAttribs,
            q.CommittedInstanceIndex(),
            q.CommittedPrimitiveIndex(),
            q.CommittedGeometryIndex(),
            q.CommittedRayT());
        break;
    }
    case COMMITTED_NOTHING:
    {
        // Do miss shading
        MyMissColorCalculation(
            q.WorldRayOrigin(),
            q.WorldRayDirection());
        break;
    }
    }
    ...
}
```

### TraceRayInline example 3

Expensive scenario with multiple simultaneous traces:

```hlsl
RaytracingAccelerationStructure myAccelerationStructure : register(t3);

float4 MyPixelShader(float2 uv : TEXCOORD) : SV_Target0
{
    ...
    RayQuery<RAY_FLAG_FORCE_OPAQUE> rayQ1;
    rayQ1.TraceRayInline(
      myAccelerationStructure,
      RAY_FLAG_NONE,
      myInstanceMask,
      myRay1);

    RayQuery<RAY_FLAG_FORCE_OPAQUE> rayQ2;
    rayQ2.TraceRayInline(
      myAccelerationStructure,
      RAY_FLAG_NONE,
      myInstanceMask,
      myRay2);

    // traverse rayQ1 and rayQ2 state machines simultaneously for some reason

    ...

    // Assignment from another generates a reference:
    RayQuery<RAY_FLAG_FORCE_OPAQUE> rayQ3 = rayQ2; // template config must match
                                  // rayQ3 and rayQ2 are aliases of each other

    ...

    // Reusing rayQ1 for a new query:
    // This is the one part of this example that's more likely to be useful: tracing a ray
    // sequentially after a previous trace is finished (so just reusing its state for convenience).
    // It's also fine to just declare a different query object, relying on the compiler
    // to notice the lifetimes of each don't overlap.
    rayQ1.TraceRayInline(
      myAccelerationStructure,
      RAY_FLAG_NONE,
      myInstanceMask,
      myRay1);
    // This could be done any time, no need to wait for the original query to be in some state
    // to be allowed to replace with a new trace.
}
```
