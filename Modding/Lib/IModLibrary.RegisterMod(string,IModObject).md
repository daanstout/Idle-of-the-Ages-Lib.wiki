#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[IModLibrary](IModLibrary 'IdleOfTheAgesLib\.IModLibrary')

## IModLibrary\.RegisterMod\(string, IModObject\) Method

Registers a mod to the mod library\.

```csharp
IdleOfTheAgesLib.Result RegisterMod(string @namespace, IdleOfTheAgesLib.IModObject modObject);
```
#### Parameters

<a name='IdleOfTheAgesLib.IModLibrary.RegisterMod(string,IdleOfTheAgesLib.IModObject).namespace'></a>

`namespace` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The namespace of the mod\.

<a name='IdleOfTheAgesLib.IModLibrary.RegisterMod(string,IdleOfTheAgesLib.IModObject).modObject'></a>

`modObject` [IModObject](IModObject 'IdleOfTheAgesLib\.IModObject')

The mod object\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
A [Result](Result 'IdleOfTheAgesLib\.Result') object to check if the call was successful\.