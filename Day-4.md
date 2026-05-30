## DAY 4

Today we focused mainly on getting the lidar mechanism working and making the wire connections cleaner. The wires attaching the motor to the motor driver were a little too long and could tangle when the rover moved. Thus, we cut them down to the accurate length needed. We also switched to esp 32 so that we could control the rover using a web browser and making the controls easier. 

<img width="600" height="800" alt="rover" src="https://github.com/user-attachments/assets/30756d43-4dc2-4ef2-827c-17106ba7c3b5" />

We made a few test 3D printed parts for a shaft which could snap into the rectangular holes on the chassis so that we could mount the lidar on a platform above it. These ,however, did not turn out as expected and we had to change our approach. So we took measurements for it. We decided to shift from a rectangular shaft to a cylinder which would hide a screw inside. This screw would directly attach to the plate on top. 


<img width="600" height="800" alt="shaftConnectorBroken" src="https://github.com/user-attachments/assets/5434b638-33ac-4d39-9aba-b8e903cd16d2" />
<img width="600" height="800" alt="shaftConnector" src="https://github.com/user-attachments/assets/dc93722f-ae9a-4449-956a-9f3e33573fa2" />

Lastly, we also worked on the lidar. We had already flashed ubuntu on the sd card, set up ros2 and set up the wsl terminal during our preparation. Today we completed the code for creating the map and were able to create a map while moving the lidar. This was not too accurate though. Any sharp rotations broke the map due to overlapping. The lidar has no built in mechanism to detect rotations accurately which led to this. 

<img width="600" height="800" alt="lidarSetup (2)" src="https://github.com/user-attachments/assets/c58312fd-9f93-4df7-8ad1-5c452f660d31" />
<img width="600" height="800" alt="mapping3" src="https://github.com/user-attachments/assets/cf4a3665-b4b7-4a7a-9b94-351624bc53e8" />
