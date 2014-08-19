# Prerequisites :
* Build on device must be or later than 140808A.
* tango_native_service_client_helperlib.jar (to be placed in libs folder of Project).
* Familiarity with how layouts (UI),thread, runnable classes work in Android.
* Android SDK installed on the development machine

***

# Step 1 - Project Setup:
* Open Eclipse -> File -> Android Application Project
* Let’s setup the basics of the project :
 *  Application Name : JMotionTrackingSample 
 *  Project Name : JMotionTrackingSample
 *  Package Name : com.google.atap.motiontrackingsample
 *  Minimum RequiredSDK : API 17
 *  Target SDK: API 19
 *  Compile with : API 19
 *  Theme: None

* Hit Next button twice and leave the default settings in both the screens. In Create Activity setting, make sure to check the Create Activity Box and select the Blank Activity option and click next.

* In the Blank Activity setting change the Activity name to MotionTracking. This should automatically update the Layout Name to activity_motion_tracking, if not, change the layout name to  activity_motion_tracking and click finish.
* Now a basic hello world Android application is setup. But we want to be able to access the Tango capabilities as well. To do this copy tango-native-service-client-helperlib.jar file into jmotiontrackingsample -> libs folder.
* Now this step of setting up the project is complete and we can move on to setting up the User Interface.

***

# Step 2 : Setup the User Interface to Display the Motion Tracking Data.
* The user interface is determined by the xml file at : res -> layout -> activity_motion_tracking.xml
Just after setting up the project the UI looks something like this :


[[Images/MotionTacking2.0/InitUI.png]]


* Lets add some string resources in res->values->strings.xml file so we can display some static text which don't change over time.
```XML
<?xml version="1.0" encoding="utf-8"?>
<resources>__
    <string name="app_name">JMotionTrackingSample_v2</string>
 	<string name="Quaternion1">Q1 : </string>
 	<string name="Quaternion2">Q2 :</string>
 	<string name="Quaternion3">Q3 :</string>
 	<string name="Quaternion4">Q4 :</string>
 	<string name="Position1">Pos1:</string>
 	<string name="Position2">Pos2:</string>
 	<string name="Position3">Pos3:</string>
</resources>
```
* Let’s change this UI to create a similar looking UI(see figure below) where left side shows the Motion Tracking Data and right side is GLSurfaceView which visualizes the device moment using OpenGL. If you are not familiar with creating UIs or using Layouts in Android, copy paste the content from res->layout->activity_motion_tracking.xml from the sample project into your xml file. Below UI is created using Linear Layout and Android weights. Also below UI is a representation of the device Google->Nexus 7(1200 x 1900) on Landscape mode.

[[Images/MotionTacking2.0/ChangedUI.png]]

*If you examine the contents of the layout xml file there are few ids like shown below which you can access via code and change its value dynamically. For example this id poseX can now be accessed in code using the line : poseX = (TextView) findViewById(R.id.poseX); Now poseX can set be set with whatever value which will be displayed on the UI.

```XML
<LinearLayout
            android:layout_width="fill_parent"
            android:layout_height="0dip"
            android:layout_weight="1"
            android:orientation="horizontal" >
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/Position1" />
            <TextView
                android:id="@+id/poseX"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content" />
</LinearLayout>
```

* With this the UI setup is complete and we can now move on to writing the actual code to access Tango Data.

# Step 3: Write code in motiontracking.java to access Tango Data and update it on UI.
* Import necessary libraries to access Tango Data.

```Java
import com.google.atap.tangoservice.Tango;
import com.google.atap.tangoservice.TangoPoseData;
import com.google.atap.tangoservice.TangoXyzIjData;
import com.google.atap.tangoservice.Tango.OnTangoUpdateListener;
```


* tango-native-service-client-helperlib.jar provides a class called Tango which has some helper code to connect to the Tango service. So all we have to do now is create a variable of Tango and instantiate it in our OnCreate(Bundle savedInstanceState).


```Java
private Tango mTango;
```

* Now in onCreate(Bundle savedInstanceState) add:

			mTango = new Tango(this);

* Now let’s get the references to UI elements where we update our MotionTracking Data in OnCreate(Bundle SavedInstanceState)

```Java
private Tango mTango;
private TextView poseX;
private TextView poseY;
private TextView poseZ;
private TextView poseQuaternion0;
private TextView poseQuaternion1;
private TextView poseQuaternion2;
private TextView poseQuaternion3;
public MTGLRenderer mRenderer;
public GLSurfaceView mGLView;

protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_motion_tracking);
		poseX = (TextView) findViewById(R.id.poseX);
		poseY = (TextView) findViewById(R.id.poseY);
		poseZ = (TextView) findViewById(R.id.poseZ);
		poseQuaternion0 = (TextView) findViewById(R.id.Quaternion1);
		poseQuaternion1 = (TextView) findViewById(R.id.Quaternion2);
		poseQuaternion2 = (TextView) findViewById(R.id.Quaternion3);
		poseQuaternion3 = (TextView) findViewById(R.id.Quaternion4);
		mGLView = (GLSurfaceView) findViewById(R.id.gl_surface_view);
        mTango = new Tango(this);
.....
.....
}
```
* As you can see we have created variable called MTGLRenderer mRenderer, for which the class is not defined yet. So lets define that by adding a new class called MTGLRenderer whose main functionality is render the visualization of Tango Device. But for now we will just define the skeleton of the class and worry about writing the actual rendering code later.   

```Java
public class MTGLRenderer implements GLSurfaceView.Renderer {  
}
```

* Since we are implementing GLSurfaceView.Renderer we need to add necessary libraries and implement the unimplemented functions of the GLSurfaceView.Renderer Interface.

```Java
@Override
	public void onSurfaceCreated(GL10 gl, EGLConfig config) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onSurfaceChanged(GL10 gl, int width, int height) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onDrawFrame(GL10 gl) {
		// TODO Auto-generated method stub
		
	}
```

* So after we made all these changes MTGLRenderer should look something like this: 

```Java
package com.projecttango.jmotiontrackingsample;

import javax.microedition.khronos.egl.EGLConfig;
import javax.microedition.khronos.opengles.GL10;
import android.opengl.GLSurfaceView;

 class MTGLRenderer implements GLSurfaceView.Renderer {

	@Override
	public void onSurfaceCreated(GL10 gl, EGLConfig config) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onSurfaceChanged(GL10 gl, int width, int height) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onDrawFrame(GL10 gl) {
		// TODO Auto-generated method stub
		
	}

}
```
* Now go back to MotionTracking.java and initialize the GLSurfaceView from UI with mGLView and set its renderer.

```Java
mRenderer = new MTGLRenderer();
mGLView.setRenderer(mRenderer);
```
* Lets define our callback function to say what it should do when a pose is available. For now lets update the UI with its data and forget about rendering the visualization.

```Java
mTango.connectListener(new OnTangoUpdateListener() {
			final DecimalFormat fourDec = new DecimalFormat("0.0000");

			@Override
			public void onPoseAvailable(final TangoPoseData pos
				runOnUiThread(new Runnable() {
					@Override
					public void run() {
						poseX.setText(fourDec.format(pose.translation[0]));
						poseY.setText(fourDec.format(pose.translation[1]));
						poseZ.setText(fourDec.format(pose.translation[2]));
						poseQuaternion0.setText(fourDec
								.format(pose.rotation[0]));
						poseQuaternion1.setText(fourDec
								.format(pose.rotation[1]));
						poseQuaternion2.setText(fourDec
								.format(pose.rotation[2]));
						poseQuaternion3.setText(fourDec
								.format(pose.rotation[3]));
					}
				});
			}

			@Override
			public void onXyzIjAvailable(TangoXyzIjData arg0) {
				// TODO Auto-generated method stub
			}
		});
		mTango.connect();
``` 

* With this addition you should be able to compile the apk and see the Motion  Tracking data updating with a blank screen on the right. (See figure below).
[[Images/MotionTacking2.0/Final.png]]


* As you can see we are now able to see the Motion Tracking Data coming and getting updated in our UI. Now lets write some code to actually render an Object using this data in a OpenGL context. 
		