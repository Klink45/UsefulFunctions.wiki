# **DEPRECATED IN FAVOR OF [GetCharacterAppearanceAsync()](http://wiki.roblox.com/index.php?title=API:Class/Players/GetCharacterAppearanceAsync). DO NOT USE THIS FOR NEW WORK**

# uf.DressNPCById(model, id)
Dresses `model` up to match the ROBLOX player with a UserID matching `id`.

**This is an experimental function. It could break without notice.**

## Notes:
* Despite the function name, `model` can be an NPC, player, or other type so long as a `Humanoid` instance is inside it.
* This function should be called **when the game loads/before gameplay** as it respawns the first player in the game to get the character look. This means that if you were calling this constantly, your players would respawn constantly.
* Because assets can load slowly, it is possible for the function to not get all of the clothing a certain player wears.