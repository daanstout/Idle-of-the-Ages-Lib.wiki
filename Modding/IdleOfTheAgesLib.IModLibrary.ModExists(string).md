#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib').[IModLibrary](IdleOfTheAgesLib.IModLibrary.md 'IdleOfTheAgesLib.IModLibrary')

## IModLibrary.ModExists(string) Method

Checks whether a mod with the specified [namespace](IdleOfTheAgesLib.IModLibrary.ModExists(string).md#IdleOfTheAgesLib.IModLibrary.ModExists(string).namespace 'IdleOfTheAgesLib.IModLibrary.ModExists(string).namespace') exists.

```csharp
IdleOfTheAgesLib.Result ModExists(string @namespace);
```
#### Parameters

<a name='IdleOfTheAgesLib.IModLibrary.ModExists(string).namespace'></a>

`namespace` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The namespace to check for.

#### Returns
[Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the mod exists.