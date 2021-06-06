In short, the arduino does the following:

After the arduino connects to the wireless network, it checks if it is time to do a periodic update (if it is the case, it performs a reading of all the sensors and sends it to the Virtual Machine), fetches the most recent threshold values from the Web Server, checks the Web Server again to see if an actuator is to be turned on and compares all the sensors' values with thresholds to see if it needs to do an emergency update, if it does, then sends the value to the Data Base and turns the appropriate actuator. This cycle is then repeated until the arduino is turned off.

Arduino files can be found [here](https://github.com/XxArcaiCxX/watering-from-twitter/tree/main/sketchTrabalho)

Php files where Arduino sends the plants information can be found [here](https://github.com/XxArcaiCxX/watering-from-twitter/tree/main/Proxy)

Files for the Proxy server where it handles the post requests can be found [here](https://github.com/XxArcaiCxX/watering-from-twitter/tree/main/http)