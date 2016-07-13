# Making themes
Custom themes can be easily appended to the config file by creating a section, then defining the key,value pairs for your theme, for example if I wanted to create a theme called `theme-example` then in the config file I would write:
```
[theme-example]
key = value
...
```
## Modes
#### default
Works by picking a random coordinate then moving in random directions for a specified distance
Examples:
* theme-default
* theme-night

Config keys:
* offsetBoundingBox = offsetX,offsetY <a name="offsetBoundingBox"></a>
    * Offsets the where the starting co-ordinates can come from the edges of the main image
    * Specifed as a percentage of the dimensions of the image provided, however do not put the % character there
* mode = default
* branchDist = px
    * Specifies the distance in pixels how far the line will be before deciding the next direction
* thickness = px
    * Specifies the thickness in pixels of the lines 
* branches = int
    * Specifies the amount of times a branch will pick a new direction, the 
* maxBranchTurns = int
    * Specifies the maximum amount of "turns" a branch can take, i.e how many times the branch will pick a new direction to go before a new start point is chosen
    * To ignore this option set it equal to -1
* strands = int
    * Specifies how many staring points will be made
    * This doesn't necessarily mean that there will be this many strands visible in the final image as if it is detected that the lines are going off the image then a new start point for that strand will be generated and it will carry on as normal
* colors = colour1,colour2,...
    * A comma separated list of the hexadecimal colours of the lines
    * Do not prefix the colours with the '#' character
* bg = colour
    * A hexadecimal colour code for the desired background colour
    * Much like with the colors option, do not prefix the colours with the '#' character

#### Triangles
Works by picking a random co-ordinate then making triangles in random directions that are joined together
Examples:
* theme-forest

Config-keys:
* offsetBoundingBox = offsetX,offsetY
    * [Explanation in default theme](#offsetBoundingBox)
* mode = triangles
* sideSizes = size1,size2,size3
    * Sizes of the sides of the triangles
* triangles = int
    * Amount of triangles to be made, however it is possible not all will be visible as they may overlap
* bg = color
    * A hexadecimal colour code for the desired background colour
    * Do not prefix colours with the '#' character
* colors = color1,color2,...
    * A comma seperated list of the hexadecimal colours of the triangles
    * Do not prefix with the '#' character
* joined = int
    * Specifies whether the triangles should be joined together or not
    * 0 means triangles will not be joined, 1 means triangles will be joined
