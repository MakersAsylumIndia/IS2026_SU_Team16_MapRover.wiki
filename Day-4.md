## DAY 4

Today, we continued working on our project and focused mainly on integrating the LiDAR system. After several tests and adjustments, we successfully managed to get the LiDAR functioning properly. The sensor readings were working as expected, which was a major step forward for the project. However, while testing the setup, we encountered a few issues related to the battery and power supply. These problems affected the stability of the system and required additional troubleshooting. We spent time identifying the cause of the issue and making the necessary corrections to ensure smooth operation. Once the hardware-related problems were addressed, we proceeded to work on the coding and software integration. By the end of the session, we completed the required code and finalized the core functionality of the project.

Today we focused mainly on getting the lidar mechanism working and making the wire connections cleaner. The wires attaching the motor to the motor driver were a little too long and could tangle when the rover moved. Thus, we cut them down to the accurate length needed. We also switched to esp 32 so that we could control the rover using a web browser and making the controls easier. 




We made a few test 3D printed parts for a shaft which could snap into the rectangular holes on the chassis so that we could mount the lidar on a platform above it. These ,however, did not turn out as expected and we had to change our approach. So we took measurements for it. We decided to shift from a rectangular shaft to a cylinder which would hide a screw inside. This screw would directly attach to the plate on top. 



Lastly, we also worked on the lidar. We had already flashed ubuntu on the sd card, set up ros2 and set up the wsl terminal during our preparation. Today we completed the code for creating the map and were able to create a map while moving the lidar. This was not too accurate though. Any sharp rotations broke the map due to overlapping. 