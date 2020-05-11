Everything is based on the official OBS instructions at:
https://github.com/obsproject/obs-studio/wiki/Install-Instructions#windows-build-directions

## Check the basics
- 7-zip: https://www.7-zip.org/
- Git for Windows: https://gitforwindows.org/
- CMake: https://cmake.org/download/

## Grab Visual Studio 2017 
- Community Edition is free. You will need an account; all is free.
- https://my.visualstudio.com/Downloads?q=visual%20studio%202017&wt.mc_id=o~msft~vscom~older-downloads
- Make sure you select Visual C++ and Windows 10 SDK during install.

## Get the latest Windows 10 SDK
- Download here: https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk/

## Download prebuilt dependencies provided by OBS folks
- https://obsproject.com/downloads/dependencies2017.zip
- I unpacked mine to `c:\obs-deps`

## Get Qt 5.10.1 provided by OBS folks
- https://cdn-fastly.obsproject.com/downloads/Qt_5.10.1.7z
- I unpacked mine to `C:\Qt\5.10.1`

## Configure system environment variables
- `DepsPath`: mine is `c:\obs-deps\win64`
- `QTDIR`: mine is `C:\Qt\5.10.1\msvc2017_64`
- `Qt5Widgets_DIR`: mine is `C:\Qt\5.10.1\msvc2017_64\lib\cmake\Qt5Widgets`
- `Qt5Svg_DIR`: mine is `C:\Qt\5.10.1\msvc2017_64\lib\cmake\Qt5Svg`
- `QT_QPA_PLATFORM_PLUGIN_PATH`: mine is `C:\Qt\5.10.1\msvc2017_64\plugins\platforms`

## Extend `PATH` variable to include depency binaries path
- Mine is at `C:\obs-deps\win64\bin`

## Follow through with the clone and build of our fork
- I recommend setting up SSH keys; you probably know how
- `git clone --recursive --branch atomic-effects github.com:HoneyHazard/obs-studio-atomic-effects.git`
- Use CMake or CMake-enabled IDE to configure and generate a build strucutre. 
- If I've listed all the steps correctly, and you followed them all correctly, you shouldn't need any additional CMake tweakery
- After building (I recommend debug), you will be able to run OBS from the binaries directory. Mine is at `C:\Users\admin\Documents\builds\obs-studio-atomic-effects-Desktop_x86_windows_msvc2017_pe_64bit-Debug\rundir\Debug\bin\64bit`