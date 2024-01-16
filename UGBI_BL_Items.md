Parent: [UBlueprintFunctionLibrary](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Kismet/UBlueprintFunctionLibrary/)

***

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/1b4f1609-6375-4863-b039-3cf0906a6269)

# Function Library

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryItem CreateInventoryItemFromActor(UObject* WorldContextObject, AActor* InActor, const FGBInventoryPropertyMap InInventoriesPropertyMap)`

_Generate a FGBInventoryItem property from any actor. Specify FGBInventoryPropertyMap ( see UGBI_BL_GlobalLibrary::ExctractCustomProperties )._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) `UGBInventoryItemObject* CreateInventoryObjectFromStruct(UObject* WorldContextObject, const FGBInventoryItem ObjectData, AActor* Owner)`

_Create an object which will handle useful functions for the inventory item creation. The initial value is manually specified as "FGBInventoryItem" structure. Used to pack items before storing them._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) `UGBInventoryItemObject* CreateInventoryObjectFromActor(UObject* WorldContextObject, AActor* InActor, AActor* Owner)`

_Create an object which will handle useful functions for the item inventory creation. The initial value is manually specified as "FGBInventoryItem" structure, and all the properties flagged as "SaveGame" will be automatically stored. Used to pack items before storing them._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool IsNullItem(UObject* WorldContextObject, const FGBInventoryItem InItem)`

_Return true if the specified Item struct is null, not set, default value._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool IsSameItem(UObject* WorldContextObject, const FGBInventoryItem InItem1, const FGBInventoryItem InItem2)`

_Return true if two items are the same (including saved properties)._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool IsValidEntry(UObject* WorldContextObject, const FGBInventoryEntry InEntry)`

_Is the inventory entry valid? (Check for item validity, coordinates and amount)._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool IsOverlappingAnyItem(UObject* WorldContextObject, const FGBInventoryData& InventoryDataRef, const FGBInventoryCoordinates Origin, const FGBInventoryItem InItem)`

_Return true if the item (widget) is overlapping any other item in the specified inventory._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_Int](https://github.com/Klian326/UnrealDocResources/assets/48155922/26cac3aa-897c-4525-ab07-dbf1ae0dad06) `TArray< int32 > GetOverlappingItems(UObject* WorldContextObject, const FGBInventoryData& InventoryDataRef, const FGBInventoryCoordinates Origin, const FGBInventoryItem InItem)`

_Return the all the slots overlapping a given origin + item size (including the invalid/empy ones)._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_Int](https://github.com/Klian326/UnrealDocResources/assets/48155922/26cac3aa-897c-4525-ab07-dbf1ae0dad06) `TArray< int32 > FilterOriginIndexes(UObject* WorldContextObject, const FGBInventoryData& InventoryDataRef, TArray< int32 > OverlappingIndexes, const FGBInventoryCoordinates InInventorySize)`

_Return only indexes associated with a valid entry (origin index) (Similar to GetValidItemIndexes, different method)._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_Int](https://github.com/Klian326/UnrealDocResources/assets/48155922/26cac3aa-897c-4525-ab07-dbf1ae0dad06) `TArray< int32 > GetValidItemIndexes(UObject* WorldContextObject, const TArray< FGBInventoryEntry > InEntries)`

_Filter slots by item index, removes all empty / not origin slots (Similar to FilterOriginIndexes, different method)._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryOccupyingCoordinates CalculateOccupyingCoords(UObject* WorldContextObject, const FGBInventoryCoordinates Origin, const FGBInventoryCoordinates Size)`

_Return the occupying coordinates from an origin, given the size._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) `int32 FindAvailableIndex(UObject* WorldContextObject, const FGBInventoryData Inventory, FGBInventoryItem& StructObj, const FGBInventoryCoordinates InventorySize)`

_Return the first available index for a given item. -1 if none._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_Int](https://github.com/Klian326/UnrealDocResources/assets/48155922/26cac3aa-897c-4525-ab07-dbf1ae0dad06) `TArray< int32 > FindAllAvailableIndexes(UObject* WorldContextObject, const FGBInventoryData Inventory, FGBInventoryItem& StructObj, const FGBInventoryCoordinates InventorySize)`

_Return all the available indexes for a given item._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryCoordinates FindAvailableCoordinates(UObject* WorldContextObject, const FGBInventoryData Inventory, FGBInventoryItem& StructObj, const FGBInventoryCoordinates InventorySize)`

_Return the first available coordinates for a given item. -1 -1 if none._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_Struct](https://github.com/Klian326/UnrealDocResources/assets/48155922/e4580ed5-4507-4262-bc9a-7b46f49c633a) `TArray< FGBInventoryCoordinates > FindAllAvailableCoordinates(UObject* WorldContextObject, const FGBInventoryData Inventory, FGBInventoryItem& StructObj, const FGBInventoryCoordinates InventorySize)`

_Return all the available coordinates for a given item._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) `int32 GetAvailableIndexesCountForItem(UObject* WorldContextObject, const FGBInventoryData Inventory, FGBInventoryItem InItem, const FGBInventoryCoordinates InInventorySize)`

_Return return the amount of indexes an item could occupy in the inventory._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool CanAddToInventory(UObject* WorldContextObject, const FGBInventoryData Inventory, const FGBInventoryCoordinates InInventorySize, UPARAM(ref) FGBInventoryItem& InItem)`

_Return true if a given item can fit in a give inventory._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool CanAddToInventoryAmount(UObject* WorldContextObject, const FGBInventoryData Inventory, const FGBInventoryCoordinates InInventorySize, UPARAM(ref) FGBInventoryItem& InItem, const int32 Amount)`

_Return true if a given amount of items can fit in a give inventory._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool CanAddToInventoryByCoordinate(UObject* WorldContextObject, const FGBInventoryData Inventory, const FGBInventoryCoordinates InInventorySize, const FGBInventoryCoordinates InCoordinate, const FGBInventoryItem InItem)`

_Return true if a given item can fit in a give inventory coordinate._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool CanAddToInventoryByIndex(UObject* WorldContextObject, const FGBInventoryData Inventory, const FGBInventoryCoordinates InInventorySize, const int32 InIndex, const FGBInventoryItem InItem)`

_Return true if a given item can fit in a give inventory index._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool InInventoryBounds(UObject* WorldContextObject, const FGBInventoryCoordinates InventorySize, const FGBInventoryCoordinates Origin, const FGBInventoryCoordinates ObjectSize)`

_Return true if a given item doesn't exceed a given inventory size._

***
***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_Struct](https://github.com/Klian326/UnrealDocResources/assets/48155922/e4580ed5-4507-4262-bc9a-7b46f49c633a) `TArray< FGBInventoryEntry > OrderItemsBySize(UObject* WorldContextObject, const TArray< FGBInventoryEntry > InEntries)`

_Order a list of Entries by Size and Stack Count, skips Null items._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_Struct](https://github.com/Klian326/UnrealDocResources/assets/48155922/e4580ed5-4507-4262-bc9a-7b46f49c633a) `TArray< FGBInventoryEntry > ReorderInventory(UObject* WorldContextObject, const TArray< FGBInventoryEntry > InEntries, const FGBInventoryCoordinates InventorySize, TArray< FGBInventoryEntry >& OutEntriesToDrop)`

_Reorder an inventory, returns the new inventory structure and a list of items which will be dropped because they can't fit the inventory after the new disposition (rarely occuring)._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) `float GetOccupiedPercent(UObject* WorldContextObject, const TArray< FGBInventoryEntry > InEntries, const FGBInventoryCoordinates InventorySize)`

_Return the percentage (0 to 1) of occupied grid cells in the inventory. Doesn't consider stack sizes._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString SerializeItem(UObject* WorldContextObject, const FGBInventoryItem UnserializedItem, const bool UseBase64)`

_Serialize item from FGBInventoryItem data to FString._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryItem UnserializeItem(UObject* WorldContextObject, const FString SerializedItem)`

_Unserialize item from FString to FGBInventoryItem data._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString SerializeEntry(UObject* WorldContextObject, const FGBInventoryEntry UnserializedEntry, const bool UseBase64)`

_Serialize inventory entry from FGBInventoryEntry data to FString._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryEntry UnserializeEntry(UObject* WorldContextObject, const FString SerializedEntry)`

_Unserialize inventory entry from FString to FGBInventoryEntry data._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString SerializeInventory(UObject* WorldContextObject, const FGBInventoryData UnserializeInventory, const bool UseBase64)`

_Serialize inventory from FGBInventoryData data to FString._

*** 

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryData UnserializeInventory(UObject* WorldContextObject, const FString SerializedInventory)`

_Unserialize inventory from FString to FGBInventoryData data._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) `AActor* SpawnItem(UObject* WorldContextObject, const FGBInventoryItem InItem, const int32 Amount, const FTransform InTransform, AActor* Owner)`

_Spawn a given item, assign the specified stack value to it._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_FName](https://github.com/Klian326/UnrealDocResources/assets/48155922/760c328b-2b1f-4c89-9697-257f15d98487) `TArray< FName > CanFitAnySlot(UObject* WorldContextObject, const FGBInventorySlotList InSlots, const FGBInventoryItem InItem)`

_Return a list of slot names the specified item can occupy, given a list of slots_

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool HasValidTags(UObject* WorldContextObject, const FGameplayTagContainer InTags, const FGameplayTagContainer InDisallowedTags, const FGameplayTagContainer InRequiredTags)`

_Check if the item has valid tags before interacting with any item receiver widgets (see GBInventory_Widgets.h -> UGBI_Widget_ItemReceiver)_

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryStoredSlot ToStoredSlot(UObject* WorldContextObject, const FGBInventorySlot InSlot)`

_Converts an inventory slot containing a live Actor pointer into a simple FGBInventoryStoredSlot (ie. for SaveGame purposes)_

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Array_Struct](https://github.com/Klian326/UnrealDocResources/assets/48155922/e4580ed5-4507-4262-bc9a-7b46f49c633a) `TArray< FGBInventoryStoredSlot > ToStoredSlots(UObject* WorldContextObject, const TArray< FGBInventorySlot > InSlots, const bool bOnlyValid)`

_Converts multiple inventory slots containing live Actor pointers into simple FGBInventoryStoredSlots. (ie SaveGame purposes)_