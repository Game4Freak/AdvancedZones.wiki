Use `/zone help` to get a full list with all commands and parameters.

---

## /zone add
Parameters: `<zone|node|flag|block|group|message> <zonename> <flag|equip|build|enter|leave> <blockList|message|add|remove> <group>`

**Adding a zone:** `/zone add zone _YourZoneName_`

**Adding a node to your zone:** `/zone add node _YourZoneName_`

**Adding a flag to your zone:** `/zone add flag _YourZoneName_ _YourFlag_`  
A list of all flags can be found [here](https://github.com/Game4Freak/AdvancedZones/wiki/Flags)

**Adding a Blocklist to your zone:** `/zone add block _YourZoneName_ equip|build _YourBlockList_`  
You first need to create a BlockList or use one of the default ones.  
More information about BlockLists can be found [here](https://github.com/Game4Freak/AdvancedZones/wiki/BlockLists)

**Adding a group to your zone:** `/zone add group _YourZoneName_ enter|leave add|remove _YourGroup_`  
More information about groups can be found [here](https://github.com/Game4Freak/AdvancedZones/wiki/Groups)

**Adding a message to your zone:** `/zone add message _YourZoneName_ enter|leave _YourMessage_`  

---

## /zone remove
Parameters: `<zone|node|flag|block|group> <zonename> <flag|equip|build|enter|leave> <blockList|add|remove> <group>`

**Removing a zone:** `/zone remove zone _YourZoneName_`

**Removing a node from your zone:** `/zone remove node _YourZoneName_ _YourNodeNum_`

**Removing a flag from your zone:** `/zone remove flag _YourZoneName_ _YourFlag_`  
A list of all flags can be found [here](https://github.com/Game4Freak/AdvancedZones/wiki/Flags)

**Removing a Blocklist from your zone:** `/zone remove block _YourZoneName_ equip|build _YourBlockList_`  
More information about BlockLists can be found [here](https://github.com/Game4Freak/AdvancedZones/wiki/BlockLists)

**Removing a group from your zone:** `/zone remove group _YourZoneName_ enter|leave add|remove _YourGroup_`  
More information about groups can be found [here](https://github.com/Game4Freak/AdvancedZones/wiki/Groups)

**Removing a message from your zone:** `/zone remove message _YourZoneName_ enter|leave _YourMessageIndex_`

---

## /zone list
Parameters: `<zone|zones|nodes|flags|blocklists|groups> <zonename>`

**Listing all zones:** `/zone list zones`

**Listing information of your zone:** `/zone list zone _YourZoneName_`

**Listing all nodes of your zone:** `/zone list nodes _YourZoneName_`

**Listing all flags of your zone:** `/zone list flags _YourZoneName_`

**Listing all BlockLists of your zone:** `/zone list blocklists _YourZoneName_`

**Listing all groups of your zone:** `/zone list groups _YourZoneName_`

**Listing all messages of your zone:** `/zone list messages _YourZoneName_`

---

## /zone flags
This command will give you a list with all flags.  
A list of all flags can be found [here](https://github.com/Game4Freak/AdvancedZones/wiki/Flags)

---

## /zone blockList
Parameters: `<add|remove|list|addItem|removeItem> <equip|build> <blockList> <itemID>`  
More information about BlockLists can be found [here](https://github.com/Game4Freak/AdvancedZones/wiki/BlockLists)

**Adding a BlockList:** `/zone blocklist add equip|build _YourBlockList_`

**Adding a item to your BlockList:** `/zone blocklist addItem equip|build _YourBlockList_ _YourItemID_`

**Listing information of your BlockList:** `/zone blocklist list equip|build _YourBlockList_`

**Removing a BlockList:** `/zone blocklist remove equip|build _YourBlockList_`

**Adding a item from your BlockList:** `/zone blocklist removeItem equip|build _YourBlockList_ _YourItemID_`

---

## /zone inzone
This command will give you a list with all zones you are currently in.

---

## /zone getpos
This command will give you the position of yourself or another player.
Parameters: `<playername>`

**Getting your own position:** `/zone getpos`

**Getting the position of another player:** `/zone getpos _PlayerName_`

---

## /zone tp node
This command will tp you to the specified node.
Parameters: `<zonename> <node>`

**Teleporting to a node:** `/zone tp node _YourZoneName_ _YourNodeNum_`