# Description
The car should be able to move around the environment while avoiding the risk for collisions. Moreover, the car needs to be able to change its velocity at different speeds, which are normal speed, slower or faster. There should also be an automatic mode to drive forwards so that the user doesn’t have to hold the direction button.

[Link to milestone features](https://github.com/DIT113-V22/group-14/milestone/2)

# Clarifications
The user can press the auto button to toggle moving forwards at normal speed (30%). They cannot maneuver the car left/right, they can only change speed modes by pressing the bunny button for 50% speed or the turtle for 10% speed. Pressing any directional button will make the car stop. 


# Functional Requirements
1. The car shall be able to detect obstacles in its path.
2. The car shall stop before reaching a detected obstacle.
3. The car's velocity shall update on command.
4. The car shall drive forward by itself in auto mode and stop when the mode is disabled.
5. The auto mode shall work with the different velocities.

# Non Functional Requirements 
1. The car shall stop within 15 cm of a detected obstacle in its path.
2. The car shall process commands from the broker within 1 second.
3. The car will drive at three different speed modes (slow, normal, fast).

# Assumptions
1. The car is connected to the broker.
2. The obstacles the car encounters are on the same level or higher than the car (not holes, stairs, falling objects).