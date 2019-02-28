
***

**luven.init( [ screenWidth ], [ screenHeight ], [ useCamera ] )** : 

- Description
    - Initialize the Luven lib, all parameters are optional to help simplicity.
- Params
    - screenWidth : NUMBER : Positive
        - Define the screen width for Luven's light calculations.
        - love.graphics.getWidth() by default.
    - screenHeight : NUMBER : Positive
        - Define the screen height for Luven's light calculations.
        - love.graphics.getHeight() by default.
    - useCamera : BOOLEAN
        - Allow to say to Luven that he should not use it's integrated camera.

***

**luven.setAmbientLightColor( color )** : 

- Description
    - Set the ambient light color, this value can be any color. rgb values have to be between 0 and 1.
- Params
    - color : COLOR : { r, g, b, [ a ] }
        - Define the ambient light color.
        - { 0, 0, 0, 1 } by default (complete dark night).

***

**luven.update( dt )** : 

- Description
    - Nothing more to say that, just call it in your `love.update()`.
- Params
    - dt : NUMBER
        - Deltatime

***

**luven.drawBegin()** :

- Description
    - Work in pair with `luven.drawEnd()`. This call allow Luven to the camera transform and the light map.

***

**luven.drawEnd()** :

- Description
    - Call after `luven.drawBegin()`... it's better.

***

**luven.dispose()** :

- Description
    - Let the Lua garbage collector do his job and clear the light map.

***

**luven.getLightCount()** :

- Description
    - If you need to know how many lights are currently active.
- Return
    - lightCount : NUMBER

***