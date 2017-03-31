## uf.MoveTool(tool, vector3)
Moves `tool` to the given `Vector3` (`vector3`). This functions identically to ROBLOX's model [MoveTo()](http://wiki.roblox.com/index.php?title=API:Class/Model/MoveTo) function but is designed for tools.

# Notes
* Consider anchoring or setting CanCollide to true for the parts within the tool while moving it to avoid it falling through the ground.