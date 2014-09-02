## Prerequisites:

In order to successfully follow this guide, you will need:

1. Eclipse configured with the latest version of the Android SDK and SDK Tools. The SDK is available from the Android SDK Manager or the latest version of the ADT.
1. Experience developing Android apps. If you have never made an Android app before, you can get started [here](http://developer.android.com/training/basics/firstapp/index.html).
1. Project Tango Tablet with the system version 140818A or later. **Note:** the Android emulator cannot be used for this project or any other project that uses the Project Tango API.

## Download the Sample Code:
The sample project is hosted on GitHub.  To download the code you will need for this guide, run the following command on your machine to clone the repository with git:

	git clone https://github.com/googlesamples/tango-examples-java
	
You should now have a directory called `JavaAPI-Examples` on your machine.  Within this directory you should see a subdirectory called `QuickstartJava`, which contains the code for this guide.

## Run the Sample Code:
To import the project into Eclipse, select **File > Import > Existing Android Code Into Workspace** and select the `QuickstartJava` folder that you downloaded earlier.

Now follow these steps to run the application on your device:

1. Connect your Project Tango tablet to your computer over USB.  Make sure that you have enabled USB debugging on your device.  You can confirm the connection by running `adb devices` to see the list of connected Android devices.
1. In Eclipse, right-click on the `QuickstartJava` project and select **Run As > Android Application**.  When prompted, select your Project Tango Tablet as the target device and click **Run**.

## Inspect Tango Pose Data:
With the app running on your device, you should see a stream of position and rotation data coming from your device on the screen and in the Logcat.  You can either view the Logcat in Eclipse by selecting **Window > Show View > Logcat** or by running `adb logcat` from the command prompt.  Please visit [this page](http://developer.android.com/tools/help/adb.html) if you need more information about `adb`.

## Next Steps
Now that you have learned how to set up your environment for development with the Tango APIs, proceed to the following links to learn how to use specific features of Project Tango in your app:

* [Getting Started with Motion Tracking in Java](https://github.com/googlesamples/tango-examples-java/wiki/Getting-Started-with-Motion-Tracking-in-Java)
* [Point Cloud Sample App](https://github.com/googlesamples/tango-examples-java/tree/master/PointCloudJava)