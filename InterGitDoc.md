Firebase is the main link of communication between the systems, this implementation makes use of two of it's components, the Realtime Database and it's Cloud Functions.

# Realtime Database:
<img src="https://github.com/XxArcaiCxX/watering-from-twitter/blob/main/images/RealtimeDatabase.png" width="400">

It holds the plant's current stats (Humidity, Temperature and Light), it's Thresholds for the same stats and the state of the two actuators (LED and Watering)

# Cloud Functions

Two functions were implemented in nodejs, toggleActuators() and changeThresholds() are functions that the Android calls in order to send arduino's proxy server the data it means to send. It's source code can be found [here](https://github.com/XxArcaiCxX/watering-from-twitter/tree/main/firebase_functions/functions)