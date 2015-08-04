Welcome to the madri-gles wiki!

(Beta version!)

This project is about PC emulation of Android's OpenGL-ES API, i.e., able to run [android.opengl.* API](http://developer.android.com/reference/android/opengl/package-summary.html) right in your PC environment.

That means you can run and debug your OpenGL-ES Android application directly in your Eclipse IDE, without VMBox, Genymotion or other full OS emulator !

This project requires a GPU SDK emulator like Adreno, PowerVR, Mali or Google's ANGLE. These SDKs comes with required **libEGL.dll, libGLESv2.dll*** for GL-ES 2.0 & 3.0, and, sometimes, also native lib for OpenGL-ES 1.x **libGLES_CM.dll**.

* Imagination PowerVR SDK  [Link](http://community.imgtec.com/developers/powervr/graphics-sdk/)
* Qualcomms Adreno SDK [Link](https://developer.qualcomm.com/software/adreno-gpu-sdk/tools)
* ARM Mali SDK [Link](http://malideveloper.arm.com/resources/sdks/mali-opengl-es-sdk-for-android/)
* Google ANGLE [Link](https://github.com/google/angle)



Sample of Lesson 01 from book "Learn Opengl ES" [book ](http://www.learnopengles.com/android-lesson-one-getting-started/)
![Example from book "Learn OpenGL-ES"  running on Windows 7](https://github.com/AlessandroBorges/madri-gles/blob/master/Emulator.jpg?raw=true)

The heart of this emulator is [GLSurfaceView class](http://developer.android.com/reference/android/opengl/GLSurfaceView.html), ported to JAVA SE environment  alongside some dependent classes. As you may already know, this class  has it's own thread to run OpenGL-ES, as well the skeleton to run basic GLES applications.
The Bitmap class is already ported, but still is a beta development. 

The following classes are already ported and fully operational:

*  [android.opengl.GLSurfaceView](http://developer.android.com/reference/android/opengl/GLSurfaceView.html)
*  [android.opengl.EGL14](http://developer.android.com/reference/android/opengl/EGL14.html)
*  [android.opengl.GLES10](http://developer.android.com/reference/android/opengl/GLES10.html)
*  [android.opengl.GLES11](http://developer.android.com/reference/android/opengl/GLES11.html)
*  [android.opengl.GLES20](http://developer.android.com/reference/android/opengl/GLES20.html)
*  [android.opengl.GLES30](http://developer.android.com/reference/android/opengl/GLES30.html)

Other classes already ported are the classes from [JSR 239 API](http://docs.oracle.com/javame/config/cldc/opt-pkgs/api/jb/jsr239/) 

* [javax.microedition.khronos.egl.EGL10](http://developer.android.com/reference/javax/microedition/khronos/egl/EGL10.html)
* [javax.microedition.khronos.opengles.GL10](http://developer.android.com/reference/javax/microedition/khronos/opengles/GL10.html)
* [javax.microedition.khronos.opengles.GL10Ext](http://developer.android.com/reference/javax/microedition/khronos/opengles/GL10Ext.html)
* [javax.microedition.khronos.opengles.GL11](http://developer.android.com/reference/javax/microedition/khronos/opengles/GL11.html)

Notes:
* This is a very early development. Binary distribution are planned but not ready to go, yet.
* Some native GLES libs, also know as "SDK", like Google Angle, will be distributed in binary libs, but there are some pending licensing issues to distribute the other non-open sources SDK. But you can download and make then available for your application.

For general view of Android's OpenGL API, see [Android OpenGL-ES Guide](http://developer.android.com/guide/topics/graphics/opengl.html)
