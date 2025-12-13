#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime](IdleOfTheAgesRuntime 'IdleOfTheAgesRuntime')

## ModLibrary Class

A library that contains all the mods that have been laoded\.

```csharp
public class ModLibrary : IdleOfTheAgesLib.IModLibrary
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; ModLibrary

Implements [IdleOfTheAgesLib\.IModLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.imodlibrary 'IdleOfTheAgesLib\.IModLibrary')

| Methods | |
| :--- | :--- |
| [GetAllMods\(\)](ModLibrary.GetAllMods() 'IdleOfTheAgesRuntime\.ModLibrary\.GetAllMods\(\)') | Gets all the mods that are currently registered\. |
| [GetModObject\(string\)](ModLibrary.GetModObject(string) 'IdleOfTheAgesRuntime\.ModLibrary\.GetModObject\(string\)') | Gets the mod object of a mod\. |
| [ModExists\(string\)](ModLibrary.ModExists(string) 'IdleOfTheAgesRuntime\.ModLibrary\.ModExists\(string\)') | Checks whether a mod with the specified [namespace](ModLibrary.ModExists(string)#IdleOfTheAgesRuntime.ModLibrary.ModExists(string).namespace 'IdleOfTheAgesRuntime\.ModLibrary\.ModExists\(string\)\.namespace') exists\. |
| [RegisterMod\(string, IModObject\)](ModLibrary.RegisterMod(string,IModObject) 'IdleOfTheAgesRuntime\.ModLibrary\.RegisterMod\(string, IdleOfTheAgesLib\.IModObject\)') | Registers a mod to the mod library\. |
