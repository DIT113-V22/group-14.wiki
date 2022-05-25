![](https://cdn-icons-png.flaticon.com/512/3442/3442662.png)


PLANTGENIE USER MANUAL


**1. Application description**

PLANTGENIE is an application that can assist the gardeners and farmers in remotely tracking the health and ripeness of their plants. This is done through the use of a Wi-Fi controlled mini smart car that is capable of obstacle detection using an ultrasonic sensor and QR code decoding through its camera. The app stores the added plants and their information in a cloud database. By using PlantGenie, farmers can save time and energy, as well as have more readily available insight into their plant population.


The application can be used at any stage in the “setup” of their garden. Farmers can add new plants manually into the database, or use the remotely controlled mini smart car to do so, using the QR code scanner. Moreover, the stored plants’ data can be easily modified if the health status or its placement in the garden changes. ![](https://cdn-icons.flaticon.com/png/512/4757/premium/4757547.png?token=exp=1653472984~hmac=3ab7da8803a76cb5375aadc5fa660b06)

**2. Registration**

_**2.1. Registration**_

To be able to use the application, you first need to create an account. This can be done by pressing the “Join now” button and filling in the prompted information on the followup screen as shown in the figures below. After ensuring the correctness of the information provided, you can press **“Create account”** and you will receive a confirmation of the account being created. Next, you will be returned to the login screen where the authentication can now happen.

![Screenshot 2022-05-25 at 14 18 24 Small](https://user-images.githubusercontent.com/90983770/170262003-d100bee8-f942-4a0d-80e5-ffa337bc0c88.png)


![Screenshot 2022-05-25 at 14 19 53 Small](https://user-images.githubusercontent.com/90983770/170262150-ce8ed630-0738-42e0-9369-55bea37424eb.png)    ![Screenshot 2022-05-25 at 14 19 59 Small](https://user-images.githubusercontent.com/90983770/170262176-e95c3d60-5764-4496-84e9-85f124ba0357.png) 


_**2.2 Authentication**_

 

After creating the account, you can login by pressing each text field and typing the necessary information and then pressing the **“LOGIN”** button as shown in Figure 1. 

The login attempt can only happen when both fields are filled in with text, otherwise the message “Please enter email and password” will prompt you to retry. In case of a failed authentication, the message “Wrong email or password “ will remind you to check the login information provided. A successful login attempt will redirect you to the menu screen. If the internet connection is lost, the message “Fail to get data” will appear instead, leaving you unable to attempt the authentication unless restoring connection.

_**2.2.1  Forgot password**_

However, if the authentication fails you can click on the button **”FORGOT PASSWORD”** to request the application to retrieve and fill in the password for you, as long as the correct user name is provided. 


**3. MAIN MENU**

![Screenshot 2022-05-25 at 15 15 11 Medium](https://user-images.githubusercontent.com/90983770/170272672-83c09a27-df9e-4046-8f07-b5cc2d17480b.jpeg)

![Screenshot 2022-05-25 at 15 15 11 Small](https://user-images.githubusercontent.com/90983770/170272712-1af3570b-ae7c-49be-872d-a15c13e24231.png)


The main menu is reached after a successful login attempt. Here you can see which modes you can access such as **“INFO”**, **“ADD PLANT”** and **“SCAN”**. They will be further explained in their respective chapters.


**4. SCAN MODE**

![Screenshot 2022-05-25 at 15 13 18 Small 2](https://user-images.githubusercontent.com/90983770/170272514-f1944785-07cf-450d-897a-3c6beae63dbe.png)



_**4.1 Directional Controls**_

The scan mode allows you to control a Smartcar through your garden with the help of a camera feed on the left side of the screen and directional buttons on the right side of the screen. To move your car, you simply keep the button of the desired direction pressed.

_**4.2 Speed Controls**_

The speed can be adjusted by pressing the bunny or turtle icons on the bottom of the screen for fast respectively slow speed. The car can also drive itself forward at normal speed by pressing the “AUTO” button. To disable this mode, simply press the button again. Each pressed button will be highlighted so that you can tell what is being actively pressed/toggled.

_**4.3 Capturing a picture of the camera feed**_

Below the camera feed, you can find the **“TAKE PICTURE”** button which will capture an image of the current camera frame. After this, the application will detect if there are any QR codes in the capture and automatically redirect you to the status update screen.

**5. STATUS UPDATE**

_**5.1 Registering a newly detected plant**_ 

Upon scanning a QR code from a camera feed capture, the application will check if the plant is already registered in the database. A popup window will appear if a new plant ID was found and you can decide to add the plant now by pressing “YES” or leave it for later by pressing “NO”.


![Screenshot 2022-05-25 at 15 08 33 Small](https://user-images.githubusercontent.com/90983770/170272212-e45bdd62-8195-4d92-b2c1-aeba31a900f5.png)


![Screenshot 2022-05-25 at 15 08 33 Medium 2](https://user-images.githubusercontent.com/90983770/170272253-7633a1a5-62ba-4bfc-be54-e4599bcffa44.png)

 
![Screenshot 2022-05-25 at 15 13 18 Small](https://user-images.githubusercontent.com/90983770/170272351-2b527deb-ec85-4fa5-88bb-7c7a487bb2f6.png)




When choosing to add a plant now, you will be redirected to the Add plant screen. The ID field is already autofilled from the decoded QR code that was previously scanned. 

To save a new plant, you need to at least add its position by writing the row and the column in the fields on the left side of the screen. The plant species and health status is optional and can be edited at a later time. If you need to check the plant again before creating it, you can do so by pressing the **“GO BACK”** button. Otherwise, the “Plant created!” message will appear when the plant is successfully registered.

_**5.2. Updating health status of plants**_


![Screenshot 2022-05-25 at 15 06 44 1 Small](https://user-images.githubusercontent.com/90983770/170272006-9c028e33-fcca-446d-aff1-8d9a53583278.png)


![Screenshot 2022-05-25 at 15 06 44 1 Medium](https://user-images.githubusercontent.com/90983770/170272048-d7436420-623e-434b-a0db-d9ad6f388f31.png)




When a registered plant is detected, you are redirected to the Status update screen where you can see the existing information about your plant. You can take a look at the camera feed and update the health status accordingly by pressing the corresponding button. You can then return to the scan mode screen by pressing the “GO BACK” button.


**6. MANUALLY ADDING PLANTS** 

A new plant can be added in two ways: 
Enter a unique 10 digit QR code that will be used to identify the plant OR after scanning an unregistered plant and clicking “YES”, you will be directed to this page where a 10 digit QR code will be generated for that plant.

Fill in the row and column where the plant is located, the species of the plant as well as its health status.

Click the **“SAVE”** button to save the plant information.


**7. INFO**


![Screenshot 2022-05-25 at 15 00 54 Medium](https://user-images.githubusercontent.com/90983770/170268349-62445b54-bd39-40be-986e-45e8b420a1b1.png)

The info page has a table that contains all the information about the plants that are in your farm.
It also has a search field that you can use to filter your search by species type or health status.

For example, if you would like to see all the tomato plants in your farm, type in “Tomato” in the search bar and the table will only show you information about tomato plants and which row and column they are on.

To get an overview summary on your farm click on the **“STATISTICS”** button.

**8. STATISTICS**

![Screenshot 2022-05-25 at 14 59 47 Medium](https://user-images.githubusercontent.com/90983770/170270043-5070193c-4954-4a39-9c3b-25f5ae4148b2.png)


![Screenshot 2022-05-25 at 14 59 47 Small](https://user-images.githubusercontent.com/90983770/170270076-075de3d8-0f5a-423a-ba93-b4c6452eed31.png)





On this page, you can see the total plant population,types of plants you have as well as a pie chart illustrating the different health statuses of your plant. 













