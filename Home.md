# Project Description
This project has the end goal of creating an embedded system where plants are able to report their values and behaviours to the owner without the owner being physically present. So in order to accomplish that, a system was be built that collects data from several plants and sends it to the popular social network platform, Twitter. 

Such data will be measured using sensors connected to an Arduino which will then forward that information to a Raspberry Pi that tweets the plants' behavior, if the values read by the sensor are not within the threshold, the Arduino will take the initiative and activate / deactivate the actuator conform the values. The owner of the plants will then be able to act accordingly to that information and regulate the plant’s light, humidity and temperature via smartphone (Android).
If the owner wants to correct the status of the plant, the information goes through the Firebase and there the database will be updated. After the update, the data goes to the arduino where it will activate the actuators.

![Photo of the system and the plant](https://github.com/XxArcaiCxX/watering-from-twitter/blob/main/images/plants.jpg?raw=true)
