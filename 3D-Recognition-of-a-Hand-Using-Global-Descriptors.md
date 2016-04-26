### Problem Description

The servos and motors that control the arm and hand of an object often does not move to exactly where it is supposed to go. If the hand position could be found in a scene its location could be used to correct the error. Some include cameras or expensive feedback sensors on their hands to aid in correction. There is no shortage of robots that simply use incredibly expensive but precise servos. Many robots that cannot afford these components possess some easily recognizable patterns or colours on their hands to aid in segmentation using 2D methods. However, this method requires that special code be written for each unique hand.   


### Possible Solution
Yet there is a possibility of using a 3D point cloud approach to provide visual feedback of the arm's location.
*  Preforming 3D model scans of objects has become easy enough that a CAD model of a hand can be obtained in less than minute with a proper scan environment. 
* This 3D CAD model can then be used to generate a database of point cloud models of the object from different perspectives. 
* For each perspective of the hand a corresponding global descriptor(s), that is some numerical representation of a point cloud cluster's geometrical features, can be saved. 
* Search information like a KDTree and HDF5 data can be preprocessed for the database, allowing for quick searches of the data base to be used in real time matching of a segmented object's global descriptors. 

This means it might be possible to segment an arm out of a point cloud scene and recognize it in real time. 

### Assumptions
So far, this is only to be considered a viable solution only under the following circumstances:
* The hand to segment will stay in a rigid position throughout the alignment process. (AKA, the hand will not change shape to something outside of the database during the tracking process)
* The hand to segment can be seen using depth cameras well. That is, is it not black, transparent, or reflective. Some robot hands may have to painstakingly painted to a matte non-black surface. 
* The hand to segment will only be tracked when it can be segmented out. For example, if using prism based object segmentation, the hand must be over the segmented plane within a certain distance (the height of the prism).


 



During  
 