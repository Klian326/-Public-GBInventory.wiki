Parent: [UGBI_Widget_ItemReceiver](https://github.com/Klian326/-Public-GBInventory/wiki/UGBI_Widget_ItemReceiver)

***

Widget used as inventory representation.

# Properties

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/a7699e7e-aa12-4fd0-99c0-033c4c8437b2)

![Icon_Class](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/3e55b4b3-1df8-4ecf-b107-a11277ccd3fb) TSubclassOf<class UGBI_Widget_Item> ItemWidgetClass

_Widget class to use for the visual representation of an item contained in the inventory._

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryWidgetGridData GridData

_Grid visual data._

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool bDebug

_Enables Log Debug._

### Private

![Icon_Map_Struct-Pointer](https://github.com/Klian326/UnrealDocResources/assets/48155922/2af81fdf-e42e-4094-a787-9a2710182e60) TMap<struct FGBInventoryCoordinates, class UGBI_Widget_Item*> ItemWidgets

_List of widget contained in this grid widget (runtime)._

***

# Components

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/e2edf876-2403-4c67-9a54-97b2f5248886)

![UuserWidgetIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/368d8b75-00c3-4e09-a765-cea9751ffa9b) [UGBI_Widget_GridDrawer*](https://github.com/Klian326/-Public-GBInventory/wiki/UGBI_Widget_GridDrawer) GridDrawer [BindWidget]

_Custom widget which will draw the lines for the inventory grid._

![UBorder](https://github.com/Klian326/UnrealDocResources/assets/48155922/092334b8-85a4-4c4f-9e31-16dbf441af19) [UBorder](https://docs.unrealengine.com/5.1/en-US/API/Runtime/UMG/Components/UBorder/)* GridBorder [BindWidget]

_Widget border._

![UCanvasPanel](https://github.com/Klian326/UnrealDocResources/assets/48155922/dc2d8444-1ce0-4275-bc7f-4729e1a0263d) [UCanvasPanel](https://docs.unrealengine.com/5.1/en-US/API/Runtime/UMG/Components/UCanvasPanel/)* GridCanvas [BindWidget]

_Canvas containing item widgets._

***

# Functions

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/085d390a-c18b-4fd0-b6c4-5037de1f5589)

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryCoordinates GetDragAndDropMouseCoordinates(const FGeometry& InGeometry, const FPointerEvent& InDragDropEvent, UDragDropOperation* InOperation)`

_Return the equivalent coordinates of the current cursor location when performing a drag and drop operation on this widget._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ AddItem(const FGBInventoryItem Item, const FGBInventoryCoordinates Origin, const int32 Amount = 1)`

_Add a visual representation of an item to the grid. (UI)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ RemoveItem(const FGBInventoryCoordinates Origin)`

_Remove the visual representation of an item from the grid. (UI)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ AddItemByEntry(const int32 InventoryIndex, const FGBInventoryEntry Entry)`

_Add a visual representation of an entry to the grid. (UI)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ AddToInventory(const FGBInventoryItem Item, const FGBInventoryCoordinates Origin, class UGBInventoryComponent* OldInventory, const FGBInventoryCoordinates OldCoords)`

_Add an item to the associated inventory. (Component)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ virtual void RemoveFromInventory(const FGBInventoryCoordinates Origin, const int32 Amount = 1)` 

_Remove an item from the associated inventory. (Component)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ DropFromInventory(const FGBInventoryCoordinates Origin)`

_Drop an item from the associated inventory. (Component)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ SetGrid(const FGBInventoryCoordinates& InGridSize, const float& InSquareSize)`

_Set the grid visual representation. (Size, colors, brush etc...)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ UpdateItems()`

_Set the grid visual representation. (Size, colors, brush etc...)._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ UpdateItems()`

_Update the visual representation to match the current state of the inventory._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `ItemEntriesAreDifferent(const FGBInventoryEntry Entry1, UGBI_Widget_Item* WidgetEntry)`

_Return true if the values associated with a widget item are different from those specified._