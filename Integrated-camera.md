# Functions

***

**luven.camera:init( x, y )** :

- Description
    - Init the integrated camera, not done automatically, very important step.
- Params
    - x : NUMBER
    - y : NUMBER

***

**luven.camera:set()** :

- Description
    - This call works in pair with `luven.camera:unset()`, this act like `luven.drawBegin()` and `luven.drawEnd()` but without the light effect, so it can be used to draw an UI at the same scale coordinate of the camera without the light interacting with it.

***

**luven.camera:unset()** :

- Description
    - Call it after `luven.camera:set()`.

***

**luven.camera:setPosition( x, y )** :

- Description
    - Name = function, set the position of the camera.
- Params
    - x : NUMBER
    - y : NUMBER

***

**luven.camera:move( dx, dy )** :

- Description
    - Allow moving relatively the camera.
- Params
    - dx : NUMBER
        - Move amount on x axis.
    - dy : NUMBER
        - Move amount on y axis.

***

**luven.camera:setRotation( dr )** :

- Description
    - Set the rotation of the camera.
- Params
    - dr : NUMBER
        - Rotation to set in radians.

***

**luven.camera:setScale( [ sx ], [ sy ] )** :

- Description
    - Set the scale factor for the camera. Parameters are optional.
- Params
    - sx : NUMBER
        - Scale on the x axis, can be given alone without _sy_. 1 by default.
    - sy : NUMBER
        - Scale on the y axis, while take the _sx_ value if absent. 1 by default.
***

**luven.camera:setShake( duration, magnitude )** :

- Description
    - Define the shake for the camera.
- Params
    - duration : NUMBER : Positive
        - Duration in seconds of the camera shake.
    - magnitude : NUMBER : Positive
        - Force of the camera shake.

***
