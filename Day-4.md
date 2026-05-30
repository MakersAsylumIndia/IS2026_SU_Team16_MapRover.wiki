## DAY 4

Today we focused mainly on getting the lidar mechanism working and making the wire connections cleaner. The wires attaching the motor to the motor driver were a little too long and could tangle when the rover moved. Thus, we cut them down to the accurate length needed. We also switched to esp 32 so that we could control the rover using a web browser and making the controls easier. 




We made a few test 3D printed parts for a shaft which could snap into the rectangular holes on the chassis so that we could mount the lidar on a platform above it. These ,however, did not turn out as expected and we had to change our approach. So we took measurements for it. We decided to shift from a rectangular shaft to a cylinder which would hide a screw inside. This screw would directly attach to the plate on top. 



Lastly, we also worked on the lidar. We had already flashed ubuntu on the sd card, set up ros2 and set up the wsl terminal during our preparation. Today we completed the code for creating the map and were able to create a map while moving the lidar. This was not too accurate though. Any sharp rotations broke the map due to overlapping. The lidar has no built in mechanism to detect rotations accurately which led to this. 