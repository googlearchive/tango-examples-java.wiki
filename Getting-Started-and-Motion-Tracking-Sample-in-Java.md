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

# Step 4: Rendering:
* First we need to define what objects we want to render in our scene. For starters, lets assume we want to draw a Grid which represents the floor and a camera frustum which represents the Tango Device.
* So as a first step lets define our Grid by creating a new class called Grid in the package com.projecttango.jmotiontrackingsample.renderables.

* Now lets add few basic properties of this class like shadercode, grid range, model matrix,
model view matrix and model view projection matrix. 

```Java
private static final String vertexShaderCode = 
			"uniform mat4 uMVPMatrix;" 
			+"attribute vec4 vPosition;" 
			+"void main() {" 
			+"gl_Position = uMVPMatrix * vPosition;" 
			+"}";
	private static final String fragmentShaderCode = 
			"precision mediump float;"
			+ "uniform vec4 vColor;" 
			+ "void main() {"
			+ " gl_FragColor = vec4(0.8,0.8,0.8,1.0);" 
			+ "}";

	private static final int GRID_RANGE_M = 100;
	private static final int BYTES_PER_FLOAT = 4;
	private FloatBuffer mVertexBuffer;
	private final int mProgram;
	private float[] modelMatrix = new float[16];
	private float[] mvMatrix = new float[16];
	private float[] mvpMatrix = new float[16];
	private int mPosHandle;
	private int mMVPMatrixHandle;
	static final int COORDS_PER_VERTEX = 3;
```

* Now before we write our constructor for Grid lets define a static function in MTGLRenderer.java class  which compiles a shader and returns a handle to it.
 
In MTGLRenderer.java

```Java
public static int loadShader(int type, String shaderCode) {
		// create a vertex shader type (GLES20.GL_VERTEX_SHADER)
		// or a fragment shader type (GLES20.GL_FRAGMENT_SHADER)
		int shader = GLES20.glCreateShader(type);

		// add the source code to the shader and compile it
		GLES20.glShaderSource(shader, shaderCode);
		GLES20.glCompileShader(shader);

		return shader;
}
```

Please be aware this might require you to import android.opengl.GLES20 library.

* Now since the the function to compile shader code is ready, lets define our Grid constructor which basically initializes our vertex buffer and create a handle for the gl context. Again please be aware you might have to import necessary libraries.

```Java
public Grid() {
		ByteBuffer vertexByteBuffer = ByteBuffer
				.allocateDirect((GRID_RANGE_M * 2 + 1) * 4 * 3
						* BYTES_PER_FLOAT);
		vertexByteBuffer.order(ByteOrder.nativeOrder());
		mVertexBuffer = vertexByteBuffer.asFloatBuffer();
		for (int x = -GRID_RANGE_M; x <= GRID_RANGE_M; x++) {
			mVertexBuffer.put(new float[] { x, 0f, (float) -GRID_RANGE_M });
			mVertexBuffer.put(new float[] { x, 0f, (float) GRID_RANGE_M });
		}

		for (int z = -GRID_RANGE_M; z <= GRID_RANGE_M; z++) {
			mVertexBuffer.put(new float[] { (float) -GRID_RANGE_M, 0f, z });
			mVertexBuffer.put(new float[] { (float) GRID_RANGE_M, 0f, z });
		}
		int vertexShader = MTGLRenderer.loadShader(GLES20.GL_VERTEX_SHADER,
				vertexShaderCode);
		int fragShader = MTGLRenderer.loadShader(GLES20.GL_FRAGMENT_SHADER,
				fragmentShaderCode);
		mProgram = GLES20.glCreateProgram();
		GLES20.glAttachShader(mProgram, vertexShader);
		GLES20.glAttachShader(mProgram, fragShader);
		GLES20.glLinkProgram(mProgram);

		Matrix.setIdentityM(modelMatrix, 0);
}
```

* Now lets define a function which tells opengl what to do when you want to draw the grid.

```Java
public void draw(float[] viewMatrix, float[] projectionMatrix) {
		GLES20.glUseProgram(mProgram);
		mVertexBuffer.position(0);
		Matrix.setIdentityM(mvMatrix, 0);
		Matrix.setIdentityM(mvpMatrix, 0);
		Matrix.multiplyMM(mvMatrix, 0, viewMatrix, 0, modelMatrix, 0);
		Matrix.multiplyMM(mvpMatrix, 0, projectionMatrix, 0, mvMatrix, 0);

		mPosHandle = GLES20.glGetAttribLocation(mProgram, "vPosition");
		GLES20.glVertexAttribPointer(mPosHandle, COORDS_PER_VERTEX,
				GLES20.GL_FLOAT, false, 0, mVertexBuffer);
		GLES20.glEnableVertexAttribArray(mPosHandle);
		
		mMVPMatrixHandle = GLES20.glGetUniformLocation(mProgram, "uMVPMatrix");
		GLES20.glUniformMatrix4fv(mMVPMatrixHandle, 1, false, mvpMatrix, 0);
		
		GLES20.glLineWidth(3);
		GLES20.glDrawArrays(GLES20.GL_LINES, 0, (GRID_RANGE_M * 2 + 1) * 4);
}
```

In the above function we are basically taking two float[16] arrays which defines the view and projection matrices, multiply them to make a ModelViewMatrix and pass it to the shader using glUniformMatrix4fv call. Also note that we are enabling our vertex buffer using glEnableVertexAttribArray call. Finally, we draw the grid by calling the glDrawArrays call.

* Now lets setup our MTGLRenderer to draw the grid. Firstly we need to do a basic set up of defining our view and projection matrices, along with the back ground color. To know more about this setup please refer to Android tutorial about Graphics.

```Java
package com.projecttango.jmotiontrackingsample;

import static android.opengl.GLES20.GL_DEPTH_TEST;
import static android.opengl.GLES20.glClearColor;
import static android.opengl.GLES20.glEnable;
import static android.opengl.GLES20.glViewport;
import static android.opengl.Matrix.setLookAtM;

import javax.microedition.khronos.egl.EGLConfig;
import javax.microedition.khronos.opengles.GL10;

import com.projecttango.jmotiontrackingsample.Renderables.Grid;
import android.opengl.GLES20;
import android.opengl.GLSurfaceView;
import android.opengl.Matrix;

public class MTGLRenderer implements GLSurfaceView.Renderer {
	
	private Grid mFloorGrid;
	private float[] mViewMatrix = new float[16];
	private static final float CAMERA_FOV = 45f, CAMERA_NEAR = 1f,
			CAMERA_FAR = 200f;
	
	private float mCameraAspect;
	private float[] mProjectionMatrix = new float[16];

	@Override
	public void onSurfaceCreated(GL10 gl, EGLConfig config) {
		// TODO Auto-generated method stub
		glClearColor(0.5f, 1f, 1f, 1.0f);
		glEnable(GL_DEPTH_TEST);
		Matrix.setIdentityM(mViewMatrix, 0);
		setLookAtM(mViewMatrix, 0, 0f, 0f, 10f, 0f, 0f, 0f, 0f, 1f, 0f);
	}

	@Override
	public void onSurfaceChanged(GL10 gl, int width, int height) {
		// TODO Auto-generated method stub
		glViewport(0, 0, width, height);
		mCameraAspect = (float) width / height;
		Matrix.perspectiveM(mProjectionMatrix, 0, CAMERA_FOV, mCameraAspect,
				CAMERA_NEAR, CAMERA_FAR);
	}

	@Override
	public void onDrawFrame(GL10 gl) {
		// TODO Auto-generated method stub
		GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT | GLES20.GL_DEPTH_BUFFER_BIT);
	}
	
	public static int loadShader(int type, String shaderCode) {
		// create a vertex shader type (GLES20.GL_VERTEX_SHADER)
		// or a fragment shader type (GLES20.GL_FRAGMENT_SHADER)
		int shader = GLES20.glCreateShader(type);

		// add the source code to the shader and compile it
		GLES20.glShaderSource(shader, shaderCode);
		GLES20.glCompileShader(shader);

		return shader;
	}

}
```

* With this step it should like something like this: 

[[Images/MotionTacking2.0/DrawSetup.png]]

* Now lets add Grid to the opengl scene and change the background color to white. Also change our view matrix's eye to 0,10,10 , to give bird's eye view effect. ( Tip: setLookAtM call is very similar to gluLookAt where you specify an eye, a center and an up vector). After this we call the Grid's draw() function in the onDrawFrame which is called every draw call.

```Java 
...
...
private Grid mFloorGrid;

@Ovveride
public void onSurfaceCreated(GL10 gl, EGLConfig config){
...
...
  glClearColor(1.0f, 1f, 1f, 1.0f);
  setLookAtM(mViewMatrix, 0, 0f,10f, 10f, 0f, 0f, 0f, 0f, 1f, 0f);
  mFloorGrid = new Grid();
...
...
}

@Override
public void onDrawFrame(GL10 gl) {
...
  mFloorGrid.draw(mViewMatrix, mProjectionMatrix);
...
}
```
* Now after compiling and running it looks something like this:

[[Images/MotionTacking2.0/ViewSetup.png]]

* Next step is to define the object which represents the Tango Device and update its position using the motion tracking data. Lets create a new class called CameraFrustrum in the renderables package and define the its vertex buffer and Opengl context like we did for the Grid.

package com.projecttango.jmotiontrackingsample.Renderables;

```Java
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.FloatBuffer;

import com.projecttango.jmotiontrackingsample.MTGLRenderer;

import android.opengl.GLES20;
import android.opengl.Matrix;

public class CameraFrustrum {
	
	private float[] mTranslation = new float[3];

	private FloatBuffer mVertexBuffer, mColorBuffer;
	private final String vertexShaderCode =
			"uniform mat4 uMVPMatrix;"
			+ "attribute vec4 vPosition;"
			+ "attribute vec4 aColor;"
			+ "varying vec4 vColor;"
			+ "void main() {"+
			"  vColor=aColor;" 
			+ "gl_Position = uMVPMatrix * vPosition;"
			+ "}";

	private final String fragmentShaderCode = 
			"precision mediump float;"
			+ "varying vec4 vColor;" 
			+ "void main() {"
			+ "gl_FragColor = vColor;" + 
			"}";

	private float vertices[] = { 1.5f, 0, 0, 0, 0, 0,

	0, 1.5f, 0, 0, 0, 0,

	0, 0, 1.5f, 0, 0, 0 };

	private float colors[] = { 1.0f, 0.0f, 0.0f, 1.0f,
			1.0f, 0.0f, 0.0f, 1.0f,
			
			0.0f, 1.0f, 0.0f, 1.0f,
			0.0f, 1.0f, 0.0f, 1.0f,
			
			0.0f, 0.0f, 1.0f, 1.0f,
			0.0f, 0.0f, 1.0f, 1.0f, };

	private float[] modelMatrix = new float[16];
	private float[] mvMatrix = new float[16];
	private float[] mvpMatrix = new float[16];

	private final int mProgram;
	private int mPosHandle, mColorHandle;
	static final int COORDS_PER_VERTEX = 3;
	private int mMVPMatrixHandle;

	public CameraFrustrum() {
		Matrix.setIdentityM(modelMatrix, 0);

		ByteBuffer byteBuf = ByteBuffer.allocateDirect(vertices.length * 4);
		byteBuf.order(ByteOrder.nativeOrder());
		mVertexBuffer = byteBuf.asFloatBuffer();
		mVertexBuffer.put(vertices);
		mVertexBuffer.position(0);

		ByteBuffer cByteBuff = ByteBuffer.allocateDirect(colors.length * 4);
		cByteBuff.order(ByteOrder.nativeOrder());
		mColorBuffer = cByteBuff.asFloatBuffer();
		mColorBuffer.put(colors);
		mColorBuffer.position(0);

		int vertexShader = MTGLRenderer.loadShader(GLES20.GL_VERTEX_SHADER,
				vertexShaderCode);
		int fragShader = MTGLRenderer.loadShader(GLES20.GL_FRAGMENT_SHADER,
				fragmentShaderCode);
		mProgram = GLES20.glCreateProgram();
		GLES20.glAttachShader(mProgram, vertexShader);
		GLES20.glAttachShader(mProgram, fragShader);
		GLES20.glLinkProgram(mProgram);
	}
}
```



