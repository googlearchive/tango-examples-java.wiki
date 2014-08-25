# Prerequisites :
* Android development environment setup on your machine. We recommend using eclipse.
* Experience with android apps before and know how OpenGL ES 2.0 works in general. If you have no experience with Android or OpenGL, you can get started [here](http://developer.android.com/training/basics/firstapp/index.html).
* Project Tango Tablet with the system image later than 140818A. Please note android emulator cannot be used for Project Tango API.
* Familiarity with [Project Tango Concepts](https://devsite.googleplex.com/project-tango/overview/concepts) especially Motion Tracking.
* tango_native_service_client_helperlib.jar (to be placed in libs folder of Project).

# Things to do before starting:
* The sample project is hosted [here](https://github.com/ProjectTango/JavaAPI-Examples/tree/MotionTracking_Example_2.0API). Clone the repository from git. Not sure how to clone a git project? [Look here](http://git-scm.com/docs/git-clone).
* Once you clone the repository you'll see two projects in there, JMotionTrackingSample_Start and JMotionTrackingSample_Completed. 

* Make sure to compile and run both the Projects on your Project Tango Device. JMotionTrackingSample_Start basically renders a static OpenGL scene with a grid and a camera frustum which doesn't do anything.  

* JMotionTrackingSample_Completed project uses Motion Tracking Data from Tango API and apply it to the camera frustum as result of which camera frustum in OpenGL scene corresponds to the Project Tablet Movement in the real world.

* This tutorial exactly shows you how to use the Tango API and use the motion tracking data we get and feed it to the OpenGL scene to make the camera frustum correspond to the Project Tango Device movement.

