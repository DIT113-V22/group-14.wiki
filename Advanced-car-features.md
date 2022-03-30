# Description
The car should be able to move around it's environment without risking collisions. Moreover, the car needs to change its speed based on commands.

# Functional Requirements
1. The car shall be able to detect obstacles in its path.
2. The car shall stop before reaching a detected obstacle. 
3. The car's speed shall update on command.
4. The car shall be able to maintain a speed without repeated commands. 

# Non Functional Requirements 
1. The car shall stop within 15 cm of a detected obstacle in its path.
2. The car shall process commands from the broker within 5 seconds.

# Assumptions
1. The car is connected to the broker.
2. The obstacles the car encounters are on the same level or higher than the car (not holes, stairs, etc).