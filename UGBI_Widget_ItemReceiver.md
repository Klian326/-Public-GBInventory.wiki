Parent: [UUserWidget](https://docs.unrealengine.com/4.27/en-US/API/Runtime/UMG/Blueprint/UUserWidget/)

***

Base class for UI objects designed to receive items. (UGBI_Widget_Grid, UGBI_Widget_Slot and UGBI_Widget_Drop)

## Properties

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/f5fc066f-066a-4e3b-935f-3273c1cc4383)

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) [UGBInventoryComponent*](https://github.com/Klian326/-Public-GBInventory/wiki/UGBInventoryComponent) LinkedInventory

_Pointer to the Inventory associated with this widget._

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) [FGameplayTagContainer](https://docs.unrealengine.com/5.1/en-US/API/Runtime/GameplayTags/FGameplayTagContainer/) RequiredTags

_Tags required for an item to be stored in a slot or inventory._

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) [FGameplayTagContainer](https://docs.unrealengine.com/5.1/en-US/API/Runtime/GameplayTags/FGameplayTagContainer/) DisallowedTags

_Tags used to prevent items from being stored in a slot or inventory._

## Delegates
![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/31e144b2-7565-4a0c-bded-2f3a924d6b21)

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnReceiveEntry OnReceiveEntry

_Called when this widget receives an item through a drag and drop event._

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnRejectEntry OnRejectEntry

_Called when this widget receives but rejects an item through a drag and drop event._

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnItemRemoved OnItemRemoved

_Called when an item is removed from this slot._

## Functions
![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/8f32da32-e930-49ce-9b00-793ac748de03)

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) [UGBInventoryComponent*](https://github.com/Klian326/-Public-GBInventory/wiki/UGBInventoryComponent) GetLinkedInventory()

_Return the inventory associated with this widget._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) [FGameplayTagContainer](https://docs.unrealengine.com/5.1/en-US/API/Runtime/GameplayTags/FGameplayTagContainer/) GetRequiredTags()

_Return the required tags for accepting an item._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) [FGameplayTagContainer](https://docs.unrealengine.com/5.1/en-US/API/Runtime/GameplayTags/FGameplayTagContainer/) GetDisallowedTags()

_Return the disallowed tags preventing the acceptance of an item._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ UpdateByInventoryComponent(class [UGBInventoryComponent*](https://github.com/Klian326/-Public-GBInventory/wiki/UGBInventoryComponent) InInventory)

_Link this widget to a specific inventory component, acting as a visual representation of it._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) v͟o͟i͟d͟ RemoveUpdateByInventoryComponent()

_Remove the link between this widget and the currently assigned inventory._

***

`//C++ Implemantations`

`//*******************`

`virtual void GetItemData_Implementation(FGBInventoryItem& InItem) const override;`
`virtual void GetItemAmount_Implementation(int32& OutAmount) const override;`
`virtual void SetItemData_Implementation(const FGBInventoryItem InItem, const int32 InAmount) override;`
`virtual void SetItemAmount_Implementation(int32 InAmount) override;`
`virtual void ItemDropped_Implementation(class UGBInventoryComponent* OldInventory);`
`virtual void ItemAssignedToSlot_Implementation(const FName SlotName, class UGBInventoryComponent* OldInventory);`
`virtual void ItemInteraction_Implementation(FGameplayTagContainer& InteractionTags);`