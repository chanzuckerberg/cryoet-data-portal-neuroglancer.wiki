The following will contain examples for converting and viewing data. You can paste the linked JSON into https://neuroglancer-demo.appspot.com to view it.

## Creating the state for a tomogram layer

Tomograms are already in the compatible zarr format, so don't need to be converted. Only the state needs to be created.

```Python
import json

from cryoet_data_portal_neuroglancer.state_generator import (
    generate_image_layer,
    combine_json_layers,
)

# Point to some local zarr data - here served by a CORS webserver
SOURCE = "https://files.cryoetdataportal.cziscience.com/10083/dga2019-12-05-17/Tomograms/VoxelSpacing10.448/CanonicalTomogram/dga2019-12-05-17.zarr"

layer_img_json = generate_image_layer(
    source=SOURCE,
    scale=(1.0, 1.0, 1.0),
    size={"x": 1.0, "y": 1.0, "z": 1.0},
    name="Test non-VR",
    mean=10.0,
    rms=20.0,
)

layer_vr_img_json = generate_image_layer(
    source=SOURCE,
    scale=(1.0, 1.0, 1.0),
    size={"x": 1.0, "y": 1.0, "z": 1.0},
    name="Test VR",
    mean=-15.0,
    rms=20.0,
    has_volume_rendering_shader=True,
)

json_output = combine_json_layers([layer_img_json, layer_vr_img_json], 1.0)

json.dump(json_output, open("image_volume_layer.json", "w"), indent=2)
```

<details>
  <summary>See full JSON state</summary>

```JSON
{
  "dimensions": {
    "x": [
      1.0,
      "m"
    ],
    "y": [
      1.0,
      "m"
    ],
    "z": [
      1.0,
      "m"
    ]
  },
  "crossSectionScale": 1,
  "projectionOrientation": [
    0.3826834323650898,
    0.0,
    0.0,
    0.9238795325112867
  ],
  "layers": [
    {
      "type": "image",
      "name": "Test non-VR",
      "source": {
        "url": "zarr://https://files.cryoetdataportal.cziscience.com/10083/dga2019-12-05-17/Tomograms/VoxelSpacing10.448/CanonicalTomogram/dga2019-12-05-17.zarr",
        "transform": {
          "outputDimensions": {
            "x": [
              1.0,
              "m"
            ],
            "y": [
              1.0,
              "m"
            ],
            "z": [
              1.0,
              "m"
            ]
          },
          "inputDimensions": {
            "x": [
              1.0,
              "m"
            ],
            "y": [
              1.0,
              "m"
            ],
            "z": [
              1.0,
              "m"
            ]
          }
        }
      },
      "opacity": 0.51,
      "tab": "rendering",
      "visible": true,
      "shader": "#uicontrol invlerp contrast\n#uicontrol bool invert_contrast checkbox\n\nfloat get_contrast() {\n  return invert_contrast ? 1.0 - contrast() : contrast();\n}\n\nvoid main() {\n  float outputValue;\n  outputValue = get_contrast();\n  emitGrayscale(outputValue);\n}",
      "shaderControls": {
        "contrast": {
          "range": [
            -50.0,
            70.0
          ],
          "window": [
            -62.0,
            82.0
          ]
        }
      },
      "_position": [
        0.0,
        0.0,
        0.0
      ],
      "_crossSectionScale": 1,
      "_projectionScale": 1.1
    },
    {
      "type": "image",
      "name": "Test VR",
      "source": {
        "url": "zarr://https://files.cryoetdataportal.cziscience.com/10083/dga2019-12-05-17/Tomograms/VoxelSpacing10.448/CanonicalTomogram/dga2019-12-05-17.zarr",
        "transform": {
          "outputDimensions": {
            "x": [
              1.0,
              "m"
            ],
            "y": [
              1.0,
              "m"
            ],
            "z": [
              1.0,
              "m"
            ]
          },
          "inputDimensions": {
            "x": [
              1.0,
              "m"
            ],
            "y": [
              1.0,
              "m"
            ],
            "z": [
              1.0,
              "m"
            ]
          }
        }
      },
      "opacity": 0.51,
      "tab": "rendering",
      "visible": true,
      "volumeRenderingDepthSamples": 256,
      "shader": "#uicontrol invlerp contrast\n#uicontrol bool invert_contrast checkbox\n#uicontrol invlerp contrast3D\n#uicontrol bool invert_contrast3D checkbox\n\nfloat get_contrast() {\n  return invert_contrast ? 1.0 - contrast() : contrast();\n}\nfloat get_contrast3D() {\n  return invert_contrast3D ? 1.0 - contrast3D() : contrast3D();\n}\n\nvoid main() {\n  float outputValue;\n  if (VOLUME_RENDERING) {\n    outputValue = get_contrast3D();\n    emitIntensity(outputValue);\n  } else {\n    outputValue = get_contrast();\n  }\n  emitGrayscale(outputValue);\n}",
      "shaderControls": {
        "contrast": {
          "range": [
            -75.0,
            45.0
          ],
          "window": [
            -87.0,
            57.0
          ]
        },
        "contrast3D": {
          "range": [
            -75.0,
            45.0
          ],
          "window": [
            -87.0,
            57.0
          ]
        }
      },
      "_position": [
        0.0,
        0.0,
        0.0
      ],
      "_crossSectionScale": 1,
      "_projectionScale": 1.1
    }
  ],
  "selectedLayer": {
    "visible": true,
    "layer": "Test non-VR"
  },
  "crossSectionBackgroundColor": "#000000",
  "layout": "4panel",
  "position": [
    0.0,
    0.0,
    0.0
  ],
  "projectionScale": 1.1
}
```

</details>

## Converting a set of oriented points as annotations and creating a state

```Python

import json
from pathlib import Path
from typing import Any

import ndjson
from cryoet_data_portal_neuroglancer.precompute.points import (
    encode_annotation,
)
from cryoet_data_portal_neuroglancer.state_generator import (
    generate_oriented_point_layer,
)

def load_data(
    metadata_path: Path, annotations_path: Path
) -> tuple[dict[str, Any], list[dict[str, Any]]]:
    """Load in the metadata (json) and annotations (ndjson) files."""
    with open(metadata_path, mode="r") as f:
        metadata = json.load(f)
    with open(annotations_path, mode="r") as f:
        annotations = ndjson.load(f)
    return metadata, annotations


JSON_PATH = Path(
    r"/media/starfish/LargeSSD/data/cryoET/data/Annotations-test-run/100-proton_transporting_atp_synthase_complex-1.0.json"
)

OUTPUT_PATH = Path(r"/media/starfish/LargeSSD/data/cryoET/data/converted-01122021/")

metadata, data = load_data(
    JSON_PATH, JSON_PATH.with_name(JSON_PATH.stem + "_orientedpoint.ndjson")
)

encode_annotation(
    data, metadata, OUTPUT_PATH, 0.784, shard_by_id=(0, 10), is_oriented=True
)

SOURCE = "http://127.0.0.1:9000/converted-01122021/"

output = generate_oriented_point_layer(
    source=SOURCE,
    name="Test Oriented Points",
    color="#FF0000",
    point_size_multiplier=0.5,
    line_width=2.0,
    is_visible=True,
    is_instance_segmentation=False,
)
json.dump(output, "output.json")

```

<details>
<summary>See JSON state for this layer</summary>

```JSON

{
      "type": "annotation",
      "name": "Test Oriented Points",
      "source": {
        "url": "precomputed://http://127.0.0.1:9000/converted-01122021/",
        "transform": {
          "outputDimensions": {
            "x": [
              1.0,
              "m"
            ],
            "y": [
              1.0,
              "m"
            ],
            "z": [
              1.0,
              "m"
            ]
          },
          "inputDimensions": {
            "x": [
              1.0,
              "m"
            ],
            "y": [
              1.0,
              "m"
            ],
            "z": [
              1.0,
              "m"
            ]
          }
        }
      },
      "tab": "rendering",
      "visible": true,
      "shader": "#uicontrol float pointScale slider(min=0.01, max=2.0, step=0.01)\n#uicontrol float lineWidth slider(min=0.01, max=4.0, step=0.01)\n#uicontrol float opacity slider(min=0.0, max=1.0, step=0.01)\n#uicontrol vec3 color color\n\nvoid main() {\n  if (opacity == 0.0) discard;\n  setLineWidth(lineWidth);\n  setLineColor(vec4(prop_line_color(), opacity));\n  setEndpointMarkerSize(pointScale * prop_diameter(), pointScale * 0.5 * prop_diameter());\n  setEndpointMarkerColor(vec4(color, opacity));\n  setEndpointMarkerBorderWidth(0.1);\n  setEndpointMarkerBorderColor(vec4(0.0, 0.0, 0.0, opacity));\n}",
      "shaderControls": {
        "pointScale": 0.5,
        "opacity": 1.0,
        "color": "#FF0000",
        "lineWidth": 2.0
      }
    }

```

</details>

## Converting a set of non-oriented points as annotations and creating a state

```Python

import json

import ndjson
from typing import Any
from cryoet_data_portal_neuroglancer.precompute.points import (
    encode_annotation,
)
from cryoet_data_portal_neuroglancer.state_generator import (
    generate_point_layer,
    combine_json_layers,
)
from pathlib import Path


def load_data(
    metadata_path: Path, annotations_path: Path
) -> tuple[dict[str, Any], list[dict[str, Any]]]:
    """Load in the metadata (json) and annotations (ndjson) files."""
    with open(metadata_path, mode="r") as f:
        metadata = json.load(f)
    with open(annotations_path, mode="r") as f:
        annotations = ndjson.load(f)
    return metadata, annotations


JSON_PATH = Path(
    r"/media/starfish/LargeSSD/data/cryoET/data/10000_TS_26/Annotations/sara_goetz-fatty_acid_synthase-1.0.json"
)

OUTPUT_PATH = Path(r"/media/starfish/LargeSSD/data/cryoET/data/new_fatty_acid_synthase")

metadata, data = load_data(JSON_PATH, JSON_PATH.with_suffix(".ndjson"))

encode_annotation(data, metadata, OUTPUT_PATH, 1.0, shard_by_id=None)

SOURCE = "http://127.0.0.1:9000/new_fatty_acid_synthase/"

output = generate_point_layer(
    source=SOURCE,
    name="Test Points",
    color="#FF00FF",
    point_size_multiplier=1.2,
    is_instance_segmentation=True,
)
json.dump(output, open("point_layer.json", "w"), indent=2)

```

<details>
<summary>See JSON state for this layer</summary>

```JSON

{
      "type": "annotation",
      "name": "Test Points",
      "source": {
        "url": "precomputed://http://127.0.0.1:9000/new_fatty_acid_synthase/",
        "transform": {
          "outputDimensions": {
            "x": [
              1.0,
              "m"
            ],
            "y": [
              1.0,
              "m"
            ],
            "z": [
              1.0,
              "m"
            ]
          },
          "inputDimensions": {
            "x": [
              1.0,
              "m"
            ],
            "y": [
              1.0,
              "m"
            ],
            "z": [
              1.0,
              "m"
            ]
          }
        }
      },
      "tab": "rendering",
      "visible": true,
      "shader": "#uicontrol float pointScale slider(min=0.01, max=2.0, step=0.01)\n#uicontrol float opacity slider(min=0.0, max=1.0, step=0.01)\n\nvoid main() {\n  if (opacity == 0.0) discard;\n  setColor(vec4(prop_color(), opacity));\n  setPointMarkerSize(pointScale * prop_diameter());\n  setPointMarkerBorderWidth(0.1);\n  setPointMarkerBorderColor(vec4(0.0, 0.0, 0.0, opacity));\n}",
      "shaderControls": {
        "pointScale": 1.2,
        "opacity": 1.0
      }
    }
```

</details>

## Converting a GLB mesh file to a precomputed mesh representing oriented points and creating a state

```Python
import json

from cryoet_data_portal_neuroglancer.precompute.instance_mesh import (
    encode_oriented_mesh,
)
from cryoet_data_portal_neuroglancer.state_generator import (
    generate_oriented_point_mesh_layer,
)
from cryoet_data_portal_neuroglancer.io import load_glb_file, load_oriented_point_data
from pathlib import Path
from cryoet_data_portal_neuroglancer.precompute.mesh import (
    generate_mesh_from_lods,
)

# Optional: set up logging to debug
# import logging
# logging.basicConfig(level=logging.DEBUG, force=True)

# Setup input and output paths
ANNOTATION_JSON_PATH = Path(
    r"/media/starfish/LargeSSD/data/cryoET/data/Annotations-test-run/100-proton_transporting_atp_synthase_complex-1.0.json"
)
GLB_MESH_PATH = Path(
    r"/media/starfish/LargeSSD/data/cryoET/data/meshes-oriented/atpase.glb"
)
OUTPUT_PATH = Path(r"/media/starfish/LargeSSD/data/cryoET/data/converted-01122021/")
SOURCE = "http://localhost:1337"


# Load the oriented point data and the mesh
metadata, data = load_oriented_point_data(
    ANNOTATION_JSON_PATH,
    ANNOTATION_JSON_PATH.with_name(ANNOTATION_JSON_PATH.stem + "_orientedpoint.ndjson"),
)
scene = load_glb_file(GLB_MESH_PATH)

# Convert the mesh to a precomputed format oriented mesh
oriented_mesh_at_each_lod = encode_oriented_mesh(
    scene,
    data,
    max_lod=2,
    max_faces_for_first_lod=10e6,
    decimation_aggressiveness=5.5,
)
generate_mesh_from_lods(
    oriented_mesh_at_each_lod, OUTPUT_PATH / "meshoutput", min_mesh_chunk_dim=2
)

# Create and save the related JSON state for that layer
layer_json = generate_oriented_point_mesh_layer(
    source=SOURCE,
    name="Test oriented point mesh",
    color="#FF0000",
    scale=0.784 * 1e-9,
)
json.dump(layer_json, open("oriented_point_mesh_layer.json", "w"), indent=2)

# To serve and view the files, you can run something like:
from cloudvolume import CloudVolume
from cryoet_data_portal_neuroglancer.state_generator import combine_json_layers

full_json_state = combine_json_layers([layer_json], 0.784 * 1e-9)
json.dump(full_json_state, open("full_json_state.json", "w"), indent=2)
# Paste above state into the viewer

volume = CloudVolume(f"file://{(OUTPUT_PATH / 'meshoutput').resolve()}")
volume.viewer(port=1337)
```

<details>
<summary>See JSON state for this layer</summary>

```JSON
{
  "type": "segmentation",
  "name": "Test oriented point mesh",
  "source": {
    "url": "precomputed://http://localhost:1337",
    "transform": {
      "outputDimensions": {
        "x": [
          7.840000000000001e-10,
          "m"
        ],
        "y": [
          7.840000000000001e-10,
          "m"
        ],
        "z": [
          7.840000000000001e-10,
          "m"
        ]
      },
      "inputDimensions": {
        "x": [
          7.840000000000001e-10,
          "m"
        ],
        "y": [
          7.840000000000001e-10,
          "m"
        ],
        "z": [
          7.840000000000001e-10,
          "m"
        ]
      }
    },
    "subsources": {
      "default": true,
      "mesh": true
    },
    "enableDefaultSubsources": false
  },
  "tab": "rendering",
  "selectedAlpha": 1,
  "hoverHighlight": false,
  "segments": [
    1
  ],
  "segmentDefaultColor": "#FF0000",
  "visible": true
}
```

</details>

## Converting a GLB mesh file to a precomputed mesh and creating a state

```Python
import json
from pathlib import Path

from cryoet_data_portal_neuroglancer.io import load_glb_file
from cryoet_data_portal_neuroglancer.precompute.mesh import (
    generate_multiresolution_mesh,
)
from cryoet_data_portal_neuroglancer.state_generator import (
    generate_mesh_layer,
)

MESH_PATH = Path(
    r"/media/starfish/LargeSSD/data/cryoET/data/meshes-oriented/atpase.glb"
)
OUTPUT_PATH = Path(r"/media/starfish/LargeSSD/data/cryoET/data/converted-01122021/")
SOURCE = "http://localhost:1337"

# Load and convert the mesh to a precomputed format
scene = load_glb_file(MESH_PATH)
generate_multiresolution_mesh(
    scene, OUTPUT_PATH / "glb_mesh_converted", min_mesh_chunk_dim=16, max_lod=2
)

# Create the JSON layer state for the mesh
layer_json = generate_mesh_layer(
    source=SOURCE,
    name="Test mesh",
    color="#FFFF00",
    scale=0.784 * 1e-9,
)
json.dump(layer_json, open("mesh.json", "w"), indent=2)

# To serve the mesh, can run something like:
from cloudvolume import CloudVolume

volume = CloudVolume(f"file://{(OUTPUT_PATH / 'glb_mesh_converted').resolve()}")
volume.viewer(port=1337)
```

<details>
<summary>See JSON state for this layer</summary>

```JSON
{
  "type": "segmentation",
  "name": "Test mesh",
  "source": {
    "url": "precomputed://http://localhost:1337",
    "transform": {
      "outputDimensions": {
        "x": [
          7.840000000000001e-10,
          "m"
        ],
        "y": [
          7.840000000000001e-10,
          "m"
        ],
        "z": [
          7.840000000000001e-10,
          "m"
        ]
      },
      "inputDimensions": {
        "x": [
          7.840000000000001e-10,
          "m"
        ],
        "y": [
          7.840000000000001e-10,
          "m"
        ],
        "z": [
          7.840000000000001e-10,
          "m"
        ]
      }
    },
    "subsources": {
      "default": true,
      "mesh": true
    },
    "enableDefaultSubsources": false
  },
  "tab": "rendering",
  "selectedAlpha": 1,
  "hoverHighlight": false,
  "segments": [
    1
  ],
  "segmentDefaultColor": "#FFFF00",
  "visible": true
}
```

</details>

## Converting a segmentation to a precomputed format segmentation and creating a multi-resolution mesh and related state

```Python
import json
from pathlib import Path
import logging
from cryoet_data_portal_neuroglancer.precompute.segmentation_mask import (
    encode_segmentation,
)
from cryoet_data_portal_neuroglancer.state_generator import (
    generate_segmentation_mask_layer,
)

# Set up logging to info level
logging.basicConfig(level=logging.INFO, force=True)

INPUT_FILENAME = r"/media/starfish/LargeSSD/data/cryoET/data/00004_MT_ground_truth_zarr"
OUTPUT_PATH = Path(r"/media/starfish/LargeSSD/data/cryoET/data/new_MT_converted_mesh/")
SOURCE = "http://localhost:1337"

encode_segmentation(
    filename=INPUT_FILENAME,
    output_path=OUTPUT_PATH,
    resolution=(1.048, 1.048, 1.048),
    max_lod=2,
    include_mesh=True,
    delete_existing=True,
    fast_bounding_box=True,
    max_simplification_error_in_voxels=4,
    min_mesh_chunk_dim=8,
    labels_dict={1: "mitochondria membrane"},
)

layer_json = generate_segmentation_mask_layer(
    source=SOURCE,
    name="Test segmentation with mesh",
    scale=1.048,
    color="#FF0000",
)
json.dump(layer_json, open("segmentation_with_mesh.json", "w"), indent=2)

# To serve the segmentation, can run something like:
from cloudvolume import CloudVolume

volume = CloudVolume(f"file://{OUTPUT_PATH.resolve()}")
volume.viewer(port=1337)
```

<details>
<summary>See JSON state for this layer</summary>

```JSON
{
  "type": "segmentation",
  "name": "Test segmentation with mesh",
  "source": {
    "url": "precomputed://http://localhost:1337",
    "transform": {
      "outputDimensions": {
        "x": [
          1.048,
          "m"
        ],
        "y": [
          1.048,
          "m"
        ],
        "z": [
          1.048,
          "m"
        ]
      },
      "inputDimensions": {
        "x": [
          1.048,
          "m"
        ],
        "y": [
          1.048,
          "m"
        ],
        "z": [
          1.048,
          "m"
        ]
      }
    },
    "subsources": {
      "default": true,
      "mesh": true
    },
    "enableDefaultSubsources": false
  },
  "tab": "rendering",
  "selectedAlpha": 1,
  "hoverHighlight": false,
  "segments": [
    1
  ],
  "segmentDefaultColor": "#FF0000",
  "visible": true
}
```

</details>

## Converting multiple meshes into a single precomputed mesh and creating a state

See the file at `manual_tests/many_mesh_to_precompute.py` for an example of how to convert multiple meshes into a single precomputed mesh and create a state for it.