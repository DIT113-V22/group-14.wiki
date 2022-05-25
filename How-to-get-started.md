# **Installation and get started guide**

This is the developer guide for PlantGenie. The aim of this guide is to have all the information needed to develop using our repository. During development we mainly used Windows computers so the following guide might not be accurate for macOS users. If something is missing or unclear feel free to reach out to any of the creators.
***


## **The technologies and systems used in PlantGenie:**
* We have used C++ for implementing the Arduino sketch
* Android Studio and Java is used for the mobile application
* Godot is used for creating a custom environment, we created our custom assets in Blender
* To run the custom-made environment we use SMCE
* To be able to connect the application with the emulator we used Mosquitto to run as a MQTT broker
* We store our information in Google Firebase realtime database
* We used Android Studio to create the app and Arduino IDE with the *** plugin to write the sketch.
***

## **What you need to get started:**

**Emulator**
* You will need to have the latest version of SMCE, you can follow the guide here:[Download]
* https://github.com/ItJustWorksTM/smce-gd/wiki

**Broker**
* Install some kind of MQTT broker, we recommend using Mosquitto
* https://mosquitto.org/

**Java IDE**
* An IDE to edit the Java application, a good free one is Android Studio:
* https://developer.android.com/studio

**Java JDK 11**
* Either from Oracle website or through Android Studio: [Download](https://www.oracle.com/se/java/technologies/javase/jdk11-archive-downloads.html)

**Arduino IDE**
* https://www.arduino.cc/
* Smartcar Shield library in Arduino IDE:
* https://www.ardu-badge.com/Smartcar%20shield

**Google Firebase**
* To store our data in the cloud for free we used Firebase but other services might also work:
* https://firebase.google.com/

**Godot**
* To modify and export our custom environment
* https://godotengine.org/

### **Other software we used during development:**
**Blender**
* Used for asset creation
* https://www.blender.org/


