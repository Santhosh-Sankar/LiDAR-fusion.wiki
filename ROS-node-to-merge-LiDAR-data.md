# ROS node description

A ROS C++ node is created to merge LiDAR data from multiple LiDAR sensors.
Initially, a static transform publisher is created to publish the static transform of an frame lying between both the LiDAR sensors (vlp16_merged) and a frame connecting the imaginary frame to the base link (vlp16_merged_base_link).  

The node does the following
> * Synchronously subscribes to both LiDAR topics using approximate time synchronizer
> * Transforms the PointCloud2 data from both the LiDAR sensor's frame (vlp16_port and vlp16_starboard) to the frame lying between both the LiDAR sensors(vlp16_merged)
> *  Concatenates the transformed PointCLoud2 data to a single merged point cloud
> * Publishes the merged PointCloud2 data

# Result
The blind spots are eliminated from the point cloud.