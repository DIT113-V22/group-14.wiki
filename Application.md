# Description
There needs to be an application that allows the user to send commands to the smart car through the broker. This includes but is not limited to controlling movement.

# Functional Requirements
1. The app shall send commands to the broker when it receives input.
2. The app shall allow for the input of directions.
3. The app shall allow for the input of plant health status.
3. The app shall show the camera feed that it receives from the car in the emulator.
4. The app shall allow the user to capture a frame from the video feed.
5. The app shall be able to detect a QR code present in a captured frame.
6. The app shall be able to read the information contained in a detected QR code. 
7. The app shall have a GUI.
8. The app shall be tested with GitHub actions.

# Non Functional Requirements 
1. The commands shall be sent to the broker within 2 seconds after input.
2. The application shall run on Windows 10, MacOS 11 and newer.
3. The app shall follow conventional UI design patterns.
4. The app code shall follow common practices and conventions.
5. The app shall be tested and aims to be bug free.

# Assumptions
1. The application is connected to the broker.
2. We assume that the application is connected to the same network as the broker and the car.
 
