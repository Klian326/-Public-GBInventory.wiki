# Structures

## GBInventory.h

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryPropertyMap

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/9e552fb5-5c27-4b0e-946c-a7e934675253)

_Used for storing actor parameters as strings, represented as a pair (Property Name: Property String Value). Utilize either "MakeInventoryPropertyMap" and "BreakInventoryPropertyMap" or "GetPropertyMapAsMap" and "MakePropertyMapAsMap" for manipulation._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryCoordinates

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/2446bdb9-d3bd-44ca-9186-e27e7acadd52)

_Used as a 2D integer vector with various C++ implementations, akin to IntPoint. https://docs.unrealengine.com/4.26/en-US/API/Runtime/Core/Math/FVector2D/IntPoint/_

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryOccupyingCoordinates

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/5d3d44cd-27a3-4dec-82a5-02fbf0b1086f)

_Used for storing and calculating occupied coordinates in the inventory._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryWidgetGridData

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/408094b6-5586-4719-a02e-c26fc5c26594)

_Structure used to describe the visual appearance of a grid-based UI._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryStartEndLine

_[C++ only] Used to store the start/end points of each line for drawing._

## GBInventoryItem_Types.h

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryItem

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/5da2969e-6c11-436f-ac3f-094cfe97a4ed)

_Item structure. Used to store any meaningful information about the actor involved._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryEntry

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/7357b8a9-e71b-4efd-b413-75585cee1d3c)

_Invenotry entry structure. Used to pair an Item with its location in the inventory._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryEntryAddRemove

_Internal use._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventorySlot

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/abc199ed-476a-422b-9365-dfcff2f153d4)

_Struct containing all the information about an item stored in a slot, including the pointer to live actor._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventorySlotList

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/644cf7a5-a849-48f8-a96b-b2da55e79504)

_List of slots for runtime work_

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryStoredSlot

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/f567a0d7-f3a6-4c11-b1b6-c6e8ed1d973d)

_List of slots to store (ie Save Game)_

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryData

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/2081b3dc-05a3-45de-8658-b4984f534d94)

_Inventory structure containing the array of entries of a given inventory._
