# State of Development (May 9th)

## Arduino

### Setup: 
The setup of the components on the BreadBoard and Arduino were done to completion in one Plant. This process ocurred without problems and delays.
As soon as the rest of the components arrive, we will do the same for the 2nd Plant.
### Code: 
The 3 sensors are working  and reporting the correct values. The Arduino connects to the home network. 
This process ocurred without problems and delays.
When it comes to the comunication between the Arduino and the Firebase, we have been trying for more than 1 week without any success to establish a connection as the Hardware our group has is not compatible with the libraries given by the teachers.
After consulting with the teachers to find alternatie solutions and we have chosen a Proxy server which was applied with success.
### Tasks to finish: 
To finalize this section of the project we still need to make sure the Arduino can read the instructions coming from the Android. In case time does allow it, we are going to make the actuators, otherwise, the values indicated by the administrator will be represented on the output.

## Android

### Tasks Finished: 
The initial mockups are already defined, we just need to perfect some minor details, meanwhile, the app's design was taken into consideration to give a user friendly experience that shows more clearly to the user, all the information and operations it needs.
### Firebase: 
Currently, we are in the process of implementing the code that will be responsible for the connection to Realtime database on Firebase.

## Raspberry Pi

### Preparation: 
Due to the inconvenience associated with the travelling between workplaces, after the initial setup for the Operating System it was implemented a VPN server on the raspberry to allow ssh comunication from any network.
### Firebase: 
It's in progress the implementation of a REST server, in Python, that can communicate with Firebase and Twitter's APIs being then responsible for the updates on the values sent by the Arduinos and on the publication of these data on Twitter. Until now, this process ocurred without any errors.

## InterGitDoc

### Firebase: 
We have defined the rules and the methods of access to the realtime database. We still need to finda a way the Android can comunicate directly with the Arduino and most likely we are going to use cloud functions given by Firebase, given that applying a constant read of the database would mean that we would surpass the bandwith allowed by firebase and would become very costly.
### Git: 
We are currently using GitHub for version control for all the components of this project.
### Documentation:
Since we need other components to be finalized before writing most of the documentation, little was written on GitHub Wiki.
