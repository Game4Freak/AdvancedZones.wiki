HeightNodes can be used **optionally** for limiting your zone in height.  
You can find the list of the commands [here](https://github.com/Game4Freak/AdvancedZones/wiki/Commands#zone-blocklist).

HeightNodes are like normal nodes but with the diffrence that a zone can only have **2** of them.  
A zone can have a **upper** and a **lower** Heightnode.  
If a zone has **no HeightNode** its not limited in height.  
If a zone has **1 HeightNode** its limited in the contrary height.
If a zone has **2 HeightNodes** its limited to the area between both.

---

## Examples

If your zone has **1 HeightNode** wich is set as the lower one, the limit of your zone is the position of that HeightNode or higher.  
If your zone has **! HeightNode** wich is set as the upper one, the limit of your zone is the position of that HeightNode or lower.

---

## Usage

Use `/zone add heightnode _YourZoneName_ isUpper(true or false) _YourHeightOffset_` to add a BlockList to either the equip BlockLists or the build BlockLists.  
You can remove it again with `/zone blocklist remove equip|build _YourBlockList_`.

Now that you created a new BlockList you can add items to it by using `/zone blocklist additem equip|build _YourBlockList_ _YourItemID_`.  
You can remove it again with `/zone blocklist removeitem equip|build _YourBlockList_ _YourItemID_`.

After you crated your BlockList and added item(s) to it **you have to apply it to a zone** in order to get the noItemEquip or noBuild flag to use it.  
Use `/zone add block _YourZoneName_ equip|build _YourBlockList_`.  
You can remove it again with `/zone remove block _YourZoneName_ equip|build _YourBlockList_`.