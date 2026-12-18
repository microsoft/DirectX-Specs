<a id="ray-traversal-and-inline-raytracing"></a>

# Ray traversal and inline raytracing

<ins><!-- d3d12-review-inline:begin:ray-traversal:introduction:0:authored:model -->Ray traversal searches an [acceleration structure](acceleration-structures.md) for intersections between a ray and the geometry it contains. In a [raytracing pipeline](raytracing-pipelines.md), `TraceRay` can invoke other shaders to process intersections. With [inline raytracing](#inline-raytracing), the calling shader advances a `RayQuery` and handles candidate intersections itself.<!-- d3d12-review-inline:end:ray-traversal:introduction:0:authored:model --></ins>

<a id="rays"></a>

## Rays

<!-- d3d12-review-context:begin:ray-traversal:editorial-20261218:0:modified:ray -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

A ray has an origin, a direction and a parametric interval. The position at `T` is `Origin + T * Direction`. The direction is not normalized. Whether an intersection at `TMin` or `TMax` counts depends on the geometry type. See [Ray extents](#ray-extents).

[TraceRay()](raytracing-pipelines.md#traceray) takes a user-defined payload that shaders can modify as the ray interacts with geometry. The caller sees the modified payload when `TraceRay()` returns. With [inline raytracing](#inline-raytracing), the caller of [RayQuery::TraceRayInline()](#rayquery-tracerayinline) uses its own variables instead of an explicit payload.

<!-- d3d12-review-context:end:ray-traversal:editorial-20261218:0:modified:ray -->

![ray](../images/raytracing/ray.png)

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:interval -->`TMin` never changes over the lifetime of a ray. Traversal can encounter intersections in any spatial order. When a hit is committed, `TMax` becomes the `T` value of the closest hit committed so far. If no hit is committed, `TMax` retains its initial value.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:interval --></ins>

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

<!-- d3d12-review-context:begin:ray-traversal:editorial-20261218:0:modified:extents -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

A triangle intersection must satisfy `TMin < t < TMax`. A procedural primitive intersection must satisfy `TMin <= t <= TMax`.

> Inclusive bounds let the application choose how to handle exactly overlapping procedural intersections. For example, the application can compare the primitive IDs of the committed hit and the candidate to decide whether to accept the new hit.

`TMin` must be nonnegative and must not exceed `TMax`. Positive infinity is valid for either bound.

<!-- d3d12-review-context:end:ray-traversal:editorial-20261218:0:modified:extents -->

No part of the ray origin, direction or T range can be NaN.

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-extents:5 -->The runtime does not enforce these limits.<!-- d3d12-review-inline:end:ray-traversal:R-extents:5 --></ins>

Violating these rules produces undefined behavior.

<a id="coordinate-spaces-and-transforms"></a>

### Coordinate spaces and transforms

<ins><!-- d3d12-review-inline:begin:ray-traversal:N-spaces:0:authored:migration-e7f5aef5e9b5efc0-0 -->The instance-to-world matrix is the `Transform[3][4]` member of [D3D12_RAYTRACING_INSTANCE_DESC](acceleration-structures.md#d3d12_raytracing_instance_desc). Implementations transform rays, rather than all the geometry and axis-aligned bounding boxes (AABBs). Per-geometry transforms are defined in [D3D12_RAYTRACING_GEOMETRY_TRIANGLES_DESC](acceleration-structures.md#d3d12_raytracing_geometry_triangles_desc).<!-- d3d12-review-inline:end:ray-traversal:N-spaces:0:authored:migration-e7f5aef5e9b5efc0-0 --></ins>

<a id="triangle-and-procedural-intersections"></a>

## Triangle and procedural intersections

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-triangle-overview:0:modified:source-f8fda3c444f496f9-0-0 -->Geometry<!-- d3d12-review-inline:end:ray-traversal:R-triangle-overview:0:modified:source-f8fda3c444f496f9-0-0 --></ins> in a bottom-level acceleration structure (BLAS)
can be represented as triangle meshes which use built-in ray-triangle
intersection support that passes triangle barycentrics describing the
intersection to subsequent shaders.

An alternative representation for geometry in a bottom-level
acceleration structure is an axis-aligned bounding box which contains a
procedural primitive. The surface is defined by running an application-defined intersection shader to evaluate intersections when a ray hits
the bounding box. The shader defines the attributes describing
intersections to pass on to subsequent shaders, including the current T
value.

Using intersection shaders instead of the <ins><!-- d3d12-review-inline:begin:ray-traversal:R-procedural-overview:1:modified:source-e9294c6493492d53-0-0 -->built<!-- d3d12-review-inline:end:ray-traversal:R-procedural-overview:1:modified:source-e9294c6493492d53-0-0 --></ins>-in ray-triangle
intersection is less efficient but offers far more flexibility.

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-procedural-overview:2:modified:hlsl-link-label -->See [Intersection shader](raytracing-pipelines.md#intersection-shader).<!-- d3d12-review-inline:end:ray-traversal:R-procedural-overview:2:modified:hlsl-link-label --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:N-procedural-inline:0:authored:migration-9587075fc0059927-0 -->For inline traversal the application performs procedural intersection and opacity evaluation in the calling shader, rather than in an intersection shader. See [CommitProceduralPrimitiveHit](#rayquery-commitproceduralprimitivehit). The [input AABB planes](acceleration-structures.md#aabb-volume) are not clipping planes for the procedural surface.<!-- d3d12-review-inline:end:ray-traversal:N-procedural-inline:0:authored:migration-9587075fc0059927-0 --></ins>

<a id="triangle-intersection-attributes"></a>

### Triangle intersection attributes

<ins><!-- d3d12-review-inline:begin:ray-traversal:T-TriangleAttributes:0:modified:migration-5ec64ea41f67563c-0 -->For triangle geometry via fixed-function triangle intersection, the
structure used is the following:<!-- d3d12-review-inline:end:ray-traversal:T-TriangleAttributes:0:modified:migration-5ec64ea41f67563c-0 --></ins>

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

<!-- d3d12-review-context:begin:ray-traversal:triangle-positions:0:authored:vertices -->
In SM6.10 and later, a shader can retrieve the three object-space vertex positions of a triangle hit. The vertices follow the build input order, which is also the [barycentric order](#triangle-intersection-attributes). See [DXIL triangle position results](dxil.md#triangle-position-results) for the operations available for each hit state.

The returned coordinates exactly match the build input converted to 32-bit floating point. If the build specifies a nonidentity [per-geometry transform](acceleration-structures.md#d3d12_raytracing_geometry_triangles_desc), the driver applies it before storing the positions. The resulting coordinates may differ from those computed by applying the same transform in application code.
<!-- d3d12-review-context:end:ray-traversal:triangle-positions:0:authored:vertices -->

<!-- d3d12-review-context:begin:ray-traversal:triangle-positions:0:authored:access -->
Retrieving positions is undefined unless the build enabled geometry data access for the hit triangle. For a conventional BLAS this requires `D3D12_RAYTRACING_ACCELERATION_STRUCTURE_BUILD_FLAG_ALLOW_DATA_ACCESS`.

Cluster construction is still in preview and is not covered in detail here. See [Clustered geometry](../Raytracing2.md#clustered-geometry) and [cluster data access flags](../Raytracing2.md#d3d12_rtas_operation_flags) in the DXR Part 2 specification.
<!-- d3d12-review-context:end:ray-traversal:triangle-positions:0:authored:access -->

<a id="fixed-function-ray-triangle-intersection-specification"></a>

## Fixed-function ray-triangle intersection specification

For manifold geometry:

- A single ray striking an edge in a scene must report an intersection
with only one of the incident triangles. A ray striking a vertex must
report an intersection with only one of the incident triangles. Which
triangle is chosen may vary for different rays intersecting the same
edge.

![sharedEdge](../images/raytracing/sharedEdge.png)![sharedVertex](../images/raytracing/sharedVertex.png)

In the above examples of a shared edge intersection and a shared vertex
intersection, only one triangle must be reported as intersected in each
case.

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

It is expected that implementations of watertight ray triangle
intersections are possible without having to resort to costly paths such
as double precision fallbacks. <ins><!-- d3d12-review-inline:begin:ray-traversal:R-triangle-math:12:modified:migration-a886599c55c05a5c-0 -->This includes following a form<!-- d3d12-review-inline:end:ray-traversal:R-triangle-math:12:modified:migration-a886599c55c05a5c-0 --></ins>
of top-left rule discussed below to remove double hits on edges.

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

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:directions -->Ray directions on the unit sphere map to three possible intersection planes.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:directions --></ins>

![directionMapping1](../images/raytracing/directionMapping1.png)![directionMapping2](../images/raytracing/directionMapping2.png)

Choose the left direction within the plane based on the next largest
magnitude component of the normal.

In the following image, this corresponds to the colored triangular regions
and corresponding left directions within the plane. There are two
possible left directions within each of the three possible planes.

![leftDirection](../images/raytracing/leftDirection.png)

#### Triangle intersection

- <ins><!-- d3d12-review-inline:begin:ray-traversal:R-triangle-math:29 -->Project the triangle onto the ray's plane.<!-- d3d12-review-inline:end:ray-traversal:R-triangle-math:29 --></ins>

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
edges parallel to the left direction. <ins><!-- d3d12-review-inline:begin:ray-traversal:R-triangle-math:31:modified:edge-sentences -->In one case, the edge in question is an upper edge, which is inclusive. In the other case, the edge is a lower edge, which is exclusive.<!-- d3d12-review-inline:end:ray-traversal:R-triangle-math:31:modified:edge-sentences --></ins>

![classifyingEdges](../images/raytracing/classifyingEdges.png)

As a series of rays strike an edge, the left direction can change 90°.
Because of the change in left direction, the inclusive/exclusive
classification of an edge can change along the length of the edge.
Classification may also change if the intersection plane changes (also a
function of ray direction) along the length of an edge.

<a id="traversal-order-hit-selection-and-repeated-intersections"></a>
<a id="repeated-shader-invocations"></a>

## Repeated shader invocations

<ins><!-- d3d12-review-inline:begin:ray-traversal:N-duplication:0:authored:migration-fdbc6031eadd3683-0 -->An [intersection shader](raytracing-pipelines.md#minor-intersection-shader-details) may run more than once for the same ray and procedural primitive. The [geometry flag](#geometry-flag-traversal-behavior) `D3D12_RAYTRACING_GEOMETRY_FLAG_NO_DUPLICATE_ANYHIT_INVOCATION` limits **any hit** shader invocations to at most one per ray-primitive intersection.<!-- d3d12-review-inline:end:ray-traversal:N-duplication:0:authored:migration-fdbc6031eadd3683-0 --></ins>

<a id="instance-masking"></a>

## Instance masking

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-mask:0:modified:source-7a770ea76ce263d7-0-0 -->[Geometry instances](acceleration-structures.md#d3d12_raytracing_instance_desc)<!-- d3d12-review-inline:end:ray-traversal:R-mask:0:modified:source-7a770ea76ce263d7-0-0 --></ins> in top-level
acceleration structures each contain an 8-bit user-defined `InstanceMask`.
<ins><!-- d3d12-review-inline:begin:ray-traversal:R-mask:0:modified:source-7a770ea76ce263d7-0-1 -->[TraceRay()](raytracing-pipelines.md#traceray) and [RayQuery::TraceRayInline()](#rayquery-tracerayinline) use the bottom 8 bits of the<!-- d3d12-review-inline:end:ray-traversal:R-mask:0:modified:source-7a770ea76ce263d7-0-1 --></ins> input parameter
`InstanceInclusionMask`, which gets ANDed with the `InstanceMask` from any
geometry instance that is a candidate for intersection. If the result of
the AND is zero, the intersection is ignored.

> This feature allows apps to represent different subsets of geometry within a single acceleration structure as opposed to having to build separate acceleration structures for each subset. The app can choose how to trade traversal performance versus overhead for maintaining multiple acceleration structures.
>
> An example would be culling objects that an app doesn't want to contribute to a shadow determination but otherwise remain visible.
>
> Another way to look at this is:
>
> The bits in `InstanceMask` define which "groups" an instance belongs to. (If it is set to zero the instance will always be rejected\!)
>
> The bits in the ray's `InstanceInclusionMask` define which groups to include during traversal.

<a id="ray-flags"></a>

## Ray flags

Ray flags are passed to [TraceRay()](raytracing-pipelines.md#traceray) or [RayQuery::TraceRayInline()](#rayquery-tracerayinline) to override
transparency, culling, and early-out behavior. <ins><!-- d3d12-review-inline:begin:ray-traversal:T-RayFlags:0:modified:example-link -->See [Shadow rays with TraceRay](#flags-per-ray).<!-- d3d12-review-inline:end:ray-traversal:T-RayFlags:0:modified:example-link --></ins>

Ray flags are also a template parameter to [RayQuery](#rayquery) objects to enable static specialization - runtime behavior of [RayQuery::TraceRayInline()](#rayquery-tracerayinline) takes on the OR of dynamic and static/template ray flags.

Shaders that interact with rays can query the
current flags via [RayFlags()](raytracing-pipelines.md#rayflags) or [RayQuery::RayFlags()](#rayquery-rayflags) intrinsics.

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
| `RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH` | The first ray-primitive intersection encountered in a raytrace automatically causes [AcceptHitAndEndSearch()](raytracing-pipelines.md#accepthitandendsearch) to be called immediately after the any hit shader (including if there is no any hit shader).<br><br>The only exception is when the preceding [any hit](raytracing-pipelines.md#any-hit-shaders) shader calls [IgnoreHit()](raytracing-pipelines.md#ignorehit), in which case the ray continues unaffected (such that the next hit becomes another candidate to be the first hit). For this exception to apply, the any hit shader has to actually be executed. So if the any hit shader is skipped because the hit is treated as opaque (e.g. due to `RAY_FLAG_FORCE_OPAQUE` or [D3D12_RAYTRACING_GEOMETRY_FLAG_OPAQUE](acceleration-structures.md#d3d12_raytracing_geometry_flags) or [D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_OPAQUE](acceleration-structures.md#d3d12_raytracing_instance_flags) being set), then [AcceptHitAndEndSearch()](raytracing-pipelines.md#accepthitandendsearch) is called.<br><br>If a [closest hit](raytracing-pipelines.md#closest-hit-shaders) shader is present at the first hit, it gets invoked (unless `RAY_FLAG_SKIP_CLOSEST_HIT_SHADER` is also present). The one hit that was found is considered "closest", even though other potential hits that might be closer on the ray may not have been visited.<br><br>A typical use for this flag is for shadows, where only a single hit needs to be found.<br><br>In the case of [RayQuery::TraceRayInline()](#rayquery-tracerayinline), the impact of this flag is similar to the above, except applied to [TraceRayInline control flow](#tracerayinline-control-flow), where after the first committed hit, either from fixed function intersection or from the shader, traversal completes. |
| `RAY_FLAG_SKIP_CLOSEST_HIT_SHADER` | Even if at least one hit has been committed, and the hit group for the closest hit contains a closest hit shader, skip execution of that shader.<br><br>See [Flags per ray](#flags-per-ray).<br><br><ins><!-- d3d12-review-inline:begin:ray-traversal:cells-20261218:0:modified:inline -->This flag is not allowed for [RayQuery::TraceRayInline()](#rayquery-tracerayinline) or in [RayQuery](#rayquery)'s template parameter, where it has no meaning.<!-- d3d12-review-inline:end:ray-traversal:cells-20261218:0:modified:inline --></ins> |
| `RAY_FLAG_CULL_BACK_FACING_TRIANGLES` | Enables culling of back facing triangles. See [instance triangle-facing flags](acceleration-structures.md#d3d12_raytracing_instance_flags).<br><br>On instances that specify [D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE](acceleration-structures.md#d3d12_raytracing_instance_flags), this flag has no effect.<br><br>On <ins><!-- d3d12-review-inline:begin:ray-traversal:cells-20261218:0:modified:back -->[procedural primitive geometry](acceleration-structures.md#d3d12_raytracing_geometry_type)<!-- d3d12-review-inline:end:ray-traversal:cells-20261218:0:modified:back --></ins>, this flag has no effect.<br><br>This flag is mutually exclusive to `RAY_FLAG_CULL_FRONT_FACING_TRIANGLES`. |
| `RAY_FLAG_CULL_FRONT_FACING_TRIANGLES` | Enables culling of front facing triangles. See [instance triangle-facing flags](acceleration-structures.md#d3d12_raytracing_instance_flags).<br><br>On instances that specify [D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE](acceleration-structures.md#d3d12_raytracing_instance_flags), this flag has no effect.<br><br> On <ins><!-- d3d12-review-inline:begin:ray-traversal:cells-20261218:0:modified:front -->[procedural primitive geometry](acceleration-structures.md#d3d12_raytracing_geometry_type)<!-- d3d12-review-inline:end:ray-traversal:cells-20261218:0:modified:front --></ins>, this flag has no effect.<br><br>This flag is mutually exclusive to `RAY_FLAG_CULL_BACK_FACING_TRIANGLES`. |
| `RAY_FLAG_CULL_OPAQUE` | Culls all primitives that are considered opaque based on their [geometry](acceleration-structures.md#d3d12_raytracing_geometry_flags) and [instance](acceleration-structures.md#d3d12_raytracing_instance_flags) flags.<br><br>This flag is mutually exclusive to `RAY_FLAG_FORCE_OPAQUE`, `RAY_FLAG_FORCE_NON_OPAQUE`, and `RAY_FLAG_CULL_NON_OPAQUE`. |
| `RAY_FLAG_CULL_NON_OPAQUE` | Culls all primitives that are considered non-opaque based on their [geometry](acceleration-structures.md#d3d12_raytracing_geometry_flags) and [instance](acceleration-structures.md#d3d12_raytracing_instance_flags) flags.<br><br>This flag is mutually exclusive to `RAY_FLAG_FORCE_OPAQUE`, `RAY_FLAG_FORCE_NON_OPAQUE`, and `RAY_FLAG_CULL_OPAQUE`. |
| `RAY_FLAG_SKIP_TRIANGLES` | Culls all triangles.<br><br>This flag is mutually exclusive to `RAY_FLAG_CULL_FRONT_FACING_TRIANGLES`, `RAY_FLAG_CULL_BACK_FACING_TRIANGLES` and `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES`.<br><br>If instances specify [D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE](acceleration-structures.md#d3d12_raytracing_instance_flags) it has no effect, as that flag is meant for disabling front or back culling only.  In other words `RAY_FLAG_SKIP_TRIANGLES` cannot be overruled.<br><br>This flag is only supported as of [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) implementations. |
| `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` | Culls all procedural primitives.<br><br>This flag is mutually exclusive to `RAY_FLAG_SKIP_TRIANGLES`.<br><br>This flag is only supported as of [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) implementations. |
| `RAY_FLAG_FORCE_OMM_2_STATE` | Treat unknown opaque and unknown transparent as opaque and transparent, respectively during traversal. If an instance is flagged with [D3D12_RAYTRACING_INSTANCE_FLAG_DISABLE_OMMS](acceleration-structures.md#d3d12_raytracing_instance_flags) that takes precedence over this flag.<br><br><ins><!-- d3d12-review-inline:begin:ray-traversal:cells-20261218:0:modified:unsupported -->Applications must not set this flag without OMM capability; this is the [provisional conservative condition](#omm-force-two-state-provisional-condition).<!-- d3d12-review-inline:end:ray-traversal:cells-20261218:0:modified:unsupported --></ins> This flag is also documented in a separate [HLSL Opacity Micromaps](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0024-opacity-micromaps.md) spec. |

<a id="flags-per-ray"></a>

### Flags per ray: shadow rays with TraceRay

<!-- d3d12-review-context:begin:ray-traversal:R-flags-example:1:modified:migration-afe63bfae0fb3b07-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

> To trace a shadow ray toward a distant light, a [ray generation shader](raytracing-pipelines.md#ray-generation-shaders) can call [TraceRay()](raytracing-pipelines.md#traceray) with `RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH | RAY_FLAG_SKIP_CLOSEST_HIT_SHADER` and then exit. Any hit shaders can evaluate transparency. Adding `RAY_FLAG_FORCE_OPAQUE` skips that evaluation.
>
> The first accepted hit ends the search, even if another intersection would be closer. No [closest hit shader](raytracing-pipelines.md#closest-hit-shaders) runs. If no hit is accepted, the [miss shader](raytracing-pipelines.md#miss-shaders) evaluates the light contribution and writes it to a UAV.
>
> An application can also skip shaders by setting their [shader identifiers](raytracing-pipelines.md#shader-identifier) to NULL. With ray flags the application need not configure NULL bindings and the implementation can skip the corresponding lookups.

<!-- d3d12-review-context:end:ray-traversal:R-flags-example:1:modified:migration-afe63bfae0fb3b07-0 -->

<a id="geometry-flag-traversal-behavior"></a>

### Geometry flag traversal behavior

| Value | Definition |
| --------- | ---------- |
| `D3D12_RAYTRACING_GEOMETRY_FLAG_NONE` | No options specified. |
| `D3D12_RAYTRACING_GEOMETRY_FLAG_OPAQUE` | When rays encounter this geometry, the geometry acts as if no any hit shader is present. It is recommended to use this flag liberally, as it can enable important ray processing optimizations. Note that this behavior can be overridden on a per-instance basis with [D3D12_RAYTRACING_INSTANCE_FLAGS](acceleration-structures.md#d3d12_raytracing_instance_flags) and on a per-ray basis using [Ray flags](#ray-flags) in [TraceRay()](raytracing-pipelines.md#traceray) and [RayQuery::TraceRayInline()](#rayquery-tracerayinline). |
| `D3D12_RAYTRACING_GEOMETRY_FLAG_NO_DUPLICATE_ANYHIT_INVOCATION` | By default, the system is free to trigger an [any hit shader](raytracing-pipelines.md#any-hit-shaders) more than once for a given ray-primitive intersection. This flexibility helps improve the traversal efficiency of acceleration structures in certain cases. For instance, if the acceleration structure is implemented internally with bounding volumes, the implementation may find it beneficial to store relatively long triangles in multiple bounding boxes rather than a larger single box.<br><br>However, some application use cases require that intersections be reported to the any hit shader at most once. This flag enables that guarantee for the given geometry, potentially with some performance impact.<br><br>This flag applies to all [geometry types](acceleration-structures.md#d3d12_raytracing_geometry_type). |

<a id="instance-flag-traversal-behavior"></a>

### Instance flag traversal behavior

| Value | Definition |
| --------- | ---------- |
| `D3D12_RAYTRACING_INSTANCE_FLAG_NONE` | No options specified. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE` | Disables front/back face culling for this instance. The [Ray flags](#ray-flags) `RAY_FLAG_CULL_BACK_FACING_TRIANGLES` and `RAY_FLAG_CULL_FRONT_FACING_TRIANGLES` will have no effect on this instance. `RAY_FLAG_SKIP_TRIANGLES` takes precedence however - if that flag is set, then `D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_CULL_DISABLE` has no effect, and all triangles will be skipped. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_TRIANGLE_FRONT_COUNTERCLOCKWISE` |  This flag reverses front and back facings, which is useful if for example, the application's natural winding order differs from the default (described below).<br><br>By default, a triangle is front facing if its vertices appear clockwise from the ray origin and back facing if its vertices appear counter-clockwise from the ray origin, in object space in a left-handed coordinate system.<br><br>Since these winding direction rules are defined in object space, they are unaffected by instance transforms. For example, an instance transform matrix with negative determinant (e.g. mirroring some geometry) does not change the facing of the triangles within the instance. Per-geometry transforms, by contrast, (defined in [D3D12_RAYTRACING_GEOMETRY_TRIANGLES_DESC](acceleration-structures.md#d3d12_raytracing_geometry_triangles_desc)), get combined with the associated vertex data in object space, so a negative determinant matrix there *does* flip triangle winding. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_OPAQUE` | The instance will act as if [D3D12_RAYTRACING_GEOMETRY_FLAG_OPAQUE](acceleration-structures.md#d3d12_raytracing_geometry_flags) had been specified for all the geometries in the bottom-level acceleration structure referenced by the instance. Note that this behavior can be overridden by the [ray flag](#ray-flags) `RAY_FLAG_FORCE_NON_OPAQUE`.<br><br>Mutually exclusive to the `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_NON_OPAQUE` flag. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_NON_OPAQUE` | The instance will act as if [D3D12_RAYTRACING_GEOMETRY_FLAG_OPAQUE](acceleration-structures.md#d3d12_raytracing_geometry_flags) had not been specified for any of the geometries in the bottom-level acceleration structure referenced by the instance. Note that this behavior can be overridden by the [ray flag](#ray-flags) `RAY_FLAG_FORCE_OPAQUE`.<br><br>Mutually exclusive to the `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_OPAQUE` flag. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_FORCE_OMM_2_STATE` | Ignore the Unknown state and only consider the Transparent/Opaque bit for all 4-state Opacity Micromaps encountered during traversal. This flag has no effect if `D3D12_RAYTRACING_INSTANCE_FLAG_DISABLE_OMMS` is set. This is part of the [Opacity Micromaps](#opacity-micromaps) feature. |
| `D3D12_RAYTRACING_INSTANCE_FLAG_DISABLE_OMMS` | Disable Opacity Micromaps for all triangles, and revert to using geometry opaque/non-opaque state instead (original behavior). This flag is only valid if the referenced BLAS was built with the [D3D12_RAYTRACING_ACCELERATION_STRUCTURE_BUILD_FLAG_ALLOW_DISABLE_OMMS](acceleration-structures.md#d3d12_raytracing_acceleration_structure_build_flags) flag. Omitting the flag during BLAS build will result in undefined behavior. This is part of the [Opacity micromaps](#opacity-micromaps) feature. |

<a id="pipeline-flag-traversal-behavior"></a>

### Pipeline flag traversal behavior

| Value | Definition |
| --------- | ---------- |
| `D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_TRIANGLES` | For any [TraceRay()](raytracing-pipelines.md#traceray) call within this raytracing pipeline, add in the `RAY_FLAG_SKIP_TRIANGLES` [Ray flag](#ray-flags). The resulting combination of ray flags must be valid.  The presence of this flag in a raytracing pipeline config does not show up in a [RayFlags()](raytracing-pipelines.md#rayflags) call from a shader.  Implementations may be able to optimize pipelines knowing that a particular primitive type need not be considered. |
| `D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_PROCEDURAL_PRIMITIVES` | For any [TraceRay()](raytracing-pipelines.md#traceray) call within this raytracing pipeline, add in the `RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES` [Ray flag](#ray-flags). The resulting combination of ray flags must be valid.  The presence of this flag in a raytracing pipeline config does not show up in a [RayFlags()](raytracing-pipelines.md#rayflags) call from a shader. Implementations may be able to optimize pipelines knowing that a particular primitive type need not be considered. |
| `D3D12_RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS` | If this flag is specified, the pipeline supports Opacity Micromaps. If a triangle with an OMM is encountered during traversal with this flag cleared, behavior is undefined. This flag should not be set if there are no OMMs present, since it may incur a small penalty on traversal performance overall.  This flag is part of the [Opacity Micromaps](#opacity-micromaps) feature. This flag applies to accessing OMMs via [TraceRay()](raytracing-pipelines.md#traceray), whereas for [RayQuery::TraceRayInline()](#rayquery-tracerayinline), the same is accomplished by specifying [RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS](#rayquery-flags) in the second template parameter to [RayQuery](#rayquery). |

<a id="opacity-micromaps"></a>

## Opacity micromap traversal

Opacity micromaps (OMMs) classify micro-triangles as opaque, transparent or unknown. When a ray intersects a triangle with a linked OMM, the intersection point within the barycentric space of the triangle is used to look up the opacity at that location.

The geometry opaque/non-opaque flag state is ignored for triangles which have linked OMMs (that aren't disabled via flags), as OMMs give much more fine-grained control and are intended to replace the geometry-wide state where possible.

Ray flags and instance flags may still alter the state of opaque or unknown hits, but note that any such flags are only applied *after* the OMM hit classification has occurred. This means that once the OMM has been evaluated, there is no way to turn a transparent micro-triangle miss into a hit even by using force-opaque ray or instance flags.

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-omm-pipeline:10:modified:disable-present-state -->Applications can disable OMMs for individual instances, reverting to the geometry-specified behavior, with the [D3D12_RAYTRACING_INSTANCE_FLAG_DISABLE_OMMS](acceleration-structures.md#d3d12_raytracing_instance_flags) instance flag.<!-- d3d12-review-inline:end:ray-traversal:R-omm-pipeline:10:modified:disable-present-state --></ins>
This flag is only valid if the referenced BLAS was originally built with the [D3D12_RAYTRACING_ACCELERATION_STRUCTURE_BUILD_FLAG_ALLOW_DISABLE_OMMS](acceleration-structures.md#d3d12_raytracing_acceleration_structure_build_flags) build flag.

> Disabling OMMs on a per-instance basis is useful to implement certain level-of-detail schemes.

<a id="opacity-micromaps-and-traceray"></a>

### Opacity micromaps and TraceRay

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:pipeline-omm -->For [TraceRay()](raytracing-pipelines.md#traceray), specify [D3D12_RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS](state-objects.md#d3d12_raytracing_pipeline_flags) in the pipeline configuration to enable opacity micromaps.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:pipeline-omm --></ins>

- If OMMs are known not to be used, it is more efficient to not specify the [D3D12_RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS](state-objects.md#d3d12_raytracing_pipeline_flags) flag.
- If the flag is omitted and an OMM is encountered during ray traversal, behavior is undefined.

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-omm-pipeline:3:authored:migration-3833b34b4d05896e-0 -->If no ray or instance flag overrides the classification, the outcomes are:<!-- d3d12-review-inline:end:ray-traversal:R-omm-pipeline:3:authored:migration-3833b34b4d05896e-0 --></ins>

- If it is opaque, then the hit is committed.
- If it is transparent, the hit is ignored and traversal resumes.
- If it is unknown, the attached any hit shader is invoked.

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-omm-pipeline:5:modified:diagram-intro -->The following diagram shows how opacity micromaps affect [TraceRay()](raytracing-pipelines.md#traceray) control flow:<!-- d3d12-review-inline:end:ray-traversal:R-omm-pipeline:5:modified:diagram-intro --></ins>

<figure>

![Opacity micromaps affect the control flow of `TraceRay()` between the discovery of a new closest hit and its processing.](../images/raytracing/UpdatedTraceRayControlFlow.jpg)

  <figcaption>Opacity micromap classification in `TraceRay()`.</figcaption>
</figure>

<a id="opacity-micromaps-and-tracerayinline"></a>

### Opacity micromaps and TraceRayInline

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-omm-inline:0:modified:template-parameter -->For inline raytracing, specify [RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS](#rayquery-flags) in the second template argument of the [RayQuery](#rayquery) object.<!-- d3d12-review-inline:end:ray-traversal:R-omm-inline:0:modified:template-parameter --></ins>

```hlsl
RayQuery<RAY_FLAGS,RAYQUERY_FLAGS>
```

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-omm-inline:2 -->A nonzero second template argument requires Shader Model 6.9 or later.<!-- d3d12-review-inline:end:ray-traversal:R-omm-inline:2 --></ins>

- If OMMs are known not to be used, it is more efficient to not specify the `RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS` flag.
- If the flag is omitted and an OMM is encountered during ray traversal, behavior is undefined.

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-omm-inline:5:authored:migration-12bfdef9676aab34-0 -->If no ray or instance flag overrides the classification, the outcomes are:<!-- d3d12-review-inline:end:ray-traversal:R-omm-inline:5:authored:migration-12bfdef9676aab34-0 --></ins>

- If it is opaque, then the hit is committed.
- If it is transparent, the hit is ignored and traversal resumes.
- If it is unknown, a candidate hit is returned.

<a id="inline-raytracing"></a>

## Inline raytracing

<!-- d3d12-review-context:begin:ray-traversal:editorial-20261218:0:modified:inline -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

[TraceRayInline()](#rayquery-tracerayinline) and [TraceRay()](raytracing-pipelines.md#traceray) use the same acceleration structures. With inline raytracing, the calling shader handles all shading without invoking separate shaders. Any shader stage can use a [RayQuery](#rayquery), including raytracing stages such as any hit and closest hit.

The shader declares a local `RayQuery` object and calls `TraceRayInline()` to initialize it. [Proceed()](#rayquery-proceed) advances traversal. The hardware handles acceleration structure accesses, including box and triangle intersection tests. The shader evaluates candidates that require its attention and uses [CommittedStatus()](#rayquery-committedstatus) to distinguish a hit from a miss when traversal finishes.

<!-- d3d12-review-context:end:ray-traversal:editorial-20261218:0:modified:inline -->

Inline raytracing is supported by [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) raytracing implementations.

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-inline-overview:5:modified:examples-link -->See [TraceRayInline examples](#tracerayinline-examples).<!-- d3d12-review-inline:end:ray-traversal:R-inline-overview:5:modified:examples-link --></ins>

<!-- d3d12-review-context:begin:ray-traversal:R-inline-overview:6 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

> For a shadow test that needs only a hit or miss, a shader can specify `RAY_FLAG_CULL_NON_OPAQUE | RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES | RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH`. Only opaque triangles can produce hits, so the shader can finish traversal with one call to `Proceed()`. See [Example 1](#tracerayinline-example-1).
>
> Inlining shading work gives the implementation fewer opportunities to optimize it. For complex shading, performance can depend heavily on coherence across threads and on how the application organizes its data.

<!-- d3d12-review-context:end:ray-traversal:R-inline-overview:6 -->

<a id="tracerayinline-control-flow"></a>

### TraceRayInline control flow

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:diagram -->The orange boxes show fixed-function operations. The blue boxes show where the calling shader has control. The available [RayQuery methods](#rayquery-intrinsics) depend on the query state. Compare [TraceRay control flow](raytracing-pipelines.md#traceray-control-flow), where separate shaders can run.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:diagram --></ins>

![traceRayInlineControlFlow](../images/raytracing/traceRayInlineControlFlow.png)

\[1\] [RayQuery::Proceed()](#rayquery-proceed) searches the acceleration structure to enumerate
primitives that may intersect the ray, conservatively: If a primitive is
intersected by the ray and is within the current [ray extents](#ray-extents)
interval, it is guaranteed to be enumerated eventually. If a primitive
is not intersected by the ray or is outside the current [ray extents](#ray-extents), it may or may not be enumerated. Note that TMax is updated
when a hit is committed <ins><!-- d3d12-review-inline:begin:ray-traversal:R-inline-flow:2:modified:migration-d2c04d70293f79ae-0 -->(available to the shader through [RayQuery::CommittedRayT()](#rayquery-committedrayt))<!-- d3d12-review-inline:end:ray-traversal:R-inline-flow:2:modified:migration-d2c04d70293f79ae-0 --></ins>.  [RayQuery::Proceed()](#rayquery-proceed) represents where the bulk of system acceleration structure traversal is implemented (including code inlining where applicable).  [RayQuery::Abort()](#rayquery-abort) is an optional shortcut for the shader to be able to cause traversal to appear to be complete, via [RayQuery::Proceed()](#rayquery-proceed) returning `FALSE`.  So it is just a convenient way to exit the shader's traversal loop.  A shader can instead choose to break out of its traversal logic manually as well with normal shader code branching (invisible to the system).  This works since, <ins><!-- d3d12-review-inline:begin:ray-traversal:R-inline-flow:2:modified:flow-seven-reference -->as discussed in \[7\]<!-- d3d12-review-inline:end:ray-traversal:R-inline-flow:2:modified:flow-seven-reference --></ins>, the shader can call [RayQuery::CommittedStatus()](#rayquery-committedstatus) and related methods for retrieving committed hit information at any time after a [RayQuery::TraceRayInline](#rayquery-tracerayinline) call.

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-inline-flow:3 -->\[2\] Consider the case where the geometry is not triangle based.  Instead of fixed function triangle intersection [RayQuery::Proceed()](#rayquery-proceed) returns control to the shader.  It is the responsibility of the shader to evaluate all procedural intersections for this acceleration structure node, including resolving transparency for them if necessary without the system seeing what's happening.  The net result in terms of traversal is to call [RayQuery::CommitProceduralPrimitiveHit()](#rayquery-commitproceduralprimitivehit) zero or more times for hits the shader determines are closest so far.<!-- d3d12-review-inline:end:ray-traversal:R-inline-flow:3 --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:opacity -->\[3\] Opacity depends on geometry and instance flags and the combined static and dynamic [ray flags](#ray-flags). For a triangle with an enabled opacity micromap, [micromap classification](#opacity-micromaps) replaces the geometry opacity flag before ray and instance overrides.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:opacity --></ins>

\[4\] While in `CANDIDATE_PROCEDURAL_PRIMITIVE` state it is ok to call [RayQuery::CommitProceduralPrimitiveHit()](#rayquery-commitproceduralprimitivehit) zero or more times for a given candidate, as long as each time called, the shader has manually ensured that the latest hit being committed is within the current [ray extents](#ray-extents).  The system does not do this work for procedural primitives.  So new committed hits will update TMax multiple times as they are encountered.  For simplicity, the flow diagram doesn't visually depict the situation of multiple commits per candidate.  Alternatively the shader could enumerate all procedural hits for the current candidate and just call `CommitProceduralPrimitiveHit()` once for the closest hit found that the shader has calculated will be the new TMax.

\[5\] While in `CANDIDATE_NON_OPAQUE_TRIANGLE` state, the system has already determined that the candidate would be the closest hit so far in the [ray extents](#ray-extents) (e.g. would be new TMax if committed).  It is ok for the shader to call [RayQuery::CommitNonOpaqueTriangleHit()](#rayquery-commitnonopaquetrianglehit) zero or more times for a given candidate.  If called more than once, subsequent calls simply have <ins><!-- d3d12-review-inline:begin:ray-traversal:R-inline-flow:6:modified:source-054f2746a626b7de-0-0 -->no<!-- d3d12-review-inline:end:ray-traversal:R-inline-flow:6:modified:source-054f2746a626b7de-0-0 --></ins> effect as the hit has already been committed.  For simplicity, the flow diagram doesn't visually depict the situation of multiple commits per candidate.

\[6\] The search for hits is ended at this point if the
`RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH` [ray flag](#ray-flags) is set.

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:status -->\[7\] A shader can call [RayQuery::CommittedStatus()](#rayquery-committedstatus) at any time after initialization. It reports the current result without ending traversal. For example, a shader can break out of a traversal loop without calling [Abort()](#rayquery-abort), inspect the result and resume traversal.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:status --></ins>

\[8\] The endpoint of the graph is trivially reachable anytime the shader has control simply by not calling methods that advance `RayQuery` state.  The shader can arbitrarily choose to stop using the `RayQuery` object, or do final shading based on whatever the current state of the `RayQuery` object is.  The shader can even reset the query regardless of its current state at any time by calling [RayQuery::TraceRayInline()](#rayquery-tracerayinline) again to initialize a new trace.

<a id="specialized-tracerayinline-control-flow"></a>

### Specialized TraceRayInline control flow

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:specialize -->The [template flags in example 1](#tracerayinline-example-1) exclude non-opaque triangles and procedural primitives and end the search at the first hit. No candidate requires shader evaluation, so one call to [Proceed()](#rayquery-proceed) completes traversal. The implementation can specialize the traversal code for this combination.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:specialize --></ins>

![traceRayInlineControlFlow2](../images/raytracing/traceRayInlineControlFlow2.png)

<a id="rayquery"></a>

## RayQuery

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:query -->`RayQuery` holds the state of one [inline trace](#inline-raytracing). The current state determines which [methods](#rayquery-intrinsics) the shader can call to inspect or advance the trace.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:query --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:template -->The first [template argument](#rayquery-template-declaration) specifies compile-time [ray flags](#ray-flags). The implementation can specialize traversal for these flags. For example, `RayQuery<RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES> myRayQuery` never enumerates procedural primitives, so the shader need not handle them. [TraceRayInline()](#rayquery-tracerayinline) combines the static and dynamic ray flags using bitwise OR. The optional second argument specifies separate [RayQuery flags](#rayquery-flags) starting with Shader Model 6.9.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:template --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:T-RayQuery:3:modified:examples-link -->See [TraceRayInline examples](#tracerayinline-examples).<!-- d3d12-review-inline:end:ray-traversal:T-RayQuery:3:modified:examples-link --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:storage -->The size of `RayQuery` is implementation-specific and opaque. A shader can have any number of live queries. Each can require substantial register storage, which can limit how many shaders run in parallel.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:storage --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:assignment -->Assignment requires matching template arguments. It replaces the previous reference in the destination, so both variables refer to the same query rather than independent copies. A function receives a `RayQuery` argument by reference. See [Example 3](#tracerayinline-example-3).<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:assignment --></ins>

<a id="rayquery-availability"></a>
<a id="availability-and-implementation-responsibilities"></a>

### Availability

<ins><!-- d3d12-review-inline:begin:ray-traversal:N-query-availability:0:authored:migration-2df7154efce0b8fd-0 -->`RayQuery` and its baseline operations require Shader Model 6.5 and raytracing [Tier 1.1](devices-and-capabilities.md#raytracing-tiers). The calling shader needs neither a raytracing pipeline state object nor its pipeline stack to drive the query.<!-- d3d12-review-inline:end:ray-traversal:N-query-availability:0:authored:migration-2df7154efce0b8fd-0 --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:N-omm-availability:0:authored:migration-792ba79fb829f9a3-0 -->The nonzero `RAYQUERY_FLAGS` template argument and the OMM shader flags are available starting at Shader Model 6.9. OMM scene support is raytracing Tier 1.2. The HLSL contract requires `RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS` when `RAY_FLAG_FORCE_OMM_2_STATE` is specified in the query's static flags, and specifies a call-site check when the `TraceRayInline` ray flags argument is constant and contains this bit. Traversing OMM data requires `RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS`, whether the query's ray flags are static or dynamic.<!-- d3d12-review-inline:end:ray-traversal:N-omm-availability:0:authored:migration-792ba79fb829f9a3-0 --></ins>

<a id="shader-target-metadata"></a>

### Shader target metadata

Any statically-determined use of <ins><!-- d3d12-review-inline:begin:ray-traversal:R-omm-target-metadata:0 -->`RayFlag::ForceOMM2State` (`RAY_FLAG_FORCE_OMM_2_STATE` in HLSL)<!-- d3d12-review-inline:end:ray-traversal:R-omm-target-metadata:0 --></ins> in a ray flags
<ins><!-- d3d12-review-inline:begin:ray-traversal:R-omm-target-metadata:0:modified:dxil-operation-phrase -->parameter of a DXIL operation<!-- d3d12-review-inline:end:ray-traversal:R-omm-target-metadata:0:modified:dxil-operation-phrase --></ins> will set the
`RuntimeDataFunctionInfo::MinShaderTarget` shader model to a minimum of 6.9 for
the calling function. However, since RayFlags parameters are not required to be
an immediate constant for some of the intrinsics, dynamic usage of this flag
will not impact the shader model minimum.

<a id="omm-flags-on-implementations-without-omm-support"></a>

### OMM flags on implementations without OMM support

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-omm-driver-ignore:0 -->The `AllocateRayQuery2` DXIL op is a required part of shader model 6.9.
Drivers that do not support OMM must ignore the flags:
`RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS` and
`RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS`.
This is equivalent to a driver that does support OMM traversing a BVH built
without OMM data.<!-- d3d12-review-inline:end:ray-traversal:R-omm-driver-ignore:0 --></ins>

<a id="omm-force-two-state-provisional-condition"></a>

### Provisional conservative force-two-state condition

<!-- d3d12-review-context:begin:ray-traversal:N-omm-provisional:0:authored:migration-efe939c5283ea0f9-0 -->

> [!WARNING]
> **Authored synthesis - human review pending.**

> **Provisional conservative caller condition:** applications must not set `RAY_FLAG_FORCE_OMM_2_STATE` when the device does not support OMM capability. This condition applies only to that ray flag. It is pending confirmation of the unsupported-device contract and is not a guarantee of how a driver handles the flag on an unsupported device.

<!-- d3d12-review-context:end:ray-traversal:N-omm-provisional:0:authored:migration-efe939c5283ea0f9-0 -->

<a id="rayquery-template-declaration"></a>

### RayQuery template declaration

```hlsl
template<uint StaticRayFlags, uint RayQueryFlags = RAYQUERY_FLAG_NONE>
class RayQuery;
```

<a id="rayquery-flags"></a>

### RayQuery flags

<ins><!-- d3d12-review-inline:begin:ray-traversal:T-RayQueryFlags:0 -->The optional second template argument, `RayQueryFlags`, enables static specialization of a [RayQuery](#rayquery). It is separate from the ray flag mask that [TraceRayInline()](#rayquery-tracerayinline) computes as `StaticRayFlags | RayFlags`.<!-- d3d12-review-inline:end:ray-traversal:T-RayQueryFlags:0 --></ins>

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
| `RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS` | If this flag is specified, the rayquery object supports Opacity Micromaps. If a triangle with an OMM is encountered during traversal with this flag cleared, behavior is undefined. This flag should not be set if there are no OMMs present, since it may incur a small penalty on traversal performance overall.  This is the rayquery equivalent for [TraceRayInline()](#rayquery-tracerayinline) of what the [D3D12_RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS](state-objects.md#d3d12_raytracing_pipeline_flags) flag accomplishes for non-inline [TraceRay()](raytracing-pipelines.md#traceray). This flag is also documented in a separate [HLSL Opacity Micromaps](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0024-opacity-micromaps.md) spec. |

<a id="rayquery-intrinsics"></a>

### RayQuery intrinsics

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-query-states:0 -->An asterisk (\*) marks a method available in the indicated state. Calling unsupported methods is invalid and produces undefined results. Use the initialization, candidate and committed status tables together.<!-- d3d12-review-inline:end:ray-traversal:R-query-states:0 --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:initialize -->[TraceRayInline()](#rayquery-tracerayinline) initializes a trace without starting traversal. Calling it again at any time discards the current trace and initializes a new one. The following methods depend only on whether the object has been initialized.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:initialize --></ins>

| Method | Before `TraceRayInline()` | After `TraceRayInline()` |
| :-------------- | :-----------: | :-----------: |
| [TraceRayInline()](#rayquery-tracerayinline) | \* | \* |
| [Proceed()](#rayquery-proceed) |  | \* |
| [Abort()](#rayquery-abort) |  | \* |
| [CommittedStatus()](#rayquery-committedstatus) |  | \* |

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:candidates -->When [Proceed()](#rayquery-proceed) returns `TRUE`, the following additional methods are available for the current candidate. [CommittedStatus()](#rayquery-committedstatus) independently determines which committed hit methods are available.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:candidates --></ins>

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

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-query-states:5 -->The following methods depend on [committed status](#committed_status). This table applies from initialization, including while a candidate is available and after traversal finishes.<!-- d3d12-review-inline:end:ray-traversal:R-query-states:5 --></ins>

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

<a id="state-table-interpretation"></a>

### State table interpretation

<ins><!-- d3d12-review-inline:begin:ray-traversal:N-state-interpretation:0:authored:migration-01f46e0d998b3b37-0 -->Declaring the object does not initialize a trace: before `TraceRayInline`, only `TraceRayInline` is available. Initialization discards any prior trace and does not begin traversal. After `TraceRayInline`, the committed status table also applies before the first `Proceed`. In `COMMITTED_NOTHING`, the common ray getters are available and `CommittedRayT` returns the initialized `RayDesc::TMax`, but committed identity, object-space and triangle metadata are not available. Candidate getters require a current candidate from `Proceed`.<!-- d3d12-review-inline:end:ray-traversal:N-state-interpretation:0:authored:migration-01f46e0d998b3b37-0 --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:N-state-completion:0:authored:migration-9bd605705a323e67-0 -->`Proceed` returning `FALSE` means traversal has finished, not that it missed. Inspect `CommittedStatus` for the result. An opaque triangle can be committed internally without ever returning a triangle candidate. `Abort` forces the finished state and preserves the committed result reached so far. It is not a request to commit the current candidate. After `Proceed` has returned `FALSE` or after `Abort`, use the committed status table rather than the candidate table. A previous `TRUE` does not authorize getters for an old candidate after the query has advanced to another candidate, returned `FALSE`, been aborted or been reinitialized.<!-- d3d12-review-inline:end:ray-traversal:N-state-completion:0:authored:migration-9bd605705a323e67-0 --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:N-state-getters:0:authored:migration-63223cdccceda5a9-0 -->The candidate and committed tables in [RayQuery intrinsics](#rayquery-intrinsics) apply independently. A procedural candidate can coexist with a previously committed triangle, or vice versa.<!-- d3d12-review-inline:end:ray-traversal:N-state-getters:0:authored:migration-63223cdccceda5a9-0 --></ins>

<a id="committed_status"></a>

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
| `CANDIDATE_PROCEDURAL_PRIMITIVE` | Acceleration structure traversal has encountered a procedural primitive for the shader to evaluate.  It is up to the shader to calculate all possible intersections for this procedural primitive and commit <ins><!-- d3d12-review-inline:begin:ray-traversal:cells-20261218:0:modified:multiple -->hits<!-- d3d12-review-inline:end:ray-traversal:cells-20261218:0:modified:multiple --></ins> that it sees would be the closest so far, via [RayQuery::CommitProceduralPrimitiveHit()](#rayquery-commitproceduralprimitivehit). |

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

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-TraceRayInline:0:modified:no-other-shaders -->Initialize parameters for an inline raytrace into an acceleration structure. No other shaders are invoked.<!-- d3d12-review-inline:end:ray-traversal:B-TraceRayInline:0:modified:no-other-shaders --></ins>  Actual traversal does not begin yet.  The calling shader manages the progress of the query via <ins><!-- d3d12-review-inline:begin:ray-traversal:B-TraceRayInline:0:modified:source-5c8b2606754f5dde-0-0 -->the<!-- d3d12-review-inline:end:ray-traversal:B-TraceRayInline:0:modified:source-5c8b2606754f5dde-0-0 --></ins> [RayQuery](#rayquery) object.

See [Inline raytracing](#inline-raytracing) and [TraceRayInline() control flow](#tracerayinline-control-flow).  <ins><!-- d3d12-review-inline:begin:ray-traversal:B-TraceRayInline:1:modified:examples-link -->See [TraceRayInline examples](#tracerayinline-examples).<!-- d3d12-review-inline:end:ray-traversal:B-TraceRayInline:1:modified:examples-link --></ins>

#### Parameters

<!-- d3d12-review-context:begin:ray-traversal:B-TraceRayInline:2:modified:migration-244ca6d4d4264f8c-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

`AccelerationStructure`

Top-level acceleration structure to use. Specifying a NULL acceleration structure forces a miss. See [null acceleration structure bindings](binding.md#acceleration-structure-srvs).

`RayFlags`

The system combines these [ray flags](#ray-flags) with the static ray flags of the [RayQuery](#rayquery) using bitwise OR. The combination must be valid. Only defined flags are propagated to [RayQuery::RayFlags()](#rayquery-rayflags). Unknown flags result in undefined behavior.

`InstanceInclusionMask`

Only the low 8 bits participate in [instance masking](#instance-masking). Traversal ignores an instance if `(InstanceInclusionMask & InstanceMask & 0xff) == 0`.

[`Ray`](#ray-description-structure)

Ray to be traced. See [Ray extents](#ray-extents).

<!-- d3d12-review-context:end:ray-traversal:B-TraceRayInline:2:modified:migration-244ca6d4d4264f8c-0 -->

<a id="rayquery-proceed"></a>

### RayQuery::Proceed

#### Declaration

```hlsl
bool RayQuery::Proceed();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:proceed -->[TraceRayInline()](#rayquery-tracerayinline) initializes the query. `Proceed()` searches the acceleration structure for hit candidates.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:proceed --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:proceed-evaluation -->The system processes opaque triangles automatically. For non-opaque triangles and procedural primitives, `Proceed()` returns control to the shader to evaluate the candidate.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:proceed-evaluation --></ins>

#### Return values

<!-- d3d12-review-context:begin:ray-traversal:B-Proceed:2:modified:migration-ee9436e41411f844-0 -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

`TRUE` means a hit candidate requires shader evaluation. [RayQuery::CandidateType()](#rayquery-candidatetype) identifies the candidate type.

`FALSE` means the search for hit candidates is finished. Further calls return `FALSE` and do nothing until the shader calls [RayQuery::TraceRayInline()](#rayquery-tracerayinline) again.

The shader normally calls `Proceed()` repeatedly until it returns `FALSE`, but it can stop the search early.

<!-- d3d12-review-context:end:ray-traversal:B-Proceed:2:modified:migration-ee9436e41411f844-0 -->

<a id="rayquery-abort"></a>

### RayQuery::Abort

#### Declaration

```hlsl
void RayQuery::Abort();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:abort -->`Abort()` puts the query in the finished state and preserves the committed result so far. Subsequent calls to [Proceed()](#rayquery-proceed) return `FALSE` until the query is reinitialized.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:abort --></ins>

`RayQuery::Abort()` can be called any time after [RayQuery::TraceRayInline()](#rayquery-tracerayinline) has been called.

<!-- d3d12-review-context:begin:ray-traversal:editorial-20261218:0:modified:abort-loop -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

> Code nested inside a traversal loop can call `Abort()` to end the loop at its next `Proceed()` test. The shader can also leave the loop directly. In either case it can inspect [CommittedStatus()](#rayquery-committedstatus) to decide how to shade the result.

<!-- d3d12-review-context:end:ray-traversal:editorial-20261218:0:modified:abort-loop -->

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

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CandidateType:1 -->See [CANDIDATE_TYPE](#candidate_type).<!-- d3d12-review-inline:end:ray-traversal:B-CandidateType:1 --></ins>

<a id="rayquery-candidateproceduralprimitivenonopaque"></a>

### RayQuery::CandidateProceduralPrimitiveNonOpaque

#### Declaration

```hlsl
bool RayQuery::CandidateProceduralPrimitiveNonOpaque();
```

#### Return values

<!-- d3d12-review-context:begin:ray-traversal:editorial-20261218:0:modified:candidate-opacity -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

For a [procedural candidate](#candidate_type), the method returns `TRUE` if the acceleration structure and [ray flags](#ray-flags) classify the primitive as non-opaque and `FALSE` otherwise.

Traversal uses this classification for opaque or non-opaque culling when requested. For a candidate that survives culling, the shader can use the classification or determine opacity independently without calling this method.

<!-- d3d12-review-context:end:ray-traversal:editorial-20261218:0:modified:candidate-opacity -->

<a id="rayquery-commitnonopaquetrianglehit"></a>

### RayQuery::CommitNonOpaqueTriangleHit

#### Declaration

```hlsl
void RayQuery::CommitNonOpaqueTriangleHit();
```

#### Behavior

When [RayQuery::CandidateType()](#rayquery-candidatetype) has returned `CANDIDATE_NON_OPAQUE_TRIANGLE` and the shader determines this hit location is actually opaque, it needs to call `RayQuery::CommitNonOpaqueTriangleHit()`.  `RayQuery::CommitNonOpaqueTriangleHit()` can be called multiple times per non opaque triangle candidate - after the first call, subsequent calls simply have no effect for the current candidate.

The system will have already determined this candidate hit T would <ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommitNonOpaqueTriangleHit:1:modified:source-f65e0520f9d2bc5d-0-0 -->be <!-- d3d12-review-inline:end:ray-traversal:B-CommitNonOpaqueTriangleHit:1:modified:source-f65e0520f9d2bc5d-0-0 --></ins>\> the ray's TMin and \< TMax ([RayQuery::CommittedRayT()](#rayquery-committedrayt)), so the shader need not manually verify these conditions.

Once committed, the system remembers hit properties like barycentrics, front/back facing of the hit, acceleration structure node information like PrimitiveIndex.  As long as this remains the closest hit, [RayQuery::CommittedTriangleBarycentrics()](#rayquery-committedtrianglebarycentrics) etc. will return the properties for this hit.

<a id="rayquery-commitproceduralprimitivehit"></a>

### RayQuery::CommitProceduralPrimitiveHit

#### Declaration

```hlsl
void RayQuery::CommitProceduralPrimitiveHit(float tHit);
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:procedural -->For a [procedural candidate](#candidate_type), the shader is responsible for finding all intersections and can accumulate transparency itself. It must verify that each hit it commits lies within the current [ray extents](#ray-extents).<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:procedural --></ins>

The shader must manually store (e.g. in local variables) any hit information that it might want later.  The exception is data that the system tracks, such as the t value, or acceleration structure node information such as InstanceIndex, which can be retrieved via methods like [RayQuery::CommittedInstanceIndex()](#rayquery-committedinstanceindex) for whatever the current closest <ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommitProceduralPrimitiveHit:1:modified:source-57c21932111b9b57-0-0 -->committed<!-- d3d12-review-inline:end:ray-traversal:B-CommitProceduralPrimitiveHit:1:modified:source-57c21932111b9b57-0-0 --></ins> hit is.

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:multi -->The shader can commit multiple hits for a single candidate or determine the closest hit in range and commit only that hit.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:multi --></ins>

#### Parameters

`tHit`

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:thit -->The ray parameter of the closest intersection found so far. On each call, the shader must ensure `TMin <= tHit <= TMax`, where [CommittedRayT()](#rayquery-committedrayt) gives the current `TMax` after any previous commits.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:thit --></ins>

<a id="rayquery-committedstatus"></a>

### RayQuery::CommittedStatus

#### Declaration

```hlsl
COMMITTED_STATUS RayQuery::CommittedStatus();
```

#### Behavior

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:committed -->The shader can call `CommittedStatus()` at any time after [TraceRayInline()](#rayquery-tracerayinline) to identify the closest hit committed so far, if any.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:committed --></ins>

#### Return values

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommittedStatus:2 -->See [COMMITTED_STATUS](#committed_status).<!-- d3d12-review-inline:end:ray-traversal:B-CommittedStatus:2 --></ins>

<a id="rayquery-rayflags"></a>

### RayQuery::RayFlags

#### Declaration

```hlsl
uint RayQuery::RayFlags();
```

#### Return values

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:flags-result -->The current [ray flags](#ray-flags), formed by combining the static ray flags and the dynamic ray flags with bitwise OR.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:flags-result --></ins>

This can be useful if, for instance, during handling of a procedural primitive <ins><!-- d3d12-review-inline:begin:ray-traversal:B-RayFlags:1:modified:source-a31511f142c5d2f1-0-0 -->candidate an<!-- d3d12-review-inline:end:ray-traversal:B-RayFlags:1:modified:source-a31511f142c5d2f1-0-0 --></ins> app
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

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:distance-71 -->The parametric starting point of the ray.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:distance-71 --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-RayTMin:1 -->RayTMin defines the starting point of the ray according to the following
formula: `Origin + (Direction * RayTMin)`. `Origin` and `Direction` may be in
either world or object space, which results in either a world or an
object space starting point.<!-- d3d12-review-inline:end:ray-traversal:B-RayTMin:1 --></ins>

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:tmin -->`RayTMin` is set by [RayQuery::TraceRayInline()](#rayquery-tracerayinline) and remains constant for the lifetime of the ray.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:tmin --></ins>

<a id="rayquery-candidatetrianglerayt"></a>

### RayQuery::CandidateTriangleRayT

#### Declaration

```hlsl
float RayQuery::CandidateTriangleRayT();
```

#### Return values

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:distance-110 -->The ray parameter at the candidate triangle intersection.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:distance-110 --></ins>

`CandidateTriangleRayT()` defines the candidate point for non-opaque triangles along the ray according to the
following formula: `Origin + (Direction * CandidateTriangleRayT)`. `Origin` and
`Direction` may be in either world or object space, which results in
either a world or an object space ending point.

<a id="rayquery-committedrayt"></a>

### RayQuery::CommittedRayT

#### Declaration

```hlsl
float RayQuery::CommittedRayT();
```

#### Return values

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:distance-100 -->The current `TMax`, which is the ray parameter of the closest committed hit if one exists.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:distance-100 --></ins>

`CommittedRayT()` defines the current TMax point along the ray according to the
following formula: `Origin + (Direction * CommittedRayT)`. `Origin` and
`Direction` may be in either world or object space, which results in
either a world or an object space ending point.

`CommittedRayT()` is initialized by the [RayQuery::TraceRayInline()](#rayquery-tracerayinline) call to
`RayDesc::TMax`, and updated during the trace query as new intersections are <ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommittedRayT:2:modified:source-6c3756b45ecbeb82-0-0 -->committed<!-- d3d12-review-inline:end:ray-traversal:B-CommittedRayT:2:modified:source-6c3756b45ecbeb82-0-0 --></ins>.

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

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:instance-data -->Inline traversal does not use this value for [shader table indexing](raytracing-pipelines.md#addressing-calculations-within-shader-tables). A shader can use it as application data or as an index into its own data structures, including when the same acceleration structure is used with `TraceRay()`.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:instance-data --></ins>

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

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CandidatePrimitiveIndex:1 -->For triangle geometry (`D3D12_RAYTRACING_GEOMETRY_TYPE_TRIANGLES` or `D3D12_RAYTRACING_GEOMETRY_TYPE_OMM_TRIANGLES`), this is the triangle
index within the geometry object.<!-- d3d12-review-inline:end:ray-traversal:B-CandidatePrimitiveIndex:1 --></ins>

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
transposed. Use whichever is convenient.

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
transposed. Use whichever is convenient.

<a id="rayquery-candidateworldtoobject3x4"></a>

### RayQuery::CandidateWorldToObject3x4

#### Declaration

```hlsl
float3x4 RayQuery::CandidateWorldToObject3x4();
```

#### Return values

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CandidateWorldToObject3x4:0 -->Matrix for transforming from world-space to object-space. Object-space
refers to the space of the current bottom-level acceleration structure for the current hit candidate.<!-- d3d12-review-inline:end:ray-traversal:B-CandidateWorldToObject3x4:0 --></ins>

The only difference between this and `CandidateWorldToObject4x3()` is that the matrix is
transposed. Use whichever is convenient.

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
transposed. Use whichever is convenient.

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

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:instance-committed -->As with [CandidateInstanceContributionToHitGroupIndex()](#rayquery-candidateinstancecontributiontohitgroupindex), inline traversal leaves the use of this value to the shader.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:instance-committed --></ins>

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

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommittedPrimitiveIndex:1 -->For triangle geometry (`D3D12_RAYTRACING_GEOMETRY_TYPE_TRIANGLES` or `D3D12_RAYTRACING_GEOMETRY_TYPE_OMM_TRIANGLES`), this is the triangle
index within the geometry object.<!-- d3d12-review-inline:end:ray-traversal:B-CommittedPrimitiveIndex:1 --></ins>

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
transposed. Use whichever is convenient.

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
transposed. Use whichever is convenient.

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
transposed. Use whichever is convenient.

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
transposed. Use whichever is convenient.

<a id="rayquery-candidatetrianglebarycentrics"></a>

### RayQuery::CandidateTriangleBarycentrics

#### Declaration

```hlsl
float2 RayQuery::CandidateTriangleBarycentrics();
```

#### Behavior

Applicable for the current hit candidate, if [RayQuery::CandidateType()](#rayquery-candidatetype) returns `CANDIDATE_NON_OPAQUE_TRIANGLE`.  Returns hit location barycentric coordinates.

#### Return values

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CandidateTriangleBarycentrics:2 -->The `x` and `y` components give the weights of the second and third vertices, respectively. See [Triangle intersection attributes](#triangle-intersection-attributes) for the interpolation formula.<!-- d3d12-review-inline:end:ray-traversal:B-CandidateTriangleBarycentrics:2 --></ins>

<a id="rayquery-candidatetrianglefrontface"></a>

### RayQuery::CandidateTriangleFrontFace

#### Declaration

```hlsl
bool RayQuery::CandidateTriangleFrontFace();
```

#### Behavior

Applicable for the current hit candidate, if [RayQuery::CandidateType()](#rayquery-candidatetype) returns `CANDIDATE_NON_OPAQUE_TRIANGLE`.  Reveals whether the hit triangle is front <ins><!-- d3d12-review-inline:begin:ray-traversal:B-CandidateTriangleFrontFace:0:modified:source-5a00ad8be025c8c9-0-0 -->or<!-- d3d12-review-inline:end:ray-traversal:B-CandidateTriangleFrontFace:0:modified:source-5a00ad8be025c8c9-0-0 --></ins> back facing.

#### Return values

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CandidateTriangleFrontFace:2 -->`TRUE` means front face, `FALSE` means back face. See [instance facing flags](#instance-flag-traversal-behavior).<!-- d3d12-review-inline:end:ray-traversal:B-CandidateTriangleFrontFace:2 --></ins>

<a id="rayquery-committedtrianglebarycentrics"></a>

### RayQuery::CommittedTriangleBarycentrics

#### Declaration

```hlsl
float2 RayQuery::CommittedTriangleBarycentrics();
```

#### Behavior

Applicable for the closest committed hit so far, if that hit is a triangle (which can be determined from [RayQuery::CommittedStatus()](#rayquery-committedstatus)<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommittedTriangleBarycentrics:0:modified:source-7c7f57929c5a9cc2-0-0 -->)<!-- d3d12-review-inline:end:ray-traversal:B-CommittedTriangleBarycentrics:0:modified:source-7c7f57929c5a9cc2-0-0 --></ins>. Returns hit location barycentric coordinates.

#### Return values

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommittedTriangleBarycentrics:2 -->The `x` and `y` components give the weights of the second and third vertices, respectively. See [Triangle intersection attributes](#triangle-intersection-attributes) for the interpolation formula.<!-- d3d12-review-inline:end:ray-traversal:B-CommittedTriangleBarycentrics:2 --></ins>

<a id="rayquery-committedtrianglefrontface"></a>

### RayQuery::CommittedTriangleFrontFace

#### Declaration

```hlsl
bool RayQuery::CommittedTriangleFrontFace();
```

#### Behavior

Applicable for the closest committed hit so far, if that hit is a triangle (which can be determined from [RayQuery::CommittedStatus()](#rayquery-committedstatus)<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommittedTriangleFrontFace:0:modified:source-89dcd987302cd182-0-0 -->)<!-- d3d12-review-inline:end:ray-traversal:B-CommittedTriangleFrontFace:0:modified:source-89dcd987302cd182-0-0 --></ins>. Reveals whether the hit triangle is front <ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommittedTriangleFrontFace:0:modified:source-89dcd987302cd182-0-1 -->or<!-- d3d12-review-inline:end:ray-traversal:B-CommittedTriangleFrontFace:0:modified:source-89dcd987302cd182-0-1 --></ins> back facing.

#### Return values

<ins><!-- d3d12-review-inline:begin:ray-traversal:B-CommittedTriangleFrontFace:2 -->`TRUE` means front face, `FALSE` means back face. See [instance facing flags](#instance-flag-traversal-behavior).<!-- d3d12-review-inline:end:ray-traversal:B-CommittedTriangleFrontFace:2 --></ins>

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

### TraceRayInline example 2

More general case, handling all the possible states.

<ins><!-- d3d12-review-inline:begin:ray-traversal:R-query-examples:9:modified:migration-321dd639bcb55b58-0 -->This diagram illustrates<!-- d3d12-review-inline:end:ray-traversal:R-query-examples:9:modified:migration-321dd639bcb55b58-0 --></ins> the full control flow to support this type of scenario: [TraceRayInline control flow](#tracerayinline-control-flow).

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

<a id="stored-results"></a>

## Stored hit, miss and no-operation results

<ins><!-- d3d12-review-inline:begin:ray-traversal:editorial-20261218:0:modified:stored -->[Shader Execution Reordering](raytracing-pipelines.md#shader-execution-reordering) uses `dx::HitObject` to store a traversal result for later shading.<!-- d3d12-review-inline:end:ray-traversal:editorial-20261218:0:modified:stored --></ins>

The `HitObject` type encapsulates information about a hit or a miss. It is constructed using [HitObject::TraceRay](raytracing-pipelines.md#hitobject-traceray), [HitObject::FromRayQuery](raytracing-pipelines.md#hitobject-fromrayquery), [HitObject::MakeMiss](raytracing-pipelines.md#hitobject-makemiss), or [HitObject::MakeNop](raytracing-pipelines.md#hitobject-makenop). It can be used to invoke closesthit or miss shading using [HitObject::Invoke](raytracing-pipelines.md#hitobject-invoke), and to reorder threads for shading coherence with [MaybeReorderThread](raytracing-pipelines.md#maybereorderthread).

The `HitObject` has value semantics, so modifying one `HitObject` will not impact any other `HitObject` in the shader. A shader can have any number of active `HitObject`s at a time. Each `HitObject` will take up some hardware resources to hold information related to the hit or miss, including ray, intersection attributes and information about the shader to invoke. The size of a `HitObject` is unspecified, and thus considered intangible. As a consequence, `HitObject` cannot be stored in memory buffers, in groupshared memory, in ray payloads, or in intersection attributes. `HitObject` supports assignment (by-value copy) and can be passed as arguments to and returned from local inlined functions.

A `HitObject` is default-initialized to encode a NOP-HitObject (see [HitObject::MakeNop](raytracing-pipelines.md#hitobject-makenop)). A NOP-HitObject can be used with [HitObject::Invoke](raytracing-pipelines.md#hitobject-invoke) and [MaybeReorderThread](raytracing-pipelines.md#maybereorderthread) but does not call shaders or provide additional information for reordering. Most accessors will return zero-initialized values for a NOP-HitObject.

The `HitObject` type and related functions are available only in the following shader stages: raygeneration, closesthit, miss (the shader stages that may call [TraceRay](raytracing-pipelines.md#traceray)).

<ins><!-- d3d12-review-inline:begin:ray-traversal:N-stored-boundary:0:authored:migration-b0fd42f9430b8391-0 -->A completed query with `COMMITTED_NOTHING` is a miss result for the inline caller. This is distinct from a no-operation stored object. In particular, [`HitObject::FromRayQuery`](raytracing-pipelines.md#hitobject-fromrayquery) returns a NOP object when no hit has been committed, not a stored miss. These types and operations are available with Shader Model 6.9.<!-- d3d12-review-inline:end:ray-traversal:N-stored-boundary:0:authored:migration-b0fd42f9430b8391-0 --></ins>
