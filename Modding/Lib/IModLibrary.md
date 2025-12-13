#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib')

## IModLibrary Interface

Contains all mods that have been loaded\.

```csharp
public interface IModLibrary
```

| Methods | |
| :--- | :--- |
| [GetAllMods\(\)](IModLibrary.GetAllMods() 'IdleOfTheAgesLib\.IModLibrary\.GetAllMods\(\)') | Gets all the mods that are currently registered\. |
| [GetModObject\(string\)](IModLibrary.GetModObject(string) 'IdleOfTheAgesLib\.IModLibrary\.GetModObject\(string\)') | Gets the mod object of a mod\. |
| [ModExists\(string\)](IModLibrary.ModExists(string) 'IdleOfTheAgesLib\.IModLibrary\.ModExists\(string\)') | Checks whether a mod with the specified [namespace](IModLibrary.ModExists(string)#IdleOfTheAgesLib.IModLibrary.ModExists(string).namespace 'IdleOfTheAgesLib\.IModLibrary\.ModExists\(string\)\.namespace') exists\. |
| [RegisterMod\(string, IModObject\)](IModLibrary.RegisterMod(string,IModObject) 'IdleOfTheAgesLib\.IModLibrary\.RegisterMod\(string, IdleOfTheAgesLib\.IModObject\)') | Registers a mod to the mod library\. |
