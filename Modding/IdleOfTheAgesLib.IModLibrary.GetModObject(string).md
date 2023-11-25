#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib').[IModLibrary](IdleOfTheAgesLib.IModLibrary.md 'IdleOfTheAgesLib.IModLibrary')

## IModLibrary.GetModObject(string) Method

Gets the mod object of a mod.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.IModObject> GetModObject(string @namespace);
```
#### Parameters

<a name='IdleOfTheAgesLib.IModLibrary.GetModObject(string).namespace'></a>

`namespace` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The namespace of the mod to get the mod object for.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[IModObject](IdleOfTheAgesLib.IModObject.md 'IdleOfTheAgesLib.IModObject')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested mod object.