# Problem Statement

From the LOAM project, we can observe the presence of blind spots in the point clouds of the LiDAR. 
![ns1_1](https://user-images.githubusercontent.com/93235350/171745317-7cb81788-23e3-4b84-b5fb-076b7aab87aa.png)
![ns2_1](https://user-images.githubusercontent.com/93235350/171745365-52dc632d-fe5b-44d7-acd5-3f58b047de94.png)

These blind spots are created when the laser scans from a LiDAR sensor are obstructed by other LiDAR sensor(s) nearby. The presence of such blind spots affects the performance of real-time object detection and recognition systems.

# Solution 

To remove these blind spots, the LiDAR data from all the available LiDAR sensors are merged to generate a point cloud devoid of any blind spots.

The merged LiDAR data is visualized and evaluated using LeGO-LOAM.



