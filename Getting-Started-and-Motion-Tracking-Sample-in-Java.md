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
[images/MotionTacking2.0/initUI.png]]

* Let’s change this UI to create a similar looking UI(see figure below) where left side represents the Pose Tags and right side represents the actual value.

* This can be achieved by dragging and dropping textviews in the formwidgets on the left side into a relative layout. For now the right 0.0000’s on the right side have id’s as listed below:(Tip: Ids are something you can reference to, from UI so you can change a text’s value dynamically using code)
  * Rotation 0 - 0.0000(id = rotation1)
  * Rotation 1 - 0.0000(id = rotation2)
  * Rotation 2 - 0.0000(id = rotation2)
  * Rotation 3 - 0.0000(id = rotation3)
  * Position X - 0.0000(id = positionX)
  * Position Y - 0.0000(id = positionY)
  * Position Z - 0.0000(id = positionZ)
* With this the UI setup is complete, and these UI elements can be accessed in code using  findViewById (For Example, to find a reference to TextView Rotation 0 use: findViewByID(R.id.rotation0).

# Step 3: Write code in motiontracking.java to access Tango Data and update it on UI.
* Import necessary libraries to access Tango Data

			import com.google.atap.tangoclient.TangoClient;
 		        import com.google.atap.tangoapi.VioStatus;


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
		

