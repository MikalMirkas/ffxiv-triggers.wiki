# Paisley Park Setup
## Setup

### Prerequisites
* [Mika's Trigger(ed)nometry](https://github.com/MikalMirkas/ffxiv-triggers/wiki/Setup)
### Installation
* Download [Paisley Park](https://github.com/LeonBlade/PaisleyPark/releases) if not done already.
* Unblock and extract the archive wherever you want it. It does not have an installer.
* Open up FFXIV and ACT, then start PaisleyPark.exe
* In Triggernometry, add a [remote trigger with this URL](https://raw.githubusercontent.com/MikalMirkas/ffxiv-triggers/master/xml/Paisley%20Park.xml) to enable hooking between Paisley Park and Triggernometry.
* Start up the Paisley Park web server.

### Paisley Park Web Server
* Set the server port to whatever you wish (e.g. 1337).
* Modify your firewall to allow your desired port, inbound, if not already enabled.

#### Inbound Rule
* Run (Hotkey: WIN+R) wf.msc. This will open your Windows Firewall rules.
* Right click on Inbound Rules and select New Rule...
* Select Rule Type: Port
* Protocol: TCP
* Specific local ports: Whatever port you're using.
* Action: Allow the connection
* Profile: Check all profiles
* Name: Whatever you wish.

### Testing
To test the presets, teleport to Summerford Farms. Select the aetheryte. `/poke` it, then `/clap` for it.

```
You poke the aetheryte.
You clap for the aetheryte.
```
These two combat log lines are used in Triggernometry to trigger the Paisley Park web server REST API.
