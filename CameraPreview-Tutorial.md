##  Step 1: Project Setup
Follow the Step 1 of MotionTracking Sample for setting up the project. 

##  Step 2: Setup User Interface to View the VideoFrames we get from TangoAPI.

* For this functionality of Videooverlay we use a helper function called TangoCameraView class which hides and takes care of copying and converting the VideoFrame data into a ImageView. 
So add com.google.atap.tangoclient.tangocameraview to the layout

			 <com.google.atap.tangoclient.TangoCameraView
        				android:id="@+id/VideoOverLay"
        				android:layout_width="824dp"
        				android:layout_height="422dp" />



* Now in our we code we will try to reference this UI element and print out the VideoData from TangoCameraView into it.

##  Step 3: Write code in VideoOverlaySample.java to access Tango Data and update it on UI.
 * Import necessary libraries to access TangoData. 
		
		import com.google.atap.tangoapi.VioStatus;
import com.google.atap.tangoclient.TangoCameraView;
import com.google.atap.tangoclient.TangoCameraView.OnStatusUpdateListener;
import com.google.atap.tangoclient.TangoClient;

* Declare  TangoClient and TangoCameraview variables and instantiate them in OnCreate function which is shown in the coming steps
		
		private TangoCameraView mTangoCameraView;
	 	private TangoClient mTangoClient;

* In OnCreate(Bundle savedInstanceState) make sure layout is set using setContentView
		
		setContentView(R.layout.activity_video_overlay_sample);

* Now find the reference to VideoOverlay UI element and set it to mTangoCameraView. Also instantiate mTangoClient with useVideoOverlay bool set to true.
	
		mTangoCameraView = (TangoCameraView) findViewById(R.id.VideoOverLay);
		mTangoClient = new TangoClient(this, true, true, true);

* Now to display the camera preview we use a function called startPreview which takes in OnStatusUpdateListener callback interface as an argument. So lets define that interface first:

		 final OnStatusUpdateListener poseUpdateListener = new OnStatusUpdateListener(){
           		 @Override
            	public void onStatusUpdate(final VioStatus status) {
             	runOnUiThread(new Runnable() {
                	@Override
                	public void run() {
                      	mTangoCameraView.getUpdate();
                	}
              	});
            	}
          		};
* Now lets call the startPreview function:

		 mTangoCameraView.startPreview(mTangoClient, poseUpdateListener, false);

startPreview takes in the poseUpdateListener and calls it when ever a new frame is available. As you can see in poseUpdateListener we have a runonUIThread pasrt which updates that video frame onto UI. 

* Now you can build and run the apk on your device, this will look something like this :
		
