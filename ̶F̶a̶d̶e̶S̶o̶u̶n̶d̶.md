# DEPRECATED IN FAVOR OF [TweenService](https://developer.roblox.com/api-reference/class/TweenService). DO NOT USE THIS FOR NEW WORK.
# uf.FadeSound(sound, increment, waittime, stop)
Makes `sound` fade out. `increment` is a number representing how much the volume should lower each fade, `waittime` is how long to wait between the fade, and `stop` is whether or not `sound` should stop once the fade is done. All arguments can be `nil` except for `sound`.

## Usage:
By default, stopping a sound on ROBLOX will make it cut off abruptly. This can be annoying and hard on the ears. This function "smoothly" stops the sound so that it sounds more natural.

## Notes:
* This can only be called on a `Sound` instance.
* If the last three arguments are `nil`, they will be replaced with `.1`, `.1`, and `true`. Meaning your sound will fade out at a rate of `Sound.Volume - .1` every tenth of a second and will be stopped once the fade has ended.