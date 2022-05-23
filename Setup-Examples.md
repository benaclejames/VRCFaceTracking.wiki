The following are different configuration examples of the parameters for the face tracking setups. 

# Full Facial Tracking (109 bits)

Floats:

* LeftEyeX
* RightEyeX
* EyesY
* LeftEyeLidExpandedSqueeze
* RightEyeLidExpandedSqueeze
* JawOpenSuck
* MouthUpperUpUpperInside
* MouthLowerDownLowerInside

Binary (bits + negative):

* SmileRightPout(4 + 1)
* SmileSadLeft(4 + 1)
* JawX(4 + 1)
* MouthX(3 + 1)
* TongueX(3 + 1)
* TongueY(3 + 1)
* TongueSteps(3 + 1)
* MouthLowerOverlay(3)
* PuffLeftUpperOverturn(3+1)
* PuffRightLowerOverturn(3+1)
* MouthApeShape(3)

# Reduced Face Tracking (91 bits)

Floats:

* LeftEyeX
* RightEyeX
* EyesY
* JawOpenSuck
* MouthUpperUpInside
* MouthLowerDownApe

Binary (bits + negative / extra):

* LeftEyeLidExpandedSqueeze(4 + 2)
* LeftEyeLidExpandedSqueeze(4 + 2)
* SmileRightPout(4 + 1)
* SmileSadLeft(4 + 1)
* MouthX(3 + 1, moves JawX subtly as well)
* TongueX(2 + 1)
* TongueY(2 + 1)
* TongueSteps(3 + 1)
* MouthLowerOverlay(3)
* PuffOverturn(3+1)

# Simple Face Tracking (62 bits)

Floats:

* EyesX
* EyesY
* JawOpenApe
* MouthLowerDownOverlay (acts as a Mouth Open)

Binary (bits + negative / extra):

* LeftEyeLidExpanded(4 + 1)
* LeftEyeLidExpanded(4 + 1)
* SmilePout(4 + 1)
* MouthX(3 + 1, moves JawX subtly as well)
* TongueX(2 + 1)
* TongueSteps(3 + 1)
* PuffSuck(3+1)