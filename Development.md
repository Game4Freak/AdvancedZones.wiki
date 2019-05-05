<img width="190" height="190" align="left" src="https://harbor.rocketmod.net/wp-content/uploads/AdvancedZones_Logo-1.png">

## **AdvancedZones Development**
AdvancedZones is a advanced and more complex plugin than others. It gives you much more possibilities and freedom in doing what you want. You can create Zones in every possible shape and size. Each zone can be customized for itself.

---

Wiki is matching the plugin version: 0.7.0.0

---

## Getting started
Put the AdvancedZones.dll in your lib folder and add it as library to the project.

---

## Events
There are 2 event right now.  
**onZoneEnter(UnturnedPlayer player, Zone zone, Vector3 lastPos)**  
**onZoneLeave(UnturnedPlayer player, Zone zone, Vector3 lastPos)**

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