## uf.LoadingSign(plr, position, size, parent)
Returns a rotating `ImageLabel` that looks like a loading sign to `plr`'s `PlayerGui`. `plr` is the `Player` who the GUI should be displayed to, while `position` and `size` are `UDim2`s that correspond with GUI properties of the same name. `parent` is the parent it should be added to.

### Notes
* This function can only be called by the client or it will error.
* The `parent` argument should be an actual `ScreenGui` object, not something like `PlayerGui`.