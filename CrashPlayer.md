# uf.CrashPlayer(player)
Crashes `player` by injecting a [while](http://wiki.roblox.com/index.php?title=Loops#While) loop with no yield to their PlayerGui.

## Notes:
* This should be called on a `Player` instance from the server.
* Crashing people is a controversial topic. When possible, use the `Kick()` function ROBLOX supplies to ban players from the game.
* Currently does not work with FE.