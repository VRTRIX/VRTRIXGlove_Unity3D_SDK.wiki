# Managed CSharp APIs
Here is a list of all documented namespaces with brief descriptions:

- namespace [VRTRIX](#vrtrix)
  - class  [VRTRIXDataWrapper](#vrtrixdatawrapper)
  - class  [VRTRIXGloveVRInteraction](#vrtrixglovevrinteraction)
  - class  [VRTRIXGloveGrab](#vrtrixglovegrab)
  - class  [VRTRIXGloveHoverEvents](#vrtrixglovehoverevents)
  - class  [VRTRIXVelocityEstimator](#vrtrixvelocityestimator)
  - class  [VRTRIXGloveTeleport](#vrtrixgloveteleport)
  - class  [VRTRIXGloveButtons](#vrtrixglovebuttons)
  - class  [VRTRIXGloveGestureRecognition](#vrtrixglovegesturerecognition)
  - class  [VRTRIXUtilities](#vrtrixutilities)
  - [enums](#enums)

# VRTRIX

## VRTRIXDataWrapper
```csharp
bool Init(HANDTYPE type)
```
Initialize a hand object with corresponding hand type.

**Parameters**

-   `type`: HANDTYPE enum indicate left/right hand attribute.

**Return**

-   `true` if corresponded hand is initialized successfully.
## 
```csharp
void MarshalUnmananagedArray2Struct<VRTRIX_Quat>(IntPtr unmanagedArray, int length, out VRTRIX_Quat[] mangagedArray)
```
Marshal an unmanaged array read from low-level APIs to a customized struct `VRTRIX_Quat`

**Parameters**

-   `unmanagedArray`: The unmanaged array from unmanaged C++ API.
-   `length`: The length of the unmanaged & managed array.
-   `mangagedArray`: The output managed array contains several `VRTRIX_Quat`.
## 
```csharp
void receivedData(HANDTYPE type)
```
Receive data from unmanaged C++ API through delegate method with corresponding hand type.

**Parameters**

-   `type`: HANDTYPE enum indicate left/right hand attribute.
## 
```csharp
Quaternion GetReceivedRotation(VRTRIXBones bone)
```
Get received rotation data according to index of hand bones.

**Parameters**

-   `bone`: Index of hand bones.

**Return**

-   Rotation in Quaternion implementation of corresponding hand bones.
## 
```csharp
float GetReceivedGestureAngle (VRTRIXBones bone)
```
Get received gesture angle to recognize gestures according to index of hand bones.

**Parameters**

-   `bone`: Index of hand bones.

**Return**

-   The angle between the back of hand and corresponding finger bones.
## 
```csharp
int GetReceivedDataRate()
```
Get received data rate per second.

**Return**

-   Number of data packets received successfully by Unity3D engine.
## 
```csharp
bool DataValidStatus (VRTRIXBones bone)
```
Get received data valid status according to index of hand bones. Data may be tagged as invalid if strong magnetic distortion is detected or the data wireless transmission is corrupted.

**Parameters**

-   `bone`: Index of hand bones.

**Return**

-   Data valid status according to index of hand bones.
## 
```csharp
VRTRIXGloveStatus GetReceivedStatus()
```
Get received glove status, including `CLOSED`, `NORMAL`,`PAUSED`,`MAGANOMALY`.

**Return**

-   Current glove status.
## 
```csharp
bool sendData(string s)
```
Send certain string to hardware through Serial Ports.

**Parameters**

-   `s`: Certain string to be sent through serial ports.

**Return**

-   `true` if the transmission is successful.
## 
```csharp
bool calibration()
```
Save the background-calibration-parameters to hardware's flash, used only when doing the open-box calibration.

**Return**

-   `true` if the calibration parameters are saved to hardware successfully.

```csharp
bool vibrate()
```
Send the haptic feedback signal to hardware.

**Return**

-   `true` if haptic feedback signal is sent successfully.
## 
```csharp
void alignmentCheck(HANDTYPE type)
```
Align all fingers orientation to the back of hand. Note that it is a software-orientation reset, and it won't affect the hardware.

**Parameters**

-   `type`: HANDTYPE enum indicate left/right hand attribute.

## VRTRIXGloveVRInteraction
```csharp
void SetRotation(VRTRIXBones bone, Quaternion rotation, bool valid, HANDTYPE type)
```
Apply quaternion data received from wrapper class to bone's rotation.

**Parameters**
-   `bone`: Index of hand bones.
-   `valid`: Data valid status according to index of hand bones.
-   `type`: HANDTYPE enum indicate left/right hand attribute.
##
```csharp
void SetPosition(VRTRIXBones bone, Vector3 pos, Quaternion rot, Vector3 offset)
```
Apply position data received to bone's location.

**Parameters**
-   `bone`: Index of hand bones.
-   `pos`: 3D position received from the wrist tracker.
-   `rot`: Current rotation of bone with corresponding index.
-   `offset`: Wrist position refine coefficient, used to calibrate the offset between the position of tracker & wrist.
##
```csharp
Quaternion GetOffset(GameObject tracker, VRTRIXDataWrapper glove, HANDTYPE type)
```
Get the yaw offset between magnetic North and lighthouse tracking orientation reference. 

**Parameters**
-   `tracker`: Tracker object with corresponding hand type.
-   `glove`: Glove data streaming object.
-   `type`: HANDTYPE enum indicate left/right hand attribute.

**Return**
-   Yaw offset in quaternion implementation
##
```csharp
VRTRIXGloveGesture GetGesture (HANDTYPE type)
```
Get real time gesture type of corresponding hand.

**Parameters**
-   `type`: HANDTYPE enum indicate left/right hand attribute.

**Return**
-   VRTRIXGloveGesture enum indicate the gesture type of hand.
##
```csharp
GameObject CheckDeviceModelName(HANDTYPE type = HANDTYPE.NONE, InteractiveDevice device = InteractiveDevice.NONE)
```
Get the right gameobject in the tracked objects list that correspond to certain device index.
**Parameters**
-   `type` (Optional): HANDTYPE enum indicate left/right hand attribute.
-   `device` (Optional): InteractiveDevice enum indicate which kind of VRTRIX hardware it belongs

**Return**
-   The gameobject in the tracked objects list that correspond to certain device index.

## VRTRIXGloveGrab
```csharp
void AttachObject(GameObject objectToAttach, AttachmentFlags flags = defaultAttachmentFlags, string attachmentPoint = "")
```
Attach a GameObject to this GameObject.

**Parameters**
-   `objectToAttach` : The GameObject to attach.
-   `flags` (Optional): The attach modes to use for attaching the object.
-   `attachmentPoint` (Optional): Name of the GameObject in the hierarchy of this Hand which should act as the attachment point for this GameObject.
##
```csharp
void DetachObject(GameObject objectToDetach, bool restoreOriginalParent = true)
```
Detach a GameObject from this GameObject.
**Parameters**
-   `objectToDetach` : The GameObject to detach from this Hand
-   `restoreOriginalParent` (Optional): Whether to restore original parent after detachment.
##
```csharp
Transform GetAttachmentTransform(string attachmentPoint = "")
```
Get the transform of object which should be attached when grabbing if the attachment point is not specified.

**Parameters**
-   `attachmentPoint` : Specified attachment point.

**Return**
-   The transform of object which should be attached.

##
```csharp
bool GetStandardInteractionButton()
```
Get the status of grab hand gesture.

**Return**
-  `true` if your hand is in grabbing gesture.

##
```csharp
bool GetPressButtonDown()
```
Get the status of touch hand gesture.

**Return**
-  `true` if your hand is in touch gesture.

##
```csharp
bool GetTeleportButton()()
```
Get the status of teleport hand gesture.

**Return**
-  `true` if your hand is in teleport gesture.

## VRTRIXGloveHoverEvents
```csharp
public UnityEvent onHandHoverBegin;
public UnityEvent onHandHoverEnd;
public UnityEvent onAttachedToHand;
public UnityEvent onDetachedFromHand;
```
Handler when hand hover begin, hover end, attached object to hand and detached from hand.

## VRTRIXVelocityEstimator
```csharp
void BeginEstimatingVelocity()
```
Begin velocity estimation when throwing object.

##
```csharp
void FinishEstimatingVelocity()
```
Finish velocity estimation when throwing object.

##
```csharp
Vector3 GetVelocityEstimate()
```
Get estimated velocity.

**Return**

-  Estimated velocity in Vector3.

##
```csharp
Vector3 GetAngularVelocityEstimate()
```
Get estimated angular velocity.

**Return**

-  Estimated angular velocity in Vector3.

##
```csharp
Vector3 GetAccelerationEstimate()
```
Get estimated acceleration.

**Return**

-  Estimated acceleration in Vector3.

## VRTRIXGloveTeleport

## VRTRIXGloveButtons
```csharp
void ResetScene()
```
Reset the example scene, move all objects to original location.

##
```csharp
void Vibrate(VRTRIXGloveGrab hand)
```
Vibrate the corresponded hand which touched the button.

**Parameters**
-   `hand` : Specified hand object.

##
```csharp
void HideLogo()
```
Hide logo in demo scene.
##
```csharp
void ShowLogo()
```
Show logo in demo scene.
## VRTRIXGloveGestureRecognition
```csharp
VRTRIXGloveGesture GestureDetection(VRTRIXDataWrapper hand, HANDTYPE type)
```
Get current gesture of specified hand and hand type.

**Parameters**
-   `hand` : Specified hand object.
-   `type`: HANDTYPE enum indicate left/right hand attribute.

**Return**
-   Gesture enum, including `BUTTONCLICK`, `BUTTONOK`, `BUTTONGRAB`, `BUTTONTELEPORT` by default. 
## VRTRIXUtilities
```csharp
string GetBoneName(int id)
```
Get hand bone name according to its bone index.
**Parameters**
-   `id` : Bone Index.

**Return**
-   Hand bone name. 

##
```csharp
int GetBoneIndex(string name)
```
Get hand bone index according to its bone name.

**Parameters**
-   `name` : Bone name.

**Return**
-   Hand bone index. 

## enums
```csharp
enum VRTRIXGloveRunningMode
enum VRTRIXBones
enum VRTRIXGloveGesture
enum HANDTYPE
enum VRTRIXGloveStatus
enum InteractiveDevice
```
