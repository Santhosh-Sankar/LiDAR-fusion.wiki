# ROS node description

A ROS C++ node is created to merge LiDAR data from multiple LiDAR sensors.
Initially, a static transform publisher is created to publish the static transform of the frame lying between both the LiDAR sensors (vlp16_merged) and a frame connecting the imaginary frame to the base link (vlp16_merged_base_link).  

The node does the following
> * Synchronously subscribes to both LiDAR topics using approximate time synchronizer
> * Transforms the PointCloud2 data from both the LiDAR sensor frames (vlp16_port and vlp16_starboard) to the frame lying between both the LiDAR sensors(vlp16_merged)
> *  Concatenates the transformed PointCloud2 data to a single merged point cloud
> * Publishes the merged PointCloud2 data

# Result
The blind spots are eliminated from the point cloud
![ns1_merged_1](https://user-images.githubusercontent.com/93235350/171749127-98467ed9-4f37-49f8-88f3-eea1a2946a54.png)
![ns2_merged_1](https://user-images.githubusercontent.com/93235350/171749128-d08ac902-94ca-403e-b21f-cfdcc9988d4e.png)
.