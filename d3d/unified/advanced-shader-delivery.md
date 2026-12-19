<a id="advanced-shader-delivery"></a>

# Advanced Shader Delivery

Advanced Shader Delivery lets an application use code compiled for its GPU before the application runs. The application still creates pipeline state objects (PSOs) and state objects using their creation descriptions. When the runtime finds compatible compiled code for an object, it can avoid compiling that code at creation time.

<a id="reference-material"></a>

## From creation inputs to compiled code

A [state object database (SODB)](state-object-databases-and-identity.md#database-inputs) stores creation descriptions, shader bytecode and the dependencies needed to reconstruct the objects. The [published database format](state-object-database-format.md) describes how these inputs are stored.

For each target adapter family and ABI version, the [offline compiler](offline-compilation.md) uses a GPU vendor's [compiler plugin](offline-compilation.md#compiler-plugin-foundation) to compile the objects. The compiler cache session stores the results in a precompiled shader database (PSDB). [Group keys and versions](offline-compilation.md#output-storage) associate revisions of the application's objects with compiled values.

## Installation and runtime use

During [installation](shader-cache-registration.md#installation-and-updates), the installer supplies the application's full executable path and application description to the [registration API](shader-cache-registration.md#registration-abi). Each [shader component](shader-cache-registration.md#catalog-identity) associates an installed SODB with the paths of any PSDBs available for its adapter families.

At device initialization, the runtime uses the executable path and adapter family to [look for the default component's PSDB path](runtime-cache-discovery.md#default-discovery). At object creation, the runtime can [look up compiled values](runtime-cache-discovery.md#compiled-value-lookup) in the [selected cache session](runtime-cache-discovery.md#psdb-selection). A compatible database can lack the values for a particular object.

[Application caches, cache controls, cached PSO blobs and pipeline libraries](shader-delivery-and-caching.md)
are separate.
