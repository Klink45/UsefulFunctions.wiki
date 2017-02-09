## uf.Preload(assets)
Preloads `assets` with [ContentProvider](http://wiki.roblox.com/index.php?title=API:Class/ContentProvider). `assets` should be a table.

### Notes
* Items in the table should not just be asset IDs but also include the needed characters such as "rbxassetid://" in front of them.

* Do not try to load a table containing thousands of assets, as this function does not yield and this could potentially crash your game.

* This function should only be called client-side. Any attempts by the server will error.