Parent: [UGBI_Widget_ItemReceiver](https://github.com/Klian326/-Public-GBInventory/wiki/UGBI_Widget_ItemReceiver)

***

Widget used as inventory representation.

## Properties
![Icon_Class](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/3e55b4b3-1df8-4ecf-b107-a11277ccd3fb) TSubclassOf<class UGBI_Widget_Item> ItemWidgetClass => Widget class to use for the visual representation of an item contained in the inventory.

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryWidgetGridData GridData => Grid visual data.

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool bDebug => Enables Log Debug.

![Icon_Map_Struct-Pointer](https://github.com/Klian326/UnrealDocResources/assets/48155922/2af81fdf-e42e-4094-a787-9a2710182e60) TMap<struct FGBInventoryCoordinates, class UGBI_Widget_Item*> ItemWidgets => List of widget contained in this grid widget (runtime)

## Components
![UuserWidgetIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/368d8b75-00c3-4e09-a765-cea9751ffa9b) UGBI_Widget_GridDrawer* GridDrawer [BindWidget] => Custom widget which will draw the lines for the inventory grid.

![UBorder](https://github.com/Klian326/UnrealDocResources/assets/48155922/092334b8-85a4-4c4f-9e31-16dbf441af19) [UBorder](https://docs.unrealengine.com/5.1/en-US/API/Runtime/UMG/Components/UBorder/)* GridBorder [BindWidget] => Widget border.

![UCanvasPanel](https://github.com/Klian326/UnrealDocResources/assets/48155922/dc2d8444-1ce0-4275-bc7f-4729e1a0263d) [UCanvasPanel](https://docs.unrealengine.com/5.1/en-US/API/Runtime/UMG/Components/UCanvasPanel/)* GridCanvas [BindWidget] => Canvas containing item widgets.

## Functions
![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) 
