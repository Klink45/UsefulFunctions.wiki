# module.TagAlive(player)
"Tags" `player`'s character with a value named "`Alive`" (E.g., creates a new value in their character named "Alive").

## Usage:
Imagine creating a survival game or some other type of game where you might need to tell if a player was in a round or not. It would be easy to check their character for an Alive value rather than go through a table or something.

The best part is that since characters do not auto-refresh, once the player dies, the value is gone too!

## Example:
The following script would tag the player alive:

`uf.TagAlive(game.Players.Jimmy)`

And then we could check if they are alive by using `FindFirstChild()`:

`if game.Players.Jimmy.Character:FindFirstChild("Alive") then`

`--They are alive!`

`end`