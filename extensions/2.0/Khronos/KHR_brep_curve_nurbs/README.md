# KHR_brep_curve_nurbs

## Contributors

- TODO

## Status

Draft

## Dependencies

Written against the glTF 2.0 spec.

This extension has a required dependency on `KHR_brep`.

This extension has optional dependencies on `KHR_accessor_float16` and `KHR_accessor_float64`.

## Overview

Defines NURBS curves, to be referenced by edges, wire edges, and edge-uses in B-reps, as defined by `KHR_brep`. Where `KHR_brep` defines curves abstractly, this extension supplies a concrete curve definition.

Edges and wire edges reference 3D NURBS curves, defining the underlying 3D geometry of the edge or wire edge.

Edge-uses reference 2D NURBS curves, defining the UV curve (or "trim curve") associated with the edge-use.

## Edge NURBS Curves

`KHR_brep_curve_nurbs` defines one property, which extends a BrepArray as defined by `KHR_brep` — an extension within an extension.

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
          "KHR_brep_curve_nurbs": {
            "edgeCurveNurbsVertexCount": 3,
            "edgeCurveNurbsControlVertices": 4,
            ...
          }
        }
      }
    ]
  }
}
```

### Edge NURBS Curve Properties

| **Name**                        | **Accessor Type** | **Component Type(s)**                                                      | **Description**                                          |
| ------------------------------- | ----------------- | -------------------------------------------------------------------------- | -------------------------------------------------------- |
| `edgeCurveNurbsVertexCount`     | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | Number of control vertices, by edge curve.         |
| `edgeCurveNurbsControlVertices` | `"VEC3"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Control vertices for all edge curves.              |
| `edgeCurveNurbsOrder`           | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | Order ($\text{Degree} + 1$), by edge curve.               |
| `edgeCurveNurbsKnots`           | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Knot vector curve parameterization, by edge curve. |
| `edgeCurveNurbsWeights`         | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Weight components for each control vertex.               |

### `edgeCurveNurbsVertexCount`

Number of control vertices, by edge curve.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{edgeCurve}$

### `edgeCurveNurbsControlVertices`

Control vertices for all edge curves.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{edgeCurve}} \text{edgeCurveNurbsVertexCount}_i$

### `edgeCurveNurbsOrder`

Order, by edge curve.

Order is positive and equals the degree of the evaluated polynomial basis plus $1$. For a given curve, the order _MUST NOT_ exceed the number of control vertices.

$$ \begin{aligned}
\text{edgeCurveNurbsOrder}_i &= \text{degree}_i + 1 \quad \\
\text{edgeCurveNurbsOrder}_i &\le \text{edgeCurveNurbsVertexCount}_i \\
(\text{edgeCurveNurbsOrder}_i &\gt 0)
\end{aligned}
$$

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{edgeCurve}$

### `edgeCurveNurbsKnots`

Knot vectors defining curve parameterization.

For curve $i$, accessor contains $\text{edgeCurveNurbsOrder}_i + \text{edgeCurveNurbsVertexCount}_i$ entries. Entries **MUST** take on non-decreasing values. Knots are listed in multiplicity, e.g. $(0, 0, 1, 1)$.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{edgeCurve}} \text{edgeCurveNurbsOrder}_i + \text{edgeCurveNurbsVertexCount}_i$

### `edgeCurveNurbsWeights`

Weight component, $w$, for each control vertex.

Weights must be positive, $w \gt 0$. Points are not pre-weighted.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{edgeCurve}} \text{edgeCurveNurbsVertexCount}_i$

## WireEdge NURBS Curves

### WireEdge NURBS Curve Properties

| **Name**                            | **Accessor Type** | **Component Type(s)**                                                      | **Description**                                |
| ----------------------------------- | ----------------- | -------------------------------------------------------------------------- | ---------------------------------------------- |
| `wireEdgeCurveNurbsVertexCount`     | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | Number of control vertices, by wire edge curve. |
| `wireEdgeCurveNurbsControlVertices` | `"VEC3"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Control vertices for all wire edge curves.      |
| `wireEdgeCurveNurbsOrder`           | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | Order ($\text{Degree} + 1$), by wire edge curve.       |
| `wireEdgeCurveNurbsKnots`           | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Knot vector curve parameterization.            |
| `wireEdgeCurveNurbsWeights`         | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Weight components for each control vertex.     |

### `wireEdgeCurveNurbsVertexCount`

Number of control vertices, by wire edge curve.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{wireEdgeCurve}$

### `wireEdgeCurveNurbsControlVertices`

Control vertices for all wire edge curves.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{wireEdgeCurve}} \text{wireEdgeCurveNurbsVertexCount}_i$

### `wireEdgeCurveNurbsOrder`

Order, by wire edge curve.

Order is positive and equals the degree of the evaluated polynomial basis plus $1$. For a given curve, the order _MUST NOT_ exceed the number of control vertices.

$$ \begin{aligned}
\text{wireEdgeCurveNurbsOrder}_i &= \text{degree}_i + 1 \quad \\
\text{wireEdgeCurveNurbsOrder}_i &\le \text{wireEdgeCurveNurbsVertexCount}_i \\
(\text{wireEdgeCurveNurbsOrder}_i &\gt 0)
\end{aligned}
$$

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{wireEdgeCurve}$

### `wireEdgeCurveNurbsKnots`

Knot vectors defining wire edge curve parameterization.

For curve $i$, accessor contains $\text{wireEdgeCurveNurbsOrder}_i + \text{wireEdgeCurveNurbsVertexCount}_i$ entries. Entries **MUST** take on non-decreasing values. Knots are listed in multiplicity, e.g. $(0, 0, 1, 1)$.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{wireEdgeCurve}} \text{wireEdgeCurveNurbsOrder}_i + \text{wireEdgeCurveNurbsVertexCount}_i$

### `wireEdgeCurveNurbsWeights`

Weight component, $w$, for each control vertex.

Weights must be positive, w>0. Points are not pre-weighted.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{wireEdgeCurve}} \text{wireEdgeCurveNurbsVertexCount}_i$

## UV NURBS Curves

### UV NURBS Curve Properties

| **Name**                      | **Accessor Type** | **Component Type(s)**                                                      | **Description**                                                                                         |
| ----------------------------- | ----------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `uvCurveNurbsVertexCount`     | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | Number of UV curve control vertices, by edge-use. Zero implies no UV curve for this edge-use. |
| `uvCurveNurbsControlVertices` | `"VEC2"`          | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Control vertices for all UV curves.                                                                |
| `uvCurveNurbsOrder`           | `"SCALAR"`        | `5121` (UNSIGNED_BYTE)<br>`5123` (UNSIGNED_SHORT)<br>`5125` (UNSIGNED_INT) | UV curve Order (Degree + 1), by edge-use. Zero implies no UV curve for this edge-use.         |
| `uvCurveNurbsKnots`           | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | UV knot vector curve parameterization.                                                             |
| `uvCurveNurbsWeights`         | `"SCALAR"`        | `5131` (HALF)<br>`5126` (FLOAT)<br>`5130` (DOUBLE)                         | Weight components, by UV curve control vertex.                                                     |

### `uvCurveNurbsVertexCount`

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{uvCurve}$

### `uvCurveNurbsControlVertices`

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{uvCurve}} \text{uvCurveNurbsVertexCount}_i$

### `uvCurveNurbsOrder`

Order is positive and equals the degree of the evaluated polynomial basis plus $1$. For a given curve, the order _MUST NOT_ exceed the number of control vertices.

$$ \begin{aligned}
\text{uvCurveNurbsOrder}_i &= \text{degree}_i + 1 \quad \\
\text{uvCurveNurbsOrder}_i &\le \text{uvCurveNurbsVertexCount}_i \\
(\text{uvCurveNurbsOrder}_i &\gt 0)
\end{aligned}
$$

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $N_\text{uvCurve}$

### `uvCurveNurbsKnots`

Knot vectors defining UV curve parameterization.

For curve $i$, accessor contains $\text{uvCurveNurbsOrder}_i + \text{uvCurveNurbsVertexCount}_i$ entries. Entries **MUST** take on non-decreasing values. Knots are listed in multiplicity, e.g. $(0, 0, 1, 1)$.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{uvCurve}} \text{uvCurveNurbsOrder}_i + \text{uvCurveNurbsVertexCount}_i$

### `uvCurveNurbsWeights`

Weight component, $w$, for each control vertex.

Weights must be positive, $w \gt 0$. Points are not pre-weighted.

- **Type:** `integer`
- **Required:** No
- **Minimum:** $\geqslant 0$
- **Count:** $\sum_{i=1}^{N_\text{uvCurve}} \text{uvCurveNurbsVertexCount}_i$

## Optional Dependency on `KHR_accessor_float16`

Extension `KHR_accessor_float16` defines component type `5131` (HALF).

Accessors referenced by properties in `KHR_brep_curve_nurbs` may use component type `5131`
(HALF) when meeting three conditions:

- 1. `KHR_brep_curve_nurbs` schema allows component type `5131` for the referencing property.
- 2. The `extensionsUsed` array includes `KHR_accessor_float16`.
- 3. The asset meets at least one of these criteria:
  - The `extensionsRequired` array includes `KHR_accessor_float16`.
  - The `extensionsRequired` array does not include `KHR_brep_surface_nurbs`.

## Optional Dependency on `KHR_accessor_float64`

Extension `KHR_accessor_float64` defines component type `5130` (DOUBLE).

Accessors referenced by properties in `KHR_brep_curve_nurbs` may use component type `5130`
(DOUBLE) when meeting three conditions:

- 1. `KHR_brep_curve_nurbs` schema allows component type `5130` for the referencing property.
- 2. The `extensionsUsed` array includes `KHR_accessor_float64`.
- 3. The asset meets at least one of these criteria:
  - The `extensionsRequired` array includes `KHR_accessor_float64`.
  - The `extensionsRequired` array does not include `KHR_brep_surface_nurbs`.
