While Useful Functions includes a variety of useful GUI elements for your use throughout games, you might find that you want them to stand out or match the look of your game more. Luckily, Useful Functions 4 and up allow such changes to the GUIs to be made!

### Contents:
[The System Folder](https://github.com/Klink45/UsefulFunctions/wiki/How-To%3A-Change-the-Look-and-Behavior-of-GUIs./_edit#the-system-folder)

[Why Your GUI Changes Don't Save](https://github.com/Klink45/UsefulFunctions/wiki/How-To%3A-Change-the-Look-and-Behavior-of-GUIs./_edit#why-your-gui-changes-dont-save)

[Disabling System Updates](https://github.com/Klink45/UsefulFunctions/wiki/How-To%3A-Change-the-Look-and-Behavior-of-GUIs./_edit#disabling-system-updates)

[Making Sure Your GUIs Don't Break](https://github.com/Klink45/UsefulFunctions/wiki/How-To%3A-Change-the-Look-and-Behavior-of-GUIs./_edit#making-sure-your-guis-dont-break)

[Caveats](https://github.com/Klink45/UsefulFunctions/wiki/How-To%3A-Change-the-Look-and-Behavior-of-GUIs./_edit#caveats)

## The System Folder
All of the GUI elements Useful Functions uses are stored in a folder within its module script. Accessing them is really simple, just insert Useful Functions, view the explorer, and go to ReplicatedStorage > UsefulFunctions > Module > System. You may then change the elements how you please (See: [Making Sure Your GUIs Don't Break](https://github.com/Klink45/UsefulFunctions/wiki/_new#making-sure-your-guis-dont-break))

##  Why Your GUI Changes Don't Save
You might have already tried changing your GUI elements by diving into the module's system folder. After making your changes, you were pleased to see that everything was working! Then, you decided to update your game's Useful Functions and all your modifications were lost. Why is this so?

The reason is simple: When the plugin updates your game, any detected modules are overwritten with a new one. This includes everything within your system folder, too. While this can be beneficial, it can also be annoying. Is there a way to counter this behavior? Yes.

## Disabling System Updates
I'd just like to make it clear. You're not going to _totally_ disable updates to the system folder, just updates to old elements in there. Thus you can still get new items by updating, but no changes will be made to anything already in the System folder.

Disabling system updates is easy. Assuming you have the module installed in your place, go to ReplicatedStorage > Useful Functions > Module and then look for a value called "ResetSystem". You'll see that by default it's set to `true`. Make it `false` and you're done.

![img](http://i.imgur.com/yrlRdTl.png)

## Making Sure Your GUIs Don't Break
Before you go have a field-day modifying GUIs, keep in mind you cannot change everything. It is recommended that you do not change the position or size of the elements, as these will be handled by the module (You can change the positions and sizes of anything inside of the main frames usually, though). You probably don't want to mess around with any scripts in there either, as they also could totally break your module should you change them in the wrong place.

You might be wondering, "if I can't change the positions of the items, how can I see them to edit them?" This is a valid question. My solution is to drag them into StarterGui, COPY THE POSITION OF THE MAIN FRAME/OTHER ELEMENT INTO A PROGRAM LIKE NOTEPAD, make my changes, then move it back to the position I had copied. You can do whatever works for you though.

To add scripts, I recommend writing in a local script, disabling it, and dragging it into the item's Main folder. This will prevent any unexpected behavior.

![img](http://i.imgur.com/8KUKuYo.png)

## Caveats
While disabling system updates is a great way to save changes made to your GUIs, keep in mind that there are a few problems with doing so:

* You will not receive any system updates for old elements. This can be risky, as should an update include a critical fix or solve a problem with an element you will miss out on it. New elements will still be added should you update, though.

* You cannot change the behavior or look of elements too much. As already mentioned, you shouldn't change the main frame's size or position properties and you probably shouldn't mess with the scripts already in the elements.

* Should a big update to Useful Functions come, it is possible your elements will be overwritten. This will more than likely be specified though, and shouldn't happen often if at all.