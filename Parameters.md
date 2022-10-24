VRCFaceTracking controls Expression Parameters on an Avatar to drive facial expressions. All facial tracking expression parameters come in the following forms: *Float*, *Binary*, and *Bool*, with some exceptions for certain parameters. 

The different types that expression parameters can be in is elaborated under the **Parameter Types** section of this wiki page.

The following section contains every controllable parameter provided by VRCFaceTracking:

# Facial Tracking Parameters

## Eye Tracking Parameters

|Parameter Name (**Case Sensitive**)|Description|Eye|
|---------|-----------|---|
|<sup>3</sup>`EyesX`|Gaze Direction X|Combined|
|<sup>3</sup>`EyesY`|Gaze Direction Y|Combined|
|`LeftEyeLid`|Eyelid Open|Left|
|`RightEyeLid`|Eyelid Open|Right|
|`CombinedEyeLid`|Eyelid Open|Combined|
|`EyesWiden`|Eye Widen|Combined|
|`EyesDilation`|Pupil Dilation (0 is Constricted, 1 is Dilated)|Combined|
|`EyesPupilDiameter`|Pupil Diameter (0 cm to 1cm)|Combined|
|`EyesSqueeze`|Eyelid Squeeze|Combined|
|<sup>3</sup>`LeftEyeX`|Gaze Direction X|Left|
|<sup>1, 3</sup>`LeftEyeY`|Gaze Direction Y|Left|
|<sup>3</sup>`RightEyeX`|Gaze Direction X|Right|
|<sup>1, 3</sup>`RightEyeY`|Gaze Direction Y|Right|
|`LeftEyeWiden`|Eye Widen|Left|
|`RightEyeWiden`|Eye Widen|Right|
|`LeftEyeSqueeze`|Eyelid Squeeze|Left|
|`RightEyeSqueeze`|Eyelid Squeeze|Right|
|<sup>2</sup>`LeftEyeLidExpanded`|0.0 to 0.8 Eyelid Squeeze, Eyelid Open, 0.8 to 1.0 Eye Widen|Left|
|<sup>2</sup>`RightEyeLidExpanded`|0.0 to 0.8 Eyelid Squeeze, Eyelid Open, 0.8 to 1.0 Eye Widen|Right|
|<sup>2</sup>`CombinedEyeLidExpanded`|0.0 to 0.8 Eyelid Squeeze, Eyelid Open, 0.8 to 1.0 Eye Widen|Combined|
|<sup>2</sup>`LeftEyeLidExpandedSqueeze`|-1 to 0 Eyelid Squeeze, 0.0 to 0.8 Eyelid Open, 0.8 to 1.0 Eye Widen|Left|
|<sup>2</sup>`RightEyeLidExpandedSqueeze`|-1 to 0 Eyelid Squeeze, 0.0 to 0.8 Eyelid Open, 0.8 to 1.0 Eye Widen|Right|
|<sup>2</sup>`CombinedEyeLidExpandedSqueeze`|-1 to 0 Eyelid Squeeze, 0.0 to 0.8 Eyelid Open, 0.8 to 1.0 Eye Widen|Combined|

<sup>1</sup> Recommended to use `EyesY` over separated.

<sup>2</sup> Requires a unique setup to be used as a Binary Parameter.

<sup>3</sup> Only available as a Float Parameter.

## Lip Tracking Parameters

VRCFaceTracking provides the user with many lip tracking expression parameters.

_It is highly recommended to use the Combined Lip Parameters (seen below Lip Parameters) as much as possible to save space._

### Lip Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|---|---|---|
|`JawRight`|Jaw translation right|0.0 - 1.0|
|`JawLeft`|Jaw translation left|0.0 - 1.0|
|`JawForward`|Jaw translation jutting out|0.0 - 1.0|
|`JawOpen`|Jaw open|0.0 - 1.0|
|`MouthApeShape`|Jaw open, lips sealed closed|0.0 - 1.0|
|`MouthUpperRight`|Upper lip translate right, and not showing teeth|0.0 - 1.0|
|`MouthUpperLeft`|Upper lip translate left, and not showing teeth|0.0 - 1.0|
|`MouthLowerRight`|Lower lip translate right|0.0 - 1.0|
|`MouthLowerLeft`|Lower lip translate left|0.0 - 1.0|
|`MouthUpperOverturn`|Pushing top lip out|0.0 - 1.0|
|`MouthLowerOverturn`|Pouting out lower lip|0.0 - 1.0|
|`MouthPout`|Both lips pouting forward|0.0 - 1.0|
|`MouthSmileRight`|Smile right<sup>1</sup>|0.0 - 1.0|
|`MouthSmileLeft`|Smile left<sup>1</sup>|0.0 - 1.0|
|`MouthSadRight`|Sad Right<sup>1</sup>|0.0 - 1.0|
|`MouthSadLeft`|Sad Left<sup>1</sup>|0.0 - 1.0|
|`CheekPuffRight`|Cheek puffed out, right|0.0 - 1.0|
|`CheekPuffLeft`|Cheek puffed out, left|0.0 - 1.0|
|`CheekSuck`|Both cheeks sucked in|0.0 - 1.0|
|`MouthUpperUpRight`|Upper right lip drawn up to show teeth|0.0 - 1.0|
|`MouthUpperUpLeft`|Upper left lip drawn up to show teeth|0.0 - 1.0|
|`MouthLowerDownRight`|Bottom right lip drawn down to show teeth|0.0 - 1.0|
|`MouthLowerDownLeft`|Bottom left lip drawn down to show teeth|0.0 - 1.0|
|`MouthUpperInside`|Upper lip bitten by lower teeth|0.0 - 1.0|
|`MouthLowerInside`|Bottom lip bitten by upper teeth|0.0 - 1.0|
|`MouthLowerOverlay`|Upper lip out and over lower|0.0 - 1.0|
|`TongueLongStep1`|Seems to be an intermediate out|0.0 - 1.0|
|`TongueLongStep2`|Seems to be an intermediate out|0.0 - 1.0|
|`TongueDown`|Tongue tip angled down|0.0 - 1.0|
|`TongueUp`|Tongue tip angled up|0.0 - 1.0|
|`TongueRight`|Tongue tip angled right|0.0 - 1.0|
|`TongueLeft`|Tongue tip angled left|0.0 - 1.0|
|`TongueRoll`|Both sides of tongue brought up into "v"|0.0 - 1.0|
|`TongueUpLeftMorph`|Seems to deform upper left of tongue out of mouth|0.0 - 1.0|
|`TongueUpRightMorph`|Seems to deform upper right of tongue out of mouth|0.0 - 1.0|
|`TongueDownLeftMorph`|Seems to deform lower left of tongue out of mouth |0.0 - 1.0|
|`TongueDownRightMorph`|Seems to deform lower right of tongue out of mouth |0.0 - 1.0|

## Tracking Status Bools

The status of the tracking states of eye tracking and lip tracking from VRCFaceTracking.

|Parameter Name (**Case Sensitive**)|Description|Type|
|-------------------|---------------------------------------------|-----|
|`EyeTrackingActive`| Eye Tracking is Active (SRanipal Green Eyes)|`Bool`|
|`LipTrackingActive`| Lip Tracking is Active (SRanipal Green Mouth)|`Bool`|

## Combined Lip Parameters

Additionally, VRCFaceTracking provides computed parameters that combine some of the parameters, to save space:

### General Combined Lip Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`JawX`|Jaw translation fully left to fully right|-1.0 - 1.0|
|`MouthUpper`|MouthUpperLeft to MouthUpperRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLower`|MouthLowerLeft to MouthLowerRight, with 0 being neutral|-1.0 - 1.0|
|`MouthX`|MouthLeft (Upper/Lower) to MouthRight (Upper/Lower), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperInsideOverturn`|MouthUpperOverturn to MouthUpperInside, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerInsideOverturn`|MouthLowerOverturn to MouthLowerInside, with 0 being neutral|-1.0 - 1.0|
|`SmileSadRight`|MouthSadRight to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileSadLeft`|MouthSadLeft to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileSad`|MouthSad (Left/Right) to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`TongueY`|TongueDown to TongueUp, with 0 being neutral|-1.0 - 1.0|
|`TongueX`|TongueLeft to TongueRight, with 0 being neutral|-1.0 - 1.0|
|`TongueSteps`|TongueLongStep1 to TongueLongStep2, with -1 being tongue fully in to 1 being fully out|-1.0 - 1.0|
|`PuffSuckRight`|CheekSuck to CheekPuffRight, with 0 being neutral|-1.0 - 1.0|
|`PuffSuckLeft`|CheekSuck to CheekPuffLeft, with 0 being neutral|-1.0 - 1.0|
|`PuffSuck`|CheekSuck to CheekPuff (Left/Right), with 0 being neutral|-1.0 - 1.0|

### Jaw Open Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`JawOpenApe`|MouthApeShape to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenPuff`|CheekPuff (Left/Right) to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenPuffRight`|CheekPuffRight to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenPuffLeft`|CheekPuffLeft to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenSuck`|CheekSuck to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenForward`|JawForward to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenOverlay`|MouthLowerOverlay to JawOpen, with 0 being neutral|-1.0 - 1.0|

### Mouth Upper Up Right Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`MouthUpperUpRightUpperInside`|MouthUpperInside to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightPuffRight`|CheekPuffRight to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightApe`|MouthApeShape to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightPout`|MouthPout to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightOverlay`|MouthLowerOverlay Shape to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightSuck`|CheekSuck Shape to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|

### Mouth Upper Up Left Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`MouthUpperUpLeftUpperInside`|MouthUpperInside to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftPuffLeft`|CheekPuffLeft to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftApe`|MouthApeShape to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftPout`|MouthPout to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftOverlay`|MouthLowerOverlay Shape to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftSuck`|CheekSuck Shape to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|

### Mouth Upper Up Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`MouthUpperUpUpperInside`|MouthUpperInside to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpInside`|MouthInside (Upper/Lower) to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpPuff`|CheekPuff (Left/Right) to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpPuffLeft`|CheekPuffLeft to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpPuffRight`|CheekPuffRight to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpApe`|MouthApeShape to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpPout`|MouthPout to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpOverlay`|MouthLowerOverlay Shape to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpSuck`|CheekSuck Shape to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|

### Mouth Lower Down Right Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`MouthLowerDownRightLowerInside`|MouthLowerInside to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightPuffRight`|CheekPuffRight to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightApe`|MouthApeShape to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightPout`|MouthPout to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightOverlay`|MouthLowerOverlay Shape to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightSuck`|CheekSuck Shape to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|

### Mouth Lower Down Left Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`MouthLowerDownLeftLowerInside`|MouthLowerInside to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftPuffLeft`|CheekPuffLeft to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftApe`|MouthApeShape to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftPout`|MouthPout to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftOverlay`|MouthLowerOverlay Shape to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftSuck`|CheekSuck Shape to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|

### Mouth Lower Down Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`MouthLowerDownLowerInside`|MouthLowerInside to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownInside`|MouthInside (Upper/Lower) to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownPuff`|CheekPuff (Left/Right) to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownPuffLeft`|CheekPuffLeft to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownPuffRight`|CheekPuffRight to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownApe`|MouthApeShape to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownPout`|MouthPout to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownOverlay`|MouthLowerOverlay Shape to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownSuck`|CheekSuck Shape to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|

### Smile Right Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`SmileRightUpperOverturn`|MouthUpperOverturn to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileRightLowerOverturn`|MouthLowerOverturn to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileRightOverturn`|MouthOverturn (Upper/Lower) to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileRightApe`|MouthApeShape to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileRightOverlay`|MouthLowerOverlay to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileRightPout`|MouthPout to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|

### Smile Left Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`SmileLeftUpperOverturn`|MouthUpperOverturn to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftLowerOverturn`|MouthLowerOverturn to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftOverturn`|MouthOverturn (Upper/Lower) to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftApe`|MouthApeShape to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftOverlay`|MouthLowerOverlay to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftPout`|MouthPout to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|

### Smile Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`SmileUpperOverturn`|MouthUpperOverturn to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`SmileLowerOverturn`|MouthLowerOverturn to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`SmileApe`|MouthApeShape to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`SmileOverlay`|MouthLowerOverlay to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`SmilePout`|MouthLowerPout to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|

### Cheek Puff Right Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`PuffRightUpperOverturn`|MouthUpperOverturn to CheekPuffRight, with 0 being neutral|-1.0 - 1.0|
|`PuffRightLowerOverturn`|MouthLowerOverturn to CheekPuffRight, with 0 being neutral|-1.0 - 1.0|
|`PuffRightOverturn`|MouthOverturn (Upper/Lower) to CheekPuffRight, with 0 being neutral|-1.0 - 1.0|

### Cheek Puff Left Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`PuffLeftUpperOverturn`|MouthUpperOverturn to CheekPuffLeft, with 0 being neutral|-1.0 - 1.0|
|`PuffLeftLowerOverturn`|MouthLowerOverturn to CheekPuffLeft, with 0 being neutral|-1.0 - 1.0|
|`PuffLeftOverturn`|MouthOverturn (Upper/Lower) to CheekPuffLeft, with 0 being neutral|-1.0 - 1.0|

### Cheek Puff Combined Parameters

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`PuffUpperOverturn`|MouthUpperOverturn to CheekPuffLeft, with 0 being neutral|-1.0 - 1.0|
|`PuffLowerOverturn`|MouthLowerOverturn to CheekPuffLeft, with 0 being neutral|-1.0 - 1.0|
|`PuffOverturn`|MouthOverturn (Upper/Lower) to CheekPuffLeft, with 0 being neutral|-1.0 - 1.0|

# Parameter Types

## Float Parameters
Float parameters are, for the most part, the **best** parameter type to use: they are the _most flexible_, have _priority*_, get _smoothed over the network_ (if under _priority*_), and the easiest to setup parameter. Float parameters have the ability to be used in Blend Trees, which gives them the ability to blend between multiple animations at a time.

_*Priority_ is an attribute given to a Float parameter which makes it operate under IK Sync, the fastest network sync available in VRChat. Only float parameters and only up to 8 of them can operate in this mode. 

Float parameters are typically driven with a Blend Tree, such as the one pictured below:

![](https://i.imgur.com/KSAPIFz.png)

There are multiple Float parameters that are given in an X and Y distinction, and using a 2D Blend Tree is the best way to control these parameters. Here is an example of how you would drive such a parameter:

![](https://i.imgur.com/DGsedgX.png)

## Binary Parameters
Nearly all VRCFaceTracking expression parameters can be used as a Binary parameter. Exceptions are listed in the Parameters list above.

Binary parameters are a set of parameters which take advantage of the binary counting system in order to save space inside of the VRC Avatar Descriptor's parameters. All Binary parameters are able to be smoothed using animation transitions, so if you are looking to compact your face tracking setup, Binary parameters are a good solution for that purpose.

**You can use the [Binary Parameter Tool](https://github.com/regzo2/BinaryParameterTool/releases), a Unity Editor plugin, to create animation layers that a Binary parameter can be used with. Highly recommended as creating the animation layers for a Binary parameter is very tedious.**

Binary parameters can also control a single Float parameter inside of an animator to be able to interface with Blend Trees and other Float-exclusive fields inside an Animator, using animations that control a Float parameter. The [Binary Parameter Tool](https://github.com/regzo2/BinaryParameterTool/releases) can generate these as well.

Example of a Binary Parameter compatible animation layer:

![](https://i.imgur.com/XpkB0Fp.png)

Example of a single transition from AnyState to a State (in this case: JawForward1):

![](https://i.imgur.com/15a4OmM.png)

|Parameter Name (**Case Sensitive**)|Description|
|--|--|
|`~~~1`|(Float Parameter) 2<sup>0</sup>|
|`~~~2`|(Float Parameter) 2<sup>1</sup>|
|`~~~4`|(Float Parameter) 2<sup>2</sup>|
|`~~~8`|(Float Parameter) 2<sup>3</sup>|
|...||
|`~~~X` |(Float Parameter) 2<sup>X</sup>|
|`~~~Negative`|(Negative bit for Combined Lip Parameters) |

### Unique Binary Parameters

The following Binary parameters are setup differently compared to their Float counterparts.

* `EyeLidExpanded` will return the value of a Blink when `EyeWidenToggle` is false, and returns the value of Eye Widen when `EyeWidenToggle` is true.
* `EyeLidExpandedSqueeze` functions exactly as `EyeLidExpanded`, but also returns the value of Eye Squeeze when `EyeSqueezeToggle` is true.

|Parameter Name (**Case Sensitive**)|Description|
|--|--|
|<sup>1</sup>`LeftEyeLidExpandedX`|LeftEyeLidExpanded 2<sup>**X**</sup>|
|`LeftEyeWidenToggle`|LeftEyeWiden Widen State|
|<sup>1</sup>`RightEyeLidExpandedX`|RightEyeLidExpanded 2<sup>**X**</sup>|
|`RightEyeWidenToggle`|RightEyeWiden Widen State|
|<sup>1</sup>`CombinedEyeLidExpandedX`|CombinedEyeLidExpanded 2<sup>X</sup>|
|`CombinedEyeWidenToggle`|CombinedEyeWiden Widen State|
|<sup>1</sup>`LeftEyeLidExpandedSqueezeX`|LeftEyeLidExpandedSqueeze 2<sup>X</sup>|
|`LeftEyeSqueezeToggle`|LeftEyeSqueeze Squeeze State|
|<sup>1</sup>`RightEyeLidExpandedSqueezeX`|RightEyeLidExpandedSqueeze 2<sup>X</sup>|
|`RightEyeSqueezeToggle`|RightEyeSqueeze Squeeze State|
|<sup>1</sup>`CombinedEyeLidExpandedSqueezeX`|CombinedEyeLidExpandedSqueeze 2<sup>X</sup>|
|`CombinedEyeSqueezeToggle`|CombinedEyeSqueeze Squeeze State|

<sup>1</sup> **X** Represents an up-to number of params, so you would have 1, 2, 4, ... , **X** Binary parameters.