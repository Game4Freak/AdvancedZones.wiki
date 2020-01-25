<img width="190" height="190" align="left" src="https://harbor.rocketmod.net/wp-content/uploads/AdvancedZones_Logo-1.png">

## **AdvancedZones**
AdvancedZones is a advanced and more complex plugin than others. It gives you much more possibilities and freedom in doing what you want. You can create Zones in every possible shape and size. Each zone can be customized for itself.

---

Wiki is matching the plugin version: 1.0.0

---

## Getting started
You can get the plugin here:
[Release](https://github.com/Game4Freak/AdvancedZones/releases/tag/1.0.0)  
Simply put the plugin into your **_YourServerName_\Rocket\Plugins** folder.  
Now `start / restart` your server or use `/rocket reload`.  
Once the plugin is loaded you can use `/zone help` to get a full list with all commands and parameters.  
Only use commands to configure the plugin not the config itself.

---

## Basics
Create your own zone and add a flag to it:

`/zone add zone MyFirstZone`  
_You added a zone to the server._

`/zone add node MyFirstZone`  
_You added a node to the zone._  
_You need to add at least 3 nodes to a zone for it to get ready._

`/zone add flag MyFirstZone noDamage`  
_You added a flag to the zone._

All commands can be found [here](https://github.com/Game4Freak/AdvancedZones/wiki/Commands)

---

## Functionality
The nodes are used to determine the shape of the zone.  
This means you can have a zone in every shape and size you want (even a unicorn).  
Once 3 nodes are added the zone the plugin can identify a area and the zone is ready to be used.
<p align="center">
<img src="https://harbor.rocketmod.net/wp-content/uploads/AdvancedZone_Diagram_1.png">
</p>

---

## Permissions
**Note:** The standart **/admin** group has **all possible permissions** including the **override permissions**

**advancedzones**        -- for the command

**advancedzones.override.playerdamage**      -- for ignoring the noPlayerDamage flag

**advancedzones.override.damage**      -- for ignoring the noDamage flag

**advancedzones.override.build**      -- for ignoring the noBuild flag

**advancedzones.override.lockpick**      -- for ignoring the noLockpick flag

**advancedzones.override.vehicledamage**      -- for ignoring the noVehicleDamage flag

**advancedzones.override.tiredamage**      -- for ignoring the noTireDamage flag

**advancedzones.override.equip**      -- for ignoring the noItemEquip flag

**advancedzones.override.noenter**      -- for ignoring the noEnter flag

**advancedzones.override.noleave**      -- for ignoring the noLeave flag

You can add `.<zonename>` to every **permission** to allow override for a **specific zone**.