To open the simulation enter :
`roslaunch ihmc_atlas_ros ihmc_atlas_scs_demo01.launch use_local_build:=true`
to open Tough for control : 
'`rosrun tough_gui tough_gui`'
To bring the point cloud data : 
'roslaunch tough_perception_bringup field_laser_assembler.launch'
To start footstep planner : 
'roslaunch tough_footstep tough_footstep.launch'
then publish a point and orientation using 2d Nav goal
Publish point launches to "/clicked_point" topic (publish point in tough gui)
To run any example use :rosrun tough_examples name




