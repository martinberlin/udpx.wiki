**udpx** protocol supports any data flow. But please be aware that the [Android application](https://play.google.com/store/apps/details?id=io.cordova.udpx) is design to support led matrix that are stackable one under the other.
So if you want to use the Android app to send video check to buy the correct type of Led Matrix. As an example in [https://www.aliexpress.com/item/32390846029.html](Alixpress BTF lighting store) they have very different data flows. 
Good suited are the [11x44 RGB Led Matrix](https://www.aliexpress.com/item/32945260788.html), that the flow is like the following: 
```
 -------------> 44
 <------------- x 11 rows
```

![11*44](http://udpx.fasani.de/assets/11x44.png)

Other displays are wired in the smaller part. So for example the 8x32 is wired in the opposite way:
```
----> 8 
<---- x 32 rows This is not supported by our app. 
```
Check how this is internally wired:
![8*32 NOT supported!](http://udpx.fasani.de/assets/8x32.png)

This will imply that to support video you need to stack panels horizontally and do quite complex pixel array work to map the video from the Android application. 
You can of course tweak the [Android app that is open source](https://github.com/martinberlin/udpx-app) and code in javascript something to support any Led Matrix. It's not currently in our plans to support every Led matrix since it will be a daunting task and also the video idea was just a cool idea and functionality but is not the main goal of the **udpx** repositories.

To provide a more visual example, this is how the data will flow from the top left corner close the ESP32 controller, to the end of the first 11x44 matrix:
![11x44 data flow](http://udpx.fasani.de/assets/11x44.gif)
[http://udpx.fasani.de/assets/11x44.gif](Click to see a GIF example)

Take some extra minutes to check the wiring! It's very important if you want to get video right out of the Android application.