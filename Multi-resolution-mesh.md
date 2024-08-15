# Multi-resolution mesh creation

There are three cases in which a neuroglancer precomputed mesh is required:

1. We have a segmentation volume, and we want to visualize it in 3D via a multi-resolution mesh.
2. We have a mesh (in GLB format usually), and we want to convert it to a multi-resolution mesh to be viewed in neuroglancer.
3. We have a number of oriented points, and a single mesh is desired to represent them each of them. We copy the mesh to each point, orient it, and then create a multi-resolution mesh representation of all the oriented meshes. The initial input mesh is usually in GLB format.

## Process

In all cases, the process is a combination of using the [Igneous package](https://github.com/seung-lab/igneous), along with some commonly used Python packages like `trimesh` and `zmesh`. We have included a number of patches to `Igneous` in this repository to modify the default behaviour of `Igneous`, and to make fixes in some cases. The process is as follows for the different cases:

## Case 1: Segmentation volume

1. We convert the input zarr segmentation volume to a neuroglancer precomputed format (compressed segmentation format) using the `precompute` package.
2. The precomputed segmentation is then converted to a multi-resolution mesh using our patched version of `Igneous`. The number of desired levels of the multi-resolution mesh can be specified (this may not always be reached, see limitations).
3. The volume is processed using marching cubes to create a mesh representation of the volume. After this it is encoded using Draco, and further processed to attempt to remove potential artifacts.

### Final output

The final output is a multi-resolution mesh in the neuroglancer precomputed format. This mesh is attached to the segmentation volume, which is also in the neuroglancer precomputed format. As such, the mesh and segmentation are linked and can be viewed together in neuroglancer in a single segmentation layer. The segmentation layer must have label 1 visible to view the mesh, and the mesh source should not be deactivated.

### Limitations

- The number of levels of detail may not be fully reached in the final multi-resolution mesh. This is related to the size of the input segmentation volume, the minumum size of an output chunk in the multi-resolution mesh, and the number of levels of detail requested.
  - Solution: Automatically reduce the minimum size of an output chunk in the multi-resolution mesh to try and match the requested levels of detail. However, it has to be capped at a certain point, because if the octree structure is too fine, visible artifacts may appear in the mesh.

## Case 2: GLB mesh

The mesh co-ordinates in this case are in pixel space. Nothing needs to be visible in the 3D viewer for this case.

### Final output

A segmentation layer with the multi-resolution mesh attached to it. The mesh is in the neuroglancer precomputed format, and the segmentation layer has no image data in it. Neuroglancer supports this. The image source can be deactivated, and the mesh source should not be deactivated. The segmentation layer should have label 1 visible to view the mesh.

## Case 3: Oriented points

1. We convert the input GLB mesh to meshes at multiple levels of detail. Each level of detail is decimated from the original mesh using `pyfqmr` to reduce the number of triangles.
2. For each level of detail, we compute how many triangles would be needed to store a copy of the mesh at each oriented point. This total triangle count is compared against a user provided triangle budget. The highest resolution level that has less triangles than the total triangle budget is selected as the first level of detail.
3. Based on the desired number of levels of detail in the final output neuroglancer multi-resolution mesh, we compute the minumum chunk size in the octree structure. The finer the chunk size, the more levels of detail can be achieved, but the more memory and time required.
4. At each level of detail, we create a full mesh for the scene by copying the input mesh (or decimated mesh, if at a level of detail above 0) to each point and orienting it.
5. Each full scene-mesh for the different levels of detail are then placed into a single octree structure using the chunk size from the previous step, which represents the multi-resolutiono mesh. The octree is encoded using Draco.

### Final output

The final output is a multi-resolution mesh in the neuroglancer precomputed format. This mesh is attached to a segmentation layer, but the segmentation layer has no image data in it. Neuroglancer supports this. The image source can be deactivated, and the mesh source should not be deactivated. The segmentation layer should have label 1 visible to view the mesh.

### Limitations

- The input mesh is not necessarily used at the resolution level that it is provided at. This is because, if the input mesh is very detailed, the smallest chunk size in the octree would need to be very small to represent the input mesh at the highest level of detail. This would require a lot of memory and time to process. As such, the input mesh is decimated to a level of detail that is more reasonable, and the octree structure is built from there.
  - If this is not desired, the maximum number of faces used can be set by the user to infinity, and the mimimum dimension of a chunk can be set to 1. However, this may cause issues with memory and time required to process the mesh.
- The bounding box of the mesh that is autocomputed is usually inaccurate. Either the size of the bounding box (tomogram size in voxels) should be provided by the user, or, ideally, the bounding box should be hidden from these kind of "fake" segmentation layers in the neuroglancer state when the JSON state is generated.
- Due to a bug in `Igneous`, passing a resolution level that is not `1nm` for the multi-resolution mesh will cause problems. As such, the resolution of the mesh is hardcoded to `1nm`. To convert this to the correct display resolution for the tomogram, a conversion must be specified in the JSON state for these "fake" segmentation layers. This can be performed by the `state_generator` module, by passing a scale parameter matching the actual resolution in `m`.
