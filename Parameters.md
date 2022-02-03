# Floats

For this mod to work, you'll need to be using an avatar with the correct parameters. The system is designed to control your avatar's eyes and lips via simple blend states but what the parameters control is completely up to you. The mod searches for the following float parameters to modify:

## Eye 

|Parameter Name (**Case Sensitive**)|Description|Eye|
|---------|-----------|---|
|`EyesX`|Gaze Direction X|Combined|
|`EyesY`|Gaze Direction Y|Combined|
|`LeftEyeLid`|Eyelid Open|Left|
|`RightEyeLid`|Eyelid Open|Right|
|`CombinedEyeLid`|Eyelid Open|Combined|
|`EyesWiden`|Eye Widen|Combined|
|`EyesDilation`|Pupil Dilation|Combined|
|`EyesSqueeze`|Eyelid Squeeze|Combined|
|`LeftEyeX`|Gaze Direction X|Left|
|<sup>1</sup>`LeftEyeY`|Gaze Direction Y|Left|
|`RightEyeX`|Gaze Direction X|Right|
|<sup>1</sup>`RightEyeY`|Gaze Direction Y|Right|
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

<sup>1</sup> Recommended to use EyesY over separated.

<sup>2</sup> Cannot use the standard scalable binaries parameters.

## Lip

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

## Combined Lip

Additionally, the mod provides computed parameters that combine some of the parameters, to save space:

|Parameter Name (**Case Sensitive**)|Description|Range|
|--|--|--|
|`JawX`|Jaw translation fully left to fully right|-1.0 - 1.0|
|`MouthUpper`|MouthUpperLeft to MouthUpperRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLower`|MouthLowerLeft to MouthLowerRight, with 0 being neutral|-1.0 - 1.0|
|`SmileSadRight`|MouthSadRight to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileSadLeft`|MouthSadLeft to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileSad`|MouthSad (Left/Right) to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`TongueY`|TongueDown to TongueUp, with 0 being neutral|-1.0 - 1.0|
|`TongueX`|TongueLeft to TongueRight, with 0 being neutral|-1.0 - 1.0|
|`PuffSuckRight`|CheekSuck to CheekPuffRight, with 0 being neutral|-1.0 - 1.0|
|`PuffSuckLeft`|CheekSuck to CheekPuffLeft, with 0 being neutral|-1.0 - 1.0|
|`JawOpenApe`|MouthApeShape to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenPuffRight`|CheekPuffRight to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenPuffLeft`|CheekPuffLeft to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenPuff`|CheekPuff (Left/Right) to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenSuck`|CheekSuck to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`JawOpenForward`|JawForward to JawOpen, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightUpperInside`|MouthUpperInside to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightPuffRight`|CheekPuffRight to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightApe`|MouthApeShape to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightPout`|MouthPout to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpRightOverlay`|MouthLowerOverlay Shape to MouthUpperUpRight, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftUpperInside`|MouthUpperInside to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftPuffLeft`|CheekPuffLeft to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftApe`|MouthApeShape to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftPout`|MouthPout to MouthUpperUpLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpLeftOverlay`|MouthLowerOverlay Shape to MouthUpperUpLeft (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpUpperInside`|MouthUpperInside to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpPuffLeft`|CheekPuffLeft to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpPuffRight`|CheekPuffRight to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpApe`|MouthApeShape to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpPout`|MouthPout to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthUpperUpOverlay`|MouthLowerOverlay Shape to MouthUpperUp (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightLowerInside`|MouthLowerInside to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightPuffRight`|CheekPuffRight to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightApe`|MouthApeShape to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightPout`|MouthPout to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownRightOverlay`|MouthLowerOverlay Shape to MouthLowerDownRight, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftLowerInside`|MouthLowerInside to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftPuffLeft`|CheekPuffLeft to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftApe`|MouthApeShape to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftPout`|MouthPout to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLeftOverlay`|MouthLowerOverlay Shape to MouthLowerDownLeft, with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownLowerInside`|MouthLowerInside to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownPuffLeft`|CheekPuffLeft to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownPuffRight`|CheekPuffRight to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownApe`|MouthApeShape to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownPout`|MouthPout to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`MouthLowerDownOverlay`|MouthLowerOverlay Shape to MouthLowerDown (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`SmileRightUpperOverturn`|MouthUpperOverturn to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileRightLowerOverturn`|MouthLowerOverturn to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileRightApe`|MouthApeShape to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileRightOverlay`|MouthLowerOverlay to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileRightPout`|MouthPout to MouthSmileRight, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftUpperOverturn`|MouthUpperOverturn to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftLowerOverturn`|MouthLowerOverturn to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftApe`|MouthApeShape to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftOverlay`|MouthLowerOverlay to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileLeftPout`|MouthPout to MouthSmileLeft, with 0 being neutral|-1.0 - 1.0|
|`SmileUpperOverturn`|MouthUpperOverturn to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`SmileLowerOverturn`|MouthLowerOverturn to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`SmileApe`|MouthApeShape to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`SmileOverlay`|MouthLowerOverlay to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`SmilePout`|MouthLowerPout to MouthSmile (Left/Right), with 0 being neutral|-1.0 - 1.0|
|`TongueSteps`|TongueLongStep1 to TongueLongStep2, with -1 being tongue fully in to 1 being fully out|-1.0 - 1.0|

# Bools

## Scalable Binaries
For space saving on avatar parameters you can use use binary system. There will need more advanced logic in the animator to make this work. A good tool to setup the binarys is the [BinaryParamTool by regzoo2](https://github.com/regzo2/BinaryParameterTool). In the binary system you can determine the resolution you would like for each of the parameters i.e. 2, 4, 8, 16, and up. You can use any of the previous floats as long as they follow the naming convention as follows:

|Parameter Name (**Case Sensitive**)|Description|
|--|--|
|`~~~1`|(Float Parameter) 2<sup>0</sup>|
|`~~~2`|(Float Parameter) 2<sup>1</sup>|
|`~~~4`|(Float Parameter) 2<sup>2</sup>|
|`~~~8`|(Float Parameter) 2<sup>3</sup>|
|`~~~16`|(Float Parameter) 2<sup>4</sup>|
|`~~~32`|(Float Parameter) 2<sup>5</sup>|
|`~~~x` |(Float Parameter) 2<sup>x</sup>|
|`~~~Negative`|(Negative bit) |

## Custom Binaries 

The follow have different thresholds as the float variant of the parameter that are not covered by the universal binary system. Widen and Squeeze states will indicate what binaries are being provided on the expanded variables. 

|Parameter Name (**Case Sensitive**)|Description|
|--|--|
|`LeftEyeLidExpanded1`|LeftEyeLidExpanded 2<sup>0</sup>|
|`LeftEyeLidExpanded2`|LeftEyeLidExpanded 2<sup>1</sup>|
|`LeftEyeLidExpanded4`|LeftEyeLidExpanded 2<sup>2</sup>|
|`LeftEyeLidExpanded8`|LeftEyeLidExpanded 2<sup>3</sup>|
|`LeftEyeWidenToggle`|LeftEyeWiden Widen State|
|`RightEyeLidExpanded1`|RightEyeLidExpanded 2<sup>0</sup>|
|`RightEyeLidExpanded2`|RightEyeLidExpanded 2<sup>1</sup>|
|`RightEyeLidExpanded4`|RightEyeLidExpanded 2<sup>2</sup>|
|`RightEyeLidExpanded8`|RightEyeLidExpanded 2<sup>3</sup>|
|`RightEyeWidenToggle`|RightEyeWiden Widen State|
|`CombinedEyeLidExpanded1`|CombinedEyeLidExpanded 2<sup>0</sup>|
|`CombinedEyeLidExpanded2`|CombinedEyeLidExpanded 2<sup>1</sup>|
|`CombinedEyeLidExpanded4`|CombinedEyeLidExpanded 2<sup>2</sup>|
|`CombinedEyeLidExpanded8`|CombinedEyeLidExpanded 2<sup>3</sup>|
|`CombinedEyeWidenToggle`|CombinedEyeWiden Widen State|
|`LeftEyeLidExpandedSqueeze1`|LeftEyeLidExpandedSqueeze 2<sup>0</sup>|
|`LeftEyeLidExpandedSqueeze2`|LeftEyeLidExpandedSqueeze 2<sup>1</sup>|
|`LeftEyeLidExpandedSqueeze4`|LeftEyeLidExpandedSqueeze 2<sup>2</sup>|
|`LeftEyeLidExpandedSqueeze8`|LeftEyeLidExpandedSqueeze 2<sup>3</sup>|
|`LeftEyeSqueezeToggle`|LeftEyeSqueeze Squeeze State|
|`RightEyeLidExpandedSqueeze1`|RightEyeLidExpandedSqueeze 2<sup>0</sup>|
|`RightEyeLidExpandedSqueeze2`|RightEyeLidExpandedSqueeze 2<sup>1</sup>|
|`RightEyeLidExpandedSqueeze4`|RightEyeLidExpandedSqueeze 2<sup>2</sup>|
|`RightEyeLidExpandedSqueeze8`|RightEyeLidExpandedSqueeze 2<sup>3</sup>|
|`RightEyeSqueezeToggle`|RightEyeSqueeze Squeeze State|
|`CombinedEyeLidExpandedSqueeze1`|CombinedEyeLidExpandedSqueeze 2<sup>0</sup>|
|`CombinedEyeLidExpandedSqueeze2`|CombinedEyeLidExpandedSqueeze 2<sup>1</sup>|
|`CombinedEyeLidExpandedSqueeze4`|CombinedEyeLidExpandedSqueeze 2<sup>2</sup>|
|`CombinedEyeLidExpandedSqueeze8`|CombinedEyeLidExpandedSqueeze 2<sup>3</sup>|
|`CombinedEyeSqueezeToggle`|CombinedEyeSqueeze Squeeze State|