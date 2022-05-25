# Description
The broker is responsible for creating the communication between the application and the SMCE emulator where the car is displayed. The broker publishes and subscribes back and forth the inputs received between the application and the emulator. 

[Link to milestone features](https://github.com/DIT113-V22/group-14/milestone/8)

# Clarification
* When connecting the application and the emulator we have been using a local host instead of a cloud based host. 

# Functional Requirements
1. The broker shall allow the car to subscribe.
2. The broker shall allow the application to subscribe.
3. The broker shall allow the car to publish.
4. The broker shall allow the application to publish.



# Non Functional Requirements 
1. The broker shall relay commands in less than 1 second.
2. The broker shall communicate the status of the connection without delay.


# Assumptions
1. We assume that the broker is connected to the same network as both the car/emulator (SMCE) and the application.