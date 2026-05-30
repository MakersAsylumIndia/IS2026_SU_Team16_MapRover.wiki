## DAY 3

On Day 3 we spent the entire day working on the project. 
First we assembled the rover body using the kit. Then, we went to the wiring. At this point we thought about our previous idea. When we made the circuit diagram we thought of using 2 motor drivers to control all six motors. However, the wiring would become too messy and complex to handle and debug. Thus, we thought of simplifying it and came to the conclusion that we should use only one motor driver and control the front two and back two wheels with it. This simplified our circuit significantly and worked too. We wired it up but then stumbled upon yet another issue. 


<img width="600" height="800" alt="connections" src="https://github.com/user-attachments/assets/21a9da73-8b65-4502-a7a1-78eb216f5dfd" />

The 11.1V li ion battery which we had ordered was not working. It had no voltage. We tried charging it and voltage was coming so in the meanwhile we use a wall adapter to test our circuit. We used our arduino nano and wrote a simple code which could change the direction of rotation according to the letter entered in the serial monitor. This worked but we knew that we need a better way of controlling it as entering letters in a line was not the way to control a rover. We also mounted the rasberry pi to the rover to decide its position.

<img width="600" height="800" alt="topView" src="https://github.com/user-attachments/assets/a8343582-bafa-4b01-adf0-2c46f920e155" />
___
