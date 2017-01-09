# uf.MessageBoxYN(player, text, color)
Displays a "message box" to player with a text matching text. `color` is the `Color3` that the box should be and can be `nil`. The only difference between this and the [MessageBox()](https://github.com/Klink45/UsefulFunctions/wiki/MessageBox) function is that this waits for `player` to specify `true` (Yes) or `false` (No) and returns the answer.

## Notes:
* Consider calling this from a local script or as a [coroutine](http://wiki.roblox.com/index.php?title=Global_namespace/Coroutine_manipulation), as it will cause the script using it to yield until `player` responds.

## Example:
The following would print "Yay" if the user hit yes:

`local rumble = uf.MessageBoxYN(game.Players.Johnny, "Are you ready to rumble?")'

`if rumble == true then`

`print("Yay")`

`end`

![Example Mbyn](http://i.imgur.com/eu7oKa2.png)

