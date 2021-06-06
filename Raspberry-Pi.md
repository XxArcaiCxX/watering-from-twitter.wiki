Raspberry Pi is responsible to post the plants' statuses on Twitter via REST API. It's source code can be found [here] (https://github.com/XxArcaiCxX/watering-from-twitter/tree/main/raspberry-pi)

On it's natural state (when no threshold is surpassed) the Raspberry Pi sends hourly messages simply stating the plant's statuse as can be seen here 

<img src="https://github.com/XxArcaiCxX/watering-from-twitter/blob/main/images/Twitter1.png" width="580">

When any value is beyond the threshold, it will enter emergency mode and send these messages instead:

<img src="https://github.com/XxArcaiCxX/watering-from-twitter/blob/main/images/Twitter2.png" width="580">