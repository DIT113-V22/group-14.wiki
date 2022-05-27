# Description
The application is the tool  that allows the user to send commands to the smart car through a  broker. Apart from the main function that is controlling the movements of the car, the app has a login screen that provides security, with user verification and the ability to create new users. The application also allows the user to add new plants manually or automatically via scanning a QR code. Furthermore, the application can retrieve information about plants from the database and display the information in  a table that provides a clear view of the current plant's status. To provide an overview of the garden, the user can also view statistics about the type and status of the plants. 

[Link to milestone features](https://github.com/DIT113-V22/group-14/milestone/3)

# Clarifications
The "Remember me" functionality will not be correctly implemented within the timeline of this project. At the moment, pressing that button will autofill both text fields with a test user credentials. The reason for having this is for making manual testing of the entire application faster.
The "Forgot password" on the other hand, works by filling in the password field with the matching password for the username that was provided. This will not be improved upon due to lack of time.

Also, once a plant has been registered, it cannot be deleted, only updated. In a real garden, the QR codes could be reused from old plants.
Plants will not be created in the modded environment when added through the application.

For showcasing our product we choose to have a scroll-down menu for three different kinds of plants: Tomato, Grapes and Apples. In a released version there would be more alternatives, or even a place where the farmer could add their own type of plants but with restrictions so that it would work to store them in the database. 

# Functional Requirements
1. The farmer should be able to login into the app.
2. The app shall allow the user to retrieve a forgotten password.
3. The password field shall hide the text unless chosen otherwise.
4. The app shall allow the creation of new users.
5. The app shall display the camera feed that it receives when connected to the car. 
6. The app shall provide navigation control for the car and let the driver know that control is selected.
7. The app shall allow for slower speed selection and let the driver know that it is selected.  
8. The app shall allow for faster speed selection and let the driver know that it is selected.

9. The app shall allow for auto mode selection and let the driver know that it is selected.

10. The app shall allow taking a picture of the plants that is shown on the video feed.
11. The app shall be able to read the information contained in a detect QR code.
12. The app shall display information about the scanned plant.
13. The app shall allow for the input of plant health status.
14. The app shall allow for the farmer to retrieve information regarding all registered plants.
15. The app shall be able to retrieve statistical information regarding all registered plants. 
16. The app shall allow for the farmer to search for only a certain type of plant or health.
17. The app shall allow the farmer to create new plants.
18. The app shall allow for the farmer to update existing plants. 
19. The app shall have a way of creating a new plant if a scanned plant does not exist.


# Non Functional Requirements 
1. The commands shall be sent to the broker within 1 second  after input.
2. The application shall run on Android Studio .
3. The app shall be able to detect a QR code present in a captured frame from the video stream.
4. The app should provide navigation buttons placed in an accessible position for the user to drive the car.
5. The camera streaming should be big enough to be able to take a clear photo of the QR code.
6. The app should be displayed in landscape mode only, to allow all information on the same screen.


# Assumptions
1. The application is connected to the broker.
2. The application is connected to the same network as the broker and the car.
3. The app shall be tested and bug free.
4. Most of the app’s users are right-handed. 

