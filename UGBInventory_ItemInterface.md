Parent: [UInterface](https://docs.unrealengine.com/5.1/en-US/API/Runtime/CoreUObject/UObject/UInterface/)

***

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/7461dd0d-25f4-409b-bd4b-9ae07b883b90)

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ GetItemData(struct FGBInventoryItem& InItem)

_Return the Item Data of the implementing Actor_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ GetItemAmount(int32& OutAmount)

_Return the stack amount of the Actor implementing this interface._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetItemData(const struct FGBInventoryItem InItem, const int32 InAmount)

_Set the item data for the Actor implementing this interface._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ SetItemAmount(const int32 InAmount)

_Set the item stack amount for the Actor implementing this interface._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ ItemDropped(class UGBInventoryComponent* OldInventory)

_Signal the Actor's been dropped from an inventory (both grid or slot)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ ItemAssignedToSlot(const FName InSlotName, class UGBInventoryComponent* OldInventory)

_Signal the Actor's been placed inside an inventory slot_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ ItemInteraction(FGameplayTagContainer& InInteractionTags)

_Function used to implement further mechanincs for any actor implementing this interface._