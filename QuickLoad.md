# uf.QuickLoad(model, shouldwait, newparent, returnmodel)
Quickly loads `model` to `newparent`. `shouldwait` is a bool deciding whether or not `wait()` will be called between each loaded section and `returnmodel` specifies whether or not the loaded model should be returned.

# Usage:
Imagine you want to load a map. You would, theoretically, clone the map from someplace like `ServerStorage` or `ReplicatedStorage` and then load the clone into `Workspace`. While this method _technically_ works, it does have one side-effect: It creates a massive lag spike until the model has loaded.

This might not be the case with smaller items, but on most maps of decent size there will almost always be a lag spike if you use this method. Why? The answer is because you're trying to parent hundreds, maybe even thousands, of parts to `Workspace` at the same time. This means the server **and** the clients all must get set up for this whole model, all at once. That setup can be a pretty intensive process.

Luckily, there is a solution: _Not_ loading the whole model at once. If we load the model one piece at a time, the clients and server will only have to worry about loading that stuff one at a time, meaning you'll get the map much faster than if you would have tried loading everything at once.

How would you do that though? The answer is a [for](http://wiki.roblox.com/index.php?title=Loops#For) loop. We would grab a table of the object's children and load it: 

`for i,v in pairs(model:GetChildren()) do`

`v:Clone().Parent = game.Workspace`

`end`

The `QuickLoad()` function is just a way of condensing that into one line, so that you don't have to worry about manually doing things. For loading a whole map, you'd have to first declare the new map, clone the original (or clone everything in the original), put it all into the new model, and then (if needed) wait between each loop. If you think this sounds like a pain to write, it is.

Luckily, we can do all of that quite simply on one line like this:

`local map = uf.QuickLoad(randommap, false, game.Workspace, true)`

I don't know about you, but I'd much rather use that than load a whole map by hand.