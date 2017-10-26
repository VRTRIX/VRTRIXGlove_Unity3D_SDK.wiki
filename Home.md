# Getting Started with Unity Modules
This VRTRIX Glove Unity3D Plugin includes assets that you can use to develop applications in Unity on your Windows PC while using our VRTRIX Data Glove. These assets include hand prefabs, scripts and some simple examples to help you quickly get the hand on development in both 3D & VR environment. This wiki documented in detail from the installation of hardware driver to the usage of each API member functions.

## Installing VRTRIX Data Glove
The hardware driver is included [here][hardware driver]. Unzip the file and install the exe file step by step, then you will find out two virtual COM ports show up in the Device Manager -> Ports(COM & LPT) if you plug in our two USB dongles.

To set up the software development environment, just simply download & install SteamVR.

After these two steps, please press the power button on your data glove and hold for ~2 seconds, the LED will flash blue quickly and then remain solid blue which indicate that your data glove is powered on. 

You should also pair the HTC Vive Trackers for your both hands with your VR headset through SteamVR before starting VR application development.

## Adding VRTRIX Data Glove to Unity Projects
- Open an existing project or start a new one in the Unity Editor.
- Import VRTRIX Glove Unity3D Plugin Unity package into the project.

[hardware driver]: https://github.com/VRTRIX/VRTRIXGlove_Unity3D_SDK/tree/master/drivers "hardware driver"