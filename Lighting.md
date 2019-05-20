### Lighting Ramp
How light will be applied to the model. The top left side of the texture is maximum light and the bottom right is minimum light. Make sure the lighting ramp texture settings are set to clamp to avoid bugs.
***

### Shadow Strength
How much the lighting ramp will alter the material color. If 0 your material will simply take the direct lighting of your scene.
***

### Shadow Offset
Offsets the lighting ramp location.
***

### Min Brightness
The minimum brightness your material may become. Use this if you want your avatar to never go below a set brightness so you will be visible in the dark.
***

### Max Brightness
The maximum Brightness your material will achieve. Limit this if you don't want your material to get too bright.
***

### Indirect Contribution
Pushes a material into shadow. Useful when a shadow ramp never goes full dark. This allows you to maintain a more neutral color in specific situations.
***

### Additive Softness
Adjusts how softly additive lights are applied. Smooths the edge of the light.
0 = hard edge
.5 = 100% soft
***

### Additive Offset
Offsets the additive lighting edge.
***
### Attenuation
Whether or not shadows can be casted onto the material from itself and other objects.