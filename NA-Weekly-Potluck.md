The potluck is a community map sharing event held weekly and hosted by the North America Trackmania Discord.
The basic idea is that any discord member can post the link to a TMX trackpage in the `#weekly-track-potluck` discord channel during the week, and it will be added to be played at the next potluck.

# Hosting the Potluck

* Admin access to the `#weekly-track-potluck` discord channel
* Write access to the potluck spreadsheet
* Admin access on the potluck trackmania server, and the server running with PyPlanet


## 1. Filling out the Spreadsheet

The first step is to take the tracks submitted on the `#weekly-track-potluck` discord channel and enter them into the spreadsheet.

> If you dont have the spreadsheet and need it ask an admin to PM you.

> Tracks should be accepted up until 30 minutes before the event start time. It is not often the case that last minute submissions come in so its usually fine to start filling in the spreadsheet an hour or two in advance.

The entire purpose of the spreadsheet is to create both the maplist announcement as well as the single entry Pyplanet command to add and juke all maps from TMX.

The **Green** colored cells are for data entry while the **Purple** colored cells are formulas and should not be modified.

Start by updating the **Event Date** in cell `B7` to the date of the event on the "Dashboard" sheet. (Most likely today's date). Then swap to "MapsEntry" sheet and begin entering maps from discord by filling in the **Event Date** field in Column `B` and **ID** in Column `D`.

> It is recommended to leave **Map Order** empty for your maps until they have all been entered.

As you enter TMX IDs in column `D` columns `E-G` will look up the map information using TMX API. As a courtesy to TMX please copy and 'paste as values' (Ctrl+Shift+V) over those fields to replace the API request formula with the data after it finishes looking up the information. Otherwise that particular formula will continue to ping the TMX API every hour.

Once all the track IDs are entered, enter a map order for each map starting at 1 and counting up. 1 is the track which will be played first. Do not use the same order number for any two tracks, and try to space out tracks from the same author. Ordering is really up to you!

## 2. Making the Discord Annoucement

With all the maps entered in the spreadsheet, go back to discord and delete all the track posts in the channel `#weekly-track-potluck`. There should only remain 3 posts:

  * The header post
  * The maplist from previous week
  * The ping message from previous week.

Delete the ping message from the previous week.

Delete the maplist message from previous week.

From the  "Dashboard" sheet, copy the contents of Cell `D7`, and post it in the `#weekly-track-potluck` channel below the header post.

Then below that post a ping message letting everyone know that the event will be starting soon. You can use the below as a template of the ping message:
```
@here The maplist for this evening's potluck is posted above! See you on the "Potluck" server in the North America Club in <time-until-start> minutes :sunglasses:
```

## 3. Checking the Server Settings

Usually hop onto the server about at least 15-30 minutes early so the settings can be verified.

The first setting to check is whether callvoting is disabled. This will prevent people from doing restart, replay, skip, or extend callvotes while the event is going.

![Pyplanet Admin Panel - Pyplanet Settings](./img/pyplanet-admin-panel-pyplanet-settings.png)

Go to the PyPlanet Settings from the admin panel at the bottom of your screen. Then locate the setting called "Disable Callvoting".

![Pyplanet Settings Page 2](./img/pyplanet-settings-page2-disable-callvoting.png)

A value of `False` will leave callvoting enabled, so for the event we want to set its value to `True` which can be done by clicking on the Value in this table and switching it to `True`.

The next setting to check is the map time limit. Go back to the Pyplanet admin panel and open the game settings.

![Pyplanet Admin Panel - Game Settings](./img/pyplanet-admin-panel-game-settings.png)

Then locate the setting for `S_TimeLimit`:

![Pyplanet Game Settings Page 1](./img/pyplanet-game-settings-page1-timelimit.png)

For this event we want the time limit to be 360 seconds (= 6 minutes) so the setting is correct in the screenshot. If the time limit was not correct you could change it by clicking on the value and typing the value you want into the dialog that appears.

## 4. Running the Event

### Confirm the Race Matchsettings

Confirm that the previous potluck swapped back to the normal TA match settings with the following command:
```
//rml lobby.txt
```

Then watch the clock and on the map before the start of the event, go to the "Dashboard" sheet in the google sheet document and copy the map add command from **Race Cmd** (Cell `F7`). Paste it into game chat and press enter. After a few seconds all the race maps will be downloaded and juked in correct order from TMX!

### Follow along using the Dashboard

As the event continues, you can follow along with the maps that have been played using the checkboxes on the "Dashboard" and copy-paste the "Ingame Post" at the start of each map.

Keep an eye out for the last race map because when that comes up you will need to run some commands to swap into Royal mode! See those details in the next section.

### Swapping into Royal mode

When the last race map is being played use the following command to switch the next match settings into Royal TA:
```
//rml royal.txt
```

> It's recommended that you open the Pyplanet matchsettings menu after switching to Royal TA to check that the match length is still six minutes (360 seconds).

Then immediately go to the "Dashboard" and copy the **Royal Cmd** in Cell `H7` to add all the royal maps to be played next.

### Finishing up

On the final Royal map, enter the following command to switch the match settings back to normal TA:
```
//rml lobby.txt
```

# Miscellaneous Information

The following is the source text of the header post in `#weekly-track-potluck`
```
**WEEKLY TRACK POTLUCK :cooking:**

By now, most people interested in the campaign have hunted their author medals. With that in mind, the campaign hunt evening event is transforming into the *weekly track potluck*! Bring your map, a friend's map, a campaign map, or just come to enjoy playing some new and different tracks!

**Rules**
:arrow_forward: Propose a map for the potluck by posting a link to the TMX trackpage below.
:arrow_forward: Each user is limited to two map suggestions.
:arrow_forward: Submissions will be closed 30 minutes before start time and the list of accepted maps will be posted.

**Time**
:clock5: Fridays at 5pm PST / 8pm EST (https://www.starts-at.com/event/6577878196)

**FAQ**
*What kind of maps can I suggest?*
> Any track which is **uploaded to TMX** and is not marked as hidden. This includes but is not limited to:
> - Maps by you (released or beta)
> - Maps by your friends
> - An underrated track you played and would like to share
> - A silly or meme track that you think people might get a chuckle from
> - Official Nadeo campaign maps

*In what mode will the maps be played?*
> Each map will be played in **Time Attack** with a **6 minute time limit**.

**:warning: This channel is highly moderated. Post only track links in this channel! Discussion should be conducted in #general and will otherwise be deleted.**
```