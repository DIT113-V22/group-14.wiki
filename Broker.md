# Description
To connect the application with the emulator/car we need to use a broker.

# Functional Requirements
1. The broker shall allow the car to subscribe.
2. The broker shall allow the application to subscribe.
3. The broker shall allow the car to publish.
4. The broker shall allow the application to publish.


# Non Functional Requirements 
1. The broker shall relay commands in less than 1 second.

# Assumptions
1. We assume that the broker is connected to the same network as both the car/emulator and the application.