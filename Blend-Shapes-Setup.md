# Intro

Blend shapes, also know as shape keys, are used to morph mesh object to different shapes. VRCFacetracking provides the parameters to drive the animators to control these blend shapes to provide face tracking control to an avatar. VRCFacetracking follows [Vive SRanipal documentation](https://developer-express.vive.com/resources/vive-sense/eye-and-facial-tracking-sdk/download/latest/) for the parameter controls. Naming of the shape keys is not required to make the mod work. The mod only controls parameters to be used in the animators of an avatar. A fully SRanipal compatible avatar has 55 blend shapes so reassigning blend shapes in animations would be time consuming, therefore it is recommended to follow the SRanipal standard of naming (Case and Underscore sensitive) as it will allow better compatibility. The following `SRanipal Eye Shapes` and `SRanipal Face Shapes` sections will cover all the descriptions of the shapes. 

Creating all shapes is not required

# SRanipal Eye Shapes

Eye tracking blend shapes are for non-eye parts of the face. Eye ball rotations should be weighted on a bone transforms to be animated. SRanipal eye tracking can control 18 blendShapes as follows:

| Eye_Left_squeeze                          |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/YXGZYN5.jpg)  |The blendShape close eye tightly when Eye_Left_Blink value is 100.|

| Eye_Right_squeeze                          |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/JaRi3sl.jpg)  |The blendShape close eye tightly when Eye_Right_Blink value is 100.|

| Eye_Left_Blink                          |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/pPevecR.jpg)  |This blendShape influences blinking of the left eye, closing it further with a higher value.|

| Eye_Left_Right                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/jakvRpG.jpg)  |This blendShape influences the muscles around the left eye, moving these muscles further rightward with a higher value.|

| Eye_Left_Left                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/1eD40y7.jpg)  |This blendShape influences the muscles around the left eye, moving these muscles further leftward with a higher value.|

| Eye_Left_Up                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/gfeREhj.jpg)  |This blendShape influences the muscles around the left eye, moving these muscles further upward with a higher value.|

| Eye_Left_Down                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/iMjG9yi.jpg)  |This blendShape influences the muscles around the left eye, moving these muscles further downward with a higher value.|

| Eye_Right_Blink                          |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/kImnHMi.jpg)  |This blendShape influences blinking of the right eye, closing it further with a higher value.|

| Eye_Right_Right                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/OZXKpbO.jpg)  |This blendShape influences the muscles around the right eye, moving these muscles further rightward with a higher value.|

| Eye_Right_Left                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/aL6KLAP.jpg)  |This blendShape influences the muscles around the right eye, moving these muscles further leftward with a higher value.|

| Eye_Right_Up                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/wGBEVg4.jpg)  |This blendShape influences the muscles around the right eye, moving these muscles further upward with a higher value.|

| Eye_Right_Down                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/oKCU9HT.jpg) | This blendShape influences the muscles around the right eye, moving these muscles further downward with a higher value. |

| Eye_Left_Wide                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/oKCU9HT.jpg)  |This blendShape will open avatar’s right eye wide, it should be done when Eye_Blink_Right = 0.|

| Eye_Right_Wide                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/vc3VcvI.jpg)  |This blendShape will open avatar’s left eye wide, it should be done when Eye_Blink_Left = 0.|

| Eye_Left_Dilation                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|                                      |This blendShape will change left pupil to larger state|

| Eye_Left_Constrict                        |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|                                      |This blendShape will change left pupil to smaller state|

| Eye_Right_Dilation                         |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|                                      |This blendShape will change right pupil to larger state|

| Eye_Right_Constrict                        |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|                                      |This blendShape will change right pupil to smaller state|

# SRanipal Lip Shapes

Through SRanipal’s lip-tracking features, an avatar’s blendShape values can be animated with the player’s lip movement. A compatible avatar for SRanipal  38 blendshapes (37 + 1 no detect). Demonstrated in this section.

Note: Blendshape name with prefix annotation “*” means that it is composed of multiple blendshapes.

| Jaw_Open                             |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/ylhzpyJ.jpg)  |This blendShape opens the mouth further with the higher value.      |

| Jaw_Right                            |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/mt3fwA4.jpg)  |This blendShape moves the jaw further rightward with a higher value.|

| Jaw_Left                            |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/Y34BUVn.jpg)  |This blendShape moves the jaw further leftward with a higher value. |

| Jaw_Forward                         |                           Description                              |
|:------------------------------------|--------------------------------------------------------------------|
| ![](https://imgur.com/29L9iKT.jpg)  |This blendShape moves the jaw further forward with a higher value.   |

| Mouth_Ape_Shape                      |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/K2dLV4H.jpg)  |This blendShape stretches the jaw further with a higher value.      |

| Mouth_Upper_Right                    |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/CZP1CsV.jpg)  |This blendShape move your upper lip rightward.                      |

| Mouth_Upper_Left                     |                           Description                              |
|:-------------------------------------|--------------------------------------------------------------------|
|  ![](https://imgur.com/WHRQTjS.jpg)  |This blendShape move your upper lip leftward.                       |

| Mouth_Lower_Right                  |                           Description                                     |
|:-----------------------------------|---------------------------------------------------------------------------|
| ![](https://imgur.com/PqTCGqG.jpg) |This blendShape moves the lower lip further rightward with a higher value. |

| Mouth_Lower_Left                   |                           Description                                    |
|:-----------------------------------|--------------------------------------------------------------------------|
| ![](https://imgur.com/xpIyFe6.jpg) |This blendShape moves the lower lip further leftward with a higher value. |

| Mouth_Smile_Right                   |                           Description                                          |
|:------------------------------------|--------------------------------------------------------------------------------|
| ![](https://imgur.com/KhVRo1k.jpg)  |This blendShape raises the right side of the mouth further with a higher value. |

| Mouth_Smile_Left                    |                           Description                                         |
|:------------------------------------|-------------------------------------------------------------------------------|
| ![](https://imgur.com/I0nO0YV.jpg)  |This blendShape raises the left side of the mouth further with a higher value. |

| Mouth_Sad_Right                     |                           Description                                          |
|:------------------------------------|--------------------------------------------------------------------------------|
| ![](https://imgur.com/JCvakoy.jpg)  |This blendShape lowers the right side of the mouth further with a higher value. |

| Mouth_Sad_Left                      |                           Description                                          |
|:------------------------------------|--------------------------------------------------------------------------------|
| ![](https://imgur.com/M1qA4WY.jpg)  |This blendShape lowers the left side of the mouth further with a higher value.  |

| Cheek_Puff_Right                    |                           Description                                            |
|:------------------------------------|-----------------------------------------------------------------------------------|
| ![](https://imgur.com/zwe9sJl.jpg)  |This blendShape puffs up the right side of the cheek further with a higher value.  |

| Cheek_Puff_Left                     |                           Description                                            |
|:------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/F1SxA69.jpg)  |This blendShape puffs up the left side of the cheek further with a higher value.  |

| Cheek_Suck                          |                           Description                                          |
|:------------------------------------|--------------------------------------------------------------------------------|
| ![](https://imgur.com/Opc0v4l.jpg)  |This blendShape sucks in the cheeks on both sides further with a higher value.  |

| Mouth_Pout                           |                           Description                                    |
|:-------------------------------------|--------------------------------------------------------------------------|
| ![](https://imgur.com/1QqM0Xu.jpg)   |This blendShape allows the lips to pout more with a higher value.         |

| Mouth_Upper_Inside                   |                           Description                                            |
|:-------------------------------------|----------------------------------------------------------------------------------|
|  ![](https://imgur.com/2Ie6Lnr.jpg)  |This blendShape rolls in the upper lip further with a higher value.               |

| Mouth_Upper_UpRight                 |                           Description                                            |
|:------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/D2dpV2P.jpg)  |This blendShape raises the right upper lip further with a higher value.           |

| Mouth_Upper_UpLeft                  |                           Description                                            |
|:------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/xhNuk3z.jpg)  |This blendShape lowers the left upper lip further with a higher value.            |

| Mouth_Upper_DownRight               |                           Description                                            |
|:------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/atL1I5K.jpg)  |This blendShape lowers the right lower lip further with a higher value.           |

| Mouth_Upper_DownLeft                |                           Description                                            |
|:------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/QjxdQBw.jpg)  |This blendShape lowers the left lower lip further with a higher value.            |

| Mouth_Lower_Inside                   |                           Description                                            |
|:-------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/EpxRfuD.jpg)   |This blendShape rolls in the lower lip further with a higher value.               |

| Mouth_Lower_Overlay                  |                                               Description                                                |
|:-------------------------------------|----------------------------------------------------------------------------------------------------------|
| ![](https://imgur.com/YJpQH9e.jpg)   |This blendShape stretches the lower lip further and lays it on the upper lip further with a higher value. |

| *Mouth_O_Shape                       |                           Description                                    |
|:-------------------------------------|--------------------------------------------------------------------------|
| ![](https://imgur.com/k8PPatI.jpg)   |This is not blendShape but a combination. The entire O-shaped mouth is formed by the combination of 6 blendshapes:<br/> **Mouth_Upper_Overturn, Mouth_Lower_Overturn, Mouth_UpperLeft_Up, Mouth_UpperRight_Up, Mouth_LowerLeft_Down, & Mouth_LowerRight_Down**<br/>|

| *Mouth_Upper_Overturn                |                           Description                                    |
|:------------------------------------|--------------------------------------------------------------------------|
| ![](https://imgur.com/h9qQfoc.jpg)  |This blendShape pout your upper lip. <br/> Must be used with UpperRight_Up and UpperLeft_Up to complete Upper O mouth. <br/> ![](https://imgur.com/AKGSSxZ.jpg)  |

| *Mouth_Lower_Overturn                |                           Description                                    |
|:------------------------------------|--------------------------------------------------------------------------|
| ![](https://imgur.com/MktUfc7.jpg)  |This blendShape pout your lower lip. <br/> Must be used with LowerRight_Down and UpperLeft_Up to complete Lower O mouth. <br/> ![](https://imgur.com/Fmm17Gm.jpg)  |

| Tongue_LongStep1                     |                           Description                                            |
|:-------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/LAf4v8Y.jpg)   |This blendShape stick the tongue out slightly. <br/><br/> In step1 of extending the tongue, the main action of the tongue is to lift up, and the elongated length only extends to a little bit beyond the teeth.  |

| Tongue_LongStep2                     |                           Description                                            |
|:-------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/SxZvLb5.jpg)   |This blendShape stick the tongue out extremely. <br/><br/> Continuing the step1, extend the tongue to the longest. |

| *Tongue_Down                        |                           Description                                            |
|:------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/w6qNrV8.jpg)  |This blendShape stick the tongue out and down extremely. <br/><br/>This example contains **(Tongue_Down + Tongue_LongStep2 + Tongue_LongStep1)** |

| *Tongue_Up                          |                           Description                                            |
|:------------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/ghB9CFg.jpg)  |This blendShape stick the tongue out and up extremely. <br/><br/>This example contains **(Tongue_Up + Tongue_LongStep2 + Tongue_LongStep1)** |

| *Tongue_Right                      |                           Description                                            |
|:-----------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/jbJK4P8.jpg) |This blendShape stick the tongue out and right extremely. <br/><br/>This example contains **(Tongue_Right + Tongue_LongStep2 + Tongue_LongStep1)** |

| *Tongue_Left                       |                           Description                                            |
|:-----------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/C9YyLZB.jpg) |This blendShape stick the tongue out and left extremely. <br/><br/>This example contains **(Tongue_Left + Tongue_LongStep2 + Tongue_LongStep1)** |

| *Tongue_Roll                       |                           Description                                            |
|:-----------------------------------|----------------------------------------------------------------------------------|
| ![](https://imgur.com/z1SaBoA.jpg) |This blendShape stick the tongue out and Roll. <br/><br/>This example contains **(Tongue_Roll + Tongue_LongStep2 + Tongue_LongStep1)** |

| *Tongue_UpRight_Morph  |                           Description                                            |
|:-----------------------|----------------------------------------------------------------------------------|
| Tongue_Right+Tongue_Up+ Tongue_LongStep2 + Tongue_LongStep1: <br/> ![](https://imgur.com/ewWn9Ix.jpg) | This blendShape has no effect when it exist alone, it is used as a component of other blendShapes. |
| Tongue_Right+Tongue_Up+ Tongue_LongStep2 + Tongue_LongStep1 + **_Tongue_UpRight_Morph_** : <br/> ![](https://imgur.com/4pjIjGZ.jpg) | When both the Right and Up **(Tongue_Right+ Tongue_Up+ Tongue_LongStep2 + Tongue_LongStep1)**<br/> BlendShape appear at the same time, the tongue will be deformed, add this blendShape to fix it. |

| *Tongue_UpLeft_Morph  |                           Description                                            |
|:----------------------|----------------------------------------------------------------------------------|
| Tongue_Left+Tongue_Up+ Tongue_LongStep2 + Tongue_LongStep1: <br/> ![](https://imgur.com/Y74VjHn.jpg) | This blendShape has no effect when it exist alone, it is used as a component of other blendShapes. |
| Tongue_Left+Tongue_Up+ Tongue_LongStep2 + Tongue_LongStep1 + **_Tongue_UpLeft_Morph_** : <br/> ![](https://imgur.com/3QoDkAu.jpg) | When both the Left and Up **(Tongue_Left+ Tongue_Up+ Tongue_LongStep2 + Tongue_LongStep1)**<br/> BlendShape appear at the same time, the tongue will be deformed, add this blendShape to fix it. |

| *Tongue_DownRight_Morph  |                           Description                                            |
|:-------------------------|----------------------------------------------------------------------------------|
| Tongue_Right+Tongue_Down+ Tongue_LongStep2 + Tongue_LongStep1: <br/> ![](https://imgur.com/BKgAjhe.jpg) | This blendShape has no effect when it exist alone, it is used as a component of other blendShapes. |
| Tongue_Right+Tongue_Down+ Tongue_LongStep2 + Tongue_LongStep1 + **_Tongue_DownRight_Morph_** : <br/> ![](https://imgur.com/df75zAG.jpg) | When both the Right and Down **(Tongue_Right+ Tongue_Down+ Tongue_LongStep2 + Tongue_LongStep1)**<br/> BlendShape appear at the same time, the tongue will be deformed, add this blendShape to fix it. |

| *Tongue_DownLeft_Morph  |                           Description                                            |
|:---------------------|----------------------------------------------------------------------------------|
| Tongue_Left+Tongue_Down+ Tongue_LongStep2 + Tongue_LongStep1: <br/> ![](https://imgur.com/5v6GMjE.jpg) | This blendShape has no effect when it exist alone, it is used as a component of other blendShapes. |
| Tongue_Left+Tongue_Up+ Tongue_LongStep2 + Tongue_LongStep1 + **_Tongue_UpLeft_Morph_** : <br/> ![](https://imgur.com/JVmP7o5.jpg) | When both the Left and Down **(Tongue_Left+ Tongue_Down+ Tongue_LongStep2 + Tongue_LongStep1)**<br/> BlendShape appear at the same time, the tongue will be deformed, add this blendShape to fix it. |

# Creating Shape Keys

So creating shape keys more artistic part of face tracking setup. To make the shapes you will need to sculpt or rig the face to build the face shapes. If your lucky maybe there is existing shapes on the avatar that could be used for face tracking! i.e Smile, Sad, Blink, and ect

Reminder always save second file when making shape key edits on avatar it can be difficult to undo mistakes.

## Shape Key Tools

* The [VRCFacetracking Blender Plugin](https://github.com/Adjerry91/VRCFaceTracking-blender-plugin) is great tool to help create SRanipal Shapekeys. If there is existing shape keys on the model just match them up to the corresponding SRaniple keys. If shapes do not exist you can create blank shape keys by just selecting the Basis of the mesh. 

* Want to mix/overwrite shape keys in Blender? Select the mesh you want to modify (needs to be selected orange). Select the shape key you want to modify. Use the `Blend From Shape` under the Vertex dropdown box. Select the shape key to blend to. If you want to overwrite dis-select Add, to mix have add checked and adjust the blend amount. To subtract shapes just set the blend negative.

## Sculpting Shape Keys
  1. First off I have is vertex groups saved for the lips faces. 
  2. Make sure masks are clears on the sculpt window, 
  3. Go to edit mode and hide the the lips "tab" and "H"
  4. Go back to sculpt mode and do fill mask
  5. Go to edit mode "tab" and "alt + H" to bring back the hidden faces
  6. Then sculpt with weight of 1 with the shape key
  ![](https://i.gyazo.com/124de7eb2fc5b0a06547d19b8785cbe3.gif)
