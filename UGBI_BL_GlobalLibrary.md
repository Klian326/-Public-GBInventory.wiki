Parent: [UBlueprintFunctionLibrary](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Kismet/UBlueprintFunctionLibrary/)

***

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryPropertyMap MakeInventoryPropertyMap(const TMap<FString, FString> Properties) => _Conversion from FGBInventoryPropertyMap to TMap<FString, FString> (Native)_

![TMap_String-String](https://github.com/Klian326/UnrealDocResources/assets/48155922/f9730b41-62ae-42a6-ae08-3fd67c269e23) TMap<FString, FString> BreakInventoryPropertyMap(const FGBInventoryPropertyMap Properties) => _Conversion from TMap<FString, FString> to FGBInventoryPropertyMap (Native)_

![TMap_String-String](https://github.com/Klian326/UnrealDocResources/assets/48155922/f9730b41-62ae-42a6-ae08-3fd67c269e23) TMap<FString, FString> GetPropertyMapAsMap(UObject* WorldContextObject, const FGBInventoryPropertyMap InParametersMap) => _Conversion from FGBInventoryPropertyMap to TMap<FString, FString> (Blueprint Compact)_

![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryPropertyMap MakePropertyMapAsMap(UObject* WorldContextObject, const TMap<FString, FString> InParametersMap) => _Conversion from TMap<FString, FString> to FGBInventoryPropertyMap (Blueprint Compact)_


![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) FGBInventoryCoordinates IndexToCoordinates(UObject* WorldContextObject, const int32 Index, const FGBInventoryCoordinates InventorySize) => _Given an index and the inventory size, transforms the index into coordinates representing the location in the grid-based inventory (X, Y)._

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) int32 CoordinatesToIndex(UObject* WorldContextObject, const FGBInventoryCoordinates Coordinates, const int32 InventoryColumns) => _Given the coordinates and the inventory's X size (or columns), transforms the coordinates into an index representing the location in the inventory array of items and empty spaces._

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool InBounds(UObject* WorldContextObject, const FGBInventoryCoordinates InventorySize, const FGBInventoryCoordinates Origin, const FGBInventoryCoordinates ObjectSize) => _Given coordinates, origin, and inventory size, returns true if an object is fully contained within the borders of a visual representation of a grid-based inventory (UI)._


v͟o͟i͟d͟ SetInventoryCoordinatesX(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector, const int32 Value) => _Set the X value of a FGBInventoryCoordinates variable_

v͟o͟i͟d͟ SetInventoryCoordinatesY(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector, const int32 Value) => _Set the Y value of a FGBInventoryCoordinates variable_

v͟o͟i͟d͟ SetInventoryCoordinatesXY(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector, const int32 ValueX, const int32 ValueY) => _Set the X and Y value of a FGBInventoryCoordinates variable_


![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) int32 GetInventoryCoordinatesX(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector) => _Get X from a FGBInventoryCoordinates variable_

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) int32 GetInventoryCoordinatesY(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector) => _Get Y from a FGBInventoryCoordinates variable_

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool InventoryCoordinatesIsZero(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector) => _Return true if X, Y = 0, 0._

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) int32 InventoryCoordinatesAverage(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector) => _Return the average between X and Y ( would be X + Y divided by 2 )._

![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) int32 InventoryCoordinatesSum(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector) => _Return the sum of X and Y._


![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool InventoryCoordinatesEqualToInventoryCoordinates(UObject* WorldContextObject, const FGBInventoryCoordinates InVector1, const FGBInventoryCoordinates InVector2) => _Return true if two coordinates are identical._

![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool InventoryCoordinatesEqualToVector2D(UObject* WorldContextObject, const FGBInventoryCoordinates InVector1, const FVector2D InVector2) => _Return true if the given coordinates are identical to a Vector2D._


![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bool InventoryCoordinatesInRange(UObject* WorldContextObject, const FGBInventoryCoordinates InVector, FGBInventoryCoordinates InMax) => _Return true if X < Max(X) and Y < Max(Y)_

v͟o͟i͟d͟ ApplyCustomProperties(UObject* WorldContextObject, const TMap<FString, FString> InProperties, AActor* InActor) => _Apply custom properties to any actor. Specify the name of the property and its value in the list. Supports: bool, int, float, byte, name, string, vector3D, vector2D, linear color_

![TMap_String-String](https://github.com/Klian326/UnrealDocResources/assets/48155922/f9730b41-62ae-42a6-ae08-3fd67c269e23) TMap<FString, FString> ExctractCustomProperties(UObject* WorldContextObject, UObject* InActor) => _Extract custom properties from any actor. Specify the name of the property and its value in the list. Supports: bool, int, float, byte, name, string, vector3D, vector2D, linear color_
