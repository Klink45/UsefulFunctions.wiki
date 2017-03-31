## uf.SetToolCFrame(tool, cframe, primary)
Changes `tool`'s primary CFrame to CFrame `cframe`. Because this functions identically to ROBLOX's [SetPrimaryPartCFrame()](http://wiki.roblox.com/index.php?title=API:Class/Model/SetPrimaryPartCFrame) function, `primary` must be a part within the tool to be treated like a model's primary part.

# Notes
* Consider anchoring or setting CanCollide to true for the parts within the tool while moving it to avoid it falling through the ground.