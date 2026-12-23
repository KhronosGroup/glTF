<!--
Copyright 2026 The Khronos Group Inc.
SPDX-License-Identifier: CC-BY-4.0
-->

# KHR\_node\_viewing\_constraints

## Contributors

- Zhao Xin, Huawei
- Chenxi Tu, Huawei
- Kangying Cai, Huawei
- Nima Davari, Huawei

## Status

Initial Draft

## Dependencies

Written against the glTF 2.0 spec.

## Overview

Viewing constraint information describes constraints on the viewing perspective range parameters for users viewing 3D scenes or objects. The viewing perspective range parameters include the viewing angle and the viewing distance. Viewers and engines can use these constraints to limit camera movement and rotation during interaction, so that the asset is presented within the range intended by its author.

Viewing constraints are applicable to any glTF content. Typical motivations include:

* Content reconstructed or captured from a finite set of viewpoints, such as 3D Gaussian splatting or photogrammetry assets, is only valid within a limited range of viewing angles. When the user's viewing angle exceeds that range, the visual quality may degrade due to an insufficient amount of source data or missing data, resulting in artifacts such as edge blurring and missing surfaces. Viewing angle constraints ensure that the user's viewing angle does not exceed the valid range of the content.
* Viewing distance constraints limit the minimum and maximum distance between the user and the objects in the scene. This prevents the viewing position from being too close or overlapping with the scene models, and avoids cases where the model appears too small or its details become unidentifiable due to excessive distance.
* Authors may also use viewing constraints to guide users toward curated viewpoints and interaction ranges for any asset, regardless of how the content was created.

The extension is located in the `extensions` property of a node. The `modes` property is an array that can include multiple viewing formats for 3D assets, and the specific viewing format is designated by the `type` property of each array element. Valid values of `type` are `"egocentricSixDof"`, `"allocentricSixDof"`, and `"egocentricThreeDof"`, which correspond to the egocentric 6DoF viewing format, the allocentric 6DoF viewing format, and the 3DoF viewing format, respectively.

## glTF Schema Updates

The extension object is placed in the `extensions` property of a node and contains the following property:

|           | Type      | Description | Required |
| --------- | --------- | ----------- | -------- |
| **modes** | `object[]` | Array of viewing format constraint objects. The array MUST contain at least one element. Each object contains a `type` property and a property matching the value of `type` that holds the constraints of that viewing format. | :white_check_mark: Yes |

The extension MUST be listed in the top-level `extensionsUsed` array when used. Since the extension does not affect correct loading and basic display of the asset, it SHOULD NOT be listed in `extensionsRequired`.

### Egocentric 6DoF Viewing Format

In the egocentric 6DoF viewing format, an observer is located inside a 3D scene or model, observing the environment outward from a first-person or immersive perspective. The visual experience primarily emphasizes immersion and spatial consistency. The typical interaction control model for the egocentric 6DoF viewing format is the first-person control model, which simulates the movement and viewpoint rotation of a first-person observer.

When `type` is `"egocentricSixDof"`, the modes array element contains an `egocentricSixDof` object with the following properties:

|                              | Type         | Description | Required |
| ---------------------------- | ------------ | ----------- | -------- |
| **cameraBoundingBox.center** | `number[3]`  | Coordinates (x, y, z) of the center of the bounding box for the camera position. This bounding box restricts the range within which the camera can move. | No |
| **cameraBoundingBox.size**   | `number[3]`  | Edge lengths of the bounding box for the camera position along the x, y, and z axes. This bounding box restricts the range within which the camera can move. | No |

### Allocentric 6DoF Viewing Format

In the allocentric 6DoF viewing format, the observer is located outside the 3D model or scene, observing the object from an external viewpoint. The visual experience primarily emphasizes holistic perception and appearance demonstration. The typical interaction control model for the allocentric 6DoF viewing format is the trackball control model, in which the camera rotates around and observes the 3D object or scene center.

When `type` is `"allocentricSixDof"`, the modes array element contains an `allocentricSixDof` object with the following properties:

|                              | Type        | Description | Required |
| ---------------------------- | ----------- | ----------- | -------- |
| **azimuthRange**             | `number[2]` | Constraints on the horizontal azimuthal angle range, representing the angle range within which a user can rotate horizontally, in radians. | No, default `[-π, π]` |
| **polarRange**               | `number[2]` | Constraints on the vertical polar angle range, representing the angle range within which a user can rotate vertically, in radians. | No, default `[0, π]` |
| **distanceRange**            | `number[2]` | Constraints on the distance range between the camera and the interaction target center. | No, default `[0, +∞)` |
| **target**                   | `number[3]` | Coordinates (x, y, z) of the interaction target center. | No, default `[0, 0, 0]` |
| **targetBoundingBox.center** | `number[3]` | Coordinates (x, y, z) of the center of the bounding box for the interaction target center. This bounding box restricts the range within which the interaction target center can move. | No |
| **targetBoundingBox.size**   | `number[3]` | Edge lengths of the bounding box for the interaction target center along the x, y, and z axes. This bounding box restricts the range within which the interaction target center can move. | No |

### 3DoF Viewing Format

In the 3DoF viewing format, the observer's position is fixed, and only rotational observation is permitted. Movement within the 3D scene is not allowed; only viewpoint rotations, including pitch, yaw, and roll, are permitted. The visual experience primarily emphasizes directional perception, and perspective changes brought by translational movement cannot be obtained.

When `type` is `"egocentricThreeDof"`, the modes array element contains an `egocentricThreeDof` object with the following properties:

|               | Type        | Description | Required |
| ------------- | ----------- | ----------- | -------- |
| **pitchRange** | `number[2]` | Constraints on the pitch angle range (up and down rotation), representing the angle range within which a user can rotate vertically, in radians. | No, default `[-π, π]` |
| **yawRange**   | `number[2]` | Constraints on the yaw angle range (left and right rotation), representing the angle range within which a user can rotate horizontally, in radians. | No, default `[-π, π]` |
| **rollRange**  | `number[2]` | Constraints on the roll angle range (rotation around the line-of-sight direction), representing the angle range within which the user can rotate around the camera's optical axis, in radians. | No, default `[-π, π]` |

### JSON Example

```json
{
    "extensionsUsed": [
        "KHR_node_viewing_constraints"
    ],
    "nodes": [{
        "extensions": {
            "KHR_node_viewing_constraints": {
                "modes": [{
                    "type": "egocentricSixDof",
                    "egocentricSixDof": {
                        "cameraBoundingBox": {
                            "center": [0.0, 1.6, 0.0],
                            "size": [2.0, 1.0, 2.0]
                        }
                    }
                }, {
                    "type": "allocentricSixDof",
                    "allocentricSixDof": {
                        "azimuthRange": [-1.5708, 1.5708],
                        "polarRange": [0.0, 3.1416],
                        "distanceRange": [0.5, 10.0],
                        "target": [0.0, 0.0, 0.0],
                        "targetBoundingBox": {
                            "center": [0.0, 0.0, 0.0],
                            "size": [1.0, 1.0, 1.0]
                        }
                    }
                }, {
                    "type": "egocentricThreeDof",
                    "egocentricThreeDof": {
                        "pitchRange": [-1.5708, 1.5708],
                        "yawRange": [-3.1416, 3.1416],
                        "rollRange": [-0.7854, 0.7854]
                    }
                }]
            }
        }
    }]
}
```

### JSON Schema

* [KHR_node_viewing_constraints node extension object](schema/node.KHR_node_viewing_constraints.schema.json)

## Known Implementations

* TODO

## Resources

* T/UWA 050-2026, "Six Degrees of Freedom (6DoF) Interactive 3D Image Format", UHD World Association. This extension corresponds to the `UWA_viewing_constraints` extension defined in that document.
