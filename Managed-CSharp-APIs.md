# Managed CSharp APIs
Here is a list of all documented namespaces with brief descriptions:

- namespace [VRTRIX](#vrtrix)
  - class  [VRTRIXDataWrapper](#vrtrixdatawrapper)
  - class  [VRTRIXGloveVRInteraction](#vrtrixglovevrinteraction)
  - class  [VRTRIXGlovePlayer](#vrtrixgloveplayer)
  - class  [VRTRIXGloveGrab](#vrtrixglovegrab)
  - class  [VRTRIXGloveThrowable](#vrtrixglovethrowable)
  - class  [VRTRIXInteractable](#vrtrixinteractable)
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

```csharp
void MarshalUnmananagedArray2Struct<VRTRIX_Quat>(IntPtr unmanagedArray, int length, out VRTRIX_Quat[] mangagedArray)
```
Marshal an unmanaged array read from low-level APIs to a customized struct `VRTRIX_Quat`

**Parameters**

-   `unmanagedArray`: The unmanaged array from unmanaged C++ API.

-   `length`: The length of the unmanaged & managed array.

-   `mangagedArray`: The output managed array contains several `VRTRIX_Quat`.

```csharp
void receivedData(HANDTYPE type)
```
Receive data from unmanaged C++ API through delegate method with corresponding hand type.

**Parameters**

-   `type`: HANDTYPE enum indicate left/right hand attribute.

```csharp
Quaternion GetReceivedRotation(VRTRIXBones bone)
```
Get received rotation data according to index of hand bones.

**Parameters**

-   `bone`: Index of hand bones.

**Return**

-   Rotation in Quaternion implementation of corresponding hand bones.

```csharp
float GetReceivedGestureAngle (VRTRIXBones bone)
```
Get received gesture angle to recognize gestures according to index of hand bones.

**Parameters**

-   `bone`: Index of hand bones.

**Return**

-   The angle between the back of hand and corresponding finger bones.

```csharp
int GetReceivedDataRate()
```
Get received data rate per second.

**Return**

-   Number of data packets received successfully by Unity3D engine.

```csharp
bool DataValidStatus (VRTRIXBones bone)
```
Get received data valid status according to index of hand bones. Data may be tagged as invalid if strong magnetic distortion is detected or the data wireless transmission is corrupted.

**Parameters**

-   `bone`: Index of hand bones.

**Return**

-   Data valid status according to index of hand bones.

```csharp
VRTRIXGloveStatus GetReceivedStatus()
```
Get received glove status, including `CLOSED`, `NORMAL`,`PAUSED`,`MAGANOMALY`.

**Return**

-   Current glove status.

```csharp
bool sendData(string s)
```
Send certain string to hardware through Serial Ports.

**Parameters**

-   `s`: Certain string to be sent through serial ports.

**Return**

-   `true` if the transmission is successful.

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

```csharp
void alignmentCheck(HANDTYPE type)
```
Align all fingers orientation to the back of hand. Note that it is a software-orientation reset, and it won't affect the hardware.

**Parameters**

-   `type`: HANDTYPE enum indicate left/right hand attribute.

## VRTRIXGloveVRInteraction

## VRTRIXGlovePlayer

## VRTRIXGloveGrab

## VRTRIXGloveThrowable

## VRTRIXInteractable

## VRTRIXVelocityEstimator

## VRTRIXGloveTeleport

## VRTRIXGloveButtons

## VRTRIXGloveGestureRecognition

## VRTRIXUtilities

## enums