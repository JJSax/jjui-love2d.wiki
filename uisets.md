# What is it?
uisets is very simple and straightforward.  It's purpose is to make the clutter easier to manage.  Imagine you have a complicated ui with lots of elements that don't make sense to be put into a simple loop.  You can make a uiset to manage all of these together with one call per LOVE2D function.  Any time you have multiple ui elements, whether it be a button, or slider or textbox, you can add that element to a uiset and call draw once instead of multiple times.   If you have multiple buttons always drawn together, a uiset will be your friend.

# How to use it.
Again, it's super simple to use.

```lua
Ui = require "ui" -- for full jjui package.
function love.load()
  uiset = Ui.newSet() -- Create the uiset

  slider = Ui.newSlider(50, 50, "left", 150) -- this could be any jjui element
  uiset:add(slider) -- it's added!

  button = Ui.newRectangleButton(50, 75, 70, 50)
  uiset:add(button) -- to show you only need to call the rest of the LOVE2D functions once.
end

function love.update(dt)
  uiset:update(dt) -- no need to call them individually.
end

function love.draw()
  uiset:draw()
end
```

If you don't have any element that uses a love method (i.e. love.update / love.draw) you don't need to call that uiset element.

```lua 
-- To remove an object from the uiset
uiset:remove(object) 
```