# Welcome to the jjui-love2d wiki!
My goal for this library collection was to make things simple to use, but offer great flexibility with how it functions.  

Example rectangle button code.
```lua
button = require("ui/button")
function love.load()
    local pig = love.graphics.newImage("pig.png") -- to show you can pass image
    rectangleButton = button.newRectangleButton(150, 100, 75, 50) -- New button.  x = 150, y = 100, width = 75, height = 50
    rectangleButton:setImage(pig, {"image", "hoverImage", "pressedImage"}) -- Passing image
    rectangleButton:setImage("assets/goat.png", {"selectedImage", "hoverSelectedImage", "pressedSelectedImage"}) -- Passing path to image is fine.
    function rectangleButton:setOnEnter()
        -- do stuff
    end
    function rectangleButton:onRelease() -- print when cursor enters button boundary.
        print("Entering button!")
    end
    function rectangleButton:setOnEnter() -- print when released.
        print("Triggered!")
    end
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
```

Just like that, you have a functioning button! Easy enough, right?