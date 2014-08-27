## Goals:
In this tutorial you will learn how to:

1. Connect to the Tango service and set up callbacks for the Motion Tracking API.
2. Use Tango pose data to determine the translation and rotation of the device in real space.
3. Pass Tango pose data to OpenGL to render the data in 3D.

## Prerequisites:
* Eclipse configured with the latest version of the Android SDK and SDK Tools.  The SDK is available from the Android SDK Manager or the ADT Plugin for Eclipse.
* Experience with android apps. If you have no experience with Android, you can get started [here](http://developer.android.com/training/basics/firstapp/index.html).
* Project Tango Tablet with the system version 140818A or later. Note: the Android emulator cannot be used for this project or any other project that uses the Project Tango API.

## Download the Sample Code:
* The sample project is hosted [here](https://github.com/ProjectTango/JavaAPI-Examples/). Use `git clone` to clone the repository to your development machine.  
* In the directory on your computer that contains the cloned repository, you should see folders for `JMotionTrackingSample_Start`, `JMotionTrackingSample` and `TangoUtils`.  

## Run the Sample Code:
* Open Eclipse and import the `JMotionTrackingSample_Start`, `JMotionTrackingSample`, and `TangoUtils` projects into your workspace by clicking File -> Import -> Android -> Existing Android Code into Workspace.

* To ensure that your workspace is set up correctly, plug in your Tango tablet and right click on the `JMotionTrackingSample_Start` project and select Run As --> Android Application.  This should launch the application on your Tango Device.  You should see a static grid and camera frustum.

* If you'd like to see the end goal of this tutorial, run the `JMotionTrackingSample` project on your device as well.  This project contains the complete code to render data from the MotionTracking API, and you will build this application over the course of this tutorial.

## Connecting to the Tango Service:
* Now we will connect the main Activity of the project to the Tango service so that we can get pose data from the Motion Tracking API.  From this point forward you will be working in the `JMotionTrackingSample_Start` project.

* Open the file `MotionTracking.java` and add the following imports:

```Java
import com.google.atap.tangoservice.Tango;
import com.google.atap.tangoservice.TangoConfig;
import com.google.atap.tangoservice.TangoPoseData;
import com.google.atap.tangoservice.TangoXyzIjData;
import com.google.atap.tangoservice.Tango.OnTangoUpdateListener;
```

* Now add a `Tango` member variable to the `MotionTracking` class.  The `Tango` class is a client for the Tango system service.  Instantiate the Tango object in `onCreate(...)` and add a call to the `connect()` method in the `onResume()` method to ensure that the Tango service is connected each time your app is opened.

```Java
public class MotionTracking extends Activity {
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

## Managing the Tango Lifecycle:

* You may be familiar with the Android activity lifecycle. Tango apps must manage the configuration of the Tango service at all stages in this lifecycle to ensure that each app receives the correct data from the device.  First, in `onCreate(...)`, set the flags for the Tango configuration capabilities your app will need.  In this case we will only be using the Motion Tracking API.

```Java
protected void OnCreate(Bundle savedInstanceState) {
  ...
  mConfig = new TangoConfig();
  mTango.getConfig(TangoConfig.CONFIG_TYPE_CURRENT, mConfig);
  mConfig.putBoolean(TangoConfig.KEY_BOOLEAN_MOTIONTRACKING,   true);
  // Ex: the following line would enable the Depth Perception API
  // mConfig.putBoolean(TangoConfig.USE_DEPTH,TRUE);
}
```

* When your app resumes and `onResume()` is called, it must lock its configuration.  This will ensure that your app has the Tango capabilities it needs while it is in the foreground.

```Java
@Override
protected void onResume() {	
    super.onResume();
    mTango.lockConfig(mConfig);
    mTango.connect();
}
```

* In `onPause()`, unlock the configuration and disconnect from the Tango service so that other apps can configure Tango while your app is in the background.

```Java
@Override
protected void onPause() {
super.onPause();
	mTango.unlockConfig();
	mTango.disconnect();
}
```

* (TODO: Link to learn more about Tango configurations)

## Getting Pose Data from Tango:
	
* Next, add code in `onCreate(...)` to register callbacks for Tango pose data.  The `onPoseAvailable(...)` callback is invoked when there is a new pose available from the device.  The `TangoPoseData` class contains the (x, y, z) translation data and the (x, y, z, q) rotation quaternion for the Tango device at a particular timestamp.

* The following code takes the `TangoPoseData` object from the callback listener and updates the `TextView`s in our UI.  Note that we have to execute UI changes in a `Runnable` using `runOnUiThread` because services cannot access the UI.

```Java
@Override
protected void onCreate(Bundle savedInstanceState) {
  ...
  mTango = new Tango(this);
  // Listen for new Tango data
  mTango.connectListener(new OnTangoUpdateListener() {
    final DecimalFormat fourDec = new DecimalFormat("0.0000");

    @Override
    public void onPoseAvailable(final TangoPoseData pose) {
      // Run UI updates on the UI thread, doing this in the service's main thread
      //   will result in an error.
      runOnUiThread(new Runnable() {
        @Override
        public void run() {
          // Display pose data on screen in TextViews
	  mPoseX.setText(fourDec.format(pose.translation[0]));
          mPoseY.setText(fourDec.format(pose.translation[1]));
	  mPoseZ.setText(fourDec.format(pose.translation[2]));
	  mPoseQuaternion0.setText(fourDec.format(pose.rotation[0]));
	  mPoseQuaternion1.setText(fourDec.format(pose.rotation[1]));
	  mPoseQuaternion2.setText(fourDec.format(pose.rotation[2]));
	  mPoseQuaternion3.setText(fourDec.format(pose.rotation[3]));
        }
      });
    }
  }
}
```

* Now save your changes and run the app on your Tango device.  As you move and rotate the device you should see the values in the TextViews change. (TODO: Add image)

## Using Pose Data with OpenGL:
* Now we will use the pose data we just displayed as text and pass it to the OpenGL scene to make the camera frustum move as the Tango device moves in the real world.

```Java
@Override
public void onPoseAvailable(final TangoPoseData pose) {
	// Update the Axis and CameraFrustum with new pose data, then render
	mRenderer.getCameraFrustum().updateModelMatrix(pose.translation, pose.rotation);
	mRenderer.getAxis().updateModelMatrix(pose.translation, pose.rotation);
	mGLView.requestRender();
        ...
}
```
* Now save your changes and run the application on your Tango device again.  You should see the frustum move as you move and rotate your device. (TODO: Image or GIF).

* (TODO: Final paragraph)
