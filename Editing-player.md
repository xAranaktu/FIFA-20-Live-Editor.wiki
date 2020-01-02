
First of all make sure that "FIFA Database tables" script is activated and pointers displays values.

![](https://i.imgur.com/cyaJmzu.png)

If "FIFA Database tables" is not activated then activate it.
If you see '??' in value for playerid, overallrating, potential etc. then enter squad hub for example and hover any player there. Values should change.

Now you have two ways to edit players in manager career mode:
- [Through GUI (recommended way)](#editing-player-through-gui)
- [Through Cheat Table](#editing-player-through-cheat-table)
 

For player career check -> [Editing player in player career mode](#editing-player-in-player-career-mode)

If you want to edit squad file check -> [Editing squad file](#editing-squad-file)

Other tutorials related to player editing:
- [Editing player age](https://github.com/xAranaktu/FIFA-20-Live-Editor/wiki/Editing-Player-Age)
- [Editing player name](https://github.com/xAranaktu/FIFA-20-Live-Editor/wiki/Editing-player-name)
- [Editing player commentary](https://github.com/xAranaktu/FIFA-20-Live-Editor/wiki/Editing-player-commentary)
- [Changing Player Head Model](https://github.com/xAranaktu/FIFA-20-Live-Editor/wiki/Changing-Player-Head-Model)

Video Tutorial:
- [HOW TO EDIT A PLAYER'S STATS, POTENTIAL AND OVERALL - by FIFER](https://youtu.be/AYzCC078xX8)



# Editing Player Through GUI
In this example I'll edit __Frenkie De Jong__ attributes.

I recommend to edit players while you are in squad hub in game.
Enter squad hub and hover Frenkie De Jong.

![](https://i.imgur.com/3WHDlT7.png)

Then in the Live Editor GUI press "Players Editor" button

![](https://i.imgur.com/ZOfdzeC.png)

New window should popup saying "Loading data..." and after a moment you should see something like this

![](https://i.imgur.com/nePLSNX.png)

If you see don't see the player that you want to edit here then try to hover the player again in squad hub and hit the refresh button in top left corner

![](https://i.imgur.com/DzFaygY.png)

Or you can also search for player by the playerid.
Enter the playerid in the input on the top bar and click on the search icon next to it.

![](https://i.imgur.com/P6qtBGP.png)

To start editing the attributes click on "Attributes" tab and edit the values

![](https://i.imgur.com/95CRYuG.png)

After you are done with editing hit the "apply changes" button to save your changes

![](https://i.imgur.com/sbLip9f.png)

To see the change in game you will need to re-enter the squad hub.

![](https://i.imgur.com/0D8W6GH.png)

Done. Your edits will be saved permanently when you will save your career.

# Editing Player Through Cheat Table
In this example I'll edit __Norberto Neto__ nationality.

I recommend to edit players while you are in squad hub in game.
Enter squad hub and hover Neto.

![](https://i.imgur.com/J9Bq77c.png)

Then verify if the player in cheat table is correct.
The most accurate way to verify is to complare the player id in cheat table with the websites like [https://sofifa.com/](https://sofifa.com/) or [https://fifatracker.net/](https://fifatracker.net/)

![](https://i.imgur.com/t0OnoLR.png)
I know it might be tedious, so the easier way is to compare things like nationality, overall rating and position. If you don't have any other 85 rated Brazilian GK in your squad then for 99% you can also be sure you are editing correct player.

Now we can start the editing process. Please, remember to not check the checkbox near attribute. It will freeze the value and the value will be applied to all players, which is probably not something that you want to see.

![](https://camo.githubusercontent.com/59208ff7def77a24c02c08067b1676dfe1742fa8/68747470733a2f2f692e696d6775722e636f6d2f5749366f6c4b322e706e67)

All you need to do to change the value is to double-click on it. New window should popup asking you to input the new value or choose a value from the list. 

![](https://i.imgur.com/UnRZV4f.png)

To see the change in game you will need to re-enter the squad hub.

![](https://i.imgur.com/rJ9cUMG.png)

And you are done. :) Your edits will be saved permanently when you will save your career.

Process is exactly the same for skill moves, potential, workrates, attributes like shooting, sprint speed etc.

# Editing player in player career mode
The editing process in player career mode is the same as in manager career mode. The problem is that game stored two copies of your player in the memory. You may have noticed that after a match your changes are reverted back which is caused because that unedited copy of the player overwrittes your edited copy of player.
The easiest fix for this is that after you have edited your player enter "Edit pro" in game.
I've showed the whole trick on [this video](https://youtu.be/ZzElrK8DU-8).

![](https://i.imgur.com/Oml7GR0.png)

And without touching anything there, press the "Advance" button.

![](https://i.imgur.com/GcCIexn.png)

Doing this will make the game to synchronize your edited copy of the player with unedited copy of the player and problem with reverting editions after a match will disappear.

Unfortunately it's not a perfect fix. It works fine for player attributes, but doesn't work for things like workrates or tattoos. The other way you may try is to edit your player before last day of the season. Some users says that it worked for them, but again, not for everyone. :(

# Editing squad file

This feature was not planned by me, but looks like it's possible to edit squad file which can be used as a base for your new careers.

To edit players in squad file you need to be outside of the career of course.
Then load the squad file you want to edit. (Customize -> Profile -> Load squad).
You can skip this step if you want to edit your current squad file (whatever it is)

![](https://i.imgur.com/psAvn3C.png)

When your squad file is loaded you can start editing players. Method is the same as in manager career mode. Find a player and edit it :) 
We don't have a squad hub here, but you can enter Customize -> Teams Sheets and find a player there. Hover him in squad editing screen and you should see his data in cheat table.
Of course you can still use the Players Editor GUI and search for player by ID.
After you have edited the player(s) enter Customize -> Profile -> Save squad.
When squad is saved you can use it when starting new career. Just make sure that your edited squad is loaded (Customize -> Profile -> Load squad) and when starting new career chose the "Use current squads" option.

![](https://i.imgur.com/R4Ib4LC.png)