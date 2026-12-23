<!--
Copyright 2026 The Khronos Group Inc.
SPDX-License-Identifier: CC-BY-4.0
-->

# KHR\_node\_camera\_label

## Contributors

- Kangying Cai, Huawei
- Zhao Xin, Huawei
- Chenxi Tu, Huawei
- Nima Davari, Huawei
- Ying Hu, MLS Lab
- Xuerui Ma, MLS Lab

## Status

Initial Draft

## Dependencies

Written against the glTF 2.0 spec.

## Overview

The `nodes` array of a glTF asset can reference one or more cameras. This extension indicates label information of a camera node, including:

* Camera type: whether the camera is a _viewing camera_. A viewing camera is a camera node whose information can be used to set the initial viewpoint for viewing or interaction, serving real-time browsing and interactive scene presentation.
* Recommended display devices: the recommended display devices for the corresponding camera.

The extension is located in the `extensions` property of a node that has a `camera` property. It provides informative hints related to viewing and presentation. Implementations can choose whether to use this extension during loading and parsing, without affecting the correct loading and basic display of the asset.

## glTF Schema Updates

The extension object is placed in the `extensions` property of a node and contains the following properties:

|             | Type       | Description | Required |
| ----------- | ---------- | ----------- | -------- |
| **default** | `boolean`  | Specifies whether the camera node is a viewing camera. When `true`, the camera node is a viewing camera and its camera parameters meet the requirements of the initial camera parameters. When `false` or undefined, the camera node is not a viewing camera. | No, default: `false` |
| **devices** | `string[]` | Identifies one or more recommended display devices for the camera node. When present, the array MUST contain at least one element; otherwise, this property SHOULD be omitted. Valid values are `"phone"` (mobile devices), `"hmd"` (head-mounted displays), `"tablet"` (tablet devices), `"tv"` (television or large-screen display devices), and `"pc"` (desktop or laptop computers). | No |

The extension MUST be listed in the top-level `extensionsUsed` array when used. Since the extension does not affect correct loading and basic display of the asset, it SHOULD NOT be listed in `extensionsRequired`.

### JSON Example

```json
{
    "extensionsUsed": [
        "KHR_node_camera_label"
    ],
    "cameras": [{
        "type": "perspective",
        "perspective": {
            "yfov": 0.9
        }
    }],
    "nodes": [{
        "camera": 0,
        "extensions": {
            "KHR_node_camera_label": {
                "default": true,
                "devices": ["hmd", "pc"]
            }
        }
    }]
}
```

### JSON Schema

* [KHR_node_camera_label node extension object](schema/node.KHR_node_camera_label.schema.json)

## Known Implementations

* TODO

## Resources

* T/UWA 050-2026, "Six Degrees of Freedom (6DoF) Interactive 3D Image Format", UHD World Association. This extension corresponds to the `UWA_user_camera_label` extension defined in that document.
