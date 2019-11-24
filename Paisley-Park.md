# Paisley Park Setup

Last updated: November 23, 2019

## Setup

### Prerequisites
* Advanced Combat Tracker
* FFXIV_ACT_Plugin
* FFXIV Game Data: Parse Mode needs to be set to Network.
* Triggernometry
* Triggernometry triggers from this repo
### Installation
* Double check that you have all prerequisites.
* Download Paisley Park from https://github.com/LeonBlade/PaisleyPark/releases
* Unblock and extract the archive wherever you want it, it does not install.
* Open up FFXIV, ACT, then start PaisleyPark.exe
* In Triggernometry, add a remote trigger with this URL https://raw.githubusercontent.com/MikalMirkas/ffxiv-triggers/master/xml/Paisley%20Park.xml
* Start up the Paisley Park web server (see the end of this for help on that)
* To test the presets, first /poke the atheryte in Summerford Farms, then /clap for it.
```
You poke the aetheryte.
You clap for the aetheryte.
These two combat log lines are used in triggernometry to trigger the Paisley Park web server REST API, check out documentation on Paisley Park's wiki.
```
### Web server Help
* Set server port to 1337 (if you need to use a different port just put it into the following steps).
* Modify your firewall to allow port 1337 inbound
* WIN+R
* wf.msc, hit enter
* Inbound Rules, New Rule...
* Port, TCP Specific local ports 1337, Allow the connection, all profiles, name it whatever
