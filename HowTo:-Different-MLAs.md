Different MLAs have been included to the .blend file. 

<img src="https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla1.png" alt="_missing_image_" width="600">

In MLA_hex the microlenses are arranged on a hexagonal grid and in MLA_rect they are located on a rectangular grid.  

<img src="https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla_hex.png" alt="_missing_image_" width="600">
<img src="https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla_rect.png" alt="_missing_image_" width="600">

In order to switch between the MLAs for preview and rendering simply switch the view settings in the scene view as marked in the following image.  

<img src="https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla2.png" alt="_missing_image_" width="600">

In order to modify the MLA regarding size, number of lenses or apertures, the material nodes have to be modified. Every MLA contains two materials, one for the front plane acting as an array of microlenses and one for its back plane handling the apertures.  

<img src="https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla3.png" alt="_missing_image_" width="600">

To change the mentioned values, first click on a material. The node editor should then show the material nodes which we sorted into groups for an easier understanding.  

[<img src="https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla_nodes1.png" alt="_missing_image_" width="600">](https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla_nodes1.png)

The green frames contain the input parameters:  
- Number of lenses (should be equal in both materials of an MLA!)  
- MLA height and width in mm  
- Aperture radius relative to the microlens size (current default is 80%)  

In order to prevent scaling issues you should currently use the same MLA height and width. Furthermore, if the number of lenses is changed to a very low or high number, you should consider, adjusting the main lens apertures as well as the microlens focus setting. The former is easily done as explained [here](https://github.com/Arne-Petersen/Plenoptic-Simulation/wiki/HowTo:-Main-lens-apertures-and-MLA-focal-length). The latter, however, is currently "hidden" in the node configuration. As explained in our paper, we (ab)use the lensmaker's equation to approximate a real MLAs refraction behaviour. Here, we specifically set the materials IOR to 1000 and the radius of a microlens to 1998mm, which results in a focal length of 2mm. In order to change the focal length of the microlenses, the MLA materials have to be modified regarding the IOR and radius. You have to change:

1. The IOR in the back plane material as shown in the following image

[<img src="https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla_f_2.png" alt="_missing_image_" width="600">](https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla_f_2.png)

2. The IOR and radius in the front plane material as shown here

[<img src="https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla_f_1.png" alt="_missing_image_" width="600">](https://raw.githubusercontent.com/Arne-Petersen/Plenoptic-Simulation/master/images/HowTo/howto_mla_f_1.png)