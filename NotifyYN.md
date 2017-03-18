## uf.NotifyYN(player, text, timein, timeout, color)
Displays a [notification](https://github.com/Klink45/UsefulFunctions/wiki/Notify) to `player`, but with yes or no buttons. Returns true or false depending on which one is clicked. All arguments are the same as the normal Notify function.

### Notes
* `timeout` defaults to [math.huge()](http://wiki.roblox.com/index.php?title=Global_namespace/Mathematical_functions#math.huge) for this function.
* Notification closes once the user chooses yes or no or once `timeout` is reached.