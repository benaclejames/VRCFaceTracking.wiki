# Eye Tracking Setup

Eye tracking setup guide will go over basic setup.

> **NOTE:** This setup is designed with write defaults <ins>**ON**</ins>

## Animator Layers

Create two animators `Additive` and `FX`. In the Layers tab in your animator, add the following layers: 

### Additive Animator

Eye movement control will be done on the additive layer and control the armature. Make sure the armature eyes are set for eyes in rig.

* Left Eye `weight 1`

* Right Eye `weight 0.5`

### FX Animator 

The FX animator controller will be used to control the blend shapes for blink and widen.

* Left Eye Lid Expanded `weight 1`

* Right Eye Lid Expanded `weight 1`

Make sure to set the layers' weights

## Parameters

Add the parameters to your VRCExpressionParameters object as described in [Wiki Parameters](https://github.com/benaclejames/VRCFaceTracking/wiki/Parameters)

![](https://imgur.com/ZdhLnAz.jpg)

In your animator controller, add float parameters to the `Parameters` tab.

Additive: `LeftEyeX`, `RightEyeX`, `EyesY`

FX: `LeftEyeLidExpanded`, `RightEyeLidExpanded`

## Blinking and Eye Widen

Follow the following steps for blinking on both eyes and eye widen. If adding to existing FX animators any other animations with same blend shapes will overwrite eye tracking blend shapes i.e. hand face control emotes. So extra transition state controls will be needed, this will not be covered in this guide.

1. These animations should control the blendshape(s) to fully blink and widen your avatar's eyes. Create new animations: 
* `Eye_Left_Blink` 
* `Eye_Right_Blink`
* `Eye_Left_Widen` 
* `Eye_Right_Widen`

> **TIP:** If eye widen is combined on the blend shapes put it only on one of the widen animations. You can also use eye brows up for eye widen.

2. Create a blank animation to allow the write default to reset the animations. `_Do_Nothing`

3. Create a new Blend Tree in the `LeftEyeLidExpanded` layer (right click in the animator window) 

4. Double click the blend tree to open it and make it a `1D` Blend Type. Set the Parameter to `LeftEyeLidExpanded` 

5. <ins>Disable</ins> `Automated Thresholds` and add three motions: `Eye_Left_Blink` at `0.1`, `_Do_Nothing` at `0.8` (fully open eye lid state), and `Eye_Left_Widen` at `1`

![](https://imgur.com/h1xI0kP.jpg)

Repeat steps 3 through 5 for the `RightEyeLidExpanded`

> **TIP:** You can keep the threshold values at `0.1`, `0.8`, and `1`, or you can experiment to find out what works best for your eyes. These values control at what point the animations begin to blend into one another. You can view the current values returned by the eye-tracking API by opening the Debug menu in VRChat and viewing the parameters live.

## Eye Movement

On the additive animator do the following for eye movement control

1. Create animation files for each eye or for both eyes. 
* `Eye_Left_Left`  - Animator.Left Eye In-Out = 5.85
* `Eye_Left_Right` - Animator.Left Eye In-Out = -5.85
* `Eye_Left_Up`	 - Animator.Left Eye Down-Up = 8
* `Eye_Left_Down`  - Animator.Left Eye Down-Up = -10

and

* `Eye_Right_Left`  - Animator.Right Eye In-Out = -5.85
* `Eye_Right_Right` - Animator.Right Eye In-Out = 5.85
* `Eye_Right_Up`    - Animator.Right Eye Down-Up = 8
* `Eye_Right_Down`  - Animator.Right Eye Down-Up = -10

> **TIP** The eye tracking settings can be reduced if the eye movement is too sensitive.

2. Create a new Blend Tree as the default state in the eye motion layer. Double click it to open it and make it a `2D Simple Directional` blend tree. Set the parameters to `LeftEyeX` and `EyesY` and `RightEyeX` and `EyesY`

3. Add the five animations with the following magnitudes: 

|Motion|Pos X|Pos Y|
|---|---|---|
|`Eye_Left_Left`|-1|0|
|`Eye_Left_Right`|1|0|
|`Eye_Left_Up`|0|1|
|`Eye_Left_Down`|0|-1|
|`_Do_Nothing`|0|0|

![](https://imgur.com/knzJxjg.jpg)

Repeat steps 2 and 3 for movement steps for the `Right Eye`

## Avatar Discriptor

1. <ins>Disable</ins> `Eye Look` 
2. Place the completed FX and Additive animators in the playable layers. 
3. Place the VRCExpressionParameters

![](https://imgur.com/nNbfFAf.jpg)