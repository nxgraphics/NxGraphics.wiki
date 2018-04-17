**COMPILATION ON WINDOWS ( Targeting Windows or Android )**  
You will need 
- CMake (http://www.cmake.org). 
- Microsoft Visual Studio 2012

1. download latest NxGraphics source dependencies package : [here](https://github.com/nxgraphics/NxGraphics/releases)
2. unpack NxGraphicsDeps
3. download Ogre3D source (1.9) from [here](https://bitbucket.org/sinbad/ogre/downloads/?tab=tags) and copy to NxGraphicsDeps/src/Ogre  
( overwrite the existing CmakeLists.txt )  
the path should look like NxGraphicsDeps/src/Ogre/OgreMain   

Windows:
- download Ogre3D dependencies : [here](https://bitbucket.org/cabalistic/ogredeps/downloads)  
- decompress the file, and open folder with cmake gui, click "configure"
- if you are missing dinput8.lib, you should download the windows kit.
- if you are missing d3d9.lib you are missing the Microsoft DirectX SDK (June 2010).
- click generate, then open OGREDEPS.sln in Visual Studio, choose "Release", then build.
- once compilation succeeded, right click "install" project then build, this will copy required files.
- copy ogredeps folder to NxGraphicsDeps/src/Ogre/
- open NxGraphicsDeps folder with cmake gui, click "configure".
- in cmake gui, goto the attribute OGRE_DEPENDENCIES_DIR, and copy the path to your ogredeps folder.
- re click "configure"
- tick CURL_STATICLIB   
- untick  
BUILD_CURL_EXE
BUILD_CURL_TESTS
Ogre_BUILD_SAMPLES
Ogre_BUILD_RENDERSYSTEM_D3D11
Ogre_BUILD_TOOLS
Ogre_INSTALL_DOCS
Ogre_INSTALL_PDB
Ogre_INSTALL_SAMPLES
Ogre_INSTALL_TOOLS
- re click "configure"   
- click "generate", open NxGraphicsEngineDeps.sln solution in Visual studio, and build in release mode
- once compilation succeeded,   
right click "install" project then build, this will copy required files to "nxdeps" folder.

**Compile NxGraphics**
- Clone NxGraphics sources to a folder.  
- copy "nxdeps" folder to the root folder.
- open NxGraphics folder with cmake gui, click "configure" and "generate"
- open NxGraphicsEngine.sln in Visual studio, compile in Release mode.


Android:
Prerequisites:
- unpack android 10b ndk 32bits in a location - [download here](http://dl.google.com/android/ndk/android-ndk32-r10b-windows-x86.zip) 
- add ANDROID_NDK environnement variable that points to this location
- download Ogre3D dependencies : [here](http://sourceforge.net/projects/ogre/files/ogre-dependencies-android/1.9/AndroidDependencies_27_08_2013.zip/download) 
- download ogre branch 1.9 latest sources
