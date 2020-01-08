The purpose of this article is to record all of the versions of Useful Functions, so if you find you're using a version that is outdated or want to see new features added it is easy.

This page will be updated each time Useful Functions is.

# 5.2.9 (1/7/2020)
First update of the decade! Surprisingly, it's been almost a year since I've touched this module. I guess it's working out pretty good.

New features: Added [GetRandomInPart()](https://github.com/Klink45/UsefulFunctions/wiki/GetRandomInPart) function.

Fixes/Improvements: [Region3FromPart()](https://github.com/Klink45/UsefulFunctions/wiki/Region3FromPart) now supports rotated parts. All UI objects now have their BorderRadius set to 0 for easier editing and aesthetic reasons. The plugin no longer uses WaitForChild() to get the module in new scripts, enabling autocomplete in the script editor for functions. Also, the plugin no longer overrides default scripts to require the module if no module is in the place being edited.

# 5.2.8 (4/29/2019)
Fixes/Improvements: Fixed some functions I broke when optimizing (oof).

# 5.2.7 (4/15/2019)
New features: Added [Region3SurroundPoint()](https://github.com/Klink45/UsefulFunctions/wiki/Region3SurroundPoint), [ConvertSecsToMins()](https://github.com/Klink45/UsefulFunctions/wiki/ConvertSecsToMins), [IsHintVisible()](https://github.com/Klink45/UsefulFunctions/wiki/IsHintVisible), and [IsNotificationVisible()](https://github.com/Klink45/UsefulFunctions/wiki/IsNotificationVisible) functions.

Fixes/Improvements: Many functions (especially table-related ones) have been optimized. Useful Functions UI elements now clean up themselves. Newly-added scripts are now selected. Deprecated functions' wiki page titles are now striked through to prevent confusion.

Deprecations/Removals: Deprecated GetVersion(), TweenCenter(), TweenOut(), and ConvertSecsToMinutes(). **Starting now I will begin completely removing deprecated functions after a few months.** The module is getting too bloated.

# 5.1.6 (3/12/2019)
Fixes/Improvements: Various fixes to functions. Notably fixed memory leak with [AddDB()](https://github.com/Klink45/UsefulFunctions/wiki/AddDB) and fixed automatically requiring the module in new scripts. This page now has "✔" to distinguish it instead of the number "1".

# 5.1.5 (12/7/2018)
New features: Added [IsMessageBoxVisible()](https://github.com/Klink45/UsefulFunctions/wiki/IsMessageBoxVisible) function.

Fixes/Improvements: [MessageBoxTextBox()](https://github.com/Klink45/UsefulFunctions/wiki/MessageBoxTextBox) will no longer reset the message box color if no color argument is given. Instead, it will keep the original color set by the developer.

# 5.0.4 (9/14/2018)
New features: Added [SetGUITransparency()](https://github.com/Klink45/UsefulFunctions/wiki/SetGUITransparency) function.

# 5.0.3 (8/16/2018)
New features: Added [SetBodyColors()](https://github.com/Klink45/UsefulFunctions/wiki/SetBodyColors) function.

Fixes/Improvements: Changed the update alert text for the plugin.

# 5.0.2 (5/8/2018)
New features: Added [Region3FromPart()](https://github.com/Klink45/UsefulFunctions/wiki/Region3FromPart) function.

Fixes/Improvements: The module require code is now automatically inserted into all new scripts that would otherwise say "Hello, world!". There's no need to use the plugin panel to add a script requiring the module into the game now, and it should improve overall development time for those using the module a bit.

# 5.0.1 (3/25/2018)
New features: No new features, but I'm keeping the date I updated the plugin here from now on. I also added the dates I updated the plugin from what was logged to previous notes.

Deprecations/Removals: Deprecated RandomActualUser() and DressNPCById() functions.

Fixes/Improvements: If you call a GUI function without a Color3 argument, the module no longer assumes you want the Color3 to be the default. Instead, it does not mess with the color of your object at all. New scripts inserted no longer supply a link to the version change log since the actual module in the game could be a different version than it says. Also fixed WalkTo() function.

# 5.0.0 (10/18/2017)
New features: Added [WalkTo()](https://github.com/Klink45/UsefulFunctions/wiki/WalkTo) function.

Deprectations/Removals: Deprecated TweenTimeOfDay(), HasChildren(), GetAllChildren(), PunishPlayer(), and UnpunishPlayer() functions.

Fixes/Improvements: All module GUIs now scale with the screen size so your UI will look the same across all devices, DressChar() has been improved to pick up all faces in a humanoid, new tools for module devs to use ;)

**NOTE: As of this version, a new script is inserted into ServerScriptService upon module installation called "ModuleRunner". This script allows some functions that would only work on the server be called on the client so that they are compatible outside experimental mode.**

# 4.0.0 (6/18/2017)
New features: Added [GetTopParent()](https://github.com/Klink45/UsefulFunctions/wiki/GetTopParent), [GetServiceParent()](https://github.com/Klink45/UsefulFunctions/wiki/GetServiceParent), [TweenCenter()](https://github.com/Klink45/UsefulFunctions/wiki/TweenCenter), [TweenOut()](https://github.com/Klink45/UsefulFunctions/wiki/TweenOut), [AddDB()](https://github.com/Klink45/UsefulFunctions/wiki/AddDB), [RemoveDB()](https://github.com/Klink45/UsefulFunctions/wiki/RemoveDB), [IsDB()](https://github.com/Klink45/UsefulFunctions/wiki/IsDB), [Increment()](https://github.com/Klink45/UsefulFunctions/wiki/Increment), and [IsBrickColor()](https://github.com/Klink45/UsefulFunctions/wiki/IsBrickColor) functions. Useful Functions is also now usable in plugins (documentation on that soon) and has a new redesigned UI. It'll also now alert you when you need to update your place's module.

Deprecations/Removals: Deprecated the [Alphabet()](https://github.com/Klink45/UsefulFunctions/wiki/Alphabet), [CrashPlayer()](https://github.com/Klink45/UsefulFunctions/wiki/CrashPlayer) and [RoundSquare()](https://github.com/Klink45/UsefulFunctions/wiki/RoundSquare) functions. I will be deprecating more functions soon to prevent API bloat.

# 3.6.4 (3/31/2017)
New features: Added [MoveTool()](https://github.com/Klink45/UsefulFunctions/wiki/MoveTool) and [SetToolCFrame()](https://github.com/Klink45/UsefulFunctions/wiki/SetToolCFrame) functions.

# 3.5.4 (3/24/2017)
New features: Added [InTable()](https://github.com/Klink45/UsefulFunctions/wiki/InTable) function.

Fixes/Improvements: The [DressHum()](https://github.com/Klink45/UsefulFunctions/wiki/DressHum) function now supports R15. Deprecated the [GetFaces()](https://github.com/Klink45/UsefulFunctions/wiki/GetFaces) function.

# 3.4.3 (3/17/2017)
New features: Added [ImageBoxYN()](https://github.com/Klink45/UsefulFunctions/wiki/ImageBoxYN), [NotifyYN()](https://github.com/Klink45/UsefulFunctions/wiki/NotifyYN), and [Weld()](https://github.com/Klink45/UsefulFunctions/wiki/Weld) functions.

Fixes/Improvements: [Message()](https://github.com/Klink45/UsefulFunctions/wiki/Message) function GUI now fills up the whole screen and has [TextScaled](http://wiki.roblox.com/index.php?title=API:Class/TextLabel/TextScaled) set to true if on a mobile device, fixes for the [MessageBoxYN()](https://github.com/Klink45/UsefulFunctions/wiki/MessageBoxYN) function on the client.

# 3.3.2 (2/9/2017)
New features: Added [Preload()](https://github.com/Klink45/UsefulFunctions/wiki/Preload) and [ConvertSecsToMinutes()](https://github.com/Klink45/UsefulFunctions/wiki/ConvertSecsToMinutes) functions.

Fixes/Improvements: This page now has "(1)" in front of it so it always is displayed on top of the wiki pages.

**EDIT:** The Useful Functions plugin also now has a picture!

**EDIT #2:** The Notifications GUI has been revamped. Expect more GUI changes soon.

# 3.2.2 (2016)
New features: Added [MessageBoxTextBox()](https://github.com/Klink45/UsefulFunctions/wiki/MessageBoxTextBox) function.

Fixes/Improvements: The [LoadingSign()](https://github.com/Klink45/UsefulFunctions/wiki/LoadingSign) function now has an argument for the parent the sign should be given to. Upon install, module now overwrites the `EventsLocal` script instead of adding a new one to `StarterPlayerScripts`.

# 3.2.1 (2016)
New features: Added [HotColors() and ColdColors()](https://github.com/Klink45/UsefulFunctions/wiki/HotColors-and-ColdColors) functions as well as the [LoadingSign()](https://github.com/Klink45/UsefulFunctions/wiki/LoadingSign) function.

Fixes/Improvements: GUI systems now use standard Events rather than RemoteEvents, so now clients can really call them!

# 3.1.1 (2016)
New features: Added [Alphabet()](https://github.com/Klink45/UsefulFunctions/wiki/Alphabet), [IsPlayer()](https://github.com/Klink45/UsefulFunctions/wiki/IsPlayer), [GetCharParts()](https://github.com/Klink45/UsefulFunctions/wiki/GetCharParts), [GetChildrenByClass()](https://github.com/Klink45/UsefulFunctions/wiki/GetChildrenByClass), and [GetVersion()](https://github.com/Klink45/UsefulFunctions/wiki/GetVersion) functions.

Fixes/Improvements: Anything involving clients (Such as UI) can now be called by clients.

Deprecations/Removals: Deprecated [DressNPCById()](https://github.com/Klink45/UsefulFunctions/wiki/DressNPCById).

# 3.0.0 (2016)
New features: Totally rewrote the module, plugin, and (most) of the functions. Added [RoundSquare()](https://github.com/Klink45/UsefulFunctions/wiki/RoundSquare) function.

Fixes/Improvements: Module is now fully compatible with [FilteringEnabled](http://wiki.roblox.com/index.php?title=Client-Server_Model_and_FilteringEnabled), various functions have been improved for performance, all UI elements have been updated whether visibly or under-the-hood, the module script has been renamed from "ModuleScript" to "UsefulFunctions" to prevent possible collisions with other scripts, and the plugin has been totally rewritten.

Deprecations/Removals: Deprecated Fire(), ServerGetLocalPlayer(), GenerateUsername(), and Copy() functions (These functions are not documented except in the legacy modules' documentation). Module is now stored in ReplicatedStorage so there is no need for two separate modules in the game anymore (Client and server modules).

# 2.0.0 (2016)
New features: Added plugin support for module.