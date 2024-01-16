# GBInventory
BGInventory is a very accessible and fast Grid-Based inventory system for Unreal Engine 5.

## Features:
* **GBInventoryComponent** : is the main Actor component used to assign an inventory to any actor.
* **Struct Serialization** : the plugin includes a way to serialize any item or inventory as FString thanks to the use of Json scripts.
* **Multiplayer Support** : completely replicated for both **Dedicated Server** and **Listen Server** replication modes.
* **Inventory Multiaccess** : multiple players can interact with the same inventory at the same time.
* **Properties retention** : properties marked as "SaveGame" will be serialized when an object is being put inside an inventory, and restored when the item is spawned back again in the world.
* **Object rotation** : you can change item's orientation to fit the inventory.
* **Auto Sort** : there's a function to sort all the items contained in any inventory. This function will order items by size and stack amount.
* **Data Tables Support** : you can create Data Tables to manage your items very easily.
* **Dynamic Item Creation** : you can create new items runtime, even if you're using Data Tables as core feature in your game.
* **Required Tags and Disallowed Tags** : you can set GameplayTag to limit which items can be stored in a particular inventory.
* **Save/Load friendly** : it's very simple to Save and Load your inventories thanks to the Json serialization.
* **Equipment Example** : simple blueprint example of a working Equipment UI, using **UGBI_Widget_Slot**.
* **Debug Logging** : you can enable debug logging to see what's going on in your classes while testing.

### Widgets
* **UGBI_Widget_Grid** : is a widget class to automatically generate the grid associated to any UGBI_Widget_Grid.
* **UGBI_Widget_Item** : is a widget class to visually represent any item on the UI.
* **UGBI_Widget_DragDropItem** : used in association with **UGBI_Widget_Item** to perform drag and drop operations.
* **UGBI_Widget_Drop** : is a widget class to drop any item when a **UGBI_Widget_DragDropItem** is dropped on it.
* **UGBI_Widget_Slot** : used for single item slots. Useful for things like the equipment menu or the action bar.

# Example DefaultGameplayTags.ini tags

`+GameplayTagList=(Tag="GBIDemo.Item.Equip",DevComment="")`

`+GameplayTagList=(Tag="GBIDemo.Item.Equip.Backpack",DevComment="")`

`+GameplayTagList=(Tag="GBIDemo.Item.Equip.Chest",DevComment="")`

`+GameplayTagList=(Tag="GBIDemo.Item.Equip.Feet",DevComment="")`

`+GameplayTagList=(Tag="GBIDemo.Item.Equip.Head",DevComment="")`

`+GameplayTagList=(Tag="GBIDemo.Item.Equip.Legs",DevComment="")`

`+GameplayTagList=(Tag="GBIDemo.Item.Equip.Weapon",DevComment="")`

`+GameplayTagList=(Tag="GBIDemo.Item.Food",DevComment="")`

`+GameplayTagList=(Tag="GBIDemo.Item.Misc",DevComment="")`

# Support:
Discord Server - https://discord.gg/DQRFRJMvQJ

Discord ID: Klian