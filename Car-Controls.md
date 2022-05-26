# Description

The car should be receiving and processing commands relayed by the broker from the application in order to perform movements or rotations. The car should move in any direction only when the navigation button is pressed, and stop when the button is released. Lastly when turning the car it needs to spin in place  to make it possible to steer precisely.

[Link to milestone features](https://github.com/DIT113-V22/group-14/milestone/1)

# Clarification
For the use case of our application, we have decided upon implementing tank mode for turning, instead of a joystick. This was done in order to have much more precise steering of the smart car, considering the space between plant rows in a garden is usually limited. 

You can still drive with basic commands using the serial ('f' - forwards, 'l' - left, 'r' - right, 'b' - backwards, 's' and any other key - stop) however we won't implement obstacle detection for this mode as well. 

# Functional Requirements
1. The car shall move forward when requested. 
2. The car shall move backwards when requested. 
3. The car shall stop when the user is not requesting any movement. 
4. The car shall rotate right in place when requested. 
5. The car shall rotate left in place when requested. 
6. The car shall be able to maintain a speed.


# Non-Functional Requirements
1. The car should process any command from the broker in less than 1 second. 
2. The car should have no delay when receiving the navigation commands.


# Assumptions
1. The car is connected to the application through a broker.