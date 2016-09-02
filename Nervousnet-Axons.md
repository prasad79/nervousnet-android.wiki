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
1)	Include the nervousnetLIB project as a library project of your Android project. 
In Android Studio,:
•	build.gradle (Project) add:
repositories {
    jcenter()
}


•	build.gradle (Module) add: 
dependencies {
    compile 'ch.ethz.coss.nervousnet:nervousnetLIB:0.7.35'
}

**The latest version of the nervousnetLIB can be found at: 
http://jcenter.bintray.com/ch/ethz/coss/nervousnet/nervousnetLIB/
https://bintray.com/ppulikal/maven/nervousnetLIB/

2)	In the manifest file of your Android project define the Nervousnet Permissions:
<uses-permission android:name="ch.ethz.coss.nervousnet.hub.BIND_PERM" />


3)	In your main activity implement 
Interface NervousnetServiceConnectionListener  and its methods

public void onServiceConnected();

public void onServiceDisconnected();

public void onServiceConnectionFailed(ErrorReading errorReading);

4)	To connect to the Nervousnet Service
nervousnetServiceController = new NervousnetServiceController(LightmeterActivity.this, this);
nervousnetServiceController.connect();

