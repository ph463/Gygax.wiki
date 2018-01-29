#Implement a program that explores the Gygax-to-PCL interface 
**Load a point cloud into Gygax 
**File->Open-> select and open a sample point cloud 
**Transfer into c++/PCL for processing 
**Build and execute a c++ routine for processing the cloud 
**Transfer the point cloud back into Gygax and display 
#Implement a point cloud segmentation routine 
**Implement the code in this pcl tutorial for RANSAC-based plane segmentation: http://pointclouds.org/documentation/tutorials/planar_segmentation.php#planar-segmentation. Display the results in the Gygax GUI (i.e. ignore the visualization part of the pcl tutorial and instead export the results back to Gygax for viewing 
#Transform a point cloud into a new coordinate system 
**Implement the code in this pcl tutorial for rigid bod transformation: http://pointclouds.org/documentation/tutorials/matrix_transform.php#matrix-transform. Again, display the results in the Gygax GUI. 
**Implement a point cloud/space partitioning routine  (Voxels, Octrees, Bounding Volume Hierarchies) 
**Implement the code in this pcl tutorial for octree-based spatial partitioning: http://pointclouds.org/documentation/tutorials/octree.php#octree-search. Instead of printing the results to the command line, ignore the cout commands and instead visualize the results in Gygax for the 'neighbors within voxel', 'K-nearest neighbor', and 'neighbors within radius' search operations. 
#Implement a plane-fitting routine 
**Implement the code in this pcl tutorial for RANSAC-based plane fitting: http://pointclouds.org/documentation/tutorials/random_sample_consensus.php#random-sample-consensus. Display the results in the Gygax GUI. 