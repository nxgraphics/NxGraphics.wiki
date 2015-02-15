**COMPILATION ON WINDOWS ( Targeting Windows or Android )**  
You will need 
- CMake (http://www.cmake.org). 
- Microsoft Visual Studio 2012

1. download latest NxGraphics source dependencies package : [here](https://github.com/nxgraphics/NxGraphics/releases)
2. unpack NxGraphicsDeps
3. download and copy Ogre3D source (1.9) to NxGraphicsDeps/src/Ogre  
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


Android:
- download Ogre3D dependencies : [here](http://sourceforge.net/projects/ogre/files/ogre-dependencies-android/1.9/AndroidDependencies_27_08_2013.zip/download) 
