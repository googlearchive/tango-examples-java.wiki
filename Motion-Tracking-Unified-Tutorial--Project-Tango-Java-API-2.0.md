## Prerequisites:
This guide gives you an overview of steps a developer need to do for developing apps for Project Tango Device using either C API / Java API.

1. Eclipse configured with the latest version of the Android SDK and SDK Tools. The SDK is available from the Android SDK Manager or the latest version of the ADT.
1. Experience developing Android apps either in Java or NDK. If you have never made an Android app before, you can get started [here](http://developer.android.com/training/basics/firstapp/index.html).
1. Project Tango Tablet with the system version 140818A or later. **Note:** the Android emulator cannot be used for this project or any other project that uses the Project Tango API.

## Download the Sample Code:
The sample projects are hosted on GitHub.

	git clone https://github.com/googlesamples/tango-examples-java

##Code

* Import the necessary libraries: 
```Java
import com.google.atap.tangoservice.Tango;
import com.google.atap.tangoservice.TangoConfig;
import com.google.atap.tangoservice.TangoEvent;
import com.google.atap.tangoservice.TangoPoseData;
import com.google.atap.tangoservice.TangoXyzIjData;
import com.google.atap.tangoservice.Tango.OnTangoUpdateListener;
import com.google.atap.tangoservice.TangoCoordinateFramePair;
```

* At your entry point of the app or when the app needs to use Tango API, we need to first initialize the Tango Service.Please note for java need to initialize with the application's context.

```Java
private Tango mTango	
mTango = new Tango(this)
```

* Before we connect to the Tango Service we need to set a configuration for the Service. We want to use the Motion Tracking data from the API so lets set that in the configuration.

```Java
 // Create a new Tango Configuration and enable the MotionTracking API
        mConfig = new TangoConfig();
        mTango.getConfig(TangoConfig.CONFIG_TYPE_CURRENT, mConfig);
        mConfig.putBoolean(TangoConfig.KEY_BOOLEAN_MOTIONTRACKING, true);
        mTango.connect();
```

* The above step lets the app connect to the Tango Service making the app ready to receive the Tango Data through the API. TO receive the Tango Data we first need to set up some call back listeners.

