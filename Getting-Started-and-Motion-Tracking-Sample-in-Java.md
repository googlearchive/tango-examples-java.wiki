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

* Add an interface called poseUpdateListener which listens if a pose is updated and a function poseUpdate(VioStatus status) is called back when there is an update in pose(for now it is called in thread every 50ms instead)
			
                        public interface poseUpdateListener{
			       void onPoseUpdate(VioStatus pose);
			       }
                        private poseUpdateListener poseCallBack;

* tango-service-client.jar provides a class called TangoClient which has some helper code to connect to the Tango service in its constructor. So all we have to do now is create a variable of TangoClient and instantiate it in our OnCreate(Bundle savedInstanceState)
			 
                        private TangoClient mTangoClient;

* Now in onCreate(Bundle savedInstanceState) add:

			mTangoClient = new TangoClient(this, false,false,false);
                        TangoClient(Activity activity,bool enableVideo,bool enableDepth, bool useAreaLearning)

* Now let’s get the references to UI elements where we update our MotionTracking Data in OnCreate(Bundle SavedInstanceState)
			        final TextView rot0 = (TextView) findViewById(R.id.rotation0);
        			final TextView rot1 = (TextView) findViewById(R.id.rotation1);
        			final TextView rot2 = (TextView) findViewById(R.id.rotation2);
        			final TextView rot3 = (TextView) findViewById(R.id.rotation3);
        			final TextView pos0 = (TextView) findViewById(R.id.positionX);
        			final TextView pos1 = (TextView) findViewById(R.id.positionY);
        			final TextView pos2 = (TextView) findViewById(R.id.positionZ);
       
* Let’s define our poseCallBack’s onPoseUpdate function so it knows what to do when a pose is available.
			
                                poseCallBack = new poseUpdateListener(){
            		        @Override
           		        public void onPoseUpdate(final VioStatus status) {
              		        final DecimalFormat fourDec = new DecimalFormat("0.0000");
              		        runOnUiThread(new Runnable() {
                		         @Override
                		         public void run() {
                  		         try {
                    		              rot0.setText(fourDec.format(status.rotation[0]));
                    		              rot1.setText(fourDec.format(status.rotation[1]));
                    		              rot2.setText(fourDec.format(status.rotation[2]));
                    		              rot3.setText(fourDec.format(status.rotation[3]));
                    	 	              pos0.setText(fourDec.format(status.translation[0]));
                    		              pos1.setText(fourDec.format(status.translation[1]));
                    		              pos2.setText(fourDec.format(status.translation[2]));
                  	                     } 
                                         catch (Exception e) {
                    			      e.printStackTrace();
                  			}
                                     }
                                  });
                                }
                              };

* This code block essentially updates the UI we referenced using findViewById and update it with the values in VioStatus. This update happens whenever poseCallBack.onPoseUpdate(VioStatus status) is called.
Also note that we update the UI using runOnUiThread. This makes more sense as we move on to next step where we update the poses in a separate thread, and this thread being a non UI thread cannot access UI elements directly.

* Now let’s define another function which creates a thread and updates the poses periodically by calling poseCallBack.onPoseUpdate(VioStatus status)
	
                   public void poseUpdater()
    	           {
    	            new Thread(new Runnable() {
                     @Override
                    public void run() {
                 while (mTangoClient != null) {
                     try {
                         	mTangoClient.applicationDoStep();
                if (poseCallBack != null)
                {                                           
                 poseCallBack.onPoseUpdate(mTangoClient.getLatestStatus(TangoClient.POSE_ESTIMATOR));
                         }              
                         Thread.sleep(50);
                     	} catch (Exception e) {
                         		e.printStackTrace();
                     		}
                 		}
            	 }
        	 }).start();
    	}

* poseUpdater function basically creates a new thread which looks for a Updated Pose every 50 milliseconds by calling TangoClient.GetLatestStatus(int PoseType). Here we are printing out the motion tracking data in the Estimator format, but feel free to change this to the Android or OpenGl formats using TangoClient.POSE_ANDROID or TangoClient.POSE_OPENGL. 

* Make sure to call poseUpdater() function in OnCreate to start the background thread.
* Now you can compile and run the apk on your device which looks similar to this.
		
