## uf.GetTopParent(object)

Returns the highest parent of `object` in a service.

# Example
Assume we have hierarchy like this:

![img](http://i.imgur.com/uwxpuhy.png)

Now let's assume we call uf.GetTopParent() on "TextLabel":

`print(uf.GetTopParent(game.StarterGui.Frame.ScrollingFrame.TextLabel))`

In the output it would show:
>Frame