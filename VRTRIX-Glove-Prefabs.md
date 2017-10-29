# Getting Started with VRTRIX Glove Prefabs
This VRTRIX Glove Unity3D Plugin includes several prefabs that can be integrated to your project immediately. Following instructions will discuss six of them in detail including `Hand_3D`, `Hand_VR`, `TeleportArea`, `TeleportPoint`, `ThrowableBall/Cube`,`VRTRIXLongBow`.

## `Hand_3D`
This is the core prefab to integrate VRTRIX Data Glove in your 3D project. All functional modules are included in one CSharp script `VRTRIXGloveSimpleDataRead` under the root of this prefab. Simply drag this prefab to your project, then the full-hand rotation (3DOF) will be tracked in real time. The status of your data glove and some simple data logging will be also displayed on your screen. Start developing your 3D application by simply editing the script `VRTRIXGloveSimpleDataRead`!

## `Hand_VR`
This is another core prefab that allows you to integrate VRTRIX Data Glove in VR application. The main difference between `Hand_3D` and `Hand_VR` is that `Hand_VR` includes a VR Camera Prefab `[Camera_Rig]` that can will track the position of your wrist and head mounted display. `[Camera_Rig]` prefab is modified from SteamVR's original VR camera prefab, which will allow your application to recognize the correct order of left&right hand tracker. It also allow your VR application to integrate more interactive hardware from us, like sword&shield etc.