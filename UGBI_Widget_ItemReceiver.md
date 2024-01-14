Parent: [UUserWidget](https://docs.unrealengine.com/4.27/en-US/API/Runtime/UMG/Blueprint/UUserWidget/)

***

Base class for UI objects designed to receive items. (UGBI_Widget_Grid, UGBI_Widget_Slot and UGBI_Widget_Drop)

## Properties

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) UGBInventoryComponent* LinkedInventory = Pointer to the Inventory associated with this widget.

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGameplayTagContainer RequiredTags = Tags required for an item to be stored in a slot or inventory.

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGameplayTagContainer DisallowedTags = Tags used to prevent items from being stored in a slot or inventory.

## Delegates
![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnReceiveEntry OnReceiveEntry = Called when this widget receives an item through a drag and drop event.

![DelegateIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/65fa1c55-284c-4fe8-b622-eb1fe1aec229) FOnRejectEntry OnRejectEntry = Called when this widget receives but rejects an item through a drag and drop event.

## Functions
