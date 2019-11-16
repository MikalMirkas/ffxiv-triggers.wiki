Mika’s TRIGGER(ed)nometry
Setup

Prerequisites
Advanced Combat Tracker
FFXIV_ACT_Plugin
FFXIV Game Data: Parse Mode needs to be set to Network.
Installation
Make sure you have Triggernometry installed.
https://twitter.com/locthemode?lang=en pinned tweet to download
Plugins -> Triggernometry.dll
Download everything in this folder (last updated: 7/4/2018). Some of the folders are currently empty. That is intentional.
Click the Download All button on the top-right.
Right click on the .ZIP if you’re using Win7+. Go to properties, and click the Unblock button.
	
Drop everything into your ACT root directory (or wherever you want it).
If you don’t know where this is, it’s probably in its default location (C:\Program Files (x86)\Advanced Combat Tracker).
Import all files inside the xml directory into Triggernometry.
Edit the Initialize Settings trigger that you just imported.
Edit the X/Y coordinates of where you want the icons from ACT to appear.
If ACT is not installed in its default location, then you need to edit the ACTResourceFilePath in the Initialize Settings trigger that you imported.
Edit it so the path is wherever your \resources\ folder is. A trailing slash won’t break anything, but I’ve designed it so that it does not use one.
Triggernometry > Options > Configuration > Trigger to fire on startup > Click Initialize Settings > Click OK
Triggernometry > Options > Configuration > Sort everyone by custom party order
SORT IT IN THE FOLLOWING ORDER:

This is based on uptime:range priority, in ascending order, for Rock Throw. This is temporary, and will be changed when I get feedback on what to put this as. Black Mage is currently in a kek spot for Rock Throw but it doesn’t even really matter, Swiftcast is a thing.
This is arguably bad design but honestly working around it is a massive pain in the ass.
Restart ACT, or type “/e save settings” ingame.
Ayaya!~

Troubleshooting
Actually screw that, straight up download Aava’s ACT if this isn’t working.

Building Your Own
New Combatants
^03:Added new combatant NAME
Capturing Names
Full Names:
(?<name>[a-zA-Z'\- ]+)
Singular Name:
(?<name>[a-zA-Z'\-]+)
Capturing Statuses
Log Line:
1A: name gains the effect of status from name for time.00 Seconds.
Trigger:
(?<target>[a-zA-Z'\- ]+) gains the effect of STATUS NAME HERE from [a-zA-Z'\- ]+ for (?<time>\d+)
Comparing To You
Compare ${name} to ${_ffxivplayer}
Image Aura Directory
${var:ACTResourceFilePath}\icon\

