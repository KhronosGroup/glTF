# KHR_brep

## Contributors

- TODO

## Status

Draft

## Dependencies

Written against the glTF 2.0 spec.

This extension has optional dependencies on `KHR_accessor_float16` and `KHR_accessor_float64`.

## Overview

Defines Boundary Representations ("B-reps") for use with glTF 2.0. B-reps describe solids as bounding surfaces, edges, and vertices with explicit topological relationships. B-reps are grouped into one or more BrepArrays, and each BrepArray may be instantiated at one or more nodes within a scene.

Unlike mesh primitive modes defined by the core glTF specification, B-reps represent mathematically exact geometry, based on NURBS surfaces or analytic primitives.

BrepArrays are instantiated by nodes, and inherit the transform of the referencing node.

A conforming implementation of this extension supports loading B-rep data defined in an asset. Assets may optionally provide a fallback mesh, as an approximation of the B-rep geometry. Implementations are not required to render the B-rep representation, and may instead choose to use it for non-visual purposes, such as measurement. See [Adding BrepArray Instances to Nodes](#adding-breparray-instances-to-nodes).

## Concepts

The extension introduces a radial edge structure to glTF, composed of the following fundamental types.

The types fall into three categories: shapes, topology objects, and reference objects called "uses".

Boundaries between regions must be watertight to prevent the points of each region from being connectable to one another. Solid objects partitioning space into one solid region and one or more void regions are called "manifold". "Non-manifold" objects can partition space from one to any number of regions, where every point in space classifies to one of the model's regions.

Gaps between adjacent surfaces are common, due to mathematical approximations. In this model, connections of adjacent surfaces are explicit objects, which fill gaps and create the necessary partition of space.

> [!NOTE]
> The encoding provided by this extension is intended to be compact, and does not explicitly store redundant adjacency information (such as bi-directional connectivity) likely to be used by a client implementation at runtime. Vertex-uses and loop-uses are not specified. Implementations are expected to unpack the encoded structure into appropriate in-memory structures, inferring references needed for traversal, as required for their runtime usage.

### BrepArray

Ordered list of B-reps.

> [!NOTE]
> Scenes may contain large numbers of B-reps. Authoring tools **SHOULD** group individual B-reps into BrepArrays according to performance goals. Examples:
>
> - If a group of B-reps are used repeatedly within a scene, it may be preferable to put that group into a single BrepArray instantiated at multiple nodes, rather than defining the same B-reps repeatedly within a single BrepArray.
> - If scene geometry requires high precision over a large spatial extent, it may be preferable to define several BrepArrays representing local clusters of B-reps sharing a single local transform, rather than defining all B-reps within a single BrepArray with larger (and less precise) vertex positions.

### B-rep

A B-rep is a data model used to precisely represent 3D objects by defining their boundaries with geometry and topology. Rather than representing the entire volume of an object, a B-rep defines only the boundary surfaces, edges, and vertices that separate regions of space. A B-rep is composed of regions. B-reps can represent isolated points, wires, surface sheets, and solids with well-defined interiors and exteriors.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

### Region

<img src="./figures/topo_region.svg" alt="Region" align="left" width="256">

Regions are connected subsets of 3D space that classify points as being either "in" or "out." Regions are owned by B-reps and composed of shells. The first shell of a region defines the outer boundary; additional shells represent internal boundaries.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

<br clear="left" />

> _**Figure:** Partion of 3D space into three regions: infinite (unshaded), solid (pale red), and void (pale grey)._

> [!NOTE]
> Some B-rep implementations refer to regions as "lumps."

### Shell

<img src="./figures/topo_shell.svg" alt="Shell" align="left" width="256">

Shells are maximal connected sets of faces and wires. Shells are owned by regions and organize the boundary topology. Shells are composed of face-uses, wire edges, or one shell vertex. A shell with a shell vertex **MUST** have no other topology; otherwise, a shell may have any number of face-uses and wire edges. A shell composed of face-uses may be "closed" (forming a complete boundary, and dividing space into inside and outside regions); all other shells are "open".

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

Shells are one-sided, and used by only one region. Two regions divided by the same faces refer to these faces through separate shells and face-uses; faces are two-sided, while shells and face-uses are one-sided.

<br clear="left" />

> _**Figure:** Three regions bounded by four shells: an "infinite" region bounded by one shell (highlighted with red edges and a pale red fill), a "solid" region bounded by two shells, and a "void" region bounded by one shell._

### Face

<img src="./figures/topo_face.svg" alt="Face" align="left" width="256">

Faces are bounded and connected sets of points on a single G1-continuous surface. Faces are bounded by loops, with one outer loop defining the external boundary and optional inner loops representing holes or voids within the face.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

Faces are a two-sided topology. When a face divides two regions, the two regions refer to the face through separate, one-sided shells. References from the shells to the face are called face-uses; face-uses are one-sided. The two sides of a face, associated with two one-sided face-uses, are called "mates".

<br clear="left" />

> _**Figure:** Example B-rep having six faces and six loops. This figure highlights the top face in pale red, and its loop using red edges._

### Face-use

<img src="./figures/topo_faceuse.svg" alt="Face-use" align="left" width="256">

Face-uses are structures indicating how a shell uses a face. Each face-use is owned by a shell and references a single face, with an orientation flag indicating whether the shell uses the face in the same direction as the surface normal.

Face-uses are single-sided, while faces are double-sided: each face is referenced by exactly two face-uses. The "top" of a face is represented by the face-use with orientation 0 (`FaceuseOrientation.SAME`), and the bottom is represented by a face-use with orientation 1 (`FaceuseOrientation.OPPOSITE`).

<br clear="left" />

> _**Figure:** A face with two face-uses. This figure highlights the top face-use in red. Separation between the two face-uses included for illustrative purposes only._

> [!NOTE]
> Face-uses are conceptually related to "sides" in various B-rep implementations.

### Loop

<img src="./figures/topo_loop.svg" alt="Loop" align="left" width="256">

Loops are closed sequences of connected edges, where the loop references each edge indirectly by an edge-use. Loops serve as boundaries for faces. An outer loop defines the external boundary of a face, while inner loops represent holes or voids. Loop orientation (winding order) is significant for determining which side of the boundary is interior.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

Each loop bounds one face. Loops and the faces they bound are double-sided; exactly two face-uses reference a given face. Faces have exactly one outer loop, and may have any number of inner loops defining holes in the face.

<br clear="left" />

> _**Figure:** A face with an outer loop (solid red) and an inner loop or hole (dashed red)._

### Edge-use

<img src="./figures/topo_edgeuse.svg" alt="Edge-use" align="left" width="256">

Edge-uses are references to an edge, owned by a loop, with an orientation flag indicating traversal direction relative to the underlying curve. Each edge-use also has an associated trim curve that maps the edge into the face's surface parameter space.

A face usually references a given edge only once, by an edge-use within the face's loops. However, seam edges representing the wraparound of closed surfaces, and strut edges representing cracks in a face, are referenced twice, indirectly: by two edge-uses, oppositely oriented.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

<br clear="left" />

> _**Figure:** A face (pale red), one of its loop's four edge-uses (solid red), and another edge-use (dashed red) referencing the same edge from another face's loop._

> [!NOTE]
> Edge-uses are conceptually related to "coedges," "fins," "links," or "winged edges" in various B-rep implementations.

### Edge

<img src="./figures/topo_edge.svg" alt="Edge" align="left" width="256">

Edges are topological entities representing a bounded portion of a curve. Each edge references its underlying geometric curve and the parameter range that defines which portion of the curve is used, along with start and end vertices.

The curve subset defined by the edge **MUST NOT** be self-intersecting.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

<br clear="left" />

> _**Figure:** An edge (solid red), shared by two faces and two loops._

### Wire Edge

<img src="./figures/topo_wireedge.svg" alt="WireEdge" align="left" width="256">

Wire edges are topologically standalone edges that are not part of any face loop. Wire edges carry the same curve geometry as loop-bounding edges, but exist independently as one-dimensional features within a shell.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

<br clear="left" />

> _**Figure:** An wire edge (solid red)._

### Vertex

<img src="./figures/topo_vertex.svg" alt="Vertex" align="left" width="256">

Vertices are topological entities representing points in 3D space. Vertices mark endpoints of edges, or loops or shells collapsed to a point. In practice, vertices may incorporate geometric tolerances.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

<br clear="left" />

> _**Figure:** A vertex (solid red)._

### Surface

Surfaces are continuous mappings from 2D parameter space $(u, v)$ to 3D space $(x, y, z)$. In a B-rep, surfaces provide the underlying geometry for faces. Common surface types include planes, cones, spheres, cylinders, tori, Bezier surfaces, and NURBS surfaces.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

Surfaces are referenced abstractly by faces in `KHR_brep`, to be defined concretely by additional extensions.

### Curve

Curves are geometric entities that map points on a closed interval of the real line into 3D space. In a B-rep, curves provide the underlying geometry for edges, with each edge referencing a specific bounded portion of a curve defined by parameter range. Common curve types include lines, circles, ellipses, and NURBS curves. The same curve may be shared by multiple edges that reference different parameter ranges.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

Curves are referenced abstractly by edges and wire edges in `KHR_brep`, to be defined concretely by additional extensions.

### UV Curve

UV curves (or "trim curves") map points in 2D space to surface parameters $(u, v)$. UV curves provide the 2D geometry associated with edge-uses, defining how edges bound faces in the face's surface parameter space. UV curves enable faces to represent bounded portions of surfaces ("trimmed surfaces"), dividing the surface into used and unused parts, and allowing complex trimmed shapes beyond simple rectangular parameter domains.

<!-- Source: OpenUSD Appendix A: BRep Glossary -->

Curves are referenced abstractly by edge-uses in `KHR_brep`, to be defined concretely by additional extensions.

## Composition

Together, these concepts represent a complete and connected topological hierarchy, manifold or non-manifold.

![B-rep Concepts](./figures/brep_concepts.png)

> **Figure:** Relationships among topological types in the radial edge structure. Vertices (omitted from this diagram for legibility) may be referenced by Shells, Loops, Edges, and Wire Edges. Surfaces, Curves, and UV Curves (shown here with dashed outlines) are referenced by `KHR_brep` but defined only abstractly. ([Source](https://miro.com/app/board/uXjVHj2iWHc=/?share_link_id=924956985800))

## Defining BrepArrays

BrepArrays are defined by adding an `extensions` property to the top-level glTF 2.0 object and defining a `KHR_brep` property with a `brepArrays` list inside it. Each BrepArray represents a list of B-reps.

```javascript
"extensions": {
  "KHR_brep": {
    "brepArrays": [
      {
        "brepTolerance": 0,
        "brepExtent": 1,
        "brepRegionCount": 2,
        ...
      }
    ]
  }
}
```

> [!NOTE]
> See [`../samples/sample.gltf`](../samples/cube.gltf) for a more detailed example.

## Adding BrepArray Instances to Nodes

BrepArrays may be attached to a node by defining the `extensions.KHR_brep` property and, within that, an index into the `brepArrays` list using the `brepArray` property.

```javascript
"nodes" : [
    {
        "extensions" : {
            "KHR_brep" : {
                "brepArray" : 0
            }
        }
    }
]
```

The BrepArray will inherit the transform of the node.

Any mesh attached to the same node as a BrepArray **SHOULD** be considered to be an
approximate representation of the more precise BrepArray geometry. This
extension imposes no requirements on consuming implementations as to which
representation are chosen for a particular use (display, measurement, ...).

> [!NOTE]
> Authoring implementations may include both a BrepArray and a mesh on the same node to
> provide a fallback for client implementations that do not support the `KHR_brep`
> extension. A fallback is never required, regardless of whether the extension is
> required or optional, see [Required vs. Optional with Fallback](#required-vs.-optional-with-fallback).

> [!NOTE]
> Following from the definition that a mesh on the same node as a BrepArray is
> an approximate representation of that BrepArray, visual applications are
> encouraged, though not required, to display only one of the two.

## Validation

### Tolerance

Each B-rep conforms to a single tolerance value. Topologically-connected geometric entities **MUST NOT** be separated by a gap greater than tolerance. This includes UV curves, which **MUST** be within tolerance to both the surface and projected curve. Degenerate geometry is not allowed, where degeneracy is measured against tolerance. All unconnected topological entities **MUST** have a minimum gap greater than tolerance. Specific validity requirements are enumerated below.

### Requirements

<mark>TODO</mark>

<!-- Source: OpenUSD-proposals#109 -->

## Root Extension

### Root Extension Properties

### `brepArrays`

List of all BrepArrays available to be instantiated by nodes within a scene.

- **Type:** `BrepArray[1–*]`
- **Required:** ✓ Yes
- **Minimum:** $\geqslant 0$

## Node Extension

### Node Extension Properties

### `brepArray`

Index of a single BrepArray, within the root `brepArrays` list, to be instantiated at this node.

- **Type:** `integer`
- **Required:** ✓ Yes
- **Minimum:** $\geqslant 0$

## BrepArray Properties

### B-reps

#### B-rep Properties

| **Name**          | **Accessor Type** | **Component Type(s)**                              | **Required** | **Description**                                                                                                         |
| ----------------- | ----------------- | -------------------------------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `brepTolerance`   | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE) | ✓            | Maximum gap between topologically-adjacent objects and minimum distance between topologically-distinct points, by B-rep |
| `brepExtent`      | `"VEC3"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE) | ✓            | Bounding box limits {min, max}, by B-rep.                                                                               |
| `brepRegionCount` | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                             | ✓            | Number of regions, by B-rep.                                                                                            |

`brepTolerance` and `brepRegionCount` each contain $N_\text{brep}$ elements, one per B-rep, where $N_\text{brep}$ is the number of B-reps in a BrepArray. `brepExtent` contains one minimum and one maximum extent `"VEC3"` element per B-rep, for a total of $2 * N_\text{brep}$ elements.

#### `brepTolerance`

- **Type:** `integer`
- **Required:** ✓ Yes
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{brep}$

#### `brepExtent`

- **Type:** `integer`
- **Required:** ✓ Yes
- **Minimum:** $\geqslant 0$
- **Count:** $2 * N_\text{brep}$

#### `brepRegionCount`

- **Type:** `integer`
- **Required:** ✓ Yes
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{brep}$

### Regions

#### Region Properties

| **Name**           | **Accessor Type** | **Component Type(s)**                                                      | **Required** | **Description**                                                                                            |
| ------------------ | ----------------- | -------------------------------------------------------------------------- | ------------ | ---------------------------------------------------------------------------------------------------------- |
| `regionShellCount` | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | ✓            | Number of shells, by region. First shell in a region is its outer shell; those following are inner shells. |
| `regionType`       | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                                                     | ✓            | `RegionType` (see [Enums](#enums)), by region.                                                             |

`regionShellCount` and `regionType` each contain $N_\text{region}$ elements, one per region, where $N_\text{region} = \text{sum}(\text{brepRegionCount})$ is the number of regions in a BrepArray.

#### `regionShellCount`

Number of shells, by region. First shell in a region is its outer shell; those following are inner shells.

- **Type:** `integer`
- **Required:** ✓ Yes
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{region}$

#### `regionType`

`RegionType` (see [Enums](#enums)), by region.

If 0 (`RegionType.VOID`), the region's points are in the B-rep.

If 1 (`RegionType.SOLID`), the region's points are out of the B-rep.

- **Type:** `integer`
- **Required:** ✓ Yes
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{region}$

### Shells

#### Shell Properties

| **Name**             | **Accessor Type** | **Component Type(s)**                                                      | **Required** | **Description**                                  |
| -------------------- | ----------------- | -------------------------------------------------------------------------- | ------------ | ------------------------------------------------ |
| `shellFaceuseCount`  | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Number of face-uses, by shell.                   |
| `shellWireEdgeCount` | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Number of connected wire edges, by shell.        |
| `shellPointType`     | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                                                     |              | `PointType` (see [Enums](#enums)), by shell.     |
| `shellPointPosition` | `"VEC3"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         |              | Vertex position in node local coordinate system. |

`shellFaceuseCount`, `shellWireEdgeCount`, and `shellPointType` each contain $N_\text{shell}$ elements, one per shell, where $N_\text{shell} = sum(regionShellCount)$ is the number of shells in a BrepArray. `shellPointPosition` defines one `"VEC3"` element per non-zero value in `shellPointType`, one per shell having a shell vertex.

For each index $i_{shell}$, at least one of $\text{shellFaceuseCount}[i_\text{shell}]$, $\text{shellWireEdgeCount}[i_\text{shell}]$, and $\text{shellPointType}[i_\text{shell}]$ **MUST** be non-zero. If $\text{shellPointType}[i_\text{shell}]$ is non-zero, then both $\text{shellFaceuseCount}[i_\text{shell}]$ and $\text{shellWireEdgeCount}[i_\text{shell}]$ **MUST** be zero — a shell with a shell vertex **MUST** have no other topology. Otherwise, a shell may have any number of face-uses and/or wire edges.

#### `shellFaceuseCount`

Number of face-uses, by shell.

If face-use count is 0 for all shells, `shellFaceuseCount` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{shell}$

#### `shellWireEdgeCount`

Number of connected wire edges, by shell.

If wire edge count is 0 for all shells, `shellWireEdgeCount` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{shell}$

#### `shellPointType`

`PointType`, (see [Enums](#enums)), by shell.

If undefined, implicitly represents a zero-filled array (`PointType.NONE`).

If shell point type is 0 (`PointType.NONE`) for all shells, `shellPointType` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{shell}$

#### `shellPointPosition`

Vertex position $(x, y, z)$ in node local coordinate system.

Defines one `"VEC3"` element per non-zero value in `shellPointType`, one per shell having a shell vertex.

If shell point type is 0 (`PointType.NONE`) for all shells, `shellPointPosition` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$

### Face-uses

#### Face-use Properties

| **Name**             | **Accessor Type** | **Component Type(s)**                                                      | **Required** | **Description**                                          |
| -------------------- | ----------------- | -------------------------------------------------------------------------- | ------------ | -------------------------------------------------------- |
| `faceuseFaceIndex`   | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Face index, by face-use.                                 |
| `faceuseOrientation` | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                                                     |              | `FaceuseOrientation` (see [Enums](#enums)), by face-use. |

`faceuseFaceIndex`, and `faceuseOrientation` each contain $N_\text{faceuse}$ elements, one per face-use, where $N_\text{faceuse} = \text{sum}(\text{shellFaceuseCount})$ is the number of face-uses in a BrepArray.

#### `faceuseFaceIndex`

Face index, by face-use.

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` is defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{faceuse}$

#### `faceuseOrientation`

Indicates whether the face-use is oriented in the same direction as the surface normal of the face, or in the opposite direction.

The top and bottom of a face are identified by face-use orientation, where $faceuseOrientation = 0$ (`FaceuseOrientation.SAME`) indicates the face-use owned by the shell bounding the region into which the face's surface normal points.

`FaceuseOrientation` (see [Enums](#enums)), by face-use.

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` is defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{faceuse}$

### Faces

#### Face Properties

| **Name**          | **Accessor Type** | **Component Type(s)**                                                      | **Required** | **Description**                                                                           |
| ----------------- | ----------------- | -------------------------------------------------------------------------- | ------------ | ----------------------------------------------------------------------------------------- |
| `faceLoopCount`   | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Number of loops, by face. First loop is the outer loop; subsequent loops are inner loops. |
| `faceSurfaceType` | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                                                     |              | `SurfaceType` (see [Enums](#enums)), by face.                                             |
| `faceTrimType`    | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                                                     |              | `TrimType` (see [Enums](#enums)), by face.                                                |
| `faceRange`       | `"VEC2"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         |              | Domain range corner points $(MinUV, MaxUV)$, by face.                                     |

`faceLoopCount`, `faceSurfaceType`, and `faceTrimType` each contain $N_\text{face}$ elements, one per face, where $N_\text{face}$ is the number of faces in a BrepArray. `faceRange` contains one minimum and one maximum UV `"VEC2"` element per face, for a total of $2 * N_\text{face}$ elements.

#### `faceLoopCount`

Number of loops, by face. First loop is the outer loop; subsequent loops are inner loops.

If undefined, implicitly represents a 1-filled array.

If `shellFaceuseCount` is undefined, `faceLoopCount` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{face}$

#### `faceSurfaceType`

`SurfaceType` (see [Enums](#enums)), by face.

If undefined, implicitly represents a zero-filled array (`SurfaceType.NURBS`).

If `shellFaceuseCount` is undefined, `faceSurfaceType` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{face}$

#### `faceTrimType`

`TrimType` (see [Enums](#enums)), by face.

If undefined, implicitly represents a zero-filled array (`TrimType.GENERAL`).

If `shellFaceuseCount` is undefined, `faceTrimType` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{face}$

#### `faceRange`

Domain range corner points $(MinUV, MaxUV)$, by face.

If undefined, implicitly represents a repeating sequence of $([0, 0], [1, 1])$ pairs for each Face.

If `shellFaceuseCount` is undefined, `faceRange` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $2 * N_\text{face}$

### Loops

#### Loop Properties

| **Name**           | **Accessor Type** | **Component Type(s)**                                                      | **Required** | **Description**                                                                                         |
| ------------------ | ----------------- | -------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------- |
| `loopEdgeuseCount` | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Number of head-to-tail connected edge-uses, by loop.                                                    |
| `loopVertexIndex`  | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Vertex index, by loop, when a loop's edge-use count is zero; otherwise maximum value of component type. |

`loopEdgeuseCount`, and `loopVertexIndex` each contain $N_\text{loop}$ elements, one per loop, where $N_\text{loop} = sum(faceLoopCount)$ is the number of loops in a BrepArray.

For each index $i_\text{loop}$, either $\text{loopEdgeuseCount}[i_\text{loop}]$ is non-zero and $\text{loopVertexIndex}[i_\text{loop}]$ is the maximum value of the component type ("no vertex"), or $\text{loopEdgeuseCount}[i_\text{loop}]$ is zero and $\text{loopVertexIndex}[i_\text{loop}]$ is any other value. A loop may reference a vertex, or any number of edgeuses, but not both.

#### `loopEdgeuseCount`

Number of head-to-tail connected edge-uses, by loop.

If `shellFaceuseCount` is undefined, `loopEdgeuseCount` **MUST** be undefined.

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` is defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{loop}$

#### `loopVertexIndex`

Vertex index, by loop, when a loop's edge-use count is zero; otherwise maximum value of component type.

If undefined, implicitly represents an array filled with the maximum value of the component type.

If all loops have non-zero edge-use counts, `loopVertexIndex` **MUST** be undefined.

If `shellFaceuseCount` is undefined, `loopVertexIndex` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{loop}$

### Edge-uses

#### Edge-use Properties

| **Name**                        | **Accessor Type** | **Component Type(s)**                                                      | **Required** | **Description**                                                                                       |
| ------------------------------- | ----------------- | -------------------------------------------------------------------------- | ------------ | ----------------------------------------------------------------------------------------------------- |
| `edgeuseEdgeIndex`              | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Edge index, by edge-use.                                                                              |
| `edgeuseOrientation`            | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                                                     |              | `EdgeuseOrientation` (see [Enums](#enums)), by edge-use.                                              |
| `edgeuseRadialEntryType`        | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                                                     |              | `RadialEntryType` (see [Enums](#enums)), by edge-use.                                                 |
| `edgeuseNextRadialEdgeuseIndex` | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Index of next radial edge-use in a right-hand rule traversal around the edge-use's edge, by edge-use. |

`edgeuseEdgeIndex`, `edgeuseOrientation`, `edgeuseRadialEntryType`, and `edgeuseNextRadialEdgeuseIndex` each contain $N_\text{edgeuse}$ elements, one per edge-use, where $N_\text{edgeuse} = \text{sum}(\text{loopEdgeuseCount})$ is the number of edge-uses in a BrepArray.

#### `edgeuseEdgeIndex`

Edge index, by edge-use.

If `shellFaceuseCount` is undefined, `edgeuseEdgeIndex` **MUST** be undefined.

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` is defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{edgeuse}$

#### `edgeuseOrientation`

`EdgeuseOrientation` (see [Enums](#enums)), by edge-use.

Indicates whether the edge-use runs in the same direction as the edge's curve, or in the opposite direction.

If `shellFaceuseCount` is undefined, `edgeuseOrientation` **MUST** be undefined.

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` is defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{edgeuse}$

#### `edgeuseRadialEntryType`

`RadialEntryType` (see [Enums](#enums)), by edge-use.

A given edge has any number of faces adjacent to it, each represented by an edge-use. The order of these faces radially around the edge is given by the right-hand rule, oriented in the edge curve's traversal direction. As faces are double-sided, the orientation of each adjacent face in this radial cycle is determined by its edge-use's radialEntryType:

If 0 (`RadialEntryType.TOP`), radial edge traversal enters this edge-use's face from its top side, i.e., the side represented by the face-use with orientation SAME.

If 1 (`RadialEntryType.BOTTOM`), radial edge traversal enters this edge-use's face from its bottom side, i.e., the side represented by the face-use with orientation OPPOSITE.

If `shellFaceuseCount` is undefined, `edgeuseRadialEntryType` **MUST** be undefined.

> [!NOTE]
> TODO: Describe, non-normatively, how an implementation with a different edge-use representation would unpack this. E.g. "a right-hand rule traversal around this edge-use's edge orders the edge-face connections into a series of {face entry side, face exit side} pairs represented as a set of {entryEdgeuse, exitEdgeuse} pairs...".

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` is defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{edgeuse}$

#### `edgeuseNextRadialEdgeuseIndex`

Index of next radial edge-use in a right-hand rule traversal around the edge-use's edge, by edge-use.

<!-- Source: OpenUSD-proposals#109 -->

If `shellFaceuseCount` is undefined, `edgeuseNextRadialEdgeuseIndex` **MUST** be undefined.

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` is defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{edgeuse}$

### Edges

#### Edge Properties

| **Name**            | **Accessor Type** | **Component Type(s)**                                                      | **Required** | **Description**                                               |
| ------------------- | ----------------- | -------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------- |
| `edgeCurveType`     | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                                                     |              | `CurveType` (see [Enums](#enums)), by edge.                   |
| `edgeRange`         | `"VEC2"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         |              | Domain interval bounds $(ParamMin, ParamMax)$, by edge.       |
| `edgeVertexIndices` | `"VEC2"`          | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Vertex indices $(StartVertexIndex, EndVertexIndex)$, by edge. |

`edgeCurveType`, `edgeRange`, and `edgeVertexIndices` each contain $N_\text{edge}$ elements, one per edge, where $N_\text{edge}$ is the number of edges in a BrepArray.

#### `edgeCurveType`

`CurveType` (see [Enums](#enums)), by edge.

If undefined, implicitly represents a zero-filled array (`CurveType.NURBS`).

If `shellFaceuseCount` is undefined, `edgeCurveType` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{edge}$

#### `edgeRange`

Domain interval bounds {paramMin, paramMax}, by edge.

If undefined, implicitly represents a repeating sequence of `{0, 1}` pairs for each edge.

If `shellFaceuseCount` is undefined, `edgeRange` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{edge}$

#### `edgeVertexIndices`

Vertex indices $(startIndex, endIndex)$, by edge.

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` is defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{edge}$

### WireEdges

#### WireEdgeProperties

| **Name**                | **Accessor Type** | **Component Type(s)**                                                      | **Required** | **Description**                                                    |
| ----------------------- | ----------------- | -------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------ |
| `wireEdgeCurveType`     | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                                                     |              | `CurveType` (see [Enums](#enums)), by wire edge.                   |
| `wireEdgeRange`         | `"VEC2"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         |              | Domain interval bounds $(ParamMin, ParamMax)$, by wire edge.       |
| `wireEdgeVertexIndices` | `"VEC2"`          | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) |              | Vertex indices $(StartVertexIndex, EndVertexIndex)$, by wire edge. |

`wireEdgeCurveType`, `wireEdgeRange`, and `wireEdgeVertexIndices` each contain $N_\text{wireEdge}$ elements, one per wire edge, where $N_\text{wireEdge} = \text{sum}(\text{shellWireEdgeCount})$ is the number of wire edges in a BrepArray.

#### `wireEdgeCurveType`

`CurveType` (see [Enums](#enums)), by wire edge.

If undefined, implicitly represents a zero-filled array (`CurveType.NURBS`).

If `shellWireEdgeCount` is undefined, `wireEdgeCurveType` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{wireEdge}$

#### `wireEdgeRange`

Domain interval bounds $(paramMin, paramMax)$, by wire edge.

If undefined, implicitly represents a repeating sequence of $(0, 1)$ pairs for each edge.

If `shellWireEdgeCount` is undefined, `wireEdgeRange` **MUST** be undefined.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{wireEdge}$

#### `wireEdgeVertexIndices`

Vertex indices $(StartIndex, EndIndex)$, by wire edge.

If `shellWireEdgeCount` is undefined, `wireEdgeVertexIndices` **MUST** be undefined.

- **Type:** `integer`
- **Required:** Conditional. Required if `shellWireEdgeCount` is defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{wireEdge}$

### Vertices

#### Vertex Properties

| **Name**              | **Accessor Type** | **Component Type(s)**                              | **Required** | **Description**                                  |
| --------------------- | ----------------- | -------------------------------------------------- | ------------ | ------------------------------------------------ |
| `vertexPointType`     | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)                             |              | `PointType` (see [Enums](#enums)), by vertex.    |
| `vertexPointPosition` | `"VEC3"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE) |              | Vertex position in node local coordinate system. |

`vertexPointType`, and `vertexPointPosition` each contain $N_\text{vertex}$ elements, one per vertex, where $N_\text{vertex}$ is the number of vertices in a BrepArray.

Vertices are referenced, as indices, by edges (`edgeVertexIndices`), wire edges (`wireEdgeVertexIndices`), and loops (`loopVertexIndex`).

#### `vertexPointType`

`PointType` (see [Enums](#enums)), by vertex.

If undefined, implicitly represents a one-filled array (`PointType.POINT`).

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` or `shellWireEdgeCount` are defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{vertex}$

#### `vertexPointPosition`

Vertex position in node local coordinate system.

- **Type:** `integer`
- **Required:** Conditional. Required if `shellFaceuseCount` or `shellWireEdgeCount` are defined, otherwise **MUST** be undefined.
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{vertex}$

## Topology References and Traversal

### References

Within a BrepArray, some topological elements are referenced only by index, and may be used by multiple referencing elements:

| **Element** | **Referenced By**                                                                                   | **Reference Count** |
| ----------- | --------------------------------------------------------------------------------------------------- | ------------------- |
| face        | face-use (`faceuseFaceIndex`)                                                                       | >=1                 |
| edge        | edge-use (`edgeuseEdgeIndex`)                                                                       | >=1                 |
| vertex      | edge (`edgeVertexIndices`), <br/>wire edge (`wireEdgeVertexIndices`), <br/>loop (`loopVertexIndex`) | >=1                 |

Other topological elements are referenced implicitly, and each reference claims a particular number of elements by count. These elements may be used only by a single referencing element:

| **Element**  | **Referenced By**                                            | **Reference Count** |
| ------------ | ------------------------------------------------------------ | ------------------- |
| region       | B-rep (`brepRegionCount`)                                    | 1                   |
| shell        | region (`regionShellCount`)                                  | 1                   |
| wire edge    | shell (`shellWireEdgeCount`)                                 | 1                   |
| shell vertex | shell (`shellPointType`)                                     | 1                   |
| face-use     | shell (`shellFaceuseCount`)                                  | 1                   |
| loop         | face (`faceLoopCount`)                                       | 1                   |
| edge-use     | loop (`loopEdgeuseCount`)                                    | 1                   |
| surface      | face (`faceSurfaceType`)                                     | 1                   |
| curve        | edge (`edgeCurveType`), <br/>wire edge (`wireEdgeCurveType`) | 1                   |
| UV curve     | edge-use (unspecified)                                       | 1                   |

> [!NOTE]
> Edges and wire edges do not draw from the same pools of curves. While curves are left to be defined concretely by additional extensions, the expectation is that any such extension will supply two separate pools of curves for edges and wire edges.

> [!NOTE]
> UV curves are referenced by edge-uses, and each edge-use may have 0 or 1 UV curves. UV curves, and the mechanism by which edge-uses refer to UV curves, are left to be defined concretely by additional extensions.

### Traversal

_This section is non-normative._

Traversal of topology may be implemented as an ordered, top-down iteration over the elements of a BrepArray.

```python
regionIndex = 0
shellIndex = 0
shellPointIndex = 0
wireEdgeIndex = 0
faceuseIndex = 0
loopIndex = 0
edgeuseIndex = 0

for brepIndex in range(N_brep):
  for _ in range(brepRegionCount[brepIndex]):
    for _ in range(regionShellCount[regionIndex]):
      if shellPointType[shellIndex] != PointType.NONE:
        # ... take one shell point of type `shellPointType[shellIndex]`
        shellPointIndex++

      for _ in range(shellWireEdgeCount[shellIndex]):
        # ... take one wire edge curve of type `wireEdgeCurveType[wireEdgeIndex]`
        # ... read vertices at `wireEdgeVertexIndices[wireEdgeIndex][0..1]`
        wireEdgeIndex++

      for _ in range(shellFaceuseCount[shellIndex]):
        faceIndex = faceuseFaceIndex[faceuseIndex]
        # ... take one surface of type `faceSurfaceType[faceIndex]`

        for _ in range(faceLoopCount[faceIndex]):
          for _ in range(loopEdgeuseCount[loopIndex]):
            edgeIndex = edgeuseEdgeIndex[edgeuseIndex]
            # ... take one edge curve of type `edgeCurveType[edgeIndex]`
            # ... read vertices at `edgeVertexIndices[edgeIndex][0..1]`
            edgeuseIndex++
          if loopEdgeuseCount[loopIndex] == 0:
            # ... read vertex at `loopVertexIndex[loopIndex]`
          loopIndex++
        faceuseIndex++
      shellIndex++
    regionIndex++
```

## Enums

| RegionType  | Description                                                                                                 |
| ----------- | ----------------------------------------------------------------------------------------------------------- |
| `0` (VOID)  | Region is void (empty). First region in each B-rep is implicitly the infinite region, and **MUST** be void. |
| `1` (SOLID) | Region is solid (filled).                                                                                   |

| PointType   | Description                                             |
| ----------- | ------------------------------------------------------- |
| `0` (NONE)  | Undefined point; used by shells without shell vertices. |
| `1` (POINT) | 3D point.                                               |

> **NOTE:** Future extensions may add `MULTI_POINT`

| EdgeuseOrientation | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| `0` (SAME)         | Edge-use runs in the same direction as the edge's curve.     |
| `1` (OPPOSITE)     | Edge-use runs in the opposite direction as the edge's curve. |

| FaceuseOrientation | Description                                                                |
| ------------------ | -------------------------------------------------------------------------- |
| `0` (SAME)         | Face-use is oriented in the same direction as the face surface normal.     |
| `1` (OPPOSITE)     | Face-use is oriented in the opposite direction as the face surface normal. |

| SurfaceType | Description    |
| ----------- | -------------- |
| `0` (NURBS) | NURBS surface. |

> **NOTE:** Future extensions may add `PLANE`, `CYLINDER`, `CONE`, `SPHERE`, `TORUS`, …

| TrimType          | Description                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| `0` (GENERAL)     | Face's outer loop is any other shape.                                                                  |
| `1` (RECTANGULAR) | Face's outer loop is a rectangle in the face's parameter space, consisting of 4 isoparameter UV curves |

| RadialEntryType | Description                                                                                                                                   |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `0` (TOP)       | Radial edge traversal enters this edge-use's face from its top side, i.e., the side represented by the face-use with orientation SAME.        |
| `1` (BOTTOM)    | Radial edge traversal enters this edge-use's face from its bottom side, i.e., the side represented by the face-use with orientation OPPOSITE. |

| CurveType   | Description  |
| ----------- | ------------ |
| `0` (NURBS) | NURBS curve. |

> **NOTE:** Future extensions may add `CIRCLE`, `LINE`, ...

## Optional Dependency on `KHR_accessor_float16`

Extension `KHR_accessor_float16` defines component type `5131` (HALF).

Accessors referenced by properties in `KHR_brep_curve_nurbs` may use component type `5131`
(HALF) when meeting three conditions:

- 1. `KHR_brep` schema allows component type `5131` for the referencing property.
- 2. The `extensionsUsed` array includes `KHR_accessor_float16`.
- 3. The asset meets at least one of these criteria:
  - The `extensionsRequired` array includes `KHR_accessor_float16`.
  - The `extensionsRequired` array does not include `KHR_brep`.

## Optional Dependency on `KHR_accessor_float64`

Extension `KHR_accessor_float64` defines component type `5130` (DOUBLE).

Accessors referenced by properties in `KHR_brep_curve_nurbs` may use component type `5130`
(DOUBLE) when meeting three conditions:

- 1. `KHR_brep` schema allows component type `5130` for the referencing property.
- 2. The `extensionsUsed` array includes `KHR_accessor_float64`.
- 3. The asset meets at least one of these criteria:
  - The `extensionsRequired` array includes `KHR_accessor_float64`.
  - The `extensionsRequired` array does not include `KHR_brep`.

## Required vs. Optional with Fallback

Extension `KHR_brep` may be optional (included only in `extensionsUsed`) or
required (included in both `extensionsUsed` and `extensionsRequired`).

As described under [Adding BrepArray Instances to Nodes](#adding-breparray-instances-to-nodes),
any mesh attached to the same node as a BrepArray **SHOULD** be considered to be an
approximate representation of the same geometry.

Authoring implementations may optionally choose to include both a mesh and a BrepArray on
a node as a fallback mechanism for client implementations that do not support the
`KHR_brep` extension. Such a fallback is not required, regardless of whether
the extension is required or optional.

## References

- [Weiler, K. (1986). The Radial Edge Structure: a Topological Representation for Non-Manifold Geometric Boundary Modeling](https://webserver2.tecgraf.puc-rio.br/~lfm/teses/KevinWeiler-Doutorado-1986.pdf)
- [Solid Models in USD Proposal #109](https://github.com/PixarAnimationStudios/OpenUSD-proposals/pull/109)
