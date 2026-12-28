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

### `edgeCurveNurbsVertexCount`

Number of control vertices, by edge curve.

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5121` (UNSIGNED_BYTE), `5123` (UNSIGNED_SHORT), or `5125` (UNSIGNED_INT)
- **Required:** No
- **Count:** $N_\text{edgeCurve}$

### `edgeCurveNurbsControlVertices`

Control vertices for all edge curves.

- **Accessor Type:** `"VEC3"`
- **Component Type(s):** `5131` (HALF), `5126` (FLOAT), or `5130` (DOUBLE)
- **Required:** No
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

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5121` (UNSIGNED_BYTE), `5123` (UNSIGNED_SHORT), or `5125` (UNSIGNED_INT)
- **Required:** No
- **Count:** $N_\text{edgeCurve}$

### `edgeCurveNurbsKnots`

Knot vectors defining curve parameterization.

For curve $i$, accessor contains $\text{edgeCurveNurbsOrder}_i + \text{edgeCurveNurbsVertexCount}_i$ entries. Entries **MUST** take on non-decreasing values. Knots are listed in multiplicity, e.g. $(0, 0, 1, 1)$.

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5131` (HALF), `5126` (FLOAT), or `5130` (DOUBLE)
- **Required:** No
- **Count:** $\sum_{i=1}^{N_\text{edgeCurve}} \text{edgeCurveNurbsOrder}_i + \text{edgeCurveNurbsVertexCount}_i$

### `edgeCurveNurbsWeights`

Weight component, $w$, for each control vertex.

Weights must be positive, $w \gt 0$. Points are not pre-weighted.

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5131` (HALF), `5126` (FLOAT), or `5130` (DOUBLE)
- **Required:** No
- **Count:** $\sum_{i=1}^{N_\text{edgeCurve}} \text{edgeCurveNurbsVertexCount}_i$

## WireEdge NURBS Curves

### WireEdge NURBS Curve Properties

### `wireEdgeCurveNurbsVertexCount`

Number of control vertices, by wire edge curve.

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5121` (UNSIGNED_BYTE), `5123` (UNSIGNED_SHORT), or `5125` (UNSIGNED_INT)
- **Required:** No
- **Count:** $N_\text{wireEdgeCurve}$

### `wireEdgeCurveNurbsControlVertices`

Control vertices for all wire edge curves.

- **Accessor Type:** `"VEC3"`
- **Component Type(s):** `5131` (HALF), `5126` (FLOAT), or `5130` (DOUBLE)
- **Required:** No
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

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5121` (UNSIGNED_BYTE), `5123` (UNSIGNED_SHORT), or `5125` (UNSIGNED_INT)
- **Required:** No
- **Count:** $N_\text{wireEdgeCurve}$

### `wireEdgeCurveNurbsKnots`

Knot vectors defining wire edge curve parameterization.

For curve $i$, accessor contains $\text{wireEdgeCurveNurbsOrder}_i + \text{wireEdgeCurveNurbsVertexCount}_i$ entries. Entries **MUST** take on non-decreasing values. Knots are listed in multiplicity, e.g. $(0, 0, 1, 1)$.

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5131` (HALF), `5126` (FLOAT), or `5130` (DOUBLE)
- **Required:** No
- **Count:** $\sum_{i=1}^{N_\text{wireEdgeCurve}} \text{wireEdgeCurveNurbsOrder}_i + \text{wireEdgeCurveNurbsVertexCount}_i$

### `wireEdgeCurveNurbsWeights`

Weight component, $w$, for each control vertex.

Weights must be positive, w>0. Points are not pre-weighted.

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5131` (HALF), `5126` (FLOAT), or `5130` (DOUBLE)
- **Required:** No
- **Count:** $\sum_{i=1}^{N_\text{wireEdgeCurve}} \text{wireEdgeCurveNurbsVertexCount}_i$

## UV NURBS Curves

### UV NURBS Curve Properties

### `uvCurveNurbsVertexCount`

Number of UV curve control vertices, by edge-use. Zero implies no UV curve for this edge-use.

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5121` (UNSIGNED_BYTE), `5123` (UNSIGNED_SHORT), or `5125` (UNSIGNED_INT)
- **Required:** No
- **Count:** $N_\text{uvCurve}$

### `uvCurveNurbsControlVertices`

Control vertices for all UV curves.

- **Accessor Type:** `"VEC2"`
- **Component Type(s):** `5131` (HALF), `5126` (FLOAT), or `5130` (DOUBLE)
- **Required:** No
- **Count:** $\sum_{i=1}^{N_\text{uvCurve}} \text{uvCurveNurbsVertexCount}_i$

### `uvCurveNurbsOrder`

UV curve Order (Degree + 1), by edge-use. Zero implies no UV curve for this edge-use.

When non-zero, order is positive and equals the degree of the evaluated polynomial basis plus $1$. For a given curve, the order _MUST NOT_ exceed the number of control vertices.

$$ \begin{aligned}
\text{uvCurveNurbsOrder}_i &= \text{degree}_i + 1 \quad \\
\text{uvCurveNurbsOrder}_i &\le \text{uvCurveNurbsVertexCount}_i \\
(\text{uvCurveNurbsOrder}_i &\gt 0)
\end{aligned}
$$

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5121` (UNSIGNED_BYTE), `5123` (UNSIGNED_SHORT), or `5125` (UNSIGNED_INT)
- **Required:** No
- **Count:** $N_\text{uvCurve}$

### `uvCurveNurbsKnots`

Knot vectors defining UV curve parameterization.

For curve $i$, accessor contains $\text{uvCurveNurbsOrder}_i + \text{uvCurveNurbsVertexCount}_i$ entries. Entries **MUST** take on non-decreasing values. Knots are listed in multiplicity, e.g. $(0, 0, 1, 1)$.

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5131` (HALF), `5126` (FLOAT), or `5130` (DOUBLE)
- **Required:** No
- **Count:** $\sum_{i=1}^{N_\text{uvCurve}} \text{uvCurveNurbsOrder}_i + \text{uvCurveNurbsVertexCount}_i$

### `uvCurveNurbsWeights`

Weight component, $w$, for each control vertex.

Weights must be positive, $w \gt 0$. Points are not pre-weighted.

- **Accessor Type:** `"SCALAR"`
- **Component Type(s):** `5131` (HALF), `5126` (FLOAT), or `5130` (DOUBLE)
- **Required:** No
- **Count:** $\sum_{i=1}^{N_\text{uvCurve}} \text{uvCurveNurbsVertexCount}_i$

## Optional Dependency on `KHR_accessor_float16`

Extension `KHR_accessor_float16` defines component type `5131` (HALF).

Accessors referenced by properties in `KHR_brep_curve_nurbs` may use component type `5131`
(HALF) when meeting three conditions:

- 1. `KHR_brep_curve_nurbs` schema allows component type `5131` for the referencing property.
- 2. The `extensionsUsed` array includes `KHR_accessor_float16`.
- 3. The asset meets at least one of these criteria:
  - The `extensionsRequired` array includes `KHR_accessor_float16`.
  - The `extensionsRequired` array does not include `KHR_brep_curve_nurbs`.

## Optional Dependency on `KHR_accessor_float64`

Extension `KHR_accessor_float64` defines component type `5130` (DOUBLE).

Accessors referenced by properties in `KHR_brep_curve_nurbs` may use component type `5130`
(DOUBLE) when meeting three conditions:

- 1. `KHR_brep_curve_nurbs` schema allows component type `5130` for the referencing property.
- 2. The `extensionsUsed` array includes `KHR_accessor_float64`.
- 3. The asset meets at least one of these criteria:
  - The `extensionsRequired` array includes `KHR_accessor_float64`.
  - The `extensionsRequired` array does not include `KHR_brep_curve_nurbs`.
