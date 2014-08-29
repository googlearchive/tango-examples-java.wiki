## Goals:
This guide describes the basics of the Project Tango Motion Tracking API.  You will build a simple OpenGL graphics app in Java that will render the motion of your Project Tango device.  You will learn three important skills by following this guide:

1. Connecting to the Tango service and setting up callbacks for the Motion Tracking API.
2. Using Tango pose data to determine the translation and rotation of the device in real space.
3. Passing Tango pose data to OpenGL to render the data in 3D.

## Prerequisites:
In order to successfully follow this guide, you will need:

* Eclipse configured with the latest version of the Android SDK and SDK Tools.  The SDK is available from the Android SDK Manager or the ADT Plugin for Eclipse.
* Experience developing Android apps. If you have never made an Android app before, you can get started [here](http://developer.android.com/training/basics/firstapp/index.html).
* Project Tango Tablet with the system version 140818A or later. 
  **Note**: the Android emulator cannot be used for this project or any other project that uses the Project Tango API.

## Setting Up the Motion Tracking Sample:
### Download the Sample Code:
The sample project is hosted on [GitHub](https://github.com/ProjectTango/JavaAPI-Examples/).  To download the code you will need for this guide, run the following command:

    git clone https://github.com/ProjectTango/JavaAPI-Examples/

You should now have a directory named `JavaAPI-Examples`.  In the directory you should see folders for `JMotionTrackingSample_Start`, `JMotionTrackingSample` and `TangoUtils`.

### Run the Sample Code:
To ensure that your environment and device are correctly configured, we will first compile the sample code and run it on your Project Tango tablet.

1. Open Eclipse and import the `JMotionTrackingSample_Start`, `JMotionTrackingSample`, and `TangoUtils` projects into your workspace by clicking **File > Import > Android > Existing Android Code into Workspace**.  Do this once for each of the three projects.

2. Plug in your Project Tango tablet and right click on the `JMotionTrackingSample_Start` project and select **Run As > Android Application**.  This should launch the application on your Tango Device.  You should see a static grid and camera frustum.

3. If you'd like to see the end goal of this tutorial, run the `JMotionTrackingSample` project on your device as well.  This project contains the complete code to render data from the MotionTracking API, and you will build this application over the course of this tutorial.

## Connecting to the Tango Service:
In order to use Motion Tracking data in your app, you must the main Activity of the project to the Tango service so that you can begin receiving pose data from the device.  From this point forward you will be working in the `JMotionTrackingSample_Start` project.

Open the file `MotionTracking.java` and add the following imports:

```Java
import com.google.atap.tangoservice.Tango;
import com.google.atap.tangoservice.TangoConfig;
import com.google.atap.tangoservice.TangoCoordinateFramePair;
import com.google.atap.tangoservice.TangoPoseData;
import com.google.atap.tangoservice.TangoXyzIjData;
import com.google.atap.tangoservice.Tango.OnTangoUpdateListener;
```

Next, add a `Tango` member variable to the `MotionTracking` class.  The `Tango` class is a client for the Tango system service.  Instantiate the Tango object in `onCreate(...)` and add a call to the `connect()` method in the `onResume()` method to ensure that the Tango service is connected each time your app is opened.

```Java
public class MotionTracking extends Activity implements View.OnClickListener {
    ...
    private Tango mTango;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        ...
        mTango = new Tango(this);
    }
    
    @Override
    protected void onResume() {
        super.onResume();
        mTango.connect();
    }
```

Now your app is ready to interact with the Tango service.

## Managing the Tango Lifecycle:

You may be familiar with the Android Activity lifecycle.  You must manage the configuration of the Tango service at all stages in this lifecycle to ensure that your app receives the correct data from the device.  To start, add a `TangoConfig` member variable to the `MotionTracking` class.  Then, in `onCreate(...)`, set the flags for the Tango configuration capabilities your app will need.  In this case we will only be using the Motion Tracking API.  

```Java
public class MotionTracking extends Activity implements View.OnClickListener {
    ...
    private TangoConfig mConfig;
    ...
    protected void OnCreate(Bundle savedInstanceState) {
        ...
        mTango = new Tango(this);
        // Set up Tango configuration for motion tracking
        // 	    If you want to use other APIs, add more appropriate to the config like:
        // 	    mConfig.putBoolean(TangoConfig.KEY_BOOLEAN_DEPTH, true)
        mConfig = new TangoConfig();
        mTango.getConfig(TangoConfig.CONFIG_TYPE_CURRENT, mConfig);
        mConfig.putBoolean(TangoConfig.KEY_BOOLEAN_MOTIONTRACKING,   true);
    }
```

When your app resumes and `onResume()` is called, it must lock its configuration.  This will ensure that your app has the Tango capabilities it needs while it is in the foreground and prevent other apps from changing the configuration.

```Java
@Override
protected void onResume() {	
    super.onResume();
    mTango.lockConfig(mConfig);
    mTango.connect();
}
```

In `onPause()`, unlock the configuration and disconnect from the Tango service so that other apps can configure Tango while your app is in the background.

```Java
@Override
protected void onPause() {
    super.onPause();
    mTango.unlockConfig();
    mTango.disconnect();
}
```

## Getting Pose Data from Tango:
	
Next, add code in `onCreate(...)` to register callbacks for Tango pose data.  The `onPoseAvailable(...)` callback is invoked when there is a new pose available from the device.  The `TangoPoseData` class contains the (x, y, z) translation data and the (x, y, z, q) rotation quaternion for the Tango device at a particular timestamp.

The following code takes the `TangoPoseData` object from the callback listener and updates the `TextView`s in our UI.  Note that we have to execute UI changes in a `Runnable` using `runOnUiThread` because services cannot access the UI.

```Java
protected void onCreate(Bundle savedInstanceState) {
    ...
    // Select coordinate frame pairs
    ArrayList<TangoCoordinateFramePair> framePairs = new ArrayList<TangoCoordinateFramePair>();
    framePairs.add(new TangoCoordinateFramePair(TangoPoseData.COORDINATE_FRAME_START_OF_SERVICE,
        		TangoPoseData.COORDINATE_FRAME_DEVICE));
        
    // Listen for new Tango data
    int statusCode = mTango.connectListener(framePairs,new OnTangoUpdateListener() {

	@Override
	public void onPoseAvailable(final TangoPoseData pose) {
	    runOnUiThread(new Runnable() {
	        @Override
	        public void run() {
    	            // Display pose data on screen in TextViews
    	            mPoseX.setText(Float.toString(pose.translation[0]));
    	            mPoseY.setText(Float.toString(pose.translation[1]));
    	            mPoseZ.setText(Float.toString(pose.translation[2]));
    	            mPoseQuaternion0.setText(Float.toString(pose.rotation[0]));
    	            mPoseQuaternion1.setText(Float.toString(pose.rotation[1]));
    	            mPoseQuaternion2.setText(Float.toString(pose.rotation[2]));
    	            mPoseQuaternion3.setText(Float.toString(pose.rotation[3]));
    					
    	            // Display status of this TangoPose object
    	            if (pose.statusCode == TangoPoseData.POSE_VALID) {
    	                mPoseStatus.setText("Valid");
    	            } else if (pose.statusCode == TangoPoseData.POSE_INVALID) {
    	                mPoseStatus.setText("Invalid");
    	            } else if (pose.statusCode == TangoPoseData.POSE_INITIALIZING) {
    	                mPoseStatus.setText("Initializing");
    	            } else if (pose.statusCode == TangoPoseData.POSE_UNKNOWN) {
    	                mPoseStatus.setText("Unknown");
    	            }
		}
	    });
        }

        @Override
        public void onXyzIjAvailable(TangoXyzIjData arg0) {
            // We are not using TangoXyzIjData for this application
        }
    });
}
```

Now save your changes and run the app on your Tango device.  As you move and rotate the device you should see the values in the `TextView`s change on the left half of the screen. (TODO: Add image)

## Using Pose Data with OpenGL:
The final step is to use the pose data that you just printed to the screen control the movement of the OpenGL scene.  We will pass the pose data to the OpenGL rendere to make the `CameraFrustum` and other scene objects move as the Tango device moves in the real world.

```Java
@Override
public void onPoseAvailable(final TangoPoseData pose) {
    // Update the Axis and CameraFrustum with new pose data, then render
    mRenderer.getTrajectory().updateTrajectory(pose.translation);
    mRenderer.getModelMatCalculator().updateModelMatrix(pose.translation, pose.rotation);
    mGLView.requestRender();
    ...
}
```

Save your changes and run the application on your Tango device again.  You should see the frustum move as you move and rotate your device. (TODO: Image or GIF).

## Next Steps
TODO

## Troubleshooting
TODO