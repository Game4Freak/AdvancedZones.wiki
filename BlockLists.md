BlockLists are **needed** for the **noItemEquip** and the **noBuild** flag.  
You can find the list of the commands [here](https://github.com/Game4Freak/AdvancedZones/wiki/Commands#zone-blocklist).

BlockLists are lists with one or multiple IDs that can be used to block the specific actions like equiping or building.

The system is very complex but allows you to fulfill your needs.

---

## Naming
The naming of your BlockLists is important because you can get extra functionality with it.  


---

## Usage

Use `/zone blocklist add equip|build _YourBlockList_` to add a BlockList to either the equip BlockLists or the build BlockLists.  
You can remove it again with `/zone blocklist remove equip|build _YourBlockList_`.

Now that you created a new BlockList you can add items to it by using `/zone blocklist additem equip|build _YourBlockList_ _YourItemID_`.  
You can remove it again with `/zone blocklist removeitem equip|build _YourBlockList_ _YourItemID_`.

After you crated your BlockList and added item(s) to it you have to apply it to a zone in order to get the noItemEquip or noBuild flag to use it.  
Use `/zone add block _YourZoneName_ equip|build _YourBlockList_`.
You can remove it again with `/zone remove block _YourZoneName_ equip|build _YourBlockList_`.