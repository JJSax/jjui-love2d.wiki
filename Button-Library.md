# Example rectangle button
````lua
button = require("ui/button")
function love.load()
    local pig = love.graphics.newImage("pig.png") -- to show you can pass image
    rectangleButton = button.newRectangleButton(150, 100, 75, 50) -- New button.  x = 150, y = 100, width = 75, height = 50
    rectangleButton:setImage(pig, {"image", "hoverImage", "pressedImage"}) -- Passing image
    rectangleButton:setImage("assets/goat.png", {"selectedImage", "hoverSelectedImage", "pressedSelectedImage"}) -- Passing path to image is fine.
    rectangleButton:setOnEnter(function() print("Entering button!") end) -- print when cursor enters button boundary.
    rectangleButton:setOnRelease(function() print("Triggered!") end) -- print when released.
end

function love.update(dt)
    rectangleButton:update(dt)
end

function love.draw()
    rectangleButton:draw()
end

function love.mousepressed(x, y, button)
    rectangleButton:mousepressed(x,y,button)
end

function love.mousereleased(x, y, button)
    rectangleButton:mousereleased(x,y,button)
end
````

## Constructors
### button.newRectangleButton(l, t, w, h)
provide left position, top position, width and height ( l, t, w, h)

## Main functions
Put these in their respective love loops.  
`button.update(dt)`  
`button.draw()`  
`button.mousepressed(x, y, button)`  
`button.mousereleased(x, y, button)`  
If you have keyboard trigger keys, you'll need these.  
`button.keypressed(key)`  
`button.keyreleased(key)`  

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
   - pressedImage -- if the button is pressed, it's inherently going to be hovered.  Exclude 'hover' from the variable.
   - selectedImage
   - hoverSelectedImage -- "selected" is always the last part of the variable name, if it's selected.  Excluding what you're setting, of course.
   - pressedSelectedImage  
  
hover means your cursor is over the button.  
pressed means you're actively holding the trigger button while over the button.  If you're settings a pressed variable, exclude 'hover' from name.
selected means the button is triggered.  This will be the last part to show up in the variable name if it's selected.

To set these variable, all you need is to call it using the set functions.
```lua
button:setImage(image, {"image", "hoverImage"}) -- Second parameter is table of variable strings  
button:setText("text", {"text", "hoverText"})   

-- You don't need the second parameter if you are just setting the main variable.
button:setImage(image)

-- if you want to set all the variables of that type, the second parameter can be true.
button:setImage("pig.png")
```
## Triggers  
`button:setOnPress(func)`  
Sets what happens when you press down the button.  
`button:setOnRelease(func)`  
Sets what happens when you release the button.  By default, you have to click the button before you can release it. This prevents you from clicking outside the boundary of the button, drag into the button, release, and still trigger the release function.  
Use `button:setRequireSelfClick(false)` to disable this and allow the release to happen whether or not you originally pressed in the button. 
`button:setOnEnter(func)` Sets what happens when your cursor enters the button boundary  
`button:setOnExit(func)` Sets what happens when your cursor exits the button boundary  
  
By default, buttons aren't selectable.  Think of the previous/next buttons on your favorite music player.  When you click them, they don't change.  They just trigger.  By contrast, a selectable button is like the play/pause button.  You click it, and it toggles back and forth from the play button to the pause button.  To make your button do this, put `button:toggle()` into your trigger function.
