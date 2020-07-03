## Constructors
### button.newRectangleButton(l,t,w,h)
provide left position, top position, width and height (l,t,w,h)

## Main functions
Put these in their respective love loops.
### button.update(dt)
### button.draw()
### button.mousepressed()
### button.mousereleased()

## Common Functions
The variable naming structure is designed to be predictable.  There are 6 states the button can be in.
It's default state.  Once you know this, the rest will fall into place.  You can always look into the constructor to find the variable too as a reference.
  These options are:  
   - text  
   - textColor  
   - textBackgroundColor
   - textBackgroundBuffer
   - image
   - buttonColor
   - outlineColor
   - outlineWidth  
  
The rest will end with the same variable, only with camel case applied.  For the rest, I will use image as examples.  
   - image -- not capitalized since it starts the variable name.
   - hoverImage -- hoverTextColor etc..  Notice that now "Image" is capitalized since it's not the start of the variable name.
   - pressedImage -- if the button is pressed, it's inherently going to be hovered.  Excluding 'hover' from variable.
   - selectedImage
   - hoverSelectedImage -- "selected" is always the last part of the variable name, if it's selected.  Excluding what you're setting, of course.
   - pressedSelectedImage

To set these variable, all you need is to call it using the set functions.
```lua
button:setImage(image, {"image", "hoverImage"})  
button:hoverImage(image, {"image", "hoverImage"})  
button:pressedImage(image, {"image", "hoverImage"})  
button:selectedImage(image, {"image", "hoverImage"})  
button:hoverSelectedImage(image, {"image", "hoverImage"})  
button:pressedSelectedImage(image, {"image", "hoverImage"})  

-- You don't need the second parameter if you are just setting the main variable.
button:setImage(image)

-- if you want to set all the variables of that type, second parameter can be true.
button:setImage("pig.png")
```
