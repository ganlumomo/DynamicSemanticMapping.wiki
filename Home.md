Welcome to the DynamicSemanticMapping wiki!
# Milestones

### Data Preparation
* (3/18) Choose a sequence of data with the most information and collect input information.
_* (3/18) Develop the project base code to extract information from our data._
_* (3/18) Define the data structures for our voxel-based 3D map presentation._
### Implement Voxel Map on the CPU
* (3/25) Decide voxel map representation and develop basic operators for map update.
* (3/25) Visualize the voxel semantic map using OpenSceneGraph or PCL.

# Weekly Progress

### Sunday, March 19 2017
* (Done, Lu) Implement SemanticOcTree and basic functions.
* (Done, Lu) Implement Extra Information fusion, including color and semantics. Color fusion tested on [Stanford 2D-3D-Semantics Dataset (2D-3D-S)](http://buildingparser.stanford.edu/dataset.html).

   ![Area_1_office_1](https://raw.githubusercontent.com/ganlumomo/DynamicSemanticMapping/master/wiki_materials/snapshot_Area_1_office_1.jpg)
   ![Area_1_conferenceRoom_2](https://raw.githubusercontent.com/ganlumomo/DynamicSemanticMapping/master/wiki_materials/snapshot_Area_1_conferenceRoom_2.jpg)

* (Done, Lu) Implement Semantics fusion, and encode semantics into color for final visualization.
* (Done, Lu) Test SemanticOcTree for five classes: chair, table, door, wall, board(celling), works fine.
  ![Area_1_conferenceRoom_1_five_classes](https://raw.githubusercontent.com/ganlumomo/DynamicSemanticMapping/master/wiki_materials/snapshot_Area_1_conferenceRoom_1_five_classes.jpg)
  ![Area_1_office1_five_classes](https://raw.githubusercontent.com/ganlumomo/DynamicSemanticMapping/master/wiki_materials/snapshot_Area_1_office1_five_classes.jpg)