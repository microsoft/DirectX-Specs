<a id="raytracing-shader-pipelines-shader-tables-and-execution-reordering"></a>

# Raytracing shader pipelines, shader tables and execution reordering

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:5:modified:prose -->[DispatchRays](#id3d12graphicscommandlist4dispatchrays) launches a grid of ray generation shader threads. Each thread can trace rays through a scene. The application supplies [shader tables](#shader-tables) that select the shaders to run for hits and misses. The driver schedules the shaders and manages their [stack storage](#pipeline-stack).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:5:modified:prose --></ins>

<a id="initiating-raytracing"></a>

## Initiating raytracing

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:11:modified:prose -->The application must set a raytracing pipeline state on the command list with [SetPipelineState1](state-objects.md#id3d12graphicscommandlist4setpipelinestate1) before calling [DispatchRays](#id3d12graphicscommandlist4dispatchrays).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:11:modified:prose --></ins>

[Tier 1.1](devices-and-capabilities.md#raytracing-tiers) implementations also support GPU initiated DispatchRays() via [ExecuteIndirect()](indirect-execution.md#id3d12graphicscommandlistexecuteindirect).

[Tier 1.1](devices-and-capabilities.md#raytracing-tiers) implementations also support a variant of raytracing that can be invoked from any shader stage (including compute and graphics shaders), but does not involve any other shaders - instead processing happens logically inline with the calling shader.  See [Inline raytracing](ray-traversal.md#inline-raytracing).

<a id="ray-generation-shaders"></a>

## Ray generation shaders

Each invocation (thread) of a ray generation shader knows its location
in the overall grid, can generate arbitrary rays via TraceRay(), and
operates independently of other invocations. So there is no defined
order of execution of threads with respect to each
other.

See [Ray generation shader](#ray-generation-shader).

<a id="raytracing-output"></a>

## Raytracing output

In raytracing, shaders output results, such as color samples for an
image, manually through UAVs.

<a id="hit-groups"></a>

## Hit groups

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:177:modified:prose -->A hit group can contain at most one intersection shader, one any hit shader and one closest hit shader.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:177:modified:prose --></ins>
Individual geometries in a given instance each refer to a hit group to provide
their shader code. The point of the grouping is to allow implementations
to be able to compile and execute the group efficiently as rays interact
with geometry.

Ray generation shaders and miss shaders aren't part of hit groups
because they aren't involved directly with geometry.

If a hit group contains an intersection shader, it can only be used with
procedural primitive geometry. If a hit group does not contain an
intersection shader, it can only be used with triangle geometry.

A hit group with no shaders at all is also possible, by simply using
NULL as its [shader identifier](#shader-identifier). <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:empty -->Intersections that survive culling and opacity testing follow the [opaque path](#traceray-control-flow).<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:empty --></ins>

> An empty hit group can be useful, for example, if the app doesn't want to do anything for hits and only cares about the [miss shader](#miss-shaders) running when nothing has been hit.

<a id="ray-geometry-interaction-diagram"></a>

## Ray-geometry interaction

![rayGeometryIntersection](../images/raytracing/rayGeometryInteraction.png)

<a id="built-in-ray-triangle-intersection---triangle-mesh-geometry"></a>

### Built-in ray-triangle intersection - triangle mesh geometry

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:architecture:0:modified:triangles -->For the barycentrics passed to any hit and closest hit shaders, see [Triangle intersection attributes](ray-traversal.md#triangle-intersection-attributes).<!-- d3d12-review-inline:end:raytracing-pipelines:architecture:0:modified:triangles --></ins>

<a id="intersection-shaders---procedural-primitive-geometry"></a>

### Intersection shaders - procedural primitive geometry

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:architecture:1:modified:procedural -->When a ray hits the [bounding box of a procedural primitive](ray-traversal.md#triangle-and-procedural-intersections), the [intersection shader](#intersection-shader) evaluates intersections with its surface.<!-- d3d12-review-inline:end:raytracing-pipelines:architecture:1:modified:procedural --></ins>

<a id="minor-intersection-shader-details"></a>

#### Repeated intersection shader invocations

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:82:modified:prose -->An implementation may invoke the intersection shader more than once for the same ray and procedural primitive. Applications must account for repeated side effects such as UAV writes. Results can vary across implementations if successive invocations find different intersections.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:82:modified:prose --></ins>

Regardless if multiple invocations of intersection shaders occur for a
given ray, the implementation must always honor the app's choice of
[flags](ray-traversal.md#geometry-flag-traversal-behavior) on the geometry, which may include
`D3D12_RAYTRACING_GEOMETRY_FLAG_NO_DUPLICATE_ANYHIT_INVOCATION`.
With this flag, the [any hit shader](#any-hit-shaders)
must only execute once for a given intersection on a given ray.

<a id="any-hit-shaders"></a>

## Any hit shaders

A unique shader can be defined to run whenever a ray intersects a
geometry instance within the current [ray extents](ray-traversal.md#ray-extents),
regardless of position along the ray relative to other intersections.
This is an any hit shader.

Any hit shaders can read intersection attributes, modify ray payload,
indicate a hit should be ignored ([IgnoreHit()](#ignorehit)), accept
<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:return -->the hit by returning normally<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:return --></ins> or accept the hit and tell
the system to stop searching for more intersections
([AcceptHitAndEndSearch()](#accepthitandendsearch)).

There is no defined order of execution of any hit shaders for the
intersections along a ray path. If an any hit shader accepts a hit, its
T value becomes the new TMax. So depending on the order that
intersections are found all else being equal, different numbers of any
hit shader invocations would occur.

The system cannot execute multiple any hit shaders for a given ray at the
same time - as such, any hit shaders can freely modify their
[ray payload](#ray-payload-structure) without worrying about conflicting
with other shaders.

Any hit shaders are useful, for instance, when geometry has
transparency. A particular case is transparency in shadow determination,
where if the any hit shader finds that the current hit location is
opaque it can tell the system to take this hit but stop searching for
more intersections (just looking for anything in a ray's path). In
many cases though, any hit shaders are not needed, yielding some
<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:survival -->execution efficiency. If an intersection within the current ray interval survives culling and opacity testing and there is no any hit shader, the implementation accepts the intersection and reduces TMax to T.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:survival --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:anyhit -->Any hit shaders cannot call [TraceRay()](#traceray).<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:anyhit --></ins>

See [Any hit shader](#any-hit-shader).

<a id="closest-hit-shaders"></a>

## Closest hit shaders

A unique shader can be defined to run for each geometry in an instance
if it produced the closest accepted intersection within the [ray extents](ray-traversal.md#ray-extents). This is a closest hit shader.

Closest hit shaders can read intersection attributes, modify ray
payload, and generate additional rays.

> A typical use of a closest hit shader would be to evaluate the color of a surface and either contribute to the ray payload or store data to memory (via UAV).

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:155:modified:prose -->All any hit shader invocations for a ray precede its closest hit shader invocation, if any.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:155:modified:prose --></ins>

See [Closest hit shader](#closest-hit-shader).

<a id="miss-shaders"></a>

## Miss shaders

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:166:modified:prose -->A ray can invoke a miss shader if it has no accepted intersection. A miss shader can modify the ray payload and generate additional rays. It has no intersection attributes.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:166:modified:prose --></ins>

See [Miss shader](#miss-shader).

<a id="traceray-control-flow"></a>

## TraceRay control flow

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:flow -->The diagram shows [TraceRay()](#traceray) without opacity micromaps. For the pipeline opt-in and control flow with micromaps, see [Opacity micromaps and TraceRay](ray-traversal.md#opacity-micromaps-and-traceray).<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:flow --></ins>

![traceRayControlFlow](../images/raytracing/traceRayControlFlow.png)

\[1\] This stage searches acceleration structures to enumerate
primitives that may intersect the ray, conservatively: If a primitive is
intersected by the ray and is within the current [ray extents](ray-traversal.md#ray-extents), it is guaranteed to be enumerated eventually. If a primitive
is not intersected by the ray or is outside the current [ray extents](ray-traversal.md#ray-extents), it may or may not be enumerated. Note that TMax is updated
when a hit is committed <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-traceray-control-flow:2:modified:migration-253a6a2832e01800-0 -->(internal traversal state, observable to shaders as specified by [RayTCurrent()](#raytcurrent), not a write-back to the input RayDesc)<!-- d3d12-review-inline:end:raytracing-pipelines:R-traceray-control-flow:2:modified:migration-253a6a2832e01800-0 --></ins>.

\[2\] If the intersection shader is running and calls
[ReportHit()](#reporthit), the subsequent logic handles the intersection
<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:resume -->and returns to the intersection shader via \[5\] unless the search ends at \[4\].<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:resume --></ins>

\[3\] Opaqueness is determined by examining the geometry and instance
flags of the intersection as well as the [ray flags](ray-traversal.md#ray-flags).
<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:opaque -->If there is no any hit shader, a surviving intersection follows the opaque path at this step.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:opaque --></ins>

\[4\] The search for hits is ended at this point if either the
`RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH` [ray flag](ray-traversal.md#ray-flags)
is set, or if the any hit shader called
[AcceptHitAndEndSearch()](#accepthitandendsearch), which aborts the
execution of the any hit shader at the
[AcceptHitAndEndSearch()](#accepthitandendsearch)
call site. Since at least this hit was committed, whichever hit is
closest so far has the closest hit shader run on it, if present (and not
disabled via `RAY_FLAG_SKIP_CLOSEST_HIT_SHADER`).

\[5\] If the primitive that was intersected was not a triangle, an
intersection shader is still active and resumes execution, given it may
contain more calls to [ReportHit()](#reporthit).

<a id="callable-shaders"></a>

## Callable shaders

A given callable shader is called (via [CallShader()](#callshader) in
HLSL) by indexing into the shader table to pick which callable shader to
call from <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-callable-shaders:2:modified:source-80f2d730fbdac740-0-0 -->raygeneration, closesthit, miss or callable<!-- d3d12-review-inline:end:raytracing-pipelines:R-callable-shaders:2:modified:source-80f2d730fbdac740-0-0 --></ins> shaders. A shader invocation making a
call just produces one invocation of a callable shader, like a
subroutine call with arbitrary in/out parameters.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:241:modified:prose -->The application supplies the GPU virtual address of the callable [shader table](#shader-tables) in `CallableShaderTable` of the [D3D12_DISPATCH_RAYS_DESC](#d3d12_dispatch_rays_desc) passed to [DispatchRays](#id3d12graphicscommandlist4dispatchrays). It retrieves the shader identifiers for the table from [state objects](state-objects.md#object-model) with [GetShaderIdentifier](state-objects.md#id3d12stateobjectpropertiesgetshaderidentifier).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:241:modified:prose --></ins>

Callable shaders are
separately compiled from other shaders, so compilers can't make any
assumptions about caller/callee other than the agreed on function
signature. The implementation chooses how to make use of a stack of user
defined maximum size to store parameters (that it didn't decide to pass
via registers) and/or live state -- see [Pipeline stack](#pipeline-stack).

Callable shaders are meant to assist with pathological shader
permutations or shader networks, at the potential expense of some
execution efficiency.

Implementations are expected to schedule callable shaders for execution
separately from the calling shader, as opposed to the code being
optimally inlined with the caller. This is similar to the way tracing
rays causes other shaders to run. So using this feature to execute a
tiny program may not be worth the minimum overhead of scheduling the
shader to run.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:268:modified:prose -->Applications must not expect callable shader invocation to be substantially faster than invoking a miss shader, apart from the cost of processing the ray.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:268:modified:prose --></ins>

See [Callable shader](#callable-shader).

<a id="hlsl-types-and-shader-stages"></a>

## HLSL data structures

<a id="intersection-attributes-structure"></a>

### Intersection attributes structure

Intersection attributes come from one of two sources:

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-intersection-attributes-structure:1:modified:migration-8c0e7199ec328830-0 -->**(1)** For fixed-function triangle intersections, any-hit and closest-hit shaders must use [`BuiltInTriangleIntersectionAttributes`](ray-traversal.md#triangle-intersection-attributes).<!-- d3d12-review-inline:end:raytracing-pipelines:R-intersection-attributes-structure:1:modified:migration-8c0e7199ec328830-0 --></ins>

**(2)** Intersection with axis-aligned bounding boxes for procedural
  primitives in the raytracing acceleration structure triggers an
  intersection shader. That shader provides a user-defined
  intersection attribute structure to the [ReportHit()](#reporthit)
  call. The any hit and closest hit shaders bound in the same hit
  group with this intersection shader must use the same structure for
  hit attributes, even if the attributes are not referenced. The
  maximum attribute structure size is 32 bytes
  ([D3D12_RAYTRACING_MAX_ATTRIBUTE_SIZE_IN_BYTES](#constants)).

<a id="ray-payload-structure"></a>

### Ray payload structure

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:W-payload-scope:0:modified:ordinary-traceray -->For ordinary `TraceRay`, this is a user-defined structure that is provided as an inout argument<!-- d3d12-review-inline:end:raytracing-pipelines:W-payload-scope:0:modified:ordinary-traceray --></ins>
in the [TraceRay()](#traceray) call, and as an inout parameter in the
shader types that may access the ray payload ([any hit](#any-hit-shaders),
[closest hit](#closest-hit-shaders), and [miss shaders](#miss-shaders)). Any shaders that access the ray payload must
use the same structure as the one provided at the originating
[TraceRay()](#traceray) call. Even if one of these shaders doesn't
reference the ray payload at all, it still must specify the matching
payload as the originating [TraceRay()](#traceray) call.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:W-payload-scope:1:authored:split-traversal -->For separate `HitObject::TraceRay` and `HitObject::Invoke` calls, payload compatibility applies to the shaders invoked by each call. The two calls may use different payload types, as specified in [HitObject Invoke](#hitobject-invoke).<!-- d3d12-review-inline:end:raytracing-pipelines:W-payload-scope:1:authored:split-traversal --></ins>

See [payload access qualifiers](#payload-access-qualifiers).

<a id="call-parameter-structure"></a>

### Call parameter structure

This is a user-defined structure provided as an inout argument in the
[CallShader()](#callshader) call, and as an inout parameter for the
[Callable shader](#callable-shaders). The structure type used in the
callable shader must match the structure provided to the corresponding
[CallShader()](#callshader) call.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:992:modified:prose -->[`MaxPayloadSizeInBytes`](state-objects.md#d3d12_raytracing_shader_config) counts each scalar as four bytes but excludes callable shader parameters. Callable parameters and live shader state contribute to the [pipeline stack](#pipeline-stack).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:992:modified:prose --></ins>

<a id="shaders"></a>

## Shaders

These shaders are functions compiled into a library (<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:profile -->target `lib_6_3` or later<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:profile --></ins>),
and identified by an attribute \[shader("*shadertype*")\] on the shader
function.

See [Intrinsics](#intrinsics) and [System value intrinsics](#system-value-intrinsics)
to see what is allowed for each shader type.

Certain features supported in graphics or compute shader types are not
supported in raytracing shader types. See
[Shader limitations resulting from independence](#shader-limitations-resulting-from-independence).

### DXIL logical interface

<!-- d3d12-review-alert:begin:raytracing-pipelines:interfaces:0:authored:ray -->

> [!WARNING]
> **Authored synthesis - human review pending.**
>
> | Interface | Representation | Access |
> | --- | --- | --- |
> | Ray generation dispatch | Three-dimensional index and dispatch dimensions | [`DispatchRaysIndex`](dxil.md#dispatchraysindex), [`DispatchRaysDimensions`](dxil.md#dispatchraysdimensions) |
> | Ray payload | Payload argument to any hit, closest hit and miss shaders | [`TraceRay`](dxil.md#traceray) combines traversal and shader invocation. With a hit object, [`HitObject_TraceRay`](dxil.md#hitobject_traceray) and [`HitObject_Invoke`](dxil.md#hitobject_invoke) take separate payload arguments. |
> | Intersection attributes | Attribute argument to any hit and closest hit shaders | Triangle traversal supplies barycentrics. A procedural intersection shader supplies attributes to [`ReportHit`](dxil.md#reporthit). |
> | Hit acceptance | Any hit shader control flow | Return to accept the hit, [`IgnoreHit`](dxil.md#ignorehit) to reject it, or [`AcceptHitAndEndSearch`](dxil.md#accepthitandendsearch) to accept it and terminate the search. |
> | Callable shader data | Argument to the callable shader | The caller supplies the data to [`CallShader`](dxil.md#callshader). |

<!-- d3d12-review-alert:end:raytracing-pipelines:interfaces:0:authored:ray -->

<a id="ray-generation-shader"></a>

### Ray generation shader

shader type: `raygeneration`

See [Ray generation shaders](#ray-generation-shaders).

Ray generation shaders call [TraceRay()](#traceray) to generate rays <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:inline -->or use [inline raytracing](ray-traversal.md#inline-raytracing) on [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) or higher<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:inline --></ins>.
The initial user-defined ray payload for each ray is provided to the
[TraceRay()](#traceray) call site. [CallShader()](#callshader) may also
be used in ray generation shaders to invoke [callable shaders](#callable-shaders).

Rough Example:

```hlsl
struct SceneConstantStructure { ... };

ConstantBuffer<SceneConstantStructure> SceneConstants;
RaytracingAccelerationStructure MyAccelerationStructure : register(t3);
struct MyPayload { ... };

[shader("raygeneration")]
void raygen_main()
{
    RayDesc myRay = {
        SceneConstants.CameraOrigin,
        SceneConstants.TMin,
        computeRayDirection(SceneConstants.LensParams, DispatchRaysIndex(),
        DispatchRaysDimensions()),
        SceneConstants.TMax
        };

    MyPayload payload = { ... }; // init payload

    TraceRay(
        MyAccelerationStructure,
        SceneConstants.RayFlags,
        SceneConstants.InstanceInclusionMask,
        SceneConstants.RayContributionToHitGroupIndex,
        SceneConstants.MultiplierForGeometryContributionToHitGroupIndex,
        SceneConstants.MissShaderIndex,
        myRay,
        payload);

    WriteFinalPixel(DispatchRaysIndex(), payload);
}
```

<a id="intersection-shader"></a>

### Intersection shader

shader type: `intersection`

See [Intersection shaders - procedural primitive geometry](#intersection-shaders---procedural-primitive-geometry).

Used to implement custom intersection primitives, the intersection
shader is invoked for rays intersecting an associated bounding volume
(bounding box). The intersection shader does not have access to the ray
payload, but defines the intersection attributes for each hit through
the [ReportHit()](#reporthit) call. <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:eligible -->For an in-range, nonopaque intersection that survives culling, the [any hit shader](#any-hit-shaders), if present, executes before `ReportHit` can return. If the hit is accepted with `RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH` set or the any hit shader calls [AcceptHitAndEndSearch()](#accepthitandendsearch), the intersection shader terminates instead.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:eligible --></ins>

Rough Example:

<!-- d3d12-review-context:begin:raytracing-pipelines:destination-20261218:0:modified:iterator -->
> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

```hlsl
struct CustomPrimitiveDef { ... };
struct MyAttributes { ... };
struct CustomIntersectionIterator {...};

void InitCustomIntersectionIterator(out CustomIntersectionIterator it) {...}

bool IntersectCustomPrimitiveFrontToBack(
    CustomPrimitiveDef prim,
    inout CustomIntersectionIterator it,
    float3 origin, float3 dir,
    float rayTMin, inout float curT,
    out MyAttributes attr);

[shader("intersection")]
void intersection_main()
{
    float THit = RayTCurrent();
    MyAttributes attr;
    CustomIntersectionIterator it;

    InitCustomIntersectionIterator(it);

    while(IntersectCustomPrimitiveFrontToBack(
          CustomPrimitiveDefinitions[LocalConstants.PrimitiveIndex],
          it, ObjectRayOrigin(), ObjectRayDirection(),
          RayTMin(), THit, attr))
    {
        // Break on the first accepted hit when RAY_FLAG_FORCE_OPAQUE is set.
        // Note that if the ray has
        // RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH or an
        // anyhit shader is used and calls AcceptHitAndEndSearch(),
        // that would also fully exit this intersection shader (making
        // the "break" below moot in that case).
        if (ReportHit(THit, /*hitKind*/ 0, attr) &&
             (RayFlags() & RAY_FLAG_FORCE_OPAQUE))
            break;
    }
}
```
<!-- d3d12-review-context:end:raytracing-pipelines:destination-20261218:0:modified:iterator -->

<a id="any-hit-shader"></a>

### Any hit shader

shader type: `anyhit`

See [Any hit shaders](#any-hit-shaders).

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:tested -->An any hit shader, if present, runs for nonopaque intersections that survive culling and opacity testing.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:tested --></ins> The any
hit shaders must declare a payload parameter, followed by an attributes
parameter. Each must be a user defined structure type matching types
used for TraceRay and ReportHit respectively (or the
<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-any-hit-shader:2:modified:source-b1c0ab3e53700666-0-0 -->BuiltInTriangleIntersectionAttributes<!-- d3d12-review-inline:end:raytracing-pipelines:R-any-hit-shader:2:modified:source-b1c0ab3e53700666-0-0 --></ins> structure when fixed function triangle
intersection is used).

The any hit shader may do the following kinds of things:

- <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-any-hit-shader:4 -->Read and modify the ray payload: (inout payload_t rayPayload)<!-- d3d12-review-inline:end:raytracing-pipelines:R-any-hit-shader:4 --></ins>

- Read the intersection attributes: (in attr_t attributes)

- Call AcceptHitAndEndSearch(), which accepts the current hit, ends
  the any hit shader, ends the [intersection shader](#intersection-shaders---procedural-primitive-geometry) (if any),
  and executes the [closest hit](#closest-hit-shaders) shader on the closest hit so far (if
  active).

- Call [IgnoreHit()](#ignorehit), which ends the any hit shader and
  tells the system to continue searching for hits, including returning
  control to an [intersection shader](#intersection-shaders---procedural-primitive-geometry) (if currently executing) returning
  false from the [ReportHit()](#reporthit) call site.

- <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:first -->Return without calling either intrinsic to accept the current hit. With `RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH` set, the search ends. Otherwise the search continues and [ReportHit()](#reporthit) returns `true` to the intersection shader, if any.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:first --></ins>

Even if an any hit shader invocation is ended by
[IgnoreHit()](#ignorehit) or [AcceptHitAndEndSearch()](#accepthitandendsearch), any modifications
made to the ray payload so far must still be retained.

Rough Example:

```hlsl
[shader("anyhit")]
void anyhit_main( inout MyPayload payload, in MyAttributes attr )
{
  float3 hitLocation = ObjectRayOrigin() + ObjectRayDirection() *
      RayTCurrent();

  float alpha = computeAlpha(hitLocation, attr, ...);

  // Processing shadow and only care if a hit is registered?
  if (TerminateShadowRay(alpha))
      AcceptHitAndEndSearch(); // aborts function

  // Save alpha contribution and ignoring hit?
  if (SaveAndIgnore(payload, RayTCurrent(), alpha, attr, ...))
      IgnoreHit(); // aborts function

  // do something else
  // return to accept and update closest hit
}
```

<a id="closest-hit-shader"></a>

### Closest hit shader

shader type: `closesthit`

See [Closest hit shaders](#closest-hit-shaders).

When the closest hit has been determined or ray intersection search
[ended](#accepthitandendsearch), the closest hit shader is invoked (if
enabled). This is where surface shading and additional ray generation
will typically occur. Closest hit shaders must declare a payload
parameter, followed by an attributes parameter. Each must be a user
defined structure type matching types used for TraceRay and ReportHit
respectively (or the <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-closest-hit-shader:2:modified:source-e405fd41b498aa97-0-0 -->BuiltInTriangleIntersectionAttributes<!-- d3d12-review-inline:end:raytracing-pipelines:R-closest-hit-shader:2:modified:source-e405fd41b498aa97-0-0 --></ins> structure when fixed
function triangle intersection is used).

Closest hit shaders may:

- Read and modify the ray payload: (inout payload_t rayPayload)

- Read the closest Intersection Attributes: (in attr_t attributes)

- Use [CallShader()](#callshader) and [TraceRay()](#traceray) to schedule more work
  and read back results.

Rough Example:

<!-- d3d12-review-context:begin:raytracing-pipelines:destination-20261218:0:modified:normal -->
> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

```hlsl
[shader("closesthit")]
void closesthit_main(inout MyPayload payload, in MyAttributes attr)
{
    CallShader( ... ); // maybe

    // update payload for surface
    // trace reflection
    float3 worldRayOrigin = WorldRayOrigin() + WorldRayDirection() *
        RayTCurrent();

    float3 worldNormal = normalize(mul(attr.normal, (float3x3)WorldToObject3x4()));
    RayDesc reflectedRay = { worldRayOrigin, SceneConstants.Epsilon,
                              ReflectRay(WorldRayDirection(), worldNormal),
                              SceneConstants.TMax };

    TraceRay(MyAccelerationStructure,
            SceneConstants.RayFlags,
            SceneConstants.InstanceInclusionMask,
            SceneConstants.RayContributionToHitGroupIndex,
            SceneConstants.MultiplierForGeometryContributionToHitGroupIndex,
            SceneConstants.MissShaderIndex,
            reflectedRay,
            payload);

    // Combine final contributions into ray payload
    // this ray query is now complete.

    // Alternately, could look at data in payload result based on that make
    // other TraceRay calls. No constraints on the code structure.
}
```
<!-- d3d12-review-context:end:raytracing-pipelines:destination-20261218:0:modified:normal -->

Alternatively to the above example of calculating a current ray hit
position via "rayOrigin + rayDirection * RayTCurrent()", it is possible
to calculate the hit position via surface parametrization using
barycentrics and vertex positions. The former is faster to calculate,
but more prone to floating point error as any error will offset the
position along the ray direction often away from the surface. This is,
in particular, true for large RayTCurrent() values. The other method,
surface parametrization, is more precise with any computational error
shifting the computed position mostly along the surface, but also more
expensive as it requires loading the vertex positions and doing more
calculations. The extra overhead may be worthwhile if precision is
critical.

<a id="miss-shader"></a>

### Miss shader

shader type: `miss`

See [Miss shaders](#miss-shaders). The miss shader must include a user
defined structure typed payload parameter matching the one supplied to
[TraceRay()](#traceray).

If no intersections are found or accepted, <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:miss -->the miss shader is invoked if present<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:miss --></ins>.
This is useful for background or sky shading. The miss shader may use
[CallShader()](#callshader) and [TraceRay()](#traceray) to schedule more
work.

Rough Example:

```hlsl
[shader("miss")]
void miss_main(inout MyPayload payload)
{
  // Use ray system values to compute contributions of background,
  // sky,etc...

  // Combine contributions into ray payload
  CallShader( ... ); // maybe

  TraceRay( ... ); // maybe

  // this ray query is now complete
}
```

<a id="callable-shader"></a>

### Callable shader

shader type: `callable`

See [Callable shaders](#callable-shaders).

The callable shader is invoked from another shader by using the
[CallShader()](#callshader) intrinsic. There is a parameter structure
supplied at the [CallShader()](#callshader) call site that must match
the parameter structure used in the callable shader pointed to by the
requested index into the callable shader table supplied through the
[DispatchRays()](#id3d12graphicscommandlist4dispatchrays) API. The callable shader must declare this parameter
as inout. Additionally, the callable shader may read [launch index](#dispatchraysindex) and
[dimension](#dispatchraysdimensions) inputs, see [System value intrinsics](#system-value-intrinsics).

Rough Example:

```hlsl
[shader("callable")]
void callable_main(inout MyParams params)
{
    // Perform some common operations and update params
    CallShader( ... ); // maybe
}
```

<a id="intrinsics"></a>

## Intrinsics

| **intrinsics \\ shaders**                                                | ray generation | intersection | any hit  | closest hit | miss | callable |
| ------------------------------------------------------------------------ |:--------------:|:------------:|:-------:|:-----------:|:----:|:--------: |
| [CallShader()](#callshader)                                            |     \*          |              |             |    \*       | \*   |  \* |
| [TraceRay()](#traceray)                                                |     \*          |              |             |      \*     |  \*  | |
| [ReportHit()](#reporthit)                                              |                |  \*          |             |             |      | |
| [IgnoreHit()](#ignorehit)                                              |                |              |        \*   |             |      | |
| [AcceptHitAndEndSearch()](#accepthitandendsearch)                      |                |              |        \*   |             |      | |

<a id="callshader"></a>

### CallShader

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:call -->[CallShader](#callable-shaders) invokes the callable shader selected by `ShaderIndex` and returns its updates in `Parameter`.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:call --></ins>

```hlsl
template<param_t>
void CallShader(uint ShaderIndex, inout param_t Parameter);
```

#### Parameters

`ShaderIndex`

Index into the callable shader table supplied through the [DispatchRays()](#id3d12graphicscommandlist4dispatchrays) API.  See [Callable shader table indexing](#callable-shader-table-indexing).

[`Parameter`](#call-parameter-structure)

[inout] The user-defined parameters to pass to the callable shader. This parameter structure must match the parameter structure used in the callable shader pointed to in the shader table.

<a id="traceray"></a>

### TraceRay

Send a ray into a search for hits in an acceleration structure,
including various types of shader invocations where applicable. See
[TraceRay() control flow](#traceray-control-flow).

This intrinsic function definition is equivalent to the following
function template:

```hlsl
template<payload_t>
void TraceRay(RaytracingAccelerationStructure AccelerationStructure,
    uint RayFlags,
    uint InstanceInclusionMask,
    uint RayContributionToHitGroupIndex,
    uint MultiplierForGeometryContributionToHitGroupIndex,
    uint MissShaderIndex,
    RayDesc Ray,
    inout payload_t Payload);
```

#### Parameters

`AccelerationStructure`

Top-level acceleration structure to use. Specifying a NULL acceleration structure forces a miss. See [null acceleration structure bindings](binding.md#acceleration-structure-srvs).

`RayFlags`

Valid combination of [Ray flags](ray-traversal.md#ray-flags). Only defined ray flags are propagated by the system, e.g. visible to the [RayFlags()](#rayflags) shader intrinsic.  Presence of unknown flags results in undefined behavior.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-maturity:1:authored:migration-f48b421dce0476e6-0 -->The [provisional FORCE_OMM_2_STATE caller condition](ray-traversal.md#provisional-conservative-force-two-state-condition) applies to ray flags passed by pipeline operations as well as inline traversal.<!-- d3d12-review-inline:end:raytracing-pipelines:N-maturity:1:authored:migration-f48b421dce0476e6-0 --></ins>

`InstanceInclusionMask`

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:architecture:2:modified:mask -->See [Instance masking](ray-traversal.md#instance-masking).<!-- d3d12-review-inline:end:raytracing-pipelines:architecture:2:modified:mask --></ins>

`if(!((InstanceInclusionMask & InstanceMask) & 0xff)) { ignore intersection }`

`RayContributionToHitGroupIndex`

Offset to add into [Addressing calculations within shader tables](#addressing-calculations-within-shader-tables) for hit group indexing. Only the bottom 4 bits of this value are used.

`MultiplierForGeometryContributionToHitGroupIndex`

Stride to multiply by GeometryContributionToHitGroupIndex (which is just the 0 based index the geometry was supplied by the app into its bottom-level acceleration structure). See [Addressing calculations within shader tables](#addressing-calculations-within-shader-tables). Only the bottom 4 bits of this multiplier value are used.

`MissShaderIndex`

Miss shader index in [Addressing calculations within shader tables](#addressing-calculations-within-shader-tables). Only the bottom 16 bits of this value are used.

[`Ray`](ray-traversal.md#ray-description-structure)

[Ray](ray-traversal.md#ray-description-structure) to be traced. See [Ray-extents](ray-traversal.md#ray-extents).

[`Payload`](#ray-payload-structure)

[inout] User-defined ray payload accessed for both input and output by shaders invoked during raytracing. After TraceRay completes, the caller can access the payload as well.

<a id="reporthit"></a>

### ReportHit

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:report -->An [intersection shader](#intersection-shader) calls `ReportHit` to submit a procedural intersection and its attributes for consideration.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:report --></ins>

```hlsl
template<attr_t>
bool ReportHit(float THit, uint HitKind, attr_t Attributes);
```

#### Parameters

`THit`

The parametric distance of the intersection.

`HitKind`

A value used to identify the type of hit. This is a user-specified value in the range of 0-127. The value can be read by [any hit](#any-hit-shaders) or [closest hit](#closest-hit-shaders) shaders with the [HitKind()](#hitkind) intrinsic.

[`Attributes`](#intersection-attributes-structure)

Intersection attributes. The type attr_t is the user-defined intersection attribute structure. See [Intersection attributes structure](#intersection-attributes-structure).

#### Return values

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:bool -->When control returns to the intersection shader, the result is `true` for an accepted hit and `false` for a rejected hit.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:bool --></ins> A hit is rejected if
THit is outside the current ray interval, or the any hit shader calls
[IgnoreHit()](#ignorehit). The current ray interval is defined by
[RayTMin()](#raytmin) and [RayTCurrent()](#raytcurrent).

<a id="ignorehit"></a>

### IgnoreHit

```hlsl
void IgnoreHit();
```

Used in an any hit shader to reject the hit and end the shader. The hit
search continues on without committing the distance (hitT) and
attributes for the current hit. The [ReportHit()](#reporthit) call in
the intersection shader (if any) will return false. Any modifications
made to the ray payload up to this point in the any hit shader are
preserved.

<a id="accepthitandendsearch"></a>

### AcceptHitAndEndSearch

```hlsl
void AcceptHitAndEndSearch();
```

Used in an any hit shader to commit the current hit (hitT and
attributes) and then stop searching for more hits for the ray. If there
is an [intersection shader](#intersection-shaders---procedural-primitive-geometry) running, that stops.
Execution passes to the [closest hit shader](#closest-hit-shaders) (if enabled) with
the closest hit recorded so far.

<a id="system-value-intrinsics"></a>

## System value intrinsics

System values are retrieved by using special intrinsic functions, rather
than including parameters with special semantics in your shader function
signature.



| **values \\ shaders**                                     | ray generation | intersection | any hit | closest hit | miss | callable |
|:---------------------------------------------------------:|:--------------:|:------------:|:-------:|:-----------:|:----:|:--------:|
| **Ray dispatch system values:**                         |                |              |         |         |            |      |
| uint3 [DispatchRaysIndex()](#dispatchraysindex)         |   \*           |     \*       |   \*    |    \*   |   \*       |  \*  |
| uint3 [DispatchRaysDimensions()](#dispatchraysdimensions) |     \*       |     \*       |   \*    |    \*   |   \*       |  \*  |
| **Ray system values:**                                      |                |              |         |         |            |      |
| float3 [WorldRayOrigin()](#worldrayorigin)              |                |     \*       |   \*    |    \*   |   \*       |      |
| float3 [WorldRayDirection()](#worldraydirection)        |                |     \*       |   \*    |    \*   |   \*       |      |
| float [RayTMin()](#raytmin)                             |                |     \*       |   \*    |    \*   |   \*       |      |
| float [RayTCurrent()](#raytcurrent)                     |                |     \*       |   \*    |    \*   |   \*       |      |
| uint [RayFlags()](#rayflags)                            |                |     \*       |   \*    |    \*   |   \*       |      |
| **Primitive/object space system values:**               |                |              |         |         |            |      |
| uint [InstanceIndex()](#instanceindex)                  |                |     \*       |   \*    |    \*   |            |      |
| uint [InstanceID()](#instanceid)                        |                |     \*       |   \*    |    \*   |            |      |
| uint [GeometryIndex()](#geometryindex)<br>(requires [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) implementation)                        |                |     \*       |   \*    |    \*   |            |      |
| uint [PrimitiveIndex()](#primitiveindex)                |                |     \*       |   \*    |    \*   |            |      |
| float3 [ObjectRayOrigin()](#objectrayorigin)            |                |     \*       |   \*    |    \*   |            |      |
| float3 [ObjectRayDirection()](#objectraydirection)      |                |     \*       |   \*    |    \*   |            |      |
| float3x4 [ObjectToWorld3x4()](#objecttoworld3x4)        |                |     \*       |   \*    |    \*   |            |      |
| float4x3 [ObjectToWorld4x3()](#objecttoworld4x3)        |                |     \*       |   \*    |    \*   |            |      |
| float3x4 [WorldToObject3x4()](#worldtoobject3x4)        |                |     \*       |   \*    |    \*   |            |      |
| float4x3 [WorldToObject4x3()](#worldtoobject4x3)        |                |     \*       |   \*    |    \*   |            |      |
| **Hit specific system values:**                         |                |              |         |         |            |      |
| uint [HitKind()](#hitkind)                              |                |              |   \*    |    \*   |            |      |
| <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:authored:triangleobjectpositionsRow -->BuiltInTrianglePositions [TriangleObjectPositions()](#triangleobjectpositions) (SM6.10)<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:authored:triangleobjectpositionsRow --></ins> | | | \* | \* | | |

<a id="ray-dispatch-system-values"></a>

### Ray dispatch system values

Ray dispatch system values are inputs available to every raytracing shader
type. They return the values at the ray generation shader instance that
led to the current shader instance.

<a id="dispatchraysindex"></a>

#### DispatchRaysIndex

The current x<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-dispatchraysindex:0:modified:source-81f1493682afac13-0-0 -->, y and z<!-- d3d12-review-inline:end:raytracing-pipelines:R-dispatchraysindex:0:modified:source-81f1493682afac13-0-0 --></ins> location within the Width<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-dispatchraysindex:0:modified:source-81f1493682afac13-0-1 -->, Height and Depth<!-- d3d12-review-inline:end:raytracing-pipelines:R-dispatchraysindex:0:modified:source-81f1493682afac13-0-1 --></ins> made available
through the [DispatchRaysDimensions()](#dispatchraysdimensions) system
value intrinsic.

```hlsl
uint3 DispatchRaysIndex();
```

<a id="dispatchraysdimensions"></a>

#### DispatchRaysDimensions

The Width, Height and Depth values from the `D3D12_DISPATCH_RAYS_DESC`
structure provided to the originating [DispatchRays()](#id3d12graphicscommandlist4dispatchrays)
call.

```hlsl
uint3 DispatchRaysDimensions();
```

<a id="ray-system-values"></a>

### Ray system values

These system values are available to all shaders in the [hit group](#hit-groups) and [miss shaders](#miss-shaders).

<a id="worldrayorigin"></a>

#### WorldRayOrigin

The world-space origin for the current ray.

```hlsl
float3 WorldRayOrigin();
```

<a id="worldraydirection"></a>

#### WorldRayDirection

The world-space direction for the current ray.

```hlsl
float3 WorldRayDirection();
```

<a id="raytmin"></a>

#### RayTMin

This is a float representing the parametric starting point for the ray.

```hlsl
float RayTMin();
```

RayTMin defines the starting point of the ray according to the following
formula: Origin + (Direction \* RayTMin). Origin and Direction may be in
either world or object space, which results in either a world or an
object space starting point.

RayTMin is defined when calling [TraceRay()](#traceray), and is constant
for the duration of that call.

<a id="raytcurrent"></a>

#### RayTCurrent

This is a float representing the current parametric ending point for the
ray.

```hlsl
float RayTCurrent();
```

RayTCurrent defines the current ending point of the ray according to the
following formula: Origin + (Direction * RayTCurrent). Origin and
Direction may be in either world or object space, which results in
either a world or an object space ending point.

RayTCurrent is initialized by the [TraceRay()](#traceray) call from
RayDesc::TMax, and updated during the trace query as intersections are
reported (in the any hit), and accepted.

In the [intersection shader](#intersection-shaders---procedural-primitive-geometry), it represents the
distance to the closest intersection found so far. It will be updated
after ReportHit() to the THit value provided if the hit was accepted.

In the [any hit](#any-hit-shaders) shader, it represents the distance to
the current intersection being reported.

In the [closest hit](#closest-hit-shaders) shader, it represents the
distance to the closest intersection accepted.

In the [miss shader](#miss-shader), it is equal to TMax passed to the
[TraceRay()](#traceray) call.

<a id="rayflags"></a>

#### RayFlags

This is a uint containing the current [ray flags](ray-traversal.md#ray-flags) (only).  It doesn't
reveal any flags that may have been added externally via [D3D12_RAYTRACING_PIPELINE_CONFIG1](state-objects.md#d3d12_raytracing_pipeline_config1).

```hlsl
uint RayFlags();
```

This can be useful if, for instance, in an intersection shader an app
wants to look at the current ray's culling flags and apply corresponding
culling in its custom intersection code.

<a id="primitiveobject-space-system-values"></a>

### Primitive/object space system values

These system values are available once a primitive has been selected for
intersection. They enable identifying what is being intersected by the
ray, the object space ray origin and direction, and the transformation
matrices between object and world space.

<a id="instanceindex"></a>

#### InstanceIndex

The autogenerated index of the current instance in the top-level
structure.

```hlsl
uint InstanceIndex();
```

<a id="instanceid"></a>

#### InstanceID

The user-provided InstanceID on the bottom-level acceleration structure
instance within the top-level structure.

```hlsl
uint InstanceID();
```

<a id="geometryindex"></a>

#### GeometryIndex

The autogenerated index of the current geometry in the bottom-level acceleration structure.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-maturity:1:authored:geometry-index-availability -->`GeometryIndex` requires Shader Model 6.5 and raytracing [tier 1.1](devices-and-capabilities.md#raytracing-tiers).<!-- d3d12-review-inline:end:raytracing-pipelines:N-maturity:1:authored:geometry-index-availability --></ins>

```hlsl
uint GeometryIndex();
```

<a id="primitiveindex"></a>

#### PrimitiveIndex

The autogenerated index of the primitive within the geometry inside the
bottom-level acceleration structure instance.


```hlsl
uint PrimitiveIndex();
```

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-primitiveindex:2:modified:migration-6147c6affb4f3a40-0 -->For `D3D12_RAYTRACING_GEOMETRY_TYPE_TRIANGLES` and
`D3D12_RAYTRACING_GEOMETRY_TYPE_OMM_TRIANGLES`, this is the triangle
index within the geometry object.<!-- d3d12-review-inline:end:raytracing-pipelines:R-primitiveindex:2:modified:migration-6147c6affb4f3a40-0 --></ins>

For `D3D12_RAYTRACING_GEOMETRY_TYPE_PROCEDURAL_PRIMITIVE_AABBS`,
this is the index into the AABB array defining the geometry object.

<a id="objectrayorigin"></a>

#### ObjectRayOrigin

Object-space origin for the current ray. Object-space refers to the
space of the current bottom-level acceleration structure.

```hlsl
float3 ObjectRayOrigin();
```

<a id="objectraydirection"></a>

#### ObjectRayDirection

Object-space direction for the current ray. Object-space refers to the
space of the current bottom-level acceleration structure.

```hlsl
float3 ObjectRayDirection();
```

<a id="objecttoworld3x4"></a>

#### ObjectToWorld3x4

Matrix for transforming from object-space to world-space. Object-space
refers to the space of the current bottom-level acceleration structure.

```hlsl
float3x4 ObjectToWorld3x4();
```

The only difference between this and `ObjectToWorld4x3()` is the matrix is
transposed -- use whichever is convenient.

<a id="objecttoworld4x3"></a>

#### ObjectToWorld4x3

Matrix for transforming from object-space to world-space. Object-space
refers to the space of the current bottom-level acceleration structure.

```hlsl
float4x3 ObjectToWorld4x3();
```

The only difference between this and `ObjectToWorld3x4()` is the matrix is
transposed -- use whichever is convenient.

<a id="worldtoobject3x4"></a>

#### WorldToObject3x4

Matrix for transforming from world-space to object-space. Object-space
refers to the space of the current bottom-level acceleration structure.

```hlsl
float3x4 WorldToObject3x4();
```

The only difference between this and WorldToObject4x3() is the matrix is
transposed -- use whichever is convenient.

<a id="worldtoobject4x3"></a>

#### WorldToObject4x3

Matrix for transforming from world-space to object-space. Object-space
refers to the space of the current bottom-level acceleration structure.

```hlsl
float4x3 WorldToObject4x3();
```

The only difference between this and WorldToObject3x4() is the matrix is
transposed -- use whichever is convenient.

<a id="hit-specific-system-values"></a>

### Hit specific system values

<a id="hitkind"></a>

#### HitKind

Returns the value passed as HitKind in
[ReportHit()](#reporthit). If intersection was reported by
fixed-function triangle intersection, HitKind will be one of
`HIT_KIND_TRIANGLE_FRONT_FACE` (254) or
`HIT_KIND_TRIANGLE_BACK_FACE` (255).

(d3d12.h has equivalent `D3D12_HIT_KIND_*` defined for convenience)

```hlsl
uint HitKind();
```

<a id="triangleobjectpositions"></a>

#### TriangleObjectPositions

<!-- d3d12-review-context:begin:raytracing-pipelines:destination-20261218:0:modified:triangleobjectpositionsDecl -->
> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

```hlsl
BuiltInTrianglePositions TriangleObjectPositions();
```
<!-- d3d12-review-context:end:raytracing-pipelines:destination-20261218:0:modified:triangleobjectpositionsDecl -->

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:authored:triangleobjectpositionsResult -->In SM6.10 and later, `TriangleObjectPositions` returns the [object-space triangle positions](ray-traversal.md#triangle-object-space-positions) for the current hit. Behavior is undefined unless [HitKind()](#hitkind) returns 254 or 255 and geometry data access is enabled for the triangle.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:authored:triangleobjectpositionsResult --></ins>

<a id="payload-access-qualifiers"></a>

## Payload access qualifiers

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:E-paq-definition:0:modified:opus-application -->Payload access qualifiers (PAQs) are annotations on the [ray payload structure](#ray-payload-structure) which describe the read and write semantics of a payload field, that is, which shader stages read or write a given field.<!-- d3d12-review-inline:end:raytracing-pipelines:E-paq-definition:0:modified:opus-application --></ins> The added semantic information can help implementations reduce register pressure and can avoid spilling of payload state to memory. This incentivizes the use of the narrowest-possible qualifiers for each payload field.

<a id="availability"></a>

### Availability

Prior to shader model 6.6, [payload access qualifiers](#payload-access-qualifiers) (PAQs) are not supported.

With SM 6.6, PAQs are disabled by default. The user may opt-in to the feature by using the
`-enable-payload-qualifiers` command line flag in DXC.

With SM 6.7 and higher, PAQs are enabled by default. The user may opt-out of the feature by using the
`-disable-payload-qualifiers` command line flag in DXC.

It is legal to mix annotated and unannotated payloads within the same library / state object.

<a id="payload-size"></a>

### Payload size

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2977:modified:prose -->For SM 6.7 and higher with PAQs enabled, drivers ignore `MaxPayloadSizeInBytes` in [D3D12_RAYTRACING_SHADER_CONFIG](state-objects.md#d3d12_raytracing_shader_config).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2977:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:E-payload-size:1:modified:opus-application -->For SM 6.7 and higher with PAQs disabled, drivers use `MaxPayloadSizeInBytes`.<!-- d3d12-review-inline:end:raytracing-pipelines:E-payload-size:1:modified:opus-application --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2981:modified:prose -->For SM 6.6, applications must set `MaxPayloadSizeInBytes` whether or not PAQs are used.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2981:modified:prose --></ins>

<a id="syntax"></a>

### Syntax

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2987:modified:prose -->To specify payload access qualifiers for a structure, mark it with `[raypayload]`:<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2987:modified:prose --></ins>

```hlsl
struct [raypayload] MyPayload{ ... };
```

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2993:modified:prose -->Use the marked structure for the payload argument to [TraceRay](#traceray) and the corresponding payload parameter in [closesthit](#closest-hit-shader), [anyhit](#any-hit-shader) or [miss](#miss-shader) shaders.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2993:modified:prose --></ins> The [payload access qualifier](#payload-access-qualifiers) (PAQ) syntax follows the syntax of resource bindings. A valid annotation follows this syntax:

```hlsl
Type Field : qualifier1([s0, s1, ...]) : qualifier2([s0, s1, ...]);
```

The two valid qualifiers are `read` and `write`. Each qualifier carries an argument list, containing the shader stages it applies to (`s0..sN` in the above definition). Valid shader stages are: `anyhit`, `closesthit`, `miss`, `caller`.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:nested -->PAQs can only be specified for scalar, array, struct, vector, or matrix types. If a member is itself a structure with PAQs, the qualifiers must be specified in that nested type and must not be applied directly to the member. Each other field must declare one `read` and one `write` qualifier. Qualifier argument lists can be empty.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:nested --></ins>

<a id="semantics"></a>

### Semantics

Generally speaking, the `read` qualifier indicates that a shader stage reads the payload field, and the `write` qualifier indicates that a shader stage writes to the field.

See [Detailed semantics](#detailed-semantics).

<a id="anyhitclosesthitmiss-stages"></a>

#### anyhit/closesthit/miss stages

qualifier|semantic
---|---
`read`|Indicates that for the given stage, the payload field is available for reading and will contain the last value written by a previous stage.
`write`|Indicates that the payload field will be overwritten by the given stage, if the stage executes. The field will be overwritten regardless of whether the executed shader explicitly assigns a value. If a value is not explicitly written by the shader, then an undefined value is written to the payload field at the end of the shader.<br><br>If the given stage does not execute, the payload field remains unmodified. A shader stage may not execute for various reasons. Examples include [ray flags](ray-traversal.md#ray-flags) (<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:FORCE_OPAQUE2975 -->`RAY_FLAG_FORCE_OPAQUE`<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:FORCE_OPAQUE2975 --></ins> does not execute anyhit, <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:SKIP_CLOSESTHIT2975 -->`RAY_FLAG_SKIP_CLOSEST_HIT_SHADER`<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:SKIP_CLOSESTHIT2975 --></ins> does not execute closesthit) or dynamic behavior (rays that miss all geometry do not execute closesthit, <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:accepted-miss -->rays with an accepted intersection do not execute miss<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:accepted-miss --></ins>, etc).<br><br>*Note that invoking a NULL shader identifier in the Shader Table is equivalent to executing an empty shader, so in that case the stage counts as executed.*
`read+write`|Indicates that the given stage may read and/or write the payload field. This is analogous to inout function parameters. If the shader does not explicitly assign a value or if the stage is not executed, the payload field remains unmodified.
`<none>`|The payload field is neither available for reading nor are its contents modified by the given stage.

<a id="caller-stage"></a>

#### caller stage

The `caller` stage denotes the caller of the [TraceRay](#traceray) function (i.e., most commonly a [raygeneration](#ray-generation-shader) shader). Fields that represent "inputs" to [TraceRay](#traceray) (for example a random seed) must first be written by the caller, so the [payload access qualifier](#payload-access-qualifiers) (PAQ) for such fields must include `write(caller)`. Fields that represent "outputs" from [TraceRay](#traceray) (for example an output color) must be read by the caller,
so the PAQ for such fields must include `read(caller)`. Fields can be both inputs and outputs to [TraceRay](#traceray) by specifying both `read(caller)` and `write(caller)`.

<a id="detailed-semantics"></a>

### Detailed semantics

Payload access qualifiers (PAQs) take effect at the transition between shader stages. A shader stage transition occurs when calling or returning from [TraceRay](#traceray), or any time an [anyhit](#any-hit-shaders)/[closesthit](#closest-hit-shaders)/[miss](#miss-shaders) shader is entered or exited. Conceptually, each shader stage that receives a payload as an
argument creates the payload parameter as a local working copy of the actual payload attached to the ray. The PAQs then determine
which fields are copied between the local copy and the actual payload when entering and exiting the shader stage.

Specifically, the following semantics apply:

- At the beginning of a [TraceRay](#traceray) call, any fields of the payload type that are marked `write(caller)` are copied from the payload argument passed to [TraceRay](#traceray) into the actual payload. All other fields of the actual payload have undefined contents.
- At the beginning of execution of a shader stage that receives a payload, any fields that are marked `read` for that stage are
copied from the actual payload to the parameter the shader receives. All other fields of the input parameter are left undefined.
- At the end of execution of a shader stage that receives a payload, any fields that are marked `write` for that stage are copied
back from the parameter of the shader to the actual payload. Any values written to other fields of the parameter are ignored.
- At the end of execution of a [TraceRay](#traceray) call, any fields of the payload type that are marked `read(caller)` are copied from the actual payload back to the payload argument passed to [TraceRay](#traceray). All other fields of the payload parameter will have undefined contents.

The implementation can organize the actual payload however it wants, and need only preserve the values of payload fields that have
well-defined values and might possibly be read in the future.

See [Value preservation across stage transitions](#value-preservation-across-stage-transitions) in the [Advanced examples](#advanced-examples) section for step-by-step walkthroughs of how these rules apply to writes by unqualified stages and recursive [TraceRay](#traceray) calls.

<a id="local-working-copy"></a>

#### Local working copy

Because [payload access qualifiers](#payload-access-qualifiers) (PAQs) only affect stage transitions, the compiler does not restrict how shaders may access the local working copy of the payload; the local copy behaves exactly like an un-annotated struct variable. This ensures that variables of payload type can freely be assigned to each other. In particular, it also enables passing payloads as function arguments (in which case in/out semantics apply just like they would for regular struct parameters).

It is the responsibility of the developer to ensure that shaders honor the specified PAQs when accessing payload fields to achieve the desired behavior. To help guard the developer against unintended effects, the compiler will attempt to warn whenever accesses are detected that could lead to undefined values or ignored writes.

<a id="shader-stage-sequence"></a>

#### Shader stage sequence

The general sequence of relevant shader stages is as follows. ([intersection](#intersection-shader) shaders are left out because they cannot access payloads).

```text
caller -> anyhit -> (closesthit|miss) -> caller
           ^  |
           |__|
```
Because multiple [anyhit](#any-hit-shaders) shaders can be executed during the course of a [TraceRay](#traceray) operation, 'anyhit' both precedes and succeeds itself.

A [TraceRay](#traceray) call may not invoke any shaders at all (e.g. a ray that hits triangle geometry marked as opaque, while also specifying the <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:SKIP_CLOSESTHIT3029 -->`RAY_FLAG_SKIP_CLOSEST_HIT_SHADER`<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:SKIP_CLOSESTHIT3029 --></ins> [ray flag](ray-traversal.md#ray-flags)). In that case, [payload access qualifiers](#payload-access-qualifiers) still apply to the `caller -> caller` transition.

The following rules are enforced by the compiler at the payload declaration:

1. Any `read` stage must be preceded by a `write` stage
2. Any `write` stage must be succeeded by a `read` stage

<a id="hitobject-interaction-with-payload-access-qualifiers"></a>

#### Separate traversal and shading calls

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:sequence -->In the ordinary [payload stage sequence](#shader-stage-sequence), anyhit precedes closesthit or miss. Splitting traversal and shading returns control to the caller between them.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:sequence --></ins>

The flow for [HitObject::TraceRay](#hitobject-traceray) is:

```text
caller -> anyhit -> caller
           ^  |
           |__|
```

The flow for [HitObject::Invoke](#hitobject-invoke) is:

```text
caller -> (closesthit|miss) -> caller
```

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:W-HitObject-PAQs:0:modified:current-rules -->For payload types used with [HitObject::TraceRay](#hitobject-traceray) and [HitObject::Invoke](#hitobject-invoke), the following additional [payload access qualifier](#payload-access-qualifiers) rules apply:<!-- d3d12-review-inline:end:raytracing-pipelines:W-HitObject-PAQs:0:modified:current-rules --></ins>

- At the call to [HitObject::TraceRay](#hitobject-traceray), any field declared as `read(miss)`  or `read(closesthit)` is treated as `read(caller)`
- At the call to [HitObject::Invoke](#hitobject-invoke), any field declared as `write(anyhit)`  is treated as `write(caller)`

<a id="example"></a>

### Example

An example payload structure with [payload access qualifiers](#payload-access-qualifiers) <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-example:0:modified:migration-ce4180d883c772fd-0 -->is shown below:<!-- d3d12-review-inline:end:raytracing-pipelines:R-example:0:modified:migration-ce4180d883c772fd-0 --></ins>

```hlsl
struct Nested { float a, b, c; };

struct [raypayload] MyPayload
{
    // "Pure" output from closesthit or miss:
    float4 irradiance : read(caller) : write(closesthit, miss);

    // "Pure" input into all stages, not preserved over TraceRay
    uint seed : read(anyhit,closesthit,miss) : write(caller);

    // In-out flag, overwritten by miss (e.g. for shadow/visibility):
    bool hasHit : read(caller) : write(caller,miss);

    // Anyhits communicating amongst themselves, with initialization from caller
    float a : read(anyhit) : write(caller,anyhit);

    // Nested struct which itself does not have PAQs:
    Nested n : read(caller) : write(closesthit,miss);

    // Nested payload struct which itself has PAQs:
    MyBasePayload base;
};
```

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:seed -->To preserve `seed` across `TraceRay`, replace its declaration with:<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:seed --></ins>

```hlsl
uint seed : read(anyhit,closesthit,miss,caller) : write(caller);
```

<a id="guidelines"></a>

### Guidelines

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:stages -->Apply guidelines 3–5 separately to each [anyhit](#any-hit-shaders), [closesthit](#closest-hit-shaders) and [miss](#miss-shaders) stage.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:stages --></ins>

1. Does the caller need to initialize the field before calling [TraceRay](#traceray)? Add `caller` to `write`.
2. Does the caller use the returned field after calling [TraceRay](#traceray) (including in cases like loops)? Add `caller` to `read`.
3. <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:stage3081 -->Does any shader in the stage<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:stage3081 --></ins> read the field, but no shader in the same stage ever writes it? Add the corresponding shader stage to `read` but not `write`.
4. <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:stage3082 -->Do all shaders in the stage<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:stage3082 --></ins> write the field unconditionally and never read it? Add the corresponding shader stage to `write` but not `read`.
5. <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:stage3083 -->Does any shader in the stage<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:stage3083 --></ins> conditionally modify the field, or do some shaders in the stage write the field while others don't? Try to make the `write` unconditional in all shaders and apply guideline (4). If that is not possible, add the stage to both `read` and `write`.
6. Specify as few qualifiers/stages as possible for maximum performance. Try to make fields "pure inputs" or "pure outputs" (see later examples) where possible.

<a id="optimization-potential"></a>

### Optimization potential

#### 1) Shortened lifetimes

```hlsl
struct [raypayload] MyPayload
{
    float ahInput : write(caller) : read(anyhit);
};
```

In this example, `ahInput` is not accessed after the [anyhit](#any-hit-shaders) stage, that is, its lifetime ends after [anyhit](#any-hit-shaders). The implementation is therefore free to ignore this field for subsequent stages, which can reduce shader register pressure in [closesthit](#closest-hit-shaders) and [miss](#miss-shaders) shaders.

#### 2) Disjoint lifetimes

```hlsl
struct [raypayload] MyPayload
{
    float alpha : write(caller,anyhit) : read(closesthit);
    bool didHit : write(closesthit, miss) : read(caller);
    ...
};
```

In this example, the lifetime of `alpha` will end once the [closesthit](#closest-hit-shaders) shader has read the value and resources (e.g. registers) allocated for `alpha` are free to be reused. Since the lifetimes of `alpha` and `didHit` are now provably disjoint, the implementation is allowed to reuse `alpha`'s register to propagate `didHit` back to the caller of [TraceRay](#traceray).

<a id="advanced-examples"></a>

### Advanced examples

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:authored:abbreviated -->The following pseudocode omits some shader parameters and shows only the payload argument of [TraceRay](#traceray).<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:authored:abbreviated --></ins>

<a id="various-accesses-and-recursive-traceray"></a>

#### Various accesses and recursive TraceRay

```hlsl

struct [raypayload] Payload
{
    float a : write(closesthit, miss) : read(caller);
    float b : write(miss) : read(caller);
    float c : write(caller, closesthit) : read(caller, closesthit);
    float d : write(caller) : read(closesthit, miss);
};

[shader("closesthit")]
void ClosestHit(inout Payload payload)
{
    float tmp1 = payload.a; // WARNING: reading undefined value ('a' not read(closesthit))
    float tmp2 = payload.b; // WARNING: reading undefined value ('b' not read(closesthit))
    float tmp3 = payload.c;
    float tmp4 = payload.d;

    payload.a = 3;
    payload.b = 3; // WARNING: write will be ignored after CH returns ('b' not write(closesthit))
    payload.c = 3;
    payload.d = 3; // WARNING: write will be ignored after CH returns ('d' not write(closesthit))

    Payload p;
    p.a = 3; // WARNING: value will be undefined inside TraceRay ('a' not write(caller))
    p.b = 3; // WARNING: value will be undefined inside TraceRay ('b' not write(caller))
    p.c = 3;
    p.d = 3;
    TraceRay(p);
    float tmp5 = p.a;
    float tmp6 = p.b;
    float tmp7 = p.c;
    float tmp8 = p.d; // WARNING: reading undefined value ('d' not read(caller))

    Payload p2 = payload; // copying entire payload is OK, but inherits any potential undefined values
    TraceRay(p2);
}

```

<a id="payload-as-function-parameter"></a>

#### Payload as function parameter

```hlsl
struct [raypayload] MyPayload
{
    float a : write(caller, closesthit, miss) : read(caller);
};

// could also use plain 'in' or 'out', behaves like normal struct parameter
void foo(inout MyPayload p)
{
    p.a = 123;
}

[shader("closesthit")]
void ClosestHit(inout MyPayload p)
{
    foo(p);
}
```

<a id="forwarding-payloads-to-recursive-traceray-calls"></a>

#### Forwarding payloads to recursive TraceRay calls

```hlsl
struct [raypayload] MyPayload
{
    float pureInput : write(caller) : read(closesthit);
    float pureOutput : write(closesthit) : read(caller);
};

[shader("closesthit")]
void ClosestHit(inout MyPayload p)
{
    // undefined contents due to lack of read(closesthit) and write(caller)
    float a = p.pureOutput;

    // This write will not be visible inside recursive closesthit stages, due to
    // the lack of write(caller) and read(closesthit) annotations. Once the recursive
    // TraceRay call returns, the value of p.pureOutput will be whatever the recursive
    // closesthit invocation assigned, or undefined if the recursive invocation did
    // not assign anything.
    p.pureOutput = 222;

    // This write will be visible inside the recursive closesthit stages, thanks to
    // write(caller). We are operating on the local copy of the payload here, so the
    // fact that p.pureInput does not specify write(closesthit) is irrelevant for this
    // point (it only matters at the stage transition out of closesthit).
    p.pureInput = 123;
    TraceRay(p);

    float c = p.pureInput; // now undefined due to lack of read(caller)
    float d = p.pureOutput; // result of recursive TraceRay, or undefined
                            // if the recursion didn't write

    p.pureOutput = 444; // visible to the caller
}
```

<a id="pure-input-in-a-loop"></a>

#### Pure input in a loop

```hlsl
struct [raypayload] MyPayload
{
    float pureInput : write(caller) : read(closesthit);
};

[shader("raygeneration")]
void Raygen()
{
    MyPayload p;

    p.pureInput = 123;

    while (condition)
    {
      // p.pureInput will be undefined after the first
      // loop iteration. Either specify read(caller)
      // to preserve the value or manually keep a copy
      // of the value live across the TraceRay call.
      TraceRay(p);
    }
}
```

<a id="conditional-pure-output-overwriting-initial-value"></a>

#### Conditional pure output overwriting initial value

```hlsl
struct [raypayload] MyPayload
{
    float pureOutput : write(caller,closesthit) : read(caller);
};

[shader("closesthit")]
void ClosestHit(inout MyPayload p)
{
    if( condition )
        p.pureOutput = 123;
    else
    {
        // p.pureOutput becomes undefined because we do not
        // write it explicitly and omit read(closesthit)
    }
}
```

<a id="value-preservation-across-stage-transitions"></a>

#### Value preservation across stage transitions

The following examples illustrate how the [detailed semantics](#detailed-semantics) copy rules
interact with writes to fields that a shader stage is not qualified to write, and
with recursive [TraceRay](#traceray) calls that forward the payload.

##### Example 1 - Writing to a field without `write` qualification

```hlsl
struct [raypayload] MyPayload
{
    float callerValue : write(caller) : read(caller);
};

[shader("raygeneration")]
void Raygen()
{
    MyPayload p;
    p.callerValue = 0;
    TraceRay(/* ... */, p);
    // p.callerValue is guaranteed to be 0.
}

[shader("closesthit")]
void ClosestHit(inout MyPayload p, in BuiltInTriangleIntersectionAttributes a)
{
    p.callerValue = 1; // Legal write to the local copy, but ignored on copy-back.
}
```

Here, `callerValue` is only marked `write(caller)`, not
`write(closesthit)`. Per the [detailed semantics](#detailed-semantics):

1. The caller writes 0, and `write(caller)` copies 0 into the actual
   payload.
2. When the closesthit shader begins, `callerValue` is not marked
   `read(closesthit)`, so the local copy's value is **undefined**.
3. The closesthit shader writes 1 to its local copy. This is legal -
   shaders may freely read and write their [local working copy](#local-working-copy).
4. When closesthit exits, `callerValue` is not marked
   `write(closesthit)`, so the write is **not** copied back to the
   actual payload. The actual payload still contains 0.
5. When [TraceRay](#traceray) returns, `read(caller)` copies the actual
   payload's value (0) back to the caller.

> The compiler should emit a warning for the write in closesthit because
> the value will be discarded, but it is not an error.

##### Example 2 - Recursive TraceRay with payload forwarding

```hlsl
struct [raypayload] MyPayload
{
    float callerValue : write(caller) : read(caller);
};

[shader("raygeneration")]
void Raygen()
{
    MyPayload p;
    p.callerValue = 0;
    TraceRay(/* ... */, p);
    // p.callerValue is guaranteed to be 0.
}

[shader("closesthit")]
void ClosestHit(inout MyPayload p, in BuiltInTriangleIntersectionAttributes a)
{
    p.callerValue = 1;
    TraceRay(/* ... */, p);  // Forwards the payload to a nested TraceRay.
    // p.callerValue is 1 here.
}
```

In this example, the closesthit shader modifies `callerValue` in its
local copy and then calls a nested [TraceRay](#traceray), forwarding the
payload. Each [TraceRay](#traceray) call operates on its own actual
payload:

1. **Outer TraceRay**: The caller (Raygen) writes 0; `write(caller)`
   copies 0 into the outer actual payload.
2. **Outer closesthit begins**: `callerValue` is not marked
   `read(closesthit)`, so the local copy starts with an undefined value.
3. **Closesthit writes 1** to its local copy.
4. **Inner TraceRay**: Closesthit is now the *caller* of this
   [TraceRay](#traceray). `write(caller)` copies 1 from the local copy
   into the inner actual payload.
5. **Inner TraceRay returns**: `read(caller)` copies from the inner
   actual payload back to closesthit's local copy. Assuming no inner
   shader modifies the field, `callerValue` is still 1 in the local
   copy.
6. **Outer closesthit exits**: `callerValue` is not marked
   `write(closesthit)`, so the local value (1) is **not** copied back
   to the outer actual payload. The outer actual payload still
   contains 0.
7. **Outer TraceRay returns**: `read(caller)` copies the outer actual
   payload's value (0) back to Raygen.

<a id="shader-identifier"></a>

## Shader identifier

A shader identifier is an opaque data blob of 32 bytes that uniquely
identifies (within the current device / process) one of the raytracing
shaders: ray generation shader, hit group, miss shader, callable shader.
The application can [request](state-objects.md#id3d12stateobjectpropertiesgetshaderidentifier) the shader identifier for any of these
shaders from the system. It can be thought of as a pointer to a shader.

If the raytracing process encounters a NULL shader identifier from an
app when looking for a shader to run, no shader is executed for that
purpose, and the raytracing process continues. In the case of a [hit group](#hit-groups),
a NULL shader identifier simply means no shader is executed for any of
the types of shaders it contains. <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:authored:null -->For payload copy-back, see the [NULL shader exception to the `write` qualifier](#anyhitclosesthitmiss-stages).<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:authored:null --></ins>

An application might create the same shader multiple times. This could
be the same code but with same or different export names, potentially
across separate raytracing pipelines or collections of code ([state object types](state-objects.md#state-object-types)).
In this case the seemingly identical shaders may or may not return
the same identifier depending on the implementation. Regardless, execution
behavior will be consistent with the specified shader code.

<a id="shader-record"></a>

## Shader record

```text
shader record = {shader identifier, local root arguments for the shader}
```

A shader record simply refers to a region of memory owned by an
application in the above layout. Since an application can retrieve a
shader identifier for any raytracing shader, it can create shader
records any way it wants, anywhere it wants. If a shader uses a local
root signature, its shader record contains the arguments for that root
signature. The maximum stride for shader records is 4096 bytes.

<a id="shader-tables"></a>

## Shader tables

```text
shader table = {shader record A}, {shader record B} ...
```

A shader table is a set of shader records in a contiguous region of
memory. The start address must be aligned to 64 bytes
([D3D12_RAYTRACING_SHADER_TABLE_BYTE_ALIGNMENT](#constants)).

Raytracing indexes into shader tables (in various ways) to enable
running unique shaders and resource bindings for all the different parts
of a scene. Only the particular shader records that will be accessed
need to be validly populated.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:ranges -->A shader table is not an API object. [D3D12_DISPATCH_RAYS_DESC](#d3d12_dispatch_rays_desc) identifies each table by its memory range and stride. It specifies the ray generation shader separately as a single record without a stride.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:ranges --></ins>

<a id="indexing-into-shader-tables"></a>

## Indexing into shader tables

The location in shader tables to find the appropriate shaders to use at
a given geometry intersection is computed as the sum of various offsets
provided by the application at different places, for flexibility.

Details are provided in [Addressing calculations within shader tables](#addressing-calculations-within-shader-tables),
but basically the process starts at [DispatchRays()](#id3d12graphicscommandlist4dispatchrays), which provides
base addresses and record strides for shader tables. Then each
geometry and each geometry instance definition in a raytracing
acceleration structure contribute values to the indexing. And the final
contributions are provided by [TraceRay()](#traceray) calls within shaders, allowing
further differentiation of which shaders and arguments (bindings) to
use with a given geometry instance, without having to change the geometries /
instances or acceleration structures themselves.

<a id="shader-record-stride"></a>

### Shader record stride

The application indicates a data stride it wants the system to use for
records as a parameter to [DispatchRays()](#id3d12graphicscommandlist4dispatchrays). All shader table indexing
arithmetic is done as multiples of this record stride. It can be any multiple
of 32 bytes ([D3D12_RAYTRACING_SHADER_RECORD_BYTE_ALIGNMENT](#constants))
of size \[0...4096\] bytes.

If the stride is nonzero, the stride must be at least as large as the
largest shader record. So there is some unused memory between shader
records when they are smaller than the stride.

If the stride is 0, all indexing points to the same shader record.

<a id="shader-table-memory-initialization"></a>

### Shader table memory initialization

When the system indexes into a shader table using the stride and
arrives at a record, a valid shader identifier must be there, followed
by the appropriate amount of local root arguments. Individual local root
arguments need only be initialized if the shader executing references
them.

In a given record in a shader table, the root arguments that follow the
shader identifier must match the local root signature the specified
shader was compiled with.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-record-root-owner:0:authored:migration-8fac2cc27d4d0f22-0 -->The arguments following the 32-byte shader identifier use the common [local root argument layout](binding.md#local-root-argument-layout).<!-- d3d12-review-inline:end:raytracing-pipelines:N-record-root-owner:0:authored:migration-8fac2cc27d4d0f22-0 --></ins>

<a id="ranges-empty-tables-and-null-identifiers"></a>

### Ray generation records and NULL identifiers

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-range-validity:0:authored:migration-7e3ecd35abd89969-0 -->`RayGenerationShaderRecord` describes a single record, not an indexed table. The [local root footprint limit](binding.md#local-signatures) leaves at most 4064 bytes after the 32-byte identifier.<!-- d3d12-review-inline:end:raytracing-pipelines:N-range-validity:0:authored:migration-7e3ecd35abd89969-0 --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-range-validity:1:authored:migration-d187c05d8f8f1c58-0 -->A NULL shader identifier consists of exactly 32 zero bytes in a valid shader record. It is distinct from a missing table, an uninitialized identifier or an out-of-bounds record. The CPU `nullptr` returned for an unavailable shader by [GetShaderIdentifier](state-objects.md#getshaderidentifier) is not the identifier data of a valid NULL shader record.<!-- d3d12-review-inline:end:raytracing-pipelines:N-range-validity:1:authored:migration-d187c05d8f8f1c58-0 --></ins>

<a id="addressing-calculations-within-shader-tables"></a>

## Addressing calculations within shader tables

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:408:modified:prose -->The fixed indexing formulas can require the application to duplicate records in a shader table.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:408:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:414:modified:ranges -->[DispatchRays](#id3d12graphicscommandlist4dispatchrays) supplies each table’s start address and stride in [D3D12_DISPATCH_RAYS_DESC](#d3d12_dispatch_rays_desc).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:414:modified:ranges --></ins>

<a id="hit-group-table-indexing"></a>

### Hit group table indexing

<!-- d3d12-review-context:begin:raytracing-pipelines:editorial-20261218:414:modified:prose -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

[TraceRay](#traceray) supplies the ray contribution and the geometry multiplier. [D3D12_RAYTRACING_INSTANCE_DESC](acceleration-structures.md#d3d12_raytracing_instance_desc) supplies the instance contribution.

```text
HitGroupRecordAddress = HitGroupTable.StartAddress + HitGroupTable.StrideInBytes *
    (RayContributionToHitGroupIndex +
     MultiplierForGeometryContributionToHitGroupIndex * GeometryContributionToHitGroupIndex +
     InstanceContributionToHitGroupIndex)
```

<!-- d3d12-review-context:end:raytracing-pipelines:editorial-20261218:414:modified:prose -->

Setting MultiplierForGeometryContributionToHitGroupIndex \> 1 lets apps
group shaders for multiple ray types adjacent to each other per-geometry
in a shader table. The acceleration structure doesn't need to know this
is happening, as it merely stores an InstanceContributionToHitGroupIndex
per-instance. GeometryContributionToHitGroupIndex is a fixed function
sequential index (0,1,2,3..) incrementing per geometry, mirroring the
order each geometry was placed by the app in the current bottom-level
acceleration structure.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:425:modified:prose -->Setting `MultiplierForGeometryContributionToHitGroupIndex` to zero removes the geometry index from the calculation. On [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) implementations, shaders can use [GeometryIndex()](#geometryindex) to distinguish geometries.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:425:modified:prose --></ins>

<a id="miss-shader-table-indexing"></a>

### Miss shader table indexing

<!-- d3d12-review-context:begin:raytracing-pipelines:editorial-20261218:431:modified:prose -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

[TraceRay](#traceray) supplies `MissShaderIndex`.

```text
MissShaderRecordAddress = MissShaderTable.StartAddress +
    MissShaderTable.StrideInBytes * MissShaderIndex
```

<!-- d3d12-review-context:end:raytracing-pipelines:editorial-20261218:431:modified:prose -->

<a id="callable-shader-table-indexing"></a>

### Callable shader table indexing

<!-- d3d12-review-context:begin:raytracing-pipelines:editorial-20261218:437:modified:prose -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

[CallShader](#callshader) supplies `ShaderIndex`.

```text
CallableShaderRecordAddress = CallableShaderTable.StartAddress +
    CallableShaderTable.StrideInBytes * ShaderIndex
```

<!-- d3d12-review-context:end:raytracing-pipelines:editorial-20261218:437:modified:prose -->

<a id="out-of-bounds-shader-table-indexing"></a>

### Out of bounds shader table indexing

Behavior is undefined if shader tables are indexed out of range. The
same applies to referencing a region within a shader table that is
uninitialized or contains stale data.

<a id="index-widths-and-address-bounds"></a>

### Index widths and address bounds

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:451:modified:prose -->The [geometry count limit](acceleration-structures.md#geometry-limits) is `2^24`. The instance contribution has 24 bits. [TraceRay](#traceray) uses four bits each for the ray contribution and geometry multiplier. The largest hit group index is therefore `15 + 15 * (2^24 - 1) + (2^24 - 1) = 2^28 - 1`.

The record index fits in 32 bits. The byte stride and GPU virtual address are 64-bit values. Multiplication by the stride and addition to the base address must not wrap into an unrelated range. See [Out of bounds shader table indexing](#out-of-bounds-shader-table-indexing).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:451:modified:prose --></ins>

<a id="ray-recursion-limit"></a>

## Ray recursion limit

Raytracing pipeline state objects must [declare](state-objects.md#d3d12_raytracing_pipeline_config) a maximum ray recursion
depth (in the range [\[0..31\]](#constants)). The ray generation shader
is depth 0. Below the maximum recursion depth, shader invocations such
as closest hit or miss shaders can call [TraceRay()](#traceray) any
number of times. At the maximum recursion depth, [TraceRay()](#traceray)
calls result in the device going into removed state.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:behavior-ownership:1:modified:split-recursion -->[HitObject::TraceRay](#hitobject-traceray) and [HitObject::Invoke](#hitobject-invoke) must not be called when the maximum trace recursion depth has been reached. `HitObject::Invoke` counts toward the trace recursion depth.<!-- d3d12-review-inline:end:raytracing-pipelines:behavior-ownership:1:modified:split-recursion --></ins>

The current level of recursion cannot be retrieved from the system, due
to the overhead that might be required to be able to report it to
shaders. If applications need to track the level of ray recursion it can
be done manually in the ray payload.

This recursion depth limit does not include callable shaders, which are
not bounded except in the context of overall [pipeline stack](#pipeline-stack)
allocation.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:473:modified:prose -->Applications should select the lowest recursion limit they need.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:473:modified:prose --></ins>

<a id="pipeline-stack"></a>

## Pipeline stack

Raytracing shaders including callable shaders may consume memory out of
a driver managed stack allocation. This memory is internally
allocated/reserved by the driver during command list recording, such
that command list recording will fail if the driver wouldn't be able to
execute the command list due to the selected stack size. The stack
memory requirement is expressed in terms of how much memory a call chain
starting from an individual ray generation shader thread can consume,
considering tracing rays, the various shaders that can be invoked in the
process, including callable shaders, and nesting/recursion.

> In practice typical systems will support many thousands of threads in flight at once, so the actual memory footprint for driver managed stack storage will be much larger than the space required for just one thread. This multiplication factor is an implementation detail not directly exposed to the app. That said, it is in the app's best interest (if memory footprint is important) to make an optimal choice for the one number it has control over -- individual thread stack size -- to match what the app actually needs.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:500:modified:prose -->The application can set a maximum stack size for the pipeline. Otherwise, the system uses a [default stack size](#default-pipeline-stack-size). The default is usually conservative but may underestimate the space needed for more than two levels of callable shader recursion.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:500:modified:prose --></ins>

> Here is an example of a situation where it really matters for an app to manually calculate the stack size rather than rely on the default: Suppose there is a complex closest hit shader with lots of state doing complex shading that recursively shoots a shadow ray that's known to hit only trivial shaders with very small stack requirements. The default calculation described further below doesn't know this and will assume all levels of recursion might invoke the expensive closest hit shader, resulting in wasted stack space reservation, multiplied by the number of threads in flight on the GPU.

<a id="optimal-pipeline-stack-size-calculation"></a>

### Optimal pipeline stack size calculation

Apps can retrieve the stack space requirement for individual shaders in
a raytracing pipeline via [GetShaderStackSize()](#id3d12stateobjectpropertiesgetshaderstacksize).
(The result will be the same for a given shader if it appears in other
raytracing pipelines.) If the app combines these sizes with what it may
know about the worst case call stack amongst individual shaders during
raytracing, along with the MaxTraceRecursionDepth it
[declared](state-objects.md#d3d12_raytracing_pipeline_config), it can calculate the
correct stack size. This is something the system cannot do on its own.

The diagram below depicts how an app author can reason about calculating
an optimal stack size based on the shaders being used in the raytracing
pipeline and which ones might potentially be reachable (which only the
app author can reasonably know).

![shaderCallStackConstruction](../images/raytracing/shaderCallStackConstruction.png)

The app can set the overall stack storage per thread for a raytracing
pipeline state via [SetPipelineStackSize()](#id3d12stateobjectpropertiessetpipelinestacksize). The specification for that
method describes rules about when and how often the stack size can be
set for a pipeline state.

<a id="default-pipeline-stack-size"></a>

### Default pipeline stack size

The system initializes raytracing pipeline state objects with a default
pipeline stack size computed as follows. This calculation is
intentionally simplified because it cannot account for what combination
of shaders might actually execute (as that depends on application
content and shader table layout, which are both unknown from the
perspective of a raytracing pipeline state). The default stack size
calculation takes the worst case combination of shaders in the
raytracing pipeline in terms of individual stack sizes and factors in
the maximum recursion level. For callable shaders, a default assumption
is that every raytracing shader calls the callable shader with the
maximum stack size to a recursion depth of 2.

The net result is that for raytracing pipelines with no callable
shaders, the default stack size is guaranteed to safely fit the maximum
declared level of recursion and the worst case combination of shaders.
With callable shader in the mix, the default might be unsafe if the app
happens to make more than 2 levels of recursive calls to the worst case
callable shader on top of maxing out all other shaders.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:557:modified:prose -->For each shader type, find the largest individual shader stack size in the pipeline:<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:557:modified:prose --></ins>

- **RGSMax** (for max ray generation shader stack size)
- **ISMax** (intersection shader)
- **AHSMax** (any hit shader)
- **CHSMax** (closest hit shader)
- **MSMax** (miss shader)
- **CSMax** (callable shader)

The other relevant input comes from the
[D3D12_RAYTRACING_PIPELINE_CONFIG](state-objects.md#d3d12_raytracing_pipeline_config)
subobject in the pipeline state: **MaxTraceRecursionDepth**.

Using these values, considering the raytracing shader call stack
construction diagram above, and arbitrarily estimating callable shaders
to be called 2 levels deep per shader stage, the default stack size
calculation becomes:

```text
DefaultPipelineStackSizeInBytes =
  RGSMax
  + max( CHSMax, MSMax, ISMax+AHSMax ) * min( 1, MaxTraceRecursionDepth )
  + max( CHSMax, MSMax ) * max( MaxTraceRecursionDepth - 1, 0 )
  + 2 * CSMax // if CS aren't used, this term will just be 0.
              // 2 is a completely arbitrary choice

  // Observe that ISMax and AHSMax are only counted once, which results in
  // the split clauses involving MaxTraceRecursionDepth. Intersection and
  // anyhit shaders can't recurse.
```

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-stack-cases:0:authored:migration-4f1142f701b23d6c-0 -->The default-stack expression is mathematical: at recursion depth zero, `max(MaxTraceRecursionDepth - 1, 0)` is zero, not an unsigned underflow.<!-- d3d12-review-inline:end:raytracing-pipelines:N-stack-cases:0:authored:migration-4f1142f701b23d6c-0 --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-stack-cases:2:authored:migration-778e183dfd9ef5ff-0 -->The `ISMax + AHSMax` contribution accounts for an intersection shader suspended while its any-hit shader runs. Callable nesting beyond the default assumption requires an adequate explicit budget even at ray recursion depth zero.<!-- d3d12-review-inline:end:raytracing-pipelines:N-stack-cases:2:authored:migration-778e183dfd9ef5ff-0 --></ins>

<a id="pipeline-stack-limit-behavior"></a>

### Pipeline stack limit behavior

If making a call exceeds the declared stack size the device goes into
removed state, similar to ray recursion overflow.

<a id="default-stack-boundary-cases-and-incremental-addition"></a>

### Stack size after incremental addition

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-stack-cases:3:authored:migration-7f05747e730aa67b-0 -->A state object created by [AddToStateObject](state-objects.md#id3d12device7addtostateobject) inherits the stack setting of the existing state object it extends. The stack size is not recomputed for the newly added shaders.<!-- d3d12-review-inline:end:raytracing-pipelines:N-stack-cases:3:authored:migration-7f05747e730aa67b-0 --></ins>

<a id="id3d12stateobjectpropertiesgetshaderstacksize"></a>

## ID3D12StateObjectProperties::GetShaderStackSize

<a id="id3d12stateobjectpropertiesgetshaderstacksize-declaration"></a>

### Declaration

```cpp
UINT64 GetShaderStackSize(LPCWSTR pExportName);
```

<a id="id3d12stateobjectpropertiesgetshaderstacksize-behavior"></a>

### Behavior

Retrieve the amount of stack memory required to invoke a raytracing
shader in HLSL. Even ray generation shaders may return nonzero despite
being at the bottom of the stack. See [Pipeline stack](#pipeline-stack). This only needs to be called if the app wants to configure
stack size via [SetPipelineStackSize()](#id3d12stateobjectpropertiessetpipelinestacksize) rather
than relying on the conservative default size.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:849:modified:prose -->The application can query shader stack sizes only on collections and raytracing pipeline state objects. For [ray generation](#ray-generation-shaders), [miss](#miss-shaders) and [callable](#callable-shaders) shaders, specify the shader export name.

For a [hit group](#hit-groups), query each [intersection](#intersection-shaders---procedural-primitive-geometry), [any hit](#any-hit-shaders) or [closest hit](#closest-hit-shaders) shader separately. The hit group can affect compilation and each shader can require a different stack size.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:849:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:architecture:4:authored:get_shader -->See [`PFND3D12DDI_GET_SHADER_STACK_SIZE_0054`](state-objects.md#pfnd3d12ddi_get_shader_stack_size_0054).<!-- d3d12-review-inline:end:raytracing-pipelines:architecture:4:authored:get_shader --></ins>

### Parameters

`pExportName`

Shader entrypoint in the state object for which to retrieve stack size. For hit groups, an individual shader within the hit group must be specified as follows: "hitGroupName::shaderType", where hitGroupName is the entrypoint name for the hit group and shaderType is one of: intersection, closesthit or anyhit (all case sensitive). E.g. "myTreeLeafHitGroup::anyhit"

### Return values

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:871:modified:prose -->The method returns the stack size in bytes. It returns `0xffffffff` if the shader is unknown, is not fully resolved in the state object or has no applicable stack size, as for a [hit group](#hit-groups) queried by itself. The 32-bit sentinel makes invalid results detectable when adding stack sizes in `UINT64`. See [SetPipelineStackSize](#id3d12stateobjectpropertiessetpipelinestacksize).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:871:modified:prose --></ins>

<a id="id3d12stateobjectpropertiesgetpipelinestacksize"></a>

## ID3D12StateObjectProperties::GetPipelineStackSize

<a id="id3d12stateobjectpropertiesgetpipelinestacksize-declaration"></a>

### Declaration

```cpp
UINT64 GetPipelineStackSize();
```

<a id="id3d12stateobjectpropertiesgetpipelinestacksize-behavior"></a>

### Behavior

Retrieve the current pipeline stack size. See [Pipeline stack](#pipeline-stack).

This call and [SetPipelineStackSize()](#id3d12stateobjectpropertiessetpipelinestacksize) are not re-entrant. This means if
calling either or both from separate threads, the app must
synchronize on its own.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:architecture:5:authored:get_pipeline -->See [`PFND3D12DDI_GET_PIPELINE_STACK_SIZE_0054`](state-objects.md#pfnd3d12ddi_get_pipeline_stack_size_0054).<!-- d3d12-review-inline:end:raytracing-pipelines:architecture:5:authored:get_pipeline --></ins>

### Return values

Current pipeline stack size in bytes.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:899:modified:prose -->Calling this method on a collection or any other state object that is not a raytracing pipeline is invalid. The method returns `UINT32_MAX` promoted to `UINT64` (`0x00000000ffffffff`) in that case. Adding this sentinel to ordinary stack sizes in `UINT64` produces a value that [SetPipelineStackSize](#id3d12stateobjectpropertiessetpipelinestacksize) rejects, whereas adding `UINT64_MAX` could wrap to a small value.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:899:modified:prose --></ins>

<a id="id3d12stateobjectpropertiessetpipelinestacksize"></a>

## ID3D12StateObjectProperties::SetPipelineStackSize

<a id="id3d12stateobjectpropertiessetpipelinestacksize-declaration"></a>

### Declaration

```cpp
void SetPipelineStackSize(UINT64 PipelineStackSizeInBytes);
```

<a id="setpipelinestacksize-return-values"></a>
<a id="id3d12stateobjectpropertiessetpipelinestacksize-behavior"></a>

### Behavior

Set the current pipeline stack size. See [Pipeline stack](#pipeline-stack). This method may optionally be called for a raytracing
pipeline state.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-api-SetPipelineStackSize:1 -->This call is not re-entrant with [GetPipelineStackSize()](#id3d12stateobjectpropertiesgetpipelinestacksize) or any
use of raytracing pipeline state objects, such as via
[DispatchRays()](#id3d12graphicscommandlist4dispatchrays). This means if
calling any of these from separate threads, the app must synchronize
on its own. At time of recording on command list, any given [DispatchRays()](#id3d12graphicscommandlist4dispatchrays) call or [ExecuteIndirect()](indirect-execution.md#id3d12graphicscommandlistexecuteindirect) call uses the most recent stack size setting. Similarly [GetPipelineStackSize()](#id3d12stateobjectpropertiesgetpipelinestacksize) call always returns the
most recent stack size setting.<!-- d3d12-review-inline:end:raytracing-pipelines:R-api-SetPipelineStackSize:1 --></ins>

The runtime drops calls to state objects other than raytracing pipelines
(such as collections).

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:architecture:6:authored:set_pipeline -->See [`PFND3D12DDI_SET_PIPELINE_STACK_SIZE_0054`](state-objects.md#pfnd3d12ddi_set_pipeline_stack_size_0054).<!-- d3d12-review-inline:end:raytracing-pipelines:architecture:6:authored:set_pipeline --></ins>

### Parameters

`PipelineStackSizeInBytes`

Stack size in bytes to use during pipeline execution for each shader thread (of which there can be many thousands in flight on the GPU).

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:939:modified:prose -->If the value is at least `0xffffffff`, the runtime drops the call and the debug layer reports an error. The previously set stack size or the default remains in effect. This check catches sums that include an invalid result from [GetShaderStackSize](#id3d12stateobjectpropertiesgetshaderstacksize).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:939:modified:prose --></ins>

<a id="id3d12graphicscommandlist4dispatchrays"></a>

## ID3D12GraphicsCommandList4::DispatchRays

<a id="id3d12graphicscommandlist4dispatchrays-declaration"></a>

### Declaration

```cpp
void DispatchRays(const D3D12_DISPATCH_RAYS_DESC* pDesc);
```

<a id="id3d12graphicscommandlist4dispatchrays-behavior"></a>

### Behavior

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:709:modified:prose -->`DispatchRays` launches a grid of ray generation shader threads. See [supported command list types](execution.md#list-types-dispatch). Behavior is undefined if the command list has no raytracing pipeline state or if `Width * Height * Depth` exceeds `2^30`.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:709:modified:prose --></ins>

If any grid dimension is 0, no threads are launched.

### Parameters

[`pDesc`](#d3d12_dispatch_rays_desc)

Description of the ray dispatch.

<a id="dispatchrays-return-values"></a>

<a id="dispatchrays-recording-and-validation"></a>

### Recording requirements

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-dispatch-context:0:authored:migration-f0044f87b3c7e356-0 -->See [command list recording errors](execution.md#close). `DispatchRays` is forbidden inside an open render pass, whether direct or issued by `ExecuteIndirect`. See the [render pass operation surface](output-merger.md#render-pass-operation-surface).<!-- d3d12-review-inline:end:raytracing-pipelines:N-dispatch-context:0:authored:migration-f0044f87b3c7e356-0 --></ins>

<a id="dispatchrays-debug-layer"></a>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:739:modified:prose -->The debug layer checks for a null `pDesc`, unsupported raytracing, missing or mismatched pipeline state, and a null or misaligned ray generation record address. It checks GPU address ranges and resource references. For each miss, hit group or callable shader table with a nonzero base address, it checks 64-byte base alignment and 32-byte stride alignment. If the stride is nonzero, it also checks that `SizeInBytes` is a multiple of the stride.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:739:modified:prose --></ins>

<a id="shader-table-access"></a>

### Shader table access and synchronization

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:745:modified:prose -->The GPU reads the ray generation record and shader tables as buffer shader resources. With enhanced barriers, the consumer access is `D3D12_BARRIER_ACCESS_SHADER_RESOURCE` and the execution scope is `D3D12_BARRIER_SYNC_RAYTRACING`. See [barrier access](synchronization.md#barrier-access) and [synchronization scopes](synchronization.md#barrier-sync).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:745:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:747:modified:prose -->With legacy barriers, memory for the ray generation record and shader tables must be in `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`. See [Model interoperation](synchronization.md#model-interoperation).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:747:modified:prose --></ins>

<a id="d3d12_dispatch_rays_desc"></a>

### D3D12_DISPATCH_RAYS_DESC

```cpp
typedef struct D3D12_DISPATCH_RAYS_DESC
{
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE RayGenerationShaderRecord;
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE MissShaderTable;
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE HitGroupTable;
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE CallableShaderTable;
    UINT Width;
    UINT Height;
    UINT Depth;
} D3D12_DISPATCH_RAYS_DESC;
```

#### Members

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:766:modified:prose -->The start address of the ray generation record and each shader table must be aligned to 64 bytes ([D3D12_RAYTRACING_SHADER_TABLE_BYTE_ALIGNMENT](#constants)). For the miss, hit group and callable shader tables, `StrideInBytes` must be a multiple of 32 bytes ([D3D12_RAYTRACING_SHADER_RECORD_BYTE_ALIGNMENT](#constants)) in the range 0 through 4096 bytes. See [Shader record stride](#shader-record-stride) and [Shader table access and synchronization](#shader-table-access).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:766:modified:prose --></ins>

| Member | Definition |
| --- | --- |
| [`RayGenerationShaderRecord`](#d3d12_gpu_virtual_address_range) | [Shader record](#shader-record) for the [ray generation shader](#ray-generation-shaders). |
| [`MissShaderTable`](#d3d12_gpu_virtual_address_range_and_stride) | [Shader table](#shader-tables) for [miss shaders](#miss-shaders). |
| [`HitGroupTable`](#d3d12_gpu_virtual_address_range_and_stride) | [Shader table](#shader-tables) for [hit groups](#hit-groups). |
| [`CallableShaderTable`](#d3d12_gpu_virtual_address_range_and_stride) | [Shader table](#shader-tables) for [callable shaders](#callable-shaders). |
| `Width` | Width of the ray generation shader thread grid. |
| `Height` | Height of the ray generation shader thread grid. |
| `Depth` | Depth of the ray generation shader thread grid. |

<a id="d3d12_gpu_virtual_address_range"></a>

### D3D12_GPU_VIRTUAL_ADDRESS_RANGE

```cpp
typedef struct D3D12_GPU_VIRTUAL_ADDRESS_RANGE
{
    D3D12_GPU_VIRTUAL_ADDRESS StartAddress;
    UINT64 SizeInBytes;
} D3D12_GPU_VIRTUAL_ADDRESS_RANGE;
```

#### Members

Member                              | Definition
---------                           | ----------
`StartAddress` | Beginning of a GPU virtual address range.
`SizeInBytes` | Size of a GPU virtual address range.

<a id="d3d12_gpu_virtual_address_range_and_stride"></a>

### D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE

```cpp
typedef struct D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE
{
    D3D12_GPU_VIRTUAL_ADDRESS StartAddress;
    UINT64 SizeInBytes;
    UINT64 StrideInBytes;
} D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE;
```

#### Members

Member                              | Definition
---------                           | ----------
`StartAddress` | Beginning of a GPU virtual address range.
`SizeInBytes` | Size of a GPU virtual address range.
`StrideInBytes` | Record indexing stride within the memory range.

<a id="indirect-dispatch"></a>

## Indirect dispatch

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:N-indirect:0:authored:migration-8ff6dd99e017dfa1-0 -->The [indirect argument layout](indirect-execution.md#argument-records) defines the 104-byte `D3D12_DISPATCH_RAYS_DESC` indirect payload, including its four trailing padding bytes and the absence of implicit interargument padding.<!-- d3d12-review-inline:end:raytracing-pipelines:N-indirect:0:authored:migration-8ff6dd99e017dfa1-0 --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:architecture:3:modified:indirect -->See [Ray dispatch arguments](indirect-execution.md#ray-arguments) for the restriction on modifying shader tables referenced by the same `ExecuteIndirect` call.<!-- d3d12-review-inline:end:raytracing-pipelines:architecture:3:modified:indirect --></ins>

<a id="shader-limitations-resulting-from-independence"></a>

## Shader limitations resulting from independence

Given that raytracing shader invocations are all independent of each
other, features within shaders that explicitly rely on cross-shader
communication are not allowed, with the exception of Wave Intrinsics
described further below. Examples of features not available to shaders
during raytracing: 2x2 shader invocation based derivatives (available in
pixel shaders), thread execution syncing (available in compute).

<a id="wave-intrinsics"></a>

### Wave Intrinsics

Wave intrinsics are allowed in raytracing shaders, with the intent
that they are for tools (PIX) logging. That said, applications are also
not blocked from using wave intrinsics in case they might find safe use.

Implementations may repack threads at certain (well defined) points in
raytracing shader execution such as calls to [TraceRay()](#traceray). As
such, the results of wave intrinsics called within a shader are valid
only until a potential thread repacking point is encountered in program
execution order. Wave intrinsics have scopes of validity that are
bounded by repacking points as well as the start/end of the shader.

Repacking points that bound wave intrinsic scope:

- [CallShader()](#callshader)

- [TraceRay()](#traceray)

- [ReportHit()](#reporthit)

Other intrinsics that result in a bound due to ending the shader
invocation:

- [IgnoreHit()](#ignorehit)

- [AcceptHitAndEndSearch()](#accepthitandendsearch)

Note that use of [RayQuery](ray-traversal.md#rayquery) objects for inline raytracing
does not count as a repacking point.

When [Shader Execution Reordering](#shader-execution-reordering) is supported
see [reorder points](#reorder-points).

<a id="execution-and-memory-ordering"></a>

## Execution and memory ordering

When [TraceRay()](#traceray) or [CallShader()](#callshader) are called, any resulting shader invocations complete by the time the call returns.

Memory operations (stores, atomics) performed by the caller can be guaranteed to be visible to the callee with a `DeviceMemoryBarrier()` in the caller after writes.  The UAV must be declared `[globallycoherent]`. Input payload/parameter data is passed to callees by-value so does not require a barrier.

Memory operations performed by the callee can similarly be guaranteed to be visible to the caller (and any subsequent calls made by the caller) with similar UAV declaration and writes followed by memory barrier in the writing shader.  Output payload/parameter data is returned to the caller by-value so does not require a barrier.

Also see [Reorder points](#reorder-points) and [Reorder points - memory coherence and visibility](#reorder-points---memory-coherence-and-visibility).

<a id="shader-execution-reordering"></a>

## Shader Execution Reordering

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:1771:modified:prose -->[TraceRay](#traceray) combines traversal, intersection testing and any hit shading with closest hit or miss shading. Implementations can schedule the work triggered by `TraceRay` and [CallShader](#callshader) dynamically, but neither intrinsic lets the application choose when to regroup threads.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:1771:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:1784:modified:prose -->Shader Execution Reordering (SER) provides the HLSL built-in intrinsic [MaybeReorderThread](#maybereorderthread) to request reordering of work across the GPU for improved execution and data coherence.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:1784:modified:prose --></ins>
<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:W-SER-separation:0 -->[HitObject](#hitobject) allows separation of traversal,<!-- d3d12-review-inline:end:raytracing-pipelines:W-SER-separation:0 --></ins>
anyhit shading and intersection testing from closesthit and miss shading.

`HitObject` and `MaybeReorderThread` can be combined to improve coherence for
closesthit and miss shader execution in a controlled manner.
Applications can control coherence based on hit properties,
ray generation state, ray payload, or any combination thereof. Applications can
maximize performance by considering coherence for both hit and miss shading as
well as subsequent control flow and data access patterns inside the
raygeneration shader.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:E-ser-flexibility:0:modified:opus-application -->First, common code, such as vertex fetch and interpolation, need not be
duplicated in all closesthit shaders. Common code can simply be part of the
raygeneration shader and execute before closesthit shading. Second, simple
visibility rays need not invoke hit shaders in order to access basic
information about the hit, such as the distance to the closest hit.<!-- d3d12-review-inline:end:raytracing-pipelines:E-ser-flexibility:0:modified:opus-application --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:architecture:12:modified:conversion -->Finally, a ray generation shader can use [HitObject::FromRayQuery](#hitobject-fromrayquery) to convert a committed [RayQuery](ray-traversal.md#rayquery) hit for [MaybeReorderThread](#maybereorderthread). To invoke closest hit shading, first bind the hit to a shader table entry with [SetShaderTableIndex](#hitobject-setshadertableindex). With no committed hit, `FromRayQuery` returns a NOP object. Use [HitObject::MakeMiss](#hitobject-makemiss) to construct a miss explicitly.<!-- d3d12-review-inline:end:raytracing-pipelines:architecture:12:modified:conversion --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:W-SER-namespace:0:modified:current-namespace -->SER types and intrinsics are in `namespace dx`.<!-- d3d12-review-inline:end:raytracing-pipelines:W-SER-namespace:0:modified:current-namespace --></ins>
For the sake of legibility, this document only qualifies the namespace
explicitly in the definition of [HitObject](#hitobject) and its members. An implicit `using namespace dx` is assumed
elsewhere, such as code examples.

<a id="maybereorderthread-example-1"></a>
<a id="maybereorderthread-and-invoke-example-8-back-to-back-calls"></a>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:raygen -->In a ray generation shader, the following sequence is functionally equivalent to a [TraceRay](#traceray) call:<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:raygen --></ins>

```hlsl
HitObject Hit = HitObject::TraceRay( ..., Payload );
MaybeReorderThread( Hit );
HitObject::Invoke( Hit, Payload );
```

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:1825:modified:prose -->`HitObject::TraceRay` stores the result of traversal, intersection testing and any hit shading in `Hit`. [MaybeReorderThread](#maybereorderthread) requests reordering based on `Hit`. [HitObject::Invoke](#hitobject-invoke) then invokes closest hit or miss shading.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:1825:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:performance -->Some architectures can recognize the back-to-back calls as a single reorder point, reducing call overhead. Add intervening logic only when necessary. See [Reorder points](#reorder-points).<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:performance --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:hint-overload -->The application can query information about the hit to supply a [coherence hint alongside the hit object](#maybereorderthread-with-hitobject-and-coherence-hint).<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:hint-overload --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:1834:modified:prose -->The caller can use the result of [HitObject::TraceRay](#hitobject-traceray) without calling [MaybeReorderThread](#maybereorderthread) or [HitObject::Invoke](#hitobject-invoke). Devices that perform no reordering must also support this use. See [SER Device Support](#ser-device-support).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:1834:modified:prose --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:1881:modified:prose -->The application can call [HitObject::TraceRay](#hitobject-traceray) and read the final `T` value with [HitObject::GetRayTCurrent](#hitobject-getraytcurrent). Omitting [HitObject::Invoke](#hitobject-invoke) skips closest hit or miss shading. The application can request reordering for subsequent work, as in the [unified shading example](#maybereorderthread-and-invoke-example-4-unified-shading).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:1881:modified:prose --></ins>

<a id="ser-device-support"></a>

### SER Device Support

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-shader-execution-reordering:5 -->Devices that support raytracing and Shader Model 6.9 must support SER, whether or not they support [D3D12_RAYTRACING_TIER_1_2](devices-and-capabilities.md#raytracing-tiers). That tier also requires SER.<!-- d3d12-review-inline:end:raytracing-pipelines:R-shader-execution-reordering:5 --></ins>

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:1848:modified:prose -->An implementation may leave threads in their original order. To determine whether a device actually reorders threads, query `ShaderExecutionReorderingActuallyReorders` in [D3D12_FEATURE_DATA_D3D12_OPTIONS22](devices-and-capabilities.md#d3d12_feature_data_d3d12_options22) with `CheckFeatureSupport`.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:1848:modified:prose --></ins>

```cpp
D3D12_FEATURE_DATA_D3D12_OPTIONS22 Options;
VERIFY_SUCCEEDED(pDevice->CheckFeatureSupport(
    D3D12_FEATURE_D3D12_OPTIONS22, &Options, sizeof(Options)));
if (!Options.ShaderExecutionReorderingActuallyReorders) {
    // Maybe app wants to do its own manual sorting.
    // Or maybe a developer just wants to double check what's happening
    // on a given device during development.
}
```

<a id="hitobject"></a>

## HitObject

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:1894:modified:prose -->A `HitObject` represents a hit, a miss or no operation (NOP).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:1894:modified:prose --></ins>

The `HitObject` has value semantics, so modifying one `HitObject` will not impact any other `HitObject` in the shader. A shader can have any number of active `HitObject`s at a time. Each `HitObject` will take up some hardware resources to hold information related to the hit or miss, including ray, intersection attributes and information about the shader to invoke. The size of a `HitObject` is unspecified, and thus considered intangible. As a consequence, `HitObject` cannot be stored in memory buffers, in groupshared memory, in ray payloads, or in intersection attributes. `HitObject` supports assignment (by-value copy) and can be passed as arguments to and returned from local inlined functions.

A `HitObject` is default-initialized to encode a NOP-HitObject (see [HitObject::MakeNop](#hitobject-makenop)). A NOP-HitObject can be used with [HitObject::Invoke](#hitobject-invoke) and [MaybeReorderThread](#maybereorderthread) but does not call shaders or provide additional information for reordering. Most accessors will return zero-initialized values for a NOP-HitObject.

<ins><!-- d3d12-review-inline:begin:ray-traversal:destination-20261218:0:modified:stages -->The `HitObject` type and related functions are available only in [shader stages that may call `TraceRay()`](#intrinsics).<!-- d3d12-review-inline:end:ray-traversal:destination-20261218:0:modified:stages --></ins>

|`HitObject` methods:|
|---------------------|
|[HitObject::TraceRay](#hitobject-traceray)|
|[HitObject::FromRayQuery](#hitobject-fromrayquery)|
|[HitObject::MakeMiss](#hitobject-makemiss)|
|[HitObject::MakeNop](#hitobject-makenop)|
|[HitObject::Invoke](#hitobject-invoke)|
|[HitObject::IsMiss](#hitobject-ismiss)|
|[HitObject::IsHit](#hitobject-ishit)|
|[HitObject::IsNop](#hitobject-isnop)|
|[HitObject::GetRayFlags](#hitobject-getrayflags)|
|[HitObject::GetRayTMin](#hitobject-getraytmin)|
|[HitObject::GetRayTCurrent](#hitobject-getraytcurrent)|
|[HitObject::GetWorldRayOrigin](#hitobject-getworldrayorigin)|
|[HitObject::GetWorldRayDirection](#hitobject-getworldraydirection)|
|[HitObject::GetObjectRayOrigin](#hitobject-getobjectrayorigin)|
|[HitObject::GetObjectRayDirection](#hitobject-getobjectraydirection)|
|[HitObject::GetObjectToWorld3x4](#hitobject-getobjecttoworld3x4)|
|[HitObject::GetObjectToWorld4x3](#hitobject-getobjecttoworld4x3)|
|[HitObject::GetWorldToObject3x4](#hitobject-getworldtoobject3x4)|
|[HitObject::GetWorldToObject4x3](#hitobject-getworldtoobject4x3)|
|[HitObject::GetInstanceIndex](#hitobject-getinstanceindex)|
|[HitObject::GetInstanceID](#hitobject-getinstanceid)|
|[HitObject::GetGeometryIndex](#hitobject-getgeometryindex)|
|[HitObject::GetPrimitiveIndex](#hitobject-getprimitiveindex)|
|[HitObject::GetHitKind](#hitobject-gethitkind)|
|<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:authored:hitobject-triangleobjectpositionsRow -->[HitObject::TriangleObjectPositions](#hitobject-triangleobjectpositions)<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:authored:hitobject-triangleobjectpositionsRow --></ins>|
|[HitObject::GetAttributes](#hitobject-getattributes)|
|[HitObject::GetShaderTableIndex](#hitobject-getshadertableindex)|
|[HitObject::SetShaderTableIndex](#hitobject-setshadertableindex)|
|[HitObject::LoadLocalRootTableConstant](#hitobject-loadlocalroottableconstant)|

<a id="hitobject-traceray"></a>

### HitObject TraceRay

Executes traversal (including anyhit and intersection shaders) and returns the resulting hit or miss information as a [HitObject](#hitobject). Unlike [TraceRay](#traceray), this does not execute closesthit or miss shaders. The resulting payload is not part of the [HitObject](#hitobject). See [payload access for separate traversal and shading calls](#hitobject-interaction-with-payload-access-qualifiers).

```hlsl
template<payload_t>
static dx::HitObject dx::HitObject::TraceRay(
    RaytracingAccelerationStructure AccelerationStructure,
    uint RayFlags,
    uint InstanceInclusionMask,
    uint RayContributionToHitGroupIndex,
    uint MultiplierForGeometryContributionToHitGroupIndex,
    uint MissShaderIndex,
    RayDesc Ray,
    inout payload_t Payload);
```

See [TraceRay](#traceray).

The returned [HitObject](#hitobject) will always encode a hit or a miss, i.e. it will never be a NOP-HitObject.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:behavior-ownership:2:modified:trace-limit -->The [ray recursion limit](#ray-recursion-limit) applies to this call.<!-- d3d12-review-inline:end:raytracing-pipelines:behavior-ownership:2:modified:trace-limit --></ins>

This function introduces a [reorder point](#reorder-points).

<a id="hitobject-fromrayquery"></a>

### HitObject FromRayQuery

Construct a [HitObject](#hitobject) representing the committed hit in a [RayQuery](ray-traversal.md#rayquery). It is not bound to a [shader table](#shader-tables) entry and behaves as NOP (no operation) if invoked. It can be used for reordering based on hit information. <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:query -->Use [SetShaderTableIndex](#hitobject-setshadertableindex) to bind the hit for shader invocation. If the query has [no committed hit](ray-traversal.md#stored-results) (`COMMITTED_NOTHING`), the result is a [NOP](#hitobject-makenop), not a miss.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:query --></ins>

An overload takes a user-defined hit kind and custom attributes associated with `COMMITTED_PROCEDURAL_PRIMITIVE_HIT`. It is ok to always use the overload, even for `COMMITTED_TRIANGLE_HIT`. For anything other than a procedural hit, the specified hit kind and attributes are ignored.

```hlsl
static dx::HitObject dx::HitObject::FromRayQuery(
    RayQuery Query);

template<attr_t>
static dx::HitObject dx::HitObject::FromRayQuery(
    RayQuery Query,
    uint CommittedCustomHitKind,
    attr_t CommittedCustomAttribs);
```

#### Parameters

[`Query`](ray-traversal.md#rayquery)

RayQuery from which the hit is created.

`CommittedCustomHitKind`

See the [`HitKind` parameter of ReportHit](#reporthit).

`CommittedCustomAttribs`

See the [`Attributes` parameter of ReportHit](#reporthit). If a closesthit shader is invoked from this `HitObject`, `attr_t` must match the attribute type of the closesthit shader.

The size of `attr_t` must not exceed `MaxAttributeSizeInBytes` specified in the [D3D12_RAYTRACING_SHADER_CONFIG](state-objects.md#d3d12_raytracing_shader_config).

<a id="hitobject-makemiss"></a>

### HitObject MakeMiss

Construct a [HitObject](#hitobject) representing a miss, without tracing a ray. It is legal to construct a [HitObject](#hitobject) that differs from the result that would be obtained by passing the same parameters to [HitObject::TraceRay](#hitobject-traceray), e.g. constructing a miss for a ray that would have hit some geometry if it were traced.

```hlsl
static dx::HitObject dx::HitObject::MakeMiss(
    uint RayFlags,
    uint MissShaderIndex,
    RayDesc Ray);
```
#### Parameters

`RayFlags`

Valid combination of Ray flags as specified by [TraceRay](#traceray). Only defined ray flags are propagated by the system.

`MissShaderIndex`

The miss shader index, used to calculate the address of the shader table record. The miss shader index must reference a valid shader table record. Only the least significant 16 bits of this value are used.

[`Ray`](ray-traversal.md#ray-description-structure)

[Ray](ray-traversal.md#ray-description-structure) for the miss.

<a id="hitobject-makenop"></a>

### HitObject MakeNop

Construct a NOP-HitObject (no operation) that represents neither a hit nor a miss. This is the same as a default-initialized [HitObject](#hitobject). NOP-HitObjects can be useful in certain scenarios when combined with [MaybeReorderThread](#maybereorderthread), e.g. when a thread wants to participate in reordering without executing a closesthit or miss shader.

```hlsl
static dx::HitObject dx::HitObject::MakeNop();
```

<a id="hitobject-invoke"></a>

### HitObject Invoke

Execute closesthit or miss shading for the hit or miss encapsulated in a [HitObject](#hitobject). The [HitObject](#hitobject) fully determines the system values accessible from the closesthit or miss shader. A NOP-HitObject or a `HitObject` constructed from a [RayQuery](ray-traversal.md#rayquery) without setting a shader table index will not invoke a shader and is effectively ignored.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:behavior-ownership:3:modified:invoke-limit -->Each `HitObject::Invoke` counts toward the [ray recursion limit](#ray-recursion-limit). The call leaves the `HitObject` unchanged, so the same object can be invoked multiple times.<!-- d3d12-review-inline:end:raytracing-pipelines:behavior-ownership:3:modified:invoke-limit --></ins>

This function introduces a [reorder point](#reorder-points).

```hlsl
template<payload_t>
static void dx::HitObject::Invoke(
    dx::HitObject Hit,
    inout payload_t Payload);
```

#### Parameters

[`Hit`](#hitobject)

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:invoke -->`HitObject` that encapsulates information about the closesthit or miss shader to be executed.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:invoke --></ins>

[`Payload`](#ray-payload-structure)

[inout] The ray payload. `payload_t` must match the type expected by the shader being invoked. See [payload access for separate traversal and shading calls](#hitobject-interaction-with-payload-access-qualifiers).

#### Payload compatibility

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2082:modified:prose -->It is legal to call [HitObject::TraceRay](#hitobject-traceray) with a different payload type than a subsequent [HitObject::Invoke](#hitobject-invoke). One use case for this is a pipeline with anyhit shaders that require only a small payload, combined with closesthit shaders that read inputs from a large payload. Payload Access Qualifiers can express this situation, but don't allow for as much optimization as using two different payloads with [HitObject](#hitobject) does. That is because anyhit would have to preserve the fields read by closesthit in the example above unnecessarily increasing register pressure on anyhit. Payload compatibility matters at runtime, not compile time. At runtime, the payload type passed to the calling [TraceRay](#traceray)/[HitObject::TraceRay](#hitobject-traceray)/[HitObject::Invoke](#hitobject-invoke) must match the payload type of the *invoked* shaders (only).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2082:modified:prose --></ins>

<a id="hitobject-ismiss"></a>

### HitObject IsMiss

```hlsl
bool dx::HitObject::IsMiss();
```

Returns `true` if the [HitObject](#hitobject) encodes a miss. If the `HitObject` encodes a hit or is a NOP-HitObject, returns `false`.

<a id="hitobject-ishit"></a>

### HitObject IsHit

```hlsl
bool dx::HitObject::IsHit();
```

Returns `true` if the [HitObject](#hitobject) encodes a hit. If the `HitObject` encodes a miss or is a NOP-HitObject, returns `false`.

<a id="hitobject-isnop"></a>

### HitObject IsNop

```hlsl
bool dx::HitObject::IsNop();
```

Returns `true` if the [HitObject](#hitobject) is a NOP-HitObject, otherwise returns `false`.

<a id="hitobject-getrayflags"></a>

### HitObject GetRayFlags

```hlsl
uint dx::HitObject::GetRayFlags();
```

Returns the ray flags associated with the hit object.

Returns 0 if the [HitObject](#hitobject) is a NOP-HitObject.

<a id="hitobject-getraytmin"></a>

### HitObject GetRayTMin

```hlsl
float dx::HitObject::GetRayTMin();
```

Returns the parametric starting point for the ray associated with the hit
object.

Returns 0 if the [HitObject](#hitobject) is a NOP-HitObject.

<a id="hitobject-getraytcurrent"></a>

### HitObject GetRayTCurrent

```hlsl
float dx::HitObject::GetRayTCurrent();
```

Returns the parametric ending point for the ray associated with the hit
object. For a miss, the ending point indicates the maximum initially specified.

Returns 0 if the [HitObject](#hitobject) is a NOP-HitObject.

<a id="hitobject-getworldrayorigin"></a>

### HitObject GetWorldRayOrigin

```hlsl
float3 dx::HitObject::GetWorldRayOrigin();
```

Returns the world-space origin for the ray associated with the hit object.

If the [HitObject](#hitobject) is a NOP-HitObject, all components of the returned `float3`
will be zero.

<a id="hitobject-getworldraydirection"></a>

### HitObject GetWorldRayDirection

```hlsl
float3 dx::HitObject::GetWorldRayDirection();
```

Returns the world-space direction for the ray associated with the hit object.

If the [HitObject](#hitobject) is a NOP-HitObject, all components of the returned `float3`
will be zero.

<a id="hitobject-getobjectrayorigin"></a>

### HitObject GetObjectRayOrigin

```hlsl
float3 dx::HitObject::GetObjectRayOrigin();
```

Returns the object-space origin for the ray associated with the hit object.

If the [HitObject](#hitobject) encodes a miss, returns the world ray origin.

If the [HitObject](#hitobject) is a NOP-HitObject, all components of the returned `float3`
will be zero.

<a id="hitobject-getobjectraydirection"></a>

### HitObject GetObjectRayDirection

```hlsl
float3 dx::HitObject::GetObjectRayDirection();
```

Returns the object-space direction for the ray associated with the hit object.

If the [HitObject](#hitobject) encodes a miss, returns the world ray direction.

If the [HitObject](#hitobject) is a NOP-HitObject, all components of the returned `float3`
will be zero.

<a id="hitobject-getobjecttoworld3x4"></a>

### HitObject GetObjectToWorld3x4

```hlsl
float3x4 dx::HitObject::GetObjectToWorld3x4();
```

Returns a matrix for transforming from object-space to world-space.

Returns an identity matrix if the `HitObject` does not encode a hit.

The only difference between this and [HitObject::GetObjectToWorld4x3](#hitobject-getobjecttoworld4x3) is the
matrix is transposed – use whichever is convenient.

<a id="hitobject-getobjecttoworld4x3"></a>

### HitObject GetObjectToWorld4x3

```hlsl
float4x3 dx::HitObject::GetObjectToWorld4x3();
```

Returns a matrix for transforming from object-space to world-space.

Returns an identity matrix if the `HitObject` does not encode a hit.

The only difference between this and [HitObject::GetObjectToWorld3x4](#hitobject-getobjecttoworld3x4) is
the matrix is transposed – use whichever is convenient.

<a id="hitobject-getworldtoobject3x4"></a>

### HitObject GetWorldToObject3x4

```hlsl
float3x4 dx::HitObject::GetWorldToObject3x4();
```

Returns a matrix for transforming from world-space to object-space.

Returns an identity matrix if the `HitObject` does not encode a hit.

The only difference between this and [HitObject::GetWorldToObject4x3](#hitobject-getworldtoobject4x3) is
the matrix is transposed – use whichever is convenient.

<a id="hitobject-getworldtoobject4x3"></a>

### HitObject GetWorldToObject4x3

```hlsl
float4x3 dx::HitObject::GetWorldToObject4x3();
```

Returns a matrix for transforming from world-space to object-space.

Returns an identity matrix if the `HitObject` does not encode a hit.

The only difference between this and <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-hitobject-getworldtoobject4x3:3:modified:source-a6890cb899d77136-0-0 -->[HitObject::GetWorldToObject3x4](#hitobject-getworldtoobject3x4)<!-- d3d12-review-inline:end:raytracing-pipelines:R-hitobject-getworldtoobject4x3:3:modified:source-a6890cb899d77136-0-0 --></ins> is
the matrix is transposed – use whichever is convenient.

<a id="hitobject-getinstanceindex"></a>

### HitObject GetInstanceIndex

```hlsl
uint dx::HitObject::GetInstanceIndex();
```

Returns the instance index of a hit.

Returns 0 if the [HitObject](#hitobject) does not encode a hit.

<a id="hitobject-getinstanceid"></a>

### HitObject GetInstanceID

```hlsl
uint dx::HitObject::GetInstanceID();
```

Returns the instance ID of a hit.

Returns 0 if the [HitObject](#hitobject) does not encode a hit.

<a id="hitobject-getgeometryindex"></a>

### HitObject GetGeometryIndex

```hlsl
uint dx::HitObject::GetGeometryIndex();
```

Returns the geometry index of a hit.

Returns 0 if the [HitObject](#hitobject) does not encode a hit.

<a id="hitobject-getprimitiveindex"></a>

### HitObject GetPrimitiveIndex

```hlsl
uint dx::HitObject::GetPrimitiveIndex();
```

Returns the primitive index of a hit.

Returns 0 if the [HitObject](#hitobject) does not encode a hit.

<a id="hitobject-gethitkind"></a>

### HitObject GetHitKind

```hlsl
uint dx::HitObject::GetHitKind();
```

Returns the hit kind of a hit. See [HitKind](#hitkind).

Returns 0 if the [HitObject](#hitobject) does not encode a hit.

<a id="hitobject-triangleobjectpositions"></a>

### HitObject TriangleObjectPositions

<!-- d3d12-review-context:begin:raytracing-pipelines:destination-20261218:0:modified:hitobject-triangleobjectpositionsDecl -->
> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

```hlsl
BuiltInTrianglePositions dx::HitObject::TriangleObjectPositions() const;
```
<!-- d3d12-review-context:end:raytracing-pipelines:destination-20261218:0:modified:hitobject-triangleobjectpositionsDecl -->

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:authored:hitobject-triangleobjectpositionsResult -->In SM6.10 and later, `HitObject::TriangleObjectPositions` returns the [object-space triangle positions](ray-traversal.md#triangle-object-space-positions) for the stored hit. Behavior is undefined unless [GetHitKind()](#hitobject-gethitkind) returns 254 or 255 and geometry data access is enabled for the triangle.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:authored:hitobject-triangleobjectpositionsResult --></ins>

<a id="hitobject-getattributes"></a>

### HitObject GetAttributes

```hlsl
template<attr_t>
void dx::HitObject::GetAttributes(out attr_t Attributes);
```

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-hitobject-getattributes:1:modified:migration-d308ac935279a255-0 -->Stores the attributes of a hit to `Attributes`.<!-- d3d12-review-inline:end:raytracing-pipelines:R-hitobject-getattributes:1:modified:migration-d308ac935279a255-0 --></ins> `attr_t` must match the committed attributes' type regardless of whether they were committed by an intersection shader, fixed function logic, or using [HitObject::FromRayQuery](#hitobject-fromrayquery).

If the `HitObject` does not encode a hit, <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-hitobject-getattributes:2 -->`Attributes` will be zero-initialized.<!-- d3d12-review-inline:end:raytracing-pipelines:R-hitobject-getattributes:2 --></ins> The size of `attr_t` must not exceed `MaxAttributeSizeInBytes` specified in the [D3D12_RAYTRACING_SHADER_CONFIG](state-objects.md#d3d12_raytracing_shader_config).

<a id="hitobject-getshadertableindex"></a>

### HitObject GetShaderTableIndex

```hlsl
uint dx::HitObject::GetShaderTableIndex();
```

Returns the index used for shader table lookups. If the [HitObject](#hitobject) encodes a hit, the index relates to the hit group table. If the [HitObject](#hitobject) encodes a miss, the index relates to the miss table. If the [HitObject](#hitobject) is a NOP-HitObject, or a `HitObject` constructed from a `RayQuery` without setting
a shader table index, the return value is zero.

<a id="hitobject-setshadertableindex"></a>

### HitObject SetShaderTableIndex

```hlsl
void dx::HitObject::SetShaderTableIndex(uint RecordIndex);
```

Sets the index used for shader table lookups.

#### Parameters

`RecordIndex`

The index into the hit or miss shader table. If the [HitObject](#hitobject) is a NOP-HitObject, the value is ignored.

If the `HitObject` encodes a hit, the index relates to the hit group table and only the bottom 28 bits are used:

```hlsl
HitGroupRecordAddress =
    D3D12_DISPATCH_RAYS_DESC.HitGroupTable.StartAddress + // from: DispatchRays()
    D3D12_DISPATCH_RAYS_DESC.HitGroupTable.StrideInBytes * // from: DispatchRays()
    HitGroupRecordIndex; // from shader: HitObject::SetShaderTableIndex(RecordIndex)
```

If the `HitObject` encodes a miss, the index relates to the miss table and only the least significant 16 bits are used:

```hlsl
MissRecordAddress =
    D3D12_DISPATCH_RAYS_DESC.MissShaderTable.StartAddress + // from: DispatchRays()
    D3D12_DISPATCH_RAYS_DESC.MissShaderTable.StrideInBytes * // from: DispatchRays()
    MissRecordIndex; // from shader: HitObject::SetShaderTableIndex(RecordIndex)
```

<a id="hitobject-loadlocalroottableconstant"></a>

### HitObject LoadLocalRootTableConstant

```hlsl
uint dx::HitObject::LoadLocalRootTableConstant(uint RootConstantOffsetInBytes);
```

Load a local root table constant from the shader table. The offset is specified from the start of the local root table arguments, after the shader identifier. This function is particularly convenient for applications to "peek" at material properties or flags stored in the shader table and use that information to augment reordering decisions before invoking a hit shader.

`RootConstantOffsetInBytes` must be a multiple of 4.

If the [HitObject](#hitobject) is a NOP-HitObject, or a `HitObject` constructed from a
`RayQuery` without setting a shader table index, the return value is zero.

<a id="maybereorderthread"></a>

## MaybeReorderThread

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2405:modified:prose -->`MaybeReorderThread` requests an ordering of GPU threads to improve coherence for subsequent work. Its arguments describe the desired ordering. For example, a path tracer can pass a [HitObject](#hitobject) to request that threads with nearby hits run together. See [SER Device Support](#ser-device-support).<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2405:modified:prose --></ins>

`MaybeReorderThread` is available only in shaders of type [raygeneration](#ray-generation-shader).

This function introduces a [reorder point](#reorder-points).

<a id="maybereorderthread-with-hitobject"></a>

### MaybeReorderThread with HitObject

This variant of [MaybeReorderThread](#maybereorderthread) <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:request2373 -->requests reordering of threads<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:request2373 --></ins> based on the information contained in a [HitObject](#hitobject).

It is implementation defined which [HitObject](#hitobject) properties are taken into
account when defining the ordering. For example, an implementation may decide
to order threads with respect to their hit group index, hit locations in
3d-space, or other factors.

[MaybeReorderThread](#maybereorderthread) may access both information about the instance in the
acceleration structure as well as the shader record at the shader table
offset contained in the [HitObject](#hitobject). The respective fields in the `HitObject`
must therefore represent valid instances and shader table offsets.
NOP-HitObjects are an exception; they do not contain information about a hit
or a miss, but are still legal inputs to `MaybeReorderThread`. Similarly, a
`HitObject` constructed from a [RayQuery](ray-traversal.md#rayquery) without setting a shader table
index is exempt from having a valid shader table record.

```hlsl
void dx::MaybeReorderThread( dx::HitObject Hit );
```

#### Parameters

[`Hit`](#hitobject)

[HitObject](#hitobject) that encapsulates the hit or miss according to which reordering should be performed.

<a id="maybereorderthread-with-coherence-hint"></a>

### MaybeReorderThread with coherence hint

This variant of [MaybeReorderThread](#maybereorderthread) <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:request2403 -->requests reordering of threads<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:request2403 --></ins> based on a generic
user-provided hint. Similarity of hint values should indicate expected
similarity of subsequent work being performed by threads. More significant
bits of the hint value are more important than less significant bits for
determining coherency. Specific scheduling behavior may vary by
implementation. The resolution of
the hint is implementation-specific. If an implementation cannot resolve all
values of `CoherenceHint`, it is free to ignore an arbitrary number of least
significant bits. The thread ordering resulting from this call may be
approximate.

```hlsl
void dx::MaybeReorderThread( uint CoherenceHint, uint NumCoherenceHintBitsFromLSB );
```

#### Parameters

`CoherenceHint`

User-defined value that determines the desired ordering of a thread relative to others.

`NumCoherenceHintBitsFromLSB`

Indicates how many of the least significant bits in `CoherenceHint` the implementation should try to take into account. Applications should set this to the lowest value required to represent all possible values of `CoherenceHint` (at the given `MaybeReorderThread` call site). All threads should provide the same value at a given call site to achieve best performance.

<a id="maybereorderthread-with-hitobject-and-coherence-hint"></a>

### MaybeReorderThread with HitObject and coherence hint

This variant of [MaybeReorderThread](#maybereorderthread) <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:request2432 -->requests reordering of threads<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:request2432 --></ins> based on the information contained in a [HitObject](#hitobject), supplemented by additional information expressed as a user-defined hint. The user-provided hint should mainly map properties that an implementation cannot infer from the [HitObject](#hitobject) itself. This can represent material- or other application-specific behavior. Examples include stochastic behavior such as loop termination by russian roulette in path tracing, or a material specific trait that is handled in a branch within a closesthit shader.

An implementation should attempt to group threads both by information in the [HitObject](#hitobject) and by information in the coherence hint. The details of how this information is combined for reordering is implementation specific, but implementations should generally prioritize the hit group specified in the [HitObject](#hitobject) higher than the coherence hint. This lets applications use the coherence hint to reduce divergence from important branches within closesthit shaders, like the aforementioned material traits.

Note that the number of coherence hint bits that the implementation actually
honors can be smaller in this overload of `MaybeReorderThread` compared to the one
<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-maybereorderthread-with-hitobject-and-coherence-hint:2:modified:migration-50ec9ca5c3a1bb01-0 -->described in<!-- d3d12-review-inline:end:raytracing-pipelines:R-maybereorderthread-with-hitobject-and-coherence-hint:2:modified:migration-50ec9ca5c3a1bb01-0 --></ins> [MaybeReorderThread with coherence hint](#maybereorderthread-with-coherence-hint).

```hlsl
void dx::MaybeReorderThread(
  dx::HitObject Hit,
  uint CoherenceHint,
  uint NumCoherenceHintBitsFromLSB );
```

#### Parameters

[`Hit`](#hitobject)

[HitObject](#hitobject) that encapsulates the hit or miss according to which reordering should be performed.

`CoherenceHint`

User-defined value that determines the desired ordering of a thread relative to others.

`NumCoherenceHintBitsFromLSB`

Indicates how many of the least significant bits in `CoherenceHint` the implementation should try to take into account. Applications should set this to the lowest value required to represent all possible values of `CoherenceHint` (at the given `MaybeReorderThread` call site). All threads should provide the same value at a given call site to achieve best performance.

<a id="reorder-points"></a>

## Reorder points

The [Wave Intrinsics](#wave-intrinsics) section defines _repacking points_ at [TraceRay](#traceray), [CallShader](#callshader) and [ReportHit](#reporthit). [Shader Execution Reordering](#shader-execution-reordering) takes this concept further and refers to it as  _reorder points_.

A reorder point is a point in the control flow of a shader or sequence of
shaders where the system may arbitrarily change the physical arrangement of
threads executing on the GPU, usually with the goal of increasing coherence.
That is, the system may choose to migrate thread contexts that arrive at a
reorder point to different processors, different waves or groups, or indices
within waves or groups. Such migrations can be visible to the application if
the application queries certain system state, such as group or thread IDs,
wave lane indices, ballots, etc.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:W-reorder-list:0 -->Reorder points occur at the following calls and shader transitions:<!-- d3d12-review-inline:end:raytracing-pipelines:W-reorder-list:0 --></ins>

- [TraceRay](#traceray): transitions to and from `anyhit`, `intersection`, `closesthit`, and `miss` shaders. In the case of multiple `anyhit` or `intersection` shader invocations, each shader stage transition is a separate reorder point.
- [CallShader](#callshader): transitions to and from the `callable` shader.
- <ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:authored:repack -->[ReportHit](#reporthit): the [repacking rule](#wave-intrinsics) applies during both `TraceRay` and `HitObject::TraceRay`, including transitions between `intersection` and `anyhit` shaders.<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:authored:repack --></ins>
- [HitObject::TraceRay](#hitobject-traceray): transitions to and from `anyhit` and `intersection` shaders. In the case of multiple `anyhit` or `intersection` shader invocations, each shader stage transition is a separate reorder point.
- [HitObject::Invoke](#hitobject-invoke): transitions to and from `closesthit` and `miss` shaders. Constitutes a reorder point even in cases where no shader is invoked.
- [MaybeReorderThread](#maybereorderthread): the `MaybeReorderThread` call site.

[`MaybeReorderThread`](#maybereorderthread) stands out as it explicitly separates reordering from a
transition between shader stages, thus, it allows applications to (carefully)
choose the most effective reorder locations given a specific workload. The
combination of [HitObject](#hitobject) and coherence hints provides additional control
over the reordering itself. These characteristics make `MaybeReorderThread` a
versatile tool for improving performance in a variety of workloads that suffer
from divergent execution or data access.

Similar to [TraceRay](#traceray) and [CallShader](#callshader), the behavior of the actual reorder
operation at any reorder point is implementation specific. An implementation
may, for instance, not reorder at all, reorder within some local domain
(threads on a local processor), reorder only within a certain time window,
reorder globally across the entire GPU and the entire dispatch, or any
variation thereof. The general target is for implementations to make a _best
effort_ to extract as much coherence as possible, while keeping the overhead
of reordering low enough to be practical for use in typical raytracing
scenarios.

While it is understood that reordering at `TraceRay` and `CallShader` is done
at the discretion of the driver, [HitObject::TraceRay](#hitobject-traceray) and [HitObject::Invoke](#hitobject-invoke)
are intended to be used in conjunction with [MaybeReorderThread](#maybereorderthread).
Reordering at `HitObject::TraceRay` and `HitObject::Invoke` is permitted but the
driver should minimize its efforts to reorder for hit coherence and instead
prioritize reordering through `MaybeReorderThread`.

Some implementations may achieve best performance when `HitObject::TraceRay`,
`MaybeReorderThread`, and `HitObject::Invoke` are called back-to-back.
This case is semantically equivalent to [TraceRay](#traceray) but with defined
reordering characteristics.
The back-to-back combination of `MaybeReorderThread` and `HitObject::Invoke` may
similarly see a performance benefit on some implementations.

For performance reasons, it is crucial that the DXIL-generating compiler does
not move non-uniform resource access across reorder points in general, and across
`MaybeReorderThread` in particular. It should be assumed that the shader will perform
the access where coherence is maximized.

### MaybeReorderThread divergence behavior

An implementation may only reorder threads whose control flow arrives at a
reorder point. Threads that do not arrive at a reorder point are guaranteed to
not migrate, even if neighboring threads in the same wave do migrate.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:R-reorder-points:11 -->From the physical wave's point of view, an implementation may remove, replace,
or do nothing with threads that arrive at a reorder point. It is also legal for
an implementation to replace threads that were inactive at the start of the
wave or those that exited the shader during execution, as long as any remaining
thread reaches a reorder point. This may indirectly affect threads that
conditionally did not invoke a reorder point, as illustrated in the following
pseudocode (the scalar mask variables abbreviate the `uint4` result of `WaveActiveBallot`):<!-- d3d12-review-inline:end:raytracing-pipelines:R-reorder-points:11 --></ins>

```hlsl
int MyFunc(int coherenceCoord)
{
    int A = WaveActiveBallot(true);
    if (WaveIsFirstLane())
        MaybeReorderThread(coherenceCoord, 32);
    int B = WaveActiveBallot(true);
    return A - B;
}
```

In this example, a number of different things could happen:
- If the implementation does not honor [MaybeReorderThread](#maybereorderthread) at all, the function
will most likely return zero, as the set of threads before and after the
conditional reorder would be the same.
- If the implementation reorders threads invoking `MaybeReorderThread` but does not
replace them, B will likely be less than A for threads not invoking
`MaybeReorderThread`, while the reordered threads will likely resume execution with
a newly formed full wave, thereby obtaining `A <= B`.
- If the implementation replaces threads in a wave, the threads not
participating in the reorder may possibly be joined by more threads than were
removed from the wave, again observing `A <= B`.

<a id="reorder-points---memory-coherence-and-visibility"></a>

### Reorder points - memory coherence and visibility

Due to the existence of non-coherent caches on most modern GPUs, an
application must take special care when communicating information across
reorder points through memory (UAVs). [Shader Execution Reordering](#shader-execution-reordering) adds a
coherence scope for communication between reorder points within the same
dispatch index, as follows:
- A `[reordercoherent]` storage class for UAVs.
- A `REORDER_SCOPE = 0x8` member in the `SEMANTIC_FLAG` enum for use in barriers.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:scope -->To use this scope when a non-atomic UAV read consumes a store or atomic operation across a reorder point at the same dispatch index, both steps are required:<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:scope --></ins>
1. The UAV must be declared `[reordercoherent]`.
2. The UAV writer must issue a `Barrier(UAV_MEMORY, REORDER_SCOPE)` between the write and the reorder point.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:destination-20261218:0:modified:visibility -->This scope applies at any reorder point within a dispatch index. For example, a shader may read data it wrote before `MaybeReorderThread` or `TraceRay`, or a ray generation shader may read data written by the closest hit shader. For global visibility between caller and callee and the by-value payload and parameter rules, see [Execution and memory ordering](#execution-and-memory-ordering).<!-- d3d12-review-inline:end:raytracing-pipelines:destination-20261218:0:modified:visibility --></ins>

When communicating both between threads with different dispatch index and
across reorder points the reorder coherence scope is insufficient.
Instead, global coherency can be utilized as follows:
1. The UAV must be declared `[globallycoherent]`.
2. The UAV writer must issue a `DeviceMemoryBarrier` between the write and the
reorder point.

<a id="maybereorderthread-example-2"></a>

## MaybeReorderThread example: Coherence hints

The following pseudocode shows an example of reordering with [coherence hints](#maybereorderthread-with-coherence-hint) as it might be used in a simple path tracer.

<!-- d3d12-review-context:begin:raytracing-pipelines:editorial-20261218:2528:modified:prose -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

```hlsl
for( int bounceCount=0; ; bounceCount++ )
{
    // Trace the next ray
    HitObject hit = HitObject::TraceRay( ray, payload, ... );

    // Assume we have per-geometry albedo information stored in the Shader Table
    float albedo = asfloat( hit.LoadLocalRootTableConstant(0) );

    // Use the albedo information and current bounce count to estimate whether
    // we're likely to exit the loop after shading the current hit, and turn
    // that estimate into a coherence hint for reordering. Note that whether
    // this estimate is correct or not only affects performance, not
    // correctness.
    bool probablyFinished = russianRoulette(albedo) || bounceCount >= maxBounces;
    uint coherenceHints = probablyFinished ? 1 : 0;

    // Reorder based on the hit, while taking into account how likely we are to
    // exit the loop this round.
    MaybeReorderThread( hit, coherenceHints, 1 );

    // Invoke shading. Reordering may improve coherence.
    HitObject::Invoke( hit, payload );

    // Test whether the loop should actually exit, or whether we should compute
    // the next light bounce.
    if( payload.needsNextBounce && bounceCount < maxBounces )
        ray = sampleNextBounce( ... );
    else
        break;
}
```

<!-- d3d12-review-context:end:raytracing-pipelines:editorial-20261218:2528:modified:prose -->

<a id="maybereorderthread-example-3"></a>

## MaybeReorderThread example: NOP hit objects

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2566:modified:prose -->In this path tracer, threads that are about to leave the loop participate in reordering with NOP-HitObjects. Grouping these threads can improve coherence for work after the loop.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2566:modified:prose --></ins>

<!-- d3d12-review-context:begin:raytracing-pipelines:editorial-20261218:2568:modified:prose -->

> [!WARNING]
> **Mixed source and authored adaptation - human review pending.**

```hlsl
for( int bounceCount=0; ; bounceCount++ )
{
    HitObject hit;    // initialize to NOP-hitobject

    // Have threads conditionally participate in the next bounce depending on
    // loop iteration count and path throughput. Instead of having
    // non-participating threads break out of the loop here, we let them
    // participate in the reordering with a NOP-hitobject first.
    // This may group them together to execute the work after
    // the loop with higher coherence. Note that the values of 'bounceCount'
    // might differ between threads in a wave, because reordering may group
    // threads from different iteration counts together if their hit locations
    // are similar.
    if( bounceCount < MaxBounces && throughput > ThroughputThreshold )
    {
        // Trace the next ray
        hit = HitObject::TraceRay( ray, payload, ... );
    }

    // Reorder based on the ray hit. Some of the hit objects may be NOPs; these
    // may be grouped together. Note that ordering by the type of hitobject
    // (hit,miss,nop) can be expected to take precedence over ordering by the
    // shader ID represented by the hitobject. This is as opposed to coherence
    // hint bits, which have lower priority than the shader ID during
    // reordering.
    MaybeReorderThread( hit );

    // After requesting reordering, break non-participating threads out of the
    // loop.
    if( hit.IsNop() )
        break;

    // Execute shading and update path throughput.
    HitObject::Invoke( hit, payload );
    throughput *= payload.brdfValue;
}

// Assume significant work here that benefits from waves breaking out of the
// loop coherently.
<...>
```

<!-- d3d12-review-context:end:raytracing-pipelines:editorial-20261218:2568:modified:prose -->

<a id="separation-of-maybereorderthread-and-hitobject-invoke"></a>

## Separation of MaybeReorderThread and HitObject Invoke

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2742:modified:prose -->A ray generation shader can call [MaybeReorderThread](#maybereorderthread) without [HitObject::Invoke](#hitobject-invoke) when it performs shading inline. It can also call `HitObject::Invoke` without requesting reordering, for example when the shader is inexpensive or the work is already coherent.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2742:modified:prose --></ins>

Common hit processing can happen in the raygeneration shader with the
additional efficiency gains of hit coherence. Benefits include:
- Logic otherwise duplicated can be hoisted into the raygeneration shader
without a loss of hit coherence. This can reduce instruction cache pressure
and reduce compile times.
- Logic between `MaybeReorderThread` and `HitObject::Invoke` has access to the
full state of the raygeneration shader. It can access a large material stack
keeping track of surface boundaries, for example. This is difficult or
impossible to communicate through the payload.
- Modularity between the shader stages is improved by allowing hit shading to
focus on surface logic. Different raygeneration shaders, and different call
sites within a raygeneration shader, may want to vary how common logic is
implemented. E.g., on first bounce a shadow ray may be fired after performing
common light sampling. On a second bounce a shadow map lookup may be enough.

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2765:modified:prose -->If the implementation regroups threads for hit coherence, the resulting grouping persists until the next reorder point. Tools can report live state across `MaybeReorderThread` so that applications can reduce it on architectures where retaining that state is expensive.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2765:modified:prose --></ins>

<a id="maybereorderthread-and-invoke-example-1-common-computations-that-rely-on-large-raygen-state"></a>

### MaybeReorderThread and Invoke example 1: Common computations that rely on large raygen state

In this example, a large number of surface events are tracked in the ray generation shader.
Only the result is communicated to the invoked shader via the payload.

```hlsl
struct IorData
{
    float ior;
    uint id;
};

IorData iorList[16];
uint iorListSize = 0;

for( ... )
{
    HitObject hit = HitObject::TraceRay( ... );
    MaybeReorderThread( hit );

    IorData newEntry = LoadIorDataFromHit( hit );
    bool enter = hit.GetHitKind() == HIT_KIND_TRIANGLE_FRONT_FACE;

    payload.ior = UpdateIorList( newEntry, enter, iorList, iorListSize );

    HitObject::Invoke( hit, payload );
}
```

<a id="maybereorderthread-and-invoke-example-2-do-common-computations-with-hit-coherence"></a>

### MaybeReorderThread and Invoke example 2: Do common computations with hit coherence

In this example, common code runs in the raygeneration shader, after
the thread has been reordered for hit coherence.

```hlsl
hit = HitObject::TraceRay( ... );
MaybeReorderThread( hit );

payload.giData = GlobalIlluminationCacheLookup( hit );

HitObject::Invoke( hit, payload );
```

<a id="maybereorderthread-and-invoke-example-3-same-surface-shader-but-different-behaviour-in-raygen"></a>

### MaybeReorderThread and Invoke example 3: Same surface shader but different behaviour in raygen

This example demonstrates varying reordering behavior and shadow logic, despite
using the same shader code.

```hlsl
// Primary ray wants perfect shadows and does not need to explicitly
// reorder for hit coherence as it is coherent enough.
ray = GeneratePrimaryRay();
hit = HitObject::TraceRay( ... );
// NOTE: Although MaybeReorderThread is not explicitly invoked here,
// reordering can still occur at any reorder point based on
// driver-specific decisions.
RayDesc shadowRay = SampleShadow( hit );
payload.shadowTerm = HitObject::TraceRay( shadowRay ).IsHit() ? 0.0f : 1.0f;
HitObject::Invoke( hit, payload );

// Secondary ray is incoherent but does not need perfect shadows.
ray = ContinuePath( payload );
hit = HitObject::TraceRay( ... );
MaybeReorderThread( hit );
payload.shadowTerm = SampleShadowMap( hit );
HitObject::Invoke( hit, payload );
```

<a id="maybereorderthread-and-invoke-example-4-unified-shading"></a>

### MaybeReorderThread and Invoke example 4: Unified shading

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:editorial-20261218:2852:modified:prose -->The ray generation shader performs shading without invoking a closest hit or miss shader. Reordering can improve data coherence.<!-- d3d12-review-inline:end:raytracing-pipelines:editorial-20261218:2852:modified:prose --></ins>

```hlsl
hit = HitObject::TraceRay( ... );

MaybeReorderThread( hit );

// Do not call HitObject::Invoke. Shade in raygeneration.
```

<a id="maybereorderthread-and-invoke-example-5-coherently-break-render-loop-on-miss"></a>

### MaybeReorderThread and Invoke example 5: Coherently break render loop on miss

Executing the miss shader when not needed is unnecessarily inefficient
on some architectures. In this example, miss shader execution is skipped.

Note that behavior can vary. Other architectures may have better efficiency
when `HitObject::TraceRay`, `MaybeReorderThread` and `HitObject::Invoke` are
called back-to-back (see [Reorder Points](#reorder-points)).

```hlsl
for( ;; )
{
    hit = HitObject::TraceRay( ... );
    MaybeReorderThread( hit );

    if( hit.IsMiss() )
        break;

    HitObject::Invoke( hit, payload );
}
```

<a id="maybereorderthread-and-invoke-example-6-two-step-shading-single-reorder"></a>

### MaybeReorderThread and Invoke example 6: Two-step shading, single reorder

In this example, shading is performed in two steps.
The first step gathers material information, while the second step dispatches a common surface shader.
This approach can help reduce shader permutations.

```hlsl
hit = HitObject::TraceRay( ... );
MaybeReorderThread( hit );

// Gather surface parameters into payload, e.g., compute normal and albedo
// based on surface-specific functions and/or textures.
HitObject::Invoke( hit, payload );

// Alter the hit object to point to a unified surface shader.
hit.SetShaderTableIndex( payload.surfaceShaderIdx );

// Invoke unified surface shading. We are already hit-coherent so it is not
// worth explicitly reordering again.
// Reordering may still occur at any reorder point based on driver-specific
// decisions.
HitObject::Invoke( hit, payload );
```

<a id="maybereorderthread-and-invoke-example-7-live-state-optimization"></a>

### MaybeReorderThread and Invoke example 7: Live state optimization

In this example, logic is added to compress and uncompress part of the
payload across [MaybeReorderThread](#maybereorderthread).
This can make sense if live state is more expensive across `MaybeReorderThread`.

Some implementations may favor cases where [HitObject::TraceRay](#hitobject-traceray), `MaybeReorderThread`
and [HitObject::Invoke](#hitobject-invoke) are called back-to-back (see [Reorder Points](#reorder-points)),
so performance profiling is necessary.

```hlsl
hit = HitObject::TraceRay( ... );

uint compressedNormal = CompressNormal( payload.normal );
MaybeReorderThread( hit );
payload.normal = UncompressNormal( compressedNormal );

HitObject::Invoke( hit, payload );
```

<a id="constants"></a>

## Pipeline constants

```cpp
#define D3D12_RAYTRACING_MAX_ATTRIBUTE_SIZE_IN_BYTES 32

#define D3D12_RAYTRACING_SHADER_RECORD_BYTE_ALIGNMENT 32

#define D3D12_RAYTRACING_SHADER_TABLE_BYTE_ALIGNMENT 64

#define D3D12_RAYTRACING_MAX_DECLARABLE_TRACE_RECURSION_DEPTH 31

#define D3D12_SHADER_IDENTIFIER_SIZE_IN_BYTES 32
```

<a id="availability-and-driver-responsibilities"></a>

## Driver responsibilities

<a id="driver-dispatch"></a>

### Driver dispatch

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:architecture:10:authored:ranges -->See [GPU virtual address range declarations](acceleration-structures.md#data-and-operation-declarations) for `D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE` and `D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE`.<!-- d3d12-review-inline:end:raytracing-pipelines:architecture:10:authored:ranges --></ins>

```cpp
typedef struct D3D12DDIARG_DISPATCH_RAYS_0054
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE RayGenerationShaderRecord;
    D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE MissShaderTable;
    D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE HitGroupTable;
    D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE CallableShaderTable;
    UINT Width;
    UINT Height;
    UINT Depth;
} D3D12DDIARG_DISPATCH_RAYS_0054;
```

<a id="driver-current-ray-dispatch"></a>

#### PFND3D12DDI_DISPATCH_RAYS_0114

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:latest-table:0:modified:dispatchrays -->`D3D12DDI_COMMAND_LIST_FUNCS_3D_0114::pfnDispatchRays` implements [DispatchRays](#id3d12graphicscommandlist4dispatchrays) and uses the [runtime bypass](execution.md#work-command-handles) command list handle.<!-- d3d12-review-inline:end:raytracing-pipelines:latest-table:0:modified:dispatchrays --></ins>

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DISPATCH_RAYS_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, _In_ CONST D3D12DDIARG_DISPATCH_RAYS_0054* pArgs );
```

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:RD-cpu-gpu-inputs:0:authored:migration-3690e41a37092303-0 -->The driver consumes the dispatch description during recording and copies any values needed afterward.<!-- d3d12-review-inline:end:raytracing-pipelines:RD-cpu-gpu-inputs:0:authored:migration-3690e41a37092303-0 --></ins>

##### Parameters

<ins><!-- d3d12-review-inline:begin:raytracing-pipelines:ddi-parameters-PFND3D12DDI_DISPATCH_RAYS_0114:0:authored:reference-completion -->`hApiCommandList`

Runtime API command list handle.

`pArgs`

[in] Ray dispatch description.<!-- d3d12-review-inline:end:raytracing-pipelines:ddi-parameters-PFND3D12DDI_DISPATCH_RAYS_0114:0:authored:reference-completion --></ins>
