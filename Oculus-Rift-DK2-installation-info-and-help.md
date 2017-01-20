## THIS IS ONLY IF YOU WANT TO USE AN OCULUS DK2
- like ~70% of Windows laptops can use this (it's impossible to predict which ones)
- ~100% of OSX laptops can use this
- this info is a year old, it may or may not work anymore

***

# VR INSTALLATION FOR WINDOWS
- if you have a Geforce GPU, install latest nvidia GPU drivers https://developer.nvidia.com/gameworks-vr-driver-support (or latest AMD drivers if you have a Radeon GPU)
- restart computer
- install Oculus Runtime 0.8 (uninstall and reinstall if you already installed it before) https://developer.oculus.com/downloads/pc/0.8.0.0-beta/Oculus_Runtime_for_Windows/
- restart computer
- proceed to "VR TEST PROCESS" section below to make sure it's working

# VR INSTALLATION FOR MAC OSX
- download and install Oculus Runtime 0.5 for Mac https://developer.oculus.com/downloads/pc/0.5.0.1-beta/Oculus_Runtime_for_OS_X/
- proceed to "VR TEST PROCESS" section below to make sure your computer detects the oculus at all (the HMD will seem to be "broken" in one eye or something)
- go to OSX System Preferences > Display, check "Mirror Display", click "Gather Windows"
- in the "Rift DK2" window, set it to rotate 90 degrees
- do "VR TEST PROCESS" again to verify the VR display is correct

# VR TEST PROCESS
- plug in the DK2 USB and HDMI (you don't need the camera yet)
- open Oculus Configuration Utility, make sure it detects the DK2
- if it detects DK2, create a user profile (press "+" at bottom of the window)
- when you have a user profile, you can now try "Demo Scene"

***

## WINDOWS TROUBLESHOOTING
- if you have any "DisplayLink" drivers installed, uninstall them
- if you have any Nvidia 3D / surround settings enabled, disable it

# WINDOWS, NUCLEAR OPTION: use old runtime and old Unity version from 2014 (it won't be pretty, but it will work)
- uninstall any previous Oculus runtime
- install Oculus runtime 0.4.4 https://developer.oculus.com/downloads/pc/0.4.4-beta/Oculus_Runtime_for_Windows/
- in a separate folder from your Unity 5 installation, install Unity 4.x http://unity3d.com/get-unity/download/archive
- download the Oculus 0.4.4 Unity integration https://dl.dropboxusercontent.com/u/19887116/ovr_0.4.4_unity.zip, then unzip the .unitypackage
- open Unity 4.x, make a new project, then import the .unitypackage (Import > Custom Package)
- in Oculus Config Utility, make sure you use it in DESKTOP EXTENDED MODE and *NOT* "DIRECT MODE"
- you need to tell Windows to rotate the Rift DK2 display 90 degrees flipped
- in Unity, you need to undock the Game tab and maximize it in your Rift DK2 desktop area
- this really isn't a convenient workflow

# MAC OSX TROUBLESHOOTING: 

### "Health and Safety warning does not disappear when playing in Unity" >> how to disable the warning

1) in MAC OSX terminal, type:
launchctl setenv Oculus_LibOVR_HSWToggleEnabled 1

2) then in Oculus Config Util, click "Advanced" button
and disable the Health Safety Warning checkbox