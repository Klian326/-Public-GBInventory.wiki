Parent: [UActorComponent](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Components/UActorComponent/)

***

# Properties

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/ccfb8ed3-7388-4980-a2eb-64f14df0dff3)

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool bDebug => _Enables Log Debug._

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool bDebugBounds=> _Log Debug for bounds?_

### Protected

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryCoordinates InventorySize

_Size (X, Y) of the inventory_

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryData Inventory

_The actual inventory data (Runtime)_

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventorySlotList SlotList

_The actual list of slots (runtime)_

# Delegates

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/3a054111-522e-43c5-a13c-89776215ff69)

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnInventoryChanged OnInventoryChanged

_Called when the inventory changed_

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnInventorySizeChanged OnInventorySizeChanged

_Called when inventory size changed_

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnItemDropped OnItemDropped

_Called when dropping an item_

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnAddedToInventory OnAddedToInventory

_Called when an item has been added to the inventory_

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnRemovedFromInventory OnRemovedFromInventory

_Called when an item has been removed from the inventory_

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnInventorySlotChanged OnInventorySlotChanged

_Called when an item slot has changed_

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnInventorySlotsChanged OnInventorySlotsChanged

_Called when any item slot has changed_

# Functions

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/a677c5a5-6841-4c29-abe4-f248f175eebd)

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/47e1171b-388c-4370-bb38-5e4b275e2629)

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryData GetInventory()

_Return the inventory parameter, including updated slots._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool GetInventorySlot(const FName SlotName, FGBInventorySlot& SlotOut)

_Return true if it founds the specified slot, and its value as reference._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryCoordinates GetInventorySize()

_Return the current inventory size._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryEntry GetEntryFromCoordinates(const FGBInventoryCoordinates Coordinates)

_Return the entry occupying the secified coordinates._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryEntry GetEntryFromIndex(const int32 Index)

_Return the entry occupying the specified index._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventorySlotList GetInventorySlots()

_Return all the inventory slots._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool SetInventory(const FGBInventoryData NewInventory)

_Set the current inventory (Overrides)._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetInventorySize(const FGBInventoryCoordinates Size)

_Set the current inventory size._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetInventorySlotItem(const FName SlotName, const FGBInventoryItem InItem, const EGBI_SlotReplacementMethod ShouldDrop = EGBI_SlotReplacementMethod::Inventory)

_Set the value of the specified slot._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetInventorySlots(const TArray<FGBInventoryStoredSlot> NewSlots, const EGBI_SlotReplacementMethod ShouldDrop)

_Set all the inventory slots._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ UpdateStoredInventorySlots()

_Force an update of the stored slots in this inventory (used for saving/switching actor)._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ TryAddToInventory(UGBInventoryItemObject* Object, const int32 Amount = 1)

_Try to add the item into the inventory (Using a live UGBInventoryItemObject class)._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ TryAddToInventory_Struct(struct FGBInventoryItem StructObject, const int32 Amount = 1)

_Try to add the item into the inventory (specified as Structure)._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ RemoveFromInventory(const FGBInventoryItem Item, const int32 Amount)

_Remove item(s) from inventory._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ RemoveFromInventoryByIndex(const int32 Index, const int32 Amount = -1)

_Remove item(s) occupying given index._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ RemoveFromInventoryByCoordinates(const FGBInventoryCoordinates InCoords, const int32 Amount = -1)

_Remove item(s) occupying given coordinates._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ DropFromInventoryByIndex(const int32 Index)

_Drop item(s) occupying given index._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ DropFromInventoryByCoordinates(const FGBInventoryCoordinates InCoords)

_Drop item(s) occupying given coordinates._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ ReorderInventory()

_Reorder the inventory from large to small, prioritizing by stack amount._

***
***
***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool InBounds(const FGBInventoryCoordinates Origin, const FGBInventoryCoordinates ObjectSize)

_Return true if the item is entirely within the boundaries of this inventory. (UI)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_Int](https://github.com/Klian326/UnrealDocResources/assets/48155922/26cac3aa-897c-4525-ab07-dbf1ae0dad06) TArray<int32> IsOverlappingAnyItem(const FGBInventoryCoordinates Origin, const FGBInventoryItem InItem)

_Return true if the item is overlapping with any other item. (UI)_

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) int32 GetAvailableIndexesCountForItem(const struct FGBInventoryItem InItem)

_Return the count of available indexes in the inventory, considering its size and attempting both rotations._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) int32 GetFirstAvailableIndexForItem(const struct FGBInventoryItem InItem)

_Return the first available index for the given item, considering its size and attempting both rotations._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool CanAddToInventory(const struct FGBInventoryItem InItem)

_Return true if the item can ever be added to the inventory, considering its size and attempting both rotations._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool CanAddToInventoryByCoords(const FGBInventoryCoordinates Coords, const struct FGBInventoryItem InItem)

_Return true if the item can be added to the inventory given the coordinates, considering its size and overlapping with other items._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool CanAddToInventoryByIndex(const int32 Index, const struct FGBInventoryItem InItem)

_Return true if the item can be added to the inventory given the index, considering its size and overlapping with other items._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryOccupyingCoordinates CalculateOccupyingCoords(const FGBInventoryCoordinates Origin, const FGBInventoryCoordinates Size)

_Return the list of occupying coordinates, given the origin and size of the object._

***