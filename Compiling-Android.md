**COMPILATION ON ANDROID ( Windows targeting ANDROID )**  
You will need 
- CMake (http://www.cmake.org). specific version 3.0.2 ( [here](https://cmake.org/files/v3.0/cmake-3.0.2-win32-x86.zip) )
- Microsoft Visual Studio 2012 or superior - with nmake available
- Android ndk version - specific version 10b ndk 32bits ( [here](http://dl.google.com/android/ndk/android-ndk32-r10b-windows-x86.zip) )  
- Ogre sources - specific version 1.9 ( [here](https://bitbucket.org/sinbad/ogre/get/v1-9-0.zip) )  
- Ogre android dependencies - specific version ( [here](http://sourceforge.net/projects/ogre/files/ogre-dependencies-android/1.9/AndroidDependencies_27_08_2013.zip/download) )

**Notes:**  
**CMAKE**: add cmake 'bin' folder to your 'PATH' environment variable.  
**NDK**: add a environment variable: ANDROID_NDK with the path of your ndk installation  
**NDK**: add the path of your NDK install to environment variable 'PATH'   

**BUILD DEPENDENCIES**  
1. download latest NxGraphics source **dependencies** package NxGraphicsDeps_17_01_2016.zip : [here](https://github.com/nxgraphics/NxGraphics/releases)
2. unpack NxGraphicsDeps
3. copy and overwrite Ogre source to NxGraphicsDeps/src/Ogre  ( overwrite the existing CmakeLists.txt )  
the path should look like NxGraphicsDeps/src/Ogre/OgreMain  
4. copy Ogre android dependencies folder to Ogre folder ( ex: NxGraphicsDeps/src/Ogre/AndroidDependencies )
5. in NxGraphicsDeps/src/Ogre/Cmakelists.txt, comment out samples AND AndroidJNI :

`# Setup samples`  
`#add_subdirectory(Samples)`  

`#Add android JNI binding`  
`#if(ANDROID)`  
`#include(toolchain/AndroidJNI)`  
`#endif()`  

6. open a **developer command prompt for visual studio** in administrator mode ( for the **nmake** command )  

`>> cd NxGraphicsDeps`  
`>> cmake -G"NMake Makefiles" -DCMAKE_TOOLCHAIN_FILE=cmake\android.toolchain.cmake -DOGRE_DEPENDENCIES_DIR=src/Ogre/AndroidDependencies -DANDROID_ABI=armeabi-v7a -DANDROID_NATIVE_API_LEVEL=18`  
`>> repeat the last command again`  
`>> nmake`  
`>> nmake install`  

then **nxdeps** folder will contain all the required headers and libs.   
**NOTES:**    
copy file: libs/armeabi-v7a/libmysqlclient.a to folder nxdeps/lib

**BUILD NXGRAPHICS**   
1. Clone NxGraphics sources to a folder.
2. copy "nxdeps" folder to the root folder.   ( NxGraphics/nxdeps )
3. build nxgraphics:   

`>> cmake -G"NMake Makefiles" -DCMAKE_TOOLCHAIN_FILE=cmake\android.toolchain.cmake -DANDROID_ABI=armeabi-v7a -DANDROID_NATIVE_API_LEVEL=18`   
`>>nmake`  

**CONFIGURE THE SDK**  
copy 'NxGraphics/Lib' to 'NxGraphics/NxGraphicsSdk/Lib'  
copy 'NxGraphics/nxdeps' to 'NxGraphics/NxGraphicsSdk/nxdeps'  
copy folders NxDevice, NxMocap, NxGraphics, NxVideo, NxNetwork, NxSound  TO NxGraphicsSdk and then delete all '.cpp' files inside   

**BUILD THE SAMPLE**   
3. `cd NxGraphics/NxGraphicsSdk/NxSamples`, then `cd your sample` then `ndk-build`   
nb: if you are missing libFreeImage etc you should copy them from 'nxdeps/lib/armeabi-v7a' to nxdeps/lib   
if you get an error: libzziplib.a missing, just rename nxdeps/lib/libzzip.a   to nxdeps/lib/libzziplib.a   

NB: originally the projects were made for Eclipse, but google drop out the support of ADT plugin, so now you should import them via android studio : "Import project ( ADT )".   
If you get an gradle error: update the version in the android studio copied folder:   
your folder \gradle\wrapper\gradle-wrapper.properties , change to 'gradle-4.1-all.zip'



