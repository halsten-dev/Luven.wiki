
***

**luven.addNormalLight( x, y, color, power )** :

- Description
    - Add a normal light to the engine.
- Params
    - x : NUMBER
    - y : NUMBER
    - color : COLOR : { r, g, b }
    - power : NUMBER : Positive
- Return
    - lightId : NUMBER
        - Important ID to keep in a variable to be able to use others light functions.

***

**luven.addFlickeringLight( x, y, colorRange, powerRange, speedRange )** :

- Description
    - Add a flickering light to the engine.
- Params
    - x : NUMBER
    - y : NUMBER
    - colorRange : COLOR RANGE : { min = { r, g, b }, max = { r, g, b } }
        - A color range for the random system.
    - powerRange : NUMBER RANGE : { min = n, max = n }
        - A power range for the random system.
    - speedRange : NUMBER RANGE : { min = n, max = n }
        - A speed range for the random system.
- Return
    - lightId : NUMBER
        - Important ID to keep in a variable to be able to use others light functions. 

***

**luven.addFlashingLight( x, y, color, maxPower, speed )** :

- Description
    - Add a flashing light to the engine, these lights are "OneShot" so this function does not return a lightId.
- Params
    - x : NUMBER
    - y : NUMBER
    - maxPower : NUMBER : Positive
    - speed : NUMBER : Positive

***

**luven.removeLight( lightId )** :

- Description
    - When you don't need a light anymore call this function to allow the engine to recycle the light.
- Params
    - lightId : NUMBER

***

**luven.setLightPower( lightId, power )** :

- Description
    - Change the power of a light.
- Params
    - lightId : NUMBER
    - power : NUMBER

***

**luven.setLightColor( lightId, color )** :

- Description
    - Change the color of a light.
- Params
    - lightId : NUMBER
    - color : COLOR : { r, g, b }

***

**luven.setLightPosition( lightId, x, y )** : 

- Description
    - Change the position of a light.
- Params
    - lightId : NUMBER
    - x : NUMBER
    - y : NUMBER

**luven.moveLight( lightId, dx, dy )** :

- Description
    - Move a light relatively.
- Params
    - lightId : NUMBER
    - dx : NUMBER
        - Move amount on the x axis.
    - dy : NUMBER
        - Move amount on the y axis.

***

**luven.getLightPosition( lightId )** :

- Description
    - Return the position of a light.
- Params
    - lightId : NUMBER
- Return
    - x, y : NUMBER
        - Exemple : `local x, y = Luven.getLightPostition(lightId)`

***

**luven.getLightPower( lightId )** :

- Description
    - Return the current power of a light.
- Params
    - lightId : NUMBER
- Return
    - power : NUMBER

***

**luven.getLightColor( lightId )** :

- Description
    - Return the current color of a light.
- Params
    - lightId : NUMBER
- Return
    - color : COLOR : { r, g, b }

***
