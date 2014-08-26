# Prerequisites:
* Eclipse configured with the latest version of the Android SDK and SDK Tools.  The SDK is available from the Android SDK Manager or the ADT Plugin for Eclipse.
* Experience with android apps. If you have no experience with Android, you can get started [here](http://developer.android.com/training/basics/firstapp/index.html).
* Project Tango Tablet with the system image later than 140818A. Please note android emulator cannot be used for Project Tango API.


# Download the Sample Code:
* The sample project is hosted [here](https://github.com/ProjectTango/JavaAPI-Examples/tree/MotionTracking_Example_2.0API). Use `git clone` to clone the repository to your development machine.  
* Once you clone the repository you'll see two projects in there, JMotionTrackingSample_Start and JMotionTrackingSample_Completed. 

# Run the Sample Code:
* Open Eclipse and import the `JMotionTrackingSample_Start` and `JMotionTrackingSample` projects into your workspace.  In Eclipse select File -> Import -> Android -> Existing Android Code into Workspace.

* Make sure to compile and run both the Projects on your Project Tango Device. JMotionTrackingSample_Start basically renders a static OpenGL scene with a grid and a camera frustum which doesn't do anything.  

* JMotionTrackingSample_Completed project uses Motion Tracking Data from Tango API and apply it to the camera frustum as result of which camera frustum in OpenGL scene corresponds to the Project Tablet Movement in the real world.

# Getting Pose Data from Tango:
* Now we will modify the JMotionTrackingSample_Start project to use Tango Motion Tracking APIs to move the objects in the OpenGL scene.

* Open the MotionTracking.java file and add the following imports:

```Java
import com.google.atap.tangoservice.Tango;
import com.google.atap.tangoservice.TangoConfig;
import com.google.atap.tangoservice.TangoPoseData;
import com.google.atap.tangoservice.TangoXyzIjData;
import com.google.atap.tangoservice.Tango.OnTangoUpdateListener;
```

* Now add a Tango variable to the MotionTracking class.  The Tango class is a client for the Tango system service.  Instantiate the Tango object in `onCreate` and add a call to the `connect()` method in the `onResume()` method to ensure that the Tango service is connected each time your app is opened.

```Java
public class MotionTracking extends Activity {
…
private Tango mTango;
…
@Override
protected void onCreate(Bundle savedInstanceState) {
…
	mTango = new Tango(this);
}

@Override
protected void onResume() {
     super.onResume();
     mTango.connect();
}
```
	
* Next, add code in `onCreate` to register callbacks for Tango pose data.  The onPoseAvailable callback is invoked when there is a new pose available.  The TangoPoseData class contains the (x, y, z) translation data and the (x, y, z, q) rotation quaternion for the Tango device at a particular timestamp.

```Java
@Override
protected void onCreate(Bundle savedInstanceState) {
....
....
mTango = new Tango(this);
// Listen for new Tango data
mTango.connectListener(new OnTangoUpdateListener() {
	final DecimalFormat fourDec = new DecimalFormat("0.0000");

	@Override
	public void onPoseAvailable(final TangoPoseData pose) {
        // Run UI updates on the UI thread, doing this in the service's main thread
	//	will result in an error.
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

```

* The code above takes the TangoPoseData object from the callback listener and updates the TextViews in our UI.  Note that we have to execute UI changes using `runOnUiThread` because services cannot access the UI.

* Now run the app on your Tango device.  As you move and rotate the device you should see the values in the TextViews change. (TODO: Add image)

# Using Pose Data with OpenGL
* Now use the pose data and pass it to the OpenGL scene to make the camera frustum correspond to Tango Device movement in real world.

```Java
@Override
public void onPoseAvailable(final TangoPoseData pose) {
	// Update the Axis and CameraFrustum with new pose data, then render
	mRenderer.getCameraFrustum().updateModelMatrix(pose.translation, pose.rotation);
	mRenderer.getAxis().updateModelMatrix(pose.translation, pose.rotation);
	mGLView.requestRender();
}
```
* Now run the application on your Tango device.  You should see the frustum move as you move and rotate your device. (TODO: Image or GIF)

* The final step is to manage the lifecycle of our app.  Tango apps must manage the configuration of the Tango service to ensure that each app receives the correct data from the device.  In onCreate, set the flags for the Tango configuration capabilities your app will need.

```Java
protected void OnCreate(Bundle savedInstanceState){
....
mConfig = new TangoConfig();
mTango.getConfig(TangoConfig.CONFIG_TYPE_CURRENT, mConfig);
mConfig.putBoolean(TangoConfig.KEY_BOOLEAN_MOTIONTRACKING, true);
// To enable Depth Perception in our app just add: 
// mConfig.putBoolean(TangoConfig.USE_DEPTH,TRUE);
....
}
```

* When the app resumes, it should lock its configuration to ensure that it remains constant while in use.

```Java
@Override
protected void onResume() {	
    super.onResume();
    mTango.lockConfig(mConfig);
    mTango.connect();
}
```

* In `onPause`, unlock the configuration so that other apps can configure Tango while your app is in the background.

```Java
@Override
protected void onPause() {
super.onPause();
	mTango.unlockConfig();
	mTango.disconnect();
}
```

* (TODO: Link to learn more about Tango configurations)
* (TODO: Final paragraph)
