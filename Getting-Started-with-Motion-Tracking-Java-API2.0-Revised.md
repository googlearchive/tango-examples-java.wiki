# Prerequisites :
* Android development environment setup on your machine. We recommend using eclipse.
* Experience with android apps. If you have no experience with Android, you can get started [here](http://developer.android.com/training/basics/firstapp/index.html).
* Project Tango Tablet with the system image later than 140818A. Please note android emulator cannot be used for Project Tango API.
* tango_native_service_client_helperlib.jar (to be placed in libs folder of Project).

# Things to do before starting:
* The sample project is hosted [here](https://github.com/ProjectTango/JavaAPI-Examples/tree/MotionTracking_Example_2.0API). Clone the repository from git. Not sure how to clone a git project? [Look here](http://git-scm.com/docs/git-clone).
* Once you clone the repository you'll see two projects in there, JMotionTrackingSample_Start and JMotionTrackingSample_Completed. 

* Make sure to compile and run both the Projects on your Project Tango Device. JMotionTrackingSample_Start basically renders a static OpenGL scene with a grid and a camera frustum which doesn't do anything.  

* JMotionTrackingSample_Completed project uses Motion Tracking Data from Tango API and apply it to the camera frustum as result of which camera frustum in OpenGL scene corresponds to the Project Tablet Movement in the real world.

* This tutorial exactly shows you how to use the Tango API and use the motion tracking data we get and feed it to the OpenGL scene to make the camera frustum correspond to the Project Tango Device movement. For this we are going to use the JMotionTrackingSample_Started add some code to make 

# Tutorial
* Open Eclipse and then File -> New -> Project. Select Android-> "Android Project from Existing Code" and select the JMotionTracking_Start project.

* Open the MotionTracking.java file and import the necessary libraries to access Tango Data.

```Java
import com.google.atap.tangoservice.Tango;
import com.google.atap.tangoservice.TangoConfig;
import com.google.atap.tangoservice.TangoPoseData;
import com.google.atap.tangoservice.TangoXyzIjData;
import com.google.atap.tangoservice.Tango.OnTangoUpdateListener;
```

* Now we add few attributes to our class which connects to tango service and instantiate it in OnCreate call. Then we add a call back listener which has  OnPoseAvailable and OnXyIjAvailable call backs. OnPoseAvailable is called with a TangoPoseData object which has TimeStamp, translation in X,Y,Z format, and quaternion in x,y,z,q format. 

```Java
private Tango mTango;
....
....
@Override
protected void onCreate(Bundle savedInstanceState) {
....
....
// Instantiate the Tango service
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

```Java
@Override
protected void onResume() {
     super.onResume();
     mTango.connect();
}
```
As you can see in the above code we are basically taking the TangoPoseData object we get from the call back listener and update it in our UI with text View. We are updating this in UI thread tango service runs in a separate process and it doesn't have access to UI elements of App which runs in a different process.

* Now the next step is to use this Pose data and pass it our OpenGL scene and make the camera frustum correspond to Tango Device movement in real world. For this our sample code already provides you with a function call in CameraFrustum.java which takes in a float[] of translation in x,y,z format and float[] of quaternion in x,y,z,w and updates the position. Make sure to connect to tango service by adding mTango.connect() in OnResume function.

```Java
.....
.....
@Override
public void onPoseAvailable(final TangoPoseData pose) {
	// Update the Axis and CameraFrustum with new pose data, then render
	mRenderer.getCameraFrustum().updateModelMatrix(pose.translation, pose.rotation);
	mRenderer.getAxis().updateModelMatrix(pose.translation, pose.rotation);
	mGLView.requestRender();
.....
.....
````
Now upon running the apk it should look like below image.

* Now that we added motion tracking data to Camera Frustum, lets do some house keeping so other Tango apps can query the required data cleanly. First step is to set a configuration for our required app. This is recommended to do in OnCreate function. Since this is a motion tracking app we want to use Motion Tracking configuration and lock that in OnResume() call.

```Java
protected void OnCreate(Bundle savedInstanceState){
....
mConfig = new TangoConfig();
mTango.getConfig(TangoConfig.CONFIG_TYPE_CURRENT, mConfig);
mConfig.putBoolean(TangoConfig.KEY_BOOLEAN_MOTIONTRACKING, true);
....
```
For example if we want to enable Depth Perception in our app just add another line : mConfig.putBoolean(TangoConfig.USE_DEPTH,TRUE);

* Now we need to lock this configuration so other apps don't change the configuration unless our app unlocks the configuration. 

```Java
@Override
protected void onResume() {	
    super.onResume();
	mTango.lockConfig(mConfig);
	mTango.connect();
}
```

* Now whenver our app goes in the background OnPause is called, since we dont want our connected to the Tango Service even while its pause, lets unlock the configuration and disconnect the service so other apps can connect to the tango service if required.

```Java
	@Override
	protected void onPause() {
		super.onPause();
		mTango.unlockConfig();
		mTango.disconnect();
	}
```

* Okay we defined our OnPause function, what happens when we go back to our app from OnPause? OnResume is called again which we already defined before, where the configuration for our app is locked and again reconnected to tango service. By following these house keeping steps in every tango application you make, developer can make sure the app transitions from one state to another state cleanly while allowing other apps to make use of tango service.