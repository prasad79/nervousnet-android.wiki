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