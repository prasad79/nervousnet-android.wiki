# Axons (An Overview):
 _Nervousnet Axons are native android applications, hybrid applications, beacons, hardware sensors that connect to the Nervousnet Android mobile application for reading and writing sensor data and related analytical data._

For the Android project, we start with building native axons or apps, that connect to the Nervousnet Mobile Application and request for sensor data.
<br>
## Prerequisites
Since nervousnet Mobile APIs is based on the Android Services and Android Interface Definition Language (AIDL) it would be good to read and understand how it works at:<br>
_https://developer.android.com/guide/components/services.html_<br>
_https://developer.android.com/guide/components/aidl.html_<br>
For using the nervousnet mobile API’s requires calling a remote interface defined with AIDL<br>
_https://developer.android.com/guide/components/aidl.html#Calling_<br><br>

## Tools
* Android Studio <br>

## JavaDoc
https://github.com/nervousnet/nervousnet-android/tree/master/Documents/Technical/Android/APIs<br>
Click on index.html to launch the API documentation in your browser.<br>
NervousnetRemote.aidl Interface inside nervousnetLIB/aidl folder lists all API’s that can be used by External Apps.<br>

## Sample Android Axons Project <br>
(Inside GitHub project -> Mobile Clients -> Android -> Sample Extensions -> *) <br>
* Lightmeter : <br>
      https://github.com/nervousnet/nervousnet-android/tree/master/MobileClients/Android/SampleExtensions/Lightmeter<br><br>
* Accelerometer : <br>
     https://github.com/nervousnet/nervousnet-android/tree/master/MobileClients/Android/SampleExtensions/Accelerometer<br><br>
* Noisemeter : <br>
     https://github.com/nervousnet/nervousnet-android/tree/master/MobileClients/Android/SampleExtensions/Noisemeter<br><br>

## Steps to connect your Android App(Axon) to Nervousnet Service:<br>
1)	Include the nervousnetLIB project as a library project of your Android project. <br>
In Android Studio:<br>
build.gradle (Project) add:<br>
`repositories {`
    `jcenter()`
`}`

<br>
build.gradle (Module) add:<br>
`dependencies {`
    `compile 'ch.ethz.coss.nervousnet:nervousnetLIB:0.7.35'`
`}`

<br>
**The latest version of the nervousnetLIB can be found at: <br>
`http://jcenter.bintray.com/ch/ethz/coss/nervousnet/nervousnetLIB/`
`https://bintray.com/ppulikal/maven/nervousnetLIB/`
<br><br>
2)	In the manifest file of your Android project define the Nervousnet Permissions:<br><br>
`<uses-permission android:name="ch.ethz.coss.nervousnet.hub.BIND_PERM" />`
<br><br>
3)	In your main activity implement <br>
`Interface NervousnetServiceConnectionListener  and its methods`<br><br>
`public void onServiceConnected();`<br>
`public void onServiceDisconnected();`<br>
`<brpublic void onServiceConnectionFailed(ErrorReading errorReading);`<br><br>

4)	To connect to the Nervousnet Service<br><br>
`nervousnetServiceController = new NervousnetServiceController(LightmeterActivity.this, this);`<br>
`nervousnetServiceController.connect();`<br><br>

5)	Once the service is connected a callback is received inside the method<br>
`onServiceConnected()`
<br><br>
6)	To disconnect from the nervousnet Service call:<br>
`nervousnetServiceController.disconnect();`
<br><br>

7)	Once your app is connected to the Nervousnet Service you can use the methods to request for sensor data:<br><br>
`•	SensorReading getLatestReading(long sensorType);`<br>
`•	void getReading(long sensorType, RemoteCallback cb);`<br>
`•	void getReadings(long sensorType, long startTime, long endTime, RemoteCallback cb);`<br>
<br><br>

### NOTE: <br>
Please look into the Sample Axons Project for Lightmeter to understand a sample implementation<br>
A pdf with all these steps can be found at:<br>
https://github.com/nervousnet/nervousnet-android/blob/master/Documents/Technical/Android/How-To_use_nervousnet_android_API.pdf


***
