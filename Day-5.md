## DAY 5

Today we updated the rover control system to be more intuitive and flexible. Few things were done to make this happen. Firstly, the usage of web sockets was introduced so that the previous lag being experienced between the button clicks and the output on the rover could be fixed. Next, the buttons were changed to move the wheels as long as they are being pressed and not continue working after a single click. Lastly, a speed control was added to make sure we can control the rover speed too. These changes did not come without any challenges though. In fact, this issue was, without a doubt, the most frustrating one. The movement in two directions worked fine. However, the in the other two directions the right side motors were not spinning. 

https://github.com/user-attachments/assets/fb852cdd-b382-4732-9cb6-6d206ec0abf6

We tried everything from changing the esp32 to replacing the motor driver. Even a mentor assisted us to find the issue. The code was fine. The power supply was fine. The esp32 was fine. Even the motor driver was fine. It seemed right but the right motors just refused to turn in one direction. Then we lifted the motor driver and suddenly the motor shaft started to rotate. Of it went again and came back. We saw something unexpected. The orientation of the motor driver was affecting the results. Eventually we realized that it was those small jumper wires which were causing the problem and that is how we just wasted 4 hours of our time for a few thin pieces of wires. 

https://github.com/user-attachments/assets/40754262-8ef3-42a6-991b-77fa0a1d26d2

In the meanwhile our base plate for mounting the lidar and the cylindrical shaft for covering the screws were getting printed.

https://github.com/user-attachments/assets/28c93021-58da-49df-a83f-f58bf94d8642

The plate turned out well with the measurements being accurate and the shaft was proper too besides one small thing that the height was just a mm or two long. We also added the mpu 6050 sensor to our setup to account for the turning movements of the lidar. It improved our map results as now we were getting less overlap than before. 


BEFORE:
<img width="1511" height="712" alt="mapping2" src="https://github.com/user-attachments/assets/fa814c8b-505f-4a4f-8817-0c63104c92a4" />

AFTER:
<img width="1200" height="1600" alt="improvedMapping" src="https://github.com/user-attachments/assets/6cb290d4-1bc3-4966-8601-819d06675928" />

Overall, it was a frustrating day with a few hits and a clumsy miss.
___
