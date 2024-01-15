# Structures

## GBInventory.h

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryPropertyMap

_Used for storing actor parameters as strings, represented as a pair (Property Name: Property String Value). Utilize either "MakeInventoryPropertyMap" and "BreakInventoryPropertyMap" or "GetPropertyMapAsMap" and "MakePropertyMapAsMap" for manipulation._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryCoordinates

_Used as a 2D integer vector with various C++ implementations, akin to IntPoint. https://docs.unrealengine.com/4.26/en-US/API/Runtime/Core/Math/FVector2D/IntPoint/_

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryOccupyingCoordinates

_Used for storing and calculating occupied coordinates in the inventory._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryWidgetGridData

_Structure used to describe the visual appearance of a grid-based UI._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryStartEndLine

_[C++ only] Used to store the start/end points of each line for drawing._

## GBInventoryItem_Types.h

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryItem

_Item structure. Used to store any meaningful information about the actor involved._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryEntry

_Invenotry entry structure. Used to pair an Item with its location in the inventory._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryEntryAddRemove

_Internal use._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventorySlot

_Struct containing all the informations about an item stored in a slot._

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventorySlotList

_List of slots for runtime work_

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryStoredSlot

_List of slots to store (ie Save Game)_

### ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryData

_Inventory structure containing the array of entries of a given inventory._
