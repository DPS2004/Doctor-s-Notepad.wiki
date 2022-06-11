The functions on this page are available by loading the row.lua extension. It is loaded by default.

## level:getrow(index)
Returns the row at index `index` in the form of an object with functions to modify values of it.

Example:
```lua
mycoolrow = level:getrow(0) -- Get the first row in the level.
-- Now you can do stuff with it, such as
mycoolrow:movex(1, 75, 1, 'Linear')
-- to move the first row in the level.
-- The function used above will be explained later.
```

## row:setroom(beat, room)
Moves the row into the room `room` at beat `beat`. Note that `room` is 0-indexed.

Example:
```lua
mycoolrow:setroom(2, 1) -- at beat 2 mycoolrow will be moved into room 1 (second room),
mycoolrow:setroom(6, 0) -- and at beat 6 it will be moved into room 0.
```

## row:movex(beat, x, duration, ease)
Moves the row to `x`% on the x axis at beat `beat` with a duration `duration` and ease `ease`.

Example:
```lua
mycoolrow:movex(4, 75, 1, 'OutExpo') -- at beat 4, move mycoolrow's x position to 75% with a duration of 1 beat and OutExpo ease
```

## row:movey(beat, y, duration, ease)
Moves the row to `y`% on the y axis at beat `beat` with a duration `duration` and ease `ease`.

Example:
```lua
mycoolrow:movey(6, 30, 0, 'OutQuad') -- at beat 6, move mycoolrow's y position to 30% with a duration of 0 beats and OutQuad ease
```

## row:movesx(beat, x, duration, ease)
Scales the row on the x axis to `x` times its original size with a duration `duration` and ease `ease`.

Example:
```lua
mycoolrow:movesx(8, 2, 1, 'InQuint') -- at beat 8, set mycoolrow's horizontal size to 2 times its original size (equivalent to 200% in the editor) with a duration of 1 beat and InQuint ease
```

## row:movecx(beat, x, duration, ease)
Offsets the row's character from its original position by `x`% on the x axis at beat `beat` with a duration `duration` and ease `ease`.

Example:
```lua
mycoolrow:movecx(2, -5, 0.5, 'InElastic') -- at beat 2, offset the row's character by -5% (5% to the left) with a duration of 0.5 beats and InElastic ease
```