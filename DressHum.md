# module.DressHum(instance, table)
Dresses up any model (`instance`) containing a `Humanoid` with clothes from `table`.

### Warning: This will clear any clothes from `instance` when called.
### Warning 2: This will only work if the model's `Humanoid` object is named "Humanoid".
### Warning 3: Any decals found in `table` will replace the model's face if the module detects one.

# Example:

The following script would dress up the NPC with clothes in `Workspace`:

`
uf.DressHum(game.Workspace.NPC, {game.Workspace.Accessory, game.Workspace.Shirt, game.Workspace.Pants})
`