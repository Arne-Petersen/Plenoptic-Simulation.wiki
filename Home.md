Welcome to the Plenoptic-Simulation wiki! Here we provide additional information about our plenoptic camera simulation. A general overview of the plenoptic camera modeled in Blender is shown in the following image.

<img src="https://github.com/Arne-Petersen/Plenoptic-Simulation/blob/master/images/blender_overview.png" alt="_missing_image_" width="600">

The magnified parts show the approximations that are necessary due to Blender's limitations as explained in the paper. In short, we only use an approximately correct geometry but recalculate the surface normals in the material shaders.