<!--
Copyright 2026 The Khronos Group Inc.
SPDX-License-Identifier: CC-BY-4.0
-->

# KHR\_camera\_trajectory\_label

## Contributors

- Zhao Xin, Huawei
- Chenxi Tu, Huawei
- Kangying Cai, Huawei
- Nima Davari, Huawei
- Ying Hu, MLS Lab
- Xuerui Ma, MLS Lab

## Status

Initial Draft

## Dependencies

Written against the glTF 2.0 spec.

## Overview

Camera trajectory parameters provide a unified and reproducible description of camera motion to support a consistent dynamic viewing experience across different playback environments. A camera trajectory describes the temporal variation of the camera, including changes in both camera pose and camera intrinsic parameters:

* Camera extrinsic parameters (pose): the camera's center coordinates and orientation at each point in time during the motion. These are stored using the `animations` property of glTF, animating the translation and rotation of the node that references the camera.
* Camera intrinsic parameters: for example, the field of view of the camera at each point in time during the motion. These are stored using the `animations` property of glTF together with the `KHR_animation_pointer` extension, targeting properties of the referenced camera.

A camera trajectory may be a captured trajectory, recorded during content acquisition, or a processed trajectory, obtained through processing, planning, or calculation. For example, a captured trajectory can be the camera motion recorded while photographing a real-world scene, which may then serve as the input viewpoints of a reconstruction process such as 3D Gaussian splatting training, while a processed trajectory can be a smooth fly-through generated from the captured trajectory.

This extension indicates label information of a camera trajectory parameter set stored in an animation, including:

* Camera trajectory type: identifies the type of the corresponding camera trajectory:
  * Captured trajectory: the original camera acquisition trajectory, e.g., the camera motion recorded during content capture.
  * Processed trajectory: a non-captured camera trajectory obtained through processing, planning, or calculation, e.g., a trajectory calculated or generated based on a captured trajectory.
* Recommended display devices: the recommended display devices for the corresponding camera trajectory.

The extension is located in the `extensions` property of an animation. It provides informative hints related to viewing and presentation during loading and parsing. Implementations can choose whether to use this extension, without affecting the correct loading and basic display of the asset.

## glTF Schema Updates

The extension object is placed in the `extensions` property of an animation and contains the following properties:

|             | Type       | Description | Required |
| ----------- | ---------- | ----------- | -------- |
| **type**    | `string`   | The type of the camera trajectory. Valid values are `"captured"` (captured trajectory parameters) and `"processed"` (processed trajectory parameters, that is, non-captured camera trajectories, such as trajectory parameters calculated or generated based on the captured trajectory). | No |
| **devices** | `string[]` | Identifies one or more recommended display devices for the camera trajectory. When present, the array MUST contain at least one element; otherwise, this property SHOULD be omitted. Valid values are `"phone"` (mobile devices), `"hmd"` (head-mounted displays), `"tablet"` (tablet devices), `"tv"` (television or large-screen display devices), and `"pc"` (desktop or laptop computers). | No |

The extension MUST be listed in the top-level `extensionsUsed` array when used. Since the extension does not affect correct loading and basic display of the asset, it SHOULD NOT be listed in `extensionsRequired`.

### JSON Example

```json
{
    "extensionsUsed": [
        "KHR_animation_pointer",
        "KHR_camera_trajectory_label"
    ],
    "animations": [{
        "channels": [{
            "sampler": 0,
            "target": {
                "node": 0,
                "path": "translation"
            }
        }],
        "samplers": [{
            "input": 0,
            "interpolation": "LINEAR",
            "output": 1
        }],
        "extensions": {
            "KHR_camera_trajectory_label": {
                "type": "captured",
                "devices": ["hmd"]
            }
        }
    }]
}
```

### JSON Schema

* [KHR_camera_trajectory_label animation extension object](schema/animation.KHR_camera_trajectory_label.schema.json)

## Known Implementations

* TODO

## Resources

* T/UWA 050-2026, "Six Degrees of Freedom (6DoF) Interactive 3D Image Format", UHD World Association. This extension corresponds to the `UWA_camera_trajectory_label` extension defined in that document.
* [KHR_animation_pointer](../KHR_animation_pointer/README.md) extension.
