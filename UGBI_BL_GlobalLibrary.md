Parent: [UBlueprintFunctionLibrary](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Kismet/UBlueprintFunctionLibrary/)

***

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/3dfb40d7-0301-4f22-a7b6-8421a3392dae)

![image](https://github.com/Klian326/-Public-GBInventory/assets/48155922/ffaf31ab-5e25-4194-b9ff-c58d0c5fbbac)

***

# Function Library

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryPropertyMap MakeInventoryPropertyMap(const TMap<FString, FString> Properties)` 

_Conversion from FGBInventoryPropertyMap to TMap<FString, FString> (Native)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![TMap_String-String](https://github.com/Klian326/UnrealDocResources/assets/48155922/f9730b41-62ae-42a6-ae08-3fd67c269e23) `TMap<FString, FString> BreakInventoryPropertyMap(const FGBInventoryPropertyMap Properties)` 

_Conversion from TMap<FString, FString> to FGBInventoryPropertyMap (Native)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![TMap_String-String](https://github.com/Klian326/UnrealDocResources/assets/48155922/f9730b41-62ae-42a6-ae08-3fd67c269e23) `TMap<FString, FString> GetPropertyMapAsMap(UObject* WorldContextObject, const FGBInventoryPropertyMap InParametersMap)`

_Conversion from FGBInventoryPropertyMap to TMap<FString, FString> (Blueprint Compact)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryPropertyMap MakePropertyMapAsMap(UObject* WorldContextObject, const TMap<FString, FString> InParametersMap)` 

_Conversion from TMap<FString, FString> to FGBInventoryPropertyMap (Blueprint Compact)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryCoordinates IndexToCoordinates(UObject* WorldContextObject, const int32 Index, const FGBInventoryCoordinates InventorySize)` 

_Given an index and the inventory size, transforms the index into coordinates representing the location in the grid-based inventory (X, Y)._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) `int32 CoordinatesToIndex(UObject* WorldContextObject, const FGBInventoryCoordinates Coordinates, const int32 InventoryColumns)` 

_Given the coordinates and the inventory's X size (or columns), transforms the coordinates into an index representing the location in the inventory array of items and empty spaces._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool InBounds(UObject* WorldContextObject, const FGBInventoryCoordinates InventorySize, const FGBInventoryCoordinates Origin, const FGBInventoryCoordinates ObjectSize)`

_Given coordinates, origin, and inventory size, returns true if an object is fully contained within the borders of a visual representation of a grid-based inventory (UI)._

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ SetInventoryCoordinatesX(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector, const int32 Value)`

_Set the X value of a FGBInventoryCoordinates variable_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ SetInventoryCoordinatesY(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector, const int32 Value)`

_Set the Y value of a FGBInventoryCoordinates variable_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ SetInventoryCoordinatesXY(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector, const int32 ValueX, const int32 ValueY)`

_Set the X and Y value of a FGBInventoryCoordinates variable_

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) `int32 GetInventoryCoordinatesX(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector)`

_Get X from a FGBInventoryCoordinates variable_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) `int32 GetInventoryCoordinatesY(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector)`

_Get Y from a FGBInventoryCoordinates variable_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool InventoryCoordinatesIsZero(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector)`

_Return true if X, Y = 0, 0._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) `int32 InventoryCoordinatesAverage(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector)`

_Return the average between X and Y ( would be X + Y divided by 2 )._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) `int32 InventoryCoordinatesSum(UObject* WorldContextObject, UPARAM(ref) FGBInventoryCoordinates& InVector)`

_Return the sum of X and Y._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool InventoryCoordinatesEqualToInventoryCoordinates(UObject* WorldContextObject, const FGBInventoryCoordinates InVector1, const FGBInventoryCoordinates InVector2)`

_Return true if two coordinates are identical._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool InventoryCoordinatesEqualToVector2D(UObject* WorldContextObject, const FGBInventoryCoordinates InVector1, const FVector2D InVector2)`

_Return true if the given coordinates are identical to a Vector2D._

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool InventoryCoordinatesInRange(UObject* WorldContextObject, const FGBInventoryCoordinates InVector, FGBInventoryCoordinates InMax)`

_Return true if X < Max(X) and Y < Max(Y)_

***

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) `v͟o͟i͟d͟ ApplyCustomProperties(UObject* WorldContextObject, const TMap<FString, FString> InProperties, AActor* InActor)`

_Apply custom properties to any actor. Specify the name of the property and its value in the list. Supports: bool, int, float, byte, name, string, vector3D, vector2D, linear color_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![TMap_String-String](https://github.com/Klian326/UnrealDocResources/assets/48155922/f9730b41-62ae-42a6-ae08-3fd67c269e23) `TMap<FString, FString> ExctractCustomProperties(UObject* WorldContextObject, UObject* InActor)` 

_Extract custom properties from any actor. Specify the name of the property and its value in the list. Supports: bool, int, float, byte, name, string, vector3D, vector2D, linear color_

***
***
***

## Json conversion from FString

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) `bool GetBoolFromString(UObject* WorldContextObject, const FString PropertyAsString)`

_[GBI Conversion] String -> bool (true / True / False / false)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) `int32 GetIntFromString(UObject* WorldContextObject, const FString PropertyAsString)`

_[GBI Conversion] String -> Int (0, 1, 2...)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) `int64 GetInt64FromString(UObject* WorldContextObject, const FString PropertyAsString)`

_[GBI Conversion] String -> int64 (0, 1, 2...)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) `float GetFloatFromString(UObject* WorldContextObject, const FString PropertyAsString)`

_[GBI Conversion] String -> float (0.0, 0.1, 0.2...)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) `double GetDoubleFromString(UObject* WorldContextObject, const FString PropertyAsString)`

_[GBI Conversion] String -> double (0.0, 0.1, 0.2...)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Enum](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/718719d9-51d5-4fec-a96a-13fb5876ab6b) `uint8 GetByteFromString(UObject* WorldContextObject, const FString PropertyAsString)`

_[GBI Conversion] String -> uint8 (0, 1, 2...)_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) `FVector GetVectorFromString(UObject* WorldContextObject, const FString PropertyAsString)`

_[GBI Conversion] String -> vector ([0.0, 0.0, 1.0])_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FVector2D GetVector2DFromString(UObject* WorldContextObject, const FString PropertyAsString)`

_[GBI Conversion] String -> vector2D ([0.0, 1.0])_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FGBInventoryCoordinates GetInventoryCoordinatesFromString(UObject* WorldContextObject, const FString PropertyAsString)` 

_[GBI Conversion] String -> FGBInventoryCoordinates ([0, 0])_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) `FLinearColor GetLinearColorFromString(UObject* WorldContextObject, const FString PropertyAsString)` 

_[GBI Conversion] String -> linearColor ([0.0, 0.0, 0.0, 1.0])_

***

## Json conversion to FString

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromBool(UObject* WorldContextObject, const bool Value)`

_[GBI Conversion] bool -> String_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromInt(UObject* WorldContextObject, const int32 Value)`

_[GBI Conversion] int32 -> String_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromInt64(UObject* WorldContextObject, const int64 Value)`

_[GBI Conversion] int64 -> String_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromFloat(UObject* WorldContextObject, const float Value)` 

_[GBI Conversion] float -> String_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromDouble(UObject* WorldContextObject, const double Value)`

_[GBI Conversion] double -> String_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromByte(UObject* WorldContextObject, const uint8 Value)`

_[GBI Conversion] uint8 -> String_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromVector(UObject* WorldContextObject, const FVector Value)`

_[GBI Conversion] vector -> String_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromVector2D(UObject* WorldContextObject, const FVector2D Value)`

_[GBI Conversion] vector2D -> String_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromInventoryCoordinates(UObject* WorldContextObject, const FGBInventoryCoordinates Value)` 

_[GBI Conversion] InventoryCoordinates -> String_

![FuncIcon](https://github.com/Klian326/UnrealDocResources/assets/48155922/db1b92e9-3489-40a6-8ce0-103271994e50) ![Icon_String](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f4a87159-d0fd-4f3f-8198-9d25302ae121) `FString GetStringFromLinearColor(UObject* WorldContextObject, const FLinearColor Value)`

_linearColor -> String_