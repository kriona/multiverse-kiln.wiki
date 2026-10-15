This document describes the UI + game structure for the Multiverse Kiln.

# Pages
## Home
Lists all universes. In the beginning there will only be a few, but in the future there may be thousands, so we should be forward-thinking about the UI (even if advanced search filters don't exist yet). Each universe should show name, 1-sentence description, and ruleset. Shows a button for [Create Universe](#create-universe). 

Selecting a universe to join will show you a modal overview for the universe. The modal will list all details about the universe. There will be an [Enter Universe](#enter-universe) button.

## About
Free text. There will be many of these pages (like an FAQ or Help).

## Login
You select a login provider like Google or Discord, or you can make a local account. Local logins are based on email, not username (but email can be changed).

## Register local account
Enter an email, it sends you a code, enter the code to create an account / set your password. Recommend the user use a password manager, link to a couple prominent ones. Emails you when you have a new account. Optional - set up 2FA now.

## Forgot your password
Enter an email, it sends you a code, enter the code to change your password. Emails you when the password is changed. 
- For generating codes, check the MGHA plugin to see how it was done there.
- Things to watch out for
	- code is generated securely
	- code is valid for ~15 minutes
	- code character set is complex enough
	- max # of guesses per code
	- guesses are rate limited
	- should the length of the code increase the more times you request a code?
	- ReCAPTCHA to keep an account from getting locked?

## Profile edit
Everything is optional.
- photo (200px square, shown as a circle)
- email, with a change email button for local accounts. Enter an email, it sends you a code, enter the code to change your email. Email both addresses letting them know that the email has changed.
- if a local account, a change password button. Emails you when the password is changed. 
- Optional - set up 2FA 
- name
- pronouns
- location / time zone
- link to socials (Discord, Facebook, Insta, TikTok)
- "show my characters", checked by default. if unchecked, a "other players in your group will always be able to see a link to your profile, even if your character isn't shown on your profile".
- a list of your characters, grouped by universe
	- if "show my characters" is unchecked, show checkbox next to individual characters for "visible".
	- clicking on a character will show a modal dialog with their character sheet and a [Enter Universe](#enter-universe) button.

## Profile view

## Enter Universe
If you have not created a character, you will go to the [lobby](#lobby).

If you have created a character, you will go to where your most recently played character is (either the lobby or the game itself)

## Lobby
The lobby runs the game engine. It will be a small area where many people (more than the standard 6 limit) can connect and chat.
- Some rules will be similar to the game itself - the graphic tile set, you can move around the space, you can enter houses.
- Some rules will be different - you cannot use items, time passes based on lobby settings and not game settings (it's not turn-based).
- There will be a button for [Create Character](#create-character). You can create multiple characters.
- There will be a chat. You chat as your character.
- If you have not created a character, you will use a ghost icon and nobody can see you. You can walk around the space. Chat will be disabled. The [Create Character](#create-character) button should be more prominent.
- If you have created a character, chat will be enabled. You will move about the space as your character. You can switch characters at any time.
- You may create up to 20 characters per universe.
- If you have a character selected, a [Create Group](#create-group) button will be enabled.

### Cross-universe play
If a universe allows it, and you are in the universe's lobby, you may enter a portal room that lets you jump universes. Your art style is retained from your home universe. Your name will be "[Name] of [Universe]" and "of [Universe]" should be styled italic / slightly darker than the rest of the text it displays with.

## Create Character
Based entirely on the universe's ruleset.

## Create Group
This shows you a landing page for your new group. It explains that you are the "anchor being" for this universe, and that game is centered around you. If you leave, the group is disbanded and your progress is lost.

You can give the group a name and an optional password. 

There's a "Invite" button that opens a modal dialog.
- You can pick a user and send them an invite in a private message.
- You can create a link with the following options:
	- single use or multi-use
	- valid for 1 day, 1 week, indefinite
	- there will be a "Copy Link" button

## Messages
You can send messages to other users (or yourself).

Needs security / privacy features.

## Create Eniverse
This is a modal dialog on the home page that asks for some basic info before creating a universe. These fields will be identical to the ones on the [Edit Universe](#edit-universe) page.
- name
- 1-sentence description
Creating a universe
- creates a default zone and sets it as the starting zone for all races

# Edit Universe
This lets you change anything about a universe. It will be a whole suite of tools unrelated to playing the game.
- name
- logo
- banner image
- 1-sentence description
- long description, written in markdown
- dropdown for "Stage"
	- `in the beginning` (aka still being created)
	- `prologue` (open for beta testers)
	- `let there be light` (aka ready for people to join)
	- `end of time` (retired, nobody can play)
- a dropdown for ruleset - no default, the only option for now is Pathfinder 1E
- a dropdown for "passage of time"
	- `flows normally` (based on character actions)
	- `always dawn`
	- `always noon`
	- `always dusk`
	- `always midnight`
- Tabs:
	- [Ruleset](#tab-ruleset)
	- [Lobby](#tab-lobby)
	- [Characters](#tab-characters)
	- [Tilesets](#tab-tileset)
	- [Zones](#tab-zones)
	- [Items](#tab-items)
	- [Connect to the Multiverse](#tab-connect-to-the-multiverse)

## Tab: Ruleset
What shows up here depends on what ruleset is chosen.

### PF1E
- dropdown for "rolling for stats"
	- 3d6
	- 3d6 reroll 1s
	- 4d6 drop lowest
	- 4d6 reroll 1s drop lowest
	- point buy
- do characters get tired and require sleep?
- does gold count towards weight?
- track ammo?

## Tab: Lobby
- a dropdown for "passage of time". the options being:
	- `always dawn`
	- `always noon`
	- `always dusk`
	- `always midnight`
	- `real-time`
		- shows an additional option for "how quickly?" with a description of "how long in real-time does it take for 1 day in the lobby to pass?" minimum 1 hour, maximum 240 hours. Default 24. Current time of day is based on the Unix epoch
	- `faerie`
		- shows an option for "where is morning?" with a dropdown for:
			- `north`
			- `northeast`
			- `east`
			- `southeast`
			- `south`
			- `southwest`
			- `west`
			- `northwest`
			- `center`
			- `horizon` (the center is night)
- a button for "Edit Map" which takes you to the [zone editor](#editor-zone) for the lobby

## Tab: Characters
- Group size, minimum 1 (single player only) maximum 6 (infrastructure / server max), default server max
- Starting equipment, lets you [select items](#selection-item)
- Starting [money](#field-money)
- Starting [zone](#selection-zone)
- Tabs:
	- [Races](#tab-races)
	- [Classes](#tab-classes)

### Tab: Races
based on the ruleset, show a list of races.

For PF1E that list is:
- `Catfolk`
- `Drow`
- `Dwarf`
- `Elf`
- `Goblin`
- `Gnome`
- `Half Elf`
- `Half Orc`
- `Halfling`
- `Hobgoblin`
- `Human`
- `Ratfolk`

You can edit each race:
- Enabled? Checked by default. There must be at least 1 enabled race in order to save changes
- Additional starting equipment, lets you [select items](#selection-items)
- Additional starting [money](#field-money)
- Starting [zone](#selection-zone), lets you override
- for PF1E:
	- ability modifiers? lists abilities (`strength`, `dexterity`, `constitution`, `intelligence`, `wisdom`, `charisma`) and a number field for each (minimum -99, maximum 99)
	- size
		- `fine`
		- `diminutive`
		- `tiny`
		- `small`
		- `medium`
		- `large`
		- `huge`
		- `gargantuan`
		- `colossal`

### Tab: Classes
based on the ruleset, show a list of classes.

For PF1E that list is:
- `Alchemist`
- `Barbarian`
- `Bard`
- `Cavalier`
- `Cleric`
- `Druid`
- `Fighter`
- `Gunslinger`
- `Inquisitor`
- `Magus`
- `Monk`
- `Oracle`
- `Paladin`
- `Ranger`
- `Rogue`
- `Sorcerer`
- `Summoner`
- `Witch`
- `Wizard`

You can edit each class:
- Enabled? Checked by default. There must be at least 1 enabled class in order to save changes
- Add starting equipment, note it is in addition to starting + racial equipment, lets you [select items](#selection-items)
- Add starting [money](#field-money), note it is in addition to starting + racial money
- Edit starting zone button. If clicked:
	- [Zone selection](#selection-zone), default null. If a zone is selected, zone selection for other races is disabled. Show a message: all members of this class, regardless of race, start here.
	- An entry for each playable race. Default is the race's start zone, can be overridden
- for PF1E:
	- primary ability score (`strength`, `dexterity`, `constitution`, `intelligence`, `wisdom`, `charisma`)
	- magic tradition
		- `none`
		- `arcane`
		- `divine`
		- `occult`
		- `primal`
	- spellcasting style
		- `none`
		- `prepared`
		- `spontaneous`

## Tab: Tilesets
shows you a table of all tiles in the game, populated from the default for your ruleset and any tiles you have created.

It needs a filter control that includes:
- name search
- "is passable" toggle
- pagination (500 by default)

the table contains:
- icon (or color)
- name, links to the [tile editor](#editor-tile)
- movement cost

For PF1E, the default tiles are
- outdoors
	- Grass, color #7AFF3D, 0% vision cost, 0% movement cost
	- Forest, color #0A1, 50% vision cost, 50% movement cost
	- Desert, color #E5E500, 0% vision cost, 50% movement cost
	- Mountains, color #777, 100% vision cost, 100% movement cost
	- Water, color #3D97FF, 0% vision cost, 100% movement cost
- indoors
	- Wood Floor, color #7A3202, 0% vision cost, 0% movement cost 

## Tab: Zones
lists all top-level zones for a universe, excluding the lobby.
- if there is only one zone, show all child zones for that zone. keep showing child zones until there are no children or there are more than 1 children.
- clicking on a zone lets you [edit it](#editor-zone).
button to Add Zone

## Tab: Items
shows you a table of all items in the game, populated from the default for your ruleset and any items you have created.

It needs a filter control that includes:
- name search
- "is enabled" toggle
- "is custom" toggle
- "is edited from default" toggle
- toggles for each property
	- for example, a toggle for `weapons`, and then a toggle for `longswords`
	- note that these toggles will be based on the ruleset
- pagination (500 by default)

the table contains:
- icon
- name, links to the [item editor](#editor-item)
- summary (item type, properties, etc)

## Tab: Connect to the Multiverse
Explain that this allows characters to move freely between universes with the same ruleset. If no other universes with this ruleset exist, say that you're alone in the multiverse.

There's an option for "any universe with this ruleset" or the ability to list specific universes. Listing a specific universe requires you to work with the creators of that universe (they must list you, too).

# Controls

## Field: Money
Freetext but requires a format like "1pp 2gp 2sp 4cp"

## Selection: Item
modal dialog, lets you type to search, shows you the top results, with name + stats + picture.

## Editor: Item
- a checkbox for "Enabled?"

## Selection: Zone
modal dialog, lets you type to search, shows the top results, shows you a small preview image of the zone

## Editor: Zone
Lets you edit details about the zone
- name
- enabled?
	- For new zones, if the universe stage is `in the beginning`, default checked, otherwise default unchecked.
	- if any parent zone is not enabled, show a message
- indoors / outdoors
- default tile, which defaults to "grass" if outdoors and "wood floor" if indoors
- checkbox for "loops east-west"
- checkbox for "loops north-south"
- [map editor](#editor-map)

## Editor: Map
This is a component included in the [zone editor](#editor-zone). It shows you the same grid as gameplay.
- the center of map is x = 0, y = 0
- each side of the map (top, right, bottom, left) has a button with an arrow pointing away from the editor. clicking it allows you to add the specified number of grid coordinates in that direction, expanding the map
- a button to edit size
	- a 3x3 grid, 4 input fields (each in north, east, south, west), showing the number of tiles in that direction
	- a readonly sentence shows the total dimensions (e.g., 1200 tall x 800 wide)
	- shrinking the dimensions will show a warning if you delete any tiles that aren't the default tile
- there is a [draw tool](#tool-draw)
- undo / redo
	- clicking and dragging counts all changes during that as 1 for the purpose of undo/redo

### Tool: Draw
- lets you select a tile, e.g. "Grass" or "Wood Floor". Also lets you select "Void" which is just lack
- lets you select a size (1 for a single tile, up to 100 tiles)
- brush shape - circle or square

## Editor: Tile
- name
- indoors / outdoors
- color (used if there are no graphics), accepts hex + has a color picker
- graphic (image)
	- outdoors uses the Dual-Grid System
	- indoors uses the 47-Tile Blob Set
	- or maybe you specify which you're using?
- Vision cost - 0% to 100% (cannot see through)
- Movement cost - 0% to 100% (cannot pass)
- Has a preview section for day + night

