Parent: [UUserWidget](https://docs.unrealengine.com/5.1/en-US/API/Runtime/UMG/Blueprint/UUserWidget/)

***
Base class for UI objects designed to receive items. ([UGBI_Widget_Grid](https://github.com/Klian326/-Public-GBInventory/wiki/UGBI_Widget_Grid), [UGBI_Widget_Slot](https://github.com/Klian326/-Public-GBInventory/wiki/UGBI_Widget_Slot) and [UGBI_Widget_Drop](https://github.com/Klian326/-Public-GBInventory/wiki/UGBI_Widget_Drop))

# Properties

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/64f53688-b20b-4f6d-a451-4084524fc8f6)

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool bDebug

_Enables Log Debug._

### Protected

![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) GridCellSize

_Stored Grid size_

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryItem ItemData

 _Data of the represented item_

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryCoordinates OriginCoords

_Origin coordinates of this item (top left corner) in the inventory_

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) Amount

_Amount of items in this stack_

![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) UGBI_Widget_Grid* GridParentWidget

_Pointer to the Grid this widget belongs to_

# Components

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/f527bec5-1510-473d-856c-e4ed7ee61eaa)

![UBoxSize](https://github.com/Klian326/UnrealDocResources/assets/48155922/2c5f4308-de3e-40fd-8edd-2302659ce24c) USizeBox* ItemSizeBox [BindWidget]

_Main component used to resize this widget and match the specified item size_

![UBorder](https://github.com/Klian326/UnrealDocResources/assets/48155922/092334b8-85a4-4c4f-9e31-16dbf441af19) UBorder* ItemBorder [BindWidget]

_Background border of this widget_

![UImage](https://github.com/Klian326/UnrealDocResources/assets/48155922/4c3e89f4-2e69-4ed9-8658-4a1c140ebcb1) UImage* ItemImage [BindWidget]

_Icon image_

![UTextBlock](https://github.com/Klian326/UnrealDocResources/assets/48155922/27f977c2-b7f1-4d01-9f53-e440e080e258) UTextBlock* ItemCount [BindWidget]

_Stack count visualization_

# Functions

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/fa839846-d554-4ca0-9047-e34c7847e82b)

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) UGBI_Widget_Grid* GetGridParent()

_Return the grid widget to which this item widget belongs._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryCoordinates GetItemSize()

_Return the (Inventory) size of this item._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) int32 GetItemAmount()

_Get amount of items in this stack_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) UGBInventoryComponent* GetLinkedInventory()

_Return the associated Inventory._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ QuickAddToInventory(const FName InventoryName)

_Quickly add an item to the inventory (if possible)._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SplitItem()

_Split item stack in half_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ AddToInventory(UGBI_Widget_Grid* NewInventory, const FGBInventoryCoordinates Origin)

_Add to associated inventory component._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ RemoveFromInventory(const int32 InAmount)

_Remove from the associated inventory component._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ DropFromInventory()

_Drop from the associated inventory component._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryItem GetItemData()

_Return the data of the current item._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetItemData(const FGBInventoryItem Item, const FGBInventoryCoordinates Origin, const int32 InAmount, const float InGridCellSize)

_Set data associated to this widget item_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetItemDataByEntry(const FGBInventoryEntry Entry)

_Set data associated with this widget item using a FGBInventoryEntry parameter._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryCoordinates GetOriginCoords()

_Return the origin coordinates of this item in its original inventory._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ RefreshItem()

_Refresh Item representation to reflect its associated stack/item._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetIcon(UTexture2D* InIcon)

_Set icon of this widget._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetSize(const FGBInventoryCoordinates InSize, const float UnitSize)

_Set size of this widget (for grids)._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetItemCount(const int32 InCount)

_Set item count of this widget._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ RotateWidget()

_Rotates the item widget._