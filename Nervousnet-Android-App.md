The Android nervousnet mobile application is based on the concept of Bound Services and Android Interface Definition
Language (AIDL).<br>
<i>“A Service is an application component that can perform long-running operations in the background and does not provide a user
interface. Another application component can start a service and it will continue to run in the background even if the user switches to
another application. Additionally, a component can bind to a service to interact with it and even perform interprocess communication
(IPC).” </i><br>
https://developer.android.com/guide/components/services.html<br><br>
<i>“A bound service offers a client-server interface that allows components to interact with the service, send requests, get results, and even do so across processes with inter-process communication (IPC).”</i><br>
https://developer.android.com/guide/components/bound-services.html<br><br>
<i>“ AIDL allows you to define the programming interface that both the client and service agree upon in order to communicate with each
other using interprocess communication (IPC). On Android, one process cannot normally access the memory of another process. So to
talk, they need to decompose their objects into primitives that the operating system can understand, and marshall the objects across that
boundary for you. The code to do that marshalling is tedious to write, so Android handles it for you with AIDL.”</i><br>
https://developer.android.com/guide/components/aidl.html<br><br>


The Nervousnet Android app uses Services to allow external native Android Apps to request sensor data using methods that are exposed. When the service is switched on the external apps can connect to the Nervousnet app and request for sensor data. When switched on the Nervousnet Mobile app keeps running in the background and listens for connection requests, processes the request and replies back with related data.<br><br>
<hr>
The following methods can be used by developers of the external apps to request for Sensor Data:
* #### SensorReading getLatestReading(long sensorType);
	`/*Returns latest Sensor values.<br>`
          `sensorType = type of Sensor. Check LibConstants.java for types.<br>`
          `returns SensorReading object*/`<br><br>
       	       	 
* #### void getReading(long sensorType, RemoteCallback cb);
        `/*_Returns latest Sensor value (single reading) using callback_<br>
	    _sensorType = type of Sensor. Check LibConstants for types._<br>
	    _cb = Callback object with list that will contain a single returned object of SensorReading_*/`<br><br>
	    
* #### void getReadings(long sensorType, long startTime, long endTime,  RemoteCallback cb);    
	 /`*_Returns Sensor values in a List of SensorReading Objects using callback_`<br>
	    `_sensorType = type of Sensors. Check LibConstants for types._`<br>
	    `_startTime = from time , endTime = to time_`<br>
	    `_cb = Callback object with list that will contain the returned objects of SensorReadings_*/`<br><br>
<hr>
Methods to be added in the future:
`getAverage, getCorrelation, getEntropy, getKMeans,`
	 `getLargest, getMaxValue, getMeanSquare, getMedian,`
	`getMinValue, getRankLargest, getRankSmallest, getRms,`
	 `getRmsError, getSensorDescriptorList, getSmallest, getSum,`
	  `getSumSquare, getTimeRange, sd, var`
<br><br>
The list of methods will be updated as and when new functionality will be added. 

<hr>
## Steps to build the Nervousnet Android Project
1. Download or Clone the nervousnet-android project.
2. Start Android Studio -> File -> Open -> (path to nervousnet-android project/MobileClients/Android/nervousnet)
3. Build and run the project on an emulator or Android device.   

The latest version of the Nervousnet Android App can be downloaded from Android Playstore at:

_https://play.google.com/store/apps/details?id=ch.ethz.coss.nervousnet.hub_
