Welcome to the madri-gles wiki!

This is about PC emulation for Android's OpenGL-ES API, i.e., the android.opengl API [android.opengl.*](http://developer.android.com/reference/android/opengl/package-summary.html) in a PC environment.

That means you can run and in depth debug your running OpenGL-ES Android application your Eclipse IDE, without VMBox, Genymotion or other full OS emulator !

Sample of Lesson 01 from book "Learn Opengl ES" [book ](http://www.learnopengles.com/android-lesson-one-getting-started/)
![Example from book "Learn OpenGL-ES"  running on Windows 7](https://github.com/AlessandroBorges/madri-gles/blob/master/Emulator.jpg?raw=true)

The heart of this emulator is [GLSurfaceView class](http://developer.android.com/reference/android/opengl/GLSurfaceView.html), ported alongside some dependent classes. As you may already know, this class  has it's own thread to run OpenGL-ES, as well the skeleton to run basic GLES applications.
 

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



See [Android OpenGL-ES Guide](http://developer.android.com/guide/topics/graphics/opengl.html)
