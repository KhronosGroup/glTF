# KHR_brep_surface_nurbs

## Contributors

- TODO

## Status

Draft

## Dependencies

Written against the glTF 2.0 spec.

This extension has a required dependency on `KHR_brep`.

This extension has optional dependencies on `KHR_accessor_float16` and `KHR_accessor_float64`.

## Overview

Defines NURBS surfaces, to be referenced by faces in B-reps, as defined by `KHR_brep`. Where `KHR_brep` defines surfaces abstractly, this extension supplies a concrete surface definition.

## NURBS Surface Extension

`KHR_brep_surface_nurbs` defines one property, which extends a BrepArray as defined by `KHR_brep` — an extension within an extension.

```javascript
"extensions": {
  "KHR_brep": {
    "brepArrays": [
      {
        "brepTolerance": 0,
        "brepExtent": 1,
        "brepRegionCount": 2,
        ...
        "extensions": {
          "KHR_brep_surface_nurbs": {
            "surfaceNurbsControlVertices": 3,
            "surfaceNurbsVertexCountU": 4,
            "surfaceNurbsVertexCountV": 5,
            ...
          }
        }
      }
    ]
  }
}
```

> [!NOTE]
> See [`../samples/sample.gltf`](../samples/cube.gltf) for a more detailed example.

### NURBS Surface Properties

| **Name**                      | **Accessor Type** | **Component Type(s)**                                                      | **Description**                                                   |
| ----------------------------- | ----------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `surfaceNurbsVertexCountU`    | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | Number of control vertices in dimension U, by NURBS surface.      |
| `surfaceNurbsVertexCountV`    | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | Number of control vertices in dimension V, by NURBS surface.      |
| `surfaceNurbsControlVertices` | `"VEC3"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Control vertices for all NURBS surfaces.                          |
| `surfaceNurbsOrderU`          | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | Order ($\text{Degree} + 1$) of surface in dimension U, by NURBS surface. |
| `surfaceNurbsOrderV`          | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | Order ($\text{Degree} + 1$) of surface in dimension V, by NURBS surface. |
| `surfaceNurbsKnotsU`          | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Surface parameterization knot vector in dimension U.              |
| `surfaceNurbsKnotsV`          | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Surface parameterization knot vector in dimension V.              |
| `surfaceNurbsWeights`         | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Weight components, by NURBS surface control vertex.               |

### `surfaceNurbsControlVertices`

Control vertices for all NURBS surfaces.

Vertices are packed in a row-major array of `surfaceNurbsVertexCountU` rows, each with `surfaceNurbsVertexCountV` points.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{surface}} \text{surfaceNurbsVertexCountU}_i \times \text{surfaceNurbsVertexCountV}_i$

### `surfaceNurbsVertexCountU`

Number of control vertices in dimension U, by NURBS surface.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{nurbsSurface}$

### `surfaceNurbsVertexCountV`

Number of control vertices in dimension V, by NURBS surface.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{nurbsSurface}$

### `surfaceNurbsOrderU`

Order of surface in dimension U, by NURBS surface.

Order is positive, and equals the degree of the evaluated polynomial basis plus $1$.

$$\text{surfaceNurbsOrderU}_i = \text{degree}_i + 1 \quad (\text{surfaceNurbsOrderU}_i > 0)$$

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{nurbsSurface}$

### `surfaceNurbsOrderV`

Order of surface in dimension V, by NURBS surface.

Order is positive, and equals the degree of the evaluated polynomial basis plus $1$.

$$\text{surfaceNurbsOrderV}_i = \text{degree}_i + 1 \quad (\text{surfaceNurbsOrderV}_i > 0)$$

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{nurbsSurface}$

### `surfaceNurbsKnotsU`

Surface parameterization knot vector in dimension U.

For surface $i$, accessor contains $\text{surfaceNurbsOrderU}_i + \text{surfaceNurbsVertexCountU}_i$ entries. Entries **MUST** take on non-decreasing values. Knots are listed in multiplicity, e.g. $(0, 0, 1, 1)$.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{surface}} \text{surfaceNurbsOrderU}_i + \text{surfaceNurbsVertexCountU}_i$

### `surfaceNurbsKnotsV`

Surface parameterization knot vector in dimension V.

For surface $i$, accessor contains $\text{surfaceNurbsOrderU}_i + \text{surfaceNurbsVertexCountU}_i$ entries. Entries **MUST** take on non-decreasing values. Knots are listed in multiplicity, e.g. $(0, 0, 1, 1)$.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{surface}} \text{surfaceNurbsOrderV}_i + \text{surfaceNurbsVertexCountV}_i$

### `surfaceNurbsWeights`

Weight component, $w$, for each control vertex.

Weights must be positive, $w \ge 0$. Points are not pre-weighted.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{surface}} \text{surfaceNurbsVertexCountU}_i \times \text{surfaceNurbsVertexCountV}_i$

## Optional Dependency on `KHR_accessor_float16`

Extension `KHR_accessor_float16` defines component type `5131` (HALF).

Accessors referenced by properties in `KHR_brep_surface_nurbs` may use component type `5131`
(HALF) when meeting three conditions:

- 1. `KHR_brep_surface_nurbs` schema allows component type `5131` for the referencing property.
- 2. The `extensionsUsed` array includes `KHR_accessor_float16`.
- 3. The asset meets at least one of these criteria:
  - The `extensionsRequired` array includes `KHR_accessor_float16`.
  - The `extensionsRequired` array does not include `KHR_brep_curve_nurbs`.

## Optional Dependency on `KHR_accessor_float64`

Extension `KHR_accessor_float64` defines component type `5130` (DOUBLE).

Accessors referenced by properties in `KHR_brep_surface_nurbs` may use component type `5130`
(DOUBLE) when meeting three conditions:

- 1. `KHR_brep_surface_nurbs` schema allows component type `5130` for the referencing property.
- 2. The `extensionsUsed` array includes `KHR_accessor_float64`.
- 3. The asset meets at least one of these criteria:
  - The `extensionsRequired` array includes `KHR_accessor_float64`.
  - The `extensionsRequired` array does not include `KHR_brep_curve_nurbs`.
