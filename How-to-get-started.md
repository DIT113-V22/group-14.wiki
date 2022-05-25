# **Installation and get started guide**

This is the developer guide for PlantGenie. The aim of this guide is to have all the information needed to develop using our repository. During development we mainly used Windows computers so the following guide might not be accurate for macOS users. If something is missing or unclear feel free to reach out to any of the creators.
***


## **The technologies and systems used in PlantGenie:**
* We have used **C++** for implementing the **Arduino sketch**
* **Android Studio** and **Java **is used for the mobile application
* **Godot** is used for creating a custom environment, we created our custom assets in **Blender**
* To run the custom-made environment we use **SMCE**
* To be able to connect the application with the emulator we used **Mosquitto **to run as a **MQTT broker**
* We store our information in **Google Firebase** realtime database
* We used **Android Studio** to create the app and **Arduino IDE** with the *** plugin to write the sketch.
***

## **What you need to get started:**

**Emulator**
* You will need to have the latest version of SMCE, you can follow the guide here: [Download](https://github.com/ItJustWorksTM/smce-gd/wiki)

**Broker**
* Install some kind of MQTT broker, we recommend using Mosquitto: [Download](https://mosquitto.org/)

**Java IDE**
* An IDE to edit the Java application, a good free one is Android Studio: [Download](https://developer.android.com/studio)

**Java JDK 11**
* Get it from either from Oracle website or through Android Studio: [Download](https://www.oracle.com/se/java/technologies/javase/jdk11-archive-downloads.html)

**Arduino IDE**
* IDE to edit the Arduino sketch: [Download](https://www.arduino.cc/)

**Smartcar Shield**
* Library in Arduino IDE: [Download](https://www.ardu-badge.com/Smartcar%20shield)

**Google Firebase**
* To store our data in the cloud for free we used Firebase but other services might also work: [Download](https://firebase.google.com/)

**Godot**
* To modify and export our custom environment: [Download](https://godotengine.org/)


### **Other software we used during development:**

**Blender**
* Used for asset creation: [Download](https://www.blender.org/)

***


## Getting started:
1. Clone our repository https://github.com/DIT113-V22/group-14

2. In Android Studio you need to open the application folder and not the whole repository, so click FILE, then OPEN, chose the folder _\group-14\android\PlantholderApplication_

3. In Android Studio you also need to add a phone to the emulator. First click DEVICE MANAGER along the right edge of the application and then CREATE DEVICE. We used the Pixel 5 during our development with Android API 30. To make sure the application works as intended 30 should be used. Follow the instructions on the screen.

4. To open the sketch in Arduino IDE press FILE and then OPEN, from there select the file _smartcar.ino_ in the folder _\group-14\arduino\smartcar_. Because of the extra libraries needed for the Sketch you will not be able to verify it in Arduino IDE but will have to do that by trying to compile it in SMCE.

5. To export our custom environment you need to open our map in Godot. To do this start Godot and click SCAN and select the folder _/group-14/GODOT/custom-garden-environment._ To export the map click PROJECT, then EXPORT and then EXPORT PCK/ZIP.
For more information see SMCE WIKI [Link](https://github.com/ItJustWorksTM/smce-gd/wiki)

6. You need to move the exported zip to the Godot mod folder. This can be found in the _appdata_ folder in _\AppData\Roaming\Godot\app_userdata\SMCE\mods_
This folder shall only contain one zip file or it will not work.

7. To get started in SMCE click START FRESH and then open the menu by clicking the = sign to the top left. Open the dropdown menu named WORLD and choose _plant_garden/main_plant_garden_. The screen should change to another environment and you can click the + sign to the left. Here click ADD NEW in the top left and navigate to the repository folder _/group-14/arduino/smartcar/_ where you open _smartcar.ino_. Select the added sketch and press SELECT.
From here you should have the menu open named 1. You can now click COMPILE and wait for it to finish. If there is an error you can check why in the SMCE Godot terminal window. When it has compiled successfully click START and then FOLLOW to spawn the car and attach the camera to the car. You can rotate the camera and zoom in/out with the mouse.

8. You are now ready to start the application in Android Studio. Press MAKE PROJECT(hammer icon) and then RUN(play button) and wait for the emulator to start, install android and then the application will install and start. From here you are ready to drive around and use the application. This will use our Firebase, see instructions below on how to setup your own.

***

## Firebase integration

### Create a project in Firebase:
To allow you to follow the changes on Firebase in real-time you will need to create your own Firebase, this is how.

1. First, go to; [Firebase](https://console.firebase.google.com/)
2. Log in with your google account.
3. Click “Add project”
4. Fill in the information required and follow the steps of creating a new project
5. To look at your stored data, choose your project here; [Firebase project](https://console.firebase.google.com/)
6. Press “Realtime Database”

### To upload our sample JSON file:
1. Get the sample sample JSON file form the repo.
2. Go to your database in realtime
3. Click the three dots in the upper right corner and press IMPORT JSON.
4. Browse to find the downloaded file and press IMPORT.

Your new database should now contain a few plants and users to get started with. You can easily delete them by clicking the trash can next to them. This sample file is also where you see the formatting if you want to make your own or add/change things.


***

## Other resources:

### SmartCar Platform
* Getting started with the[ SmartCar Platform](https://www.hackster.io/platisd/getting-started-with-the-smartcar-platform-1648ad)
* Getting started with[ Arduino CLI](https://arduino.github.io/arduino-cli/latest/getting-started/)
* How to use the [SmartCar Library](https://platisd.github.io/smartcar_shield/)
* [SmartCar Shield Library](https://www.arduinolibraries.info/libraries/smartcar-shield)

### C++
* How to use [C++](https://cplusplus.com/)

### JAVA
* [Java API](https://docs.oracle.com/en/java/javase/11/docs/api/)










