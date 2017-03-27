# Milestones

1. Data Preparation
* (3/18) Choose a sequence of data with the most information and collect input information.
* (Done) Develop the project base code to extract information from our data.
* (Done) Define the data structures for our voxel-based 3D map presentation.
2. Implement Voxel Map on the CPU
* (Done) Decide voxel map representation and develop basic operators for map update.
* (Done) Visualize the voxel semantic map using OpenSceneGraph or PCL.
3. Implement Map Prediction
* (3/25) History-based Transition: Propagate the belief from the previous frame with scene flow.
* (4/1) Smoothing-based Transition: Apply smoothing model based on semantic distribution.
4. Implement Measurement Update
* (3/25) Update voxel occupancy by measurement.
* (4/1) Update voxel semantics by measurement.
5. Object Discovery and Post-processing (Optional)
* (4/1) Generate object proposals from semantic maps.
* (4/1) Enforce spatial consistency on the voxel map using CRF.
6. Experiment Conduction and Work Summary
* (4/5) Merge all pieces of work together and conduct experiments on the semantic map result.
* (4/10) Write report and prepare presentation.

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

### Sunday, March 27 2017
Weekly Discussion:
<div>
<img src="https://raw.githubusercontent.com/ganlumomo/DynamicSemanticMapping/master/wiki_materials/week2_discussion.jpg" width="600"></div>