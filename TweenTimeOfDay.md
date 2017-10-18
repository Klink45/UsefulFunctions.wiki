# DEPRECATED IN FAVOR OF [TweenService](http://wiki.roblox.com/index.php?title=API:Class/TweenService). DO NOT USE THIS FOR NEW WORK.
# module.TweenTimeOfDay(string, double, double)

Tweens the time of day to `string`. The first `double` is the amount of time it should take before adding the second `double` to `MinutesAfterMidnight`.

## Example:
Let's assume you want to make the sun smoothly transition from its current position. This is precisely what `TweenTimeOfDay` would be useful for. The following script would tween the time of day to `12:00:00`, would wait a tenth of a second between each tween, and would add `1` to `MinutesAfterMidnight`:

`
uf.TweenTimeOfDay("12:00:00", .1, 1)
`