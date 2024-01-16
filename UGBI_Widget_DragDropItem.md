Parent: [UDragDropOperation](https://docs.unrealengine.com/5.1/en-US/API/Runtime/UMG/Blueprint/UDragDropOperation/)

***

Widget used for the drag-drop operation.

# Properties

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/1cdd1ef3-3e6c-4ec8-aac2-52340574e500)

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool bDebug

_Log Debug?_

![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) [UGBI_Widget_Item*](https://github.com/Klian326/-Public-GBInventory/wiki/UGBI_Widget_Item) WidgetPointer 

_Pointer to the root widget item still in the grid inventory after the drag event_

![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) FVector2D DragOffset

_Offset of the mouse cursor from the point 0 of the dragged widget_

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool bOnValidGrid

_Used to signal if the DragDrop Widget is over a valid receiver [UGBI_Widget_ItemReceiver](https://github.com/Klian326/-Public-GBInventory/wiki/UGBI_Widget_Item)_

# Functions

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/f1872fc0-5486-4540-b020-639a7929faf1)

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) UGBInventoryComponent* GetLinkedInventory()

_Return the associated inventory._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetItemWidget(UGBI_Widget_Item* ItemWidget)

_Set original Item widget reference (UGBI_Widget_Item)._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) [UGBI_Widget_Item*](https://github.com/Klian326/-Public-GBInventory/wiki/UGBI_Widget_Item) GetItemWidget()

_Return the original Item widget reference (UGBI_Widget_Item)._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) FGBInventoryItem GetItemData() 

_Return the data of the currently represented item._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) int32 GetItemAmount()

_Return the stack value of the current represented item._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryCoordinates GetItemSize()

_Return the size of the represented item (in grid squares)._